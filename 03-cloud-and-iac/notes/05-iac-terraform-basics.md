# Bài 05: Infrastructure as Code và Terraform căn bản

> Xem bản trình chiếu có sơ đồ đầy đủ: [05-iac-terraform-basics.pdf](../slides/05-iac-terraform-basics.pdf) | Thực hành: [Lab & Quiz](../labs/05-07-terraform-ansible-lab-quiz.md) | [Mục lục Module 3](../README.md)

Ở [Bài 02](02-aws-network-compute.md) bạn dựng mạng và máy chủ cho shop-api bằng một loạt lệnh AWS CLI. Muốn làm lại hay xóa đi, bạn phải tự viết thêm script. Bài này bạn viết ra **thứ mình muốn có**, còn công cụ lo phần tạo, sửa và xóa.

Nên học xong Bài 02 trước: VPC, subnet, security group và EC2 là những thứ sẽ được viết thành code ở đây.

## 1. Vì sao viết hạ tầng thành code

*Slide trang 3 đến 7*

Bấm tay trên Console nhanh ở lần đầu. Vài tuần sau, môi trường dev và prod đã khác nhau mà không ai nhớ ai đổi gì. **Infrastructure as Code (IaC)** là mô tả server, mạng, quyền bằng file văn bản, cất trong Git, rồi để công cụ tạo ra đúng như vậy. Bạn được ngay ba thứ: xem lại ai đổi gì, nhờ người khác duyệt trước khi đổi, và dựng thêm một môi trường giống hệt trong vài phút.

Console vẫn có ích để tìm hiểu dịch vụ, xem biểu đồ, xem log. Thứ cần tránh là tạo và sửa hạ tầng dùng lâu dài bằng tay.

### Khai báo và mệnh lệnh

| | Mệnh lệnh (script CLI) | Khai báo (Terraform) |
|---|---|---|
| Bạn viết | Từng bước phải làm | Trạng thái cuối muốn có |
| Chạy lại lần hai | Tạo thêm một VPC nữa | Không làm gì |
| Xóa | Tự viết script dọn dẹp | `terraform destroy` |

"Chạy bao nhiêu lần cũng ra một kết quả" gọi là **idempotent**. Bạn sẽ gặp lại từ này ở [Bài 07](07-ansible-configuration-management.md).

### Năm công cụ hay gặp

| Công cụ | Viết bằng | Dùng cho | Giấy phép | Hợp khi |
|---|---|---|---|---|
| Terraform | HCL | AWS, GCP, Azure, GitHub, Cloudflare... | BSL 1.1 | Nhiều nền tảng, nhiều tài liệu |
| OpenTofu | HCL | Như Terraform | MPL 2.0 | Cần công cụ mã nguồn mở do cộng đồng quản |
| CloudFormation | YAML, JSON | AWS | Dịch vụ của AWS | Chỉ dùng AWS, không muốn tự giữ state |
| AWS CDK | TypeScript, Python, Java... | AWS | Apache 2.0 | Nhóm lập trình muốn viết bằng ngôn ngữ quen |
| Pulumi | TypeScript, Python, Go... | Nhiều nền tảng | Apache 2.0 | Cần nhiều logic |

> [!WARNING]
> CDK for Terraform (CDKTF) là thứ khác với AWS CDK, và đã ngừng phát triển từ 10/12/2025. Đừng bắt đầu dự án mới theo nó.

### Terraform và OpenTofu

Tháng 8/2023, Terraform đổi từ MPL 2.0 sang BSL 1.1. Cộng đồng tách ra OpenTofu, giữ MPL 2.0. Với người dùng bình thường, BSL không cấm bạn dùng Terraform quản hạ tầng của công ty mình, kể cả production. Thứ bị cấm là đem nó làm sản phẩm cạnh tranh với bản trả phí của hãng. Khóa này dùng lệnh `terraform`. Hầu hết code chạy được với OpenTofu bằng lệnh `tofu`, nhưng mỗi dự án nên chọn một công cụ và giữ nguyên.

## 2. Những mảnh ghép trong một file .tf

*Slide trang 8 đến 14*

```mermaid
flowchart LR
  F[File .tf] --> C[Terraform Core]
  S[(State)] <--> C
  C --> P[provider aws] <--> A[API của AWS]
  C --> L[provider local] <--> M[File trên máy]
```

**Core** lo so sánh và xếp thứ tự. **Provider** là plugin tải riêng, biết gọi API của từng nơi. Đăng nhập AWS thì dùng chung cách với AWS CLI (`aws login`), đừng viết access key vào file.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.23"
    }
  }
}

provider "aws" {
  region = "ap-southeast-1"
}
```

### Đọc một khối resource

```hcl
resource "aws_vpc" "this" {
  cidr_block = "10.20.0.0/16"
  tags       = { Name = "shop-vpc" }
}

resource "aws_subnet" "public_a" {
  vpc_id            = aws_vpc.this.id
  cidr_block        = "10.20.0.0/24"
  availability_zone = "ap-southeast-1a"
}
```

- `aws_vpc` là loại, `this` là tên chỉ dùng trong code. Địa chỉ đầy đủ là `aws_vpc.this`.
- Các dòng bên trong là **argument**: điều bạn yêu cầu.
- `aws_vpc.this.id` chỉ có sau khi tạo VPC xong, nên Terraform biết phải tạo VPC trước.

### data: hỏi cái đã có

```hcl
data "aws_availability_zones" "this" {
  filter {
    name   = "opt-in-status"
    values = ["opt-in-not-required"]
  }
}

data "aws_ssm_parameter" "al2023" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}
```

`resource` tạo cái mới, `data` chỉ đọc. Mã AMI đổi theo Region và theo bản vá, nên hỏi lúc chạy thay vì chép số vào code.

### Biến, local, output

```hcl
variable "client_cidr" {
  description = "Dải IP được gọi shop-api"
  type        = string

  validation {
    condition     = can(cidrhost(var.client_cidr, 0)) && var.client_cidr != "0.0.0.0/0"
    error_message = "Phải là dải IP, không mở hết."
  }
}

output "public_ip" {
  value = aws_instance.this.public_ip
}
```

`local` là giá trị tính một lần, dùng nhiều chỗ. Khi một biến được đặt ở nhiều nơi, thứ tự từ mạnh tới yếu là: `-var` và `-var-file` trên dòng lệnh, file `*.auto.tfvars`, `terraform.tfvars`, biến môi trường `TF_VAR_tên`, rồi `default`.

`validation` chặn giá trị sai ngay lúc plan, trước khi chạm vào AWS. Khai `type` rõ ràng cũng là một lớp chặn.

### Lock file

`~> 6.23` cho phép từ 6.23 trở lên nhưng chưa tới 7.0. File `.terraform.lock.hcl` ghi đúng bản đã chọn và mã băm, để laptop của cả nhóm và máy CI dùng cùng một bản. Muốn lên bản mới thì chạy `terraform init -upgrade`, đọc plan, rồi commit lock file.

> [!TIP]
> Commit `.terraform.lock.hcl`. Đừng commit thư mục `.terraform/`.

## 3. Vòng đời: init, plan, apply, destroy

*Slide trang 15 đến 20*

| Lệnh | Làm gì | Đụng tới đồ thật |
|---|---|---|
| `terraform init` | Tải provider và module | Không |
| `terraform plan` | So code với thực tế, in việc sẽ làm | Chỉ đọc |
| `terraform apply` | Gọi API theo thứ tự, ghi state | Tạo, sửa, xóa |
| `terraform destroy` | Xóa mọi thứ có trong state | Xóa |

```bash
terraform init
terraform fmt
terraform validate
terraform plan -out=shop.tfplan
terraform apply shop.tfplan
terraform destroy
```

Lưu plan ra file rồi apply đúng file đó, để thứ được làm là thứ bạn đã đọc. File plan có thể chứa mật khẩu, đừng commit.

### Đọc plan

| Ký hiệu | Nghĩa | Phản ứng |
|:---:|---|---|
| `+` | Tạo mới | Yên tâm |
| `~` | Sửa tại chỗ | Thường yên tâm |
| `-/+` | Xóa rồi tạo lại | Dừng lại, đọc kỹ |
| `-` | Xóa | Dừng lại, đọc kỹ |

Đọc dòng tổng trước, ví dụ `Plan: 1 to add, 0 to change, 1 to destroy.` Gặp `-/+` thì tìm chữ `# forces replacement`: đó là thuộc tính buộc phải tạo lại. Với máy không giữ dữ liệu thì thay máy là bình thường, với database thì không.

### State

AWS không biết `aws_instance.this` là gì, nó chỉ biết `i-0abc123`. Terraform ghi cặp đó vào **state**, mặc định là file `terraform.tfstate`. Mỗi lần plan, Terraform hỏi lại AWS từng ID trong state rồi so với code.

```bash
terraform state list
terraform state show module.server.aws_instance.this
```

Mất state thì máy vẫn chạy, nhưng Terraform quên là mình đã tạo và sẽ đòi tạo lại từ đầu.

> [!WARNING]
> State chứa mật khẩu ở dạng ai cũng đọc được, kể cả khi output đã đánh dấu `sensitive`. Đã lỡ push lên GitHub thì đổi mật khẩu trước, dọn lịch sử Git sau.

`.gitignore` cho mọi thư mục Terraform:

```text
*.tfstate
*.tfstate.*
*.tfplan
*.auto.tfvars
.terraform/
```

## 4. Thứ tự, số lượng, và shop-api

*Slide trang 21 đến 27*

Dòng `vpc_id = aws_vpc.this.id` vừa lấy giá trị vừa nói "tạo VPC trước". Đó là **phụ thuộc ngầm**. Thứ tự khối trong file không ảnh hưởng. Chỉ dùng `depends_on` khi hai thứ liên quan ngoài đời mà code không nhắc tới nhau, và nhớ ghi chú vì sao.

### count và for_each

```hcl
resource "aws_subnet" "this" {
  for_each = {
    public-a  = "10.20.0.0/24"
    public-b  = "10.20.1.0/24"
    private-a = "10.20.10.0/24"
    private-b = "10.20.11.0/24"
  }

  vpc_id     = aws_vpc.this.id
  cidr_block = each.value
}
```

`count` định danh theo số thứ tự, bỏ một phần tử ở giữa là các phần tử sau bị thay. `for_each` định danh theo tên, bớt `public-b` chỉ xóa đúng `public-b`. `count` hợp với việc bật tắt: `count = var.bat ? 1 : 0`.

### Chia file

```text
lab2/
├── versions.tf
├── variables.tf
├── main.tf
├── outputs.tf
├── .terraform.lock.hcl
├── modules/
│   ├── network/
│   └── server/
└── tests/
    └── shop.tftest.hcl
```

Terraform đọc mọi file `.tf` trong một thư mục như một file lớn, nhưng không tự đọc thư mục con. `terraform fmt -recursive` canh lề, `terraform validate` bắt lỗi tên và kiểu mà không gọi AWS.

### Máy chủ cho shop-api

Bốn điều trong module `server` của [Lab 2](../labs/05-07-terraform-ansible-lab-quiz.md): máy nhận subnet từ module mạng, có role để vào bằng Session Manager (không mở port 22), đổi user data thì thay máy, và bắt buộc IMDSv2. Một lần apply dựng 16 thứ. Chạy thật tốn khoảng 0,02 USD mỗi giờ (t3.micro, một địa chỉ IPv4, ổ 8 GB). Xong thì `terraform destroy`.

### Lỗi hay gặp

| Bạn thấy | Thường là do | Thử cách này |
|---|---|---|
| `Inconsistent dependency lock file` | Đổi phiên bản provider mà chưa init lại | `terraform init -upgrade` |
| `No valid credential sources found` | Chưa đăng nhập AWS hoặc hết phiên | `aws login`, rồi `aws sts get-caller-identity` |
| `Reference to undeclared resource` | Gõ sai tên, hoặc thiếu `data.` | Đọc số dòng, chạy `validate` |
| `Invalid for_each argument` | Key phụ thuộc vào ID chưa có | Dùng tên đặt sẵn làm key |
| `Saved plan is stale` | State đã đổi sau khi lập plan | Lập plan mới |
| Apply dừng giữa chừng | Thiếu quyền, hết quota | Sửa nguyên nhân rồi apply lại |

Terraform không tự quay lui khi apply lỗi. Phần đã tạo vẫn ở đó và đã ghi vào state.

## Những điều đáng nhớ

- Viết đích đến, đừng viết từng bước.
- Đọc plan trước khi gõ `yes`. Tìm `destroy` và `forces replacement`.
- State là tài sản, cũng là bí mật.
- Dùng `for_each` cho thứ có tên.

## Câu hỏi tự kiểm tra

1. Vì sao đổi user data làm máy bị thay?
2. File nào của Terraform nên commit, file nào không?
3. Mất state thì máy trên AWS có mất không? Plan lần sau ra gì?

Tiếp theo: làm Lab 1 trong [Lab & Quiz](../labs/05-07-terraform-ansible-lab-quiz.md), rồi sang [Bài 06: Terraform nâng cao](06-terraform-advanced.md).

Thấy chỗ nào sai hoặc khó hiểu? [Mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) giúp nhé.
