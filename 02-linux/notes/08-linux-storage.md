# Bài 08: Lưu trữ trên Linux

> Xem bản trình chiếu có sơ đồ đầy đủ: [08-linux-storage.pdf](../slides/08-linux-storage.pdf) | Thực hành: [Lab & Quiz](../labs/06-08-services-storage-lab-quiz.md) | [Mục lục Module 2](../README.md)

Gắn thêm ổ đĩa, nới dung lượng khi máy đang chạy, và bình tĩnh xử lý khi ổ đầy lúc nửa đêm.

> [!TIP]
> Máy ảo của bạn chỉ có một ổ đĩa? Lab 3 dùng file giả làm ổ đĩa (loop device), nên bạn tập được mọi lệnh trong bài mà không cần gắn thêm gì.

## 1. Ba kiểu lưu trữ

*Slide trang 3 đến 6*

- **Block** như mua một mảnh đất trống. Máy bạn nhận một ổ trống rồi tự tạo filesystem trên đó. Nhanh nhất.
- **File** như tủ hồ sơ chung của văn phòng. Bên kia đã có filesystem, nhiều máy cùng mở được.
- **Object** như gửi đồ ở quầy: đưa món đồ, nhận mã số. Gọi qua HTTP bằng tên, muốn đổi thì gửi lại cả món.

| Bạn cần cất | Nên dùng | Vì sao | Trên AWS gọi là |
|---|---|---|---|
| Dữ liệu của PostgreSQL | Block | Ghi từng khúc nhỏ, cần độ trễ thấp | EBS |
| Hệ điều hành của máy ảo | Block | Máy phải thấy một ổ đĩa để khởi động | EBS |
| Thư mục nhiều server cùng đọc ghi | File | Ứng dụng cũ chỉ biết mở file theo đường dẫn | EFS, FSx |
| Ảnh sản phẩm, file khách tải lên | Object | Rất nhiều file, server nào cũng lấy được | S3 |
| Backup, log cũ | Object | Rẻ, có chế độ chống xóa, để ở vùng khác | S3 |

> [!WARNING]
> Hay gặp nhất: ảnh khách tải lên được cất ngay trên ổ đĩa của server. Chạy một máy thì ổn. Thêm máy thứ hai là khách lúc thấy ảnh, lúc không.

Ba chữ hay gặp trong tài liệu cũ: **DAS** là ổ gắn thẳng vào máy, **NAS** là thư mục chia sẻ qua mạng (kiểu file), **SAN** là mạng riêng cấp ổ đĩa cho nhiều máy (kiểu block). Ổ EBS trên cloud giống SAN: nằm nơi khác, nhưng máy bạn thấy nó là một ổ thật.

## 2. Từ ổ đĩa tới thư mục

*Slide trang 7 đến 12*

```mermaid
flowchart LR
  A[Ổ đĩa<br/>/dev/sdb] -->|parted| B[Phân vùng<br/>/dev/sdb1]
  B -->|mkfs.ext4| C[Filesystem<br/>có UUID]
  C -->|mount| D[Thư mục<br/>/srv/shop-data]
```

Linux không có ổ C, ổ D. Ổ mới được **mount**, tức là gắn vào một thư mục có sẵn. Nếu thư mục đang có file, file cũ bị che đi tới khi tháo ổ ra. Tên ổ: `sda`, `sdb` là ổ thứ nhất, thứ hai; `sda1` là phân vùng đầu; `vda` hay gặp trên máy ảo KVM; `nvme0n1p2` là ổ NVMe, phân vùng 2.

### Thêm ổ mới

Xem ổ nào đúng dung lượng vừa gắn và chưa có FSTYPE, MOUNTPOINTS:

```bash
lsblk -f
```

Giả sử đó là `/dev/sdb`. Tạo phân vùng, tạo filesystem, rồi mount:

```bash
sudo parted -s /dev/sdb mklabel gpt mkpart data ext4 1MiB 100%
sudo mkfs.ext4 -L shop-data /dev/sdb1
sudo mkdir -p /srv/shop-data
sudo mount /dev/sdb1 /srv/shop-data
df -h /srv/shop-data
sudo chown shop:shop /srv/shop-data
```

> [!WARNING]
> `mkfs` xóa sạch những gì đang có. Tên ổ có thể **đổi chỗ** sau khi khởi động lại, nên luôn chạy `lsblk -f` ngay trước khi gõ `mkfs`.

### ext4 hay xfs

| | ext4 | xfs |
|---|---|---|
| Mặc định trên | Ubuntu, Debian | Rocky, AlmaLinux, RHEL |
| Nới to khi đang mount | Được, bằng `resize2fs` | Được, bằng `xfs_growfs` |
| Thu nhỏ | Được, nhưng phải tháo ổ ra trước | **Không** |
| Số file tối đa (inode) | Chốt lúc tạo, có thể hết sớm | Tự cấp thêm khi cần |
| Để dành cho root | 5% dung lượng | Không |

Lấy mặc định của distro là được. Vì xfs không thu nhỏ được, hãy cấp dung lượng vừa đủ rồi nới dần.

### fstab

Lệnh `mount` chỉ có tác dụng tới lần khởi động sau. Muốn ổ tự gắn lại thì thêm một dòng vào `/etc/fstab`:

```text
UUID=6f1c0e2a-9d3b-4c55-8a10-2b7f5e9d4c31  /srv/shop-data  ext4  defaults,nofail  0  2
```

UUID gắn liền với filesystem nên không đổi, khác với tên `/dev/sdb1`. `nofail` để thiếu ổ này thì máy vẫn khởi động. Số cuối là thứ tự kiểm tra lỗi: 2 là sau ổ gốc, với xfs thì để 0.

```bash
sudo blkid /dev/sdb1
sudo cp /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
```

Kiểm tra trước khi khởi động lại:

```bash
sudo systemctl daemon-reload
sudo findmnt --verify
sudo umount /srv/shop-data
sudo mount -a && findmnt /srv/shop-data
```

Phải `umount` trước rồi mới `mount -a`. Ổ đang gắn sẵn thì `mount -a` bỏ qua, và bạn tưởng dòng mới đúng trong khi nó chưa hề được thử.

> [!WARNING]
> Dòng fstab sai mà không có `nofail` thì máy đợi 90 giây rồi vào **emergency mode**. Trên Ubuntu và Rocky 10, root bị khóa nên bạn không đăng nhập được ở đó. Cách ra: khôi phục snapshot, hoặc gắn ổ gốc sang máy khác để sửa.

Mặt trái của `nofail`: ổ không gắn được thì ứng dụng ghi thẳng vào thư mục trống trên ổ gốc. Thêm `RequiresMountsFor=/srv/shop-data` vào phần `[Unit]` của dịch vụ để nó không chạy khi thiếu ổ.

## 3. LVM, RAID và swap

*Slide trang 13 đến 17*

### LVM gộp ổ thành một bể

**PV (Physical Volume)** là ổ đĩa thật, như `/dev/sdb`. **VG (Volume Group)** là cái bể chung gộp từ nhiều PV. **LV (Logical Volume)** là phần múc ra từ bể, đem đi mount, nới lúc nào cũng được.

Tạo lần đầu:

```bash
sudo pvcreate /dev/sdb
sudo vgcreate data_vg /dev/sdb
sudo lvcreate -n shop_lv -L 20G data_vg
sudo mkfs.ext4 /dev/data_vg/shop_lv
```

Hết chỗ thì thêm ổ `/dev/sdc` rồi nới, không cần dừng ứng dụng:

```bash
sudo pvcreate /dev/sdc
sudo vgextend data_vg /dev/sdc
sudo lvextend -r -L +15G /dev/data_vg/shop_lv
df -h /srv/shop-data
```

`-r` nới luôn filesystem bên trong. Quên nó thì LV đã to mà `df` vẫn báo như cũ. Xem còn bao nhiêu chỗ bằng `sudo vgs` và `sudo lvs`.

| Tình huống | Làm gì |
|---|---|
| VG còn chỗ trống | Chỉ cần `lvextend -r`, khỏi thêm ổ |
| Vừa tăng cỡ ổ trên cloud hoặc VirtualBox | `sudo growpart /dev/sda 3`, `sudo pvresize /dev/sda3`, rồi `lvextend` |
| Ubuntu Server mới cài, ổ gốc chỉ dùng một nửa | `sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv` |

LVM giúp linh hoạt, không giúp an toàn hơn. Một ổ hỏng có thể kéo hỏng những LV nằm trên nó.

### RAID

| 4 ổ, mỗi ổ 4 TB | RAID 0 | RAID 1 (2 ổ) | RAID 5 | RAID 10 |
|---|---|---|---|---|
| Cách làm | Chia đôi việc | Chép y hệt | Có phần dự phòng | Vừa chép vừa chia |
| Dùng được | 16 TB | 4 TB | 12 TB | 8 TB |
| Hỏng 1 ổ | Mất hết | Vẫn sống | Vẫn sống | Vẫn sống |

Linux tự làm được RAID bằng `mdadm`, xem tình trạng ở `/proc/mdstat`: thấy `[U_]` là thiếu một ổ. Trên cloud hiếm khi cần tự làm. RAID chống hỏng ổ đĩa, không chống xóa nhầm hay ransomware, nên vẫn phải có backup.

### Swap

Swap là một phần ổ đĩa dùng tạm khi RAM đầy. Không có nó, kernel giết bớt tiến trình (OOM killer). Có nó, máy chậm lại nhưng còn sống để bạn vào xem ai ngốn bộ nhớ. Tạo 2 GB swap bằng một file:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
swapon --show && free -h
```

Muốn giữ sau khi khởi động lại, thêm dòng `/swapfile none swap sw 0 0` vào `/etc/fstab`. Server nhỏ thì 1 đến 4 GB là đủ. Tìm dấu vết tiến trình từng bị giết vì hết RAM:

```bash
sudo journalctl -k | grep -i "out of memory"
```

## 4. Chia sẻ qua mạng

*Slide trang 18 đến 22*

### NFS

Trên server Ubuntu, chia sẻ `/srv/anh` cho mạng `192.168.1.0/24`:

```bash
sudo apt install -y nfs-kernel-server
sudo mkdir -p /srv/anh
echo "/srv/anh 192.168.1.0/24(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports
sudo exportfs -ra && sudo exportfs -v
```

Trên client Ubuntu:

```bash
sudo apt install -y nfs-common
sudo mkdir -p /mnt/anh
sudo mount -t nfs 192.168.1.30:/srv/anh /mnt/anh
findmnt /mnt/anh
```

Trên Rocky, cả hai bên cài gói `nfs-utils`. Phía server bật dịch vụ bằng `sudo systemctl enable --now nfs-server` và mở tường lửa cho `nfs`.

> [!WARNING]
> Trong `/etc/exports`, đừng để dấu cách trước ngoặc. Viết `192.168.1.0/24 (rw)` thì mạng của bạn chỉ được đọc, còn cả thế giới lại được ghi.

Hai cái bẫy hay gặp:

- **Permission denied dù đã `rw`.** `root_squash` (mặc định) biến root của client thành `nobody`, đó là bảo vệ, đừng tắt. NFS so quyền bằng số UID, không phải tên. So bằng `id shop` ở hai bên, rồi tạo user cùng số trên mọi máy.
- **Server NFS chết, client đứng hình.** Mặc định client đợi mãi, `ls` và `df` cũng treo theo. Gỡ bằng `sudo umount -l /mnt/anh`. Trong fstab nhớ thêm `_netdev,nofail`.

### Object storage

**Bucket** là thùng chứa. **Key** là tên đầy đủ của object, dấu `/` trong key chỉ là một ký tự. API kiểu S3 do AWS đặt ra, giờ gần như ai cũng theo.

| Muốn tự chạy, không thuê cloud | Tình trạng tháng 12/2026 |
|---|---|
| MinIO bản cộng đồng | **Dừng.** Repo đã khóa từ tháng 4/2026, không còn bản vá. Đừng dựng mới |
| Garage | Còn phát triển. Nhẹ, một file chạy, hợp để học và cho hệ thống nhỏ |
| SeaweedFS | Còn phát triển. Mạnh khi có rất nhiều file nhỏ |
| Ceph | Còn phát triển. Có cả block, file, object. Cần nhiều máy và người chuyên trách |

### Thử object storage bằng Garage

Tải chương trình về (một file, khoảng 67 MB), làm trong thư mục nhà, không cần `sudo`:

```bash
mkdir -p ~/garage && cd ~/garage
curl -fLo garage "https://garagehq.deuxfleurs.fr/_releases/v2.6.0/$(uname -m)-unknown-linux-musl/garage"
chmod +x garage
```

Tạo file cấu hình `garage.toml`, `rpc_secret` được sinh ngẫu nhiên:

```bash
cat > garage.toml <<EOF
metadata_dir = "$HOME/garage/meta"
data_dir = "$HOME/garage/data"
replication_factor = 1
rpc_bind_addr = "127.0.0.1:3901"
rpc_secret = "$(openssl rand -hex 32)"
[s3_api]
s3_region = "garage"
api_bind_addr = "127.0.0.1:3900"
EOF
```

Tạo cặp khóa, cất vào file để cửa sổ khác dùng lại, rồi chạy. Giữ cửa sổ này mở:

```bash
cat > khoa.env <<EOF
export GARAGE_DEFAULT_ACCESS_KEY=GK$(openssl rand -hex 16)
export GARAGE_DEFAULT_SECRET_KEY=$(openssl rand -hex 32)
export GARAGE_DEFAULT_BUCKET=shop-anh
EOF
chmod 600 khoa.env
source khoa.env
./garage -c garage.toml server --single-node --default-bucket
```

Ở cửa sổ khác, gửi một file lên rồi lấy về:

```bash
cd ~/garage && source khoa.env
echo "day la anh ao thun" > ao.png
curl --aws-sigv4 "aws:amz:garage:s3" \
  --user "$GARAGE_DEFAULT_ACCESS_KEY:$GARAGE_DEFAULT_SECRET_KEY" \
  -T ao.png http://127.0.0.1:3900/shop-anh/anh/ao.png
curl --aws-sigv4 "aws:amz:garage:s3" \
  --user "$GARAGE_DEFAULT_ACCESS_KEY:$GARAGE_DEFAULT_SECRET_KEY" \
  -o ve.png http://127.0.0.1:3900/shop-anh/anh/ao.png
cat ve.png
```

Thử gọi không kèm khóa, bạn sẽ bị từ chối. Xong thì nhấn Ctrl+C ở cửa sổ đầu và xóa bằng `rm -r ~/garage`. Một máy, một bản như thế này đủ để học, không đủ cho dữ liệu thật.

## 5. Khi ổ đĩa đầy

*Slide trang 23 đến 27*

Ổ đầy làm mọi thứ hỏng cùng lúc: database ngừng ghi, không đăng nhập được, log cũng không ghi nên không thấy lỗi. Gặp sự cố kỳ lạ, `df -h` nên là một trong ba lệnh đầu tiên.

| Thứ tự | Câu hỏi | Lệnh | Thấy gì thì dừng lại |
|---|---|---|---|
| 1 | Ổ nào đầy? | `df -h` | Use% từ 90 trở lên |
| 2 | Hay hết inode? | `df -i` | IUse% là 100 |
| 3 | Thư mục nào to? | `sudo du -xh -d1 /var` | Đi dần vào thư mục to nhất |
| 4 | File xóa còn bị giữ? | `sudo lsof +L1` | Tổng `du` nhỏ hơn `df` nhiều |

```bash
sudo du -xh -d1 / 2>/dev/null | sort -h | tail -5
sudo find /var -xdev -type f -size +500M
```

Dọn an toàn để máy thở được:

```bash
sudo journalctl --vacuum-size=200M
sudo apt clean
```

Trên Rocky thay dòng cuối bằng `sudo dnf clean all`. Có Docker thì xem thêm `docker system df`.

### File đã xóa mà ổ vẫn đầy

`rm` chỉ gỡ cái tên. Chương trình còn đang mở file thì nội dung vẫn nằm trên ổ. `du` không thấy nữa, `df` vẫn báo mất chỗ. Tìm thủ phạm:

```bash
sudo lsof +L1
```

Khởi động lại dịch vụ đang giữ file thì ổ được trả chỗ ngay. Lần sau, với log đang được ghi, hãy dùng `sudo truncate -s 0 app.log` thay cho `rm`.

### Hết inode

Mỗi file tốn một **inode**, như một tấm phiếu ghi chủ sở hữu, quyền, và nội dung nằm ở đâu. ext4 in sẵn một số phiếu lúc tạo ổ. Hàng triệu file cache vài byte là đủ hết phiếu, dù ổ còn rộng. Lệnh đầu tìm thư mục có nhiều file nhất. Lệnh sau in danh sách file cũ, xem đúng rồi mới đổi `-print` thành `-delete`:

```bash
sudo du --inodes -x -d2 /var | sort -n | tail -5
sudo find /var/cache/app -type f -mtime +7 -print
```

### Phòng trước

- Cảnh báo khi đạt 80%, gọi dậy khi 90%.
- Đặt `SystemMaxUse=500M` trong `/etc/systemd/journald.conf`. Mặc định journal có thể lên tới 4 GB.
- Để database và file tải lên ở ổ riêng, và chừa vài chục GB trong VG.
- Xoay vòng log của ứng dụng bằng file `/etc/logrotate.d/shop-api`:

```text
/var/log/shop-api/*.log {
    daily
    rotate 7
    compress
    copytruncate
}
```

`copytruncate` cắt file tại chỗ, ứng dụng không cần mở lại file.

## Những điều đáng nhớ

1. **Database dùng block.** Ảnh và backup dùng object.
2. **fstab: UUID, nofail, `findmnt --verify`.** Kiểm tra trước khi reboot, không phải sau.
3. **LVM để nới, RAID để sống sót.** Không cái nào thay được backup.
4. **Ổ đầy: `df -h`, `df -i`, `du`, `lsof +L1`.** Đi theo đúng thứ tự đó.

## Câu hỏi tự kiểm tra

1. Chạy `lvextend` xong mà `df` không đổi là quên gì?
2. Vì sao xóa file log rồi ổ vẫn đầy?
3. Vì sao phải `umount` trước khi thử `mount -a`?

**Tiếp theo:** Bài 09 bắt đầu phần mạng. Trước đó hãy làm Lab 3 trong [Lab & Quiz Bài 06-08](../labs/06-08-services-storage-lab-quiz.md) để tự tay làm đầy rồi cứu một ổ đĩa. Quay lại [Mục lục Module 2](../README.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
