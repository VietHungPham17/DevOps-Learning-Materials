# Lab & Quiz: Nền tảng CI/CD và Jenkins, Bài 01 và 02

> Bản in khổ A4: [01-02-cicd-jenkins-lab-quiz.pdf](01-02-cicd-jenkins-lab-quiz.pdf) | Xem lại bài giảng: [Bài 01](../notes/01-cicd-fundamentals.md), [Bài 02](../notes/02-jenkins-pipeline.md)

Ba lab đi theo thứ tự: tự viết một CI nhỏ bằng Git hook để thấy phần ruột, dựng Jenkins có agent và viết pipeline, rồi thêm deploy, duyệt tay và rollback cho `shop-api`.

| Phần | Nội dung | Thời gian |
|---|---|---|
| Lab 1 | CI tối giản bằng Git hook, không cần công cụ gì thêm | 30 phút |
| Lab 2 | Jenkins trong Docker, một agent, pipeline từ `Jenkinsfile` | 75 phút |
| Lab 3 | Duyệt tay, deploy, che bí mật, rollback | 45 phút |
| Quiz | 14 câu tình huống, đáp án ở cuối | 20 phút |

Lệnh chạy trên máy lab `lab01` (Ubuntu 26.04) có Docker Engine. User chưa thuộc nhóm `docker` thì thêm `sudo` trước mỗi lệnh `docker`. Lab 2 và 3 cần khoảng 3 GB đĩa trống và 2 GB RAM trống. Mọi thứ chạy trong máy, không cần tài khoản cloud hay GitHub. Lab đã chạy thử với Jenkins 2.580.3 ngày 25/12/2026.

## Lab 1. CI tối giản bằng Git hook

**Mục tiêu:** mỗi lần push vào `main`, máy tự kiểm tra, test và đóng gói. Test hỏng thì không có gói.

### Chuẩn bị

- [ ] lab01 có `git` và `python3` (chỉ dùng thư viện chuẩn).
- [ ] Đã xem Bài 01.

### Các bước

#### Bước 1. Tạo repo và thư mục chứa gói

Repo "bare" đóng vai Git server. Thư mục `artifacts` là kho gói.

```bash
mkdir -p ~/ci-lab/artifacts ~/ci-lab/shop-api
git init --bare -b main ~/ci-lab/shop-api.git
cd ~/ci-lab/shop-api
```

#### Bước 2. Viết ứng dụng và test

Tạo hai file sau trong `~/ci-lab/shop-api`.

File `app.py` (chỉ dùng thư viện chuẩn):

```python
"""shop-api: API bán hàng nhỏ, chỉ dùng thư viện chuẩn của Python."""
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path

PORT = 8080
VERSION_FILE = Path(__file__).with_name("VERSION")
PRODUCTS = [
    {"id": 1, "name": "Bàn phím", "price": 450000},
    {"id": 2, "name": "Chuột", "price": 220000},
]


def version():
    return VERSION_FILE.read_text().strip() if VERSION_FILE.exists() else "dev"


def route(path):
    if path == "/health":
        return 200, {"status": "ok", "version": version()}
    if path == "/products":
        return 200, PRODUCTS
    return 404, {"error": "not found"}


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        code, data = route(self.path)
        body = json.dumps(data, ensure_ascii=False).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)


if __name__ == "__main__":
    ThreadingHTTPServer(("0.0.0.0", PORT), Handler).serve_forever()
```

File `test_app.py` chứa ba test:

```python
import unittest

from app import route


class RouteTest(unittest.TestCase):
    def test_health(self):
        code, data = route("/health")
        self.assertEqual(code, 200)
        self.assertEqual(data["status"], "ok")

    def test_gia_duong(self):
        code, data = route("/products")
        self.assertEqual(code, 200)
        self.assertTrue(all(p["price"] > 0 for p in data))

    def test_duong_dan_la(self):
        self.assertEqual(route("/khong-co")[0], 404)


if __name__ == "__main__":
    unittest.main()
```

#### Bước 3. Commit

```bash
git init -b main
git config user.name an
git config user.email an@example.com
git add app.py test_app.py
git commit -m "shop-api: health va products"
git remote add origin ~/ci-lab/shop-api.git
```

#### Bước 4. Viết pipeline thành một hook

Git chạy file `hooks/post-receive` của repo server sau khi nhận commit. Tạo file này ở `~/ci-lab/shop-api.git/hooks/post-receive`.

File `post-receive` đầy đủ:

```bash
#!/usr/bin/env bash
# CI tối giản: chạy mỗi khi repo này nhận được commit mới.
set -euo pipefail
while read -r _ new ref; do
  [ "$ref" = "refs/heads/main" ] || continue
  sha=${new:0:7}
  work=$(mktemp -d)
  git archive "$new" | tar -x -C "$work"
  cd "$work"
  echo "== 1/3 Kiểm tra cú pháp ($sha)"
  python3 -m py_compile app.py
  echo "== 2/3 Test"
  python3 -m unittest -q
  echo "== 3/3 Đóng gói"
  echo "$sha" > VERSION
  tar -czf "$HOME/ci-lab/artifacts/shop-api-$sha.tar.gz" app.py VERSION
  echo "OK: shop-api-$sha.tar.gz"
done
```

Cấp quyền chạy, rồi push:

```bash
chmod +x ~/ci-lab/shop-api.git/hooks/post-receive
git push -u origin main
ls ~/ci-lab/artifacts
```

Kết quả mong đợi (mã commit của bạn sẽ khác, đã lược bớt):

```text
remote: == 1/3 Kiểm tra cú pháp (eb3aceb)
remote: == 2/3 Test
remote: Ran 3 tests in 0.000s
remote: OK
remote: == 3/3 Đóng gói
remote: OK: shop-api-eb3aceb.tar.gz
shop-api-eb3aceb.tar.gz
```

#### Bước 5. Làm hỏng một test

Đổi giá một sản phẩm thành số âm rồi push.

```bash
sed -i 's/"price": 220000/"price": -1/' app.py
git commit -am "doi gia chuot"
git push
ls ~/ci-lab/artifacts
```

Kết quả mong đợi: log báo lỗi và không có gói mới.

```text
remote: FAIL: test_gia_duong (test_app.RouteTest.test_gia_duong)
remote: AssertionError: False is not true
remote: FAILED (failures=1)
shop-api-eb3aceb.tar.gz
```

Để ý: push **vẫn thành công**. `post-receive` chạy sau khi server đã nhận commit, nên CI chỉ báo tin. Muốn chặn thì dùng bảo vệ nhánh kèm check bắt buộc (Module 5), hoặc hook `pre-receive`.

#### Bước 6. Sửa bằng revert

```bash
git revert --no-edit HEAD
git push
ls ~/ci-lab/artifacts
```

Bây giờ có hai gói: gói đầu và gói của commit revert.

### Tự kiểm tra

- [ ] Giải thích được dòng `set -euo pipefail` giúp pipeline dừng khi test hỏng.
- [ ] Biết vì sao gói được build từ `git archive` chứ không từ thư mục đang sửa dở.
- [ ] Chỉ ra được gói nào ứng với commit nào.

### Dọn dẹp

```bash
cd ~
rm -rf ~/ci-lab
```

## Lab 2. Jenkins với một agent và pipeline đầu tiên

**Mục tiêu:** dựng Jenkins bằng file cấu hình, controller không chạy build, agent nối về, và pipeline đọc từ repo.

### Chuẩn bị

- [ ] Docker chạy được: `docker run --rm hello-world`.
- [ ] Port 8090 còn trống. Trình duyệt trên máy bạn mở được lab01 (dùng `http://127.0.0.1:8090` nếu máy ảo tự chuyển port, không thì dùng IP của lab01).
- [ ] Đã xem Bài 02.

### Các bước

#### Bước 1. Viết bốn file dựng Jenkins

```bash
mkdir -p ~/jenkins-lab
cd ~/jenkins-lab
```

File `Dockerfile.jenkins` dựng controller:

```dockerfile
FROM jenkins/jenkins:2.580.3-lts-jdk21
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt
COPY casc.yaml /usr/share/jenkins/casc.yaml
ENV CASC_JENKINS_CONFIG=/usr/share/jenkins/casc.yaml
ENV JAVA_OPTS="-Djenkins.install.runSetupWizard=false -Xmx512m"
```

File `plugins.txt` liệt kê plugin:

```text
workflow-aggregator
git
configuration-as-code
credentials-binding
junit
timestamper
pipeline-graph-view
```

File `casc.yaml` cấu hình Jenkins:

```yaml
jenkins:
  numExecutors: 0
  securityRealm:
    local:
      allowsSignup: false
      users:
        - id: an
          password: "${ADMIN_PASSWORD}"
  authorizationStrategy:
    loggedInUsersCanDoAnything:
      allowAnonymousRead: false
  nodes:
    - permanent:
        name: agent1
        labelString: python
        numExecutors: 2
        remoteFS: /home/jenkins/agent
        launcher:
          inbound:
            webSocket: true
credentials:
  system:
    domainCredentials:
      - credentials:
          - string:
              scope: GLOBAL
              id: deploy-token
              secret: "${DEPLOY_TOKEN}"
unclassified:
  location:
    url: http://localhost:8090/
```

File `Dockerfile.agent` dựng agent có Python:

```dockerfile
FROM jenkins/inbound-agent:3398.v6017b_7079644-2-jdk21
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends python3 python3-pytest curl \
 && mkdir /releases && chown jenkins:jenkins /releases
USER jenkins
```

Phiên bản plugin đã cài lúc thử: `workflow-aggregator 608.v67378e9d3db_1`, `git 5.11.1`, `configuration-as-code 2165.vcf993974c8eb_`, `junit 1458.1460.vd53b_087eeb_2c`. File trên lấy bản mới nhất hợp với Jenkins đang dùng. Server thật nên ghim `tên:phiên-bản`.

#### Bước 2. Build hai image

```bash
docker build -t ci-jenkins:lab -f Dockerfile.jenkins .
docker build -t ci-agent:lab -f Dockerfile.agent .
```

#### Bước 3. Tạo mạng, volume và mật khẩu

```bash
docker network create ci
docker volume create ci-home
docker volume create ci-releases
printf 'ADMIN_PASSWORD=%s\nDEPLOY_TOKEN=%s\n' \
  "$(openssl rand -hex 8)" "$(openssl rand -hex 16)" > jenkins.env
chmod 600 jenkins.env
grep ADMIN jenkins.env
```

Ghi lại mật khẩu vừa in. Đừng commit `jenkins.env`.

#### Bước 4. Chạy controller

```bash
docker run -d --name ci-jenkins --network ci -p 8090:8080 --memory 1g \
  -v ci-home:/var/jenkins_home --env-file jenkins.env ci-jenkins:lab
```

Đợi chừng nửa phút rồi kiểm tra:

```bash
docker logs ci-jenkins 2>&1 | grep "fully up"
```

Kết quả mong đợi:

```text
INFO	hudson.lifecycle.Lifecycle#onReady: Jenkins is fully up and running
```

Mở `http://127.0.0.1:8090`, đăng nhập bằng user `an` và mật khẩu ở Bước 3. Không có trình hướng dẫn cài đặt vì `casc.yaml` đã khai sẵn mọi thứ.

#### Bước 5. Nối agent

Vào **Manage Jenkins**, **Nodes**, **agent1**. Node đang offline, trang này hiện lệnh có đoạn `-secret`. Chép chuỗi sau `-secret`.

Chạy lệnh dưới, dán secret rồi nhấn Enter (màn hình không hiện chữ):

```bash
read -r -s AGENT_SECRET
```

```bash
docker run -d --name ci-agent --network ci --memory 384m \
  -e JENKINS_URL=http://ci-jenkins:8080/ -e JENKINS_AGENT_NAME=agent1 \
  -e JENKINS_SECRET="$AGENT_SECRET" -e JENKINS_WEB_SOCKET=true \
  -v ci-releases:/releases ci-agent:lab
```

```bash
docker logs ci-agent 2>&1 | tail -n 2
```

Kết quả mong đợi: dòng cuối là `INFO: Connected`, và trang agent1 hết chữ offline.

#### Bước 6. Tạo repo và Git server nhỏ

```bash
mkdir -p ~/jenkins-lab/git ~/jenkins-lab/shop-api
git init --bare -b main ~/jenkins-lab/git/shop-api.git
cd ~/jenkins-lab/shop-api
```

Chép `app.py` và `test_app.py` giống Lab 1 vào thư mục này. Nếu đã xóa, hai file nằm ở Lab 1, Bước 2. Thêm file thử gói:

File `smoke.py` chạy thử đúng gói đã đóng:

```python
"""Chạy thử đúng gói vừa đóng: python3 smoke.py <thư mục đã giải nén> <phiên bản>"""
import json
import sys
import threading
import urllib.request
from http.server import ThreadingHTTPServer

sys.path.insert(0, sys.argv[1])
import app  # noqa: E402

server = ThreadingHTTPServer(("127.0.0.1", 0), app.Handler)
threading.Thread(target=server.serve_forever, daemon=True).start()
url = f"http://127.0.0.1:{server.server_port}/health"
with urllib.request.urlopen(url, timeout=5) as response:
    data = json.load(response)
assert data == {"status": "ok", "version": sys.argv[2]}, data
print("Smoke test đạt:", data)
```

#### Bước 7. Viết Jenkinsfile

File `Jenkinsfile` đầy đủ:

```groovy
pipeline {
  agent { label 'python' }

  options {
    timestamps()
    timeout(time: 10, unit: 'MINUTES')
    disableConcurrentBuilds()
  }
  triggers { pollSCM('H/2 * * * *') }

  stages {
    stage('Kiem tra') {
      steps {
        sh 'python3 -m py_compile app.py'
      }
    }
    stage('Test') {
      steps {
        sh 'pytest-3 -q --junitxml=reports/junit.xml'
      }
      post {
        always {
          junit 'reports/junit.xml'
        }
      }
    }
    stage('Dong goi') {
      steps {
        script {
          env.VERSION = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
        }
        sh '''
          echo "$VERSION" > VERSION
          tar -czf "shop-api-$VERSION.tar.gz" app.py VERSION
        '''
        archiveArtifacts artifacts: "shop-api-${env.VERSION}.tar.gz", fingerprint: true
      }
    }
    stage('Smoke test') {
      steps {
        sh '''
          dir=$(mktemp -d)
          tar -xzf "shop-api-$VERSION.tar.gz" -C "$dir"
          python3 smoke.py "$dir" "$VERSION"
        '''
      }
    }
  }
}
```

```bash
git init -b main
git config user.name an
git config user.email an@example.com
git add app.py test_app.py smoke.py Jenkinsfile
git commit -m "Them Jenkinsfile"
git remote add origin ~/jenkins-lab/git/shop-api.git
git push -u origin main
docker run -d --name ci-git --network ci --user "$(id -u):$(id -g)" --memory 64m \
  -v ~/jenkins-lab/git:/srv/git:ro --entrypoint git ci-agent:lab \
  daemon --reuseaddr --export-all --base-path=/srv/git /srv/git
docker exec ci-agent git ls-remote git://ci-git/shop-api.git
```

Lệnh cuối in ra mã commit kèm `refs/heads/main`. Git daemon không có xác thực và ở đây chỉ cho đọc; dùng cho lab, đừng dùng cho dự án thật.

#### Bước 8. Tạo job và chạy

Trên giao diện: **New Item**, tên `shop-api`, chọn **Pipeline**, **OK**. Ở mục Pipeline đặt:

| Ô | Giá trị |
|---|---|
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | `git://ci-git/shop-api.git` |
| Branch Specifier | `*/main` |
| Script Path | `Jenkinsfile` |

Bấm **Save**, rồi **Build Now**. Mở build #1, chọn **Console Output**. Kết quả mong đợi (đã lược, mã commit của bạn sẽ khác):

```text
Running on agent1 in /home/jenkins/agent/workspace/shop-api
+ pytest-3 -q --junitxml=reports/junit.xml
3 passed in 0.04s
+ tar -czf shop-api-1-77ac347.tar.gz app.py VERSION
Archiving artifacts
Smoke test đạt: {'status': 'ok', 'version': '1-77ac347'}
Finished: SUCCESS
```

Trang build có file `shop-api-1-...tar.gz` để tải và mục kết quả test.

#### Bước 9. Push một lỗi và để Jenkins tự phát hiện

```bash
sed -i 's/"price": 220000/"price": -1/' app.py
git commit -am "doi gia chuot"
git push
```

Không bấm gì. Trong khoảng 2 phút có build mới ghi **Started by an SCM change**. Kết quả mong đợi:

```text
FAILED test_app.py::RouteTest::test_gia_duong - AssertionError: False is not true
Stage "Dong goi" skipped due to earlier failure(s)
Stage "Smoke test" skipped due to earlier failure(s)
Finished: FAILURE
```

Sửa lại:

```bash
git revert --no-edit HEAD
git push
```

### Tự kiểm tra

- [ ] Log ghi `Running on agent1`, không build nào chạy trên controller.
- [ ] Giải thích được vì sao `junit` vẫn có kết quả khi test hỏng.
- [ ] Biết vì sao `triggers` chỉ có hiệu lực sau lần chạy đầu tiên.

### Dọn dẹp

Làm Lab 3 ngay thì **giữ nguyên**. Dừng hẳn thì chạy phần dọn ở cuối Lab 3 (bỏ `ci-prod` khỏi lệnh đầu).

## Lab 3. Duyệt tay, deploy và rollback

**Mục tiêu:** bản đạt test được người duyệt đưa lên "production" ở port 8080, và lùi về bản cũ được bằng một lần bấm.

### Chuẩn bị

- [ ] Đã xong Lab 2, ba container `ci-jenkins`, `ci-agent`, `ci-git` đang chạy.
- [ ] Port 8080 trên lab01 còn trống.

### Các bước

#### Bước 1. Dựng máy production giả

Máy này là một container đọc file `current.txt` trong volume `ci-releases`. Tạo file sau trong `~/jenkins-lab`.

File `prod.sh` chạy bản đang được chọn:

```bash
#!/bin/sh
# Máy "production" giả. current.txt đổi thì script thoát, Docker khởi động lại.
cur=$(cat /releases/current.txt 2>/dev/null)
if [ -n "$cur" ]; then
  dir=$(mktemp -d)
  tar -xzf "/releases/$cur" -C "$dir"
  python "$dir/app.py" &
  echo "Đang chạy $cur"
fi
while [ "$(cat /releases/current.txt 2>/dev/null)" = "$cur" ]; do
  sleep 2
done
echo "current.txt đã đổi, khởi động lại"
```

```bash
cd ~/jenkins-lab
docker run -d --name ci-prod --network ci -p 127.0.0.1:8080:8080 \
  --restart always --memory 64m \
  -v ci-releases:/releases:ro -v ~/jenkins-lab/prod.sh:/prod.sh:ro \
  python:3.14-alpine sh /prod.sh
```

#### Bước 2. Thay Jenkinsfile

Trong `~/jenkins-lab/shop-api`, thay toàn bộ `Jenkinsfile` bằng file sau.

File `Jenkinsfile.deploy` (lưu với tên `Jenkinsfile`):

```groovy
pipeline {
  agent { label 'python' }

  options {
    timestamps()
    timeout(time: 30, unit: 'MINUTES')
    disableConcurrentBuilds()
  }
  triggers { pollSCM('H/2 * * * *') }
  parameters {
    string(name: 'ROLLBACK_TO', defaultValue: '',
           description: 'Tên file cũ trong /releases; để trống là build mới')
  }

  stages {
    stage('Kiem tra va test') {
      when { expression { !params.ROLLBACK_TO } }
      steps {
        sh 'python3 -m py_compile app.py'
        sh 'pytest-3 -q --junitxml=reports/junit.xml'
      }
      post {
        always {
          junit 'reports/junit.xml'
        }
      }
    }
    stage('Dong goi') {
      when { expression { !params.ROLLBACK_TO } }
      steps {
        script {
          env.VERSION = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
        }
        sh '''
          echo "$VERSION" > VERSION
          tar -czf "/releases/shop-api-$VERSION.tar.gz" app.py VERSION
        '''
      }
    }
    stage('Deploy') {
      input {
        message 'Đưa bản này lên production?'
        ok 'Deploy'
      }
      environment {
        DEPLOY_TOKEN = credentials('deploy-token')
      }
      steps {
        // chọn file, ghi current.txt, chờ /health
        script {
          env.FILE = params.ROLLBACK_TO ?: "shop-api-${env.VERSION}.tar.gz"
        }
        sh '''
          test -f "/releases/$FILE"
          echo "Deploy $FILE bang token $DEPLOY_TOKEN"
          echo "$FILE" > /releases/current.txt
          want=${FILE#shop-api-}
          want=${want%.tar.gz}
          for i in $(seq 30); do
            curl -s http://ci-prod:8080/health | grep -q "$want" && exit 0
            sleep 2
          done
          echo "production chua len ban $want"
          exit 1
        '''
      }
    }
  }
}
```

```bash
cd ~/jenkins-lab/shop-api
git commit -am "Them stage Deploy"
git push
```

#### Bước 3. Chạy và duyệt

Bấm **Build Now** (hoặc đợi polling). Build dừng lại với dòng `Đưa bản này lên production?`. Trên trang build chọn **Paused for Input**, rồi bấm **Deploy**.

Kết quả mong đợi (đã lược):

```text
Approved by an
+ echo Deploy shop-api-4-f72ce98.tar.gz bang token ****
Finished: SUCCESS
```

Giá trị của `DEPLOY_TOKEN` hiện thành `****`. Kiểm tra production:

```bash
curl -s http://127.0.0.1:8080/health
```

```text
{"status": "ok", "version": "4-f72ce98"}
```

#### Bước 4. Phát hành bản mới

```bash
sed -i 's/"price": 220000/"price": 199000/' app.py
git commit -am "giam gia chuot"
git push
```

Chạy build, duyệt, rồi gọi lại `/health`: số bản đã đổi.

#### Bước 5. Rollback

Xem các gói đang giữ:

```bash
docker exec ci-agent ls /releases
```

Bấm **Build with Parameters**, điền `ROLLBACK_TO` bằng tên file của bản trước (ví dụ `shop-api-4-f72ce98.tar.gz`), bấm **Build**, rồi duyệt như Bước 3. Hai stage test và đóng gói bị bỏ qua, chỉ deploy chạy.

```bash
curl -s http://127.0.0.1:8080/health
```

Kết quả mong đợi: `version` quay về bản cũ. Không có gì được build lại.

### Tự kiểm tra

- [ ] Nói được gói chạy trên production là đúng file đã qua test, không build lại.
- [ ] Biết vì sao `****` chưa đủ để bảo vệ bí mật trước người sửa được `Jenkinsfile`.
- [ ] Chỉ ra được hai điểm mà hệ thật phải làm khác lab này.

<details>
<summary>Gợi ý cho câu cuối</summary>

Ví dụ: kho artifact riêng thay cho một volume chung; agent deploy tách khỏi agent chạy test; `agent none` ở đầu file để lúc chờ duyệt không giữ executor; phân quyền ai được bấm Deploy (`submitter` trong `input`); Git có xác thực; HTTPS trước Jenkins.

</details>

### Dọn dẹp

```bash
docker rm -f ci-prod ci-agent ci-git ci-jenkins
docker volume rm ci-home ci-releases
docker network rm ci
docker rmi ci-jenkins:lab ci-agent:lab
cd ~
rm -rf ~/jenkins-lab
```

## Nếu bị vướng

| Bạn thấy | Cách xử lý |
|---|---|
| `permission denied` khi gọi `docker` | Thêm `sudo`, hoặc thêm user vào nhóm `docker` rồi đăng nhập lại |
| `port is already allocated` | Port 8090 hoặc 8080 đã có người dùng. Xem bằng `ss -ltnp`, đổi số bên trái của `-p` |
| Controller thoát ngay sau khi chạy | Xem `docker logs ci-jenkins`. Thường do `casc.yaml` sai thụt lề hoặc thiếu biến trong `jenkins.env` |
| Agent cứ offline | `docker logs ci-agent`. Kiểm tra secret, tên `agent1`, và cả hai cùng mạng `ci` |
| Job đứng ở hàng đợi | Agent chưa nối, hoặc nhãn trong `Jenkinsfile` không phải `python` |
| Polling không tự chạy | Phải Build Now một lần sau khi thêm `triggers`; xem **Git Polling Log** |
| `kill: Permission denied` trong container | Ubuntu 26.04 với gói `docker.io`: AppArmor chặn tín hiệu giữa các tiến trình (`sudo dmesg` có dòng DENIED). Script của lab không dùng `kill` nên vẫn chạy được |
| Deploy báo `production chua len ban` | Xem `docker logs ci-prod`; kiểm tra volume `ci-releases` được gắn ở cả agent và prod |

## Quiz

Mỗi câu chọn một đáp án.

### Câu 1

Nhóm có Jenkins chạy test mỗi đêm. Mỗi người làm trên nhánh riêng khoảng ba tuần rồi mới gộp. Điều nào đúng?

- **A.** Đã là CI vì có server chạy test tự động
- **B.** Chưa phải CI, vì thay đổi không được gộp và kiểm tra thường xuyên
- **C.** Đã là CI, miễn là đêm nào bộ test trên từng nhánh riêng cũng xanh
- **D.** Chỉ cần thêm nhiều test hơn là thành CI

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** CI là gộp thay đổi nhỏ vào nhánh chính ít nhất mỗi ngày và kiểm tra ngay. Công cụ chạy trên nhánh sống lâu không giải quyết việc gộp muộn. ([Bài 01 trang 5](../slides/01-cicd-fundamentals.pdf))

</details>

### Câu 2

Mỗi commit qua được kiểm tra thì có gói sẵn sàng, nhưng trưởng nhóm bấm nút mới đưa lên production vào sáng thứ Ba. Đây là gì?

- **A.** Continuous Deployment
- **B.** Chỉ là Continuous Integration
- **C.** Blue-green deployment
- **D.** Continuous Delivery

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Gói luôn ở trạng thái phát hành được, còn thời điểm do người quyết định. Deployment thì không có nút bấm. ([Bài 01 trang 6](../slides/01-cicd-fundamentals.pdf))

</details>

### Câu 3

Pipeline chạy end-to-end 15 phút trước, rồi mới lint 20 giây. Người viết thường chờ lâu mới biết mình gõ sai. Sửa thế nào?

- **A.** Đưa lint và unit test lên đầu, hỏng thì dừng
- **B.** Bỏ hẳn lint
- **C.** Chỉ chạy pipeline vào ban đêm
- **D.** Tăng cấu hình máy chạy end-to-end

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Fail fast: bước rẻ, nhanh chạy trước để phản hồi sớm và không tốn máy cho một build chắc chắn hỏng. ([Bài 01 trang 10](../slides/01-cicd-fundamentals.pdf))

</details>

### Câu 4

Gói chạy tốt ở staging. Sang production, nhóm build lại từ cùng commit và ứng dụng lỗi vì một thư viện vừa ra bản mới. Nên đổi gì?

- **A.** Gắn tag `latest` cho gói
- **B.** Build lại hai lần cho mỗi môi trường rồi so sánh hai kết quả
- **C.** Build một lần, đưa đúng gói đó qua các môi trường
- **D.** Cho staging tự cập nhật thư viện

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Thứ lên production phải là thứ đã test. Cấu hình thay theo môi trường, gói thì không đổi. ([Bài 01 trang 11](../slides/01-cicd-fundamentals.pdf))

</details>

### Câu 5

Cần đổi tên một cột trong database mà vẫn lùi code được. Bước đầu tiên nên là gì?

- **A.** Đổi tên cột rồi deploy code mới ngay trong cùng một lần
- **B.** Thêm cột mới, giữ cột cũ để code đang chạy vẫn dùng được
- **C.** Xóa cột cũ trước để code không còn chỗ ghi nhầm vào
- **D.** Tắt ứng dụng cho tới khi đổi xong

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Expand/contract: mở rộng trước, chuyển dữ liệu và code dần, chỉ xóa cột cũ khi chắc không cần lùi. ([Bài 01 trang 17](../slides/01-cicd-fundamentals.pdf))

</details>

### Câu 6

Trong một tháng deploy 40 lần, có 6 lần phải rollback hoặc vá gấp. Số 15% này là gì?

- **A.** Change fail rate
- **B.** Deployment frequency
- **C.** Change lead time
- **D.** Failed deployment recovery time

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Change fail rate là tỷ lệ lần deploy phải can thiệp ngay. 6/40 = 15%. ([Bài 01 trang 20](../slides/01-cicd-fundamentals.pdf))

</details>

### Câu 7

Tính năng freeship đã deploy từ thứ Hai nhưng khách chưa được thấy cho tới chiến dịch thứ Sáu. Cách làm nào phù hợp?

- **A.** Để code trên một nhánh riêng, tới sáng thứ Sáu mới gộp và deploy
- **B.** Dùng canary 0% cho cả tính năng lẫn hệ thống
- **C.** Deploy sẵn lên staging rồi hẹn giờ build lại production vào thứ Sáu
- **D.** Gộp và deploy bình thường, tính năng nằm sau feature flag đang tắt

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Feature flag tách deploy khỏi release. Code vẫn được gộp và test sớm, bật lên chỉ là đổi cấu hình. ([Bài 01 trang 18](../slides/01-cicd-fundamentals.pdf))

</details>

### Câu 8

Build đứng ở hàng đợi với thông báo không có node nào mang nhãn `docker`. Cần làm gì?

- **A.** Tăng `timeout` của pipeline
- **B.** Đặt 2 executor cho controller
- **C.** Gắn nhãn đó cho một agent có Docker, hoặc sửa nhãn trong Jenkinsfile
- **D.** Xóa workspace của job

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Pipeline đòi node theo nhãn. Không agent nào khớp thì việc đứng chờ, chờ lâu bao nhiêu cũng vậy. ([Bài 02 trang 6](../slides/02-jenkins-pipeline.pdf))

</details>

### Câu 9

Đồng nghiệp đề nghị để controller chạy build luôn cho đỡ tốn máy. Rủi ro chính là gì?

- **A.** Code trong build đọc được khóa và cấu hình của Jenkins trên cùng máy
- **B.** Jenkins không cho phép đặt executor trên controller dưới mọi cấu hình
- **C.** Build sẽ không ghi được log
- **D.** Webhook ngừng hoạt động

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Build chạy lệnh bất kỳ từ repo. Chạy trên controller thì lệnh đó với tới được JENKINS_HOME. ([Bài 02 trang 5](../slides/02-jenkins-pipeline.pdf))

</details>

### Câu 10

Test hỏng, `pytest` trả mã 1. Stage nộp báo cáo `junit` cần đặt ở đâu để vẫn chạy?

- **A.** Ngay sau lệnh `sh` trong `steps`
- **B.** Trong `post { always { ... } }` của stage
- **C.** Trong `post { success { ... } }`
- **D.** Trong stage deploy

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Step sau một step lỗi bị bỏ qua. Khối post với always chạy dù stage đạt hay hỏng. ([Bài 02 trang 18](../slides/02-jenkins-pipeline.pdf))

</details>

### Câu 11

Dòng `sh "deploy.sh ${params.VERSION}"` cho phép người bấm build chạy thêm lệnh lạ. Viết thế nào cho đúng?

- **A.** Giữ nháy kép, thêm ngoặc đơn quanh `${params.VERSION}`
- **B.** Giữ nháy kép và đổi tên tham số cho người ngoài khó đoán ra
- **C.** Chuyển sang `bat`
- **D.** Dùng nháy đơn: `sh 'deploy.sh "$VERSION"'`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Nháy đơn để Groovy không ghép giá trị vào script. Shell đọc biến môi trường và coi nó là dữ liệu. ([Bài 02 trang 22](../slides/02-jenkins-pipeline.pdf))

</details>

### Câu 12

Jenkins nằm trong mạng công ty, không nhận được kết nối từ Internet, nhưng đi ra GitHub được. Cách kích hoạt nào chạy được ngay?

- **A.** Webhook từ GitHub tới địa chỉ nội bộ
- **B.** Chỉ có thể bấm tay
- **C.** `pollSCM` để Jenkins tự hỏi repo
- **D.** Mở port 8080 ra Internet

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Polling chỉ cần chiều đi ra. Webhook cần GitHub gọi vào được, thường qua reverse proxy HTTPS. ([Bài 02 trang 24](../slides/02-jenkins-pipeline.pdf))

</details>

### Câu 13

Container Jenkins bị xóa và tạo lại, toàn bộ job và credentials biến mất. Thiếu gì?

- **A.** Plugin `git`
- **B.** Volume gắn vào `/var/jenkins_home`
- **C.** Một agent thứ hai
- **D.** Khối `post` trong Jenkinsfile

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Job, log, plugin và khóa đều ở JENKINS_HOME. Không có volume thì dữ liệu mất theo container. ([Bài 02 trang 7](../slides/02-jenkins-pipeline.pdf))

</details>

### Câu 14

Cần dựng lại Jenkins y hệt sau sự cố, và muốn mọi thay đổi cấu hình được review. Làm thế nào?

- **A.** Chụp ảnh màn hình mọi trang cấu hình mỗi khi có người thay đổi gì đó
- **B.** Ghi lại thao tác bấm vào wiki
- **C.** Định kỳ sao chép toàn bộ workspace trên các agent sang một máy khác
- **D.** Khai cấu hình bằng Configuration as Code, danh sách plugin trong file, lưu trong Git

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** casc.yaml và plugins.txt là mã: review được, dựng lại được. Vẫn cần sao lưu JENKINS_HOME cho lịch sử build và credentials. ([Bài 02 trang 14](../slides/02-jenkins-pipeline.pdf))

</details>

---

Thấy chỗ nào sai hoặc khó hiểu? Hãy [mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues). Quay lại [Mục lục Module 6](../README.md).
