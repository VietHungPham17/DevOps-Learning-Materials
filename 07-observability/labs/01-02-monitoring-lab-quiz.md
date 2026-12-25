# Lab & Quiz Bài 01-02: Monitoring, Prometheus và Grafana

> Bản PDF để in: [01-02-monitoring-lab-quiz.pdf](01-02-monitoring-lab-quiz.pdf) | Bài giảng: [Bài 01](../notes/01-monitoring-and-alerting.md), [Bài 02](../notes/02-prometheus-grafana.md) | [Mục lục Module 7](../README.md)

Lab 1 dùng giấy bút và một script nhỏ để quyết định đo gì, báo gì. Lab 2 dựng hệ thống đo thật. Lab 3 làm hỏng shop-api rồi xem cảnh báo có kêu đúng lúc không.

| Phần | Nội dung | Thời gian |
|---|---|---|
| Lab 1 | Thiết kế SLO, error budget và bộ cảnh báo từ số liệu 30 ngày | 50 phút |
| Lab 2 | Dựng Prometheus, Grafana, node_exporter và shop-api có metric | 60 phút |
| Lab 3 | Viết cảnh báo, gây sự cố, thử silence, viết postmortem | 60 phút |
| Quiz | 14 câu trắc nghiệm | 20 phút |

> [!WARNING]
> Làm trên máy `lab01`, đừng làm trên server thật. Lab 2 và 3 cần Docker và Docker Compose (Module 4), khoảng 1 GB RAM trống, 4 GB ổ đĩa trống, và tải về khoảng 700 MB image. Mạng chậm thì chạy bước tải trước khi ăn cơm.

> [!TIP]
> Trong `nano`: Ctrl+O rồi Enter để lưu, Ctrl+X để thoát. Lệnh `docker` báo **permission denied** thì thêm `sudo` ở trước.

---

## Phần 1. Bài lab thực hành

### Lab 1. Từ một bảng số tới bộ cảnh báo

**Mục tiêu:** tự đặt SLO cho shop-api, tính error budget, rồi thử từng luật cảnh báo trên một sự cố đã xảy ra để biết luật nào đáng giữ.

**Bối cảnh.** Bạn vừa nhận shop-api. Có số liệu 30 ngày và số liệu chi tiết của một tối có sự cố (ngày 17). Hiện tại chỉ có một cảnh báo: CPU trên 80%. Số liệu do khóa học dựng ra, mô phỏng một shop nhỏ.

**Chuẩn bị**

- [ ] Có Python 3: `python3 --version`. Không cần cài thêm thư viện.
- [ ] Đã đọc Bài 01, nhất là phần SLO và burn rate.
- [ ] Một tờ giấy và máy tính cầm tay cho bước 2.

#### Bước 1. Tạo hai file số liệu

```bash
mkdir -p ~/slo-lab
cd ~/slo-lab
```

Tạo file `ngay.csv` bằng `nano ngay.csv`. Mỗi dòng là một ngày: tổng request, số request lỗi 5xx, số request chậm hơn 300 ms, và mức CPU cao nhất trong ngày.

```csv
ngay,tong,loi_5xx,cham_300ms,cpu_max
1,118080,26,712,90
2,118070,32,521,95
3,118710,27,681,59
4,118020,17,611,94
5,120010,27,584,90
6,148750,34,646,83
7,151080,19,616,86
8,119640,31,564,92
9,122220,26,661,65
10,113320,15,616,64
11,123870,37,724,94
12,115970,29,594,83
13,141080,36,688,96
14,143980,19,581,93
15,113280,17,679,90
16,117260,29,577,92
17,119960,2300,551,68
18,116580,14,571,84
19,114700,28,461,90
20,150630,22,787,65
21,146840,43,835,89
22,120110,16,591,86
23,113280,31,2411,83
24,115510,22,2485,59
25,113720,16,2108,67
26,116770,20,2209,92
27,148520,18,3181,85
28,152760,31,3448,85
29,119940,21,2563,94
30,115290,29,2239,89
```

Tạo file `su-co.csv` bằng `nano su-co.csv`. Mỗi dòng là 5 phút của tối ngày 17.

```csv
gio,tong,loi_5xx,cpu
19:30,1053,0,44
19:35,942,1,38
19:40,1061,0,41
19:45,1030,0,45
19:50,1005,0,39
19:55,962,0,46
20:00,948,0,41
20:05,934,112,31
20:10,941,225,32
20:15,953,313,36
20:20,1063,324,31
20:25,1051,344,31
20:30,949,274,31
20:35,949,298,36
20:40,963,280,36
20:45,1051,94,31
20:50,1057,0,44
20:55,1027,0,39
21:00,950,1,39
21:05,995,0,43
21:10,1029,0,45
21:15,1042,0,46
21:20,951,0,46
21:25,937,0,39
21:30,1053,1,39
21:35,1057,0,45
21:40,995,0,43
21:45,1007,1,41
21:50,1062,1,43
21:55,1043,0,41
```

Kiểm tra đã dán đủ dòng chưa, tính cả dòng tiêu đề:

```bash
wc -l ngay.csv su-co.csv
```

```text
 31 ngay.csv
 31 su-co.csv
 62 total
```

#### Bước 2. Tính tay trước

Tổng cả 30 ngày là 3.767.950 request, trong đó 3.032 request lỗi 5xx. Viết ra giấy:

1. SLI "không lỗi" của 30 ngày là bao nhiêu phần trăm?
2. Đặt SLO 99,9% thì ngân sách là bao nhiêu request?
3. Đã dùng hết bao nhiêu phần trăm ngân sách?
4. Riêng tối ngày 17 hỏng 2.264 request, tức bao nhiêu phần trăm ngân sách?

#### Bước 3. Để script tính lại

Tạo file `slo.py`:

```python
import csv

SLO = {"loi_5xx": 99.9, "cham_300ms": 99.0}    # % request phải tốt
days = [{k: int(v) for k, v in row.items()}
        for row in csv.DictReader(open("ngay.csv"))]
total = sum(d["tong"] for d in days)
print(f"30 ngày, {total:,} request")

for col, slo in SLO.items():
    allowed = (100 - slo) / 100                # phần được phép hỏng
    bad = sum(d[col] for d in days)
    budget = total * allowed
    last7 = days[-7:]
    burn = (sum(d[col] for d in last7) / sum(d["tong"] for d in last7)
            / allowed)
    worst = max(days, key=lambda d: d[col])
    print(f"\n{col}: mục tiêu {slo}%")
    print(f"  SLI               {100 - bad / total * 100:.3f}%")
    print(f"  ngân sách         {budget:,.0f} request")
    print(f"  đã dùng           {bad:,} ({bad / budget:.0%})")
    print(f"  ngày xấu nhất     ngày {worst['ngay']}, {worst[col]:,} request")
    print(f"  burn rate 7 ngày  {burn:.1f}")

noisy = [d["ngay"] for d in days if d["cpu_max"] > 80]
print(f"\nLuật 'CPU > 80%' sẽ kêu {len(noisy)} trong 30 ngày")
```

```bash
python3 slo.py
```

```text
30 ngày, 3,767,950 request

loi_5xx: mục tiêu 99.9%
  SLI               99.920%
  ngân sách         3,768 request
  đã dùng           3,032 (80%)
  ngày xấu nhất     ngày 17, 2,300 request
  burn rate 7 ngày  0.2

cham_300ms: mục tiêu 99.0%
  SLI               99.085%
  ngân sách         37,680 request
  đã dùng           34,495 (92%)
  ngày xấu nhất     ngày 28, 3,448 request
  burn rate 7 ngày  2.1

Luật 'CPU > 80%' sẽ kêu 23 trong 30 ngày
```

Python in số kiểu Mỹ: `3,768` là ba nghìn bảy trăm sáu mươi tám. So với kết quả tính tay, rồi trả lời ba câu:

1. SLO nào đang đáng lo hơn, dù cả hai đều còn ngân sách?
2. Nếu đặt SLO 99,95% cho lỗi 5xx thì tháng này đạt hay trượt? Sửa số trong `slo.py` rồi chạy lại.
3. Cảnh báo CPU kêu 23 lần. Ngày 17 nó có kêu không?

#### Bước 4. Cho luật cảnh báo thi trên sự cố cũ

Script dưới đây chạy lại tối ngày 17 với ba luật và cho biết luật nào bật, lúc nào. Tạo file `thu-canh-bao.py`:

```python
import csv

LIMIT = 14.4 * 0.001                           # burn rate 14,4 với SLO 99,9%
rows = list(csv.DictReader(open("su-co.csv")))

def ratio(i, n):                               # tỷ lệ lỗi của n ô gần nhất
    part = rows[max(0, i - n + 1): i + 1]
    return (sum(int(r["loi_5xx"]) for r in part)
            / sum(int(r["tong"]) for r in part))

RULES = {
    "CPU > 80%": lambda i: int(rows[i]["cpu"]) > 80,
    "1 giờ": lambda i: ratio(i, 12) > LIMIT,
    "1 giờ và 5 phút": lambda i: ratio(i, 12) > LIMIT and ratio(i, 1) > LIMIT,
}

def end_of(i):                                 # ô 20:05 đo xong lúc 20:10
    h, m = map(int, rows[i]["gio"].split(":"))
    return f"{(h * 60 + m + 5) // 60:02d}:{(m + 5) % 60:02d}"

for name, rule in RULES.items():
    on, log = False, []
    for i in range(len(rows)):
        if rule(i) != on:
            on = not on
            log.append(("bật " if on else "tắt ") + end_of(i))
    print(f"{name:16} {', '.join(log) or 'không kêu lần nào'}"
          + (" (tới hết dữ liệu vẫn chưa tắt)" if on else ""))
```

```bash
python3 thu-canh-bao.py
```

```text
CPU > 80%        không kêu lần nào
1 giờ            bật 20:15, tắt 21:45
1 giờ và 5 phút  bật 20:15, tắt 20:55
```

Lỗi bắt đầu lúc 20:05 và hết lúc 20:50. Giờ thử hạ ngưỡng xuống burn rate 1 để xem bắt sớm hơn thì trả giá gì:

```bash
sed 's/14.4 \* 0.001/1 * 0.001/' thu-canh-bao.py > thu-burn-1.py
python3 thu-burn-1.py
```

```text
CPU > 80%        không kêu lần nào
1 giờ            bật 20:10, tắt 21:50
1 giờ và 5 phút  bật 20:10, tắt 20:55, bật 21:05, tắt 21:10
```

Luật thứ ba bật sớm hơn 5 phút, nhưng kêu thêm một lần lúc 21:05 chỉ vì **một** request lỗi. Nửa đêm bị gọi dậy vì một request là cách nhanh nhất để cả đội tắt chuông.

#### Bước 5. Viết bản thiết kế

Chép khung dưới vào `thiet-ke.md` rồi điền. Mỗi cảnh báo phải nói được: khách bị gì, ai làm gì, mở runbook nào.

```markdown
# Thiết kế giám sát shop-api

## SLO
| SLI | Tốt nghĩa là | Đo ở đâu | SLO 30 ngày | Ngân sách |
|---|---|---|---|---|
| | | | | |

Hết ngân sách thì: ...

## Cảnh báo
| Tên | Điều kiện | Mức | Việc đầu tiên phải làm |
|---|---|---|---|
| | | | |

## Cảnh báo sẽ xóa, và vì sao
```

**Bảng tự chấm (10 điểm)**

| Tiêu chí | Điểm |
|---|---|
| Tính tay đúng cả bốn câu ở bước 2 | 2 |
| Có SLI cho lỗi và cho độ trễ, ghi rõ đo ở đâu, bỏ `/health` ra | 2 |
| Có câu "hết ngân sách thì làm gì", và là việc làm được thật | 1 |
| Luật page dùng burn rate với hai cửa sổ | 2 |
| Có luật mức ticket bắt được chuyện chậm dần từ ngày 23 | 1 |
| Xóa hoặc đổi luật CPU, có lý do kèm con số | 1 |
| Cảnh báo nào cũng có việc đầu tiên phải làm | 1 |

<details>
<summary>Xem đáp án bước 2, bước 3 và bài mẫu</summary>

**Bước 2.**

1. 100 − 3.032 / 3.767.950 × 100 = **99,92%**.
2. 3.767.950 × 0,1% = **3.768 request**.
3. 3.032 / 3.768 = **80%**.
4. 2.264 / 3.768 = **60%**, chỉ trong 45 phút.

**Bước 3.**

1. Độ trễ. Ngân sách đã dùng 92%, và burn rate 7 ngày gần nhất là 2,1, tức vẫn đang hao gấp đôi mức cho phép. Còn 3.185 request, mỗi ngày mất khoảng 2.600, nên hơn một ngày nữa là hết. Lỗi 5xx dùng 80% nhưng đã yên từ sau ngày 17.
2. Trượt: ngân sách chỉ còn 1.884 request, đã dùng 161%.
3. Không. Ngày 17 CPU cao nhất là 68%, còn trong lúc sự cố chỉ 31 đến 36%.

**Bài mẫu**

| SLI | Tốt nghĩa là | Đo ở đâu | SLO 30 ngày | Ngân sách |
|---|---|---|---|---|
| Không lỗi | Mã trả về không phải 5xx, trừ `/health` | nginx | 99,9% | 3.768 request |
| Đủ nhanh | Trả lời trong 300 ms | nginx | 99% | 37.680 request |

Hết ngân sách thì: dừng tính năng mới, chỉ deploy bản sửa lỗi, tới khi 30 ngày gần nhất đạt lại mục tiêu.

| Tên | Điều kiện | Mức | Việc đầu tiên phải làm |
|---|---|---|---|
| Lỗi 5xx đốt ngân sách nhanh | Burn rate trên 14,4 trong cả 1 giờ và 5 phút | Page | Xem có vừa deploy không, có thì quay về bản cũ |
| Lỗi hoặc chậm kéo dài | Burn rate trên 1 trong cả 3 ngày và 6 giờ | Ticket | So độ trễ trước và sau từng lần deploy |
| shop-api không trả lời | Hộp đen gọi hỏng 2 phút liền | Page | Xem container còn chạy không, đọc log cuối |
| Ổ đĩa sắp đầy | Theo đà này thì đầy trong 4 giờ | Ticket | Tìm thư mục lớn nhất, dọn log cũ |

Xóa luật CPU trên 80%: 30 ngày kêu 23 lần, không lần nào khách bị ảnh hưởng, và im đúng tối có sự cố. Giữ biểu đồ CPU trên dashboard để tra nguyên nhân.

</details>

**Tự kiểm tra**

- [ ] Giải thích được vì sao luật "1 giờ" tắt muộn hơn luật "1 giờ và 5 phút" tới 50 phút.
- [ ] Đổi được một câu nói như "99,9%" ra số phút và số request.
- [ ] Bản thiết kế được từ 7 điểm trở lên.

**Dọn dẹp:** không có gì chạy nền. Giữ thư mục `~/slo-lab` để so với số đo thật ở Lab 2.

---

### Lab 2. Dựng Prometheus và Grafana cho shop-api

**Mục tiêu:** một lệnh dựng xong cả hệ thống đo, viết được PromQL từ câu dễ tới câu khó, và có dashboard nằm trong file chứ không phải bấm tay.

**Chuẩn bị**

- [ ] `docker compose version` in ra v2 trở lên.
- [ ] Còn chỗ: `free -m` có cột available trên 1000, `df -h /` còn trên 4 GB.
- [ ] Bốn port còn trống: `sudo ss -tlnp | grep -E ":(3000|8080|9090|9093) "` không in ra gì.

Cả hệ thống nằm trong một thư mục:

```text
monitoring-lab/
├── .env                  mật khẩu Grafana, không đưa vào Git
├── compose.yaml
├── shop-api/             app.py, khach.py, Dockerfile
├── prometheus/           prometheus.yml, rules/ghi-san.yml
└── grafana/              provisioning/, dashboards/shop-api.json
```

#### Bước 1. Tạo thư mục và mật khẩu

```bash
mkdir -p ~/monitoring-lab
cd ~/monitoring-lab
mkdir -p shop-api prometheus/rules grafana/dashboards
mkdir -p grafana/provisioning/datasources grafana/provisioning/dashboards
echo "GRAFANA_PASSWORD=$(openssl rand -hex 12)" > .env
chmod 600 .env
```

#### Bước 2. shop-api có metric, và một đám khách giả

`shop-api/app.py`. Phần đáng đọc là ba dòng khai báo metric ở đầu và hai dòng ghi số trong `do_GET`:

```python
import json, os, random, time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from prometheus_client import (CONTENT_TYPE_LATEST, Counter, Gauge,
                               Histogram, generate_latest)

REQS = Counter("http_requests_total", "Số request đã trả lời",
               ["route", "code"])
SECS = Histogram("http_request_duration_seconds", "Thời gian xử lý",
                 ["route"], buckets=[.025, .05, .1, .2, .3, .5, 1, 2.5])
BUSY = Gauge("http_requests_in_progress", "Số request đang xử lý")
REQS.labels("/products", "500")      # tạo sẵn, bắt đầu từ 0

PRODUCTS = [{"id": 1, "name": "Áo thun", "price": 150000},
            {"id": 2, "name": "Giày", "price": 890000}]

def fail_rate():
    try:                             # file này chỉ có khi bạn gây sự cố
        return float(open("/tmp/ty-le-loi").read())
    except (OSError, ValueError):
        return 0.0

def handle(path):
    if path != "/products":
        return 404, "khac", {"error": "not found"}
    time.sleep(min(random.lognormvariate(-2.6, 0.6), 2.4))
    if random.random() < fail_rate():
        return 500, path, {"error": "database timeout"}
    return 200, path, PRODUCTS

class Shop(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/metrics":
            return self.reply(200, generate_latest(), CONTENT_TYPE_LATEST)
        if self.path == "/health":
            return self.reply(200, b'{"status": "ok"}\n')
        start = time.perf_counter()
        with BUSY.track_inprogress():
            code, route, data = handle(self.path)
        SECS.labels(route).observe(time.perf_counter() - start)
        REQS.labels(route, str(code)).inc()
        self.reply(code, json.dumps(data, ensure_ascii=False).encode())

    def reply(self, code, body, kind="application/json; charset=utf-8"):
        self.send_response(code)
        self.send_header("Content-Type", kind)
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *args):
        pass

port = int(os.environ.get("PORT", "8080"))
ThreadingHTTPServer(("0.0.0.0", port), Shop).serve_forever()
```

`shop-api/khach.py`, năm khách bấm liên tục, thỉnh thoảng mở một trang đã xóa:

```python
import random, threading, time
from urllib.error import URLError
from urllib.request import urlopen

def buy():
    while True:
        path = "/products" if random.random() < .95 else "/trang-cu"
        try:
            urlopen("http://shop-api:8080" + path, timeout=3).read()
        except (URLError, OSError):
            pass                     # khách gặp lỗi thì lát sau thử lại
        time.sleep(random.uniform(.2, .5))

for _ in range(5):
    threading.Thread(target=buy).start()
```

`shop-api/Dockerfile`:

```dockerfile
FROM python:3.14-alpine
RUN pip install --no-cache-dir prometheus-client==0.27.0
WORKDIR /app
COPY app.py khach.py ./
USER nobody
CMD ["python", "-u", "app.py"]
```

#### Bước 3. Nói cho Prometheus biết đi lấy số ở đâu

`prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 5s                # lab cho nhanh, đi làm thường 15s đến 60s
  evaluation_interval: 5s

rule_files:
  - rules/*.yml

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: shop-api
    static_configs:
      - targets: ["shop-api:8080"]

  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]
        labels:
          may: lab01
```

`prometheus/rules/ghi-san.yml` tính sẵn tỷ lệ lỗi cho dashboard và cảnh báo dùng chung:

```yaml
groups:
  - name: shop-api-ghi-san
    rules:
      - record: job:http_requests:rate1m
        expr: sum by (job) (rate(http_requests_total[1m]))

      - record: job:http_errors:ratio_rate1m
        expr: |
          sum by (job) (rate(http_requests_total{code=~"5.."}[1m]))
            / sum by (job) (rate(http_requests_total[1m]))

      - record: job:http_errors:ratio_rate5m
        expr: |
          sum by (job) (rate(http_requests_total{code=~"5.."}[5m]))
            / sum by (job) (rate(http_requests_total[5m]))

      - record: job:http_errors:ratio_rate30m
        expr: |
          sum by (job) (rate(http_requests_total{code=~"5.."}[30m]))
            / sum by (job) (rate(http_requests_total[30m]))
```

#### Bước 4. compose.yaml

Mọi port chỉ mở ở `127.0.0.1`, vì Prometheus không có mật khẩu.

```yaml
services:
  shop-api:
    build: ./shop-api
    init: true                       # để lệnh stop tắt được ngay
    ports: ["127.0.0.1:8080:8080"]
    mem_limit: 96m
    restart: unless-stopped

  khach:                             # giả làm khách, khoảng 10 request mỗi giây
    build: ./shop-api
    command: python -u khach.py
    init: true
    mem_limit: 96m
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:v1.13.1
    command: --path.rootfs=/host
    pid: host
    volumes: ["/:/host:ro,rslave"]
    mem_limit: 64m
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:v3.17.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=3d
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prom-data:/prometheus
    ports: ["127.0.0.1:9090:9090"]
    mem_limit: 384m
    restart: unless-stopped

  grafana:
    image: grafana/grafana:13.4.1
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD:?hãy tạo file .env}
      GF_PLUGINS_PREINSTALL_DISABLED: "true"   # khỏi tải plugin lúc bật
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/dashboards:ro
      - grafana-data:/var/lib/grafana
    ports: ["127.0.0.1:3000:3000"]
    mem_limit: 512m
    restart: unless-stopped

volumes:
  prom-data:
  grafana-data:
```

#### Bước 5. Dashboard nằm trong file

`grafana/provisioning/datasources/prometheus.yml`:

```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prom
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    jsonData:
      timeInterval: 5s               # bằng scrape_interval
```

`grafana/provisioning/dashboards/shop.yml`:

```yaml
apiVersion: 1
providers:
  - name: shop
    folder: Shop
    type: file
    options:
      path: /dashboards
```

`grafana/dashboards/shop-api.json`, năm ô và một biến `route`:

```json
{
  "uid": "shop-api",
  "title": "shop-api",
  "schemaVersion": 41,
  "refresh": "5s",
  "time": {"from": "now-15m", "to": "now"},
  "templating": {"list": [{
    "name": "route",
    "label": "Đường dẫn",
    "type": "query",
    "datasource": {"type": "prometheus", "uid": "prom"},
    "query": "label_values(http_requests_total, route)",
    "refresh": 2,
    "includeAll": true,
    "multi": true,
    "current": {"text": "All", "value": "$__all"}
  }]},
  "panels": [
    {
      "id": 1,
      "title": "Tỷ lệ lỗi 5 phút qua",
      "type": "stat",
      "datasource": {"type": "prometheus", "uid": "prom"},
      "gridPos": {"x": 0, "y": 0, "w": 6, "h": 5},
      "fieldConfig": {"defaults": {"unit": "percentunit", "min": 0, "decimals": 2, "thresholds": {"mode": "absolute", "steps": [{"color": "green", "value": null}, {"color": "red", "value": 0.0144}]}}, "overrides": []},
      "description": "SLO: không quá 0,1%. Runbook: runbooks/loi-5xx.md",
      "targets": [
        {"refId": "A", "expr": "job:http_errors:ratio_rate5m{job=\"shop-api\"}", "legendFormat": "lỗi"}
      ]
    },
    {
      "id": 2,
      "title": "Request mỗi giây, theo mã trả về",
      "type": "timeseries",
      "datasource": {"type": "prometheus", "uid": "prom"},
      "gridPos": {"x": 6, "y": 0, "w": 18, "h": 10},
      "fieldConfig": {"defaults": {"unit": "reqps", "min": 0}, "overrides": []},
      "targets": [
        {"refId": "A", "expr": "sum by (code) (rate(http_requests_total{route=~\"$route\"}[1m]))", "legendFormat": "{{code}}"}
      ]
    },
    {
      "id": 3,
      "title": "shop-api đang sống?",
      "type": "stat",
      "datasource": {"type": "prometheus", "uid": "prom"},
      "gridPos": {"x": 0, "y": 5, "w": 6, "h": 5},
      "fieldConfig": {"defaults": {"unit": "none", "min": 0}, "overrides": []},
      "description": "1 là Prometheus lấy được số, 0 là không",
      "targets": [
        {"refId": "A", "expr": "up{job=\"shop-api\"}", "legendFormat": "up"}
      ]
    },
    {
      "id": 4,
      "title": "Độ trễ: p50, p95, p99",
      "type": "timeseries",
      "datasource": {"type": "prometheus", "uid": "prom"},
      "gridPos": {"x": 0, "y": 10, "w": 12, "h": 9},
      "fieldConfig": {"defaults": {"unit": "s", "min": 0}, "overrides": []},
      "targets": [
        {"refId": "A", "expr": "histogram_quantile(0.5, sum by (le) (rate(http_request_duration_seconds_bucket{route=~\"$route\"}[5m])))", "legendFormat": "p50"},
        {"refId": "B", "expr": "histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{route=~\"$route\"}[5m])))", "legendFormat": "p95"},
        {"refId": "C", "expr": "histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{route=~\"$route\"}[5m])))", "legendFormat": "p99"}
      ]
    },
    {
      "id": 5,
      "title": "CPU và RAM của lab01",
      "type": "timeseries",
      "datasource": {"type": "prometheus", "uid": "prom"},
      "gridPos": {"x": 12, "y": 10, "w": 12, "h": 9},
      "fieldConfig": {"defaults": {"unit": "percentunit", "min": 0, "max": 1}, "overrides": []},
      "targets": [
        {"refId": "A", "expr": "1 - avg(rate(node_cpu_seconds_total{mode=\"idle\"}[1m]))", "legendFormat": "CPU"},
        {"refId": "B", "expr": "1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes", "legendFormat": "RAM"}
      ]
    }
  ]
}
```

#### Bước 6. Kiểm tra rồi bật

```bash
docker compose config -q && echo "compose.yaml OK"
docker compose pull --ignore-buildable
docker compose run --rm --no-deps --entrypoint promtool prometheus \
  check config /etc/prometheus/prometheus.yml
```

```text
compose.yaml OK
...
Checking /etc/prometheus/prometheus.yml
  SUCCESS: 1 rule files found
 SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax

Checking /etc/prometheus/rules/ghi-san.yml
  SUCCESS: 4 rules found
```

```bash
docker compose up -d --build
docker compose ps --format "table {{.Service}}\t{{.State}}"
```

```text
SERVICE         STATE
grafana         running
khach           running
node-exporter   running
prometheus      running
shop-api        running
```

Xem tận mắt thứ Prometheus sẽ đọc:

```bash
curl -s http://127.0.0.1:8080/metrics | grep ^http_requests_total
```

```text
http_requests_total{code="500",route="/products"} 0.0
http_requests_total{code="200",route="/products"} 43494.0
http_requests_total{code="404",route="khac"} 2304.0
```

#### Bước 7. Năm câu PromQL, từ dễ tới khó

Chờ hai phút cho có số liệu. Tạo một lệnh tắt để hỏi Prometheus ngay trong terminal:

```bash
pq() {
  docker compose exec prometheus \
    promtool query instant http://localhost:9090 "$1"
}
```

**Câu 1.** Prometheus có lấy được số của mọi nơi không? 1 là được, 0 là không.

```bash
pq 'up'
```

```text
up{instance="localhost:9090", job="prometheus"} => 1 @[1798190849.695]
up{instance="node-exporter:9100", job="node", may="lab01"} => 1 @[1798190849.695]
up{instance="shop-api:8080", job="shop-api"} => 1 @[1798190849.695]
```

**Câu 2.** Mỗi giây có bao nhiêu request, chia theo mã trả về? `http_requests_total` chỉ tăng, nên phải qua `rate` mới ra tốc độ.

```bash
pq 'sum by (code) (rate(http_requests_total[1m]))'
```

```text
{code="500"} => 0 @[1798190849.784]
{code="200"} => 11.018181818181818 @[1798190849.784]
{code="404"} => 0.5818181818181818 @[1798190849.784]
```

**Câu 3.** 95% request xong trong bao lâu? Kết quả tính bằng giây.

```bash
pq 'histogram_quantile(0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))'
```

```text
{} => 0.19843171296296294 @[1798190849.878]
```

**Câu 4.** Bao nhiêu phần request xong trong 300 ms? Đây chính là SLI thứ hai của Lab 1.

```bash
pq 'sum(rate(http_request_duration_seconds_bucket{le="0.3"}[5m]))
  / sum(rate(http_request_duration_seconds_count[5m]))'
```

```text
{} => 0.9912100791092879 @[1798190849.96]
```

**Câu 5.** Máy `lab01` đang bận bao nhiêu phần trăm CPU?

```bash
pq '1 - avg by (may) (rate(node_cpu_seconds_total{mode="idle"}[1m]))'
```

```text
{may="lab01"} => 0.2873961344751702 @[1798190850.045]
```

Số của bạn sẽ khác, vì khách giả bấm ngẫu nhiên. Bỏ phần `@[...]` ở cuối, đó là thời điểm hỏi.

**Thử làm sai cho biết.** Hai câu dưới không in ra gì và cũng không báo lỗi. Đoán lý do trước khi mở đáp án:

```bash
pq 'rate(http_requests_total[5s])'
pq 'sum(rate(http_requests_total{status="200"}[1m]))'
```

<details>
<summary>Xem lý do</summary>

- Câu đầu: `rate` cần ít nhất hai lần đo trong khoảng thời gian. Cứ 5 giây mới đo một lần, nên khoảng 5 giây thường chỉ có một điểm. Quy tắc an toàn: khoảng thời gian dài ít nhất **4 lần** `scrape_interval`.
- Câu sau: metric này không có label `status`, tên đúng là `code`. Prometheus coi đó là "không có chuỗi nào khớp" chứ không phải lỗi. Gõ `pq 'http_requests_total'` để xem label thật.

</details>

#### Bước 8. Mở Grafana

Grafana chỉ nghe trong `lab01`, nên từ laptop phải đi qua SSH. Mở một cửa sổ mới **trên laptop**, thay IP cho đúng:

```bash
ssh -L 3000:127.0.0.1:3000 -L 9090:127.0.0.1:9090 an@192.168.1.25
```

Trên `lab01`, xem mật khẩu bằng `cat ~/monitoring-lab/.env`. Mở trình duyệt trên laptop vào `http://localhost:3000`, đăng nhập bằng user `admin`. Vào Dashboards, thư mục Shop, mở **shop-api**.

- Đổi ô **Đường dẫn** sang `/products`: đường 404 biến mất, vì biến `route` được chèn vào câu PromQL.
- Bấm vào tên một ô, chọn Edit để xem câu PromQL phía sau.
- Mở `http://localhost:9090`, vào Status, Target health: ba target đều UP.

#### Bước 9. Khách biến mất, và dashboard sống lại từ file

```bash
docker compose stop khach
sleep 70
pq 'sum by (code) (rate(http_requests_total[1m]))'
pq 'up{job="shop-api"}'
```

`up` vẫn bằng 1 mà lượng request đã về 0. Hệ thống khỏe, nhưng không ai mua được hàng: có thể DNS hỏng, nginx hỏng, hoặc nút bấm trên web hỏng. Đó là lý do phải đo cả traffic. Bật khách lại, rồi xóa hẳn Grafana kèm dữ liệu của nó:

```bash
docker compose start khach
docker compose rm -sf grafana
docker volume rm monitoring-lab_grafana-data
docker compose up -d
```

Đăng nhập lại: dashboard vẫn còn nguyên, vì nó nằm trong file. Mọi thứ bấm tay trong giao diện thì đã mất.

**Tự kiểm tra Lab 2**

- [ ] `pq 'up'` in ra ba dòng, đều bằng 1.
- [ ] Dashboard có số ở cả năm ô.
- [ ] Nói được vì sao không vẽ thẳng `http_requests_total` mà phải qua `rate`.
- [ ] `sudo ss -tlnp | grep -E ":(3000|9090) "` chỉ thấy `127.0.0.1`.

**Dọn dẹp Lab 2:** làm tiếp Lab 3 thì để nguyên. Nghỉ giữa chừng thì `docker compose stop`, quay lại thì `docker compose start`. Không làm Lab 3 thì chạy phần dọn dẹp ở cuối Lab 3.

---

### Lab 3. Làm hỏng thật, xem cảnh báo có kêu không

**Mục tiêu:** viết luật cảnh báo, gửi tới một "điện thoại" giả, gây hai sự cố thật, rồi viết postmortem từ giờ giấc đo được.

**Chuẩn bị**

- [ ] Lab 2 đang chạy, `pq 'up'` đủ ba dòng. Mở cửa sổ mới thì phải dán lại hàm `pq`.
- [ ] Đang đứng trong `~/monitoring-lab`.
- [ ] Hai cửa sổ SSH vào `lab01`: một để gõ lệnh, một để xem chuông kêu.

```bash
mkdir -p alertmanager webhook runbooks
```

#### Bước 1. Bốn luật cảnh báo, kèm bài kiểm tra cho luật

`prometheus/rules/canh-bao.yml`:

```yaml
groups:
  - name: shop-api-canh-bao
    rules:
      - alert: ShopApiDown
        expr: up{job="shop-api"} == 0
        for: 30s
        labels:
          severity: page
        annotations:
          summary: "shop-api không trả lời, khách không mua được hàng"
          runbook: "runbooks/shop-api-down.md"

      - alert: ShopApiDotNganSachNhanh
        expr: |
          job:http_errors:ratio_rate5m{job="shop-api"} > 14.4 * 0.001
            and
          job:http_errors:ratio_rate1m{job="shop-api"} > 14.4 * 0.001
        labels:
          severity: page
        annotations:
          summary: "{{ $value | humanizePercentage }} request bị lỗi 5xx, SLO chỉ cho 0,1%"
          runbook: "runbooks/shop-api-loi-5xx.md"

      - alert: ShopApiDotNganSachCham
        expr: |
          job:http_errors:ratio_rate30m{job="shop-api"} > 3 * 0.001
            and
          job:http_errors:ratio_rate5m{job="shop-api"} > 3 * 0.001
        labels:
          severity: ticket
        annotations:
          summary: "Ngân sách lỗi đang hao nhanh gấp 3, xem trong giờ làm việc"
          runbook: "runbooks/shop-api-loi-5xx.md"

      - alert: OSapDay
        expr: |
          predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[1h], 4 * 3600) < 0
        for: 10m
        labels:
          severity: ticket
        annotations:
          summary: "Ổ / của {{ $labels.may }} sẽ đầy trong 4 giờ nữa"
          runbook: "runbooks/o-dia-day.md"
```

Lab dùng cửa sổ 5 phút và 1 phút để bạn khỏi chờ. Khi đi làm, dùng 1 giờ và 5 phút như Bài 01.

Luật cảnh báo cũng cần test. File `prometheus/kiem-tra-luat.yml` bịa ra số liệu rồi hỏi: lúc này luật có kêu không?

```yaml
rule_files:
  - rules/ghi-san.yml
  - rules/canh-bao.yml
evaluation_interval: 15s

tests:
  - name: 5% lỗi thì báo người trực
    interval: 15s
    input_series:
      - series: 'http_requests_total{job="shop-api", code="200"}'
        values: 0+95x40
      - series: 'http_requests_total{job="shop-api", code="500"}'
        values: 0+5x40
    alert_rule_test:
      - eval_time: 6m
        alertname: ShopApiDotNganSachNhanh
        exp_alerts:
          - exp_labels: {job: shop-api, severity: page}
            exp_annotations:
              summary: "5% request bị lỗi 5xx, SLO chỉ cho 0,1%"
              runbook: runbooks/shop-api-loi-5xx.md

  - name: mất 15 giây rồi về thì im lặng
    interval: 15s
    input_series:
      - series: 'up{job="shop-api", instance="shop-api:8080"}'
        values: 1 1 0 1 1 1 1
    alert_rule_test:
      - eval_time: 45s
        alertname: ShopApiDown
        exp_alerts: []
```

```bash
docker compose exec prometheus \
  promtool test rules /etc/prometheus/kiem-tra-luat.yml
```

```text
Processing test file: /etc/prometheus/kiem-tra-luat.yml
  SUCCESS
```

#### Bước 2. Alertmanager và chiếc điện thoại giả

`alertmanager/alertmanager.yml`:

```yaml
route:
  receiver: phieu-viec               # nơi nhận mặc định
  group_by: [alertname, job]
  group_wait: 10s                    # chờ gom, đi làm thường để 30s
  group_interval: 30s                # đi làm thường để 5m
  repeat_interval: 4h
  routes:
    - matchers: [severity="page"]
      receiver: truc-ca

inhibit_rules:
  - source_matchers: [severity="page"]
    target_matchers: [severity="ticket"]
    equal: [job]

receivers:
  - name: truc-ca
    webhook_configs:
      - url: http://webhook:5001/truc-ca
  - name: phieu-viec
    webhook_configs:
      - url: http://webhook:5001/phieu-viec
```

`webhook/webhook.py`, nhận cảnh báo rồi in ra màn hình:

```python
import json
from datetime import datetime
from http.server import BaseHTTPRequestHandler, HTTPServer

class Hook(BaseHTTPRequestHandler):
    def do_POST(self):
        size = int(self.headers["Content-Length"])
        data = json.loads(self.rfile.read(size))
        for a in data["alerts"]:
            print(datetime.now().strftime("%H:%M:%S"), self.path,
                  a["status"].upper(), a["labels"]["alertname"], "|",
                  a["annotations"]["summary"], flush=True)
        self.send_response(200)
        self.end_headers()

    def log_message(self, *args):
        pass

HTTPServer(("0.0.0.0", 5001), Hook).serve_forever()
```

`compose.override.yaml`. Docker Compose tự ghép file này vào `compose.yaml`, nên không phải sửa file cũ:

```yaml
services:
  alertmanager:
    image: prom/alertmanager:v0.35.1
    command:
      - --config.file=/etc/alertmanager/alertmanager.yml
      - --storage.path=/alertmanager
    volumes:
      - ./alertmanager:/etc/alertmanager:ro
      - am-data:/alertmanager
    ports: ["127.0.0.1:9093:9093"]
    mem_limit: 96m
    restart: unless-stopped

  webhook:                           # đóng vai điện thoại của người trực
    image: python:3.14-alpine
    command: python -u /app/webhook.py
    init: true
    environment: {TZ: Asia/Ho_Chi_Minh}
    volumes: ["./webhook:/app:ro"]
    mem_limit: 64m
    restart: unless-stopped

volumes:
  am-data:
```

#### Bước 3. Nối Prometheus với Alertmanager

```bash
cat >> prometheus/prometheus.yml <<'EOF'

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]
EOF
docker compose up -d
docker compose exec alertmanager \
  amtool check-config /etc/alertmanager/alertmanager.yml
docker compose exec prometheus \
  promtool check config /etc/prometheus/prometheus.yml
docker compose kill -s HUP prometheus
```

Lệnh cuối gửi tín hiệu để Prometheus đọc lại cấu hình, không tắt nó. Compose vẫn in chữ `Killed`, đừng lo. Kiểm tra hai bên đã thấy nhau và luật đã nạp:

```bash
pq 'prometheus_notifications_alertmanagers_discovered'
pq 'sum(prometheus_rule_group_rules)'
```

```text
prometheus_notifications_alertmanagers_discovered{instance="localhost:9090", job="prometheus"} => 1 @[1798190850.135]
{} => 8 @[1798190850.218]
```

**Ở cửa sổ thứ hai**, mở tai nghe chuông và để yên đó:

```bash
cd ~/monitoring-lab
docker compose logs -f --no-log-prefix webhook
```

#### Bước 4. Sự cố A: shop-api tắt hẳn

Ghi lại giờ, rồi tắt:

```bash
date +%T
docker compose stop shop-api
```

Trong lúc chờ, cứ vài giây lại gõ câu này để thấy cảnh báo đi từ `pending` sang `firing`:

```bash
pq 'ALERTS{alertname="ShopApiDown"}'
```

Chưa đầy một phút sau, cửa sổ thứ hai kêu. Bật lại và chờ nó báo hết:

```bash
docker compose start shop-api
```

```text
12:10:08 /truc-ca FIRING ShopApiDown | shop-api không trả lời, khách không mua được hàng
12:10:38 /truc-ca RESOLVED ShopApiDown | shop-api không trả lời, khách không mua được hàng
```

Lần chạy thử của bài: tắt lúc 12:09:25, `pending` từ 12:09:29, `firing` lúc 12:09:59, tin tới lúc 12:10:08, tức 43 giây sau khi tắt. Bật lại lúc 12:10:27, tin `RESOLVED` tới lúc 12:10:38.

#### Bước 5. Sự cố B: một nửa request lỗi 5xx

`up` vẫn bằng 1, container vẫn chạy, chỉ có khách là khổ. Đây là loại sự cố hay gặp hơn nhiều.

```bash
date +%T
docker compose exec shop-api sh -c "echo 0.5 > /tmp/ty-le-loi"
```

Chờ một phút, xem ai đang kêu và ai bị chặn:

```bash
docker compose exec alertmanager amtool alert query \
  --alertmanager.url=http://localhost:9093
docker compose exec alertmanager amtool alert query --inhibited \
  --alertmanager.url=http://localhost:9093
```

```text
Alertname                Starts At                Summary                                      State   
ShopApiDotNganSachNhanh  2026-12-25 05:15:48 UTC  1.719% request bị lỗi 5xx, SLO chỉ cho 0,1%  active  
Alertname               Starts At                Summary                                                     State       
ShopApiDotNganSachCham  2026-12-25 05:15:43 UTC  Ngân sách lỗi đang hao nhanh gấp 3, xem trong giờ làm việc  suppressed
```

`ShopApiDotNganSachCham` cũng đã đủ điều kiện, nhưng bị `inhibit_rules` chặn: người trực đang chạy đi chữa cháy thì không cần thêm phiếu việc. Sửa lỗi và chờ hai phút:

```bash
docker compose exec shop-api rm /tmp/ty-le-loi
```

```text
12:15:58 /truc-ca FIRING ShopApiDotNganSachNhanh | 1.719% request bị lỗi 5xx, SLO chỉ cho 0,1%
12:18:53 /phieu-viec FIRING ShopApiDotNganSachCham | Ngân sách lỗi đang hao nhanh gấp 3, xem trong giờ làm việc
12:18:58 /truc-ca RESOLVED ShopApiDotNganSachNhanh | 18.03% request bị lỗi 5xx, SLO chỉ cho 0,1%
12:22:53 /phieu-viec RESOLVED ShopApiDotNganSachCham | Ngân sách lỗi đang hao nhanh gấp 3, xem trong giờ làm việc
```

Phiếu việc chỉ tới khi cảnh báo page đã tắt (tin `RESOLVED` của page đến sau vài giây vì `group_interval`). Đúng như ý muốn: hết cháy, nhưng ngân sách đã hao, trong giờ làm việc vẫn phải có người xem lại.

> [!NOTE]
> Con số phần trăm trong tin nhắn là trung bình 5 phút tại lần Prometheus gửi gần nhất, nên thấp hơn mức 50% thật. Muốn biết bây giờ bao nhiêu thì mở dashboard.
>
> Nếu thấy thêm `OSapDay`, đó là vì trong một giờ qua máy vừa tải image nên ổ đĩa vơi nhanh, và `predict_linear` kéo đà đó ra 4 giờ tới.

#### Bước 6. Bảo trì có báo trước: silence

Sắp tắt shop-api để nâng cấp và không muốn chuông kêu. Tạo silence **trước** khi tắt:

```bash
docker compose exec alertmanager amtool silence add \
  --alertmanager.url=http://localhost:9093 \
  --author=an --duration=10m \
  --comment="Nâng cấp shop-api" job=shop-api
docker compose stop shop-api
sleep 60
docker compose exec alertmanager amtool alert query --silenced \
  --alertmanager.url=http://localhost:9093
```

```text
Alertname    Starts At                Summary                                            State       
ShopApiDown  2026-12-25 05:24:03 UTC  shop-api không trả lời, khách không mua được hàng  suppressed  
```

Cảnh báo vẫn bật trong Prometheus, chỉ là không ai bị gọi. Bật lại shop-api và gỡ silence, đừng để nó che một sự cố thật:

```bash
docker compose start shop-api
docker compose exec alertmanager sh -c \
  'amtool silence expire --alertmanager.url=http://localhost:9093 \
  $(amtool silence query -q --alertmanager.url=http://localhost:9093)'
```

#### Bước 7. Viết runbook và postmortem

Hai cảnh báo đang chỉ tới `runbooks/shop-api-loi-5xx.md` mà file đó chưa có. Viết nó, tối đa 10 dòng. Rồi viết `postmortem.md` cho sự cố B theo khung sau, dùng giờ thật bạn đã ghi:

```markdown
# Sự cố: shop-api trả lỗi 5xx, ngày ...

- Ảnh hưởng: từ ... tới ..., khoảng ...% request lỗi
- Phát hiện: ... giây sau khi bắt đầu, nhờ cảnh báo ...
- Nguyên nhân:
- Vì sao không chặn được từ trước:
- Điều may mắn:

| Giờ | Chuyện gì xảy ra |
|---|---|
| | |

| Việc làm tiếp | Chủ | Hạn |
|---|---|---|
| | | |
```

<details>
<summary>Xem runbook và postmortem mẫu</summary>

**runbooks/shop-api-loi-5xx.md**

1. Mở dashboard Shop / shop-api. Lỗi ở mọi đường dẫn hay chỉ một?
2. Có vừa deploy trong 30 phút qua không? Có thì quay về bản cũ ngay, tìm hiểu sau.
3. Không deploy gì: đọc `docker compose logs --since 15m shop-api`, tìm dòng lỗi lặp lại nhiều nhất.
4. Lỗi nhắc tới database: xem số kết nối đang mở, rồi gọi người trực database.
5. Sau 15 phút chưa rõ nguyên nhân: gọi thêm người. Báo tình hình mỗi 30 phút.

**postmortem.md**

# Sự cố: shop-api trả lỗi 5xx, ngày 25/12

- Ảnh hưởng: từ 12:15:28 tới 12:17:29 (2 phút), khoảng 50% request lỗi
- Phát hiện: tin tới người trực sau 30 giây, nhờ cảnh báo
  ShopApiDotNganSachNhanh
- Nguyên nhân: công tắc giả lập lỗi /tmp/ty-le-loi được bật trong container
- Vì sao không chặn được từ trước: thay đổi làm thẳng trên container đang
  chạy, không qua review, không để lại dấu vết
- Điều may mắn: người gây lỗi cũng là người trực nên biết ngay chỗ sửa

| Giờ      | Chuyện gì xảy ra                                   |
|----------|----------------------------------------------------|
| 12:15:28 | Bật lỗi                                            |
| 12:15:58 | Người trực nhận cảnh báo mức page                  |
| 12:17:29 | Xóa file gây lỗi, hết request lỗi mới              |
| 12:18:53 | Phiếu việc tới, vì cảnh báo page đã tắt            |
| 12:18:58 | Cảnh báo page báo RESOLVED                         |
| 12:22:53 | Phiếu việc báo RESOLVED                            |

| Việc làm tiếp                                   | Chủ | Hạn   |
|-------------------------------------------------|-----|-------|
| Viết runbook cho lỗi 5xx                        | an  | 27/12 |
| Gỡ công tắc giả lập lỗi khỏi bản chạy thật      | an  | 31/12 |
| Cảnh báo kèm link tới dashboard shop-api        | an  | 08/01 |

</details>

**Tự kiểm tra Lab 3**

- [ ] Cửa sổ thứ hai có đủ cặp `FIRING` và `RESOLVED` cho cả hai sự cố.
- [ ] Trong lúc silence, cửa sổ thứ hai im lặng.
- [ ] Nói được cảnh báo mất bao nhiêu giây mới tới, và khoảng đó gồm những chặng nào.
- [ ] Postmortem không nhắc tên ai ở phần nguyên nhân, và việc nào cũng có chủ, có hạn.

**Dọn dẹp Lab 2 và 3**

Lệnh `down -v` xóa container, network và dữ liệu đã đo của lab này. `--rmi local` xóa image tự build:

```bash
cd ~/monitoring-lab
docker compose down -v --rmi local
docker image rm grafana/grafana:13.4.1 prom/prometheus:v3.17.0 \
  prom/alertmanager:v0.35.1 prom/node-exporter:v1.13.1
```

Giữ thư mục `~/monitoring-lab` nếu bạn muốn dựng lại sau này: chỉ cần `docker compose up -d --build`.

---

### Nếu bị vướng

| Bạn thấy | Thường là do | Thử cách này |
|---|---|---|
| `hãy tạo file .env` khi chạy compose | Chưa có `.env`, hoặc đang đứng sai thư mục | `cd ~/monitoring-lab`, làm lại dòng `echo` ở Bước 1 |
| `address already in use` | Port 3000, 8080 hoặc 9090 có chương trình khác giữ | `sudo ss -tlnp`, tắt chương trình đó, hoặc đổi số bên trái trong `ports` |
| Prometheus khởi động lại liên tục | YAML thụt lề sai | `docker compose logs prometheus`, dòng lỗi có ghi số dòng |
| Ô nào cũng ghi No data | Vừa bật chưa đủ số liệu, hoặc sai `uid` của datasource | Chờ hai phút. `uid` phải là `prom` ở cả hai file |
| `up` của node bằng 0 | node-exporter chưa chạy | `docker compose logs node-exporter`. Nếu log báo lỗi mount, bỏ `,rslave` trong `compose.yaml` |
| Grafana không nhận mật khẩu | Volume cũ giữ mật khẩu cũ, sửa `.env` sau đó không có tác dụng | `docker compose exec grafana grafana cli admin reset-admin-password MAT-KHAU-MOI` |
| Cảnh báo `firing` mà chuông im | Prometheus chưa biết Alertmanager, hoặc còn silence | Hai câu kiểm tra ở Bước 3 của Lab 3, rồi `amtool silence query` |
| Sửa luật mà không thấy đổi | Prometheus chưa đọc lại file | `docker compose kill -s HUP prometheus`, rồi xem log của nó |

---

## Phần 2. Quiz

Mỗi câu chỉ có một đáp án đúng nhất. Trả lời hết rồi hãy mở đáp án.

### Câu 1

2 giờ sáng, chứng chỉ HTTPS của shop hết hạn. Mọi biểu đồ của shop-api đều xanh, chỉ là gần như không có request. Thứ gì báo cho bạn sớm nhất?

- **A.** Cảnh báo CPU của máy chủ
- **B.** Một chương trình gọi thử từ ngoài mỗi phút
- **C.** Luật tỷ lệ lỗi 5xx của shop-api
- **D.** Dòng ERROR trong log của shop-api

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Request chết ở bước TLS nên không tới được shop-api, và shop-api không có gì để đếm hay ghi log. Chỉ hộp đen đi đúng con đường của khách mới thấy. ([Bài 01 trang 7](../slides/01-monitoring-and-alerting.pdf))

</details>

### Câu 2

Trong 100 request có 95 cái mất 50 ms và 5 cái mất 3 giây. Sếp nói: “Trung bình chưa tới 200 ms, ổn rồi”. Câu trả lời nào đúng nhất?

- **A.** Đúng, dưới 200 ms là nhanh với mọi khách
- **B.** Nên đo thêm vài tuần cho trung bình ổn định
- **C.** p50 cũng gần 200 ms nên không cần lo
- **D.** Cứ 20 lần gọi thì có một lần chờ 3 giây

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Trung bình là 197,5 ms nhưng không request nào mất 197,5 ms. p50 là 50 ms, còn p99 là 3 giây. Nhìn percentile mới thấy nhóm khách kém may. ([Bài 01 trang 12](../slides/01-monitoring-and-alerting.pdf))

</details>

### Câu 3

SLO là 99,9% trong 30 ngày. Tháng này dịch vụ đã sập hẳn 30 phút. Còn được phép hỏng bao lâu nữa?

- **A.** Khoảng 13 phút
- **B.** Khoảng 73 phút
- **C.** Khoảng 4 phút
- **D.** Không còn phút nào

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** 0,1% của 30 ngày là 43 phút 12 giây. Trừ 30 phút đã mất thì còn khoảng 13 phút. ([Bài 01 trang 15](../slides/01-monitoring-and-alerting.pdf))

</details>

### Câu 4

Ngân sách lỗi còn 5% và vẫn đang giảm đều. Phía sản phẩm muốn ra một tính năng lớn vào thứ Sáu. Theo tinh thần của error budget thì nên làm gì?

- **A.** Cứ ra, vì SLO hiện vẫn đang đạt
- **B.** Hạ SLO xuống 99% cho có thêm ngân sách
- **C.** Hoãn lại, tuần này sửa thứ đang gây lỗi
- **D.** Ra tính năng và tắt cảnh báo cho đỡ phiền

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Ngân sách gần cạn nghĩa là phần rủi ro đã dùng hết. Dồn sức cho độ ổn định trước, và luật này nên được thống nhất từ lúc còn nhiều ngân sách. ([Bài 01 trang 16](../slides/01-monitoring-and-alerting.pdf))

</details>

### Câu 5

Luật “CPU trên 80%” kêu 23 lần trong 30 ngày, đều vì backup lúc 2 giờ sáng, chưa lần nào phải làm gì. Nên xử lý thế nào?

- **A.** Xóa luật, giữ biểu đồ CPU để tra khi cần
- **B.** Nâng ngưỡng lên 95% cho kêu ít đi
- **C.** Gửi cho nhiều người hơn để có người xem
- **D.** Giữ nguyên, vì thà thừa còn hơn thiếu

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Cảnh báo không dẫn tới hành động thì chỉ dạy mọi người bỏ qua chuông. Nâng ngưỡng vẫn là báo theo CPU, trong khi điều cần biết là khách có bị ảnh hưởng không. ([Bài 01 trang 20](../slides/01-monitoring-and-alerting.pdf))

</details>

### Câu 6

SLO là 99,5%. Dịch vụ đang lỗi 3% số request. Burn rate là bao nhiêu?

- **A.** 0,6
- **B.** 3
- **C.** 6
- **D.** 14,4

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** SLO 99,5% cho phép lỗi 0,5%. Lấy 3% chia 0,5% được 6. Cứ giữ mức này thì ngân sách 30 ngày hết trong 5 ngày. ([Bài 01 trang 22](../slides/01-monitoring-and-alerting.pdf))

</details>

### Câu 7

Luật cảnh báo chỉ xét tỷ lệ lỗi trong 1 giờ gần nhất. Lỗi hết lúc 20:50 mà chuông kêu tới 21:45. Sửa luật thế nào là hợp lý nhất?

- **A.** Tăng ngưỡng lên gấp đôi
- **B.** Bắt cả 5 phút gần nhất cũng phải vượt ngưỡng
- **C.** Đổi cửa sổ 1 giờ thành 6 giờ
- **D.** Đặt silence mỗi khi sửa xong

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Lỗi cũ còn nằm trong cửa sổ 1 giờ nên luật chưa tắt. Thêm cửa sổ ngắn thì hết lỗi vài phút là tắt. Cửa sổ 6 giờ còn kêu dai hơn. ([Bài 01 trang 23](../slides/01-monitoring-and-alerting.pdf))

</details>

### Câu 8

Container shop-api chết hẳn. Trên Prometheus, bạn sẽ thấy gì?

- **A.** Tỷ lệ lỗi 5xx nhảy lên 100%
- **B.** Không thấy gì, vì nó không gửi số nữa
- **C.** rate của request ra số âm
- **D.** up về 0, còn tỷ lệ lỗi 5xx không tăng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Prometheus đi hỏi mà không ai trả lời thì tự ghi `up` bằng 0. Còn không ai xử lý request thì cũng không ai đếm lỗi 5xx. Vì vậy cần cả hai loại luật. ([Bài 02 trang 5](../slides/02-prometheus-grafana.pdf))

</details>

### Câu 9

Đồng nghiệp muốn thêm label `order_id` vào `http_requests_total` để tra từng đơn hàng. Bạn góp ý gì?

- **A.** Ghi order_id vào log hoặc trace, đừng làm label
- **B.** Được, vì mỗi đơn chỉ thêm một chuỗi rất nhỏ
- **C.** Đổi counter sang gauge rồi hãy thêm
- **D.** Cứ thêm, rồi giảm thời gian lưu còn 7 ngày

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Mỗi giá trị mới của label tạo ra một chuỗi mới. Hàng triệu đơn là hàng triệu chuỗi, Prometheus hết RAM dù chỉ giữ 7 ngày. ([Bài 02 trang 7](../slides/02-prometheus-grafana.pdf))

</details>

### Câu 10

Prometheus đo mỗi 30 giây. Ô `rate(http_requests_total[30s])` trên dashboard trống trơn. Vì sao?

- **A.** Counter vừa khởi động lại nên chưa có số mới
- **B.** Phải dùng `irate` thì mới ra tốc độ
- **C.** 30 giây thường chỉ có một lần đo, nên dùng [2m]
- **D.** Grafana chưa có quyền đọc Prometheus

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** `rate` cần ít nhất hai lần đo trong khoảng. Quy tắc an toàn là 4 lần chu kỳ đo: 4 × 30 giây = 2 phút. `irate` cũng cần hai điểm. ([Bài 02 trang 16](../slides/02-prometheus-grafana.pdf))

</details>

### Câu 11

Hai container shop-api, mỗi cái có histogram riêng. Làm sao ra p95 chung cho cả dịch vụ?

- **A.** Lấy trung bình p95 của hai container
- **B.** Cộng các bucket theo `le`, rồi mới tính p95
- **C.** Lấy p95 lớn hơn trong hai số
- **D.** Cộng hai p95 rồi chia cho số request

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** `histogram_quantile(0.95, sum by (le) (rate(...)))` gộp số đếm của từng ngăn trước. Percentile đã tính rồi thì không cộng hay chia trung bình được. ([Bài 02 trang 18](../slides/02-prometheus-grafana.pdf))

</details>

### Câu 12

Dịch vụ mới, chưa từng có lỗi. Ô số request vẫn vẽ bình thường, còn ô tỷ lệ lỗi ghi **No data**. Nguyên nhân hợp lý nhất?

- **A.** Prometheus không gọi được dịch vụ này
- **B.** Tỷ lệ bằng 0 thì Grafana không vẽ
- **C.** Histogram thiếu ngăn 0,3 giây
- **D.** Chưa có chuỗi 5xx nào nên vế trên trống

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Chuỗi chỉ xuất hiện khi label được dùng lần đầu. Chưa lỗi lần nào thì vế trên của phép chia không có gì. Tạo sẵn chuỗi 500 từ số 0 trong code là hết. ([Bài 02 trang 11](../slides/02-prometheus-grafana.pdf))

</details>

### Câu 13

Luật có `for: 5m`. Đêm qua dịch vụ sập ba lần, mỗi lần 2 phút rồi tự đứng dậy. Không có tin nhắn nào. Vì sao?

- **A.** Lần nào cũng hết trước khi đủ 5 phút
- **B.** Alertmanager gom cả ba lần làm một
- **C.** Prometheus chỉ kêu mỗi đêm một lần
- **D.** Dịch vụ tự hồi phục thì luật bị silence

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Cảnh báo dừng ở `pending` rồi quay về `inactive`, chưa bao giờ tới `firing`. Luật burn rate thì bắt được, vì nó cộng dồn phần lỗi của cả ba lần. ([Bài 02 trang 22](../slides/02-prometheus-grafana.pdf))

</details>

### Câu 14

Database sập, 40 dịch vụ phụ thuộc cùng báo động. Người trực nhận 40 tin nhắn trong một phút. Nên sửa ở đâu?

- **A.** Xóa luật cảnh báo của các dịch vụ phụ thuộc
- **B.** `group_by` và `inhibit_rules` trong Alertmanager
- **C.** Tăng `for` của mọi luật lên 30 phút
- **D.** Đặt một silence không thời hạn cho nhóm này

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Gom các cảnh báo cùng loại vào một tin, và để cảnh báo gốc chặn những cái ăn theo. Tăng `for` lên 30 phút thì sự cố thật cũng báo muộn 30 phút. ([Bài 02 trang 23](../slides/02-prometheus-grafana.pdf))

</details>

---

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
