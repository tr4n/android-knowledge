# 11. Xác thực và Form

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#209** (`Mid-level`) — Phương thức nào của Form Request trả về các quy tắc validation?
- **#210** (`Mid-level`) — Directive Blade nào được sử dụng để bảo vệ form khỏi các cuộc tấn công CSRF?
- **#211** (`Mid-level`) — Quy tắc validation nào nên được dùng để xác minh rằng một field là địa chỉ email hợp lệ?
- **#212** (`Mid-level`) — Làm thế nào để hiển thị các giá trị cũ của form sau khi xảy ra lỗi validation?
- **#213** (`Mid-level`) — Cú pháp đúng để định nghĩa nhiều quy tắc validation trên một field là gì?
- **#214** (`Mid-level`) — Làm thế nào để hiển thị thông báo lỗi của một field cụ thể trong Blade?
- **#215** (`Mid-level`) — Quy tắc validation nào nên được dùng để xác minh rằng một giá trị tồn tại trong một bảng cơ sở dữ liệu?
- **#216** (`Mid-level`) — Trong trường hợp nào nên dùng Form Request thay vì validation trực tiếp trong controller?
- **#217** (`Mid-level`) — Sự khác biệt giữa quy tắc required và present là gì?
- **#218** (`Mid-level`) — Làm thế nào để tùy chỉnh các thông báo lỗi validation trong Form Request?
- **#219** (`Mid-level`) — Quy tắc nào nên được dùng để xác minh rằng một field là duy nhất trong bảng trong khi bỏ qua một bản ghi cụ thể?
- **#220** (`Mid-level`) — Làm thế nào để tạo một quy tắc validation tùy chỉnh dựa trên closure?
- **#221** (`Mid-level`) — Vai trò của phương thức authorize() trong Form Request là gì?
- **#222** (`Mid-level`) — Làm thế nào để validation một mảng giá trị với các quy tắc cụ thể cho từng phần tử?
- **#223** (`Mid-level`) — Quy tắc validation có điều kiện nào nên được dùng để làm cho một field bắt buộc chỉ khi một điều kiện được đáp ứng?
- **#224** (`Mid-level`) — Làm thế nào để tùy chỉnh tên thuộc tính hiển thị trong thông báo lỗi mặc định?
- **#225** (`Mid-level`) — Làm thế nào để tạo một quy tắc validation có thể tái sử dụng dưới dạng class?
- **#226** (`Mid-level`) — Làm thế nào để áp dụng các quy tắc validation chỉ khi một field hiện diện trong request?
- **#227** (`Mid-level`) — Làm thế nào để validate các field lồng nhau trong một mảng kết hợp phức tạp?
- **#228** (`Mid-level`) — Làm thế nào để dừng validate một field sau quy tắc đầu tiên bị thất bại?
- **#229** (`Mid-level`) — Làm thế nào để thêm dữ liệu bổ sung vào request trước khi validation trong một Form Request?
- **#230** (`Mid-level`) — Làm thế nào để chỉ truy cập dữ liệu đã được xác thực sau khi validation thành công?

---

## Câu hỏi & Câu trả lời nhanh

### #209. Phương thức nào của Form Request trả về các quy tắc validation?
**Mức độ:** `Mid-level`

Phương thức rules() trong Form Request trả về một mảng kết hợp trong đó mỗi khóa là tên field và mỗi giá trị là một chuỗi hoặc mảng các quy tắc validation. Điều này cho phép tập trung toàn bộ logic validation bên ngoài controller, giúp mã dễ kiểm thử và bảo trì hơn. Sử dụng Form Request được coi là best practice của Laravel cho các form phức tạp với nhiều field.

### #210. Directive Blade nào được sử dụng để bảo vệ form khỏi các cuộc tấn công CSRF?
**Mức độ:** `Mid-level`

Directive @csrf tự động tạo một field ẩn chứa security token sẽ được xác minh khi form được gửi đi. Laravel tự động kiểm tra token này cho tất cả các request POST, PUT, PATCH và DELETE thông qua middleware VerifyCsrfToken. Nếu không có directive này, các request sẽ bị từ chối với lỗi 419. Sự bảo vệ này là thiết yếu để ngăn chặn các cuộc tấn công Cross-Site Request Forgery.

### #211. Quy tắc validation nào nên được dùng để xác minh rằng một field là địa chỉ email hợp lệ?
**Mức độ:** `Mid-level`

Quy tắc email xác minh rằng giá trị của field khớp với định dạng chuẩn của một địa chỉ email. Laravel sử dụng hàm filter_var của PHP với bộ lọc FILTER_VALIDATE_EMAIL để thực hiện việc xác minh này. Quy tắc này kiểm tra cú pháp email nhưng không đảm bảo rằng địa chỉ thực sự tồn tại. Để xác minh chặt chẽ hơn, có thể kết hợp quy tắc này với các quy tắc khác như unique để kiểm tra tính duy nhất trong cơ sở dữ liệu.

### #212. Làm thế nào để hiển thị các giá trị cũ của form sau khi xảy ra lỗi validation?
**Mức độ:** `Mid-level`

Hàm helper old() lấy lại các giá trị đã gửi trước đó mà Laravel tự động flash vào session khi validation thất bại. Bằng cách truyền tên field làm đối số, old() trả về giá trị trước đó hoặc null nếu không có giá trị nào. Có thể cung cấp một giá trị mặc định làm đối số thứ hai. Tính năng này cải thiện trải nghiệm người dùng bằng cách tránh phải nhập lại tất cả các field của form sau khi xảy ra lỗi.

### #213. Cú pháp đúng để định nghĩa nhiều quy tắc validation trên một field là gì?
**Mức độ:** `Mid-level`

Laravel chấp nhận hai cú pháp tương đương để định nghĩa nhiều quy tắc validation. Cú pháp pipe cho phép viết các quy tắc dưới dạng một chuỗi được phân tách bằng ký tự pipe. Cú pháp array được ưu tiên cho các quy tắc phức tạp hoặc có nhiều tham số vì nó cải thiện khả năng đọc của mã. Cả hai cách tiếp cận đều hoạt động giống nhau và việc lựa chọn phụ thuộc vào sở thích của nhóm phát triển và độ phức tạp của các quy tắc.

### #214. Làm thế nào để hiển thị thông báo lỗi của một field cụ thể trong Blade?
**Mức độ:** `Mid-level`

Directive @error cho phép hiển thị nội dung có điều kiện chỉ khi field được chỉ định chứa lỗi validation. Bên trong khối @error, biến $message tự động chứa thông báo lỗi cho field đó. Cách tiếp cận này gọn gàng hơn so với việc kiểm tra lỗi thủ công bằng biến $errors. Directive @enderror đóng khối điều kiện và làm cho template dễ đọc hơn.

### #215. Quy tắc validation nào nên được dùng để xác minh rằng một giá trị tồn tại trong một bảng cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Quy tắc exists xác minh rằng giá trị được gửi tồn tại trong một cột cụ thể của một bảng cơ sở dữ liệu. Cú pháp đầy đủ là exists:table,column trong đó table là tên bảng và column là tên cột cần kiểm tra. Nếu không chỉ định cột, Laravel sử dụng tên field đang được validation. Quy tắc này đặc biệt hữu ích để xác minh khóa ngoại hoặc đảm bảo một tham chiếu tồn tại trước khi tạo một quan hệ.

### #216. Trong trường hợp nào nên dùng Form Request thay vì validation trực tiếp trong controller?
**Mức độ:** `Mid-level`

Form Request được khuyến nghị ngay khi validation trở nên phức tạp với nhiều field hoặc các quy tắc tùy chỉnh. Chúng cho phép tách logic validation khỏi controller, giúp mã được tổ chức tốt hơn và dễ kiểm thử hơn. Form Request cũng cung cấp phương thức authorize() để tập trung việc kiểm tra quyền, cũng như messages() và attributes() để tùy chỉnh thông báo lỗi. Đối với các validation đơn giản với một hoặc hai field, việc validation trực tiếp trong controller vẫn chấp nhận được.

### #217. Sự khác biệt giữa quy tắc required và present là gì?
**Mức độ:** `Mid-level`

Quy tắc required xác minh rằng field tồn tại trong dữ liệu được gửi và chứa một giá trị không rỗng. Quy tắc present chỉ xác minh rằng field có mặt trong dữ liệu, ngay cả khi giá trị của nó rỗng hoặc null. Sự phân biệt này quan trọng đối với các checkbox hoặc field tùy chọn phải được gửi nhưng có thể để trống. Ví dụ, present hữu ích để đảm bảo rằng một field được cố ý để trống thay vì bị quên.

### #218. Làm thế nào để tùy chỉnh các thông báo lỗi validation trong Form Request?
**Mức độ:** `Mid-level`

Phương thức messages() trong Form Request trả về một mảng kết hợp trong đó các khóa tuân theo định dạng field.rule và các giá trị là thông báo tùy chỉnh. Ví dụ, email.required cho phép định nghĩa thông báo cụ thể khi field email là bắt buộc nhưng bị thiếu. Cách tiếp cận này cung cấp khả năng kiểm soát chi tiết đối với từng thông báo lỗi. Để tùy chỉnh tên thuộc tính hiển thị trong các thông báo mặc định, sử dụng phương thức attributes() phù hợp hơn.

### #219. Quy tắc nào nên được dùng để xác minh rằng một field là duy nhất trong bảng trong khi bỏ qua một bản ghi cụ thể?
**Mức độ:** `Mid-level`

Quy tắc unique chấp nhận các tham số bổ sung để bỏ qua một bản ghi khi kiểm tra tính duy nhất. Cú pháp unique:table,column,except,idColumn cho phép chỉ định ID cần bỏ qua, điều này rất cần thiết khi cập nhật một bản ghi hiện có. Ví dụ, khi chỉnh sửa hồ sơ người dùng, cần xác minh rằng email là duy nhất ngoại trừ người dùng hiện tại. Cũng có thể sử dụng lớp Rule::unique() để có cú pháp mượt mà hơn với phương thức ignore().

### #220. Làm thế nào để tạo một quy tắc validation tùy chỉnh dựa trên closure?
**Mức độ:** `Mid-level`

Laravel cho phép định nghĩa các quy tắc validation tùy chỉnh trực tiếp trong mảng quy tắc bằng cách dùng một hàm ẩn danh. Closure nhận ba tham số: thuộc tính được validation, giá trị của nó và một callback fail() để gọi khi validation thất bại. Cách tiếp cận này tiện lợi cho các quy tắc dùng một lần không cần tạo một lớp riêng. Đối với các quy tắc có thể tái sử dụng, việc tạo một lớp quy tắc bằng lệnh artisan make:rule là tốt hơn.

### #221. Vai trò của phương thức authorize() trong Form Request là gì?
**Mức độ:** `Mid-level`

Phương thức authorize() xác định xem người dùng hiện tại có được phép thực hiện request hay không bằng cách trả về một giá trị boolean. Nếu phương thức trả về false, Laravel tự động gửi phản hồi HTTP 403 Forbidden mà không thực thi các quy tắc validation hay controller. Cách tiếp cận này cho phép tập trung việc kiểm tra phân quyền liên quan đến form thay vì phân tán chúng trong controller. Theo mặc định, authorize() trả về true, nghĩa là mọi request đều được phép.

### #222. Làm thế nào để validation một mảng giá trị với các quy tắc cụ thể cho từng phần tử?
**Mức độ:** `Mid-level`

Laravel sử dụng ký hiệu dấu hoa thị để validation các phần tử của mảng. Ví dụ, photos.*.size cho phép áp dụng quy tắc size cho từng phần tử của mảng photos. Cú pháp này cũng hoạt động với các mảng lồng nhau bằng cách sử dụng nhiều dấu hoa thị như users.*.addresses.*.city. Có thể kết hợp ký hiệu này với tất cả các quy tắc validation tiêu chuẩn để tạo ra các validation phức tạp trên cấu trúc dữ liệu lồng nhau.

### #223. Quy tắc validation có điều kiện nào nên được dùng để làm cho một field bắt buộc chỉ khi một điều kiện được đáp ứng?
**Mức độ:** `Mid-level`

Quy tắc required_if cho phép làm cho một field bắt buộc nếu một field khác có giá trị cụ thể. Cú pháp là required_if:other_field,value. Ví dụ, required_if:payment_method,credit_card làm cho field bắt buộc chỉ khi payment_method bằng credit_card. Còn có required_unless cho trường hợp ngược lại, required_with để bắt buộc nếu các field khác có mặt, và required_without để bắt buộc nếu các field khác vắng mặt. Các quy tắc này cho phép tạo các validation động phù hợp với ngữ cảnh của form.

### #224. Làm thế nào để tùy chỉnh tên thuộc tính hiển thị trong thông báo lỗi mặc định?
**Mức độ:** `Mid-level`

Phương thức attributes() trong Form Request trả về một mảng kết hợp trong đó khóa là tên field và giá trị là tên thân thiện hiển thị trong thông báo lỗi. Ví dụ, trả về email_address trong attributes() sẽ thay thế email trong các thông báo mặc định như The email field is required. Cách tiếp cận này đơn giản hơn việc định nghĩa lại tất cả thông báo qua messages() và cải thiện khả năng đọc thông báo cho người dùng cuối.

### #225. Làm thế nào để tạo một quy tắc validation có thể tái sử dụng dưới dạng class?
**Mức độ:** `Mid-level`

Lệnh php artisan make:rule RuleName tạo một class quy tắc trong thư mục app/Rules. Class này phải implement interface ValidationRule và định nghĩa phương thức validate() nhận attribute, giá trị và callback fail(). Để sử dụng quy tắc, chỉ cần khởi tạo nó trong mảng quy tắc validation. Cách tiếp cận này được ưu tiên hơn closure cho các quy tắc phức tạp hoặc được tái sử dụng ở nhiều nơi, vì nó cải thiện khả năng kiểm thử và bảo trì mã.

### #226. Làm thế nào để áp dụng các quy tắc validation chỉ khi một field hiện diện trong request?
**Mức độ:** `Mid-level`

Quy tắc sometimes báo cho Laravel chỉ validate field nếu nó hiện diện trong dữ liệu được gửi. Nếu không có quy tắc này, một số validation như min hoặc max sẽ được áp dụng ngay cả khi field không tồn tại, điều này có thể gây ra lỗi không mong muốn. Quy tắc này đặc biệt hữu ích cho các endpoint API PATCH nơi chỉ một số field được gửi để cập nhật từng phần. Nó khác với nullable vốn chấp nhận giá trị null nhưng luôn validate nếu field tồn tại.

### #227. Làm thế nào để validate các field lồng nhau trong một mảng kết hợp phức tạp?
**Mức độ:** `Mid-level`

Laravel cho phép validate các cấu trúc lồng nhau bằng cách sử dụng ký hiệu dấu chấm và dấu hoa thị. Ví dụ, users.*.profile.email validate field email trong profile của mỗi người dùng trong mảng users. Có thể kết hợp nhiều cấp độ lồng nhau và áp dụng các quy tắc khác nhau ở mỗi cấp. Cú pháp này cũng hoạt động với mảng kết hợp bằng cách dùng tên khóa thay cho dấu hoa thị để nhắm tới một field cụ thể.

### #228. Làm thế nào để dừng validate một field sau quy tắc đầu tiên bị thất bại?
**Mức độ:** `Mid-level`

Quy tắc bail dừng việc đánh giá các quy tắc tiếp theo cho một field ngay khi một quy tắc thất bại. Ví dụ, bail|required|email dừng validation nếu required thất bại, qua đó tránh hiển thị nhiều thông báo lỗi dư thừa cho cùng một field. Cách tiếp cận này cải thiện trải nghiệm người dùng bằng cách giảm nhiễu của thông báo lỗi và tối ưu hiệu năng bằng cách tránh các validation tốn kém như truy vấn cơ sở dữ liệu nếu một quy tắc cơ bản đã thất bại.

### #229. Làm thế nào để thêm dữ liệu bổ sung vào request trước khi validation trong một Form Request?
**Mức độ:** `Mid-level`

Phương thức prepareForValidation() được gọi tự động trước khi thực thi các quy tắc validation và cho phép sửa đổi hoặc thêm dữ liệu vào request. Ví dụ, có thể sử dụng merge() để thêm ID của người dùng đã xác thực hoặc biến đổi dữ liệu trước khi validation. Cách tiếp cận này gọn gàng hơn việc sửa đổi dữ liệu trong controller vì nó giữ toàn bộ logic liên quan đến form tập trung trong Form Request. Phương thức này không trả về gì nhưng sửa đổi request tại chỗ.

### #230. Làm thế nào để chỉ truy cập dữ liệu đã được xác thực sau khi validation thành công?
**Mức độ:** `Mid-level`

Phương thức validated() trên Form Request hoặc Validator chỉ trả về các field đã được xác thực thành công, tự động loại trừ bất kỳ field nào khác hiện diện trong request. Cách tiếp cận này an toàn hơn việc dùng all() hoặc input() vì nó bảo vệ chống lại việc inject các field không mong muốn (mass assignment vulnerability). Trong một controller dùng Form Request, gọi validated() đảm bảo rằng chỉ dữ liệu được xác thực rõ ràng mới được sử dụng để tạo hoặc cập nhật bản ghi.
