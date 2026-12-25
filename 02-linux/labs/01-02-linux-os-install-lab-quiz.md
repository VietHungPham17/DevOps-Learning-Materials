# Lab & Quiz: Linux, Bài 01 và Bài 02

> Bản in khổ A4: [01-02-linux-os-install-lab-quiz.pdf](01-02-linux-os-install-lab-quiz.pdf) | Xem lại bài giảng: [Bài 01](../notes/01-linux-os-overview.md), [Bài 02](../notes/02-linux-installation.md) | [Mục lục Module 2](../README.md)

Làm xong phần này, bạn có một máy Linux chạy được, SSH vào được, và một bản sạch để quay về khi lỡ tay. Các bài sau đều dùng lại chính máy này.

| Phần | Nội dung | Thời gian |
|---|---|---|
| Lab 1 | Dựng máy Linux và chụp snapshot sạch | 30 đến 60 phút |
| Lab 2 | Xem thông tin hệ thống và SSH từ máy thật | 30 phút |
| Quiz | 12 câu trắc nghiệm, bấm vào từng câu để mở đáp án | 15 phút |

## Lab 1. Dựng máy Linux của bạn

**Mục tiêu:** có một máy tên `lab01` chạy Ubuntu LTS hoặc Rocky Linux, vào được Internet, có user và mật khẩu của riêng bạn.

### Chọn một đường, chỉ cần làm một

| Đường | Hợp với | Làm phần nào |
|---|---|---|
| A. ISO trên VirtualBox | Windows, Linux, Mac Intel | Mục A, rồi bước 1 đến 4 |
| B. Ảnh dựng sẵn | Như trên, khi muốn có máy nhanh | Mục B, rồi bước 1 đến 4 |
| C. WSL2 | Windows 10, 11, máy cấu hình yếu | Mục C, rồi bước 4 |
| D. Multipass hoặc UTM | Mac Apple Silicon (M1 trở đi) | Mục D, rồi bước 4 |

Có thời gian thì nên chọn đường A, vì bạn sẽ thấy trọn quá trình cài một hệ điều hành.

### Trước khi bắt đầu

- [ ] Ổ đĩa còn trống ít nhất 30 GB, và đã cắm sạc nếu dùng laptop.
- [ ] Đường A, B: đã cài VirtualBox bản mới nhất, và đã bật ảo hóa trong BIOS/UEFI.
- [ ] Đường A: đã tải ISO từ trang chính thức, đúng loại CPU, đã so mã SHA-256.

### Mục A. Cài từ ISO

- Tạo máy ảo tên `lab01`: 2 vCPU, 2048 MB RAM, ổ 20 GB. Bỏ chọn **Unattended Installation**.
- Mở máy, chọn cài đặt. Phần ổ đĩa để mặc định, dùng toàn bộ ổ đĩa ảo.
- **Ubuntu Server:** tạo user, rồi nhớ đánh dấu ô **Install OpenSSH server**.
- **Rocky Linux:** chọn Minimal Install, bật mạng, tạo user và cho user quyền quản trị.
- Cài xong thì khởi động lại. Nếu lại thấy màn hình cài đặt, hãy tháo file ISO ra.

### Mục B. Dùng ảnh dựng sẵn

- Tải ảnh loại VirtualBox (VDI) 64-bit, giải nén file `.7z`.
- Tạo máy ảo tên `lab01`, 2 vCPU, 2048 MB RAM (bản có giao diện thì 4096 MB). Ở mục ổ đĩa, chọn dùng ổ có sẵn rồi trỏ tới file `.vdi`.
- Giữ mạng ở **NAT**. Mở máy, đăng nhập bằng tài khoản ghi trên trang tải.
- Đổi mật khẩu và tạo lại vân tay SSH **trước khi** chuyển sang Bridged.

Trong cửa sổ máy ảo, chạy riêng từng lệnh đổi mật khẩu, vì mỗi lệnh sẽ dừng lại hỏi bạn:

```bash
passwd
```

```bash
sudo passwd root
```

Sau đó đặt tên máy, tạo lại vân tay SSH và khởi động lại:

```bash
sudo hostnamectl set-hostname lab01
sudo rm /etc/ssh/ssh_host_*
sudo ssh-keygen -A
sudo reboot
```

### Mục C. WSL2

Mở PowerShell bằng quyền Administrator:

```powershell
wsl --install
```

Khởi động lại Windows khi được yêu cầu, rồi mở Ubuntu, đặt user và mật khẩu. Kiểm tra lại, cột VERSION phải là 2:

```powershell
wsl -l -v
```

### Mục D. Multipass (hoặc UTM)

Trong Terminal của macOS, dựng máy:

```bash
multipass launch lts --name lab01 --cpus 2 --memory 2G --disk 20G
```

Rồi vào máy:

```bash
multipass shell lab01
```

Muốn tự cài từ đầu thì dùng UTM: tạo máy mới kiểu Virtualize, gắn ISO bản ARM64, sau đó làm như mục A.

### Các bước tiếp theo

#### Bước 1. Đặt chế độ mạng (chỉ đường A, B)

Ở nhà thì tắt máy ảo, vào Settings, Network, chọn **Bridged Adapter** và đúng card mạng đang dùng. Ở nơi Wi-Fi chặn máy lạ thì giữ NAT, và thêm luật port forwarding:

| Host IP | Host Port | Guest Port |
|---|---|---|
| `127.0.0.1` | `2222` | `22` |

#### Bước 2. Kiểm tra mạng (chỉ đường A, B)

Lệnh đầu cho biết IP, lệnh sau thử đi ra Internet. Ghi IP lại, Lab 2 sẽ cần.

```bash
ip -brief address
ping -c 3 ubuntu.com
```

#### Bước 3. Cập nhật hệ thống (chỉ đường A, B)

Đường C và D thì không bắt buộc. Ubuntu:

```bash
sudo apt update && sudo apt upgrade -y
```

Rocky Linux, AlmaLinux:

```bash
sudo dnf upgrade -y
```

#### Bước 4. Chụp bản gốc sạch

Tắt máy bằng `sudo poweroff`, rồi làm **trên máy thật** theo cách của bạn.

VirtualBox (hoặc mục Snapshots, nút Take):

```bash
VBoxManage snapshot lab01 take goc-sach
```

Multipass:

```bash
multipass stop lab01
multipass snapshot -n goc-sach lab01
```

WSL2:

```powershell
wsl --export Ubuntu goc-sach.tar
```

| Cách | Quay lại khi cần |
|---|---|
| VirtualBox | Mục Snapshots, nút Restore |
| Multipass | `multipass restore lab01.goc-sach` |
| WSL2 | `wsl --import` với một tên mới |
| UTM | Chụp bằng Clone, khi cần thì mở bản đã Clone |

> [!NOTE]
> Đường C: tên sau `--export` phải khớp cột NAME của lệnh `wsl -l -v`, có thể là Ubuntu hoặc Ubuntu-26.04. Trên Windows, nếu máy báo không tìm thấy `VBoxManage`, cứ dùng giao diện của VirtualBox.

### Tự kiểm tra Lab 1

- [ ] Đăng nhập được bằng user của bạn, mật khẩu không phải là mật khẩu mặc định.
- [ ] `sudo whoami` in ra `root`.
- [ ] `ping -c 3 ubuntu.com` có phản hồi.
- [ ] Danh sách snapshot (hoặc bản sao) có một bản tên `goc-sach`.

## Lab 2. Xem máy có gì và SSH từ máy thật

**Mục tiêu:** biết năm lệnh xem thông tin một máy lạ, và ngồi ở máy thật mà điều khiển được máy ảo. Đây là việc bạn sẽ lặp lại mỗi khi nhận một server mới.

### Bước 1. Chạy năm lệnh xem thông tin

Mở lại máy, đăng nhập, rồi chạy từng dòng. Tất cả đều chỉ đọc, không thay đổi gì.

```bash
uname -a               # kernel và loại CPU
cat /etc/os-release    # distro và phiên bản
lscpu                  # CPU
free -h                # RAM
df -h                  # ổ đĩa
```

### Bước 2. Ghi lại câu trả lời

| Câu hỏi | Tìm ở đâu |
|---|---|
| Distro và phiên bản? | `os-release`, dòng PRETTY_NAME |
| Phiên bản kernel? | `uname -a`, cụm số thứ ba |
| Mấy CPU, kiến trúc gì? | `lscpu`, dòng CPU(s) và Architecture |
| RAM còn dùng được? | `free -h`, cột available, không phải free |
| Ổ gốc đã dùng bao nhiêu %? | `df -h`, dòng có Mounted on là `/` |

### Bước 3. Xác nhận SSH đang chờ kết nối

Kết quả cần có dòng LISTEN:

```bash
sudo ss -tlnp | grep :22
```

Nếu trống, cài và bật dịch vụ. Ubuntu, kể cả WSL2:

```bash
sudo apt install -y openssh-server && sudo systemctl enable --now ssh
```

Rocky Linux, AlmaLinux:

```bash
sudo dnf install -y openssh-server && sudo systemctl enable --now sshd
```

### Bước 4. Kết nối từ máy thật

Mở PowerShell hoặc Terminal **trên máy thật**. Chọn khối ứng với cách của bạn, thay `an` và IP cho đúng.

VirtualBox dùng Bridged, hoặc UTM:

```bash
ssh an@192.168.1.25
```

VirtualBox dùng NAT và port forwarding:

```bash
ssh -p 2222 an@127.0.0.1
```

WSL2:

```bash
ssh an@localhost
```

Lần đầu, gõ `yes` để ghi nhớ máy này, rồi nhập mật khẩu.

**Nếu dùng Multipass:** máy này chỉ nhận SSH key, không nhận mật khẩu. Trên macOS, tạo key trước. Nếu được hỏi có ghi đè không, trả lời `n` và dùng key cũ.

```bash
ssh-keygen -t ed25519
```

Gửi phần công khai của key vào máy ảo, rồi xem IP:

```bash
multipass transfer ~/.ssh/id_ed25519.pub lab01:khoa.pub
multipass exec lab01 -- bash -c 'cat ~/khoa.pub >> ~/.ssh/authorized_keys'
multipass info lab01
```

Kết nối, thay `IP-VUA-XEM` bằng địa chỉ ở dòng IPv4:

```bash
ssh ubuntu@IP-VUA-XEM
```

### Bước 5. Chứng minh bạn đang ở trong máy ảo

Trong phiên SSH, chạy hai lệnh dưới. Tên máy phải là tên máy ảo. Sau đó gõ `exit` và chạy lại `hostname` để thấy khác biệt.

```bash
hostname
echo "Xin chào từ $(hostname)" > ~/xin-chao.txt && cat ~/xin-chao.txt
```

### Thử thách thêm: cố tình làm hỏng rồi khôi phục

Trong cửa sổ máy ảo, dừng dịch vụ SSH rồi thử kết nối lại từ máy thật. Bạn sẽ thấy tận mắt lỗi **Connection refused**. Multipass thì bỏ qua bước này, vì `multipass shell` cũng đi qua SSH.

Ubuntu:

```bash
sudo systemctl stop ssh.socket ssh
```

Rocky Linux:

```bash
sudo systemctl stop sshd
```

Khởi động lại máy ảo thì SSH tự chạy lại. Sau đó khôi phục snapshot `goc-sach` và kiểm tra: file `xin-chao.txt` phải biến mất, vì nó được tạo sau lúc chụp.

### Tự kiểm tra Lab 2

- [ ] Đã trả lời đủ năm câu hỏi ở bước 2.
- [ ] SSH từ máy thật vào được, dấu nhắc hiện tên máy ảo.
- [ ] Giải thích được vì sao cần nhìn cột available thay vì free.
- [ ] Đã khôi phục snapshot ít nhất một lần và máy vẫn chạy tốt.
- [ ] Nếu phải cài thêm SSH ở bước 3: đã cài lại sau khi khôi phục, rồi chụp một bản mới.

### Nếu bị vướng

| Bạn thấy | Thử cách này |
|---|---|
| VT-x hoặc AMD-V is disabled | Vào BIOS/UEFI của máy thật, bật Intel VT-x hoặc SVM Mode, lưu lại rồi khởi động. |
| Máy ảo không có IP | Bridged: chọn lại đúng card (Wi-Fi hay dây). Vẫn không được thì chuyển về NAT và dùng port forwarding. |
| Connection refused | SSH chưa chạy hoặc sai port. Làm lại bước 3. Dùng NAT thì nhớ `-p 2222`. |
| Connection timed out | Sai IP, hoặc đang NAT mà gõ thẳng `10.0.2.15`. Nếu Ubuntu đã bật tường lửa, chạy `sudo ufw allow ssh`. |
| Permission denied | Thử đúng user và mật khẩu đó trong cửa sổ máy ảo. Nếu cửa sổ vào được mà SSH thì không, máy có thể chỉ nhận SSH key. |
| HOST IDENTIFICATION HAS CHANGED | Bình thường nếu vừa dựng lại máy hoặc tạo lại vân tay. Chạy `ssh-keygen -R` kèm IP. Nếu dùng port 2222 thì viết `ssh-keygen -R "[127.0.0.1]:2222"`. |
| User không có trong nhóm sudo | Thường do để Unattended Installation. Cách gọn nhất lúc này là xóa máy ảo và cài lại, bỏ chọn mục đó. |

### Ghi lại để dùng cho các bài sau

Copy khung này vào ghi chú của bạn và điền một lần, từ Bài 03 trở đi khỏi phải tìm lại. Đừng ghi mật khẩu vào đây.

```markdown
| Thông tin | Máy của bạn |
|---|---|
| Cách dựng và distro |  |
| Tên máy, tên user |  |
| Chế độ mạng, IP, port SSH |  |
| Lệnh SSH đầy đủ |  |
| Tên snapshot, ngày chụp |  |
```

## Quiz nhanh

Mỗi câu có một đáp án đúng. Câu 1 đến 6 thuộc Bài 01, câu 7 đến 12 thuộc Bài 02. Hãy ghi đáp án của bạn ra trước, rồi mới bấm mở.

### Câu 1

Bạn gõ `cat /etc/shadow` bằng user thường và nhận **Permission denied**. Tầng nào đã từ chối?

- **A.** Ổ đĩa, vì vùng chứa file này bị khóa
- **B.** Terminal, vì cửa sổ mở không đúng cách
- **C.** Kernel, vì user này không có quyền đọc file
- **D.** Trình duyệt file của giao diện đồ họa

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Chương trình muốn đọc file phải nhờ kernel qua system call. Kernel kiểm tra quyền trước, không đủ thì trả về lỗi ngay. ([Bài 01 trang 6](../slides/01-linux-os-overview.pdf))

</details>

### Câu 2

Thứ tự khởi động nào là đúng?

- **A.** BIOS/UEFI, GRUB, kernel, systemd
- **B.** GRUB, BIOS/UEFI, systemd, kernel
- **C.** BIOS/UEFI, kernel, GRUB, systemd
- **D.** Kernel, BIOS/UEFI, GRUB, systemd

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** BIOS/UEFI tìm ổ khởi động, GRUB nạp kernel, kernel nhận phần cứng rồi chạy systemd để bật các dịch vụ. Nhớ thứ tự này thì biết máy kẹt ở đâu. ([Bài 01 trang 7](../slides/01-linux-os-overview.pdf))

</details>

### Câu 3

Công ty cần dựng server mới để chạy phần mềm vốn được viết cho CentOS 7. Lựa chọn nào hợp lý nhất?

- **A.** CentOS Linux 7, cho giống hệt máy cũ
- **B.** CentOS Linux 8, vì là bản cao hơn
- **C.** Fedora, vì cùng nhánh và luôn mới nhất
- **D.** Rocky Linux hoặc AlmaLinux

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** CentOS Linux 7 và 8 đều đã hết hỗ trợ. Rocky và AlmaLinux cùng nhánh RHEL, còn được vá lỗi nhiều năm. Fedora chỉ hỗ trợ mỗi bản hơn một năm. ([Bài 01 trang 14](../slides/01-linux-os-overview.pdf))

</details>

### Câu 4

Bạn làm theo hướng dẫn trên một máy Rocky Linux và gặp `apt: command not found`. Nên làm gì?

- **A.** Cài lại máy vì hệ thống bị thiếu file
- **B.** Dùng `dnf`, vì hướng dẫn viết cho nhánh Debian
- **C.** Đăng nhập bằng root rồi gõ lại đúng lệnh đó
- **D.** Khởi động lại máy rồi thử lần nữa

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** `apt` thuộc nhánh Debian/Ubuntu, còn nhánh RHEL dùng `dnf`. Máy không hỏng, và có quyền root cũng không làm lệnh đó xuất hiện. ([Bài 01 trang 13](../slides/01-linux-os-overview.pdf))

</details>

### Câu 5

Trên một server Rocky Linux, bạn chạy container từ image Ubuntu. Container đó dùng kernel nào?

- **A.** Kernel Ubuntu nằm sẵn trong image
- **B.** Kernel của server Rocky Linux
- **C.** Kernel riêng do Docker tạo ra
- **D.** Container không cần tới kernel

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Image chỉ mang theo file và thư viện của Ubuntu. Mọi container trên một máy đều dùng chung kernel của máy đó. ([Bài 01 trang 20](../slides/01-linux-os-overview.pdf))

</details>

### Câu 6

Từ laptop, bạn đã SSH vào `web01` rồi gõ lệnh xóa một thư mục. Thư mục ở đâu bị xóa?

- **A.** Trên web01, nơi shell đang chạy
- **B.** Trên laptop, nơi bạn gõ phím
- **C.** Trên cả hai máy cùng lúc
- **D.** Không ở đâu, vì SSH chỉ cho xem

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Terminal nằm trên laptop, nhưng shell nhận lệnh lại nằm trên web01. Vì vậy hãy nhìn tên máy ở dấu nhắc trước khi xóa. ([Bài 01 trang 22](../slides/01-linux-os-overview.pdf))

</details>

### Câu 7

Bạn dùng MacBook chip M và tải về `ubuntu-26.04-live-server-amd64.iso`. Máy ảo không khởi động được. Vì sao?

- **A.** Ubuntu không chạy trên máy Mac
- **B.** Cần cấp ít nhất 8 GB RAM cho máy ảo
- **C.** Phải đổi chế độ mạng sang Bridged trước
- **D.** File ISO dành cho CPU Intel/AMD, không phải ARM64

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** amd64 là tên khác của x86_64. Chip M cần bản arm64 (aarch64). Hãy nhìn kỹ tên file trước khi tải. ([Bài 02 trang 6](../slides/02-linux-installation.pdf))

</details>

### Câu 8

Laptop có 8 GB RAM. Cấu hình máy ảo nào hợp lý để học dòng lệnh?

- **A.** Ubuntu Desktop, 6 GB RAM
- **B.** Hai máy Ubuntu Server chạy cùng lúc, mỗi máy 4 GB
- **C.** Ubuntu Server, 2 GB RAM
- **D.** Ubuntu Server, 8 GB RAM cho nhanh

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** RAM của máy ảo bị trừ thẳng vào máy thật. Bản Server không có giao diện nên 2 GB là đủ học, máy thật vẫn còn khoảng 6 GB. ([Bài 02 trang 9](../slides/02-linux-installation.pdf))

</details>

### Câu 9

Máy ảo dùng NAT, có IP `10.0.2.15`, vào Internet bình thường. Từ máy thật gõ `ssh an@10.0.2.15` thì không được. Cách sửa nào đúng?

- **A.** Cài lại OpenSSH Server trong máy ảo
- **B.** Thêm luật port forwarding, rồi SSH vào 127.0.0.1
- **C.** Tăng RAM cho máy ảo rồi thử lại
- **D.** Đổi mật khẩu của user an

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** NAT cho máy ảo đi ra nhưng không cho bên ngoài đi vào. Cần một luật chuyển port 2222 của máy thật vào port 22 của máy ảo, hoặc đổi sang Bridged. ([Bài 02 trang 11](../slides/02-linux-installation.pdf))

</details>

### Câu 10

Bạn vừa mở máy ảo từ ảnh dựng sẵn và đăng nhập được. Việc đầu tiên nên làm là gì?

- **A.** Đổi mật khẩu mặc định của user và root
- **B.** Chụp snapshot để giữ nguyên trạng thái này
- **C.** Cài thêm giao diện đồ họa cho dễ dùng
- **D.** Chuyển sang Bridged để SSH cho tiện

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Mật khẩu mặc định ghi công khai trên trang tải. Đổi xong mới bật Bridged và chụp snapshot, nếu không thì mỗi lần khôi phục lại quay về mật khẩu cũ. ([Bài 02 trang 18](../slides/02-linux-installation.pdf))

</details>

### Câu 11

SSH báo **Connection refused** ngay lập tức. Nên kiểm tra gì trước?

- **A.** Dây mạng và router ở nhà
- **B.** Xem mật khẩu có gõ sai không
- **C.** Xem laptop còn đủ RAM không
- **D.** Dịch vụ SSH trong máy ảo có đang chạy không

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Refused nghĩa là đã tới được máy, nhưng không có gì nghe ở port đó. Gõ sai mật khẩu thì báo Permission denied, còn không tới được máy thì thường báo timed out. ([Bài 02 trang 23](../slides/02-linux-installation.pdf))

</details>

### Câu 12

Phát biểu nào về snapshot là đúng?

- **A.** Có snapshot rồi thì không cần backup nữa
- **B.** Càng nhiều snapshot thì máy ảo càng nhanh
- **C.** Snapshot giúp quay lại trạng thái cũ, nhưng nằm cùng ổ với máy ảo
- **D.** Mỗi máy ảo chỉ tạo được một snapshot

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Snapshot rất tiện để thử rồi quay lại. Nhưng ổ đĩa hỏng thì mất cả máy lẫn snapshot, nên vẫn cần backup cất ở nơi khác. ([Bài 02 trang 22](../slides/02-linux-installation.pdf))

</details>

## Bạn đang ở đâu?

| Số câu đúng | Nên làm gì tiếp |
|---|---|
| 10 đến 12 | Sẵn sàng cho Bài 03 về dòng lệnh. Nhớ giữ lại máy `lab01` và snapshot. |
| 7 đến 9 | Mở lại các trang ghi cạnh câu sai, đọc lướt là đủ. |
| Dưới 7 | Xem lại hai sơ đồ chính, ở [Bài 01 trang 5](../slides/01-linux-os-overview.pdf) và [Bài 02 trang 10](../slides/02-linux-installation.pdf). |

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
