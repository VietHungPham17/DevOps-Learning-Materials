# Bài 08: Vận hành cluster và Kubespray

> Xem bản trình chiếu có sơ đồ đầy đủ: [08-kubernetes-cluster-operations.pdf](../slides/08-kubernetes-cluster-operations.pdf) | Thực hành: [Lab & Quiz](../labs/08-09-operations-cloud-native-lab-quiz.md) | [Mục lục Module 4](../README.md)

Bài này trả lời bốn câu: ai được làm gì trên cluster, mất dữ liệu thì dựng lại thế nào, sửa máy và nâng phiên bản ra sao, và dựng cluster nhiều máy bằng Kubespray.

Phiên bản ghi theo tháng 12/2026: Kubernetes mới nhất là 1.38.0, Kubespray mới nhất là v2.32.0.

## 1. Ai được làm gì

*Slide trang 3 đến 10*

### Ba cửa của một request

1. **Authentication:** bạn là ai. Trượt thì `401 Unauthorized`.
2. **Authorization:** bạn được làm không. RBAC trả lời. Trượt thì `403 Forbidden`.
3. **Admission:** nội dung có hợp lệ không. Chỉ xét request tạo, sửa, xóa.

Qua cả ba thì đối tượng mới được ghi vào etcd.

### Người và ServiceAccount

Kubernetes không lưu danh sách người dùng. Người đăng nhập bằng thứ bên ngoài cấp: OIDC, IAM của cloud, chứng chỉ client. Pod và công cụ tự động dùng **ServiceAccount**, tên đầy đủ dạng `system:serviceaccount:shop:ci-deploy`.

> [!WARNING]
> Chứng chỉ client đã cấp thì không thu hồi được, nó đúng tới ngày hết hạn. Người thật trong công ty nên đăng nhập qua OIDC.

### Role và binding

| Đối tượng | Phạm vi | Việc |
|---|---|---|
| `Role` | Một namespace | Liệt kê được làm gì |
| `ClusterRole` | Toàn cluster, hoặc làm khuôn | Liệt kê được làm gì |
| `RoleBinding` | Một namespace | Gắn người với Role hoặc ClusterRole |
| `ClusterRoleBinding` | Toàn cluster | Gắn người với ClusterRole |

RBAC chỉ có cho phép, không có cấm. Muốn bớt quyền thì xóa binding.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: shop-dev
  namespace: shop
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "patch"]
```

`""` là nhóm API lõi. `pods/log` là tài nguyên con. `patch` đủ để `rollout restart`.

```bash
kubectl auth whoami
kubectl auth can-i delete pods -n shop --as=an --as-group=shop-dev
kubectl auth can-i --list -n shop --as=system:serviceaccount:shop:ci-deploy
```

Câu `Forbidden` luôn nêu ai, verb, resource và namespace: đủ để viết Role.

### Quyền nguy hiểm

| Quyền | Vì sao |
|---|---|
| `get`, `list` secrets | List trả về cả nội dung |
| `create` pods | Pod mới mount được Secret và dùng ServiceAccount bất kỳ trong namespace |
| `pods/exec` | Vào container, đọc token |
| `escalate`, `bind`, `impersonate` | Tự nâng quyền |
| `verbs: ["*"]`, `cluster-admin` | Toàn quyền |

Ứng dụng không gọi API thì đặt `automountServiceAccountToken: false`.

### Admission

Người có quyền vẫn có thể gửi manifest nguy hiểm. **Pod Security Admission** bật bằng label trên namespace, ba mức `privileged`, `baseline`, `restricted`, ba chế độ `enforce`, `warn`, `audit`. Bắt đầu bằng `warn`. `ResourceQuota` giới hạn tổng tài nguyên, `LimitRange` điền giá trị mặc định.

## 2. Giữ cluster không mất

*Slide trang 11 đến 16*

### Sao lưu cái gì

| Thứ | Cách giữ |
|---|---|
| etcd (mọi đối tượng, gồm Secret) | Snapshot theo lịch, mã hóa, để ngoài node |
| `/etc/kubernetes/pki` | Chép mã hóa |
| Manifest, Helm values | Git |
| Dữ liệu trong PersistentVolume | Sao lưu của database, snapshot ổ đĩa, Velero |

Snapshot etcd không chứa dữ liệu trên volume.

```bash
sudo etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /var/backups/etcd-$(date +%F).db
sudo etcdutl snapshot status /var/backups/etcd-$(date +%F).db -w table
```

Từ etcd 3.6, `snapshot status` và `snapshot restore` chỉ còn ở `etcdutl`.

### Khôi phục

```mermaid
flowchart LR
  A[etcdutl restore ra thư mục mới] --> B[Dừng control plane]
  B --> C[Đổi thư mục dữ liệu]
  C --> D[Bật lại, restart kubelet]
  D --> E[Kiểm tra]
```

Mọi thứ tạo sau lúc chụp sẽ mất. Dùng `--bump-revision` và `--mark-compacted` để controller không tin cache cũ. Nhiều control plane thì mọi thành viên khôi phục từ cùng một file.

> [!TIP]
> Bản sao chưa từng khôi phục thử thì chưa đáng tin.

### Chứng chỉ

Chứng chỉ thành phần sống một năm, CA sống mười năm. Nâng cấp bằng kubeadm thì gia hạn luôn.

```bash
sudo kubeadm certs check-expiration
sudo kubeadm certs renew all
```

Gia hạn tay xong phải khởi động lại static Pod của control plane và chép lại `admin.conf`.

### Control plane nhiều node

Muốn mất một máy mà API vẫn sống thì cần ba control plane sau một load balancer. **Stacked etcd** (etcd chung node) là mặc định. **External etcd** tách riêng, tốn thêm máy. `kubeadm init` cần `--control-plane-endpoint` ngay từ đầu.

## 3. Bảo trì node và nâng cấp

*Slide trang 17 đến 22*

### cordon, drain, uncordon

```bash
kubectl cordon worker1
kubectl drain worker1 --ignore-daemonsets --delete-emptydir-data
kubectl uncordon worker1
```

`drain` dùng Eviction API nên tôn trọng PodDisruptionBudget. Sau `uncordon`, Pod cũ không tự quay về.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: shop-api
  namespace: shop
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: shop-api
```

Với 3 replica, `minAvailable: 3` làm drain đứng mãi. PDB không giúp khi node chết đột ngột.

### Thứ tự nâng cấp

Sao lưu etcd, control plane đầu (`kubeadm upgrade apply`), control plane còn lại (`kubeadm upgrade node`), rồi từng worker. Mỗi lần một bản minor. Khi apiserver là 1.38:

| Thành phần | Bản được phép |
|---|---|
| kubelet, kube-proxy | 1.35 đến 1.38 |
| controller-manager, scheduler | 1.37 hoặc 1.38 |
| kubectl | 1.37 đến 1.39 |

```bash
sudo sed -i 's#v1.37#v1.38#' /etc/apt/sources.list.d/k8s.list
sudo apt update
sudo apt-mark unhold kubeadm kubelet kubectl
sudo apt install -y kubeadm='1.38.0-*'
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.38.0
kubectl drain cp1 --ignore-daemonsets
sudo apt install -y kubelet='1.38.0-*' kubectl='1.38.0-*'
sudo systemctl daemon-reload
sudo systemctl restart kubelet
kubectl uncordon cp1
sudo apt-mark hold kubeadm kubelet kubectl
```

Trước khi nâng: đọc changelog về API bị gỡ, kiểm add-on (CNI, CSI, Gateway, operator), chụp snapshot, xem `kubectl get pdb -A`. kubeadm không hỗ trợ hạ cấp.

## 4. Kubespray

*Slide trang 23 đến 28*

**Kubespray** là bộ playbook Ansible của cộng đồng Kubernetes, cài cả cluster từ một máy điều khiển qua SSH.

```ini
[kube_control_plane]
cp1 ansible_host=10.0.0.11 etcd_member_name=etcd1
cp2 ansible_host=10.0.0.12 etcd_member_name=etcd2
cp3 ansible_host=10.0.0.13 etcd_member_name=etcd3

[etcd:children]
kube_control_plane

[kube_node]
node1 ansible_host=10.0.0.21
node2 ansible_host=10.0.0.22
```

```bash
git clone --branch v2.32.0 --depth 1 https://github.com/kubernetes-sigs/kubespray.git
cd kubespray
python3 -m venv ~/kubespray-venv
source ~/kubespray-venv/bin/activate
pip install -r requirements.txt
cp -rfp inventory/sample inventory/mycluster
ansible -i inventory/mycluster/inventory.ini all -m ping
ansible-playbook -b -i inventory/mycluster/inventory.ini cluster.yml
```

> [!NOTE]
> v2.32.0 ghim Ansible 12.3.0, tài liệu ghi hỗ trợ Python 3.11 đến 3.13. Ubuntu 26.04 có Python 3.14: `pip` vẫn cài được, nhưng khi chạy thật nên dùng Python 3.13 hoặc image `quay.io/kubespray/kubespray`.

Mặc định v2.32.0: Kubernetes 1.36.4, Calico, containerd, kube-proxy chế độ `ipvs` (đã deprecated, cân nhắc `nftables`), không tự gia hạn chứng chỉ. Script `contrib/inventory_builder` của các bản cũ đã bị bỏ.

| Việc | Playbook |
|---|---|
| Dựng mới, thêm control plane | `cluster.yml` |
| Thêm worker | `scale.yml` |
| Gỡ node | `remove-node.yml -e node=node2` |
| Nâng cấp | `upgrade-cluster.yml` |
| Cứu control plane | `recover-control-plane.yml` |
| Xóa sạch | `reset.yml` |

Nâng Kubespray cũng đi từng bản. Kubespray thường cài bản Kubernetes chậm hơn upstream một chút. Chạy trên cloud và không muốn tự trông etcd thì dùng dịch vụ managed.

## Những điều đáng nhớ

1. **Quyền hẹp, danh tính riêng** cho từng người và công cụ.
2. **Sao lưu phải thử khôi phục.** etcd, PKI, Git và volume là bốn thứ khác nhau.
3. **drain trước khi đụng máy,** có PDB và đủ replica.
4. **Nâng từng minor một,** control plane trước.

## Câu hỏi tự kiểm tra

1. Lỗi 401 và 403 khác nhau thế nào?
2. Snapshot etcd có chứa dữ liệu database trong PVC không?
3. Vì sao 1 replica kèm `minAvailable: 1` làm drain kẹt?

**Tiếp theo:** [Bài 09](09-cloud-native-ecosystem.md). Thực hành trong [Lab & Quiz Bài 08-09](../labs/08-09-operations-cloud-native-lab-quiz.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
