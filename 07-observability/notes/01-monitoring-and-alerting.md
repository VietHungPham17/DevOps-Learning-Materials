# Bài 01: Monitoring và Alerting, biết trước khách hàng

> Xem bản trình chiếu có sơ đồ đầy đủ: [01-monitoring-and-alerting.pdf](../slides/01-monitoring-and-alerting.pdf) | Thực hành: [Lab & Quiz](../labs/01-02-monitoring-lab-quiz.md) | [Mục lục Module 7](../README.md)

Đo đúng thứ khách cảm nhận, đặt mục tiêu bằng con số, và chỉ đánh thức người khác khi thật sự có việc phải làm.

Cả bài đi theo một tối có sự cố của `shop-api`: lúc 20:05 một bản mới lên, 45 phút sau mới hết lỗi, 2.264 request hỏng. Số liệu này do khóa học dựng ra và bạn sẽ tự tính lại ở Lab 1.

## 1. Nhìn thấy hệ thống

*Slide trang 3 đến 7*

### Cùng một lỗi, biết sớm thì khách khổ ngắn hơn một nửa

| | Khách báo trước | Máy báo trước |
|---|---|---|
| Lỗi bắt đầu | 20:05 | 20:05 |
| Đội kỹ thuật biết | 21:02, sau khi khách nhắn fanpage và chăm sóc khách hàng gọi | 20:15, cảnh báo tới máy |
| Tìm ra nguyên nhân | 21:24 | 20:31 |
| Hết lỗi | 21:50 | 20:50 |
| Khách không mua được | **105 phút** | **45 phút** |

Phần lớn thời gian mất ở chỗ không ai biết. Và nhiều khách không báo gì cả, họ sang shop khác.

### Monitoring và observability

| | Monitoring | Observability |
|---|---|---|
| Câu hỏi | Soạn từ trước: "Tỷ lệ lỗi có vượt 1% không?" | Nghĩ ra lúc đang gỡ lỗi: "Vì sao chỉ khách trả bằng ví, dùng bản app cũ, là bị lỗi?" |
| Dùng để | Biết **có chuyện**, gọi người vào xem | Hiểu **vì sao**, không phải sửa code rồi deploy lại để in thêm log |
| Hỏng khi | Lỗi thuộc loại chưa ai nghĩ tới | Ứng dụng không ghi lại đủ thông tin để mà hỏi |

Observability là một tính chất của hệ thống: từ dữ liệu nó phát ra, bạn suy được bên trong đang thế nào. Monitoring là một việc bạn làm trên dữ liệu đó. Người mới nên bắt đầu từ monitoring.

### Ba loại tín hiệu

| Tín hiệu | Là gì | Trả lời câu | Đặc điểm |
|---|---|---|---|
| **Metrics** | Con số đo đều đặn theo thời gian | Có chuyện gì, từ lúc nào? | Rẻ, giữ được lâu, hợp để cảnh báo |
| **Traces** | Đường đi của một request, mỗi chặng là một span | Chậm ở đoạn nào? | Theo một request qua nhiều dịch vụ |
| **Logs** | Dòng chữ ứng dụng viết ra khi có việc | Chính xác là lỗi gì? | Chi tiết nhất, cũng tốn chỗ nhất |

Có loại thứ tư là **profile**: hàm nào trong code ngốn CPU hay RAM nhiều nhất. Khi nào cần tối ưu code thì tìm tới.

> [!TIP]
> Ghi `trace_id` vào từng dòng log ngay từ đầu, để nhảy được từ loại này sang loại kia. Bài 03 và 04 của module làm kỹ phần logs và traces.

### Hộp đen và hộp trắng

**Hộp đen** (synthetic) là một chương trình đóng vai khách, mỗi phút gọi thử từ ngoài vào. **Hộp trắng** là số liệu do chính nginx, shop-api, database báo ra.

| Chuyện gì hỏng? | Hộp đen thấy | Hộp trắng thấy | Vì sao |
|---|---|---|---|
| Chứng chỉ HTTPS hết hạn | Có | Không | Request không tới được shop-api để mà đếm |
| Nửa đêm sập, chưa có khách nào | Có | Có | Cả hai thấy, nhưng tỷ lệ lỗi thì không có số |
| Còn 3 kết nối database trống | Không | Có | Gọi từ ngoài vẫn thấy 200 bình thường |
| Lỗi ở một đường dẫn ít người dùng | Không | Có | Hộp đen chỉ thử những đường đã viết sẵn |

Đặt hộp đen ở ngoài hệ thống, tốt nhất là ở nhà cung cấp khác. Muốn nghe từ máy khách thật thì gắn thêm RUM, đoạn mã nhỏ chạy trong trình duyệt của họ.

## 2. Đo gì trước

*Slide trang 8 đến 12*

### Bốn tín hiệu vàng

| Tín hiệu | Đo gì | Dễ đo sai ở chỗ nào |
|---|---|---|
| Latency | Mất bao lâu để trả lời | Gộp request lỗi vào. Lỗi thường trả về rất nhanh, nên lúc sập biểu đồ lại đẹp lên |
| Traffic | Bao nhiêu request mỗi giây | Chỉ canh lúc tăng. Đang trưa mà khách về gần 0 cũng là sự cố |
| Errors | Bao nhiêu phần bị lỗi | Chỉ đếm 5xx. Trả về 200 kèm giỏ hàng rỗng vẫn là lỗi với khách |
| Saturation | Tài nguyên đầy tới đâu | Nhìn CPU mà quên thứ cạn trước: kết nối database, ổ đĩa, hàng đợi |

### RED cho dịch vụ, USE cho tài nguyên

- **RED** (Rate, Errors, Duration) dùng cho thứ nhận request: API, web, worker. Nó là bốn tín hiệu vàng bớt đi saturation. Dịch vụ nào cũng vẽ một hàng RED giống nhau.
- **USE** (Utilization, Saturation, Errors) dùng cho thứ bị dùng cạn: CPU, RAM, ổ đĩa, mạng, connection pool.
- Utilization khác saturation: quầy thu ngân bận 100% mà không ai xếp hàng thì chưa sao. Bận 100% và có 30 người chờ mới là vấn đề.

Cảnh báo đặt ở RED. USE để trên dashboard, dùng khi đã biết có chuyện và đang đi tìm nguyên nhân.

### Đo từ phía người dùng

Tối có sự cố, gần một phần ba request lỗi 5xx, còn CPU **giảm** từ khoảng 42% xuống 33%: request hỏng sớm nên máy đỡ việc hơn. Cảnh báo "CPU trên 80%" im lặng suốt 45 phút.

- Đo càng gần khách càng tốt. Đo ở load balancer hoặc nginx thì đếm được cả những request mà ứng dụng chưa kịp nhận.
- Tách lỗi của mình và lỗi của khách. 404 vì khách gõ sai đường dẫn thì không tính. 404 vì bản mới làm hỏng link thì có.

### Trung bình nói dối

Có 100 request: 90 cái mất 100 ms, 8 cái mất 400 ms, 2 cái mất 5 giây.

- Trung bình = (90 × 0,1 + 8 × 0,4 + 2 × 5) / 100 = **0,222 giây**. Không một khách nào gặp con số này.
- Xếp từ nhanh tới chậm: request thứ 50 là **p50** = 100 ms, thứ 95 là **p95** = 400 ms, thứ 99 là **p99** = 5 giây.

> [!WARNING]
> Đừng lấy trung bình của các p95. Máy A p95 100 ms, máy B p95 2 giây, gộp lại không ra 1,05 giây. Phải gộp dữ liệu gốc rồi mới tính.

Cũng đừng coi 1% cuối là hiếm. Mở một trang gọi 20 API, xác suất dính ít nhất một request thuộc nhóm 1% chậm nhất là 1 − 0,99²⁰, khoảng 18%.

## 3. SLO: bao nhiêu là đủ

*Slide trang 13 đến 17*

### SLI, SLO, SLA

| | Là gì | Với shop-api |
|---|---|---|
| **SLI** | Request tốt chia cho request hợp lệ | 99,92% trong 30 ngày qua |
| **SLO** | Mức SLI phải đạt, trong một khoảng thời gian | 99,9% trong 30 ngày |
| **SLA** | Hợp đồng với khách, vi phạm là có hậu quả | 99,5% mỗi tháng, hụt thì trả lại 10% phí |

Để SLO chặt hơn SLA: SLO đỏ thì vẫn còn thời gian sửa trước khi phải đền tiền. Không bán cam kết cho ai thì chỉ cần SLI và SLO.

### Error budget có con số

**Error budget** = 100% − SLO. Đó là phần rủi ro đã thống nhất từ trước, không phải mục tiêu cần tiêu cho hết.

| SLO trong 30 ngày | Được phép hỏng hẳn | Lỗi trên 3.767.950 request | Nghĩa là gì với đội của bạn |
|---|---|---|---|
| 99% | 7 giờ 12 phút | 37.680 | Sửa trong giờ làm việc vẫn kịp |
| 99,5% | 3 giờ 36 phút | 18.840 | Có người để ý, không cần trực đêm |
| 99,9% | 43 phút 12 giây | 3.768 | Phải có cảnh báo và người trực |
| 99,95% | 21 phút 36 giây | 1.884 | Quay về bản cũ phải gần như tự động |
| 99,99% | 4 phút 19 giây | 377 | Không kịp gọi ai dậy, hệ thống phải tự cứu |

Đừng đặt 100%. Mạng của khách còn hỏng nhiều hơn thế, và không ai dám deploy nữa. Chọn SLO từ số đo thật vài tuần gần đây rồi chỉnh dần.

### Dùng ngân sách để quyết định

- **Còn nhiều:** cứ ra tính năng, thử thay đổi lớn.
- **Sắp hết hoặc đã hết:** tạm ngừng tính năng mới, dồn sức sửa thứ gây lỗi. Thống nhất luật này với phía sản phẩm **trước** khi nó xảy ra.

Trong số liệu của bài, lỗi 5xx đã dùng 80% ngân sách nhưng nằm yên từ sau ngày 17. Độ trễ thì dùng 92% và vẫn đang dốc xuống từ ngày 23. Cái thứ hai mới là việc gấp, dù chưa ai phàn nàn.

### Viết SLO đầu tiên

```text
Dịch vụ    shop-api, phần xem hàng và đặt hàng
Chủ        đội Shop, xem lại mỗi quý

SLI 1      Không lỗi
  tốt      = mã trả về không phải 5xx
  hợp lệ   = mọi request, trừ /health
  đo tại   = nginx
  SLO      = 99,9% trong 30 ngày

SLI 2      Đủ nhanh
  tốt      = trả lời trong 300 ms
  hợp lệ   = request không lỗi
  SLO      = 99% trong 30 ngày

Hết ngân sách  dừng tính năng mới tới khi
  30 ngày gần nhất đạt lại mục tiêu
```

> [!NOTE]
> Dịch vụ ít khách, chừng 10 request mỗi giờ, thì hỏng một cái đã là 10%. Hãy gọi thử thêm bằng hộp đen, hoặc gộp vài dịch vụ nhỏ vào một SLO.

## 4. Cảnh báo đáng tin

*Slide trang 18 đến 23*

### Thế nào là một cảnh báo tốt

```text
[PAGE] shop-api: 3,8% request lỗi 5xx
SLO cho phép 0,1%. Bắt đầu: 20:05
Vừa deploy: bản 2.7.0 lúc 20:04
Dashboard: Shop / shop-api
Runbook: shop-api-loi-5xx.md
```

Trước khi thêm một luật, hỏi ba câu:

1. Kêu lên thì người nhận làm gì? Không có gì để làm thì đừng báo.
2. Việc đó có phải làm **ngay** không? Chờ tới sáng được thì tạo phiếu việc.
3. Đây là triệu chứng khách thấy, hay chỉ là một nguyên nhân?

**Runbook** là trang ghi sẵn cần xem gì, chạy lệnh nào, khi nào gọi ai. Ngoại lệ hợp lý cho luật theo nguyên nhân là thứ chắc chắn sẽ hỏng nếu để yên: ổ đĩa sẽ đầy trong 4 giờ, chứng chỉ còn 7 ngày.

### Mệt mỏi vì cảnh báo

Trong 30 ngày của bài, luật "CPU trên 80%" kêu **23 lần** vì backup chạy lúc 2 giờ sáng, không lần nào khách bị ảnh hưởng, và im đúng tối có sự cố. Luật burn rate kêu **một lần**, đúng tối đó.

Mỗi tuần dành 15 phút xem lại mọi cảnh báo đã kêu. Cái nào không dẫn tới hành động thì sửa ngưỡng, hạ mức, hoặc xóa. Sách SRE của Google gợi ý mỗi ca trực 12 giờ không nên có quá 2 sự cố.

### Ba mức độ và ca trực

| Mức | Khi nào | Báo bằng |
|---|---|---|
| **Page** | Khách đang khổ, phải có người làm ngay, kể cả nửa đêm | Gọi điện, ứng dụng trực ca |
| **Ticket** | Cần làm trong vài ngày, chờ giờ hành chính được | Tạo phiếu việc |
| **Ghi lại** | Để biết, không cần ai làm gì | Dashboard, báo cáo tuần |

- Mỗi ca một tuần, có người chính và người dự phòng. Không ai bấm nhận trong 5 phút thì tự chuyển sang người kế. Đêm bị gọi thì sáng nghỉ bù.
- Công cụ trực ca: PagerDuty, Jira Service Management, incident.io, Grafana Cloud IRM.

> [!WARNING]
> Tránh dựng mới trên Opsgenie (ngừng hỗ trợ từ 05/04/2027) và Grafana OnCall bản tự cài (kho mã đã đóng).

### Burn rate

**Burn rate** = tỷ lệ lỗi đang đo / tỷ lệ lỗi cho phép. Nó cho biết ngân sách đang cháy nhanh gấp mấy lần mức cho phép.

| Burn rate | Lỗi thật, với SLO 99,9% | Hết ngân sách 30 ngày sau |
|---|---|---|
| 1 | 0,1% | 30 ngày |
| 3 | 0,3% | 10 ngày |
| 14,4 | 1,44% | 50 giờ |
| 300 | 30% | 2,4 giờ |

Con số 14,4 đến từ câu: "một giờ mà mất 2% ngân sách 30 ngày thì phải gọi người". 30 ngày có 720 giờ, 2% của 720 là 14,4.

### Hai cửa sổ thời gian

Chạy lại tối có sự cố bằng script của Lab 1:

```text
CPU > 80%        không kêu lần nào
1 giờ            bật 20:15, tắt 21:45
1 giờ và 5 phút  bật 20:15, tắt 20:55
```

Cửa sổ dài để chắc chắn, cửa sổ ngắn để biết đã hết. Bộ ngưỡng khởi đầu trong sách SRE Workbook của Google, cho SLO 99,9%:

| Mức | Burn rate | Cửa sổ dài và ngắn | Ngân sách đã mất |
|---|---|---|---|
| Page | 14,4 | 1 giờ và 5 phút | 2% |
| Page | 6 | 6 giờ và 30 phút | 5% |
| Ticket | 1 | 3 ngày và 6 giờ | 10% |

## 5. Có sự cố, rồi khá lên

*Slide trang 24 đến 29*

### Dòng thời gian của một sự cố

```mermaid
flowchart LR
  A["20:05<br>lỗi bắt đầu"] -->|"phát hiện 10 phút"| B["20:15<br>cảnh báo"]
  B -->|"nhận việc 3 phút"| C["20:18<br>bấm nhận"]
  C -->|"tìm 13 phút"| D["20:31<br>ra nguyên nhân"]
  D -->|"rollback 15 phút"| E["20:46<br>về bản cũ"] --> F["20:50<br>hết lỗi"]
```

- **MTTD, MTTA, MTTR** là trung bình thời gian phát hiện, nhận việc, khôi phục của nhiều sự cố. Ít sự cố thì trung bình nhảy lung tung, hãy đọc từng dòng thời gian.
- Trong lúc cháy: một người chỉ huy, một người ghi giờ giấc, cứ 30 phút báo tình hình một lần.
- Vừa deploy xong mà hỏng thì **quay về bản cũ** trước, tìm nguyên nhân sau.

### Postmortem không đổ lỗi

| Đừng viết | Hãy viết |
|---|---|
| An deploy ẩu | Pipeline cho qua bản chưa thử tải |
| Lần sau cẩn thận hơn | Thêm bước kiểm tra tự động |
| Lỗi do con người | Không có gì chặn lại thao tác này |

Một postmortem ngắn cần: ảnh hưởng tới khách, dòng thời gian, nguyên nhân, vì sao không chặn được từ trước, điều may mắn, và các việc làm tiếp có chủ, có hạn. Không đổ lỗi không có nghĩa là không ai chịu trách nhiệm: cái tên dùng để sửa hệ thống, không dùng để phạt.

### Dashboard tốt và tệ

- Trên cùng là khách có ổn không (tỷ lệ lỗi, p95, ngân sách còn), bên dưới mới là nguyên nhân (kết nối database, CPU, ổ đĩa).
- Biểu đồ nào cũng cần mốc: đường SLO, đơn vị, lúc deploy.
- Đừng cử người ngồi canh màn hình. Việc canh để cảnh báo làm.

### Bản đồ công cụ

| Nhóm | Tên hay gặp | Hợp khi | Cân nhắc |
|---|---|---|---|
| Metrics mã nguồn mở | Prometheus, VictoriaMetrics | Chạy container, Kubernetes, muốn tự chủ | Tự nuôi, tự lo lưu trữ lâu dài |
| Vẽ và xem | Grafana | Gom nhiều nguồn vào một chỗ | Không tự thu thập số liệu |
| Đi kèm cloud | CloudWatch, Azure Monitor | Hệ thống nằm gọn trong một cloud | Custom metric và log tính tiền riêng |
| Trọn gói trả phí | Datadog, New Relic, Dynatrace | Cần nhanh, ít người vận hành | Chi phí tăng theo máy và dữ liệu |
| Máy chủ, mạng | Zabbix | Nhiều thiết bị mạng, máy chủ cố định | Ít hợp với container sống vài phút |
| Gọi thử từ ngoài | Uptime Kuma, blackbox_exporter | Bước đầu tiên, dựng trong 10 phút | Chỉ biết còn sống, không biết vì sao chết |

### Lộ trình cho nhóm nhỏ

1. **Ngày đầu tiên:** hộp đen gọi trang chủ và `/health` mỗi phút, nhắn vào điện thoại khi hỏng hai lần liền.
2. **Tuần đầu tiên:** RED cho dịch vụ chính, ổ đĩa và RAM cho máy chủ, một dashboard, log gom về một chỗ.
3. **Tháng đầu tiên:** một SLO, một luật burn rate, một runbook. Xóa mọi cảnh báo không dẫn tới hành động.
4. **Từ quý sau:** postmortem sau mỗi sự cố, thêm traces khi có từ ba dịch vụ gọi nhau, diễn tập sự cố.

> [!TIP]
> Thử cho cảnh báo kêu thật mỗi quý. Và giám sát cả hệ thống giám sát: nó chết thì mọi thứ trông rất yên bình.

## Những điều đáng nhớ

1. **Đo thứ khách cảm nhận trước.** CPU cao chưa chắc khách khổ, và ngược lại.
2. **Percentile thay cho trung bình.** p95, p99 cho thấy nhóm khách kém may.
3. **SLO biến tranh cãi thành con số.** 99,9% trong 30 ngày là 43 phút.
4. **Mỗi cảnh báo phải có việc để làm.** Không có việc thì xóa luật đó đi.

## Câu hỏi tự kiểm tra

1. SLO 99,5%, đang lỗi 3%. Burn rate là bao nhiêu?
2. Vì sao luật cảnh báo cần thêm cửa sổ 5 phút khi đã có cửa sổ 1 giờ?

**Tiếp theo:** làm Lab 1 trong [Lab & Quiz Bài 01-02](../labs/01-02-monitoring-lab-quiz.md), rồi sang [Bài 02](02-prometheus-grafana.md) để dựng Prometheus và Grafana.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
