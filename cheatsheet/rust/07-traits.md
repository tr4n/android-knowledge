# 07. Traits

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#124** (`Mid-level`) — Trait trong Rust là gì?
- **#125** (`Mid-level`) — Làm thế nào để định nghĩa một trait trong Rust?
- **#126** (`Mid-level`) — Cú pháp nào được dùng để triển khai một trait cho một kiểu?
- **#127** (`Mid-level`) — Phương thức mặc định trong một trait là gì?
- **#128** (`Mid-level`) — Trait có thể derive nào cho phép hiển thị một giá trị với formatter {:?}?
- **#129** (`Mid-level`) — Sự khác biệt giữa trait Clone và Copy là gì?
- **#130** (`Mid-level`) — Trait bound trong Rust là gì?
- **#131** (`Mid-level`) — Cú pháp nào cho phép yêu cầu nhiều trait trên một kiểu generic?
- **#132** (`Mid-level`) — Mục đích của mệnh đề where trong chữ ký của một hàm generic là gì?
- **#133** (`Mid-level`) — Orphan rule trong Rust là gì?
- **#134** (`Mid-level`) — Associated type trong một trait là gì?
- **#135** (`Mid-level`) — Ưu điểm chính của associated type so với generics trên một trait là gì?
- **#136** (`Mid-level`) — Những trait nào có thể tự động derive bằng #[derive(...)]?
- **#137** (`Mid-level`) — Cú pháp nào được dùng để trả về một kiểu triển khai một trait mà không cần nêu tên kiểu đó?
- **#138** (`Mid-level`) — Supertrait trong Rust là gì?
- **#139** (`Mid-level`) — Sự khác biệt giữa impl Trait và dyn Trait là gì?
- **#140** (`Mid-level`) — Làm thế nào để gọi một phương thức trait một cách rõ ràng khi một kiểu triển khai nhiều trait có cùng một phương thức?
- **#141** (`Mid-level`) — Marker trait Send trong Rust có nghĩa là gì?
- **#142** (`Mid-level`) — Marker trait Sync trong Rust có nghĩa là gì?
- **#143** (`Mid-level`) — Blanket implementation trong Rust là gì?
- **#144** (`Mid-level`) — Khi nào nên dùng associated type thay vì tham số generic trên một trait?
- **#145** (`Mid-level`) — Làm thế nào để vượt qua orphan rule nhằm triển khai một trait bên ngoài trên một kiểu bên ngoài?

---

## Câu hỏi & Câu trả lời nhanh

### #124. Trait trong Rust là gì?
**Mức độ:** `Mid-level`

Một trait trong Rust định nghĩa chức năng dùng chung mà các kiểu có thể triển khai. Nó tương tự như interface trong các ngôn ngữ khác nhưng có thêm các tính năng như phương thức mặc định. Trait cho phép polymorphism và định nghĩa một hợp đồng mà các kiểu phải tuân thủ.

### #125. Làm thế nào để định nghĩa một trait trong Rust?
**Mức độ:** `Mid-level`

Một trait được định nghĩa bằng từ khóa trait theo sau là tên trait và một khối chứa các chữ ký phương thức. Các phương thức có thể được khai báo không có thân (bắt buộc) hoặc có thân (mặc định). Cú pháp này định nghĩa rõ ràng hợp đồng mà các bên triển khai phải tuân thủ.

### #126. Cú pháp nào được dùng để triển khai một trait cho một kiểu?
**Mức độ:** `Mid-level`

Cú pháp impl TraitName for TypeName triển khai một trait cho một kiểu cụ thể. Khối impl chứa các triển khai cụ thể của các phương thức được định nghĩa trong trait. Sự tách biệt giữa định nghĩa trait và triển khai này mang lại tính linh hoạt cao và khả năng tái sử dụng mã.

### #127. Phương thức mặc định trong một trait là gì?
**Mức độ:** `Mid-level`

Phương thức mặc định là phương thức được định nghĩa với thân ngay trong chính trait. Các kiểu triển khai trait có thể sử dụng triển khai mặc định này hoặc ghi đè nó bằng phiên bản riêng của chúng. Điều này cho phép cung cấp chức năng chung trong khi vẫn cho phép tùy chỉnh khi cần.

### #128. Trait có thể derive nào cho phép hiển thị một giá trị với formatter {:?}?
**Mức độ:** `Mid-level`

Trait Debug cho phép hiển thị một giá trị với formatter {:?} cho mục đích gỡ lỗi. Nó có thể được derive tự động bằng #[derive(Debug)] nếu tất cả các trường của kiểu đều tự implement Debug. Trait này rất cần thiết để gỡ lỗi và kiểm tra dữ liệu trong quá trình phát triển.

### #129. Sự khác biệt giữa trait Clone và Copy là gì?
**Mức độ:** `Mid-level`

Clone cho phép tạo một bản sao tường minh thông qua phương thức clone(), trong khi Copy cho phép sao chép tự động ngầm định trong khi gán. Copy được dành cho các kiểu đơn giản mà việc sao chép theo từng bit là an toàn và không tốn kém. Một kiểu Copy tự động implement Clone, nhưng điều ngược lại thì không đúng.

### #130. Trait bound trong Rust là gì?
**Mức độ:** `Mid-level`

Trait bound là một ràng buộc xác định rằng một kiểu generic phải implement một hoặc nhiều trait. Điều này đảm bảo rằng một số phương thức nhất định khả dụng trên kiểu đó. Cú pháp sử dụng dấu hai chấm sau tham số kiểu, ví dụ T: Display, hoặc mệnh đề where cho các ràng buộc phức tạp hơn.

### #131. Cú pháp nào cho phép yêu cầu nhiều trait trên một kiểu generic?
**Mức độ:** `Mid-level`

Toán tử + kết hợp nhiều trait bound trên một kiểu generic. Ví dụ, T: Display + Clone yêu cầu T phải implement cả Display và Clone. Sự kết hợp này phổ biến để đảm bảo nhiều hành vi trên cùng một kiểu trong một hàm hoặc cấu trúc generic.

### #132. Mục đích của mệnh đề where trong chữ ký của một hàm generic là gì?
**Mức độ:** `Mid-level`

Mệnh đề where cho phép chỉ định các trait bound theo cách dễ đọc hơn, đặc biệt khi các ràng buộc nhiều hoặc phức tạp. Nó được đặt sau chữ ký hàm và trước phần thân. Cú pháp này cải thiện khả năng đọc của mã so với việc đặt tất cả các ràng buộc bên trong dấu ngoặc nhọn.

### #133. Orphan rule trong Rust là gì?
**Mức độ:** `Mid-level`

Orphan rule quy định rằng một trait chỉ có thể được triển khai cho một type nếu trait hoặc type đó được định nghĩa trong crate hiện tại. Quy tắc này ngăn chặn xung đột triển khai giữa các crate khác nhau và đảm bảo tính nhất quán của hệ thống trait trên toàn bộ hệ sinh thái Rust.

### #134. Associated type trong một trait là gì?
**Mức độ:** `Mid-level`

Associated type là một kiểu placeholder được định nghĩa trong một trait bằng từ khóa type. Khác với generics, associated type được cố định khi triển khai trait cho một type cụ thể. Điều này giúp đơn giản hóa các signature và tránh phải chỉ định type mỗi khi sử dụng trait.

### #135. Ưu điểm chính của associated type so với generics trên một trait là gì?
**Mức độ:** `Mid-level`

Associated type bảo đảm mỗi type chỉ có một triển khai trait, trong khi generics cho phép nhiều triển khai với các tham số kiểu khác nhau. Điều này giúp đơn giản hóa cách sử dụng và tránh sự mơ hồ khi gọi phương thức. Ví dụ, Iterator dùng associated type Item vì mỗi iterator chỉ tạo ra một loại phần tử duy nhất.

### #136. Những trait nào có thể tự động derive bằng #[derive(...)]?
**Mức độ:** `Mid-level`

Các trait có thể derive theo chuẩn bao gồm Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash và Default. Việc derive tự động tạo ra một triển khai dựa trên cấu trúc của type. Điều này chỉ hoạt động nếu tất cả các trường của type cũng triển khai trait tương ứng.

### #137. Cú pháp nào được dùng để trả về một kiểu triển khai một trait mà không cần nêu tên kiểu đó?
**Mức độ:** `Mid-level`

Cú pháp impl Trait ở vị trí trả về cho phép trả về một kiểu cụ thể triển khai trait mà không tiết lộ kiểu chính xác. Điều này hữu ích cho closure hoặc các iterator phức tạp. Khác với trait object động, kiểu trả về phải là duy nhất và được biết tại thời điểm biên dịch.

### #138. Supertrait trong Rust là gì?
**Mức độ:** `Mid-level`

Supertrait là một trait mà một trait khác phụ thuộc vào. Khi trait A yêu cầu B (trait A: B), bất kỳ kiểu nào triển khai A cũng phải triển khai B. Điều này cho phép xây dựng một hệ phân cấp trait nơi các chức năng được kết hợp. Ví dụ, Eq yêu cầu PartialEq làm supertrait.

### #139. Sự khác biệt giữa impl Trait và dyn Trait là gì?
**Mức độ:** `Mid-level`

impl Trait sử dụng static dispatch với monomorphization tại thời điểm biên dịch, mang lại hiệu năng tốt hơn nhưng chỉ có một kiểu cụ thể khả dĩ. dyn Trait sử dụng dynamic dispatch thông qua một vtable lúc runtime, cho phép nhiều kiểu cụ thể nhưng kèm theo chi phí hiệu năng. Lựa chọn phụ thuộc vào nhu cầu về tính linh hoạt so với hiệu năng.

### #140. Làm thế nào để gọi một phương thức trait một cách rõ ràng khi một kiểu triển khai nhiều trait có cùng một phương thức?
**Mức độ:** `Mid-level`

Cú pháp định danh đầy đủ TraitName::method(&instance) hoặc <Type as TraitName>::method(&instance) giúp loại bỏ sự nhập nhằng trong các lời gọi. Cú pháp này cần thiết khi nhiều trait định nghĩa một phương thức cùng tên và bạn muốn chọn rõ ràng phương thức nào sẽ gọi trên một kiểu nhất định.

### #141. Marker trait Send trong Rust có nghĩa là gì?
**Mức độ:** `Mid-level`

Send là một marker trait cho biết một kiểu có thể được chuyển một cách an toàn giữa các thread. Hầu hết các kiểu nguyên thủy và kiểu hợp thành tự động là Send. Các kiểu như Rc không phải là Send vì bộ đếm tham chiếu của chúng không thread-safe. Trait này được kiểm tra tại thời điểm biên dịch để đảm bảo an toàn cho thread.

### #142. Marker trait Sync trong Rust có nghĩa là gì?
**Mức độ:** `Mid-level`

Sync là một marker trait cho biết một kiểu có thể được tham chiếu một cách an toàn từ nhiều thread cùng lúc. Một kiểu T là Sync nếu &T là Send. Các kiểu có interior mutability không thread-safe như RefCell không phải là Sync. Arc và Mutex cho phép biến các kiểu thành Sync trong ngữ cảnh đồng thời.

### #143. Blanket implementation trong Rust là gì?
**Mức độ:** `Mid-level`

Blanket implementation là một triển khai trait cho tất cả các kiểu thỏa mãn những ràng buộc nhất định. Ví dụ, impl<T: Display> ToString for T triển khai ToString cho bất kỳ kiểu nào triển khai Display. Điều này cho phép mở rộng chức năng một cách tự động cho nhiều kiểu mà không cần mã lặp lại.

### #144. Khi nào nên dùng associated type thay vì tham số generic trên một trait?
**Mức độ:** `Mid-level`

Associated type được ưu tiên khi trait chỉ nên có một triển khai cho mỗi kiểu, như Iterator với kiểu Item của nó. Generic tốt hơn khi một kiểu có thể triển khai trait nhiều lần với các tham số khác nhau, như From<T> có thể chuyển đổi từ nhiều kiểu nguồn khác nhau.

### #145. Làm thế nào để vượt qua orphan rule nhằm triển khai một trait bên ngoài trên một kiểu bên ngoài?
**Mức độ:** `Mid-level`

Newtype pattern bao gồm việc tạo một struct wrapper cục bộ chứa kiểu bên ngoài. Struct cục bộ này cho phép triển khai bất kỳ trait nào vì nó được định nghĩa trong crate hiện tại. Ví dụ, tạo struct Wrapper(ExternalType) rồi triển khai trait trên Wrapper. Đây là một kỹ thuật mang tính đặc trưng trong Rust.
