# Bài 10: Mạng trên Linux và cách tìm lỗi

> Xem bản trình chiếu có sơ đồ đầy đủ: [10-linux-networking-troubleshooting.pdf](../slides/10-linux-networking-troubleshooting.pdf) | Thực hành: [Lab & Quiz](../labs/09-11-networking-security-lab-quiz.md) | [Mục lục Module 2](../README.md)

Xem và sửa cấu hình mạng mà không tự khóa mình ngoài cửa, rồi lần ra lỗi theo từng lớp thay vì đoán.

Các ví dụ dùng máy `lab01` (`192.168.1.25`, card `enp0s3`), laptop `192.168.1.10`, router `192.168.1.1`. Tên card và IP trên máy bạn sẽ khác, nhớ thay cho đúng.

## 1. Máy đang nối mạng thế nào

*Slide trang 3 đến 8*

### Mỗi câu hỏi có một lệnh trả lời

| Bạn muốn biết | Lệnh dùng hôm nay | Lệnh cũ trong tài liệu cũ |
|---|---|---|
| Máy có IP nào? | `ip -br addr` | `ifconfig` |
| Gói đi ra bằng đường nào? | `ip route` | `route -n`, `netstat -rn` |
| Hàng xóm nào đã trả lời ARP? | `ip neigh` | `arp -a` |
| Ai đang chờ ở port nào? | `sudo ss -tlnp` | `netstat -tlnp` |
| Đang dùng DNS nào? | `resolvectl status` (Ubuntu) | `cat /etc/resolv.conf` |
| Máy tên gì? | `hostnamectl` | `hostname` |
| Bật, tắt một card | `sudo ip link set enp0s3 up` | `ifup`, `ifdown` |

Bộ lệnh cũ nằm trong gói `net-tools`, bản cài mới không có sẵn.

### Đọc `ip addr`

```text
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    link/ether 52:54:00:aa:00:25 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.25/24 brd 192.168.1.255 scope global dynamic enp0s3
       valid_lft 85800sec preferred_lft 85800sec
    inet6 fe80::5054:ff:feaa:25/64 scope link
```

- **LOWER_UP:** có tín hiệu. Thấy `NO-CARRIER` là cáp rút hoặc card ảo chưa nối.
- **link/ether:** địa chỉ MAC của card.
- **inet:** IP kèm prefix. Sai prefix là máy hiểu nhầm ai cùng mạng với mình.
- **dynamic:** IP do DHCP cho, có hạn. Đặt tĩnh thì không có chữ này.

Ngoài card thật, bạn sẽ gặp `lo` (chính máy này), `docker0` và `veth...` (Docker tạo), `wg0` (thường là VPN WireGuard).

### Bảng định tuyến: dải hẹp nhất thắng

Một địa chỉ có thể khớp nhiều dòng. Kernel chọn dòng có prefix dài nhất, tức dải hẹp nhất. Đừng tự đoán, hãy hỏi kernel:

```bash
ip route get 10.20.16.15
```

```text
10.20.16.15 via 192.168.1.3 dev enp0s3 src 192.168.1.25
```

> [!TIP]
> Bật VPN xong thì mất mạng? Thường là VPN thêm một route trùng với mạng nội bộ của bạn. So `ip route` trước và sau khi bật.

### Xem port thì nhìn cả địa chỉ đang chờ

```bash
sudo ss -tlnp
```

```text
LISTEN  0.0.0.0:80       users:(("nginx",pid=812))
LISTEN  127.0.0.1:8080   users:(("python3",pid=934))
LISTEN  [::]:22          users:(("sshd",pid=701))
```

`-t` là TCP, `-l` là đang chờ, `-n` in số, `-p` in tên chương trình. UDP thì đổi `-t` thành `-u`. Ở đây nginx chờ ở mọi card, còn cái ở `127.0.0.1:8080` thì chỉ chính máy này gọi được. `[::]` là mọi địa chỉ IPv6, thường nhận luôn IPv4.

### Tên máy được tra ở `/etc/hosts` trước, DNS sau

```bash
getent hosts shop.example.com
resolvectl status
sudo resolvectl flush-caches
```

`getent` hỏi đúng cách ứng dụng hỏi: xem `/etc/hosts` trước, rồi mới tới DNS. Lệnh `dig` thì bỏ qua `/etc/hosts`, nên hai lệnh có thể cho hai kết quả khác nhau. Hai lệnh `resolvectl` dành cho Ubuntu.

Trên Ubuntu, đừng sửa tay `/etc/resolv.conf`. Nó được tạo tự động và sẽ bị ghi đè. Đổi tên máy thì dùng `sudo hostnamectl set-hostname lab01`.

## 2. Đặt IP tĩnh mà vẫn vào được máy

*Slide trang 9 đến 14*

### Lệnh `ip` chỉ đổi tạm

| | Lệnh `ip` | File cấu hình |
|---|---|---|
| Có tác dụng | Ngay lập tức | Khi áp dụng, và mỗi lần khởi động |
| Khởi động lại thì | Mất | Còn |
| Dùng khi | Thử nhanh, chữa cháy, làm lab | Muốn giữ lâu dài |
| Nằm ở đâu | RAM của kernel | Ubuntu: `/etc/netplan/`. Rocky: `/etc/NetworkManager/system-connections/` |

> [!WARNING]
> Tài liệu cũ chỉ bạn sửa `/etc/network/interfaces` hoặc file `ifcfg-eth0`. Ubuntu Server hiện nay dùng netplan, còn Rocky Linux 10 bỏ qua hẳn file `ifcfg`.

### Ubuntu: netplan

Tạo file `/etc/netplan/99-ip-tinh.yaml`. Đổi tên card và IP cho đúng máy bạn. YAML chỉ nhận dấu cách, không nhận tab.

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.1.25/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [192.168.1.1, 1.1.1.1]
```

- Chọn IP nằm **ngoài** vùng router đang cấp tự động, để không bị trùng.
- Gateway viết theo kiểu `routes`, vì `gateway4` đã cũ.
- Netplan gộp mọi file trong thư mục theo thứ tự tên. File 99 đọc sau nên đè lên file có sẵn, không phải sửa file do cloud-init tạo.

Khóa quyền đọc và kiểm tra cú pháp:

```bash
sudo chmod 600 /etc/netplan/99-ip-tinh.yaml
sudo netplan get
```

Rồi áp dụng thử:

```bash
sudo netplan try
```

Bạn có 120 giây. Mở một cửa sổ SSH **thứ hai** tới IP mới. Vào được thì quay lại cửa sổ cũ nhấn Enter. Không vào được thì đừng làm gì, hết giờ mạng tự quay về như cũ.

> [!WARNING]
> Đừng chạy `netplan generate` hay `netplan apply` trước `netplan try`. Hai lệnh đó ghi đè bản cũ, nên hết giờ cũng không còn gì để quay về. Và khi `netplan try` quay lại, file YAML sai vẫn nằm đó, sẽ có tác dụng ở lần khởi động sau. Nhớ sửa hoặc xóa.

### Rocky Linux: nmcli

Xem tên hồ sơ (có thể khác tên card), rồi ghi cấu hình vào hồ sơ. Lúc này mạng chưa đổi gì:

```bash
nmcli -f NAME,DEVICE con show
sudo nmcli con mod enp0s3 \
  ipv4.method manual \
  ipv4.addresses 192.168.1.25/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "192.168.1.1 1.1.1.1"
```

Trước khi áp dụng, hẹn giờ quay về DHCP sau ba phút (có thể trễ thêm tới một phút), phòng khi mất kết nối:

```bash
sudo systemd-run --on-active=180 --unit=cuu-mang sh -c \
  'nmcli con mod enp0s3 ipv4.method auto ipv4.addresses "" ipv4.gateway "" && nmcli con up enp0s3'
```

Áp dụng:

```bash
sudo nmcli con up enp0s3
```

SSH lại bằng IP mới. Vào được thì hủy hẹn:

```bash
sudo systemctl stop cuu-mang.timer
```

Cách hẹn giờ này dùng được cho mọi việc dễ mất SSH, kể cả bật tường lửa.

### Thêm route

Mạng `10.20.0.0/16` nằm sau máy `192.168.1.3`. Thêm tạm, dùng cho cả hai distro:

```bash
sudo ip route add 10.20.0.0/16 via 192.168.1.3
```

Giữ lâu dài thì thêm một cặp `to`, `via` vào `routes:` của netplan, hoặc trên Rocky Linux:

```bash
sudo nmcli con mod enp0s3 +ipv4.routes "10.20.0.0/16 192.168.1.3"
```

Máy `192.168.1.3` phải bật chuyển tiếp (`sudo sysctl -w net.ipv4.ip_forward=1`). Và **chiều về** cũng cần route. Quên chiều về là lỗi hay gặp nhất, triệu chứng là timed out.

## 3. Tìm lỗi theo từng lớp

*Slide trang 15 đến 18*

### Câu báo lỗi cho biết gói tin đi tới đâu

| Bạn thấy | Chuyện đã xảy ra | Xem gì trước |
|---|---|---|
| **Connection refused**, báo ngay | Tới được máy, nhưng port đó không ai chờ | Dịch vụ có chạy không, chờ ở địa chỉ nào |
| **timed out**, im lặng rất lâu | Gói đi mà không có gì quay về | Tường lửa, security group, sai IP |
| **No route to host** | Máy kế bên không trả lời ARP, hoặc bị từ chối | Máy đích có bật, có đúng mạng không |
| **Could not resolve host** | Không đổi được tên ra IP | DNS, `/etc/hosts`, gõ sai tên |
| **Network is unreachable** | Không có dòng định tuyến nào để gửi | IP, prefix, dòng `default` |

Luật tường lửa kiểu **reject** trả lời "không" ngay, nên trông giống refused hoặc No route to host. Kiểu **drop** thì im lặng, thành timed out.

### Cách 1: đi từ dưới lên

| Bước | Câu hỏi | Lệnh | Ổn thì thấy |
|---|---|---|---|
| 1 | Card có bật không? | `ip -br link` | `UP` |
| 2 | Có IP và gateway chưa? | `ip -br addr` và `ip route` | Đúng dải, có dòng `default` |
| 3 | Tới được gateway không? | `ping -c 3 192.168.1.1` | 0% packet loss |
| 4 | Ra được Internet không? | `ping -c 3 1.1.1.1` | Có trả lời |
| 5 | Tên đổi ra IP được không? | `getent hosts shop.example.com` | In ra một IP |
| 6 | Port có mở không? | `nc -zv shop.example.com 443` | succeeded, Connected |
| 7 | Ứng dụng trả lời gì? | `curl -v https://shop.example.com` | HTTP 200 |

Dừng ở bước đầu tiên không ổn, đó là chỗ cần sửa. Nhiều nơi chặn ping, nên bước 3, 4 không trả lời thì cứ thử tiếp bước 5, 6.

### Cách 2: đi từ câu báo lỗi

```mermaid
flowchart LR
  A["curl báo gì?"] --> B["Could not resolve"] --> B1["Hỏi thẳng DNS khác<br/>bằng dig @1.1.1.1"]
  A --> C["unreachable"] --> C1["ip route<br/>có default không?"]
  A --> D["refused"] --> D1["Trên server: ss -tlnp<br/>có port đó không?"]
  A --> E["timed out"] --> E1["Trên server: tcpdump<br/>có thấy SYN không?"]
  A --> F["HTTP 502, 500"] --> F1["Mạng đã thông<br/>đọc log ứng dụng"]
```

> [!TIP]
> Trước khi sửa, hỏi thêm một câu: **một máy bị hay mọi máy cùng bị?** Một máy thì xem máy đó. Mọi máy thì xem server hoặc đường mạng.

## 4. Đọc kết quả của từng công cụ

*Slide trang 19 đến 24*

Cài đủ bộ một lần:

```bash
# Ubuntu
sudo apt install -y mtr-tiny dnsutils netcat-openbsd tcpdump

# Rocky Linux
sudo dnf install -y mtr bind-utils nmap-ncat tcpdump
```

| Công cụ | Lệnh hay dùng | Nhìn vào đâu |
|---|---|---|
| `ping` | `ping -c 3 1.1.1.1` | Phần trăm mất gói trước, thời gian sau. `mdev` lớn là lúc nhanh lúc chậm |
| `mtr` | `mtr -rwn -c 50 shop.example.com` | Mất gói ở một trạm giữa mà đích vẫn 0% thì không sao. Mất từ một trạm cho tới hết mới đáng lo |
| `dig` | `dig +short shop.example.com @1.1.1.1` | So với kết quả khi không ghi `@1.1.1.1`. `NXDOMAIN` là không có tên đó |
| `nc` | `nc -zv -w 3 192.168.1.25 443` | Port mở, refused hay timed out |
| `curl` | `curl -v https://shop.example.com` | Bốn mốc: có IP (`resolved`), đang gọi (`Trying`), xong TLS (`SSL connection`), có câu trả lời (`HTTP/2 200`) |

Ping tới máy cùng LAN có dây thường dưới 1 ms, tới Singapore khoảng 30 đến 60 ms, tới Mỹ từ 200 ms trở lên. Ping không trả lời **chưa** có nghĩa là máy chết, vì nhiều nơi chặn ICMP.

> [!NOTE]
> Bản `curl` mới chỉ báo chung một câu `Could not connect to server` cho cả refused lẫn no route. Muốn biết rõ, thêm `-v` hoặc dùng `nc -zv`.

### Chậm ở đoạn nào?

```bash
curl -so /dev/null -w 'dns  %{time_namelookup}
tcp  %{time_connect}
tls  %{time_appconnect}
chờ  %{time_starttransfer}
hết  %{time_total}
' https://shop.example.com
```

```text
dns  0.012
tcp  0.043
tls  0.079
chờ  1.860
hết  1.871
```

Các số cộng dồn từ đầu. Ở đây xong TLS mới mất 0,079 giây, mà chờ câu trả lời tới 1,860 giây: mạng nhanh, `shop-api` chậm.

### tcpdump: khi hai bên cãi nhau, hãy xem gói tin

```bash
sudo tcpdump -nni any -c 20 'tcp port 8080 and host 192.168.1.10'
```

| Ký hiệu | `[S]` | `[S.]` | `[.]` | `[P.]` | `[F.]` | `[R]`, `[R.]` |
|---|---|---|---|---|---|---|
| Nghĩa là | Xin kết nối | Đồng ý | Đã nhận | Có dữ liệu | Kết thúc | Từ chối, cắt ngang |

Luôn đặt bộ lọc theo host và port. Thêm `-w loi.pcap` để ghi ra file rồi mở bằng Wireshark.

> [!WARNING]
> File bắt gói có thể chứa mật khẩu, cookie của khách. Chỉ bắt trên máy bạn được phép, xóa khi xong, đừng gửi vào nhóm chat.

## 5. Ba ca bệnh thật

*Slide trang 25 đến 28*

**Ca 1. Trên lab01 thì chạy, laptop gọi thì refused.** Refused ngay lập tức nghĩa là gói đã tới lab01. Lệnh `sudo ss -tlnp` cho thấy dịch vụ chờ ở `127.0.0.1:8080`. Sửa nhanh để thử: cho nó chờ ở `0.0.0.0:8080`. Cách nên làm khi chạy thật: giữ nguyên, đặt nginx ở trước nhận port 443. Lỗi này sẽ gặp lại y hệt trong container.

**Ca 2. Laptop gọi port 8080 thì chờ mãi rồi timed out.** Chạy tcpdump trên lab01: thấy `[S]` lặp lại mà không có `[S.]`, tức gói đã tới nhưng máy không trả lời. Tường lửa ufw đang bật và không có luật cho 8080. Tcpdump vẫn thấy gói bị chặn vì nó nghe ở card mạng, trước khi tường lửa xử lý gói đi vào. Còn nếu tcpdump im lặng thì chỗ chặn nằm ngoài máy. Cách sửa trên Ubuntu:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 8080 proto tcp
```

**Ca 3. Ping 1.1.1.1 được, nhưng apt không tải được gì.** Ping được IP tức là lớp dưới tốt. Báo `Temporary failure resolving` tức là hỏng ở DNS. Hỏi thẳng `dig +short ubuntu.com @1.1.1.1` thì ra, vậy chỉ DNS máy này đang dùng bị hỏng. `resolvectl dns` cho thấy nó trỏ tới một máy đã tắt. Chữa tạm bằng `sudo resolvectl dns enp0s3 1.1.1.1`, sửa hẳn bằng cách đổi `nameservers` trong netplan.

> [!NOTE]
> Biến thể khó hơn: kết nối được, trang nhỏ mở được, tải file lớn thì đứng. Hãy nghi MTU, hay gặp khi có VPN. Thử `ping -M do -s 1472` kèm IP đích, nếu báo message too long hoặc không trả lời thì giảm dần số đó.

## Những điều đáng nhớ

1. **Lệnh `ip` là tạm, file mới là thật.** Ubuntu dùng netplan, Rocky dùng nmcli.
2. **Đang SSH thì phải có đường lui.** `netplan try`, hoặc hẹn giờ bằng `systemd-run`.
3. **Đọc câu báo lỗi trước khi thử.** Refused, timed out, no route, resolve: bốn chỗ khác nhau.
4. **Không chắc gói tới chưa thì xem.** tcpdump ở phía server là người phân xử.

## Câu hỏi tự kiểm tra

1. `nc` báo refused, bạn chạy lệnh gì trên server?
2. Vì sao `dig` ra đúng IP mà `curl` vẫn vào sai máy?
3. Bạn vừa đặt IP bằng `sudo ip addr add`, sáng hôm sau máy khởi động lại và mất IP đó. Vì sao?

**Tiếp theo:** sang [Bài 11: Bảo mật Linux và bảo mật mạng](11-linux-and-network-security.md) để khóa cửa cẩn thận. Lab 2 trong [Lab & Quiz Bài 09-11](../labs/09-11-networking-security-lab-quiz.md) cho bạn tự gây lỗi rồi tự tìm.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
