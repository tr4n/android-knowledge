# 03. Cấu trúc dữ liệu Python

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#46** (`Junior`) — Sự khác biệt cơ bản giữa list và tuple trong Python là gì?
- **#47** (`Junior`) — Phương thức nào nên được dùng để thêm một phần tử vào cuối list trong Python?
- **#48** (`Junior`) — Làm thế nào để tạo một dictionary rỗng trong Python?
- **#49** (`Junior`) — Kết quả của biểu thức [x**2 for x in range(5)] là gì?
- **#50** (`Junior`) — Đặc điểm nào phân biệt set với các collection khác trong Python?
- **#51** (`Junior`) — Làm thế nào để truy cập một giá trị trong dictionary kèm theo giá trị mặc định nếu key không tồn tại?
- **#52** (`Junior`) — Điều gì khác biệt giữa extend() và append() đối với list trong Python?
- **#53** (`Junior`) — Làm thế nào để unpacking một tuple trong Python?
- **#54** (`Junior`) — Cú pháp đúng cho dict comprehension trong Python là gì?
- **#55** (`Junior`) — Từ khóa yield hoạt động như thế nào trong một generator Python?
- **#56** (`Junior`) — Phép toán tập hợp nào trả về các phần tử có mặt trong cả hai set?
- **#57** (`Junior`) — Làm thế nào để xoá và trả về phần tử cuối cùng của list Python?
- **#58** (`Junior`) — Hàm nào trong module itertools tạo các tổ hợp không lặp?
- **#59** (`Junior`) — Sự khác biệt giữa generator expression và list comprehension là gì?
- **#60** (`Junior`) — Làm thế nào để duyệt đồng thời key và value của dictionary?
- **#61** (`Junior`) — Lợi ích chính của việc dùng itertools.chain() là gì?
- **#62** (`Junior`) — Làm thế nào để tạo một shallow copy của list trong Python?
- **#63** (`Junior`) — Phương thức nào dùng để gộp hai dictionary trong Python 3.9+?
- **#64** (`Junior`) — Làm thế nào để dùng itertools.groupby() hiệu quả?
- **#65** (`Junior`) — Độ phức tạp thời gian khi truy cập một phần tử bằng key trong dictionary Python là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #46. Sự khác biệt cơ bản giữa list và tuple trong Python là gì?
**Mức độ:** `Junior`

List là mutable (có thể chỉnh sửa sau khi tạo) trong khi tuple là immutable (không thể chỉnh sửa). Tính bất biến này khiến tuple trở nên hashable và có thể dùng làm key của dictionary, khác với list. Tuple cũng hơi hiệu quả hơn về bộ nhớ và tốc độ truy cập.

### #47. Phương thức nào nên được dùng để thêm một phần tử vào cuối list trong Python?
**Mức độ:** `Junior`

Phương thức append() thêm một phần tử duy nhất vào cuối list. Nó sửa đổi list tại chỗ và trả về None. Để thêm nhiều phần tử, dùng extend() hoặc toán tử +=. Phương thức insert() cho phép thêm vào vị trí cụ thể.

### #48. Làm thế nào để tạo một dictionary rỗng trong Python?
**Mức độ:** `Junior`

Một dictionary rỗng có thể được tạo bằng {} hoặc dict(). Cú pháp {} ngắn gọn hơn và nhanh hơn một chút. Ký hiệu {} tạo một dictionary rỗng, trong khi set() tạo một set rỗng. Đối với set rỗng, bắt buộc phải dùng set() vì {} được dành riêng cho dictionary.

### #49. Kết quả của biểu thức [x**2 for x in range(5)] là gì?
**Mức độ:** `Junior`

List comprehension này tạo một list chứa bình phương của các số từ 0 đến 4. range(5) sinh ra 0, 1, 2, 3, 4 và x**2 bình phương mỗi giá trị. List comprehension là cú pháp ngắn gọn và hiệu năng cao để tạo list từ iterable.

### #50. Đặc điểm nào phân biệt set với các collection khác trong Python?
**Mức độ:** `Junior`

Set là một collection không có thứ tự gồm các phần tử duy nhất và hashable. Nó không thể chứa các phần tử trùng lặp và không bảo toàn thứ tự chèn. Set được tối ưu cho các phép kiểm tra thành viên (in) với độ phức tạp O(1) và hỗ trợ các phép toán tập hợp như hợp, giao và hiệu.

### #51. Làm thế nào để truy cập một giá trị trong dictionary kèm theo giá trị mặc định nếu key không tồn tại?
**Mức độ:** `Junior`

Phương thức get() cho phép truy cập một giá trị với giá trị mặc định tùy chọn. Nếu key không tồn tại, nó trả về None mặc định hoặc giá trị được chỉ định ở đối số thứ hai. Điều này tránh KeyError và làm cho code mạnh mẽ hơn. Phương thức setdefault() tương tự nhưng cũng chèn giá trị mặc định vào dictionary.

### #52. Điều gì khác biệt giữa extend() và append() đối với list trong Python?
**Mức độ:** `Junior`

Phương thức extend() thêm tất cả các phần tử của một iterable vào list từng cái một, trong khi append() thêm cả đối tượng như một phần tử duy nhất. Ví dụ, list.append([1,2]) tạo ra một list lồng nhau, trong khi list.extend([1,2]) thêm 1 và 2 riêng biệt. Cả hai phương thức đều sửa đổi list tại chỗ.

### #53. Làm thế nào để unpacking một tuple trong Python?
**Mức độ:** `Junior`

Unpacking cho phép gán các phần tử tuple cho nhiều biến trong một câu lệnh duy nhất. Cú pháp a, b, c = (1, 2, 3) gán mỗi giá trị cho biến tương ứng. Toán tử * có thể bắt nhiều phần tử vào một list. Unpacking cũng hoạt động với list và các iterable khác.

### #54. Cú pháp đúng cho dict comprehension trong Python là gì?
**Mức độ:** `Junior`

Một dict comprehension dùng cú pháp {key: value for item in iterable}. Nó cho phép tạo một dictionary một cách ngắn gọn và dễ đọc. Có thể thêm điều kiện với if. Cú pháp này tương tự list comprehension nhưng dùng dấu ngoặc nhọn và ký hiệu key: value.

### #55. Từ khóa yield hoạt động như thế nào trong một generator Python?
**Mức độ:** `Junior`

Từ khóa yield tạm dừng thực thi hàm và trả về một giá trị cho caller. Mỗi lần gọi next(), hàm tiếp tục từ nơi nó dừng lại. Khác với return kết thúc hàm, yield cho phép tạo ra một chuỗi giá trị theo cách lazy, tiết kiệm bộ nhớ cho các chuỗi lớn.

### #56. Phép toán tập hợp nào trả về các phần tử có mặt trong cả hai set?
**Mức độ:** `Junior`

Phép giao trả về các phần tử chung của hai set. Trong Python, có thể thực hiện bằng phương thức intersection() hoặc toán tử &. Ví dụ, {1, 2, 3} & {2, 3, 4} trả về {2, 3}. Phép hợp (|) trả về tất cả các phần tử, phép hiệu (-) trả về các phần tử thuộc riêng set đầu tiên.

### #57. Làm thế nào để xoá và trả về phần tử cuối cùng của list Python?
**Mức độ:** `Junior`

Phương thức pop() không có đối số xoá và trả về phần tử cuối cùng của list. Với đối số chỉ số, pop(i) xoá và trả về phần tử ở vị trí i. Đây là phép toán O(1) cho phần tử cuối. Phương thức remove() xoá theo giá trị và không trả về gì.

### #58. Hàm nào trong module itertools tạo các tổ hợp không lặp?
**Mức độ:** `Junior`

Hàm itertools.combinations(iterable, r) sinh ra tất cả các tổ hợp có độ dài r không lặp và không tính đến thứ tự. Đối với tổ hợp có lặp, dùng combinations_with_replacement(). Đối với chỉnh hợp (thứ tự quan trọng), dùng permutations().

### #59. Sự khác biệt giữa generator expression và list comprehension là gì?
**Mức độ:** `Junior`

Generator expression dùng dấu ngoặc tròn () thay vì dấu ngoặc vuông [] và trả về một iterator lazy thay vì một list trong bộ nhớ. Nó sinh giá trị theo yêu cầu, tiết kiệm bộ nhớ cho các chuỗi lớn. Cú pháp giống hệt nhau ngoại trừ dấu phân tách: (x for x in range(n)) vs [x for x in range(n)].

### #60. Làm thế nào để duyệt đồng thời key và value của dictionary?
**Mức độ:** `Junior`

Phương thức items() trả về một view của các cặp (key, value) trong dictionary. Khi kết hợp với unpacking trong vòng for, nó cho phép truy cập đồng thời cả hai: for key, value in dict.items(). Các phương thức keys() và values() trả về key và value riêng biệt.

### #61. Lợi ích chính của việc dùng itertools.chain() là gì?
**Mức độ:** `Junior`

itertools.chain() cho phép nối nhiều iterable thành một iterator duy nhất mà không tạo bản sao trong bộ nhớ. Nó hiệu quả hơn so với nối list bằng + vì không tạo list mới. Nó lặp lazy qua từng iterable theo trình tự, lý tưởng cho việc xử lý lượng dữ liệu lớn.

### #62. Làm thế nào để tạo một shallow copy của list trong Python?
**Mức độ:** `Junior`

Một shallow copy có thể được tạo bằng list.copy(), list[:] (slicing đầy đủ), hoặc list(original). Các phương thức này tạo một list mới nhưng các đối tượng lồng nhau vẫn được chia sẻ. Đối với deep copy bao gồm cả đối tượng lồng nhau, dùng copy.deepcopy() từ module copy.

### #63. Phương thức nào dùng để gộp hai dictionary trong Python 3.9+?
**Mức độ:** `Junior`

Python 3.9 đã giới thiệu toán tử | để gộp dictionary: dict1 | dict2 tạo một dictionary mới. Toán tử |= cập nhật tại chỗ. Key từ dictionary thứ hai ghi đè key của dictionary đầu tiên khi xung đột. Trước 3.9, người ta dùng {**dict1, **dict2} hoặc dict1.update(dict2).

### #64. Làm thế nào để dùng itertools.groupby() hiệu quả?
**Mức độ:** `Junior`

itertools.groupby() nhóm các phần tử liên tiếp có cùng key. Dữ liệu phải được sắp xếp theo key nhóm trước, nếu không các nhóm sẽ bị phân mảnh. Nó trả về các cặp (key, iterator). Điều này khác với GROUP BY trong SQL nhóm tất cả các phần tử, không chỉ những phần tử liên tiếp.

### #65. Độ phức tạp thời gian khi truy cập một phần tử bằng key trong dictionary Python là gì?
**Mức độ:** `Junior`

Truy cập key trong dictionary Python là O(1) trung bình nhờ triển khai hash table. Trong trường hợp xấu nhất (nhiều xung đột), nó có thể trở thành O(n), nhưng điều này hiếm với hàm hash tốt. Điều này nhanh hơn nhiều so với tìm kiếm tuyến tính O(n) trong list.
