# 23. Xác thực Nuxt

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#450** (`Senior`) — Sự khác biệt chính giữa xác thực JWT và xác thực dựa trên session trong Nuxt là gì?
- **#451** (`Senior`) — Làm thế nào để bảo vệ một trang Nuxt sao cho chỉ người dùng đã xác thực mới truy cập được?
- **#452** (`Senior`) — Trong một OAuth2 flow với Nuxt, trình tự các bước xác thực đúng là gì?
- **#453** (`Senior`) — Tại sao nên sử dụng refresh token bên cạnh access token trong chiến lược xác thực JWT?
- **#454** (`Senior`) — Tấn công CSRF là gì và làm thế nào để bảo vệ chống lại nó trong một ứng dụng Nuxt với xác thực dựa trên session?
- **#455** (`Senior`) — Đâu là nơi an toàn nhất để lưu trữ JWT access token trong một ứng dụng Nuxt?
- **#456** (`Senior`) — Làm thế nào để xử lý xác thực phía máy chủ (SSR) trong Nuxt nhằm tránh hiện tượng nháy nội dung chưa được xác thực?
- **#457** (`Senior`) — Nên áp dụng chiến lược nào để tự động xử lý việc hết hạn access token trong Nuxt?
- **#458** (`Senior`) — Làm thế nào để cấu hình nhiều provider OAuth (Google, GitHub, v.v.) trong một ứng dụng Nuxt?
- **#459** (`Senior`) — Làm thế nào để triển khai hệ thống kiểm soát truy cập dựa trên vai trò (RBAC) trong Nuxt với middleware?
- **#460** (`Senior`) — Làm thế nào để xử lý đúng cách các lỗi xác thực (401, 403) trong các yêu cầu API của Nuxt?
- **#461** (`Senior`) — Ưu điểm và nhược điểm của social login (Google, GitHub, v.v.) so với xác thực email/password truyền thống là gì?
- **#462** (`Senior`) — Làm thế nào để triển khai hệ thống session phía server với Redis trong Nuxt?
- **#463** (`Senior`) — Làm thế nào để triển khai xác thực hai yếu tố (2FA) với TOTP trong Nuxt?
- **#464** (`Senior`) — Đâu là phương pháp tốt nhất để xử lý việc logout người dùng trong Nuxt với JWT?
- **#465** (`Senior`) — Những claims (dữ liệu) nào được khuyến nghị đưa vào một JWT cho ứng dụng Nuxt, và nên tránh những cái nào?
- **#466** (`Senior`) — Tại sao và làm thế nào để triển khai rate limiting trên các route xác thực (login, register) trong Nuxt?
- **#467** (`Senior`) — Xác thực bằng magic link (liên kết đăng nhập qua email) hoạt động như thế nào trong Nuxt?
- **#468** (`Senior`) — Nên áp dụng những biện pháp bảo mật nào cho các API routes xác thực trong Nuxt để tránh các lỗ hổng phổ biến?
- **#469** (`Senior`) — Làm thế nào để xử lý xác thực khi một ứng dụng Nuxt giao tiếp với nhiều API bên ngoài yêu cầu các token khác nhau?

---

## Câu hỏi & Câu trả lời nhanh

### #450. Sự khác biệt chính giữa xác thực JWT và xác thực dựa trên session trong Nuxt là gì?
**Mức độ:** `Senior`

JWT lưu trữ thông tin xác thực ở phía client trong một token đã ký, trong khi xác thực dựa trên session lưu dữ liệu ở phía server với một định danh session trong cookie. JWT là stateless và có khả năng mở rộng nhưng để lộ dữ liệu trong token, trong khi session an toàn hơn nhưng yêu cầu lưu trữ phía server (Redis, cơ sở dữ liệu).

### #451. Làm thế nào để bảo vệ một trang Nuxt sao cho chỉ người dùng đã xác thực mới truy cập được?
**Mức độ:** `Senior`

Sử dụng definePageMeta cùng với auth middleware giúp bảo vệ một trang. Middleware kiểm tra xác thực trước khi render và chuyển hướng đến trang login nếu người dùng chưa được xác thực. Cách tiếp cận này hoạt động cả ở SSR lẫn CSR, mang lại sự bảo vệ vững chắc.

### #452. Trong một OAuth2 flow với Nuxt, trình tự các bước xác thực đúng là gì?
**Mức độ:** `Senior`

OAuth2 Authorization Code flow tuân theo trình tự này: chuyển hướng đến provider (Google, GitHub), xác thực người dùng, callback kèm authorization code, đổi code lấy access token ở phía server. Trình tự an toàn này tránh việc để lộ các token nhạy cảm cho client.

### #453. Tại sao nên sử dụng refresh token bên cạnh access token trong chiến lược xác thực JWT?
**Mức độ:** `Senior`

Refresh token cho phép làm mới access token đã hết hạn mà không cần yêu cầu người dùng nhập credentials lại. Access token có thời gian sống ngắn (15-60 phút) để hạn chế rủi ro, trong khi refresh token tồn tại lâu hơn (ngày/tuần) và được lưu trữ an toàn (cookie httpOnly).

### #454. Tấn công CSRF là gì và làm thế nào để bảo vệ chống lại nó trong một ứng dụng Nuxt với xác thực dựa trên session?
**Mức độ:** `Senior`

Một cuộc tấn công CSRF (Cross-Site Request Forgery) buộc người dùng đã xác thực thực hiện các hành động không mong muốn. Biện pháp bảo vệ sử dụng một CSRF token duy nhất cho mỗi session, được xác minh ở mỗi request thay đổi dữ liệu (POST/PUT/DELETE). Token được lưu trong cookie và gửi trong một header tùy chỉnh, ngăn các trang web độc hại giả mạo các request hợp lệ.

### #455. Đâu là nơi an toàn nhất để lưu trữ JWT access token trong một ứng dụng Nuxt?
**Mức độ:** `Senior`

Cookie httpOnly là an toàn nhất vì JavaScript phía client không thể truy cập, giúp bảo vệ khỏi tấn công XSS. Thêm các flag Secure (chỉ HTTPS) và SameSite=Strict giúp tăng cường bảo mật. localStorage hoặc sessionStorage làm lộ token cho các script độc hại được tiêm vào.

### #456. Làm thế nào để xử lý xác thực phía máy chủ (SSR) trong Nuxt nhằm tránh hiện tượng nháy nội dung chưa được xác thực?
**Mức độ:** `Senior`

Kiểm tra xác thực trong middleware phía máy chủ trước khi render SSR sẽ tránh được hiện tượng nháy. Middleware truy cập cookie của yêu cầu HTTP, xác minh token/session, rồi chuyển hướng hoặc tiêm dữ liệu người dùng vào ngữ cảnh SSR. Điều này đảm bảo render nhất quán ngay từ lần hiển thị đầu tiên.

### #457. Nên áp dụng chiến lược nào để tự động xử lý việc hết hạn access token trong Nuxt?
**Mức độ:** `Senior`

Chặn các phản hồi HTTP 401 bằng một plugin $fetch giúp phát hiện việc hết hạn. Tự động thử làm mới token bằng refresh token, sau đó thử lại yêu cầu đã thất bại. Nếu việc refresh thất bại, chuyển hướng đến login. Cách tiếp cận trong suốt này tránh làm gián đoạn trải nghiệm người dùng.

### #458. Làm thế nào để cấu hình nhiều provider OAuth (Google, GitHub, v.v.) trong một ứng dụng Nuxt?
**Mức độ:** `Senior`

Tạo các route máy chủ riêng cho từng provider trong server/api/auth với các callback OAuth cụ thể. Dùng biến môi trường để lưu trữ client ID/secret. Một module như nuxt-auth-utils hoặc sidebase/nuxt-auth giúp đơn giản hóa việc cấu hình nhiều provider với một API thống nhất.

### #459. Làm thế nào để triển khai hệ thống kiểm soát truy cập dựa trên vai trò (RBAC) trong Nuxt với middleware?
**Mức độ:** `Senior`

Tạo một auth middleware để xác minh vai trò người dùng được lưu trong JWT hoặc session. Sử dụng definePageMeta để chỉ định các vai trò cần thiết cho mỗi trang. Middleware so sánh vai trò hiện tại với các vai trò được phép và chuyển hướng đến trang lỗi 403 nếu không được phép.

### #460. Làm thế nào để xử lý đúng cách các lỗi xác thực (401, 403) trong các yêu cầu API của Nuxt?
**Mức độ:** `Senior`

Tạo một plugin $fetch với onResponseError để chặn các lỗi 401 (chưa xác thực) và 403 (không được phép). Với lỗi 401, hãy thử làm mới token rồi chuyển hướng đến login nếu thất bại. Với lỗi 403, chuyển hướng đến trang lỗi chuyên dụng. Sử dụng useError để hiển thị thông báo rõ ràng cho người dùng.

### #461. Ưu điểm và nhược điểm của social login (Google, GitHub, v.v.) so với xác thực email/password truyền thống là gì?
**Mức độ:** `Senior`

Ưu điểm: trải nghiệm người dùng đơn giản hơn, không cần quản lý mật khẩu, sự tin cậy vào các provider uy tín. Nhược điểm: phụ thuộc vào bên thứ ba, dữ liệu người dùng hạn chế, gặp vấn đề nếu tài khoản provider bị xóa, tuân thủ GDPR phức tạp hơn do chia sẻ dữ liệu.

### #462. Làm thế nào để triển khai hệ thống session phía server với Redis trong Nuxt?
**Mức độ:** `Senior`

Sử dụng một package như unstorage với driver Redis để lưu trữ các session. Tạo một plugin server quản lý các session bằng một cookie chứa session ID. Middleware xác minh session ID, lấy dữ liệu từ Redis và đưa thông tin người dùng vào context. Redis mang lại hiệu năng và khả năng mở rộng.

### #463. Làm thế nào để triển khai xác thực hai yếu tố (2FA) với TOTP trong Nuxt?
**Mức độ:** `Senior`

Sử dụng thư viện như otpauth hoặc speakeasy để tạo một TOTP secret ở phía server. Hiển thị một QR code có thể quét cho người dùng (Google Authenticator, Authy). Khi login, xác minh mã TOTP được nhập với secret được lưu trong cơ sở dữ liệu. Bật 2FA sẽ thay đổi luồng login để yêu cầu mã bổ sung.

### #464. Đâu là phương pháp tốt nhất để xử lý việc logout người dùng trong Nuxt với JWT?
**Mức độ:** `Senior`

Xóa cookie httpOnly chứa JWT ở phía server thông qua một route API /logout. Thêm JWT vào blacklist (Redis có thời hạn) để ngăn việc tái sử dụng trước khi hết hạn tự nhiên. Chuyển hướng đến trang login và dọn dẹp trạng thái client (Pinia stores). Điều này đảm bảo logout an toàn.

### #465. Những claims (dữ liệu) nào được khuyến nghị đưa vào một JWT cho ứng dụng Nuxt, và nên tránh những cái nào?
**Mức độ:** `Senior`

Bao gồm: user ID, roles, expiration (exp), issuer (iss), issued at (iat). Tránh: dữ liệu nhạy cảm (password hash, SSN), dữ liệu lớn (làm tăng kích thước JWT), dữ liệu thay đổi thường xuyên (cần tái tạo liên tục). JWT được ký nhưng không được mã hóa, do đó có thể đọc được ở phía client.

### #466. Tại sao và làm thế nào để triển khai rate limiting trên các route xác thực (login, register) trong Nuxt?
**Mức độ:** `Senior`

Rate limiting bảo vệ chống lại các cuộc tấn công brute force và credential stuffing. Sử dụng một server middleware với Redis để đếm số lần thử theo IP (ví dụ: 5 lần/15 phút). Tạm thời chặn các IP vượt ngưỡng. Kết hợp với CAPTCHA sau nhiều lần thất bại để tăng cường bảo vệ.

### #467. Xác thực bằng magic link (liên kết đăng nhập qua email) hoạt động như thế nào trong Nuxt?
**Mức độ:** `Senior`

Tạo một token duy nhất an toàn về mặt mật mã và lưu vào cơ sở dữ liệu kèm thời hạn hết hạn (15 phút). Gửi email chứa liên kết có token. Khi người dùng nhấp vào, xác minh token, tạo session/JWT và xóa token đã dùng. Phương pháp passwordless này cải thiện bảo mật và UX.

### #468. Nên áp dụng những biện pháp bảo mật nào cho các API routes xác thực trong Nuxt để tránh các lỗ hổng phổ biến?
**Mức độ:** `Senior`

Bắt buộc dùng HTTPS, xác thực dữ liệu đầu vào bằng Zod, băm password bằng bcrypt/argon2, triển khai rate limiting, thêm CSRF protection, ghi log các lần thử thất bại, dùng cookie httpOnly/Secure/SameSite và tránh các thông báo lỗi tiết lộ quá nhiều thông tin (email có tồn tại hay không).

### #469. Làm thế nào để xử lý xác thực khi một ứng dụng Nuxt giao tiếp với nhiều API bên ngoài yêu cầu các token khác nhau?
**Mức độ:** `Senior`

Lưu token của các API bên ngoài ở phía máy chủ (biến môi trường, secrets manager). Tạo một API proxy trong Nuxt (server/api) để thêm token phù hợp theo từng đích đến. Dùng mẫu service layer để trừu tượng hóa các lệnh gọi API. Tự động làm mới token bằng refresh token nếu có.
