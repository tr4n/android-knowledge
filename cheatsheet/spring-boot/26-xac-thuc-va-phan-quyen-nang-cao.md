# 26. Xác thực và phân quyền nâng cao

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 30
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#586** (`Senior`) — Một lớp được gắn @PreAuthorize("hasRole('USER')") và một phương thức của nó được gắn @PreAuthorize("hasRole('ADMIN')"). Quy tắc nào áp dụng cho phương thức đó?
- **#587** (`Senior`) — Ngày nay, một ứng dụng Spring Security 6 hoặc 7 nên dùng annotation nào để kích hoạt bảo mật ở cấp độ phương thức?
- **#588** (`Senior`) — Một endpoint đăng nhập tùy chỉnh xác thực người dùng và thiết lập SecurityContextHolder, nhưng request tiếp theo lại là anonymous. Từ Spring Security 6 trở đi, còn thiếu điều gì?
- **#589** (`Senior`) — Sự khác biệt chính giữa hasRole() và hasAuthority() trong Spring Security là gì?
- **#590** (`Senior`) — Làm thế nào để triển khai một UserDetailsService tùy chỉnh tải người dùng từ cơ sở dữ liệu?
- **#591** (`Senior`) — Trong Spring Security 6+, thành phần được khuyến nghị để cấu hình bảo mật HTTP là gì?
- **#592** (`Senior`) — Một phương thức public của một @Service, không có annotation bảo mật nào, gọi this.purge(), vốn được gắn @PreAuthorize("hasRole('ADMIN')"). Điều gì xảy ra với một người gọi không có ADMIN?
- **#593** (`Senior`) — Trường hợp sử dụng chính của @PostAuthorize so với @PreAuthorize là gì?
- **#594** (`Senior`) — Từ Spring Security 6 trở đi, làm thế nào để đặt các quy tắc phân quyền khác nhau cho từng endpoint trong một SecurityFilterChain duy nhất?
- **#595** (`Senior`) — Sự khác biệt giữa @Secured và @PreAuthorize đối với bảo mật phương thức là gì?
- **#596** (`Senior`) — Làm thế nào để triển khai kiểm soát truy cập dựa trên chủ sở hữu cho một tài nguyên với @PreAuthorize?
- **#597** (`Senior`) — Thành phần Spring Security nào cho phép tùy chỉnh hoàn toàn quá trình xác thực?
- **#598** (`Senior`) — Làm thế nào để lấy người dùng đang kết nối trong một controller Spring Security?
- **#599** (`Senior`) — Trong @PreAuthorize("hasPermission(#doc, 'write')"), điều gì quyết định việc có cấp quyền truy cập hay không?
- **#600** (`Senior`) — Vai trò của một AuthenticationSuccessHandler tùy chỉnh là gì?
- **#601** (`Senior`) — Làm thế nào để triển khai phân quyền dựa trên nhiều roles với @PreAuthorize?
- **#602** (`Senior`) — Làm thế nào để tạo một filter xác thực tùy chỉnh trong Spring Security?
- **#603** (`Senior`) — Exception nào được ném ra khi người dùng cố truy cập một tài nguyên mà không có các quyền cần thiết?
- **#604** (`Senior`) — Bên trong một phương thức được gọi qua @Async, SecurityContextHolder không trả về Authentication nào dù người gọi đã đăng nhập. Tại sao?
- **#605** (`Senior`) — Lợi ích của việc dùng method security (@PreAuthorize) so với URL-based security (requestMatchers) là gì?
- **#606** (`Senior`) — Làm thế nào để mọi ADMIN đều vượt qua các kiểm tra hasRole('USER') mà không phải cấp thêm ROLE_USER cho admin?
- **#607** (`Senior`) — Làm thế nào để kiểm thử một phương thức được bảo mật bằng @PreAuthorize trong một test Spring Boot?
- **#608** (`Senior`) — Từ Spring Security 6 trở đi, contract nào đưa ra các quyết định phân quyền cho authorizeHttpRequests và @EnableMethodSecurity?
- **#609** (`Senior`) — Làm thế nào để tách logic bảo mật phức tạp ra khỏi các annotation @PreAuthorize?
- **#610** (`Senior`) — Một kiểm tra @PreAuthorize từ chối một request anonymous bằng AccessDeniedException. ExceptionTranslationFilter xử lý nó như thế nào?
- **#611** (`Senior`) — Làm thế nào để xử lý lỗi xác thực bằng một AuthenticationFailureHandler tùy chỉnh?
- **#612** (`Senior`) — Annotation nào của Spring Security kiểm tra quyền SAU khi phương thức thực thi trên collection được trả về?
- **#613** (`Senior`) — Tại sao @PostAuthorize không phù hợp với một phương thức service ghi vào cơ sở dữ liệu?
- **#614** (`Senior`) — Đâu là phương pháp tốt nhất để lưu trữ roles và permissions của người dùng trong cơ sở dữ liệu?
- **#615** (`Senior`) — Một ứng dụng cần các quy tắc token stateless cho /api/** và form login cho mọi đường dẫn khác. Cấu hình bảo mật nên được thiết lập như thế nào?

---

## Câu hỏi & Câu trả lời nhanh

### #586. Một lớp được gắn @PreAuthorize("hasRole('USER')") và một phương thức của nó được gắn @PreAuthorize("hasRole('ADMIN')"). Quy tắc nào áp dụng cho phương thức đó?
**Mức độ:** `Senior`

Spring Security tìm annotation trên phương thức trước: một phương thức khai báo @PreAuthorize sẽ ghi đè annotation ở cấp lớp, nên chỉ hasRole('ADMIN') được kiểm tra. Các annotation khác nhau trên cùng một phương thức, như @PreAuthorize và @PostAuthorize, chạy nối tiếp nhau, nhưng cùng một annotation thì không được gộp giữa các cấp.

### #587. Ngày nay, một ứng dụng Spring Security 6 hoặc 7 nên dùng annotation nào để kích hoạt bảo mật ở cấp độ phương thức?
**Mức độ:** `Senior`

@EnableMethodSecurity thay thế @EnableGlobalMethodSecurity đã bị deprecated và được xây dựng trên AuthorizationManager. Nó mặc định kích hoạt @PreAuthorize, @PostAuthorize, @PreFilter và @PostFilter; @Secured cần securedEnabled = true và các annotation JSR-250 cần jsr250Enabled = true. Spring Boot không tự bật nó cho bạn.

### #588. Một endpoint đăng nhập tùy chỉnh xác thực người dùng và thiết lập SecurityContextHolder, nhưng request tiếp theo lại là anonymous. Từ Spring Security 6 trở đi, còn thiếu điều gì?
**Mức độ:** `Senior`

Từ Spring Security 6, SecurityContextHolderFilter chỉ đọc SecurityContext từ SecurityContextRepository và không còn lưu nó khi kết thúc request. Code tự thực hiện xác thực phải gọi saveContext() trên repository, chẳng hạn HttpSessionSecurityContextRepository, nếu không thông tin xác thực sẽ bị mất sau request hiện tại.

### #589. Sự khác biệt chính giữa hasRole() và hasAuthority() trong Spring Security là gì?
**Mức độ:** `Senior`

hasRole() tự động thêm tiền tố 'ROLE_' vào tên được cung cấp (ví dụ: hasRole('ADMIN') kiểm tra 'ROLE_ADMIN'), trong khi hasAuthority() sử dụng tên chính xác như nguyên bản. hasRole() được thiết kế cho các role phân cấp truyền thống, còn hasAuthority() cho các quyền chi tiết. Ví dụ, hasAuthority('user:write') kiểm tra chính xác authority này mà không thêm tiền tố.

### #590. Làm thế nào để triển khai một UserDetailsService tùy chỉnh tải người dùng từ cơ sở dữ liệu?
**Mức độ:** `Senior`

Tạo một lớp @Service triển khai UserDetailsService và inject repository người dùng. Phương thức loadUserByUsername() phải truy vấn cơ sở dữ liệu, ánh xạ entity User sang UserDetails và ném UsernameNotFoundException nếu người dùng không tồn tại. Authorities phải được xây dựng từ các roles/permissions được lưu trữ trong cơ sở dữ liệu.

### #591. Trong Spring Security 6+, thành phần được khuyến nghị để cấu hình bảo mật HTTP là gì?
**Mức độ:** `Senior`

SecurityFilterChain là cách tiếp cận hiện đại trong Spring Security 6+ để cấu hình bảo mật HTTP. Bạn tạo một @Bean SecurityFilterChain với HttpSecurity làm tham số, cấu hình các quy tắc bằng requestMatchers() và trả về http.build(). Cách tiếp cận này thay thế cho việc kế thừa WebSecurityConfigurerAdapter cũ (deprecated) và hỗ trợ tốt hơn cho việc kết hợp và kiểm thử.

### #592. Một phương thức public của một @Service, không có annotation bảo mật nào, gọi this.purge(), vốn được gắn @PreAuthorize("hasRole('ADMIN')"). Điều gì xảy ra với một người gọi không có ADMIN?
**Mức độ:** `Senior`

Method security được áp dụng bởi một proxy Spring AOP bao quanh bean. Một lời gọi qua this đi thẳng tới đối tượng đích, nên interceptor không bao giờ thấy nó và quy tắc không được đánh giá, bất kể loại proxy nào. Hãy đặt quy tắc trên phương thức đầu vào, chuyển phương thức được bảo mật sang một bean khác, hoặc dùng chế độ AspectJ.

### #593. Trường hợp sử dụng chính của @PostAuthorize so với @PreAuthorize là gì?
**Mức độ:** `Senior`

@PostAuthorize chạy phương thức, sau đó đánh giá biểu thức với kết quả được cung cấp dưới dạng returnObject, ví dụ returnObject.ownerId == principal.id. Nếu điều kiện thất bại, AccessDeniedException được ném ra và kết quả không bao giờ được trả về cho bên gọi. Nó chấp nhận hoặc từ chối toàn bộ kết quả và không bao giờ thay đổi kết quả đó.

### #594. Từ Spring Security 6 trở đi, làm thế nào để đặt các quy tắc phân quyền khác nhau cho từng endpoint trong một SecurityFilterChain duy nhất?
**Mức độ:** `Senior`

Sử dụng requestMatchers() để chọn các mẫu URL, sau đó nối chuỗi hasRole(), authenticated() hoặc permitAll(). Các quy tắc được đánh giá theo thứ tự khai báo và quy tắc khớp đầu tiên sẽ được áp dụng, nên các mẫu cụ thể đứng trước và anyRequest() đứng cuối cùng. antMatchers() là cách viết cũ; tài liệu Spring Security hiện tại dùng requestMatchers() thay thế.

### #595. Sự khác biệt giữa @Secured và @PreAuthorize đối với bảo mật phương thức là gì?
**Mức độ:** `Senior`

@Secured chỉ chấp nhận các vai trò đơn giản (ví dụ: @Secured('ROLE_ADMIN')) mà không có biểu thức phức tạp, trong khi @PreAuthorize hỗ trợ đầy đủ các biểu thức SpEL cho các điều kiện nâng cao (hasRole(), principal.id == #userId, v.v.). @PreAuthorize mạnh mẽ và linh hoạt hơn, @Secured đơn giản hơn nhưng hạn chế. @PreAuthorize thường được ưu tiên trong các dự án hiện đại.

### #596. Làm thế nào để triển khai kiểm soát truy cập dựa trên chủ sở hữu cho một tài nguyên với @PreAuthorize?
**Mức độ:** `Senior`

Sử dụng một biểu thức SpEL so sánh đối số của method với người dùng đang kết nối. Ví dụ: @PreAuthorize("#userId == principal.id or hasRole('ADMIN')") cho phép truy cập nếu người dùng là chủ sở hữu hoặc là admin. principal.id chỉ hoạt động khi implementation UserDetails của bạn có thuộc tính id.

### #597. Thành phần Spring Security nào cho phép tùy chỉnh hoàn toàn quá trình xác thực?
**Mức độ:** `Senior`

AuthenticationProvider là interface cho phép tùy chỉnh hoàn toàn quá trình xác thực. Bạn triển khai authenticate(Authentication) để định nghĩa logic tùy chỉnh (xác minh LDAP, đa yếu tố, v.v.) và supports(Class<?>) để chỉ định các loại authentication được hỗ trợ. Sau đó nó được đăng ký trong AuthenticationManager qua HttpSecurity.

### #598. Làm thế nào để lấy người dùng đang kết nối trong một controller Spring Security?
**Mức độ:** `Senior`

Có nhiều cách: chèn Authentication làm tham số method (Spring tự động chèn), dùng @AuthenticationPrincipal trên một tham số UserDetails, hoặc gọi SecurityContextHolder.getContext().getAuthentication(). Cách đầu tiên (Authentication làm tham số) là sạch nhất và dễ kiểm thử. @AuthenticationPrincipal hữu ích để truy cập trực tiếp vào UserDetails tùy chỉnh.

### #599. Trong @PreAuthorize("hasPermission(#doc, 'write')"), điều gì quyết định việc có cấp quyền truy cập hay không?
**Mức độ:** `Senior`

hasPermission() chuyển việc quyết định cho PermissionEvaluator được cấu hình cho method security, truyền vào authentication, đối tượng đích và quyền được yêu cầu. Evaluator mặc định từ chối mọi request, nên các quy tắc ở cấp đối tượng cần implementation của riêng bạn hoặc implementation từ module ACL.

### #600. Vai trò của một AuthenticationSuccessHandler tùy chỉnh là gì?
**Mức độ:** `Senior`

AuthenticationSuccessHandler được gọi khi xác thực thành công: chuyển hướng có điều kiện theo role, phát hành token, ghi log kiểm toán, cập nhật lastLogin. Đăng ký nó bằng http.formLogin((form) -> form.successHandler(handler)), vì lambda DSL là bắt buộc trong Spring Security 7. Handler mặc định chuyển hướng đến trang được yêu cầu ban đầu.

### #601. Làm thế nào để triển khai phân quyền dựa trên nhiều roles với @PreAuthorize?
**Mức độ:** `Senior`

Sử dụng các toán tử logic 'or' và 'and' trong biểu thức SpEL. Ví dụ: @PreAuthorize("hasRole('ADMIN') or hasRole('MODERATOR')") cho phép ADMIN HOẶC MODERATOR. Để yêu cầu nhiều roles: @PreAuthorize("hasRole('USER') and hasAuthority('premium')"). Bạn cũng có thể dùng hasAnyRole('ADMIN', 'MODERATOR') tương đương với 'or'.

### #602. Làm thế nào để tạo một filter xác thực tùy chỉnh trong Spring Security?
**Mức độ:** `Senior`

Kế thừa OncePerRequestFilter và triển khai doFilterInternal(): đọc credentials, xác thực chúng bằng AuthenticationManager và đặt kết quả vào SecurityContextHolder. Đăng ký nó bằng http.addFilterBefore() hoặc addFilterAfter(). Spring Boot cũng đăng ký mọi bean Filter vào servlet container, nên một filter @Component có thể chạy hai lần.

### #603. Exception nào được ném ra khi người dùng cố truy cập một tài nguyên mà không có các quyền cần thiết?
**Mức độ:** `Senior`

AccessDeniedException được Spring Security ném ra khi người dùng đã được xác thực nhưng thiếu các quyền cần thiết. Nó có thể được chặn bằng một AccessDeniedHandler tùy chỉnh để trả về phản hồi custom (ví dụ: JSON với status 403). Nó khác với AuthenticationException dành cho người dùng chưa xác thực (401).

### #604. Bên trong một phương thức được gọi qua @Async, SecurityContextHolder không trả về Authentication nào dù người gọi đã đăng nhập. Tại sao?
**Mức độ:** `Senior`

Theo mặc định, SecurityContextHolder dùng chiến lược ThreadLocal, và @Async chuyển lời gọi sang một thread của executor vốn không bao giờ nhận được context của người gọi. Bọc executor bằng DelegatingSecurityContextAsyncTaskExecutor sẽ sao chép SecurityContext sang từng tác vụ, nhờ đó method security và việc kiểm toán thấy đúng người dùng.

### #605. Lợi ích của việc dùng method security (@PreAuthorize) so với URL-based security (requestMatchers) là gì?
**Mức độ:** `Senior`

Method security cung cấp độ chi tiết cao hơn: SpEL có thể đọc các đối số phương thức (#userId), principal và các bean nghiệp vụ, và quy tắc bảo vệ phương thức bất kể controller, job hay listener nào gọi nó qua proxy của Spring. Các quy tắc URL đơn giản hơn và chặn request sớm hơn, nhưng chúng chỉ quyết định dựa trên HTTP request, không có các đối số phương thức.

### #606. Làm thế nào để mọi ADMIN đều vượt qua các kiểm tra hasRole('USER') mà không phải cấp thêm ROLE_USER cho admin?
**Mức độ:** `Senior`

Một bean RoleHierarchy, ví dụ RoleHierarchyImpl.fromHierarchy("ROLE_ADMIN > ROLE_USER"), khiến ROLE_ADMIN bao hàm ROLE_USER khi kiểm tra authorities, nên admin vượt qua hasRole('USER') mà không cần cấp thêm lần nữa. Nó áp dụng cho authorizeHttpRequests; với @PreAuthorize, tài liệu còn thiết lập nó trên method security expression handler.

### #607. Làm thế nào để kiểm thử một phương thức được bảo mật bằng @PreAuthorize trong một test Spring Boot?
**Mức độ:** `Senior`

@WithMockUser, từ spring-security-test, đặt một người dùng đã xác thực giả lập vào SecurityContext, và roles = "ADMIN" cấp ROLE_ADMIN, nên @PreAuthorize nhận ra nó. addFilters = false chỉ loại bỏ các filter của MockMvc, không phải method security; @WithAnonymousUser không có role nào; @WithUserDetails yêu cầu người dùng đã tồn tại sẵn trong UserDetailsService.

### #608. Từ Spring Security 6 trở đi, contract nào đưa ra các quyết định phân quyền cho authorizeHttpRequests và @EnableMethodSecurity?
**Mức độ:** `Senior`

AuthorizationManager thay thế AccessDecisionManager và AccessDecisionVoter: AuthorizationFilter và các interceptor của method security gọi nó để cho phép hoặc từ chối. API voter là legacy và, trong Spring Security 7, nằm trong module riêng spring-security-access. AuthenticationManager chỉ xác minh danh tính, không bao giờ kiểm tra quyền.

### #609. Làm thế nào để tách logic bảo mật phức tạp ra khỏi các annotation @PreAuthorize?
**Mức độ:** `Senior`

Tạo một @Service hoặc @Component với các phương thức public triển khai logic bảo mật phức tạp, sau đó gọi chúng trong @PreAuthorize bằng @beanName.methodName(). Ví dụ: @PreAuthorize("@documentSecurityService.canEdit(#docId, principal)"). Cách tiếp cận này cải thiện khả năng kiểm thử, tái sử dụng và tránh các biểu thức SpEL quá phức tạp.

### #610. Một kiểm tra @PreAuthorize từ chối một request anonymous bằng AccessDeniedException. ExceptionTranslationFilter xử lý nó như thế nào?
**Mức độ:** `Senior`

ExceptionTranslationFilter bắt AccessDeniedException được ném ra ở phía sau trong chuỗi filter. Nếu người dùng hiện tại là anonymous, nó coi vấn đề là thiếu xác thực và gọi AuthenticationEntryPoint, dẫn đến 401 hoặc chuyển hướng đến trang đăng nhập. Chỉ người dùng đã xác thực mới đi tới AccessDeniedHandler và nhận 403.

### #611. Làm thế nào để xử lý lỗi xác thực bằng một AuthenticationFailureHandler tùy chỉnh?
**Mức độ:** `Senior`

Triển khai onAuthenticationFailure() để trả về JSON 401, ghi log lần thử hoặc đếm số lần thất bại, sau đó đăng ký handler bằng http.formLogin((form) -> form.failureHandler(handler)), vì lambda DSL là bắt buộc trong Spring Security 7. Theo mặc định, Spring chuyển hướng đến /login?error. Với form login, AuthenticationEntryPoint xử lý truy cập chưa xác thực, chứ không phải một lần đăng nhập thất bại.

### #612. Annotation nào của Spring Security kiểm tra quyền SAU khi phương thức thực thi trên collection được trả về?
**Mức độ:** `Senior`

@PostFilter lọc các phần tử của một collection được trả về theo một biểu thức SpEL. Ví dụ: @PostFilter("filterObject.ownerId == principal.id") chỉ giữ lại các phần tử thuộc về người dùng. Mỗi phần tử có thể truy cập qua 'filterObject'. Khác với @PostAuthorize vốn cho phép hoặc từ chối toàn bộ kết quả, @PostFilter lọc từng phần tử một.

### #613. Tại sao @PostAuthorize không phù hợp với một phương thức service ghi vào cơ sở dữ liệu?
**Mức độ:** `Senior`

@PostAuthorize chạy phương thức trước rồi mới đánh giá biểu thức, với kết quả là returnObject. Nếu phương thức đã ghi vào cơ sở dữ liệu, việc từ chối diễn ra sau tác dụng phụ, điều mà tài liệu Spring Security cảnh báo. Hãy dùng @PreAuthorize cho thao tác ghi và giữ @PostAuthorize cho thao tác đọc.

### #614. Đâu là phương pháp tốt nhất để lưu trữ roles và permissions của người dùng trong cơ sở dữ liệu?
**Mức độ:** `Senior`

Tạo quan hệ many-to-many giữa User và Role thông qua bảng nối user_roles, sau đó tạo quan hệ many-to-many giữa Role và Permission. Cách tiếp cận này cho phép quản lý permission linh hoạt (thêm/xóa mà không cần thay đổi mã), tái sử dụng role và tạo thuận lợi cho việc kiểm toán. Permissions được nạp qua UserDetailsService và chuyển đổi thành GrantedAuthority.

### #615. Một ứng dụng cần các quy tắc token stateless cho /api/** và form login cho mọi đường dẫn khác. Cấu hình bảo mật nên được thiết lập như thế nào?
**Mức độ:** `Senior`

FilterChainProxy dùng SecurityFilterChain đầu tiên có securityMatcher khớp với request, nên chain cho /api/** cần matcher của nó và một giá trị @Order nhỏ hơn để được thử trước, còn chain bắt tất cả đứng cuối. Session policy, CSRF và cơ chế đăng nhập được thiết lập theo từng chain, không theo từng quy tắc requestMatchers.
