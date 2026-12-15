# 28. OAuth2 & Authorization Server

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#636** (`Senior`) — Tại sao resource server nên kiểm tra claim aud của JWT access token?
- **#637** (`Senior`) — Flow OAuth2 nào an toàn nhất cho các ứng dụng web?
- **#638** (`Senior`) — Khi nào nên sử dụng Client Credentials flow?
- **#639** (`Senior`) — PKCE (Proof Key for Code Exchange) trong OAuth2 là gì?
- **#640** (`Senior`) — Tại sao Implicit flow bị deprecated trong OAuth2?
- **#641** (`Senior`) — Sự khác biệt giữa Authorization Server và Resource Server trong OAuth2 là gì?
- **#642** (`Senior`) — Trong Spring Security 7, làm thế nào để biến một SecurityFilterChain thành một OAuth2 authorization server?
- **#643** (`Senior`) — Scope đại diện cho điều gì trong OAuth2?
- **#644** (`Senior`) — Endpoint /oauth2/introspect được dùng để làm gì trong OAuth2?
- **#645** (`Senior`) — Sự khác biệt giữa OAuth2 và OpenID Connect (OIDC) là gì?
- **#646** (`Senior`) — Làm thế nào để đăng ký một client OAuth2 trong Spring Authorization Server?
- **#647** (`Senior`) — Tại sao Resource Owner Password Credentials flow không được khuyến khích?
- **#648** (`Senior`) — Sự khác biệt giữa token JWT và opaque token trong OAuth2 là gì?
- **#649** (`Senior`) — Các endpoint chuẩn được Spring Authorization Server cung cấp là gì?
- **#650** (`Senior`) — Refresh token được dùng để làm gì trong OAuth2?
- **#651** (`Senior`) — Nên đăng ký một SPA chạy trên trình duyệt làm client trong Spring Authorization Server như thế nào?
- **#652** (`Senior`) — Sự khác biệt giữa ID Token và Access Token trong OIDC là gì?
- **#653** (`Senior`) — Làm thế nào để triển khai ủy quyền dựa trên scope trong Spring Resource Server?
- **#654** (`Senior`) — Các bước chính của Authorization Code flow là gì?
- **#655** (`Senior`) — Vai trò của JWKSource trong Spring Authorization Server là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #636. Tại sao resource server nên kiểm tra claim aud của JWT access token?
**Mức độ:** `Senior`

Một issuer thường phục vụ nhiều APIs, và chữ ký cũng như claim iss trên mọi token mà nó cấp đều giống nhau. Nếu không kiểm tra audience, một token được cấp cho API A sẽ được API B chấp nhận. Spring Boot cung cấp spring.security.oauth2.resourceserver.jwt.audiences để khai báo các giá trị aud mong đợi; còn bản thân chữ ký thì được kiểm tra bằng JWK Set.

### #637. Flow OAuth2 nào an toàn nhất cho các ứng dụng web?
**Mức độ:** `Senior`

Authorization Code flow là flow an toàn nhất vì access token không bao giờ bị lộ ra trình duyệt. Ứng dụng backend trao đổi một authorization code tạm thời để lấy access token thông qua một kênh bảo mật (backend-to-backend). Với PKCE (Proof Key for Code Exchange), flow này càng trở nên an toàn hơn trước các cuộc tấn công chặn bắt.

### #638. Khi nào nên sử dụng Client Credentials flow?
**Mức độ:** `Senior`

Client Credentials flow được thiết kế cho giao tiếp machine-to-machine (service-to-service) không có ngữ cảnh người dùng. Ứng dụng client xác thực trực tiếp bằng credentials của riêng nó (client_id và client_secret) để lấy access token. Được dùng cho các batch job, microservice hoặc backend API hoạt động nhân danh chính chúng.

### #639. PKCE (Proof Key for Code Exchange) trong OAuth2 là gì?
**Mức độ:** `Senior`

PKCE là một phần mở rộng bảo mật cho Authorization Code flow giúp bảo vệ chống lại các cuộc tấn công chặn bắt authorization code. Client tạo một code_verifier ngẫu nhiên, gửi hash của nó (code_challenge) trong yêu cầu ủy quyền, sau đó gửi code_verifier gốc khi trao đổi code để lấy token. Bắt buộc đối với các public client (SPA, mobile) kể từ OAuth 2.1.

### #640. Tại sao Implicit flow bị deprecated trong OAuth2?
**Mức độ:** `Senior`

Implicit flow bị deprecated vì nó trả access token trực tiếp trong fragment của URL trình duyệt, nơi token có thể bị lộ qua XSS, lịch sử trình duyệt hoặc log. OAuth 2.1 khuyến nghị sử dụng Authorization Code với PKCE cho tất cả ứng dụng, bao gồm cả SPAs: khi đó token được trả về trong response của một request POST trực tiếp tới token endpoint, không bao giờ nằm trong URL redirect.

### #641. Sự khác biệt giữa Authorization Server và Resource Server trong OAuth2 là gì?
**Mức độ:** `Senior`

Authorization Server xác thực người dùng và cấp phát token (access token, refresh token). Resource Server lưu trữ API được bảo vệ và xác thực từng access token. Trong Spring Boot 4, các starter là spring-boot-starter-security-oauth2-resource-server và spring-boot-starter-security-oauth2-authorization-server, starter thứ hai nay đã thuộc Spring Security 7.

### #642. Trong Spring Security 7, làm thế nào để biến một SecurityFilterChain thành một OAuth2 authorization server?
**Mức độ:** `Senior`

Spring Authorization Server nay đã là một phần của Spring Security 7 và được bật thông qua DSL oauth2AuthorizationServer trên HttpSecurity, thường kèm oidc() để thêm OpenID Connect. @EnableAuthorizationServer và AuthorizationServerConfigurerAdapter đến từ dự án Spring Security OAuth đã ngừng phát triển, còn oauth2ResourceServer chỉ xác thực token.

### #643. Scope đại diện cho điều gì trong OAuth2?
**Mức độ:** `Senior`

Scope định nghĩa các quyền và mức độ truy cập được cấp bởi một access token. Chúng giới hạn các hành động mà một ứng dụng bên thứ ba có thể thực hiện thay mặt người dùng (ví dụ: read:users, write:posts). Client yêu cầu scope trong quá trình ủy quyền, người dùng đồng ý, và Resource Server kiểm tra scope của token trước khi cho phép truy cập.

### #644. Endpoint /oauth2/introspect được dùng để làm gì trong OAuth2?
**Mức độ:** `Senior`

Endpoint token introspection cho phép Resource Server xác minh xem một access token có còn hoạt động hay không và lấy metadata của nó (scope, thời điểm hết hạn, username). Là một giải pháp thay thế cho việc xác thực JWT cục bộ, hữu ích cho các opaque token (không phải JWT) hoặc để thu hồi token ở phía máy chủ. Resource Server gửi token, Authorization Server phản hồi với {"active": true, "scope": "read write", "exp": 1735689600}.

### #645. Sự khác biệt giữa OAuth2 và OpenID Connect (OIDC) là gì?
**Mức độ:** `Senior`

OAuth2 là một giao thức ủy quyền (truy cập tài nguyên), OIDC là một lớp xác thực được xây dựng trên OAuth2 (danh tính người dùng). OIDC bổ sung một ID Token (JWT chứa thông tin người dùng) bên cạnh access token. Nó cung cấp một endpoint /userinfo chuẩn hóa và các claim được chuẩn hóa (sub, name, email). Dùng OIDC cho "Login with Google/GitHub", chỉ OAuth2 để ủy quyền truy cập API.

### #646. Làm thế nào để đăng ký một client OAuth2 trong Spring Authorization Server?
**Mức độ:** `Senior`

RegisteredClientRepository là nơi authorization server truy vấn để tìm client, được triển khai bằng InMemoryRegisteredClientRepository hoặc JdbcRegisteredClientRepository và được nạp dữ liệu bằng RegisteredClient.withId(...). Spring Boot cũng có thể tạo nó từ các property authorizationserver.client. ClientRegistrationRepository và oauth2.client.registration mô tả phía client.

### #647. Tại sao Resource Owner Password Credentials flow không được khuyến khích?
**Mức độ:** `Senior`

Flow này yêu cầu ứng dụng bên thứ ba trực tiếp thu thập credentials của người dùng (username/password), điều này vi phạm nguyên tắc của OAuth2 (không bao giờ chia sẻ credentials). Có nguy cơ phishing và mất kiểm soát đối với người dùng. Chỉ dùng cho các ứng dụng first-party (cùng tổ chức với authorization server). OAuth 2.1 chính thức loại bỏ nó. Hãy ưu tiên Authorization Code flow với PKCE.

### #648. Sự khác biệt giữa token JWT và opaque token trong OAuth2 là gì?
**Mức độ:** `Senior`

JWT (JSON Web Token) là tự chứa và được Resource Server xác thực cục bộ (xác minh chữ ký + thời điểm hết hạn). Opaque token là một tham chiếu ngẫu nhiên cần gọi đến Authorization Server (/oauth2/introspect) để xác thực. JWT: nhanh nhưng không dễ thu hồi. Opaque token: có thể thu hồi nhưng cần một lệnh gọi mạng. Spring hỗ trợ cả hai: jwt() cho JWT, opaqueToken() cho opaque token.

### #649. Các endpoint chuẩn được Spring Authorization Server cung cấp là gì?
**Mức độ:** `Senior`

Các endpoint giao thức mặc định của Spring Authorization Server nằm dưới /oauth2: /oauth2/authorize, /oauth2/token, /oauth2/introspect, /oauth2/revoke và /oauth2/jwks. Khi bật OpenID Connect sẽ có thêm /userinfo và /connect/logout, và các endpoint đăng ký client cũng có thể được bật. AuthorizationServerSettings.builder() cho phép thay đổi các URIs này.

### #650. Refresh token được dùng để làm gì trong OAuth2?
**Mức độ:** `Senior`

Refresh token cho phép lấy một access token mới mà không cần yêu cầu lại sự ủy quyền của người dùng. Access token có thời gian sống ngắn (ví dụ: 15 phút), refresh token có thời gian sống dài (ví dụ: 30 ngày). Khi access token hết hạn, client gửi refresh token đến /oauth2/token (grant_type=refresh_token) để lấy một cặp access/refresh token mới. Cải thiện bảo mật (token ngắn) và UX (không phải đăng nhập lại thường xuyên).

### #651. Nên đăng ký một SPA chạy trên trình duyệt làm client trong Spring Authorization Server như thế nào?
**Mức độ:** `Senior`

SPA không thể giữ bí mật một secret, nên nó là public client: RegisteredClient của nó dùng phương thức xác thực none và dựa vào PKCE để thay thế. Theo mặc định, Spring Authorization Server bắt buộc PKCE cho mọi client dùng grant authorization code. Một secret được gửi xuống trình duyệt thì đã là công khai, còn client_credentials hoàn toàn không có người dùng tham gia.

### #652. Sự khác biệt giữa ID Token và Access Token trong OIDC là gì?
**Mức độ:** `Senior`

ID Token (JWT) chứa thông tin danh tính người dùng (sub, name, email) và được client sử dụng để xác thực. Access Token ủy quyền truy cập vào Resource Server (API) và chứa các scope/quyền. ID Token KHÔNG BAO GIỜ nên được gửi đến Resource Server. Dùng ID Token để hiển thị tên người dùng trong UI, Access Token trong các yêu cầu API (Authorization: Bearer).

### #653. Làm thế nào để triển khai ủy quyền dựa trên scope trong Spring Resource Server?
**Mức độ:** `Senior`

Dùng @PreAuthorize với hasAuthority() và tiền tố SCOPE_. Ví dụ: @PreAuthorize("hasAuthority('SCOPE_read:users')") để kiểm tra scope read:users. Spring tự động chuyển đổi các scope OAuth2 thành GrantedAuthority với tiền tố SCOPE_. Phương án thay thế: SecurityFilterChain với requestMatchers().hasAuthority("SCOPE_read:users"). Việc xác thực scope đảm bảo một ứng dụng bên thứ ba chỉ truy cập các tài nguyên được ủy quyền.

### #654. Các bước chính của Authorization Code flow là gì?
**Mức độ:** `Senior`

1) Client chuyển hướng người dùng đến /oauth2/authorize với client_id, redirect_uri, scope. 2) Người dùng xác thực và đồng ý. 3) Authorization Server chuyển hướng về redirect_uri với một authorization code tạm thời. 4) Backend của client trao đổi code để lấy access token qua POST /oauth2/token. 5) Client dùng access token để truy cập Resource Server. Code chỉ dùng một lần và hết hạn nhanh (1-10 phút).

### #655. Vai trò của JWKSource trong Spring Authorization Server là gì?
**Mức độ:** `Senior`

JWKSource cung cấp các khóa mật mã (RSA, EC) để ký các token JWT. Authorization Server công khai các khóa công khai này qua /oauth2/jwks để cho phép Resource Server xác thực chữ ký token mà không cần chia sẻ khóa riêng tư. Cấu hình: tạo một cặp khóa RSA (RSAKey), tạo một JWKSet, trả về một JWKSource. Spring tự động chọn khóa phù hợp dựa trên thuật toán (RS256, ES256).
