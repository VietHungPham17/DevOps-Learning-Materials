# Lab & Quiz: AWS, Bài 03 và Bài 04

> Bản in: [03-04-aws-storage-serverless-lab-quiz.pdf](03-04-aws-storage-serverless-lab-quiz.pdf) | Bài giảng: [Bài 03](../notes/03-aws-storage-database.md), [Bài 04](../notes/04-aws-containers-serverless.md) | [Mục lục Module 3](../README.md)

Làm xong phần này, bạn đã tự cứu một file bị xóa nhầm trên S3, tự sửa một hàm Lambda thiếu quyền, và đưa shop-api lên ECS Fargate sau một load balancer.

| Phần | Nội dung | Thời gian | Chi phí ước tính |
|---|---|---|---|
| [Lab 1](#lab-1-s3-xóa-nhầm-rồi-lấy-lại) | S3: versioning, lifecycle, presigned URL | 45 phút | gần 0 USD |
| [Lab 2](#lab-2-lambda-nhập-sản-phẩm-và-một-quyền-bị-thiếu) | Lambda đọc S3, ghi DynamoDB, dead letter queue | 60 phút | gần 0 USD |
| [Lab 3](#lab-3-shop-api-trên-ecs-fargate) | ECR, ECS Fargate, load balancer | 75 phút | 0,08 USD mỗi giờ |
| [Quiz](#quiz-nhanh) | 14 câu trắc nghiệm | 20 phút | |

> [!WARNING]
> Lab 3 tính tiền theo giờ: load balancer 0,025 USD, bốn địa chỉ IP 0,02 USD, hai task Fargate 0,03 USD. Quên xóa trong một tháng tốn khoảng 55 USD. Hãy làm liền một mạch và luôn chạy bước dọn dẹp. Budget đã đặt ở Lab 1 của [Bài 01-02](01-02-aws-iam-network-compute-lab-quiz.md) vẫn nên còn bật.

> [!NOTE]
> **Mức độ kiểm chứng:** các lệnh dưới đây đã chạy thử với một bộ giả lập API của AWS, trừ lệnh cài Docker và vòng lặp `curl` ở terminal thứ hai của Lab 3. Code Lambda chạy thật trong image Python chính thức của AWS Lambda, shop-api chạy thật trong container. Bộ giả lập không quét image, không thay dần task và không có log của ECS, nên ba chỗ đó viết theo tài liệu của AWS. Tài liệu này **chưa chạy trên một tài khoản AWS thật**, nên chữ trong kết quả và thời gian chờ có thể khác đôi chút. Gặp chỗ khác, hãy mở issue giúp.

Gõ mọi lệnh trong máy ảo `lab01`, bằng user `an` đã đăng nhập ở Lab 1 của Bài 01-02. Hết phiên thì gõ lại `aws login --remote`. Tất cả file nằm trong thư mục `~/aws-lab`. Để tạo một file, gõ `nano tên-file`, dán nội dung, rồi bấm Ctrl+O, Enter, Ctrl+X.

## Chuẩn bị chung

- [ ] `aws sts get-caller-identity` ra user `an`, và `aws --version` từ 2.35 trở lên. Bản cũ hơn thì cài lại như Lab 1 của Bài 01-02.
- [ ] Trong `~/aws-lab` còn đủ `mang.sh`, `don-dep.sh`, `kiem-tra.sh` của Bài 01-02. Lab 3 dùng lại cả ba.
- [ ] Đã tạo `bien.env` và hai script dưới đây **trước khi tạo bất cứ thứ gì**.

File `bien.env` giữ các tên dùng chung. Mở terminal mới thì chỉ cần `cd ~/aws-lab` rồi `source bien.env`.

```bash
mkdir -p ~/aws-lab && cd ~/aws-lab
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
cat > bien.env <<EOF
export AWS_REGION=ap-southeast-1 AWS_PAGER=""
export ACCOUNT_ID=$ACCOUNT_ID
export ANH=shop-anh-$ACCOUNT_ID-ap-southeast-1-an
export NHAP=shop-nhap-$ACCOUNT_ID-ap-southeast-1-an
export ECR=$ACCOUNT_ID.dkr.ecr.ap-southeast-1.amazonaws.com
EOF
source bien.env
cat bien.env
```

Tên bucket kết thúc bằng số tài khoản, Region và `-an`: đó là namespace riêng của tài khoản bạn, không ai khác lấy được tên này.

File `don-dep-2.sh` xóa đồ của từng lab theo đúng thứ tự:

```bash
#!/usr/bin/env bash
# Dọn các lab Bài 03-04: bash don-dep-2.sh lab1 | lab2 | lab3
# Chạy lại nhiều lần không sao: thứ không còn thì bỏ qua
set -uo pipefail
source bien.env

xoa_bucket() {
  local b=$1 muc ds
  aws s3api head-bucket --bucket "$b" &> /dev/null || return 0
  aws s3api put-bucket-notification-configuration --bucket "$b" \
    --notification-configuration '{}'
  # Bucket có versioning: phải xóa từng phiên bản và từng delete marker
  for muc in Versions DeleteMarkers; do
    while ds=$(aws s3api list-object-versions --bucket "$b" \
        --max-items 500 --output json \
        --query "{Objects: ${muc}[].{Key:Key,VersionId:VersionId}}") &&
        [[ $ds == *VersionId* ]]; do
      aws s3api delete-objects --bucket "$b" --delete "$ds" \
        > /dev/null || return 1
    done
  done
  aws s3api delete-bucket --bucket "$b" && echo "   Đã xóa bucket $b"
}

lab1() {
  echo "Lab 1. Bucket ảnh"
  xoa_bucket "$ANH"
}

lab2() {
  echo "Lab 2. Hàm Lambda, rồi tới những thứ nó dùng"
  aws lambda delete-function --function-name shop-nhap-hang &> /dev/null
  aws logs delete-log-group \
    --log-group-name /aws/lambda/shop-nhap-hang &> /dev/null
  xoa_bucket "$NHAP"
  aws dynamodb delete-table --table-name shop-san-pham &> /dev/null
  local q p
  q=$(aws sqs get-queue-url --queue-name shop-nhap-hang-dlq \
    --query QueueUrl --output text 2> /dev/null)
  [ -n "$q" ] && aws sqs delete-queue --queue-url "$q"
  for p in vua-du ghi-bang; do
    aws iam delete-role-policy --role-name shop-nhap-hang \
      --policy-name "$p" &> /dev/null
  done
  aws iam delete-role --role-name shop-nhap-hang &> /dev/null
}

lab3() {
  echo "Lab 3. ECS service trước, vì nó sẽ chạy lại task bị tắt"
  if aws ecs delete-service --cluster shop --service shop-api \
      --force &> /dev/null; then
    aws ecs wait services-inactive --cluster shop --services shop-api
  fi
  # Còn task chưa tắt hẳn thì AWS không cho xóa cluster
  local td ts=()
  read -ra ts < <(aws ecs list-tasks --cluster shop \
    --desired-status STOPPED --query 'taskArns[]' \
    --output text 2> /dev/null)
  if [ "${#ts[@]}" -gt 0 ]; then
    aws ecs wait tasks-stopped --cluster shop --tasks "${ts[@]}"
  fi
  aws ecs delete-cluster --cluster shop &> /dev/null
  for td in $(aws ecs list-task-definitions --family-prefix shop-api \
    --query 'taskDefinitionArns[]' --output text); do
    aws ecs deregister-task-definition --task-definition "$td" > /dev/null
  done
  aws ecr delete-repository --repository-name shop-api --force &> /dev/null
  aws logs delete-log-group --log-group-name /ecs/shop-api &> /dev/null
  aws iam detach-role-policy --role-name shop-ecs-exec --policy-arn \
    arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy \
    &> /dev/null
  aws iam delete-role --role-name shop-ecs-exec &> /dev/null
  echo "Load balancer và mạng: dùng lại script của Bài 01-02"
  bash don-dep.sh
}

case ${1:-} in
  lab1 | lab2 | lab3) "$1" ;;
  *) echo "Cách dùng: bash don-dep-2.sh lab1 | lab2 | lab3"; exit 1 ;;
esac
echo "Xong. Chạy tiếp: bash kiem-tra-2.sh"
```

File `kiem-tra-2.sh` đếm những thứ còn sót:

```bash
#!/usr/bin/env bash
# Đếm những thứ còn lại của các lab Bài 03-04. Sạch là mọi dòng bằng 0
source bien.env
dem() {
  local ten=$1; shift
  printf '%3s  %s\n' "$(aws "$@" --output text)" "$ten"
}

dem "Bucket shop-" s3api list-buckets \
  --query "length(Buckets[?starts_with(Name,'shop-')])"
dem "Hàm Lambda" lambda list-functions --query 'length(Functions)'
dem "Bảng DynamoDB" dynamodb list-tables --query 'length(TableNames)'
dem "Hàng đợi SQS" sqs list-queues --query '[QueueUrls][] | length(@)'
dem "ECS cluster shop" ecs describe-clusters --clusters shop \
  --query "length(clusters[?status=='ACTIVE'])"
dem "Kho ECR" ecr describe-repositories --query 'length(repositories)'
dem "Log group của shop" logs describe-log-groups --query \
  "length(logGroups[?contains(logGroupName,'shop-')])"
dem "Role shop-" iam list-roles --query \
  "length(Roles[?RoleName=='shop-nhap-hang'||RoleName=='shop-ecs-exec'])"
```

## Lab 1. S3: xóa nhầm rồi lấy lại

**Mục tiêu:** bucket kín, có versioning. Bạn sẽ ghi đè, xóa nhầm, lấy lại, rồi cho người khác xem một file trong đúng 60 giây.

### Chuẩn bị

- [ ] Đã có `bien.env`, `don-dep-2.sh`, `kiem-tra-2.sh`.
- [ ] Đã tạo file `vong-doi.json` dưới đây.

```json
{ "Rules": [
  { "ID": "don-phien-ban-cu", "Status": "Enabled",
    "Filter": { "Prefix": "" },
    "NoncurrentVersionExpiration": {
      "NoncurrentDays": 30, "NewerNoncurrentVersions": 3 },
    "Expiration": { "ExpiredObjectDeleteMarker": true },
    "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 } },
  { "ID": "log-cu-chuyen-kho-re", "Status": "Enabled",
    "Filter": { "Prefix": "logs/" },
    "Transitions": [
      { "Days": 30, "StorageClass": "STANDARD_IA" },
      { "Days": 120, "StorageClass": "GLACIER_IR" } ],
    "Expiration": { "Days": 365 } }
] }
```

Luật đầu giữ 3 phiên bản cũ gần nhất, bản cũ hơn nữa thì xóa sau 30 ngày. Luật sau chuyển log cũ sang lớp rẻ hơn.

#### Bước 1. Tạo bucket

```bash
aws s3api create-bucket --bucket "$ANH" \
  --bucket-namespace account-regional \
  --create-bucket-configuration LocationConstraint=ap-southeast-1
aws s3api get-public-access-block --bucket "$ANH"
aws s3api get-bucket-encryption --bucket "$ANH" --output text \
  --query 'ServerSideEncryptionConfiguration.Rules[0].*.SSEAlgorithm'
```

Kết quả mong đợi: bốn dòng của Block Public Access đều là `true`, và mã hóa là `AES256`. Bạn chưa bật gì cả, AWS bật sẵn.

#### Bước 2. Bật versioning, ghi hai lần

```bash
aws s3api put-bucket-versioning --bucket "$ANH" \
  --versioning-configuration Status=Enabled
echo "anh ban 1" > sp-01.txt
aws s3 cp sp-01.txt "s3://$ANH/anh/sp-01.txt"
echo "anh ban 2" > sp-01.txt
aws s3 cp sp-01.txt "s3://$ANH/anh/sp-01.txt"
aws s3api list-object-versions --bucket "$ANH" --output table \
  --query 'Versions[].[Key,VersionId,IsLatest]'
```

Bảng có hai dòng cùng key, khác `VersionId`. Chỉ dòng của lần ghi sau có `IsLatest` là `True`.

#### Bước 3. Xóa nhầm

```bash
aws s3 rm "s3://$ANH/anh/sp-01.txt"
aws s3 cp "s3://$ANH/anh/sp-01.txt" -
aws s3api list-object-versions --bucket "$ANH" --output text \
  --query '[length(Versions), DeleteMarkers[0].IsLatest]'
```

Lệnh thứ hai báo lỗi `404`. Lệnh thứ ba in ra `2` và `True`: hai phiên bản vẫn còn nguyên, chỉ có thêm một delete marker nằm trên cùng.

#### Bước 4. Lấy lại

Xóa đúng cái delete marker là file trở lại.

```bash
DAU=$(aws s3api list-object-versions --bucket "$ANH" \
  --prefix anh/sp-01.txt --output text \
  --query 'DeleteMarkers[?IsLatest].VersionId')
aws s3api delete-object --bucket "$ANH" --key anh/sp-01.txt \
  --version-id "$DAU"
aws s3 cp "s3://$ANH/anh/sp-01.txt" -
```

Dòng cuối phải là `anh ban 2`.

#### Bước 5. Quay về bản đầu tiên

Chép bản cũ đè lên thành một phiên bản mới, đừng xóa bản 2. Làm vậy thì lỡ sai vẫn quay lại được lần nữa.

```bash
BAN_1=$(aws s3api list-object-versions --bucket "$ANH" \
  --prefix anh/sp-01.txt --query 'Versions[-1].VersionId' --output text)
aws s3api copy-object --bucket "$ANH" --key anh/sp-01.txt \
  --copy-source "$ANH/anh/sp-01.txt?versionId=$BAN_1" \
  --query 'CopyObjectResult.ETag'
aws s3 cp "s3://$ANH/anh/sp-01.txt" -
```

Dòng cuối phải là `anh ban 1`.

#### Bước 6. Thử mở bucket ra Internet

Lệnh `curl` không mang theo danh tính nào. Sau đó bạn cố tình viết một policy cho cả thế giới đọc.

```bash
URL=https://$ANH.s3.ap-southeast-1.amazonaws.com/anh/sp-01.txt
curl -s -o /dev/null -w '%{http_code}\n' "$URL"

cat > mo-cua.json <<EOF
{ "Version": "2012-10-17", "Statement": [ {
  "Effect": "Allow", "Principal": "*", "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::$ANH/*" } ] }
EOF
aws s3api put-bucket-policy --bucket "$ANH" --policy file://mo-cua.json
```

Kết quả mong đợi: `403`, rồi lỗi `AccessDenied` có nhắc tới `BlockPublicPolicy`. Bạn là quản trị viên mà vẫn bị chặn, đó chính là việc của Block Public Access.

#### Bước 7. Cho xem đúng 60 giây

```bash
KY=$(aws s3 presign "s3://$ANH/anh/sp-01.txt" --expires-in 60)
echo "$KY"
curl -s "$KY"
sleep 65
curl -s -o /dev/null -w '%{http_code}\n' "$KY"
```

Lần đầu in ra `anh ban 1`, lần sau in ra `403`. Nhìn vào URL bạn sẽ thấy thời hạn và chữ ký nằm ngay trong đó. Ai có URL này đều xem được, cho tới khi nó hết hạn.

#### Bước 8. Đặt lifecycle

```bash
aws s3api put-bucket-lifecycle-configuration --bucket "$ANH" \
  --lifecycle-configuration file://vong-doi.json
aws s3api get-bucket-lifecycle-configuration --bucket "$ANH" \
  --query 'Rules[].[ID,Status]' --output text
```

Hai luật đều `Enabled`. S3 chạy lifecycle mỗi ngày một lần, nên bạn sẽ không thấy gì đổi ngay hôm nay.

### Dọn dẹp Lab 1, bắt buộc

Thử cách quen tay trước để thấy nó không đủ:

```bash
aws s3 rb "s3://$ANH" --force
```

Lệnh báo `BucketNotEmpty`. Nó chỉ xóa bản mới nhất, tức là đặt thêm một delete marker, còn các phiên bản cũ vẫn ở đó và vẫn tính tiền. Script dưới đây xóa từng phiên bản:

```bash
bash don-dep-2.sh lab1
bash kiem-tra-2.sh
```

Cả tám dòng phải là `0`. Tài khoản còn thứ khác của bạn thì con số lớn hơn 0, hãy chắc đó là thứ bạn muốn giữ.

### Tự kiểm tra Lab 1

- [ ] Lấy lại được file đã xóa, và nói được delete marker là gì.
- [ ] Giải thích được vì sao quản trị viên cũng không mở được bucket ra công khai.
- [ ] Biết vì sao bucket có versioning khó xóa hơn, và khoản tiền nào âm thầm tăng.
- [ ] `kiem-tra-2.sh` ra toàn số 0.

## Lab 2. Lambda nhập sản phẩm, và một quyền bị thiếu

**Mục tiêu:** thả một file CSV vào S3 thì sản phẩm tự hiện trong DynamoDB. Lần đầu sẽ hỏng, vì role bị cố ý thiếu một quyền. Bạn tìm ra quyền đó, rồi làm lại chính sự kiện đã hỏng.

```mermaid
flowchart LR
  A[File CSV] -->|tải lên| B[S3 nhap/]
  B -->|sự kiện| C[Lambda shop-nhap-hang]
  C -->|ghi| D[(DynamoDB shop-san-pham)]
  C -->|lỗi 2 lần| E[SQS dead letter queue]
  E -->|gửi lại sau khi sửa| C
```

### Chuẩn bị

- [ ] Lab 1 đã dọn xong.
- [ ] Đã tạo bốn file dưới đây.

File `ham.py`, toàn bộ code của hàm:

```python
"""Đọc file CSV mới tải lên S3, ghi từng dòng vào DynamoDB."""
import csv
import io
import os
from urllib.parse import unquote_plus

import boto3

# Phần ngoài handler chỉ chạy lúc cold start, các lần gọi sau dùng lại
s3 = boto3.client("s3")
bang = boto3.resource("dynamodb").Table(os.environ["BANG"])


def handler(event, context):
    dem = 0
    for r in event["Records"]:
        bucket = r["s3"]["bucket"]["name"]
        # Trong sự kiện, key bị mã hóa kiểu URL: dấu cách thành dấu cộng
        key = unquote_plus(r["s3"]["object"]["key"])
        print(f"Đọc s3://{bucket}/{key}")
        file = s3.get_object(Bucket=bucket, Key=key)
        chu = file["Body"].read().decode("utf-8-sig")
        for d in csv.DictReader(io.StringIO(chu)):
            bang.put_item(Item={
                "id": d["id"], "ten": d["ten"],
                "gia": int(d["gia"]), "tu_file": key,
            })
            dem += 1
    print(f"Đã ghi {dem} sản phẩm")
    return {"da_ghi": dem}
```

File `san-pham.csv`:

```csv
id,ten,gia
sp-01,Cà phê sữa,45000
sp-02,Trà đào,39000
sp-03,Bánh mì,25000
```

File `lambda-trust.json`, cho phép dịch vụ Lambda mượn role:

```json
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow",
    "Principal": { "Service": "lambda.amazonaws.com" },
    "Action": "sts:AssumeRole" } ] }
```

File `quyen-ham.sh` in ra policy của hàm. Đọc kỹ xem có đủ chưa, nhưng đừng sửa vội:

```bash
#!/usr/bin/env bash
# In ra policy cho hàm shop-nhap-hang: chỉ vừa đủ việc của nó
source bien.env
cat <<EOF
{ "Version": "2012-10-17", "Statement": [
  { "Sid": "DocFileNhap", "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::$NHAP/nhap/*" },
  { "Sid": "GuiThuHong", "Effect": "Allow",
    "Action": "sqs:SendMessage",
    "Resource": "$DLQ_ARN" },
  { "Sid": "GhiLog", "Effect": "Allow",
    "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
    "Resource": "$LOG_ARN:*" }
] }
EOF
```

#### Bước 1. Tạo bucket và bảng

```bash
cd ~/aws-lab && source bien.env
aws s3api create-bucket --bucket "$NHAP" \
  --bucket-namespace account-regional \
  --create-bucket-configuration LocationConstraint=ap-southeast-1
aws dynamodb create-table --table-name shop-san-pham \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST --query TableDescription.TableStatus
aws dynamodb wait table-exists --table-name shop-san-pham
```

#### Bước 2. Tạo dead letter queue và log group

Tạo log group trước để tự đặt thời hạn giữ. Để Lambda tự tạo thì log nằm lại mãi mãi.

```bash
DLQ_URL=$(aws sqs create-queue --queue-name shop-nhap-hang-dlq \
  --attributes MessageRetentionPeriod=1209600 \
  --query QueueUrl --output text)
DLQ_ARN=$(aws sqs get-queue-attributes --queue-url "$DLQ_URL" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)
LOG=/aws/lambda/shop-nhap-hang
aws logs create-log-group --log-group-name "$LOG"
aws logs put-retention-policy --log-group-name "$LOG" \
  --retention-in-days 7
cat >> bien.env <<EOF
export DLQ_URL=$DLQ_URL DLQ_ARN=$DLQ_ARN
export LOG_ARN=arn:aws:logs:$AWS_REGION:$ACCOUNT_ID:log-group:$LOG
EOF
source bien.env
```

#### Bước 3. Đọc policy của hàm

Đọc lại `quyen-ham.sh` ở phần chuẩn bị và so với việc hàm phải làm. Bạn thấy thiếu gì chưa? Cứ để nguyên, lát nữa log sẽ nói. Mỗi quyền chỉ trỏ tới đúng một nơi, không có dấu `*` đứng một mình.

#### Bước 4. Tạo role

```bash
aws iam create-role --role-name shop-nhap-hang --query Role.Arn \
  --assume-role-policy-document file://lambda-trust.json
bash quyen-ham.sh > vua-du.json
aws iam put-role-policy --role-name shop-nhap-hang \
  --policy-name vua-du --policy-document file://vua-du.json
```

#### Bước 5. Tạo hàm

Hàm chỉ cần `boto3`, có sẵn trong runtime, nên gói zip chỉ có một file. Đặt số lần thử lại là 1 cho lab nhanh, mặc định là 2.

```bash
python3 -m zipfile -c ham.zip ham.py
aws lambda create-function --function-name shop-nhap-hang \
  --runtime python3.14 --architectures arm64 --handler ham.handler \
  --zip-file fileb://ham.zip --timeout 30 --memory-size 256 \
  --role "arn:aws:iam::$ACCOUNT_ID:role/shop-nhap-hang" \
  --environment "Variables={BANG=shop-san-pham}" \
  --dead-letter-config "TargetArn=$DLQ_ARN" --query State
aws lambda wait function-active-v2 --function-name shop-nhap-hang
aws lambda put-function-event-invoke-config \
  --function-name shop-nhap-hang --maximum-retry-attempts 1 \
  --query MaximumRetryAttempts
```

Báo `The role defined for the function cannot be assumed by Lambda` thì đợi 10 giây rồi chạy lại từ lệnh `create-function`: IAM cần một lúc để cập nhật.

#### Bước 6. Cho S3 gọi hàm

Có hai việc. Hàm phải cho phép S3 gọi mình, và bucket phải biết gọi ai, khi nào.

```bash
aws lambda add-permission --function-name shop-nhap-hang \
  --statement-id s3-goi --action lambda:InvokeFunction \
  --principal s3.amazonaws.com --source-account "$ACCOUNT_ID" \
  --source-arn "arn:aws:s3:::$NHAP" > /dev/null

HAM=arn:aws:lambda:$AWS_REGION:$ACCOUNT_ID:function:shop-nhap-hang
cat > goi-ham.json <<EOF
{ "LambdaFunctionConfigurations": [ {
  "LambdaFunctionArn": "$HAM",
  "Events": ["s3:ObjectCreated:*"],
  "Filter": { "Key": { "FilterRules": [
    { "Name": "prefix", "Value": "nhap/" },
    { "Name": "suffix", "Value": ".csv" } ] } }
} ] }
EOF
aws s3api put-bucket-notification-configuration --bucket "$NHAP" \
  --notification-configuration file://goi-ham.json
```

Bộ lọc `nhap/` và `.csv` rất quan trọng. Nếu hàm ghi kết quả vào lại bucket này mà không lọc, nó sẽ tự gọi mình mãi không dừng.

#### Bước 7. Tải file lên và thấy nó hỏng

```bash
aws s3 cp san-pham.csv "s3://$NHAP/nhap/san-pham.csv"
sleep 90
aws dynamodb scan --table-name shop-san-pham --query Count
```

Kết quả là `0`. File đã lên, không có lỗi nào hiện ra, mà bảng vẫn trống. Lambda chạy ngầm nên lỗi không quay về với bạn.

#### Bước 8. Tìm nguyên nhân

Dừng ở đây một phút. Bạn sẽ xem ở đâu trước?

```bash
aws logs tail /aws/lambda/shop-nhap-hang --since 10m --format short
```

Bạn thấy dòng `Đọc s3://...` xuất hiện hai lần, vì Lambda đã thử lại một lần. Mỗi lần kết thúc bằng một lỗi như sau:

```text
[ERROR] ClientError: An error occurred (AccessDeniedException) when calling
the PutItem operation: User: ... is not authorized to perform:
dynamodb:PutItem on resource: ... because no identity-based policy allows
the dynamodb:PutItem action
```

Hàm đọc được S3, nhưng không được ghi vào bảng. Sự kiện hỏng giờ nằm trong dead letter queue. Lấy nó ra, cất vào `su-kien.json`:

```bash
aws sqs receive-message --queue-url "$DLQ_URL" \
  --wait-time-seconds 20 --message-attribute-names All > thu-hong.json
python3 -c 'import json
m = json.load(open("thu-hong.json"))["Messages"][0]
print(m["MessageAttributes"]["ErrorMessage"]["StringValue"])
open("su-kien.json", "w").write(m["Body"])'
```

#### Bước 9. Sửa: thêm đúng một quyền

Đừng gắn `AmazonDynamoDBFullAccess`. Hàm chỉ cần một việc, trên một bảng.

```bash
cat > ghi-bang.json <<EOF
{ "Version": "2012-10-17", "Statement": [ {
  "Sid": "GhiSanPham", "Effect": "Allow", "Action": "dynamodb:PutItem",
  "Resource":
    "arn:aws:dynamodb:$AWS_REGION:$ACCOUNT_ID:table/shop-san-pham"
} ] }
EOF
aws iam put-role-policy --role-name shop-nhap-hang \
  --policy-name ghi-bang --policy-document file://ghi-bang.json
sleep 15
```

#### Bước 10. Làm lại chính sự kiện đã hỏng

Khách không phải tải lại file. Ta đưa sự kiện cũ cho hàm chạy lại, rồi mới xóa nó khỏi queue.

```bash
aws lambda invoke --function-name shop-nhap-hang \
  --cli-binary-format raw-in-base64-out \
  --payload file://su-kien.json ket-qua.json --query StatusCode
cat ket-qua.json; echo
aws dynamodb scan --table-name shop-san-pham --output table \
  --query 'Items[].[id.S,ten.S,gia.N]'
aws sqs purge-queue --queue-url "$DLQ_URL"
```

Kết quả mong đợi: `200`, rồi `{"da_ghi": 3}`, và bảng có ba sản phẩm. Vẫn còn lỗi quyền thì đợi thêm 15 giây rồi gọi lại.

Chạy lại lệnh `invoke` lần nữa, bảng vẫn chỉ có ba dòng. `PutItem` ghi đè theo `id`, nên một sự kiện tới hai lần cũng không sao.

#### Bước 11. Thử đường đi bình thường

Lần này tên file có dấu cách. Sự kiện của S3 gửi dấu cách thành dấu `+`, vì vậy code có `unquote_plus`.

```bash
printf 'id,ten,gia\nsp-04,Bánh flan,20000\n' > them.csv
aws s3 cp them.csv "s3://$NHAP/nhap/hang moi.csv"
sleep 20
aws dynamodb get-item --table-name shop-san-pham \
  --key '{"id": {"S": "sp-04"}}' --output text \
  --query 'Item.[ten.S,gia.N,tu_file.S]'
```

Kết quả mong đợi: `Bánh flan`, `20000` và `nhap/hang moi.csv`.

### Dọn dẹp Lab 2, bắt buộc

```bash
bash don-dep-2.sh lab2
bash kiem-tra-2.sh
```

### Tự kiểm tra Lab 2

- [ ] Tìm ra quyền bị thiếu bằng log, không phải bằng cách đoán.
- [ ] Nói được sự kiện đi đâu sau khi hàm lỗi hết số lần thử.
- [ ] Làm lại được sự kiện hỏng mà không cần tải file lên lần nữa.
- [ ] Phân biệt được hai chiều quyền: hàm được làm gì, và ai được gọi hàm.
- [ ] `kiem-tra-2.sh` ra toàn số 0.

## Lab 3. shop-api trên ECS Fargate

**Mục tiêu:** đóng shop-api thành image, đẩy lên ECR, chạy hai task sau một load balancer, đổi phiên bản mà khách không bị ngắt, rồi đọc được vì sao một task không chạy lên.

> [!WARNING]
> Từ bước 5 trở đi bắt đầu tính tiền, khoảng 0,08 USD mỗi giờ. Chỉ làm khi có hơn một giờ liền mạch.

Lab này đặt task ở subnet public để không phải trả tiền NAT gateway. Task có IP công cộng, nhưng security group chỉ cho load balancer gọi vào. Hệ thống thật nên để task ở subnet private.

### Chuẩn bị

- [ ] Lab 2 đã dọn xong, `kiem-tra.sh` và `kiem-tra-2.sh` đều ra toàn số 0.
- [ ] Máy `lab01` còn trống khoảng 2 GB và có Docker.
- [ ] Đã tạo sáu file dưới đây.

Chưa có Docker thì cài bản có sẵn của Ubuntu. Module 4 sẽ học kỹ về Docker.

```bash
sudo apt update && sudo apt install -y docker.io docker-buildx
sudo usermod -aG docker "$USER"
```

Thoát ra rồi vào lại `lab01` để quyền mới có hiệu lực. Trên Rocky Linux, cài `podman-docker` thay cho Docker và bỏ `--provenance=false` ở các lệnh build.

Tạo thư mục con cho code:

```bash
mkdir -p ~/aws-lab/shop-api
```

File `shop-api/app.py`:

```python
import json
import signal
import socket
import threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

PHIEN_BAN = "1.0"
DATA = {
    "/": {"app": "shop-api", "ban": PHIEN_BAN, "may": socket.gethostname()},
    "/health": {"status": "ok"},
    "/products": [{"id": "sp-01", "ten": "Cà phê sữa", "gia": 45000}],
}


class Shop(BaseHTTPRequestHandler):
    def do_GET(self):
        body = DATA.get(self.path)
        text = json.dumps(body or {"error": "not found"},
                          ensure_ascii=False).encode() + b"\n"
        self.send_response(200 if body else 404)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(text)))
        self.end_headers()
        self.wfile.write(text)

    def log_message(self, fmt, *args):
        if self.path != "/health":  # health check gọi liên tục, đừng ghi
            print(self.client_address[0], fmt % args, flush=True)


def dung(*_):
    print("Nhận SIGTERM, dừng nhận request", flush=True)
    threading.Thread(target=server.shutdown).start()


server = ThreadingHTTPServer(("0.0.0.0", 8080), Shop)
signal.signal(signal.SIGTERM, dung)
print(f"shop-api {PHIEN_BAN} nghe cổng 8080", flush=True)
server.serve_forever()
```

File `shop-api/Dockerfile`:

```dockerfile
# Lấy image python từ kho công khai của AWS, đỡ vướng giới hạn Docker Hub
FROM public.ecr.aws/docker/library/python:3.14-slim
WORKDIR /app
COPY app.py .
# Không chạy bằng root
USER 10001
EXPOSE 8080
CMD ["python", "app.py"]
```

File `giu-image.json`:

```json
{ "rules": [
  { "rulePriority": 1, "description": "Chỉ giữ 5 image mới nhất",
    "selection": { "tagStatus": "any",
      "countType": "imageCountMoreThan", "countNumber": 5 },
    "action": { "type": "expire" } }
] }
```

File `ecs-trust.json`:

```json
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow",
    "Principal": { "Service": "ecs-tasks.amazonaws.com" },
    "Action": "sts:AssumeRole" } ] }
```

File `dang-ky.sh` viết ra task definition rồi đăng ký với ECS. Nó tự chọn kiểu CPU theo máy bạn đang build:

```bash
#!/usr/bin/env bash
# Đăng ký một phiên bản task definition. Cách dùng: bash dang-ky.sh 1.0
set -euo pipefail
source bien.env
KIEU=X86_64; [ "$(uname -m)" = aarch64 ] && KIEU=ARM64
cat > task.json <<EOF
{
  "family": "shop-api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256", "memory": "512",
  "runtimePlatform": {
    "operatingSystemFamily": "LINUX", "cpuArchitecture": "$KIEU" },
  "executionRoleArn": "arn:aws:iam::$ACCOUNT_ID:role/shop-ecs-exec",
  "containerDefinitions": [ {
    "name": "shop-api",
    "image": "$ECR/shop-api:$1",
    "essential": true,
    "portMappings": [ { "containerPort": 8080 } ],
    "logConfiguration": { "logDriver": "awslogs", "options": {
      "awslogs-group": "/ecs/shop-api",
      "awslogs-region": "$AWS_REGION",
      "awslogs-stream-prefix": "web" } }
  } ]
}
EOF
aws ecs register-task-definition --cli-input-json file://task.json \
  --query 'taskDefinition.[family,revision]' --output text
```

File `can-bang.sh` tạo hai security group, target group và load balancer, gần giống Lab 3 của Bài 01-02:

```bash
#!/usr/bin/env bash
# Hai security group, target group và load balancer. Chạy sau mang.sh
set -euo pipefail
source lab.env

# Khách chỉ gọi được load balancer, load balancer mới gọi được shop-api
MY_IP=$(curl -4s https://checkip.amazonaws.com)
ALB_SG=$(aws ec2 create-security-group --group-name shop-alb \
  --description "HTTP vao load balancer" --vpc-id "$VPC_ID" \
  --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$ALB_SG" \
  --protocol tcp --port 80 --cidr "$MY_IP/32" --query Return
APP_SG=$(aws ec2 create-security-group --group-name shop-app \
  --description "Chi nhan tu load balancer" --vpc-id "$VPC_ID" \
  --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$APP_SG" \
  --protocol tcp --port 8080 --source-group "$ALB_SG" --query Return

# Target group kiểu ip, vì mỗi task có một địa chỉ riêng
TG_ARN=$(aws elbv2 create-target-group --name shop-api \
  --protocol HTTP --port 8080 --vpc-id "$VPC_ID" --target-type ip \
  --health-check-path /health --health-check-interval-seconds 10 \
  --healthy-threshold-count 2 --unhealthy-threshold-count 2 \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 modify-target-group-attributes --target-group-arn "$TG_ARN" \
  --attributes Key=deregistration_delay.timeout_seconds,Value=30 \
  --query 'length(Attributes)'

# Load balancer ở hai subnet public, cổng 80
LB_ARN=$(aws elbv2 create-load-balancer --name shop-alb \
  --type application --scheme internet-facing \
  --subnets "$PUB_A" "$PUB_B" --security-groups "$ALB_SG" \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
aws elbv2 create-listener --load-balancer-arn "$LB_ARN" \
  --protocol HTTP --port 80 --query 'Listeners[0].Port' \
  --default-actions "Type=forward,TargetGroupArn=$TG_ARN"
aws elbv2 wait load-balancer-available --load-balancer-arns "$LB_ARN"
LB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns "$LB_ARN" \
  --query 'LoadBalancers[0].DNSName' --output text)
echo "export APP_SG=$APP_SG TG_ARN=$TG_ARN LB_DNS=$LB_DNS" >> lab.env
```

#### Bước 1. Tạo kho ECR

```bash
cd ~/aws-lab && source bien.env
aws ecr create-repository --repository-name shop-api \
  --image-scanning-configuration scanOnPush=true \
  --query repository.repositoryUri --output text
aws ecr put-lifecycle-policy --repository-name shop-api \
  --lifecycle-policy-text file://giu-image.json > /dev/null
```

#### Bước 2. Build và chạy thử ở máy mình

Luôn chạy thử ở máy mình trước. Hỏng ở đây thì sửa trong vài giây, hỏng trên ECS thì mất nhiều phút.

```bash
docker build --provenance=false -t "$ECR/shop-api:1.0" shop-api
docker run -d --rm --name thu -p 127.0.0.1:18080:8080 \
  "$ECR/shop-api:1.0"
sleep 2
curl -s http://127.0.0.1:18080/
docker stop thu
```

Kết quả mong đợi, tên máy sẽ khác:

```text
{"app": "shop-api", "ban": "1.0", "may": "3f1c9a7be2d4"}
```

#### Bước 3. Đẩy lên ECR

```bash
aws ecr get-login-password | docker login --username AWS \
  --password-stdin "$ECR"
docker push "$ECR/shop-api:1.0"
```

#### Bước 4. Xem kết quả quét

```bash
aws ecr wait image-scan-complete --repository-name shop-api \
  --image-id imageTag=1.0
aws ecr describe-image-scan-findings --repository-name shop-api \
  --image-id imageTag=1.0 \
  --query imageScanFindings.findingSeverityCounts
```

Lệnh cuối đếm số lỗi theo mức độ. Có vài lỗi mức thấp trong image gốc là chuyện thường. Thấy `CRITICAL` thì build lại với image gốc mới hơn. `--provenance=false` giúp đẩy lên đúng một image cho mỗi tag, kết quả quét nhờ vậy dễ xem.

#### Bước 5. Dựng mạng và load balancer

Tiền bắt đầu tính từ đây. Script thứ hai mất vài phút vì phải đợi load balancer sẵn sàng.

```bash
bash mang.sh
bash can-bang.sh
source lab.env
```

Mở `can-bang.sh` ra xem hai chỗ khác với Lab 3 của Bài 01-02: `--target-type ip`, vì mỗi task có địa chỉ riêng, và health check là `/health`.

#### Bước 6. Role, cluster và task definition

shop-api không gọi dịch vụ AWS nào, nên chỉ cần execution role, không cần task role.

```bash
aws iam create-role --role-name shop-ecs-exec --query Role.Arn \
  --assume-role-policy-document file://ecs-trust.json
aws iam attach-role-policy --role-name shop-ecs-exec --policy-arn \
  arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
aws logs create-log-group --log-group-name /ecs/shop-api
aws logs put-retention-policy --log-group-name /ecs/shop-api \
  --retention-in-days 7
aws ecs create-cluster --cluster-name shop --query cluster.status
bash dang-ky.sh 1.0
```

Dòng cuối in ra `shop-api` và số `1`: đây là bản thiết kế số 1. Mở `task.json` ra đối chiếu với Bài 04.

#### Bước 7. Tạo service

```bash
MANG="awsvpcConfiguration={subnets=[$PUB_A,$PUB_B],\
securityGroups=[$APP_SG],assignPublicIp=ENABLED}"
echo "export MANG='$MANG'" >> lab.env
aws ecs create-service --cluster shop --service-name shop-api \
  --task-definition shop-api --desired-count 2 --launch-type FARGATE \
  --network-configuration "$MANG" --query service.status \
  --health-check-grace-period-seconds 30 --deployment-configuration \
  "deploymentCircuitBreaker={enable=true,rollback=true}" --load-balancers \
  "targetGroupArn=$TG_ARN,containerName=shop-api,containerPort=8080"
aws ecs wait services-stable --cluster shop --services shop-api
for _ in 1 2 3 4 5 6; do curl -s "http://$LB_DNS/"; done
```

Lệnh wait mất khoảng hai tới ba phút. Sáu dòng cuối phải có hai tên máy khác nhau, tức là load balancer đang chia cho cả hai task:

```text
{"app": "shop-api", "ban": "1.0", "may": "ip-10-20-0-31..."}
{"app": "shop-api", "ban": "1.0", "may": "ip-10-20-1-47..."}
```

#### Bước 8. Đổi sang bản 1.1

Mở terminal thứ hai, vào `~/aws-lab`, chạy vòng lặp này để làm khách:

```bash
source lab.env
while sleep 1; do curl -s -m 3 "http://$LB_DNS/" || echo LỖI; done
```

Ở terminal thứ nhất, sửa code, build, đẩy lên, rồi bảo service dùng bản mới:

```bash
sed -i 's/PHIEN_BAN = "1.0"/PHIEN_BAN = "1.1"/' shop-api/app.py
docker build --provenance=false -t "$ECR/shop-api:1.1" shop-api
docker push "$ECR/shop-api:1.1"
bash dang-ky.sh 1.1
aws ecs update-service --cluster shop --service shop-api \
  --task-definition shop-api --query 'service.taskDefinition'
aws ecs wait services-stable --cluster shop --services shop-api
curl -s "http://$LB_DNS/"
```

Nhìn terminal thứ hai: có lúc `1.0` và `1.1` xen kẽ, rồi chỉ còn `1.1`, không có dòng `LỖI` nào. Bấm Ctrl+C để dừng vòng lặp.

#### Bước 9. Cố ý chạy một image không có

Bạn đăng ký bản thiết kế trỏ tới tag `9.9` chưa từng đẩy lên, rồi chạy riêng một task. Service vẫn dùng bản 1.1 nên khách không bị ảnh hưởng.

```bash
bash dang-ky.sh 9.9
TASK=$(aws ecs run-task --cluster shop --task-definition shop-api \
  --launch-type FARGATE --network-configuration "$MANG" \
  --query 'tasks[0].taskArn' --output text)
aws ecs wait tasks-stopped --cluster shop --tasks "$TASK"
aws ecs describe-tasks --cluster shop --tasks "$TASK" \
  --query 'tasks[0].[stopCode,stoppedReason]' --output text
```

Kết quả mong đợi: `TaskFailedToStart` và một câu bắt đầu bằng `CannotPullContainerError`, cuối câu là `not found`. Cũng lỗi này mà cuối câu là `i/o timeout` thì image có thật, nhưng task không có đường ra Internet.

Xem log của các task đang chạy tốt:

```bash
aws logs tail /ecs/shop-api --since 15m --format short
```

Bạn sẽ thấy cả dòng `Nhận SIGTERM` của những task 1.0 đã được tắt nhẹ nhàng ở bước 8.

### Dọn dẹp Lab 3, bắt buộc

Script xóa service trước, vì service sẽ bật lại mọi task bị tắt. Sau đó nó gọi `don-dep.sh` của Bài 01-02 để xóa load balancer và mạng.

```bash
bash don-dep-2.sh lab3
bash kiem-tra-2.sh
bash kiem-tra.sh
```

Cả tám dòng của `kiem-tra-2.sh` và bảy dòng của `kiem-tra.sh` phải là `0`. Hôm sau mở Billing trong Console xem lại một lần.

Image trên máy `lab01` không tốn tiền, nhưng chiếm chỗ. Xóa bằng lệnh này:

```bash
docker rmi "$ECR/shop-api:1.0" "$ECR/shop-api:1.1"
```

### Tự kiểm tra Lab 3

- [ ] Thấy hai task trả lời luân phiên qua một địa chỉ.
- [ ] Đổi phiên bản mà vòng lặp không báo lỗi lần nào.
- [ ] Đọc được `stoppedReason` và nói được hai nguyên nhân làm task không kéo được image.
- [ ] Giải thích được vì sao shop-api có execution role mà không có task role.
- [ ] Hai script kiểm tra đều ra toàn số 0.

## Nếu bị vướng

| Bạn thấy | Thường là do | Thử cách này |
|---|---|---|
| Unknown options: --bucket-namespace | AWS CLI cũ | Cài lại CLI bản mới, xem `aws --version` |
| Presigned URL báo 403 ngay lần đầu | Đồng hồ máy ảo chạy sai | Gõ `timedatectl`, bật đồng bộ giờ rồi ký lại |
| Unable to validate the following destination configurations | Chưa cho S3 gọi hàm | Chạy lại `add-permission` rồi đặt notification |
| Messages rỗng khi đọc dead letter queue | Hàm chưa thử xong, hoặc message đang bị ẩn 30 giây | Đợi một phút rồi đọc lại |
| Bảng vẫn trống, log cũng trống | File không nằm trong `nhap/`, hoặc đuôi không phải `.csv` | Xem lại key bằng `aws s3 ls --recursive` |
| no basic auth credentials khi push | Đăng nhập ECR đã hết 12 giờ, hoặc sai Region | Chạy lại `get-login-password` và `docker login` |
| exec format error trong log của task | Image và `cpuArchitecture` khác kiểu CPU | Build và chạy `dang-ky.sh` trên cùng một máy |
| services-stable đợi mãi rồi báo lỗi | Task không khỏe hoặc không bật được | Xem `events` của service, rồi `stoppedReason` của task |

## Quiz nhanh

Mỗi câu có một đáp án đúng. Câu 1 đến 7 thuộc Bài 03, còn lại thuộc Bài 04. Hãy tự trả lời rồi mới mở đáp án.

### Câu 1

Bucket đã bật versioning. Bạn lỡ `aws s3 rm` một file. Lấy lại thế nào?

- **A.** Nhờ AWS Support khôi phục
- **B.** Xóa delete marker của file đó
- **C.** Khôi phục cả bucket từ snapshot
- **D.** Tắt versioning rồi bật lại

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Xóa thường chỉ đặt thêm một delete marker lên trên. Bỏ marker đi thì bản mới nhất hiện lại. S3 không có snapshot như ổ EBS. ([Bài 03 trang 7](../slides/03-aws-storage-database.pdf))

</details>

### Câu 2

Role của shop-api có `s3:GetObject` trên đúng bucket. Vậy mà đọc file vẫn bị từ chối, câu lỗi nhắc tới `kms:Decrypt`. Phải làm gì?

- **A.** Cho phép role dùng khóa KMS đó
- **B.** Thêm quyền s3:* cho role
- **C.** Tắt Block Public Access
- **D.** Đổi file sang lớp Standard

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** File mã hóa bằng SSE-KMS cần hai quyền: đọc object và dùng khóa. Thêm quyền S3 rộng hơn không giúp được gì. ([Bài 03 trang 25](../slides/03-aws-storage-database.pdf))

</details>

### Câu 3

Khách cần tải lên video 200 MB. Bạn không muốn dữ liệu đi qua shop-api, cũng không muốn mở bucket. Chọn cách nào?

- **A.** Bucket policy cho mọi người ghi
- **B.** Đưa access key vào ứng dụng
- **C.** Tăng RAM cho shop-api lên gấp đôi
- **D.** shop-api ký một presigned URL

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** shop-api kiểm tra khách rồi ký một URL ngắn hạn. Khách gửi file thẳng tới S3, bucket vẫn kín. ([Bài 03 trang 9](../slides/03-aws-storage-database.pdf))

</details>

### Câu 4

Mỗi tháng có thêm 100 GB log. Tháng đầu đọc thường xuyên, sau đó vài tháng mới đọc một lần nhưng cần đọc được ngay, giữ một năm. Chọn gì?

- **A.** Để hết ở S3 Standard cho dễ tìm
- **B.** Đưa vào Deep Archive từ đầu
- **C.** IA, rồi Glacier Instant, rồi xóa
- **D.** Chép sang EFS, xóa bằng cron

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Log mới ở Standard, cũ dần thì sang lớp rẻ hơn mà vẫn đọc được ngay, hết hạn tự xóa. Deep Archive phải đợi nhiều giờ mới lấy ra được. ([Bài 03 trang 8](../slides/03-aws-storage-database.pdf))

</details>

### Câu 5

Lúc 20:36 có người chạy `DELETE` thiếu `WHERE` trên RDS. Database đang bật Multi-AZ, backup giữ 7 ngày. Cứu bằng cách nào?

- **A.** Chuyển sang máy dự phòng
- **B.** Khôi phục về 20:35 ra máy mới
- **C.** Tạo read replica rồi promote
- **D.** Khởi động lại để hoàn tác

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Lệnh xóa đã được chép sang máy dự phòng ngay lập tức. Chỉ có khôi phục theo thời điểm mới quay lại được, và nó luôn tạo ra một database mới. ([Bài 03 trang 15](../slides/03-aws-storage-database.pdf))

</details>

### Câu 6

shop-api kết nối RDS thì đợi rất lâu rồi báo `timeout expired`. Nên xem gì trước?

- **A.** Mật khẩu trong Secrets Manager
- **B.** Phiên bản của PostgreSQL
- **C.** Số kết nối tối đa của database
- **D.** Security group của database

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Timeout nghĩa là gói tin không tới nơi. Sai mật khẩu hay hết kết nối thì database đã trả lời ngay bằng một câu lỗi khác. ([Bài 03 trang 26](../slides/03-aws-storage-database.pdf))

</details>

### Câu 7

Đội kinh doanh mỗi tuần hỏi một báo cáo mới, ghép đơn hàng với khách và sản phẩm. Dữ liệu chính nên để ở đâu?

- **A.** RDS PostgreSQL
- **B.** DynamoDB on-demand
- **C.** ElastiCache Valkey
- **D.** File CSV trên S3

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Câu hỏi thay đổi liên tục và cần JOIN là việc của SQL. DynamoDB chỉ hợp khi biết trước mọi câu hỏi, còn cache thì có thể mất dữ liệu. ([Bài 03 trang 22](../slides/03-aws-storage-database.pdf))

</details>

### Câu 8

Task ECS dừng ngay với lỗi `CannotPullContainerError`, cuối câu là `i/o timeout`. Tag trong ECR vẫn có. Nguyên nhân hợp lý nhất?

- **A.** Task role thiếu quyền đọc S3
- **B.** Image nặng hơn RAM của task
- **C.** Subnet không có đường ra ngoài
- **D.** Ứng dụng nghe sai cổng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Timeout là không có đường đi tới ECR. Cần NAT gateway hoặc endpoint, hay IP công cộng nếu task ở subnet public. Ứng dụng còn chưa kịp chạy. ([Bài 04 trang 9](../slides/04-aws-containers-serverless.pdf))

</details>

### Câu 9

Task shop-api chạy tốt, nhưng code gọi `PutItem` lên DynamoDB thì bị AccessDenied. Thêm quyền vào đâu?

- **A.** Execution role của task
- **B.** Task role của task
- **C.** Role của kho ECR
- **D.** User đã tạo service

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Code của bạn dùng task role. Execution role chỉ phục vụ ECS lúc kéo image, lấy secret và ghi log. ([Bài 04 trang 7](../slides/04-aws-containers-serverless.pdf))

</details>

### Câu 10

Bạn stop hết task của một service. Một phút sau chúng lại chạy. Làm gì đây?

- **A.** Đặt desired count bằng 0
- **B.** Stop lại lần nữa cho chắc
- **C.** Xóa image khỏi kho ECR
- **D.** Xóa log group của service

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Service luôn giữ đủ số task đã đặt. Muốn dừng thì đổi con số đó về 0, hoặc xóa service. ([Bài 04 trang 5](../slides/04-aws-containers-serverless.pdf))

</details>

### Câu 11

File tải lên S3 gọi một hàm Lambda, và hàm bị lỗi. Không ai cấu hình gì thêm. Chuyện gì xảy ra với sự kiện đó?

- **A.** S3 gửi lại mãi cho tới khi được
- **B.** Lambda bỏ ngay sau lần lỗi đầu
- **C.** Sự kiện tự vào hàng đợi SQS
- **D.** Lambda thử lại hai lần rồi bỏ

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Với lời gọi bất đồng bộ, Lambda thử lại hai lần rồi bỏ. Muốn giữ lại để sửa thì phải tự gắn DLQ hoặc on-failure destination. ([Bài 04 trang 22](../slides/04-aws-containers-serverless.pdf))

</details>

### Câu 12

Hàm xử lý đơn hàng thỉnh thoảng trừ tiền khách hai lần, dù khách chỉ đặt một đơn. Sửa thế nào cho đúng?

- **A.** Tăng timeout của hàm lên 30 phút
- **B.** Tắt cơ chế thử lại của Lambda
- **C.** Ghi theo mã đơn, trùng thì bỏ
- **D.** Đổi hàng đợi từ SQS sang SNS

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** SQS, SNS và EventBridge đều có thể đưa một tin hai lần. Code phải nhận ra đơn đã xử lý. Tắt thử lại thì lần lỗi mạng tới sẽ mất đơn. ([Bài 04 trang 21](../slides/04-aws-containers-serverless.pdf))

</details>

### Câu 13

API nội bộ có khoảng 200.000 request mỗi tháng, ban đêm không ai gọi, mỗi lần chạy 100 ms. Cách chạy nào rẻ nhất?

- **A.** Hai task Fargate sau ALB
- **B.** Lambda sau HTTP API
- **C.** Hai máy EC2 sau ALB
- **D.** Một cluster EKS nhỏ

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Lambda tính theo lần gọi, chưa tới một USD mỗi tháng ở mức này. Ba cách còn lại đều có khoản cố định từ vài chục USD. ([Bài 04 trang 25](../slides/04-aws-containers-serverless.pdf))

</details>

### Câu 14

Bấm xuất báo cáo, khách nhận lỗi sau 30 giây, dù hàm Lambda đặt timeout 5 phút và vẫn chạy xong. Vì sao?

- **A.** HTTP API chỉ đợi tối đa 30 giây
- **B.** Lambda tự dừng khi quá 30 giây
- **C.** DynamoDB khóa bảng khi đọc lâu
- **D.** CloudWatch Logs đã đầy

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** API Gateway bỏ cuộc trước hàm. Việc lâu thì nhận yêu cầu, bỏ vào SQS, trả lời ngay, rồi báo cho khách khi file đã xong. ([Bài 04 trang 20](../slides/04-aws-containers-serverless.pdf))

</details>

## Bạn đang ở đâu?

| Số câu đúng | Nên làm gì tiếp |
|---|---|
| 12 đến 14 | Sang Bài 05, bắt đầu với Terraform: viết lại hạ tầng này thành code thay cho gõ từng lệnh. |
| 9 đến 11 | Xem lại các trang ghi ở câu sai rồi đi tiếp. |
| Dưới 9 | Đọc lại phần S3 của Bài 03, phần Lambda của Bài 04, rồi làm lại Lab 2. |

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
