# 06. Biểu mẫu Symfony

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#111** (`Junior`) — Lớp cơ sở nào cần được kế thừa để tạo một kiểu form tùy chỉnh trong Symfony?
- **#112** (`Junior`) — Nên dùng phương thức nào trong một FormType để thêm các trường vào form?
- **#113** (`Junior`) — Làm thế nào để xử lý việc gửi form trong một controller Symfony?
- **#114** (`Junior`) — Tùy chọn nào liên kết một form với một lớp entity trong configureOptions()?
- **#115** (`Junior`) — Làm thế nào để lấy dữ liệu đã gửi từ một form đã được validation?
- **#116** (`Junior`) — Nên dùng kiểu trường nào để hiển thị một danh sách thả xuống gồm các lựa chọn được định nghĩa trước?
- **#117** (`Junior`) — Nên dùng loại field nào để chọn một entity Doctrine trong form?
- **#118** (`Junior`) — Làm thế nào để bật bảo vệ CSRF trên một form Symfony?
- **#119** (`Junior`) — Nên dùng loại field nào cho một field tải lên tệp?
- **#120** (`Junior`) — Tùy chọn 'mapped' => false trên một field form dùng để làm gì?
- **#121** (`Junior`) — Làm thế nào để thêm một constraint xác thực trực tiếp lên một field form?
- **#122** (`Junior`) — Phương thức nào cần được triển khai để định nghĩa kiểu cha của một kiểu form tùy chỉnh?
- **#123** (`Junior`) — Vai trò của Data Transformer trong hệ thống form của Symfony là gì?
- **#124** (`Junior`) — Data Transformer phải triển khai những phương thức nào?
- **#125** (`Junior`) — Làm thế nào để thêm một Data Transformer vào một field của form?
- **#126** (`Junior`) — Sự kiện form nào cho phép sửa đổi cấu trúc form dựa trên dữ liệu ban đầu?
- **#127** (`Junior`) — Sự kiện nào nên được sử dụng để sửa đổi dữ liệu đã gửi trước khi xác thực?
- **#128** (`Junior`) — Làm thế nào để tạo một form với các trường lồng nhau đại diện cho một tập hợp các đối tượng?
- **#129** (`Junior`) — Làm thế nào để render một form trong template Twig một cách đơn giản?
- **#130** (`Junior`) — Nên sử dụng hàm Twig nào để hiển thị lỗi xác thực cho một trường cụ thể?
- **#131** (`Junior`) — Nên sử dụng ràng buộc nào để xác thực một tệp đã tải lên với các giới hạn về kích thước và loại MIME?
- **#132** (`Junior`) — Làm thế nào để tùy chỉnh thông báo lỗi hiển thị khi một Data Transformer thất bại?

---

## Câu hỏi & Câu trả lời nhanh

### #111. Lớp cơ sở nào cần được kế thừa để tạo một kiểu form tùy chỉnh trong Symfony?
**Mức độ:** `Junior`

AbstractType là lớp cơ sở mà tất cả các kiểu form Symfony phải kế thừa. Nó cung cấp phương thức buildForm() để cấu hình các trường và configureOptions() để định nghĩa các tùy chọn form như data_class. Cách tiếp cận hướng đối tượng này cho phép tái sử dụng form trên nhiều controller.

### #112. Nên dùng phương thức nào trong một FormType để thêm các trường vào form?
**Mức độ:** `Junior`

Phương thức buildForm() nhận một FormBuilderInterface cho phép thêm các trường thông qua phương thức add(). Phương thức này được gọi tự động khi form được tạo và cho phép định nghĩa tất cả các trường cùng với kiểu và tùy chọn tương ứng của chúng.

### #113. Làm thế nào để xử lý việc gửi form trong một controller Symfony?
**Mức độ:** `Junior`

Phương thức handleRequest() đọc dữ liệu từ request HTTP và gắn nó vào form. Sau đó, isSubmitted() kiểm tra xem form đã được gửi hay chưa và isValid() xác minh rằng dữ liệu đáp ứng các ràng buộc validation. Mẫu này là chuẩn cho tất cả các form Symfony.

### #114. Tùy chọn nào liên kết một form với một lớp entity trong configureOptions()?
**Mức độ:** `Junior`

Tùy chọn data_class cho form biết lớp nào sẽ được sử dụng để tạo đối tượng dữ liệu. Khi một form được gửi với tùy chọn này, getData() trả về một instance của lớp đó với các thuộc tính được điền tự động theo các trường của form.

### #115. Làm thế nào để lấy dữ liệu đã gửi từ một form đã được validation?
**Mức độ:** `Junior`

Phương thức getData() trả về dữ liệu của form. Nếu data_class được định nghĩa, nó trả về một instance của lớp đó được điền bằng các giá trị đã gửi. Nếu không, nó trả về một mảng kết hợp với tên các trường làm khóa và giá trị của chúng.

### #116. Nên dùng kiểu trường nào để hiển thị một danh sách thả xuống gồm các lựa chọn được định nghĩa trước?
**Mức độ:** `Junior`

ChoiceType là kiểu trường dành cho danh sách lựa chọn. Nó có thể render các widget HTML khác nhau (select, radio buttons, checkboxes) tùy thuộc vào các tùy chọn expanded và multiple. Các lựa chọn được định nghĩa thông qua tùy chọn choices dưới dạng một mảng kết hợp label => giá trị.

### #117. Nên dùng loại field nào để chọn một entity Doctrine trong form?
**Mức độ:** `Junior`

EntityType mở rộng ChoiceType và cho phép chọn các entity Doctrine. Nó yêu cầu tùy chọn class để chỉ định entity và có thể dùng choice_label để tùy chỉnh hiển thị. Các entity được tải tự động từ cơ sở dữ liệu.

### #118. Làm thế nào để bật bảo vệ CSRF trên một form Symfony?
**Mức độ:** `Junior`

Bảo vệ CSRF được bật mặc định trong Symfony cho tất cả các form. Một token duy nhất được tạo ra và xác thực tự động khi gửi. Để tắt nó (không khuyến nghị), đặt csrf_protection thành false trong configureOptions().

### #119. Nên dùng loại field nào cho một field tải lên tệp?
**Mức độ:** `Junior`

FileType tạo một field input loại file để tải lên. Sau khi gửi, field này chứa một đối tượng UploadedFile. Tùy chọn mapped đặt thành false thường được dùng vì tệp cần xử lý đặc biệt trước khi được lưu trên entity.

### #120. Tùy chọn 'mapped' => false trên một field form dùng để làm gì?
**Mức độ:** `Junior`

Tùy chọn mapped đặt thành false cho biết field không được liên kết với một thuộc tính của đối tượng dữ liệu. Điều này hữu ích cho các field như tệp hoặc checkbox chấp nhận điều khoản, vốn cần xử lý thủ công và không nên được lưu trực tiếp trên entity.

### #121. Làm thế nào để thêm một constraint xác thực trực tiếp lên một field form?
**Mức độ:** `Junior`

Tùy chọn constraints cho phép thêm các constraint xác thực trên một field cụ thể. Điều này đặc biệt hữu ích cho các field không được ánh xạ vốn không thể dùng các thuộc tính xác thực được định nghĩa trên entity. Các constraint là các instance của các lớp trong namespace Validator.

### #122. Phương thức nào cần được triển khai để định nghĩa kiểu cha của một kiểu form tùy chỉnh?
**Mức độ:** `Junior`

Phương thức getParent() định nghĩa kiểu field nào sẽ được mở rộng. Ví dụ, một ShippingType có thể mở rộng ChoiceType để kế thừa hành vi và các option của nó. Nếu không được định nghĩa, kiểu này mặc định mở rộng TextType.

### #123. Vai trò của Data Transformer trong hệ thống form của Symfony là gì?
**Mức độ:** `Junior`

Data Transformer chuyển đổi dữ liệu giữa định dạng model (entity) và định dạng view (form HTML). Ví dụ, biến đổi một đối tượng DateTime thành chuỗi để hiển thị, hoặc chuyển một ID số thành đối tượng entity.

### #124. Data Transformer phải triển khai những phương thức nào?
**Mức độ:** `Junior`

DataTransformerInterface định nghĩa hai phương thức: transform() chuyển đổi dữ liệu từ model sang view (hiển thị), và reverseTransform() làm ngược lại, từ view sang model (gửi). Hai phương thức này đối xứng và nghịch đảo nhau.

### #125. Làm thế nào để thêm một Data Transformer vào một field của form?
**Mức độ:** `Junior`

Phương thức addModelTransformer() của FormBuilder thêm một transformer chuyển đổi giữa model đã chuẩn hóa và model của ứng dụng. Cũng có addViewTransformer() để chuyển đổi giữa model đã chuẩn hóa và cách biểu diễn của view.

### #126. Sự kiện form nào cho phép sửa đổi cấu trúc form dựa trên dữ liệu ban đầu?
**Mức độ:** `Junior`

Sự kiện PRE_SET_DATA được kích hoạt trước khi dữ liệu ban đầu được gán cho form. Nó cho phép thêm hoặc xóa các field một cách động dựa trên dữ liệu của đối tượng. Ví dụ, hiển thị một field khác nếu entity là mới hay đã tồn tại.

### #127. Sự kiện nào nên được sử dụng để sửa đổi dữ liệu đã gửi trước khi xác thực?
**Mức độ:** `Junior`

Sự kiện PRE_SUBMIT được kích hoạt sau khi gửi nhưng trước khi dữ liệu được chuyển đổi và xác thực. Nó cho phép sửa đổi dữ liệu thô đã gửi, chẳng hạn như thêm giá trị mặc định hoặc chuẩn hóa đầu vào của người dùng.

### #128. Làm thế nào để tạo một form với các trường lồng nhau đại diện cho một tập hợp các đối tượng?
**Mức độ:** `Junior`

CollectionType cho phép quản lý các tập hợp phần tử cùng loại. Tùy chọn entry_type xác định loại form cho mỗi phần tử, và allow_add/allow_delete cho phép thêm hoặc xóa phần tử một cách động thông qua JavaScript.

### #129. Làm thế nào để render một form trong template Twig một cách đơn giản?
**Mức độ:** `Junior`

Hàm form() của Twig render toàn bộ form trong một dòng duy nhất, bao gồm thẻ form, tất cả các trường, nhãn, lỗi và nút gửi. Để kiểm soát nhiều hơn, có thể sử dụng form_start(), form_row(), form_end() riêng biệt.

### #130. Nên sử dụng hàm Twig nào để hiển thị lỗi xác thực cho một trường cụ thể?
**Mức độ:** `Junior`

Hàm form_errors() hiển thị các lỗi xác thực cho một trường nhất định. Đối với lỗi toàn cục của form (không liên kết với một trường), hãy sử dụng form_errors(form). Nó được gọi tự động bởi form_row() nhưng có thể được sử dụng riêng biệt để đặt ở vị trí tùy chỉnh.

### #131. Nên sử dụng ràng buộc nào để xác thực một tệp đã tải lên với các giới hạn về kích thước và loại MIME?
**Mức độ:** `Junior`

Ràng buộc File từ thành phần Validator cho phép xác thực các tệp đã tải lên. Nó chấp nhận các tùy chọn như maxSize cho kích thước tối đa và mimeTypes hoặc extensions để giới hạn các loại tệp được phép. Các xác thực này được áp dụng trước bất kỳ quá trình lưu trữ nào.

### #132. Làm thế nào để tùy chỉnh thông báo lỗi hiển thị khi một Data Transformer thất bại?
**Mức độ:** `Junior`

Tùy chọn invalid_message trong configureOptions() xác định thông báo được hiển thị khi quá trình chuyển đổi thất bại. Ví dụ, nếu một ID không khớp với bất kỳ entity nào, thông báo này sẽ được hiển thị cho người dùng. Tùy chọn invalid_message_parameters cho phép thêm biến vào thông báo.
