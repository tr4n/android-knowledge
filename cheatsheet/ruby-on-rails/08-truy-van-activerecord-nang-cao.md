# 08. Truy vấn ActiveRecord nâng cao

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 28
- **Phân bố mức độ:** Junior: 0 | Mid-level: 28 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#155** (`Mid-level`) — Phương thức ActiveRecord nào lấy một bản ghi theo primary key của nó và ném ra ngoại lệ nếu không tìm thấy?
- **#156** (`Mid-level`) — Sự khác biệt chính giữa find_by và where.first trong ActiveRecord là gì?
- **#157** (`Mid-level`) — Làm thế nào để truyền nhiều điều kiện cho phương thức where trong ActiveRecord?
- **#158** (`Mid-level`) — Vấn đề N+1 trong ActiveRecord là gì?
- **#159** (`Mid-level`) — Nên dùng phương thức nào để giải quyết vấn đề N+1 bằng cách tải trước các association?
- **#160** (`Mid-level`) — Sự khác biệt giữa includes, preload và eager_load trong ActiveRecord là gì?
- **#161** (`Mid-level`) — Khi nào nên dùng joins thay vì includes trong ActiveRecord?
- **#162** (`Mid-level`) — Nên dùng phương thức nào để thực hiện LEFT OUTER JOIN trong ActiveRecord?
- **#163** (`Mid-level`) — Làm thế nào để sử dụng where với điều kiện OR trong ActiveRecord?
- **#164** (`Mid-level`) — Transaction trong ActiveRecord là gì và tại sao nên sử dụng nó?
- **#165** (`Mid-level`) — Làm thế nào để tạo một transaction trong ActiveRecord?
- **#166** (`Mid-level`) — Sự khác biệt giữa optimistic locking và pessimistic locking trong ActiveRecord là gì?
- **#167** (`Mid-level`) — Làm thế nào để bật optimistic locking trên một model ActiveRecord?
- **#168** (`Mid-level`) — Làm thế nào để thực hiện pessimistic locking trên một bản ghi trong ActiveRecord?
- **#169** (`Mid-level`) — Phương thức nào được dùng để thực thi raw SQL trong ActiveRecord?
- **#170** (`Mid-level`) — Làm thế nào để ngăn chặn SQL injection khi sử dụng điều kiện where với chuỗi?
- **#171** (`Mid-level`) — Sự khác biệt giữa pluck và select trong ActiveRecord là gì?
- **#172** (`Mid-level`) — Làm thế nào để phân trang kết quả của một truy vấn ActiveRecord?
- **#173** (`Mid-level`) — Nên dùng phương thức nào để đếm bản ghi mà không tải chúng vào bộ nhớ?
- **#174** (`Mid-level`) — Nên dùng phương thức nào để xử lý một số lượng lớn bản ghi theo lô?
- **#175** (`Mid-level`) — Làm thế nào để sử dụng group và having cho các truy vấn tổng hợp trong ActiveRecord?
- **#176** (`Mid-level`) — Sự khác biệt giữa exists? và present? khi kiểm tra sự tồn tại của bản ghi là gì?
- **#177** (`Mid-level`) — Làm thế nào để sử dụng distinct để loại bỏ các bản trùng lặp trong một truy vấn ActiveRecord?
- **#178** (`Mid-level`) — Ngoại lệ nào được phát sinh khi xảy ra xung đột optimistic locking trong ActiveRecord?
- **#179** (`Mid-level`) — Làm thế nào để sử dụng where.not để loại trừ các bản ghi trong ActiveRecord?
- **#180** (`Mid-level`) — Làm thế nào để buộc một truy vấn sử dụng một index cụ thể với from trong ActiveRecord?
- **#181** (`Mid-level`) — Làm thế nào để sử dụng transaction lồng nhau (savepoint) trong ActiveRecord?
- **#182** (`Mid-level`) — Công cụ hoặc gem nào tự động phát hiện các vấn đề N+1 trong quá trình phát triển?

---

## Câu hỏi & Câu trả lời nhanh

### #155. Phương thức ActiveRecord nào lấy một bản ghi theo primary key của nó và ném ra ngoại lệ nếu không tìm thấy?
**Mức độ:** `Mid-level`

Phương thức find lấy một bản ghi theo primary key của nó và ném ra ngoại lệ ActiveRecord::RecordNotFound nếu bản ghi không tồn tại. Điều này đảm bảo code thất bại một cách rõ ràng thay vì tiếp tục với giá trị nil. Để tránh ngoại lệ và trả về nil thay thế, hãy dùng find_by(id: value).

### #156. Sự khác biệt chính giữa find_by và where.first trong ActiveRecord là gì?
**Mức độ:** `Mid-level`

find_by trả về trực tiếp một bản ghi đơn hoặc nil, trong khi where.first trả về một relation ActiveRecord rồi gọi first để lấy kết quả đầu tiên. Trên thực tế, find_by tạo ra một truy vấn được tối ưu hóa với LIMIT 1, trong khi where có thể tải nhiều dữ liệu hơn trước khi chọn phần tử đầu tiên.

### #157. Làm thế nào để truyền nhiều điều kiện cho phương thức where trong ActiveRecord?
**Mức độ:** `Mid-level`

Phương thức where chấp nhận một hash với nhiều khóa để chỉ định nhiều điều kiện sẽ được kết hợp bằng AND. Ví dụ, User.where(status: 'active', role: 'admin') tạo ra WHERE status = 'active' AND role = 'admin'. Đối với điều kiện OR, hãy dùng or hoặc truy vấn SQL thô.

### #158. Vấn đề N+1 trong ActiveRecord là gì?
**Mức độ:** `Mid-level`

Vấn đề N+1 xảy ra khi một truy vấn ban đầu lấy N bản ghi, sau đó N truy vấn bổ sung được thực thi để tải các association của từng bản ghi. Ví dụ, tải 100 bài viết rồi tải tác giả của chúng tạo ra 101 truy vấn thay vì một hoặc hai. Vấn đề này ảnh hưởng nghiêm trọng đến hiệu năng và được giải quyết bằng eager loading.

### #159. Nên dùng phương thức nào để giải quyết vấn đề N+1 bằng cách tải trước các association?
**Mức độ:** `Mid-level`

Phương thức includes tải trước các association để tránh vấn đề N+1. Ví dụ, Post.includes(:author) tải tất cả các bài viết và tất cả tác giả liên quan chỉ trong 2 truy vấn thay vì N+1. Rails tự động chọn giữa preload (các truy vấn riêng biệt) và eager_load (JOIN) tùy theo ngữ cảnh.

### #160. Sự khác biệt giữa includes, preload và eager_load trong ActiveRecord là gì?
**Mức độ:** `Mid-level`

preload thực hiện các truy vấn riêng biệt cho mỗi association, eager_load sử dụng LEFT OUTER JOIN để tải tất cả trong một truy vấn duy nhất, và includes tự động chọn giữa hai cách tùy theo ngữ cảnh. Nếu điều kiện WHERE được áp dụng trên association, includes sử dụng eager_load, ngược lại sử dụng preload.

### #161. Khi nào nên dùng joins thay vì includes trong ActiveRecord?
**Mức độ:** `Mid-level`

Sử dụng joins khi muốn lọc hoặc sắp xếp theo các cột của association mà không cần tải dữ liệu association vào bộ nhớ. Ví dụ, Post.joins(:author).where(authors: { verified: true }) lọc các post theo author đã được xác minh mà không cần preload các author. Điều này tạo ra một INNER JOIN hiệu quả hơn khi không cần dữ liệu liên quan.

### #162. Nên dùng phương thức nào để thực hiện LEFT OUTER JOIN trong ActiveRecord?
**Mức độ:** `Mid-level`

Phương thức left_outer_joins (hoặc bí danh left_joins của nó) cho phép thực hiện LEFT OUTER JOIN. Khác với joins thực hiện INNER JOIN và loại bỏ các bản ghi không có association, left_outer_joins bao gồm tất cả các bản ghi từ bảng chính ngay cả khi association là nil.

### #163. Làm thế nào để sử dụng where với điều kiện OR trong ActiveRecord?
**Mức độ:** `Mid-level`

Từ Rails 5, phương thức or cho phép kết hợp các điều kiện với OR. Ví dụ, User.where(role: 'admin').or(User.where(role: 'moderator')) tạo ra WHERE role = 'admin' OR role = 'moderator'. Cả hai relation phải tương thích về mặt cấu trúc (cùng joins, cùng model).

### #164. Transaction trong ActiveRecord là gì và tại sao nên sử dụng nó?
**Mức độ:** `Mid-level`

Một transaction đảm bảo rằng nhiều thao tác cơ sở dữ liệu được thực thi như một đơn vị nguyên tử (atomic). Nếu một thao tác thất bại, tất cả các thay đổi đều được hoàn tác (rollback). Ví dụ, trong một giao dịch chuyển tiền, cả phần ghi nợ và ghi có đều phải cùng thành công hoặc cùng thất bại để duy trì tính nhất quán của dữ liệu.

### #165. Làm thế nào để tạo một transaction trong ActiveRecord?
**Mức độ:** `Mid-level`

Sử dụng ActiveRecord::Base.transaction do ... end hoặc Model.transaction do ... end để bao bọc các thao tác trong một transaction. Nếu một exception được ném ra trong khối, transaction sẽ tự động được rollback. Cũng có thể gọi raise ActiveRecord::Rollback để rollback thủ công mà không ném ra exception.

### #166. Sự khác biệt giữa optimistic locking và pessimistic locking trong ActiveRecord là gì?
**Mức độ:** `Mid-level`

Optimistic locking sử dụng cột lock_version và ném ra StaleObjectError nếu bản ghi bị sửa đổi trong thời gian đó. Pessimistic locking sử dụng khóa của cơ sở dữ liệu (SELECT FOR UPDATE) để ngăn các transaction khác sửa đổi bản ghi. Optimistic được ưu tiên cho các xung đột hiếm gặp, pessimistic cho các xung đột thường xuyên.

### #167. Làm thế nào để bật optimistic locking trên một model ActiveRecord?
**Mức độ:** `Mid-level`

Thêm một cột lock_version kiểu integer với giá trị mặc định là 0 vào bảng. ActiveRecord tự động xử lý việc tăng giá trị cột này mỗi khi cập nhật. Nếu hai tiến trình cố gắng cập nhật cùng một bản ghi, tiến trình thứ hai sẽ nhận được exception ActiveRecord::StaleObjectError.

### #168. Làm thế nào để thực hiện pessimistic locking trên một bản ghi trong ActiveRecord?
**Mức độ:** `Mid-level`

Sử dụng phương thức lock trên một truy vấn hoặc lock! trên một bản ghi đã tồn tại. Ví dụ, User.lock.find(1) tạo ra SELECT * FROM users WHERE id = 1 FOR UPDATE, khóa hàng đó cho đến cuối transaction. Luôn sử dụng bên trong một khối transaction để tránh deadlock.

### #169. Phương thức nào được dùng để thực thi raw SQL trong ActiveRecord?
**Mức độ:** `Mid-level`

Có nhiều phương thức cho phép thực thi raw SQL: find_by_sql cho các truy vấn SELECT trả về đối tượng model, connection.execute cho các truy vấn không trả về đối tượng, và connection.select_all để lấy một ActiveRecord::Result. Luôn sử dụng placeholder để ngăn chặn SQL injection.

### #170. Làm thế nào để ngăn chặn SQL injection khi sử dụng điều kiện where với chuỗi?
**Mức độ:** `Mid-level`

Sử dụng placeholder (?) hoặc placeholder có tên (:name) với một mảng hoặc hash các giá trị. Ví dụ, User.where('email = ?', email) hoặc User.where('email = :email', email: email). Không bao giờ nội suy biến trực tiếp vào chuỗi SQL vì điều này dẫn đến các cuộc tấn công SQL injection nghiêm trọng.

### #171. Sự khác biệt giữa pluck và select trong ActiveRecord là gì?
**Mức độ:** `Mid-level`

pluck trả về một mảng các giá trị Ruby đơn giản trực tiếp từ cơ sở dữ liệu, mà không khởi tạo các đối tượng ActiveRecord. select trả về một relation ActiveRecord với các đối tượng được tải một phần. pluck hiệu quả hơn khi trích xuất các giá trị đơn giản, trong khi select cho phép xâu chuỗi các phương thức khác.

### #172. Làm thế nào để phân trang kết quả của một truy vấn ActiveRecord?
**Mức độ:** `Mid-level`

Sử dụng limit và offset để phân trang thủ công: User.limit(10).offset(20) cho trang 3 với 10 mục mỗi trang. Để có giải pháp hoàn chỉnh, nên dùng các gem như kaminari hoặc pagy. Chúng tự động xử lý các phép tính trang và cung cấp view helper cho các liên kết điều hướng.

### #173. Nên dùng phương thức nào để đếm bản ghi mà không tải chúng vào bộ nhớ?
**Mức độ:** `Mid-level`

Phương thức count thực thi một SELECT COUNT(*) trực tiếp trên cơ sở dữ liệu và trả về một số nguyên. Điều này hiệu quả hơn nhiều so với length hoặc size trên một relation chưa được tải, vốn sẽ tải tất cả bản ghi vào bộ nhớ trước khi đếm. Đối với các relation đã được tải, size sử dụng cache một cách thông minh.

### #174. Nên dùng phương thức nào để xử lý một số lượng lớn bản ghi theo lô?
**Mức độ:** `Mid-level`

Phương thức find_each tải các bản ghi theo lô (mặc định 1000) để tránh cạn kiệt bộ nhớ. Nó lý tưởng để xử lý hàng triệu bản ghi. find_in_batches tương tự nhưng trả về các mảng lô. Các phương thức này sử dụng khóa chính để phân trang và không cho phép sắp xếp tùy chỉnh.

### #175. Làm thế nào để sử dụng group và having cho các truy vấn tổng hợp trong ActiveRecord?
**Mức độ:** `Mid-level`

group cho phép nhóm kết quả theo một hoặc nhiều cột, và having lọc các nhóm (tương đương với WHERE cho các nhóm). Ví dụ, Order.group(:status).having('count(*) > 10').count trả về số lượng đơn hàng theo trạng thái, chỉ cho các trạng thái có hơn 10 đơn hàng.

### #176. Sự khác biệt giữa exists? và present? khi kiểm tra sự tồn tại của bản ghi là gì?
**Mức độ:** `Mid-level`

exists? thực thi một truy vấn SELECT 1 LIMIT 1 hiệu quả trả về true hoặc false mà không tải dữ liệu. present? tải tất cả các bản ghi rồi kiểm tra xem mảng có rỗng hay không. Đối với việc kiểm tra sự tồn tại đơn giản, exists? có hiệu năng cao hơn đáng kể, đặc biệt trên các bảng lớn.

### #177. Làm thế nào để sử dụng distinct để loại bỏ các bản trùng lặp trong một truy vấn ActiveRecord?
**Mức độ:** `Mid-level`

Phương thức distinct thêm DISTINCT vào truy vấn SQL để loại bỏ các hàng trùng lặp. Ví dụ, User.joins(:orders).distinct trả về mỗi người dùng chỉ một lần ngay cả khi họ có nhiều đơn hàng. Cũng có thể được sử dụng với select cho các cột cụ thể: User.select(:email).distinct.

### #178. Ngoại lệ nào được phát sinh khi xảy ra xung đột optimistic locking trong ActiveRecord?
**Mức độ:** `Mid-level`

Ngoại lệ ActiveRecord::StaleObjectError được phát sinh khi một bản ghi có optimistic locking đã bị tiến trình khác sửa đổi giữa lúc tải và lúc lưu. Nên bắt ngoại lệ này và triển khai logic retry hoặc hiển thị thông báo lỗi cho người dùng.

### #179. Làm thế nào để sử dụng where.not để loại trừ các bản ghi trong ActiveRecord?
**Mức độ:** `Mid-level`

Phương thức where.not cho phép thêm các điều kiện phủ định. Ví dụ, User.where.not(status: 'banned') tạo ra WHERE status != 'banned'. Đối với giá trị nil, dùng where.not(email: nil) sẽ tạo ra WHERE email IS NOT NULL. Có thể nối chuỗi với các điều kiện where khác.

### #180. Làm thế nào để buộc một truy vấn sử dụng một index cụ thể với from trong ActiveRecord?
**Mức độ:** `Mid-level`

Phương thức from cho phép chỉ định mệnh đề FROM với các index hint đặc thù của hệ quản trị cơ sở dữ liệu. Ví dụ, với MySQL: User.from('users USE INDEX (index_users_on_email)'). Tuy nhiên, cách này phụ thuộc vào hệ quản trị cơ sở dữ liệu và hiếm khi cần thiết nếu các index được cấu hình đúng. Nên tối ưu hóa các index thay vì buộc sử dụng chúng.

### #181. Làm thế nào để sử dụng transaction lồng nhau (savepoint) trong ActiveRecord?
**Mức độ:** `Mid-level`

ActiveRecord hỗ trợ transaction lồng nhau thông qua savepoint. Khi gọi transaction bên trong một transaction đang tồn tại, Rails tạo một savepoint. Nếu transaction lồng nhau thất bại, chỉ các thay đổi kể từ savepoint mới bị rollback. Dùng requires_new: true để buộc tạo một savepoint mới thay vì tham gia vào transaction cha.

### #182. Công cụ hoặc gem nào tự động phát hiện các vấn đề N+1 trong quá trình phát triển?
**Mức độ:** `Mid-level`

Gem Bullet tự động phát hiện các vấn đề N+1, eager loading không cần thiết và counter cache bị thiếu. Nó hiển thị cảnh báo trong trình duyệt và log trong quá trình phát triển. Cấu hình được khuyến nghị trong config/environments/development.rb để thông báo qua console, log và cảnh báo JavaScript.
