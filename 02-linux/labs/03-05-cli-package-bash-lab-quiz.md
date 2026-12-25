# Lab & Quiz: Linux, Bài 03, Bài 04 và Bài 05

> Bản in khổ A4: [03-05-cli-package-bash-lab-quiz.pdf](03-05-cli-package-bash-lab-quiz.pdf) | Xem lại bài giảng: [Bài 03](../notes/03-linux-command-line.md), [Bài 04](../notes/04-package-management.md), [Bài 05](../notes/05-text-editors-and-bash-scripting.md) | [Mục lục Module 2](../README.md)

Ba bài lab nối tiếp nhau: đọc log để tìm ra lỗi, cài và gỡ một web server cho sạch, rồi viết script sao lưu tự chạy mỗi đêm. Làm trên máy `lab01` đã dựng ở Bài 02, nên chụp một snapshot trước khi bắt đầu.

| Phần | Nội dung | Thời gian |
|---|---|---|
| Lab 1 | Lần theo lỗi trong log của shop-api | 40 phút |
| Lab 2 | Cài nginx từ repo, ghim phiên bản, gỡ sạch | 45 phút |
| Lab 3 | Script backup xoay vòng, kiểm tra máy, đặt lịch | 60 phút |
| Quiz | 15 câu trắc nghiệm, bấm vào từng câu để mở đáp án | 20 phút |

## Lab 1. Lần theo lỗi trong log của shop-api

**Mục tiêu:** từ một câu than phiền "sáng nay không đặt được hàng", tìm ra lỗi gì, ở đâu, từ lúc nào và vì sao, chỉ bằng dòng lệnh.

### Chuẩn bị

- [ ] Máy `lab01` chạy Ubuntu hoặc Rocky Linux, đã SSH vào bằng user thường.
- [ ] Đã đọc Bài 03, nhất là phần pipe và access log.
- [ ] Có giấy hoặc một file ghi chú để viết lại từng con số.

### Các bước

#### Bước 1. Tạo log mẫu

Script này đóng vai shop-api và sinh ra một giờ log. Mở nano, dán nội dung vào, bấm Ctrl+O, Enter để lưu, Ctrl+X để thoát.

```bash
mkdir -p ~/lab03 && cd ~/lab03
nano tao-log.sh
```

Nội dung `tao-log.sh`:

```bash
#!/usr/bin/env bash
# Sinh log mẫu của shop-api. Chạy ở máy nào cũng ra cùng một kết quả.
set -euo pipefail
mkdir -p ~/shop-log
cd ~/shop-log

awk 'BEGIN {
  s = 2026
  n = split("/api/products /api/products/12 /api/cart " \
            "/api/orders /health /api/login", P, " ")
  for (i = 0; i < 3000; i++) {
    giay = int(i * 1.2)                  # 3000 request trải đều trong 1 giờ
    ph = int(giay / 60)
    s = (s * 16807) % 2147483647; r = s % 100
    s = (s * 16807) % 2147483647; ip = "203.0.113." (10 + s % 40)
    s = (s * 16807) % 2147483647; path = P[1 + s % n]
    m = (path ~ /orders|login|cart/) ? "POST" : "GET"
    ma = (m == "POST") ? 201 : 200
    if (path == "/api/login" && r < 12) ma = 401
    if (path == "/api/products/12" && r < 5) ma = 404
    if (r == 50) ma = 500                    # vài lỗi lẻ tẻ
    if (ph >= 41 && ph <= 46 && path == "/api/orders" && r < 80) ma = 502
    if (i % 25 == 7) {                       # một máy lạ đi dò trang quản trị
      ip = "198.51.100.77"; m = "GET"; path = "/wp-login.php"; ma = 404
    }
    printf "%s - - [25/Dec/2026:09:%02d:%02d +0700] ", ip, ph, giay % 60
    printf "\"%s %s HTTP/1.1\" %d %d ", m, path, ma, 100 + s % 900
    print "\"-\" \"demo\""
  }
}' > access.log

{
  echo '2026-12-25 09:40:12 WARN  config: reloaded, DB_POOL_MAX=10 (was 50)'
  echo '2026-12-25 09:47:03 INFO  config: reloaded, DB_POOL_MAX=50 (was 10)'
  awk '$7 == "/api/orders" {
    t = "2026-12-25 " substr($4, 14, 8)
    if ($9 == 201) print t " INFO  orders: created"
    if ($9 == 502) print t " ERROR orders: no DB connection, pool 10/10"
  }' access.log
} | LC_ALL=C sort > app.log

wc -l access.log app.log
```

Chạy script, rồi vào thư mục chứa log:

```bash
bash tao-log.sh
cd ~/shop-log
```

Kết quả:

```text
  3000 access.log
   496 app.log
  3496 total
```

#### Bước 2. Nhìn trước khi đếm

Xem ba dòng đầu và đối chiếu với các cột ở Bài 03: IP là cột 1, giờ là cột 4, đường dẫn là cột 7, mã trạng thái là cột 9.

```bash
head -n 3 access.log
```

Kết quả:

```text
203.0.113.22 - - [25/Dec/2026:09:00:00 +0700] "POST /api/cart ...
203.0.113.37 - - [25/Dec/2026:09:00:01 +0700] "POST /api/orders ...
203.0.113.13 - - [25/Dec/2026:09:00:02 +0700] "GET /api/products ...
```

#### Bước 3. Có bao nhiêu lỗi, nằm ở đâu?

Đếm theo mã trạng thái trước, rồi xem các lỗi 5xx rơi vào đường dẫn nào.

**Đếm theo mã trạng thái**

```bash
awk '{print $9}' access.log \
  | sort | uniq -c | sort -rn
```

Kết quả:

```text
   1404 200
   1340 201
    144 404
     44 401
     36 502
     32 500
```

**Lỗi 5xx theo đường dẫn**

```bash
awk '$9 >= 500 {print $7}' access.log \
  | sort | uniq -c | sort -rn
```

Kết quả:

```text
     37 /api/orders
      9 /api/products/12
      9 /api/products
      6 /api/cart
      5 /health
      2 /api/login
```

Hơn một nửa lỗi nằm ở `/api/orders`, đúng chỗ khách kêu.

#### Bước 4. Bắt đầu lúc nào, kéo dài bao lâu?

Đếm lỗi 502 theo từng phút. `substr` cắt lấy phần giờ và phút trong cột 4.

```bash
awk '$9 == 502 {print substr($4, 14, 5)}' access.log | sort | uniq -c
```

Kết quả:

```text
      4 09:41
      2 09:42
      6 09:43
      8 09:44
      8 09:45
      8 09:46
```

#### Bước 5. Vì sao?

access.log cho biết triệu chứng, log của ứng dụng mới cho biết nguyên nhân. Tìm dòng lỗi đầu tiên và in kèm hai dòng ngay trước nó. Sau đó xem cấu hình đã đổi những lần nào.

```bash
grep -c ERROR app.log
grep -m 1 -B 2 ERROR app.log
grep config app.log
```

Kết quả:

```text
36
2026-12-25 09:40:50 INFO  orders: created
2026-12-25 09:40:55 INFO  orders: created
2026-12-25 09:41:06 ERROR orders: no DB connection, pool 10/10
2026-12-25 09:40:12 WARN  config: reloaded, DB_POOL_MAX=10 (was 50)
2026-12-25 09:47:03 INFO  config: reloaded, DB_POOL_MAX=50 (was 10)
```

Cấu hình giảm số kết nối database từ 50 xuống 10 chưa đầy một phút trước lỗi đầu tiên. Khi trả lại 50 thì hết lỗi.

#### Bước 6. Cái bẫy của grep

Cùng hỏi "bao nhiêu lỗi 502", hai cách đếm cho hai con số. Tìm dòng thừa và giải thích vì sao nó lọt vào.

```bash
grep -c ' 502 ' access.log
awk '$9 == 502' access.log | wc -l
awk '$9 != 502' access.log | grep ' 502 '
```

Kết quả:

```text
37
36
203.0.113.36 - - [25/Dec/2026:09:28:26 +0700] "GET ..." 200 502
```

Dòng thừa là một request thành công, chỉ tình cờ trả về đúng 502 byte.

#### Bước 7. Có ai lạ không?

Xem IP nào gọi nhiều nhất, rồi xem IP đó làm gì.

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -n 3
awk '$1 == "198.51.100.77" {print $7, $9}' access.log | sort | uniq -c
```

Kết quả:

```text
    120 198.51.100.77
     95 203.0.113.43
     91 203.0.113.28
    120 /wp-login.php 404
```

Một máy tự động dò trang quản trị WordPress. Nó chỉ nhận 404 nên chưa gây hại, và không liên quan tới sự cố đặt hàng. Bài 11 sẽ nói cách chặn.

#### Bước 8. Viết báo cáo năm dòng

Tạo `bao-cao.txt` bằng nano: hiện tượng, thời gian, mức độ, nguyên nhân, đã xử lý gì. Báo cáo nội bộ thì không để người lạ trên máy đọc được.

```bash
nano bao-cao.txt
chmod 640 bao-cao.txt
ls -l bao-cao.txt
```

Kết quả:

```text
-rw-r----- 1 an an 367 Dec 25 11:20 bao-cao.txt
```

<details>
<summary>Báo cáo mẫu, viết xong của bạn rồi hãy xem</summary>

```text
Hiện tượng: khách không đặt được hàng, POST /api/orders trả về 502.
Thời gian : 09:41:06 tới 09:46:57 ngày 25/12/2026, gần 6 phút.
Mức độ    : 36 lần đặt hàng bị lỗi. Các API khác không ảnh hưởng.
Nguyên nhân: 09:40:12 cấu hình đổi DB_POOL_MAX từ 50 xuống 10,
            shop-api hết kết nối tới database.
Đã làm    : 09:47:03 trả lại 50. Cần có người duyệt khi đổi cấu hình.
```

</details>

### Tự kiểm tra Lab 1

- [ ] Nói được lỗi gì, ở đường dẫn nào, từ mấy giờ tới mấy giờ, vì sao.
- [ ] Giải thích được vì sao `grep` đếm ra 37 còn `awk` ra 36.
- [ ] File `bao-cao.txt` có quyền `-rw-r-----`.

### Dọn dẹp Lab 1

Giữ lại `~/shop-log`, vì Lab 3 sẽ sao lưu chính thư mục này. Chỉ cần xóa thư mục chứa script sinh log:

```bash
cd ~
rm -r ~/lab03
```

## Lab 2. Cài nginx, ghim phiên bản, rồi gỡ sạch

**Mục tiêu:** đi trọn vòng đời của một gói phần mềm: cài từ repo của distro, xem nó đặt gì vào máy, thêm repo chính hãng, ghim lại, rồi gỡ mà không để sót gì.

### Chuẩn bị

- [ ] Máy `lab01` vào được Internet, còn trống ít nhất 1 GB.
- [ ] Port 80 chưa có ai dùng: `sudo ss -tlnp | grep :80` không in ra gì.
- [ ] Có một máy thì chỉ làm cột của distro đó. Muốn thử cả hai thì dựng thêm máy thứ hai theo Lab 1 của Bài 01-02.

### Các bước

#### Bước 1. Hỏi trước khi cài

Danh mục đang có nginx bản nào, từ repo nào? Khi nối `apt` với dấu |, dòng WARNING về CLI interface là bình thường.

**Ubuntu**

```bash
sudo apt update
apt policy nginx | head -n 3
```

Kết quả:

```text
nginx:
  Installed: (none)
  Candidate: 1.28.3-2ubuntu1.16
```

**Rocky Linux**

```bash
sudo dnf info nginx \
  | grep -E "^(Version|Repo)"
```

Kết quả:

```text
Version      : 1.26.3
Repository   : appstream
```

#### Bước 2. Cài và gọi thử

Ubuntu tự bật dịch vụ sau khi cài. Rocky thì để bạn tự bật.

**Ubuntu**

```bash
sudo apt install -y nginx
curl -sI http://localhost | head -n 2
```

Kết quả:

```text
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
```

**Rocky Linux**

```bash
sudo dnf install -y nginx
sudo systemctl enable --now nginx
curl -sI http://localhost | head -n 2
```

Kết quả:

```text
HTTP/1.1 200 OK
Server: nginx/1.26.3
```

#### Bước 3. Xem gói đã đặt gì vào máy

Thêm thử một dòng vào file cấu hình, rồi hỏi máy: file này của gói nào, và nó có còn giống bản gốc không?

**Cả hai distro**

```bash
echo '# sửa thử ở Lab 2' | sudo tee -a /etc/nginx/nginx.conf
```

**Ubuntu**

```bash
dpkg -S /etc/nginx/nginx.conf
dpkg -V nginx-common
```

Kết quả:

```text
nginx-common: /etc/nginx/nginx.conf
??5?????? c /etc/nginx/nginx.conf
```

**Rocky Linux**

```bash
rpm -qf /etc/nginx/nginx.conf
sudo rpm -V nginx-core | grep .conf
```

Kết quả:

```text
nginx-core-1.26.3-16.el10_3.3.aarch64
S.5....T.  c /etc/nginx/nginx.conf
```

Số 5 nghĩa là nội dung đã khác bản gốc, chữ c nghĩa là file cấu hình.

#### Bước 4. Ghim phiên bản đang dùng

Từ giờ, dù có bản mới, lệnh nâng cấp cũng bỏ qua nginx.

**Ubuntu**

```bash
sudo apt-mark hold nginx nginx-common
apt-mark showhold
```

Kết quả:

```text
nginx set on hold.
nginx-common set on hold.
nginx
nginx-common
```

**Rocky Linux**

```bash
sudo dnf install -y \
  python3-dnf-plugin-versionlock
sudo dnf versionlock add nginx nginx-core
sudo dnf versionlock list
```

Kết quả:

```text
nginx-2:1.26.3-16.el10_3.3.*
nginx-core-2:1.26.3-16.el10_3.3.*
```

#### Bước 5. Thêm repo chính hãng của nginx

Tải khóa về và xem fingerprint. Phải có dòng `8540A6F1...B49F6B46`, đúng với số nginx công bố trên trang chủ. Khớp rồi mới khai báo repo.

**Ubuntu**

```bash
sudo curl -fsSL -o /etc/apt/keyrings/nginx.asc \
  https://nginx.org/keys/nginx_signing.key
gpg --show-keys /etc/apt/keyrings/nginx.asc | grep 8540

sudo tee /etc/apt/sources.list.d/nginx.sources <<EOF
Types: deb
URIs: https://nginx.org/packages/ubuntu
Suites: $(lsb_release -cs)
Components: nginx
Signed-By: /etc/apt/keyrings/nginx.asc
EOF
sudo apt update
apt policy nginx | head -n 3
```

Kết quả:

```text
      8540A6F18833A80E9C1653A42FD21310B49F6B46
...
nginx:
  Installed: 1.28.3-2ubuntu1.16
  Candidate: 1.30.9-1~resolute
```

**Rocky Linux**

```bash
sudo tee /etc/yum.repos.d/nginx.repo <<'EOF'
[nginx-stable]
name=nginx stable
baseurl=https://nginx.org/packages/centos/$releasever/$basearch/
enabled=1
gpgcheck=1
gpgkey=https://nginx.org/keys/nginx_signing.key
EOF
sudo dnf list --showduplicates nginx | tail -n 1
```

Kết quả:

```text
nginx.aarch64            2:1.30.9-1.el10.ngx            nginx-stable
```

#### Bước 6. Xem ghim có tác dụng không

Repo mới có bản cao hơn. Hỏi thử xem lệnh nâng cấp có đụng tới nginx không, chưa cài gì cả.

**Ubuntu**

```bash
sudo apt upgrade -s \
  | grep -A 1 'Not upgrading'
```

Kết quả:

```text
Not upgrading:
  nginx
```

**Rocky Linux**

```bash
sudo dnf check-upgrade nginx
echo "mã thoát: $?"
```

Kết quả:

```text
mã thoát: 0
```

Rocky không in ra gói nào và mã thoát là 0, tức là không có gì để nâng cấp. Khi chưa ghim, nó sẽ in ra bản 1.30 và mã thoát là 100. Muốn chuyển hẳn sang bản của hãng thì phải gỡ bản của distro trước, vì hai bên chia file vào gói khác nhau.

#### Bước 7. Gỡ, và nhìn xem còn sót gì

Bỏ ghim rồi gỡ. Trên Ubuntu, `remove` vẫn để lại cấu hình. Trên Rocky, file bạn đã sửa được đổi tên.

**Ubuntu**

```bash
sudo apt-mark unhold nginx nginx-common
sudo apt remove -y nginx nginx-common
dpkg -l | grep nginx
```

Kết quả:

```text
rc  nginx-common  1.28.3-2ubuntu1.16 ...
```

**Rocky Linux**

```bash
sudo dnf versionlock delete \
  nginx nginx-core
sudo dnf remove -y nginx
ls /etc/nginx
```

Kết quả:

```text
nginx.conf.rpmsave
```

Chữ `rc`: gói đã gỡ (r), cấu hình vẫn còn (c). Xóa nốt phần sót lại:

**Ubuntu**

```bash
sudo apt purge -y --autoremove \
  nginx nginx-common
ls /etc/nginx
```

Kết quả:

```text
ls: cannot access '/etc/nginx': ...
```

**Rocky Linux**

```bash
sudo rm -r /etc/nginx
ls /etc/nginx
```

Kết quả:

```text
ls: cannot access '/etc/nginx': ...
```

### Tự kiểm tra Lab 2

- [ ] Nói được `/etc/nginx/nginx.conf` thuộc gói nào, trên distro của bạn.
- [ ] Đã so fingerprint trước khi tin một repo ngoài.
- [ ] Giải thích được vì sao có bản 1.30 trong repo mà máy vẫn giữ bản cũ.
- [ ] `curl http://localhost` báo không kết nối được, nghĩa là nginx đã gỡ hẳn.

### Dọn dẹp Lab 2

Repo ngoài không dùng nữa thì xóa cả khai báo lẫn khóa. 

**Ubuntu**

```bash
sudo rm /etc/apt/keyrings/nginx.asc
sudo rm /etc/apt/sources.list.d/nginx.sources
sudo apt update
```

**Rocky Linux**

```bash
sudo rm /etc/yum.repos.d/nginx.repo
sudo dnf remove -y \
  python3-dnf-plugin-versionlock
```

## Lab 3. Script backup, kiểm tra máy và đặt lịch

**Mục tiêu:** viết hai script dùng được thật: `backup.sh` nén một thư mục và chỉ giữ vài bản mới nhất, `kiem-tra.sh` xem ổ đĩa, RAM, dịch vụ. Sau đó để máy tự chạy chúng.

### Chuẩn bị

- [ ] Còn thư mục `~/shop-log` từ Lab 1. Nếu đã xóa thì làm lại bước 1 của Lab 1.
- [ ] Đúng múi giờ: `timedatectl`. Chưa đúng thì `sudo timedatectl set-timezone Asia/Ho_Chi_Minh`.
- [ ] Rocky Linux: có cron, `sudo dnf install -y cronie` rồi `sudo systemctl enable --now crond`.

### Các bước

#### Bước 1. Viết kiem-tra.sh

Ngưỡng cảnh báo lấy từ biến môi trường, nên thử được mà không phải sửa file.

```bash
mkdir -p ~/lab05 && cd ~/lab05
nano kiem-tra.sh
```

Nội dung `kiem-tra.sh`:

```bash
#!/usr/bin/env bash
# Kiểm tra sức khỏe máy. Thoát với mã 0 nếu ổn, 1 nếu có cảnh báo.
set -uo pipefail      # không dùng -e: mục này hỏng vẫn phải xem mục sau

nguong_dia=${NGUONG_DIA:-85}
nguong_ram=${NGUONG_RAM:-90}
xau=0

bao() {               # bao OK|WARN "nội dung"
  printf '%s %-4s %s\n' "$(date '+%F %T')" "$1" "$2"
  if [[ $1 != OK ]]; then xau=1; fi
}

kiem_o_dia() {
  local phan_tram noi so
  while read -r phan_tram noi; do
    so=${phan_tram%\%}                 # bỏ dấu % ở cuối
    if (( so >= nguong_dia )); then bao WARN "Ổ $noi đã dùng $so%"
    else bao OK "Ổ $noi đã dùng $so%"; fi
  done < <(df -P -x tmpfs -x devtmpfs -x efivarfs -x squashfs -x iso9660 |
    awk 'NR > 1 {print $5, $6}')
}

kiem_ram() {
  local so
  so=$(free | awk '/^Mem:/ {printf "%d", (1 - $7 / $2) * 100}')
  if (( so >= nguong_ram )); then bao WARN "RAM đã dùng $so%"
  else bao OK "RAM đã dùng $so%"; fi
}

kiem_dich_vu() {
  local hong
  hong=$(systemctl --failed --no-legend --plain | awk '{print $1}' | xargs)
  if [[ -n $hong ]]; then bao WARN "Dịch vụ hỏng: $hong"
  else bao OK "Không có dịch vụ nào hỏng"; fi
}

kiem_o_dia
kiem_ram
kiem_dich_vu
exit "$xau"
```

Chạy bình thường, rồi hạ ngưỡng ổ đĩa xuống 1% để ép nó cảnh báo:

```bash
chmod u+x kiem-tra.sh
./kiem-tra.sh; echo "mã thoát: $?"
NGUONG_DIA=1 ./kiem-tra.sh; echo "mã thoát: $?"
```

Kết quả, máy bạn có thể có thêm ổ /boot:

```text
2026-12-25 11:32:37 OK   Ổ / đã dùng 19%
2026-12-25 11:32:37 OK   RAM đã dùng 22%
2026-12-25 11:32:37 OK   Không có dịch vụ nào hỏng
mã thoát: 0
2026-12-25 11:32:37 WARN Ổ / đã dùng 19%
...
mã thoát: 1
```

#### Bước 2. cron: kiểm tra máy mỗi phút

Đưa script vào `/usr/local/bin`, rồi mở bảng lịch của bạn.

```bash
sudo install -m 755 kiem-tra.sh /usr/local/bin/
crontab -e
```

Thêm dòng này vào cuối, lưu lại. Để mỗi phút cho dễ thấy, dùng thật thì đổi thành `*/15`.

**Trong crontab**

```text
* * * * * /usr/local/bin/kiem-tra.sh >> $HOME/kiem-tra.log 2>&1
```

Chờ hơn một phút rồi xem:

```bash
tail -n 3 ~/kiem-tra.log
```

Kết quả:

```text
2026-12-25 11:34:01 OK   Ổ / đã dùng 19%
2026-12-25 11:34:01 OK   RAM đã dùng 22%
2026-12-25 11:34:01 OK   Không có dịch vụ nào hỏng
```

#### Bước 3. Viết backup.sh

Đọc từng dòng trước khi dán. Phần nào chưa hiểu thì mở lại trang slide về trap và xoay vòng.

```bash
nano backup.sh
```

**backup.sh**

```bash
#!/usr/bin/env bash
# Sao lưu một thư mục, chỉ giữ lại vài bản mới nhất.
# Dùng: backup.sh THU_MUC_NGUON THU_MUC_DICH [SO_BAN_GIU]
set -euo pipefail

nguon=${1:?Thiếu thư mục nguồn}
dich=${2:?Thiếu thư mục đích}
giu=${3:-7}

log() { printf '%s %s\n' "$(date '+%F %T')" "$*"; }

chet() { log "LỖI: $*" >&2; exit 1; }

[[ -d $nguon ]] || chet "không thấy thư mục $nguon"
[[ $giu =~ ^[1-9][0-9]*$ ]] || chet "số bản giữ phải là số từ 1"

ten=$(basename "$nguon")
file="$dich/$ten-$(date +%Y%m%d-%H%M%S).tar.gz"
tam="$file.part"
trap 'rm -f "$tam"' EXIT

mkdir -p "$dich"
log "Bắt đầu nén $nguon"
tar -czf "$tam" -C "$(dirname "$nguon")" "$ten"
tar -tzf "$tam" > /dev/null          # đọc thử, file hỏng thì dừng ở đây
mv "$tam" "$file"
log "Xong: $file, $(du -h "$file" | cut -f1)"

# Xếp mới nhất lên đầu, bỏ qua số bản cần giữ, còn lại thì xóa
find "$dich" -maxdepth 1 -name "$ten-*.tar.gz" |
  sort -r | tail -n "+$((giu + 1))" |
  while IFS= read -r cu; do
    rm -- "$cu"
    log "Xóa bản cũ: $cu"
  done
```

Kiểm tra cú pháp, đúng thì mới cho phép chạy. Không in ra gì là tốt.

```bash
bash -n backup.sh && chmod u+x backup.sh
```

#### Bước 4. Chạy bốn lần, chỉ giữ ba bản

Tới lần thứ tư, bản cũ nhất phải biến mất.

```bash
for i in 1 2 3 4; do ./backup.sh ~/shop-log ~/backup 3; sleep 1; done
ls -1 ~/backup
```

Kết quả:

```text
...
2026-12-25 11:31:06 Bắt đầu nén /home/an/shop-log
2026-12-25 11:31:06 Xong: /home/an/backup/shop-log-20261225-113106.tar.gz, 28K
2026-12-25 11:31:06 Xóa bản cũ: /home/an/backup/shop-log-20261225-113103.tar.gz
shop-log-20261225-113104.tar.gz
shop-log-20261225-113105.tar.gz
shop-log-20261225-113106.tar.gz
```

#### Bước 5. Cố tình gọi sai

Script tốt phải báo rõ lỗi và trả về mã khác 0.

```bash
./backup.sh
echo "mã thoát: $?"
./backup.sh ~/khong-co ~/backup
echo "mã thoát: $?"
```

Kết quả:

```text
./backup.sh: line 6: 1: Thiếu thư mục nguồn
mã thoát: 1
2026-12-25 11:31:07 LỖI: không thấy thư mục /home/an/khong-co
mã thoát: 1
```

#### Bước 6. Khôi phục thử

Bản backup chưa từng khôi phục thì chưa thể tin. Bung bản mới nhất ra chỗ khác rồi so với bản gốc.

```bash
moi=$(ls -1 ~/backup/*.tar.gz | tail -n 1)
mkdir -p ~/khoi-phuc
tar -xzf "$moi" -C ~/khoi-phuc
diff -r ~/shop-log ~/khoi-phuc/shop-log && echo "Giống hệt bản gốc"
```

Kết quả:

```text
Giống hệt bản gốc
```

#### Bước 7. Nhờ shellcheck soát lại

Không in ra gì nghĩa là không thấy vấn đề. Thử bỏ một cặp nháy kép rồi chạy lại để xem nó nhắc thế nào.

```bash
sudo apt install -y shellcheck        # Ubuntu
shellcheck backup.sh kiem-tra.sh
```

Trên Rocky Linux, gói nằm trong EPEL và tên viết hoa hai chữ:

```bash
sudo dnf config-manager --set-enabled crb
sudo dnf install -y epel-release && sudo dnf install -y ShellCheck
```

#### Bước 8. systemd timer: backup lúc 2:30 sáng

Chép script vào chỗ chung, rồi tạo hai file. Chữ EOF đầu không có nháy, nên shell tự điền tên bạn và thư mục nhà.

```bash
sudo install -m 755 backup.sh /usr/local/bin/

sudo tee /etc/systemd/system/backup.service <<EOF
[Unit]
Description=Sao lưu shop-log

[Service]
Type=oneshot
User=$(id -un)
ExecStart=/usr/local/bin/backup.sh $HOME/shop-log $HOME/backup 3
EOF

sudo tee /etc/systemd/system/backup.timer <<'EOF'
[Unit]
Description=Sao lưu shop-log mỗi đêm

[Timer]
OnCalendar=*-*-* 02:30
Persistent=true

[Install]
WantedBy=timers.target
EOF
```

Bật timer, chạy thử service ngay, rồi xem lịch và log:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
sudo systemctl start backup.service
systemctl list-timers backup.timer --no-pager
sudo journalctl -u backup.service -n 6 --no-pager -o cat
```

Kết quả:

```text
NEXT                        LEFT LAST PASSED UNIT         ACTIVATES
Sat 2026-12-26 02:30:00 +07  14h -         - backup.timer backup.service
...
Starting backup.service - Sao lưu shop-log...
2026-12-25 11:35:07 Bắt đầu nén /home/an/shop-log
2026-12-25 11:35:07 Xong: /home/an/backup/shop-log-20261225-113507.tar.gz, 28K
2026-12-25 11:35:07 Xóa bản cũ: /home/an/backup/shop-log-20261225-113104.tar.gz
backup.service: Deactivated successfully.
Finished backup.service - Sao lưu shop-log.
```

### Tự kiểm tra Lab 3

- [ ] `~/backup` luôn chỉ có ba bản, và bản mới nhất khôi phục ra giống hệt bản gốc.
- [ ] Cả hai script trả về mã khác 0 khi có chuyện.
- [ ] `kiem-tra.log` có thêm dòng mới mỗi phút.
- [ ] `systemctl list-timers` cho thấy lần chạy tới là 02:30.

### Dọn dẹp Lab 3

Xóa lịch, dịch vụ và dữ liệu thử. Hai script gốc vẫn nằm trong `~/lab05` để bạn dùng sau này.

```bash
crontab -l | grep -v kiem-tra.sh | crontab -
sudo systemctl disable --now backup.timer
sudo rm /etc/systemd/system/backup.service /etc/systemd/system/backup.timer
sudo systemctl daemon-reload
sudo rm /usr/local/bin/backup.sh /usr/local/bin/kiem-tra.sh
rm -r ~/backup ~/khoi-phuc ~/shop-log ~/kiem-tra.log
```

## Nếu bị vướng

| Bạn thấy | Thử cách này |
|---|---|
| Số liệu Lab 1 khác với bài | Script dán thiếu dòng. Chạy `md5sum ~/shop-log/access.log`, kết quả đúng bắt đầu bằng `b40e84e0`. Khác thì copy lại từ bản .md. |
| `Could not get lock` khi dùng apt | Máy đang tự cập nhật. Chờ vài phút rồi thử lại, đừng xóa file lock. |
| `404 Not Found` khi apt update | Sai dòng `Suites` trong `nginx.sources`. So với `lsb_release -cs`. |
| dnf đứng im ở bước tải | Gặp máy chủ tải chậm. Bấm Ctrl+C rồi chạy lại, dnf sẽ chọn máy chủ khác. |
| Lỗi có chữ `conflicts`, kèm nginx-core hoặc nginx-common | Bạn đang cài đè bản của nginx.org lên bản của distro. Gỡ bản cũ trước. |
| `Permission denied` khi chạy `./backup.sh` | Chưa `chmod u+x`, hoặc đang đứng ở thư mục chia sẻ từ máy thật. Chuyển về thư mục nhà. |
| `kiem-tra.log` mãi không có | Xem cron có chạy không: `systemctl status cron`, trên Rocky là `crond`. Xem lại dòng lịch bằng `crontab -l`. |
| Bản backup vừa tạo bị xóa ngay | Máy vừa đổi múi giờ. Script xếp theo ngày giờ trong tên file, nên bản mới bị coi là cũ. Chỉnh múi giờ xong hãy đặt lịch. |

## Quiz nhanh

Mỗi câu có một đáp án đúng. Câu 1 đến 5 thuộc Bài 03, câu 6 đến 10 thuộc Bài 04, câu 11 đến 15 thuộc Bài 05. Hãy ghi đáp án của bạn ra trước, rồi mới bấm mở.

### Câu 1

Bạn cần biết chính xác có bao nhiêu request trả về mã 502 trong `access.log`. Chọn lệnh nào?

- **A.** `grep -c 502 access.log`
- **B.** `grep 502 access.log | sort | uniq -c`
- **C.** `awk '$9 == 502' access.log | wc -l`
- **D.** `cut -c 502 access.log | wc -l`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Chỉ awk so đúng cột mã trạng thái. grep đếm luôn dòng có 502 ở chỗ khác, ví dụ số byte trả về. ([Bài 03 trang 18](../slides/03-linux-command-line.pdf))

</details>

### Câu 2

`ls -l` cho thấy `-rw-r----- 1 shopapi dev 4812 Dec 25 09:41 app.env`. User `an` thuộc nhóm `dev`. An làm được gì với file này?

- **A.** Đọc được, không sửa được
- **B.** Đọc và sửa đều được
- **C.** Không đọc, không sửa được
- **D.** Sửa được, không đọc được

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** An thuộc nhóm dev nên dùng ba chữ giữa `r--`, tức chỉ đọc. ([Bài 03 trang 10](../slides/03-linux-command-line.pdf))

</details>

### Câu 3

Ổ đĩa đầy 100%. Bạn xóa file log 10 GB của shop-api, nhưng `df -h` vẫn báo đầy. Vì sao?

- **A.** File đã vào thùng rác của root
- **B.** Lệnh df tới hôm sau mới cập nhật
- **C.** Phải định dạng lại ổ đĩa
- **D.** shop-api vẫn đang mở file đó

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Còn chương trình mở file thì kernel chưa trả lại chỗ. `sudo lsof +L1` chỉ ra ai đang giữ, khởi động lại nó là xong. ([Bài 03 trang 28](../slides/03-linux-command-line.pdf))

</details>

### Câu 4

Gõ `sudo echo "x" > /etc/a.conf` vẫn bị Permission denied. Vì sao?

- **A.** User này không được dùng sudo
- **B.** Shell mở file, không phải sudo
- **C.** echo không chạy được bằng root
- **D.** /etc không cho ai tạo file mới

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** sudo chỉ nâng quyền cho `echo`. Việc mở file do shell của bạn làm, bằng quyền thường. Dùng `echo "x" | sudo tee /etc/a.conf`. ([Bài 03 trang 14](../slides/03-linux-command-line.pdf))

</details>

### Câu 5

Bạn chạy thử shop-api bằng tay, giờ nó treo và không nhận Ctrl+C. Nên dừng nó thế nào?

- **A.** Gõ `kill` kèm PID, chờ vài giây, vẫn còn mới dùng `kill -9`
- **B.** Gõ `kill -9` ngay cho chắc chắn
- **C.** Đóng cửa sổ terminal rồi mở cửa sổ khác
- **D.** Khởi động lại cả máy để dọn sạch mọi thứ

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** `kill` gửi SIGTERM, cho chương trình thời gian ghi nốt dữ liệu và đóng kết nối. `kill -9` cắt ngang nên chỉ để cuối cùng. ([Bài 03 trang 25](../slides/03-linux-command-line.pdf))

</details>

### Câu 6

Bạn chạy `sudo apt update`, không có lỗi nào. Kiểm tra lại thì nginx vẫn là bản cũ. Vì sao?

- **A.** Phải gỡ nginx ra rồi cài lại
- **B.** Repo của Ubuntu không có bản mới
- **C.** Lệnh này cần thêm --refresh
- **D.** Lệnh này chỉ làm mới danh mục

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** `apt update` tải danh mục mới về máy. `apt upgrade` mới tải và cài gói theo danh mục đó. ([Bài 04 trang 10](../slides/04-package-management.pdf))

</details>

### Câu 7

Một đồng nghiệp quen Ubuntu gõ `sudo dnf update -y` trên server Rocky, định làm mới danh mục thôi. Chuyện gì xảy ra?

- **A.** Danh mục mới, gói giữ nguyên
- **B.** dnf báo lỗi, không có lệnh update
- **C.** Mọi gói có bản mới bị nâng cấp
- **D.** Chỉ các bản vá bảo mật được cài

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Trong dnf, `update` là tên cũ của `upgrade`. Thêm `-y` là đồng ý luôn, không còn cơ hội xem danh sách. ([Bài 04 trang 10](../slides/04-package-management.pdf))

</details>

### Câu 8

Vì sao file khai báo repo ngoài trên Ubuntu nên có dòng `Signed-By`?

- **A.** Để tải gói nhanh hơn qua HTTPS
- **B.** Để khóa chỉ dùng cho đúng repo đó
- **C.** Để apt tự gia hạn khóa hết hạn
- **D.** Để gói của hãng được ưu tiên hơn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Nếu bỏ mọi khóa vào chùm chung thì khóa của hãng này ký được cả gói giả của hãng khác. Khai báo riêng thì khóa bị lộ cũng chỉ ảnh hưởng repo của nó. ([Bài 04 trang 14](../slides/04-package-management.pdf))

</details>

### Câu 9

Bạn vừa `apt upgrade` để vá OpenSSL và thấy thành công. Công cụ quét vẫn báo nginx dùng OpenSSL cũ. Làm gì trước?

- **A.** Khởi động lại nginx
- **B.** Cài lại hệ điều hành
- **C.** Biên dịch OpenSSL từ mã nguồn
- **D.** Bỏ qua, vì công cụ quét sai

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** File trên ổ đĩa đã mới, nhưng nginx đang chạy vẫn giữ thư viện cũ trong RAM. Khởi động lại thì nó mới nạp bản đã vá. ([Bài 04 trang 23](../slides/04-package-management.pdf))

</details>

### Câu 10

Máy Ubuntu vừa bật lên, bạn cài gói thì gặp `Could not get lock /var/lib/dpkg/lock-frontend`. Nên làm gì?

- **A.** Xóa file lock rồi cài lại
- **B.** Khởi động lại tới khi hết lỗi
- **C.** Chờ vài phút rồi thử lại
- **D.** Cài bằng dpkg -i để tránh lock

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** File lock có nghĩa là một lệnh cài khác đang chạy, thường là cập nhật tự động lúc vừa bật máy. Xóa lock có thể làm hỏng sổ ghi các gói. ([Bài 04 trang 24](../slides/04-package-management.pdf))

</details>

### Câu 11

Script có `file="bao cao.txt"` rồi `rm $file`. Chuyện gì xảy ra?

- **A.** Xóa đúng file bao cao.txt
- **B.** rm tìm hai file: bao và cao.txt
- **C.** Bash báo lỗi cú pháp
- **D.** rm hỏi lại tên file cho chắc

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Shell cắt giá trị ở dấu cách. Hãy viết `rm "$file"`. ([Bài 05 trang 11](../slides/05-text-editors-and-bash-scripting.pdf))

</details>

### Câu 12

Script gõ tay thì chạy tốt, đặt vào cron thì log ghi `command not found`. Nguyên nhân hay gặp nhất là gì?

- **A.** Script chưa có quyền chạy
- **B.** cron chỉ chạy lệnh của root
- **C.** Script thiếu dòng shebang
- **D.** PATH của cron ngắn hơn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** cron không đọc `~/.bashrc` và chỉ tìm lệnh trong vài thư mục. Hãy viết đường dẫn đầy đủ. ([Bài 05 trang 24](../slides/05-text-editors-and-bash-scripting.pdf))

</details>

### Câu 13

Một script không có `set -e`, chạy `cd /srv/kho-cu` rồi `rm -rf ./*`. Thư mục kho-cu không tồn tại. Kết quả?

- **A.** Thư mục đang đứng bị xóa sạch
- **B.** Script dừng ở cd, không xóa gì
- **C.** Bash tự tạo thư mục kho-cu
- **D.** rm hỏi lại trước khi xóa

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** `cd` lỗi nhưng script vẫn đi tiếp, và `rm` chạy ở chỗ đang đứng. Có `set -e` thì script đã dừng ngay sau cd. ([Bài 05 trang 19](../slides/05-text-editors-and-bash-scripting.pdf))

</details>

### Câu 14

Script backup gặp lỗi, in ra chữ “LỖI” nhưng kết thúc bằng `exit 0`. systemd ghi nhận lần chạy đó thế nào?

- **A.** Thất bại, vì log có chữ LỖI
- **B.** Chưa rõ, chờ người xác nhận
- **C.** Thành công, không ai được báo
- **D.** Thất bại, tự chạy lại sau 5 phút

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** systemd, cron hay CI/CD đều nhìn mã thoát, không đọc chữ in ra. Gặp lỗi thì phải thoát với mã khác 0. ([Bài 05 trang 18](../slides/05-text-editors-and-bash-scripting.pdf))

</details>

### Câu 15

Vì sao `backup.sh` nén vào file `.part` trước rồi mới đổi tên?

- **A.** Để file nén nhỏ hơn
- **B.** Để tên thật chỉ dành cho file đủ
- **C.** Để tar không cần quyền root
- **D.** Để cron biết script đã chạy xong

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Mất điện giữa chừng thì chỉ còn lại một file .part dở dang. Bạn không bao giờ nhầm nó với một bản backup dùng được. ([Bài 05 trang 20](../slides/05-text-editors-and-bash-scripting.pdf))

</details>

### Bạn đang ở đâu?

- **12 đến 15 câu:** sẵn sàng cho Bài 06 về dịch vụ hệ thống.
- **8 đến 11 câu:** mở lại các trang ghi cạnh câu sai, đọc lướt là đủ.
- **Dưới 8 câu:** làm lại Lab 1 và Lab 3 mà không nhìn lời giải, rồi thử quiz lần nữa.

**Tiếp theo:** [Bài 06: Dịch vụ hệ thống và dịch vụ mạng](../notes/06-system-services-network.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
