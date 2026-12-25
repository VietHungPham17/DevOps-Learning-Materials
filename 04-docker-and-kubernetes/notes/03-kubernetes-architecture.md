# Bài 03: Kiến trúc Kubernetes và dựng cluster

> Xem bản trình chiếu có sơ đồ đầy đủ: [03-kubernetes-architecture.pdf](../slides/03-kubernetes-architecture.pdf) | Thực hành: [Lab & Quiz](../labs/03-05-kubernetes-core-lab-quiz.md) | [Mục lục Module 4](../README.md)

Bài này trả lời ba câu: trong một cluster ai làm việc gì, một lệnh `kubectl` đi qua đâu, và dựng cluster đầu tiên thế nào.

Phiên bản ghi theo tháng 12/2026. Số đo lấy trên cluster kind 3 node, Kubernetes 1.37, máy ảo Ubuntu 26.04 chip ARM.

## 1. Vì sao cần điều phối

*Slide trang 3 đến 6*

### Chỗ Compose dừng lại

| Chuyện xảy ra lúc 2 giờ sáng | Với một máy chạy Compose | Điều phối làm gì |
|---|---|---|
| Server hỏng ổ cứng | Dừng tới khi có người dựng lại | Chạy lại container trên máy khác |
| Lượng khách tăng gấp ba | Thêm máy, cài tay, tự chia tải | Tăng số bản sao, tự xếp chỗ |
| Deploy bản mới | Có khoảng trống giữa cũ và mới | Thay từng bản, sẵn sàng rồi mới bỏ bản cũ |
| Bản mới lỗi | Sửa tay | Quay lui bằng một lệnh |
| Container treo mà chưa thoát | Vẫn báo Up | Kiểm tra sức khỏe, khởi động lại |

**Kubernetes** (K8s) là hệ điều phối phổ biến nhất. Nó xuất phát từ kinh nghiệm chạy container ở Google, mở mã nguồn năm 2014, do CNCF quản lý.

### Khai báo đích, hệ thống tự đi tới

Bạn không ra lệnh "chạy ba container". Bạn khai "tôi muốn 3 bản `shop-api:1.0.0`". Các **controller** liên tục so trạng thái mong muốn với thực tế và sửa chỗ lệch.

```mermaid
flowchart LR
  M[Trạng thái mong muốn] --> C[Controller]
  T[Trạng thái thực tế] --> C
  C -->|tạo, xóa, sửa| T
```

Hiểu vòng lặp này thì đoán được hành vi: xóa tay một Pod của Deployment, một Pod mới mọc lên.

### Khi nào chưa cần

| Tình huống | Lựa chọn hợp lý |
|---|---|
| Một ứng dụng, một máy đủ tải, dừng vài phút không sao | Docker Compose |
| Vài dịch vụ trên AWS, không muốn nuôi cluster | ECS với Fargate |
| Nhiều đội, nhiều dịch vụ, cần chung cách deploy | Kubernetes |
| Một người làm hết, chưa vững Linux và mạng | Học tiếp, chưa đưa vào production |

## 2. Kiến trúc một cluster

*Slide trang 7 đến 13*

### Control plane và worker

**Node** là một máy trong cluster. **Pod** là đơn vị nhỏ nhất Kubernetes chạy (Bài 04). **Control plane** ra quyết định, **worker node** chạy ứng dụng. Mọi thành phần chỉ nói chuyện qua `kube-apiserver`.

| Thành phần | Việc | Hỏng thì thấy |
|---|---|---|
| `kube-apiserver` | Cửa duy nhất: xác thực, phân quyền, ghi etcd | `kubectl` không kết nối được |
| `etcd` | Kho key-value giữ toàn bộ trạng thái | apiserver lỗi theo |
| `kube-scheduler` | Chọn node cho Pod mới | Pod nằm ở `Pending`, không có sự kiện |
| `kube-controller-manager` | Gom nhiều vòng điều khiển trong một tiến trình | Xóa Pod mà không có Pod thay |
| `kubelet` | Trên mỗi node, chạy Pod được giao | Node `NotReady` |
| `kube-proxy` | Trên mỗi node, biến Service thành luật mạng | Gọi Service không tới |
| Container runtime | containerd hoặc CRI-O | Pod kẹt `ContainerCreating` |

### Một lệnh apply đi qua đâu

```mermaid
sequenceDiagram
  participant K as kubectl
  participant A as apiserver
  participant C as controller
  participant S as scheduler
  participant L as kubelet
  K->>A: gửi Deployment (ghi vào etcd)
  C->>A: tạo ReplicaSet và Pod
  S->>A: gán Pod vào node
  L->>A: thấy Pod của mình, chạy rồi báo trạng thái
```

`apply` trả về ngay, Pod chạy sau đó. Muốn biết kết quả thì hỏi `kubectl rollout status`.

### etcd cần quá bán

3 thành viên chịu mất 1, 5 thành viên chịu mất 2. 4 thành viên cần 3 phiếu nên không hơn gì 3.

> [!WARNING]
> Mất etcd mà không có bản sao lưu là mất cluster. Bài 08 làm phần sao lưu và phục hồi.

### Bên trong một node

kubelet gọi runtime qua **CRI**. Từ 1.24 Kubernetes bỏ dockershim, image build bằng Docker vẫn chạy bình thường. Mạng Pod do plugin **CNI** lo, chưa cài thì node `NotReady`.

### Control plane chết thì sao

- Pod đang chạy **vẫn chạy**, Service vẫn chuyển request theo luật cũ.
- Không deploy, scale hay thay Pod được.
- Đo trên cluster 3 node: tắt một worker, 51 giây sau node mới `NotReady`, 352 giây mới đủ lại 3 Pod (toleration mặc định 300 giây).

## 3. Nói chuyện với cluster

*Slide trang 14 đến 18*

### kubeconfig và context

File `~/.kube/config` (hoặc biến `KUBECONFIG`) ghép **user**, **cluster** và namespace thành các **context**.

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config set-context --current --namespace=shop
```

> [!WARNING]
> Gõ nhầm context là sự cố kinh điển. Xem context trước khi xóa bất cứ thứ gì.

### Bốn phần của một manifest

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: shop-config
  namespace: shop
data:
  LOG_LEVEL: info
```

`apiVersion`, `kind`, `metadata`, rồi `spec` (hoặc `data`). Phần `status` do cluster điền. Quên trường thì `kubectl explain deployment.spec.strategy`.

### Vòng làm việc an toàn

```bash
kubectl apply -f app.yaml --dry-run=server
kubectl diff -f app.yaml
kubectl apply -f app.yaml
```

Đọc trạng thái theo thứ tự: `get pods -o wide`, `describe pod`, `logs --previous`, `get events --sort-by=.lastTimestamp`.

**Namespace** chia cluster thành khu, nhưng không tự chặn mạng. **Label** là cặp khóa-giá trị, Service và Deployment tìm Pod bằng label.

## 4. Dựng cluster

*Slide trang 19 đến 27*

### Chọn công cụ

| Cách | Hợp với |
|---|---|
| kind | Học, thử, CI. Mỗi node là một container |
| minikube | Học trên laptop, nhiều add-on |
| k3s | Máy nhỏ, edge |
| kubeadm | Tự dựng trên máy ảo hoặc máy thật |
| EKS, GKE, AKS | Production trên cloud |

### kind

```yaml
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
```

```bash
kind create cluster --name shop --config kind.yaml
kind load docker-image shop-api:1.0.0 --name shop
kind delete cluster --name shop
```

### kubeadm

Máy tối thiểu: control plane 2 CPU, 2 GB RAM; hostname, MAC, `product_uuid` mỗi node khác nhau; mở port `6443`, `10250`, `2379-2380` và port của CNI; tắt swap.

Trên mỗi node Ubuntu:

```bash
echo net.ipv4.ip_forward=1 | sudo tee /etc/sysctl.d/k8s.conf
sudo sysctl --system
sudo apt update
sudo apt install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
URL=https://pkgs.k8s.io/core:/stable:/v1.37/deb
curl -fsSL $URL/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/k8s.gpg
echo "deb [signed-by=/etc/apt/keyrings/k8s.gpg] $URL/ /" | sudo tee /etc/apt/sources.list.d/k8s.list
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

Trên node control plane, rồi cài CNI theo hướng dẫn của CNI bạn chọn:

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
sudo kubeadm token create --print-join-command
```

Dán lệnh `kubeadm join ...` in ra vào từng worker. Token hết hạn sau 24 giờ.

> [!NOTE]
> Phần kho gói và cấu hình containerd đã kiểm trong container Ubuntu 26.04 (cài được kubeadm 1.37.4, containerd 2.2). Chuỗi `init` và `join` trên nhiều máy chưa chạy thử trong bài này.

### Cluster được quản lý

Nhà cung cấp lo control plane và etcd. Bạn vẫn lo ứng dụng, quyền, phiên bản node. Amazon EKS: 0,10 USD mỗi giờ mỗi cluster ở hỗ trợ tiêu chuẩn, 0,60 USD ở hỗ trợ mở rộng, node và load balancer tính riêng.

### Phiên bản

| Bản | Phát hành | Hết hỗ trợ |
|---|---|---|
| 1.38 | 16/12/2026 | 02/2028 |
| 1.37 | 08/2026 | 10/2027 |
| 1.36 | 04/2026 | 06/2027 |
| 1.35 | 12/2025 | 02/2027 |

kubelet được cũ hơn apiserver tối đa 3 bản minor, kubectl lệch tối đa 1 bản. Nâng cấp từng bản minor, control plane trước.

### Node NotReady

| Bạn thấy | Nhìn ở đâu |
|---|---|
| `connection refused` tới 6443 | `sudo crictl ps -a` trên control plane |
| Node mới `NotReady` | `kubectl describe node`: chưa cài CNI |
| Node cũ `NotReady` | `journalctl -u kubelet -n 50` |
| `kubeadm init` dừng ở preflight | Đọc dòng `[ERROR ...]` |

## Những điều đáng nhớ

1. **Khai báo, không ra lệnh.** Controller kéo thực tế về đúng mong muốn.
2. **Mọi thứ đi qua apiserver.** Chỉ apiserver đọc ghi etcd.
3. **etcd cần quá bán.** 3 hoặc 5 thành viên, luôn có sao lưu.
4. **Xem context trước khi gõ.**

## Câu hỏi tự kiểm tra

1. Scheduler chết thì Pod đang chạy có sao không, Pod mới thì sao?
2. Vì sao 4 thành viên etcd không hơn gì 3?
3. Vì sao tắt một node mà phải gần 6 phút mới có Pod thay?

**Tiếp theo:** [Bài 04](04-kubernetes-workloads.md) đặt ứng dụng vào cluster. Lab 1 trong [Lab & Quiz Bài 03-05](../labs/03-05-kubernetes-core-lab-quiz.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
