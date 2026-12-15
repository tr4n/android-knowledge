# 03. Python nâng cao cho Data Engineering

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#41** (`Junior`) — Class trong Python là gì?
- **#42** (`Junior`) — Vai trò của phương thức __init__ trong một class Python là gì?
- **#43** (`Junior`) — Sự khác biệt giữa instance method và class method trong Python là gì?
- **#44** (`Junior`) — Decorator trong Python là gì?
- **#45** (`Junior`) — Làm thế nào để tạo một decorator nhận tham số?
- **#46** (`Junior`) — Mục đích của functools.wraps trong một decorator là gì?
- **#47** (`Junior`) — Generator trong Python là gì và từ khóa nào đặc trưng cho nó?
- **#48** (`Junior`) — Lợi thế chính của generator so với list khi xử lý một file lớn là gì?
- **#49** (`Junior`) — Làm thế nào để tạo một generator expression trong Python?
- **#50** (`Junior`) — Context manager là gì và phải implement những phương thức nào?
- **#51** (`Junior`) — Làm thế nào để tạo một context manager với decorator @contextmanager từ contextlib?
- **#52** (`Junior`) — Lợi thế của việc sử dụng context manager để xử lý kết nối cơ sở dữ liệu là gì?
- **#53** (`Junior`) — Type hinting trong Python là gì và tại sao nên sử dụng?
- **#54** (`Junior`) — Làm thế nào để chú thích một hàm nhận một list số nguyên và trả về dict từ string sang float?
- **#55** (`Junior`) — Optional và Union được dùng để làm gì trong module typing?
- **#56** (`Junior`) — Sự khác biệt giữa async def và def trong Python là gì?
- **#57** (`Junior`) — Làm thế nào để chạy nhiều coroutine song song với asyncio?
- **#58** (`Junior`) — Khi nào nên sử dụng async/await thay vì multithreading trong Python?
- **#59** (`Junior`) — File __init__.py trong một Python package là gì?
- **#60** (`Junior`) — Sự khác biệt giữa import tương đối và import tuyệt đối trong Python là gì?
- **#61** (`Junior`) — Python virtual environment là gì và tại sao nên sử dụng?
- **#62** (`Junior`) — Sự khác biệt giữa venv và virtualenv để tạo virtual environment là gì?
- **#63** (`Junior`) — Vai trò của file requirements.txt trong một dự án Python là gì?
- **#64** (`Junior`) — Cách sử dụng @staticmethod và khi nào nên ưu tiên hơn @classmethod?
- **#65** (`Junior`) — Đa kế thừa trong Python là gì và MRO (Method Resolution Order) hoạt động như thế nào?

---

## Câu hỏi & Câu trả lời nhanh

### #41. Class trong Python là gì?
**Mức độ:** `Junior`

Class là một bản thiết kế (blueprint) định nghĩa cấu trúc và hành vi của các object. Nó đóng gói dữ liệu (thuộc tính) và các hàm (phương thức) hoạt động trên dữ liệu đó. Class cho phép tạo nhiều instance chia sẻ cùng cấu trúc nhưng với các giá trị khác nhau, điều này là cơ bản đối với lập trình hướng đối tượng.

### #42. Vai trò của phương thức __init__ trong một class Python là gì?
**Mức độ:** `Junior`

Phương thức __init__ là constructor của một class Python. Nó được tự động gọi khi tạo một instance mới và cho phép khởi tạo các thuộc tính của object với các giá trị cụ thể. Phương thức này luôn nhận self làm tham số đầu tiên, tham chiếu đến instance đang được tạo.

### #43. Sự khác biệt giữa instance method và class method trong Python là gì?
**Mức độ:** `Junior`

Instance method nhận self và hoạt động trên một instance cụ thể, trong khi class method (được decorate bằng @classmethod) nhận cls và hoạt động trên chính class đó. Class method hữu ích để tạo factory method hoặc sửa đổi các thuộc tính class được chia sẻ bởi tất cả các instance.

### #44. Decorator trong Python là gì?
**Mức độ:** `Junior`

Decorator là một hàm nhận một hàm khác làm tham số và trả về một hàm đã được sửa đổi, thường bằng cách thêm hành vi trước hoặc sau khi thực thi hàm gốc. Decorator cho phép áp dụng các phép biến đổi có thể tái sử dụng (logging, timing, validation) mà không cần sửa đổi mã của hàm được decorate.

### #45. Làm thế nào để tạo một decorator nhận tham số?
**Mức độ:** `Junior`

Để tạo một decorator có tham số, sử dụng một hàm ngoài nhận các tham số và trả về decorator thực sự. Kỹ thuật này bao gồm ba cấp độ hàm lồng nhau: hàm ngoài cho các tham số, decorator cho hàm đích và wrapper cho việc thực thi.

### #46. Mục đích của functools.wraps trong một decorator là gì?
**Mức độ:** `Junior`

functools.wraps bảo toàn metadata của hàm gốc (tên, docstring, annotation) trên hàm wrapper. Nếu không có decorator này, hàm được decorate sẽ mất bản sắc và hiển thị metadata của wrapper, gây phức tạp cho việc debug và tạo tài liệu tự động.

### #47. Generator trong Python là gì và từ khóa nào đặc trưng cho nó?
**Mức độ:** `Junior`

Generator là một hàm sử dụng từ khóa yield để tạo ra một chuỗi giá trị một cách lười biếng (lazy evaluation). Thay vì trả về tất cả các giá trị cùng lúc, nó tạo ra từng giá trị một, giúp tiết kiệm bộ nhớ cho các chuỗi lớn hoặc luồng dữ liệu vô hạn.

### #48. Lợi thế chính của generator so với list khi xử lý một file lớn là gì?
**Mức độ:** `Junior`

Một generator chỉ tải một phần tử tại một thời điểm trong bộ nhớ, trong khi một list tải tất cả dữ liệu. Đối với một file nhiều gigabyte, việc sử dụng generator giúp tránh làm bão hòa RAM và cho phép xử lý dữ liệu từng dòng một cách hiệu quả.

### #49. Làm thế nào để tạo một generator expression trong Python?
**Mức độ:** `Junior`

Generator expression sử dụng dấu ngoặc đơn thay vì dấu ngoặc vuông của list comprehension. Cú pháp giống nhau nhưng kết quả là một generator lười biếng thay vì một list trong bộ nhớ. Điều này cho phép áp dụng các phép biến đổi trên các chuỗi lớn mà không tiêu tốn toàn bộ bộ nhớ.

### #50. Context manager là gì và phải implement những phương thức nào?
**Mức độ:** `Junior`

Context manager xử lý việc thu nhận và giải phóng tài nguyên (file, kết nối, locks) với khối with. Nó implement __enter__ để khởi tạo và __exit__ để dọn dẹp. Điều này đảm bảo tài nguyên được giải phóng đúng cách ngay cả khi xảy ra exception.

### #51. Làm thế nào để tạo một context manager với decorator @contextmanager từ contextlib?
**Mức độ:** `Junior`

Decorator @contextmanager cho phép tạo một context manager với một hàm generator. Mã trước yield thực thi khi vào khối with, và mã sau yield thực thi khi thoát. Đây là một giải pháp thay thế ngắn gọn hơn cho việc implement các phương thức __enter__ và __exit__.

### #52. Lợi thế của việc sử dụng context manager để xử lý kết nối cơ sở dữ liệu là gì?
**Mức độ:** `Junior`

Context manager đảm bảo rằng kết nối sẽ được đóng tự động khi thoát khỏi khối with, ngay cả khi có exception xảy ra. Điều này ngăn chặn rò rỉ tài nguyên (kết nối chưa đóng) có thể làm cạn kiệt connection pool và làm giảm hiệu suất ứng dụng.

### #53. Type hinting trong Python là gì và tại sao nên sử dụng?
**Mức độ:** `Junior`

Type hinting cho phép chú thích các loại dự kiến cho tham số hàm và giá trị trả về. Mặc dù Python vẫn là ngôn ngữ động, nhưng các chú thích này cải thiện khả năng đọc mã, cho phép IDE autocomplete tốt hơn và tạo điều kiện thuận lợi cho việc phát hiện lỗi thông qua các công cụ như mypy.

### #54. Làm thế nào để chú thích một hàm nhận một list số nguyên và trả về dict từ string sang float?
**Mức độ:** `Junior`

Cú pháp đúng sử dụng các kiểu generic: list[int] cho một list số nguyên và dict[str, float] cho một dict. Từ Python 3.9, có thể sử dụng các kiểu built-in trực tiếp thay vì List và Dict từ module typing.

### #55. Optional và Union được dùng để làm gì trong module typing?
**Mức độ:** `Junior`

Union cho biết một biến có thể có nhiều kiểu khả thi (Union[int, str] có nghĩa là int hoặc str). Optional[T] là một viết tắt cho Union[T, None], cho biết một giá trị có thể là kiểu T hoặc None. Các kiểu này rất cần thiết để tài liệu hóa các API chấp nhận các giá trị tùy chọn.

### #56. Sự khác biệt giữa async def và def trong Python là gì?
**Mức độ:** `Junior`

async def định nghĩa một coroutine có thể bị tạm dừng bằng await để cho phép các task khác thực thi trong khi chờ các thao tác I/O. Một hàm bình thường (def) chặn việc thực thi cho đến khi trả về. Các coroutine rất cần thiết để viết mã đồng thời hiệu quả mà không cần thread.

### #57. Làm thế nào để chạy nhiều coroutine song song với asyncio?
**Mức độ:** `Junior`

asyncio.gather() cho phép chạy nhiều coroutine đồng thời và chờ tất cả hoàn thành. Nó trả về một list các kết quả theo thứ tự các coroutine được truyền vào. Đối với xử lý theo luồng, asyncio.as_completed() cho phép xử lý các kết quả khi chúng sẵn sàng.

### #58. Khi nào nên sử dụng async/await thay vì multithreading trong Python?
**Mức độ:** `Junior`

async/await lý tưởng cho các tác vụ I/O-bound (network request, đọc file, truy cập DB) vì nó cho phép concurrency mà không có overhead của thread. Multithreading thích hợp hơn cho các tác vụ CPU-bound, dù GIL hạn chế hiệu quả của nó. Để có CPU parallelism thực sự, hãy sử dụng multiprocessing.

### #59. File __init__.py trong một Python package là gì?
**Mức độ:** `Junior`

File __init__.py đánh dấu một thư mục là một Python package có thể import được. Nó có thể trống hoặc chứa mã khởi tạo, định nghĩa __all__ để kiểm soát các import bằng *, và phơi bày một public API đơn giản hóa. Từ Python 3.3, namespace packages cho phép bỏ qua file này.

### #60. Sự khác biệt giữa import tương đối và import tuyệt đối trong Python là gì?
**Mức độ:** `Junior`

Một import tuyệt đối sử dụng đường dẫn đầy đủ từ gốc dự án (from mypackage.module import func), trong khi import tương đối sử dụng dấu chấm để điều hướng từ module hiện tại (from .module import func hoặc from ..sibling import func). Import tuyệt đối thường được ưa chuộng vì sự rõ ràng.

### #61. Python virtual environment là gì và tại sao nên sử dụng?
**Mức độ:** `Junior`

Virtual environment là một thư mục biệt lập chứa một cài đặt Python độc lập với các package riêng. Nó cho phép có các phiên bản dependency khác nhau cho mỗi dự án, tránh xung đột giữa các dự án. Đây là một thực hành thiết yếu để đảm bảo tính tái lập của các môi trường phát triển.

### #62. Sự khác biệt giữa venv và virtualenv để tạo virtual environment là gì?
**Mức độ:** `Junior`

venv là module chuẩn được tích hợp sẵn trong Python 3.3+ (python -m venv), trong khi virtualenv là package bên thứ ba cũ hơn nhưng linh hoạt hơn. venv đủ cho hầu hết các trường hợp, virtualenv cung cấp các tính năng bổ sung như tạo environment cho các phiên bản Python khác nhau.

### #63. Vai trò của file requirements.txt trong một dự án Python là gì?
**Mức độ:** `Junior`

File requirements.txt liệt kê các dependency của dự án cùng với phiên bản (pandas==2.0.0 hoặc pandas>=1.5). Nó cho phép tái tạo environment bằng pip install -r requirements.txt, đảm bảo tất cả developer và môi trường production sử dụng cùng phiên bản package.

### #64. Cách sử dụng @staticmethod và khi nào nên ưu tiên hơn @classmethod?
**Mức độ:** `Junior`

@staticmethod tạo một method không có quyền truy cập vào instance (self) hay class (cls). Nó hoạt động như một hàm bình thường nhưng được liên kết logic với class. Sử dụng @staticmethod khi method không cần truy cập các thuộc tính của class hoặc instance, @classmethod khi cần truy cập class.

### #65. Đa kế thừa trong Python là gì và MRO (Method Resolution Order) hoạt động như thế nào?
**Mức độ:** `Junior`

Đa kế thừa cho phép một class kế thừa từ nhiều class cha. MRO xác định thứ tự tìm kiếm method bằng thuật toán C3 linearization. Python duyệt các class cha từ trái sang phải, sau đó theo chiều sâu, tránh lặp lại. Kiểm tra MRO với ClassName.__mro__ hoặc ClassName.mro().
