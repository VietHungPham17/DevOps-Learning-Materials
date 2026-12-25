# Bài 04: GitHub Actions

> Xem bản trình chiếu có sơ đồ đầy đủ: [04-github-actions.pdf](../slides/04-github-actions.pdf) | Thực hành: [Lab & Quiz](../labs/03-04-codepipeline-github-actions-lab-quiz.md) | [Mục lục Module 6](../README.md)

Pipeline nằm ngay cạnh code: một file YAML, một lần push, và máy tự test giúp bạn. Bạn cần biết Git và Pull Request ở mức Module 5. Ví dụ vẫn là `shop-api`.

## 1. Đọc hiểu một workflow

*Slide trang 3 đến 8*

| Từ | Nghĩa |
|---|---|
| Workflow | Một file YAML trong `.github/workflows/` |
| Event | Chuyện làm workflow chạy: push, mở PR, bấm nút |
| Job | Một nhóm step chạy trên cùng một máy. Các job chạy song song |
| Step | Một lệnh (`run`) hoặc một action (`uses`) |
| Runner | Máy chạy job, mới tinh cho mỗi job |
| Action | Step do người khác viết sẵn |

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.14"
      - run: pip install -r requirements-dev.txt
      - run: python -m pytest
```

Thiếu `actions/checkout` là lỗi đầu tiên của hầu hết mọi người: runner chưa có dòng code nào của bạn. Với Pull Request, runner lấy bản đã merge thử vào nhánh đích. Tích xanh chỉ để nhìn cho tới khi ruleset bắt buộc check đó.

| Sự kiện | Để ý |
|---|---|
| `pull_request` | PR từ fork: token chỉ đọc, không có secret |
| `push` | Nhớ lọc `branches`, kẻo mỗi PR chạy hai lần |
| `workflow_dispatch` | File phải có trên nhánh mặc định mới thấy nút |
| `schedule` | Có thể trễ. Repo public im ắng 60 ngày thì lịch bị tắt |

Check bắt buộc thì đừng lọc bằng `paths`: workflow không chạy, check đứng chờ mãi.

> [!WARNING]
> `pull_request_target` chạy với quyền của repo gốc. Checkout code của PR rồi chạy nó là trao token và secret cho người lạ. Từ 02/12/2026, repo public chặn sẵn sự kiện này, muốn dùng phải tự mở.

## 2. Điều khiển luồng chạy

*Slide trang 9 đến 14*

```mermaid
flowchart LR
  T1[test 3.13] --> I[image]
  T2[test 3.14] --> I
  L[lint] --> I
  I --> P[publish, chỉ trên main]
```

Job chạy song song trừ khi có `needs`. `matrix` nhân một job thành nhiều bản, `fail-fast: false` để các bản còn lại vẫn chạy hết.

| Viết | Chạy khi |
|---|---|
| (không viết) | Mọi step trước đạt |
| `if: failure()` | Có step hỏng |
| `if: ${{ !cancelled() }}` | Đạt hay hỏng đều chạy, bị hủy thì thôi |
| `if: github.ref == 'refs/heads/main'` | Đang ở main. So với chữ `main` là luôn sai |

Mỗi `run` là một shell mới, nên `export` không sống sang step sau. Ghi vào `GITHUB_ENV` cho step sau trong cùng job, `GITHUB_OUTPUT` cộng `outputs` để sang job khác.

**Cache** để đỡ tải lại (mất cũng không sao). **Artifact** để đưa file từ job này sang job khác. Đừng bỏ file `.env` hay khóa vào đó.

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

Test thì hủy bản cũ. Deploy thì xếp hàng (`cancel-in-progress: false`), vì cắt ngang để lại trạng thái nửa vời.

## 3. Bí mật và quyền

*Slide trang 15 đến 21*

Secret của **environment** chỉ mở cho job khai `environment` và đã qua luật (người duyệt, nhánh). Gói Free chỉ có tính năng này ở repo public. Log che đúng chuỗi gốc, nên cắt hay mã hóa rồi in ra vẫn lộ.

`GITHUB_TOKEN` được tạo riêng cho mỗi job. Khai `permissions: contents: read` ở đầu file, job nào cần thêm thì khai tại job đó. Khai một quyền là các quyền khác thành `none`.

### Ghim action theo SHA

Tag dời được, SHA thì không. Ghi phiên bản trong chú thích để Dependabot đọc được. Từ 10/2026 còn có lockfile `actions.lock` tạo bằng `gh actions-lock`. Tháng 03/2025, action `tj-actions/changed-files` bị chiếm và các tag bị dời sang commit in secret ra log.

### Chèn lệnh

```yaml
# Sai: chữ của người lạ được ghép vào script trước khi bash đọc
- run: echo "${{ github.event.pull_request.title }}"

# Đúng: đi qua biến môi trường, bash chỉ coi là dữ liệu
- env:
    TIEU_DE: ${{ github.event.pull_request.title }}
  run: echo "$TIEU_DE"
```

Tiêu đề, nội dung PR, bình luận, tên nhánh, lời nhắn commit đều do người ngoài viết được.

### OIDC thay cho access key

```mermaid
sequenceDiagram
  Job->>GitHub OIDC: xin token cho job này
  GitHub OIDC-->>Job: token đã ký
  Job->>AWS STS: đưa token, xin mượn role
  AWS STS-->>Job: khóa tạm
```

Trust policy phải ràng cả `aud` và `sub` bằng `StringEquals`. Với repo tạo sau 15/07/2026 (hoặc vừa đổi tên, đổi chủ), `sub` có thêm ID: `repo:an@1234567/shop-api@987654321:environment:production`. Đừng viết `repo:*`.

## 4. Image, runner và lúc hỏng

*Slide trang 22 đến 29*

Đẩy image lên GHCR bằng chính `GITHUB_TOKEN` với `packages: write`. Tên image phải là chữ thường. Package mới mặc định private. Build một lần, chạy thử `/health`, rồi đẩy đúng file đó.

**Composite action** gói vài step, chạy trên máy của job gọi. **Reusable workflow** gói cả job, tự khai runner. Đừng gắn **runner tự dựng** vào repo public: ai mở được PR là có cơ hội chạy lệnh trong mạng của bạn.

| Khoản | Repo public | Repo private, gói Free |
|---|---|---|
| Runner chuẩn | Miễn phí | 2.000 phút Linux mỗi tháng |
| Cache | 10 GB mỗi repo | 10 GB mỗi repo |
| Một job | Tối đa 6 giờ | Tối đa 6 giờ |

Workflow đỏ thì mở step đỏ đầu tiên và đọc dòng lỗi đầu tiên. So phiên bản với máy mình. Bật debug logging, rồi chạy lại đúng job hỏng.

| Bạn thấy | Thường là do |
|---|---|
| Workflow không hiện | Sai thư mục, sai thụt lề, `on:` không khớp |
| `Resource not accessible by integration` | Thiếu dòng trong `permissions` |
| Không thấy `requirements-dev.txt` | Quên checkout |
| Job bị skip không báo lỗi | `if` sai, hoặc job nó chờ bị skip |

> [!NOTE]
> Workflow đầy đủ để chép nằm trong [Lab & Quiz](../labs/03-04-codepipeline-github-actions-lab-quiz.md): bản chạy được ở Lab 1, phần siết chặt ở Lab 2.

## Những điều đáng nhớ

1. **Runner là máy trống.** Muốn có file thì checkout hoặc tải artifact.
2. **Quyền khai từ hẹp tới rộng.** `contents: read` ở trên cùng.
3. **Không tin chữ của người lạ.** Luôn đi qua biến môi trường.
4. **Không cất khóa dài hạn.** `GITHUB_TOKEN` cho GHCR, OIDC cho AWS.

## Câu hỏi tự kiểm tra

1. Vì sao `export` ở step này, step sau không thấy?
2. `pull_request` và `pull_request_target` khác nhau ở đâu?
3. Trust policy cần ràng những claim nào?

**Tiếp theo:** làm Lab 1 và Lab 2 trong [Lab & Quiz](../labs/03-04-codepipeline-github-actions-lab-quiz.md). Bài 05 của module nói về pipeline nâng cao và DevSecOps.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
