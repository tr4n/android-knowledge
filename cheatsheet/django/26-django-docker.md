# 26. Django & Docker

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#547** (`Senior`) — Base image nào được khuyến nghị cho ứng dụng Django trong production?
- **#548** (`Senior`) — Lợi ích chính của multi-stage build cho ứng dụng Django là gì?
- **#549** (`Senior`) — Trong docker-compose.yml, làm thế nào để đảm bảo container Django đợi đến khi PostgreSQL sẵn sàng chấp nhận kết nối?
- **#550** (`Senior`) — Sự khác biệt giữa COPY và ADD trong Dockerfile cho ứng dụng Django là gì?
- **#551** (`Senior`) — Làm thế nào để tối ưu hóa cache layer của Docker khi cài đặt các dependency Python?
- **#552** (`Senior`) — Loại volume nào nên được dùng để lưu trữ dữ liệu PostgreSQL trong docker-compose?
- **#553** (`Senior`) — Tại sao không nên chạy container Django với quyền root?
- **#554** (`Senior`) — Best practice để quản lý các biến môi trường nhạy cảm trong docker-compose là gì?
- **#555** (`Senior`) — Làm thế nào để cấu hình hot-reload mã Django khi phát triển với Docker?
- **#556** (`Senior`) — Lệnh nào thu thập các file tĩnh của Django trong quá trình build Docker cho production?
- **#557** (`Senior`) — Trong kiến trúc Docker production, các file tĩnh của Django thường được phục vụ như thế nào?
- **#558** (`Senior`) — Vai trò của directive EXPOSE trong Dockerfile Django là gì?
- **#559** (`Senior`) — Làm thế nào để cấu hình healthcheck của Docker nhằm xác minh ứng dụng Django hoạt động?
- **#560** (`Senior`) — Sự khác biệt giữa network bridge và host trong Docker cho ứng dụng Django là gì?
- **#561** (`Senior`) — Làm thế nào để chạy các migration Django khi khởi động container production?
- **#562** (`Senior`) — Lợi ích của việc dùng file .dockerignore trong dự án Django là gì?
- **#563** (`Senior`) — Làm thế nào để cấu hình nhiều môi trường (dev, staging, prod) với docker-compose?
- **#564** (`Senior`) — Tại sao dùng --no-cache-dir với pip install trong Dockerfile Django?
- **#565** (`Senior`) — Làm thế nào để chia sẻ các file media được upload giữa nhiều container Django được scale theo chiều ngang?
- **#566** (`Senior`) — Chiến lược logging nào được khuyến nghị cho ứng dụng Django được container hóa?

---

## Câu hỏi & Câu trả lời nhanh

### #547. Base image nào được khuyến nghị cho ứng dụng Django trong production?
**Mức độ:** `Senior`

Image python:3.x-slim được khuyến nghị vì nó cân bằng giữa kích thước nhỏ và khả năng tương thích. Nó chứa các thư viện thiết yếu trong khi tránh các dependency không cần thiết của image đầy đủ. Image Alpine tuy nhẹ hơn nhưng có thể gây ra vấn đề tương thích với một số thư viện Python được biên dịch (như psycopg2).

### #548. Lợi ích chính của multi-stage build cho ứng dụng Django là gì?
**Mức độ:** `Senior`

Multi-stage build giảm đáng kể kích thước image cuối cùng bằng cách tách môi trường build (với tất cả công cụ biên dịch) khỏi môi trường runtime. Các dependency được biên dịch trong stage đầu tiên, sau đó chỉ những file cần thiết mới được sao chép vào image cuối cùng, loại trừ công cụ build, file tạm và cache.

### #549. Trong docker-compose.yml, làm thế nào để đảm bảo container Django đợi đến khi PostgreSQL sẵn sàng chấp nhận kết nối?
**Mức độ:** `Senior`

Chỉ riêng directive depends_on chỉ đảm bảo việc khởi động container, không đảm bảo tính khả dụng của service. Để đợi đến khi PostgreSQL thực sự sẵn sàng, hãy dùng script wait-for-it.sh hoặc dockerize, hoặc điều kiện service_healthy với healthcheck. Cách tiếp cận này ngăn lỗi kết nối khi ứng dụng Django khởi động.

### #550. Sự khác biệt giữa COPY và ADD trong Dockerfile cho ứng dụng Django là gì?
**Mức độ:** `Senior`

COPY được ưu tiên vì có hành vi đơn giản và có thể dự đoán: nó chỉ sao chép các file cục bộ. ADD có các tính năng bổ sung (tự động giải nén archive, tải xuống URL) có thể là nguồn gây ra hành vi không mong muốn. Best practice của Docker khuyến nghị dùng COPY trừ khi cần các tính năng đặc thù của ADD.

### #551. Làm thế nào để tối ưu hóa cache layer của Docker khi cài đặt các dependency Python?
**Mức độ:** `Senior`

Sao chép requirements.txt riêng biệt trước source code cho phép tận dụng cache của Docker. Các layer được cache cho đến khi một file thay đổi. Bằng cách sao chép requirements.txt trước và cài đặt dependency, layer này vẫn được cache miễn là dependency không thay đổi, ngay cả khi source code thường xuyên bị sửa đổi.

### #552. Loại volume nào nên được dùng để lưu trữ dữ liệu PostgreSQL trong docker-compose?
**Mức độ:** `Senior`

Named volume (volume có tên) được khuyến nghị để lưu trữ dữ liệu database vì nó được Docker quản lý, tồn tại sau khi xóa container và cung cấp hiệu năng tốt hơn bind mount. Named volume cũng có tính di động cao hơn và dễ sao lưu hơn với các lệnh Docker native.

### #553. Tại sao không nên chạy container Django với quyền root?
**Mức độ:** `Senior`

Chạy container với quyền root là một rủi ro bảo mật lớn. Nếu một lỗ hổng cho phép thoát container, kẻ tấn công sẽ giành được quyền root trên host. Tạo một user không có đặc quyền trong Dockerfile bằng USER giới hạn thiệt hại tiềm tàng nếu container bị xâm phạm.

### #554. Best practice để quản lý các biến môi trường nhạy cảm trong docker-compose là gì?
**Mức độ:** `Senior`

Sử dụng file .env được tham chiếu bởi env_file hoặc Docker secrets cho phép tách các secret khỏi file docker-compose.yml vốn thường được versioning. File .env nên được thêm vào .gitignore để tránh bị commit. Trong production, Docker secrets hoặc một secrets manager (Vault, AWS Secrets Manager) là tốt hơn.

### #555. Làm thế nào để cấu hình hot-reload mã Django khi phát triển với Docker?
**Mức độ:** `Senior`

Bind mount mã nguồn cho phép đồng bộ các file giữa host và container. Kết hợp với máy chủ phát triển của Django (runserver), các thay đổi được tự động phát hiện và máy chủ khởi động lại. Cách tiếp cận này mang lại trải nghiệm phát triển mượt mà mà không cần build lại image mỗi khi thay đổi.

### #556. Lệnh nào thu thập các file tĩnh của Django trong quá trình build Docker cho production?
**Mức độ:** `Senior`

Lệnh python manage.py collectstatic --noinput tập hợp tất cả các file tĩnh vào STATIC_ROOT. Tùy chọn --noinput tránh các lời nhắc tương tác có thể chặn quá trình build. Bước này phải được thực hiện trong quá trình build để các file có sẵn trong image và được phục vụ bởi nginx hoặc CDN trong production.

### #557. Trong kiến trúc Docker production, các file tĩnh của Django thường được phục vụ như thế nào?
**Mức độ:** `Senior`

Trong production, nginx hoặc một reverse proxy được cấu hình để phục vụ trực tiếp các file tĩnh từ một volume chia sẻ hoặc CDN, mà không cần đi qua Django/Gunicorn. Điều này giải phóng ứng dụng Python khỏi các yêu cầu file tĩnh và cải thiện đáng kể hiệu năng nhờ caching và nén của nginx.

### #558. Vai trò của directive EXPOSE trong Dockerfile Django là gì?
**Mức độ:** `Senior`

EXPOSE là một directive mang tính tài liệu cho biết container lắng nghe trên những port nào. Nó không thực sự công bố port ra bên ngoài. Việc công bố port được thực hiện qua -p khi docker run hoặc phần ports trong docker-compose. EXPOSE chủ yếu phục vụ việc ghi lại ý định và cho phép docker run -P tự động ánh xạ các port được expose.

### #559. Làm thế nào để cấu hình healthcheck của Docker nhằm xác minh ứng dụng Django hoạt động?
**Mức độ:** `Senior`

Một healthcheck HTTP đến một endpoint chuyên dụng (như /health/) xác minh rằng ứng dụng phản hồi đúng. Lệnh curl hoặc wget kiểm tra kết nối thực tế của ứng dụng. Endpoint health có thể kiểm tra các dependency quan trọng (database, cache) và trả về mã HTTP phù hợp dựa trên trạng thái ứng dụng.

### #560. Sự khác biệt giữa network bridge và host trong Docker cho ứng dụng Django là gì?
**Mức độ:** `Senior`

Network bridge (mặc định) cô lập các container trong một mạng ảo và cho phép giao tiếp giữa các container theo tên service. Network host loại bỏ sự cô lập mạng và container chia sẻ trực tiếp network stack của host. Bridge được ưu tiên vì bảo mật và cô lập, host có thể cung cấp hiệu năng mạng tốt hơn nhưng giảm tính di động.

### #561. Làm thế nào để chạy các migration Django khi khởi động container production?
**Mức độ:** `Senior`

Một entrypoint script cho phép chạy migration trước khi khởi động Gunicorn. Script này trước tiên kiểm tra tính khả dụng của database, chạy migrate, sau đó khởi động ứng dụng. Một số nhóm thích chạy migration trong một job riêng (init container trong Kubernetes) để tránh race condition khi scaling.

### #562. Lợi ích của việc dùng file .dockerignore trong dự án Django là gì?
**Mức độ:** `Senior`

File .dockerignore loại trừ các file không cần thiết khỏi build context được gửi đến Docker daemon. Đối với Django, hãy loại trừ __pycache__, .git, .env, venv, các file media được upload và các file phát triển cục bộ. Điều này giảm thời gian build, kích thước context và tránh đưa secret hoặc file nhạy cảm vào image.

### #563. Làm thế nào để cấu hình nhiều môi trường (dev, staging, prod) với docker-compose?
**Mức độ:** `Senior`

Cách tiếp cận được khuyến nghị sử dụng một file docker-compose.yml cơ sở với các cấu hình chung, sau đó là các file override (docker-compose.override.yml cho dev, docker-compose.prod.yml cho prod). Lệnh docker-compose -f hợp nhất các cấu hình. Cách tiếp cận này tránh trùng lặp và giúp dễ bảo trì các khác biệt giữa các môi trường.

### #564. Tại sao dùng --no-cache-dir với pip install trong Dockerfile Django?
**Mức độ:** `Senior`

Tùy chọn --no-cache-dir ngăn pip lưu trữ các package đã tải xuống trong cache cục bộ. Trong một container, cache này là vô ích vì các dependency chỉ được cài đặt một lần duy nhất trong quá trình build. Xóa cache này giảm kích thước image cuối cùng. Kết hợp với --no-compile để tránh các file .pyc, điều này tối ưu hóa image.

### #565. Làm thế nào để chia sẻ các file media được upload giữa nhiều container Django được scale theo chiều ngang?
**Mức độ:** `Senior`

Các file media phải được lưu trữ trên một hệ thống file chia sẻ (NFS, EFS, GlusterFS) hoặc object storage như S3 với django-storages. Volume Docker cục bộ không hoạt động trong môi trường nhiều node. Object storage thường được ưu tiên vì nó cung cấp tính sẵn sàng cao, CDN tích hợp và tránh việc quản lý các hệ thống file phân tán.

### #566. Chiến lược logging nào được khuyến nghị cho ứng dụng Django được container hóa?
**Mức độ:** `Senior`

Log nên được gửi đến stdout/stderr để được runtime của Docker ghi lại. Docker daemon thu thập các log này và có thể chuyển tiếp chúng đến một hệ thống tập trung (ELK, CloudWatch, Datadog). Cách tiếp cận này tuân theo các nguyên tắc 12-factor app và tạo điều kiện tổng hợp log từ tất cả các container trong một môi trường được điều phối.
