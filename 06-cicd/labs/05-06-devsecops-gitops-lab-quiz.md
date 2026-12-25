# Lab & Quiz: DevSecOps và GitOps, Bài 05 và 06

> Bản in khổ A4: [05-06-devsecops-gitops-lab-quiz.pdf](05-06-devsecops-gitops-lab-quiz.pdf) | Xem lại bài giảng: [Bài 05](../notes/05-advanced-pipelines-devsecops.md), [Bài 06](../notes/06-gitops-argo-cd.md)

Ba lab: dựng cổng kiểm tra bảo mật cho `shop-api`, tạo SBOM và ký image, rồi deploy kiểu GitOps bằng Argo CD. Tất cả chạy trên lab01, không cần tài khoản GitHub hay AWS.

| Phần | Nội dung | Thời gian | Cần gì |
|---|---|---|---|
| Lab 1 | Quét secret, mã nguồn, thư viện, cấu hình, image. Vá và đặt cổng chặn | 75 phút | lab01 có Docker |
| Lab 2 | SBOM, ký và kiểm chữ ký image bằng cosign | 40 phút | Xong Lab 1 |
| Lab 3 | Argo CD trên cluster kind: sync, tự sửa, lùi bản, hook | 90 phút | Còn trống khoảng 2 GB RAM |
| Quiz | 14 câu tình huống | 20 phút | |

> [!NOTE]
> Lệnh Docker viết không có `sudo`. Nếu user của bạn chưa trong nhóm `docker`, chạy `sudo usermod -aG docker $USER` rồi đăng nhập lại. Số CVE bạn thấy sẽ khác bài: cơ sở dữ liệu lỗ hổng đổi hằng ngày.

## Lab 1. Cổng kiểm tra cho shop-api

**Mục tiêu:** chạy năm lớp quét, đọc kết quả, vá, và gói thành một script trả mã 0 hoặc 1 để pipeline dùng làm cổng.

### Chuẩn bị

- [ ] lab01 (Ubuntu 26.04) có Docker Engine, `git`, `curl`, `python3-venv`, `openssl`.
- [ ] Port 8080 còn trống.
- [ ] Đã xem Bài 05.

### Các bước

#### Bước 1. Cài công cụ đúng phiên bản

```bash
mkdir -p ~/devsecops
cd ~/devsecops
```

Ghi script sau vào thư mục đó.

File `cai-cong-cu.sh`:

```bash
#!/usr/bin/env bash
# Tải đúng phiên bản công cụ quét, đối chiếu checksum, đặt vào ~/bin
set -euo pipefail
case $(uname -m) in
  x86_64) G=x64 T=64bit C=amd64 ;;
  aarch64) G=arm64 T=ARM64 C=arm64 ;;
  *) echo "Kiến trúc chưa hỗ trợ: $(uname -m)" && exit 1 ;;
esac
GH=https://github.com
mkdir -p "$HOME/bin"
tam=$(mktemp -d)
cd "$tam"
tai() { curl -sSfLO --retry 3 "$1"; }

u=$GH/gitleaks/gitleaks/releases/download/v8.30.1
tai "$u/gitleaks_8.30.1_linux_$G.tar.gz"
tai "$u/gitleaks_8.30.1_checksums.txt"
sha256sum -c --ignore-missing gitleaks_8.30.1_checksums.txt
tar -xzf "gitleaks_8.30.1_linux_$G.tar.gz" -C "$HOME/bin" gitleaks

u=$GH/aquasecurity/trivy/releases/download/v0.77.0
tai "$u/trivy_0.77.0_Linux-$T.tar.gz"
tai "$u/trivy_0.77.0_checksums.txt"
sha256sum -c --ignore-missing trivy_0.77.0_checksums.txt
tar -xzf "trivy_0.77.0_Linux-$T.tar.gz" -C "$HOME/bin" trivy

u=$GH/sigstore/cosign/releases/download/v3.1.7
tai "$u/cosign-linux-$C"
tai "$u/cosign_checksums.txt"
sha256sum -c --ignore-missing cosign_checksums.txt
install -m 755 "cosign-linux-$C" "$HOME/bin/cosign"

python3 -m venv "$HOME/venv-quet"
"$HOME/venv-quet/bin/pip" install -q bandit==1.9.4
ln -sf "$HOME/venv-quet/bin/bandit" "$HOME/bin/bandit"
rm -rf "$tam"
if [ -n "${GITHUB_PATH:-}" ]; then echo "$HOME/bin" >>"$GITHUB_PATH"; fi
echo "Xong. Công cụ nằm ở $HOME/bin"
```

```bash
bash cai-cong-cu.sh
export PATH="$HOME/bin:$PATH"
```

Mỗi file tải về phải in `OK` trước khi được cài. Dòng nào báo `FAILED` thì dừng, không chạy file đó.

#### Bước 2. Viết ứng dụng có lỗi

Bản tập này của `shop-api` tìm sản phẩm theo tên, và cố ý viết ẩu.

File `app.py`:

```python
"""shop-api bản tập: tìm sản phẩm trong SQLite, cố ý có lỗ hổng."""
import json
import sqlite3
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, urlparse

import yaml

with open("products.yaml", encoding="utf-8") as f:
    SAN_PHAM = yaml.safe_load(f)

DB = sqlite3.connect(":memory:", check_same_thread=False)
DB.execute("CREATE TABLE products (name TEXT, price INTEGER, hidden INTEGER)")
DB.executemany("INSERT INTO products VALUES (:name, :price, :hidden)", SAN_PHAM)


def tim(ten):
    cau_lenh = f"SELECT name, price FROM products WHERE hidden = 0 AND name LIKE '%{ten}%'"
    return [{"name": n, "price": p} for n, p in DB.execute(cau_lenh)]


class Shop(BaseHTTPRequestHandler):
    def do_GET(self):
        url = urlparse(self.path)
        if url.path == "/health":
            ma, du_lieu = 200, {"status": "ok"}
        elif url.path == "/products":
            ten = parse_qs(url.query).get("name", [""])[0]
            ma, du_lieu = 200, tim(ten)
        else:
            ma, du_lieu = 404, {"error": "not found"}
        noi_dung = json.dumps(du_lieu, ensure_ascii=False).encode() + b"\n"
        self.send_response(ma)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.end_headers()
        self.wfile.write(noi_dung)


if __name__ == "__main__":
    ThreadingHTTPServer(("0.0.0.0", 8080), Shop).serve_forever()
```

File `products.yaml`:

```yaml
- {name: "Áo thun", price: 150000, hidden: 0}
- {name: "Giày", price: 890000, hidden: 0}
- {name: "Hàng chưa công bố", price: 1, hidden: 1}
```

File `requirements.txt`:

```text
PyYAML==5.3.1
```

File `Dockerfile`:

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py products.yaml ./
EXPOSE 8080
CMD ["python", "app.py"]
```

File `.gitignore`:

```text
.venv/
*.tar
*.json
*.key
```

#### Bước 3. Commit, kèm một token giả

Token được sinh ngẫu nhiên trên máy bạn, chỉ có hình dạng giống token GitHub, không mở được gì. Commit thứ hai xóa file đi.

```bash
git init -b main
printf 'GITHUB_TOKEN = "ghp_%s"\n' "$(openssl rand -hex 18)" > config.py
git add .
git commit -m "feat: shop-api tìm sản phẩm"
git rm -q config.py
git commit -m "chore: bỏ token"
```

#### Bước 4. Viết cổng kiểm tra và chạy

File `kiem-tra.sh`:

```bash
#!/usr/bin/env bash
# Cổng kiểm tra: chạy đủ các bước rồi mới kết luận, mã 0 là được đi tiếp
set -uo pipefail
cd "$(dirname "$0")" || exit 1
hong=()
chay() {
  local ten=$1
  shift
  echo "== $ten"
  "$@" || hong+=("$ten")
}

chay secret gitleaks git --redact --no-banner .
chay sast bandit -q app.py
chay thu-vien trivy fs -q --scanners vuln --severity HIGH,CRITICAL --exit-code 1 .
chay cau-hinh trivy config -q --severity HIGH,CRITICAL --exit-code 1 .
if docker build -q -t shop-api:lab . && docker save shop-api:lab > image.tar; then
  chay image trivy image -q --input image.tar --severity HIGH,CRITICAL \
    --ignore-unfixed --exit-code 1
else
  hong+=(build)
fi

if ((${#hong[@]})); then
  echo "CHẶN: ${hong[*]}"
  exit 1
fi
echo "ĐẠT: được đi tiếp"
```

```bash
chmod +x kiem-tra.sh
./kiem-tra.sh
```

Lần đầu Trivy tải cơ sở dữ liệu lỗ hổng nên lâu hơn. Dòng cuối phải là:

```text
CHẶN: secret sast thu-vien cau-hinh image
```

Kéo lên đọc từng khối. Bạn sẽ thấy các phát hiện sau (lúc biên soạn, tháng 12/2026):

| Lớp | Phát hiện |
|---|---|
| secret | `leaks found: 1`, dù `config.py` đã bị xóa |
| sast | `B608` (SQL injection) và `B104` (nghe mọi địa chỉ) |
| thu-vien | PyYAML 5.3.1, `CVE-2020-14343`, CRITICAL, bản sửa 5.4 |
| cau-hinh | `DS-0002`: chạy bằng root |
| image | PyYAML và `setuptools` 70.3.0 (đi kèm trong `pip`) |

#### Bước 5. Khai thác lỗ SQL injection

```bash
docker run -d --name shop-lab -p 127.0.0.1:8080:8080 shop-api:lab
sleep 2   # chờ ứng dụng mở port
curl -G http://127.0.0.1:8080/products --data-urlencode "name=' OR 1=1 --"
```

```text
[{"name": "Áo thun", "price": 150000}, {"name": "Giày", "price": 890000}, {"name": "Hàng chưa công bố", "price": 1}]
```

Sản phẩm ẩn đã lộ. Dọn container:

```bash
docker rm -f shop-lab
```

#### Bước 6. Vá code, thư viện và Dockerfile

Ba lệnh `sed` đổi câu lệnh SQL sang tham số `?` và ghi chú cho cảnh báo cố ý:

```bash
sed -i 's/cau_lenh = f"/cau_lenh = "/; s/LIKE .%{ten}%./LIKE ?/' app.py
sed -i 's/DB.execute(cau_lenh)]/DB.execute(cau_lenh, (f"%{ten}%",))]/' app.py
sed -i 's/serve_forever()$/serve_forever()  # nosec B104/' app.py
echo "PyYAML==6.0.5" > requirements.txt
```

Ghi đè Dockerfile:

File `Dockerfile`:

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
    && pip uninstall -y pip
COPY app.py products.yaml ./
USER 10001
EXPOSE 8080
CMD ["python", "app.py"]
```

```bash
git commit -am "fix: vá truy vấn, nâng PyYAML, chạy non-root"
./kiem-tra.sh
```

```text
CHẶN: secret
```

Bốn lớp đã đạt. Lớp còn lại đỏ vì token vẫn nằm trong lịch sử Git.

#### Bước 7. Xử lý token trong lịch sử

Với token thật, việc đầu tiên là **thu hồi** nó. Token của lab là giả, nên bạn chỉ cần ghi nhận phát hiện đã xử lý:

```bash
gitleaks git --redact --no-banner -v .
```

```bash
gitleaks git --redact --no-banner -v . | sed -n "s/^Fingerprint: *//p" > .gitleaksignore
cat .gitleaksignore
git add .gitleaksignore
git commit -m "chore: ghi nhận token lab đã thu hồi"
./kiem-tra.sh
```

```text
ĐẠT: được đi tiếp
```

> [!WARNING]
> Lệnh trên ghi **mọi** phát hiện vào danh sách bỏ qua. Ngoài đời, thêm từng dòng một, sau khi đã thu hồi đúng secret đó.

#### Bước 8. Thử một ngoại lệ có hạn

Làm trong thư mục riêng để không đụng vào repo:

```bash
mkdir -p ~/ngoai-le
cd ~/ngoai-le
echo "PyYAML==5.3.1" > requirements.txt
printf 'vulnerabilities:\n  - id: CVE-2020-14343\n    expired_at: 2099-01-31\n    statement: "Chỉ dùng safe_load"\n' > .trivyignore.yaml
trivy fs --severity HIGH,CRITICAL --exit-code 1 --ignorefile .trivyignore.yaml .
```

Lệnh thoát mã 0. Đổi ngày về quá khứ rồi chạy lại:

```bash
sed -i 's/2099-01-31/2020-01-31/' .trivyignore.yaml
trivy fs --severity HIGH,CRITICAL --exit-code 1 --ignorefile .trivyignore.yaml .
cd ~/devsecops
```

Cảnh báo CRITICAL quay lại và mã thoát là 1.

### Nếu bị vướng

| Triệu chứng | Cách xử lý |
|---|---|
| `gitleaks: command not found` | Chạy lại `export PATH="$HOME/bin:$PATH"` trong terminal mới |
| `ensurepip is not available` | `sudo apt install python3-venv`, chạy lại script |
| Trivy không tải được cơ sở dữ liệu | Kiểm tra mạng, đợi vài phút rồi chạy lại |
| `permission denied` ở `docker.sock` | Thêm user vào nhóm `docker`, đăng nhập lại |
| `sast` vẫn đỏ sau khi sửa | Mở `app.py`, kiểm tra `cau_lenh` không còn chữ `f` và có dấu `?` |
| `port is already allocated` | Đổi `-p 127.0.0.1:8081:8080` và gọi port 8081 |
| `nothing to commit` sau bước 6 | Một lệnh `sed` không khớp, xem lại `git diff` |

### Tự kiểm tra

- [ ] `./kiem-tra.sh; echo $?` in ra `0`.
- [ ] Gọi lại payload ở bước 5 trên image mới trả về `[]`.
- [ ] Nói được vì sao xóa `config.py` chưa làm lớp `secret` xanh.

## Lab 2. SBOM và chữ ký image

**Mục tiêu:** tạo SBOM từ image của Lab 1, ký theo digest, kiểm chữ ký, và thấy image bị tráo dưới cùng một tag thì không qua được.

### Chuẩn bị

- [ ] Xong Lab 1, đang ở `~/devsecops`, có `image.tar`.
- [ ] Port 5067 còn trống.

### Các bước

#### Bước 1. Tạo và đọc SBOM

```bash
trivy image --input image.tar --format cyclonedx --output sbom.cdx.json
python3 -c 'import json;d=json.load(open("sbom.cdx.json"));print(d["bomFormat"],d["specVersion"],len(d["components"]))'
trivy sbom sbom.cdx.json
```

Lúc biên soạn, dòng thứ hai in `CycloneDX 1.7 89`. Lệnh thứ ba quét lỗ hổng chỉ từ file SBOM, không cần image.

#### Bước 2. Dựng registry trên máy và đẩy image

```bash
docker run -d --name lab-reg -p 127.0.0.1:5067:5000 registry:3
sleep 3   # chờ registry mở port
docker tag shop-api:lab localhost:5067/shop-api:1.0
docker push localhost:5067/shop-api:1.0
D=$(docker inspect --format '{{range .RepoDigests}}{{println .}}{{end}}' localhost:5067/shop-api:1.0 | grep ^localhost:5067)
echo "$D"
```

`$D` có dạng `localhost:5067/shop-api@sha256:...`. Từ đây mọi lệnh ký và kiểm đều dùng digest.

#### Bước 3. Tạo khóa và ký

Lab không dùng kiểu keyless, và không ghi gì lên sổ công khai. File cấu hình ký dưới đây không khai dịch vụ nào.

```bash
export COSIGN_PASSWORD=chi-dung-cho-lab
cosign generate-key-pair
cosign signing-config create --out khong-log.json
cosign sign --yes --key cosign.key --signing-config khong-log.json "$D"
```

`cosign.key` là khóa riêng. `.gitignore` đã chặn `*.key`; đừng bỏ dòng đó.

#### Bước 4. Kiểm chữ ký và gắn SBOM

```bash
cosign verify --key cosign.pub --rekor-threshold=0 "$D"
cosign attest --yes --key cosign.key --signing-config khong-log.json --type cyclonedx --predicate sbom.cdx.json "$D"
cosign verify-attestation --key cosign.pub --rekor-threshold=0 --type cyclonedx "$D" > att.json
cosign tree "$D"
```

Lệnh `verify` in `The signatures were verified against the specified public key`. Lệnh `tree` liệt kê hai thứ gắn với image: chữ ký và bản SBOM. `--rekor-threshold=0` bỏ việc kiểm sổ công khai, vì ta không ghi vào đó.

#### Bước 5. Tráo image dưới cùng một tag

```bash
printf 'FROM localhost:5067/shop-api:1.0\nENV LA=1\n' | docker build -t localhost:5067/shop-api:1.0 -
docker push localhost:5067/shop-api:1.0
cosign verify --key cosign.pub --rekor-threshold=0 localhost:5067/shop-api:1.0
```

```text
Error: no signatures found
```

Tag `1.0` giờ trỏ sang image khác, không ai ký. Digest cũ thì vẫn qua:

```bash
cosign verify --key cosign.pub --rekor-threshold=0 "$D"
```

### Nếu bị vướng

| Triệu chứng | Cách xử lý |
|---|---|
| `UNAUTHORIZED` từ `index.docker.io` | `$D` thiếu `localhost:5067/`. Chạy lại lệnh lấy digest |
| `docker push` báo `EOF` | Registry chưa kịp mở: chạy lại `docker push` rồi lệnh lấy digest |
| `connection refused` ở port 5067 | `docker start lab-reg` |
| Hỏi mật khẩu khóa | Chưa `export COSIGN_PASSWORD` trong terminal này |
| `cosign.key already exists` | Xóa `cosign.key`, `cosign.pub` rồi tạo lại |
| Cảnh báo cờ `deprecated` | Bạn đang dùng cờ cũ từ tài liệu khác, chép đúng lệnh ở đây |

### Tự kiểm tra

- [ ] Giải thích được vì sao ký theo digest chứ không theo tag.
- [ ] Nói được SBOM giúp gì khi tháng sau có CVE mới.

### Dọn dẹp

```bash
docker rm -f lab-reg
rm -f cosign.key cosign.pub khong-log.json att.json image.tar
```

## Lab 3. GitOps với Argo CD

**Mục tiêu:** deploy `shop-api` lên cluster kind chỉ bằng commit, thấy Argo CD tự sửa sai lệch, lùi bản bằng `git revert` và chặn một bản bằng hook PreSync.

Repo Git nằm ngay trên lab01 và được phục vụ bằng `git daemon`, nên mỗi lần `git commit` là Argo CD thấy được, không cần push. `git daemon` không có đăng nhập: chỉ dùng cho lab.

### Chuẩn bị

- [ ] lab01 có Docker, `kubectl`, còn trống khoảng 2 GB RAM (`free -h`).
- [ ] Port 8443 và 8089 còn trống.
- [ ] Đã xem Bài 06.

### Các bước

#### Bước 1. Cài kind và CLI argocd

```bash
mkdir -p ~/gitops/app ~/gitops/shop-config/base ~/gitops/shop-config/dev ~/bin
export PATH="$HOME/bin:$PATH"
cd /tmp
ARCH=$(dpkg --print-architecture)
curl -sSfLO https://github.com/kubernetes-sigs/kind/releases/download/v0.33.0/kind-linux-$ARCH
curl -sSfLO https://github.com/kubernetes-sigs/kind/releases/download/v0.33.0/kind-linux-$ARCH.sha256sum
sha256sum -c kind-linux-$ARCH.sha256sum && install -m 755 kind-linux-$ARCH ~/bin/kind
curl -sSfLO https://github.com/argoproj/argo-cd/releases/download/v3.6.7/argocd-linux-$ARCH
curl -sSfLO https://github.com/argoproj/argo-cd/releases/download/v3.6.7/cli_checksums.txt
sha256sum -c --ignore-missing cli_checksums.txt && install -m 755 argocd-linux-$ARCH ~/bin/argocd
```

#### Bước 2. Tạo cluster và cài Argo CD

```bash
kind create cluster --name gitops --image kindest/node:v1.37.0
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
kubectl -n argocd scale deploy argocd-dex-server argocd-notifications-controller argocd-applicationset-controller --replicas=0
kubectl -n argocd wait --for=condition=Available deploy/argocd-server deploy/argocd-repo-server deploy/argocd-redis --timeout=600s
kubectl -n argocd rollout status sts/argocd-application-controller --timeout=300s
```

Ba thành phần được tắt để đỡ RAM. Image tải lần đầu có thể mất vài phút.

#### Bước 3. Build hai bản shop-api

```bash
cd ~/gitops/app
```

File `app.py`:

```python
import json
import os
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

VERSION = os.environ.get("APP_VERSION", "dev")
PRODUCTS = [{"id": 1, "name": "Áo thun", "price": 150000}]


class Shop(BaseHTTPRequestHandler):
    def do_GET(self):
        du_lieu = {"/health": {"status": "ok", "version": VERSION},
                   "/products": PRODUCTS}.get(self.path)
        self.send_response(200 if du_lieu is not None else 404)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.end_headers()
        self.wfile.write(json.dumps(du_lieu, ensure_ascii=False).encode() + b"\n")


ThreadingHTTPServer(("0.0.0.0", 8080), Shop).serve_forever()
```

File `Dockerfile`:

```dockerfile
FROM python:3.14-alpine
WORKDIR /app
COPY app.py .
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
USER 10001
EXPOSE 8080
CMD ["python", "app.py"]
```

```bash
docker build -t shop-api:gitops-1 --build-arg APP_VERSION=1.0 .
docker build -t shop-api:gitops-2 --build-arg APP_VERSION=2.0 .
kind load docker-image shop-api:gitops-1 shop-api:gitops-2 --name gitops
```

#### Bước 4. Viết repo cấu hình

```bash
cd ~/gitops/shop-config
```

File `base/deployment.yaml`:

```yaml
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
        - name: shop-api
          image: shop-api:gitops-1
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet: {path: /health, port: 8080}
          resources:
            requests: {cpu: 20m, memory: 32Mi}
            limits: {memory: 128Mi}
```

File `base/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: shop-api
spec:
  selector: {app: shop-api}
  ports:
    - port: 80
      targetPort: 8080
```

File `base/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
```

File `dev/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../base
images:
  - name: shop-api
    newTag: gitops-1
```

```bash
git init -b main
git add .
git commit -m "dev: shop-api gitops-1"
```

#### Bước 5. Phục vụ repo và đăng nhập Argo CD

```bash
GW=$(docker network inspect kind -f '{{range .IPAM.Config}}{{println .Gateway}}{{end}}' | grep -v : | grep .)
git daemon --base-path="$HOME/gitops" --export-all --reuseaddr --listen="$GW" --detach --pid-file="$HOME/gitops/daemon.pid"
git ls-remote git://$GW/shop-config
```

`GW` là địa chỉ của lab01 nhìn từ trong cluster. Mở **terminal thứ hai** và để lệnh này chạy:

```bash
kubectl -n argocd port-forward svc/argocd-server 8443:443
```

Quay lại terminal đầu:

```bash
argocd login localhost:8443 --username admin --password "$(argocd admin initial-password -n argocd | head -n 1)" --insecure
```

```text
'admin:login' logged in successfully
```

Trình duyệt trên lab01 mở được giao diện ở `https://localhost:8443` (chứng chỉ tự ký).

#### Bước 6. Tạo Application và sync tay

```bash
cd ~/gitops
```

File `shop-dev.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shop-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: git://GATEWAY/shop-config
    targetRevision: main
    path: dev
  destination:
    server: https://kubernetes.default.svc
    namespace: shop-dev
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
```

```bash
sed "s/GATEWAY/$GW/" shop-dev.yaml | kubectl apply -f -
argocd app get shop-dev --refresh
```

Bạn thấy `Sync Status: OutOfSync`, `Health Status: Missing`: Git có, cluster chưa có.

```bash
argocd app sync shop-dev
argocd app wait shop-dev --health --timeout 180
kubectl -n shop-dev port-forward svc/shop-api 8089:80 >/dev/null &
sleep 3
curl http://127.0.0.1:8089/health
kill %1
```

```text
{"status": "ok", "version": "1.0"}
```

#### Bước 7. Bật auto-sync, đổi bản bằng commit

```bash
argocd app set shop-dev --sync-policy automated --auto-prune --self-heal
cd ~/gitops/shop-config
sed -i 's/newTag: gitops-1/newTag: gitops-2/' dev/kustomization.yaml
git commit -am "dev: shop-api gitops-2"
argocd app get shop-dev --refresh
argocd app wait shop-dev --sync --health --timeout 180
```

Gọi `/health` như bước 6, giờ `version` là `2.0`. Bạn không gõ lệnh deploy nào.

#### Bước 8. Sửa tay và xem selfHeal

```bash
kubectl -n shop-dev scale deploy shop-api --replicas=3
sleep 10
kubectl -n shop-dev get deploy shop-api
```

Cột `READY` trở về `1/1`.

#### Bước 9. Lùi bản

```bash
git revert --no-edit HEAD
argocd app get shop-dev --refresh
argocd app wait shop-dev --sync --health --timeout 180
```

`/health` báo lại `1.0`, và `git log --oneline` ghi rõ lần lùi.

#### Bước 10. Đẩy một tag không tồn tại

```bash
sed -i 's/newTag: gitops-1/newTag: gitops-9/' dev/kustomization.yaml
git commit -am "dev: tag sai"
argocd app get shop-dev --refresh
sleep 30
argocd app get shop-dev
kubectl -n shop-dev get pods
```

Application báo `Synced` mà `Progressing`: cluster đúng như Git, nhưng Pod mới `ImagePullBackOff`. Pod cũ vẫn phục vụ. Thử lùi bằng lệnh của Argo CD:

```bash
argocd app rollback shop-dev 1
```

Lệnh bị từ chối với `rollback cannot be initiated when auto-sync is enabled`. Lùi đúng cách:

```bash
git revert --no-edit HEAD
argocd app get shop-dev --refresh
argocd app wait shop-dev --sync --health --timeout 180
```

#### Bước 11. Chặn một bản bằng hook PreSync

Chuyển về sync tay để nhìn rõ từng bước:

```bash
argocd app set shop-dev --sync-policy manual
```

File `base/kiem-tra-job.yaml`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: kiem-tra-truoc
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: kiem-tra
          image: shop-api:gitops-1
          command: ["python", "-c", "print('database sẵn sàng')"]
```

Thêm Job vào danh sách, cho nó hỏng, và cùng commit đó đổi sang bản 2:

```bash
echo "  - kiem-tra-job.yaml" >> base/kustomization.yaml
sed -i "s/print('database sẵn sàng')/raise SystemExit('database chưa sẵn sàng')/" base/kiem-tra-job.yaml
sed -i 's/newTag: gitops-1/newTag: gitops-2/' dev/kustomization.yaml
git add -A
git commit -m "dev: gitops-2, kiểm tra trước hỏng"
argocd app get shop-dev --refresh
argocd app sync shop-dev
kubectl -n shop-dev logs job/kiem-tra-truoc
```

Sync kết thúc với `Phase: Failed`, Job `PreSync` báo `Failed`, log in `database chưa sẵn sàng`. Deployment không bị đụng tới: `/health` vẫn trả `1.0`. Sửa Job và sync lại:

```bash
sed -i "s/raise SystemExit('database chưa sẵn sàng')/print('database sẵn sàng')/" base/kiem-tra-job.yaml
git commit -am "dev: kiểm tra đạt"
argocd app get shop-dev --refresh
argocd app sync shop-dev
argocd app history shop-dev
```

Job chạy đạt, rồi Deployment mới đổi. `/health` trả `2.0`.

### Nếu bị vướng

| Triệu chứng | Cách xử lý |
|---|---|
| Pod Argo CD `Pending` hoặc khởi động lại liên tục | Thiếu RAM. Đóng bớt container khác |
| Pod trong kind báo `too many open files` | `sudo sysctl fs.inotify.max_user_instances=512` rồi tạo lại cluster |
| `ComparisonError` và `connection refused` | `git daemon` đã tắt, hoặc `GW` sai. Chạy lại bước 5 |
| `ComparisonError` và `MalformedYAMLError` | Một file YAML hỏng. Argo CD giữ nguyên bản đang chạy |
| `argocd` báo `connection refused` ở 8443 | Lệnh `port-forward` ở terminal thứ hai đã dừng |
| Commit rồi mà chưa đổi | `argocd app get shop-dev --refresh`, hoặc đợi vài phút |
| `ErrImageNeverPull` hoặc `ImagePullBackOff` ở bản đúng | Chưa `kind load docker-image` đúng cluster |

### Tự kiểm tra

- [ ] Đổi phiên bản mà không chạy `kubectl apply` hay `kubectl set image`.
- [ ] Nói được vì sao tag sai vẫn `Synced`.
- [ ] Nói được hook `PreSync` hỏng thì bản cũ ra sao.

### Dọn dẹp

Dừng `port-forward` ở terminal thứ hai bằng Ctrl+C, rồi:

```bash
kill "$(cat ~/gitops/daemon.pid)"
kind delete cluster --name gitops
docker rmi shop-api:gitops-1 shop-api:gitops-2
```

## Quiz

14 câu, mỗi bài 7 câu. Chọn đáp án trước rồi mới mở phần giải thích.

### Câu 1

Một PR thêm token vào `config.py`, bạn nhắc và người đó xóa file ở commit sau. Việc cần làm đầu tiên là gì?

- **A.** Merge bằng squash để commit cũ biến mất
- **B.** Thu hồi token và cấp token mới
- **C.** Thêm `config.py` vào `.gitignore`
- **D.** Ghi fingerprint vào `.gitleaksignore`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Token đã nằm trong lịch sử và có thể đã bị đọc. Chỉ thu hồi mới làm nó vô dụng; những việc còn lại làm sau. ([Bài 05 trang 7](../slides/05-advanced-pipelines-devsecops.pdf))

</details>

### Câu 2

SAST của dự án xanh, nhưng tuần sau phát hiện ứng dụng dính một CVE của thư viện YAML. Lớp nào đã thiếu?

- **A.** DAST ở môi trường production
- **B.** Lint
- **C.** SCA, quét thư viện phụ thuộc
- **D.** Review code

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** SAST đọc code bạn viết. Lỗ hổng đã công bố của thư viện được tìm bằng cách kê thành phần rồi đối chiếu CVE. ([Bài 05 trang 5](../slides/05-advanced-pipelines-devsecops.pdf))

</details>

### Câu 3

Bật cổng chặn HIGH trên image thì mọi PR đỏ vì 53 lỗ hổng Debian chưa ai vá. Cách xử lý hợp lý?

- **A.** Chặn lỗi đã có bản sửa, xem định kỳ phần còn lại
- **B.** Đặt `continue-on-error: true` cho job quét
- **C.** Tắt quét image, chỉ quét file khai thư viện
- **D.** Ghi cả 53 CVE vào file bỏ qua, không đặt ngày hết hạn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** `--ignore-unfixed` giữ cổng có nghĩa: đỏ là có việc làm được. Hai cách tắt hẳn làm mất luôn lỗi sửa được. ([Bài 05 trang 11](../slides/05-advanced-pipelines-devsecops.pdf))

</details>

### Câu 4

Ngoại lệ trong `.trivyignore.yaml` nên có gì để không bị quên?

- **A.** Tên người phát hiện ra lỗ hổng
- **B.** Mức CVSS đã bị hạ xuống LOW cho dễ qua
- **C.** Số dòng code bị ảnh hưởng
- **D.** Lý do và ngày hết hạn `expired_at`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Qua ngày hết hạn, cảnh báo tự quay lại nên có người phải xem. Lý do giúp người sau biết vì sao từng chấp nhận. ([Bài 05 trang 16](../slides/05-advanced-pipelines-devsecops.pdf))

</details>

### Câu 5

Pipeline gọi một action quét theo tag `@v1`. Sau vụ kiểu Trivy 03/2026, sửa gì có tác dụng nhất?

- **A.** Chạy job quét trên máy macOS
- **B.** Ghim action theo SHA đầy đủ của commit
- **C.** Đổi tên secret thường xuyên nhưng giữ tag
- **D.** Thêm `timeout-minutes` ngắn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Tag có thể bị dời sang mã độc mà workflow không đổi dòng nào. SHA trỏ đúng một commit đã xem. ([Bài 05 trang 19](../slides/05-advanced-pipelines-devsecops.pdf))

</details>

### Câu 6

Cluster chỉ cho chạy image “có chữ ký cosign”. Kẻ xấu vẫn đưa được image của họ vào. Vì sao?

- **A.** Chữ ký bị mất khi image được kéo về node
- **B.** Cosign không ký được theo digest
- **C.** Luật không kiểm danh tính người ký
- **D.** Image phải ký hai lần mới có hiệu lực

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Ai cũng ký được image của mình. Phải kiểm đúng khóa, hoặc đúng danh tính workflow và nơi cấp danh tính. ([Bài 05 trang 22](../slides/05-advanced-pipelines-devsecops.pdf))

</details>

### Câu 7

Image đã quét và test ở staging. Để lên production, nên làm gì?

- **A.** Đưa đúng digest đó sang production
- **B.** Build lại từ cùng commit cho chắc
- **C.** Gắn tag `latest` rồi để production tự kéo về
- **D.** Chép mã nguồn lên máy production và build tại chỗ

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Build lại có thể ra nội dung khác (base image, thư viện mới), tức là thứ chưa được test. Digest là chính nội dung đã test. ([Bài 05 trang 25](../slides/05-advanced-pipelines-devsecops.pdf))

</details>

### Câu 8

Với GitOps, hệ thống CI cần quyền gì để đưa bản mới lên cluster?

- **A.** Kubeconfig quyền admin của cluster production
- **B.** Quyền SSH vào các node
- **C.** Token đăng nhập `argocd-server` có quyền sync
- **D.** Quyền đề nghị sửa repo cấu hình

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** CI build image rồi mở PR đổi tag. Agent trong cluster tự kéo về, nên CI không cần chạm vào cluster. ([Bài 06 trang 4](../slides/06-gitops-argo-cd.pdf))

</details>

### Câu 9

Application hiện `Synced` nhưng `Progressing` mãi, Pod mới `ImagePullBackOff`. Nghĩa là gì?

- **A.** Argo CD chưa đọc được commit mới
- **B.** Cluster đúng như Git, nhưng Git ghi sai
- **C.** Ai đó sửa tay trên cluster
- **D.** Cần bật selfHeal để tự sửa tag

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Synced chỉ nói cluster giống Git. Tag không tồn tại thì giống Git mà vẫn không chạy. Sửa bằng commit mới hoặc revert. ([Bài 06 trang 19](../slides/06-gitops-argo-cd.pdf))

</details>

### Câu 10

Đã bật auto-sync và selfHeal. Trực đêm chạy `kubectl scale` thêm Pod để chống quá tải, vài giây sau số Pod tụt lại. Nên làm gì?

- **A.** Chạy lại lệnh scale liên tục cho tới khi giữ được
- **B.** Xóa Application để Argo CD ngừng quản lý
- **C.** Đổi số replica trong repo cấu hình
- **D.** Khởi động lại `repo-server`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** selfHeal đưa cluster về như Git. Muốn đổi thật thì đổi Git; khẩn quá thì tạm tắt auto-sync của Application đó rồi ghi lại vào Git. ([Bài 06 trang 21](../slides/06-gitops-argo-cd.pdf))

</details>

### Câu 11

Bản mới gây lỗi, auto-sync đang bật. Cách lùi bản đúng?

- **A.** `git revert` commit đó trong repo cấu hình
- **B.** `argocd app rollback` về ID trước đó
- **C.** `kubectl rollout undo` trên Deployment
- **D.** Xóa commit lỗi rồi force push nhánh main

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Rollback của Argo CD bị từ chối khi auto-sync bật, còn rollout undo bị selfHeal đè. Revert giữ được lịch sử. ([Bài 06 trang 23](../slides/06-gitops-argo-cd.pdf))

</details>

### Câu 12

Cần chạy migration database trước khi Deployment bản mới được áp. Dùng gì?

- **A.** Sync wave số dương lớn
- **B.** Job có hook `PostSync`
- **C.** `initContainer` trong Service
- **D.** Job có hook `PreSync`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** PreSync chạy trước, hỏng thì các bước sau dừng và bản cũ còn nguyên. Migration vẫn phải tương thích với bản cũ. ([Bài 06 trang 22](../slides/06-gitops-argo-cd.pdf))

</details>

### Câu 13

Nhóm muốn lưu mật khẩu database theo kiểu GitOps, và đã dùng AWS Secrets Manager. Chọn gì?

- **A.** Commit file `Secret` vì base64 đã mã hóa
- **B.** External Secrets, Git chỉ ghi tên secret
- **C.** Ghi mật khẩu vào overlay của production trong repo private
- **D.** Để mật khẩu trong annotation của Application

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Giá trị ở kho ngoài, Git chỉ giữ tham chiếu. Base64 không phải mã hóa, và repo private vẫn là Git trần. ([Bài 06 trang 25](../slides/06-gitops-argo-cd.pdf))

</details>

### Câu 14

Muốn chặn nhóm shop tạo tài nguyên ngoài namespace `shop-*` qua Argo CD. Khai ở đâu?

- **A.** `syncOptions` của Application
- **B.** ConfigMap `argocd-cm`
- **C.** `destinations` của AppProject
- **D.** `kustomization.yaml` của overlay

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** AppProject quy định repo nguồn, đích và loại tài nguyên cho các Application thuộc nó. Project default cho phép mọi thứ. ([Bài 06 trang 26](../slides/06-gitops-argo-cd.pdf))

</details>

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues).

[Mục lục Module 6](../README.md)
