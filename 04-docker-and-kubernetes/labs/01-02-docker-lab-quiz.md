# Lab & Quiz: Docker và Compose, Bài 01 và Bài 02

> Bản in khổ A4: [01-02-docker-lab-quiz.pdf](01-02-docker-lab-quiz.pdf) | Xem lại bài giảng: [Bài 01](../notes/01-docker-fundamentals.md), [Bài 02](../notes/02-dockerfile-and-compose.md) | [Mục lục Module 4](../README.md)

Ba lab nối tiếp nhau. Lab 1 mổ một container ra xem bên trong có gì. Lab 2 đóng gói `shop-api` ba lần, từ bản xấu tới bản tốt. Lab 3 ghép `shop-api` với PostgreSQL và nginx, rồi giao cho bạn một file Compose hỏng để sửa.

| Phần | Nội dung | Thời gian |
|---|---|---|
| Lab 1 | Chạy và mổ xẻ một container nginx | 45 phút |
| Lab 2 | Ba phiên bản Dockerfile cho shop-api, đo từng bản | 60 phút, phần lớn là chờ tải |
| Lab 3 | Compose ba dịch vụ, và gỡ lỗi một file hỏng | 75 phút |
| Quiz | 14 câu tình huống, bấm vào từng câu để mở đáp án | 20 phút |

Mọi lệnh gõ trong máy Linux `lab01` của bạn. Số đo in trong bài lấy từ một máy ảo Ubuntu 26.04 chip ARM, 4 vCPU, mạng chậm. **Máy bạn sẽ ra số khác**, hãy nhìn vào tỉ lệ chênh lệch chứ đừng so từng con số. Mã container và giờ giấc cũng sẽ khác.

## Lab 1. Chạy và mổ xẻ một container

**Mục tiêu:** tự tay thấy container chỉ là một tiến trình, thấy dữ liệu trong lớp ghi biến mất, thấy volume giữ được dữ liệu, và gây ra exit code 137 có chủ đích.

### Chuẩn bị

- [ ] Máy `lab01` chạy Ubuntu hoặc Rocky Linux, còn trống ít nhất 10 GB ổ đĩa.
- [ ] Đã cài Docker Engine theo Bài 01, mục "Cài từ kho chính thức của Docker".
- [ ] User của bạn đã vào nhóm `docker` và đã đăng nhập lại. Không muốn vậy thì thêm `sudo` trước mọi lệnh `docker`.
- [ ] Port 8080 đang trống: `sudo ss -tln | grep 8080` không in gì.

### Các bước

#### Bước 1. Chạy nginx rồi gọi thử

```bash
docker --version
docker run -d --name lab-web -p 127.0.0.1:8080:80 nginx:1.30-alpine
docker ps
curl -sI http://localhost:8080 | head -1
```

Dòng cuối phải là:

```text
HTTP/1.1 200 OK
```

Muốn xem bằng trình duyệt trên máy thật, mở một đường hầm SSH rồi vào `http://localhost:8080`. Đừng bỏ `127.0.0.1` ra khỏi lệnh `docker run` chỉ để xem cho tiện. Chạy lệnh dưới đây **trên máy thật**, thay user và IP cho đúng:

```bash
ssh -L 8080:127.0.0.1:8080 an@IP-CUA-LAB01
```

#### Bước 2. Nhìn cùng một tiến trình từ hai phía

```bash
docker exec lab-web ps
docker top lab-web
uname -r
docker exec lab-web uname -r
```

Trong container, nginx là PID 1. Lệnh `docker top` cho thấy cũng tiến trình đó nhưng mang số PID của máy chủ, ví dụ 2611. Hai lệnh `uname -r` ra **cùng một kernel**, vì container không có kernel riêng.

```text
PID   USER     TIME  COMMAND
    1 root      0:00 nginx: master process nginx -g daemon off;
   30 nginx     0:00 nginx: worker process
```

#### Bước 3. Hỏi container vài câu

```bash
docker logs --tail 3 lab-web
docker inspect -f '{{.State.Status}} PID={{.State.Pid}}' lab-web
docker stats --no-stream lab-web
docker ps -s --format 'table {{.Names}}\t{{.Size}}'
```

Cột cuối đáng nhìn kỹ nhất: lớp ghi của container chỉ vài chục kB, còn "virtual" là dung lượng của cả image đã giải nén.

```text
NAMES     SIZE
lab-web   81.9kB (virtual 72.1MB)
```

#### Bước 4. Làm mất dữ liệu, có chủ đích

Sửa trang chủ ngay trong container, xem thay đổi nằm ở đâu, rồi xóa container và tạo lại:

```bash
docker exec lab-web sh -c \
  'echo "<h1>Shop cua An</h1>" > /usr/share/nginx/html/index.html'
curl -s localhost:8080
docker diff lab-web | grep html
```

```bash
docker rm -f lab-web
docker run -d --name lab-web -p 127.0.0.1:8080:80 nginx:1.30-alpine
sleep 1
curl -s localhost:8080 | grep title
```

```text
<title>Welcome to nginx!</title>
```

Trang của bạn đã mất. Nó nằm trong lớp ghi, và lớp ghi đi theo container.

#### Bước 5. Lần này để dữ liệu ở volume

```bash
docker rm -f lab-web
docker volume create lab-html
docker run -d --name lab-web -p 127.0.0.1:8080:80 \
  -v lab-html:/usr/share/nginx/html nginx:1.30-alpine
docker exec lab-web sh -c \
  'echo "<h1>Shop cua An</h1>" > /usr/share/nginx/html/index.html'
```

Xóa và tạo lại đúng như bước 4:

```bash
docker rm -f lab-web
docker run -d --name lab-web -p 127.0.0.1:8080:80 \
  -v lab-html:/usr/share/nginx/html nginx:1.30-alpine
sleep 1
curl -s localhost:8080
```

```text
<h1>Shop cua An</h1>
```

#### Bước 6. Gọi nhau bằng tên

Thử gọi `lab-web` từ một container khác, đầu tiên là trên mạng mặc định:

```bash
docker run --rm busybox:1.38 wget -qO- -T 3 http://lab-web
```

```text
wget: bad address 'lab-web'
```

Giờ tạo một mạng riêng, cho `lab-web` vào đó rồi thử lại:

```bash
docker network create lab-net
docker network connect lab-net lab-web
docker run --rm --network lab-net busybox:1.38 \
  wget -qO- -T 3 http://lab-web
```

Lần này in ra trang của bạn. Chỉ mạng do bạn tạo mới có DNS theo tên container.

Thử tiếp: vẫn trong `lab-net`, đổi `http://lab-web` thành `http://localhost`. Bạn sẽ gặp `Connection refused`, vì `localhost` lúc này là chính container busybox.

#### Bước 7. Gây ra exit code 137

Lệnh `tail /dev/zero` đọc dữ liệu không bao giờ hết và nhét tất cả vào RAM. Vì có trần 64 MB nên chỉ container này chết, máy bạn không sao. **Đừng chạy khi thiếu cờ `--memory`.**

```bash
docker run --name lab-ram --memory 64m alpine:3.25 tail /dev/zero
echo "exit code: $?"
docker inspect -f 'OOMKilled={{.State.OOMKilled}}' lab-ram
```

```text
exit code: 137
OOMKilled=true
```

#### Bước 8. Đoán bệnh qua cột STATUS

Ba lệnh dưới đây đều có vấn đề. **Đoán trước** container nào sẽ chạy, container nào không, rồi mới gõ:

```bash
docker run -d --name lab-x1 alpine:3.25 lenh-khong-co
docker run -d --name lab-x2 -p 127.0.0.1:8080:80 nginx:1.30-alpine
docker run -d --name lab-x3 alpine:3.25
docker ps -a --filter name=lab-x --format 'table {{.Names}}\t{{.Status}}'
```

<details>
<summary><b>Mở để so với dự đoán của bạn</b></summary>

- `lab-x1` ở trạng thái **Created**, exit code 127. Thông báo có `executable file not found in $PATH`: image không có lệnh đó.
- `lab-x2` cũng **Created**, exit code 125, kèm `port is already allocated`. Container đã được tạo nhưng không khởi động được, và vẫn chiếm cái tên `lab-x2`.
- `lab-x3` là **Exited (0)**. Không có lỗi gì: shell không có ai gõ lệnh nên thoát, container dừng theo.

</details>

### Tự kiểm tra

- [ ] Giải thích được vì sao nginx có hai số PID khác nhau.
- [ ] `docker volume ls` có `lab-html`, và trang của bạn vẫn còn sau khi xóa container.
- [ ] Nói được lý do gọi `lab-web` bằng tên thì mạng mặc định báo lỗi, còn `lab-net` thì không.
- [ ] Đã thấy `OOMKilled=true` tận mắt.

### Dọn dẹp

Chỉ xóa đúng những thứ lab này đã tạo:

```bash
docker rm -f lab-web lab-ram lab-x1 lab-x2 lab-x3
docker network rm lab-net
docker volume rm lab-html
```

## Lab 2. Đóng gói shop-api ba lần

**Mục tiêu:** viết ba Dockerfile cho cùng một ứng dụng, đo dung lượng và thời gian build từng bản, và hiểu từng thay đổi mang lại điều gì.

### Chuẩn bị

- [ ] Đã xong Lab 1, còn trống ít nhất 8 GB ổ đĩa. Bản xấu rất nặng, và đó là ý của bài.
- [ ] Port 8080 và 5000 đang trống.

Tải sẵn các image nền để thời gian đo về sau không lẫn thời gian tải:

```bash
docker pull python:3.14
docker pull python:3.14-slim
docker pull hadolint/hadolint:v2.17.0
docker pull registry:3
```

### Các bước

#### Bước 1. Tạo ứng dụng

```bash
mkdir -p ~/docker-lab/shop-api
cd ~/docker-lab/shop-api
```

Tạo file `app.py`. Phần nói chuyện với database để dành cho Lab 3; khi chưa có biến `DB_HOST`, app trả về hai món hàng mẫu.

```python
import os
import socket
from pathlib import Path

import psycopg
from flask import Flask, jsonify, request

app = Flask(__name__)
DB_HOST = os.getenv("DB_HOST")
VERSION = os.getenv("APP_VERSION", "dev")


def connect():
    password = Path(os.environ["DB_PASSWORD_FILE"]).read_text().strip()
    return psycopg.connect(
        host=DB_HOST, dbname="shop", user="shop", password=password, connect_timeout=3
    )


@app.get("/")
def home():
    return jsonify(service="shop-api", version=VERSION, container=socket.gethostname())


@app.get("/healthz")
def healthz():
    return "ok\n"


@app.get("/products")
def list_products():
    if not DB_HOST:
        return jsonify(["ao thun", "giay the thao"])
    with connect() as db:
        rows = db.execute("SELECT name FROM products ORDER BY id").fetchall()
    return jsonify([row[0] for row in rows])


@app.post("/products")
def add_product():
    name = request.get_json()["name"]
    with connect() as db:
        db.execute("INSERT INTO products (name) VALUES (%s)", (name,))
    return jsonify(added=name), 201


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
```

Tạo file `requirements.txt`:

```text
flask==3.1.3
gunicorn==27.0.1
psycopg[binary]==3.3.11
```

#### Bước 2. Bản xấu

Tạo `Dockerfile.xau`. Nó chạy được, và rất giống những gì bạn sẽ gặp trong các dự án thật:

```dockerfile
FROM python:3.14
COPY . /app
WORKDIR /app
RUN apt-get update
RUN apt-get install -y vim curl
RUN pip install -r requirements.txt
EXPOSE 8080
CMD cd /app && python app.py
```

Giả làm một file backup bị bỏ quên trong thư mục, rồi build và bấm giờ:

```bash
head -c 150M /dev/urandom > backup.dump
time docker build -t shop-api:xau -f Dockerfile.xau .
```

Bây giờ sửa một dòng code rồi build lại, đúng như việc bạn làm vài chục lần mỗi ngày:

```bash
sed -i 's/ao thun/ao khoac/' app.py
time docker build -t shop-api:xau -f Dockerfile.xau .
```

Lần hai **không nhanh hơn**. `COPY . /app` đứng trước nên cache của mọi bước cài đặt phía sau bị bỏ đi.

#### Bước 3. Soi hậu quả của bản xấu

```bash
docker run --rm shop-api:xau ls -lh /app
docker run -d --name lab-api -p 127.0.0.1:8080:8080 shop-api:xau
sleep 3
curl -s localhost:8080
docker exec lab-api id
time docker stop lab-api
docker inspect -f '{{.State.ExitCode}}' lab-api
docker rm lab-api
```

Có ba chuyện cần thấy: file `backup.dump` nằm chình ình trong image, app chạy bằng `uid=0(root)`, và `docker stop` mất hơn 10 giây với exit code 137.

#### Bước 4. Thêm .dockerignore

Tạo file `.dockerignore`:

```text
.git
.env
*.dump
__pycache__/
Dockerfile*
.dockerignore
```

Build lại, để ý dòng `transferring context` trong phần in ra:

```bash
docker build -t shop-api:xau2 -f Dockerfile.xau .
```

Trên máy đo thử, context giảm từ 157 MB xuống khoảng 1 kB.

#### Bước 5. Bản gọn: base nhỏ, đúng thứ tự

Tạo `Dockerfile.gon`:

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 8080
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "app:app"]
```

```bash
time docker build -t shop-api:gon -f Dockerfile.gon .
sed -i 's/ao khoac/ao len/' app.py
time docker build -t shop-api:gon -f Dockerfile.gon .
```

Lần hai, các bước tới tận `pip install` đều ghi `CACHED`. Chỉ bước chép `app.py` phải chạy lại.

#### Bước 6. Bản tốt: multi-stage, user thường, healthcheck

Tạo file tên đúng là `Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.14-slim AS build
WORKDIR /src
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --prefix=/deps -r requirements.txt

FROM python:3.14-slim
RUN useradd --uid 10001 --create-home app
COPY --from=build /deps /usr/local
WORKDIR /app
COPY app.py .
ENV PYTHONUNBUFFERED=1
USER 10001
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", \
       "import urllib.request as u; u.urlopen('http://127.0.0.1:8080/healthz')"]
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "app:app"]
```

```bash
time docker build -t shop-api:1.0.0 .
sed -i 's/ao len/ao thun/' app.py
time docker build -t shop-api:1.0.0 .
docker run -d --name lab-api -p 127.0.0.1:8080:8080 shop-api:1.0.0
docker ps --filter name=lab-api --format '{{.Status}}'
```

Trạng thái ban đầu là `(health: starting)`. Đợi khoảng 10 giây rồi hỏi lại:

```bash
sleep 12
docker ps --filter name=lab-api --format '{{.Status}}'
curl -s localhost:8080/products
docker exec lab-api id
time docker stop lab-api
docker inspect -f '{{.State.ExitCode}}' lab-api
docker rm lab-api
```

```text
Up 12 seconds (healthy)
["ao thun","giay the thao"]
uid=10001(app) gid=10001(app) groups=10001(app)
```

Lần này app nhận được SIGTERM nên dừng gần như ngay lập tức, exit code 0.

#### Bước 7. Đặt ba bản cạnh nhau

```bash
docker images shop-api
```

Cột **CONTENT SIZE** là dung lượng nén, tức là phần phải tải qua mạng. Cột **DISK USAGE** gồm cả bản đã giải nén. Điền số của bạn vào cột cuối:

| Bản | CONTENT SIZE | DISK USAGE | Sửa code rồi build lại | `docker stop` | Máy của bạn |
|---|---|---|---|---|---|
| `xau` | 612 MB | 2,1 GB | 1 phút 8 giây | 10,1 giây | |
| `xau2`, có .dockerignore | 455 MB | 1,79 GB | 1 phút 11 giây | như trên | |
| `gon` | 55 MB | 252 MB | 0,2 giây | 0,3 giây | |
| `1.0.0`, bản tốt | 51 MB | 237 MB | khoảng 1 giây | 0,3 giây | |

Bản tốt không nhỏ hơn bản gọn bao nhiêu, vì cả ba thư viện đều có gói dựng sẵn. Cái được của nó nằm ở chỗ khác: user thường, healthcheck, và cache giữ lại các gói pip khi bạn thêm thư viện mới.

#### Bước 8. Nhờ hadolint soát

```bash
for f in Dockerfile.xau Dockerfile.gon Dockerfile; do
  echo "== $f"
  docker run --rm -i hadolint/hadolint:v2.17.0 < "$f"
done
```

Bản xấu bị nhắc bảy chỗ, hai bản sau sạch. Vài mã đáng nhớ:

| Mã | Nhắc điều gì |
|---|---|
| DL3009 | Cài xong mà không xóa danh sách gói của apt |
| DL3015 | Thiếu `--no-install-recommends` nên kéo theo gói thừa |
| DL3042 | `pip` để lại cache trong image |
| DL3025 | CMD viết dạng shell thay vì dạng exec |

#### Bước 9. Đẩy lên một registry của riêng bạn

Đẩy lên Docker Hub hay GHCR thì cần tài khoản. Registry chạy ngay trên máy cho bạn tập đủ các động tác mà không cần đăng ký gì:

```bash
docker run -d --name lab-registry -p 127.0.0.1:5000:5000 registry:3
sleep 2
docker tag shop-api:1.0.0 localhost:5000/shop-api:1.0.0
docker push localhost:5000/shop-api:1.0.0
docker buildx imagetools inspect localhost:5000/shop-api:1.0.0
```

Ghi lại dòng `Digest: sha256:...`. Đó là tên không bao giờ đổi nghĩa của image này. Với GHCR, chỉ cần thay `localhost:5000` bằng `ghcr.io/ten-ban` và `docker login ghcr.io` trước.

#### Thử thách thêm

Thêm dòng `requests==2.32.5` vào `requirements.txt`, build lại bản gọn và bản tốt rồi so thời gian. Cache mount giúp được gì? Thử xong thì xóa dòng đó đi.

### Tự kiểm tra

- [ ] Bảng ở bước 7 đã có số của bạn.
- [ ] Bản tốt chạy bằng `uid=10001`, dừng trong khoảng một giây, exit code 0.
- [ ] hadolint không nhắc gì với `Dockerfile`.
- [ ] Giải thích được vì sao sửa `app.py` thì bản xấu cài lại mọi thứ, còn bản gọn thì không.

### Dọn dẹp

Giữ lại thư mục `~/docker-lab/shop-api` và image `shop-api:1.0.0` cho Lab 3:

```bash
docker rm -f lab-registry
docker rmi shop-api:xau shop-api:xau2 shop-api:gon
docker rmi localhost:5000/shop-api:1.0.0
docker rmi python:3.14
rm ~/docker-lab/shop-api/backup.dump
```

## Lab 3. Cả ứng dụng trong một file Compose

**Mục tiêu:** chạy nginx, `shop-api` và PostgreSQL bằng một lệnh, dữ liệu còn nguyên sau khi tạo lại container, rồi tự tìm ra năm lỗi trong một file Compose hỏng.

### Chuẩn bị

- [ ] Đã xong Lab 2, có thư mục `~/docker-lab/shop-api` với `app.py`, `requirements.txt`, `Dockerfile`, `.dockerignore`.
- [ ] `docker compose version` in ra v2 trở lên. Bản v5 dùng y hệt.
- [ ] Port 8080 và 8081 đang trống.

### Các bước

#### Bước 1. Mật khẩu và dữ liệu ban đầu

```bash
cd ~/docker-lab/shop-api
openssl rand -hex 16 > db_password.txt
echo 'db_password.txt' >> .dockerignore
echo 'db_password.txt' >> .gitignore
```

Tạo file `init.sql`. PostgreSQL chỉ chạy file này **một lần**, khi volume còn trống:

```sql
CREATE TABLE products (
  id   int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL
);
INSERT INTO products (name) VALUES ('ao thun'), ('giay the thao');
```

Tạo file `nginx.conf`:

```nginx
resolver 127.0.0.11 valid=5s;

upstream shop_api {
  zone shop_api 64k;
  server api:8080 resolve;
}

server {
  listen 80;
  location / {
    proxy_pass http://shop_api;
    proxy_set_header Host $host;
  }
}
```

`127.0.0.11` là DNS có sẵn trong mỗi mạng bạn tạo. Nhờ hai dòng `resolver` và `resolve`, nginx hỏi lại địa chỉ của `api` sau mỗi vài giây. Thiếu chúng, tạo lại container api là nginx có thể trỏ vào địa chỉ cũ và báo 502.

#### Bước 2. Viết compose.yaml

```yaml
name: shop

services:
  web:
    image: nginx:1.30-alpine-slim
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks: [front]
    depends_on:
      api:
        condition: service_healthy

  api:
    build: .
    image: shop-api:1.0.0
    environment:
      DB_HOST: db
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    networks: [front, back]
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_USER: shop
      POSTGRES_DB: shop
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes:
      - db-data:/var/lib/postgresql
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks: [back]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U shop -d shop"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

networks:
  front:
  back:
    internal: true

volumes:
  db-data:

secrets:
  db_password:
    file: ./db_password.txt
```

Kiểm tra cú pháp trước khi chạy. Không in gì là tốt:

```bash
docker compose config --quiet
```

#### Bước 3. Bật tất cả

```bash
docker compose up -d --build --wait
docker compose ps --format 'table {{.Service}}\t{{.Status}}'
```

`--wait` giữ dấu nhắc lại cho tới khi các dịch vụ có healthcheck đều khỏe. Thứ tự luôn là db, rồi api, rồi web.

```text
SERVICE   STATUS
api       Up 6 seconds (healthy)
db        Up 12 seconds (healthy)
web       Up Less than a second
```

#### Bước 4. Dùng thử

```bash
curl -s localhost:8080/products
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"name":"mu len"}' localhost:8080/products
curl -s localhost:8080/products
docker compose exec db psql -U shop -d shop -c 'SELECT * FROM products'
```

```text
["ao thun","giay the thao"]
{"added":"mu len"}
["ao thun","giay the thao","mu len"]
```

#### Bước 5. Chứng minh hai mạng thật sự tách nhau

`web` chỉ ở mạng `front`, còn `db` chỉ ở mạng `back`. Từ `web` thử gọi sang `db`:

```bash
docker compose exec web wget -qO- -T 3 http://db:5432
```

```text
wget: bad address 'db:5432'
```

Kẻ xấu chiếm được nginx cũng chưa chạm tới database.

#### Bước 6. Xóa container, giữ dữ liệu

```bash
docker compose down
docker volume ls --filter name=shop
docker compose up -d --wait
curl -s localhost:8080/products
```

"mu len" vẫn còn. Volume `shop_db-data` không bị `down` đụng tới. Chỉ `down -v` mới xóa nó.

#### Bước 7. Nhân api lên ba bản

```bash
docker compose up -d --scale api=3 --wait
sleep 6
for i in 1 2 3 4 5 6; do curl -s localhost:8080/; done
```

Trường `container` đổi qua lại giữa ba tên: nginx đang chia đều request. Dịch vụ `api` nhân bản được là nhờ nó không giữ dữ liệu, và không publish port riêng.

#### Bước 8. Tắt database xem app nói gì

```bash
docker compose stop db
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/healthz
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/products
docker compose start db
```

```text
200
500
```

`/healthz` chỉ nói tiến trình web còn sống, không nói database có ổn không. Đừng vội cho nó kiểm tra cả database: lúc đó database chớp một cái là mọi bản api cùng bị coi là hỏng. Bài 04 tách hai câu hỏi này thành liveness và readiness.

Xong thì tắt, để nhường chỗ cho phần sau:

```bash
docker compose down
```

### Phần gỡ lỗi. File Compose này hỏng năm chỗ

Một đồng nghiệp nhờ bạn xem giúp. File đúng cú pháp nhưng không chạy được. Lưu vào `compose.hong.yaml`, cạnh các file cũ:

```yaml
name: shop-hong

services:
  web:
    image: nginx:1.30-alpine-slim
    ports:
      - "127.0.0.1:8081:8080"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks: [front]
    depends_on:
      api:
        condition: service_healthy

  api:
    image: shop-api:1.0.0
    command: ["gunicorn", "--bind", "127.0.0.1:8080", "app:app"]
    environment:
      DB_HOST: localhost
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    networks: [front, back]
    healthcheck:
      test: ["CMD", "curl", "-f", "http://127.0.0.1:8080/healthz"]
      interval: 5s
      retries: 3
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_USER: shop
      POSTGRES_DB: shop
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes:
      - db-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks: [back]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U shop -d shop"]
      interval: 5s
      retries: 10

networks:
  front:
  back:
    internal: true

volumes:
  db-data:

secrets:
  db_password:
    file: ./db_password.txt
```

```bash
docker compose -f compose.hong.yaml up -d --wait
docker compose -f compose.hong.yaml ps -a
docker compose -f compose.hong.yaml logs --tail 20 db
```

Luật chơi: sửa **từng lỗi một**, chạy lại lệnh `up`, rồi đọc triệu chứng tiếp theo. Mục tiêu là lệnh này trả về danh sách sản phẩm:

```bash
curl -s localhost:8081/products
```

Gợi ý về cách nhìn, chưa phải lời giải:

- Container đã thoát thì đọc log của nó.
- Container `unhealthy` thì xem chính lệnh kiểm tra đã in ra gì: `docker inspect -f '{{json .State.Health.Log}}' shop-hong-api-1`
- Gọi từ ngoài không được thì thử gọi từ trong ra: vào `web` gọi `api`, rồi vào `api` gọi chính nó.

<details>
<summary><b>Lời giải: năm lỗi, theo thứ tự bạn sẽ gặp</b></summary>

1. **db thoát ngay, `Exited (1)`.** Log nói rõ: từ bản 18, image PostgreSQL muốn gắn volume vào thư mục cha. Sửa `db-data:/var/lib/postgresql/data` thành `db-data:/var/lib/postgresql`.
2. **api `unhealthy`.** Log của lệnh kiểm tra ghi `exec: "curl": executable file not found in $PATH`. Image slim không có curl. Xóa cả khối `healthcheck` của api, để dùng lại HEALTHCHECK viết bằng Python đã có trong image.
3. **`curl: (56) Recv failure: Connection reset by peer`.** Mọi container đều chạy, nhưng web publish vào port 8080 trong khi nginx nghe ở port 80. Sửa thành `"127.0.0.1:8081:80"`.
4. **502 Bad Gateway.** Từ `web` gọi `http://api:8080` bị `Connection refused`, còn trong chính `api` thì gọi được. gunicorn đang nghe ở `127.0.0.1` nên chỉ mình nó gọi được. Sửa `127.0.0.1:8080` trong dòng `command` thành `0.0.0.0:8080`, hoặc xóa hẳn dòng đó.
5. **500 Internal Server Error ở `/products`.** Log của api: `connection to server at "127.0.0.1", port 5432 failed: Connection refused`. `localhost` trong container api là chính nó. Sửa thành `DB_HOST: db`.

Xong hết thì so lại với `compose.yaml` của bạn. Nhìn kỹ thứ tự triệu chứng: container chết, rồi unhealthy, rồi không kết nối được, rồi 502, rồi 500. Mỗi lần sửa đúng, lỗi dịch vào sâu thêm một lớp.

</details>

### Tự kiểm tra

- [ ] `docker compose up -d --wait` thành công từ con số không, không phải chạy hai lần.
- [ ] Thêm một sản phẩm, `down` rồi `up`, sản phẩm vẫn còn.
- [ ] `web` không gọi được `db`, và bạn nói được vì sao.
- [ ] File hỏng đã chạy, sửa đúng năm chỗ và giải thích được từng chỗ.

### Dọn dẹp

`-v` xóa cả dữ liệu của hai project trong lab. Hãy chắc là bạn đang đứng đúng thư mục:

```bash
cd ~/docker-lab/shop-api
docker compose -f compose.hong.yaml down -v
docker compose down -v
docker ps -a --filter name=shop
docker volume ls --filter name=shop
```

Hai lệnh cuối chỉ còn dòng tiêu đề là sạch. Giữ lại thư mục này: Bài 03 trở đi sẽ mang chính `shop-api` lên Kubernetes.

## Nếu bị vướng

| Bạn thấy | Thử cách này |
|---|---|
| `permission denied while trying to connect to the Docker daemon socket` | User chưa vào nhóm `docker`, hoặc chưa đăng nhập lại. Tạm thời dùng `sudo docker` |
| `port is already allocated` | `docker ps` xem container nào giữ port, hoặc `sudo ss -tlnp` xem chương trình ngoài Docker. Đổi số bên trái dấu hai chấm |
| `The container name is already in use` | Container cũ cùng tên vẫn còn. `docker rm -f TEN` rồi chạy lại |
| `toomanyrequests` khi kéo image | Hết lượt miễn phí của Docker Hub. `docker login` bằng tài khoản miễn phí, hoặc đợi vài giờ |
| `service "db" refers to undefined volume` | Có dùng volume nhưng chưa khai báo ở mục `volumes:` cuối file |
| Sửa `init.sql` hoặc đổi mật khẩu mà không thấy tác dụng | Chỉ có hiệu lực khi volume trống. Dữ liệu lab bỏ được thì `docker compose down -v` rồi `up` |
| api báo `PermissionError: /run/secrets/db_password` | File mật khẩu đang để quyền 600 nên user 10001 không đọc được. Trong lab, `chmod 644 db_password.txt` |
| `no space left on device` | `docker system df` xem loại nào chiếm nhiều, rồi `docker image prune` và `docker builder prune` |

## Quiz

Câu 1 đến 7 thuộc Bài 01, câu 8 đến 14 thuộc Bài 02. Chọn đáp án trước rồi hãy mở.

### Câu 1

Bạn chạy `docker run -d --name thu ubuntu:26.04`. Lệnh trả về một mã dài, nhưng `docker ps` không có gì. Vì sao?

- **A.** Image chưa kéo xong nên container còn đang xếp hàng
- **B.** Shell không có ai gõ lệnh nên thoát, container dừng theo
- **C.** Thiếu cờ `-p` nên Docker ẩn container này khỏi danh sách
- **D.** Ubuntu quá nặng nên bị kill vì hết RAM

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Container sống theo chương trình chính. `docker ps -a` sẽ cho thấy nó ở trạng thái Exited (0), tức là không có lỗi gì. ([Bài 01 trang 15](../slides/01-docker-fundamentals.pdf))

</details>

### Câu 2

Server bật ufw, chỉ mở port 22 và 80. PostgreSQL chạy với `-p 5432:5432` và người ngoài Internet vẫn kết nối được. Sửa thế nào?

- **A.** Thêm luật `ufw deny 5432` rồi khởi động lại ufw
- **B.** Đổi mật khẩu database cho dài hơn
- **C.** Đổi sang `-p 15432:5432` để khó đoán
- **D.** Bind vào 127.0.0.1, hoặc bỏ hẳn `-p`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Docker thêm luật đi trước ufw, nên luật deny của ufw không chặn được port đã publish. Container khác cùng mạng gọi thẳng db:5432, không cần `-p`. ([Bài 01 trang 19](../slides/01-docker-fundamentals.pdf))

</details>

### Câu 3

Hai container `api` và `db` cùng nằm trong mạng `shop-net`. api đặt `DB_HOST=localhost` và báo Connection refused. Sửa thế nào?

- **A.** Đổi `DB_HOST` thành `db`, tên của container kia
- **B.** Publish port 5432 của db ra ngoài máy chủ
- **C.** Chuyển cả hai về mạng bridge mặc định
- **D.** Khởi động lại db rồi chờ thêm vài giây

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Trong container, localhost là chính nó. Mạng do bạn tạo có DNS theo tên, nên gọi bằng tên container là tới. ([Bài 01 trang 20](../slides/01-docker-fundamentals.pdf))

</details>

### Câu 4

Container dừng với exit code 137. `docker inspect` cho thấy `OOMKilled` là `false`. Khả năng cao nhất là gì?

- **A.** Container vượt quá trần RAM đã đặt
- **B.** Image được build cho loại CPU khác
- **C.** App không thoát kịp sau SIGTERM nên bị SIGKILL
- **D.** Lệnh khởi động không tồn tại trong image hoặc sai đường dẫn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** 137 nghĩa là chết vì SIGKILL. Hết RAM thì OOMKilled là true. Còn lại thường là `docker stop` đã chờ đủ 10 giây. Sai CPU báo exec format error, thiếu lệnh thì ra 127. ([Bài 01 trang 24](../slides/01-docker-fundamentals.pdf))

</details>

### Câu 5

An không được cấp sudo trên server, nhưng được thêm vào nhóm `docker` để tự xem log container. Nhận định nào đúng?

- **A.** An chỉ xem được log, không sửa được gì
- **B.** An có quyền tương đương root trên server đó
- **C.** An chỉ điều khiển được container do mình tạo
- **D.** An vẫn phải gõ sudo mỗi khi dùng docker

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Ai điều khiển được dockerd thì gắn được cả ổ đĩa máy chủ vào container rồi đọc, ghi tùy ý. Chỉ cần xem log thì nên gom log ra một chỗ khác. ([Bài 01 trang 14](../slides/01-docker-fundamentals.pdf))

</details>

### Câu 6

App lưu ảnh người dùng vào `/app/uploads`. Mỗi lần deploy, container cũ bị xóa rồi chạy lại từ image mới, và ảnh mất sạch. Nguyên nhân?

- **A.** Ảnh nằm trong lớp ghi của container cũ
- **B.** Image mới có thư mục uploads trống nên ghi đè lên volume
- **C.** `docker rm` xóa luôn mọi volume có tên
- **D.** Thiếu cờ `--restart unless-stopped`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Lớp ghi bị xóa cùng container. Gắn một volume vào /app/uploads thì ảnh sống qua mọi lần deploy. ([Bài 01 trang 10](../slides/01-docker-fundamentals.pdf))

</details>

### Câu 7

Image build trên MacBook chip M chạy tốt ở máy bạn. Lên server Intel thì container báo `exec format error`. Nên làm gì?

- **A.** Thêm `chmod +x` cho file chạy trong image
- **B.** Cài lại Docker Engine trên server
- **C.** Đổi base image từ slim sang alpine
- **D.** Build thêm bản linux/amd64 bằng buildx

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Chip M là arm64, server Intel là amd64. Đổi base image mà vẫn build cho arm64 thì lỗi y nguyên. ([Bài 01 trang 11](../slides/01-docker-fundamentals.pdf))

</details>

### Câu 8

Mỗi lần sửa một dòng trong `app.py`, build lại đều mất thêm một phút cài thư viện. Dockerfile có `COPY . .` rồi tới `RUN pip install`. Sửa thế nào?

- **A.** Thêm cờ `--no-cache` khi build để khỏi dùng nhầm kết quả cũ
- **B.** Gộp hai lệnh thành một dòng RUN duy nhất
- **C.** Chép requirements.txt và cài trước, chép code sau
- **D.** Chuyển sang máy build có nhiều CPU hơn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Một bước đổi thì mọi bước phía sau phải chạy lại. Đưa thứ ít đổi lên trước thì lần build sau dùng lại được bước cài thư viện. ([Bài 02 trang 10](../slides/02-dockerfile-and-compose.pdf))

</details>

### Câu 9

`docker stop` lúc nào cũng mất đúng 10 giây. Dockerfile kết thúc bằng `CMD cd /app && python app.py`. Cách sửa gọn nhất?

- **A.** Dùng `WORKDIR`, rồi viết CMD dạng exec
- **B.** Luôn dùng `docker kill` cho nhanh
- **C.** Tăng thời gian chờ bằng `docker stop -t 60`
- **D.** Đổi CMD thành ENTRYPOINT, giữ nguyên câu lệnh

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Dạng shell khiến sh là PID 1, còn app không nhận được SIGTERM. Đổi sang ENTRYPOINT mà vẫn viết dạng shell thì không khác gì. ([Bài 02 trang 7](../slides/02-dockerfile-and-compose.pdf))

</details>

### Câu 10

Đồng nghiệp truyền token npm bằng `ARG`, có `RUN rm .npmrc` ở cuối, và image đã đẩy lên registry công khai. Việc đầu tiên cần làm là gì?

- **A.** Xóa tag đó trên registry rồi đẩy bản mới
- **B.** Thu hồi token, sau đó build lại bằng secret mount
- **C.** Chuyển repo sang chế độ private
- **D.** Không cần làm gì, vì file .npmrc đã bị xóa

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** `docker history` in ra giá trị ARG, và file đã xóa vẫn còn trong layer trước. Ai kéo image rồi là đã có token, nên phải thu hồi trước. ([Bài 02 trang 16](../slides/02-dockerfile-and-compose.pdf))

</details>

### Câu 11

Trong Compose, api có `depends_on: [db]`. Lần chạy đầu trên máy mới, api báo Connection refused rồi chết. Chạy lại lần hai thì được. Sửa thế nào?

- **A.** Viết service db lên trước api, vì Compose chạy từ trên xuống
- **B.** Tăng RAM cho db để nó khởi động nhanh hơn
- **C.** Đổi `DB_HOST` từ tên sang địa chỉ IP của db
- **D.** Thêm healthcheck cho db và `condition: service_healthy`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Viết gọn thì Compose chỉ chờ container db chạy, chưa chờ database nhận kết nối. Lần đầu lâu hơn vì còn phải khởi tạo dữ liệu. Thứ tự viết trong file không có tác dụng gì. ([Bài 02 trang 24](../slides/02-dockerfile-and-compose.pdf))

</details>

### Câu 12

Production chạy `shop-api:latest`. Bản vừa deploy bị lỗi, cả nhóm muốn quay về bản hôm qua nhưng không ai biết đó là image nào. Từ nay nên làm gì?

- **A.** Chạy `docker pull` ngay trước mỗi lần deploy để chắc có bản mới
- **B.** Lưu image của từng ngày ra file tar trên server
- **C.** Gắn tag theo phiên bản hoặc mã commit, deploy đúng tag đó
- **D.** Đặt tên tag là `stable` thay cho `latest`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** latest hay stable đều là tag bị ghi đè. Mỗi bản một tag riêng thì quay lui chỉ là đổi một dòng. ([Bài 02 trang 20](../slides/02-dockerfile-and-compose.pdf))

</details>

### Câu 13

Để dọn máy, bạn gõ `docker compose down -v` trong thư mục của một ứng dụng đang có dữ liệu thật. Chuyện gì xảy ra?

- **A.** Container, mạng và cả volume dữ liệu đều bị xóa
- **B.** Chỉ container và mạng bị xóa, `-v` là in ra chi tiết hơn
- **C.** Volume được nén lại rồi mới xóa container
- **D.** Compose hỏi xác nhận trước khi xóa volume

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Với `down`, `-v` là volumes, không phải verbose, và không có câu hỏi nào. Không có `-v` thì dữ liệu còn nguyên. ([Bài 02 trang 27](../slides/02-dockerfile-and-compose.pdf))

</details>

### Câu 14

Image dựa trên `python:3.14-slim`, app trả lời bình thường nhưng container luôn **unhealthy**. HEALTHCHECK là `CMD curl -f http://127.0.0.1:8080/healthz`. Nguyên nhân dễ gặp nhất?

- **A.** HEALTHCHECK phải gọi qua IP của máy chủ
- **B.** Image slim không có curl nên lệnh kiểm tra luôn lỗi
- **C.** Container cần cờ `--restart` thì mới healthy
- **D.** Port 8080 chưa được publish ra ngoài

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Lệnh kiểm tra chạy bên trong container, nên công cụ nó cần phải có sẵn trong image. Xem `.State.Health.Log` là thấy ngay. ([Bài 02 trang 17](../slides/02-dockerfile-and-compose.pdf))

</details>

### Bạn đang ở đâu?

- **12 đến 14 câu:** sẵn sàng cho Bài 03 về Kubernetes.
- **8 đến 11 câu:** mở lại các trang ghi cạnh câu sai, đọc lướt là đủ.
- **Dưới 8 câu:** làm lại Lab 3 mà không nhìn lời giải, rồi quay lại đây.
