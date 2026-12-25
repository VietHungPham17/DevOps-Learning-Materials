# Bài 04: Container và Serverless trên AWS

> Xem bản trình chiếu có sơ đồ đầy đủ: [04-aws-containers-serverless.pdf](../slides/04-aws-containers-serverless.pdf) | Thực hành: [Lab & Quiz](../labs/03-04-aws-storage-serverless-lab-quiz.md) | [Mục lục Module 3](../README.md)

Ở [Bài 02](02-aws-network-compute.md) bạn chạy shop-api trên EC2 và phải tự vá máy. Bài này có hai cách để khỏi làm việc đó: đưa container cho ECS Fargate, hoặc đưa code cho Lambda. Bạn cũng sẽ tính xem khi nào mỗi cách đắt hơn.

Giá trong bài là giá ở Singapore, tháng 12/2026. Xem lại trang giá của AWS trước khi quyết định.

## 1. Container trên ECS

*Slide trang 3 đến 9*

**Image** là gói gồm code và mọi thứ nó cần để chạy. **Container** là một bản đang chạy của image đó. Module 4 sẽ học kỹ cách làm ra image, ở đây ta chỉ dùng.

### ECR: kho image

```bash
ECR=111122223333.dkr.ecr.ap-southeast-1.amazonaws.com
aws ecr get-login-password | docker login \
  --username AWS --password-stdin "$ECR"
docker build -t "$ECR/shop-api:1.0" .
docker push "$ECR/shop-api:1.0"
```

- Mật khẩu đăng nhập chỉ sống 12 giờ, không có mật khẩu cố định nào để lộ.
- Đặt tag theo phiên bản. Nhìn `latest` không ai biết đang chạy bản nào, cũng không lùi về được.
- Bật `scanOnPush` để đẩy lên là quét ngay. Bản quét miễn phí chỉ soi gói của hệ điều hành. Muốn soi cả thư viện Python, Node thì bật **enhanced scanning**, có tính phí.
- **Lifecycle policy** tự xóa image cũ, ví dụ chỉ giữ 10 bản mới nhất. Lưu image tốn 0,10 USD mỗi GB mỗi tháng.

### Bốn chữ phải thuộc

| Chữ | Là gì |
|---|---|
| **Task definition** | Bản thiết kế: image nào, bao nhiêu CPU, RAM, role gì. Có đánh số, không sửa được |
| **Task** | Một bản đang chạy của bản thiết kế, gồm một hay vài container |
| **Service** | Giữ đủ số task, thay task chết, ghi tên task vào load balancer |
| **Cluster** | Nhóm chứa các service và task |

Muốn đổi thì đăng ký task definition số 8 rồi bảo service dùng bản 8. Lùi lại là trỏ về bản 7. Các container trong một task dùng chung IP và gọi nhau qua `localhost`. Đừng nhét database vào chung task với shop-api, vì hai thứ đó cần co giãn khác nhau.

### Task definition

```json
{
  "family": "shop-api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::111122223333:role/shop-ecs-exec",
  "taskRoleArn": "arn:aws:iam::111122223333:role/shop-api-task",
  "containerDefinitions": [
    {
      "name": "shop-api",
      "image": "111122223333.dkr.ecr.ap-southeast-1.amazonaws.com/shop-api:1.0",
      "portMappings": [{ "containerPort": 8080 }],
      "environment": [{ "name": "BUCKET", "value": "shop-anh" }]
    }
  ]
}
```

- `256` là 0,25 vCPU, `512` là 512 MB. Fargate chỉ nhận một số cặp CPU và RAM.
- Mật khẩu để ở mục `secrets`, trỏ tới Secrets Manager. Để ở `environment` thì ai xem được task definition là đọc được.
- ECS lấy secret lúc bật task. Secret đổi thì phải bật task mới.

### Hai role, hai người dùng

| | Execution role | Task role |
|---|---|---|
| Ai dùng | ECS agent, để bật task | Code của bạn, lúc đang chạy |
| Dùng để | Kéo image, lấy secret, gửi log | Gọi S3, DynamoDB, SQS |
| Thiếu quyền thì | Task không chạy lên được | Task chạy, code báo AccessDenied |

App không gọi AWS thì không cần task role. Đừng dùng một role cho cả hai việc: shop-api bị chiếm thì kẻ xấu có luôn quyền của ECS agent.

### Fargate hay EC2

| Cách chạy | Bạn lo gì | Chọn khi |
|---|---|---|
| **Fargate** | Chỉ chọn CPU và RAM cho task | Mặc định. Đội nhỏ, tải vừa |
| **Fargate Spot** | Như trên, và chịu bị lấy lại sau hai phút báo trước | Việc nền làm lại được |
| **Managed Instances** | Chọn loại máy, AWS lo vá, có thêm phí | Cần máy riêng mà ngại trông |
| **EC2** | Cả nhóm máy | Cần GPU, hoặc nhiều task chạy kín máy cả ngày |

Giá Fargate là 0,05056 USD mỗi vCPU-giờ và 0,00553 USD mỗi GB-giờ. Task ARM rẻ hơn khoảng 20%.

### Mạng và load balancer

Mỗi task có một IP riêng, ALB gọi thẳng vào task. Ba chỗ hay sai:

1. Target group phải là kiểu `ip`, không phải `instance`.
2. Security group của task phải mở cổng 8080 cho nhóm shop-alb.
3. Task phải có đường ra để kéo image và gửi log. Ở subnet private cần NAT gateway, hoặc interface endpoint cho ECR và Logs cộng gateway endpoint cho S3.

> [!NOTE]
> Trong lab ta đặt task ở subnet public, có IP công cộng, để khỏi trả tiền NAT. Security group vẫn chỉ cho ALB vào. Hệ thống thật nên để ở private.

Task vừa bật đã bị tắt rồi lặp lại mãi thường là do health check chờ quá ngắn. Tăng `healthCheckGracePeriodSeconds`.

## 2. Đổi phiên bản, co giãn và EKS

*Slide trang 10 đến 13*

### Rolling và blue/green

| | Rolling | Blue/green |
|---|---|---|
| Cách làm | Thay dần từng task | Dựng đủ bộ mới rồi chuyển request sang |
| Bản mới lỗi thì sao | Circuit breaker tự quay về bản cũ | Chuyển về bộ cũ, gần như ngay |
| Hợp với | Đa số trường hợp, mặc định | Thay đổi lớn, cần thử trước |

ECS nay có sẵn cả **canary** (cho 5% khách thử trước) và **linear** (tăng dần). Dù kiểu nào, bản 1.0 và 1.1 cũng có lúc cùng dùng một database, nên đổi bảng phải tương thích ngược.

### Tự quay lui và tự co giãn

```bash
aws ecs update-service --cluster shop --service shop-api \
  --deployment-configuration \
  'deploymentCircuitBreaker={enable=true,rollback=true}'

R=service/shop/shop-api N=ecs:service:DesiredCount
aws application-autoscaling register-scalable-target \
  --service-namespace ecs --resource-id "$R" \
  --scalable-dimension "$N" \
  --min-capacity 2 --max-capacity 10
```

Sau đó thêm một target tracking policy giữ CPU quanh 50%, giống Bài 02. Số lớn nhất cũng là trần cho hóa đơn.

- Task mới cần khoảng một phút để sẵn sàng. Đợt đông tới trong vài giây thì phải để dư từ trước.
- Khi bị tắt, container nhận **SIGTERM** và có 30 giây để làm nốt. Không xử lý thì khách đang chờ sẽ gặp lỗi.

### EKS nhìn từ xa

| | ECS | EKS |
|---|---|---|
| Phí điều phối | 0 USD | 73 USD mỗi tháng cho một cluster |
| Phải học | Vài khái niệm | Pod, Deployment, Ingress, Helm... |
| Nâng cấp | Không có gì để nâng | Vài tháng có bản mới, trễ quá thì trả thêm phí |
| Chuyển sang nơi khác | Viết lại cấu hình | Gần như giữ nguyên file YAML |

Chọn EKS khi đội đã biết Kubernetes, chạy ở nhiều cloud, hoặc cần công cụ chỉ có trên Kubernetes. Chỉ dùng AWS và không có ai chuyên trông cluster thì ECS là đủ. Module 4 sẽ học Kubernetes từ đầu.

> [!WARNING]
> **App Runner** đã đóng với khách mới từ 30/04/2026. AWS khuyên dùng **ECS Express Mode**: đưa một image, nó tự dựng Fargate, ALB có HTTPS và co giãn.

## 3. Lambda: chạy khi có việc

*Slide trang 14 đến 18*

### Ba kiểu gọi hàm

| Kiểu | Ví dụ | Hàm lỗi thì ai thử lại |
|---|---|---|
| **Đồng bộ** | API Gateway, `aws lambda invoke` | Người gọi tự lo |
| **Bất đồng bộ** | S3, SNS, EventBridge | Lambda thử lại 2 lần, rồi đưa vào DLQ |
| **Lambda tự đi lấy** | SQS, DynamoDB Streams | Message quay lại hàng đợi |

```python
import os
from urllib.parse import unquote_plus

import boto3

s3 = boto3.client("s3")      # chạy một lần, lúc môi trường khởi động
bang = os.environ["BANG"]    # biến môi trường


def handler(event, context):  # chạy mỗi sự kiện
    for r in event["Records"]:
        key = unquote_plus(r["s3"]["object"]["key"])
        print("file mới:", key)
```

- **Execution role** của hàm quyết định code được gọi gì.
- Ai được gọi hàm là việc khác: đó là **resource policy** của hàm, thêm bằng `aws lambda add-permission`.

### Cold start

Lần đầu, hoặc khi thêm môi trường mới, Lambda phải tải code và chạy phần ngoài handler. Các lần sau dùng lại môi trường đó nên nhanh.

- Gói code nhỏ, chỉ import thứ cần dùng. Tăng RAM thì CPU tăng theo.
- **SnapStart** (Java, Python, .NET) chụp sẵn môi trường đã khởi động.
- API có khách đang đợi, cần trả lời ổn định thì trả tiền cho **provisioned concurrency**. Việc chạy nền thì cứ để cold start.
- Thời gian init nay cũng tính tiền.

### Giới hạn cần biết

| Giới hạn | Con số | Đụng phải thì |
|---|---|---|
| Thời gian một lần chạy | Tối đa 30 phút, mặc định 3 giây | Chia nhỏ việc, hoặc chạy ECS task |
| RAM | 128 MB tới 10.240 MB | 1.769 MB thì được trọn 1 vCPU |
| Dữ liệu gửi vào | 6 MB đồng bộ, 1 MB bất đồng bộ | Để file ở S3, chỉ gửi key |
| Gói code | zip 250 MB sau khi giải nén, image 10 GB | Vượt mức zip thì dùng image |
| Chạy cùng lúc | 1.000 mỗi Region, tài khoản mới thấp hơn | Lỗi 429, xin tăng quota |
| Ổ `/tmp` | 512 MB, tăng được tới 10 GB | Có thể còn file của lần trước, nhớ dọn |
| Biến môi trường | Tổng cộng 4 KB | Cấu hình dài để ở Parameter Store |

Timeout tối đa tăng từ 15 lên 30 phút từ tháng 11/2026. Nhiều bài viết trên mạng vẫn ghi 15 phút.

**Layer** là gói thư viện dùng chung cho nhiều hàm, tối đa 5 layer mỗi hàm. Giờ nhiều đội đóng thẳng thư viện vào zip hoặc image cho dễ theo dõi phiên bản. Dùng image thì nó phải nằm trong ECR và nói đúng giao thức của Lambda, dễ nhất là xây từ `public.ecr.aws/lambda/python`.

### Version và alias

**Version** đóng băng cả code lẫn cấu hình. **Alias** là một tên trỏ tới version. Nguồn gọi cứ trỏ vào alias `prod`, lùi bản chỉ là trỏ alias về số cũ.

```bash
aws lambda publish-version --function-name shop-san-pham
aws lambda update-alias --function-name shop-san-pham \
  --name prod --function-version 7 \
  --routing-config 'AdditionalVersionWeights={"8"=0.1}'
```

Lệnh trên cho 10% lượt gọi thử bản 8. Đừng để khách gọi vào `$LATEST`, vì đó là bản đang sửa.

## 4. Nối các mảnh bằng sự kiện

*Slide trang 19 đến 23*

### API Gateway

| | HTTP API | REST API | Function URL |
|---|---|---|---|
| Giá mỗi triệu request | 1,25 USD | 4,25 USD | Không thêm phí |
| Có gì | JWT, CORS | Thêm API key, cache, kiểm tra body | Một địa chỉ HTTPS cho một hàm |
| Chọn khi | Mặc định | Cần đúng các thứ trên | Webhook, việc nội bộ |

HTTP API đợi tối đa **30 giây**, dù hàm được chạy 30 phút. Việc lâu thì nhận đơn, bỏ vào SQS, trả về 202 ngay, rồi xử lý phía sau.

### SQS, SNS, EventBridge

| | SQS | SNS | EventBridge |
|---|---|---|---|
| Việc chính | Giữ việc tới khi có người làm | Phát một tin cho nhiều nơi | Chọn người nhận theo nội dung |
| Ai nhận | Một người xử lý mỗi message | Mọi nơi đã đăng ký | Nơi nào khớp rule |
| Giá mỗi triệu | Miễn phí triệu đầu mỗi tháng | 0,50 USD | 1,00 USD cho sự kiện của bạn |

Hay ghép với nhau: SNS hoặc EventBridge phát ra, mỗi bên nhận có một hàng đợi SQS riêng. Bên nào chết thì chỉ hàng đợi của bên đó dài ra.

> [!WARNING]
> Cả ba đều có thể đưa **một tin hai lần**. Code nhận phải ghi theo mã đơn, đã xử lý rồi thì bỏ qua.

### Dead letter queue

```mermaid
flowchart LR
  A[File mới trên S3] --> B[Hàm Lambda]
  B -->|chạy xong| C[(DynamoDB)]
  B -->|lỗi, thử lại 2 lần| B
  B -->|vẫn lỗi| D[DLQ trên SQS]
  D --> E[Alarm báo cho bạn]
  E -->|sửa xong, chạy lại| B
```

- **Lambda gọi bất đồng bộ:** đặt DLQ hoặc on-failure destination ở hàm. Destination ghi thêm cả câu lỗi.
- **SQS:** đặt `maxReceiveCount` trên hàng đợi chính, ví dụ 5. Nhận quá 5 lần mà chưa xóa thì message sang DLQ.
- **Visibility timeout** phải dài hơn thời gian xử lý, AWS khuyên gấp 6 lần timeout của hàm.
- Một mẻ có 10 message, hỏng 1 thì mặc định cả 10 quay lại. Bật `ReportBatchItemFailures` để chỉ trả lại cái hỏng.
- Đặt alarm khi DLQ có từ 1 message trở lên. SQS giữ message tối đa 14 ngày.

### Step Functions

Nhiều bước nối nhau thì để Step Functions nhớ hộ đang làm tới đâu. Mỗi bước là một state, việc thử lại và rẽ nhánh khi lỗi viết trong JSON. Nếu để hàm này gọi hàm kia thì hàm đầu ngồi đợi vẫn tính tiền, và hỏng giữa chừng thì không biết đã xong bước nào.

**Standard** chạy được tới một năm, 0,025 USD mỗi 1.000 bước. **Express** tối đa 5 phút, rẻ hơn khi chạy rất nhiều. Chỉ có một, hai bước thì SQS cộng một hàm Lambda là đủ.

## 5. Chọn nơi chạy và tìm lỗi

*Slide trang 24 đến 28*

### Tính tiền cho 3 triệu request mỗi tháng

Mỗi request chạy 100 ms và cần 256 MB RAM. Giá chưa trừ phần miễn phí, chưa tính NAT, log và dữ liệu ra ngoài.

| Cách chạy | Cách tính | USD mỗi tháng |
|---|---|---|
| 2 máy t3.micro + ALB | Tiền máy, ổ đĩa, ALB và IP | 46,5 |
| 2 task Fargate + ALB | 2 × (0,25 × 0,05056 + 0,5 × 0,00553) × 730 = 22,49, ALB và hai IP 25,70 | 48,2 |
| **Lambda + HTTP API** | 75.000 GB-giây 1,25 + phí gọi 0,60 + HTTP API 3,75 | **5,6** |

Lambda tăng tiền theo số request, hai cách kia gần như đứng yên. Hai đường gặp nhau ở khoảng 26 triệu request mỗi tháng, tức chừng 10 request mỗi giây suốt ngày đêm. Request chạy lâu gấp đôi thì mốc này tới sớm hơn.

### Bảng chọn nơi chạy

| Bạn đang có | Nên chọn | Vì sao |
|---|---|---|
| API nhỏ, có giờ không ai gọi | **Lambda** | Không gọi không mất tiền |
| Việc chạy khi có file, có tin, theo giờ | **Lambda** | Sự kiện nối sẵn, có thử lại và DLQ |
| API đã đóng thành image, có khách cả ngày | **ECS Fargate** | Không có cold start, giá đều |
| Việc dài hơn 30 phút, chạy mỗi đêm | **ECS task** | Bật một task, xong thì tắt |
| Phần mềm cũ, cần cài vào máy | **EC2** | Toàn quyền với hệ điều hành |
| Nhiều đội, đã biết Kubernetes | **EKS** | Một nền chung, công cụ phong phú |

shop-api có khách cả ngày và đã là container, nên chạy ECS Fargate. Việc nhập file sản phẩm thì để Lambda. Lab 2 và Lab 3 làm đúng như vậy.

### CloudWatch Logs

```bash
aws logs tail /ecs/shop-api --follow --since 10m
aws logs put-retention-policy \
  --log-group-name /ecs/shop-api --retention-in-days 14
```

- Mặc định log được giữ **mãi mãi**. Đặt hạn ngay lúc tạo.
- Gửi vào tốn 0,70 USD mỗi GB. Một service ghi 10 GB mỗi ngày là 210 USD mỗi tháng.
- Ghi log dạng JSON để lọc theo trường. Đừng ghi mật khẩu, token, số thẻ.

### Lỗi hay gặp

| Bạn thấy | Thường là do | Làm gì |
|---|---|---|
| `CannotPullContainerError` | Sai tag, hoặc không có đường ra ECR | Xem tag có trong kho không, xem đường ra |
| `ResourceInitializationError` | Thiếu quyền, thiếu log group | Đọc hết câu lỗi, nó ghi rõ thiếu gì |
| `Essential container exited` | Ứng dụng tự chết | Đọc log của task, xem exit code |
| `exec format error` | Image ARM chạy trên task x86 | Sửa `cpuArchitecture` hoặc build lại |
| `OutOfMemoryError`, exit 137 | Hết RAM | Tăng memory, tìm chỗ rò rỉ |
| Lambda `Task timed out` | Gọi thứ không trả lời, timeout quá ngắn | Hàm trong VPC có đường ra không? |

Hỏi ECS vì sao task dừng, làm sớm vì ECS chỉ nhớ khoảng một giờ:

```bash
aws ecs describe-tasks --cluster shop --tasks "$TASK" \
  --query 'tasks[0].[stopCode,stoppedReason,containers[0].reason]'
```

## Những điều đáng nhớ

1. **Task definition là bản thiết kế.** Có đánh số, lùi bản là trỏ về số cũ.
2. **Hai role khác nhau.** Execution role để bật task, task role cho code.
3. **Fargate trước, EC2 sau.** EKS khi thật sự cần Kubernetes.
4. **Lambda hợp việc ngắn, thưa.** Đông đều cả ngày thì tính lại tiền.
5. **Sự kiện có thể tới hai lần.** Code phải chịu được, DLQ giữ phần hỏng.
6. **Đặt hạn cho log.** Mặc định CloudWatch giữ mãi và tính tiền mãi.

## Câu hỏi tự kiểm tra

1. Code trong task báo AccessDenied khi đọc S3. Sửa role nào?
2. Tắt tay một task thì chuyện gì xảy ra?
3. Vì sao không nên để API đợi một việc dài hai phút?
4. File tải lên S3 mà hàm lỗi cả ba lần, sự kiện đi đâu?
5. 20 triệu request mỗi tháng, Lambda hay Fargate rẻ hơn?

**Tiếp theo:** làm Lab 2 và Lab 3 trong [Lab & Quiz Bài 03-04](../labs/03-04-aws-storage-serverless-lab-quiz.md), rồi sang Bài 05 về Terraform, viết hạ tầng thành code thay cho gõ từng lệnh.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
