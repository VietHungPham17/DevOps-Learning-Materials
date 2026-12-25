# Bài 02: Viết Dockerfile tốt và chạy nhiều container bằng Compose

> Xem bản trình chiếu có sơ đồ đầy đủ: [02-dockerfile-and-compose.pdf](../slides/02-dockerfile-and-compose.pdf) | Thực hành: [Lab & Quiz](../labs/01-02-docker-lab-quiz.md) | [Mục lục Module 4](../README.md)

Từ một Dockerfile chạy được, bài này đi tới một image nhỏ, build nhanh và an toàn. Sau đó ghép ứng dụng, database và nginx lại bằng một file Compose.

Ứng dụng xuyên suốt là `shop-api`, một API bán hàng nhỏ viết bằng Python. Số đo lấy trên máy ảo Ubuntu 26.04 chip ARM, 4 vCPU. Máy bạn sẽ ra số khác, nhất là thời gian vì còn tùy mạng.

## 1. Đọc và viết Dockerfile

*Slide trang 3 đến 7*

### Dockerfile đầu tiên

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
docker build -t shop-api:1.0.0 .
docker run -d -p 127.0.0.1:8080:8080 shop-api:1.0.0
```

Dấu chấm cuối lệnh build là **build context**: thư mục mà Docker được phép lấy file từ đó. App trong container phải nghe ở `0.0.0.0`. Nghe ở `127.0.0.1` thì chỉ chính container đó gọi được, publish port cũng vô ích.

### Bốn cặp lệnh dễ nhầm

| Cặp | Khác nhau ở đâu | Chọn thế nào |
|---|---|---|
| `RUN` và `CMD` | RUN chạy lúc build. CMD chạy lúc container bật | Cài đặt thì RUN, chạy app thì CMD |
| `COPY` và `ADD` | ADD biết tải URL và tự giải nén tar | Dùng COPY, trừ khi cần đúng hai việc đó |
| `ARG` và `ENV` | ARG chỉ có lúc build. ENV còn mãi trong container | Số phiên bản: ARG. Cấu hình mặc định: ENV |
| `EXPOSE` và `-p` | EXPOSE chỉ là ghi chú. `-p` mới mở port | Viết EXPOSE cho người đọc |

Với Python, đặt `ENV PYTHONUNBUFFERED=1` để log in ra ngay. Thiếu nó, `docker logs` có thể trống trơn dù app đang chạy.

### ENTRYPOINT và CMD

`ENTRYPOINT` là chương trình cố định, `CMD` là phần tham số mặc định mà người chạy đổi được. Chỉ dùng CMD là đủ cho đa số ứng dụng, và `shop-api` làm theo cách này. Dùng ENTRYPOINT khi image đóng vai một công cụ dòng lệnh, hoặc cần một script chuẩn bị trước.

| Dạng viết | Ví dụ | Chuyện gì xảy ra |
|---|---|---|
| exec, nên dùng | `CMD ["gunicorn", "app:app"]` | Chạy thẳng chương trình, nó là PID 1 |
| shell | `CMD cd /app && python app.py` | Bọc trong `/bin/sh -c`, shell là PID 1 |

Dạng exec phải dùng nháy kép vì đó là JSON.

### PID 1 và chuyện tắt mất 10 giây

`docker stop` gửi SIGTERM cho PID 1. PID 1 mà là shell thì tín hiệu dừng lại ở đó, app không hay biết, và sau 10 giây bị SIGKILL.

| Bản | PID 1 | Thời gian dừng | Exit code |
|---|---|---|---|
| Dạng shell | `/bin/sh -c ...` | 10,1 giây | 137 |
| Dạng exec | `gunicorn` | 0,3 giây | 0 |

- Bắt buộc phải qua script thì dòng cuối viết `exec gunicorn ...` để app thay chỗ shell.
- App không tự xử lý SIGTERM, hoặc đẻ nhiều tiến trình con, thì thêm `docker run --init` hay `init: true` trong Compose.

## 2. Build nhanh, image nhỏ

*Slide trang 8 đến 13*

### Build context và .dockerignore

`COPY . .` mang theo cả những thứ bạn quên mất: `.git`, `.env`, file backup. Chúng làm build chậm, làm lộ bí mật, và làm hỏng cache mỗi khi đổi. Tạo file `.dockerignore`:

```text
.git
.env
*.dump
__pycache__/
```

`RUN rm` ở dòng sau không giấu được gì và image cũng không nhỏ đi, vì file vẫn còn trong layer trước.

### Thứ tự lệnh quyết định cache

Một bước thay đổi thì mọi bước **phía sau** phải chạy lại. Với COPY, Docker so nội dung file. Với RUN, Docker so câu lệnh. Vậy thứ ít đổi đặt trước, thứ hay đổi đặt sau: chép `requirements.txt` và cài thư viện trước, chép code sau cùng.

Vì RUN chỉ so câu lệnh, để `apt-get update` riêng một dòng sẽ dùng mãi danh sách gói cũ. Hãy gộp và dọn luôn trong cùng một lệnh:

```dockerfile
FROM python:3.14-slim
RUN apt-get update \
    && apt-get install -y --no-install-recommends libpq5 \
    && rm -rf /var/lib/apt/lists/*
```

### Multi-stage build

```mermaid
flowchart LR
  A[Stage build<br>trình biên dịch, cache, mã nguồn] -->|COPY --from=build| B[Stage cuối<br>chỉ có thứ để chạy]
  B --> C[(Registry)]
```

Chỉ stage cuối thành image. Go, Java, Node hoặc gói Python cần gcc được lợi nhiều nhất, vì bộ công cụ nặng hàng trăm MB ở lại stage build. Với `shop-api`, mọi gói đều có bản dựng sẵn nên chỉ bớt chút ít: 55 MB còn 51 MB.

### Chọn base image

| Base | Tải về (arm64) | Có gì bên trong | Nên biết |
|---|---|---|---|
| `python:3.14` | 424 MB | Debian, git, gcc | Tiện để build, quá nặng để chạy |
| `python:3.14-slim` | 46 MB | Debian tối giản, có shell | **Lựa chọn mặc định nên dùng** |
| `python:3.14-alpine` | 19 MB | Alpine, dùng musl thay glibc | Gói không có bản dựng sẵn cho musl phải tự biên dịch |
| distroless python3 | 23 MB | Chỉ Python, không shell, không apt | Ít lỗ hổng hơn, nhưng không exec vào được |
| distroless static | 0,9 MB | Gần như trống | Cho chương trình Go, Rust biên dịch tĩnh |

Đừng để `FROM python` trống tag. `python:3.14-slim` nhận bản vá mỗi lần bạn build lại. Thêm digest thì cố định hoàn toàn, nhưng phải có công cụ nhắc cập nhật.

### Kết quả đo trên shop-api

| Bản | Tải về | Trên đĩa | Build lại sau khi sửa code |
|---|---|---|---|
| 1. Bản xấu: `python:3.14`, `COPY . .` đứng trước | 612 MB | 2,1 GB | 1 phút 8 giây |
| 1b. Bản xấu, thêm `.dockerignore` | 455 MB | 1,79 GB | 1 phút 11 giây |
| 2. Slim, đúng thứ tự | 55 MB | 252 MB | 0,2 giây |
| 3. Multi-stage, user thường, healthcheck | 51 MB | 237 MB | Khoảng 1 giây |

Base image đã tải sẵn trước khi đo. Bản 1 phụ thuộc mạng, vì mỗi lần đều phải tải lại gói; lúc mạng nghẽn, chính máy này mất gần 3 phút. Bản 3 chậm hơn bản 2 một chút vì dòng `# syntax=` khiến BuildKit hỏi registry mỗi lần build.

## 3. Image đáng tin

*Slide trang 14 đến 20*

### Bản Dockerfile đầy đủ

Đây là bản bạn sẽ viết trong Lab 2, gom hết những điều ở phần này:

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
  CMD ["python", "-c", "import urllib.request as u; u.urlopen('http://127.0.0.1:8080/healthz')"]
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "app:app"]
```

### Chạy bằng user thường

Mặc định container chạy bằng root. Hai dòng `useradd` và `USER` là đủ để đổi. Ghi số UID thay vì tên để Kubernetes kiểm tra được. Gặp `Permission denied` sau khi thêm USER thì thường là app đang ghi vào thư mục của root: sửa quyền thư mục đó, đừng quay lại root.

### Secret khi build

Giá trị truyền bằng `ARG` nằm lại trong lịch sử image, ai cầm image cũng đọc được bằng `docker history`. BuildKit cho RUN mượn tạm secret, xong lệnh là thu lại:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=secret,id=npm_token,env=NPM_TOKEN \
    npm ci
```

```bash
docker build --secret id=npm_token,src=token.txt .
```

> [!WARNING]
> Lỡ đưa secret vào image rồi thì coi như đã lộ. Đổi secret đó trước, dọn image sau.

### HEALTHCHECK

HEALTHCHECK hỏi app định kỳ xem có phục vụ được không. Image slim không có curl, nên bản trên mượn luôn Python. `--start-period` là quãng đầu trượt không tính, cho app kịp khởi động.

| Ai đọc kết quả | Làm gì khi unhealthy |
|---|---|
| `docker run` | Chỉ ghi vào cột STATUS, **không** tự khởi động lại |
| Compose | Quyết định khi nào bật dịch vụ phụ thuộc |
| Kubernetes | Bỏ qua, dùng probe riêng, học ở Bài 04 |

### BuildKit: cache mount và build đa kiến trúc

Cache mount giữ gói đã tải trên máy build, dùng lại giữa các lần và không lọt vào image. Khi thêm một thư viện vào `shop-api`, bản có cache mount build mất 9 giây, bản không có mất 29 giây.

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t ghcr.io/ten-ban/shop-api:1.4.0 --push .
```

RUN của kiến trúc khác cần giả lập QEMU và chậm hơn nhiều. Báo `exec /bin/sh: exec format error` lúc build là máy chưa có QEMU. Trong CI, nên build mỗi loại trên đúng máy loại đó.

### Quét lỗ hổng và SBOM

```bash
grype shop-api:1.0.0 --only-fixed
docker build --check .
hadolint Dockerfile
```

Kết quả quét thật bằng Grype 0.124, dữ liệu lỗ hổng ngày 23/12/2026. Bạn quét hôm khác sẽ ra số khác:

| Image | Tổng | High và Critical | Đã có bản vá |
|---|---|---|---|
| shop-api bản xấu, từ `python:3.14` | 2.601 | 556 | 9 |
| shop-api bản tốt, từ `python:3.14-slim` | 208 | 66 | 9 |
| `python:3.14-alpine`, chưa có app | 27 | 12 | 22 |

Cùng một app, bớt gói thừa là bớt hơn 90% cảnh báo.


- **SBOM** là bảng thành phần của image: gói gì, bản nào. Có lỗ hổng mới thì tra bảng, khỏi quét lại từ đầu. Tạo kèm lúc build bằng `--sbom=true`.
- **Đừng đòi về 0.** Ưu tiên lỗ hổng nặng và đã có bản vá. Cách vá thường chỉ là build lại với base mới, nên hẹn CI build lại hằng tuần.
- **Ghim công cụ quét** bằng digest hoặc mã commit. Tháng 3/2026, bản Trivy 0.69.4 và nhiều tag của trivy-action từng bị cài mã độc.

### Tag và registry

| Registry | Tên image |
|---|---|
| Docker Hub | `ten-ban/shop-api:1.4.0` |
| GHCR | `ghcr.io/ten-ban/shop-api:1.4.0` |
| Amazon ECR | `111122223333.dkr.ecr.ap-southeast-1.amazonaws.com/shop-api:1.4.0` |

```bash
echo "$CR_PAT" | docker login ghcr.io -u ten-ban --password-stdin
docker tag shop-api:1.4.0 ghcr.io/ten-ban/shop-api:1.4.0
docker push ghcr.io/ten-ban/shop-api:1.4.0
```

Build một lần, rồi mang đúng digest đó qua test, staging, production. Đừng deploy bằng `latest`: lúc lỗi sẽ không biết quay về đâu. Dùng số phiên bản hoặc mã commit.

## 4. Compose: cả ứng dụng trong một file

*Slide trang 21 đến 28*

### Ba service, hai mạng, một cửa vào

```yaml
name: shop
services:
  web:
    image: nginx:1.30-alpine-slim
    ports: ["127.0.0.1:8080:80"]
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks: [front]
    depends_on:
      api: {condition: service_healthy}
  api:
    build: .
    image: shop-api:1.0.0
    environment:
      DB_HOST: db
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    networks: [front, back]
    depends_on:
      db: {condition: service_healthy}
  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_USER: shop
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes:
      - db-data:/var/lib/postgresql
    networks: [back]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U shop -d shop"]
      interval: 5s
networks:
  front:
  back: {internal: true}
volumes:
  db-data:
secrets:
  db_password: {file: ./db_password.txt}
```

- Tên service cũng là tên để gọi nhau: api kết nối tới `db:5432`.
- `web` không chạm được tới `db` vì khác mạng. `internal: true` cắt đường ra Internet của mạng back.
- Từ PostgreSQL 18, gắn volume vào `/var/lib/postgresql`, không phải thư mục `data` bên trong.
- Lệnh là `docker compose`, có dấu cách. Bản cũ `docker-compose` đã ngừng phát triển, và dòng `version: "3"` cũng bỏ đi.

### Chờ sẵn sàng, không chỉ chờ bật

`depends_on: [db]` chỉ chờ container db chạy. Muốn chờ database nhận kết nối, db cần `healthcheck` và api cần `condition: service_healthy`. Hỏi `pg_isready` qua `127.0.0.1`, vì lúc chạy init.sql PostgreSQL bật một bản tạm chỉ nghe qua socket.

App vẫn nên tự thử lại. Compose chỉ canh lúc khởi động, còn database có thể chết giữa chừng.

### Cấu hình đi đường nào vào container

| Cách | Dùng cho | Lưu ý |
|---|---|---|
| `environment` | Cấu hình không bí mật | Ai chạy `docker inspect` cũng thấy |
| `env_file` | Nhiều biến một lúc | Đưa thẳng biến vào container |
| File `.env` | Điền chỗ trống như `${TAG:-dev}` trong compose.yaml | **Không** tự vào container |
| `secrets` | Mật khẩu, token | Hiện thành file trong `/run/secrets/`, không mã hóa. File gốc phải nằm trong .gitignore |

Biến không vào thì chạy `docker compose config` để xem file sau khi đã điền hết giá trị. Coi chừng nó in cả mật khẩu.

### Override, profile và watch

Compose tự gộp `compose.override.yaml` đè lên file gốc. Máy dev có đồ nghề riêng mà file gốc vẫn sạch:

```yaml
services:
  api:
    build: .
    develop:
      watch:
        - action: sync+restart
          path: ./app.py
          target: /app/app.py
        - action: rebuild
          path: requirements.txt
  adminer:
    image: adminer:5
    profiles: [debug]
    ports: ["127.0.0.1:8081:8080"]
    networks: [front, back]
```

- `docker compose up --watch`: lưu `app.py` là chép vào container rồi khởi động lại.
- `docker compose --profile debug up -d`: bật thêm adminer. Không gọi profile thì nó nằm im.
- Trên server, chỉ định rõ file để bỏ qua override: `docker compose -f compose.yaml -f compose.prod.yaml up -d`

### Lệnh dùng mỗi ngày

| Lệnh | Làm gì | Volume |
|---|---|---|
| `docker compose up -d --build` | Build nếu cần, tạo hoặc cập nhật cái đã đổi | Giữ |
| `docker compose ps` | Trạng thái và healthcheck | Giữ |
| `docker compose logs -f api` | Theo dõi log một service | Giữ |
| `docker compose exec api sh` | Vào bên trong service đang chạy | Giữ |
| `docker compose down` | Dừng, xóa container và mạng | Giữ |
| `docker compose down -v` | Như trên, xóa luôn dữ liệu | **Xóa** |

Đổi code mà container vẫn chạy bản cũ là quên `--build`. Sửa `init.sql` mà không thấy gì đổi là vì file đó chỉ chạy khi volume còn trống.

### Khi nào Compose là đủ

| Câu hỏi | Compose đủ | Cần Kubernetes hoặc dịch vụ tương tự |
|---|---|---|
| Một máy có đủ tải không? | Đủ | Phải chia ra nhiều máy |
| Máy đó chết thì sao? | Dừng vài chục phút chấp nhận được | Phải tự chuyển sang máy khác |
| Deploy gián đoạn vài giây? | Được | Phải cuốn chiếu và tự quay lui |

Những gì bạn viết hôm nay không bỏ phí: image dùng lại nguyên vẹn, còn service, mạng, volume, secret, healthcheck đều có khái niệm tương ứng trong Kubernetes. Ở giữa còn có Amazon ECS với Fargate, xem Module 3, Bài 04.

## Những điều đáng nhớ

1. **Thứ ít đổi đặt trước.** Đúng thứ tự thì build lại mất khoảng một giây.
2. **Dạng exec, user thường, có healthcheck.** Tắt gọn, ít quyền, và biết lúc nào sẵn sàng.
3. **Secret không bao giờ vào layer.** Lúc build dùng secret mount, lúc chạy dùng file.
4. **`down` giữ dữ liệu, `down -v` thì xóa.** Một chữ cái, và không có câu hỏi lại.

## Câu hỏi tự kiểm tra

1. Vì sao `RUN rm` ở dòng sau không làm image nhỏ đi?
2. `depends_on: [db]` thiếu điều gì để api không chết lúc khởi động?
3. Container unhealthy khi chạy bằng `docker run` thì Docker có tự khởi động lại nó không?

**Tiếp theo:** làm Lab 2 và Lab 3 trong [Lab & Quiz Bài 01-02](../labs/01-02-docker-lab-quiz.md). Bài 03 sẽ mang chính image này lên Kubernetes.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
