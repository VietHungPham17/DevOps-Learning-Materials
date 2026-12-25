# Bài 06: Cấu hình, lưu trữ và ứng dụng có trạng thái

> Slide: [06-kubernetes-config-storage.pdf](../slides/06-kubernetes-config-storage.pdf) | Thực hành: [Lab & Quiz](../labs/06-07-storage-helm-lab-quiz.md) | [Mục lục Module 4](../README.md)

Bài này trả lời ba câu hỏi: cấu hình và mật khẩu để ở đâu, dữ liệu làm sao sống qua việc Pod chết, và chạy một database trong cluster thì cần gì. Ứng dụng ví dụ vẫn là `shop-api` trong namespace `shop`, nghe port 8080.

> [!NOTE]
> Lệnh trong bài giả định namespace hiện tại là `shop`.

## 1. ConfigMap: cấu hình nằm ngoài image

*Slide trang 3 đến 5*

Đóng cấu hình vào image thì mỗi môi trường một lần build, và bản chạy ở prod không còn đúng là bản đã thử. **ConfigMap** giữ cấu hình không nhạy cảm (khóa và giá trị, hoặc cả file, tối đa 1 MiB). Pod chỉ đọc được ConfigMap cùng namespace.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: shop-config
data:
  SHOP_NAME: Cua hang An
  banner.txt: Giam gia 10 phan tram
```

Pod nhận nó theo hai đường: biến môi trường (`env.valueFrom` lấy một khóa, `envFrom` lấy hết) hoặc file (mỗi khóa thành một file trong thư mục mount; `items` chọn khóa). Mount đè lên thư mục có sẵn thì file cũ bị che.

## 2. Đổi ConfigMap thì chuyện gì xảy ra

*Slide trang 6*

| Cách nạp | Sau khi sửa ConfigMap | Muốn áp dụng |
|---|---|---|
| Biến môi trường | Không đổi trong Pod đang chạy | `kubectl rollout restart` |
| File mount cả thư mục | Đổi sau một lúc (đo trên lab: 53 đến 72 giây) | Ứng dụng phải đọc lại file |
| File mount bằng `subPath` | Không bao giờ đổi | Tạo lại Pod |

```mermaid
flowchart LR
  A[kubectl apply ConfigMap] --> B[File mount: kubelet cập nhật sau khoảng 1 phút]
  A --> C[Biến môi trường: giữ giá trị cũ]
  C --> D[rollout restart tạo Pod mới]
```

> [!TIP]
> Muốn đổi đồng loạt và quay lui được, đặt tên mới cho mỗi bản (`shop-config-v2`) rồi sửa Deployment. Thêm `immutable: true` để không ai sửa tại chỗ.

## 3. Secret và giới hạn của nó

*Slide trang 7 đến 9*

Secret giống ConfigMap nhưng dành cho dữ liệu nhạy cảm. Giá trị được viết bằng **base64**, là cách mã hóa ký tự chứ không phải mã hóa bảo mật.

```bash
kubectl create secret generic shop-db --from-literal=POSTGRES_PASSWORD='lab-mat-khau-1'
kubectl get secret shop-db -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d
```

| Lớp bảo vệ | Chặn được |
|---|---|
| RBAC: chỉ cấp `get`, `list` Secret cho ai thật cần | Đọc qua API |
| Encryption at rest (khóa ở KMS; EKS từ 1.28 bật sẵn cho dữ liệu API) | Lộ ổ đĩa, bản sao etcd |
| Không commit YAML Secret | Lộ qua Git |
| External Secrets Operator, Secrets Store CSI Driver | Bí mật có một nơi quản và xoay vòng |
| Sealed Secrets, SOPS | Đưa bản đã mã hóa vào Git |

> [!WARNING]
> Ai tạo được Pod trong namespace cũng đọc được Secret của namespace đó. Ưu tiên nạp bí mật thành file hơn biến môi trường, vì biến môi trường hay bị in ra log.

Trỏ tới ConfigMap, Secret hoặc khóa không tồn tại thì Pod ở `CreateContainerConfigError`, sự kiện nói rõ thiếu gì. Khóa được phép thiếu thì khai `optional: true`.

## 4. Ba mức sống của dữ liệu

*Slide trang 10 đến 11*

| Chỗ ghi | Mất khi | Dùng cho |
|---|---|---|
| Ổ của container | Container khởi động lại | File tạm |
| `emptyDir` | Pod bị xóa | Chia file giữa các container trong Pod |
| PersistentVolume | Không mất theo Pod | Database, file tải lên |

`hostPath` gắn Pod vào một node và mở file của node cho container, chỉ dành cho agent hệ thống.

## 5. PV, PVC, StorageClass

*Slide trang 12 đến 13*

- **PVC** là yêu cầu: bao nhiêu dung lượng, kiểu truy cập nào, lớp nào.
- **StorageClass** nói dùng driver CSI nào, loại đĩa gì.
- **PV** đại diện cho ổ thật. Với cấp phát động, nó được tạo tự động.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Delete
```

`WaitForFirstConsumer` đợi biết Pod chạy ở node nào rồi mới tạo ổ, để ổ nằm đúng AZ.

## 6. accessModes, reclaimPolicy và PVC kẹt

*Slide trang 14 đến 15*

| accessModes | Nghĩa là |
|---|---|
| `ReadWriteOnce` | Một **node** đọc ghi (đĩa khối) |
| `ReadWriteOncePod` | Đúng một Pod trong cluster |
| `ReadOnlyMany` | Gắn được vào nhiều node, chỉ để đọc |
| `ReadWriteMany` | Gắn vào nhiều node và ghi được (NFS, EFS, CephFS) |

Xóa PVC với `reclaimPolicy: Delete` là xóa luôn ổ. Với `Retain`, PV chuyển sang `Released` và không PVC mới nào tự nhận lại.

PVC `Pending` thì đọc `kubectl describe pvc`. `waiting for first consumer` là bình thường khi chưa Pod nào dùng. `storageclass ... not found` là sai tên lớp.

## 7. StatefulSet cho database

*Slide trang 16 đến 18*

Mỗi Pod của StatefulSet có số thứ tự cố định, tên DNS riêng (qua Headless Service, ví dụ `shop-db-0.shop-db.shop.svc.cluster.local`) và PVC riêng tạo từ `volumeClaimTemplates`.

> [!WARNING]
> Image `postgres:18` đặt dữ liệu trong thư mục con theo phiên bản. Mount ổ vào `/var/lib/postgresql`. Mount vào `/var/lib/postgresql/data` theo hướng dẫn cũ thì Pod `CrashLoopBackOff`.

## 8. Vòng đời dữ liệu, thứ tự và mật khẩu

*Slide trang 19 đến 21*

| Hành động | PVC | Dữ liệu |
|---|---|---|
| Xóa Pod | Còn | Còn |
| Xóa StatefulSet | Còn | Còn |
| Xóa PVC, lớp Delete | Mất | Mất |
| Xóa PVC, lớp Retain | Mất | Còn trên PV `Released` |

StatefulSet tạo Pod từ 0 lên, thu nhỏ và cập nhật từ số lớn xuống. `volumeClaimTemplates` không sửa được.

`POSTGRES_PASSWORD` chỉ được đọc khi thư mục dữ liệu còn trống. Đổi Secret sau đó không đổi mật khẩu; dùng `ALTER ROLE` rồi mới cập nhật Secret.

## 9. Sao lưu và việc StatefulSet không làm

*Slide trang 22 đến 23*

PV còn đó không phải là sao lưu. Bản sao phải nằm ngoài cluster: `pg_dump`, base backup kèm WAL, hoặc `VolumeSnapshot`; và phải thử khôi phục.

StatefulSet không lo replication, failover hay backup. `replicas: 3` với image `postgres` thuần là ba database rời nhau. Cần HA thì dùng operator (ví dụ CloudNativePG) hoặc dịch vụ quản lý như RDS.

## 10. Trên EKS

*Slide trang 24 đến 26*

- Ổ EBS nằm trong một AZ, Pod dùng nó phải chạy ở AZ đó. Cần nhiều Pod nhiều AZ cùng ghi thì dùng EFS.
- Cài EBS CSI driver dạng add-on, cấp quyền bằng Pod Identity với policy `AmazonEBSCSIDriverPolicyV2`.
- Tự khai lớp `gp3`, đừng trông vào lớp mặc định. EKS Auto Mode dùng provisioner `ebs.csi.eks.amazonaws.com`.

> [!NOTE]
> Phần AWS trong bài viết theo tài liệu và chưa được chạy trên tài khoản thật.

## Những điều đáng nhớ

*Slide trang 27*

- Cấu hình nằm ngoài image. File mount tự đổi, biến môi trường cần Pod mới.
- Secret chỉ là base64. Siết RBAC, bật mã hóa, đừng commit vào Git.
- Xóa PVC lớp Delete là xóa dữ liệu. Sao lưu phải nằm ngoài cluster.
- StatefulSet chưa phải HA.

## Câu hỏi tự kiểm tra

1. Vì sao đổi ConfigMap xong mà ứng dụng vẫn đọc giá trị cũ?
2. PVC ở `Pending` với dòng `waiting for first consumer` có phải lỗi không?
3. Vì sao đổi Secret mà database vẫn dùng mật khẩu cũ?
4. Xóa StatefulSet thì dữ liệu đi đâu?

Tiếp theo: [Bài 07: Helm và AWS Load Balancer Controller](07-helm-and-aws-load-balancer.md). Thấy chỗ nào sai hoặc khó hiểu, hãy mở [issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues).
