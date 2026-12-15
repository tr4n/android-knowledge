# 04. Twig & Templates

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#66** (`Junior`) — Cú pháp nào được dùng để hiển thị một biến trong template Twig?
- **#67** (`Junior`) — Làm thế nào để viết chú thích trong template Twig?
- **#68** (`Junior`) — Tag {% extends %} trong Twig có vai trò gì?
- **#69** (`Junior`) — Hàm Twig nào tạo ra URL của một tệp asset (CSS, JS, hình ảnh)?
- **#70** (`Junior`) — Làm thế nào để chèn một template Twig khác vào bên trong một template?
- **#71** (`Junior`) — Bộ lọc Twig nào chuyển một chuỗi thành chữ in hoa?
- **#72** (`Junior`) — Làm thế nào để định nghĩa một block mà các template con có thể ghi đè?
- **#73** (`Junior`) — Hàm Twig nào tạo ra URL cho một route Symfony?
- **#74** (`Junior`) — Làm thế nào để render một form Symfony hoàn chỉnh trong Twig?
- **#75** (`Junior`) — Bộ lọc nào định dạng một ngày trong Twig?
- **#76** (`Junior`) — Làm thế nào để lặp qua một mảng trong Twig?
- **#77** (`Junior`) — Làm thế nào để truy cập nội dung của block cha khi ghi đè?
- **#78** (`Junior`) — Bộ lọc nào hiển thị HTML mà không escaping?
- **#79** (`Junior`) — Làm thế nào để định nghĩa một biến cục bộ trong template Twig?
- **#80** (`Junior`) — Làm thế nào để kiểm tra một biến đã được định nghĩa và không null trong Twig?
- **#81** (`Junior`) — Sự khác biệt giữa include và embed trong Twig là gì?
- **#82** (`Junior`) — Làm thế nào để render widget của một trường form đơn lẻ trong Twig?
- **#83** (`Junior`) — Bộ lọc nào dịch một chuỗi bằng component Translation của Symfony?
- **#84** (`Junior`) — Làm thế nào để áp dụng nhiều bộ lọc lên cùng một biến trong Twig?
- **#85** (`Junior`) — Làm thế nào để truy cập chỉ số (index) hiện tại trong vòng lặp for ở Twig?

---

## Câu hỏi & Câu trả lời nhanh

### #66. Cú pháp nào được dùng để hiển thị một biến trong template Twig?
**Mức độ:** `Junior`

Cú pháp {{ }} (dấu ngoặc nhọn kép) được dùng để hiển thị nội dung của một biến trong Twig. Cú pháp này tự động thực hiện escaping HTML để ngăn các cuộc tấn công XSS. Đối với cấu trúc điều khiển, dùng {% %}, và đối với chú thích dùng {# #}.

### #67. Làm thế nào để viết chú thích trong template Twig?
**Mức độ:** `Junior`

Chú thích trong Twig sử dụng cú pháp {# #}. Khác với chú thích HTML thông thường, các chú thích này không được render trong HTML cuối cùng. Điều này cho phép thêm ghi chú cho lập trình viên mà không để lộ thông tin cho người dùng.

### #68. Tag {% extends %} trong Twig có vai trò gì?
**Mức độ:** `Junior`

Tag extends cho phép kế thừa template bằng cách định nghĩa một template cha. Template con kế thừa toàn bộ cấu trúc của template cha và có thể ghi đè các block đã định nghĩa. Điều này thúc đẩy khả năng tái sử dụng và duy trì cấu trúc nhất quán trên toàn bộ trang web.

### #69. Hàm Twig nào tạo ra URL của một tệp asset (CSS, JS, hình ảnh)?
**Mức độ:** `Junior`

Hàm asset() tạo ra URL cho các tệp tĩnh trong khi tính đến cấu hình của dự án. Nó tự động xử lý các tiền tố, CDN và cache busting thông qua Webpack Encore hoặc Asset Mapper. Điều này đảm bảo URL nhất quán bất kể môi trường nào.

### #70. Làm thế nào để chèn một template Twig khác vào bên trong một template?
**Mức độ:** `Junior`

Tag include chèn nội dung của một template khác vào vị trí được chỉ định. Nó cho phép tách các thành phần tái sử dụng như header, footer hoặc card. Các biến từ ngữ cảnh hiện tại được tự động truyền cho template được chèn, trừ khi dùng tùy chọn only.

### #71. Bộ lọc Twig nào chuyển một chuỗi thành chữ in hoa?
**Mức độ:** `Junior`

Bộ lọc upper chuyển tất cả ký tự trong một chuỗi thành chữ in hoa. Twig cung cấp nhiều bộ lọc xử lý chuỗi: lower cho chữ thường, capitalize cho chữ cái đầu tiên, và title cho mỗi từ. Các bộ lọc này xử lý đúng các ký tự Unicode.

### #72. Làm thế nào để định nghĩa một block mà các template con có thể ghi đè?
**Mức độ:** `Junior`

Tag block định nghĩa một vùng được đặt tên mà các template con có thể ghi đè. Nội dung giữa block và endblock đóng vai trò là giá trị mặc định nếu template con không định nghĩa lại block. Cách tiếp cận này mang lại sự linh hoạt lớn trong việc tùy chỉnh layout.

### #73. Hàm Twig nào tạo ra URL cho một route Symfony?
**Mức độ:** `Junior`

Hàm path() tạo ra một URL tương đối từ tên của một route Symfony. Để lấy URL tuyệt đối bao gồm cả tên miền, dùng url(). Các hàm này nhận một tham số thứ hai để truyền các tham số của route. Chúng giúp tránh việc viết cứng (hardcode) URL.

### #74. Làm thế nào để render một form Symfony hoàn chỉnh trong Twig?
**Mức độ:** `Junior`

Hàm form() render một form Symfony hoàn chỉnh cùng tất cả các trường, nhãn, lỗi và token CSRF của nó. Để kiểm soát chi tiết hơn, có thể dùng riêng form_start(), form_widget(), form_label(), form_errors() và form_end() để tùy chỉnh việc render.

### #75. Bộ lọc nào định dạng một ngày trong Twig?
**Mức độ:** `Junior`

Bộ lọc date định dạng một đối tượng DateTime hoặc timestamp theo định dạng được chỉ định. Nó chấp nhận các định dạng PHP chuẩn như 'd/m/Y' hoặc 'H:i'. Một tham số thứ hai tùy chọn cho phép chỉ định múi giờ. Bộ lọc này cũng xử lý các chuỗi ngày có thể phân tích (parse) được.

### #76. Làm thế nào để lặp qua một mảng trong Twig?
**Mức độ:** `Junior`

Vòng lặp for lặp qua các mảng và đối tượng có thể lặp. Nó cung cấp các biến đặc biệt như loop.index (vị trí bắt đầu từ 1), loop.first, loop.last và loop.length. Mệnh đề else xử lý trường hợp mảng rỗng.

### #77. Làm thế nào để truy cập nội dung của block cha khi ghi đè?
**Mức độ:** `Junior`

Hàm parent() trả về nội dung của block như được định nghĩa trong template cha. Điều này cho phép bổ sung vào nội dung của template cha thay vì thay thế hoàn toàn. Kỹ thuật này hữu ích để thêm nội dung trước hoặc sau nội dung được kế thừa.

### #78. Bộ lọc nào hiển thị HTML mà không escaping?
**Mức độ:** `Junior`

Bộ lọc raw vô hiệu hóa cơ chế escaping tự động của Twig. Theo mặc định, Twig escape tất cả các biến để ngăn các cuộc tấn công XSS. Chỉ dùng raw với nội dung đáng tin cậy, chẳng hạn như HTML do chính ứng dụng tạo ra hoặc một trình soạn thảo WYSIWYG an toàn.

### #79. Làm thế nào để định nghĩa một biến cục bộ trong template Twig?
**Mức độ:** `Junior`

Tag set cho phép tạo hoặc sửa đổi một biến trong phạm vi (scope) của template. Biến này có sẵn từ lúc được khai báo cho đến hết template hoặc block. Đối với các giá trị phức tạp, có thể dùng set kèm endset để thu thập nội dung.

### #80. Làm thế nào để kiểm tra một biến đã được định nghĩa và không null trong Twig?
**Mức độ:** `Junior`

Phép kiểm tra is defined kiểm tra xem một biến có tồn tại trong ngữ cảnh hay không. Để xác minh nó không null, hãy kết hợp với is not null hoặc dùng toán tử ba ngôi với một giá trị mặc định. Bộ lọc default cũng cung cấp một giá trị dự phòng.

### #81. Sự khác biệt giữa include và embed trong Twig là gì?
**Mức độ:** `Junior`

include chèn một template nguyên trạng, trong khi embed cho phép ghi đè các block của template được chèn. embed kết hợp chức năng của include và extends: nó chèn template và cho phép tùy chỉnh các block của nó. Điều này mang lại sự linh hoạt hơn cho các component tái sử dụng.

### #82. Làm thế nào để render widget của một trường form đơn lẻ trong Twig?
**Mức độ:** `Junior`

Hàm form_widget() chỉ render trường nhập liệu mà không có nhãn hay lỗi. Để kiểm soát hoàn toàn, dùng form_label() cho nhãn, form_errors() cho lỗi xác thực, và form_row() để render đầy đủ một trường cùng tất cả các thành phần của nó.

### #83. Bộ lọc nào dịch một chuỗi bằng component Translation của Symfony?
**Mức độ:** `Junior`

Bộ lọc trans dịch một khóa dịch (translation key) theo locale hiện tại. Nó nhận một mảng tham số cho các biến động và một domain dịch tùy chọn. Hàm trans() cũng tồn tại cho các trường hợp mà bộ lọc không phù hợp.

### #84. Làm thế nào để áp dụng nhiều bộ lọc lên cùng một biến trong Twig?
**Mức độ:** `Junior`

Các bộ lọc được nối chuỗi bằng ký tự pipe, mỗi bộ lọc nhận kết quả của bộ lọc trước đó. Thứ tự các bộ lọc rất quan trọng vì chúng thực thi từ trái sang phải. Cú pháp này cho phép thực hiện các phép biến đổi phức tạp một cách dễ đọc và súc tích.

### #85. Làm thế nào để truy cập chỉ số (index) hiện tại trong vòng lặp for ở Twig?
**Mức độ:** `Junior`

Biến loop.index chứa vị trí hiện tại bắt đầu từ 1. Đối với chỉ số bắt đầu từ 0, dùng loop.index0. Twig cũng cung cấp loop.first, loop.last, loop.length và loop.revindex cho vị trí tính từ cuối. Các biến này giúp việc định dạng có điều kiện trở nên dễ dàng hơn.
