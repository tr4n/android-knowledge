# 11. Asset Pipeline hiện đại & frontend

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#225** (`Mid-level`) — Hệ thống quản lý asset mặc định trong Rails 7+ là gì?
- **#226** (`Mid-level`) — Làm thế nào để thêm một thư viện JavaScript bên ngoài với Importmap-rails?
- **#227** (`Mid-level`) — Sử dụng helper Rails nào để bao gồm các script JavaScript được định nghĩa trong importmap?
- **#228** (`Mid-level`) — Sự khác biệt chính giữa jsbundling-rails và cssbundling-rails là gì?
- **#229** (`Mid-level`) — Vai trò chính của Turbo Drive trong Hotwire là gì?
- **#230** (`Mid-level`) — Làm thế nào để tạo một vùng của trang được cập nhật độc lập với Turbo?
- **#231** (`Mid-level`) — Lợi thế chính của Turbo Streams so với Turbo Frames là gì?
- **#232** (`Mid-level`) — Làm thế nào để định nghĩa một controller Stimulus trong ứng dụng Rails?
- **#233** (`Mid-level`) — Làm thế nào để kết nối một phần tử HTML với một controller Stimulus?
- **#234** (`Mid-level`) — Vai trò của Sprockets trong asset pipeline của Rails là gì?
- **#235** (`Mid-level`) — Sử dụng lệnh nào để biên dịch trước các asset trước khi triển khai lên production?
- **#236** (`Mid-level`) — Tại sao fingerprinting asset lại quan trọng trong production?
- **#237** (`Mid-level`) — Làm thế nào để tắt Turbo Drive cho một liên kết cụ thể trong ứng dụng Rails?
- **#238** (`Mid-level`) — Làm thế nào để định nghĩa một target trong controller Stimulus để tham chiếu một phần tử DOM?
- **#239** (`Mid-level`) — Phương thức vòng đời nào của Stimulus được gọi khi controller được kết nối với DOM?
- **#240** (`Mid-level`) — Làm thế nào để gửi một cập nhật Turbo Stream từ controller Rails sau một hành động?
- **#241** (`Mid-level`) — Hạn chế chính của Importmap-rails so với một bundler như esbuild là gì?
- **#242** (`Mid-level`) — Làm thế nào để truyền dữ liệu từ máy chủ Rails tới một controller Stimulus?

---

## Câu hỏi & Câu trả lời nhanh

### #225. Hệ thống quản lý asset mặc định trong Rails 7+ là gì?
**Mức độ:** `Mid-level`

Importmap-rails là hệ thống mặc định trong Rails 7+ để quản lý các file JavaScript. Nó cho phép sử dụng các module ES native trực tiếp trong trình duyệt mà không cần bước bundling, bằng cách ánh xạ tên package tới URL CDN hoặc file cục bộ. Điều này đơn giản hóa đáng kể cấu hình frontend đồng thời loại bỏ sự phụ thuộc vào Node.js.

### #226. Làm thế nào để thêm một thư viện JavaScript bên ngoài với Importmap-rails?
**Mức độ:** `Mid-level`

Lệnh bin/importmap pin thêm một thư viện JavaScript vào file config/importmap.rb. Lệnh này tự động phân giải package từ jspm.io hoặc một CDN và thêm ánh xạ tương ứng. Ví dụ, bin/importmap pin lodash thêm dòng pin cho lodash trỏ tới CDN.

### #227. Sử dụng helper Rails nào để bao gồm các script JavaScript được định nghĩa trong importmap?
**Mức độ:** `Mid-level`

Helper javascript_importmap_tags tạo ra các thẻ cần thiết để tải importmap và điểm vào (entry point) JavaScript. Nó tạo ra một thẻ script type='importmap' chứa các ánh xạ, cũng như một thẻ để tải file application.js. Helper này thay thế javascript_pack_tag được dùng với Webpacker.

### #228. Sự khác biệt chính giữa jsbundling-rails và cssbundling-rails là gì?
**Mức độ:** `Mid-level`

jsbundling-rails xử lý bundling JavaScript với các công cụ như esbuild, rollup hoặc webpack, trong khi cssbundling-rails xử lý bundling CSS với các công cụ như Tailwind CSS, Bootstrap, Sass hoặc PostCSS. Hai gem này bổ sung cho nhau và cho phép sử dụng các bundler hiện đại trong khi tích hợp với asset pipeline của Rails.

### #229. Vai trò chính của Turbo Drive trong Hotwire là gì?
**Mức độ:** `Mid-level`

Turbo Drive chặn các lượt nhấp vào liên kết và việc gửi biểu mẫu để biến chúng thành các yêu cầu fetch. Thay vì tải lại toàn bộ trang, chỉ phần body của trang được thay thế, qua đó giữ nguyên ngữ cảnh JavaScript và CSS. Điều này mang lại điều hướng giống SPA mà không cần viết JavaScript tùy chỉnh.

### #230. Làm thế nào để tạo một vùng của trang được cập nhật độc lập với Turbo?
**Mức độ:** `Mid-level`

Turbo Frames cho phép định nghĩa các vùng trang có thể cập nhật độc lập. Bằng cách bao bọc nội dung trong thẻ turbo-frame với một id duy nhất, các liên kết và biểu mẫu bên trong sẽ chỉ cập nhật vùng đó. Máy chủ phải trả về một phản hồi chứa turbo-frame có cùng id.

### #231. Lợi thế chính của Turbo Streams so với Turbo Frames là gì?
**Mức độ:** `Mid-level`

Turbo Streams cho phép cập nhật nhiều phần tử trang trong một phản hồi duy nhất và thực hiện các hành động như append, prepend, replace, remove hoặc update. Không giống Turbo Frames chỉ có thể cập nhật một vùng duy nhất, Turbo Streams cung cấp khả năng kiểm soát chi tiết nhiều phần của DOM cùng lúc.

### #232. Làm thế nào để định nghĩa một controller Stimulus trong ứng dụng Rails?
**Mức độ:** `Mid-level`

Một controller Stimulus là một lớp JavaScript kế thừa từ Controller và được đặt trong app/javascript/controllers/. Tên file xác định tên controller (hello_controller.js trở thành hello). Nó kết nối với HTML thông qua thuộc tính data-controller và có thể định nghĩa targets, values và actions để tương tác với DOM.

### #233. Làm thế nào để kết nối một phần tử HTML với một controller Stimulus?
**Mức độ:** `Mid-level`

Thuộc tính data-controller kết nối một phần tử HTML với một hoặc nhiều controller Stimulus. Giá trị tương ứng với tên controller (không có _controller). Ví dụ, data-controller='hello' kết nối phần tử với controller được định nghĩa trong hello_controller.js. Có thể kết nối nhiều controller bằng cách phân tách chúng bằng dấu cách.

### #234. Vai trò của Sprockets trong asset pipeline của Rails là gì?
**Mức độ:** `Mid-level`

Sprockets là trình quản lý asset lịch sử của Rails, biên dịch, nối và minify các file CSS và JavaScript. Nó cũng xử lý fingerprinting (thêm một hash vào tên file) để cache busting. Mặc dù đã được Importmap thay thế cho JavaScript trong Rails 7+, Sprockets vẫn được dùng cho stylesheet và như một phương án dự phòng (fallback).

### #235. Sử dụng lệnh nào để biên dịch trước các asset trước khi triển khai lên production?
**Mức độ:** `Mid-level`

Lệnh rails assets:precompile biên dịch tất cả các asset (CSS, JavaScript, hình ảnh) và đặt chúng vào thư mục public/assets với một fingerprint (hash) trong tên file. Bước này là thiết yếu trước khi triển khai production vì các asset không được biên dịch tức thời trong môi trường production.

### #236. Tại sao fingerprinting asset lại quan trọng trong production?
**Mức độ:** `Mid-level`

Fingerprinting thêm một hash MD5 của nội dung vào tên file (ví dụ: application-908e25f4.css). Điều này cho phép cache busting hiệu quả: khi nội dung thay đổi, hash cũng thay đổi, buộc trình duyệt tải xuống phiên bản mới. Các file không thay đổi vẫn được lưu cache vô thời hạn, cải thiện hiệu suất.

### #237. Làm thế nào để tắt Turbo Drive cho một liên kết cụ thể trong ứng dụng Rails?
**Mức độ:** `Mid-level`

Thuộc tính data-turbo='false' tắt Turbo Drive cho một liên kết hoặc biểu mẫu cụ thể, gây ra việc tải lại toàn bộ trang. Điều này hữu ích cho việc tải file, chuyển hướng tới các trang bên ngoài, hoặc các trang cần tải lại toàn bộ để hoạt động đúng.

### #238. Làm thế nào để định nghĩa một target trong controller Stimulus để tham chiếu một phần tử DOM?
**Mức độ:** `Mid-level`

Các target của Stimulus cho phép tham chiếu các phần tử DOM theo cách khai báo. Trước tiên định nghĩa static targets = ['output'] trong controller, rồi thêm data-têncontroller-target='output' trên phần tử HTML. Sau đó target có thể truy cập qua this.outputTarget trong controller.

### #239. Phương thức vòng đời nào của Stimulus được gọi khi controller được kết nối với DOM?
**Mức độ:** `Mid-level`

Phương thức connect() được gọi tự động khi một controller Stimulus được gắn vào DOM, tức là khi một phần tử có data-controller tương ứng xuất hiện trên trang. Đây là nơi lý tưởng để khởi tạo trạng thái, thêm event listener hoặc thực hiện các yêu cầu ban đầu.

### #240. Làm thế nào để gửi một cập nhật Turbo Stream từ controller Rails sau một hành động?
**Mức độ:** `Mid-level`

Rails cho phép phản hồi định dạng turbo_stream trong các controller. Bằng cách sử dụng respond_to với format.turbo_stream, ta có thể render một template .turbo_stream.erb chứa các thẻ turbo-stream với các hành động như append, prepend, replace hoặc remove. Điều này cho phép cập nhật DOM mà không cần tải lại trang.

### #241. Hạn chế chính của Importmap-rails so với một bundler như esbuild là gì?
**Mức độ:** `Mid-level`

Importmap-rails không hỗ trợ transpilation hay tree-shaking vì nó phục vụ các module ES trực tiếp tới trình duyệt. Các package npm dùng CommonJS, JSX hoặc TypeScript không hoạt động nếu không có bundler. Đối với những trường hợp này, jsbundling-rails với esbuild được khuyến nghị vì nó cung cấp transpilation và tối ưu hóa bundle.

### #242. Làm thế nào để truyền dữ liệu từ máy chủ Rails tới một controller Stimulus?
**Mức độ:** `Mid-level`

Stimulus Values cho phép truyền dữ liệu từ máy chủ tới một controller thông qua các thuộc tính data. Khai báo static values = { count: Number } trong controller, rồi sử dụng data-têncontroller-count-value='5' trong HTML. Giá trị có thể truy cập qua this.countValue và có thể được theo dõi bằng countValueChanged().
