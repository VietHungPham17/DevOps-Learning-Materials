# Bài 07: Quản lý cấu hình với Ansible

> Xem bản trình chiếu có sơ đồ đầy đủ: [07-ansible-configuration-management.pdf](../slides/07-ansible-configuration-management.pdf) | Thực hành: [Lab & Quiz](../labs/05-07-terraform-ansible-lab-quiz.md) | [Mục lục Module 3](../README.md)

Máy đã có, giờ đưa phần mềm và cấu hình vào. Một playbook chạy cho một máy hay hai mươi máy đều như nhau.

## 1. Ansible làm phần nào

*Slide trang 3 đến 7*

Terraform giỏi gọi API để tạo và xóa. Nó không biết trong máy đang có gói gì, file nào đã bị ai sửa. Ansible lo phần bên trong máy: gói phần mềm, file cấu hình, dịch vụ. User data của EC2 cũng cài được phần mềm, nhưng chỉ chạy lúc máy bật lần đầu.

```mermaid
flowchart LR
  T[Terraform: VPC, security group, EC2] --> A[Ansible: nginx, file cấu hình, shop-api]
```

**Không cài agent.** Máy đích chỉ cần SSH và Python. Ansible mở SSH, gửi một đoạn Python nhỏ, chạy, nhận kết quả rồi đi ra. Máy điều khiển phải là Linux hoặc macOS (Windows thì dùng WSL). Việc cần root thì thêm `become: true`.

### Inventory

```yaml
app:
  hosts:
    app01:
      ansible_host: 10.89.30.11
    app02:
      ansible_host: 10.89.30.12
  vars:
    ansible_user: an
    ansible_ssh_private_key_file: ~/.ssh/lab3
```

Xem lại bằng `ansible-inventory --graph`. Gõ nhầm tên nhóm thì Ansible chỉ cảnh báo rồi không chạy máy nào.

### Lệnh ad-hoc

```bash
ansible app -m ping
ansible app -b -a "nginx -v"
```

`-m` chọn module, `-a` là tham số, `-b` là sudo. Module `ping` thử SSH và Python, không phải ping mạng. Dùng ad-hoc để hỏi và xem. Muốn đổi thứ gì thì viết playbook.

> [!TIP]
> Đừng tắt kiểm tra host key cho xong. Hãy ghi sẵn vân tay vào `known_hosts`, như script ở Lab 3.

## 2. Playbook tả đích đến

*Slide trang 8 đến 12*

```yaml
- name: Cài nginx cho nhóm app
  hosts: app
  become: true

  tasks:
    - name: Cài gói nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Chạy, và tự bật khi máy khởi động
      ansible.builtin.systemd_service:
        name: nginx
        state: started
        enabled: true
```

**Play** nối một nhóm máy với một loạt việc. **Task** là một việc, gọi một **module**. `state` là đích đến. Module `package` tự chọn apt hay dnf.

### Idempotency

Kết quả thật ở Lab 3:

```text
Lần 1  app01 : ok=15  changed=11   app02 : ok=14  changed=11
Lần 2  app01 : ok=13  changed=0    app02 : ok=12  changed=0
```

Lần hai mà vẫn `changed`: hoặc task viết chưa đúng, hoặc có người vừa sửa tay trên máy. Đừng dùng `shell` khi đã có module:

```yaml
- name: Tạo thư mục
  ansible.builtin.file:
    path: /srv/shop
    state: directory
    mode: "0755"

- name: Xem phiên bản
  ansible.builtin.command: nginx -v
  register: ver
  changed_when: false
```

Buộc phải chạy lệnh thì dùng `changed_when` hoặc `creates`. Quyền file viết trong ngoặc kép, có số 0 đầu.

### Handler

```yaml
- name: Chép ứng dụng
  ansible.builtin.copy:
    src: app.py
    dest: /opt/shop-api/app.py
    mode: "0644"
  notify: Khởi động lại shop-api
```

```yaml
- name: Khởi động lại shop-api
  ansible.builtin.systemd_service:
    name: shop-api
    state: restarted
```

Handler chỉ chạy khi có task `changed` gọi tên nó, một lần, ở cuối play. Play dừng giữa chừng thì handler không chạy, và lần sau không còn `changed` để gọi, nên hãy tự khởi động lại.

## 3. Biến, facts và template

*Slide trang 13 đến 18*

| Từ yếu tới mạnh | Dùng cho |
|---|---|
| `defaults` của role | Giá trị gợi ý, ai cũng ghi đè được |
| `group_vars/all` | Chung cho mọi máy |
| `group_vars/<nhóm>` | Riêng một nhóm |
| `host_vars/<máy>` | Riêng một máy |
| `vars` của role | Khó ghi đè, nên ít dùng |
| `-e` trên dòng lệnh | Thắng tất cả |

Đặt tên có tiền tố của role (`shop_api_port`). Không chắc giá trị nào đang thắng thì chạy `ansible app01 -m debug -a "var=shop_api_port"`.

### Facts và when

**Fact** là thông tin Ansible tự thu thập về máy đích.

```yaml
- name: Cập nhật danh sách gói
  ansible.builtin.apt:
    update_cache: true
    cache_valid_time: 3600
  when: ansible_facts['os_family'] == 'Debian'
```

> [!NOTE]
> Code cũ hay viết `ansible_os_family`. Từ ansible-core 2.24 kiểu này mặc định tắt, hãy viết `ansible_facts['os_family']`.

### Template Jinja2

```text
# {{ ansible_managed }}
server {
    listen 80;
    server_name {{ nginx_proxy_server_name }};

    location / {
        proxy_pass http://127.0.0.1:{{ nginx_proxy_upstream_port }};
    }
}
```

`{{ }}` in giá trị, `{% if %}` và `{% for %}` rẽ nhánh và lặp. Module `template` ghi file ra từng máy.

### loop và tag

```yaml
- name: Tạo các thư mục dữ liệu
  ansible.builtin.file:
    path: "/srv/shop/{{ item.name }}"
    state: directory
    mode: "{{ item.mode }}"
  loop:
    - { name: images, mode: "0755" }
    - { name: backup, mode: "0700" }
  loop_control:
    label: "{{ item.name }}"
  tags: [dirs]
```

`--tags dirs` chỉ chạy phần này, `--list-tasks` xem trước. Cài nhiều gói thì đưa cả danh sách vào `name`, đừng lặp.

### Ansible Vault

```bash
openssl rand -hex 16 > .vault-pass
chmod 600 .vault-pass
ansible-vault edit group_vars/all/vault.yml
ansible-vault view group_vars/all/vault.yml
```

Đặt biến `vault_...` trong file mã hóa và một biến thường trỏ tới nó. Task đụng tới bí mật thì thêm `no_log: true`. `.vault-pass` không bao giờ vào Git. Vault chỉ bảo vệ file trong Git, trên máy đích token vẫn là chữ thường nên cần quyền `0600`. Lỡ lộ thì đổi token.

## 4. Đóng gói và chạy cho an toàn

*Slide trang 19 đến 24*

### Role

```text
roles/shop_api/
├── defaults/main.yml
├── files/app.py
├── handlers/main.yml
├── tasks/main.yml
└── templates/
```

```yaml
- name: Cài shop-api và nginx
  hosts: app
  become: true
  roles:
    - shop_api
    - nginx_proxy
```

`defaults` là đầu vào của role. Tạo khung rỗng bằng `ansible-galaxy role init`.

### Collection

```yaml
collections:
  - name: amazon.aws
    version: "12.2.0"
  - name: community.general
    version: ">=12.0.0,<13.0.0"
```

```bash
ansible-galaxy collection install -r requirements.yml
```

Ghim phiên bản như với provider Terraform. Collection trên Ansible Galaxy chạy bằng quyền root trên máy bạn, hãy đọc code trước.

### Check, diff, lint

```bash
ansible-playbook site.yml --check --diff -e shop_api_port=9090
ansible-lint
```

`--check` là diễn tập, gần giống `terraform plan` nhưng kém chính xác hơn vì task `command` bị bỏ qua. `--diff` in cả nội dung file, nên task ghi bí mật phải có `no_log`.

### block và rescue

```yaml
- name: Đổi cấu hình, sai thì trả lại bản cũ
  block:
    - name: Ghi cấu hình
      ansible.builtin.template:
        src: shop-api.conf.j2
        dest: /etc/nginx/conf.d/shop-api.conf
        mode: "0644"
        backup: true
      register: nginx_proxy_conf
    - name: Kiểm tra cú pháp
      ansible.builtin.command: nginx -t
      changed_when: false
  rescue:
    - name: Trả lại bản cũ
      ansible.builtin.copy:
        src: "{{ nginx_proxy_conf.backup_file }}"
        dest: /etc/nginx/conf.d/shop-api.conf
        remote_src: true
        mode: "0644"
    - name: Dừng lại và báo lỗi
      ansible.builtin.fail:
        msg: Cấu hình nginx sai, đã trả lại bản cũ.
```

Cuối `rescue` phải có `fail`, không thì lỗi bị giấu đi. Bản đầy đủ trong Lab 3 xử lý cả trường hợp chưa có bản cũ.

### serial

```yaml
- name: Cài shop-api và nginx
  hosts: app
  become: true
  serial: 1
  roles: [shop_api, nginx_proxy]

  post_tasks:
    - name: Gọi thử qua nginx
      ansible.builtin.uri:
        url: http://127.0.0.1/health
```

`serial` làm từng đợt, ví dụ `[1, 5, "50%"]`. Đợt đầu lỗi thì phần còn lại vẫn chạy bản cũ. Có load balancer thì rút máy ra trước khi đổi.

## 5. Dùng với AWS, và khi nào thôi dùng

*Slide trang 25 đến 28*

### Inventory động

File phải tên kết thúc bằng `aws_ec2.yml`, ví dụ `inventory/shop.aws_ec2.yml`:

```yaml
plugin: amazon.aws.aws_ec2
regions: [ap-southeast-1]
filters:
  tag:Project: shop-lab
  instance-state-name: running
hostnames: [instance-id]
use_deprecated_tags: false
keyed_groups:
  - key: ec2_tags.Name
    prefix: ten
compose:
  ansible_connection: "'amazon.aws.aws_ssm'"
  ansible_aws_ssm_region: "'ap-southeast-1'"
  ansible_aws_ssm_bucket_name: "'shop-ssm-111122223333'"
```

Máy shop-api vào nhóm `ten_shop_api`. Plugin đăng nhập như AWS CLI và chỉ cần quyền đọc EC2. Kết nối `aws_ssm` đi qua Session Manager, không mở port 22, cần thêm một bucket S3 để chuyển file và plugin Session Manager trên máy điều khiển. Phần này chưa chạy trên tài khoản AWS thật.

### Ansible hay image dựng sẵn

| Tình huống | Nên dùng |
|---|---|
| Nhóm máy tự co giãn | Ảnh máy dựng sẵn (AMI) |
| Ứng dụng đã đóng container | Ảnh container |
| Máy database, máy tại công ty | Ansible |
| Thiết bị mạng, máy đời cũ | Ansible |

Packer có thể dùng chính playbook này để đóng AMI.

### Lỗi hay gặp

| Bạn thấy | Làm gì |
|---|---|
| `UNREACHABLE! Permission denied (publickey)` | Thử SSH tay trước, xem user và khóa |
| `Missing sudo password` | Thêm `-K` |
| `could not find matching hosts` | `ansible-inventory --graph` |
| `... is undefined` | Xem `group_vars` đặt cạnh inventory chưa |
| Đổi cấu hình mà dịch vụ như cũ | Thiếu `notify`, hoặc play dừng trước handler |

Cần xem kỹ thì thêm `-v` hoặc `-vvv`, đọc lại log trước khi dán ra chỗ công khai.

## Những điều đáng nhớ

- Terraform dựng hạ tầng, Ansible cấu hình bên trong máy.
- Lần chạy thứ hai phải là `changed=0`.
- Xem trước bằng `--check --diff`, làm từng máy, có đường lui.
- Bí mật qua Vault, quyền `0600` trên máy đích.

## Câu hỏi tự kiểm tra

1. Handler chạy lúc nào, mấy lần?
2. Cùng một biến ở `defaults` và `group_vars`, cái nào thắng?
3. Khi nào một AMI dựng sẵn tốt hơn chạy Ansible?

Tiếp theo: làm Lab 3 trong [Lab & Quiz](../labs/05-07-terraform-ansible-lab-quiz.md), rồi sang [Module 4](../../04-docker-and-kubernetes/README.md).

Thấy chỗ nào sai hoặc khó hiểu? [Mở issue](https://github.com/VietHungPham17/DevOps-Learning-Materials/issues) giúp nhé.
