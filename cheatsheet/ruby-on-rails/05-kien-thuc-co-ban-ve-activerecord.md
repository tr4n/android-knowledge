# 05. Kiến thức cơ bản về ActiveRecord

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#86** (`Junior`) — ActiveRecord là gì trong ngữ cảnh của Ruby on Rails?
- **#87** (`Junior`) — Theo các quy ước của Rails, tên bảng nào được liên kết với một model có tên là Article?
- **#88** (`Junior`) — Lệnh Rails nào tạo một model mới kèm theo một migration?
- **#89** (`Junior`) — Migration trong Rails là gì?
- **#90** (`Junior`) — Lệnh nào chạy tất cả các migration đang chờ?
- **#91** (`Junior`) — Làm thế nào để rollback migration vừa được thực thi gần nhất?
- **#92** (`Junior`) — Làm thế nào để tạo một record mới và lưu nó vào cơ sở dữ liệu trong một thao tác duy nhất?
- **#93** (`Junior`) — Sự khác biệt giữa new và create trong ActiveRecord là gì?
- **#94** (`Junior`) — Làm thế nào để lấy một record theo định danh (id) của nó?
- **#95** (`Junior`) — Phương thức nào lấy tất cả các bản ghi từ một bảng?
- **#96** (`Junior`) — Làm thế nào để cập nhật các thuộc tính của một bản ghi hiện có và lưu các thay đổi?
- **#97** (`Junior`) — Làm thế nào để xóa một bản ghi khỏi cơ sở dữ liệu?
- **#98** (`Junior`) — Validation nào đảm bảo rằng một thuộc tính không rỗng?
- **#99** (`Junior`) — Làm thế nào để đảm bảo một giá trị là duy nhất trong bảng?
- **#100** (`Junior`) — Validation nào kiểm tra rằng một thuộc tính khớp với một định dạng cụ thể (ví dụ, email)?
- **#101** (`Junior`) — Làm thế nào để xác thực độ dài của một thuộc tính kiểu chuỗi ký tự?
- **#102** (`Junior`) — Callback trong ActiveRecord là gì?
- **#103** (`Junior`) — Callback nào được thực thi ngay trước khi một bản ghi được lưu vào cơ sở dữ liệu?
- **#104** (`Junior`) — Sự khác biệt giữa before_create và before_save là gì?
- **#105** (`Junior`) — Scope trong ActiveRecord là gì?
- **#106** (`Junior`) — Làm thế nào để định nghĩa một scope trả về các bản ghi đã xuất bản?
- **#107** (`Junior`) — Làm thế nào để kiểm tra một bản ghi có hợp lệ không mà không lưu nó?
- **#108** (`Junior`) — Làm thế nào để truy cập các thông báo lỗi validation của một bản ghi?
- **#109** (`Junior`) — Làm thế nào để tìm kiếm các bản ghi bằng cách sử dụng điều kiện?
- **#110** (`Junior`) — Sự khác biệt giữa save và save! trong ActiveRecord là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #86. ActiveRecord là gì trong ngữ cảnh của Ruby on Rails?
**Mức độ:** `Junior`

ActiveRecord là thành phần ORM (Object-Relational Mapping) của Rails, đại diện cho M (Model) trong mô hình MVC. Nó cho phép thao tác dữ liệu trong cơ sở dữ liệu như các đối tượng Ruby, thiết lập sự tương ứng giữa các bảng SQL và các lớp Ruby, cũng như giữa các cột và thuộc tính của đối tượng.

### #87. Theo các quy ước của Rails, tên bảng nào được liên kết với một model có tên là Article?
**Mức độ:** `Junior`

Rails sử dụng quy ước đặt tên trong đó tên của model ở dạng số ít và viết theo CamelCase, còn tên bảng ở dạng số nhiều và viết theo snake_case. Do đó, một model Article tự động tương ứng với một bảng có tên là articles. Quy ước này cho phép Rails suy ra các mối liên kết mà không cần cấu hình rõ ràng.

### #88. Lệnh Rails nào tạo một model mới kèm theo một migration?
**Mức độ:** `Junior`

Lệnh rails generate model (hoặc rails g model dạng viết tắt) đồng thời tạo file model trong app/models, file migration tương ứng trong db/migrate và các file test. Điều này đảm bảo rằng cấu trúc cơ sở dữ liệu và model Ruby luôn được đồng bộ ngay từ đầu.

### #89. Migration trong Rails là gì?
**Mức độ:** `Junior`

Migration là một file Ruby mô tả các thay đổi cần thực hiện đối với cấu trúc cơ sở dữ liệu theo cách có phiên bản và có thể tái lập. Các migration cho phép tạo, sửa đổi hoặc xóa các bảng và cột trong khi vẫn duy trì lịch sử thay đổi. Chúng có thể dễ dàng được áp dụng (up) hoặc hoàn tác (down).

### #90. Lệnh nào chạy tất cả các migration đang chờ?
**Mức độ:** `Junior`

Lệnh rails db:migrate thực thi tất cả các migration chưa được áp dụng vào cơ sở dữ liệu. Rails duy trì một bảng schema_migrations ghi lại các migration đã được thực thi, cho phép nó biết những migration nào vẫn cần được áp dụng trong lần gọi tiếp theo.

### #91. Làm thế nào để rollback migration vừa được thực thi gần nhất?
**Mức độ:** `Junior`

Lệnh rails db:rollback hoàn tác migration cuối cùng bằng cách thực thi method down của nó hoặc đảo ngược các thao tác trong method change. Lệnh này hữu ích trong quá trình phát triển để sửa lỗi trong một migration gần đây. Có thể rollback nhiều migration bằng cách sử dụng tùy chọn STEP.

### #92. Làm thế nào để tạo một record mới và lưu nó vào cơ sở dữ liệu trong một thao tác duy nhất?
**Mức độ:** `Junior`

Method create kết hợp việc khởi tạo một đối tượng mới và lưu nó vào cơ sở dữ liệu thành một thao tác nguyên tử duy nhất. Nó nhận một hash các thuộc tính, tạo đối tượng, chạy các validation và callback, rồi chèn record vào bảng. Nó trả về đối tượng đã tạo, được lưu hay không tùy thuộc vào kết quả của các validation.

### #93. Sự khác biệt giữa new và create trong ActiveRecord là gì?
**Mức độ:** `Junior`

Method new khởi tạo một đối tượng mới trong bộ nhớ mà không lưu nó vào cơ sở dữ liệu, đòi hỏi phải gọi save một cách rõ ràng sau đó. Method create thực hiện cả hai thao tác cùng lúc: khởi tạo rồi tự động lưu. Sự phân biệt này quan trọng trong các trường hợp cần thao tác với đối tượng trước khi lưu trữ.

### #94. Làm thế nào để lấy một record theo định danh (id) của nó?
**Mức độ:** `Junior`

Method find nhận một định danh làm tham số và trả về record tương ứng. Nếu record không tồn tại, nó ném ra exception ActiveRecord::RecordNotFound. Để tránh exception này, có thể dùng find_by(id: value), trả về nil nếu không tìm thấy record.

### #95. Phương thức nào lấy tất cả các bản ghi từ một bảng?
**Mức độ:** `Junior`

Phương thức all trả về một collection ActiveRecord::Relation chứa tất cả các bản ghi của bảng. Relation này được lazy-loaded, nghĩa là truy vấn SQL chỉ được thực thi khi dữ liệu thực sự cần thiết, ví dụ trong quá trình lặp hoặc khi gọi to_a.

### #96. Làm thế nào để cập nhật các thuộc tính của một bản ghi hiện có và lưu các thay đổi?
**Mức độ:** `Junior`

Phương thức update nhận một hash các thuộc tính, gán chúng cho đối tượng và tự động lưu các thay đổi vào cơ sở dữ liệu. Nó chạy các validation và callback trước khi lưu. Nếu validation thất bại, phương thức trả về false và các thay đổi không được lưu lại.

### #97. Làm thế nào để xóa một bản ghi khỏi cơ sở dữ liệu?
**Mức độ:** `Junior`

Phương thức destroy xóa bản ghi khỏi cơ sở dữ liệu đồng thời thực thi các callback liên quan (before_destroy, after_destroy). Nó cũng kích hoạt việc xóa các bản ghi liên quan nếu tùy chọn dependent: :destroy được cấu hình. Phương thức delete xóa mà không thực thi các callback.

### #98. Validation nào đảm bảo rằng một thuộc tính không rỗng?
**Mức độ:** `Junior`

Validation presence kiểm tra rằng thuộc tính được chỉ định không phải là nil cũng không rỗng. Đối với chuỗi, nó cũng từ chối các chuỗi chỉ chứa khoảng trắng. Validation này là nền tảng để đảm bảo tính toàn vẹn của dữ liệu bắt buộc trong một ứng dụng.

### #99. Làm thế nào để đảm bảo một giá trị là duy nhất trong bảng?
**Mức độ:** `Junior`

Validation uniqueness kiểm tra rằng không có bản ghi nào khác trong bảng có cùng giá trị cho thuộc tính được chỉ định. Nó có thể được kết hợp với scope để kiểm tra tính duy nhất trong một ngữ cảnh nhất định. Bạn nên thêm cả một index duy nhất ở cấp cơ sở dữ liệu để tránh các vấn đề về concurrency.

### #100. Validation nào kiểm tra rằng một thuộc tính khớp với một định dạng cụ thể (ví dụ, email)?
**Mức độ:** `Junior`

Validation format sử dụng một biểu thức chính quy để xác minh rằng giá trị của thuộc tính khớp với pattern đã định nghĩa. Nó thường được dùng để xác thực email, số điện thoại, mã bưu chính hoặc bất kỳ định dạng chuẩn nào khác. Tùy chọn with chỉ định regex cần sử dụng.

### #101. Làm thế nào để xác thực độ dài của một thuộc tính kiểu chuỗi ký tự?
**Mức độ:** `Junior`

Validation length cho phép định nghĩa các ràng buộc về độ dài của một thuộc tính. Nó hỗ trợ nhiều tùy chọn: minimum, maximum, in (khoảng) và is (độ dài chính xác). Validation này hữu ích cho các trường như mật khẩu, tên người dùng hoặc mô tả có ràng buộc về kích thước.

### #102. Callback trong ActiveRecord là gì?
**Mức độ:** `Junior`

Callback là một method được tự động gọi tại một thời điểm cụ thể trong vòng đời của một đối tượng ActiveRecord (tạo, cập nhật, xóa, xác thực). Callback cho phép thực thi mã trước hoặc sau các sự kiện này, chẳng hạn như chuẩn hóa dữ liệu trước khi lưu hoặc gửi thông báo sau khi tạo.

### #103. Callback nào được thực thi ngay trước khi một bản ghi được lưu vào cơ sở dữ liệu?
**Mức độ:** `Junior`

Callback before_save được thực thi ngay trước khi bản ghi được lưu vào cơ sở dữ liệu, dù là trong quá trình tạo mới (INSERT) hay cập nhật (UPDATE). Nó thường được dùng để chuẩn hóa dữ liệu, tính toán các giá trị dẫn xuất hoặc thực hiện kiểm tra phút chót trước khi lưu.

### #104. Sự khác biệt giữa before_create và before_save là gì?
**Mức độ:** `Junior`

Callback before_create chỉ được thực thi khi tạo một bản ghi mới (INSERT), trong khi before_save được thực thi mỗi khi lưu, dù là tạo mới hay cập nhật. Sử dụng before_create là phù hợp để khởi tạo các giá trị riêng cho bản ghi mới.

### #105. Scope trong ActiveRecord là gì?
**Mức độ:** `Junior`

Scope là một truy vấn được đặt tên, có thể tái sử dụng, được định nghĩa trong một model nhằm đóng gói logic lọc thông dụng. Scope trả về một ActiveRecord::Relation, cho phép chúng được nối chuỗi với các scope hoặc phương thức truy vấn khác. Chúng cải thiện khả năng đọc mã và tránh trùng lặp truy vấn.

### #106. Làm thế nào để định nghĩa một scope trả về các bản ghi đã xuất bản?
**Mức độ:** `Junior`

Một scope được định nghĩa bằng từ khóa scope theo sau là tên scope và một lambda chứa truy vấn. Lambda cho phép trì hoãn việc đánh giá truy vấn và hỗ trợ các đối số động. Scope có thể nối chuỗi và có thể kết hợp để xây dựng các truy vấn phức tạp.

### #107. Làm thế nào để kiểm tra một bản ghi có hợp lệ không mà không lưu nó?
**Mức độ:** `Junior`

Phương thức valid? chạy tất cả các validation của model và trả về true nếu không tìm thấy lỗi, false nếu ngược lại. Nó cũng điền vào collection errors với các thông báo lỗi chi tiết. Phương thức này hữu ích để kiểm tra tính hợp lệ trước khi thực hiện các thao tác khác.

### #108. Làm thế nào để truy cập các thông báo lỗi validation của một bản ghi?
**Mức độ:** `Junior`

Phương thức errors trả về một đối tượng ActiveModel::Errors chứa tất cả các thông báo lỗi validation. Các lỗi của một thuộc tính cụ thể có thể được truy cập bằng errors[:attribute] hoặc tất cả các thông báo có thể lấy bằng errors.full_messages. Đối tượng này được điền tự động sau khi gọi valid? hoặc save.

### #109. Làm thế nào để tìm kiếm các bản ghi bằng cách sử dụng điều kiện?
**Mức độ:** `Junior`

Phương thức where lọc các bản ghi dựa trên điều kiện. Nó chấp nhận một hash điều kiện, một chuỗi SQL với placeholder, hoặc một chuỗi SQL thô. Nó trả về một ActiveRecord::Relation được lazy-loaded và có thể nối chuỗi với các phương thức query khác.

### #110. Sự khác biệt giữa save và save! trong ActiveRecord là gì?
**Mức độ:** `Junior`

Phương thức save trả về true nếu việc lưu thành công và false nếu validation thất bại, cho phép xử lý lỗi có điều kiện. Phương thức save! (có bang) ném ra ngoại lệ ActiveRecord::RecordInvalid nếu validation thất bại. Sử dụng save! được khuyến nghị khi việc lưu thất bại nên làm gián đoạn quá trình thực thi.
