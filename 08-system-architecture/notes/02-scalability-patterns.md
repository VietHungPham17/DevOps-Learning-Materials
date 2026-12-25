# Bài 02: Các mẫu kiến trúc để mở rộng hệ thống

> Xem bản trình chiếu có sơ đồ đầy đủ: [02-scalability-patterns.pdf](../slides/02-scalability-patterns.pdf) | Thực hành: [Lab & Quiz](../labs/01-02-architecture-patterns-lab-quiz.md) | [Mục lục Module 8](../README.md)

Mỗi mẫu trong bài này gỡ đúng một loại nút thắt. Biết hệ thống đang nghẽn ở đâu rồi mới chọn mẫu, nếu không bạn chỉ thêm việc cho mình. Nên đọc trước [Bài 01](01-architecture-principles.md), nhất là phần ước lượng tải và định luật Little.

## 1. Thêm máy cho đúng cách

*Slide trang 3 đến 7*

### Mở rộng dọc và ngang

| | Mở rộng dọc: máy to hơn | Mở rộng ngang: nhiều máy hơn |
|---|---|---|
| Phải sửa app? | Không | Có, app phải stateless |
| Lúc nâng cấp | Thường phải khởi động lại | Không dừng, thêm máy vào là xong |
| Giới hạn | Máy to nhất có bán | Phần dùng chung phía sau, như database |
| Hợp với | Database, app chưa đông | App, worker, những thứ chép ra được |

Đừng coi thường mở rộng dọc. Mười phút đổi máy có khi rẻ hơn hai tháng sửa kiến trúc.

### App phải stateless

Stateless nghĩa là app không giữ gì riêng giữa hai request. Hệ thống vẫn có dữ liệu, chỉ là dữ liệu nằm ở **nơi dùng chung**. Ba thứ hay bị giữ lại trong máy:

| Đang nằm trong máy | Chuyển đi đâu |
|---|---|
| Phiên đăng nhập, giỏ hàng | Redis hoặc database |
| File khách tải lên | Object storage |
| Việc hẹn giờ | Chạy ở một chỗ, nếu không hai app cùng gửi một email |

> [!TIP]
> Cách thử: xóa một container app bất kỳ rồi bấm tiếp trên web. Phải đăng nhập lại hay mất ảnh nghĩa là app vẫn còn giữ trạng thái.

### Load balancer và health check

Load balancer chia request ra các máy, và né máy đang hỏng.

- **Kiểm tra chủ động:** cứ vài giây hỏi `/healthz` một lần, như ALB hay Kubernetes.
- **Kiểm tra thụ động:** chờ một request thật bị lỗi rồi mới né máy đó, như nginx bản miễn phí.
- **Đừng gọi database trong health check của load balancer.** Database chậm một nhịp là tất cả app bị loại cùng lúc.
- Chính load balancer cũng có thể là điểm hỏng đơn. Bản managed trên cloud đã chạy ở nhiều AZ, tự dựng thì cần hai máy và một địa chỉ IP nhảy qua lại.

| | L4 | L7 |
|---|---|---|
| Nhìn thấy | IP, port | URL, header, cookie |
| Làm được | Chuyển kết nối | Chia theo đường dẫn, thử lại, giải mã HTTPS |
| Trên AWS | NLB | ALB |
| Hợp với | Database, game, TCP | Web, API |

```nginx
upstream shop_api {
    least_conn;
    server 10.0.1.11:8080 max_fails=3 fail_timeout=10s;
    server 10.0.2.11:8080 max_fails=3 fail_timeout=10s;
}
server {
    location / {
        proxy_pass http://shop_api;
        proxy_next_upstream error timeout;
    }
}
```

- `least_conn` đưa request tới máy đang ít kết nối nhất. Bỏ dòng này đi là chia lần lượt.
- `max_fails=3 fail_timeout=10s`: lỗi 3 lần trong 10 giây thì né máy đó 10 giây.
- `proxy_next_upstream`: máy này lỗi thì thử máy kia, khách không hay biết. Mặc định nginx không thử lại request `POST` đã gửi đi, để tránh ghi hai lần.

**Sticky session** ghim khách vào một máy bằng cookie. Nó chữa cháy được cho app chưa stateless, đổi lại tải lệch, và máy chết thì khách của máy đó mất phiên.

## 2. Bớt việc cho database

*Slide trang 8 đến 15*

Phần lớn hệ thống nghẽn ở đây, không phải ở app.

### Cache ở nhiều tầng

Trình duyệt, CDN, RAM của app, Redis, rồi mới tới database. Chặn được càng sớm thì càng rẻ.

| Nên cache | Đừng cache |
|---|---|
| Đọc nhiều, ít đổi: danh mục, trang chủ, ảnh | Số tồn kho ngay lúc bấm mua, số dư |
| Tính lâu mà ai cũng xem như nhau: bảng xếp hạng | Trang riêng của từng khách ở CDN, dễ đưa nhầm người |

Database là nơi duy nhất giữ sự thật. Xóa sạch mọi tầng cache thì hệ thống chậm đi, nhưng không được mất dữ liệu nào.

### Cache-aside

Hỏi cache trước. Không có thì hỏi database, rồi cất lại vào cache cho lần sau.

```python
def lay_gia(ma):
    khoa = f"gia:{ma}"
    co = kho.get(khoa)
    if co is not None:
        return co
    moi = hoi_db(ma)
    kho.set(khoa, moi, ex=60)      # cũ tối đa 60 giây
    return moi


def doi_gia(ma, gia):
    ghi_db(ma, gia)
    kho.delete(f"gia:{ma}")        # xóa sau khi ghi, đừng ghi đè
```

TTL 60 giây là lời hứa: giá trên web cũ tối đa một phút. Con số này do người bán hàng quyết. Theo dõi thêm **tỉ lệ trúng** (hit rate): 90% nghĩa là database nhận 10 câu thay vì 100.

| Rắc rối | Khách thấy gì | Cách xử lý |
|---|---|---|
| Dữ liệu cũ | Giá trên web khác giá thật | TTL ngắn, xóa key khi sửa, kiểm tra lại giá lúc thanh toán |
| Stampede | Cứ hết hạn là site giật | Khóa để một request đi hỏi, TTL cộng thêm vài giây ngẫu nhiên |
| Redis chết | Chậm, hoặc lỗi hẳn | Timeout ngắn, bỏ qua cache mà hỏi database, có giới hạn |

Stampede là khi một key vừa hết hạn, hàng trăm request cùng thấy trống và cùng lao vào database. Ở Lab 2, hỏi 100 sản phẩm mà database nhận khoảng 150 câu: chừng 50 câu thừa là một stampede thu nhỏ.

### Database chậm thì leo từ bậc rẻ nhất

1. **Index, sửa câu SQL**: vài giờ.
2. **Connection pool**: một ngày.
3. **Cache**: vài ngày.
4. **Máy to hơn**: trả thêm tiền.
5. **Read replica**: một, hai tuần.
6. **Partition**: vài tuần.
7. **Sharding**: nhiều tháng. Phần lớn hệ thống không bao giờ cần tới.

```sql
EXPLAIN ANALYZE SELECT * FROM don_hang WHERE khach_id = 42;
-- Seq Scan, đọc 2 triệu dòng: thiếu index
CREATE INDEX CONCURRENTLY don_hang_khach_idx ON don_hang (khach_id);
```

Một câu SQL quét cả bảng thì thêm replica cũng chỉ là thêm chỗ để quét cả bảng. `CONCURRENTLY` để bảng vẫn ghi được trong lúc tạo index.

### Connection pool

Mỗi kết nối PostgreSQL là một tiến trình riêng, và `max_connections` mặc định là 100. Mỗi app 10 kết nối, chạy 6 app là 60, còn ổn. Ngày sale tăng lên 12 app là 120, vượt 100 và app mới không khởi động nổi. Khi đó đặt PgBouncer ở giữa để gom lại.

Pool to hơn không nhanh hơn. Database 4 nhân mà 200 câu chạy cùng lúc thì chúng tranh nhau và cùng chậm. Bắt đầu với 5 đến 10 kết nối mỗi app, rồi đo.

### Read replica, partition, sharding

- **Read replica** chép dữ liệu từ primary để chia bớt việc đọc, và luôn chậm một nhịp. Khách vừa ghi xong thì vài giây tới hãy đọc ở primary. Trừ tiền, trừ kho luôn đọc ở primary. Nghẽn ở phần ghi thì replica không giúp được.
- **Partition** chia một bảng thành nhiều ngăn trong cùng một máy, ví dụ theo tháng. Đáng làm khi bảng có hàng trăm triệu dòng và hay tìm theo ngày.
- **Sharding** chia dữ liệu ra nhiều máy. Đáng làm khi phần ghi vượt sức máy to nhất. Cái giá: JOIN và transaction giữa hai máy phải tự lo.

> [!WARNING]
> Replica **không phải backup**. Lệnh xóa nhầm bảng cũng được chép sang trong tích tắc. Bài 03 sẽ nói kỹ về backup và bản dự phòng.

## 3. Việc nào để sau được thì để sau

*Slide trang 16 đến 20*

### Hàng đợi và worker

Đặt một đơn mà phải lưu đơn (180 ms), gửi email (600 ms), xuất hóa đơn PDF (380 ms) và báo bên giao hàng (400 ms) thì khách chờ 1.560 ms. Email hỏng là đặt hàng cũng hỏng.

Lưu đơn, bỏ ba việc còn lại vào hàng đợi rồi trả lời ngay: khách chờ 185 ms.

```mermaid
flowchart LR
  K[Khách] -->|đặt hàng| A[shop-api]
  A -->|lưu đơn| D[(Database)]
  A -->|ghi việc| Q[Hàng đợi]
  Q --> W1[Worker email]
  Q --> W2[Worker PDF]
  Q --> W3[Worker giao hàng]
  Q -.->|hỏng quá 3 lần| L[Hàng đợi việc hỏng]
```

- Được thêm: **san phẳng đỉnh tải** và **tách sức sống**. Worker chết, khách vẫn đặt hàng được.
- Không hợp khi khách cần kết quả ngay, như kiểm tra mật khẩu hay tính tiền.
- API nên trả `202 Accepted` kèm mã để tra tiến độ.
- Công cụ quen thuộc: Redis Streams, RabbitMQ, Amazon SQS. Kafka hợp khi cần giữ lại và đọc lại dòng sự kiện.

### Một việc có thể tới hai lần

Worker trừ kho xong rồi chết trước khi báo "xong". Hàng đợi không phân biệt được chuyện đó với "chết trước khi làm", nên giao lại cho worker khác. Kho bị trừ hai lần. Kiểu giao này gọi là **at-least-once**: không mất việc, nhưng có thể trùng.

Phần lớn hàng đợi chọn vậy, vì trùng thì sửa được bằng code, còn mất thì không ai biết mà sửa. Phía khách cũng thế: mạng chập chờn, họ bấm nút hai lần.

### Idempotency

Làm hai lần, kết quả như làm một lần. Cách phổ biến là ghi mã đơn đã xử lý vào một bảng, trong **cùng transaction** với việc chính:

```sql
BEGIN;
INSERT INTO da_xu_ly (ma_don) VALUES ('DH300')
ON CONFLICT DO NOTHING;
-- thêm được 0 dòng: đã làm rồi, ROLLBACK và báo xong, dừng ở đây
UPDATE kho SET con = con - 1 WHERE ma = 'ao';
COMMIT;
```

- `ma_don` là khóa chính, nên hai worker chạy cùng lúc thì chỉ một bên thêm được.
- Trùng thì vẫn báo xong, để hàng đợi thôi giao lại.
- Tách ghi dấu và trừ kho ra hai transaction là hở: chết ở giữa sẽ mất một trong hai.

Có việc vốn đã idempotent, như đặt trạng thái "đã giao" hay xóa đơn số 5. Với API, khách gửi kèm mã duy nhất trong header `Idempotency-Key`, server thấy mã cũ thì trả lại kết quả cũ.

### Dead letter queue

Việc nào thử quá số lần, ví dụ 3 lần, thì chuyển sang một hàng đợi riêng (DLQ). Không có nó, một việc hỏng quay vòng mãi và chặn việc sau. Ba con số phải theo dõi: hàng đợi dài bao nhiêu, việc cũ nhất chờ bao lâu, và DLQ có gì không.

> [!TIP]
> Tính số worker bằng định luật Little: cao điểm 10 việc mỗi giây, mỗi việc 2 giây, cần 10 × 2 = **20 worker** để hàng đợi không dài ra.

## 4. Người khác hỏng, mình không hỏng theo

*Slide trang 21 đến 24*

### Timeout, retry, jitter

| | Quy tắc | Quên thì sao |
|---|---|---|
| Timeout | Lần gọi nào qua mạng cũng có, dài hơn p99 một chút | Luồng nằm chờ mãi, app cạn luồng |
| Retry | Tối đa 2, 3 lần, chỉ với lỗi tạm thời và việc idempotent | Trừ tiền hai lần |
| Một tầng | Chỉ một tầng thử lại | 3 tầng, mỗi tầng 3 lần: 27 lần gọi |

Thử lại ngay lập tức chỉ đánh thêm vào một server đang yếu. Hãy chờ lâu dần (backoff), và cộng phần ngẫu nhiên (jitter) để các khách không cùng quay lại một lúc:

```python
cho = min(30, 2 ** lan)     # 1, 2, 4, 8... tối đa 30 giây
cho = uniform(0, cho)       # jitter
sleep(cho)
```

Gặp `400`, `401`, `404` thì đừng thử lại. Nên thử lại: mất kết nối, `503`, và `429` sau khi chờ đủ `Retry-After`.

### Circuit breaker

Biết bên kia đang hỏng rồi thì thôi gọi, trả lỗi ngay.

| Trạng thái | Làm gì | Chuyển khi |
|---|---|---|
| Đóng | Gọi bình thường | Lỗi quá 50% trong 20 lượt gần nhất thì sang Mở |
| Mở | Trả lỗi ngay, không gọi | Sau 30 giây thì sang Hé mở |
| Hé mở | Cho vài request đi thử | Thành công thì về Đóng, vẫn lỗi thì về Mở |

Lúc mạch mở, hãy trả thứ gì còn dùng được: gợi ý sản phẩm thì trả danh sách bán chạy có sẵn, phí giao hàng thì trả mức cố định. Riêng thanh toán thì nói thật là đang lỗi và giữ nguyên giỏ hàng. Các ngưỡng trên là điểm bắt đầu, cần chỉnh theo số đo.

### Rate limiting và bulkhead

- **Rate limiting** chặn bớt ở cửa vào. Request vượt mức nhận `429`. Dùng cho đăng nhập, tìm kiếm, API đối tác.
- **Bulkhead** chia khoang bên trong: 30 luồng của app chia 20 cho đặt hàng, 10 cho gợi ý sản phẩm. Dịch vụ gợi ý treo thì chỉ mất 10 luồng đó.

```nginx
limit_req_zone $binary_remote_addr
    zone=theo_ip:10m rate=10r/s;

location /api/ {
    limit_req zone=theo_ip burst=20 nodelay;
    limit_req_status 429;
}
```

Từ chối sớm 200 request để phục vụ tử tế 100 request còn lại vẫn tốt hơn nhận cả 300 rồi tất cả cùng hết giờ.

## 5. Chia nhỏ và lớn dần

*Slide trang 25 đến 29*

### Monolith có module trước

Monolith có module là một ứng dụng, một database, nhưng bên trong chia ranh giới rõ. Microservices là mỗi phần một service, một database, gọi nhau qua mạng.

| Tách ra được gì | Phải trả gì |
|---|---|
| Mỗi nhóm deploy lúc nào tùy họ | Mỗi service một pipeline, cảnh báo riêng, thêm tracing để tìm lỗi |
| Lỗi một phần không kéo cả hệ thống | Chỉ đúng khi có timeout và mạch ngắt, không có thì ngược lại |

Lý do tốt để tách: nhiều nhóm giẫm chân nhau khi deploy, hoặc một phần cần tài nguyên khác hẳn. Tách xong mà các service vẫn chung một database và vẫn phải deploy cùng lúc thì bạn nhận hết cái giá mà không được gì.

### API gateway và saga

- **API gateway** là một cửa duy nhất cho khách: kiểm tra đăng nhập, giới hạn request, chuyển đúng service. Đừng nhét nghiệp vụ vào đây.
- **Saga** thay cho transaction chung: một việc lớn thành chuỗi bước nhỏ, mỗi bước có một bước bù. Thẻ hết tiền ở bước 3 thì trả hàng về kho, rồi hủy đơn.
- Bước không hoàn tác được, như gửi email hay giao hàng, thì xếp cuối cùng. Bước bù cũng có thể chạy hai lần, nên cũng phải idempotent.

### CAP nói cho đúng

Đừng nhớ là "chọn hai trong ba". Mạng đứt là chuyện xảy ra với bạn, không phải thứ bạn chọn. Khi đó mới phải chọn:

| Chọn | Nghĩa là | Hợp với |
|---|---|---|
| C (consistency) | Bên không chắc thì từ chối, thà lỗi còn hơn sai | Tiền, tồn kho, vé |
| A (availability) | Bên nào còn sống cũng trả lời, có thể sai, lát nữa đối chiếu | Lượt thích, giỏ hàng, lượt xem |

Chọn theo **từng loại dữ liệu**, không phải cho cả hệ thống.

### Từ một server tới 1 triệu người dùng

| Người dùng mỗi ngày | Nghẽn ở đâu | Bước kế tiếp |
|---|---|---|
| 1.000 | App và database giành RAM | Tách database ra máy riêng |
| 10.000 | Một app chết là nghỉ bán | Load balancer, 2 app stateless |
| 50.000 | Ảnh ngốn hết băng thông | Object storage và CDN |
| 100.000 | Database trả lời mãi một câu | Index, rồi cache Redis |
| 300.000 | Đặt hàng chờ email | Hàng đợi và worker |
| 600.000 | Đọc vẫn quá nhiều | Read replica, tự tăng giảm |
| 1.000.000 | Các nhóm giẫm chân nhau | Tách riêng vài service |

Các mốc chỉ là ví dụ, hệ thống của bạn có thể nghẽn theo thứ tự khác. 1 triệu người × 20 request ÷ 86.400 × 5 là khoảng 1.200 request/giây lúc cao điểm. Không cần bảy bước ngay từ đầu, chỉ cần biết **bước kế tiếp** và con số nào báo là đã tới lúc.

## Những điều đáng nhớ

- Tìm nút thắt trước, chọn mẫu sau. Thêm app không cứu được database.
- App stateless rồi mới thêm máy được. Trạng thái để ở nơi dùng chung.
- Việc có thể tới hai lần, nên worker và API đều phải idempotent.
- Lần gọi nào qua mạng cũng cần timeout, rồi mới tới retry, jitter, mạch ngắt.

## Câu hỏi tự kiểm tra

<details>
<summary>1. Thêm từ 1 lên 3 app mà số request/giây không đổi. Nghẽn ở đâu?</summary>

Ở phần dùng chung phía sau, thường là database. App chỉ ngồi chờ, nên thêm app là thêm người ngồi chờ. Lab 2 cho bạn đo đúng tình huống này.

</details>

<details>
<summary>2. Vì sao ghi dấu "đã xử lý" phải chung transaction với trừ kho?</summary>

Tách ra thì có thể chết ở giữa. Ghi dấu trước rồi chết: đơn bị coi là xong mà kho chưa trừ. Trừ kho trước rồi chết: lần sau trừ thêm lần nữa. Chung một transaction thì hoặc có cả hai, hoặc không có gì.

</details>

<details>
<summary>3. Health check của load balancer gọi thử database thì có hại gì?</summary>

Database chậm một nhịp là mọi app cùng báo "không khỏe", load balancer loại hết và khách thấy lỗi toàn site. Trong khi đó nhiều trang vẫn trả được từ cache.

</details>

---

**Tiếp theo:** làm Lab 2 và Lab 3 trong [Lab & Quiz](../labs/01-02-architecture-patterns-lab-quiz.md): tự đo 1 app so với 3 app, bật cache, rồi tắt worker xem hàng đợi giữ việc.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
