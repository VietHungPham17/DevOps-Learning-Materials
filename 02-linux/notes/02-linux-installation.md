# Bài 02: Cài đặt Môi trường Thực hành Linux

> Xem bản trình chiếu có sơ đồ đầy đủ: [02-linux-installation.pdf](../slides/02-linux-installation.pdf) | Thực hành: [Lab & Quiz](../labs/01-02-linux-os-install-lab-quiz.md) | [Mục lục Module 2](../README.md)

Chọn cách dựng máy hợp với laptop của bạn, cài xong, SSH vào được, rồi chụp lại một bản sạch để yên tâm thử. Cuối bài, bạn có một máy Linux của riêng mình, hỏng thì khôi phục trong vài giây.

Các ví dụ dùng máy tên `lab01`, user `an` và IP `192.168.1.25`. Hãy thay bằng thông tin của bạn.

## 1. Chọn cách dựng máy

*Slide trang 3 đến 7*

### Máy ảo là một máy tính nằm trong máy tính của bạn

- **Host** là máy thật, **guest** là máy ảo. **Hypervisor** (ở đây là VirtualBox) chia phần cứng thật thành nhiều phần ảo.
- Mỗi máy ảo có kernel riêng, RAM và ổ đĩa ảo riêng. Hỏng máy này, máy kia không sao.
- Không cài thẳng lên laptop, vì bạn sẽ làm hỏng máy và nên được làm hỏng thoải mái. Server thuê trên cloud phần lớn cũng là máy ảo.

### Năm cách dựng một máy Linux để học

| Cách | Chạy trên | Thời gian | Được gì | Lưu ý |
|---|---|---|---|---|
| ISO trên VirtualBox | Windows, Linux, Mac Intel | 30–45 phút | Hiểu trọn quá trình cài hệ điều hành | Tốn thời gian nhất, nhưng nên làm ít nhất một lần |
| Ảnh dựng sẵn (OSBoxes) | Như trên | 10–15 phút | Có máy ngay, khỏi cài | Mật khẩu ai cũng biết. Phiên bản có thể cũ |
| WSL2 | Windows 10, 11 | 5–10 phút | Nhẹ, mở ra dùng liền | Không có bước cài và chế độ mạng để học |
| UTM hoặc Multipass | Mac chip M. Multipass có cả cho Windows, Linux | 5–30 phút | Chạy mượt trên chip ARM | Trên Mac, phải dùng bản Linux ARM64 |
| Vagrant | Máy đã có VirtualBox | 10 phút | Cả máy ảo mô tả trong một file, đưa vào Git được | Nên thử sau khi đã tự cài tay một lần |

*Thời gian chưa tính lúc tải file, và chỉ để bạn ước lượng.*

### Chọn theo laptop đang dùng

| Laptop của bạn | Muốn học trọn bước cài | Muốn có Linux ngay |
|---|---|---|
| Windows | ISO trên VirtualBox | WSL2 |
| Mac chip Intel, hoặc Linux | ISO trên VirtualBox | Ảnh dựng sẵn trên VirtualBox |
| Mac Apple Silicon (M1 trở đi) | UTM, cài từ ISO bản ARM64 | Multipass |

> [!WARNING]
> VirtualBox từ bản 7.1 chạy được trên Mac chip M, nhưng chỉ nhận Linux bản ARM64. File ISO hay ảnh dựng sẵn loại x86_64, tức loại phổ biến nhất trong các hướng dẫn, sẽ không khởi động. UTM và Multipass ít vướng hơn cho người mới.

### Khi chỉ cần Linux ngay

**WSL2 trên Windows.** Mở PowerShell bằng quyền Administrator:

```powershell
wsl --install
```

Khởi động lại máy, đặt user và mật khẩu, rồi gõ `wsl -l -v`. Cột VERSION phải là 2.

**Multipass trên macOS.** Cài Multipass, rồi mở Terminal:

```bash
multipass launch lts --name lab01 --cpus 2 --memory 2G --disk 20G
```

Dựng xong, gõ `multipass shell lab01` để vào máy.

**Vagrant.** Tạo file tên `Vagrantfile`, nhớ thay tên box:

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ten/box-ban-chon"
  config.vm.network "private_network",
    ip: "192.168.56.10"
  config.vm.provider "virtualbox" do |vb|
    vb.cpus   = 2
    vb.memory = 2048
  end
end
```

Gõ `vagrant up` để dựng, `vagrant ssh` để vào, `vagrant destroy` để xóa. Đồng nghiệp nhận file này là dựng ra được máy giống hệt.

> [!NOTE]
> WSL2 và Multipass đủ để học dòng lệnh. Riêng bài về ổ đĩa và mạng, một máy ảo đầy đủ sẽ dễ thực hành hơn.

## 2. Tài nguyên và mạng

*Slide trang 8 đến 11*

### Cho máy ảo vừa đủ

| | Ubuntu Server hoặc Rocky (không giao diện) | Ubuntu Desktop (có giao diện) | Lưu ý |
|---|---|---|---|
| CPU | 2 vCPU | 2 vCPU trở lên | Không quá một nửa số nhân của máy thật |
| RAM | 2 GB | 4 GB, thoải mái là 6 GB | Bị trừ thẳng vào RAM máy thật lúc máy ảo chạy |
| Ổ đĩa | 20 GB | 25 GB trở lên | Chọn loại cấp phát động: file chỉ to dần theo dữ liệu thật |

> [!TIP]
> Laptop 8 GB RAM thì nên chạy bản **Server** và chỉ bật một máy ảo mỗi lúc. Laptop 16 GB chạy thoải mái hai máy ảo 2 GB.

### Ba chế độ mạng

| | NAT | Bridged | Host-Only |
|---|---|---|---|
| Hình dung | Đi ra được, bên ngoài không đi vào được | Máy ảo như một máy riêng trong nhà | Phòng kín giữa máy thật và máy ảo |
| IP ví dụ | `10.0.2.15` | `192.168.1.25` | `192.168.56.101` |
| Máy ảo ra Internet | Có | Có | Không |
| Máy thật SSH vào thẳng | Không | Có | Có |
| Máy khác trong nhà vào được | Không | Có | Không |

NAT là mặc định của VirtualBox. **Bridged là chế độ duy nhất vừa ra được Internet, vừa SSH thẳng được từ máy thật.**

### Khi Bridged không dùng được

Wi-Fi công ty, trường học, quán cà phê thường chặn máy lạ, nên Bridged không nhận được IP. Khi đó dùng một trong hai cách:

**Cách A: NAT và port forwarding.** Vào Settings, Network, Port Forwarding, thêm một luật. Không thấy nút này thì chuyển Settings sang chế độ Expert.

| Host IP | Host Port | Guest Port |
|---|---|---|
| `127.0.0.1` | `2222` | `22` |

```bash
ssh -p 2222 an@127.0.0.1
```

**Cách B: hai card mạng.** Tắt máy ảo, vào Settings, Network. Để Adapter 1 là NAT để ra Internet, mở Adapter 2 và chọn Host-only để SSH. Card thứ hai có thể cần bật thêm trong Linux mới nhận IP.

> [!TIP]
> Khuyên dùng: **Bridged** nếu ở nhà, **cách A** nếu hay di chuyển. Cách A chỉ máy bạn vào được, nên cũng kín đáo hơn.

## 3. Cài đặt

*Slide trang 12 đến 18*

### Cài từ ISO: bảy bước

```mermaid
flowchart LR
  A["1. Tạo máy ảo"] --> B["2. Gắn ISO"] --> C["3. Khởi động"] --> D["4. Phân vùng"]
  D --> E["5. Tạo user"] --> F["6. Bật SSH"] --> G["7. Khởi động lại"]
```

Bước 1 và 2 làm trên VirtualBox, các bước sau làm trong trình cài đặt của Linux.

**Trước khi cài:** chỉ tải ISO từ trang chính thức của Ubuntu, Rocky Linux hoặc AlmaLinux. Máy Intel/AMD lấy bản **x86_64** (Ubuntu ghi là amd64), Mac chip M lấy bản **ARM64** (aarch64). Tải xong, so mã SHA-256 với mã trên trang tải: Windows dùng `certutil -hashfile ten-file.iso SHA256`, macOS dùng `shasum -a 256 ten-file.iso`.

### Thông số khi tạo máy ảo

| Mục trong VirtualBox | Ubuntu Server 26.04 LTS | Rocky Linux 9 hoặc 10 |
|---|---|---|
| Tên máy ảo | `lab01` | `lab01` |
| ISO nên tải | Bản live-server | Bản minimal |
| Type / Version | Linux / Ubuntu (64-bit) | Linux / Red Hat (64-bit) |
| CPU, RAM | 2 vCPU, 2048 MB | 2 vCPU, 2048 MB |
| Ổ đĩa | 20 GB, VDI, cấp phát động | 20 GB, VDI, cấp phát động |
| Network, Adapter 1 | Bridged, hoặc NAT kèm port forwarding | Bridged, hoặc NAT kèm port forwarding |
| Unattended Installation | Bỏ chọn | Bỏ chọn |

- **Vì sao bỏ Unattended Installation?** Khi bật, VirtualBox tự cài hộ với user và mật khẩu mặc định. Bạn không thấy các bước, và user đó có thể không dùng được sudo.
- **Rocky Linux 10 kén CPU.** Bản này cần CPU x86-64-v3 (Intel Core đời 4 trở đi, đa số AMD Ryzen). Máy cũ hơn thì chọn Rocky Linux 9, học như nhau.

### Phân vùng: để mặc định là ổn

- `/` là gốc, chứa mọi thứ. Đầy ổ này là máy bắt đầu lỗi.
- `/boot` chứa kernel và GRUB. Máy dùng UEFI có thêm `/boot/efi`.
- **swap** là phần ổ đĩa dùng tạm khi thiếu RAM. Ubuntu dùng một file, Rocky dùng một vùng riêng.
- **LVM** là lớp nằm giữa ổ đĩa và phân vùng, giúp nới rộng dung lượng về sau mà không phải cài lại. Ubuntu Server và Rocky đều bật mặc định.

> [!NOTE]
> Cảnh báo "xóa toàn bộ ổ đĩa" lúc cài là bình thường: đó là ổ đĩa **ảo** của máy ảo. Dữ liệu trên laptop không bị đụng tới.

### Ubuntu và Rocky khác nhau ở đâu

| Bước | Ubuntu Server | Rocky Linux, AlmaLinux |
|---|---|---|
| Màn hình cài | Hỏi lần lượt từng trang, dùng phím mũi tên | Một trang tổng, vào mục nào trước cũng được |
| Mạng | Tự nhận IP | Vào mục Network, kiểm tra công tắc đã bật |
| Chọn gói | Bản server có sẵn thứ cần dùng | Chọn Minimal Install |
| User quản trị | User đầu tiên tự có sudo | Đánh dấu ô cấp quyền quản trị cho user |
| Tài khoản root | Khóa sẵn | Rocky 10 khóa sẵn. Rocky 9: nên để khóa |
| OpenSSH Server | **Phải tự đánh dấu** ô Install OpenSSH server | Có sẵn và tự chạy |
| Sau khi cài | `sudo apt update` | `sudo dnf upgrade` |

Hướng dẫn cũ cho CentOS 7 dùng cùng trình cài đặt với Rocky, nên vẫn xem để tham khảo được.

### Ảnh dựng sẵn: năm bước

1. **Tải và giải nén.** Chọn loại VirtualBox (VDI), 64-bit. File `.7z` cần 7-Zip (Windows) hoặc Keka, The Unarchiver (macOS).
2. **Tạo máy ảo.** Không gắn ISO.
3. **Gắn ổ có sẵn.** Ở mục ổ đĩa, chọn dùng ổ đĩa có sẵn rồi trỏ tới file `.vdi`. Tạo ổ mới thì máy ảo trống trơn.
4. **Đăng nhập.** Với OSBoxes, tài khoản quen thuộc là `osboxes`, mật khẩu `osboxes.org`. Trang tải ghi rõ cho từng ảnh.
5. **Đổi mật khẩu** ngay, trước mọi việc khác.

> [!WARNING]
> Ảnh do bên thứ ba làm, không phải do Ubuntu hay Rocky phát hành. Dùng để học thì được, đừng cất dữ liệu thật trong đó. Hãy tìm bản LTS còn hạn hỗ trợ.

### Đổi mật khẩu mặc định

Mật khẩu mặc định nằm công khai trên trang tải. Nếu dùng Bridged, mọi máy chung Wi-Fi đều thử được nó. Vì vậy hãy làm phần này trong cửa sổ máy ảo, **trước khi** bật mạng Bridged.

Đổi mật khẩu của bạn. Lúc gõ màn hình không hiện gì, đó là bình thường:

```bash
passwd
```

Đổi cả mật khẩu root:

```bash
sudo passwd root
```

Đặt tên máy, tạo lại vân tay SSH cho riêng máy này, rồi khởi động lại:

```bash
sudo hostnamectl set-hostname lab01
sudo rm /etc/ssh/ssh_host_*
sudo ssh-keygen -A
sudo reboot
```

## 4. Kiểm tra và lưu lại

*Slide trang 19 đến 23*

### IP nào, SSH chạy chưa

Chạy trong máy ảo:

```bash
ip -brief address
sudo ss -tlnp | grep :22
```

Kết quả sẽ giống thế này. Bỏ qua dòng `lo`, IP cần dùng nằm ở dòng còn lại:

```text
lo      UNKNOWN  127.0.0.1/8
enp0s3  UP       192.168.1.25/24

LISTEN 0 4096  0.0.0.0:22  ...
LISTEN 0 4096  [::]:22     ...
```

Chưa có dòng LISTEN nào thì bật dịch vụ lên. Ubuntu, Debian:

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

Rocky Linux, AlmaLinux:

```bash
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
```

> [!NOTE]
> Trên Ubuntu mới, `systemctl status ssh` có thể báo **inactive** dù vẫn vào được. Hệ thống chỉ mở port chờ sẵn, có người kết nối mới chạy. Vì vậy hãy tin kết quả của `ss`.

### SSH từ máy thật

Windows 10, 11 và macOS có sẵn lệnh `ssh`. Dùng Bridged hoặc Host-Only:

```bash
ssh an@192.168.1.25
```

Dùng NAT kèm port forwarding:

```bash
ssh -p 2222 an@127.0.0.1
```

Lần đầu, SSH hỏi có tin "vân tay" của máy ảo không, gõ `yes` để ghi nhớ. Nhập mật khẩu xong, dấu nhắc đổi thành `an@lab01`. Gõ `exit` để thoát.

> [!WARNING]
> Thấy dòng `REMOTE HOST IDENTIFICATION HAS CHANGED`? Nếu bạn vừa dựng lại máy ảo thì không sao, chạy `ssh-keygen -R 192.168.1.25` để xóa vân tay cũ. Nếu không đổi gì mà vẫn thấy, đừng kết nối vội.

### Chụp snapshot sạch đầu tiên

Tắt máy ảo bằng `sudo poweroff`, rồi chạy trên máy thật (hoặc dùng mục Snapshots trong VirtualBox):

```bash
VBoxManage snapshot lab01 take goc-sach
VBoxManage snapshot lab01 list
```

Khi cần quay lại, tắt máy ảo rồi chạy `VBoxManage snapshot lab01 restore goc-sach`. Cách dựng khác thì lệnh khác:

| Cách dựng | Chụp bản sạch |
|---|---|
| Multipass | `multipass stop lab01` rồi `multipass snapshot -n goc-sach lab01` |
| WSL2 | `wsl --export Ubuntu goc-sach.tar` |
| UTM | Nhân bản máy ảo bằng Clone |

Đặt tên có nghĩa, giữ ít thôi vì mỗi snapshot làm ổ đĩa phình thêm. Và snapshot **không phải backup**: nó nằm cùng ổ với máy ảo, ổ hỏng là mất cả hai.

### Lỗi hay gặp

| Bạn thấy | Thường là do | Thử cách này |
|---|---|---|
| Báo VT-x hoặc AMD-V is disabled | Chưa bật ảo hóa trong BIOS/UEFI | Vào BIOS, bật Intel VT-x, hoặc SVM Mode nếu là AMD |
| Không tìm thấy ổ khởi động | Chưa gắn ISO, hoặc sai loại CPU | Xem lại Settings, Storage. Kiểm tra tên file ISO |
| Máy ảo không có IP hoặc Internet | Bridged chọn nhầm card, hoặc Wi-Fi chặn máy lạ | Chọn đúng card đang dùng. Chưa được thì chuyển sang NAT |
| SSH: Connection refused | SSH chưa chạy, hoặc sai port | Trong máy ảo: `sudo ss -tlnp \| grep :22` |
| SSH: Connection timed out | Sai IP, đang dùng NAT, hoặc tường lửa chặn | Xem lại IP. Ubuntu: `sudo ufw allow ssh` |
| SSH: Permission denied | Sai user hoặc mật khẩu, hoặc máy chỉ nhận SSH key | Thử đăng nhập trong cửa sổ máy ảo để loại trừ |

> [!TIP]
> **Refused** là có người trả lời "không". **Timed out** là không ai trả lời. Phân biệt được hai từ này đã đỡ mất nửa thời gian.

## Những điều đáng nhớ

1. **Cách nào cũng được, miễn hợp máy.** Mac chip M thì dùng bản ARM64.
2. **Bridged là vừa ra vừa vào được.** NAT cần thêm port forwarding mới SSH được.
3. **Mật khẩu mặc định phải đổi ngay.** Kể cả root, và trước khi nối mạng.
4. **SSH được mới tính là cài xong.** Kiểm tra IP trước, rồi tới port 22.

## Câu hỏi tự kiểm tra

1. Vì sao để NAT thì gõ `ssh` tới `10.0.2.15` từ máy thật không vào được?
2. Connection refused khác timed out ở chỗ nào?

**Tiếp theo:** làm [Lab & Quiz Bài 01-02](../labs/01-02-linux-os-install-lab-quiz.md). Giữ lại máy ảo và snapshot, từ Bài 03 về dòng lệnh trở đi đều dùng tới.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
