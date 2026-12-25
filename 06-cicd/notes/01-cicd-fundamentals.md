# Bài 01: Nền tảng CI/CD

> Xem bản trình chiếu có sơ đồ đầy đủ: [01-cicd-fundamentals.pdf](../slides/01-cicd-fundamentals.pdf) | Thực hành: [Lab & Quiz](../labs/01-02-cicd-jenkins-lab-quiz.md) | [Mục lục Module 6](../README.md)

Từ `git push` tới production: cái gì chạy, theo thứ tự nào, và hỏng thì dừng ở đâu. Bạn cần biết Git ở mức Module 5. Ví dụ xuyên suốt vẫn là `shop-api`.

## 1. Vì sao cần CI/CD

*Slide trang 3 đến 6*

Gộp code càng muộn, sửa càng đau. Ba tuần mới gộp một lần thì 30 commit đổ vào cùng lúc: xung đột chồng nhau, test đỏ, không ai biết commit nào gây ra. Gộp mỗi ngày thì mỗi lần vài commit, nghi phạm rõ ngay và người viết còn nhớ mình làm gì.

| Release bằng tay | Chuyện hay xảy ra |
|---|---|
| Một người nhớ các bước trong đầu | Người đó nghỉ thì không ai deploy được |
| Build trên laptop | Gói chứa file chưa commit, thư viện khác phiên bản |
| Sửa thẳng trên server | Lần deploy sau ghi đè, lỗi cũ quay lại |

**Continuous Integration (CI)** là một thói quen: mọi người gộp thay đổi nhỏ vào nhánh chính ít nhất mỗi ngày, mỗi lần gộp một máy sạch tự build và test, và `main` đỏ là việc gấp nhất của cả nhóm. Có Jenkins mà nhánh sống ba tuần thì chưa phải CI.

```mermaid
flowchart LR
  V[Viết thay đổi nhỏ] --> G[Gộp vào main]
  G --> B[Build và test]
  B -->|đạt| S[Gói sẵn sàng]
  B -->|hỏng| V
```

| Tên | Dừng ở đâu |
|---|---|
| Continuous Integration | Build và test |
| Continuous Delivery | Gói sẵn sàng trên staging, **người** quyết định lúc lên production |
| Continuous Deployment | Commit đạt kiểm tra là tự lên production |

> [!TIP]
> Chữ CD dùng cho cả hai. Ai nói "bọn mình làm CD", hãy hỏi: còn ai bấm nút không?

## 2. Giải phẫu một pipeline

*Slide trang 7 đến 13*

| Từ | Nghĩa |
|---|---|
| Pipeline | Chuỗi việc tự chạy cho một thay đổi, mô tả bằng file trong repo |
| Stage | Một chặng có mục đích rõ. Chặng trước hỏng thì chặng sau không chạy |
| Job, step | Job là việc giao cho một máy; step là từng lệnh |
| Runner, agent | Máy thật sự chạy lệnh |
| Artifact | Thứ pipeline làm ra và giữ lại: file nén, gói cài đặt, image |

Đường đi thường gặp: source, build, test, staging, production, theo dõi. Mốc đáng nhắm: người viết biết build đỏ hay xanh trong khoảng 10 phút.

### Cái gì làm pipeline chạy

| Trigger | Dùng cho | Để ý |
|---|---|---|
| Push, Pull Request | CI | Code của người lạ không được thấy bí mật |
| Tag | Phát hành có đánh số | Chốt ai được tạo tag |
| Theo lịch | Test dài, quét lỗ hổng | Phải có người đọc kết quả |
| Bấm tay | Deploy, rollback | Ghi lại ai bấm, bản nào |

Git server báo CI bằng **webhook** (nhanh, CI phải nhận được request từ ngoài) hoặc CI tự hỏi bằng **polling** (chậm hơn, chỉ cần đi ra ngoài).

### Bước rẻ chạy trước

Nhiều unit test nhanh ở đáy, ít integration test hơn, rất ít end-to-end ở đỉnh. Thứ tự: lint và kiểm tra cú pháp, unit test, build và integration, deploy staging và end-to-end. Cái gì hỏng được trong 10 giây thì đừng đứng sau việc mất 10 phút (**fail fast**).

### Build một lần

Build lại cho từng môi trường thì thứ lên production là thứ chưa ai test. Hãy build một lần, lưu vào kho, rồi **promote** đúng gói đó qua từng môi trường. Tên gói nên chỉ ngược được về commit:

```bash
sha=$(git rev-parse --short=7 HEAD)
echo "$sha" > VERSION
tar -czf "shop-api-$sha.tar.gz" app.py VERSION
```

Ứng dụng tự khai phiên bản ở `/health`, ví dụ `{"status": "ok", "version": "4f2a9c1"}`. Tag `latest` không cho biết đang chạy gì.

### Cấu hình và bí mật nằm ngoài gói

- Địa chỉ database, mức log: biến môi trường hoặc file theo môi trường.
- Mật khẩu: kho bí mật của công cụ CI hoặc secret manager.
- Quyền deploy lên cloud: danh tính tạm (OIDC), không cất access key.

> [!WARNING]
> Bí mật đã commit thì coi như đã lộ. Xóa ở commit sau không xóa khỏi lịch sử. Việc đầu tiên là thu hồi và cấp khóa mới.

## 3. Đưa lên production an toàn

*Slide trang 14 đến 18*

| | Rolling | Blue-green | Canary |
|---|---|---|---|
| Cách làm | Thay từng máy | Dựng đủ bộ mới rồi đổi hướng | Cho một phần nhỏ request vào bản mới |
| Máy thêm | Ít | Gấp đôi trong lúc đổi | Ít |
| Lùi lại | Thay ngược từng máy | Đổi hướng, rất nhanh | Trả tỷ lệ về 0 |

Canary chỉ có ích khi đo được: tỷ lệ lỗi 5xx, độ trễ p95, việc kinh doanh chính. So bản mới với bản cũ **cùng lúc**. Traffic quá ít thì 5% chẳng nói lên gì.

### Database không rollback dễ như code

Đổi tên cột theo **expand/contract**: thêm cột mới, ghi cả hai, chép dữ liệu, đọc cột mới, cuối cùng mới xóa cột cũ. Chỉ bước cuối là không lùi được.

Production hỏng có hai đường: **rollback** về gói đã chạy tốt, hoặc **roll forward** bằng bản sửa nhỏ khi dữ liệu đã đổi không lùi được.

### Deploy khác release

**Deploy** là đưa code lên máy, **release** là cho người dùng thấy tính năng. Feature flag tách hai việc:

```python
import os

FREESHIP = os.getenv("FEATURE_FREESHIP") == "on"


def phi_giao_hang(tong_tien):
    if FREESHIP and tong_tien >= 500_000:
        return 0
    return 30_000
```

Cờ nào cũng có ngày phải xóa; ghi người phụ trách ngay khi tạo.

## 4. Đo, sửa và chọn công cụ

*Slide trang 19 đến 24*

| Nhóm | Số đo DORA | Hỏi gì |
|---|---|---|
| Thông lượng | Change lead time | Từ commit tới production mất bao lâu? |
| Thông lượng | Deployment frequency | Bao lâu deploy một lần? |
| Thông lượng | Failed deployment recovery time | Deploy hỏng thì bao lâu khắc phục? |
| Bất ổn | Change fail rate | Bao nhiêu phần trăm deploy phải rollback hoặc vá gấp? |
| Bất ổn | Deployment rework rate | Bao nhiêu phần trăm deploy là ngoài kế hoạch, do sự cố? |

Đọc cùng nhau, so với chính mình, và đừng biến thành chỉ tiêu cá nhân.

**Pipeline chậm:** cache thư viện, chạy song song việc không phụ thuộc nhau. **Test chập chờn:** sửa gốc, đừng bấm chạy lại cho tới khi xanh.

**Pipeline cầm chìa khóa production:** bảo vệ nhánh, review cả file pipeline, không cấp bí mật cho Pull Request của người lạ, ghim phiên bản plugin và image, dùng máy sạch cho mỗi lần chạy.

| Công cụ | Ai vận hành | Hợp khi |
|---|---|---|
| Jenkins (Bài 02) | Bạn | Mạng kín, nhiều loại máy, nhu cầu riêng |
| AWS CodePipeline (Bài 03) | AWS | Mọi thứ đã ở trên AWS |
| GitHub Actions (Bài 04) | GitHub hoặc runner của bạn | Code ở GitHub |
| GitLab CI/CD | GitLab hoặc tự dựng | Code ở GitLab |
| Argo CD (Bài 06) | Bạn, trong cluster | Phần CD cho Kubernetes |

> [!NOTE]
> Giữ lệnh build trong repo (script, Makefile) để công cụ chỉ gọi chúng. Bạn chạy thử được trên máy mình và đổi công cụ đỡ phải viết lại.

### Pipeline cho shop-api trong các lab

| Stage | Việc chính | Hỏng thì |
|---|---|---|
| Kiểm tra | `python3 -m py_compile app.py` | Dừng ngay |
| Test | `python3 -m unittest` hoặc `pytest` | Không tạo gói |
| Đóng gói | Nén `app.py` và `VERSION` | Không có gì để deploy |
| Smoke test | Chạy đúng gói đó, gọi `/health` | Gói không được đưa đi |
| Production | Đổi bản, chờ `/health` báo bản mới | Chọn lại gói cũ |

Lab 1 viết ba stage đầu bằng một Git hook. Lab 2 và 3 làm cả đường này bằng Jenkins.

## Những điều đáng nhớ

- CI là thói quen gộp vào `main` mỗi ngày và giữ `main` xanh.
- Gói đã test chính là gói lên production, tên gói chỉ về commit.
- Luôn có đường lùi: health check, gói cũ còn giữ, expand/contract.
- Đo cả tốc độ lẫn độ ổn định.

## Câu hỏi tự kiểm tra

1. Delivery khác Deployment ở đâu?
2. Vì sao không nên build lại cho production?
3. Khi nào rollback code vẫn chưa đủ?

---

Tiếp theo: [Bài 02: Jenkins](02-jenkins-pipeline.md). Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues).
