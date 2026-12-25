# Bài 04: Distributed Tracing với OpenTelemetry

> Xem bản trình chiếu có sơ đồ đầy đủ: [04-distributed-tracing.pdf](../slides/04-distributed-tracing.pdf) | Bài trước: [Bài 03](03-centralized-logging.md) | Thực hành: [Lab & Quiz](../labs/03-04-logging-tracing-lab-quiz.md) | [Mục lục Module 7](../README.md)

Một khách đặt hàng và chờ hơn một giây. Ba dịch vụ cùng tham gia. Tracing đi theo request đó và cho biết thời gian nằm ở đâu, lỗi bắt đầu từ đâu.

Số trong bài đo trên hệ thống ba dịch vụ của Lab 2 và Lab 3.

## 1. Request đi đâu mất 1,3 giây

*Slide trang 3 đến 7*

### Từ log tới trace

Có `request_id` rồi, bạn lọc ra được mọi dòng log của một request. Nhưng dòng nào chờ dòng nào thì vẫn phải tự suy. Tracing ghi thêm mỗi đoạn việc bắt đầu, kết thúc lúc nào và ai gọi nó, nên máy vẽ được thành cây.

### Trace và span

**Span** là một đoạn việc có điểm đầu và điểm cuối. **Trace** là mọi span của một hành trình, chung một trace ID. Span gốc không có cha.

```text
shop-api    POST /orders           từ    0 ms, dài 1287 ms
shop-api      tao-don-hang         từ    0 ms, dài 1286 ms
shop-api        GET                từ    1 ms, dài   45 ms
kho-api           GET /stock       từ    2 ms, dài   43 ms
kho-api             SELECT         từ   44 ms, dài    0 ms
shop-api        POST               từ   45 ms, dài 1240 ms
thanh-toan        POST /charge     từ   47 ms, dài 1237 ms
```

`thanh-toan` chiếm 1237 trên 1287 ms. Không cần tranh cãi nên sửa dịch vụ nào.

Một span mang theo:

| Phần | Nội dung |
|---|---|
| Định danh | trace ID, span ID, parent span ID |
| Tên | Ngắn, ít giá trị: theo mẫu đường dẫn, không chứa mã đơn |
| Kind | server, client, producer, consumer, internal |
| Thời gian | Bắt đầu và kết thúc, đến nano giây |
| Attributes | Cặp khóa và giá trị để lọc |
| Status | Unset, Ok, Error |
| Events, resource | Mốc trong lúc chạy; tên service, phiên bản, máy |

### Bốn hình dạng hay gặp

| Hình | Nghĩa | Làm gì |
|---|---|---|
| Một đoạn rất dài | Một chỗ chậm | Mở span đó ra |
| Bậc thang | Gọi lần lượt | Gộp, hoặc chạy song song |
| Khoảng trống | Không span nào che: thiếu instrument, hay đang chờ | Thêm span |
| Chuỗi đỏ | Lỗi lan lên | Tìm span đỏ sâu nhất |

Ở lab, `/cart` hỏi kho 5 lần liên tiếp: 16 span, 221 ms. Hỏi gộp một lần: 4 span, 43 ms.

## 2. Trace ID đi sang dịch vụ khác

*Slide trang 8 đến 12*

### traceparent

Chuẩn W3C Trace Context gói ngữ cảnh vào một header:

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             phiên bản - trace-id (32 hex) - parent-id (16 hex) - cờ lấy mẫu
```

### Inject và extract

```mermaid
sequenceDiagram
    participant S as shop-api
    participant K as kho-api
    S->>S: mở span A1
    S->>K: GET /stock + traceparent (inject)
    K->>K: đọc header (extract), mở span B7, cha là A1
    K-->>S: 200
```

Instrumentation của `requests` và Flask làm hộ cả hai việc. Ở gateway công khai nên bỏ `traceparent` người lạ gửi vào. Đừng nhét dữ liệu người dùng vào `baggage`, header này đi theo request tới mọi nơi.

### Đứt một mắt xích

Một dịch vụ không đọc hoặc không chuyển tiếp header là trace gãy: dịch vụ phía sau tự mở trace mới. Hay do chưa instrument, proxy xóa header, propagator khác nhau, hoặc HTTP client mà thư viện không biết.

### Qua hàng đợi

```python
from opentelemetry.propagate import inject, extract

headers = {}
inject(headers)                      # bên gửi
queue.send(body, headers=headers)

ctx = extract(msg.headers)           # bên nhận
with tracer.start_as_current_span("xu-ly-don", context=ctx,
                                  kind=SpanKind.CONSUMER):
    handle(msg)
```

Worker gom nhiều message một lúc thì dùng span link để trỏ tới tất cả.

## 3. OpenTelemetry

*Slide trang 13 đến 18*

### Các mảnh ghép

| Mảnh | Việc |
|---|---|
| API | Thứ code và thư viện gọi. Không cấu hình SDK thì không làm gì |
| SDK | Tạo span, lấy mẫu, gom lại |
| Exporter | Gửi bằng OTLP: gRPC port 4317, HTTP port 4318 |
| Collector | Nhận, sửa, lọc, gửi đi nhiều nơi |

OpenTelemetry là dự án CNCF, tốt nghiệp ngày 21/05/2026. Nó chuẩn hóa cách sinh và gửi dữ liệu, không lưu dữ liệu.

### Tự động trước, thủ công sau

```bash
pip install opentelemetry-distro \
  opentelemetry-exporter-otlp-proto-http \
  opentelemetry-instrumentation-flask \
  opentelemetry-instrumentation-requests
```

```bash
OTEL_SERVICE_NAME=shop-api \
OTEL_EXPORTER_OTLP_ENDPOINT=http://jaeger:4318 \
opentelemetry-instrument python app.py
```

Java dùng `-javaagent`, Node.js dùng `--require`. Máy chỉ biết HTTP và SQL, phần nghiệp vụ bạn thêm tay:

```python
with tracer.start_as_current_span("tao-don-hang") as span:
    span.set_attribute("shop.product_id", sp)
    try:
        charge()
    except requests.RequestException:
        span.set_status(trace.StatusCode.ERROR, "thanh toán hỏng")
```

> [!NOTE]
> Lỗi bạn đã bắt và xử lý thì span không tự đỏ. Mã đơn hàng làm thuộc tính của span là bình thường, khác với label của Prometheus và Loki. Email, số thẻ thì vẫn cấm.

### Tên thuộc tính theo quy ước

| Ý nghĩa | Tên chuẩn hiện nay | Tên cũ còn gặp |
|---|---|---|
| Phương thức HTTP | `http.request.method` | `http.method` |
| Mã trả về | `http.response.status_code` | `http.status_code` |
| Máy chủ được gọi | `server.address` | `net.peer.name` |

Instrumentation Python có thể vẫn phát tên cũ. Đặt `OTEL_SEMCONV_STABILITY_OPT_IN=http` để dùng tên HTTP bản ổn định.

### Collector

```yaml
receivers:
  otlp:
    protocols:
      http: {endpoint: 0.0.0.0:4318}
processors:
  memory_limiter: {check_interval: 1s, limit_mib: 200}
  attributes/sach:
    actions: [{key: client.address, action: delete}]
exporters:
  otlp_grpc/jaeger:
    endpoint: jaeger:4317
    tls: {insecure: true}
    sending_queue: {batch: {}}
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, attributes/sach]
      exporters: [otlp_grpc/jaeger]
```

Thành phần khai báo xong phải nối vào pipeline mới chạy. Cấu hình cũ gom lô bằng processor `batch`, bản mới báo nó đã lỗi thời.

## 4. Lưu, lấy mẫu, nối với log

*Slide trang 19 đến 24*

### Head và tail sampling

| | Head sampling | Tail sampling |
|---|---|---|
| Quyết ở đâu | SDK, ngay span đầu | Collector, sau khi gom đủ span |
| Được | Rẻ, đơn giản | Giữ đúng trace lỗi và trace chậm |
| Mất | Không biết trước request nào sẽ hỏng | Tốn RAM, cấu hình phức tạp hơn |

```yaml
processors:
  tail_sampling:
    decision_wait: 5s
    policies:
      - {name: co-loi, type: status_code, status_code: {status_codes: [ERROR]}}
      - {name: cham, type: latency, latency: {threshold_ms: 500}}
      - {name: mau-10, type: probabilistic, probabilistic: {sampling_percentage: 10}}
```

Đo ở lab, khoảng 2 phút: Collector nhận 1814 span, gửi đi 303. Nhiều Collector thì cần một tầng `loadbalancing` chia theo trace ID, để mọi span của một trace về cùng một chỗ. Metrics phải tính trên mọi request, đừng tính từ trace đã lấy mẫu.

### Nơi lưu trace

| Lựa chọn | Lưu vào | Ghi chú (12/2026) |
|---|---|---|
| Jaeger v2 | RAM, Badger, Cassandra, Elasticsearch, OpenSearch, ClickHouse | Bản 2.23, lõi là OTel Collector |
| Grafana Tempo | Object storage như S3 | Bản 3.1, tìm bằng TraceQL |
| Dịch vụ của cloud | AWS X-Ray và CloudWatch, Cloud Trace, Azure Monitor | Gọn trong một cloud |
| Nền tảng trả phí | Datadog, New Relic, Honeycomb, Grafana Cloud | Tính tiền theo lượng span |

> [!WARNING]
> Jaeger v1 đã hết hỗ trợ từ 31/12/2025. Jaeger 2.21 bỏ các API HTTP cũ; thử ở lab thì data source Jaeger của Grafana 13.4 báo 404. Nâng cấp backend thì soát cả công cụ gọi vào nó.

### Từ cảnh báo tới dòng log

1. **Metrics** cho biết có chuyện, từ lúc nào.
2. **Trace** cho biết ở chặng nào.
3. **Log** cùng `trace_id` cho biết vì sao.

Formatter lấy `trace_id` từ span hiện tại, Grafana biến nó thành link bằng derived field. Histogram có thể kèm exemplar, một trace ID mẫu cho mỗi ngăn.

Một ví dụ thật ở lab: shop-api bỏ cuộc sau 2 giây và báo lỗi, `thanh-toan` vẫn chạy đủ 3 giây rồi trả 200. Khách thấy lỗi nhưng tiền có thể đã trừ.

### Trace không tới

| Bạn thấy | Hay do | Thử |
|---|---|---|
| Không có trace nào | Sai endpoint, port, giao thức | 4318 là HTTP, 4317 là gRPC |
| Tên `unknown_service` | Chưa đặt `OTEL_SERVICE_NAME` | Đặt biến rồi khởi động lại |
| Thiếu span database | Chưa cài instrumentation của driver | Cài đúng gói |
| Trace bị cắt mẩu | Đứt propagation | So propagator, xem proxy |
| Span con dài hơn cha | Cha đã timeout, con vẫn chạy; lệch đồng hồ | Đọc lại timeout; chạy chrony |

> [!TIP]
> Đặt `OTEL_TRACES_EXPORTER=console` để in span ra stdout. In được tức là phần trong ứng dụng ổn, lỗi ở đường truyền.

## Những điều đáng nhớ

1. **Trace là cây span.** Cho biết thời gian nằm ở chặng nào.
2. **Ngữ cảnh đi theo request.** Đứt một chặng là gãy cả trace.
3. **Tự động trước, tay sau.** Span tay dành cho bước nghiệp vụ.
4. **trace_id nằm trong log.** Từ biểu đồ tới nguyên nhân không phải đoán.

## Câu hỏi tự kiểm tra

1. Head sampling 5% thì 100 request lỗi còn lại khoảng mấy trace?
2. Vì sao span lỗi bạn đã bắt không tự đỏ?

**Tiếp theo:** làm [Lab & Quiz Bài 03-04](../labs/03-04-logging-tracing-lab-quiz.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
