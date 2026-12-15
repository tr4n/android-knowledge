# 06. Views & Template ERB

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#111** (`Junior`) — Sự khác biệt giữa các tag ERB <%= %> và <% %> là gì?
- **#112** (`Junior`) — Tag ERB nào cho phép thêm một chú thích sẽ không hiển thị trong HTML được tạo ra?
- **#113** (`Junior`) — Layout mặc định của một ứng dụng Rails nằm ở đâu?
- **#114** (`Junior`) — Mục đích của từ khóa yield trong một layout Rails là gì?
- **#115** (`Junior`) — Làm thế nào để render một partial tên là _header.html.erb trong một view Rails?
- **#116** (`Junior`) — Làm thế nào để truyền một biến cục bộ vào một partial trong Rails?
- **#117** (`Junior`) — Làm thế nào để render một partial cho mỗi phần tử của một collection trong Rails?
- **#118** (`Junior`) — Helper nào được dùng để tạo một liên kết đến một trang khác trong Rails?
- **#119** (`Junior`) — Phương thức được khuyến nghị để tạo form trong Rails 7+ là gì?
- **#120** (`Junior`) — Làm thế nào để dùng form_with với một model ActiveRecord để tạo hoặc chỉnh sửa một bản ghi?
- **#121** (`Junior`) — content_for và yield với một đối số được dùng để làm gì trong các layout Rails?
- **#122** (`Junior`) — Các biến instance của controller có thể truy cập trong các view như thế nào?
- **#123** (`Junior`) — Helper nào được dùng để hiển thị một hình ảnh từ thư mục assets trong Rails?
- **#124** (`Junior`) — Sự khác biệt giữa user_path(@user) và user_url(@user) là gì?
- **#125** (`Junior`) — Làm thế nào để chỉ định một layout khác cho một controller hoặc một action cụ thể?
- **#126** (`Junior`) — Đặt các view helper tùy chỉnh ở đâu để chúng có sẵn trong các view?
- **#127** (`Junior`) — Làm thế nào để tạo một liên kết thực hiện yêu cầu DELETE trong Rails với Turbo?
- **#128** (`Junior`) — Làm thế nào để hiển thị một partial từ một thư mục view khác với controller hiện tại?
- **#129** (`Junior`) — Helper nào được dùng để tự động escape HTML trong các view Rails?
- **#130** (`Junior`) — Làm thế nào để kiểm tra xem một block content_for đã được định nghĩa hay chưa trước khi hiển thị nó trong một layout?

---

## Câu hỏi & Câu trả lời nhanh

### #111. Sự khác biệt giữa các tag ERB <%= %> và <% %> là gì?
**Mức độ:** `Junior`

Tag <%= %> đánh giá mã Ruby và xuất kết quả ra HTML, trong khi <% %> thực thi mã mà không hiển thị gì cả. Ví dụ, <%= @user.name %> hiển thị tên người dùng, trong khi <% if @user.admin? %> chỉ thực thi điều kiện. Sự phân biệt này là cơ bản để kiểm soát những gì xuất hiện trên trang được render.

### #112. Tag ERB nào cho phép thêm một chú thích sẽ không hiển thị trong HTML được tạo ra?
**Mức độ:** `Junior`

Tag <%# %> cho phép thêm chú thích trong template ERB sẽ không được đưa vào HTML cuối cùng. Khác với chú thích HTML <!-- -->, các chú thích này hoàn toàn bị bỏ qua khi render và không bao giờ xuất hiện trong mã nguồn gửi đến trình duyệt, điều này hữu ích cho các ghi chú nội bộ.

### #113. Layout mặc định của một ứng dụng Rails nằm ở đâu?
**Mức độ:** `Junior`

Layout mặc định của một ứng dụng Rails nằm trong app/views/layouts/application.html.erb. File này chứa cấu trúc HTML chung cho tất cả các trang, bao gồm các tag head và body, và lệnh gọi yield chỉ ra nơi nội dung view cụ thể sẽ được chèn vào. Controller có thể chỉ định một layout khác nếu cần.

### #114. Mục đích của từ khóa yield trong một layout Rails là gì?
**Mức độ:** `Junior`

Từ khóa yield trong một layout Rails chỉ ra nơi nội dung view cụ thể sẽ được chèn vào. Khi một action của controller render một view, nội dung của view đó thay thế lệnh gọi yield trong layout. Điều này cho phép định nghĩa một cấu trúc chung trong khi thay đổi nội dung trung tâm dựa trên trang đang được truy cập.

### #115. Làm thế nào để render một partial tên là _header.html.erb trong một view Rails?
**Mức độ:** `Junior`

Để render một partial trong Rails, dùng phương thức render với tên partial mà không có tiền tố underscore hay phần mở rộng. Vậy với _header.html.erb, viết render 'header' hoặc render partial: 'header'. Underscore là một quy ước đặt tên xác định các file là partial, nhưng không được đưa vào lệnh gọi render.

### #116. Làm thế nào để truyền một biến cục bộ vào một partial trong Rails?
**Mức độ:** `Junior`

Để truyền biến cục bộ vào một partial, dùng tùy chọn locals với một hash. Ví dụ, render partial: 'user', locals: { user: @user, show_avatar: true } truyền các biến user và show_avatar vào partial. Các biến này có thể truy cập trực tiếp trong partial mà không cần tiền tố @, vì chúng là biến cục bộ chứ không phải biến instance.

### #117. Làm thế nào để render một partial cho mỗi phần tử của một collection trong Rails?
**Mức độ:** `Junior`

Tùy chọn collection tự động render một partial cho mỗi phần tử của một collection. Ví dụ, render partial: 'user', collection: @users render partial _user.html.erb cho mỗi user. Rails tự động tạo một biến cục bộ user (tên số ít của partial) chứa phần tử hiện tại của collection.

### #118. Helper nào được dùng để tạo một liên kết đến một trang khác trong Rails?
**Mức độ:** `Junior`

Helper link_to tạo ra một tag anchor HTML với URL phù hợp. Ví dụ, link_to 'Home', root_path tạo một liên kết đến trang chủ. Helper này chấp nhận nhiều tùy chọn như class:, id:, data:, method: để tùy chỉnh liên kết. Nó được ưu tiên hơn việc viết tag a thủ công vì nó xử lý các path của Rails và token CSRF.

### #119. Phương thức được khuyến nghị để tạo form trong Rails 7+ là gì?
**Mức độ:** `Junior`

form_with là phương thức được khuyến nghị từ Rails 5.1 và vẫn là tiêu chuẩn trong Rails 7+. Nó thay thế form_for và form_tag bằng cách thống nhất cú pháp. Theo mặc định, form_with tạo các form sử dụng JavaScript để gửi (remote: true từng là mặc định, nhưng từ Rails 6.1, local: true là mặc định). Nó tự động thích ứng dựa trên việc một model có được truyền vào hay không.

### #120. Làm thế nào để dùng form_with với một model ActiveRecord để tạo hoặc chỉnh sửa một bản ghi?
**Mức độ:** `Junior`

Bằng cách truyền một model vào form_with qua tùy chọn model:, Rails tự động xác định action phù hợp. Nếu đối tượng là mới (new_record? true), form gửi một yêu cầu POST đến create. Nếu đối tượng đã tồn tại, form gửi một yêu cầu PATCH đến update. Rails cũng tạo tên các trường để khớp với model.

### #121. content_for và yield với một đối số được dùng để làm gì trong các layout Rails?
**Mức độ:** `Junior`

content_for cho phép định nghĩa các khối nội dung có tên trong một view sẽ được chèn vào layout qua yield với cùng tên. Ví dụ, content_for :sidebar do ... end trong một view, và yield :sidebar trong layout. Điều này cho phép đưa nội dung riêng của trang vào các khu vực khác nhau của layout, chẳng hạn như sidebar hoặc các script bổ sung.

### #122. Các biến instance của controller có thể truy cập trong các view như thế nào?
**Mức độ:** `Junior`

Các biến instance được định nghĩa trong controller (có tiền tố @) tự động có thể truy cập trong các view tương ứng. Ví dụ, nếu controller định nghĩa @users = User.all, view có thể dùng trực tiếp @users. Rails sao chép các biến instance này từ controller sang view khi render, đây là cơ chế chính để truyền dữ liệu.

### #123. Helper nào được dùng để hiển thị một hình ảnh từ thư mục assets trong Rails?
**Mức độ:** `Junior`

Helper image_tag tạo một tag img với path chính xác đến asset. Ví dụ, image_tag 'logo.png', alt: 'Logo' tạo một tag với path digest chính xác trong production. Helper này tự động xử lý asset pipeline và thêm fingerprint của file để cache busting, điều này thiết yếu cho việc triển khai production.

### #124. Sự khác biệt giữa user_path(@user) và user_url(@user) là gì?
**Mức độ:** `Junior`

user_path tạo một path tương đối như /users/1, trong khi user_url tạo một URL đầy đủ bao gồm giao thức và tên miền như https://example.com/users/1. Dùng path cho các liên kết nội bộ trong view và url cho các trường hợp cần URL tuyệt đối, chẳng hạn như email hoặc chuyển hướng đến các tên miền bên ngoài.

### #125. Làm thế nào để chỉ định một layout khác cho một controller hoặc một action cụ thể?
**Mức độ:** `Junior`

Ở cấp controller, dùng layout 'admin' để áp dụng một layout cho tất cả các action, hoặc layout 'admin', only: [:index, :show] cho các action cụ thể. Bạn cũng có thể định nghĩa layout động bằng một symbol trỏ đến một phương thức. Trong một action, dùng render layout: 'admin' cho lần render đơn lẻ đó.

### #126. Đặt các view helper tùy chỉnh ở đâu để chúng có sẵn trong các view?
**Mức độ:** `Junior`

Các helper tùy chỉnh được định nghĩa trong các module trong thư mục app/helpers/. File application_helper.rb chứa các helper toàn cục có sẵn ở mọi nơi. Mỗi controller cũng có helper liên kết của nó, ví dụ users_helper.rb cho UsersController. Các helper được tự động đưa vào các view tương ứng nhờ các quy ước của Rails.

### #127. Làm thế nào để tạo một liên kết thực hiện yêu cầu DELETE trong Rails với Turbo?
**Mức độ:** `Junior`

Với Turbo (Rails 7+), dùng link_to với data: { turbo_method: :delete } cho các liên kết không phải GET. Điều này thay thế method: :delete cũ vốn yêu cầu rails-ujs. Turbo chặn cú nhấp và gửi yêu cầu với phương thức HTTP phù hợp. Nên thêm xác nhận với data: { turbo_confirm: 'Bạn có chắc không?' }.

### #128. Làm thế nào để hiển thị một partial từ một thư mục view khác với controller hiện tại?
**Mức độ:** `Junior`

Để render một partial từ thư mục khác, hãy chỉ định path tương đối từ app/views. Ví dụ, render 'shared/header' render partial app/views/shared/_header.html.erb. Kỹ thuật này hữu ích cho các partial được chia sẻ giữa nhiều controller, chẳng hạn như các thành phần điều hướng hoặc các form có thể tái sử dụng.

### #129. Helper nào được dùng để tự động escape HTML trong các view Rails?
**Mức độ:** `Junior`

Rails tự động escape HTML theo mặc định với <%= %>. Nếu nội dung HTML thô phải được hiển thị mà không escape, hãy dùng raw() hoặc html_safe, nhưng phải thận trọng để tránh các lỗ hổng XSS. Helper sanitize làm sạch HTML bằng cách chỉ giữ lại các tag được phép, mang lại một sự thỏa hiệp an toàn giữa escape hoàn toàn và HTML thô.

### #130. Làm thế nào để kiểm tra xem một block content_for đã được định nghĩa hay chưa trước khi hiển thị nó trong một layout?
**Mức độ:** `Junior`

Phương thức content_for? trả về true nếu một block content_for với tên được chỉ định đã được định nghĩa trong view. Ví dụ, if content_for?(:sidebar) cho phép hiển thị có điều kiện một phần của layout. Điều này tránh hiển thị các container rỗng và cho phép điều chỉnh layout dựa trên nội dung được định nghĩa bởi mỗi trang.
