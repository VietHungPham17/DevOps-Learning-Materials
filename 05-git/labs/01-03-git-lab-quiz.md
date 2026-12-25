# Lab & Quiz: Git, Bài 01 đến Bài 03

> Bản in khổ A4: [01-03-git-lab-quiz.pdf](01-03-git-lab-quiz.pdf) | Xem lại bài giảng: [Bài 01](../notes/01-git-fundamentals.md), [Bài 02](../notes/02-git-branching-and-undo.md), [Bài 03](../notes/03-git-team-workflows.md) | [Mục lục Module 5](../README.md)

Đọc về Git thì dễ gật gù, tới lúc gặp xung đột mới biết mình hiểu tới đâu. Ba lab dưới đây cho bạn gặp đủ các tình huống khó chịu đó trên repo thử, nơi làm hỏng cũng không sao.

| Phần | Nội dung | Thời gian |
|---|---|---|
| Lab 1 | Repo đầu tiên: commit có chọn lọc, SSH key, đẩy lên GitHub | 45 phút |
| Lab 2 | Phòng cấp cứu: cứu bốn repo đang hỏng | 60 phút |
| Lab 3 | Làm việc nhóm: hai người trên một máy, rồi Pull Request có ruleset | 60 phút |
| Quiz | 15 câu tình huống, bấm vào từng câu để mở đáp án | 20 phút |

Lệnh trong bài chạy được trên Linux, macOS và WSL2. Nếu dùng Windows, hãy mở **Git Bash** (đi kèm khi cài Git), đừng dùng PowerShell. Mã commit, ngày giờ và đường dẫn trên máy bạn sẽ khác phần kết quả mẫu, trừ khi bài nói rõ là phải giống.

## Lab 1. Repo đầu tiên của bạn

**Mục tiêu:** có repo `shop-api` trên GitHub với lịch sử ba commit gọn gàng, đẩy lên bằng SSH key, không lẫn file bí mật.

### Chuẩn bị

- [ ] Có tài khoản GitHub, đã xác nhận email và bật xác thực hai lớp.
- [ ] Đã cài Git từ 2.30 trở lên và Python 3 (Python chỉ để chạy thử file mẫu, không có cũng làm được lab).
- [ ] Có một trình soạn thảo quen tay: VS Code, nano hay Vim đều được.

### Các bước

#### Bước 1. Cho Git biết bạn là ai

Thay tên và email của bạn vào. Email nên trùng với email trên GitHub, hoặc dùng địa chỉ noreply trong Settings, Emails nếu không muốn lộ email thật.

```bash
git --version
git config --global user.name "An"
git config --global user.email "an@example.com"
git config --global init.defaultBranch main
git config --global core.editor nano
```

Kiểm tra lại bằng cách hỏi từng giá trị:

```bash
git config user.name
git config user.email
```

Kết quả mong đợi là đúng tên và email bạn vừa đặt.

#### Bước 2. Tạo repo và commit đầu tiên

```bash
mkdir -p ~/git-lab
cd ~/git-lab
git init shop-api
cd shop-api
```

Tạo hai file. Bạn có thể dán nguyên khối này, hoặc gõ vào trình soạn thảo:

```bash
cat > app.py <<'EOF'
PORT = 8080

def home():
    return "shop-api"

def gia_sau_giam(gia):
    return gia

if __name__ == "__main__":
    print(home(), "chạy ở port", PORT)
EOF
echo "# shop-api" > README.md
```

Chọn hai file đó vào staging, xem lại, rồi commit:

```bash
git add README.md app.py
git status -s
git commit -m "Khởi tạo shop-api"
```

Kết quả mong đợi. Chữ `A` ở cột trái nghĩa là file mới, đã nằm trong staging:

```text
A  README.md
A  app.py
[main (root-commit) ac3f5eb] Khởi tạo shop-api
 2 files changed, 11 insertions(+)
 create mode 100644 README.md
 create mode 100644 app.py
```

#### Bước 3. Chặn file bí mật trước khi nó lọt vào

Tạo một file `.env` giả, và một `.gitignore` để Git bỏ qua nó:

```bash
echo "DB_PASSWORD=mat-khau-gia" > .env
cat > .gitignore <<'EOF'
__pycache__/
*.log
.env
EOF
git status -s
git check-ignore -v .env
```

Kết quả mong đợi: Git chỉ thấy `.gitignore`. Dòng cuối cho biết luật nào đã chặn `.env`.

```text
?? .gitignore
.gitignore:3:.env	.env
```

```bash
git add .gitignore
git commit -m "Bỏ qua log, cache và file .env"
```

#### Bước 4. Sửa hai chỗ, chỉ commit một chỗ

Mở `app.py` và sửa đúng hai dòng. Dòng đầu là đổi tạm để thử, bạn **không** muốn đưa nó vào commit.

| Dòng cũ | Sửa thành |
|---|---|
| `PORT = 8080` | `PORT = 9090` |
| `return gia` | `return round(gia * 0.9)` |

Lưu file, rồi chọn từng đoạn:

```bash
git add -p
```

Git hỏi ba lần. Trả lời lần lượt `s` (tách đoạn), `n` (bỏ qua PORT), `y` (lấy phần giảm giá). Xem lại trước khi commit:

```bash
git diff --staged
```

Kết quả mong đợi: chỉ có phần giảm giá, không có `PORT`.

```text
@@ -4,7 +4,7 @@ def home():
     return "shop-api"
 
 def gia_sau_giam(gia):
-    return gia
+    return round(gia * 0.9)
```

```bash
git commit -m "Giảm 10% cho mọi đơn hàng"
git restore app.py
git status -s
git log --oneline
```

`git restore` bỏ phần đổi PORT còn sót. Lệnh `git status -s` không in gì, tức là sạch. Lịch sử có ba commit, mỗi commit một ý:

```text
e80a9ac Giảm 10% cho mọi đơn hàng
0efc411 Bỏ qua log, cache và file .env
ac3f5eb Khởi tạo shop-api
```

#### Bước 5. Tạo SSH key và dán lên GitHub

Xem máy đã có key chưa. Nếu có sẵn `id_ed25519.pub` thì dùng luôn, đừng tạo đè lên.

```bash
ls ~/.ssh
```

Chưa có thì tạo. Nhấn Enter để giữ đường dẫn mặc định, rồi đặt một passphrase dễ nhớ với bạn:

```bash
ssh-keygen -t ed25519 -C "an@example.com"
```

In phần **công khai** ra màn hình:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy cả dòng, bắt đầu bằng `ssh-ed25519`. Trên GitHub, vào Settings, **SSH and GPG keys**, **New SSH key**, Key type để **Authentication Key**, dán vào rồi lưu. Sau đó thử kết nối:

```bash
ssh -T git@github.com
```

Lần đầu, máy hỏi có tin máy chủ này không. So vân tay hiện ra với bản GitHub công bố, đúng thì mới gõ `yes`:

```text
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
```

Kết quả mong đợi là câu chào có tên tài khoản của bạn:

```text
Hi TEN-CUA-BAN! You've successfully authenticated, but GitHub does not provide shell access.
```

#### Bước 6. Đẩy lên GitHub

Trên GitHub, bấm dấu cộng, **New repository**. Đặt tên `shop-api`, chọn **Public** (Lab 3 cần repo public để dùng ruleset miễn phí). **Không** chọn thêm README, .gitignore hay license.

Thay `TEN-CUA-BAN` bằng tên tài khoản của bạn:

```bash
git remote add origin git@github.com:TEN-CUA-BAN/shop-api.git
git push -u origin main
```

Kết quả mong đợi có dòng cuối như sau. Tải lại trang GitHub, bạn sẽ thấy ba file và ba commit.

```text
branch 'main' set up to track 'origin/main'.
```

### Tự kiểm tra Lab 1

- [ ] `git log --oneline` có đúng ba commit, và `git status` báo sạch.
- [ ] Trên GitHub không có file `.env`, và `app.py` vẫn ghi `PORT = 8080`.
- [ ] Mở commit “Giảm 10%” trên GitHub, phần thay đổi chỉ gồm một dòng bỏ và một dòng thêm.
- [ ] Nói được vì sao chỉ dán file `.pub` lên GitHub.

### Dọn dẹp Lab 1

Giữ lại repo `shop-api`, Lab 3 dùng tiếp. Dùng máy mượn thì xóa key trên GitHub (Settings, SSH and GPG keys) trước khi trả máy.

## Lab 2. Phòng cấp cứu

**Mục tiêu:** cứu bốn repo đang hỏng theo bốn kiểu hay gặp nhất, rồi để một script chấm giúp.

| Ca | Chuyện gì đã xảy ra | Công cụ chính |
|---|---|---|
| 1 | Hai người cùng sửa cách tính tiền | `git merge` |
| 2 | Hai commit nằm nhầm trên main | `git switch -c`, `git branch -f` |
| 3 | Gõ nhầm `reset --hard`, mất hai commit | `git reflog` |
| 4 | Một trong 23 commit gần đây làm tính sai tiền | `git bisect` |

### Chuẩn bị

- [ ] Đã làm bước 1 của Lab 1 (khai tên và email).
- [ ] Đã xem Bài 02, ít nhất là bảng sửa sai theo tình huống.
- [ ] Nhớ câu thần chú: rối thì gõ `git status`, chưa chắc thì tạo nhánh dự phòng trước.

### Các bước

#### Bước 1. Dựng hiện trường

Vào thư mục lab:

```bash
mkdir -p ~/git-lab
cd ~/git-lab
```

Dùng trình soạn thảo tạo file `tao-su-co.sh` trong `~/git-lab`, dán nguyên nội dung sau rồi lưu lại. Script chỉ ghi vào thư mục con `phong-cap-cuu`, không đụng repo nào khác của bạn.

```bash
#!/usr/bin/env bash
# Dựng bốn repo hỏng để tập cứu. Chạy: bash tao-su-co.sh
set -euo pipefail
goc="$PWD/phong-cap-cuu"
if [ -e "$goc" ]; then
  echo "Đã có thư mục $goc. Hãy xóa hoặc đổi tên nó rồi chạy lại."
  exit 1
fi
mkdir "$goc"

# Tên và giờ commit được cố định, nên mã commit trên mọi máy giống nhau
gio=1796607000
nguoi() {
  export GIT_AUTHOR_NAME="$1" GIT_COMMITTER_NAME="$1"
  export GIT_AUTHOR_EMAIL="$2" GIT_COMMITTER_EMAIL="$2"
}
luu() {
  gio=$((gio + 1800))
  export GIT_AUTHOR_DATE="$gio +0700" GIT_COMMITTER_DATE="$gio +0700"
  git add -A
  git commit -q -m "$1"
}
repo_moi() {
  git init -q -b main --object-format=sha1 "$goc/$1"
  cd "$goc/$1"
  git config commit.gpgsign false
  git config core.autocrlf false
  nguoi An an@example.com
}

# Ca 1: hai người cùng sửa cách tính tiền
repo_moi ca-1-xung-dot
cat > tinh-tien.sh <<'EOF'
# Dùng: bash tinh-tien.sh GIÁ SỐ_LƯỢNG
gia=$1
so_luong=$2
phi_ship=30000
echo $((gia * so_luong + phi_ship))
EOF
luu "Tính tiền đơn hàng"
git switch -q -c mien-phi-ship
cat > tinh-tien.sh <<'EOF'
# Dùng: bash tinh-tien.sh GIÁ SỐ_LƯỢNG
gia=$1
so_luong=$2
phi_ship=30000
if [ $((gia * so_luong)) -ge 500000 ]; then phi_ship=0; fi
echo $((gia * so_luong + phi_ship))
EOF
luu "Miễn phí ship cho đơn từ 500.000 đồng"
git switch -q main
nguoi Bình binh@example.com
cat > tinh-tien.sh <<'EOF'
# Dùng: bash tinh-tien.sh GIÁ SỐ_LƯỢNG
gia=$1
so_luong=$2
phi_ship=25000
echo $((gia * so_luong + phi_ship))
EOF
luu "Giảm phí ship còn 25.000 đồng"

# Ca 2: hai commit của tính năng mới nằm nhầm trên main
git init -q --bare -b main --object-format=sha1 "$goc/kho-chung-ca-2.git"
repo_moi ca-2-nham-nhanh
echo "# shop-api" > README.md
luu "Khởi tạo shop-api"
git remote add origin "$goc/kho-chung-ca-2.git"
git push -q -u origin main
echo "TET2027 10000" > ma-giam-gia.txt
luu "Thêm mã giảm giá TET2027"
echo "HE2027 15000" >> ma-giam-gia.txt
luu "Thêm mã giảm giá HE2027"

# Ca 3: gõ nhầm reset --hard, rồi vẫn làm tiếp
repo_moi ca-3-mat-commit
echo "# shop-api" > README.md
luu "Khởi tạo shop-api"
echo "doanh thu theo ngày" > bao-cao.txt
luu "Thêm báo cáo doanh thu"
echo "đã kiểm tra với kế toán" >> bao-cao.txt
luu "Sửa báo cáo theo góp ý của kế toán"
git reset -q --hard HEAD~2
echo "Chạy thử: python3 app.py" >> README.md
luu "Thêm hướng dẫn chạy thử"

# Ca 4: một trong 24 commit làm tính sai tiền
repo_moi ca-4-bisect
cat > tinh-tien.sh <<'EOF'
# Dùng: bash tinh-tien.sh GIÁ SỐ_LƯỢNG
phi_ship=25000
echo $(($1 * $2 + phi_ship))
EOF
cat > thu-gia.sh <<'EOF'
# Thoát mã 0 nếu tính đúng, mã 1 nếu tính sai
ket_qua=$(bash tinh-tien.sh 100000 3)
if [ "$ket_qua" -eq 325000 ]; then exit 0; fi
echo "Sai: đơn 3 món giá 100000 ra $ket_qua, phải là 325000"
exit 1
EOF
luu "Tính tiền và script thử giá"
git tag v1.0
for i in $(seq 2 24); do
  if [ "$i" -eq 15 ]; then
    sed 's/\$1 \* \$2 + phi_ship/$1 * ($2 + phi_ship \/ 100000)/' \
      tinh-tien.sh > tam && mv tam tinh-tien.sh
    luu "Dọn lại công thức cho gọn"
  else
    echo "Ghi chú số $i" >> ghi-chu.txt
    luu "Cập nhật ghi chú $i"
  fi
done

echo "Xong. Bốn ca nằm trong $goc"
```

Tạo thêm file `kiem-tra.sh`, cũng trong `~/git-lab`. Đây là giám khảo, nó chỉ đọc chứ không sửa gì:

```bash
#!/usr/bin/env bash
# Chấm bốn ca trong phong-cap-cuu. Script này chỉ đọc, không sửa gì.
goc="$PWD/phong-cap-cuu"
dat=0
cham() {
  if [ -z "$2" ]; then
    echo "ĐẠT       $1"
    dat=$((dat + 1))
  else
    echo "CHƯA ĐẠT  $1: $2"
  fi
}
vao() { cd "$goc/$1" 2>/dev/null || { echo "không thấy thư mục $1"; return 1; }; }
sach() { [ -z "$(git status --porcelain)" ]; }
co() { git log --format=%s "$1" 2>/dev/null | grep -qxF "$2"; }

ca1() {
  vao ca-1-xung-dot || return
  if [ -e .git/MERGE_HEAD ]; then echo "merge chưa xong, còn thiếu git commit"
  elif ! sach; then echo "còn thay đổi chưa commit"
  elif ! co main "Miễn phí ship cho đơn từ 500.000 đồng"; then
    echo "main chưa có nhánh mien-phi-ship"
  elif [ "$(bash tinh-tien.sh 100000 1 2>&1)" != 125000 ]; then
    echo "đơn 100000 phải ra 125000, tức phí ship mới của Bình"
  elif [ "$(bash tinh-tien.sh 250000 2 2>&1)" != 500000 ]; then
    echo "đơn 500000 phải được miễn phí ship"
  fi
}
ca2() {
  vao ca-2-nham-nhanh || return
  if [ "$(git rev-parse main)" != "$(git rev-parse origin/main)" ]; then
    echo "main phải trùng với origin/main"
  elif ! git rev-parse -q --verify ma-giam-gia >/dev/null; then
    echo "chưa có nhánh ma-giam-gia"
  elif [ "$(git rev-list --count main..ma-giam-gia)" != 2 ]; then
    echo "nhánh ma-giam-gia phải có đúng 2 commit so với main"
  elif ! sach; then echo "còn thay đổi chưa commit"
  fi
}
ca3() {
  vao ca-3-mat-commit || return
  if ! co main "Sửa báo cáo theo góp ý của kế toán"; then
    echo "main chưa có lại hai commit về báo cáo"
  elif ! co main "Thêm hướng dẫn chạy thử"; then
    echo "bạn vừa làm mất commit Thêm hướng dẫn chạy thử"
  elif ! sach; then echo "còn thay đổi chưa commit"
  fi
}
ca4() {
  vao ca-4-bisect || return
  thu_pham=$(git log --format=%H --grep='^Dọn lại công thức' main | tail -n 1)
  if [ -e .git/BISECT_START ]; then echo "chưa gõ git bisect reset"
  elif [ -z "$thu_pham" ]; then
    echo "commit gây lỗi phải còn trong lịch sử, hãy dùng revert"
  elif ! git log --format=%b main | grep -q "This reverts commit $thu_pham"; then
    echo "chưa revert đúng commit gây lỗi"
  elif ! bash thu-gia.sh >/dev/null; then echo "thu-gia.sh vẫn báo sai"
  fi
}

cham "Ca 1, xung đột" "$(ca1)"
cham "Ca 2, nhầm nhánh" "$(ca2)"
cham "Ca 3, mất commit" "$(ca3)"
cham "Ca 4, bisect" "$(ca4)"
echo "Kết quả: $dat trên 4 ca"
```

Chạy cả hai:

```bash
bash tao-su-co.sh
bash kiem-tra.sh
```

Kết quả mong đợi là bốn ca đều chưa đạt:

```text
CHƯA ĐẠT  Ca 1, xung đột: main chưa có nhánh mien-phi-ship
CHƯA ĐẠT  Ca 2, nhầm nhánh: main phải trùng với origin/main
CHƯA ĐẠT  Ca 3, mất commit: main chưa có lại hai commit về báo cáo
CHƯA ĐẠT  Ca 4, bisect: chưa revert đúng commit gây lỗi
Kết quả: 0 trên 4 ca
```

Trong lab này, mã commit có sẵn trên máy bạn **giống hệt** trong bài, vì script cố định cả tên lẫn giờ. Mã khác nghĩa là script bị dán thiếu.

#### Bước 2. Ca 1: xung đột

Bình giảm phí ship còn 25.000 đồng trên `main`. An thêm luật miễn phí ship cho đơn từ 500.000 đồng trên nhánh `mien-phi-ship`. Cả hai đều đúng, và khách cần cả hai.

```bash
cd ~/git-lab/phong-cap-cuu/ca-1-xung-dot
git log --oneline --graph --all
git merge mien-phi-ship
```

```text
* e3d115c Giảm phí ship còn 25.000 đồng
| * a33c091 Miễn phí ship cho đơn từ 500.000 đồng
|/  
* 4cbf075 Tính tiền đơn hàng
Auto-merging tinh-tien.sh
CONFLICT (content): Merge conflict in tinh-tien.sh
Automatic merge failed; fix conflicts and then commit the result.
```

**Tự thử trước:** mở `tinh-tien.sh`, sửa cho đúng ý cả hai người, xóa ba dòng dấu. Đơn 100.000 đồng phải ra 125000, đơn hai món 250.000 đồng phải ra 500000.

<details>
<summary>Xem lời giải ca 1</summary>

Giữ phí ship mới của Bình, và giữ luật miễn phí của An. File sau khi sửa:

```bash
# Dùng: bash tinh-tien.sh GIÁ SỐ_LƯỢNG
gia=$1
so_luong=$2
phi_ship=25000
if [ $((gia * so_luong)) -ge 500000 ]; then phi_ship=0; fi
echo $((gia * so_luong + phi_ship))
```

</details>

Sửa xong thì **chạy thử** rồi mới commit:

```bash
bash tinh-tien.sh 100000 1
bash tinh-tien.sh 250000 2
git add tinh-tien.sh
git commit --no-edit
```

```text
125000
500000
[main 717217d] Merge branch 'mien-phi-ship'
```

#### Bước 3. Ca 2: commit nhầm nhánh

An định làm tính năng mã giảm giá trên nhánh riêng, nhưng quên chuyển nhánh. Hai commit đang nằm trên `main` và chưa push.

```bash
cd ~/git-lab/phong-cap-cuu/ca-2-nham-nhanh
git status -sb
git log --oneline
```

```text
## main...origin/main [ahead 2]
67999fc Thêm mã giảm giá HE2027
1bec39d Thêm mã giảm giá TET2027
ceaaa1b Khởi tạo shop-api
```

**Tự thử trước:** đưa hai commit sang nhánh `ma-giam-gia`, và trả `main` về đúng chỗ `origin/main`.

<details>
<summary>Xem lời giải ca 2</summary>

Nhánh chỉ là con trỏ. Đặt một con trỏ mới vào chỗ đang đứng, rồi kéo con trỏ `main` lùi lại:

```bash
git switch -c ma-giam-gia
git branch -f main origin/main
git log --oneline --graph --all --decorate
```

```text
* 67999fc (HEAD -> ma-giam-gia) Thêm mã giảm giá HE2027
* 1bec39d Thêm mã giảm giá TET2027
* ceaaa1b (origin/main, main) Khởi tạo shop-api
```

Không commit nào bị chép hay đổi mã.

</details>

#### Bước 4. Ca 3: mất commit

Ai đó gõ `git reset --hard HEAD~2` rồi vẫn làm tiếp. Hai commit về báo cáo doanh thu biến mất khỏi `git log`.

```bash
cd ~/git-lab/phong-cap-cuu/ca-3-mat-commit
git log --oneline
git reflog
```

```text
e357f4a Thêm hướng dẫn chạy thử
133cdf8 Khởi tạo shop-api
e357f4a HEAD@{0}: commit: Thêm hướng dẫn chạy thử
133cdf8 HEAD@{1}: reset: moving to HEAD~2
5bd0250 HEAD@{2}: commit: Sửa báo cáo theo góp ý của kế toán
d920470 HEAD@{3}: commit: Thêm báo cáo doanh thu
133cdf8 HEAD@{4}: commit (initial): Khởi tạo shop-api
```

**Tự thử trước:** đưa hai commit đó trở lại `main`, và **không** làm mất commit “Thêm hướng dẫn chạy thử”. Gợi ý: quay `main` thẳng về 5bd0250 là sai.

<details>
<summary>Xem lời giải ca 3</summary>

Đặt nhánh cứu hộ vào commit ngay trước lúc reset, xem lại, rồi gộp vào:

```bash
git branch cuu-ho 5bd0250
git log --oneline cuu-ho
git merge --no-edit cuu-ho
git branch -d cuu-ho
```

```text
5bd0250 Sửa báo cáo theo góp ý của kế toán
d920470 Thêm báo cáo doanh thu
133cdf8 Khởi tạo shop-api
Merge made by the 'ort' strategy.
 bao-cao.txt | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 bao-cao.txt
Deleted branch cuu-ho (was 5bd0250).
```

Cherry-pick hai commit đó cũng được, chỉ là chúng sẽ có mã mới.

</details>

#### Bước 5. Ca 4: tìm commit gây lỗi

Bản `v1.0` tính đúng. Bây giờ đơn ba món giá 100.000 đồng ra 300000, đáng lẽ phải là 325000. Ở giữa có 23 commit.

```bash
cd ~/git-lab/phong-cap-cuu/ca-4-bisect
bash thu-gia.sh
```

```text
Sai: đơn 3 món giá 100000 ra 300000, phải là 325000
```

Script này thoát mã 0 khi đúng và 1 khi sai, nên Git tự chạy được:

```bash
git bisect start
git bisect bad
git bisect good v1.0
git bisect run bash thu-gia.sh
```

Sau bốn lần thử, Git chỉ ra thủ phạm (kết quả rút gọn):

```text
0b8ae552a1a21ca246fac9864bc2b5546859ecac is the first 'bad' commit
Author: An <an@example.com>

    Dọn lại công thức cho gọn

 tinh-tien.sh | 2 +-
bisect found first 'bad' commit
```

**Tự thử trước:** xem commit đó sửa gì, kết thúc bisect, rồi gỡ nó mà không viết lại lịch sử.

<details>
<summary>Xem lời giải ca 4</summary>

```bash
git show 0b8ae55
git bisect reset
git revert --no-edit 0b8ae55
bash thu-gia.sh && echo "đã tính đúng"
```

`git show` cho thấy người sửa đã nhét phí ship vào trong ngoặc, nên phép chia số nguyên làm nó thành 0:

```text
-echo $(($1 * $2 + phi_ship))
+echo $(($1 * ($2 + phi_ship / 100000)))
```

Dòng cuối cùng phải in ra:

```text
đã tính đúng
```

</details>

#### Bước 6. Chấm điểm

```bash
cd ~/git-lab
bash kiem-tra.sh
```

Kết quả mong đợi:

```text
ĐẠT       Ca 1, xung đột
ĐẠT       Ca 2, nhầm nhánh
ĐẠT       Ca 3, mất commit
ĐẠT       Ca 4, bisect
Kết quả: 4 trên 4 ca
```

### Tự kiểm tra Lab 2

- [ ] Script chấm báo 4 trên 4 ca.
- [ ] Giải thích được vì sao ca 2 không cần cherry-pick.
- [ ] Nói được ca 3 sẽ không cứu được phần nào, nếu lúc đó còn file sửa dở chưa commit.
- [ ] Biết vì sao ca 4 dùng `revert` mà không dùng `reset`.

### Dọn dẹp Lab 2

Xóa bốn repo tập cứu:

```bash
cd ~/git-lab && rm -rf phong-cap-cuu
```

Muốn làm lại từ đầu thì dựng hiện trường lần nữa, mọi mã commit sẽ y như cũ:

```bash
bash tao-su-co.sh
```

## Lab 3. Hai người, một repo

**Mục tiêu:** tự đóng vai An và Bình để thấy đủ một vòng làm việc nhóm: push bị từ chối, xung đột trên nhánh, ép push an toàn, gộp và dọn nhánh. Sau đó làm lại trên GitHub với Pull Request và ruleset.

### Chuẩn bị

- [ ] Đã xong Lab 1, repo `shop-api` đang ở trên GitHub và để **Public**.
- [ ] Mở hai cửa sổ terminal cạnh nhau, một cho An, một cho Bình. Dùng một cửa sổ cũng được, miễn là để ý thư mục đang đứng.

### Phần A. Mô phỏng trên máy bạn

#### Bước 1. Dựng “GitHub” tại nhà

Bare repo là repo chỉ có lịch sử, không có file để sửa. Máy chủ Git nào cũng lưu kiểu này.

```bash
mkdir -p ~/git-lab/nhom
cd ~/git-lab/nhom
git init --bare -b main kho-chung.git
git clone kho-chung.git an
cd an
git config user.name "An"
git config user.email "an@example.com"
```

Git nhắc bạn vừa clone một repo trống, đúng như mong đợi. An tạo nội dung đầu tiên:

```bash
echo "# shop-api" > README.md
printf 'PORT=8080\nTIMEOUT=30\n' > cau-hinh.txt
git add README.md cau-hinh.txt
git commit -m "chore: khởi tạo shop-api"
git push -u origin main
```

Bình vào nhóm:

```bash
cd ~/git-lab/nhom
git clone kho-chung.git binh
cd binh
git config user.name "Bình"
git config user.email "binh@example.com"
```

Hai lệnh `git config` này không có `--global`, nên chỉ có tác dụng trong từng thư mục.

#### Bước 2. Push bị từ chối

An đẩy trước:

```bash
cd ~/git-lab/nhom/an
echo "Chạy ở port 8080" >> README.md
git commit -am "docs: ghi port mặc định"
git push
```

Bình không biết, cũng commit rồi push:

```bash
cd ~/git-lab/nhom/binh
echo "node_modules/" > .gitignore
git add .gitignore
git commit -m "chore: thêm .gitignore"
git push
```

Kết quả mong đợi là bị từ chối:

```text
 ! [rejected]        main -> main (fetch first)
```

Bình xem An đã làm gì, rồi xếp commit của mình lên trên:

```bash
git fetch
git log --oneline --graph --all
git pull --rebase
git push
```

```text
* 8fafecc chore: thêm .gitignore
| * 7b5131f docs: ghi port mặc định
|/  
* 5421aa9 chore: khởi tạo shop-api
Successfully rebased and updated refs/heads/main.
   7b5131f..c94abdf  main -> main
```

#### Bước 3. Làm trên nhánh, rồi gặp xung đột

Bình tăng timeout trên nhánh riêng:

```bash
git switch -c feat/tang-timeout
printf 'PORT=8080\nTIMEOUT=60\n' > cau-hinh.txt
git commit -am "feat(config): tăng timeout cho đơn lớn"
git push -u origin feat/tang-timeout
```

Trong lúc đó, An sửa cùng dòng ấy trên main:

```bash
cd ~/git-lab/nhom/an
git pull
printf 'PORT=8080\nTIMEOUT=45\n' > cau-hinh.txt
git commit -am "fix(config): nâng timeout lên 45 giây"
git push
```

Bình cập nhật nhánh theo main mới nhất:

```bash
cd ~/git-lab/nhom/binh
git fetch
git rebase origin/main
```

```text
CONFLICT (content): Merge conflict in cau-hinh.txt
error: could not apply 434bfdf... feat(config): tăng timeout cho đơn lớn
```

Mở `cau-hinh.txt`. Vì đang rebase, phần `HEAD` ở trên là bản của **main**, phần dưới mới là commit của Bình:

```text
PORT=8080
<<<<<<< HEAD
TIMEOUT=45
=======
TIMEOUT=60
>>>>>>> 434bfdf (feat(config): tăng timeout cho đơn lớn)
```

Hai người trao đổi và chốt 60 giây. Ghi lại file cho đúng, rồi đi tiếp:

```bash
printf 'PORT=8080\nTIMEOUT=60\n' > cau-hinh.txt
git add cau-hinh.txt
```

```bash
git rebase --continue
```

Git mở trình soạn thảo với lời nhắn cũ. Lưu rồi thoát là xong (với nano: `Ctrl+O`, `Enter`, `Ctrl+X`).

#### Bước 4. Ép push nhánh của mình

Rebase tạo mã commit mới, nên push thường sẽ bị từ chối. Đây là lúc dùng `--force-with-lease`:

```bash
git status -sb
git push --force-with-lease
```

```text
## feat/tang-timeout...origin/feat/tang-timeout [ahead 2, behind 1]
 + 434bfdf...a6695fb feat/tang-timeout -> feat/tang-timeout (forced update)
```

#### Bước 5. An review rồi gộp

```bash
cd ~/git-lab/nhom/an
git fetch
git diff origin/main...origin/feat/tang-timeout
```

Dấu ba chấm nghĩa là chỉ xem phần nhánh này thêm vào, đúng như tab Files changed trên GitHub.

```text
 PORT=8080
-TIMEOUT=45
+TIMEOUT=60
```

An đồng ý, gộp vào và xóa nhánh trên kho chung:

```bash
git merge --no-ff --no-edit origin/feat/tang-timeout
git push
git push origin --delete feat/tang-timeout
git log --oneline --graph
```

```text
*   e6b590a Merge remote-tracking branch 'origin/feat/tang-timeout'
|\  
| * a6695fb feat(config): tăng timeout cho đơn lớn
|/  
* a5136f4 fix(config): nâng timeout lên 45 giây
* c94abdf chore: thêm .gitignore
* 7b5131f docs: ghi port mặc định
* 5421aa9 chore: khởi tạo shop-api
```

Bình dọn máy của mình:

```bash
cd ~/git-lab/nhom/binh
git switch main
git pull
git branch -d feat/tang-timeout
git fetch --prune
git branch -a
```

Kết quả cuối chỉ còn `main` và hai dòng `remotes/origin/`:

```text
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
```

### Phần B. Làm lại trên GitHub, có người canh cửa

#### Bước 6. Khóa nhánh main bằng ruleset

Mở repo `shop-api` của bạn trên GitHub rồi làm lần lượt:

1. Vào **Settings**, **Rules**, **Rulesets**, bấm **New ruleset**, **New branch ruleset**.
2. Ruleset Name: `bao-ve-main`. Enforcement status: đổi từ Disabled sang **Active**.
3. Ở Target branches, bấm **Add target**, chọn **Include default branch**.
4. Giữ nguyên hai mục đã chọn sẵn: **Restrict deletions** và **Block force pushes**.
5. Chọn thêm **Require a pull request before merging**. Required approvals để **0**.
6. Bấm **Create**.

Để 0 vì bạn đang làm một mình, và GitHub không cho tự duyệt PR của chính mình. Nhóm thật nên để từ 1 trở lên.

#### Bước 7. Thử phá luật

```bash
cd ~/git-lab/shop-api
echo "Mặc định chạy ở port 8080." >> README.md
git commit -am "docs: ghi port mặc định"
git push
```

Kết quả mong đợi: bị chặn, dù bạn là chủ repo.

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

#### Bước 8. Đi đúng cửa: Pull Request

Commit đang nằm nhầm trên main. Bạn đã biết cách cứu từ ca 2 của Lab 2:

```bash
git switch -c docs/ghi-port
git branch -f main origin/main
git push -u origin docs/ghi-port
```

Trên GitHub:

1. Bấm **Compare & pull request**. Tiêu đề: `docs: ghi port mặc định`. Phần mô tả ghi vì sao đổi và cách kiểm tra.
2. Mở tab **Files changed**, đọc lại như thể người khác viết. Rê chuột vào một dòng, bấm dấu cộng để thử để lại góp ý.
3. Về tab **Conversation**, mở mũi tên cạnh nút merge, chọn **Squash and merge**, rồi xác nhận.
4. Bấm **Delete branch**.

#### Bước 9. Đồng bộ và dọn máy

```bash
git switch main
git pull
git fetch --prune
git branch -d docs/ghi-port
```

Dòng cuối sẽ bị từ chối:

```text
error: the branch 'docs/ghi-port' is not fully merged
```

Lý do: squash tạo một commit **mới** trên main, nên Git không nhận ra nhánh cũ đã được gộp. Bạn vừa thấy PR đã merge, vậy cứ xóa:

```bash
git branch -D docs/ghi-port
git log --oneline
```

Commit trên cùng phải có số PR trong ngoặc, ví dụ `docs: ghi port mặc định (#1)`.

### Thử thách thêm

- Mời một người bạn vào repo (Settings, Collaborators), nâng Required approvals lên 1, rồi review PR cho nhau.
- Thêm file `.github/pull_request_template.md` như trong Bài 03. Nhớ là phải qua PR, main đã khóa.
- Bật ký commit bằng SSH key và tìm nhãn **Verified** trên GitHub.

### Tự kiểm tra Lab 3

- [ ] Phần A: `git log --oneline --graph` ở cả hai thư mục `an` và `binh` giống hệt nhau.
- [ ] Phần B: push thẳng vào main bị GitHub từ chối, còn PR thì gộp được.
- [ ] Nói được vì sao sau rebase phải ép push, và vì sao chỉ làm thế trên nhánh của mình.
- [ ] Nói được vì sao `git branch -d` từ chối xóa nhánh đã squash.

### Dọn dẹp Lab 3

```bash
rm -rf ~/git-lab/nhom
```

Nên giữ repo `shop-api` trên GitHub để tập tiếp. Muốn bỏ hẳn thì vào Settings, kéo xuống cuối trang, **Delete this repository**.

### Nếu bị vướng

| Bạn thấy | Thử cách này |
|---|---|
| `Author identity unknown` | Chưa khai tên và email. Làm lại bước 1 của Lab 1. |
| `Permission denied (publickey)` | Chạy `ssh -T git@github.com`. Xem đã dán đúng file `.pub`, và đúng tài khoản chưa. |
| `remote origin already exists` | Đã thêm rồi. Đổi địa chỉ: `git remote set-url origin` kèm địa chỉ mới. |
| Màn hình lạ, gõ chữ không hiện như ý | Vim đang mở. Bấm `Esc`, gõ `:wq` rồi Enter để lưu, hoặc `:q!` để bỏ. |
| `add -p` không cho chọn `s` | Hai chỗ sửa nằm sát nhau. Trả lời `n`, rồi kiểm tra xem bạn có lỡ sửa thêm dòng ở giữa không. |
| `syntax error` khi chạy script Lab 2 | Dán thiếu dòng, hoặc file lưu kiểu xuống dòng Windows (CRLF). Lưu lại kiểu LF. |
| `You are not currently on a branch` | Chưa gõ `git bisect reset`, hoặc rebase đang dở. Gõ `git status` để biết. |
| Tạo ruleset rồi mà push thẳng vẫn lọt | Enforcement status còn Disabled, chưa thêm target, hoặc repo đang để private trên gói miễn phí. |

## Quiz nhanh

Mỗi câu có một đáp án đúng. Câu 1 đến 5 thuộc Bài 01, câu 6 đến 10 thuộc Bài 02, câu 11 đến 15 thuộc Bài 03. Hãy ghi đáp án của bạn ra trước, rồi mới bấm mở.

### Câu 1

Bạn sửa `app.py`, chạy `git add app.py`, rồi sửa thêm một dòng nữa và gõ `git commit`. Commit chứa gì?

- **A.** Cả hai lần sửa, vì Git đọc file lúc commit
- **B.** Không có gì, vì file đã đổi sau khi add
- **C.** Chỉ lần sửa đầu, dòng thêm sau vẫn nằm ngoài
- **D.** Chỉ dòng thêm sau, vì nó mới hơn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** `git add` chụp lại nội dung đúng lúc bạn gõ. Muốn lấy cả dòng sau thì add lại lần nữa. Lúc này `git status` hiện app.py ở cả hai mục. ([Bài 01 trang 12](../slides/01-git-fundamentals.pdf))

</details>

### Câu 2

File `.env` đã commit từ tuần trước. Hôm nay bạn thêm `.env` vào `.gitignore`, nhưng `git status` vẫn báo nó bị sửa. Vì sao?

- **A.** File đã được theo dõi, cần `git rm --cached .env`
- **B.** Phải khởi động lại terminal
- **C.** Tên file bắt đầu bằng dấu chấm nên không bỏ qua được
- **D.** Phải push file .gitignore lên GitHub trước đã

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** `.gitignore` chỉ tác dụng với file chưa theo dõi. Và mật khẩu trong đó coi như đã lộ, hãy đổi luôn. ([Bài 01 trang 13](../slides/01-git-fundamentals.pdf))

</details>

### Câu 3

`git push` báo **rejected (fetch first)**. Nên làm gì?

- **A.** `git push --force` để code của bạn lên được
- **B.** Xóa thư mục, clone lại rồi chép file sang
- **C.** Đợi vài phút rồi push lại
- **D.** `git pull --rebase`, giải xung đột nếu có, rồi push

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Có người đã đẩy commit mà bạn chưa có. Kéo về và xếp việc của bạn lên sau. Ép push sẽ xóa phần của người đó. ([Bài 01 trang 26](../slides/01-git-fundamentals.pdf))

</details>

### Câu 4

Đồng nghiệp nói vừa push, nhưng `git status` của bạn vẫn ghi **up to date with origin/main**. Điều gì đang xảy ra?

- **A.** Đồng nghiệp push nhầm sang repo khác
- **B.** origin/main trên máy bạn chưa cập nhật, cần `git fetch`
- **C.** GitHub cần vài phút để đồng bộ
- **D.** Máy bạn đang ở detached HEAD

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** origin/main là ảnh chụp của lần liên lạc gần nhất. Git không tự hỏi GitHub, chỉ cập nhật khi bạn fetch, pull hoặc push. ([Bài 01 trang 24](../slides/01-git-fundamentals.pdf))

</details>

### Câu 5

Bạn vừa tạo SSH key và cần dán vào GitHub. Dán nội dung nào?

- **A.** File `id_ed25519.pub`
- **B.** File `id_ed25519`
- **C.** File `known_hosts`
- **D.** Passphrase của key

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** File đuôi .pub là phần công khai, đưa cho ai cũng được. File không đuôi là khóa bí mật, không bao giờ rời khỏi máy bạn. ([Bài 01 trang 22](../slides/01-git-fundamentals.pdf))

</details>

### Câu 6

Bạn lỡ tạo hai commit trên `main`, chưa push. Đáng lẽ chúng phải ở nhánh riêng. Cách gọn nhất?

- **A.** `git revert` cả hai rồi gõ lại code trên nhánh mới
- **B.** Tạo nhánh mới ngay tại chỗ, rồi dời `main` về `origin/main`
- **C.** `git reset --hard origin/main`, sau đó tạo nhánh mới
- **D.** Push lên main, rồi xin lỗi cả nhóm

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Nhánh chỉ là con trỏ. Đặt con trỏ mới giữ hai commit, rồi dời main lùi lại. Làm ngược thứ tự như lựa chọn C thì phải nhờ reflog mới tìm lại được. ([Bài 02 trang 18](../slides/02-git-branching-and-undo.pdf))

</details>

### Câu 7

Gộp nhánh thì báo xung đột trong hàm tính tiền: một bên thêm thuế, một bên thêm miễn phí ship. Làm sao cho đúng?

- **A.** Giữ bản của main, vì main luôn đúng hơn
- **B.** Giữ bản mới commit gần đây nhất
- **C.** Xóa ba dòng dấu, để nguyên cả hai đoạn code chồng lên nhau
- **D.** Viết lại đoạn đó cho đủ cả hai ý, rồi chạy thử

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Hai yêu cầu đều cần có. Git chỉ biết hai bên sửa cùng chỗ, còn ghép thế nào cho đúng nghiệp vụ thì bạn phải quyết, rồi kiểm tra bằng test. ([Bài 02 trang 9](../slides/02-git-branching-and-undo.pdf))

</details>

### Câu 8

Một commit lỗi đã lên `main` trên GitHub, cả nhóm đã pull về. Gỡ nó bằng cách nào?

- **A.** `git reset --hard HEAD~1` rồi ép push
- **B.** `git commit --amend` rồi push
- **C.** `git revert` commit đó rồi push
- **D.** Xóa nhánh main và tạo lại

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Revert thêm một commit đảo ngược, không ai bị lệch lịch sử. Reset và amend viết lại lịch sử mà người khác đang dùng. ([Bài 02 trang 20](../slides/02-git-branching-and-undo.pdf))

</details>

### Câu 9

Bạn gõ nhầm `git reset --hard HEAD~2`. Lúc đó còn một file đang sửa dở, chưa add. Cứu được gì?

- **A.** Hai commit thì được, file sửa dở thì không
- **B.** Cứu được hết nhờ `git reflog`
- **C.** Không cứu được gì cả
- **D.** File sửa dở thì được, hai commit thì không

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Commit vẫn nằm trong kho, reflog cho bạn mã để lấy lại. Phần chưa từng add hay commit thì Git chưa hề lưu. ([Bài 02 trang 21](../slides/02-git-branching-and-undo.pdf))

</details>

### Câu 10

Bạn phát hiện token cloud nằm trong một commit đã push lên repo public từ 5 phút trước. Việc **đầu tiên**?

- **A.** Xóa dòng đó rồi commit và push tiếp
- **B.** Chuyển repo sang private
- **C.** Thu hồi token đó ngay
- **D.** Chạy `git filter-repo` để xóa khỏi lịch sử

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Máy quét nhặt key công khai rất nhanh. Chỉ thu hồi mới làm token hết tác dụng, các việc còn lại để sau. ([Bài 02 trang 23](../slides/02-git-branching-and-undo.pdf))

</details>

### Câu 11

Nhóm bốn người làm một web bán hàng tự vận hành, mỗi tuần deploy vài lần, chỉ có một bản đang chạy. Nên bắt đầu với cách nào?

- **A.** Git Flow đủ năm loại nhánh
- **B.** Mỗi người một nhánh sống lâu, cuối tháng gộp
- **C.** Mỗi môi trường một nhánh: dev, uat, prod
- **D.** GitHub Flow, nhánh ngắn và Pull Request

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Chỉ có một bản đang chạy và deploy thường xuyên thì không cần develop hay release. Nhánh ngắn cộng PR là đủ, sau này rút ngắn dần thành trunk-based. ([Bài 03 trang 8](../slides/03-git-team-workflows.pdf))

</details>

### Câu 12

Bạn được nhờ review một PR 1.500 dòng: vừa đổi định dạng cả thư mục, vừa sửa cách tính thuế. Góp ý nào có ích nhất?

- **A.** Ghi LGTM vì CI đã xanh
- **B.** Nhờ tách phần định dạng ra PR riêng
- **C.** Chỉ đọc 200 dòng đầu rồi duyệt
- **D.** Yêu cầu viết lại từ đầu

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Đổi định dạng che mất vài dòng tính thuế thật sự cần đọc kỹ. Tách ra thì một PR lướt nhanh, một PR đọc cẩn thận. ([Bài 03 trang 12](../slides/03-git-team-workflows.pdf))

</details>

### Câu 13

Repo có file `CODEOWNERS` hợp lệ, nhưng PR sửa thư mục `/terraform/` vẫn gộp được khi chưa ai duyệt. Thiếu gì?

- **A.** Luật bắt buộc Code Owners duyệt trong ruleset
- **B.** File phải nằm ở thư mục gốc mới có tác dụng
- **C.** Mỗi thư mục phải có một file CODEOWNERS riêng
- **D.** CODEOWNERS chỉ dùng được với GitLab

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Riêng file này chỉ mời người vào review. Muốn chặn gộp thì bật Require review from Code Owners trong ruleset. ([Bài 03 trang 16](../slides/03-git-team-workflows.pdf))

</details>

### Câu 14

Từ bản `v1.4.2` có thêm hai commit `fix` và một commit `feat`, không phá tương thích. Bản tiếp theo là số nào?

- **A.** v1.4.3
- **B.** v1.4.5
- **C.** v1.5.0
- **D.** v2.0.0

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Có tính năng mới thì tăng số giữa, số cuối về 0. Không cộng theo số lượng commit. ([Bài 03 trang 19](../slides/03-git-team-workflows.pdf))

</details>

### Câu 15

An thêm hook quét secret vào `.githooks/pre-commit` và đẩy lên. Bình clone về, commit file chứa key mà hook không chạy. Vì sao?

- **A.** Hook chỉ chạy trên Linux
- **B.** Bình chưa bật `core.hooksPath` trên máy mình
- **C.** Hook chỉ chạy lúc push, không chạy lúc commit
- **D.** GitHub xóa hook khi nhận push

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Git không tự bật hook sau khi clone, để tránh chạy code lạ. Mỗi người phải bật một lần, và CI vẫn phải quét lại vì hook luôn bỏ qua được. ([Bài 03 trang 24](../slides/03-git-team-workflows.pdf))

</details>

## Bạn đang ở đâu?

| Số câu đúng | Nên làm gì tiếp |
|---|---|
| 13 đến 15 | Sẵn sàng sang Module 6 về CI/CD. Repo `shop-api` đã có sẵn PR và ruleset để gắn pipeline vào. |
| 9 đến 12 | Mở lại các trang ghi cạnh câu sai, đọc lướt là đủ. |
| Dưới 9 | Xem lại sơ đồ ba vùng ở [Bài 01 trang 11](../slides/01-git-fundamentals.pdf) và bảng sửa sai ở [Bài 02 trang 18](../slides/02-git-branching-and-undo.pdf), rồi làm lại Lab 2. |

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
