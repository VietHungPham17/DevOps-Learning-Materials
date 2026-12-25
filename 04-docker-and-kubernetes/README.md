# Module 4: Docker, Kubernetes

Từ việc đóng gói một ứng dụng vào container cho tới lúc vận hành cả một cluster. Bạn sẽ tự viết Dockerfile, chạy nhiều container bằng Compose, rồi đưa cùng ứng dụng đó lên Kubernetes với mạng, cấu hình, lưu trữ và Helm.

Bạn nên học lần lượt từ Bài 01. Sau mỗi nhóm bài có phần Lab & Quiz để thực hành và tự kiểm tra. Bản MD đọc ngay trên GitHub và tiện copy lệnh, bản PDF có sơ đồ đầy đủ.

## Mục lục

| Bài | Nội dung | Đọc nhanh (MD) | PDF | Trạng thái |
|:---:|---|---|---|---|
| 01 | Docker căn bản | [01-docker-fundamentals.md](notes/01-docker-fundamentals.md) | [01-docker-fundamentals.pdf](slides/01-docker-fundamentals.pdf) | Hoàn thành |
| 02 | Dockerfile, Compose và đưa container lên cloud | [02-dockerfile-and-compose.md](notes/02-dockerfile-and-compose.md) | [02-dockerfile-and-compose.pdf](slides/02-dockerfile-and-compose.pdf) | Hoàn thành |
|  | **Lab & Quiz Bài 01-02** | [01-02-docker-lab-quiz.md](labs/01-02-docker-lab-quiz.md) | [01-02-docker-lab-quiz.pdf](labs/01-02-docker-lab-quiz.pdf) | Hoàn thành |
| 03 | Kiến trúc Kubernetes và dựng cluster | [03-kubernetes-architecture.md](notes/03-kubernetes-architecture.md) | [03-kubernetes-architecture.pdf](slides/03-kubernetes-architecture.pdf) | Hoàn thành |
| 04 | Workload trên Kubernetes | [04-kubernetes-workloads.md](notes/04-kubernetes-workloads.md) | [04-kubernetes-workloads.pdf](slides/04-kubernetes-workloads.pdf) | Hoàn thành |
| 05 | Mạng, Service, Ingress và Gateway API | [05-kubernetes-networking.md](notes/05-kubernetes-networking.md) | [05-kubernetes-networking.pdf](slides/05-kubernetes-networking.pdf) | Hoàn thành |
|  | **Lab & Quiz Bài 03-05** | [03-05-kubernetes-core-lab-quiz.md](labs/03-05-kubernetes-core-lab-quiz.md) | [03-05-kubernetes-core-lab-quiz.pdf](labs/03-05-kubernetes-core-lab-quiz.pdf) | Hoàn thành |
| 06 | Cấu hình, lưu trữ và ứng dụng có trạng thái | [06-kubernetes-config-storage.md](notes/06-kubernetes-config-storage.md) | [06-kubernetes-config-storage.pdf](slides/06-kubernetes-config-storage.pdf) | Hoàn thành |
| 07 | Helm và AWS Load Balancer Controller | [07-helm-and-aws-load-balancer.md](notes/07-helm-and-aws-load-balancer.md) | [07-helm-and-aws-load-balancer.pdf](slides/07-helm-and-aws-load-balancer.pdf) | Hoàn thành |
|  | **Lab & Quiz Bài 06-07** | [06-07-storage-helm-lab-quiz.md](labs/06-07-storage-helm-lab-quiz.md) | [06-07-storage-helm-lab-quiz.pdf](labs/06-07-storage-helm-lab-quiz.pdf) | Hoàn thành |
| 08 | Vận hành cluster và Kubespray | [08-kubernetes-cluster-operations.md](notes/08-kubernetes-cluster-operations.md) | [08-kubernetes-cluster-operations.pdf](slides/08-kubernetes-cluster-operations.pdf) | Hoàn thành |
| 09 | Hệ sinh thái Cloud Native | [09-cloud-native-ecosystem.md](notes/09-cloud-native-ecosystem.md) | [09-cloud-native-ecosystem.pdf](slides/09-cloud-native-ecosystem.pdf) | Hoàn thành |
|  | **Lab & Quiz Bài 08-09** | [08-09-operations-cloud-native-lab-quiz.md](labs/08-09-operations-cloud-native-lab-quiz.md) | [08-09-operations-cloud-native-lab-quiz.pdf](labs/08-09-operations-cloud-native-lab-quiz.pdf) | Hoàn thành |

## Cần chuẩn bị gì

- Đã quen dòng lệnh Linux ([Module 2](../02-linux/README.md)).
- Laptop có từ 8 GB RAM. Các lab Kubernetes chạy trên một cluster nhỏ ngay trong máy, không bắt buộc có cloud.

Quay lại [mục lục chính](../README.md).
