# Bài 02: Prometheus và Grafana

> Xem bản trình chiếu có sơ đồ đầy đủ: [02-prometheus-grafana.pdf](../slides/02-prometheus-grafana.pdf) | Bài trước: [Bài 01](01-monitoring-and-alerting.md) | Thực hành: [Lab & Quiz](../labs/01-02-monitoring-lab-quiz.md) | [Mục lục Module 7](../README.md)

Từ một trang chữ ở `/metrics` tới dashboard và tiếng chuông: số đi đường nào, hỏi nó bằng gì, hỏng thì nhìn đâu.

Kết quả lệnh trong bài là số thật, đo trên hệ thống nhỏ mà bạn sẽ tự dựng ở Lab 2 và Lab 3.

## 1. Prometheus lấy số thế nào

*Slide trang 3 đến 7*

### Các mảnh ghép

```mermaid
flowchart LR
    P[Prometheus] -->|đi lấy số| T[shop-api, node_exporter, blackbox_exporter]
    G[Grafana] -->|hỏi PromQL| P
    P -->|cảnh báo| A[Alertmanager]
    A --> D[Điện thoại, chat, phiếu việc]
```

| Mảnh | Việc của nó |
|---|---|
| **Target** | Nơi có số liệu: ứng dụng của bạn, hoặc một exporter |
| **Exporter** | Người phiên dịch. Đọc số của Linux, PostgreSQL... rồi đưa ra ở `/metrics` theo định dạng của Prometheus |
| **Prometheus** | Đi lấy số theo nhịp, cất vào kho trên ổ đĩa (TSDB), trả lời câu hỏi PromQL, tự hỏi các rule |
| **Alertmanager** | Nhận cảnh báo từ Prometheus, gom lại, chặn bớt, gửi tới điện thoại, chat, phiếu việc |
| **Grafana** | Hỏi Prometheus bằng PromQL rồi vẽ dashboard |

Prometheus chỉ là một file chạy và một thư mục dữ liệu, không cần database ngoài. Nó chỉ giữ metrics. Log và trace cần công cụ khác. Nó cũng không hợp để tính tiền khách, vì chấp nhận sót vài lần đo.

### Vì sao kéo chứ không đẩy

Prometheus tự đi hỏi từng target, gọi là **scrape**. Hỏi mà không ai trả lời thì nó biết ngay target đó chết, và ghi `up` bằng 0. Nếu ứng dụng tự đẩy số về, im lặng có thể là chết, cũng có thể là chưa có gì để gửi.

| Được gì khi kéo | Khi nào phải đẩy |
|---|---|
| Có sẵn metric `up`, không viết gì thêm | Việc chạy vài giây rồi thoát, như backup đêm: dùng **Pushgateway**, hoặc ghi file cho node_exporter đọc |
| Ứng dụng không cần biết hệ thống giám sát ở đâu | Target nằm sau tường lửa: đặt một Prometheus bên trong, gửi ra bằng remote write |
| Nhịp đo do Prometheus quyết, không bị dội số liệu | Ứng dụng dùng OpenTelemetry: Prometheus nhận được OTLP nếu bạn bật lên |

> [!WARNING]
> Đừng dùng Pushgateway cho dịch vụ chạy lâu dài. Dịch vụ chết rồi, con số cuối cùng vẫn nằm đó như thể còn sống.

### Đọc một trang /metrics

Gõ `curl -s http://127.0.0.1:8080/metrics` trên máy lab:

```text
# TYPE http_requests_total counter
http_requests_total{code="500",route="/products"} 0.0
http_requests_total{code="200",route="/products"} 131.0
http_requests_total{code="404",route="khac"} 4.0
# TYPE http_requests_in_progress gauge
http_requests_in_progress 1.0
```

Mỗi dòng gồm tên, các **label** trong ngoặc nhọn, và giá trị. Mỗi bộ label khác nhau là một **chuỗi số liệu** (time series) riêng. Không có giờ, vì Prometheus tự ghi giờ lúc nó đọc.

Đặt tên cho dễ đoán: đơn vị gốc ở cuối (`request_duration_seconds`, đừng `request_time_ms`), counter kết thúc bằng `_total`, thứ thay đổi thì để ở label (`orders_total{status="paid"}`, đừng `orders_paid_total`).

### Label, và cái giá của nó

Số chuỗi là tích của số giá trị mỗi label. 5 đường dẫn × 5 mã trả về × 3 container là 75 chuỗi, rất nhẹ. Thêm label `user_id` cho 10.000 khách thì thành **750.000 chuỗi** cho một metric. Số chuỗi này gọi là **cardinality**, và nó ăn RAM.

- **Label tốt:** ít giá trị, biết trước. Mã trả về, phương thức, khu vực, mẫu đường dẫn `/orders/{id}`.
- **Đừng bao giờ làm label:** user_id, email, mã đơn hàng, đường dẫn thật `/orders/8812`, nội dung lỗi, địa chỉ IP. Chúng thuộc về log và trace.

Tìm thủ phạm: mở giao diện Prometheus, vào **Status, TSDB status**, xem metric nào nhiều chuỗi nhất. Chặn nhanh bằng `metric_relabel_configs` trong lúc chờ sửa code.

## 2. Đo cho đúng kiểu

*Slide trang 8 đến 13*

### Bốn kiểu metric

| Kiểu | Dùng cho | Câu hỏi hay dùng |
|---|---|---|
| **Counter** | Đếm việc đã xảy ra: request, lỗi, byte đã gửi. Chỉ tăng, khởi động lại thì về 0 | `rate(x_total[5m])`, `increase(x_total[1h])` |
| **Gauge** | Đo mức hiện tại: RAM trống, hàng đợi, nhiệt độ. Lên xuống tự do | `x`, `max_over_time(x[1h])` |
| **Histogram** | Xem phân bố: thời gian xử lý, cỡ file | `histogram_quantile(0.95, ...)` |
| **Summary** | Ứng dụng tính sẵn percentile | Đọc thẳng, không gộp được |

### Histogram đếm request vào từng ngăn

Số thật của `shop-api` sau 1.234 request. Mỗi ngăn (bucket) đếm mọi request xong trong khoảng thời gian ghi ở `le`, nên các ngăn **cộng dồn**:

| `le` (giây) | 0.025 | 0.05 | 0.1 | 0.2 | 0.3 | 0.5 | 1 | 2.5 | +Inf |
|---|---|---|---|---|---|---|---|---|---|
| Số request | 35 | 309 | 847 | 1.164 | 1.219 | 1.233 | 1.234 | 1.234 | 1.234 |

1.164 trên 1.234 request xong trong 200 ms, tức 94,3%. Vậy p95 nằm đâu đó giữa 200 và 300 ms.

| | Histogram thường | Native histogram | Summary |
|---|---|---|---|
| Ngăn | Bạn tự chọn trước | Tự chia, mịn hơn nhiều | Không có, ứng dụng tính sẵn p95 |
| Gộp nhiều máy | Được | Được | **Không** |
| Tốn bao nhiêu | Mỗi ngăn một chuỗi | Một chuỗi cho tất cả | Mỗi percentile một chuỗi |
| Dùng khi | Thư viện chưa hỗ trợ loại mới | Go, Java; bật `scrape_native_histograms` | Chỉ có một máy, cần rất đúng |

Đặt một ngăn trùng với SLO. SLO nói "300 ms" mà không có ngăn 0.3 thì không tính đúng được phần trăm request đạt.

### Thêm metric vào shop-api

```python
from prometheus_client import Counter, Gauge, Histogram

REQS = Counter("http_requests_total", "Số request đã trả lời", ["route", "code"])
SECS = Histogram("http_request_duration_seconds", "Thời gian xử lý", ["route"],
                 buckets=[.025, .05, .1, .2, .3, .5, 1, 2.5])
BUSY = Gauge("http_requests_in_progress", "Số request đang xử lý")
REQS.labels("/products", "500")      # tạo sẵn chuỗi lỗi từ số 0

# trong do_GET
start = time.perf_counter()
with BUSY.track_inprogress():
    code, route, data = handle(self.path)
SECS.labels(route).observe(time.perf_counter() - start)
REQS.labels(route, str(code)).inc()
```

- Dòng tạo sẵn chuỗi 500 rất đáng giá. Thiếu nó, câu PromQL tính tỷ lệ lỗi sẽ trống rỗng cho tới lỗi đầu tiên.
- Đường dẫn lạ gộp hết vào `khac`. Để nguyên thì mỗi con bot quét web tạo ra hàng nghìn chuỗi.
- Đừng để `/metrics` lộ ra Internet. Chặn ở nginx, hoặc mở ở một port riêng.

### prometheus.yml

```yaml
global: {scrape_interval: 15s}
rule_files: [rules/*.yml]
scrape_configs:
  - job_name: shop-api
    static_configs: [{targets: ["shop-api:8080"]}]
  - job_name: node                        # sửa file danh sách là nhận ngay
    file_sd_configs: [{files: ["targets/node-*.yml"]}]
  - job_name: node-aws
    ec2_sd_configs:
      - region: ap-southeast-1
        port: 9100
        filters: [{name: "tag:monitoring", values: ["on"]}]
    relabel_configs:
      - {source_labels: [__meta_ec2_tag_Name], target_label: may}
```

`job` và `instance` tự thành label của mọi chuỗi. Máy sinh ra rồi biến mất liên tục thì dùng **service discovery**: Prometheus hỏi AWS, Kubernetes, Consul, DNS... rồi tự cập nhật danh sách.

### Ba exporter nhìn cùng một server từ ba chỗ

| Exporter | Port | Nhìn thấy gì |
|---|---|---|
| **node_exporter** | 9100 | Cả máy: CPU, RAM, ổ đĩa, mạng. Cài trên mọi máy Linux |
| **cAdvisor** | 8080 | Từng container. Kubernetes có sẵn trong kubelet, Docker thường thì chạy từ `ghcr.io/google/cadvisor` |
| **blackbox_exporter** | 9115 | Gọi thử như khách: sống không, chứng chỉ còn mấy ngày |

blackbox hơi lạ: Prometheus hỏi blackbox, blackbox mới đi gọi địa chỉ bạn chỉ định. Ba dòng `relabel_configs` làm việc tráo địa chỉ đó:

```yaml
scrape_configs:
  - job_name: goi-thu
    metrics_path: /probe
    params: {module: [http_2xx]}
    static_configs: [{targets: ["https://shop.example.com"]}]
    relabel_configs:
      - {source_labels: [__address__], target_label: __param_target}
      - {source_labels: [__param_target], target_label: instance}
      - {target_label: __address__, replacement: "blackbox:9115"}
```

## 3. PromQL, từng bước một

*Slide trang 14 đến 19*

### Bước 1: chọn đúng chuỗi

| Viết thế này | Nghĩa là |
|---|---|
| `http_requests_total{code="200"}` | Chỉ chuỗi có mã 200 |
| `http_requests_total{code=~"5.."}` | Mã khớp biểu thức chính quy: 500, 502, 503... |
| `http_requests_total{code!="200", job="shop-api"}` | Khác 200, và của shop-api |
| `http_requests_total{code="200"}[1m]` | Mọi lần đo trong 1 phút qua, để đưa cho hàm |
| `http_requests_total offset 1d` | Giá trị vào giờ này hôm qua |

Kết quả trống không phải là lỗi. Nó nghĩa là "không chuỗi nào khớp". Bỏ hết phần trong ngoặc nhọn, xem label thật, rồi thêm lại từng cái.

### Bước 2: rate biến số đếm thành tốc độ

Trong một phút, Prometheus đo được 12 lần, counter đi từ 643 lên 1.234 trong 55 giây. `rate` lấy (1234 − 643) / 55, ra 10,7 request mỗi giây.

- Khoảng thời gian dài ít nhất **4 lần** `scrape_interval`. Đo 15 giây một lần thì dùng từ `[1m]`. Trong Grafana dùng `$__rate_interval`.
- `increase(x[1h])` là tổng tăng trong một giờ. Có thể ra số lẻ vì Prometheus ước lượng phần hai đầu.
- `irate(x[1m])` chỉ dùng hai điểm cuối, hợp để soi, không hợp để cảnh báo.

Nhớ thứ tự: **rate trước, sum sau**. Cộng counter của nhiều máy rồi mới rate thì một máy khởi động lại sẽ làm cả tổng nhảy lung tung.

### Bước 3: sum by, và tỷ lệ lỗi

```promql
# mỗi giây bao nhiêu request, theo mã trả về
sum by (code) (rate(http_requests_total[1m]))

# bao nhiêu phần request bị lỗi
sum(rate(http_requests_total{code=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))
```

Trên máy lab, câu đầu trả về 10,7 với mã 200, 0,7 với mã 404 và 0 với mã 500. Câu sau, hỏi lúc đang có sự cố, trả về 0.0788, tức 7,9%.

- `sum by (code)` giữ label code, cộng dồn phần còn lại. `sum without (instance)` bỏ tên máy, giữ mọi thứ khác.
- Phép chia ghép từng cặp chuỗi có **bộ label giống hệt nhau**. Hai vế lệch label thì kết quả trống. Gom cả hai vế về cùng một bộ label trước.
- 404 không nằm trong `5..`, nên không tính là lỗi của shop-api. Đó là lựa chọn có chủ ý, hãy ghi vào SLO.

### Bước 4: histogram_quantile

```promql
histogram_quantile(0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

Tính tay với bảng ngăn ở trên: 95% của 1.234 là request thứ 1.172,3, tức request thứ 8,3 trong ngăn từ 0.2 đến 0.3. Ngăn đó có 55 request, coi như rải đều, nên p95 = 0.2 + 8,3 / 55 × 0.1 = **0.215 giây**.

- Phải giữ label `le` khi sum. Mất nó là không còn biết ngăn nào.
- Kết quả là **ước lượng**: ngăn rộng thì sai nhiều. Thấy p99 nằm im ở đúng số của ngăn cuối thì thêm ngăn.
- Để tính SLO, đừng dùng percentile. Lấy ngăn `le="0.3"` chia cho `_count`, ra phần request đủ nhanh, và không phải ước lượng.

### Bước 5: predict_linear

"Ổ đĩa trên 90%" kêu cả năm với ổ 2 TB còn trống 200 GB, mà lại quá muộn với ổ 20 GB đang đầy lên mỗi phút. Điều cần biết là còn bao lâu nữa thì hết. Câu này đúng khi ổ sẽ đầy trong 4 giờ tới: `predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[6h], 4 * 3600) < 0`.

Khoảng nhìn lại phải đủ dài. Lúc soạn bài, chúng tôi hỏi với `[5m]` đúng lúc máy đang tải image, và nó đoán ổ đĩa sẽ âm 67 GB. Dùng vài giờ, kèm `for: 10m`.

Ba hàm nữa hay dùng: `absent(up{job="x"})` báo khi metric biến mất, `max_over_time(x[1d])` lấy mức cao nhất trong ngày, `count(x)` đếm số chuỗi.

## 4. Cảnh báo và dashboard

*Slide trang 20 đến 25*

### Hai loại rule

**Recording rule** tính sẵn một câu PromQL rồi cất kết quả thành metric mới, để dashboard và cảnh báo dùng chung một con số. Tên theo mẫu "mức gộp : metric : phép tính". **Alerting rule** là một điều kiện: đúng thì báo.

```yaml
groups:
  - name: shop-api
    rules:
      - record: job:http_errors:ratio_rate5m
        expr: |
          sum by (job) (rate(http_requests_total{code=~"5.."}[5m]))
            / sum by (job) (rate(http_requests_total[5m]))

      - alert: ShopApiDown
        expr: up{job="shop-api"} == 0
        for: 30s                       # đúng liên tục từng này lâu mới kêu
        labels:
          severity: page               # Alertmanager nhìn label này để chọn nơi gửi
        annotations:
          summary: "shop-api không trả lời"
          runbook: "runbooks/shop-api-down.md"
```

Rule cũng là code. `promtool check rules` bắt lỗi cú pháp, `promtool test rules` cho số liệu giả vào rồi xem luật có kêu đúng lúc không. Đưa cả hai vào pipeline.

### Từ lúc hỏng tới lúc chuông kêu mất 43 giây

Giờ thật từ một lần chạy Lab 3, đo mỗi 5 giây:

| Giờ | Chuyện gì xảy ra | Trạng thái |
|---|---|---|
| 12:09:25 | Tắt shop-api | `inactive` |
| 12:09:29 | Lần đo hỏng đầu tiên | `pending` |
| 12:09:59 | Hỏng đủ 30 giây (`for`) | `firing` |
| 12:10:08 | Alertmanager gửi tin, sau khi chờ gom 10 giây (`group_wait`) | `firing` |
| 12:10:27 | Bật lại shop-api | `firing` |
| 12:10:34 | Đo lại được | `inactive` |
| 12:10:38 | Alertmanager báo đã hết | `inactive` |

Đi làm thật thì đo mỗi 15 giây, `for` 1 đến 2 phút, `group_wait` 30 giây là khởi đầu hợp lý. Luật burn rate hai cửa sổ không cần `for`, vì cửa sổ dài đã lo phần "cho chắc". Muốn hết chập chờn bật tắt thì thêm `keep_firing_for`.

### Alertmanager biến nhiều cảnh báo thành ít tin nhắn

| Việc | Cấu hình | Ví dụ |
|---|---|---|
| Gom nhóm | `group_by` | Ba máy cùng báo ShopApiDown thành một tin |
| Chặn bớt | `inhibit_rules` | Đang có page thì giữ ticket cùng dịch vụ lại |
| Im lặng có hạn | silence, tạo bằng `amtool` hoặc giao diện | Sắp bảo trì, không báo ai trong 30 phút |
| Chọn nơi gửi | `route` | `severity="page"` tới người trực, còn lại thành phiếu việc |

Prometheus quyết định **có chuyện hay không**, Alertmanager quyết định **báo ai**. File `alertmanager.yml` đầy đủ nằm ở Lab 3. Trong `inhibit_rules`, dòng `equal: [job]` rất quan trọng: thiếu nó, một dịch vụ hỏng làm câm phiếu việc của cả công ty.

### Grafana bằng file

- **Datasource** nói cho Grafana biết hỏi số ở đâu. Đặt `uid` cố định, để dashboard không lạc datasource khi dựng lại.
- **Biến** lấy danh sách từ `label_values(http_requests_total, route)`, rồi được chèn vào chỗ `$route` trong câu PromQL. Một dashboard dùng cho mọi đường dẫn.
- **Provisioning:** Grafana đọc datasource và dashboard từ file lúc khởi động. Sửa thử trên giao diện, vừa ý thì Export ra JSON rồi đưa vào Git. Xóa Grafana đi dựng lại vẫn còn nguyên.

Grafana cũng tự cảnh báo được, và hỏi được nhiều nguồn trong một luật. Hợp khi bạn không chạy Alertmanager. Chọn **một** nơi đặt luật, đừng để hai nơi cùng kêu.

### Hai sự cố, hai hình dạng khác nhau

- **shop-api bị tắt:** `up` về 0, còn tỷ lệ lỗi 5xx vẫn bằng 0, vì không ai trả lời thì không có gì để đếm. Luật `up == 0` bắt được.
- **Một nửa request lỗi:** `up` vẫn bằng 1, độ trễ vẫn đẹp, chỉ tỷ lệ lỗi vọt lên. Luật burn rate bắt được.

Vì vậy cần cả hai loại luật. Biểu đồ vẽ từ số đo thật nằm ở slide trang 25.

## 5. Vận hành

*Slide trang 26 đến 29*

### Tính trước dung lượng

20 server × 800 chuỗi cộng 10 dịch vụ × 500 chuỗi là 21.000 chuỗi. Đo mỗi 15 giây thành 1.400 mẫu mỗi giây. Mỗi mẫu tốn 1 đến 2 byte trên đĩa, nên 30 ngày cần tối đa 1.400 × 86.400 × 30 × 2 byte, khoảng **7,3 GB**.

- Mặc định giữ 15 ngày. Đổi bằng `--storage.tsdb.retention.time`, và đặt thêm trần dung lượng với `--storage.tsdb.retention.size`.
- Dùng ổ đĩa cục bộ. NFS và EFS không được hỗ trợ, có thể hỏng dữ liệu.
- RAM tăng theo số chuỗi đang sống, không theo số ngày giữ.

Khi cần hơn thế: chạy hai Prometheus giống nhau để không mất số khi máy hỏng (Alertmanager tự gộp cảnh báo trùng), dùng Thanos, Mimir hay VictoriaMetrics để giữ nhiều năm và gộp nhiều cụm, hoặc `remote_write` tới một dịch vụ trả phí, thường tính tiền theo số chuỗi hoặc số mẫu.

### Trên Kubernetes

Chart kube-prometheus-stack dựng sẵn Prometheus, Alertmanager, Grafana, node_exporter và 35 bộ luật viết sẵn:

```bash
helm install prometheus \
  oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
  --version 96.9.5 \
  --namespace monitoring --create-namespace
```

Bạn không sửa `prometheus.yml` nữa mà viết ServiceMonitor. **Prometheus Operator** đọc nó rồi tự viết cấu hình, pod mới mọc lên là tự được đo. File mẫu nằm ở slide trang 27.

ServiceMonitor không ăn? Thường là thiếu label `release` trùng tên bản cài, hoặc `port` không trùng **tên** port trong Service.

### Bảo mật

| Rủi ro | Vì sao | Làm gì |
|---|---|---|
| Ai vào được mạng cũng đọc hết | Giao diện và API ở port 9090 không hỏi mật khẩu | Chỉ nghe ở `127.0.0.1` hoặc mạng nội bộ. Bật mật khẩu và TLS bằng `--web.config.file` |
| Exporter cũng vậy | Port 9100 kể tên ổ đĩa, phiên bản kernel, mọi card mạng | Tường lửa chỉ cho máy Prometheus gọi vào |
| Grafana còn admin/admin | Bản cài tay dùng mật khẩu mặc định | Đặt mật khẩu từ biến môi trường, sau đó dùng đăng nhập chung của công ty |
| Lộ khóa trong cấu hình | Webhook, mật khẩu nằm trong YAML rồi vào Git | Dùng `password_file`, `url_file` trỏ tới file secret |

Xem giao diện từ laptop thì đi qua SSH tunnel: `ssh -L 9090:127.0.0.1:9090 an@lab01`. Đừng bật `--web.enable-admin-api` nếu không cần, ai gọi được nó là xóa được số liệu.

### Lỗi hay gặp

| Bạn thấy | Thường là do | Thử cách này |
|---|---|---|
| Target ghi DOWN | Sai tên, sai port, tường lửa, hoặc `/metrics` trả lời quá chậm | Đọc cột Error ở trang Target health, rồi `curl` đúng địa chỉ đó từ máy Prometheus |
| No data | Sai tên label, hai vế phép chia lệch label, hoặc chưa có lỗi nào để đếm | Bỏ dần từng lớp hàm cho tới khi có số, rồi thêm lại |
| Đồ thị rate đứt đoạn hoặc trống | Khoảng thời gian ngắn hơn hai lần đo | Dùng từ 4 lần `scrape_interval`, hoặc `$__rate_interval` |
| rate ra số vô nghĩa | Dùng rate trên gauge: RAM giảm bị hiểu là counter khởi động lại | Gauge thì vẽ thẳng, muốn xem tốc độ thay đổi dùng `deriv()` |
| Luật đúng mà chuông im | Đang pending, bị inhibit, bị silence, hoặc chưa nối Alertmanager | Xem lần lượt: trang Alerts, rồi `amtool alert query` |
| Prometheus hết RAM | Có label nhiều giá trị | Trang TSDB status, tìm metric nhiều chuỗi nhất |

## Những điều đáng nhớ

1. **Prometheus đi hỏi, nên biết ai chết.** `up` bằng 0 là tín hiệu có sẵn, miễn phí.
2. **Label ít giá trị, biết trước.** user_id thuộc về log, không thuộc về metric.
3. **rate trước, sum sau.** Và khoảng thời gian từ 4 lần chu kỳ đo.
4. **Luật và dashboard nằm trong Git.** Kiểm tra bằng promtool, dựng lại lúc nào cũng được.

## Câu hỏi tự kiểm tra

1. Vì sao shop-api chết hẳn mà tỷ lệ lỗi 5xx vẫn bằng 0?
2. Đo mỗi 30 giây thì `rate` nên dùng khoảng ngắn nhất bao nhiêu?

**Tiếp theo:** làm Lab 2 và Lab 3 trong [Lab & Quiz Bài 01-02](../labs/01-02-monitoring-lab-quiz.md). Bài 03 của module nói về gom log về một chỗ.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
