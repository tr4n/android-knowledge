# 17. Collections và Toán tử Kotlin

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#393** (`Mid-level`) — Sự khác biệt giữa List và MutableList trong Kotlin là gì?
- **#394** (`Mid-level`) — Làm thế nào để tạo một list bất biến trong Kotlin?
- **#395** (`Mid-level`) — Toán tử map() được dùng để làm gì trên một collection?
- **#396** (`Mid-level`) — Toán tử filter() được dùng để làm gì?
- **#397** (`Mid-level`) — Sự khác biệt giữa map() và flatMap() là gì?
- **#398** (`Mid-level`) — Toán tử reduce() được dùng để làm gì?
- **#399** (`Mid-level`) — Toán tử groupBy() được dùng để làm gì trong Kotlin?
- **#400** (`Mid-level`) — Toán tử partition() được dùng để làm gì trong Kotlin?
- **#401** (`Mid-level`) — Các toán tử any(), all() và none() làm gì trong Kotlin?
- **#402** (`Mid-level`) — Toán tử find() được dùng để làm gì trong Kotlin?
- **#403** (`Mid-level`) — Các toán tử take() và drop() làm gì trong Kotlin?
- **#404** (`Mid-level`) — Toán tử chunked() được dùng để làm gì trong Kotlin?
- **#405** (`Mid-level`) — Các toán tử zip() và unzip() được dùng để làm gì trong Kotlin?
- **#406** (`Mid-level`) — Sequence được dùng để làm gì trong Kotlin?
- **#407** (`Mid-level`) — Khi nào nên dùng Sequence thay vì List?
- **#408** (`Mid-level`) — Higher-order function trong Kotlin là gì?
- **#409** (`Mid-level`) — Inline function trong Kotlin là gì?
- **#410** (`Mid-level`) — Operator overloading trong Kotlin là gì?
- **#411** (`Mid-level`) — Sealed class trong Kotlin là gì?
- **#412** (`Mid-level`) — Sự khác biệt chính giữa enum class và sealed class trong Kotlin là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #393. Sự khác biệt giữa List và MutableList trong Kotlin là gì?
**Mức độ:** `Mid-level`

List là interface chỉ đọc, không cho phép sửa đổi collection sau khi tạo. MutableList mở rộng List và thêm các phương thức sửa đổi như add(), remove(), clear(). List đảm bảo tính bất biến cấu trúc.

### #394. Làm thế nào để tạo một list bất biến trong Kotlin?
**Mức độ:** `Mid-level`

Dùng listOf() để tạo list bất biến. Hàm này trả về List<T> chỉ đọc. Để có list có thể sửa đổi, dùng mutableListOf() hoặc arrayListOf().

### #395. Toán tử map() được dùng để làm gì trên một collection?
**Mức độ:** `Mid-level`

map() biến đổi từng phần tử của collection bằng cách áp dụng một hàm và trả về list mới với các phần tử đã được biến đổi. Ví dụ: listOf(1,2,3).map { it * 2 } trả về [2,4,6].

### #396. Toán tử filter() được dùng để làm gì?
**Mức độ:** `Mid-level`

filter() chỉ chọn các phần tử thỏa mãn điều kiện (vị từ) và trả về list mới. Ví dụ: listOf(1,2,3,4).filter { it > 2 } trả về [3,4].

### #397. Sự khác biệt giữa map() và flatMap() là gì?
**Mức độ:** `Mid-level`

map() biến đổi từng phần tử thành một phần tử mới (1 -> 1). flatMap() biến đổi từng phần tử thành một collection, rồi làm phẳng tất cả các collection đó thành một list duy nhất (1 -> N, sau đó flatten). Điều này đặc biệt hữu ích khi xử lý các list lồng nhau.

### #398. Toán tử reduce() được dùng để làm gì?
**Mức độ:** `Mid-level`

reduce() tích lũy các giá trị của collection thành một giá trị duy nhất bằng cách áp dụng một phép toán. Nó lấy phần tử đầu tiên làm giá trị khởi đầu. Ví dụ: listOf(1,2,3).reduce { acc, i -> acc + i } trả về 6.

### #399. Toán tử groupBy() được dùng để làm gì trong Kotlin?
**Mức độ:** `Mid-level`

Hàm groupBy() nhóm các phần tử của collection dựa trên khóa được tạo cho mỗi phần tử và trả về Map<K, List<V>>, trong đó mỗi khóa được liên kết với danh sách các phần tử tương ứng. Ví dụ: listOf("a", "ab", "b").groupBy { it.length } trả về {1=["a", "b"], 2=["ab"]}. Đây là phương thức hữu ích để tổ chức hoặc phân loại dữ liệu theo một tiêu chí cụ thể.

### #400. Toán tử partition() được dùng để làm gì trong Kotlin?
**Mức độ:** `Mid-level`

Hàm partition() chia collection thành hai list riêng biệt dựa trên vị từ đã cho: list đầu tiên chứa tất cả các phần tử thỏa điều kiện, và list thứ hai chứa những phần tử không thỏa. Nó trả về Pair<List<T>, List<T>>, trong đó mỗi list đại diện cho một trong hai nhóm.

### #401. Các toán tử any(), all() và none() làm gì trong Kotlin?
**Mức độ:** `Mid-level`

Các toán tử any(), all() và none() được dùng để thực hiện kiểm tra logic trên collection dựa trên vị từ đã cho. any() trả về true nếu ít nhất một phần tử thỏa điều kiện. all() trả về true nếu tất cả phần tử đều thỏa. none() trả về true nếu không có phần tử nào thỏa. Tất cả đều trả về Boolean.

### #402. Toán tử find() được dùng để làm gì trong Kotlin?
**Mức độ:** `Mid-level`

Toán tử find() tìm kiếm và trả về phần tử đầu tiên trong collection thỏa mãn điều kiện đã cho. Nếu không có phần tử nào khớp, nó trả về null. Nó tương đương với firstOrNull().

### #403. Các toán tử take() và drop() làm gì trong Kotlin?
**Mức độ:** `Mid-level`

Toán tử take(n) trả về list mới chứa n phần tử đầu tiên của collection, trong khi drop(n) trả về list mới chứa tất cả phần tử trừ n phần tử đầu tiên. Ví dụ: listOf(1,2,3,4).take(2) trả về [1, 2] và drop(2) trả về [3, 4].

### #404. Toán tử chunked() được dùng để làm gì trong Kotlin?
**Mức độ:** `Mid-level`

Toán tử chunked(size) chia collection thành nhiều sublist (hay 'chunk') có kích thước tối đa được chỉ định. Ví dụ: listOf(1,2,3,4,5).chunked(2) trả về [[1, 2], [3, 4], [5]]. Sublist cuối cùng có thể chứa ít phần tử hơn nếu tổng kích thước không chia hết cho kích thước chunk.

### #405. Các toán tử zip() và unzip() được dùng để làm gì trong Kotlin?
**Mức độ:** `Mid-level`

Toán tử zip() kết hợp hai collection theo từng cặp phần tử (Pair) thành một list duy nhất. Toán tử unzip() thực hiện ngược lại: chia list các cặp thành hai list riêng biệt. Ví dụ: listOf(1, 2).zip(listOf("a", "b")) trả về [(1, "a"), (2, "b")].

### #406. Sequence được dùng để làm gì trong Kotlin?
**Mức độ:** `Mid-level`

Sequence là một loại collection trong Kotlin sử dụng lazy evaluation: các thao tác trung gian (map, filter, v.v.) không được thực hiện ngay lập tức mà chỉ khi một thao tác kết thúc (như toList(), count(), first(), v.v.) được gọi. Điều này cải thiện hiệu suất, đặc biệt với các collection lớn hoặc chuỗi thao tác phức tạp.

### #407. Khi nào nên dùng Sequence thay vì List?
**Mức độ:** `Mid-level`

Dùng Sequence khi làm việc với các collection lớn hoặc khi kết nối nhiều thao tác (map, filter, v.v.). Nhờ lazy evaluation, Sequence tránh tạo ra các collection trung gian ở mỗi bước, giúp cải thiện hiệu suất. Với các collection nhỏ hơn hoặc một thao tác duy nhất, List đơn giản hơn và đủ dùng.

### #408. Higher-order function trong Kotlin là gì?
**Mức độ:** `Mid-level`

Higher-order function là hàm nhận một hoặc nhiều hàm làm tham số và/hoặc trả về một hàm. Đây là khái niệm cốt lõi của lập trình hàm trong Kotlin.

### #409. Inline function trong Kotlin là gì?
**Mức độ:** `Mid-level`

Inline function (sử dụng từ khóa inline) yêu cầu trình biên dịch chèn trực tiếp code của nó tại điểm gọi thay vì thực hiện một lời gọi hàm thông thường. Điều này giảm chi phí lambda và cải thiện hiệu suất, đặc biệt cho các hàm nhỏ.

### #410. Operator overloading trong Kotlin là gì?
**Mức độ:** `Mid-level`

Operator overloading cho phép tùy chỉnh hành vi của các toán tử (+, -, *, /, v.v.) cho các class của bạn. Bạn làm điều này bằng cách thêm từ khóa operator trước một hàm đặc biệt. Ví dụ: operator fun plus(other: Point) xác định cách hai đối tượng Point được cộng lại.

### #411. Sealed class trong Kotlin là gì?
**Mức độ:** `Mid-level`

Sealed class là class mà tất cả các subclass phải được khai báo trong cùng một file. Nó đại diện cho một tập hợp hạn chế các kiểu được biết tại thời điểm biên dịch (như một enum nâng cao). Rất hữu ích với when vì nó đảm bảo tất cả các trường hợp có thể đều được xử lý.

### #412. Sự khác biệt chính giữa enum class và sealed class trong Kotlin là gì?
**Mức độ:** `Mid-level`

Enum class định nghĩa một tập hợp cố định các hằng số. Sealed class định nghĩa một phân cấp hạn chế các subclass (khai báo trong cùng file), trong đó mỗi subclass có thể có thuộc tính và hành vi riêng.
