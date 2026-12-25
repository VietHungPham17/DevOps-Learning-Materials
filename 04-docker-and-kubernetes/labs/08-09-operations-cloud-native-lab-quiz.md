# Lab & Quiz: Vận hành cluster và hệ sinh thái Cloud Native

> Bản PDF: [08-09-operations-cloud-native-lab-quiz.pdf](08-09-operations-cloud-native-lab-quiz.pdf) | Bài đọc: [Bài 08](../notes/08-kubernetes-cluster-operations.md), [Bài 09](../notes/09-cloud-native-ecosystem.md) | [Mục lục Module 4](../README.md)

| Phần | Nội dung | Thời gian |
|---|---|---|
| Lab 1 | Cấp quyền cho một người và một pipeline bằng RBAC | 45 phút |
| Lab 2 | Sao lưu etcd, xóa nhầm namespace, khôi phục | 40 phút |
| Lab 3 | drain với PodDisruptionBudget, nâng cluster từ 1.37 lên 1.38 | 60 phút |
| Quiz | 14 câu tình huống | 20 phút |

Mọi lệnh gõ trong máy `lab01`, đã cài Docker, user chạy được `docker` không cần sudo, có kind 0.33 và kubectl (cài ở Lab 1 của [Lab & Quiz Bài 03-05](03-05-kubernetes-core-lab-quiz.md)). Kết quả mẫu lấy trên máy ảo Ubuntu 26.04 chip ARM. Máy bạn sẽ ra tên Pod, IP và thời gian khác.

> [!WARNING]
> Các lab cố ý làm hỏng cluster. Chỉ chạy trên cluster kind tạo cho lab này.

## Lab 1. RBAC: mỗi người một quyền

**Mục tiêu:** user `an` xem được và restart được ứng dụng trong namespace `shop`, không xóa Pod và không đọc Secret được. Pipeline có danh tính riêng.

**Chuẩn bị**

- [ ] Còn trống ít nhất 3 GB RAM và 10 GB ổ đĩa.
- [ ] Chưa có cluster kind nào tên `shop`. Nếu còn từ lab trước thì `kind delete cluster --name shop`.
- [ ] Có `openssl` (Ubuntu cài sẵn).

#### Bước 1. Tạo cluster 3 node

```bash
mkdir -p ~/k8s-ops && cd ~/k8s-ops
cat > kind.yaml <<'YAML'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
YAML
kind create cluster --name shop --config kind.yaml
kubectl get nodes
```

Đợi tới khi cả ba node `Ready`, phiên bản `v1.37.0`.

#### Bước 2. Đưa shop-api lên

Ứng dụng là một file Python gắn vào Pod qua ConfigMap, nên không phải build image.

```bash
cat > app.py <<'PY'
import json, os
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

HANG = [{"id": 1, "name": "Ban phim", "price": 450000},
        {"id": 2, "name": "Chuot", "price": 250000}]


class API(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            data = {"status": "ok", "pod": os.uname().nodename}
        elif self.path == "/products":
            data = HANG
        else:
            return self.send_error(404)
        body = json.dumps(data).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(body)


ThreadingHTTPServer(("", 8080), API).serve_forever()
PY
```

```bash
cat > shop.yaml <<'YAML'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
  namespace: shop
spec:
  replicas: 3
  selector:
    matchLabels: {app: shop-api}
  template:
    metadata:
      labels: {app: shop-api}
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: {app: shop-api}
      containers:
        - name: api
          image: python:3.14-alpine
          command: ["python", "-u", "/code/app.py"]
          ports: [{containerPort: 8080}]
          readinessProbe:
            httpGet: {path: /health, port: 8080}
          resources:
            requests: {cpu: 20m, memory: 48Mi}
            limits: {memory: 128Mi}
          volumeMounts:
            - {name: code, mountPath: /code}
      volumes:
        - name: code
          configMap: {name: shop-code}
---
apiVersion: v1
kind: Service
metadata:
  name: shop-api
  namespace: shop
spec:
  selector: {app: shop-api}
  ports: [{port: 8080, targetPort: 8080}]
YAML
kubectl create namespace shop
kubectl create configmap shop-code -n shop --from-file=app.py
kubectl apply -f shop.yaml
kubectl rollout status deploy/shop-api -n shop --timeout=300s
```

Lần đầu các node phải tải image `python:3.14-alpine`, chờ một đến vài phút. Kết thúc bằng `successfully rolled out`.

#### Bước 3. Cấp chứng chỉ cho user an

Kubernetes không lưu user. Bạn tạo khóa, nhờ CA của cluster ký, tên trong `CN` là tên user, `O` là nhóm.

```bash
openssl genrsa -out an.key 2048
openssl req -new -key an.key -out an.csr -subj "/CN=an/O=shop-dev"
cat > csr.yaml <<YAML
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: an
spec:
  request: $(base64 -w0 an.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages: ["client auth"]
YAML
kubectl apply -f csr.yaml
kubectl certificate approve an
kubectl get csr an -o jsonpath='{.status.certificate}' | base64 -d > an.crt
openssl x509 -in an.crt -noout -subject -enddate
```

```text
subject=O=shop-dev, CN=an
notAfter=Dec 26 10:54:39 2026 GMT
```

Ghép thành một kubeconfig riêng cho `an`, bỏ khóa admin ra khỏi file:

```bash
kubectl config view --minify --flatten > an.kubeconfig
kubectl --kubeconfig an.kubeconfig config set-credentials an \
  --client-certificate=an.crt --client-key=an.key --embed-certs=true
kubectl --kubeconfig an.kubeconfig config set-context --current \
  --user=an --namespace=shop
kubectl --kubeconfig an.kubeconfig config unset users.kind-shop
kubectl --kubeconfig an.kubeconfig get pods
```

```text
Error from server (Forbidden): pods is forbidden: User "an" cannot list resource "pods" in API group "" in the namespace "shop"
```

Đã đăng nhập được (không phải 401) nhưng chưa có quyền gì.

#### Bước 4. Viết Role cho nhóm shop-dev

```bash
cat > role.yaml <<'YAML'
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: shop-dev
  namespace: shop
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log", "services", "configmaps", "events"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: shop-dev
  namespace: shop
subjects:
  - kind: Group
    name: shop-dev
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: shop-dev
  apiGroup: rbac.authorization.k8s.io
YAML
kubectl apply -f role.yaml
```

#### Bước 5. Thử đúng quyền và quá quyền

```bash
kubectl --kubeconfig an.kubeconfig get pods
kubectl --kubeconfig an.kubeconfig logs deploy/shop-api --tail=2
kubectl --kubeconfig an.kubeconfig rollout restart deploy/shop-api
```

Ba lệnh trên đều chạy được. Ba lệnh dưới phải bị từ chối:

```bash
kubectl --kubeconfig an.kubeconfig delete pod --all
kubectl --kubeconfig an.kubeconfig get secrets
kubectl --kubeconfig an.kubeconfig get pods -n kube-system
```

Mỗi câu `Forbidden` nêu đủ user, verb, resource và namespace.

#### Bước 6. Danh tính cho pipeline

```bash
kubectl create serviceaccount ci-deploy -n shop
kubectl create rolebinding ci-deploy -n shop --role=shop-dev \
  --serviceaccount=shop:ci-deploy
kubectl auth can-i patch deployments -n shop \
  --as=system:serviceaccount:shop:ci-deploy
kubectl auth can-i create pods -n shop \
  --as=system:serviceaccount:shop:ci-deploy
kubectl create token ci-deploy -n shop --duration=1h | wc -c
```

Kết quả lần lượt là `yes`, `no`, và độ dài một token khoảng 900 ký tự. Token hết hạn sau một giờ.

#### Bước 7. Cảnh báo manifest không đạt chuẩn restricted

```bash
kubectl label ns shop pod-security.kubernetes.io/warn=restricted
kubectl rollout restart deploy/shop-api -n shop
kubectl label ns shop pod-security.kubernetes.io/warn-
kubectl rollout status deploy/shop-api -n shop --timeout=300s
```

Lệnh thứ hai in `Warning: would violate PodSecurity "restricted:latest"` kèm bốn thiếu sót. Chế độ `warn` chỉ báo, Pod vẫn được tạo.

**Tự kiểm tra**

- [ ] Nói được vì sao trước Bước 4 lỗi là 403 chứ không phải 401.
- [ ] Chỉ ra được dòng nào trong Role cho phép `rollout restart`.
- [ ] Biết vì sao không thu hồi được chứng chỉ của `an`, và phải làm gì khi lộ (xóa RoleBinding; chứng chỉ vẫn còn hiệu lực đăng nhập tới khi hết hạn).

## Lab 2. Sao lưu etcd và cứu một namespace bị xóa

**Mục tiêu:** tự chụp snapshot, xóa namespace `shop`, rồi khôi phục cả cluster về lúc chụp.

**Chuẩn bị**

- [ ] Cluster `shop` của Lab 1 đang chạy, `shop-api` đủ 3 Pod.
- [ ] Đang đứng ở `~/k8s-ops`.

#### Bước 1. Đánh dấu rồi chụp snapshot

```bash
kubectl create configmap truoc -n shop --from-literal=ghi=truoc-snapshot
kubectl -n kube-system exec etcd-shop-control-plane -- etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /var/lib/etcd/snap.db
kubectl -n kube-system exec etcd-shop-control-plane -- \
  etcdutl snapshot status /var/lib/etcd/snap.db -w table
```

```text
┌──────────┬──────────┬────────────┬────────────┬─────────┐
│   HASH   │ REVISION │ TOTAL KEYS │ TOTAL SIZE │ VERSION │
├──────────┼──────────┼────────────┼────────────┼─────────┤
│ 36c1e71f │     1087 │        530 │     2.7 MB │   3.7.0 │
└──────────┴──────────┴────────────┴────────────┴─────────┘
```

#### Bước 2. Mang bản sao ra khỏi node

```bash
docker cp shop-control-plane:/var/lib/etcd/snap.db ./snap.db
docker cp shop-control-plane:/etc/kubernetes/pki ./pki-backup
ls -lh snap.db
ls pki-backup
```

Phải thấy `ca.key` và `sa.key` trong `pki-backup`. Hai thứ này và `snap.db` là bí mật: ai có chúng thì làm chủ cluster.

#### Bước 3. Tạo thêm một đối tượng rồi gây sự cố

```bash
kubectl create configmap sau -n shop --from-literal=ghi=sau-snapshot
kubectl delete namespace shop
kubectl get ns
```

Namespace `shop` không còn. Không có lệnh nào hoàn tác được.

#### Bước 4. Giải nén snapshot ra thư mục mới

```bash
IP=$(docker inspect -f \
  '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  shop-control-plane)
kubectl -n kube-system exec etcd-shop-control-plane -- \
  etcdutl snapshot restore /var/lib/etcd/snap.db \
  --data-dir=/var/lib/etcd/khoi-phuc \
  --name=shop-control-plane \
  --initial-cluster=shop-control-plane=https://$IP:2380 \
  --initial-advertise-peer-urls=https://$IP:2380 \
  --bump-revision 1000000000 --mark-compacted
```

Ba giá trị `--name`, `--initial-cluster`, `--initial-advertise-peer-urls` phải giống trong `/etc/kubernetes/manifests/etcd.yaml`. Cuối log có `restored snapshot`.

#### Bước 5. Dừng control plane, đổi dữ liệu, bật lại

```bash
docker exec shop-control-plane mkdir -p /root/manifests
docker exec shop-control-plane sh -c \
  'mv /etc/kubernetes/manifests/*.yaml /root/manifests/'
while docker exec shop-control-plane crictl ps -q \
  --name '^(etcd|kube-apiserver)$' | grep -q .; do sleep 3; done
```

Vòng lặp kết thúc khi etcd và apiserver đã dừng hẳn (thường dưới một phút). Lúc này `kubectl` không dùng được.

```bash
docker exec shop-control-plane sh -c \
  'mv /var/lib/etcd/member /var/lib/etcd/member.cu &&
   mv /var/lib/etcd/khoi-phuc/member /var/lib/etcd/member'
docker exec shop-control-plane sh -c \
  'mv /root/manifests/*.yaml /etc/kubernetes/manifests/'
docker exec shop-control-plane systemctl restart kubelet
until kubectl get ns >/dev/null 2>&1; do sleep 5; done
```

#### Bước 6. Kiểm tra cái gì quay lại

```bash
kubectl get ns
kubectl get configmap,deploy,pods -n shop
```

`shop` trở lại cùng ConfigMap `truoc` và Deployment 3/3. ConfigMap `sau` **không** có, vì nó sinh ra sau lúc chụp. Nếu Pod chưa đủ, đợi một hai phút.

**Tự kiểm tra**

- [ ] Giải thích được vì sao phải dừng apiserver trước khi đổi thư mục.
- [ ] Nói được snapshot này có và không chứa gì.
- [ ] Biết thư mục `member.cu` dùng làm đường lui nếu khôi phục hỏng.

## Lab 3. drain node và nâng cấp cluster

**Mục tiêu:** dọn một node mà ứng dụng vẫn đủ bản sao, rồi nâng cluster từ 1.37 lên 1.38 bằng kubeadm, đúng thứ tự.

**Chuẩn bị**

- [ ] Lab 2 đã xong, `shop-api` đủ 3 Pod Ready.
- [ ] Mạng tải được từ `pkgs.k8s.io` và `registry.k8s.io` (vài trăm MB).

#### Bước 1. Một PDB quá chặt

```bash
cat > pdb.yaml <<'YAML'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: shop-api
  namespace: shop
spec:
  minAvailable: 3
  selector:
    matchLabels: {app: shop-api}
YAML
kubectl apply -f pdb.yaml
kubectl get pdb -n shop
kubectl get pods -n shop -o wide
```

Cột `ALLOWED DISRUPTIONS` là `0`. Nếu `shop-worker` không có Pod nào của shop-api thì dùng `shop-worker2` ở hai bước sau.

#### Bước 2. drain và đọc lỗi

```bash
kubectl drain shop-worker
```

Lỗi đầu tiên: `cannot delete DaemonSet-managed Pods`. Node đã bị cordon dù drain chưa xong.

```bash
kubectl drain shop-worker --ignore-daemonsets \
  --delete-emptydir-data --timeout=30s
```

Lần này kẹt ở `Cannot evict pod as it would violate the pod's disruption budget`, rồi hết giờ.

#### Bước 3. Nới PDB, drain, uncordon

```bash
kubectl patch pdb shop-api -n shop -p '{"spec":{"minAvailable":2}}'
kubectl drain shop-worker --ignore-daemonsets \
  --delete-emptydir-data --timeout=180s
kubectl get pods -n shop -o wide
kubectl uncordon shop-worker
```

Kết thúc bằng `node/shop-worker drained`, đủ 3 Pod, không Pod nào trên `shop-worker`. Sau uncordon chúng cũng không tự quay về.

#### Bước 4. Trỏ kho sang 1.38 trên node control plane

Node của kind là Debian đã có sẵn kubeadm 1.37, nên làm giống máy thật bằng `apt`.

```bash
KHO=https://pkgs.k8s.io/core:/stable:/v1.38/deb
cat > them-kho.sh <<EOF
mkdir -p /etc/apt/keyrings
curl -fsSL $KHO/Release.key -o /etc/apt/keyrings/k8s.asc
echo "deb [signed-by=/etc/apt/keyrings/k8s.asc] $KHO/ /" \
  > /etc/apt/sources.list.d/k8s.list
apt-get update
EOF
docker exec -i shop-control-plane sh < them-kho.sh
docker exec -e DEBIAN_FRONTEND=noninteractive shop-control-plane \
  apt-get install -y 'kubeadm=1.38.0-*'
docker exec shop-control-plane kubeadm upgrade plan
```

`plan` in `Cluster version: 1.37.0`, `Target version: v1.38.0`, và bảng cho thấy CoreDNS, etcd cũng được nâng theo.

#### Bước 5. Nâng control plane

```bash
docker exec shop-control-plane kubeadm upgrade apply v1.38.0 --yes \
  --ignore-preflight-errors=SystemVerification
```

Mất vài phút, kết thúc bằng `SUCCESS! A control plane node of your cluster was upgraded to "v1.38.0"`. Cờ bỏ qua chỉ cần cho kind: trong container, kubeadm không đọc được cấu hình kernel. Máy thật đừng thêm.

```bash
kubectl drain shop-control-plane --ignore-daemonsets --timeout=180s
docker exec -e DEBIAN_FRONTEND=noninteractive shop-control-plane \
  apt-get install -y \
  -o Dpkg::Options::=--force-confold \
  'kubelet=1.38.0-*' 'kubectl=1.38.0-*'
docker exec shop-control-plane sh -c \
  'systemctl daemon-reload && systemctl restart kubelet'
kubectl uncordon shop-control-plane
sleep 30
kubectl get nodes
```

Chỉ control plane là `v1.38.0`, hai worker còn `v1.37.0`. Độ lệch này được phép. Số phiên bản của node có thể cập nhật chậm: chưa thấy thì gọi lại `kubectl get nodes`.

#### Bước 6. Nâng từng worker

Làm với `shop-worker`, xong thì đặt `N=shop-worker2` và chạy lại.

```bash
N=shop-worker
docker exec -i $N sh < them-kho.sh
docker exec -e DEBIAN_FRONTEND=noninteractive $N \
  apt-get install -y 'kubeadm=1.38.0-*'
docker exec $N kubeadm upgrade node \
  --ignore-preflight-errors=SystemVerification
kubectl drain $N --ignore-daemonsets --delete-emptydir-data --timeout=180s
docker exec -e DEBIAN_FRONTEND=noninteractive $N \
  apt-get install -y \
  -o Dpkg::Options::=--force-confold 'kubelet=1.38.0-*'
docker exec $N sh -c 'systemctl daemon-reload && systemctl restart kubelet'
kubectl uncordon $N
```

#### Bước 7. Xác nhận sau nâng cấp

```bash
sleep 30
kubectl get nodes
kubectl get pods -n shop
kubectl get pods -n kube-system
docker exec shop-control-plane kubeadm certs check-expiration
```

Ba node `v1.38.0`, ứng dụng 3/3, chứng chỉ thành phần còn `364d` (vừa được gia hạn), CA còn `9y`. kubectl trên `lab01` vẫn 1.37, lệch một bản là được phép.

#### Bước 8. Tùy chọn: chuẩn bị Kubespray, không cần máy đích

Bước này không dựng cluster nào. Bạn tập inventory và kiểm cú pháp playbook.

```bash
cd ~/k8s-ops
git clone --branch v2.32.0 --depth 1 \
  https://github.com/kubernetes-sigs/kubespray.git
cd kubespray
python3 -m venv ~/k8s-ops/venv
. ~/k8s-ops/venv/bin/activate
pip install -r requirements.txt
cp -rfp inventory/sample inventory/mycluster
cat > inventory/mycluster/inventory.ini <<'INI'
[kube_control_plane]
cp1 ansible_host=192.0.2.11 etcd_member_name=etcd1
cp2 ansible_host=192.0.2.12 etcd_member_name=etcd2
cp3 ansible_host=192.0.2.13 etcd_member_name=etcd3

[etcd:children]
kube_control_plane

[kube_node]
node1 ansible_host=192.0.2.21
node2 ansible_host=192.0.2.22
INI
ansible-inventory -i inventory/mycluster/inventory.ini --graph
ansible-playbook -i inventory/mycluster/inventory.ini \
  --syntax-check cluster.yml upgrade-cluster.yml scale.yml
deactivate
cd ~/k8s-ops
```

`--graph` cho thấy nhóm `etcd` chứa nhóm `kube_control_plane`. `--syntax-check` in tên ba playbook, có thể kèm vài `WARNING` về nhóm không có trong inventory. Cần gói `python3-venv`. Địa chỉ `192.0.2.x` là dải dành cho tài liệu, không có máy thật.

**Tự kiểm tra**

- [ ] Nói được vì sao PDB `minAvailable: 3` với 3 replica làm drain đứng.
- [ ] Kể đúng thứ tự: kubeadm, upgrade, drain, kubelet, uncordon.
- [ ] Biết vì sao worker còn 1.37 trong lúc control plane đã 1.38 mà không sao.

## Dọn dẹp

```bash
kind delete cluster --name shop
rm -rf ~/k8s-ops
```

## Nếu bị vướng

| Bạn thấy | Nguyên nhân hay gặp | Cách xử lý |
|---|---|---|
| Tạo cluster lỗi, log có `too many open files` | Giới hạn inotify thấp | `sudo sysctl fs.inotify.max_user_instances=512` |
| `localhost:8080 was refused` | kubectl mất kubeconfig | `kind export kubeconfig --name shop` |
| CSR không có `.status.certificate` | Chưa approve, hoặc sai `signerName` | `kubectl get csr an`, chạy lại Bước 3 |
| Sau khôi phục, apiserver không lên | Sai `--name` hoặc địa chỉ peer | `docker exec shop-control-plane crictl ps -a`; đổi `member.cu` về `member` |
| `[ERROR SystemVerification]` | kubeadm chạy trong container | Thêm `--ignore-preflight-errors=SystemVerification` |
| `apt-get` báo không tìm thấy `1.38.0-*` | Chưa đổi kho hoặc chưa `update` | Chạy lại `them-kho.sh` |
| Node `NotReady` sau khi nâng kubelet | kubelet chưa khởi động lại được | `docker exec shop-worker journalctl -u kubelet -n 30` |
| Pod `Pending` sau drain | Node còn lại hết chỗ, hoặc còn cordon | `kubectl describe pod`, `kubectl get nodes` |

## Quiz nhanh

### Câu 1

`an` chạy `kubectl get pods` và nhận `Error from server (Forbidden)`. Điều nào chắc chắn đúng?

- **A.** Chứng chỉ của an đã hết hạn
- **B.** apiserver biết an là ai nhưng chưa cho phép
- **C.** kubeconfig trỏ sai địa chỉ apiserver
- **D.** Admission từ chối vì Pod thiếu requests

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** 403 là đã qua xác thực và trượt ở phân quyền. Hết hạn chứng chỉ thì là 401 hoặc lỗi TLS. ([Bài 08 trang 4](../slides/08-kubernetes-cluster-operations.pdf))

</details>

### Câu 2

Bạn muốn đội A đọc mọi thứ thông thường trong namespace `a`, không đụng được namespace khác. Cách gọn nhất?

- **A.** ClusterRoleBinding tới ClusterRole view
- **B.** Viết Role mới có verbs là dấu sao
- **C.** RoleBinding trong a, trỏ tới ClusterRole view
- **D.** Cấp cluster-admin rồi dặn chỉ dùng ở a

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** ClusterRole gắn bằng RoleBinding chỉ có tác dụng trong namespace của binding. view không gồm Secret. ([Bài 08 trang 6](../slides/08-kubernetes-cluster-operations.pdf))

</details>

### Câu 3

Một công cụ chỉ cần quyền `create pods` trong namespace có Secret chứa mật khẩu database. Rủi ro là gì?

- **A.** Pod mới mount Secret đó và đọc được mật khẩu
- **B.** Không có, vì công cụ thiếu quyền get secrets
- **C.** Công cụ xóa được Secret
- **D.** Scheduler sẽ từ chối Pod dùng Secret

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Tạo được Pod là gắn được Secret và ServiceAccount trong namespace vào Pod đó. ([Bài 08 trang 9](../slides/08-kubernetes-cluster-operations.pdf))

</details>

### Câu 4

Sau sự cố, bạn khôi phục snapshot etcd chụp lúc 2 giờ sáng. Dữ liệu nào KHÔNG quay lại nhờ snapshot này?

- **A.** ConfigMap tạo lúc 1 giờ sáng
- **B.** Secret của namespace shop
- **C.** Định nghĩa của PersistentVolumeClaim
- **D.** Các bảng PostgreSQL nằm trên volume

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** etcd chỉ giữ đối tượng API. Dữ liệu trên volume phải sao lưu riêng. ([Bài 08 trang 12](../slides/08-kubernetes-cluster-operations.pdf))

</details>

### Câu 5

`kubectl drain` lặp mãi dòng `would violate the pod's disruption budget`. Deployment có 2 replica, PDB `minAvailable: 2`. Sửa thế nào là hợp lý?

- **A.** Xóa thẳng Pod bằng `kubectl delete pod --force`
- **B.** Tăng replicas lên 3 rồi drain lại
- **C.** Thêm `--ignore-daemonsets`
- **D.** Uncordon rồi drain lại nhiều lần

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Có bản thứ ba thì đuổi được một bản mà vẫn còn 2. Xóa thẳng là bỏ qua đúng thứ PDB bảo vệ. ([Bài 08 trang 19](../slides/08-kubernetes-cluster-operations.pdf))

</details>

### Câu 6

Cluster đang 1.36. Bạn cần lên 1.38. Làm theo trình tự nào?

- **A.** Nâng kubelet lên 1.38 trước, control plane sau
- **B.** Nâng control plane thẳng lên 1.38 trong một lần
- **C.** Nâng hết lên 1.37, ổn rồi mới lên 1.38
- **D.** Dựng lại worker 1.38 rồi giữ control plane 1.36

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Mỗi lần một minor, control plane trước. Node không được mới hơn apiserver. ([Bài 08 trang 20](../slides/08-kubernetes-cluster-operations.pdf))

</details>

### Câu 7

Kubespray v2.32.0 mặc định cài Kubernetes 1.36.4 trong khi 1.38.0 đã ra. Bạn cần thêm một worker cho cluster đang chạy. Dùng gì?

- **A.** `scale.yml` với worker mới trong inventory
- **B.** `reset.yml` rồi `cluster.yml`
- **C.** `recover-control-plane.yml`
- **D.** `upgrade-cluster.yml` kèm `kube_version=1.38.0`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Thêm worker là việc của scale.yml. reset xóa cluster, nâng phiên bản là chuyện khác. ([Bài 08 trang 27](../slides/08-kubernetes-cluster-operations.pdf))

</details>

### Câu 8

Công ty chép nguyên một máy ảo đang chạy ứng dụng lên cloud. Máy chết thì vẫn dựng lại bằng tay. Nhận xét đúng?

- **A.** Đã cloud native vì chạy trên cloud
- **B.** Chưa cloud native, đó là lift and shift
- **C.** Chỉ cần đóng máy ảo thành container là xong
- **D.** Cloud native chỉ áp dụng cho microservices

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Cloud native là về tính chất: chịu lỗi, quản lý được, tự động hóa được. Chỗ đặt máy không quyết định. ([Bài 09 trang 4](../slides/09-cloud-native-ecosystem.pdf))

</details>

### Câu 9

Đội bốn người đang làm sản phẩm còn đổi hướng liên tục, chưa có metric. Có người đề xuất tách thành 12 microservices. Nên chọn gì?

- **A.** Tách ngay để sau này dễ scale
- **B.** Tách kèm cài service mesh để quan sát
- **C.** Giữ một khối, làm tốt CI/CD và quan sát trước
- **D.** Bỏ Kubernetes vì monolith không chạy được

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Tách là mua độc lập bằng độ phức tạp. Kubernetes chạy monolith tốt. ([Bài 09 trang 6](../slides/09-cloud-native-ecosystem.pdf))

</details>

### Câu 10

Bạn apply CRD `Database` và một đối tượng loại đó. `kubectl get` thấy nó nhưng không có Pod nào sinh ra. Thiếu gì?

- **A.** Controller (operator) xử lý loại đối tượng này
- **B.** Một Service trỏ tới đối tượng
- **C.** Quyền get cho kubelet
- **D.** Một StorageClass mặc định

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** CRD chỉ dạy API server loại mới. Không có controller thì đối tượng nằm yên trong etcd. ([Bài 09 trang 13](../slides/09-cloud-native-ecosystem.pdf))

</details>

### Câu 11

Deployment có 4 bản, CPU trung bình 75% requests, HPA đích 50%. HPA hướng tới bao nhiêu bản?

- **A.** 4 bản
- **B.** 5 bản
- **C.** 8 bản
- **D.** 6 bản

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** 4 × 75 / 50 = 6. ([Bài 09 trang 15](../slides/09-cloud-native-ecosystem.pdf))

</details>

### Câu 12

Worker gửi email gần như không tốn CPU nhưng hàng đợi dồn hàng nghìn thư. Co giãn theo gì?

- **A.** HPA theo CPU với đích 10%
- **B.** Độ dài hàng đợi, bằng KEDA
- **C.** VPA để Pod to hơn
- **D.** Cluster Autoscaler thêm node

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** CPU không phản ánh việc đang chờ. Node autoscaler chỉ phản ứng khi có Pod Pending. ([Bài 09 trang 16](../slides/09-cloud-native-ecosystem.pdf))

</details>

### Câu 13

Bạn ký image theo tag `shop-api:1.0`. Ai đó đẩy image khác lên đúng tag đó. Cách nào ngăn được?

- **A.** Đổi tag thành `latest`
- **B.** Tạo thêm SBOM cho tag
- **C.** Ký và triển khai theo digest, admission kiểm chữ ký
- **D.** Đặt `imagePullPolicy: Always`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Digest gắn với đúng nội dung image. Tag có thể trỏ sang chỗ khác bất cứ lúc nào. ([Bài 09 trang 21](../slides/09-cloud-native-ecosystem.pdf))

</details>

### Câu 14

Một đồng nghiệp nói mật khẩu trong Secret an toàn vì "đã mã hóa". Bạn trả lời thế nào?

- **A.** Đúng, Secret luôn được mã hóa bằng khóa của cluster
- **B.** Đúng, miễn là Secret không commit vào Git
- **C.** Sai, Secret lưu ở ConfigMap
- **D.** Sai, base64 giải ra được ngay, cần RBAC và mã hóa

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Base64 không phải mã hóa. Cần encryption at rest, RBAC chặt, hoặc kho bí mật bên ngoài. ([Bài 09 trang 23](../slides/09-cloud-native-ecosystem.pdf))

</details>

---

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
