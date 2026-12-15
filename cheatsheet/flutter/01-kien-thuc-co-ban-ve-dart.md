# 01. Kiến thức cơ bản về Dart

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Sự khác biệt giữa var và dynamic trong Dart là gì?
- **#2** (`Junior`) — Sự khác biệt giữa const và final trong Dart là gì?
- **#3** (`Junior`) — Hậu tố ? trong kiểu Dart như String? có nghĩa là gì?
- **#4** (`Junior`) — Toán tử nào nên được dùng để truy cập an toàn một thuộc tính của đối tượng có thể null?
- **#5** (`Junior`) — Toán tử ?? làm gì trong Dart?
- **#6** (`Junior`) — Các kiểu số cơ bản trong Dart là gì?
- **#7** (`Junior`) — Làm thế nào để tạo một list rỗng và có kiểu trong Dart?
- **#8** (`Junior`) — Sự khác biệt giữa List, Set và Map trong Dart là gì?
- **#9** (`Junior`) — Làm thế nào để thêm một phần tử vào Map trong Dart?
- **#10** (`Junior`) — Toán tử spread (...) làm gì trong Dart?
- **#11** (`Junior`) — Làm thế nào để khai báo một hàm với tham số được đặt tên tùy chọn trong Dart?
- **#12** (`Junior`) — Cú pháp của arrow function trong Dart là gì?
- **#13** (`Junior`) — Closure trong Dart là gì?
- **#14** (`Junior`) — Câu lệnh switch trong Dart hoạt động như thế nào với pattern matching?
- **#15** (`Junior`) — Sự khác biệt giữa for-in và forEach trong Dart là gì?
- **#16** (`Junior`) — Toán tử ! (bang operator) làm gì với một biến nullable?
- **#17** (`Junior`) — Làm thế nào để khai báo một biến với late trong Dart và khi nào dùng nó?
- **#18** (`Junior`) — Làm thế nào để dùng toán tử cascade (..) trong Dart?
- **#19** (`Junior`) — Sự khác biệt giữa == và identical() trong Dart là gì?
- **#20** (`Junior`) — Làm thế nào để dùng nội suy chuỗi trong Dart?
- **#21** (`Junior`) — Kiểu trả về của một hàm không bao giờ trả về bình thường trong Dart là gì?
- **#22** (`Junior`) — Làm thế nào để tạo một enum với giá trị tùy chỉnh trong Dart?
- **#23** (`Junior`) — Làm thế nào để dùng records trong Dart để nhóm các giá trị?
- **#24** (`Junior`) — Sự khác biệt giữa tham số vị trí tùy chọn [] và tham số được đặt tên {} là gì?
- **#25** (`Junior`) — Toán tử ??= hoạt động như thế nào trong Dart?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Sự khác biệt giữa var và dynamic trong Dart là gì?
**Mức độ:** `Junior`

var xác định kiểu tại thời điểm biên dịch dựa trên giá trị được gán và giữ cố định sau đó, trong khi dynamic cho phép thay đổi kiểu vào bất kỳ lúc nào khi chạy. Sử dụng var khi đã biết kiểu mang lại an toàn kiểu tốt hơn và hiệu suất tối ưu vì trình biên dịch có thể thực hiện kiểm tra tĩnh.

### #2. Sự khác biệt giữa const và final trong Dart là gì?
**Mức độ:** `Junior`

final cho phép gán một giá trị chỉ một lần, nhưng giá trị này có thể được xác định khi chạy. const tạo một hằng số tại thời điểm biên dịch mà giá trị phải được biết trước khi thực thi. const hạn chế hơn và cho phép tối ưu hóa bổ sung vì các đối tượng const được chuẩn hóa và chia sẻ trong bộ nhớ.

### #3. Hậu tố ? trong kiểu Dart như String? có nghĩa là gì?
**Mức độ:** `Junior`

Hậu tố ? cho biết một biến có thể chứa null ngoài giá trị bình thường của nó. Đây là nền tảng của null safety được giới thiệu trong Dart 2.12. Không có hậu tố này, biến không bao giờ có thể là null, loại bỏ NullPointerException tại thời điểm biên dịch. Cách tiếp cận này đảm bảo lỗi null được phát hiện trước khi thực thi.

### #4. Toán tử nào nên được dùng để truy cập an toàn một thuộc tính của đối tượng có thể null?
**Mức độ:** `Junior`

Toán tử ?. (null-aware access) cho phép truy cập một thuộc tính chỉ khi đối tượng không null. Nếu đối tượng là null, toàn bộ biểu thức trả về null thay vì ném ngoại lệ. Điều này tránh các kiểm tra thủ công if (obj != null) và làm cho mã ngắn gọn, dễ đọc hơn trong khi vẫn duy trì null safety.

### #5. Toán tử ?? làm gì trong Dart?
**Mức độ:** `Junior`

Toán tử ?? (null coalescing) trả về giá trị bên trái nếu nó không null, ngược lại trả về giá trị bên phải. Đây là một thay thế ngắn gọn cho biểu thức điều kiện ba ngôi đối với giá trị null. Ví dụ, name ?? 'Anonymous' trả về name nếu không null, ngược lại 'Anonymous'. Toán tử này thường được dùng để cung cấp giá trị mặc định.

### #6. Các kiểu số cơ bản trong Dart là gì?
**Mức độ:** `Junior`

Dart sử dụng int cho số nguyên và double cho số dấu phẩy động. num là kiểu cha có thể chứa cả hai. Không giống các ngôn ngữ khác, không có các kiểu như float, long hay short. int trong Dart có thể biểu diễn số nguyên lớn tùy ý ở chế độ native, trong khi khi biên dịch sang JavaScript thì bị giới hạn ở 53 bit.

### #7. Làm thế nào để tạo một list rỗng và có kiểu trong Dart?
**Mức độ:** `Junior`

Trong Dart, một list rỗng có kiểu được tạo bằng List<Type>.empty() hoặc đơn giản hơn là <Type>[]. Cú pháp [] tạo một list growable theo mặc định. Đối với list kích thước cố định, dùng List.filled(length, value). Việc gán kiểu generic đảm bảo chỉ các phần tử đúng kiểu mới có thể được thêm vào, mang lại an toàn kiểu tại thời điểm biên dịch.

### #8. Sự khác biệt giữa List, Set và Map trong Dart là gì?
**Mức độ:** `Junior`

List là một collection có thứ tự cho phép trùng lặp, truy cập theo chỉ mục. Set là một collection không có thứ tự gồm các phần tử duy nhất, lý tưởng để kiểm tra thành viên. Map là một collection các cặp khóa-giá trị trong đó mỗi khóa là duy nhất. Lựa chọn tùy thuộc vào trường hợp sử dụng: List cho thứ tự, Set cho tính duy nhất, Map cho liên kết.

### #9. Làm thế nào để thêm một phần tử vào Map trong Dart?
**Mức độ:** `Junior`

Trong Dart, một phần tử được thêm vào Map với cú pháp map[key] = value hoặc map.addAll({key: value}) cho nhiều mục. Phương thức putIfAbsent(key, () => value) chỉ thêm nếu khóa chưa tồn tại. Nếu khóa đã tồn tại, giá trị sẽ bị thay thế. Map có thể thay đổi theo mặc định trừ khi được khai báo const.

### #10. Toán tử spread (...) làm gì trong Dart?
**Mức độ:** `Junior`

Toán tử spread (...) cho phép chèn tất cả các phần tử của một collection vào một collection khác. Ví dụ, [1, 2, ...list] chèn tất cả phần tử của list sau 1 và 2. Phiên bản null-aware ...? bỏ qua collection nếu nó null. Toán tử này rất hữu ích để kết hợp các list hoặc tạo bản sao đã sửa đổi của các collection hiện có.

### #11. Làm thế nào để khai báo một hàm với tham số được đặt tên tùy chọn trong Dart?
**Mức độ:** `Junior`

Tham số được đặt tên được khai báo trong dấu ngoặc nhọn {} và tùy chọn theo mặc định. Chúng có thể có giá trị mặc định hoặc được đánh dấu required. Lời gọi được thực hiện với tên: giá trị. Tham số vị trí tùy chọn dùng []. Tham số được đặt tên cải thiện khả năng đọc, đặc biệt với nhiều tham số hoặc boolean.

### #12. Cú pháp của arrow function trong Dart là gì?
**Mức độ:** `Junior`

Cú pháp mũi tên => expression là cách viết tắt của { return expression; }. Nó chỉ có thể chứa một biểu thức duy nhất mà kết quả được trả về tự động. Ví dụ, int double(int x) => x * 2. Cú pháp này làm cho mã ngắn gọn hơn đối với các hàm đơn giản và được dùng rộng rãi với callback và getter.

### #13. Closure trong Dart là gì?
**Mức độ:** `Junior`

Closure là một hàm nắm bắt và giữ quyền truy cập đến các biến trong scope bao quanh nó, ngay cả sau khi scope đó kết thúc thực thi. Trong Dart, tất cả các hàm đều là closure. Điều này cho phép tạo các hàm có trạng thái được đóng gói, hữu ích cho callback, factory function và lập trình hàm.

### #14. Câu lệnh switch trong Dart hoạt động như thế nào với pattern matching?
**Mức độ:** `Junior`

Từ Dart 3, switch hỗ trợ pattern matching nâng cao với các pattern kiểu, giá trị, list và đối tượng. Biểu thức switch có thể trả về giá trị. Các pattern cho phép phân rã và khớp các cấu trúc phức tạp. Từ khóa when thêm các điều kiện bảo vệ. Đây là một bước tiến lớn so với switch cổ điển chỉ giới hạn ở hằng số.

### #15. Sự khác biệt giữa for-in và forEach trong Dart là gì?
**Mức độ:** `Junior`

for-in là một vòng lặp cho phép break và continue, và hỗ trợ async/await trực tiếp. forEach là một phương thức callback không cho phép break/continue và không hỗ trợ await dễ dàng. for-in thường được ưa chuộng vì tính linh hoạt và hiệu suất tốt hơn một chút. forEach hữu ích cho các thao tác đơn giản trên mỗi phần tử.

### #16. Toán tử ! (bang operator) làm gì với một biến nullable?
**Mức độ:** `Junior`

Toán tử ! khẳng định rằng giá trị không null và chuyển nó thành kiểu non-nullable. Nếu giá trị là null khi chạy, một ngoại lệ sẽ được ném ra. Nó nên được dùng thận trọng, chỉ khi chắc chắn giá trị không null. Việc lạm dụng bang operator có thể tái xuất hiện các lỗi sập liên quan đến null.

### #17. Làm thế nào để khai báo một biến với late trong Dart và khi nào dùng nó?
**Mức độ:** `Junior`

Từ khóa late chỉ ra rằng một biến non-nullable sẽ được khởi tạo sau khi khai báo nhưng trước khi sử dụng. Nó hữu ích cho khởi tạo trễ, các biến thể hiện được khởi tạo trong initState, hoặc các phép tính tốn kém. Lỗi khi chạy xảy ra nếu truy cập một biến late chưa được khởi tạo.

### #18. Làm thế nào để dùng toán tử cascade (..) trong Dart?
**Mức độ:** `Junior`

Toán tử cascade (..) cho phép thực hiện nhiều thao tác trên cùng một đối tượng mà không lặp lại tham chiếu của nó. Mỗi thao tác trả về đối tượng gốc, cho phép nối chuỗi các lời gọi. Ví dụ, list..add(1)..add(2)..clear(). Phiên bản null-aware ?.. xử lý các đối tượng nullable. Nó hữu ích để cấu hình đối tượng hoặc builder pattern.

### #19. Sự khác biệt giữa == và identical() trong Dart là gì?
**Mức độ:** `Junior`

Toán tử == so sánh sự bằng nhau về giá trị (có thể được ghi đè trong các lớp). identical() so sánh danh tính trong bộ nhớ, kiểm tra xem hai tham chiếu có trỏ đến chính xác cùng một đối tượng hay không. Đối với kiểu nguyên thủy, == và identical thường tương đương. Đối với đối tượng, identical chỉ trả về true cho cùng một thể hiện trong bộ nhớ.

### #20. Làm thế nào để dùng nội suy chuỗi trong Dart?
**Mức độ:** `Junior`

Nội suy chuỗi trong Dart sử dụng ký hiệu $ theo sau là tên biến ($variable) hoặc ${expression} cho các biểu thức phức tạp. Nó dễ đọc và hiệu quả hơn nối chuỗi bằng +. Các biểu thức có thể bao gồm lời gọi phương thức, phép tính hoặc truy cập thuộc tính. toString() được gọi tự động trên các giá trị không phải String.

### #21. Kiểu trả về của một hàm không bao giờ trả về bình thường trong Dart là gì?
**Mức độ:** `Junior`

Kiểu Never chỉ ra rằng một hàm không bao giờ trả về bình thường: nó luôn ném ngoại lệ hoặc rơi vào vòng lặp vô hạn. Nó hữu ích cho các hàm lỗi nghiêm trọng hoặc các assertion. Trình biên dịch có thể dùng thông tin này để phân tích luồng và phát hiện mã chết sau lời gọi đến một hàm Never.

### #22. Làm thế nào để tạo một enum với giá trị tùy chỉnh trong Dart?
**Mức độ:** `Junior`

Từ Dart 2.17, các enum có thể có trường, hàm tạo và phương thức. Khai báo các trường final, một hàm tạo const, rồi các giá trị với đối số của chúng. Ví dụ, enum Status { active('A'), inactive('I'); final String code; const Status(this.code); }. Điều này cho phép liên kết dữ liệu phong phú với các giá trị enum.

### #23. Làm thế nào để dùng records trong Dart để nhóm các giá trị?
**Mức độ:** `Junior`

Records, được giới thiệu trong Dart 3, cho phép tạo các tuple bất biến có kiểu với cú pháp (type1, type2) hoặc (name1: type1, name2: type2) cho các trường được đặt tên. Chúng hỗ trợ sự bằng nhau về cấu trúc và pattern matching. Ví dụ, (String, int) point = ('x', 10). Records hữu ích để trả về nhiều giá trị từ một hàm.

### #24. Sự khác biệt giữa tham số vị trí tùy chọn [] và tham số được đặt tên {} là gì?
**Mức độ:** `Junior`

Tham số vị trí tùy chọn [] phải được truyền theo thứ tự và được truy cập theo vị trí. Tham số được đặt tên {} được truyền với tên: giá trị theo bất kỳ thứ tự nào. Bạn không thể trộn lẫn cả hai trong cùng một hàm. Tham số được đặt tên cải thiện khả năng đọc cho các hàm có nhiều đối số hoặc boolean.

### #25. Toán tử ??= hoạt động như thế nào trong Dart?
**Mức độ:** `Junior`

Toán tử ??= (null-aware assignment) gán một giá trị cho biến chỉ khi nó là null. Ví dụ, name ??= 'Default' chỉ gán 'Default' nếu name là null. Nó tương đương với name = name ?? 'Default' nhưng ngắn gọn hơn. Toán tử này hữu ích cho khởi tạo trễ và các giá trị mặc định có điều kiện.
