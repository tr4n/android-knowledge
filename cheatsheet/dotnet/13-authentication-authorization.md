# 13. Authentication & Authorization

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#248** (`Mid-level`) — JWT (JSON Web Token) là gì?
- **#249** (`Mid-level`) — Sự khác biệt cơ bản giữa authentication và authorization là gì?
- **#250** (`Mid-level`) — Cookie authentication hoạt động như thế nào trong ASP.NET Core?
- **#251** (`Mid-level`) — Quy trình xác thực JWT điển hình trong một API là gì?
- **#252** (`Mid-level`) — Claim trong ngữ cảnh authentication là gì?
- **#253** (`Mid-level`) — Kiểm soát truy cập dựa trên vai trò (RBAC) hoạt động như thế nào?
- **#254** (`Mid-level`) — Vai trò chính của ASP.NET Core Identity là gì?
- **#255** (`Mid-level`) — Sự khác biệt giữa AddAuthentication và AddAuthorization là gì?
- **#256** (`Mid-level`) — Làm thế nào để sử dụng đúng thuộc tính [Authorize] trên một controller?
- **#257** (`Mid-level`) — Các tham số xác thực JWT thiết yếu trong TokenValidationParameters là gì?
- **#258** (`Mid-level`) — Trong tình huống nào nên ưu tiên Cookie Authentication so với JWT Authentication?
- **#259** (`Mid-level`) — Claims transformation là gì?
- **#260** (`Mid-level`) — Làm thế nào để tạo một policy authorization tùy chỉnh?
- **#261** (`Mid-level`) — Sự khác biệt giữa authorization dựa trên policy và dựa trên vai trò là gì?
- **#262** (`Mid-level`) — Làm thế nào để xử lý việc hết hạn token với refresh token?
- **#263** (`Mid-level`) — Làm thế nào để lưu trữ token JWT phía client một cách an toàn?
- **#264** (`Mid-level`) — Làm thế nào để cấu hình nhiều sơ đồ xác thực cùng lúc?
- **#265** (`Mid-level`) — Trách nhiệm của UserManager và SignInManager trong Identity là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #248. JWT (JSON Web Token) là gì?
**Mức độ:** `Mid-level`

JWT là một token tự chứa, mã hóa thông tin xác thực dưới dạng JSON được ký số. Nó gồm ba phần được phân tách bằng dấu chấm: header (thuật toán), payload (dữ liệu/claims) và signature (xác minh). Khác với session máy chủ, JWT là stateless và cho phép xác thực phân tán mà không cần lưu trữ phía máy chủ.

### #249. Sự khác biệt cơ bản giữa authentication và authorization là gì?
**Mức độ:** `Mid-level`

Authentication xác minh danh tính người dùng (họ là ai), trong khi authorization xác định quyền hạn (họ có thể làm gì). Authentication luôn là bước đầu tiên, theo sau là authorization. Ví dụ, đăng nhập bằng mật khẩu là authentication, sau đó kiểm tra xem người dùng có thể truy cập tài nguyên admin hay không là authorization.

### #250. Cookie authentication hoạt động như thế nào trong ASP.NET Core?
**Mức độ:** `Mid-level`

Máy chủ tạo một cookie được mã hóa sau khi xác thực thông tin đăng nhập, được trình duyệt lưu trữ tự động. Cookie này chứa claims của người dùng và được gửi tự động với mỗi request. Máy chủ giải mã cookie để nhận diện người dùng mà không cần truy vấn database. Phù hợp cho các ứng dụng web truyền thống với điều hướng phía máy chủ.

### #251. Quy trình xác thực JWT điển hình trong một API là gì?
**Mức độ:** `Mid-level`

Người dùng gửi thông tin đăng nhập đến endpoint login, máy chủ xác thực và tạo một JWT đã ký chứa claims. Client lưu token này và gửi nó trong header Authorization Bearer cho mỗi request được bảo vệ. Máy chủ xác thực chữ ký và trích xuất claims mà không cần truy cập database. Tối ưu cho các API stateless và kiến trúc phân tán.

### #252. Claim trong ngữ cảnh authentication là gì?
**Mức độ:** `Mid-level`

Claim là một cặp khóa-giá trị đại diện cho thông tin người dùng (email, role, userId). Claims được lưu trong token hoặc cookie và có thể truy cập mà không cần truy vấn database. Chúng tạo nên danh tính người dùng (ClaimsIdentity) và cho phép authorization dựa trên thuộc tính. Linh hoạt hơn các vai trò truyền thống trong việc quản lý quyền chi tiết.

### #253. Kiểm soát truy cập dựa trên vai trò (RBAC) hoạt động như thế nào?
**Mức độ:** `Mid-level`

RBAC gán vai trò cho người dùng (Admin, User, Manager) và xác định quyền theo từng vai trò. Authorization kiểm tra xem người dùng có vai trò cần thiết hay không qua thuộc tính Authorize với Roles. Dễ triển khai nhưng kém linh hoạt hơn policies đối với quyền phức tạp. Vai trò được lưu dưới dạng claims kiểu ClaimTypes.Role.

### #254. Vai trò chính của ASP.NET Core Identity là gì?
**Mức độ:** `Mid-level`

Identity cung cấp một hệ thống quản lý người dùng hoàn chỉnh bao gồm tạo tài khoản, lưu trữ mật khẩu an toàn bằng hashing, quản lý vai trò và claims. Nó cung cấp UserManager cho các thao tác CRUD và SignInManager cho authentication. Tránh phải phát minh lại bảo mật bằng cách cung cấp các tính năng đã được kiểm chứng như two-factor authentication và password policies.

### #255. Sự khác biệt giữa AddAuthentication và AddAuthorization là gì?
**Mức độ:** `Mid-level`

AddAuthentication cấu hình các sơ đồ xác thực (JWT, Cookie, OAuth) và đăng ký các middleware xác thực danh tính người dùng. AddAuthorization cấu hình các policies truy cập và requirements xác định quyền. Authentication phải luôn được cấu hình trước authorization vì danh tính là cần thiết để xác minh quyền. Cả hai bổ sung cho nhau trong pipeline bảo mật.

### #256. Làm thế nào để sử dụng đúng thuộc tính [Authorize] trên một controller?
**Mức độ:** `Mid-level`

Thuộc tính Authorize đặt trên controller hoặc action bảo vệ truy cập bằng cách yêu cầu authentication hợp lệ. Sử dụng Roles để hạn chế theo vai trò, Policy để áp dụng policy tùy chỉnh, hoặc không có tham số để chỉ yêu cầu authentication. Có thể kết hợp với AllowAnonymous để cho phép một số action. Middleware Authentication phải được cấu hình trước đó.

### #257. Các tham số xác thực JWT thiết yếu trong TokenValidationParameters là gì?
**Mức độ:** `Mid-level`

ValidateIssuerSigningKey xác minh chữ ký bằng khóa bí mật, ValidateIssuer và ValidateAudience xác thực issuer và audience của token. ValidateLifetime kiểm tra sự hết hạn của token. ClockSkew xác định dung sai thời gian để bù trừ chênh lệch đồng hồ giữa các máy chủ. Cấu hình sai sẽ phơi bày các lỗ hổng bảo mật lớn như chấp nhận token giả mạo.

### #258. Trong tình huống nào nên ưu tiên Cookie Authentication so với JWT Authentication?
**Mức độ:** `Mid-level`

Cookie Authentication phù hợp với các ứng dụng web truyền thống có điều hướng phía máy chủ (MVC, Razor Pages) vì trình duyệt tự động quản lý cookie. JWT phù hợp với các API RESTful và ứng dụng SPA/di động vì nó stateless và thích ứng với kiến trúc phân tán. Cookie cung cấp bảo mật gốc tốt hơn (cờ HttpOnly, Secure) trong khi JWT yêu cầu lưu trữ client an toàn thủ công.

### #259. Claims transformation là gì?
**Mức độ:** `Mid-level`

Claims transformation cho phép thêm, sửa đổi hoặc xóa claims sau authentication nhưng trước authorization. Triển khai IClaimsTransformation cho phép làm phong phú danh tính bằng dữ liệu database (quyền động, hồ sơ người dùng) mà không cần tải lại token. Hữu ích để đồng bộ claims của token với trạng thái database hiện tại mà không buộc kết nối lại.

### #260. Làm thế nào để tạo một policy authorization tùy chỉnh?
**Mức độ:** `Mid-level`

Định nghĩa một requirement triển khai IAuthorizationRequirement chứa các tham số của policy. Tạo một handler kế thừa từ AuthorizationHandler để kiểm tra xem requirement có được thỏa mãn hay không bằng cách phân tích ClaimsPrincipal. Đăng ký handler trong AddAuthorization và định nghĩa policy với AddPolicy. Cho phép các quy tắc phức tạp như kiểm tra tuổi, vị trí hoặc quyền được tính toán động.

### #261. Sự khác biệt giữa authorization dựa trên policy và dựa trên vai trò là gì?
**Mức độ:** `Mid-level`

Dựa trên vai trò chỉ kiểm tra thành viên trong một vai trò tĩnh (Admin, User) qua thuộc tính Authorize với Roles. Dựa trên policy cho phép các quy tắc phức tạp và động kết hợp nhiều claims, ngữ cảnh request hoặc logic nghiệp vụ qua requirements và handler tùy chỉnh. Policies cung cấp sự linh hoạt hơn cho các tình huống nâng cao như quyền dựa trên tuổi hoặc vị trí.

### #262. Làm thế nào để xử lý việc hết hạn token với refresh token?
**Mức độ:** `Mid-level`

Access token JWT có thời gian sống ngắn (15-30 phút) để hạn chế phơi nhiễm. Refresh token có thời gian sống dài (7-30 ngày) và cho phép lấy access token mới mà không cần nhập lại thông tin đăng nhập. Refresh token phải được lưu trữ an toàn (httpOnly cookie hoặc secure storage di động) và có thể bị thu hồi trong database. Mẫu này cải thiện bảo mật trong khi vẫn duy trì trải nghiệm người dùng.

### #263. Làm thế nào để lưu trữ token JWT phía client một cách an toàn?
**Mức độ:** `Mid-level`

Tránh localStorage dễ bị tấn công XSS. Ưu tiên httpOnly cookie cho refresh token (JavaScript không thể truy cập). Đối với SPA, lưu access token trong bộ nhớ (biến JavaScript) và tải lại qua refresh token khi khởi động. Trên di động, sử dụng secure storage gốc (iOS Keychain, Android Keystore). Không bao giờ để lộ token trong URL hoặc log.

### #264. Làm thế nào để cấu hình nhiều sơ đồ xác thực cùng lúc?
**Mức độ:** `Mid-level`

Gọi AddAuthentication với một sơ đồ mặc định, sau đó nối chuỗi AddJwtBearer, AddCookie, AddGoogle với các tên riêng biệt. Sử dụng thuộc tính Authorize với AuthenticationSchemes để chỉ định sơ đồ cần thiết cho mỗi endpoint. Hữu ích để hỗ trợ cả API JWT và giao diện web Cookie, hoặc cho phép xác thực xã hội bổ sung. Sơ đồ mặc định áp dụng nếu không có sơ đồ nào được chỉ định.

### #265. Trách nhiệm của UserManager và SignInManager trong Identity là gì?
**Mức độ:** `Mid-level`

UserManager xử lý các thao tác CRUD người dùng (tạo, tìm, cập nhật, xóa), hashing mật khẩu và quản lý vai trò và claims. SignInManager xử lý chính việc xác thực (đăng nhập, đăng xuất, xác thực thông tin đăng nhập, two-factor). UserManager được dùng để quản lý tài khoản, SignInManager cho các luồng xác thực. Cả hai phối hợp để cung cấp một hệ thống hoàn chỉnh và an toàn.
