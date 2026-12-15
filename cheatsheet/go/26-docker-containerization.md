# 26. Docker & Containerization

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#536** (`Senior`) — Lý do chính để sử dụng multi-stage build cho một ứng dụng Go là gì?
- **#537** (`Senior`) — Base image nào được khuyến nghị cho ứng dụng Go trong production để giảm thiểu kích thước và bề mặt tấn công?
- **#538** (`Senior`) — Những flag biên dịch Go nào cần thiết để tạo một binary tương thích với image scratch?
- **#539** (`Senior`) — Làm thế nào để tối ưu hóa caching layer Docker khi build một ứng dụng Go?
- **#540** (`Senior`) — Lợi ích của việc sử dụng image Google Distroless cho Go so với scratch là gì?
- **#541** (`Senior`) — Lệnh Dockerfile nào cho phép định nghĩa người dùng non-root để chạy ứng dụng Go?
- **#542** (`Senior`) — Làm thế nào để giảm kích thước binary Go nhằm tối ưu hóa image Docker cuối cùng?
- **#543** (`Senior`) — Sự khác biệt giữa ENTRYPOINT và CMD trong Dockerfile cho một ứng dụng Go là gì?
- **#544** (`Senior`) — Làm thế nào để cấu hình đúng một health check cho ứng dụng Go trong Docker?
- **#545** (`Senior`) — Tại sao việc định nghĩa WORKDIR trong Dockerfile Go lại quan trọng hơn việc sử dụng đường dẫn tuyệt đối?
- **#546** (`Senior`) — Làm thế nào để xử lý các biến môi trường cấu hình trong một container Go một cách an toàn?
- **#547** (`Senior`) — Cấu trúc được khuyến nghị của một Dockerfile multi-stage cho ứng dụng Go là gì?
- **#548** (`Senior`) — Làm thế nào để cấu hình docker-compose cho ứng dụng Go với hot reload trong quá trình phát triển?
- **#549** (`Senior`) — Vấn đề gì có thể xảy ra với chứng chỉ TLS trong image scratch và làm thế nào để giải quyết?
- **#550** (`Senior`) — Làm thế nào để xử lý đúng các tín hiệu shutdown (SIGTERM) trong một ứng dụng Go được container hóa?
- **#551** (`Senior`) — Làm thế nào để cấu hình giới hạn tài nguyên cho ứng dụng Go trong docker-compose?
- **#552** (`Senior`) — Làm thế nào để sử dụng Docker BuildKit nhằm cải thiện các bản build Go với quản lý secret?
- **#553** (`Senior`) — Làm thế nào để tối ưu hóa thời gian build Docker cho một monorepo Go với nhiều service?
- **#554** (`Senior`) — Làm thế nào để cấu hình logging trong ứng dụng Go để tương thích với các orchestrator container?
- **#555** (`Senior`) — Lợi ích của việc sử dụng .dockerignore cho một dự án Go là gì và nên bao gồm những file nào?

---

## Câu hỏi & Câu trả lời nhanh

### #536. Lý do chính để sử dụng multi-stage build cho một ứng dụng Go là gì?
**Mức độ:** `Senior`

Multi-stage build tách môi trường biên dịch khỏi image cuối cùng. Stage build chứa toàn bộ Go SDK (vài trăm MB), trong khi image cuối cùng chỉ chứa binary đã biên dịch. Điều này giảm đáng kể kích thước image (từ ~800MB xuống còn vài MB) và giảm thiểu bề mặt tấn công bằng cách loại bỏ các build tool không cần thiết trong môi trường production.

### #537. Base image nào được khuyến nghị cho ứng dụng Go trong production để giảm thiểu kích thước và bề mặt tấn công?
**Mức độ:** `Senior`

Image scratch là một image rỗng không có hệ điều hành. Go biên dịch thành các binary tĩnh không cần libc hay các phụ thuộc hệ thống khác, nên có thể dùng scratch. Điều này tạo ra image nhỏ nhất có thể (vài MB) và mang lại bảo mật tốt nhất vì không có công cụ hay shell nào có thể bị khai thác. Distroless và alpine là các lựa chọn thay thế hợp lệ nhưng kém tối ưu hơn.

### #538. Những flag biên dịch Go nào cần thiết để tạo một binary tương thích với image scratch?
**Mức độ:** `Senior`

CGO_ENABLED=0 vô hiệu hóa cgo, buộc Go sử dụng các triển khai thuần Go cho các package như net và os/user. Nếu không có nó, binary sẽ có các phụ thuộc động vào libc. GOOS và GOARCH chỉ định nền tảng đích. Sự kết hợp các flag này tạo ra một binary hoàn toàn tĩnh không có phụ thuộc bên ngoài, lý tưởng cho scratch.

### #539. Làm thế nào để tối ưu hóa caching layer Docker khi build một ứng dụng Go?
**Mức độ:** `Senior`

Docker cache mỗi lệnh trong Dockerfile. Bằng cách sao chép go.mod và go.sum trước mã nguồn và chạy go mod download, các phụ thuộc được tải xuống trong một layer riêng. Layer này chỉ được build lại khi các file phụ thuộc thay đổi. Vì mã nguồn thay đổi thường xuyên hơn, chiến lược này tránh việc tải lại các phụ thuộc ở mỗi lần build.

### #540. Lợi ích của việc sử dụng image Google Distroless cho Go so với scratch là gì?
**Mức độ:** `Senior`

Image Distroless bao gồm các chứng chỉ CA cần thiết cho kết nối HTTPS/TLS và thông tin timezone. Với scratch, các file này phải được sao chép thủ công từ stage build. Do đó Distroless mang lại sự cân bằng giữa bảo mật của scratch (không có shell hay package manager) và chức năng tối thiểu cần thiết cho hầu hết các ứng dụng mạng.

### #541. Lệnh Dockerfile nào cho phép định nghĩa người dùng non-root để chạy ứng dụng Go?
**Mức độ:** `Senior`

Lệnh USER thay đổi người dùng mà các lệnh tiếp theo và container chạy dưới đó. Chạy với tư cách non-root là một best practice bảo mật giúp hạn chế thiệt hại tiềm tàng nếu ứng dụng bị xâm phạm. Với scratch, bạn phải tạo người dùng trong stage build và sao chép /etc/passwd, hoặc dùng trực tiếp một UID dạng số.

### #542. Làm thế nào để giảm kích thước binary Go nhằm tối ưu hóa image Docker cuối cùng?
**Mức độ:** `Senior`

Các flag -ldflags="-s -w" lần lượt loại bỏ bảng symbol (-s) và thông tin debug DWARF (-w). Điều này có thể giảm kích thước binary 20-30% mà không ảnh hưởng đến chức năng. UPX có thể nén thêm nhưng làm tăng thời gian giải nén khi khởi động. Các tối ưu hóa này đặc biệt hữu ích với scratch, nơi mỗi MB đều quan trọng.

### #543. Sự khác biệt giữa ENTRYPOINT và CMD trong Dockerfile cho một ứng dụng Go là gì?
**Mức độ:** `Senior`

ENTRYPOINT định nghĩa lệnh chính luôn được thực thi, trong khi CMD cung cấp các đối số mặc định có thể bị ghi đè. Đối với một ứng dụng Go, ENTRYPOINT thường là chính binary, và CMD có thể chứa các flag mặc định. Sự phân tách này cho phép sửa đổi các đối số tại runtime thông qua docker run mà không thay đổi binary được thực thi.

### #544. Làm thế nào để cấu hình đúng một health check cho ứng dụng Go trong Docker?
**Mức độ:** `Senior`

HEALTHCHECK cho phép Docker xác minh xem ứng dụng có đang chạy đúng không. Ứng dụng Go phải cung cấp một endpoint kiểm tra sức khỏe (thường là /health hoặc /healthz) trả về mã 200 nếu mọi thứ ổn. Các tham số --interval, --timeout và --retries định nghĩa tần suất và tiêu chí của trạng thái healthy/unhealthy được các orchestrator sử dụng.

### #545. Tại sao việc định nghĩa WORKDIR trong Dockerfile Go lại quan trọng hơn việc sử dụng đường dẫn tuyệt đối?
**Mức độ:** `Senior`

WORKDIR đặt thư mục làm việc cho các lệnh tiếp theo và tạo nó nếu chưa tồn tại. Điều này cải thiện khả năng đọc bằng cách tránh lặp lại đường dẫn tuyệt đối, đảm bảo ngữ cảnh nhất quán cho tất cả các lệnh, và hỗ trợ bảo trì. Đối với Go, một WORKDIR như /app là tiêu chuẩn và cho phép sử dụng đường dẫn tương đối cho COPY và RUN.

### #546. Làm thế nào để xử lý các biến môi trường cấu hình trong một container Go một cách an toàn?
**Mức độ:** `Senior`

Các secret không bao giờ nên được đặt bằng ENV hoặc ARG trong Dockerfile vì chúng sẽ hiển thị trong lịch sử layer. Chúng phải được tiêm vào lúc runtime thông qua docker run -e hoặc thông qua secrets manager (Docker Swarm secrets, Kubernetes secrets). Ứng dụng Go có thể đọc chúng qua os.Getenv() khi khởi động. ENV chỉ phù hợp cho các cấu hình không nhạy cảm.

### #547. Cấu trúc được khuyến nghị của một Dockerfile multi-stage cho ứng dụng Go là gì?
**Mức độ:** `Senior`

Một Dockerfile multi-stage điển hình cho Go bao gồm: một stage builder với image golang chính thức để biên dịch, sau đó là một stage cuối với scratch hoặc distroless để thực thi. COPY --from=builder cho phép chỉ sao chép binary đã biên dịch vào image cuối cùng. Cách tiếp cận này tách biệt rõ ràng các phụ thuộc build khỏi các artifact production.

### #548. Làm thế nào để cấu hình docker-compose cho ứng dụng Go với hot reload trong quá trình phát triển?
**Mức độ:** `Senior`

Trong quá trình phát triển, việc mount mã nguồn qua volume cho phép sử dụng các công cụ như air hoặc CompileDaemon để theo dõi thay đổi file và tự động biên dịch lại. Volume .:/app mount thư mục hiện tại vào container. Image dev giữ lại các công cụ Go khác với production. Cấu hình này không bao giờ được sử dụng trong production.

### #549. Vấn đề gì có thể xảy ra với chứng chỉ TLS trong image scratch và làm thế nào để giải quyết?
**Mức độ:** `Senior`

Image scratch không chứa các chứng chỉ root CA cần thiết để xác thực các kết nối HTTPS. Nếu không có các chứng chỉ này, các yêu cầu HTTPS sẽ thất bại với lỗi xác minh. Giải pháp là sao chép các chứng chỉ từ stage build: COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/. Hoặc, sử dụng distroless vốn đã bao gồm chúng.

### #550. Làm thế nào để xử lý đúng các tín hiệu shutdown (SIGTERM) trong một ứng dụng Go được container hóa?
**Mức độ:** `Senior`

Docker gửi SIGTERM để tắt graceful, theo sau là SIGKILL sau khi hết timeout (mặc định 10 giây). Ứng dụng Go phải chặn tín hiệu này qua signal.Notify, ngừng nhận yêu cầu mới, hoàn thành các yêu cầu đang xử lý, đóng các kết nối DB, rồi thoát một cách sạch sẽ. Điều này ngăn mất dữ liệu và các kết nối mồ côi trong quá trình redeploy.

### #551. Làm thế nào để cấu hình giới hạn tài nguyên cho ứng dụng Go trong docker-compose?
**Mức độ:** `Senior`

Giới hạn tài nguyên trong docker-compose v3 được định nghĩa qua deploy.resources.limits cho giá trị tối đa và deploy.resources.reservations cho các đảm bảo. memory giới hạn RAM, cpus giới hạn CPU. Đối với Go, GOMAXPROCS được tự động điều chỉnh theo số CPU khả dụng kể từ Go 1.19 với runtime/cgroup. Các giới hạn này rất cần thiết để ngăn tình trạng thiếu tài nguyên trong production.

### #552. Làm thế nào để sử dụng Docker BuildKit nhằm cải thiện các bản build Go với quản lý secret?
**Mức độ:** `Senior`

BuildKit cho phép sử dụng --mount=type=secret để tiêm secret tạm thời trong quá trình build mà không lưu chúng trong các layer. Hữu ích để truy cập các registry Go riêng tư hoặc khóa SSH. Secret được mount như một file tạm thời, chỉ có thể truy cập trong lệnh RUN liên quan. DOCKER_BUILDKIT=1 bật tính năng này theo mặc định kể từ Docker 23.0.

### #553. Làm thế nào để tối ưu hóa thời gian build Docker cho một monorepo Go với nhiều service?
**Mức độ:** `Senior`

Đối với một monorepo, BuildKit cho phép build nhiều image song song với docker buildx bake. Chia sẻ cache module Go giữa các bản build qua --mount=type=cache giúp giảm tải xuống dư thừa. Các bản build có mục tiêu (docker build --target) cho phép chỉ build một service cụ thể. Cache layer dùng chung tăng tốc tất cả các bản build của monorepo.

### #554. Làm thế nào để cấu hình logging trong ứng dụng Go để tương thích với các orchestrator container?
**Mức độ:** `Senior`

Các orchestrator (Docker, Kubernetes) thu thập log từ stdout/stderr. Ứng dụng Go phải ghi log của nó vào các luồng chuẩn này theo định dạng có cấu trúc (JSON) để hỗ trợ việc parsing và tổng hợp. Các thư viện như zerolog hoặc zap hỗ trợ định dạng này một cách tự nhiên. Tránh ghi vào file vì chúng bị mất khi container khởi động lại.

### #555. Lợi ích của việc sử dụng .dockerignore cho một dự án Go là gì và nên bao gồm những file nào?
**Mức độ:** `Senior`

File .dockerignore ngăn việc gửi các file không cần thiết đến Docker daemon, giảm thời gian build và kích thước context. Đối với Go, loại trừ: .git, binary đã biên dịch, file test, cấu hình IDE, vendor (nếu sử dụng go mod download). Điều này cũng ngăn việc vô tình để lộ các file nhạy cảm (.env) trong image. Context nhỏ hơn nghĩa là build nhanh hơn.
