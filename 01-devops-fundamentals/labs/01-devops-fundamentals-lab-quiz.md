# Lab & Quiz: DevOps Fundamentals

> Bản in khổ A4: [01-devops-fundamentals-lab-quiz.pdf](01-devops-fundamentals-lab-quiz.pdf) | Xem lại bài giảng: [Đọc nhanh](../notes/01-devops-fundamentals.md), [Slide](../slides/01-devops-fundamentals.pdf)

Đọc xong bài giảng thì làm tới đây là vừa. Hai bài lab giúp bạn chạm tay vào những gì vừa đọc, 12 câu quiz giúp bạn biết phần nào cần xem lại.

| Phần | Nội dung | Thời gian |
|---|---|---|
| Lab 1 | Tạo repo, mở Pull Request và để CI kiểm tra thay bạn | 45 phút |
| Lab 2 | Gỡ rối quy trình phát hành của một cửa hàng online | 45 phút |
| Quiz | 12 câu trắc nghiệm, bấm vào từng câu để mở đáp án | 15 phút |

## Lab 1. Repo đầu tiên có CI canh cửa

### Mục tiêu

- Có một repo trên GitHub để ghi lại quá trình học.
- Tự đi hết một vòng: tạo nhánh, commit, mở Pull Request (PR), merge.
- Thấy tận mắt CI báo đỏ khi có lỗi và chuyển xanh khi đã sửa.

### Chuẩn bị

- [ ] Một tài khoản GitHub.
- [ ] Git trên máy. Gõ `git --version` thấy số phiên bản là được. Trên Windows, hãy dùng Git Bash cho mọi lệnh bên dưới.
- [ ] Đăng nhập GitHub trên máy. Dễ nhất là cài GitHub CLI rồi chạy `gh auth login`, chọn HTTPS và làm theo hướng dẫn.
- [ ] Một trình soạn thảo, ví dụ VS Code.

### Các bước thực hiện

#### Bước 1. Tạo repo trên GitHub

Bấm **New repository**, đặt tên `devops-journey`, chọn **Public**, bật tùy chọn thêm README rồi tạo repo.

#### Bước 2. Đưa repo về máy

Thay `TEN-CUA-BAN` bằng tên tài khoản GitHub của bạn:

```bash
git clone https://github.com/TEN-CUA-BAN/devops-journey.git
cd devops-journey
```

Nếu đây là lần đầu dùng Git, hãy khai báo tên và email:

```bash
git config --global user.name "Tên của bạn"
git config --global user.email "email@cua-ban.com"
```

#### Bước 3. Tạo nhánh mới

Nhánh `main` luôn phải chạy được, nên mọi thay đổi bắt đầu từ một nhánh riêng.

```bash
git switch -c ghi-chu-dau-tien
mkdir -p notes .github/workflows
```

#### Bước 4. Viết ghi chú đầu tiên

Tạo file `notes/01-devops.md` và cứ để nguyên chữ `TODO`. Lát nữa CI sẽ bắt lỗi này.

```markdown
# DevOps Fundamentals

## Điều mình nhớ nhất
- Thay đổi càng nhỏ thì càng dễ tìm lỗi.

## Điều mình còn thắc mắc
- TODO
```

#### Bước 5. Dựng khung workflow CI

Tạo file `.github/workflows/ci.yml`. Phần khung cho GitHub biết khi nào chạy (có PR, hoặc có code mới vào `main`) và chạy trên máy nào.

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  check-notes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
```

#### Bước 6. Thêm hai bước kiểm tra

Bước đầu xem ghi chú có tiêu đề không, bước sau tìm chữ TODO còn sót. Đây là **file hoàn chỉnh**, bạn có thể copy và dán đè lên toàn bộ `ci.yml`:

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  check-notes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Ghi chú phải có tiêu đề
        run: |
          for f in notes/*.md; do
            if ! head -n 1 "$f" | grep -q '^# '; then
              echo "$f thiếu tiêu đề ở dòng đầu"
              exit 1
            fi
          done

      - name: Không để sót TODO
        run: |
          if grep -rn 'TODO' notes/; then
            echo 'Vẫn còn TODO chưa xử lý'
            exit 1
          fi
```

> [!NOTE]
> YAML phân cấp bằng dấu cách. Nếu tự gõ, hãy để chữ `- name` thẳng cột với `- uses` ở bước trước.

#### Bước 7. Commit và đẩy nhánh lên

```bash
git add .
git commit -m "Thêm ghi chú đầu tiên và workflow CI"
git push -u origin ghi-chu-dau-tien
```

#### Bước 8. Mở Pull Request và xem CI báo đỏ

Vào repo trên GitHub, bấm **Compare & pull request**, rồi **Create pull request**. Đợi một lát, mục kiểm tra `check-notes` sẽ báo lỗi. Mở ra xem log, bạn sẽ thấy đúng file và dòng còn chữ TODO.

#### Bước 9. Sửa lỗi và xem CI chuyển xanh

Thay chữ `TODO` bằng một câu hỏi thật của bạn, rồi đẩy lên lại. PR tự cập nhật và CI tự chạy lại, bạn không cần mở PR mới.

```bash
git commit -am "Ghi rõ câu hỏi còn thắc mắc"
git push
```

#### Bước 10. Merge và đồng bộ về máy

Khi mọi thứ đã xanh, bấm **Merge pull request**, xóa nhánh trên GitHub, rồi cập nhật `main` ở máy.

```bash
git switch main
git pull
```

### Kiểm tra đã hoàn thành

- [ ] Tab **Pull requests**, mục Closed, có một PR đã merge.
- [ ] Tab **Actions** có ít nhất một lần chạy đỏ và một lần chạy xanh.
- [ ] Trên nhánh `main` có file `notes/01-devops.md` và không còn chữ TODO.
- [ ] Bạn giải thích được vì sao đây mới là CI, chưa phải CD. (Gợi ý: pipeline này có đưa thứ gì tới người dùng không?)

### Nếu bị vướng

| Hiện tượng | Cách xử lý |
|---|---|
| Push bị từ chối, đòi mật khẩu | GitHub không nhận mật khẩu tài khoản khi push. Chạy `gh auth login` rồi `gh auth setup-git`, sau đó push lại. |
| Author identity unknown | Chạy hai lệnh `git config` ở bước 2 rồi commit lại. |
| Mở PR mà không thấy CI chạy | Kiểm tra file nằm đúng tại `.github/workflows/ci.yml` và phần thụt đầu dòng. Tab Actions sẽ báo nếu YAML sai cú pháp. |

> [!TIP]
> **Làm thêm nếu còn sức:** vào Settings, mục Rules, tạo một branch ruleset cho nhánh `main`. Bật yêu cầu có Pull Request (để số người duyệt là 0 vì bạn làm một mình) và yêu cầu `check-notes` phải xanh. Từ đó, CI đỏ thì không merge được.

## Lab 2. Gỡ rối những đêm deploy của Vườn Nhỏ

### Mục tiêu

- Nhìn vào một quy trình đang rối và chỉ ra gốc của vấn đề.
- Dùng CALMS để đề xuất cải thiện, bắt đầu từ việc nhỏ.
- Tính và chọn chỉ số DORA để biết cải thiện có hiệu quả không.

### Chuẩn bị

Giấy bút hoặc repo ở Lab 1. Nên mở sẵn [slide](../slides/01-devops-fundamentals.pdf) trang 6 (CALMS) và trang 16 (DORA). Nếu có bạn học cùng, hãy làm riêng rồi so kết quả.

### Tình huống

Vườn Nhỏ là cửa hàng bán cây cảnh online (tình huống giả định). Nhóm kỹ thuật có 6 Dev, 1 tester và 1 người vận hành tên Lâm.

- Mỗi tháng phát hành một lần, vào 22 giờ thứ Sáu. Mỗi lần gom khoảng 40 thay đổi.
- Tester kiểm tra bằng tay trong 3 ngày cuối. Thiếu thời gian thì chỉ thử trang chủ và giỏ hàng.
- Lâm làm theo file hướng dẫn 25 bước: đăng nhập server, chép file, sửa cấu hình, khởi động lại. Chỉ Lâm biết bước nào đã lỗi thời.
- Server staging do ai đó cài từ hai năm trước, phiên bản database khác với production.
- Khi có lỗi, khách nhắn vào fanpage thì nhóm mới biết. Sáng thứ Hai là buổi họp tìm xem lỗi của ai.

**Số liệu 6 tháng qua:** có 10 lần deploy, gồm 6 lần theo lịch và 4 lần vá gấp để xử lý sự cố. Có 4 lần deploy gây sự cố phải can thiệp ngay: 3 lần theo lịch, và 1 lần chính bản vá lại gây lỗi. Trung bình một thay đổi mất 24 ngày từ lúc commit tới production, và mỗi sự cố mất 5 giờ để khôi phục.

### Các bước thực hiện

1. **Tìm vấn đề.** Ghi ít nhất 5 vấn đề. Với mỗi vấn đề, viết hậu quả và chữ cái CALMS liên quan nhất.
2. **Tính chỉ số hiện tại.** Điền 5 chỉ số DORA của Vườn Nhỏ từ số liệu ở trên.
3. **Đề xuất cải thiện theo CALMS.** Mỗi chữ cái một việc cụ thể. Điều kiện: làm được trong 4 tuần, không tuyển thêm người.
4. **Chọn 2 chỉ số để theo dõi.** Chọn một chỉ số tốc độ và một chỉ số về độ bất ổn.
5. **Chọn việc làm đầu tiên.** Viết 3 câu để thuyết phục chủ cửa hàng: làm việc gì trước, vì sao là việc đó, và sau một tháng họ sẽ thấy gì khác.

Nếu dùng repo ở Lab 1, hãy copy khung bài làm này vào `notes/02-vuon-nho.md`, điền dần rồi mở một PR mới:

```markdown
# Gỡ rối những đêm deploy của Vườn Nhỏ

## 1. Vấn đề

| Vấn đề | Hậu quả | CALMS |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

## 2. Chỉ số hiện tại

| Chỉ số | Giá trị hiện tại |
|---|---|
| Change lead time |  |
| Deployment frequency |  |
| Recovery time |  |
| Change fail rate |  |
| Deployment rework rate |  |

## 3. Đề xuất theo CALMS

| | Việc sẽ làm | Ai làm | Biết là xong khi |
|---|---|---|---|
| Culture |  |  |  |
| Automation |  |  |  |
| Lean |  |  |  |
| Measurement |  |  |  |
| Sharing |  |  |  |

## 4. Hai chỉ số theo dõi

| Chỉ số | Hiện tại | Mục tiêu sau 3 tháng | Lấy số từ đâu |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |

## 5. Việc làm đầu tiên

```

### Tự chấm

Đạt cột "Ổn" ở cả 5 dòng là hoàn thành.

| Tiêu chí | Cần làm lại | Ổn | Rất tốt |
|---|---|---|---|
| Tìm vấn đề | Dưới 5 vấn đề, hoặc chỉ nói "thiếu công cụ" | Đủ 5, có hậu quả đi kèm | Chỉ ra được các vấn đề kéo theo nhau thế nào |
| Tính DORA | Sai từ 2 chỉ số trở lên | Đúng ít nhất 4 chỉ số | Đúng cả 5 và nói được con số nào đáng lo nhất |
| Đề xuất | Chung chung, như "áp dụng DevOps" | Mỗi chữ CALMS có một việc cụ thể | Có người làm và dấu hiệu nhận biết đã xong |
| Chọn chỉ số | Chỉ đo tốc độ | Có cả tốc độ và độ bất ổn | Biết lấy số từ đâu mà không tốn công |
| Việc đầu tiên | Làm lại mọi thứ cùng lúc | Một việc nhỏ, xong trong 4 tuần | Việc nhỏ đó mở đường cho các việc sau |

<details>
<summary>Xem bài mẫu Lab 2 (hãy tự làm trước)</summary>

Đây chỉ là một hướng làm. Đề xuất của bạn khác mà có lý do rõ ràng thì vẫn tốt.

| Chỉ số | Giá trị | Cách tính |
|---|---|---|
| Change lead time | 24 ngày | Cho sẵn trong số liệu |
| Deployment frequency | Khoảng 1,7 lần mỗi tháng | 10 lần deploy chia cho 6 tháng |
| Recovery time | 5 giờ | Cho sẵn trong số liệu |
| Change fail rate | 40% | 4 lần gây sự cố trên 10 lần deploy |
| Deployment rework rate | 40% | 4 lần vá gấp trên 10 lần deploy |

| CALMS | Vấn đề | Việc có thể làm trong 4 tuần |
|---|---|---|
| Culture | Họp để tìm người có lỗi | Đổi câu hỏi của buổi họp thành "quy trình hở ở đâu". Mỗi sự cố chốt một việc cần sửa. |
| Automation | 25 bước làm tay, test tay | Viết script cho những bước chép file và khởi động lại. Thêm test tự động cho luồng mua hàng. |
| Lean | Gom 40 thay đổi mỗi lần | Phát hành mỗi tuần, vào giờ hành chính, mỗi lần dưới 10 thay đổi. |
| Measurement | Khách báo mới biết có lỗi | Đặt cảnh báo khi tỷ lệ lỗi hoặc thời gian phản hồi vượt ngưỡng. Ghi lại ngày giờ mỗi lần deploy. |
| Sharing | Chỉ Lâm biết cách deploy | Đưa hướng dẫn vào Git. Mỗi tuần một Dev deploy cùng Lâm. |

**Chọn gì trước?** Hợp lý nhất là viết script deploy và đưa nó vào Git. Việc này nhỏ, giảm lỗi thao tác ngay, và khi deploy đã nhẹ thì mới phát hành hằng tuần được.

Hai chỉ số nên theo dõi là **change lead time** và **change fail rate**: một cái cho biết có nhanh hơn không, cái kia nhắc rằng nhanh mà hỏng nhiều thì chưa phải tiến bộ. Còn staging lệch với production thì để đợt sau, khi học tới Infrastructure as Code.

</details>

## Quiz nhanh

Mỗi câu chỉ có một đáp án đúng nhất. Hãy ghi đáp án của bạn ra trước, rồi mới bấm mở.

### Câu 1

Cách hiểu nào về DevOps là sát nhất?

- **A.** Bộ công cụ gồm Jenkins, Docker và Kubernetes
- **B.** Một team đứng giữa, nhận code từ Dev rồi chuyển cho Ops
- **C.** Cách làm việc để Dev và Ops cùng chịu trách nhiệm tới khi thay đổi đến tay người dùng
- **D.** Để Dev làm luôn việc của Ops nhằm tiết kiệm người

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** DevOps là cách làm việc với mục tiêu chung. Công cụ chỉ hỗ trợ, còn một team trung chuyển ở giữa sẽ dựng thêm một bức tường mới. ([Slide trang 5](../slides/01-devops-fundamentals.pdf))

</details>

### Câu 2

Sau sự cố, cả nhóm ngồi lại tìm xem quy trình hở ở đâu, thay vì tìm người để trách. Đây là chữ nào trong CALMS?

- **A.** Culture
- **B.** Automation
- **C.** Lean
- **D.** Measurement

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Coi sự cố là dịp để học thuộc về Culture. Khi không sợ bị trách, mọi người mới kể đúng chuyện đã xảy ra. ([Slide trang 6](../slides/01-devops-fundamentals.pdf))

</details>

### Câu 3

Một dự án 6 tháng làm theo Waterfall, và yêu cầu bị hiểu sai ngay từ tháng đầu. Điều gì dễ xảy ra nhất?

- **A.** Sai lệch lộ ra sau vòng đầu tiên
- **B.** Gần cuối dự án mới phát hiện ra sai lệch
- **C.** Người dùng phải cập nhật quá nhiều bản nhỏ
- **D.** Khâu kiểm thử được bỏ qua hoàn toàn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Waterfall đi một mạch nên người dùng chỉ thấy sản phẩm ở cuối. Phát hiện sớm sau từng vòng là điểm mạnh của Agile. ([Slide trang 10](../slides/01-devops-fundamentals.pdf))

</details>

### Câu 4

DevOps và Agile liên quan với nhau thế nào?

- **A.** DevOps ra đời để thay thế Agile
- **B.** Agile dành cho Dev, DevOps dành cho Ops
- **C.** Phải bỏ sprint thì mới làm được DevOps
- **D.** DevOps nối dài Agile tới khâu vận hành

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Agile giúp làm đúng thứ cần làm, DevOps giúp thứ đó tới tay người dùng và chạy ổn. Nhiều nhóm dùng cả hai cùng lúc. ([Slide trang 11](../slides/01-devops-fundamentals.pdf))

</details>

### Câu 5

Đâu là mô tả đúng về Continuous Integration?

- **A.** Mọi thay đổi tự động lên thẳng production
- **B.** Code được gộp thường xuyên, mỗi lần đều tự động build và test
- **C.** Gom thay đổi của cả tháng rồi test một lượt
- **D.** Cuối sprint có một người gộp code cho cả nhóm

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Điểm cốt lõi của CI là gộp sớm, gộp nhỏ và kiểm tra tự động. Tự động lên thẳng production là Continuous Deployment. ([Slide trang 14](../slides/01-devops-fundamentals.pdf))

</details>

### Câu 6

Bản nào qua hết pipeline cũng sẵn sàng phát hành, nhưng cần một người bấm nút thì mới lên production. Nhóm này đang làm gì?

- **A.** Continuous Deployment
- **B.** Infrastructure as Code
- **C.** Continuous Delivery
- **D.** Mới chỉ có CI

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Luôn sẵn sàng phát hành và con người quyết định thời điểm là Continuous Delivery. Nếu bỏ luôn bước bấm nút thì thành Continuous Deployment. ([Slide trang 14](../slides/01-devops-fundamentals.pdf))

</details>

### Câu 7

Tháng này nhóm deploy 20 lần, trong đó 3 lần phải rollback ngay. Con số 15% là chỉ số DORA nào?

- **A.** Deployment frequency
- **B.** Change lead time
- **C.** Recovery time
- **D.** Change fail rate

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** 3 trên 20 là tỷ lệ lần deploy phải can thiệp ngay, tức change fail rate. Deployment frequency ở đây là 20 lần mỗi tháng. ([Slide trang 16](../slides/01-devops-fundamentals.pdf))

</details>

### Câu 8

Vì sao container thường khởi động nhanh hơn máy ảo?

- **A.** Vì dùng chung kernel của máy chủ, không phải khởi động cả một hệ điều hành
- **B.** Vì container không cần tới thư viện nào
- **C.** Vì container luôn chạy trên phần cứng mạnh hơn
- **D.** Vì hypervisor ưu tiên CPU cho container

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Máy ảo phải khởi động hệ điều hành riêng, container thì không. Container vẫn mang theo thư viện mà ứng dụng cần. ([Slide trang 20–21](../slides/01-devops-fundamentals.pdf))

</details>

### Câu 9

Bạn có 40 container trên 5 server, cần tự chạy lại container hỏng và tăng số bản khi đông khách. Công cụ nào sinh ra cho việc này?

- **A.** Git
- **B.** Kubernetes
- **C.** Hypervisor
- **D.** Terraform

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Đây là việc điều phối, đúng vai của Kubernetes. Trên từng server vẫn cần một runtime như containerd để thật sự chạy container. ([Slide trang 21](../slides/01-devops-fundamentals.pdf))

</details>

### Câu 10

Khi dùng PaaS, phần nào vẫn là việc của bạn?

- **A.** Vá lỗi hệ điều hành của máy chủ
- **B.** Thay ổ cứng bị hỏng
- **C.** Quản lý lớp ảo hóa
- **D.** Ứng dụng, dữ liệu và phân quyền

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** PaaS lo từ hệ điều hành trở xuống, cùng middleware và database. Dữ liệu và phân quyền luôn là phần của bạn, kể cả khi dùng SaaS. ([Slide trang 22](../slides/01-devops-fundamentals.pdf))

</details>

### Câu 11

Ai đó mở nhầm một port trên production. Hạ tầng được quản lý bằng IaC và mọi thay đổi đều qua Git. Nhóm được lợi gì rõ nhất?

- **A.** Từ nay không ai mở nhầm port được nữa
- **B.** Không cần theo dõi hệ thống nữa
- **C.** Xem được ai đổi gì, khi nào, và đưa cấu hình về bản cũ
- **D.** Server xử lý request nhanh hơn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** IaC cho bạn lịch sử, khả năng review và cách quay lại. Nó giảm sai sót nhưng không chặn hết, nên vẫn cần review và theo dõi. ([Slide trang 23](../slides/01-devops-fundamentals.pdf))

</details>

### Câu 12

Dashboard báo trang web chậm hẳn từ 14:12. Bạn muốn biết request nằm chờ lâu nhất ở service nào. Nên xem gì trước?

- **A.** Traces
- **B.** Metrics về CPU
- **C.** Logs của một server bất kỳ
- **D.** Lịch sử commit

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Traces cho thấy một request đi qua những service nào và tốn bao lâu ở mỗi nơi. Biết chỗ rồi mới mở logs của service đó để tìm lý do. ([Slide trang 26](../slides/01-devops-fundamentals.pdf))

</details>

## Bạn đang ở đâu?

| Số câu đúng | Nên làm gì tiếp |
|---|---|
| 10 đến 12 | Bạn đã nắm chắc Module 1, sang [Module 2](../../02-linux/README.md) được rồi. |
| 7 đến 9 | Khá ổn. Xem lại các trang slide ghi cạnh những câu bị sai. |
| Dưới 7 | Không sao cả. Đọc lại [bài giảng](../notes/01-devops-fundamentals.md) một lượt, ngày mai làm lại quiz. |

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) nhé.
