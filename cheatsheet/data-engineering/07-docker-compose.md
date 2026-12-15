# 07. Docker Compose

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#131** (`Mid-level`) — Vai trò chính của một file docker-compose.yml là gì?
- **#132** (`Mid-level`) — Lệnh nào khởi động tất cả các service được định nghĩa trong docker-compose.yml ở chế độ nền?
- **#133** (`Mid-level`) — Làm thế nào để định nghĩa một named volume được chia sẻ giữa nhiều service trong docker-compose.yml?
- **#134** (`Mid-level`) — Sự khác biệt giữa depends_on và healthcheck trong Docker Compose là gì?
- **#135** (`Mid-level`) — Làm thế nào để cấu hình healthcheck cho một service PostgreSQL trong docker-compose.yml?
- **#136** (`Mid-level`) — Cú pháp đúng để sử dụng depends_on với một điều kiện sức khỏe là gì?
- **#137** (`Mid-level`) — Làm thế nào để truyền các biến môi trường vào một service Docker Compose?
- **#138** (`Mid-level`) — Sự khác biệt giữa mạng bridge mặc định và mạng tùy chỉnh trong Docker Compose là gì?
- **#139** (`Mid-level`) — Làm thế nào một service có thể truy cập một service khác trong cùng mạng Docker Compose?
- **#140** (`Mid-level`) — Profiles trong Docker Compose được sử dụng để làm gì?
- **#141** (`Mid-level`) — Làm thế nào để build một image từ Dockerfile trong docker-compose.yml thay vì sử dụng image có sẵn?
- **#142** (`Mid-level`) — Sự khác biệt giữa ports: và expose: trong Docker Compose là gì?
- **#143** (`Mid-level`) — Làm thế nào để tự động khởi động lại một service khi gặp sự cố trong Docker Compose?
- **#144** (`Mid-level`) — Làm thế nào để ghi đè các giá trị docker-compose.yml cho các môi trường khác nhau?
- **#145** (`Mid-level`) — Làm thế nào để giới hạn tài nguyên CPU và bộ nhớ của một service trong Docker Compose?
- **#146** (`Mid-level`) — Lệnh nào cho phép xem log thời gian thực của tất cả các service Docker Compose?
- **#147** (`Mid-level`) — Làm thế nào để thực thi một lệnh một lần trong container service đang tồn tại?
- **#148** (`Mid-level`) — Sự khác biệt giữa docker compose up và docker compose run là gì?
- **#149** (`Mid-level`) — Làm thế nào để cấu hình một service sử dụng mạng external đã tồn tại?
- **#150** (`Mid-level`) — Trong bối cảnh Data Engineering, tại sao sử dụng Docker Compose cho môi trường cục bộ Airflow + PostgreSQL + Redis?

---

## Câu hỏi & Câu trả lời nhanh

### #131. Vai trò chính của một file docker-compose.yml là gì?
**Mức độ:** `Mid-level`

File docker-compose.yml cho phép định nghĩa và chạy các ứng dụng Docker đa container. Nó mô tả các services, image, volume, network và dependency trong định dạng YAML khai báo. Điều này đơn giản hóa việc khởi động các môi trường phức tạp chỉ với một lệnh docker compose up duy nhất.

### #132. Lệnh nào khởi động tất cả các service được định nghĩa trong docker-compose.yml ở chế độ nền?
**Mức độ:** `Mid-level`

Lệnh docker compose up -d khởi động tất cả các service ở chế độ detached (daemon). Cờ -d cho phép container chạy ở chế độ nền, giải phóng terminal. Không có cờ này, log từ tất cả các service hiển thị trong terminal và việc dừng tiến trình sẽ dừng các container.

### #133. Làm thế nào để định nghĩa một named volume được chia sẻ giữa nhiều service trong docker-compose.yml?
**Mức độ:** `Mid-level`

Named volume được khai báo trong phần volumes: ở cấp gốc của file, sau đó được tham chiếu trong mỗi service. Không giống như bind mount, named volume được Docker quản lý và tồn tại độc lập với container. Chúng cho phép chia sẻ dữ liệu đáng tin cậy giữa các service.

### #134. Sự khác biệt giữa depends_on và healthcheck trong Docker Compose là gì?
**Mức độ:** `Mid-level`

depends_on chỉ kiểm soát thứ tự khởi động container, không phải trạng thái sức khỏe của chúng. Một service khởi động ngay khi các dependency của nó được khởi chạy, ngay cả khi ứng dụng chưa sẵn sàng. healthcheck định nghĩa một lệnh để xác minh sức khỏe thực tế của service. Kết hợp cả hai với condition: service_healthy đảm bảo khởi động có thứ tự và đáng tin cậy.

### #135. Làm thế nào để cấu hình healthcheck cho một service PostgreSQL trong docker-compose.yml?
**Mức độ:** `Mid-level`

Đối với PostgreSQL, healthcheck sử dụng pg_isready để xác minh xem server có chấp nhận kết nối hay không. Cấu hình bao gồm test, interval, timeout và retries. pg_isready là công cụ chính thức của PostgreSQL để kiểm tra khả dụng của server, đáng tin cậy hơn so với một TCP ping đơn giản trên port.

### #136. Cú pháp đúng để sử dụng depends_on với một điều kiện sức khỏe là gì?
**Mức độ:** `Mid-level`

Cú pháp dài của depends_on cho phép chỉ định một điều kiện. service_healthy chờ cho đến khi healthcheck của service phụ thuộc vượt qua. Các điều kiện khác là service_started (mặc định) và service_completed_successfully cho các container one-shot. Tính năng này yêu cầu Docker Compose v2.

### #137. Làm thế nào để truyền các biến môi trường vào một service Docker Compose?
**Mức độ:** `Mid-level`

Docker Compose cung cấp nhiều phương pháp cho biến môi trường: chỉ thị environment: để định nghĩa trực tiếp, env_file: để tải file .env, hoặc nội suy biến shell. Phần environment: hỗ trợ định dạng key: value hoặc key=value. File .env cho phép tách cấu hình khỏi code.

### #138. Sự khác biệt giữa mạng bridge mặc định và mạng tùy chỉnh trong Docker Compose là gì?
**Mức độ:** `Mid-level`

Docker Compose tự động tạo một mạng bridge mặc định cho mỗi project. Mạng tùy chỉnh cung cấp sự cô lập giữa các project, phân giải DNS theo tên service và các cấu hình nâng cao như subnet tùy chỉnh. Các service trong cùng mạng tùy chỉnh giao tiếp qua tên service của chúng như hostname.

### #139. Làm thế nào một service có thể truy cập một service khác trong cùng mạng Docker Compose?
**Mức độ:** `Mid-level`

Trong mạng Docker Compose, mỗi service có thể truy cập qua tên service của nó như một DNS hostname. Ví dụ, một service app có thể kết nối với database db qua URL db:5432. Docker tự động quản lý phân giải DNS nội bộ. Bí danh mạng cho phép thêm tên thay thế.

### #140. Profiles trong Docker Compose được sử dụng để làm gì?
**Mức độ:** `Mid-level`

Profiles cho phép định nghĩa các nhóm service được kích hoạt có điều kiện. Một service với profiles: [debug] chỉ khởi động nếu profile được kích hoạt qua --profile debug hoặc COMPOSE_PROFILES. Điều này cho phép có các service tùy chọn như công cụ debug, monitoring hoặc tests mà không khởi động chúng một cách có hệ thống trong quá trình phát triển.

### #141. Làm thế nào để build một image từ Dockerfile trong docker-compose.yml thay vì sử dụng image có sẵn?
**Mức độ:** `Mid-level`

Chỉ thị build: thay thế image: để build một image cục bộ. Nó chấp nhận một đường dẫn đến thư mục chứa Dockerfile, hoặc một đối tượng với context: và dockerfile: để kiểm soát nhiều hơn. docker compose build build các image, và docker compose up --build build lại nếu cần thiết trước khi khởi động.

### #142. Sự khác biệt giữa ports: và expose: trong Docker Compose là gì?
**Mức độ:** `Mid-level`

ports: xuất bản port trên host, làm cho chúng có thể truy cập từ bên ngoài mạng Docker. expose: khai báo các port chỉ có thể truy cập từ các service khác trên cùng mạng, mà không xuất bản chúng trên host. Để bảo mật, sử dụng expose: cho giao tiếp giữa các service và ports: chỉ cho các điểm vào bên ngoài.

### #143. Làm thế nào để tự động khởi động lại một service khi gặp sự cố trong Docker Compose?
**Mức độ:** `Mid-level`

Chỉ thị restart: định nghĩa chính sách khởi động lại. Các giá trị có thể là no (mặc định), always, on-failure và unless-stopped. always khởi động lại có hệ thống, on-failure chỉ khi mã thoát khác không, unless-stopped giống như always nhưng tôn trọng các lần dừng thủ công. Đối với các service quan trọng, khuyến nghị always hoặc unless-stopped.

### #144. Làm thế nào để ghi đè các giá trị docker-compose.yml cho các môi trường khác nhau?
**Mức độ:** `Mid-level`

Docker Compose hỗ trợ các file override với -f hoặc tự động qua docker-compose.override.yml. Các file được hợp nhất theo thứ tự được chỉ định. Cách tiếp cận này cho phép duy trì cấu hình cơ sở và các biến thể theo môi trường (dev, staging, prod) mà không cần sao chép toàn bộ file.

### #145. Làm thế nào để giới hạn tài nguyên CPU và bộ nhớ của một service trong Docker Compose?
**Mức độ:** `Mid-level`

Giới hạn tài nguyên được định nghĩa trong deploy: resources: limits: với cpus và memory. Đặt trước (đảm bảo tối thiểu) sử dụng reservations:. Các ràng buộc này là cần thiết để ngăn một service độc quyền tài nguyên, đặc biệt quan trọng đối với database và các ứng dụng tiêu thụ nhiều bộ nhớ.

### #146. Lệnh nào cho phép xem log thời gian thực của tất cả các service Docker Compose?
**Mức độ:** `Mid-level`

docker compose logs -f hiển thị log từ tất cả các service theo thời gian thực với cờ -f (follow). Có thể lọc theo service với docker compose logs -f service_name. Tùy chọn --tail N giới hạn ở N dòng cuối. Log được thêm tiền tố với tên service để phân biệt nguồn gốc.

### #147. Làm thế nào để thực thi một lệnh một lần trong container service đang tồn tại?
**Mức độ:** `Mid-level`

docker compose exec cho phép thực thi một lệnh trong container đang chạy. Ví dụ, docker compose exec db psql -U postgres mở một shell PostgreSQL. Không giống như run, exec sử dụng container hiện có mà không tạo container mới. Cờ -it cho phép phiên tương tác với terminal.

### #148. Sự khác biệt giữa docker compose up và docker compose run là gì?
**Mức độ:** `Mid-level`

docker compose up khởi động tất cả các service được định nghĩa (hoặc các service được chỉ định) và duy trì orchestration đầy đủ. docker compose run tạo một container mới để thực thi lệnh một lần trên một service cụ thể, hữu ích cho migrations, scripts hoặc debug. run không khởi động các dependency theo mặc định trừ khi sử dụng --service-ports.

### #149. Làm thế nào để cấu hình một service sử dụng mạng external đã tồn tại?
**Mức độ:** `Mid-level`

Để sử dụng một mạng external, nó phải được khai báo trong phần networks: gốc với external: true, sau đó được tham chiếu trong service. Điều này cho phép kết nối các service từ các project Compose khác nhau hoặc sử dụng một mạng được tạo thủ công với docker network create. Mạng phải tồn tại trước khi khởi động.

### #150. Trong bối cảnh Data Engineering, tại sao sử dụng Docker Compose cho môi trường cục bộ Airflow + PostgreSQL + Redis?
**Mức độ:** `Mid-level`

Docker Compose đơn giản hóa việc khởi động một stack Airflow hoàn chỉnh (scheduler, webserver, worker) với các dependency của nó (PostgreSQL cho metadata store, Redis cho Celery broker). Healthchecks đảm bảo khởi động có thứ tự, volume duy trì dữ liệu, và các file override cho phép tùy chỉnh theo môi trường mà không sửa đổi cấu hình cơ sở.
