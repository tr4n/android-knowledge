# 09. Form Rails

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#183** (`Mid-level`) — Form helper nào được khuyến nghị trong Rails 5.1+ để tạo form?
- **#184** (`Mid-level`) — Sự khác biệt giữa form_with model: @user và form_with url: users_path là gì?
- **#185** (`Mid-level`) — Làm thế nào để vô hiệu hóa các lần gửi AJAX mặc định của form_with để có được một lần gửi HTML cổ điển?
- **#186** (`Mid-level`) — Vai trò của strong parameters trong bối cảnh các form Rails là gì?
- **#187** (`Mid-level`) — Làm thế nào để định nghĩa đúng một phương thức strong parameters cho model Article với title và content?
- **#188** (`Mid-level`) — Làm thế nào để cho phép một thuộc tính kiểu mảng (array) trong strong parameters, chẳng hạn như một danh sách tag?
- **#189** (`Mid-level`) — Sử dụng helper nào trong form_with để tạo một trường select dạng dropdown gắn với một thuộc tính của model?
- **#190** (`Mid-level`) — Chỉ thị nào của model cho phép xử lý các thuộc tính lồng nhau của một association trong một form?
- **#191** (`Mid-level`) — Cách sử dụng fields_for để hiển thị các trường của một association lồng nhau trong form_with?
- **#192** (`Mid-level`) — Làm thế nào để cho phép nested attributes trong strong parameters cho một association addresses?
- **#193** (`Mid-level`) — Sử dụng helper nào để thêm một trường tải lên tệp trong một form Rails?
- **#194** (`Mid-level`) — Làm thế nào để cho phép tải lên nhiều file với một field duy nhất trong form Rails?
- **#195** (`Mid-level`) — Sự khác biệt chính giữa form_for (cũ) và form_with (hiện đại) là gì?
- **#196** (`Mid-level`) — Làm thế nào để hiển thị các lỗi validation của model trong form Rails?
- **#197** (`Mid-level`) — Làm thế nào để tạo một field ngày với các select riêng cho ngày, tháng và năm trong form Rails?
- **#198** (`Mid-level`) — Làm thế nào để tạo các radio button gắn với một thuộc tính trong form_with?
- **#199** (`Mid-level`) — Làm thế nào để cấu hình accepts_nested_attributes_for nhằm cho phép xóa các bản ghi liên kết?
- **#200** (`Mid-level`) — Làm thế nào để sử dụng collection_select nhằm tạo menu thả xuống từ một collection ActiveRecord?
- **#201** (`Mid-level`) — Làm thế nào để tự động loại bỏ các nested attributes trống trong accepts_nested_attributes_for?
- **#202** (`Mid-level`) — Làm thế nào để cho phép các thuộc tính kiểu hash (JSON) trong strong parameters?

---

## Câu hỏi & Câu trả lời nhanh

### #183. Form helper nào được khuyến nghị trong Rails 5.1+ để tạo form?
**Mức độ:** `Mid-level`

form_with là helper hợp nhất được giới thiệu trong Rails 5.1, thay thế form_for và form_tag. Theo mặc định nó tạo các form với remote: true (yêu cầu AJAX) và đơn giản hóa cú pháp bằng cách tự động phát hiện xem có truyền vào một đối tượng model hay không. Sự hợp nhất này giảm bớt nhầm lẫn giữa hai helper cũ và cung cấp một API nhất quán hơn.

### #184. Sự khác biệt giữa form_with model: @user và form_with url: users_path là gì?
**Mức độ:** `Mid-level`

Với model: @user, Rails tự động xác định URL và phương thức HTTP dựa trên trạng thái của đối tượng (new_record? hoặc persisted?). Đối với một bản ghi mới, nó dùng POST tới users_path, với bản ghi đã tồn tại thì PATCH tới user_path(@user). Với url: users_path, phải chỉ định thủ công URL và phương thức HTTP phù hợp.

### #185. Làm thế nào để vô hiệu hóa các lần gửi AJAX mặc định của form_with để có được một lần gửi HTML cổ điển?
**Mức độ:** `Mid-level`

Theo mặc định, form_with tạo các form với data-remote='true' gửi các yêu cầu AJAX. Để có được một lần gửi HTML truyền thống với việc tải lại trang, phải thêm local: true. Bắt đầu từ Rails 6.1, hành vi mặc định có thể được cấu hình toàn cục thông qua config.action_view.form_with_generates_remote_forms.

### #186. Vai trò của strong parameters trong bối cảnh các form Rails là gì?
**Mức độ:** `Mid-level`

Strong parameters bảo vệ chống lại các cuộc tấn công mass assignment bằng cách lọc rõ ràng các tham số được phép. Nếu không có sự bảo vệ này, kẻ tấn công có thể sửa đổi các thuộc tính nhạy cảm như admin hoặc role bằng cách thêm các trường ẩn vào form. Phương thức require chỉ định khóa gốc mong đợi, và permit liệt kê các thuộc tính được phép.

### #187. Làm thế nào để định nghĩa đúng một phương thức strong parameters cho model Article với title và content?
**Mức độ:** `Mid-level`

Quy ước là tạo một phương thức private trong controller sử dụng params.require(:article).permit(:title, :content). require xác minh rằng khóa :article tồn tại trong params và ném ra một ngoại lệ nếu không. permit trả về một hash chỉ chứa các thuộc tính được liệt kê, âm thầm bỏ qua các tham số không được phép khác.

### #188. Làm thế nào để cho phép một thuộc tính kiểu mảng (array) trong strong parameters, chẳng hạn như một danh sách tag?
**Mức độ:** `Mid-level`

Để cho phép một thuộc tính mảng, hãy dùng cú pháp tag_ids: [] trong permit. Mảng rỗng cho biết thuộc tính có thể chứa nhiều giá trị. Cú pháp này phổ biến với nhiều checkbox, nhiều select, hoặc các liên kết has_many through. Nếu không có [], chỉ một giá trị vô hướng (scalar) mới được chấp nhận.

### #189. Sử dụng helper nào trong form_with để tạo một trường select dạng dropdown gắn với một thuộc tính của model?
**Mức độ:** `Mid-level`

Helper select của form builder (f.select) tạo một menu dropdown gắn với thuộc tính của model. Nó nhận thuộc tính làm đối số đầu tiên và các tùy chọn làm đối số thứ hai. Đối với một collection các đối tượng, collection_select phù hợp hơn vì nó tạo các tùy chọn từ một collection ActiveRecord với các phương thức cho giá trị và văn bản.

### #190. Chỉ thị nào của model cho phép xử lý các thuộc tính lồng nhau của một association trong một form?
**Mức độ:** `Mid-level`

accepts_nested_attributes_for :association trong model cha cho phép tạo và sửa đổi các bản ghi liên kết thông qua một form duy nhất. Điều này cho phép xử lý đồng thời, ví dụ, một người dùng và các địa chỉ của họ. Tùy chọn allow_destroy: true cho phép xóa các bản ghi liên kết, và reject_if lọc bỏ các thuộc tính rỗng.

### #191. Cách sử dụng fields_for để hiển thị các trường của một association lồng nhau trong form_with?
**Mức độ:** `Mid-level`

Bên trong khối form_with, f.fields_for :association lặp qua các bản ghi liên kết và tạo một form builder cho mỗi bản ghi. Các trường được tạo ra sử dụng một quy ước đặt tên đặc biệt như user[addresses_attributes][0][street], cho phép Rails tái tạo cấu trúc khi gửi form.

### #192. Làm thế nào để cho phép nested attributes trong strong parameters cho một association addresses?
**Mức độ:** `Mid-level`

Quy ước là sử dụng addresses_attributes: [:id, :street, :city, :_destroy] trong permit. Hậu tố _attributes là bắt buộc và khớp với quy ước của accepts_nested_attributes_for. Thuộc tính :id cần thiết để cập nhật các bản ghi hiện có, và :_destroy để xóa chúng nếu allow_destroy được bật.

### #193. Sử dụng helper nào để thêm một trường tải lên tệp trong một form Rails?
**Mức độ:** `Mid-level`

f.file_field :avatar tạo một trường input kiểu file gắn với thuộc tính của model. Để việc tải lên hoạt động, form phải có thuộc tính multipart: true (được form_with tự động thêm khi phát hiện file_field). Tệp sẽ có thể truy cập trong params[:user][:avatar] ở phía controller.

### #194. Làm thế nào để cho phép tải lên nhiều file với một field duy nhất trong form Rails?
**Mức độ:** `Mid-level`

Tùy chọn multiple: true trên file_field tạo ra một field cho phép chọn nhiều file. Trong strong parameters, thuộc tính phải được khai báo dưới dạng mảng với images: []. ActiveStorage sử dụng has_many_attached để xử lý trường hợp này, lưu trữ mỗi file dưới dạng một blob riêng biệt.

### #195. Sự khác biệt chính giữa form_for (cũ) và form_with (hiện đại) là gì?
**Mức độ:** `Mid-level`

form_for tạo ra các submission HTML cổ điển theo mặc định trong khi form_with sử dụng AJAX (remote: true) theo mặc định cho đến Rails 6.1. Ngoài ra, form_for sử dụng các quy ước đặt tên khác nhau và chỉ có thể xử lý model, trong khi form_with hợp nhất việc xử lý model và URL với một cú pháp nhất quán.

### #196. Làm thế nào để hiển thị các lỗi validation của model trong form Rails?
**Mức độ:** `Mid-level`

Đối tượng model.errors chứa tất cả các lỗi validation sau khi save thất bại hoặc gọi valid?. Phương thức full_messages trả về một mảng các thông báo dễ đọc. Rails tự động thêm class field_with_errors vào các field không hợp lệ, cho phép tạo kiểu CSS cụ thể để làm nổi bật lỗi.

### #197. Làm thế nào để tạo một field ngày với các select riêng cho ngày, tháng và năm trong form Rails?
**Mức độ:** `Mid-level`

Helper f.date_select :birth_date tạo ra ba menu thả xuống riêng biệt cho ngày, tháng và năm. Rails tự động tái tạo ngày từ các tham số birth_date(1i), birth_date(2i), birth_date(3i). Các tùy chọn như start_year, end_year và order cho phép tùy chỉnh hiển thị.

### #198. Làm thế nào để tạo các radio button gắn với một thuộc tính trong form_with?
**Mức độ:** `Mid-level`

Helper f.radio_button :status, 'active' tạo ra một radio button gắn với thuộc tính :status có giá trị 'active'. Mỗi radio button trong nhóm phải có cùng tên thuộc tính nhưng giá trị khác nhau. Label liên kết sử dụng f.label :status_active để có thể nhấp được và cải thiện khả năng tiếp cận.

### #199. Làm thế nào để cấu hình accepts_nested_attributes_for nhằm cho phép xóa các bản ghi liên kết?
**Mức độ:** `Mid-level`

Tùy chọn allow_destroy: true bật khả năng xóa các bản ghi liên kết thông qua form. Một trường ẩn _destroy với giá trị '1' hoặc 'true' đánh dấu bản ghi để xóa. Trong strong parameters, :_destroy phải được cho phép một cách rõ ràng để tính năng này hoạt động.

### #200. Làm thế nào để sử dụng collection_select nhằm tạo menu thả xuống từ một collection ActiveRecord?
**Mức độ:** `Mid-level`

f.collection_select :category_id, Category.all, :id, :name tạo ra một select với các category có sẵn. Tham số thứ ba chỉ định phương thức cho giá trị của tùy chọn (id), tham số thứ tư cho văn bản hiển thị (name). Các tùy chọn bổ sung cho phép thêm prompt hoặc xử lý lựa chọn nhiều giá trị.

### #201. Làm thế nào để tự động loại bỏ các nested attributes trống trong accepts_nested_attributes_for?
**Mức độ:** `Mid-level`

Tùy chọn reject_if cho phép lọc nested attributes dựa trên một điều kiện. reject_if: :all_blank là một lối tắt tích hợp sẵn, từ chối nếu tất cả các thuộc tính (trừ _destroy) đều trống. Cũng có thể truyền vào một proc hoặc lambda tùy chỉnh như reject_if: ->(attrs) { attrs['name'].blank? } cho logic cụ thể.

### #202. Làm thế nào để cho phép các thuộc tính kiểu hash (JSON) trong strong parameters?
**Mức độ:** `Mid-level`

Đối với một thuộc tính lưu trữ một JSON hash như settings hoặc metadata, dùng cú pháp settings: {} cho phép bất kỳ khóa nào. Để giới hạn các khóa được cho phép, chỉ định rõ ràng settings: [:theme, :language]. Sự linh hoạt này hữu ích cho các cột jsonb của PostgreSQL hoặc các thuộc tính được serialize.
