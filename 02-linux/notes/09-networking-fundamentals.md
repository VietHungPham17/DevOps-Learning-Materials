# Bài 09: Nền tảng về mạng

> Xem bản trình chiếu có sơ đồ đầy đủ: [09-networking-fundamentals.pdf](../slides/09-networking-fundamentals.pdf) | Thực hành: [Lab & Quiz](../labs/09-11-networking-security-lab-quiz.md) | [Mục lục Module 2](../README.md)

Theo chân một request từ laptop tới `shop-api`, xem ai chuyển nó đi và chuyển bằng gì, rồi tự tay chia một dải mạng. Học xong bài này, bạn đọc được những câu như "lỗi lớp 3" hay "subnet /26" mà không phải đoán.

Các ví dụ dùng chung một mạng nhà: laptop `192.168.1.10`, máy `lab01` ở `192.168.1.25`, router ở `192.168.1.1`.

## 1. Mạng và các lớp

*Slide trang 3 đến 7*

### Mạng cần ba thứ

- **Đường nối:** cáp, sóng Wi-Fi, cáp quang. Máy ảo thì dùng card và dây ảo.
- **Địa chỉ:** IP để tìm tới máy, port để tìm tới chương trình trên máy đó.
- **Quy ước chung (protocol):** hai bên cùng nói HTTP, hoặc cùng nói SSH, thì mới hiểu nhau.

**LAN** là mạng trong một nhà, một văn phòng. **WAN** nối các mạng ở xa nhau. **Internet** là WAN lớn nhất, ai cũng nối vào được.

### Mỗi lớp lo đúng một việc

Người ta chia việc truyền tin thành nhiều lớp. Khi làm việc, bạn sẽ nghe "lỗi lớp 3", "load balancer lớp 7": đó là số lớp theo mô hình **OSI**. Còn Internet chạy thật theo mô hình **TCP/IP**, gọn hơn.

| Lớp OSI | Lớp TCP/IP | Lo việc gì | Ví dụ |
|---|---|---|---|
| 7, 6, 5 | Ứng dụng | Nội dung, định dạng, phiên làm việc | HTTP, DNS, SSH, TLS |
| 4 | Vận chuyển | Tới đúng chương trình, đủ và đúng thứ tự | TCP, UDP, port |
| 3 | Internet | Tới đúng máy, qua nhiều mạng | IP, router, ICMP |
| 2, 1 | Truy cập mạng | Tới thiết bị kế bên, qua dây hoặc sóng | Ethernet, Wi-Fi, MAC, switch |

Lớp dưới hỏng thì lớp trên không chạy nổi. Vì vậy khi tìm lỗi, bạn có thể đi lần lượt từ dưới lên.

### Một request được bọc thêm ba lớp vỏ

```mermaid
flowchart LR
  H["GET /products"] --> T["Vỏ TCP<br/>port 51514 tới 443"]
  T --> I["Vỏ IP<br/>192.168.1.10 tới 203.0.113.10"]
  I --> E["Vỏ Ethernet<br/>MAC laptop tới MAC router"]
```

- **Máy gửi bọc từ trên xuống.** Ứng dụng chỉ viết nội dung. Kernel thêm vỏ TCP, vỏ IP, rồi card mạng gửi đi thành một **frame**.
- **Máy nhận bóc từ dưới lên.** Bóc vỏ Ethernet, xem IP có đúng mình không, xem port rồi trao nội dung cho chương trình.

Mỗi frame thường chở tối đa **1500 byte**, tính cả vỏ IP và TCP. Con số này gọi là **MTU**. Nội dung dài hơn thì được cắt thành nhiều gói, máy nhận ghép lại.

### Qua mỗi router, vỏ Ethernet thay mới, vỏ IP giữ nguyên

- **MAC** chỉ để tới thiết bị kế bên, nên mỗi chặng một cặp MAC khác.
- **IP** là điểm đi và điểm đến thật, giữ suốt đường. Ngoại lệ là khi đi qua NAT, xem mục 2.
- **TTL** giảm 1 sau mỗi router. Về 0 thì gói bị bỏ, nhờ vậy gói lạc không chạy vòng mãi. Lệnh `tracepath` ở Bài 10 dùng đúng mẹo này để liệt kê từng router.

## 2. Từ máy này sang máy kia

*Slide trang 8 đến 12*

### Trong cùng mạng: hỏi MAC bằng ARP

**MAC** là số của card mạng, 48 bit, viết thành sáu cặp như `52:54:00:aa:00:25`. Muốn gửi gói cho một IP trong cùng mạng, máy phải biết MAC của nó. **ARP** là câu hỏi "ai giữ IP này?", gửi cho cả mạng. Đúng máy đó trả lời, và máy hỏi nhớ lại một lúc để khỏi hỏi nhiều lần.

**Switch** cũng nhớ: MAC nào nằm ở cổng nào, để chuyển frame đúng một cổng thay vì mọi cổng.

> [!WARNING]
> ARP tin mọi câu trả lời. Hai máy lỡ đặt trùng IP thì mạng lúc được lúc không, vì bảng ARP cứ đổi qua đổi lại. Còn nếu không ai trả lời ARP, Linux báo **No route to host** sau vài giây, dù bảng định tuyến vẫn đúng.

### Khác mạng: đưa cho gateway

Trước khi gửi, máy tự hỏi "IP đích có cùng mạng với mình không?" và xem bảng định tuyến:

```text
default via 192.168.1.1 dev enp0s3
192.168.1.0/24 dev enp0s3 scope link
```

- Dòng dưới: dải `192.168.1.x` ở cùng dây, gửi thẳng ra card `enp0s3`.
- Dòng trên: mọi nơi khác thì đưa cho `192.168.1.1`. Đây là **default gateway**.

Mất dòng `default` thì máy vẫn nói chuyện được trong nhà, nhưng không ra được Internet. Rất hay gặp sau khi đặt IP tĩnh mà quên gateway.

### Nhìn IP là biết máy nằm trong nhà hay ngoài đường

| Dải | Là gì | Bạn gặp ở đâu |
|---|---|---|
| `10.0.0.0/8` | Private | Công ty, mạng ảo trên cloud |
| `172.16.0.0/12` | Private, từ 172.16 tới 172.31 | Docker mặc định dùng `172.17.0.0/16` |
| `192.168.0.0/16` | Private | Wi-Fi ở nhà, VirtualBox Host-Only |
| `127.0.0.0/8` | Loopback, chính máy này | `127.0.0.1`, còn gọi là localhost |
| `169.254.0.0/16` | Tự gán khi không xin được IP | Thấy nó trên card là DHCP có vấn đề |
| `100.64.0.0/10` | NAT của nhà mạng | IP WAN trên router ở nhà, một số VPN |
| Còn lại, đa số | Public | Mỗi địa chỉ chỉ có một nơi dùng |

### NAT: cả nhà đi ra bằng một địa chỉ

IP private được dùng lại ở hàng triệu nơi, nên router trên Internet không chuyển chúng. Router nhà bạn đổi địa chỉ nguồn thành IP public của nó, và ghi vào sổ:

| Bên trong | Ra ngoài dưới tên |
|---|---|
| `192.168.1.10:51514` (laptop) | `203.0.113.7:51514` |
| `192.168.1.25:51514` (lab01) | `203.0.113.7:51515` |
| `192.168.1.11:40210` (điện thoại) | `203.0.113.7:40210` |

Laptop và lab01 lỡ dùng cùng port 51514, nên router đổi một bên sang 51515 để còn phân biệt.

- **Chiều về:** gói trả lời tới port 51515, router tra sổ, đổi lại thành `192.168.1.25:51514` rồi chuyển vào trong.
- **Người lạ gọi vào:** trong sổ không có dòng nào, router không biết chuyển cho ai. Muốn mở thì thêm luật **port forwarding**.

> [!NOTE]
> NAT che máy bên trong, nhưng **không phải tường lửa**. Trên cloud cũng có thứ tương tự tên là NAT gateway, để máy trong subnet riêng tải được bản cập nhật.

## 3. Tới đúng chương trình

*Slide trang 13 đến 17*

### Port và địa chỉ đang chờ

IP đưa tới đúng máy, port đưa tới đúng chương trình. Một chương trình chờ ở `127.0.0.1` thì chỉ máy đó gọi được. Chờ ở `0.0.0.0` thì máy khác cũng gọi được.

| Port | 22 | 53 | 80 / 443 | 3306 | 5432 | 6379 |
|---|---|---|---|---|---|---|
| Dịch vụ | SSH | DNS | HTTP / HTTPS | MySQL | PostgreSQL | Redis |

Port đi từ 0 đến 65535. Dưới 1024 thì mặc định cần quyền root mới mở được, nên `shop-api` thường chạy ở 8080 rồi để nginx đứng trước.

### TCP bắt tay ba bước

```mermaid
sequenceDiagram
  participant L as Laptop
  participant S as shop-api, port 443
  L->>S: 1. SYN
  S->>L: 2. SYN-ACK
  L->>S: 3. ACK
  L->>S: Dữ liệu, có số thứ tự
  S->>L: ACK, đã nhận đủ
```

Số thứ tự giúp máy nhận ghép đúng và phát hiện gói thiếu. Thiếu gói nào, máy gửi gửi lại gói đó.

Hai kiểu hỏng cần phân biệt được ngay:

| Bạn thấy | Chuyện đã xảy ra |
|---|---|
| **Connection refused**, báo ngay | Gói tới được máy, nhưng không ai chờ ở port đó. Máy trả lời "không" |
| **timed out**, chờ rất lâu | Không ai trả lời. Thường là tường lửa lặng lẽ bỏ gói, hoặc sai IP |

### TCP hay UDP

| | TCP | UDP |
|---|---|---|
| Trước khi gửi | Bắt tay ba bước | Gửi luôn, không hỏi trước |
| Mất gói | Tự phát hiện và gửi lại | Mất là mất, ứng dụng tự lo |
| Thứ tự | Luôn đúng thứ tự | Có thể tới lộn xộn |
| Dùng cho | Web, SSH, database, gửi file | DNS, gọi thoại, game, HTTP/3 |

Luật tường lửa phải ghi đúng loại. Mở `53/tcp` mà quên `53/udp` thì phần lớn câu hỏi DNS vẫn bị chặn. Còn `ping` dùng **ICMP**, không có port: ping được không có nghĩa là web chạy, và ping không được cũng chưa chắc web hỏng.

### Mở một địa chỉ https là làm bốn việc

1. **DNS:** đổi `shop.example.com` thành `203.0.113.10`.
2. **TCP:** bắt tay ba bước với port 443.
3. **TLS:** kiểm tra chứng chỉ, thỏa thuận khóa.
4. **HTTP:** gửi request, chờ câu trả lời.

Việc nào hỏng thì các việc sau không bao giờ xảy ra. DNS lỗi thì đừng đi xem log của shop-api.

## 4. Chia mạng: subnet và CIDR

*Slide trang 18 đến 24*

### Số sau dấu gạch là số bit dành cho tên mạng

IPv4 có 32 bit, viết thành bốn số từ 0 đến 255. Với `/24`, 24 bit đầu là tên mạng, còn 8 bit cho máy, tức 2⁸ = 256 địa chỉ. Tăng prefix thêm 1 thì mạng nhỏ đi một nửa.

**Subnet mask** là cách viết cũ của cùng một ý: `/24` là `255.255.255.0`, `/26` là `255.255.255.192`. Sách cũ còn dạy chia theo lớp A, B, C. Cách đó đã bỏ từ năm 1993, ngày nay dùng **CIDR**.

### Tính tay trong bốn bước

Máy `10.20.5.77/26` thuộc mạng nào, mạng đó có bao nhiêu máy?

1. **Đếm địa chỉ:** 32 − 26 = 6 bit cho máy, 2⁶ = 64 địa chỉ.
2. **Tìm khối:** đếm bội số của 64: 0, 64, 128... Số 77 nằm trong khối bắt đầu từ 64.
3. **Hai đầu khối:** 64 là địa chỉ mạng, 127 là broadcast.
4. **Phần còn lại cho máy:** `.65` đến `.126`, tức 62 máy.

Vậy mạng là `10.20.5.64/26`. Tự chấm bằng Python, có sẵn trên hầu hết máy Linux:

```bash
python3 -c "import ipaddress; print(ipaddress.ip_interface('10.20.5.77/26').network)"
```

### Tám cỡ mạng hay gặp

| CIDR | Số địa chỉ | Máy dùng được | Subnet mask | Hay dùng cho |
|---|---|---|---|---|
| `/16` | 65.536 | 65.534 | 255.255.0.0 | Cả một hệ thống trên cloud |
| `/20` | 4.096 | 4.094 | 255.255.240.0 | Subnet chạy nhiều container |
| `/22` | 1.024 | 1.022 | 255.255.252.0 | Lớp ứng dụng |
| `/24` | 256 | 254 | 255.255.255.0 | Mạng nhà, subnet thông thường |
| `/26` | 64 | 62 | 255.255.255.192 | Lớp nhỏ, ít máy |
| `/28` | 16 | 14 | 255.255.255.240 | Subnet nhỏ nhất AWS cho tạo |
| `/30` | 4 | 2 | 255.255.255.252 | Đường nối giữa hai router |
| `/32` | 1 | 1 | 255.255.255.255 | Đúng một máy, trong luật tường lửa |

> [!NOTE]
> AWS giữ lại 5 địa chỉ trong mỗi subnet, nên `/28` chỉ còn 11 máy chứ không phải 14.

### Chia mạng cho shop-api

Lấy cả dải `10.20.0.0/16`, chia theo lớp và theo hai khu vực (hai trung tâm dữ liệu riêng):

| Lớp | Khu vực A | Khu vực B | Vì sao cỡ này |
|---|---|---|---|
| Public: load balancer | `10.20.1.0/24` | `10.20.2.0/24` | Chỉ vài địa chỉ, nhưng `/24` dễ đọc |
| Ứng dụng: shop-api | `10.20.16.0/22` | `10.20.20.0/22` | Lớn nhanh nhất, nên cho rộng |
| Database: PostgreSQL | `10.20.32.0/24` | `10.20.33.0/24` | Tách riêng để viết luật "chỉ lớp ứng dụng mới vào port 5432" |

Mới dùng khoảng 5% dải `/16`. Phần trống là có ý: sau này thêm lớp cache hay khu vực C mà không phải đụng vào máy đang chạy.

### Đừng để hai mạng trùng dải

Văn phòng dùng `10.0.0.0/16`, hệ thống mới cũng dùng `10.0.0.0/16`. Máy văn phòng gửi tới `10.0.3.7` thì bảng định tuyến nói "cùng mạng", nên gói không bao giờ đi qua VPN. Đổi dải khi hệ thống đã chạy rất cực, vì vậy hãy ghi một bảng "dải nào ai đang dùng" ngay từ đầu, và kiểm tra trước khi chọn:

```python
from ipaddress import ip_network as n

a = n("10.20.16.0/22")
b = n("10.20.18.0/24")
print(a.overlaps(b))   # True: bị đè
```

Ba lỗi khác cũng hay gặp:

- Chọn `192.168.0.0/24` hoặc `192.168.1.0/24` cho công ty: trùng với Wi-Fi nhà của nhân viên dùng VPN.
- Địa chỉ mạng lẻ, như `10.20.18.0/22`. Khối `/22` phải bắt đầu ở bội số của 4.
- Dải mạng đè lên `172.17.0.0/16` của Docker.

### IPv6: đủ để nhận ra

IPv6 dài 128 bit. Bỏ số 0 đứng đầu mỗi nhóm, và một dãy nhóm toàn 0 thì viết là `::`. Ví dụ `2001:0db8:0020:0001:0000:0000:0000:0025` viết gọn là `2001:db8:20:1::25`.

| Bắt đầu bằng | Là gì | Giống bên IPv4 |
|---|---|---|
| `fe80::` | Link-local, card nào cũng tự có | `169.254.x.x`, nhưng là bình thường |
| `fd..` | Dùng trong nội bộ | `10.x.x.x`, `192.168.x.x` |
| `2` hoặc `3` | Địa chỉ public | Địa chỉ public |
| `::1` | Chính máy này | `127.0.0.1` |

> [!WARNING]
> Mở tường lửa cho IPv4 mà bỏ trống IPv6 thì cửa sau vẫn mở. IPv6 không cần NAT, nên máy có thể bị gọi thẳng từ Internet nếu không có tường lửa.

## 5. Thiết bị và chỗ đứng của chúng

*Slide trang 25 đến 27*

Phân biệt thiết bị bằng một câu hỏi: nó đọc tới lớp nào?

| Thiết bị | Đọc gì để quyết định | Việc của nó | Trên cloud là |
|---|---|---|---|
| Hub (lớp 1) | Không đọc gì | Nhận ở một cổng, lặp lại ra mọi cổng | Không còn dùng |
| Switch (lớp 2) | Địa chỉ MAC | Chuyển đúng cổng trong một mạng | Có sẵn, bạn không thấy |
| Router (lớp 3) | Địa chỉ IP | Chuyển giữa các mạng | Route table, gateway |
| Firewall (lớp 3, 4) | IP, port, trạng thái kết nối | Cho qua hoặc chặn | Security group |
| Load balancer (lớp 4, 7) | Port, hoặc cả đường dẫn HTTP | Chia request cho nhiều máy | NLB, ALB |
| WAF (lớp 7) | Nội dung request HTTP | Chặn request có dấu hiệu tấn công | AWS WAF |

Router Wi-Fi ở nhà gộp nhiều thứ vào một hộp: router, switch, điểm phát Wi-Fi, NAT, DHCP và một tường lửa nhỏ. Một máy Linux cũng làm được các vai này.

**Lần theo một request tới shop-api:** khách tới router, firewall chỉ cho port 443, load balancer chọn một máy, shop-api hỏi database, rồi trả lời theo đường cũ. Thêm máy thứ ba thì chỉ load balancer cần biết, khách vẫn gọi một địa chỉ. Hầu hết hệ thống bạn dựng ở Module 3 cũng theo khung này.

## Những điều đáng nhớ

1. **MAC cho chặng kế, IP cho cả đường.** Khác mạng thì luôn phải qua gateway.
2. **Port trỏ tới chương trình.** Chờ ở `127.0.0.1` thì máy khác không vào được.
3. **Refused khác timed out.** Một bên có người trả lời, một bên im lặng.
4. **Chia mạng thì chừa chỗ trống.** Và đừng bao giờ để hai nơi trùng dải.

## Câu hỏi tự kiểm tra

1. `10.20.5.200/27` thuộc mạng nào, dùng được từ địa chỉ nào tới địa chỉ nào?
2. Máy có IP `169.254.8.3` thì bạn nghi ngờ điều gì?
3. Vì sao máy khác trong Internet không gọi thẳng tới `192.168.1.25` được?

<details>
<summary>Gợi ý trả lời</summary>

1. `/27` có 32 địa chỉ. 200 nằm trong khối 192 đến 223, nên mạng là `10.20.5.192/27`, dùng được từ `.193` đến `.222`.
2. Máy không xin được IP từ DHCP: dây hoặc card ảo chưa nối, hoặc không có DHCP server.
3. Đó là IP private, router trên Internet không chuyển. Phải có port forwarding trên router của nhà bạn.

</details>

**Tiếp theo:** sang [Bài 10: Mạng trên Linux và cách tìm lỗi](10-linux-networking-troubleshooting.md) để xem những thứ này bằng lệnh thật. Lab chia mạng nằm trong [Lab & Quiz Bài 09-11](../labs/09-11-networking-security-lab-quiz.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
