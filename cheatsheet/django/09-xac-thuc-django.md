# 09. Xác thực Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#173** (`Mid-level`) — Model Django nào được sử dụng mặc định để biểu diễn người dùng trong một ứng dụng?
- **#174** (`Mid-level`) — Hàm Django nào xác minh thông tin đăng nhập của người dùng và trả về đối tượng User tương ứng?
- **#175** (`Mid-level`) — Hàm nào tạo một phiên và đăng nhập người dùng sau khi xác thực thành công?
- **#176** (`Mid-level`) — Làm thế nào để đăng xuất một người dùng và vô hiệu hóa phiên của họ trong Django?
- **#177** (`Mid-level`) — Decorator Django nào giới hạn quyền truy cập view chỉ cho người dùng đã đăng nhập?
- **#178** (`Mid-level`) — Sự khác biệt giữa is_authenticated và is_active trên một đối tượng User của Django là gì?
- **#179** (`Mid-level`) — Làm thế nào để tạo một người dùng mới với mật khẩu được băm đúng cách trong Django?
- **#180** (`Mid-level`) — Làm thế nào để kiểm tra xem mật khẩu văn bản thuần có khớp với mật khẩu đã băm của người dùng hay không?
- **#181** (`Mid-level`) — Setting nào của Django định nghĩa mô hình User tùy chỉnh được sử dụng để xác thực?
- **#182** (`Mid-level`) — Nên sử dụng lớp cơ sở nào để tạo một mô hình User tùy chỉnh với email làm định danh chính?
- **#183** (`Mid-level`) — Vai trò của lớp PermissionsMixin trong một mô hình User tùy chỉnh của Django là gì?
- **#184** (`Mid-level`) — Django tự động tạo quyền cho mỗi mô hình như thế nào?
- **#185** (`Mid-level`) — Nên sử dụng phương thức nào để kiểm tra xem người dùng có một quyền cụ thể hay không?
- **#186** (`Mid-level`) — Vai trò của các nhóm (Group) trong hệ thống xác thực của Django là gì?
- **#187** (`Mid-level`) — Nên sử dụng decorator nào để giới hạn một view cho người dùng có một quyền cụ thể?
- **#188** (`Mid-level`) — Authentication backend trong Django là gì và nó được dùng để làm gì?
- **#189** (`Mid-level`) — Làm thế nào để tạo một authentication backend tùy chỉnh để xác thực qua email thay vì username?
- **#190** (`Mid-level`) — Sự khác biệt giữa is_staff và is_superuser trên model User của Django là gì?
- **#191** (`Mid-level`) — Làm thế nào để thêm các quyền tùy chỉnh vào một model Django?
- **#192** (`Mid-level`) — Nên dùng hàm nào trong template để kiểm tra quyền của người dùng?
- **#193** (`Mid-level`) — Làm thế nào để dùng decorator @user_passes_test để tạo một giới hạn truy cập tùy chỉnh?
- **#194** (`Mid-level`) — Thuộc tính nào nên được định nghĩa trên một model User tùy chỉnh dùng AbstractBaseUser để chỉ định trường định danh duy nhất?

---

## Câu hỏi & Câu trả lời nhanh

### #173. Model Django nào được sử dụng mặc định để biểu diễn người dùng trong một ứng dụng?
**Mức độ:** `Mid-level`

Model User từ django.contrib.auth.models là model mặc định để quản lý người dùng trong Django. Nó cung cấp các trường thiết yếu như username, password, email, first_name, last_name và các phương thức xác thực tích hợp sẵn. Model này tự động khả dụng sau khi thêm django.contrib.auth vào INSTALLED_APPS.

### #174. Hàm Django nào xác minh thông tin đăng nhập của người dùng và trả về đối tượng User tương ứng?
**Mức độ:** `Mid-level`

Hàm authenticate() từ django.contrib.auth nhận thông tin đăng nhập (thường là username và password) và xác minh chúng với các authentication backend đã cấu hình. Nó trả về đối tượng User nếu thông tin hợp lệ, hoặc None nếu xác thực thất bại. Hàm này không đăng nhập người dùng, nó chỉ xác thực thông tin đăng nhập.

### #175. Hàm nào tạo một phiên và đăng nhập người dùng sau khi xác thực thành công?
**Mức độ:** `Mid-level`

Hàm login() từ django.contrib.auth nhận request và đối tượng User đã được xác thực để tạo một phiên. Nó lưu ID của người dùng vào phiên và liên kết authentication backend đã sử dụng. Hàm này phải được gọi sau authenticate() để hoàn tất quá trình đăng nhập.

### #176. Làm thế nào để đăng xuất một người dùng và vô hiệu hóa phiên của họ trong Django?
**Mức độ:** `Mid-level`

Hàm logout() từ django.contrib.auth chỉ nhận request làm tham số và xóa toàn bộ dữ liệu phiên của người dùng. Nó hoạt động ngay cả khi người dùng chưa đăng nhập, mà không ném ra ngoại lệ. Sau khi gọi, request.user trở thành một instance của AnonymousUser.

### #177. Decorator Django nào giới hạn quyền truy cập view chỉ cho người dùng đã đăng nhập?
**Mức độ:** `Mid-level`

Decorator @login_required từ django.contrib.auth.decorators kiểm tra xem người dùng đã được xác thực hay chưa trước khi cho phép truy cập view. Nếu người dùng chưa đăng nhập, họ sẽ được chuyển hướng đến URL đăng nhập được định nghĩa trong settings.LOGIN_URL (mặc định /accounts/login/). Tham số login_url cho phép tùy chỉnh việc chuyển hướng này.

### #178. Sự khác biệt giữa is_authenticated và is_active trên một đối tượng User của Django là gì?
**Mức độ:** `Mid-level`

is_authenticated là một property trả về True cho bất kỳ đối tượng User nào (kể cả khi bị vô hiệu hóa) và False cho AnonymousUser. Nó cho biết người dùng có một phiên hợp lệ hay không. is_active là một trường boolean trên model User, cho phép vô hiệu hóa một tài khoản mà không xóa nó. Một người dùng có is_active=False không thể đăng nhập qua các backend mặc định.

### #179. Làm thế nào để tạo một người dùng mới với mật khẩu được băm đúng cách trong Django?
**Mức độ:** `Mid-level`

Phương thức create_user() của UserManager tự động băm mật khẩu trước khi lưu vào cơ sở dữ liệu. Nó cũng chuẩn hóa email và đặt giá trị mặc định cho is_active và is_staff. Sử dụng User.objects.create() mà không có phương thức này sẽ lưu mật khẩu dưới dạng văn bản thuần, đây là một lỗ hổng bảo mật nghiêm trọng.

### #180. Làm thế nào để kiểm tra xem mật khẩu văn bản thuần có khớp với mật khẩu đã băm của người dùng hay không?
**Mức độ:** `Mid-level`

Phương thức check_password() của đối tượng User so sánh mật khẩu văn bản thuần với hash được lưu trong cơ sở dữ liệu. Nó sử dụng thuật toán băm được cấu hình trong PASSWORD_HASHERS và tự động xử lý các định dạng hash khác nhau. Phương thức này trả về True nếu mật khẩu khớp, ngược lại trả về False.

### #181. Setting nào của Django định nghĩa mô hình User tùy chỉnh được sử dụng để xác thực?
**Mức độ:** `Mid-level`

Setting AUTH_USER_MODEL cho phép chỉ định một mô hình User tùy chỉnh theo định dạng 'app_label.ModelName'. Setting này phải được cấu hình trước lần migration đầu tiên vì nó ảnh hưởng đến tất cả các quan hệ ForeignKey đến mô hình User. Hàm get_user_model() truy xuất mô hình đã cấu hình một cách động.

### #182. Nên sử dụng lớp cơ sở nào để tạo một mô hình User tùy chỉnh với email làm định danh chính?
**Mức độ:** `Mid-level`

AbstractBaseUser cung cấp những thứ tối thiểu cần thiết cho một mô hình User tùy chỉnh: băm mật khẩu và quản lý token đặt lại. Nó cho phép định nghĩa USERNAME_FIELD riêng (ví dụ: email). AbstractUser kế thừa từ AbstractBaseUser và bao gồm các trường và quyền mặc định của Django, kém linh hoạt hơn nhưng nhanh hơn để triển khai.

### #183. Vai trò của lớp PermissionsMixin trong một mô hình User tùy chỉnh của Django là gì?
**Mức độ:** `Mid-level`

PermissionsMixin thêm các trường và phương thức cần thiết cho hệ thống quyền của Django: is_superuser, groups, user_permissions, và các phương thức has_perm(), has_module_perms(), get_all_permissions(). Nếu không có mixin này, mô hình User tùy chỉnh không thể sử dụng hệ thống quyền gốc của Django.

### #184. Django tự động tạo quyền cho mỗi mô hình như thế nào?
**Mức độ:** `Mid-level`

Django tự động tạo 4 quyền cho mỗi mô hình trong quá trình migration: add_<model>, change_<model>, delete_<model> và view_<model>. Các quyền này được lưu trong bảng auth_permission và được liên kết với ContentType của mô hình. Có thể thêm các quyền tùy chỉnh thông qua lớp Meta với thuộc tính permissions.

### #185. Nên sử dụng phương thức nào để kiểm tra xem người dùng có một quyền cụ thể hay không?
**Mức độ:** `Mid-level`

Phương thức user.has_perm('app_label.permission_codename') kiểm tra xem người dùng có quyền được chỉ định hay không, trực tiếp hoặc thông qua một nhóm. Nó luôn trả về True cho superuser. Định dạng codename là 'app_label.action_modelname', ví dụ 'blog.add_post'.

### #186. Vai trò của các nhóm (Group) trong hệ thống xác thực của Django là gì?
**Mức độ:** `Mid-level`

Group cho phép gom nhóm các quyền và gán chúng tập thể cho người dùng. Một người dùng tự động kế thừa tất cả các quyền từ các nhóm mà họ thuộc về. Điều này đơn giản hóa việc quản lý quyền ở quy mô lớn: thay vì gán 10 quyền cho 100 người dùng riêng lẻ, bạn tạo một nhóm với các quyền này.

### #187. Nên sử dụng decorator nào để giới hạn một view cho người dùng có một quyền cụ thể?
**Mức độ:** `Mid-level`

Decorator @permission_required('app.permission_codename') kiểm tra rằng người dùng có quyền được chỉ định trước khi cho phép truy cập. Theo mặc định, nó chuyển hướng đến trang login nếu thiếu quyền. Tùy chọn raise_exception=True sẽ ném ra một PermissionDenied (403) thay vì chuyển hướng.

### #188. Authentication backend trong Django là gì và nó được dùng để làm gì?
**Mức độ:** `Mid-level`

Authentication backend là một class định nghĩa cách xác thực người dùng. Django hỗ trợ nhiều backend đồng thời thông qua AUTHENTICATION_BACKENDS. Mỗi backend phải triển khai authenticate() và get_user(). Điều này cho phép xác thực qua các nguồn khác nhau: cơ sở dữ liệu, LDAP, OAuth, v.v. Django duyệt qua các backend theo thứ tự cho đến khi tìm thấy một xác thực thành công.

### #189. Làm thế nào để tạo một authentication backend tùy chỉnh để xác thực qua email thay vì username?
**Mức độ:** `Mid-level`

Cần tạo một class với các phương thức authenticate(request, email, password) và get_user(user_id). Trong authenticate(), lấy người dùng theo email, xác minh mật khẩu bằng check_password(), và trả về người dùng hoặc None. Backend phải được thêm vào AUTHENTICATION_BACKENDS trong settings.py để được sử dụng.

### #190. Sự khác biệt giữa is_staff và is_superuser trên model User của Django là gì?
**Mức độ:** `Mid-level`

is_staff xác định liệu người dùng có thể truy cập giao diện quản trị Django (/admin/) hay không, nhưng không tự động cấp quyền nào. is_superuser ngầm cấp TẤT CẢ các quyền hệ thống mà không cần xác minh: has_perm() luôn trả về True. Một superuser có thể làm mọi thứ trong admin và ứng dụng.

### #191. Làm thế nào để thêm các quyền tùy chỉnh vào một model Django?
**Mức độ:** `Mid-level`

Các quyền tùy chỉnh được định nghĩa trong lớp Meta của model thông qua thuộc tính permissions, là một danh sách các tuple (codename, description). Sau khi định nghĩa quyền, cần chạy makemigrations và migrate để tạo chúng trong cơ sở dữ liệu. Sau đó chúng sẽ có sẵn trong admin và có thể dùng với has_perm().

### #192. Nên dùng hàm nào trong template để kiểm tra quyền của người dùng?
**Mức độ:** `Mid-level`

Trong các template Django, biến perms tự động có sẵn nhờ context processor django.contrib.auth.context_processors.auth. Có thể kiểm tra một quyền với {% if perms.app_label.permission_codename %}. Cú pháp này hoạt động với các quyền trực tiếp và các quyền được kế thừa từ nhóm.

### #193. Làm thế nào để dùng decorator @user_passes_test để tạo một giới hạn truy cập tùy chỉnh?
**Mức độ:** `Mid-level`

Decorator @user_passes_test nhận một hàm nhận người dùng và trả về một giá trị boolean. Nếu hàm trả về True, quyền truy cập được cấp. Ví dụ, @user_passes_test(lambda u: u.is_verified) giới hạn cho người dùng đã xác minh. Nó linh hoạt hơn @permission_required vì bạn có thể định nghĩa bất kỳ logic nghiệp vụ nào.

### #194. Thuộc tính nào nên được định nghĩa trên một model User tùy chỉnh dùng AbstractBaseUser để chỉ định trường định danh duy nhất?
**Mức độ:** `Mid-level`

Thuộc tính USERNAME_FIELD định nghĩa trường được dùng làm định danh duy nhất cho việc xác thực (ví dụ: 'email'). Trường này phải có unique=True trong định nghĩa của nó. REQUIRED_FIELDS liệt kê các trường bổ sung được yêu cầu khi tạo qua createsuperuser, không bao gồm USERNAME_FIELD và password vốn luôn bắt buộc.
