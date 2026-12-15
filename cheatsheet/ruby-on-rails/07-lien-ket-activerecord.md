# 07. Liên kết ActiveRecord

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#131** (`Mid-level`) — Nên dùng liên kết nào trong model Comment để chỉ ra rằng một bình luận bắt buộc phải thuộc về một bài viết?
- **#132** (`Mid-level`) — Nên dùng liên kết nào trong model Article để cho phép có nhiều bình luận liên kết?
- **#133** (`Mid-level`) — Nên dùng liên kết nào để một người dùng có một hồ sơ duy nhất, trong đó hồ sơ chứa foreign key?
- **#134** (`Mid-level`) — Làm thế nào để mô hình hóa mối quan hệ nhiều-nhiều giữa Post và Tag với một bảng nối chứa các thuộc tính bổ sung?
- **#135** (`Mid-level`) — Hành vi mặc định của tùy chọn dependent: :destroy trên một liên kết has_many là gì?
- **#136** (`Mid-level`) — Nên dùng tùy chọn dependent nào để xóa nhanh các bản ghi liên kết mà không kích hoạt callback?
- **#137** (`Mid-level`) — Nên dùng tùy chọn dependent nào để ngăn việc xóa bản ghi cha nếu nó có các bản ghi liên kết?
- **#138** (`Mid-level`) — Làm thế nào để định nghĩa một liên kết polymorphic sao cho model Comment có thể thuộc về Article hoặc Photo?
- **#139** (`Mid-level`) — Nên dùng khai báo nào ở phía Article để hoàn thiện một liên kết polymorphic với Comment?
- **#140** (`Mid-level`) — Vai trò của tùy chọn inverse_of trong một association của ActiveRecord là gì?
- **#141** (`Mid-level`) — Sự khác biệt chính giữa has_and_belongs_to_many và has_many :through là gì?
- **#142** (`Mid-level`) — Theo quy ước của Rails, bảng join cho một association has_and_belongs_to_many giữa Author và Book nên được đặt tên như thế nào?
- **#143** (`Mid-level`) — Làm thế nào để tạo một association self-referential để một Employee có thể có một manager cũng là một Employee?
- **#144** (`Mid-level`) — Hành vi của belongs_to kể từ Rails 5 liên quan đến việc validation sự tồn tại của parent là gì?
- **#145** (`Mid-level`) — Làm thế nào để sử dụng has_one :through để truy cập tài khoản ngân hàng của người dùng thông qua hồ sơ của họ?
- **#146** (`Mid-level`) — Tùy chọn nào cho phép chỉ định một foreign key tùy chỉnh khác với quy ước của Rails?
- **#147** (`Mid-level`) — Làm thế nào để định nghĩa một scope mặc định trên một liên kết has_many để chỉ trả về các bình luận đã được duyệt?
- **#148** (`Mid-level`) — Nên dùng tùy chọn nào để một liên kết belongs_to tham chiếu đến một primary key khác với id?
- **#149** (`Mid-level`) — Làm thế nào để cấu hình một liên kết has_many :through để sử dụng một source có tên khác?
- **#150** (`Mid-level`) — Nên dùng tùy chọn source_type nào cho một liên kết has_many :through đa hình?
- **#151** (`Mid-level`) — Callback liên kết nào được kích hoạt sau khi thêm một đối tượng vào một collection has_many?
- **#152** (`Mid-level`) — Làm thế nào để dùng counter_cache nhằm tối ưu việc đếm bình luận của một bài viết?
- **#153** (`Mid-level`) — Sự khác biệt giữa dependent: :nullify và dependent: :destroy đối với một liên kết has_many là gì?
- **#154** (`Mid-level`) — Làm thế nào để cấu hình Single Table Inheritance (STI) để các model Car và Motorcycle kế thừa từ Vehicle?

---

## Câu hỏi & Câu trả lời nhanh

### #131. Nên dùng liên kết nào trong model Comment để chỉ ra rằng một bình luận bắt buộc phải thuộc về một bài viết?
**Mức độ:** `Mid-level`

Liên kết belongs_to được dùng để định nghĩa một mối quan hệ trong đó một bản ghi thuộc về một bản ghi khác. Trong trường hợp này, một Comment thuộc về một Article. Theo quy ước, điều này có nghĩa là bảng comments chứa cột article_id, là một foreign key trỏ đến bảng articles.

### #132. Nên dùng liên kết nào trong model Article để cho phép có nhiều bình luận liên kết?
**Mức độ:** `Mid-level`

Liên kết has_many định nghĩa một mối quan hệ một-nhiều. Một Article có thể có nhiều Comment. Liên kết này là hình ảnh phản chiếu của belongs_to và không lưu foreign key trong bảng của chính nó, mà mong đợi model liên kết (Comment) có cột article_id.

### #133. Nên dùng liên kết nào để một người dùng có một hồ sơ duy nhất, trong đó hồ sơ chứa foreign key?
**Mức độ:** `Mid-level`

Liên kết has_one định nghĩa một mối quan hệ một-một trong đó model còn lại chứa foreign key. Trong trường hợp User has_one :profile, bảng profiles sẽ chứa cột user_id. Đây là nghịch đảo của has_one/belongs_to tùy thuộc vào vị trí của foreign key.

### #134. Làm thế nào để mô hình hóa mối quan hệ nhiều-nhiều giữa Post và Tag với một bảng nối chứa các thuộc tính bổ sung?
**Mức độ:** `Mid-level`

has_many :through cho phép tạo mối quan hệ nhiều-nhiều thông qua một model trung gian (join model). Không giống has_and_belongs_to_many, cách tiếp cận này cho phép thêm các thuộc tính và validation trên bảng nối. Ví dụ, bạn có thể lưu created_at hoặc một thuộc tính position trong model Tagging.

### #135. Hành vi mặc định của tùy chọn dependent: :destroy trên một liên kết has_many là gì?
**Mức độ:** `Mid-level`

Tùy chọn dependent: :destroy kích hoạt các callback destroy trên mỗi bản ghi liên kết khi bản ghi cha bị xóa. Điều này cho phép chạy các kiểm tra hợp lệ, các callback before_destroy/after_destroy và xóa theo tầng các liên kết lồng nhau. Nó chậm hơn :delete_all nhưng đảm bảo tính toàn vẹn dữ liệu.

### #136. Nên dùng tùy chọn dependent nào để xóa nhanh các bản ghi liên kết mà không kích hoạt callback?
**Mức độ:** `Mid-level`

Tùy chọn dependent: :delete_all thực thi trực tiếp một truy vấn SQL DELETE mà không khởi tạo đối tượng Ruby hay gọi các callback. Nó hiệu quả hơn khi xóa nhiều bản ghi, nhưng các callback before_destroy/after_destroy và các liên kết theo tầng dependent: :destroy sẽ không được thực thi.

### #137. Nên dùng tùy chọn dependent nào để ngăn việc xóa bản ghi cha nếu nó có các bản ghi liên kết?
**Mức độ:** `Mid-level`

Tùy chọn dependent: :restrict_with_exception phát sinh ActiveRecord::DeleteRestrictionError nếu cố gắng xóa một bản ghi có các liên kết không rỗng. Nó hữu ích để bảo vệ tính toàn vẹn tham chiếu ở cấp ứng dụng và ngăn việc xóa nhầm dữ liệu liên quan.

### #138. Làm thế nào để định nghĩa một liên kết polymorphic sao cho model Comment có thể thuộc về Article hoặc Photo?
**Mức độ:** `Mid-level`

Một liên kết polymorphic sử dụng hai cột: một cho ID (commentable_id) và một cho kiểu (commentable_type). Ở phía Comment, khai báo belongs_to :commentable, polymorphic: true. Ở phía Article và Photo, dùng has_many :comments, as: :commentable để hoàn thiện mối quan hệ.

### #139. Nên dùng khai báo nào ở phía Article để hoàn thiện một liên kết polymorphic với Comment?
**Mức độ:** `Mid-level`

Tùy chọn as: :commentable cho Rails biết rằng liên kết này là một phần của mối quan hệ polymorphic. Tên commentable tương ứng với tiền tố của các cột commentable_id và commentable_type trong bảng comments. Điều này cho phép Article truy xuất các bình luận của nó qua article.comments.

### #140. Vai trò của tùy chọn inverse_of trong một association của ActiveRecord là gì?
**Mức độ:** `Mid-level`

Tùy chọn inverse_of cho phép Rails nhận biết rằng hai association là nghịch đảo của nhau, từ đó tối ưu bộ nhớ bằng cách tái sử dụng cùng các instance đối tượng. Không có tùy chọn này, post.comments.first.post sẽ nạp một instance post mới thay vì tái sử dụng instance hiện có, gây ra sự không nhất quán và các truy vấn bổ sung.

### #141. Sự khác biệt chính giữa has_and_belongs_to_many và has_many :through là gì?
**Mức độ:** `Mid-level`

has_and_belongs_to_many (HABTM) sử dụng một bảng join đơn giản không có model Ruby liên kết, chỉ giới hạn ở hai foreign key. has_many :through sử dụng một model trung gian đầy đủ, cho phép thêm thuộc tính, validation, callback và scope cho mối quan hệ. Quy ước Rails hiện đại ưu tiên has_many :through vì tính linh hoạt của nó.

### #142. Theo quy ước của Rails, bảng join cho một association has_and_belongs_to_many giữa Author và Book nên được đặt tên như thế nào?
**Mức độ:** `Mid-level`

Theo quy ước của Rails, bảng join cho HABTM nên được đặt tên bằng cách kết hợp cả hai tên bảng ở dạng số nhiều, sắp xếp theo thứ tự bảng chữ cái và phân tách bằng dấu underscore. Authors + Books trở thành authors_books. Quy ước này cho phép Rails tự động phát hiện bảng mà không cần cấu hình tường minh.

### #143. Làm thế nào để tạo một association self-referential để một Employee có thể có một manager cũng là một Employee?
**Mức độ:** `Mid-level`

Một association self-referential sử dụng class_name để trỏ đến cùng model và foreign_key để chỉ định cột foreign key. Ở phía manager, belongs_to :manager với class_name: 'Employee'. Ở phía cấp dưới, has_many :subordinates với class_name: 'Employee' và foreign_key: 'manager_id'.

### #144. Hành vi của belongs_to kể từ Rails 5 liên quan đến việc validation sự tồn tại của parent là gì?
**Mức độ:** `Mid-level`

Kể từ Rails 5, belongs_to tự động validation sự tồn tại của association theo mặc định. Điều này có nghĩa là một bản ghi không thể được lưu nếu parent của nó không tồn tại. Để tắt hành vi này, thêm optional: true vào association hoặc cấu hình config.active_record.belongs_to_required_by_default = false.

### #145. Làm thế nào để sử dụng has_one :through để truy cập tài khoản ngân hàng của người dùng thông qua hồ sơ của họ?
**Mức độ:** `Mid-level`

has_one :through cho phép thiết lập mối quan hệ một-một thông qua một model trung gian. Nếu User has_one :profile và Profile has_one :bank_account, thì User có thể khai báo has_one :bank_account, through: :profile để truy cập trực tiếp user.bank_account mà không cần đi qua profile một cách rõ ràng.

### #146. Tùy chọn nào cho phép chỉ định một foreign key tùy chỉnh khác với quy ước của Rails?
**Mức độ:** `Mid-level`

Tùy chọn foreign_key cho phép chỉ định rõ ràng tên cột foreign key khi nó không tuân theo quy ước của Rails. Ví dụ, has_many :authored_posts, class_name: 'Post', foreign_key: 'author_id' sử dụng author_id thay vì user_id thông thường.

### #147. Làm thế nào để định nghĩa một scope mặc định trên một liên kết has_many để chỉ trả về các bình luận đã được duyệt?
**Mức độ:** `Mid-level`

Một lambda được truyền vào liên kết cho phép định nghĩa các điều kiện mặc định. has_many :comments, -> { where(approved: true) } sẽ chỉ trả về các bình luận có approved là true. Bạn cũng có thể dùng -> { order(:created_at) } để sắp xếp hoặc kết hợp nhiều điều kiện.

### #148. Nên dùng tùy chọn nào để một liên kết belongs_to tham chiếu đến một primary key khác với id?
**Mức độ:** `Mid-level`

Tùy chọn primary_key cho phép chỉ định cột nào của model cha sẽ được dùng làm khóa join. Ví dụ, belongs_to :author, class_name: 'User', primary_key: 'uuid', foreign_key: 'author_uuid' sẽ dùng cột uuid của User thay vì id cho việc join.

### #149. Làm thế nào để cấu hình một liên kết has_many :through để sử dụng một source có tên khác?
**Mức độ:** `Mid-level`

Tùy chọn source cho phép chỉ định tên liên kết trong model trung gian khi nó khác với tên liên kết cuối cùng. Ví dụ, has_many :subscribers, through: :subscriptions, source: :user cho biết rằng Subscription có một liên kết user, không phải subscribers.

### #150. Nên dùng tùy chọn source_type nào cho một liên kết has_many :through đa hình?
**Mức độ:** `Mid-level`

Khi một liên kết has_many :through đi qua một quan hệ đa hình, source_type chỉ định kiểu cần lọc. Ví dụ, has_many :posts, through: :taggings, source: :taggable, source_type: 'Post' chỉ lọc các bản ghi có taggable_type là 'Post', bỏ qua các kiểu khác như 'Photo'.

### #151. Callback liên kết nào được kích hoạt sau khi thêm một đối tượng vào một collection has_many?
**Mức độ:** `Mid-level`

Các liên kết has_many hỗ trợ nhiều callback: before_add, after_add, before_remove, after_remove. Callback after_add được kích hoạt sau khi một đối tượng được thêm vào collection, dù thông qua <<, push, concat hay create. Điều này cho phép thực thi logic tùy chỉnh như cập nhật bộ đếm.

### #152. Làm thế nào để dùng counter_cache nhằm tối ưu việc đếm bình luận của một bài viết?
**Mức độ:** `Mid-level`

counter_cache tự động duy trì một bộ đếm trong model cha. Việc khai báo belongs_to :article, counter_cache: true trong Comment yêu cầu một cột comments_count trong bảng articles. Rails tăng/giảm bộ đếm này khi tạo/xóa, tránh các truy vấn COUNT(*) tốn kém.

### #153. Sự khác biệt giữa dependent: :nullify và dependent: :destroy đối với một liên kết has_many là gì?
**Mức độ:** `Mid-level`

dependent: :nullify đặt foreign key của các bản ghi liên kết thành NULL, khiến chúng mồ côi nhưng vẫn giữ lại trong cơ sở dữ liệu. dependent: :destroy xóa các bản ghi liên kết về mặt vật lý bằng cách gọi phương thức destroy của chúng. Việc lựa chọn phụ thuộc vào việc dữ liệu mồ côi có ý nghĩa trong bối cảnh nghiệp vụ hay không.

### #154. Làm thế nào để cấu hình Single Table Inheritance (STI) để các model Car và Motorcycle kế thừa từ Vehicle?
**Mức độ:** `Mid-level`

STI sử dụng một bảng duy nhất với một cột type lưu trữ tên lớp. Các model Car và Motorcycle kế thừa từ Vehicle (lớp này kế thừa từ ApplicationRecord). Rails tự động quản lý cột type để phân biệt các bản ghi. Tất cả các cột của mọi kiểu con phải tồn tại trong bảng vehicles.
