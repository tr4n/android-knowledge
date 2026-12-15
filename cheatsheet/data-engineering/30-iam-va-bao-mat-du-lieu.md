# 30. IAM và Bảo mật Dữ liệu

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#591** (`Senior`) — Nguyên tắc cơ bản nào cần áp dụng khi gán quyền IAM trong GCP?
- **#592** (`Senior`) — Sự khác biệt giữa service account và tài khoản người dùng trong GCP là gì?
- **#593** (`Senior`) — Hệ thống phân cấp vai trò IAM trong GCP, từ ít quyền nhất đến nhiều quyền nhất, là gì?
- **#594** (`Senior`) — Tại sao nên tránh sử dụng khóa JSON service account trong môi trường sản xuất GCP?
- **#595** (`Senior`) — Sự khác biệt giữa mã hóa at rest và mã hóa in transit là gì?
- **#596** (`Senior`) — Data masking là gì và khi nào nên sử dụng nó trong bối cảnh Data Engineering?
- **#597** (`Senior`) — Dịch vụ GCP nào cho phép tập trung và phân tích audit log để phát hiện các hoạt động đáng ngờ?
- **#598** (`Senior`) — VPC Service Controls là gì và nó giải quyết vấn đề gì?
- **#599** (`Senior`) — Theo GDPR, quyền được xóa (quyền được lãng quên) có ý nghĩa gì đối với một pipeline dữ liệu?
- **#600** (`Senior`) — Vai trò IAM tùy chỉnh là gì và khi nào nên sử dụng nó thay vì vai trò định nghĩa trước?
- **#601** (`Senior`) — Làm thế nào để bảo mật các secret (mật khẩu, khóa API) được sử dụng bởi pipeline Airflow trên GCP?
- **#602** (`Senior`) — Sự khác biệt giữa CMEK (Customer-Managed Encryption Keys) và CSEK (Customer-Supplied Encryption Keys) là gì?
- **#603** (`Senior`) — Chính sách lưu giữ dữ liệu là gì và tại sao nó quan trọng trong Data Engineering?
- **#604** (`Senior`) — Làm thế nào để triển khai sự phân tách môi trường (dev/staging/prod) từ góc độ bảo mật IAM?
- **#605** (`Senior`) — Loại audit log GCP nào ghi lại quyền truy cập đọc dữ liệu trong BigQuery hoặc Cloud Storage?
- **#606** (`Senior`) — Impersonation service account là gì và khi nào nên sử dụng?
- **#607** (`Senior`) — Làm thế nào để bảo vệ một dataset BigQuery chứa dữ liệu nhạy cảm khỏi truy cập trái phép ở cấp độ hàng?
- **#608** (`Senior`) — Sự khác biệt giữa pseudonymization (giả danh hóa) và anonymization (ẩn danh hóa) dữ liệu là gì?
- **#609** (`Senior`) — Dịch vụ GCP nào cho phép tự động phát hiện và phân loại dữ liệu nhạy cảm (PII) trong các dataset?
- **#610** (`Senior`) — Làm thế nào để cấu hình truy cập cầu nối an toàn cho phép một đối tác bên ngoài truy cập dữ liệu BigQuery cụ thể?

---

## Câu hỏi & Câu trả lời nhanh

### #591. Nguyên tắc cơ bản nào cần áp dụng khi gán quyền IAM trong GCP?
**Mức độ:** `Senior`

Nguyên tắc đặc quyền tối thiểu (least privilege) có nghĩa là chỉ cấp các quyền thực sự cần thiết để hoàn thành một nhiệm vụ. Trong Data Engineering, điều này có nghĩa là pipeline chỉ nên có quyền truy cập vào các bucket, dataset và table mà nó thực sự cần. Nguyên tắc này giảm bề mặt tấn công và hạn chế thiệt hại tiềm tàng nếu một service account bị xâm phạm.

### #592. Sự khác biệt giữa service account và tài khoản người dùng trong GCP là gì?
**Mức độ:** `Senior`

Service account là một danh tính được thiết kế cho ứng dụng và dịch vụ, trong khi tài khoản người dùng đại diện cho một người. Service account xác thực bằng khóa JSON hoặc Workload Identity, không có mật khẩu và được thiết kế cho tự động hóa. Trong Data Engineering, mỗi pipeline nên có service account riêng với quyền cụ thể.

### #593. Hệ thống phân cấp vai trò IAM trong GCP, từ ít quyền nhất đến nhiều quyền nhất, là gì?
**Mức độ:** `Senior`

Hệ thống phân cấp vai trò IAM đi từ Viewer (chỉ đọc) đến Editor (đọc/ghi không quản lý IAM) đến Owner (kiểm soát đầy đủ bao gồm IAM và thanh toán). Đối với pipeline dữ liệu, nên sử dụng các vai trò định nghĩa trước có độ chi tiết cao như BigQuery Data Viewer hoặc Storage Object Creator thay vì các vai trò nguyên thủy quá rộng này.

### #594. Tại sao nên tránh sử dụng khóa JSON service account trong môi trường sản xuất GCP?
**Mức độ:** `Senior`

Khóa JSON là một rủi ro bảo mật lớn vì chúng có thể bị rò rỉ (commit Git, log, chia sẻ), không tự động hết hạn và khó theo dõi. Workload Identity cho phép các workload GKE hoặc Cloud Run xác thực mà không cần khóa, sử dụng danh tính của pod. Đối với pipeline Airflow trên GKE, Workload Identity loại bỏ nhu cầu quản lý secret.

### #595. Sự khác biệt giữa mã hóa at rest và mã hóa in transit là gì?
**Mức độ:** `Senior`

Mã hóa at rest bảo vệ dữ liệu lưu trữ trên đĩa (GCS bucket, BigQuery table, đĩa), trong khi mã hóa in transit bảo vệ dữ liệu trong quá trình truyền mạng (HTTPS, TLS). GCP tự động mã hóa dữ liệu at rest bằng khóa do Google quản lý, nhưng có thể sử dụng Customer-Managed Encryption Keys (CMEK) để kiểm soát nhiều hơn.

### #596. Data masking là gì và khi nào nên sử dụng nó trong bối cảnh Data Engineering?
**Mức độ:** `Senior`

Data masking thay thế dữ liệu nhạy cảm (PII) bằng các giá trị giả mạo trong khi vẫn duy trì định dạng và các thuộc tính thống kê. Trong Data Engineering, nó được sử dụng để tạo môi trường dev/test với dữ liệu thực tế nhưng không nhạy cảm, hoặc để chia sẻ dataset với các nhóm không cần truy cập vào giá trị thực. BigQuery hỗ trợ dynamic data masking thông qua policies.

### #597. Dịch vụ GCP nào cho phép tập trung và phân tích audit log để phát hiện các hoạt động đáng ngờ?
**Mức độ:** `Senior`

Cloud Logging (trước đây là Stackdriver Logging) tập trung tất cả các audit log GCP, bao gồm Admin Activity (hành động IAM, tạo tài nguyên), Data Access (đọc/ghi dữ liệu) và System Events. Các log này có thể được xuất sang BigQuery để phân tích, hoặc sang SIEM để phát hiện bất thường. Log Admin Activity được bật theo mặc định và không thể tắt.

### #598. VPC Service Controls là gì và nó giải quyết vấn đề gì?
**Mức độ:** `Senior`

VPC Service Controls tạo ra một vành đai bảo mật xung quanh các tài nguyên GCP để ngăn chặn việc lọc dữ liệu ra ngoài. Ngay cả với quyền IAM chính xác, dữ liệu không thể rời khỏi vành đai đã xác định. Điều này bảo vệ chống lại các cuộc tấn công mà kẻ tấn công có quyền truy cập bị xâm phạm sẽ cố gắng sao chép dữ liệu sang dự án GCP của họ. Cần thiết cho dữ liệu nhạy cảm trong Data Engineering.

### #599. Theo GDPR, quyền được xóa (quyền được lãng quên) có ý nghĩa gì đối với một pipeline dữ liệu?
**Mức độ:** `Senior`

Quyền được xóa yêu cầu khả năng xóa tất cả dữ liệu của người dùng theo yêu cầu, trên tất cả các hệ thống (data lake, warehouse, bản sao lưu, bộ nhớ đệm). Trong Data Engineering, điều này có nghĩa là duy trì data lineage, xác định vị trí lưu trữ của từng PII và triển khai cơ chế xóa theo chuỗi. Pipeline phải được thiết kế để hỗ trợ các thao tác xóa này mà không phá vỡ các tập hợp đã ẩn danh.

### #600. Vai trò IAM tùy chỉnh là gì và khi nào nên sử dụng nó thay vì vai trò định nghĩa trước?
**Mức độ:** `Senior`

Vai trò tùy chỉnh cho phép xác định một tập hợp quyền chính xác, không giống như các vai trò định nghĩa trước có thể quá rộng hoặc không đủ. Trong Data Engineering, vai trò tùy chỉnh hữu ích khi pipeline cần kết hợp các quyền cụ thể (ví dụ: đọc bucket + ghi vào BigQuery + xuất bản lên Pub/Sub) mà không cấp các quyền thừa. Lưu ý: các quyền mới phải được thêm thủ công.

### #601. Làm thế nào để bảo mật các secret (mật khẩu, khóa API) được sử dụng bởi pipeline Airflow trên GCP?
**Mức độ:** `Senior`

Secret Manager là dịch vụ GCP được khuyến nghị để lưu trữ và quản lý secret. Các secret được phiên bản hóa, tự động mã hóa và quyền truy cập được kiểm soát qua IAM. Airflow có thể truy cập secret thông qua backend Secret Manager hoặc bằng cách lấy chúng theo lập trình. Tránh lưu trữ secret trong biến môi trường, trong mã hoặc trong các kết nối Airflow không được mã hóa.

### #602. Sự khác biệt giữa CMEK (Customer-Managed Encryption Keys) và CSEK (Customer-Supplied Encryption Keys) là gì?
**Mức độ:** `Senior`

CMEK sử dụng các khóa được lưu trữ trong Cloud KMS, do khách hàng quản lý nhưng được GCP lưu trữ. Khách hàng kiểm soát việc xoay vòng, vô hiệu hóa và hủy. CSEK yêu cầu khách hàng cung cấp khóa với mỗi yêu cầu, GCP không bao giờ lưu trữ nó. CSEK cung cấp nhiều kiểm soát hơn nhưng phức tạp hóa các thao tác. Đối với BigQuery và hầu hết các dịch vụ dữ liệu, CMEK được khuyến nghị vì CSEK không được hỗ trợ ở mọi nơi.

### #603. Chính sách lưu giữ dữ liệu là gì và tại sao nó quan trọng trong Data Engineering?
**Mức độ:** `Senior`

Chính sách lưu giữ xác định dữ liệu được giữ lại bao lâu trước khi xóa tự động. Nó đáp ứng các yêu cầu pháp lý (GDPR: tối thiểu hóa dữ liệu), giảm chi phí lưu trữ và hạn chế mức độ phơi nhiễm trong trường hợp breach. Trong Data Engineering, nó được triển khai thông qua bucket lifecycle policies trên GCS, table expiration trên BigQuery hoặc các script purge định kỳ trong Airflow.

### #604. Làm thế nào để triển khai sự phân tách môi trường (dev/staging/prod) từ góc độ bảo mật IAM?
**Mức độ:** `Senior`

Phương pháp tốt nhất là sử dụng các dự án GCP riêng cho mỗi môi trường. Mỗi dự án có service account, quyền IAM và tài nguyên cô lập riêng. Các nhà phát triển có quyền truy cập rộng rãi trong dev, hạn chế trong staging và rất giới hạn (hoặc không có) trong prod. Pipeline CI/CD sử dụng các service account khác nhau cho mỗi môi trường. Sự cô lập này ngăn các cấu hình sai trong dev ảnh hưởng đến prod.

### #605. Loại audit log GCP nào ghi lại quyền truy cập đọc dữ liệu trong BigQuery hoặc Cloud Storage?
**Mức độ:** `Senior`

Data Access logs ghi lại các thao tác đọc và ghi dữ liệu người dùng (truy vấn BigQuery, truy cập đối tượng GCS). Khác với Admin Activity logs (được bật theo mặc định), Data Access logs phải được bật một cách rõ ràng vì chúng có thể tạo ra khối lượng lớn và chi phí liên quan. Chúng rất cần thiết cho việc tuân thủ và điều tra sự cố bảo mật.

### #606. Impersonation service account là gì và khi nào nên sử dụng?
**Mức độ:** `Senior`

Impersonation cho phép một principal (người dùng hoặc service account) tạm thời hoạt động như một service account khác mà không cần có khóa của nó. Điều này yêu cầu vai trò Service Account Token Creator trên service account đích. Hữu ích cho các nhà phát triển kiểm thử pipeline cục bộ với cùng quyền như production, hoặc cho các workflow cross-project. An toàn hơn việc phân phối khóa JSON.

### #607. Làm thế nào để bảo vệ một dataset BigQuery chứa dữ liệu nhạy cảm khỏi truy cập trái phép ở cấp độ hàng?
**Mức độ:** `Senior`

Row-Level Security (RLS) trong BigQuery lọc các hàng hiển thị dựa trên danh tính của người dùng thực thi truy vấn. Một policy RLS xác định hàng nào có thể truy cập dựa trên các điều kiện (ví dụ: region = 'EU' cho người dùng EU). Điều này cho phép nhiều nhóm chia sẻ cùng một table mà chỉ thấy dữ liệu được phép. Thay thế cho các view đã lọc vốn nhân đôi logic.

### #608. Sự khác biệt giữa pseudonymization (giả danh hóa) và anonymization (ẩn danh hóa) dữ liệu là gì?
**Mức độ:** `Senior`

Pseudonymization thay thế các định danh trực tiếp bằng bút danh (token, hash) nhưng vẫn có thể đảo ngược bằng bảng ánh xạ. Dữ liệu vẫn là dữ liệu cá nhân theo GDPR. Anonymization là không thể đảo ngược và loại bỏ mọi khả năng tái nhận dạng. Dữ liệu được ẩn danh nằm ngoài phạm vi GDPR. Trong Data Engineering, pseudonymization thường đủ cho analytics nội bộ.

### #609. Dịch vụ GCP nào cho phép tự động phát hiện và phân loại dữ liệu nhạy cảm (PII) trong các dataset?
**Mức độ:** `Senior`

Cloud Data Loss Prevention (DLP) API quét dữ liệu để phát hiện hơn 150 loại PII (số thẻ, email, SSN, v.v.). Nó có thể phân loại, che giấu, token hóa hoặc xóa dữ liệu nhạy cảm. Tích hợp với BigQuery, Cloud Storage và Dataflow. Cần thiết để khám phá PII trong data lake cũ hoặc xác thực rằng các pipeline tuân thủ quy tắc masking.

### #610. Làm thế nào để cấu hình truy cập cầu nối an toàn cho phép một đối tác bên ngoài truy cập dữ liệu BigQuery cụ thể?
**Mức độ:** `Senior`

Cách tiếp cận tốt nhất kết hợp nhiều cơ chế: tạo một dataset chuyên dụng chỉ với các table cần thiết, sử dụng Authorized Views để hiển thị dữ liệu đã lọc, cấu hình VPC Service Controls để hạn chế việc rò rỉ dữ liệu, và cấp quyền IAM chi tiết cho service account của đối tác. Authorized Views cho phép chia sẻ dữ liệu phái sinh mà không để lộ các table nguồn.
