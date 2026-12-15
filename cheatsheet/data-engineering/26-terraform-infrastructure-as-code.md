# 26. Terraform - Infrastructure as Code

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#511** (`Senior`) — Terraform là gì và ưu điểm chính của nó so với cấu hình hạ tầng thủ công là gì?
- **#512** (`Senior`) — Vai trò của một provider trong Terraform là gì?
- **#513** (`Senior`) — Sự khác biệt giữa một resource và một data source trong Terraform là gì?
- **#514** (`Senior`) — Mục đích của tệp terraform.tfstate là gì?
- **#515** (`Senior`) — Lệnh nào nên được chạy để xem các thay đổi mà Terraform sẽ thực hiện mà không áp dụng chúng?
- **#516** (`Senior`) — Làm thế nào để định nghĩa một biến trong Terraform và đâu là ưu tiên của các phương pháp gán khác nhau?
- **#517** (`Senior`) — Sự khác biệt giữa outputs và variables trong Terraform là gì?
- **#518** (`Senior`) — Module Terraform là gì và tại sao nên sử dụng nó?
- **#519** (`Senior`) — Làm thế nào để tham chiếu một thuộc tính từ một resource trong một resource Terraform khác?
- **#520** (`Senior`) — Remote backend là gì và tại sao nó được khuyến nghị cho các nhóm?
- **#521** (`Senior`) — Làm thế nào để cấu hình state locking với backend GCS trên Google Cloud Platform?
- **#522** (`Senior`) — Workspaces Terraform được sử dụng để làm gì?
- **#523** (`Senior`) — Làm thế nào để import một resource hiện có vào Terraform?
- **#524** (`Senior`) — Sự khác biệt giữa count và for_each để tạo nhiều resources là gì?
- **#525** (`Senior`) — Làm thế nào để quản lý secrets và dữ liệu nhạy cảm trong Terraform?
- **#526** (`Senior`) — Drift là gì và làm thế nào để phát hiện nó trong Terraform?
- **#527** (`Senior`) — Làm thế nào để cấu trúc một dự án Terraform cho hạ tầng GCP sản xuất?
- **#528** (`Senior`) — Sự khác biệt giữa terraform destroy và xóa resources thủ công là gì?
- **#529** (`Senior`) — Làm thế nào để sử dụng locals trong Terraform và khi nào nên ưu tiên hơn variables?
- **#530** (`Senior`) — Làm thế nào để quản lý các phụ thuộc giữa các resources khi tham chiếu ngầm không đủ?

---

## Câu hỏi & Câu trả lời nhanh

### #511. Terraform là gì và ưu điểm chính của nó so với cấu hình hạ tầng thủ công là gì?
**Mức độ:** `Senior`

Terraform là một công cụ Infrastructure as Code (IaC) do HashiCorp phát triển, cho phép định nghĩa và cấp phát hạ tầng theo cách khai báo thông qua các tệp cấu hình. Ưu điểm chính là khả năng tái lập: cùng một cấu hình luôn tạo ra cùng một kết quả, loại bỏ sai sót do con người và cho phép quản lý phiên bản hạ tầng giống như mã nguồn.

### #512. Vai trò của một provider trong Terraform là gì?
**Mức độ:** `Senior`

Provider là một plugin cho phép Terraform tương tác với một nền tảng cụ thể (AWS, GCP, Azure, v.v.). Nó dịch các resources Terraform thành các lệnh gọi API đến dịch vụ mục tiêu. Mỗi provider phải được cấu hình với credentials cần thiết và phơi bày các loại resource khả dụng cho nền tảng đó.

### #513. Sự khác biệt giữa một resource và một data source trong Terraform là gì?
**Mức độ:** `Senior`

Một resource tạo và quản lý một thành phần hạ tầng (tạo, sửa đổi, xóa), trong khi một data source cho phép đọc thông tin về các resources hiện có mà không sửa đổi chúng. Data sources hữu ích để tham chiếu các thành phần được tạo bên ngoài Terraform hoặc bởi các cấu hình khác.

### #514. Mục đích của tệp terraform.tfstate là gì?
**Mức độ:** `Senior`

Tệp terraform.tfstate lưu trữ trạng thái hiện tại của hạ tầng được quản lý bởi Terraform. Nó cho phép Terraform biết các resources hiện có, phát hiện sự khác biệt giữa trạng thái mong muốn và thực tế, và lập kế hoạch các thay đổi cần thiết. Tệp này chứa thông tin nhạy cảm và phải được bảo vệ.

### #515. Lệnh nào nên được chạy để xem các thay đổi mà Terraform sẽ thực hiện mà không áp dụng chúng?
**Mức độ:** `Senior`

Lệnh terraform plan so sánh trạng thái hiện tại với cấu hình mong muốn và hiển thị các resources cần tạo, sửa đổi hoặc xóa. Nó không thực hiện thay đổi thực tế, cho phép xác thực các thay đổi trước khi áp dụng chúng bằng terraform apply. Đây là bước quan trọng trong mọi workflow Terraform.

### #516. Làm thế nào để định nghĩa một biến trong Terraform và đâu là ưu tiên của các phương pháp gán khác nhau?
**Mức độ:** `Senior`

Các biến được định nghĩa với khối variable và có thể được gán qua nhiều phương pháp. Thứ tự ưu tiên (từ thấp đến cao) là: giá trị mặc định, tệp terraform.tfvars, các tệp *.auto.tfvars, flag -var-file, biến môi trường TF_VAR_*, và flag -var trên dòng lệnh. Hệ thống cấp bậc này cho phép ghi đè giá trị theo ngữ cảnh.

### #517. Sự khác biệt giữa outputs và variables trong Terraform là gì?
**Mức độ:** `Senior`

Variables là các đầu vào cho phép tham số hóa cấu hình Terraform, trong khi outputs là các giá trị được phơi bày sau khi thực thi. Outputs cho phép chia sẻ thông tin giữa các module, hiển thị các giá trị quan trọng (như IP công cộng), hoặc sử dụng chúng trong các công cụ khác qua terraform output.

### #518. Module Terraform là gì và tại sao nên sử dụng nó?
**Mức độ:** `Senior`

Module là một container cho nhiều resources được sử dụng cùng nhau. Nó cho phép tái sử dụng cấu hình, đóng gói độ phức tạp và tổ chức mã thành các thành phần logic. Modules có thể là local, được lưu trữ trong registry (công khai hoặc riêng tư), hoặc đến từ các nguồn Git. Chúng chấp nhận variables làm đầu vào và phơi bày outputs.

### #519. Làm thế nào để tham chiếu một thuộc tính từ một resource trong một resource Terraform khác?
**Mức độ:** `Senior`

Cú pháp là resource_type.resource_name.attribute. Ví dụ: google_compute_instance.my_vm.network_interface[0].network_ip tham chiếu IP của một VM GCP. Terraform sử dụng các tham chiếu này để xây dựng đồ thị phụ thuộc và xác định thứ tự tạo. Các tham chiếu ngầm tự động tạo ra các phụ thuộc cần thiết.

### #520. Remote backend là gì và tại sao nó được khuyến nghị cho các nhóm?
**Mức độ:** `Senior`

Remote backend lưu trữ state Terraform trên một máy chủ từ xa (GCS, S3, Azure Blob, Terraform Cloud) thay vì cục bộ. Điều này cho phép chia sẻ state giữa các thành viên trong nhóm, locking để ngăn xung đột sửa đổi đồng thời, quản lý phiên bản để khôi phục, và bảo mật tốt hơn vì state chứa dữ liệu nhạy cảm.

### #521. Làm thế nào để cấu hình state locking với backend GCS trên Google Cloud Platform?
**Mức độ:** `Senior`

Backend GCS hỗ trợ state locking gốc mà không cần cấu hình bổ sung. Chỉ cần cấu hình backend với bucket và prefix. Locking là tự động và sử dụng tệp .tflock trong bucket. Điều này ngăn hai người dùng chạy terraform apply đồng thời trên cùng một state.

### #522. Workspaces Terraform được sử dụng để làm gì?
**Mức độ:** `Senior`

Workspaces cho phép quản lý nhiều phiên bản của cùng một tập resources với cùng mã nhưng state riêng biệt. Trường hợp sử dụng điển hình: môi trường dev/staging/prod. Mỗi workspace có tệp state riêng. Biến terraform.workspace cho phép điều chỉnh cấu hình dựa trên môi trường đang hoạt động.

### #523. Làm thế nào để import một resource hiện có vào Terraform?
**Mức độ:** `Senior`

Lệnh terraform import cho phép thêm một resource hiện có vào state. Cú pháp là terraform import resource_type.resource_name resource_id. Đầu tiên hãy viết cấu hình resource trong mã, sau đó chạy import. Kể từ Terraform 1.5, khối import trong mã cho phép tự động hóa quá trình này.

### #524. Sự khác biệt giữa count và for_each để tạo nhiều resources là gì?
**Mức độ:** `Senior`

count tạo các resources được lập chỉ mục theo số (0, 1, 2...), gây ra vấn đề nếu một phần tử bị xóa ở giữa (dịch chuyển chỉ mục). for_each sử dụng các khóa duy nhất (map hoặc set), cung cấp sự ổn định tốt hơn vì mỗi resource được xác định bởi khóa, không phải vị trí. Vì lý do này, for_each thường được ưa chuộng.

### #525. Làm thế nào để quản lý secrets và dữ liệu nhạy cảm trong Terraform?
**Mức độ:** `Senior`

Một số cách tiếp cận bổ sung: đánh dấu variables và outputs với sensitive = true để ẩn trong log, sử dụng trình quản lý secrets bên ngoài (Vault, Secret Manager), không bao giờ commit các tệp .tfvars chứa secrets, sử dụng biến môi trường TF_VAR_*. State chứa các giá trị nhạy cảm và phải được bảo vệ.

### #526. Drift là gì và làm thế nào để phát hiện nó trong Terraform?
**Mức độ:** `Senior`

Drift xảy ra khi hạ tầng thực tế khác với trạng thái mà Terraform biết, thường là sau các sửa đổi thủ công. terraform plan phát hiện drift bằng cách so sánh trạng thái thực tế với tệp state. terraform refresh cập nhật state để phản ánh hạ tầng thực tế mà không áp dụng thay đổi.

### #527. Làm thế nào để cấu trúc một dự án Terraform cho hạ tầng GCP sản xuất?
**Mức độ:** `Senior`

Cấu trúc được khuyến nghị tách các môi trường (envs/dev, envs/prod), tập trung các module có thể tái sử dụng (modules/), sử dụng các tệp riêng biệt theo trách nhiệm (main.tf, variables.tf, outputs.tf, providers.tf, backend.tf). Modules đóng gói các pattern phổ biến (VPC, GKE, BigQuery), các môi trường khởi tạo chúng với các tham số cụ thể.

### #528. Sự khác biệt giữa terraform destroy và xóa resources thủ công là gì?
**Mức độ:** `Senior`

terraform destroy xóa resources theo đúng thứ tự, tôn trọng các phụ thuộc và cập nhật state. Việc xóa thủ công để lại state không nhất quán: Terraform sẽ tin rằng resources vẫn tồn tại. Cần terraform state rm hoặc terraform refresh để sửa. Luôn sử dụng Terraform cho các sửa đổi.

### #529. Làm thế nào để sử dụng locals trong Terraform và khi nào nên ưu tiên hơn variables?
**Mức độ:** `Senior`

Locals định nghĩa các giá trị được tính toán hoặc dẫn xuất bên trong module, không được phơi bày ra ngoài. Sử dụng locals cho các biểu thức được tái sử dụng nhiều lần, các giá trị dẫn xuất (nối chuỗi, tính toán), hoặc để đơn giản hóa các biểu thức phức tạp. Ưu tiên variables cho các giá trị có thể được cấu hình bởi người dùng module.

### #530. Làm thế nào để quản lý các phụ thuộc giữa các resources khi tham chiếu ngầm không đủ?
**Mức độ:** `Senior`

Sử dụng depends_on để tạo phụ thuộc rõ ràng khi không có tham chiếu thuộc tính giữa các resources nhưng cần thứ tự. Trường hợp điển hình: một resource phải tồn tại trước một resource khác mà không có liên kết dữ liệu (ví dụ: IAM policy trước resource sử dụng nó), hoặc cho các phụ thuộc trên toàn bộ module. Tránh lạm dụng depends_on vì nó che giấu đồ thị thực.
