# Bài 01: Git căn bản

> Xem bản trình chiếu có sơ đồ đầy đủ: [01-git-fundamentals.pdf](../slides/01-git-fundamentals.pdf) | Thực hành: [Lab & Quiz](../labs/01-03-git-lab-quiz.md) | [Mục lục Module 5](../README.md)

Hiểu Git thật sự lưu gì, rồi tự tay tạo commit gọn gàng, đọc lại lịch sử và đẩy code lên GitHub. Ví dụ xuyên suốt là `shop-api`, một API bán hàng nhỏ do An và Bình cùng viết.

## 1. Git lưu gì

*Slide trang 3 đến 8*

### Vì sao chép thư mục là không đủ

Ai cũng từng có các thư mục `web-ban-cuoi`, `web-ban-cuoi-2`, `web-ban-cuoi-sua-lai`. Cách đó không trả lời được bốn câu: ai sửa, sửa lúc nào, sửa chỗ nào, và vì sao.

**Git là hệ thống quản lý phiên bản.** Nó ghi lại từng lần thay đổi của cả thư mục, kèm người sửa, thời điểm và lý do. Không riêng gì code ứng dụng: file Terraform, manifest Kubernetes và pipeline CI/CD ở các module sau đều nằm trong Git.

> [!NOTE]
> **Git không phải GitHub.** Git là công cụ chạy trên máy bạn. GitHub, GitLab, Bitbucket là nơi đặt bản chung để cả nhóm trao đổi, kèm Pull Request và CI/CD.

### Tập trung và phân tán

SVN và các công cụ đời trước giữ lịch sử trên một máy chủ. Với Git, mỗi bản clone có đủ lịch sử.

| Khi bạn... | Tập trung (SVN) | Phân tán (Git) |
|---|---|---|
| Commit lúc đang trên máy bay | Không được, cần nối tới máy chủ | Được, commit nằm trên máy bạn |
| Mất máy chủ | Không ai xem được lịch sử | Lấy lại từ bản của bất kỳ ai |

Git hợp với file chữ. Video, file thiết kế nặng thì không: GitHub chặn file trên 100 MB, loại này nên dùng Git LFS hoặc kho lưu trữ riêng.

### Mỗi commit là ảnh chụp của cả dự án

Git không lưu “phần khác nhau” giữa hai lần. Mỗi commit trỏ tới trạng thái đầy đủ của mọi file. File nào không đổi thì commit mới trỏ lại đúng nội dung cũ, nên không tốn thêm chỗ. Phần khác nhau bạn thấy trong `git diff` là do Git tính ra lúc bạn hỏi.

Bên trong thư mục `.git` chủ yếu có ba loại object. **Blob** là nội dung một file, không kèm tên. **Tree** là danh sách tên file và mã blob của một thư mục. **Commit** trỏ tới một tree và commit cha, kèm tác giả và lời nhắn.

```mermaid
flowchart LR
  C2[commit 6c80ab1] -->|cha| C1[commit e795b2a]
  C2 --> T[tree]
  T --> A[blob: app.py]
  T --> R[blob: README.md]
```

Tự xem trong một repo bất kỳ đã có commit:

```bash
git cat-file -p HEAD
git ls-tree HEAD
```

### Hash: đổi một chữ là đổi mã

Tên của mỗi object là mã hash tính từ chính nội dung nó. Git mặc định dùng SHA-1, dài 40 ký tự, thường chỉ hiện 7 ký tự đầu như `6c80ab1`.

Commit chứa mã của commit cha. Vì vậy không thể “sửa” một commit cũ: đổi nó là mọi commit phía sau đều có mã mới. Bài 02 dùng ý này để giải thích rebase và amend.

> [!WARNING]
> Hash giúp phát hiện nội dung bị đổi, **không phải** mã hóa. Ai đọc được repo là đọc được mọi thứ bên trong, kể cả mật khẩu lỡ commit.

## 2. Cài đặt và ba vùng làm việc

*Slide trang 9 đến 13*

### Cài Git, rồi cho nó biết bạn là ai

| Hệ điều hành | Lệnh cài | Ghi chú |
|---|---|---|
| Ubuntu, Debian | `sudo apt install git` | Bản trong LTS hơi cũ nhưng đủ dùng cho cả khóa |
| Rocky Linux, AlmaLinux | `sudo dnf install git` | Bản minimal chưa có sẵn Git |
| macOS | `brew install git` | Hoặc `xcode-select --install` |
| Windows | `winget install --id Git.Git -e` | Có kèm Git Bash để gõ lệnh như trên Linux |

Phần dưới chỉ cần làm một lần trên mỗi máy. Tên và email đi theo **mọi commit**, ai xem repo cũng thấy.

```bash
git config --global user.name "An"
git config --global user.email "an@example.com"
git config --global init.defaultBranch main
git config --global core.editor nano
git config --list --show-origin
```

Dòng cuối in ra mọi giá trị đang dùng, kèm file chứa nó. Không muốn lộ email thì dùng địa chỉ noreply trong Settings, Emails của GitHub. Repo công ty cần email riêng thì chạy lại lệnh trong repo đó, bỏ chữ `--global`.

> [!NOTE]
> Hiện nay `git init` vẫn đặt tên nhánh đầu tiên là `master` nếu bạn không cấu hình gì. Từ Git 3.0 trở đi, mặc định sẽ là `main`.

### Ba vùng một thay đổi phải đi qua

```mermaid
flowchart LR
  W[Working tree<br/>file bạn đang sửa] -->|git add| S[Staging<br/>phần sẽ vào commit]
  S -->|git commit| R[Repository<br/>lịch sử trên máy]
  R -->|git push| G[GitHub]
```

- **Vì sao có staging?** Để bạn chọn phần nào vào commit này. Sửa năm chỗ nhưng chỉ hai chỗ liên quan nhau thì chỉ add hai chỗ đó.
- `git restore --staged app.py` chỉ đưa file ra khỏi staging, phần sửa vẫn còn.
- `git restore app.py` xóa hẳn phần sửa chưa add, **không lấy lại được**.
- Commit xong vẫn chỉ nằm trên máy bạn. Phải push thì đồng nghiệp mới thấy.

### Đọc git status

```text
On branch main
Changes to be committed:
        modified:   app.py

Changes not staged for commit:
        modified:   app.py

Untracked files:
        ghi-chu.txt
```

Đây là bản đã lược các dòng gợi ý trong ngoặc, thứ nói cho bạn lệnh nên gõ tiếp. Cùng một file có thể nằm ở cả hai mục, vì `git add` chụp lại nội dung **tại lúc đó**. Sửa tiếp sau khi add thì phần sửa thêm nằm ngoài.

Bản ngắn là `git status -s`. Cột trái là staging, cột phải là working tree:

| Ký hiệu | Nghĩa |
|---|---|
| `A` ở cột trái | File mới, đã add |
| `M` ở cột trái | Đã sửa, đã add |
| `M` ở cột phải | Đã sửa, chưa add |
| `??` | Chưa theo dõi |
| `!!` | Bị bỏ qua, chỉ hiện khi thêm `--ignored` |

### Những thứ không bao giờ đưa vào Git

| Loại | Vì sao | Để ở đâu thay thế |
|---|---|---|
| Mật khẩu, token, khóa bí mật | Lịch sử giữ mãi, xóa ở commit sau vẫn đọc được | Secret manager, biến môi trường |
| Thư viện tải về, file build | Nặng, và luôn tạo lại được từ code | Chạy lại lệnh cài đặt |
| Dữ liệu khách hàng, bản dump database | Lộ là không thu hồi được | Kho backup có phân quyền |
| File riêng của máy bạn | `.DS_Store`, cấu hình editor chỉ gây nhiễu | .gitignore dùng chung cho cả máy |

Một `.gitignore` khởi đầu, đặt ở thư mục gốc của repo:

```gitignore
# bí mật
.env
*.pem

# sinh ra khi chạy, khi build
__pycache__/
node_modules/
*.log

# trạng thái của Terraform
.terraform/
*.tfstate*

# vẫn giữ file mẫu
!.env.example
```

> [!WARNING]
> `.gitignore` chỉ có tác dụng với file **chưa** được theo dõi. Lỡ commit rồi thì chạy `git rm --cached ten-file` để bỏ theo dõi mà vẫn giữ file trên máy. Không hiểu vì sao một file bị bỏ qua? Hỏi `git check-ignore -v ten-file`.

## 3. Commit và đọc lịch sử

*Slide trang 14 đến 20*

### Chọn từng phần với git add -p

An sửa cách tính giá, nhưng trong file còn một dòng đổi tạm `PORT` để thử. Lệnh sau cho xem và chọn từng đoạn:

```bash
git add -p
```

| Phím | Nghĩa |
|---|---|
| `y` | Lấy đoạn này |
| `n` | Để lại, không vào commit |
| `s` | Tách đoạn này thành các đoạn nhỏ hơn |
| `?` | Xem nghĩa các phím còn lại |

Chọn xong, kiểm tra bằng `git diff --staged` rồi mới commit.

> [!TIP]
> Thay `git add .` bằng `git add -p`. Bạn sẽ bắt được dòng print để thử, mật khẩu gõ tạm và đoạn sửa không liên quan trước khi người khác thấy.

### Commit nhỏ, lời nhắn nói rõ vì sao

Gõ `git commit` không kèm `-m` để mở trình soạn thảo và viết đủ ba phần:

```text
Làm tròn tiền sau giảm giá

Đơn 12345 đồng giảm còn 11110.5, cổng thanh toán
từ chối số lẻ.
```

**Tiêu đề** ngắn, cỡ 50 ký tự, nói commit này làm gì. Tiếp theo là một dòng trống. **Phần thân** nói vì sao, vì code đã cho thấy đổi cái gì rồi.

Nếu tiêu đề phải dùng chữ “và”, thường là nên tách thành hai commit. Còn những lời nhắn như “fix”, “update”, “abc” thì vài hôm sau chính bạn cũng không hiểu.

### Hỏi lịch sử

| Bạn muốn biết | Gõ |
|---|---|
| Danh sách gọn | `git log --oneline` |
| Các nhánh rẽ ra và gộp vào ở đâu | `git log --oneline --graph --all` |
| Một commit sửa gì | `git show f8469f3` |
| File này đã qua những lần sửa nào | `git log --oneline -- app.py` |
| Đoạn chữ “0.9” xuất hiện hoặc biến mất từ commit nào | `git log -S 0.9 --oneline` |
| Bình làm gì trong hai tuần qua | `git log --author=Bình --since="2 weeks ago"` |

Ba câu `git diff` khác nhau ở hai đầu so sánh:

| Lệnh | So cái gì với cái gì |
|---|---|
| `git diff` | Working tree với staging: phần **chưa** add |
| `git diff --staged` | Staging với commit cuối: phần **sắp** commit |
| `git diff HEAD` | Working tree với commit cuối: cả hai phần trên |

`git diff` không in gì mà bạn chắc chắn đã sửa? Có lẽ bạn đã add rồi. Thử `git diff --staged`.

### Gặp dòng code lạ, hỏi blame trước khi xóa

```bash
git blame -L 6,7 app.py
```

```text
^30e32a5 (An   2026-12-07 10:30:00 +0700 6) def gia_sau_giam(gia):
f8469f3 (Bình 2026-12-08 13:00:00 +0700 7)     return round(gia * 0.9)
```

Cột đầu là mã commit. Cầm mã `f8469f3` chạy `git show`, bạn đọc được lý do: cổng thanh toán từ chối số lẻ. Vậy là biết vì sao không được xóa `round()`. Blame nghe như đi bắt lỗi, nhưng dùng để **tìm lý do**.

### HEAD là chỗ bạn đang đứng

Bình thường HEAD trỏ tới một nhánh, nhánh trỏ tới commit mới nhất. `HEAD~1` là commit ngay trước, `HEAD~2` là trước nữa.

```bash
cat .git/HEAD
git switch --detach HEAD~2
git switch main
```

Lệnh giữa đưa bạn tới thẳng một commit cũ, gọi là **detached HEAD**. Đó không phải lỗi, bạn chỉ đang xem lại bản cũ. Muốn giữ commit làm ở đó thì tạo nhánh ngay: `git switch -c ten-nhanh`. Pipeline CI/CD thường checkout đúng một commit, nên bạn sẽ hay thấy chữ này trong log.

## 4. Làm việc với GitHub

*Slide trang 21 đến 27*

### SSH key: chứng minh là bạn mà không gửi mật khẩu

Tạo một cặp khóa và đặt passphrase khi được hỏi:

```bash
ssh-keygen -t ed25519 -C "an@example.com"
```

Chạy `cat ~/.ssh/id_ed25519.pub` rồi dán vào GitHub (Settings, SSH and GPG keys, New SSH key). Sau đó kiểm tra:

```bash
ssh -T git@github.com
```

Chỉ dán file có đuôi `.pub`. File không đuôi là khóa bí mật, không gửi cho ai. Lần kết nối đầu, hãy so vân tay máy chủ với bản GitHub công bố trong trang tài liệu “GitHub's SSH key fingerprints”.

Đi qua HTTPS cũng được, nhưng GitHub không nhận mật khẩu tài khoản: phải dùng token, hoặc đăng nhập bằng `gh auth login`.

### clone, origin và nhánh theo dõi

Đã có repo trên GitHub thì tải về:

```bash
git clone git@github.com:TEN-CUA-BAN/shop-api.git
cd shop-api
git remote -v
git branch -vv
```

Đã có repo trên máy thì tạo repo **trống** trên GitHub (không thêm README hay .gitignore), rồi đẩy lên:

```bash
git remote add origin git@github.com:TEN-CUA-BAN/shop-api.git
git push -u origin main
```

- **origin** chỉ là biệt danh của địa chỉ repo.
- **`-u`** cho nhánh main trên máy theo dõi main trên GitHub. Từ đó gõ `git push`, `git pull` trống không là đủ.

### main, origin/main và main trên GitHub là ba thứ khác nhau

`origin/main` trên máy bạn là **tấm ảnh cũ** của GitHub. Nó chỉ mới khi bạn fetch, pull hoặc push. Vì vậy dòng “up to date” trong `git status` chỉ có nghĩa là khớp với lần cập nhật gần nhất.

| Lệnh | Tải về | Đụng tới nhánh của bạn |
|---|---|---|
| `git fetch` | Có | Không |
| `git pull --rebase` | Có | Xếp commit của bạn lên sau phần mới |
| `git pull --no-rebase` | Có | Tạo một merge commit |

Thấy lỗi **Need to specify how to reconcile divergent branches** thì Git đang hỏi bạn chọn cách nào. Chọn một lần cho mọi repo:

```bash
git config --global pull.rebase true
```

### Push bị từ chối

`! [rejected] main -> main (fetch first)` nghĩa là có người đã đẩy trước bạn. Làm theo bốn bước:

```bash
git fetch
git log --oneline main..origin/main
git pull --rebase
git push
```

Dòng thứ hai liệt kê những commit GitHub có mà bạn chưa có, để biết đồng nghiệp vừa làm gì.

> [!WARNING]
> Đừng gõ `git push --force` để “cho qua”. Lệnh đó xóa commit của người kia khỏi main trên GitHub. Git từ chối chính là để bảo vệ họ.

### Lỗi hay gặp

| Bạn thấy | Nghĩa là | Thử cách này |
|---|---|---|
| `not a git repository` | Đang đứng ngoài thư mục repo | `cd` vào đúng thư mục, hoặc `git init` |
| `Author identity unknown` | Chưa khai tên và email | Hai lệnh `git config --global user...` |
| `Permission denied (publickey)` | GitHub không nhận ra key nào của bạn | `ssh -T git@github.com`, xem đã dán đúng file `.pub` chưa |
| `src refspec main does not match any` | Chưa có commit nào, hoặc nhánh tên khác | Commit trước. Xem tên nhánh: `git branch` |
| `remote origin already exists` | origin đã trỏ tới một địa chỉ | `git remote set-url origin` kèm địa chỉ mới |
| Màn hình lạ sau `git commit` | Vim đang mở | Gõ `:q!` rồi Enter để thoát |

## Những điều đáng nhớ

1. **Commit là ảnh chụp, có mã riêng.** Đổi nội dung hay đổi cha đều ra mã mới.
2. **Ba vùng, rồi mới tới GitHub.** Sửa, add, commit, push. `git status` chỉ đường.
3. **Mỗi commit một ý, nói rõ vì sao.** `git add -p` giúp chọn đúng phần cần.
4. **fetch để xem, pull để gộp.** Push bị từ chối thì kéo về, đừng ép.

## Câu hỏi tự kiểm tra

1. Vì sao cùng một file có thể vừa ở mục “to be committed” vừa ở mục “not staged”?
2. `origin/main` trên máy bạn được cập nhật khi nào?
3. Bạn thêm `.env` vào `.gitignore` mà Git vẫn theo dõi file đó. Thiếu bước nào?

**Tiếp theo:** làm Lab 1 trong [Lab & Quiz](../labs/01-03-git-lab-quiz.md), rồi sang [Bài 02: Nhánh, gộp và sửa sai](02-git-branching-and-undo.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
