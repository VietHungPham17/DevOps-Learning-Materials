# Bài 03: Lưu trữ và Database trên AWS

> Xem bản trình chiếu có sơ đồ đầy đủ: [03-aws-storage-database.pdf](../slides/03-aws-storage-database.pdf) | Thực hành: [Lab & Quiz](../labs/03-04-aws-storage-serverless-lab-quiz.md) | [Mục lục Module 3](../README.md)

Máy chủ thay được trong vài phút. Dữ liệu thì không, nên phải chọn đúng chỗ để. Bài này nối tiếp [Bài 02](02-aws-network-compute.md): shop-api đã chạy ở hai AZ, giờ cần chỗ để ảnh, hóa đơn và đơn hàng.

Giá trong bài là giá ở Singapore, tháng 12/2026. Xem lại trang giá của AWS trước khi quyết định.

## 1. S3: kho object

*Slide trang 3 đến 10*

### Bucket, object, key

| Khái niệm | Là gì | Ví dụ |
|---|---|---|
| Bucket | Thùng chứa, nằm ở một Region | `shop-anh` |
| Object | Một file cùng metadata của nó, lớn nhất 50 TB | ảnh sản phẩm |
| Key | Tên đầy đủ của object | `hoa-don/2026/12/0001.pdf` |
| Prefix | Phần đầu của key, dùng để lọc | `hoa-don/2026/` |

- S3 không có thư mục thật. Dấu `/` chỉ là một ký tự trong tên, Console vẽ thành thư mục cho dễ nhìn.
- Muốn đổi nội dung thì ghi lại cả object, không sửa một đoạn ở giữa.
- S3 Standard chép mỗi object ra ít nhất ba AZ, độ bền thiết kế là 99,999999999%.
- Tên bucket kiểu cũ phải khác với mọi bucket trên thế giới. Nay AWS khuyên tạo trong **namespace riêng của tài khoản**, tên kết thúc bằng `-111122223333-ap-southeast-1-an`. Tên này không ai khác chiếm được.

### Ai được mở một object

```mermaid
flowchart LR
  A[Request] --> B{Có câu Deny khớp?}
  B -->|có| X[403]
  B -->|không| C{Truy cập công khai và đang bị chặn?}
  C -->|có| X
  C -->|không| D{Có câu Allow khớp?}
  D -->|không| X
  D -->|có| E[200, trả object]
```

| | IAM policy | Bucket policy |
|---|---|---|
| Gắn vào | User, nhóm, role | Bucket |
| Trả lời câu | Người này được làm gì? | Ai được chạm vào bucket này? |
| Có `Principal` | Không | Có |
| Hay dùng để | Cho shop-api đọc ghi một prefix | Cấm chung, cho tài khoản khác, cho CloudFront |

- Cùng một tài khoản thì chỉ cần **một trong hai** bên cho phép. Khác tài khoản thì **cả hai** bên phải cho.
- **Block Public Access** bật sẵn cho mọi bucket mới. Cứ để vậy.
- **Mã hóa** cũng có sẵn: object mới luôn được mã hóa bằng SSE-S3, miễn phí. Dùng SSE-KMS khi cần xem ai đã dùng khóa, và khi đó người đọc phải có thêm quyền với khóa.

Policy vừa đủ cho shop-api chỉ có hai việc, trên đúng một prefix:

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": "arn:aws:s3:::shop-anh/anh/*"
}
```

> [!WARNING]
> `s3:ListBucket` phải viết trên bucket (`arn:aws:s3:::shop-anh`), còn `s3:GetObject` viết trên object (`arn:aws:s3:::shop-anh/*`). Viết nhầm thì policy vẫn hợp lệ, chỉ là không khớp gì cả.

### Versioning

Bật versioning thì ghi đè tạo thêm một phiên bản, còn xóa chỉ đặt một **delete marker** lên trên cùng. Bỏ marker đi là file trở lại. Bạn sẽ tự làm việc này trong Lab 1.

- Mỗi bản cũ tính tiền như một object riêng. File 1 GB ghi đè 30 lần là 30 GB, nên luôn đi kèm lifecycle.
- Người có đủ quyền vẫn xóa được hết các bản. Dữ liệu không được phép mất thì thêm **Object Lock** hoặc chép sang tài khoản khác.

### Lớp lưu trữ và lifecycle

| Lớp | Giá mỗi GB mỗi tháng | Giữ tối thiểu | Hợp với |
|---|---|---|---|
| **Standard** | 0,025 USD | không | File mới, dùng thường xuyên |
| **Intelligent-Tiering** | 0,025 xuống 0,005 USD | không | Không đoán được lúc nào cần. Phí theo dõi 2,5 USD mỗi triệu file |
| **Standard-IA** | 0,0138 USD | 30 ngày | Ít đọc. Đọc ra trả 0,01 USD mỗi GB |
| **Glacier Instant Retrieval** | 0,005 USD | khoảng 3 tháng | Vài tháng đọc một lần, đọc được ngay, 0,03 USD mỗi GB |
| **Glacier Deep Archive** | rẻ nhất | 180 ngày | Giữ theo luật, lấy ra phải đợi nhiều giờ |

Ví dụ: mỗi tháng thêm 100 GB log, giữ một năm. Để hết ở Standard thì lúc nào cũng có 1.200 GB, tốn 30 USD mỗi tháng. Dùng lifecycle:

| Tuổi của log | Lượng đang giữ | Lớp | Tiền mỗi tháng |
|---|---|---|---|
| 0 đến 30 ngày | 100 GB | Standard | 2,50 USD |
| 30 đến 120 ngày | 300 GB | Standard-IA | 4,14 USD |
| 120 đến 365 ngày | 805 GB | Glacier Instant | 4,03 USD |
| | | **Cộng** | **10,67 USD** |

File dưới 128 KB mặc định không được chuyển lớp. Xóa sớm vẫn trả đủ thời gian tối thiểu.

### Presigned URL

shop-api kiểm tra khách đã đăng nhập, rồi ký một URL ngắn hạn bằng role của mình. Trình duyệt dùng URL đó gửi file thẳng tới S3. File không đi qua shop-api, bucket vẫn kín.

- URL mang quyền của người ký. Ai cầm URL cũng dùng được, nên đặt hạn ngắn và đừng ghi nó vào log.
- Hạn tối đa là 7 ngày. Nhưng nếu ký bằng role thì URL chết cùng lúc với phiên của role, có khi chỉ sau một giờ.

### Trang web tĩnh sau CloudFront

Đặt CloudFront phía trước, bucket vẫn khóa. CloudFront ký vào request bằng **OAC** (Origin Access Control), và bucket policy chỉ cho đúng distribution đó đọc:

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "cloudfront.amazonaws.com" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::shop-web/*",
  "Condition": { "StringEquals": {
    "AWS:SourceArn":
      "arn:aws:cloudfront::111122223333:distribution/E1ABC"
  } }
}
```

- Static website hosting của riêng S3 chỉ có HTTP và bắt mở bucket ra công khai. Đừng dùng cho trang thật.
- Chứng chỉ ACM cho CloudFront phải tạo ở `us-east-1`.
- Sửa file mà khách vẫn thấy bản cũ là do cache. Đặt tên file có mã phiên bản, hoặc tạo một invalidation cho `index.html`.

## 2. Ổ đĩa, file chung và RDS

*Slide trang 11 đến 17*

### EBS, EFS, FSx

| | EBS gp3 | EFS | FSx | S3 Standard |
|---|---|---|---|---|
| Kiểu | Ổ đĩa | Thư mục chung | Thư mục chung | Kho object |
| Mấy máy cùng dùng | Một máy | Hàng nghìn máy Linux | Nhiều máy | Không giới hạn |
| Phạm vi | Một AZ | Cả Region | Một hoặc hai AZ | Cả Region |
| Giá mỗi GB | 0,096 USD | 0,36 USD, lớp IA 0,0272 | Tùy loại | 0,025 USD |
| Hợp với | Ổ hệ điều hành, database | Ứng dụng cũ cần thư mục chung | Windows, NetApp, Lustre, ZFS | Ảnh, log, backup |

Viết ứng dụng mới thì để file ở S3 trước. EFS đắt hơn khoảng 14 lần, chỉ đáng khi phần mềm bắt buộc có thư mục chung. Nay S3 cũng gắn được như một thư mục qua **S3 Files**, có tính phí riêng.

### RDS PostgreSQL

RDS lo máy chủ, vá lỗi, backup và chuyển máy khi hỏng. Bạn vẫn lo bảng, index, câu truy vấn chậm và quyền truy cập.

```bash
aws rds create-db-subnet-group \
  --db-subnet-group-name shop-db \
  --db-subnet-group-description "hai AZ" \
  --subnet-ids "$PRI_A" "$PRI_B"
aws rds create-db-instance \
  --db-instance-identifier shop-db \
  --engine postgres --engine-version 18 \
  --db-instance-class db.t4g.micro \
  --storage-type gp3 --allocated-storage 20 \
  --storage-encrypted --multi-az --deletion-protection \
  --db-subnet-group-name shop-db \
  --vpc-security-group-ids "$DB_SG" \
  --no-publicly-accessible --master-username shop \
  --manage-master-user-password \
  --backup-retention-period 7
```

- **Subnet group** cần subnet ở ít nhất hai AZ. Dùng hai subnet private.
- **Security group** shop-db chỉ cho nhóm shop-app vào cổng 5432.
- Tạo bằng CLI mà quên `--backup-retention-period` thì chỉ giữ backup 1 ngày.
- Giá: db.t4g.micro và 20 GB khoảng 21 USD mỗi tháng, bật Multi-AZ khoảng 43 USD.

### Multi-AZ khác read replica

| | Multi-AZ | Read replica |
|---|---|---|
| Để làm gì | Không bị ngừng khi máy chính hỏng | Đọc được nhiều hơn |
| Cách chép | Đồng bộ, không mất dữ liệu | Chép sau, có thể trễ vài giây |
| Đọc được từ bản sao | Không | Có, qua endpoint riêng |
| Máy chính hỏng | Tự chuyển, thường 1 tới 2 phút, tên miền giữ nguyên | Phải promote bằng tay |
| Lỡ chạy `DELETE` thiếu `WHERE` | Mất ở cả hai nơi | Mất theo sau vài giây |

Cả hai đều không phải backup. Ngoài ra còn **Multi-AZ DB cluster**, có hai máy dự phòng cho đọc, dùng khi cần cả hai việc.

### Khôi phục về một thời điểm

RDS chụp snapshot mỗi ngày và cất transaction log lên S3 mỗi 5 phút. Nhờ đó bạn lùi được về từng giây trong thời gian giữ backup, tối đa 35 ngày.

```bash
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier shop-db \
  --target-db-instance-identifier shop-db-2035 \
  --restore-time 2026-12-24T13:35:00Z \
  --db-subnet-group-name shop-db \
  --vpc-security-group-ids "$DB_SG"
```

- Kết quả luôn là một **database mới**. Database cũ vẫn chạy, bạn tự chép dữ liệu sang hoặc đổi địa chỉ kết nối.
- Giờ trong lệnh là UTC, chậm hơn Việt Nam 7 tiếng.
- Snapshot tự động mất theo khi xóa database, trừ khi bạn chọn giữ lại. Snapshot chụp tay thì ở lại và vẫn tính tiền.

### Mật khẩu trong Secrets Manager

`--manage-master-user-password` để RDS tự sinh mật khẩu, cất vào Secrets Manager và đổi mỗi 7 ngày. shop-api dùng role để đọc secret:

```python
import json
import os

import boto3


def mat_khau():
    sm = boto3.client("secretsmanager")
    r = sm.get_secret_value(SecretId=os.environ["DB_SECRET_ARN"])
    return json.loads(r["SecretString"])
```

Đăng nhập trượt thì đọc lại secret rồi thử lần nữa, vì mật khẩu có thể vừa được đổi. Secrets Manager tốn 0,40 USD mỗi secret mỗi tháng. Cấu hình ít nhạy cảm thì để ở **Parameter Store**, miễn phí ở mức Standard nhưng không tự đổi mật khẩu.

### Aurora

Aurora nói cùng giao thức với PostgreSQL hoặc MySQL, nhưng tách máy tính khỏi kho lưu. Kho lưu có sáu bản sao ở ba AZ, tối đa 15 reader đọc chung. Máy ghi hỏng thì một reader lên thay, thường dưới 60 giây. **Serverless v2** tự tăng giảm theo tải, có thể về 0 lúc rảnh.

Nên chọn khi đã đo thấy RDS thiếu sức đọc hoặc cần chuyển đổi dự phòng nhanh hơn. Một db.t4g nhỏ vẫn gánh được thì chưa cần.

> [!NOTE]
> Bản lớn của PostgreSQL hết hạn hỗ trợ mà chưa nâng thì tự rơi vào **Extended Support** và bị tính thêm tiền. PostgreSQL 14 trên RDS tới mốc này ngày 28/02/2027.

## 3. DynamoDB, cache và cách chọn

*Slide trang 18 đến 22*

### Partition key và sort key

| `khach_id` (partition key) | `thoi_gian` (sort key) | `tong` |
|---|---|---|
| kh-07 | 2026-12-01T09:12 | 89000 |
| kh-07 | 2026-12-18T20:03 | 45000 |
| kh-31 | 2026-12-02T11:30 | 39000 |

- **Partition key** trả lời “ở đâu”: DynamoDB băm nó ra để chọn chỗ cất. Câu Query nào cũng phải có.
- **Sort key** trả lời “đoạn nào”: các dòng cùng khách nằm cạnh nhau, xếp theo giờ.
- **Query** đi thẳng tới một partition. **Scan** đọc hết cả bảng rồi mới lọc, trả tiền cho mọi dòng đã đọc.
- Muốn tìm theo khóa khác thì tạo thêm một GSI.
- Chọn partition key có nhiều giá trị và được gọi đều nhau. Lấy ngày làm khóa thì cả hệ thống dồn vào một chỗ và bị chặn.

```bash
aws dynamodb query --table-name don-hang \
  --key-condition-expression \
    'khach_id = :k AND begins_with(thoi_gian, :t)' \
  --expression-attribute-values '{
    ":k": {"S": "kh-07"}, ":t": {"S": "2026-12"} }' \
  --no-scan-index-forward
```

| Hợp | Không hợp |
|---|---|
| Giỏ hàng, phiên đăng nhập, sự kiện | JOIN, báo cáo theo câu hỏi mới mỗi tuần |
| Lượng gọi lúc rất thấp, lúc rất cao | Dòng lớn hơn 400 KB |
| Ghép với Lambda, không phải giữ kết nối | Chưa biết sẽ hỏi những câu gì |

Bắt đầu với **on-demand**: 0,71 USD mỗi triệu lượt ghi, 0,1425 USD mỗi triệu lượt đọc, không gọi thì không mất. Tải đều cả ngày và đã đo được thì tính tới provisioned. Dòng cũ có thể tự xóa nhờ TTL.

### Cache với ElastiCache

Cách hay dùng nhất là **cache-aside**: hỏi cache trước, không có thì hỏi database, rồi cất kết quả vào cache kèm TTL. Trúng cache 90% thì database chỉ còn nhận 10% lượt đọc.

- Tạo mới thì chọn **Valkey**, nhánh mã nguồn mở tách ra từ Redis, dùng cùng lệnh và rẻ hơn Redis OSS trên ElastiCache.
- Một máy cache.t4g.micro khoảng 14 USD mỗi tháng. Có cả kiểu serverless.
- Cache phải mất được. Tắt cache mà ứng dụng sai dữ liệu tức là bạn đang dùng nó làm database.

### Chọn database bằng câu hỏi

| Câu hỏi | Nếu đúng thì chọn |
|---|---|
| Cần JOIN, giao dịch nhiều bảng, hay báo cáo tùy hứng? | **RDS PostgreSQL** |
| Đang dùng RDS mà thiếu sức đọc, cần dự phòng nhanh hơn? | **Aurora** |
| Luôn tìm theo một khóa biết trước, lượng gọi lên xuống mạnh? | **DynamoDB** |
| Đọc đi đọc lại một thứ, mất cũng tính lại được? | **ElastiCache**, đứng trước một database khác |
| File, ảnh, video, bản backup? | **S3**, database chỉ giữ key |

Phân vân thì lấy PostgreSQL. Mỗi loại database thêm vào là thêm một thứ phải sao lưu, theo dõi và học cách sửa.

## 4. Sao lưu và tìm lỗi

*Slide trang 23 đến 26*

### AWS Backup

Một **backup plan** ghi rõ khi nào chụp, giữ bao lâu, áp dụng cho thứ gì (theo tag) và chép đi đâu. Nó dùng chung cho RDS, Aurora, DynamoDB, EBS, EFS, FSx và S3.

- Hỏi trước hai con số. **RPO:** chịu mất dữ liệu bao nhiêu phút. **RTO:** chịu ngừng bao lâu.
- Chép một bản sang tài khoản khác và khóa bằng **Vault Lock**. Tài khoản chính bị chiếm thì vẫn còn bản này. Hai tài khoản phải cùng một AWS Organizations.
- **Restore testing** tự khôi phục thử theo lịch. Backup chưa từng khôi phục thử thì chưa phải là backup.

### AccessDenied trên S3

| Câu lỗi nhắc tới | Nghĩa là |
|---|---|
| no identity-based policy allows | Role thiếu quyền, thêm Allow |
| explicit deny in a resource-based policy | Bucket policy cấm, thêm Allow vô ích |
| BlockPublicPolicy | Bạn đang cố mở bucket ra Internet |
| kms:Decrypt | Được đọc file nhưng không được dùng khóa |

```bash
aws sts get-caller-identity
aws s3api get-bucket-policy --bucket "$B" --query Policy --output text
aws s3api get-public-access-block --bucket "$B"
aws s3api head-object --bucket "$B" --key "$K" \
  --query '[ServerSideEncryption,SSEKMSKeyId]'
```

> [!TIP]
> Nhận 403 có khi chỉ vì file không tồn tại. Thiếu quyền `s3:ListBucket` thì S3 trả 403 thay cho 404. Kiểm tra lại key trước.

### Không nối được RDS

| Bạn thấy | Nghĩa là | Sửa ở đâu |
|---|---|---|
| `timeout expired` | Gói tin không tới nơi | Security group shop-db cho shop-app vào 5432 chưa? |
| `could not translate host name` | Sai tên máy chủ | Chép lại endpoint, xem đã available chưa |
| `password authentication failed` | Đã tới nơi, mật khẩu sai | Mật khẩu vừa được xoay, đọc lại secret |
| `no pg_hba.conf entry` | Database bắt dùng TLS | Thêm `sslmode=verify-full` và file CA của RDS |
| `too many clients already` | Hết số kết nối | Connection pool, hoặc RDS Proxy cho Lambda |
| Trạng thái `storage-full` | Ổ đầy, database dừng | Bật storage autoscaling, cảnh báo khi còn 20% |

Muốn xem dữ liệu từ laptop thì đừng bật publicly accessible. Mở một đường hầm bằng Session Manager qua một máy trong VPC.

## Những điều đáng nhớ

1. **File để ở S3.** Database chỉ giữ key. Block Public Access luôn bật.
2. **Versioning cộng lifecycle.** Một cái cứu file, một cái giữ hóa đơn.
3. **Multi-AZ khác read replica.** Một cái để không ngừng, một cái để đọc nhiều hơn.
4. **Khôi phục ra database mới.** Thử trước khi cần, đo xem mất bao lâu.
5. **Phân vân thì PostgreSQL.** DynamoDB khi biết trước mọi câu hỏi.
6. **Không ai giữ mật khẩu.** Secrets Manager giữ, role được phép đọc.

## Câu hỏi tự kiểm tra

1. Bucket đã bật versioning, bạn chạy lệnh xóa file. File còn ở đâu?
2. Role có quyền đọc mà vẫn AccessDenied. Kể ba nguyên nhân.
3. Vì sao Multi-AZ không cứu được bảng bị xóa nhầm?
4. Khôi phục RDS xong, ứng dụng có tự dùng bản mới không?
5. Báo cáo doanh thu theo tháng nên để ở đâu, vì sao?

**Tiếp theo:** làm Lab 1 trong [Lab & Quiz Bài 03-04](../labs/03-04-aws-storage-serverless-lab-quiz.md), rồi sang [Bài 04: Container và Serverless trên AWS](04-aws-containers-serverless.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
