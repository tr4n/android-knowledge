# 09. Security & Authentication

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 0 | Mid-level: 26 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#175** (`Mid-level`) — Vai trò chính của một firewall trong component Security của Symfony là gì?
- **#176** (`Mid-level`) — User Provider trong Symfony Security là gì?
- **#177** (`Mid-level`) — Lớp User phải triển khai interface nào để được sử dụng với Symfony Security?
- **#178** (`Mid-level`) — Làm thế nào để định nghĩa kiểm soát truy cập dựa trên vai trò trong security.yaml?
- **#179** (`Mid-level`) — Sự khác biệt giữa xác thực (authentication) và phân quyền (authorization) trong Symfony Security là gì?
- **#180** (`Mid-level`) — Symfony khuyến nghị thuật toán hashing nào cho mật khẩu kể từ phiên bản 5.3+?
- **#181** (`Mid-level`) — Làm thế nào để sử dụng thuộc tính #[IsGranted] để bảo vệ một action của controller?
- **#182** (`Mid-level`) — Voter trong Symfony Security là gì và khi nào nên sử dụng nó?
- **#183** (`Mid-level`) — Ba giá trị trả về có thể có của một Voter là gì?
- **#184** (`Mid-level`) — Phân cấp vai trò trong Symfony hoạt động như thế nào?
- **#185** (`Mid-level`) — Authenticator trong hệ thống bảo mật mới của Symfony là gì?
- **#186** (`Mid-level`) — Làm thế nào để lấy người dùng hiện đang đăng nhập trong một controller Symfony?
- **#187** (`Mid-level`) — Làm thế nào để cấu hình chức năng 'Remember Me' trong Symfony?
- **#188** (`Mid-level`) — Nên sử dụng service nào để hash mật khẩu thủ công trong Symfony?
- **#189** (`Mid-level`) — Làm thế nào để kiểm tra xem một người dùng có vai trò cụ thể trong một template Twig?
- **#190** (`Mid-level`) — Chiến lược quyết định mặc định cho Voter trong Symfony là gì?
- **#191** (`Mid-level`) — Làm thế nào để triển khai xác thực JWT trong một API Symfony?
- **#192** (`Mid-level`) — Vai trò của phương thức supports() trong một Authenticator tùy chỉnh là gì?
- **#193** (`Mid-level`) — Làm thế nào để xử lý xác thực OAuth2 với các provider bên ngoài trong Symfony?
- **#194** (`Mid-level`) — Nên ném exception nào để từ chối truy cập vào một tài nguyên trong một controller Symfony?
- **#195** (`Mid-level`) — Làm thế nào để cấu hình một firewall stateless cho một REST API trong Symfony?
- **#196** (`Mid-level`) — Làm thế nào để triển khai một Voter tùy chỉnh để kiểm tra quyền sở hữu tài nguyên?
- **#197** (`Mid-level`) — Sự khác biệt giữa IS_AUTHENTICATED_FULLY và IS_AUTHENTICATED_REMEMBERED là gì?
- **#198** (`Mid-level`) — Làm thế nào để bảo mật một form đăng nhập chống lại các cuộc tấn công brute force?
- **#199** (`Mid-level`) — Làm thế nào để sử dụng các biểu thức bảo mật trong Symfony cho các quy tắc phức tạp?
- **#200** (`Mid-level`) — Làm thế nào để triển khai logout trong Symfony với một token CSRF?

---

## Câu hỏi & Câu trả lời nhanh

### #175. Vai trò chính của một firewall trong component Security của Symfony là gì?
**Mức độ:** `Mid-level`

Một firewall trong Symfony định nghĩa một vùng bảo mật cho một phần của ứng dụng. Nó xác định cách người dùng được xác thực (form, token, API key) và những URL nào được bảo vệ. Mỗi firewall có thể có cấu hình xác thực riêng và user provider riêng.

### #176. User Provider trong Symfony Security là gì?
**Mức độ:** `Mid-level`

User Provider chịu trách nhiệm tải thông tin người dùng từ một nguồn dữ liệu (cơ sở dữ liệu, LDAP, API bên ngoài). Nó triển khai UserProviderInterface và cung cấp các phương thức để tải người dùng theo định danh hoặc làm mới dữ liệu người dùng từ session.

### #177. Lớp User phải triển khai interface nào để được sử dụng với Symfony Security?
**Mức độ:** `Mid-level`

Lớp User phải triển khai UserInterface, định nghĩa các phương thức thiết yếu: getUserIdentifier() cho định danh duy nhất, getRoles() cho các vai trò và eraseCredentials() để xóa dữ liệu nhạy cảm. PasswordAuthenticatedUserInterface cũng cần thiết cho xác thực bằng mật khẩu.

### #178. Làm thế nào để định nghĩa kiểm soát truy cập dựa trên vai trò trong security.yaml?
**Mức độ:** `Mid-level`

Phần access_control trong security.yaml cho phép định nghĩa các quy tắc kiểm soát truy cập. Mỗi quy tắc chỉ định một pattern URL và các vai trò bắt buộc. Các quy tắc được đánh giá theo thứ tự và quy tắc khớp đầu tiên được áp dụng. Tiền tố ROLE_ là bắt buộc đối với các vai trò.

### #179. Sự khác biệt giữa xác thực (authentication) và phân quyền (authorization) trong Symfony Security là gì?
**Mức độ:** `Mid-level`

Xác thực kiểm tra danh tính của người dùng (bạn là ai?) qua login/password, token, v.v. Phân quyền xác định người dùng đã xác thực có thể làm gì (bạn có được phép không?). Xác thực luôn diễn ra trước phân quyền trong quy trình bảo mật.

### #180. Symfony khuyến nghị thuật toán hashing nào cho mật khẩu kể từ phiên bản 5.3+?
**Mức độ:** `Mid-level`

Symfony khuyến nghị thuật toán 'auto', hiện sử dụng bcrypt hoặc sodium (Argon2) tùy theo khả năng có sẵn. Tùy chọn 'auto' cho phép Symfony chọn thuật toán tốt nhất hiện có và tự động di chuyển các hash trong quá trình cập nhật. Điều này đảm bảo bảo mật tối ưu mà không cần cấu hình thủ công.

### #181. Làm thế nào để sử dụng thuộc tính #[IsGranted] để bảo vệ một action của controller?
**Mức độ:** `Mid-level`

Thuộc tính #[IsGranted] của Symfony cho phép khai báo các quyền cần thiết trực tiếp trên một phương thức controller hoặc toàn bộ lớp. Nó chấp nhận một vai trò (ROLE_ADMIN), một biểu thức bảo mật, hoặc một thuộc tính voter. Nếu truy cập bị từ chối, một AccessDeniedException sẽ được ném ra tự động.

### #182. Voter trong Symfony Security là gì và khi nào nên sử dụng nó?
**Mức độ:** `Mid-level`

Voter là một service triển khai logic phân quyền tùy chỉnh cho các quyết định phức tạp. Nó được dùng khi các vai trò đơn giản không đủ, ví dụ để kiểm tra xem người dùng có thể chỉnh sửa một bài viết cụ thể mà họ là tác giả hay không. Voter nhận thuộc tính cần kiểm tra và subject liên quan.

### #183. Ba giá trị trả về có thể có của một Voter là gì?
**Mức độ:** `Mid-level`

Một Voter có thể trả về ACCESS_GRANTED để cho phép truy cập, ACCESS_DENIED để từ chối, hoặc ACCESS_ABSTAIN để bỏ phiếu trắng (để các Voter khác quyết định). Chiến lược mặc định 'affirmative' cấp quyền truy cập nếu ít nhất một Voter bỏ phiếu thuận và không có Voter nào bỏ phiếu chống một cách rõ ràng.

### #184. Phân cấp vai trò trong Symfony hoạt động như thế nào?
**Mức độ:** `Mid-level`

Phân cấp vai trò cho phép định nghĩa các quan hệ kế thừa giữa các vai trò. Ví dụ, ROLE_ADMIN có thể kế thừa từ ROLE_USER. Điều này có nghĩa là người dùng có ROLE_ADMIN tự động có tất cả các đặc quyền của ROLE_USER. Cấu hình được thực hiện trong role_hierarchy của security.yaml.

### #185. Authenticator trong hệ thống bảo mật mới của Symfony là gì?
**Mức độ:** `Mid-level`

Authenticator là một lớp xử lý toàn bộ quá trình xác thực ở một nơi. Nó mở rộng AbstractAuthenticator và triển khai các phương thức như supports(), authenticate(), onAuthenticationSuccess() và onAuthenticationFailure(). Hệ thống này đã thay thế Guard Authenticators trong Symfony 5.3+.

### #186. Làm thế nào để lấy người dùng hiện đang đăng nhập trong một controller Symfony?
**Mức độ:** `Mid-level`

Trong một controller mở rộng AbstractController, phương thức $this->getUser() trả về người dùng đã đăng nhập hoặc null nếu không có người dùng nào được xác thực. Cũng có thể tiêm Security và dùng $security->getUser() hoặc sử dụng tiêm thông qua thuộc tính #[CurrentUser] trên một tham số.

### #187. Làm thế nào để cấu hình chức năng 'Remember Me' trong Symfony?
**Mức độ:** `Mid-level`

Chức năng Remember Me được cấu hình trong firewall của security.yaml với khóa remember_me. Nó yêu cầu một secret, một lifetime, và tùy chọn một service để lưu trữ các token. Một checkbox 'remember_me' trong form đăng nhập kích hoạt tính năng này cho người dùng.

### #188. Nên sử dụng service nào để hash mật khẩu thủ công trong Symfony?
**Mức độ:** `Mid-level`

Service UserPasswordHasherInterface (trước đây là UserPasswordEncoderInterface) cho phép hash một mật khẩu theo cấu hình của user provider. Phương thức hashPassword() nhận người dùng và mật khẩu dạng văn bản thuần, trả về hash. Điều này đảm bảo tính nhất quán với thuật toán được cấu hình trong security.yaml.

### #189. Làm thế nào để kiểm tra xem một người dùng có vai trò cụ thể trong một template Twig?
**Mức độ:** `Mid-level`

Hàm is_granted() trong Twig cho phép kiểm tra quyền của người dùng. Nó chấp nhận một vai trò, một biểu thức bảo mật, hoặc một thuộc tính Voter với subject tùy chọn. Hàm này hoạt động giống như phương thức isGranted() trong các controller.

### #190. Chiến lược quyết định mặc định cho Voter trong Symfony là gì?
**Mức độ:** `Mid-level`

Chiến lược mặc định là 'affirmative': quyền truy cập được cấp ngay khi ít nhất một Voter bỏ phiếu ACCESS_GRANTED. Các chiến lược khác là 'consensus' (đa số phiếu) và 'unanimous' (tất cả các Voter phải cấp quyền truy cập). Chiến lược được cấu hình trong security.yaml dưới access_decision_manager.

### #191. Làm thế nào để triển khai xác thực JWT trong một API Symfony?
**Mức độ:** `Mid-level`

Xác thực JWT trong Symfony thường được triển khai với bundle lexik/jwt-authentication-bundle. Bạn cần cấu hình khóa công khai/riêng tư, tạo một endpoint login để tạo ra token, và cấu hình một firewall với tham số jwt để xác thực token trên các route API được bảo vệ.

### #192. Vai trò của phương thức supports() trong một Authenticator tùy chỉnh là gì?
**Mức độ:** `Mid-level`

Phương thức supports() xác định liệu Authenticator có nên xử lý yêu cầu hiện tại hay không. Nó trả về true nếu Authenticator có thể xử lý yêu cầu này (ví dụ, sự hiện diện của header Authorization), ngược lại trả về false. Nếu supports() trả về false, authenticate() sẽ không được gọi và Authenticator tiếp theo sẽ được kiểm tra.

### #193. Làm thế nào để xử lý xác thực OAuth2 với các provider bên ngoài trong Symfony?
**Mức độ:** `Mid-level`

Xác thực OAuth2 thường được triển khai với bundle knpuniversity/oauth2-client-bundle cung cấp các client cho Google, Facebook, GitHub, v.v. Luồng gồm việc chuyển hướng đến provider, lấy access token, rồi tải hoặc tạo người dùng cục bộ với thông tin của provider.

### #194. Nên ném exception nào để từ chối truy cập vào một tài nguyên trong một controller Symfony?
**Mức độ:** `Mid-level`

AccessDeniedException nên được ném ra để từ chối truy cập. Nó kích hoạt cơ chế xử lý lỗi 403. Phương thức trợ giúp $this->denyAccessUnlessGranted() đơn giản hóa quá trình này bằng cách kiểm tra một quyền và tự động ném exception nếu điều kiện không được đáp ứng.

### #195. Làm thế nào để cấu hình một firewall stateless cho một REST API trong Symfony?
**Mức độ:** `Mid-level`

Một firewall stateless không lưu trữ xác thực trong session PHP. Bạn phải đặt stateless: true trong cấu hình firewall. Mỗi yêu cầu phải chứa thông tin xác thực (token JWT, API key). Điều này cần thiết cho các REST API phải duy trì trạng thái stateless giữa các yêu cầu.

### #196. Làm thế nào để triển khai một Voter tùy chỉnh để kiểm tra quyền sở hữu tài nguyên?
**Mức độ:** `Mid-level`

Một Voter tùy chỉnh mở rộng Voter và triển khai supports() để định nghĩa các thuộc tính/subject được xử lý, và voteOnAttribute() cho logic quyết định. Để kiểm tra quyền sở hữu, hãy so sánh tác giả của tài nguyên với người dùng đã đăng nhập. Voter được tự động gắn tag và được isGranted() sử dụng.

### #197. Sự khác biệt giữa IS_AUTHENTICATED_FULLY và IS_AUTHENTICATED_REMEMBERED là gì?
**Mức độ:** `Mid-level`

IS_AUTHENTICATED_FULLY có nghĩa là người dùng đã xác thực trong session này (đăng nhập rõ ràng). IS_AUTHENTICATED_REMEMBERED cũng bao gồm những người dùng được xác thực qua cookie 'remember me'. Đối với các hành động nhạy cảm (đổi mật khẩu), nên yêu cầu IS_AUTHENTICATED_FULLY.

### #198. Làm thế nào để bảo mật một form đăng nhập chống lại các cuộc tấn công brute force?
**Mức độ:** `Mid-level`

Symfony cung cấp component RateLimiter để giới hạn các lần thử đăng nhập. Bạn có thể cấu hình một bộ giới hạn dựa trên IP hoặc username trong firewall với login_throttling. Sau một số lần thất bại nhất định, quyền truy cập bị chặn tạm thời. Điều này bảo vệ chống lại các cuộc tấn công từ điển và brute force.

### #199. Làm thế nào để sử dụng các biểu thức bảo mật trong Symfony cho các quy tắc phức tạp?
**Mức độ:** `Mid-level`

Các biểu thức bảo mật cho phép định nghĩa các quy tắc phức tạp với một ngôn ngữ biểu thức. Bạn có thể dùng is_granted(), is_authenticated(), user, subject, v.v. Chúng được dùng trong access_control, #[IsGranted], hoặc với isGranted(). Ví dụ: is_granted('ROLE_ADMIN') or (is_granted('ROLE_USER') and user == subject.author).

### #200. Làm thế nào để triển khai logout trong Symfony với một token CSRF?
**Mức độ:** `Mid-level`

Logout được cấu hình trong firewall với khóa logout và path đến route logout. Bảo vệ CSRF được bật bằng csrf_token_generator và csrf_parameter. Trong template, liên kết logout phải bao gồm token được tạo bởi csrf_token('logout'). Điều này ngăn chặn các cuộc tấn công đăng xuất ép buộc.
