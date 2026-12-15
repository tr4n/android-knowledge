# 14. Testing

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#272** (`Mid-level`) — Thuộc tính nào đánh dấu một hàm là unit test trong Rust?
- **#273** (`Mid-level`) — Lệnh Cargo nào chạy tất cả các test trong một dự án Rust?
- **#274** (`Mid-level`) — Nên dùng macro nào để kiểm tra hai giá trị bằng nhau trong một test?
- **#275** (`Mid-level`) — Các integration test nên được đặt ở đâu trong một dự án Rust?
- **#276** (`Mid-level`) — Nên dùng thuộc tính nào để kiểm tra rằng một hàm gây ra panic?
- **#277** (`Mid-level`) — Làm thế nào để tổ chức unit test trong cùng tệp với mã nguồn?
- **#278** (`Mid-level`) — Doc test trong Rust là gì và viết nó như thế nào?
- **#279** (`Mid-level`) — Làm thế nào để chạy một test cụ thể theo tên với Cargo?
- **#280** (`Mid-level`) — Sự khác biệt giữa assert_eq! và assert_ne! là gì?
- **#281** (`Mid-level`) — Làm thế nào để tạm thời bỏ qua một test mà không xóa nó?
- **#282** (`Mid-level`) — Làm thế nào một test có thể trả về Result thay vì chỉ panic?
- **#283** (`Mid-level`) — Làm thế nào để chia sẻ mã tiện ích giữa nhiều tệp integration test?
- **#284** (`Mid-level`) — Mục đích của thuộc tính #[should_panic(expected = "message")] là gì?
- **#285** (`Mid-level`) — Làm thế nào để chạy test song song hoặc tuần tự với Cargo?
- **#286** (`Mid-level`) — Làm thế nào để viết benchmark trong Rust stable với crate criterion?
- **#287** (`Mid-level`) — Tại sao unit test có thể truy cập các hàm private của module cha?
- **#288** (`Mid-level`) — Làm thế nào để ẩn mã trong doc test mà vẫn chạy nó?
- **#289** (`Mid-level`) — Làm thế nào để kiểm thử mã bất đồng bộ với tokio?

---

## Câu hỏi & Câu trả lời nhanh

### #272. Thuộc tính nào đánh dấu một hàm là unit test trong Rust?
**Mức độ:** `Mid-level`

Thuộc tính #[test] cho trình biên dịch Rust biết rằng hàm được chú thích là một unit test. Khi chạy cargo test, tất cả các hàm được đánh dấu bằng thuộc tính này sẽ được tự động phát hiện và thực thi. Các test chỉ được biên dịch với profile test và không được đưa vào binary production.

### #273. Lệnh Cargo nào chạy tất cả các test trong một dự án Rust?
**Mức độ:** `Mid-level`

Lệnh cargo test biên dịch dự án với các test được bật và chạy tất cả unit test, integration test và documentation test. Nó tự động phát hiện các hàm được đánh dấu #[test], các test trong thư mục tests/ và các ví dụ mã trong tài liệu. Các tùy chọn cho phép lọc test theo tên hoặc module.

### #274. Nên dùng macro nào để kiểm tra hai giá trị bằng nhau trong một test?
**Mức độ:** `Mid-level`

Macro assert_eq! so sánh hai giá trị và làm test thất bại nếu chúng không bằng nhau. Nhờ trait Debug, nó tự động hiển thị các giá trị được so sánh khi thất bại, giúp việc debug dễ dàng hơn. Khác với assert!, nó cung cấp thông báo lỗi nhiều thông tin hơn cho thấy giá trị mong đợi và giá trị thực tế.

### #275. Các integration test nên được đặt ở đâu trong một dự án Rust?
**Mức độ:** `Mid-level`

Các integration test nên được đặt trong thư mục tests/ ở gốc dự án, cùng cấp với src/. Mỗi tệp trong thư mục này được biên dịch thành một crate riêng biệt và chỉ có thể truy cập API công khai của thư viện. Sự tách biệt này cho phép kiểm thử mã như một người dùng bên ngoài.

### #276. Nên dùng thuộc tính nào để kiểm tra rằng một hàm gây ra panic?
**Mức độ:** `Mid-level`

Thuộc tính #[should_panic] được thêm sau #[test] để chỉ ra rằng một test phải gây panic mới được coi là thành công. Có thể chỉ định thông báo mong đợi bằng expected để xác minh rằng panic đúng được kích hoạt. Nếu hàm không panic hoặc panic với thông báo khác, test sẽ thất bại.

### #277. Làm thế nào để tổ chức unit test trong cùng tệp với mã nguồn?
**Mức độ:** `Mid-level`

Quy ước của Rust là tạo một module tests được chú thích bằng #[cfg(test)] ở cuối tệp nguồn. Module này chỉ được biên dịch khi chạy cargo test nhờ biên dịch có điều kiện. Việc import use super::* cho phép truy cập tất cả các phần tử của module cha, bao gồm cả các hàm private.

### #278. Doc test trong Rust là gì và viết nó như thế nào?
**Mức độ:** `Mid-level`

Doc test là các ví dụ mã được đặt trong các bình luận tài liệu (///) giữa các khối triple backtick. Cargo test trích xuất và chạy chúng tự động để xác minh rằng các ví dụ tài liệu vẫn còn hợp lệ. Điều này đảm bảo sự đồng bộ giữa tài liệu và mã, tránh các ví dụ lỗi thời.

### #279. Làm thế nào để chạy một test cụ thể theo tên với Cargo?
**Mức độ:** `Mid-level`

Lệnh cargo test theo sau bởi một bộ lọc tên chỉ chạy các test có tên chứa bộ lọc đó. Ví dụ, cargo test my_function chạy tất cả các test có chứa my_function trong tên. Đối với một test chính xác, bạn có thể dùng đường dẫn module đầy đủ như cargo test module::tests::test_name.

### #280. Sự khác biệt giữa assert_eq! và assert_ne! là gì?
**Mức độ:** `Mid-level`

assert_eq! xác minh rằng hai giá trị bằng nhau và làm test thất bại nếu chúng khác nhau. Ngược lại, assert_ne! xác minh rằng hai giá trị khác nhau và làm test thất bại nếu chúng bằng nhau. Cả hai macro đều yêu cầu các kiểu triển khai PartialEq để so sánh và Debug để hiển thị khi thất bại.

### #281. Làm thế nào để tạm thời bỏ qua một test mà không xóa nó?
**Mức độ:** `Mid-level`

Thuộc tính #[ignore] đặt sau #[test] đánh dấu một test là bị bỏ qua. Các test này hiển thị là ignored trong kết quả nhưng không được thực thi theo mặc định. Để chạy các test bị bỏ qua, dùng cargo test -- --ignored. Điều này cho phép giữ lại các test chậm hoặc tạm thời bị hỏng mà không chặn bộ test.

### #282. Làm thế nào một test có thể trả về Result thay vì chỉ panic?
**Mức độ:** `Mid-level`

Một hàm test có thể trả về Result<(), E> trong đó E triển khai Debug. Test thất bại nếu hàm trả về Err, thành công nếu trả về Ok. Điều này cho phép dùng toán tử ? trong các test để truyền lỗi một cách gọn gàng, làm cho mã test dễ đọc hơn và tránh các lời gọi unwrap() tường minh.

### #283. Làm thế nào để chia sẻ mã tiện ích giữa nhiều tệp integration test?
**Mức độ:** `Mid-level`

Để chia sẻ mã giữa các integration test, hãy tạo một thư mục con tests/common/ với tệp mod.rs chứa các hàm tiện ích. Sau đó mỗi tệp test có thể import module này bằng mod common. Thư mục con không được biên dịch thành một test riêng vì chỉ các tệp ở gốc của tests/ mới được biên dịch.

### #284. Mục đích của thuộc tính #[should_panic(expected = "message")] là gì?
**Mức độ:** `Mid-level`

Đối số expected cho phép xác minh rằng panic chứa một thông báo cụ thể. Test thất bại nếu panic không xảy ra hoặc nếu thông báo panic không chứa chuỗi expected. Điều này đảm bảo panic đúng được kích hoạt chứ không phải một panic vô tình từ phần khác của mã.

### #285. Làm thế nào để chạy test song song hoặc tuần tự với Cargo?
**Mức độ:** `Mid-level`

Theo mặc định, Cargo chạy test song song trên nhiều thread. Để buộc thực thi tuần tự, dùng cargo test -- --test-threads=1. Điều này hữu ích khi các test chia sẻ tài nguyên như tệp hoặc cơ sở dữ liệu. Số lượng thread cũng có thể được tăng lên với giá trị lớn hơn 1.

### #286. Làm thế nào để viết benchmark trong Rust stable với crate criterion?
**Mức độ:** `Mid-level`

Crate criterion cho phép viết benchmark trên Rust stable. Các benchmark được đặt trong benches/ và cấu hình trong Cargo.toml với [[bench]]. Criterion cung cấp thống kê chi tiết, so sánh giữa các lần chạy và biểu đồ. Khác với benchmark gốc #[bench], criterion hoạt động trên stable mà không cần nightly.

### #287. Tại sao unit test có thể truy cập các hàm private của module cha?
**Mức độ:** `Mid-level`

Trong Rust, một submodule có thể truy cập các phần tử private của module cha. Vì module tests là một submodule của tệp nguồn (nhờ mod tests), nó kế thừa khả năng này. Với use super::*, các test truy cập tất cả các hàm của module cha, bao gồm cả các hàm private. Đây là sự khác biệt lớn so với integration test.

### #288. Làm thế nào để ẩn mã trong doc test mà vẫn chạy nó?
**Mức độ:** `Mid-level`

Các dòng bắt đầu bằng # trong một khối mã tài liệu được thực thi nhưng bị ẩn trong tài liệu được tạo. Điều này cho phép bao gồm mã thiết lập cần thiết cho việc thực thi mà không làm rối ví dụ hiển thị. Nó hữu ích cho các import, định nghĩa hàm main, hoặc mã khởi tạo cần thiết để biên dịch ví dụ.

### #289. Làm thế nào để kiểm thử mã bất đồng bộ với tokio?
**Mức độ:** `Mid-level`

Thuộc tính #[tokio::test] thay thế #[test] cho các hàm test async. Nó tự động cấu hình một runtime tokio và cho phép dùng .await trong test. Không có thuộc tính này, các hàm async không thể là test vì runtime tiêu chuẩn không thực thi các future. Có các biến thể như #[tokio::test(flavor = "multi_thread")] cho các test cần nhiều thread.
