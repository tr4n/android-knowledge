# 02. LINQ & Delegates

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — Delegate trong C# là gì?
- **#27** (`Junior`) — Cú pháp đúng để khai báo một biểu thức lambda đơn giản là gì?
- **#28** (`Junior`) — Nên dùng generic delegate nào cho một method nhận một int và trả về một string?
- **#29** (`Junior`) — Sự khác biệt chính giữa Func và Action là gì?
- **#30** (`Junior`) — LINQ là viết tắt của cụm từ nào?
- **#31** (`Junior`) — Nên sử dụng phương thức LINQ nào để lọc một collection dựa trên một điều kiện?
- **#32** (`Junior`) — Phương thức Select trong LINQ dùng để làm gì?
- **#33** (`Junior`) — Phương thức LINQ nào trả về một phần tử duy nhất và ném ra ngoại lệ nếu có không hoặc nhiều phần tử?
- **#34** (`Junior`) — Lợi thế chính của việc sử dụng LINQ thay vì vòng lặp foreach là gì?
- **#35** (`Junior`) — Sự khác biệt giữa query syntax và method syntax trong LINQ là gì?
- **#36** (`Junior`) — Phương thức Any() không có tham số trả về gì?
- **#37** (`Junior`) — Phương thức LINQ nào cho phép bỏ qua N phần tử đầu tiên của một chuỗi?
- **#38** (`Junior`) — SelectMany cho phép bạn làm gì trong LINQ?
- **#39** (`Junior`) — Nên dùng phương thức LINQ nào để sắp xếp một tập hợp theo thứ tự giảm dần?
- **#40** (`Junior`) — Phương thức Distinct() làm gì trong LINQ?
- **#41** (`Junior`) — Làm thế nào để kết hợp nhiều điều kiện lọc trong LINQ?
- **#42** (`Junior`) — event trong C# là gì?
- **#43** (`Junior`) — Khi nào nên sử dụng Func<T> thay vì một delegate tùy chỉnh?
- **#44** (`Junior`) — Từ khóa let cho phép làm gì trong cú pháp truy vấn LINQ?
- **#45** (`Junior`) — Tại sao nên tránh gọi ToList() hoặc ToArray() quá sớm trong một chuỗi LINQ?

---

## Câu hỏi & Câu trả lời nhanh

### #26. Delegate trong C# là gì?
**Mức độ:** `Junior`

Delegate là một kiểu đại diện cho các tham chiếu đến method có một chữ ký cụ thể. Nó cho phép truyền method như tham số, lưu trữ chúng trong biến và gọi chúng một cách động. Delegate là nền tảng của event và callback trong C#, mang lại sự linh hoạt thiết yếu cho lập trình hướng sự kiện và các mẫu thiết kế như Strategy hoặc Observer.

### #27. Cú pháp đúng để khai báo một biểu thức lambda đơn giản là gì?
**Mức độ:** `Junior`

Cú pháp (x) => x * 2 là dạng đúng cho một biểu thức lambda. Ký hiệu => (gọi là "lambda operator") tách các tham số khỏi biểu thức hoặc thân method. Cú pháp ngắn gọn này cho phép tạo các hàm ẩn danh inline, rất hữu ích với LINQ hoặc để truyền hành vi như tham số. Có thể bỏ dấu ngoặc quanh tham số nếu chỉ có một tham số.

### #28. Nên dùng generic delegate nào cho một method nhận một int và trả về một string?
**Mức độ:** `Junior`

Func<int, string> là generic delegate phù hợp vì Func được dùng cho các method trả về một giá trị. Quy ước là tham số kiểu cuối cùng đại diện cho kiểu trả về, còn các tham số trước đó đại diện cho các tham số đầu vào. Func có thể nhận tối đa 16 tham số đầu vào. Đối với các method không có giá trị trả về, nên dùng Action thay vì Func.

### #29. Sự khác biệt chính giữa Func và Action là gì?
**Mức độ:** `Junior`

Func trả về một giá trị trong khi Action không trả về gì (void). Func được dùng cho các thao tác biến đổi hoặc tính toán tạo ra một kết quả, chẳng hạn như projection LINQ hoặc chuyển đổi. Action được dùng cho các thao tác có tác dụng phụ mà không trả về giá trị, chẳng hạn như hiển thị, sửa đổi trạng thái hoặc callback của event. Lựa chọn này ảnh hưởng đến thiết kế và khả năng kiểm thử của mã.

### #30. LINQ là viết tắt của cụm từ nào?
**Mức độ:** `Junior`

LINQ là viết tắt của Language Integrated Query (truy vấn tích hợp ngôn ngữ). Đây là một tính năng quan trọng của C# cho phép viết các truy vấn trên các tập hợp dữ liệu trực tiếp trong mã, với cú pháp khai báo và type-safe. LINQ hợp nhất việc truy vấn các nguồn dữ liệu khác nhau (tập hợp trong bộ nhớ, cơ sở dữ liệu, XML, v.v.) bằng một API nhất quán, qua đó cải thiện khả năng đọc và bảo trì của mã.

### #31. Nên sử dụng phương thức LINQ nào để lọc một collection dựa trên một điều kiện?
**Mức độ:** `Junior`

Where là phương thức LINQ cơ bản để lọc các phần tử của collection dựa trên một predicate. Nó trả về một IEnumerable chỉ chứa các phần tử thỏa mãn điều kiện được chỉ định. Where sử dụng đánh giá lười (lazy evaluation), nghĩa là việc lọc chỉ được thực hiện khi thực sự duyệt qua kết quả, từ đó tối ưu hóa hiệu năng. Đây là một trong những phương thức được sử dụng nhiều nhất trong LINQ.

### #32. Phương thức Select trong LINQ dùng để làm gì?
**Mức độ:** `Junior`

Select được dùng để biến đổi hoặc chiếu từng phần tử của collection thành một dạng mới. Nó tương đương với hàm map trong các ngôn ngữ khác. Select cho phép trích xuất các thuộc tính cụ thể, tạo đối tượng ẩn danh hoặc chuyển đổi kiểu. Phương thức này rất cần thiết để định hình dữ liệu theo nhu cầu của ứng dụng, chẳng hạn như chỉ trích xuất tên từ danh sách người dùng hoặc tính toán các giá trị dẫn xuất.

### #33. Phương thức LINQ nào trả về một phần tử duy nhất và ném ra ngoại lệ nếu có không hoặc nhiều phần tử?
**Mức độ:** `Junior`

Single trả về phần tử duy nhất của chuỗi và ném ra InvalidOperationException nếu không có phần tử nào hoặc có nhiều phần tử. Phương thức này hữu ích để diễn đạt rõ ràng ý định rằng phải có chính xác một phần tử khớp. Để có một lựa chọn an toàn hơn trả về null thay vì ném ngoại lệ khi không tồn tại, có SingleOrDefault. First và FirstOrDefault hoạt động khác vì chúng chấp nhận các chuỗi có nhiều phần tử.

### #34. Lợi thế chính của việc sử dụng LINQ thay vì vòng lặp foreach là gì?
**Mức độ:** `Junior`

LINQ cung cấp cú pháp khai báo và giàu tính diễn đạt giúp cải thiện khả năng đọc hiểu của mã. Thay vì mô tả cách lặp (mệnh lệnh), LINQ cho phép diễn đạt điều bạn muốn đạt được (khai báo). Điều này giảm mã boilerplate, hạ thấp rủi ro lỗi, giúp bảo trì dễ dàng và làm cho ý định của mã được hiểu ngay lập tức. Ngoài ra, LINQ sử dụng đánh giá lười và có thể được tối ưu hóa bởi trình biên dịch hoặc provider (như LINQ to SQL).

### #35. Sự khác biệt giữa query syntax và method syntax trong LINQ là gì?
**Mức độ:** `Junior`

Query syntax giống SQL với các từ khóa như from, where, select, trong khi method syntax sử dụng các phương thức mở rộng được nối chuỗi với lambda. Cả hai tương đương về hiệu năng vì query syntax được chuyển đổi thành method syntax tại thời điểm biên dịch. Query syntax có thể dễ đọc hơn đối với các truy vấn phức tạp có join và group, nhưng method syntax mang lại nhiều linh hoạt hơn và quyền truy cập vào tất cả các phép toán LINQ. Lựa chọn thường phụ thuộc vào sở thích của nhóm.

### #36. Phương thức Any() không có tham số trả về gì?
**Mức độ:** `Junior`

Any() không có tham số trả về true nếu chuỗi chứa ít nhất một phần tử, ngược lại trả về false. Đây là một phương thức rất hiệu quả vì nó dừng ngay khi tìm thấy một phần tử, mà không cần duyệt toàn bộ tập hợp. Any() được ưu tiên hơn Count() > 0 để kiểm tra sự tồn tại của phần tử vì nó tránh việc đếm tất cả các phần tử. Với một vị từ, Any(predicate) kiểm tra xem có ít nhất một phần tử thỏa mãn điều kiện được chỉ định hay không.

### #37. Phương thức LINQ nào cho phép bỏ qua N phần tử đầu tiên của một chuỗi?
**Mức độ:** `Junior`

Skip(n) cho phép bỏ qua n phần tử đầu tiên của một chuỗi và trả về các phần tử còn lại. Phương thức này thường được sử dụng kết hợp với Take để triển khai phân trang (Skip cho offset, Take cho giới hạn). Ví dụ, để hiển thị trang 3 với 10 phần tử mỗi trang, bạn sẽ dùng Skip(20).Take(10). Skip cũng hỗ trợ đánh giá lười (lazy evaluation), giúp tối ưu hiệu năng cho các tập hợp lớn.

### #38. SelectMany cho phép bạn làm gì trong LINQ?
**Mức độ:** `Junior`

SelectMany làm phẳng (flatten) một chuỗi của các chuỗi thành một chuỗi duy nhất. Ví dụ, nếu mỗi phần tử chứa một danh sách, SelectMany kết hợp tất cả các danh sách này thành một tập hợp phẳng duy nhất. Nó tương đương với Select theo sau bởi Flatten trong các ngôn ngữ khác. SelectMany đặc biệt hữu ích để điều hướng qua các cấu trúc phân cấp đối tượng, chẳng hạn như lấy tất cả các mục từ tất cả đơn hàng của tất cả khách hàng trong một truy vấn duy nhất.

### #39. Nên dùng phương thức LINQ nào để sắp xếp một tập hợp theo thứ tự giảm dần?
**Mức độ:** `Junior`

OrderByDescending là phương thức chuyên dụng để sắp xếp giảm dần theo một khóa sắp xếp được chỉ định. Nó trả về một IOrderedEnumerable, cho phép sau đó áp dụng ThenBy hoặc ThenByDescending cho các lần sắp xếp thứ cấp. Để sắp xếp tăng dần, nên dùng OrderBy. Cần lưu ý rằng OrderByDescending tạo ra một chuỗi đã sắp xếp mới mà không sửa đổi tập hợp gốc, qua đó tôn trọng nguyên tắc bất biến (immutability) của LINQ.

### #40. Phương thức Distinct() làm gì trong LINQ?
**Mức độ:** `Junior`

Distinct() loại bỏ các phần tử trùng lặp khỏi một chuỗi và trả về các giá trị duy nhất. Theo mặc định, nó sử dụng bộ so sánh bằng mặc định của kiểu (thường là Equals và GetHashCode). Đối với các đối tượng tùy chỉnh hoặc tiêu chí phân biệt cụ thể, có thể cung cấp một IEqualityComparer tùy chỉnh. Distinct hữu ích để làm sạch dữ liệu, lấy danh sách các giá trị duy nhất hoặc chuẩn bị dữ liệu cho các phép join hay nhóm (grouping).

### #41. Làm thế nào để kết hợp nhiều điều kiện lọc trong LINQ?
**Mức độ:** `Junior`

Nhiều điều kiện có thể được kết hợp trong một Where duy nhất bằng các toán tử logic (&&, ||), hoặc bằng cách nối chuỗi nhiều câu lệnh Where. Cả hai cách tiếp cận đều tương đương về mặt kết quả. Việc nối chuỗi nhiều câu lệnh Where có thể cải thiện khả năng đọc đối với các điều kiện phức tạp và cho phép tổ chức mã theo hướng mô-đun hơn. Toán tử && (AND logic) đảm bảo tất cả các điều kiện đều đúng, trong khi || (OR logic) kiểm tra rằng ít nhất một điều kiện được thỏa mãn.

### #42. event trong C# là gì?
**Mức độ:** `Junior`

event là một thành viên đặc biệt dựa trên delegate cho phép một lớp thông báo cho các lớp khác khi một hành động đáng chú ý xảy ra. Event triển khai mẫu Observer và đảm bảo tính đóng gói bằng cách ngăn các bên đăng ký bên ngoài kích hoạt sự kiện hoặc gán lại các handler của nó. Chỉ lớp khai báo event mới có thể kích hoạt nó. Event là nền tảng cho lập trình hướng sự kiện, UI và kiến trúc tách rời.

### #43. Khi nào nên sử dụng Func<T> thay vì một delegate tùy chỉnh?
**Mức độ:** `Junior`

Func<T> được ưu tiên cho các trường hợp generic đơn giản vì nó tránh việc khai báo các kiểu delegate tùy chỉnh, do đó giảm mã boilerplate. Delegate tùy chỉnh là hợp lý khi tên kiểu mang lại giá trị ngữ nghĩa quan trọng cho lĩnh vực nghiệp vụ, hoặc cho các chữ ký phức tạp với nhiều tham số mà sự rõ ràng là rất quan trọng. Trong hầu hết các trường hợp, Func và Action là đủ và lập trình viên C# có thể hiểu ngay lập tức.

### #44. Từ khóa let cho phép làm gì trong cú pháp truy vấn LINQ?
**Mức độ:** `Junior`

Từ khóa let cho phép lưu trữ kết quả của một biểu thức con và tái sử dụng nó trong phần còn lại của truy vấn mà không cần tính toán lại. Điều này cải thiện khả năng đọc bằng cách đặt tên cho các phép tính trung gian và tối ưu hóa hiệu năng bằng cách tránh việc đánh giá nhiều lần cùng một biểu thức. let đặc biệt hữu ích cho các phép tính phức tạp hoặc tốn kém cần được sử dụng trong nhiều mệnh đề (where, orderby, select). Không có tương đương trực tiếp trong cú pháp method.

### #45. Tại sao nên tránh gọi ToList() hoặc ToArray() quá sớm trong một chuỗi LINQ?
**Mức độ:** `Junior`

Việc gọi ToList() hoặc ToArray() buộc truy vấn được đánh giá ngay lập tức và làm mất lợi ích của đánh giá lười (lazy evaluation). Điều này có thể làm giảm hiệu năng bằng cách liệt kê và lưu trữ tất cả kết quả trong bộ nhớ, ngay cả khi các thao tác tiếp theo lọc hoặc giới hạn dữ liệu nhiều hơn. Tốt hơn là nên giữ IEnumerable cho đến khi dữ liệu cuối cùng thực sự cần thiết, qua đó cho phép provider LINQ tối ưu hóa toàn bộ chuỗi thao tác.
