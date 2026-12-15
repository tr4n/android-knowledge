# 05. Google Cloud Platform - Cơ bản

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#91** (`Junior`) — Dự án GCP là gì?
- **#92** (`Junior`) — Định dạng của Project ID trong GCP là gì?
- **#93** (`Junior`) — IAM trong Google Cloud Platform là gì?
- **#94** (`Junior`) — Sự khác biệt giữa vai trò nguyên thủy (primitive role) và vai trò định nghĩa trước (predefined role) trong IAM là gì?
- **#95** (`Junior`) — Service account trong GCP là gì?
- **#96** (`Junior`) — Làm thế nào để xác thực ứng dụng cục bộ với service account GCP?
- **#97** (`Junior`) — Cloud Storage trong GCP là gì?
- **#98** (`Junior`) — Sự khác biệt giữa lớp lưu trữ Standard và Coldline là gì?
- **#99** (`Junior`) — Làm thế nào để tạo bucket Cloud Storage bằng gsutil?
- **#100** (`Junior`) — Compute Engine trong GCP là gì?
- **#101** (`Junior`) — Sự khác biệt giữa phiên bản preemptible và phiên bản standard là gì?
- **#102** (`Junior`) — Cloud Shell trong GCP là gì?
- **#103** (`Junior`) — Làm thế nào để đặt dự án hoạt động với gcloud CLI?
- **#104** (`Junior`) — Làm thế nào để sao chép tệp cục bộ vào Cloud Storage bằng gsutil?
- **#105** (`Junior`) — Region và zone trong GCP là gì?
- **#106** (`Junior`) — Làm thế nào để bật API GCP cho một dự án?
- **#107** (`Junior`) — Thanh toán trong GCP hoạt động như thế nào?
- **#108** (`Junior`) — Thực hành tốt nhất để quản lý khóa service account là gì?
- **#109** (`Junior`) — Làm thế nào để liệt kê tất cả các phiên bản Compute Engine trong một dự án bằng gcloud?
- **#110** (`Junior`) — Làm thế nào để SSH vào phiên bản Compute Engine bằng gcloud?

---

## Câu hỏi & Câu trả lời nhanh

### #91. Dự án GCP là gì?
**Mức độ:** `Junior`

Dự án GCP là đơn vị tổ chức cơ bản trong Google Cloud Platform. Nó nhóm các tài nguyên (VM, bucket, cơ sở dữ liệu), người dùng và thanh toán. Mỗi tài nguyên thuộc về chính xác một dự án, cho phép cô lập môi trường (dev, staging, prod) và kiểm soát truy cập thông qua IAM.

### #92. Định dạng của Project ID trong GCP là gì?
**Mức độ:** `Junior`

Project ID là một định danh duy nhất và không thể thay đổi gồm 6 đến 30 ký tự (chữ thường, số, dấu gạch ngang). Nó được đặt khi tạo dự án và không thể thay đổi sau đó. Project Name, ngược lại, có thể được sửa đổi bất cứ lúc nào và không có ràng buộc về định dạng.

### #93. IAM trong Google Cloud Platform là gì?
**Mức độ:** `Junior`

IAM (Identity and Access Management) là hệ thống quản lý truy cập của GCP. Nó xác định ai (danh tính) có thể làm gì (vai trò) trên tài nguyên nào. IAM tuân theo nguyên tắc đặc quyền tối thiểu: chỉ cấp các quyền cần thiết. Vai trò có thể được gán cho người dùng, nhóm hoặc service account.

### #94. Sự khác biệt giữa vai trò nguyên thủy (primitive role) và vai trò định nghĩa trước (predefined role) trong IAM là gì?
**Mức độ:** `Junior`

Vai trò nguyên thủy (Owner, Editor, Viewer) là các vai trò rộng kế thừa áp dụng cho tất cả tài nguyên dự án. Vai trò định nghĩa trước có tính chi tiết và đặc thù cho từng dịch vụ (ví dụ: roles/bigquery.dataViewer). GCP khuyến nghị sử dụng vai trò định nghĩa trước để tuân theo nguyên tắc đặc quyền tối thiểu.

### #95. Service account trong GCP là gì?
**Mức độ:** `Junior`

Service account là một danh tính phi nhân loại được sử dụng bởi các ứng dụng, VM hoặc dịch vụ để xác thực với API GCP. Nó có một email duy nhất theo định dạng name@project.iam.gserviceaccount.com và có thể được gán vai trò IAM. Service account cho phép áp dụng nguyên tắc đặc quyền tối thiểu cho các workload tự động.

### #96. Làm thế nào để xác thực ứng dụng cục bộ với service account GCP?
**Mức độ:** `Junior`

Để xác thực ứng dụng cục bộ, tạo khóa JSON cho service account và đặt biến môi trường GOOGLE_APPLICATION_CREDENTIALS trỏ đến tệp này. Các client library của GCP tự động sử dụng biến này để xác thực. Phương pháp này chỉ được khuyến nghị cho phát triển cục bộ, không phải sản xuất.

### #97. Cloud Storage trong GCP là gì?
**Mức độ:** `Junior`

Cloud Storage là dịch vụ lưu trữ đối tượng phân tán và có tính sẵn sàng cao. Dữ liệu được tổ chức thành các bucket (container) chứa các đối tượng (tệp). Nó cung cấp các lớp lưu trữ khác nhau (Standard, Nearline, Coldline, Archive) dựa trên tần suất truy cập. Cloud Storage được sử dụng cho data lake, sao lưu, tài sản tĩnh và trao đổi dữ liệu.

### #98. Sự khác biệt giữa lớp lưu trữ Standard và Coldline là gì?
**Mức độ:** `Junior`

Standard được tối ưu cho dữ liệu truy cập thường xuyên (hot data) với chi phí lưu trữ cao hơn nhưng không có phí truy xuất. Coldline dành cho dữ liệu hiếm khi truy cập (một lần mỗi quý), với chi phí lưu trữ thấp hơn nhưng có phí truy xuất. Lựa chọn phụ thuộc vào mẫu truy cập dữ liệu.

### #99. Làm thế nào để tạo bucket Cloud Storage bằng gsutil?
**Mức độ:** `Junior`

Lệnh gsutil mb (make bucket) tạo một bucket mới. Tên bucket phải duy nhất trên toàn bộ GCP. Bạn có thể chỉ định khu vực bằng -l và lớp lưu trữ bằng -c. Ví dụ: gsutil mb -l europe-west1 -c standard gs://my-bucket. Tiền tố gs:// là bắt buộc để xác định tài nguyên Cloud Storage.

### #100. Compute Engine trong GCP là gì?
**Mức độ:** `Junior`

Compute Engine là dịch vụ IaaS (Infrastructure as a Service) của GCP để tạo các máy ảo (VM) có thể tùy chỉnh. Nó cung cấp toàn quyền kiểm soát OS, phần cứng (CPU, RAM, GPU), mạng và lưu trữ. Compute Engine được sử dụng khi cần tính linh hoạt tối đa hoặc cho các workload yêu cầu cấu hình cụ thể.

### #101. Sự khác biệt giữa phiên bản preemptible và phiên bản standard là gì?
**Mức độ:** `Junior`

Phiên bản preemptible (hiện được gọi là Spot VM) có giá rẻ hơn tới 91% nhưng có thể bị GCP gián đoạn bất cứ lúc nào với thông báo 30 giây và tự động dừng sau 24 giờ. Chúng lý tưởng cho công việc batch, xử lý dữ liệu không quan trọng hoặc workload chịu lỗi.

### #102. Cloud Shell trong GCP là gì?
**Mức độ:** `Junior`

Cloud Shell là môi trường phát triển trực tuyến có thể truy cập từ bảng điều khiển GCP. Nó cung cấp một máy ảo ephemeral với 5 GB lưu trữ persistent, gcloud CLI đã cài sẵn và các công cụ như Python, Docker, kubectl. Cloud Shell miễn phí và cho phép tương tác với GCP mà không cần cấu hình môi trường cục bộ.

### #103. Làm thế nào để đặt dự án hoạt động với gcloud CLI?
**Mức độ:** `Junior`

Lệnh gcloud config set project PROJECT_ID đặt dự án mặc định cho tất cả các lệnh gcloud tiếp theo. Bạn cũng có thể sử dụng cờ --project với từng lệnh để nhắm mục tiêu vào một dự án cụ thể mà không cần thay đổi cấu hình. Lệnh gcloud config list hiển thị cấu hình hiện tại bao gồm dự án hoạt động.

### #104. Làm thế nào để sao chép tệp cục bộ vào Cloud Storage bằng gsutil?
**Mức độ:** `Junior`

Lệnh gsutil cp sao chép tệp giữa hệ thống cục bộ và Cloud Storage. Cú pháp là gsutil cp nguồn đích. Để sao chép vào GCS: gsutil cp file.txt gs://bucket/path/. Tùy chọn -r cho phép sao chép thư mục đệ quy, và -m kích hoạt chế độ đa luồng cho việc chuyển lớn.

### #105. Region và zone trong GCP là gì?
**Mức độ:** `Junior`

Region là một khu vực địa lý (ví dụ: europe-west1) chứa nhiều zone (trung tâm dữ liệu độc lập như europe-west1-a, europe-west1-b). Các zone trong cùng region có độ trễ rất thấp giữa chúng. Lựa chọn region ảnh hưởng đến độ trễ, tuân thủ quy định và tính sẵn sàng. Tài nguyên zonal (VM) tồn tại trong một zone duy nhất, tài nguyên regional được nhân bản.

### #106. Làm thế nào để bật API GCP cho một dự án?
**Mức độ:** `Junior`

API GCP phải được bật rõ ràng trước khi sử dụng. Lệnh gcloud services enable API_NAME kích hoạt một API (ví dụ: gcloud services enable bigquery.googleapis.com). Bạn cũng có thể bật thông qua bảng điều khiển trong APIs & Services. Lệnh gcloud services list --enabled hiển thị các API đã được bật.

### #107. Thanh toán trong GCP hoạt động như thế nào?
**Mức độ:** `Junior`

Thanh toán GCP được liên kết với một billing account có thể được liên kết với nhiều dự án. Mỗi tài nguyên được sử dụng tạo ra chi phí được tính vào tài khoản. Có thể đặt cảnh báo ngân sách, hạn ngạch và xuất dữ liệu thanh toán sang BigQuery để phân tích. Nhãn cho phép phân loại chi phí theo nhóm hoặc môi trường.

### #108. Thực hành tốt nhất để quản lý khóa service account là gì?
**Mức độ:** `Junior`

Thực hành tốt nhất là tránh các khóa JSON khi có thể. Trên GCP, sử dụng Workload Identity cho GKE hoặc metadata credentials cho Compute Engine. Khóa JSON chỉ nên được sử dụng cho môi trường bên ngoài (CI/CD, dev cục bộ). Xoay vòng thường xuyên, lưu trữ an toàn (Secret Manager) và xóa khóa không sử dụng là thiết yếu.

### #109. Làm thế nào để liệt kê tất cả các phiên bản Compute Engine trong một dự án bằng gcloud?
**Mức độ:** `Junior`

Lệnh gcloud compute instances list hiển thị tất cả các VM trong dự án hiện tại với tên, zone, loại máy, IP nội bộ/bên ngoài và trạng thái của chúng. Bạn có thể lọc bằng --filter (ví dụ: --filter="status=RUNNING") và định dạng đầu ra bằng --format (ví dụ: --format="table(name,zone,status)"). Tùy chọn --zones cho phép nhắm mục tiêu vào các zone cụ thể.

### #110. Làm thế nào để SSH vào phiên bản Compute Engine bằng gcloud?
**Mức độ:** `Junior`

Lệnh gcloud compute ssh INSTANCE_NAME kết nối qua SSH đến VM. gcloud tự động quản lý các khóa SSH và quy tắc tường lửa. Bạn có thể chỉ định zone bằng --zone nếu nhiều VM có cùng tên. Tùy chọn --tunnel-through-iap sử dụng Identity-Aware Proxy cho VM không có IP công cộng, tăng cường bảo mật.
