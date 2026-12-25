# Bài 03: Backup và Disaster Recovery

> Xem bản trình chiếu có sơ đồ đầy đủ: [03-backup-and-disaster-recovery.pdf](../slides/03-backup-and-disaster-recovery.pdf) | Thực hành: [Lab & Quiz](../labs/03-04-dr-design-lab-quiz.md) | [Mục lục Module 8](../README.md)

Ai đó xóa nhầm bảng đơn hàng, hoặc cả một vùng không vào được. Bài này trả lời: bạn lấy lại được gì, mất bao lâu, và làm sao biết trước khi chuyện xảy ra.

## 1. Hỏng kiểu nào, mất bao nhiêu

*Slide trang 3 đến 8*

### Sáu kiểu thảm họa của shop-api

| Chuyện xảy ra | Thêm máy, thêm AZ có cứu? | Thứ cứu được |
|---|---|---|
| Một máy app chết | Có | Load balancer, tự thay máy |
| Mất một AZ | Có, nếu đã rải ra hai AZ | Multi-AZ |
| Gõ nhầm `DELETE` không có `WHERE` | Không | Backup, quay về trước lệnh đó |
| Bản deploy mới ghi sai giá suốt 3 giờ | Không | Backup và log để sửa lại |
| Lộ quyền admin, kẻ xấu xóa hoặc mã hóa dữ liệu | Không | Bản backup bất biến, tài khoản khác |
| Cả Region gặp sự cố kéo dài | Không | Kế hoạch DR ở Region khác |

> [!WARNING]
> Bốn dòng cuối có chung một điểm: dự phòng chép luôn cả lỗi sang bản kia, hoặc chết cùng nhau. Một hệ thống rất "sẵn sàng" vẫn có thể mất sạch dữ liệu.

### HA, backup và DR

- **High availability** giữ dịch vụ chạy khi một phần hỏng: hai app, hai AZ, health check. Tính bằng giây, tự động.
- **Backup** giữ một bản của quá khứ. Nó không làm web chạy tiếp, nhưng là thứ duy nhất quay được thời gian.
- **Disaster recovery (DR)** là kế hoạch đưa cả hệ thống trở lại ở chỗ khác, gồm người, quy trình và dữ liệu.

### RPO và RTO

Ví dụ: backup lúc 02:00, bảng bị xóa lúc 07:30, bán lại được lúc 09:00.

```mermaid
flowchart LR
  A["02:00<br/>bản backup cuối"] -->|"5,5 giờ dữ liệu bị mất (RPO)"| B["07:30<br/>bảng bị xóa"]
  B -->|"ngừng 1,5 giờ (RTO)"| C["09:00<br/>bán hàng trở lại"]
```

- **RPO** (recovery point objective): chấp nhận mất tối đa bao nhiêu dữ liệu. Nó quyết định backup dày tới đâu. Ở ví dụ, RPO thực tế là 5,5 giờ.
- **RTO** (recovery time objective): chấp nhận ngừng tối đa bao lâu. Nó quyết định phải chuẩn bị sẵn những gì. Ở ví dụ, RTO thực tế là 1,5 giờ.

RTO là tổng của nhiều đoạn, và lệnh restore thường không phải đoạn dài nhất:

| Đoạn | Phút |
|---|---|
| Phát hiện (khách gọi báo) | 12 |
| Gọi đúng người | 10 |
| Quyết định sửa hay khôi phục | 15 |
| Dựng máy, tìm và tải bản sao | 23 |
| Restore | 8 |
| Kiểm tra, đổi kết nối | 22 |
| **Tổng** | **90** |

### Con số đi từ tiền mất

| Loại dữ liệu | Mất thì sao | RPO | RTO |
|---|---|---|---|
| Đơn hàng, thanh toán | Mất tiền thật | 5 phút | 1 giờ |
| Sản phẩm, giá, tồn kho | Sửa tay rất mất công | 1 giờ | 1 giờ |
| Ảnh sản phẩm | Tải lên lại được | 24 giờ | 8 giờ |
| Cache, phiên đăng nhập | Khách đăng nhập lại | Không cần | Vài phút |
| Log, số liệu | Khó điều tra sự cố cũ | 24 giờ | Vài ngày |

Shop bán 5.000 đơn mỗi ngày, giờ cao điểm khoảng 600 đơn, mỗi đơn lãi giả sử 30.000 đồng: ngừng một giờ cao điểm là khoảng 18 triệu đồng. Đừng đặt một cặp số cho cả hệ thống.

## 2. Backup dùng được khi cần

*Slide trang 9 đến 16*

### 3-2-1-1-0

Ba bản dữ liệu, hai nơi lưu khác nhau, một bản ở xa, **một bản bất biến** (trong hạn giữ không ai xóa được), và **không lỗi** khi khôi phục thử. Module 2 Bài 07 đã dựng 3-2-1 bằng `pg_dump`; bài này thêm hai số cuối.

### Logical và physical backup

| | Logical: `pg_dump` | Physical: `pg_basebackup` + WAL |
|---|---|---|
| Cất cái gì | Lệnh tạo lại bảng và dữ liệu của một database | File của cả cluster, và nhật ký thay đổi |
| Quay về được lúc nào | Lúc bắt đầu dump | Bất kỳ thời điểm nào sau bản base, nếu đủ WAL |
| RPO | Khoảng cách giữa hai lần dump | Vài giây tới vài phút |
| Khôi phục một bảng | Được (`pg_restore -t`) | Phải dựng cả cluster rồi lấy bảng ra |
| Sang phiên bản lớn mới hơn | Được | Không |

Nhiều hệ thống dùng cả hai. Tự vận hành thật thì xem pgBackRest hoặc Barman.

**Full** chép hết. **Incremental** chỉ chép phần đã đổi (PostgreSQL 17 trở lên: `pg_basebackup -i`, ghép bằng `pg_combinebackup`). **WAL** là nhật ký mọi thay đổi; cất liên tục ra chỗ khác là cách kéo RPO xuống vài phút. Chuỗi đứt một mắt là mất cả phần phía sau.

### Point-in-time recovery

Lấy bản base trước đích, phát lại WAL, dừng ngay trước lần commit đầu tiên sau đích.

Cấu hình trên database chính:

```ini
archive_mode = on
archive_command = 'test ! -f /archive/%f.gz && gzip -c %p > /archive/%f.gz'
archive_timeout = 5min
```

Cấu hình trên máy khôi phục, kèm một file trống `recovery.signal` trong thư mục dữ liệu:

```ini
restore_command = 'gunzip -c /archive/%f.gz > %p'
recovery_target_time = '2026-12-25 09:49:28+00'
recovery_target_action = 'promote'
```

- Mọi thứ ghi **sau** đích cũng biến mất khỏi bản khôi phục. Khôi phục ra máy riêng rồi chép phần cần lấy về.
- Đặt đích muộn một giây là lệnh sai được phát lại.

> [!WARNING]
> `archive_command` lỗi im lặng thì WAL dồn lại tới khi đầy ổ đĩa và database dừng. Cảnh báo theo `pg_stat_archiver` và dung lượng đĩa.

### Ngoài tầm tay kẻ tấn công

Quyền admin trong một tài khoản xóa được gần như mọi thứ trong đó. Chép bản sao sang **tài khoản khác**, **khóa bất biến**, và giữ lâu hơn thời gian bạn có thể phát hiện muộn. Compliance mode không gỡ được trước hạn, nên thử với thời hạn ngắn trước.

### Cần nhiều hơn một file database

| Phải có | Hay bị quên ở chỗ |
|---|---|
| Dữ liệu database | Role và quyền: `pg_dumpall --globals-only` |
| File người dùng tải lên | Còn nằm trên ổ đĩa máy app |
| Hạ tầng (Terraform) | Phần ai đó bấm tay trên console |
| Code và image | Image chỉ có ở registry của vùng vừa mất |
| Secret, khóa mã hóa | Có backup mã hóa nhưng không có khóa mở |
| DNS, chứng chỉ | TTL dài, chứng chỉ chưa có ở vùng mới |
| Người và quyền, runbook | Runbook nằm trong hệ thống đang sập |

## 3. Backup và DR trên AWS

*Slide trang 17 đến 20*

### RDS point-in-time

- Automated backup giữ tối đa 35 ngày, log giao dịch đẩy lên S3 mỗi 5 phút.
- Khôi phục tạo ra **database mới có endpoint khác**. App phải trỏ sang, và bạn gắn lại security group, parameter group.
- Multi-AZ tự chuyển trong khoảng 60 đến 120 giây khi máy hỏng. Nó không giúp khi dữ liệu bị xóa.

### AWS Backup

| Thành phần | Làm gì |
|---|---|
| Backup plan | Khi nào chụp, giữ bao lâu, chép đi đâu; chọn tài nguyên theo tag |
| Vault và copy rule | Kho chứa, chép sang Region hoặc tài khoản khác |
| Vault Lock | Chặn xóa trong thời hạn giữ |
| Logically air-gapped vault | Kho đã khóa sẵn, tách biệt; dùng được cho RDS từ 11/2026 |
| Restore testing | Tự khôi phục thử theo lịch |

### S3

| Tính năng | Cứu được khi | Không cứu được khi |
|---|---|---|
| Versioning | Ghi đè, xóa nhầm một file | Ai đó xóa hẳn từng version |
| Object Lock | Cố xóa version trong hạn giữ | Dữ liệu sai từ lúc ghi vào |
| Cross-Region Replication | Region chính không vào được | File bị ghi đè bằng rác |

Replication chỉ chép file mới (file cũ dùng S3 Batch Replication), mặc định không chép delete marker, và chạy bất đồng bộ.

## 4. Bốn chiến lược disaster recovery

*Slide trang 21 đến 25*

| Chiến lược | Ở vùng dự phòng đang có | RPO thường đạt | RTO thường đạt |
|---|---|---|---|
| Backup & restore | Bản sao | Vài giờ, hoặc vài phút nếu cất log liên tục | Vài giờ tới một ngày |
| Pilot light | Database và bản sao, app tắt | Vài phút | Vài chục phút |
| Warm standby | Bản thu nhỏ chạy đủ | Vài giây | Vài phút |
| Active / active | Đủ cỡ, đang nhận khách | Gần 0 | Gần 0 |

Phân biệt pilot light và warm standby: gửi một request vào vùng dự phòng ngay bây giờ, nó trả lời được không?

### Chuyển vùng

1. Xác nhận vùng chính thật sự mất.
2. **Cô lập vùng cũ**, chặn ghi. Bỏ bước này là hai nơi cùng nhận đơn (split brain).
3. Nâng database vùng dự phòng thành primary.
4. Tăng số app, đặt một đơn thử.
5. Đổi DNS hoặc công tắc failover.

Chuyển vùng thường do người quyết, còn các bước sau là script. Đường về (failback) phải dựng vùng cũ thành bản chép của vùng mới, rồi mới chuyển lại.

> [!TIP]
> Hạ TTL của DNS trước khi có sự cố. TTL 1 giờ thì sau khi đổi, một số khách còn gọi vùng cũ cả giờ.

### Active / active: ghi ở đâu

| Cách | Trả bằng gì |
|---|---|
| Ghi về một nơi | Khách xa ghi chậm, mất vùng đó vẫn phải nâng vùng kia |
| Chia theo khóa | Phải biết khách thuộc vùng nào |
| Ghi mọi nơi | Xung đột: bản ghi sau thắng |

Tồn kho và tiền không hợp với kiểu ghi mọi nơi. Active/active vẫn cần backup.

## 5. Diễn tập để biết con số thật

*Slide trang 26 đến 28*

Runbook tốt: có một người quyết và một người thay, bước đầu là chặn hỏng thêm, chỉ rõ xem ở đâu, nói trước con số nào là đúng. Cất một bản ngoài hệ thống mà nó cứu.

| Mức diễn tập | Bao lâu một lần | Phát hiện được |
|---|---|---|
| Đọc runbook tại bàn | Mỗi quý | Bước thiếu, người không có quyền |
| Khôi phục thử ra môi trường riêng | Mỗi tháng | Backup hỏng, RPO và RTO thực |
| Chuyển thật sang AZ hoặc Region dự phòng | Mỗi 6 đến 12 tháng | DNS, secret, quota, đường về |

Ghi lại sau mỗi lần: RPO, RTO mục tiêu và thực, việc phải sửa.

## Những điều đáng nhớ

- Dự phòng không phải backup: chỉ bản sao của quá khứ mới gỡ được dữ liệu sai.
- RPO, RTO đặt theo từng loại dữ liệu, rồi đo lại bằng diễn tập.
- Giữ một bản ngoài tầm tay: tài khoản khác, khóa bất biến.
- Chọn bậc DR vừa đủ, trả thêm khi con số bắt buộc.

## Câu hỏi tự kiểm tra

<details>
<summary>1. Backup lúc 02:00 mỗi ngày, yêu cầu RPO 15 phút. Thiếu gì?</summary>

Thiếu việc cất log liên tục (WAL, hoặc automated backup của RDS). Dump mỗi ngày có thể mất gần 24 giờ dữ liệu, và dump 15 phút một lần thì nặng và không lớn lên được.

</details>

<details>
<summary>2. Vì sao Multi-AZ không giúp khi ai đó xóa bảng?</summary>

Vì standby nhận mọi thay đổi ngay lập tức, kể cả lệnh xóa. Nó bảo vệ khỏi máy hỏng, không khỏi lệnh sai.

</details>

<details>
<summary>3. Khôi phục RDS xong mà app vẫn thấy dữ liệu hỏng. Vì sao?</summary>

Point-in-time restore tạo database mới có endpoint khác. App còn trỏ vào database cũ.

</details>

---

**Tiếp theo:** [Bài 04: Thực hành thiết kế kiến trúc](04-architecture-design-practice.md), rồi làm [Lab & Quiz](../labs/03-04-dr-design-lab-quiz.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
