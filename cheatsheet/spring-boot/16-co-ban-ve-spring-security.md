# 16. Cơ bản về Spring Security

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#332** (`Mid-level`) — Spring Security là gì?
- **#333** (`Mid-level`) — Sự khác biệt giữa xác thực và phân quyền trong Spring Security là gì?
- **#334** (`Mid-level`) — SecurityContext trong Spring Security là gì?
- **#335** (`Mid-level`) — SecurityContextHolder lưu trữ SecurityContext theo mặc định như thế nào?
- **#336** (`Mid-level`) — Vai trò của giao diện UserDetails trong Spring Security là gì?
- **#337** (`Mid-level`) — Mục đích của UserDetailsService trong Spring Security là gì?
- **#338** (`Mid-level`) — PasswordEncoderFactories.createDelegatingPasswordEncoder() mang lại cho bạn điều gì mà một bean BCryptPasswordEncoder thông thường không có?
- **#339** (`Mid-level`) — Security Filter Chain trong Spring Security là gì?
- **#340** (`Mid-level`) — Làm thế nào để cấu hình xác thực in-memory trong Spring Security 6+?
- **#341** (`Mid-level`) — Làm thế nào để triển khai một UserDetailsService tùy chỉnh nhằm tải người dùng từ cơ sở dữ liệu?
- **#342** (`Mid-level`) — Tại sao BCryptPasswordEncoder tự động thêm một salt ngẫu nhiên vào mỗi lần mã hóa?
- **#343** (`Mid-level`) — Trong quá trình xác thực bằng username và password, thành phần nào gọi UserDetailsService và PasswordEncoder?
- **#344** (`Mid-level`) — Lời gọi nào trong một bean SecurityFilterChain khiến Spring Security tạo một trang đăng nhập HTML mặc định tại /login?
- **#345** (`Mid-level`) — Một SecurityFilterChain chỉ dùng http.httpBasic(Customizer.withDefaults()) và anyRequest().authenticated(). curl nhận được gì khi gọi một endpoint mà không có thông tin đăng nhập?
- **#346** (`Mid-level`) — Làm thế nào để xử lý logout trong Spring Security?
- **#347** (`Mid-level`) — Tại sao bảo vệ CSRF được bật theo mặc định trong Spring Security?
- **#348** (`Mid-level`) — Tại sao có thể vô hiệu hóa bảo vệ CSRF cho một REST API chỉ được xác thực bằng header Authorization: Bearer?
- **#349** (`Mid-level`) — Sự khác biệt giữa formLogin() và httpBasic() trong Spring Security là gì?
- **#350** (`Mid-level`) — Spring Security xử lý các session HTTP theo mặc định như thế nào?
- **#351** (`Mid-level`) — Làm thế nào để truy cập SecurityContext trong một controller Spring để lấy người dùng đã xác thực?
- **#352** (`Mid-level`) — Xác thực Remember-Me hoạt động như thế nào trong Spring Security?
- **#353** (`Mid-level`) — Sự khác biệt giữa STATELESS và IF_REQUIRED cho sessionCreationPolicy trong Spring Security là gì?
- **#354** (`Mid-level`) — Làm thế nào để tạo nhiều SecurityFilterChain cho các URL patterns khác nhau trong Spring Security 6+?
- **#355** (`Mid-level`) — Tại sao không nên dùng User.withDefaultPasswordEncoder() trong môi trường production?
- **#356** (`Mid-level`) — Một người dùng có authority ADMIN trong cơ sở dữ liệu, không có tiền tố. Tại sao hasRole("ADMIN") lại từ chối truy cập?

---

## Câu hỏi & Câu trả lời nhanh

### #332. Spring Security là gì?
**Mức độ:** `Mid-level`

Spring Security là một framework bảo mật cho các ứng dụng Spring, cung cấp các tính năng xác thực và phân quyền. Nó bảo vệ ứng dụng khỏi các cuộc tấn công phổ biến (CSRF, XSS, session fixation) và cung cấp khả năng tích hợp với nhiều cơ chế xác thực khác nhau (form login, HTTP Basic, OAuth2, JWT). Framework sử dụng một chuỗi filter (Security Filter Chain) để chặn và xử lý các request HTTP trước khi chúng đến controller.

### #333. Sự khác biệt giữa xác thực và phân quyền trong Spring Security là gì?
**Mức độ:** `Mid-level`

Xác thực kiểm tra danh tính của người dùng (bạn là ai?), thường thông qua username/password, trong khi phân quyền kiểm tra các quyền (bạn được làm gì?). Xác thực diễn ra trước và tạo ra một SecurityContext chứa thông tin người dùng. Sau đó phân quyền sử dụng thông tin này để quyết định xem người dùng có thể truy cập một tài nguyên cụ thể hay không. Ví dụ, một người dùng có thể được xác thực thành công nhưng không được phân quyền truy cập /admin nếu vai trò của họ là USER chứ không phải ADMIN.

### #334. SecurityContext trong Spring Security là gì?
**Mức độ:** `Mid-level`

SecurityContext là một đối tượng chứa thông tin bảo mật của người dùng hiện đang được xác thực, chủ yếu là đối tượng Authentication. Nó được lưu trữ trong SecurityContextHolder và có thể truy cập trong suốt quá trình xử lý yêu cầu. Sau khi xác thực thành công, Spring Security tạo ra một SecurityContext chứa một Authentication với các chi tiết của người dùng (username, authorities, credentials). Bối cảnh này cho phép ứng dụng kiểm tra người dùng hiện tại là ai và họ có những quyền gì.

### #335. SecurityContextHolder lưu trữ SecurityContext theo mặc định như thế nào?
**Mức độ:** `Mid-level`

Mặc định SecurityContextHolder dùng MODE_THREADLOCAL: mỗi thread thấy SecurityContext riêng của nó, phù hợp với mô hình một thread cho mỗi yêu cầu của các ứng dụng servlet. Session chỉ là nơi ngữ cảnh được lưu giữa các yêu cầu. MODE_INHERITABLETHREADLOCAL sao chép ngữ cảnh sang các thread con và MODE_GLOBAL chia sẻ một ngữ cảnh duy nhất, hữu ích cho các client desktop, không phải cho server.

### #336. Vai trò của giao diện UserDetails trong Spring Security là gì?
**Mức độ:** `Mid-level`

UserDetails là một giao diện cốt lõi đại diện cho thông tin người dùng mà Spring Security cần để xác thực và phân quyền. Nó cung cấp các phương thức như getUsername(), getPassword(), getAuthorities() (vai trò/quyền hạn) và các cờ trạng thái (isAccountNonExpired(), isEnabled(), v.v.). Spring Security sử dụng đối tượng này để xác minh thông tin đăng nhập và quyền hạn. Triển khai mặc định là User class, nhưng việc tạo một triển khai tùy chỉnh để ánh xạ các thực thể người dùng của ứng dụng là phổ biến.

### #337. Mục đích của UserDetailsService trong Spring Security là gì?
**Mức độ:** `Mid-level`

UserDetailsService là một giao diện với một phương thức duy nhất loadUserByUsername(String username), nạp thông tin người dùng từ một nguồn dữ liệu (cơ sở dữ liệu, LDAP, API bên ngoài, v.v.) và trả về một đối tượng UserDetails. Đây là điểm tích hợp chính giữa Spring Security và hệ thống quản lý người dùng của ứng dụng. Trong quá trình xác thực, Spring Security gọi phương thức này để lấy người dùng và xác minh thông tin đăng nhập của họ. Việc triển khai giao diện này để nạp người dùng từ một bảng User trong cơ sở dữ liệu là phổ biến.

### #338. PasswordEncoderFactories.createDelegatingPasswordEncoder() mang lại cho bạn điều gì mà một bean BCryptPasswordEncoder thông thường không có?
**Mức độ:** `Mid-level`

DelegatingPasswordEncoder lưu hash dưới dạng {id}hash và chọn encoder tương ứng khi xác minh, nhờ đó bạn có thể đổi thuật toán mặc định mà không buộc mọi người dùng đặt lại mật khẩu. BCrypt vốn đã thêm salt cho mỗi hash, không có gì đảo ngược được, và encoder dùng cho hash mới được cố định bởi idForEncode của nó, không phụ thuộc vào những gì có trên classpath.

### #339. Security Filter Chain trong Spring Security là gì?
**Mức độ:** `Mid-level`

Security filter chain là một danh sách các Servlet filters được sắp xếp theo thứ tự, được gọi tới qua DelegatingFilterProxy và FilterChainProxy, và chạy trước DispatcherServlet. Mỗi filter có một nhiệm vụ riêng: CsrfFilter, UsernamePasswordAuthenticationFilter, ExceptionTranslationFilter, AuthorizationFilter. Bạn khai báo nó dưới dạng bean SecurityFilterChain, và nhiều chain có thể cùng tồn tại.

### #340. Làm thế nào để cấu hình xác thực in-memory trong Spring Security 6+?
**Mức độ:** `Mid-level`

Spring Security đọc người dùng từ một bean UserDetailsService, vì vậy bạn trả về một InMemoryUserDetailsManager chứa các người dùng được tạo bằng User.builder() với password đã mã hóa. Kế thừa WebSecurityConfigurerAdapter là cách làm cũ, đã bị deprecated từ Spring Security 5.7 và không còn xuất hiện trong tài liệu hiện tại. Người dùng in-memory phù hợp cho kiểm thử và nguyên mẫu vì thông tin đăng nhập nằm trong mã nguồn.

### #341. Làm thế nào để triển khai một UserDetailsService tùy chỉnh nhằm tải người dùng từ cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Spring Security gọi UserDetailsService.loadUserByUsername() trong quá trình xác thực, nên bạn cần một bean triển khai interface đó, thường dựa trên một repository và ném UsernameNotFoundException khi không tìm thấy kết quả. Entity tối đa chỉ là một UserDetails, authenticate() thuộc về AuthenticationProvider, và không có phương thức repository nào được tự động phát hiện.

### #342. Tại sao BCryptPasswordEncoder tự động thêm một salt ngẫu nhiên vào mỗi lần mã hóa?
**Mức độ:** `Mid-level`

Salt ngẫu nhiên đảm bảo rằng hai mật khẩu giống hệt nhau tạo ra các hash khác nhau, ngăn chặn các cuộc tấn công rainbow table (bảng hash được tính toán trước). Nếu không có salt, kẻ tấn công có thể tính trước hash của hàng triệu mật khẩu phổ biến và nhanh chóng so sánh chúng với cơ sở dữ liệu bị đánh cắp. Với BCrypt, mỗi hash chứa salt đã sử dụng, cho phép xác minh trong khi vẫn là duy nhất. Salt được lưu cùng với hash (định dạng: algorithm-cost-salt-hash), nên không cần lưu riêng.

### #343. Trong quá trình xác thực bằng username và password, thành phần nào gọi UserDetailsService và PasswordEncoder?
**Mức độ:** `Mid-level`

Filter đăng nhập chỉ trích xuất thông tin đăng nhập và chuyển một token chưa xác thực cho AuthenticationManager. ProviderManager mặc định của nó ủy quyền cho DaoAuthenticationProvider, thành phần tải người dùng qua UserDetailsService và kiểm tra mật khẩu bằng PasswordEncoder.matches(). AuthorizationFilter quyết định quyền truy cập sau đó.

### #344. Lời gọi nào trong một bean SecurityFilterChain khiến Spring Security tạo một trang đăng nhập HTML mặc định tại /login?
**Mức độ:** `Mid-level`

formLogin() đăng ký UsernamePasswordAuthenticationFilter cho POST /login và, trừ khi bạn tự đặt loginPage, DefaultLoginPageGeneratingFilter sẽ hiển thị trang này. httpBasic() khiến trình duyệt hiển thị hộp thoại riêng của nó, rememberMe() chỉ thêm một cơ chế cookie, còn một entry point chỉ chuyển hướng đến /login mà không tạo trang nào ở đó.

### #345. Một SecurityFilterChain chỉ dùng http.httpBasic(Customizer.withDefaults()) và anyRequest().authenticated(). curl nhận được gì khi gọi một endpoint mà không có thông tin đăng nhập?
**Mức độ:** `Mid-level`

Không có thông tin đăng nhập, yêu cầu vẫn ở trạng thái ẩn danh, AuthorizationFilter từ chối nó, và ExceptionTranslationFilter chuyển người dùng ẩn danh tới entry point thay vì tới AccessDeniedHandler. Với httpBasic(), đó là BasicAuthenticationEntryPoint, trả về 401 kèm header WWW-Authenticate. Chuyển hướng đến /login chỉ đến từ formLogin().

### #346. Làm thế nào để xử lý logout trong Spring Security?
**Mức độ:** `Mid-level`

Cấu hình http.logout(logout -> logout.logoutUrl(...).logoutSuccessUrl(...).invalidateHttpSession(true).deleteCookies(...)) trong SecurityFilterChain. Theo mặc định, Spring Security cung cấp /logout, vốn vô hiệu hóa phiên HTTP, xóa SecurityContext và xóa các cookie Remember-Me. Một yêu cầu GET đến /logout hiển thị trang xác nhận, còn POST thực hiện logout. Để tùy chỉnh, hãy định nghĩa một LogoutSuccessHandler tùy chỉnh. Logout rất quan trọng đối với bảo mật vì nó dọn sạch mọi dấu vết xác thực ở phía máy chủ.

### #347. Tại sao bảo vệ CSRF được bật theo mặc định trong Spring Security?
**Mức độ:** `Mid-level`

Bảo vệ CSRF được bật mặc định vì trình duyệt có thể đính kèm cookie phiên vào một yêu cầu bị giả mạo từ một trang web khác. Spring Security yêu cầu một token không thể đoán trước trên các yêu cầu làm thay đổi trạng thái (POST, PUT, DELETE), thứ mà một trang bên ngoài không thể đọc được. Cơ chế này không liên quan gì đến việc hash mật khẩu, SQL injection hay việc phát hành token.

### #348. Tại sao có thể vô hiệu hóa bảo vệ CSRF cho một REST API chỉ được xác thực bằng header Authorization: Bearer?
**Mức độ:** `Mid-level`

CSRF hoạt động được vì trình duyệt tự động đính kèm cookie và thông tin đăng nhập Basic đã lưu vào các request giả mạo. Một header do JavaScript đặt sẽ không bao giờ được thêm vào cho một trang web khác, nên request giả mạo là ẩn danh. CORS không ngăn các POSTs cross-site đơn giản được gửi đi, và STATELESS không loại bỏ CsrfFilter: bạn vẫn phải gọi csrf.disable().

### #349. Sự khác biệt giữa formLogin() và httpBasic() trong Spring Security là gì?
**Mức độ:** `Mid-level`

formLogin() hiển thị một trang đăng nhập HTML, kiểm tra thông tin đăng nhập một lần khi POST /login và giữ kết quả trong session HTTP. httpBasic() gửi thông tin đăng nhập dạng Base64 trong header Authorization ở mỗi request, không có trang đăng nhập. Không cơ chế nào hash gì cả. Trình duyệt lưu thông tin đăng nhập Basic và tự động gửi lại, nên CSRF vẫn quan trọng đối với các client là trình duyệt.

### #350. Spring Security xử lý các session HTTP theo mặc định như thế nào?
**Mức độ:** `Mid-level`

Theo mặc định, Spring Security sử dụng chiến lược IF_REQUIRED, chỉ tạo một session HTTP khi cần thiết trong quá trình xác thực (ví dụ với formLogin). SecurityContext được lưu trong session thông qua HttpSessionSecurityContextRepository. Sau khi xác thực thành công, session chứa SecurityContext cho phép nhận diện người dùng ở các request tiếp theo mà không cần xác thực lại. Đối với REST API, hãy dùng sessionCreationPolicy(STATELESS) để vô hiệu hóa hoàn toàn các session. Còn có các tùy chọn khác: ALWAYS (luôn tạo), NEVER (không bao giờ tạo nhưng dùng nếu đã tồn tại), STATELESS (bỏ qua session).

### #351. Làm thế nào để truy cập SecurityContext trong một controller Spring để lấy người dùng đã xác thực?
**Mức độ:** `Mid-level`

SecurityContextHolder.getContext().getAuthentication() đọc ngữ cảnh của thread hiện tại, và Spring MVC cũng có thể tiêm Authentication, Principal hoặc UserDetails qua @AuthenticationPrincipal. Ngữ cảnh không phải là một bean, createEmptyContext() trả về một ngữ cảnh rỗng mới, và cookie phiên chỉ là một ID opaque.

### #352. Xác thực Remember-Me hoạt động như thế nào trong Spring Security?
**Mức độ:** `Mid-level`

Remember-Me đặt một cookie có thời hạn dài mà RememberMeAuthenticationFilter dùng để dựng lại thông tin xác thực khi không có phiên nào. TokenBasedRememberMeServices ký username, thời hạn và password bằng một key; PersistentTokenBasedRememberMeServices lưu một series ngẫu nhiên và token trong bảng persistent_logins. Đây không phải là một phiên dài hơn hay một JWT.

### #353. Sự khác biệt giữa STATELESS và IF_REQUIRED cho sessionCreationPolicy trong Spring Security là gì?
**Mức độ:** `Mid-level`

IF_REQUIRED (mặc định) tạo một phiên HTTP nếu cần trong quá trình xác thực và lưu SecurityContext trong đó cho các yêu cầu tiếp theo. STATELESS không bao giờ sử dụng phiên: SecurityContext được tạo lại trên mỗi yêu cầu từ token (JWT, API key) và bị xóa sau khi xử lý. STATELESS phù hợp với REST API dùng xác thực bằng token, nơi mỗi yêu cầu phải chứa credentials. IF_REQUIRED phù hợp với các ứng dụng web truyền thống dùng form login. Với STATELESS, hãy vô hiệu hóa cả CSRF vì nó phụ thuộc vào phiên. STATELESS cải thiện khả năng mở rộng (không có trạng thái phía máy chủ).

### #354. Làm thế nào để tạo nhiều SecurityFilterChain cho các URL patterns khác nhau trong Spring Security 6+?
**Mức độ:** `Mid-level`

Tạo nhiều bean SecurityFilterChain với @Order để xác định thứ tự ưu tiên đánh giá. Dùng http.securityMatcher() để chỉ định URL patterns cho từng chuỗi. Chuỗi khớp đầu tiên được áp dụng, các chuỗi còn lại bị bỏ qua. Ví dụ: @Order(1) cho /api/** (stateless, JWT), @Order(2) cho /admin/** (form login, ROLE_ADMIN), @Order(3) cho /** (form login, tất cả người dùng). Mỗi chuỗi có thể có cấu hình xác thực, phân quyền, CSRF và session riêng. Tránh chồng lấn patterns để ngăn xung đột.

### #355. Tại sao không nên dùng User.withDefaultPasswordEncoder() trong môi trường production?
**Mức độ:** `Mid-level`

withDefaultPasswordEncoder() hash bằng bcrypt, nhưng đối số dạng văn bản thuần vẫn nằm trong mã nguồn đã biên dịch và trong bộ nhớ, nên bất kỳ ai có mã hoặc một heap dump đều đọc được nó. Phương thức này bị đánh dấu deprecated chỉ như một lời cảnh báo và vẫn còn tồn tại. Trong production, hãy hash mật khẩu bên ngoài mã nguồn và chỉ lưu hash.

### #356. Một người dùng có authority ADMIN trong cơ sở dữ liệu, không có tiền tố. Tại sao hasRole("ADMIN") lại từ chối truy cập?
**Mức độ:** `Mid-level`

hasRole("ADMIN") là cách viết tắt của hasAuthority("ROLE_ADMIN"): tiền tố ROLE_ được tự động thêm vào. Hãy lưu ROLE_ADMIN, tạo người dùng bằng roles("ADMIN") (phương thức này tự thêm tiền tố), hoặc dùng hasAuthority("ADMIN"). Quy tắc này hoạt động với mọi nguồn Authentication và không phụ thuộc vào method security.
