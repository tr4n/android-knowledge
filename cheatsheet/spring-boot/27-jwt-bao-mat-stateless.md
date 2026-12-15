# 27. JWT & Bảo mật Stateless

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#616** (`Senior`) — Tại sao validator JWT phải cố định thuật toán ký mong đợi thay vì tin vào header alg của token?
- **#617** (`Senior`) — Một Spring resource server nhận JWT có "scope": "orders.read". Kiểm tra nào thành công với JwtAuthenticationConverter mặc định?
- **#618** (`Senior`) — Sự khác biệt chính giữa thuật toán ký HMAC và RSA cho JWT là gì?
- **#619** (`Senior`) — SessionCreationPolicy.STATELESS thay đổi điều gì trong filter chain của Spring Security?
- **#620** (`Senior`) — Client thường gửi access token JWT đến một Spring REST API đóng vai trò resource server như thế nào?
- **#621** (`Senior`) — Trong một Spring resource server chỉ cấu hình jwk-set-uri, NimbusJwtDecoder mặc định chấp nhận những thuật toán nào?
- **#622** (`Senior`) — Lợi thế chính của xác thực stateless với JWT so với session phía máy chủ là gì?
- **#623** (`Senior`) — Sự khác biệt giữa access token và refresh token là gì?
- **#624** (`Senior`) — Với refresh token rotation, server nên làm gì khi một refresh token đã dùng rồi được gửi lại?
- **#625** (`Senior`) — Lưu trữ JWT phía client trong ứng dụng web ở đâu để giảm thiểu rủi ro bảo mật?
- **#626** (`Senior`) — Claim JWT nào xác định audience (người nhận) của token?
- **#627** (`Senior`) — Đâu là thực hành tốt nhất cho thời gian sống của access token JWT?
- **#628** (`Senior`) — Trong một Spring resource server, chỉ đặt spring.security.oauth2.resourceserver.jwt.issuer-uri thì mang lại điều gì?
- **#629** (`Senior`) — Tại sao thường có thể tắt bảo vệ CSRF trên một API chỉ nhận JWTs trong header Authorization?
- **#630** (`Senior`) — Làm thế nào để authorization server xoay vòng khóa ký RSA mà không từ chối các token đã phát hành?
- **#631** (`Senior`) — Chiến lược nào cho phép thu hồi một JWT trước khi nó hết hạn tự nhiên?
- **#632** (`Senior`) — Có thể thêm các claim tùy chỉnh (custom claims) vào một JWT không?
- **#633** (`Senior`) — Một token đã hết hạn 30 giây trước, nhưng Spring resource server vẫn chấp nhận nó. Tại sao?
- **#634** (`Senior`) — Một Spring resource server chỉ đặt issuer-uri. Claim aud của các JWTs nhận vào có được kiểm tra không?
- **#635** (`Senior`) — Trong microservices Spring Boot, làm thế nào để mọi service xác thực JWTs cục bộ mà không thể phát hành chúng?

---

## Câu hỏi & Câu trả lời nhanh

### #616. Tại sao validator JWT phải cố định thuật toán ký mong đợi thay vì tin vào header alg của token?
**Mức độ:** `Senior`

JOSE header chỉ là Base64URL thuần, do bất kỳ ai tạo token viết ra. Một validator tin vào giá trị alg có thể chấp nhận token không được ký (alg none) hoặc kiểm tra chữ ký HS256 bằng khóa công khai RSA làm secret HMAC. RFC 8725 yêu cầu thư viện cho phép bên gọi cố định tập thuật toán được chấp nhận.

### #617. Một Spring resource server nhận JWT có "scope": "orders.read". Kiểm tra nào thành công với JwtAuthenticationConverter mặc định?
**Mức độ:** `Senior`

Theo mặc định, JwtAuthenticationConverter đọc claim scope hoặc scp và biến mỗi giá trị thành một authority có tiền tố SCOPE_. hasAuthority so sánh đúng nguyên chuỗi, nên SCOPE_orders.read khớp, còn hasRole sẽ tìm ROLE_SCOPE_orders.read. setAuthorityPrefix trên authorities converter thay đổi cách ánh xạ này.

### #618. Sự khác biệt chính giữa thuật toán ký HMAC và RSA cho JWT là gì?
**Mức độ:** `Senior`

HMAC (HS256) ký và xác minh bằng cùng một khóa bí mật được chia sẻ, nên bất kỳ bên nào xác minh được token cũng có thể tạo ra token. RSA (RS256) ký bằng khóa riêng và xác minh bằng khóa công khai tương ứng. Không thuật toán nào mã hóa payload: lựa chọn chỉ liên quan đến việc ai phải giữ khóa nào.

### #619. SessionCreationPolicy.STATELESS thay đổi điều gì trong filter chain của Spring Security?
**Mức độ:** `Senior`

STATELESS khiến Spring Security dùng NullSecurityContextRepository và không lưu request vào session nữa, nên security context không được lưu ở đâu giữa các yêu cầu và mỗi yêu cầu phải xác thực lại, ở đây bằng bearer token của nó. Policy này chỉ chi phối Spring Security: code khác vẫn có thể tạo HttpSession.

### #620. Client thường gửi access token JWT đến một Spring REST API đóng vai trò resource server như thế nào?
**Mức độ:** `Senior`

RFC 6750 định nghĩa header Authorization: Bearer là cách chuẩn để gửi access token, và bearer token resolver của Spring Security mặc định đọc token từ đó. WWW-Authenticate là header phản hồi dùng cho bearer challenge, còn JSESSIONID định danh một session phía máy chủ, thứ mà API stateless không dùng đến.

### #621. Trong một Spring resource server chỉ cấu hình jwk-set-uri, NimbusJwtDecoder mặc định chấp nhận những thuật toán nào?
**Mức độ:** `Senior`

Resource server của Spring Security giải mã token bằng NimbusJwtDecoder, mặc định chỉ tin tưởng và xác minh RS256. Các thuật toán khác phải được khai báo, qua thuộc tính spring.security.oauth2.resourceserver.jwt.jws-algorithms hoặc bằng cách gọi jwsAlgorithm trên builder của decoder.

### #622. Lợi thế chính của xác thực stateless với JWT so với session phía máy chủ là gì?
**Mức độ:** `Senior`

Xác thực stateless với JWT không yêu cầu lưu trữ phía máy chủ (không có session trong bộ nhớ hoặc cơ sở dữ liệu). Máy chủ chỉ cần xác minh chữ ký token trên mỗi yêu cầu. Điều này tạo điều kiện cho việc mở rộng theo chiều ngang (load balancing), loại bỏ các vấn đề chia sẻ session giữa các máy chủ và giảm tải bộ nhớ máy chủ.

### #623. Sự khác biệt giữa access token và refresh token là gì?
**Mức độ:** `Senior`

Access token được gửi kèm mỗi lệnh gọi API, nên được giữ ngắn hạn để hạn chế thiệt hại nếu bị lộ. Refresh token chỉ được gửi đến authorization server để lấy access token mới mà không cần yêu cầu lại credentials, nên nó sống lâu hơn và phải được lưu trữ và thu hồi cẩn thận hơn.

### #624. Với refresh token rotation, server nên làm gì khi một refresh token đã dùng rồi được gửi lại?
**Mức độ:** `Senior`

Rotation cấp một refresh token mới mỗi lần sử dụng và vô hiệu hóa token cũ. Khi một token đã bị vô hiệu hóa quay lại, server không thể biết kẻ tấn công hay client đã gửi nó, nên server thu hồi refresh token đang hoạt động và buộc client phải lấy grant mới. Chỉ riêng chữ ký hợp lệ không chứng minh được token vẫn còn được phép dùng.

### #625. Lưu trữ JWT phía client trong ứng dụng web ở đâu để giảm thiểu rủi ro bảo mật?
**Mức độ:** `Senior`

Cookie HttpOnly không thể bị JavaScript đọc, nên payload XSS không thể sao chép token, và Secure giữ cookie tránh khỏi HTTP thường. Lúc này trình duyệt tự động gửi cookie, điều này lại mở ra nguy cơ CSRF: hãy đặt SameSite và giữ bật bảo vệ CSRF. localStorage và biến toàn cục có thể bị bất kỳ script nào được tiêm vào đọc được.

### #626. Claim JWT nào xác định audience (người nhận) của token?
**Mức độ:** `Senior`

Claim 'aud' (audience) xác định những người nhận dự kiến của JWT, thường ở dạng URL hoặc định danh dịch vụ. Trong quá trình xác thực, máy chủ phải kiểm tra rằng token được dành cho nó. Điều này ngăn việc sử dụng token trên một dịch vụ không được phép, ngay cả khi token hợp lệ.

### #627. Đâu là thực hành tốt nhất cho thời gian sống của access token JWT?
**Mức độ:** `Senior`

Một access token bị đánh cắp vẫn dùng được cho đến khi hết hạn, và API stateless khó thu hồi nó, nên thời gian sống của token chính là cửa sổ khai thác. Giữ token ngắn hạn và gia hạn bằng refresh token sẽ thu hẹp cửa sổ đó mà không buộc người dùng phải đăng nhập lại. OAuth 2.0 không quy định thời gian sống cố định.

### #628. Trong một Spring resource server, chỉ đặt spring.security.oauth2.resourceserver.jwt.issuer-uri thì mang lại điều gì?
**Mức độ:** `Senior`

Với issuer-uri, Spring Security đọc discovery metadata của issuer để tìm JWK Set, xác minh chữ ký bằng các khóa công khai đó và kiểm tra iss có khớp không. Việc discovery được hoãn đến yêu cầu đầu tiên mang JWT. Nó không gọi issuer cho mỗi token: introspection thuộc về mô hình opaque token.

### #629. Tại sao thường có thể tắt bảo vệ CSRF trên một API chỉ nhận JWTs trong header Authorization?
**Mức độ:** `Senior`

CSRF hoạt động được vì trình duyệt tự động đính kèm credentials sẵn có như cookie vào yêu cầu giả mạo. Bearer token do client giữ chỉ được gửi khi code của client thêm header, nên yêu cầu giả mạo đến nơi mà không có nó. Nếu token chuyển vào cookie, lại cần bảo vệ CSRF.

### #630. Làm thế nào để authorization server xoay vòng khóa ký RSA mà không từ chối các token đã phát hành?
**Mức độ:** `Senior`

Mỗi JWK mang một kid, và header của token ghi kid đã dùng để ký nó. Công bố cả hai khóa công khai giúp resource server xác minh cả token cũ lẫn token mới trong giai đoạn chồng lấn; khi token cũ đã hết hạn, khóa cũ được gỡ bỏ. Resource server chỉ bao giờ cần đến khóa công khai.

### #631. Chiến lược nào cho phép thu hồi một JWT trước khi nó hết hạn tự nhiên?
**Mức độ:** `Senior`

Một JWT đã ký vẫn hợp lệ cho đến exp, nên muốn thu hồi thì phải thêm lại state: lưu jti của nó vào denylist với TTL bằng thời gian sống còn lại và kiểm tra ở mỗi yêu cầu. Access token ngắn hạn cùng refresh token có thể thu hồi giúp danh sách đó nhỏ gọn. Phát hành lại token hay xóa session đều để token cũ vẫn hợp lệ.

### #632. Có thể thêm các claim tùy chỉnh (custom claims) vào một JWT không?
**Mức độ:** `Senior`

Có, các claim tùy chỉnh có thể được thêm vào payload JWT để lưu trữ thông tin cụ thể (vai trò, quyền, user ID, tenant ID, v.v.). Hãy cẩn thận không lưu dữ liệu nhạy cảm (mật khẩu, dữ liệu ngân hàng) vì payload chỉ được encode bằng Base64 chứ không được mã hóa. Hãy giới hạn kích thước claim để tránh token quá lớn.

### #633. Một token đã hết hạn 30 giây trước, nhưng Spring resource server vẫn chấp nhận nó. Tại sao?
**Mức độ:** `Senior`

Theo mặc định, resource server kiểm tra exp và nbf qua JwtTimestampValidator với độ lệch đồng hồ 60 giây, nên token vẫn được chấp nhận đến một phút sau exp. Đặt một JwtTimestampValidator với Duration nhỏ hơn trên JwtDecoder, cùng với issuer validator, sẽ thu hẹp khoảng thời gian này.

### #634. Một Spring resource server chỉ đặt issuer-uri. Claim aud của các JWTs nhận vào có được kiểm tra không?
**Mức độ:** `Senior`

Với cấu hình Boot tối thiểu, Spring Security kiểm tra iss, exp và nbf nhưng không kiểm tra aud. Hãy đặt spring.security.oauth2.resourceserver.jwt.audiences, hoặc thêm một JwtClaimValidator, để token mà cùng issuer cấp cho service khác bị từ chối. Nếu không, mọi token từ issuer đó đều được chấp nhận.

### #635. Trong microservices Spring Boot, làm thế nào để mọi service xác thực JWTs cục bộ mà không thể phát hành chúng?
**Mức độ:** `Senior`

Với RSA, chỉ authorization server giữ private key; các resource server xác minh bằng public key, thường được lấy từ jwk-set-uri. Một HMAC secret sẽ cho phép mọi service giả mạo token, còn introspection hoặc kho token dùng chung cần một lệnh gọi từ xa ở mỗi yêu cầu.
