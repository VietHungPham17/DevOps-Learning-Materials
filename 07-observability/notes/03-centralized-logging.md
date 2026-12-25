# Bài 03: Quản lý log tập trung

> Xem bản trình chiếu có sơ đồ đầy đủ: [03-centralized-logging.pdf](../slides/03-centralized-logging.pdf) | Bài trước: [Bài 02](02-prometheus-grafana.md) | Thực hành: [Lab & Quiz](../labs/03-04-logging-tracing-lab-quiz.md) | [Mục lục Module 7](../README.md)

Metrics bảo rằng 5xx đang tăng. Muốn biết lỗi gì, khách nào, ở dịch vụ nào, bạn phải đọc được log. Bài này đưa log từ chỗ nằm rải rác trên từng máy về một nơi hỏi được.

Kết quả lệnh trong bài là số thật, đo trên hệ thống nhỏ mà bạn sẽ tự dựng ở Lab 1.

## 1. Vì sao phải gom log

*Slide trang 3 đến 6*

### Container bị thay là log cũ đi theo nó

Một máy, một app thì `ssh` vào rồi `grep` là đủ. Ba dịch vụ, mỗi dịch vụ ba bản sao, thì một request có thể nằm ở bất kỳ bản nào. Deploy, máy hỏng, autoscaling thu nhỏ đều xóa log tại chỗ. Đó lại thường là lúc bạn cần đọc nhất.

Log tập trung nghĩa là **gửi log ra khỏi nơi sinh ra nó, ngay khi nó sinh ra**, vào một kho tìm kiếm được.

### Mỗi loại log trả lời một loại câu hỏi

| Loại | Ai viết ra | Trả lời câu hỏi |
|---|---|---|
| Ứng dụng | Code của bạn | Vì sao đơn hàng này thất bại? |
| Truy cập | nginx, load balancer, API gateway | Ai gọi gì, mã trả về, mất bao lâu? |
| Database | PostgreSQL, MySQL | Câu truy vấn nào chậm? Vì sao hết kết nối? |
| Hệ điều hành | systemd, kernel | Sao tiến trình bị giết? |
| Kiểm toán, bảo mật | Cloud, Kubernetes, hệ thống đăng nhập | Ai đã sửa hay xóa cái gì, lúc nào? |

Bắt đầu với log ứng dụng và log truy cập. Log kiểm toán để riêng: giữ lâu hơn, ít người được đọc, không ai được sửa.

### Ứng dụng chỉ cần viết ra stdout

```mermaid
flowchart LR
    A[Ứng dụng in ra stdout] --> E[Container engine]
    E --> F[File json.log trên máy]
    F --> G[Agent gom log]
    G --> K[(Kho log)]
    K --> V[Grafana]
```

Ứng dụng không tự mở file, không tự xoay file, không tự gửi log qua mạng. Đổi kho log sau này sẽ không phải sửa code.

> [!WARNING]
> Mặc định, `json-file` của Docker không giới hạn dung lượng. Một vòng lặp in lỗi có thể làm đầy ổ đĩa trong một đêm.

```yaml
services:
  shop-api:
    logging:
      driver: json-file
      options: {max-size: "10m", max-file: "3"}
```

Trên Kubernetes cũng vậy: kubelet ghi stdout của container vào `/var/log/pods` trên node và tự xoay file.

## 2. Viết log cho máy đọc

*Slide trang 7 đến 13*

### Log có cấu trúc

Chữ tự do buộc bạn viết biểu thức chính quy để moi số đơn hàng ra:

```text
2026-12-25 20:15:03 Thanh toan loi cho don 8812 cua an (mat 2031 ms)!!
```

Cùng việc đó viết thành JSON, mỗi sự việc một dòng, thì lọc thẳng theo trường được:

```json
{"ts": "2026-12-25T13:15:03.412Z", "level": "error", "service": "shop-api", "msg": "thanh toan that bai", "order_id": "8812", "duration_ms": 2031, "request_id": "3f9a1c0b7d21", "error": "ReadTimeout"}
```

- Giờ theo **UTC**, chuẩn ISO 8601, có mili giây. 13:15 UTC là 20:15 giờ Việt Nam.
- `msg` cố định, không ghép số vào, để đếm được một lỗi xảy ra bao nhiêu lần.
- Stack trace nằm trong cùng một dòng, không bị xé thành 20 dòng rời.
- Tên trường thống nhất cho mọi dịch vụ: đừng chỗ `userId`, chỗ `user_id`.

### Chọn level

| Level | Dùng khi | Bật ở production |
|---|---|---|
| DEBUG | Chi tiết để gỡ lỗi | Tắt |
| INFO | Việc bình thường đáng ghi lại | Bật |
| WARNING | Lạ, nhưng vẫn xử lý được | Bật |
| ERROR | Một request thất bại, khách bị ảnh hưởng | Bật |
| CRITICAL | Cả dịch vụ không chạy tiếp được | Bật |

Khách nhập sai mật khẩu không phải ERROR. Một lỗi ghi một lần ở nơi xử lý nó, đừng ghi lại ở ba tầng.

### request_id nối log của ba dịch vụ

Cửa vào đầu tiên sinh mã (hoặc dùng lại header `X-Request-ID`), rồi gửi kèm mọi lời gọi phía sau. Trả mã đó cho khách trong header và trang báo lỗi, để khi khách chụp màn hình gửi tới là bạn tra được ngay.

### Thứ không được vào log

| Đừng ghi | Thay bằng |
|---|---|
| Mật khẩu, OTP, khóa API, token | Không ghi gì |
| Header `Authorization`, `Cookie` | Mã người dùng |
| Số thẻ, CVV, tài khoản ngân hàng | 4 số cuối, hoặc mã giao dịch |
| Email, điện thoại, địa chỉ, giấy tờ | Mã khách, hoặc che đi |
| Toàn bộ body của request | Chỉ chọn trường cần |

> [!WARNING]
> Che ở agent là lưới đỡ, không phải cách sửa. Trong lab, Loki chỉ thấy `***@example.com`, nhưng `docker logs` trên máy vẫn in nguyên địa chỉ. Lỡ ghi mật khẩu hay khóa thì coi như đã lộ: đổi nó trước, xóa log sau.

### Formatter trong Python

```python
class JsonLog(logging.Formatter):
    def format(self, r):
        d = {"ts": datetime.now(timezone.utc).isoformat(timespec="milliseconds"),
             "level": r.levelname.lower(),
             "service": SERVICE, "msg": r.getMessage()}
        if g:
            d["request_id"] = g.rid
        d.update(getattr(r, "f", {}))
        return json.dumps(d, ensure_ascii=False)
```

Ngôn ngữ khác có sẵn: `slog` (Go), pino (Node.js), Logback với JSON encoder (Java).

## 3. Pipeline thu thập log

*Slide trang 14 đến 19*

### Năm chặng

Thu, xử lý, đệm, lưu, xem. Hệ nhỏ thì gộp: một agent lo ba chặng đầu, một kho lo lưu, Grafana lo xem. Không thấy log thì đi ngược từng chặng.

### Ba cách đưa log đi

| Cách | Hợp khi | Cái giá |
|---|---|---|
| Agent trên mỗi máy (DaemonSet trên Kubernetes) | Mặc định cho Docker và Kubernetes | Ứng dụng phải viết ra stdout |
| Sidecar cạnh mỗi ứng dụng | App chỉ ghi file, hoặc cần cấu hình riêng | Thêm một agent cho mỗi pod |
| Ứng dụng gửi thẳng | Serverless, nơi không cài được agent | Code phải lo thử lại, đệm, mất mạng |

### Chọn agent

| Agent | Điểm mạnh | Ghi chú (12/2026) |
|---|---|---|
| Grafana Alloy | Một chương trình cho log, metrics, traces | Bản 1.23 |
| Fluent Bit | Viết bằng C, rất nhẹ, nhiều đầu ra | Dự án CNCF, bản 5.2 |
| Vector | Viết bằng Rust, biến đổi mạnh | Bản 0.64 |
| Elastic Agent, Filebeat | Cài nhanh trong hệ Elastic | Theo phiên bản Elastic |
| Fluentd | Rất nhiều plugin | Nặng hơn Fluent Bit |

> [!NOTE]
> Promtail đã ngừng từ 02/03/2026. Thấy hướng dẫn cũ dùng nó thì chuyển sang Alloy; lệnh `alloy convert` đổi được file cấu hình. OpenTelemetry Collector bản contrib cũng đọc được file log.

### Cấu hình Alloy

Alloy đọc như một chuỗi: tìm container, đọc log, xử lý, gửi.

```text
discovery.docker "local" {
  host = "unix:///var/run/docker.sock"
}
loki.source.docker "app" {
  host       = "unix:///var/run/docker.sock"
  targets    = discovery.relabel.app.output
  forward_to = [loki.process.json.receiver]
}
loki.process "json" {
  stage.json   { expressions = {level = "level"} }
  stage.labels { values = {level = ""} }
  forward_to = [loki.write.default.receiver]
}
loki.write "default" {
  endpoint { url = "http://loki:3100/loki/api/v1/push" }
}
```

> [!WARNING]
> Ai đọc được `docker.sock` là điều khiển được Docker, tức gần như có root. Gắn `:ro` vào volume không chặn được việc đó.

### Đệm

Agent đọc từ file nhớ đã đọc tới đâu, kho sống lại thì đọc tiếp. Log mất khi file bị xoay đi trước khi kịp đọc. Hàng đợi như Kafka đáng dùng khi log rất nhiều, nhiều nơi cùng đọc, hoặc mất một dòng cũng không được. Đừng để ứng dụng đứng chờ vì kho log.

## 4. Lưu, tìm và trả tiền

*Slide trang 20 đến 27*

### Hai kiểu lập chỉ mục

| | Elasticsearch, OpenSearch | Loki |
|---|---|---|
| Lập mục lục cho | Mọi từ trong dòng log | Chỉ các label |
| Được | Tìm chữ bất kỳ trên dữ liệu lớn vẫn nhanh | Ghi rẻ, nhẹ |
| Mất | Tốn RAM, đĩa, công vận hành | Phải thu hẹp theo label và thời gian trước |

### Label của Loki

| Đặt ở đâu | Dùng cho | Lọc bằng |
|---|---|---|
| Label | Vài giá trị biết trước: service, env, level | `{service="shop-api"}` |
| Structured metadata | Nhiều giá trị: request_id, trace_id | `\| request_id="x"` |
| Nội dung dòng log | Mọi thứ còn lại: order_id, duration_ms | `\| json \| order_id="8812"` |

> [!WARNING]
> Đưa `request_id` lên làm label thì mỗi request tạo một stream: hàng triệu khối tí hon, truy vấn chậm hẳn. Đây là cùng một bài học về cardinality như ở Prometheus.

### LogQL

Câu truy vấn đọc từ trái sang phải, mỗi bước bỏ bớt dòng.

```logql
{service="shop-api"} |= "thanh toan" | json | error="ReadTimeout"
```

Lọc chuỗi (`|=`) trước rồi mới `| json`. Luôn chọn khoảng thời gian hẹp.

```logql
# số dòng theo dịch vụ và level, 1 phút
sum by (service, level) (count_over_time({service=~".+"}[1m]))

# p95 thời gian xử lý theo đường dẫn
quantile_over_time(0.95, {service="shop-api"} | json | msg="request" | unwrap duration_ms [5m]) by (path)
```

Ở lab, câu sau cho `/cart` 229 ms, `/orders` 88 ms. Vì sao `/cart` chậm thì [Bài 04](04-distributed-tracing.md) sẽ chỉ ra. Số cần xem liên tục thì để ứng dụng phát metric, rẻ hơn. Muốn cảnh báo từ log, Loki có Ruler gửi sang Alertmanager.

### Dung lượng và hạn giữ

100 request mỗi giây, 3 dòng mỗi request, 220 byte mỗi dòng (đo ở lab) là 66 KB mỗi giây, khoảng 5,7 GB mỗi ngày, 171 GB cho 30 ngày, chưa nén.

```yaml
limits_config:
  retention_period: 72h
compactor:
  retention_enabled: true
  delete_request_store: filesystem
```

Loki mặc định giữ mãi. Thiếu phần `compactor` thì đặt `retention_period` cũng không xóa gì.

### Chọn ngăn xếp

| Ngăn xếp | Hợp khi | Cân nhắc |
|---|---|---|
| Alloy, Loki, Grafana | Đã dùng Grafana, muốn rẻ và nhẹ | Tìm chữ trên khoảng rộng thì chậm |
| ELK: Elastic Agent hoặc Logstash, Elasticsearch, Kibana | Cần tìm toàn văn, phân tích, bảo mật | Tốn RAM, phải quản shard và vòng đời index |
| EFK: Fluent Bit hoặc Fluentd, Elasticsearch, Kibana | Kubernetes, đã quen Elasticsearch | Như trên |
| OpenSearch | Muốn giấy phép Apache 2.0 | Tính năng khác Elastic |
| CloudWatch Logs, Cloud Logging, Azure Monitor | Ít người vận hành, gọn trong một cloud | Tính tiền theo lượng nạp, lưu, truy vấn |

Elasticsearch 9.6 ra tháng 12/2026. Từ 2024, mã nguồn có thêm lựa chọn giấy phép AGPL bên cạnh SSPL và Elastic License.

### Không thấy log

| Bạn thấy | Hay do | Thử |
|---|---|---|
| Grafana trống trơn | Sai khoảng thời gian, sai label | Nới thời gian, xem Label browser |
| Thiếu một service | Bộ lọc của agent | `docker logs` của service, rồi của agent |
| Agent báo `429` | Vượt giới hạn nạp, quá nhiều stream | Bớt label, nới `limits_config` |
| Ổ đĩa kho log đầy | Chưa bật xóa theo hạn | Bật compactor, cảnh báo ổ đĩa |
| Giờ lệch nhau | Đồng hồ sai, ghi giờ địa phương | Chạy chrony, ghi UTC |

> [!TIP]
> Kho log chứa nhiều thứ nhạy cảm hơn bạn nghĩ. Bắt đăng nhập, phân quyền, đừng mở port ra Internet.

## Những điều đáng nhớ

1. **Gửi log ra khỏi nơi sinh ra.** Container chết thì log vẫn còn.
2. **JSON, một sự việc một dòng.** Có level, giờ UTC và request_id.
3. **Không ghi bí mật.** Che ở agent chỉ là lưới đỡ cuối.
4. **Label ít, hạn xóa rõ.** request_id không bao giờ làm label.

## Câu hỏi tự kiểm tra

1. Vì sao đưa request_id lên label lại làm Loki chậm?
2. Xóa container rồi, log nào còn, log nào mất?

**Tiếp theo:** [Bài 04: Distributed Tracing](04-distributed-tracing.md), rồi làm [Lab & Quiz Bài 03-04](../labs/03-04-logging-tracing-lab-quiz.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
