# Lab & Quiz: Kubernetes cơ bản, Bài 03 đến Bài 05

> Bản in khổ A4: [03-05-kubernetes-core-lab-quiz.pdf](03-05-kubernetes-core-lab-quiz.pdf) | Xem lại bài giảng: [Bài 03](../notes/03-kubernetes-architecture.md), [Bài 04](../notes/04-kubernetes-workloads.md), [Bài 05](../notes/05-kubernetes-networking.md) | [Mục lục Module 4](../README.md)

Ba lab dùng chung một cluster và một ứng dụng `shop-api`. Làm lần lượt, đừng xóa cluster giữa chừng.

| Phần | Nội dung | Thời gian |
|---|---|---|
| Lab 1 | Dựng cluster 3 node bằng kind, mổ control plane, thử tắt scheduler và một node | 60 phút |
| Lab 2 | Deploy shop-api, rolling update không mất request, gỡ lỗi một manifest hỏng | 75 phút |
| Lab 3 | Service, DNS, Gateway API chia traffic, NetworkPolicy | 75 phút |
| Quiz | 15 câu tình huống, bấm vào từng câu để mở đáp án | 20 phút |

Mọi lệnh gõ trong máy Linux `lab01`, đã cài Docker theo Bài 01 và user của bạn chạy được `docker` không cần `sudo`. Số đo trong bài lấy trên máy ảo Ubuntu 26.04 chip ARM, 4 vCPU, 5 GB RAM. **Máy bạn sẽ ra số khác**, tên Pod và IP cũng khác.

## Lab 1. Dựng cluster và mổ control plane

**Mục tiêu:** có một cluster 3 node, chỉ ra được từng thành phần đang chạy ở đâu, và thấy điều gì xảy ra khi scheduler hoặc một node biến mất.

### Chuẩn bị

- [ ] Máy `lab01` còn trống ít nhất 3 GB RAM và 10 GB ổ đĩa (`free -m`, `df -h`).
- [ ] `docker ps` chạy được.
- [ ] Port 30080 đang trống: `ss -tln | grep 30080` không in gì.

### Các bước

#### Bước 1. Cài kind và kubectl

```bash
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
curl -sSLo kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-$ARCH
curl -sSLo kubectl https://dl.k8s.io/release/v1.37.0/bin/linux/$ARCH/kubectl
sudo install -m 0755 kind kubectl /usr/local/bin/
kind version
kubectl version --client
```

#### Bước 2. Khai cluster và tạo

```bash
mkdir -p ~/k8s-lab && cd ~/k8s-lab
cat > kind.yaml <<'YAML'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 30080
        listenAddress: "127.0.0.1"
  - role: worker
  - role: worker
YAML
kind create cluster --name shop --config kind.yaml
kubectl get nodes
```

Lần đầu phải tải image node khoảng 355 MB. Sau đó tạo cluster mất khoảng nửa phút. Chờ tới khi cả ba node đều `Ready`:

```text
NAME                 STATUS   ROLES           AGE   VERSION
shop-control-plane   Ready    control-plane   50s   v1.37.0
shop-worker          Ready    <none>          36s   v1.37.0
shop-worker2         Ready    <none>          35s   v1.37.0
```

#### Bước 3. Tìm từng thành phần của control plane

```bash
kubectl get pods -n kube-system -o wide
kubectl config get-contexts
docker exec shop-control-plane ls /etc/kubernetes/manifests
docker exec shop-control-plane systemctl is-active kubelet containerd
```

Bạn phải thấy bốn file `etcd.yaml`, `kube-apiserver.yaml`, `kube-controller-manager.yaml`, `kube-scheduler.yaml`. Đó là static Pod: kubelet đọc thẳng từ thư mục này. Còn kubelet và containerd là dịch vụ systemd, không phải Pod.

#### Bước 4. Nhìn vào etcd

```bash
kubectl -n kube-system exec etcd-shop-control-plane -- etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/namespaces --prefix --keys-only
```

Mỗi đối tượng là một khóa, ví dụ `/registry/namespaces/kube-system`. Bạn chỉ đọc. Đừng bao giờ sửa etcd bằng tay.

#### Bước 5. Tắt scheduler và xem chuyện gì xảy ra

Chuyển file static Pod ra ngoài thì kubelet tắt scheduler. Đoán trước: Pod mới sẽ ở trạng thái nào?

```bash
docker exec shop-control-plane mv /etc/kubernetes/manifests/kube-scheduler.yaml /root/
sleep 20
kubectl create deployment thu --image=nginx:1.30-alpine --replicas=2
sleep 10
kubectl get pods
kubectl describe pod -l app=thu
```

Hai Pod phải nằm ở `Pending`, và `describe` không có sự kiện nào: không ai nhận việc xếp chỗ, nên cũng không ai báo lỗi. Trả scheduler về:

```bash
docker exec shop-control-plane mv /root/kube-scheduler.yaml /etc/kubernetes/manifests/
sleep 40
kubectl get pods -o wide
kubectl delete deployment thu
```

#### Bước 6. Tắt một worker (tùy chọn, mất khoảng 7 phút)

```bash
kubectl create deployment thu --image=nginx:1.30-alpine --replicas=3
kubectl rollout status deployment/thu
kubectl get pods -o wide
docker stop shop-worker2
date +%T
kubectl get nodes
```

Gõ lại `kubectl get nodes` và `kubectl get pods -o wide` mỗi phút. Số đo của bài: khoảng 51 giây thì node thành `NotReady`, khoảng 352 giây thì Pod thay thế chạy xong. Sau đó bật node lại:

```bash
docker start shop-worker2
kubectl delete deployment thu
```

### Tự kiểm tra Lab 1

- [ ] Chỉ ra được thành phần nào là static Pod, thành phần nào là dịch vụ systemd.
- [ ] Giải thích được vì sao Pod `Pending` mà không có sự kiện nào khi scheduler tắt.
- [ ] Nói được 352 giây đến từ đâu (nếu làm bước 6).

## Lab 2. Đưa shop-api lên cluster

**Mục tiêu:** viết Deployment có probe và tài nguyên, cập nhật bản mới mà không mất request, và tự tìm ba lỗi trong một manifest.

### Chuẩn bị

- [ ] Cluster `shop` của Lab 1 đang chạy, cả ba node `Ready`.
- [ ] Đang đứng ở `~/k8s-lab`.

### Các bước

#### Bước 1. Viết ứng dụng và build hai phiên bản

```bash
cat > app.py <<'PY'
import json
import os
import signal
import socket
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

VERSION = os.environ.get("VERSION", "1.0.0")
PRODUCTS = [
    {"id": 1, "name": "ao thun", "price": 99000},
    {"id": 2, "name": "quan jean", "price": 349000},
]


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            self.reply(200, {"status": "ok", "version": VERSION,
                             "pod": socket.gethostname()})
        elif self.path == "/products":
            self.reply(200, PRODUCTS)
        else:
            self.reply(404, {"error": "not found"})

    def reply(self, code, body):
        data = (json.dumps(body) + "\n").encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)


# Chạy làm PID 1 nên phải tự bắt SIGTERM, không thì Kubernetes đợi đủ 30 giây
signal.signal(signal.SIGTERM, lambda *_: sys.exit(0))
ThreadingHTTPServer(("0.0.0.0", 8080), Handler).serve_forever()
PY
cat > Dockerfile <<'DOCKER'
FROM python:3.14-alpine
WORKDIR /app
COPY app.py .
ARG VERSION=1.0.0
ENV VERSION=$VERSION PYTHONUNBUFFERED=1
USER 10001
EXPOSE 8080
CMD ["python", "app.py"]
DOCKER
docker build -t shop-api:1.0.0 .
docker build -t shop-api:1.1.0 --build-arg VERSION=1.1.0 .
kind load docker-image shop-api:1.0.0 shop-api:1.1.0 --name shop
```

#### Bước 2. Deployment và Service

```bash
cat > deploy.yaml <<'YAML'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
  labels:
    app: shop-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: shop-api
  strategy:
    type: RollingUpdate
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
            httpGet:
              path: /health
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              memory: 128Mi
YAML
cat > svc.yaml <<'YAML'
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
---
apiVersion: v1
kind: Service
metadata:
  name: shop-api-nodeport
spec:
  type: NodePort
  selector:
    app: shop-api
  ports:
    - port: 80
      targetPort: http
      nodePort: 30080
YAML
kubectl create namespace shop
kubectl config set-context --current --namespace=shop
kubectl apply -f deploy.yaml -f svc.yaml
kubectl rollout status deployment/shop-api
sleep 5
curl -s http://localhost:30080/health
curl -s http://localhost:30080/products
```

Kết quả mong đợi:

```text
{"status": "ok", "version": "1.0.0", "pod": "shop-api-766cf4767-xqg7l"}
[{"id": 1, "name": "ao thun", "price": 99000}, {"id": 2, "name": "quan jean", "price": 349000}]
```

#### Bước 3. Xóa một Pod

```bash
kubectl get pods -o wide
kubectl delete pod $(kubectl get pod -l app=shop-api -o name | head -1 | cut -d/ -f2)
kubectl get pods
```

Vẫn đủ 3 Pod, một Pod có tuổi vài giây. Lệnh xóa xong sau khoảng 1 giây nhờ app bắt SIGTERM.

#### Bước 4. Rolling update khi đang có request

```bash
cat > tai.sh <<'SH'
for i in $(seq 250); do
  curl -s -m 2 http://localhost:30080/health || echo FAIL
  sleep 0.1
done > traffic.log
SH
bash tai.sh & sleep 1
kubectl set image deployment/shop-api api=shop-api:1.1.0
kubectl rollout status deployment/shop-api
wait
grep -c FAIL traffic.log
grep -o '"version": "[0-9.]*"' traffic.log | sort | uniq -c
```

Số dòng `FAIL` thường từ 0 đến vài dòng. Ba lượt đo của bài cho 1, 3 và 2.

#### Bước 5. Thêm preStop rồi đo lại

```bash
kubectl patch deployment shop-api -p '{"spec":{"template":{"spec":{"containers":[
  {"name":"api","lifecycle":{"preStop":{"sleep":{"seconds":5}}}}]}}}}'
kubectl rollout status deployment/shop-api
sleep 10
bash tai.sh & sleep 1
kubectl set image deployment/shop-api api=shop-api:1.0.0
kubectl rollout status deployment/shop-api
wait
grep -c FAIL traffic.log
```

Lần này phải ra `0`.

#### Bước 6. Ra một bản hỏng rồi quay lui

```bash
kubectl set image deployment/shop-api api=shop-api:9.9.9
sleep 30
kubectl get pods
curl -s http://localhost:30080/health
kubectl rollout history deployment/shop-api
kubectl rollout undo deployment/shop-api
kubectl rollout status deployment/shop-api
```

Một Pod mới kẹt ở `ErrImagePull` hoặc `ImagePullBackOff`, ba Pod cũ vẫn chạy và `curl` vẫn trả lời.

#### Bước 7. Tìm ba lỗi

File dưới đây có **ba lỗi**. Apply, rồi dùng `get`, `describe`, `endpointslices` để tìm từng lỗi. Đừng đọc lời giải trước.

```bash
cat > loi.yaml <<'YAML'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-loi
spec:
  replicas: 1
  selector:
    matchLabels:
      app: shop-loi
  template:
    metadata:
      labels:
        app: shop-loi
    spec:
      containers:
        - name: api
          image: shop-api:1.0
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /healthz
              port: http
---
apiVersion: v1
kind: Service
metadata:
  name: shop-loi
spec:
  selector:
    app: shoploi
  ports:
    - port: 80
      targetPort: http
YAML
kubectl apply -f loi.yaml
sleep 20
kubectl get pods -l app=shop-loi
kubectl get endpointslices
```

Sửa tới khi lệnh sau trả về `"status": "ok"`:

```bash
kubectl run thu --rm -i --restart=Never --image=busybox:1.38 -- \
  wget -qO- http://shop-loi/health
```

<details>
<summary>Lời giải ba lỗi</summary>

1. `image: shop-api:1.0` không tồn tại, Pod ở `ErrImagePull`. Sửa thành `shop-api:1.0.0`.
2. Readiness trỏ `/healthz`, app trả 404, Pod `Running` nhưng `0/1`. Sửa thành `/health`.
3. Service chọn `app: shoploi`, lệch nhãn `shop-loi`, nên EndpointSlice rỗng và gọi bị `Connection refused`.

</details>

```bash
kubectl delete -f loi.yaml
```

### Tự kiểm tra Lab 2

- [ ] Nói được vì sao thêm `preStop` thì hết request lỗi.
- [ ] Phân biệt được `ErrImagePull`, `Running 0/1` và EndpointSlice rỗng.
- [ ] `kubectl get rs` cho thấy các ReplicaSet cũ ở mức 0 Pod.

## Lab 3. Service, Gateway API và NetworkPolicy

**Mục tiêu:** gọi dịch vụ theo tên, mở một cửa vào HTTP chia traffic 90/10, và chặn đúng đường cần chặn.

### Chuẩn bị

- [ ] Lab 2 đã xong, `shop-api` có 3 Pod Ready trong namespace `shop`.
- [ ] Máy còn trống khoảng 1 GB RAM và kéo được image từ Docker Hub.

### Các bước

#### Bước 1. DNS trong cluster

```bash
kubectl run tam --image=busybox:1.38 -- sleep 3600
kubectl wait --for=condition=Ready pod/tam
kubectl exec tam -- cat /etc/resolv.conf
kubectl exec tam -- nslookup shop-api.shop.svc.cluster.local
kubectl exec tam -- wget -qO- http://shop-api/health
kubectl create namespace khac
kubectl run tam -n khac --image=busybox:1.38 -- sleep 3600
kubectl wait -n khac --for=condition=Ready pod/tam
kubectl exec -n khac tam -- wget -qO- -T 3 http://shop-api/health
kubectl exec -n khac tam -- wget -qO- -T 3 http://shop-api.shop/health
kubectl delete namespace khac
```

Từ namespace `khac`, lệnh đầu báo `bad address 'shop-api'`, lệnh sau trả lời bình thường.

#### Bước 2. Cài Envoy Gateway

```bash
URL=https://github.com/envoyproxy/gateway/releases/download/v1.10.1
kubectl apply --server-side -f $URL/install.yaml
kubectl wait --timeout=5m -n envoy-gateway-system \
  deployment/envoy-gateway --for=condition=Available
```

File này cài cả CRD của Gateway API (bản 1.6.1) lẫn controller.

#### Bước 3. Bản thứ hai, Gateway và HTTPRoute

```bash
cat > v2.yaml <<'YAML'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api-v2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: shop-api-v2
  template:
    metadata:
      labels:
        app: shop-api-v2
    spec:
      containers:
        - name: api
          image: shop-api:1.1.0
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: http
---
apiVersion: v1
kind: Service
metadata:
  name: shop-api-v2
spec:
  selector:
    app: shop-api-v2
  ports:
    - port: 80
      targetPort: http
YAML
cat > gateway.yaml <<'YAML'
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
YAML
cat > route.yaml <<'YAML'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop-api
spec:
  parentRefs:
    - name: shop-gw
  hostnames:
    - shop.example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: shop-api
          port: 80
          weight: 90
        - name: shop-api-v2
          port: 80
          weight: 10
YAML
kubectl apply -f v2.yaml -f gateway.yaml -f route.yaml
kubectl rollout status deployment/shop-api-v2
sleep 60
kubectl get gateway,httproute
kubectl get svc -n envoy-gateway-system
```

Cột `PROGRAMMED` của Gateway là `False` và Service của Envoy ở `<pending>`: kind không có ai cấp địa chỉ load balancer. Traffic vẫn đi được qua port-forward ở bước sau.

#### Bước 4. Đo tỷ lệ chia traffic

```bash
SVC=$(kubectl get svc -n envoy-gateway-system -o name \
  -l gateway.envoyproxy.io/owning-gateway-name=shop-gw)
kubectl -n envoy-gateway-system port-forward $SVC 8888:80 >/dev/null &
sleep 3
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8888/health
for i in $(seq 200); do
  curl -s -H "Host: shop.example.com" http://localhost:8888/health
done | grep -o '"version": "[0-9.]*"' | sort | uniq -c
```

Lệnh đầu in `404` vì không route nào khớp host `localhost`. Vòng lặp cho kết quả gần 180 và 20.

#### Bước 5. Làm hỏng một backend

```bash
sed 's/name: shop-api-v2$/name: shop-api-v9/' route.yaml | kubectl apply -f -
sleep 3
kubectl describe httproute shop-api | grep -B2 -A3 BackendNotFound
for i in $(seq 100); do
  curl -s -o /dev/null -w '%{http_code}\n' \
    -H "Host: shop.example.com" http://localhost:8888/health
done | sort | uniq -c
kubectl apply -f route.yaml
kill %1
```

Phần lớn là `200`, một phần nhỏ (khoảng một phần mười) là `500`.

#### Bước 6. Chỉ cho frontend gọi shop-api

```bash
cat > netpol.yaml <<'YAML'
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
YAML
kubectl run web --image=busybox:1.38 -l role=frontend -- sleep 3600
kubectl wait --for=condition=Ready pod/web
kubectl apply -f netpol.yaml
sleep 5
kubectl exec web -- wget -qO- -T 3 http://shop-api/health
kubectl exec tam -- wget -qO- -T 3 http://shop-api/health
curl -s -m 3 http://localhost:30080/health || echo "NodePort cung bi chan"
```

Chỉ Pod `web` nhận được trả lời. Pod `tam` báo `download timed out`. NodePort cũng bị chặn.

#### Bước 7. Chặn chiều ra của frontend

```bash
cat > egress.yaml <<'YAML'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-egress
spec:
  podSelector:
    matchLabels:
      role: frontend
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: shop-api
      ports:
        - protocol: TCP
          port: 8080
YAML
kubectl apply -f egress.yaml
sleep 5
kubectl exec web -- wget -qO- -T 3 http://shop-api/health
```

Lệnh báo `bad address 'shop-api'`: policy chặn cả DNS. Thêm đường ra CoreDNS:

```bash
cat >> egress.yaml <<'YAML'
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
YAML
kubectl apply -f egress.yaml
sleep 5
kubectl exec web -- wget -qO- -T 3 http://shop-api/health
```

### Tự kiểm tra Lab 3

- [ ] Giải thích được vì sao từ namespace khác phải gọi `shop-api.shop`.
- [ ] Biết xem điều kiện nào của HTTPRoute khi một phần request bị 500.
- [ ] Nói được vì sao chặn egress mà quên port 53 thì hỏng.

### Dọn dẹp

```bash
kind delete cluster --name shop
```

Lệnh này xóa cả ba node và mọi thứ trong cluster. Image `shop-api` trên máy vẫn còn.

## Nếu bị vướng

| Bạn thấy | Nguyên nhân hay gặp | Cách xử lý |
|---|---|---|
| `kind create cluster` dừng ở "Joining worker nodes", log có `too many open files` | Giới hạn inotify của máy thấp | `sudo sysctl fs.inotify.max_user_instances=512` rồi tạo lại |
| `port is already allocated` khi tạo cluster | Port 30080 đang bị dùng | Đổi `hostPort`, hoặc tắt thứ đang chiếm port |
| Pod `ErrImagePull` với `shop-api` | Chưa `kind load`, hoặc sai tag | Chạy lại lệnh load ở Lab 2, bước 1 |
| `The connection to the server localhost:8080 was refused` | kubectl không tìm thấy kubeconfig | `kind export kubeconfig --name shop` |
| `curl localhost:30080` không trả gì ngay sau apply | Luật mạng chưa cập nhật kịp | Đợi vài giây rồi gọi lại |
| `port-forward` báo `unable to listen` | Port 8888 còn bị lệnh cũ giữ | `kill %1` hoặc đổi port |
| NetworkPolicy không chặn gì | Cluster dùng CNI không hỗ trợ policy | Với kind, dùng bản 0.33 như bài |

## Quiz

Chọn một đáp án cho mỗi câu, rồi mở phần giải thích.

### Câu 1

Bạn chạy `kubectl create deployment web --image=nginx`. Pod nằm ở `Pending` mãi và `describe` không có sự kiện nào. Nghi ngờ đầu tiên là gì?

- **A.** Node không kéo được image nginx
- **B.** kube-scheduler không chạy, không ai xếp chỗ
- **C.** Pod thiếu readiness probe nên chưa được chạy
- **D.** Service chưa được tạo cho Deployment này

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Không có sự kiện nào nghĩa là chưa ai đụng tới Pod. Thiếu tài nguyên thì có `FailedScheduling`, kéo image lỗi thì Pod đã có node. ([Bài 03 trang 9](../slides/03-kubernetes-architecture.pdf))

</details>

### Câu 2

Cluster tự dựng có 4 thành viên etcd. Hai thành viên mất liên lạc. Chuyện gì xảy ra?

- **A.** Vẫn ghi bình thường vì còn một nửa
- **B.** Hai thành viên còn lại tự bầu ra số phiếu mới
- **C.** Không ghi được vì còn 2/4, chưa quá bán
- **D.** Dữ liệu tự chuyển sang các worker node

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** 4 thành viên cần 3 phiếu. Còn 2 thì không đủ, nên 4 không chịu lỗi tốt hơn 3. ([Bài 03 trang 11](../slides/03-kubernetes-architecture.pdf))

</details>

### Câu 3

Một đồng nghiệp muốn xóa namespace thử nghiệm. Trước khi gõ lệnh, việc nào tránh được sự cố lớn nhất?

- **A.** Xem `kubectl config current-context`
- **B.** Chạy `kubectl get nodes` để chắc cluster còn sống
- **C.** Tắt CoreDNS để không ai gọi vào
- **D.** Thêm `--grace-period=0` cho nhanh

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Cùng một lệnh chạy nhầm context sẽ xóa namespace trùng tên ở production. ([Bài 03 trang 15](../slides/03-kubernetes-architecture.pdf))

</details>

### Câu 4

Bạn tắt hẳn mọi node control plane trong 10 phút. Ứng dụng đang chạy trên worker thế nào?

- **A.** Dừng ngay vì kubelet mất kết nối
- **B.** Bị kubelet xóa sau 30 giây
- **C.** Chuyển sang chạy trên node control plane khác
- **D.** Vẫn chạy, nhưng không deploy hay thay Pod được

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Pod và luật mạng đã có trên node vẫn hoạt động. Chỉ các thay đổi mới là không làm được. ([Bài 03 trang 13](../slides/03-kubernetes-architecture.pdf))

</details>

### Câu 5

Sau khi `kubeadm init` và join hai worker, cả ba node đều `NotReady`. Việc còn thiếu dễ gặp nhất?

- **A.** Cài metrics-server
- **B.** Cài plugin CNI
- **C.** Tạo namespace cho ứng dụng
- **D.** Mở port 30080 trên worker

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** kubeadm không cài mạng Pod. Chưa có CNI thì kubelet báo `cni plugin not initialized`. ([Bài 03 trang 27](../slides/03-kubernetes-architecture.pdf))

</details>

### Câu 6

Pod báo `CrashLoopBackOff`. Lệnh nào cho biết vì sao lần chạy trước chết?

- **A.** `kubectl logs TÊN --previous`
- **B.** `kubectl get events -n kube-system`
- **C.** `kubectl exec -it TÊN -- sh`
- **D.** `kubectl rollout history`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Container hiện tại đang chờ nên chưa có log mới, và không exec vào container đã thoát được. ([Bài 04 trang 6](../slides/04-kubernetes-workloads.pdf))

</details>

### Câu 7

Database bị chậm 2 phút. Toàn bộ Pod API bị khởi động lại liên tục, sự cố lan rộng. Cấu hình nào gây ra?

- **A.** readinessProbe có kiểm tra database
- **B.** requests CPU đặt quá thấp
- **C.** livenessProbe có kiểm tra database
- **D.** maxUnavailable bằng 0

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Liveness hỏng thì kubelet giết container. Readiness chỉ rút Pod khỏi Service, rồi tự vào lại khi database khỏe. ([Bài 04 trang 7](../slides/04-kubernetes-workloads.pdf))

</details>

### Câu 8

Rolling update của bạn đã có readiness probe, nhưng mỗi lần deploy vẫn có vài request lỗi. Nên thêm gì?

- **A.** Tăng `replicas` lên gấp đôi trước khi deploy
- **B.** Đổi sang `type: Recreate`
- **C.** Bỏ livenessProbe trong lúc deploy
- **D.** Thêm `preStop` chờ vài giây

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Rút Pod khỏi Service và gửi SIGTERM diễn ra song song. Chờ vài giây cho luật mạng cập nhật xong rồi mới tắt. ([Bài 04 trang 15](../slides/04-kubernetes-workloads.pdf))

</details>

### Câu 9

Bạn deploy tag sai. Pod mới ở `ImagePullBackOff`, ba Pod cũ vẫn chạy với `maxUnavailable: 0`. Nên làm gì trước?

- **A.** Xóa cả Deployment rồi apply lại
- **B.** `kubectl rollout undo`, rồi sửa file trong Git
- **C.** Xóa từng Pod cũ để Pod mới có chỗ chạy
- **D.** Đợi, vì Kubernetes sẽ tự quay lui sau vài phút

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Deployment không tự quay lui. Undo đưa về bản trước, còn file trong Git phải sửa để lần apply sau không lặp lại lỗi. ([Bài 04 trang 14](../slides/04-kubernetes-workloads.pdf))

</details>

### Câu 10

Node có 2 CPU, các Pod đã khai requests 1750m nhưng thực dùng chỉ 10%. Pod mới requests 500m sẽ thế nào?

- **A.** Vào được vì CPU còn rảnh 90%
- **B.** Vào được nhưng chạy chậm vì bị hãm
- **C.** Ở lại Pending vì tổng requests vượt sức node
- **D.** Đẩy một Pod cũ ra để lấy chỗ

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Scheduler cộng requests, không nhìn mức dùng thật. Không tính priority thì không Pod nào bị đẩy ra. ([Bài 04 trang 18](../slides/04-kubernetes-workloads.pdf))

</details>

### Câu 11

Từ Pod ở namespace `web`, gọi `http://shop-api` báo `bad address`. Service nằm ở namespace `shop`. Sửa thế nào?

- **A.** Gọi `http://shop-api.shop`
- **B.** Đổi Service sang `NodePort`
- **C.** Restart CoreDNS
- **D.** Gọi thẳng IP của Pod

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Tên ngắn được ghép search domain của namespace hiện tại, nên phải thêm tên namespace của Service. ([Bài 05 trang 10](../slides/05-kubernetes-networking.pdf))

</details>

### Câu 12

Gọi Service báo `Connection refused`, ba Pod đều `1/1`. `get endpointslices` cho thấy danh sách rỗng. Nguyên nhân?

- **A.** targetPort sai
- **B.** kube-proxy chạy chế độ nftables
- **C.** NetworkPolicy đang chặn
- **D.** selector không khớp label của Pod

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Pod Ready mà không vào danh sách nghĩa là Service không chọn chúng. targetPort sai thì danh sách vẫn có IP. ([Bài 05 trang 8](../slides/05-kubernetes-networking.pdf))

</details>

### Câu 13

Bạn tạo một Ingress đúng cú pháp trên cluster mới. Cột `ADDRESS` trống mãi và không có sự kiện. Vì sao?

- **A.** Phải đổi Service sang LoadBalancer
- **B.** Chưa cài Ingress controller nào
- **C.** Thiếu chứng chỉ TLS
- **D.** API Ingress đã bị gỡ khỏi Kubernetes

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Ingress chỉ là dữ liệu trong etcd cho tới khi có controller đọc nó. API Ingress vẫn còn, chỉ đóng băng tính năng. ([Bài 05 trang 16](../slides/05-kubernetes-networking.pdf))

</details>

### Câu 14

HTTPRoute chia 90/10. Khoảng một trong mười request nhận 500, còn lại 200. Xem gì đầu tiên?

- **A.** Điều kiện `Programmed` của Gateway
- **B.** Log của CoreDNS
- **C.** Điều kiện `ResolvedRefs` của route
- **D.** Số CPU của node chạy Envoy

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Một backend trong nhóm chia weight không tồn tại hoặc không được phép thì đúng phần traffic của nó nhận 500. ([Bài 05 trang 22](../slides/05-kubernetes-networking.pdf))

</details>

### Câu 15

Bạn thêm policy chỉ cho Pod `web` gọi ra `shop-api:8080`. Sau đó `web` gọi theo tên thì `bad address`. Cần thêm gì?

- **A.** Cho phép ingress vào Pod web từ shop-api
- **B.** Đổi port trong policy thành 80
- **C.** Gắn thêm nhãn `app: shop-api` cho web
- **D.** Cho egress UDP và TCP 53 tới CoreDNS

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Chặn egress là chặn luôn câu hỏi DNS. Policy đánh giá port của Pod đích, nên port 8080 đã đúng. ([Bài 05 trang 25](../slides/05-kubernetes-networking.pdf))

</details>

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
