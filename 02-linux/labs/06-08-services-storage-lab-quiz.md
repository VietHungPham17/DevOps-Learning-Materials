# Lab & Quiz Bài 06-08: Dịch vụ, Database và Lưu trữ

> Bản PDF để in: [06-08-services-storage-lab-quiz.pdf](06-08-services-storage-lab-quiz.pdf) | Bài giảng: [Bài 06](../notes/06-system-services-network.md), [Bài 07](../notes/07-databases-webservers-dr.md), [Bài 08](../notes/08-linux-storage.md) | [Mục lục Module 2](../README.md)

Ba lab đều theo một kiểu: dựng lên, cố tình làm hỏng, rồi tự cứu. Phần cứu mới là phần bạn sẽ dùng khi đi làm.

| Phần | Nội dung | Thời gian |
|---|---|---|
| Lab 1 | Chạy shop-api bằng systemd sau nginx, rồi xử lý hai sự cố | 45 phút |
| Lab 2 | Backup PostgreSQL, xóa nhầm một bảng, khôi phục và bấm giờ | 45 phút |
| Lab 3 | Tạo ổ đĩa giả, dùng LVM, làm đầy ổ rồi nới ra khi đang chạy | 40 phút |
| Quiz | 15 câu trắc nghiệm | 20 phút |

> [!WARNING]
> Dùng máy `lab01` đã dựng ở Bài 02, chạy Ubuntu 26.04 LTS hoặc Rocky Linux 10. Khôi phục hoặc chụp một snapshot trước khi bắt đầu. Đừng làm trên server thật.

> [!TIP]
> Trong `nano`: Ctrl+O rồi Enter để lưu, Ctrl+X để thoát.

---

## Phần 1. Bài lab thực hành

### Lab 1. shop-api sau nginx, và hai sự cố

**Mục tiêu:** biến một file Python thành dịch vụ tự chạy, tự đứng dậy, có nginx đứng trước. Sau đó đọc log để tìm ra hai lỗi rất hay gặp.

**Chuẩn bị**

- [ ] Đăng nhập được vào `lab01` bằng user có quyền sudo.
- [ ] Trước khi cài, lệnh `sudo ss -tlnp | grep -E ":(80|8080) "` không in ra gì.
- [ ] Đã cài phần mềm, chạy khối lệnh ứng với distro của bạn.

Ubuntu:

```bash
sudo apt update && sudo apt install -y python3 curl nginx nano
```

Rocky Linux:

```bash
sudo dnf install -y python3 curl nginx nano
```

#### Bước 1. Tạo user riêng, rồi đặt mã nguồn

User này chỉ để chạy ứng dụng, không đăng nhập được.

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin shop
sudo mkdir -p /opt/shop-api
sudo nano /opt/shop-api/app.py
```

Dán đoạn dưới vào, lưu lại rồi thoát:

```python
import json, os
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

PAGES = {
    "/health": {"status": "ok"},
    "/products": [{"id": 1, "name": "Áo thun", "price": 150000},
                  {"id": 2, "name": "Giày", "price": 890000}],
}

class Shop(BaseHTTPRequestHandler):
    def do_GET(self):
        data = PAGES.get(self.path)
        body = json.dumps(data or {"error": "not found"}, ensure_ascii=False)
        self.send_response(200 if data else 404)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.end_headers()
        self.wfile.write(body.encode() + b"\n")

    def log_message(self, fmt, *args):
        headers = getattr(self, "headers", None) or {}
        ip = headers.get("X-Forwarded-For", self.client_address[0])
        print(ip, fmt % args, flush=True)

port = int(os.environ.get("PORT", "8080"))
server = ThreadingHTTPServer(("127.0.0.1", port), Shop)
print(f"shop-api nghe tại 127.0.0.1:{port}", flush=True)
server.serve_forever()
```

#### Bước 2. Chạy tay trước, bằng đúng user mà dịch vụ sẽ dùng

Lỗi quyền sẽ lộ ra ngay ở bước này.

```bash
sudo -u shop python3 /opt/shop-api/app.py
```

```text
shop-api nghe tại 127.0.0.1:8080
```

Mở thêm một cửa sổ SSH và gọi thử, phải có `200 OK`:

```bash
curl -i http://127.0.0.1:8080/health
```

Xong thì quay lại cửa sổ đầu, nhấn Ctrl+C để tắt.

#### Bước 3. Viết unit

```bash
sudo nano /etc/systemd/system/shop-api.service
```

```ini
[Unit]
Description=Shop API
After=network.target

[Service]
User=shop
WorkingDirectory=/opt/shop-api
Environment=PORT=8080
ExecStart=/usr/bin/python3 /opt/shop-api/app.py
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

#### Bước 4. Kiểm tra, bật lên, xem trạng thái

```bash
systemd-analyze verify /etc/systemd/system/shop-api.service
sudo systemctl daemon-reload
sudo systemctl enable --now shop-api
systemctl status shop-api --no-pager
curl http://127.0.0.1:8080/products
sudo journalctl -u shop-api -n 5 --no-pager
```

Dòng đầu không in gì là unit đúng cú pháp. `status` phải có `enabled` và `active (running)`. Log có dòng `GET /products` vừa gọi.

#### Bước 5. Giết nó, xem nó tự đứng dậy

```bash
sudo systemctl kill -s KILL shop-api
systemctl is-active shop-api
sleep 4
systemctl is-active shop-api
systemctl show shop-api -p NRestarts
```

```text
activating
active
NRestarts=1
```

Đó là công của `Restart=on-failure` và `RestartSec=3`.

#### Bước 6. Đặt nginx đứng trước

```bash
sudo nano /etc/nginx/conf.d/shop-api.conf
```

```nginx
server {
    listen 80;
    server_name shop.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Tên miền này không có thật, nên trỏ nó về chính máy bằng `/etc/hosts`. Rồi kiểm tra và nạp cấu hình:

```bash
echo "127.0.0.1 shop.example.com" | sudo tee -a /etc/hosts
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl reload nginx
```

**Chỉ trên Rocky Linux**, cho phép web server gọi sang port khác:

```bash
sudo setsebool -P httpd_can_network_connect 1
```

#### Bước 7. Gọi qua nginx và so hai log

```bash
curl -i http://shop.example.com/products
sudo tail -n 1 /var/log/nginx/access.log
sudo journalctl -u shop-api -n 1 --no-pager
```

Header có `Server: nginx`, nội dung là hai sản phẩm. Một request để lại hai dòng log ở hai nơi, đó là cách bạn lần theo dấu request sau này.

#### Sự cố A: khách thấy 502

Trước khi chạy, thử đoán xem khách sẽ thấy gì và dòng log nào nói ra nguyên nhân.

```bash
sudo systemctl stop shop-api
curl -i http://shop.example.com/health
sudo tail -n 1 /var/log/nginx/error.log
sudo ss -tlnp | grep 8080
```

<details>
<summary>Đã thử đoán rồi, xem lời giải</summary>

Bạn thấy `502 Bad Gateway`, log ghi `connect() failed (111: Connection refused)`, và không có ai nghe ở port 8080. nginx không sai gì cả. Bật lại rồi gọi thử, phải ra 200:

```bash
sudo systemctl start shop-api
curl -i http://shop.example.com/health
```

</details>

#### Sự cố B: vừa sửa cấu hình xong thì dịch vụ không lên

Lệnh đầu cố tình gõ sai tên chương trình, giống như một lần lỡ tay thật.

```bash
sudo sed -i 's#/usr/bin/python3 #/usr/bin/python33 #' \
  /etc/systemd/system/shop-api.service
sudo systemctl daemon-reload
sudo systemctl restart shop-api
systemctl status shop-api --no-pager
sudo journalctl -u shop-api -n 5 --no-pager
```

<details>
<summary>Cách đọc kết quả và cách sửa</summary>

Mã lỗi là `203/EXEC`, và log ghi `Unable to locate executable` kèm đường dẫn sai. Lệnh `restart` có thể không báo gì, nên đừng tin là xong khi chưa xem `status`. Sửa lại dòng `ExecStart=` bằng `nano`, rồi:

```bash
sudo systemctl daemon-reload
sudo systemctl restart shop-api
curl http://shop.example.com/health
```

</details>

**Tự kiểm tra Lab 1**

- [ ] `systemctl is-enabled shop-api` in ra `enabled`.
- [ ] `curl http://shop.example.com/health` trả về `{"status": "ok"}`.
- [ ] Giải thích được 502 và 203/EXEC khác nhau ở đâu, và xem log nào cho mỗi lỗi.
- [ ] `sudo ss -tlnp` cho thấy port 8080 chỉ nghe ở 127.0.0.1.

**Dọn dẹp Lab 1**

```bash
sudo systemctl disable --now shop-api
sudo rm /etc/systemd/system/shop-api.service /etc/nginx/conf.d/shop-api.conf
sudo systemctl daemon-reload
sudo systemctl reload nginx
sudo rm -r /opt/shop-api
sudo userdel shop
sudo sed -i '/shop.example.com/d' /etc/hosts
```

---

### Lab 2. Xóa nhầm một bảng, rồi cứu lại

**Mục tiêu:** tự tay làm trọn một lần khôi phục, và đo được RPO, RTO thật bằng đồng hồ. Không cần làm Lab 1 trước.

**Chuẩn bị**

- [ ] Còn ít nhất 1 GB trống: `df -h /`.
- [ ] Một tờ giấy hoặc file ghi chú để chép lại ba mốc giờ.

#### Bước 1. Cài PostgreSQL

Ubuntu:

```bash
sudo apt update && sudo apt install -y postgresql
```

Rocky Linux:

```bash
sudo dnf install -y postgresql-server
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
```

**Chỉ trên Rocky Linux**, đổi cách kiểm tra của localhost sang mật khẩu:

```bash
sudo sed -i '/^host/s/ident$/scram-sha-256/' /var/lib/pgsql/data/pg_hba.conf
sudo systemctl reload postgresql
```

#### Bước 2. Tạo role và database

Lệnh đầu hỏi mật khẩu hai lần. Đặt gì cũng được, miễn bạn nhớ.

```bash
sudo -u postgres createuser --pwprompt shop
```

```bash
sudo -u postgres createdb --owner=shop shop
```

Lệnh này hỏi mật khẩu vừa đặt, kết quả phải là `shop`:

```bash
psql -h localhost -U shop shop -c "SELECT current_user"
```

Để khỏi gõ mật khẩu mãi, lưu nó vào file chỉ mình bạn đọc được, thay `MAT-KHAU` cho đúng:

```bash
echo 'localhost:5432:*:shop:MAT-KHAU' >> ~/.pgpass
chmod 600 ~/.pgpass
```

#### Bước 3. Đổ vào 200.000 đơn hàng

```bash
nano shop.sql
```

```sql
CREATE TABLE customers (id serial PRIMARY KEY, name text NOT NULL);
CREATE TABLE orders (
  id          serial PRIMARY KEY,
  customer_id int NOT NULL REFERENCES customers(id),
  amount      int NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT now()
);

INSERT INTO customers (name)
SELECT 'Khách ' || n FROM generate_series(1, 5000) n;

INSERT INTO orders (customer_id, amount, created_at)
SELECT 1 + n % 5000, 50000 + n % 900 * 1000,
       now() - (200000 - n) * interval '1 minute'
FROM generate_series(1, 200000) n;

ANALYZE customers, orders;
```

```bash
psql -h localhost -U shop shop -f shop.sql
psql -h localhost -U shop shop -c "SELECT count(*), max(created_at) FROM orders"
```

Phải ra `200000`, và giờ của đơn mới nhất là vài giây trước.

#### Bước 4. Xem index đáng giá bao nhiêu

Ghi lại dòng `Execution Time` trước và sau khi tạo index:

```bash
psql -h localhost -U shop shop <<'EOF'
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 777;
CREATE INDEX orders_customer_idx ON orders (customer_id);
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 777;
EOF
```

Lần đầu là `Seq Scan`, lần sau là `Bitmap Index Scan`. Trên máy thử của bài: khoảng 6 ms xuống còn 0,15 ms.

#### Bước 5. Backup, và ghi mốc giờ thứ nhất

```bash
sudo install -d -o postgres -m 700 /var/backups/shop
date +%T
time sudo -u postgres pg_dump -Fc -f /var/backups/shop/shop.dump shop
sudo -u postgres pg_restore --list /var/backups/shop/shop.dump | grep TABLE
```

Danh sách phải có `TABLE DATA` của cả `customers` và `orders`. File chỉ khoảng 2 MB vì đã nén.

#### Bước 6. Khách vẫn mua sau lúc backup

```bash
psql -h localhost -U shop shop <<'EOF'
INSERT INTO orders (customer_id, amount)
VALUES (1, 150000), (2, 890000), (3, 150000);
SELECT count(*) FROM orders;
EOF
```

Giờ có `200003` đơn. Nhớ số này.

#### Bước 7. Tai nạn, ghi mốc giờ thứ hai

```bash
date +%T
psql -h localhost -U shop shop -c "DROP TABLE orders"
psql -h localhost -U shop shop -c "SELECT count(*) FROM orders"
```

Bạn thấy `relation "orders" does not exist`. Không có lệnh hoàn tác. Từ giây này là đang ngừng bán.

#### Bước 8. Khôi phục vào một database mới

Không đổ đè lên bản đang hỏng, vì có thể còn cần lấy thêm dữ liệu từ đó.

```bash
sudo -u postgres createdb -O shop shop_moi
time sudo -u postgres pg_restore -d shop_moi --exit-on-error \
  /var/backups/shop/shop.dump
psql -h localhost -U shop shop_moi -c "SELECT count(*) FROM orders"
```

Ra `200000`. Ba đơn cuối không về, vì chúng có sau lúc backup.

#### Bước 9. Đưa bản mới vào chỗ bản cũ, ghi mốc giờ thứ ba

```bash
sudo -u postgres psql -c "ALTER DATABASE shop RENAME TO shop_hong"
sudo -u postgres psql -c "ALTER DATABASE shop_moi RENAME TO shop"
psql -h localhost -U shop shop -c "SELECT count(*) FROM orders"
date +%T
```

Ứng dụng vẫn dùng tên `shop`, không phải sửa cấu hình. Nếu báo `being accessed by other users` thì có ai đó còn kết nối: đóng các cửa sổ `psql`, và ngoài đời thì dừng ứng dụng trước.

#### Tính RPO và RTO của bạn

| Đại lượng | Cách tính | Kết quả của bạn |
|---|---|---|
| Dữ liệu đã mất (so với RPO) | Mốc 2 trừ mốc 1 | |
| Thời gian ngừng (so với RTO) | Mốc 3 trừ mốc 2 | |
| Số đơn không về được | 200003 trừ số đơn sau khôi phục | |
| Riêng `pg_restore` mất | Dòng `real` của lệnh `time` | |

Hãy để ý: phần lớn thời gian ngừng là lúc bạn đọc và gõ lệnh, không phải lúc máy chạy. Vì vậy mới cần viết sẵn các bước và diễn tập.

**Tự kiểm tra Lab 2**

- [ ] Bảng `orders` trong database `shop` có lại 200.000 dòng.
- [ ] Trả lời được: ba đơn kia đi đâu, và cách nào giữ được chúng?
- [ ] Đã có ba mốc giờ và tính xong bảng trên.

<details>
<summary>Gợi ý cho câu hỏi về ba đơn hàng</summary>

Ba đơn đó được ghi sau lúc `pg_dump` chụp dữ liệu, nên không nằm trong file dump. Muốn giữ được thì backup dày hơn (mất ít hơn, nhưng không bao giờ bằng 0), hoặc lưu liên tục nhật ký thay đổi (WAL) để khôi phục tới đúng giây trước lệnh `DROP TABLE`. Xem Bài 07, phần Backup và khôi phục.

</details>

**Dọn dẹp Lab 2**

```bash
sudo -u postgres dropdb shop
sudo -u postgres dropdb shop_hong
sudo -u postgres dropuser shop
sudo rm -r /var/backups/shop
rm ~/.pgpass shop.sql
```

Lệnh `rm ~/.pgpass` xóa cả file, nên nếu bạn đã có sẵn file này từ trước thì chỉ xóa dòng vừa thêm.

---

### Lab 3. Ổ đĩa đầy lúc đang bán hàng

**Mục tiêu:** dựng LVM từ hai "ổ đĩa" 300 MB, làm đầy, nới ra mà không phải dừng, và hiểu vì sao xóa file rồi ổ vẫn đầy.

Hai ổ này thật ra là hai file, gắn vào máy bằng **loop device**. Các lệnh phía sau giống hệt như với ổ thật, và không đụng tới ổ chính của bạn.

**Chuẩn bị**

- [ ] Còn ít nhất 1 GB trống ở `/var/tmp`. Nên dùng máy ảo, bài chưa thử trên WSL2.
- [ ] Đã cài công cụ. Ubuntu: `sudo apt install -y lvm2 lsof`. Rocky: `sudo dnf install -y lvm2 lsof`.
- [ ] Làm hết trong **cùng một cửa sổ**, vì hai biến `D1`, `D2` mất khi đóng cửa sổ.

#### Bước 1. Tạo hai ổ giả

```bash
sudo truncate -s 300M /var/tmp/dia1.img /var/tmp/dia2.img
D1=$(sudo losetup -f --show /var/tmp/dia1.img)
D2=$(sudo losetup -f --show /var/tmp/dia2.img)
echo "$D1 $D2"
lsblk "$D1" "$D2"
```

In ra hai tên dạng `/dev/loop0 /dev/loop1`, số của bạn có thể khác. Nếu trống, đừng đi tiếp.

#### Bước 2. Dựng LVM trên ổ thứ nhất

```bash
sudo pvcreate "$D1"
sudo vgcreate data_vg "$D1"
sudo lvcreate -n shop_lv -L 200M data_vg
sudo mkfs.ext4 /dev/data_vg/shop_lv
sudo vgs data_vg
```

```text
  VG      #PV #LV #SN Attr   VSize   VFree
  data_vg   1   1   0 wz--n- 296.00m 96.00m
```

LVM giữ lại vài MB để ghi thông tin của nó, nên 300 MB chỉ còn 296 MB.

#### Bước 3. Khai vào fstab và thử ngay

```bash
sudo mkdir -p /srv/shop-data
sudo cp /etc/fstab /etc/fstab.bak
MA=$(sudo blkid -s UUID -o value /dev/data_vg/shop_lv)
echo "UUID=$MA /srv/shop-data ext4 defaults,nofail 0 2" \
  | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo findmnt --verify
sudo mount -a
df -h /srv/shop-data
sudo chown "$USER" /srv/shop-data
```

Phải thấy `Success, no errors or warnings detected`, hoặc ít nhất là `0 errors`. `df` hiện ổ 172 MB, dùng 1%.

#### Bước 4. Làm đầy ổ

```bash
dd if=/dev/zero of=/srv/shop-data/anh-cu.bin bs=4k
df -h /srv/shop-data
echo "don 501" > /srv/shop-data/don-hang.txt
```

Cả lệnh đầu lẫn lệnh cuối đều báo `No space left on device`. Ngoài đời, đơn 501 vừa mất. Để ý cột Used nhỏ hơn Size: ext4 để dành 5% cho root.

#### Bước 5. Thêm ổ thứ hai và nới ra

Không tháo ổ, không dừng gì cả.

```bash
sudo pvcreate "$D2"
sudo vgextend data_vg "$D2"
sudo lvextend -r -L +200M /dev/data_vg/shop_lv
df -h /srv/shop-data
echo "don 501" > /srv/shop-data/don-hang.txt
cat /srv/shop-data/don-hang.txt
```

Ổ giờ là 359 MB và ghi được trở lại. LV giờ nằm trên cả hai ổ, xem bằng `sudo lvs -o +devices`.

#### Bước 6. Xóa file mà ổ không vơi

Ở đây `tail -f` đóng vai một ứng dụng đang mở file.

```bash
tail -f /srv/shop-data/anh-cu.bin > /dev/null &
rm /srv/shop-data/anh-cu.bin
df -h /srv/shop-data
sudo du -sh /srv/shop-data
sudo lsof +L1 /srv/shop-data
```

Bạn thấy `df` vẫn báo đã dùng 158 MB, còn `du` chỉ thấy 24 KB. Dòng `tail` của `lsof` có chữ `(deleted)`, đó là thủ phạm. Tắt nó đi rồi xem lại:

```bash
kill %1
df -h /srv/shop-data
```

Chỗ trống về ngay. Với ứng dụng thật thì bạn `systemctl restart`.

#### Bước 7. Giả lập mất ổ, xem nofail làm gì

Tháo cả hai ổ ra, rồi gọi `mount -a` như lúc máy khởi động.

```bash
sudo umount /srv/shop-data
sudo vgchange -an data_vg
sudo losetup -d "$D1" "$D2"
sudo mount -a
echo "ma thoat: $?"
ls -A /srv/shop-data
```

Không báo lỗi, mã thoát là 0, và thư mục trống trơn. Máy vẫn lên được, nhưng ứng dụng mà ghi vào đây lúc này là ghi nhầm lên ổ gốc. Gắn lại:

```bash
D1=$(sudo losetup -f --show /var/tmp/dia1.img)
D2=$(sudo losetup -f --show /var/tmp/dia2.img)
sudo vgchange -ay data_vg
sudo mount -a
cat /srv/shop-data/don-hang.txt
```

Đơn 501 vẫn còn. LVM nhận ra ổ bằng mã ghi trên ổ, không phải bằng tên `/dev/loop`.

**Tự kiểm tra Lab 3**

- [ ] Kể lại được đường đi: ổ, PV, VG, LV, filesystem, thư mục.
- [ ] Giải thích được `-r` trong `lvextend` làm gì.
- [ ] Biết vì sao `df` và `du` đưa ra hai con số khác nhau.
- [ ] Biết hai mặt của `nofail`.

**Dọn dẹp Lab 3**

```bash
sudo umount /srv/shop-data
sudo sed -i '\#/srv/shop-data#d' /etc/fstab
sudo systemctl daemon-reload
sudo vgremove -y data_vg
sudo pvremove "$D1" "$D2"
sudo losetup -d "$D1" "$D2"
sudo rm /var/tmp/dia1.img /var/tmp/dia2.img
sudo rmdir /srv/shop-data
sudo losetup -a
```

Xem lại `/etc/fstab` lần cuối. Hỏng thì chép `/etc/fstab.bak` về. Máy khởi động lại giữa chừng thì hai ổ giả biến mất, chỉ cần gắn lại như bước 7.

### Nếu bị vướng

| Bạn thấy | Thử cách này |
|---|---|
| `bind() to 0.0.0.0:80 failed` | Có web server khác giữ port 80, thường là Apache. Xem bằng `sudo ss -tlnp \| grep ":80 "` rồi tắt nó. |
| 502 trên Rocky dù shop-api vẫn chạy | SELinux chặn, log nginx ghi `Permission denied`. Chạy lại lệnh `setsebool` ở bước 6. |
| `curl` ra trang chào hoặc 404 của nginx | Gọi nhầm tên (phải là `shop.example.com`), chưa reload, hoặc nginx đang nạp dở: đợi một giây rồi gọi lại. |
| `Start request repeated too quickly` | Sửa nguyên nhân trước, rồi `sudo systemctl reset-failed shop-api` và `start` lại. |
| `Ident authentication failed` | Trên Rocky: làm lại phần cuối bước 1 của Lab 2. |
| `could not change directory` | Lệnh vẫn chạy. Muốn hết lời nhắc: `cd /tmp`. |
| `Can't open ... exclusively` | Ổ đó đang được dùng. Xem `sudo losetup -a` và `sudo pvs`, có thể còn sót từ lần làm trước. |
| `target is busy` khi umount | Có cửa sổ đang đứng trong thư mục, hoặc `tail` chưa tắt. Tìm bằng `sudo lsof +f -- /srv/shop-data`. |

---

## Phần 2. Quiz nhanh

Mỗi câu có một đáp án đúng, năm câu cho mỗi bài. Làm hết rồi hãy xem đáp án.

### Câu 1

`shop-api` chạy tốt cả tháng. Sáng nay máy khởi động lại để vá lỗi, và từ đó `shop-api` nằm im. Log không có lỗi nào. Khả năng cao nhất là gì?

- **A.** RestartSec đặt quá ngắn
- **B.** Unit thiếu dòng User=
- **C.** Đã start nhưng chưa enable
- **D.** Port 8080 đã bị chiếm mất

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** `start` chỉ có tác dụng tới lần tắt máy. Muốn tự chạy khi khởi động thì cần `enable`. Nếu port bị chiếm thì log phải có lỗi. ([Bài 06 trang 5](../slides/06-system-services-network.pdf))

</details>

### Câu 2

Dịch vụ không lên, `systemctl status` ghi `status=203/EXEC`. Nên xem gì trước?

- **A.** Đường dẫn trong ExecStart=
- **B.** Log lỗi trong code Python
- **C.** Mật khẩu của database
- **D.** Tường lửa của port 8080

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Mã từ 200 trở lên là systemd chưa chạy nổi ứng dụng. 203 là không chạy được file ở `ExecStart=`, nên code chưa hề được gọi tới. ([Bài 06 trang 8](../slides/06-system-services-network.pdf))

</details>

### Câu 3

Bạn tạo `99-an-toan.conf` ghi `PasswordAuthentication no` rồi reload SSH. Nhưng `sshd -T` vẫn báo `yes`. Vì sao?

- **A.** Phải khởi động lại cả máy thì SSH mới đọc file mới
- **B.** File `50-cloud-init.conf` ghi `yes` và được đọc trước
- **C.** `sshd -T` chỉ in ra giá trị mặc định
- **D.** Tên file cấu hình không được bắt đầu bằng số

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** SSH giữ giá trị gặp đầu tiên. File số 50 được đọc trước file số 99 nên nó thắng. Đổi tên file của bạn thành số nhỏ hơn, như `10-an-toan.conf`. ([Bài 06 trang 13](../slides/06-system-services-network.pdf))

</details>

### Câu 4

TTL của `shop.example.com` đang là 86400 (24 giờ). Bạn sẽ chuyển sang server mới lúc 10 giờ sáng mai. Làm thế nào để ít người bị ảnh hưởng nhất?

- **A.** Đúng 10 giờ mai, đổi IP và hạ TTL xuống 60 cùng lúc
- **B.** Tắt server cũ trước, rồi mới đổi record
- **C.** Nâng TTL lên 7 ngày để mọi nơi nhớ cho chắc
- **D.** Hạ TTL xuống 60 trước 10 giờ hôm nay, mai mới đổi IP

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Resolver nào vừa hỏi xong sẽ giữ số cũ đủ 24 giờ. Phải hạ TTL trước ít nhất chừng đó thời gian thì lúc đổi IP mọi người mới theo số 60 giây. ([Bài 06 trang 19](../slides/06-system-services-network.pdf))

</details>

### Câu 5

Một máy trong văn phòng không vào được mạng. `ip -brief address` cho thấy `169.254.10.7`. Điều này nói lên gì?

- **A.** Không ai trả lời yêu cầu DHCP
- **B.** Quản trị đã đặt IP tĩnh cho máy
- **C.** DNS server trả về sai địa chỉ
- **D.** Card mạng hỏng, cần thay cái mới

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Dải 169.254.x.x là địa chỉ máy tự đặt khi hỏi DHCP mà không ai trả lời. Kiểm tra DHCP server, dây mạng, và dải địa chỉ còn chỗ không. ([Bài 06 trang 25](../slides/06-system-services-network.pdf))

</details>

### Câu 6

Khách mở trang và thấy **502 Bad Gateway**. `systemctl status nginx` báo đang chạy. Bước tiếp theo hợp lý nhất?

- **A.** Khởi động lại nginx vài lần
- **B.** Xem shop-api có đang chạy không
- **C.** Gia hạn chứng chỉ HTTPS
- **D.** Tăng thời gian chờ của nginx

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** 502 nghĩa là nginx vẫn sống nhưng gọi ứng dụng phía sau thì không được trả lời. Trên Rocky còn phải nghĩ tới SELinux. ([Bài 07 trang 21](../slides/07-databases-webservers-dr.pdf))

</details>

### Câu 7

Code trừ tồn kho rồi mới tạo đơn hàng. Thỉnh thoảng server tắt đột ngột và kho bị trừ mà không có đơn. Sửa thế nào cho đúng?

- **A.** Tạo đơn trước rồi mới trừ kho
- **B.** Thêm index cho bảng đơn hàng
- **C.** Chạy lại hai lệnh khi máy bật lên
- **D.** Gói hai lệnh vào một transaction

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Transaction bảo đảm hoặc cả hai cùng xong, hoặc coi như chưa làm gì. Đổi thứ tự chỉ đổi loại sai lệch: có đơn mà kho chưa trừ. ([Bài 07 trang 7](../slides/07-databases-webservers-dr.pdf))

</details>

### Câu 8

Trên Rocky Linux, bạn gõ đúng mật khẩu nhưng nhận `Ident authentication failed for user "shop"`. Phải sửa ở đâu?

- **A.** Mật khẩu của role shop
- **B.** Tường lửa ở port 5432
- **C.** Cột cuối trong pg_hba.conf
- **D.** User Linux tên shop

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** `pg_hba.conf` quyết định cách kiểm tra. Dòng của localhost trên Rocky dùng `ident`, nên mật khẩu không hề được xem tới. Đổi thành `scram-sha-256` rồi reload. ([Bài 07 trang 13](../slides/07-databases-webservers-dr.pdf))

</details>

### Câu 9

Ai đó chạy nhầm `DROP TABLE orders`. Hệ thống có RAID 1, một replica chạy song song, và file dump lúc 2 giờ sáng. Thứ nào cứu được bạn?

- **A.** File dump, vì RAID và replica cũng đã mất bảng
- **B.** Replica, vì nó là một máy khác hẳn
- **C.** RAID 1, vì ổ thứ hai còn nguyên dữ liệu
- **D.** Cả ba thứ đều khôi phục được bảng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Replica làm theo mọi lệnh, kể cả `DROP TABLE`. RAID chép từng khối đĩa nên cũng xóa theo. Chỉ bản dump còn giữ trạng thái cũ. ([Bài 07 trang 23](../slides/07-databases-webservers-dr.pdf))

</details>

### Câu 10

Backup chạy lúc 02:00. Lúc 10:00 bảng đơn hàng bị xóa. Lúc 10:40 hệ thống chạy lại từ bản backup đó. Hậu quả thật là gì?

- **A.** Mất 40 phút dữ liệu, ngừng 8 giờ
- **B.** Mất 8 giờ dữ liệu, ngừng 40 phút
- **C.** Mất 8 giờ 40 phút, không ngừng
- **D.** Không mất gì, chỉ ngừng 40 phút

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Đơn hàng từ 02:00 tới 10:00 không có trong backup, đó là phần nói về RPO. Từ 10:00 tới 10:40 không bán được, đó là phần nói về RTO. ([Bài 07 trang 26](../slides/07-databases-webservers-dr.pdf))

</details>

### Câu 11

Shop vừa thêm web server thứ hai. Từ đó khách tải ảnh lên thì lúc thấy, lúc không. Cách sửa lâu dài nào hợp lý nhất?

- **A.** Mua ổ đĩa nhanh hơn cho cả hai
- **B.** Dặn khách tải lại trang vài lần
- **C.** Cất ảnh vào object storage chung
- **D.** Gộp ổ của từng server bằng LVM

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Ảnh đang nằm trên ổ riêng của máy đã nhận nó, nên máy kia không có. Cất vào một nơi chung thì server nào cũng lấy được. ([Bài 08 trang 5](../slides/08-linux-storage.pdf))

</details>

### Câu 12

Bạn chạy `lvextend -L +15G /dev/data_vg/shop_lv`, lệnh báo thành công. Nhưng `df -h` vẫn ghi dung lượng cũ. Vì sao?

- **A.** Filesystem bên trong chưa nới
- **B.** Phải khởi động lại máy mới có
- **C.** Số liệu của df chưa kịp cập nhật
- **D.** VG đã hết chỗ từ trước đó

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** LV đã to ra, còn filesystem vẫn như cũ. Thêm `-r` là nới cả hai. Lỡ rồi thì chạy `resize2fs` (ext4) hoặc `xfs_growfs` (xfs). ([Bài 08 trang 15](../slides/08-linux-storage.pdf))

</details>

### Câu 13

Bạn vừa thêm một dòng vào `/etc/fstab`, ổ đó đang được mount sẵn bằng tay. Cách thử nào an toàn nhất trước khi khởi động lại?

- **A.** Chạy ngay mount -a là đủ
- **B.** Khởi động lại máy rồi xem sao
- **C.** Đọc lại file thật kỹ bằng cat
- **D.** umount trước, rồi mount -a

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Ổ đang mount thì `mount -a` bỏ qua, nên không báo lỗi cũng chẳng chứng minh được gì. Phải tháo ra trước. Chạy thêm `findmnt --verify` để bắt lỗi gõ sai. ([Bài 08 trang 11](../slides/08-linux-storage.pdf))

</details>

### Câu 14

Ổ đầy, bạn `rm` một file log 8 GB. Nhưng `df -h` không đổi. Nguyên nhân thường gặp nhất?

- **A.** File chỉ mới vào thùng rác
- **B.** Ứng dụng vẫn đang mở file đó
- **C.** Filesystem hỏng, cần kiểm tra lại
- **D.** Ổ đĩa đã hết inode từ trước

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** `rm` chỉ gỡ tên. Nội dung còn đó tới khi không ai mở nữa. Tìm bằng `sudo lsof +L1`, rồi khởi động lại dịch vụ đang giữ nó. ([Bài 08 trang 25](../slides/08-linux-storage.pdf))

</details>

### Câu 15

Ứng dụng báo **No space left on device**, nhưng `df -h` ghi mới dùng 38%. Lệnh nào nên chạy tiếp?

- **A.** `free -h`
- **B.** `lsblk -f`
- **C.** `df -i`
- **D.** `swapon --show`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Còn chỗ mà không tạo được file mới thì nghi hết inode. `df -i` cho thấy IUse% là 100. Thủ phạm thường là hàng triệu file rất nhỏ. ([Bài 08 trang 26](../slides/08-linux-storage.pdf))

</details>

### Bạn đang ở đâu?

- **13 đến 15 câu:** sẵn sàng cho Bài 09 về mạng.
- **9 đến 12 câu:** mở lại các trang ghi cạnh câu sai, đọc lướt là đủ.
- **Dưới 9 câu:** xem lại [Bài 06](../notes/06-system-services-network.md) phần mã lỗi của systemd, [Bài 07](../notes/07-databases-webservers-dr.md) phần RPO và RTO, [Bài 08](../notes/08-linux-storage.md) phần ổ đĩa đầy.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
