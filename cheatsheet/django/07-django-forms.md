# 07. Django Forms

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#126** (`Mid-level`) — Lớp cơ sở nào nên được dùng để tạo một Django form đơn giản (không gắn với model)?
- **#127** (`Mid-level`) — Làm thế nào để truy cập dữ liệu đã được validate của một Django form sau khi gọi is_valid()?
- **#128** (`Mid-level`) — Trong một ModelForm, thuộc tính nào của lớp Meta chỉ định model cần dùng?
- **#129** (`Mid-level`) — Phương thức nào validate một field cụ thể trong Django form?
- **#130** (`Mid-level`) — Phương thức nào nên được dùng để validate nhiều field phụ thuộc lẫn nhau trong Django form?
- **#131** (`Mid-level`) — Làm thế nào để raise một lỗi validation trong phương thức clean() của Django form?
- **#132** (`Mid-level`) — Thuộc tính nào của lớp Meta trong ModelForm bao gồm tất cả các field của model?
- **#133** (`Mid-level`) — Làm thế nào để tùy chỉnh widget của một field trong Django ModelForm?
- **#134** (`Mid-level`) — Formset trong Django là gì?
- **#135** (`Mid-level`) — Hàm nào nên được dùng để tạo một formset từ một ModelForm?
- **#136** (`Mid-level`) — Làm thế nào để thêm một custom validator có thể tái sử dụng vào một field của Django form?
- **#137** (`Mid-level`) — Widget Django nào nên được dùng để hiển thị một field chọn nhiều với checkbox?
- **#138** (`Mid-level`) — Làm thế nào để biến một field của Django form thành tùy chọn (không bắt buộc)?
- **#139** (`Mid-level`) — Trong một ModelForm, làm thế nào để lưu form mà không commit ngay vào cơ sở dữ liệu?
- **#140** (`Mid-level`) — Mục đích của thuộc tính labels trong lớp Meta của một ModelForm là gì?
- **#141** (`Mid-level`) — django-crispy-forms là gì và lợi thế chính của nó là gì?
- **#142** (`Mid-level`) — Làm thế nào để thêm một lỗi vào một field cụ thể trong phương thức clean() của form?
- **#143** (`Mid-level`) — Tham số nào của formset_factory cho phép thêm các form trống bổ sung?
- **#144** (`Mid-level`) — Làm thế nào để điền sẵn một Django form với dữ liệu ban đầu khi tạo nó?
- **#145** (`Mid-level`) — Thứ tự thực thi validation trong một Django form là gì?
- **#146** (`Mid-level`) — Làm thế nào để xử lý việc upload tệp trong một Django form?
- **#147** (`Mid-level`) — Lợi thế chính của việc sử dụng InlineFormSet trong Django admin là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #126. Lớp cơ sở nào nên được dùng để tạo một Django form đơn giản (không gắn với model)?
**Mức độ:** `Mid-level`

Lớp forms.Form là lớp cơ sở để tạo các Django form độc lập với mọi model. Nó cho phép định nghĩa thủ công từng field với kiểu và validator của nó. ModelForm chỉ được dùng khi muốn gắn form trực tiếp với một Django model đã tồn tại.

### #127. Làm thế nào để truy cập dữ liệu đã được validate của một Django form sau khi gọi is_valid()?
**Mức độ:** `Mid-level`

Thuộc tính cleaned_data là một dictionary chứa dữ liệu form sau khi validate và làm sạch. Nó chỉ khả dụng sau khi gọi is_valid() thành công. Các giá trị được chuyển đổi sang kiểu Python phù hợp (ví dụ, chuỗi date trở thành đối tượng datetime.date).

### #128. Trong một ModelForm, thuộc tính nào của lớp Meta chỉ định model cần dùng?
**Mức độ:** `Mid-level`

Thuộc tính model trong lớp Meta của một ModelForm xác định Django model mà form sẽ dựa vào. Django tự động tạo các field của form tương ứng với các field của model được chỉ định. Sau đó các thuộc tính fields hoặc exclude kiểm soát những field nào được bao gồm.

### #129. Phương thức nào validate một field cụ thể trong Django form?
**Mức độ:** `Mid-level`

Phương thức clean_<fieldname>() validate một field cụ thể sau khi validation cơ bản của nó vượt qua. Nó phải trả về giá trị đã làm sạch hoặc raise một ValidationError. Ví dụ, clean_email() để validate field email. Phương thức này có quyền truy cập self.cleaned_data cho các field đã được validate.

### #130. Phương thức nào nên được dùng để validate nhiều field phụ thuộc lẫn nhau trong Django form?
**Mức độ:** `Mid-level`

Phương thức clean() được gọi sau tất cả các phương thức clean_<fieldname>() và cho phép validate mối quan hệ giữa các field. Ví dụ, kiểm tra password và password_confirm có giống nhau không. Nó phải trả về self.cleaned_data sau khi validate hoặc raise một ValidationError cho các lỗi tổng thể.

### #131. Làm thế nào để raise một lỗi validation trong phương thức clean() của Django form?
**Mức độ:** `Mid-level`

Để báo hiệu một lỗi validation, hãy raise forms.ValidationError với một thông báo giải thích. Ngoại lệ này được framework bắt và lỗi tự động được thêm vào các lỗi của form. Thông báo có thể là một chuỗi hoặc một danh sách các thông báo cho nhiều lỗi.

### #132. Thuộc tính nào của lớp Meta trong ModelForm bao gồm tất cả các field của model?
**Mức độ:** `Mid-level`

Thuộc tính fields = '__all__' trong lớp Meta tự động bao gồm tất cả các field của model trong form. Tuy nhiên, cách tiếp cận này không được khuyến nghị trong môi trường production vì nó có thể làm lộ các field nhạy cảm. Nên liệt kê rõ ràng các field được phép để tránh lỗ hổng bảo mật.

### #133. Làm thế nào để tùy chỉnh widget của một field trong Django ModelForm?
**Mức độ:** `Mid-level`

Thuộc tính widgets trong lớp Meta cho phép gán các widget tùy chỉnh cho từng field thông qua một dictionary. Ví dụ, widgets = {'description': forms.Textarea(attrs={'rows': 4})} thay thế widget mặc định. Các thuộc tính HTML có thể được truyền qua tham số attrs của widget.

### #134. Formset trong Django là gì?
**Mức độ:** `Mid-level`

Formset là một lớp trừu tượng để quản lý nhiều instance của cùng một form trên một trang duy nhất. Nó hữu ích để chỉnh sửa nhiều đối tượng cùng lúc, như một danh sách bài viết. Django cung cấp formset_factory() cho Form và modelformset_factory() cho ModelForm.

### #135. Hàm nào nên được dùng để tạo một formset từ một ModelForm?
**Mức độ:** `Mid-level`

Hàm modelformset_factory() tạo một formset từ một Django model, cho phép chỉnh sửa nhiều instance của model cùng lúc. Nó nhận model làm đối số đầu tiên và các tùy chọn như extra (số form trống) hoặc can_delete (cho phép xóa).

### #136. Làm thế nào để thêm một custom validator có thể tái sử dụng vào một field của Django form?
**Mức độ:** `Mid-level`

Một custom validator là một hàm nhận một giá trị và raise ValidationError nếu không hợp lệ. Nó được thêm vào qua tham số validators của field. Ví dụ: email = forms.EmailField(validators=[validate_company_email]). Validator có thể tái sử dụng giữa các form và model.

### #137. Widget Django nào nên được dùng để hiển thị một field chọn nhiều với checkbox?
**Mức độ:** `Mid-level`

Widget CheckboxSelectMultiple hiển thị mỗi tùy chọn dưới dạng checkbox, cho phép chọn nhiều. Nó thường được dùng với MultipleChoiceField hoặc ModelMultipleChoiceField. SelectMultiple hiển thị một danh sách thả xuống tiêu chuẩn với khả năng chọn nhiều bằng Ctrl+click.

### #138. Làm thế nào để biến một field của Django form thành tùy chọn (không bắt buộc)?
**Mức độ:** `Mid-level`

Theo mặc định, tất cả các field Django đều bắt buộc (required=True). Để biến một field thành tùy chọn, truyền required=False khi khai báo nó. Field sau đó sẽ chấp nhận giá trị rỗng và validation sẽ vượt qua mà không lỗi nếu không có giá trị nào được cung cấp.

### #139. Trong một ModelForm, làm thế nào để lưu form mà không commit ngay vào cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Gọi form.save(commit=False) trả về một instance của model chưa được lưu vào cơ sở dữ liệu. Điều này cho phép sửa đổi đối tượng trước khi lưu thủ công bằng instance.save(). Nó hữu ích để thêm các field được tính toán hoặc quan hệ ForeignKey trước khi lưu cuối cùng.

### #140. Mục đích của thuộc tính labels trong lớp Meta của một ModelForm là gì?
**Mức độ:** `Mid-level`

Thuộc tính labels cho phép tùy chỉnh các nhãn hiển thị cho từng field của form thông qua một dictionary. Ví dụ, labels = {'first_name': 'Tên'} thay thế nhãn mặc định được tạo từ tên field. Điều này cải thiện khả năng tiếp cận và bản địa hóa.

### #141. django-crispy-forms là gì và lợi thế chính của nó là gì?
**Mức độ:** `Mid-level`

Django-crispy-forms là một thư viện bên thứ ba cho phép kiểm soát việc render Django form theo cách lập trình. Lợi thế chính của nó là tích hợp dễ dàng với các framework CSS như Bootstrap hoặc Tailwind, cho phép tạo các form được tạo kiểu mà không cần viết HTML trong template.

### #142. Làm thế nào để thêm một lỗi vào một field cụ thể trong phương thức clean() của form?
**Mức độ:** `Mid-level`

Phương thức self.add_error(field_name, error) cho phép liên kết một lỗi với một field cụ thể từ clean(). Đối số đầu tiên là tên field (hoặc None cho lỗi toàn cục), đối số thứ hai là thông báo hoặc một ValidationError. Điều này hiển thị lỗi đúng vị trí trong template.

### #143. Tham số nào của formset_factory cho phép thêm các form trống bổ sung?
**Mức độ:** `Mid-level`

Tham số extra xác định số form trống cần hiển thị ngoài dữ liệu hiện có. Theo mặc định, extra=1 thêm một form trống. Đặt extra=0 chỉ hiển thị các form có dữ liệu hiện có. max_num giới hạn tổng số form được phép.

### #144. Làm thế nào để điền sẵn một Django form với dữ liệu ban đầu khi tạo nó?
**Mức độ:** `Mid-level`

Tham số initial nhận một dictionary các giá trị ban đầu khi khởi tạo form. Ví dụ: form = ContactForm(initial={'subject': 'Xin chào'}). Các giá trị này xuất hiện trong các field nhưng không được coi là dữ liệu đã gửi cho đến khi người dùng xác nhận.

### #145. Thứ tự thực thi validation trong một Django form là gì?
**Mức độ:** `Mid-level`

Django đầu tiên thực thi to_python() để chuyển đổi giá trị, sau đó validate() cho validation cơ bản của kiểu field, tiếp theo run_validators() cho các custom validator, rồi clean_<fieldname>() cho từng field, và cuối cùng clean() cho validation toàn cục liên field.

### #146. Làm thế nào để xử lý việc upload tệp trong một Django form?
**Mức độ:** `Mid-level`

Để xử lý tệp, form phải sử dụng FileField hoặc ImageField, và view phải truyền request.FILES cho constructor của form bên cạnh request.POST. Template HTML phải có enctype='multipart/form-data' trên thẻ form để cho phép gửi tệp nhị phân.

### #147. Lợi thế chính của việc sử dụng InlineFormSet trong Django admin là gì?
**Mức độ:** `Mid-level`

InlineFormSet cho phép chỉnh sửa các đối tượng liên quan qua ForeignKey trực tiếp trên trang chỉnh sửa của đối tượng cha trong admin. Ví dụ, chỉnh sửa OrderItems trực tiếp trên trang Order. Điều này tránh việc điều hướng giữa nhiều trang và cải thiện trải nghiệm người dùng cho các quan hệ cha-con.
