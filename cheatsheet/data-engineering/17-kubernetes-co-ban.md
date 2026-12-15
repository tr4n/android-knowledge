# 17. Kubernetes - Cơ Bản

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#331** (`Mid-level`) — Đơn vị triển khai nhỏ nhất trong Kubernetes là gì?
- **#332** (`Mid-level`) — Thành phần Kubernetes nào chịu trách nhiệm duy trì số lượng bản sao Pod được chỉ định đang chạy?
- **#333** (`Mid-level`) — Lệnh kubectl nào liệt kê tất cả Pod trên tất cả namespace?
- **#334** (`Mid-level`) — Loại Service Kubernetes nào hiển thị Pod chỉ trong cluster?
- **#335** (`Mid-level`) — Làm thế nào để lưu trữ dữ liệu cấu hình không nhạy cảm trong Kubernetes?
- **#336** (`Mid-level`) — Đối tượng Kubernetes nào quản lý định tuyến HTTP/HTTPS đến Services?
- **#337** (`Mid-level`) — Vai trò của namespace trong Kubernetes là gì?
- **#338** (`Mid-level`) — Làm thế nào để lưu trữ thông tin nhạy cảm như mật khẩu trong Kubernetes?
- **#339** (`Mid-level`) — Lệnh kubectl nào áp dụng tệp manifest YAML?
- **#340** (`Mid-level`) — Loại Service Kubernetes nào mở một cổng trên mỗi node của cluster?
- **#341** (`Mid-level`) — Các trường bắt buộc trong manifest YAML Kubernetes là gì?
- **#342** (`Mid-level`) — Làm thế nào để scale một Deployment từ 3 lên 5 bản sao bằng kubectl?
- **#343** (`Mid-level`) — Service Kubernetes chọn các Pod nào để định tuyến lưu lượng đến như thế nào?
- **#344** (`Mid-level`) — Lệnh nào hiển thị log từ một container trong Pod?
- **#345** (`Mid-level`) — Sự khác biệt giữa label và annotation trong Kubernetes là gì?
- **#346** (`Mid-level`) — Loại Service Kubernetes nào tự động cung cấp cloud load balancer?
- **#347** (`Mid-level`) — Làm thế nào để thực thi lệnh tương tác trong một container đang chạy?
- **#348** (`Mid-level`) — Chiến lược cập nhật mặc định cho một Kubernetes Deployment là gì?
- **#349** (`Mid-level`) — Làm thế nào để mount một ConfigMap như biến môi trường trong một Pod?
- **#350** (`Mid-level`) — Lệnh nào hiển thị chi tiết đầy đủ của một tài nguyên Kubernetes?

---

## Câu hỏi & Câu trả lời nhanh

### #331. Đơn vị triển khai nhỏ nhất trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Pod là đơn vị triển khai nhỏ nhất trong Kubernetes. Một Pod đại diện cho một hoặc nhiều container chia sẻ cùng mạng và lưu trữ. Nó là khối xây dựng cơ bản mà tất cả các trừu tượng Kubernetes khác như Deployments, ReplicaSets và Services được xây dựng dựa trên đó.

### #332. Thành phần Kubernetes nào chịu trách nhiệm duy trì số lượng bản sao Pod được chỉ định đang chạy?
**Mức độ:** `Mid-level`

Một Deployment quản lý các ReplicaSets duy trì số lượng Pod đang chạy mong muốn. Nó cung cấp khả năng rolling update, rollback và scaling. Deployment là cách được khuyến nghị để triển khai các ứng dụng stateless trong Kubernetes.

### #333. Lệnh kubectl nào liệt kê tất cả Pod trên tất cả namespace?
**Mức độ:** `Mid-level`

Lệnh kubectl get pods --all-namespaces (hoặc -A viết tắt) hiển thị tất cả Pod từ tất cả namespace. Theo mặc định, kubectl hoạt động trong namespace default. Cờ --all-namespaces cho phép xem các tài nguyên hệ thống trong kube-system cũng như những tài nguyên trong các namespace khác.

### #334. Loại Service Kubernetes nào hiển thị Pod chỉ trong cluster?
**Mức độ:** `Mid-level`

ClusterIP là loại Service mặc định hiển thị Service trên địa chỉ IP nội bộ của cluster. IP này chỉ có thể truy cập từ trong cluster, làm cho nó lý tưởng cho giao tiếp giữa các service. Các loại NodePort và LoadBalancer hiển thị service ra bên ngoài.

### #335. Làm thế nào để lưu trữ dữ liệu cấu hình không nhạy cảm trong Kubernetes?
**Mức độ:** `Mid-level`

ConfigMaps cho phép lưu trữ dữ liệu cấu hình không bí mật dưới dạng cặp khóa-giá trị. Chúng có thể được mount như volume hoặc inject như biến môi trường vào Pod. Đối với dữ liệu nhạy cảm như mật khẩu, nên sử dụng Secrets.

### #336. Đối tượng Kubernetes nào quản lý định tuyến HTTP/HTTPS đến Services?
**Mức độ:** `Mid-level`

Ingress quản lý truy cập bên ngoài vào Services trong một cluster, thường thông qua HTTP/HTTPS. Nó cho phép xác định các quy tắc định tuyến dựa trên host và path, kết thúc TLS, và cân bằng tải. Một Ingress Controller (như nginx-ingress hoặc traefik) phải được cài đặt để các quy tắc Ingress hoạt động.

### #337. Vai trò của namespace trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Namespace cung cấp cơ chế cô lập logic để phân vùng các tài nguyên cluster. Chúng cho phép tách biệt các môi trường (dev, staging, prod), nhóm hoặc dự án. Hạn mức tài nguyên và chính sách RBAC có thể được áp dụng ở cấp namespace.

### #338. Làm thế nào để lưu trữ thông tin nhạy cảm như mật khẩu trong Kubernetes?
**Mức độ:** `Mid-level`

Secrets được thiết kế để lưu trữ dữ liệu nhạy cảm như mật khẩu, token OAuth và khóa SSH. Dữ liệu được mã hóa base64 (không mã hóa theo mặc định) và có thể được mount như volume hoặc inject như biến môi trường. Để mã hóa khi ở trạng thái nghỉ, hãy bật encryption at rest trong etcd.

### #339. Lệnh kubectl nào áp dụng tệp manifest YAML?
**Mức độ:** `Mid-level`

Lệnh kubectl apply -f tạo hoặc cập nhật các tài nguyên từ tệp manifest YAML. Nó sử dụng cách tiếp cận khai báo trong đó Kubernetes so sánh trạng thái mong muốn với trạng thái hiện tại. Không giống như kubectl create, apply có thể được thực thi nhiều lần trên cùng một tài nguyên.

### #340. Loại Service Kubernetes nào mở một cổng trên mỗi node của cluster?
**Mức độ:** `Mid-level`

NodePort hiển thị Service trên một cổng tĩnh (30000-32767) trên mỗi node của cluster. Lưu lượng đến cổng này được định tuyến đến Service. Có thể truy cập qua NodeIP:NodePort từ bên ngoài cluster. Loại này thường được sử dụng cho phát triển hoặc khi không có LoadBalancer cloud.

### #341. Các trường bắt buộc trong manifest YAML Kubernetes là gì?
**Mức độ:** `Mid-level`

Một manifest Kubernetes hợp lệ yêu cầu bốn trường cơ bản: apiVersion (phiên bản API), kind (loại tài nguyên), metadata (tên và label), và spec (thông số mong muốn). Trường metadata phải chứa ít nhất một name. Các trường này xác định những gì Kubernetes nên tạo và cách cấu hình.

### #342. Làm thế nào để scale một Deployment từ 3 lên 5 bản sao bằng kubectl?
**Mức độ:** `Mid-level`

Lệnh kubectl scale cho phép thay đổi động số lượng bản sao của một Deployment. ReplicaSet bên dưới sau đó tạo các Pod mới để đạt được số lượng mong muốn. Thao tác này cũng có thể được thực hiện bằng cách chỉnh sửa manifest YAML hoặc qua kubectl edit.

### #343. Service Kubernetes chọn các Pod nào để định tuyến lưu lượng đến như thế nào?
**Mức độ:** `Mid-level`

Services sử dụng bộ chọn label để xác định các Pod mục tiêu. Bộ chọn trong Service phải khớp với các label được định nghĩa trên Pod. Kubernetes duy trì động danh sách các endpoint (IP của Pod) phù hợp với bộ chọn, cho phép cân bằng tải tự động.

### #344. Lệnh nào hiển thị log từ một container trong Pod?
**Mức độ:** `Mid-level`

Lệnh kubectl logs hiển thị log stdout/stderr từ một container trong Pod. Đối với các Pod nhiều container, cờ -c chỉ định container. Cờ -f theo dõi log theo thời gian thực như tail -f. Cờ --previous hiển thị log từ container trước sau khi crash.

### #345. Sự khác biệt giữa label và annotation trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Label là cặp khóa-giá trị được sử dụng để xác định và chọn tài nguyên qua bộ chọn. Chúng có giới hạn định dạng (tối đa 63 ký tự). Annotation lưu trữ metadata tùy ý không được sử dụng để chọn, như mô tả hoặc thông tin build, không có giới hạn kích thước nghiêm ngặt.

### #346. Loại Service Kubernetes nào tự động cung cấp cloud load balancer?
**Mức độ:** `Mid-level`

Loại LoadBalancer tự động cung cấp load balancer bên ngoài thông qua API của cloud provider (GCP, AWS, Azure). Nó gán IP công khai bên ngoài cho Service. Loại này ngầm bao gồm chức năng NodePort và ClusterIP. Nó phù hợp nhất để hiển thị dịch vụ trong production trên cloud.

### #347. Làm thế nào để thực thi lệnh tương tác trong một container đang chạy?
**Mức độ:** `Mid-level`

Lệnh kubectl exec cho phép thực thi lệnh trong một container đang chạy. Các cờ -it kích hoạt chế độ tương tác với một terminal (TTY). Đối với các Pod nhiều container, cờ -c chỉ định container mục tiêu. Lệnh này hữu ích cho việc debug và kiểm tra container trong production.

### #348. Chiến lược cập nhật mặc định cho một Kubernetes Deployment là gì?
**Mức độ:** `Mid-level`

RollingUpdate là chiến lược mặc định cập nhật Pod theo từng bước bằng cách thay thế các instance cũ bằng các instance mới. Các tham số maxUnavailable và maxSurge kiểm soát tốc độ cập nhật. Chiến lược này đảm bảo tính khả dụng liên tục trong quá trình triển khai.

### #349. Làm thế nào để mount một ConfigMap như biến môi trường trong một Pod?
**Mức độ:** `Mid-level`

Bạn có thể sử dụng envFrom với configMapRef để inject tất cả khóa từ ConfigMap như biến môi trường, hoặc valueFrom với configMapKeyRef cho các khóa cụ thể. Biến có sẵn trong container khi khởi động. Thay đổi ConfigMap yêu cầu khởi động lại Pod để có hiệu lực.

### #350. Lệnh nào hiển thị chi tiết đầy đủ của một tài nguyên Kubernetes?
**Mức độ:** `Mid-level`

Lệnh kubectl describe hiển thị thông tin chi tiết về một tài nguyên: spec, status, events, conditions. Không giống như kubectl get hiển thị tóm tắt dạng bảng, describe cung cấp tất cả chi tiết bao gồm các sự kiện gần đây. Lệnh này rất cần thiết để debug các vấn đề triển khai.
