# Bài 02: Jenkins, cài đặt và viết pipeline

> Xem bản trình chiếu có sơ đồ đầy đủ: [02-jenkins-pipeline.pdf](../slides/02-jenkins-pipeline.pdf) | Thực hành: [Lab & Quiz](../labs/01-02-cicd-jenkins-lab-quiz.md) | [Mục lục Module 6](../README.md)

Bạn cần [Bài 01](01-cicd-fundamentals.md) và Docker ở mức Module 4. Phiên bản dùng trong bài: Jenkins LTS 2.580.3, Java 21.

## 1. Jenkins và kiến trúc

*Slide trang 3 đến 8*

Jenkins là server mã nguồn mở chạy việc tự động, do **bạn** cài, vá và sao lưu. Nên chọn khi mạng kín, phải build trên máy đặc biệt, hoặc đã có sẵn. Nhóm nhỏ để code ở GitHub hay GitLab thường dùng CI có sẵn đỡ việc hơn.

| Từ | Nghĩa |
|---|---|
| Controller | Tiến trình chính: giao diện, lịch, cấu hình. Đừng để nó chạy build |
| Agent | Máy hoặc container chạy `agent.jar`, nơi build chạy |
| Executor | Một chỗ chạy việc trên node |
| Label | Nhãn gắn cho node. Pipeline đòi nhãn, không đòi tên máy |
| Workspace | Thư mục làm việc của job, còn lại giữa các lần chạy |

```mermaid
flowchart LR
  U[Trình duyệt] --> C[Controller]
  A1[agent1: python] -->|WebSocket| C
  A2[agent2: docker] -->|WebSocket| C
  C --> G[Git server]
```

Không có executor rảnh mang đúng nhãn thì build đứng trong hàng đợi.

### JENKINS_HOME

`/var/jenkins_home` (Docker) hoặc `/var/lib/jenkins` (gói cài) chứa job, log, plugin, agent và credentials. Không có database: sao lưu thư mục này là sao lưu Jenkins. Thư mục `secrets/` giải mã được `credentials.xml`, nên bảo vệ bản sao lưu cẩn thận.

### Plugin

Gần như mọi tính năng là plugin. Cài ít, ghi danh sách vào `plugins.txt`, cài bằng `jenkins-plugin-cli`, và theo dõi security advisory.

## 2. Cài đặt và cấu hình

*Slide trang 9 đến 14*

| Cách | Dùng khi |
|---|---|
| Gói apt, dnf | Một máy ảo hoặc EC2 dành riêng |
| Image `jenkins/jenkins` | Lab, server đã dùng Docker. Gắn volume cho `/var/jenkins_home` |
| Helm chart | Đã có Kubernetes, agent là Pod sinh ra cho từng build |

Jenkins hiện cần **Java 21 hoặc 25** cho cả controller lẫn agent. Hướng dẫn cũ ghi Java 11 hay 17 không còn đúng.

### Cài trên Ubuntu

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre

sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ |
  sudo tee /etc/apt/sources.list.d/jenkins.list

sudo apt update
sudo apt install -y jenkins
systemctl status jenkins
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Trên Rocky Linux, lấy file repo ở `pkg.jenkins.io/rpm-stable`, cài `java-21-openjdk` rồi `jenkins`, bật bằng `systemctl enable --now jenkins` và mở port bằng firewalld.

### Lần đầu mở

Mở khóa, chọn plugin, tạo admin, đặt URL, rồi khóa lại:

- Manage Jenkins, Nodes, Built-In Node: `Number of executors` = 0.
- Manage Jenkins, Security: đặt Security Realm và Authorization; người chưa đăng nhập không được đọc gì.

> [!WARNING]
> Đừng mở port 8080 của Jenkins ra Internet. Đặt sau VPN hoặc reverse proxy có HTTPS, và đừng dùng mật khẩu kiểu `admin/admin`.

### Nối agent

| Kiểu | Ai mở kết nối |
|---|---|
| Inbound (WebSocket) | Agent gọi controller |
| SSH | Controller SSH vào agent |
| Cloud | Plugin tự tạo rồi hủy agent |

Tạo node ở Manage Jenkins, Nodes, New Node. Trang của node hiện lệnh chạy agent kèm `secret`.

### Cấu hình bằng file

Plugin Configuration as Code đọc file YAML qua biến `CASC_JENKINS_CONFIG`. Bí mật lấy từ biến môi trường nên file commit được.

```yaml
jenkins:
  numExecutors: 0
  nodes:
    - permanent:
        name: agent1
        labelString: python
        numExecutors: 2
        remoteFS: /home/jenkins/agent
        launcher:
          inbound:
            webSocket: true
```

## 3. Viết Jenkinsfile

*Slide trang 15 đến 22*

`Jenkinsfile` nằm trong repo, cạnh code. Đây là cú pháp **Declarative**:

```groovy
pipeline {
  agent { label 'python' }
  options {
    timeout(time: 10, unit: 'MINUTES')
    disableConcurrentBuilds()
  }
  stages {
    stage('Test') {
      steps {
        sh 'pytest-3 -q --junitxml=reports/junit.xml'
      }
      post {
        always { junit 'reports/junit.xml' }
      }
    }
  }
}
```

Tạo job: New Item, Pipeline, Definition chọn **Pipeline script from SCM**.

### Trạng thái và post

| Trạng thái | Nghĩa |
|---|---|
| `SUCCESS` | Đạt |
| `UNSTABLE` | Chạy được nhưng có vấn đề, ví dụ `junit` thấy test hỏng mà lệnh test trả 0 |
| `FAILURE` | Một step lỗi |
| `ABORTED` | Bị dừng hoặc quá `timeout` |

Khối `post` chạy dù đã hỏng: `always`, `success`, `failure`, `unstable`, `changed`, `fixed`, `cleanup`.

### when, input, parameters

- `when` sai thì stage bị bỏ qua, ví dụ `when { branch 'main' }` trong Multibranch.
- `input` dừng chờ người bấm.
- `parameters` cho nhập giá trị khi bấm Build with Parameters; Jenkins chỉ biết chúng sau khi file đã chạy một lần.

> [!TIP]
> `agent` khai ở đầu file thì lúc chờ duyệt vẫn giữ executor. Dự án thật nên để `agent none` ở đầu và khai agent theo stage.

### Song song và stash

`parallel` chạy các stage cùng lúc, `failFast true` dừng cả nhóm khi một nhánh hỏng. Stage khác có thể ở máy khác, nên gửi file bằng `stash` và `unstash`. Gói cần giữ lâu thì `archiveArtifacts` hoặc đẩy lên kho artifact.

### Credentials

```groovy
environment {
  DEPLOY_TOKEN = credentials('deploy-token')
}
```

Log hiện `****`, nhưng ai sửa được `Jenkinsfile` vẫn gửi được bí mật đi chỗ khác.

Luôn dùng nháy đơn cho lệnh có biến nhạy cảm hoặc dữ liệu người dùng nhập:

```groovy
sh 'curl -H "X-Token: $TOKEN" "$URL"'
```

Nháy kép để Groovy ghép giá trị vào script trước khi shell đọc, nên một tham số như `x; cat /etc/passwd` thành lệnh thật.

## 4. Trigger và vận hành

*Slide trang 23 đến 28*

| Cách | Khai |
|---|---|
| Webhook GitHub | Payload URL `https://jenkins.example.com/github-webhook/`, bật "GitHub hook trigger for GITScm polling" |
| Poll SCM | `triggers { pollSCM('H/2 * * * *') }` |
| Theo lịch | `triggers { cron('H 2 * * *') }` |

- **Multibranch Pipeline** tạo một job cho mỗi nhánh và Pull Request có `Jenkinsfile`. Đừng cấp credentials production cho PR từ fork.
- **Shared Library** gom đoạn lặp lại vào `vars/`, gọi bằng `@Library('ci-chung@v1.2.0') _`. Ghim tag và review như code production.

### Giữ Jenkins sống

- Cập nhật LTS đều (khoảng 4 tuần một bản), đọc upgrade guide, thử trên bản sao.
- Vá ngay khi có advisory. Ví dụ advisory 28/10/2026 được sửa trong LTS 2.580.2.
- Sao lưu `JENKINS_HOME` hằng ngày và thử khôi phục.
- Đặt `buildDiscarder(logRotator(numToKeepStr: '30'))`.

### Tìm lỗi

| Bạn thấy | Thường là do |
|---|---|
| `There are no nodes with the label` | Sai nhãn hoặc agent chưa nối |
| `python3: not found` | Công cụ chưa cài trên agent |
| `exit code 128` khi checkout | Sai URL hoặc thiếu credentials Git |
| `Scripts not permitted to use method` | Sandbox chặn |
| Build treo | Lệnh chờ nhập, `input` chưa ai bấm, thiếu `timeout` |

> [!NOTE]
> Trang Pipeline Syntax trong mỗi job sinh sẵn code cho từng step. Replay cho sửa thử một lần mà không commit.

## Những điều đáng nhớ

- Controller không build; việc chạy ở agent, chọn bằng nhãn.
- Jenkinsfile, `casc.yaml`, `plugins.txt`: mọi thứ thành file trong Git.
- Nháy đơn cho `sh`.
- Server là của bạn: vá, sao lưu, thử khôi phục.

## Câu hỏi tự kiểm tra

1. Build đứng trong hàng đợi, bạn xem gì trước?
2. Vì sao không nên chạy build trên controller?
3. `post { success }` và `post { always }` khác nhau khi test hỏng ra sao?

---

Tiếp theo: [Lab & Quiz](../labs/01-02-cicd-jenkins-lab-quiz.md), rồi [Bài 03: CodePipeline](03-aws-codepipeline.md). Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues).
