# Bài 06: Terraform nâng cao

> Xem bản trình chiếu có sơ đồ đầy đủ: [06-terraform-advanced.pdf](../slides/06-terraform-advanced.pdf) | Thực hành: [Lab & Quiz](../labs/05-07-terraform-ansible-lab-quiz.md) | [Mục lục Module 3](../README.md)

Bài này đi từ một người, một laptop tới cả nhóm cùng sửa một hạ tầng. Nên làm xong Lab 1 của [Bài 05](05-iac-terraform-basics.md) trước.

## 1. State dùng chung cho cả nhóm

*Slide trang 3 đến 8*

State trên laptop thì chỉ một người làm được. Người khác chạy apply với state trống, Terraform đòi tạo lại mọi thứ. Cách giải quyết là đặt state ở **backend** dùng chung, trên AWS thường là S3.

```hcl
terraform {
  backend "s3" {
    bucket       = "shop-tfstate-111122223333"
    key          = "dev/app/terraform.tfstate"
    region       = "ap-southeast-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Đã có state trên máy thì thêm khối này rồi chạy `terraform init -migrate-state`. Khối backend không nhận biến.

### Khóa state

`use_lockfile` dùng khả năng "chỉ ghi khi file chưa có" của S3: người chạy trước tạo file `.tflock`, người sau bị từ chối. Không cần bảng DynamoDB nữa. Code cũ còn `dynamodb_table` thì khai cả hai cho tới khi mọi máy dùng Terraform từ 1.11, rồi bỏ DynamoDB. Trong CI thêm `-lock-timeout=5m` để chờ thay vì báo lỗi ngay.

### Bucket chứa state

Bucket phải có trước, nên dựng nó ở một thư mục riêng.

```hcl
resource "aws_s3_bucket" "state" {
  bucket = "shop-tfstate-111122223333"

  lifecycle {
    prevent_destroy = true
  }
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_public_access_block" "state" {
  bucket                  = aws_s3_bucket.state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

Ai đọc được bucket này là đọc được mọi mật khẩu trong state. Role chạy Terraform chỉ cần đọc, ghi file state và đọc, ghi, xóa file `.tflock`.

### Tách state

Tách theo môi trường là bắt buộc: một lệnh ở dev không được đụng tới prod. Tách theo lớp (`network`, `data`, `app`) khi plan bắt đầu chậm hoặc các phần đổi theo nhịp khác nhau.

| | Thư mục riêng | Workspace |
|---|---|---|
| State | Mỗi nơi một backend, một bộ quyền | Chung bucket, chung quyền |
| Đang ở đâu | Nhìn đường dẫn | Phải gõ lệnh |
| Hợp với | dev, staging, prod | Bản thử tạm |

Workspace không phải hàng rào bảo mật. Lớp `app` tìm VPC bằng tag, không cần đọc state của lớp `network`:

```hcl
data "aws_vpc" "shop" {
  tags = { Name = "shop-vpc" }
}
```

## 2. Module: gói lại để dùng nhiều lần

*Slide trang 9 đến 12*

Module giống một hàm: nhận `variable`, trả `output`. Thư mục nào có file `.tf` cũng là module, nơi bạn gõ lệnh gọi là **root module**.

```mermaid
flowchart LR
  I[name, cidr, zones] --> N[module.network]
  N -- "vpc_id, subnet_ids" --> S[module.server]
  C[client_cidr] --> S --> O[url, instance_id]
```

```hcl
module "network" {
  source = "./modules/network"
  name   = "shop-vpc"
  cidr   = "10.20.0.0/16"
  zones  = ["ap-southeast-1a", "ap-southeast-1b"]
}

module "server" {
  source    = "./modules/server"
  subnet_id = module.network.subnet_ids["public-a"]
}
```

Đoạn trên đã rút gọn, bản đủ tham số nằm trong Lab 2. Module tốt có ít biến, không đặt khối `provider` bên trong, trả kết quả theo tên, và không chỉ bọc một resource duy nhất.

### Ghim phiên bản

```hcl
module "network_git" {
  source = "git::https://github.com/ban/tf-network.git?ref=v1.4.0"
}

module "vpc_registry" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"
}
```

File lock chỉ ghi phiên bản provider, không ghi module. Tag Git vẫn dời được, muốn chắc thì ghi mã commit đầy đủ vào `ref`. Module của bên thứ ba chạy bằng quyền của bạn, hãy đọc code trước.

## 3. Đổi hạ tầng đang chạy mà không làm rơi

*Slide trang 13 đến 17*

### lifecycle

```hcl
resource "aws_instance" "this" {
  # ...

  lifecycle {
    create_before_destroy = true
    prevent_destroy       = true
    ignore_changes        = [ami]
  }
}
```

| Dòng | Tác dụng |
|---|---|
| `create_before_destroy` | Tạo cái mới xong mới xóa cái cũ, hai cái không được trùng tên |
| `prevent_destroy` | Plan nào đòi xóa đều báo lỗi |
| `ignore_changes` | Thôi so thuộc tính đó |

Xóa luôn khối resource thì `prevent_destroy` cũng mất theo. Với database, bật thêm deletion protection của AWS.

### import

```hcl
import {
  to = aws_s3_bucket.anh
  id = "shop-anh-111122223333"
}
```

Viết khối `import`, sinh code nháp bằng `terraform plan -generate-config-out=generated.tf`, sửa tới khi plan báo `1 to import, 0 to add, 0 to destroy`, rồi mới apply. Plan còn đòi `destroy` thì sửa code, đừng apply.

### moved và removed

```hcl
moved {
  from = local_file.env
  to   = local_file.config
}

removed {
  from = random_string.shop_code

  lifecycle {
    destroy = false
  }
}
```

Không có `moved`, đổi tên trong code bị hiểu là xóa cái cũ, tạo cái mới. `removed` cho Terraform thôi quản mà không xóa đồ thật. Mỗi Pull Request chỉ nên làm một việc: đổi cấu trúc code (plan 0, 0, 0) hoặc đổi hạ tầng.

### Drift

**Drift** là khi ngoài đời không còn giống code, ví dụ ai đó sửa tay trên Console. Ba cách xử lý: `apply` để trả về như code, sửa code cho khớp, hoặc `ignore_changes` nếu một hệ thống khác quản thuộc tính đó. Cho CI chạy `terraform plan -detailed-exitcode` theo lịch, mã thoát 2 nghĩa là có khác biệt. Terraform chỉ thấy thứ nằm trong state.

## 4. Bí mật, kiểm thử, chính sách

*Slide trang 18 đến 23*

| Cách khai | Hiện trên màn hình | Trong file plan | Trong state |
|---|---|---|---|
| Biến bình thường | Có | Có | Có |
| `sensitive = true` | Che | Có | Có |
| `ephemeral` đi với argument write-only | Che | Không | Không |

```hcl
ephemeral "random_password" "db" {
  length = 24
}

resource "aws_ssm_parameter" "db" {
  name             = "/shop/dev/db-password"
  type             = "SecureString"
  value_wo         = ephemeral.random_password.db.result
  value_wo_version = 1
}
```

`ephemeral` cần Terraform từ 1.10, argument đuôi `_wo` cần từ 1.11. Muốn đổi mật khẩu thì tăng `value_wo_version`.

### Bốn chỗ đặt điều kiện

| Chỗ | Lúc nào | Sai thì |
|---|---|---|
| `validation` | Lúc plan, kiểm đầu vào | Dừng, chưa làm gì |
| `precondition` | Trước khi tạo | Dừng trước khi tạo |
| `postcondition` | Ngay sau khi tạo | Dừng các bước sau |
| `check` | Cuối plan và apply | Chỉ cảnh báo |

```hcl
check "suc_khoe" {
  data "http" "health" {
    url = "${module.server.url}/health"
  }

  assert {
    condition     = data.http.health.status_code == 200
    error_message = "shop-api chưa trả lời."
  }
}
```

### terraform test

```hcl
mock_provider "aws" {}

run "chan_mo_cho_ca_internet" {
  command = plan

  module {
    source = "./modules/server"
  }

  variables {
    name        = "shop-api"
    vpc_id      = "vpc-0123456789abcdef0"
    subnet_id   = "subnet-0123456789abcdef0"
    client_cidr = "0.0.0.0/0"
  }

  expect_failures = [var.client_cidr]
}
```

`mock_provider` trả giá trị giả, không gọi AWS. Không ghi `command` thì mặc định là `apply`, với provider thật sẽ tạo đồ thật. Test với provider giả bắt được lỗi logic, không bắt được hết quota hay thiếu quyền.

### Quét bảo mật

```bash
trivy config --severity HIGH,CRITICAL .
checkov -d . --compact --quiet
```

Trên code Lab 2, Trivy báo `AWS-0104` vì security group cho máy đi ra mọi nơi. Lab cần đường ra để dùng Session Manager, nên nếu chấp nhận thì ghi `#trivy:ignore:AWS-0104` kèm lý do. tfsec đã gộp vào Trivy. TFLint bắt loại lỗi khác, ví dụ loại máy không tồn tại.

> [!WARNING]
> Tháng 3/2026, bản phát hành và GitHub Action của Trivy bị chèn mã lấy cắp secret. Hãy ghim phiên bản, ghim action bằng mã commit, và chạy công cụ quét ở job không có quyền ghi.

### Policy as code

```rego
package main
import rego.v1

deny contains msg if {
    some r in input.resource_changes
    r.type == "aws_instance"
    not r.change.after.instance_type in {"t3.micro"}
    msg := sprintf("%s: sai loại máy", [r.address])
}
```

Xuất plan bằng `terraform show -json p.tfplan > plan.json` rồi đưa cho Conftest (OPA). Sentinel đi với HCP Terraform và bản Enterprise. Nhóm nhỏ thì test và một công cụ quét là đủ.

## 5. Cả nhóm cùng làm, và lúc có sự cố

*Slide trang 24 đến 28*

```mermaid
flowchart LR
  A[Mở PR] --> B[CI: fmt, validate, test, plan]
  B --> C[Người khác đọc plan] --> D[Merge] --> E[CI plan lại, chờ duyệt, apply]
```

Job plan dùng role chỉ đọc, vì ai mở được PR là chạy được code trong job đó. Job apply dùng role được ghi và có bước duyệt. Repo công khai thì đừng dán kết quả plan vào bình luận.

### CI mượn role qua OIDC

```yaml
name: terraform-plan
on:
  pull_request:
jobs:
  plan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
      - uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739  # v6.3.3
        with:
          role-to-assume: ${{ vars.PLAN_ROLE_ARN }}
          aws-region: ap-southeast-1
      - uses: hashicorp/setup-terraform@dfe3c3f87815947d99a8997f908cb6525fc44e9e  # v4.0.1
      - run: terraform init -input=false -lockfile=readonly
      - run: terraform plan -input=false -lock-timeout=5m
```

Trust policy của role phải giới hạn claim `sub` đúng repo và đúng sự kiện. Repo tạo sau 15/07/2026 có thêm số ID sau dấu `@` (ví dụ `repo:ban@123456/shop-infra@456789:pull_request`), repo cũ hơn là `repo:ban/shop-infra:pull_request`.

### Sự cố hay gặp

| Bạn thấy | Làm gì |
|---|---|
| `Error acquiring the state lock` | Đọc dòng Who và Created, hỏi người đó. Chắc chắn không ai chạy thì `terraform force-unlock ID` |
| `EntityAlreadyExists`, `BucketAlreadyOwnedByYou` | Muốn giữ thì `import`, không cần thì đổi tên |
| Plan đòi tạo lại tất cả | Dừng lại, xem thư mục, workspace, `key` của backend |
| Plan đòi xóa tất cả | Dừng lại, xem nhánh Git và giá trị biến |
| `Error: Cycle` | Hai thứ cần nhau, tách luật ra resource riêng |

Đừng dùng `-lock=false` cho xong việc.

### Xóa nhầm state

Nếu bucket đã bật versioning, lấy lại bản cũ:

```bash
B=shop-tfstate-111122223333
K=dev/app/terraform.tfstate
aws s3api list-object-versions --bucket $B --prefix $K \
  --query 'Versions[].[VersionId,LastModified,Size]'
aws s3api get-object --bucket $B --key $K \
  --version-id ID_BAN_TOT cuu.tfstate
terraform state push cuu.tfstate
terraform plan
```

Plan phải ra `No changes`, rồi xóa `cuu.tfstate`. Đồ thật trên AWS chưa hề bị đụng tới.

## Những điều đáng nhớ

- State chung, có khóa (`use_lockfile`), có versioning.
- Mỗi môi trường một state.
- Đổi tên phải có `moved`. Plan đổi cấu trúc luôn là 0, 0, 0.
- CI chạy bằng role tạm: plan chỉ đọc, apply sau khi có người duyệt.

## Câu hỏi tự kiểm tra

1. Vì sao đánh dấu `sensitive` mà mật khẩu vẫn lộ được?
2. Khóa state còn sót thì kiểm tra gì trước khi gỡ?
3. `check` khác `precondition` ở đâu?

Tiếp theo: làm Lab 2 trong [Lab & Quiz](../labs/05-07-terraform-ansible-lab-quiz.md), rồi sang [Bài 07: Ansible](07-ansible-configuration-management.md).

Thấy chỗ nào sai hoặc khó hiểu? [Mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) giúp nhé.
