# 28. Security Best Practices

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#559** (`Senior`) — Bảo vệ CSRF trong Laravel là gì?
- **#560** (`Senior`) — Laravel ngăn chặn các cuộc tấn công XSS theo mặc định như thế nào?
- **#561** (`Senior`) — Vai trò của thuộc tính $fillable trong một model Eloquent là gì?
- **#562** (`Senior`) — Nên dùng phương thức nào để hash mật khẩu trong Laravel?
- **#563** (`Senior`) — Laravel bảo vệ chống lại SQL injection như thế nào?
- **#564** (`Senior`) — Sự khác biệt giữa Hash::make() và Crypt::encrypt() là gì?
- **#565** (`Senior`) — Làm thế nào để bật rate limiting trên một route?
- **#566** (`Senior`) — Tại sao Laravel loại trừ các route API khỏi bảo vệ CSRF theo mặc định?
- **#567** (`Senior`) — Nên dùng thuộc tính Eloquent nào để ẩn các thuộc tính nhạy cảm trong phản hồi JSON?
- **#568** (`Senior`) — Làm thế nào để xác minh một mật khẩu đã hash một cách an toàn?
- **#569** (`Senior`) — Nguy cơ khi dùng $guarded = [] trong một model Eloquent là gì?
- **#570** (`Senior`) — Laravel tạo và lưu trữ token CSRF như thế nào?
- **#571** (`Senior`) — Thực hành tốt nhất để lưu trữ các khóa API của bên thứ ba là gì?
- **#572** (`Senior`) — Laravel xử lý việc tái tạo phiên sau khi xác thực như thế nào?
- **#573** (`Senior`) — Laravel sử dụng middleware nào để giới hạn các lần thử đăng nhập?
- **#574** (`Senior`) — Làm thế nào để ngăn các cuộc tấn công XSS khi hiển thị nội dung HTML phong phú do người dùng cung cấp?
- **#575** (`Senior`) — Sự khác biệt giữa bcrypt và argon2 trong việc hash mật khẩu là gì?
- **#576** (`Senior`) — Làm thế nào để bảo mật cookie phiên trong Laravel?
- **#577** (`Senior`) — Rủi ro bảo mật với DB::raw() là gì và làm thế nào để giảm thiểu?
- **#578** (`Senior`) — Laravel bảo vệ chống lại các cuộc tấn công timing khi so sánh token như thế nào?
- **#579** (`Senior`) — Cấu hình header HTTP nào cải thiện bảo mật trong Laravel?
- **#580** (`Senior`) — Làm thế nào để triển khai một chính sách CORS an toàn cho một API Laravel?

---

## Câu hỏi & Câu trả lời nhanh

### #559. Bảo vệ CSRF trong Laravel là gì?
**Mức độ:** `Senior`

Bảo vệ CSRF (Cross-Site Request Forgery) ngăn chặn các cuộc tấn công yêu cầu liên trang bằng cách xác thực một token duy nhất cho mỗi phiên. Laravel tự động tạo token này và xác minh nó trên tất cả các yêu cầu POST, PUT, PATCH, DELETE. Các route API được miễn trừ vì chúng thường dùng xác thực stateless dựa trên token.

### #560. Laravel ngăn chặn các cuộc tấn công XSS theo mặc định như thế nào?
**Mức độ:** `Senior`

Laravel tự động escape tất cả các biến được hiển thị qua cú pháp Blade {{ $variable }}. Việc escape này chuyển đổi các ký tự HTML đặc biệt thành entity, ngăn chặn việc thực thi script độc hại. Để hiển thị HTML thô, bạn phải dùng rõ ràng {!! $variable !!}, buộc lập trình viên đưa ra lựa chọn có ý thức.

### #561. Vai trò của thuộc tính $fillable trong một model Eloquent là gì?
**Mức độ:** `Senior`

Thuộc tính $fillable định nghĩa danh sách trắng các thuộc tính có thể được gán hàng loạt qua create() hoặc update(). Điều này bảo vệ chống lại các cuộc tấn công mass assignment, nơi người dùng độc hại có thể sửa đổi các trường nhạy cảm như is_admin hoặc role_id. Giải pháp thay thế là $guarded, định nghĩa danh sách đen các trường được bảo vệ.

### #562. Nên dùng phương thức nào để hash mật khẩu trong Laravel?
**Mức độ:** `Senior`

Phương thức Hash::make() sử dụng bcrypt theo mặc định để hash mật khẩu một cách an toàn. Khác với md5() hoặc sha1() vốn nhanh và dễ bị tấn công brute-force, bcrypt cố ý chậm và bao gồm một salt ngẫu nhiên. Laravel cũng cho phép dùng argon2 qua cấu hình để tăng cường bảo mật.

### #563. Laravel bảo vệ chống lại SQL injection như thế nào?
**Mức độ:** `Senior`

Laravel sử dụng PDO với prepared statement tách SQL khỏi dữ liệu. Các giá trị được bind dưới dạng tham số thay vì nối vào câu truy vấn, ngăn chặn việc tiêm mã SQL độc hại. Query Builder và Eloquent tự động áp dụng cơ chế này, khiến SQL injection gần như không thể xảy ra trừ khi sử dụng DB::raw() một cách bất cẩn.

### #564. Sự khác biệt giữa Hash::make() và Crypt::encrypt() là gì?
**Mức độ:** `Senior`

Hash::make() tạo ra một hash một chiều không thể đảo ngược, lý tưởng cho mật khẩu vì không thể khôi phục giá trị gốc. Crypt::encrypt() thực hiện mã hóa có thể đảo ngược, cho phép giải mã dữ liệu bằng Crypt::decrypt(), hữu ích cho dữ liệu nhạy cảm cần đọc được như số thẻ tín dụng hoặc API token.

### #565. Làm thế nào để bật rate limiting trên một route?
**Mức độ:** `Senior`

Middleware throttle giới hạn số lượng yêu cầu mỗi phút, bảo vệ chống lại các cuộc tấn công brute-force và spam. Cú pháp throttle:60,1 cho phép 60 yêu cầu mỗi phút. Laravel lưu các lần thử trong cache và trả về lỗi 429 Too Many Requests khi vượt quá giới hạn. Các limiter tùy chỉnh có thể được định nghĩa trong RouteServiceProvider.

### #566. Tại sao Laravel loại trừ các route API khỏi bảo vệ CSRF theo mặc định?
**Mức độ:** `Senior`

API thường sử dụng xác thực stateless dựa trên token (Bearer, Sanctum, Passport) thay vì phiên dựa trên cookie. Bảo vệ CSRF được thiết kế cho các cuộc tấn công khai thác cookie phiên, nên không cần thiết cho API. Ngoài ra, việc yêu cầu token CSRF sẽ làm phức tạp việc tích hợp với các client bên thứ ba như ứng dụng di động hoặc dịch vụ bên ngoài.

### #567. Nên dùng thuộc tính Eloquent nào để ẩn các thuộc tính nhạy cảm trong phản hồi JSON?
**Mức độ:** `Senior`

Thuộc tính $hidden định nghĩa các thuộc tính không bao giờ được xuất hiện khi serialize sang JSON hoặc array. Thường được dùng cho password, remember_token, api_secret. Ngược lại có $visible định nghĩa danh sách trắng. Điều này ngăn rò rỉ dữ liệu nhạy cảm khi trả về model trong API.

### #568. Làm thế nào để xác minh một mật khẩu đã hash một cách an toàn?
**Mức độ:** `Senior`

Hash::check($plainText, $hashedPassword) so sánh an toàn mật khẩu dạng văn bản thuần với hash đã lưu. Phương thức này dùng so sánh thời gian không đổi để ngăn các cuộc tấn công timing. Nó tự động trích xuất salt từ hash và áp dụng cùng thuật toán (bcrypt/argon2) đã dùng khi hash ban đầu.

### #569. Nguy cơ khi dùng $guarded = [] trong một model Eloquent là gì?
**Mức độ:** `Senior`

Đặt $guarded là một mảng rỗng sẽ vô hiệu hóa hoàn toàn bảo vệ mass assignment, cho phép bất kỳ thuộc tính nào bị sửa đổi qua create() hoặc update(). Kẻ tấn công khi đó có thể truyền is_admin=1 hoặc role_id=1 trong một yêu cầu để tự cấp quyền cho mình. Luôn dùng $fillable làm danh sách trắng, hoặc $guarded với các trường nhạy cảm.

### #570. Laravel tạo và lưu trữ token CSRF như thế nào?
**Mức độ:** `Senior`

Laravel tạo một token CSRF ngẫu nhiên duy nhất cho mỗi phiên người dùng và lưu nó trong phiên. Token có thể truy cập qua csrf_token() hoặc directive Blade @csrf vốn tạo một trường ẩn. Trên mỗi yêu cầu POST/PUT/PATCH/DELETE, middleware VerifyCsrfToken so sánh token được gửi với token trong phiên để xác thực nguồn gốc yêu cầu.

### #571. Thực hành tốt nhất để lưu trữ các khóa API của bên thứ ba là gì?
**Mức độ:** `Senior`

Khóa API nên được lưu trong tệp .env và không bao giờ commit vào mã nguồn. Laravel tự động nạp các biến này qua config() hoặc env(). Để tăng cường bảo mật trong môi trường production, nên mã hóa chúng bằng Crypt::encrypt() trước khi lưu vào cơ sở dữ liệu hoặc dùng các trình quản lý secret như AWS Secrets Manager hoặc HashiCorp Vault.

### #572. Laravel xử lý việc tái tạo phiên sau khi xác thực như thế nào?
**Mức độ:** `Senior`

Trong quá trình xác thực, Laravel tự động gọi $request->session()->regenerate() để tạo một session ID mới. Điều này ngăn các cuộc tấn công session fixation, nơi kẻ tấn công buộc người dùng sử dụng một session ID đã biết. Việc tái tạo làm vô hiệu ID cũ trong khi vẫn giữ dữ liệu phiên, bảo vệ chống lại việc chiếm đoạt phiên (session hijacking).

### #573. Laravel sử dụng middleware nào để giới hạn các lần thử đăng nhập?
**Mức độ:** `Senior`

Trait ThrottlesLogins (được dùng trong các controller xác thực) tự động áp dụng rate limiting theo IP và email. Mặc định sau 5 lần thử thất bại, người dùng bị chặn trong 1 phút. Cơ chế này dùng cache để lưu các lần thử và bảo vệ chống lại các cuộc tấn công brute-force trên biểu mẫu đăng nhập mà không cần cấu hình bổ sung.

### #574. Làm thế nào để ngăn các cuộc tấn công XSS khi hiển thị nội dung HTML phong phú do người dùng cung cấp?
**Mức độ:** `Senior`

Đối với nội dung HTML phong phú (trình soạn thảo WYSIWYG), cần dùng một thư viện sanitization như HTMLPurifier để lọc các thẻ và thuộc tính nguy hiểm trong khi vẫn giữ định dạng hợp lệ. Chỉ escape bằng {{ }} sẽ phá hỏng HTML, còn {!! !!} không sanitization sẽ khiến dễ bị XSS. Sanitization nên được áp dụng trước khi lưu trữ và lý tưởng là cả khi hiển thị để phòng thủ theo chiều sâu.

### #575. Sự khác biệt giữa bcrypt và argon2 trong việc hash mật khẩu là gì?
**Mức độ:** `Senior`

Bcrypt là thuật toán mặc định của Laravel, đã được kiểm chứng và được hỗ trợ rộng rãi. Argon2 mới hơn và đã thắng Password Hashing Competition năm 2015, mang lại khả năng chống lại các cuộc tấn công GPU và ASIC tốt hơn nhờ sử dụng bộ nhớ chuyên sâu. Laravel hỗ trợ cả hai qua cấu hình trong config/hashing.php. Argon2 được khuyến nghị cho các dự án mới nếu có PHP 7.2+.

### #576. Làm thế nào để bảo mật cookie phiên trong Laravel?
**Mức độ:** `Senior`

Trong config/session.php có một số tùy chọn quan trọng: secure=true buộc chỉ dùng HTTPS, http_only=true ngăn truy cập từ JavaScript (bảo vệ XSS), same_site='lax' hoặc 'strict' ngăn các cuộc tấn công CSRF. Trong production, luôn bật secure và http_only. Cờ same_site='strict' cung cấp khả năng bảo vệ tốt nhất nhưng có thể làm hỏng các liên kết bên ngoài; 'lax' là một sự thỏa hiệp tốt.

### #577. Rủi ro bảo mật với DB::raw() là gì và làm thế nào để giảm thiểu?
**Mức độ:** `Senior`

DB::raw() chèn SQL thô mà không escape tự động, mở đường cho SQL injection nếu dữ liệu người dùng được nối vào. Để giảm thiểu rủi ro này, không bao giờ nối trực tiếp dữ liệu người dùng vào DB::raw(). Thay vào đó, dùng binding với whereRaw() hoặc selectRaw() vốn chấp nhận tham số được bind: whereRaw('price > ?', [$value]). Luôn ưu tiên Query Builder thông thường khi có thể.

### #578. Laravel bảo vệ chống lại các cuộc tấn công timing khi so sánh token như thế nào?
**Mức độ:** `Senior`

Laravel sử dụng hash_equals() cho việc so sánh các token nhạy cảm như CSRF hoặc API token. Hàm PHP này thực hiện so sánh thời gian không đổi, mất cùng một khoảng thời gian bất kể các chuỗi có khớp hay không. Điều này ngăn kẻ tấn công đoán token từng ký tự bằng cách đo thời gian phản hồi. Toán tử === tiêu chuẩn dễ bị tấn công vì nó trả về ngay khi phát hiện khác biệt đầu tiên.

### #579. Cấu hình header HTTP nào cải thiện bảo mật trong Laravel?
**Mức độ:** `Senior`

Một số header bảo mật quan trọng nên được cấu hình qua middleware: X-Frame-Options: SAMEORIGIN ngăn clickjacking, X-Content-Type-Options: nosniff ngăn MIME sniffing, X-XSS-Protection: 1; mode=block bật bảo vệ XSS của trình duyệt, và Content-Security-Policy kiểm soát các nguồn nội dung được phép. Laravel không bật chúng theo mặc định; bạn phải tạo middleware hoặc dùng một package như spatie/laravel-csp.

### #580. Làm thế nào để triển khai một chính sách CORS an toàn cho một API Laravel?
**Mức độ:** `Senior`

Sử dụng package fruitcake/laravel-cors hoặc middleware CORS gốc của Laravel 11+. Cấu hình trong config/cors.php các domain được phép qua allowed_origins (không bao giờ dùng '*' trong production), các phương thức HTTP qua allowed_methods và các header qua allowed_headers. Chỉ bật supports_credentials khi cần thiết vì nó cấm dùng '*'. Luôn giới hạn ở các domain thực sự cần thiết để giảm bề mặt tấn công.
