# 17. Macro

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#326** (`Mid-level`) — Cú pháp nào được dùng để định nghĩa một macro khai báo trong Rust?
- **#327** (`Mid-level`) — Làm thế nào để gọi một macro trong Rust?
- **#328** (`Mid-level`) — Dùng fragment specifier nào để bắt một biểu thức trong macro khai báo?
- **#329** (`Mid-level`) — Sự khác biệt chính giữa macro khai báo và macro thủ tục là gì?
- **#330** (`Mid-level`) — Vệ sinh macro (macro hygiene) trong Rust là gì?
- **#331** (`Mid-level`) — Dùng attribute nào để tự động derive một trait trên một struct?
- **#332** (`Mid-level`) — Làm thế nào để lặp lại một mẫu nhiều lần trong macro khai báo?
- **#333** (`Mid-level`) — Ba loại macro thủ tục trong Rust là gì?
- **#334** (`Mid-level`) — Dùng fragment specifier nào để bắt một định danh trong macro?
- **#335** (`Mid-level`) — Làm thế nào để export một macro để có thể dùng từ các module khác?
- **#336** (`Mid-level`) — Dùng fragment specifier nào để bắt một kiểu trong macro?
- **#337** (`Mid-level`) — Crate nào thường được dùng để parse TokenStream trong macro thủ tục?
- **#338** (`Mid-level`) — Dùng crate nào để sinh mã Rust trong macro thủ tục?
- **#339** (`Mid-level`) — Làm thế nào để định nghĩa một macro thủ tục kiểu derive?
- **#340** (`Mid-level`) — Fragment specifier nào cho phép bắt một khối mã?
- **#341** (`Mid-level`) — Làm thế nào để debug một macro khai báo để xem mã nó tạo ra?
- **#342** (`Mid-level`) — Làm thế nào để định nghĩa một attribute macro thủ tục?
- **#343** (`Mid-level`) — Dùng fragment specifier nào để bắt một token tree tùy ý?
- **#344** (`Mid-level`) — Làm thế nào để thêm helper attribute trong một derive macro?
- **#345** (`Mid-level`) — Cần cấu hình Cargo.toml nào để tạo một crate macro thủ tục?

---

## Câu hỏi & Câu trả lời nhanh

### #326. Cú pháp nào được dùng để định nghĩa một macro khai báo trong Rust?
**Mức độ:** `Mid-level`

Cú pháp macro_rules! được dùng để định nghĩa macro khai báo trong Rust. Hình thức metaprogramming này sử dụng pattern matching trên cú pháp Rust để biến đổi mã tại thời điểm biên dịch. Macro khai báo còn được gọi là "macros by example" vì chúng hoạt động bằng cách khớp các mẫu và tạo ra mã dựa trên những mẫu đó.

### #327. Làm thế nào để gọi một macro trong Rust?
**Mức độ:** `Mid-level`

Macro trong Rust được gọi với một dấu chấm than sau tên của chúng, theo sau là các đối số trong dấu ngoặc đơn, ngoặc vuông hoặc ngoặc nhọn. Quy ước này cho phép phân biệt trực quan các lệnh gọi macro với lệnh gọi hàm thông thường. Ví dụ, println!("Hello") hoặc vec![1, 2, 3] là các lệnh gọi macro.

### #328. Dùng fragment specifier nào để bắt một biểu thức trong macro khai báo?
**Mức độ:** `Mid-level`

Fragment specifier $e:expr bắt một biểu thức Rust trong macro khai báo. Các fragment specifier xác định loại cú pháp mà macro có thể chấp nhận. Các specifier phổ biến khác bao gồm ident cho định danh, ty cho kiểu, tt cho token tree, và block cho khối mã.

### #329. Sự khác biệt chính giữa macro khai báo và macro thủ tục là gì?
**Mức độ:** `Mid-level`

Macro khai báo dùng macro_rules! với pattern matching trên cú pháp, trong khi macro thủ tục là các chương trình Rust thực sự thao tác trên TokenStream. Macro thủ tục cung cấp nhiều linh hoạt hơn nhưng yêu cầu một crate riêng kiểu proc-macro. Chúng cho phép thao tác mã nguồn tinh vi hơn.

### #330. Vệ sinh macro (macro hygiene) trong Rust là gì?
**Mức độ:** `Mid-level`

Vệ sinh macro là một cơ chế ngăn macro vô tình bắt các định danh từ ngữ cảnh gọi của nó hoặc tạo ra xung đột tên. Các biến được định nghĩa trong macro không can thiệp vào các biến trong mã gọi. Điều này làm cho macro Rust an toàn và dễ dự đoán hơn so với các macro văn bản của C.

### #331. Dùng attribute nào để tự động derive một trait trên một struct?
**Mức độ:** `Mid-level`

Attribute #[derive(...)] tự động tạo các triển khai trait cho một struct hoặc enum. Đây là một dạng macro thủ tục rất phổ biến. Các trait có thể derive tiêu chuẩn bao gồm Debug, Clone, Copy, PartialEq, Eq, Hash, Default và các trait của serde như Serialize và Deserialize.

### #332. Làm thế nào để lặp lại một mẫu nhiều lần trong macro khai báo?
**Mức độ:** `Mid-level`

Cú pháp $(...),* cho phép lặp lại một mẫu không hoặc nhiều lần với dấu phẩy làm dấu phân tách. Dấu + được dùng cho một hoặc nhiều lần lặp, và ? cho không hoặc một lần lặp. Cú pháp lặp này rất cần thiết để tạo các macro variadic chấp nhận số lượng đối số thay đổi.

### #333. Ba loại macro thủ tục trong Rust là gì?
**Mức độ:** `Mid-level`

Rust cung cấp ba loại macro thủ tục: derive macro tạo các triển khai cho #[derive(...)], attribute macro tạo các attribute tùy chỉnh như #[route("/api")], và function-like macro trông giống lệnh gọi hàm nhưng thao tác trên token. Mỗi loại có trường hợp sử dụng riêng.

### #334. Dùng fragment specifier nào để bắt một định danh trong macro?
**Mức độ:** `Mid-level`

Fragment specifier $name:ident bắt một định danh Rust hợp lệ như tên biến, hàm hoặc kiểu. Đây là một trong những specifier được dùng phổ biến nhất vì nó cho phép tham số hóa tên trong mã được tạo ra. Khác với expr, ident chỉ bắt các định danh đơn giản, không bắt các biểu thức phức tạp.

### #335. Làm thế nào để export một macro để có thể dùng từ các module khác?
**Mức độ:** `Mid-level`

Attribute #[macro_export] làm cho một macro khai báo có sẵn ở cấp crate, cho phép sử dụng nó với use crate::macro_name. Không có attribute này, macro vẫn riêng tư trong module nơi nó được định nghĩa. Đối với macro thủ tục, việc export được thực hiện qua pub trong một crate kiểu proc-macro.

### #336. Dùng fragment specifier nào để bắt một kiểu trong macro?
**Mức độ:** `Mid-level`

Fragment specifier $t:ty bắt một kiểu Rust hợp lệ, dù đơn giản như i32 hay phức tạp như Vec<String>. Nó cần thiết để tạo các macro tổng quát sinh ra mã có kiểu. Các specifier kiểu khác bao gồm path cho đường dẫn module và lifetime cho chú thích vòng đời.

### #337. Crate nào thường được dùng để parse TokenStream trong macro thủ tục?
**Mức độ:** `Mid-level`

Crate syn là thư viện chuẩn trên thực tế để parse TokenStream thành các cấu trúc cú pháp Rust trong macro thủ tục. Nó cung cấp các kiểu như DeriveInput, ItemFn, v.v. biểu diễn cú pháp Rust một cách có cấu trúc. Nó thường được dùng cùng với quote để sinh mã.

### #338. Dùng crate nào để sinh mã Rust trong macro thủ tục?
**Mức độ:** `Mid-level`

Crate quote cho phép sinh mã Rust một cách tiện lợi trong macro thủ tục. Macro quote! của nó dùng cú pháp quasi-quotation, trong đó mã Rust được viết trực tiếp và các biến được nội suy bằng #. Nó trả về một TokenStream sẵn sàng để macro thủ tục trả về.

### #339. Làm thế nào để định nghĩa một macro thủ tục kiểu derive?
**Mức độ:** `Mid-level`

Một derive macro được định nghĩa với attribute #[proc_macro_derive(TraitName)] trên một hàm công khai nhận một TokenStream và trả về một TokenStream. Crate phải có proc-macro = true trong Cargo.toml. Hàm này nhận định nghĩa struct/enum và sinh ra triển khai trait.

### #340. Fragment specifier nào cho phép bắt một khối mã?
**Mức độ:** `Mid-level`

Fragment specifier $b:block bắt một khối mã Rust được giới hạn bởi dấu ngoặc nhọn. Nó hữu ích cho các macro chấp nhận thân hàm hoặc khối câu lệnh. Một block trong Rust là một chuỗi các câu lệnh, tùy chọn kết thúc bằng một biểu thức, được bao quanh bởi dấu ngoặc nhọn.

### #341. Làm thế nào để debug một macro khai báo để xem mã nó tạo ra?
**Mức độ:** `Mid-level`

Lệnh cargo expand cho phép xem mã do macro tạo ra sau khi mở rộng. Nó dùng crate cargo-expand và hiển thị mã Rust cuối cùng như khi nó được biên dịch. Đây là công cụ thiết yếu để debug các macro phức tạp và hiểu chính xác mã nào được tạo ra.

### #342. Làm thế nào để định nghĩa một attribute macro thủ tục?
**Mức độ:** `Mid-level`

Một attribute macro được định nghĩa với #[proc_macro_attribute] trên một hàm nhận hai TokenStream: cái thứ nhất cho các đối số của attribute, cái thứ hai cho item được chú thích. Nó trả về một TokenStream thay thế item gốc. Nó được dùng cho các attribute như #[route("/api")] trong các framework web.

### #343. Dùng fragment specifier nào để bắt một token tree tùy ý?
**Mức độ:** `Mid-level`

Fragment specifier $t:tt bắt một token tree đơn lẻ, có thể là một token đơn giản hoặc một nhóm token trong dấu ngoặc đơn, ngoặc vuông hoặc ngoặc nhọn. Đây là specifier linh hoạt nhất vì nó chấp nhận gần như mọi thứ. Nó hữu ích khi các specifier khác quá hạn chế hoặc để chuyển tiếp token đến các macro khác.

### #344. Làm thế nào để thêm helper attribute trong một derive macro?
**Mức độ:** `Mid-level`

Tùy chọn attributes trong #[proc_macro_derive(Trait, attributes(helper))] cho phép định nghĩa các helper attribute mà trình biên dịch sẽ không coi là lỗi. Các attribute này cho phép truyền các tùy chọn bổ sung cho các trường hoặc variant, như #[serde(rename = "...")]. Không có khai báo này, trình biên dịch sẽ từ chối các attribute không xác định đó.

### #345. Cần cấu hình Cargo.toml nào để tạo một crate macro thủ tục?
**Mức độ:** `Mid-level`

Một crate macro thủ tục phải có proc-macro = true trong phần [lib] của Cargo.toml. Cấu hình này cho trình biên dịch biết rằng crate này expose các macro thủ tục. Crate chỉ có thể chứa các macro thủ tục và các hàm helper của chúng, không phải mã thực thi thông thường. Nó được biên dịch và thực thi trong quá trình biên dịch các crate sử dụng nó.
