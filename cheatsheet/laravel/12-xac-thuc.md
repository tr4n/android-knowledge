# 12. Xác thực

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#231** (`Mid-level`) — Guard trong Laravel là gì?
- **#232** (`Mid-level`) — Vai trò chính của middleware 'auth' trong Laravel là gì?
- **#233** (`Mid-level`) — Sự khác biệt giữa Hash::make() và bcrypt() trong Laravel là gì?
- **#234** (`Mid-level`) — Vai trò của 'remember_token' trong Laravel là gì?
- **#235** (`Mid-level`) — Laravel Breeze là gì?
- **#236** (`Mid-level`) — Quy trình xác minh email trong ứng dụng Laravel sử dụng Breeze là gì?
- **#237** (`Mid-level`) — Làm thế nào để triển khai đặt lại mật khẩu an toàn trong Laravel?
- **#238** (`Mid-level`) — Trong Laravel Breeze, lợi ích của việc sử dụng middleware 'verified' là gì?
- **#239** (`Mid-level`) — Đâu là best practice để xác thực thông tin đăng nhập trong Laravel?
- **#240** (`Mid-level`) — Vai trò của cột 'email_verified_at' trong bảng 'users' là gì?
- **#241** (`Mid-level`) — Làm thế nào để kết hợp nhiều guard nhằm quản lý các loại người dùng khác nhau trong cùng một ứng dụng?
- **#242** (`Mid-level`) — Tùy chọn 'remember' trong phương thức Auth::attempt() có tác động gì?
- **#243** (`Mid-level`) — Khi nào nên dùng guard 'api' thay vì guard 'web' trong Laravel?
- **#244** (`Mid-level`) — Làm thế nào để triển khai xác thực hai yếu tố (2FA) trong Laravel?
- **#245** (`Mid-level`) — Sự khác biệt giữa Auth::login() và Auth::attempt() trong Laravel là gì?
- **#246** (`Mid-level`) — Làm thế nào để bảo mật các route API bằng xác thực token trong Laravel?
- **#247** (`Mid-level`) — Rủi ro bảo mật là gì nếu session ID không được tạo lại sau khi đăng nhập?
- **#248** (`Mid-level`) — Làm thế nào để triển khai session timeout tùy chỉnh trong Laravel?
- **#249** (`Mid-level`) — Đâu là cách tiếp cận tốt nhất để quản lý quyền sau khi xác thực trong Laravel?
- **#250** (`Mid-level`) — Làm thế nào để ngăn chặn các cuộc tấn công brute force trên form đăng nhập trong Laravel?

---

## Câu hỏi & Câu trả lời nhanh

### #231. Guard trong Laravel là gì?
**Mức độ:** `Mid-level`

Một guard định nghĩa cơ chế xác thực được dùng để xác minh danh tính người dùng. Laravel cung cấp mặc định guard 'web' cho session và guard 'api' cho token. Các guard cho phép quản lý đồng thời nhiều loại xác thực khác nhau và cấu hình cách người dùng được xác thực trong mỗi request.

### #232. Vai trò chính của middleware 'auth' trong Laravel là gì?
**Mức độ:** `Mid-level`

Middleware 'auth' kiểm tra rằng người dùng hiện tại đã được xác thực trước khi truy cập một route. Nếu người dùng chưa được xác thực, họ sẽ được chuyển hướng đến trang đăng nhập. Middleware này rất cần thiết để bảo vệ các route yêu cầu xác thực và đảm bảo chỉ những người dùng đã đăng nhập mới truy cập được.

### #233. Sự khác biệt giữa Hash::make() và bcrypt() trong Laravel là gì?
**Mức độ:** `Mid-level`

Hash::make() là abstraction được Laravel khuyến nghị để hashing mật khẩu, trong khi bcrypt() là một hàm cụ thể. Hash::make() sử dụng bcrypt theo mặc định nhưng cho phép thay đổi thuật toán hashing trong cấu hình (argon2id, bcrypt). Sử dụng Hash::make() được coi là best practice vì nó mang lại nhiều linh hoạt và khả năng kiểm soát hơn đối với cơ chế hashing.

### #234. Vai trò của 'remember_token' trong Laravel là gì?
**Mức độ:** `Mid-level`

remember_token được dùng để triển khai tính năng 'Remember me'. Khi người dùng chọn tùy chọn này, một token được tạo ra và lưu trong cơ sở dữ liệu cùng một cookie tồn tại lâu dài. Trong các request tiếp theo, token này cho phép xác thực lại người dùng mà không cần đăng nhập lại. Cách tiếp cận này cải thiện trải nghiệm người dùng trong khi vẫn đảm bảo bảo mật.

### #235. Laravel Breeze là gì?
**Mức độ:** `Mid-level`

Laravel Breeze là một package tối giản và nhẹ cung cấp triển khai xác thực hoàn chỉnh cho các ứng dụng Laravel. Nó bao gồm các trang đăng nhập, đăng ký, đặt lại mật khẩu và xác minh email. Breeze cung cấp một nền tảng vững chắc mà nhà phát triển có thể tùy chỉnh theo nhu cầu của họ, không như các giải pháp phức tạp hơn.

### #236. Quy trình xác minh email trong ứng dụng Laravel sử dụng Breeze là gì?
**Mức độ:** `Mid-level`

Trong quá trình đăng ký, một liên kết xác minh được gửi đến email của người dùng. Liên kết này chứa một token đã ký và người dùng phải nhấp vào đó để xác minh địa chỉ email của mình. Middleware 'verified' sau đó có thể được áp dụng cho các route để đảm bảo chỉ những người dùng có email đã xác minh mới truy cập được. Cách tiếp cận này ngăn việc đăng ký bằng email không hợp lệ hoặc giả mạo.

### #237. Làm thế nào để triển khai đặt lại mật khẩu an toàn trong Laravel?
**Mức độ:** `Mid-level`

Laravel cung cấp một hệ thống đặt lại mật khẩu dựa trên các token tạm thời và có dấu thời gian. Khi người dùng yêu cầu đặt lại, một token duy nhất được tạo ra, lưu trong cơ sở dữ liệu cùng ngày hết hạn, và một liên kết được gửi qua email. Người dùng nhấp vào liên kết, có thể đặt mật khẩu mới, và token bị xóa. Cách tiếp cận này an toàn vì token hết hạn và chỉ có thể dùng một lần.

### #238. Trong Laravel Breeze, lợi ích của việc sử dụng middleware 'verified' là gì?
**Mức độ:** `Mid-level`

Middleware 'verified' đảm bảo chỉ những người dùng đã xác nhận địa chỉ email của họ mới có thể truy cập các route được bảo vệ. Điều này ngăn chặn lạm dụng bằng cách đảm bảo người dùng đã đăng ký sử dụng email hợp lệ và đang hoạt động. Ngoài ra, nó cải thiện chất lượng dữ liệu người dùng bằng cách xác nhận tính hợp lệ của mỗi địa chỉ email trước khi cấp quyền truy cập vào các tính năng nhạy cảm.

### #239. Đâu là best practice để xác thực thông tin đăng nhập trong Laravel?
**Mức độ:** `Mid-level`

Sử dụng phương thức Auth::attempt() để xác thực thông tin đăng nhập là best practice trong Laravel. Phương thức này tự động kiểm tra rằng người dùng tồn tại và mật khẩu khớp với hash được lưu trong cơ sở dữ liệu. Nó cũng xử lý việc tạo session một cách an toàn. Tránh so sánh mật khẩu thủ công hoặc kiểm tra người dùng mà không dùng các công cụ do Laravel cung cấp.

### #240. Vai trò của cột 'email_verified_at' trong bảng 'users' là gì?
**Mức độ:** `Mid-level`

Cột 'email_verified_at' ghi lại ngày và giờ người dùng xác minh địa chỉ email của họ. Giá trị NULL nghĩa là email chưa được xác minh. Cột này cho phép middleware 'verified' nhanh chóng xác định liệu người dùng đã xác nhận email hay chưa mà không cần truy vấn bổ sung. Nó cũng đóng vai trò là dấu vết kiểm toán cho biết khi nào việc xác minh diễn ra.

### #241. Làm thế nào để kết hợp nhiều guard nhằm quản lý các loại người dùng khác nhau trong cùng một ứng dụng?
**Mức độ:** `Mid-level`

Tạo nhiều guard trong file cấu hình 'auth.php' bằng cách chỉ định driver và provider khác nhau cho mỗi loại người dùng. Ví dụ, một guard 'web' cho người dùng thông thường và một guard 'admin' cho quản trị viên. Trong controller hoặc middleware, dùng Auth::guard('admin') để truy cập một guard cụ thể. Cách tiếp cận này cho phép quản lý các xác thực khác nhau và dữ liệu người dùng riêng biệt.

### #242. Tùy chọn 'remember' trong phương thức Auth::attempt() có tác động gì?
**Mức độ:** `Mid-level`

Truyền 'remember' => true vào Auth::attempt() tạo ra một cookie tồn tại lâu dài chứa remember_token. Nếu người dùng đăng xuất và quay lại sau đó, cookie này tự động xác thực lại họ mà không cần đăng nhập lại. Không có tùy chọn này, người dùng chỉ được xác thực qua session, hết hạn khi trình duyệt đóng hoặc sau một khoảng thời gian không hoạt động được cấu hình.

### #243. Khi nào nên dùng guard 'api' thay vì guard 'web' trong Laravel?
**Mức độ:** `Mid-level`

Dùng guard 'api' cho các ứng dụng tiêu thụ API qua các request stateless (như ứng dụng di động hoặc JavaScript). Guard 'api' mặc định sử dụng token xác thực thay vì session. Dùng guard 'web' cho các ứng dụng truyền thống nơi người dùng duyệt qua trình duyệt web và session là phù hợp. Lựa chọn phụ thuộc vào loại client và nhu cầu duy trì session bền vững.

### #244. Làm thế nào để triển khai xác thực hai yếu tố (2FA) trong Laravel?
**Mức độ:** `Mid-level`

Thêm một cột trong bảng 'users' để lưu secret 2FA (khóa TOTP) và một cột boolean để cho biết 2FA có được bật hay không. Sau khi xác minh mật khẩu, hãy xác minh mã TOTP được tạo bởi một ứng dụng như Google Authenticator trước khi tạo session. Laravel không cung cấp 2FA theo mặc định, nhưng có thể dùng các package như laravel-fortify hoặc triển khai tùy chỉnh. Điều này tăng đáng kể tính bảo mật tài khoản người dùng.

### #245. Sự khác biệt giữa Auth::login() và Auth::attempt() trong Laravel là gì?
**Mức độ:** `Mid-level`

Auth::attempt() xác minh thông tin đăng nhập (email và mật khẩu) và tạo session nếu xác minh thành công. Auth::login() xác thực trực tiếp một người dùng mà không xác minh thông tin đăng nhập, hữu ích sau khi xác thực người dùng thủ công hoặc sau khi đăng ký thành công. Auth::attempt() được dùng cho đăng nhập tiêu chuẩn, trong khi Auth::login() dành cho trường hợp người dùng đã được xác thực bằng cách khác.

### #246. Làm thế nào để bảo mật các route API bằng xác thực token trong Laravel?
**Mức độ:** `Mid-level`

Sử dụng middleware 'auth:api' trên các route API để xác minh rằng mỗi request chứa một token hợp lệ trong header Authorization. Tạo token API khi tạo tài khoản người dùng hoặc theo yêu cầu, và lưu trữ chúng an toàn (hash trong cơ sở dữ liệu nếu có thể). Client đưa token vào mỗi request API để xác thực. Cách tiếp cận này là stateless và lý tưởng cho ứng dụng di động và client bên ngoài.

### #247. Rủi ro bảo mật là gì nếu session ID không được tạo lại sau khi đăng nhập?
**Mức độ:** `Mid-level`

Không tạo lại session ID sau khi đăng nhập khiến ứng dụng dễ bị tấn công session fixation. Kẻ tấn công có thể buộc người dùng sử dụng một session do chúng kiểm soát, rồi truy cập tài khoản khi người dùng đăng nhập. Laravel tự động tạo lại session ID khi đăng nhập, nhưng điều quan trọng là phải hiểu rủi ro này. Tạo lại session làm vô hiệu các ID cũ và ngăn chặn cuộc tấn công này.

### #248. Làm thế nào để triển khai session timeout tùy chỉnh trong Laravel?
**Mức độ:** `Mid-level`

Cấu hình tham số 'lifetime' trong file 'config/session.php' để đặt thời lượng session theo phút. Điều này xác định một session có thể không hoạt động bao lâu trước khi hết hạn. Để tăng cường bảo mật, hãy dùng middleware tùy chỉnh kiểm tra thời gian hoạt động cuối cùng và tự động đăng xuất người dùng không hoạt động. Cách tiếp cận này cải thiện bảo mật bằng cách giới hạn cửa sổ phơi nhiễm của một session có thể bị xâm phạm.

### #249. Đâu là cách tiếp cận tốt nhất để quản lý quyền sau khi xác thực trong Laravel?
**Mức độ:** `Mid-level`

Sử dụng một hệ thống ủy quyền như Laravel Authorization (Gates và Policies) hoặc các package như Spatie Permissions. Sau khi xác thực người dùng bằng Auth, hãy kiểm tra quyền của họ bằng Gates (cho các quyền chung) hoặc Policies (cho các hành động cụ thể trên tài nguyên). Việc tách biệt giữa xác thực và ủy quyền này giúp mã sạch và dễ bảo trì. Quyền có thể được kiểm tra trong controller, middleware hoặc template.

### #250. Làm thế nào để ngăn chặn các cuộc tấn công brute force trên form đăng nhập trong Laravel?
**Mức độ:** `Mid-level`

Triển khai rate limiting của Laravel trên các route đăng nhập để giới hạn số lần đăng nhập theo địa chỉ IP. Sử dụng facade RateLimiter với các cấu hình như 'throttle:6,1' để cho phép 6 lần thử mỗi phút. Ngoài ra, triển khai captcha, ghi lại các lần thử thất bại và gửi cảnh báo nếu phát hiện nhiều lần thử thất bại. Cách tiếp cận nhiều lớp này khiến kẻ tấn công khó đoán mật khẩu.
