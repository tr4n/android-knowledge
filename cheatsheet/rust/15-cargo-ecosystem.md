# 15. Cargo & Ecosystem

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#290** (`Mid-level`) — Lệnh Cargo nào biên dịch một dự án mà không tạo ra tệp thực thi cuối cùng?
- **#291** (`Mid-level`) — Làm thế nào để chỉ định một dependency với phiên bản tối thiểu là 1.2.0 nhưng nhỏ hơn 2.0.0 trong Cargo.toml?
- **#292** (`Mid-level`) — Vai trò của tệp Cargo.lock trong một dự án Rust là gì?
- **#293** (`Mid-level`) — Làm thế nào để định nghĩa một feature tùy chọn trong Cargo.toml?
- **#294** (`Mid-level`) — Tệp build.rs ở thư mục gốc của một dự án Cargo dùng để làm gì?
- **#295** (`Mid-level`) — Làm thế nào để bật một feature cụ thể khi thêm một phụ thuộc trong Cargo.toml?
- **#296** (`Mid-level`) — Cấu trúc của một workspace Cargo là gì?
- **#297** (`Mid-level`) — Làm thế nào để xuất bản một crate lên crates.io?
- **#298** (`Mid-level`) — Lệnh nào tạo tài liệu HTML cho một dự án Rust?
- **#299** (`Mid-level`) — Làm thế nào để chỉ định một dependency từ một repository Git trong Cargo.toml?
- **#300** (`Mid-level`) — Sự khác biệt giữa cargo build và cargo build --release là gì?
- **#301** (`Mid-level`) — Làm thế nào để cập nhật các dependency của một dự án lên phiên bản tương thích mới nhất?
- **#302** (`Mid-level`) — Làm thế nào để định nghĩa một dependency chỉ dùng cho việc kiểm thử?
- **#303** (`Mid-level`) — Làm thế nào để tham chiếu đến một crate cục bộ trong một workspace?
- **#304** (`Mid-level`) — Lệnh cargo yank được dùng để làm gì?
- **#305** (`Mid-level`) — Làm thế nào để cấu hình một alias lệnh Cargo tùy chỉnh?
- **#306** (`Mid-level`) — build script build.rs truyền thông tin đến Cargo bằng cách nào?
- **#307** (`Mid-level`) — Phần nào của Cargo.toml cho phép tùy chỉnh các mức tối ưu hóa?

---

## Câu hỏi & Câu trả lời nhanh

### #290. Lệnh Cargo nào biên dịch một dự án mà không tạo ra tệp thực thi cuối cùng?
**Mức độ:** `Mid-level`

Lệnh cargo check biên dịch mã để kiểm tra lỗi mà không tạo ra tệp nhị phân cuối cùng. Lệnh này nhanh hơn nhiều so với cargo build vì nó bỏ qua bước sinh mã máy. Nó lý tưởng trong quá trình phát triển để nhanh chóng xác nhận rằng mã biên dịch đúng.

### #291. Làm thế nào để chỉ định một dependency với phiên bản tối thiểu là 1.2.0 nhưng nhỏ hơn 2.0.0 trong Cargo.toml?
**Mức độ:** `Mid-level`

Cú pháp serde = "1.2" sử dụng phiên bản hóa ngữ nghĩa mặc định của Cargo. Nó có nghĩa là Cargo sẽ chấp nhận bất kỳ phiên bản nào tương thích với 1.2.0, tức là >= 1.2.0 và < 2.0.0. Ký hiệu này tương đương với serde = "^1.2" và là cách viết theo phong cách chuẩn để chỉ định dependency trong Rust.

### #292. Vai trò của tệp Cargo.lock trong một dự án Rust là gì?
**Mức độ:** `Mid-level`

Tệp Cargo.lock ghi lại các phiên bản chính xác của tất cả các dependency được sử dụng trong lần biên dịch thành công gần nhất. Điều này đảm bảo các bản build có thể tái tạo bằng cách sử dụng chính xác cùng một phiên bản trên các máy khác nhau. Đối với thư viện, tệp này thường được bỏ qua trong git, nhưng đối với tệp nhị phân và ứng dụng thì nên được đưa vào quản lý phiên bản.

### #293. Làm thế nào để định nghĩa một feature tùy chọn trong Cargo.toml?
**Mức độ:** `Mid-level`

Các feature được định nghĩa trong phần [features] của Cargo.toml. Mỗi feature có thể bật các feature khác hoặc các phụ thuộc tùy chọn. Cú pháp my_feature = ["dep:optional_crate"] bật một phụ thuộc được đánh dấu là optional = true. Feature default liệt kê các feature được bật theo mặc định.

### #294. Tệp build.rs ở thư mục gốc của một dự án Cargo dùng để làm gì?
**Mức độ:** `Mid-level`

Tệp build.rs là một build script được thực thi trước khi biên dịch crate. Nó cho phép tạo mã, biên dịch các thư viện C, cấu hình các liên kết native, hoặc định nghĩa các biến môi trường cho quá trình biên dịch. Các chỉ thị được truyền tới Cargo thông qua các dòng cargo:: được in ra stdout.

### #295. Làm thế nào để bật một feature cụ thể khi thêm một phụ thuộc trong Cargo.toml?
**Mức độ:** `Mid-level`

Để bật các feature cụ thể của một phụ thuộc, hãy dùng cú pháp mở rộng với features = ["feature1", "feature2"]. Theo mặc định, Cargo bật các feature được liệt kê trong default của phụ thuộc. Tùy chọn default-features = false cho phép tắt các feature mặc định này.

### #296. Cấu trúc của một workspace Cargo là gì?
**Mức độ:** `Mid-level`

Một workspace Cargo được định nghĩa bởi một Cargo.toml gốc chứa phần [workspace] với danh sách các thành viên. Tất cả các crate trong workspace dùng chung một thư mục target và Cargo.lock, giúp tối ưu thời gian biên dịch và đảm bảo tính nhất quán của các phiên bản phụ thuộc chung.

### #297. Làm thế nào để xuất bản một crate lên crates.io?
**Mức độ:** `Mid-level`

Để xuất bản lên crates.io, trước tiên hãy đăng nhập bằng cargo login và một token API từ crates.io. Sau đó, cargo publish biên dịch, xác minh và tải lên crate. Cargo.toml phải chứa các trường bắt buộc: name, version, license (hoặc license-file) và description. Sau khi đã xuất bản, một crate không thể bị xóa, chỉ có thể yank.

### #298. Lệnh nào tạo tài liệu HTML cho một dự án Rust?
**Mức độ:** `Mid-level`

Lệnh cargo doc tạo tài liệu HTML từ các chú thích tài liệu (///, //! và các khối /** */) trong thư mục target/doc. Tùy chọn --open tự động mở tài liệu trong trình duyệt. Tài liệu cũng bao gồm tài liệu của các dependency.

### #299. Làm thế nào để chỉ định một dependency từ một repository Git trong Cargo.toml?
**Mức độ:** `Mid-level`

Để sử dụng một dependency trực tiếp từ Git, hãy chỉ định trường git với URL của repository. Bạn có thể chỉ định một branch bằng branch, một tag bằng tag, hoặc một commit cụ thể bằng rev. Điều này hữu ích để sử dụng các phiên bản chưa được xuất bản trên crates.io hoặc các fork tùy chỉnh.

### #300. Sự khác biệt giữa cargo build và cargo build --release là gì?
**Mức độ:** `Mid-level`

Theo mặc định, cargo build biên dịch ở chế độ debug với các tối ưu hóa bị vô hiệu hóa và thông tin gỡ lỗi được bao gồm. Cờ --release kích hoạt profile release với tối ưu hóa tối đa (opt-level = 3), tạo ra các tệp nhị phân nhanh hơn nhưng biên dịch chậm hơn. Các profile có thể được cấu hình trong Cargo.toml thông qua [profile.dev] và [profile.release].

### #301. Làm thế nào để cập nhật các dependency của một dự án lên phiên bản tương thích mới nhất?
**Mức độ:** `Mid-level`

Lệnh cargo update cập nhật tệp Cargo.lock với các phiên bản dependency mới nhất tuân thủ các ràng buộc phiên bản được định nghĩa trong Cargo.toml. Nó không sửa đổi chính Cargo.toml. Để cập nhật một dependency cụ thể, dùng cargo update -p crate_name.

### #302. Làm thế nào để định nghĩa một dependency chỉ dùng cho việc kiểm thử?
**Mức độ:** `Mid-level`

Các dependency dùng cho kiểm thử được định nghĩa trong phần [dev-dependencies] của Cargo.toml. Những dependency này chỉ được biên dịch cho test, benchmark và ví dụ, không phải cho mã sản phẩm. Điều này giúp giảm kích thước binary cuối cùng và thời gian biên dịch trong môi trường sản phẩm.

### #303. Làm thế nào để tham chiếu đến một crate cục bộ trong một workspace?
**Mức độ:** `Mid-level`

Trong một workspace, bạn tham chiếu đến thành viên khác bằng cách dùng khóa path trong dependency. Cargo tự động giải quyết các dependency cục bộ và biên dịch chúng với cùng một profile. Khóa workspace = true cho phép kế thừa phiên bản được định nghĩa trong Cargo.toml gốc thông qua [workspace.dependencies].

### #304. Lệnh cargo yank được dùng để làm gì?
**Mức độ:** `Mid-level`

Lệnh cargo yank đánh dấu một phiên bản đã xuất bản là không được khuyến nghị trên crates.io. Các dự án hiện có với phiên bản này trong Cargo.lock của chúng vẫn có thể sử dụng nó, nhưng các dự án mới không thể chọn nó nữa. Điều này hữu ích để rút lại một phiên bản có lỗi nghiêm trọng mà không làm hỏng các build hiện có.

### #305. Làm thế nào để cấu hình một alias lệnh Cargo tùy chỉnh?
**Mức độ:** `Mid-level`

Các alias của Cargo được cấu hình trong tệp .cargo/config.toml (hoặc config) ở phần [alias]. Ví dụ, t = "test" cho phép sử dụng cargo t thay vì cargo test. Các alias có thể bao gồm các đối số mặc định và thậm chí nối nhiều lệnh lại với nhau.

### #306. build script build.rs truyền thông tin đến Cargo bằng cách nào?
**Mức độ:** `Mid-level`

Build script giao tiếp với Cargo bằng cách in các dòng đặc biệt ra stdout với tiền tố cargo::. Ví dụ, cargo::rustc-link-lib=ssl để liên kết một thư viện, cargo::rerun-if-changed=path để vô hiệu hóa cache, hoặc cargo::rustc-env=VAR=value để định nghĩa các biến môi trường mà mã có thể truy cập.

### #307. Phần nào của Cargo.toml cho phép tùy chỉnh các mức tối ưu hóa?
**Mức độ:** `Mid-level`

Các phần [profile.dev] và [profile.release] cho phép cấu hình các tùy chọn biên dịch cho mỗi profile. Tại đó, bạn có thể định nghĩa opt-level (0-3 hoặc 's' cho size), debug (true/false), lto (Link-Time Optimization), panic ('abort' hoặc 'unwind') và các tùy chọn khác. Các profile tùy chỉnh có thể được tạo bằng [profile.custom].
