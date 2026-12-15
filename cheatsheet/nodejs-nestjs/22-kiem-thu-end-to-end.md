# 22. Kiểm thử End-to-End

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#449** (`Mid-level`) — Kiểm thử E2E (end-to-end) trong bối cảnh NestJS là gì?
- **#450** (`Mid-level`) — Thư viện nào được NestJS khuyến nghị cho kiểm thử E2E?
- **#451** (`Mid-level`) — Làm thế nào để lấy instance của HTTP server cho Supertest trong một kiểm thử NestJS?
- **#452** (`Mid-level`) — Trong một dự án NestJS, kiểm thử E2E thường được đặt trong file nào?
- **#453** (`Mid-level`) — Phương thức Supertest nào cho phép kiểm tra status code của một phản hồi HTTP?
- **#454** (`Mid-level`) — Sự khác biệt chính giữa kiểm thử đơn vị và kiểm thử E2E là gì?
- **#455** (`Mid-level`) — Làm thế nào để xác minh rằng một phản hồi HTTP chứa một header cụ thể với Supertest?
- **#456** (`Mid-level`) — Hook Jest nào được khuyến nghị để tạo module kiểm thử trong kiểm thử E2E của NestJS?
- **#457** (`Mid-level`) — Phương thức nào cho phép đóng ứng dụng NestJS sau khi kiểm thử E2E?
- **#458** (`Mid-level`) — Làm thế nào để gửi một body JSON trong một yêu cầu POST với Supertest?
- **#459** (`Mid-level`) — Làm thế nào để dọn sạch cơ sở dữ liệu giữa mỗi kiểm thử E2E?
- **#460** (`Mid-level`) — Fixtures trong bối cảnh kiểm thử E2E là gì?
- **#461** (`Mid-level`) — Làm thế nào để kiểm thử một endpoint được bảo vệ bằng xác thực JWT trong một kiểm thử E2E?
- **#462** (`Mid-level`) — Làm thế nào để xác minh rằng body của phản hồi chứa một thuộc tính cụ thể với Supertest?
- **#463** (`Mid-level`) — Chiến lược nào giúp tăng tốc các kiểm thử E2E sử dụng cơ sở dữ liệu?
- **#464** (`Mid-level`) — Làm thế nào để mock một service bên ngoài (API của bên thứ ba) trong một kiểm thử E2E?
- **#465** (`Mid-level`) — Đâu là cách làm tốt nhất để quản lý các biến môi trường trong kiểm thử E2E?
- **#466** (`Mid-level`) — Tại sao phải cô lập các kiểm thử E2E?
- **#467** (`Mid-level`) — Làm thế nào để kiểm thử rằng một endpoint trả về lỗi 404 với Supertest?
- **#468** (`Mid-level`) — Đâu là cách làm tốt nhất để tổ chức các kiểm thử E2E trong một dự án NestJS lớn?

---

## Câu hỏi & Câu trả lời nhanh

### #449. Kiểm thử E2E (end-to-end) trong bối cảnh NestJS là gì?
**Mức độ:** `Mid-level`

Kiểm thử E2E xác thực toàn bộ luồng của ứng dụng, từ yêu cầu HTTP đến phản hồi, đi qua tất cả các layer (controller, service, database). Khác với kiểm thử đơn vị vốn cô lập một thành phần, kiểm thử E2E xác minh rằng việc tích hợp của tất cả các thành phần hoạt động đúng. Điều này giúp phát hiện các lỗi tích hợp mà kiểm thử đơn vị không thể nắm bắt.

### #450. Thư viện nào được NestJS khuyến nghị cho kiểm thử E2E?
**Mức độ:** `Mid-level`

Supertest là thư viện được khuyến nghị cho kiểm thử E2E trong NestJS vì nó cho phép kiểm thử các endpoint HTTP mà không cần khởi động server trên một cổng mạng. Nó tạo một instance ứng dụng cô lập và gửi các yêu cầu HTTP mô phỏng trực tiếp. Điều này giúp kiểm thử nhanh hơn, đáng tin cậy hơn và tránh xung đột cổng giữa các kiểm thử song song.

### #451. Làm thế nào để lấy instance của HTTP server cho Supertest trong một kiểm thử NestJS?
**Mức độ:** `Mid-level`

Phương thức app.getHttpServer() trả về instance của HTTP server nền tảng (Express hoặc Fastify) có thể truyền cho Supertest để thực hiện các yêu cầu kiểm thử. Phương thức này khả dụng sau khi tạo module kiểm thử bằng Test.createTestingModule(). Nó cho phép Supertest truy cập trực tiếp vào server mà không cần khởi động trên một cổng mạng.

### #452. Trong một dự án NestJS, kiểm thử E2E thường được đặt trong file nào?
**Mức độ:** `Mid-level`

Theo quy ước, kiểm thử E2E được đặt trong các file .e2e-spec.ts nằm trong thư mục test/ ở thư mục gốc của dự án. NestJS CLI tự động tạo một file app.e2e-spec.ts làm ví dụ. Quy ước này giúp dễ dàng phân biệt kiểm thử E2E với kiểm thử đơn vị vốn dùng phần mở rộng .spec.ts và nằm cạnh các file mã nguồn.

### #453. Phương thức Supertest nào cho phép kiểm tra status code của một phản hồi HTTP?
**Mức độ:** `Mid-level`

Phương thức .expect(200) cho phép kiểm tra status code của phản hồi HTTP trong Supertest. Nó nhận một số đại diện cho mã HTTP mong đợi và sẽ thất bại nếu status code nhận được khác đi. Khẳng định này có thể nối chuỗi với các phương thức Supertest khác để tạo các kiểm thử đầy đủ và dễ đọc trong một chuỗi duy nhất.

### #454. Sự khác biệt chính giữa kiểm thử đơn vị và kiểm thử E2E là gì?
**Mức độ:** `Mid-level`

Kiểm thử đơn vị cô lập và kiểm thử một thành phần duy nhất bằng cách mock tất cả các phụ thuộc của nó, trong khi kiểm thử E2E kiểm thử việc tích hợp đầy đủ của tất cả các thành phần cùng nhau bao gồm cả cơ sở dữ liệu thật. Kiểm thử đơn vị nhanh và phát hiện lỗi ở cấp độ thành phần, nhưng không đảm bảo rằng các thành phần hoạt động cùng nhau. Kiểm thử E2E chậm hơn nhưng phát hiện được lỗi tích hợp.

### #455. Làm thế nào để xác minh rằng một phản hồi HTTP chứa một header cụ thể với Supertest?
**Mức độ:** `Mid-level`

Supertest cung cấp phương thức .expect() có thể nhận hai tham số: tên header và giá trị mong đợi của nó. Ví dụ .expect('Content-Type', /json/) xác minh rằng header Content-Type chứa json. Cú pháp này cũng chấp nhận regex để kiểm tra linh hoạt hơn. Nó đặc biệt hữu ích để xác minh các header CORS, Cache-Control hoặc token trong Set-Cookie.

### #456. Hook Jest nào được khuyến nghị để tạo module kiểm thử trong kiểm thử E2E của NestJS?
**Mức độ:** `Mid-level`

Hook beforeAll được khuyến nghị để tạo module kiểm thử vì thao tác này tốn kém và chỉ nên thực hiện một lần trước tất cả các kiểm thử. Module vẫn khả dụng cho mọi kiểm thử trong suite. Dùng beforeEach sẽ kém hiệu quả vì nó tạo lại module trước mỗi kiểm thử, làm chậm đáng kể quá trình chạy suite kiểm thử.

### #457. Phương thức nào cho phép đóng ứng dụng NestJS sau khi kiểm thử E2E?
**Mức độ:** `Mid-level`

Phương thức app.close() đóng ứng dụng NestJS một cách sạch sẽ bằng cách giải phóng tất cả tài nguyên (kết nối database, listener, timer). Việc gọi nó trong hook afterAll là rất quan trọng để tránh rò rỉ bộ nhớ và các kết nối treo có thể gây lỗi ở các suite kiểm thử khác. Bỏ qua app.close() cũng có thể khiến Jest không kết thúc đúng cách.

### #458. Làm thế nào để gửi một body JSON trong một yêu cầu POST với Supertest?
**Mức độ:** `Mid-level`

Phương thức .send() cho phép gửi một body trong yêu cầu HTTP với Supertest. Nó nhận một đối tượng JavaScript sẽ được tự động chuyển thành JSON. Cũng nên thêm .set('Content-Type', 'application/json') để thiết lập header một cách rõ ràng, mặc dù Supertest thường làm việc đó tự động. Cách tiếp cận này gọn gàng hơn so với việc xây dựng JSON thủ công.

### #459. Làm thế nào để dọn sạch cơ sở dữ liệu giữa mỗi kiểm thử E2E?
**Mức độ:** `Mid-level`

Sử dụng beforeEach hoặc afterEach để xóa toàn bộ dữ liệu khỏi các bảng đảm bảo mỗi kiểm thử bắt đầu với trạng thái sạch và có thể dự đoán. Chiến lược phổ biến nhất là xóa dữ liệu theo thứ tự ngược của các quan hệ để tránh lỗi ràng buộc khóa ngoại. Một số dự án dùng rollback giao dịch hoặc cơ sở dữ liệu trong bộ nhớ để tăng tốc bước này.

### #460. Fixtures trong bối cảnh kiểm thử E2E là gì?
**Mức độ:** `Mid-level`

Fixtures là các tập dữ liệu kiểm thử được định nghĩa trước, được chèn vào cơ sở dữ liệu trước khi chạy kiểm thử để tạo ra một trạng thái ban đầu nhất quán. Chúng cho phép kiểm thử các kịch bản thực tế với dữ liệu phức tạp mà không cần tạo dữ liệu này thủ công trong mỗi kiểm thử. Fixtures có thể được chia sẻ giữa nhiều kiểm thử để cải thiện khả năng bảo trì và dễ đọc.

### #461. Làm thế nào để kiểm thử một endpoint được bảo vệ bằng xác thực JWT trong một kiểm thử E2E?
**Mức độ:** `Mid-level`

Để kiểm thử một endpoint được bảo vệ, trước tiên cần lấy một token JWT hợp lệ bằng cách gọi endpoint login trong kiểm thử, hoặc tạo token trực tiếp bằng service xác thực. Sau đó truyền token này vào header Authorization theo định dạng Bearer. Một số dự án tạo các helper để sinh token kiểm thử nhằm tránh lặp lại logic này trong mỗi kiểm thử.

### #462. Làm thế nào để xác minh rằng body của phản hồi chứa một thuộc tính cụ thể với Supertest?
**Mức độ:** `Mid-level`

Supertest cho phép truyền một hàm callback vào .expect() để thực hiện các khẳng định tùy chỉnh trên phản hồi. Hàm này nhận đối tượng response đầy đủ và có thể dùng các matcher của Jest để xác minh các thuộc tính của body. Với các khẳng định đơn giản, .expect() cũng có thể nhận một đối tượng một phần để so sánh với body của phản hồi.

### #463. Chiến lược nào giúp tăng tốc các kiểm thử E2E sử dụng cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Sử dụng cơ sở dữ liệu trong bộ nhớ như SQLite hoặc cơ sở dữ liệu PostgreSQL/MySQL ở chế độ in-memory giúp tăng tốc đáng kể các kiểm thử E2E vì các thao tác I/O nhanh hơn nhiều so với cơ sở dữ liệu trên đĩa. Một chiến lược khác là sử dụng các giao dịch được rollback sau mỗi kiểm thử thay vì xóa dữ liệu thủ công. Những cách tiếp cận này có thể giảm thời gian thực thi từ 50 đến 90 phần trăm.

### #464. Làm thế nào để mock một service bên ngoài (API của bên thứ ba) trong một kiểm thử E2E?
**Mức độ:** `Mid-level`

Để mock một service bên ngoài trong một kiểm thử E2E, sử dụng .overrideProvider() khi tạo module kiểm thử để thay thế service thật bằng một mock. Điều này cho phép kiểm soát các phản hồi của API bên ngoài và tránh các lệnh gọi mạng thật vốn khiến kiểm thử chậm và không xác định. Mock có thể trả về dữ liệu định nghĩa trước mô phỏng các kịch bản khác nhau như thành công, lỗi hoặc timeout.

### #465. Đâu là cách làm tốt nhất để quản lý các biến môi trường trong kiểm thử E2E?
**Mức độ:** `Mid-level`

Tạo một file .env.test riêng chứa các cấu hình dành riêng cho kiểm thử như URL cơ sở dữ liệu kiểm thử, các secret kiểm thử, v.v. File này được ConfigModule tự động nạp trong quá trình chạy kiểm thử nếu NODE_ENV được đặt thành test. Điều này cô lập hoàn toàn cấu hình kiểm thử khỏi môi trường phát triển và sản xuất, ngăn ngừa lỗi cấu hình và tai nạn.

### #466. Tại sao phải cô lập các kiểm thử E2E?
**Mức độ:** `Mid-level`

Việc cô lập các kiểm thử E2E đảm bảo mỗi kiểm thử là độc lập và không phụ thuộc vào trạng thái do các kiểm thử trước để lại. Không có sự cô lập, một kiểm thử thất bại có thể gây ra các thất bại dây chuyền ở các kiểm thử khác, khiến việc gỡ lỗi trở nên khó khăn. Sự cô lập đạt được bằng cách dọn sạch cơ sở dữ liệu giữa các kiểm thử và tránh các biến toàn cục dùng chung. Điều này cũng giúp kiểm thử có thể chạy song song để cải thiện hiệu năng.

### #467. Làm thế nào để kiểm thử rằng một endpoint trả về lỗi 404 với Supertest?
**Mức độ:** `Mid-level`

Sử dụng .expect(404) sau yêu cầu GET, POST, PUT hoặc DELETE để xác minh rằng endpoint thực sự trả về status code 404. Supertest cho phép nối chuỗi nhiều khẳng định, nên có thể kết hợp .expect(404) với các kiểm tra khác như thông báo lỗi trong body. Cách tiếp cận này đơn giản và dễ đọc để kiểm thử tất cả các trường hợp lỗi HTTP.

### #468. Đâu là cách làm tốt nhất để tổ chức các kiểm thử E2E trong một dự án NestJS lớn?
**Mức độ:** `Mid-level`

Tạo một file kiểm thử E2E cho mỗi tính năng hoặc module (users.e2e-spec.ts, auth.e2e-spec.ts, products.e2e-spec.ts) thay vì một file lớn duy nhất sẽ cải thiện đáng kể khả năng bảo trì. Mỗi file có thể có thiết lập riêng (fixtures, mocks) và các kiểm thử có thể chạy song song. Cũng nên tạo các helper tái sử dụng cho các thao tác chung như xác thực hoặc tạo fixtures.
