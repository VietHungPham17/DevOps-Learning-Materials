# Bài 07: Database, Web Server và Disaster Recovery

> Xem bản trình chiếu có sơ đồ đầy đủ: [07-databases-webservers-dr.pdf](../slides/07-databases-webservers-dr.pdf) | Thực hành: [Lab & Quiz](../labs/06-08-services-storage-lab-quiz.md) | [Mục lục Module 2](../README.md)

Dữ liệu nằm ở đâu, request đi vào bằng cửa nào, và làm gì khi ai đó lỡ tay xóa mất cả bảng.

[Bài 06](06-system-services-network.md) đã cho `shop-api` chạy nền. Bài này thêm hai thứ quanh nó: database phía sau và web server phía trước.

```mermaid
flowchart LR
  K[Khách hàng] -->|80, 443| N[nginx]
  N -->|8080, trong máy| A[shop-api]
  A -->|5432, trong máy| D[(PostgreSQL)]
  D -->|mỗi đêm| B[Backup ở nơi khác]
```

## 1. Chọn chỗ cất dữ liệu

*Slide trang 3 đến 9*

### Vì sao không ghi ra file

Tồn kho còn 1 cái áo, lưu trong file CSV. An đọc thấy còn 1. Bình đọc cũng thấy còn 1. An bán, ghi 0. Bình bán, ghi 0. Bán hai lần một món hàng mà không ai thấy lỗi nào. Lỗi kiểu này gọi là **race condition**: thử một mình thì không gặp, ngày đông khách mới lộ ra.

Database khóa dòng đang sửa, nên Bình phải đợi An xong rồi mới đọc và thấy còn 0. Cấu hình, log, ảnh hoặc dữ liệu chỉ một chương trình ghi thì file vẫn là đủ.

### Bảng và khóa

Database quan hệ chia dữ liệu thành bảng, nối với nhau bằng khóa.

- **Primary key:** cột `id`, mỗi dòng một giá trị, không trùng.
- **Foreign key:** cột `customer_id` trong bảng `orders` phải trỏ về một khách hàng có thật. Tạo đơn cho khách số 99 không tồn tại thì database từ chối, dù code có quên kiểm tra.

```sql
SELECT o.id, c.name, o.qty
FROM orders o JOIN customers c ON c.id = o.customer_id
WHERE c.city = 'Huế';
```

### Index

Không có index, tìm một khách nghĩa là đọc cả bảng, như lật từng trang sách. Có index thì tra mục lục rồi tới thẳng chỗ cần.

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 777;
CREATE INDEX orders_customer_idx ON orders (customer_id);
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 777;
```

Đo trên máy lab với bảng 200.000 dòng: khoảng 6 ms khi đọc cả bảng (`Seq Scan`), còn 0,15 ms khi có index. Tạo index cho cột hay đứng sau `WHERE`, `JOIN`, `ORDER BY`. Đừng tạo cho mọi cột, vì mỗi index làm việc ghi chậm đi. Bảng đang chạy thật thì dùng `CREATE INDEX CONCURRENTLY` để không chặn người đang ghi.

### Transaction

Đặt hàng gồm hai việc: trừ kho và tạo đơn. Mất điện giữa chừng thì kho đã trừ mà không có đơn nào. Gói chúng vào một transaction thì hoặc xong hết, hoặc coi như chưa làm:

```sql
BEGIN;
UPDATE products SET stock = stock - 1 WHERE id = 2 AND stock > 0;
INSERT INTO orders (customer_id, product_id, qty) VALUES (1, 2, 1);
COMMIT;
```

Bốn chữ ACID: **Atomicity** (cả cụm cùng thành công hoặc cùng hủy), **Consistency** (không phá luật đã đặt), **Isolation** (hai người làm cùng lúc không giẫm chân nhau), **Durability** (đã báo COMMIT thì mất điện vẫn còn).

> [!TIP]
> Thói quen cứu mạng khi sửa tay trên production: gõ `BEGIN;` trước, chạy `UPDATE`, nhìn số dòng bị đổi. Đúng ý mới `COMMIT;`, sai thì `ROLLBACK;`.

### SQL hay NoSQL

| Bài toán | Loại | Ví dụ | Đánh đổi |
|---|---|---|---|
| Đơn hàng, thanh toán, tài khoản | Quan hệ (SQL) | PostgreSQL, MySQL | Chia ra nhiều máy để ghi thì khó |
| Giỏ hàng tạm, phiên đăng nhập, cache | Key-value | Valkey, Redis | Tìm theo key, khó hỏi kiểu khác |
| Hồ sơ sản phẩm, mỗi loại một kiểu | Document | MongoDB | Quan hệ giữa các bản ghi phải tự lo |
| Ghi rất nhiều, trải trên nhiều máy | Wide-column | Cassandra | Phải biết trước sẽ hỏi câu gì |
| Ai quen ai, đường đi ngắn nhất | Graph | Neo4j | Ít người biết vận hành |
| Gõ tìm chữ, sai chính tả vẫn ra | Search | OpenSearch | Là bản sao để tìm, không phải bản gốc |

Chưa biết chọn gì thì lấy PostgreSQL. Nó có kiểu `jsonb` cho dữ liệu không cố định, và tìm kiếm chữ ở mức cơ bản.

**OLTP** là việc hằng ngày: đặt hàng, trừ kho, mỗi lần vài dòng. **OLAP** là báo cáo: đọc hàng triệu dòng để cộng một cột. Đừng chạy báo cáo nặng thẳng trên database đang bán hàng. Nhẹ thì chạy trên bản sao chỉ đọc (read replica), nặng thì chép sang kho riêng như ClickHouse hay BigQuery.

## 2. PostgreSQL trên lab01

*Slide trang 10 đến 14*

### Cài đặt

Ubuntu 26.04 LTS, cài xong là chạy:

```bash
sudo apt update
sudo apt install -y postgresql
systemctl is-active postgresql
```

Rocky Linux 10 cần thêm bước khởi tạo thư mục dữ liệu:

```bash
sudo dnf install -y postgresql-server
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
```

| | Ubuntu 26.04 LTS | Rocky Linux 10 |
|---|---|---|
| Phiên bản có sẵn | 18 | 16. Muốn bản 18 thì cài `postgresql18-server` |
| File cấu hình | `/etc/postgresql/18/main/` | `/var/lib/pgsql/data/` |
| Mật khẩu qua localhost | Dùng được ngay | Phải sửa `pg_hba.conf` |

Mỗi bản lớn được hỗ trợ 5 năm: bản 14 đã hết hạn tháng 11/2026, bản 18 còn tới tháng 11/2030, mới nhất là bản 19. Bản vá (18.6 sang 18.7) chỉ cần cập nhật gói. Lên bản lớn thì phải chuyển đổi dữ liệu.

### Mỗi ứng dụng một user riêng

```bash
sudo -u postgres createuser --pwprompt shop
```

```bash
sudo -u postgres createdb --owner=shop shop
psql -h localhost -U shop shop
```

PostgreSQL gọi user của nó là **role**, không liên quan tới user Linux. Trong `psql`, lệnh bắt đầu bằng dấu gạch chéo ngược: `\dt` liệt kê bảng, `\d orders` xem cột và index, `\x` hiện dọc khi bảng quá rộng, `\q` để thoát.

> [!WARNING]
> Đừng cho ứng dụng dùng role `postgres`. Code dính lỗi SQL injection mà chạy bằng quyền cao nhất thì mất cả server.

### Kết nối không được

| Cửa | Thông báo khi bị chặn | Xem ở đâu |
|---|---|---|
| 1. Địa chỉ và port | `Connection refused` | `listen_addresses`, dịch vụ có chạy không |
| 2. `pg_hba.conf` | `no pg_hba.conf entry` | Ai, từ đâu, bằng cách gì |
| 3. Role và mật khẩu | `password authentication failed` | Role có tồn tại, đúng mật khẩu |
| 4. Quyền trên bảng | `permission denied for table` | `GRANT` |

File `pg_hba.conf` đọc từ trên xuống, dòng khớp đầu tiên thắng:

```text
# loại  database  role  từ đâu         cách kiểm
local   all       all                  peer
host    shop      shop  127.0.0.1/32   scram-sha-256
host    shop      shop  10.0.2.0/24    scram-sha-256
```

`peer` tin user Linux đang gõ lệnh, vì vậy mới có `sudo -u postgres`. `scram-sha-256` hỏi mật khẩu. Rocky để sẵn `ident` cho localhost nên mật khẩu đúng vẫn bị từ chối, cần đổi sang `scram-sha-256`. Đừng dùng `trust`. Tìm file bằng `SHOW hba_file;`, sửa xong thì `sudo systemctl reload postgresql`.

> [!WARNING]
> Mặc định PostgreSQL chỉ nghe ở localhost, và nên để vậy nếu ứng dụng ở cùng máy. Mở `listen_addresses = '*'` mà quên tường lửa là lý do nhiều database bị khóa đòi tiền chuộc.

### Database chậm

Có bao nhiêu kết nối? Gần chạm `max_connections` (mặc định 100) là đáng lo:

```sql
SELECT state, count(*) FROM pg_stat_activity GROUP BY state;
```

Câu nào đang chạy lâu? Hủy bằng `SELECT pg_cancel_backend(pid);`:

```sql
SELECT pid, now()-query_start AS t, query
FROM pg_stat_activity WHERE state='active' ORDER BY t DESC;
```

Ai mở transaction rồi quên `COMMIT`? Họ đang giữ khóa của người khác:

```sql
SELECT pid, xact_start, query
FROM pg_stat_activity WHERE state='idle in transaction';
```

Lỗi `too many clients already` thường vì ứng dụng mở kết nối rồi không trả lại. Dùng connection pool trước, đừng vội nâng giới hạn.

## 3. Web server đứng ở cửa

*Slide trang 15 đến 21*

Web server tự trả file tĩnh (ảnh, CSS), còn việc cần tính toán thì chuyển cho ứng dụng. Đứng thay cho server để nhận request như vậy gọi là **reverse proxy**. Nó lo HTTPS, chặn request quá lớn, đỡ khách mạng chậm, và chia nhiều tên miền trên một máy.

**nginx** mạnh ở reverse proxy, file tĩnh và nhiều kết nối cùng lúc. **Apache** (dịch vụ `apache2` trên Ubuntu, `httpd` trên Rocky) có nhiều module và cho đặt file `.htaccess` trong từng thư mục, hay gặp ở các website cũ. Cả hai đều tốt.

### nginx trước shop-api

File `/etc/nginx/conf.d/shop-api.conf`:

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

`server_name` để một nginx phục vụ nhiều tên miền. Ba dòng `proxy_set_header` kể cho ứng dụng biết tên miền, IP thật của khách, và họ dùng http hay https. Thiếu chúng thì log của ứng dụng chỉ toàn `127.0.0.1`. Kiểm tra trước, reload sau:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

> [!WARNING]
> Rocky bật SELinux, mặc định cấm web server tự mở kết nối đi nơi khác, nên bạn sẽ gặp 502. Cho phép bằng `sudo setsebool -P httpd_can_network_connect 1`, đừng tắt SELinux.

### HTTPS

nginx giữ chứng chỉ và giải mã, `shop-api` không cần biết. Với tên miền thật, Let's Encrypt cấp chứng chỉ miễn phí:

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d shop.example.com
sudo certbot renew --dry-run
```

Let's Encrypt phải gọi được vào port 80 của bạn từ Internet, nên máy lab ở nhà thường không làm được. Trên Rocky, bật EPEL trước. Chứng chỉ đang dài khoảng ba tháng, sẽ còn 64 ngày từ tháng 2/2027 và 45 ngày từ tháng 2/2028. Gia hạn tay là chắc chắn có ngày quên, hãy để certbot tự chạy.

### Ba tầng

Tách web, app và database thì thêm được máy đúng chỗ cần, và kẻ xấu vào được tầng web vẫn chưa chạm tới database. Trên `lab01` cả ba nằm chung một máy, điều đó ổn khi mới làm. Miễn là **tầng app không giữ dữ liệu trên ổ đĩa của nó** thì tách ra lúc nào cũng dễ.

### Đọc lỗi 5xx

| Khách thấy | Nghĩa là | Xem ở đâu trước |
|---|---|---|
| 502 Bad Gateway | shop-api không trả lời, hoặc bị SELinux chặn | `systemctl status shop-api`, `ss -tlnp` |
| 503 Service Unavailable | Hết sức phục vụ, hoặc đang bảo trì | Giới hạn trong nginx, tải của máy |
| 504 Gateway Timeout | shop-api có nhận nhưng quá 60 giây chưa xong | Log shop-api, câu SQL đang chạy lâu |
| 500 Internal Server Error | Code của shop-api bị lỗi | `journalctl -u shop-api -p err` |
| 404 Not Found | Đường dẫn sai, hoặc vào nhầm khối server | `server_name` và `location` |

Đi từ trong ra ngoài, tới đoạn nào hỏng thì dừng lại ở đó:

```bash
curl -i http://127.0.0.1:8080/health
curl -i -H "Host: shop.example.com" http://127.0.0.1/health
sudo tail -n 20 /var/log/nginx/error.log
```

## 4. Backup và khôi phục

*Slide trang 22 đến 27*

### Quy tắc 3-2-1

Ba bản dữ liệu (bản đang chạy cũng tính), để ở hai nơi lưu khác nhau, và một bản ở xa. Bản ở xa nên là loại không xóa được trong một thời gian (immutable) và nằm ở tài khoản khác.

Những thứ hay bị nhầm là backup: replica (lệnh `DROP TABLE` được chép sang ngay), RAID (chỉ chống hỏng ổ đĩa), snapshot cùng tài khoản, file dump để trên chính máy đó.

### pg_dump và pg_restore

```bash
sudo install -d -o postgres -m 700 /var/backups/shop
sudo -u postgres pg_dump -Fc -f /var/backups/shop/shop.dump shop
sudo -u postgres pg_restore --list /var/backups/shop/shop.dump | head
```

`pg_dump` chụp đúng một thời điểm dù khách vẫn đang mua. Khôi phục thì luôn vào một database **mới**, vì bạn có thể còn cần lấy thêm dữ liệu từ bản đang hỏng:

```bash
sudo -u postgres createdb -O shop shop_moi
sudo -u postgres pg_restore -d shop_moi --exit-on-error /var/backups/shop/shop.dump
```

Dump mỗi đêm có thể mất tới 24 giờ dữ liệu. Không chấp nhận được thì phải lưu liên tục nhật ký thay đổi (WAL), thường bằng pgBackRest.

### Backup tự chạy

File `/usr/local/bin/shop-backup.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
dir=/var/backups/shop
file=$dir/shop-$(date +%F-%H%M).dump
pg_dump -Fc -f "$file.part" shop
pg_restore --list "$file.part" >/dev/null
mv "$file.part" "$file"
find "$dir" -name 'shop-*.dump' -mtime +14 -delete
```

Dump xong mới đổi tên, nên file `.dump` luôn là file trọn vẹn. Dòng cuối chỉ giữ 14 ngày. File `/etc/systemd/system/shop-backup.service`:

```ini
[Service]
Type=oneshot
User=postgres
ExecStart=/usr/local/bin/shop-backup.sh
```

File `/etc/systemd/system/shop-backup.timer`, `Persistent=true` để chạy bù nếu lúc 2 giờ máy đang tắt:

```ini
[Timer]
OnCalendar=*-*-* 02:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo chmod 755 /usr/local/bin/shop-backup.sh
sudo systemctl daemon-reload
sudo systemctl enable --now shop-backup.timer
systemctl list-timers shop-backup.timer
```

### RPO và RTO

Backup lúc 02:00, ai đó xóa nhầm bảng lúc 07:30, khôi phục xong lúc 09:00.

- **RPO** là chấp nhận mất tối đa bao nhiêu dữ liệu. Ở đây đã mất 5,5 giờ đơn hàng.
- **RTO** là chấp nhận ngừng tối đa bao lâu. Ở đây đã ngừng 1,5 giờ.

Hai con số này do người kinh doanh quyết, sau khi nghe bạn báo giá. RPO 24 giờ thì dump mỗi đêm là đủ. RTO vài phút thì phải có sẵn máy dự phòng đang chạy.

### Khôi phục thử

```bash
sudo -u postgres createdb shop_thu
time sudo -u postgres pg_restore -d shop_thu --exit-on-error /var/backups/shop/shop.dump
sudo -u postgres psql -d shop_thu -c "SELECT count(*), max(created_at) FROM orders"
sudo -u postgres dropdb shop_thu
```

Mỗi tháng làm một lần và ghi lại ba thứ: mất bao lâu, đơn hàng mới nhất là lúc nào, vướng ở đâu. `pg_dump` chỉ cất một database, không cất role, nên cất thêm `pg_dumpall --globals-only`.

## Những điều đáng nhớ

1. **Chưa rõ thì chọn PostgreSQL.** Thêm loại khác khi đã đo được chỗ thiếu.
2. **nginx ở trước, ứng dụng ở 127.0.0.1.** Lỗi 502 là do phía sau không trả lời.
3. **Replica và RAID không phải backup.** Xóa nhầm thì chúng xóa theo.
4. **Khôi phục thử, bấm giờ.** Đó mới là RPO và RTO thật của bạn.

## Câu hỏi tự kiểm tra

1. Vì sao tầng app không nên giữ file người dùng tải lên trên ổ đĩa của nó?
2. Backup lúc 2 giờ, xóa nhầm lúc 10 giờ thì mất những gì?
3. Mật khẩu đúng mà PostgreSQL trên Rocky vẫn từ chối. Bạn xem file nào?

**Tiếp theo:** [Bài 08: Lưu trữ trên Linux](08-linux-storage.md). Trước đó hãy làm Lab 2 trong [Lab & Quiz Bài 06-08](../labs/06-08-services-storage-lab-quiz.md): tự xóa một bảng rồi cứu lại.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
