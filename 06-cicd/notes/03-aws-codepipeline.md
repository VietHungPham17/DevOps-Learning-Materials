# Bài 03: CI/CD trên AWS với CodePipeline

> Xem bản trình chiếu có sơ đồ đầy đủ: [03-aws-codepipeline.pdf](../slides/03-aws-codepipeline.pdf) | Thực hành: [Lab & Quiz](../labs/03-04-codepipeline-github-actions-lab-quiz.md) | [Mục lục Module 6](../README.md)

Bộ công cụ CI/CD của AWS đưa một lần `git push` tới bản mới đang chạy trên EC2 hoặc ECS, mà bạn không phải nuôi máy build nào. Đổi lại, bạn ghép vài dịch vụ với nhau và cấp đúng quyền cho từng cái.

## 1. Bốn mảnh ghép

*Slide trang 3 đến 7*

```mermaid
flowchart LR
  A[git push] --> B[Nguồn: GitHub hoặc CodeCommit]
  B --> C[CodeBuild: test, đóng gói]
  C --> D[CodeDeploy hoặc ECS]
  P[CodePipeline] -.điều khiển.-> B & C & D
```

| Mảnh | Việc của nó |
|---|---|
| Nguồn | Giữ code: GitHub, GitLab, Bitbucket, CodeCommit, hoặc S3 và ECR |
| CodeBuild | Thuê một máy tạm, chạy lệnh của bạn, xong thì trả |
| CodeDeploy | Đưa bản mới lên máy theo thứ tự an toàn. Với container, ECS tự làm được |
| CodePipeline | Gọi từng bước, chờ kết quả, đạt mới đi tiếp |

Bốn dịch vụ rời nhau, thay hay bỏ từng cái đều được.

### Pipeline, stage, action

- **Stage** là một chặng. Mọi action trong chặng đạt thì mới qua chặng sau.
- **Action** là một việc cụ thể. Cùng số `RunOrder` thì chạy song song.
- **Execution** là một lần chạy, gắn với đúng một commit.
- Chế độ mặc định là `SUPERSEDED`: bản mới vượt bản cũ đang chờ giữa hai stage. Muốn chạy lần lượt, đặt `ExecutionMode: QUEUED`.

### Nguồn và artifact

Nối với GitHub bằng **CodeConnections** (tên cũ CodeStar Connections): cài một GitHub App và chọn đúng repo. Trạng thái **Available** mới dùng được. Tạo bằng CloudFormation hay Terraform thì kết nối đứng ở Pending cho tới khi có người vào console xác nhận. CodeCommit ngừng nhận khách mới từ 07/2024 và đã mở lại từ 11/2025.

> [!WARNING]
> Đừng dán personal access token của GitHub vào pipeline. Token đó của một người, quyền rộng, và người đó nghỉ việc là pipeline chết.

Mỗi action chạy trên một máy khác nên đồ trao tay qua một bucket S3, luôn được mã hóa bằng KMS. Lỗi **AccessDenied** khi đọc artifact thường do thiếu `s3:GetObject` hoặc `kms:Decrypt`. Chia artifact sang tài khoản khác thì phải dùng khóa KMS của mình.

## 2. CodeBuild

*Slide trang 8 đến 13*

Mỗi lần build là một máy sạch đi qua bốn phase bạn viết: `install`, `pre_build`, `build`, `post_build`. Tiền tính theo phút chạy.

> [!WARNING]
> `build` hỏng thì `post_build` **vẫn chạy**. Nếu lệnh push image nằm ở đó, image lỗi vẫn lên ECR. Đặt `on-failure: ABORT` cho phase `build`.

```yaml
version: 0.2
env:
  shell: bash
phases:
  install:
    runtime-versions: {python: "3.14"}
    commands:
      - python -m pip install -r requirements-dev.txt
  pre_build:
    commands: [ruff check .]
  build:
    on-failure: ABORT
    commands:
      - python -m pytest --junitxml=reports/junit.xml
reports:
  pytest: {files: [junit.xml], base-directory: reports}
artifacts:
  files: [app.py, appspec.yml, "deploy/**/*"]
```

Phiên bản Python nhớ đặt trong ngoặc kép. Chỉ những file khai trong `artifacts` được gửi sang stage sau.

### Biến môi trường và mật khẩu

| Để ở đâu | Dùng cho |
|---|---|
| `env.variables` | Cấu hình thường. Hiện nguyên chữ, đừng để mật khẩu |
| `env.parameter-store` | Cấu hình theo môi trường, chọn SecureString để mã hóa |
| `env.secrets-manager` | Mật khẩu cần tự xoay vòng, tính tiền theo secret |
| `env.exported-variables` | Đưa giá trị sang stage sau |

`CODEBUILD_RESOLVED_SOURCE_VERSION` là mã commit, `CODEBUILD_BUILD_SUCCEEDING` cho biết tới giờ có phase hỏng chưa. Log chỉ che đúng chuỗi gốc: mã hóa Base64 rồi in ra là lộ.

### Cache, report, image

Khai `cache` trong buildspec chưa đủ, phải bật cả ở cấu hình project. Cache local chỉ là may rủi. Report JUnit XML được nộp cả khi test hỏng.

Build image cần bật **Privileged mode**. Đặt tag theo mã commit, bật tag immutability ở repo ECR, và đừng deploy bằng tag `latest`. Với ECS, ghi thêm file `imagedefinitions.json`.

## 3. CodeDeploy và ECS

*Slide trang 14 đến 19*

Trên EC2, **agent** trên máy tự hỏi CodeDeploy có việc không rồi tải gói từ S3 bằng role của máy, nên không cần mở port 22. Agent bản 2 (từ 07/2026) chạy độc lập, không cần cài Ruby.

```yaml
version: 0.0
os: linux
files:
  - source: app.py
    destination: /opt/shop-api
file_exists_behavior: OVERWRITE
hooks:
  ApplicationStart:
    - location: deploy/khoi-dong.sh
      timeout: 60
  ValidateService:
    - location: deploy/kiem-tra.sh
```

Thứ tự hook hay dùng: `ApplicationStop`, `BeforeInstall`, `AfterInstall`, `ApplicationStart`, `ValidateService`. Lần deploy đầu không chạy `ApplicationStop`. Từ lần sau, hook này dùng script của **bản cũ**. Thiếu `ValidateService` thì ứng dụng chết ngay sau khi bật vẫn được tính là thành công.

| Cấu hình EC2 | Mỗi lượt thay |
|---|---|
| `CodeDeployDefault.OneAtATime` | Từng máy, an toàn nhất |
| `CodeDeployDefault.HalfAtATime` | Tối đa một nửa |
| `CodeDeployDefault.AllAtOnce` | Tất cả, chỉ cho môi trường thử |

In-place thay ngay trên máy đang chạy. Blue/green dựng bộ mới rồi chuyển khách, quay lại nhanh nhưng tốn gấp đôi máy trong lúc đổi. Cả hai đều có lúc hai bản dùng chung database, nên thêm cột trước, xóa cột cũ ở bản sau.

### ECS

Action deploy ECS đọc `imagedefinitions.json`, chép task definition mà service đang chạy và chỉ đổi image. `name` phải là **tên container** trong task definition. Service rolling nên bật deployment circuit breaker kèm rollback. ECS tự làm được blue/green (từ 07/2025), canary và linear (từ 10/2025). Đường qua CodeDeploy vẫn chạy cho hệ thống đã dựng sẵn.

## 4. Pipeline V2

*Slide trang 20 đến 23*

Pipeline mới nên chọn loại V2: có lọc trigger theo nhánh, tag, đường dẫn, biến cấp pipeline và rollback stage. Các bộ lọc trong `Push` nối nhau bằng "hoặc". Bộ lọc `PullRequest` chỉ nên dùng cho pipeline test, đừng gắn vào pipeline có stage deploy.

**Phê duyệt thủ công** dừng pipeline tối đa 7 ngày. Quyền bấm nút là `codepipeline:PutApprovalResult`. Đưa vào lời nhắn mã commit, link staging và kết quả test để người duyệt biết mình duyệt gì.

| Lớp rollback | Khi nào kích hoạt |
|---|---|
| CodeDeploy | Hook hỏng, hoặc alarm CloudWatch |
| ECS | Task không khỏe, hoặc alarm trong bake time |
| Stage V2 | `OnFailure: ROLLBACK`, hoặc bấm tay |

Rollback chỉ đưa **code** về. Cột đã xóa và dữ liệu ghi sai vẫn vậy.

## 5. Vận hành an toàn

*Slide trang 24 đến 29*

Mỗi mảnh một role, mỗi role chỉ đủ việc. Role của CodeBuild nguy hiểm nhất, vì ai sửa được `buildspec.yml` là chạy được lệnh bằng role đó. Trust policy nên có điều kiện `aws:SourceAccount`. Cho CODEOWNERS canh `buildspec.yml`, `appspec.yml` và thư mục `deploy`.

> [!TIP]
> Dùng EventBridge gửi sự kiện `FAILED` sang SNS. Chỉ báo khi hỏng và khi cần duyệt. Đặt hạn giữ log, vì mặc định CloudWatch giữ mãi.

| Dịch vụ | Giá tháng 12/2026 | Miễn phí mỗi tháng |
|---|---|---|
| CodePipeline V2 | 0,002 USD mỗi phút action | 100 phút |
| CodeBuild | 0,005 USD mỗi phút, máy small Linux | 100 phút |
| CodeDeploy lên EC2, ECS, Lambda | Không tính tiền | Luôn miễn phí |

Pipeline rẻ, thứ nó tạo ra mới đắt: máy chủ, load balancer, image cũ trong ECR, artifact cũ trong S3.

| Bạn thấy | Thường là do |
|---|---|
| `Cannot have more than 0 builds in queue` | Tài khoản mới chưa có hạn mức |
| `YAML_FILE_ERROR` | Sai thụt lề, hoặc buildspec không ở gốc repo |
| `Cannot connect to the Docker daemon` | Chưa bật Privileged mode |
| Hỏng ở `ValidateService` | Ứng dụng không lên, đọc log hook |

Chọn bộ của AWS khi mọi thứ đã ở AWS và cần quyền chặt bằng IAM. Code ở GitHub và muốn bắt đầu nhanh thì GitHub Actions. Cách phối hay gặp là Actions test và build, rồi mượn role AWS qua OIDC để đẩy image và gọi deploy. Nhóm chỉ có một API nhỏ thì đừng dựng cả bốn dịch vụ.

## Những điều đáng nhớ

1. **Mỗi dịch vụ một việc.** Đồ trao tay qua S3.
2. **Hai file trong repo quyết định.** `buildspec.yml` lúc build, `appspec.yml` lúc deploy.
3. **Luôn tự kiểm tra sau deploy.** Không có ValidateService hay health check thì không có rollback.
4. **Quyền hẹp ngay từ đầu.** Bốn role riêng.

## Câu hỏi tự kiểm tra

1. Test hỏng mà image vẫn lên ECR là vì sao?
2. Vì sao CodeDeploy không cần port 22?
3. Rollback không cứu được những gì?

**Tiếp theo:** [Bài 04: GitHub Actions](04-github-actions.md), rồi làm Lab 3 trong [Lab & Quiz](../labs/03-04-codepipeline-github-actions-lab-quiz.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
