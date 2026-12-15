# 16. Pattern Matching

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#308** (`Mid-level`) — Cú pháp đúng cho một biểu thức match cơ bản trong Rust là gì?
- **#309** (`Mid-level`) — Nên dùng pattern nào để bắt tất cả các giá trị còn lại trong một match?
- **#310** (`Mid-level`) — if let hoạt động như thế nào so với match?
- **#311** (`Mid-level`) — Exhaustiveness là gì trong ngữ cảnh pattern matching của Rust?
- **#312** (`Mid-level`) — Làm thế nào để phân rã một tuple trong pattern match?
- **#313** (`Mid-level`) — Làm thế nào để dùng while let để duyệt qua các giá trị Option?
- **#314** (`Mid-level`) — Cú pháp để thêm điều kiện guard vào một arm của match là gì?
- **#315** (`Mid-level`) — Binding @ hoạt động như thế nào trong pattern matching?
- **#316** (`Mid-level`) — Làm thế nào để destructure một struct trong match?
- **#317** (`Mid-level`) — Làm thế nào để kết hợp nhiều pattern trong một arm của match bằng toán tử | ?
- **#318** (`Mid-level`) — Làm thế nào để match một dải giá trị (range) trong một pattern?
- **#319** (`Mid-level`) — Hành vi của một match trên một reference (&T) là gì?
- **#320** (`Mid-level`) — Làm thế nào để sử dụng ref và ref mut trong pattern để tạo reference?
- **#321** (`Mid-level`) — Làm thế nào để destructure một enum với các variant chứa dữ liệu?
- **#322** (`Mid-level`) — Sự khác biệt giữa if let và let else được giới thiệu trong Rust 1.65 là gì?
- **#323** (`Mid-level`) — Làm thế nào để bỏ qua một số phần tử trong một pattern của slice hoặc array?
- **#324** (`Mid-level`) — Trong trường hợp nào một guard có thể khiến một match trở nên non-exhaustive khi chạy?
- **#325** (`Mid-level`) — Làm thế nào để dùng @ binding với một range pattern để bắt giá trị?

---

## Câu hỏi & Câu trả lời nhanh

### #308. Cú pháp đúng cho một biểu thức match cơ bản trong Rust là gì?
**Mức độ:** `Mid-level`

Biểu thức match trong Rust dùng từ khóa match theo sau là giá trị cần phân tích, rồi đến dấu ngoặc nhọn chứa các nhánh (pattern) khác nhau ngăn cách bởi dấu phẩy. Mỗi nhánh dùng pattern theo sau là => và đoạn mã cần thực thi. Cú pháp này cho phép trình biên dịch kiểm tra rằng tất cả các trường hợp có thể đều được xử lý.

### #309. Nên dùng pattern nào để bắt tất cả các giá trị còn lại trong một match?
**Mức độ:** `Mid-level`

Pattern _ (underscore) là pattern catch-all trong Rust. Nó khớp với bất kỳ giá trị nào mà không gán nó vào một biến. Ngoài ra, dùng tên biến (như other hoặc n) sẽ bắt giá trị đó. _ được ưu tiên khi giá trị không được sử dụng vì nó thể hiện rõ ý định.

### #310. if let hoạt động như thế nào so với match?
**Mức độ:** `Mid-level`

if let là cú pháp viết tắt cho một match chỉ xử lý một pattern và bỏ qua các pattern còn lại. Thay vì viết một match đầy đủ với arm catch-all _, if let cho phép trích xuất một giá trị một cách gọn gàng khi chỉ một trường hợp cụ thể là quan trọng. Nó đặc biệt hữu ích với Option và Result.

### #311. Exhaustiveness là gì trong ngữ cảnh pattern matching của Rust?
**Mức độ:** `Mid-level`

Exhaustiveness đảm bảo rằng tất cả các trường hợp có thể xảy ra đều được các pattern trong một match bao phủ. Trình biên dịch Rust kiểm tra tĩnh rằng mọi giá trị có thể có của kiểu được match đều được xử lý bởi ít nhất một arm. Nếu một trường hợp không được bao phủ, mã sẽ không biên dịch. Điều này ngăn chặn các lỗi liên quan đến các trường hợp chưa được xử lý lúc runtime.

### #312. Làm thế nào để phân rã một tuple trong pattern match?
**Mức độ:** `Mid-level`

Để phân rã một tuple trong match, dùng cú pháp (a, b, c) trong đó mỗi phần tử tương ứng với một vị trí trong tuple. Có thể bỏ qua một số phần tử bằng _ hoặc bắt một tập con bằng ... Số phần tử trong pattern phải khớp với kích thước của tuple.

### #313. Làm thế nào để dùng while let để duyệt qua các giá trị Option?
**Mức độ:** `Mid-level`

while let cho phép thực thi một vòng lặp miễn là một pattern khớp. Cú pháp while let Some(value) = expression tiếp tục lặp miễn là biểu thức trả về Some. Ngay khi None được trả về, vòng lặp dừng lại. Nó hữu ích để tiêu thụ các iterator hoặc các kênh truyền thông.

### #314. Cú pháp để thêm điều kiện guard vào một arm của match là gì?
**Mức độ:** `Mid-level`

guard cho phép thêm các điều kiện bổ sung bằng if sau pattern. Cú pháp pattern if condition => expression trước tiên kiểm tra xem pattern có khớp không, rồi đánh giá điều kiện. Nếu điều kiện sai, match thử arm tiếp theo. guard hữu ích khi chỉ riêng pattern là không đủ.

### #315. Binding @ hoạt động như thế nào trong pattern matching?
**Mức độ:** `Mid-level`

Toán tử @ cho phép gán một giá trị vào một biến đồng thời kiểm tra một pattern trên giá trị đó. Cú pháp name @ pattern gán toàn bộ giá trị cho name nếu pattern khớp. Nó hữu ích để bắt giữ một giá trị đồng thời xác minh rằng nó thỏa mãn một số ràng buộc nhất định, như một range hoặc một sub-pattern.

### #316. Làm thế nào để destructure một struct trong match?
**Mức độ:** `Mid-level`

Để destructure một struct, sử dụng cú pháp StructName { field1, field2 } để tạo các biến có cùng tên với các field. Để đổi tên, sử dụng field: new_name. Để bỏ qua các field, sử dụng field: _ hoặc .. để bỏ qua tất cả các field còn lại. Thứ tự của các field trong pattern không quan trọng.

### #317. Làm thế nào để kết hợp nhiều pattern trong một arm của match bằng toán tử | ?
**Mức độ:** `Mid-level`

Toán tử | (pipe) cho phép kết hợp nhiều pattern thay thế trong cùng một arm. Cú pháp pattern1 | pattern2 => expression thực thi cùng một đoạn mã cho một trong hai pattern. Tất cả các pattern phải gán cùng các biến với cùng các kiểu. Nó hữu ích để gom chung mã của nhiều trường hợp tương tự.

### #318. Làm thế nào để match một dải giá trị (range) trong một pattern?
**Mức độ:** `Mid-level`

Range trong pattern sử dụng cú pháp ..= cho dải bao gồm (inclusive). Ví dụ, 1..=5 match với các giá trị từ 1 đến 5 bao gồm cả hai đầu. Range được hỗ trợ cho các kiểu số và ký tự (char). Cú pháp .. (loại trừ) không được phép trong pattern vì tính đầy đủ (exhaustiveness) sẽ trở nên mơ hồ.

### #319. Hành vi của một match trên một reference (&T) là gì?
**Mức độ:** `Mid-level`

Khi match một reference, Rust thực hiện match ergonomics tự động. Có thể match trực tiếp các pattern mà không cần dereference tường minh. Ngoài ra, việc dùng &pattern hoặc ref trong pattern cho phép kiểm soát xem nên match reference hay match giá trị. Điều này tránh việc move giá trị được trỏ tới.

### #320. Làm thế nào để sử dụng ref và ref mut trong pattern để tạo reference?
**Mức độ:** `Mid-level`

Từ khóa ref trong một pattern tạo ra một reference tới giá trị được bắt thay vì move hoặc sao chép nó. ref mut tạo ra một reference có thể thay đổi (mutable). Cú pháp ref name bắt một reference bất biến (immutable), ref mut name một reference có thể thay đổi. Nó hữu ích để tránh lấy ownership trong quá trình pattern matching.

### #321. Làm thế nào để destructure một enum với các variant chứa dữ liệu?
**Mức độ:** `Mid-level`

Để destructure một enum, hãy chỉ định tên variant theo sau là dữ liệu của nó trong dấu ngoặc tròn đối với tuple variant hoặc dấu ngoặc nhọn đối với struct variant. Ví dụ, Message::Move { x, y } destructure một struct variant và Message::Write(text) một tuple variant. Mỗi variant có thể có cấu trúc khác nhau.

### #322. Sự khác biệt giữa if let và let else được giới thiệu trong Rust 1.65 là gì?
**Mức độ:** `Mid-level`

let else cho phép destructure và gán một giá trị, với một khối else bắt buộc phải diverge (return, break, panic, v.v.) nếu pattern không khớp. Khác với if let vốn tùy chọn, let else buộc phải xử lý trường hợp thất bại và đảm bảo biến luôn được gán sau biểu thức.

### #323. Làm thế nào để bỏ qua một số phần tử trong một pattern của slice hoặc array?
**Mức độ:** `Mid-level`

Trong các pattern của slice, dùng .. để bỏ qua một số lượng phần tử thay đổi. Cú pháp [first, .., last] bắt phần tử đầu và cuối trong khi bỏ qua phần giữa. Có thể kết hợp [first, second, ..] hoặc [.., second_last, last]. Dấu .. chỉ có thể xuất hiện một lần trong pattern.

### #324. Trong trường hợp nào một guard có thể khiến một match trở nên non-exhaustive khi chạy?
**Mức độ:** `Mid-level`

Các guard không được tính đến trong việc kiểm tra exhaustiveness lúc biên dịch. Một match có guard vẫn có thể biên dịch ngay cả khi các điều kiện guard không bao phủ tất cả các trường hợp. Khi chạy, nếu không có arm nào khớp (pattern + guard), chương trình sẽ panic. Nên thêm một arm _ catch-all ở cuối.

### #325. Làm thế nào để dùng @ binding với một range pattern để bắt giá trị?
**Mức độ:** `Mid-level`

Cú pháp name @ pattern cho phép bắt giá trị đồng thời kiểm tra rằng nó thuộc về một range. Ví dụ, id @ 1..=5 ràng buộc giá trị vào id nếu nó nằm trong khoảng từ 1 đến 5 (bao gồm cả hai đầu). Nếu không có @, range kiểm tra giá trị nhưng không cho phép sử dụng nó trong thân của arm. Điều này hữu ích để vừa lọc vừa sử dụng cùng lúc.
