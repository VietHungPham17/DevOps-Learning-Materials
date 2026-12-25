# Module 1: DevOps Fundamentals

> Xem bản trình chiếu có sơ đồ đầy đủ: [01-devops-fundamentals.pdf](../slides/01-devops-fundamentals.pdf) | Thực hành: [Lab & Quiz](../labs/01-devops-fundamentals-lab-quiz.md) | [Mục lục chính](../../README.md)

Vì sao DevOps ra đời, một thay đổi đi từ ý tưởng tới người dùng ra sao, và các công cụ nằm ở đâu trong bức tranh đó. Bạn chưa cần biết Docker hay cloud, chỉ cần từng viết một ứng dụng.

## 1. Vì sao cần DevOps

*Slide trang 3 đến 8*

### Dev và Ops từng bị kéo về hai phía

| | Dev | Ops |
|---|---|---|
| Được đánh giá theo | Số tính năng ra mắt | Hệ thống chạy ổn định |
| Vì vậy muốn | Thay đổi càng nhanh càng tốt | Càng ít thay đổi càng tốt |

Không ai sai cả. Mục tiêu được giao vốn đã ngược nhau, nên hệ quả gần như chắc chắn xảy ra:

- **Phát hành dồn cục.** Vài tháng mới lên một lần, mỗi lần là một đêm trắng.
- **Lỗi khó tìm.** Hàng trăm thay đổi lên cùng lúc, không rõ cái nào gây ra.
- **Đổ lỗi qua lại.** Sự cố thành chuyện của "bên kia", không ai học được gì.

### DevOps là cách làm việc, không phải một chức danh

**DevOps** là cách để những người xây dựng và những người vận hành phần mềm cùng chịu trách nhiệm cho một mục tiêu: đưa thay đổi tới người dùng nhanh, đều đặn và an toàn.

| Hay nghe nói | Thực tế |
|---|---|
| "Mình cài Jenkins rồi, vậy là có DevOps" | Công cụ chỉ giúp làm nhanh hơn. Quy trình rối thì tự động hóa cho ra một mớ rối chạy nhanh. |
| "Lập thêm một team DevOps là xong" | Nếu team đó thành trạm trung chuyển giữa Dev và Ops, bức tường cũ biến thành hai bức tường. |
| "Dev làm luôn việc của Ops" | Hai bên vẫn có chuyên môn riêng, nhưng chung mục tiêu, chung thông tin và cùng xử lý sự cố. |
| "Chỉ công ty lớn mới cần" | Nhóm ba người có test tự động và deploy bằng một lệnh là đã đi đúng hướng. |

> [!NOTE]
> Cái tên bắt nguồn từ hội thảo DevOpsDays đầu tiên, do Patrick Debois tổ chức tại Ghent (Bỉ) năm 2009.

### CALMS: năm mảnh ghép để DevOps thật sự chạy

| Chữ | Ý chính | Ví dụ |
|---|---|---|
| **C**ulture | Cùng chịu trách nhiệm, và coi sự cố là dịp để học | Sau sự cố, cả nhóm hỏi "hệ thống hở ở đâu", không hỏi "ai làm" |
| **A**utomation | Giao việc lặp lại cho máy: build, test, deploy, tạo server | Checklist deploy 30 bước trở thành một pipeline |
| **L**ean | Chia việc nhỏ, bớt chờ đợi, bớt việc làm dở dang | Pull request 100 dòng được duyệt trong ngày, 2.000 dòng thì nằm cả tuần |
| **M**easurement | Quyết định dựa trên số liệu, không dựa vào cảm giác | Biết mỗi tuần deploy mấy lần, bao nhiêu lần phải rollback |
| **S**haring | Kiến thức và công cụ là của chung, không nằm trong đầu một người | Runbook viết rõ, ai trực đêm cũng làm theo được |

### Người mang chức danh DevOps làm gì?

Nói gọn lại là **dọn đường**, để thay đổi đi từ máy của Dev tới người dùng mà ít vướng nhất:

- **Pipeline:** giữ cho build, test, deploy luôn chạy nhanh và đáng tin.
- **Hạ tầng:** viết code để tạo server, network, thay vì vào từng nơi bấm tay.
- **Theo dõi:** dựng dashboard, chỉnh lại cảnh báo, trực sự cố khi tới lượt.
- **Bảo mật:** cất giữ mật khẩu, vá lỗ hổng, chỉ cấp đúng quyền cần dùng.
- **Hỗ trợ Dev:** gỡ vướng khi deploy không được, rồi sửa quy trình để người sau khỏi vấp lại.
- **Chi phí:** tắt server không ai dùng, trước khi hóa đơn cloud nhắc bạn.

Mỗi nơi gọi một kiểu: DevOps Engineer, SRE, Platform Engineer, Cloud Engineer. Hãy đọc kỹ phần mô tả công việc hơn là chức danh.

### Biết rộng nhiều mảng, giỏi sâu một mảng

Biết đủ dùng về Linux, network, Git, cloud, container, CI/CD, observability, rồi chọn một mảng để làm chủ. Bạn đang đứng ở đâu cũng bắt đầu được:

- **Từ Dev:** đã quen code, Git và test. Nên bù Linux, network và cách ứng dụng chạy trên production.
- **Từ vận hành:** đã quen server và xử lý sự cố. Nên bù Git, viết script và thói quen test.
- **Từ con số không:** bắt đầu bằng Linux và Git, vì gần như công cụ nào về sau cũng dựa vào hai thứ này.

> [!TIP]
> Cần biết lập trình tới đâu? Đủ để đọc hiểu ứng dụng mình đang chạy, và tự viết script cho việc lặp lại. Bash cùng Python là cặp khởi đầu hợp lý.

## 2. Quy trình phát triển phần mềm

*Slide trang 9 đến 16*

### Waterfall, Agile và DevOps

Waterfall đi một mạch: hiểu sai yêu cầu ở tháng 1 có thể tới tháng 6 mới lộ ra. Agile đi từng vòng ngắn, phản hồi của vòng trước là đầu vào cho vòng sau. DevOps kéo dài Agile tới tận khâu vận hành.

| | Waterfall | Agile | DevOps |
|---|---|---|---|
| Yêu cầu | Chốt hết từ đầu | Điều chỉnh sau mỗi vòng | Điều chỉnh theo dữ liệu từ production |
| Nhịp phát hành | Vài tháng tới một năm | Vài tuần | Bất cứ khi nào sẵn sàng, có thể nhiều lần mỗi ngày |
| Kiểm thử | Một giai đoạn riêng ở gần cuối | Trong từng vòng | Tự động ở mỗi thay đổi |
| Ai vận hành | Đội Ops, sau khi bàn giao | Thường vẫn là đội Ops | Dev và Ops cùng theo sát |
| Hợp với | Yêu cầu ổn định, ràng buộc chặt về pháp lý, hợp đồng | Sản phẩm cần thử và sửa liên tục | Dịch vụ chạy 24/7, thay đổi thường xuyên |

> [!NOTE]
> DevOps không thay thế Agile. Agile giúp **làm đúng thứ cần làm**, DevOps giúp thứ đó **tới tay người dùng và chạy ổn**.

### Vòng đời tám giai đoạn

```mermaid
flowchart LR
  P[Plan] --> C[Code] --> B[Build] --> T[Test] --> R[Release] --> D[Deploy] --> O[Operate] --> M[Monitor]
  M -->|"Số liệu cho vòng sau"| P
```

| Giai đoạn | Việc chính | Đầu ra | Công cụ thường gặp |
|---|---|---|---|
| Plan | Chọn việc ưu tiên, làm rõ thế nào là xong | Ticket có tiêu chí rõ ràng | Jira, Confluence |
| Code | Viết code, review chéo qua pull request | Commit trên nhánh chính | Git, GitHub, GitLab |
| Build | Biên dịch, đóng gói cùng thư viện | Artifact hoặc container image | Maven, Gradle, Docker |
| Test | Chạy unit, integration, security test | Báo cáo đạt hay không đạt | JUnit, Selenium |
| Release | Gắn phiên bản, ghi lại thay đổi | Bản phát hành có số version | Jenkins, GitHub Actions |
| Deploy | Đưa đúng bản đã test lên môi trường | Phiên bản mới đang chạy | Kubernetes, Argo CD, Ansible |
| Operate | Mở rộng, xử lý sự cố, canh chi phí cloud | Dịch vụ ổn định, runbook | Terraform, Ansible |
| Monitor | Theo dõi hệ thống và hành vi người dùng | Số liệu để quay lại bước Plan | Prometheus, Grafana, Datadog |

### CI và hai chữ CD khác nhau ở chỗ dừng

| | Dừng ở đâu | Ai quyết định lên production |
|---|---|---|
| **Continuous Integration (CI)** | Code gộp vào nhánh chính thường xuyên, mỗi lần đều được build và test | Chưa bàn tới |
| **Continuous Delivery (CD)** | Bản nào qua được pipeline cũng sẵn sàng lên production | Con người bấm duyệt |
| **Continuous Deployment (cũng là CD)** | Test xanh là lên production luôn | Pipeline tự làm |

> [!TIP]
> Nên đi từ trên xuống: làm chắc CI trước. Continuous Deployment khi chưa có test tốt chỉ giúp lỗi tới tay người dùng nhanh hơn.

### Một pipeline CI chỉ cần chừng này dòng

File `.github/workflows/ci.yml`:

```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm ci
      - run: npm test
      - run: >
          docker build
          -t shop-api:${{ github.sha }} .
```

1. **Khi nào chạy.** Có pull request, hoặc có code mới vào `main`.
2. **Chạy ở đâu.** Một máy Ubuntu sạch, tạo mới mỗi lần, nên hết chuyện "máy em vẫn chạy".
3. **Kiểm tra.** Test đỏ thì dừng tại đây, các bước sau không chạy.
4. **Đóng gói.** Tag image bằng mã commit để luôn biết bản này sinh ra từ dòng code nào.

Giữ pipeline chạy trong khoảng 10 phút. Lâu quá thì mọi người sẽ gộp code mà không chờ kết quả.

### Năm con số cho biết nhóm có đang tốt lên

| Chỉ số DORA | Thuộc nhóm | Trả lời câu hỏi |
|---|---|---|
| Change lead time | Tốc độ | Từ lúc commit tới lúc chạy trên production mất bao lâu? |
| Deployment frequency | Tốc độ | Bao lâu thì lên production một lần? |
| Recovery time | Tốc độ | Một lần deploy bị lỗi thì mất bao lâu để chạy lại bình thường? |
| Change fail rate | Độ bất ổn | Bao nhiêu phần trăm lần deploy phải can thiệp ngay, như rollback hoặc vá gấp? |
| Deployment rework rate | Độ bất ổn | Bao nhiêu phần trăm lần deploy ngoài kế hoạch, chỉ để xử lý sự cố? |

Theo nghiên cứu của DORA, nhóm làm tốt thường tốt ở cả hai mặt. Hãy so với chính mình tháng trước, đừng dùng số này để xếp hạng các nhóm.

## 3. Kiến trúc và hạ tầng

*Slide trang 17 đến 23*

### Bốn dòng tiến hóa cùng dẫn tới Cloud Native

| | Trước đây | Chuyển tiếp | Phổ biến hiện nay |
|---|---|---|---|
| Quy trình | Waterfall | Agile | **DevOps** |
| Kiến trúc | Monolith | SOA | **Microservices** |
| Đóng gói | Physical server | Virtual machine | **Container** |
| Hạ tầng | Phòng máy riêng | Data center thuê | **Cloud platform** |

Cột cuối chính là Cloud Native: microservices, đóng trong container, chạy trên cloud, và vận hành theo cách DevOps.

### Monolith, SOA, Microservices

- **Monolith:** một khối, dễ bắt đầu, dễ debug. Khi lớn dần, sửa một dòng cũng phải deploy lại cả khối.
- **SOA:** dùng lại được service, nhưng Enterprise Service Bus dễ thành điểm nghẽn mà ai cũng phụ thuộc.
- **Microservices:** mỗi nhóm tự deploy phần mình. Đổi lại phải lo network, theo dõi lỗi và dữ liệu phân tán.

> [!TIP]
> Monolith không lỗi thời. Với nhóm nhỏ và sản phẩm mới, nó thường là lựa chọn hợp lý. Hãy tách khi có lý do cụ thể.

### Virtual machine hay container?

| | Virtual machine | Container |
|---|---|---|
| Kernel | Mỗi máy ảo có kernel riêng | Dùng chung kernel của máy chủ |
| Kích thước | Thường tính bằng GB | Thường từ vài chục tới vài trăm MB |
| Khởi động | Hàng chục giây tới vài phút | Thường dưới vài giây |
| Mức cách ly | Mạnh, tách ở tầng phần cứng ảo | Nhẹ hơn, tách ở tầng tiến trình |
| Hợp với | Cần hệ điều hành khác, cần cách ly chặt, ứng dụng cũ | Microservices, CI/CD, tăng giảm số bản chạy liên tục |

Hai thứ hay đi cùng nhau: phần lớn cluster Kubernetes trên cloud chạy container bên trong các máy ảo.

> [!NOTE]
> Đừng nhầm vai. **containerd** là runtime chạy container trên một máy. **Docker** là bộ công cụ để build và chạy container. **Kubernetes** không tự chạy container, nó điều phối runtime trên nhiều máy.

### Càng đi về phía SaaS, bạn càng ít phải tự quản lý

| Mô hình | Ví dụ | Bạn lo | Nhà cung cấp lo |
|---|---|---|---|
| On-premises | Phòng máy của công ty | Tất cả | Không có |
| IaaS | Amazon EC2, Compute Engine | Từ hệ điều hành trở lên | Ảo hóa, máy chủ, lưu trữ, mạng |
| PaaS | Heroku, App Engine | Ứng dụng, dữ liệu, phân quyền | Từ middleware trở xuống |
| SaaS | Gmail, Microsoft 365 | Dữ liệu, phân quyền | Phần còn lại |

> [!WARNING]
> Dữ liệu và phân quyền truy cập luôn là phần của bạn. Nhà cung cấp không đỡ được chuyện lộ mật khẩu hay mở nhầm quyền công khai.

### Infrastructure as Code

Thay vì bấm chuột trên giao diện web, bạn mô tả hạ tầng mong muốn trong file, công cụ sẽ tạo đúng như vậy. Nhờ đó hạ tầng **lặp lại được**, **có lịch sử** trong Git, **review được** qua pull request, và **dựng lại nhanh** khi mất cả môi trường.

Một đoạn `main.tf` tạo ba web server giống hệt nhau (chỉ minh họa, cần thêm provider và biến `ami_id` mới chạy được):

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index + 1}"
  }
}
```

`terraform plan` cho xem trước sẽ đổi gì, `terraform apply` hỏi lại rồi mới làm.

## 4. Công cụ và hệ sinh thái

*Slide trang 24 đến 29*

### Nhớ câu hỏi trước, tên công cụ sau

| Nhóm | Câu hỏi nó trả lời | Công cụ |
|---|---|---|
| Source code | Ai đổi gì, quay lại bản cũ thế nào? | Git, GitHub, GitLab |
| CI/CD | Ai chạy build, test, deploy thay mình? | Jenkins, GitHub Actions, GitLab CI, Argo CD |
| Chất lượng | Thay đổi này có làm hỏng gì không? | JUnit, Selenium, SonarQube |
| Artifact | Bản build cất ở đâu, lấy lại ra sao? | Artifactory, Nexus, Harbor |
| Container | Đóng gói và chạy ở nhiều máy thế nào? | Docker, containerd, Kubernetes |
| Hạ tầng | Tạo và cấu hình server mà không làm tay? | Terraform, Ansible, Puppet, Chef |
| Observability | Hệ thống có khỏe không, đau ở đâu? | Prometheus, Grafana, Elastic, Splunk |
| Bảo mật | Mật khẩu cất ở đâu, có lỗ hổng không? | Vault, Trivy |

CNCF Landscape là bản đồ đầy đủ với hàng trăm cái tên. Hãy dùng nó để tra cứu, không ai học hết cả.

### Metrics báo có chuyện, traces chỉ chỗ, logs nói lý do

- **Metrics:** có chuyện gì không? Ví dụ 14:12, thời gian phản hồi vượt ngưỡng, cảnh báo gửi đi.
- **Traces:** chậm ở đâu? Request mất 1,9 giây, phần lớn nằm ở service inventory.
- **Logs:** vì sao? Bản v2.4.1 vừa deploy làm cạn kết nối database.

**Monitoring** trả lời những câu hỏi bạn đã biết trước. **Observability** giúp trả lời cả câu hỏi chưa ai nghĩ tới, nhờ nối được ba loại tín hiệu với nhau.

> [!WARNING]
> Chỉ nên cảnh báo khi cần người hành động. Cảnh báo kêu cả ngày thì tới lúc có chuyện thật sẽ không còn ai để ý.

### Ráp lại: một bản sửa lỗi đi hết vòng lặp

| Giờ | Bước | Chuyện gì xảy ra |
|---|---|---|
| 09:00 | Plan | Khách báo mã giảm giá tính sai. Tạo ticket, ghi rõ cách tái hiện. |
| 09:20 | Code | Viết test bắt đúng lỗi trước, rồi mới sửa. Đổi 12 dòng code. |
| 09:50 | Review | Mở pull request nhỏ, đồng đội đọc xong trong 10 phút. |
| 10:05 | Build, Test | Pipeline tự chạy: build image, 800 test, quét lỗ hổng. |
| 10:15 | Staging | Image vừa build được đưa lên staging, kiểm tra luồng mua hàng. |
| 10:30 | Deploy | Mở cho 10% người dùng trước, ổn thì tăng dần lên 100%. |
| 11:00 | Monitor | Tỷ lệ lỗi về mức cũ. Đóng ticket và báo lại cho khách. |

Hai tiếng, không ai phải thức đêm. Có được vậy là nhờ thay đổi nhỏ, test tự động và theo dõi sát sau khi deploy. *(Số liệu minh họa.)*

### Lộ trình 8 module

DevOps Fundamentals → Linux → Cloud và IaC → Docker, Kubernetes → Git → CI/CD → Observability → System Architecture. Git nằm ở module 5 nhưng nên dùng ngay từ hôm nay: cứ tạo một repo và lưu mọi ghi chú, script bạn viết trong lúc học.

## Những điều đáng nhớ

1. **DevOps bắt đầu từ con người.** Dev và Ops chung một mục tiêu. Công cụ đến sau.
2. **Thay đổi nhỏ và thường xuyên.** Càng nhỏ càng dễ test, dễ tìm lỗi, dễ rollback.
3. **CI trước, CD sau.** Có test đáng tin rồi mới tính chuyện tự động lên production.
4. **Tốc độ và ổn định đi cùng nhau.** Đo cả hai để biết mình có đang tốt lên.
5. **Container đóng gói, Kubernetes điều phối.** Hai việc khác nhau, bổ sung cho nhau.
6. **Hạ tầng cũng là code.** Viết ra file, đưa vào Git, review như mọi thay đổi khác.

## Câu hỏi tự kiểm tra

1. Vì sao phát hành dồn cục lại rủi ro hơn phát hành nhỏ?
2. Continuous Delivery khác Continuous Deployment ở điểm nào?
3. Vì sao container khởi động nhanh hơn máy ảo?
4. Dùng PaaS thì bạn còn phải lo những gì?
5. Trang web chậm bất thường, bạn xem metrics, traces hay logs trước?

**Tiếp theo:** làm [Lab & Quiz của Module 1](../labs/01-devops-fundamentals-lab-quiz.md), rồi sang [Module 2: Linux](../../02-linux/README.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
