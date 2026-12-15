# 10. Doctrine Nâng cao

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#201** (`Mid-level`) — Lệnh nào tạo ra một migration Doctrine mới trong Symfony?
- **#202** (`Mid-level`) — lifecycle callback nào được kích hoạt trước khi một entity được chèn vào cơ sở dữ liệu?
- **#203** (`Mid-level`) — Làm thế nào để bật lifecycle callback trên một entity Doctrine?
- **#204** (`Mid-level`) — Lệnh nào thực thi tất cả các migration đang chờ trong Doctrine?
- **#205** (`Mid-level`) — Sử dụng callback Doctrine nào để tự động cập nhật trường 'updatedAt' mỗi khi có thay đổi?
- **#206** (`Mid-level`) — Chiến lược kế thừa nào của Doctrine lưu trữ tất cả các class trong một bảng duy nhất với một cột discriminator?
- **#207** (`Mid-level`) — Làm thế nào để rollback migration được thực thi gần nhất trong Doctrine?
- **#208** (`Mid-level`) — Ưu điểm chính của chiến lược kế thừa JOINED so với SINGLE_TABLE là gì?
- **#209** (`Mid-level`) — Sự khác biệt giữa Entity Listener và Lifecycle Callback trong Doctrine là gì?
- **#210** (`Mid-level`) — Làm thế nào để tạo một kiểu Doctrine tùy chỉnh để lưu trữ một đối tượng nghiệp vụ phức tạp?
- **#211** (`Mid-level`) — Sự kiện Doctrine nào cho phép chặn và sửa đổi các thay đổi trước khi flush?
- **#212** (`Mid-level`) — Làm thế nào để tối ưu hóa việc tải các quan hệ nhằm tránh vấn đề N+1?
- **#213** (`Mid-level`) — Phương thức nào của UnitOfWork cho phép tính toán lại các thay đổi của một entity?
- **#214** (`Mid-level`) — Sử dụng attribute nào để định nghĩa cột discriminator trong kế thừa Doctrine?
- **#215** (`Mid-level`) — Làm thế nào để thực hiện chèn hàng loạt một cách hiệu quả với Doctrine?
- **#216** (`Mid-level`) — Vai trò của attribute DiscriminatorMap trong kế thừa Doctrine là gì?
- **#217** (`Mid-level`) — Làm thế nào để đăng ký một type Doctrine tùy chỉnh trong Symfony?
- **#218** (`Mid-level`) — Sự khác biệt giữa Event Subscriber và Entity Listener trong Doctrine là gì?
- **#219** (`Mid-level`) — Làm thế nào để sử dụng second level cache (L2) của Doctrine để cải thiện hiệu năng?
- **#220** (`Mid-level`) — Làm thế nào để xử lý migration đúng cách trong môi trường production nhiều máy chủ?
- **#221** (`Mid-level`) — callback nào cho phép truy cập EntityManager trong một phương thức lifecycle?
- **#222** (`Mid-level`) — Làm thế nào để xử lý một entity trừu tượng được nhiều entity chia sẻ mà không có bảng riêng?
- **#223** (`Mid-level`) — Làm thế nào để tối ưu hóa các truy vấn Doctrine khi xử lý khối lượng dữ liệu lớn?
- **#224** (`Mid-level`) — Làm thế nào để triển khai soft delete với Doctrine mà không cần extension của bên thứ ba?

---

## Câu hỏi & Câu trả lời nhanh

### #201. Lệnh nào tạo ra một migration Doctrine mới trong Symfony?
**Mức độ:** `Mid-level`

Lệnh doctrine:migrations:diff so sánh schema hiện tại của cơ sở dữ liệu với metadata của entity và tự động tạo ra một migration chứa các điểm khác biệt. Đây là phương pháp được khuyến nghị để tạo migration vì nó tránh được lỗi thủ công và đảm bảo tính nhất quán giữa mã nguồn và cơ sở dữ liệu.

### #202. lifecycle callback nào được kích hoạt trước khi một entity được chèn vào cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Callback PrePersist được thực thi trước khi một entity mới được persist vào cơ sở dữ liệu. Đây là nơi lý tưởng để khởi tạo các giá trị mặc định như timestamp tạo mới hoặc tạo ra các định danh duy nhất trước khi chèn.

### #203. Làm thế nào để bật lifecycle callback trên một entity Doctrine?
**Mức độ:** `Mid-level`

Thuộc tính HasLifecycleCallbacks phải được thêm vào lớp entity để bật các callback. Nếu không có thuộc tính này, các phương thức được chú thích bằng PrePersist, PostUpdate và các callback khác sẽ không bao giờ được Doctrine thực thi.

### #204. Lệnh nào thực thi tất cả các migration đang chờ trong Doctrine?
**Mức độ:** `Mid-level`

Lệnh doctrine:migrations:migrate thực thi tất cả các migration chưa được áp dụng vào cơ sở dữ liệu. Nó kiểm tra bảng theo dõi migration để xác định những migration nào cần được thực thi và áp dụng chúng theo thứ tự thời gian.

### #205. Sử dụng callback Doctrine nào để tự động cập nhật trường 'updatedAt' mỗi khi có thay đổi?
**Mức độ:** `Mid-level`

Callback PreUpdate được kích hoạt trước mỗi lần cập nhật của một entity đã được persist. Đây là callback phù hợp để cập nhật timestamp sửa đổi vì nó được thực thi tự động trước khi các thay đổi được ghi vào cơ sở dữ liệu.

### #206. Chiến lược kế thừa nào của Doctrine lưu trữ tất cả các class trong một bảng duy nhất với một cột discriminator?
**Mức độ:** `Mid-level`

Chiến lược Single Table Inheritance (SINGLE_TABLE) lưu trữ tất cả các entity trong hệ thống phân cấp vào một bảng duy nhất. Một cột discriminator xác định kiểu thực tế của mỗi bản ghi. Chiến lược này mang lại hiệu suất đọc tốt nhất nhưng có thể dẫn đến nhiều cột nullable.

### #207. Làm thế nào để rollback migration được thực thi gần nhất trong Doctrine?
**Mức độ:** `Mid-level`

Lệnh doctrine:migrations:migrate với tùy chọn prev thực thi phương thức down của migration được áp dụng gần nhất, qua đó đảo ngược các tác động của nó. Cũng có thể chỉ định một phiên bản cụ thể để trở về trạng thái trước đó của cơ sở dữ liệu.

### #208. Ưu điểm chính của chiến lược kế thừa JOINED so với SINGLE_TABLE là gì?
**Mức độ:** `Mid-level`

Chiến lược JOINED tạo một bảng cho mỗi class trong hệ thống phân cấp, qua đó tránh các cột nullable. Mỗi bảng chỉ chứa các trường riêng của class đó, giúp chuẩn hóa dữ liệu tốt hơn và tránh lãng phí không gian. Đổi lại, các truy vấn yêu cầu join giữa các bảng.

### #209. Sự khác biệt giữa Entity Listener và Lifecycle Callback trong Doctrine là gì?
**Mức độ:** `Mid-level`

Entity Listener là các service tách biệt khỏi entity, cho phép dependency injection và phân tách trách nhiệm tốt hơn. Lifecycle Callback là các phương thức được định nghĩa trực tiếp trong entity, đơn giản hơn nhưng không thể truy cập service container của Symfony.

### #210. Làm thế nào để tạo một kiểu Doctrine tùy chỉnh để lưu trữ một đối tượng nghiệp vụ phức tạp?
**Mức độ:** `Mid-level`

Để tạo một kiểu tùy chỉnh, bạn cần kế thừa class Type của Doctrine và triển khai các phương thức convertToPHPValue và convertToDatabaseValue. Các phương thức này xử lý việc chuyển đổi giữa biểu diễn PHP của đối tượng và biểu diễn của nó trong cơ sở dữ liệu.

### #211. Sự kiện Doctrine nào cho phép chặn và sửa đổi các thay đổi trước khi flush?
**Mức độ:** `Mid-level`

Sự kiện onFlush được kích hoạt sau khi EntityManager đã tính toán các changeset nhưng trước khi các truy vấn SQL được thực thi. Đây là thời điểm lý tưởng để sửa đổi, thêm hoặc xóa các entity vì các thay đổi sẽ được đưa vào transaction hiện tại.

### #212. Làm thế nào để tối ưu hóa việc tải các quan hệ nhằm tránh vấn đề N+1?
**Mức độ:** `Mid-level`

Fetch EAGER hoặc sử dụng join trong các truy vấn DQL/QueryBuilder cho phép tải các quan hệ trong một truy vấn duy nhất thay vì một truy vấn cho mỗi entity liên quan. Điều này tránh được vấn đề N+1, nơi N truy vấn bổ sung được thực thi để tải các quan hệ của N entity.

### #213. Phương thức nào của UnitOfWork cho phép tính toán lại các thay đổi của một entity?
**Mức độ:** `Mid-level`

Phương thức recomputeSingleEntityChangeSet buộc tính toán lại changeset của một entity cụ thể. Điều này đặc biệt hữu ích trong các event listener khi một entity bị sửa đổi sau khi EntityManager đã tính toán changeset ban đầu.

### #214. Sử dụng attribute nào để định nghĩa cột discriminator trong kế thừa Doctrine?
**Mức độ:** `Mid-level`

Attribute DiscriminatorColumn định nghĩa cột được sử dụng để lưu trữ kiểu entity trong các chiến lược kế thừa. Cột này chứa một giá trị cho phép Doctrine khởi tạo đúng lớp khi hydrate kết quả truy vấn.

### #215. Làm thế nào để thực hiện chèn hàng loạt một cách hiệu quả với Doctrine?
**Mức độ:** `Mid-level`

Đối với chèn hàng loạt, nên flush theo từng lô và clear EntityManager thường xuyên. Việc này giải phóng bộ nhớ bằng cách tách các entity đã được persist và ngăn UnitOfWork trở nên quá lớn.

### #216. Vai trò của attribute DiscriminatorMap trong kế thừa Doctrine là gì?
**Mức độ:** `Mid-level`

DiscriminatorMap liên kết các giá trị của cột discriminator với các lớp cụ thể trong hệ thống phân cấp. Mỗi mục xác định lớp nào sẽ được khởi tạo khi Doctrine đọc một giá trị cụ thể trong cột discriminator.

### #217. Làm thế nào để đăng ký một type Doctrine tùy chỉnh trong Symfony?
**Mức độ:** `Mid-level`

Các type Doctrine tùy chỉnh được khai báo trong cấu hình doctrine.yaml dưới khóa dbal.types. Mỗi type phải chỉ định một tên duy nhất và lớp triển khai logic chuyển đổi giữa PHP và cơ sở dữ liệu.

### #218. Sự khác biệt giữa Event Subscriber và Entity Listener trong Doctrine là gì?
**Mức độ:** `Mid-level`

Event Subscriber lắng nghe các sự kiện từ tất cả các entity và có thể xử lý nhiều loại sự kiện trong một lớp duy nhất. Entity Listener gắn với một entity cụ thể và chỉ phản ứng với các sự kiện của entity đó, mang lại sự kết hợp chặt chẽ hơn nhưng có mục tiêu rõ ràng hơn.

### #219. Làm thế nào để sử dụng second level cache (L2) của Doctrine để cải thiện hiệu năng?
**Mức độ:** `Mid-level`

Second level cache được cấu hình trên các entity bằng attribute Cache và cần được kích hoạt trong doctrine.yaml. Nó cache các entity và collection ở cấp ứng dụng, giảm các truy vấn cơ sở dữ liệu cho dữ liệu được truy cập thường xuyên.

### #220. Làm thế nào để xử lý migration đúng cách trong môi trường production nhiều máy chủ?
**Mức độ:** `Mid-level`

Trong môi trường production nhiều máy chủ, migration phải được thực thi một lần từ một điểm trung tâm, không phải trên từng máy chủ riêng lẻ. Tùy chọn --no-interaction tránh các prompt và --allow-no-migration ngăn lỗi nếu không có migration nào đang chờ.

### #221. callback nào cho phép truy cập EntityManager trong một phương thức lifecycle?
**Mức độ:** `Mid-level`

Không có lifecycle callback nào cung cấp EntityManager trực tiếp vì các callback này được định nghĩa trong chính entity. Để truy cập EntityManager, bạn phải sử dụng Entity Listener hoặc Event Subscriber vốn là các service và có thể nhận EntityManager thông qua dependency injection.

### #222. Làm thế nào để xử lý một entity trừu tượng được nhiều entity chia sẻ mà không có bảng riêng?
**Mức độ:** `Mid-level`

MappedSuperclass cho phép định nghĩa một lớp trừu tượng có các thuộc tính và phương thức được kế thừa bởi các entity cụ thể, nhưng không có bảng riêng trong cơ sở dữ liệu. Điều này hữu ích cho các đặc điểm chung như timestamps hoặc định danh.

### #223. Làm thế nào để tối ưu hóa các truy vấn Doctrine khi xử lý khối lượng dữ liệu lớn?
**Mức độ:** `Mid-level`

Đối với khối lượng lớn, điều cốt yếu là sử dụng iterate hoặc toIterable để xử lý kết quả từng cái một mà không tải tất cả vào bộ nhớ. Kết hợp với flush theo lô và các lệnh gọi clear, điều này duy trì mức tiêu thụ bộ nhớ ổn định bất kể khối lượng.

### #224. Làm thế nào để triển khai soft delete với Doctrine mà không cần extension của bên thứ ba?
**Mức độ:** `Mid-level`

Soft delete gốc được triển khai bằng một trường deletedAt nullable, một lifecycle callback PreRemove đặt ngày thay vì xóa, và các filter Doctrine toàn cục tự động loại trừ các entity đã xóa khỏi các truy vấn. Cách tiếp cận này mang lại toàn quyền kiểm soát hành vi.
