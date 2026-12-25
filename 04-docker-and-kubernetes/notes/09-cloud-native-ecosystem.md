# Bài 09: Hệ sinh thái Cloud Native

> Xem bản trình chiếu có sơ đồ đầy đủ: [09-cloud-native-ecosystem.pdf](../slides/09-cloud-native-ecosystem.pdf) | Thực hành: [Lab & Quiz](../labs/08-09-operations-cloud-native-lab-quiz.md) | [Mục lục Module 4](../README.md)

Quanh Kubernetes có hàng trăm công cụ. Bài này cho bạn cái khung để biết cái nào giải quyết chuyện gì, và khi nào chưa cần.

Số liệu về CNCF ghi theo tháng 12/2026.

## 1. Cloud native là gì

*Slide trang 3 đến 6*

Cloud native nói về tính chất của hệ thống, không nói về chỗ đặt máy. Mục tiêu là hệ thống **ghép lỏng, chịu lỗi, quản lý được, quan sát được**, để thay đổi thường xuyên mà an toàn. Chép nguyên máy ảo lên cloud chưa phải cloud native.

| Ứng dụng nên | Trên Kubernetes |
|---|---|
| Để cấu hình ngoài image | ConfigMap, Secret |
| Không giữ trạng thái trong tiến trình | Session để ở Redis, database |
| Ghi log ra stdout | `kubectl logs`, bộ gom log |
| Khởi động nhanh, tắt êm | readinessProbe, xử lý SIGTERM |
| Dùng cùng một image cho mọi môi trường | Khác nhau ở cấu hình |

### Monolith hay microservices

| Nên giữ một khối khi | Cân nhắc tách khi |
|---|---|
| Một đội nhỏ, sản phẩm còn đổi hướng nhiều | Nhiều đội giẫm chân nhau khi cùng deploy |
| Chưa rõ ranh giới, chưa có CI/CD và metric | Một phần cần scale riêng, đã tự động hóa deploy |

Microservices đổi lời gọi hàm lấy lời gọi qua mạng. Đội nhỏ, ranh giới chưa rõ, chưa có CI/CD và metric thì giữ một khối. Kubernetes chạy monolith tốt.

## 2. CNCF và bản đồ công cụ

*Slide trang 7 đến 11*

**CNCF** thuộc Linux Foundation, giữ hơn 230 dự án, xếp ba mức:

```mermaid
flowchart LR
  S[Sandbox: thử nghiệm] --> I[Incubating: có người chạy thật] --> G[Graduated: dùng rộng, đã kiểm toán]
```

| Tầng | Ví dụ |
|---|---|
| Giao hàng | Helm, Argo CD, Flux, Tekton, Harbor, Backstage |
| Quan sát | Prometheus, OpenTelemetry, Jaeger, Fluentd |
| Bảo mật và chính sách | cert-manager, Falco, Kyverno, OPA, SPIFFE |
| Mạng và giao tiếp | Cilium, Envoy, CoreDNS, Istio, Linkerd |
| Chạy ứng dụng | Kubernetes, KEDA, Knative, Dapr, Crossplane |
| Nền | containerd, CRI-O, etcd, Rook, Longhorn |

**Chuẩn giao diện:** OCI (image và runtime), CRI (chạy container), CNI (mạng), CSI (ổ đĩa). Nhờ chúng bạn thay từng mảnh mà không sửa ứng dụng.

> [!TIP]
> Mức trưởng thành cao nghĩa là cộng đồng rộng và đã kiểm bảo mật, chưa chắc đã hợp với bạn.

### Chọn công cụ

| Câu hỏi | Dấu hiệu nên dừng lại |
|---|---|
| Đang đau chuyện gì, đo được không? | "Công ty khác dùng nên mình dùng" |
| Tính năng có sẵn đã đủ chưa? | Cài cả mesh chỉ để retry cho một service |
| Ai nâng cấp và gỡ lỗi nó? | Không ai đọc tài liệu vận hành |
| Dự án còn sống không? | Cả năm không có bản vá |
| Gỡ ra được không? | Dữ liệu bị khóa trong định dạng riêng |

Mỗi công cụ trong cluster là thêm Pod, thêm CRD, thêm quyền RBAC và thêm một thứ phải kiểm trước mỗi lần nâng cấp.

## 3. Mở rộng Kubernetes

*Slide trang 12 đến 18*

### CRD và operator

**CRD** thêm loại đối tượng vào API. **Operator** là controller biết cách vận hành một thứ cụ thể: bạn khai `instances: 3`, nó tạo Pod, PVC, Service và lo failover. Operator thường cần quyền rộng, đọc ClusterRole trước khi cài.

### Autoscaling

| Loại | Làm gì |
|---|---|
| HorizontalPodAutoscaler | Thêm Pod. Cần metrics-server và `requests` |
| VerticalPodAutoscaler | Chỉnh requests cho Pod to hơn |
| Cluster Autoscaler, Karpenter | Thêm máy khi Pod Pending vì hết chỗ |

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: shop-api
  namespace: shop
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: shop-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

Số bản mới là làm tròn lên của (số hiện tại × mức đo / mức đích). 3 bản, CPU 90%, đích 60% thì ra 5 bản. Phần trăm tính trên `requests`.

**KEDA** co giãn theo việc đang chờ (hàng đợi, lag, lịch) và xuống được 0 bản. Hợp với worker, không hợp với API khách đang chờ.

### Service mesh

Đặt proxy cạnh ứng dụng (sidecar) hoặc trên mỗi node (ambient) để có mTLS, retry, chia traffic, metric đồng nhất. Cái giá là độ trễ, tài nguyên và thêm một lớp phải gỡ lỗi. Vài service thì NetworkPolicy thường đủ.

### Dữ liệu

Đang ở cloud thì database managed thường là lựa chọn đầu tiên. Tự chạy thì dùng operator (ví dụ CloudNativePG). StatefulSet cho tên và ổ đĩa cố định, không tự failover hay sao lưu.

## 4. Giao hàng, bảo mật và chi phí

*Slide trang 19 đến 26*

- **GitOps** (Argo CD, Flux): agent trong cluster kéo trạng thái từ Git.
- **Blue-green** chuyển cả lưu lượng một lần. **Canary** tăng dần và đo, công cụ tự động hóa là Argo Rollouts, Flagger.
- **Chuỗi cung ứng:** tạo SBOM, quét, ký image theo digest, admission chỉ nhận image đúng chữ ký.

```bash
syft registry.example.com/shop-api:1.0 -o spdx-json > sbom.json
```

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: cam-latest
spec:
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments"]
  validations:
    - expression: >-
        object.spec.template.spec.containers.all(
        c, !c.image.endsWith(":latest"))
      message: "không dùng tag latest"
```

Policy chỉ có tác dụng khi có thêm `ValidatingAdmissionPolicyBinding`. Cần làm nhiều hơn thì dùng Kyverno hoặc OPA Gatekeeper.

> [!WARNING]
> Secret chỉ được mã hóa base64. Cần encryption at rest và RBAC chặt, hoặc SOPS, Sealed Secrets, External Secrets Operator, Vault hay OpenBao.

| Việc | Công cụ hay gặp |
|---|---|
| Metric, log, trace | Prometheus, Grafana Alloy, Loki, OpenTelemetry (Module 7) |
| Sao lưu theo namespace | Velero |
| Chi phí | OpenCost, công cụ của cloud |

Lãng phí hay gặp: `requests` quá cao, node trống, môi trường thử chạy cả đêm, load balancer và ổ đĩa mồ côi, không gắn label nên không biết của ai.

Thêm công cụ theo nhu cầu: trước hết RBAC, requests, probe, sao lưu; có người dùng thật thì metric, log, cảnh báo, PDB; nhiều đội thì GitOps, chính sách, quản lý bí mật.

## Những điều đáng nhớ

1. **Cloud native là tính chất** của hệ thống.
2. **OCI, CRI, CNI, CSI** giữ cho bạn quyền thay từng mảnh.
3. **Operator** là controller có tri thức vận hành.
4. **Cài khi có nỗi đau đo được.**

## Câu hỏi tự kiểm tra

1. Worker xử lý hàng đợi nên co giãn theo gì?
2. Vì sao ký image theo digest mà không theo tag?
3. CRD không có controller thì chuyện gì xảy ra?

**Tiếp theo:** Module 5 bắt đầu với Git. Thực hành trong [Lab & Quiz Bài 08-09](../labs/08-09-operations-cloud-native-lab-quiz.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
