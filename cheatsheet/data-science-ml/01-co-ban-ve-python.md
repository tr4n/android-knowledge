# 01. Cơ bản về Python

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Biến trong Python là gì?
- **#2** (`Junior`) — Kiểu của giá trị 3.14 trong Python là gì?
- **#3** (`Junior`) — Làm thế nào để chuyển chuỗi "42" sang số nguyên trong Python?
- **#4** (`Junior`) — Sự khác biệt giữa list và tuple trong Python là gì?
- **#5** (`Junior`) — Biểu thức bool("") trả về gì trong Python?
- **#6** (`Junior`) — Cú pháp đúng cho câu lệnh if-elif-else trong Python là gì?
- **#7** (`Junior`) — Làm thế nào để kiểm tra một giá trị có trong list trong Python?
- **#8** (`Junior`) — Sự khác biệt giữa toán tử == và is trong Python là gì?
- **#9** (`Junior`) — Làm thế nào để tạo vòng lặp for lặp từ 0 đến 9 bao gồm trong Python?
- **#10** (`Junior`) — Chức năng của câu lệnh break trong vòng lặp Python là gì?
- **#11** (`Junior`) — Làm thế nào để định nghĩa một hàm với tham số mặc định trong Python?
- **#12** (`Junior`) — *args có nghĩa là gì trong định nghĩa hàm Python?
- **#13** (`Junior`) — Sự khác biệt giữa *args và **kwargs trong Python là gì?
- **#14** (`Junior`) — Hàm Python trả về gì nếu không có câu lệnh return?
- **#15** (`Junior`) — Làm thế nào để chỉ import hàm sqrt từ module math trong Python?
- **#16** (`Junior`) — Sự khác biệt giữa import math và from math import * là gì?
- **#17** (`Junior`) — Cú pháp đúng để xử lý exception trong Python là gì?
- **#18** (`Junior`) — Làm thế nào để ném exception tùy chỉnh trong Python?
- **#19** (`Junior`) — Vai trò của khối finally trong xử lý exception Python là gì?
- **#20** (`Junior`) — Sự khác biệt giữa exception ValueError và TypeError trong Python là gì?
- **#21** (`Junior`) — Làm thế nào để định dạng chuỗi với biến trong Python 3.6+?
- **#22** (`Junior`) — Làm thế nào để tạo list comprehension chứa bình phương các số từ 1 đến 5?
- **#23** (`Junior`) — Hàm enumerate() làm gì trong Python?
- **#24** (`Junior`) — Làm thế nào để lấy độ dài của list, tuple hoặc chuỗi trong Python?
- **#25** (`Junior`) — Làm thế nào để kiểm tra kiểu của một biến trong Python?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Biến trong Python là gì?
**Mức độ:** `Junior`

Biến trong Python là một tên tham chiếu đến vị trí bộ nhớ chứa một giá trị. Không giống các ngôn ngữ khác, Python sử dụng kiểu động: kiểu của biến được xác định tự động khi gán. Không cần khai báo kiểu một cách rõ ràng.

### #2. Kiểu của giá trị 3.14 trong Python là gì?
**Mức độ:** `Junior`

Trong Python, 3.14 là một số dấu phẩy động, nên có kiểu float. Số nguyên (không có phần thập phân) có kiểu int, trong khi số có phần thập phân được tự động coi là float. Hàm type() dùng để kiểm tra kiểu của một giá trị.

### #3. Làm thế nào để chuyển chuỗi "42" sang số nguyên trong Python?
**Mức độ:** `Junior`

Hàm int() chuyển đổi chuỗi đại diện cho một số thành số nguyên. Thao tác này gọi là casting hoặc chuyển đổi kiểu. Nếu chuỗi không đại diện cho một số hợp lệ, ValueError sẽ được kích hoạt. Cũng có float() cho số thập phân và str() cho chuỗi.

### #4. Sự khác biệt giữa list và tuple trong Python là gì?
**Mức độ:** `Junior`

Sự khác biệt chính là tính khả biến: list có thể thay đổi (có thể sửa đổi sau khi tạo) trong khi tuple là bất biến (không thể sửa đổi). List dùng dấu ngoặc vuông [] và tuple dùng dấu ngoặc tròn (). Tuple nhanh hơn và có thể được dùng làm khóa dictionary nhờ tính bất biến.

### #5. Biểu thức bool("") trả về gì trong Python?
**Mức độ:** `Junior`

Trong Python, chuỗi rỗng được coi là giá trị falsy, vì vậy bool("") trả về False. Các giá trị falsy bao gồm: None, False, 0, 0.0, "" (chuỗi rỗng), [] (list rỗng), {} (dictionary rỗng) và set() (set rỗng). Bất kỳ giá trị nào khác đều được coi là truthy.

### #6. Cú pháp đúng cho câu lệnh if-elif-else trong Python là gì?
**Mức độ:** `Junior`

Python sử dụng thụt lề để phân định khối mã, không phải dấu ngoặc nhọn. Các từ khóa if, elif và else phải được theo sau bởi dấu hai chấm (:) và khối thụt lề bên dưới. Từ khóa elif (rút gọn của else if) cho phép nối nhiều điều kiện. Thụt lề chuẩn là 4 khoảng trắng.

### #7. Làm thế nào để kiểm tra một giá trị có trong list trong Python?
**Mức độ:** `Junior`

Toán tử in kiểm tra xem một phần tử có thuộc về một sequence (list, tuple, chuỗi, v.v.) hay không. Cú pháp này rất dễ đọc và mang phong cách Pythonic. Toán tử trả về True nếu tìm thấy phần tử, False nếu không. Đối lập với nó là not in kiểm tra sự vắng mặt của một phần tử.

### #8. Sự khác biệt giữa toán tử == và is trong Python là gì?
**Mức độ:** `Junior`

Toán tử == so sánh giá trị (sự bằng nhau về nội dung), trong khi is so sánh danh tính (cùng đối tượng trong bộ nhớ). Hai đối tượng có thể có cùng giá trị mà không phải là cùng đối tượng. Sử dụng is chủ yếu để so sánh với None, True hoặc False. Đối với giá trị, ưu tiên ==.

### #9. Làm thế nào để tạo vòng lặp for lặp từ 0 đến 9 bao gồm trong Python?
**Mức độ:** `Junior`

Hàm range() tạo ra một chuỗi số. range(10) tạo ra các số từ 0 đến 9 (giới hạn trên là loại trừ). Bạn cũng có thể sử dụng range(start, stop) hoặc range(start, stop, step) để tùy chỉnh khoảng và bước tăng.

### #10. Chức năng của câu lệnh break trong vòng lặp Python là gì?
**Mức độ:** `Junior`

Câu lệnh break ngay lập tức thoát khỏi vòng lặp gần nhất (for hoặc while), mà không thực thi các lần lặp còn lại. Nó thường được sử dụng với một điều kiện để dừng tìm kiếm ngay khi tìm thấy một phần tử. Ngược lại, câu lệnh continue nhảy sang lần lặp tiếp theo mà không thoát khỏi vòng lặp.

### #11. Làm thế nào để định nghĩa một hàm với tham số mặc định trong Python?
**Mức độ:** `Junior`

Tham số mặc định được định nghĩa với cú pháp parameter=value trong chữ ký hàm. Nếu đối số không được cung cấp khi gọi, giá trị mặc định được sử dụng. Lưu ý: các tham số có giá trị mặc định phải được đặt sau các tham số bắt buộc.

### #12. *args có nghĩa là gì trong định nghĩa hàm Python?
**Mức độ:** `Junior`

Cú pháp *args cho phép một hàm chấp nhận số lượng đối số vị trí thay đổi. Các đối số này được thu thập vào một tuple có thể truy cập qua tên args (tên này theo quy ước, dấu sao mới là quan trọng). Điều này cho phép tạo các hàm linh hoạt chấp nhận bất kỳ số lượng đối số nào.

### #13. Sự khác biệt giữa *args và **kwargs trong Python là gì?
**Mức độ:** `Junior`

*args thu thập các đối số vị trí vào một tuple, trong khi **kwargs thu thập các đối số có tên (keyword arguments) vào một dictionary. kwargs là viết tắt của keyword arguments. Cả hai cú pháp có thể được kết hợp để tạo các hàm rất linh hoạt.

### #14. Hàm Python trả về gì nếu không có câu lệnh return?
**Mức độ:** `Junior`

Một hàm Python không có câu lệnh return rõ ràng sẽ trả về None theo mặc định. None đại diện cho sự vắng mặt của giá trị trong Python. Việc không sử dụng return rõ ràng khi hàm không trả về giá trị quan trọng được coi là thực hành tốt, hoặc sử dụng return None nếu sự rõ ràng quan trọng.

### #15. Làm thế nào để chỉ import hàm sqrt từ module math trong Python?
**Mức độ:** `Junior`

Cú pháp from module import function chỉ import các phần tử cụ thể từ một module, mà không cần tiền tố tên module khi sử dụng chúng. Điều này giảm ô nhiễm namespace và cải thiện khả năng đọc khi chỉ cần một vài phần tử.

### #16. Sự khác biệt giữa import math và from math import * là gì?
**Mức độ:** `Junior`

import math tải toàn bộ module và yêu cầu tiền tố math. để truy cập các hàm (ví dụ: math.sqrt). from math import * import tất cả vào namespace hiện tại mà không có tiền tố, nhưng làm ô nhiễm namespace và có thể tạo ra xung đột tên. Hình thức thứ hai không được khuyến khích trong môi trường production.

### #17. Cú pháp đúng để xử lý exception trong Python là gì?
**Mức độ:** `Junior`

Python sử dụng try/except để xử lý exception. Khối try chứa mã có thể ném exception, except bắt các lỗi cụ thể hoặc chung. Bạn có thể thêm else (thực thi nếu không có exception) và finally (thực thi trong mọi trường hợp, hữu ích để dọn dẹp).

### #18. Làm thế nào để ném exception tùy chỉnh trong Python?
**Mức độ:** `Junior`

Câu lệnh raise cho phép ném exception thủ công. Bạn có thể ném các exception built-in như ValueError hoặc tạo exception tùy chỉnh bằng cách kế thừa từ Exception. Thông báo lỗi được truyền dưới dạng đối số khi khởi tạo exception.

### #19. Vai trò của khối finally trong xử lý exception Python là gì?
**Mức độ:** `Junior`

Khối finally luôn được thực thi, dù có exception được ném ra hay không. Nó lý tưởng cho mã dọn dẹp như đóng tệp hoặc kết nối mạng. Ngay cả khi có return trong try hoặc except, finally vẫn thực thi trước khi hàm trả về.

### #20. Sự khác biệt giữa exception ValueError và TypeError trong Python là gì?
**Mức độ:** `Junior`

ValueError được ném khi một hàm nhận đối số đúng kiểu nhưng có giá trị không phù hợp (ví dụ: int("abc")). TypeError được ném khi một thao tác được áp dụng cho kiểu không tương thích (ví dụ: "hello" + 5). Sự phân biệt này giúp xác định nguồn gốc của vấn đề khi gỡ lỗi.

### #21. Làm thế nào để định dạng chuỗi với biến trong Python 3.6+?
**Mức độ:** `Junior`

F-string (chuỗi định dạng) cho phép bao gồm các biểu thức Python trực tiếp trong một chuỗi bằng cách bao quanh chúng bằng dấu ngoặc nhọn {}. Tiền tố f cho biết một f-string. Cú pháp này dễ đọc và hiệu suất hơn phương thức .format() cũ hoặc định dạng với %.

### #22. Làm thế nào để tạo list comprehension chứa bình phương các số từ 1 đến 5?
**Mức độ:** `Junior`

List comprehension [expression for item in iterable] tạo các list một cách ngắn gọn. Nó kết hợp việc tạo list và lặp trong một dòng duy nhất. Bạn có thể thêm điều kiện với if để lọc các phần tử. Cú pháp này mang phong cách Pythonic hơn và thường hiệu suất cao hơn vòng lặp cổ điển.

### #23. Hàm enumerate() làm gì trong Python?
**Mức độ:** `Junior`

Hàm enumerate() trả về một iterator tạo ra các tuple (index, value) cho mỗi phần tử trong một sequence. Điều này cho phép truy cập cả chỉ số và giá trị trong vòng lặp for, mà không phải quản lý bộ đếm thủ công. Tham số tùy chọn start đặt chỉ số khởi đầu.

### #24. Làm thế nào để lấy độ dài của list, tuple hoặc chuỗi trong Python?
**Mức độ:** `Junior`

Hàm tích hợp len() trả về số phần tử trong một container (list, tuple, chuỗi, dictionary, set, v.v.). Đây là một hàm phổ quát hoạt động với bất kỳ đối tượng nào triển khai phương thức đặc biệt __len__. Nó thực thi trong thời gian hằng số O(1) cho các kiểu tích hợp.

### #25. Làm thế nào để kiểm tra kiểu của một biến trong Python?
**Mức độ:** `Junior`

Hàm type() trả về kiểu chính xác của một đối tượng. Để kiểm tra xem một đối tượng có thuộc một kiểu nhất định hay kiểu dẫn xuất, sử dụng isinstance() có xét đến tính kế thừa. isinstance(obj, int) trả về True nếu obj là int hoặc subclass của int. isinstance() được ưu tiên cho kiểm tra kiểu.
