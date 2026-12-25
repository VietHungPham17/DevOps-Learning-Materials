# Bài 03: Dòng lệnh Linux

> Xem bản trình chiếu có sơ đồ đầy đủ: [03-linux-command-line.pdf](../slides/03-linux-command-line.pdf) | Thực hành: [Lab & Quiz](../labs/03-05-cli-package-bash-lab-quiz.md) | [Mục lục Module 2](../README.md)

Từ chỗ biết gõ `ls` tới chỗ mở một file log 3.000 dòng và chỉ ra được lỗi nằm ở đâu, bắt đầu lúc nào.

Ví dụ đi suốt bài là `shop-api`, một API bán hàng nhỏ chạy trên máy `lab01` và đang bị khách than phiền. Bạn đăng nhập bằng user `an`.

## 1. Đi lại và làm việc với file

*Slide trang 3 đến 8*

### Cây thư mục

Mọi thứ trong Linux nằm trên một cái cây, gốc là dấu `/`. Không có ổ C:, ổ D:. Cắm thêm ổ đĩa thì ổ đó được gắn vào một thư mục trên cây, ví dụ `/mnt/data`.

| Nhóm | Thư mục |
|---|---|
| Của người dùng | `/home/an` nhà của user an, `/root` nhà của root, `/tmp` đồ tạm, `/srv` dữ liệu cho dịch vụ |
| Chương trình, cấu hình | `/etc` file cấu hình, `/usr/bin` lệnh do repo cài, `/usr/local` lệnh bạn tự cài, `/boot` kernel và GRUB |
| Dữ liệu lớn dần | `/var/log` log hệ thống, `/var/lib` dữ liệu của dịch vụ, `/var/cache` file tải về để dành |
| Cửa sổ nhìn vào kernel | `/proc` tiến trình và RAM, `/sys` thiết bị, `/dev` ổ đĩa và `/dev/null` |

> [!TIP]
> Nhận một server lạ, hãy xem ba chỗ trước: `/etc` cho biết máy được cấu hình ra sao, `/var/log` cho biết vừa xảy ra chuyện gì, `/home` cho biết ai đang dùng.

### Đường dẫn

- **Bắt đầu bằng `/` là tuyệt đối.** Đứng ở đâu gõ cũng tới cùng một chỗ. Dùng trong script và cron.
- **Không có `/` ở đầu là tương đối.** Tính từ chỗ bạn đang đứng, hợp khi ngồi gõ tay.

```bash
pwd          # mình đang ở đâu?
cd ..        # lùi lên một cấp
cd ~         # về nhà, gõ cd không cũng được
cd -         # về lại chỗ vừa đứng
```

Phím **Tab** tự điền nốt tên. Bấm Tab mà không ra gì thì thường là sai đường dẫn.

### Tạo, chép, đổi tên, xóa

```bash
mkdir -p ~/shop-api/logs     # tạo luôn thư mục cha còn thiếu
touch ghi-chu.txt            # tạo file rỗng
cp -a config config.bak      # chép cả thư mục, giữ quyền và ngày giờ
mv -i ghi-chu.txt doc.txt    # đổi tên, hỏi trước nếu đích đã có

ls logs/*.old                # trước khi xóa: thay rm bằng ls để xem
rm -i logs/*.old             # hỏi từng file
rm -r config.bak             # xóa thư mục
```

> [!WARNING]
> Linux không có thùng rác. Cẩn thận nhất với `rm -rf` đi cùng biến hoặc dấu cách. `rm -rf /tmp/ cu`, dư một dấu cách, xóa cả `/tmp` rồi mới tới `cu`.

### Đọc file

| Lệnh | Dùng khi |
|---|---|
| `cat` | File ngắn, xem hết một lần |
| `less` | File dài. `/502` để tìm, `n` tới chỗ kế tiếp, `G` xuống cuối, `q` thoát |
| `head -n 3 access.log` | Xem định dạng của file |
| `tail -n 50 access.log` | Xem vừa xảy ra gì |
| `tail -F access.log` | Đứng chờ dòng mới, Ctrl+C để dừng |

Nên quen tay với `tail -F` chữ hoa. Mỗi đêm hệ thống đổi tên file log cũ và mở file mới. `-f` vẫn bám theo file cũ và đứng im, còn `-F` tự mở lại file mới.

### Quên lệnh thì hỏi chính cái máy đó

| Bạn đang cần | Gõ |
|---|---|
| Xem nhanh các tùy chọn | `ls --help` |
| Đọc hướng dẫn đầy đủ | `man ls` |
| Chỉ muốn vài ví dụ | `tldr tar` (phải cài thêm) |
| Không nhớ tên lệnh | `apropos partition` |
| Cách viết một file cấu hình | `man 5 crontab` |
| Lệnh này thật ra là gì | `type ls` |
| Lệnh đã gõ hôm trước | Ctrl+R rồi gõ vài chữ |

## 2. Quyền, user và sudo

*Slide trang 9 đến 14*

### Đọc một dòng ls -l

```text
-rw-r----- 1 shopapi dev 4812 Dec 25 09:41 app.env
```

| Phần | Nghĩa |
|---|---|
| `-` | Loại: `-` là file, `d` là thư mục |
| `rw-` | Chủ (`shopapi`) đọc và ghi được |
| `r--` | Người trong nhóm (`dev`) chỉ đọc được |
| `---` | Người khác không được gì |

Kernel xét theo thứ tự chủ, nhóm, người khác. Khớp ô nào thì dừng ở ô đó. Bị từ chối thì gõ `id` để biết mình là ai, rồi `ls -l` file và `ls -ld` thư mục chứa nó để so.

### Đổi quyền thành số

Đọc là 4, ghi là 2, chạy là 1. Cộng lại cho từng nhóm.

| Số | Thành chữ | Hay dùng cho |
|---|---|---|
| 600 | `rw-------` | SSH private key |
| 640 | `rw-r-----` | File cấu hình có mật khẩu |
| 644 | `rw-r--r--` | File bình thường |
| 755 | `rwxr-xr-x` | Script, thư mục bình thường |

```bash
chmod 640 app.env            # đặt lại toàn bộ
chmod u=rw,g=r,o= app.env    # cùng kết quả, viết bằng chữ
chmod u+x backup.sh          # chỉ thêm một quyền
chmod o-r app.env            # chỉ bớt một quyền
```

> [!WARNING]
> Thấy hướng dẫn nào bảo `chmod 777` thì dừng lại. Nó cho mọi user trên máy sửa file của bạn. Cách đúng là tìm ra ai cần quyền, rồi đổi chủ hoặc nhóm.

### Quyền trên thư mục

| | Trên file | Trên thư mục |
|---|---|---|
| r | Đọc nội dung | Liệt kê tên bên trong |
| w | Sửa nội dung | Tạo, đổi tên, **xóa** file bên trong |
| x | Chạy như một chương trình | Đi vào, đi xuyên qua |

- Xóa được file hay không là do quyền **w của thư mục** chứa nó, không phải quyền của file.
- nginx báo 403 dù file đã 644? Thường là một thư mục cha như `/home/an` chưa cho nginx đi xuyên qua.
- `umask` là phần quyền bị bớt đi khi tạo file mới. User thường trên Ubuntu hay có `0002`, cho ra file 664 và thư mục 775. Root có `0022`, cho ra 644 và 755. Gõ `umask 027` thì từ đó file mới là 640, thư mục mới là 750.

### User, nhóm và sudo

Tài khoản cho người thật, đăng nhập được:

```bash
sudo useradd -m -s /bin/bash binh
sudo passwd binh
sudo groupadd dev
sudo usermod -aG dev binh      # quên chữ a là mất hết các nhóm cũ
```

Tài khoản cho dịch vụ, không ai đăng nhập:

```bash
sudo useradd --system --shell /usr/sbin/nologin shopapi
sudo chown -R shopapi:dev /srv/shop-api
sudo chmod -R u=rwX,g=rX,o= /srv/shop-api   # X hoa: chỉ thêm x cho thư mục
```

Nhóm mới chỉ có hiệu lực từ lần đăng nhập sau. Thoát SSH rồi vào lại.

`sudo` cho mượn quyền root cho đúng một lệnh, và ghi lại ai đã chạy gì. `sudo -l` liệt kê những gì bạn được phép làm. `sudo -u shopapi ls /srv/shop-api` chạy thử bằng user của dịch vụ.

> [!NOTE]
> `sudo echo "x" > /etc/a.conf` vẫn bị từ chối, vì dấu `>` do shell của bạn mở file, không phải sudo. Viết thành `echo "x" | sudo tee /etc/a.conf`.

## 3. Từ log thô tới câu trả lời

*Slide trang 15 đến 22*

### Một đường vào, hai đường ra

Mỗi lệnh đọc từ stdin (0), in kết quả ra stdout (1), in lỗi ra stderr (2).

```bash
ls /etc > ds.txt                     # ghi đè file cũ
ls /opt >> ds.txt                    # ghi nối vào cuối
find / -name a.env 2>/dev/null       # bỏ phần lỗi
./backup.sh > chay.log 2>&1          # gộp cả hai, 2>&1 phải đứng sau >
```

> [!WARNING]
> Dấu `>` làm rỗng file đích trước khi lệnh chạy. Vì vậy `sort a.txt > a.txt` cho ra file rỗng.

### Đọc một dòng access log

```text
203.0.113.24 - - [25/Dec/2026:09:43:07 +0700] "POST /api/orders HTTP/1.1" 502 187 "-" "Mozilla/5.0"
```

`awk` cắt dòng theo khoảng trắng rồi đánh số từ 1: `$1` là IP, `$4` là giờ, `$7` là đường dẫn, `$9` là mã trạng thái, `$10` là số byte.

| Mã | Ý nghĩa | Xem ở đâu |
|---|---|---|
| 2xx | Thành công | Không cần làm gì |
| 4xx | Phía gọi sai | 401, 404 tăng vọt mới lo |
| 5xx | Phía mình hỏng | Log của ứng dụng |

Đừng chỉ `grep 502`, vì 502 có thể là số byte trả về. So đúng cột mới chắc: `awk '$9 == 502'`.

### Nối lệnh bằng pipe

```mermaid
flowchart LR
  A[access.log<br>3.000 dòng] --> B[awk<br>giữ đường dẫn bị lỗi 5xx]
  B --> C[sort<br>dòng giống nhau đứng cạnh]
  C --> D[uniq -c<br>gộp và đếm]
  D --> E[sort -rn<br>nhiều nhất lên đầu]
```

```bash
awk '$9 >= 500 {print $7}' access.log | sort | uniq -c | sort -rn
```

```text
     37 /api/orders
      9 /api/products/12
      9 /api/products
      6 /api/cart
      5 /health
      2 /api/login
```

`uniq` chỉ gộp các dòng đứng cạnh nhau, nên luôn phải `sort` trước. Khi tự dựng một chuỗi dài, gõ lệnh đầu rồi thêm `| head` để xem thử, đúng rồi mới nối lệnh tiếp theo.

### Tám lệnh lọc chữ

| Lệnh | Làm gì | Ví dụ |
|---|---|---|
| `grep` | Giữ dòng có chữ cần tìm, `-v` là bỏ | `grep -c ERROR app.log` |
| `wc -l` | Đếm số dòng | `wc -l access.log` |
| `cut` | Lấy cột theo ký tự ngăn cách | `cut -d: -f1 /etc/passwd` |
| `sort` | Xếp thứ tự, `-n` theo số, `-r` ngược | `sort -rn` |
| `uniq -c` | Gộp và đếm dòng trùng | `sort \| uniq -c` |
| `tr` | Đổi hoặc xóa từng ký tự | `tr -d '[]'` |
| `awk` | Tính theo cột, có điều kiện | `awk '$9 >= 500 {print $1, $7}'` |
| `sed` | Tìm và thay chữ trên từng dòng | `sed 's/203.0.113/x.x.x/' access.log` |

Bài lab sẽ dùng đúng các lệnh này để trả lời bốn câu hỏi: có bao nhiêu lỗi, ở đường dẫn nào, từ lúc nào tới lúc nào, và ngay trước đó có gì thay đổi.

### Tìm file và nén file

```bash
find /etc -name '*.conf'                       # để mẫu trong dấu nháy
find /var/log -type f -size +100M              # file lớn hơn 100 MB
find /etc -name '*.conf' -print0 | xargs -0 grep -l listen
find ~/shop-log -name '*.gz' -mtime +7 -delete # -delete phải đứng cuối
```

`xargs` biến danh sách thành tham số cho lệnh sau. Cặp `-print0` và `-0` giúp tên file có dấu cách không bị cắt đôi.

```bash
tar -czf logs.tar.gz logs/          # c: tạo
tar -tzf logs.tar.gz                # t: xem bên trong
tar -xzf logs.tar.gz -C /tmp        # x: bung ra
tar --zstd -cf logs.tar.zst logs/   # nhanh hơn, hợp với file lớn
```

Đọc log đã nén thì khỏi bung ra: `zcat`, `zless`, `zgrep`.

## 4. Tiến trình, lịch chạy và tài nguyên

*Slide trang 23 đến 28*

### Xem tiến trình

```bash
ps -eo pid,ppid,user,stat,%cpu,%mem,etime,cmd --sort=-%cpu | head -n 5
pgrep -a nginx         # tìm PID theo tên
top                    # P xếp theo CPU, M theo RAM, q thoát
```

Mỗi chương trình đang chạy là một tiến trình có số PID. Cột STAT: R đang chạy, S đang chờ, D kẹt chờ ổ đĩa, Z đã xong nhưng tiến trình cha chưa dọn. Cột ELAPSED cho biết đã chạy bao lâu, nên dịch vụ vừa khởi động lại là thấy ngay.

### Dừng cho đúng

| Lệnh | Tín hiệu | Chuyện gì xảy ra |
|---|---|---|
| `kill 4812` | SIGTERM | Xin dừng. Chương trình làm nốt việc dở, đóng kết nối, rồi thoát |
| `kill -9 4812` | SIGKILL | Kernel cắt ngay. File đang ghi có thể hỏng, file khóa còn sót lại |
| Ctrl+C | SIGINT | Dừng lệnh đang chạy trước mặt bạn |

Dùng `kill` thường trước, chờ khoảng 10 giây, không được mới `-9`. Dịch vụ do systemd quản lý thì đừng kill tay, hãy dùng `sudo systemctl stop shop-api`.

### Lệnh chạy lâu

- Đang chạy rồi mới nhớ ra: Ctrl+Z để tạm dừng, `bg` để chạy tiếp ở nền, `jobs` để xem, `fg` để gọi lại.
- Biết trước là lâu: `nohup ./backup.sh > chay.log 2>&1 &`.
- Làm việc dài qua SSH: gõ `tmux` để mở phiên, Ctrl+B rồi D để rời đi, `tmux attach` để quay lại.
- Thứ cần chạy mãi như `shop-api` thì phải là một dịch vụ systemd, ở Bài 06.

### cron và systemd timer

```text
30 2 * * 1-5 /usr/local/bin/backup.sh
```

Năm ô là phút, giờ, ngày, tháng, thứ. Dòng trên chạy lúc 2 giờ 30 sáng, thứ Hai tới thứ Sáu. Ô phút ghi `*/15` là cứ 15 phút một lần. Sửa bằng `crontab -e`, xem bằng `crontab -l`.

| | cron | systemd timer |
|---|---|---|
| Cách viết | Một dòng | Hai file nhỏ |
| Xem lần chạy tới | Không có sẵn | `systemctl list-timers` |
| Kết quả, lỗi | Tự chuyển vào file log | `journalctl -u backup` |
| Máy tắt đúng giờ chạy | Bỏ qua luôn | Chạy bù, nếu đặt `Persistent=true` |

> [!TIP]
> Xem múi giờ bằng `timedatectl` trước khi đặt lịch. Nhiều server để giờ UTC, 2:30 ở đó là 9:30 sáng Việt Nam.

### Máy chậm: xem bốn con số trước khi đoán

| Hỏi | Lệnh | Đáng lo khi |
|---|---|---|
| CPU quá tải? | `uptime`, `lscpu` | Load 15 phút cao hơn số CPU |
| Thiếu RAM? | `free -h` | Cột available còn dưới 10%, swap tăng dần |
| Đầy ổ đĩa? | `df -h`, `df -i` | Trên 85%. `df -i` 100% là hết chỗ cho file mới dù còn GB trống |
| Thư mục nào chiếm chỗ? | `sudo du -xh --max-depth=1 /var \| sort -h \| tail -n 5` | Một thư mục lớn bất thường |

> [!NOTE]
> Xóa file log 10 GB mà `df` vẫn báo đầy? Chương trình còn mở file đó nên chỗ chưa được trả lại. `sudo lsof +L1` chỉ ra ai đang giữ, khởi động lại dịch vụ đó là xong.

## Những điều đáng nhớ

1. **ls trước, rm sau.** Không có thùng rác, nên xem dấu `*` khớp với gì đã.
2. **ls -l trả lời Permission denied.** Ai là chủ, nhóm nào, thư mục cha có `x` không.
3. **`sort | uniq -c | sort -rn`** đếm được thứ gì xuất hiện nhiều nhất trong log.
4. **kill trước, kill -9 sau cùng.** Cho chương trình thời gian dọn dẹp.

## Câu hỏi tự kiểm tra

1. File có quyền 644 mà vẫn không đọc được thì nhìn vào đâu?
2. Vì sao phải `sort` trước `uniq`?
3. Dòng cron `0 3 * * 0` chạy lúc nào?

**Tiếp theo:** làm Lab 1 trong [Lab & Quiz Bài 03-05](../labs/03-05-cli-package-bash-lab-quiz.md), hoặc học tiếp [Bài 04: Quản lý gói phần mềm](04-package-management.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
