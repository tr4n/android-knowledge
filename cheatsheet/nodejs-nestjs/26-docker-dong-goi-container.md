# 26. Docker & Đóng gói container

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#534** (`Mid-level`) — Docker là gì?
- **#535** (`Mid-level`) — Sự khác biệt chính giữa một container Docker và một máy ảo là gì?
- **#536** (`Mid-level`) — Vai trò của Dockerfile là gì?
- **#537** (`Mid-level`) — Chỉ thị Dockerfile nào định nghĩa base image?
- **#538** (`Mid-level`) — Sự khác biệt giữa CMD và ENTRYPOINT trong một Dockerfile là gì?
- **#539** (`Mid-level`) — Tại sao nên copy package.json trước phần còn lại của code trong một Dockerfile Node.js?
- **#540** (`Mid-level`) — Multi-stage build trong Docker là gì?
- **#541** (`Mid-level`) — Vai trò của tệp .dockerignore là gì?
- **#542** (`Mid-level`) — docker-compose là gì?
- **#543** (`Mid-level`) — Làm thế nào để liên kết các container trong docker-compose?
- **#544** (`Mid-level`) — Sự khác biệt giữa 'volumes' và 'bind mounts' trong Docker là gì?
- **#545** (`Mid-level`) — Làm thế nào để expose một cổng từ một container Docker?
- **#546** (`Mid-level`) — Nên dùng người dùng có quyền nào trong một Dockerfile production của Node.js?
- **#547** (`Mid-level`) — Làm thế nào để quản lý secrets trong Docker?
- **#548** (`Mid-level`) — Lệnh nào chỉ cài đặt các production dependency của npm trong Docker?
- **#549** (`Mid-level`) — Lợi ích chính của việc dùng một Docker network tùy chỉnh là gì?
- **#550** (`Mid-level`) — Làm thế nào để tối ưu thời gian build của một Docker image Node.js?
- **#551** (`Mid-level`) — Lợi ích của việc dùng node:alpine làm base image là gì?
- **#552** (`Mid-level`) — Làm thế nào để debug một ứng dụng NestJS trong một container Docker?
- **#553** (`Mid-level`) — Sự khác biệt giữa 'docker-compose up' và 'docker-compose up -d' là gì?
- **#554** (`Mid-level`) — Làm thế nào để chạy database migration trong một container Docker?
- **#555** (`Mid-level`) — Health check trong Docker là gì?
- **#556** (`Mid-level`) — Làm thế nào để chia sẻ code giữa các service trong docker-compose?
- **#557** (`Mid-level`) — Lệnh nào dọn dẹp các Docker image không sử dụng?
- **#558** (`Mid-level`) — Container orchestrator là gì và tại sao nên dùng nó?

---

## Câu hỏi & Câu trả lời nhanh

### #534. Docker là gì?
**Mức độ:** `Mid-level`

Docker là một nền tảng containerization đóng gói một ứng dụng và các dependency của nó vào một container biệt lập. Khác với máy ảo vốn ảo hóa phần cứng, Docker chia sẻ kernel của OS host, giúp nó nhẹ và nhanh. Sử dụng Docker đảm bảo ứng dụng chạy giống hệt nhau trong môi trường development, staging và production.

### #535. Sự khác biệt chính giữa một container Docker và một máy ảo là gì?
**Mức độ:** `Mid-level`

Một container Docker chia sẻ kernel của OS host và chỉ ảo hóa user space, giúp nó rất nhẹ (vài MB) và khởi động trong vài giây. Một VM ảo hóa toàn bộ phần cứng và bao gồm một OS đầy đủ (vài GB), khởi động trong vài phút. Do đó container hiệu quả hơn cho microservices và CI/CD.

### #536. Vai trò của Dockerfile là gì?
**Mức độ:** `Mid-level`

Dockerfile là một tệp văn bản chứa các chỉ thị để build một Docker image. Mỗi chỉ thị (FROM, COPY, RUN, CMD) tạo ra một layer trong image. Nó định nghĩa môi trường runtime, các dependency và lệnh khởi động. Một Dockerfile được tối ưu tốt sử dụng layer caching và multi-stage builds để giảm kích thước image cuối cùng.

### #537. Chỉ thị Dockerfile nào định nghĩa base image?
**Mức độ:** `Mid-level`

Chỉ thị FROM xác định base image để build dựa trên đó. Đối với Node.js, dùng FROM node:18-alpine tạo ra một image nhẹ (~50 MB) so với node:18 (~300 MB). Phiên bản Alpine Linux giảm đáng kể kích thước nhưng có thể yêu cầu các dependency hệ thống bổ sung cho một số package npm native.

### #538. Sự khác biệt giữa CMD và ENTRYPOINT trong một Dockerfile là gì?
**Mức độ:** `Mid-level`

ENTRYPOINT định nghĩa lệnh chính không thể sửa đổi (ví dụ: node, npm), trong khi CMD cung cấp các đối số mặc định có thể bị ghi đè khi runtime. Dùng ENTRYPOINT ["node"] + CMD ["dist/main.js"] cho phép khởi chạy container với các đối số tùy chỉnh trong khi giữ cố định tệp thực thi. Chỉ riêng CMD có thể bị thay thế hoàn toàn.

### #539. Tại sao nên copy package.json trước phần còn lại của code trong một Dockerfile Node.js?
**Mức độ:** `Mid-level`

Copy package.json rồi chạy npm install trước khi copy mã nguồn sẽ tận dụng layer caching của Docker. Nếu chỉ có code ứng dụng thay đổi (không phải dependency), Docker tái sử dụng layer npm install đã được cache, giúp tăng tốc build đáng kể. Tối ưu này rất quan trọng trong CI/CD nơi việc build diễn ra thường xuyên.

### #540. Multi-stage build trong Docker là gì?
**Mức độ:** `Mid-level`

Multi-stage build sử dụng nhiều chỉ thị FROM trong một Dockerfile để tách giai đoạn build khỏi giai đoạn runtime. Stage đầu tiên biên dịch code TypeScript với toàn bộ devDependencies, stage thứ hai chỉ copy các artifact đã biên dịch và các dependency production. Điều này giảm image cuối cùng từ ~500 MB xuống ~150 MB cho một app NestJS.

### #541. Vai trò của tệp .dockerignore là gì?
**Mức độ:** `Mid-level`

.dockerignore liệt kê các tệp và thư mục cần loại khỏi build context của Docker. Bỏ qua node_modules, .git, dist giúp tránh copy chúng vào image, giảm build context từ vài GB xuống vài MB. Điều này tăng tốc COPY và giảm kích thước image cuối cùng. Về cơ bản nó là một .gitignore cho Docker.

### #542. docker-compose là gì?
**Mức độ:** `Mid-level`

docker-compose là một công cụ để định nghĩa và orchestrate các ứng dụng đa container thông qua một tệp YAML. Với một app NestJS, ta định nghĩa các service Node.js, PostgreSQL, Redis cùng cấu hình của chúng (ports, volumes, networks) trong một tệp docker-compose.yml duy nhất. Chạy docker-compose up khởi động tất cả các service cùng với dependency của chúng.

### #543. Làm thế nào để liên kết các container trong docker-compose?
**Mức độ:** `Mid-level`

Các container trong cùng một docker-compose.yml tự động nằm trên cùng một Docker network và có thể giao tiếp qua tên service. Nếu service PostgreSQL có tên 'db', app NestJS kết nối qua host: 'db'. Không cần 'links' đã lỗi thời. depends_on đảm bảo thứ tự khởi động nhưng không đảm bảo tính sẵn sàng.

### #544. Sự khác biệt giữa 'volumes' và 'bind mounts' trong Docker là gì?
**Mức độ:** `Mid-level`

Volumes của Docker được Docker quản lý trong /var/lib/docker/volumes và vẫn tồn tại sau khi xóa container. Bind mounts liên kết một đường dẫn tuyệt đối của host với container. Dùng volumes cho dữ liệu production (cơ sở dữ liệu), bind mounts cho development (hot reload). Volumes có hiệu năng tốt hơn và dễ di động hơn.

### #545. Làm thế nào để expose một cổng từ một container Docker?
**Mức độ:** `Mid-level`

EXPOSE trong Dockerfile ghi nhận cổng nhưng không publish nó. Để có thể truy cập, dùng -p host:container với docker run (ví dụ: -p 3000:3000). Trong docker-compose, định nghĩa 'ports: - "3000:3000"'. Việc mapping giúp tránh xung đột cổng trên host và cho phép chạy nhiều instance.

### #546. Nên dùng người dùng có quyền nào trong một Dockerfile production của Node.js?
**Mức độ:** `Mid-level`

Không bao giờ dùng root trong production để hạn chế rủi ro bảo mật. Image node:alpine đã bao gồm sẵn người dùng 'node' (uid 1000). Dùng USER node sau khi cài đặt dependency sẽ giới hạn quyền của tiến trình Node.js. Nếu container bị xâm phạm, kẻ tấn công không có quyền root.

### #547. Làm thế nào để quản lý secrets trong Docker?
**Mức độ:** `Mid-level`

Không bao giờ hardcode secrets trong Dockerfile hoặc image. Truyền qua biến môi trường với docker run -e hoặc environment của docker-compose. Với production, dùng Docker Secrets (Swarm) hoặc tích hợp bên ngoài (AWS Secrets Manager, HashiCorp Vault). Không bao giờ commit .env vào Git và thêm nó vào .dockerignore.

### #548. Lệnh nào chỉ cài đặt các production dependency của npm trong Docker?
**Mức độ:** `Mid-level`

Dùng npm ci --only=production (hoặc npm ci --omit=dev) chỉ cài các dependency được liệt kê trong package.json, không cài devDependencies. Điều này giảm node_modules từ ~200 MB xuống ~50 MB bằng cách loại trừ TypeScript, Jest, ESLint. npm ci được ưu tiên hơn npm install vì nó dùng package-lock.json để build tái lập được.

### #549. Lợi ích chính của việc dùng một Docker network tùy chỉnh là gì?
**Mức độ:** `Mid-level`

Một Docker network tùy chỉnh cho phép cô lập một nhóm container và để chúng giao tiếp qua tên mà không cần expose cổng. Ví dụ, tạo một app-network cho NestJS, PostgreSQL và Redis cho phép giao tiếp nội bộ an toàn trong khi cô lập các service này khỏi phần còn lại của hệ thống. Điều này cải thiện bảo mật và tạo thuận lợi cho service discovery.

### #550. Làm thế nào để tối ưu thời gian build của một Docker image Node.js?
**Mức độ:** `Mid-level`

Một số kỹ thuật: copy package.json trước mã nguồn để layer caching, dùng npm ci thay vì npm install, bật BuildKit (DOCKER_BUILDKIT=1), song song hóa các RUN độc lập bằng &&, dùng .dockerignore để giảm build context, và tận dụng multi-stage build để tách dependency build và runtime.

### #551. Lợi ích của việc dùng node:alpine làm base image là gì?
**Mức độ:** `Mid-level`

node:alpine dùng Alpine Linux, một bản phân phối tối giản tạo ra image nhỏ hơn ~5 lần (~50 MB so với ~300 MB của node:18). Điều này tăng tốc việc pull, giảm chi phí lưu trữ và bề mặt tấn công. Lưu ý: Alpine dùng musl libc thay vì glibc, một số package npm native có thể cần thêm build tools.

### #552. Làm thế nào để debug một ứng dụng NestJS trong một container Docker?
**Mức độ:** `Mid-level`

Expose cổng debug của Node.js (9229) với -p 9229:9229, khởi chạy Node.js với --inspect=0.0.0.0:9229 để chấp nhận kết nối bên ngoài, và dùng bind mount cho hot reload code. Trong docker-compose, cấu hình command: npm run start:debug và các ports phù hợp. VS Code/WebStorm sau đó kết nối tới debugger từ xa.

### #553. Sự khác biệt giữa 'docker-compose up' và 'docker-compose up -d' là gì?
**Mức độ:** `Mid-level`

docker-compose up khởi động container ở foreground và hiển thị logs của tất cả service trên terminal. docker-compose up -d (detached mode) khởi động ở background và trả lại quyền điều khiển. Dùng -d trong production/CI để tránh chặn phiên làm việc, dùng không có -d khi dev để xem logs theo thời gian thực.

### #554. Làm thế nào để chạy database migration trong một container Docker?
**Mức độ:** `Mid-level`

Một số cách tiếp cận: lệnh riêng với docker-compose run app npm run migration:run sau docker-compose up, script entrypoint.sh chạy migration rồi đến app, hoặc init container trong docker-compose thực thi migration trước service chính. Quan trọng: depends_on không đảm bảo DB đã sẵn sàng, hãy dùng wait-for-it.sh hoặc healthcheck.

### #555. Health check trong Docker là gì?
**Mức độ:** `Mid-level`

HEALTHCHECK trong Dockerfile định nghĩa một lệnh để kiểm tra xem container có hoạt động đúng không (ví dụ: curl http://localhost:3000/health). Docker thực thi check này định kỳ và đánh dấu container là healthy hoặc unhealthy. Các orchestrator (Swarm, Kubernetes) dùng trạng thái này để định tuyến lưu lượng và khởi động lại các container bị lỗi.

### #556. Làm thế nào để chia sẻ code giữa các service trong docker-compose?
**Mức độ:** `Mid-level`

Dùng named volumes hoặc bind mounts chung. Với code dùng chung (ví dụ: shared libs), tạo một volume hoặc bind mount thư mục đến nhiều service. Phương án khác: publish các package npm nội bộ lên registry riêng hoặc dùng monorepo với workspaces. Tránh copy code trùng lặp trong mỗi Dockerfile để dễ bảo trì.

### #557. Lệnh nào dọn dẹp các Docker image không sử dụng?
**Mức độ:** `Mid-level`

docker image prune xóa các image dangling (không có tag). docker image prune -a xóa tất cả image không được container nào sử dụng. docker system prune dọn dẹp image, container, volumes và networks không dùng. Thêm --volumes để bao gồm volumes. Dùng thường xuyên khi dev để giải phóng dung lượng đĩa.

### #558. Container orchestrator là gì và tại sao nên dùng nó?
**Mức độ:** `Mid-level`

Một orchestrator (Kubernetes, Docker Swarm, ECS) tự động quản lý việc triển khai, scaling, networking và self-healing của container trên một cluster máy. docker-compose hoạt động trên một máy đơn, còn orchestrator mở rộng theo chiều ngang trên hàng chục/hàng trăm node, với load balancing, rolling updates và high availability tích hợp sẵn.
