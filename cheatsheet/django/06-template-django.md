# 06. Template Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#108** (`Junior`) — Làm thế nào để hiển thị giá trị của một biến trong template Django?
- **#109** (`Junior`) — Vai trò của template tag trong Django là gì?
- **#110** (`Junior`) — Làm thế nào để dùng tag {% for %} để lặp qua một danh sách đối tượng?
- **#111** (`Junior`) — Filter nào chuyển văn bản thành chữ hoa trong template Django?
- **#112** (`Junior`) — Kế thừa template hoạt động như thế nào với {% extends %}?
- **#113** (`Junior`) — Sự khác biệt giữa {% include %} và {% extends %} là gì?
- **#114** (`Junior`) — Làm thế nào để truy cập thuộc tính của một đối tượng trong template Django?
- **#115** (`Junior`) — Vai trò của context processor trong Django là gì?
- **#116** (`Junior`) — Làm thế nào để dùng tag {% if %} với nhiều điều kiện?
- **#117** (`Junior`) — Dùng filter nào để định dạng ngày trong template Django?
- **#118** (`Junior`) — Làm thế nào để dùng tag {% block %} trong template cha?
- **#119** (`Junior`) — Làm thế nào để hiển thị nội dung của block cha trong template con?
- **#120** (`Junior`) — Filter nào cắt ngắn văn bản sau một số lượng ký tự nhất định?
- **#121** (`Junior`) — Làm thế nào để truyền biến vào một template được include với {% include %}?
- **#122** (`Junior`) — Dùng tag nào để tạo URL từ tên của một view?
- **#123** (`Junior`) — Làm thế nào để xử lý trường hợp danh sách rỗng trong vòng lặp {% for %}?
- **#124** (`Junior`) — Filter nào hiển thị HTML không được escape trong template?
- **#125** (`Junior`) — Làm thế nào để tải các template tag tùy chỉnh trong template Django?

---

## Câu hỏi & Câu trả lời nhanh

### #108. Làm thế nào để hiển thị giá trị của một biến trong template Django?
**Mức độ:** `Junior`

Dấu ngoặc nhọn kép {{ variable }} cho phép hiển thị giá trị của một biến được truyền vào context của template. Django tự động escape HTML để ngăn chặn các cuộc tấn công XSS. Tên biến phải khớp chính xác với một khóa trong dictionary context do view cung cấp.

### #109. Vai trò của template tag trong Django là gì?
**Mức độ:** `Junior`

Template tag cho phép thực thi logic trong template: vòng lặp, điều kiện, chèn các template khác và nhiều hơn nữa. Chúng dùng cú pháp {% tag %} và một số cần thẻ đóng như {% endfor %} hoặc {% endif %}. Chúng cung cấp khả năng lập trình trong khi vẫn duy trì sự tách biệt giữa logic nghiệp vụ và phần trình bày.

### #110. Làm thế nào để dùng tag {% for %} để lặp qua một danh sách đối tượng?
**Mức độ:** `Junior`

Cú pháp {% for item in list %} cho phép lặp qua từng phần tử trong một danh sách. Bên trong khối, biến item chứa phần tử hiện tại. Tag {% endfor %} đánh dấu kết thúc vòng lặp. Django cũng cung cấp các biến đặc biệt như forloop.counter, forloop.first và forloop.last cho logic lặp.

### #111. Filter nào chuyển văn bản thành chữ hoa trong template Django?
**Mức độ:** `Junior`

Filter upper chuyển một chuỗi thành chữ hoa. Filter được áp dụng bằng ký tự pipe: {{ text|upper }}. Django cung cấp nhiều filter tích hợp như lower, title, capfirst, capitalize. Các filter có thể được nối chuỗi: {{ text|lower|title }} áp dụng nhiều phép biến đổi liên tiếp.

### #112. Kế thừa template hoạt động như thế nào với {% extends %}?
**Mức độ:** `Junior`

Tag {% extends 'base.html' %} phải là dòng đầu tiên của template con. Nó cho biết template này kế thừa từ một template cha. Các block được định nghĩa trong cha bằng {% block name %} có thể được ghi đè trong con. Điều này cho phép gom HTML chung (header, footer, navigation) và chỉ tùy chỉnh các phần cụ thể.

### #113. Sự khác biệt giữa {% include %} và {% extends %} là gì?
**Mức độ:** `Junior`

{% include %} chèn nội dung của một template khác tại vị trí gọi, giống như một snippet có thể tái sử dụng. {% extends %} tạo mối quan hệ cha-con, trong đó con kế thừa cấu trúc của cha và có thể ghi đè các block. include dùng cho việc kết hợp, extends dùng cho việc kế thừa. Một template có thể dùng nhiều include nhưng chỉ một extends.

### #114. Làm thế nào để truy cập thuộc tính của một đối tượng trong template Django?
**Mức độ:** `Junior`

Ký hiệu dấu chấm cho phép truy cập các thuộc tính của một đối tượng: {{ user.username }}. Cú pháp này hoạt động với thuộc tính, phương thức không tham số, khóa dictionary và chỉ số list. Django thử từng cách diễn giải theo thứ tự này. Với phương thức, không dùng dấu ngoặc đơn vì Django gọi chúng tự động.

### #115. Vai trò của context processor trong Django là gì?
**Mức độ:** `Junior`

Context processor là một hàm Python nhận một đối tượng request và trả về một dictionary. Các biến trong dictionary này được tự động thêm vào context của tất cả các template. Điều này tránh việc phải truyền cùng một dữ liệu thủ công trong mỗi view. Django bao gồm các context processor mặc định như request, auth và messages.

### #116. Làm thế nào để dùng tag {% if %} với nhiều điều kiện?
**Mức độ:** `Junior`

Tag {% if %} hỗ trợ các toán tử logic and, or và not để kết hợp các điều kiện. Cú pháp {% if condition1 and condition2 %} kiểm tra cả hai điều kiện đều đúng. Các block {% elif %} và {% else %} xử lý các trường hợp thay thế. Tag phải được đóng bằng {% endif %}.

### #117. Dùng filter nào để định dạng ngày trong template Django?
**Mức độ:** `Junior`

Filter date định dạng một đối tượng datetime theo định dạng được chỉ định. Cú pháp {{ date_obj|date:'d/m/Y' }} hiển thị ngày theo định dạng ngày/tháng/năm. Django dùng các ký tự định dạng tương tự PHP: d cho ngày, m cho tháng, Y cho năm 4 chữ số. Filter time cũng tồn tại để định dạng chỉ riêng giờ.

### #118. Làm thế nào để dùng tag {% block %} trong template cha?
**Mức độ:** `Junior`

Tag {% block name %} định nghĩa một vùng có thể thay thế trong template cha. Các template con có thể ghi đè block này bằng nội dung của riêng chúng. Nếu con không ghi đè một block, nội dung mặc định của cha được sử dụng. Có thể định nghĩa nhiều block trong cùng một template, mỗi block có một tên duy nhất.

### #119. Làm thế nào để hiển thị nội dung của block cha trong template con?
**Mức độ:** `Junior`

Biến {{ block.super }} chèn nội dung của block cha tại vị trí của nó. Điều này cho phép mở rộng nội dung của cha thay vì thay thế hoàn toàn. Kỹ thuật này hữu ích để thêm nội dung trước hoặc sau nội dung của cha, như các script hoặc style bổ sung.

### #120. Filter nào cắt ngắn văn bản sau một số lượng ký tự nhất định?
**Mức độ:** `Junior`

Filter truncatechars cắt văn bản tại số ký tự được chỉ định và thêm dấu chấm lửng. Cú pháp {{ text|truncatechars:100 }} giới hạn ở 100 ký tự. Filter truncatewords cũng tồn tại để cắt ngắn theo số từ. Các filter này hữu ích cho bản xem trước bài viết hoặc mô tả ngắn.

### #121. Làm thế nào để truyền biến vào một template được include với {% include %}?
**Mức độ:** `Junior`

Tag include chấp nhận các biến bổ sung qua with: {% include 'snippet.html' with variable=value %}. Từ khóa only giới hạn context chỉ ở các biến được chỉ định, cô lập template được include. Nếu không có only, template được include có quyền truy cập vào toàn bộ context cha cùng các biến bổ sung.

### #122. Dùng tag nào để tạo URL từ tên của một view?
**Mức độ:** `Junior`

Tag {% url 'view_name' %} tạo URL tương ứng với một view có tên trong urls.py. Các đối số có thể được truyền theo vị trí hoặc theo tên: {% url 'detail' pk=1 %}. Cách tiếp cận này tránh việc hardcode URL và giúp dễ dàng thay đổi cấu trúc. Tag tôn trọng namespace của ứng dụng.

### #123. Làm thế nào để xử lý trường hợp danh sách rỗng trong vòng lặp {% for %}?
**Mức độ:** `Junior`

Tag {% empty %} được dùng bên trong vòng lặp for và hiển thị nội dung của nó nếu danh sách rỗng. Cú pháp đầy đủ là {% for item in list %}...{% empty %}Không có mục nào{% endfor %}. Điều này tránh việc dùng một {% if %} riêng để kiểm tra xem danh sách có chứa phần tử hay không trước khi lặp.

### #124. Filter nào hiển thị HTML không được escape trong template?
**Mức độ:** `Junior`

Filter safe yêu cầu Django không escape HTML trong biến: {{ html_content|safe }}. Theo mặc định, Django escape tất cả HTML để ngăn chặn các cuộc tấn công XSS. Filter này chỉ nên dùng cho nội dung đáng tin cậy, không bao giờ dùng cho dữ liệu người dùng chưa được xác thực. Lựa chọn thay thế là tag {% autoescape off %}.

### #125. Làm thế nào để tải các template tag tùy chỉnh trong template Django?
**Mức độ:** `Junior`

Tag {% load module_name %} tải các template tag và filter tùy chỉnh từ một module. Module này phải được đặt trong thư mục templatetags/ bên trong ứng dụng. File phải chứa một biến register = template.Library(). Có thể tải nhiều module trong cùng một tag load, cách nhau bằng dấu cách.
