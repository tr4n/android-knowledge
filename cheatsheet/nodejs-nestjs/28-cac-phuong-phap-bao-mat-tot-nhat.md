# 28. Các phương pháp bảo mật tốt nhất

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 25
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#589** (`Senior`) — Helmet là gì trong ngữ cảnh của NestJS?
- **#590** (`Senior`) — Vai trò chính của CORS trong một API là gì?
- **#591** (`Senior`) — Cách tiếp cận tốt nhất để bảo vệ một API khỏi các cuộc tấn công brute force là gì?
- **#592** (`Senior`) — Tấn công XSS (Cross-Site Scripting) là gì?
- **#593** (`Senior`) — Làm thế nào để bảo vệ một ứng dụng NestJS chống lại SQL injection?
- **#594** (`Senior`) — Sự khác biệt giữa CORS và CSRF là gì?
- **#595** (`Senior`) — Tại sao nên sử dụng HTTPS thay vì HTTP trong môi trường production?
- **#596** (`Senior`) — Làm thế nào để lưu trữ các secret (API keys, DB passwords) trong một ứng dụng NestJS ở môi trường production?
- **#597** (`Senior`) — Tấn công CSRF là gì và làm thế nào để bảo vệ chống lại nó?
- **#598** (`Senior`) — Nên sử dụng thuật toán hashing nào để lưu trữ mật khẩu?
- **#599** (`Senior`) — Header Content-Security-Policy (CSP) là gì?
- **#600** (`Senior`) — Làm thế nào để xác thực và làm sạch input của người dùng trong NestJS?
- **#601** (`Senior`) — Nguyên tắc đặc quyền tối thiểu trong bảo mật là gì?
- **#602** (`Senior`) — Tại sao nên cấu hình cookie với thuộc tính HttpOnly?
- **#603** (`Senior`) — Làm thế nào để triển khai rate limiting trong NestJS?
- **#604** (`Senior`) — OS command injection là gì và làm thế nào để phòng chống nó?
- **#605** (`Senior`) — Phương pháp tốt nhất để quản lý việc hết hạn của token JWT là gì?
- **#606** (`Senior`) — Tại sao nên tránh ghi log thông tin nhạy cảm?
- **#607** (`Senior`) — Header X-Frame-Options là gì và nó ngăn chặn rủi ro nào?
- **#608** (`Senior`) — Làm thế nào để bảo mật các dependency npm trong một dự án NestJS?
- **#609** (`Senior`) — Timing attack là gì và làm thế nào để phòng chống nó?
- **#610** (`Senior`) — Làm thế nào để triển khai chính sách mật khẩu an toàn?
- **#611** (`Senior`) — Nguyên tắc phòng thủ theo chiều sâu (defense in depth) là gì?
- **#612** (`Senior`) — Làm thế nào để bảo mật các endpoint tải lên tệp?
- **#613** (`Senior`) — Cách tiếp cận tốt nhất để quản lý token API bên ngoài (third-party APIs) là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #589. Helmet là gì trong ngữ cảnh của NestJS?
**Mức độ:** `Senior`

Helmet là một middleware tự động cấu hình các header bảo mật HTTP để bảo vệ ứng dụng khỏi các lỗ hổng phổ biến. Nó kích hoạt các header như X-Frame-Options, Content-Security-Policy, X-Content-Type-Options để ngăn chặn XSS, clickjacking và MIME sniffing. Helmet là một phương pháp tốt nhất thiết yếu trong môi trường production để tăng cường bề mặt bảo mật.

### #590. Vai trò chính của CORS trong một API là gì?
**Mức độ:** `Senior`

CORS (Cross-Origin Resource Sharing) kiểm soát những domain bên ngoài nào có thể truy cập tài nguyên của API. Nếu không cấu hình CORS, trình duyệt sẽ chặn các request đến từ những domain khác vì lý do bảo mật. Cấu hình CORS đúng cách giúp tránh lỗi truy cập trong khi vẫn duy trì bảo mật. Hãy dùng whitelist các origin được phép thay vì cho phép tất cả domain bằng wildcard.

### #591. Cách tiếp cận tốt nhất để bảo vệ một API khỏi các cuộc tấn công brute force là gì?
**Mức độ:** `Senior`

Rate limiting giới hạn số lượng request theo mỗi IP hoặc người dùng trong một khoảng thời gian nhất định, ngăn chặn các cuộc tấn công brute force tự động. Các package như throttler-module trong NestJS cho phép dễ dàng cấu hình giới hạn toàn cục hoặc theo từng endpoint. Hãy kết hợp rate limiting với các chiến lược tăng dần (thời gian chặn tạm thời tăng lên) và CAPTCHA cho các endpoint nhạy cảm. Rate limiting cũng bảo vệ chống lại tấn công từ chối dịch vụ (DoS).

### #592. Tấn công XSS (Cross-Site Scripting) là gì?
**Mức độ:** `Senior`

Tấn công XSS bao gồm việc chèn mã JavaScript độc hại vào một trang web, mã này sẽ được thực thi trên trình duyệt của người dùng. Điều này cho phép đánh cắp cookie, token hoặc dữ liệu nhạy cảm. Việc bảo vệ đòi hỏi xác thực đầu vào nghiêm ngặt, escape đầu ra, các header Content-Security-Policy và tránh dùng innerHTML. Hãy sử dụng các framework hiện đại như React vốn tự động escape nội dung.

### #593. Làm thế nào để bảo vệ một ứng dụng NestJS chống lại SQL injection?
**Mức độ:** `Senior`

Sử dụng một ORM như TypeORM hoặc Prisma tự động tham số hóa các truy vấn SQL giúp ngăn chặn injection. Các ORM escape các ký tự đặc biệt và sử dụng prepared statements. Tránh xây dựng truy vấn SQL thủ công bằng cách nối chuỗi. Đồng thời validate đầu vào với class-validator để phòng thủ theo chiều sâu. Không bao giờ tin tưởng dữ liệu người dùng.

### #594. Sự khác biệt giữa CORS và CSRF là gì?
**Mức độ:** `Senior`

CORS quản lý quyền của các yêu cầu cross-origin ở phía trình duyệt, xác định những domain bên ngoài nào có thể truy cập tài nguyên. CSRF (Cross-Site Request Forgery) là một cuộc tấn công trong đó một trang web độc hại gửi các yêu cầu trái phép thay mặt cho một người dùng đã xác thực. CORS không bảo vệ chống lại CSRF. Bảo vệ CSRF cần các token CSRF, cookie SameSite và xác minh origin. Cả hai cơ chế đều bổ sung cho nhau.

### #595. Tại sao nên sử dụng HTTPS thay vì HTTP trong môi trường production?
**Mức độ:** `Senior`

HTTPS mã hóa tất cả các giao tiếp giữa client và server bằng TLS/SSL, ngăn chặn việc đánh chặn dữ liệu nhạy cảm (mật khẩu, token, dữ liệu cá nhân). Nếu không có HTTPS, dữ liệu được truyền dưới dạng văn bản thuần và có thể bị bên thứ ba đọc. HTTPS cũng ngăn chặn các cuộc tấn công man-in-the-middle và đảm bảo tính xác thực của server. HTTPS là bắt buộc đối với cookie bảo mật và một số API hiện đại.

### #596. Làm thế nào để lưu trữ các secret (API keys, DB passwords) trong một ứng dụng NestJS ở môi trường production?
**Mức độ:** `Senior`

Sử dụng một secrets manager như AWS Secrets Manager, HashiCorp Vault hoặc Azure Key Vault thay vì biến môi trường trong môi trường production. Không bao giờ commit secret vào Git. Trong môi trường phát triển, sử dụng các file .env với .gitignore. Các secrets manager cung cấp tính năng xoay vòng tự động, audit log, mã hóa khi lưu trữ và kiểm soát truy cập chi tiết. Tránh ghi log secret và che chúng trong các error trace.

### #597. Tấn công CSRF là gì và làm thế nào để bảo vệ chống lại nó?
**Mức độ:** `Senior`

CSRF (Cross-Site Request Forgery) khai thác sự tin tưởng của một trang web đối với người dùng đã xác thực bằng cách gửi các yêu cầu độc hại từ một trang web khác. Bảo vệ: sử dụng các token CSRF được đồng bộ hóa, cấu hình cookie với SameSite=Strict hoặc Lax, xác minh origin hoặc referer của yêu cầu. Đối với các REST API stateless dùng JWT, CSRF ít nghiêm trọng hơn nếu token nằm trong Authorization header (không phải trong cookie).

### #598. Nên sử dụng thuật toán hashing nào để lưu trữ mật khẩu?
**Mức độ:** `Senior`

Sử dụng bcrypt hoặc Argon2, được thiết kế chuyên biệt để hash mật khẩu với salting tự động và chi phí tính toán có thể điều chỉnh. Không bao giờ sử dụng MD5 hoặc SHA-256 vì chúng quá nhanh và dễ bị tấn công rainbow table. bcrypt tích hợp một salt duy nhất cho mỗi mật khẩu và một hệ số chi phí (rounds) làm chậm các nỗ lực bẻ khóa. Tăng hệ số chi phí theo sức mạnh của máy móc.

### #599. Header Content-Security-Policy (CSP) là gì?
**Mức độ:** `Senior`

CSP định nghĩa các nguồn nội dung được phép (scripts, styles, hình ảnh, v.v.) để ngăn chặn các cuộc tấn công XSS. Nó cho phép chỉ định whitelist các domain, chặn JavaScript inline và yêu cầu HTTPS. Ví dụ, script-src 'self' chỉ cho phép scripts từ cùng một domain. CSP cung cấp phòng thủ theo chiều sâu ngay cả khi tồn tại lỗ hổng XSS. Sử dụng chế độ report-only để kiểm thử trước khi triển khai.

### #600. Làm thế nào để xác thực và làm sạch input của người dùng trong NestJS?
**Mức độ:** `Senior`

Sử dụng class-validator với ValidationPipe để tự động xác thực các DTO. Định nghĩa các ràng buộc nghiêm ngặt (IsString, IsEmail, MaxLength, IsEnum, v.v.) trên mỗi thuộc tính. Để làm sạch, sử dụng class-transformer để chuyển đổi dữ liệu và loại bỏ các thuộc tính không được phép với whitelist: true và forbidNonWhitelisted: true. Kết hợp với regex để lọc các ký tự nguy hiểm. Xác thực ở backend ngay cả khi đã có xác thực ở frontend.

### #601. Nguyên tắc đặc quyền tối thiểu trong bảo mật là gì?
**Mức độ:** `Senior`

Nguyên tắc đặc quyền tối thiểu bao gồm việc chỉ cấp các quyền tối thiểu cần thiết cho mỗi người dùng, dịch vụ hoặc tiến trình để hoàn thành nhiệm vụ của nó. Việc giới hạn quyền truy cập làm giảm bề mặt tấn công và tác động của một sự xâm phạm. Ví dụ, một dịch vụ đọc không nên có quyền ghi trên cơ sở dữ liệu. Áp dụng nguyên tắc này cho các tài khoản cơ sở dữ liệu, vai trò người dùng và quyền truy cập tệp.

### #602. Tại sao nên cấu hình cookie với thuộc tính HttpOnly?
**Mức độ:** `Senior`

HttpOnly ngăn chặn việc truy cập cookie thông qua JavaScript phía client (document.cookie), bảo vệ khỏi việc đánh cắp token bằng XSS. Nếu kẻ tấn công chèn JavaScript độc hại, chúng cũng không thể đọc được các cookie HttpOnly. Hãy kết hợp với Secure (chỉ HTTPS) và SameSite=Strict (bảo vệ CSRF). HttpOnly là yếu tố thiết yếu cho các cookie xác thực chứa session token hoặc refresh token.

### #603. Làm thế nào để triển khai rate limiting trong NestJS?
**Mức độ:** `Senior`

Sử dụng gói @nestjs/throttler cung cấp một module và guard để giới hạn request. Cấu hình toàn cục với ThrottlerModule.forRoot bằng ttl (thời lượng tính bằng giây) và limit (số lượng request). Áp dụng ThrottlerGuard toàn cục hoặc theo từng endpoint với @UseGuards. Tùy chỉnh giới hạn theo từng endpoint với decorator @Throttle. Lưu bộ đếm trong Redis cho các triển khai nhiều instance.

### #604. OS command injection là gì và làm thế nào để phòng chống nó?
**Mức độ:** `Senior`

OS command injection khai thác các ứng dụng thực thi lệnh shell với input người dùng chưa được kiểm tra, cho phép thực thi lệnh tùy ý. Phòng chống: tránh dùng child_process.exec với input người dùng, ưu tiên execFile với các tham số được tham số hóa, kiểm tra nghiêm ngặt input bằng whitelist. Không bao giờ xây dựng lệnh bằng cách nối chuỗi. Sử dụng các thư viện chuyên dụng thay vì lệnh shell khi có thể.

### #605. Phương pháp tốt nhất để quản lý việc hết hạn của token JWT là gì?
**Mức độ:** `Senior`

Sử dụng access token có thời gian sống ngắn (15 phút) kết hợp với refresh token có thời gian sống dài (7-30 ngày) được lưu trong cookie HttpOnly. Access token ngắn giúp hạn chế rủi ro trong trường hợp bị đánh cắp. Refresh token cho phép làm mới access token mà không cần yêu cầu lại thông tin đăng nhập. Triển khai cơ chế xoay vòng refresh token và vô hiệu hóa chúng ở phía server trong cơ sở dữ liệu hoặc Redis. Phát hiện việc tái sử dụng refresh token đáng ngờ.

### #606. Tại sao nên tránh ghi log thông tin nhạy cảm?
**Mức độ:** `Senior`

Việc ghi log dữ liệu nhạy cảm (mật khẩu, token, số thẻ, PII) sẽ phơi bày thông tin này cho kẻ tấn công truy cập được vào log. Log thường được lưu trữ lâu dài, chia sẻ rộng rãi và có thể rò rỉ qua các công cụ monitoring. Hãy triển khai cơ chế tự động che (masking) các pattern nhạy cảm trong log. Chỉ ghi log các ID và metadata không nhạy cảm. Mã hóa log khi truyền và khi lưu trữ.

### #607. Header X-Frame-Options là gì và nó ngăn chặn rủi ro nào?
**Mức độ:** `Senior`

X-Frame-Options ngăn ứng dụng được tải bên trong một iframe, bảo vệ chống lại các cuộc tấn công clickjacking. Các giá trị là DENY (không bao giờ trong iframe), SAMEORIGIN (chỉ trên cùng domain) hoặc ALLOW-FROM (một domain cụ thể). Clickjacking phủ các phần tử vô hình lên trên để đánh lừa người dùng nhấp vào các hành động không mong muốn. Helmet tự động cấu hình header này. Giải pháp thay thế hiện đại: Content-Security-Policy frame-ancestors.

### #608. Làm thế nào để bảo mật các dependency npm trong một dự án NestJS?
**Mức độ:** `Senior`

Thường xuyên audit bằng npm audit hoặc yarn audit để phát hiện các lỗ hổng đã biết. Dùng npm audit fix để vá tự động. Giữ các dependency được cập nhật bằng renovate hoặc dependabot. Tránh các package không được bảo trì hoặc đáng ngờ. Dùng package-lock.json hoặc yarn.lock để cố định các phiên bản chính xác. Quét bằng Snyk hoặc GitHub Advanced Security. Kiểm tra giấy phép và hạn chế các dependency bắc cầu.

### #609. Timing attack là gì và làm thế nào để phòng chống nó?
**Mức độ:** `Senior`

Timing attack phân tích sự khác biệt về thời gian phản hồi để suy ra thông tin bí mật, chẳng hạn như đoán mật khẩu theo từng ký tự. Cách phòng chống: dùng các phép so sánh thời gian không đổi (crypto.timingSafeEqual) để so sánh token hoặc hash. Tránh các nhánh điều kiện làm lộ trạng thái so sánh. Các thư viện hashing hiện đại như bcrypt đã tích hợp sẵn cơ chế bảo vệ này. Thêm rate limiting để làm phức tạp việc phân tích thống kê.

### #610. Làm thế nào để triển khai chính sách mật khẩu an toàn?
**Mức độ:** `Senior`

Bắt buộc độ dài tối thiểu 12 ký tự (quan trọng hơn độ phức tạp). Kiểm tra đối chiếu với các từ điển mật khẩu đã bị lộ (Have I Been Pwned API). Tránh các yêu cầu độ phức tạp quá mức khiến người dùng tạo ra các mẫu dễ đoán. Triển khai bộ đếm số lần thử thất bại với chặn lũy tiến. Chỉ buộc thay đổi khi bị lộ. Cho phép trình quản lý mật khẩu và passphrase.

### #611. Nguyên tắc phòng thủ theo chiều sâu (defense in depth) là gì?
**Mức độ:** `Senior`

Phòng thủ theo chiều sâu bao gồm việc xếp chồng nhiều lớp bảo mật độc lập để nếu một lớp thất bại, các lớp khác vẫn tiếp tục bảo vệ. Ví dụ: xác thực đầu vào + tham số hóa SQL + nguyên tắc đặc quyền tối thiểu + monitoring + rate limiting + WAF. Mỗi lớp giảm rủi ro tổng thể. Đừng bao giờ dựa vào một biện pháp bảo mật duy nhất. Áp dụng nguyên tắc này ở mọi cấp độ: mạng, ứng dụng, dữ liệu, mã.

### #612. Làm thế nào để bảo mật các endpoint tải lên tệp?
**Mức độ:** `Senior`

Xác thực loại MIME thực sự của tệp (không chỉ phần mở rộng), giới hạn kích thước tối đa, quét bằng phần mềm diệt virus, lưu trữ bên ngoài web root với tên ngẫu nhiên, kiểm tra nội dung để phát hiện payload độc hại. Đừng bao giờ thực thi hoặc phục vụ trực tiếp các tệp được tải lên. Sử dụng kho lưu trữ chuyên dụng như S3 với policy hạn chế. Triển khai rate limiting trên các lượt tải lên. Từ chối các tệp thực thi và script nguy hiểm.

### #613. Cách tiếp cận tốt nhất để quản lý token API bên ngoài (third-party APIs) là gì?
**Mức độ:** `Senior`

Lưu trữ token API bên ngoài trong một secrets manager (AWS Secrets Manager, Vault) với xoay vòng tự động. Đừng bao giờ để lộ các token này ở phía client hoặc trong log. Triển khai một dịch vụ backend làm proxy cho các yêu cầu đến API bên ngoài. Sử dụng scope tối thiểu và token theo từng môi trường. Giám sát việc sử dụng để phát hiện lạm dụng. Triển khai phương án dự phòng trong trường hợp bị thu hồi. Lập tài liệu cho quy trình xoay vòng khẩn cấp.
