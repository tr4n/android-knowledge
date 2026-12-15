# 15. Terraform Nâng cao

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#309** (`Mid-level`) — Module Terraform là gì?
- **#310** (`Mid-level`) — Sự khác biệt chính giữa workspace và module là gì?
- **#311** (`Mid-level`) — Lợi thế chính của việc sử dụng remote backend như S3 thay vì state cục bộ là gì?
- **#312** (`Mid-level`) — Làm thế nào để tạo workspace Terraform mới?
- **#313** (`Mid-level`) — Sự khác biệt giữa data source và resource trong Terraform là gì?
- **#314** (`Mid-level`) — Tại sao phải versioning modules Terraform với Git tags?
- **#315** (`Mid-level`) — Cơ chế nào ngăn các sửa đổi state đồng thời với S3 backend?
- **#316** (`Mid-level`) — Làm thế nào để truy cập tên workspace hiện tại trong cấu hình Terraform?
- **#317** (`Mid-level`) — Trường hợp sử dụng chính của data source terraform_remote_state là gì?
- **#318** (`Mid-level`) — Tại sao phải mã hóa state Terraform khi nghỉ?
- **#319** (`Mid-level`) — Lợi thế của dynamic blocks cho security groups là gì?
- **#320** (`Mid-level`) — Khi nào sử dụng nested modules (modules lồng nhau)?
- **#321** (`Mid-level`) — Làm thế nào để truy xuất danh sách availability zones có sẵn trong một khu vực AWS?
- **#322** (`Mid-level`) — Phương pháp tốt nhất để di chuyển từ state cục bộ sang S3 là gì?
- **#323** (`Mid-level`) — Tại sao provisioners được coi là một anti-pattern trong Terraform?
- **#324** (`Mid-level`) — Sự khác biệt giữa provisioners local-exec và remote-exec là gì?
- **#325** (`Mid-level`) — Làm thế nào để phát hiện drift giữa state Terraform và hạ tầng thực tế?
- **#326** (`Mid-level`) — Hạn chế chính của workspaces trong việc quản lý nhiều môi trường là gì?
- **#327** (`Mid-level`) — Làm thế nào để chia sẻ outputs giữa các modules mà không sử dụng terraform_remote_state?
- **#328** (`Mid-level`) — Chiến lược tốt nhất để quản lý secrets trong các modules Terraform là gì?
- **#329** (`Mid-level`) — Làm thế nào để xử lý drift gây ra bởi AWS Config Rules tự động sửa đổi resources?
- **#330** (`Mid-level`) — Phương pháp tốt nhất để cấu trúc các modules có thể tái sử dụng trong một tổ chức là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #309. Module Terraform là gì?
**Mức độ:** `Mid-level`

Module Terraform là một container có thể tái sử dụng cho resources và logic hạ tầng. Nó cho phép đóng gói một tập hợp các resources liên quan và tái sử dụng chúng trong các dự án hoặc môi trường khác nhau. Modules nhận variables đầu vào và có thể hiển thị outputs để cho phép kết hợp và liên kết giữa các modules.

### #310. Sự khác biệt chính giữa workspace và module là gì?
**Mức độ:** `Mid-level`

Workspaces cho phép quản lý nhiều instance của cùng một mã với các state files riêng biệt, trong khi modules đóng gói mã có thể tái sử dụng. Workspace dùng để cô lập state cho các môi trường khác nhau, trong khi module dùng để tái sử dụng logic hạ tầng. Workspaces chia sẻ cùng mã nhưng state khác nhau, modules chia sẻ mã giữa các dự án.

### #311. Lợi thế chính của việc sử dụng remote backend như S3 thay vì state cục bộ là gì?
**Mức độ:** `Mid-level`

Remote backend cho phép chia sẻ state giữa các thành viên trong nhóm và đảm bảo tính nhất quán của việc triển khai. Với state cục bộ, mỗi nhà phát triển có bản sao riêng, tạo ra xung đột và không nhất quán. Remote backend cũng cung cấp state locking để ngăn các sửa đổi đồng thời và tạo điều kiện cho việc cộng tác bằng cách tập trung nguồn sự thật.

### #312. Làm thế nào để tạo workspace Terraform mới?
**Mức độ:** `Mid-level`

Lệnh terraform workspace new tạo một workspace mới và tự động chuyển sang đó. Mỗi workspace duy trì state file cô lập riêng, cho phép quản lý nhiều môi trường với cùng một mã. Cách tiếp cận này phổ biến để tách dev, staging và production mà không cần sao chép các tệp cấu hình.

### #313. Sự khác biệt giữa data source và resource trong Terraform là gì?
**Mức độ:** `Mid-level`

Data source cho phép truy xuất thông tin về các resources hiện có mà không quản lý chúng, trong khi resource tạo và quản lý vòng đời hoàn chỉnh của một resource. Data sources là chỉ đọc và dùng để tham chiếu các phần tử được tạo bên ngoài Terraform hoặc bởi các modules khác. Chúng hữu ích để truy xuất AMI, VPC hiện có hoặc các cấu hình chung.

### #314. Tại sao phải versioning modules Terraform với Git tags?
**Mức độ:** `Mid-level`

Versioning với Git tags đảm bảo tính ổn định và khả năng tái lập của việc triển khai. Bằng cách tham chiếu phiên bản module cụ thể, các thay đổi không mong muốn trong quá trình cập nhật được tránh và các phiên bản mới có thể được kiểm thử một cách có kiểm soát. Semantic versioning tạo điều kiện thuận lợi cho việc truyền đạt breaking changes và cho phép rollback nhanh trong trường hợp có vấn đề.

### #315. Cơ chế nào ngăn các sửa đổi state đồng thời với S3 backend?
**Mức độ:** `Mid-level`

DynamoDB được sử dụng làm cơ chế state locking với S3 backend. Khi terraform apply được khởi chạy, Terraform giành lock trong DynamoDB trước khi sửa đổi state. Nếu người dùng khác cố gắng sửa đổi đồng thời, Terraform chờ giải phóng lock hoặc thất bại sau timeout. Sự bảo vệ này ngăn hỏng state trong quá trình triển khai song song.

### #316. Làm thế nào để truy cập tên workspace hiện tại trong cấu hình Terraform?
**Mức độ:** `Mid-level`

Variable terraform.workspace chứa tên workspace hiện tại và có thể được sử dụng trong nội suy. Điều này cho phép tạo các cấu hình động dựa trên môi trường, chẳng hạn như đặt tên resources khác nhau cho mỗi workspace hoặc điều chỉnh dung lượng theo môi trường. Cách tiếp cận này tránh việc nhân đôi mã để quản lý nhiều môi trường.

### #317. Trường hợp sử dụng chính của data source terraform_remote_state là gì?
**Mức độ:** `Mid-level`

Data source terraform_remote_state cho phép tham chiếu outputs từ một state Terraform khác. Điều này tạo điều kiện thuận lợi cho việc kết hợp hạ tầng bằng cách cho phép một module tiêu thụ các resources được tạo bởi module khác mà không tạo các phụ thuộc trực tiếp. Ví dụ, một module ứng dụng có thể truy xuất thông tin VPC từ một module mạng thông qua remote state outputs.

### #318. Tại sao phải mã hóa state Terraform khi nghỉ?
**Mức độ:** `Mid-level`

State chứa thông tin nhạy cảm như secrets, mật khẩu và cấu hình hạ tầng hoàn chỉnh. Mã hóa khi nghỉ bảo vệ dữ liệu này trong trường hợp backend lưu trữ bị xâm phạm. Với S3, server-side encryption (SSE-KMS hoặc SSE-S3) đảm bảo state được mã hóa tự động, đáp ứng các yêu cầu tuân thủ và bảo mật.

### #319. Lợi thế của dynamic blocks cho security groups là gì?
**Mức độ:** `Mid-level`

Dynamic blocks cho phép tạo nhiều block ingress hoặc egress từ một danh sách, tránh việc lặp lại mã. Với for_each, có thể lặp qua một tập hợp các quy tắc và tạo động các block tương ứng. Điều này cải thiện khả năng bảo trì khi các quy tắc được lưu trữ trong variables hoặc tệp dữ liệu bên ngoài.

### #320. Khi nào sử dụng nested modules (modules lồng nhau)?
**Mức độ:** `Mid-level`

Nested modules hữu ích để tạo các trừu tượng đa cấp và soạn các kiến trúc phức tạp. Một module cha có thể gọi nhiều modules con để dàn dựng các thành phần phụ thuộc lẫn nhau. Ví dụ, một module ứng dụng có thể gọi các modules network, compute và database để triển khai một stack hoàn chỉnh trong khi giữ cho mỗi thành phần dạng module và có thể kiểm thử.

### #321. Làm thế nào để truy xuất danh sách availability zones có sẵn trong một khu vực AWS?
**Mức độ:** `Mid-level`

Data source aws_availability_zones cho phép truy xuất động availability zones cho một khu vực. Điều này tránh việc hard-code các zone và làm cho mã có thể chuyển đổi giữa các khu vực. Có thể lọc theo trạng thái (available) và sử dụng kết quả để phân phối resources trên các AZ, cải thiện khả năng phục hồi của hạ tầng.

### #322. Phương pháp tốt nhất để di chuyển từ state cục bộ sang S3 là gì?
**Mức độ:** `Mid-level`

Việc di chuyển được thực hiện bằng cách cấu hình backend S3 trong mã, sau đó chạy terraform init với tùy chọn -migrate-state. Terraform phát hiện thay đổi backend và đề nghị sao chép state hiện có sang S3. Khuyến nghị versioning bucket S3 và cấu hình state locking với DynamoDB trước khi di chuyển để đảm bảo bảo mật dữ liệu.

### #323. Tại sao provisioners được coi là một anti-pattern trong Terraform?
**Mức độ:** `Mid-level`

Provisioners phá vỡ mô hình khai báo của Terraform và tạo ra các phụ thuộc mệnh lệnh khó bảo trì. Chúng không thể được xem trước với terraform plan, làm phức tạp rollback và đưa ra điểm thất bại. Các giải pháp thay thế như cloud-init, user_data, Configuration Management (Ansible, Chef) hoặc các công cụ chuyên dụng được ưu tiên vì chúng vẫn ở trong một mô hình khai báo và có thể kiểm thử.

### #324. Sự khác biệt giữa provisioners local-exec và remote-exec là gì?
**Mức độ:** `Mid-level`

Local-exec thực thi các lệnh trên máy nơi Terraform chạy, trong khi remote-exec thực thi chúng trên resource được tạo qua SSH hoặc WinRM. Local-exec hữu ích cho các hành động cục bộ như gọi API hoặc tạo chứng chỉ. Remote-exec dùng để cấu hình các instance sau khi tạo, nhưng cloud-init hoặc user_data thường được ưu tiên hơn để tránh provisioners.

### #325. Làm thế nào để phát hiện drift giữa state Terraform và hạ tầng thực tế?
**Mức độ:** `Mid-level`

Lệnh terraform plan -refresh-only phát hiện sự khác biệt giữa state và hạ tầng thực tế mà không đề xuất sửa đổi. Cách tiếp cận này thay thế terraform refresh hiện đã deprecated. Drift có thể do thay đổi thủ công qua console, các script bên ngoài hoặc các policy tự động. Sau khi phát hiện, có thể sửa thông qua terraform apply hoặc nhập các thay đổi.

### #326. Hạn chế chính của workspaces trong việc quản lý nhiều môi trường là gì?
**Mức độ:** `Mid-level`

Workspaces chia sẻ cùng mã và backend, điều này hạn chế tính linh hoạt cho các môi trường có cấu hình rất khác nhau. Chúng không cho phép có backend khác nhau cho mỗi môi trường hoặc quyền IAM chi tiết. Đối với các môi trường quan trọng như production, các state files hoàn toàn riêng biệt với backend chuyên dụng và kiểm soát truy cập riêng biệt thường được ưu tiên hơn.

### #327. Làm thế nào để chia sẻ outputs giữa các modules mà không sử dụng terraform_remote_state?
**Mức độ:** `Mid-level`

Outputs từ module cha có thể được truyền dưới dạng variables cho các modules khác trong cùng một root. Cách tiếp cận này giữ mọi thứ trong một state duy nhất và đơn giản hóa việc quản lý phụ thuộc. Một người tham chiếu module.network.vpc_id và truyền nó như một variable cho module ứng dụng. Phương pháp này hoạt động tốt cho kiến trúc mono-repo nơi tất cả modules được triển khai cùng nhau.

### #328. Chiến lược tốt nhất để quản lý secrets trong các modules Terraform là gì?
**Mức độ:** `Mid-level`

Sử dụng các dịch vụ quản lý secret như AWS Secrets Manager, HashiCorp Vault hoặc Azure Key Vault và truy xuất chúng qua data sources. Secrets không bao giờ nên hard-code trong variables hoặc tệp tfvars. Data sources cho phép tham chiếu secrets tại runtime mà không lưu trữ chúng dưới dạng văn bản thuần trong state, mặc dù state có thể vẫn chứa chúng sau khi sử dụng.

### #329. Làm thế nào để xử lý drift gây ra bởi AWS Config Rules tự động sửa đổi resources?
**Mức độ:** `Mid-level`

Cách tiếp cận tốt nhất là điều chỉnh các cấu hình Terraform với Config Rules để tránh các sửa đổi tự động. Nếu Rules áp đặt các tiêu chuẩn tổ chức, việc điều chỉnh mã Terraform để tôn trọng các tiêu chuẩn này ngăn chặn drift lặp lại. Ngoài ra, vô hiệu hóa Rules auto-remediation cho resources do Terraform quản lý hoặc sử dụng tags để loại trừ các resources này khỏi Rules tự động.

### #330. Phương pháp tốt nhất để cấu trúc các modules có thể tái sử dụng trong một tổ chức là gì?
**Mức độ:** `Mid-level`

Tạo một registry riêng cho modules với semantic versioning và tài liệu chuẩn hóa. Modules phải tuân theo nguyên tắc trách nhiệm đơn lẻ, hiển thị các interface rõ ràng qua variables và outputs, và bao gồm các ví dụ sử dụng. Một registry tạo điều kiện thuận lợi cho việc khám phá, versioning và quản trị. Terraform Cloud, GitHub releases hoặc Artifactory có thể đóng vai trò là registry tùy theo nhu cầu tổ chức.
