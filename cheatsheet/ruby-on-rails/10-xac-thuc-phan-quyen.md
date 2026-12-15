# 10. Xác thực & Phân quyền

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#203** (`Mid-level`) — Devise là gì trong hệ sinh thái Rails?
- **#204** (`Mid-level`) — Những module Devise nào được sử dụng phổ biến nhất trong một ứng dụng Rails tiêu chuẩn?
- **#205** (`Mid-level`) — Làm thế nào để bảo vệ một action của controller để chỉ người dùng đã đăng nhập với Devise mới truy cập được?
- **#206** (`Mid-level`) — Helper Devise nào cho phép truy cập người dùng đang đăng nhập trong một view hoặc controller?
- **#207** (`Mid-level`) — Làm thế nào để tùy chỉnh các view của Devise (biểu mẫu đăng nhập, đăng ký, v.v.) trong ứng dụng Rails?
- **#208** (`Mid-level`) — Vai trò của module confirmable của Devise là gì và nó hoạt động như thế nào?
- **#209** (`Mid-level`) — Làm thế nào để cấu hình Devise cho phép người dùng đăng nhập bằng tên người dùng thay vì email?
- **#210** (`Mid-level`) — has_secure_password trong Rails là gì và khi nào nên dùng nó thay vì Devise?
- **#211** (`Mid-level`) — Phương thức authenticate do has_secure_password cung cấp hoạt động như thế nào?
- **#212** (`Mid-level`) — Rails xử lý phiên người dùng theo mặc định như thế nào và chúng được lưu trữ ở đâu?
- **#213** (`Mid-level`) — Sự khác biệt giữa session và cookies trong Rails để lưu thông tin người dùng là gì?
- **#214** (`Mid-level`) — Làm thế nào để triển khai tính năng 'Ghi nhớ tôi' với has_secure_password mà không dùng Devise?
- **#215** (`Mid-level`) — Tại sao nên dùng JWT (JSON Web Tokens) cho xác thực API Rails thay vì các phiên truyền thống?
- **#216** (`Mid-level`) — Gem nào thường được dùng để triển khai xác thực JWT trong một API Rails?
- **#217** (`Mid-level`) — Token JWT thường được truyền trong các request API Rails như thế nào?
- **#218** (`Mid-level`) — Làm thế nào để xử lý việc hết hạn và gia hạn token JWT trong một API Rails?
- **#219** (`Mid-level`) — Sự khác biệt giữa xác thực và phân quyền trong ngữ cảnh của một ứng dụng Rails là gì?
- **#220** (`Mid-level`) — Pundit là gì và nó sử dụng cách tiếp cận nào để quản lý phân quyền trong Rails?
- **#221** (`Mid-level`) — Làm thế nào để dùng Pundit để lọc các bản ghi mà người dùng có thể xem (scoping)?
- **#222** (`Mid-level`) — CanCanCan là gì và nó khác Pundit như thế nào về phân quyền?
- **#223** (`Mid-level`) — CanCanCan cho phép tải và phân quyền tài nguyên tự động trong các controller như thế nào?
- **#224** (`Mid-level`) — Khi nào nên chọn Pundit thay vì CanCanCan cho phân quyền trong một dự án Rails?

---

## Câu hỏi & Câu trả lời nhanh

### #203. Devise là gì trong hệ sinh thái Rails?
**Mức độ:** `Mid-level`

Devise là một gem xác thực linh hoạt và đầy đủ cho Rails, được xây dựng trên Warden. Nó cung cấp các module được cấu hình sẵn để xử lý đăng ký, đăng nhập, khôi phục mật khẩu, xác nhận email, khóa tài khoản và hơn thế nữa. Devise là giải pháp xác thực phổ biến nhất trong hệ sinh thái Rails nhờ sự dễ dàng tích hợp và tính module hóa.

### #204. Những module Devise nào được sử dụng phổ biến nhất trong một ứng dụng Rails tiêu chuẩn?
**Mức độ:** `Mid-level`

Devise cung cấp một kiến trúc module hóa, trong đó mỗi tính năng là một module có thể tách rời. Các module phổ biến nhất là database_authenticatable (xác thực bằng mật khẩu), registerable (đăng ký), recoverable (khôi phục mật khẩu), rememberable (cookie 'ghi nhớ tôi'), validatable (xác thực email và mật khẩu), confirmable (xác nhận email) và lockable (khóa sau khi thất bại).

### #205. Làm thế nào để bảo vệ một action của controller để chỉ người dùng đã đăng nhập với Devise mới truy cập được?
**Mức độ:** `Mid-level`

Devise cung cấp helper authenticate_user! có thể được sử dụng như một before_action trong các controller. Bộ lọc này kiểm tra xem người dùng đã đăng nhập hay chưa và chuyển hướng đến trang đăng nhập nếu chưa. Nó có thể được áp dụng cho tất cả các action hoặc giới hạn bằng only hoặc except. Tên helper phụ thuộc vào model (authenticate_admin! cho model Admin).

### #206. Helper Devise nào cho phép truy cập người dùng đang đăng nhập trong một view hoặc controller?
**Mức độ:** `Mid-level`

Devise tự động cung cấp helper current_user trả về instance của người dùng đã đăng nhập hoặc nil nếu không có ai đăng nhập. Helper này có sẵn trong các controller và view. Tên helper phụ thuộc vào model Devise được sử dụng (current_admin cho model Admin). Nó đi kèm với user_signed_in? để kiểm tra trạng thái đăng nhập.

### #207. Làm thế nào để tùy chỉnh các view của Devise (biểu mẫu đăng nhập, đăng ký, v.v.) trong ứng dụng Rails?
**Mức độ:** `Mid-level`

Lệnh rails generate devise:views sao chép tất cả các view của Devise vào thư mục app/views/devise của ứng dụng. Sau đó, các view này có thể được chỉnh sửa tự do. Cũng có thể tạo view cho một scope cụ thể với rails generate devise:views users. Để tùy chỉnh các controller, sử dụng rails generate devise:controllers users.

### #208. Vai trò của module confirmable của Devise là gì và nó hoạt động như thế nào?
**Mức độ:** `Mid-level`

Module confirmable của Devise thêm một bước xác minh email trong quá trình đăng ký. Một token duy nhất được tạo và gửi qua email cho người dùng. Tài khoản vẫn không hoạt động cho đến khi người dùng nhấp vào liên kết xác nhận. Module này thêm các trường confirmation_token, confirmed_at và confirmation_sent_at vào model người dùng. Nó cũng cho phép hạn chế truy cập cho đến khi tài khoản được xác nhận.

### #209. Làm thế nào để cấu hình Devise cho phép người dùng đăng nhập bằng tên người dùng thay vì email?
**Mức độ:** `Mid-level`

Để thay đổi khóa xác thực trong Devise, hãy sửa config.authentication_keys trong config/initializers/devise.rb để chỉ định trường mong muốn (ví dụ: [:username]). Trường này cũng phải tồn tại trong bảng users và là duy nhất. Để cho phép đăng nhập bằng email HOẶC username, hãy sử dụng phương thức tùy chỉnh find_for_database_authentication trong model User.

### #210. has_secure_password trong Rails là gì và khi nào nên dùng nó thay vì Devise?
**Mức độ:** `Mid-level`

has_secure_password là một phương thức ActiveModel gốc của Rails bổ sung các tính năng xác thực cơ bản cho một model. Nó yêu cầu một cột password_digest và gem bcrypt. Nó cung cấp các phương thức password=, password_confirmation= và authenticate. Dùng has_secure_password cho nhu cầu đơn giản hoặc kiểm soát hoàn toàn, Devise cho các tính năng đầy đủ (khôi phục mật khẩu, xác nhận email, v.v.).

### #211. Phương thức authenticate do has_secure_password cung cấp hoạt động như thế nào?
**Mức độ:** `Mid-level`

Phương thức authenticate nhận một mật khẩu dạng văn bản thuần làm đối số và so sánh nó với hash được lưu trong password_digest bằng bcrypt. Nếu mật khẩu khớp, nó trả về instance của người dùng. Ngược lại, nó trả về false. Phương thức này thường được dùng trong các session controller để xác minh thông tin đăng nhập: user.authenticate(params[:password]).

### #212. Rails xử lý phiên người dùng theo mặc định như thế nào và chúng được lưu trữ ở đâu?
**Mức độ:** `Mid-level`

Theo mặc định, Rails sử dụng cookie store cho các phiên. Dữ liệu phiên được tuần tự hóa, ký mật mã bằng secret_key_base và lưu trong cookie phía client. Cách tiếp cận này hiệu quả vì không cần lưu trữ trên máy chủ, nhưng giới hạn về kích thước (tối đa 4KB). Đối với các phiên lớn hơn, có thể dùng ActiveRecord, Redis hoặc Memcached làm session store.

### #213. Sự khác biệt giữa session và cookies trong Rails để lưu thông tin người dùng là gì?
**Mức độ:** `Mid-level`

Phiên Rails là một hash trừu tượng có thể sử dụng các backend khác nhau (cookie, database, Redis). Nó được tự động ký/mã hóa. Cookies là các cặp khóa-giá trị được lưu phía trình duyệt với khả năng kiểm soát chi tiết về thời hạn, miền và các cờ bảo mật. Phiên lý tưởng cho dữ liệu nhạy cảm tạm thời, cookies cho các tùy chọn lâu dài hoặc token 'ghi nhớ tôi'.

### #214. Làm thế nào để triển khai tính năng 'Ghi nhớ tôi' với has_secure_password mà không dùng Devise?
**Mức độ:** `Mid-level`

Để triển khai 'remember me' thủ công, hãy tạo một token bảo mật duy nhất (remember_token) được lưu trong cơ sở dữ liệu cùng với digest của nó. Tạo một cookie cố định đã ký chứa user_id và token. Trên mỗi request, nếu không có phiên hoạt động, hãy xác minh cookie và xác thực qua token. Quan trọng: tạo lại token mỗi lần đăng nhập để ngăn session fixation. Sử dụng SecureRandom.urlsafe_base64 để tạo token.

### #215. Tại sao nên dùng JWT (JSON Web Tokens) cho xác thực API Rails thay vì các phiên truyền thống?
**Mức độ:** `Mid-level`

JWT lý tưởng cho API vì chúng không lưu trạng thái (stateless): máy chủ không cần lưu trạng thái phiên. Token chứa tất cả thông tin cần thiết (claims) và tự xác minh qua chữ ký. Điều này tạo thuận lợi cho việc mở rộng theo chiều ngang và tích hợp với các client di động hoặc SPA. Các phiên dựa trên cookie yêu cầu lưu trữ trên máy chủ và gây ra các vấn đề CORS với client bên ngoài.

### #216. Gem nào thường được dùng để triển khai xác thực JWT trong một API Rails?
**Mức độ:** `Mid-level`

Gem jwt là gem được dùng phổ biến nhất để mã hóa và giải mã token JWT trong Ruby. Nó cho phép tạo token với payload tùy chỉnh và khóa bí mật, rồi xác minh chúng. Đối với giải pháp đầy đủ hơn, gem devise-jwt tích hợp JWT với Devise. Các lựa chọn thay thế khác bao gồm knock và rodauth-rails. Việc lựa chọn phụ thuộc vào mức độ tùy chỉnh mong muốn.

### #217. Token JWT thường được truyền trong các request API Rails như thế nào?
**Mức độ:** `Mid-level`

Token JWT thường được truyền trong header HTTP Authorization với schema Bearer: 'Authorization: Bearer <token>'. Quy ước này đã được chuẩn hóa (RFC 6750) và cho phép máy chủ dễ dàng trích xuất token. Ở phía Rails, request.headers['Authorization'] lấy header, sau đó trích xuất token bằng cách loại bỏ tiền tố 'Bearer '. Tránh truyền token trong URL vì lý do bảo mật.

### #218. Làm thế nào để xử lý việc hết hạn và gia hạn token JWT trong một API Rails?
**Mức độ:** `Mid-level`

Claim 'exp' trong payload JWT xác định ngày hết hạn. Ở phía Rails, khi giải mã, gem jwt sẽ phát sinh lỗi JWT::ExpiredSignature nếu token đã hết hạn. Để gia hạn, có hai chiến lược chính: một endpoint refresh phát hành token mới trước khi hết hạn, hoặc một hệ thống refresh token riêng có thời gian sống dài hơn được lưu trong cơ sở dữ liệu. Cách tiếp cận thứ hai an toàn hơn.

### #219. Sự khác biệt giữa xác thực và phân quyền trong ngữ cảnh của một ứng dụng Rails là gì?
**Mức độ:** `Mid-level`

Xác thực trả lời câu hỏi 'Người dùng là ai?' - nó xác minh danh tính qua thông tin đăng nhập (email/mật khẩu, token). Phân quyền trả lời 'Người dùng này có thể làm gì?' - nó xác định quyền hạn và quyền truy cập tài nguyên. Trong Rails, Devise/has_secure_password xử lý xác thực, trong khi Pundit/CanCanCan xử lý phân quyền. Cả hai bổ sung cho nhau nhưng khác biệt.

### #220. Pundit là gì và nó sử dụng cách tiếp cận nào để quản lý phân quyền trong Rails?
**Mức độ:** `Mid-level`

Pundit là một gem phân quyền dựa trên Policy Object. Mỗi model có một lớp Policy liên kết (ví dụ: PostPolicy) định nghĩa các quyền qua các phương thức như show?, create?, update?, destroy?. Các phương thức này nhận người dùng hiện tại và tài nguyên, trả về true hoặc false. Cách tiếp cận này rõ ràng, có thể kiểm thử và tuân theo nguyên tắc trách nhiệm đơn lẻ. Pundit dùng authorize(@post) trong các controller.

### #221. Làm thế nào để dùng Pundit để lọc các bản ghi mà người dùng có thể xem (scoping)?
**Mức độ:** `Mid-level`

Pundit cung cấp phương thức policy_scope sử dụng một lớp Scope lồng trong Policy. Lớp này nhận người dùng và quan hệ ActiveRecord, rồi trả về một quan hệ đã được lọc. Ví dụ, policy_scope(Post) gọi PostPolicy::Scope, có thể trả về scope.where(published: true) cho khách hoặc scope.all cho admin. Điều này tập trung logic lọc vào các policy.

### #222. CanCanCan là gì và nó khác Pundit như thế nào về phân quyền?
**Mức độ:** `Mid-level`

CanCanCan là một gem phân quyền dựa trên một lớp Ability tập trung định nghĩa tất cả các quyền với can và cannot. Các quy tắc được viết bằng DSL: can :read, Post, published: true. Phân quyền được thực hiện qua can? và authorize! trong các controller. Khác với Pundit (Policy theo từng model), CanCanCan tập trung mọi thứ vào Ability. Pundit rõ ràng hơn và dễ kiểm thử hơn, CanCanCan gọn gàng hơn cho các ứng dụng nhỏ.

### #223. CanCanCan cho phép tải và phân quyền tài nguyên tự động trong các controller như thế nào?
**Mức độ:** `Mid-level`

CanCanCan cung cấp load_and_authorize_resource, một before_action tự động hóa hai thao tác: tải tài nguyên (@post = Post.find(params[:id])) và kiểm tra phân quyền (authorize! :action, @post). Điều này giảm mã boilerplate trong các controller. Các tùy chọn cho phép tùy chỉnh hành vi: only, except, through cho các tài nguyên lồng nhau. Tính năng này là một trong những lợi thế chính của CanCanCan.

### #224. Khi nào nên chọn Pundit thay vì CanCanCan cho phân quyền trong một dự án Rails?
**Mức độ:** `Mid-level`

Pundit thích hợp hơn cho các ứng dụng vừa đến lớn với các quy tắc phân quyền phức tạp vì các policy được tách biệt, có thể kiểm thử riêng lẻ và tuân theo nguyên tắc trách nhiệm đơn lẻ. CanCanCan phù hợp hơn với các ứng dụng nhỏ có quy tắc đơn giản nhờ cú pháp ngắn gọn. Pundit nổi bật khi các quy tắc phụ thuộc nhiều vào ngữ cảnh của đối tượng, CanCanCan khi các quy tắc chủ yếu dựa trên vai trò.
