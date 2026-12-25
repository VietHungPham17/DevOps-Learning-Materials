# Lab & Quiz: AWS, Bài 01 và Bài 02

> Bản in: [01-02-aws-iam-network-compute-lab-quiz.pdf](01-02-aws-iam-network-compute-lab-quiz.pdf) | Bài giảng: [Bài 01](../notes/01-aws-foundations-iam.md), [Bài 02](../notes/02-aws-network-compute.md) | [Mục lục Module 3](../README.md)

Làm xong phần này, bạn có một tài khoản AWS khóa cẩn thận, đã tự dựng một hệ thống chạy ở hai AZ, thấy nó tự thay máy hỏng, và biết cách xóa sạch để không bị tính tiền.

| Phần | Nội dung | Thời gian | Chi phí ước tính |
|---|---|---|---|
| [Lab 1](#lab-1-tài-khoản-an-toàn-và-quyền-tối-thiểu) | Tài khoản an toàn, budget, quyền tối thiểu | 60 phút | 0 USD |
| [Lab 2](#lab-2-vpc-hai-az-một-web-server-và-một-lỗi-cố-ý) | VPC hai AZ, một web server, một lỗi cố ý | 60 phút | 0,02 USD mỗi giờ |
| [Lab 3](#lab-3-shop-api-tự-thay-máy-hỏng) | Load balancer, Auto Scaling, tắt một máy | 60 phút | 0,07 USD mỗi giờ |
| [Quiz](#quiz-nhanh) | 14 câu trắc nghiệm | 20 phút | |

> [!WARNING]
> Lab 2 và Lab 3 tạo thứ có tính tiền, trừ vào credit nếu bạn còn. Quên xóa Lab 3 trong một tháng tốn khoảng 45 USD. Hãy làm Lab 1 trước để có cảnh báo chi phí, làm liền một mạch, và luôn chạy bước dọn dẹp.

> [!NOTE]
> **Mức độ kiểm chứng:** các lệnh đã được đối chiếu với tài liệu của AWS CLI và chạy thử với bộ giả lập API trên máy, nhưng **chưa chạy trên một tài khoản AWS thật**. Màn hình Console và chữ trong kết quả có thể khác đôi chút. Gặp chỗ khác, hãy mở issue giúp.

Gõ mọi lệnh trong máy ảo `lab01` của Module 2, bằng shell bash. Trình duyệt vẫn dùng trên laptop. Tất cả file của ba lab nằm trong thư mục `~/aws-lab`. Để tạo một file, gõ `nano tên-file`, dán nội dung, rồi bấm Ctrl+O, Enter, Ctrl+X.

## Lab 1. Tài khoản an toàn và quyền tối thiểu

**Mục tiêu:** root được khóa lại, có email báo khi tốn tiền, CLI đăng nhập không cần access key, và một role chỉ làm được đúng việc cần làm.

### Chuẩn bị

- [ ] Một email có bật MFA, một thẻ thanh toán quốc tế, điện thoại có ứng dụng tạo mã MFA.
- [ ] Máy `lab01` vào được Internet.
- [ ] Đã có tài khoản AWS từ trước thì bỏ qua bước 1, nhưng nhớ là có thể không còn credit miễn phí.

#### Bước 1. Mở tài khoản

Vào `aws.amazon.com`, chọn đăng ký kiểu **Advanced**, chọn **Free plan**. Kiểu đăng ký đơn giản hơn không cho chọn Region và không có root nên không theo được lab này.

#### Bước 2. Khóa root

1. Đăng nhập bằng root. Góc trên bên phải, chọn **Security credentials**, rồi **Assign MFA device**.
2. Cùng trang đó, mục Access keys phải trống. Có thì xóa.
3. Vào trang **Account**, mục **IAM user and role access to Billing information**, bật lên.

#### Bước 3. Tạo người dùng quản trị

1. Vào IAM, User groups, tạo nhóm `quan-tri` gắn policy `AdministratorAccess`.
2. Tạo user `an`, cho phép vào Console, đưa vào nhóm `quan-tri`.
3. Đăng xuất root, đăng nhập bằng `an`, rồi gắn MFA cho `an`. Từ đây không dùng root nữa.

#### Bước 4. Cài AWS CLI v2 trong lab01

Trên Rocky Linux, đổi dòng đầu thành `sudo dnf install -y unzip curl`.

```bash
sudo apt update && sudo apt install -y unzip curl
mkdir -p ~/aws-lab && cd ~/aws-lab
MAY=$(uname -m)
curl -o awscliv2.zip \
  "https://awscli.amazonaws.com/awscli-exe-linux-$MAY.zip"
unzip -q awscliv2.zip
sudo ./aws/install
aws --version
```

Dòng cuối phải in ra bản từ 2.32 trở lên, vì `aws login` có từ bản đó.

#### Bước 5. Đăng nhập

Máy ảo không có trình duyệt nên dùng `--remote`. Lệnh in ra một địa chỉ: mở nó trên laptop, đăng nhập bằng `an`, rồi dán mã nhận được về terminal.

```bash
aws configure set region ap-southeast-1
aws login --remote
```

Xem mình đang là ai, và root đã khóa chưa:

```bash
aws sts get-caller-identity
aws iam get-account-summary --output text \
  --query 'SummaryMap.[AccountMFAEnabled,AccountAccessKeysPresent]'
```

Lệnh đầu phải có Arn kết thúc bằng `user/an`. Lệnh sau in ra `1` và `0`: root đã có MFA, và không có access key.

#### Bước 6. Đặt budget

Tạo file `ngan-sach.json`. Hai dòng `false` để thấy chi phí thật, chưa trừ credit.

```json
{ "BudgetName": "hoc-tap", "BudgetType": "COST", "TimeUnit": "MONTHLY",
  "BudgetLimit": { "Amount": "5", "Unit": "USD" },
  "CostTypes": { "IncludeCredit": false, "IncludeRefund": false } }
```

Tạo file `thong-bao.json`, đổi `ban@example.com` thành email của bạn ở **cả hai chỗ**. File này đặt hai mốc 20% và 80%.

```json
[
  { "Notification": { "NotificationType": "ACTUAL",
      "ComparisonOperator": "GREATER_THAN", "Threshold": 20 },
    "Subscribers": [
      { "SubscriptionType": "EMAIL", "Address": "ban@example.com" } ] },
  { "Notification": { "NotificationType": "ACTUAL",
      "ComparisonOperator": "GREATER_THAN", "Threshold": 80 },
    "Subscribers": [
      { "SubscriptionType": "EMAIL", "Address": "ban@example.com" } ] }
]
```

Tạo budget rồi xem lại:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
aws budgets create-budget --account-id "$ACCOUNT_ID" \
  --budget file://ngan-sach.json \
  --notifications-with-subscribers file://thong-bao.json
aws budgets describe-budgets --account-id "$ACCOUNT_ID" --output text \
  --query 'Budgets[].[BudgetName,BudgetLimit.Amount]'
```

Dòng cuối in ra `hoc-tap` và số tiền. Xem lại trong Console, mục Billing, Budgets.

> [!TIP]
> Mở terminal mới thì biến `ACCOUNT_ID` không còn. Chạy lại dòng đầu của khối lệnh trên.

#### Bước 7. Viết một policy vừa đủ

Yêu cầu: bạn an được xem máy EC2 ở Singapore, bật tắt máy của shop-api, và không bao giờ được xóa máy. Tạo file `shop-dev.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "XemEC2", "Effect": "Allow",
      "Action": "ec2:Describe*", "Resource": "*",
      "Condition": { "StringEquals": {
        "aws:RequestedRegion": "ap-southeast-1" } } },
    { "Sid": "BatTatMayCuaShop", "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"],
      "Resource": "arn:aws:ec2:ap-southeast-1:*:instance/*",
      "Condition": { "StringEquals": {
        "aws:ResourceTag/Project": "shop-api" } } },
    { "Sid": "KhongAiDuocXoaMay", "Effect": "Deny",
      "Action": "ec2:TerminateInstances", "Resource": "*" }
  ]
}
```

#### Bước 8. Kiểm tra policy trước khi giao

Lệnh đầu bắt lỗi viết sai, in ra danh sách rỗng là tốt. Lệnh sau hỏi AWS "nếu làm việc này thì sao" mà không chạm vào máy nào.

```bash
aws accessanalyzer validate-policy --policy-type IDENTITY_POLICY \
  --policy-document file://shop-dev.json --query 'findings[].issueCode'

aws iam simulate-custom-policy \
  --policy-input-list "$(cat shop-dev.json)" \
  --action-names ec2:StopInstances ec2:TerminateInstances \
    ec2:RebootInstances \
  --resource-arns "arn:aws:ec2:ap-southeast-1:$ACCOUNT_ID:instance/*" \
  --context-entries "ContextKeyName=aws:ResourceTag/Project,\
ContextKeyValues=shop-api,ContextKeyType=string" \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' \
  --output text
```

| Action | Kết quả mong đợi | Vì sao |
|---|---|---|
| StopInstances | `allowed` | Đúng tag, đúng Region |
| TerminateInstances | `explicitDeny` | Có câu Deny |
| RebootInstances | `implicitDeny` | Chưa ai cho phép |

Đổi `shop-api` ở dòng `--context-entries` thành `shop-web` rồi chạy lại: StopInstances chuyển thành `implicitDeny`.

> [!NOTE]
> Phải viết `"$(cat shop-dev.json)"`. Tham số này nhận một danh sách, nên viết `file://shop-dev.json` thì CLI cắt nội dung file thành từng ký tự.

#### Bước 9. Tạo role

Trust policy ghi ai được mượn role, ở đây chỉ có user `an`.

```bash
cat > trust.json <<EOF
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::$ACCOUNT_ID:user/an" },
    "Action": "sts:AssumeRole" } ] }
EOF
aws iam create-policy --policy-name ShopDev \
  --policy-document file://shop-dev.json
aws iam create-role --role-name shop-dev \
  --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name shop-dev \
  --policy-arn "arn:aws:iam::$ACCOUNT_ID:policy/ShopDev"
```

#### Bước 10. Thêm một profile để CLI tự mượn role

Gõ lệnh nào có `--profile shop-dev` thì CLI mượn role rồi mới chạy.

```bash
R="arn:aws:iam::$ACCOUNT_ID:role/shop-dev"
aws configure set role_arn "$R" --profile shop-dev
aws configure set source_profile default --profile shop-dev
aws configure set role_session_name an --profile shop-dev
aws configure set region ap-southeast-1 --profile shop-dev
```

#### Bước 11. Thử ba việc bằng role

IAM cần ít giây để cập nhật. Lệnh đầu báo lỗi AssumeRole thì đợi một lát rồi gõ lại.

```bash
aws ec2 describe-instances --profile shop-dev \
  --query 'length(Reservations)'
aws iam list-users --profile shop-dev
aws ec2 describe-instances --profile shop-dev --region us-east-1
```

| Lệnh | Kết quả mong đợi |
|---|---|
| Thứ nhất | `0`, tức là được xem, chỉ là chưa có máy nào |
| Thứ hai | `AccessDenied` ... `no identity-based policy allows` |
| Thứ ba | `UnauthorizedOperation`, vì policy chỉ cho Singapore |

#### Bước 12. Tìm lại dấu vết trong CloudTrail

Đợi khoảng 5 đến 15 phút. IAM là dịch vụ toàn cầu, sự kiện của nó nằm ở `us-east-1`.

```bash
aws cloudtrail lookup-events --region us-east-1 --output table \
  --lookup-attributes AttributeKey=EventName,AttributeValue=ListUsers \
  --query 'Events[].[EventTime,EventName,Username]'
```

Bạn sẽ thấy lần gọi `ListUsers` vừa bị chặn.

### Tự kiểm tra Lab 1

- [ ] Root có MFA, không có access key, và bạn đang không đăng nhập bằng root.
- [ ] File `~/.aws/credentials` không tồn tại hoặc không có khóa nào.
- [ ] Đã có budget 5 USD, email là của bạn.
- [ ] Giải thích được vì sao lệnh thứ hai và thứ ba ở bước 11 bị chặn, mỗi lệnh một lý do.

### Dọn dẹp Lab 1

User, MFA, budget và role đều miễn phí, hãy giữ lại. Hết buổi thì gõ `aws logout`.

## Lab 2. VPC hai AZ, một web server và một lỗi cố ý

**Mục tiêu:** tự dựng mạng bằng CLI, đưa một trang web lên Internet, vào máy mà không mở port 22, rồi tìm ra vì sao trang web biến mất.

### Chuẩn bị

- [ ] Lab 1 đã xong, `aws sts get-caller-identity` ra user `an`.
- [ ] Đang đứng trong thư mục `~/aws-lab`.
- [ ] Có `don-dep.sh` và `kiem-tra.sh` trong thư mục **trước khi tạo bất cứ thứ gì**. Hai file ngay bên dưới.

<details>
<summary><b>don-dep.sh</b>: xóa mọi thứ của Lab 2 và Lab 3 (mở ra để chép)</summary>

```bash
#!/usr/bin/env bash
# Xóa mọi thứ của Lab 2 và Lab 3 theo thứ tự phụ thuộc. Chạy lại không sao
set -uo pipefail
export AWS_REGION=ap-southeast-1 AWS_PAGER=""
TAG="Name=tag:Project,Values=shop-lab"

echo "1. Auto Scaling group. Phải xóa đầu tiên, nếu không nó tạo lại máy"
nhom() {
  aws autoscaling describe-auto-scaling-groups \
    --auto-scaling-group-names shop-api \
    --query 'AutoScalingGroups[].AutoScalingGroupName' --output text
}
if [ -n "$(nhom)" ]; then
  aws autoscaling delete-auto-scaling-group \
    --auto-scaling-group-name shop-api --force-delete
  while [ -n "$(nhom)" ]; do sleep 10; done
fi

echo "2. Load balancer, rồi tới target group và launch template"
LB=$(aws elbv2 describe-load-balancers --names shop-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text 2> /dev/null)
if [ -n "$LB" ]; then
  aws elbv2 delete-load-balancer --load-balancer-arn "$LB"
  aws elbv2 wait load-balancers-deleted --load-balancer-arns "$LB"
fi
# Tới đây mới xóa được target group, vì listener đã mất theo load balancer
TG=$(aws elbv2 describe-target-groups --names shop-api \
  --query 'TargetGroups[0].TargetGroupArn' --output text 2> /dev/null)
[ -n "$TG" ] && aws elbv2 delete-target-group --target-group-arn "$TG"
aws ec2 delete-launch-template --launch-template-name shop-api &> /dev/null

echo "3. Máy EC2 còn lại"
MAY=$(aws ec2 describe-instances --filters "$TAG" \
  Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query 'Reservations[].Instances[].InstanceId' --output text)
if [ -n "$MAY" ]; then
  # $MAY không đặt trong nháy kép là cố ý, để tách thành nhiều ID
  # shellcheck disable=SC2086
  aws ec2 terminate-instances --instance-ids $MAY > /dev/null
  # shellcheck disable=SC2086
  aws ec2 wait instance-terminated --instance-ids $MAY
fi

echo "4. Security group, route table, subnet, internet gateway, VPC"
xoa_mang() {
  local vpc=$1 loc="Name=vpc-id,Values=$1" ten id
  # Luật của shop-app nhắc tới shop-alb, nên xóa shop-app trước
  for ten in shop-app shop-alb shop-web; do
    id=$(aws ec2 describe-security-groups --filters "$loc" \
      "Name=group-name,Values=$ten" \
      --query 'SecurityGroups[].GroupId' --output text)
    [ -z "$id" ] && continue
    # Card mạng của load balancer có thể mất vài phút mới được gỡ
    for _ in $(seq 1 20); do
      aws ec2 delete-security-group --group-id "$id" &> /dev/null && break
      sleep 15
    done
  done
  for id in $(aws ec2 describe-route-tables --filters "$loc" "$TAG" \
    --query 'RouteTables[].RouteTableId' --output text); do
    for gan in $(aws ec2 describe-route-tables --route-table-ids "$id" \
      --query 'RouteTables[].Associations[].RouteTableAssociationId' \
      --output text); do
      aws ec2 disassociate-route-table --association-id "$gan"
    done
    aws ec2 delete-route-table --route-table-id "$id"
  done
  for id in $(aws ec2 describe-subnets --filters "$loc" \
    --query 'Subnets[].SubnetId' --output text); do
    aws ec2 delete-subnet --subnet-id "$id"
  done
  for id in $(aws ec2 describe-internet-gateways \
    --filters "Name=attachment.vpc-id,Values=$vpc" \
    --query 'InternetGateways[].InternetGatewayId' --output text); do
    aws ec2 detach-internet-gateway --internet-gateway-id "$id" \
      --vpc-id "$vpc"
    aws ec2 delete-internet-gateway --internet-gateway-id "$id"
  done
  aws ec2 delete-vpc --vpc-id "$vpc" && echo "   Đã xóa $vpc"
}
for v in $(aws ec2 describe-vpcs --filters "$TAG" \
  --query 'Vpcs[].VpcId' --output text); do
  xoa_mang "$v"
done

echo "5. Role của máy EC2"
R=shop-lab-ssm
aws iam remove-role-from-instance-profile \
  --instance-profile-name "$R" --role-name "$R" 2> /dev/null
aws iam delete-instance-profile --instance-profile-name "$R" 2> /dev/null
aws iam detach-role-policy --role-name "$R" --policy-arn \
  arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore 2> /dev/null
aws iam delete-role --role-name "$R" 2> /dev/null

rm -f lab.env
echo "Xong. Chạy tiếp: bash kiem-tra.sh"
```

</details>

<details>
<summary><b>kiem-tra.sh</b>: đếm những thứ còn tính tiền (mở ra để chép)</summary>

```bash
#!/usr/bin/env bash
# Đếm những thứ còn tính tiền trong Region của lab
export AWS_REGION=ap-southeast-1 AWS_PAGER=""
dem() {
  local ten=$1; shift
  printf '%-22s %s\n' "$ten" "$(aws "$@" --output text)"
}

dem "EC2 instance" ec2 describe-instances \
  --filters Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query 'length(Reservations[].Instances[])'
dem "EBS volume" ec2 describe-volumes --query 'length(Volumes)'
dem "Elastic IP" ec2 describe-addresses --query 'length(Addresses)'
dem "NAT gateway" ec2 describe-nat-gateways \
  --filter Name=state,Values=pending,available --query 'length(NatGateways)'
dem "Load balancer" elbv2 describe-load-balancers \
  --query 'length(LoadBalancers)'
dem "Auto Scaling group" autoscaling describe-auto-scaling-groups \
  --query 'length(AutoScalingGroups)'
dem "VPC shop-lab" ec2 describe-vpcs \
  --filters Name=tag:Project,Values=shop-lab --query 'length(Vpcs)'
```

</details>

#### Bước 1. Dựng mạng

Script `mang.sh` tạo một VPC, bốn subnet ở hai AZ, một Internet Gateway và một route table. Đoạn đáng đọc nhất là đoạn làm cho hai subnet thành public, có chú thích "Route table cho subnet public". Tạo file `mang.sh`:

```bash
#!/usr/bin/env bash
# Dựng mạng: 1 VPC, 2 AZ, mỗi AZ một subnet public và một private
set -euo pipefail
export AWS_REGION=ap-southeast-1 AWS_PAGER=""

nhan() {
  echo "ResourceType=$1,Tags=[{Key=Name,Value=$2},{Key=Project,Value=shop-lab}]"
}

VPC_ID=$(aws ec2 create-vpc --cidr-block 10.20.0.0/16 \
  --tag-specifications "$(nhan vpc shop-vpc)" \
  --query Vpc.VpcId --output text)

# Lấy hai AZ thường, bỏ qua Local Zone
read -r AZ_A AZ_B <<< "$(aws ec2 describe-availability-zones \
  --filters Name=opt-in-status,Values=opt-in-not-required \
  --query 'AvailabilityZones[0:2].ZoneName' --output text)"

subnet() {
  aws ec2 create-subnet --vpc-id "$VPC_ID" --availability-zone "$1" \
    --cidr-block "$2" --tag-specifications "$(nhan subnet "$3")" \
    --query Subnet.SubnetId --output text
}
PUB_A=$(subnet "$AZ_A" 10.20.0.0/24 public-a)
PUB_B=$(subnet "$AZ_B" 10.20.1.0/24 public-b)
PRI_A=$(subnet "$AZ_A" 10.20.10.0/24 private-a)
PRI_B=$(subnet "$AZ_B" 10.20.11.0/24 private-b)

# Cổng ra Internet, gắn vào VPC
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications "$(nhan internet-gateway shop-igw)" \
  --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id "$IGW_ID" \
  --vpc-id "$VPC_ID"

# Route table cho subnet public. Subnet private dùng bảng mặc định
PUB_RT=$(aws ec2 create-route-table --vpc-id "$VPC_ID" \
  --tag-specifications "$(nhan route-table shop-public)" \
  --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id "$PUB_RT" \
  --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW_ID" > /dev/null
for s in "$PUB_A" "$PUB_B"; do
  aws ec2 associate-route-table --route-table-id "$PUB_RT" \
    --subnet-id "$s" > /dev/null
done

# AMI mới nhất của Amazon Linux 2023, AWS công bố qua Parameter Store
AMI=$(aws ssm get-parameter --query Parameter.Value --output text --name \
  /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64)

cat > lab.env <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export VPC_ID=$VPC_ID PUB_RT=$PUB_RT AMI=$AMI
export PUB_A=$PUB_A PUB_B=$PUB_B PRI_A=$PRI_A PRI_B=$PRI_B
EOF
cat lab.env
```

Rồi chạy:

```bash
bash mang.sh
```

Script in ra các ID và cất vào `lab.env`. Subnet private không gắn route table nào, nên dùng bảng mặc định, chỉ có đường nội bộ.

#### Bước 2. Tạo role cho máy EC2

Role này cho phép máy nói chuyện với Session Manager, ngoài ra không làm được gì khác. Tạo file `ec2-trust.json`:

```json
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole" } ] }
```

```bash
aws iam create-role --role-name shop-lab-ssm \
  --assume-role-policy-document file://ec2-trust.json
aws iam attach-role-policy --role-name shop-lab-ssm \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name shop-lab-ssm
aws iam add-role-to-instance-profile \
  --instance-profile-name shop-lab-ssm --role-name shop-lab-ssm
aws iam wait instance-profile-exists --instance-profile-name shop-lab-ssm
sleep 15
```

#### Bước 3. Chuẩn bị user data

Script cài nginx, hỏi IMDSv2 xem máy có ID gì, rồi ghi ra trang chủ. Nó chạy một lần khi máy khởi động lần đầu. Tạo file `web.sh`:

```bash
#!/bin/bash
# User data: chạy một lần, bằng root, ở lần khởi động đầu tiên
dnf install -y nginx

IMDS=http://169.254.169.254/latest
TOKEN=$(curl -s -X PUT "$IMDS/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
md() { curl -s -H "X-aws-ec2-metadata-token: $TOKEN" "$IMDS/meta-data/$1"; }

echo "shop-web OK: $(md instance-id) ($(md placement/availability-zone))" \
  > /usr/share/nginx/html/index.html
systemctl enable --now nginx
```

#### Bước 4. Tạo security group

Chỉ mở port 80, và chỉ cho địa chỉ IP nhà bạn. Không có port 22.

```bash
source lab.env
MY_IP=$(curl -4s https://checkip.amazonaws.com)

WEB_SG=$(aws ec2 create-security-group --group-name shop-web \
  --description "HTTP tu may cua toi" --vpc-id "$VPC_ID" \
  --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$WEB_SG" \
  --protocol tcp --port 80 --cidr "$MY_IP/32"
```

#### Bước 5. Tạo máy EC2

Chú ý hai dòng: role gắn vào máy, và bắt buộc IMDSv2. Lệnh wait mất vài phút.

```bash
NHAN="{Key=Name,Value=shop-web},{Key=Project,Value=shop-lab}"
WEB_ID=$(aws ec2 run-instances --instance-type t3.micro \
  --image-id "$AMI" \
  --subnet-id "$PUB_A" --security-group-ids "$WEB_SG" \
  --associate-public-ip-address \
  --iam-instance-profile Name=shop-lab-ssm \
  --metadata-options HttpTokens=required \
  --user-data file://web.sh \
  --tag-specifications "ResourceType=instance,Tags=[$NHAN]" \
  --query 'Instances[0].InstanceId' --output text)

aws ec2 wait instance-status-ok --instance-ids "$WEB_ID"
WEB_IP=$(aws ec2 describe-instances --instance-ids "$WEB_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export WEB_SG=$WEB_SG WEB_ID=$WEB_ID WEB_IP=$WEB_IP" >> lab.env
```

#### Bước 6. Mở trang web

Máy báo sẵn sàng rồi vẫn cần thêm một hai phút để cài nginx.

```bash
curl -m 5 "http://$WEB_IP"
```

Kết quả mong đợi, ID máy sẽ khác:

```text
shop-web OK: i-0123456789abcdef0 (ap-southeast-1a)
```

#### Bước 7. Vào máy bằng Session Manager

Cài plugin một lần. Rocky Linux dùng gói `.rpm`, xem trang tài liệu của Session Manager plugin.

```bash
G=ubuntu_64bit; [ "$(uname -m)" = aarch64 ] && G=ubuntu_arm64
U=https://s3.amazonaws.com/session-manager-downloads/plugin/latest
curl -o smp.deb "$U/$G/session-manager-plugin.deb"
sudo dpkg -i smp.deb
```

Mở phiên làm việc:

```bash
aws ssm start-session --target "$WEB_ID"
```

Dấu nhắc đổi, bạn đang ở trong máy EC2. Thử vài lệnh rồi gõ `exit`:

```bash
whoami
systemctl is-active nginx
sudo ss -ltnp
curl -s localhost
sudo tail -n 5 /var/log/cloud-init-output.log
```

`whoami` ra `ssm-user`, và trong danh sách port không ai cần vào port 22 từ ngoài cả.

> [!TIP]
> Chưa muốn cài plugin? Mở máy trong Console, chọn Connect, rồi tab Session Manager. Kết quả như nhau.

#### Bước 8. Tự làm hỏng

<details>
<summary><b>pha.sh</b>: chép về, đừng đọc kỹ để còn tự tìm nguyên nhân</summary>

```bash
#!/usr/bin/env bash
# Gây một lỗi. Đừng đọc kỹ nếu muốn tự tìm nguyên nhân
source lab.env
A=$(aws ec2 describe-route-tables --route-table-ids "$PUB_RT" --output text \
  --query "RouteTables[0].Associations[?SubnetId=='$PUB_A'] \
           | [0].RouteTableAssociationId")
aws ec2 disassociate-route-table --association-id "$A"
```

</details>

Chạy nó rồi mở lại trang web. Lần này lệnh chờ 5 giây và báo timed out.

```bash
bash pha.sh
curl -m 5 "http://$WEB_IP"
```

#### Bước 9. Tìm nguyên nhân

Đi từ ngoài vào trong. Chạy từng lệnh, ghi lại điều nhìn thấy trước khi xem lời giải.

```bash
# 1. Máy có chạy không, có IP công cộng không
aws ec2 describe-instances --instance-ids "$WEB_ID" --output table \
  --query 'Reservations[0].Instances[0].[State.Name,PublicIpAddress,SubnetId]'
# 2. Security group có mở port 80 cho IP của mình không
aws ec2 describe-security-groups --group-ids "$WEB_SG" --output table \
  --query 'SecurityGroups[0].IpPermissions[].[FromPort,IpRanges[0].CidrIp]'
# 3. Subnet đang dùng route table nào, có đường 0.0.0.0/0 không
aws ec2 describe-route-tables --output table \
  --filters "Name=association.subnet-id,Values=$PUB_A" \
  --query 'RouteTables[].Routes[].[DestinationCidrBlock,GatewayId]'
# 4. Bảng mặc định của VPC
aws ec2 describe-route-tables --output table \
  --filters "Name=vpc-id,Values=$VPC_ID" Name=association.main,Values=true \
  --query 'RouteTables[].Routes[].[DestinationCidrBlock,GatewayId]'
```

#### Bước 10. Ghi lại điều bạn thấy

| Câu hỏi | Bạn thấy gì? | Ổn hay không? |
|---|---|---|
| 1. Máy chạy, có IP công cộng? | | |
| 2. Security group mở port 80 cho IP của mình? | | |
| 3. Subnet có route table riêng? | | |
| 4. Bảng mặc định có đường 0.0.0.0/0? | | |

#### Bước 11. Lời giải và cách sửa

<details>
<summary>Mở khi bạn đã điền xong bảng ở bước 10</summary>

Câu 1 và 2 ổn. Câu 3 trả về **trống**: subnet `public-a` không còn gắn với route table nào, nên rơi về bảng mặc định. Câu 4 cho thấy bảng đó chỉ có đường nội bộ, gói trả lời không có lối ra Internet. Gắn lại là xong:

```bash
aws ec2 associate-route-table --route-table-id "$PUB_RT" --subnet-id "$PUB_A"
curl -m 5 "http://$WEB_IP"
```

</details>

### Dọn dẹp Lab 2, bắt buộc

Làm tiếp Lab 3 ngay thì vẫn chạy bước này rồi dựng lại, vì Lab 3 bắt đầu từ mạng sạch. `don-dep.sh` dùng chung cho cả hai lab, chạy lại nhiều lần không sao. Điều quan trọng là **thứ tự**:

| Thứ tự | Xóa gì | Vì sao phải lúc này |
|---|---|---|
| 1 | Auto Scaling group | Xóa máy trước thì nhóm tạo lại máy khác |
| 2 | Load balancer, rồi target group | Listener còn dùng thì không xóa được target group |
| 3 | Máy EC2 còn lại | Máy còn thì subnet và security group còn bị giữ |
| 4 | Security group shop-app, rồi shop-alb | Luật của shop-app nhắc tới shop-alb |
| 5 | Route table, subnet, gateway, VPC | VPC phải trống mới xóa được |
| 6 | Role và instance profile | Miễn phí, xóa cho gọn |

```bash
bash don-dep.sh
bash kiem-tra.sh
```

```text
EC2 instance           0
EBS volume             0
Elastic IP             0
NAT gateway            0
Load balancer          0
Auto Scaling group     0
VPC shop-lab           0
```

Cả bảy dòng phải là `0`. Tài khoản còn máy khác của bạn thì con số khác 0, hãy chắc chắn đó là thứ bạn muốn giữ.

### Tự kiểm tra Lab 2

- [ ] Mở được trang web, và nói được ba điều kiện để một máy nhận được khách từ Internet.
- [ ] Đã vào máy mà không có file khóa, không mở port 22.
- [ ] Tìm ra lỗi bằng lệnh, và giải thích được vì sao triệu chứng là timeout.
- [ ] `kiem-tra.sh` ra toàn số 0.

## Lab 3. shop-api tự thay máy hỏng

**Mục tiêu:** hai máy ở hai AZ, nằm trong subnet private, đứng sau một load balancer. Bạn sẽ xóa một máy và xem hệ thống tự lành.

### Chuẩn bị

- [ ] Lab 2 đã dọn xong, `kiem-tra.sh` ra toàn số 0.
- [ ] Có khoảng một giờ liền mạch. Load balancer tính tiền từng giờ.
- [ ] Đã tạo ba file `shop-api.sh`, `cpu50.json`, `theo-doi.sh` dưới đây.

File `shop-api.sh`, user data dựng một API nhỏ bằng python3 có sẵn trong máy:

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
    "/healthz": {"status": "ok"},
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

File `cpu50.json`:

```json
{ "PredefinedMetricSpecification": {
    "PredefinedMetricType": "ASGAverageCPUUtilization" },
  "TargetValue": 50.0 }
```

File `theo-doi.sh`:

```bash
#!/usr/bin/env bash
# Mỗi 10 giây: mã HTTP và trạng thái từng máy. Dừng bằng Ctrl+C
source lab.env
while true; do
  MA=$(curl -s -m 3 -o /dev/null -w '%{http_code}' "http://$LB_DNS/")
  MAY=$(aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
    --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State]' \
    --output text | tr '\t\n' '= ')
  echo "$(date +%T)  HTTP $MA  $MAY"
  sleep 10
done
```

#### Bước 1. Dựng lại mạng

```bash
bash mang.sh
source lab.env
```

#### Bước 2. Tạo hai security group

Khách chỉ gọi được load balancer, load balancer mới gọi được shop-api.

```bash
MY_IP=$(curl -4s https://checkip.amazonaws.com)

ALB_SG=$(aws ec2 create-security-group --group-name shop-alb \
  --description "HTTP vao load balancer" --vpc-id "$VPC_ID" \
  --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$ALB_SG" \
  --protocol tcp --port 80 --cidr "$MY_IP/32"

APP_SG=$(aws ec2 create-security-group --group-name shop-app \
  --description "Chi nhan tu load balancer" --vpc-id "$VPC_ID" \
  --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$APP_SG" \
  --protocol tcp --port 8080 --source-group "$ALB_SG"
```

#### Bước 3. Tạo target group

Hỏi `/healthz` mỗi 10 giây, hai lần đạt là khỏe, hai lần trượt là hỏng.

```bash
TG_ARN=$(aws elbv2 create-target-group --name shop-api \
  --protocol HTTP --port 8080 --vpc-id "$VPC_ID" --target-type instance \
  --health-check-path /healthz --health-check-interval-seconds 10 \
  --healthy-threshold-count 2 --unhealthy-threshold-count 2 \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 modify-target-group-attributes --target-group-arn "$TG_ARN" \
  --attributes Key=deregistration_delay.timeout_seconds,Value=30
```

#### Bước 4. Tạo load balancer

Lệnh wait mất vài phút.

```bash
LB_ARN=$(aws elbv2 create-load-balancer --name shop-alb \
  --type application --scheme internet-facing \
  --subnets "$PUB_A" "$PUB_B" --security-groups "$ALB_SG" \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
aws elbv2 create-listener --load-balancer-arn "$LB_ARN" \
  --protocol HTTP --port 80 \
  --default-actions "Type=forward,TargetGroupArn=$TG_ARN"
aws elbv2 wait load-balancer-available --load-balancer-arns "$LB_ARN"
LB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns "$LB_ARN" \
  --query 'LoadBalancers[0].DNSName' --output text)
echo "export APP_SG=$APP_SG TG_ARN=$TG_ARN LB_DNS=$LB_DNS" >> lab.env
curl -i -m 5 "http://$LB_DNS"
```

Kết quả mong đợi: `503 Service Temporarily Unavailable`. Load balancer đã chạy, chỉ là chưa có máy nào phía sau.

#### Bước 5. Tạo launch template

`shop-api.sh` không tải gì từ Internet, nên máy nằm ở subnet private vẫn chạy được và bạn không cần NAT gateway.

```bash
USER_DATA=$(base64 < shop-api.sh | tr -d '\n')
cat > launch-template.json <<EOF
{
  "ImageId": "$AMI",
  "InstanceType": "t3.micro",
  "SecurityGroupIds": ["$APP_SG"],
  "MetadataOptions": { "HttpTokens": "required" },
  "UserData": "$USER_DATA"
}
EOF
aws ec2 create-launch-template --launch-template-name shop-api \
  --launch-template-data file://launch-template.json \
  --query LaunchTemplate.LaunchTemplateId
```

#### Bước 6. Tạo Auto Scaling group

Hai dòng quan trọng nhất: subnet private ở hai AZ, và health check kiểu ELB.

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name shop-api \
  --launch-template 'LaunchTemplateName=shop-api,Version=$Latest' \
  --min-size 2 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "$PRI_A,$PRI_B" \
  --target-group-arns "$TG_ARN" \
  --health-check-type ELB --health-check-grace-period 60 \
  --default-instance-warmup 60 \
  --tags Key=Project,Value=shop-lab,PropagateAtLaunch=true \
         Key=Name,Value=shop-api,PropagateAtLaunch=true
```

Gắn mốc CPU 50%:

```bash
aws autoscaling put-scaling-policy --auto-scaling-group-name shop-api \
  --policy-name cpu-50 --policy-type TargetTrackingScaling \
  --target-tracking-configuration file://cpu50.json --query PolicyName
```

#### Bước 7. Gọi thử

Đợi hai máy khỏe rồi gọi sáu lần. Bạn sẽ thấy hai ID máy ở hai AZ khác nhau.

```bash
aws elbv2 wait target-in-service --target-group-arn "$TG_ARN"
for i in 1 2 3 4 5 6; do curl -s "http://$LB_DNS/"; done
```

```text
{"app": "shop-api", "may": "i-0aaa...", "az": "ap-southeast-1a"}
{"app": "shop-api", "may": "i-0bbb...", "az": "ap-southeast-1b"}
```

#### Bước 8. Xóa một máy

Mở terminal thứ hai vào `lab01`, vào cùng thư mục, để script này chạy. Cứ 10 giây nó in mã HTTP và trạng thái từng máy.

```bash
bash theo-doi.sh
```

Rồi ở terminal thứ nhất:

```bash
NAN_NHAN=$(aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names shop-api --output text \
  --query 'AutoScalingGroups[0].Instances[0].InstanceId')
aws ec2 terminate-instances --instance-ids "$NAN_NHAN"
```

#### Bước 9. Xem hệ thống tự lành

Nhìn terminal thứ hai trong vài phút.

| Bạn sẽ thấy | Nghĩa là |
|---|---|
| Một máy chuyển sang draining hoặc unhealthy, rồi biến mất | ALB ngừng chia request cho nó |
| Có thể có vài dòng 502 hoặc 504, rồi lại toàn 200 | Vài request rơi đúng lúc máy đang tắt |
| Vài phút sau có một ID mới: initial, rồi healthy | Auto Scaling đã tạo máy thay thế |

Xem lại những gì nhóm đã làm:

```bash
aws autoscaling describe-scaling-activities --max-items 5 \
  --auto-scaling-group-name shop-api --output table \
  --query 'Activities[].[StartTime,StatusCode,Description]'
```

### Dọn dẹp Lab 3, bắt buộc

Dừng `theo-doi.sh` bằng Ctrl+C trước. Bước security group có thể đợi vài phút.

```bash
bash don-dep.sh
bash kiem-tra.sh
```

Hôm sau mở Billing trong Console xem lại một lần, vì số liệu chi phí cập nhật chậm.

### Tự kiểm tra Lab 3

- [ ] Thấy hai máy ở hai AZ trả lời luân phiên.
- [ ] Máy thay thế xuất hiện mà bạn không gõ lệnh tạo máy nào.
- [ ] Giải thích được vì sao máy ở subnet private vẫn phục vụ được khách.
- [ ] `kiem-tra.sh` ra toàn số 0.

## Nếu bị vướng

| Bạn thấy | Thường là do | Thử cách này |
|---|---|---|
| Unable to locate credentials, hoặc báo hết hạn | Phiên đăng nhập đã hết, dài nhất 12 giờ | Gõ lại `aws login --remote` |
| Invalid IAM Instance Profile name | Role vừa tạo, EC2 chưa kịp thấy | Đợi 15 giây rồi chạy lại riêng lệnh tạo máy |
| VcpuLimitExceeded | Tài khoản mới có hạn mức vCPU thấp | Xóa máy thừa, hoặc xin tăng ở Service Quotas |
| curl timeout dù chưa phá gì | IP nhà bạn đổi, hoặc đang bật VPN | Tắt VPN. IP đã đổi thì thêm IP mới vào security group |
| TargetNotConnected khi vào Session Manager | Agent chưa kịp báo danh, hoặc máy thiếu role | Đợi hai phút. Vẫn lỗi thì xem máy đã gắn role chưa |
| Target mãi unhealthy | Sai port, hoặc user data lỗi | Xem luật 8080 của shop-app, chép lại `shop-api.sh` rồi dựng lại |
| DependencyViolation khi xóa | Vẫn còn thứ đang dùng tài nguyên đó | Đợi vài phút rồi chạy lại `don-dep.sh` |
| Biến như `$VPC_ID` bị rỗng | Mở terminal mới | Vào `~/aws-lab`, gõ `source lab.env` |

## Quiz nhanh

Mỗi câu có một đáp án đúng. Câu 1 đến 7 thuộc Bài 01, còn lại thuộc Bài 02. Hãy tự trả lời rồi mới mở đáp án.

### Câu 1

Hôm qua bạn tạo ba máy EC2. Sáng nay mở Console, danh sách máy trống trơn, không có email cảnh báo nào. Nên xem gì trước?

- **A.** CloudTrail, tìm người xóa máy
- **B.** Region đang chọn trên Console
- **C.** Đăng nhập root để thấy đủ máy
- **D.** Nhờ AWS khôi phục ba máy

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Máy EC2 thuộc về một Region. Console đang mở Tokyo thì không hiện máy ở Singapore. Đúng Region mà vẫn không thấy, lúc đó hãy tìm trong CloudTrail. ([Bài 01 trang 5](../slides/01-aws-foundations-iam.pdf))

</details>

### Câu 2

Bạn đặt budget 5 USD với email ở mốc 80%, rồi để quên một NAT gateway. Chi phí đã vượt 5 USD. Chuyện gì xảy ra?

- **A.** AWS dừng mọi máy tới tháng sau
- **B.** NAT gateway tự bị xóa
- **C.** Thẻ bị khóa tới khi nâng budget
- **D.** NAT gateway chạy và vẫn tốn tiền

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Budget chỉ gửi cảnh báo, và email có thể tới trễ gần một ngày. Muốn dừng tính tiền, bạn phải tự xóa NAT gateway. ([Bài 01 trang 12](../slides/01-aws-foundations-iam.pdf))

</details>

### Câu 3

User an thuộc nhóm có AdministratorAccess. Một policy khác gắn thẳng vào an có câu Deny cho `ec2:TerminateInstances`. An xóa máy thì sao?

- **A.** Bị chặn, vì có một câu Deny khớp
- **B.** Được, vì quyền admin rộng hơn
- **C.** Được, vì nhóm được xét trước
- **D.** Bị chặn, vì an không phải root

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** AWS gom mọi policy lại rồi xét. Chỉ cần một câu Deny khớp là chặn, dù có bao nhiêu câu Allow và nằm ở đâu. ([Bài 01 trang 17](../slides/01-aws-foundations-iam.pdf))

</details>

### Câu 4

shop-api chạy trên EC2 cần đọc file trong một bucket S3. Cách nào nên dùng?

- **A.** Ghi access key vào file cấu hình
- **B.** Truyền access key qua user data
- **C.** Gắn cho máy role đọc bucket đó
- **D.** Mở bucket cho cả Internet đọc

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Máy mang role thì SDK tự lấy credential tạm và tự đổi. Không có khóa nào nằm trong file, trong user data hay trong Git. ([Bài 01 trang 15](../slides/01-aws-foundations-iam.pdf))

</details>

### Câu 5

Bạn vừa lỡ push một access key đang dùng lên repo công khai. Việc đầu tiên là gì?

- **A.** Xóa commit rồi force push
- **B.** Vô hiệu hóa key đó trên AWS
- **C.** Chuyển repo sang chế độ private
- **D.** Đổi mật khẩu đăng nhập Console

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Bot quét GitHub liên tục, nên coi như key đã bị lấy. Khóa key trước, rồi xem CloudTrail để biết key đã bị dùng làm gì, sau cùng mới dọn Git. ([Bài 01 trang 18](../slides/01-aws-foundations-iam.pdf))

</details>

### Câu 6

Lỗi AccessDenied có câu `no identity-based policy allows`. Hiểu thế nào cho đúng?

- **A.** Chưa ai cho phép action này
- **B.** Có câu Deny chặn action này
- **C.** Phiên đăng nhập đã hết hạn
- **D.** S3 chưa bật trong Region này

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Đây là implicit deny: chưa ai cho. Nếu có câu Deny, thông báo sẽ ghi “with an explicit deny”. Hết hạn đăng nhập thì lỗi nói về token. ([Bài 01 trang 25](../slides/01-aws-foundations-iam.pdf))

</details>

### Câu 7

Bạn vừa `aws login` bằng user an, nhưng CLI vẫn báo mình là một user cũ. Vì sao?

- **A.** IAM chưa kịp cập nhật
- **B.** User an chưa được gắn MFA
- **C.** CLI cần khởi động lại máy
- **D.** Biến shell còn access key cũ

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** CLI dùng credential đầu tiên tìm thấy, và biến môi trường đứng trước profile. Dùng `unset` xóa các biến AWS_ cũ đi. ([Bài 01 trang 23](../slides/01-aws-foundations-iam.pdf))

</details>

### Câu 8

Bạn tạo thêm subnet tên `public-c`. Máy trong đó có IP công cộng, security group mở port 80, mà curl từ ngoài chỉ thấy timeout. Khả năng cao nhất?

- **A.** Tên subnet sai quy tắc của AWS
- **B.** Subnet nhỏ nên hết địa chỉ IP
- **C.** Thiếu đường tới Internet Gateway
- **D.** Thiếu luật cho chiều trả lời

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Tên không làm nên subnet public. Subnet mới dùng bảng mặc định của VPC, thường chỉ có đường local. Security group thì tự cho chiều trả lời đi qua. ([Bài 02 trang 5](../slides/02-aws-network-compute.pdf))

</details>

### Câu 9

Máy trong subnet private chỉ cần tải và ghi file trên S3, không cần gì khác từ Internet. Cách nào rẻ và gọn nhất?

- **A.** Tạo NAT gateway ở mỗi AZ
- **B.** Tạo gateway endpoint cho S3
- **C.** Gắn IP công cộng cho từng máy
- **D.** Tạo một NAT gateway dùng chung

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Gateway endpoint cho S3 miễn phí. NAT gateway tính tiền từng giờ và từng GB. ([Bài 02 trang 6](../slides/02-aws-network-compute.pdf))

</details>

### Câu 10

Database chỉ nên nhận kết nối từ các máy shop-api, mà nhóm máy này do Auto Scaling thêm bớt liên tục. Viết luật cho port 5432 thế nào?

- **A.** Nguồn là IP của từng máy
- **B.** Nguồn là 0.0.0.0/0, mật khẩu mạnh
- **C.** Nguồn là cả dải địa chỉ của VPC
- **D.** Nguồn là security group shop-api

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Máy mới sinh ra đã mang sẵn security group đó nên vào được ngay, không phải sửa luật. Cho cả VPC thì máy nào trong mạng cũng gọi được database. ([Bài 02 trang 8](../slides/02-aws-network-compute.pdf))

</details>

### Câu 11

shop-api treo trên một máy nhưng máy ảo vẫn chạy. ALB đã báo unhealthy mà Auto Scaling mãi không thay máy. Cần sửa gì?

- **A.** Đổi health check sang kiểu ELB
- **B.** Tăng max của nhóm lên gấp đôi
- **C.** Đổi sang Network Load Balancer
- **D.** Giảm mốc CPU đang đặt

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Mặc định, Auto Scaling chỉ xem máy ảo còn sống hay không. Kiểu ELB cho phép nó nghe theo kết quả health check của load balancer. ([Bài 02 trang 17](../slides/02-aws-network-compute.pdf))

</details>

### Câu 12

Khách nhận lỗi **503** từ ALB ngay sau khi bạn dựng xong hệ thống. Nơi nào nên mở trước?

- **A.** Log truy vấn của database
- **B.** Bản ghi DNS của tên miền
- **C.** Danh sách máy trong target group
- **D.** Security group của ALB

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** 503 thường nghĩa là target group rỗng. Khách đã nhận được mã lỗi tức là đã tới ALB, nên DNS và security group của ALB đều ổn. ([Bài 02 trang 24](../slides/02-aws-network-compute.pdf))

</details>

### Câu 13

Dọn lab, bạn chọn hết máy của shop-api rồi bấm Terminate. Vài phút sau lại có hai máy mới. Phải làm gì?

- **A.** Bấm Terminate cho tới khi hết
- **B.** Xóa Auto Scaling group trước
- **C.** Xóa launch template trước
- **D.** Xóa subnet để máy hết chỗ chạy

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Thiếu máy so với desired thì nhóm tạo lại. Xóa nhóm thì máy mất theo. ([Bài 02 trang 19](../slides/02-aws-network-compute.pdf))

</details>

### Câu 14

Để đỡ tốn, bạn Stop (không Terminate) một máy EC2 không có Elastic IP trong hai tháng. Khoản nào vẫn tính tiền?

- **A.** Ổ đĩa EBS của máy đó
- **B.** Giờ chạy của máy, tính nửa giá
- **C.** Security group gắn với máy
- **D.** Không còn khoản nào

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Dừng máy thì hết tiền giờ chạy, nhưng ổ đĩa vẫn chiếm chỗ nên vẫn tính theo GB mỗi tháng. Security group thì miễn phí. ([Bài 02 trang 23](../slides/02-aws-network-compute.pdf))

</details>

## Bạn đang ở đâu?

| Số câu đúng | Nên làm gì tiếp |
|---|---|
| 12 đến 14 | Sang Bài 03, Lưu trữ và Database trên AWS. Đó là phần còn thiếu của hệ thống: ảnh để đâu, dữ liệu để đâu. |
| 9 đến 11 | Xem lại các trang ghi ở câu sai rồi đi tiếp. |
| Dưới 9 | Đọc lại phần IAM của Bài 01, phần VPC của Bài 02, rồi làm lại Lab 2. |

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
