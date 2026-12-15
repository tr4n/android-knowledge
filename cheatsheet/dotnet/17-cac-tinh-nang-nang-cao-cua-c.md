# 17. Các tính năng nâng cao của C#

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#331** (`Mid-level`) — Record trong C# là gì?
- **#332** (`Mid-level`) — Sự khác biệt giữa out và ref trong C# là gì?
- **#333** (`Mid-level`) — Pattern matching trong C# là gì?
- **#334** (`Mid-level`) — Tuple trong C# là gì và khai báo nó như thế nào?
- **#335** (`Mid-level`) — Local function trong C# là gì?
- **#336** (`Mid-level`) — Deconstruction trong C# là gì?
- **#337** (`Mid-level`) — Khi nào nên dùng record thay vì class trong C#?
- **#338** (`Mid-level`) — Sự khác biệt giữa tuple và record trong C# là gì?
- **#339** (`Mid-level`) — Từ khóa with hoạt động với records trong C# như thế nào?
- **#340** (`Mid-level`) — Lợi thế của local functions so với lambdas là gì?
- **#341** (`Mid-level`) — property pattern trong pattern matching là gì?
- **#342** (`Mid-level`) — Làm thế nào để dùng discard trong deconstruction của tuple?
- **#343** (`Mid-level`) — Sự khác biệt giữa switch statement và switch expression trong C# là gì?
- **#344** (`Mid-level`) — positional record trong C# là gì và khai báo nó như thế nào?
- **#345** (`Mid-level`) — Làm thế nào để xử lý các trường hợp mặc định trong một switch expression trong C#?
- **#346** (`Mid-level`) — Tác động về hiệu năng của record so với class là gì?
- **#347** (`Mid-level`) — Làm thế nào để triển khai một phương thức Deconstruct tùy chỉnh cho một kiểu tùy chỉnh?
- **#348** (`Mid-level`) — relational pattern trong pattern matching là gì và cách sử dụng nó như thế nào?
- **#349** (`Mid-level`) — Khi nào nên sử dụng static local function trong C#?
- **#350** (`Mid-level`) — Làm thế nào để kết hợp nhiều pattern với các toán tử and, or và not trong C#?

---

## Câu hỏi & Câu trả lời nhanh

### #331. Record trong C# là gì?
**Mức độ:** `Mid-level`

Record là một reference type bất biến được giới thiệu trong C# 9, cung cấp cú pháp ngắn gọn để tạo các kiểu dữ liệu với sự bằng nhau dựa trên giá trị. Khác với class thông thường sử dụng sự bằng nhau theo tham chiếu, record so sánh giá trị của các thuộc tính. Hãy dùng record cho DTO, value object và các kiểu bất biến nơi cần sự bằng nhau dựa trên giá trị.

### #332. Sự khác biệt giữa out và ref trong C# là gì?
**Mức độ:** `Mid-level`

Tham số out không yêu cầu khởi tạo trước khi gọi method nhưng phải được gán trong method, trong khi ref yêu cầu khởi tạo trước khi gọi và có thể được sửa đổi hoặc không trong method. Cả hai đều truyền theo tham chiếu nhưng out được tối ưu hóa để trả về nhiều giá trị trong khi ref được dùng để sửa đổi một biến đã có. Hãy dùng out cho các method trả về nhiều kết quả và ref khi cần sửa đổi một giá trị đã có.

### #333. Pattern matching trong C# là gì?
**Mức độ:** `Mid-level`

Pattern matching là một tính năng cho phép kiểm tra một giá trị với các pattern khác nhau (kiểu, giá trị, thuộc tính) và thực thi mã dựa trên pattern khớp. Được giới thiệu trong C# 7 và cải tiến ở các phiên bản sau, nó đơn giản hóa các cấu trúc điều kiện phức tạp với switch expression, property pattern và type pattern. Hãy dùng pattern matching để thay thế các chuỗi if-else phức tạp và cải thiện khả năng đọc mã.

### #334. Tuple trong C# là gì và khai báo nó như thế nào?
**Mức độ:** `Mid-level`

Tuple là một value type nhẹ cho phép nhóm nhiều giá trị thuộc các kiểu khác nhau mà không cần tạo một class riêng. Được giới thiệu trong C# 7, tuple có thể có tên phần tử để rõ ràng hơn và hỗ trợ deconstruction. Khai báo bằng cú pháp dấu ngoặc đơn hoặc ValueTuple. Hãy dùng tuple để trả về nhiều giá trị từ một method hoặc nhóm dữ liệu tạm thời mà không cần tạo kiểu chính thức.

### #335. Local function trong C# là gì?
**Mức độ:** `Mid-level`

Local function là một method được định nghĩa bên trong thân của một method khác, chỉ hiển thị trong scope đó. Được giới thiệu trong C# 7, local function có thể bắt các biến từ scope cha, hỗ trợ generic và có thể là async. Khác với lambda, chúng có thể đệ quy và có hiệu năng tốt hơn vì không cần cấp phát delegate. Hãy dùng local function để đóng gói logic phụ trợ chỉ được sử dụng bên trong một method.

### #336. Deconstruction trong C# là gì?
**Mức độ:** `Mid-level`

Deconstruction là một cú pháp cho phép phân tách một đối tượng thành các phần cấu thành của nó và gán mỗi phần cho một biến riêng biệt trong một câu lệnh duy nhất. Được giới thiệu trong C# 7, nó hoạt động với tuples, records và các kiểu tùy chỉnh triển khai phương thức Deconstruct. Deconstruction đơn giản hóa việc trích xuất nhiều giá trị mà không cần tạo các biến tạm thời. Sử dụng deconstruction để cải thiện khả năng đọc khi trích xuất nhiều giá trị từ một đối tượng.

### #337. Khi nào nên dùng record thay vì class trong C#?
**Mức độ:** `Mid-level`

Sử dụng record cho DTOs, value objects và các kiểu bất biến khi cần sự bằng nhau dựa trên giá trị, chẳng hạn như các đối tượng truyền dữ liệu giữa các tầng hoặc dữ liệu cấu hình. Records tự động cung cấp sự bằng nhau dựa trên giá trị, ToString tùy chỉnh và cú pháp with cho các bản sao đã sửa đổi. Sử dụng class cho các thực thể có danh tính, các đối tượng có thể thay đổi hoặc khi cần kiểm soát chi tiết về sự bằng nhau. Records giảm boilerplate cho các kiểu dữ liệu đơn giản.

### #338. Sự khác biệt giữa tuple và record trong C# là gì?
**Mức độ:** `Mid-level`

Tuples là các kiểu giá trị nhẹ để nhóm dữ liệu tạm thời mà không có ngữ nghĩa nghiệp vụ, trong khi records là các kiểu tham chiếu đại diện cho các khái niệm nghiệp vụ với sự bằng nhau dựa trên giá trị. Tuples sử dụng ít bộ nhớ hơn nhưng không có các phương thức tùy chỉnh, trong khi records hỗ trợ các phương thức, thuộc tính được tính toán và kế thừa. Sử dụng tuples để trả về nhiều giá trị hoặc nhóm tạm thời, và records cho các kiểu miền với ngữ nghĩa rõ ràng.

### #339. Từ khóa with hoạt động với records trong C# như thế nào?
**Mức độ:** `Mid-level`

Từ khóa with tạo ra một bản sao đã sửa đổi của record bằng cách cho phép chỉ định những thuộc tính nào cần thay đổi trong khi giữ nguyên các giá trị khác. Điều này giúp dễ dàng tạo các bản sao bất biến với một vài sửa đổi mà không cần tạo một hàm khởi tạo cụ thể. Trình biên dịch tự động tạo một phương thức nhân bản sao chép tất cả các thuộc tính rồi áp dụng các sửa đổi đã chỉ định. Sử dụng with để duy trì tính bất biến trong khi tạo các biến thể của các đối tượng hiện có.

### #340. Lợi thế của local functions so với lambdas là gì?
**Mức độ:** `Mid-level`

Local functions có hiệu suất tốt hơn vì chúng không yêu cầu cấp phát delegate trên heap, hỗ trợ đệ quy một cách tự nhiên và có thể là generic. Chúng cũng dễ đọc hơn với cú pháp phương thức đầy đủ bao gồm các bổ ngữ như async hoặc static. Lambdas ngắn gọn hơn cho các thao tác đơn giản nhưng tạo ra một cấp phát delegate. Sử dụng local functions cho các helper phức tạp và lambdas cho các thao tác LINQ đơn giản.

### #341. property pattern trong pattern matching là gì?
**Mức độ:** `Mid-level`

Một property pattern cho phép kiểm tra giá trị các thuộc tính của một object trực tiếp trong biểu thức pattern matching mà không cần tạo biến tạm. Được giới thiệu trong C# 8, nó đơn giản hóa các phép kiểm tra điều kiện phức tạp bằng cách cho phép xác minh nhiều thuộc tính cùng lúc với cú pháp ngắn gọn. property pattern có thể được lồng nhau để kiểm tra thuộc tính của thuộc tính. Hãy dùng property pattern để thay thế các chuỗi if phức tạp kiểm tra nhiều thuộc tính của một object.

### #342. Làm thế nào để dùng discard trong deconstruction của tuple?
**Mức độ:** `Mid-level`

discard sử dụng ký hiệu underscore để bỏ qua một cách rõ ràng một số giá trị trong quá trình deconstruction mà không tạo ra biến không dùng đến. Được giới thiệu trong C# 7, nó cải thiện khả năng đọc bằng cách chỉ rõ những giá trị nào bị bỏ qua một cách có chủ ý. Trình biên dịch tối ưu hóa discard bằng cách không tạo biến tạm. Hãy dùng discard để chỉ trích xuất những giá trị cần thiết từ một tuple hoặc pattern matching trong khi vẫn giữ mã sạch mà không có cảnh báo từ trình biên dịch.

### #343. Sự khác biệt giữa switch statement và switch expression trong C# là gì?
**Mức độ:** `Mid-level`

switch statement thực thi các khối mã với break hoặc return, trong khi switch expression trả về một giá trị trực tiếp và dùng toán tử mũi tên để ánh xạ pattern tới kết quả. switch expression ngắn gọn hơn, mặc định là toàn diện nên cần một trường hợp mặc định underscore, và hỗ trợ pattern matching nâng cao. switch statement cho phép nhiều lệnh trên mỗi trường hợp. Hãy dùng switch expression cho các phép gán dựa trên điều kiện và switch statement cho logic nhiều bước.

### #344. positional record trong C# là gì và khai báo nó như thế nào?
**Mức độ:** `Mid-level`

positional record là một record có primary constructor được khai báo bằng cú pháp ngắn gọn trong dấu ngoặc đơn ngay sau tên kiểu. Nó tự động tạo ra các thuộc tính init-only public, một constructor, một phương thức Deconstruct và sự bằng nhau dựa trên giá trị. Cú pháp này giảm boilerplate so với các class truyền thống. Hãy dùng positional record cho các DTO và value object đơn giản cần tính bất biến và deconstruction mà không có logic nghiệp vụ phức tạp.

### #345. Làm thế nào để xử lý các trường hợp mặc định trong một switch expression trong C#?
**Mức độ:** `Mid-level`

Trong một switch expression, hãy dùng discard underscore làm trường hợp cuối cùng để xử lý mọi giá trị không khớp, làm cho biểu thức trở nên toàn diện. Khác với switch statement vốn có trường hợp default tùy chọn, switch expression phải bao phủ tất cả các trường hợp có thể hoặc có một trường hợp underscore để biên dịch được. Trình biên dịch kiểm tra tính toàn diện và cảnh báo nếu thiếu trường hợp. Hãy dùng underscore để cung cấp một giá trị mặc định an toàn hoặc ném một exception cho các trường hợp không hợp lệ.

### #346. Tác động về hiệu năng của record so với class là gì?
**Mức độ:** `Mid-level`

Record có hiệu năng thấp hơn một chút trong việc so sánh bằng và băm vì chúng so sánh tất cả các giá trị thuộc tính thay vì so sánh tham chiếu. Tuy nhiên, chúng được cấp phát trên heap giống như class và không có chi phí bộ nhớ đáng kể. Trình biên dịch tạo ra các phương thức Equals và GetHashCode được tối ưu hóa. Đối với các collection hoặc so sánh thường xuyên trên các đối tượng lớn, hãy cân nhắc tác động, nhưng đối với hầu hết các DTO, lợi ích về khả năng đọc và bảo trì vượt trội hơn chi phí hiệu năng nhỏ.

### #347. Làm thế nào để triển khai một phương thức Deconstruct tùy chỉnh cho một kiểu tùy chỉnh?
**Mức độ:** `Mid-level`

Tạo một phương thức public tên là Deconstruct với các tham số out cho mỗi giá trị cần trích xuất. Trình biên dịch nhận diện phương thức này và cho phép phân rã bằng cú pháp dấu ngoặc đơn. Có thể tồn tại nhiều phương thức Deconstruct với số lượng tham số khác nhau để hỗ trợ các kịch bản phân rã khác nhau. Record tự động tạo một phương thức Deconstruct cho tất cả các thuộc tính của chúng. Sử dụng Deconstruct để cho phép trích xuất ngắn gọn nhiều giá trị từ các kiểu tùy chỉnh trong mã client.

### #348. relational pattern trong pattern matching là gì và cách sử dụng nó như thế nào?
**Mức độ:** `Mid-level`

Một relational pattern sử dụng các toán tử so sánh nhỏ hơn, lớn hơn, nhỏ hơn hoặc bằng, lớn hơn hoặc bằng để kiểm tra các giá trị số trực tiếp trong pattern matching. Được giới thiệu trong C# 9, nó đơn giản hóa việc kiểm tra phạm vi mà không cần tạo các điều kiện if lồng nhau. Các relational pattern có thể được kết hợp với and, or, not để tạo ra các điều kiện phức tạp. Sử dụng relational pattern để phân loại các giá trị số thành các danh mục hoặc xác thực phạm vi một cách ngắn gọn trong switch expression.

### #349. Khi nào nên sử dụng static local function trong C#?
**Mức độ:** `Mid-level`

Sử dụng static local function khi hàm trợ giúp không cần truy cập các biến của scope cha, điều này tránh được việc capture ngoài ý muốn và cải thiện hiệu năng bằng cách ngăn việc cấp phát closure. Bổ từ static buộc trình biên dịch tạo ra lỗi nếu hàm cố gắng truy cập các biến cục bộ hoặc tham số của phương thức cha. Điều này làm cho ý định trở nên rõ ràng và ngăn chặn các lỗi capture. Sử dụng static local function cho các hàm trợ giúp thuần túy mang tính hàm mà không có trạng thái dùng chung.

### #350. Làm thế nào để kết hợp nhiều pattern với các toán tử and, or và not trong C#?
**Mức độ:** `Mid-level`

Các toán tử logic and, or và not có thể kết hợp nhiều pattern để tạo ra các điều kiện phức tạp một cách ngắn gọn trong pattern matching. Được giới thiệu trong C# 9, chúng cho phép kiểm tra nhiều điều kiện đồng thời mà không cần tạo các khối if lồng nhau. Toán tử and yêu cầu tất cả các pattern phải khớp, or yêu cầu ít nhất một khớp, và not đảo ngược kết quả. Sử dụng các bộ kết hợp này để biểu đạt các quy tắc nghiệp vụ phức tạp một cách khai báo và dễ đọc trong switch expression hoặc is pattern.
