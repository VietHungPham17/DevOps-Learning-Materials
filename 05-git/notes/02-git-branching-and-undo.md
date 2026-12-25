# Bài 02: Nhánh, gộp và sửa sai trong Git

> Xem bản trình chiếu có sơ đồ đầy đủ: [02-git-branching-and-undo.pdf](../slides/02-git-branching-and-undo.pdf) | Thực hành: [Lab & Quiz](../labs/01-03-git-lab-quiz.md) | [Mục lục Module 5](../README.md)

Biết nhánh là gì thì gộp không còn đáng sợ. Biết cách quay lại thì cứ mạnh dạn thử. Phần lớn “tai nạn Git” đều cứu được, miễn là bạn đã commit, và bài này chỉ cho bạn cách cứu.

## 1. Nhánh và hai kiểu gộp

*Slide trang 3 đến 6*

### Nhánh chỉ là một con trỏ

Tạo một nhánh rồi mở file của nó ra xem:

```bash
git switch -c ma-giam-gia
cat .git/refs/heads/ma-giam-gia
```

```text
4528f5c52b9e47a9b0ebbf8120d9b10e28486b71
```

Cả nhánh chỉ có vậy: 40 ký tự mã commit và một dấu xuống dòng. Từ đó suy ra ba điều:

- Tạo nhánh không chép code, nên rẻ. Hãy tạo mới cho mỗi việc.
- Commit mới làm nhánh **đang đứng** nhích lên. Nhánh khác đứng yên.
- Xóa nhánh chỉ là xóa con trỏ. Commit vẫn còn một thời gian.

### Năm lệnh đủ dùng mỗi ngày

| Việc | Lệnh | Nên biết |
|---|---|---|
| Tạo nhánh và sang luôn | `git switch -c ma-giam-gia` | Rẽ ra từ chỗ đang đứng, nên về main và pull trước |
| Sang nhánh có sẵn | `git switch main` | Đang sửa dở mà bị cản thì commit hoặc stash trước |
| Xem các nhánh | `git branch -vv` | Dấu `*` là nhánh đang đứng |
| Xóa nhánh đã gộp | `git branch -d ma-giam-gia` | Chưa gộp thì Git từ chối, `-D` là ép xóa |
| Dọn nhánh đã bị xóa trên GitHub | `git fetch --prune` | Không đụng nhánh trên máy |

> [!NOTE]
> Tài liệu cũ hay dùng `git checkout` cho cả chuyển nhánh lẫn bỏ thay đổi trong file, rất dễ nhầm. Từ Git 2.23 hai việc này tách ra: `switch` để đổi nhánh, `restore` để lấy lại file.

### Fast-forward và merge commit

Đứng ở nhánh **nhận**, gọi tên nhánh cần gộp:

```bash
git switch main
git merge ma-giam-gia
```

| Tình huống | Git làm gì |
|---|---|
| main chưa có commit nào mới kể từ lúc rẽ nhánh | **Fast-forward:** dời con trỏ main lên, không tạo commit |
| Cả hai bên đều có commit mới | Tạo **merge commit** có hai cha |

`git merge --no-ff` luôn tạo merge commit. Nhờ đó còn dấu vết “mấy commit này thuộc cùng một tính năng”, gỡ ra cũng gọn. Khi ấy `git log --oneline --first-parent` chỉ hiện các lần gộp vào main.

## 2. Xung đột và rebase

*Slide trang 7 đến 12*

### Vì sao có xung đột

Git so ba bản: bản của bạn, bản của họ và gốc chung. Chỗ nào chỉ một bên sửa thì Git tự lấy. Cả hai bên cùng sửa một chỗ, và sửa khác nhau, thì Git dừng lại hỏi bạn. Xung đột không phải lỗi.

> [!WARNING]
> Không xung đột chưa chắc là đúng. An đổi tên một hàm ở file này, Bình gọi tên cũ ở file kia: Git gộp êm, chương trình vẫn hỏng. Gộp xong phải chạy test.

Cách giảm xung đột tốt nhất: nhánh ngắn ngày, commit nhỏ, kéo main về thường xuyên.

### Giải xung đột từng bước

File `don_hang.py` ngay sau khi `git merge` báo CONFLICT:

```text
def tinh_tien(gia, so_luong):
<<<<<<< HEAD
    return round(gia * so_luong * THUE) + PHI_SHIP
=======
    tam_tinh = gia * so_luong
    phi = 0 if tam_tinh >= 500000 else PHI_SHIP
    return tam_tinh + phi
>>>>>>> mien-phi-ship
```

1. Phần giữa `<<<<<<<` và `=======` là bản của nhánh đang đứng (main). Phần còn lại là bản của nhánh được gộp vào.
2. Gõ `git status` để biết còn file nào, ở mục **both modified**.
3. Viết lại đoạn đó cho đúng ý **cả hai**, xóa hết ba dòng dấu. Không rõ thì hỏi người viết.
4. Chạy thử hoặc chạy test.
5. `git add don_hang.py` rồi `git commit`.

Kết quả sau khi giữ cả thuế lẫn miễn phí ship:

```python
def tinh_tien(gia, so_luong):
    tam_tinh = gia * so_luong
    phi = 0 if tam_tinh >= 500000 else PHI_SHIP
    return round(tam_tinh * THUE) + phi
```

Rối quá thì gõ `git merge --abort`, mọi thứ về như trước khi gộp. Muốn thấy thêm bản gốc chung ngay trong file, bật một lần:

```bash
git config --global merge.conflictStyle zdiff3
```

### Rebase chép commit của bạn lên đầu main

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  branch ma-giam-gia
  commit id: "C"
  commit id: "D"
  checkout main
  commit id: "E"
```

Với hình trên, rebase tạo bản mới của C và D nằm sau E, rồi dời nhánh sang đó. Vì cha đã đổi nên hai commit có **mã mới**.

```bash
git switch ma-giam-gia
git fetch
git rebase origin/main
```

Có xung đột thì sửa file, `git add`, rồi `git rebase --continue`. Muốn thôi thì `git rebase --abort`. Hai điểm khác với merge:

- Xung đột được hỏi theo **từng commit**, không gom một lần.
- Trong lúc rebase, phần `HEAD` là bản của **main**, phần dưới là commit của bạn. Ngược với lúc merge.

### Quy tắc vàng

**Đừng rebase thứ người khác đang dùng.** An rebase nhánh chung rồi ép push, Bình pull về sẽ có hai bản của cùng một việc.

| | Merge | Rebase |
|---|---|---|
| Lịch sử | Giữ nguyên, có điểm gộp | Thẳng hàng, dễ đọc, nhưng đã viết lại |
| Nên dùng khi | Đưa nhánh vào main, hoặc nhánh nhiều người làm | Nhánh của riêng bạn, trước khi mở Pull Request |

### rebase -i: dọn commit nháp

Trước khi cho người khác xem, gộp các commit “wip”, “sửa lại” vào chỗ của chúng:

```bash
git rebase -i main
```

Git mở một danh sách. Sửa chữ đầu dòng, lưu rồi đóng:

```text
pick 0f687cd # Thêm báo cáo doanh thu
fixup 8c5348b # wip
fixup 64a6baa # sửa lại
pick 1dd6e4f # Thêm test cho báo cáo
```

| Chữ | Tác dụng |
|---|---|
| `fixup` | Gộp vào commit phía trên, bỏ lời nhắn |
| `squash` | Gộp vào commit phía trên, giữ cả hai lời nhắn |
| `reword` | Giữ nội dung, sửa lời nhắn |
| `drop` | Bỏ hẳn commit. Xóa cả dòng cũng vậy |

Danh sách này xếp cũ ở trên, mới ở dưới, ngược với `git log`.

> [!TIP]
> Sửa bổ sung cho một commit cũ? `git commit --fixup` kèm mã commit đó, rồi `git rebase -i --autosquash main`. Git tự xếp đúng chỗ.

## 3. Ba công cụ hay dùng

*Slide trang 13 đến 16*

### cherry-pick: chỉ lấy bản vá

Khách đang chạy bản 1.4, còn main đã có nhiều tính năng mới. Bạn chỉ muốn mang một bản vá sang:

```bash
git switch release-1.4
git cherry-pick -x 71be1e4
```

`-x` ghi thêm dòng `(cherry picked from commit ...)` vào lời nhắn, nửa năm sau vẫn biết nguồn gốc. Đừng dùng cherry-pick để đồng bộ hai nhánh hằng ngày, vì cùng một thay đổi sẽ nằm ở hai commit khác mã.

### stash: cất tạm việc đang dở

```bash
git stash push -u -m "đổi phí ship"
git switch main
```

Làm xong việc gấp thì quay lại lấy ra:

```bash
git switch mien-phi-ship
git stash list
git stash pop
```

`-u` cất cả file mới tạo. Thiếu nó, file chưa theo dõi vẫn nằm lại. Stash không lên GitHub, và để lâu thì chẳng ai nhớ bên trong có gì. Việc dở quá một ngày nên commit vào nhánh riêng.

### tag: dán nhãn cố định lên bản phát hành

```bash
git tag -a v1.4.0 -m "Bản phát hành 1.4.0"
git push origin v1.4.0
git tag -n
```

`-a` lưu kèm người tạo, ngày và lời ghi. `git push` thường không gửi tag, phải gọi tên. Cần dựng lại đúng code khách đang chạy thì `git switch --detach v1.4.0`.

> [!WARNING]
> Tag đã công bố thì đừng dời sang commit khác. Người đã tải bản cũ sẽ không biết, và hai máy cùng ghi v1.4.0 lại chạy hai thứ khác nhau. Sai thì phát hành v1.4.1.

## 4. Sửa sai

*Slide trang 17 đến 24*

### Tìm đúng dòng của bạn

| Tình huống | Lệnh | Có mất gì không |
|---|---|---|
| Bỏ phần sửa chưa add trong một file | `git restore app.py` | **Mất hẳn phần sửa đó** |
| Lỡ add nhầm file | `git restore --staged app.py` | Không |
| Commit vừa rồi thiếu file, sai lời nhắn | `git commit --amend` | Không, nhưng commit đổi mã |
| Bỏ commit cuối, giữ lại phần sửa | `git reset --soft HEAD~1` | Không |
| Commit nhầm vào main, chưa push | `git switch -c nhanh-moi` rồi `git branch -f main origin/main` | Không, commit sang nhánh mới |
| Đã push, giờ muốn gỡ | `git revert` kèm mã commit | Không, lịch sử dài thêm một commit |
| Mất commit, xóa nhầm nhánh | `git reflog` rồi `git branch cuu-ho` kèm mã | Lấy lại được |

> [!TIP]
> Trước khi thử lệnh lạ, tạo một nhánh tạm ở chỗ đang đứng: `git branch du-phong`. Có nó thì lúc nào cũng quay về được.

### Ba kiểu reset

| Lệnh | Lịch sử | Staging | File trên đĩa |
|---|---|---|---|
| `git reset --soft HEAD~1` | Lùi | Giữ | Giữ |
| `git reset HEAD~1` (mixed) | Lùi | Bỏ | Giữ |
| `git reset --hard HEAD~1` | Lùi | Bỏ | **Bỏ** |

Trước khi gõ `--hard`, chạy `git status`. Còn phần chưa commit thì commit tạm hoặc stash, vì đó là thứ Git **không** cứu được. Muốn dọn cả file chưa theo dõi thì `git clean -n` để xem trước, rồi mới `git clean -f`.

### Đã push rồi thì revert

```bash
git revert d6081fe
git push
```

Revert tạo một commit làm ngược lại, nên không ai bị lệch lịch sử. Gỡ một merge commit thì thêm `-m 1` để giữ phía main. Sau này muốn đưa tính năng đó trở lại, hãy revert chính cái revert.

Quy ước dễ nhớ: chưa ai có commit đó thì sửa lịch sử thoải mái. Đã chia sẻ rồi thì chỉ thêm, không bớt.

### reflog cứu commit tưởng đã mất

```bash
git reflog
```

```text
c80c8db HEAD@{0}: reset: moving to HEAD~2
d6081fe HEAD@{1}: commit: Thêm thanh toán QR
0298005 HEAD@{2}: commit: Thêm giỏ hàng
c80c8db HEAD@{3}: commit: Thêm trang sản phẩm
```

Dòng ngay trước lúc lỡ tay là chỗ cần quay về. Đặt một nhánh vào đó trước, xem lại, rồi mới gộp:

```bash
git branch cuu-ho d6081fe
git log --oneline cuu-ho
git merge cuu-ho
```

Reflog chỉ có **trên máy đã làm**, giữ các commit mồ côi khoảng 30 ngày, và không cứu phần chưa commit.

### Cần ép push thì dùng force-with-lease

Bạn vừa rebase hoặc amend nhánh của riêng mình, đã push trước đó. Lúc này mới cần ép:

```bash
git push --force-with-lease
```

Lệnh này từ chối nếu trên GitHub có commit mà máy bạn chưa biết. Cái bẫy là vừa fetch xong mà push ngay thì Git coi như bạn đã xem hết, và ghi đè luôn. Thêm `--force-if-includes` để kiểm tra kỹ hơn. Trên main thì không bao giờ ép.

### Lỡ đẩy mật khẩu lên

1. **Đổi hoặc thu hồi ngay**, trong vài phút đầu. Mật khẩu cũ phải vô dụng.
2. Xem log: đã có ai dùng nó chưa.
3. Bỏ khỏi code, đọc từ secret manager hoặc biến môi trường.
4. Dọn lịch sử, chỉ khi thật cần.
5. Bật quét secret trước khi commit và khi push, xem Bài 03.

Xóa file rồi commit lại không giải quyết gì, vì bản cũ vẫn nằm trong lịch sử. Khi phải dọn thật (dữ liệu khách hàng chẳng hạn), cài công cụ `git-filter-repo` rồi làm trên một bản clone mới:

```bash
git filter-repo --sensitive-data-removal \
  --invert-paths --path config/prod.env
git push --force --mirror origin
```

> [!WARNING]
> filter-repo đổi mã mọi commit từ chỗ bị sửa trở đi, nên cả nhóm phải clone lại. Bản fork và trang cũ GitHub còn lưu thì phải nhờ GitHub Support.

### bisect: tìm commit gây lỗi bằng cách chia đôi

Có script kiểm tra thì Git tự làm hết. Script thoát mã 0 là tốt, từ 1 tới 127 là lỗi, riêng 125 là bỏ qua commit này.

```bash
git bisect start
git bisect bad
git bisect good v1.0
git bisect run bash thu-gia.sh
git bisect reset
```

Không có script thì tự thử, rồi gõ `git bisect good` hoặc `git bisect bad` sau mỗi lần. Một nghìn commit chỉ cần khoảng 10 lần thử. Luôn kết thúc bằng `reset`, nếu không bạn sẽ kẹt ở detached HEAD.

## Những điều đáng nhớ

1. **Nhánh chỉ là con trỏ.** Tạo, xóa thoải mái. Commit mới là thứ có thật.
2. **Rebase tạo commit mới.** Chỉ dùng trên nhánh chưa ai khác làm cùng.
3. **Chưa push thì reset, push rồi thì revert.** Đã chia sẻ thì chỉ thêm, không bớt.
4. **Đã commit là gần như cứu được.** `git reflog`, đặt nhánh, rồi từ từ xem.

## Câu hỏi tự kiểm tra

1. Vì sao sau rebase phải ép push?
2. Lỡ gõ `reset --hard`, thứ gì cứu được và thứ gì không?
3. Lỡ đẩy token lên repo public, vì sao xóa file ở commit sau là chưa đủ?

**Tiếp theo:** làm Lab 2, phòng cấp cứu, trong [Lab & Quiz](../labs/01-03-git-lab-quiz.md). Sau đó sang [Bài 03: Làm việc nhóm với Git](03-git-team-workflows.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
