# Bài 01: Docker, đóng gói ứng dụng để chạy ở đâu cũng giống nhau

> Xem bản trình chiếu có sơ đồ đầy đủ: [01-docker-fundamentals.pdf](../slides/01-docker-fundamentals.pdf) | Thực hành: [Lab & Quiz](../labs/01-02-docker-lab-quiz.md) | [Mục lục Module 4](../README.md)

Bài này giúp bạn hiểu container thật ra là gì, chạy được, nối mạng, giữ được dữ liệu, và biết nhìn vào đâu khi nó không chịu lên.

Các số đo trong bài lấy trên máy ảo Ubuntu 26.04 chip ARM, 4 vCPU, Docker Engine 29.10. Máy bạn sẽ ra số khác.

## 1. Container là gì

*Slide trang 3 đến 6*

### Chuyện "trên máy em vẫn chạy"

Cùng một đoạn code, laptop chạy được mà server báo lỗi, vì mỗi máy có bản Python, thư viện hệ thống và biến môi trường khác nhau. Docker gói code **cùng với** những thứ đó thành một **image**. Chạy image lên thì được một **container**. Từ một image, bạn chạy bao nhiêu container cũng được.

Docker không sửa lỗi trong code. Nó làm cho lỗi ở production tái hiện được trên laptop.

### Container khác máy ảo

| | Máy ảo | Container |
|---|---|---|
| Mang theo | Cả một hệ điều hành, có kernel riêng | Chỉ ứng dụng và thư viện, dùng chung kernel của máy chủ |
| Khởi động | Hàng chục giây | Dưới nửa giây (đo được 0,27 giây với alpine) |
| Cách ly | Mạnh | Yếu hơn, kernel có lỗ hổng là ảnh hưởng tất cả |
| Hợp với | Nhiều khách hàng không tin nhau, hệ điều hành khác nhau | Nhiều dịch vụ của cùng một đội |

Hai thứ này hay đi cùng nhau: server thuê trên cloud là máy ảo, trong đó chạy container.

### Một tiến trình bị bịt mắt và buộc tay

- **Namespace là bịt mắt.** Tiến trình chỉ thấy PID, mạng, ổ đĩa, tên máy của riêng nó. nginx trong container tưởng mình là PID 1, còn nhìn từ máy chủ thì nó là một dòng bình thường trong `ps`.
- **cgroup là buộc tay.** Kernel đếm phần CPU và RAM đã dùng, vượt mức thì hãm lại hoặc giết.

Vì dùng chung kernel nên `uname -r` trong container luôn ra kernel của máy chủ, dù image là Alpine hay Ubuntu.

## 2. Phía sau lệnh docker

*Slide trang 7 đến 11*

### Bốn chương trình cho một lệnh docker run

```mermaid
flowchart LR
  A[docker CLI] -->|API qua socket| B[dockerd]
  B --> C[containerd]
  C --> D[runc]
  D --> E[Tiến trình của bạn]
  R[(Registry)] -->|kéo image| C
```

| Thành phần | Việc của nó | Lỗi điển hình khi đứt ở đây |
|---|---|---|
| docker CLI | Nhận lệnh bạn gõ, gọi API | `Cannot connect to the Docker daemon` |
| dockerd | Quản lý mạng, volume, build, log | `port is already allocated` |
| containerd | Giữ image, trông vòng đời container | Lỗi khi kéo hoặc giải nén image |
| runc | Nhờ kernel tạo namespace, cgroup rồi chạy tiến trình | `OCI runtime create failed` |

Trên macOS và Windows, Docker Desktop chạy ngầm một máy ảo Linux để có kernel Linux mà dùng.

### OCI, bộ tiêu chuẩn chung

OCI (Open Container Initiative) quy định ba thứ: **image** viết ra sao, **distribution** là đẩy và kéo image thế nào, **runtime** là tạo tiến trình cách ly ra sao. Nhờ vậy, image build bằng Docker chạy được trên Podman, containerd hay Kubernetes.

- **Kubernetes bỏ Docker rồi mà?** Từ bản 1.24, Kubernetes gọi thẳng containerd, không vòng qua dockerd nữa. Image của bạn không phải build lại.
- **Podman** có lệnh gần giống hệt Docker, không cần dịch vụ chạy nền. Nhánh RHEL cài sẵn.
- **Docker Swarm** gom nhiều máy thành cụm. Vẫn chạy, nhưng việc mới hầu hết chọn Kubernetes.

### Image là các lớp xếp chồng

Mỗi lệnh thay đổi file trong Dockerfile tạo ra một **layer** chỉ đọc. Container thêm một **lớp ghi** mỏng ở trên cùng. Sửa một file có sẵn trong image thì file đó được chép lên lớp ghi trước, gọi là **copy-on-write**.

- Mười container cùng image chỉ tốn chỗ cho một bộ layer. Lớp ghi của container nginx mới chạy đo được 119 kB, còn image giải nén khoảng 72 MB.
- `docker history nginx:1.30-alpine` in từng layer. `docker diff web` in những file container đã đổi.

> [!WARNING]
> Lớp ghi mất khi container bị xóa. Database và file người dùng tải lên phải để ở volume.

### Tag, digest và image đa kiến trúc

**Tag** như `1.30-alpine` là một cái nhãn, có thể bị dán sang image khác. **Digest** `sha256:...` tính từ nội dung nên không đổi được. Một tag thường trỏ tới một danh mục, trong đó mỗi loại CPU có một image riêng.

```bash
docker buildx imagetools inspect nginx:1.30-alpine
```

- `latest` không có nghĩa là mới nhất. Nó chỉ là tag Docker tự điền khi bạn quên ghi.
- Cần chắc tuyệt đối thì ghi cả digest: `nginx@sha256:...`
- Gặp `exec format error` nghĩa là image sai kiến trúc CPU, hay gặp khi build trên Mac chip M rồi chạy ở server Intel.

## 3. Cài đặt và vòng đời

*Slide trang 12 đến 17*

### Cài trên Ubuntu 22.04, 24.04, 26.04

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Khai báo kho bằng file `/etc/apt/sources.list.d/docker.sources`. Lệnh dưới tự điền tên bản Ubuntu và loại CPU:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo docker run --rm hello-world
```

### Cài trên Rocky Linux 8, 9, 10

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo \
  https://download.docker.com/linux/rocky/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker run --rm hello-world
```

Trên Rocky, dịch vụ không tự bật nên cần dòng `systemctl enable --now`. Gói `docker.io` trong kho Ubuntu cũng dùng được, chỉ thường cũ hơn; đừng cài cả hai. Windows và macOS thì cài Docker Desktop, công ty lớn phải mua giấy phép.

### Nhóm docker mạnh ngang root

dockerd chạy bằng root và làm theo lời bất cứ ai gọi được nó. Một user không có sudo, chỉ thuộc nhóm `docker`, vẫn đọc được file mật khẩu của máy chủ:

```bash
docker run --rm -v /:/host busybox:1.38 head -1 /host/etc/shadow
```

| Cách dùng | Được gì | Nên dùng khi |
|---|---|---|
| `sudo docker ...` | Mỗi lần dùng đều ghi lại trong log của sudo | Server nhiều người vào |
| `sudo usermod -aG docker an` | Khỏi gõ sudo, phải đăng nhập lại | Máy lab, laptop của riêng bạn |
| Rootless mode | dockerd chạy bằng user thường | Server cần chặt hơn. Mặc định không mở được port dưới 1024 |

> [!WARNING]
> Gắn `/var/run/docker.sock` vào container nào là giao cả máy chủ cho container đó.

### Vòng đời

```mermaid
stateDiagram-v2
  [*] --> Created: docker create
  Created --> Running: docker start
  Running --> Exited: tự thoát, stop, kill
  Exited --> Running: docker start
  Exited --> [*]: docker rm
```

- `docker run` là create cộng start.
- `docker stop` gửi SIGTERM, chờ 10 giây, chưa thoát mới gửi SIGKILL. `docker kill` thì giết ngay.
- `docker ps` chỉ hiện container đang chạy. Thêm `-a` để thấy cả những cái đã dừng.
- Container sống theo chương trình chính. `docker run -d ubuntu` tắt ngay là đúng, vì shell không có ai gõ lệnh.

### Đọc một lệnh docker run dài

```bash
docker run -d --name web \
  -p 127.0.0.1:8080:80 \
  -v web-data:/usr/share/nginx/html \
  -e TZ=Asia/Ho_Chi_Minh \
  --memory 256m --cpus 0.5 \
  --restart unless-stopped \
  nginx:1.30-alpine
```

| Cờ | Nghĩa |
|---|---|
| `-d` | Chạy nền |
| `--name web` | Đặt tên. Không đặt thì Docker đặt bừa |
| `-p 127.0.0.1:8080:80` | Địa chỉ và port máy chủ : port trong container |
| `-v web-data:/...` | Volume : đường dẫn trong container |
| `-e TZ=...` | Biến môi trường |
| `--memory`, `--cpus` | Trần RAM và CPU |
| `--restart` | Chết hoặc máy khởi động lại thì tự bật |

Mọi thứ viết **sau** tên image là lệnh chạy trong container. Vì vậy `docker run nginx -p 8080:80` không mở port nào cả. Chạy thử rồi bỏ thì dùng `docker run --rm -it alpine:3.25 sh`.

### Nhìn vào container đang chạy

```bash
docker logs --tail 50 web
docker exec web ps
docker inspect -f '{{.State.Status}} {{.State.ExitCode}}' web
docker stats --no-stream web
```

`exec` chạy thêm một tiến trình trong container đang sống. Container đã chết thì dùng `logs` và `inspect`. Đừng sửa lỗi bằng cách exec vào rồi chỉnh file: lần tạo lại sau là mất hết.

## 4. Mạng và dữ liệu

*Slide trang 18 đến 22*

### Publish port là mở cửa ra ngoài

`-p 8080:80` nghe trên **mọi** địa chỉ của server. Docker tự thêm luật đi trước ufw và firewalld, nên port tưởng đã chặn vẫn vào được từ ngoài.

| Cách viết | Ai vào được |
|---|---|
| `-p 8080:80` | Mọi máy tới được server |
| `-p 127.0.0.1:8080:80` | Chỉ chính server đó |
| Không có `-p` | Chỉ container cùng mạng Docker |

Chỉ web đứng trước mới nên publish ra ngoài. Hai container nói chuyện với nhau không cần `-p`.

### Gọi nhau bằng tên

Mạng `bridge` mặc định không có DNS theo tên. Mạng do bạn tạo thì có:

```bash
docker network create shop-net
docker run -d --name web --network shop-net nginx:1.30-alpine
docker run --rm --network shop-net busybox:1.38 wget -qO- http://web
```

Trong container, `localhost` là **chính nó**, không phải máy chủ, cũng không phải container bên cạnh. `--network host` bỏ lớp cách ly mạng, `--network none` cắt sạch mạng, cả hai đều hiếm khi cần.

### Ba cách để dữ liệu nằm ngoài lớp ghi

| Cách | Nằm ở đâu | Dùng cho |
|---|---|---|
| Volume | Docker quản lý, trong `/var/lib/docker/volumes` | Database, file tải lên |
| Bind mount | Thư mục bạn chọn trên máy chủ | File cấu hình, code khi đang phát triển |
| tmpfs | RAM, mất khi container dừng | File tạm, thứ không muốn chạm xuống ổ đĩa |

Trên Rocky Linux, bind mount hay bị SELinux chặn với lỗi `Permission denied`. Thêm `z` vào cuối, ví dụ `./nginx.conf:/etc/nginx/nginx.conf:ro,z`. Gõ sai đường dẫn file bên trái thì Docker âm thầm tạo một **thư mục** rỗng cùng tên rồi báo lỗi mount.

### Sao lưu một volume

```bash
docker run --rm -v db-data:/data:ro -v "$PWD":/backup busybox:1.38 \
  tar czf /backup/db-data.tgz -C /data .
```

Với database thì đừng nén khi nó đang chạy, file có thể ghi dở. Dừng container trước, hoặc dùng công cụ của chính database như `pg_dump`.

> [!WARNING]
> `docker rm` không xóa volume có tên. `docker volume rm` và `docker compose down -v` thì có, và không hỏi lại.

## 5. Vận hành và gỡ lỗi

*Slide trang 23 đến 28*

### Giới hạn RAM và exit code

Không đặt trần thì một container rò rỉ bộ nhớ có thể kéo sập cả máy. Có `--memory`, chỉ container đó bị kill. CPU thì khác: chạm trần chỉ chậm lại.

| Exit code | Nghĩa là | Xem tiếp |
|---|---|---|
| 0 | Làm xong, tự thoát | Lệnh chính có đúng là dịch vụ chạy lâu dài không |
| 1 | Ứng dụng báo lỗi | `docker logs` |
| 125 | docker run thất bại: sai cờ, trùng tên, trùng port | Đọc dòng lỗi vừa in |
| 126 | Có file nhưng không chạy được | Quyền thực thi |
| 127 | Không tìm thấy lệnh | Đường dẫn, tên lệnh trong image |
| 137 | SIGKILL | `docker inspect -f '{{.State.OOMKilled}}' web`: true là hết RAM |
| 143 | SIGTERM, được yêu cầu dừng | Thường là bình thường |

### Restart policy

| Policy | Tự thoát với lỗi | Bạn `docker stop` | Dịch vụ Docker khởi động lại |
|---|---|---|---|
| `no` (mặc định) | Nằm im | Nằm im | Nằm im |
| `on-failure:3` | Thử lại tối đa 3 lần | Nằm im | Bật lại nếu lần trước thoát với mã khác 0 |
| `unless-stopped` | Bật lại | Nằm im | Bật lại, trừ khi bạn đã stop |
| `always` | Bật lại | Nằm im | Bật lại, kể cả đã stop |

Thấy `Restarting (1)` liên tục là có lỗi thật, hãy đọc log. Policy chỉ nhìn tiến trình còn sống hay không, app treo thì nó không biết.

### Log làm đầy ổ đĩa

Mặc định, log của container ghi vào file JSON **không giới hạn**. Một container in log liên tục sinh ra 315 MB chỉ sau 5 giây. Đặt giới hạn trong `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

Sau đó chạy `sudo systemctl restart docker`, chọn giờ vắng vì container đang chạy sẽ bị dừng. Cấu hình mới chỉ áp dụng cho container **tạo sau đó**.

### Dọn dẹp từng loại một

Xem trước bằng `docker system df`, rồi chọn đúng loại cần dọn:

| Lệnh | Xóa gì | Cái giá |
|---|---|---|
| `docker container prune` | Container đã dừng | Mất lớp ghi và log |
| `docker image prune` | Image không còn tag | Gần như không |
| `docker image prune -a` | Mọi image chưa container nào dùng | Phải kéo hoặc build lại |
| `docker builder prune` | Build cache không dùng | Lần build sau chậm |
| `docker volume prune -a` | Mọi volume chưa container nào dùng | **Mất dữ liệu thật** |

> [!WARNING]
> Đừng đặt `docker system prune -a --volumes` vào cron trên server production. Container đang tắt để bảo trì sẽ bị coi là rác.

### Container không lên thì xem gì

Đọc cột STATUS trước, đoán sau:

| `docker ps -a` ghi | Nhìn vào đâu |
|---|---|
| Không có tên container | Lệnh `docker run` lỗi ngay, đọc dòng nó in ra |
| Created | Chưa khởi động được: trùng port, sai mount, không có lệnh |
| Exited (mã) | `docker logs`, rồi tra bảng exit code |
| Restarting | `docker logs --tail 50`, lỗi lặp lại mỗi lần bật |
| Up mà không gọi được | `docker port`, rồi xem app nghe ở `0.0.0.0` hay `127.0.0.1` |

Container cứ chết ngay thì thay chương trình chính bằng shell để vào xem:

```bash
docker run --rm -it --entrypoint sh shop-api:1.4.0
```

## Những điều đáng nhớ

1. **Container là tiến trình, không phải máy ảo nhỏ.** Tiến trình chính thoát là container dừng.
2. **Lớp ghi là chỗ tạm.** Dữ liệu cần giữ thì để ở volume, và nhớ sao lưu.
3. **Cẩn thận với `-p` và nhóm docker.** Cái đầu mở cửa vượt qua ufw, cái sau cho quyền root.
4. **Đặt trần cho RAM và log.** 137 kèm OOMKilled là hết RAM. Log không giới hạn sẽ đầy ổ.

## Câu hỏi tự kiểm tra

1. Vì sao trong container api, gọi `localhost:5432` không tới được database?
2. Exit code 137 có thể do hai nguyên nhân nào, và phân biệt bằng cách gì?
3. Bạn đã `ufw deny 8080` nhưng người ngoài vẫn vào được container ở port đó. Vì sao?

**Tiếp theo:** làm Lab 1 trong [Lab & Quiz Bài 01-02](../labs/01-02-docker-lab-quiz.md), rồi sang [Bài 02](02-dockerfile-and-compose.md) để tự đóng gói ứng dụng của bạn.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
