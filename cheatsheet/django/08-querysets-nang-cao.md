# 08. QuerySets nâng cao

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#148** (`Mid-level`) — Lookup nào cho phép lọc các đối tượng có một trường chứa một chuỗi cụ thể, không phân biệt chữ hoa chữ thường?
- **#149** (`Mid-level`) — Sự khác biệt chính giữa select_related và prefetch_related là gì?
- **#150** (`Mid-level`) — Đối tượng Django nào cho phép kết hợp các điều kiện lọc với toán tử OR?
- **#151** (`Mid-level`) — Lợi ích chính của việc sử dụng F() expressions thay vì các giá trị Python trong một bản cập nhật là gì?
- **#152** (`Mid-level`) — Phương thức aggregation nào trả về một dictionary với các giá trị đã tính toán thay vì một QuerySet?
- **#153** (`Mid-level`) — Nên sử dụng lookup nào để lọc các đối tượng có trường ngày nằm trong một khoảng ngày cụ thể?
- **#154** (`Mid-level`) — Làm thế nào để sử dụng annotate() để thêm số lượng bình luận vào mỗi bài viết trong một QuerySet?
- **#155** (`Mid-level`) — Vấn đề N+1 là gì và làm thế nào để giải quyết nó với QuerySet của Django?
- **#156** (`Mid-level`) — Sự khác biệt giữa exclude() và filter() với điều kiện phủ định thông qua Q object là gì?
- **#157** (`Mid-level`) — Làm thế nào để sử dụng Prefetch object để tùy chỉnh truy vấn prefetch_related?
- **#158** (`Mid-level`) — Nên dùng lookup nào để kiểm tra xem một giá trị có nằm trong danh sách cho trước hay không?
- **#159** (`Mid-level`) — Làm thế nào để kết hợp Sum và F expressions để tính tổng của một phép toán giữa hai trường?
- **#160** (`Mid-level`) — Phương thức values() trả về gì khi áp dụng cho một QuerySet?
- **#161** (`Mid-level`) — Làm thế nào để lọc các đối tượng có trường văn bản bắt đầu bằng một chuỗi cụ thể?
- **#162** (`Mid-level`) — Nên dùng hàm aggregate nào để lấy số lượng giá trị khác nhau của một trường?
- **#163** (`Mid-level`) — Làm thế nào để duyệt một quan hệ ngược trong lookup để lọc theo một field từ model liên quan?
- **#164** (`Mid-level`) — Sự khác biệt giữa values_list() và values() là gì?
- **#165** (`Mid-level`) — Làm thế nào để sử dụng Case và When để tạo biểu thức điều kiện trong một QuerySet?
- **#166** (`Mid-level`) — Phương thức nào cho phép kiểm tra xem một QuerySet có chứa kết quả hay không mà không cần tải tất cả các đối tượng?
- **#167** (`Mid-level`) — Làm thế nào để sử dụng Subquery để bao gồm một giá trị từ model liên quan trong một annotation?
- **#168** (`Mid-level`) — Nên dùng lookup nào để lọc các đối tượng có field là NULL?
- **#169** (`Mid-level`) — Làm thế nào để dùng annotate với Avg để tính trung bình theo nhóm bằng values()?
- **#170** (`Mid-level`) — Sự khác biệt giữa only() và defer() trong tối ưu hóa truy vấn là gì?
- **#171** (`Mid-level`) — Làm thế nào để dùng Coalesce để trả về giá trị mặc định khi một field là NULL?
- **#172** (`Mid-level`) — Làm thế nào để lọc hiệu quả các đối tượng có quan hệ ManyToMany rỗng?

---

## Câu hỏi & Câu trả lời nhanh

### #148. Lookup nào cho phép lọc các đối tượng có một trường chứa một chuỗi cụ thể, không phân biệt chữ hoa chữ thường?
**Mức độ:** `Mid-level`

Lookup icontains thực hiện tìm kiếm không phân biệt chữ hoa chữ thường để kiểm tra xem một trường có chứa chuỗi con hay không. Tiền tố 'i' trong icontains cho biết phép so sánh bỏ qua chữ hoa chữ thường, điều này hữu ích cho việc tìm kiếm của người dùng khi cách viết hoa có thể khác nhau.

### #149. Sự khác biệt chính giữa select_related và prefetch_related là gì?
**Mức độ:** `Mid-level`

select_related sử dụng một SQL JOIN để truy xuất các đối tượng liên quan trong một truy vấn duy nhất, nhưng chỉ hoạt động với các mối quan hệ ForeignKey và OneToOne. prefetch_related thực hiện các truy vấn riêng biệt rồi liên kết các đối tượng trong Python, khiến nó phù hợp với các mối quan hệ ManyToMany và reverse ForeignKey.

### #150. Đối tượng Django nào cho phép kết hợp các điều kiện lọc với toán tử OR?
**Mức độ:** `Mid-level`

Q objects cho phép xây dựng các truy vấn phức tạp bằng cách kết hợp các điều kiện với các toán tử | (OR), & (AND) và ~ (NOT). Nếu không có Q objects, các lệnh gọi filter() nối chuỗi chỉ áp dụng điều kiện AND, khiến không thể tạo truy vấn OR trực tiếp.

### #151. Lợi ích chính của việc sử dụng F() expressions thay vì các giá trị Python trong một bản cập nhật là gì?
**Mức độ:** `Mid-level`

F() expressions cho phép tham chiếu trực tiếp các giá trị trường ở cấp độ cơ sở dữ liệu, do đó tránh được race condition. Thay vì tải một giá trị trong Python rồi lưu nó, thao tác mang tính nguyên tử ở phía cơ sở dữ liệu, đảm bảo tính toàn vẹn dữ liệu trong trường hợp truy cập đồng thời.

### #152. Phương thức aggregation nào trả về một dictionary với các giá trị đã tính toán thay vì một QuerySet?
**Mức độ:** `Mid-level`

Phương thức aggregate() thực thi một truy vấn và trả về một dictionary chứa các giá trị tổng hợp đã tính toán. Khác với annotate() vốn thêm các trường được tính toán vào từng đối tượng trong QuerySet, aggregate() kết thúc chuỗi truy vấn và tạo ra kết quả cuối cùng dưới dạng dictionary.

### #153. Nên sử dụng lookup nào để lọc các đối tượng có trường ngày nằm trong một khoảng ngày cụ thể?
**Mức độ:** `Mid-level`

Lookup range cho phép lọc các giá trị nằm giữa hai cận bao gồm cả hai đầu. Nó đặc biệt hữu ích cho ngày tháng nhưng cũng hoạt động với số. Cú pháp là field__range=(start, end), trong đó cả hai cận đều được bao gồm trong kết quả.

### #154. Làm thế nào để sử dụng annotate() để thêm số lượng bình luận vào mỗi bài viết trong một QuerySet?
**Mức độ:** `Mid-level`

annotate() với Count() cho phép thêm một trường được tính toán vào mỗi đối tượng trong QuerySet. Bằng cách sử dụng Count('comments'), Django tạo ra một truy vấn SQL với GROUP BY để đếm các quan hệ cho mỗi bài viết. Tên trường được chú thích có thể được tùy chỉnh thông qua đối số từ khóa.

### #155. Vấn đề N+1 là gì và làm thế nào để giải quyết nó với QuerySet của Django?
**Mức độ:** `Mid-level`

Vấn đề N+1 xảy ra khi một truy vấn ban đầu trả về N đối tượng, sau đó N truy vấn bổ sung được thực thi để lấy các quan hệ của mỗi đối tượng. Sử dụng select_related cho ForeignKey/OneToOne hoặc prefetch_related cho ManyToMany cho phép tải tất cả các quan hệ trong một hoặc hai truy vấn thay vì N+1.

### #156. Sự khác biệt giữa exclude() và filter() với điều kiện phủ định thông qua Q object là gì?
**Mức độ:** `Mid-level`

exclude() dễ đọc và trực tiếp hơn để loại trừ các đối tượng dựa trên một tiêu chí. filter(~Q(condition)) tạo ra cùng kết quả SQL nhưng dài dòng hơn. Sự khác biệt chính mang tính phong cách: exclude() được ưu tiên vì tính dễ đọc khi chỉ đơn giản loại trừ dựa trên một tiêu chí đơn giản.

### #157. Làm thế nào để sử dụng Prefetch object để tùy chỉnh truy vấn prefetch_related?
**Mức độ:** `Mid-level`

Prefetch object cho phép tùy chỉnh truy vấn được prefetch_related sử dụng. Bạn có thể áp dụng bộ lọc, sắp xếp, hoặc thậm chí sử dụng select_related trên quan hệ được prefetch. Tham số to_attr cho phép lưu kết quả vào một thuộc tính tùy chỉnh thay vì thay thế manager mặc định.

### #158. Nên dùng lookup nào để kiểm tra xem một giá trị có nằm trong danh sách cho trước hay không?
**Mức độ:** `Mid-level`

Lookup in cho phép lọc các đối tượng có giá trị trường nằm trong một danh sách hoặc QuerySet. Django tạo ra một mệnh đề SQL IN với các giá trị được cung cấp. Điều này đặc biệt hữu ích khi lọc theo nhiều ID hoặc giá trị định sẵn trong một truy vấn duy nhất.

### #159. Làm thế nào để kết hợp Sum và F expressions để tính tổng của một phép toán giữa hai trường?
**Mức độ:** `Mid-level`

F expressions có thể được dùng trong các hàm aggregate để thực hiện tính toán giữa các trường ở cấp cơ sở dữ liệu. Bằng cách kết hợp Sum với F('price') * F('quantity'), Django tạo ra một truy vấn SQL nhân các giá trị rồi cộng chúng lại, tất cả ở phía cơ sở dữ liệu để đạt hiệu năng tối ưu.

### #160. Phương thức values() trả về gì khi áp dụng cho một QuerySet?
**Mức độ:** `Mid-level`

Phương thức values() trả về một QuerySet gồm các dictionary thay vì các instance của model. Mỗi dictionary chứa các cặp khóa-giá trị của các trường được chỉ định. Cách này nhẹ hơn về bộ nhớ và hữu ích khi bạn không cần tất cả các phương thức của model. Khi không có tham số, tất cả các trường đều được bao gồm.

### #161. Làm thế nào để lọc các đối tượng có trường văn bản bắt đầu bằng một chuỗi cụ thể?
**Mức độ:** `Mid-level`

Lookup startswith cho phép lọc các đối tượng có trường bắt đầu bằng một chuỗi cho trước. Nó tạo ra một mệnh đề SQL LIKE 'value%'. Để tìm kiếm không phân biệt chữ hoa chữ thường, hãy dùng istartswith. Các lookup này được tối ưu hóa bằng các chỉ mục cơ sở dữ liệu trên tiền tố chuỗi.

### #162. Nên dùng hàm aggregate nào để lấy số lượng giá trị khác nhau của một trường?
**Mức độ:** `Mid-level`

Hàm Count với tham số distinct=True cho phép chỉ đếm các giá trị duy nhất của một trường. Điều này tạo ra COUNT(DISTINCT field) trong SQL. Nó hữu ích để đếm các quan hệ duy nhất như số lượng danh mục khác nhau được liên kết với sản phẩm.

### #163. Làm thế nào để duyệt một quan hệ ngược trong lookup để lọc theo một field từ model liên quan?
**Mức độ:** `Mid-level`

Django cho phép duyệt các quan hệ ngược bằng cách sử dụng tên model liên quan viết thường theo sau là dấu gạch dưới đôi. Đối với quan hệ ngược, tên được xác định bởi related_name hoặc theo mặc định là tên model viết thường. Cú pháp này cho phép nối nhiều cấp độ quan hệ.

### #164. Sự khác biệt giữa values_list() và values() là gì?
**Mức độ:** `Mid-level`

values() trả về các dictionary với tên field làm khóa, trong khi values_list() trả về các tuple có thứ tự. Tham số flat=True của values_list() trả về một danh sách phẳng các giá trị khi chỉ chọn một field, điều này tiện lợi để lấy danh sách ID chẳng hạn.

### #165. Làm thế nào để sử dụng Case và When để tạo biểu thức điều kiện trong một QuerySet?
**Mức độ:** `Mid-level`

Case và When cho phép tạo các biểu thức điều kiện tương tự như CASE WHEN trong SQL. When định nghĩa một điều kiện và giá trị trả về của nó, Case bao bọc nhiều When với một giá trị mặc định. Nó hữu ích để annotate các field được tính toán theo điều kiện hoặc để sắp xếp dựa trên logic tùy chỉnh.

### #166. Phương thức nào cho phép kiểm tra xem một QuerySet có chứa kết quả hay không mà không cần tải tất cả các đối tượng?
**Mức độ:** `Mid-level`

Phương thức exists() thực thi một truy vấn được tối ưu hóa (SELECT 1 ... LIMIT 1) để kiểm tra sự tồn tại của kết quả mà không tải các đối tượng. Nó hiệu quả hơn len() hoặc count() khi bạn chỉ muốn biết liệu kết quả có tồn tại hay không, vì cơ sở dữ liệu dừng lại ngay khi tìm thấy một bản ghi.

### #167. Làm thế nào để sử dụng Subquery để bao gồm một giá trị từ model liên quan trong một annotation?
**Mức độ:** `Mid-level`

Subquery cho phép bao gồm kết quả của một QuerySet như một truy vấn con trong một annotation. OuterRef tham chiếu đến một field từ QuerySet bên ngoài. Truy vấn con phải trả về một giá trị duy nhất, thường được lấy bằng values() và [:1] để giới hạn về một kết quả.

### #168. Nên dùng lookup nào để lọc các đối tượng có field là NULL?
**Mức độ:** `Mid-level`

Lookup isnull với giá trị True cho phép lọc các đối tượng có field là NULL. Nó tương đương với IS NULL trong SQL. Để tìm các giá trị không phải NULL, dùng isnull=False. Lookup này đặc biệt hữu ích cho các field tùy chọn như ForeignKey với null=True.

### #169. Làm thế nào để dùng annotate với Avg để tính trung bình theo nhóm bằng values()?
**Mức độ:** `Mid-level`

Bằng cách kết hợp values() trước annotate(), Django thực hiện GROUP BY trên các field được chỉ định trong values(). Sau đó annotate(Avg('field')) tính trung bình cho mỗi nhóm. Kỹ thuật này cho phép lấy thống kê tổng hợp theo danh mục, khu vực hoặc bất kỳ tiêu chí nhóm nào khác.

### #170. Sự khác biệt giữa only() và defer() trong tối ưu hóa truy vấn là gì?
**Mức độ:** `Mid-level`

only() chỉ tải các field được chỉ định, hoãn lại phần còn lại. defer() làm ngược lại: tải tất cả các field ngoại trừ những field được chỉ định. Cả hai đều hữu ích để giảm lượng dữ liệu được truyền khi một số field nhất định (như văn bản lớn) không cần thiết ngay lập tức.

### #171. Làm thế nào để dùng Coalesce để trả về giá trị mặc định khi một field là NULL?
**Mức độ:** `Mid-level`

Coalesce nhận một danh sách biểu thức và trả về giá trị không NULL đầu tiên. Nó tương đương với hàm SQL COALESCE. Hữu ích cho các chú thích và phép tính nơi các giá trị NULL cần được thay thế bằng giá trị mặc định, như 0 cho tổng hoặc chuỗi rỗng cho phép nối.

### #172. Làm thế nào để lọc hiệu quả các đối tượng có quan hệ ManyToMany rỗng?
**Mức độ:** `Mid-level`

Để lọc các đối tượng không có quan hệ ManyToMany, hãy dùng lookup isnull trên quan hệ đó. Django tạo một truy vấn với LEFT OUTER JOIN và kiểm tra xem ID của bảng được nối có phải là NULL hay không. Cách tiếp cận này hiệu quả hơn annotate với Count vì nó tránh được GROUP BY.
