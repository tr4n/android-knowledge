# 18. Kiến thức cơ bản về Azure

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#377** (`Mid-level`) — Azure Virtual Machine (VM) là gì?
- **#378** (`Mid-level`) — Sự khác biệt giữa Availability Set và Availability Zone trong Azure là gì?
- **#379** (`Mid-level`) — Nên sử dụng loại storage Azure nào để lưu trữ các tệp không có cấu trúc như hình ảnh hoặc video có thể truy cập qua HTTP?
- **#380** (`Mid-level`) — Sự khác biệt giữa các tier lưu trữ Hot, Cool và Archive trong Azure Blob Storage là gì?
- **#381** (`Mid-level`) — Network Security Group (NSG) trong Azure là gì?
- **#382** (`Mid-level`) — Sự khác biệt giữa Azure Virtual Network Peering và VPN Gateway là gì?
- **#383** (`Mid-level`) — App Service Plan trong Azure là gì?
- **#384** (`Mid-level`) — Chức năng của Deployment Slots trong Azure App Service là gì?
- **#385** (`Mid-level`) — Azure Functions là gì và khi nào sử dụng?
- **#386** (`Mid-level`) — Sự khác biệt giữa Consumption Plan và Premium Plan cho Azure Functions là gì?
- **#387** (`Mid-level`) — Các loại trigger chính có sẵn trong Azure Functions là gì?
- **#388** (`Mid-level`) — Làm thế nào để scale ngang một ứng dụng Azure App Service?
- **#389** (`Mid-level`) — Azure Active Directory (Azure AD) là gì?
- **#390** (`Mid-level`) — Sự khác biệt giữa Azure AD B2C và Azure AD B2B là gì?
- **#391** (`Mid-level`) — Conditional Access trong Azure AD là gì?
- **#392** (`Mid-level`) — Managed Identity trong Azure là gì?
- **#393** (`Mid-level`) — Sự khác biệt giữa System-assigned và User-assigned Managed Identity là gì?
- **#394** (`Mid-level`) — Khi nào nên sử dụng Managed Identity thay vì service principal với secret trong Azure?
- **#395** (`Mid-level`) — Làm thế nào một ứng dụng Azure App Service có thể truy cập Azure Key Vault một cách an toàn?
- **#396** (`Mid-level`) — Thực hành tốt nhất để expose REST API từ Azure Functions là gì?
- **#397** (`Mid-level`) — Làm thế nào để triển khai một kiến trúc có tính sẵn sàng cao cho ứng dụng web trong Azure?
- **#398** (`Mid-level`) — Nên sử dụng dịch vụ Azure nào để lưu trữ log ứng dụng tập trung và thực hiện các tìm kiếm phức tạp?

---

## Câu hỏi & Câu trả lời nhanh

### #377. Azure Virtual Machine (VM) là gì?
**Mức độ:** `Mid-level`

Azure VM là một tài nguyên điện toán có thể mở rộng theo nhu cầu, hoạt động như một máy chủ ảo hóa trong Azure cloud. Nó cho phép triển khai hệ điều hành Windows hoặc Linux với toàn quyền kiểm soát cấu hình. Sử dụng VM cho workload cần kiểm soát toàn bộ OS hoặc để di chuyển ứng dụng on-premise qua lift-and-shift.

### #378. Sự khác biệt giữa Availability Set và Availability Zone trong Azure là gì?
**Mức độ:** `Mid-level`

Availability Set bảo vệ khỏi sự cố cấp rack bằng cách phân phối VM trên nhiều fault domain và update domain trong cùng một datacenter. Availability Zone bảo vệ khỏi sự cố cấp datacenter bằng cách phân phối tài nguyên trên các datacenter được tách biệt vật lý trong một region. Availability Zone cung cấp SLA 99,99% so với 99,95% của Availability Set và bảo vệ khỏi các sự cố nghiêm trọng hơn.

### #379. Nên sử dụng loại storage Azure nào để lưu trữ các tệp không có cấu trúc như hình ảnh hoặc video có thể truy cập qua HTTP?
**Mức độ:** `Mid-level`

Azure Blob Storage được thiết kế để lưu trữ dữ liệu không có cấu trúc (hình ảnh, video, tài liệu) có thể truy cập qua HTTP/HTTPS. Nó cung cấp ba tier lưu trữ (Hot, Cool, Archive) để tối ưu chi phí dựa trên tần suất truy cập. Sử dụng Blob Storage cho nội dung tĩnh của website, sao lưu và lưu trữ media. Azure Files dành cho chia sẻ tệp SMB, Table Storage cho dữ liệu NoSQL có cấu trúc và Queue Storage cho messaging.

### #380. Sự khác biệt giữa các tier lưu trữ Hot, Cool và Archive trong Azure Blob Storage là gì?
**Mức độ:** `Mid-level`

Tier Hot được tối ưu cho dữ liệu truy cập thường xuyên với chi phí lưu trữ cao nhưng chi phí truy cập thấp. Tier Cool dành cho dữ liệu ít truy cập (tối thiểu 30 ngày lưu trữ) với chi phí lưu trữ giảm nhưng chi phí truy cập cao hơn. Tier Archive dành cho dữ liệu hiếm khi truy cập (tối thiểu 180 ngày lưu trữ) với chi phí lưu trữ thấp nhất nhưng chi phí truy cập cao và độ trễ truy xuất vài giờ. Chọn tier dựa trên tần suất truy cập để tối ưu chi phí.

### #381. Network Security Group (NSG) trong Azure là gì?
**Mức độ:** `Mid-level`

NSG là một firewall ảo chứa các quy tắc bảo mật để lọc lưu lượng mạng đến và đi từ các tài nguyên Azure trong một Virtual Network. Nó hoạt động ở lớp mạng (Layer 4) bằng cách lọc theo IP nguồn/đích, port và giao thức. Sử dụng NSG để bảo mật subnet và giao diện mạng VM bằng cách áp dụng nguyên tắc đặc quyền tối thiểu (deny-by-default, allow tường minh).

### #382. Sự khác biệt giữa Azure Virtual Network Peering và VPN Gateway là gì?
**Mức độ:** `Mid-level`

Virtual Network Peering kết nối hai VNet thông qua backbone Azure với độ trễ thấp, băng thông cao và không mã hóa (lưu lượng riêng tư). VPN Gateway kết nối VNet hoặc mạng on-premise qua Internet với mã hóa IPsec nhưng độ trễ cao hơn và băng thông hạn chế (lên đến 10 Gbps). Sử dụng Peering để kết nối các VNet Azure trong cùng region hoặc giữa các region (Global Peering), và VPN Gateway cho các kết nối hybrid bảo mật.

### #383. App Service Plan trong Azure là gì?
**Mức độ:** `Mid-level`

App Service Plan định nghĩa các tài nguyên điện toán (CPU, RAM) và tính năng có sẵn để host một hoặc nhiều ứng dụng App Service. Nó xác định region, số lượng instance, kích thước VM và pricing tier (Free, Shared, Basic, Standard, Premium). Nhiều ứng dụng có thể chia sẻ cùng một plan để tối ưu chi phí. Chọn tier dựa trên nhu cầu scaling, production slot và các tính năng nâng cao.

### #384. Chức năng của Deployment Slots trong Azure App Service là gì?
**Mức độ:** `Mid-level`

Deployment Slots cho phép triển khai các phiên bản khác nhau của ứng dụng trong các môi trường biệt lập (staging, pre-production) trong cùng một App Service. Chúng cung cấp khả năng kiểm thử các phiên bản mới trước khi swap với production mà không có downtime. Việc swap diễn ra tức thì vì nó trao đổi cấu hình chứ không phải tệp. Sử dụng slot cho blue-green deployment, canary testing và rollback nhanh. Có sẵn từ tier Standard trở lên.

### #385. Azure Functions là gì và khi nào sử dụng?
**Mức độ:** `Mid-level`

Azure Functions là một dịch vụ serverless cho phép thực thi mã theo sự kiện (HTTP, timer, queue, blob) mà không cần quản lý cơ sở hạ tầng. Nó cung cấp mô hình tính phí trả theo sử dụng (Consumption Plan) khi bạn chỉ trả tiền cho thời gian thực thi. Sử dụng Functions cho xử lý nhẹ theo sự kiện, webhook, microservices, tác vụ định kỳ và tích hợp API. Đối với workload chạy dài hoặc cần toàn quyền kiểm soát, hãy chọn App Service hoặc VM.

### #386. Sự khác biệt giữa Consumption Plan và Premium Plan cho Azure Functions là gì?
**Mức độ:** `Mid-level`

Consumption Plan cung cấp scaling tự động với tính phí pay-per-use (số lần thực thi và thời gian) nhưng có cold start có thể lên đến vài giây và thời gian thực thi giới hạn ở 10 phút. Premium Plan loại bỏ cold start với các instance được warm trước, hỗ trợ thời gian thực thi không giới hạn, cung cấp nhiều CPU/RAM hơn và cho phép kết nối VNet. Sử dụng Consumption cho các workload thưa thớt chi phí thấp, Premium cho các workload quan trọng cần hiệu suất có thể dự đoán.

### #387. Các loại trigger chính có sẵn trong Azure Functions là gì?
**Mức độ:** `Mid-level`

Các trigger chính bao gồm HTTP (yêu cầu REST API), Timer (tác vụ CRON định kỳ), Blob Storage (tệp được thêm/sửa đổi), Queue Storage (tin nhắn), Event Grid (sự kiện Azure), Cosmos DB (change feed), Service Bus (messaging). Một trigger định nghĩa cách một function được gọi. Sử dụng HTTP cho API, Timer cho công việc định kỳ, Queue cho xử lý không đồng bộ, Blob cho ETL tệp và Event Grid cho kiến trúc theo sự kiện.

### #388. Làm thế nào để scale ngang một ứng dụng Azure App Service?
**Mức độ:** `Mid-level`

Scaling ngang (scale-out) trong App Service bao gồm việc tăng số lượng instance để phân phối tải. Có thể được cấu hình thủ công hoặc tự động qua các quy tắc autoscaling dựa trên các chỉ số (CPU, RAM, yêu cầu HTTP, độ dài queue). Autoscaling có sẵn từ tier Standard trở lên. Xác định các quy tắc scale-out và scale-in với ngưỡng phù hợp để tối ưu hiệu suất và chi phí. Load balancer Azure tự động phân phối lưu lượng giữa các instance.

### #389. Azure Active Directory (Azure AD) là gì?
**Mức độ:** `Mid-level`

Azure AD là một dịch vụ danh tính và truy cập đám mây (IDaaS) cho phép xác thực và ủy quyền người dùng cho các ứng dụng cloud và on-premise. Nó hỗ trợ SSO (Single Sign-On), MFA (Multi-Factor Authentication), Conditional Access và tích hợp với hàng ngàn ứng dụng SaaS. Không nên nhầm lẫn với Active Directory truyền thống là một dịch vụ on-premise dựa trên LDAP/Kerberos. Sử dụng Azure AD để bảo mật truy cập đến các ứng dụng hiện đại với các giao thức OAuth 2.0 và OpenID Connect.

### #390. Sự khác biệt giữa Azure AD B2C và Azure AD B2B là gì?
**Mức độ:** `Mid-level`

Azure AD B2C (Business-to-Consumer) cho phép người dùng bên ngoài (người tiêu dùng) đăng ký và đăng nhập vào các ứng dụng của bạn với danh tính mạng xã hội (Google, Facebook) hoặc tài khoản cục bộ. Azure AD B2B (Business-to-Business) cho phép mời người dùng bên ngoài (đối tác, nhà cung cấp) truy cập tài nguyên nội bộ của bạn bằng danh tính doanh nghiệp của họ. Sử dụng B2C cho các ứng dụng công khai hướng đến người tiêu dùng, B2B cho hợp tác liên doanh nghiệp an toàn.

### #391. Conditional Access trong Azure AD là gì?
**Mức độ:** `Mid-level`

Conditional Access cho phép xác định các chính sách truy cập dựa trên các điều kiện (người dùng, nhóm, vị trí, thiết bị, rủi ro, ứng dụng) để cho phép hoặc chặn truy cập và áp dụng các kiểm soát như MFA. Ví dụ, yêu cầu MFA cho các đăng nhập bên ngoài mạng doanh nghiệp hoặc chặn truy cập từ các quốc gia rủi ro. Sử dụng Conditional Access để triển khai Zero Trust bằng cách xác minh từng truy cập dựa trên bối cảnh. Có sẵn với Azure AD Premium P1.

### #392. Managed Identity trong Azure là gì?
**Mức độ:** `Mid-level`

Managed Identity cho phép các dịch vụ Azure tự động xác thực với các dịch vụ Azure khác (Key Vault, Storage, SQL) mà không cần quản lý bí mật thủ công. Azure tự động quản lý vòng đời thông tin xác thực. Có hai loại: System-assigned (vòng đời gắn với tài nguyên) và User-assigned (vòng đời độc lập, có thể tái sử dụng). Sử dụng Managed Identity để loại bỏ các secret hardcoded và đơn giản hóa bảo mật trong các ứng dụng cloud-native.

### #393. Sự khác biệt giữa System-assigned và User-assigned Managed Identity là gì?
**Mức độ:** `Mid-level`

System-assigned Managed Identity có vòng đời gắn với tài nguyên Azure (VM, App Service, Function): nó được tự động tạo và xóa cùng với tài nguyên, sử dụng được bởi một tài nguyên duy nhất. User-assigned Managed Identity có vòng đời độc lập, có thể được tạo riêng và chia sẻ giữa nhiều tài nguyên và tồn tại sau khi xóa tài nguyên. Sử dụng System-assigned cho các trường hợp đơn tài nguyên đơn giản, User-assigned cho các kiến trúc đa tài nguyên chia sẻ cùng các quyền.

### #394. Khi nào nên sử dụng Managed Identity thay vì service principal với secret trong Azure?
**Mức độ:** `Mid-level`

Sử dụng Managed Identity cho các ứng dụng triển khai trên Azure (App Service, Functions, VMs, AKS) vì Azure tự động quản lý thông tin xác thực mà không cần lưu trữ chúng trong Key Vault hoặc biến môi trường. Service principal với secret là cần thiết cho các ứng dụng on-premise hoặc bên ngoài Azure không hỗ trợ Managed Identity. Managed Identity loại bỏ rủi ro rò rỉ secret, đơn giản hóa việc xoay vòng tự động và tuân theo nguyên tắc đặc quyền tối thiểu.

### #395. Làm thế nào một ứng dụng Azure App Service có thể truy cập Azure Key Vault một cách an toàn?
**Mức độ:** `Mid-level`

Bật System-assigned Managed Identity trên App Service, sau đó gán quyền truy cập (Get Secret, Get Certificate) cho danh tính này trong Access Policies hoặc RBAC của Key Vault. Sau đó ứng dụng có thể truy xuất secret thông qua Azure SDK mà không cần quản lý thông tin xác thực. Cách tiếp cận này loại bỏ nhu cầu lưu trữ connection string hoặc API key trong mã hoặc cấu hình. Cũng sử dụng Key Vault references trong App Settings để tự động chèn secret dưới dạng biến môi trường.

### #396. Thực hành tốt nhất để expose REST API từ Azure Functions là gì?
**Mức độ:** `Mid-level`

Sử dụng HTTP trigger với route tùy chỉnh và API Management (APIM) làm gateway trước Functions để thêm throttling, xác thực, caching, giám sát và versioning. APIM cho phép bảo mật API với OAuth 2.0/Azure AD, áp dụng quota, biến đổi request/response và cung cấp developer portal. Đối với các API nội bộ đơn giản, Functions Proxies có thể đủ. Sử dụng Durable Functions cho các workflow stateful phức tạp.

### #397. Làm thế nào để triển khai một kiến trúc có tính sẵn sàng cao cho ứng dụng web trong Azure?
**Mức độ:** `Mid-level`

Triển khai ứng dụng trên nhiều Availability Zone hoặc region Azure với App Service hoặc VM. Sử dụng Azure Traffic Manager hoặc Azure Front Door để phân phối lưu lượng theo địa lý với health check và failover tự động. Cấu hình autoscaling để xử lý các đỉnh tải. Sao chép dữ liệu với Azure SQL geo-replication hoặc Cosmos DB multi-region. Sử dụng Azure CDN cho nội dung tĩnh. Định nghĩa SLA rõ ràng và giám sát với Application Insights. Kiến trúc này cung cấp tính khả dụng 99,99%.

### #398. Nên sử dụng dịch vụ Azure nào để lưu trữ log ứng dụng tập trung và thực hiện các tìm kiếm phức tạp?
**Mức độ:** `Mid-level`

Sử dụng Azure Log Analytics (Azure Monitor Logs) để tập trung log với ingestion từ App Service, Functions, VM thông qua agent. Nó cung cấp ngôn ngữ truy vấn KQL (Kusto Query Language) cho các tìm kiếm và tổng hợp phức tạp. Tích hợp với Application Insights để telemetry ứng dụng đầy đủ và dashboard Grafana. Để lưu trữ dài hạn rẻ hơn, lưu trữ trong Blob Storage. Cấu hình cảnh báo dựa trên truy vấn KQL để phát hiện bất thường và sự cố.
