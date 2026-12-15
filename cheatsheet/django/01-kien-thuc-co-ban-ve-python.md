# 01. Kiến thức cơ bản về Python

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Sự khác biệt giữa một biến được khai báo bằng = và một hằng số trong Python là gì?
- **#2** (`Junior`) — Biểu thức 3 / 2 trả về kiểu dữ liệu nào trong Python 3?
- **#3** (`Junior`) — Sự khác biệt giữa list và tuple trong Python là gì?
- **#4** (`Junior`) — Làm thế nào để kiểm tra xem một khóa có tồn tại trong dictionary Python không?
- **#5** (`Junior`) — Sự khác biệt giữa == và is trong Python là gì?
- **#6** (`Junior`) — Kết quả của biểu thức bool([]) trong Python là gì?
- **#7** (`Junior`) — Slicing trong Python hoạt động như thế nào để lấy một bản sao đảo ngược của list?
- **#8** (`Junior`) — Cú pháp đúng cho điều kiện if-elif-else trong Python là gì?
- **#9** (`Junior`) — Làm thế nào để dùng vòng lặp for để duyệt đồng thời chỉ số và giá trị của một list?
- **#10** (`Junior`) — Sự khác biệt giữa break và continue trong một vòng lặp Python là gì?
- **#11** (`Junior`) — Làm thế nào để định nghĩa một hàm với tham số mặc định trong Python?
- **#12** (`Junior`) — Sự khác biệt giữa *args và **kwargs trong một hàm Python là gì?
- **#13** (`Junior`) — List comprehension là gì và ưu điểm chính của nó là gì?
- **#14** (`Junior`) — Làm thế nào để viết một list comprehension với điều kiện lọc?
- **#15** (`Junior`) — Sự khác biệt giữa list comprehension và generator expression là gì?
- **#16** (`Junior`) — Làm thế nào để tạo một hàm lambda trong Python và trường hợp sử dụng chính của nó là gì?
- **#17** (`Junior`) — Decorator trong Python là gì và nó hoạt động như thế nào?
- **#18** (`Junior`) — Làm thế nào để tạo một decorator đơn giản in ra thông báo trước và sau khi thực thi hàm?
- **#19** (`Junior`) — Decorator nào của thư viện chuẩn cho phép cache kết quả của một hàm?
- **#20** (`Junior`) — Context manager trong Python là gì và nó dùng để làm gì?
- **#21** (`Junior`) — Làm thế nào để tạo một context manager đơn giản hóa với decorator @contextmanager?
- **#22** (`Junior`) — Làm thế nào để xử lý ngoại lệ trong Python với try/except/finally?
- **#23** (`Junior`) — Làm thế nào để phát sinh một ngoại lệ tùy chỉnh trong Python?
- **#24** (`Junior`) — Phạm vi (scope) của biến trong Python là gì và quy tắc LEGB hoạt động như thế nào?
- **#25** (`Junior`) — Làm thế nào để dùng f-strings để định dạng chuỗi trong Python 3.6+?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Sự khác biệt giữa một biến được khai báo bằng = và một hằng số trong Python là gì?
**Mức độ:** `Junior`

Python không có hằng số thực sự ở cấp độ ngôn ngữ. Theo quy ước, các biến VIẾT HOA được coi là hằng số và không nên thay đổi, nhưng về mặt kỹ thuật không có gì ngăn cản việc gán lại. Quy ước PEP 8 này dựa vào tính kỷ luật của lập trình viên thay vì sự ràng buộc của ngôn ngữ.

### #2. Biểu thức 3 / 2 trả về kiểu dữ liệu nào trong Python 3?
**Mức độ:** `Junior`

Trong Python 3, toán tử / luôn thực hiện phép chia số thực, trả về 1.5 trong trường hợp này. Để có phép chia số nguyên, hãy dùng toán tử //. Đây là điểm khác biệt lớn so với Python 2, nơi / thực hiện phép chia số nguyên giữa hai số nguyên.

### #3. Sự khác biệt giữa list và tuple trong Python là gì?
**Mức độ:** `Junior`

List có thể thay đổi (chỉnh sửa sau khi tạo) trong khi tuple thì bất biến. Tuple hiệu năng cao hơn một chút và có thể dùng làm khóa của dictionary. List dùng dấu ngoặc vuông [] còn tuple dùng dấu ngoặc đơn (). Chọn kiểu phù hợp tùy theo dữ liệu có cần thay đổi hay không.

### #4. Làm thế nào để kiểm tra xem một khóa có tồn tại trong dictionary Python không?
**Mức độ:** `Junior`

Toán tử in là phương pháp được khuyến nghị để kiểm tra sự tồn tại của khóa trong dictionary. Cú pháp 'key' in dict rõ ràng, dễ đọc và hiệu quả với độ phức tạp trung bình O(1) nhờ bảng băm bên dưới. Tránh dùng try/except cho trường hợp đơn giản này.

### #5. Sự khác biệt giữa == và is trong Python là gì?
**Mức độ:** `Junior`

Toán tử == so sánh giá trị (sự bằng nhau) trong khi is so sánh danh tính (cùng một đối tượng trong bộ nhớ). Hai đối tượng có thể bằng nhau mà không đồng nhất. Dùng is chủ yếu để so sánh với None, True hoặc False. Với các so sánh giá trị khác, luôn dùng ==.

### #6. Kết quả của biểu thức bool([]) trong Python là gì?
**Mức độ:** `Junior`

Trong Python, các tập hợp rỗng (list, dictionary, set, chuỗi) được coi là falsy và trả về False khi chuyển sang boolean. Các tập hợp không rỗng là truthy. Đặc điểm này cho phép viết các điều kiện gọn như if my_list: thay vì if len(my_list) > 0.

### #7. Slicing trong Python hoạt động như thế nào để lấy một bản sao đảo ngược của list?
**Mức độ:** `Junior`

Cú pháp [::-1] dùng slicing với bước âm -1 để duyệt list theo chiều ngược. Định dạng đầy đủ là [start:stop:step]. Không có start hay stop thì toàn bộ list được duyệt. Với step=-1, các phần tử được lấy theo thứ tự ngược. Phương pháp này tạo một list mới mà không thay đổi list gốc.

### #8. Cú pháp đúng cho điều kiện if-elif-else trong Python là gì?
**Mức độ:** `Junior`

Python dùng elif (rút gọn của else if) cho các điều kiện trung gian. Thụt lề là bắt buộc và xác định các khối mã. Dấu hai chấm sau mỗi điều kiện là bắt buộc. Python không dùng dấu ngoặc đơn bắt buộc quanh điều kiện hay dấu ngoặc nhọn cho khối.

### #9. Làm thế nào để dùng vòng lặp for để duyệt đồng thời chỉ số và giá trị của một list?
**Mức độ:** `Junior`

Hàm enumerate() trả về một iterator gồm các tuple (chỉ số, giá trị) cho phép truy cập cả hai thông tin trong một vòng lặp. Cách này Pythonic hơn so với dùng range(len(list)) và truy cập phần tử theo chỉ số. Tham số start cho phép bắt đầu từ một chỉ số khác 0.

### #10. Sự khác biệt giữa break và continue trong một vòng lặp Python là gì?
**Mức độ:** `Junior`

break kết thúc hoàn toàn vòng lặp và chuyển đến câu lệnh tiếp theo sau vòng lặp. continue chỉ bỏ qua lần lặp hiện tại và chuyển sang lần lặp tiếp theo. Các từ khóa này áp dụng cho vòng lặp gần nhất (for hoặc while) và cho phép kiểm soát chi tiết luồng thực thi.

### #11. Làm thế nào để định nghĩa một hàm với tham số mặc định trong Python?
**Mức độ:** `Junior`

Tham số mặc định được định nghĩa bằng = trong chữ ký hàm. Chúng luôn phải đặt sau các tham số bắt buộc. Hãy cẩn thận với các đối tượng có thể thay đổi làm giá trị mặc định (list, dictionary) vì chúng được chia sẻ giữa các lần gọi. Nên dùng None và tạo đối tượng trong thân hàm.

### #12. Sự khác biệt giữa *args và **kwargs trong một hàm Python là gì?
**Mức độ:** `Junior`

*args thu thập các đối số vị trí bổ sung vào một tuple. **kwargs thu thập các đối số từ khóa bổ sung vào một dictionary. Thứ tự trong chữ ký phải là: tham số thường, *args, tham số từ khóa có mặc định, **kwargs. Các cơ chế này cho phép tạo hàm linh hoạt chấp nhận số lượng đối số thay đổi.

### #13. List comprehension là gì và ưu điểm chính của nó là gì?
**Mức độ:** `Junior`

List comprehension là cú pháp gọn gàng để tạo list từ các iterable. Dạng cơ bản là [expression for item in iterable if condition]. Nó dễ đọc và thường nhanh hơn vòng lặp for truyền thống vì được tối ưu ở cấp trình thông dịch. Nó khuyến khích phong cách lập trình hàm.

### #14. Làm thế nào để viết một list comprehension với điều kiện lọc?
**Mức độ:** `Junior`

Điều kiện if được đặt ở cuối list comprehension, sau mệnh đề for. Chỉ những phần tử thỏa mãn điều kiện mới được đưa vào list kết quả. Để thêm một phép biến đổi có điều kiện (if/else), đặt biểu thức ba ngôi trước for. Sự phân biệt này quan trọng để hiểu đúng hành vi.

### #15. Sự khác biệt giữa list comprehension và generator expression là gì?
**Mức độ:** `Junior`

List comprehension dùng dấu ngoặc vuông [] và tạo một list hoàn chỉnh trong bộ nhớ. Generator expression dùng dấu ngoặc đơn () và tạo một iterator sinh giá trị theo nhu cầu (lazy evaluation). Generator hiệu quả về bộ nhớ hơn cho các chuỗi lớn vì chỉ lưu một phần tử mỗi lần.

### #16. Làm thế nào để tạo một hàm lambda trong Python và trường hợp sử dụng chính của nó là gì?
**Mức độ:** `Junior`

Lambda là một hàm ẩn danh được định nghĩa bằng từ khóa lambda, giới hạn trong một biểu thức duy nhất. Cú pháp là lambda arguments: expression. Lambda hữu ích cho các hàm ngắn truyền làm đối số cho các hàm như map(), filter(), sorted(). Với logic phức tạp hơn, nên dùng hàm thường với def.

### #17. Decorator trong Python là gì và nó hoạt động như thế nào?
**Mức độ:** `Junior`

Decorator là một hàm nhận một hàm khác làm đối số và trả về một hàm mới với hành vi được sửa đổi hoặc mở rộng. Cú pháp @decorator là cách viết tắt cú pháp cho function = decorator(function). Decorator cho phép thêm các tính năng như logging, caching hoặc validation mà không sửa đổi mã gốc.

### #18. Làm thế nào để tạo một decorator đơn giản in ra thông báo trước và sau khi thực thi hàm?
**Mức độ:** `Junior`

Một decorator cơ bản định nghĩa một hàm wrapper bên trong gọi hàm gốc giữa các hành động trước/sau. Decorator trả về hàm wrapper này. Dùng functools.wraps giúp bảo toàn metadata của hàm gốc (tên, docstring). Đây là một thực hành tốt cho mọi decorator.

### #19. Decorator nào của thư viện chuẩn cho phép cache kết quả của một hàm?
**Mức độ:** `Junior`

functools.lru_cache là một decorator ghi nhớ kết quả gọi hàm dựa trên các đối số. LRU là viết tắt của Least Recently Used - các kết quả ít được dùng gần đây nhất sẽ bị loại bỏ khi cache đầy. Tham số maxsize kiểm soát kích thước cache. Điều này cải thiện đáng kể hiệu năng cho các hàm tốn kém được gọi với cùng đối số.

### #20. Context manager trong Python là gì và nó dùng để làm gì?
**Mức độ:** `Junior`

Context manager quản lý tài nguyên bằng cách đảm bảo dọn dẹp tự động qua các phương thức __enter__ và __exit__. Cú pháp with đảm bảo __exit__ được gọi ngay cả khi xảy ra ngoại lệ. Đây là mẫu được khuyến nghị cho tệp, kết nối cơ sở dữ liệu, khóa, v.v. Nó ngăn rò rỉ tài nguyên và đơn giản hóa mã.

### #21. Làm thế nào để tạo một context manager đơn giản hóa với decorator @contextmanager?
**Mức độ:** `Junior`

Decorator @contextmanager từ contextlib biến một hàm generator thành context manager. Mã trước yield tương ứng với __enter__, yield cung cấp giá trị cho khối with, và mã sau yield tương ứng với __exit__. Dùng try/finally để đảm bảo dọn dẹp ngay cả khi có ngoại lệ. Nó gọn hơn một lớp đầy đủ.

### #22. Làm thế nào để xử lý ngoại lệ trong Python với try/except/finally?
**Mức độ:** `Junior`

Khối try chứa mã có thể phát sinh ngoại lệ. except bắt và xử lý các ngoại lệ cụ thể. else chạy nếu không có ngoại lệ nào được phát sinh. finally luôn chạy dù có phát sinh ngoại lệ hay không, lý tưởng cho việc dọn dẹp. Bắt các ngoại lệ cụ thể thay vì Exception chung là một thực hành tốt.

### #23. Làm thế nào để phát sinh một ngoại lệ tùy chỉnh trong Python?
**Mức độ:** `Junior`

Dùng từ khóa raise theo sau là một thể hiện của ngoại lệ. Để tạo ngoại lệ tùy chỉnh, định nghĩa một lớp kế thừa từ Exception hoặc một trong các lớp con của nó. Bao gồm thông báo mô tả giúp gỡ lỗi. Cú pháp raise ExistingError from original_error cho phép nối chuỗi ngoại lệ và bảo toàn ngữ cảnh.

### #24. Phạm vi (scope) của biến trong Python là gì và quy tắc LEGB hoạt động như thế nào?
**Mức độ:** `Junior`

LEGB xác định thứ tự tra cứu tên: Local (trong hàm), Enclosing (các hàm bao bọc), Global (cấp module), Built-in (các hàm dựng sẵn của Python). Một biến được tìm theo thứ tự này. Để thay đổi một biến toàn cục trong hàm, dùng từ khóa global. Để thay đổi biến của hàm bao bọc, dùng nonlocal.

### #25. Làm thế nào để dùng f-strings để định dạng chuỗi trong Python 3.6+?
**Mức độ:** `Junior`

F-strings (chuỗi ký tự được định dạng) dùng tiền tố f và dấu ngoặc nhọn {} để chèn các biểu thức Python trực tiếp vào chuỗi. Chúng dễ đọc và hiệu quả hơn % hoặc str.format(). Các biểu thức có thể bao gồm lời gọi hàm, phép tính và bộ chỉ định định dạng như :.2f cho số thập phân.
