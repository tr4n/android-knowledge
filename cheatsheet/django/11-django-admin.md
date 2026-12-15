# 11. Django Admin

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#213** (`Mid-level`) — Vai trò chính của lớp ModelAdmin trong Django là gì?
- **#214** (`Mid-level`) — Làm thế nào để đăng ký một model với lớp ModelAdmin tùy chỉnh của nó trong Django?
- **#215** (`Mid-level`) — Mục đích của thuộc tính list_display trong một lớp ModelAdmin là gì?
- **#216** (`Mid-level`) — Làm thế nào để thêm một cột tùy chỉnh được tính toán vào list_display?
- **#217** (`Mid-level`) — Vai trò của thuộc tính list_filter trong ModelAdmin là gì?
- **#218** (`Mid-level`) — Làm thế nào để tạo bộ lọc tùy chỉnh trong Django admin?
- **#219** (`Mid-level`) — Mục đích của thuộc tính search_fields trong ModelAdmin là gì?
- **#220** (`Mid-level`) — Sự khác biệt giữa TabularInline và StackedInline trong Django admin là gì?
- **#221** (`Mid-level`) — Làm thế nào để cấu hình một Inline để chỉnh sửa các đối tượng liên quan trong Django admin?
- **#222** (`Mid-level`) — Làm thế nào để định nghĩa một hành động tùy chỉnh trong Django admin?
- **#223** (`Mid-level`) — Thuộc tính nào được dùng để làm cho một số trường không thể chỉnh sửa trong form admin?
- **#224** (`Mid-level`) — Làm thế nào để tổ chức các trường form admin thành các phần bằng thuộc tính fieldsets?
- **#225** (`Mid-level`) — Làm thế nào để tùy chỉnh template trang danh sách trong Django admin?
- **#226** (`Mid-level`) — Làm thế nào để giới hạn các đối tượng hiển thị trong admin dựa trên người dùng đã đăng nhập?
- **#227** (`Mid-level`) — Thuộc tính nào kiểm soát thứ tự sắp xếp mặc định trong danh sách admin?
- **#228** (`Mid-level`) — Làm thế nào để thêm nút tùy chỉnh vào biểu mẫu chỉnh sửa của admin?
- **#229** (`Mid-level`) — Làm thế nào để tùy chỉnh tiêu đề và header của trang admin Django?
- **#230** (`Mid-level`) — Sử dụng thuộc tính nào để bật tự động hoàn thành trên trường ForeignKey trong admin?
- **#231** (`Mid-level`) — Làm thế nào để tạo một trang admin riêng biệt với các model khác nhau?
- **#232** (`Mid-level`) — Làm thế nào để hạn chế quyền của người dùng để họ chỉ có thể xem mà không sửa đổi trong admin?

---

## Câu hỏi & Câu trả lời nhanh

### #213. Vai trò chính của lớp ModelAdmin trong Django là gì?
**Mức độ:** `Mid-level`

ModelAdmin là lớp đại diện cho một model trong giao diện admin của Django. Nó cho phép tùy chỉnh cách một model được hiển thị và hoạt động trong admin, bao gồm các cột được hiển thị, các bộ lọc khả dụng và các action có thể thực hiện. Để sử dụng, hãy tạo một lớp con của ModelAdmin và đăng ký nó với model tương ứng.

### #214. Làm thế nào để đăng ký một model với lớp ModelAdmin tùy chỉnh của nó trong Django?
**Mức độ:** `Mid-level`

Để đăng ký một model với lớp ModelAdmin tùy chỉnh, hãy dùng admin.site.register() và truyền model cùng lớp ModelAdmin làm đối số. Một cách khác là dùng decorator @admin.register(Model) trên lớp ModelAdmin. Việc đăng ký thường được thực hiện trong file admin.py của ứng dụng.

### #215. Mục đích của thuộc tính list_display trong một lớp ModelAdmin là gì?
**Mức độ:** `Mid-level`

Thuộc tính list_display xác định những cột nào sẽ hiển thị trong giao diện danh sách đối tượng của admin. Nó nhận một tuple hoặc list gồm tên trường của model, callable, hoặc các phương thức của ModelAdmin. Theo mặc định, chỉ hiển thị biểu diễn __str__ của model. list_display cải thiện đáng kể khả năng đọc và tính dễ sử dụng của giao diện admin.

### #216. Làm thế nào để thêm một cột tùy chỉnh được tính toán vào list_display?
**Mức độ:** `Mid-level`

Để thêm một cột tùy chỉnh được tính toán, hãy định nghĩa một phương thức trong lớp ModelAdmin nhận đối tượng làm tham số và trả về giá trị cần hiển thị. Sau đó tên phương thức được thêm vào list_display. Tiêu đề cột có thể được tùy chỉnh bằng thuộc tính short_description và việc sắp xếp được bật bằng admin_order_field hoặc decorator @admin.display.

### #217. Vai trò của thuộc tính list_filter trong ModelAdmin là gì?
**Mức độ:** `Mid-level`

Thuộc tính list_filter thêm một thanh bên bộ lọc trên trang danh sách của admin. Nó nhận một danh sách tên trường mà các bộ lọc sẽ được tạo tự động. Django tạo các bộ lọc phù hợp với kiểu trường (ngày tháng, boolean, foreign key). Bạn cũng có thể tạo các bộ lọc tùy chỉnh bằng các lớp kế thừa từ SimpleListFilter.

### #218. Làm thế nào để tạo bộ lọc tùy chỉnh trong Django admin?
**Mức độ:** `Mid-level`

Để tạo bộ lọc tùy chỉnh, hãy định nghĩa một lớp kế thừa từ admin.SimpleListFilter. Lớp này phải định nghĩa các thuộc tính title và parameter_name, cùng với phương thức lookups() cho các tùy chọn lọc và phương thức queryset() để áp dụng bộ lọc. Sau đó lớp này được thêm vào list_filter. Cách tiếp cận này cho phép các bộ lọc phức tạp dựa trên các phép tính hoặc quan hệ.

### #219. Mục đích của thuộc tính search_fields trong ModelAdmin là gì?
**Mức độ:** `Mid-level`

Thuộc tính search_fields kích hoạt thanh tìm kiếm trong admin và chỉ định trường nào được truy vấn trong quá trình tìm kiếm. Tìm kiếm mặc định thực hiện icontains (không phân biệt chữ hoa chữ thường). Có thể theo các quan hệ bằng ký hiệu gạch dưới đôi (ví dụ: author__name). Các tiền tố ^ (startswith), = (exact), @ (search) cho phép thay đổi kiểu tìm kiếm.

### #220. Sự khác biệt giữa TabularInline và StackedInline trong Django admin là gì?
**Mức độ:** `Mid-level`

TabularInline hiển thị các đối tượng liên quan ở định dạng bảng gọn với một hàng cho mỗi đối tượng, lý tưởng cho các quan hệ có ít trường. StackedInline hiển thị mỗi đối tượng liên quan trong một khối dọc riêng biệt, tương tự biểu mẫu chỉnh sửa chính, phù hợp với các quan hệ có nhiều trường. Cả hai đều kế thừa từ InlineModelAdmin và cho phép chỉnh sửa các đối tượng liên quan trực tiếp từ trang cha.

### #221. Làm thế nào để cấu hình một Inline để chỉnh sửa các đối tượng liên quan trong Django admin?
**Mức độ:** `Mid-level`

Để cấu hình một Inline, hãy tạo một lớp kế thừa từ TabularInline hoặc StackedInline và định nghĩa thuộc tính model trỏ đến mô hình con. Lớp Inline này sau đó được thêm vào thuộc tính inlines của ModelAdmin cha. Các thuộc tính như extra (số biểu mẫu trống), max_num, min_num kiểm soát việc hiển thị. Mô hình con phải có một ForeignKey đến mô hình cha.

### #222. Làm thế nào để định nghĩa một hành động tùy chỉnh trong Django admin?
**Mức độ:** `Mid-level`

Để định nghĩa một hành động tùy chỉnh, hãy tạo một phương thức trong ModelAdmin nhận modeladmin, request và queryset làm tham số. Thêm tên phương thức vào thuộc tính actions. Thuộc tính short_description định nghĩa nhãn trong menu thả xuống. Bộ trang trí @admin.action cho phép định nghĩa description và permissions cùng một lúc. Hành động có thể sửa đổi các đối tượng đã chọn hoặc trả về một HttpResponse.

### #223. Thuộc tính nào được dùng để làm cho một số trường không thể chỉnh sửa trong form admin?
**Mức độ:** `Mid-level`

Thuộc tính readonly_fields làm cho các trường không thể chỉnh sửa trong form chỉnh sửa của admin. Các trường được liệt kê sẽ hiển thị nhưng người dùng không thể sửa đổi. Thuộc tính này có thể chứa tên trường của model hoặc các phương thức ModelAdmin trả về giá trị để hiển thị. Nó hữu ích cho các trường tự động sinh ra như ngày tạo.

### #224. Làm thế nào để tổ chức các trường form admin thành các phần bằng thuộc tính fieldsets?
**Mức độ:** `Mid-level`

Thuộc tính fieldsets tổ chức các trường form thành các phần có tên. Nó nhận một danh sách các tuple (tên, tùy chọn) trong đó tùy chọn là một dictionary với khóa 'fields' chứa các trường của phần đó. Các tùy chọn như 'classes' (css), 'description' cho phép tùy chỉnh từng phần. Một phần có thể được thu gọn với 'collapse' trong classes.

### #225. Làm thế nào để tùy chỉnh template trang danh sách trong Django admin?
**Mức độ:** `Mid-level`

Để tùy chỉnh template trang danh sách, hãy định nghĩa thuộc tính change_list_template trong ModelAdmin với đường dẫn template tùy chỉnh. Template thường nên kế thừa admin/change_list.html để thừa hưởng hành vi cơ bản. Cũng có thể ghi đè các template toàn cục bằng cách đặt chúng trong templates/admin/app/model/. Các thuộc tính khác như change_form_template tồn tại cho các trang khác.

### #226. Làm thế nào để giới hạn các đối tượng hiển thị trong admin dựa trên người dùng đã đăng nhập?
**Mức độ:** `Mid-level`

Để giới hạn các đối tượng hiển thị, hãy ghi đè phương thức get_queryset() của ModelAdmin. Phương thức này nhận request và có thể lọc queryset dựa trên request.user. Ví dụ, chỉ hiển thị các đối tượng do người dùng hiện tại tạo ra hoặc những đối tượng thuộc phòng ban của họ. Cách tiếp cận này cho phép quản lý quyền truy cập dữ liệu chi tiết dựa trên hồ sơ người dùng.

### #227. Thuộc tính nào kiểm soát thứ tự sắp xếp mặc định trong danh sách admin?
**Mức độ:** `Mid-level`

Thuộc tính ordering trong ModelAdmin xác định thứ tự sắp xếp mặc định của danh sách. Nó nhận một danh sách tên trường, với tiền tố '-' để sắp xếp giảm dần. Thuộc tính này ghi đè ordering được định nghĩa trong Meta của model chỉ dành cho admin. Nếu không được định nghĩa, ordering của model hoặc thứ tự khóa chính sẽ được sử dụng.

### #228. Làm thế nào để thêm nút tùy chỉnh vào biểu mẫu chỉnh sửa của admin?
**Mức độ:** `Mid-level`

Để thêm nút tùy chỉnh, ghi đè template change_form.html và thêm nút vào khối submit_row. Sau đó ghi đè phương thức response_change() hoặc response_add() của ModelAdmin để xử lý hành động của nút thông qua request.POST. Gói django-admin-tools cũng có thể được sử dụng cho các tùy chỉnh giao diện nâng cao hơn.

### #229. Làm thế nào để tùy chỉnh tiêu đề và header của trang admin Django?
**Mức độ:** `Mid-level`

Để tùy chỉnh tiêu đề và header của trang admin, hãy sửa đổi các thuộc tính site_header, site_title và index_title của đối tượng admin.site. Những sửa đổi này thường được thực hiện trong file admin.py hoặc urls.py của dự án. site_header xuất hiện ở đầu mỗi trang, site_title trong thẻ title của trình duyệt và index_title trên trang chủ của admin.

### #230. Sử dụng thuộc tính nào để bật tự động hoàn thành trên trường ForeignKey trong admin?
**Mức độ:** `Mid-level`

Thuộc tính autocomplete_fields cho phép bật tự động hoàn thành AJAX trên các trường ForeignKey và ManyToManyField. Để hoạt động, ModelAdmin của model được tham chiếu phải định nghĩa search_fields. Tự động hoàn thành thay thế widget select mặc định bằng một trường tìm kiếm động, cải thiện trải nghiệm người dùng đối với các mối quan hệ có nhiều lựa chọn.

### #231. Làm thế nào để tạo một trang admin riêng biệt với các model khác nhau?
**Mức độ:** `Mid-level`

Để tạo một trang admin riêng biệt, hãy khởi tạo một lớp AdminSite mới với name duy nhất. Đăng ký các model mong muốn trên instance này bằng register(). Sau đó thêm các URL của trang này vào urls.py với một tiền tố riêng. Cách tiếp cận này cho phép có nhiều giao diện admin với các model, quyền và kiểu dáng khác nhau, hữu ích để tách admin chính và back-office.

### #232. Làm thế nào để hạn chế quyền của người dùng để họ chỉ có thể xem mà không sửa đổi trong admin?
**Mức độ:** `Mid-level`

Để hạn chế người dùng chỉ xem, hãy ghi đè các phương thức has_add_permission(), has_change_permission() và has_delete_permission() trong ModelAdmin để trả về False. Ngoài ra, Django 2.1+ cung cấp has_view_permission() và quyền view_modelname. Các phương thức này nhận request và tùy chọn đối tượng, cho phép hạn chế có điều kiện dựa trên người dùng hoặc đối tượng.
