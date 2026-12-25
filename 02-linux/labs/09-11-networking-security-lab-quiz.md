# Lab & Quiz: Linux, Bài 09, Bài 10 và Bài 11

> Bản in khổ A4: [09-11-networking-security-lab-quiz.pdf](09-11-networking-security-lab-quiz.pdf) | Xem lại bài giảng: [Bài 09](../notes/09-networking-fundamentals.md), [Bài 10](../notes/10-linux-networking-troubleshooting.md), [Bài 11](../notes/11-linux-and-network-security.md) | [Mục lục Module 2](../README.md)

Ba lab đi từ giấy bút tới server thật: chia một dải mạng, tự gây lỗi mạng rồi tự tìm, và khóa một server mà không khóa luôn chính mình.

| Phần | Nội dung | Làm ở đâu | Thời gian |
|---|---|---|---|
| Lab 1 | Tính subnet, chia mạng cho shop-api | Giấy bút, máy có Python 3 | 45 phút |
| Lab 2 | Bốn lỗi mạng, lần ra từng lỗi một | `lab01`, mạng riêng trong máy | 60 phút |
| Lab 3 | Siết SSH, tường lửa, chứng chỉ TLS | `lab01`, có snapshot | 60 phút |
| Quiz | 15 câu, bấm vào từng câu để mở đáp án | Không cần máy | 20 phút |

## Lab 1. Tính subnet và chia mạng cho shop-api

**Mục tiêu:** tính tay được một subnet, và chia được một dải mạng cho cả hệ thống mà không đè lên nhau, không thiếu chỗ.

#### Bước 1. Tính tay bốn địa chỉ

Làm theo bốn bước ở [Bài 09, mục 4](../notes/09-networking-fundamentals.md#4-chia-mạng-subnet-và-cidr). Tính xong hết rồi hãy chấm.

| Địa chỉ | Mạng | Dùng được từ, đến | Broadcast | Số máy |
|---|---|---|---|---|
| `192.168.1.130/25` | | | | |
| `10.20.17.9/22` | | | | |
| `172.16.40.200/28` | | | | |
| `10.10.255.1/20` | | | | |

Với `/22` và `/20`, phần chia nằm ở **số thứ ba**. Khối `/22` nhảy theo 4, khối `/20` nhảy theo 16.

#### Bước 2. Tự chấm bằng Python

Đổi địa chỉ trong lệnh rồi chạy lại cho từng dòng.

```bash
python3 -c "
import ipaddress
n = ipaddress.ip_interface('192.168.1.130/25').network
print(n, n[1], n[-2], n[-1], n.num_addresses - 2)"
```

Lệnh in ra mạng, địa chỉ dùng được đầu và cuối, broadcast, số máy:

```text
192.168.1.128/25 192.168.1.129 192.168.1.254 192.168.1.255 126
```

#### Bước 3. Hai máy này có cùng mạng không?

Trả lời kèm một câu giải thích. Khác mạng thì phải đi qua gateway.

- (a) `10.20.5.60/26` và `10.20.5.70/26`
- (b) `10.20.16.5/22` và `10.20.19.200/22`
- (c) `192.168.1.10/24` và `192.168.2.10/24`

### Bài thiết kế: mạng cho môi trường thử nghiệm

Nhóm được cấp dải `10.30.0.0/20` để dựng một bản shop-api thử nghiệm trên AWS:

- Hai khu vực A và B, mỗi khu vực có đủ ba lớp: public, app, db.
- Mỗi khu vực cần chỗ cho 20 máy public, **400** máy app, 10 máy db.
- Sau này có thể thêm khu vực C, với đủ ba lớp như trên. Hãy chừa sẵn chỗ.
- AWS giữ lại 5 địa chỉ trong mỗi subnet. Mỗi khối phải bắt đầu ở đúng bội số của nó.

#### Bước 1. Vẽ ra giấy trước

Kẻ một thanh từ `10.30.0.0` đến `10.30.15.255`. Xếp lớp to nhất trước.

#### Bước 2. Nhờ máy chấm

Lưu thành `chia_mang.py`. Kế hoạch trong file **cố ý sai**, hãy thay bằng của bạn.

```python
from ipaddress import ip_network

KHOI = ip_network("10.30.0.0/20")
KE_HOACH = {   # tên subnet: (dải bạn chọn, số máy cần có)
    "public-a": ("10.30.0.0/24", 20),
    "public-b": ("10.30.0.0/24", 20),
    "app-a": ("10.30.0.0/24", 400),
    "app-b": ("10.30.0.0/24", 400),
    "db-a": ("10.30.0.0/24", 10),
    "db-b": ("10.30.0.0/24", 10),
}

so_loi, da_chia = 0, {}
for ten, (dai, can) in KE_HOACH.items():
    mang = ip_network(dai)         # ValueError: dải không bắt đầu đúng chỗ
    con = mang.num_addresses - 5   # AWS giữ lại 5 địa chỉ
    loi = [f"đè lên {t}" for t, m in da_chia.items() if mang.overlaps(m)]
    if not mang.subnet_of(KHOI):
        loi.append(f"nằm ngoài {KHOI}")
    if con < can:
        loi.append(f"cần {can} máy")
    da_chia[ten] = mang
    so_loi += len(loi)
    print(ten, dai, f"{con} máy:", ", ".join(loi) or "OK")
print("Số lỗi:", so_loi)
```

#### Bước 3. Chạy và sửa cho tới khi hết lỗi

```bash
python3 chia_mang.py
```

Lần đầu bạn sẽ thấy nhiều lỗi như dưới đây. Đích đến là sáu dòng OK và `Số lỗi: 0`.

```text
public-a 10.30.0.0/24 251 máy: OK
public-b 10.30.0.0/24 251 máy: đè lên public-a
app-a 10.30.0.0/24 251 máy: đè lên public-a, đè lên public-b, cần 400 máy
...
Số lỗi: 17
```

### Bảng tự chấm Lab 1

| Tiêu chí | Điểm |
|---|---|
| Bốn địa chỉ ở bước 1, mỗi địa chỉ một điểm. Ba câu ở bước 3, một điểm | 5 |
| `chia_mang.py` in ra `Số lỗi: 0` | 2 |
| Còn đủ chỗ cho khu vực C, và ghi rõ là chỗ nào | 2 |
| Nhìn vào dải là đoán được lớp nào, khu vực nào | 1 |

Từ 8 điểm trở lên là ổn.

<details>
<summary>Bài mẫu Lab 1, tự làm xong hãy mở</summary>

| Địa chỉ | Mạng | Dùng được từ, đến | Broadcast | Số máy |
|---|---|---|---|---|
| `192.168.1.130/25` | 192.168.1.128 | .129 đến .254 | 192.168.1.255 | 126 |
| `10.20.17.9/22` | 10.20.16.0 | 10.20.16.1 đến 10.20.19.254 | 10.20.19.255 | 1022 |
| `172.16.40.200/28` | 172.16.40.192 | .193 đến .206 | 172.16.40.207 | 14 |
| `10.10.255.1/20` | 10.10.240.0 | 10.10.240.1 đến 10.10.255.254 | 10.10.255.255 | 4094 |

**Cùng mạng không?** (a) Không, .60 thuộc khối 0 đến 63, .70 thuộc khối 64 đến 127. (b) Có, khối `/22` đi từ 16 tới 19. (c) Không, khác số thứ ba.

Một cách chia đạt yêu cầu:

```python
KE_HOACH = {   # tên subnet: (dải bạn chọn, số máy cần có)
    "public-a": ("10.30.8.0/26", 20),
    "public-b": ("10.30.8.64/26", 20),
    "app-a": ("10.30.0.0/23", 400),
    "app-b": ("10.30.2.0/23", 400),
    "db-a": ("10.30.9.0/26", 10),
    "db-b": ("10.30.9.64/26", 10),
}
```

| Lớp | Chừa cho khu vực C | Vì sao chọn cỡ này |
|---|---|---|
| app | `10.30.4.0/23` | `/24` chỉ còn 251 máy, thiếu. `/23` còn 507 |
| public | `10.30.8.128/26` | `/27` còn 27 máy, vẫn đủ nhưng hơi sát |
| db | `10.30.9.128/26` | Dư nhiều, đổi lại dễ nhớ |

Bạn chia khác mà `Số lỗi: 0` và vẫn có chỗ cho C thì cũng đúng.

</details>

## Lab 2. Bốn lỗi mạng, lần ra từng lỗi một

**Mục tiêu:** nhìn câu báo lỗi là biết nên xem ở đâu, và chứng minh được nguyên nhân bằng một lệnh trước khi sửa.

Linux có **network namespace**: một vùng mạng riêng, có card, IP, bảng định tuyến và tường lửa của riêng nó. Container cũng dùng thứ này. Bạn sẽ dựng hai "máy" như vậy, phá thoải mái, mạng thật của `lab01` không bị đụng tới.

```mermaid
flowchart LR
  K["khach<br/>10.20.1.10/24"] ---|"dây ảo (veth)"| S["shop<br/>10.20.1.25/24<br/>shop-api, port 8080"]
```

### Chuẩn bị

- [ ] Đang ở trong máy `lab01`, user có quyền sudo.
- [ ] Đã cài công cụ, chọn đúng distro:

```bash
# Ubuntu
sudo apt update
sudo apt install -y iproute2 nftables tcpdump curl netcat-openbsd python3
```

```bash
# Rocky Linux
sudo dnf install -y iproute nftables tcpdump curl nmap-ncat python3
```

#### Bước 1. Tạo file `mang-lab.sh`

Dán nguyên đoạn dưới vào file. Đừng đọc kỹ các dòng `loi` ở phần cuối, vì đó là đáp án.

```bash
#!/usr/bin/env bash
# Hai "máy" khach và shop nằm trong một máy Linux, nối bằng sợi dây ảo.
set -eu
D=/run/mang-lab

don() {
  [ ! -f $D/pid ] || kill "$(cat $D/pid)" 2>/dev/null || true
  for m in khach shop; do ip netns del $m 2>/dev/null || true; done
  rm -rf $D /etc/netns/khach
}

dung() {   # $1: địa chỉ mà shop-api sẽ chờ
  don; sleep 1
  mkdir -p $D/web /etc/netns/khach
  echo "shop-api: OK" >$D/web/index.html
  echo "10.20.1.25 shop.example.com" >/etc/netns/khach/hosts
  ip netns add khach; ip netns add shop
  ip link add eth0 netns khach type veth peer name eth0 netns shop
  ip -n khach addr add 10.20.1.10/24 dev eth0
  ip -n shop addr add 10.20.1.25/24 dev eth0
  for m in khach shop; do
    ip -n $m link set lo up; ip -n $m link set eth0 up
  done
  setsid ip netns exec shop python3 -m http.server 8080 --bind "$1" \
    --directory $D/web </dev/null >$D/web.log 2>&1 &
  echo $! >$D/pid; sleep 1
}

nft_shop() { ip netns exec shop nft add "$@"; }

case "${1:-} ${2:-}" in
  "dung ") dung 0.0.0.0 ;;
  "loi 1") dung 127.0.0.1 ;;
  "loi 2") dung 0.0.0.0
    nft_shop table inet chan
    nft_shop chain inet chan vao '{ type filter hook input priority 0; }'
    nft_shop rule inet chan vao tcp dport 8080 drop ;;
  "loi 3") dung 0.0.0.0
    ip -n khach addr flush dev eth0
    ip -n khach addr add 10.20.1.10/28 dev eth0 ;;
  "loi 4") dung 0.0.0.0
    sed -i 's/1.25/1.52/' /etc/netns/khach/hosts ;;
  "don ") don ;;
  *) echo "Cách dùng: sudo bash mang-lab.sh dung | loi 1 | don"; exit 1 ;;
esac
echo "Xong: $*"
```

#### Bước 2. Dựng hai máy và đặt hai lệnh tắt

Hai hàm này giúp bạn "ngồi vào" từng máy. Mở cửa sổ mới thì phải gõ lại hai dòng đó.

```bash
sudo bash mang-lab.sh dung
khach() { sudo ip netns exec khach "$@"; }
shop() { sudo ip netns exec shop "$@"; }
```

#### Bước 3. Xem lúc khỏe mạnh trông thế nào

Nhớ kỹ kết quả lúc này, lát nữa bạn sẽ so với nó.

```bash
khach ip -br addr
shop ip -br addr
khach ip route
shop ss -tln
khach nc -zv -w 5 shop.example.com 8080
khach curl -m 5 http://shop.example.com:8080/
```

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0@if2         UP             10.20.1.10/24 fe80::3c91:a8ff:fe3c:722a/64
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0@if2         UP             10.20.1.25/24 fe80::452:32ff:fe58:79f1/64
10.20.1.0/24 dev eth0 proto kernel scope link src 10.20.1.10
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 0      5            0.0.0.0:8080      0.0.0.0:*
Connection to shop.example.com (10.20.1.25) 8080 port [tcp/http-alt] succeeded!
shop-api: OK
```

Phần sau `eth0@` và địa chỉ `fe80::` trên máy bạn sẽ khác. Trên Rocky Linux, `nc` viết là `Ncat: Connected to 10.20.1.25:8080.`

#### Bước 4. Gây lỗi 1 và tìm

Lệnh thứ hai là triệu chứng khách báo cho bạn. Từ đó tự chọn lệnh để tìm nguyên nhân. Bí thì mở cây quyết định ở [Bài 10, mục 3](../notes/10-linux-networking-troubleshooting.md#3-tìm-lỗi-theo-từng-lớp).

```bash
sudo bash mang-lab.sh loi 1
khach nc -zv -w 5 shop.example.com 8080
```

Các lệnh hay dùng:

| Muốn xem | Lệnh |
|---|---|
| IP và bảng định tuyến của khách | `khach ip -br addr`, `khach ip route` |
| Tên đổi ra IP nào | `khach getent hosts shop.example.com` |
| Máy kế bên có trả lời ARP không | `khach ip neigh` |
| shop-api chờ ở đâu | `shop ss -tln` |
| Tường lửa trên máy shop | `shop nft list ruleset` |
| Gói có tới máy shop không | `shop tcpdump -nni eth0 -c 3 tcp port 8080` |

#### Bước 5. Làm tiếp lỗi 2, 3, 4

Chạy lại hai lệnh trên, đổi số 1 thành 2, 3 rồi 4. Mỗi lần gây lỗi, hai máy được dựng lại từ đầu nên lỗi trước không ảnh hưởng lỗi sau. Điền bảng trước khi xem bài mẫu.

| Lỗi | nc báo gì | Lệnh chứng minh | Nguyên nhân |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |

#### Bước 6. Tự tay sửa ít nhất hai lỗi

Sửa trong máy khach hoặc shop bằng lệnh `ip`, `nft`, hoặc sửa file. Xong thì lệnh này phải in ra `shop-api: OK`:

```bash
khach curl -m 5 http://shop.example.com:8080/
```

<details>
<summary>Bài mẫu Lab 2, tự tìm xong hãy mở</summary>

| Lỗi | nc báo gì | Lệnh chứng minh | Nguyên nhân |
|---|---|---|---|
| 1 | `Connection refused`, ngay lập tức | `shop ss -tln` cho thấy `127.0.0.1:8080` | Dịch vụ chỉ chờ ở card lo của máy shop. |
| 2 | `timed out`, sau 5 giây (Rocky: `TIMEOUT`) | `shop tcpdump` chỉ thấy `[S]`. `shop nft list ruleset` có drop | Tường lửa trên máy shop lặng lẽ bỏ gói đã tới nơi. |
| 3 | `Network is unreachable`, ngay lập tức | `khach ip -br addr` cho thấy `/28` | /28 chỉ tới .15, nên .25 bị coi là mạng khác, mà lại không có gateway. |
| 4 | `No route to host`, sau khoảng 3 giây | `khach getent hosts` ra .52. `khach ip neigh` ghi FAILED | File hosts trỏ nhầm IP, không máy nào trả lời ARP. |

**Sửa lỗi 1.** Dừng bản cũ, rồi chạy lại cho mọi card. Lệnh thứ hai chiếm luôn cửa sổ này, muốn thử thì mở cửa sổ khác.

```bash
sudo pkill -f "http.server 8080"
shop python3 -m http.server 8080 \
  -d /run/mang-lab/web
```

**Sửa lỗi 2.** Gỡ bảng luật vừa thêm.

```bash
shop nft delete table inet chan
```

**Sửa lỗi 3.** Đặt lại IP với đúng prefix.

```bash
khach ip addr flush dev eth0
khach ip addr add 10.20.1.10/24 \
  dev eth0
```

**Sửa lỗi 4.** Trỏ tên về đúng IP.

```bash
sudo sed -i 's/1.52/1.25/' \
  /etc/netns/khach/hosts
```

Lỗi 3 báo ngay vì kernel không tìm được đường nào để gửi, chưa cần hỏi ai. Lỗi 4 phải chờ vì máy khách hỏi ARP vài lần, không ai trả lời mới bỏ cuộc.

</details>

### Tự kiểm tra Lab 2

- [ ] Bảng bốn lỗi đã điền đủ, và bốn câu báo lỗi khác nhau.
- [ ] Với lỗi timed out, đã dùng tcpdump để biết gói có tới máy shop hay không.
- [ ] Đã sửa ít nhất hai lỗi mà không chạy lại `dung`.
- [ ] Giải thích được vì sao lỗi 3 báo ngay lập tức, còn lỗi 4 phải chờ vài giây.

### Dọn dẹp Lab 2

```bash
sudo bash mang-lab.sh don
ip netns list
```

Lệnh thứ hai không in ra `khach` và `shop` nữa là đã sạch.

## Lab 3. Siết một server mà không tự khóa mình

**Mục tiêu:** `lab01` chỉ nhận SSH key, chỉ mở port 22 và 443, và trả lời bằng TLS. Suốt quá trình, bạn luôn có đường quay lại.

### Chuẩn bị đường lui, làm trước tiên

- [ ] Đã chụp snapshot tên `truoc-lab3`.
- [ ] Đang mở sẵn **cửa sổ của máy ảo** và đăng nhập được ở đó. Nó không đi qua SSH, nên là lối vào cuối cùng.
- [ ] Đang có một cửa sổ SSH vào `lab01`. Giữ nguyên nó tới hết lab.

> [!NOTE]
> Dùng **NAT và port forwarding** thì mọi lệnh `ssh` viết là `ssh -p 2222 an@127.0.0.1`. Dùng **Multipass** thì user là `ubuntu` và key đã có từ lab trước, bỏ qua bước 1. `multipass shell` cũng đi qua SSH, nên với bạn snapshot là đường lui chính.

#### Bước 1. Đăng nhập bằng key

Làm trên **máy thật**. Đã có key từ trước thì bỏ qua dòng đầu.

macOS, Linux:

```bash
ssh-keygen -t ed25519
ssh-copy-id an@192.168.1.25
```

Windows, PowerShell:

```powershell
ssh-keygen -t ed25519
$k = Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
$k | ssh an@192.168.1.25 "mkdir -p .ssh; cat >> .ssh/authorized_keys"
```

Rồi thử vào mà cấm dùng mật khẩu. Không vào được thì **dừng lại**, sửa cho xong mới làm tiếp.

```bash
ssh -o PasswordAuthentication=no an@192.168.1.25
```

#### Bước 2. Tắt mật khẩu và tắt root

Làm trong cửa sổ SSH của `lab01`. `$USER` tự thành tên bạn đang đăng nhập, khỏi lo gõ sai.

```bash
sudo tee /etc/ssh/sshd_config.d/00-siet-ssh.conf >/dev/null <<EOF
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
AllowUsers $USER
EOF
sudo sshd -t
sudo sshd -T | grep -Ei "rootlogin|passworda|kbdinter"
```

Lệnh cuối phải in ra ba dòng, đều là `no`:

```text
permitrootlogin no
passwordauthentication no
kbdinteractiveauthentication no
```

Dòng nào còn `yes` thì chưa được áp dụng, đừng đi tiếp. Đúng rồi thì reload, chọn dòng theo distro:

```bash
sudo systemctl reload ssh     # Ubuntu
```

```bash
sudo systemctl reload sshd    # Rocky Linux
```

#### Bước 3. Kiểm tra từ cửa sổ thứ hai

Trên máy thật, lệnh này phải vào được. Vào rồi thì gõ `exit`.

```bash
ssh an@192.168.1.25
```

Còn lệnh này phải bị từ chối, vì nó cố tình không dùng key:

```bash
ssh -o PubkeyAuthentication=no an@192.168.1.25
```

```text
an@192.168.1.25: Permission denied (publickey).
```

Trong ngoặc có thể có thêm tên khác, miễn là không có `password`.

#### Bước 4. Bật tường lửa, có hẹn giờ tự tắt

Dòng `systemd-run` hẹn: năm phút nữa (có thể trễ thêm tới một phút) tự tắt tường lửa. Lỡ khóa mình thì chỉ cần ngồi chờ.

Ubuntu:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 443/tcp
sudo systemd-run --on-active=300 --unit=cuu-ho ufw disable
sudo ufw --force enable
sudo ufw status verbose
```

Rocky Linux:

```bash
sudo systemd-run --on-active=300 --unit=cuu-ho systemctl stop firewalld
sudo systemctl enable --now firewalld
sudo firewall-cmd --permanent --add-service=ssh --add-service=https
sudo firewall-cmd --permanent --remove-service=cockpit
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

Rocky Linux mở sẵn dịch vụ `cockpit` (trang quản trị ở port 9090). Lab này không dùng nên gỡ đi cho gọn.

Mở một cửa sổ SSH **mới**. Vào được thì hủy hẹn giờ. Quên bước này là năm phút sau tường lửa tự tắt.

```bash
sudo systemctl stop cuu-ho.timer
```

#### Bước 5. Dựng nginx với chứng chỉ tự ký

```bash
sudo apt install -y nginx            # Ubuntu
```

```bash
sudo dnf install -y nginx openssl    # Rocky Linux
```

Tạo key và chứng chỉ dùng trong 30 ngày, ghi đúng tên miền vào mục `subjectAltName`:

```bash
sudo openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 \
  -noenc -days 30 -subj "/CN=shop.example.com" \
  -addext "subjectAltName=DNS:shop.example.com" \
  -keyout /etc/nginx/shop.key -out /etc/nginx/shop.crt
```

Tạo file cấu hình. Đường dẫn này dùng được cho cả hai distro.

```bash
sudo tee /etc/nginx/conf.d/shop-tls.conf >/dev/null <<'EOF'
server {
    listen 443 ssl;
    server_name shop.example.com;
    ssl_certificate     /etc/nginx/shop.crt;
    ssl_certificate_key /etc/nginx/shop.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    location / {
        default_type text/plain;
        return 200 "shop-api: TLS OK\n";
    }
}
EOF
```

Kiểm tra cú pháp rồi mới áp dụng:

```bash
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl reload nginx
```

#### Bước 6. Kiểm tra TLS

Ba lệnh, ba kết quả. Tự đoán trước khi chạy.

```bash
# Lệnh 1
curl https://shop.example.com/ --resolve shop.example.com:443:127.0.0.1
# Lệnh 2
curl --cacert /etc/nginx/shop.crt https://shop.example.com/ \
  --resolve shop.example.com:443:127.0.0.1
# Lệnh 3
curl --cacert /etc/nginx/shop.crt https://localhost/
```

| Lệnh | Kết quả đúng | Vì sao |
|---|---|---|
| 1 | Lỗi 60, self-signed certificate | Không ai bảo chứng cho chứng chỉ này |
| 2 | `shop-api: TLS OK` | Bạn nói rõ là tin đúng chứng chỉ này |
| 3 | Lỗi 60, tên không khớp | Chứng chỉ không ghi tên localhost |

Xem kỹ bên trong chứng chỉ, và phiên TLS đang dùng bản nào:

```bash
openssl x509 -in /etc/nginx/shop.crt -noout -subject -dates \
  -ext subjectAltName
openssl s_client -connect 127.0.0.1:443 -servername shop.example.com \
  -brief </dev/null
```

Kết quả của lệnh đầu, ngày tháng trên máy bạn sẽ khác:

```text
subject=CN=shop.example.com
notBefore=Dec 25 04:21:07 2026 GMT
notAfter=Jan 24 04:21:07 2027 GMT
X509v3 Subject Alternative Name:
    DNS:shop.example.com
```

Ở kết quả của lệnh sau, hãy tìm hai dòng này:

```text
Protocol version: TLSv1.3
Verification error: self-signed certificate
```

#### Bước 7. Nhìn lại máy từ hai phía

Trên `lab01`, liệt kê mọi cửa đang mở:

```bash
sudo ss -tlnp
```

Trên máy thật, thử port 443 và port 80. Dùng NAT thì bỏ qua hai lệnh này.

```bash
curl -vk -m 5 https://192.168.1.25/
curl -v -m 5 http://192.168.1.25/
```

nginx chờ ở cả 80 và 443, nhưng tường lửa chỉ mở 443. Vì vậy lệnh sau hỏng: Ubuntu im lặng rồi timed out, Rocky từ chối ngay.

> [!NOTE]
> Tùy chọn `-k` bỏ qua việc kiểm tra chứng chỉ, dùng ở đây vì ta gọi bằng IP tới một chứng chỉ tự ký. Đừng để nó trong script chạy thật.

### Tự kiểm tra Lab 3

- [ ] Vào được bằng key. Thử bằng mật khẩu thì bị từ chối.
- [ ] `systemctl list-timers` không còn `cuu-ho`, và tường lửa vẫn đang bật.
- [ ] Port 443 vào được từ máy khác, port 80 thì không.
- [ ] Nói được vì sao lệnh 1 ở bước 6 báo lỗi dù đường truyền vẫn được mã hóa.

### Dọn dẹp Lab 3

Nên giữ lại phần SSH và tường lửa. Chỉ gỡ web thử nghiệm. Muốn quay về hẳn thì khôi phục snapshot `truoc-lab3`.

```bash
sudo systemctl disable --now nginx
sudo rm /etc/nginx/conf.d/shop-tls.conf
sudo rm /etc/nginx/shop.key /etc/nginx/shop.crt
```

### Nếu bị vướng

| Bạn thấy | Thử cách này |
|---|---|
| Cannot open network namespace | Hai máy chưa được dựng, hoặc `lab01` vừa khởi động lại. Chạy lại `sudo bash mang-lab.sh dung`. |
| `khach: command not found` | Hai lệnh tắt chỉ sống trong một cửa sổ. Gõ lại hai dòng `khach()` và `shop()` ở bước 2 của Lab 2. |
| tcpdump đứng im, không in gì | Nó chỉ in khi có gói. Để nó chạy ở một cửa sổ, sang cửa sổ khác gọi `nc`. Vẫn im lặng thì gói chưa tới máy đó. |
| SSH bằng key báo `Permission denied` | Trong cửa sổ máy ảo, chạy `chmod 700 ~/.ssh` và `chmod 600 ~/.ssh/authorized_keys`. Xem file này có đúng dòng trong `id_ed25519.pub` không. |
| `sshd -T` vẫn in ra `yes` | Có file khác được đọc trước. Tìm bằng `sudo grep -ri passworda /etc/ssh/`, rồi đổi tên file của bạn cho đứng đầu. |
| Đã lỡ tự khóa mình | Vào từ cửa sổ máy ảo. Xóa `00-siet-ssh.conf` rồi reload SSH, hoặc `sudo ufw disable`, `sudo systemctl stop firewalld`. Không được nữa thì khôi phục snapshot. |
| systemd-run báo unit `cuu-ho` đã tồn tại | Hẹn giờ cũ còn chạy. `sudo systemctl stop cuu-ho.timer`, rồi hẹn lại. |
| nginx báo `bind() to 0.0.0.0:443 failed` | Chương trình khác đang giữ port. `sudo ss -tlnp` cho biết tên nó. |

## Quiz nhanh

Mỗi câu có một đáp án đúng. Câu 1 đến 5 thuộc Bài 09, câu 6 đến 10 thuộc Bài 10, câu 11 đến 15 thuộc Bài 11. Tự trả lời rồi hãy mở đáp án.

### Câu 1

Laptop `192.168.1.10/24` gửi request tới `203.0.113.10`. Frame vừa rời laptop mang MAC đích của ai?

- **A.** Của server 203.0.113.10
- **B.** Của router 192.168.1.1
- **C.** Của switch trong nhà
- **D.** Không có, vì đích ở mạng khác

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** MAC chỉ dùng để tới thiết bị kế bên. Đích ở mạng khác nên thiết bị kế bên là gateway. IP đích trong gói thì vẫn là 203.0.113.10. ([Bài 09 trang 7](../slides/09-networking-fundamentals.pdf))

</details>

### Câu 2

Máy ảo mới bật lên, `ip -br addr` cho thấy card có IP `169.254.8.3`. Bạn nghĩ tới điều gì trước?

- **A.** Nhà mạng cấp cho máy một IP public
- **B.** Máy đang nằm sau NAT của nhà mạng
- **C.** Tường lửa trên máy đang chặn hết
- **D.** Máy không xin được IP từ DHCP

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Dải 169.254.0.0/16 là IP máy tự gán khi hỏi DHCP mà không ai trả lời. Hãy xem lại chế độ mạng của máy ảo, dây hoặc card. ([Bài 09 trang 11](../slides/09-networking-fundamentals.pdf))

</details>

### Câu 3

Máy `10.20.5.200/27` thuộc mạng nào?

- **A.** 10.20.5.192/27
- **B.** 10.20.5.200/27
- **C.** 10.20.5.128/27
- **D.** 10.20.5.0/27

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** /27 còn 5 bit cho máy, mỗi khối 32 địa chỉ: 0, 32, 64... 192, 224. Số 200 nằm trong khối bắt đầu từ 192. ([Bài 09 trang 20](../slides/09-networking-fundamentals.pdf))

</details>

### Câu 4

Văn phòng dùng `10.0.0.0/16` và sắp nối VPN tới một hệ thống **chưa dựng**. Bản thiết kế hệ thống mới cũng ghi `10.0.0.0/16`. Nên làm gì?

- **A.** Cứ dựng, VPN sẽ tự đổi địa chỉ cho hai bên
- **B.** Thêm default gateway trỏ sang phía bên kia
- **C.** Chọn dải khác cho hệ thống mới ngay bây giờ
- **D.** Đổi sang /24, vì prefix khác thì không trùng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Trùng dải thì máy tưởng đích ở cùng mạng, gói không bao giờ đi vào VPN. Đổi trước khi dựng thì chỉ sửa bản vẽ. Đổi /24 vẫn nằm trong /16 nên vẫn trùng. ([Bài 09 trang 23](../slides/09-networking-fundamentals.pdf))

</details>

### Câu 5

Bạn dựng một DNS server, mở `53/tcp` trên tường lửa. Máy khác hỏi tên thì phần lớn bị timed out. Thiếu gì?

- **A.** Mở thêm port 443
- **B.** Mở thêm `53/udp`
- **C.** Mở thêm ICMP để ping được
- **D.** Đổi DNS server sang IP public

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Phần lớn câu hỏi DNS đi bằng UDP. Luật tường lửa phân biệt TCP với UDP, nên cùng số 53 vẫn phải mở cả hai. ([Bài 09 trang 16](../slides/09-networking-fundamentals.pdf))

</details>

### Câu 6

Trên server, `curl http://127.0.0.1:8080` chạy tốt. Từ laptop gọi vào IP của server, port 8080, thì báo **Connection refused** ngay. Khả năng cao nhất là gì?

- **A.** Router ở giữa đang bỏ gói
- **B.** DNS trả về sai địa chỉ IP
- **C.** Ứng dụng đã tắt từ lúc nào
- **D.** Ứng dụng chỉ chờ ở 127.0.0.1

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Refused là gói đã tới máy. Gọi từ trong thì được, vậy ứng dụng sống nhưng chỉ chờ ở card lo. Lệnh `ss -tlnp` sẽ xác nhận. ([Bài 10 trang 26](../slides/10-linux-networking-troubleshooting.pdf))

</details>

### Câu 7

Bạn đang SSH vào một server Ubuntu ở xa và cần đổi IP tĩnh của nó. Cách nào an toàn nhất?

- **A.** `sudo netplan try`, rồi thử SSH từ cửa sổ thứ hai
- **B.** `sudo netplan apply`, rồi khởi động lại cho chắc
- **C.** `sudo ip addr add`, vì lệnh này không bao giờ mất SSH
- **D.** Sửa `/etc/network/interfaces` rồi khởi động lại

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** netplan try tự quay về cấu hình cũ nếu bạn không xác nhận kịp. Thử từ cửa sổ thứ hai để chắc rằng kết nối mới vào được, vì cửa sổ cũ có thể vẫn sống. ([Bài 10 trang 12](../slides/10-linux-networking-troubleshooting.pdf))

</details>

### Câu 8

Laptop gọi port 8080 của server thì timed out. Chạy tcpdump **trên server**, bạn thấy `[S]` từ laptop lặp lại nhiều lần, không có `[S.]` nào. Kết luận nào hợp lý nhất?

- **A.** Security group ở ngoài server chặn gói
- **B.** Laptop gọi nhầm IP của máy khác
- **C.** Tường lửa trên chính server đang bỏ gói
- **D.** Ứng dụng nhận kết nối rồi xử lý chậm

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Thấy [S] tức là gói đã tới server, nên không phải lỗi ở giữa đường. Server im lặng, không gửi [S.] cũng không gửi [R], là dấu hiệu của luật drop trên máy. ([Bài 10 trang 27](../slides/10-linux-networking-troubleshooting.pdf))

</details>

### Câu 9

`dig +short shop.example.com` ra IP mới, nhưng `curl` trên cùng máy vẫn vào server cũ. Xem chỗ nào trước?

- **A.** Bảng định tuyến của máy
- **B.** Dòng cũ còn sót trong `/etc/hosts`
- **C.** Chứng chỉ TLS của server cũ
- **D.** TTL của bản ghi trên DNS server

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** curl tra /etc/hosts trước rồi mới hỏi DNS, còn dig bỏ qua file đó. Hai lệnh cho hai kết quả là gợi ý rõ nhất. `getent hosts` sẽ xác nhận. ([Bài 10 trang 8](../slides/10-linux-networking-troubleshooting.pdf))

</details>

### Câu 10

Kết quả `mtr` cho thấy trạm số 3 mất 70% gói, còn trạm 4, trạm 5 và server đích mất 0%. Nên hiểu thế nào?

- **A.** Không sao, trạm 3 chỉ ít trả lời mtr
- **B.** Trạm 3 hỏng, cần báo nhà mạng ngay
- **C.** Server đích sắp mất kết nối
- **D.** 70% request của khách đang bị rơi

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Trạm 3 rơi gói thật thì mọi trạm sau nó cũng phải mất theo. ([Bài 10 trang 21](../slides/10-linux-networking-troubleshooting.pdf))

</details>

### Câu 11

Máy cloud có sẵn `50-cloud-init.conf` ghi `PasswordAuthentication yes`. Bạn tạo `99-siet-ssh.conf` ghi `no`, rồi reload. Kết quả?

- **A.** Mật khẩu bị tắt, vì file 99 đọc sau cùng
- **B.** sshd báo lỗi vì hai file trái nhau
- **C.** Mật khẩu vẫn bật, vì sshd lấy giá trị gặp trước
- **D.** Mật khẩu chỉ bị tắt với user root

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Với sshd, giá trị gặp đầu tiên thắng, ngược với netplan. Vì vậy đặt tên file bắt đầu bằng 00, rồi dùng `sshd -T` để xem giá trị thật sự có hiệu lực. ([Bài 11 trang 9](../slides/11-linux-and-network-security.pdf))

</details>

### Câu 12

Bạn SSH vào một server Ubuntu mới, ufw đang tắt. Trước khi gõ `sudo ufw enable`, việc nào bắt buộc phải làm?

- **A.** Mở port 443 cho khách vào web
- **B.** Gỡ nftables để hai bên khỏi đụng nhau
- **C.** Khởi động lại máy để xóa luật cũ
- **D.** Cho phép SSH bằng `sudo ufw allow OpenSSH`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Bật ufw là chặn mọi kết nối mới đi vào, kể cả SSH. Phiên đang mở có thể vẫn sống, nên bạn chỉ phát hiện ra ở lần đăng nhập sau. ([Bài 11 trang 13](../slides/11-linux-and-network-security.pdf))

</details>

### Câu 13

Bạn xem lại thiết kế bảng `users` của shop-api. Cách lưu mật khẩu nào nên duyệt?

- **A.** Mã hóa AES-256, khóa để trong biến môi trường
- **B.** Argon2id, mỗi người một salt ngẫu nhiên
- **C.** SHA-256 cộng một salt chung cho cả bảng
- **D.** Base64 rồi mới ghi vào database

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Argon2id cố tình chậm và tốn RAM nên dò rất đắt. AES thì lộ khóa là lộ hết, SHA-256 quá nhanh, còn Base64 không phải là bảo vệ. ([Bài 11 trang 17](../slides/11-linux-and-network-security.pdf))

</details>

### Câu 14

Trên Rocky Linux, nginx đứng trước shop-api và báo **502**. Gọi thẳng `curl 127.0.0.1:8080` thì chạy. `ausearch` ghi nginx bị từ chối `name_connect`. Sửa thế nào cho đúng?

- **A.** Đặt `SELINUX=disabled` rồi khởi động lại
- **B.** Cho file cấu hình nginx quyền 777
- **C.** Mở port 8080 trên firewalld cho mọi nơi
- **D.** Bật `httpd_can_network_connect` bằng setsebool

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** SELinux mặc định không cho nginx tự gọi ra mạng. Bật một công tắc là đủ. ([Bài 11 trang 23](../slides/11-linux-and-network-security.pdf))

</details>

### Câu 15

Server chạy CPU 100% suốt đêm vì một chương trình lạ trong `/tmp`. Việc đầu tiên nên làm là gì?

- **A.** Cô lập máy khỏi mạng, chưa tắt máy
- **B.** Khởi động lại máy cho chương trình đó dừng
- **C.** Xóa file lạ rồi theo dõi thêm vài hôm
- **D.** Đăng nhập từ máy đó sang các máy khác để kiểm tra

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Kẻ xấu mất đường điều khiển, mà dấu vết trong RAM vẫn còn. ([Bài 11 trang 28](../slides/11-linux-and-network-security.pdf))

</details>

**Bạn đang ở đâu?** Từ 12 câu: bạn đã xong Module 2, sẵn sàng lên cloud. 8 đến 11: đọc lướt lại các trang ghi cạnh câu sai. Dưới 8: làm lại Lab 2, lần này che bảng bài mẫu.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
