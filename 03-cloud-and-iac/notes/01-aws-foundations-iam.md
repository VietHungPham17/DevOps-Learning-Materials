# Bài 01: Nền tảng AWS và IAM

> Xem bản trình chiếu có sơ đồ đầy đủ: [01-aws-foundations-iam.pdf](../slides/01-aws-foundations-iam.pdf) | Thực hành: [Lab & Quiz](../labs/01-02-aws-iam-network-compute-lab-quiz.md) | [Mục lục Module 3](../README.md)

Mở tài khoản mà không sợ hóa đơn, biết ai được làm gì, và đọc hiểu lỗi AccessDenied. Bạn chỉ cần biết dùng terminal, chưa có tài khoản AWS cũng đọc được.

Số tài khoản, ID máy và email trong bài đều là ví dụ. Giá và chính sách cập nhật tháng 12/2026.

## 1. Cloud là đi thuê

*Slide trang 3 đến 8*

### Trả theo mức dùng nghĩa là gì

Mua máy thì sức chứa đứng yên cả năm: ngày thường bỏ không, ngày giảm giá lại thiếu. Thuê theo giờ thì số máy tăng giảm theo khách.

- Máy Linux tính tiền theo giây, ổ đĩa tính theo GB mỗi tháng, load balancer tính theo giờ cộng lượng dùng.
- Tạo và xóa đều bằng API, thêm một server mất khoảng một phút.

> [!WARNING]
> Quên xóa là vẫn tính tiền. Một thứ chạy cả tháng là **730 giờ**, nên 0,06 USD mỗi giờ thành khoảng 44 USD mỗi tháng.

### Region, Availability Zone, edge location

| Khái niệm | Là gì | Cần nhớ |
|---|---|---|
| **Region** | Một vùng địa lý, ví dụ `ap-southeast-1` ở Singapore | Độc lập với nhau. Console đang mở Tokyo thì không hiện máy ở Singapore |
| **Availability Zone (AZ)** | Một hoặc nhiều trung tâm dữ liệu, có điện và mạng riêng | Đặt hai máy ở hai AZ: một AZ mất điện, máy kia vẫn nhận khách |
| **Edge location** | Điểm gần khách, có ở Hà Nội và TP.HCM | CloudFront giữ bản sao ảnh, file tĩnh tại đây. Server vẫn nằm trong Region |

### Từ Việt Nam nên chọn Region nào

| Lựa chọn | Được gì | Đổi lại |
|---|---|---|
| **Singapore** `ap-southeast-1` | Gần, đủ dịch vụ, nhiều công ty Việt Nam dùng | t3.micro 0,0132 USD mỗi giờ, ở Mỹ là 0,0104 |
| **Local Zone Hà Nội** `ap-southeast-1-han-1a` | Mở từ tháng 6/2026, rất gần khách, dữ liệu trong nước | Chỉ có một phần dịch vụ và loại máy, phải bật riêng |
| **Thái Lan, Malaysia** `ap-southeast-7`, `-5` | Cũng gần, thêm chỗ dự phòng | Region mới, phải bật trước khi dùng, thiếu vài dịch vụ |
| **Bắc Virginia** `us-east-1` | Giá thấp, tính năng mới thường có trước | Mỗi lượt đi về mất khoảng 200 ms trở lên |

Hỏi theo thứ tự: luật có bắt dữ liệu nằm ở đâu không, khách ở đâu, dịch vụ cần dùng đã có ở đó chưa, rồi mới tới giá. Cả khóa này dùng `ap-southeast-1`.

### Trách nhiệm chia sẻ

| | EC2 (thuê máy) | RDS (thuê database) | Lambda (đưa code) |
|---|---|---|---|
| Dữ liệu, ai được truy cập | **Bạn** | **Bạn** | **Bạn** |
| Code hoặc câu lệnh | **Bạn** | **Bạn** | **Bạn** |
| Runtime, phần mềm database | **Bạn** | AWS | AWS |
| Vá hệ điều hành | **Bạn** | AWS | AWS |
| Máy chủ, ổ đĩa, tòa nhà, điện | AWS | AWS | AWS |

Thuê càng trọn gói, bạn lo càng ít. Nhưng hàng đầu tiên luôn là của bạn: để lộ khóa hay mở kho dữ liệu cho cả Internet thì AWS không gánh thay được.

### Bản đồ dịch vụ theo câu hỏi

| Bạn đang cần | Dịch vụ thử trước | Học ở |
|---|---|---|
| Ai được làm gì trong tài khoản? | IAM, IAM Identity Center | Bài này |
| Một máy Linux để cài gì tùy ý | EC2, ổ đĩa EBS | Bài 02 |
| Mạng riêng, chỉ mở đúng cửa cần mở | VPC, security group | Bài 02 |
| Chia tải và tự thêm máy khi đông | Elastic Load Balancing, Auto Scaling | Bài 02 |
| Chỗ để ảnh, bản backup, file tĩnh | S3, CloudFront | Bài 03 |
| Database mà không tự cài, tự backup | RDS, Aurora, DynamoDB | Bài 03 |
| Chạy container không phải chăm máy | ECS với Fargate, ECR | Bài 04 |
| Chạy một hàm khi có sự kiện | Lambda | Bài 04 |
| Xem log, số đo và nhận cảnh báo | CloudWatch | Module 7 |

## 2. Mở tài khoản cho an toàn

*Slide trang 9 đến 12*

### Khóa root lại

1. **Đăng ký kiểu Advanced.** Kiểu đăng ký mới đơn giản hơn nhưng không cho chọn Region và không có root, sẽ không theo được khóa này.
2. **Bật MFA cho root.** AWS bắt buộc trong vòng 14 ngày đầu. Nên gắn hai thiết bị, phòng khi mất điện thoại.
3. **Không tạo access key cho root.** Thấy có sẵn thì xóa.
4. **Tạo một người dùng quản trị** có MFA riêng, rồi đăng xuất root.

Chỉ dùng lại root khi đổi email hoặc mật khẩu tài khoản, cho phép người dùng IAM xem hóa đơn, lấy lại quyền khi lỡ khóa hết mọi người, hoặc đóng tài khoản.

### Gói miễn phí hiện nay

Áp dụng cho tài khoản mở từ 15/07/2025. Khách mới nhận 100 USD credit, làm thêm vài hoạt động hướng dẫn thì được tối đa 100 USD nữa.

| | Free plan | Paid plan |
|---|---|---|
| Bị trừ tiền thật | Không | Có, sau khi hết credit |
| Thời hạn | 6 tháng, hoặc tới khi hết credit | Credit hết hạn sau 12 tháng kể từ ngày mở tài khoản |
| Hết hạn thì sao | Tài khoản đóng, giữ dữ liệu khoảng 3 tháng để kịp nâng lên Paid | Tiếp tục trả theo mức dùng |
| Hợp với | Người học | Hệ thống thật |

> [!NOTE]
> Hướng dẫn cũ nói "750 giờ t2.micro miễn phí trong 12 tháng" là luật trước đó. Tham gia AWS Organizations sẽ tự chuyển Free plan sang Paid.

### Budget báo, không tắt máy

- Đặt một budget 5 USD, email ở mốc 20% và 80%. Theo dõi bằng budget không mất tiền.
- Số liệu cập nhật ít nhất mỗi ngày một lần, nên email có thể tới trễ.
- Mặc định budget trừ credit, nên hiện 0 đồng trong lúc credit đang cạn dần. Lab 1 chỉnh chỗ này.
- Vượt budget thì máy **vẫn chạy**, tiền vẫn tăng. Bạn phải tự xóa.

## 3. IAM: ai được làm gì

*Slide trang 13 đến 20*

Bấm nút trên Console, gõ AWS CLI hay chạy Terraform đều tạo ra một request tới API. Request nào cũng bị hỏi hai câu:

1. **Bạn là ai?** Kiểm chữ ký. Sai ở đây là chuyện đăng nhập.
2. **Có được phép không?** Đọc các policy, nhìn vào bốn thứ: principal (ai), action (làm gì), resource (lên thứ nào), condition (trong hoàn cảnh nào). Sai ở đây là chuyện quyền.

### User, group, role, policy

| | Là gì | Giữ gì trong tay | Dùng cho |
|---|---|---|---|
| **User** | Người ở lâu | Mật khẩu, có thể có access key, không tự hết hạn | Tài khoản cá nhân để học, chỉ vài người |
| **Group** | Nhóm user | Không có gì | Gắn policy một chỗ cho nhiều người |
| **Role** | Vai mượn rồi trả | Không có gì, lúc mượn mới nhận credential tạm | Máy EC2, pipeline, người từ tài khoản khác |
| **Policy** | Tờ giấy ghi quyền | | Gắn vào group, role hoặc tài nguyên |

Role có thêm **trust policy**, ghi ai được mượn nó.

### Đọc một policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"],
      "Resource": "arn:aws:ec2:ap-southeast-1:*:instance/*",
      "Condition": {
        "StringEquals": { "aws:ResourceTag/Project": "shop-api" }
      }
    },
    {
      "Effect": "Deny",
      "Action": "ec2:TerminateInstances",
      "Resource": "*"
    }
  ]
}
```

Đọc thành lời: được bật và tắt máy EC2 ở Singapore, chỉ những máy có tag `Project=shop-api`. Cấm xóa mọi máy, dù policy khác có cho. `Version` là phiên bản của cú pháp, cứ để nguyên 2012-10-17.

### AWS quyết định thế nào

```mermaid
flowchart LR
  R[Request] --> D{Có câu Deny khớp?}
  D -- có --> X[Chặn: explicit deny]
  D -- không --> G{Rào chung cho qua?}
  G -- không --> N[Chặn: implicit deny]
  G -- có --> A{Có câu Allow khớp?}
  A -- không --> N
  A -- có --> Y[Cho phép]
```

- **Mặc định là cấm.** Một câu Deny thắng mọi câu Allow, dù bạn là admin.
- **Rào chung** là service control policy ở cấp công ty, hoặc permissions boundary trên từng user, role. Rào chỉ giới hạn, không tự cho thêm quyền.
- **Policy nằm ở hai nơi:** gắn vào người (identity-based) hoặc gắn vào tài nguyên như bucket S3 (resource-based). Cùng tài khoản thì một bên cho phép thường là đủ. Khác tài khoản thì cần cả hai bên.

### Credential tạm thời

Access key dài hạn (bắt đầu bằng `AKIA`) bị lộ thì dùng được tới khi có người phát hiện và xóa. Credential tạm (bắt đầu bằng `ASIA`, kèm session token) tự hết hạn. Máy EC2 gắn role thì CLI và SDK trên máy tự lấy, tự đổi, bạn không chép khóa vào đâu cả.

> [!WARNING]
> Lỡ đẩy access key lên GitHub? **Vô hiệu hóa key trên AWS trước**, rồi mới dọn Git. Có bot quét repo công khai liên tục.

### Quyền tối thiểu

1. **Viết việc ra trước:** "Bạn an cần xem máy và bật tắt máy của shop-api ở Singapore."
2. **Thử trước khi giao:** IAM Access Analyzer bắt lỗi viết sai, IAM policy simulator trả lời được chặn hay được cho.
3. **Quay lại cắt bớt:** quyền ba tháng không ai dùng thì bỏ.

| Viết kiểu này | Rủi ro | Đổi thành |
|---|---|---|
| `"Action": "*"`, `"Resource": "*"` | Một khóa lộ là mất cả tài khoản | Vài action cụ thể, giới hạn Region và tag |
| Gắn AdministratorAccess cho pipeline | Ai sửa được pipeline là thành admin | Role riêng, chỉ đủ quyền deploy |
| Cho `iam:*` "để khỏi vướng" | Tự cấp thêm quyền cho mình được | Tách quyền quản lý IAM, đặt permissions boundary |

### Công ty nhiều người: IAM Identity Center

Người dùng đăng nhập một cửa có MFA, rồi nhận quyền khác nhau ở từng tài khoản AWS (dev, staging, prod) qua **permission set**. Người nghỉ việc thì khóa một chỗ là mất quyền ở mọi nơi. Học một mình thì chưa cần: Lab 1 dùng một user IAM có MFA.

## 4. Dùng AWS hằng ngày

*Slide trang 21 đến 26*

### Đăng nhập AWS CLI

```bash
aws --version
aws login
aws sts get-caller-identity
```

`aws login` cần CLI từ bản 2.32.0. Nó mở trình duyệt, bạn đăng nhập như vào Console, CLI nhận credential tạm và tự đổi khoảng 15 phút một lần, phiên dài nhất 12 giờ. Máy không có trình duyệt thì dùng `aws login --remote`. Xong việc thì `aws logout`. Người dùng IAM cần policy có sẵn `SignInLocalDevelopmentAccess`, người có quyền admin thì đã đủ.

| Lệnh chạy ở | Dùng | Vì sao |
|---|---|---|
| Laptop, tài khoản cá nhân | `aws login` | Không để lại khóa dài hạn trên máy |
| Laptop, công ty có Identity Center | `aws configure sso` một lần, rồi `aws sso login` | Mỗi tài khoản một profile |
| Trên máy EC2, trong container AWS | Gắn role | CLI và SDK tự lấy credential tạm |
| GitHub Actions, GitLab CI | Mượn role qua OIDC | Không phải cất khóa trong CI. Học ở Module 6 |
| Chỗ không có cách nào ở trên | Access key của một user riêng, quyền rất hẹp | Lựa chọn cuối cùng, phải có lịch đổi khóa |

> [!TIP]
> Đăng nhập rồi mà `get-caller-identity` ra người khác? Biến môi trường `AWS_ACCESS_KEY_ID` đứng trước profile, xem biến này trước.

### Tag và CloudTrail

- **Tag** là nhãn `Key=Value` dán lên tài nguyên, ví dụ `Project=shop-api`. Dùng để lọc, tách hóa đơn (sau khi bật cost allocation tag) và làm điều kiện trong policy. `Project` và `project` là hai tag khác nhau.
- **CloudTrail** ghi mọi lời gọi API quản trị: ai, lúc nào, từ IP nào. Event history có sẵn, miễn phí, giữ khoảng 3 tháng, xem theo từng Region. Muốn giữ lâu hơn thì tạo trail ghi vào S3. Việc của IAM được ghi ở `us-east-1`.

Máy biến mất mà không ai nhận thì lọc Event name = `TerminateInstances`.

### Đọc lỗi AccessDenied

```text
User: arn:aws:sts::111122223333:assumed-role/shop-dev/an
is not authorized to perform: iam:ListUsers
on resource: arn:aws:iam::111122223333:user/
because no identity-based policy allows the iam:ListUsers action
```

Bốn dòng trả lời bốn câu: ai đang gọi, muốn làm gì, lên thứ nào, vì sao bị chặn.

| Chữ cuối câu là | Nghĩa là | Làm gì |
|---|---|---|
| no identity-based policy allows | Chưa ai cho | Thêm Allow cho đúng action và ARN |
| with an explicit deny in… | Có câu Deny đang chặn | Thêm Allow cũng vô ích, tìm câu Deny |
| no permissions boundary allows | Bị rào chặn | Mở rào, hoặc hỏi người đặt rào |
| no role trust policy allows the sts:AssumeRole | Không được mượn role | Sửa trust policy của role |

Vẫn chưa ra thì đi theo thứ tự:

1. **Mình đang là ai?** `aws sts get-caller-identity`.
2. **Đúng Region chưa?**
3. **So action và ARN trong lỗi với policy.** Hay sai: thiếu `/*`, sai số tài khoản, sai tag.
4. **Có câu Deny nào không?** Xem cả policy của group, rào chung và policy trên tài nguyên.
5. **Vừa sửa xong?** Đợi một lát, IAM cần thời gian để lan ra các Region.

Thử quyền mà không chạm vào máy nào:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/shop-dev \
  --action-names ec2:TerminateInstances \
  --query 'EvaluationResults[].EvalDecision'
```

EC2 gọi lỗi này là `UnauthorizedOperation` và hay kèm một chuỗi mã hóa dài, giải bằng `aws sts decode-authorization-message`.

> [!WARNING]
> Đừng gắn AdministratorAccess "cho chạy đã rồi tính". Thường thì không ai quay lại gỡ nó ra.

## Những điều đáng nhớ

1. **Trả theo mức dùng, kể cả khi quên.** Một tháng có 730 giờ. Xóa sạch sau mỗi buổi lab.
2. **Hai AZ cho thứ quan trọng.** Region là một vùng, AZ là các trung tâm dữ liệu tách nhau.
3. **Root chỉ dùng vài lần.** Bật MFA, không tạo access key, rồi cất đi.
4. **Mặc định là cấm.** Phải có Allow. Một câu Deny thắng mọi Allow.
5. **Ưu tiên credential tạm thời.** Người dùng `aws login` hoặc SSO, máy dùng role.
6. **Đọc hết câu AccessDenied.** Ai, làm gì, lên thứ nào, vì sao.

## Câu hỏi tự kiểm tra

1. Vì sao nên đặt hai máy ở hai AZ thay vì cùng một AZ?
2. Budget 5 USD đã vượt mốc. Máy của bạn có bị tắt không?
3. Policy A cho phép xóa máy, policy B cấm. Kết quả là gì?
4. Máy EC2 cần đọc file trên S3. Bạn đưa quyền cho nó bằng cách nào?
5. Lỗi ghi "explicit deny". Vì sao thêm Allow không giúp được?

**Tiếp theo:** làm Lab 1 trong [Lab & Quiz Bài 01-02](../labs/01-02-aws-iam-network-compute-lab-quiz.md) để có tài khoản an toàn, rồi sang [Bài 02: Mạng và máy chủ trên AWS](02-aws-network-compute.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
