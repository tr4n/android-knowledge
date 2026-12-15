# 17. Kiến thức cơ bản AWS

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 0 | Mid-level: 26 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#351** (`Mid-level`) — EC2 instance trong AWS là gì?
- **#352** (`Mid-level`) — Vai trò chính của dịch vụ S3 là gì?
- **#353** (`Mid-level`) — Security Group cho phép cấu hình gì trong AWS?
- **#354** (`Mid-level`) — VPC trong AWS là gì?
- **#355** (`Mid-level`) — Nên sử dụng dịch vụ AWS nào để chạy code mà không cần quản lý server?
- **#356** (`Mid-level`) — Availability Zone (AZ) trong AWS đại diện cho điều gì?
- **#357** (`Mid-level`) — Vai trò của IAM trong AWS là gì?
- **#358** (`Mid-level`) — Sự khác biệt chính giữa EBS và S3 là gì?
- **#359** (`Mid-level`) — Nên sử dụng dịch vụ AWS nào để host website tĩnh với chi phí tối thiểu?
- **#360** (`Mid-level`) — Sự khác biệt giữa Security Group và Network ACL là gì?
- **#361** (`Mid-level`) — Nên sử dụng dịch vụ AWS nào cho cơ sở dữ liệu quan hệ được quản lý?
- **#362** (`Mid-level`) — Làm thế nào để đảm bảo tính sẵn sàng cao của một EC2 instance host ứng dụng web?
- **#363** (`Mid-level`) — Nên sử dụng dịch vụ AWS nào để giám sát các chỉ số hiệu suất của EC2 instance?
- **#364** (`Mid-level`) — Khi nào nên sử dụng Application Load Balancer thay vì Network Load Balancer?
- **#365** (`Mid-level`) — Auto Scaling trong AWS hoạt động như thế nào?
- **#366** (`Mid-level`) — Lợi thế chính của việc triển khai RDS theo Multi-AZ là gì?
- **#367** (`Mid-level`) — Làm thế nào để cấp quyền truy cập an toàn cho EC2 instance vào S3 bucket?
- **#368** (`Mid-level`) — Sự khác biệt giữa public subnet và private subnet trong VPC là gì?
- **#369** (`Mid-level`) — Làm thế nào để tự động kích hoạt một function Lambda khi một file được upload lên S3?
- **#370** (`Mid-level`) — Dịch vụ AWS nào cho phép phân phối nội dung tĩnh trên toàn cầu với độ trễ thấp?
- **#371** (`Mid-level`) — Làm thế nào để chẩn đoán một EC2 instance không còn phản hồi các request HTTP?
- **#372** (`Mid-level`) — Chiến lược nào nên áp dụng để giảm chi phí lưu trữ S3 cho dữ liệu hiếm khi được truy cập?
- **#373** (`Mid-level`) — Làm thế nào để triển khai kiến trúc có tính sẵn sàng cao cho ứng dụng web trên AWS?
- **#374** (`Mid-level`) — Làm thế nào để bảo mật các secret ứng dụng như mật khẩu cơ sở dữ liệu trong AWS?
- **#375** (`Mid-level`) — Làm thế nào để giải quyết lỗi EC2 instance khi không vượt qua status check 2/2?
- **#376** (`Mid-level`) — Thực hành tốt nhất để gắn tag cho các tài nguyên AWS trong một tổ chức là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #351. EC2 instance trong AWS là gì?
**Mức độ:** `Mid-level`

EC2 (Elastic Compute Cloud) là dịch vụ máy chủ ảo của AWS, cho phép người dùng thuê dung lượng tính toán trên cloud. Không giống như máy chủ vật lý, các EC2 instance khởi chạy trong vài phút và được tính phí theo mức sử dụng. EC2 phù hợp để host các ứng dụng web, cơ sở dữ liệu, hoặc bất kỳ workload nào yêu cầu kiểm soát đầy đủ hệ điều hành.

### #352. Vai trò chính của dịch vụ S3 là gì?
**Mức độ:** `Mid-level`

S3 (Simple Storage Service) là dịch vụ lưu trữ object của AWS, được thiết kế để lưu trữ và truy xuất lượng dữ liệu không giới hạn. Mỗi object được xác định bằng key duy nhất trong một bucket. S3 lý tưởng cho backup, lưu trữ website tĩnh, data lake và lưu trữ media asset nhờ độ bền 99,999999999% và các storage class đa dạng.

### #353. Security Group cho phép cấu hình gì trong AWS?
**Mức độ:** `Mid-level`

Security Group hoạt động như một firewall ảo ở cấp độ EC2 instance, kiểm soát lưu lượng vào và ra thông qua các quy tắc stateful. Các quy tắc cho phép kết nối theo protocol, port và IP nguồn hoặc CIDR. Security Group được liên kết với instance và đánh giá lưu lượng trước khi nó đến instance, tạo thành tuyến phòng thủ mạng đầu tiên.

### #354. VPC trong AWS là gì?
**Mức độ:** `Mid-level`

VPC (Virtual Private Cloud) là một mạng ảo được cô lập logic trong cloud AWS, nơi bạn khởi chạy các tài nguyên như EC2, RDS và Lambda. VPC định nghĩa không gian địa chỉ IP riêng, subnet, bảng định tuyến và gateway. Sử dụng VPC cho phép kiểm soát kiến trúc mạng, phân đoạn theo môi trường và cô lập workload an toàn.

### #355. Nên sử dụng dịch vụ AWS nào để chạy code mà không cần quản lý server?
**Mức độ:** `Mid-level`

AWS Lambda là dịch vụ tính toán serverless chạy code để đáp ứng các sự kiện mà không cần provisioning hoặc quản lý server. Lambda chỉ tính phí thời gian thực thi và tự động mở rộng. Lambda lý tưởng cho xử lý dựa trên sự kiện, API backend, chuyển đổi dữ liệu hoặc các tác vụ theo lịch trình thông qua EventBridge.

### #356. Availability Zone (AZ) trong AWS đại diện cho điều gì?
**Mức độ:** `Mid-level`

Availability Zone là một datacenter hoặc nhóm datacenter được cô lập trong một region AWS, với nguồn điện, mạng và kết nối dự phòng. Các AZ được kết nối qua các liên kết mạng có độ trễ thấp để cho phép replication đồng bộ. Triển khai tài nguyên trên nhiều AZ đảm bảo tính sẵn sàng cao và khả năng chịu lỗi infrastructure.

### #357. Vai trò của IAM trong AWS là gì?
**Mức độ:** `Mid-level`

IAM (Identity and Access Management) quản lý xác thực và phân quyền cho người dùng, nhóm và role AWS. IAM xác định ai có thể truy cập tài nguyên nào thông qua các chính sách JSON chi tiết. Sử dụng IAM cho phép áp dụng nguyên tắc đặc quyền tối thiểu, quản lý truy cập lập trình thông qua access key và đảm nhận role cho các dịch vụ AWS.

### #358. Sự khác biệt chính giữa EBS và S3 là gì?
**Mức độ:** `Mid-level`

EBS (Elastic Block Store) cung cấp block storage được gắn vào EC2 instance trong một AZ duy nhất, hoạt động như ổ cứng ảo. S3 là object storage có thể truy cập qua REST API từ bất kỳ đâu, với replication multi-AZ tự động. Sử dụng EBS cho các volume dữ liệu instance yêu cầu độ trễ thấp và S3 cho lưu trữ bền vững, có khả năng mở rộng và phân tán.

### #359. Nên sử dụng dịch vụ AWS nào để host website tĩnh với chi phí tối thiểu?
**Mức độ:** `Mid-level`

Amazon S3 với static website hosting được bật là giải pháp tiết kiệm chi phí nhất để phục vụ HTML, CSS, JavaScript và asset. S3 chỉ tính phí lưu trữ và yêu cầu GET, không có chi phí server. Kết hợp S3 với CloudFront cải thiện hiệu suất qua CDN và cho phép HTTPS với chứng chỉ ACM. Tránh sử dụng EC2 cho các trang web tĩnh ngăn chặn chi phí không cần thiết.

### #360. Sự khác biệt giữa Security Group và Network ACL là gì?
**Mức độ:** `Mid-level`

Security Group là stateful và hoạt động ở cấp độ instance chỉ với các quy tắc cho phép. Network ACL là stateless và hoạt động ở cấp độ subnet với các quy tắc cho phép và từ chối được đánh giá theo thứ tự số. Security Group thường là đủ, nhưng NACL bổ sung một lớp phòng thủ để chặn các dải IP hoặc triển khai chính sách mạng nghiêm ngặt.

### #361. Nên sử dụng dịch vụ AWS nào cho cơ sở dữ liệu quan hệ được quản lý?
**Mức độ:** `Mid-level`

Amazon RDS (Relational Database Service) tự động quản lý backup, patch, replication multi-AZ và snapshot cho MySQL, PostgreSQL, MariaDB, Oracle và SQL Server. RDS đơn giản hóa quản trị so với cơ sở dữ liệu tự host trên EC2. Sử dụng RDS cho các ứng dụng yêu cầu transaction ACID và DynamoDB cho workload NoSQL yêu cầu khả năng mở rộng lớn.

### #362. Làm thế nào để đảm bảo tính sẵn sàng cao của một EC2 instance host ứng dụng web?
**Mức độ:** `Mid-level`

Triển khai nhiều EC2 instance trên các Availability Zone khác nhau phía sau một Elastic Load Balancer phân phối lưu lượng và chịu lỗi AZ. Auto Scaling tự động điều chỉnh số lượng instance dựa trên tải. Một instance duy nhất, ngay cả với EBS snapshot hoặc Elastic IP, không đảm bảo tính sẵn sàng cao vì lỗi AZ làm ứng dụng không khả dụng.

### #363. Nên sử dụng dịch vụ AWS nào để giám sát các chỉ số hiệu suất của EC2 instance?
**Mức độ:** `Mid-level`

Amazon CloudWatch tự động thu thập và hiển thị các chỉ số EC2 như CPU, mạng, disk và status check. CloudWatch cho phép tạo cảnh báo để thông báo hoặc kích hoạt các hành động Auto Scaling. Các chỉ số cơ bản miễn phí với độ phân giải 5 phút, và các chỉ số chi tiết cung cấp độ phân giải 1 phút với phí.

### #364. Khi nào nên sử dụng Application Load Balancer thay vì Network Load Balancer?
**Mức độ:** `Mid-level`

Application Load Balancer (ALB) hoạt động ở layer 7 HTTP/HTTPS và cho phép routing dựa trên path, host, header và query string, lý tưởng cho các ứng dụng web hiện đại. Network Load Balancer (NLB) hoạt động ở layer 4 TCP/UDP với độ trễ siêu thấp và IP tĩnh, phù hợp cho các ứng dụng yêu cầu hiệu suất cực cao hoặc các giao thức không phải HTTP.

### #365. Auto Scaling trong AWS hoạt động như thế nào?
**Mức độ:** `Mid-level`

Auto Scaling tự động điều chỉnh số lượng EC2 instance dựa trên các chính sách sử dụng các chỉ số CloudWatch như CPU hoặc request ALB. Auto Scaling duy trì capacity mong muốn, thay thế các instance không khỏe mạnh, và scale out/in theo ngưỡng được cấu hình. Kết hợp Auto Scaling với Load Balancer đảm bảo tính đàn hồi và khả năng phục hồi cho các ứng dụng web.

### #366. Lợi thế chính của việc triển khai RDS theo Multi-AZ là gì?
**Mức độ:** `Mid-level`

RDS Multi-AZ tạo một replica đồng bộ ở AZ khác và tự động failover sang standby khi AZ chính gặp lỗi, đảm bảo tính sẵn sàng cao. Replication là đồng bộ để ngăn mất dữ liệu. Multi-AZ không cải thiện hiệu suất đọc, không giống Read Replica phân phối các truy vấn SELECT.

### #367. Làm thế nào để cấp quyền truy cập an toàn cho EC2 instance vào S3 bucket?
**Mức độ:** `Mid-level`

Gắn IAM role vào EC2 instance với các quyền S3 cần thiết cho phép truy cập an toàn mà không cần quản lý access key. AWS SDK tự động sử dụng credential tạm thời của role thông qua metadata service. Tránh nhúng access key vào code hoặc biến môi trường vì nó làm lộ credential và vi phạm best practice bảo mật.

### #368. Sự khác biệt giữa public subnet và private subnet trong VPC là gì?
**Mức độ:** `Mid-level`

Public subnet có route đến Internet Gateway trong route table của nó, cho phép các instance có public IP và truy cập Internet trực tiếp. Private subnet không có route đến Internet Gateway và sử dụng NAT Gateway cho truy cập Internet ra ngoài. Đặt các tài nguyên nhạy cảm trong private subnet cải thiện bảo mật.

### #369. Làm thế nào để tự động kích hoạt một function Lambda khi một file được upload lên S3?
**Mức độ:** `Mid-level`

Cấu hình thông báo sự kiện S3 trên bucket để kích hoạt function Lambda khi có sự kiện PUT. Lambda nhận metadata của object và có thể xử lý trực tiếp. Kiến trúc serverless này lý tưởng cho xử lý ảnh, xác thực file hoặc lập chỉ mục tài liệu mà không cần quản lý infrastructure.

### #370. Dịch vụ AWS nào cho phép phân phối nội dung tĩnh trên toàn cầu với độ trễ thấp?
**Mức độ:** `Mid-level`

Amazon CloudFront là CDN (Content Delivery Network) của AWS cache nội dung tại các edge location toàn cầu gần với người dùng cuối. CloudFront giảm độ trễ bằng cách phục vụ asset từ cache gần nhất và bảo vệ khỏi các cuộc tấn công DDoS. Sử dụng CloudFront phía trước S3 hoặc ALB cải thiện đáng kể hiệu suất cho người dùng quốc tế.

### #371. Làm thế nào để chẩn đoán một EC2 instance không còn phản hồi các request HTTP?
**Mức độ:** `Mid-level`

Kiểm tra theo thứ tự: Security Group cho phép port 80/443, status check EC2 trong CloudWatch, kết nối mạng qua VPC Flow Logs và log ứng dụng qua CloudWatch Logs. Sử dụng Session Manager để truy cập instance mà không cần SSH nếu mạng bị chặn. Status check 2/2 thất bại cho thấy vấn đề OS, trong khi 1/2 thất bại báo hiệu vấn đề infrastructure AWS.

### #372. Chiến lược nào nên áp dụng để giảm chi phí lưu trữ S3 cho dữ liệu hiếm khi được truy cập?
**Mức độ:** `Mid-level`

Sử dụng các storage class S3 như Intelligent-Tiering, S3 Standard-IA hoặc S3 Glacier dựa trên tần suất truy cập và yêu cầu truy xuất. Cấu hình lifecycle policy để tự động chuyển đổi object sang các class rẻ hơn sau X ngày. S3 Standard-IA giảm chi phí 50% cho dữ liệu truy cập ít hơn một lần mỗi tháng, và Glacier giảm 90% cho việc lưu trữ.

### #373. Làm thế nào để triển khai kiến trúc có tính sẵn sàng cao cho ứng dụng web trên AWS?
**Mức độ:** `Mid-level`

Triển khai EC2 instance trên nhiều Availability Zone phía sau Application Load Balancer với Auto Scaling, sử dụng RDS Multi-AZ cho cơ sở dữ liệu và lưu trữ asset tĩnh trong S3 với CloudFront. Kiến trúc này chịu được lỗi AZ hoàn toàn và tự động mở rộng dựa trên tải. Thêm Route 53 health check cho phép failover multi-region cho tính sẵn sàng tối đa.

### #374. Làm thế nào để bảo mật các secret ứng dụng như mật khẩu cơ sở dữ liệu trong AWS?
**Mức độ:** `Mid-level`

AWS Secrets Manager lưu trữ và mã hóa secret với xoay vòng tự động, cho phép các ứng dụng truy xuất chúng qua API với quyền IAM. Secrets Manager tích hợp với RDS để xoay vòng credential tự động. Tránh lưu trữ secret trong code, biến môi trường hoặc Parameter Store mà không mã hóa vì nó làm lộ dữ liệu nhạy cảm.

### #375. Làm thế nào để giải quyết lỗi EC2 instance khi không vượt qua status check 2/2?
**Mức độ:** `Mid-level`

Status check 2/2 failed cho biết vấn đề ở cấp độ OS hoặc ứng dụng, không phải hạ tầng AWS. Chẩn đoán qua CloudWatch Logs hoặc Session Manager để kiểm tra lỗi kernel, filesystem đầy hoặc process bị crash. Giải pháp: khởi động lại instance, tách và gắn EBS volume vào instance khác để sửa filesystem, hoặc khôi phục từ snapshot. Status check 1/2 failed cần hỗ trợ từ AWS.

### #376. Thực hành tốt nhất để gắn tag cho các tài nguyên AWS trong một tổ chức là gì?
**Mức độ:** `Mid-level`

Triển khai chiến lược tagging nhất quán với các tag bắt buộc như Environment, Project, Owner và CostCenter để cho phép theo dõi chi phí, automation và governance. Sử dụng AWS Organizations Tag Policies để bắt buộc các tag yêu cầu. Tag tạo điều kiện cho việc thanh toán chi tiết qua Cost Allocation Tags và automation với resource groups. Tài liệu hóa chiến lược tagging và áp dụng qua IaC.
