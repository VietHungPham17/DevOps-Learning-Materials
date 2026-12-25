# Bài 04: Workload trên Kubernetes

> Xem bản trình chiếu có sơ đồ đầy đủ: [04-kubernetes-workloads.pdf](../slides/04-kubernetes-workloads.pdf) | Thực hành: [Lab & Quiz](../labs/03-05-kubernetes-core-lab-quiz.md) | [Mục lục Module 4](../README.md)

Bài này đặt `shop-api` lên cluster, cập nhật mà khách không thấy lỗi, và đọc được Pod đang kêu gì khi nó không chịu chạy.

## 1. Pod

*Slide trang 3 đến 9*

**Pod** là một hoặc vài container dùng chung IP, port (gọi nhau qua `localhost`) và volume khai báo, luôn nằm trên cùng một node. Thường là một container một Pod. Đừng nhét app và database vào một Pod. Pod dùng một lần: chết thì bị thay bằng Pod mới, IP mới.

| STATUS | Nghĩa là | Xem tiếp |
|---|---|---|
| `Pending` | Chưa được xếp node | `describe pod` |
| `ContainerCreating` | Đang kéo image, gắn volume, cấp mạng | `describe pod` |
| `ErrImagePull`, `ImagePullBackOff` | Sai tên, sai tag, thiếu quyền | `describe pod` |
| `CrashLoopBackOff` | Chạy rồi thoát, nhiều lần | `logs --previous` |
| `OOMKilled` | Vượt trần RAM, exit 137 | `describe pod` |

`CrashLoopBackOff` là trạng thái **đang chờ thử lại**, không phải nguyên nhân. Thời gian chờ tăng gấp đôi từ 10 giây, tối đa 5 phút.

```bash
kubectl logs TÊN-POD --previous
kubectl describe pod TÊN-POD
```

### Ba loại probe

| Probe | Câu hỏi | Thất bại thì |
|---|---|---|
| `startupProbe` | Khởi động xong chưa? | Hai probe kia tạm chờ, quá hạn thì khởi động lại |
| `readinessProbe` | Nhận request được chưa? | Rút Pod khỏi Service, không khởi động lại |
| `livenessProbe` | Còn cứu được không? | kubelet giết và chạy lại |

```yaml
readinessProbe:
  httpGet: {path: /health, port: 8080}
livenessProbe:
  httpGet: {path: /health, port: 8080}
  periodSeconds: 10
startupProbe:
  httpGet: {path: /health, port: 8080}
  failureThreshold: 30
```

> [!WARNING]
> Đừng để liveness kiểm tra database. Database chậm một phút là mọi Pod bị giết cùng lúc.

Liveness trỏ sai đường dẫn: STATUS vẫn `Running`, chỉ cột `RESTARTS` tăng. Đo trên lab: 3 lần restart trong 50 giây.

### Init container và sidecar

**Init container** chạy lần lượt trước app và phải xong. **Sidecar** là init container có `restartPolicy: Always` (ổn định từ 1.33), chạy song song với app suốt đời Pod.

```yaml
initContainers:
  - name: wait-db
    image: busybox:1.38
    command: ["sh", "-c", "until nslookup db.shop.svc.cluster.local; do sleep 2; done"]
  - name: log-tail
    image: busybox:1.38
    restartPolicy: Always
    command: ["sh", "-c", "tail -n +1 -F /logs/app.log"]
```

## 2. Deployment

*Slide trang 10 đến 16*

```mermaid
flowchart TD
  D[Deployment] --> R1[ReplicaSet bản cũ, 0 Pod]
  D --> R2[ReplicaSet bản mới]
  R2 --> P1[Pod]
  R2 --> P2[Pod]
  R2 --> P3[Pod]
```

ReplicaSet giữ đủ N Pod khớp nhãn. Đổi template (image, env, tài nguyên) thì có ReplicaSet mới, đổi `replicas` thì không.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: shop-api
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: shop-api
    spec:
      containers:
        - name: api
          image: shop-api:1.0.0
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet: {path: /health, port: http}
```

`selector` phải khớp nhãn trong template và không sửa được sau khi tạo.

### Rolling update và quay lui

```bash
kubectl set image deploy/shop-api api=shop-api:1.1.0
kubectl rollout status deploy/shop-api
kubectl rollout history deploy/shop-api
kubectl rollout undo deploy/shop-api
```

| Chiến lược | Hợp khi |
|---|---|
| `maxSurge: 1, maxUnavailable: 0` | API cần giữ đủ sức phục vụ |
| `25%` và `25%` (mặc định) | Có dư công suất |
| `Recreate` | Hai phiên bản không được chạy cùng lúc |

Tag không tồn tại thì Pod mới kẹt `ErrImagePull`, Pod cũ vẫn phục vụ. Sau `undo` phải sửa cả file trong Git.

### Tắt Pod không mất request

Khi xóa Pod, việc rút khỏi Service và gửi SIGTERM chạy **song song**. Cần hai thứ: app bắt SIGTERM, và `preStop` chờ vài giây.

```yaml
lifecycle:
  preStop:
    sleep:
      seconds: 5
```

| Đo trên lab | Kết quả |
|---|---|
| Rolling update 250 request, không `preStop` | lỗi 1, 3, 2 request qua ba lượt |
| Như trên, có `preStop` | 0 ở cả ba lượt |
| `kubectl delete pod`, app không bắt SIGTERM | 30,7 giây |
| `kubectl delete pod`, app có bắt SIGTERM | 1,1 giây |

## 3. Tài nguyên

*Slide trang 17 đến 21*

```yaml
resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    memory: 128Mi
```

`requests` dùng để **xếp chỗ** (scheduler cộng requests, không nhìn mức dùng thật). `limits` là trần: vượt CPU thì bị hãm, vượt RAM thì `OOMKilled`.

| QoS | Khi nào | Bị đuổi |
|---|---|---|
| `Guaranteed` | Mọi container có requests bằng limits, cả CPU và RAM | Sau cùng |
| `Burstable` | Có khai nhưng không đủ điều kiện trên | Ở giữa |
| `BestEffort` | Không khai gì | Đầu tiên |

Đổi tài nguyên tại chỗ (ổn định từ 1.35), thử trên lab số restart vẫn là 0:

```bash
kubectl patch pod TÊN --subresource resize \
  -p '{"spec":{"containers":[{"name":"api","resources":{"requests":{"cpu":"100m"},"limits":{"memory":"256Mi"}}}]}}'
```

**HPA** (`autoscaling/v2`) đổi số Pod theo tải, tính phần trăm trên requests, cần metrics-server. **PodDisruptionBudget** giữ tối thiểu khi `drain`, không chặn được máy hỏng đột ngột.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: shop-api
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: shop-api
```

## 4. Workload khác và gỡ lỗi

*Slide trang 22 đến 25*

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: don-log
spec:
  schedule: "0 2 * * *"
  timeZone: Asia/Ho_Chi_Minh
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: don
              image: busybox:1.38
              command: ["sh", "-c", "echo don log cu"]
```

```bash
kubectl create job --from=cronjob/don-log don-tay
kubectl logs job/don-tay
```

| Loại | Dùng cho |
|---|---|
| Deployment | API, web, worker không giữ dữ liệu |
| Job, CronJob | Việc làm xong thì thôi. Phải chạy hai lần vẫn đúng |
| DaemonSet | Mỗi node một Pod: log, giám sát, mạng |
| StatefulSet | Tên và ổ đĩa ổn định. Không tự làm replication |

Gỡ lỗi theo thứ tự: `get pods -o wide`, `describe pod` (Events), `logs --previous`, `exec` hoặc `kubectl debug -it TÊN --image=busybox:1.38 --target=api`.

## Những điều đáng nhớ

1. **Pod dùng một lần.** Sửa Deployment, đừng sửa Pod.
2. **Readiness rút traffic, liveness giết.**
3. **Tắt gọn cần hai thứ:** bắt SIGTERM và `preStop`.
4. **requests để xếp, limits để chặn.**

## Câu hỏi tự kiểm tra

1. Pod `Running` mà Service không chuyển request tới, bạn xem cột nào?
2. Vì sao `CrashLoopBackOff` không phải là nguyên nhân?
3. Vì sao có readiness rồi vẫn có thể rớt request khi deploy?

**Tiếp theo:** [Bài 05](05-kubernetes-networking.md). Lab 2 trong [Lab & Quiz Bài 03-05](../labs/03-05-kubernetes-core-lab-quiz.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
