# Lab & Quiz: Nguyên lý kiến trúc và các mẫu mở rộng

> Bản in khổ A4: [01-02-architecture-patterns-lab-quiz.pdf](01-02-architecture-patterns-lab-quiz.pdf) | Xem lại bài giảng: [Bài 01](../notes/01-architecture-principles.md), [Bài 02](../notes/02-scalability-patterns.md) | [Mục lục Module 8](../README.md)

Lab 1 làm trên giấy. Lab 2 và 3 chạy thật trên một máy có Docker: bạn sẽ tự đo xem thêm máy lúc nào có ích, lúc nào vô ích, và tự tay làm kho bị trừ sai rồi sửa lại cho đúng.

| Phần | Nội dung | Thời gian |
|---|---|---|
| [Lab 1](#lab-1-khám-bệnh-một-kiến-trúc-trên-giấy) | Tìm điểm hỏng đơn, tính availability, viết một ADR | 45 phút |
| [Lab 2](#lab-2-thêm-máy-lúc-nào-có-ích-đo-thử-cho-biết) | Load balancer, 3 bản app, cache Redis: đo trước và sau | 60 phút |
| [Lab 3](#lab-3-hàng-đợi-việc-không-mất-nhưng-tới-hai-lần) | Hàng đợi, việc trùng và idempotency | 45 phút |
| [Quiz](#quiz-nhanh) | 14 câu trắc nghiệm | 15 phút |

> [!NOTE]
> Lab 2 và Lab 3 đã được chạy trọn vẹn trên một máy ảo Ubuntu 26.04, 4 vCPU, 5 GB RAM. Các con số trong bài là số đo thật ở đó. Máy bạn sẽ ra số khác.

## Lab 1. Khám bệnh một kiến trúc trên giấy

**Mục tiêu:** nhìn một sơ đồ lạ mà chỉ ra được chỗ yếu, tính được nó dừng bao lâu mỗi năm, và viết lại quyết định sửa chữa cho người khác hiểu.

### Chuẩn bị

- [ ] Giấy bút, hoặc một file Markdown trống.
- [ ] Máy tính bỏ túi, hoặc gõ thẳng phép tính vào `python3`.
- [ ] Đã đọc Bài 01, phần tính availability và phần ADR.

### Hồ sơ hệ thống

```mermaid
flowchart LR
  K[Khách] --> N["nginx<br/>1 máy, 99,5%"]
  subgraph AZ["AZ-a"]
    N --> A1["shop-api 1<br/>99,5%, giữ ảnh"]
    N --> A2["shop-api 2<br/>99,5%"]
    A1 --> D["PostgreSQL<br/>1 máy, 99,5%"]
    A2 --> D
  end
  A1 -->|chờ trả lời| T["Cổng thanh toán<br/>bên ngoài, 99,9%"]
  A2 -->|chờ trả lời| T
```

- shop-api bán khoảng 5.000 đơn mỗi ngày, đội có 4 người. Hai bản app đứng sau một máy nginx, tất cả trong một AZ.
- Ảnh sản phẩm nằm trên ổ đĩa của **shop-api 1**. nginx chuyển mọi request ảnh về máy đó.
- Lúc đặt hàng, API gọi cổng thanh toán và chờ trả lời. Lần gọi này **không có timeout**.
- Backup database chạy mỗi đêm, file cất trên chính máy nginx. Chưa ai khôi phục thử.
- Chứng chỉ HTTPS do một người gia hạn bằng tay, mỗi năm một lần.
- Tháng trước cổng thanh toán chậm 15 phút, và cả trang xem sản phẩm cũng không mở được.

#### Bước 1. Tìm điểm hỏng đơn

Với từng thành phần, tự hỏi: nếu nó biến mất ngay bây giờ, khách còn mua được không? Tìm ít nhất **năm** chỗ, trong đó có ít nhất hai chỗ không hiện trên hình.

| Thành phần | Hỏng thì chuyện gì xảy ra | Cách gỡ rẻ nhất |
|---|---|---|
| | | |
| | | |
| | | |
| | | |
| | | |

#### Bước 2. Tính availability của việc đặt hàng

Đường đi: nginx, một trong hai app, PostgreSQL, cổng thanh toán. Một năm có 8.766 giờ.

```text
hai app      = 1 - 0,005 × 0,005 = ...
cả đường đi  = 0,995 × (hai app) × 0,995 × 0,999 = ...
giờ dừng     = (1 - cả đường đi) × 8766 = ...
```

#### Bước 3. Chỉ đủ tiền làm một việc, chọn việc nào?

Tính lại giờ dừng mỗi năm nếu chỉ làm **một** trong ba việc dưới. Đoán trước rồi hãy tính.

| Phương án | Số mới | Bạn đoán | Giờ dừng tính được |
|---|---|---|---|
| A. Thêm app thứ ba | 1 − 0,005³ | | |
| B. Database có bản dự phòng ở AZ khác | 99,95% | | |
| C. Đổi nginx sang load balancer managed | 99,99% | | |

> [!NOTE]
> Các mức 99,5%, 99,95% và 99,99% lấy theo cam kết dịch vụ (SLA) của AWS cho một máy, database hai AZ và load balancer nhiều AZ. SLA là mức nhà cung cấp hứa đền tiền khi không đạt, không phải dự báo cho hệ thống của bạn. Dùng để so các phương án thì được.

#### Bước 4. Viết một ADR

Chọn việc bạn sẽ làm trước, viết không quá một trang theo khung này.

```markdown
# 0001. <chúng ta làm gì, một câu>
Trạng thái: đề xuất, <ngày>

## Bối cảnh
<chuyện gì buộc phải chọn, kèm ít nhất một con số>

## Quyết định
<chúng ta làm X, bằng Y>

## Đã cân nhắc
- <phương án khác>: <vì sao không chọn>

## Hệ quả
+ <được gì>
- <mất gì, phải lo thêm gì>
```

### Tự chấm Lab 1 (10 điểm)

| Tiêu chí | Điểm |
|---|---|
| Tìm được 5 điểm hỏng đơn, có ít nhất 2 chỗ ẩn (ảnh, backup, chứng chỉ, một AZ...) | 3 |
| Tính đúng giờ dừng hiện tại và của ba phương án, sai số dưới 2 giờ | 2 |
| Giải thích được vì sao phương án A gần như vô ích | 1 |
| ADR có con số trong phần Bối cảnh, và quyết định viết thành một câu khẳng định | 2 |
| ADR có ít nhất một phương án bị loại kèm lý do, và ít nhất một dấu trừ thật | 2 |

Từ 8 điểm là tốt. Làm xong hãy mở bài mẫu.

<details>
<summary>Bài mẫu: điểm hỏng đơn</summary>

| Điểm hỏng đơn | Hỏng thì sao | Cách gỡ rẻ nhất |
|---|---|---|
| nginx, một máy | Web tắt hẳn, dù cả hai app còn sống | Load balancer managed, hoặc hai máy chung một IP nhảy |
| PostgreSQL, một máy | Không đặt được hàng. Hỏng ổ đĩa thì mất đơn từ lần backup gần nhất | Bật bản dự phòng ở AZ khác |
| Tất cả trong AZ-a | Mọi thứ chết cùng lúc, hai app cũng vô nghĩa | Rải app và database ra hai AZ |
| Ảnh trên shop-api 1 (ẩn) | App 1 dừng để deploy là web mất ảnh | Chuyển ảnh sang object storage |
| Cổng thanh toán, không timeout (ẩn) | Bên kia chậm, luồng của app bị giữ hết, trang sản phẩm chết theo | Đặt timeout vài giây, sau đó đưa qua hàng đợi |
| Backup nằm trên máy nginx (ẩn) | Mất máy đó là mất luôn backup. Chưa thử nên cũng chưa chắc dùng được | Đẩy sang S3, khôi phục thử mỗi tháng |
| Chứng chỉ gia hạn tay (ẩn) | Người đó nghỉ phép, mọi khách thấy cảnh báo bảo mật | Tự gia hạn, và cảnh báo trước 14 ngày |

</details>

<details>
<summary>Bài mẫu: giờ dừng mỗi năm</summary>

Hai app: 0,999975. Cả đường đi: 0,995 × 0,999975 × 0,995 × 0,999 = 0,9890, dừng khoảng **96 giờ** mỗi năm.

| Chỉ làm một việc | Cả đường đi | Dừng mỗi năm |
|---|---|---|
| Hiện tại | 98,90% | 96 giờ |
| A. Thêm app thứ ba | 98,90% | 96 giờ, bớt được 13 phút |
| B. Database hai AZ | 99,35% | 57 giờ |
| C. Load balancer managed | 99,39% | 54 giờ |
| Làm cả B và C | 99,84% | 14 giờ |
| B, C, và đưa thanh toán qua hàng đợi | 99,94% | 5,5 giờ |

Phương án A gần như vô ích: hai app đã rất chắc, thêm nữa cũng không chạm tới mắt yếu. B và C ngang nhau, nên chọn theo thứ khác: mất nginx thì dựng lại được trong một giờ, mất database là mất đơn hàng. Bài mẫu dưới chọn B.

</details>

<details>
<summary>Bài mẫu: ADR</summary>

```markdown
# 0001. Chạy database ở hai AZ, tự chuyển khi một bên hỏng
Trạng thái: đề xuất, 2026-12-25

## Bối cảnh
Shop có 5.000 đơn mỗi ngày. Đường đặt hàng ước tính dừng 96 giờ mỗi năm.
Database chạy một máy: hỏng ổ đĩa là mất mọi đơn từ lần backup đêm qua.
Đội 4 người, không ai chuyên quản trị database.

## Quyết định
Dùng PostgreSQL managed, có bản dự phòng đồng bộ ở AZ khác.

## Đã cân nhắc
- Thêm app thứ ba: chỉ bớt 13 phút dừng mỗi năm.
- Đổi load balancer trước: bớt dừng ngang ngửa, nhưng không cứu được đơn.
- Tự dựng bản dự phòng: rẻ hơn, nhưng phải có người trực để chuyển máy.

## Hệ quả
+ Còn khoảng 57 giờ dừng mỗi năm. Hỏng một máy không mất đơn đã ghi.
- Tiền database khoảng gấp đôi. Ghi chậm thêm vài ms vì chờ cả hai bên.
- nginx và AZ-a vẫn là điểm hỏng đơn. Đó là việc của ADR 0002.
```

</details>

---

## Lab 2. Thêm máy lúc nào có ích? Đo thử cho biết

**Mục tiêu:** dựng nginx, nhiều bản shop-api, Redis và một database trên một máy, rồi đo từng thay đổi.

Database ở đây là **đồ giả có tính toán**: mỗi câu hỏi mất 50 ms, tối đa 4 câu cùng lúc. Nhờ vậy bạn đoán trước được nó nghẽn ở đâu, rồi đo để kiểm tra.

```mermaid
flowchart LR
  ab["ab<br/>20 kết nối"] --> lb["nginx<br/>port 8088"]
  lb --> a1[shop-api]
  lb --> a2[shop-api]
  lb --> a3[shop-api]
  a1 & a2 & a3 -.->|"CACHE=1"| r[Redis]
  a1 & a2 & a3 --> d["database giả<br/>50 ms, 4 câu cùng lúc"]
```

### Chuẩn bị

- [ ] Máy có Docker và Docker Compose v2, còn khoảng 500 MB ổ đĩa. Kiểm tra: `docker compose version`.
- [ ] Công cụ đo `ab`. Ubuntu, WSL2: `sudo apt install -y apache2-utils`. Rocky: `sudo dnf install -y httpd-tools`. macOS có sẵn.
- [ ] Port 8088, 8089 và 5055 trên máy đang trống.

#### Bước 1. Tạo thư mục và năm file

```bash
mkdir -p ~/kien-truc/lab2 && cd ~/kien-truc/lab2
```

Tạo năm file dưới đây trong thư mục đó. Mỗi khối code có nút copy ở góc phải.

`Dockerfile`, dùng chung cho app và database giả:

```dockerfile
FROM python:3.14-alpine
RUN pip install --no-cache-dir redis==8.2.1
WORKDIR /app
COPY *.py ./
ENV PYTHONUNBUFFERED=1
USER nobody
CMD ["python", "app.py"]
```

`db.py`:

```python
# Database giả: mỗi câu hỏi mất 50 ms, tối đa 4 câu cùng lúc.
import json, threading, time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

cho = threading.Semaphore(4)
khoa = threading.Lock()
gia = {i: i * 1000 for i in range(1, 101)}
dem = 0


class DB(BaseHTTPRequestHandler):
    def do_GET(self):
        global dem
        viec, _, so = self.path.strip("/").partition("/")
        if viec == "dem":                    # /dem: đã trả lời bao nhiêu câu
            tra = {"so_cau_hoi": dem}
        elif viec == "doi-gia":              # /doi-gia/7/99000
            ma, moi = so.split("/")
            gia[int(ma)] = int(moi)
            tra = {"id": int(ma), "gia": int(moi)}
        else:                                # /gia/7
            with cho:
                time.sleep(0.05)
            with khoa:
                dem += 1
            tra = {"id": int(so), "gia": gia[int(so)]}
        self.send_response(200)
        self.end_headers()
        self.wfile.write(json.dumps(tra).encode() + b"\n")

    def log_message(self, *a):
        pass


ThreadingHTTPServer.request_queue_size = 256
ThreadingHTTPServer(("", 5000), DB).serve_forever()
```

`app.py`. Phần đáng đọc nhất là hàm `lay_gia`, đó chính là cache-aside:

```python
# shop-api thu nhỏ: hỏi giá sản phẩm, có thể bật cache bằng biến CACHE=1.
import json, os, random, socket, urllib.request
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import redis
from redis.backoff import NoBackoff
from redis.retry import Retry

MAY = socket.gethostname()
CACHE = os.environ.get("CACHE") == "1"
TTL = 30
# Redis không trả lời trong 0,2 giây thì thôi, không thử lại
kho = redis.Redis(host="redis", retry=Retry(NoBackoff(), 0),
                  socket_timeout=0.2, socket_connect_timeout=0.2)


def hoi_db(ma):
    with urllib.request.urlopen(f"http://db:5000/gia/{ma}", timeout=2) as r:
        return r.read().strip()


def lay_gia(ma):
    if not CACHE:
        return hoi_db(ma), "tat"
    try:
        co = kho.get(f"gia:{ma}")          # 1. hỏi cache trước
    except redis.RedisError:
        return hoi_db(ma), "loi"           # cache hỏng thì hỏi thẳng DB
    if co:
        return co, "trung"
    moi = hoi_db(ma)                       # 2. không có thì hỏi database
    try:
        kho.set(f"gia:{ma}", moi, ex=TTL)  # 3. cất lại, tự hết hạn sau TTL
    except redis.RedisError:
        pass
    return moi, "truot"


class App(BaseHTTPRequestHandler):
    def do_GET(self):
        ma, cache = self.path.rsplit("/", 1)[-1], "-"
        try:
            if self.path == "/tinh-toan":      # việc chỉ tốn CPU
                sum(i * i for i in range(200000))
                than = b'{"xong": true}'
            elif self.path == "/healthz":
                than = b"ok"
            else:                              # /gia/7 hoặc /gia/bat-ky
                if ma == "bat-ky":
                    ma = random.randint(1, 100)
                than, cache = lay_gia(int(ma))
            self.send_response(200)
        except Exception as loi:
            than = json.dumps({"loi": str(loi)}).encode()
            self.send_response(503)
        self.send_header("X-May", MAY)
        self.send_header("X-Cache", cache)
        self.end_headers()
        self.wfile.write(than + b"\n")

    def log_message(self, *a):
        pass


ThreadingHTTPServer.request_queue_size = 256
ThreadingHTTPServer(("", 8000), App).serve_forever()
```

`nginx.conf`. nginx né bản không trả lời, và thử sang bản khác thay cho khách:

```nginx
upstream shop_api {
    zone shop_api 64k;
    resolver 127.0.0.11 valid=2s;        # DNS nội bộ của Docker
    server app:8000 resolve max_fails=1 fail_timeout=5s;
}

server {
    listen 80;

    location / {
        proxy_pass http://shop_api;
        proxy_connect_timeout 1s;
        proxy_next_upstream error timeout;
        proxy_next_upstream_tries 2;
    }
}
```

`compose.yaml`:

```yaml
name: kt-lab2
services:
  lb:
    image: nginx:1.30-alpine-slim
    ports: ["127.0.0.1:8088:80"]
    volumes: ["./nginx.conf:/etc/nginx/conf.d/default.conf:ro"]
    depends_on:
      app:
        condition: service_healthy
  app:
    build: .
    environment:
      CACHE: "${CACHE:-0}"
    cpus: 0.5                      # mỗi bản chỉ được nửa nhân CPU
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:8000/healthz"]
      interval: 5s
      start_period: 10s
      start_interval: 1s
    depends_on: [db, redis]
  db:
    build: .
    command: ["python", "db.py"]
    ports: ["127.0.0.1:5055:5000"]
  redis:
    image: redis:8.2-alpine
```

#### Bước 2. Chạy lên và gọi thử

Header `X-May` là tên container đã trả lời, `X-Cache` cho biết có dùng cache không.

```bash
docker compose up -d --build
curl -i http://127.0.0.1:8088/gia/7
```

Kết quả (tên container và ngày giờ của bạn sẽ khác):

```text
HTTP/1.1 200 OK
Server: nginx/1.30.9
Date: Fri, 25 Dec 2026 05:02:01 GMT
Transfer-Encoding: chunked
Connection: keep-alive
X-May: 8f9cc95ba16d
X-Cache: tat

{"id": 7, "gia": 7000}
```

Rồi tạo sẵn một lệnh tắt để đo, dùng cho cả lab: 20 kết nối cùng lúc, tham số hai là số request.

```bash
dotai() {
  ab -q -l -n "$2" -c 20 "http://127.0.0.1:8088$1" |
    grep -E "Failed|Non-2xx|per second|95%"
}
```

> [!TIP]
> `ab` in ra nhiều thứ. Ta chỉ giữ ba dòng: số request lỗi, số request mỗi giây, và mức 95% (95 trong 100 request xong trong bấy nhiêu ms). Dòng `Non-2xx` chỉ hiện khi có lỗi HTTP.

#### Bước 3. Việc tốn CPU: 1 bản so với 3 bản

`/tinh-toan` chỉ làm toán, không đụng database. Mỗi bản bị giới hạn nửa nhân CPU.

```bash
docker compose up -d --scale app=1
dotai /tinh-toan 300
docker compose up -d --scale app=3
dotai /tinh-toan 300
```

Mong đợi: gấp khoảng ba lần. App là nút thắt, nên thêm app có ích. Kết quả trên máy mẫu, 1 bản rồi 3 bản:

```text
Failed requests:        0
Requests per second:    71.13 [#/sec] (mean)
  95%    403
Failed requests:        0
Requests per second:    226.82 [#/sec] (mean)
  95%    126
```

#### Bước 4. Việc chờ database: 1 bản so với 3 bản

`/gia/bat-ky` hỏi giá một sản phẩm ngẫu nhiên trong 100 sản phẩm. Trước khi đo hãy tính: 4 câu cùng lúc, mỗi câu 0,05 giây, vậy tối đa 4 ÷ 0,05 = **80 câu mỗi giây**.

```bash
docker compose up -d --scale app=1
dotai /gia/bat-ky 600
docker compose up -d --scale app=3
dotai /gia/bat-ky 600
```

Mong đợi: cả hai lần đều quanh 70 đến 80, không lần nào vượt 80. Thêm app **vô ích**, vì nút thắt nằm ở database.

#### Bước 5. Tắt ngang một bản khi đang có tải

Ba giây sau khi bắt đầu đo, một bản app bị giết.

```bash
(sleep 3; docker kill $(docker compose ps -q app | tail -n 1)) &
dotai /gia/bat-ky 600
docker compose ps app
```

Mong đợi: `Failed requests: 0`, danh sách chỉ còn hai bản. Request rơi vào bản vừa chết được nginx chuyển sang bản khác. Dựng lại cho đủ ba:

```bash
docker compose up -d --scale app=3
```

> [!NOTE]
> nginx chỉ tự thử lại với request đọc như `GET`. Với `POST` đã gửi đi, mặc định nó không thử lại, vì có thể đơn hàng đã được ghi. Lab 3 cho thấy nỗi lo đó là thật.

#### Bước 6. Bật cache rồi đo lại

`/dem` của database cho biết nó đã trả lời bao nhiêu câu. Ghi con số trước và sau mỗi lần đo.

```bash
CACHE=1 docker compose up -d --scale app=3
docker compose exec redis redis-cli flushall
curl http://127.0.0.1:5055/dem
dotai /gia/bat-ky 600
curl http://127.0.0.1:5055/dem
dotai /gia/bat-ky 600
```

Lần đầu cache trống nên còn chậm. Lần hai hầu như chỉ hỏi Redis. Để ý: có 100 sản phẩm mà lần đầu database nhận **nhiều hơn 100** câu, vì nhiều request cùng hỏi một món chưa có trong cache. Đó là stampede thu nhỏ. Trên máy mẫu, ba lượt đo cho 145 đến 161 câu.

#### Bước 7. Nhìn tận mắt dữ liệu cũ

Sửa giá thẳng trong database, rồi hỏi lại qua web. Bốn lệnh này làm liền tay, trong vòng 30 giây.

```bash
curl http://127.0.0.1:8088/gia/7
curl http://127.0.0.1:5055/doi-gia/7/99000
curl http://127.0.0.1:8088/gia/7
docker compose exec redis redis-cli ttl gia:7
```

Web vẫn báo 7000, và lệnh cuối cho biết còn bao nhiêu giây nữa mới hết. Xóa key thì đúng ngay:

```bash
docker compose exec redis redis-cli del gia:7
curl http://127.0.0.1:8088/gia/7
```

#### Bước 8. Làm treo Redis, rồi làm treo database

`pause` làm container đứng hình: cổng vẫn mở mà không ai trả lời, giống sự cố thật hơn là tắt hẳn.

```bash
docker compose pause redis
curl -i http://127.0.0.1:8088/gia/7
dotai /gia/bat-ky 300
docker compose unpause redis
```

Web **vẫn chạy** với `X-Cache: loi`, chậm lại như lúc chưa có cache. App chờ Redis 0,2 giây rồi hỏi thẳng database. Giờ tới lượt database:

```bash
curl http://127.0.0.1:8088/gia/7
docker compose pause db
curl http://127.0.0.1:8088/gia/7
docker compose exec redis redis-cli flushall
curl -w "\nHTTP %{http_code}, %{time_total}s\n" http://127.0.0.1:8088/gia/7
docker compose unpause db
```

Khi còn trong cache thì giá vẫn hiện ra. Xóa cache xong, sau 2 giây bạn nhận `HTTP 503`:

```text
{"loi": "timed out"}

HTTP 503, 2.005935s
```

Database vẫn là điểm hỏng đơn, cache chỉ che được một lúc.

### Ghi lại kết quả

Cột "Máy mẫu" là số đo thật trên một máy ảo Ubuntu 26.04, 4 vCPU, 5 GB RAM, đo ba lượt và lấy số ở giữa. **Máy bạn chắc chắn ra số khác**, nhất là các dòng về CPU và cache. Thứ cần giống là **tỉ lệ** giữa các dòng.

| Phép đo | Máy mẫu, request/giây | Máy mẫu, 95% dưới | Máy của bạn |
|---|---|---|---|
| /tinh-toan, 1 bản app | 71 | 402 ms | |
| /tinh-toan, 3 bản app | 227 | 126 ms | |
| /gia/bat-ky, 1 bản app | 70 | 283 ms | |
| /gia/bat-ky, 3 bản app | 78 | 261 ms | |
| /gia/bat-ky, giết một bản giữa chừng | 78, lỗi 0 | 258 ms | |
| Bật cache, lần đầu (cache trống) | 310 | 254 ms | |
| Bật cache, lần hai | 3.220 | 13 ms | |
| Bật cache, Redis bị treo | 70 | 310 ms | |

### Tự kiểm tra Lab 2

- [ ] Giải thích được vì sao cùng một việc "thêm từ 1 lên 3 bản" mà lần có ích, lần không.
- [ ] Tính ra con số 80 trước khi đo, và thấy kết quả đo không vượt được con số đó.
- [ ] Đã thấy `Failed requests: 0` khi giết một bản app.
- [ ] Đã thấy giá cũ trên web, và biết hai cách để nó đúng lại.

<details>
<summary>Đáp án: hai cách để giá đúng lại</summary>

Chờ TTL hết hạn (nhiều nhất 30 giây trong lab này), hoặc xóa key ngay sau khi ghi database. Hệ thống thật nên có cả hai: xóa key để đúng ngay, TTL để đỡ khi lệnh xóa bị hụt.

</details>

### Dọn dẹp

```bash
docker compose down -v --rmi local
cd ~
```

---

## Lab 3. Hàng đợi: việc không mất, nhưng tới hai lần

**Mục tiêu:** thấy hàng đợi giữ việc khi worker chết, thấy kho bị trừ sai vì việc trùng, rồi sửa bằng idempotency.

Hàng đợi dùng Redis Streams, kho hàng nằm trong SQLite. Kho bắt đầu với 100 cái áo.

```mermaid
flowchart LR
  K[Khách] -->|POST| A[api]
  A -->|"1. xếp hàng"| Q[("Redis Streams<br/>don-hang")]
  A -->|"2. trả 202 ngay"| K
  Q -->|giao việc| W[worker]
  W -->|"3. trừ kho"| D[(SQLite)]
  W -->|"4. gửi email, rồi báo xong"| Q
```

### Chuẩn bị

- [ ] Đã dọn dẹp Lab 2.
- [ ] Mở một terminal, dùng nguyên nó cho cả lab, vì có tạo lệnh tắt và biến môi trường.

#### Bước 1. Tạo thư mục và năm file

```bash
mkdir -p ~/kien-truc/lab3 && cd ~/kien-truc/lab3
```

`Dockerfile`:

```dockerfile
FROM python:3.14-alpine
RUN pip install --no-cache-dir redis==8.2.1 \
 && mkdir /data && chown nobody /data
WORKDIR /app
COPY *.py ./
ENV PYTHONUNBUFFERED=1
USER nobody
```

`api.py`, nhận đơn:

```python
# Nhận đơn: bỏ vào hàng đợi rồi trả lời ngay, không chờ xử lý.
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import redis

r = redis.Redis(host="redis")


class Api(BaseHTTPRequestHandler):
    def do_POST(self):                         # POST /don-hang/DH001
        don = self.path.rsplit("/", 1)[-1]
        r.xadd("don-hang", {"don": don})
        self.send_response(202)                # 202 = đã nhận, sẽ làm sau
        self.end_headers()
        self.wfile.write(json.dumps({"da_nhan": don}).encode() + b"\n")

    def log_message(self, *a):
        pass


ThreadingHTTPServer(("", 8000), Api).serve_forever()
```

`worker.py`, xử lý đơn. Đọc kỹ `tru_kho` và vòng lặp cuối:

```python
# Worker: lấy đơn, trừ kho, gửi email (giả, 2 giây), rồi mới báo xong.
import os, signal, socket, sqlite3, time
import redis

TEN = socket.gethostname()
CHONG_TRUNG = os.environ.get("CHONG_TRUNG") == "1"
chay = True


def dung(*_):                          # được bảo dừng thì làm nốt việc dở
    global chay
    chay = False


signal.signal(signal.SIGTERM, dung)
r = redis.Redis(host="redis", decode_responses=True)
db = sqlite3.connect("/data/shop.db", timeout=10)
with db:
    db.execute("CREATE TABLE IF NOT EXISTS kho (ma TEXT PRIMARY KEY, con)")
    db.execute("CREATE TABLE IF NOT EXISTS da_xu_ly (don TEXT PRIMARY KEY)")
    db.execute("INSERT OR IGNORE INTO kho VALUES ('ao', 100)")
try:
    r.xgroup_create("don-hang", "kho", id="0", mkstream=True)
except redis.ResponseError:
    pass                               # nhóm đã có từ trước


def tru_kho(don):
    with db:                           # một transaction: cả hai hoặc không
        if CHONG_TRUNG:
            ghi = "INSERT OR IGNORE INTO da_xu_ly VALUES (?)"
            if db.execute(ghi, (don,)).rowcount == 0:
                return False           # mã đơn này đã làm rồi
        db.execute("UPDATE kho SET con = con - 1 WHERE ma = 'ao'")
    return True


def lay_viec():
    # Việc đã giao mà quá 5 giây chưa ai báo xong thì nhận lại
    cu = r.xautoclaim("don-hang", "kho", TEN, min_idle_time=5000, count=1)[1]
    if cu:
        return cu
    moi = r.xreadgroup("kho", TEN, {"don-hang": ">"}, count=1, block=1000)
    return moi[0][1] if moi else []


while chay:
    for so, viec in lay_viec():
        don = viec["don"]
        dang_giu = r.xpending_range("don-hang", "kho", so, so, 1)[0]
        lan = dang_giu["times_delivered"]      # được giao lần thứ mấy
        if lan > 3:                            # hỏng 3 lần: cất riêng
            r.xadd("don-hang-loi", viec)
            r.xack("don-hang", "kho", so)
            print(f"{don}: chuyển sang don-hang-loi")
            continue
        try:
            if don.startswith("HONG"):
                raise ValueError("đơn không đọc được")
            moi = tru_kho(don)
            print(f"{don}:", "đã trừ kho" if moi else "trừ rồi, bỏ qua kho")
            time.sleep(2)                      # gửi email
            r.xack("don-hang", "kho", so)      # xong hết mới báo
        except ValueError as loi:
            print(f"{don}: lần {lan} lỗi, {loi}")
```

`xem.py`, để nhìn hàng đợi và kho:

```python
# Xem nhanh: hàng đợi còn gì, kho còn bao nhiêu.
import sqlite3
import redis

r = redis.Redis(host="redis", decode_responses=True)
nhom = r.xinfo_groups("don-hang")[0]
db = sqlite3.connect("/data/shop.db")
con = db.execute("SELECT con FROM kho").fetchone()[0]
print(f"chờ: {nhom['lag']}  đang làm: {nhom['pending']}  "
      f"lỗi: {r.xlen('don-hang-loi')}  tồn kho: {con}")
```

`compose.yaml`:

```yaml
name: kt-lab3
services:
  api:
    build: .
    command: ["python", "api.py"]
    ports: ["127.0.0.1:8089:8000"]
    volumes: ["du-lieu:/data"]
    healthcheck:                   # để lệnh up --wait biết lúc nào api sẵn sàng
      test: ["CMD", "nc", "-z", "127.0.0.1", "8000"]
      interval: 5s
      start_period: 10s
      start_interval: 1s
    depends_on: [redis]
  worker:
    build: .
    command: ["python", "worker.py"]
    environment:
      CHONG_TRUNG: "${CHONG_TRUNG:-0}"
    volumes: ["du-lieu:/data"]
    depends_on: [redis]
  redis:
    image: redis:8.2-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes: ["hang-doi:/data"]
volumes:
  du-lieu:
  hang-doi:
```

> [!NOTE]
> Thứ tự trong worker rất quan trọng: trừ kho, gửi email (giả, 2 giây), **rồi mới** gọi `xack` để báo xong. Chết trước `xack` thì sau 5 giây việc được giao lại.

#### Bước 2. Chạy lên và gửi một đơn

```bash
docker compose up -d --build --wait
xem() { docker compose exec api python xem.py; }
curl -X POST http://127.0.0.1:8089/don-hang/DH001
xem
sleep 3; xem
```

API trả `{"da_nhan": "DH001"}` gần như ngay lập tức, dù xử lý mất 2 giây. Hai lần xem cho kết quả:

```text
chờ: 0  đang làm: 1  lỗi: 0  tồn kho: 99
chờ: 0  đang làm: 0  lỗi: 0  tồn kho: 99
```

#### Bước 3. Tắt worker, khách vẫn đặt được hàng

Gửi 10 đơn trong lúc không ai xử lý. Khởi động lại cả Redis cho chắc.

```bash
docker compose stop worker
for i in $(seq 101 110); do
  curl -X POST http://127.0.0.1:8089/don-hang/DH$i
done
xem
docker compose restart redis
sleep 2; xem
```

Cả hai lần đều thấy `chờ: 10`. Việc nằm yên trong hàng đợi, Redis khởi động lại cũng không mất vì đã bật ghi xuống ổ đĩa (`--appendonly yes`).

#### Bước 4. Bật ba worker, xem hàng đợi rút xuống

```bash
docker compose up -d --scale worker=3
for i in 1 2 3 4 5; do xem; sleep 2; done
```

Mỗi 2 giây xong 3 việc, đúng như tính tay. Trên máy mẫu:

```text
chờ: 7  đang làm: 3  lỗi: 0  tồn kho: 96
chờ: 4  đang làm: 3  lỗi: 0  tồn kho: 93
chờ: 1  đang làm: 3  lỗi: 0  tồn kho: 90
chờ: 0  đang làm: 1  lỗi: 0  tồn kho: 89
chờ: 0  đang làm: 0  lỗi: 0  tồn kho: 89
```

#### Bước 5. Gửi trùng: khách bấm nút ba lần

Một đơn `DH200` gửi ba lần, như khi mạng chập chờn.

```bash
docker compose up -d --scale worker=1
for i in 1 2 3; do
  curl -X POST http://127.0.0.1:8089/don-hang/DH200
done
sleep 8; xem
```

Tồn kho từ 89 xuống **86**. Một đơn mà kho mất ba cái áo.

#### Bước 6. Không ai gửi trùng, việc vẫn tới hai lần

Gửi đúng một đơn, chờ worker trừ kho xong thì giết nó trước khi nó kịp báo xong.

```bash
curl -X POST http://127.0.0.1:8089/don-hang/DH300
sleep 1; docker compose kill worker
xem
docker compose up -d
sleep 10; xem
docker compose logs --no-log-prefix worker | tail -n 2
```

Kho xuống 85 rồi 84. Log có hai dòng `DH300: đã trừ kho`. Đây là at-least-once: hàng đợi thà giao thừa còn hơn làm mất.

> [!NOTE]
> Nếu lần xem đầu tiên thấy vẫn 86, bạn giết hơi sớm, lúc worker chưa kịp trừ kho. Khi đó cuối cùng còn 85, và chuyện trùng không xảy ra. Gửi thêm một đơn mã khác rồi thử lại, các số sau sẽ lệch tương ứng.

#### Bước 7. Bật idempotency, làm lại đúng hai trò trên

Worker ghi mã đơn vào bảng `da_xu_ly` trong **cùng transaction** với lệnh trừ kho.

```bash
export CHONG_TRUNG=1
docker compose up -d
for i in 1 2 3; do
  curl -X POST http://127.0.0.1:8089/don-hang/DH400
done
sleep 8; xem
curl -X POST http://127.0.0.1:8089/don-hang/DH500
sleep 1; docker compose kill worker
docker compose up -d
sleep 10; xem
docker compose logs --no-log-prefix worker | tail -n 5
```

Mỗi đơn chỉ trừ **một** cái: 84 xuống 83, rồi 82. Log cho thấy việc vẫn tới nhiều lần, nhưng chỉ lần đầu có tác dụng:

```text
DH400: đã trừ kho
DH400: trừ rồi, bỏ qua kho
DH400: trừ rồi, bỏ qua kho
DH500: đã trừ kho
DH500: trừ rồi, bỏ qua kho
```

> [!WARNING]
> **Còn một chỗ hở.** Khi việc tới lần hai, kho không bị trừ nữa nhưng email vẫn được gửi lại. Không thể đặt email chung transaction với database, vì thư đã đi là không rút lại được. Thường người ta chấp nhận: thà khách nhận hai email còn hơn không nhận được cái nào.

#### Bước 8. Đơn hỏng mãi thì cất riêng

Mã bắt đầu bằng `HONG` luôn gây lỗi. Worker thử ba lần rồi chuyển sang `don-hang-loi`.

```bash
curl -X POST http://127.0.0.1:8089/don-hang/HONG01
sleep 22; xem
docker compose exec redis redis-cli xrange don-hang-loi - +
```

Mong đợi: `lỗi: 1`, tồn kho giữ nguyên 82, và đơn hỏng nằm trong hàng đợi riêng cho người xem lại.

### Tự kiểm tra Lab 3

- [ ] Nói được hai lý do khiến một đơn tới worker hai lần, và đã thấy cả hai.
- [ ] Giải thích được vì sao phải báo xong **sau** khi làm, chứ không phải trước.
- [ ] Chỉ ra được dòng code nào làm worker trở nên idempotent.
- [ ] Tồn kho cuối cùng là 82, và giải thích được từng lần giảm.

<details>
<summary>Đáp án</summary>

1. Bên gửi gửi lại (bấm nút nhiều lần, mạng chập chờn), và worker chết sau khi làm nhưng trước khi báo xong.
2. Báo xong trước rồi chết giữa chừng thì không ai biết việc còn dở. Đơn hàng mất luôn.
3. `INSERT OR IGNORE INTO da_xu_ly`, nhờ cột `don` là khóa chính, và nhờ nằm chung `with db:` với lệnh `UPDATE kho`.
4. Bắt đầu 100. DH001 còn 99. Mười đơn DH101 đến DH110 còn 89. DH200 trừ ba lần còn 86. DH300 trừ hai lần còn 84. DH400 còn 83, DH500 còn 82. HONG01 không trừ.

</details>

### Dọn dẹp

```bash
docker compose down -v --rmi local
unset CHONG_TRUNG
cd ~ && rm -r ~/kien-truc
```

---

## Nếu bị vướng

| Bạn thấy | Thử cách này |
|---|---|
| `permission denied ... docker.sock` | User chưa thuộc nhóm docker. Thêm `sudo` trước lệnh. Khi cần biến môi trường, viết `sudo CACHE=1 docker compose ...` |
| port is already allocated | Có chương trình khác giữ port. Đổi số bên trái trong `ports`, và đổi theo trong lệnh. |
| 502 Bad Gateway, hoặc Connection reset, ngay sau khi chạy | Container chưa kịp mở cổng. Chờ vài giây rồi thử lại. Vẫn lỗi thì xem `docker compose logs`. |
| dotai hoặc xem: command not found | Bạn đã mở terminal mới. Dán lại đoạn tạo lệnh tắt ở bước 2. |
| Đo /tinh-toan không gấp ba | Máy ít nhân, hoặc đang bận. Cần ít nhất 2 nhân rảnh. Đo lại vài lần, lấy lần ổn định. |
| Bật cache mà X-Cache vẫn là tat | Lần `up` sau cùng không có `CACHE=1`, nên app bị tạo lại với giá trị mặc định 0. |
| CHONG_TRUNG=1 mà kho vẫn trừ trùng | Biến mất khi mở terminal mới. Chạy lại `export` rồi `docker compose up -d`. |
| Tồn kho không bằng số trong bài | Bạn đã gửi thêm đơn. Làm lại từ đầu: `docker compose down -v` rồi chạy lên lại. |

---

## Quiz nhanh

Mỗi câu có một đáp án đúng. Câu 1 đến 7 thuộc Bài 01, câu 8 đến 14 thuộc Bài 02.

### Câu 1

Khách hàng yêu cầu: “Web phải chạy nhanh”. Việc nên làm đầu tiên là gì?

- **A.** Thêm Redis, vì có cache thì web luôn nhanh hơn
- **B.** Hỏi lại: trang nào, dưới bao nhiêu ms, đo ở đâu
- **C.** Đổi sang máy to gấp đôi để chắc chắn đủ sức
- **D.** Tách thành microservices để từng phần nhẹ đi

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Chưa có con số thì không biết đang thiếu bao nhiêu, và cũng không biết khi nào là xong. Ba cách còn lại đều có thể đúng, nhưng chỉ sau khi đã đo. ([Bài 01 trang 9](../slides/01-architecture-principles.pdf))

</details>

### Câu 2

Hệ thống có 50.000 người mỗi ngày, mỗi người 30 request, giờ cao điểm gấp 4 lần trung bình. Cần chịu khoảng bao nhiêu request mỗi giây?

- **A.** Khoảng 17
- **B.** Khoảng 35
- **C.** Khoảng 1.500
- **D.** Khoảng 70

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** 50.000 × 30 = 1,5 triệu request. Chia 86.400 được khoảng 17, đó mới là trung bình. Nhân 4 cho cao điểm thành khoảng 70. ([Bài 01 trang 10](../slides/01-architecture-principles.pdf))

</details>

### Câu 3

Khách đi qua load balancer (99,99%), rồi một máy app (99,5%), rồi database (99,95%). Cả hệ thống đạt khoảng bao nhiêu?

- **A.** 99,44%
- **B.** 99,5%, bằng mắt yếu nhất
- **C.** 99,81%, là trung bình cộng
- **D.** 99,95%, vì database ở sau cùng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Nối tiếp thì nhân: 0,9999 × 0,995 × 0,9995 = 0,9944. Kết quả luôn thấp hơn mắt yếu nhất. ([Bài 01 trang 14](../slides/01-architecture-principles.pdf))

</details>

### Câu 4

Hai máy app cùng AZ, mỗi máy 99,5%. Trên giấy, cặp này đạt 99,9975%, nhưng năm qua chúng đã ba lần chết cùng lúc. Vì sao?

- **A.** Hai máy app là nối tiếp, đáng lẽ phải nhân lại
- **B.** Mức 99,5% chỉ đúng khi máy không có tải
- **C.** Hai máy hỏng chung: cùng AZ, cùng bản deploy
- **D.** Công thức song song chỉ dùng được từ ba máy

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Phép tính giả định hai máy hỏng độc lập. Chung AZ, chung bản deploy hay chung chứng chỉ thì một nguyên nhân làm chết cả hai. ([Bài 01 trang 15](../slides/01-architecture-principles.pdf))

</details>

### Câu 5

Dữ liệu khách hàng bị lộ vì một bucket S3 được cấu hình cho ai cũng đọc được. Theo mô hình trách nhiệm chia sẻ, phần này của ai?

- **A.** AWS, vì S3 là dịch vụ managed
- **B.** Bạn, vì quyền xem là do bạn đặt
- **C.** AWS, vì file nằm trên ổ của họ
- **D.** Chia đôi, vì gọi là “chia sẻ”

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Nhà cung cấp lo phần cứng, hệ điều hành, phần mềm lưu trữ. Dữ liệu và quyền truy cập luôn là của bạn, dù dùng dịch vụ nào. ([Bài 01 trang 21](../slides/01-architecture-principles.pdf))

</details>

### Câu 6

Đồng nghiệp gửi một ADR đề xuất dùng Kafka, phần “Hệ quả” có năm dấu cộng và không có dấu trừ. Bạn nên yêu cầu bổ sung gì trước?

- **A.** Cái giá và các phương án đã loại
- **B.** Sơ đồ tới từng lớp, từng hàm
- **C.** Chữ ký của cả nhóm
- **D.** Bảng giá của nhà cung cấp

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Quyết định nào cũng có mặt mất. Không viết ra thì hoặc chưa nghĩ tới, hoặc đang giấu. Phương án đã loại giúp người sau khỏi đề xuất lại. ([Bài 01 trang 24](../slides/01-architecture-principles.pdf))

</details>

### Câu 7

Đội 2 người, 200 đơn mỗi ngày, một server CPU cao điểm 20%. Port database mở ra Internet, backup có nhưng chưa thử khôi phục. Nên làm gì trước?

- **A.** Chuyển lên Kubernetes
- **B.** Thêm Redis đỡ cho database
- **C.** Thêm read replica
- **D.** Đóng port đó, thử khôi phục

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Hiệu năng đang dư, còn bảo mật và tin cậy thì hở. Hai việc này làm xong trong một ngày và không thêm thành phần nào phải nuôi. ([Bài 01 trang 19](../slides/01-architecture-principles.pdf))

</details>

### Câu 8

Tăng từ 1 lên 3 bản app, cả ba đều nhận request, CPU mỗi bản chỉ 5%, nhưng hệ thống vẫn đứng ở 78 request/giây. Nên nghi ngờ gì trước?

- **A.** Load balancer đang dồn hết vào một bản
- **B.** Ba bản app đang giành RAM của nhau
- **C.** Database đang nghẽn, app chỉ ngồi chờ
- **D.** App chưa stateless nên không chia tải được

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** App rảnh mà tổng không tăng nghĩa là nút thắt ở chỗ dùng chung phía sau. Đây đúng là thứ bạn đo được ở Lab 2. ([Bài 02 trang 12](../slides/02-scalability-patterns.pdf))

</details>

### Câu 9

Từ khi chạy 2 bản app, ảnh khách tải lên lúc thấy lúc không. Cách nào sửa tận gốc?

- **A.** Đưa ảnh vào object storage
- **B.** Bật sticky session
- **C.** Tăng lên 4 bản app
- **D.** Giữ ảnh trong RAM của app

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Ảnh đang nằm trên ổ đĩa của một bản, nên request vào bản kia thì không thấy. Sticky session chỉ che được cho tới khi bản đó chết. ([Bài 02 trang 5](../slides/02-scalability-patterns.pdf))

</details>

### Câu 10

Chủ shop sửa giá nhưng web hiện giá cũ thêm gần một phút rồi tự đúng. Họ muốn thấy giá mới ngay. Sửa thế nào?

- **A.** Tăng TTL lên 10 phút
- **B.** Xóa key sau khi ghi database
- **C.** Thêm read replica
- **D.** Khởi động lại Redis mỗi lần sửa

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Đang phải chờ TTL hết hạn. Xóa key ngay sau khi ghi thì lần đọc kế tiếp lấy giá mới, còn TTL vẫn đỡ phía sau nếu lệnh xóa bị hụt. ([Bài 02 trang 10](../slides/02-scalability-patterns.pdf))

</details>

### Câu 11

Vừa thêm read replica xong thì có khách báo: đổi địa chỉ, tải lại trang vẫn thấy địa chỉ cũ, vài giây sau mới đúng. Xử lý sao cho gọn?

- **A.** Thêm một replica nữa để chép nhanh hơn
- **B.** Chia bảng khách hàng ra nhiều máy (sharding)
- **C.** Tăng số kết nối trong connection pool
- **D.** Vừa ghi xong thì vài giây tới đọc ở primary

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Replica luôn chậm hơn primary một nhịp. Chỉ khách vừa ghi mới cần thấy ngay, nên chỉ cần dẫn riêng họ về primary trong chốc lát. ([Bài 02 trang 14](../slides/02-scalability-patterns.pdf))

</details>

### Câu 12

Worker trừ kho xong thì chết, chưa kịp báo “xong”. Bật lại, đơn đó bị trừ kho lần hai. Sửa thế nào cho đúng?

- **A.** Ghi mã đơn đã xử lý, chung transaction với trừ kho
- **B.** Báo xong trước, rồi mới bắt đầu trừ kho
- **C.** Chỉ chạy đúng một worker, không bao giờ chạy hai
- **D.** Đợi lâu hơn rồi mới giao lại việc cho worker khác

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Mã đơn là khóa chính nên lần hai không ghi được và bỏ qua bước trừ kho. Báo xong trước thì chết giữa chừng là mất đơn. Một worker hay đợi lâu vẫn bị giao lại. ([Bài 02 trang 19](../slides/02-scalability-patterns.pdf))

</details>

### Câu 13

Dịch vụ gợi ý sản phẩm bị treo, mỗi lần gọi chờ 30 giây. Trang đặt hàng cũng chậm theo vì hết luồng. Nên làm gì trước?

- **A.** Gọi lại 5 lần để tăng khả năng thành công
- **B.** Tăng gấp đôi số bản app để có thêm luồng
- **C.** Đặt timeout ngắn, lỗi thì trả danh sách có sẵn
- **D.** Đưa phần gợi ý lên chạy trước phần đặt hàng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Luồng bị giữ vì không có timeout. Thêm app chỉ kéo dài thêm ít phút, còn gọi lại 5 lần làm mỗi luồng bị giữ lâu gấp 5. ([Bài 02 trang 22](../slides/02-scalability-patterns.pdf))

</details>

### Câu 14

Hai kho hàng mất kết nối với nhau, chỉ còn một món. Chủ shop nói: “Thà báo lỗi còn hơn bán một món cho hai người”. Theo CAP, họ đang chọn gì?

- **A.** Availability: ai còn sống cứ bán
- **B.** Consistency: không chắc thì thôi
- **C.** Bỏ P, vì chỉ được chọn hai
- **D.** Cả C và A, nhờ load balancer

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Mạng đã đứt thì P không còn là thứ để chọn. Từ chối trả lời để khỏi sai là chọn consistency và chấp nhận mất availability lúc đó. ([Bài 02 trang 28](../slides/02-scalability-patterns.pdf))

</details>

### Bạn đang ở đâu?

- **12 đến 14 câu:** sẵn sàng cho Bài 03 về backup và disaster recovery.
- **8 đến 11 câu:** mở lại các trang ghi cạnh câu sai, đọc lướt là đủ.
- **Dưới 8 câu:** xem lại Bài 01 trang 14, Bài 02 trang 12 và trang 18, rồi làm lại Lab 2.

---

**Tiếp theo:** Bài 03 về backup và disaster recovery, xem [Mục lục Module 8](../README.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
