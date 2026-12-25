# Bài 05: Mạng, Service, Ingress và Gateway API

> Xem bản trình chiếu có sơ đồ đầy đủ: [05-kubernetes-networking.pdf](../slides/05-kubernetes-networking.pdf) | Thực hành: [Lab & Quiz](../labs/03-05-kubernetes-core-lab-quiz.md) | [Mục lục Module 4](../README.md)

Pod tìm nhau thế nào, request từ ngoài đi vào ra sao, chặn đường không nên có, và lần lỗi theo từng chặng.

## 1. Mạng giữa các Pod

*Slide trang 3 đến 5*

Ba luật: mỗi Pod một IP; Pod gọi Pod không qua NAT kể cả khác node; agent trên node gọi được Pod của node đó. Plugin **CNI** làm cho luật đúng.

| Plugin | Đặc điểm | NetworkPolicy |
|---|---|---|
| Calico | Phổ biến khi tự dựng | Có |
| Cilium | Dựa trên eBPF, thay được kube-proxy | Có, cả tầng 7 |
| Flannel | Chỉ lo nối Pod | Không |
| kindnet | Đi kèm kind | Có |
| Amazon VPC CNI | Mặc định trên EKS, Pod nhận IP của VPC | Có, phải bật |

> [!WARNING]
> CNI không hỗ trợ NetworkPolicy thì `apply` vẫn báo thành công nhưng không chặn gì.

## 2. Service và DNS

*Slide trang 6 đến 13*

Pod đổi IP sau mỗi lần deploy. **Service** là địa chỉ ổn định, **EndpointSlice** giữ danh sách IP Pod đang sẵn sàng (API `Endpoints` cũ đã lỗi thời từ 1.33).

```mermaid
flowchart LR
  C[Pod gọi] --> S[Service shop-api]
  S --> P1[Pod :8080]
  S --> P2[Pod :8080]
  E[EndpointSlice] -.danh sách IP.-> S
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: shop-api
spec:
  selector:
    app: shop-api
  ports:
    - name: http
      port: 80
      targetPort: http
```

`port` là của Service, `targetPort` là của Pod. Selector lệch thì EndpointSlice rỗng; `targetPort` sai thì có IP nhưng vẫn `Connection refused`.

| type | Dùng khi |
|---|---|
| `ClusterIP` | Dịch vụ gọi nhau trong cluster |
| `NodePort` | Lab, hoặc đứng sau load balancer tự quản |
| `LoadBalancer` | Mở ra ngoài trên cloud, mỗi Service một LB |
| `ExternalName` | Tên trong cluster cho host bên ngoài |

### DNS

Tên ngắn được ghép search domain của namespace hiện tại. Khác namespace phải gọi `shop-api.shop`, tên đầy đủ `shop-api.shop.svc.cluster.local`.

```bash
kubectl run tam -it --rm --image=busybox:1.38 -- sh
```

### kube-proxy

kube-proxy không chuyển gói tin, nó ghi luật để kernel chuyển.

| Chế độ | Tình trạng (12/2026) |
|---|---|
| `iptables` | Mặc định, dự án đã báo sẽ đổi sang nftables |
| `nftables` | Ổn định từ 1.33, cần kernel từ 5.13 |
| `ipvs` | Lỗi thời từ 1.35, dự kiến gỡ ở 1.40 |

**Headless** (`clusterIP: None`) làm DNS trả IP từng Pod. `externalTrafficPolicy: Local` giữ IP thật của khách. `trafficDistribution: PreferSameZone` ưu tiên Pod cùng zone.

### Lần lỗi Service

Pod Ready? Label khớp selector? `targetPort` đúng? DNS ra IP? Policy chặn?

```bash
kubectl get pods -l app=shop-api
kubectl get endpointslices
kubectl describe svc shop-api
kubectl port-forward pod/TÊN 8080:8080
```

## 3. Đưa traffic từ ngoài vào

*Slide trang 14 đến 22*

Một cửa vào tầng 7 chia theo host và path thay cho mỗi dịch vụ một load balancer.

### Ingress

API Ingress vẫn dùng được (đóng băng tính năng) nhưng cần controller. Không có thì `ADDRESS` trống, không ai báo lỗi.

> [!WARNING]
> **ingress-nginx** của cộng đồng ngừng bảo trì từ tháng 3/2026, không còn bản vá. Đừng cài mới. `ingress2gateway` giúp chuyển YAML sang Gateway API.

### Gateway API

`GatewayClass` (hạ tầng), `Gateway` (vận hành: port, TLS), `HTTPRoute` (đội ứng dụng: host, path, tỷ lệ). Là bộ CRD cài thêm, bản hiện hành 1.6.

```bash
URL=https://github.com/envoyproxy/gateway/releases/download/v1.10.1
kubectl apply --server-side -f $URL/install.yaml
kubectl wait --timeout=5m -n envoy-gateway-system \
  deployment/envoy-gateway --for=condition=Available
```

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: shop-gw
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop-api
spec:
  parentRefs:
    - name: shop-gw
  hostnames: [shop.example.com]
  rules:
    - backendRefs:
        - {name: shop-api, port: 80, weight: 90}
        - {name: shop-api-v2, port: 80, weight: 10}
```

Đo 200 request: 180 vào bản cũ, 20 vào bản mới. Có thể định tuyến theo header (`x-beta: 1`) thay vì tỷ lệ. TLS thêm listener `HTTPS` với `certificateRefs`; production dùng cert-manager.

Route trỏ sang Service ở namespace khác cần `ReferenceGrant` đặt ở namespace của Service, và listener phải cho phép qua `allowedRoutes`.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: ReferenceGrant
metadata:
  name: cho-phep-web
  namespace: shop
spec:
  from:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      namespace: web
  to:
    - {group: "", kind: Service, name: shop-api}
```

| Bạn thấy | Nghĩa là |
|---|---|
| `Accepted=False` | Sai `parentRefs` hoặc namespace không được phép |
| `BackendNotFound` | Sai tên Service |
| `RefNotPermitted` | Thiếu `ReferenceGrant` |
| `404` | Không route nào khớp |
| `500` một phần | Một backend trong nhóm chia weight bị sai |
| `503` | Service không có Pod sẵn sàng |

## 4. NetworkPolicy

*Slide trang 23 đến 25*

Mặc định mở hết. Pod bị một policy chọn thì chỉ những đường được liệt kê mới qua, các policy cộng dồn.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: shop-api-ingress
spec:
  podSelector:
    matchLabels:
      app: shop-api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: frontend
      ports:
        - protocol: TCP
          port: 8080
```

`port` là port của Pod. Chặn egress mà quên UDP và TCP 53 tới CoreDNS thì mọi tên đều `bad address`. `namespaceSelector` và `podSelector` chung một mục là **và**, hai mục là **hoặc**.

## Những điều đáng nhớ

1. **Gọi bằng tên Service,** khác namespace thì thêm tên namespace.
2. **EndpointSlice rỗng** thì xem selector và readiness.
3. **Cửa vào mới dùng Gateway API.**
4. **Policy phải được thử,** và đừng quên DNS.

## Câu hỏi tự kiểm tra

1. Vì sao không ping được IP của Service?
2. Route trả 500 cho một phần request thì xem điều kiện nào?
3. Vì sao policy chỉ cho `role: frontend` lại chặn luôn NodePort?

**Tiếp theo:** Lab 3 trong [Lab & Quiz Bài 03-05](../labs/03-05-kubernetes-core-lab-quiz.md). Bài 06 nói về cấu hình và lưu trữ.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
