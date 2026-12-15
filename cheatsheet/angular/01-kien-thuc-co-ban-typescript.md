# 01. Kiến thức cơ bản TypeScript

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Kiểu nguyên thủy TypeScript nào đại diện cho giá trị văn bản?
- **#2** (`Junior`) — Sử dụng kiểu nào cho biến có thể chứa bất kỳ giá trị nào mà không cần kiểm tra kiểu?
- **#3** (`Junior`) — Kiểu nào đại diện cho việc không có giá trị trả về trong một hàm?
- **#4** (`Junior`) — Sự khác biệt chính giữa null và undefined trong TypeScript là gì?
- **#5** (`Junior`) — Sử dụng kiểu nào cho giá trị có kiểu chưa biết và cần xác minh trước khi sử dụng?
- **#6** (`Junior`) — Kiểu TypeScript nào đại diện cho các giá trị true và false?
- **#7** (`Junior`) — Sử dụng kiểu nào để đại diện cho các giá trị số nguyên và số thập phân trong TypeScript?
- **#8** (`Junior`) — Sử dụng kiểu nào để đại diện cho các số nguyên rất lớn vượt quá giới hạn của kiểu number?
- **#9** (`Junior`) — Cú pháp đúng để định nghĩa một interface TypeScript đại diện cho người dùng với tên và tuổi là gì?
- **#10** (`Junior`) — Làm thế nào để biến một thuộc tính thành tùy chọn trong interface TypeScript?
- **#11** (`Junior`) — Cú pháp nào cho phép tạo một kiểu union chấp nhận string hoặc number?
- **#12** (`Junior`) — Kiểu literal trong TypeScript là gì?
- **#13** (`Junior`) — Làm thế nào để định nghĩa một kiểu chỉ chấp nhận các giá trị 'admin', 'user' hoặc 'guest'?
- **#14** (`Junior`) — Sự khác biệt giữa interface và type alias trong TypeScript là gì?
- **#15** (`Junior`) — Làm thế nào để mở rộng một interface hiện có trong TypeScript?
- **#16** (`Junior`) — Type assertion trong TypeScript là gì?
- **#17** (`Junior`) — Cú pháp được khuyến nghị để thực hiện type assertion trong TypeScript là gì?
- **#18** (`Junior`) — Type guard trong TypeScript là gì?
- **#19** (`Junior`) — Toán tử JavaScript nào có thể được sử dụng làm type guard để kiểm tra xem một thuộc tính có tồn tại trong một đối tượng hay không?
- **#20** (`Junior`) — Toán tử nào cho phép kiểm tra xem một giá trị có phải là instance của một class cụ thể hay không?
- **#21** (`Junior`) — Type narrowing trong TypeScript là gì?
- **#22** (`Junior`) — Toán tử nào cho phép tạo type guard dựa trên kiểu nguyên thủy của một giá trị?
- **#23** (`Junior`) — Làm thế nào để định nghĩa một hàm hoạt động như một type guard tùy chỉnh với type predicate?
- **#24** (`Junior`) — Kỹ thuật nào cho phép xử lý một giá trị kiểu union với nhiều điều kiện liên tiếp?
- **#25** (`Junior`) — Phương pháp nào được khuyến nghị để xử lý an toàn một biến kiểu unknown?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Kiểu nguyên thủy TypeScript nào đại diện cho giá trị văn bản?
**Mức độ:** `Junior`

Kiểu string đại diện cho tất cả các giá trị văn bản trong TypeScript, dù được phân cách bằng dấu nháy đơn, nháy đôi hay backtick cho template literals. Đây là kiểu phù hợp để lưu trữ văn bản, tên, thông điệp, URL hoặc bất kỳ nội dung văn bản nào trong ứng dụng.

### #2. Sử dụng kiểu nào cho biến có thể chứa bất kỳ giá trị nào mà không cần kiểm tra kiểu?
**Mức độ:** `Junior`

Kiểu any vô hiệu hóa hoàn toàn việc kiểm tra kiểu TypeScript cho một biến. Nó cho phép gán bất kỳ giá trị nào và thực hiện mọi thao tác mà không có lỗi biên dịch. Tuy nhiên, việc sử dụng nó không được khuyến khích vì nó loại bỏ lợi ích của an toàn kiểu.

### #3. Kiểu nào đại diện cho việc không có giá trị trả về trong một hàm?
**Mức độ:** `Junior`

Kiểu void chỉ ra rằng một hàm không trả về bất kỳ giá trị có ý nghĩa nào. Nó được sử dụng cho các hàm thực hiện hành động mà không tạo ra kết quả, như các hàm hiển thị hoặc sửa đổi trạng thái. Một hàm void có thể trả về undefined một cách ngầm định.

### #4. Sự khác biệt chính giữa null và undefined trong TypeScript là gì?
**Mức độ:** `Junior`

undefined có nghĩa là một biến đã được khai báo nhưng chưa nhận giá trị, trong khi null đại diện cho sự vắng mặt giá trị có chủ ý. undefined được JavaScript gán tự động, trong khi null phải được gán rõ ràng để chỉ ra rằng không có giá trị nào hiện diện một cách có chủ ý.

### #5. Sử dụng kiểu nào cho giá trị có kiểu chưa biết và cần xác minh trước khi sử dụng?
**Mức độ:** `Junior`

Kiểu unknown an toàn hơn any vì nó buộc phải kiểm tra kiểu trước khi sử dụng giá trị. Nó đại diện cho giá trị có kiểu chưa biết, nhưng không giống any, nó không cho phép các thao tác mà không có sự xác minh trước, do đó đảm bảo an toàn kiểu.

### #6. Kiểu TypeScript nào đại diện cho các giá trị true và false?
**Mức độ:** `Junior`

Kiểu boolean đại diện cho các giá trị boolean true và false trong TypeScript. Nó được sử dụng cho các điều kiện logic, các cờ trạng thái như isLoading hoặc isVisible, và tất cả các tình huống yêu cầu phản hồi nhị phân. Đây là một trong những kiểu nguyên thủy cơ bản của ngôn ngữ.

### #7. Sử dụng kiểu nào để đại diện cho các giá trị số nguyên và số thập phân trong TypeScript?
**Mức độ:** `Junior`

Kiểu number đại diện cho tất cả các số trong TypeScript, dù là số nguyên hay số thập phân, dương hay âm. TypeScript không phân biệt giữa int và float như các ngôn ngữ khác. Kiểu number cũng xử lý các giá trị đặc biệt như Infinity và NaN.

### #8. Sử dụng kiểu nào để đại diện cho các số nguyên rất lớn vượt quá giới hạn của kiểu number?
**Mức độ:** `Junior`

Kiểu bigint cho phép đại diện cho các số nguyên lớn tùy ý, vượt quá giới hạn của Number.MAX_SAFE_INTEGER. Nó cần thiết cho các phép tính yêu cầu độ chính xác tối đa với các số rất lớn, chẳng hạn như trong mật mã học hoặc các phép tính tài chính chính xác.

### #9. Cú pháp đúng để định nghĩa một interface TypeScript đại diện cho người dùng với tên và tuổi là gì?
**Mức độ:** `Junior`

Cú pháp đúng sử dụng từ khóa interface theo sau là tên interface viết theo PascalCase, sau đó là các thuộc tính trong dấu ngoặc nhọn với kiểu của chúng. Interface định nghĩa cấu trúc của một đối tượng và là công cụ cơ bản để đảm bảo tính nhất quán dữ liệu trong TypeScript.

### #10. Làm thế nào để biến một thuộc tính thành tùy chọn trong interface TypeScript?
**Mức độ:** `Junior`

Toán tử dấu chấm hỏi được đặt sau tên thuộc tính làm cho nó trở thành tùy chọn trong interface. Điều này có nghĩa là thuộc tính có thể có hoặc không có khi triển khai interface, mang lại sự linh hoạt hơn trong khi vẫn duy trì an toàn kiểu.

### #11. Cú pháp nào cho phép tạo một kiểu union chấp nhận string hoặc number?
**Mức độ:** `Junior`

Toán tử pipe cho phép tạo các kiểu union chấp nhận nhiều kiểu khác nhau. Tính năng này rất cần thiết để mô hình hóa các biến có thể chứa các loại giá trị khác nhau, trong khi vẫn duy trì kiểm tra kiểu TypeScript cho mỗi trường hợp có thể.

### #12. Kiểu literal trong TypeScript là gì?
**Mức độ:** `Junior`

Kiểu literal hạn chế một biến chỉ chấp nhận một giá trị cụ thể chính xác thay vì một kiểu chung. Ví dụ, thay vì kiểu string, người ta có thể định nghĩa một kiểu literal chỉ chấp nhận các giá trị chính xác như success hoặc error. Điều này cho phép tạo ra các kiểu rất chính xác và tự ghi chú.

### #13. Làm thế nào để định nghĩa một kiểu chỉ chấp nhận các giá trị 'admin', 'user' hoặc 'guest'?
**Mức độ:** `Junior`

Kết hợp các kiểu literal với một kiểu union cho phép tạo ra một kiểu chỉ chấp nhận một tập hợp hạn chế các giá trị cụ thể. Cách tiếp cận này lý tưởng để mô hình hóa các enumeration chuỗi hoặc các trạng thái hạn chế, cung cấp tự động hoàn thành và xác thực nghiêm ngặt tại thời điểm biên dịch.

### #14. Sự khác biệt giữa interface và type alias trong TypeScript là gì?
**Mức độ:** `Junior`

Interface có thể được mở rộng và hợp nhất thông qua nhiều khai báo, trong khi type alias linh hoạt hơn để tạo union, intersection và các kiểu phức tạp. Interface thường được ưu tiên để định nghĩa hình dạng đối tượng, trong khi type alias được sử dụng cho các thành phần phức tạp hơn.

### #15. Làm thế nào để mở rộng một interface hiện có trong TypeScript?
**Mức độ:** `Junior`

Từ khóa extends cho phép tạo một interface mới kế thừa tất cả các thuộc tính từ interface cha, đồng thời thêm các thuộc tính mới. Cách tiếp cận này thúc đẩy việc tái sử dụng mã và tạo ra các phân cấp kiểu nhất quán và dễ bảo trì.

### #16. Type assertion trong TypeScript là gì?
**Mức độ:** `Junior`

Type assertion cho phép thông báo cho trình biên dịch TypeScript rằng một giá trị nên được xử lý như một kiểu cụ thể, ngay cả khi TypeScript không thể suy luận tự động. Đây là cách nói với trình biên dịch rằng nhà phát triển có thông tin bổ sung về kiểu thực tế của giá trị.

### #17. Cú pháp được khuyến nghị để thực hiện type assertion trong TypeScript là gì?
**Mức độ:** `Junior`

Cú pháp as là cú pháp được khuyến nghị cho type assertions vì nó tương thích với JSX và dễ đọc hơn. Mặc dù cú pháp angle-bracket cũng hợp lệ, nhưng nó có thể tạo ra sự mơ hồ trong các tệp TSX và do đó ít được ưa chuộng hơn trong các dự án hiện đại.

### #18. Type guard trong TypeScript là gì?
**Mức độ:** `Junior`

Type guard là một biểu thức hoặc hàm thực hiện kiểm tra tại thời điểm chạy để xác định kiểu của một giá trị, cho phép TypeScript tự động thu hẹp kiểu trong khối mã tiếp theo. Type guards đảm bảo an toàn kiểu trong khi cho phép làm việc với các kiểu union.

### #19. Toán tử JavaScript nào có thể được sử dụng làm type guard để kiểm tra xem một thuộc tính có tồn tại trong một đối tượng hay không?
**Mức độ:** `Junior`

Toán tử in kiểm tra xem một thuộc tính có tồn tại trong một đối tượng hay không và hoạt động như một type guard trong TypeScript. Sau khi kiểm tra với in, TypeScript tự động thu hẹp kiểu trong khối điều kiện, cho phép truy cập an toàn vào các thuộc tính cụ thể của một kiểu union.

### #20. Toán tử nào cho phép kiểm tra xem một giá trị có phải là instance của một class cụ thể hay không?
**Mức độ:** `Junior`

Toán tử instanceof kiểm tra xem một đối tượng có phải là instance của một class hoặc constructor đã cho hay không. Trong TypeScript, nó hoạt động như một type guard cho các class, cho phép trình biên dịch thu hẹp kiểu sau khi kiểm tra và truy cập các thuộc tính và phương thức cụ thể của class.

### #21. Type narrowing trong TypeScript là gì?
**Mức độ:** `Junior`

Type narrowing là quá trình TypeScript tự động thu hẹp một kiểu rộng thành một kiểu cụ thể hơn trong một ngữ cảnh nhất định, thường sau một kiểm tra điều kiện. Cơ chế này cho phép làm việc với các kiểu union trong khi vẫn duy trì an toàn kiểu ở mỗi bước.

### #22. Toán tử nào cho phép tạo type guard dựa trên kiểu nguyên thủy của một giá trị?
**Mức độ:** `Junior`

Toán tử typeof trả về một chuỗi đại diện cho kiểu nguyên thủy của một giá trị và có thể được sử dụng như một type guard. TypeScript nhận diện các kiểm tra typeof và tự động thu hẹp kiểu trong các khối điều kiện, cho phép phân biệt giữa string, number, boolean và các kiểu nguyên thủy khác.

### #23. Làm thế nào để định nghĩa một hàm hoạt động như một type guard tùy chỉnh với type predicate?
**Mức độ:** `Junior`

Một hàm type guard tùy chỉnh sử dụng cú pháp parameter is Type trong kiểu trả về để thông báo cho TypeScript rằng nó thực hiện kiểm tra kiểu. Khi hàm trả về true, TypeScript biết rằng tham số là kiểu được chỉ định và có thể thu hẹp kiểu tương ứng.

### #24. Kỹ thuật nào cho phép xử lý một giá trị kiểu union với nhiều điều kiện liên tiếp?
**Mức độ:** `Junior`

Control flow analysis cho phép TypeScript theo dõi các nhánh điều kiện khác nhau và thu hẹp dần kiểu tại mỗi lần kiểm tra. Bằng cách sử dụng các câu lệnh if-else hoặc switch liên tiếp với type guards, TypeScript loại bỏ các kiểu đã được kiểm tra, đảm bảo an toàn kiểu ở mỗi bước.

### #25. Phương pháp nào được khuyến nghị để xử lý an toàn một biến kiểu unknown?
**Mức độ:** `Junior`

Sử dụng type guards để kiểm tra kiểu thực tế của giá trị unknown trước bất kỳ thao tác nào là phương pháp tốt nhất. Điều này đảm bảo an toàn kiểu trong khi cho phép làm việc với dữ liệu có kiểu không được biết trước, chẳng hạn như phản hồi API hoặc dữ liệu người dùng chưa được xác thực.
