# 27. Kubernetes Basics

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#556** (`Senior`) — Pod trong Kubernetes là gì?
- **#557** (`Senior`) — Lợi ích chính của việc sử dụng Deployment thay vì một Pod độc lập là gì?
- **#558** (`Senior`) — Nên dùng loại Service Kubernetes nào để phơi bày ứng dụng chỉ bên trong cluster?
- **#559** (`Senior`) — Làm thế nào để lưu trữ dữ liệu cấu hình không nhạy cảm trong Kubernetes?
- **#560** (`Senior`) — Sự khác biệt chính giữa Secret và ConfigMap trong Kubernetes là gì?
- **#561** (`Senior`) — Nên dùng probe nào để báo cho Kubernetes biết một container đã sẵn sàng nhận lưu lượng?
- **#562** (`Senior`) — Làm thế nào để định nghĩa lượng CPU tối thiểu được đảm bảo cho một container?
- **#563** (`Senior`) — Điều gì xảy ra nếu một container vượt quá giới hạn bộ nhớ (resources.limits.memory)?
- **#564** (`Senior`) — Làm thế nào để thực hiện rolling update cho một Deployment?
- **#565** (`Senior`) — Vai trò của livenessProbe trong Kubernetes là gì?
- **#566** (`Senior`) — Khi nào nên dùng startupProbe thay vì livenessProbe?
- **#567** (`Senior`) — Loại Service nào phơi bày ứng dụng trên một cổng tĩnh ở mỗi node của cluster?
- **#568** (`Senior`) — Làm thế nào để mount một ConfigMap dưới dạng tệp trong container?
- **#569** (`Senior`) — Pod nhận lớp QoS (Quality of Service) nào khi requests bằng limits?
- **#570** (`Senior`) — Làm thế nào để hủy một rolling update đang diễn ra và quay lại phiên bản trước?
- **#571** (`Senior`) — Làm thế nào để tạo một Secret từ một tệp chứa thông tin xác thực?
- **#572** (`Senior`) — Mục đích của một Service headless (clusterIP: None) là gì?
- **#573** (`Senior`) — Chiến lược Deployment nào tạo tất cả Pod mới trước khi xóa các Pod cũ?
- **#574** (`Senior`) — Làm thế nào để tiêm một Secret dưới dạng biến môi trường vào container?
- **#575** (`Senior`) — Đơn vị 'm' trong một đặc tả CPU như '500m' có nghĩa là gì?
- **#576** (`Senior`) — Làm thế nào để xác minh rằng một Pod có thể phân giải tên DNS của các Service Kubernetes?
- **#577** (`Senior`) — Làm thế nào để cấu hình một Pod nhiều container với một sidecar cho việc ghi log?

---

## Câu hỏi & Câu trả lời nhanh

### #556. Pod trong Kubernetes là gì?
**Mức độ:** `Senior`

Pod là đơn vị triển khai nhỏ nhất trong Kubernetes. Nó đại diện cho một nhóm gồm một hoặc nhiều container chia sẻ cùng một namespace mạng và lưu trữ. Các container trong một Pod có thể giao tiếp qua localhost và truy cập cùng các volume. Pod cung cấp một ngữ cảnh thực thi chung cho các container mà nó chứa.

### #557. Lợi ích chính của việc sử dụng Deployment thay vì một Pod độc lập là gì?
**Mức độ:** `Senior`

Một Deployment tự động quản lý vòng đời của Pod, bao gồm sao chép, rolling update và rollback. Nó đảm bảo rằng một số lượng replica xác định luôn chạy. Nếu một Pod gặp lỗi, Deployment tự động tạo một Pod mới để duy trì trạng thái mong muốn.

### #558. Nên dùng loại Service Kubernetes nào để phơi bày ứng dụng chỉ bên trong cluster?
**Mức độ:** `Senior`

ClusterIP là loại Service mặc định trong Kubernetes. Nó tạo một địa chỉ IP ảo chỉ có thể truy cập từ bên trong cluster. Loại này lý tưởng cho giao tiếp giữa các dịch vụ như giữa frontend và backend, hoặc giữa API và cơ sở dữ liệu. Địa chỉ ClusterIP vẫn ổn định ngay cả khi các Pod bên dưới thay đổi.

### #559. Làm thế nào để lưu trữ dữ liệu cấu hình không nhạy cảm trong Kubernetes?
**Mức độ:** `Senior`

ConfigMap lưu trữ dữ liệu cấu hình không nhạy cảm dưới dạng cặp key-value. Chúng có thể được mount dưới dạng volume hoặc tiêm vào dưới dạng biến môi trường trong các Pod. Điều này cho phép tách cấu hình khỏi mã ứng dụng và thay đổi cấu hình mà không cần build lại image Docker.

### #560. Sự khác biệt chính giữa Secret và ConfigMap trong Kubernetes là gì?
**Mức độ:** `Senior`

Secret được thiết kế để lưu trữ dữ liệu nhạy cảm như mật khẩu, token hoặc khóa SSH. Chúng được mã hóa base64 theo mặc định và có thể được mã hóa khi lưu trữ trong etcd. Kubernetes giới hạn việc phơi bày chúng trong bộ nhớ và cho phép kiểm soát truy cập chặt chẽ hơn qua RBAC. ConfigMap dành cho dữ liệu không nhạy cảm.

### #561. Nên dùng probe nào để báo cho Kubernetes biết một container đã sẵn sàng nhận lưu lượng?
**Mức độ:** `Senior`

readinessProbe cho biết một container đã sẵn sàng chấp nhận lưu lượng hay chưa. Khi probe thất bại, Kubernetes loại Pod khỏi các endpoint của Service. Điều này thiết yếu cho các ứng dụng cần thời gian khởi tạo, như nạp cache hoặc thiết lập kết nối cơ sở dữ liệu trước khi phục vụ yêu cầu.

### #562. Làm thế nào để định nghĩa lượng CPU tối thiểu được đảm bảo cho một container?
**Mức độ:** `Senior`

resources.requests định nghĩa lượng tài nguyên tối thiểu được đảm bảo cho một container. Bộ lập lịch của Kubernetes sử dụng giá trị này để đặt Pod lên một node có đủ tài nguyên khả dụng. Nếu một container yêu cầu 500m CPU, bộ lập lịch chỉ đặt nó lên node có thể đảm bảo dung lượng đó.

### #563. Điều gì xảy ra nếu một container vượt quá giới hạn bộ nhớ (resources.limits.memory)?
**Mức độ:** `Senior`

Khi một container vượt quá giới hạn bộ nhớ, Kubernetes ngay lập tức kết thúc nó bằng tín hiệu OOMKilled (Out Of Memory). Sau đó container được khởi động lại theo restartPolicy của Pod. Khác với CPU bị throttle, bộ nhớ không thể nén được, nên việc vượt quá gây ra việc kết thúc cưỡng bức.

### #564. Làm thế nào để thực hiện rolling update cho một Deployment?
**Mức độ:** `Senior`

Rolling update được thực hiện bằng cách sửa đổi template của Deployment, thường là image container. Kubernetes dần dần tạo các Pod mới với phiên bản mới trong khi kết thúc các Pod cũ, theo chiến lược đã định nghĩa (maxSurge, maxUnavailable). Điều này đảm bảo tính sẵn sàng liên tục trong quá trình cập nhật.

### #565. Vai trò của livenessProbe trong Kubernetes là gì?
**Mức độ:** `Senior`

livenessProbe kiểm tra xem một container có còn hoạt động đúng hay không. Nếu probe thất bại nhiều lần liên tiếp (theo failureThreshold), Kubernetes tự động khởi động lại container. Điều này cho phép tự động phục hồi khỏi tình huống deadlock hoặc hỏng trạng thái khi tiến trình vẫn chạy nhưng không còn phản hồi.

### #566. Khi nào nên dùng startupProbe thay vì livenessProbe?
**Mức độ:** `Senior`

startupProbe được dùng cho các ứng dụng có thời gian khởi động dài (ứng dụng legacy, nạp dữ liệu). Nó tạm thời vô hiệu hóa livenessProbe và readinessProbe cho đến khi ứng dụng khởi động xong. Điều này ngăn Kubernetes kết thúc container trước khi nó kịp khởi tạo hoàn toàn.

### #567. Loại Service nào phơi bày ứng dụng trên một cổng tĩnh ở mỗi node của cluster?
**Mức độ:** `Senior`

NodePort mở một cổng tĩnh (mặc định từ 30000-32767) trên mỗi node của cluster. Lưu lượng đến cổng này được định tuyến tới Service. Điều này hữu ích cho các môi trường không có bộ cân bằng tải cloud hoặc cho phát triển. Trong production, NodePort thường được kết hợp với một ingress controller bên ngoài.

### #568. Làm thế nào để mount một ConfigMap dưới dạng tệp trong container?
**Mức độ:** `Senior`

Để mount một ConfigMap dưới dạng tệp, hãy định nghĩa một volume kiểu configMap trong spec của Pod, sau đó một volumeMount trong container chỉ định đường dẫn mount. Mỗi key của ConfigMap trở thành một tệp trong thư mục được mount, với nội dung là giá trị tương ứng.

### #569. Pod nhận lớp QoS (Quality of Service) nào khi requests bằng limits?
**Mức độ:** `Senior`

Một Pod nhận lớp Guaranteed khi tất cả container của nó có requests bằng limits cho cả CPU và bộ nhớ. Lớp này cung cấp ưu tiên cao nhất và Pod sẽ là cái cuối cùng bị evict khi node chịu áp lực tài nguyên. Nó được khuyến nghị cho các workload quan trọng cần tài nguyên ổn định.

### #570. Làm thế nào để hủy một rolling update đang diễn ra và quay lại phiên bản trước?
**Mức độ:** `Senior`

Lệnh kubectl rollout undo deployment quay lại bản sửa đổi (revision) trước của Deployment. Kubernetes lưu lịch sử các revision (cấu hình được qua revisionHistoryLimit) và có thể khôi phục bất kỳ phiên bản trước nào. Thao tác này tạo một revision mới dựa trên cấu hình cũ.

### #571. Làm thế nào để tạo một Secret từ một tệp chứa thông tin xác thực?
**Mức độ:** `Senior`

Lệnh kubectl create secret generic với tùy chọn --from-file tạo một Secret trong đó tên tệp trở thành key và nội dung của nó trở thành value (được mã hóa base64). Bạn cũng có thể dùng --from-literal cho các giá trị riêng lẻ hoặc --from-env-file cho một tệp biến môi trường.

### #572. Mục đích của một Service headless (clusterIP: None) là gì?
**Mức độ:** `Senior`

Một Service headless không tạo ClusterIP ảo. Thay vào đó, các truy vấn DNS trả về trực tiếp địa chỉ IP của các Pod. Điều này hữu ích cho các ứng dụng stateful (cơ sở dữ liệu, hệ thống phân tán) khi client cần kết nối tới các Pod cụ thể hoặc khám phá tất cả thành viên của một cluster.

### #573. Chiến lược Deployment nào tạo tất cả Pod mới trước khi xóa các Pod cũ?
**Mức độ:** `Senior`

Chiến lược Recreate xóa tất cả Pod cũ trước khi tạo các Pod mới. Điều này gây downtime nhưng cần thiết khi ứng dụng không thể hỗ trợ nhiều phiên bản đồng thời (xung đột schema DB, tài nguyên độc quyền). RollingUpdate là chiến lược mặc định duy trì tính sẵn sàng.

### #574. Làm thế nào để tiêm một Secret dưới dạng biến môi trường vào container?
**Mức độ:** `Senior`

Để tiêm một key Secret cụ thể dưới dạng biến môi trường, hãy dùng env với valueFrom.secretKeyRef trong spec của container. Bạn cũng có thể dùng envFrom.secretRef để tiêm tất cả các key của Secret dưới dạng biến môi trường. Các giá trị được tự động giải mã từ base64.

### #575. Đơn vị 'm' trong một đặc tả CPU như '500m' có nghĩa là gì?
**Mức độ:** `Senior`

Đơn vị 'm' nghĩa là millicores (hoặc millicpu). 500m bằng 0.5 CPU hay 50% của một lõi. 1000m = 1 CPU đầy đủ. Ký hiệu này cho phép cấp phát chi tiết. Ví dụ, một ứng dụng nhẹ có thể yêu cầu 100m (10% của một lõi) trong khi một worker nặng sẽ yêu cầu 2000m (2 lõi đầy đủ).

### #576. Làm thế nào để xác minh rằng một Pod có thể phân giải tên DNS của các Service Kubernetes?
**Mức độ:** `Senior`

Các Service Kubernetes có thể truy cập qua DNS theo định dạng <service-name>.<namespace>.svc.cluster.local. Để kiểm tra, hãy chạy lệnh nslookup hoặc dig từ một Pod (kubectl exec). CoreDNS (hoặc kube-dns) xử lý việc phân giải DNS trong cluster. Mỗi Service tự động nhận được một bản ghi DNS.

### #577. Làm thế nào để cấu hình một Pod nhiều container với một sidecar cho việc ghi log?
**Mức độ:** `Senior`

Một Pod có thể chứa nhiều container chia sẻ cùng mạng (localhost) và có thể chia sẻ volume. Đối với một sidecar ghi log, hãy định nghĩa hai container trong spec của Pod cùng chia sẻ một volume emptyDir. Container chính ghi log vào volume, sidecar đọc chúng và chuyển tiếp tới một hệ thống tập trung.
