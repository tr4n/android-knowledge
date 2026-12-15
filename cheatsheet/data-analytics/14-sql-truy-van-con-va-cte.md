# 14. SQL - Truy vấn con và CTE

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#266** (`Mid-level`) — Truy vấn con trong SQL là gì?
- **#267** (`Mid-level`) — Truy vấn con vô hướng có thể được dùng trong mệnh đề SQL nào?
- **#268** (`Mid-level`) — Sự khác biệt giữa truy vấn con và phép join là gì?
- **#269** (`Mid-level`) — Làm thế nào để dùng từ khóa IN với truy vấn con để lọc kết quả?
- **#270** (`Mid-level`) — Truy vấn con tương quan là gì?
- **#271** (`Mid-level`) — Vai trò của từ khóa EXISTS trong truy vấn con là gì?
- **#272** (`Mid-level`) — Sự khác biệt giữa EXISTS và IN khi sử dụng truy vấn con là gì?
- **#273** (`Mid-level`) — Làm thế nào để dùng NOT EXISTS để tìm các bản ghi không khớp trong bảng khác?
- **#274** (`Mid-level`) — Truy vấn con trong mệnh đề FROM (derived table) là gì?
- **#275** (`Mid-level`) — CTE (Common Table Expression) trong SQL là gì?
- **#276** (`Mid-level`) — Cú pháp đúng để định nghĩa một CTE trong SQL là gì?
- **#277** (`Mid-level`) — Lợi thế chính mà CTE mang lại so với truy vấn con lồng nhau là gì?
- **#278** (`Mid-level`) — Làm thế nào để định nghĩa nhiều CTE trong cùng một truy vấn?
- **#279** (`Mid-level`) — Khi nào nên dùng truy vấn con tương quan với EXISTS thay vì phép join?
- **#280** (`Mid-level`) — CTE đệ quy là gì và được dùng để làm gì?
- **#281** (`Mid-level`) — Làm thế nào để ngăn vòng lặp vô hạn trong CTE đệ quy?
- **#282** (`Mid-level`) — Làm thế nào để tái cấu trúc một truy vấn với nhiều truy vấn con lồng nhau bằng cách dùng CTE?
- **#283** (`Mid-level`) — NOT IN có thể gây ra vấn đề gì với truy vấn con chứa giá trị NULL?
- **#284** (`Mid-level`) — Làm thế nào để dùng CTE để tính tổng toàn cục và hiển thị nó trên mỗi hàng của kết quả chi tiết?
- **#285** (`Mid-level`) — Công cụ SQL xử lý CTE theo thứ tự thực thi nào so với truy vấn chính?

---

## Câu hỏi & Câu trả lời nhanh

### #266. Truy vấn con trong SQL là gì?
**Mức độ:** `Mid-level`

Truy vấn con là một truy vấn lồng bên trong một truy vấn SQL khác. Nó có thể xuất hiện trong các mệnh đề SELECT, FROM, WHERE hoặc HAVING. Truy vấn con được thực thi trước và kết quả của nó được truy vấn bên ngoài sử dụng. Cơ chế này cho phép phân tách các vấn đề phức tạp thành các bước logic kế tiếp.

### #267. Truy vấn con vô hướng có thể được dùng trong mệnh đề SQL nào?
**Mức độ:** `Mid-level`

Truy vấn con vô hướng trả về đúng một giá trị (một hàng, một cột). Nhờ thuộc tính này, nó có thể được dùng trong mệnh đề SELECT như một cột tính toán. Nó cũng có thể xuất hiện trong WHERE để so sánh trực tiếp. Truy vấn con trả về nhiều hàng không thể được dùng ở nơi mà một giá trị duy nhất được mong đợi.

### #268. Sự khác biệt giữa truy vấn con và phép join là gì?
**Mức độ:** `Mid-level`

Truy vấn con là một truy vấn lồng độc lập tạo ra kết quả trung gian được truy vấn bên ngoài sử dụng, trong khi phép join kết hợp trực tiếp các cột từ nhiều bảng thành một tập kết quả duy nhất. Phép join thường có hiệu suất tốt hơn để kết hợp dữ liệu, nhưng truy vấn con đôi khi dễ đọc hơn đối với các bộ lọc phức tạp hoặc tính toán trung gian.

### #269. Làm thế nào để dùng từ khóa IN với truy vấn con để lọc kết quả?
**Mức độ:** `Mid-level`

Từ khóa IN kiểm tra xem một giá trị có thuộc tập hợp được trả về bởi truy vấn con hay không. Truy vấn con phải trả về một cột duy nhất chứa các giá trị so sánh. Đây là một thay thế cho nhiều điều kiện OR và đặc biệt hữu ích khi danh sách giá trị đến từ một bảng khác hoặc một phép tính động.

### #270. Truy vấn con tương quan là gì?
**Mức độ:** `Mid-level`

Truy vấn con tương quan tham chiếu đến một hoặc nhiều cột từ truy vấn bên ngoài. Nó được đánh giá lại cho mỗi hàng được xử lý bởi truy vấn chính, điều này phân biệt nó với một truy vấn con đơn giản chỉ được thực thi một lần. Cơ chế này cho phép so sánh từng hàng nhưng có thể tốn kém về hiệu suất trên khối lượng dữ liệu lớn.

### #271. Vai trò của từ khóa EXISTS trong truy vấn con là gì?
**Mức độ:** `Mid-level`

EXISTS trả về TRUE nếu truy vấn con liên kết trả về ít nhất một hàng, bất kể các giá trị được trả về. Công cụ SQL dừng đánh giá ngay khi tìm thấy một hàng khớp, làm cho nó thường có hiệu suất tốt hơn IN đối với các bảng lớn. Nó thường được sử dụng với truy vấn con tương quan để kiểm tra sự tồn tại của các bản ghi liên quan.

### #272. Sự khác biệt giữa EXISTS và IN khi sử dụng truy vấn con là gì?
**Mức độ:** `Mid-level`

EXISTS đánh giá sự hiện diện của ít nhất một hàng trong truy vấn con và dừng lại khi tìm thấy kết quả khớp đầu tiên, làm cho nó hiệu quả trên các bảng lớn. IN so sánh một giá trị với toàn bộ tập kết quả của truy vấn con. EXISTS xử lý đúng các giá trị NULL, không giống IN có thể tạo ra kết quả không mong đợi với NOT IN khi truy vấn con chứa NULL.

### #273. Làm thế nào để dùng NOT EXISTS để tìm các bản ghi không khớp trong bảng khác?
**Mức độ:** `Mid-level`

NOT EXISTS trả về TRUE khi truy vấn con tương quan không trả về hàng nào. Đây là phương pháp được khuyến nghị để tìm các bản ghi mồ côi vì nó xử lý đúng các giá trị NULL, không giống NOT IN. Truy vấn con tương quan thường so sánh khóa chính của bảng bên ngoài với khóa ngoại của bảng bên trong.

### #274. Truy vấn con trong mệnh đề FROM (derived table) là gì?
**Mức độ:** `Mid-level`

Truy vấn con trong mệnh đề FROM tạo ra một bảng dẫn xuất (derived table) hoạt động như một bảng ảo tạm thời. Nó phải được đặt bí danh để được tham chiếu trong truy vấn bên ngoài. Kỹ thuật này hữu ích để tổng hợp trước dữ liệu hoặc áp dụng các phép biến đổi trung gian trước khi join hoặc lọc trong truy vấn chính.

### #275. CTE (Common Table Expression) trong SQL là gì?
**Mức độ:** `Mid-level`

CTE là một tập kết quả tạm thời có tên được định nghĩa bằng từ khóa WITH, chỉ tồn tại trong thời gian của truy vấn mà nó được khai báo. Nó cải thiện khả năng đọc bằng cách cho phép phân tách các truy vấn phức tạp thành các khối logic có tên. Không giống như bảng tạm, CTE không được lưu trữ vật lý và không tồn tại sau truy vấn.

### #276. Cú pháp đúng để định nghĩa một CTE trong SQL là gì?
**Mức độ:** `Mid-level`

Cú pháp CTE bắt đầu với từ khóa WITH, theo sau là tên CTE, từ khóa AS, sau đó là truy vấn trong dấu ngoặc đơn. Truy vấn chính sử dụng CTE theo ngay sau đó. Có thể định nghĩa nhiều CTE bằng cách phân tách chúng bằng dấu phẩy sau một WITH duy nhất, cho phép xâu chuỗi các phép biến đổi liên tiếp.

### #277. Lợi thế chính mà CTE mang lại so với truy vấn con lồng nhau là gì?
**Mức độ:** `Mid-level`

Lợi thế chính của CTE là cải thiện khả năng đọc và bảo trì mã SQL. Bằng cách đặt tên cho mỗi bước logic, CTE làm cho luồng biến đổi dữ liệu trở nên rõ ràng và dễ hiểu. Hơn nữa, một CTE có thể được tham chiếu nhiều lần trong cùng một truy vấn, tránh trùng lặp mã không giống như truy vấn con phải viết lại cho mỗi lần sử dụng.

### #278. Làm thế nào để định nghĩa nhiều CTE trong cùng một truy vấn?
**Mức độ:** `Mid-level`

Để định nghĩa nhiều CTE, chỉ cần sử dụng một từ khóa WITH duy nhất ở đầu, sau đó phân tách mỗi CTE bằng dấu phẩy. Mỗi CTE tiếp theo có thể tham chiếu các CTE được định nghĩa trước đó, cho phép xây dựng các pipeline biến đổi dữ liệu từng bước. Truy vấn chính cuối cùng sau đó có thể sử dụng bất kỳ CTE nào đã được định nghĩa.

### #279. Khi nào nên dùng truy vấn con tương quan với EXISTS thay vì phép join?
**Mức độ:** `Mid-level`

EXISTS với truy vấn con tương quan đặc biệt phù hợp khi cần kiểm tra sự tồn tại của các bản ghi liên quan mà không cần các cột từ bảng liên kết trong kết quả. Không giống như phép join có thể nhân đôi các hàng trong mối quan hệ một-nhiều, EXISTS trả về mỗi hàng từ bảng chính tối đa một lần, tránh được các bản sao không mong muốn.

### #280. CTE đệ quy là gì và được dùng để làm gì?
**Mức độ:** `Mid-level`

CTE đệ quy là một CTE tự tham chiếu chính nó trong định nghĩa của nó. Nó bao gồm một thành viên neo (trường hợp cơ sở) cung cấp điểm bắt đầu, kết hợp với UNION ALL đến một thành viên đệ quy tham chiếu đến CTE. Nó lý tưởng để duyệt qua các cấu trúc phân cấp như sơ đồ tổ chức, danh mục lồng nhau, hoặc đồ thị quan hệ cha-con.

### #281. Làm thế nào để ngăn vòng lặp vô hạn trong CTE đệ quy?
**Mức độ:** `Mid-level`

Để ngăn vòng lặp vô hạn, điều cần thiết là phải bao gồm điều kiện kết thúc trong mệnh đề WHERE của thành viên đệ quy mà cuối cùng sẽ không trả về hàng nào. Ngoài ra, hầu hết các cơ sở dữ liệu cung cấp tùy chọn MAXRECURSION (SQL Server) hoặc tham số tương tự để giới hạn số lần lặp. BigQuery mặc định giới hạn 500 lần lặp đệ quy.

### #282. Làm thế nào để tái cấu trúc một truy vấn với nhiều truy vấn con lồng nhau bằng cách dùng CTE?
**Mức độ:** `Mid-level`

Tái cấu trúc bao gồm việc trích xuất mỗi truy vấn con lồng nhau thành một CTE có tên riêng biệt, bắt đầu với truy vấn con sâu nhất. Mỗi CTE đại diện cho một bước logic trong xử lý dữ liệu. Các CTE tiếp theo có thể tham chiếu các CTE trước đó, tạo ra một pipeline biến đổi dễ đọc từ trên xuống dưới. Truy vấn cuối chỉ chứa các tham chiếu đến các CTE có tên.

### #283. NOT IN có thể gây ra vấn đề gì với truy vấn con chứa giá trị NULL?
**Mức độ:** `Mid-level`

Khi truy vấn con được sử dụng với NOT IN chứa giá trị NULL, kết quả luôn là tập hợp rỗng. Điều này đến từ logic ba giá trị của SQL: bất kỳ so sánh nào với NULL đều trả về UNKNOWN, và NOT IN yêu cầu tất cả các so sánh đều là FALSE để trả về TRUE. Chỉ cần một giá trị NULL duy nhất cũng đủ để làm cho kết quả không xác định. NOT EXISTS không gặp vấn đề này.

### #284. Làm thế nào để dùng CTE để tính tổng toàn cục và hiển thị nó trên mỗi hàng của kết quả chi tiết?
**Mức độ:** `Mid-level`

Một CTE vô hướng có thể tính tổng toàn cục (ví dụ tổng doanh thu), sau đó được join với CROSS JOIN vào bảng chi tiết để thêm giá trị đó vào mỗi hàng. Điều này cho phép tính phần trăm so với tổng hoặc độ lệch so với trung bình mà không cần truy vấn con lặp lại trong SELECT. Cách tiếp cận này dễ đọc hơn so với truy vấn con vô hướng trong mệnh đề SELECT.

### #285. Công cụ SQL xử lý CTE theo thứ tự thực thi nào so với truy vấn chính?
**Mức độ:** `Mid-level`

CTE được đánh giá logic trước truy vấn chính, theo thứ tự chúng được khai báo. Tuy nhiên, trình tối ưu truy vấn có thể chọn vật chất hóa chúng (tính một lần và lưu trữ) hoặc inline chúng (tích hợp vào truy vấn chính như một truy vấn con). Hành vi phụ thuộc vào công cụ SQL: PostgreSQL mặc định vật chất hóa CTE, trong khi BigQuery và MySQL inline chúng để tối ưu hóa thực thi.
