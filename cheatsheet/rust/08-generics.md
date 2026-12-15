# 08. Generics

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#146** (`Mid-level`) — Cú pháp đúng để khai báo một hàm generic trong Rust là gì?
- **#147** (`Mid-level`) — Làm thế nào để khai báo một struct generic với một trường kiểu T?
- **#148** (`Mid-level`) — Monomorphization trong Rust là gì?
- **#149** (`Mid-level`) — Làm thế nào để thêm một trait bound vào tham số generic T?
- **#150** (`Mid-level`) — Sự khác biệt giữa cú pháp impl<T> Struct<T> và impl Struct<i32> là gì?
- **#151** (`Mid-level`) — Làm thế nào để sử dụng where clause để chỉ định các trait bound phức tạp?
- **#152** (`Mid-level`) — Làm thế nào để khai báo một enum generic với nhiều variant sử dụng các kiểu khác nhau?
- **#153** (`Mid-level`) — Làm thế nào để kết hợp nhiều trait bound trên cùng một type parameter bằng cú pháp inline?
- **#154** (`Mid-level`) — Ưu điểm chính của monomorphization so với dynamic dispatch là gì?
- **#155** (`Mid-level`) — Làm thế nào để chỉ định rằng một kiểu generic phải có một lifetime cụ thể?
- **#156** (`Mid-level`) — Tại sao trình biên dịch Rust từ chối gọi một phương thức trên kiểu generic mà không có trait bound?
- **#157** (`Mid-level`) — Làm thế nào để triển khai một trait cho tất cả các kiểu triển khai một trait khác (blanket implementation)?
- **#158** (`Mid-level`) — Cú pháp để trả về một kiểu generic từ một hàm là gì?
- **#159** (`Mid-level`) — Cú pháp turbofish là gì và khi nào sử dụng nó?
- **#160** (`Mid-level`) — Làm thế nào để chỉ định một trait bound với một associated type trong một where clause?
- **#161** (`Mid-level`) — Nhược điểm chính của monomorphization đối với kích thước binary là gì?
- **#162** (`Mid-level`) — Làm thế nào để khai báo một hàm generic chấp nhận một kiểu triển khai nhiều trait với associated type?
- **#163** (`Mid-level`) — Khi nào nên dùng where clause thay vì trait bounds inline?
- **#164** (`Mid-level`) — Làm thế nào để sử dụng trait bound Sized và khi nào dùng ?Sized?
- **#165** (`Mid-level`) — Làm thế nào để tránh trùng lặp mã khi triển khai các phương thức cho nhiều kiểu generic tương tự?

---

## Câu hỏi & Câu trả lời nhanh

### #146. Cú pháp đúng để khai báo một hàm generic trong Rust là gì?
**Mức độ:** `Mid-level`

Trong Rust, các type parameter generic được khai báo bằng angle brackets sau tên hàm. Cú pháp fn name<T>(param: T) cho biết T là một type parameter sẽ được xác định khi sử dụng. Sau đó compiler tạo ra mã chuyên biệt cho từng kiểu cụ thể được dùng khi gọi hàm.

### #147. Làm thế nào để khai báo một struct generic với một trường kiểu T?
**Mức độ:** `Mid-level`

Một struct generic được khai báo với type parameter trong angle brackets sau tên struct. Cú pháp struct Name<T> { field: T } cho phép tạo một cấu trúc có thể tái sử dụng với các kiểu khác nhau. Kiểu T sau đó có thể được dùng trong các trường và phương thức liên kết với struct này.

### #148. Monomorphization trong Rust là gì?
**Mức độ:** `Mid-level`

Monomorphization là quá trình mà compiler Rust tạo ra mã máy chuyên biệt cho từng kiểu cụ thể được dùng với một generic. Ví dụ, nếu một hàm generic được gọi với i32 và String, compiler tạo ra hai phiên bản riêng biệt của hàm đó. Điều này đảm bảo hiệu năng tối ưu mà không có overhead lúc chạy.

### #149. Làm thế nào để thêm một trait bound vào tham số generic T?
**Mức độ:** `Mid-level`

Trait bound ràng buộc một kiểu generic phải triển khai một số trait nhất định. Cú pháp T: Display chỉ ra rằng T phải triển khai trait Display. Điều này cho phép sử dụng các phương thức của trait trên kiểu generic, đồng thời đảm bảo với compiler rằng các phương thức đó sẽ khả dụng.

### #150. Sự khác biệt giữa cú pháp impl<T> Struct<T> và impl Struct<i32> là gì?
**Mức độ:** `Mid-level`

Cú pháp impl<T> Struct<T> định nghĩa các phương thức generic khả dụng cho mọi kiểu T. Ngược lại, impl Struct<i32> định nghĩa các phương thức chỉ dành riêng cho Struct<i32>. Sự phân biệt này cho phép có những hành vi khác nhau tùy theo kiểu cụ thể được sử dụng, đồng thời vẫn chia sẻ một nền tảng chung.

### #151. Làm thế nào để sử dụng where clause để chỉ định các trait bound phức tạp?
**Mức độ:** `Mid-level`

where clause cho phép khai báo trait bound theo cách dễ đọc hơn, đặc biệt khi chúng nhiều hoặc phức tạp. Nó được đặt sau các tham số hàm và trước phần thân. Cú pháp này đặc biệt hữu ích khi nhiều kiểu generic mỗi kiểu có nhiều ràng buộc hoặc khi các bound dài.

### #152. Làm thế nào để khai báo một enum generic với nhiều variant sử dụng các kiểu khác nhau?
**Mức độ:** `Mid-level`

Một enum generic có thể dùng nhiều type parameter cho các variant khác nhau của nó. Ví dụ, Result<T, E> dùng T cho trường hợp thành công và E cho lỗi. Mỗi variant có thể dùng không, một hoặc nhiều type parameter được khai báo ở cấp enum, mang lại sự linh hoạt lớn trong việc mô hình hóa dữ liệu.

### #153. Làm thế nào để kết hợp nhiều trait bound trên cùng một type parameter bằng cú pháp inline?
**Mức độ:** `Mid-level`

Để yêu cầu một kiểu triển khai nhiều trait, người ta dùng ký hiệu + để kết hợp chúng. Cú pháp T: Clone + Debug + Display cho biết T phải triển khai cả ba trait. Cách tiếp cận này đảm bảo rằng mọi method cần thiết sẽ có sẵn trên kiểu generic.

### #154. Ưu điểm chính của monomorphization so với dynamic dispatch là gì?
**Mức độ:** `Mid-level`

monomorphization cho phép thực thi không có overhead vì code được chuyên biệt hóa tại thời điểm biên dịch cho từng kiểu cụ thể. Nhờ đó, compiler có thể thực hiện các tối ưu như inlining. Ngược lại, dynamic dispatch với dyn Trait đòi hỏi sự gián tiếp qua một vtable tại runtime, điều này gây tốn kém về hiệu năng.

### #155. Làm thế nào để chỉ định rằng một kiểu generic phải có một lifetime cụ thể?
**Mức độ:** `Mid-level`

Lifetime bound ràng buộc một kiểu generic phải sống ít nhất bằng một lifetime cho trước. Cú pháp T: 'a cho biết rằng tất cả các tham chiếu trong T phải sống ít nhất bằng 'a. Điều này rất cần thiết để đảm bảo tính hợp lệ của các tham chiếu trong các cấu trúc generic.

### #156. Tại sao trình biên dịch Rust từ chối gọi một phương thức trên kiểu generic mà không có trait bound?
**Mức độ:** `Mid-level`

Nếu không có trait bound, trình biên dịch không thể đảm bảo rằng kiểu T có phương thức được gọi. Thật vậy, T có thể là bất kỳ kiểu nào, kể cả kiểu không triển khai phương thức này. Trait bound phục vụ chính xác để đảm bảo với trình biên dịch rằng một số phương thức sẽ khả dụng, do đó cho phép kiểm tra tại thời điểm biên dịch.

### #157. Làm thế nào để triển khai một trait cho tất cả các kiểu triển khai một trait khác (blanket implementation)?
**Mức độ:** `Mid-level`

Một blanket implementation cho phép triển khai một trait cho tất cả các kiểu thỏa mãn một ràng buộc. Cú pháp impl<T: TraitA> TraitB for T triển khai TraitB cho bất kỳ kiểu nào triển khai TraitA. Đây là cách thư viện chuẩn triển khai ToString cho bất kỳ kiểu nào triển khai Display.

### #158. Cú pháp để trả về một kiểu generic từ một hàm là gì?
**Mức độ:** `Mid-level`

Một hàm có thể trả về kiểu generic bằng cách sử dụng type parameter trong kiểu trả về. Cú pháp fn create<T: Default>() -> T cho phép trả về bất kỳ kiểu nào triển khai Default. Bên gọi chỉ định kiểu mong đợi thông qua suy luận kiểu hoặc với cú pháp turbofish.

### #159. Cú pháp turbofish là gì và khi nào sử dụng nó?
**Mức độ:** `Mid-level`

Cú pháp turbofish ::<Type> cho phép chỉ định rõ ràng các type parameter khi gọi một hàm hoặc phương thức. Nó hữu ích khi trình biên dịch không thể suy luận kiểu một cách tự động, ví dụ với collect() hoặc parse(). Tên gọi này xuất phát từ sự giống với một con cá: ::<>.

### #160. Làm thế nào để chỉ định một trait bound với một associated type trong một where clause?
**Mức độ:** `Mid-level`

Để ràng buộc một associated type của một trait, sử dụng cú pháp T::AssociatedType = ConcreteType hoặc T: Trait<AssociatedType = ConcreteType>. Điều này cho phép chỉ định rằng associated type phải là một kiểu cụ thể, mang lại sự kiểm soát chính xác đối với các mối quan hệ giữa các kiểu generic.

### #161. Nhược điểm chính của monomorphization đối với kích thước binary là gì?
**Mức độ:** `Mid-level`

Monomorphization tạo ra một bản sao của mã cho mỗi tổ hợp kiểu cụ thể được sử dụng. Nếu một hàm generic được gọi với 10 kiểu khác nhau, sẽ có 10 phiên bản của hàm đó trong binary. Điều này có thể làm tăng đáng kể kích thước binary, một hiện tượng được gọi là code bloat.

### #162. Làm thế nào để khai báo một hàm generic chấp nhận một kiểu triển khai nhiều trait với associated type?
**Mức độ:** `Mid-level`

where clause vượt trội cho các ràng buộc phức tạp liên quan đến nhiều trait và associated type. Bạn có thể kết hợp T: TraitA + TraitB với các ràng buộc trên associated type như T::Item: Clone. Cách tiếp cận này giữ được khả năng đọc trong khi diễn đạt các quan hệ kiểu phức tạp.

### #163. Khi nào nên dùng where clause thay vì trait bounds inline?
**Mức độ:** `Mid-level`

where clause được ưu tiên khi các ràng buộc trở nên dài hoặc phức tạp, đặc biệt với nhiều type parameter mà mỗi cái có nhiều bound, hoặc với các ràng buộc trên associated type. Nó cải thiện khả năng đọc bằng cách tách signature của hàm khỏi các ràng buộc kiểu của nó.

### #164. Làm thế nào để sử dụng trait bound Sized và khi nào dùng ?Sized?
**Mức độ:** `Mid-level`

Theo mặc định, tất cả generic type parameter đều có một Sized bound ngầm định, nghĩa là kích thước của chúng được biết tại thời điểm biên dịch. Bound ?Sized nới lỏng ràng buộc này và cho phép chấp nhận các kiểu có kích thước động như str hoặc dyn Trait. Điều này là thiết yếu khi viết các hàm nhận tham chiếu đến các kiểu DST.

### #165. Làm thế nào để tránh trùng lặp mã khi triển khai các phương thức cho nhiều kiểu generic tương tự?
**Mức độ:** `Mid-level`

Blanket implementation cho phép triển khai một trait cho tất cả các kiểu thỏa mãn những ràng buộc nhất định. Bằng cách định nghĩa impl<T: TraitA> TraitB for T, bạn tránh lặp lại việc triển khai cho từng kiểu. Kỹ thuật này được dùng rộng rãi trong standard library và cho phép viết mã DRY trong khi vẫn type-safe.
