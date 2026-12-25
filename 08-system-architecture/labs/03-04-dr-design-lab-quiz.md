# Lab & Quiz: Disaster Recovery và thiết kế kiến trúc

> Bản in khổ A4: [03-04-dr-design-lab-quiz.pdf](03-04-dr-design-lab-quiz.pdf) | Xem lại bài giảng: [Bài 03](../notes/03-backup-and-disaster-recovery.md), [Bài 04](../notes/04-architecture-design-practice.md) | [Mục lục Module 8](../README.md)

Lab 1 và 2 chạy thật trên một máy có Docker: bạn tự xóa bảng đơn hàng, lấy lại bằng hai cách, rồi đo mình mất bao nhiêu đơn và ngừng bao lâu. Lab 3 là bài thiết kế cuối khóa, làm trên giấy.

| Phần | Nội dung | Thời gian |
|---|---|---|
| [Lab 1](#lab-1-xóa-nhầm-bảng-đơn-hàng-lấy-lại-từ-file-dump) | Backup bằng pg_dump, xóa nhầm, khôi phục, đo RPO và RTO | 40 phút |
| [Lab 2](#lab-2-quay-về-đúng-trước-lệnh-xóa-rồi-mất-luôn-cả-máy) | Point-in-time recovery, rồi mất luôn cả máy | 50 phút |
| [Lab 3](#lab-3-thiết-kế-dr-cho-shop-api-khi-yêu-cầu-chặt-hơn) | Thiết kế DR với yêu cầu mới, viết runbook | 60 phút |
| [Quiz](#quiz-nhanh) | 14 câu trắc nghiệm | 15 phút |

> [!NOTE]
> Lab 1 và Lab 2 đã được chạy trọn vẹn trên một máy ảo Ubuntu 26.04, 4 vCPU, 5 GB RAM, PostgreSQL 18. Các con số là số đo thật ở đó. Máy bạn sẽ ra số khác.

## Lab 1. Xóa nhầm bảng đơn hàng, lấy lại từ file dump

**Mục tiêu:** backup một database 2 triệu đơn, xóa bảng trong lúc đang có khách mua, khôi phục, rồi tính được RPO và RTO thực tế bằng đồng hồ.

### Chuẩn bị

- [ ] Máy có Docker và Docker Compose v2, còn trống khoảng 3 GB. Kiểm tra bằng `docker compose version`.
- [ ] Đã đọc Bài 03, phần RPO, RTO và point-in-time recovery.
- [ ] Nếu user chưa thuộc nhóm docker, thêm `sudo` trước mọi lệnh `docker`.

```mermaid
flowchart LR
  D["db<br/>đang bán hàng"] --> F[shop.dump]
  D --> W["base + WAL"]
  F -->|pg_restore| N["db, database mới<br/>Lab 1"]
  W -->|phát lại WAL| C["cuu, máy khôi phục<br/>Lab 2"]
```

> [!WARNING]
> Database trong lab là đồ tập, mật khẩu viết thẳng trong file. **Không** dùng cấu hình này cho hệ thống thật.

#### Bước 1. Tạo thư mục và bốn file

```bash
mkdir -p ~/kien-truc/dr-lab && cd ~/kien-truc/dr-lab
```

File `compose.yaml`:

```yaml
x-postgres: &postgres
  image: postgres:18-alpine
  user: postgres
  environment:
    POSTGRES_PASSWORD: chi-dung-cho-lab
    POSTGRES_DB: shop
  healthcheck:
    test: ["CMD", "pg_isready", "-h", "127.0.0.1"]
    interval: 2s
    retries: 60

services:
  db:
    <<: *postgres
    command:
      - postgres
      - -c
      - archive_mode=on
      - -c
      - archive_timeout=30
      - -c
      - >-
        archive_command=test ! -f /archive/%f.gz &&
        gzip -c %p > /archive/%f.tmp &&
        mv /archive/%f.tmp /archive/%f.gz
    volumes:
      - du-lieu:/var/lib/postgresql
      - backup:/backup
      - wal:/archive
      - ./ban-hang.sh:/ban-hang.sh:ro

  cuu:
    <<: *postgres
    profiles: [cuu]
    volumes:
      - du-lieu-cuu:/var/lib/postgresql
      - backup:/backup:ro
      - wal:/archive:ro
      - ./khoi-phuc.sh:/khoi-phuc.sh:ro

volumes:
  du-lieu:
  du-lieu-cuu:
  backup:
  wal:
```

File `tao-du-lieu.sql`, 2 triệu đơn hàng trong một năm:

```sql
DROP TABLE IF EXISTS orders;
CREATE TABLE orders (
  id         bigserial PRIMARY KEY,
  created_at timestamptz NOT NULL DEFAULT clock_timestamp(),
  customer   int NOT NULL,
  total      int NOT NULL,
  note       text
);
INSERT INTO orders (created_at, customer, total, note)
SELECT now() - (random() * interval '365 days'),
       (random() * 50000)::int,
       (random() * 900)::int * 1000 + 50000,
       md5(i::text)
FROM generate_series(1, 2000000) AS i;
CREATE INDEX ON orders (customer);
CREATE INDEX ON orders (created_at);
```

File `ban-hang.sh`, khách giả, mỗi giây một đơn:

```bash
#!/bin/sh
# Giả làm khách mua hàng: mỗi giây một đơn, tới khi có file /tmp/dung
rm -f /tmp/dung
while [ ! -f /tmp/dung ]; do
  psql -U postgres -d shop -qc \
    "INSERT INTO orders (customer, total) VALUES (1, 99000)"
  sleep 1
done
```

File `khoi-phuc.sh`, dùng ở Lab 2:

```bash
#!/bin/sh
# Dựng lại thư mục dữ liệu từ bản base và WAL đã cất.
# Tham số 1 (nếu có): thời điểm muốn quay về.
set -eu
D=/var/lib/postgresql/18/docker
rm -rf "$D"
mkdir -p "$D"
chmod 700 "$D"
cp -a /backup/base/. "$D"/
cat >> "$D/postgresql.auto.conf" <<'CONF'
restore_command = 'test -f /archive/%f.gz && gunzip -c /archive/%f.gz > %p'
recovery_target_action = 'promote'
CONF
if [ -n "${1:-}" ]; then
  echo "recovery_target_time = '$1'" >> "$D/postgresql.auto.conf"
fi
touch "$D/recovery.signal"
echo "Đã chuẩn bị xong, đích: ${1:-mới nhất có thể}"
```

#### Bước 2. Chạy database và nạp dữ liệu

Lệnh đầu trao hai thư mục backup cho user `postgres`, chỉ cần chạy một lần.

```bash
docker compose run --rm -u root --no-deps db \
  chown postgres:postgres /backup /archive
docker compose up -d --wait
```

Tạo lệnh tắt `sql`, dùng cho cả hai lab, và nạp dữ liệu (vài giây đến một phút):

```bash
sql() { docker compose exec -T db psql -U postgres -d shop -Atc "$1"; }
docker compose exec -T db psql -U postgres -d shop -q < tao-du-lieu.sql
sql "select count(*), pg_size_pretty(pg_database_size('shop')) from orders"
```

Mong đợi (dung lượng có thể lệch vài MB, dòng `NOTICE` về bảng chưa tồn tại là bình thường):

```text
2000000|285 MB
```

#### Bước 3. Mở cửa hàng rồi backup trong lúc đang bán

`ban-hang.sh` chạy trong container, mỗi giây thêm một đơn. `pg_dump` không chặn việc ghi.

```bash
docker compose exec -d db sh /ban-hang.sh
sleep 5
time docker compose exec -T db pg_dump -U postgres -Fc \
  -f /backup/shop.dump shop
docker compose exec -T db pg_dumpall -U postgres --globals-only \
  -f /backup/roles.sql
docker compose exec -T db ls -lh /backup
```

`shop.dump` khoảng 77 MB, máy mẫu dump mất 6 giây. `roles.sql` giữ role và mật khẩu, thứ mà dump của một database không có.

#### Bước 4. Tai nạn

Để cửa hàng bán thêm một phút, ghi giờ, rồi "lỡ tay" xóa bảng.

```bash
sleep 60
date +%T
sql "select count(*), max(created_at) from orders"
sql "drop table orders"
docker compose exec -T db touch /tmp/dung
```

**Ghi lại** giờ xóa và dòng kết quả trước đó: số đơn và giờ đơn mới nhất. Đồng hồ RTO bắt đầu chạy.

#### Bước 5. Khôi phục vào một database mới

Không restore đè lên database hỏng: bạn có thể còn cần lấy gì đó từ nó.

```bash
docker compose exec -T db createdb -U postgres shop_moi
time docker compose exec -T db pg_restore -U postgres -d shop_moi \
  --exit-on-error /backup/shop.dump
docker compose exec -T db psql -U postgres -d shop_moi -Atc \
  "select count(*), max(created_at) from orders"
```

Máy mẫu restore mất 5 giây. Số đơn **ít hơn** con số trước khi xóa.

#### Bước 6. Kiểm tra xong thì đổi tên, mở bán lại

```bash
docker compose exec -T db psql -U postgres -d postgres \
  -c "ALTER DATABASE shop RENAME TO shop_hong" \
  -c "ALTER DATABASE shop_moi RENAME TO shop"
sql "select count(*), max(created_at) from orders"
date +%T
```

Giờ thứ hai trừ giờ lúc xóa là **RTO thực tế**. Giờ xóa trừ giờ của đơn mới nhất vừa thấy là **RPO thực tế**. Khi đã chắc chắn, mới bỏ bản hỏng:

```bash
docker compose exec -T db dropdb -U postgres shop_hong
```

### Ghi lại kết quả Lab 1

| Phép đo | Máy mẫu | Máy của bạn |
|---|---|---|
| Thời gian pg_dump (285 MB, file 77 MB) | 6 giây | |
| Thời gian pg_restore | 5 giây | |
| RPO thực tế: từ lúc dump tới lúc xóa | 67 giây, mất 65 đơn | |
| RTO thực tế khi chạy liền các lệnh, không tính người gõ | khoảng 5 giây | |

RTO của bạn khi gõ tay sẽ lớn hơn nhiều, và đó mới là con số thật: nó gồm cả lúc bạn đọc lại lệnh và phân vân.

### Tự kiểm tra Lab 1

- [ ] Giải thích được vì sao mất đúng số đơn đó, không nhiều hơn, không ít hơn.
- [ ] Trả lời được: muốn RPO 5 phút chỉ bằng pg_dump thì phải dump bao lâu một lần, và vì sao làm vậy không ổn với database 200 GB.
- [ ] Đã restore vào database mới, không đè lên database hỏng.

## Lab 2. Quay về đúng trước lệnh xóa, rồi mất luôn cả máy

**Mục tiêu:** từ một bản base và WAL đã cất, khôi phục tới đúng thời điểm trên một máy khác; sau đó xóa hẳn dữ liệu của máy chính và đo xem còn lại gì.

### Chuẩn bị

- [ ] Làm ngay sau Lab 1, cùng terminal, container `db` vẫn đang chạy.
- [ ] Đã hiểu `archive_command` trong `compose.yaml`: mỗi file WAL đầy, hoặc sau 30 giây, được nén và chép sang volume `wal`.

#### Bước 1. Chụp bản base và kiểm tra nó

```bash
docker compose exec -T db pg_basebackup -U postgres -D /backup/base \
  -c fast -X stream
docker compose exec -T db pg_verifybackup /backup/base
```

Mong đợi `backup successfully verified`. Máy mẫu chụp mất 1 giây, bản base khoảng 324 MB.

#### Bước 2. Bán tiếp, rồi xóa sạch đơn hàng

`T` là mốc bạn muốn quay về: ngay trước lệnh xóa. Ngoài đời, mốc này lấy từ log.

```bash
docker compose exec -d db sh /ban-hang.sh
sleep 40
T=$(sql "select clock_timestamp()"); echo "$T"
sql "select count(*), max(created_at) from orders"
sql "delete from orders"
sleep 10
sql "select count(*) from orders"
sql "select pg_switch_wal()"
```

Sau lệnh xóa khách vẫn mua, nên bảng có khoảng 10 đơn mới. `pg_switch_wal()` đóng file WAL hiện tại để nó được cất ngay.

#### Bước 3. Khôi phục trên máy khác tới mốc T

Service `cuu` là một máy sạch, chỉ đọc được kho backup và kho WAL.

```bash
docker compose --profile cuu run --rm cuu sh /khoi-phuc.sh "$T"
docker compose --profile cuu up -d --wait cuu
cuu() { docker compose exec -T cuu psql -U postgres -d shop -Atc "$1"; }
until [ "$(cuu 'select pg_is_in_recovery()')" = f ]; do sleep 1; done
cuu "select count(*), max(created_at) from orders"
docker compose --profile cuu logs cuu | grep -E "recovery|redo done"
```

Số đơn **bằng đúng** con số trước lệnh xóa, đơn mới nhất cách `T` dưới một giây. Trong log có dòng tương tự:

```text
LOG:  recovery stopping before commit of transaction 899, time ...
LOG:  archive recovery complete
```

#### Bước 4. Đưa đơn hàng về database đang chạy

Khôi phục xong trên `cuu` chưa phải là xong. Chép bảng về, giữ nguyên các đơn khách đặt sau lệnh xóa.

```bash
docker compose exec -T cuu psql -U postgres -d shop \
  -c "COPY orders TO STDOUT" |
  docker compose exec -T db psql -U postgres -d shop \
  -c "COPY orders FROM STDIN"
sql "select count(*) from orders"
```

Số đơn bằng bản khôi phục cộng các đơn đặt sau lệnh xóa. Bản khôi phục đã xong việc, xóa nó đi:

```bash
docker compose --profile cuu rm -sf cuu
```

#### Bước 5. Mất cả máy database

Lần này không còn gì ngoài kho backup và kho WAL. Không đặt mốc: lấy lại được tới đâu hay tới đó.

```bash
sleep 30
LAST=$(sql "select clock_timestamp()"); echo "$LAST"
docker compose kill db
docker compose run --rm --no-deps db sh -c 'rm -rf /var/lib/postgresql/18'
docker compose --profile cuu run --rm cuu sh /khoi-phuc.sh
docker compose --profile cuu up -d --wait cuu
until [ "$(cuu 'select pg_is_in_recovery()')" = f ]; do sleep 1; done
cuu "select count(*), max(created_at), '$LAST' - max(created_at) from orders"
```

Cột cuối là khoảng dữ liệu đã mất. Với `archive_timeout=30` nó không quá khoảng 30 giây. Máy mẫu mất 12 giây.

### Ghi lại kết quả Lab 2

| Phép đo | Máy mẫu | Máy của bạn |
|---|---|---|
| Chụp bản base | 1 giây | |
| Khôi phục tới mốc T, kể cả chép bản base | 5 giây | |
| Khoảng cách từ đơn cuối lấy lại được tới mốc T | 0,5 giây | |
| Mất cả máy: khoảng dữ liệu không lấy lại được | 12 giây | |

So với Lab 1: dump mất 67 giây dữ liệu và chỉ có thể tốt bằng lịch dump. WAL giảm con số đó xuống dưới một giây khi database còn sống, và dưới `archive_timeout` khi mất cả máy. Đổi lại kho WAL lớn dần: xem bằng lệnh dưới, và hệ thống thật phải có luật dọn.

```bash
docker compose --profile cuu exec -T cuu du -sh /archive /backup
```

### Tự kiểm tra Lab 2

- [ ] Giải thích được vì sao phải khôi phục ra máy khác thay vì ghi đè máy đang chạy.
- [ ] Nói được điều gì xảy ra với đơn đặt **sau** mốc T trong bản khôi phục.
- [ ] Chỉ ra được dòng cấu hình quyết định RPO khi mất cả máy.
- [ ] Biết lệnh nào cho thấy archive đang lỗi: `sql "select * from pg_stat_archiver"`, cột `failed_count`.

### Dọn dẹp

```bash
docker compose --profile cuu down -v
cd ~ && rm -r ~/kien-truc/dr-lab
```

### Nếu bị vướng

| Bạn thấy | Thử cách này |
|---|---|
| `Permission denied` khi ghi vào /archive hoặc /backup | Quên lệnh `chown` ở bước 2. Chạy lại, rồi `docker compose restart db`. |
| Container mãi `unhealthy`, log trống hoặc đứng ở giữa | Gặp trên máy lab Ubuntu 26.04, do AppArmor. Chỉ cho lab: thêm `security_opt: ["apparmor=unconfined"]` vào `db` và `cuu`. |
| `database "shop" is being accessed by other users` | Khách giả còn chạy. `docker compose exec -T db touch /tmp/dung`, đợi 2 giây. |
| `directory "/backup/base" exists but is not empty` | Đã chụp một lần rồi. Xóa: `docker compose exec -T db rm -rf /backup/base`. |
| `recovery ended before configured recovery target was reached` | WAL chứa mốc T chưa được cất. Chạy `pg_switch_wal()`, đợi vài giây, khôi phục lại. |
| `archive_command` lỗi mãi sau khi làm lại lab | Volume `wal` còn file của lần trước. `docker compose --profile cuu down -v` rồi làm lại từ đầu. |
| `sql` hoặc `cuu: command not found` | Bạn đã mở terminal mới. Dán lại dòng tạo lệnh tắt. |

## Lab 3. Thiết kế DR cho shop-api khi yêu cầu chặt hơn

**Mục tiêu:** từ bản thiết kế ở Bài 04, đổi kế hoạch DR theo yêu cầu mới và chứng minh nó đạt, bằng con số và runbook.

### Chuẩn bị

- [ ] Đã đọc Bài 03 phần bốn chiến lược DR, và Bài 04.
- [ ] Giấy bút, hoặc diagrams.net, và một file Markdown trống.

### Đề bài

shop-api đang chạy ở ap-southeast-1 như Bài 04: ECS Fargate hai AZ, RDS Multi-AZ, ảnh trên S3. Một đối tác lớn ký hợp đồng và đòi:

- Mất cả Region: bán lại được sau tối đa **30 phút**, mất tối đa **1 phút** đơn hàng.
- Xóa nhầm dữ liệu: vẫn RPO 5 phút, RTO 1 giờ.
- Kẻ xấu chiếm được admin production: vẫn còn một bản khôi phục được.
- Chi phí hạ tầng tăng thêm không quá **250 USD** mỗi tháng.

#### Bước 1. Chia dữ liệu thành bậc

| Dữ liệu | RPO | RTO | Bảo vệ bằng gì |
|---|---|---|---|
| Đơn hàng | | | |
| Ảnh sản phẩm | | | |
| Cache, phiên | | | |
| Hạ tầng, image, secret | | | |

#### Bước 2. Chọn chiến lược và vẽ

Chọn một trong bốn mức ở Bài 03. Vẽ hai Region, ghi rõ thứ gì đang chạy ở Region dự phòng, thứ gì chỉ dựng khi cần. Viết một câu cho mỗi mức bị loại.

#### Bước 3. Chia 30 phút thành từng đoạn

Liệt kê từ lúc Region hỏng tới lúc khách đặt được đơn, ghi số phút cho mỗi đoạn. Tổng không quá 30.

#### Bước 4. Viết runbook

Không quá một trang. Có người quyết, điều kiện kích hoạt, bước chặn ghi ở vùng cũ, bước kiểm tra.

#### Bước 5. Lên lịch diễn tập

Diễn tập gì, bao lâu một lần, đo con số nào, ai ghi.

### Tự chấm Lab 3 (10 điểm)

| Tiêu chí | Điểm |
|---|---|
| Đặt RPO, RTO theo từng loại dữ liệu, không dùng một cặp số cho tất cả | 1 |
| Chiến lược đạt được 30 phút và 1 phút, giải thích vì sao backup & restore không đủ | 2 |
| Có đường riêng cho xóa nhầm, không dựa vào replica | 2 |
| Có bản sao ở tài khoản khác, có khóa không cho xóa | 1 |
| Các đoạn thời gian cộng lại không quá 30 phút, có tính phát hiện và quyết định | 1 |
| Runbook chặn ghi ở vùng cũ trước khi mở vùng mới | 2 |
| Ước tính tiền tăng thêm, dưới 250 USD | 1 |

- [ ] Đã tự chấm trước khi mở bài mẫu.

<details>
<summary>Bài mẫu Lab 3: pilot light ở Tokyo</summary>

Backup & restore không đạt: dựng database từ bản sao và dựng hạ tầng từ đầu khó xong trong 30 phút. Warm standby đạt nhưng trả tiền cho app chạy cả ngày mà đề bài không đòi. **Pilot light** vừa đủ: database luôn nhận dữ liệu ở Tokyo, app chỉ tăng từ 0 khi cần.

| Dữ liệu | RPO | RTO | Bảo vệ bằng gì |
|---|---|---|---|
| Đơn hàng, thanh toán | 1 phút | 30 phút | Replica đọc ở Tokyo, cộng backup theo thời điểm |
| Ảnh sản phẩm | 15 phút | 30 phút | S3 versioning và Cross-Region Replication |
| Cache, phiên đăng nhập | Không cần | 30 phút | Tạo cache trống, khách đăng nhập lại |
| Hạ tầng, image, secret | Theo Git | 30 phút | Terraform, ECR replication, secret replica |

**Hai đường, hai công cụ.** Replica ở Tokyo lo việc mất Region, độ trễ thường vài giây, cảnh báo khi quá 30 giây. Xóa nhầm thì replica cũng mất theo, nên đường này dùng point-in-time recovery của RDS. Admin bị chiếm thì còn bản ở tài khoản backup, khóa bằng Vault Lock.

| Đoạn | Phút |
|---|---|
| Cảnh báo kêu, gọi được người quyết | 5 |
| Xác nhận Region chính mất, quyết định chuyển | 5 |
| Cô lập: chặn ghi, đưa số task vùng cũ về 0 | 3 |
| Promote replica thành primary | 7 |
| terraform apply: NAT, tăng ECS từ 0 lên 3 task | 6 |
| Đặt thử một đơn, xem số liệu | 3 |
| Đổi công tắc failover DNS, báo mọi người | 1 |
| **Tổng** | **30** |

```markdown
# Mất Region ap-southeast-1
Ai quyết: trưởng nhóm, vắng thì người trực
Dùng khi: ALB và database ở Singapore không phản hồi quá 5 phút,
          và trang trạng thái của AWS xác nhận sự cố Region
1. Ghi giờ. Báo cả nhóm.
2. Chặn ghi ở Singapore (nếu còn vào được): số task = 0
3. Xem ReplicaLag cuối cùng, ghi lại: đó là phần dữ liệu có thể mất
4. Promote replica ở Tokyo. Chờ trạng thái available
5. terraform apply trong envs/dr, đặt desired_count = 3
6. Đặt một đơn thử. Đếm đơn trong 1 giờ gần nhất
7. Bật công tắc failover DNS sang Tokyo
8. Báo khách. KHÔNG bật lại Singapore cho tới khi có kế hoạch đưa về
```

| Tiền tăng thêm (ước tính, đơn giá tra tháng 12/2026) | USD/tháng |
|---|---|
| RDS read replica db.t4g.medium ở Tokyo, 50 GB | ≈ 81 |
| ALB tạo sẵn ở Tokyo | ≈ 18 |
| Chép ảnh, log, image, secret liên Region | ≈ 10 |
| Backup sang tài khoản riêng, có Vault Lock | ≈ 10 |
| **Tổng thêm mỗi tháng** | **≈ 120** |

**Diễn tập:** mỗi tháng restore thử từ tài khoản backup; mỗi quý đọc runbook tại bàn; mỗi 6 tháng chuyển thật sang Tokyo ngoài giờ cao điểm rồi chuyển về. Số phút trong bảng là giả định cho tới lần diễn tập đầu tiên. Promote replica là đoạn bất định nhất, phải đo.

</details>

## Quiz nhanh

Mỗi câu có một đáp án đúng. Câu 1 đến 7 thuộc Bài 03, câu 8 đến 14 thuộc Bài 04.

### Câu 1

shop-api chạy hai app và RDS Multi-AZ. Lúc 14:00 một người chạy DELETE thiếu WHERE trên bảng orders. Thứ gì đưa dữ liệu về được?

- **A.** Chuyển sang standby của Multi-AZ
- **B.** Khôi phục tới thời điểm ngay trước 14:00
- **C.** Khởi động lại database để hủy lệnh vừa chạy
- **D.** Tăng thêm một read replica rồi đọc từ đó

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Standby và replica nhận lệnh xóa gần như ngay lập tức. Lệnh đã commit thì khởi động lại không hủy được. Chỉ bản của quá khứ mới giúp. ([Bài 03 trang 4](../slides/03-backup-and-disaster-recovery.pdf))

</details>

### Câu 2

Backup chạy lúc 01:00 mỗi ngày, không cất log. Ổ đĩa hỏng lúc 19:00, khôi phục xong lúc 21:00. RPO thực tế là bao nhiêu?

- **A.** 2 giờ
- **B.** 20 giờ
- **C.** 18 giờ
- **D.** 24 giờ

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** RPO tính từ bản backup cuối tới lúc sự cố: 01:00 tới 19:00 là 18 giờ dữ liệu. 2 giờ là thời gian ngừng, tức RTO thực tế. ([Bài 03 trang 6](../slides/03-backup-and-disaster-recovery.pdf))

</details>

### Câu 3

Lệnh sai chạy lúc 10:30:00. Bạn khôi phục bằng point-in-time recovery, đặt đích 10:30:05 cho chắc. Chuyện gì xảy ra?

- **A.** Lệnh sai được phát lại, dữ liệu vẫn hỏng
- **B.** PostgreSQL tự nhận ra lệnh sai và bỏ qua
- **C.** Bản khôi phục mất 5 giây dữ liệu trước lệnh đó
- **D.** Khôi phục thất bại vì đích nằm sau sự cố

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** WAL được phát lại theo thứ tự tới đích. Đích sau lệnh sai thì lệnh đó cũng được phát lại. Đích phải nằm trước nó. ([Bài 03 trang 13](../slides/03-backup-and-disaster-recovery.pdf))

</details>

### Câu 4

Kẻ tấn công lấy được quyền admin của tài khoản production. Bản backup nào nhiều khả năng còn nguyên?

- **A.** Snapshot trong cùng tài khoản, gắn tag “không xóa”
- **B.** File dump trên ổ đĩa của một máy riêng trong VPC
- **C.** Bản chép sang Region khác, vẫn thuộc tài khoản đó
- **D.** Bản chép sang tài khoản khác, khóa ở compliance mode

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Admin xóa được gần mọi thứ trong tài khoản mình, ở mọi Region. Tag chỉ là nhãn. Tài khoản khác cộng khóa bất biến mới chặn được. ([Bài 03 trang 15](../slides/03-backup-and-disaster-recovery.pdf))

</details>

### Câu 5

Sau khi khôi phục RDS tới một thời điểm, app vẫn hiện dữ liệu hỏng. Nguyên nhân hay gặp nhất là gì?

- **A.** RDS cần một ngày để áp dụng bản khôi phục
- **B.** App vẫn trỏ vào endpoint của database cũ
- **C.** Phải bật Multi-AZ thì bản khôi phục mới chạy
- **D.** Log giao dịch chỉ được dùng khi có snapshot mới

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Point-in-time restore tạo ra một database mới có endpoint khác. Database cũ không bị sửa, nên phải trỏ app sang. ([Bài 03 trang 18](../slides/03-backup-and-disaster-recovery.pdf))

</details>

### Câu 6

Ở vùng dự phòng, database đang nhận dữ liệu, còn máy app chưa tạo. Gửi request vào đó lúc này thì không có ai trả lời. Đây là mức nào?

- **A.** Warm standby
- **B.** Active / active
- **C.** Pilot light
- **D.** Backup & restore

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Dữ liệu được giữ sống, phần tính toán chưa chạy là pilot light. Warm standby đã phục vụ được, dù ít. Backup & restore thì database cũng chưa có. ([Bài 03 trang 22](../slides/03-backup-and-disaster-recovery.pdf))

</details>

### Câu 7

Đang chuyển sang Region B, một người đề nghị đổi DNS ngay, chưa cần chặn ghi ở Region A “vì A đằng nào cũng hỏng”. Rủi ro lớn nhất là gì?

- **A.** Hai vùng cùng nhận đơn, dữ liệu tách đôi
- **B.** DNS ở vùng B không phân giải được tên miền
- **C.** Region B không đủ quota để khởi động máy
- **D.** Bản backup ở Region B bị ghi đè

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** A có thể chỉ hỏng một phần hoặc sống lại giữa chừng. Khách còn DNS cũ vẫn ghi vào A trong khi B đã ghi. Gộp lại sau rất khó. ([Bài 03 trang 24](../slides/03-backup-and-disaster-recovery.pdf))

</details>

### Câu 8

Đồng nghiệp vẽ thêm một cụm Kafka vào thiết kế shop-api. Câu hỏi nào nên hỏi đầu tiên?

- **A.** Kafka phiên bản nào mới nhất và cài thế nào?
- **B.** Cần mấy broker để trông cho giống hệ thống lớn?
- **C.** Có nên đổi luôn database cho hợp với Kafka?
- **D.** Yêu cầu nào có số mà hàng đợi đang có không đáp ứng được?

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Mỗi hộp phải có con số đòi nó. Với 5.000 đơn mỗi ngày, một hàng đợi managed đã thừa, Kafka chỉ thêm việc vận hành. ([Bài 04 trang 7](../slides/04-architecture-design-practice.pdf))

</details>

### Câu 9

Trong VPC của shop-api, task ứng dụng nên nằm ở đâu và nhận kết nối từ đâu?

- **A.** Public subnet, cổng 8080 mở cho mọi nơi
- **B.** Private subnet, cổng 8080 chỉ từ security group của ALB
- **C.** Private subnet, mọi cổng cho cả dải VPC
- **D.** Public subnet, chỉ cho phép IP của đội vận hành

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Khách đi qua ALB ở public subnet. App không cần địa chỉ công cộng, và chỉ tin đúng một nguồn là security group của ALB. ([Bài 04 trang 12](../slides/04-architecture-design-practice.pdf))

</details>

### Câu 10

Đội 4 người, chưa ai từng vận hành Kubernetes, có 2 service container và tải đều. Chọn chỗ chạy nào hợp lý nhất?

- **A.** EKS, để sau này không phải chuyển đổi
- **B.** Tự dựng cluster trên EC2 cho rẻ nhất
- **C.** ECS trên Fargate, ghi lại khi nào xem lại
- **D.** App Runner, vì ít phải cấu hình nhất

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Chọn theo đội: Fargate không phải quản máy hay nâng cluster. EKS trả công vận hành cho thứ chưa cần, App Runner đã đóng với khách mới. ([Bài 04 trang 14](../slides/04-architecture-design-practice.pdf))

</details>

### Câu 11

API commit đơn hàng vào PostgreSQL xong thì bị tắt, chưa kịp gửi message vào SQS. Cách nào chắc chắn không sót email?

- **A.** Ghi việc vào bảng outbox trong cùng transaction với đơn
- **B.** Gửi message trước rồi mới commit đơn hàng
- **C.** Tăng số task shop-api để ít khi bị tắt
- **D.** Cho worker chạy mỗi giờ một lần thay vì liên tục

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Đơn và “việc cần gửi” cùng commit hoặc cùng không. Gửi trước commit thì có thể gửi email cho đơn không tồn tại. ([Bài 04 trang 15](../slides/04-architecture-design-practice.pdf))

</details>

### Câu 12

Cần đổi tên cột phone thành phone_e164 trong khi service vẫn chạy và deploy kiểu rolling. Bước đầu tiên là gì?

- **A.** Chạy ALTER TABLE đổi tên cột rồi deploy ngay
- **B.** Tắt service vài phút vào ban đêm để đổi
- **C.** Deploy app chỉ đọc phone_e164 trước
- **D.** Thêm cột mới cho phép trống, giữ nguyên cột cũ

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Lúc rolling, app cũ và mới cùng chạy. Thêm cột không làm hỏng app cũ; đổi tên hay đọc cột chưa có đều làm một bên lỗi. ([Bài 04 trang 19](../slides/04-architecture-design-practice.pdf))

</details>

### Câu 13

Bản ước tính cho thấy CloudFront là khoản lớn nhất, do ảnh sản phẩm 200 KB. Việc nào giảm tiền nhiều nhất mà ít rủi ro nhất?

- **A.** Bỏ một NAT gateway, để hai AZ dùng chung
- **B.** Nén và đổi cỡ ảnh, đặt thời hạn cache dài
- **C.** Chuyển database về Single-AZ
- **D.** Giảm số task shop-api còn một

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Ảnh nhỏ đi 4 lần thì tiền truyền giảm cỡ 4 lần. Ba cách kia tiết kiệm ít hơn và đổi bằng availability. ([Bài 04 trang 25](../slides/04-architecture-design-practice.pdf))

</details>

### Câu 14

Đề bài cho mất Region được ngừng 4 giờ và mất 15 phút dữ liệu. Thiết kế nào vừa đủ?

- **A.** Active/active ở hai Region
- **B.** Warm standby chạy đủ cỡ ở Region thứ hai
- **C.** Chép backup và log sang Region khác, dựng máy bằng Terraform
- **D.** Chỉ dựa vào Multi-AZ trong Region chính

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Mục tiêu 4 giờ và 15 phút đạt được bằng backup & restore liên Region, rẻ nhất. Multi-AZ không giúp khi mất cả Region, hai cách đầu trả tiền dư. ([Bài 04 trang 24](../slides/04-architecture-design-practice.pdf))

</details>

## Bạn đang ở đâu?

- **12 đến 14 câu:** bạn đã đi hết khóa. Hãy tự chọn một hệ thống quen thuộc và thiết kế nó theo sáu bước của Bài 04.
- **8 đến 11 câu:** mở lại các trang ghi cạnh câu sai, đọc lướt là đủ.
- **Dưới 8 câu:** xem lại Bài 03 và Bài 04, rồi làm lại Lab 2.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
