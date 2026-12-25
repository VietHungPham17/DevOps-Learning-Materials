# Bài 01: Tổng quan Hệ điều hành Linux

> Xem bản trình chiếu có sơ đồ đầy đủ: [01-linux-os-overview.pdf](../slides/01-linux-os-overview.pdf) | Thực hành: [Lab & Quiz](../labs/01-02-linux-os-install-lab-quiz.md) | [Mục lục Module 2](../README.md)

Bên trong Linux có gì, vì sao có nhiều bản Linux tới vậy, và nên bắt đầu từ bản nào. Bài này dành cho người chưa từng dùng Linux và chỉ cần đọc hiểu, sang [Bài 02](02-linux-installation.md) mới bắt tay cài.

## 1. Bên trong một hệ điều hành

*Slide trang 3 đến 7*

### Hệ điều hành đứng giữa ứng dụng và phần cứng

Không có hệ điều hành thì ứng dụng nào cũng phải tự viết code điều khiển CPU, RAM, ổ đĩa. Có hệ điều hành, ứng dụng chỉ cần nói "lưu file này", phần còn lại có người lo. Nó làm ba việc chính:

- **Chia phần.** Hàng trăm chương trình dùng chung vài nhân CPU và một thanh RAM mà không giẫm lên nhau.
- **Giữ ranh giới.** Một ứng dụng treo thì chỉ mình nó treo. Nó cũng không đọc trộm được bộ nhớ của ứng dụng khác.
- **Cho mượn đồ dùng chung.** File, mạng, tài khoản, đồng hồ: ứng dụng nào cũng dùng lại được.

### Linux xếp thành bốn tầng

```mermaid
flowchart TB
  A["Ứng dụng: nginx, PostgreSQL, Python, Docker"] -->|"System call"| C["Kernel: tiến trình, bộ nhớ, file, mạng, driver"]
  B["Shell và công cụ: bash, ls, systemd"] -->|"System call"| C
  C --> D["Phần cứng: CPU, RAM, ổ đĩa, card mạng"]
```

| Tầng | Việc chính | Thuộc về |
|---|---|---|
| Ứng dụng | Thứ bạn thật sự muốn chạy | User space |
| Shell và công cụ | Nhận lệnh, gọi chương trình | User space |
| Kernel | Chia tài nguyên, giữ trật tự | Kernel space |
| Phần cứng | Máy thật hoặc máy ảo | |

System call là cánh cửa duy nhất để đi từ user space xuống kernel.

> [!NOTE]
> Nói cho đúng thì "Linux" chỉ là phần kernel. Người ta quen gọi cả bộ là Linux.

### Một lệnh đơn giản cũng đi qua đủ các tầng

Bạn gõ `cat /etc/hostname` để xem tên máy. Chưa tới một giây, nhưng đủ năm bước:

1. bash tạo tiến trình chạy lệnh `cat`.
2. `cat` xin mở và đọc file qua system call `openat()`, `read()`.
3. Kernel kiểm tra: user này có quyền đọc file không?
4. Kernel tìm nội dung file, nhờ driver ổ đĩa.
5. `cat` in kết quả ra màn hình.

> [!TIP]
> Lỗi **Permission denied** đến từ bước 3: kernel từ chối, dù ổ đĩa vẫn bình thường. Hãy xem lại quyền trước khi nghi ngờ phần cứng.

### Từ lúc bật máy tới lúc đăng nhập

| Chặng | Làm gì | Nếu hỏng ở đây |
|---|---|---|
| 1. BIOS / UEFI | Kiểm tra phần cứng, tìm ổ để khởi động | Báo không tìm thấy ổ khởi động |
| 2. GRUB | Cho chọn kernel, nạp nó vào RAM | Dừng lại ở dấu nhắc `grub>` |
| 3. Kernel | Nhận phần cứng, gắn ổ gốc `/` | Hiện dòng chữ `Kernel panic` |
| 4. systemd | Bật lần lượt: mạng, SSH, ghi log | Rơi vào emergency mode |
| 5. Đăng nhập | Nhận user, mật khẩu rồi mở shell | Báo `Login incorrect` |

Máy hỏng ở chặng nào thì màn hình hiện dấu hiệu của chặng đó, nên nhớ thứ tự là biết cần tìm ở đâu. systemd luôn mang số 1 vì là chương trình đầu tiên kernel chạy.

## 2. Vì sao có nhiều bản Linux

*Slide trang 8 đến 15*

### Lịch sử gói trong sáu mốc

| Năm | Chuyện gì |
|---|---|
| 1969 | Unix ra đời ở Bell Labs, nhiều người dùng chung một máy |
| 1983 | Dự án GNU viết lại bộ công cụ kiểu Unix theo hướng tự do |
| **1991** | **Sinh viên Linus Torvalds đưa code của kernel Linux lên mạng** |
| 1993 | Slackware, Debian đóng gói cho dễ cài |
| 2008 | Điện thoại Android đầu tiên dùng kernel Linux |
| 2013 | Docker ra đời, dựa trên tính năng sẵn có của kernel |

### Mã nguồn mở đem lại gì cho người đi làm

- **Đọc được bên trong.** Gặp lỗi khó, bạn có thể lần tới tận dòng code gây ra nó.
- **Sửa và chia sẻ lại.** Ai cũng có thể lấy về, chỉnh theo nhu cầu và phát hành bản của mình. Nhờ vậy mới có hàng trăm distro.
- **Không trả tiền theo máy.** Dựng 1 hay 1.000 server Ubuntu đều không tốn phí bản quyền, rất hợp với cloud.

Nhưng mở không có nghĩa là muốn làm gì cũng được:

| Hay nghe nói | Thực tế |
|---|---|
| "Mã nguồn mở là miễn phí" | Phần lớn dùng không mất tiền, nhưng doanh nghiệp vẫn trả tiền để có người hỗ trợ. RHEL bán đúng thứ đó. |
| "Lấy về sửa rồi bán, khỏi hỏi ai" | Còn tùy giấy phép. Kernel Linux dùng GPL: khi phát hành bản đã sửa, bạn phải đưa kèm mã nguồn. |
| "Ai cũng sửa được nên kém an toàn" | Bản sửa phải qua người phụ trách duyệt. Nhiều người đọc thì lỗi cũng dễ lộ ra hơn. |
| "Linux không dính virus" | Linux vẫn có lỗ hổng và mã độc. Server vẫn cần cập nhật, đặt mật khẩu tốt và bật tường lửa. |

> [!TIP]
> Trước khi đưa một thư viện mã nguồn mở vào sản phẩm của công ty, hãy xem file `LICENSE` trong repo của nó.

### Distro là kernel cộng với một bộ đồ đi kèm

**Distribution** (gọi tắt là distro) là một bản Linux đã đóng gói sẵn để cài là dùng. Các distro chung phần lõi, khác nhau ở những thứ bao quanh:

| | Ubuntu | Rocky Linux | openSUSE Leap |
|---|---|---|---|
| Trình cài đặt | Subiquity | Anaconda | Agama |
| Quản lý gói | apt, file `.deb` | dnf, file `.rpm` | zypper, file `.rpm` |
| Kho phần mềm | Canonical | Dự án Rocky | Dự án openSUSE |
| Nhịp hỗ trợ | Bản LTS: 5 năm | Mỗi bản: khoảng 10 năm | Mỗi bản nhỏ: khoảng 2 năm |

### Ba nhánh lớn

- **Nhánh Debian:** Debian → Ubuntu → Linux Mint. Kali Linux cũng tách ra từ Debian.
- **Nhánh Red Hat:** Fedora → CentOS Stream → RHEL → Rocky Linux, AlmaLinux.
- **Nhánh SUSE:** openSUSE Tumbleweed → SUSE Linux Enterprise → openSUSE Leap.

Ngoài ba nhánh này, bạn sẽ hay gặp **Alpine**: rất nhỏ, thường dùng làm nền cho container image.

Khác nhánh thì khác vài lệnh và vài cái tên:

| | Debian, Ubuntu | RHEL, Rocky, AlmaLinux | SUSE, openSUSE |
|---|---|---|---|
| Cài phần mềm | `apt install nginx` | `dnf install nginx` | `zypper install nginx` |
| Định dạng gói | `.deb` | `.rpm` | `.rpm` |
| Nhóm được dùng sudo | `sudo` | `wheel` | `wheel` |
| Tên dịch vụ SSH | `ssh` | `sshd` | `sshd` |
| Tường lửa quen dùng | ufw | firewalld | firewalld |
| Hay gặp ở | Cloud, startup, container | Ngân hàng, doanh nghiệp lớn | Doanh nghiệp chạy SAP |

> [!TIP]
> Máy báo `apt: command not found`? Lệnh không sai, chỉ là hướng dẫn đó viết cho nhánh khác. Đổi sang `dnf` là chạy.

### CentOS Linux đã dừng, đừng cài mới nữa

- **31/12/2021:** CentOS Linux 8 hết hỗ trợ.
- **30/06/2024:** CentOS Linux 7 hết hỗ trợ. Từ đó không còn bản vá bảo mật miễn phí.

Ở công ty lâu năm bạn vẫn có thể gặp CentOS 7. Lệnh trên đó gần giống Rocky Linux, chỉ khác là dùng `yum`. Máy mới thì chọn Rocky Linux hoặc AlmaLinux, máy cũ thì nên có kế hoạch chuyển đi.

> [!WARNING]
> CentOS **Stream** vẫn còn, nhưng là bản chạy trước RHEL để thử thay đổi. Nó không thay được vị trí của CentOS Linux trên production.

### Để học, chọn bản còn được hỗ trợ lâu

| Bản | Phiên bản mới nhất | Hỗ trợ tới | Hợp với ai |
|---|---|---|---|
| Ubuntu LTS | 26.04 LTS | 2031 | Người mới bắt đầu. Nhiều tài liệu nhất, có sẵn trên mọi cloud. |
| Rocky Linux | 10 (bản 9 vẫn dùng tốt) | 2035 (bản 9: 2032) | Người sẽ làm ở nơi dùng RHEL, hoặc cần thay CentOS. |
| AlmaLinux | 10 (bản 9 vẫn dùng tốt) | 2035 (bản 9: 2032) | Như Rocky. Bản 10 còn có riêng một bản cài cho CPU đời cũ. |
| Fedora | 45 | 2027 | Người thích thử cái mới. Không hợp để học vận hành server. |

*Số liệu phiên bản cập nhật tháng 12/2026.*

**LTS** là viết tắt của Long Term Support. Ubuntu ra bản LTS hai năm một lần vào tháng 4 và hỗ trợ 5 năm, các bản xen giữa chỉ được 9 tháng. Chưa biết chọn gì thì lấy Ubuntu LTS.

## 3. Desktop, Server và Cloud

*Slide trang 16 đến 20*

### Server là Linux đã bỏ đi phần giao diện đồ họa

| | Ubuntu Desktop | Ubuntu Server |
|---|---|---|
| Chạy gì ở trên cùng | Trình duyệt, bộ Office | nginx, PostgreSQL, ứng dụng của bạn |
| Giao diện (GNOME, Wayland) | Có | Không cài |
| Dịch vụ nền | systemd | systemd, thêm sshd để quản lý từ xa |
| Kernel | Linux | Linux, giống hệt |
| Cấu hình nên có | 6 GB RAM, 25 GB ổ đĩa | Từ 1,5 GB RAM, 4 GB ổ đĩa |

Trên Linux, màn hình đồ họa chỉ là vài chương trình chạy thêm. Bỏ đi thì phần còn lại vẫn chạy bình thường, và lệnh học trên bản Desktop đem sang bản Server dùng y như cũ. Con số cho bản Server là mức khởi điểm, chưa tính ứng dụng.

**GNOME** gọn, ít nút, là mặc định của Ubuntu, Fedora Workstation và RHEL. **KDE Plasma** có thanh tác vụ ở dưới, gần với Windows và chỉnh được gần như mọi thứ. Chọn cái nào cũng không ảnh hưởng tới việc học DevOps.

### Vì sao server chỉ cần dòng lệnh

- **Nhẹ hơn.** Không tốn vài GB RAM để vẽ cửa sổ mà chẳng ai nhìn.
- **Ít chỗ để tấn công.** Bớt giao diện là bớt hàng trăm gói cần theo dõi và vá.
- **Quản lý từ xa dễ.** Dòng lệnh chỉ gửi chữ qua mạng, nên mạng chậm vẫn làm được.
- **Lặp lại được.** Lệnh lưu thành script, đưa vào Git và chạy trên 100 máy.

> [!NOTE]
> Lý do cuối quan trọng nhất với DevOps: **thứ gì gõ được bằng lệnh thì tự động hóa được**. Dockerfile, script deploy hay pipeline CI/CD phần lớn là lệnh Linux được viết ra file.

### Container chạy ở đâu thì ở đó có kernel Linux

- **Trên server Linux:** các container dùng chung kernel của chính máy đó, dù image là Ubuntu, Debian hay Alpine.
- **Trên laptop Windows hoặc macOS:** có một máy ảo Linux chạy ngầm, và container dùng kernel của máy ảo đó.

Docker dùng namespaces và cgroups, hai tính năng của kernel Linux, để tách và giới hạn từng container. Vì vậy khi container bị tắt đột ngột do hết bộ nhớ hay không ghi được file, thứ cần xem là bộ nhớ, quyền và tiến trình.

Phần lớn máy ảo thuê trên AWS, Azure, Google Cloud cũng chạy Linux. Kubernetes, Ansible, Prometheus đều được viết cho Linux trước.

## 4. Shell và Terminal

*Slide trang 21 đến 23*

- **Terminal** là cửa sổ, chỉ lo hiện chữ và nhận phím. Ví dụ: Windows Terminal, iTerm2, GNOME Terminal.
- **Shell** là người nghe lệnh: đọc dòng bạn gõ, tìm đúng chương trình rồi chạy. Phổ biến nhất trên server là bash, macOS dùng zsh.

> [!WARNING]
> Khi SSH vào server, bạn vẫn gõ trên terminal của laptop, nhưng shell nghe lệnh lại nằm trên server. Trước khi xóa thứ gì, hãy nhìn tên máy ở đầu dòng.

### Đọc dấu nhắc lệnh

```text
an@lab01:~$ ls -l /etc
```

| Phần | Nghĩa |
|---|---|
| `an` | User đang đăng nhập |
| `lab01` | Tên máy |
| `~` | Thư mục hiện tại (`~` là thư mục nhà của bạn) |
| `$` | User thường. Nếu là `#` thì bạn đang là root |
| `ls` | Lệnh: làm gì |
| `-l` | Tùy chọn: làm kiểu nào |
| `/etc` | Đối số: làm với cái gì |

### Năm lệnh đầu tiên

Năm lệnh này chỉ xem, không đổi gì trên máy. Trên máy lạ, chúng cũng là những lệnh nên chạy trước tiên.

```bash
whoami                 # tôi đang là user nào
hostname               # máy này tên gì
pwd                    # đang đứng ở thư mục nào
ls -l                  # ở đây có những file gì
cat /etc/os-release    # đây là distro nào
```

> [!WARNING]
> Thấy dấu `#` thay cho `$` ở cuối dấu nhắc tức là bạn đang là **root**, làm được mọi thứ, kể cả làm hỏng máy. Hãy chậm lại một nhịp.

## Những điều đáng nhớ

1. **Kernel là phần lõi.** Nó chia CPU, RAM, ổ đĩa và quyết định ai được làm gì.
2. **Distro là kernel cộng đồ đi kèm.** Khác nhau ở cách cài phần mềm và thời gian hỗ trợ.
3. **Hai nhánh cần biết trước.** Debian/Ubuntu dùng apt, họ RHEL dùng dnf.
4. **CentOS Linux đã dừng.** Máy mới thì chọn Ubuntu LTS, Rocky Linux hoặc AlmaLinux.
5. **Server không cần giao diện.** Nhẹ hơn, ít lỗ hổng hơn, và dễ tự động hóa.
6. **Shell khác terminal.** Terminal hiện chữ, shell nhận lệnh rồi nhờ kernel làm.

## Câu hỏi tự kiểm tra

1. Ứng dụng muốn đọc một file thì phải nhờ tới tầng nào?
2. Vì sao Ubuntu và Rocky Linux dùng lệnh cài phần mềm khác nhau?
3. Công ty vẫn còn server CentOS 7. Rủi ro nằm ở đâu?
4. Vì sao server thường không cài GNOME hay KDE?
5. Dấu nhắc kết thúc bằng `#` cho bạn biết điều gì?

**Tiếp theo:** [Bài 02: Cài đặt Môi trường Thực hành Linux](02-linux-installation.md). Hãy xem trước ba thứ: máy bạn có bao nhiêu RAM, còn trống bao nhiêu ổ đĩa, và CPU là Intel/AMD hay Apple Silicon.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
