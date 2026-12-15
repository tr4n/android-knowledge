# 13. Cấu hình & Quản lý môi trường

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#249** (`Mid-level`) — ConfigModule trong NestJS là gì?
- **#250** (`Mid-level`) — Làm thế nào để import ConfigModule trong một ứng dụng NestJS?
- **#251** (`Mid-level`) — Vai trò của file .env trong một ứng dụng Node.js là gì?
- **#252** (`Mid-level`) — Làm thế nào để truy cập một biến môi trường với ConfigService?
- **#253** (`Mid-level`) — NestJS sử dụng thư viện nào để tải các file .env?
- **#254** (`Mid-level`) — Tại sao không nên commit file .env vào Git?
- **#255** (`Mid-level`) — Làm thế nào để xác thực các biến môi trường khi khởi động bằng Joi?
- **#256** (`Mid-level`) — Sự khác biệt giữa forRoot() và forFeature() trong ConfigModule là gì?
- **#257** (`Mid-level`) — Làm thế nào để xử lý nhiều môi trường (dev, staging, prod) với các file .env?
- **#258** (`Mid-level`) — Lợi ích của việc dùng registerAs() để tổ chức cấu hình là gì?
- **#259** (`Mid-level`) — Làm thế nào để lưu trữ các secret nhạy cảm trong production một cách an toàn?
- **#260** (`Mid-level`) — Feature flag là gì và làm thế nào để triển khai nó với ConfigModule?
- **#261** (`Mid-level`) — Làm thế nào để ngăn ứng dụng khởi động nếu thiếu các biến bắt buộc?
- **#262** (`Mid-level`) — Tùy chọn nào làm cho ConfigModule có sẵn toàn cục mà không cần import lại?
- **#263** (`Mid-level`) — Làm thế nào để tải cấu hình một cách động từ cơ sở dữ liệu khi khởi động?
- **#264** (`Mid-level`) — Phương pháp tốt nhất để quản lý secret trong pipeline CI/CD là gì?
- **#265** (`Mid-level`) — Làm thế nào để xử lý việc xoay vòng secret mà không cần khởi động lại ứng dụng?
- **#266** (`Mid-level`) — Tác động của ignoreEnvFile: true trong ConfigModule.forRoot() là gì?
- **#267** (`Mid-level`) — Làm thế nào để quản lý cấu hình phân cấp với nhiều file .env?
- **#268** (`Mid-level`) — Nên áp dụng chiến lược nào để kiểm thử các service phụ thuộc vào ConfigService?

---

## Câu hỏi & Câu trả lời nhanh

### #249. ConfigModule trong NestJS là gì?
**Mức độ:** `Mid-level`

ConfigModule là một module chính thức của NestJS giúp tập trung hóa việc quản lý cấu hình ứng dụng. Nó cho phép tải các biến môi trường từ file .env, xác thực chúng bằng schema và inject chúng vào các service thông qua ConfigService. Khác với việc truy cập trực tiếp process.env, nó cung cấp kiểu dữ liệu chặt chẽ và hỗ trợ kiểm thử đơn vị.

### #250. Làm thế nào để import ConfigModule trong một ứng dụng NestJS?
**Mức độ:** `Mid-level`

ConfigModule được import bằng ConfigModule.forRoot() trong module gốc (AppModule). Phương thức này tự động tải file .env từ thư mục gốc của dự án và làm cho ConfigService có sẵn trên toàn cục. Bạn cũng có thể truyền các tùy chọn như envFilePath để chỉ định đường dẫn tùy chỉnh hoặc isGlobal để tránh import lại module.

### #251. Vai trò của file .env trong một ứng dụng Node.js là gì?
**Mức độ:** `Mid-level`

File .env lưu trữ các biến môi trường dành riêng cho từng môi trường (development, staging, production). Nó chứa các giá trị như URL cơ sở dữ liệu, API key và secrets. File này không bao giờ được commit vào Git (thêm vào .gitignore) để tránh lộ thông tin nhạy cảm. Nó được tải khi khởi động thông qua các thư viện như dotenv.

### #252. Làm thế nào để truy cập một biến môi trường với ConfigService?
**Mức độ:** `Mid-level`

ConfigService được inject vào constructor của một service hoặc controller, sau đó dùng configService.get('VARIABLE_NAME') để lấy giá trị. Có thể chỉ định kiểu generic cho việc định kiểu (get<string>) và truyền giá trị mặc định làm tham số thứ hai. Cách tiếp cận này được ưa chuộng hơn process.env vì cho phép mock trong kiểm thử và xác thực tập trung.

### #253. NestJS sử dụng thư viện nào để tải các file .env?
**Mức độ:** `Mid-level`

NestJS sử dụng dotenv bên trong để tải các file .env. Thư viện này đọc file và inject các biến vào process.env khi ứng dụng khởi động. ConfigModule bao bọc dotenv và bổ sung các tính năng như xác thực, caching và tích hợp với hệ thống module của NestJS. Không cần cài đặt dotenv riêng.

### #254. Tại sao không nên commit file .env vào Git?
**Mức độ:** `Mid-level`

File .env chứa thông tin nhạy cảm như API key, JWT secret và thông tin đăng nhập cơ sở dữ liệu mà không bao giờ được phơi bày công khai. Commit file này vào Git sẽ tạo ra rủi ro bảo mật lớn vì lịch sử Git là vĩnh viễn. Thay vào đó, hãy cung cấp file .env.example với giá trị giả và thêm .env vào .gitignore. Sử dụng secret manager cho môi trường production.

### #255. Làm thế nào để xác thực các biến môi trường khi khởi động bằng Joi?
**Mức độ:** `Mid-level`

Truyền một schema Joi vào tùy chọn validationSchema của ConfigModule.forRoot(). Schema này định nghĩa kiểu, giá trị mặc định và ràng buộc cho từng biến. Nếu một biến bị thiếu hoặc không hợp lệ, ứng dụng sẽ từ chối khởi động và hiển thị lỗi rõ ràng. Việc xác thực sớm này ngăn ngừa lỗi runtime và đảm bảo môi trường được cấu hình đúng.

### #256. Sự khác biệt giữa forRoot() và forFeature() trong ConfigModule là gì?
**Mức độ:** `Mid-level`

forRoot() được dùng trong module gốc (AppModule) cho cấu hình toàn cục và tải file .env chính. forFeature() cho phép tải các cấu hình một phần trong các feature module cụ thể, thường kết hợp với registerAs() để namespacing. Ví dụ, một DatabaseModule có thể chỉ tải cấu hình của riêng nó qua forFeature(). Sự tách biệt này cải thiện tính module hóa và khả năng kiểm thử.

### #257. Làm thế nào để xử lý nhiều môi trường (dev, staging, prod) với các file .env?
**Mức độ:** `Mid-level`

Tạo nhiều file .env (.env.development, .env.staging, .env.production) và chỉ định envFilePath trong ConfigModule.forRoot() dựa trên NODE_ENV. Dùng file .env làm fallback cho các giá trị chung. Cách tiếp cận này cho phép chuyển đổi môi trường chỉ bằng cách thay đổi NODE_ENV khi khởi động ứng dụng.

### #258. Lợi ích của việc dùng registerAs() để tổ chức cấu hình là gì?
**Mức độ:** `Mid-level`

registerAs() cho phép nhóm các biến liên quan trong một namespace (ví dụ: database, redis, auth). Điều này tạo ra một cấu hình module hóa và có kiểu, truy cập được qua configService.get('database.host'). Cách tổ chức này cải thiện khả năng đọc, dễ bảo trì và cho phép tái sử dụng các cấu hình một phần trong các module khác nhau. Mỗi namespace có thể có việc xác thực và kiểu TypeScript riêng.

### #259. Làm thế nào để lưu trữ các secret nhạy cảm trong production một cách an toàn?
**Mức độ:** `Mid-level`

Sử dụng các secret manager như AWS Secrets Manager, Azure Key Vault, HashiCorp Vault hoặc Kubernetes secrets. Các dịch vụ này mã hóa secret khi lưu trữ, kiểm soát quyền truy cập bằng IAM và cho phép xoay vòng tự động. Tránh lưu trữ secret dưới dạng văn bản thuần trong .env ở production. ConfigModule có thể được mở rộng để tải secret từ các dịch vụ này thông qua cấu hình tùy chỉnh.

### #260. Feature flag là gì và làm thế nào để triển khai nó với ConfigModule?
**Mức độ:** `Mid-level`

Feature flag (hay feature toggle) là một biến boolean cho phép bật hoặc tắt một tính năng mà không cần triển khai lại mã. Tạo một biến FEATURE_NEW_API=true trong .env, tải nó qua ConfigService và điều kiện hóa việc thực thi mã bằng if (config.get('FEATURE_NEW_API')). Điều này tạo điều kiện cho A/B testing, triển khai tiệm tiến (canary) và cho phép nhanh chóng tắt một tính năng trong production.

### #261. Làm thế nào để ngăn ứng dụng khởi động nếu thiếu các biến bắt buộc?
**Mức độ:** `Mid-level`

Sử dụng validationSchema với Joi và định nghĩa các biến là .required(). Khi một biến bị thiếu, ConfigModule sẽ ném ra lỗi khi khởi động và ngăn ứng dụng tiếp tục. Cũng có thể bật tùy chọn validationOptions với abortEarly: false để hiển thị tất cả lỗi cùng lúc. Việc xác thực fail-fast này tránh các lỗi âm thầm trong production.

### #262. Tùy chọn nào làm cho ConfigModule có sẵn toàn cục mà không cần import lại?
**Mức độ:** `Mid-level`

Truyền tùy chọn isGlobal: true trong ConfigModule.forRoot(). Điều này đăng ký ConfigService trong phạm vi toàn cục, cho phép inject vào bất kỳ module nào mà không cần import ConfigModule một cách rõ ràng. Cách tiếp cận này đơn giản hóa cấu hình nhưng có thể làm giảm tính module hóa. Dùng cho các cấu hình xuyên suốt (database, logging, v.v.) cần thiết ở mọi nơi trong ứng dụng.

### #263. Làm thế nào để tải cấu hình một cách động từ cơ sở dữ liệu khi khởi động?
**Mức độ:** `Mid-level`

Sử dụng ConfigModule.forRootAsync() với useFactory để thực thi mã bất đồng bộ khi khởi động. Inject một service cơ sở dữ liệu, tải các cấu hình động và trả về một đối tượng cấu hình. Cách tiếp cận này cho phép kết hợp các biến .env với cấu hình lưu trong cơ sở dữ liệu, như feature flags hoặc các tham số nghiệp vụ có thể thay đổi mà không cần triển khai lại.

### #264. Phương pháp tốt nhất để quản lý secret trong pipeline CI/CD là gì?
**Mức độ:** `Mid-level`

Sử dụng các secret manager tích hợp của nền tảng CI/CD (GitHub Secrets, GitLab CI Variables, Jenkins Credentials). Các secret này được mã hóa và inject dưới dạng biến môi trường tại thời điểm build hoặc triển khai. Không bao giờ hardcode secret trong script CI/CD, Dockerfile hoặc mã nguồn. Hạn chế quyền truy cập secret bằng quyền chi tiết và bật audit logging.

### #265. Làm thế nào để xử lý việc xoay vòng secret mà không cần khởi động lại ứng dụng?
**Mức độ:** `Mid-level`

Triển khai một hệ thống cache với TTL trong ConfigService để định kỳ tải lại secret từ một manager bên ngoài (AWS Secrets Manager, Vault). Sử dụng mẫu observer hoặc cron job để phát hiện thay đổi. Cách khác, hãy expose một endpoint admin được bảo vệ để buộc tải lại. Cách tiếp cận này cho phép xoay vòng secret trong production mà không có downtime, nhưng đòi hỏi quản lý tính nhất quán cẩn thận.

### #266. Tác động của ignoreEnvFile: true trong ConfigModule.forRoot() là gì?
**Mức độ:** `Mid-level`

Tùy chọn ignoreEnvFile: true ngăn việc tự động tải file .env, buộc chỉ sử dụng process.env đã được định nghĩa (bởi hệ thống, Docker, CI/CD, v.v.). Điều này hữu ích trong production nơi các biến được inject qua secret manager hoặc orchestrator (Kubernetes ConfigMaps). Cách làm này tránh phụ thuộc vào file .env trong production và cải thiện bảo mật.

### #267. Làm thế nào để quản lý cấu hình phân cấp với nhiều file .env?
**Mức độ:** `Mid-level`

Truyền một mảng vào envFilePath để tải nhiều file .env theo thứ tự ưu tiên mong muốn. Ví dụ, envFilePath: ['.env.local', '.env.development', '.env']. Giá trị từ các file trước sẽ ghi đè các file sau. Cách tiếp cận này cho phép kết hợp cấu hình chung (.env) với các ghi đè cụ thể (.env.local cho từng developer, .env.production cho production).

### #268. Nên áp dụng chiến lược nào để kiểm thử các service phụ thuộc vào ConfigService?
**Mức độ:** `Mid-level`

Tạo một mock ConfigService với các giá trị test trong module test. Sử dụng TestingModule với useValue hoặc useFactory để cung cấp một triển khai giả trả về các cấu hình được kiểm soát. Cách khác, sử dụng một file .env.test với các giá trị riêng cho test. Cách tiếp cận này cô lập các test khỏi môi trường thực, đảm bảo khả năng tái lập và cho phép kiểm thử các kịch bản cấu hình khác nhau.
