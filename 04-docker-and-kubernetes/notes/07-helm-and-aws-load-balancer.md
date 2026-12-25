# Bài 07: Helm và AWS Load Balancer Controller

> Slide: [07-helm-and-aws-load-balancer.pdf](../slides/07-helm-and-aws-load-balancer.pdf) | Thực hành: [Lab & Quiz](../labs/06-07-storage-helm-lab-quiz.md) | [Mục lục Module 4](../README.md)

Helm đóng gói YAML thành chart, cài và quay lui có lịch sử. AWS Load Balancer Controller biến Ingress trên EKS thành load balancer thật. Phần Helm đã chạy thật trên cluster kind; phần AWS chưa chạy trên tài khoản thật.

## 1. Vì sao cần Helm

*Slide trang 3 đến 4*

Chép YAML cho dev, staging, prod thì sớm muộn cũng lệch. Helm giữ một bộ template, phần khác nhau nằm trong values. Vài file YAML và một môi trường thì chưa cần; Kustomize (`kubectl apply -k`) cũng là lựa chọn.

## 2. Chart, release, repository

*Slide trang 5 đến 6*

| Từ | Nghĩa |
|---|---|
| Chart | Gói chứa template và values mặc định |
| Release | Một lần cài chart, có tên, namespace, số revision |
| Repository | Nơi phát hành chart: HTTP hoặc registry OCI |

Helm chỉ chạy ở phía bạn và dùng quyền của kubeconfig. Lịch sử release lưu trong Secret của namespace, kèm mọi values đã truyền.

```bash
curl -sSLO https://get.helm.sh/helm-v4.3.3-linux-amd64.tar.gz
tar xzf helm-v4.3.3-linux-amd64.tar.gz
sudo install -m 0755 linux-amd64/helm /usr/local/bin/helm
```

## 3. Chart của người khác

*Slide trang 7 đến 8*

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update
helm show values eks/aws-load-balancer-controller --version 3.8.0
helm template r eks/aws-load-balancer-controller --version 3.8.0 > xem.yaml
```

Đọc file render để biết image từ đâu, có ClusterRole hay webhook nào, dùng ổ và Service gì. Luôn ghim `--version`.

> [!WARNING]
> Từ 8/2025 Bitnami thu hẹp phần miễn phí. Ngày 25/12/2026, chart `bitnami/postgresql` 18.12.34 mặc định dùng image tag `latest`. Ghim phiên bản và giữ bản sao những gì quan trọng.

## 4. Cấu trúc chart

*Slide trang 9 đến 11*

```text
shop-chart/
  Chart.yaml
  values.yaml
  templates/
    _helpers.tpl
    deployment.yaml
    service.yaml
  charts/
  crds/
```

Trong `Chart.yaml`, `version` là phiên bản của gói, `appVersion` là phiên bản ứng dụng.

```mermaid
flowchart LR
  V[values] --> R[helm template]
  T[templates] --> R
  R --> Y[YAML] --> A[API server]
```

## 5. Template và values

*Slide trang 12 đến 14*

| Cú pháp | Tác dụng |
|---|---|
| `default` | Giá trị thay thế khi không truyền |
| `required` | Dừng với thông báo của bạn |
| `quote` | Giữ chuỗi là chuỗi |
| `toYaml`, `nindent` | Đổ cả khối và thụt đúng cột |
| `include` | Gọi đoạn trong `_helpers.tpl` |

Thứ tự ưu tiên: `values.yaml` của chart, rồi các file `-f` theo thứ tự, rồi `--set`. Map được gộp sâu, danh sách bị thay cả cục.

## 6. Kiểm trước khi cài

*Slide trang 15*

```bash
helm lint shop-chart
helm template web shop-chart -f values-prod.yaml
helm install web shop-chart -n shop-dev --create-namespace --dry-run=server
```

`lint` và `template` không cần cluster. `--dry-run=server` để API server kiểm tra; output có cả Secret, thêm `--hide-secret` khi log bị lưu lại.

## 7. Vòng đời release

*Slide trang 16 đến 18*

```bash
helm upgrade --install web ./shop-chart -n shop-prod -f values-prod.yaml --rollback-on-failure --timeout 5m
helm history web -n shop-prod
helm rollback web 1 -n shop-prod
helm uninstall web -n shop-prod
```

Mỗi thay đổi là một revision, rollback cũng tạo revision mới. Rollback trả lại manifest, không trả lại dữ liệu. Không có cờ đợi thì Helm báo thành công ngay khi API nhận manifest.

## 8. Checksum, Helm 4 và hai cái bẫy

*Slide trang 19 đến 21*

Đổi ConfigMap không làm Pod template đổi. Gắn annotation `checksum/config` chứa mã băm của file ConfigMap để rolling update tự chạy.

| Helm 3 | Helm 4 |
|---|---|
| `--atomic` | `--rollback-on-failure` |
| `--force` | `--force-replace` |
| Vá phía client | Server-side apply cho release cài mới |

Helm 3 chỉ còn vá bảo mật tới 10/02/2027.

> [!WARNING]
> Đã đo trên lab: sửa replica bằng `kubectl scale` rồi `helm upgrade` thì lỗi `conflict with "kubectl"`. Và `helm upgrade` chỉ kèm `--set` làm mất các giá trị đã truyền bằng `-f` lần trước.

## 9. AWS Load Balancer Controller

*Slide trang 22 đến 25*

Controller theo dõi Ingress, HTTPRoute, Service rồi gọi API AWS để dựng load balancer.

| Bạn tạo | AWS dựng |
|---|---|
| `Ingress` với `ingressClassName: alb` | ALB |
| Gateway và HTTPRoute | ALB |
| Service loại `LoadBalancer` | NLB |

`target-type: instance` đi qua NodePort, `ip` đi thẳng tới Pod. Controller cần IAM role (Pod Identity hoặc IRSA). Subnet public gắn tag `kubernetes.io/role/elb = 1`, private gắn `kubernetes.io/role/internal-elb = 1`. EKS Auto Mode có sẵn khả năng này.

## 10. Cài đặt, Ingress và Gateway API

*Slide trang 26 đến 28*

```bash
helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system --version 3.8.0 \
  --set clusterName=shop-eks \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

Annotation hay dùng, đều có tiền tố `alb.ingress.kubernetes.io/`: `scheme` (mặc định `internal`), `target-type`, `healthcheck-path`, `certificate-arn`, `listen-ports`, `ssl-redirect`, `group.name`.

Với Gateway API: `GatewayClass` dùng `controllerName: gateway.k8s.aws/alb`, cấu hình ALB nằm trong `LoadBalancerConfiguration`.

> [!WARNING]
> `helm upgrade` không cập nhật CRD. Đọc release note của controller trước khi nâng.

## 11. Tìm lỗi và dọn dẹp

*Slide trang 29*

Xem `kubectl describe ingress`, log của controller, rồi sức khỏe target group. Xong việc thì **xóa Ingress trước**, đợi ALB biến mất, rồi mới gỡ controller và cluster.

## Những điều đáng nhớ

*Slide trang 30*

- Đọc `helm show values` và `helm template` trước khi cài, ghim phiên bản.
- Truyền đủ values mỗi lần upgrade, đừng sửa tay đối tượng của release.
- `--rollback-on-failure` cần readiness probe đúng.
- Load balancer do controller tạo vẫn tính tiền nếu bị bỏ quên.

## Câu hỏi tự kiểm tra

1. `version` và `appVersion` trong `Chart.yaml` khác gì nhau?
2. Vì sao upgrade chỉ với `--set` làm mất số replica?
3. ALB tạo ra mà Internet không vào được, kiểm annotation nào?
4. Vì sao phải xóa Ingress trước khi xóa cluster?

Tiếp theo: Bài 08 về vận hành cluster. Thấy chỗ nào sai hoặc khó hiểu, hãy mở [issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues).
