# 25. Bảo mật và Xác thực

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#512** (`Senior`) — Sự khác biệt chính giữa token JWT và phiên máy chủ truyền thống là gì?
- **#513** (`Senior`) — Ba phần của một token JWT được phân tách bằng dấu chấm là gì?
- **#514** (`Senior`) — Claim JWT chuẩn nào định nghĩa timestamp hết hạn của token?
- **#515** (`Senior`) — Sự khác biệt chính giữa HS256 và RS256 khi ký JWT là gì?
- **#516** (`Senior`) — Làm thế nào để thu hồi một JWT trước khi nó hết hạn tự nhiên?
- **#517** (`Senior`) — Flow OAuth2 nào được khuyến nghị cho Single Page Application (SPA) hiện đại?
- **#518** (`Senior`) — PKCE có nghĩa là gì trong ngữ cảnh OAuth2 và nó giải quyết vấn đề gì?
- **#519** (`Senior`) — Scopes được sử dụng để làm gì trong OAuth2?
- **#520** (`Senior`) — Những thuộc tính cookie nào là thiết yếu để bảo mật một cookie phiên?
- **#521** (`Senior`) — Ưu điểm của việc sử dụng Redis để lưu trữ phiên server là gì?
- **#522** (`Senior`) — RBAC có nghĩa là gì và nguyên tắc cơ bản của nó là gì?
- **#523** (`Senior`) — Làm thế nào để triển khai một middleware RBAC hiệu quả trong ứng dụng Go HTTP?
- **#524** (`Senior`) — Tại sao nên dùng crypto/rand thay vì math/rand để tạo các token bảo mật?
- **#525** (`Senior`) — Trường nào của tls.Config cho phép chỉ định phiên bản TLS tối thiểu được chấp nhận?
- **#526** (`Senior`) — Tại sao việc cấu hình cipher suites trong tls.Config lại quan trọng?
- **#527** (`Senior`) — Tại sao bcrypt được ưu tiên hơn SHA256 khi băm mật khẩu?
- **#528** (`Senior`) — Làm thế nào để ngăn chặn các cuộc tấn công SQL injection trong ứng dụng Go dùng database/sql?
- **#529** (`Senior`) — Làm thế nào để ngăn chặn các cuộc tấn công XSS trong một API Go trả về JSON?
- **#530** (`Senior`) — Rủi ro của việc cấu hình CORS với Access-Control-Allow-Origin: * là gì?
- **#531** (`Senior`) — Header Content-Security-Policy (CSP) được dùng để làm gì?
- **#532** (`Senior`) — Tại sao nên triển khai rate limiting trên các endpoint xác thực?
- **#533** (`Senior`) — Phương pháp tốt nhất để lưu trữ các secret (API keys, DB passwords) trong một ứng dụng Go là gì?
- **#534** (`Senior`) — Làm thế nào để kiểm tra các phụ thuộc Go nhằm phát hiện các lỗ hổng bảo mật đã biết?
- **#535** (`Senior`) — Tại sao nên dùng crypto/subtle.ConstantTimeCompare để so sánh các token hoặc mật khẩu đã hash?

---

## Câu hỏi & Câu trả lời nhanh

### #512. Sự khác biệt chính giữa token JWT và phiên máy chủ truyền thống là gì?
**Mức độ:** `Senior`

Token JWT là stateless (không có trạng thái phía máy chủ) và chứa tất cả thông tin cần thiết được mã hóa bên trong chính token đó. Khác với các phiên truyền thống lưu trữ dữ liệu trong bộ nhớ hoặc cơ sở dữ liệu phía máy chủ và chỉ giữ một session ID phía máy khách, JWT chuyển trách nhiệm lưu trữ sang máy khách. Điều này tạo thuận lợi cho việc mở rộng theo chiều ngang vì không cần trạng thái chia sẻ giữa các máy chủ.

### #513. Ba phần của một token JWT được phân tách bằng dấu chấm là gì?
**Mức độ:** `Senior`

Một JWT bao gồm ba phần được mã hóa Base64URL và phân tách bằng dấu chấm: Header (thuật toán và loại), Payload (claims/dữ liệu) và Signature (xác minh tính toàn vẹn). Cấu trúc là header.payload.signature. Header chỉ định thuật toán ký (HS256, RS256), payload chứa các claims (iss, sub, exp) và signature đảm bảo token không bị giả mạo.

### #514. Claim JWT chuẩn nào định nghĩa timestamp hết hạn của token?
**Mức độ:** `Senior`

Claim 'exp' (expiration time) định nghĩa timestamp Unix mà sau đó token không còn được chấp nhận. Các claims chuẩn còn bao gồm 'iss' (issuer), 'sub' (subject), 'aud' (audience), 'iat' (issued at) và 'nbf' (not before). Việc xác thực claim exp là rất quan trọng để giới hạn thời gian hiệu lực của token và giảm thiểu tác động của một token bị đánh cắp.

### #515. Sự khác biệt chính giữa HS256 và RS256 khi ký JWT là gì?
**Mức độ:** `Senior`

HS256 sử dụng khóa bí mật đối xứng (cùng một khóa để ký và xác minh), trong khi RS256 sử dụng cặp khóa bất đối xứng (khóa riêng tư để ký, khóa công khai để xác minh). RS256 được ưa chuộng trong các kiến trúc phân tán nơi nhiều dịch vụ cần xác minh token mà không cần truy cập khóa ký. HS256 đơn giản và nhanh hơn nhưng yêu cầu chia sẻ khóa bí mật giữa tất cả các dịch vụ.

### #516. Làm thế nào để thu hồi một JWT trước khi nó hết hạn tự nhiên?
**Mức độ:** `Senior`

Có nhiều chiến lược để thu hồi một JWT: duy trì một blacklist/denylist các token bị thu hồi (Redis với TTL), sử dụng refresh token với access token có thời gian sống ngắn, lưu trữ một jti (JWT ID) và đối chiếu với cơ sở dữ liệu, hoặc triển khai một version claim được tăng lên khi đổi mật khẩu. Chiến lược phổ biến nhất kết hợp access token ngắn (15 phút) với refresh token có thể thu hồi được lưu trữ phía máy chủ.

### #517. Flow OAuth2 nào được khuyến nghị cho Single Page Application (SPA) hiện đại?
**Mức độ:** `Senior`

Authorization Code Flow với PKCE (Proof Key for Code Exchange) được khuyến nghị cho các SPA kể từ OAuth 2.1. PKCE bảo vệ chống lại các cuộc tấn công chặn authorization code mà không cần client secret (không thể bảo mật ở phía client). Implicit Flow hiện đã bị loại bỏ vì nó để lộ token trực tiếp trên URL. Client Credentials Flow dành cho giao tiếp machine-to-machine, không dành cho SPA.

### #518. PKCE có nghĩa là gì trong ngữ cảnh OAuth2 và nó giải quyết vấn đề gì?
**Mức độ:** `Senior`

PKCE (Proof Key for Code Exchange) bảo vệ chống lại các cuộc tấn công chặn authorization code, đặc biệt trên các client công khai (ứng dụng di động, SPA). Client tạo một code_verifier ngẫu nhiên và gửi hash SHA256 của nó (code_challenge) trong yêu cầu ủy quyền. Khi trao đổi mã, server xác minh rằng code_verifier khớp với code_challenge ban đầu. Điều này ngăn kẻ tấn công chặn được mã trao đổi nó mà không biết code_verifier gốc.

### #519. Scopes được sử dụng để làm gì trong OAuth2?
**Mức độ:** `Senior`

Scopes định nghĩa các quyền và mức độ truy cập được cấp bởi một access token. Chúng cho phép Resource Owner ủy quyền truy cập hạn chế vào tài nguyên của họ (ví dụ: read:users, write:posts). Client yêu cầu các scopes cụ thể, người dùng đồng ý, và server ủy quyền bao gồm các scopes được cấp trong token. Sau đó Resource Server xác minh rằng token có các scopes cần thiết cho thao tác được yêu cầu.

### #520. Những thuộc tính cookie nào là thiết yếu để bảo mật một cookie phiên?
**Mức độ:** `Senior`

Các thuộc tính quan trọng là: HttpOnly (ngăn truy cập từ JavaScript và bảo vệ chống XSS), Secure (chỉ truyền qua HTTPS), SameSite=Strict hoặc Lax (bảo vệ CSRF), và thời hạn hết hạn phù hợp. Flag HttpOnly rất quan trọng để ngăn đánh cắp phiên qua XSS. Secure đảm bảo cookie không bao giờ được gửi dưới dạng văn bản thuần. SameSite ngăn các yêu cầu cross-site không mong muốn.

### #521. Ưu điểm của việc sử dụng Redis để lưu trữ phiên server là gì?
**Mức độ:** `Senior`

Redis cung cấp khả năng lưu trữ trong bộ nhớ cực nhanh với TTL tự động để hết hạn phiên, sao chép để có tính sẵn sàng cao và dễ dàng chia sẻ giữa nhiều instance server. Khác với lưu trữ bộ nhớ cục bộ (không được chia sẻ giữa các server) hoặc cơ sở dữ liệu (độ trễ cao hơn), Redis kết hợp hiệu năng và khả năng mở rộng theo chiều ngang. Các thao tác GET/SET phiên có độ trễ dưới một mili giây, rất quan trọng để không ảnh hưởng đến thời gian phản hồi.

### #522. RBAC có nghĩa là gì và nguyên tắc cơ bản của nó là gì?
**Mức độ:** `Senior`

RBAC (Role-Based Access Control) là một mô hình kiểm soát truy cập trong đó các quyền được gán cho vai trò, và người dùng được gán vai trò. Thay vì gán quyền trực tiếp cho từng người dùng (tẻ nhạt và dễ xảy ra lỗi), các vai trò (admin, editor, viewer) được định nghĩa cùng với quyền của chúng, sau đó các vai trò này được gán cho người dùng. Điều này giúp đơn giản hóa việc quản lý, cải thiện bảo mật và tạo thuận lợi cho việc kiểm toán.

### #523. Làm thế nào để triển khai một middleware RBAC hiệu quả trong ứng dụng Go HTTP?
**Mức độ:** `Senior`

Trích xuất các vai trò từ context (được lưu sau khi xác thực JWT), kiểm tra xem người dùng có một trong các vai trò bắt buộc cho route hay không, và trả về 403 Forbidden nếu không được phép. Sử dụng một hàm closure để tham số hóa các vai trò bắt buộc theo từng route. Tối ưu bằng cách lưu cache các quyền trong token JWT thay vì truy vấn cơ sở dữ liệu ở mỗi request. Mẫu được khuyến nghị: RequireRole(roles ...string) func(http.Handler) http.Handler.

### #524. Tại sao nên dùng crypto/rand thay vì math/rand để tạo các token bảo mật?
**Mức độ:** `Senior`

crypto/rand sử dụng một bộ sinh an toàn về mặt mật mã (CSPRNG) dựa trên entropy của hệ thống, tạo ra các giá trị không thể đoán trước, thiết yếu cho bảo mật. math/rand sử dụng một thuật toán giả ngẫu nhiên xác định mà khi đã biết seed thì có thể dự đoán mọi giá trị tương lai. Đối với token, khóa, salts, nonces, IVs, việc dùng crypto/rand là bắt buộc. math/rand chỉ chấp nhận được cho các trường hợp không quan trọng (mô phỏng, trò chơi, kiểm thử).

### #525. Trường nào của tls.Config cho phép chỉ định phiên bản TLS tối thiểu được chấp nhận?
**Mức độ:** `Senior`

Trường MinVersion cho phép định nghĩa phiên bản TLS tối thiểu (ví dụ: tls.VersionTLS12, tls.VersionTLS13). Nên dùng tối thiểu TLS 1.2 (tls.VersionTLS12) vì TLS 1.0 và 1.1 đã lỗi thời và dễ bị tấn công. TLS 1.3 (tls.VersionTLS13) mang lại hiệu năng và bảo mật cải thiện nhưng cần sự hỗ trợ từ phía client. Thiết lập MinVersion bảo vệ chống lại các cuộc tấn công downgrade buộc sử dụng các phiên bản lỗi thời.

### #526. Tại sao việc cấu hình cipher suites trong tls.Config lại quan trọng?
**Mức độ:** `Senior`

Cấu hình cipher suites cho phép vô hiệu hóa các thuật toán yếu hoặc lỗi thời dễ bị tấn công (ví dụ: RC4, 3DES, CBC mode). Theo mặc định, Go sử dụng các cipher suites an toàn, nhưng nên chỉ định CipherSuites một cách rõ ràng để đảm bảo sử dụng AEAD ciphers (AES-GCM, ChaCha20-Poly1305) mang lại tính bảo mật và toàn vẹn. Điều này bảo vệ chống lại các cuộc tấn công như BEAST, CRIME và Lucky13 nhắm vào các chế độ CBC.

### #527. Tại sao bcrypt được ưu tiên hơn SHA256 khi băm mật khẩu?
**Mức độ:** `Senior`

bcrypt được thiết kế đặc biệt để băm mật khẩu với một hệ số chi phí có thể điều chỉnh (work factor) làm chậm việc tính toán một cách có chủ ý, khiến các cuộc tấn công brute force trở nên không khả thi. Nó cũng bao gồm salt ngẫu nhiên tự động. SHA256 nhanh (hàng tỷ hash/giây trên GPU), khiến nó dễ bị tấn công bởi rainbow tables và brute force. bcrypt, Argon2 hoặc scrypt được khuyến nghị cho mật khẩu, không bao giờ dùng các hash nhanh như SHA256 hay MD5.

### #528. Làm thế nào để ngăn chặn các cuộc tấn công SQL injection trong ứng dụng Go dùng database/sql?
**Mức độ:** `Senior`

Sử dụng prepared statements với các tham số placeholders ($1, $2, ?) thay vì nối các giá trị vào query. Các hàm db.Query, db.Exec nhận các đối số variadic được driver tự động escape. Không bao giờ dùng fmt.Sprintf hoặc + để xây dựng các query SQL với input của người dùng. Prepared statements tách cấu trúc SQL khỏi dữ liệu, ngăn chặn việc chèn mã SQL độc hại.

### #529. Làm thế nào để ngăn chặn các cuộc tấn công XSS trong một API Go trả về JSON?
**Mức độ:** `Senior`

Các API JSON được bảo vệ tự nhiên chống lại XSS nếu Content-Type được đặt đúng (application/json) và máy khách xử lý phản hồi như JSON chứ không phải HTML. Tuy nhiên, hãy sử dụng json.Marshal, hàm này tự động escape các ký tự HTML nguy hiểm (<, >, &) thông qua HTMLEscape. Đặt header Content-Type: application/json để ngăn trình duyệt diễn giải phản hồi như HTML. Không bao giờ phục vụ user input thô trong các phản hồi.

### #530. Rủi ro của việc cấu hình CORS với Access-Control-Allow-Origin: * là gì?
**Mức độ:** `Senior`

Access-Control-Allow-Origin: * cho phép bất kỳ tên miền nào gửi yêu cầu đến API từ trình duyệt, có khả năng làm lộ dữ liệu nhạy cảm. Điều này cho phép một trang web độc hại gọi API thay mặt cho người dùng đã xác thực nếu sử dụng cookie. Khuyến nghị nên chỉ định rõ ràng các origin được phép (danh sách trắng) hoặc xác thực động origin của yêu cầu. Không bao giờ sử dụng * cùng với Access-Control-Allow-Credentials: true.

### #531. Header Content-Security-Policy (CSP) được dùng để làm gì?
**Mức độ:** `Senior`

CSP định nghĩa một chính sách bảo mật giới hạn các nguồn nội dung được phép (scripts, styles, hình ảnh, fonts) để giảm rủi ro tấn công XSS và chèn mã độc. Ví dụ, script-src 'self' chỉ cho phép các script từ cùng tên miền, chặn việc thực thi các script inline hoặc từ các tên miền bên thứ ba. CSP cung cấp phòng thủ theo chiều sâu ngay cả khi tồn tại lỗ hổng XSS, bằng cách giới hạn những gì mã được chèn có thể thực thi.

### #532. Tại sao nên triển khai rate limiting trên các endpoint xác thực?
**Mức độ:** `Senior`

rate limiting bảo vệ chống lại các cuộc tấn công brute force vào mật khẩu và các cuộc tấn công denial of service. Giới hạn số lần đăng nhập trên mỗi IP hoặc tài khoản (ví dụ: 5 lần trong 15 phút) làm cho các cuộc tấn công brute force không khả thi. Sử dụng một thuật toán như Token Bucket hoặc Leaky Bucket với lưu trữ Redis để chia sẻ bộ đếm giữa các instance. Kết hợp với các độ trễ tăng theo cấp số nhân và CAPTCHA sau nhiều lần thất bại.

### #533. Phương pháp tốt nhất để lưu trữ các secret (API keys, DB passwords) trong một ứng dụng Go là gì?
**Mức độ:** `Senior`

Sử dụng biến môi trường hoặc một trình quản lý secret chuyên dụng (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager) thay vì hardcode trong mã hoặc các tệp cấu hình được version. Tải các secret khi khởi động qua os.Getenv hoặc một thư viện như viper. Không bao giờ commit secret vào Git (.env trong .gitignore). Trong môi trường production, ưu tiên các giải pháp như Vault cung cấp xoay vòng tự động, audit logs và encryption at rest.

### #534. Làm thế nào để kiểm tra các phụ thuộc Go nhằm phát hiện các lỗ hổng bảo mật đã biết?
**Mức độ:** `Senior`

Sử dụng go list -m all để liệt kê tất cả các phụ thuộc, sau đó dùng các công cụ như govulncheck (chính thức của Go), Snyk hoặc Dependabot để quét các lỗ hổng CVE đã biết. govulncheck phân tích mã và chỉ báo cáo các lỗ hổng trong các hàm thực sự được sử dụng (chứ không chỉ có mặt). Tích hợp các kiểm tra này vào CI/CD để tự động phát hiện các lỗ hổng mới. Giữ các phụ thuộc luôn cập nhật với go get -u và go mod tidy thường xuyên.

### #535. Tại sao nên dùng crypto/subtle.ConstantTimeCompare để so sánh các token hoặc mật khẩu đã hash?
**Mức độ:** `Senior`

ConstantTimeCompare thực hiện so sánh trong thời gian không đổi, độc lập với nội dung, bảo vệ chống lại các timing attacks. Một phép so sánh thông thường (==, bytes.Equal) dừng ngay khi một ký tự khác biệt, tạo ra một chênh lệch thời gian có thể bị khai thác để đoán bí mật từng byte một. ConstantTimeCompare luôn duyệt qua toàn bộ dữ liệu, khiến thời gian giống nhau dù phép so sánh thành công hay thất bại. Rất quan trọng khi so sánh HMAC, token, password hashes, chữ ký.
