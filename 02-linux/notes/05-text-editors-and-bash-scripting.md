# Bài 05: Trình soạn thảo văn bản và Bash Scripting

> Xem bản trình chiếu có sơ đồ đầy đủ: [05-text-editors-and-bash-scripting.pdf](../slides/05-text-editors-and-bash-scripting.pdf) | Thực hành: [Lab & Quiz](../labs/03-05-cli-package-bash-lab-quiz.md) | [Mục lục Module 2](../README.md)

Sửa được file cấu hình qua SSH mà không làm sập dịch vụ, rồi viết hai script nhỏ làm thay việc bạn vẫn gõ tay.

Cuối bài, bạn có `backup.sh` biết tự xoay vòng và `kiem-tra.sh` xem sức khỏe máy, cả hai chạy theo lịch.

## 1. Sửa file trên server

*Slide trang 3 đến 7*

### nano: mở ra là gõ được

Gõ `nano app.env` để mở, file chưa có thì nano tạo mới. Bảng phím luôn nằm ở cuối màn hình, dấu `^` nghĩa là giữ phím Ctrl.

| Phím | Việc |
|---|---|
| Ctrl+O, Enter | Lưu |
| Ctrl+X | Thoát |
| Ctrl+W | Tìm chữ |
| Ctrl+K, Ctrl+U | Cắt cả dòng, dán |

`nano -l` hiện số dòng, tiện khi máy báo lỗi ở dòng 42. Bản cài tối giản của Rocky có thể chưa có nano, cài bằng `sudo dnf install nano`.

### vim: ba chế độ

```mermaid
flowchart LR
  I[Insert<br>gõ chữ như bình thường] -- Esc --> N[Normal<br>phím là lệnh]
  N -- "i, a, o" --> I
  N -- "dấu :" --> C[Dòng lệnh<br>:wq, :q!]
  C -- Esc --> N
```

Đi đúng một vòng: gõ `vim app.env`, bấm `i` rồi sửa chữ, bấm Esc, gõ `:wq` và Enter.

| Nhóm | Lệnh |
|---|---|
| Đi lại | `gg` đầu file, `G` cuối file, `:42` tới dòng 42 |
| Tìm và thay | `/listen` tìm chữ, `n` tới chỗ kế tiếp, `:%s/cũ/mới/g` thay hết |
| Sửa | `dd` cắt cả dòng, `yy` chép dòng, `p` dán xuống dưới |
| Cứu nguy | `u` hoàn tác, `:wq` lưu và thoát, `:q!` bỏ hết và thoát |

- Lạc ở đâu cũng bấm Esc hai lần để về Normal.
- Màn hình đứng im? Có thể bạn vừa bấm Ctrl+S. Bấm Ctrl+Q.
- Muốn luyện, gõ `vimtutor`, làm khoảng 30 phút.

> [!TIP]
> Git và `crontab -e` tự mở editor mặc định. Muốn là nano, thêm `export EDITOR=nano` vào cuối `~/.bashrc`.

### Sửa cấu hình mà không làm sập dịch vụ

Năm bước, lần nào cũng vậy: chép lại, sửa, kiểm cú pháp, nạp lại, xem kết quả.

```bash
sudo cp -a /etc/nginx/nginx.conf{,.bak-$(date +%F)}
sudoedit /etc/nginx/nginx.conf
sudo nginx -t && sudo systemctl reload nginx
```

- `sudoedit` chép file ra chỗ tạm, bạn sửa bằng quyền của mình, lưu xong mới chép về. Editor không chạy bằng root.
- `visudo` dành riêng cho `/etc/sudoers`. Sai cú pháp là nó không cho lưu, nhờ vậy bạn không tự khóa mình khỏi sudo.

> [!WARNING]
> Sửa cấu hình SSH từ xa thì giữ nguyên phiên đang mở, mở cửa sổ thứ hai để thử đăng nhập. Vào được rồi mới đóng phiên cũ.

## 2. Script đầu tiên

*Slide trang 8 đến 13*

### Từ file chữ thành lệnh

```bash
#!/usr/bin/env bash
# Chào, cho biết máy đã chạy bao lâu
ten=$(hostname)
echo "Đây là máy $ten"
uptime -p
```

Dòng đầu là **shebang**, cho biết file này do bash đọc. `$(...)` chạy một lệnh và lấy kết quả làm giá trị. Lưu thành `xin-chao.sh`, cho phép chạy, rồi chạy:

```bash
chmod u+x xin-chao.sh
./xin-chao.sh
```

> [!NOTE]
> Lỗi `/usr/bin/env: 'bash\r': No such file or directory` là do file được lưu trên Windows, mỗi dòng dư một ký tự ẩn. Sửa bằng `sed -i 's/\r$//' xin-chao.sh`.

### PATH: máy tìm lệnh ở đâu

Gõ tên trần thì shell tìm lần lượt trong các thư mục của biến `PATH`, thấy ở đâu thì dừng ở đó. Không thấy thì báo `command not found`.

```bash
sudo install -m 755 backup.sh /usr/local/bin/
type backup.sh
```

`install` vừa chép vừa đặt quyền. Script của riêng bạn thì để ở `~/bin` hoặc `~/.local/bin`. Đừng thêm dấu chấm (thư mục đang đứng) vào `PATH`, vì ai đó có thể đặt một file tên `ls` trong `/tmp` để bạn chạy nhầm.

### Biến và dấu nháy

```bash
ten="shop api"          # KHÔNG có dấu cách quanh =
echo "$ten"             # shop api
echo "${ten}_cu"        # shop api_cu
so=$((7 + 1))           # tính số nguyên
export MOI_TRUONG=lab   # cho chương trình con thấy
```

Luôn đặt biến trong dấu nháy kép. Với `file="bao cao.txt"`, lệnh `rm $file` xóa hai file `bao` và `cao.txt`, còn `rm "$file"` xóa đúng một file. Nháy đơn thì để nguyên chữ, không thay giá trị.

> [!WARNING]
> Mật khẩu thì đừng viết thẳng vào script, vì script thường được đưa lên Git. Để trong một file quyền 600 ngoài repo, hoặc nhận qua biến môi trường.

### Tham số

```bash
nguon=${1:?Thiếu thư mục nguồn}   # thiếu thì in câu này và dừng
dich=${2:?Thiếu thư mục đích}
giu=${3:-7}                       # không truyền thì lấy 7
```

| Biến có sẵn | Là gì |
|---|---|
| `$1`, `$2` | Tham số theo thứ tự |
| `$#` | Có mấy tham số |
| `"$@"` | Tất cả tham số, giữ nguyên từng cái |
| `$?` | Mã thoát của lệnh vừa chạy |

### if

```bash
dung=$(df --output=pcent / | tail -n 1 | tr -dc 0-9)
if (( dung >= 85 )); then
  echo "CẢNH BÁO: ổ / đã dùng $dung%"
else
  echo "Ổn: $dung%"
fi
```

| Hỏi gì | Viết |
|---|---|
| File thường có tồn tại? | `[[ -f $file ]]` |
| Thư mục có tồn tại? | `[[ -d $dir ]]` |
| Chuỗi rỗng? | `[[ -z $ten ]]` |
| Hai chuỗi giống nhau? | `[[ $a == "$b" ]]` |
| So sánh số | `(( so > 10 ))` |

`if` dùng được với mọi lệnh, vì nó chỉ nhìn mã thoát: `if grep -q ERROR app.log; then ...`.

## 3. Vòng lặp, hàm và lỗi

*Slide trang 14 đến 20*

### for, while, case

```bash
for f in logs/*.log; do
  [[ -e $f ]] || continue       # không có file nào thì bỏ qua
  gzip "$f"
done

lan=0
while ! curl -fsS localhost:8080/health; do
  (( ++lan < 10 )) || exit 1    # luôn đếm số lần thử
  sleep 3
done
```

`case "$1" in start) ... ;; stop) ... ;; *) ... ;; esac` rẽ theo giá trị. Nhánh `*)` bắt mọi thứ còn lại.

Đừng viết `for f in $(ls *.log)`. Tên file có dấu cách sẽ bị cắt đôi, trong khi `for f in *.log` vừa ngắn hơn vừa đúng.

### Đọc file từng dòng

```bash
while read -r ten url; do
  [[ -z $ten || $ten == \#* ]] && continue
  if curl -fsS -m 5 -o /dev/null "$url"; then
    echo "OK    $ten"
  else
    echo "HỎNG  $ten ($url)"
  fi
done < dich-vu.txt
```

Đưa file vào ở cuối vòng lặp. Viết `cat file | while read ...` cũng chạy, nhưng biến bạn đếm bên trong sẽ mất khi vòng lặp kết thúc.

### Hàm và ghi log

```bash
log()  { printf '%s %s\n' "$(date '+%F %T')" "$*"; }
chet() { log "LỖI: $*" >&2; exit 1; }

[[ -d /srv/shop-api ]] || chet "không thấy /srv/shop-api"
log "Bắt đầu sao lưu"
```

Script cứ in ra màn hình. Ai chạy nó sẽ quyết định lưu ở đâu: cron thì chuyển vào file, systemd thì tự gom vào journal. Trong hàm, dùng `local` để biến không đè lên biến cùng tên ở ngoài.

### Mã thoát và set -euo pipefail

Lệnh nào xong cũng trả về một số: 0 là được, khác 0 là có chuyện. `127` là không tìm thấy lệnh, `126` là không có quyền chạy. CI/CD, systemd và Kubernetes đều nhìn con số này.

| Phần | Tác dụng | Không có nó thì |
|---|---|---|
| `-e` | Lệnh nào lỗi là script dừng | Lỗi trôi qua, các dòng sau vẫn chạy |
| `-u` | Dùng biến chưa đặt là lỗi | Gõ sai tên biến, bash âm thầm coi là rỗng |
| `-o pipefail` | Pipe lỗi ở khúc nào cũng tính là lỗi | `tar ... \| gzip` chỉ tính kết quả của gzip |

> [!WARNING]
> `cd /srv/kho-cu` lỗi mà script chạy tiếp tới `rm -rf ./*` thì xóa sạch thư mục đang đứng. Đây là lý do nên có `set -euo pipefail` ở đầu mọi script. Khi xóa theo biến, viết `rm -rf "${dir:?}"/*` để biến rỗng là dừng.

### trap: hẹn trước việc dọn dẹp

```bash
tam="$file.part"
trap 'rm -f "$tam"' EXIT
tar -czf "$tam" -C /srv shop-api
tar -tzf "$tam" > /dev/null      # đọc thử, hỏng thì dừng ở đây
mv "$tam" "$file"                # chỉ file đã kiểm tra mới mang tên thật
```

Dù script chạy xong, bị lỗi hay bạn bấm Ctrl+C, lệnh trong `trap` cũng chạy. Riêng `kill -9` và mất điện thì không.

## 4. Hai script dùng được thật

*Slide trang 21 đến 27*

### backup.sh có xoay vòng

Thứ tự quan trọng: nén vào file tạm, đọc thử, đổi tên, rồi mới xóa bản cũ. Đêm nay hỏng giữa chừng thì các bản cũ vẫn còn nguyên. Phần xóa bản thừa:

```bash
find "$dich" -maxdepth 1 -name "$ten-*.tar.gz" |
  sort -r | tail -n "+$((giu + 1))" |
  while IFS= read -r cu; do
    rm -- "$cu"
    log "Xóa bản cũ: $cu"
  done
```

Bản đầy đủ nằm ở Lab 3. Nhớ chép thêm bản backup sang máy khác, và thỉnh thoảng khôi phục thử. Database đang chạy thì phải dùng công cụ của nó, đừng nén thẳng thư mục dữ liệu.

### kiem-tra.sh

Script này hỏi ba câu: ổ đĩa, RAM, dịch vụ hỏng. Nó kiểm hết rồi mới kết luận, nên cố ý không dùng `set -e`. Mã thoát 1 báo cho công cụ khác biết là cần báo động.

```text
OK   Ổ / đã dùng 41%
OK   RAM đã dùng 63%
WARN Dịch vụ hỏng: shop-api.service
```

### Đặt lịch bằng cron

Gõ tay thì chạy, cron gọi thì lỗi? Vì cron chỉ có `PATH` ngắn là `/usr/bin:/bin`, không đọc `~/.bashrc`, và đứng ở thư mục nhà.

```text
30 2 * * * flock -n /tmp/backup.lock /usr/local/bin/backup.sh /srv/shop-api /backup >> /var/log/backup.log 2>&1
```

- Viết đường dẫn đầy đủ cho cả lệnh lẫn file, và chuyển kết quả vào file log.
- `flock -n`: lần trước chưa xong thì bỏ qua lần này.
- Dấu `%` trong crontab phải viết thành `\%`.

### Đặt lịch bằng systemd timer

File `/etc/systemd/system/backup.service`:

```ini
[Unit]
Description=Sao lưu shop-api
[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh /srv/shop-api /backup
```

File `/etc/systemd/system/backup.timer`:

```ini
[Timer]
OnCalendar=*-*-* 02:30
Persistent=true
[Install]
WantedBy=timers.target
```

Tên hai file phải giống nhau, chỉ khác đuôi. Bật **timer** chứ không bật service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
sudo systemctl start backup.service      # thử ngay
systemctl list-timers backup.timer
journalctl -u backup.service -n 20
```

### shellcheck

`bash -n` chỉ xem có đúng cú pháp không. `shellcheck` tìm những chỗ đúng cú pháp mà dễ sai, như thiếu dấu nháy hay `cd` lỗi mà vẫn chạy tiếp. `bash -x` chạy và in từng lệnh, dùng khi kết quả lạ. Cài bằng `sudo apt install shellcheck`, trên Rocky thì bật EPEL rồi `sudo dnf install ShellCheck`.

### Khi nào nên chuyển sang Python

| | Bash | Python |
|---|---|---|
| Hợp nhất với | Gọi các lệnh có sẵn, nối bằng pipe | Xử lý dữ liệu, gọi API, tính toán |
| JSON, YAML | Phải nhờ `jq`, `yq` | Có thư viện, viết tự nhiên |
| Viết test | Khó, ít người làm | Có pytest, làm được ngay |

Script dài quá khoảng 100 dòng, hoặc bạn đang dùng `sed`, `awk` để đọc JSON, thì nên nghĩ tới Python. Script 20 dòng đang chạy tốt thì cứ để yên.

## Những điều đáng nhớ

1. **Esc, rồi `:q!` và Enter.** Lối thoát khỏi vim, luôn luôn đúng.
2. **Kiểm cú pháp trước khi reload.** `nginx -t`, `sshd -t`, `visudo -c`.
3. **Biến nằm trong nháy kép.** Lỗi script phổ biến nhất, và dễ tránh nhất.
4. **`set -euo pipefail` ở đầu file.** Rồi chạy `shellcheck` trước khi đặt lịch.

## Câu hỏi tự kiểm tra

1. Vì sao phải nén vào file `.part` trước rồi mới đổi tên?
2. Script chạy tay thì được mà cron báo `command not found`, bạn xem gì đầu tiên?

**Tiếp theo:** làm Lab 3 và quiz trong [Lab & Quiz Bài 03-05](../labs/03-05-cli-package-bash-lab-quiz.md). [Bài 06: Dịch vụ hệ thống và dịch vụ mạng](06-system-services-network.md) nói kỹ về systemd và dịch vụ.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
