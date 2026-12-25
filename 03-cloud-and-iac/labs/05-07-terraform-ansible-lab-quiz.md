# Lab & Quiz: Terraform và Ansible, Bài 05 đến 07

> Bản in: [05-07-terraform-ansible-lab-quiz.pdf](05-07-terraform-ansible-lab-quiz.pdf) | Bài giảng: [Bài 05](../notes/05-iac-terraform-basics.md), [Bài 06](../notes/06-terraform-advanced.md), [Bài 07](../notes/07-ansible-configuration-management.md) | [Mục lục Module 3](../README.md)

Làm xong phần này, bạn đã đi trọn vòng đời Terraform mà không cần cloud, viết được module mạng và máy chủ cho shop-api có test, và dùng một playbook Ansible cài shop-api lên hai máy khác hệ điều hành.

| Phần | Nội dung | Thời gian | Chi phí |
|---|---|---|---|
| [Lab 1](#lab-1-vòng-đời-terraform-không-cần-cloud) | Terraform trên máy: plan, state, drift, moved, import | 45 phút | 0 USD |
| [Lab 2](#lab-2-module-mạng-và-máy-chủ-cho-shop-api) | Module mạng và máy chủ cho shop-api, terraform test | 60 phút | 0 USD, chạy thật khoảng 0,02 USD mỗi giờ |
| [Lab 3](#lab-3-ansible-cài-shop-api-lên-hai-máy) | Ansible: role, Vault, idempotency, cố ý làm hỏng | 75 phút | 0 USD |
| [Quiz](#quiz-nhanh) | 15 câu trắc nghiệm | 20 phút |  |

> [!NOTE]
> **Mức độ kiểm chứng:** Lab 1 và phần `terraform test` của Lab 2 đã chạy thật bằng Terraform 1.17.3. Lab 3 đã chạy thật với hai máy là container systemd, máy điều khiển dùng ansible-core 2.20 của Ubuntu 26.04. Phần chạy thật trên AWS của Lab 2 mới thử với bộ giả lập API, **chưa chạy trên tài khoản AWS thật**.

### Cài Terraform

Lab 1 và 2 chạy được trên macOS hoặc trong `lab01`. Chọn một trong hai cách dưới đây, rồi gõ `terraform version`, cần từ 1.11 trở lên.

Trên macOS:

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

Trong `lab01` chạy Ubuntu:

```bash
wget -qO- https://apt.releases.hashicorp.com/gpg |
  sudo gpg --dearmor -o /usr/share/keyrings/hashicorp.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp.gpg]" \
  "https://apt.releases.hashicorp.com" \
  "$(. /etc/os-release && echo $VERSION_CODENAME) main" |
  sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt-get update && sudo apt-get install -y terraform
```

## Lab 1. Vòng đời Terraform, không cần cloud

**Mục tiêu:** tạo vài file cấu hình và mật khẩu bằng provider `local` và `random`. Qua đó thấy plan, state, drift, đổi tên bằng `moved`, `import` và `removed`.

### Chuẩn bị

- [ ] `terraform version` chạy được, máy có Internet để tải provider.
- [ ] Một thư mục trống `~/tf-lab1` chứa bốn file `versions.tf`, `variables.tf`, `main.tf`, `outputs.tf`, chép từ bản `.md` cùng tên. Bản in chỉ có `main.tf`.

```bash
mkdir -p ~/tf-lab1 && cd ~/tf-lab1
```

File `versions.tf`:

```hcl
terraform {
  required_version = ">= 1.11"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.9"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.9"
    }
  }
}
```

File `variables.tf`:

```hcl
variable "environments" {
  description = "Tên môi trường và port của shop-api ở môi trường đó"
  type        = map(number)
  default = {
    dev     = 8080
    staging = 9090
  }

  validation {
    condition = alltrue([
      for port in values(var.environments) : port >= 1024 && port <= 65535
    ])
    error_message = "Port phải nằm trong khoảng 1024 đến 65535."
  }
}
```

File `main.tf`:

```hcl
resource "random_password" "db" {
  for_each = var.environments

  length  = 20
  special = false
}

resource "local_file" "env" {
  for_each = var.environments

  filename        = "${path.module}/out/${each.key}.env"
  file_permission = "0644"
  content         = <<-EOT
    PORT=${each.value}
    DB_NAME=shop_${each.key}
  EOT
}

resource "local_sensitive_file" "secret" {
  for_each = var.environments

  filename        = "${path.module}/out/${each.key}.secret"
  file_permission = "0600"
  content         = "DB_PASSWORD=${random_password.db[each.key].result}\n"
}
```

File `outputs.tf`:

```hcl
output "env_files" {
  description = "File cấu hình của từng môi trường"
  value       = { for name, file in local_file.env : name => file.filename }
}

output "db_passwords" {
  description = "Mật khẩu database, chỉ xem bằng terraform output -json"
  value       = { for name, pw in random_password.db : name => pw.result }
  sensitive   = true
}
```

#### Bước 1. Init, kiểm tra, plan, apply

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan -out=lab.tfplan
terraform apply lab.tfplan
```

Dòng cuối: `Apply complete! Resources: 6 added, 0 changed, 0 destroyed.` Output `db_passwords` hiện là `<sensitive>`.

#### Bước 2. Xem state, và thấy mật khẩu nằm trong đó

```bash
terraform state list
terraform output -json db_passwords
grep '"result"' terraform.tfstate
ls -l out
```

Sáu địa chỉ như `local_file.env["dev"]`. Lệnh `grep` in ra cả hai mật khẩu ở dạng chữ: `sensitive` chỉ che màn hình. File `.secret` có quyền `-rw-------`.

#### Bước 3. Plan lần nữa

```bash
terraform plan
```

`No changes. Your infrastructure matches the configuration.`

#### Bước 4. Gây drift: sửa tay một file rồi để Terraform sửa lại

```bash
echo "PORT=9999" > out/dev.env
terraform plan
terraform apply -auto-approve
cat out/dev.env
```

Plan báo `local_file.env["dev"] will be created`, `1 to add`. Sau apply file trở lại `PORT=8080`.

#### Bước 5. Đưa một giá trị sai

```bash
terraform plan -var 'environments={dev=80}'
```

`Error: Invalid value for variable` kèm câu `Port phải nằm trong khoảng 1024 đến 65535.`

#### Bước 6. Đổi tên env thành config mà chưa dặn gì

Đổi tên trong hai file rồi chỉ plan, **đừng apply**.

```bash
sed -i.bak 's/"local_file" "env"/"local_file" "config"/' main.tf
sed -i.bak 's/local_file\.env/local_file.config/' outputs.tf
terraform plan
```

`Plan: 2 to add, 0 to change, 2 to destroy.` Terraform coi đây là hai thứ khác nhau.

#### Bước 7. Thêm khối moved

File `moved.tf`:

```hcl
moved {
  from = local_file.env
  to   = local_file.config
}
```

```bash
terraform plan
terraform apply -auto-approve
```

Plan ghi `has moved to` và `0 to add, 0 to change, 0 to destroy`.

#### Bước 8. Import một mã cửa hàng đã có từ trước

Giả sử mã `k7m2qx` đã được phát cho đối tác, giờ cần đưa vào Terraform mà không sinh mã mới. Tạo hai file:

File `import.tf`:

```hcl
import {
  to = random_string.shop_code
  id = "k7m2qx"
}
```

File `shop_code.tf`:

```hcl
resource "random_string" "shop_code" {
  length  = 6
  special = false
}
```

```bash
terraform plan
```

Plan báo `must be replaced` và `special = true -> false # forces replacement`. **Đừng apply**: code đang không khớp với thứ có thật.

#### Bước 9. Sửa code cho khớp rồi mới apply

```bash
sed -i.bak '/special/d' shop_code.tf
terraform plan
terraform apply -auto-approve
rm import.tf
```

Plan phải là `1 to import, 0 to add, 0 to change, 0 to destroy`.

#### Bước 10. Thôi quản mã đó nhưng không xóa

Xóa khối resource, thêm khối `removed`.

```bash
rm shop_code.tf
```

File `removed.tf`:

```hcl
removed {
  from = random_string.shop_code

  lifecycle {
    destroy = false
  }
}
```

```bash
terraform plan
terraform apply -auto-approve
terraform state list
```

Plan ghi `will no longer be managed by Terraform, but will not be destroyed`. State còn lại sáu dòng.

### Tự kiểm tra Lab 1

- [ ] Nói được vì sao bước 6 ra `2 to destroy` còn bước 7 thì không.
- [ ] Chỉ được chỗ mật khẩu nằm dạng chữ, và biết file nào không được commit.
- [ ] Sau bước 9, plan không đòi xóa hay tạo gì.

### Dọn dẹp Lab 1

```bash
terraform destroy -auto-approve
cd ~ && rm -rf ~/tf-lab1
```

Dòng cuối của destroy: `Destroy complete! Resources: 6 destroyed.`

## Lab 2. Module mạng và máy chủ cho shop-api

**Mục tiêu:** hai module `network` và `server` dựng lại đúng mạng của Bài 02 (VPC `10.20.0.0/16`, bốn subnet) và một máy EC2 chạy shop-api ở port 8080. Kiểm tra bằng `terraform test` với provider giả, không cần tài khoản AWS.

### Chuẩn bị

- [ ] Khoảng 1 GB đĩa trống: provider AWS khá nặng.
- [ ] Tạo cây thư mục dưới đây rồi chép đủ 12 file từ bản `.md` cùng tên. Bản in chỉ trích đoạn test đáng đọc nhất: một test đạt khi giá trị sai bị từ chối.

```bash
mkdir -p ~/tf-lab2/modules/network ~/tf-lab2/modules/server ~/tf-lab2/tests
cd ~/tf-lab2
```

File `versions.tf`:

```hcl
terraform {
  required_version = ">= 1.11"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.23"
    }
  }
}

provider "aws" {
  region = "ap-southeast-1"

  default_tags {
    tags = {
      Project   = "shop-lab"
      ManagedBy = "terraform"
    }
  }
}
```

File `variables.tf`:

```hcl
variable "client_cidr" {
  description = "Dải IP được gọi shop-api, ví dụ 203.0.113.10/32"
  type        = string
}
```

File `main.tf`:

```hcl
# Chỉ lấy AZ thường, bỏ qua Local Zone
data "aws_availability_zones" "this" {
  filter {
    name   = "opt-in-status"
    values = ["opt-in-not-required"]
  }
}

module "network" {
  source = "./modules/network"

  name  = "shop-vpc"
  cidr  = "10.20.0.0/16"
  zones = slice(data.aws_availability_zones.this.names, 0, 2)
}

module "server" {
  source = "./modules/server"

  name        = "shop-api"
  vpc_id      = module.network.vpc_id
  subnet_id   = module.network.subnet_ids["public-a"]
  client_cidr = var.client_cidr
}
```

File `outputs.tf`:

```hcl
output "url" {
  description = "Địa chỉ gọi thử shop-api"
  value       = module.server.url
}

output "instance_id" {
  description = "ID của máy"
  value       = module.server.instance_id
}
```

File `modules/network/variables.tf`:

```hcl
variable "name" {
  description = "Tên VPC"
  type        = string
}

variable "cidr" {
  description = "Dải địa chỉ của VPC, kích thước /16"
  type        = string

  validation {
    condition     = can(cidrhost(var.cidr, 0)) && endswith(var.cidr, "/16")
    error_message = "cidr phải là một dải /16 hợp lệ, ví dụ 10.20.0.0/16."
  }
}

variable "zones" {
  description = "Hai Availability Zone sẽ dùng"
  type        = list(string)

  validation {
    condition     = length(var.zones) == 2
    error_message = "Cần đúng hai Availability Zone."
  }
}
```

File `modules/network/main.tf`:

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws" }
  }
}

locals {
  suffix = ["a", "b"]

  # public-a = 10.20.0.0/24, public-b = 10.20.1.0/24
  public = {
    for i, zone in var.zones : "public-${local.suffix[i]}" => {
      zone = zone
      cidr = cidrsubnet(var.cidr, 8, i)
    }
  }

  # private-a = 10.20.10.0/24, private-b = 10.20.11.0/24
  private = {
    for i, zone in var.zones : "private-${local.suffix[i]}" => {
      zone = zone
      cidr = cidrsubnet(var.cidr, 8, i + 10)
    }
  }
}

resource "aws_vpc" "this" {
  cidr_block           = var.cidr
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                 = { Name = var.name }
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags   = { Name = "${var.name}-igw" }
}

resource "aws_subnet" "this" {
  for_each = merge(local.public, local.private)

  vpc_id            = aws_vpc.this.id
  availability_zone = each.value.zone
  cidr_block        = each.value.cidr
  tags              = { Name = each.key }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  tags   = { Name = "${var.name}-public" }

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }
}

resource "aws_route_table_association" "public" {
  for_each = local.public

  subnet_id      = aws_subnet.this[each.key].id
  route_table_id = aws_route_table.public.id
}
```

File `modules/network/outputs.tf`:

```hcl
output "vpc_id" {
  description = "ID của VPC"
  value       = aws_vpc.this.id
}

output "subnet_ids" {
  description = "ID của subnet theo tên, ví dụ public-a"
  value       = { for name, subnet in aws_subnet.this : name => subnet.id }

  # Máy chỉ ra được Internet khi route table đã gắn xong
  depends_on = [aws_route_table_association.public]
}
```

File `modules/server/variables.tf`:

```hcl
variable "name" {
  description = "Tên máy, cũng là tên security group và role"
  type        = string
}

variable "vpc_id" {
  description = "VPC đặt máy"
  type        = string
}

variable "subnet_id" {
  description = "Subnet đặt máy"
  type        = string
}

variable "client_cidr" {
  description = "Dải IP được gọi vào port 8080"
  type        = string

  validation {
    condition     = can(cidrhost(var.client_cidr, 0)) && var.client_cidr != "0.0.0.0/0"
    error_message = "client_cidr phải là dải IP hợp lệ và không được là 0.0.0.0/0."
  }
}

variable "instance_type" {
  description = "Loại máy EC2"
  type        = string
  default     = "t3.micro"
}
```

File `modules/server/main.tf`:

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws" }
  }
}

# AMI mới nhất của Amazon Linux 2023, AWS công bố qua Parameter Store
data "aws_ssm_parameter" "al2023" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

resource "aws_security_group" "this" {
  name        = var.name
  description = "HTTP 8080 vao shop-api"
  vpc_id      = var.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.this.id
  description       = "Chi tu may cua toi"
  ip_protocol       = "tcp"
  from_port         = 8080
  to_port           = 8080
  cidr_ipv4         = var.client_cidr
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.this.id
  description       = "Cho ra ngoai"
  ip_protocol       = "-1"
  cidr_ipv4         = "0.0.0.0/0"
}

# Role để vào máy bằng Session Manager, không cần port 22
resource "aws_iam_role" "this" {
  name = "${var.name}-ssm"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "ec2.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.this.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "this" {
  name = "${var.name}-ssm"
  role = aws_iam_role.this.name
}

resource "aws_instance" "this" {
  ami                         = data.aws_ssm_parameter.al2023.insecure_value
  instance_type               = var.instance_type
  subnet_id                   = var.subnet_id
  vpc_security_group_ids      = [aws_security_group.this.id]
  iam_instance_profile        = aws_iam_instance_profile.this.name
  associate_public_ip_address = true
  user_data                   = file("${path.module}/shop-api.sh")
  user_data_replace_on_change = true
  tags                        = { Name = var.name }

  metadata_options {
    http_tokens = "required"
  }

  root_block_device {
    encrypted   = true
    volume_type = "gp3"
    volume_size = 8
  }

  lifecycle {
    ignore_changes = [ami]
  }
}
```

File `modules/server/outputs.tf`:

```hcl
output "instance_id" {
  description = "ID của máy, dùng cho aws ssm start-session"
  value       = aws_instance.this.id
}

output "url" {
  description = "Địa chỉ gọi thử shop-api"
  value       = "http://${aws_instance.this.public_ip}:8080"
}
```

File `modules/server/shop-api.sh`:

```bash
#!/bin/bash
# User data: shop-api bản nhỏ, chỉ cần python3 có sẵn trong máy
IMDS=http://169.254.169.254/latest
TOKEN=$(curl -s -X PUT "$IMDS/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
md() { curl -s -H "X-aws-ec2-metadata-token: $TOKEN" "$IMDS/meta-data/$1"; }

mkdir -p /opt/shop-api
cat > /opt/shop-api/env <<EOF
MAY=$(md instance-id)
AZ=$(md placement/availability-zone)
EOF

cat > /opt/shop-api/app.py <<'PY'
import json
import os
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

E = os.environ
DATA = {
    "/": {"app": "shop-api", "may": E["MAY"], "az": E["AZ"]},
    "/health": {"status": "ok"},
    "/products": [{"id": 1, "name": "Ca phe", "price": 45000}],
}


class Shop(BaseHTTPRequestHandler):
    def do_GET(self):
        body = DATA.get(self.path)
        self.send_response(200 if body else 404)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        text = json.dumps(body or {"error": "not found"}) + "\n"
        self.wfile.write(text.encode())


ThreadingHTTPServer(("0.0.0.0", 8080), Shop).serve_forever()
PY

cat > /etc/systemd/system/shop-api.service <<'EOF'
[Unit]
Description=shop-api
After=network.target

[Service]
EnvironmentFile=/opt/shop-api/env
ExecStart=/usr/bin/python3 /opt/shop-api/app.py
DynamicUser=yes
Restart=always

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now shop-api
```

File `tests/shop.tftest.hcl`:

```hcl
# Provider giả: không gọi AWS, không cần tài khoản
mock_provider "aws" {
  mock_data "aws_availability_zones" {
    defaults = {
      names = ["ap-southeast-1a", "ap-southeast-1b", "ap-southeast-1c"]
    }
  }

  mock_data "aws_ssm_parameter" {
    defaults = { insecure_value = "ami-0123456789abcdef0" }
  }

  mock_resource "aws_instance" {
    defaults = { public_ip = "203.0.113.50" }
  }
}

variables {
  client_cidr = "203.0.113.10/32"
}

run "bon_subnet_dung_dai" {
  command = plan

  module {
    source = "./modules/network"
  }

  variables {
    name  = "shop-vpc"
    cidr  = "10.20.0.0/16"
    zones = ["ap-southeast-1a", "ap-southeast-1b"]
  }

  assert {
    condition     = length(aws_subnet.this) == 4
    error_message = "Phải có đúng bốn subnet."
  }

  assert {
    condition     = aws_subnet.this["private-b"].cidr_block == "10.20.11.0/24"
    error_message = "private-b phải là 10.20.11.0/24."
  }

  assert {
    condition     = length(aws_route_table_association.public) == 2
    error_message = "Chỉ hai subnet public được gắn route table ra Internet."
  }
}

run "may_chu_an_toan" {
  command = plan

  module {
    source = "./modules/server"
  }

  variables {
    name      = "shop-api"
    vpc_id    = "vpc-0123456789abcdef0"
    subnet_id = "subnet-0123456789abcdef0"
  }

  assert {
    condition     = aws_instance.this.metadata_options[0].http_tokens == "required"
    error_message = "Máy phải bắt buộc IMDSv2."
  }

  assert {
    condition     = aws_vpc_security_group_ingress_rule.http.from_port == 8080
    error_message = "Chỉ được mở port 8080."
  }

  assert {
    condition     = aws_instance.this.root_block_device[0].encrypted
    error_message = "Ổ đĩa phải được mã hóa."
  }
}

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

run "ghep_lai_ra_dia_chi" {
  assert {
    condition     = output.url == "http://203.0.113.50:8080"
    error_message = "url phải ghép từ IP công cộng và port 8080."
  }
}
```

#### Bước 1. Init và kiểm tra cú pháp

```bash
terraform init
terraform fmt -check -recursive
terraform validate
```

`Success! The configuration is valid.` Lệnh `fmt` không in gì là đã đúng kiểu.

#### Bước 2. Chạy test

```bash
terraform test
```

Kết quả mong đợi:

```text
run "bon_subnet_dung_dai"... pass
run "may_chu_an_toan"... pass
run "chan_mo_cho_ca_internet"... pass
run "ghep_lai_ra_dia_chi"... pass

Success! 4 passed, 0 failed.
```

#### Bước 3. Cố ý làm sai dải private

```bash
sed -i.bak 's/i + 10)/i + 20)/' modules/network/main.tf
terraform test
```

`3 passed, 1 failed`, kèm dòng `private-b phải là 10.20.11.0/24.` Test bắt được lỗi trước khi có bất cứ thứ gì được tạo.

#### Bước 4. Sửa lại

```bash
sed -i.bak 's/i + 20)/i + 10)/' modules/network/main.tf
terraform test
```

Lại `4 passed`. Commit `.terraform.lock.hcl` cùng code, còn `.terraform/` và state thì không.

#### Bước 5. Viết thêm một test của riêng bạn

Trong `run "may_chu_an_toan"`, thêm một khối `assert` buộc `aws_instance.this.instance_type` phải là `t3.micro`. Chạy lại, rồi thử đổi default thành `t3.large` để thấy nó đỏ, xong đổi về.

### Tùy chọn: dựng thật trên AWS

> [!WARNING]
> **Tốn tiền theo giờ**, khoảng 0,02 USD: máy t3.micro, một địa chỉ IPv4 công cộng và 8 GB đĩa. Làm liền một mạch và luôn chạy `terraform destroy` ở cuối. Bật sẵn budget như Lab 1 của Bài 01-02.

Đăng nhập như Bài 01 (`aws login`, trong máy ảo thì `aws login --remote`). Biến `TF_VAR_client_cidr` chỉ mở port 8080 cho đúng IP của bạn.

```bash
export TF_VAR_client_cidr="$(curl -s https://checkip.amazonaws.com)/32"
terraform plan -out=shop.tfplan
terraform apply shop.tfplan
```

Plan phải là `16 to add, 0 to change, 0 to destroy`. Chờ một hai phút cho máy cài xong rồi gọi thử:

```bash
curl "$(terraform output -raw url)/health"
curl "$(terraform output -raw url)/products"
```

### Dọn dẹp Lab 2, bắt buộc nếu đã apply

```bash
terraform destroy
terraform state list
```

Gõ `yes` khi được hỏi. Lệnh `state list` không in gì là đã xóa hết. Kiểm tra thêm trên Console, Region Singapore, mục EC2.

### Tự kiểm tra Lab 2

- [ ] `terraform test` ra `4 passed` mà không cần đăng nhập AWS.
- [ ] Giải thích được `expect_failures` làm test đạt khi nào.
- [ ] Nếu đã apply: `destroy` xong, không còn máy nào đang chạy.

## Lab 3. Ansible cài shop-api lên hai máy

**Mục tiêu:** một playbook, hai role, cài shop-api và nginx lên `app01` (Ubuntu) và `app02` (Rocky). Chạy hai lần để thấy idempotency, cất token bằng Vault, cố ý làm hỏng rồi để playbook tự lùi.

### Chuẩn bị

- [ ] Làm trong `lab01` chạy Ubuntu 26.04, còn khoảng 2 GB đĩa. Hai "máy đích" là container có systemd và SSH, chạy bằng Podman.
- [ ] Dải `10.89.30.0/24` chưa bị mạng nào khác dùng.
- [ ] Chép đủ các file từ bản `.md` cùng tên vào `~/ansible-lab`. Bản in chỉ trích những đoạn đáng đọc.

```bash
sudo apt-get update
sudo apt-get install -y ansible ansible-lint podman
mkdir -p ~/ansible-lab/{may,inventory/group_vars/all}
mkdir -p ~/ansible-lab/roles/shop_api/{defaults,files,handlers,tasks,templates}
mkdir -p ~/ansible-lab/roles/nginx_proxy/{defaults,handlers,tasks,templates}
cd ~/ansible-lab
```

File `may/Containerfile.ubuntu`:

```dockerfile
FROM docker.io/library/ubuntu:26.04
RUN apt-get update && apt-get install -y --no-install-recommends \
    systemd systemd-sysv openssh-server sudo python3 \
    && rm -rf /var/lib/apt/lists/* \
    && systemctl enable ssh.service
RUN useradd -m -s /bin/bash an \
    && echo 'an ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/an \
    && install -d -m 700 -o an -g an /home/an/.ssh
# Trong container không ghi được loginuid, bỏ bước này để SSH vào được
RUN sed -i "/pam_loginuid/d" /etc/pam.d/sshd
COPY --chown=an:an --chmod=600 lab3.pub /home/an/.ssh/authorized_keys
CMD ["/sbin/init"]
```

File `may/Containerfile.rocky`:

```dockerfile
FROM docker.io/rockylinux/rockylinux:10
RUN dnf install -y systemd openssh-server sudo python3 \
    && dnf clean all \
    && systemctl enable sshd.service
RUN useradd -m -s /bin/bash an \
    && echo 'an ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/an \
    && install -d -m 700 -o an -g an /home/an/.ssh
# Trong container không ghi được loginuid, bỏ bước này để SSH vào được
RUN sed -i "/pam_loginuid/d" /etc/pam.d/sshd
COPY --chown=an:an --chmod=600 lab3.pub /home/an/.ssh/authorized_keys
CMD ["/sbin/init"]
```

File `tao-may.sh`:

```bash
#!/usr/bin/env bash
# Dựng hai "máy" bằng container có systemd và SSH: app01 (Ubuntu), app02 (Rocky)
set -euo pipefail
cd "$(dirname "$0")"

[ -f ~/.ssh/lab3 ] || ssh-keygen -q -t ed25519 -N "" -C lab3 -f ~/.ssh/lab3
cp ~/.ssh/lab3.pub may/

sudo podman network exists shop-net ||
  sudo podman network create --subnet 10.89.30.0/24 shop-net > /dev/null

dung() {
  local ten=$1 he=$2 ip=$3
  sudo podman build -q -t "shop-may:$he" -f "may/Containerfile.$he" may
  sudo podman rm -f -i "$ten" > /dev/null
  sudo podman run -d --name "$ten" --hostname "$ten" --systemd=always \
    --network shop-net --ip "$ip" "shop-may:$he" > /dev/null
  # Máy mới thì có vân tay SSH mới: bỏ dòng cũ, ghi dòng mới
  ssh-keygen -R "$ip" &> /dev/null || true
  for _ in $(seq 1 30); do
    ssh-keyscan -t ed25519 "$ip" 2> /dev/null | grep . >> ~/.ssh/known_hosts &&
      break
    sleep 1
  done
  echo "$ten sẵn sàng ở $ip"
}
dung app01 ubuntu 10.89.30.11
dung app02 rocky 10.89.30.12
```

File `ansible.cfg`:

```ini
[defaults]
inventory = inventory/hosts.yml
vault_password_file = .vault-pass
interpreter_python = auto_silent
callback_result_format = yaml
inject_facts_as_vars = False

[ssh_connection]
pipelining = True
```

File `.ansible-lint`:

```yaml
profile: production
exclude_paths:
  - inventory/group_vars/all/vault.yml
```

File `inventory/hosts.yml`:

```yaml
app:
  hosts:
    app01:
      ansible_host: 10.89.30.11
    app02:
      ansible_host: 10.89.30.12
  vars:
    ansible_user: an
    ansible_ssh_private_key_file: ~/.ssh/lab3
```

File `inventory/group_vars/all/vars.yml`:

```yaml
shop_api_port: 8080
shop_api_admin_token: "{{ vault_shop_api_admin_token }}"
```

File `roles/shop_api/defaults/main.yml`:

```yaml
shop_api_port: 8080
shop_api_user: shop
shop_api_dir: /opt/shop-api
```

File `roles/shop_api/files/app.py`:

```python
import hmac
import json
import os
import socket
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

PRODUCTS = [
    {"id": 1, "name": "Áo thun", "price": 150000},
    {"id": 2, "name": "Giày", "price": 890000},
]
TOKEN = os.environ["ADMIN_TOKEN"]


class Shop(BaseHTTPRequestHandler):
    def route(self):
        if self.path == "/health":
            return 200, {"status": "ok"}
        if self.path == "/products":
            return 200, PRODUCTS
        if self.path == "/admin/stats":
            sent = self.headers.get("X-Admin-Token", "")
            if not hmac.compare_digest(sent, TOKEN):
                return 403, {"error": "sai token"}
            return 200, {"host": socket.gethostname(), "products": 2}
        return 404, {"error": "not found"}

    def do_GET(self):
        code, data = self.route()
        body = json.dumps(data, ensure_ascii=False).encode() + b"\n"
        self.send_response(code)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.end_headers()
        self.wfile.write(body)


port = int(os.environ["PORT"])
ThreadingHTTPServer(("127.0.0.1", port), Shop).serve_forever()
```

File `roles/shop_api/templates/env.j2`:

```text
# {{ ansible_managed }}
PORT={{ shop_api_port }}
ADMIN_TOKEN={{ shop_api_admin_token }}
```

File `roles/shop_api/templates/shop-api.service.j2`:

```text
# {{ ansible_managed }}
[Unit]
Description=Shop API
After=network.target

[Service]
User={{ shop_api_user }}
WorkingDirectory={{ shop_api_dir }}
EnvironmentFile=/etc/shop-api.env
ExecStart=/usr/bin/python3 {{ shop_api_dir }}/app.py
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

File `roles/shop_api/tasks/main.yml`:

```yaml
- name: Tạo user hệ thống
  ansible.builtin.user:
    name: "{{ shop_api_user }}"
    system: true
    create_home: false
    shell: /usr/sbin/nologin

- name: Tạo thư mục ứng dụng
  ansible.builtin.file:
    path: "{{ shop_api_dir }}"
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Chép ứng dụng
  ansible.builtin.copy:
    src: app.py
    dest: "{{ shop_api_dir }}/app.py"
    owner: root
    group: root
    mode: "0644"
  notify: Khởi động lại shop-api

- name: Ghi biến môi trường, có token
  ansible.builtin.template:
    src: env.j2
    dest: /etc/shop-api.env
    owner: root
    group: root
    mode: "0600"
  no_log: true
  notify: Khởi động lại shop-api

- name: Ghi unit systemd
  ansible.builtin.template:
    src: shop-api.service.j2
    dest: /etc/systemd/system/shop-api.service
    owner: root
    group: root
    mode: "0644"
  notify: Khởi động lại shop-api

- name: Bật dịch vụ
  ansible.builtin.systemd_service:
    name: shop-api
    state: started
    enabled: true
    daemon_reload: true
```

File `roles/shop_api/handlers/main.yml`:

```yaml
- name: Khởi động lại shop-api
  ansible.builtin.systemd_service:
    name: shop-api
    state: restarted
    daemon_reload: true
```

File `roles/nginx_proxy/defaults/main.yml`:

```yaml
nginx_proxy_server_name: shop.example.com
nginx_proxy_upstream_port: "{{ shop_api_port }}"
```

File `roles/nginx_proxy/templates/shop-api.conf.j2`:

```text
# {{ ansible_managed }}
server {
    listen 80;
    server_name {{ nginx_proxy_server_name }};

    location / {
        proxy_pass http://127.0.0.1:{{ nginx_proxy_upstream_port }};
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

File `roles/nginx_proxy/tasks/main.yml`:

```yaml
- name: Cập nhật danh sách gói trên Ubuntu, Debian
  ansible.builtin.apt:
    update_cache: true
    cache_valid_time: 3600
  when: ansible_facts['os_family'] == 'Debian'

- name: Cài nginx
  ansible.builtin.package:
    name: nginx
    state: present

- name: Bật nginx
  ansible.builtin.systemd_service:
    name: nginx
    state: started
    enabled: true

- name: Đổi cấu hình, sai thì trả lại bản cũ
  block:
    - name: Ghi cấu hình
      ansible.builtin.template:
        src: shop-api.conf.j2
        dest: /etc/nginx/conf.d/shop-api.conf
        owner: root
        group: root
        mode: "0644"
        backup: true
      register: nginx_proxy_conf
      notify: Nạp lại nginx

    - name: Kiểm tra cú pháp
      ansible.builtin.command: nginx -t
      changed_when: false
  rescue:
    - name: Trả lại bản cũ
      ansible.builtin.copy:
        src: "{{ nginx_proxy_conf.backup_file }}"
        dest: /etc/nginx/conf.d/shop-api.conf
        remote_src: true
        owner: root
        group: root
        mode: "0644"
      when: nginx_proxy_conf.backup_file is defined

    - name: Xóa bản mới nếu trước đó chưa có bản nào
      ansible.builtin.file:
        path: /etc/nginx/conf.d/shop-api.conf
        state: absent
      when: nginx_proxy_conf.backup_file is not defined

    - name: Dừng lại và báo lỗi
      ansible.builtin.fail:
        msg: Cấu hình nginx sai, đã trả lại bản cũ. Xem lỗi ở bước Kiểm tra cú pháp.
```

File `roles/nginx_proxy/handlers/main.yml`:

```yaml
- name: Nạp lại nginx
  ansible.builtin.systemd_service:
    name: nginx
    state: reloaded
```

File `site.yml`:

```yaml
- name: Cài shop-api và nginx
  hosts: app
  become: true
  serial: 1
  roles:
    - shop_api
    - nginx_proxy

  post_tasks:
    - name: Gọi thử qua nginx
      ansible.builtin.uri:
        url: http://127.0.0.1/health
        headers:
          Host: "{{ nginx_proxy_server_name }}"
      register: health
      until: health.status == 200
      retries: 5
      delay: 2
```

#### Bước 1. Dựng hai máy đích

```bash
bash tao-may.sh
```

Cuối cùng in `app01 sẵn sàng ở 10.89.30.11` và `app02 sẵn sàng ở 10.89.30.12`. Lần đầu tải image nên có thể mất vài phút. Script tạo khóa SSH `~/.ssh/lab3` và ghi sẵn vân tay vào `known_hosts`.

#### Bước 2. Cất token bằng Vault

```bash
openssl rand -hex 16 > .vault-pass
chmod 600 .vault-pass
echo "vault_shop_api_admin_token: $(openssl rand -hex 16)" \
  > inventory/group_vars/all/vault.yml
ansible-vault encrypt inventory/group_vars/all/vault.yml
head -1 inventory/group_vars/all/vault.yml
echo ".vault-pass" >> .gitignore
```

Dòng đầu file giờ là `$ANSIBLE_VAULT;1.1;AES256`.

#### Bước 3. Hỏi thăm hai máy

```bash
ansible-inventory --graph
ansible app -m ping
ansible app -m setup -a "filter=ansible_distribution*"
```

Cả hai trả `ping: pong`. Fact cho thấy `Ubuntu 26.04` và `Rocky 10.3`.

#### Bước 4. Soát lỗi rồi chạy lần một

```bash
ansible-lint
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml
```

Lint qua mức `production`. Cuối playbook:

Kết quả mong đợi:

```text
app01 : ok=15  changed=11  unreachable=0  failed=0  skipped=0
app02 : ok=14  changed=11  unreachable=0  failed=0  skipped=1
```

#### Bước 5. Chạy lần hai

```bash
ansible-playbook site.yml
```

Cả hai máy `changed=0`. Nếu khác 0, có task chưa idempotent.

#### Bước 6. Gọi thử dịch vụ

```bash
TOKEN=$(ansible-vault view inventory/group_vars/all/vault.yml | cut -d" " -f2)
for ip in 11 12; do
  curl -H "Host: shop.example.com" http://10.89.30.$ip/health
  curl -H "Host: shop.example.com" http://10.89.30.$ip/products
  curl -H "Host: shop.example.com" -H "X-Admin-Token: $TOKEN" \
    http://10.89.30.$ip/admin/stats
done
curl -H "Host: shop.example.com" http://10.89.30.11/admin/stats
ansible app -b -a "stat -c '%a %U %n' /etc/shop-api.env"
```

Mỗi máy trả `{"status": "ok"}`, danh sách sản phẩm và tên máy. Gọi `/admin/stats` không kèm token thì nhận `sai token`. File env có quyền `600 root`.

#### Bước 7. Xem trước một thay đổi mà không làm thật

```bash
ansible-playbook site.yml -e shop_api_port=9090 --check --diff --limit app01
```

Diff cho thấy `proxy_pass` đổi từ 8080 sang 9090. File env cũng báo `changed` nhưng không in nội dung nhờ `no_log`. Máy không bị đụng tới.

#### Bước 8. Gây drift trên app02 rồi sửa

```bash
ansible app02 -b -m lineinfile -a "path=/etc/nginx/conf.d/shop-api.conf \
  regexp=proxy_pass line='    proxy_pass http://127.0.0.1:9999;'"
ansible-playbook site.yml --check --diff --limit app02
ansible-playbook site.yml
```

Check chỉ ra dòng `9999` bị sửa tay. Lần chạy thật trả nó về `8080` với `app02 changed=2`: một task và một handler.

#### Bước 9. Cố ý làm hỏng cấu hình nginx

Bỏ một dấu chấm phẩy trong template:

```bash
sed -i 's/proxy_set_header Host $host;/proxy_set_header Host $host/' \
  roles/nginx_proxy/templates/shop-api.conf.j2
ansible-playbook site.yml
```

Kết quả mong đợi:

```text
invalid number of arguments in "proxy_set_header" directive
TASK [nginx_proxy : Trả lại bản cũ]
app01 : ok=12  changed=2  unreachable=0  failed=1  skipped=1  rescued=1
```

Nhờ `serial: 1`, playbook dừng ở app01, app02 không bị đụng tới.

```bash
curl -H "Host: shop.example.com" http://10.89.30.11/health
ansible app01 -b -a "nginx -t"
```

Dịch vụ vẫn trả `ok`, cấu hình trên máy vẫn `syntax is ok`.

#### Bước 10. Sửa và chạy lại

```bash
sed -i 's/proxy_set_header Host $host$/proxy_set_header Host $host;/' \
  roles/nginx_proxy/templates/shop-api.conf.j2
ansible-playbook site.yml
```

Cả hai máy `failed=0`, `changed=0`: file trên máy đã đúng từ trước.

### Tự kiểm tra Lab 3

- [ ] Lần chạy thứ hai là `changed=0` trên cả hai máy.
- [ ] `git grep` hay `cat` trong thư mục lab không lộ token.
- [ ] Nói được `rescue` và `serial` mỗi thứ đã cứu bạn khỏi điều gì ở bước 9.

### Dọn dẹp Lab 3

```bash
sudo podman rm -f app01 app02
sudo podman network rm shop-net
sudo podman rmi shop-may:ubuntu shop-may:rocky
rm -f ~/.ssh/lab3 ~/.ssh/lab3.pub
ssh-keygen -R 10.89.30.11
ssh-keygen -R 10.89.30.12
```

### Nếu bị vướng

| Bạn thấy | Nguyên nhân và cách xử lý |
|---|---|
| `Inconsistent dependency lock file` | Đổi `versions.tf` mà chưa init lại. Chạy `terraform init -upgrade`. |
| `Error: Module not installed` | Thêm hoặc đổi khối `module` (kể cả trong test). Chạy `terraform init`. |
| `No valid credential sources found` | Chỉ gặp ở phần dựng thật. Đăng nhập lại bằng `aws login`. |
| Lab 1: plan sau import vẫn đòi thay | Còn dòng `special = false` trong `shop_code.tf`. Xóa rồi plan lại. |
| `UNREACHABLE`, `Host key verification failed` | Máy đích vừa tạo lại, hoặc SSH chưa kịp lên. Chạy lại `bash tao-may.sh`. |
| `Attempting to decrypt but no vault secrets found` | Đang đứng ngoài `~/ansible-lab`, nên không đọc `ansible.cfg`. |
| `subnet 10.89.30.0/24 is already used` | Mạng khác đang dùng dải này. Đổi dải trong `tao-may.sh` và `inventory/hosts.yml`. |

## Quiz nhanh

15 câu, mỗi bài 5 câu. Tự chọn đáp án trước rồi mới mở phần giải thích.

### Câu 1

Bạn chạy `terraform apply` xong, không sửa gì, rồi chạy lại. Chuyện gì xảy ra?

- **A.** Terraform tạo thêm một bộ tài nguyên thứ hai
- **B.** Không đổi gì, vì đã khớp với code
- **C.** Xóa hết rồi tạo lại cho chắc
- **D.** Báo lỗi vì tài nguyên đã tồn tại

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Terraform so code với state và thực tế, khớp thì `No changes`. Đó là idempotent. ([Bài 05 trang 5](../slides/05-iac-terraform-basics.pdf))

</details>

### Câu 2

Plan có dòng `-/+ aws_instance.this` trong khi bạn chỉ định sửa nhẹ. Nên tìm gì trước?

- **A.** Dòng `known after apply`, vì đó là chỗ gây lỗi
- **B.** Phiên bản Terraform trên máy
- **C.** File `.terraform.lock.hcl`
- **D.** Thuộc tính có ghi `# forces replacement`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Dấu `-/+` là xóa rồi tạo lại. Thuộc tính ghi `# forces replacement` là thủ phạm. ([Bài 05 trang 18](../slides/05-iac-terraform-basics.pdf))

</details>

### Câu 3

Đồng nghiệp clone repo, không có file state nào, rồi chạy `plan` trên hạ tầng đang chạy. Plan ra gì?

- **A.** Đòi tạo mới tất cả những thứ trong code
- **B.** `No changes`, vì Terraform tự dò trên AWS để tìm
- **C.** Đòi xóa tất cả tài nguyên đang chạy
- **D.** Tự tải state từ repo về

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** State là thứ nối tên trong code với ID thật. Mất hay thiếu state thì Terraform coi như chưa tạo gì. ([Bài 05 trang 19](../slides/05-iac-terraform-basics.pdf))

</details>

### Câu 4

Nhóm đánh dấu `sensitive = true` cho output mật khẩu rồi commit luôn `terraform.tfstate`. Đánh giá nào đúng?

- **A.** Ổn, vì `sensitive` đã mã hóa giá trị trong state
- **B.** Ổn nếu repo để private
- **C.** Sai, phải đổi mật khẩu đã nằm trong state
- **D.** Sai, nhưng chỉ cần xóa file ở commit sau là xong

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** `sensitive` chỉ che màn hình. Đã vào lịch sử Git thì coi như lộ, đổi mật khẩu trước. ([Bài 05 trang 20](../slides/05-iac-terraform-basics.pdf))

</details>

### Câu 5

Bốn subnet tạo bằng `count` từ một danh sách. Bỏ phần tử thứ hai thì plan đòi thay cả các subnet phía sau. Sửa thế nào?

- **A.** Thêm `depends_on` nối lần lượt các subnet
- **B.** Chuyển sang `for_each` theo tên subnet
- **C.** Chạy `apply` hai lần
- **D.** Đổi tên file cho đúng thứ tự

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** `count` định danh theo số thứ tự, bỏ giữa thì số phía sau dịch lên. `for_each` định danh theo tên. ([Bài 05 trang 23](../slides/05-iac-terraform-basics.pdf))

</details>

### Câu 6

CI đang `apply` thì bạn cũng chạy `apply` và nhận `Error acquiring the state lock`. Làm gì?

- **A.** Thêm `-lock=false` để chạy tiếp
- **B.** Chạy ngay `force-unlock`
- **C.** Xóa file state trên S3 rồi init lại
- **D.** Xem ai giữ khóa và chờ họ xong

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Khóa đang làm đúng việc. Chỉ `force-unlock` khi chắc chắn không còn ai chạy. ([Bài 06 trang 5](../slides/06-terraform-advanced.pdf))

</details>

### Câu 7

Bạn chuyển resource database vào một module. Plan hiện `1 to add, 1 to destroy`. Cách nào đúng?

- **A.** Thêm khối `moved` từ địa chỉ cũ sang địa chỉ mới
- **B.** Cứ apply, dữ liệu tự chuyển sang
- **C.** Thêm `ignore_changes = all`
- **D.** Thêm `create_before_destroy`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Đổi địa chỉ trong code phải dặn bằng `moved`. Plan đúng là 0 to add, 0 to destroy. ([Bài 06 trang 16](../slides/06-terraform-advanced.pdf))

</details>

### Câu 8

Ai đó mở thêm port 22 bằng tay trong security group mà Terraform đang quản từng luật. Muốn sớm biết những thay đổi tay kiểu này, cách nào hợp lý?

- **A.** Bật versioning cho bucket state
- **B.** Ghim phiên bản provider chặt hơn
- **C.** CI chạy `plan -detailed-exitcode` theo lịch
- **D.** Đánh dấu `prevent_destroy` cho security group

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Mã thoát 2 nghĩa là có khác biệt. Thứ tạo tay ngoài state, kể cả một luật mới là resource riêng, cần thêm công cụ kiểm kê như AWS Config. ([Bài 06 trang 17](../slides/06-terraform-advanced.pdf))

</details>

### Câu 9

Yêu cầu: mật khẩu database không được xuất hiện trong state và file plan. Chọn gì?

- **A.** Biến có `sensitive = true`
- **B.** Giá trị `ephemeral` đưa vào argument write-only
- **C.** Đặt mật khẩu trong `terraform.tfvars`
- **D.** Mã hóa bucket chứa state

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Chỉ `ephemeral` đi cùng argument `_wo` mới không ghi lại. Mã hóa bucket vẫn cần nhưng giá trị vẫn nằm trong state. ([Bài 06 trang 19](../slides/06-terraform-advanced.pdf))

</details>

### Câu 10

Job plan trên GitHub Actions cần đọc AWS. Cách đăng nhập nên dùng?

- **A.** Cất access key của user quản trị vào secret
- **B.** Ghi access key vào `backend.tf` trong repo
- **C.** Dùng chung role được ghi của job apply cho tiện
- **D.** Mượn role chỉ đọc qua OIDC

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** OIDC cho credential tạm, không có khóa dài hạn. Job chạy code từ PR nên chỉ được quyền đọc. ([Bài 06 trang 26](../slides/06-terraform-advanced.pdf))

</details>

### Câu 11

Lần chạy thứ hai playbook vẫn báo một task `shell: mkdir -p /srv/shop` là `changed`. Sửa thế nào?

- **A.** Dùng module `file` với `state: directory`
- **B.** Thêm `ignore_errors: true`
- **C.** Chạy playbook với `--check`
- **D.** Đưa task xuống cuối playbook

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Module biết kiểm tra trạng thái hiện tại nên chỉ báo `changed` khi thật sự đổi. ([Bài 07 trang 10](../slides/07-ansible-configuration-management.pdf))

</details>

### Câu 12

Hai task cùng `notify` một handler khởi động lại dịch vụ, cả hai đều `changed`. Handler chạy thế nào?

- **A.** Hai lần, ngay sau mỗi task
- **B.** Một lần, ngay sau task đầu
- **C.** Một lần, ở cuối play
- **D.** Không chạy vì bị trùng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Handler được gom lại và chạy một lần sau khi các task của play xong. ([Bài 07 trang 12](../slides/07-ansible-configuration-management.pdf))

</details>

### Câu 13

Role có `shop_api_port: 8080` trong `defaults`, `group_vars/all` đặt `8081`, lệnh chạy có `-e shop_api_port=9090`. Giá trị dùng là?

- **A.** 8080, vì nằm trong role
- **B.** 9090, vì `-e` thắng tất cả
- **C.** 8081, vì `group_vars` gần máy hơn
- **D.** Báo lỗi trùng biến

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Thứ tự từ yếu tới mạnh: `defaults`, `group_vars`, `host_vars`, `vars` của role, rồi `-e`. ([Bài 07 trang 14](../slides/07-ansible-configuration-management.pdf))

</details>

### Câu 14

`vault.yml` đã mã hóa, nhưng log CI vẫn in ra token khi chạy `--diff`. Thiếu gì?

- **A.** Mật khẩu vault dài hơn
- **B.** Quyền `0600` cho `vault.yml`
- **C.** Đưa token sang `defaults`
- **D.** `no_log: true` ở task ghi token

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Vault bảo vệ file trong Git. Lúc chạy giá trị đã giải mã, muốn không in ra phải có `no_log`. ([Bài 07 trang 18](../slides/07-ansible-configuration-management.pdf))

</details>

### Câu 15

Mười máy sau load balancer, bản cấu hình mới có thể hỏng. Cách chạy nào giới hạn thiệt hại?

- **A.** Đặt `serial` và gọi thử dịch vụ sau mỗi đợt
- **B.** Tăng `forks` lên 10 cho xong nhanh
- **C.** Chạy với `--tags` để làm ít task hơn
- **D.** Bỏ handler để dịch vụ không khởi động lại

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** `serial` làm từng đợt, đợt đầu lỗi thì dừng, phần còn lại vẫn phục vụ bằng bản cũ. ([Bài 07 trang 24](../slides/07-ansible-configuration-management.pdf))

</details>

## Bạn đang ở đâu?

Bạn đã xong phần hạ tầng của Module 3: tạo bằng Terraform, cấu hình bằng Ansible. Module 4 đóng shop-api vào container và đưa nó lên Kubernetes.

Thấy bước nào chạy không ra đúng như mô tả? [Mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) giúp nhé.
