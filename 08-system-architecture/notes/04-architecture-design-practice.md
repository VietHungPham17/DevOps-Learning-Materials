# Bài 04: Thực hành thiết kế kiến trúc

> Xem bản trình chiếu có sơ đồ đầy đủ: [04-architecture-design-practice.pdf](../slides/04-architecture-design-practice.pdf) | Thực hành: [Lab & Quiz](../labs/03-04-dr-design-lab-quiz.md) | [Mục lục Module 8](../README.md)

Bài tổng kết: ghép Linux, mạng, AWS, Terraform, container, CI/CD và giám sát thành một bản thiết kế shop-api mà bạn bảo vệ được.

## 1. Từ đề bài tới con số

*Slide trang 3 đến 7*

### Đề bài

| Chủ shop nói | Đã hỏi lại và chốt |
|---|---|
| "Đang đông dần" | 100.000 người mỗi ngày, cao điểm 120 request/giây, ngày sale gấp 3 |
| "Bán được khá" | Khoảng 5.000 đơn mỗi ngày |
| "Đừng để sập" | 99,9% request thành công tính trên 30 ngày |
| "Phải nhanh" | 95% request trang sản phẩm dưới 300 ms, đo tại load balancer |
| "Mất đơn là chết" | Hỏng máy, hỏng dữ liệu: RPO 5 phút, RTO 1 giờ. Mất Region: RPO 15 phút, RTO 4 giờ |
| "Đội nhỏ, tiền có hạn" | 4 người, hạ tầng không quá 800 USD mỗi tháng |

### Sáu bước

```mermaid
flowchart LR
  A[Hỏi yêu cầu] --> B[Ước lượng tải] --> C[Vẽ luồng chính] --> D[Gỡ điểm hỏng] --> E[Tính tiền] --> F[Viết lý do]
  F -.->|con số đổi, tiền vượt| A
```

Mỗi bước cho ra một thứ nộp được: bảng yêu cầu, ước lượng, sơ đồ container, danh sách điểm hỏng đơn, bảng chi phí, ADR. Vẽ bằng diagrams.net, hoặc Mermaid để sơ đồ đi cùng Git. Bắt đầu từ **một** luồng quan trọng nhất là đặt hàng.

Câu phải hỏi: đọc hay ghi nhiều hơn, khách ở đâu, có dữ liệu cá nhân hay thẻ không, cái gì được phép cũ, ai trực lúc nửa đêm, sau một năm gấp mấy. Chỗ nào đang đoán thì ghi là giả định.

### Mỗi con số kéo theo một thứ

| Yêu cầu | Kéo theo |
|---|---|
| 120 request/giây, sale gấp 3 | App stateless, tự tăng từ 3 tới 9 bản |
| 99,9% mỗi tháng | Mọi thứ trên đường đi có bản ở AZ thứ hai |
| 95% trang sản phẩm dưới 300 ms | Cache giá và danh mục, ảnh qua CDN |
| Email không làm chậm đặt hàng | Hàng đợi và worker |
| Mất tối đa 5 phút đơn hàng | Backup theo thời điểm |
| Đội 4 người, không có DBA | Dịch vụ managed, ít thành phần |

Soi ngược: chỉ vào từng hộp và hỏi "con số nào bắt mình có hộp này?".

## 2. Kiến trúc trên AWS

*Slide trang 8 đến 15*

### Toàn cảnh

```mermaid
flowchart LR
  U[Khách] --> CF[CloudFront]
  CF --> S3[S3<br/>web, ảnh]
  U -->|/api| ALB[ALB]
  subgraph VPC["VPC 10.20.0.0/16, hai AZ"]
    ALB --> API["shop-api :8080<br/>ECS Fargate"]
    API --> DB[(RDS PostgreSQL<br/>Multi-AZ)]
    API --> C[(ElastiCache)]
    API --> Q[SQS + DLQ]
    Q --> W[worker]
    W --> DB
  end
  W --> SES[SES]
```

Chia ba lớp trước (trình bày, ứng dụng, dữ liệu) rồi mới gọi tên dịch vụ. Trình duyệt không bao giờ có chuỗi kết nối database.

### Mạng và security group

| Subnet | AZ a | AZ b | Chứa gì |
|---|---|---|---|
| public | `10.20.0.0/24` | `10.20.1.0/24` | ALB, NAT gateway |
| private | `10.20.10.0/24` | `10.20.11.0/24` | Task, RDS, ElastiCache |

| Nhóm | Cho vào |
|---|---|
| sg-alb | 443 từ `0.0.0.0/0` |
| sg-app | 8080 từ sg-alb |
| sg-db, sg-cache | 5432, 6379 từ sg-app |

Thêm gateway endpoint cho S3 (miễn phí). Cần vào database thì đi qua Session Manager, không mở port ra ngoài.

### Danh tính

- Task shop-api: đọc secret database, ghi một hàng đợi, ghi ảnh vào một bucket.
- Task worker: đọc, xóa message của hàng đợi đó, gửi qua SES.
- Pipeline (OIDC): đẩy image, cập nhật service. Không sửa IAM, không xóa database.
- Người: IAM Identity Center, có MFA, mặc định chỉ đọc.

Hỏi cho từng danh tính: nếu bị lộ thì làm được gì xa nhất?

### Chỗ chạy container

| Lựa chọn | Hợp khi | Đề bài này |
|---|---|---|
| EC2 + Docker | Cần kiểm soát máy, tải rất đều | Tốn công vận hành |
| ECS trên Fargate | Đội nhỏ đã có container | **Chọn** |
| EKS | Nhiều nhóm, cần hệ sinh thái Kubernetes | Chưa cần |
| Lambda | Tải thưa, việc theo sự kiện | Tải đều, không lợi |

Cỡ ban đầu 3 task 0,5 vCPU 1 GB, tự tăng tới 9, là giả định để load test. App Runner đã đóng với khách mới từ 30/04/2026.

### Đường đi của một đơn hàng

```mermaid
sequenceDiagram
  participant K as Khách
  participant A as shop-api
  participant D as PostgreSQL
  participant Q as SQS
  participant W as worker
  K->>A: POST /orders
  A->>D: transaction: đơn + trừ kho
  D-->>A: commit
  A->>Q: ghi việc gửi email
  A-->>K: 201
  W->>Q: lấy việc
  W->>W: gửi email qua SES
```

Commit xong mà app chết thì không ai gửi email: cần chắc hơn thì dùng bảng **outbox** trong cùng transaction. Việc có thể tới hai lần nên worker ghi mã đơn đã gửi, API nhận `Idempotency-Key`.

## 3. Từ code tới production

*Slide trang 16 đến 19*

Pull request (test, lint, quét secret) → merge (build, quét image) → ECR → staging (smoke test) → người duyệt → production rolling. GitHub Actions đăng nhập AWS bằng OIDC, một image chạy mọi môi trường.

| Cách đổi bản | Trả bằng gì |
|---|---|
| Rolling (shop-api chọn), circuit breaker tự quay lại | Hai phiên bản cùng chạy một lúc |
| Blue/green | Tạm thời gấp đôi số task |
| Canary | Cần metric đủ tin |

### Terraform

```text
infra/
├── modules/{network,service,data}
├── envs/{staging,production}
└── dr/
```

Cùng module khác biến, mỗi môi trường một state trên S3 (khóa bằng `use_lockfile`), plan trong pull request, database có `prevent_destroy`.

### Đổi schema không dừng

1. **Mở rộng:** thêm cột mới, cho phép trống.
2. **Ghi cả hai:** deploy app ghi cả hai cột, chép dữ liệu cũ.
3. **Chuyển đọc:** app đọc cột mới.
4. **Thu gọn:** vài ngày sau mới bỏ cột cũ, sau khi chụp snapshot.

Migration chạy riêng một lần, không để mỗi task tự chạy lúc khởi động.

## 4. Chạy và giữ nó chạy

*Slide trang 20 đến 25*

Metric trả lời "có vấn đề không", log "chuyện gì đã xảy ra", trace "chậm ở đoạn nào". Một `request_id` đi suốt. Log không chứa mật khẩu, token, số thẻ, và phải đặt thời hạn giữ.

| Cảnh báo | Ngưỡng khởi điểm | Mức |
|---|---|---|
| Lỗi 5xx ở ALB | Trên 1,44% trong 1 giờ (đốt budget gấp 14,4 lần) | Gọi ngay |
| p95 trang sản phẩm | Trên 300 ms trong 10 phút | Gọi ngay |
| Tuổi message cũ nhất | Trên 5 phút | Gọi ngay |
| Dead letter queue | Có message | Ticket |
| Đĩa và kết nối RDS | Còn 20% đĩa, 80% kết nối | Ticket |
| Backup, restore thử | Lỗi, hoặc quá 7 ngày chưa thử | Ticket |

### Availability của đường đặt hàng

ALB 99,99% × ECS hai AZ 99,99% × RDS Multi-AZ 99,95% = **99,93%**, khoảng 6 giờ mỗi năm, so với 8,8 giờ mà SLO 99,9% cho phép. Đây là cam kết của AWS, chưa tính code của bạn.

### DR cho bản này

Mất Region được ngừng 4 giờ và mất 15 phút dữ liệu, nên chọn **backup & restore liên Region**: tự chép backup và log RDS sang `ap-northeast-1`, S3 replication cho ảnh, nhân bản image và secret, dựng máy bằng Terraform. Mỗi nửa năm dựng thử và bấm giờ.

### Chi phí ước tính

Region Singapore, on-demand, 730 giờ, đơn giá tra tháng 12/2026.

| Hạng mục | USD/tháng |
|---|---|
| Application Load Balancer | 30 |
| Fargate, 3 task 0,5 vCPU 1 GB | 67 |
| RDS db.t4g.medium Multi-AZ, 50 GB | 162 |
| ElastiCache Valkey, 2 node t4g.micro | 28 |
| 2 NAT gateway, 100 GB | 92 |
| CloudFront ra Internet, 1,5 TB | 180 |
| IPv4 công cộng | 15 |
| S3, SQS, log, backup liên Region (giả định) | 30 |
| **Tổng** | **≈ 604** |

> [!TIP]
> Ảnh là khoản lớn nhất. Để ảnh 200 KB thay vì 50 KB là 6 TB mỗi tháng, khoảng 720 USD.

## 5. Bảo vệ bản thiết kế

*Slide trang 26 đến 29*

Mỗi quyết định khó đổi có một ADR, có dòng **Xem lại khi**. Ví dụ: chạy ECS Fargate, xem lại khi có từ 3 nhóm hoặc hơn 10 service.

| Giai đoạn | Quy mô | Kiến trúc |
|---|---|---|
| 1 | Vài trăm đơn/ngày | Một máy, Docker Compose, dump và WAL ra S3 |
| 2 | Vài nghìn đơn/ngày | ALB, 2 task, RDS Multi-AZ, CDN |
| 3 (bài này) | 5.000 đơn, có sale | Cache, hàng đợi, tự tăng giảm, DR |
| 4 | Nhiều nhóm, nhiều nước | Tách service, EKS, warm standby |

Chỉ bước lên khi một con số đo được bắt buộc.

Mười câu tự review: mỗi hộp có yêu cầu nào đòi; tắt một hộp khách thấy gì; gấp ba tải thì nghẽn đâu; database và backup có lộ không; lộ một role mất tới đâu; quay lại bản cũ thế nào; xóa nhầm bảng thì làm gì; mất Region thì dựng bằng gì; tháng này tốn bao nhiêu; bạn nghỉ hai tuần thì ai vận hành.

## Những điều đáng nhớ

- Mỗi hộp trên sơ đồ phải chỉ được con số đòi nó.
- Đi theo một request lộ ra chỗ thiếu nhanh hơn ngắm sơ đồ.
- Thiết kế gồm cả deploy, quyền, cảnh báo, DR và tiền.
- Đơn giản trước, ghi lý do và dấu hiệu để lên bậc tiếp theo.

## Câu hỏi tự kiểm tra

<details>
<summary>1. Chủ shop đổi ý: mất Region chỉ được ngừng 15 phút. Bạn đổi gì?</summary>

Backup & restore không kịp. Cần warm standby: database bản sao ở Region thứ hai, một ít task chạy sẵn, công tắc failover DNS và runbook đã diễn tập. Thêm ít nhất một database, ALB và vài task, tức thêm vài trăm USD mỗi tháng.

</details>

<details>
<summary>2. Vì sao worker phải idempotent dù SQS rất tin cậy?</summary>

SQS standard giao ít nhất một lần, và worker có thể chết sau khi gửi email nhưng trước khi xóa message. Lần giao lại phải nhận ra việc đã làm.

</details>

<details>
<summary>3. Vì sao không đổi tên cột một lần cho gọn?</summary>

Trong lúc rolling, app cũ và mới cùng chạy. Đổi tên là app cũ lỗi ngay, và cũng không quay lại bản cũ được.

</details>

---

**Tiếp theo:** làm [Lab & Quiz](../labs/03-04-dr-design-lab-quiz.md). Đây là bài cuối của khóa: hãy tự chọn một hệ thống quen thuộc và thiết kế nó theo sáu bước trên.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
