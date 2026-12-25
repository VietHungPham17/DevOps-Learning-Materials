# Lab & Quiz Bài 03-04: Logging và Tracing

> Bản PDF: [03-04-logging-tracing-lab-quiz.pdf](03-04-logging-tracing-lab-quiz.pdf) | Bài học: [Bài 03](../notes/03-centralized-logging.md), [Bài 04](../notes/04-distributed-tracing.md) | [Mục lục Module 7](../README.md)

Ba lab nối tiếp nhau trên cùng một thư mục `~/log-lab`: gom log của ba dịch vụ, bật tracing mà không sửa code, rồi chỉ giữ những trace đáng giữ. Sau đó là 14 câu quiz.

Cả ba lab chạy trên `lab01` bằng Docker Compose. Cần Docker với `docker compose` v2 ([Module 4](../../04-docker-and-kubernetes/README.md)), RAM còn trống khoảng 1,5 GB, ổ đĩa còn khoảng 4 GB.

> [!WARNING]
> Lab tắt đăng nhập của Loki, cho Grafana vào không cần mật khẩu và gắn `docker.sock` vào agent. Mọi port chỉ nghe ở `127.0.0.1`. Đừng chép cấu hình này ra môi trường thật.

## Phần 1. Bài lab thực hành

## Lab 1. Gom log của ba dịch vụ về Loki

**Mục tiêu:** ba dịch vụ viết log JSON ra stdout, Alloy gom về Loki, và bạn tra được một request của khách qua cả ba chỉ bằng một mã.

```text
khach --> shop-api :8080 --> kho-api :8081 (SQLite)
                        \--> thanh-toan :8082
stdout của ba dịch vụ --> Alloy --> Loki --> Grafana :3000
```

### Chuẩn bị

- [ ] `docker compose version` in ra v2 trở lên.
- [ ] `free -m` có cột available trên 1500, `df -h /` còn trên 4 GB.
- [ ] Không còn lab nào chiếm port 3000, 3100, 8080. Nếu lab Module 7 Bài 02 còn chạy, tắt nó trước.

#### Bước 1. Tạo thư mục

```bash
mkdir -p ~/log-lab/app ~/log-lab/grafana
cd ~/log-lab
```

#### Bước 2. Chép chín file

Ứng dụng là `shop-api` viết bằng Flask để Lab 2 bật tracing được mà không sửa code. Cùng một file `app.py` chạy thành ba dịch vụ, chọn bằng biến `SERVICE`. Chép đúng tên và đúng thư mục.

<details>
<summary>app/app.py, khach.py, requirements.txt, Dockerfile</summary>

`app/app.py`

```python
import json, logging, os, random, sqlite3, sys, time, uuid
from datetime import datetime, timezone

import requests
from flask import Flask, g, jsonify, request
from opentelemetry import trace

SERVICE = os.environ.get("SERVICE", "shop-api")
PORT = int(os.environ.get("PORT", "8080"))
KHO = "http://kho-api:8081"
TT = "http://thanh-toan:8082"
app = Flask(SERVICE)
tracer = trace.get_tracer("shop")


class JsonLog(logging.Formatter):          # mỗi sự việc là một dòng JSON
    def format(self, r):
        d = {"ts": datetime.now(timezone.utc).isoformat(timespec="milliseconds"),
             "level": r.levelname.lower(), "service": SERVICE,
             "msg": r.getMessage()}
        if g:
            d["request_id"] = g.rid
        c = trace.get_current_span().get_span_context()
        if c.is_valid:                     # chỉ có khi đã bật tracing
            d["trace_id"] = format(c.trace_id, "032x")
            d["span_id"] = format(c.span_id, "016x")
        d.update(getattr(r, "f", {}))
        if r.exc_info:
            d["stack"] = self.formatException(r.exc_info)
        return json.dumps(d, ensure_ascii=False)


out = logging.StreamHandler(sys.stdout)
out.setFormatter(JsonLog())
log = logging.getLogger("shop")
log.addHandler(out)
log.setLevel(os.environ.get("LOG_LEVEL", "INFO"))
log.propagate = False
logging.getLogger("werkzeug").setLevel(logging.ERROR)


@app.before_request
def start():
    g.t0 = time.perf_counter()
    g.rid = request.headers.get("X-Request-ID") or uuid.uuid4().hex[:12]


@app.after_request
def access(resp):
    ms = round((time.perf_counter() - g.t0) * 1000)
    log.info("request", extra={"f": {
        "method": request.method, "path": request.path,
        "status": resp.status_code, "duration_ms": ms}})
    resp.headers["X-Request-ID"] = g.rid
    return resp


def call(method, url):                     # chuyển request_id sang dịch vụ sau
    return requests.request(method, url, timeout=2,
                            headers={"X-Request-ID": g.rid})


def flag(name):                            # file trong /tmp dùng để gây lỗi
    try:
        return float(open(f"/tmp/{name}").read())
    except (OSError, ValueError):
        return 0.0


@app.get("/health")
def health():
    return jsonify(status="ok")


if SERVICE == "shop-api":
    @app.get("/products")
    def products():
        return jsonify([{"id": i, "name": f"sp-{i}"} for i in range(1, 6)])

    @app.get("/cart")
    def cart():
        ids = range(1, int(request.args.get("items", 5)) + 1)
        if flag("gop"):                    # cách sửa: hỏi kho một lần
            q = ",".join(map(str, ids))
            return jsonify(call("GET", f"{KHO}/stock?ids={q}").json())
        return jsonify([call("GET", f"{KHO}/stock?ids={i}").json() for i in ids])

    @app.post("/orders")
    def orders():
        sp = int(request.args.get("sp", 1))
        email = request.args.get("email", "khach@example.com")
        with tracer.start_as_current_span("tao-don-hang") as span:
            span.set_attribute("shop.product_id", sp)
            call("GET", f"{KHO}/stock?ids={sp}").raise_for_status()
            try:
                r = call("POST", f"{TT}/charge")
                r.raise_for_status()
            except requests.RequestException as e:
                span.set_status(trace.StatusCode.ERROR, "thanh toán hỏng")
                log.error("thanh toan that bai", exc_info=True, extra={"f": {
                    "email": email, "error": type(e).__name__}})
                return jsonify(error="payment_failed", request_id=g.rid), 502
            order = uuid.uuid4().hex[:8]
            span.set_attribute("shop.order_id", order)
            log.info("da tao don hang",
                     extra={"f": {"order_id": order, "email": email}})
            return jsonify(order_id=order), 201

if SERVICE == "kho-api":
    DB = "/tmp/kho.db"
    with sqlite3.connect(DB) as db:
        db.execute("CREATE TABLE IF NOT EXISTS stock(id INTEGER PRIMARY KEY, qty INT)")
        db.executemany("INSERT OR IGNORE INTO stock VALUES (?, ?)",
                       [(i, 100) for i in range(1, 51)])

    @app.get("/stock")
    def stock():
        ids = [int(x) for x in request.args["ids"].split(",")]
        marks = ",".join("?" * len(ids))
        time.sleep(0.04)                   # giả độ trễ mạng tới database
        db = sqlite3.connect(DB)
        cur = db.cursor()
        cur.execute(f"SELECT id, qty FROM stock WHERE id IN ({marks})", ids)
        rows = cur.fetchall()
        db.close()
        return jsonify(dict(rows))

if SERVICE == "thanh-toan":
    @app.post("/charge")
    def charge():
        time.sleep(0.03 + flag("cham"))    # ngân hàng chậm
        if random.random() < flag("loi"):  # ngân hàng từ chối kết nối
            log.warning("ngan hang khong tra loi", extra={"f": {"bank": "demo"}})
            return jsonify(error="bank_unavailable"), 503
        return jsonify(ok=True)

if __name__ == "__main__":
    log.info("khoi dong", extra={"f": {"port": PORT}})
    app.run(host="0.0.0.0", port=PORT, threaded=True)
```

`app/khach.py`

```python
import random, time
import requests

API = "http://shop-api:8080"
while True:                                # giả làm khách, vài request mỗi giây
    x = random.random()
    try:
        if x < 0.6:
            requests.get(f"{API}/products", timeout=5)
        elif x < 0.8:
            requests.get(f"{API}/cart?items=5", timeout=5)
        else:
            requests.post(f"{API}/orders?sp={random.randint(1, 50)}", timeout=5)
    except requests.RequestException:
        pass
    time.sleep(0.25)
```

`app/requirements.txt`

```text
flask==3.1.2
requests==2.32.5
opentelemetry-distro==0.67b2
opentelemetry-exporter-otlp-proto-http==1.46.2
opentelemetry-instrumentation-flask==0.67b2
opentelemetry-instrumentation-requests==0.67b2
opentelemetry-instrumentation-sqlite3==0.67b2
```

`app/Dockerfile`

```dockerfile
FROM python:3.14-alpine
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py khach.py ./
USER nobody
CMD ["python", "app.py"]
```

</details>

<details>
<summary>compose.yaml, loki.yaml, config.alloy, grafana/datasources.yaml, lq.py</summary>

`compose.yaml`

```yaml
x-app: &app
  build: ./app
  image: log-lab-app:1.0
  init: true
  mem_limit: 128m
  restart: unless-stopped
  logging:                             # Docker tự cắt file log
    driver: json-file
    options: {max-size: "10m", max-file: "3"}

services:
  shop-api:
    <<: *app
    environment: {SERVICE: shop-api, PORT: "8080"}
    ports: ["127.0.0.1:8080:8080"]

  kho-api:
    <<: *app
    environment: {SERVICE: kho-api, PORT: "8081"}

  thanh-toan:
    <<: *app
    environment: {SERVICE: thanh-toan, PORT: "8082"}

  khach:
    <<: *app
    command: python khach.py

  loki:
    image: grafana/loki:3.7.11
    command: -config.file=/etc/loki/loki.yaml
    volumes:
      - ./loki.yaml:/etc/loki/loki.yaml:ro
      - loki-data:/loki
    ports: ["127.0.0.1:3100:3100"]
    mem_limit: 384m
    restart: unless-stopped

  alloy:
    image: grafana/alloy:v1.23.0
    command: run --storage.path=/var/lib/alloy/data /etc/alloy/config.alloy
    environment:
      PROJECT: ${COMPOSE_PROJECT_NAME}
    volumes:
      - ./config.alloy:/etc/alloy/config.alloy:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
    mem_limit: 256m
    restart: unless-stopped

  grafana:
    image: grafana/grafana:13.4.1
    environment:
      GF_AUTH_ANONYMOUS_ENABLED: "true"      # chỉ dùng cho lab
      GF_AUTH_ANONYMOUS_ORG_ROLE: Editor
      GF_PLUGINS_PREINSTALL_DISABLED: "true"
    volumes:
      - ./grafana:/etc/grafana/provisioning/datasources:ro
    ports: ["127.0.0.1:3000:3000"]
    mem_limit: 512m
    restart: unless-stopped

volumes:
  loki-data:
```

`loki.yaml`

```yaml
auth_enabled: false                    # một người dùng, chỉ cho lab
server:
  http_listen_port: 3100
common:
  path_prefix: /loki
  replication_factor: 1
  ring:
    kvstore: {store: inmemory}
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
schema_config:
  configs:
    - from: "2025-01-01"
      store: tsdb
      object_store: filesystem
      schema: v13
      index: {prefix: index_, period: 24h}
limits_config:
  retention_period: 72h                # giữ log 3 ngày
  allow_structured_metadata: true
  volume_enabled: true
compactor:                             # thiếu phần này thì không xóa gì cả
  working_directory: /loki/compactor
  retention_enabled: true
  delete_request_store: filesystem
analytics:
  reporting_enabled: false
```

`config.alloy`

```text
// 1. Hỏi Docker xem có những container nào của project này
discovery.docker "local" {
  host             = "unix:///var/run/docker.sock"
  refresh_interval = "5s"              // container mới được thấy sau vài giây
  filter {
    name   = "label"
    values = ["com.docker.compose.project=" + sys.env("PROJECT")]
  }
}

// 2. Lấy tên service làm label, bỏ qua chính bộ gom log
discovery.relabel "app" {
  targets = discovery.docker.local.targets
  rule {
    source_labels = ["__meta_docker_container_label_com_docker_compose_service"]
    regex         = "shop-api|kho-api|thanh-toan"
    action        = "keep"
  }
  rule {
    source_labels = ["__meta_docker_container_label_com_docker_compose_service"]
    target_label  = "service"
  }
}

// 3. Đọc log của các container đó
loki.source.docker "app" {
  host       = "unix:///var/run/docker.sock"
  targets    = discovery.relabel.app.output
  forward_to = [loki.process.json.receiver]
}

// 4. Xử lý trước khi gửi đi
loki.process "json" {
  stage.json {
    expressions = {level = "level", path = "path", status = "status",
                   request_id = "request_id", trace_id = "trace_id"}
  }
  // health check thành công thì bỏ, chỉ tốn chỗ
  stage.match {
    selector = "{service=~\".+\"} |= `\"path\": \"/health\"` |= `\"status\": 200`"
    action   = "drop"
  }
  // che email: an.nguyen@example.com thành ***@example.com
  stage.replace {
    expression = "([A-Za-z0-9._%+-]+)@[A-Za-z0-9.-]+"
    replace    = "***"
  }
  stage.labels {
    values = {level = ""}              // ít giá trị: làm label
  }
  stage.structured_metadata {
    values = {request_id = "", trace_id = ""}   // nhiều giá trị: không làm label
  }
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
```

`grafana/datasources.yaml`

```yaml
apiVersion: 1
datasources:
  - name: Loki
    type: loki
    uid: loki
    url: http://loki:3100
    isDefault: true
    jsonData:
      derivedFields:                   # trace_id trong log thành link sang Jaeger
        - name: trace_id
          matcherRegex: '"trace_id": "(\w+)"'
          url: "http://localhost:16686/trace/$${__value.raw}"
          urlDisplayLabel: Mở trong Jaeger
```

`lq.py`

```python
"""Hỏi Loki từ terminal:  python3 lq.py '<câu LogQL>' [số dòng]"""
import json, sys, urllib.parse, urllib.request

q = sys.argv[1]
p = {"query": q, "limit": sys.argv[2] if len(sys.argv) > 2 else 10, "since": "15m"}
path = "query_range" if q.startswith("{") else "query"
url = f"http://127.0.0.1:3100/loki/api/v1/{path}?" + urllib.parse.urlencode(p)
data = json.load(urllib.request.urlopen(url))["data"]["result"]

if path == "query_range":                  # dòng log, cũ trước mới sau
    for _, line in sorted(v for s in data for v in s["values"]):
        print(line)
else:                                      # con số
    for s in data:
        print(s["metric"], s["value"][1])
```

</details>

#### Bước 3. Kiểm tra rồi bật

```bash
docker compose config -q && echo "compose.yaml OK"
docker compose up -d --build
sleep 45
docker compose ps --format "{{.Service}} {{.State}}"
```

```text
alloy running
grafana running
khach running
kho-api running
loki running
shop-api running
thanh-toan running
```

Lần đầu Docker phải tải image, mất vài phút tùy mạng.

#### Bước 4. Xem log thô trước khi gom

```bash
docker compose logs shop-api --tail 4
```

Mỗi request là một dòng JSON có `request_id`, `status`, `duration_ms`. Vài dòng chữ thường của Flask lúc khởi động cũng nằm trong đó, đường ống phải chịu được cả hai.

#### Bước 5. Gây lỗi và tra theo request_id

Bắt ngân hàng từ chối mọi giao dịch, đặt một đơn có mã tự đặt, rồi hạ tỷ lệ lỗi xuống 30%.

```bash
docker compose exec thanh-toan sh -c "echo 1 > /tmp/loi"
URL="http://127.0.0.1:8080/orders?sp=7&email=an.nguyen@example.com"
curl -s -i -X POST "$URL" \
  -H "X-Request-ID: khach-bao-loi"
echo
docker compose exec thanh-toan sh -c "echo 0.3 > /tmp/loi"
sleep 60
python3 lq.py '{service=~".+"} | request_id="khach-bao-loi"'
```

`curl` trả `502` kèm `{"error":"payment_failed","request_id":"khach-bao-loi"}`. Câu LogQL in ra năm dòng, từ cả ba dịch vụ, theo thứ tự thời gian. Rút gọn:

```text
kho-api    info     GET /stock    200  41 ms
thanh-toan warning  ngan hang khong tra loi
thanh-toan info     POST /charge  503  31 ms
shop-api   error    thanh toan that bai  HTTPError  (kèm stack trace)
shop-api   info     POST /orders  502  83 ms
```

Đọc từ dưới lên: shop-api báo thanh toán hỏng, thanh-toan nói vì sao.

#### Bước 6. Từ log ra con số

```bash
python3 lq.py 'sum by (service, level) (
  count_over_time({service=~".+"}[1m]))'
python3 lq.py 'sum by (error) (
  count_over_time({service="shop-api", level="error"} | json [5m]))'
python3 lq.py '{service="shop-api"} | json | duration_ms > 200' 3
python3 lq.py 'quantile_over_time(0.95, {service="shop-api"}
  | json | msg="request" | unwrap duration_ms [5m]) by (path)'
```

Kết quả ở máy thử của bài, số của bạn sẽ khác:

```text
{'level': 'error', 'service': 'shop-api'} 10
{'level': 'info', 'service': 'kho-api'} 222
{'level': 'info', 'service': 'shop-api'} 211
{'level': 'info', 'service': 'thanh-toan'} 32
{'level': 'warning', 'service': 'thanh-toan'} 10

{'error': 'HTTPError'} 11

(ba dòng request /cart, mỗi dòng hơn 200 ms)

{'path': '/cart'} 229
{'path': '/orders'} 88
{'path': '/products'} 0
```

#### Bước 7. Kiểm tra việc che email và bỏ health check

```bash
python3 lq.py '{service="shop-api"} |= "khach-bao-loi" |= "email"'
docker compose logs shop-api | grep khach-bao-loi | grep email
curl -s http://127.0.0.1:8080/health
echo
sleep 5
python3 lq.py '{service="shop-api"} |= "/health"'
```

Loki chỉ thấy `"email": "***@example.com"`. `docker logs` vẫn in nguyên `an.nguyen@example.com`: che ở agent không sửa được chuyện ứng dụng đã ghi ra. Câu cuối không in dòng nào, vì agent đã bỏ health check thành công.

#### Bước 8. Xem trên Grafana

Grafana chỉ nghe trong `lab01`. Mở một cửa sổ mới **trên laptop**, thay IP cho đúng:

```bash
ssh -L 3000:127.0.0.1:3000 -L 16686:127.0.0.1:16686 an@192.168.1.25
```

Mở `http://localhost:3000`, vào **Explore**, chọn **Loki**, dán `{service="shop-api", level="error"}`. Bấm vào một dòng để xem đủ trường.

### Tự kiểm tra Lab 1

- [ ] Tra `request_id` ra dòng log của cả ba dịch vụ.
- [ ] Nói được vì sao `level` làm label còn `request_id` thì không.
- [ ] Giải thích được vì sao `docker logs` vẫn thấy email đầy đủ.

## Lab 2. Bật tracing và tìm chỗ chậm

**Mục tiêu:** bọc ba dịch vụ bằng `opentelemetry-instrument`, gửi trace vào Jaeger, rồi dùng trace tìm một lỗi gọi lặp, một dịch vụ chậm và một chỗ đứt ngữ cảnh.

### Chuẩn bị

- [ ] Lab 1 đang chạy và đang đứng trong `~/log-lab`.
- [ ] Cổng 16686 còn trống: `sudo ss -tlnp | grep 16686` không in gì.

#### Bước 1. Thêm Jaeger và bật instrumentation

Chép thêm hai file. `compose.tracing.yaml` chỉ đổi lệnh chạy và thêm biến môi trường, không đụng tới code.

<details>
<summary>compose.tracing.yaml và tr.py</summary>

`compose.tracing.yaml`

```yaml
x-otel: &otel
  image: log-lab-app:1.0              # đúng image đã build ở Lab 1
  command: opentelemetry-instrument python app.py
x-env: &env
  OTEL_EXPORTER_OTLP_ENDPOINT: ${OTLP:-http://jaeger:4318}
  OTEL_EXPORTER_OTLP_PROTOCOL: http/protobuf
  OTEL_METRICS_EXPORTER: none          # lab này chỉ gửi trace
  OTEL_LOGS_EXPORTER: none             # log vẫn đi đường stdout
  OTEL_PYTHON_FLASK_EXCLUDED_URLS: health
  OTEL_SEMCONV_STABILITY_OPT_IN: http  # tên thuộc tính HTTP bản ổn định

services:
  shop-api:
    <<: *otel
    environment:
      <<: *env
      SERVICE: shop-api
      PORT: "8080"
      OTEL_SERVICE_NAME: shop-api
  kho-api:
    <<: *otel
    environment:
      <<: *env
      SERVICE: kho-api
      PORT: "8081"
      OTEL_SERVICE_NAME: kho-api
      OTEL_PROPAGATORS: ${KHO_PROPAGATORS:-tracecontext,baggage}
  thanh-toan:
    <<: *otel
    environment:
      <<: *env
      SERVICE: thanh-toan
      PORT: "8082"
      OTEL_SERVICE_NAME: thanh-toan

  jaeger:
    image: jaegertracing/jaeger:2.23.0     # một container, trace giữ trong RAM
    ports: ["127.0.0.1:16686:16686"]
    mem_limit: 384m
    restart: unless-stopped
```

`tr.py`

```python
"""In một trace thành cây:  python3 tr.py <trace_id>"""
import json, sys, urllib.request

url = f"http://127.0.0.1:16686/api/v3/traces/{sys.argv[1]}"
res = json.load(urllib.request.urlopen(url))["result"]["resourceSpans"]
spans = []
for r in res:
    svc = next(a["value"]["stringValue"] for a in r["resource"]["attributes"]
               if a["key"] == "service.name")
    for scope in r["scopeSpans"]:
        spans += [dict(s, svc=svc) for s in scope["spans"]]

ids = {s["spanId"] for s in spans}
t0 = min(int(s["startTimeUnixNano"]) for s in spans)


def show(s, depth):
    start = (int(s["startTimeUnixNano"]) - t0) / 1e6
    ms = (int(s["endTimeUnixNano"]) - int(s["startTimeUnixNano"])) / 1e6
    err = "  LỖI" if s.get("status", {}).get("code") == 2 else ""
    name = "  " * depth + s["name"]
    print(f"{s['svc']:10}  {name:22} từ {start:4.0f} ms, dài {ms:4.0f} ms{err}")
    for c in sorted(spans, key=lambda x: int(x["startTimeUnixNano"])):
        if c.get("parentSpanId") == s["spanId"]:
            show(c, depth + 1)


print(f"{len(spans)} span")
for s in spans:
    if s.get("parentSpanId") not in ids:   # span gốc
        show(s, 0)
```

</details>

`COMPOSE_FILE` bảo Compose ghép hai file, khỏi phải gõ `-f` mỗi lần. Mở cửa sổ mới thì phải gõ lại.

```bash
export COMPOSE_FILE=compose.yaml:compose.tracing.yaml
docker compose up -d
sleep 30
curl -s http://127.0.0.1:16686/api/v3/services
echo
```

```text
{"services":["thanh-toan","kho-api","shop-api"]}
```

Tạo một lệnh tắt lấy `trace_id` từ log theo `request_id`:

```bash
tid() {
  python3 lq.py "{service=\"shop-api\"} | request_id=\"$1\"" 1 \
    | grep -oE '"trace_id": "[0-9a-f]+"' | cut -d'"' -f4
}
```

#### Bước 2. Tìm lỗi gọi lặp

```bash
docker compose exec thanh-toan sh -c "echo 0 > /tmp/loi"
curl -s "http://127.0.0.1:8080/cart?items=5" \
  -H "X-Request-ID: cart-cham"
echo
sleep 7
python3 tr.py $(tid cart-cham)
```

```text
16 span
shop-api    GET /cart              từ    0 ms, dài  221 ms
shop-api      GET                  từ    1 ms, dài   44 ms
kho-api         GET /stock         từ    2 ms, dài   42 ms
kho-api           SELECT           từ   43 ms, dài    0 ms
shop-api      GET                  từ   45 ms, dài   43 ms
kho-api         GET /stock         từ   46 ms, dài   41 ms
...
```

Năm cặp nối đuôi nhau thành bậc thang: hỏi kho từng món một. Code đã có sẵn cách sửa, hỏi gộp một lần:

```bash
docker compose exec shop-api sh -c "echo 1 > /tmp/gop"
curl -s "http://127.0.0.1:8080/cart?items=5" \
  -H "X-Request-ID: cart-gop"
echo
sleep 7
python3 tr.py $(tid cart-gop)
docker compose exec shop-api sh -c "echo 0 > /tmp/gop"
```

```text
4 span
shop-api    GET /cart              từ    0 ms, dài   43 ms
shop-api      GET                  từ    1 ms, dài   43 ms
kho-api         GET /stock         từ    1 ms, dài   41 ms
kho-api           SELECT           từ   42 ms, dài    0 ms
```

Để ý: `GET /stock` mất 41 ms mà `SELECT` gần bằng 0. 40 ms đó là `time.sleep` trước câu SQL, không span nào che.

#### Bước 3. Ngân hàng chậm, rồi quá chậm

```bash
docker compose exec thanh-toan sh -c "echo 1.2 > /tmp/cham"
curl -s -X POST "http://127.0.0.1:8080/orders?sp=3" \
  -H "X-Request-ID: don-cham"
echo
sleep 7
python3 tr.py $(tid don-cham)
```

```text
7 span
shop-api    POST /orders           từ    0 ms, dài 1287 ms
shop-api      tao-don-hang         từ    0 ms, dài 1286 ms
shop-api        GET                từ    1 ms, dài   45 ms
kho-api           GET /stock       từ    2 ms, dài   43 ms
kho-api             SELECT         từ   44 ms, dài    0 ms
shop-api        POST               từ   45 ms, dài 1240 ms
thanh-toan        POST /charge     từ   47 ms, dài 1237 ms
```

shop-api chỉ chờ thanh-toan 2 giây. Cho chậm 3 giây:

```bash
docker compose exec thanh-toan sh -c "echo 3 > /tmp/cham"
curl -s -X POST "http://127.0.0.1:8080/orders?sp=3" \
  -H "X-Request-ID: don-timeout"
echo
sleep 9
python3 tr.py $(tid don-timeout)
python3 lq.py "{service=~\".+\"} | trace_id=\"$(tid don-timeout)\""
docker compose exec thanh-toan sh -c "echo 0 > /tmp/cham"
```

```text
shop-api    POST /orders           từ    0 ms, dài 2058 ms  LỖI
shop-api      tao-don-hang         từ    0 ms, dài 2057 ms  LỖI
...
shop-api        POST               từ   45 ms, dài 2009 ms  LỖI
thanh-toan        POST /charge     từ   46 ms, dài 3031 ms
```

Trong log có `ReadTimeout` của shop-api, và một giây sau đó là `POST /charge 200` của thanh-toan. Khách thấy lỗi mà tiền có thể đã trừ. Ghi ra giấy bạn sẽ sửa thế nào.

#### Bước 4. Tự đưa trace ID vào

```bash
curl -s "http://127.0.0.1:8080/products" -H "X-Request-ID: tp-thu" \
  -H "traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
echo
sleep 7
tid tp-thu
```

```text
4bf92f3577b34da6a3ce929d0e0e4736
```

#### Bước 5. Làm đứt ngữ cảnh

Cho `kho-api` chỉ đọc header `baggage`, tức là bỏ qua `traceparent`:

```bash
KHO_PROPAGATORS=baggage docker compose up -d kho-api
sleep 20
curl -s "http://127.0.0.1:8080/cart?items=2" \
  -H "X-Request-ID: dut-day"
echo
sleep 7
python3 lq.py '{service=~".+"} | request_id="dut-day"
  | json | msg="request" | line_format "{{.service}} {{.trace_id}}"'
```

Ba dòng, ba trace ID khác nhau (giá trị của bạn sẽ khác):

```text
kho-api 1bbc1437eddd17c5a17ea74421919d91
kho-api d68cccb4c0b595c40f838e5ebf6e4805
shop-api d939ac898a0ff43fe1eff8e09a6cfb9f
```

Trả lại như cũ:

```bash
docker compose up -d kho-api
```

#### Bước 6. Xem trên giao diện

Mở `http://localhost:16686` (SSH tunnel ở Lab 1). Chọn **Service** là `shop-api`, bấm **Find Traces**. Mở một trace để xem thác nước. Ô **Attributes** nhận `error=true` để lọc trace lỗi. Trong Grafana, mở một dòng log có `trace_id`, bấm **Mở trong Jaeger**.

### Tự kiểm tra Lab 2

- [ ] Chỉ vào biểu đồ và nói được dịch vụ nào ăn nhiều thời gian nhất.
- [ ] Giải thích được vì sao trace gộp có 4 span còn trace cũ có 16.
- [ ] Nói được dấu hiệu nhận ra một chỗ đứt propagation.

## Lab 3. Chỉ giữ trace đáng giữ

**Mục tiêu:** đặt OpenTelemetry Collector giữa ứng dụng và Jaeger, giữ mọi trace lỗi, mọi trace chậm hơn 500 ms và khoảng 10% còn lại, rồi đo xem bớt được bao nhiêu.

### Chuẩn bị

- [ ] Lab 2 đang chạy, `COMPOSE_FILE` đã đặt và hàm `tid` còn dùng được.
- [ ] Cổng 8888 còn trống.

#### Bước 1. Thêm Collector

<details>
<summary>compose.sampling.yaml và collector.yaml</summary>

`compose.sampling.yaml`

```yaml
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.167.0
    command: --config=/etc/otelcol/config.yaml
    volumes:
      - ./collector.yaml:/etc/otelcol/config.yaml:ro
    ports: ["127.0.0.1:8888:8888"]
    mem_limit: 256m
    restart: unless-stopped
```

`collector.yaml`

```yaml
receivers:
  otlp:
    protocols:
      http: {endpoint: 0.0.0.0:4318}

processors:
  memory_limiter:                      # gần hết RAM thì từ chối, đừng chết
    check_interval: 1s
    limit_mib: 200
  attributes/sach:                     # xóa thứ không nên lưu
    actions:
      - {key: client.address, action: delete}
  tail_sampling:
    decision_wait: 5s                  # chờ đủ span rồi mới quyết
    num_traces: 20000
    policies:                          # khớp một luật bất kỳ là giữ
      - name: co-loi
        type: status_code
        status_code: {status_codes: [ERROR]}
      - name: cham
        type: latency
        latency: {threshold_ms: 500}
      - name: mau-10
        type: probabilistic
        probabilistic: {sampling_percentage: 10}

exporters:
  otlp_grpc/jaeger:
    endpoint: jaeger:4317
    tls: {insecure: true}              # trong mạng lab
    sending_queue:
      batch: {}                        # gom nhiều span rồi mới gửi

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, attributes/sach, tail_sampling]
      exporters: [otlp_grpc/jaeger]
  telemetry:
    metrics:
      readers:
        - pull:
            exporter:
              prometheus: {host: 0.0.0.0, port: 8888}
```

</details>

`OTLP` đổi nơi ứng dụng gửi trace, từ Jaeger sang Collector.

```bash
export COMPOSE_FILE=compose.yaml:compose.tracing.yaml:compose.sampling.yaml
export OTLP=http://otel-collector:4318
docker compose up -d
sleep 30
docker compose ps --format "{{.Service}} {{.State}}" | grep otel
```

```text
otel-collector running
```

#### Bước 2. Cho chạy có lỗi trong hai phút

```bash
docker compose exec thanh-toan sh -c "echo 0.05 > /tmp/loi"
sleep 120
```

#### Bước 3. Một request chậm và một request thường

```bash
docker compose exec thanh-toan sh -c "echo 0.8 > /tmp/cham"
curl -s -X POST "http://127.0.0.1:8080/orders?sp=9" \
  -H "X-Request-ID: mau-cham"
echo
docker compose exec thanh-toan sh -c "echo 0 > /tmp/cham"
curl -s "http://127.0.0.1:8080/products" \
  -H "X-Request-ID: mau-thuong" > /dev/null
sleep 25
python3 tr.py $(tid mau-cham)
python3 tr.py $(tid mau-thuong)
```

Request chậm in đủ cây 7 span. Request thường thì `tr.py` báo `HTTP Error 404: Not Found` trong khoảng chín lần trên mười: trace đó đã bị bỏ. Nếu nó in ra cây, nó trúng 10% được giữ.

#### Bước 4. Đếm xem bớt được bao nhiêu

```bash
curl -s http://127.0.0.1:8888/metrics \
  | grep -E "^otelcol_.*(accepted_spans|sent_spans|global_count)" \
  | sed -E 's/service_[a-z_]+="[^"]*",//g'
```

Đọc các số ở cuối dòng. Ở máy thử: nhận `1814` span, gửi đi `303`; giữ `47` trace, bỏ `298`. Log vẫn còn đủ 100%, chỉ trace bị lấy mẫu.

### Tự kiểm tra Lab 3

- [ ] Nói được vì sao phải chờ `decision_wait` rồi mới quyết.
- [ ] Tính được tỷ lệ span bị bỏ từ hai con số của Collector.
- [ ] Trả lời được: chạy hai Collector sau một load balancer thì tail sampling hỏng thế nào?

### Dọn dẹp Lab 1 đến 3

`down -v` xóa container, network và volume. Image ứng dụng có tên riêng nên xóa bằng lệnh thứ hai.

```bash
cd ~/log-lab
docker compose down -v
docker image rm log-lab-app:1.0 grafana/loki:3.7.11 grafana/alloy:v1.23.0 \
  grafana/grafana:13.4.1 jaegertracing/jaeger:2.23.0 \
  otel/opentelemetry-collector-contrib:0.167.0 python:3.14-alpine
unset COMPOSE_FILE OTLP
```

## Nếu bị vướng

| Bạn thấy | Cách xử lý |
|---|---|
| `port is already allocated` | Port đã có chương trình khác giữ. Xem bằng `sudo ss -tlnp`, tắt lab cũ |
| `lq.py` không in gì | Sai thời gian (nó chỉ nhìn 15 phút gần nhất), hoặc Alloy chưa đọc được: `docker compose logs alloy` |
| `lq.py` báo `Connection refused` | Loki chưa lên. Chờ 30 giây, rồi `docker compose logs loki` |
| `tid` in ra trống | Chưa bật tracing, hoặc hỏi quá sớm. Chờ vài giây rồi gọi lại |
| `tr.py` báo `404` ngay sau request | Span gửi theo lô, chờ thêm. Ở Lab 3 thì có thể trace đã bị bỏ |
| Lệnh `docker compose` quên mất Jaeger | Cửa sổ mới chưa `export COMPOSE_FILE` |
| Grafana bị tắt giữa chừng | Thiếu RAM. `docker compose ps -a`, `free -m`, tắt bớt thứ khác rồi `docker compose up -d` |

## Phần 2. Quiz nhanh

Mỗi câu có một đáp án đúng, bảy câu cho mỗi bài. Làm hết rồi mới mở đáp án.

### Câu 1

Đêm qua shop-api được deploy lại lúc 21:00. Sáng nay sếp hỏi vì sao đơn lúc 20:15 lỗi. Log chỉ được xem bằng `docker logs` trên máy. Điều gì dễ xảy ra nhất?

- **A.** Docker giữ log của mọi container cũ vĩnh viễn
- **B.** Log của container cũ đã mất cùng container đó
- **C.** Container mới tự chép log của container cũ sang
- **D.** Log vẫn còn nguyên trong image đã deploy

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** File log gắn với container. Thay container là mất, nên log phải được gửi ra ngoài ngay khi sinh ra. ([Bài 03 trang 4](../slides/03-centralized-logging.pdf))

</details>

### Câu 2

Khách gõ sai mật khẩu ba lần. Ứng dụng từ chối đúng như thiết kế. Nên ghi ở level nào, và ghi gì?

- **A.** ERROR, kèm mật khẩu đã thử để điều tra
- **B.** CRITICAL, vì đây là dấu hiệu bị tấn công
- **C.** INFO hoặc WARNING, có mã người dùng, không có mật khẩu
- **D.** Không ghi gì, vì hệ thống không hỏng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Hệ thống chạy đúng nên không phải ERROR. Vẫn đáng ghi để phát hiện dò mật khẩu, và tuyệt đối không ghi mật khẩu. ([Bài 03 trang 10](../slides/03-centralized-logging.pdf))

</details>

### Câu 3

Alloy đã che email thành `***` trước khi gửi vào Loki. Đồng nghiệp nói: “Vậy là xong chuyện dữ liệu cá nhân”. Chỗ nào chưa xong?

- **A.** File log của container trên máy vẫn còn email đầy đủ
- **B.** Loki tự khôi phục lại email từ structured metadata
- **C.** Email chỉ bị che trên Grafana, trong Loki vẫn nguyên
- **D.** Che dữ liệu làm mất luôn cả dòng log

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Agent che bản gửi đi, không sửa file mà ứng dụng đã ghi ra. Cách chắc nhất là không ghi ngay từ code. ([Bài 03 trang 12](../slides/03-centralized-logging.pdf))

</details>

### Câu 4

Một đội đưa `order_id` lên làm label của Loki để tìm đơn cho nhanh. Sau một tuần, truy vấn nào cũng chậm. Vì sao?

- **A.** Loki không cho lọc theo mã đơn hàng
- **B.** Label làm Loki lập chỉ mục toàn bộ nội dung dòng log
- **C.** Dòng log có label thì không được nén
- **D.** Mỗi mã đơn tạo một stream riêng, vô số khối tí hon

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Mỗi bộ label là một stream. Giá trị nhiều thì để trong nội dung hoặc structured metadata. ([Bài 03 trang 22](../slides/03-centralized-logging.pdf))

</details>

### Câu 5

Bạn đặt `retention_period: 72h` trong Loki. Một tuần sau, log của cả tuần vẫn còn và ổ đĩa sắp đầy. Thiếu gì?

- **A.** Phải khởi động lại Alloy sau mỗi 72 giờ
- **B.** Chưa bật compactor với `retention_enabled`
- **C.** Phải xóa label `level`
- **D.** Loki không hỗ trợ xóa log theo hạn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Compactor là thứ thực hiện việc xóa. Thiếu nó thì hạn giữ không có tác dụng. ([Bài 03 trang 25](../slides/03-centralized-logging.pdf))

</details>

### Câu 6

Khách gửi ảnh trang báo lỗi có mã `X-Request-ID`. Cách tìm nhanh nhất toàn bộ chuyện đã xảy ra là gì?

- **A.** Lọc mọi dịch vụ theo `request_id` đó
- **B.** SSH vào từng máy rồi `grep` theo giờ khách kể
- **C.** Xem dashboard CPU quanh thời điểm đó
- **D.** Bật DEBUG rồi nhờ khách thử lại

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Mã được gửi kèm sang mọi dịch vụ phía sau, nên một câu truy vấn gom đủ các dòng liên quan. ([Bài 03 trang 11](../slides/03-centralized-logging.pdf))

</details>

### Câu 7

Cửa hàng có ba người, một máy 4 GB, đã dùng Grafana. Chủ yếu cần xem log lỗi của một dịch vụ trong vài giờ. Chọn gì hợp nhất?

- **A.** Cụm Elasticsearch ba node và Logstash
- **B.** Kafka, Logstash, Elasticsearch và Kibana
- **C.** Alloy, Loki và Grafana đang có
- **D.** Giữ log trên máy, mỗi người tự SSH vào xem

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Loki chỉ lập chỉ mục label nên nhẹ, đủ cho việc xem theo dịch vụ và khoảng giờ, và không phải học thêm giao diện. ([Bài 03 trang 26](../slides/03-centralized-logging.pdf))

</details>

### Câu 8

Trace của một request 2 giây có 20 span gọi database, cái này xong cái kia mới bắt đầu, mỗi cái 90 ms. Nên làm gì trước?

- **A.** Tăng timeout lên 5 giây
- **B.** Mua máy database mạnh hơn
- **C.** Lấy mẫu ít lại cho đỡ rối
- **D.** Gộp truy vấn, hoặc chạy song song

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Bậc thang là gọi lần lượt. Từng câu không chậm, cái chậm là số lần đi về. ([Bài 04 trang 7](../slides/04-distributed-tracing.pdf))

</details>

### Câu 9

Span của `kho-api` dài 800 ms, các span con cộng lại chỉ 20 ms. Kết luận nào đúng?

- **A.** 780 ms nằm trong việc của kho-api mà chưa span nào che
- **B.** Jaeger tính sai thời gian của span cha
- **C.** Database chậm, vì đó là nơi mọi request đi qua
- **D.** Mạng giữa shop-api và kho-api chậm

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Thời gian cha trừ các con là việc của chính nó: code tính toán, chờ khóa, hoặc lời gọi chưa được instrument. ([Bài 04 trang 7](../slides/04-distributed-tracing.pdf))

</details>

### Câu 10

Sau khi thêm một proxy giữa shop-api và kho-api, mỗi request đột nhiên thành hai trace rời nhau. Kiểm tra gì trước?

- **A.** Đồng hồ của máy chạy proxy
- **B.** Tỷ lệ sampling của Jaeger
- **C.** Proxy có xóa header nào không
- **D.** Phiên bản của database

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Ngữ cảnh đi bằng header. Proxy xóa nó thì dịch vụ phía sau tự mở trace mới. ([Bài 04 trang 11](../slides/04-distributed-tracing.pdf))

</details>

### Câu 11

Bạn bật auto-instrumentation nhưng quên đặt `OTEL_SERVICE_NAME`. Trên Jaeger sẽ thấy gì?

- **A.** Không có span nào được gửi
- **B.** Span hiện dưới tên `unknown_service`
- **C.** Ứng dụng không khởi động được
- **D.** Tên được lấy theo tên container

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** SDK dùng tên mặc định bắt đầu bằng unknown_service. Dữ liệu vẫn tới, nhưng các dịch vụ lẫn vào nhau. ([Bài 04 trang 15](../slides/04-distributed-tracing.pdf))

</details>

### Câu 12

Hệ thống giữ trace bằng head sampling 2%. Một lỗi hiếm xảy ra 50 lần một ngày, mà hầu như không tìm được trace nào của nó. Đổi gì?

- **A.** Lưu trace lâu hơn, cả năm
- **B.** Chuyển sang gửi bằng gRPC
- **C.** Giảm còn 1% cho đỡ nhiễu
- **D.** Tail sampling, giữ mọi trace lỗi

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Head sampling quyết trước khi biết kết quả. 2% của 50 chỉ còn khoảng 1. Tail sampling nhìn cả trace rồi mới quyết. ([Bài 04 trang 20](../slides/04-distributed-tracing.pdf))

</details>

### Câu 13

Đơn hàng được đẩy vào hàng đợi, worker xử lý 5 phút sau. Muốn trace của worker nối với request đặt hàng thì làm gì?

- **A.** Cho worker dùng cùng tên service với shop-api
- **B.** Gắn `traceparent` vào message rồi đọc ra ở worker
- **C.** Tăng `decision_wait` của Collector lên 5 phút
- **D.** Ghi mã đơn hàng vào tên span

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Hàng đợi không tự mang ngữ cảnh nếu không được instrument. Bên gửi inject, bên nhận extract. ([Bài 04 trang 12](../slides/04-distributed-tracing.pdf))

</details>

### Câu 14

Code bắt được lỗi thanh toán, trả về 502 cho khách, nhưng span `tao-don-hang` tự tạo lại không đỏ. Vì sao?

- **A.** Lỗi đã được bắt, phải tự đặt trạng thái Error cho span
- **B.** Span tự tạo không bao giờ có trạng thái
- **C.** Jaeger chỉ tô đỏ lỗi của database
- **D.** Collector đã xóa trạng thái khi gom lô

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Exception đã được xử lý thì không thoát ra khỏi khối with, nên span không biết. Gọi span.set_status. ([Bài 04 trang 16](../slides/04-distributed-tracing.pdf))

</details>

---

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
