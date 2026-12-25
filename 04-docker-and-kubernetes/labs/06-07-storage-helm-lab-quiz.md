# Lab & Quiz: Cấu hình, lưu trữ và Helm, Bài 06 và Bài 07

> Bản in khổ A4: [06-07-storage-helm-lab-quiz.pdf](06-07-storage-helm-lab-quiz.pdf) | Xem lại bài giảng: [Bài 06](../notes/06-kubernetes-config-storage.md), [Bài 07](../notes/07-helm-and-aws-load-balancer.md) | [Mục lục Module 4](../README.md)

Ba lab dùng cluster `shop` và ứng dụng `shop-api` nối tiếp các bài trước. Lab 2 dùng Secret của Lab 1, nên làm theo thứ tự và chưa xóa cluster giữa chừng.

| Phần | Nội dung | Thời gian |
|---|---|---|
| Lab 1 | ConfigMap, Secret: đổi cấu hình và xem cái gì tự cập nhật | 45 phút |
| Lab 2 | PostgreSQL bằng StatefulSet: giữ dữ liệu, sao lưu, khôi phục | 60 phút |
| Lab 3 | Tự viết Helm chart cho shop-api, nâng cấp, quay lui | 75 phút |
| Quiz | 14 câu tình huống, bấm vào từng câu để mở đáp án | 20 phút |

Mọi lệnh gõ trong máy Linux `lab01`, đã cài Docker, kind và kubectl như Lab của Bài 03. Số đo lấy trên máy ảo Ubuntu 26.04 chip ARM, kind 0.33.0, Kubernetes 1.37.0, Helm 4.3.3. **Máy bạn sẽ ra số khác**, tên Pod cũng khác.

Không lab nào cần tài khoản AWS. Phần AWS Load Balancer Controller của Bài 07 cần cluster EKS thật và **chưa được chạy thử** trong tài liệu này; Lab 3 chỉ render chart của nó trên máy bạn.

## Lab 1. ConfigMap và Secret

**Mục tiêu:** đưa cấu hình và mật khẩu ra khỏi image, rồi tự đo xem khi đổi ConfigMap thì biến môi trường và file mount khác nhau thế nào.

### Chuẩn bị

- [ ] Máy `lab01` còn trống ít nhất 3 GB RAM và 8 GB ổ đĩa (`free -m`, `df -h`).
- [ ] `docker ps`, `kind version` và `kubectl version --client` chạy được.

### Các bước

#### Bước 1. Tạo cluster và namespace

Nếu cluster `shop` của lab trước còn chạy, xóa nó bằng `kind delete cluster --name shop` để bắt đầu sạch.

```bash
mkdir -p ~/k8s-lab2 && cd ~/k8s-lab2
cat > kind.yaml <<'YAML'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
YAML
kind create cluster --name shop --config kind.yaml
kubectl create namespace shop
kubectl config set-context --current --namespace=shop
```

#### Bước 2. Viết ứng dụng đọc cấu hình

Ứng dụng đọc hai biến môi trường và một file. Mã nguồn được đưa vào cluster bằng ConfigMap để khỏi build image; cách này chỉ dành cho lab.

```bash
cat > app.py <<'PY'
import json
import os
import signal
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer


def banner():
    try:
        with open("/etc/shop/banner.txt") as f:
            return f.read().strip()
    except OSError:
        return None


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            self.reply(200, {"status": "ok"})
        elif self.path == "/products":
            self.reply(200, [{"id": 1, "name": "ao thun", "price": 99000}])
        elif self.path == "/config":
            self.reply(200, {"shop_name": os.environ.get("SHOP_NAME"),
                             "db_password_set": "DB_PASSWORD" in os.environ,
                             "banner": banner()})
        else:
            self.reply(404, {"error": "not found"})

    def reply(self, code, body):
        data = (json.dumps(body) + "\n").encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)


# Python chạy làm PID 1 nên phải tự bắt SIGTERM, không thì Pod tắt mất 30 giây
signal.signal(signal.SIGTERM, lambda *_: sys.exit(0))
ThreadingHTTPServer(("0.0.0.0", 8080), Handler).serve_forever()
PY
```

#### Bước 3. Tạo ConfigMap, Secret và Deployment

```bash
kubectl create configmap shop-code --from-file=app.py
kubectl create secret generic shop-db \
  --from-literal=POSTGRES_PASSWORD='lab-mat-khau-1'
cat > config.yaml <<'YAML'
apiVersion: v1
kind: ConfigMap
metadata:
  name: shop-config
data:
  SHOP_NAME: Cua hang An
  banner.txt: Giam gia 10 phan tram
YAML
cat > deploy.yaml <<'YAML'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
spec:
  replicas: 1
  selector:
    matchLabels: {app: shop-api}
  template:
    metadata:
      labels: {app: shop-api}
    spec:
      containers:
        - name: api
          image: python:3.14-alpine
          command: ["python", "/app/app.py"]
          ports:
            - {name: http, containerPort: 8080}
          env:
            - name: SHOP_NAME
              valueFrom:
                configMapKeyRef: {name: shop-config, key: SHOP_NAME}
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef: {name: shop-db, key: POSTGRES_PASSWORD}
          readinessProbe:
            httpGet: {path: /health, port: http}
          resources:
            requests: {cpu: 50m, memory: 64Mi}
            limits: {memory: 128Mi}
          volumeMounts:
            - {name: code, mountPath: /app}
            - {name: config, mountPath: /etc/shop}
      volumes:
        - name: code
          configMap: {name: shop-code}
        - name: config
          configMap:
            name: shop-config
            items:
              - {key: banner.txt, path: banner.txt}
YAML
kubectl apply -f config.yaml -f deploy.yaml
kubectl rollout status deployment/shop-api --timeout=300s
kubectl exec deploy/shop-api -- wget -qO- http://127.0.0.1:8080/config
```

Lần đầu node phải kéo image Python nên có thể mất vài phút. Kết quả mong đợi:

```text
{"shop_name": "Cua hang An", "db_password_set": true, "banner": "Giam gia 10 phan tram"}
```

#### Bước 4. Đổi ConfigMap và xem cái gì đổi theo

```bash
sed -i 's/Cua hang An/Cua hang Binh/; s/10 phan tram/30 phan tram/' config.yaml
kubectl apply -f config.yaml
date +%T
kubectl exec deploy/shop-api -- wget -qO- http://127.0.0.1:8080/config
```

Gọi lại lệnh cuối sau mỗi 15 giây. `banner` (file mount) đổi sau một lúc, thường trong khoảng 1 phút rưỡi trở lại. `shop_name` (biến môi trường) **không bao giờ đổi** trong Pod đang chạy. Muốn biến môi trường đổi thì phải tạo Pod mới:

```bash
kubectl rollout restart deployment/shop-api
kubectl rollout status deployment/shop-api
kubectl exec deploy/shop-api -- wget -qO- http://127.0.0.1:8080/config
```

#### Bước 5. Secret không phải là mã hóa

```bash
kubectl get secret shop-db -o jsonpath='{.data.POSTGRES_PASSWORD}'; echo
kubectl get secret shop-db -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d; echo
kubectl -n kube-system exec etcd-shop-control-plane -- etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/shop/shop-db | strings | grep lab-mat
```

Lệnh cuối in ra mật khẩu dạng đọc được: cluster kind không bật mã hóa dữ liệu trong etcd. Ai đọc được etcd hoặc có quyền `get secrets` là đọc được mật khẩu.

#### Bước 6. Trỏ sai khóa để nhận mặt lỗi

```bash
kubectl patch deployment shop-api --type=json -p='[{"op":"replace",
"path":"/spec/template/spec/containers/0/env/1/valueFrom/secretKeyRef/key",
"value":"MAT_KHAU"}]'
sleep 20
kubectl get pods
kubectl describe pod -l app=shop-api | grep -i "couldn't find"
kubectl rollout undo deployment/shop-api
```

Pod mới nằm ở `CreateContainerConfigError`, Pod cũ vẫn chạy. Sự kiện nói rõ khóa nào không có trong Secret nào.

### Tự kiểm tra Lab 1

- [ ] Giải thích được vì sao `banner` tự đổi còn `shop_name` thì không.
- [ ] Đọc được mật khẩu từ Secret bằng hai cách và hiểu vì sao đó là rủi ro.
- [ ] Nhận ra `CreateContainerConfigError` là lỗi thiếu ConfigMap, Secret hoặc khóa.

## Lab 2. PostgreSQL bằng StatefulSet

**Mục tiêu:** chạy database có ổ đĩa riêng, chứng minh dữ liệu sống qua việc xóa Pod và xóa StatefulSet, rồi sao lưu, xóa sạch và khôi phục.

### Chuẩn bị

- [ ] Lab 1 đã xong, namespace hiện tại là `shop`, Secret `shop-db` còn đó.
- [ ] `kubectl get storageclass` có dòng `standard (default)`.

### Các bước

#### Bước 1. Tạo Headless Service và StatefulSet

Image `postgres:18` đặt dữ liệu trong thư mục con theo phiên bản, nên ổ đĩa phải mount vào `/var/lib/postgresql`, không phải `/var/lib/postgresql/data` như nhiều hướng dẫn cũ.

```bash
cat > db.yaml <<'YAML'
apiVersion: v1
kind: Service
metadata:
  name: shop-db
spec:
  clusterIP: None
  selector: {app: shop-db}
  ports:
    - {name: pg, port: 5432}
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: shop-db
spec:
  serviceName: shop-db
  replicas: 1
  selector:
    matchLabels: {app: shop-db}
  template:
    metadata:
      labels: {app: shop-db}
    spec:
      containers:
        - name: postgres
          image: postgres:18-alpine
          ports:
            - {name: pg, containerPort: 5432}
          env:
            - {name: POSTGRES_USER, value: shop}
            - {name: POSTGRES_DB, value: shop}
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: {name: shop-db, key: POSTGRES_PASSWORD}
          readinessProbe:
            exec:
              command: ["pg_isready", "-h", "127.0.0.1", "-U", "shop"]
            periodSeconds: 5
          resources:
            requests: {cpu: 100m, memory: 128Mi}
            limits: {memory: 256Mi}
          volumeMounts:
            - {name: data, mountPath: /var/lib/postgresql}
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests: {storage: 1Gi}
YAML
kubectl apply -f db.yaml
kubectl rollout status statefulset/shop-db --timeout=600s
kubectl get pod,pvc,pv
```

Phải thấy Pod `shop-db-0`, PVC `data-shop-db-0` trạng thái `Bound` và một PV tên `pvc-...` được tạo tự động.

#### Bước 2. Ghi dữ liệu rồi xóa Pod

```bash
kubectl exec shop-db-0 -- psql -U shop -d shop -c \
  "create table orders(id serial primary key, item text);
   insert into orders(item) values ('ao thun'), ('quan jean');"
kubectl delete pod shop-db-0
kubectl rollout status statefulset/shop-db
kubectl exec shop-db-0 -- psql -U shop -d shop -c "select * from orders;"
```

Pod mới vẫn tên `shop-db-0` và vẫn còn hai dòng.

#### Bước 3. Xóa luôn StatefulSet

```bash
kubectl delete statefulset shop-db
kubectl get pod,pvc
kubectl apply -f db.yaml
kubectl rollout status statefulset/shop-db
kubectl exec shop-db-0 -- psql -U shop -d shop -c "select count(*) from orders;"
```

PVC vẫn còn sau khi StatefulSet biến mất, nên bản tạo lại nhận đúng ổ cũ.

#### Bước 4. Sao lưu ra ngoài cluster

```bash
kubectl exec shop-db-0 -- pg_dump -U shop -Fc shop > shop.dump
ls -l shop.dump
```

File nằm trên `lab01`, không phụ thuộc vào PV nào. Đó mới là bản sao lưu.

#### Bước 5. Mất ổ đĩa, rồi khôi phục

```bash
kubectl delete statefulset shop-db
kubectl delete pvc data-shop-db-0
sleep 15
kubectl get pv
kubectl apply -f db.yaml
kubectl rollout status statefulset/shop-db
kubectl exec shop-db-0 -- psql -U shop -d shop -c "\dt"
kubectl exec -i shop-db-0 -- pg_restore -U shop -d shop < shop.dump
kubectl exec shop-db-0 -- psql -U shop -d shop -c "select * from orders;"
```

Sau khi xóa PVC, PV cũng bị xóa vì `reclaimPolicy` là `Delete`. Lệnh `\dt` báo không có bảng nào, rồi `pg_restore` đưa hai dòng trở lại.

#### Bước 6. Gọi database theo tên

```bash
kubectl exec deploy/shop-api -- nslookup shop-db-0.shop-db.shop.svc.cluster.local
```

Phải ra IP của đúng Pod `shop-db-0`. Đây là tên mà ứng dụng dùng khi cần gọi một thành viên cụ thể.

### Tự kiểm tra Lab 2

- [ ] Nói được xóa Pod, xóa StatefulSet, xóa PVC khác nhau ở dữ liệu thế nào.
- [ ] Giải thích được vì sao PV còn đó không được coi là đã sao lưu.
- [ ] Biết vì sao đổi Secret `shop-db` sau lần chạy đầu không đổi mật khẩu trong database.

## Lab 3. Helm chart cho shop-api

**Mục tiêu:** tự viết một chart nhỏ, cài vào hai namespace với cấu hình khác nhau, làm hỏng một lần nâng cấp, quay lui, và thấy điều gì xảy ra khi sửa tay.

### Chuẩn bị

- [ ] Cluster `shop` đang chạy, đang đứng ở `~/k8s-lab2` và còn file `app.py`.
- [ ] Máy ra được Internet để tải Helm.

### Các bước

#### Bước 1. Cài Helm

```bash
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
curl -sSLo helm.tgz https://get.helm.sh/helm-v4.3.3-linux-$ARCH.tar.gz
tar xzf helm.tgz
sudo install -m 0755 linux-$ARCH/helm /usr/local/bin/helm
helm version --short
```

#### Bước 2. Viết chart

```bash
mkdir -p shop-chart/templates shop-chart/files
cp app.py shop-chart/files/
cat > shop-chart/Chart.yaml <<'YAML'
apiVersion: v2
name: shop-api
description: API ban hang dung trong lab
type: application
version: 0.1.0
appVersion: "3.14-alpine"
YAML
cat > shop-chart/values.yaml <<'YAML'
replicaCount: 1
image:
  repository: python
  tag: ""
shopName: Cua hang An
banner: Giam gia 10 phan tram
resources:
  requests: {cpu: 50m, memory: 64Mi}
  limits: {memory: 128Mi}
YAML
cat > shop-chart/templates/_helpers.tpl <<'TPL'
{{- define "shop-api.labels" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
TPL
cat > shop-chart/templates/configmap.yaml <<'YAML'
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-config
  labels:
    {{- include "shop-api.labels" . | nindent 4 }}
data:
  banner.txt: {{ .Values.banner | quote }}
  app.py: |-
    {{- .Files.Get "files/app.py" | nindent 4 }}
YAML
cat > shop-chart/templates/deployment.yaml <<'YAML'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
  labels:
    {{- include "shop-api.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "shop-api.labels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "shop-api.labels" . | nindent 8 }}
      annotations:
        checksum/config: {{ include (print $.Template.BasePath
          "/configmap.yaml") . | sha256sum }}
    spec:
      containers:
        - name: api
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          command: ["python", "/etc/shop/app.py"]
          ports:
            - {name: http, containerPort: 8080}
          env:
            - name: SHOP_NAME
              value: {{ required "shopName la bat buoc" .Values.shopName | quote }}
          readinessProbe:
            httpGet: {path: /health, port: http}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          volumeMounts:
            - {name: config, mountPath: /etc/shop}
      volumes:
        - name: config
          configMap:
            name: {{ .Release.Name }}-config
YAML
cat > shop-chart/templates/service.yaml <<'YAML'
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}
  labels:
    {{- include "shop-api.labels" . | nindent 4 }}
spec:
  selector:
    {{- include "shop-api.labels" . | nindent 4 }}
  ports:
    - {name: http, port: 80, targetPort: http}
YAML
```

#### Bước 3. Kiểm tra trước khi cài

```bash
helm lint shop-chart
helm template web shop-chart | less
helm template web shop-chart --set shopName=
helm install web shop-chart -n shop-dev --create-namespace --dry-run=server
```

Thoát `less` bằng phím `q`. Lệnh `--set shopName=` phải dừng với thông báo `shopName la bat buoc`. `--dry-run=server` nhờ API server kiểm tra nhưng không tạo gì.

#### Bước 4. Cài hai môi trường từ một chart

```bash
cat > values-prod.yaml <<'YAML'
replicaCount: 3
shopName: Cua hang An (prod)
YAML
helm install web shop-chart -n shop-dev --create-namespace \
  --wait --timeout 5m
helm install web shop-chart -n shop-prod --create-namespace \
  -f values-prod.yaml --wait --timeout 5m
helm list -A
kubectl get deploy -n shop-dev
kubectl get deploy -n shop-prod
kubectl exec -n shop-prod deploy/web -- wget -qO- http://web/config
```

`shop-dev` có 1 Pod, `shop-prod` có 3 Pod, và lệnh cuối trả về `Cua hang An (prod)`.

#### Bước 5. Nâng cấp

```bash
helm upgrade web shop-chart -n shop-prod -f values-prod.yaml \
  --set banner="Freeship" --wait --timeout 5m
helm history web -n shop-prod
helm get values web -n shop-prod
kubectl exec -n shop-prod deploy/web -- wget -qO- http://web/config
```

Nhờ annotation `checksum/config`, đổi `banner` làm Deployment thay Pod. Lịch sử có revision 2.

#### Bước 6. Làm hỏng rồi để Helm tự quay lui

```bash
helm upgrade web shop-chart -n shop-prod -f values-prod.yaml \
  --set image.tag=khong-co --rollback-on-failure --timeout 90s
helm history web -n shop-prod
kubectl get pods -n shop-prod
```

Lệnh đầu **kết thúc với lỗi** sau khoảng 90 giây. Lịch sử có một revision `failed` và một revision mới ghi `Rollback to 2`; ba Pod cũ vẫn chạy.

#### Bước 7. Quay lui bằng tay

```bash
helm rollback web 1 -n shop-prod --wait --timeout 5m
helm history web -n shop-prod
kubectl exec -n shop-prod deploy/web -- wget -qO- http://web/config
kubectl get secret -n shop-prod -l owner=helm
```

Banner trở về `Giam gia 10 phan tram`. Mỗi revision được Helm lưu thành một Secret trong chính namespace đó.

#### Bước 8. Sửa tay rồi nâng cấp

```bash
kubectl scale deploy/web -n shop-dev --replicas=2
helm upgrade web shop-chart -n shop-dev
```

Lệnh thứ hai thất bại với `conflict with "kubectl" ... .spec.replicas`: Helm 4 dùng server-side apply, và trường này giờ có chủ khác. Cách đúng là đưa thay đổi vào values. Khi chắc chắn muốn chart thắng:

```bash
helm upgrade web shop-chart -n shop-dev --force-conflicts
kubectl get deploy web -n shop-dev
```

Deployment trở về 1 replica như trong values.

#### Bước 9. Đọc trước một chart của người khác

Không cần AWS: chỉ tải chart AWS Load Balancer Controller và render ra màn hình.

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
helm show values eks/aws-load-balancer-controller --version 3.8.0 | less
helm template aws-load-balancer-controller eks/aws-load-balancer-controller \
  --version 3.8.0 -n kube-system --include-crds \
  --set clusterName=shop-eks > alb.yaml
grep '^kind:' alb.yaml | sort | uniq -c
grep 'image:' alb.yaml
```

Trả lời được: chart tạo những loại đối tượng nào, image lấy từ đâu, có quyền gì trên toàn cluster (`ClusterRole`).

### Tự kiểm tra Lab 3

- [ ] Giải thích được `checksum/config` để làm gì.
- [ ] Đọc được `helm history` và biết revision nào đang chạy.
- [ ] Nói được vì sao phải đọc `helm template` trước khi cài chart lạ.

## Dọn dẹp

```bash
helm uninstall web -n shop-dev
helm uninstall web -n shop-prod
kind delete cluster --name shop
```

## Nếu bị vướng

| Bạn thấy | Nguyên nhân hay gặp | Cách xử lý |
|---|---|---|
| Tạo cluster lỗi, log có `too many open files` | Giới hạn inotify thấp | `sudo sysctl fs.inotify.max_user_instances=512` |
| `CreateContainerConfigError` | Thiếu ConfigMap, Secret hoặc khóa | `kubectl describe pod` rồi tạo đúng tên |
| PVC ở `Pending`, sự kiện `waiting for first consumer` | Chưa có Pod dùng PVC, không phải lỗi | Tạo Pod hoặc StatefulSet dùng nó |
| `shop-db-0` ở `CrashLoopBackOff`, log nhắc `/var/lib/postgresql/data` | Mount sai đường dẫn của image 18 | Mount vào `/var/lib/postgresql` |
| `password authentication failed` sau khi đổi Secret | Mật khẩu chỉ được đặt lúc khởi tạo thư mục dữ liệu | Đổi bằng `ALTER ROLE` trong database |
| `conflict with "kubectl"` khi `helm upgrade` | Ai đó đã sửa tay đối tượng của release | Đưa vào values; hoặc `--force-conflicts` |
| `cannot reuse a name that is still in use` | Release đã tồn tại | Dùng `helm upgrade --install` |
| `another operation ... is in progress` | Lần nâng cấp trước bị ngắt giữa chừng | `helm history`, rồi `helm rollback` về bản tốt |

## Quiz

Chọn một đáp án cho mỗi câu, rồi mở phần đáp án.

### Câu 1

Bạn sửa một khóa trong ConfigMap đang được nạp bằng `env.valueFrom`, rồi apply. Mười phút sau ứng dụng vẫn dùng giá trị cũ. Nên làm gì?

- **A.** Đợi thêm, kubelet sẽ đồng bộ biến môi trường
- **B.** Chạy `kubectl rollout restart` cho Deployment
- **C.** Xóa ConfigMap rồi tạo lại đúng tên cũ
- **D.** Thêm `immutable: true` vào ConfigMap

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Biến môi trường chỉ được đọc lúc tạo container. Chỉ file mount mới tự đổi. ([Bài 06 trang 6](../slides/06-kubernetes-config-storage.pdf))

</details>

### Câu 2

Trên cluster kind, bạn vừa tạo một PVC. Nó ở `Pending`, sự kiện ghi `waiting for first consumer`. Đây là gì?

- **A.** Lỗi: cluster chưa có StorageClass
- **B.** Lỗi: hết dung lượng trên node
- **C.** Lỗi: accessModes không được hỗ trợ
- **D.** Bình thường: chưa có Pod nào dùng PVC

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** `WaitForFirstConsumer` đợi biết Pod chạy ở đâu rồi mới tạo ổ. ([Bài 06 trang 15](../slides/06-kubernetes-config-storage.pdf))

</details>

### Câu 3

Release đang chạy 3 replica nhờ `-f values-prod.yaml`. Đồng nghiệp chạy `helm upgrade web ./shop-chart --set banner=X`. Sau đó còn 1 Pod. Vì sao?

- **A.** Lần upgrade này không truyền lại file values, giá trị cũ bị bỏ
- **B.** `--set` luôn đưa số replica về 1 trừ khi bạn khai lại nó
- **C.** Helm xóa Deployment rồi tạo lại
- **D.** Cluster hết tài nguyên nên thu nhỏ

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Khi upgrade có `--set` mà không có `-f`, giá trị của lần trước không được giữ, chart dùng lại mặc định. ([Bài 07 trang 21](../slides/07-helm-and-aws-load-balancer.pdf))

</details>

### Câu 4

Một người commit file Secret YAML vào Git, lý do: "giá trị đã mã hóa base64 rồi". Đánh giá đúng?

- **A.** Chấp nhận được nếu repository để private
- **B.** Chấp nhận được nếu cluster bật mã hóa etcd
- **C.** Không được: base64 giải ngược dễ dàng, coi như đã lộ
- **D.** Không được: Git làm hỏng chuỗi base64

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Base64 không có khóa. Mã hóa etcd không che file trong Git. Cần đổi mật khẩu, không chỉ xóa file. ([Bài 06 trang 7](../slides/06-kubernetes-config-storage.pdf))

</details>

### Câu 5

`helm upgrade` báo `conflict with "kubectl" ... .spec.replicas`. Chuyện gì đã xảy ra?

- **A.** Hai release trùng tên đang cùng quản một Deployment trong namespace
- **B.** Ai đó đã đổi replica bằng kubectl, server-side apply giữ quyền sở hữu trường đó
- **C.** Chart version trong Chart.yaml chưa được tăng nên Helm từ chối ghi đè
- **D.** kubeconfig đã hết hạn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Đưa thay đổi vào values, hoặc dùng `--force-conflicts` khi chắc chart phải thắng. ([Bài 07 trang 21](../slides/07-helm-and-aws-load-balancer.pdf))

</details>

### Câu 6

Bạn đặt `replicas: 3` cho StatefulSet dùng image `postgres` thuần để "có HA". Thực tế nhận được gì?

- **A.** Một primary nhận ghi và hai replica tự đồng bộ từ nó
- **B.** Ba Pod cùng ghi chung một ổ
- **C.** Hai Pod dự phòng tự lên khi primary chết
- **D.** Ba database độc lập, không đồng bộ gì với nhau

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** StatefulSet chỉ lo tên, ổ và thứ tự. Replication do database hoặc operator làm. ([Bài 06 trang 23](../slides/06-kubernetes-config-storage.pdf))

</details>

### Câu 7

Chart của bạn đổi nội dung ConfigMap, `helm upgrade` thành công nhưng Pod không được thay. Cách sửa trong chart?

- **A.** Thêm `--force-replace` vào mọi lần upgrade
- **B.** Tăng `appVersion` trong Chart.yaml trước mỗi lần upgrade
- **C.** Đưa mã băm của ConfigMap vào annotation của Pod template
- **D.** Đặt `imagePullPolicy: Always`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Pod template đổi thì Deployment mới rolling update. ([Bài 07 trang 19](../slides/07-helm-and-aws-load-balancer.pdf))

</details>

### Câu 8

Deployment 2 replica dùng chung một PVC loại RWO trên EBS. Pod thứ hai kẹt, sự kiện `Multi-Attach error`. Vì sao?

- **A.** Ổ RWO chỉ gắn vào một node, Pod kia ở node khác
- **B.** RWO nghĩa là chỉ một container được đọc
- **C.** Thiếu `allowVolumeExpansion`
- **D.** PVC phải có annotation cho Pod thứ hai

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** RWO đếm theo node. Cần dùng chung thì chọn hệ file RWX, hoặc mỗi Pod một ổ bằng StatefulSet. ([Bài 06 trang 14](../slides/06-kubernetes-config-storage.pdf))

</details>

### Câu 9

Pipeline chạy `helm upgrade` và báo thành công, nhưng Pod mới đang `ImagePullBackOff`. Muốn lần sau pipeline đỏ và tự quay về bản cũ, thêm gì?

- **A.** `--history-max 0`
- **B.** `--dry-run=server`
- **C.** `--create-namespace`
- **D.** `--rollback-on-failure --timeout 5m`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Không có cờ đợi thì Helm trả về ngay khi API nhận manifest. ([Bài 07 trang 18](../slides/07-helm-and-aws-load-balancer.pdf))

</details>

### Câu 10

Bạn chạy `kubectl delete statefulset shop-db` rồi apply lại đúng file cũ. Dữ liệu thế nào?

- **A.** Mất hết, vì StatefulSet xóa Pod thì xóa luôn ổ của Pod
- **B.** Còn, vì PVC được giữ lại và Pod cùng tên gắn lại
- **C.** Còn, nhưng phải tạo lại PV bằng tay
- **D.** Mất nếu StorageClass có `reclaimPolicy: Delete`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Mặc định PVC của volumeClaimTemplates không bị xóa theo. `Delete` chỉ tác dụng khi PVC bị xóa. ([Bài 06 trang 19](../slides/06-kubernetes-config-storage.pdf))

</details>

### Câu 11

Trên EKS, bạn tạo Ingress `alb` không ghi gì về scheme. ALB lên nhưng từ Internet không vào được. Nguyên nhân?

- **A.** Thiếu chứng chỉ ACM
- **B.** target-type mặc định là `ip`
- **C.** Mặc định scheme là `internal`
- **D.** Ingress phải đặt trong kube-system

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Muốn ALB công khai phải ghi `scheme: internet-facing`. ([Bài 07 trang 27](../slides/07-helm-and-aws-load-balancer.pdf))

</details>

### Câu 12

Node ở AZ `a` bị xóa hết. Pod database dùng ổ EBS ở AZ `a` nằm `Pending` dù AZ `b` còn chỗ. Cần gì?

- **A.** Thêm node ở AZ `a`
- **B.** Đổi Service sang headless
- **C.** Xóa StatefulSet rồi tạo lại
- **D.** Tăng requests của Pod

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Ổ EBS không rời AZ. Muốn sang AZ khác phải khôi phục từ snapshot hoặc bản sao lưu. ([Bài 06 trang 25](../slides/06-kubernetes-config-storage.pdf))

</details>

### Câu 13

Controller log ghi `couldn't auto-discover subnets` khi bạn tạo Ingress internet-facing. Kiểm gì trước?

- **A.** Phiên bản Helm
- **B.** Tag `kubernetes.io/role/elb` trên subnet public
- **C.** Số replica của controller
- **D.** Lớp StorageClass mặc định

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Controller tìm subnet theo tag; subnet public dùng tag `elb`, private dùng `internal-elb`. ([Bài 07 trang 25](../slides/07-helm-and-aws-load-balancer.pdf))

</details>

### Câu 14

Xong buổi thử, bạn muốn xóa cluster EKS có ALB do controller tạo. Thứ tự nào đúng?

- **A.** Xóa thẳng cluster, AWS sẽ tự dọn mọi ALB đi kèm cluster đó
- **B.** Gỡ controller, rồi xóa Ingress
- **C.** Scale Deployment về 0, rồi xóa cluster
- **D.** Xóa Ingress, đợi ALB biến mất, rồi mới gỡ controller và cluster

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Chỉ controller còn sống mới xóa được ALB nó tạo. Bỏ lại là vẫn tính tiền. ([Bài 07 trang 29](../slides/07-helm-and-aws-load-balancer.pdf))

</details>

Thấy chỗ nào sai hoặc khó hiểu? Hãy mở [issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues).
