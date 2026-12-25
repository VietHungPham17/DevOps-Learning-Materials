# Lab & Quiz: CodePipeline và GitHub Actions, Bài 03 và 04

> Bản in khổ A4: [03-04-codepipeline-github-actions-lab-quiz.pdf](03-04-codepipeline-github-actions-lab-quiz.pdf) | Xem lại bài giảng: [Bài 03](../notes/03-aws-codepipeline.md), [Bài 04](../notes/04-github-actions.md)

Ba lab đi theo thứ tự nên làm: dựng pipeline cho `shop-api` bằng GitHub Actions, siết lại cho an toàn, rồi dựng cùng ý tưởng đó bằng bộ công cụ của AWS.

| Phần | Nội dung | Thời gian | Cần gì |
|---|---|---|---|
| Lab 1 | GitHub Actions: test, lint, build image, đẩy GHCR. Sửa một workflow hỏng | 75 phút | Tài khoản GitHub, máy lab01 có Docker |
| Lab 2 | Siết workflow: quyền, chèn lệnh, ghim SHA, OIDC với AWS | 60 phút | Repo của Lab 1. Phần AWS là tùy chọn |
| Lab 3 | CodePipeline, CodeBuild, CodeDeploy | 90 phút | Đường A: chỉ cần lab01. Đường B: tài khoản AWS |
| Quiz | 14 câu tình huống | 20 phút | |

Lệnh chạy trên lab01 (Ubuntu 26.04). Thay `TEN-CUA-BAN` bằng tên tài khoản GitHub của bạn.

## Lab 1. Pipeline đầu tiên cho shop-api

**Mục tiêu:** mỗi Pull Request được test và lint tự động, image được build và gọi thử, và chỉ khi vào `main` mới được đẩy lên GHCR.

### Chuẩn bị

- [ ] Repo `shop-api` public trên GitHub (làm ở Module 5), đã clone về lab01 và đang ở nhánh `main`.
- [ ] lab01 có Docker Engine, Python 3 và `python3-venv`. Lệnh `docker run hello-world` chạy được (thiếu quyền thì thêm `sudo`).
- [ ] Đã xem Bài 04.

### Các bước

#### Bước 1. Viết ứng dụng và test

Tạo nhánh mới cho cả lab:

```bash
cd ~/shop-api
git switch -c ci/github-actions
mkdir -p .github/workflows
```

Ghi đè `app.py` bằng bản tách phần xử lý ra một hàm để test được mà không cần mở port.

File `app.py`:

```python
"""shop-api: API bán hàng nhỏ, chỉ dùng thư viện có sẵn của Python."""
import json
import os
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

PORT = int(os.environ.get("PORT", "8080"))
VERSION = os.environ.get("APP_VERSION", "dev")
SAN_PHAM = [
    {"id": 1, "name": "Áo thun", "price": 150000},
    {"id": 2, "name": "Giày", "price": 890000},
]


def gia_sau_giam(gia):
    return round(gia * 0.9)


def tra_loi(duong_dan):
    """Trả về mã HTTP và dữ liệu. Tách khỏi phần mạng để dễ test."""
    if duong_dan == "/":
        return 200, {"service": "shop-api", "version": VERSION}
    if duong_dan == "/health":
        return 200, {"status": "ok"}
    if duong_dan == "/products":
        return 200, [{**sp, "sale": gia_sau_giam(sp["price"])} for sp in SAN_PHAM]
    return 404, {"error": "not found"}


class Shop(BaseHTTPRequestHandler):
    def do_GET(self):
        ma, du_lieu = tra_loi(self.path)
        noi_dung = json.dumps(du_lieu, ensure_ascii=False).encode() + b"\n"
        self.send_response(ma)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(noi_dung)))
        self.end_headers()
        self.wfile.write(noi_dung)


if __name__ == "__main__":
    print("shop-api", VERSION, "chạy ở port", PORT, flush=True)
    ThreadingHTTPServer(("0.0.0.0", PORT), Shop).serve_forever()
```

File `test_app.py`:

```python
from app import gia_sau_giam, tra_loi


def test_health():
    assert tra_loi("/health") == (200, {"status": "ok"})


def test_products_co_gia_giam():
    ma, ds = tra_loi("/products")
    assert ma == 200
    assert ds[0]["sale"] == 135000


def test_duong_dan_la():
    assert tra_loi("/khong-co")[0] == 404


def test_giam_10_phan_tram():
    assert gia_sau_giam(100000) == 90000
```

File `requirements-dev.txt`:

```text
pytest==9.2.0
ruff==0.17.8
```

File `Dockerfile`:

```dockerfile
FROM python:3.14-slim
RUN useradd --uid 10001 --no-create-home shop
WORKDIR /app
COPY app.py .
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION} PYTHONUNBUFFERED=1
USER 10001
EXPOSE 8080
CMD ["python", "app.py"]
```

File `.gitignore`:

```text
__pycache__/
.env
.venv/
reports/
version.env
goi*.zip
```

#### Bước 2. Chạy thử trên máy trước khi nhờ GitHub

Pipeline chỉ chạy lại đúng những lệnh này. Chúng hỏng ở máy bạn thì cũng sẽ hỏng trên runner.

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements-dev.txt
python -m pytest
ruff check .
```

```text
test_app.py ....                                                         [100%]
============================== 4 passed in 0.01s ===============================
All checks passed!
```

```bash
docker build -t shop-api:ci .
docker run -d --rm --name thu -p 8080:8080 shop-api:ci
curl --retry 10 --retry-delay 1 --retry-all-errors http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/products
docker stop thu
```

```text
{"status": "ok"}
[{"id": 1, "name": "Áo thun", "price": 150000, "sale": 135000}, {"id": 2, "name": "Giày", "price": 890000, "sale": 801000}]
```

Port 8080 đang bị chiếm (ví dụ nginx của Module 2) thì dừng dịch vụ đó, hoặc đổi `-p 8081:8080` và gọi port 8081.

#### Bước 3. Viết workflow

File `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  test:
    name: Test (Python ${{ matrix.python }})
    runs-on: ubuntu-latest
    timeout-minutes: 10
    strategy:
      fail-fast: false
      matrix:
        python: ["3.13", "3.14"]
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: ${{ matrix.python }}
          cache: pip
          cache-dependency-path: requirements-dev.txt
      - run: pip install -r requirements-dev.txt
      - run: python -m pytest

  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.14"
      - run: pip install -r requirements-dev.txt
      - run: ruff check .

  image:
    needs: [test, lint]
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v7
      - name: Build
        run: docker build --build-arg APP_VERSION="$GITHUB_SHA" -t shop-api:ci .
      - name: Chạy thử container
        run: |
          docker run -d --name thu -p 8080:8080 shop-api:ci
          curl --fail --silent --show-error --retry 10 --retry-delay 1 \
            --retry-all-errors http://127.0.0.1:8080/health
      - name: Log của container
        if: failure()
        run: docker logs thu
      - name: Đóng gói image
        if: github.ref == 'refs/heads/main'
        run: docker save shop-api:ci | gzip > shop-api.tar.gz
      - uses: actions/upload-artifact@v7
        if: github.ref == 'refs/heads/main'
        with:
          name: image
          path: shop-api.tar.gz
          retention-days: 1

  publish:
    needs: image
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      packages: write
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: image
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Gắn tag và đẩy lên GHCR
        run: |
          image="ghcr.io/${GITHUB_REPOSITORY,,}"
          docker load --input shop-api.tar.gz
          for tag in "sha-${GITHUB_SHA::7}" latest; do
            docker tag shop-api:ci "$image:$tag"
            docker push "$image:$tag"
          done
          echo "Đã đẩy \`$image:sha-${GITHUB_SHA::7}\`" >> "$GITHUB_STEP_SUMMARY"
```

#### Bước 4. Mở Pull Request và xem nó chạy

```bash
git add app.py test_app.py requirements-dev.txt Dockerfile .gitignore .github
git commit -m "ci: test, lint, build image và đẩy GHCR"
git push -u origin ci/github-actions
```

Mở Pull Request trên GitHub. Tab **Checks** phải có `Test (Python 3.13)`, `Test (Python 3.14)`, `lint` và `image` màu xanh, còn `publish` hiện là skipped vì chưa vào main.

#### Bước 5. Bắt buộc check, rồi merge

Vào Settings, Rules, Rulesets, mở ruleset của `main` (chưa có thì tạo như Module 5). Bật **Require status checks to pass**, thêm `Test (Python 3.13)`, `Test (Python 3.14)` và `lint`. Sau đó merge PR. Vào tab Actions, lần chạy trên `main` phải có job `publish` xanh, và trang tóm tắt ghi tên image vừa đẩy.

Package mới mặc định là private. Muốn kéo về mà không đăng nhập thì vào trang package, Package settings, đổi visibility sang Public, rồi:

```bash
docker pull ghcr.io/TEN-CUA-BAN/shop-api:latest
```

Tên tài khoản có chữ hoa thì viết hết bằng chữ thường.

#### Bước 6. Sửa một workflow hỏng

Đồng nghiệp gửi bạn file dưới đây để đẩy image thử từ nhánh `tap-sua`. File có **năm lỗi**. Tạo nhánh, chép nguyên file rồi đọc kỹ trước khi push:

```bash
git switch main
git pull
git switch -c tap-sua
```

File `.github/workflows/tap-sua.yml`:

```yaml
name: Tập sửa lỗi

on:
  push:
    branches: [tap-sua]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-python@v7
        with:
          python-version: 3.10
      - run: pip install -r requirements-dev.txt
      - run: python -m pytest

  publish:
    needs: test
    if: github.ref == 'tap-sua'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Đặt tên image
        run: export IMAGE="ghcr.io/$GITHUB_REPOSITORY:tap-sua"
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build và đẩy
        run: |
          docker build -t "$IMAGE" .
          docker push "$IMAGE"
```

```bash
git add .github/workflows/tap-sua.yml
git commit -m "ci: thử đẩy image"
git push -u origin tap-sua
```

Đọc log, sửa từng lỗi một rồi push lại, cho tới khi cả hai job xanh. `actionlint` không báo gì ở file này: cả năm lỗi đều đúng cú pháp, chỉ lúc chạy mới lộ.

<details>
<summary>Năm lỗi và bản đã sửa</summary>

| Lỗi | Bạn thấy gì | Sửa |
|---|---|---|
| Job `test` thiếu checkout | Không tìm thấy `requirements-dev.txt` | Thêm `actions/checkout` làm step đầu |
| `python-version: 3.10` không ngoặc | YAML đọc thành số 3.1, không có bản Python đó | Viết `"3.14"` |
| `if: github.ref == 'tap-sua'` | `publish` luôn bị skip, không báo lỗi | `refs/heads/tap-sua` |
| `export` ở step riêng | `invalid tag ""` vì biến đã mất | Đặt `env` ở cấp job, hoặc ghi vào `GITHUB_ENV` |
| Thiếu `packages: write` | Đẩy image bị từ chối | Thêm `permissions` cho job `publish` |

Lỗi thứ sáu chỉ lộ khi tên tài khoản có chữ hoa: tên image phải là chữ thường.

```yaml
name: Tập sửa lỗi

on:
  push:
    branches: [tap-sua]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.14"
      - run: pip install -r requirements-dev.txt
      - run: python -m pytest

  publish:
    needs: test
    if: github.ref == 'refs/heads/tap-sua'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v7
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build và đẩy
        run: |
          image="ghcr.io/${GITHUB_REPOSITORY,,}:tap-sua"
          docker build -t "$image" .
          docker push "$image"
```

</details>

### Nếu bị vướng

| Triệu chứng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Push xong không thấy gì ở tab Actions | Sai thư mục `.github/workflows`, hoặc `on:` không khớp nhánh | Xem lại đường dẫn và tên nhánh |
| `Invalid workflow file` | Thụt lề YAML sai, hay lẫn tab | Mở dòng được báo, chỉ dùng dấu cách |
| `ruff` đỏ trên GitHub nhưng máy bạn xanh | Khác phiên bản, hoặc còn file chưa commit | Ghim phiên bản, xem `git status` |
| `curl: (7)` ở bước chạy thử | Container chết ngay khi bật | Đọc step `Log của container` |
| `denied` khi đẩy lên GHCR | Thiếu `packages: write`, hoặc package do repo khác tạo | Thêm quyền, hoặc cấp quyền cho repo trong Package settings |
| Không merge được, check đứng chờ mãi | Tên check trong ruleset không còn khớp tên job | Sửa lại danh sách check bắt buộc |

### Tự kiểm tra

- [ ] PR đỏ khi bạn cố ý sửa `0.9` thành `0.8`, và không merge được.
- [ ] Trên PR, job `publish` bị skip. Trên `main`, job đó chạy và GHCR có image.
- [ ] Nói được vì sao `publish` không cần checkout.

### Dọn dẹp

Xóa nhánh `tap-sua` và image có tag `tap-sua` trong trang package.

```bash
git switch main
git push origin --delete tap-sua
git branch -D tap-sua
```

## Lab 2. Siết workflow cho an toàn

**Mục tiêu:** tự khai thác rồi tự vá một lỗ chèn lệnh, khóa quyền, ghim action theo SHA, và viết trust policy chỉ cho đúng repo mượn role AWS.

### Chuẩn bị

- [ ] Đã xong Lab 1.
- [ ] Thư mục làm việc riêng: `mkdir -p ~/lab2 && cd ~/lab2`.
- [ ] Chỉ bước 5 cần tài khoản AWS. Bốn bước đầu không tốn gì.

### Các bước

#### Bước 1. Đọc một workflow có lỗ hổng

Đây là workflow kiểm tra tiêu đề PR theo Conventional Commits. Nó chạy đúng, và nó nguy hiểm.

File `tieu-de-pr.yml` (cố ý sai, đừng đưa vào repo):

```text
name: Tiêu đề PR

on:
  pull_request:
    types: [opened, edited, reopened]

permissions: write-all

jobs:
  kiem-tra:
    runs-on: ubuntu-latest
    steps:
      - name: Đúng mẫu Conventional Commits
        run: |
          tieu_de="${{ github.event.pull_request.title }}"
          mau='^(feat|fix|docs|refactor|test|build|ci|chore)(\([a-z0-9-]+\))?!?: .+'
          if [[ "$tieu_de" =~ $mau ]]; then
            echo "Đạt: $tieu_de"
          else
            echo "::error::Tiêu đề sai mẫu, ví dụ đúng: fix(order): làm tròn tiền"
            exit 1
          fi
```

#### Bước 2. Khai thác ngay trên máy bạn

GitHub thay `${{ ... }}` bằng chữ **trước** khi bash chạy. Script nhỏ sau làm đúng việc đó với một tiêu đề do người lạ đặt. Lệnh chèn vào chỉ in một dòng, vô hại.

File `gia-lap.py`:

```python
"""Giả lập GitHub thay biểu thức vào khối run rồi mới đưa cho bash."""
import os
import subprocess
import sys

import yaml

with open(sys.argv[1], encoding="utf-8") as f:
    step = yaml.safe_load(f)["jobs"]["kiem-tra"]["steps"][0]
tieu_de = os.environ["TIEU_DE_PR"]
bieu_thuc = "${{ github.event.pull_request.title }}"
moi_truong = dict(os.environ)
for ten, gia_tri in step.get("env", {}).items():
    moi_truong[ten] = gia_tri.replace(bieu_thuc, tieu_de)
lenh = step["run"].replace(bieu_thuc, tieu_de)
sys.exit(subprocess.run(["bash", "-e", "-c", lenh], env=moi_truong, check=False).returncode)
```

```bash
python3 -m venv ~/lab2/.venv
. ~/lab2/.venv/bin/activate
pip install pyyaml zizmor
export TIEU_DE_PR='feat: x"; echo DA-BI-CHEN-LENH; echo "'
python gia-lap.py tieu-de-pr.yml
```

```text
DA-BI-CHEN-LENH

Đạt: feat: x
```

Dòng `DA-BI-CHEN-LENH` đứng riêng nghĩa là chữ của người lạ đã thành lệnh. Trên GitHub, lệnh đó chạy cùng quyền `write-all`.

#### Bước 3. Vá, rồi kiểm lại bằng công cụ

Ba thay đổi: tiêu đề đi qua `env`, quyền bằng rỗng, thêm giới hạn thời gian.

File `tieu-de-pr-sua.yml`:

```yaml
name: Tiêu đề PR

on:
  pull_request:
    types: [opened, edited, reopened]

permissions: {}

jobs:
  kiem-tra:
    runs-on: ubuntu-latest
    timeout-minutes: 2
    steps:
      - name: Đúng mẫu Conventional Commits
        env:
          TIEU_DE: ${{ github.event.pull_request.title }}
        run: |
          mau='^(feat|fix|docs|refactor|test|build|ci|chore)(\([a-z0-9-]+\))?!?: .+'
          if [[ "$TIEU_DE" =~ $mau ]]; then
            echo "Đạt: $TIEU_DE"
          else
            echo "::error::Tiêu đề sai mẫu, ví dụ đúng: fix(order): làm tròn tiền"
            exit 1
          fi
```

```bash
python gia-lap.py tieu-de-pr-sua.yml
zizmor --offline tieu-de-pr.yml tieu-de-pr-sua.yml
```

Bản vá in đúng một dòng `Đạt: feat: x"; echo DA-BI-CHEN-LENH; echo "`, cả chuỗi chỉ còn là chữ. `zizmor` báo lỗi `template-injection` cho file đầu và không báo gì cho file sau. Xong thì chép bản vá vào `.github/workflows/tieu-de-pr.yml` của `shop-api`.

#### Bước 4. Ghim action theo SHA

Tag như `@v7` có thể bị dời. Tra SHA của đúng bản phát hành rồi đối chiếu:

```bash
git ls-remote https://github.com/actions/checkout refs/tags/v7.0.1
```

```text
3d3c42e5aac5ba805825da76410c181273ba90b1	refs/tags/v7.0.1
```

Nếu kết quả có thêm dòng kết thúc bằng `^{}` thì lấy SHA ở dòng đó, vì đó mới là commit. Bảng dưới là SHA tra tháng 12/2026. Thay từng dòng `uses` trong `ci.yml`, giữ chú thích phiên bản ở cuối dòng:

| Action | Ghim thành |
|---|---|
| `actions/checkout` | `3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` |
| `actions/setup-python` | `6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0` |
| `actions/upload-artifact` | `cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2` |
| `actions/download-artifact` | `9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2` |
| `docker/login-action` | `8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0` |

Để SHA không bị bỏ quên, cho Dependabot mở PR khi có bản mới.

File `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

#### Bước 5. OIDC với AWS

Phần này đụng tài khoản AWS. Role tạo ra không gắn quyền nào nên chỉ đủ để chứng minh bạn là ai, và IAM không tính tiền.

Trước hết xem GitHub ghi gì vào token. Workflow này chạy bằng tay, in vài trường, không in token. Đưa vào nhánh `main`, rồi bấm **Run workflow**.

File `.github/workflows/xem-token.yml`:

```yaml
name: Xem token OIDC

on: workflow_dispatch

permissions:
  id-token: write

jobs:
  xem:
    runs-on: ubuntu-latest
    timeout-minutes: 2
    steps:
      - name: In vài claim, không in token
        run: |
          python3 - <<'PY'
          import base64, json, os, urllib.request
          dia_chi = os.environ["ACTIONS_ID_TOKEN_REQUEST_URL"]
          yeu_cau = urllib.request.Request(
              dia_chi + "&audience=sts.amazonaws.com",
              headers={"Authorization": "Bearer " + os.environ["ACTIONS_ID_TOKEN_REQUEST_TOKEN"]},
          )
          token = json.load(urllib.request.urlopen(yeu_cau))["value"]
          giua = token.split(".")[1]
          claim = json.loads(base64.urlsafe_b64decode(giua + "=" * (-len(giua) % 4)))
          for ten in ("iss", "aud", "sub", "ref", "event_name"):
              print(ten, "=", claim[ten])
          print("sống được", claim["exp"] - claim["iat"], "giây")
          PY
```

Dòng `sub` cho bạn biết repo của mình dùng dạng nào: `repo:TEN@ID/shop-api@ID:...` (repo mới) hoặc `repo:TEN/shop-api:...` (repo cũ). Chép đúng phần đầu đó vào trust policy, thay đuôi bằng `:environment:production`. Số trong file mẫu chỉ là ví dụ.

File `trust.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:an-vidu@1234567/shop-api@89012345:environment:production"
        }
      }
    }
  ]
}
```

Thử trên máy trước, không cần AWS. Script đọc `trust.json` và chấm bốn loại token.

File `thu-trust.py`:

```python
"""Đọc trust.json rồi cho biết mỗi token có mượn được role không."""
import json
import re

GOC = "repo:an-vidu@1234567/shop-api@89012345"
TOKEN = {
    "deploy production từ repo của bạn": GOC + ":environment:production",
    "push main, không khai environment": GOC + ":ref:refs/heads/main",
    "một Pull Request của repo bạn": GOC + ":pull_request",
    "repo của người lạ": "repo:nguoi-la@7654321/shop-api@54321098:environment:production",
}
NHA = "token.actions.githubusercontent.com:"


def khop(mau, gia_tri, co_sao):
    if not co_sao:
        return mau == gia_tri
    khuon = re.escape(mau).replace(r"\*", ".*").replace(r"\?", ".")
    return re.fullmatch(khuon, gia_tri) is not None


def cho_vao(policy, sub):
    co = {NHA + "sub": sub, NHA + "aud": "sts.amazonaws.com"}
    for cau in policy["Statement"]:
        dat = True
        for phep, dieu_kien in cau.get("Condition", {}).items():
            for khoa, mau in dieu_kien.items():
                mau = mau if isinstance(mau, list) else [mau]
                dat &= any(khop(m, co[khoa], phep == "StringLike") for m in mau)
        if dat and cau["Effect"] == "Allow":
            return True
    return False


with open("trust.json", encoding="utf-8") as f:
    policy = json.load(f)
for ten, sub in TOKEN.items():
    print("CHO VÀO " if cho_vao(policy, sub) else "TỪ CHỐI ", ten)
```

```bash
python3 thu-trust.py
```

```text
CHO VÀO  deploy production từ repo của bạn
TỪ CHỐI  push main, không khai environment
TỪ CHỐI  một Pull Request của repo bạn
TỪ CHỐI  repo của người lạ
```

Thử đổi `StringEquals` thành `StringLike` và `sub` thành `repo:*` rồi chạy lại: cả repo người lạ cũng vào được.

Giờ tạo thật. Đổi `111122223333` trong `trust.json` thành Account ID của bạn:

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
aws iam create-role --role-name shop-api-deploy \
  --assume-role-policy-document file://trust.json
```

Trên GitHub tạo environment `production` (Settings, Environments), bật **Required reviewers** và chỉ cho nhánh `main`. Rồi thêm workflow sau, đổi Account ID.

File `.github/workflows/deploy-aws.yml`:

```yaml
name: Deploy lên AWS

on:
  push:
    branches: [main]

permissions: {}

concurrency:
  group: deploy-production

jobs:
  deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    environment: production
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
        with:
          role-to-assume: arn:aws:iam::111122223333:role/shop-api-deploy
          aws-region: ap-southeast-1
      - name: Mình đang là ai
        run: aws sts get-caller-identity
```

Sau khi bạn bấm duyệt, step cuối in ARN có chữ `assumed-role/shop-api-deploy`.

### Nếu bị vướng

| Triệu chứng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | `sub` không khớp từng ký tự | So với dòng `sub` từ workflow xem token |
| `Could not load credentials from any providers` | Thiếu `id-token: write` ở job | Thêm quyền, nhớ giữ `contents: read` |
| `KeyError: 'ACTIONS_ID_TOKEN_REQUEST_URL'` | Cũng do thiếu `id-token: write`, hoặc PR từ fork | Chạy từ `main` |
| `EntityAlreadyExists` khi tạo provider | Tài khoản đã khai GitHub từ trước | Bỏ qua lệnh đó, đừng xóa provider đang dùng |
| Action bị chặn sau khi bật bắt buộc SHA | Còn dòng `uses` dùng tag | Ghim nốt |

### Tự kiểm tra

- [ ] Chạy được lỗ chèn lệnh với bản đầu, và không chạy được với bản vá.
- [ ] Mọi dòng `uses` trong `ci.yml` có SHA 40 ký tự.
- [ ] Giải thích được vì sao push `main` mà không khai `environment` bị từ chối.

### Dọn dẹp

Xóa `xem-token.yml`. Nếu đã làm bước 5 và không dùng tiếp, xóa `deploy-aws.yml` rồi:

```bash
aws iam delete-role --role-name shop-api-deploy
```

Chỉ xóa OIDC provider khi chắc không workflow nào khác dùng nó.

## Lab 3. CodePipeline, CodeBuild và CodeDeploy

**Mục tiêu:** viết `buildspec.yml`, `appspec.yml` và script deploy, thấy ValidateService chặn một bản hỏng. Đường A làm trọn trên lab01. Đường B dựng pipeline thật trên AWS.

> [!WARNING]
> Đường B **tốn tiền**: máy t3.micro kèm IPv4 tính theo giờ, cộng phút CodeBuild và CodePipeline vượt mức miễn phí. Làm xong trong một buổi và chạy phần dọn dẹp ngay. Đặt AWS Budgets ở mức vài USD trước khi bắt đầu (cách làm ở Module 3).

### Chuẩn bị

- [ ] lab01 đã khôi phục snapshot `goc-sach` hoặc chưa cài gì ở `/opt/shop-api`, có `git`, `curl`, `python3-venv`.
- [ ] Trong `shop-api` đã có `app.py`, `test_app.py`, `requirements-dev.txt` của Lab 1.
- [ ] Đường B: tài khoản AWS, AWS CLI đã đăng nhập, Region `ap-southeast-1`, còn VPC mặc định.

### Các bước

#### Bước 1. Viết buildspec

```bash
cd ~/shop-api
git switch main
git switch -c aws/pipeline
mkdir -p deploy
```

File `buildspec.yml`:

```yaml
version: 0.2

env:
  shell: bash
  exported-variables:
    - PHIEN_BAN

phases:
  install:
    runtime-versions:
      python: "3.14"
    commands:
      - python -m pip install --quiet -r requirements-dev.txt
  pre_build:
    commands:
      - export PHIEN_BAN="${CODEBUILD_RESOLVED_SOURCE_VERSION:0:7}"
      - echo "Đang build bản $PHIEN_BAN"
      - ruff check .
  build:
    commands:
      - python -m pytest --junitxml=reports/junit.xml
  post_build:
    commands:
      - echo "Kết quả build là $CODEBUILD_BUILD_SUCCEEDING (1 là tốt)"
      - echo "APP_VERSION=$PHIEN_BAN" > version.env

reports:
  pytest:
    files:
      - junit.xml
    base-directory: reports

artifacts:
  files:
    - app.py
    - version.env
    - appspec.yml
    - deploy/**/*

cache:
  paths:
    - /root/.cache/pip/**/*
```

#### Bước 2. Viết appspec và script deploy

File `appspec.yml`:

```yaml
version: 0.0
os: linux
files:
  - source: app.py
    destination: /opt/shop-api
  - source: version.env
    destination: /opt/shop-api
  - source: deploy/shop-api.service
    destination: /etc/systemd/system
file_exists_behavior: OVERWRITE
hooks:
  ApplicationStop:
    - location: deploy/dung.sh
      timeout: 30
  BeforeInstall:
    - location: deploy/chuan-bi.sh
      timeout: 60
  ApplicationStart:
    - location: deploy/khoi-dong.sh
      timeout: 60
  ValidateService:
    - location: deploy/kiem-tra.sh
      timeout: 60
```

File `deploy/chuan-bi.sh`:

```bash
#!/usr/bin/env bash
# BeforeInstall: user riêng để chạy dịch vụ, có rồi thì bỏ qua
set -euo pipefail
id shop > /dev/null 2>&1 ||
  useradd --system --no-create-home --shell /usr/sbin/nologin shop
```

File `deploy/dung.sh`:

```bash
#!/usr/bin/env bash
# ApplicationStop: dừng bản cũ, chưa có thì thôi
systemctl stop shop-api 2> /dev/null || true
```

File `deploy/khoi-dong.sh`:

```bash
#!/usr/bin/env bash
# ApplicationStart: nạp lại unit rồi bật bản mới
set -euo pipefail
systemctl daemon-reload
systemctl enable shop-api
systemctl restart shop-api
```

File `deploy/kiem-tra.sh`:

```bash
#!/usr/bin/env bash
# ValidateService: thoát mã khác 0 là CodeDeploy coi bản này hỏng
set -euo pipefail
curl --fail --silent --show-error --max-time 5 --retry 10 \
  --retry-delay 2 --retry-all-errors http://127.0.0.1:8080/health
```

File `deploy/shop-api.service`:

```ini
[Unit]
Description=shop-api
After=network-online.target
Wants=network-online.target

[Service]
User=shop
WorkingDirectory=/opt/shop-api
Environment=PORT=8080 PYTHONUNBUFFERED=1
EnvironmentFile=/opt/shop-api/version.env
ExecStart=/usr/bin/python3.14 /opt/shop-api/app.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

#### Bước 3. Đường A: chạy buildspec trên máy mình

Script này đi qua các phase theo đúng thứ tự của CodeBuild, kể cả việc `post_build` vẫn chạy khi `build` hỏng. Nó chỉ mô phỏng, không thay được CodeBuild.

File `chay-buildspec.py`:

```python
"""Chạy buildspec.yml trên máy mình, theo đúng thứ tự phase của CodeBuild."""
import glob
import os
import subprocess
import sys
import zipfile

import yaml

GHI_BIEN = 'env -0 > "$_FILE_BIEN"'


def chay(ten, lenh, bien):
    """Chạy từng lệnh, giữ biến cho lệnh sau. Lệnh nào hỏng thì dừng phase."""
    print(f"\n=== {ten.upper()}", flush=True)
    for cau in lenh:
        print(f"$ {cau}", flush=True)
        lenh_bash = f"{cau}\nma=$?\n{GHI_BIEN}\nexit $ma"
        kq = subprocess.run(["bash", "-c", lenh_bash], env=bien, check=False)
        with open(bien["_FILE_BIEN"], "rb") as f:
            doc = f.read().decode().split("\0")
        bien.update(d.split("=", 1) for d in doc if "=" in d)
        if kq.returncode:
            print(f"Phase {ten} hỏng, mã {kq.returncode}")
            return False
    return True


with open("buildspec.yml", encoding="utf-8") as f:
    spec = yaml.safe_load(f)
ma_commit = subprocess.run(
    ["git", "rev-parse", "HEAD"], capture_output=True, text=True, check=True
).stdout.strip()
bien = dict(
    os.environ,
    CODEBUILD_RESOLVED_SOURCE_VERSION=ma_commit,
    CODEBUILD_BUILD_SUCCEEDING="1",
    _FILE_BIEN=os.path.abspath(".bien-buildspec"),
)

tot = True
for ten in ("install", "pre_build", "build", "post_build"):
    if not chay(ten, spec["phases"].get(ten, {}).get("commands", []), bien):
        tot = False
        bien["CODEBUILD_BUILD_SUCCEEDING"] = "0"
        if ten != "build":  # chỉ build hỏng thì post_build vẫn chạy
            break
os.remove(bien["_FILE_BIEN"])
if not tot:
    sys.exit("\nKết quả: FAILED")

print("\n=== UPLOAD_ARTIFACTS")
with zipfile.ZipFile("goi.zip", "w") as z:
    for mau in spec["artifacts"]["files"]:
        for ten_file in sorted(glob.glob(mau, recursive=True)):
            if os.path.isfile(ten_file):
                z.write(ten_file)
                print("  ", ten_file)
print("\nKết quả: SUCCEEDED, gói nằm ở goi.zip")
```

```bash
git add .
git commit -m "feat: buildspec và appspec cho shop-api"
python3 -m venv ~/.venv-bs
. ~/.venv-bs/bin/activate
pip install pyyaml
python chay-buildspec.py
cp goi.zip ~/goi-a.zip
```

```text
=== UPLOAD_ARTIFACTS
   app.py
   version.env
   appspec.yml
   deploy/chuan-bi.sh
   deploy/dung.sh
   deploy/khoi-dong.sh
   deploy/kiem-tra.sh
   deploy/shop-api.service

Kết quả: SUCCEEDED, gói nằm ở goi.zip
```

Làm hỏng một test rồi chạy lại. Bạn sẽ thấy `POST_BUILD` vẫn chạy với giá trị 0, nhưng không có gói nào:

```bash
sed -i 's/gia \* 0.9/gia * 0.8/' app.py
python chay-buildspec.py
git checkout app.py
```

```text
Phase build hỏng, mã 1

=== POST_BUILD
$ echo "Kết quả build là $CODEBUILD_BUILD_SUCCEEDING (1 là tốt)"
Kết quả build là 0 (1 là tốt)
```

#### Bước 4. Đường A: deploy bằng CodeDeploy agent, không cần AWS

Agent có chế độ `deploy-local` đọc thẳng gói trên đĩa và chạy đủ các hook. Cài bản 2 từ bucket công khai của AWS:

```bash
cd /tmp
curl -fsSLO \
  https://aws-codedeploy-ap-southeast-1.s3.ap-southeast-1.amazonaws.com/latestv2/install
chmod +x install
sudo ./install auto
sudo /opt/codedeploy-agent/bin/codedeploy-agent deploy-local \
  --bundle-location "$HOME/goi-a.zip" --type zip
curl http://127.0.0.1:8080/
```

```text
  Executing: ValidateService
    ValidateService succeeded
Local deployment succeeded.
{"service": "shop-api", "version": "3f9c2ab"}
```

Mã sau `version` là commit của bạn.

#### Bước 5. Đường A: cho một bản hỏng đi qua

Bản này qua được test và lint, nhưng nghe nhầm port. Chỉ ValidateService mới bắt được:

```bash
cd ~/shop-api
sed -i 's/("0.0.0.0", PORT)/("0.0.0.0", PORT + 1)/' app.py
git commit -am "feat: bản hỏng"
python chay-buildspec.py
sudo /opt/codedeploy-agent/bin/codedeploy-agent deploy-local \
  --bundle-location "$PWD/goi.zip" --type zip
```

```text
    ValidateService failed: deploy/kiem-tra.sh: Script at specified location: deploy/kiem-tra.sh failed with exit code 7
```

Chế độ local **không tự rollback**. Bạn đưa bản tốt lên lại bằng tay, rồi bỏ commit hỏng:

```bash
sudo /opt/codedeploy-agent/bin/codedeploy-agent deploy-local \
  --bundle-location "$HOME/goi-a.zip" --type zip
curl http://127.0.0.1:8080/health
git reset --hard HEAD~1
```

#### Bước 6. Đường B: dựng pipeline trên AWS

Đẩy nhánh, mở PR và merge vào `main`, để `main` có đủ các file trên. Trong console, vào Developer Tools, Settings, Connections, tạo kết nối GitHub cho đúng repo `shop-api` và chờ trạng thái **Available**. Chép ARN của nó.

Lưu file CloudFormation dưới đây ra ngoài repo, ví dụ `~/pipeline.yaml`.

File `pipeline.yaml`:

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Lab CodePipeline cho shop-api. Lab xong thi xoa stack nay.

Parameters:
  ConnectionArn:
    Type: String
    Description: ARN cua ket noi GitHub da o trang thai Available
  RepoId:
    Type: String
    Description: Dang TEN-CUA-BAN/shop-api
  AmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64

Resources:
  # 1. Kho trung chuyển và chỗ ghi log
  ArtifactBucket:
    Type: AWS::S3::Bucket
    Properties:
      LifecycleConfiguration:
        Rules:
          - Id: xoa-sau-7-ngay
            Status: Enabled
            ExpirationInDays: 7
  BuildLog:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /aws/codebuild/shop-api-build
      RetentionInDays: 7

  # 2. CodeBuild
  BuildRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal: { Service: codebuild.amazonaws.com }
            Action: sts:AssumeRole
            Condition:
              StringEquals: { "aws:SourceAccount": !Ref AWS::AccountId }
      Policies:
        - PolicyName: build
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: [logs:CreateLogStream, logs:PutLogEvents]
                Resource: !GetAtt BuildLog.Arn
              - Effect: Allow
                Action: [s3:GetObject, s3:GetObjectVersion, s3:PutObject]
                Resource: !Sub "${ArtifactBucket.Arn}/*"
              - Effect: Allow
                Action:
                  - codebuild:CreateReportGroup
                  - codebuild:CreateReport
                  - codebuild:UpdateReport
                  - codebuild:BatchPutTestCases
                Resource: !Sub "arn:aws:codebuild:${AWS::Region}:${AWS::AccountId}:report-group/shop-api-build-pytest"
  BuildReports:
    Type: AWS::CodeBuild::ReportGroup
    Properties:
      Name: shop-api-build-pytest
      Type: TEST
      DeleteReports: true
      ExportConfig: { ExportConfigType: NO_EXPORT }
  BuildProject:
    Type: AWS::CodeBuild::Project
    Properties:
      Name: shop-api-build
      ServiceRole: !GetAtt BuildRole.Arn
      TimeoutInMinutes: 10
      Source: { Type: CODEPIPELINE }
      Artifacts: { Type: CODEPIPELINE }
      Cache: { Type: S3, Location: !Sub "${ArtifactBucket}/cache" }
      Environment:
        Type: LINUX_CONTAINER
        ComputeType: BUILD_GENERAL1_SMALL
        Image: aws/codebuild/amazonlinux-x86_64-standard:6.0
      LogsConfig:
        CloudWatchLogs: { Status: ENABLED, GroupName: !Ref BuildLog }

  # 3. Một máy EC2 làm đích deploy, vào bằng Session Manager
  ServerRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal: { Service: ec2.amazonaws.com }
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
      Policies:
        - PolicyName: doc-goi-deploy
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: [s3:GetObject, s3:GetObjectVersion]
                Resource: !Sub "${ArtifactBucket.Arn}/*"
  ServerProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Roles: [!Ref ServerRole]
  Server:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref AmiId
      InstanceType: t3.micro
      IamInstanceProfile: !Ref ServerProfile
      Tags:
        - { Key: Name, Value: shop-api-lab }
        - { Key: Deploy, Value: shop-api }
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          dnf install -y python3.14 wget
          cd /tmp
          wget -q https://aws-codedeploy-${AWS::Region}.s3.${AWS::Region}.amazonaws.com/latestv2/install
          chmod +x install
          ./install auto

  # 4. CodeDeploy
  DeployRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal: { Service: codedeploy.amazonaws.com }
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSCodeDeployRole
  DeployApp:
    Type: AWS::CodeDeploy::Application
    Properties:
      ApplicationName: shop-api
      ComputePlatform: Server
  DeployGroup:
    Type: AWS::CodeDeploy::DeploymentGroup
    Properties:
      ApplicationName: !Ref DeployApp
      DeploymentGroupName: lab
      ServiceRoleArn: !GetAtt DeployRole.Arn
      DeploymentConfigName: CodeDeployDefault.AllAtOnce
      Ec2TagFilters:
        - { Type: KEY_AND_VALUE, Key: Deploy, Value: shop-api }
      AutoRollbackConfiguration:
        Enabled: true
        Events: [DEPLOYMENT_FAILURE]

  # 5. CodePipeline nối tất cả lại
  PipelineRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal: { Service: codepipeline.amazonaws.com }
            Action: sts:AssumeRole
            Condition:
              StringEquals: { "aws:SourceAccount": !Ref AWS::AccountId }
      Policies:
        - PolicyName: pipeline
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action:
                  - s3:GetBucketVersioning
                  - s3:GetBucketAcl
                  - s3:GetBucketLocation
                Resource: !GetAtt ArtifactBucket.Arn
              - Effect: Allow
                Action: [s3:GetObject, s3:GetObjectVersion, s3:PutObject]
                Resource: !Sub "${ArtifactBucket.Arn}/*"
              - Effect: Allow
                Action:
                  - codeconnections:UseConnection
                  - codestar-connections:UseConnection
                Resource: !Ref ConnectionArn
              - Effect: Allow
                Action: [codebuild:StartBuild, codebuild:BatchGetBuilds]
                Resource: !GetAtt BuildProject.Arn
              - Effect: Allow
                Action:
                  - codedeploy:CreateDeployment
                  - codedeploy:GetDeployment
                  - codedeploy:GetApplication
                  - codedeploy:GetDeploymentGroup
                  - codedeploy:RegisterApplicationRevision
                  - codedeploy:GetApplicationRevision
                Resource:
                  - !Sub "arn:aws:codedeploy:${AWS::Region}:${AWS::AccountId}:application:shop-api"
                  - !Sub "arn:aws:codedeploy:${AWS::Region}:${AWS::AccountId}:deploymentgroup:shop-api/lab"
              - Effect: Allow
                Action: codedeploy:GetDeploymentConfig
                Resource: !Sub "arn:aws:codedeploy:${AWS::Region}:${AWS::AccountId}:deploymentconfig:*"
  Pipeline:
    Type: AWS::CodePipeline::Pipeline
    Properties:
      Name: shop-api
      PipelineType: V2
      ExecutionMode: QUEUED
      RoleArn: !GetAtt PipelineRole.Arn
      ArtifactStore: { Type: S3, Location: !Ref ArtifactBucket }
      Triggers:
        - ProviderType: CodeStarSourceConnection
          GitConfiguration:
            SourceActionName: GitHub
            Push:
              - Branches: { Includes: [main] }
                FilePaths: { Excludes: ["**/*.md"] }
      Stages:
        - Name: Source
          Actions:
            - Name: GitHub
              Namespace: Nguon
              ActionTypeId:
                Category: Source
                Owner: AWS
                Provider: CodeStarSourceConnection
                Version: "1"
              Configuration:
                ConnectionArn: !Ref ConnectionArn
                FullRepositoryId: !Ref RepoId
                BranchName: main
              OutputArtifacts: [{ Name: MaNguon }]
        - Name: Build
          Actions:
            - Name: TestVaDongGoi
              Namespace: Build
              ActionTypeId:
                Category: Build
                Owner: AWS
                Provider: CodeBuild
                Version: "1"
              Configuration:
                ProjectName: !Ref BuildProject
              InputArtifacts: [{ Name: MaNguon }]
              OutputArtifacts: [{ Name: GoiDeploy }]
        - Name: PheDuyet
          Actions:
            - Name: NguoiBamNut
              ActionTypeId:
                Category: Approval
                Owner: AWS
                Provider: Manual
                Version: "1"
              Configuration:
                CustomData: "Ban #{Build.PHIEN_BAN}: #{Nguon.CommitMessage}"
        - Name: Deploy
          OnFailure: { Result: ROLLBACK }
          Actions:
            - Name: LenMayEC2
              ActionTypeId:
                Category: Deploy
                Owner: AWS
                Provider: CodeDeploy
                Version: "1"
              Configuration:
                ApplicationName: !Ref DeployApp
                DeploymentGroupName: !Ref DeployGroup
              InputArtifacts: [{ Name: GoiDeploy }]

Outputs:
  Bucket: { Value: !Ref ArtifactBucket }
  ServerId: { Value: !Ref Server }
```

```bash
read -r -p "ARN của connection: " ARN
aws cloudformation deploy --stack-name shop-api-lab \
  --template-file ~/pipeline.yaml \
  --capabilities CAPABILITY_IAM \
  --region ap-southeast-1 \
  --parameter-overrides ConnectionArn="$ARN" RepoId=TEN-CUA-BAN/shop-api
```

Lần chạy đầu có thể tới stage Deploy trước khi máy EC2 cài xong agent. Đợi vài phút rồi bấm **Retry** stage đó. Ở stage PheDuyet, đọc mã commit trong lời nhắn rồi bấm Approve.

#### Bước 7. Kiểm tra bản đang chạy

Máy không mở port nào ra Internet. Vào bằng Session Manager (EC2, chọn máy `shop-api-lab`, Connect), rồi:

```bash
curl http://127.0.0.1:8080/
```

Sửa giá một sản phẩm, merge vào `main`, duyệt, rồi gọi lại để thấy `version` đổi.

### Nếu bị vướng

| Triệu chứng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| `Cannot have more than 0 builds in queue` | Tài khoản mới chưa có hạn mức CodeBuild | Xin tăng quota, hoặc dừng ở đường A |
| Source đỏ, báo không truy cập được connection | Connection còn Pending, hoặc sai ARN | Xác nhận trong console rồi Retry |
| `ruff` đỏ ở CodeBuild vì `chay-buildspec.py` | Bạn sửa script và để lại lỗi lint | Chạy `ruff check .` trước khi commit |
| Deploy đứng ở Pending | Agent chưa chạy, hoặc máy sai tag | Vào máy, xem `systemctl status codedeploy-agent` |
| `already exists` khi deploy | File đích do thứ khác tạo | Giữ `file_exists_behavior: OVERWRITE` |
| Xóa stack báo bucket chưa rỗng | Còn artifact trong S3 | Làm đúng thứ tự ở phần dọn dẹp |

### Tự kiểm tra

- [ ] Nói được test hỏng thì `post_build` có chạy không, và gói có được gửi đi không.
- [ ] Đã thấy ValidateService chặn một bản mà test cho qua.
- [ ] Đường B: CloudFormation và EC2 không còn gì sau khi dọn.

### Dọn dẹp

Trên lab01:

```bash
sudo systemctl disable --now shop-api codedeploy-agent
sudo apt-get remove -y codedeploy-agent
sudo rm -rf /opt/shop-api /etc/systemd/system/shop-api.service
sudo systemctl daemon-reload
```

Trên AWS, làm rỗng bucket trước rồi mới xóa stack:

```bash
BUCKET=$(aws cloudformation describe-stacks --stack-name shop-api-lab \
  --region ap-southeast-1 --output text \
  --query "Stacks[0].Outputs[?OutputKey=='Bucket'].OutputValue")
aws s3 rm "s3://$BUCKET" --recursive
aws cloudformation delete-stack --stack-name shop-api-lab --region ap-southeast-1
aws cloudformation wait stack-delete-complete --stack-name shop-api-lab \
  --region ap-southeast-1
```

Cuối cùng xóa connection GitHub trong console nếu không dùng nữa.

## Quiz

14 câu, mỗi bài 7 câu. Chọn đáp án trước rồi hãy mở phần giải thích.

### Câu 1

Kết nối GitHub của pipeline được tạo bằng CloudFormation. Stage Source đỏ ngay lần chạy đầu. Nên xem gì trước?

- **A.** Bucket artifact đã bật versioning và mã hóa KMS chưa
- **B.** Kết nối còn Pending, chưa ai xác nhận trong console
- **C.** Role của CodeBuild thiếu quyền ghi log
- **D.** Repo có file buildspec.yml chưa

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Kết nối tạo bằng mã đứng ở Pending cho tới khi một người vào console xác nhận. Buildspec và role của CodeBuild chỉ liên quan từ stage Build. ([Bài 03 trang 6](../slides/03-aws-codepipeline.pdf))

</details>

### Câu 2

Test hỏng ở phase `build`, nhưng image lỗi vẫn lên ECR. Lệnh push nằm ở `post_build`. Sửa thế nào?

- **A.** Đổi tag image thành `latest`
- **B.** Chuyển lệnh test sang `post_build`
- **C.** Tăng timeout và đổi compute type của project
- **D.** Đặt `on-failure: ABORT` cho phase build

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Mặc định build hỏng thì post_build vẫn chạy. ABORT khiến CodeBuild dừng, không đi tới lệnh push. ([Bài 03 trang 9](../slides/03-aws-codepipeline.pdf))

</details>

### Câu 3

Một đồng nghiệp đặt mật khẩu database trong `env.variables` của buildspec. Vấn đề là gì và để ở đâu?

- **A.** Hiện nguyên chữ; chuyển sang Secrets Manager hoặc SecureString
- **B.** Không sao, CodeBuild tự mã hóa mọi biến
- **C.** Chỉ cần mã hóa Base64 chuỗi đó rồi để nguyên trong buildspec
- **D.** Chuyển sang `exported-variables`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Biến thường nằm trong file của repo và hiện trên console. Base64 không phải mã hóa, còn exported-variables là để đưa giá trị sang stage sau. ([Bài 03 trang 11](../slides/03-aws-codepipeline.pdf))

</details>

### Câu 4

Sau vài lần deploy tốt, script `ApplicationStop` của bản đang chạy bị lỗi. Bạn sửa script đó trong bản mới. Lần deploy tới ra sao?

- **A.** Chạy script đã sửa trong bản mới và deploy thành công
- **B.** Bỏ qua ApplicationStop vì là lần đầu
- **C.** Vẫn chạy script cũ trên máy, nên vẫn lỗi ở hook này
- **D.** Tự rollback rồi chạy script mới

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** ApplicationStop lấy từ bản deploy thành công trước đó, vì nó phải dừng đúng thứ đang chạy. Bản sửa chỉ có tác dụng từ lần sau. ([Bài 03 trang 16](../slides/03-aws-codepipeline.pdf))

</details>

### Câu 5

Production chạy 4 máy EC2, tải giờ cao điểm cần ít nhất 3 máy. Cấu hình CodeDeploy nào hợp nhất trong ba cấu hình có sẵn?

- **A.** AllAtOnce, xong nhanh nhất
- **B.** OneAtATime, mỗi lượt một máy
- **C.** HalfAtATime, mỗi lượt hai máy
- **D.** Cấu hình nào cũng như nhau

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Thay từng máy thì luôn còn ba máy phục vụ. HalfAtATime chỉ còn hai, AllAtOnce gián đoạn hẳn. ([Bài 03 trang 17](../slides/03-aws-codepipeline.pdf))

</details>

### Câu 6

Action deploy ECS báo lỗi vì không tìm thấy container. File `imagedefinitions.json` ghi `name` là tên repo ECR. Phải ghi gì?

- **A.** Tên container trong task definition
- **B.** Tên service ECS đang chạy task đó
- **C.** Tên cluster
- **D.** ARN của image

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Action dùng name để tìm đúng container trong task definition rồi thay image của nó. Địa chỉ image nằm ở imageUri. ([Bài 03 trang 18](../slides/03-aws-codepipeline.pdf))

</details>

### Câu 7

CodeDeploy báo thành công nhưng ứng dụng chết ngay sau khi bật, không có rollback. Thiếu gì?

- **A.** Trigger lọc theo đường dẫn
- **B.** Bộ nhớ cache của CodeBuild cho thư viện
- **C.** Khóa KMS cho artifact
- **D.** Hook `ValidateService` gọi thử ứng dụng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** CodeDeploy chỉ biết hỏng khi một hook trả mã khác 0 hoặc alarm kêu. Không ai gọi thử thì bật được là coi như xong. ([Bài 03 trang 16](../slides/03-aws-codepipeline.pdf))

</details>

### Câu 8

Một workflow chạy `pip install -r requirements-dev.txt` và báo không tìm thấy file. File có trong repo. Vì sao?

- **A.** Runner chưa được cấp quyền `packages: write`
- **B.** File phải nằm trong thư mục .github
- **C.** Job chưa checkout, nên runner còn trống
- **D.** Cần khai `needs` giữa hai step

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Mỗi job bắt đầu từ một máy sạch, không có code. actions/checkout mới tải repo về. ([Bài 04 trang 5](../slides/04-github-actions.pdf))

</details>

### Câu 9

Step 1 chạy `export TAG=v2`, step 2 in `$TAG` và thấy rỗng. Cách sửa đúng?

- **A.** Ghi `TAG=v2` vào `$GITHUB_ENV`
- **B.** Đổi thành `export` hai lần
- **C.** Đặt hai step vào hai job
- **D.** Dùng `secrets.TAG`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Mỗi run là một shell mới nên export mất theo. Ghi vào GITHUB_ENV thì các step sau trong cùng job thấy được. ([Bài 04 trang 12](../slides/04-github-actions.pdf))

</details>

### Câu 10

Job `publish` có `if: github.ref == 'main'` và luôn bị skip, không lỗi nào hiện ra. Nguyên nhân?

- **A.** Job cần `always()` mới chạy
- **B.** `github.ref` có dạng `refs/heads/main`
- **C.** Biểu thức `if` phải đặt trong ngoặc kép hai lần
- **D.** Workflow không được dùng if ở cấp job

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** github.ref là tên đầy đủ của ref. So với chữ main thì luôn sai, và một điều kiện sai chỉ khiến job bị bỏ qua. ([Bài 04 trang 11](../slides/04-github-actions.pdf))

</details>

### Câu 11

Cách nào chặn được chèn lệnh qua tiêu đề Pull Request?

- **A.** Bọc `${{ }}` trong ngoặc đơn
- **B.** Chỉ chạy workflow vào ban ngày
- **C.** Đổi sang `pull_request_target`
- **D.** Đưa tiêu đề vào `env`, rồi dùng `"$BIEN"`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Biểu thức được thay vào chữ của script trước khi bash đọc, nên ngoặc nào cũng phá được. Biến môi trường thì bash chỉ coi là dữ liệu. ([Bài 04 trang 19](../slides/04-github-actions.pdf))

</details>

### Câu 12

Vì sao nên ghim action bên thứ ba theo SHA thay vì `@v4`?

- **A.** SHA giúp action chạy nhanh hơn
- **B.** Tag không dùng được với repo private
- **C.** Tag có thể bị dời sang commit khác, SHA thì không
- **D.** SHA tự chuyển sang bản mới mỗi khi tác giả action phát hành bản vá

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Người chiếm được repo của action có thể dời tag sang mã độc. SHA trỏ đúng một commit bạn đã xem. Đổi lại phải chủ động cập nhật. ([Bài 04 trang 18](../slides/04-github-actions.pdf))

</details>

### Câu 13

Trust policy có `StringLike` với `sub` là `repo:*`. Điều gì xảy ra?

- **A.** Repo của người khác trên GitHub cũng mượn được role
- **B.** Chỉ các repo thuộc tài khoản GitHub của bạn mượn được role đó
- **C.** Không ai mượn được role
- **D.** Chỉ nhánh main mượn được role

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Điều kiện aud chỉ nói token xin ra để dùng với AWS. Không ràng sub vào repo của bạn thì mọi repo đều qua. ([Bài 04 trang 21](../slides/04-github-actions.pdf))

</details>

### Câu 14

Nên đặt `concurrency` thế nào cho job deploy production?

- **A.** Hủy lần đang chạy khi có push mới
- **B.** Cùng một group, `cancel-in-progress: false`
- **C.** Mỗi commit một group riêng, `cancel-in-progress: true`
- **D.** Không cần, GitHub tự xếp hàng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Cắt ngang lúc đang deploy có thể để lại trạng thái nửa vời. Cùng group và không hủy thì các lần deploy chờ nhau. ([Bài 04 trang 14](../slides/04-github-actions.pdf))

</details>

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
