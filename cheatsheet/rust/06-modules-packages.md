# 06. Modules & Packages

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#106** (`Junior`) — File nào là gốc của một library crate trong Rust?
- **#107** (`Junior`) — Từ khóa nào được dùng để khai báo một mô-đun con trong tệp Rust?
- **#108** (`Junior`) — Theo mặc định, phạm vi hiển thị của các mục (hàm, struct, v.v.) trong một mô-đun Rust là gì?
- **#109** (`Junior`) — Cú pháp nào cho phép nhập một kiểu và sử dụng nó mà không cần tiền tố đường dẫn?
- **#110** (`Junior`) — Tiền tố đường dẫn crate:: ở đầu một câu lệnh import có nghĩa là gì?
- **#111** (`Junior`) — Làm thế nào để một module chỉ có thể truy cập được trong phạm vi crate hiện tại?
- **#112** (`Junior`) — Cargo tìm mã của một module được khai báo bằng mod utils; trong lib.rs ở đâu?
- **#113** (`Junior`) — Sự khác biệt giữa package và crate trong Rust là gì?
- **#114** (`Junior`) — Làm thế nào để import nhiều item từ cùng một module trong một khai báo duy nhất?
- **#115** (`Junior`) — Từ khóa super cho phép làm gì trong một đường dẫn module?
- **#116** (`Junior`) — Tệp nào định nghĩa metadata và các phụ thuộc của một package Rust?
- **#117** (`Junior`) — Làm thế nào để khai báo một phụ thuộc bên ngoài trong Cargo.toml?
- **#118** (`Junior`) — use std::collections::*; làm gì?
- **#119** (`Junior`) — Cargo workspace là gì và được dùng để làm gì?
- **#120** (`Junior`) — Làm thế nào để tạo bí danh cho một import nhằm tránh xung đột tên?
- **#121** (`Junior`) — pub(super) có nghĩa là gì khi áp dụng cho một hàm?
- **#122** (`Junior`) — Làm thế nào để định nghĩa một workspace trong Cargo.toml?
- **#123** (`Junior`) — Sự khác biệt giữa self và crate trong một đường dẫn import là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #106. File nào là gốc của một library crate trong Rust?
**Mức độ:** `Junior`

File src/lib.rs là điểm vào quy ước cho một thư viện Rust. Cargo tự động nhận diện nó là gốc của library crate. File này khai báo các module public của thư viện và định nghĩa API được phơi bày cho người dùng crate.

### #107. Từ khóa nào được dùng để khai báo một mô-đun con trong tệp Rust?
**Mức độ:** `Junior`

Từ khóa mod được dùng để khai báo một mô-đun. Nó có thể được theo sau bởi một khối chứa mã của mô-đun, hoặc đơn giản là tên mô-đun nếu mã nằm trong một tệp riêng. Khi đó Cargo sẽ tự động tìm tệp tương ứng.

### #108. Theo mặc định, phạm vi hiển thị của các mục (hàm, struct, v.v.) trong một mô-đun Rust là gì?
**Mức độ:** `Junior`

Trong Rust, tất cả các mục đều ở chế độ riêng tư theo mặc định. Quyết định thiết kế này thúc đẩy tính đóng gói và buộc lập trình viên phải nêu rõ những gì cần được phơi bày công khai. Phải sử dụng từ khóa pub để làm cho một mục có thể truy cập từ bên ngoài mô-đun.

### #109. Cú pháp nào cho phép nhập một kiểu và sử dụng nó mà không cần tiền tố đường dẫn?
**Mức độ:** `Junior`

Từ khóa use cho phép nhập các mục vào phạm vi hiện tại. Sau khi được nhập, kiểu có thể được sử dụng trực tiếp bằng tên của nó mà không cần chỉ định đường dẫn đầy đủ. Điều này cải thiện khả năng đọc của mã bằng cách tránh các đường dẫn lặp lại.

### #110. Tiền tố đường dẫn crate:: ở đầu một câu lệnh import có nghĩa là gì?
**Mức độ:** `Junior`

Tiền tố crate:: tham chiếu đến gốc của crate hiện tại. Nó cho phép tạo các đường dẫn tuyệt đối bên trong crate, tránh mọi sự mơ hồ với các đường dẫn tương đối. Điều này đặc biệt hữu ích trong các mô-đun lồng nhau sâu.

### #111. Làm thế nào để một module chỉ có thể truy cập được trong phạm vi crate hiện tại?
**Mức độ:** `Junior`

Cú pháp pub(crate) giới hạn khả năng hiển thị của một item trong phạm vi crate hiện tại. Điều này cho phép chia sẻ mã giữa các module mà không để lộ nó cho người dùng crate bên ngoài. Đây là sự thỏa hiệp giữa private và public hoàn toàn.

### #112. Cargo tìm mã của một module được khai báo bằng mod utils; trong lib.rs ở đâu?
**Mức độ:** `Junior`

Cargo tìm mã của module trong src/utils.rs (một tệp duy nhất) hoặc trong src/utils/mod.rs (thư mục có mod.rs). Cả hai quy ước đều hợp lệ, nhưng quy ước đầu tiên được ưu tiên kể từ Rust 2018 cho các module đơn giản.

### #113. Sự khác biệt giữa package và crate trong Rust là gì?
**Mức độ:** `Junior`

Một package là một dự án Cargo chứa một Cargo.toml và có thể chứa nhiều crate. Một crate là một đơn vị biên dịch: hoặc là một thư viện (lib) hoặc là một tệp nhị phân (bin). Một package có thể có tối đa một library crate và nhiều binary crate.

### #114. Làm thế nào để import nhiều item từ cùng một module trong một khai báo duy nhất?
**Mức độ:** `Junior`

Cú pháp use module::{Item1, Item2} cho phép import nhiều item bằng dấu ngoặc nhọn. Điều này tránh việc lặp lại đường dẫn module cho mỗi lần import. Bạn cũng có thể dùng self để import chính module đó cùng với các item.

### #115. Từ khóa super cho phép làm gì trong một đường dẫn module?
**Mức độ:** `Junior`

Từ khóa super tham chiếu đến module cha trực tiếp. Nó tương tự như .. trong các đường dẫn tệp. Nó hữu ích để truy cập các item từ module cha bên trong một submodule, đặc biệt cho các import tương đối.

### #116. Tệp nào định nghĩa metadata và các phụ thuộc của một package Rust?
**Mức độ:** `Junior`

Tệp Cargo.toml là manifest của package Rust. Nó chứa tên, phiên bản, tác giả, các phụ thuộc, features và các metadata khác. Cargo sử dụng tệp này để build dự án và quản lý các phụ thuộc.

### #117. Làm thế nào để khai báo một phụ thuộc bên ngoài trong Cargo.toml?
**Mức độ:** `Junior`

Các phụ thuộc được khai báo trong phần [dependencies] của Cargo.toml với định dạng name = "version". Cargo tự động tải các crate từ crates.io hoặc các nguồn được cấu hình khác trong quá trình biên dịch.

### #118. use std::collections::*; làm gì?
**Mức độ:** `Junior`

Glob import với * sẽ import tất cả các item công khai từ module vào scope hiện tại. Nó tiện lợi cho các prelude nhưng nhìn chung không được khuyến khích ở những nơi khác vì nó có thể tạo ra xung đột tên và làm cho code kém rõ ràng hơn.

### #119. Cargo workspace là gì và được dùng để làm gì?
**Mức độ:** `Junior`

Workspace là một tập hợp các package cùng chia sẻ một Cargo.lock và thư mục target. Nó cho phép quản lý nhiều crate liên quan trong cùng một dự án, giúp việc phát triển các thư viện và binary phụ thuộc lẫn nhau trở nên dễ dàng hơn.

### #120. Làm thế nào để tạo bí danh cho một import nhằm tránh xung đột tên?
**Mức độ:** `Junior`

Từ khóa as cho phép đổi tên một item khi import. Nó hữu ích khi hai module phơi bày các item cùng tên hoặc khi muốn một tên ngắn gọn hoặc rõ ràng hơn trong ngữ cảnh cục bộ.

### #121. pub(super) có nghĩa là gì khi áp dụng cho một hàm?
**Mức độ:** `Junior`

Khả năng truy cập pub(super) giới hạn quyền truy cập ở module cha. Nó hạn chế hơn pub(crate) và cho phép chia sẻ một item với module cha mà không phơi bày nó ra toàn bộ crate. Hữu ích cho các helper nội bộ.

### #122. Làm thế nào để định nghĩa một workspace trong Cargo.toml?
**Mức độ:** `Junior`

Một workspace được định nghĩa bằng mục [workspace] trong Cargo.toml gốc. Khóa members liệt kê các package thành viên. Tất cả các thành viên cùng chia sẻ một Cargo.lock và thư mục target/.

### #123. Sự khác biệt giữa self và crate trong một đường dẫn import là gì?
**Mức độ:** `Junior`

self tham chiếu đến module hiện tại, trong khi crate tham chiếu đến gốc của crate. self hữu ích cho các import tương đối trong cùng một module, còn crate cho các đường dẫn tuyệt đối tính từ gốc dự án.
