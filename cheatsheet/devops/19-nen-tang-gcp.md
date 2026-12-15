# 19. Nền tảng GCP

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#399** (`Mid-level`) — Compute Engine trong Google Cloud Platform là gì?
- **#400** (`Mid-level`) — Sự khác biệt giữa preemptible instance và standard instance trong Compute Engine là gì?
- **#401** (`Mid-level`) — Các lớp lưu trữ nào có sẵn trong Cloud Storage?
- **#402** (`Mid-level`) — VPC (Virtual Private Cloud) trong GCP là gì?
- **#403** (`Mid-level`) — Sự khác biệt giữa primitive role và predefined role trong GCP IAM là gì?
- **#404** (`Mid-level`) — Cloud Functions trong GCP là gì và khi nào sử dụng?
- **#405** (`Mid-level`) — Cloud SQL trong GCP là gì?
- **#406** (`Mid-level`) — GKE (Google Kubernetes Engine) là gì?
- **#407** (`Mid-level`) — Workload Identity trong GKE là gì và tại sao sử dụng?
- **#408** (`Mid-level`) — Làm thế nào để cấu hình Workload Identity cho một pod GKE?
- **#409** (`Mid-level`) — Sự khác biệt giữa chế độ cluster GKE Standard và Autopilot là gì?
- **#410** (`Mid-level`) — Các loại load balancer nào có sẵn trong GCP?
- **#411** (`Mid-level`) — Service Account trong GCP là gì và cách sử dụng?
- **#412** (`Mid-level`) — Giá Cloud Storage hoạt động như thế nào?
- **#413** (`Mid-level`) — Vai trò của Cloud IAM trong bảo mật GCP là gì?
- **#414** (`Mid-level`) — Sự khác biệt giữa persistent disk tiêu chuẩn và disk SSD trong Compute Engine là gì?
- **#415** (`Mid-level`) — Cloud Monitoring (trước đây là Stackdriver) trong GCP là gì?
- **#416** (`Mid-level`) — Làm thế nào để quản lý secret an toàn trong GCP?
- **#417** (`Mid-level`) — Sự khác biệt giữa Cloud Run và Cloud Functions là gì?
- **#418** (`Mid-level`) — Làm thế nào để chẩn đoán VM Compute Engine không khởi động được?
- **#419** (`Mid-level`) — VPC Peering trong GCP là gì và khi nào sử dụng nó?
- **#420** (`Mid-level`) — Làm thế nào để tối ưu hóa chi phí Cloud Storage cho dữ liệu hiếm khi được truy cập?

---

## Câu hỏi & Câu trả lời nhanh

### #399. Compute Engine trong Google Cloud Platform là gì?
**Mức độ:** `Mid-level`

Compute Engine là dịch vụ IaaS (Infrastructure as a Service) của Google Cloud cho phép tạo và quản lý máy ảo (VM) trên cơ sở hạ tầng của Google. Nó cung cấp hiệu suất cao, giá linh hoạt (preemptible, on-demand, committed use) và tích hợp gốc với các dịch vụ GCP khác như Cloud Storage, VPC và IAM. VM có thể sử dụng đĩa persistent hoặc SSD và hưởng lợi từ cơ sở hạ tầng mạng toàn cầu của Google.

### #400. Sự khác biệt giữa preemptible instance và standard instance trong Compute Engine là gì?
**Mức độ:** `Mid-level`

Preemptible instance có giá thấp hơn tới 80% so với standard instance nhưng có thể bị Google dừng bất cứ lúc nào (với thông báo trước 30 giây) nếu tài nguyên cần thiết ở nơi khác. Chúng có thời gian tồn tại tối đa 24 giờ. Lý tưởng cho các workload chịu lỗi như xử lý batch, job CI/CD hoặc render video. Standard instance đảm bảo tính khả dụng liên tục và phù hợp cho các workload quan trọng yêu cầu tính sẵn sàng cao.

### #401. Các lớp lưu trữ nào có sẵn trong Cloud Storage?
**Mức độ:** `Mid-level`

Cloud Storage cung cấp bốn lớp lưu trữ phù hợp với các trường hợp sử dụng khác nhau: Standard (truy cập thường xuyên, hiệu suất cao), Nearline (truy cập hàng tháng, lưu trữ backup), Coldline (truy cập hàng quý, lưu trữ trung hạn), và Archive (truy cập hàng năm, lưu trữ dài hạn với chi phí tối thiểu). Mỗi lớp cung cấp chi phí lưu trữ giảm dần nhưng chi phí truy cập tăng lên. Quản lý vòng đời tự động cho phép di chuyển đối tượng giữa các lớp dựa trên tuổi hoặc điều kiện được xác định, tối ưu hóa chi phí trong khi đảm bảo tính khả dụng.

### #402. VPC (Virtual Private Cloud) trong GCP là gì?
**Mức độ:** `Mid-level`

VPC là mạng riêng ảo toàn cầu trong GCP cách ly và bảo vệ các tài nguyên cloud. Không giống các cloud khác, GCP VPC là toàn cầu theo mặc định, không phải khu vực: subnet có tính khu vực nhưng VPC bao trùm tất cả các khu vực. Nó cung cấp định tuyến nội bộ tự động giữa các khu vực, firewall rules để kiểm soát lưu lượng, VPC peering để kết nối các VPC và Cloud VPN hoặc Interconnect để kết nối mạng on-premise. Subnet có thể ở chế độ auto hoặc custom để kiểm soát chi tiết phạm vi IP.

### #403. Sự khác biệt giữa primitive role và predefined role trong GCP IAM là gì?
**Mức độ:** `Mid-level`

Primitive role (Owner, Editor, Viewer) là các role legacy rộng cấp quyền ở cấp toàn bộ dự án và không được khuyến khích trong sản xuất vì quá lỏng lẻo. Predefined role chi tiết hơn và dành riêng cho một dịch vụ GCP (ví dụ: roles/storage.objectViewer, roles/compute.instanceAdmin), tuân theo nguyên tắc đặc quyền tối thiểu. Predefined role cho phép kiểm soát quyền chi tiết theo từng dịch vụ và được khuyến nghị cho bảo mật. Cũng có các custom role cho các nhu cầu cụ thể không được predefined role bao phủ.

### #404. Cloud Functions trong GCP là gì và khi nào sử dụng?
**Mức độ:** `Mid-level`

Cloud Functions là dịch vụ serverless để thực thi mã đáp ứng các sự kiện cloud mà không cần quản lý máy chủ. Hỗ trợ Node.js, Python, Go, Java và .NET. Hàm được kích hoạt bởi sự kiện HTTP, Pub/Sub, Cloud Storage, Firestore hoặc các dịch vụ GCP khác. Lý tưởng cho xử lý sự kiện nhẹ (thay đổi kích thước hình ảnh, webhooks, chuyển đổi dữ liệu), backend API đơn giản hoặc tự động hóa tác vụ. Hàm tự động scale từ 0 đến N instance dựa trên tải, với thanh toán dựa trên thời gian thực thi thực tế (pay-per-invocation). Có thời gian thực thi tối đa giới hạn 60 phút.

### #405. Cloud SQL trong GCP là gì?
**Mức độ:** `Mid-level`

Cloud SQL là dịch vụ database quan hệ được quản lý hoàn toàn hỗ trợ MySQL, PostgreSQL và SQL Server. Google tự động xử lý backup, replica, security patch và failover. Nó cung cấp tính khả dụng cao với read replicas, sao lưu tự động với point-in-time recovery và tích hợp IAM gốc cho xác thực. Scaling theo chiều dọc xảy ra với downtime tối thiểu và dịch vụ hỗ trợ kết nối riêng tư qua VPC và kết nối an toàn qua Cloud SQL Proxy. Lý tưởng cho các ứng dụng yêu cầu ACID và SQL chuẩn mà không cần quản lý cơ sở hạ tầng database.

### #406. GKE (Google Kubernetes Engine) là gì?
**Mức độ:** `Mid-level`

GKE là dịch vụ Kubernetes được quản lý của Google Cloud, đơn giản hóa việc triển khai, quản lý và scaling cluster Kubernetes. Google quản lý control plane (API server, etcd, scheduler) trong khi người dùng quản lý worker node. GKE cung cấp các tính năng tiên tiến như Autopilot (Kubernetes serverless), Workload Identity để tích hợp IAM, auto-scaling node và pod, tích hợp gốc với Cloud Monitoring và Cloud Logging, và hỗ trợ các phiên bản Kubernetes mới nhất. Nó cũng cung cấp binary authorization, network policies và private cluster để bảo mật, và hỗ trợ cluster đa khu vực cho tính khả dụng cao.

### #407. Workload Identity trong GKE là gì và tại sao sử dụng?
**Mức độ:** `Mid-level`

Workload Identity là cơ chế được khuyến nghị để cho phép các pod Kubernetes trong GKE truy cập an toàn vào các dịch vụ GCP. Nó liên kết một Kubernetes Service Account (KSA) với một Google Service Account (GSA) thông qua annotation, loại bỏ nhu cầu về khóa service account tĩnh (khóa JSON). Pod tự động lấy được thông tin xác thực tạm thời thông qua metadata server. Điều này tuân theo nguyên tắc đặc quyền tối thiểu, loại bỏ rủi ro rò rỉ secret, tạo điều kiện cho việc xoay thông tin xác thực và tích hợp gốc với IAM để kiểm soát quyền chi tiết theo namespace và workload.

### #408. Làm thế nào để cấu hình Workload Identity cho một pod GKE?
**Mức độ:** `Mid-level`

Cấu hình yêu cầu bốn bước: 1) Bật Workload Identity trên cluster GKE và node pool. 2) Tạo Google Service Account (GSA) với các quyền IAM cần thiết. 3) Tạo Kubernetes Service Account (KSA) trong namespace liên quan. 4) Liên kết cả hai thông qua annotation trên KSA và IAM binding cấp cho KSA vai trò workloadIdentityUser trên GSA. Pod sau đó phải tham chiếu KSA này trong đặc tả của nó. Thông tin xác thực được tự động đưa vào thông qua metadata server mà không cần mount secret thủ công.

### #409. Sự khác biệt giữa chế độ cluster GKE Standard và Autopilot là gì?
**Mức độ:** `Mid-level`

Trong chế độ Standard, người dùng quản lý hoàn toàn các node pool (kích thước, loại máy, scaling, upgrades), cung cấp tính linh hoạt tối đa nhưng yêu cầu nhiều quản lý hơn. Trong chế độ Autopilot, Google quản lý hoàn toàn cơ sở hạ tầng node: provisioning tự động, scaling, bảo mật, patches. Bạn chỉ trả tiền cho tài nguyên (CPU/RAM) được sử dụng bởi pod, không phải cho các node nhàn rỗi. Autopilot thực thi các phương pháp bảo mật tốt nhất (Workload Identity bắt buộc, binary authorization) và giới hạn một số cấu hình nâng cao. Standard phù hợp với các workload yêu cầu kiểm soát chính xác, Autopilot phù hợp với các nhóm muốn tập trung vào ứng dụng mà không quản lý cơ sở hạ tầng.

### #410. Các loại load balancer nào có sẵn trong GCP?
**Mức độ:** `Mid-level`

GCP cung cấp một số load balancer: 1) HTTP(S) Load Balancer (toàn cầu, layer 7, định tuyến dựa trên nội dung, SSL offloading, Cloud CDN). 2) TCP/SSL Proxy Load Balancer (toàn cầu, layer 4, cho lưu lượng không phải HTTP). 3) Network Load Balancer (khu vực, layer 4, độ trễ siêu thấp, bảo toàn IP nguồn). 4) Internal Load Balancer (khu vực, VPC riêng tư, cho lưu lượng nội bộ giữa các dịch vụ). Load balancer toàn cầu cung cấp IP anycast và định tuyến thông minh đến khu vực gần nhất. Lựa chọn phụ thuộc vào giao thức (HTTP vs TCP/UDP), phạm vi (toàn cầu vs khu vực) và nhu cầu về độ trễ và các tính năng nâng cao như Cloud Armor để bảo mật.

### #411. Service Account trong GCP là gì và cách sử dụng?
**Mức độ:** `Mid-level`

Service Account là một danh tính đặc biệt cho các ứng dụng và dịch vụ (không phải con người) để truy cập an toàn vào tài nguyên GCP. Nó có địa chỉ email duy nhất (định dạng: name@project-id.iam.gserviceaccount.com) và có thể nhận role IAM như người dùng. Hai phương pháp xác thực: khóa JSON có thể tải xuống (không được khuyến khích trong sản xuất do rủi ro rò rỉ) hoặc các cơ chế cloud-native như Workload Identity (GKE) hoặc impersonation. Các ứng dụng chạy trên Compute Engine, Cloud Functions hoặc GKE có thể sử dụng default service account hoặc custom service account với quyền tối thiểu theo nguyên tắc đặc quyền tối thiểu.

### #412. Giá Cloud Storage hoạt động như thế nào?
**Mức độ:** `Mid-level`

Giá Cloud Storage có ba thành phần chính: 1) Chi phí lưu trữ trên mỗi GB/tháng thay đổi theo lớp (Standard đắt nhất, Archive rẻ nhất). 2) Chi phí thao tác (GET, PUT, DELETE) thay đổi theo lớp và số lượng thao tác. 3) Chi phí lưu lượng mạng đi (egress) ngoài hạn mức miễn phí, thay đổi theo đích (giữa các khu vực GCP, đến internet). Chi phí lưu trữ giảm với các lớp lưu trữ nhưng chi phí truy cập tăng lên. Sử dụng lifecycle policies để tự động di chuyển đối tượng đến các lớp rẻ hơn dựa trên tuổi sẽ tối ưu hóa đáng kể chi phí.

### #413. Vai trò của Cloud IAM trong bảo mật GCP là gì?
**Mức độ:** `Mid-level`

Cloud IAM (Identity and Access Management) là hệ thống kiểm soát truy cập trung tâm của GCP, theo mô hình "ai (identity) có thể làm gì (role) trên tài nguyên nào (resource)". Nó áp dụng nguyên tắc đặc quyền tối thiểu bằng cách chỉ cấp các quyền cần thiết. IAM hỗ trợ ba loại role (primitive, predefined, custom) và cho phép các chính sách ở cấp tổ chức, folder, dự án hoặc tài nguyên riêng lẻ. Các chính sách được kế thừa theo hệ thống phân cấp nhưng có thể bị hạn chế. IAM tích hợp với Workload Identity cho các workload Kubernetes và hỗ trợ các điều kiện IAM (dựa trên thuộc tính như IP, thời gian, loại tài nguyên) để kiểm soát truy cập theo ngữ cảnh chi tiết.

### #414. Sự khác biệt giữa persistent disk tiêu chuẩn và disk SSD trong Compute Engine là gì?
**Mức độ:** `Mid-level`

Persistent disk tiêu chuẩn (PD Standard) sử dụng ổ cứng từ tính (HDD), cung cấp chi phí thấp hơn nhưng hiệu suất IOPS và throughput hạn chế, phù hợp cho workload tuần tự hoặc cường độ thấp (backup, data lake). Persistent disk SSD (PD SSD) sử dụng ổ SSD, cung cấp hiệu suất IOPS và độ trễ cao hơn đáng kể, phù hợp cho cơ sở dữ liệu, workload giao dịch hoặc ứng dụng yêu cầu hiệu suất nhất quán. GCP cũng cung cấp PD Balanced (thỏa hiệp chi phí-hiệu suất) và SSD cục bộ (độ trễ cực thấp nhưng tạm thời, dữ liệu bị mất nếu VM dừng). Lựa chọn phụ thuộc vào ngân sách, nhu cầu IOPS và mức độ quan trọng của workload.

### #415. Cloud Monitoring (trước đây là Stackdriver) trong GCP là gì?
**Mức độ:** `Mid-level`

Cloud Monitoring là dịch vụ observability của GCP để thu thập, trực quan hóa và cảnh báo về các metrics tài nguyên cloud và ứng dụng. Nó tự động thu thập metrics từ các dịch vụ GCP (CPU, RAM, disk, mạng) và cho phép thu thập custom metrics qua API. Dashboard kiểu Grafana cho phép tạo các trực quan hóa tùy chỉnh. Hệ thống alerting hỗ trợ các điều kiện phức tạp (ngưỡng, tốc độ thay đổi, dữ liệu thiếu) với thông báo qua email, SMS, Pub/Sub, webhook, PagerDuty. Nó tích hợp gốc với Cloud Logging để tương quan logs và metrics, đồng thời hỗ trợ uptime checks để giám sát tính khả dụng của endpoint.

### #416. Làm thế nào để quản lý secret an toàn trong GCP?
**Mức độ:** `Mid-level`

GCP cung cấp Secret Manager như một dịch vụ chuyên dụng để lưu trữ và quản lý secret (API key, mật khẩu, chứng chỉ). Secret được mã hóa khi nghỉ với Cloud KMS, hỗ trợ versioning tự động với khả năng rollback và cung cấp audit hoàn chỉnh qua Cloud Logging. Quyền truy cập được kiểm soát qua IAM với các role chi tiết (secretmanager.secretAccessor để đọc). Đối với GKE, External Secrets Operator hoặc Workload Identity được khuyến nghị để inject secret vào pod mà không lưu chúng trong manifest. Tránh tuyệt đối khóa JSON service account trong production, ưu tiên Workload Identity. Secret cũng có thể được mount qua CSI driver để truy cập dựa trên tệp trong pod.

### #417. Sự khác biệt giữa Cloud Run và Cloud Functions là gì?
**Mức độ:** `Mid-level`

Cloud Functions là FaaS (Function as a Service) serverless để thực thi mã hướng sự kiện với các trigger tự động (HTTP, Pub/Sub, Storage), giới hạn ở các runtime cụ thể và thời gian thực thi 60 phút. Cloud Run là CaaS (Container as a Service) serverless để triển khai container Docker tùy ý được expose qua HTTP, cung cấp linh hoạt hơn (lựa chọn ngôn ngữ, dependency tùy chỉnh, port tùy chỉnh). Cả hai đều tự động mở rộng từ 0 đến N instance và tính phí theo thời gian thực thi. Cloud Functions lý tưởng cho các tác vụ đơn giản, nhẹ, Cloud Run cho các ứng dụng web hoàn chỉnh, REST API hoặc workload yêu cầu dependency phức tạp hoặc runtime không được Functions hỗ trợ.

### #418. Làm thế nào để chẩn đoán VM Compute Engine không khởi động được?
**Mức độ:** `Mid-level`

Một số bước chẩn đoán: 1) Kiểm tra log console nối tiếp (serial port output) qua console GCP hoặc gcloud compute instances get-serial-port-output để xem lỗi boot. 2) Kiểm tra hạn ngạch dự án (CPU, disk, IP) vì đạt đến hạn ngạch sẽ chặn việc tạo. 3) Xác minh image và disk được gắn kèm (hư hỏng, kích thước không đủ). 4) Kiểm tra metadata startup script để tìm lỗi cấu hình. 5) Kiểm tra quyền IAM của service account được gắn kèm. 6) Kiểm tra firewall rule có khả năng chặn lưu lượng cần thiết. 7) Sử dụng chế độ debug bằng cách gắn disk vào VM khác để kiểm tra. Lỗi phổ biến bao gồm: vượt quá hạn ngạch, startup script sai, disk đầy hoặc thiếu driver mạng.

### #419. VPC Peering trong GCP là gì và khi nào sử dụng nó?
**Mức độ:** `Mid-level`

VPC Peering kết nối hai VPC (cùng tổ chức hoặc giữa các tổ chức) để giao tiếp qua IP riêng tư như thể chúng ở trong cùng một mạng, mà không phải qua internet. Lưu lượng vẫn ở trên backbone Google, cung cấp hiệu suất và bảo mật cao. Các route được trao đổi tự động nhưng firewall rule vẫn độc lập theo từng VPC. Trường hợp sử dụng: kết nối các môi trường cô lập (prod/staging), chia sẻ dịch vụ tập trung (monitoring, DNS) hoặc kết nối các dự án từ các nhóm khác nhau. Hạn chế: không có peering bắc cầu (nếu A peer B và B peer C, A không thể giao tiếp trực tiếp với C), và các dải IP không được trùng lặp.

### #420. Làm thế nào để tối ưu hóa chi phí Cloud Storage cho dữ liệu hiếm khi được truy cập?
**Mức độ:** `Mid-level`

Một số chiến lược tối ưu hóa: 1) Sử dụng lifecycle policy để tự động chuyển đối tượng sang các lớp rẻ hơn dựa trên tuổi (vd: Standard → Nearline sau 30 ngày → Coldline sau 90 ngày → Archive sau 365 ngày). 2) Kích hoạt Object Lifecycle Management với quy tắc có điều kiện (age, createdBefore, matchesPrefix). 3) Tự động xóa các phiên bản cũ với noncurrentTimeBefore trong versioning. 4) Sử dụng Coldline (truy cập hàng quý, $0.004/GB/tháng) hoặc Archive (truy cập hàng năm, $0.0012/GB/tháng) cho backup dài hạn. 5) Phân tích các pattern truy cập qua Cloud Storage Analytics để xác định các đối tượng ít sử dụng. Hãy chú ý đến chi phí retrieval và early deletion fees cho các lớp lưu trữ.
