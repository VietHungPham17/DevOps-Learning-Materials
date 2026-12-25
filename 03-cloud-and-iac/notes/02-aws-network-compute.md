# Bài 02: Mạng và máy chủ trên AWS

> Xem bản trình chiếu có sơ đồ đầy đủ: [02-aws-network-compute.pdf](../slides/02-aws-network-compute.pdf) | Thực hành: [Lab & Quiz](../labs/01-02-aws-iam-network-compute-lab-quiz.md) | [Mục lục Module 3](../README.md)

Từ một mạng trống tới một shop-api chạy ở hai nơi, tự thay máy khi có máy hỏng. Nên đọc trước Module 2, Bài 09: subnet, route, port là những chữ sẽ gặp lại liên tục ở đây.

Giá trong bài là giá ở Singapore, tháng 12/2026. Xem lại trang giá của AWS trước khi quyết định.

## 1. VPC: mạng riêng của bạn

*Slide trang 3 đến 8*

### Chia mạng thành subnet

| | AZ a | AZ b | Đặt gì ở đây |
|---|---|---|---|
| Subnet public | `10.20.0.0/24` | `10.20.1.0/24` | Load balancer |
| Subnet private | `10.20.10.0/24` | `10.20.11.0/24` | shop-api, database |

- **VPC** là mạng riêng trong một Region, ở đây dùng dải `10.20.0.0/16`. Chọn dải không trùng với mạng công ty, vì sau này muốn nối hai mạng thì không được trùng.
- **Subnet** nằm gọn trong một AZ. Muốn chạy ở hai AZ thì cần ít nhất hai subnet.
- Một `/24` có 256 địa chỉ, dùng được 251, vì AWS giữ bốn cái đầu và cái cuối.
- **Default VPC** có sẵn ở mỗi Region, mọi subnet đều public. Tiện để thử, không nên dùng cho hệ thống thật.
- VPC, subnet, route table, Internet Gateway và security group đều không tính tiền.

### Public hay private do route table quyết định

| Subnet | Route table có | Kết quả |
|---|---|---|
| Public | `10.20.0.0/16` tới local, **`0.0.0.0/0` tới Internet Gateway** | Ra vào Internet được |
| Private | chỉ `10.20.0.0/16` tới local | Không ra, không ai vào |

Để khách vào được một máy, cần đủ ba thứ: đường ra Internet Gateway, địa chỉ IP công cộng, và security group mở đúng port.

> [!NOTE]
> Subnet không gắn route table nào thì dùng **bảng mặc định** của VPC. Đây là chỗ hay sót khi tạo subnet mới, và cũng là lỗi bạn sẽ tự tìm trong Lab 2.

### NAT gateway và giá của nó

NAT gateway cho máy private đi ra Internet mà bên ngoài không gọi vào được.

- **0,059 USD mỗi giờ**, khoảng 43 USD mỗi tháng, kể cả lúc không ai dùng. Thêm 0,059 USD cho mỗi GB.
- Kiểu **zonal** nằm trong một AZ, AZ đó hỏng là mất đường ra. Kiểu **regional** tự trải ra các AZ có máy của bạn, tính tiền theo số AZ.
- **Gateway endpoint** cho S3 và DynamoDB miễn phí. Ảnh, bản backup trên S3 không cần đi qua NAT.

Trước khi tạo, hãy hỏi máy có thật sự cần ra Internet không. Lab 3 chạy tốt mà không có NAT gateway nào.

### Security group và network ACL

| | Security group | Network ACL |
|---|---|---|
| Gắn vào | Từng máy, load balancer, database | Cả subnet |
| Nhớ chiều đi | Có, chiều trả lời tự được qua | Không, phải viết luật cho cả hai chiều |
| Viết được | Chỉ câu cho phép | Cho phép và cấm, xét theo số thứ tự |
| Mặc định | Cấm vào hết, cho ra hết | ACL có sẵn: cho hết |
| Dùng khi | Luôn luôn | Cần chặn hẳn một dải IP |

Người mới chỉ cần làm việc với security group. Hãy mở cửa theo **tên nhóm**, đừng theo địa chỉ IP, vì Auto Scaling làm IP đổi liên tục:

```bash
aws ec2 authorize-security-group-ingress \
  --group-id "$APP_SG" \
  --protocol tcp --port 8080 \
  --source-group "$ALB_SG"
```

Đọc là: chỉ máy mang nhóm `ALB_SG` mới gọi được cổng 8080 của shop-api. Tương tự, database chỉ nhận từ nhóm `APP_SG`.

> [!WARNING]
> Thấy port 22, 3306 hay 5432 mở cho `0.0.0.0/0` thì đóng ngay.

## 2. EC2: một máy chủ

*Slide trang 9 đến 14*

### Đọc tên loại máy

`m8g.large` gồm bốn phần: dòng máy (`m` cân bằng, `c` nhiều CPU, `r` nhiều RAM, `t` giá rẻ chạy theo đợt), đời (`8`), kiểu CPU (`g` Graviton, `a` AMD, `i` Intel) và cỡ. Tăng một cỡ thì gấp đôi CPU, RAM và giá.

| Loại | vCPU | RAM | Giá mỗi giờ |
|---|---|---|---|
| t3.micro | 2 | 1 GB | 0,0132 USD |
| m8g.large | 2 | 8 GB | 0,1122 USD |

- **AMI** là bản chụp ổ đĩa để tạo máy. Nó thuộc từng Region và từng kiểu CPU: máy Graviton cần AMI arm64.
- Dòng `t` tích điểm CPU lúc rảnh và tiêu lúc bận. Hết điểm, t3 mặc định vẫn chạy nhanh nhưng tính thêm tiền.
- Bắt đầu nhỏ, đo vài ngày rồi đổi cỡ.

### Ổ đĩa EBS

| Loại | Khi nào dùng | Giá mỗi GB mỗi tháng |
|---|---|---|
| **gp3** | Gần như mọi trường hợp. Có sẵn 3.000 IOPS và 125 MiB/s | 0,096 USD |
| gp2 | Loại cũ, nên chuyển sang gp3, đổi được khi máy đang chạy | 0,12 USD |
| io2 | Database lớn, cần IOPS cao và đều | 0,138 USD, IOPS tính riêng |
| st1, sc1 | Dữ liệu lớn, đọc tuần tự. Không làm ổ khởi động được | 0,054 và 0,018 USD |

- Ổ EBS nằm yên trong một AZ. Muốn chuyển sang AZ khác thì chụp **snapshot** rồi tạo ổ mới từ đó.
- **Dừng máy vẫn trả tiền ổ đĩa.** Xóa máy thì ổ hệ điều hành mặc định mất theo, ổ gắn thêm thì ở lại.
- **Instance store** là ổ cắm trực tiếp: rất nhanh, nhưng dừng máy là mất sạch.

### User data và IMDSv2

**User data** là script chạy bằng root, đúng một lần, ở lần khởi động đầu tiên. **IMDS** là địa chỉ chỉ máy EC2 mới gọi được, cho máy biết ID, AZ và credential của role. Bản v2 bắt xin token trước:

```bash
IMDS=http://169.254.169.254/latest
TOKEN=$(curl -s -X PUT "$IMDS/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  "$IMDS/meta-data/instance-id"
```

Khi tạo máy, luôn đặt `HttpTokens=required` để tắt bản v1, vì với v1 một lỗi của ứng dụng web đủ để lộ credential của role. Đừng để mật khẩu trong user data. Script hỏng thì đọc `/var/log/cloud-init-output.log`.

### Session Manager thay cho port 22

Agent trong máy tự gọi ra dịch vụ Systems Manager qua cổng 443, nên không phải mở port nào chiều vào. IAM xét ai được vào, CloudTrail ghi lại. Cần ba thứ:

1. Máy có SSM Agent. Amazon Linux 2023 có sẵn.
2. Role gắn policy `AmazonSSMManagedInstanceCore`.
3. Đường ra cổng 443, qua Internet hoặc interface endpoint.

```bash
aws ssm start-session --target "$WEB_ID"
```

Laptop cần thêm Session Manager plugin. Chưa muốn cài thì mở máy trong Console, chọn Connect.

> [!TIP]
> Vào thường xuyên để sửa tay từng máy là dấu hiệu nên dừng lại. Hãy sửa khuôn (user data, AMI) rồi thay máy.

### Ba cách trả tiền

| Cách | Đặc điểm | Hợp với |
|---|---|---|
| **On-Demand** | Giá gốc, bật tắt tùy ý | Phần lên xuống theo khách, lúc còn thử |
| **Savings Plans** | Cam kết số tiền mỗi giờ trong 1 hoặc 3 năm. EC2 Instance bớt tới 72%, Compute tới 66% | Phần lúc nào cũng chạy |
| **Spot** | Rẻ nhất, AWS lấy lại máy khi cần, báo trước hai phút | CI, xử lý ảnh, việc chạy lại được |

Thứ tự nên làm: tắt thứ không dùng, chọn đúng cỡ, rồi mới tính tới cam kết.

## 3. Chia tải và tự thêm máy

*Slide trang 15 đến 20*

### Load balancer

**Listener** nhận request ở một cổng, **rule** chọn **target group** theo đường dẫn hoặc tên miền, rồi chia cho máy còn khỏe trong nhóm.

| Loại | Hiểu tới đâu | Chọn khi |
|---|---|---|
| **ALB** | HTTP: đường dẫn, tên miền, header | Web và API. Gần như luôn bắt đầu ở đây |
| **NLB** | TCP, UDP: chỉ IP và port | Cần IP cố định, độ trễ rất thấp, không phải HTTP |
| **GWLB** | Gói tin IP | Đưa toàn bộ traffic qua thiết bị tường lửa |

Classic Load Balancer là đời trước, đừng tạo mới. ALB cần subnet ở ít nhất hai AZ.

### Health check

Trong Lab 3, ALB hỏi `/healthz` mỗi 10 giây, trượt hai lần thì ngừng chia request (mặc định là 30 giây một lần). Đường dẫn này nên nhẹ và trả 200 khi máy nhận được việc. Đừng kiểm tra database ở đây: database chậm một chút là mọi máy cùng bị coi là hỏng.

> [!WARNING]
> Auto Scaling mặc định chỉ xem máy ảo còn sống không. Ứng dụng treo mà máy vẫn chạy thì nó không biết. Khi tạo nhóm phải chọn health check kiểu **ELB**.

### HTTPS

Chứng chỉ do ACM cấp, miễn phí khi dùng với ALB, NLB, CloudFront. Bạn cần tên miền riêng, và thêm một bản ghi CNAME để chứng minh tên miền là của mình. Đừng xóa bản ghi đó: ACM dựa vào nó để tự gia hạn. ALB giữ chứng chỉ ở cổng 443, còn cổng 80 chỉ làm một việc là chuyển sang https.

### Auto Scaling

- **Launch template** là khuôn đúc máy: AMI, loại máy, security group, user data. Launch Configuration là cách cũ.
- **Auto Scaling group** giữ đủ số máy theo `desired`, trong khoảng `min` tới `max`, trải đều các AZ. Thiếu thì tạo, hỏng thì thay.
- **Target tracking** giữ một con số, ví dụ CPU quanh 50%. AWS tự tạo alarm, thêm nhanh, bớt chậm. Web API hay hợp hơn với số request trên mỗi máy (`ALBRequestCountPerTarget`).
- Luôn đặt `max`, vì một vòng lặp lỗi cũng làm CPU tăng, và tiền tăng theo.
- Đổi phiên bản: tạo phiên bản launch template mới rồi chạy `aws autoscaling start-instance-refresh`.

Máy là thứ thay được, nên đừng để dữ liệu hay phiên đăng nhập trên ổ của máy.

## 4. Ghép lại, giữ chi phí, tìm lỗi

*Slide trang 21 đến 25*

### Một request của shop-api

```mermaid
flowchart LR
  K[Khách] -->|1. hỏi DNS| D[Route 53]
  K -->|2. HTTPS| L[ALB, hai AZ]
  L -->|3. máy khỏe| A[shop-api AZ a]
  L -->|3. máy khỏe| B[shop-api AZ b]
  A -->|4. truy vấn| P[(Database chính)]
  B -->|4. truy vấn| P
  P -.->|5. chép đồng bộ| S[(Bản dự phòng AZ b)]
```

Mất cả AZ a thì ALB chỉ còn chia cho AZ b, Auto Scaling tạo thêm máy ở b, database chuyển sang bản dự phòng. Lab 3 dựng phần từ ALB tới shop-api, database học ở Bài 03.

### Những thứ âm thầm tính tiền

| Thứ hay bị quên | Giá | Khoảng mỗi tháng | Cách tránh |
|---|---|---|---|
| NAT gateway | 0,059 USD/giờ + 0,059/GB | 43 USD | Không cần thì đừng tạo, dùng endpoint |
| Load balancer | 0,0252 USD/giờ + LCU | 18 USD | Gộp nhiều ứng dụng vào một ALB |
| Địa chỉ IPv4 công cộng | 0,005 USD/giờ mỗi địa chỉ | 3,65 USD | Máy ở private, trả Elastic IP thừa |
| Ổ EBS 20 GB của máy đã dừng | 0,096 USD/GB-tháng | 1,9 USD | Xóa hẳn máy và ổ không dùng |
| Snapshot cũ | 0,05 USD/GB-tháng | tùy lượng | Đặt lịch tự xóa |
| Dữ liệu ra Internet | khoảng 0,12 USD/GB | tùy lượng | CloudFront, nén, cache |
| Dữ liệu qua lại giữa hai AZ | 0,01 USD/GB mỗi chiều | tùy lượng | Chấp nhận, đổi lấy độ bền |

Kiến trúc trong bài với hai t3.micro tốn khoảng **45 USD mỗi tháng** nếu để chạy suốt, chưa kể database.

### Mã lỗi của ALB

| Khách thấy | Nghĩa là | Xem ở đâu trước |
|---|---|---|
| Không kết nối được, chờ mãi | Chưa tới được ALB | Security group của ALB, route của subnet public, DNS |
| **503** | Target group rỗng | Auto Scaling group, desired, lịch sử hoạt động |
| **502** | Tới được máy nhưng máy từ chối hoặc trả lời hỏng | Ứng dụng có chạy không, đúng port chưa |
| **504** | Máy không nhận kết nối, hoặc trả lời quá lâu | Security group của máy, truy vấn database chậm |
| **500** | Ứng dụng tự báo lỗi, mạng vẫn tốt | Log của shop-api |

### Web không vào được

Đi từ ngoài vào trong: DNS, đường đi, security group, máy, rồi tới ứng dụng.

```bash
dig +short shop.example.com
aws ec2 describe-route-tables --filters \
  "Name=association.subnet-id,Values=$PUB_A" \
  --query 'RouteTables[].Routes'
aws ec2 describe-security-groups --group-ids "$ALB_SG" \
  --query 'SecurityGroups[].IpPermissions'
aws elbv2 describe-target-health --target-group-arn "$TG_ARN"
```

Trong máy thì gõ `sudo ss -ltnp` để xem ứng dụng có nghe đúng port không.

- **Timeout** thường là đường đi hoặc security group: gói tin bị bỏ, không ai trả lời.
- **Connection refused** là tới được máy rồi, nhưng không có chương trình nào nghe port đó.
- Lệnh xem route table trả về danh sách **rỗng** nghĩa là subnet đang dùng bảng mặc định của VPC.

## Những điều đáng nhớ

1. **Public là do route table.** Có đường `0.0.0.0/0` tới Internet Gateway thì là public.
2. **Mở cửa theo security group.** Load balancer vào shop-api, shop-api vào database.
3. **Không mở port 22.** Dùng Session Manager và role của máy.
4. **Hai AZ, một load balancer.** Health check loại máy hỏng khỏi danh sách.
5. **Máy là thứ thay được.** Khuôn nằm ở launch template, dữ liệu nằm chỗ khác.
6. **NAT, ALB, IP, ổ đĩa.** Bốn thứ vẫn tính tiền khi không ai dùng.

## Câu hỏi tự kiểm tra

1. Hai subnet giống hệt nhau. Làm sao biết cái nào là public?
2. Vì sao security group không cần luật cho chiều trả lời?
3. Ứng dụng treo nhưng máy vẫn chạy. Auto Scaling có thay máy không?
4. Khách gặp 503 và khách gặp 504, bạn mở chỗ nào trước?
5. Dọn dẹp mà xóa máy trước khi xóa Auto Scaling group thì sao?

**Tiếp theo:** làm Lab 2 và Lab 3 trong [Lab & Quiz Bài 01-02](../labs/01-02-aws-iam-network-compute-lab-quiz.md), rồi sang Bài 03: Lưu trữ và Database trên AWS.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
