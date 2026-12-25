# Bài 05: Pipeline nâng cao và DevSecOps

> Xem bản trình chiếu có sơ đồ đầy đủ: [05-advanced-pipelines-devsecops.pdf](../slides/05-advanced-pipelines-devsecops.pdf) | Thực hành: [Lab & Quiz](../labs/05-06-devsecops-gitops-lab-quiz.md) | [Mục lục Module 6](../README.md)

Để pipeline vừa giao code vừa canh cửa: quét gì, chặn gì, và làm sao tin được thứ mình deploy. Bạn cần đã viết được một workflow như ở Bài 04. Ví dụ vẫn là `shop-api`. Phiên bản công cụ được tra trong tháng 12/2026.

## 1. Quét đúng thứ, đúng chỗ

*Slide trang 3 đến 12*

**DevSecOps** là đưa kiểm tra bảo mật vào chính quy trình nhóm làm mỗi ngày: ai tạo thay đổi thì thấy cảnh báo của thay đổi đó. Pipeline cầm token và quyền deploy, nên bản thân nó cũng là mục tiêu.

| Chỗ hở | Chuyện gì xảy ra | Lớp chặn |
|---|---|---|
| Máy lập trình viên | Lỡ commit token | Quét secret |
| Repo Git | Sửa workflow để lấy secret | Review, quyền hẹp |
| Máy build | Thư viện hoặc action bị cài mã độc | Ghim SHA, quét thư viện |
| Registry | Đẩy đè image cùng tag | Ký và kiểm chữ ký |
| Production | Lỗ hổng trong code bị khai thác | SAST, DAST |

### Mỗi loại quét một câu hỏi

| Loại | Câu hỏi | Ví dụ công cụ |
|---|---|---|
| Secret scanning | Có mật khẩu, token trong code và lịch sử Git không? | gitleaks, push protection |
| SAST (đọc mã, không chạy) | Code mình viết có đoạn nguy hiểm không? | Semgrep, CodeQL, Bandit |
| SCA (kê thành phần) | Thư viện có lỗ hổng đã công bố không? | Trivy, Dependabot, pip-audit |
| IaC, cấu hình | Dockerfile, manifest, Terraform có khai ẩu không? | Trivy config, Checkov |
| Quét image | Trong image có gói nào dính CVE? | Trivy, Grype |
| DAST | Ứng dụng đang chạy có hở gì khi bị gọi? | ZAP |

**CVE** là mã số của một lỗ hổng đã công bố. Máy quét không thấy được lỗi nghiệp vụ kiểu "khách A xem được đơn của khách B".

```mermaid
flowchart LR
  A[Máy bạn: secret, lint] --> B[PR: secret, SAST, SCA, cấu hình]
  B --> C[Build: quét image, SBOM, ký]
  C --> D[Staging: DAST]
  D --> E[Đang chạy: quét lại]
```

### Secret đã commit

```bash
gitleaks git --redact -v .
```

Xóa file ở commit sau không xóa token khỏi lịch sử. Thứ tự xử lý: thu hồi, cấp token mới, xem log ai đã dùng, rồi mới dọn lịch sử. Đã thu hồi mà không viết lại lịch sử thì ghi fingerprint vào `.gitleaksignore`. gitleaks nay chỉ còn nhận bản vá bảo mật, người kế thừa là Betterleaks. Repo public trên GitHub có push protection bật sẵn.

### Thư viện

```bash
trivy fs --scanners vuln --severity HIGH,CRITICAL --exit-code 1 .
```

Khóa phiên bản thì mới biết chắc đang quét cái gì. Để Dependabot hoặc Renovate mở PR nâng bản đều đặn.

### SAST và SQL injection

```python
cau = f"SELECT name, price FROM products WHERE hidden = 0 AND name LIKE '%{ten}%'"
DB.execute(cau)
```

Gọi với `?name=' OR 1=1 --` là thấy cả sản phẩm ẩn. Sửa bằng cách truyền dữ liệu qua tham số:

```python
cau = "SELECT name, price FROM products WHERE hidden = 0 AND name LIKE ?"
DB.execute(cau, (f"%{ten}%",))
```

Bandit báo dòng này là `B608` với Confidence Low: mức tin cậy thấp vẫn có thể là lỗi thật. Đọc code rồi mới kết luận, và tắt cảnh báo thì ghi rõ mã luật kèm lý do.

### Dockerfile, image, DAST

`trivy config` bắt Dockerfile chạy bằng root (`DS-0002`), manifest đặt `privileged: true`, security group mở cho cả Internet.

```bash
docker save shop-api:lab > image.tar
trivy image --input image.tar --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1
```

Trên image của Lab 1 lúc biên soạn, base image Debian có 53 lỗ hổng HIGH chưa có bản sửa. `--ignore-unfixed` bỏ chúng khỏi cổng chặn, nhưng vẫn nên xem định kỳ và nâng base image.

DAST gọi vào ứng dụng đang chạy ở staging. ZAP baseline chỉ quét thụ động:

```bash
docker run --rm ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t https://staging.example.com
```

> [!WARNING]
> Chỉ quét hệ thống của chính bạn, ở môi trường được phép. Full scan gửi payload tấn công thật.

## 2. Cổng chặn mà nhóm chịu được

*Slide trang 13 đến 17*

| Khái niệm | Trả lời |
|---|---|
| CVSS | Lỗ hổng nặng tới đâu nếu bị khai thác |
| EPSS | Xác suất bị khai thác trong 30 ngày tới |
| KEV | Danh sách của CISA: lỗ hổng đã bị khai thác thật |

Đang bị khai thác thì sửa ngay. Chưa thì hỏi: đường code đó có chạy không, đã có bản sửa chưa?

| Phát hiện | Trên Pull Request |
|---|---|
| Secret | Chặn |
| CRITICAL, HIGH có bản sửa | Chặn |
| HIGH chưa có bản sửa | Cảnh báo |
| MEDIUM, LOW | Ghi báo cáo |
| Công cụ quét bị lỗi | Chặn: không quét khác với quét sạch |

Ngoại lệ phải có lý do và ngày hết hạn, nằm trong repo:

```yaml
vulnerabilities:
  - id: CVE-2020-14343
    expired_at: 2027-01-31
    statement: "Chỉ dùng safe_load, nâng bản sprint này"
```

```bash
trivy fs --severity HIGH,CRITICAL --exit-code 1 --ignorefile .trivyignore.yaml .
```

> [!TIP]
> Repo cũ đỏ hàng trăm dòng thì chặn cảnh báo mới trước (ví dụ `gitleaks git --baseline-path cu.json`), rồi trả nợ cũ dần. Đừng tắt cả bước quét bằng `|| true`.

## 3. Chuỗi cung ứng phần mềm

*Slide trang 18 đến 23*

Ngày 19/03/2026, bản Trivy 0.69.4 bị cài mã lấy secret và phần lớn tag của `trivy-action` bị dời sang mã độc. Ai ghim SHA của bản tốt thì không sao. Công cụ quét cũng là phụ thuộc: ghim SHA, đối chiếu checksum, cấp quyền chỉ đọc. Lỡ chạy bản nhiễm thì xoay mọi secret job đó đọc được.

### SBOM

**SBOM** (Software Bill of Materials) là bảng thành phần của một gói, hai chuẩn hay gặp là CycloneDX và SPDX.

```bash
trivy image --input image.tar --format cyclonedx --output sbom.cdx.json
trivy sbom sbom.cdx.json
```

Cất SBOM theo digest. Có CVE mới thì tra được ngay image nào dính.

### Ký và kiểm chữ ký

```mermaid
sequenceDiagram
  Job->>Fulcio: token OIDC và khóa tạm
  Fulcio-->>Job: chứng chỉ ghi tên workflow
  Job->>Rekor: ghi chữ ký vào sổ công khai
  Job->>Registry: đẩy chữ ký theo digest
```

Trong job có `id-token: write`, sau bước đẩy image:

```yaml
- uses: sigstore/cosign-installer@v4.1.4
- run: cosign sign --yes "ghcr.io/an/shop-api@$DIGEST"
  env:
    DIGEST: ${{ steps.build.outputs.digest }}
```

Khi kiểm, phải hỏi **đúng người ký**:

```bash
cosign verify \
  --certificate-identity=https://github.com/an/shop-api/.github/workflows/ci.yml@refs/heads/main \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com \
  ghcr.io/an/shop-api@sha256:...
```

Chỗ quyết định cho chạy (ví dụ Kyverno, Sigstore policy-controller) mới là nơi chữ ký có tác dụng. Sổ Rekor công khai, nên repo private cần cân nhắc.

**Provenance** ghi repo, commit và workflow nào đã build. GitHub có `actions/attest@v4`, kiểm bằng `gh attestation verify`. Repo private cần gói Enterprise Cloud. **SLSA** là khung chia mức tin cậy của việc build.

## 4. Khi pipeline lớn dần

*Slide trang 24 đến 29*

**Promote theo digest.** Build một lần, đưa đúng `sha256` đó qua dev, staging, production. Gắn thêm tag mà không build lại:

```bash
docker buildx imagetools create -t ghcr.io/an/shop-api:staging ghcr.io/an/shop-api@sha256:...
```

**Monorepo.** Lọc bằng `paths` khi các service không dùng chung code. Có thư viện chung thì cần đồ thị phụ thuộc (Nx, Turborepo, Bazel) để build cả nơi dùng nó.

**Test với dependency thật.** Service container cho mỗi job một database mới:

```yaml
test-db:
  runs-on: ubuntu-latest
  services:
    db:
      image: postgres:18-alpine
      env: { POSTGRES_HOST_AUTH_METHOD: trust }
      ports: ["5432:5432"]
      options: >-
        --health-cmd "pg_isready -U postgres"
        --health-interval 2s
        --health-retries 15
```

`trust` bỏ mật khẩu, chỉ dành cho database tạm. Testcontainers làm việc tương tự ngay trong code test, còn contract test (ví dụ Pact) kiểm thỏa thuận giữa hai service.

**Pipeline chậm.** Người viết chờ theo đường dài nhất (đường găng), không theo tổng. Đo trước, rồi cache layer, tách test, chạy quét song song.

### Ghép vào workflow của shop-api

```yaml
scan:
  runs-on: ubuntu-latest
  permissions: { contents: read }
  steps:
    - uses: actions/checkout@v7
      with: { fetch-depth: 0 }
    - run: ./cai-cong-cu.sh
    - run: gitleaks git --redact .
    - run: pipx run bandit==1.9.4 -r . -x ./.venv
    - run: |
        trivy fs --scanners vuln --severity HIGH,CRITICAL --exit-code 1 .
        trivy config --severity HIGH,CRITICAL --exit-code 1 .
```

`cai-cong-cu.sh` là script ở Lab 1. Job `image` khai `needs: [test, lint, scan]`, và check `scan` được ruleset bắt buộc.

## Những điều đáng nhớ

1. **Mỗi lớp một câu hỏi.** Secret, SAST, SCA, cấu hình, image và DAST không thay được nhau.
2. **Cổng phải sống được.** Chặn lỗi mới có bản sửa; ngoại lệ có lý do, có hạn.
3. **Công cụ cũng là phụ thuộc.** Ghim SHA, đối chiếu checksum, cấp quyền hẹp.
4. **Deploy theo digest.** Build một lần, ký đúng digest, và phải kiểm chữ ký.

## Câu hỏi tự kiểm tra

1. Vì sao SAST sạch mà image vẫn có CVE?
2. Xóa file chứa token rồi commit thì token còn ở đâu?
3. Kiểm "image có chữ ký" thôi thì hở chỗ nào?

**Tiếp theo:** [Bài 06: GitOps với Argo CD](06-gitops-argo-cd.md), rồi làm [Lab & Quiz](../labs/05-06-devsecops-gitops-lab-quiz.md).

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues).
