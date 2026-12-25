# Bài 06: GitOps với Argo CD

> Xem bản trình chiếu có sơ đồ đầy đủ: [06-gitops-argo-cd.pdf](../slides/06-gitops-argo-cd.pdf) | Thực hành: [Lab & Quiz](../labs/05-06-devsecops-gitops-lab-quiz.md) | [Mục lục Module 6](../README.md)

Git ghi điều bạn muốn, một agent trong cluster lo biến nó thành sự thật. Bạn cần biết Deployment, Service và Kustomize ở mức Module 4. Phiên bản dùng trong bài là Argo CD 3.6.

## 1. Vì sao GitOps

*Slide trang 3 đến 6*

Deploy kiểu **đẩy**: CI giữ kubeconfig và chạy `kubectl apply`. Deploy kiểu **kéo**: agent trong cluster đọc Git rồi tự áp dụng; CI chỉ build image và đề nghị đổi cấu hình.

```mermaid
flowchart LR
  CI[CI: build image] -->|đẩy image| R[Registry]
  CI -->|PR đổi tag| G[Repo cấu hình]
  A[Argo CD trong cluster] -->|kéo| G
  A --> K[Deployment]
```

Bốn nguyên tắc của OpenGitOps: trạng thái mong muốn được **khai báo**, được **lưu có phiên bản**, được agent **tự kéo về**, và được **đối chiếu liên tục**.

| Câu hỏi khi có sự cố | Deploy bằng tay | GitOps |
|---|---|---|
| Production đang chạy gì? | Vào cluster mà xem | Đọc nhánh main của repo cấu hình |
| Ai đổi, lúc nào, vì sao? | Hỏi trong nhóm chat | Lịch sử commit và Pull Request |
| Dựng lại cluster đã mất? | Làm lại theo trí nhớ | Cài Argo CD, trỏ vào repo (dữ liệu vẫn phải backup) |

Chưa nên dùng khi bạn chỉ có một máy chạy Docker Compose, hoặc nhóm chưa quen Git và Kubernetes. Git hay Argo CD chết thì ứng dụng vẫn chạy, chỉ không nhận thay đổi mới. Repo cấu hình thành thứ nhạy cảm: ai merge được là deploy được.

## 2. Argo CD bên trong

*Slide trang 7 đến 12*

| Thành phần | Làm gì | Hỏng thì |
|---|---|---|
| `repo-server` | Đọc Git, sinh manifest | `ComparisonError` |
| `application-controller` | So với cluster, apply | Không sync |
| `argocd-server` | API, giao diện | Mất UI và CLI, sync vẫn chạy |

Argo CD hỏi lại Git theo chu kỳ, mặc định 120 giây cộng ngẫu nhiên tối đa 60 giây (`timeout.reconciliation` trong ConfigMap `argocd-cm`).

### Cài đặt

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
```

Để lệnh sau chạy ở một terminal riêng:

```bash
kubectl -n argocd port-forward svc/argocd-server 8443:443
```

Rồi đăng nhập:

```bash
argocd admin initial-password -n argocd
argocd login localhost:8443 --username admin --insecure
```

`--insecure` chỉ vì chứng chỉ tự ký của bản lab. Đổi mật khẩu bằng `argocd account update-password`, rồi xóa Secret `argocd-initial-admin-secret`. Argo CD 3.6 được kiểm thử với Kubernetes 1.34 đến 1.37; chỉ ba bản minor mới nhất được vá (hiện là 3.4, 3.5, 3.6).

### Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shop-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/an/shop-config
    targetRevision: main
    path: dev
  destination:
    server: https://kubernetes.default.svc
    namespace: shop-dev
  syncPolicy:
    syncOptions: [CreateNamespace=true]
```

Nguồn có thể là YAML thường, Kustomize hoặc Helm chart. Với Helm, Argo CD chỉ chạy `helm template`, nên `helm list` không thấy release. Xem trước bằng `argocd app diff shop-dev`.

## 3. Repo và môi trường

*Slide trang 13 đến 17*

Tách **repo code** và **repo cấu hình**: đổi replica không phải build lại, lịch sử deploy sạch, quyền merge vào production hẹp hơn. Ghi tag theo commit hoặc digest, đừng ghi `latest`.

Mỗi môi trường là một **thư mục** (overlay), không phải một nhánh:

```yaml
resources: [../base]
images:
  - name: ghcr.io/an/shop-api
    newTag: sha-4f2a9c1
replicas:
  - name: shop-api
    count: 3
```

Promote là chép một dòng tag sang overlay kế, qua Pull Request.

CI mở PR vào repo cấu hình bằng lệnh `kustomize edit set image` rồi `gh pr create`. `GITHUB_TOKEN` không ghi được repo khác, nên cần token fine-grained hoặc GitHub App chỉ ghi được `shop-config`.

**ApplicationSet** sinh nhiều Application từ một khuôn và một danh sách. **App of apps** là một Application trỏ vào thư mục chứa các Application khác.

## 4. Vận hành an toàn

*Slide trang 18 đến 28*

### Sync và Health

| Sync | Health | Nghĩa là |
|---|---|---|
| Synced | Healthy | Ổn |
| Synced | Progressing, Degraded | Đúng như Git, nhưng Git sai |
| OutOfSync | Healthy | Đang chạy tốt, chưa theo Git |

```bash
argocd app get shop-dev
argocd app wait shop-dev --health --timeout 120
```

### Tự động từng nấc

| Nấc | Hành vi |
|---|---|
| Manual | Chỉ báo OutOfSync |
| `automated` | Tự apply khi Git đổi |
| thêm `prune` | Xóa cả tài nguyên đã bỏ khỏi Git |
| thêm `selfHeal` | Sửa tay trên cluster bị đưa về như Git |

Đang dùng HPA thì bỏ `replicas` khỏi manifest, kẻo hai bên giành nhau.

### Hook, wave, lùi bản

Hook `PreSync` chạy trước (ví dụ migrate database), wave (`argocd.argoproj.io/sync-wave`) xếp thứ tự, `PostSync` chạy sau. `PreSync` hỏng thì bản cũ còn nguyên.

> [!WARNING]
> Hook chạy khi có một lần sync đầy đủ. Chỉ sửa file hook thì Application không thành OutOfSync, và sync một phần (selfHeal thường là vậy) bỏ qua hook.

Lùi bản bằng Git:

```bash
git revert --no-edit HEAD
git push
argocd app get shop-dev --refresh
```

`argocd app rollback` bị từ chối khi auto-sync đang bật, và Git vẫn giữ bản lỗi. Revert không đưa dữ liệu về.

Webhook tới `/api/webhook` giúp phản ứng trong vài giây; giữ polling làm lưới đỡ.

### Secret và phân quyền

| Cách | Ý chính |
|---|---|
| Sealed Secrets | Commit bản đã mã hóa, controller trong cluster giải mã |
| SOPS | Mã hóa giá trị trong file, Argo CD cần plugin |
| External Secrets | Git chỉ ghi tên, giá trị ở Secrets Manager hoặc Vault |

Secret của Kubernetes chỉ là base64. **AppProject** giới hạn repo nguồn, namespace đích và loại tài nguyên; project `default` cho phép mọi thứ.

### Gỡ lỗi và canary

| Bạn thấy | Thường do |
|---|---|
| `ComparisonError` | Sai URL, nhánh, thư mục; YAML hỏng |
| Synced nhưng Degraded | Image sai tag, app chết, probe sai |
| Commit mà không đổi | Chưa tới chu kỳ, chưa bật auto-sync, push sai nhánh |

Muốn canary tự tăng dần và tự lùi theo số đo, thêm **Argo Rollouts**. Rolling update của Deployment đã đủ cho phần lớn dịch vụ nhỏ.

## Những điều đáng nhớ

1. **Git là điều mong muốn.** Muốn đổi cluster thì đổi Git.
2. **CI dừng ở đề nghị.** Mở PR đổi tag, không cầm kubeconfig.
3. **Synced chưa phải ổn.** Đọc cả Health.
4. **Tự động có chừng mực.** prune và selfHeal mạnh tay, secret không nằm trần trong Git.

## Câu hỏi tự kiểm tra

1. Vì sao image sai tag vẫn hiện Synced?
2. Đã bật auto-sync thì lùi bản bằng cách nào?
3. Vì sao mỗi môi trường nên là một thư mục?

**Tiếp theo:** làm Lab 3 trong [Lab & Quiz](../labs/05-06-devsecops-gitops-lab-quiz.md), rồi sang Module 7 về Observability.

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues).
