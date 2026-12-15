# 09. Kiến thức cơ bản về ngôn ngữ Kotlin cho Android

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 24 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#223** (`Junior`) — Sự khác biệt giữa 'var' và 'val' trong Kotlin là gì?
- **#224** (`Junior`) — Toán tử '?' sau một kiểu trong Kotlin có nghĩa là gì?
- **#225** (`Junior`) — Toán tử '!!' trong Kotlin làm gì?
- **#226** (`Junior`) — Toán tử Elvis '?:' trong Kotlin được dùng để làm gì?
- **#227** (`Junior`) — Data class trong Kotlin là gì?
- **#228** (`Junior`) — Cú pháp để tạo một data class trong Kotlin là gì?
- **#229** (`Junior`) — Biểu thức 'when' trong Kotlin là gì?
- **#230** (`Junior`) — Làm thế nào để sử dụng 'when' không có đối số trong Kotlin?
- **#231** (`Junior`) — Extension function trong Kotlin là gì?
- **#232** (`Junior`) — Làm thế nào để định nghĩa một extension function trên class String?
- **#233** (`Junior`) — Companion object trong Kotlin là gì?
- **#234** (`Junior`) — Sự khác biệt giữa 'object' và 'class' trong Kotlin là gì?
- **#235** (`Junior`) — Hàm 'apply' trong Kotlin được dùng để làm gì?
- **#236** (`Junior`) — Sự khác biệt giữa 'let' và 'apply' là gì?
- **#237** (`Junior`) — Hàm 'run' trong Kotlin được dùng để làm gì?
- **#238** (`Junior`) — Sự khác biệt giữa 'with' và 'apply' là gì?
- **#239** (`Junior`) — Hàm 'also' trong Kotlin được dùng để làm gì?
- **#240** (`Junior`) — String template trong Kotlin là gì?
- **#241** (`Junior`) — Làm thế nào để chèn một biểu thức phức tạp vào string template?
- **#242** (`Junior`) — Smart cast trong Kotlin là gì?
- **#243** (`Junior`) — Smart cast hoạt động như thế nào với toán tử 'is'?
- **#244** (`Junior`) — Toán tử '?.' (safe call) trong Kotlin là gì?
- **#245** (`Junior`) — Chức năng của '?.let { }' trong Kotlin là gì?
- **#246** (`Junior`) — Làm thế nào để tạo một singleton trong Kotlin?

---

## Câu hỏi & Câu trả lời nhanh

### #223. Sự khác biệt giữa 'var' và 'val' trong Kotlin là gì?
**Mức độ:** `Junior`

'var' khai báo một biến mutable (có thể thay đổi), trong khi 'val' khai báo một biến immutable (chỉ đọc). Khuyến nghị sử dụng 'val' theo mặc định để khuyến khích tính bất biến và tránh bug.

### #224. Toán tử '?' sau một kiểu trong Kotlin có nghĩa là gì?
**Mức độ:** `Junior`

Toán tử '?' chỉ ra rằng biến có thể chứa null. Ví dụ, 'String?' có nghĩa là biến có thể là String hoặc null. Đây là cơ sở của hệ thống null safety của Kotlin.

### #225. Toán tử '!!' trong Kotlin làm gì?
**Mức độ:** `Junior`

Toán tử '!!' (not-null assertion) buộc trình biên dịch coi một giá trị nullable là non-null. Nếu giá trị là null, một NullPointerException sẽ được ném ra. Chỉ sử dụng khi bạn chắc chắn rằng giá trị không phải null.

### #226. Toán tử Elvis '?:' trong Kotlin được dùng để làm gì?
**Mức độ:** `Junior`

Toán tử Elvis '?:' cung cấp một giá trị mặc định nếu biểu thức bên trái là null. Ví dụ: 'val length = name?.length ?: 0' trả về 0 nếu name là null.

### #227. Data class trong Kotlin là gì?
**Mức độ:** `Junior`

Data class là một class được thiết kế đặc biệt để chứa dữ liệu. Trình biên dịch tự động tạo ra các hàm equals(), hashCode(), toString(), copy() và componentN() cho destructuring.

### #228. Cú pháp để tạo một data class trong Kotlin là gì?
**Mức độ:** `Junior`

Sử dụng từ khóa 'data' trước 'class'. Một data class phải có ít nhất một tham số trong primary constructor của nó. Ví dụ: 'data class User(val name: String, val age: Int)'.

### #229. Biểu thức 'when' trong Kotlin là gì?
**Mức độ:** `Junior`

Biểu thức 'when' là phiên bản cải tiến của 'switch' trong Java tại Kotlin. Nó có thể được sử dụng như một biểu thức (trả về giá trị) và hỗ trợ các điều kiện phức tạp, ranges và kiểm tra kiểu.

### #230. Làm thế nào để sử dụng 'when' không có đối số trong Kotlin?
**Mức độ:** `Junior`

Bạn có thể sử dụng 'when' không có đối số như một loạt các điều kiện if-else. Mỗi nhánh trở thành một điều kiện boolean. Ví dụ: 'when { x > 0 -> "positive"; x < 0 -> "negative"; else -> "zero" }'.

### #231. Extension function trong Kotlin là gì?
**Mức độ:** `Junior`

Extension function cho phép thêm các hàm mới vào một class hiện có mà không cần sửa đổi mã nguồn hoặc sử dụng kế thừa. Ví dụ: 'fun String.lastChar() = this[length - 1]'.

### #232. Làm thế nào để định nghĩa một extension function trên class String?
**Mức độ:** `Junior`

Định nghĩa một extension function bằng cách thêm tiền tố vào tên hàm với kiểu cần mở rộng. 'this' tham chiếu đến instance. Ví dụ: 'fun String.isEmailValid(): Boolean = this.contains("@")'.

### #233. Companion object trong Kotlin là gì?
**Mức độ:** `Junior`

Companion object là một đối tượng singleton gắn liền với một class, tương tự như các thành viên static của Java. Nó cho phép định nghĩa các phương thức và thuộc tính có thể truy cập mà không cần instance của class.

### #234. Sự khác biệt giữa 'object' và 'class' trong Kotlin là gì?
**Mức độ:** `Junior`

'object' tạo ra một singleton (một instance duy nhất), trong khi 'class' cho phép tạo nhiều instance. Một 'object' được tự động khởi tạo khi truy cập lần đầu.

### #235. Hàm 'apply' trong Kotlin được dùng để làm gì?
**Mức độ:** `Junior`

'apply' là một scope function thực thi một khối mã trên một đối tượng và trả về chính đối tượng đó. Trong khối, 'this' tham chiếu đến đối tượng. Rất hữu ích để cấu hình các đối tượng.

### #236. Sự khác biệt giữa 'let' và 'apply' là gì?
**Mức độ:** `Junior`

'let' sử dụng 'it' để tham chiếu đối tượng và trả về kết quả lambda. 'apply' sử dụng 'this' và trả về chính đối tượng. 'let' thường được sử dụng cho các phép biến đổi, 'apply' cho việc cấu hình.

### #237. Hàm 'run' trong Kotlin được dùng để làm gì?
**Mức độ:** `Junior`

'run' kết hợp 'let' và 'with': nó thực thi một khối mã trên một đối tượng (có thể truy cập qua 'this') và trả về kết quả của khối. Hữu ích để thực thi nhiều thao tác trên một đối tượng và lấy kết quả.

### #238. Sự khác biệt giữa 'with' và 'apply' là gì?
**Mức độ:** `Junior`

'with' là một hàm (không phải extension) nhận đối tượng làm tham số và trả về kết quả khối. 'apply' là một extension function trả về đối tượng. Cả hai đều sử dụng 'this' trong khối.

### #239. Hàm 'also' trong Kotlin được dùng để làm gì?
**Mức độ:** `Junior`

'also' tương tự như 'apply' nhưng sử dụng 'it' thay vì 'this' để tham chiếu đối tượng. Nó trả về đối tượng. Hữu ích để thực hiện các hành động phụ (logging, validation) mà không cần sửa đổi chuỗi gọi.

### #240. String template trong Kotlin là gì?
**Mức độ:** `Junior`

String template cho phép chèn các biến và biểu thức vào một chuỗi với '$' (cho biến) hoặc '${}' (cho biểu thức). Ví dụ: 'val name = "John"; println("Hello $name")' hoặc '"Result: ${1 + 2}"'.

### #241. Làm thế nào để chèn một biểu thức phức tạp vào string template?
**Mức độ:** `Junior`

Sử dụng '${expression}' để chèn các biểu thức phức tạp. Ví dụ: 'val text = "Sum: ${numbers.sum()}"' hoặc '"Name length: ${name.length}"'. Dấu ngoặc nhọn là cần thiết cho các biểu thức.

### #242. Smart cast trong Kotlin là gì?
**Mức độ:** `Junior`

Smart cast là một tính năng mà trình biên dịch tự động cast một biến sau khi kiểm tra kiểu (với 'is'). Không cần cast tường minh sau khi kiểm tra.

### #243. Smart cast hoạt động như thế nào với toán tử 'is'?
**Mức độ:** `Junior`

Sau khi kiểm tra kiểu với 'is', trình biên dịch tự động cast biến trong khối. Ví dụ: 'if (obj is String) { println(obj.length) }' - không cần '(obj as String).length'.

### #244. Toán tử '?.' (safe call) trong Kotlin là gì?
**Mức độ:** `Junior`

Toán tử '?.' cho phép gọi một phương thức hoặc thuộc tính chỉ khi đối tượng không null. Nếu đối tượng là null, biểu thức trả về null mà không ném exception. Ví dụ: 'name?.length' trả về null nếu name là null.

### #245. Chức năng của '?.let { }' trong Kotlin là gì?
**Mức độ:** `Junior`

'?.let { }' chỉ thực thi khối lambda nếu giá trị không phải null. Rất hữu ích để tránh các kiểm tra null tường minh. Ví dụ: 'name?.let { println(it.length) }' chỉ thực thi nếu name không null.

### #246. Làm thế nào để tạo một singleton trong Kotlin?
**Mức độ:** `Junior`

Sử dụng từ khóa 'object' thay vì 'class' để tạo một singleton. Ví dụ: 'object DatabaseManager { fun connect() { ... } }'. Đối tượng được tự động khởi tạo khi truy cập lần đầu.
