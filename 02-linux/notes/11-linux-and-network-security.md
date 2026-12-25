# Bài 11: Bảo mật Linux và bảo mật mạng

> Xem bản trình chiếu có sơ đồ đầy đủ: [11-linux-and-network-security.pdf](../slides/11-linux-and-network-security.pdf) | Thực hành: [Lab & Quiz](../labs/09-11-networking-security-lab-quiz.md) | [Mục lục Module 2](../README.md)

Khóa cửa vào, hiểu ổ khóa trên thanh địa chỉ hoạt động ra sao, và biết làm gì trong giờ đầu tiên khi có chuyện.

> [!WARNING]
> Vài lệnh trong bài có thể khóa bạn ngoài server. Hãy tập trên máy ảo `lab01`, chụp snapshot trước, và luôn giữ một cửa sổ đang đăng nhập.

## 1. Nghĩ theo lớp

*Slide trang 3 đến 6*

### Mỗi kiểu tấn công dừng ở một lớp khác nhau

| Kiểu tấn công | Lớp chặn được nó |
|---|---|
| Quét tìm port database | Tường lửa, chỉ mở port 22 và 443 |
| Dò mật khẩu SSH | SSH key, không nhận mật khẩu |
| Khai thác lỗi đã có bản vá | Bản vá mới |
| Lỗi trong code của `shop-api` | Quyền tối thiểu, user riêng không có sudo |
| Mọi lớp đều thủng | Backup cất ở nơi khác |

Không lớp nào chặn được tất cả. Tường lửa không chặn được lỗi trong code, vì port 443 phải mở. Server nhỏ cũng bị nhắm tới, vì kẻ gõ cửa là chương trình quét tự động, không chừa ai.

### Quyền tối thiểu

Tạo user riêng cho `shop-api`, không đăng nhập được. File bí mật thì chỉ user đó đọc được:

```bash
sudo useradd --system --shell /usr/sbin/nologin shopapi
sudo mkdir -p /etc/shop-api
sudo touch /etc/shop-api/env
sudo chown root:shopapi /etc/shop-api/env
sudo chmod 640 /etc/shop-api/env
```

Cho user `an` khởi động lại đúng một dịch vụ. Mở file bằng `sudo visudo -f /etc/sudoers.d/an-shop` rồi viết:

```text
an ALL=(root) /usr/bin/systemctl restart shop-api
```

- Luôn sửa quyền sudo bằng `visudo`, vì nó kiểm tra cú pháp trước khi lưu. Sai một dấu là có thể không ai dùng được sudo nữa.
- Đừng `chmod 777` để "cho chạy đã". Nó cho mọi user trên máy quyền ghi.
- Đăng nhập bằng user thường, dùng `sudo` cho từng lệnh. Log sẽ ghi ai làm gì.

### Vá đều đặn, mở ít cửa

| Việc | Ubuntu Server | Rocky Linux |
|---|---|---|
| Vá tay | `sudo apt update`, `sudo apt upgrade` | `sudo dnf upgrade` |
| Tự vá bản bảo mật | `unattended-upgrades`, thường bật sẵn | Cài `dnf-automatic`, bật timer |
| Có cần khởi động lại? | Có file `/var/run/reboot-required` | `sudo dnf needs-restarting -r` |
| Máy đang mở cửa nào? | `sudo ss -tulnp` | `sudo ss -tulnp` |

Mỗi dòng `ss` in ra là một cửa. Không biết nó là gì thì tìm hiểu, không dùng thì tắt. Database và trang quản trị chỉ nên chờ ở `127.0.0.1` hoặc IP nội bộ.

## 2. Siết cửa vào

*Slide trang 7 đến 13*

### SSH key

Private key nằm trên laptop và không bao giờ rời đi. Server chỉ giữ public key. Khi bạn vào, server đưa dữ liệu của phiên này, laptop ký bằng private key, server kiểm chữ ký bằng public key.

```bash
ssh-keygen -t ed25519 -C "an@laptop"
ssh-copy-id an@192.168.1.25
ssh an@192.168.1.25
```

Đặt passphrase cho key. Mỗi người, mỗi laptop một key. File không có đuôi `.pub` là bí mật: đừng gửi vào chat, đừng đưa lên Git.

### Siết sshd theo thứ tự

1. Vào được bằng key trước đã. Chưa vào được thì **dừng ở đây**.
2. Tạo file `/etc/ssh/sshd_config.d/00-siet-ssh.conf`, thay `an` bằng user của bạn:

   ```text
   PermitRootLogin no
   PasswordAuthentication no
   KbdInteractiveAuthentication no
   AllowUsers an
   ```

3. Kiểm tra, rồi áp dụng. Phiên đang mở không bị ngắt:

   ```bash
   sudo sshd -t
   sudo sshd -T | grep -Ei "rootlogin|passworda"
   sudo systemctl reload ssh     # Rocky: sshd
   ```

4. Mở cửa sổ **thứ hai**, đăng nhập thử. Được rồi mới đóng cửa sổ cũ.
5. Thử từ máy không có key: phải thấy `Permission denied`.

> [!NOTE]
> Vì sao tên file bắt đầu bằng **00**? sshd lấy giá trị gặp **đầu tiên**. Máy trên cloud hay có sẵn file `50-cloud-init.conf` bật mật khẩu. File của bạn phải đứng trước nó.

### fail2ban

fail2ban đọc log của sshd, thấy một IP đăng nhập sai nhiều lần thì chặn IP đó một thời gian. File `/etc/fail2ban/jail.d/sshd.local`:

```ini
[sshd]
enabled  = true
maxretry = 5
findtime = 10m
bantime  = 1h
ignoreip = 127.0.0.1/8 192.168.1.0/24
```

Xem ai đang bị chặn bằng `sudo fail2ban-client status sshd`. Trên Rocky Linux, cần cài `epel-release` trước. Đừng coi đây là lớp chính: kẻ dò thường dùng hàng nghìn IP, mỗi IP thử vài lần. Lớp chính là SSH key.

### Tường lửa

ufw, firewalld và security group của AWS đều **nhớ kết nối (stateful)**. Bạn chỉ viết luật cho người gọi vào trước, gói trả lời tự được cho qua. Loại **stateless** thì phải viết luật cho cả hai chiều, bạn sẽ gặp ở Network ACL của AWS.

| Hành động | Bên kia thấy gì |
|---|---|
| accept | Kết nối được |
| reject | Bị từ chối ngay |
| drop | Im lặng, chờ mãi rồi timed out |

Danh sách luật (**ACL**) thường đọc từ trên xuống, trúng luật nào dừng ở luật đó. Vì vậy ngoại lệ hẹp đặt ở trên, luật rộng ở dưới. Với ufw, `sudo ufw insert 1 deny from 203.0.113.66` chèn luật lên đầu.

**Ubuntu, dùng ufw.** Mở SSH **trước** khi bật:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 443/tcp
sudo ufw default deny incoming
sudo ufw enable
sudo ufw status verbose
```

**Rocky Linux, dùng firewalld.** Thường đã bật sẵn và cho phép ssh:

```bash
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

`--permanent` ghi vào file, phải reload mới chạy. Không có nó thì chạy ngay nhưng mất khi khởi động lại.

> [!WARNING]
> Port mở bằng Docker (`docker run -p`) **đi vòng qua ufw**. Muốn chỉ máy này dùng thì ghi `-p 127.0.0.1:8080:8080`.

## 3. Hash, mã hóa, chữ ký và TLS

*Slide trang 14 đến 20*

### Ba việc khác nhau

| | Hash | Mã hóa | Ký số |
|---|---|---|---|
| Trả lời câu hỏi | Có bị sửa không? | Có ai đọc trộm không? | Ai gửi, có bị sửa không? |
| Cần khóa? | Không | Có, để khóa và mở | Private key để ký, public key để kiểm |
| Ví dụ nên dùng | SHA-256 | AES-256 | Ed25519 |

Hash là một chiều, không tính ngược ra file được. **Base64 không phải mã hóa**, ai cũng dịch ngược được. **MD5 và SHA-1** đã bị phá, đừng dùng cho việc bảo mật.

Mã hóa **đối xứng** dùng chung một khóa: rất nhanh, nhưng khó ở chỗ đưa khóa cho nhau. **Bất đối xứng** dùng một cặp khóa: không phải trao tay, nhưng chậm hơn nhiều. HTTPS dùng cả hai.

### Lưu mật khẩu người dùng

| Cách lưu | Lộ database thì sao? | Nên dùng? |
|---|---|---|
| Chữ thường | Mất hết ngay lập tức | Không bao giờ |
| Mã hóa AES | Lộ luôn khóa là mất hết | Không |
| MD5, SHA-256 | Card đồ họa thử hàng tỷ lần mỗi giây | Không, vì quá nhanh |
| Argon2id + salt | Mỗi lần thử tốn thời gian và RAM | Có, cho hệ thống mới |
| bcrypt, cost 10 trở lên | Vẫn chậm, dò rất tốn | Được, nếu đang dùng sẵn |

**Salt** làm hai người trùng mật khẩu có hai kết quả khác nhau. Hãy dùng thư viện có sẵn, đừng tự viết.

### TLS và chứng chỉ

```mermaid
sequenceDiagram
  participant B as Trình duyệt
  participant N as nginx
  B->>N: 1. Nửa khóa của tôi
  N->>B: 2. Nửa khóa của tôi, chứng chỉ, chữ ký
  B->>N: 3. Chứng chỉ ổn, ta bắt đầu
  Note over B,N: Từ đây mọi thứ mã hóa bằng một khóa chung
```

TLS lo ba việc: không ai đọc được, không ai sửa được, và đúng là `shop.example.com`. TLS **không** lo việc trang web có trung thực hay không. Chỉ bật **TLS 1.2 và 1.3**.

Trình duyệt tin chứng chỉ vì lần ngược được: chứng chỉ của trang do intermediate CA ký, intermediate do **root CA** ký, còn root CA có sẵn trong máy. Xem chứng chỉ của một trang:

```bash
openssl s_client -connect shop.example.com:443 \
  -servername shop.example.com </dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

| Lỗi | Nghĩa là |
|---|---|
| expired | Quên gia hạn |
| name mismatch | Sai tên miền |
| self-signed | Tự ký, chưa ai bảo chứng |
| unable to get local issuer | Server quên gửi intermediate |

`curl -k` bỏ qua bước kiểm tra này, nên đừng để nó trong script chạy thật.

### Let's Encrypt

Có tên miền trỏ về máy thì lấy chứng chỉ miễn phí được:

```bash
sudo certbot --nginx -d shop.example.com
sudo certbot renew --dry-run
systemctl list-timers | grep certbot
```

Chứng chỉ Let's Encrypt hiện dài ba tháng, giảm còn 64 ngày từ 10/02/2027 và 45 ngày từ 16/02/2028. Giới hạn chung cho mọi CA cũng giảm dần: 200 ngày hiện nay, 100 ngày từ 15/03/2027, 47 ngày từ 15/03/2029. Gia hạn bằng tay là chắc chắn có ngày quên, nên hãy để máy tự gia hạn **và** có cảnh báo trước khi hết hạn.

## 4. Lớp trong: SELinux và WAF

*Slide trang 21 đến 25*

### SELinux và AppArmor

Đây là cửa thứ hai, đứng sau quyền file. nginx bị chiếm quyền thì kẻ xấu vẫn không đọc được SSH key trong `/home`, dù file lỡ để quyền rộng.

- **SELinux (Rocky, RHEL):** dán nhãn lên mọi file và tiến trình. Mặc định ở mức Enforcing.
- **AppArmor (Ubuntu):** mỗi chương trình có một hồ sơ ghi đường dẫn được đụng tới.

nginx trên Rocky Linux báo 403 hoặc 502 dù quyền file đã đúng? Đọc log trước:

```bash
getenforce
sudo ausearch -m AVC -ts recent
```

**403, web để ở chỗ lạ như `/srv/shop`:** dán đúng nhãn. Thiếu lệnh `semanage` thì cài gói `policycoreutils-python-utils`.

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/shop(/.*)?"
sudo restorecon -Rv /srv/shop
```

**502, nginx đứng trước shop-api ở port 8080:** cho phép nginx tự gọi ra mạng.

```bash
sudo setsebool -P httpd_can_network_connect on
```

> [!TIP]
> Nhiều bài hướng dẫn mở đầu bằng "tắt SELinux đi". Hai cách sửa ở trên xử lý được phần lớn trường hợp mà không phải tháo khóa cửa.

### Firewall mạng khác WAF ở đâu

| | Firewall mạng (lớp 3, 4) | WAF (lớp 7) |
|---|---|---|
| Nhìn vào | IP, port | Nội dung request HTTP |
| Đặt ở đâu | Biên mạng, và trên từng máy | Trước web, sau khi đã mở TLS |
| Chặn nhầm | Hiếm | Có, nên chạy chế độ chỉ ghi log trước |

WAF giúp mua thời gian, không thay được việc sửa code. Cách chữa thật cho SQL injection là câu SQL có tham số.

### OWASP Top 10 bản 2025

| Nhóm lỗi | Với shop-api, đó là |
|---|---|
| A01 Broken Access Control | Đổi số trên URL, xem được đơn người khác |
| A02 Security Misconfiguration | Trang quản trị mở ra Internet |
| A03 Software Supply Chain Failures | Cài nhầm thư viện có mã độc |
| A04 Cryptographic Failures | Lưu mật khẩu bằng MD5 |
| A05 Injection | Ghép chữ người dùng gõ vào câu SQL |
| A06 Insecure Design | Không giới hạn số lần thử mã giảm giá |
| A07 Authentication Failures | Cho đặt mật khẩu 123456 |
| A08 Software or Data Integrity Failures | Cài bản cập nhật không kiểm chữ ký |
| A09 Security Logging and Alerting Failures | Bị dò cả tuần mà không ai hay |
| A10 Mishandling of Exceptional Conditions | Lỗi thì in cả câu SQL ra màn hình |

A02, A03, A08, A09 nằm nhiều ở cấu hình server, pipeline và monitoring, tức là phần việc của DevOps.

## 5. Khi nghi bị xâm nhập

*Slide trang 26 đến 28*

| Bạn thấy | Xem bằng | Đáng ngờ khi |
|---|---|---|
| CPU cao suốt đêm | `ps aux --sort=-%cpu \| head` | Tên lạ, chạy từ `/tmp` hoặc `/dev/shm` |
| Ai đã đăng nhập? | `sudo journalctl -u ssh -g Accepted` | IP hoặc giờ giấc không phải của nhóm |
| Máy gọi đi đâu? | `sudo ss -tnp state established` | Nối tới IP lạ, port lạ |
| Có key lạ không? | `sudo cat /root/.ssh/authorized_keys` | Dòng không ai nhận là của mình |
| Có lịch chạy lạ? | `systemctl list-timers`, `sudo crontab -l` | Tải file từ mạng về rồi chạy |

Trên Rocky Linux, dịch vụ tên là `sshd` thay vì `ssh`.

**Năm việc trong giờ đầu tiên, theo đúng thứ tự:**

1. **Cô lập.** Chặn mọi đường vào ra, chỉ chừa IP của bạn. Chưa tắt máy vội, vì mất dấu vết trong RAM.
2. **Báo và ghi giờ.** Báo người phụ trách. Mỗi việc làm ghi một dòng kèm thời gian.
3. **Giữ bằng chứng.** Snapshot ổ đĩa, chép log sang nơi khác, trước khi xóa bất cứ gì.
4. **Thay hết khóa.** SSH key, mật khẩu database, token từng nằm trên máy. Làm từ một máy sạch.
5. **Dựng máy mới.** Từ bản sạch, vá lỗ hổng, khôi phục dữ liệu trước lúc bị xâm nhập. Đừng chỉ xóa file lạ rồi dùng tiếp.

> [!NOTE]
> Có quyền root là sửa được cả log trên máy. Vì vậy log phải được gửi sang máy khác từ trước, Module 7 sẽ làm việc này.

## Những điều đáng nhớ

1. **Xếp nhiều lớp, đừng tin một lớp.** Quyền tối thiểu cứu bạn khi lớp ngoài thủng.
2. **SSH key, tắt mật khẩu, tắt root.** Thử ở cửa sổ thứ hai rồi mới đóng cửa sổ cũ.
3. **Hash, mã hóa, ký là ba việc.** Mật khẩu thì hash chậm có salt.
4. **Máy đã bị chiếm thì dựng lại.** Cô lập, giữ bằng chứng, thay khóa, làm mới.

## Câu hỏi tự kiểm tra

1. Vì sao file cấu hình sshd của bạn nên bắt đầu bằng `00`?
2. nginx trên Rocky báo 502 dù shop-api vẫn chạy, bạn nghi gì?
3. Vì sao SHA-256 tốt để kiểm tra file tải về, mà không tốt để lưu mật khẩu?

**Tiếp theo:** làm [Lab & Quiz Bài 09-11](../labs/09-11-networking-security-lab-quiz.md). Xong là hết Module 2, bạn đã sẵn sàng lên cloud ở Module 3.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
