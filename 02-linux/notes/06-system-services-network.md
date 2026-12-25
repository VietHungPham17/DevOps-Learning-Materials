# Bài 06: Dịch vụ hệ thống và dịch vụ mạng

> Xem bản trình chiếu có sơ đồ đầy đủ: [06-system-services-network.pdf](../slides/06-system-services-network.pdf) | Thực hành: [Lab & Quiz](../labs/06-08-services-storage-lab-quiz.md) | [Mục lục Module 2](../README.md)

Cho ứng dụng chạy nền và tự đứng dậy khi ngã, vào server an toàn, và hiểu các dịch vụ âm thầm giữ cho mạng hoạt động.

Bài này làm trên máy `lab01` đã dựng từ Bài 02. Ứng dụng ví dụ là `shop-api`, một API bán hàng nhỏ viết bằng Python. Lab 1 có sẵn mã nguồn để bạn chép.

## 1. systemd giữ ứng dụng sống

*Slide trang 3 đến 9*

### Vì sao không chạy tay

Gõ `python3 app.py` trong phiên SSH thì ứng dụng là con của phiên đó. Bạn đóng laptop, phiên SSH tắt, ứng dụng tắt theo và không ai bật lại. Mẹo `nohup ... &` giữ được ứng dụng khi đóng SSH, nhưng ứng dụng chết hoặc máy khởi động lại thì vẫn nằm im.

- **Dịch vụ (service)** là chương trình chạy nền, không cần ai ngồi trước màn hình.
- **systemd** là tiến trình số 1, trông coi mọi dịch vụ: bật khi máy khởi động, chạy lại khi chết, gom log về một chỗ.
- **Unit** là file chữ mô tả cho systemd biết phải chạy gì, bằng user nào. Unit của dịch vụ có đuôi `.service`.

### start khác enable

| Lệnh | Ngay bây giờ | Sau khi khởi động lại máy |
|---|---|---|
| `systemctl start shop-api` | Chạy | Tắt |
| `systemctl enable shop-api` | Chưa chạy | Chạy |
| `systemctl enable --now shop-api` | Chạy | Chạy |

Ba lệnh khác cũng dùng nhiều: `restart` khi vừa thay code, `reload` khi dịch vụ biết đọc lại cấu hình mà không ngắt kết nối (như nginx), `disable --now` để tắt hẳn.

> [!WARNING]
> Lỗi kinh điển: dịch vụ chạy ngon cả tháng, tới hôm máy khởi động lại để vá lỗi thì mất hút. Lý do thường chỉ là quên `enable`. Kiểm tra bằng `systemctl is-enabled shop-api`.

### Tự viết unit cho shop-api

File `/etc/systemd/system/shop-api.service`:

```ini
[Unit]
Description=Shop API
After=network.target

[Service]
User=shop
WorkingDirectory=/opt/shop-api
Environment=PORT=8080
ExecStart=/usr/bin/python3 /opt/shop-api/app.py
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

- `After=` chỉ là thứ tự. Nó không bảo đảm mạng đã thông.
- `User=shop` để ứng dụng bị chiếm thì kẻ xấu cũng chỉ có quyền của `shop`, không phải root.
- `ExecStart=` cần đường dẫn đầy đủ. Đây không phải bash, nên `&&`, `|`, `>` không chạy.
- `Restart=on-failure` và `RestartSec=3`: chết vì lỗi thì chờ 3 giây rồi bật lại.
- `WantedBy=multi-user.target` cho `enable` biết gắn dịch vụ vào đâu.

Sửa file xong phải nạp lại rồi mới khởi động:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now shop-api
```

> [!TIP]
> Mật khẩu và token đừng ghi vào unit vì ai trên máy cũng đọc được. Để trong file riêng, quyền 600, rồi trỏ tới bằng `EnvironmentFile=/etc/shop-api.env`.

### Hỏi status trước, journalctl sau

```bash
sudo systemctl status shop-api
sudo journalctl -u shop-api -n 50
sudo journalctl -u shop-api --since "10 min ago"
sudo journalctl -u shop-api -p err -b
```

`-u` chọn dịch vụ, `-n` số dòng cuối, `-p err` chỉ lấy dòng lỗi, `-b` từ lần khởi động này. Thêm `-f` để xem trực tiếp, Ctrl+C để thoát. Ứng dụng chỉ cần in ra màn hình, systemd tự gom vào journal.

### Dịch vụ không lên: đọc mã lỗi

systemd đi qua năm bước. Mã lỗi cho biết kẹt ở bước nào.

| Bước | Mã khi hỏng | Thường là do |
|---|---|---|
| Đọc unit | `bad-setting` | Sai chính tả, thiếu `ExecStart=` |
| Đổi sang user | `217/USER` | User trong `User=` không tồn tại |
| Vào thư mục | `200/CHDIR` | `WorkingDirectory=` không có |
| Chạy file | `203/EXEC` | Sai đường dẫn, thiếu quyền chạy |
| Ứng dụng lên | `1/FAILURE` | Lỗi code, port bận, thiếu cấu hình |

Mã từ 200 trở lên là systemd chưa chạy nổi ứng dụng, lỗi nằm trong unit. Mã 1 hoặc số nhỏ là ứng dụng đã chạy rồi tự thoát, lý do nằm trong log của nó. Bốn lệnh nên gõ theo thứ tự:

```bash
systemctl status shop-api
sudo journalctl -u shop-api -n 30 --no-pager
systemd-analyze verify /etc/systemd/system/shop-api.service
sudo -u shop /usr/bin/python3 /opt/shop-api/app.py
```

Lệnh cuối chạy tay bằng đúng user của dịch vụ. "Chạy tay thì được, chạy bằng systemd thì không" gần như luôn do khác user, khác thư mục hoặc thiếu biến môi trường.

### Restart có giới hạn

Mặc định, quá 5 lần khởi động trong 10 giây thì systemd dừng hẳn và báo `Start request repeated too quickly`. `RestartSec=3` giãn các lần thử ra nên không chạm giới hạn này. Đã chạm rồi thì sửa nguyên nhân trước, rồi xóa bộ đếm:

```bash
sudo systemctl reset-failed shop-api
sudo systemctl start shop-api
```

Restart che được lỗi thoáng qua, và cũng che luôn lỗi thật. Thỉnh thoảng hãy xem dịch vụ đã bị bật lại mấy lần: `systemctl show shop-api -p NRestarts`.

## 2. SSH dùng cho đúng

*Slide trang 10 đến 15*

### Vì sao key an toàn hơn mật khẩu

```mermaid
sequenceDiagram
  participant L as Laptop (private key)
  participant S as Server (public key)
  L->>S: Tôi là an, có chìa khớp public key này
  S->>L: Có trong authorized_keys, hãy ký thử
  L->>S: Gửi chữ ký, tạo ngay trên laptop
  S->>L: Chữ ký khớp, mở shell
```

Mật khẩu phải gửi sang server mỗi lần đăng nhập. Private key thì không bao giờ rời laptop, server chỉ nhận được chữ ký. Public key như ổ khóa, đưa cho ai cũng được.

### Tạo key và viết ssh config

Trên laptop, tạo key. Khi được hỏi, hãy đặt passphrase để mất laptop chưa phải là mất server:

```bash
ssh-keygen -t ed25519 -C "an@laptop"
```

Gửi public key sang server, hỏi mật khẩu lần cuối:

```bash
ssh-copy-id an@192.168.1.25
```

Thêm vào file `~/.ssh/config` trên laptop:

```text
Host lab01
  HostName 192.168.1.25
  User an
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
  ServerAliveInterval 60
```

Từ giờ chỉ cần gõ `ssh lab01`. Các lệnh `scp`, `rsync`, Git và Ansible cũng hiểu tên này.

> [!NOTE]
> Windows chưa có `ssh-copy-id`: mở file `id_ed25519.pub`, chép cả dòng vào `~/.ssh/authorized_keys` trên server. Vẫn bị hỏi mật khẩu thì xem quyền: thư mục `.ssh` là 700, file bên trong là 600.

### Tắt mật khẩu mà không tự nhốt mình

Làm đúng thứ tự: đăng nhập bằng key thành công trước, giữ nguyên cửa sổ SSH đang mở, rồi mới sửa. Trên server:

```bash
sudo tee /etc/ssh/sshd_config.d/10-an-toan.conf <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
EOF
sudo sshd -t
sudo sshd -T | grep -i passwordauth
```

Lệnh `sshd -t` không in gì là cú pháp đúng. Lệnh cuối phải in `passwordauthentication no`. Rồi áp dụng, trên Rocky thì thay `ssh` bằng `sshd`:

```bash
sudo systemctl reload ssh
```

Mở cửa sổ thứ hai, thử vào bằng key. Vào được mới đóng cửa sổ đầu.

> [!WARNING]
> SSH lấy giá trị **gặp đầu tiên**, không phải cuối cùng. Nhiều ảnh cloud có sẵn `50-cloud-init.conf` ghi `PasswordAuthentication yes`. Đặt tên file của bạn là 99 thì nó thua, là 10 thì nó thắng.

### Chép file

| | scp | rsync |
|---|---|---|
| Hợp với | Một vài file, chép một lần | Cả thư mục, chép đi chép lại |
| Chép lần hai | Gửi lại từ đầu | Chỉ gửi phần đã thay đổi |
| Đứt giữa chừng | Làm lại file đó | Chạy lại là chép tiếp phần còn thiếu |
| Cần cài thêm | Không | Phải có rsync ở cả hai máy |

```bash
scp app.py lab01:/tmp/
rsync -av --dry-run ./shop-api/ lab01:/opt/shop-api/
rsync -av ./shop-api/ lab01:/opt/shop-api/
```

Dòng thứ hai chỉ xem trước. Dấu `/` ở cuối **nguồn** rất quan trọng: `./shop-api/` chép những thứ bên trong, `./shop-api` chép cả thư mục và thành `/opt/shop-api/shop-api`. Tùy chọn `--delete` xóa file ở đích, nên luôn chạy `--dry-run` trước.

### SSH tunnel

Database chỉ nghe ở `127.0.0.1` trên server, nhưng bạn muốn xem từ laptop. Mở đường hầm và giữ cửa sổ này:

```bash
ssh -N -L 5433:127.0.0.1:5432 lab01
```

Ở cửa sổ khác trên laptop:

```bash
psql -h localhost -p 5433 -U shop shop
```

Đọc `-L` như sau: port 5433 ở laptop, chuyển tới `127.0.0.1:5432` **nhìn từ lab01**. Đây là cách để người có quyền ghé vào, không phải cách nối ứng dụng với database trên production.

## 3. DNS: từ tên ra địa chỉ

*Slide trang 16 đến 20*

### Chuyện gì xảy ra khi hỏi một cái tên

1. Laptop xem `/etc/hosts` và bộ nhớ đệm, không có thì hỏi **resolver** (router, `1.1.1.1`...).
2. Resolver hỏi **root**. Root chỉ sang nơi quản lý `.com`.
3. Resolver hỏi **TLD** `.com`. Nơi này chỉ sang name server của `example.com`.
4. Resolver hỏi **authoritative name server**, nơi thật sự giữ record, và nhận IP kèm TTL.
5. Resolver nhớ lại và trả lời laptop. Người hỏi sau được trả lời ngay.

### Các loại record hay gặp

| Loại | Trả lời câu hỏi | Ví dụ | Lưu ý |
|---|---|---|---|
| A | Tên này ở IPv4 nào? | `shop → 203.0.113.10` | Hay dùng nhất |
| AAAA | Tên này ở IPv6 nào? | `shop → 2001:db8::10` | Đã khai thì phải chạy thật |
| CNAME | Tên này là tên khác của ai? | `www → shop.example.com` | Không đặt được ở tên gốc |
| MX | Thư gửi về đâu? | `10 mail.example.com` | Số nhỏ hơn được ưu tiên |
| TXT | Ghi chú để máy khác đọc | `"v=spf1 -all"` | Chống giả mạo thư, xác minh chủ tên miền |
| NS | Ai giữ record của tên miền? | `ns1.example.com` | Đổi nhà cung cấp DNS là đổi chỗ này |

### TTL và chuyện đổi server

TTL là số giây các resolver được phép nhớ câu trả lời. TTL 24 giờ mà đổi IP ngay thì có người còn vào server cũ tới 24 giờ sau. Cách làm đúng:

1. Trước một ngày, hạ TTL xuống 60 giây. Phải đợi hết TTL **cũ** thì mọi người mới theo số mới.
2. Đổi record sang server mới. Chỉ khoảng một phút là mọi người chuyển sang.
3. Giữ server cũ thêm vài ngày, rồi nâng TTL lên lại.

### Hỏi thẳng DNS bằng dig

Cài trên Ubuntu bằng `sudo apt install bind9-dnsutils`, trên Rocky bằng `sudo dnf install bind-utils`.

```bash
dig shop.example.com
dig @1.1.1.1 shop.example.com +short
dig +trace shop.example.com
getent hosts shop.example.com
```

`NOERROR` kèm phần ANSWER là có câu trả lời, số ở giữa là TTL còn lại. `NXDOMAIN` là không có tên này. `SERVFAIL` là hỏi được nhưng phía sau đang hỏng.

> [!NOTE]
> `dig` không đọc `/etc/hosts`, còn ứng dụng thì có. `getent hosts` cho biết máy này thật sự dùng IP nào. Hai bên ra khác nhau thì xem `/etc/hosts` trước.

## 4. Giờ, địa chỉ và truyền file

*Slide trang 21 đến 27*

### Server lệch giờ thì hỏng gì

- Chứng chỉ HTTPS bị báo "not yet valid" dù vẫn tốt.
- AWS từ chối lời gọi API vì chữ ký lệch quá 5 phút (S3 cho phép 15 phút).
- Mã đăng nhập 6 số luôn sai, vì mã đổi mỗi 30 giây theo giờ.
- Ghép log nhiều server thì kết quả đứng trước nguyên nhân.

NTP xếp nguồn giờ theo tầng (stratum): tầng 0 là đồng hồ nguyên tử và GPS, máy của bạn thường ở tầng 3 hoặc 4. chrony đo thời gian gói tin đi và về, chia đôi để đoán độ trễ, rồi chỉnh đồng hồ từ từ.

### chrony

```bash
chronyc tracking
chronyc sources -v
timedatectl
sudo timedatectl set-timezone Asia/Ho_Chi_Minh
```

Trong `chronyc tracking`, dòng `Leap status` phải là `Normal`. Thấy `Not synchronised` thì xem máy có ra được UDP port 123 không. Lệch quá nhiều thì `sudo chronyc makestep` để nhảy ngay.

Ubuntu gọi dịch vụ này là `chrony`, file cấu hình ở `/etc/chrony/chrony.conf`. Rocky gọi là `chronyd`, file ở `/etc/chrony.conf`.

Hướng dẫn cũ dùng `ntpd`, `ntpdate`, `ntpq`: giờ thay bằng chrony. Đồng hồ hệ thống nên để UTC, múi giờ chỉ là cách hiển thị.

### DHCP: bốn bước DORA

| Bước | Ai gửi | Nói gì |
|---|---|---|
| Discover | Máy mới, gửi cho cả mạng | Có ai cấp IP không? |
| Offer | DHCP server | Lấy 192.168.1.25 đi, dùng trong 8 giờ |
| Request | Máy mới, vẫn gửi cho cả mạng | Tôi lấy 192.168.1.25 |
| Acknowledge | DHCP server | Đồng ý, kèm gateway, DNS và thời hạn |

IP chỉ là cho thuê. Được nửa thời hạn, máy hỏi riêng server cũ xin gia hạn. Tới 87,5% thì hỏi mọi server. Hết hạn mà không ai trả lời thì mất IP. Vì vậy khi DHCP hỏng, máy rớt mạng **từ từ**, từng máy một. Thấy IP dạng `169.254.x.x` là máy không nhận được trả lời từ DHCP.

Server cần địa chỉ cố định: đặt trước (reservation) trên DHCP theo địa chỉ MAC, hoặc khai IP tĩnh ngay trên máy. Bài 10 làm kỹ phần này.

> [!NOTE]
> ISC DHCP (gói `isc-dhcp-server`) trong các hướng dẫn cũ đã dừng bảo trì từ 2022. Bản kế nhiệm của cùng nhóm là **Kea**. Trên cloud thì có sẵn DHCP, bạn không phải dựng.

### Bỏ FTP, dùng SFTP

FTP gửi mật khẩu và nội dung file không mã hóa, lại cần mở port 21 cùng cả một dải port cho dữ liệu. SFTP chạy bên trong SSH nên được mã hóa, chỉ cần port 22 và có sẵn trên server.

Đối tác chỉ cần gửi file thì cho họ SFTP, đừng cho shell. File `/etc/ssh/sshd_config.d/20-doi-tac.conf`:

```text
Match User doitac
    ForceCommand internal-sftp
    ChrootDirectory /srv/sftp/doitac
    AuthorizedKeysFile /etc/ssh/keys/%u
    AllowTcpForwarding no
```

Chuẩn bị user và thư mục trước khi reload SSH. File `doitac.pub` là public key họ gửi cho bạn:

```bash
sudo useradd -M -d / -s /usr/sbin/nologin doitac
sudo install -d /etc/ssh/keys /srv/sftp/doitac
sudo install -d -o doitac /srv/sftp/doitac/nhan
sudo cp doitac.pub /etc/ssh/keys/doitac
```

Thư mục `ChrootDirectory` phải thuộc root và người khác không ghi được, nếu không SSH ngắt kết nối ngay. Vì vậy mới cần thư mục con `nhan` cho họ ghi vào. Hệ thống cũ bắt buộc phải dùng FTP thì chọn **FTPS** (FTP bọc thêm TLS) và chỉ mở trong mạng riêng.

## Những điều đáng nhớ

1. **Dịch vụ thì giao cho systemd.** Nhớ `enable --now`, và `Restart=on-failure`.
2. **Mã lỗi chỉ chỗ kẹt.** Từ 200 trở lên là lỗi unit, số nhỏ là lỗi ứng dụng.
3. **SSH bằng key, tắt mật khẩu.** Thử cửa sổ thứ hai rồi mới đóng cửa sổ đầu.
4. **Hạ TTL trước khi đổi IP.** Và hỏi `dig` thay vì đoán.

## Câu hỏi tự kiểm tra

1. Dịch vụ báo `203/EXEC` thì nên xem lại file nào?
2. Vì sao hạ TTL đúng lúc đổi IP là đã muộn?
3. Máy nhận IP `169.254.10.7`. Bạn nghi thứ gì hỏng?

**Tiếp theo:** [Bài 07: Database, Web Server và Disaster Recovery](07-databases-webservers-dr.md), đặt nginx trước `shop-api` và nối nó với PostgreSQL. Lab 1 của [Lab & Quiz Bài 06-08](../labs/06-08-services-storage-lab-quiz.md) làm lại trọn phần systemd.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
