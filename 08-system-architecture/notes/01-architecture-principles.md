# Bài 01: Thế nào là một kiến trúc tốt

> Xem bản trình chiếu có sơ đồ đầy đủ: [01-architecture-principles.pdf](../slides/01-architecture-principles.pdf) | Thực hành: [Lab & Quiz](../labs/01-02-architecture-patterns-lab-quiz.md) | [Mục lục Module 8](../README.md)

Các module trước dạy từng công cụ. Module này trả lời câu khó hơn: ghép chúng lại thế nào cho hợp với bài toán của bạn. Học xong bài này, bạn đổi được "web phải chạy nhanh" thành con số, tính được hệ thống dừng bao lâu mỗi năm, và viết được một trang giải thích vì sao mình chọn như vậy.

## 1. Chọn được gì, chịu mất gì

*Slide trang 3 đến 6*

### Kiến trúc là những quyết định khó đổi về sau

Đổi tên một biến mất vài phút. Đổi loại database khi đã có một năm dữ liệu mất vài tháng. Phần kiến trúc là nhóm thứ hai: loại database, cách chia service, hợp đồng API với đối tác.

Thời gian suy nghĩ có hạn, nên hãy dành cho nhóm khó đổi. Chưa đủ thông tin thì chọn phương án dễ đổi hơn, hoặc lùi quyết định lại.

### Cùng một cửa hàng, ba quy mô

| | Mới mở | Đang lớn | Cả nước mua |
|---|---|---|---|
| Quy mô | 200 đơn/ngày, 1 người làm | 5.000 đơn/ngày, 4 người làm | 100.000 đơn/ngày, 40 người làm |
| Kiến trúc hợp lý | Một máy ảo, backup ra S3 mỗi đêm | Load balancer, hai app, database có dự phòng | Thêm CDN, cache, hàng đợi, bản đọc |
| Dừng một giờ | Mất vài đơn | Mất cả trăm đơn | Lên báo |
| Sai lầm hay gặp | Dựng cluster từ ngày đầu | Vẫn để một máy gánh hết | Vẫn deploy bằng tay |

Cả ba đều đúng. Trước khi vẽ, hãy hỏi ba câu: bao nhiêu người dùng, bao nhiêu người vận hành, dừng một giờ mất gì.

### Mỗi lựa chọn mua một thứ và trả bằng thứ khác

| Lựa chọn | Được gì | Trả bằng gì | Chưa cần khi |
|---|---|---|---|
| Thêm cache | Đọc nhanh, database nhẹ việc | Có lúc khách thấy dữ liệu cũ | Database vẫn rảnh |
| Hai AZ thay vì một | Mất một trung tâm dữ liệu vẫn chạy | Gần gấp đôi tiền máy, thêm phí truyền | Dừng vài giờ không sao |
| Dịch vụ managed | Không phải vá lỗi, canh máy | Đơn giá cao hơn, khó chuyển nhà cung cấp | Đã có người giỏi việc đó |
| Tách microservices | Từng nhóm deploy riêng | Gọi qua mạng, khó tìm lỗi | Cả đội ngồi vừa một bàn |
| Kubernetes | Tự chữa, tự tăng giảm | Phải học và nâng cấp đều | Chỉ có một, hai ứng dụng |

> [!TIP]
> Khi ai đó đề xuất công nghệ mới, hỏi đúng một câu: **"Mình sẽ mất gì?"** Không trả lời được nghĩa là chưa hiểu đủ, chứ không phải nó miễn phí.

## 2. Biến yêu cầu thành con số

*Slide trang 7 đến 11*

### Chức năng và phi chức năng

- **Chức năng** là hệ thống làm gì: xem sản phẩm, đặt hàng, gửi email. Thiếu một dòng là khách kêu ngay.
- **Phi chức năng** là làm tốt tới đâu: nhanh cỡ nào, dừng được bao lâu, mất máy thì mất bao nhiêu dữ liệu, mỗi tháng tốn bao nhiêu tiền.

Chức năng quyết định bạn viết code gì, phi chức năng quyết định kiến trúc. Quán cà phê gần nhà và trang bán vé ca nhạc đều có nút "đặt hàng", nhưng một bên chỉ cần một máy, bên kia cần phòng chờ, hàng đợi và cache.

### Đổi câu nói chung chung thành yêu cầu

| Người ta nói | Bạn hỏi lại | Viết vào yêu cầu |
|---|---|---|
| "Chạy nhanh" | Nhanh ở trang nào? Đo ở đâu? | 95% request trang sản phẩm dưới 300 ms, đo tại load balancer |
| "Ổn định" | Dừng bao lâu thì bắt đầu mất tiền? | 99,9% request thành công, tính trên 30 ngày |
| "Chịu được đông người" | Bao nhiêu người, vào giờ nào? | 120 request/giây lúc cao điểm, ngày sale gấp 3 |
| "Đừng để mất đơn" | Mất 5 phút đơn hàng có chấp nhận được không? | Mất tối đa 5 phút dữ liệu, dựng lại xong trong 1 giờ |

Con số tốt có ba phần: **đo cái gì, đo ở đâu, trong bao lâu**.

> [!NOTE]
> Dùng mốc 95% thay cho trung bình vì trung bình hay nói dối. Chín request 50 ms và một request 5 giây có trung bình 545 ms, một con số không khách nào gặp.

### Ước lượng tải trên giấy

Ví dụ: 100.000 người mỗi ngày, mỗi người 20 request.

```text
100.000 × 20 = 2.000.000 request mỗi ngày
2.000.000 ÷ 86.400 giây ≈ 23 request/giây, trung bình
23 × 5 (giờ cao điểm) ≈ 120 request/giây
```

Hệ số 5 là giả định cho shop bán nhiều buổi tối. Có số liệu thật thì thay ngay. Thiết kế theo cao điểm, và chỉ cần đúng cỡ: 100 hay 150 thì cùng một kiến trúc, 100 hay 10.000 thì khác hẳn.

| Cần biết | Phép tính | Kết quả | Nói lên điều gì |
|---|---|---|---|
| Đơn hàng một năm | 5.000 đơn × 2 KB × 365 ngày | ≈ 3,7 GB | Một database là thừa sức |
| Ảnh sản phẩm | 20.000 sản phẩm × 5 ảnh × 200 KB | 20 GB | Để ở object storage |
| Băng thông JSON | 120 request/giây × 5 KB × 8 bit | ≈ 5 Mbps | Không đáng lo |
| Băng thông ảnh | 100.000 người × 10 ảnh × 200 KB ÷ 86.400 × 5 | ≈ 93 Mbps | Chỗ nặng, cần CDN |

### Định luật Little

Số request nằm trong hệ thống cùng lúc bằng **số request mỗi giây nhân thời gian mỗi request ở lại**.

Với 120 request/giây, mỗi request ở lại 0,2 giây, luôn có khoảng 24 request đang chạy. Từ số 24 bạn chọn được số luồng và số kết nối. Khi database chậm đi và mỗi request ở lại 2 giây, con số này thành 240. Đó là lý do một chỗ chậm có thể làm cả app cạn luồng.

## 3. Tính xem hệ thống dừng bao lâu

*Slide trang 12 đến 16*

### Số chín đổi ra giờ, phút

| Availability | Dừng mỗi năm | Dừng mỗi tháng | Thường phải có gì |
|---|---|---|---|
| 99% | 3,7 ngày | 7,3 giờ | Một máy, có người sửa trong ngày |
| 99,5% | 1,8 ngày | 3,7 giờ | Một máy tốt, có cảnh báo |
| 99,9% | 8,8 giờ | 44 phút | Có dự phòng, tự chuyển, deploy không dừng |
| 99,95% | 4,4 giờ | 22 phút | Mọi thành phần có bản thứ hai ở AZ khác |
| 99,99% | 53 phút | 4,4 phút | Tự sửa hoàn toàn |
| 99,999% | 5,3 phút | 26 giây | Nhiều region, rất tốn kém |

> [!NOTE]
> **Availability khác durability.** Availability: có dùng được ngay lúc này không. Durability: dữ liệu có còn không. Amazon S3 thiết kế cho durability 11 số chín, còn cam kết availability của S3 Standard là 99,9%. Có lúc gọi không được, nhưng file vẫn còn.

### Nối tiếp thì nhân lại

Request phải đi qua **tất cả** các mắt, nên nhân các con số với nhau. Kết quả luôn thấp hơn mắt yếu nhất.

```text
load balancer × app × database
0,9999 × 0,995 × 0,995 = 0,9899, dừng khoảng 88 giờ mỗi năm
```

Dịch vụ ngoài cũng là một mắt xích. Nếu lúc đặt hàng bạn gọi cổng thanh toán và chờ nó trả lời, availability của họ nằm trong phép nhân của bạn.

### Song song thì phải hỏng cùng lúc

Lấy 1 trừ đi xác suất tất cả cùng hỏng. Thêm một app ở AZ khác, và cho database một bản dự phòng:

```text
hai app         = 1 - 0,005 × 0,005 = 0,999975
cả hệ thống     = 0,9999 × 0,999975 × 0,9995 = 0,99938
thời gian dừng  ≈ 5,5 giờ mỗi năm
```

> [!WARNING]
> Phép tính giả định hai máy hỏng độc lập. Ngoài đời chúng hay hỏng **chung**: cùng AZ, cùng một bản deploy lỗi, cùng chứng chỉ hết hạn, hoặc một máy hỏng và máy còn lại không gánh nổi tải. Dự phòng chỉ được tính khi nó **tự chuyển** và bạn **đã thử tắt**.

Các con số 99,5%, 99,95%, 99,99% ở đây là mức cam kết của AWS cho một máy EC2 hay một database, cho RDS hai AZ, và cho load balancer nhiều AZ. Cam kết là mức AWS bồi thường khi không đạt, không phải dự báo. Dùng để so các thiết kế với nhau thì tốt.

### Tìm điểm hỏng đơn

Điểm hỏng đơn (single point of failure) là thứ mà chỉ cần nó hỏng thì cả hệ thống dừng. Cách tìm: rút từng hộp ra khỏi sơ đồ rồi hỏi "khách còn mua được không?"

```mermaid
flowchart LR
  K[Khách] --> D["DNS<br/>chứng chỉ"]
  D --> N["nginx<br/>1 máy"]
  subgraph AZ["Tất cả trong một AZ"]
    N --> A1[shop-api]
    N --> A2[shop-api]
    A1 --> P["PostgreSQL<br/>1 máy"]
    A2 --> P
  end
  A1 -->|gọi thẳng| S["SMTP<br/>bên ngoài"]
  A2 -->|gọi thẳng| S
```

| Chỗ hỏng | Hậu quả | Cách gỡ |
|---|---|---|
| Tên miền, chứng chỉ | Hết hạn là cả site không vào được | Tự gia hạn, cảnh báo trước 30 ngày |
| nginx, PostgreSQL | Dừng hẳn, dù có hai app | Load balancer nhiều AZ, database có bản dự phòng |
| Một AZ | Mất điện một chỗ là mất tất cả | Đặt mỗi app ở một AZ |
| SMTP gọi thẳng | Đặt hàng treo theo máy gửi email | Đưa email vào hàng đợi, xem Bài 02 |

## 4. Sáu trụ cột để soi kiến trúc

*Slide trang 17 đến 22*

Tên gọi lấy theo AWS Well-Architected Framework. Tự đặt máy thì sáu câu hỏi này vẫn dùng được.

| Trụ cột | Câu hỏi cho shop-api |
|---|---|
| Vận hành | Deploy lúc 3 giờ chiều có ai dám không? Lỗi thì biết sau bao lâu? |
| Bảo mật | Lộ mật khẩu một máy app thì kẻ lấy được đi được tới đâu? |
| Tin cậy | Tắt ngẫu nhiên một máy thì khách có nhận ra không? Backup khôi phục thử lần cuối khi nào? |
| Hiệu năng | Khách gấp ba thì phần nào nghẽn trước? Biết nhờ đo hay nhờ đoán? |
| Chi phí | Mỗi đơn hàng tốn bao nhiêu tiền hạ tầng? Có gì đang chạy mà không ai dùng? |
| Bền vững | Có máy nào chạy cả đêm chỉ để chờ? Dữ liệu nào giữ mãi mà không ai đọc? |

### Chấm thử một hệ thống

shop-api chạy trên một server, và đây là thứ tìm được:

| Trụ cột | Bằng chứng | Mức | Việc nhỏ nhất nên làm trước |
|---|---|---|---|
| Vận hành | Deploy bằng SSH và git pull, không có cảnh báo | Kém | Một pipeline, một cảnh báo khi site chết |
| Bảo mật | Port 5432 mở ra Internet | Kém | Đóng port ngay hôm nay |
| Tin cậy | Có backup, chưa từng khôi phục thử | Kém | Khôi phục thử sang máy khác |
| Hiệu năng | p95 180 ms, CPU cao điểm 35% | Tốt | Chưa cần làm gì |
| Chi phí | Một máy, hóa đơn ổn định | Tốt | Chưa cần làm gì |
| Bền vững | Log giữ mãi, 80 GB không ai đọc | Tạm | Tự xóa log cũ hơn 30 ngày |

Ghi bằng chứng, đừng ghi cảm giác. Nếu chỉ nhìn hiệu năng, đội sẽ đi thêm cache cho một hệ thống đang rảnh, trong khi database mở toang ra Internet.

### Bảo mật nhiều lớp

Lớp nào rồi cũng có ngày cấu hình sai, nên đừng dồn hết vào một lớp. Đi từ ngoài vào: biên (CDN, WAF), đường truyền (HTTPS), mạng (subnet private), danh tính (IAM role riêng, quyền tối thiểu), dữ liệu (mã hóa, backup ở tài khoản khác).

Hai chỗ hay bị bỏ trống là **bên trong mạng**, vì tin mọi thứ trong subnet private, và **quyền xóa backup**, vì để chung tài khoản với hệ thống chính.

### Trách nhiệm chia sẻ

| Ai lo phần này? | Tự đặt máy | EC2 | RDS | Lambda, S3 |
|---|---|---|---|---|
| Dữ liệu, ai được xem | Bạn | Bạn | Bạn | Bạn |
| Code của bạn | Bạn | Bạn | Bạn (câu SQL) | Bạn |
| Phần mềm: database, runtime | Bạn | Bạn | Nhà cung cấp | Nhà cung cấp |
| Hệ điều hành, bản vá | Bạn | Bạn | Nhà cung cấp | Nhà cung cấp |
| Ảo hóa | Bạn | Nhà cung cấp | Nhà cung cấp | Nhà cung cấp |
| Máy chủ, điện, phòng máy | Bạn | Nhà cung cấp | Nhà cung cấp | Nhà cung cấp |

Hàng đầu tiên không bao giờ đổi. Đặt nhầm quyền cho một bucket S3 vẫn là việc của bạn.

### Chi phí là một yêu cầu

- Tự tăng giảm số máy chỉ có lợi khi tải lên xuống rõ. Tải phẳng cả ngày thì chạy cố định và cam kết dài hạn rẻ hơn.
- Đừng ép CPU sát 100%. Chừa chỗ cho lúc một máy hỏng, hoặc trong mấy phút máy mới đang khởi động.
- Theo dõi **chi phí trên mỗi đơn hàng**. Hóa đơn tăng gấp đôi mà đơn hàng tăng gấp ba là tin vui.

## 5. Viết ra để người khác đọc được

*Slide trang 23 đến 27*

### ADR: một trang trả lời câu "sao hồi đó làm thế?"

ADR (Architecture Decision Record) là một file ngắn, để cạnh code trong Git, mỗi file một quyết định.

```markdown
# 0003. Gửi email qua hàng đợi
Trạng thái: chấp nhận, 2026-12-10

## Bối cảnh
API gọi SMTP lúc đặt hàng. Tháng 11, SMTP
chậm 2 lần, đặt hàng dừng tổng cộng 70 phút.

## Quyết định
API ghi việc vào Redis Streams rồi trả lời.
Một worker gửi email và thử lại khi lỗi.

## Đã cân nhắc
- Chỉ giảm timeout: vẫn mất email.
- Kafka: quá nặng cho 5.000 đơn mỗi ngày.

## Hệ quả
+ SMTP hỏng, khách vẫn đặt được hàng.
- Email có thể tới trễ, có thể tới hai lần.
```

- **Bối cảnh** phải có con số. **Quyết định** viết thẳng "chúng ta làm X".
- **Đã cân nhắc** là phần quý nhất về sau: người mới khỏi đề xuất lại thứ đã loại.
- **Hệ quả** phải có ít nhất một dấu trừ. Chỉ toàn dấu cộng là quảng cáo.
- Đổi ý thì viết ADR mới và ghi ADR cũ "bị thay bởi 0009". Đừng sửa lịch sử.

### C4: vẽ theo mức phóng to

| Mức | Vẽ gì | Ai đọc |
|---|---|---|
| 1. Context | Hệ thống và thế giới quanh nó | Ai cũng đọc được |
| 2. Container | Các phần chạy riêng: web, API, database | Dev, ops, bảo mật |
| 3. Component | Bên trong một phần chạy | Dev sửa phần đó |
| 4. Code | Lớp, hàm | Hiếm khi cần vẽ |

> [!NOTE]
> Container trong C4 **không phải** Docker container. Nó là một phần chạy riêng. Với hầu hết đội nhỏ, mức 1 và 2 là đủ.

Sơ đồ tốt thì tự đứng được: mỗi hộp có tên, công nghệ, số bản; mỗi mũi tên có chiều và việc nó làm; màu có nghĩa. Cách thử: nhờ người lạ kể lại đường đi của một đơn hàng. Họ kể sai đâu, sửa hình ở đó.

### Dấu hiệu của một kiến trúc tệ

| Bạn thấy | Nghĩa là | Bắt đầu từ đâu |
|---|---|---|
| Chỉ một người dám deploy | Kiến thức nằm trong đầu, không nằm trong code | Pipeline và một trang hướng dẫn |
| Sửa một chỗ, hỏng chỗ không liên quan | Các phần dính chặt nhau | Vẽ mức 3 và tách ranh giới module |
| Dịch vụ phụ chậm, cả site đứng | Gọi thẳng, không timeout | Timeout, rồi hàng đợi |
| Không ai biết vì sao có thành phần này | Quyết định không được ghi lại | Viết ADR cho năm quyết định lớn nhất |
| Có dự phòng nhưng chưa ai thử tắt | Dự phòng trên giấy | Tắt thử ngoài giờ cao điểm, có hẹn trước |

## Những điều đáng nhớ

- Kiến trúc là đánh đổi có lý do. Hỏi "mất gì" trước khi hỏi "được gì".
- Yêu cầu phải có con số: đo cái gì, ở đâu, trong bao lâu.
- Nối tiếp thì nhân lại, song song thì lấy 1 trừ đi. Mắt yếu nhất là chỗ đáng tiền nhất.
- Viết lý do xuống giấy: ADR ngắn, sơ đồ đúng mức cho người đọc.

## Câu hỏi tự kiểm tra

<details>
<summary>1. Hai app 99% chạy song song, sau một database 99,9%. Cả hệ thống được bao nhiêu?</summary>

Hai app: 1 - 0,01 × 0,01 = 99,99%. Nối tiếp với database: 0,9999 × 0,999 = 99,89%. Lúc này database là mắt yếu nhất, thêm app thứ ba gần như không đổi gì.

</details>

<details>
<summary>2. Vì sao ADR không có dấu trừ thì đáng ngờ?</summary>

Vì quyết định nào cũng có mặt mất. Không viết ra thì hoặc người viết chưa nghĩ tới, hoặc đang giấu. Người đọc sau này sẽ gặp mặt mất đó mà không hiểu vì sao.

</details>

<details>
<summary>3. Load balancer cam kết 99,99%, sao cả hệ thống chỉ được 98,99%?</summary>

Vì phía sau nó còn một máy app và một database, mỗi thứ 99,5%. Các mắt nối tiếp thì nhân lại, nên mắt chắc không bù được cho mắt yếu.

</details>

---

**Tiếp theo:** [Bài 02: Các mẫu kiến trúc để mở rộng hệ thống](02-scalability-patterns.md), rồi làm Lab 1 trong [Lab & Quiz](../labs/01-02-architecture-patterns-lab-quiz.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
