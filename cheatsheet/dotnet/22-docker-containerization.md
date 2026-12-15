# 22. Docker & Containerization

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 16
- **Phân bố mức độ:** Junior: 0 | Mid-level: 16 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#431** (`Mid-level`) — Vai trò chính của Dockerfile trong một ứng dụng .NET là gì?
- **#432** (`Mid-level`) — Base image nào được khuyến nghị cho ứng dụng ASP.NET Core trong môi trường sản xuất?
- **#433** (`Mid-level`) — Multi-stage build trong Dockerfile .NET là gì?
- **#434** (`Mid-level`) — Tại sao nên sao chép file .csproj trước phần còn lại của mã nguồn trong Dockerfile?
- **#435** (`Mid-level`) — Lệnh nào build một Docker image từ một Dockerfile?
- **#436** (`Mid-level`) — Mục đích của docker-compose trong một dự án .NET là gì?
- **#437** (`Mid-level`) — Làm thế nào để expose một port trong Dockerfile cho ứng dụng ASP.NET Core?
- **#438** (`Mid-level`) — Sự khác biệt giữa COPY và ADD trong một Dockerfile là gì?
- **#439** (`Mid-level`) — Làm thế nào để cấu hình các biến môi trường cho ứng dụng .NET được container hóa?
- **#440** (`Mid-level`) — Tại sao nên dùng user non-root trong một container Docker .NET?
- **#441** (`Mid-level`) — File nào cho phép loại trừ các file khỏi build context của Docker?
- **#442** (`Mid-level`) — Làm thế nào để tối ưu hóa kích thước của một Docker image cho ứng dụng .NET?
- **#443** (`Mid-level`) — Thực hành tốt nhất để quản lý secret trong một container Docker .NET là gì?
- **#444** (`Mid-level`) — Làm thế nào để cấu hình health check cho một container ASP.NET Core?
- **#445** (`Mid-level`) — Sự khác biệt giữa docker run và docker-compose up để khởi chạy một ứng dụng .NET là gì?
- **#446** (`Mid-level`) — Cấu hình ASPNETCORE_ENVIRONMENT mang lại lợi ích gì trong một container Docker?

---

## Câu hỏi & Câu trả lời nhanh

### #431. Vai trò chính của Dockerfile trong một ứng dụng .NET là gì?
**Mức độ:** `Mid-level`

Dockerfile định nghĩa các chỉ dẫn để tạo một Docker image có thể tái tạo, chứa ứng dụng .NET và các phụ thuộc của nó. Nó chỉ định base image, các lệnh build, các file cần sao chép và lệnh thực thi. Điều này đảm bảo ứng dụng chạy giống hệt nhau trên mọi môi trường.

### #432. Base image nào được khuyến nghị cho ứng dụng ASP.NET Core trong môi trường sản xuất?
**Mức độ:** `Mid-level`

Image mcr.microsoft.com/dotnet/aspnet được tối ưu hóa để chạy ứng dụng ASP.NET Core trong môi trường sản xuất. Nó chỉ chứa runtime .NET cần thiết, không có SDK hay build tools, giúp giảm đáng kể kích thước image cuối và cải thiện bảo mật. Để build, sử dụng mcr.microsoft.com/dotnet/sdk trong multi-stage build.

### #433. Multi-stage build trong Dockerfile .NET là gì?
**Mức độ:** `Mid-level`

Multi-stage build sử dụng nhiều chỉ dẫn FROM trong một Dockerfile để tạo các image trung gian. Stage đầu tiên sử dụng image SDK để biên dịch ứng dụng, trong khi stage cuối sử dụng image runtime nhẹ hơn và chỉ sao chép các binary đã biên dịch. Điều này giảm kích thước image cuối vài trăm MB bằng cách loại bỏ build tools và các file mã nguồn.

### #434. Tại sao nên sao chép file .csproj trước phần còn lại của mã nguồn trong Dockerfile?
**Mức độ:** `Mid-level`

Sao chép file .csproj trước cho phép tận dụng cache của Docker để khôi phục các package NuGet. Nếu chỉ có mã nguồn thay đổi, Docker tái sử dụng layer restore đã được cache, tránh tải xuống các package ở mỗi lần build. Điều này giảm đáng kể thời gian build, thường từ vài phút xuống chỉ còn vài giây.

### #435. Lệnh nào build một Docker image từ một Dockerfile?
**Mức độ:** `Mid-level`

Lệnh docker build -t image_name . build một Docker image bằng cách thực thi các chỉ dẫn trong Dockerfile. Cờ -t gắn tag cho image với một tên để dễ nhận diện, và dấu chấm chỉ ra rằng build context là thư mục hiện tại. Có thể thêm tag phiên bản với image_name:version.

### #436. Mục đích của docker-compose trong một dự án .NET là gì?
**Mức độ:** `Mid-level`

Docker-compose điều phối nhiều container kết nối với nhau thông qua một file YAML. Trong một dự án .NET, nó tạo điều kiện khởi động đồng thời ứng dụng, cơ sở dữ liệu PostgreSQL hoặc SQL Server, và các service khác như Redis. Điều này đơn giản hóa đáng kể môi trường phát triển cục bộ bằng cách tránh các cài đặt thủ công phức tạp.

### #437. Làm thế nào để expose một port trong Dockerfile cho ứng dụng ASP.NET Core?
**Mức độ:** `Mid-level`

Chỉ dẫn EXPOSE 8080 ghi lại port mà ứng dụng lắng nghe, nhưng không thực sự publish port đó. Để publish port, sử dụng docker run -p 8080:8080. ASP.NET Core sử dụng port 8080 theo mặc định kể từ .NET 8, thay thế port 80 trước đây để tránh các vấn đề về quyền root.

### #438. Sự khác biệt giữa COPY và ADD trong một Dockerfile là gì?
**Mức độ:** `Mid-level`

COPY là chỉ dẫn được khuyến nghị để sao chép các file cục bộ vào image vì nó rõ ràng và có thể dự đoán được. ADD có các tính năng bổ sung như tự động giải nén file TAR và tải xuống URL, nhưng những hành vi ngầm định này có thể tạo ra bất ngờ. Đối với ứng dụng .NET, luôn ưu tiên COPY trừ khi cần giải nén cụ thể.

### #439. Làm thế nào để cấu hình các biến môi trường cho ứng dụng .NET được container hóa?
**Mức độ:** `Mid-level`

Các biến môi trường có thể được định nghĩa qua ENV trong Dockerfile cho các giá trị mặc định, docker run -e cho các thử nghiệm nhanh, hoặc file docker-compose.yml cho các cấu hình đầy đủ. ASP.NET Core tự động đọc các biến môi trường được thêm tiền tố bằng tên section cấu hình, cho phép ghi đè appsettings.json mà không cần sửa đổi image.

### #440. Tại sao nên dùng user non-root trong một container Docker .NET?
**Mức độ:** `Mid-level`

Chạy ứng dụng với user non-root giới hạn tác động của một lỗ hổng bảo mật tiềm tàng. Nếu kẻ tấn công khai thác một lỗ hổng, họ sẽ không có quyền root trong container. Các image chính thức Microsoft dotnet/aspnet đã bao gồm một user app chỉ cần kích hoạt bằng USER app. Điều này tuân theo nguyên tắc đặc quyền tối thiểu.

### #441. File nào cho phép loại trừ các file khỏi build context của Docker?
**Mức độ:** `Mid-level`

File .dockerignore hoạt động giống như .gitignore nhưng dành cho Docker. Nó loại trừ các file và thư mục không cần thiết khỏi build context như bin/, obj/, node_modules/, .git/, giảm kích thước context gửi đến Docker daemon. Điều này tăng tốc build và tránh sao chép các file nhạy cảm hoặc tạm thời vào image.

### #442. Làm thế nào để tối ưu hóa kích thước của một Docker image cho ứng dụng .NET?
**Mức độ:** `Mid-level`

Sử dụng multi-stage build với image aspnet thay vì sdk giảm kích thước vài trăm MB. Thêm một .dockerignore để loại trừ bin/ và obj/, bật tùy chọn PublishTrimmed để loại bỏ mã không dùng đến, và sử dụng ReadyToRun cho các ứng dụng quan trọng. Cũng nên dọn dẹp cache NuGet sau khi restore.

### #443. Thực hành tốt nhất để quản lý secret trong một container Docker .NET là gì?
**Mức độ:** `Mid-level`

Không bao giờ hardcode secret trong Dockerfile hoặc image. Sử dụng các biến môi trường tại runtime qua docker run -e hoặc docker-compose, Docker secrets ở chế độ swarm, hoặc tốt hơn là các giải pháp quản lý secret như Azure Key Vault, HashiCorp Vault hoặc AWS Secrets Manager. ASP.NET Core hỗ trợ tích hợp với các dịch vụ này một cách native.

### #444. Làm thế nào để cấu hình health check cho một container ASP.NET Core?
**Mức độ:** `Mid-level`

Thêm chỉ dẫn HEALTHCHECK trong Dockerfile để kiểm tra định kỳ xem ứng dụng có phản hồi hay không. ASP.NET Core cung cấp middleware Health Checks có thể truy cập qua MapHealthChecks. Nhờ đó, Docker có thể tự động phát hiện container có khỏe mạnh hay không và khởi động lại nếu cần. Kubernetes và các orchestrator sử dụng các check này cho readiness và liveness probe.

### #445. Sự khác biệt giữa docker run và docker-compose up để khởi chạy một ứng dụng .NET là gì?
**Mức độ:** `Mid-level`

docker run khởi chạy một container duy nhất với các tùy chọn dòng lệnh, phù hợp cho các thử nghiệm nhanh. docker-compose up điều phối nhiều container được định nghĩa trong docker-compose.yml, lý tưởng cho ứng dụng .NET với cơ sở dữ liệu, Redis và các service khác. docker-compose tự động quản lý network, các phụ thuộc giữa các service và các volume bền vững.

### #446. Cấu hình ASPNETCORE_ENVIRONMENT mang lại lợi ích gì trong một container Docker?
**Mức độ:** `Mid-level`

Biến ASPNETCORE_ENVIRONMENT cho phép chuyển đổi giữa các môi trường Development, Staging và Production mà không cần build lại image. ASP.NET Core tự động tải file appsettings tương ứng, bật hoặc tắt các tính năng gỡ lỗi, và điều chỉnh log. Nhờ đó, một image duy nhất có thể được triển khai trên tất cả các môi trường chỉ bằng cách thay đổi biến này.
