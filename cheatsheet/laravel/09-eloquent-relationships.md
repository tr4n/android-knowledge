# 09. Eloquent Relationships

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#164** (`Mid-level`) — Quan hệ hasOne trong Eloquent là gì?
- **#165** (`Mid-level`) — Làm thế nào để định nghĩa quan hệ hasMany trong một model Eloquent?
- **#166** (`Mid-level`) — Sử dụng phương thức nào để định nghĩa quan hệ ngược của hasOne hoặc hasMany?
- **#167** (`Mid-level`) — Làm thế nào để tạo một quan hệ Many-to-Many trong Eloquent?
- **#168** (`Mid-level`) — Quy ước đặt tên cho bảng pivot trong một quan hệ Many-to-Many là gì?
- **#169** (`Mid-level`) — Khi nào nên sử dụng hasOne thay vì hasMany?
- **#170** (`Mid-level`) — Làm thế nào để truy cập dữ liệu từ một quan hệ được định nghĩa trong model Eloquent?
- **#171** (`Mid-level`) — Sự khác biệt giữa việc truy cập một quan hệ như một thuộc tính và như một phương thức là gì?
- **#172** (`Mid-level`) — Vấn đề N+1 trong các quan hệ Eloquent là gì?
- **#173** (`Mid-level`) — Làm thế nào để tránh vấn đề N+1 với các quan hệ Eloquent?
- **#174** (`Mid-level`) — Phương thức nào cho phép tải các quan hệ sau khi truy xuất model ban đầu?
- **#175** (`Mid-level`) — Làm thế nào để tải các quan hệ lồng nhau với Eloquent?
- **#176** (`Mid-level`) — Làm thế nào để thêm các ràng buộc khi tải một quan hệ với with()?
- **#177** (`Mid-level`) — Làm thế nào để truy cập các cột bổ sung từ bảng pivot trong một quan hệ Many-to-Many?
- **#178** (`Mid-level`) — Phương thức nào cho phép tự động thêm timestamps vào một bảng pivot?
- **#179** (`Mid-level`) — Làm thế nào để lọc kết quả truy vấn dựa trên sự tồn tại của một quan hệ?
- **#180** (`Mid-level`) — Làm thế nào để kết hợp has() với các điều kiện trên các thuộc tính của quan hệ?
- **#181** (`Mid-level`) — Làm thế nào để đếm số lượng bản ghi liên quan mà không tải toàn bộ quan hệ?
- **#182** (`Mid-level`) — Quan hệ đa hình trong Eloquent là gì?
- **#183** (`Mid-level`) — Làm thế nào để định nghĩa một quan hệ đa hình One-to-Many trong Eloquent?
- **#184** (`Mid-level`) — Quan hệ Has Many Through là gì và khi nào sử dụng nó?
- **#185** (`Mid-level`) — Làm thế nào để tạo hoặc cập nhật một bản ghi liên quan thông qua một quan hệ?
- **#186** (`Mid-level`) — Phương thức nào cho phép tạo nhiều bản ghi liên quan trong một thao tác duy nhất?
- **#187** (`Mid-level`) — Làm thế nào để đồng bộ các bản ghi của một quan hệ Many-to-Many?
- **#188** (`Mid-level`) — Sự khác biệt giữa attach() và sync() trong một quan hệ Many-to-Many là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #164. Quan hệ hasOne trong Eloquent là gì?
**Mức độ:** `Mid-level`

hasOne() định nghĩa một quan hệ One-to-One trong đó model hiện tại sở hữu một bản ghi liên quan duy nhất trong một bảng khác. Quan hệ này hữu ích cho các liên kết như User và Profile, nơi mỗi người dùng có một profile duy nhất. Chiều ngược lại của quan hệ này được định nghĩa bằng belongsTo() trên model liên quan.

### #165. Làm thế nào để định nghĩa quan hệ hasMany trong một model Eloquent?
**Mức độ:** `Mid-level`

Phương thức hasMany() được sử dụng trong model cha để khai báo rằng nó sở hữu nhiều bản ghi của một model khác. Nó nhận tham số là lớp của model liên quan, và tùy chọn là foreign key và local key. Quan hệ này lý tưởng cho các trường hợp như một tác giả sở hữu nhiều bài viết.

### #166. Sử dụng phương thức nào để định nghĩa quan hệ ngược của hasOne hoặc hasMany?
**Mức độ:** `Mid-level`

belongsTo() định nghĩa quan hệ ngược ở phía con khi model cha sử dụng hasOne() hoặc hasMany(). Phương thức này cho biết model hiện tại thuộc về một model khác và sử dụng foreign key để thiết lập kết nối. Nó rất cần thiết để duyệt quan hệ theo cả hai chiều.

### #167. Làm thế nào để tạo một quan hệ Many-to-Many trong Eloquent?
**Mức độ:** `Mid-level`

belongsToMany() cho phép tạo một quan hệ Many-to-Many giữa hai model thông qua một bảng pivot trung gian. Phương thức này yêu cầu một bảng nối có tên tuân theo quy ước thứ tự bảng chữ cái của hai model. Nó được dùng cho các trường hợp như người dùng có nhiều role và role thuộc về nhiều người dùng.

### #168. Quy ước đặt tên cho bảng pivot trong một quan hệ Many-to-Many là gì?
**Mức độ:** `Mid-level`

Eloquent tuân theo một quy ước đặt tên nghiêm ngặt cho các bảng pivot: tên của cả hai model ở dạng chữ thường, số ít, được phân tách bằng dấu gạch dưới và sắp xếp theo thứ tự bảng chữ cái. Ví dụ, với các model Role và User, bảng pivot được đặt tên là role_user. Quy ước này có thể được tùy chỉnh bằng cách truyền tên bảng làm tham số thứ hai của belongsToMany().

### #169. Khi nào nên sử dụng hasOne thay vì hasMany?
**Mức độ:** `Mid-level`

hasOne() phù hợp khi model cha chỉ sở hữu một bản ghi liên quan, chẳng hạn như một người dùng có một profile duy nhất hoặc một đơn hàng có một hóa đơn duy nhất. hasMany() được dùng khi model cha có thể có nhiều bản ghi liên quan. Việc chọn đúng quan hệ đảm bảo một API nhất quán và tránh nhầm lẫn khi truy cập dữ liệu.

### #170. Làm thế nào để truy cập dữ liệu từ một quan hệ được định nghĩa trong model Eloquent?
**Mức độ:** `Mid-level`

Eloquent cho phép truy cập các quan hệ như những thuộc tính động của đối tượng. Sau khi quan hệ được định nghĩa qua một phương thức, chỉ cần gọi thuộc tính đó trên instance của model để lấy dữ liệu liên quan. Cách tiếp cận này sử dụng lazy loading theo mặc định, chỉ tải dữ liệu khi nó được truy cập lần đầu tiên.

### #171. Sự khác biệt giữa việc truy cập một quan hệ như một thuộc tính và như một phương thức là gì?
**Mức độ:** `Mid-level`

Truy cập một quan hệ như một thuộc tính trả về trực tiếp các kết quả đã tải, trong khi gọi nó như một phương thức trả về một query builder cho phép thêm các ràng buộc bổ sung. Sự phân biệt này rất quan trọng: thuộc tính được dùng để lấy dữ liệu, phương thức để xây dựng các truy vấn tùy chỉnh với where, orderBy hoặc các mệnh đề khác trước khi thực thi.

### #172. Vấn đề N+1 trong các quan hệ Eloquent là gì?
**Mức độ:** `Mid-level`

Vấn đề N+1 xảy ra với lazy loading khi một truy vấn ban đầu tải N bản ghi, sau đó một truy vấn bổ sung được thực thi cho mỗi bản ghi để tải quan hệ của nó, tổng cộng là N+1 truy vấn. Điều này làm giảm hiệu suất đáng kể. Giải pháp là sử dụng eager loading với with() để tải tất cả các quan hệ chỉ trong 2 truy vấn thay vì N+1.

### #173. Làm thế nào để tránh vấn đề N+1 với các quan hệ Eloquent?
**Mức độ:** `Mid-level`

Phương thức with() cho phép thực hiện eager loading bằng cách tải trước các quan hệ được chỉ định từ truy vấn ban đầu. Thay vì thực thi một truy vấn cho mỗi bản ghi, Eloquent tải tất cả các model cha rồi tất cả các quan hệ của chúng trong một truy vấn bổ sung duy nhất. Cách tiếp cận này giảm đáng kể số lượng truy vấn và cải thiện hiệu suất ứng dụng.

### #174. Phương thức nào cho phép tải các quan hệ sau khi truy xuất model ban đầu?
**Mức độ:** `Mid-level`

load() cho phép thực hiện lazy eager loading bằng cách tải các quan hệ trên một collection hoặc instance model đã được truy xuất. Phương thức này hữu ích khi không thể dự đoán quan hệ nào sẽ cần thiết trong truy vấn ban đầu. Nó tránh vấn đề N+1 bằng cách tải tất cả các quan hệ được yêu cầu trong một truy vấn bổ sung duy nhất.

### #175. Làm thế nào để tải các quan hệ lồng nhau với Eloquent?
**Mức độ:** `Mid-level`

Eloquent cho phép tải các quan hệ lồng nhau bằng cách sử dụng ký hiệu dấu chấm trong with(). Cú pháp này tải hiệu quả các chuỗi quan hệ trong một câu lệnh duy nhất, chẳng hạn như tải các bài viết của tác giả cùng với các bình luận của mỗi bài viết. Cách tiếp cận này duy trì hiệu suất tốt trong khi truy cập các cấu trúc dữ liệu phức tạp.

### #176. Làm thế nào để thêm các ràng buộc khi tải một quan hệ với with()?
**Mức độ:** `Mid-level`

with() chấp nhận một mảng kết hợp trong đó key là tên quan hệ và value là một closure nhận query builder. Closure này cho phép thêm các ràng buộc như where, orderBy hoặc limit để lọc hoặc sắp xếp các quan hệ được tải. Kỹ thuật này tối ưu hiệu suất bằng cách chỉ tải dữ liệu cần thiết trong khi tránh vấn đề N+1.

### #177. Làm thế nào để truy cập các cột bổ sung từ bảng pivot trong một quan hệ Many-to-Many?
**Mức độ:** `Mid-level`

withPivot() cho phép truy cập các cột bổ sung từ bảng pivot bằng cách chỉ định chúng khi định nghĩa quan hệ. Các cột này sau đó có thể truy cập thông qua thuộc tính pivot trên các model liên quan. Tính năng này rất cần thiết để lưu trữ metadata về quan hệ, chẳng hạn như ngày gán hoặc trạng thái.

### #178. Phương thức nào cho phép tự động thêm timestamps vào một bảng pivot?
**Mức độ:** `Mid-level`

withTimestamps() tự động thêm việc quản lý các cột created_at và updated_at trong bảng pivot trong các thao tác attach hoặc cập nhật. Phương thức này được nối chuỗi với belongsToMany() khi định nghĩa quan hệ. Nó hữu ích để theo dõi lịch sử các liên kết giữa các model.

### #179. Làm thế nào để lọc kết quả truy vấn dựa trên sự tồn tại của một quan hệ?
**Mức độ:** `Mid-level`

has() cho phép lọc các model có ít nhất một bản ghi liên quan trong quan hệ được chỉ định. Phương thức này cũng chấp nhận một toán tử và một số để có các ràng buộc chính xác hơn. Nó rất cần thiết để xây dựng các truy vấn phức tạp dựa trên quan hệ, chẳng hạn như truy xuất tất cả các tác giả đã xuất bản ít nhất ba bài viết.

### #180. Làm thế nào để kết hợp has() với các điều kiện trên các thuộc tính của quan hệ?
**Mức độ:** `Mid-level`

whereHas() kết hợp chức năng của has() với khả năng thêm các ràng buộc trên các thuộc tính của quan hệ thông qua một closure. Phương thức này cho phép lọc các model cha dựa trên các điều kiện phức tạp về quan hệ của chúng, chẳng hạn như truy xuất những người dùng có đơn hàng với số tiền lớn hơn một trăm euro.

### #181. Làm thế nào để đếm số lượng bản ghi liên quan mà không tải toàn bộ quan hệ?
**Mức độ:** `Mid-level`

withCount() thêm một cột ảo vào model cha chứa số lượng bản ghi liên quan, mà không tải dữ liệu đầy đủ của quan hệ. Phương thức này thực hiện một truy vấn được tối ưu sử dụng COUNT() trong SQL. Kết quả có thể truy cập thông qua một thuộc tính được định dạng là relation_count, cung cấp một giải pháp hiệu năng cao để hiển thị thống kê.

### #182. Quan hệ đa hình trong Eloquent là gì?
**Mức độ:** `Mid-level`

Một quan hệ đa hình cho phép một model thuộc về nhiều loại model cha thông qua một liên kết duy nhất. Nó sử dụng hai cột: một để lưu ID của model cha và một cho loại model của nó. Cách tiếp cận này hữu ích cho các tính năng như bình luận có thể được đính kèm vào các loại nội dung khác nhau mà không cần nhân bản các bảng.

### #183. Làm thế nào để định nghĩa một quan hệ đa hình One-to-Many trong Eloquent?
**Mức độ:** `Mid-level`

morphMany() trên model cha và morphTo() trên model con định nghĩa một quan hệ đa hình One-to-Many. Model cha khai báo rằng nó sở hữu nhiều bản ghi thuộc một loại có thể thuộc về các model cha khác nhau, trong khi model con dùng morphTo() để giải quyết động loại của model cha. Cấu trúc này cần hai cột trong bảng con để lưu loại và ID của model cha.

### #184. Quan hệ Has Many Through là gì và khi nào sử dụng nó?
**Mức độ:** `Mid-level`

hasManyThrough() cho phép truy cập các quan hệ ở xa thông qua một model trung gian, tạo ra một lối tắt tiện lợi qua một chuỗi quan hệ. Ví dụ, một quốc gia có thể có nhiều bài viết thông qua người dùng của nó. Quan hệ này tránh phải tải tường minh model trung gian khi chỉ cần quan hệ cuối cùng, giúp đơn giản hóa code và cải thiện khả năng đọc.

### #185. Làm thế nào để tạo hoặc cập nhật một bản ghi liên quan thông qua một quan hệ?
**Mức độ:** `Mid-level`

save() cho phép tạo hoặc cập nhật một bản ghi liên quan bằng cách tự động quản lý các khóa ngoại. Phương thức này được gọi trên quan hệ và nhận một instance của model liên quan làm tham số. Nó đơn giản hóa việc quản lý liên kết bằng cách tránh thao tác thủ công với khóa ngoại, đảm bảo tính nhất quán của dữ liệu.

### #186. Phương thức nào cho phép tạo nhiều bản ghi liên quan trong một thao tác duy nhất?
**Mức độ:** `Mid-level`

createMany() cho phép tạo nhiều bản ghi liên quan trong một thao tác duy nhất bằng cách truyền một mảng các mảng kết hợp. Phương thức này tối ưu hiệu năng bằng cách gộp các thao tác chèn và tự động quản lý khóa ngoại cho mỗi bản ghi được tạo. Nó đặc biệt hữu ích để khởi tạo dữ liệu thử nghiệm hoặc nhập các tập dữ liệu.

### #187. Làm thế nào để đồng bộ các bản ghi của một quan hệ Many-to-Many?
**Mức độ:** `Mid-level`

sync() thay thế hoàn toàn các liên kết hiện có của một quan hệ Many-to-Many bằng các liên kết mới được chỉ định trong mảng truyền vào làm tham số. Phương thức này tự động gỡ các liên kết cũ và gắn các liên kết mới trong một thao tác duy nhất. Nó lý tưởng để quản lý các biểu mẫu chọn nhiều nơi người dùng có thể tự do thay đổi lựa chọn của họ.

### #188. Sự khác biệt giữa attach() và sync() trong một quan hệ Many-to-Many là gì?
**Mức độ:** `Mid-level`

attach() thêm các liên kết mới mà không động đến các liên kết hiện có, cho phép tích lũy liên kết theo thời gian. sync() thay thế hoàn toàn tất cả các liên kết hiện có bằng những liên kết được chỉ định, tạo ra một trạng thái hoàn chỉnh mới. Lựa chọn tùy thuộc vào nhu cầu: attach() để thêm dần, sync() để định nghĩa trạng thái cuối cùng của quan hệ.
