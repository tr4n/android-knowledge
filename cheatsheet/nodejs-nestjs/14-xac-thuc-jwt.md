# 14. Xác thực JWT

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#269** (`Mid-level`) — JWT (JSON Web Token) là gì?
- **#270** (`Mid-level`) — Cấu trúc của một JWT như thế nào?
- **#271** (`Mid-level`) — Gói NestJS nào được sử dụng để xử lý JWT?
- **#272** (`Mid-level`) — Vai trò của phương thức JwtService.sign() là gì?
- **#273** (`Mid-level`) — Vai trò của phương thức JwtService.verify() là gì?
- **#274** (`Mid-level`) — Guard trong NestJS là gì?
- **#275** (`Mid-level`) — Vai trò của bcrypt trong xác thực là gì?
- **#276** (`Mid-level`) — Sự khác biệt giữa sign() và signAsync() trong JwtService là gì?
- **#277** (`Mid-level`) — Làm thế nào để trích xuất một JWT token từ Authorization header?
- **#278** (`Mid-level`) — Khi nào nên dùng passReqToCallback: true trong JwtStrategy?
- **#279** (`Mid-level`) — Tại sao dùng session: false với passport.authenticate() cho JWT?
- **#280** (`Mid-level`) — Đâu là cách thực hành tốt nhất để lưu trữ secret JWT?
- **#281** (`Mid-level`) — Làm thế nào để triển khai một hệ thống refresh token?
- **#282** (`Mid-level`) — Sự khác biệt giữa access token và refresh token là gì?
- **#283** (`Mid-level`) — Làm thế nào để bảo vệ một route bằng JWT Guard?
- **#284** (`Mid-level`) — Sử dụng thuật toán nào để ký một JWT bằng RSA?
- **#285** (`Mid-level`) — Làm thế nào để xử lý việc hết hạn của token JWT?
- **#286** (`Mid-level`) — Tại sao phải xác thực các claim issuer và audience trong một JWT?
- **#287** (`Mid-level`) — Làm thế nào để trích xuất payload đã giải mã trong một Guard?
- **#288** (`Mid-level`) — Sự khác biệt giữa JWT đối xứng (HS256) và bất đối xứng (RS256) là gì?
- **#289** (`Mid-level`) — Làm thế nào để triển khai chiến lược xoay key JWT?
- **#290** (`Mid-level`) — Các lỗ hổng phổ biến của JWT là gì?
- **#291** (`Mid-level`) — Làm thế nào để xử lý việc thu hồi token JWT?
- **#292** (`Mid-level`) — Trong hệ thống phân tán, tại sao nên ưu tiên RS256 hơn HS256?
- **#293** (`Mid-level`) — Làm thế nào để triển khai một hệ thống multi-tenant với JWT?

---

## Câu hỏi & Câu trả lời nhanh

### #269. JWT (JSON Web Token) là gì?
**Mức độ:** `Mid-level`

JWT là một tiêu chuẩn mở (RFC 7519) định nghĩa một định dạng nhỏ gọn và an toàn để truyền thông tin giữa các bên dưới dạng đối tượng JSON. Nó được ký số để đảm bảo tính toàn vẹn và có thể được mã hóa. JWT thường được dùng cho xác thực stateless trong các REST API vì chúng chứa tất cả thông tin cần thiết mà không cần phiên làm việc phía máy chủ.

### #270. Cấu trúc của một JWT như thế nào?
**Mức độ:** `Mid-level`

Một JWT gồm ba phần được phân tách bằng dấu chấm: Header (thuật toán ký và loại), Payload (claims/dữ liệu), và Signature (xác minh tính toàn vẹn). Mỗi phần được mã hóa Base64URL. Ví dụ: eyJhbGc.eyJzdWI.SflKxwRJ. Cấu trúc này cho phép truyền tải dữ liệu đồng thời đảm bảo dữ liệu không bị thay đổi.

### #271. Gói NestJS nào được sử dụng để xử lý JWT?
**Mức độ:** `Mid-level`

@nestjs/jwt cung cấp một lớp trừu tượng bao quanh gói jsonwebtoken để tạo điều kiện thuận lợi cho việc tạo và xác minh token JWT trong NestJS. Nó tích hợp với hệ thống module của NestJS thông qua JwtModule và cung cấp JwtService với các phương thức như sign(), signAsync(), verify() và verifyAsync(). Nó nên được kết hợp với @nestjs/passport để xác thực hoàn chỉnh.

### #272. Vai trò của phương thức JwtService.sign() là gì?
**Mức độ:** `Mid-level`

JwtService.sign() tạo ra một token JWT một cách đồng bộ từ một payload (đối tượng chứa dữ liệu người dùng). Nó sử dụng secret hoặc khóa riêng được cấu hình trong module để ký token. Các tùy chọn như expiresIn có thể được truyền vào để xác định thời gian hiệu lực. Phương thức này trả về trực tiếp chuỗi JWT, không giống như signAsync() trả về một Promise.

### #273. Vai trò của phương thức JwtService.verify() là gì?
**Mức độ:** `Mid-level`

JwtService.verify() xác minh chữ ký của một token JWT và trả về payload đã giải mã nếu hợp lệ. Nó cũng xác thực thời hạn (exp), issuer và audience nếu được cấu hình. Nếu token không hợp lệ, hết hạn hoặc bị giả mạo, nó sẽ ném ra một exception (TokenExpiredError hoặc JsonWebTokenError). Phương thức này là đồng bộ, không giống như verifyAsync().

### #274. Guard trong NestJS là gì?
**Mức độ:** `Mid-level`

Guard là một class triển khai interface CanActivate và quyết định liệu một request có thể được xử lý bởi route handler hay không. Nó được thực thi sau middleware nhưng trước interceptors và pipes. Guard được sử dụng cho việc xác thực và phân quyền bằng cách trả về true để cho phép hoặc false/exception để chặn. Chúng có quyền truy cập vào ngữ cảnh thực thi để phân tích request.

### #275. Vai trò của bcrypt trong xác thực là gì?
**Mức độ:** `Mid-level`

Bcrypt là một thuật toán băm mật khẩu được thiết kế để chậm và chống lại các cuộc tấn công brute force. Nó tạo ra một hash duy nhất cho mỗi mật khẩu bằng cách sử dụng một salt ngẫu nhiên, và chi phí tính toán có thể cấu hình được (rounds). Bcrypt lưu trữ salt trong hash, cho phép xác minh mà không cần lưu trữ riêng. Nó được ưa chuộng hơn MD5 hoặc SHA cho mật khẩu vì nó cố ý chậm.

### #276. Sự khác biệt giữa sign() và signAsync() trong JwtService là gì?
**Mức độ:** `Mid-level`

sign() là đồng bộ và trả về trực tiếp token JWT, trong khi signAsync() là bất đồng bộ và trả về một Promise<string>. signAsync() là cần thiết khi secret được cung cấp bởi một provider bất đồng bộ (như một dịch vụ quản lý khóa từ xa). Trong hầu hết các trường hợp đơn giản với một secret tĩnh, sign() là đủ và hiệu năng cao hơn. Hãy dùng signAsync() cho các hệ thống có xoay vòng khóa hoặc secret động.

### #277. Làm thế nào để trích xuất một JWT token từ Authorization header?
**Mức độ:** `Mid-level`

Token JWT được trích xuất từ Authorization header theo định dạng 'Bearer TOKEN'. Tách chuỗi tại khoảng trắng, xác minh rằng kiểu là 'Bearer', sau đó lấy phần thứ hai. Với passport-jwt, hãy dùng ExtractJwt.fromAuthHeaderAsBearerToken() để tự động xử lý việc trích xuất này. Phương pháp này tuân thủ tiêu chuẩn RFC 6750 cho bearer token.

### #278. Khi nào nên dùng passReqToCallback: true trong JwtStrategy?
**Mức độ:** `Mid-level`

passReqToCallback: true truyền đối tượng Request làm đối số đầu tiên cho hàm verify của chiến lược. Nó hữu ích khi việc xác thực cần thông tin request (headers, IP, user-agent) ngoài JWT payload. Ví dụ, để xác minh token đến từ cùng IP như lúc tạo, hoặc để truy cập headers tùy chỉnh. Không có tùy chọn này, chỉ payload mới có thể truy cập được.

### #279. Tại sao dùng session: false với passport.authenticate() cho JWT?
**Mức độ:** `Mid-level`

session: false vô hiệu hóa việc lưu trữ session phía máy chủ vì JWT được thiết kế cho xác thực stateless. Với JWT, mọi thông tin cần thiết đều nằm trong chính token, loại bỏ nhu cầu session máy chủ. Điều này cải thiện khả năng mở rộng (không có bộ nhớ máy chủ dùng chung) và cho phép phân tán qua nhiều máy chủ. Session phù hợp với xác thực truyền thống bằng cookies.

### #280. Đâu là cách thực hành tốt nhất để lưu trữ secret JWT?
**Mức độ:** `Mid-level`

Secret JWT phải được lưu trong một biến môi trường (process.env.JWT_SECRET) và được nạp qua ConfigModule của NestJS, không bao giờ hardcode trong mã nguồn. Secret phải dài (tối thiểu 256 bits), ngẫu nhiên và duy nhất cho mỗi môi trường. Với production, hãy dùng dịch vụ quản lý secret (AWS Secrets Manager, HashiCorp Vault). Tránh commit tệp .env lên Git.

### #281. Làm thế nào để triển khai một hệ thống refresh token?
**Mức độ:** `Mid-level`

Tạo hai token khi đăng nhập: access token (ngắn hạn, 15 phút) và refresh token (dài hạn, 7 ngày). Refresh token phải được lưu trong cơ sở dữ liệu với một hash và liên kết với người dùng. Khi access token hết hạn, client gửi refresh token đến một route chuyên dụng để xác thực và tạo access token mới. Refresh token phải có thể thu hồi (blacklist hoặc lưu trữ trong cơ sở dữ liệu).

### #282. Sự khác biệt giữa access token và refresh token là gì?
**Mức độ:** `Mid-level`

Access token được dùng để xác thực mỗi request API (ngắn hạn, 15 phút-1 giờ, không lưu phía máy chủ). Refresh token chỉ dùng để lấy access token mới (dài hạn, 7-30 ngày, lưu trong cơ sở dữ liệu, có thể thu hồi). Sự tách biệt này cải thiện bảo mật: nếu một access token bị đánh cắp, nó sẽ hết hạn nhanh chóng. Refresh token chỉ được gửi đến route refresh, hạn chế việc lộ ra ngoài.

### #283. Làm thế nào để bảo vệ một route bằng JWT Guard?
**Mức độ:** `Mid-level`

Sử dụng decorator @UseGuards(JwtAuthGuard) ở cấp route hoặc controller. Guard chặn request, trích xuất token từ header Authorization, xác minh nó bằng JwtService và gắn payload đã giải mã vào request.user nếu hợp lệ. Nếu token không hợp lệ hoặc thiếu, Guard ném ra UnauthorizedException trả về 401. Có thể áp dụng Guard toàn cục thông qua APP_GUARD.

### #284. Sử dụng thuật toán nào để ký một JWT bằng RSA?
**Mức độ:** `Mid-level`

RS256 (RSA SHA-256) là thuật toán được khuyến nghị cho việc ký JWT bất đối xứng. Nó sử dụng khóa riêng để ký và khóa công khai để xác minh, cho phép phân phối khóa xác minh một cách an toàn. RS256 được ưa chuộng trong các kiến trúc phân tán nơi nhiều dịch vụ phải xác minh token mà không cần chia sẻ bí mật ký. Các lựa chọn thay thế là RS384 và RS512 để tăng cường bảo mật.

### #285. Làm thế nào để xử lý việc hết hạn của token JWT?
**Mức độ:** `Mid-level`

Đặt expiresIn khi ký (ví dụ: '15m', '1h') để thêm claim exp vào token. Khi xác minh, JwtService tự động kiểm tra việc hết hạn và ném ra TokenExpiredError nếu đã hết hạn. Client phải xử lý lỗi 401 này, yêu cầu token mới thông qua refresh token và thử lại request. Tránh ignoreExpiration: true trừ những trường hợp cụ thể. Thời hạn ngắn giúp cải thiện bảo mật.

### #286. Tại sao phải xác thực các claim issuer và audience trong một JWT?
**Mức độ:** `Mid-level`

Claim issuer (iss) xác định ai đã phát hành token và audience (aud) xác định người nhận dự kiến. Việc xác thực các claim này ngăn chặn các cuộc tấn công trong đó một token hợp lệ từ một dịch vụ bị tái sử dụng trên một dịch vụ khác. Ví dụ, một token được phát hành bởi auth.example.com cho api.example.com không nên được chấp nhận bởi admin.example.com. Việc xác thực này rất quan trọng trong các kiến trúc đa dịch vụ.

### #287. Làm thế nào để trích xuất payload đã giải mã trong một Guard?
**Mức độ:** `Mid-level`

Trong phương thức canActivate() của Guard, sau khi xác minh token bằng JwtService.verify(), hãy gắn payload đã giải mã vào đối tượng request: request['user'] = payload. Payload này sẽ có thể truy cập được trong các controller thông qua decorator @Request() hoặc một decorator tùy chỉnh @CurrentUser(). Guard phải trả về true để cho phép request. Cách làm này cho phép chia sẻ dữ liệu người dùng trong toàn bộ chuỗi xử lý.

### #288. Sự khác biệt giữa JWT đối xứng (HS256) và bất đối xứng (RS256) là gì?
**Mức độ:** `Mid-level`

HS256 sử dụng một bí mật dùng chung để ký và xác minh (HMAC), vì vậy cùng một bí mật phải hiện diện trên tất cả các dịch vụ. RS256 sử dụng một cặp khóa: khóa riêng để ký (được giữ bí mật) và khóa công khai để xác minh (có thể phân phối). RS256 được ưa chuộng trong các kiến trúc phân tán vì các dịch vụ xác minh không có quyền truy cập vào bí mật ký. HS256 nhanh hơn nhưng kém linh hoạt hơn.

### #289. Làm thế nào để triển khai chiến lược xoay key JWT?
**Mức độ:** `Mid-level`

Sử dụng secretOrKeyProvider trong JwtModule để chọn key động dựa trên thao tác (ký vs xác minh). Lưu nhiều public key trong một JWKS (JSON Web Key Set) với kid (Key ID) duy nhất. Khi ký, dùng key mới nhất và đưa kid vào header JWT. Khi xác minh, dùng kid để chọn đúng public key. Điều này cho phép thay đổi key mà không cần vô hiệu hóa ngay tất cả các token hiện có.

### #290. Các lỗ hổng phổ biến của JWT là gì?
**Mức độ:** `Mid-level`

Các lỗ hổng chính: thuật toán 'none' cho phép bỏ qua chữ ký, nhầm lẫn HS256/RS256 trong đó public key được dùng làm secret HMAC, token lưu trong localStorage (dễ bị XSS), secret yếu hoặc hardcoded, thiếu xác thực claim (exp, iss, aud) và token không thể thu hồi. Các thực hành tốt nhất bao gồm: xác thực thuật toán một cách nghiêm ngặt, dùng secret mạnh, xác minh tất cả claim và triển khai blacklist để thu hồi.

### #291. Làm thế nào để xử lý việc thu hồi token JWT?
**Mức độ:** `Mid-level`

JWT là stateless nên mặc định không thể thu hồi. Giải pháp: duy trì một blacklist trong Redis/cơ sở dữ liệu cho các token đã thu hồi (kiểm tra ở mỗi request), lưu refresh token trong cơ sở dữ liệu với trạng thái có thể thu hồi, dùng access token ngắn hạn (15 phút) để giới hạn tác động, hoặc đưa vào một jti (JWT ID) duy nhất và xác minh trong cơ sở dữ liệu. Sự đánh đổi là giữa hiệu năng (stateless) và khả năng kiểm soát (stateful có xác minh).

### #292. Trong hệ thống phân tán, tại sao nên ưu tiên RS256 hơn HS256?
**Mức độ:** `Mid-level`

RS256 cho phép tách việc ký (private key chỉ giữ trên service auth) khỏi việc xác minh (public key được phân phối cho tất cả các service). Các microservice có thể xác minh token mà không cần biết secret ký, giảm rủi ro khi bị xâm phạm. Với HS256, tất cả các service phải chia sẻ cùng một secret, tạo ra một điểm dễ bị tấn công. RS256 cũng giúp việc xoay key qua JWKS dễ dàng hơn.

### #293. Làm thế nào để triển khai một hệ thống multi-tenant với JWT?
**Mức độ:** `Mid-level`

Đưa tenantId vào payload JWT khi ký (ví dụ: { sub: userId, tenantId: 'tenant-123' }). Trong Guards và Interceptors, trích xuất tenantId từ token và đưa vào request context. Các query cơ sở dữ liệu phải tự động lọc theo tenantId. Sử dụng một custom decorator @TenantId() để dễ dàng truy cập tenant. Xác thực rằng người dùng có quyền truy cập vào tenant được yêu cầu để ngăn truy cập chéo giữa các tenant.
