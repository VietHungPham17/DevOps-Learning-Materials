# Bài 04: Quản lý gói phần mềm

> Xem bản trình chiếu có sơ đồ đầy đủ: [04-package-management.pdf](../slides/04-package-management.pdf) | Thực hành: [Lab & Quiz](../labs/03-05-cli-package-bash-lab-quiz.md) | [Mục lục Module 2](../README.md)

Cài, nâng cấp, giữ phiên bản và gỡ sạch phần mềm trên Ubuntu và Rocky Linux, mà không làm hỏng server.

Ví dụ đi suốt bài: máy `lab01` cần nginx đứng trước `shop-api`, đúng phiên bản và luôn được vá lỗi.

## 1. Gói, repo và dependency

*Slide trang 3 đến 7*

### Trong một gói có gì

Gói là một file nén, đuôi `.deb` trên Ubuntu và `.rpm` trên Rocky, có kèm lý lịch và chỉ dẫn cài đặt.

| Bên trong gói | Khi cài sẽ thành |
|---|---|
| Lý lịch: tên, phiên bản, loại CPU, cần gói nào | Một dòng trong sổ ghi của máy |
| Các file đã biên dịch | Chương trình ở `/usr/sbin`, thư viện ở `/usr/lib` |
| File cấu hình mẫu | File trong `/etc`, được đánh dấu để không bị ghi đè |
| Script cài đặt | Tạo user, đăng ký dịch vụ với systemd |

Nhờ có sổ ghi, máy biết từng file thuộc về gói nào, nên gỡ ra sạch và nâng cấp được. Gói chứa file đã biên dịch nên phải đúng loại CPU: `amd64` (Rocky ghi `x86_64`) hoặc `arm64` (Rocky ghi `aarch64`).

### Vì sao cài từ repo

**Repo** (repository) là kho gói đặt trên web, do Ubuntu, Rocky hoặc một hãng phần mềm trông coi. Danh mục của repo được ký bằng khóa bí mật, và máy bạn có sẵn khóa công khai để kiểm tra.

```mermaid
flowchart LR
  A[Ubuntu đóng gói<br>và ký] --> B[Repo<br>danh mục kèm SHA256]
  B --> C[apt kiểm chữ ký<br>của danh mục]
  C --> D[apt tải gói<br>so SHA256]
  D --> E[Khớp hết<br>mới cài]
```

Khi có lỗ hổng, họ đưa bản vá lên repo và bạn chạy một lệnh là xong. File tải lẻ thì chẳng ai nhắc bạn.

> [!WARNING]
> Gặp hướng dẫn `curl ... | sudo bash` nghĩa là bạn đang cho một trang web chạy lệnh tùy ý bằng quyền root. Hãy tải script về, đọc qua rồi mới chạy, hoặc tìm xem hãng đó có repo không.

### Hai họ distro, mỗi họ hai tầng công cụ

| | Ubuntu, Debian | Rocky Linux, AlmaLinux, RHEL |
|---|---|---|
| Tầng trên, hiểu repo và dependency | `apt` | `dnf` |
| Tầng dưới, hiểu từng file gói | `dpkg` | `rpm` |

Cài, gỡ, nâng cấp đều làm ở tầng trên. Tầng dưới dùng để hỏi sổ ghi của máy. Có sẵn một file `.deb` trong tay thì vẫn nên để tầng trên cài: `sudo apt install ./ten-goi.deb`, nhớ dấu `./`.

### Dependency

Cài `nginx` thì máy kéo theo `nginx-common`, thư viện nén, thư viện mã hóa. Các gói dùng chung thư viện nên tiết kiệm ổ đĩa, và vá `libssl` một lần là mọi chương trình được vá. Mặt trái: hai gói đòi hai phiên bản khác nhau của cùng một thư viện thì không cài chung được.

```bash
apt depends nginx                   # Ubuntu
dnf repoquery --requires nginx      # Rocky
sudo apt install -s nginx           # -s: chạy thử, không cài thật
```

> [!TIP]
> Đọc danh sách máy in ra trước khi bấm `y`. Lệnh cài mà lại đòi **gỡ** hàng loạt gói khác thì dừng lại xem đã.

## 2. Dùng hằng ngày

*Slide trang 8 đến 12*

### Bảng tra

| Việc cần làm | Ubuntu, Debian | Rocky Linux, AlmaLinux |
|---|---|---|
| Tìm gói | `apt search nginx` | `dnf search nginx` |
| Xem thông tin | `apt show nginx` | `dnf info nginx` |
| Cài | `sudo apt install nginx` | `sudo dnf install nginx` |
| Có bản mới nào không | `sudo apt update` rồi `apt list --upgradable` | `dnf check-upgrade` |
| Nâng cấp mọi thứ | `sudo apt upgrade` | `sudo dnf upgrade` |
| Gỡ | `sudo apt remove nginx` | `sudo dnf remove nginx` |
| Dọn gói không ai cần nữa | `sudo apt autoremove` | `sudo dnf autoremove` |
| Các phiên bản đang có | `apt policy nginx` | `dnf list --showduplicates nginx` |

Trong script nên dùng `apt-get`, vì đầu ra của `apt` có thể đổi giữa các bản. Lệnh `yum` trên Rocky chỉ là tên khác của `dnf`.

### update khác upgrade

- `apt update` chỉ làm mới **danh mục** trong máy. Chưa có gói nào được cài.
- `apt upgrade` mới tải và cài bản mới, dựa trên danh mục đó.
- `dnf` tự làm mới danh mục khi nó đã cũ. Muốn ép làm mới ngay thì thêm `--refresh`.

> [!WARNING]
> Trong `dnf`, `update` là tên cũ của `upgrade`, tức là cài bản mới thật. Quen tay từ Ubuntu gõ `dnf update -y` trên server Rocky là nâng cấp cả máy đấy.

### Từ một file lạ, truy ra gói

| Câu hỏi | Ubuntu | Rocky |
|---|---|---|
| File này của gói nào? | `dpkg -S /usr/sbin/nginx` | `rpm -qf /usr/sbin/nginx` |
| Gói này đặt file ở đâu? | `dpkg -L nginx-common` | `rpm -ql nginx-core` |
| Cài chưa, bản nào? | `dpkg -l nginx` | `rpm -q nginx` |
| File của gói có bị sửa không? | `dpkg -V nginx-common` | `sudo rpm -V nginx-core` |
| Lệnh chưa có nằm trong gói nào? | `apt-file search bin/dig` | `dnf provides '*/bin/dig'` |

Kết quả `S.5....T.  c /etc/nginx/nginx.conf` đọc là: kích thước, nội dung và giờ sửa đã khác bản gốc, `c` là file cấu hình. File cấu hình đổi là chuyện thường. File trong `/usr/sbin` mà đổi thì đáng lo.

### Gỡ cho sạch

| Lệnh trên Ubuntu | Chương trình | File trong /etc | Dependency thừa |
|---|---|---|---|
| `apt remove nginx` | Gỡ | **Giữ lại** | Giữ lại |
| `apt purge nginx` | Gỡ | Xóa file của gói | Giữ lại |
| Thêm `--autoremove` | | | Gỡ luôn |

Trên Rocky, `dnf remove` gỡ luôn dependency thừa. File cấu hình bạn đã sửa được đổi tên thành `.rpmsave`.

Lỡ gỡ nhầm thì xem lịch sử rồi quay lại:

```bash
apt history-list                 # Ubuntu 26.04
sudo apt history-undo 12
dnf history                      # Rocky
sudo dnf history undo 12
```

> [!WARNING]
> Gỡ PostgreSQL thường không xóa database, nhưng `purge` có thể hỏi và xóa nếu bạn đồng ý. Luôn backup trước khi gỡ thứ có dữ liệu.

## 3. Repo ngoài và phiên bản

*Slide trang 13 đến 18*

### Mỗi repo một khóa

Cách cũ `apt-key` bỏ mọi khóa vào một chùm chung, khóa nào cũng mở được mọi repo. Khóa của một hãng bị lộ là kẻ xấu ký được cả gói `openssl` giả. Vì vậy `apt-key` đã bị gỡ khỏi các bản Debian, Ubuntu mới. Bây giờ mỗi repo khai báo khóa riêng bằng `Signed-By`.

### Thêm repo trên Ubuntu

Lấy khóa về và xem fingerprint, so với số ghi trên trang chủ của hãng:

```bash
sudo curl -fsSL -o /etc/apt/keyrings/nginx.asc https://nginx.org/keys/nginx_signing.key
gpg --show-keys /etc/apt/keyrings/nginx.asc
```

Tạo file `/etc/apt/sources.list.d/nginx.sources`:

```text
Types: deb
URIs: https://nginx.org/packages/ubuntu
Suites: resolute
Components: nginx
Signed-By: /etc/apt/keyrings/nginx.asc
```

`Suites` là tên mã của bản Ubuntu, xem bằng `lsb_release -cs`. Ghi sai là gặp lỗi 404. Sau đó áp dụng, phải thấy thêm dòng từ `nginx.org`:

```bash
sudo apt update && apt policy nginx
```

### Thêm repo trên Rocky

Tạo file `/etc/yum.repos.d/nginx.repo`:

```ini
[nginx-stable]
name=nginx stable
baseurl=https://nginx.org/packages/centos/$releasever/$basearch/
enabled=1
gpgcheck=1
gpgkey=https://nginx.org/keys/nginx_signing.key
```

- `gpgcheck` luôn là 1. Đặt 0 là tắt kiểm chữ ký.
- Lần cài đầu, `dnf` hiện fingerprint và hỏi có tin không. So với số trên trang chủ rồi mới bấm `y`.
- `$releasever` và `$basearch` được `dnf` tự điền, ví dụ `10` và `aarch64`.

EPEL là kho bổ sung hay gặp nhất, do cộng đồng Fedora làm:

```bash
sudo dnf config-manager --set-enabled crb
sudo dnf install epel-release
```

> [!NOTE]
> Trước khi thêm repo nào, hỏi ba câu: có phải của chính hãng làm ra phần mềm không, còn cập nhật không, và distro đã có sẵn bản đủ dùng chưa.

### Ghim phiên bản

```bash
# Ubuntu
sudo apt-mark hold nginx         # giữ yên
apt-mark showhold                # đang giữ gì
sudo apt-mark unhold nginx       # thả ra

# Rocky
sudo dnf install python3-dnf-plugin-versionlock
sudo dnf versionlock add nginx
dnf versionlock list
sudo dnf versionlock delete nginx
```

Nên ghim khi nâng cấp cần có kế hoạch, như database, Kubernetes, Docker. Cái giá là bản vá bảo mật của gói đó cũng bị chặn theo, nên hãy ghi lại lý do và ngày sẽ xem lại.

Khi nâng cấp, Ubuntu có thể báo gói bị giữ lại dù bạn không ghim. Đó là do Ubuntu phát hành dần từng đợt máy (phased updates), cứ chờ vài ngày.

### Module và stream trên Rocky

| | Rocky 8, 9 | Rocky 10 |
|---|---|---|
| Chọn phiên bản bằng | Module: `dnf module enable nodejs:22` | Tên gói: `nodejs24`, `postgresql18` |
| Xem có gì | `dnf module list nodejs` | `dnf list --available 'nodejs*'` |

RHEL 10 và Rocky 10 không phát hành module nào. Hướng dẫn viết cho bản 8, 9 có `module enable` thì trên bản 10 bạn bỏ bước đó, tìm gói có số phiên bản trong tên.

## 4. Ngoài repo, bảo trì và gỡ lỗi

*Slide trang 19 đến 24*

### snap, flatpak, AppImage

Ba loại này tự mang theo thư viện riêng, nên chạy được trên nhiều distro, đổi lại tốn ổ đĩa và phải tự vá từng cái.

| | snap | flatpak | AppImage |
|---|---|---|---|
| Hay gặp ở | Có sẵn trên Ubuntu | App desktop | Một file, tải về là chạy |
| Cập nhật | Tự động | `flatpak update` | Tự bạn tải file mới |
| Dùng trên server? | Được, ví dụ certbot | Hầu như không | Không nên |

Trên server, ưu tiên theo thứ tự: repo của distro, repo chính hãng, container, rồi mới tới các loại này.

### Biên dịch từ mã nguồn

Các bước là tải mã, `./configure`, `make`, `sudo make install`. Làm được, nhưng từ đó bạn phải tự theo dõi lỗ hổng và làm lại từ đầu mỗi khi có bản vá. Chỉ nên làm khi cần một tùy chọn mà gói có sẵn không bật, hoặc chưa có gói cho distro và CPU của bạn.

### Để máy tự cài bản vá

Ubuntu thường đã bật sẵn. Kiểm tra bằng:

```bash
systemctl status apt-daily-upgrade.timer
sudo unattended-upgrade --dry-run -v
```

Rocky thì tự bật. Sửa `upgrade_type = security` trong `/etc/dnf/automatic.conf` nếu chỉ muốn bản vá bảo mật:

```bash
sudo dnf install dnf-automatic
sudo systemctl enable --now dnf-automatic-install.timer
```

| Loại máy | Cách làm |
|---|---|
| Máy lab, máy nhỏ | Cho cài tự động |
| Nhóm server | Staging cài trước vài ngày, ổn rồi mới tới production, từng máy một |
| Database, máy đơn lẻ | Chỉ tải sẵn và báo, người trực cài trong khung giờ đã hẹn |

### Vá xong phải khởi động lại dịch vụ

`apt upgrade` thay file thư viện trên ổ đĩa, nhưng nginx đang chạy vẫn giữ thư viện cũ trong RAM. Phải restart thì bản vá mới có tác dụng.

```bash
sudo needrestart -r l            # Ubuntu: chỉ liệt kê dịch vụ cần restart
cat /run/reboot-required         # Ubuntu: có file này là cần reboot

sudo dnf install dnf-utils       # Rocky
sudo needs-restarting -s         # dịch vụ nào
sudo needs-restarting -r         # có cần reboot không
```

### Lỗi hay gặp

| Máy báo | Vì sao | Làm gì |
|---|---|---|
| `Could not get lock /var/lib/dpkg/lock` | Có lệnh cài khác đang chạy | Chờ vài phút. **Đừng** xóa file lock |
| `404 Not Found` | Danh mục cũ, hoặc sai tên bản | `sudo apt update`, rồi xem lại dòng Suites |
| `dpkg was interrupted` | Lần cài trước bị ngắt giữa chừng | `sudo dpkg --configure -a` |
| `unmet dependencies` | Cài bằng `dpkg -i`, hoặc trộn repo | `sudo apt --fix-broken install` |
| `NO_PUBKEY`, `is not signed` | Thiếu khóa, sai Signed-By | Tải lại khóa, kiểm tra file đọc được |
| `GPG check FAILED` (Rocky) | Khóa đổi, hoặc gói bị can thiệp | Lấy khóa từ trang chính thức. Đừng dùng `--nogpgcheck` |
| `nothing provides ... needed by` | Thiếu repo phụ như CRB | Bật CRB, xem lại repo có hỗ trợ bản này |
| `No space left on device` | Đầy `/` hoặc `/boot` | `df -h`, rồi `sudo apt autoremove` |

> [!TIP]
> Đọc từ **dòng lỗi đầu tiên**, thường bắt đầu bằng `E:` hoặc `Error:`. Những dòng sau phần lớn là hậu quả của nó.

## Những điều đáng nhớ

1. **Repo trước, file lẻ sau cùng.** Có chữ ký, có người vá, gỡ ra được.
2. **`apt update` chưa cài gì cả.** Nó chỉ làm mới danh mục. Trên `dnf` thì khác.
3. **Mỗi repo một khóa.** Dùng `Signed-By` và `gpgcheck=1`, không dùng `apt-key`.
4. **Ghim thì phải hẹn ngày thả.** Gói bị ghim cũng không nhận bản vá bảo mật.

## Câu hỏi tự kiểm tra

1. Vì sao vừa vá OpenSSL xong vẫn phải restart nginx?
2. Muốn biết file `/usr/bin/curl` thuộc gói nào thì gõ gì, trên Ubuntu và trên Rocky?

**Tiếp theo:** làm Lab 2 trong [Lab & Quiz Bài 03-05](../labs/03-05-cli-package-bash-lab-quiz.md), rồi sang [Bài 05: Trình soạn thảo văn bản và Bash Scripting](05-text-editors-and-bash-scripting.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
