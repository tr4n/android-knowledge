# 04. Models Django - Cơ bản

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#66** (`Junior`) — Model trong Django là gì?
- **#67** (`Junior`) — Nên dùng lớp cơ sở nào để tạo một Model Django?
- **#68** (`Junior`) — Nên dùng kiểu field nào để lưu một chuỗi có độ dài giới hạn?
- **#69** (`Junior`) — Sự khác biệt giữa tùy chọn null và blank trong một field Django là gì?
- **#70** (`Junior`) — Làm thế nào để định nghĩa giá trị mặc định cho một field của Model?
- **#71** (`Junior`) — Nên dùng field nào để lưu văn bản dài không giới hạn ký tự?
- **#72** (`Junior`) — Phương thức __str__ trong một Model Django dùng để làm gì?
- **#73** (`Junior`) — Lớp Meta trong một Model Django dùng để làm gì?
- **#74** (`Junior`) — Làm thế nào để định nghĩa thứ tự sắp xếp mặc định cho các đối tượng của một Model?
- **#75** (`Junior`) — Nên chạy lệnh nào để tạo các tệp migration sau khi sửa đổi một Model?
- **#76** (`Junior`) — Lệnh nào áp dụng các migration vào cơ sở dữ liệu?
- **#77** (`Junior`) — Làm thế nào để lấy tất cả các đối tượng của một Model bằng QuerySet?
- **#78** (`Junior`) — Làm thế nào để lọc các đối tượng Model theo một điều kiện?
- **#79** (`Junior`) — Sự khác biệt giữa get() và filter() trong một QuerySet là gì?
- **#80** (`Junior`) — Làm thế nào để loại trừ các đối tượng khỏi QuerySet theo một điều kiện?
- **#81** (`Junior`) — Nên dùng trường nào để tạo quan hệ nhiều-một (Many-to-One)?
- **#82** (`Junior`) — Vai trò của tham số on_delete trong một ForeignKey là gì?
- **#83** (`Junior`) — Làm thế nào để lưu một đối tượng Model vào cơ sở dữ liệu?
- **#84** (`Junior`) — Mục đích của phương thức clean() trong một Model Django là gì?
- **#85** (`Junior`) — Làm thế nào để tạo một chỉ mục cơ sở dữ liệu trên một trường Model?
- **#86** (`Junior`) — Trường Django nào tự động thêm khóa chính tự tăng nếu không có khóa nào được định nghĩa?
- **#87** (`Junior`) — Làm thế nào để hoàn tác một migration đã được áp dụng vào cơ sở dữ liệu?

---

## Câu hỏi & Câu trả lời nhanh

### #66. Model trong Django là gì?
**Mức độ:** `Junior`

Model trong Django là một lớp Python đại diện cho một bảng trong cơ sở dữ liệu. Mỗi thuộc tính của Model tương ứng với một cột trong bảng. Django sử dụng ORM (Object-Relational Mapping) để tự động chuyển các thao tác trên đối tượng Python thành câu lệnh SQL, cho phép thao tác với cơ sở dữ liệu mà không cần viết SQL trực tiếp.

### #67. Nên dùng lớp cơ sở nào để tạo một Model Django?
**Mức độ:** `Junior`

Tất cả các Model Django phải kế thừa từ django.db.models.Model. Lớp cơ sở này cung cấp toàn bộ chức năng cần thiết để tương tác với cơ sở dữ liệu: tạo bảng, truy vấn, lưu, xóa, v.v. Nếu không kế thừa lớp này, Django sẽ không nhận diện lớp đó là một Model.

### #68. Nên dùng kiểu field nào để lưu một chuỗi có độ dài giới hạn?
**Mức độ:** `Junior`

CharField được dùng để lưu các chuỗi ngắn đến trung bình với độ dài tối đa được định nghĩa qua max_length. Tham số này là bắt buộc đối với CharField. Đối với văn bản dài hơn không giới hạn kích thước, nên dùng TextField vì nó không có giới hạn độ dài.

### #69. Sự khác biệt giữa tùy chọn null và blank trong một field Django là gì?
**Mức độ:** `Junior`

null=True cho phép cột lưu NULL trong cơ sở dữ liệu, trong khi blank=True cho phép field để trống khi kiểm tra hợp lệ form. Hai tùy chọn này độc lập với nhau: null liên quan đến cơ sở dữ liệu, blank liên quan đến việc kiểm tra hợp lệ. Đối với field văn bản, thường nên dùng blank=True mà không dùng null=True, vì Django lưu chuỗi rỗng thay vì NULL.

### #70. Làm thế nào để định nghĩa giá trị mặc định cho một field của Model?
**Mức độ:** `Junior`

Tùy chọn default cho phép chỉ định giá trị mặc định cho một field. Giá trị này có thể là một hằng số hoặc một hàm callable (không có dấu ngoặc). Việc dùng hàm rất quan trọng đối với các giá trị có thể thay đổi như list hoặc các giá trị động như ngày hiện tại với timezone.now.

### #71. Nên dùng field nào để lưu văn bản dài không giới hạn ký tự?
**Mức độ:** `Junior`

TextField được thiết kế để lưu trữ văn bản dài không giới hạn kích thước. Khác với CharField vốn yêu cầu max_length, TextField không có giới hạn độ dài và thường tương ứng với kiểu TEXT trong cơ sở dữ liệu. Nó lý tưởng cho phần mô tả, nội dung bài viết, hoặc bất kỳ văn bản có độ dài thay đổi nào.

### #72. Phương thức __str__ trong một Model Django dùng để làm gì?
**Mức độ:** `Junior`

Phương thức __str__ trả về một biểu diễn văn bản dễ đọc của instance Model. Nó được dùng trong giao diện quản trị Django, trong log, và bất cứ nơi nào đối tượng cần được hiển thị dưới dạng chuỗi. Nếu không có phương thức này, Django hiển thị một biểu diễn chung chung và không hữu ích như 'Article object (1)'.

### #73. Lớp Meta trong một Model Django dùng để làm gì?
**Mức độ:** `Junior`

Lớp Meta là một lớp nội bộ chứa metadata của Model: ordering (sắp xếp mặc định), verbose_name (tên dễ đọc), db_table (tên bảng), indexes (chỉ mục cơ sở dữ liệu), constraints, unique_together, v.v. Các tùy chọn này cấu hình hành vi của Model mà không ảnh hưởng đến các field của nó.

### #74. Làm thế nào để định nghĩa thứ tự sắp xếp mặc định cho các đối tượng của một Model?
**Mức độ:** `Junior`

Tùy chọn ordering trong lớp Meta định nghĩa cách sắp xếp mặc định cho các QuerySet. Nó nhận một danh sách tên field. Dấu gạch ngang (-) trước tên cho biết thứ tự giảm dần. Ví dụ, ordering = ['-created_at', 'name'] sắp xếp trước theo ngày tạo giảm dần, sau đó theo tên tăng dần.

### #75. Nên chạy lệnh nào để tạo các tệp migration sau khi sửa đổi một Model?
**Mức độ:** `Junior`

Lệnh python manage.py makemigrations phân tích các Models và tạo ra các tệp migration mô tả những thay đổi cần áp dụng vào cơ sở dữ liệu. Các tệp này được quản lý phiên bản và cho phép theo dõi sự thay đổi của schema. Lệnh migrate sau đó áp dụng các migration này vào cơ sở dữ liệu.

### #76. Lệnh nào áp dụng các migration vào cơ sở dữ liệu?
**Mức độ:** `Junior`

Lệnh python manage.py migrate thực thi các migration đang chờ và cập nhật schema cơ sở dữ liệu. Django theo dõi các migration đã áp dụng trong bảng django_migrations. Có thể migrate một ứng dụng cụ thể bằng python manage.py migrate app_name.

### #77. Làm thế nào để lấy tất cả các đối tượng của một Model bằng QuerySet?
**Mức độ:** `Junior`

Model.objects.all() trả về một QuerySet chứa tất cả các bản ghi từ bảng. QuerySet là lazy, nghĩa là câu truy vấn SQL chỉ được thực thi khi dữ liệu thực sự được truy cập (lặp, slicing, chuyển thành list). Điều này cho phép nối chuỗi các bộ lọc trước khi thực thi.

### #78. Làm thế nào để lọc các đối tượng Model theo một điều kiện?
**Mức độ:** `Junior`

Phương thức filter() trả về một QuerySet chỉ chứa các đối tượng khớp với tiêu chí được chỉ định. Các tiêu chí sử dụng lookups như exact, contains, gt, lt, v.v. Ví dụ, Article.objects.filter(status='published') trả về tất cả các bài viết đã xuất bản. Nhiều điều kiện được kết hợp bằng AND.

### #79. Sự khác biệt giữa get() và filter() trong một QuerySet là gì?
**Mức độ:** `Junior`

filter() luôn trả về một QuerySet (kể cả khi rỗng), trong khi get() trả về một đối tượng duy nhất. get() sẽ ném DoesNotExist nếu không có đối tượng nào khớp và MultipleObjectsReturned nếu nhiều đối tượng khớp. Chỉ sử dụng get() khi chắc chắn tồn tại đúng một kết quả, ví dụ khi truy xuất theo khóa chính.

### #80. Làm thế nào để loại trừ các đối tượng khỏi QuerySet theo một điều kiện?
**Mức độ:** `Junior`

Phương thức exclude() ngược lại với filter(): nó trả về một QuerySet chứa tất cả các đối tượng KHÔNG khớp với tiêu chí được chỉ định. Ví dụ, Article.objects.exclude(status='draft') trả về tất cả các bài viết không phải là bản nháp. Các phương thức có thể được nối chuỗi với nhau.

### #81. Nên dùng trường nào để tạo quan hệ nhiều-một (Many-to-One)?
**Mức độ:** `Junior`

ForeignKey tạo ra một quan hệ nhiều-một, trong đó nhiều đối tượng của Model hiện tại có thể được liên kết với một đối tượng duy nhất của Model được tham chiếu. Tham số on_delete là bắt buộc và xác định hành vi khi đối tượng được tham chiếu bị xóa (CASCADE, PROTECT, SET_NULL, v.v.).

### #82. Vai trò của tham số on_delete trong một ForeignKey là gì?
**Mức độ:** `Junior`

on_delete định nghĩa hành vi khi đối tượng được tham chiếu bị xóa. CASCADE cũng xóa các đối tượng liên kết, PROTECT ngăn việc xóa, SET_NULL đặt FK thành NULL (cần null=True), SET_DEFAULT dùng giá trị mặc định, DO_NOTHING không làm gì (rủi ro toàn vẹn). Tham số này bắt buộc kể từ Django 2.0.

### #83. Làm thế nào để lưu một đối tượng Model vào cơ sở dữ liệu?
**Mức độ:** `Junior`

Phương thức save() lưu trữ đối tượng vào cơ sở dữ liệu. Nếu đối tượng không có khóa chính, một INSERT được thực hiện. Ngược lại, một UPDATE được thực thi. Có thể ghi đè save() để thêm logic nghiệp vụ, nhưng phải luôn gọi super().save() để thực hiện việc lưu thực tế.

### #84. Mục đích của phương thức clean() trong một Model Django là gì?
**Mức độ:** `Junior`

Phương thức clean() cho phép thực hiện kiểm tra tùy chỉnh ở cấp Model, bao gồm các kiểm tra liên quan đến nhiều trường. Nó được gọi tự động bởi full_clean() nhưng không bởi save(). Để kiểm tra trước khi lưu, phải gọi full_clean() một cách rõ ràng hoặc ghi đè save() để gọi nó.

### #85. Làm thế nào để tạo một chỉ mục cơ sở dữ liệu trên một trường Model?
**Mức độ:** `Junior`

Có hai phương pháp chính: dùng db_index=True trên trường cho một chỉ mục đơn giản, hoặc định nghĩa một danh sách indexes trong Meta.indexes cho các chỉ mục tổng hợp hoặc với các tùy chọn nâng cao. Chỉ mục cải thiện hiệu suất truy vấn đọc nhưng có thể làm chậm các thao tác ghi.

### #86. Trường Django nào tự động thêm khóa chính tự tăng nếu không có khóa nào được định nghĩa?
**Mức độ:** `Junior`

Theo mặc định, Django tự động thêm một trường id kiểu AutoField (hoặc BigAutoField tùy theo cấu hình) làm khóa chính nếu không có trường nào với primary_key=True được định nghĩa. Hành vi này có thể được thay đổi qua DEFAULT_AUTO_FIELD trong settings.py hoặc bằng cách định nghĩa rõ ràng một trường với primary_key=True.

### #87. Làm thế nào để hoàn tác một migration đã được áp dụng vào cơ sở dữ liệu?
**Mức độ:** `Junior`

Lệnh python manage.py migrate app_name migration_number cho phép quay lại trạng thái trước đó. Để hoàn tác tất cả migration của một app, dùng migrate app_name zero. Django thực thi các thao tác ngược được định nghĩa trong migration. Nên kiểm thử các rollback trước khi thực thi trên môi trường production.
