# Bài 03: Làm việc nhóm với Git

> Xem bản trình chiếu có sơ đồ đầy đủ: [03-git-team-workflows.pdf](../slides/03-git-team-workflows.pdf) | Thực hành: [Lab & Quiz](../labs/01-03-git-lab-quiz.md) | [Mục lục Module 5](../README.md)

Lệnh Git thì ai cũng gõ giống nhau. Nhóm làm nhanh hay chậm nằm ở thỏa thuận quanh các lệnh đó: chia nhánh thế nào, review ra sao, và luật nào để máy canh thay cho lời nhắc miệng.

## 1. Chọn cách chia nhánh

*Slide trang 3 đến 9*

### GitHub Flow: một main, mỗi việc một nhánh ngắn

```mermaid
gitGraph
  commit id: "v1"
  branch feat/tim-kiem
  commit id: "code"
  commit id: "sửa theo review"
  checkout main
  merge feat/tim-kiem id: "PR + CI xanh"
  commit id: "deploy"
```

1. Từ main mới nhất, tạo nhánh cho đúng một việc.
2. Commit, push, mở Pull Request sớm. Chưa xong thì để dạng **Draft**.
3. CI chạy, đồng nghiệp review, bạn sửa.
4. Merge vào main, deploy, xóa nhánh.

```bash
git switch main && git pull
git switch -c feat/tim-kiem
```

Sau khi commit thì đẩy nhánh lên rồi mở Pull Request trên trang GitHub:

```bash
git push -u origin feat/tim-kiem
```

Điều kiện để kiểu này chạy tốt: main luôn deploy được, và có CI kiểm tra thay cho lời hứa.

### Git Flow: nhiều nhánh, dành cho sản phẩm ra bản theo đợt

| Nhánh | Sống bao lâu | Để làm gì |
|---|---|---|
| `main` | Mãi mãi | Chỉ chứa bản đã phát hành, có tag |
| `develop` | Mãi mãi | Gom tính năng cho bản sau |
| `feature/...` | Vài ngày tới vài tuần | Một tính năng, rẽ từ develop |
| `release/...` | Vài ngày | Chốt bản, chỉ sửa lỗi |
| `hotfix/...` | Vài giờ | Vá khẩn cấp, rẽ từ main |

Được: trong lúc chốt bản 1.1, nhóm vẫn làm tiếp tính năng cho bản sau. Phải trả: hotfix và release đều phải gộp về **cả hai** nhánh main và develop. Quên một bên là lỗi cũ sống lại.

> [!NOTE]
> Chính tác giả Git Flow đã ghi thêm vào bài viết gốc năm 2020: nhóm phát hành liên tục nên chọn cách đơn giản hơn như GitHub Flow. Git Flow vẫn hợp với phần mềm có số phiên bản rõ ràng, hoặc phải nuôi nhiều bản cùng lúc.

### Trunk-Based: ai cũng gộp vào main mỗi ngày

Khác GitHub Flow ở **nhịp**: nhánh tính bằng giờ, nhiều nhất một hai ngày.

| Cần có trước | Đổi lại được gì |
|---|---|
| Test tự động đủ tin, chạy trong vài phút | Xung đột nhỏ, vì không ai lệch xa main |
| CI đỏ thì cả nhóm dừng lại sửa ngay | Lỗi xuất hiện là biết ngay do thay đổi nào |
| Feature flag để giấu phần chưa xong | Review nhanh, vì mỗi lần chỉ vài chục dòng |

Test còn mỏng mà đã gộp mỗi ngày thì chỉ là đẩy lỗi ra khách nhanh hơn. Hãy bắt đầu từ GitHub Flow rồi rút ngắn nhánh dần.

### Feature flag: đưa code lên trước, bật cho khách sau

```python
import os
CO_TIM_KIEM = os.getenv("FLAG_TIM_KIEM") == "on"

def tim(tu_khoa):
    if CO_TIM_KIEM:
        return tim_kieu_moi(tu_khoa)
    return tim_kieu_cu(tu_khoa)
```

Code đã lên production nhưng khách chưa thấy gì, cho tới khi bạn bật cờ. Biến môi trường là cách đơn giản nhất, nhưng đổi phải khởi động lại app. Muốn bật theo phần trăm khách hoặc tắt trong vài giây thì cần dịch vụ quản lý flag riêng.

> [!WARNING]
> Flag là nợ. Bật cho tất cả xong thì mở ngay một PR xóa flag và code cũ. Để quên vài chục cái, không ai dám chắc tổ hợp nào đang chạy.

### Chọn theo cách sản phẩm tới tay khách

| Sản phẩm của bạn | Nên bắt đầu với | Vì sao |
|---|---|---|
| Web, API do chính bạn vận hành, chỉ có một bản đang chạy | GitHub Flow | Sửa xong là deploy, không cần nhánh develop |
| Như trên, nhóm đông, test tốt, deploy nhiều lần mỗi ngày | Trunk-Based | Gộp liên tục để không ai lệch xa |
| App cài trên máy khách, thư viện, firmware, có nhiều bản cần vá | Trunk-Based kèm nhánh release, hoặc Git Flow | Phải vá được bản cũ mà không kéo theo tính năng mới |
| Dự án một người, bài tập | Commit thẳng main | Thêm quy trình chỉ thêm việc |

Cẩn thận kiểu **mỗi môi trường một nhánh** (dev, uat, prod) rồi gộp dần lên. Mỗi lần gộp là một bản build khác, nên thứ chạy ở prod chưa chắc là thứ đã test. Tốt hơn: build một lần từ main, rồi đưa đúng bản đó qua từng môi trường.

### Hotfix: gấp vẫn đi qua cửa

- **Đang cháy thì dập lửa trước.** Quay lại bản trước, hoặc tắt feature flag. Khách dùng được rồi mới ngồi sửa.
- **Deploy thẳng từ main:** một PR nhỏ như mọi PR khác, chỉ được ưu tiên.
- **Còn nuôi bản cũ cho khách:** sửa ở main trước, cherry-pick sang nhánh release, rồi tag bản vá. Làm vậy bản sau không bị lỗi lại.
- Đừng sửa thẳng trên server. Lần deploy sau, code trong Git sẽ ghi đè bản vá của bạn.

## 2. Pull Request

*Slide trang 10 đến 16*

GitLab gọi là Merge Request. Tên khác, cách làm như nhau. Thứ tự nên là máy trước, người sau: lỗi cú pháp, test hỏng, sai định dạng để CI bắt, còn người review dành thời gian cho thiết kế và cách hiểu bài toán.

### PR nhỏ, mô tả tốt

Không có con số chuẩn, nhưng quá vài trăm dòng thì người đọc bắt đầu lướt. Việc lớn thì cắt thành nhiều PR, mỗi cái gộp được ngay: thêm bảng trước, rồi API sau cờ tắt, rồi giao diện, cuối cùng mới bật cờ.

File `.github/pull_request_template.md` tự điền sẵn khi mở PR:

```markdown
## Đổi gì, vì sao
<!-- Vấn đề là gì? Closes #123 -->

## Cách kiểm tra
<!-- Lệnh đã chạy, ảnh chụp trước và sau -->

## Rủi ro và cách quay lại
<!-- Có đổi database không? Có cờ tắt không? -->
```

Viết `Closes #123` thì gộp xong issue tự đóng. Đổi tên hay định dạng hàng loạt thì tách PR riêng, đừng trộn với đổi logic.

### Review để code tốt hơn, không phải để thắng

| Thay vì viết | Hãy viết |
|---|---|
| Sai rồi. | Đơn 0 đồng sẽ chia cho 0 ở dòng 42. Thêm kiểm tra trước nhé? |
| Sao lại viết thế này? | Mình chưa hiểu vì sao gọi API hai lần. Có lý do gì không? |
| Đổi tên biến đi. | Góp ý nhỏ, không bắt buộc: đặt là tong_tien dễ đọc hơn. |
| LGTM (sau 10 giây) | Đã chạy thử với đơn 3 món, ra đúng 325000. Duyệt. |

Nên soi theo thứ tự: đúng bài toán chưa, có lỗ hổng bảo mật không, hỏng thì quay lại thế nào, có test không. Tranh luận quá ba lượt thì gọi nhau năm phút, rồi ghi kết luận vào PR.

> [!TIP]
> Trả lời PR trong ngày làm việc. PR nằm ba ngày thì xung đột, và người viết đã sang việc khác.

### Ba nút merge để lại ba kiểu lịch sử

| Nút trên GitHub | Để lại gì trên main | Hợp khi | Lưu ý |
|---|---|---|---|
| Create a merge commit | Đủ commit của nhánh, thêm một điểm gộp | Từng commit đều có nghĩa | Gỡ bằng `git revert -m 1` |
| Squash and merge | Một commit mang tên PR | Nhánh nhiều commit nháp. **Dễ dùng nhất** | Tiêu đề PR thành lời nhắn, nên đặt cho tốt |
| Rebase and merge | Từng commit, mã mới, không điểm gộp | Muốn lịch sử thẳng, commit đã dọn | GitHub luôn tạo mã commit mới |

Sau squash hoặc rebase, `git branch -d` có thể báo nhánh chưa gộp, vì mã commit đã khác. Chắc chắn PR đã merge thì xóa bằng `-D`. Đừng làm tiếp trên nhánh cũ đó.

### Ruleset: để máy canh cửa

1. Trong repo: **Settings**, **Rules**, **Rulesets**, **New branch ruleset**.
2. Enforcement status: **Active**. Để Disabled là chưa có tác dụng.
3. Target: **Include default branch**.
4. Bật trước: *Require a pull request before merging* và *Require status checks to pass*. *Block force pushes* và *Restrict deletions* đã có sẵn khi tạo.

Ruleset là cách mới, xếp chồng được nhiều bộ và ai đọc được repo cũng xem được luật. Branch protection rules kiểu cũ vẫn chạy. Gói miễn phí chỉ dùng được với repo **public**, repo private cần gói trả phí.

### CODEOWNERS tự gọi đúng người

File `.github/CODEOWNERS`, tên tổ chức và tài khoản chỉ là ví dụ:

```text
# mặc định: cả nhóm backend
*                   @vi-du-org/backend

# hạ tầng cần người vận hành xem
/terraform/         @vi-du-org/platform
/.github/workflows/ @vi-du-org/platform

# phần tiền bạc: hai người có tên
/src/thanh_toan/    @an-vidu @binh-vidu

# chính file này cũng cần canh
/.github/CODEOWNERS @vi-du-org/platform
```

- Dòng **khớp sau cùng** thắng. Luật chung để trên, luật riêng để dưới.
- Người hoặc nhóm được nêu phải có quyền ghi vào repo, nếu không GitHub bỏ qua.
- Chỉ có file này thì GitHub mới dừng ở mức **mời** review. Muốn bắt buộc, bật thêm *Require review from Code Owners* trong ruleset.

## 3. Commit và phiên bản có quy ước

*Slide trang 17 đến 20*

### Conventional Commits

Mẫu là `loại(phạm vi)!: mô tả ngắn`. Phạm vi và dấu `!` là tùy chọn.

```text
feat(cart): lưu giỏ hàng khi đăng xuất
fix(order): làm tròn tiền sau giảm giá
docs: thêm hướng dẫn chạy thử
feat(api)!: đổi /items thành /products

BREAKING CHANGE: client cũ gọi /items sẽ nhận 404.
```

| Loại | Dùng khi |
|---|---|
| `feat` | Thêm tính năng cho người dùng |
| `fix` | Sửa lỗi người dùng gặp phải |
| `docs`, `test` | Chỉ sửa tài liệu, chỉ sửa test |
| `refactor` | Sửa cấu trúc, hành vi giữ nguyên |
| `ci`, `build` | Đổi pipeline, cách đóng gói |
| `chore` | Việc vặt còn lại |

Dấu `!` hoặc dòng `BREAKING CHANGE` báo rằng client cũ sẽ hỏng. Nhóm dùng squash thì chỉ cần **tiêu đề PR** đúng mẫu là đủ.

### Ba con số của phiên bản

Với `v2.4.1`: **2** là MAJOR, **4** là MINOR, **1** là PATCH.

| Từ bản v1.2.0 tới giờ có | Bản tiếp theo |
|---|---|
| Chỉ có các commit `fix` | v1.2.1 |
| Có ít nhất một `feat`, không phá gì | v1.3.0 |
| Có một commit mang dấu `!` hoặc BREAKING CHANGE | v2.0.0 |

Tăng số nào thì các số bên phải về 0. Bản 0.x nghĩa là chưa hứa gì, mọi thứ có thể đổi.

### Changelog gần như tự viết

```bash
git log v1.2.0..HEAD --grep='^feat' --format='- %s (%h)'
```

```text
- feat(api)!: đổi /items thành /products (80a1dbd)
- feat(cart): lưu giỏ hàng khi đăng xuất (24a9c06)
```

Các công cụ như release-please và semantic-release đọc commit, tính số phiên bản, tạo tag và ghi changelog. Chúng chạy trong pipeline, thứ bạn học ở Module 6. Nhưng hãy viết changelog cho **người dùng**: danh sách commit chỉ là nguyên liệu, và phá tương thích phải kèm cách chuyển đổi.

## 4. Khi nhóm và repo lớn dần

*Slide trang 21 đến 25*

### Fork: góp code vào repo bạn không có quyền ghi

Bấm **Fork** trên GitHub, rồi clone bản fork và thêm repo gốc làm remote thứ hai:

```bash
git clone git@github.com:TEN-CUA-BAN/du-an.git
cd du-an
git remote add upstream https://github.com/CHU-DU-AN/du-an.git
```

Mỗi lần bắt đầu việc mới, rẽ nhánh từ bản mới nhất của repo gốc:

```bash
git fetch upstream
git switch -c fix/loi-chinh-ta upstream/main
```

Commit xong, chạy `git push -u origin fix/loi-chinh-ta` rồi mở Pull Request sang repo gốc. Trước khi viết code cho dự án lạ, hãy đọc `CONTRIBUTING.md`, tìm issue có nhãn **good first issue**, và hỏi trong issue xem có ai làm chưa.

### Monorepo hay nhiều repo

| | Monorepo: chung một repo | Multi-repo: mỗi service một repo |
|---|---|---|
| Sửa xuyên nhiều service | Một PR là xong, cùng lúc | Nhiều PR, phải canh thứ tự |
| Phân quyền | Ai cũng đọc được hết, chia bằng CODEOWNERS | Rõ ràng theo từng repo |
| CI | Phải chỉ build phần bị ảnh hưởng | Đơn giản, repo nào chạy repo đó |

Xem nhánh này đụng tới file nào để biết cần build gì:

```bash
git diff --name-only origin/main...HEAD
```

Nx, Bazel, Turborepo tự tính phần bị ảnh hưởng, kể cả khi bạn sửa một thư viện dùng chung. Repo quá to thì clone bằng `--filter=blob:none --sparse`, rồi `git sparse-checkout set services/shop-api` để chỉ lấy thư mục cần.

### Git hook và quét secret

Hook là script Git tự gọi ở các mốc: trước commit, khi ghi lời nhắn, trước push. Thoát mã khác 0 là dừng.

| Lớp | Chặn lúc nào | Điểm yếu |
|---|---|---|
| Hook pre-commit trên máy bạn | Trước khi thành commit | Bỏ qua được bằng `--no-verify` |
| GitHub push protection | Lúc push | Chỉ biết các mẫu key phổ biến |
| Quét trong CI | Khi mở PR | Lúc này key đã lên GitHub |

File `.githooks/pre-commit`, cần cài công cụ `gitleaks` trước:

```bash
#!/usr/bin/env bash
# Chặn commit nếu trong staging có thứ giống secret
gitleaks git --pre-commit --staged --redact --verbose
```

File `.githooks/commit-msg`, chặn tiêu đề sai mẫu Conventional Commits:

```bash
#!/usr/bin/env bash
# Chặn commit có tiêu đề không theo Conventional Commits
mau='^(feat|fix|docs|refactor|perf|test|build|ci|chore|revert)(\([a-z0-9-]+\))?!?: .+'
tieu_de=$(head -n 1 "$1")
case "$tieu_de" in Merge\ *|Revert\ *|fixup!*|squash!*) exit 0 ;; esac
if ! grep -qE "$mau" <<<"$tieu_de"; then
  echo "Sai mẫu: $tieu_de"
  echo "Ví dụ đúng: fix(order): làm tròn tiền"
  exit 1
fi
```

Hook không tự theo clone, để tránh chạy code lạ. Mỗi người bật một lần sau khi clone:

```bash
chmod +x .githooks/pre-commit .githooks/commit-msg
git config core.hooksPath .githooks
```

> [!NOTE]
> Push protection bật sẵn cho tài khoản cá nhân khi push lên repo public. Repo private cần bật riêng và cần gói có Secret Protection. Hook giúp bạn, CI mới là chốt chặn.

### Ký commit

Tên và email trong Git chỉ là chữ tự khai, ai cũng giả được bằng tùy chọn `--author`. Chữ ký thì phải có khóa bí mật mới tạo được. Dùng luôn SSH key đang có:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

Rồi vào GitHub, Settings, SSH and GPG keys, thêm lại key đó với Key type là **Signing Key**. Commit mới sẽ có nhãn **Verified**.

Chữ ký chứng minh commit do khóa đó tạo ra, không chứng minh code tốt. Chỉ bật *Require signed commits* trong ruleset khi cả nhóm đã cài xong.

## Những điều đáng nhớ

1. **Nhánh ngắn thắng nhánh dài.** Bắt đầu bằng GitHub Flow, rút ngắn dần.
2. **PR nhỏ, nói rõ vì sao.** Máy bắt lỗi vặt, người đọc ý tưởng.
3. **Luật để máy giữ.** Ruleset, CODEOWNERS, CI. Đừng trông vào trí nhớ.
4. **Quy ước giúp tự động hóa.** Commit đúng mẫu ra phiên bản và changelog.

## Câu hỏi tự kiểm tra

1. Nhóm bạn có một API tự vận hành, nên chọn cách chia nhánh nào?
2. Vì sao có CODEOWNERS rồi vẫn cần ruleset?
3. Từ v1.4.2 có thêm một `feat` và hai `fix`, bản tiếp theo là số nào?

**Tiếp theo:** làm Lab 3 và quiz trong [Lab & Quiz](../labs/01-03-git-lab-quiz.md). Xong thì sang Module 6 để cho máy tự build, test và deploy.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
