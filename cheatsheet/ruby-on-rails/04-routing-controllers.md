# 04. Routing & Controllers

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#64** (`Junior`) — Trong một ứng dụng Rails, file cấu hình route chính nằm ở đâu?
- **#65** (`Junior`) — Khai báo resources :articles trong file routes.rb tạo ra bao nhiêu route?
- **#66** (`Junior`) — HTTP method nào được dùng cho action create của một resource RESTful trong Rails?
- **#67** (`Junior`) — Sự khác biệt giữa resource (số ít) và resources (số nhiều) trong routing của Rails là gì?
- **#68** (`Junior`) — Làm thế nào để giới hạn các route được tạo bởi resources chỉ bao gồm index và show?
- **#69** (`Junior`) — Làm thế nào để định nghĩa một route tùy chỉnh để hiển thị trang chủ tại URL gốc (/)?
- **#70** (`Junior`) — Trong một controller Rails, làm thế nào để truy cập định danh của bài viết được truyền trong URL /articles/42?
- **#71** (`Junior`) — Mục đích của Strong Parameters trong Rails là gì?
- **#72** (`Junior`) — Cú pháp đúng để cho phép các thuộc tính title và content của một bài viết với Strong Parameters là gì?
- **#73** (`Junior`) — Làm thế nào để tạo một nested route cho các comment thuộc về một bài viết?
- **#74** (`Junior`) — Lệnh nào cho phép xem tất cả các routes được định nghĩa trong một ứng dụng Rails?
- **#75** (`Junior`) — Làm thế nào để thêm một member route để lưu trữ (archive) một bài viết cụ thể?
- **#76** (`Junior`) — Sự khác biệt giữa một member route và một collection route là gì?
- **#77** (`Junior`) — Làm thế nào để chuyển hướng đến một URL khác từ một controller Rails?
- **#78** (`Junior`) — Route helper nào được tạo ra để hiển thị một article cụ thể với resources :articles?
- **#79** (`Junior`) — Làm thế nào để định nghĩa một GET route tùy chỉnh đến controller pages, action about?
- **#80** (`Junior`) — HTTP verb nào được sử dụng theo mặc định cho action update trong Rails?
- **#81** (`Junior`) — Làm thế nào để nhóm các routes dưới một tiền tố URL chung /admin?
- **#82** (`Junior`) — Method nào cho phép render một view khác với tên của action trong một controller?
- **#83** (`Junior`) — Làm thế nào để truy cập các tham số query string như /articles?page=2 trong một controller?
- **#84** (`Junior`) — Làm thế nào để định nghĩa một ràng buộc trên tham số route để chỉ chấp nhận chữ số?
- **#85** (`Junior`) — Quy ước đặt tên cho các file controller trong Rails là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #64. Trong một ứng dụng Rails, file cấu hình route chính nằm ở đâu?
**Mức độ:** `Junior`

File config/routes.rb là điểm trung tâm để định nghĩa tất cả các route trong một ứng dụng Rails. File này ánh xạ các URL đến tới các controller và action tương ứng. Rails đọc file này khi khởi động ứng dụng để xây dựng bảng routing xác định cách mỗi request HTTP sẽ được xử lý.

### #65. Khai báo resources :articles trong file routes.rb tạo ra bao nhiêu route?
**Mức độ:** `Junior`

Khai báo resources tự động tạo ra 7 route RESTful chuẩn: index (GET /articles), show (GET /articles/:id), new (GET /articles/new), create (POST /articles), edit (GET /articles/:id/edit), update (PATCH/PUT /articles/:id) và destroy (DELETE /articles/:id). Quy ước này của Rails giúp đơn giản hóa đáng kể việc cấu hình routing cho các thao tác CRUD chuẩn.

### #66. HTTP method nào được dùng cho action create của một resource RESTful trong Rails?
**Mức độ:** `Junior`

Action create sử dụng HTTP method POST theo các quy ước REST. POST được dùng để tạo các resource mới vì method này không idempotent (gọi nhiều lần sẽ tạo ra nhiều resource). Form được tạo bởi action new gửi dữ liệu của nó qua POST tới action create của controller.

### #67. Sự khác biệt giữa resource (số ít) và resources (số nhiều) trong routing của Rails là gì?
**Mức độ:** `Junior`

resource (số ít) tạo ra các route không có định danh trong URL vì nó đại diện cho một resource duy nhất (như profile người dùng). Nó không tạo action index và sử dụng các URL như /profile thay vì /profiles/:id. resources (số nhiều) tạo ra cả 7 route RESTful cổ điển kèm định danh để quản lý một collection các resource.

### #68. Làm thế nào để giới hạn các route được tạo bởi resources chỉ bao gồm index và show?
**Mức độ:** `Junior`

Tùy chọn only cho phép chỉ định rõ ràng route nên được tạo cho những action nào. Ngược lại, tùy chọn except cho phép loại trừ một số action nhất định. Các tùy chọn này hữu ích để hạn chế quyền truy cập vào một số thao tác hoặc cho các API chỉ đọc chỉ cần index và show.

### #69. Làm thế nào để định nghĩa một route tùy chỉnh để hiển thị trang chủ tại URL gốc (/)?
**Mức độ:** `Junior`

Method root định nghĩa route cho URL gốc của ứng dụng. Nó nhận một tham số chỉ định controller và action cần thực thi. Đây thường là route đầu tiên được định nghĩa trong config/routes.rb. Nếu không có định nghĩa này, việc truy cập gốc của ứng dụng sẽ hiển thị trang mặc định của Rails trong môi trường development.

### #70. Trong một controller Rails, làm thế nào để truy cập định danh của bài viết được truyền trong URL /articles/42?
**Mức độ:** `Junior`

Hash params chứa tất cả các tham số của request, bao gồm cả các segment URL động. Đối với một route được định nghĩa với :id, giá trị có thể truy cập qua params[:id]. Hash này gộp các tham số URL, tham số query string và dữ liệu form POST vào một interface thống nhất duy nhất.

### #71. Mục đích của Strong Parameters trong Rails là gì?
**Mức độ:** `Junior`

Strong Parameters bảo vệ chống lại các cuộc tấn công mass assignment bằng cách yêu cầu cấp phép rõ ràng cho các thuộc tính có thể được gán hàng loạt. Được giới thiệu trong Rails 4, chúng thay thế cách tiếp cận attr_accessible cũ trong các model. Nếu không có sự bảo vệ này, một người dùng độc hại có thể sửa đổi các thuộc tính nhạy cảm như is_admin bằng cách thêm các trường ẩn vào form.

### #72. Cú pháp đúng để cho phép các thuộc tính title và content của một bài viết với Strong Parameters là gì?
**Mức độ:** `Junior`

Method require chỉ định khóa gốc mong đợi (ở đây là :article), sau đó permit liệt kê các thuộc tính được phép. Cú pháp này trả về một hash ActionController::Parameters chỉ chứa các khóa được phép. Các thuộc tính không được liệt kê trong permit sẽ bị bỏ qua một cách âm thầm, qua đó bảo vệ khỏi việc chèn các thuộc tính không mong muốn.

### #73. Làm thế nào để tạo một nested route cho các comment thuộc về một bài viết?
**Mức độ:** `Junior`

Nested route phản ánh mối quan hệ cha-con giữa các resource trong URL. Cú pháp khối cho phép định nghĩa các resource con. Điều này tạo ra các URL như /articles/1/comments và /articles/1/comments/5. Trong controller comments, cả hai định danh đều có thể truy cập qua params[:article_id] và params[:id].

### #74. Lệnh nào cho phép xem tất cả các routes được định nghĩa trong một ứng dụng Rails?
**Mức độ:** `Junior`

Lệnh rails routes hiển thị một bảng gồm tất cả các routes cùng với prefix (helper), HTTP verb, mẫu URL và đích controller#action của chúng. Tùy chọn -g cho phép lọc theo mẫu. Lệnh này rất cần thiết để debug các vấn đề routing và kiểm tra các URL khả dụng trong ứng dụng.

### #75. Làm thế nào để thêm một member route để lưu trữ (archive) một bài viết cụ thể?
**Mức độ:** `Junior`

Member route tác động lên một resource riêng lẻ và yêu cầu một định danh. Khối member cho phép thêm các action tùy chỉnh như archive, publish hoặc approve. Điều này tạo ra một URL /articles/:id/archive cùng với helper article_archive_path(article). Điều này khác với collection route vốn tác động lên toàn bộ collection.

### #76. Sự khác biệt giữa một member route và một collection route là gì?
**Mức độ:** `Junior`

Các member route hoạt động trên một instance cụ thể và bao gồm một :id trong URL (ví dụ: /articles/1/publish). Các collection route hoạt động trên toàn bộ collection mà không cần identifier (ví dụ: /articles/search). Sự phân biệt này rất quan trọng để thiết kế các RESTful API nhất quán với các URL đúng về mặt ngữ nghĩa.

### #77. Làm thế nào để chuyển hướng đến một URL khác từ một controller Rails?
**Mức độ:** `Junior`

Method redirect_to gửi một phản hồi HTTP 302 (mặc định) đến trình duyệt, hướng dẫn nó thực hiện một request mới đến URL được chỉ định. Nó chấp nhận URL, route helper hoặc đối tượng ActiveRecord. Tùy chọn status cho phép thay đổi mã HTTP (301 cho chuyển hướng vĩnh viễn). Khác với render, redirect_to kích hoạt một request HTTP hoàn toàn mới.

### #78. Route helper nào được tạo ra để hiển thị một article cụ thể với resources :articles?
**Mức độ:** `Junior`

Rails tự động tạo các route helper cho mỗi action. Đối với show, helper là article_path(@article) hoặc article_url(@article) cho URL đầy đủ. Helper nhận đối tượng hoặc id của nó làm tham số. Những helper này được ưa chuộng hơn so với URL viết cứng vì chúng tự động thích ứng nếu cấu trúc route thay đổi.

### #79. Làm thế nào để định nghĩa một GET route tùy chỉnh đến controller pages, action about?
**Mức độ:** `Junior`

Cú pháp get 'url', to: 'controller#action' định nghĩa một HTTP GET route tùy chỉnh. Tham số to chỉ định đích đến dưới dạng controller#action. Tùy chọn as cho phép đặt tên cho route helper. Cách tiếp cận này được dùng cho các trang tĩnh hoặc các route không tuân theo các quy ước RESTful tiêu chuẩn.

### #80. HTTP verb nào được sử dụng theo mặc định cho action update trong Rails?
**Mức độ:** `Junior`

Rails sử dụng PATCH theo mặc định cho update kể từ Rails 4, tuân theo các khuyến nghị REST cho việc cập nhật một phần. PUT vẫn được hỗ trợ để tương thích nhưng về mặt ngữ nghĩa biểu thị việc thay thế hoàn toàn resource. Các form của Rails tự động bao gồm một trường _method ẩn vì trình duyệt chỉ hỗ trợ GET và POST một cách native.

### #81. Làm thế nào để nhóm các routes dưới một tiền tố URL chung /admin?
**Mức độ:** `Junior`

Block namespace nhóm các routes dưới một tiền tố URL chung và mong đợi các controllers nằm trong một module Ruby tương ứng (Admin::ArticlesController trong app/controllers/admin/). Đối với một tiền tố URL không có module controller, hãy dùng scope. Cách tổ chức này phổ biến cho các giao diện quản trị riêng biệt.

### #82. Method nào cho phép render một view khác với tên của action trong một controller?
**Mức độ:** `Junior`

Method render cho phép chỉ định rõ ràng view nào sẽ được hiển thị. Theo mặc định, Rails tìm một view khớp với tên của action. Với render, bạn có thể hiển thị một view khác từ cùng controller (render :edit), từ một controller khác (render 'other/show'), hoặc thậm chí nội dung inline (render plain:, json:, html:).

### #83. Làm thế nào để truy cập các tham số query string như /articles?page=2 trong một controller?
**Mức độ:** `Junior`

Các tham số query string được tự động đưa vào hash params, giống như các tham số URL và form. Do đó params[:page] trả về '2' cho /articles?page=2. Rails không phân biệt giữa các nguồn tham số khác nhau trong hash hợp nhất này, điều này giúp đơn giản hóa việc truy cập dữ liệu của request.

### #84. Làm thế nào để định nghĩa một ràng buộc trên tham số route để chỉ chấp nhận chữ số?
**Mức độ:** `Junior`

Tùy chọn constraints cho phép chỉ định các biểu thức chính quy hoặc các đối tượng ràng buộc để xác thực các phân đoạn của URL. Nếu ràng buộc không được thỏa mãn, Rails sẽ tiếp tục tìm một route khớp khác. Điều này cho phép có các route khác nhau cho /articles/123 (số) và /articles/featured (văn bản) trỏ đến các action khác nhau.

### #85. Quy ước đặt tên cho các file controller trong Rails là gì?
**Mức độ:** `Junior`

Rails tuân theo quy ước snake_case cho tên file và CamelCase cho tên class. Một ArticlesController sẽ nằm trong file app/controllers/articles_controller.rb. Quy ước này cho phép Rails autoload các class mà không cần cấu hình rõ ràng. Các controller có namespace tuân theo cùng logic với các thư mục con (admin/articles_controller.rb cho Admin::ArticlesController).
