# 17. Data Modeling

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#326** (`Mid-level`) — Star schema trong data modeling là gì?
- **#327** (`Mid-level`) — Vai trò của fact table trong mô hình chiều là gì?
- **#328** (`Mid-level`) — Dimension table trong mô hình chiều là gì?
- **#329** (`Mid-level`) — Grain (granularity) của một fact table là gì?
- **#330** (`Mid-level`) — Sự khác biệt giữa thước đo cộng được và thước đo bán cộng được là gì?
- **#331** (`Mid-level`) — Sự khác biệt giữa star schema và snowflake schema là gì?
- **#332** (`Mid-level`) — Dạng chuẩn thứ nhất (1NF) trong chuẩn hóa cơ sở dữ liệu là gì?
- **#333** (`Mid-level`) — Dạng chuẩn thứ hai (2NF) là gì?
- **#334** (`Mid-level`) — Dạng chuẩn thứ ba (3NF) là gì?
- **#335** (`Mid-level`) — Tại sao phi chuẩn hóa dữ liệu trong một data warehouse?
- **#336** (`Mid-level`) — Slowly Changing Dimension (SCD) Type 1 là gì?
- **#337** (`Mid-level`) — Slowly Changing Dimension (SCD) Type 2 là gì?
- **#338** (`Mid-level`) — Slowly Changing Dimension (SCD) Type 3 là gì?
- **#339** (`Mid-level`) — Sự khác biệt giữa natural key và surrogate key là gì?
- **#340** (`Mid-level`) — Sự khác biệt giữa transactional fact table và periodic snapshot fact table là gì?
- **#341** (`Mid-level`) — Trong star schema cho e-commerce, các dimension nào thường được liên kết với fact table Sales?
- **#342** (`Mid-level`) — Degenerate dimension là gì?
- **#343** (`Mid-level`) — Conformed dimension là gì và tại sao quan trọng?
- **#344** (`Mid-level`) — Sự khác biệt giữa OLTP và OLAP về mặt mô hình hóa dữ liệu là gì?
- **#345** (`Mid-level`) — Constellation schema (galaxy schema) trong data modeling là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #326. Star schema trong data modeling là gì?
**Mức độ:** `Mid-level`

Star schema là kiến trúc mô hình hóa chiều trong đó một fact table trung tâm được bao quanh bởi các dimension table kết nối trực tiếp. Cấu trúc này đơn giản hóa các truy vấn phân tích và tối ưu hóa hiệu suất bằng cách tránh nhiều join giữa các dimension. Tên gọi xuất phát từ hình dạng trực quan của sơ đồ, trong đó fact table trung tâm giống thân của một ngôi sao và các dimension là các nhánh.

### #327. Vai trò của fact table trong mô hình chiều là gì?
**Mức độ:** `Mid-level`

Fact table lưu trữ các thước đo định lượng (doanh thu, số lượng bán, số lượt nhấp) và các foreign key đến các dimension table. Nó đại diện cho các sự kiện hoặc giao dịch kinh doanh. Mỗi hàng tương ứng với một sự kiện có thể đo lường được ở mức granularity xác định. Các cột số (measures) là dữ liệu mà các nhà phân tích tổng hợp trong truy vấn của họ.

### #328. Dimension table trong mô hình chiều là gì?
**Mức độ:** `Mid-level`

Dimension table chứa các thuộc tính mô tả để định tính các thước đo trong fact table. Ví dụ, dimension Sản phẩm chứa tên, danh mục, thương hiệu và đơn giá. Dimension cho phép lọc, nhóm và phân chia dữ liệu trong quá trình phân tích. Chúng thường được phi chuẩn hóa để đơn giản hóa truy vấn và tránh các join bổ sung.

### #329. Grain (granularity) của một fact table là gì?
**Mức độ:** `Mid-level`

Grain định nghĩa mức độ chi tiết của mỗi hàng trong fact table. Ví dụ, grain có thể là một giao dịch riêng lẻ, một lần bán theo ngày theo sản phẩm, hoặc một bản tóm tắt hàng tháng theo cửa hàng. Định nghĩa grain là bước đầu tiên trong quy trình mô hình hóa chiều của Kimball, vì nó xác định các dimension và thước đo nào có thể. Grain quá thô ngăn cản các phân tích chi tiết, trong khi quá tinh có thể ảnh hưởng đến hiệu suất.

### #330. Sự khác biệt giữa thước đo cộng được và thước đo bán cộng được là gì?
**Mức độ:** `Mid-level`

Một thước đo cộng được có thể được cộng trên tất cả các dimension (ví dụ: doanh thu, số lượng bán). Thước đo bán cộng được chỉ có thể được cộng trên một số dimension nhưng không phải tất cả. Ví dụ điển hình là số dư tài khoản ngân hàng: nó cộng được trên dimension khách hàng (cộng số dư của tất cả khách hàng có ý nghĩa) nhưng không trên dimension thời gian (cộng số dư tháng 1 và tháng 2 là vô nghĩa). Các thước đo không cộng được như tỷ lệ không thể được cộng trên bất kỳ dimension nào.

### #331. Sự khác biệt giữa star schema và snowflake schema là gì?
**Mức độ:** `Mid-level`

Trong star schema, các dimension table được phi chuẩn hóa và kết nối trực tiếp với fact table. Trong snowflake schema, các dimension được chuẩn hóa thành các bảng con phân cấp. Ví dụ, thay vì một dimension Sản phẩm với danh mục và danh mục con, snowflake sẽ có một bảng Sản phẩm liên kết với bảng Danh mục, chính bảng đó lại liên kết với bảng Danh mục con. Snowflake tiết kiệm không gian lưu trữ nhưng làm phức tạp các truy vấn với các join bổ sung.

### #332. Dạng chuẩn thứ nhất (1NF) trong chuẩn hóa cơ sở dữ liệu là gì?
**Mức độ:** `Mid-level`

Dạng chuẩn thứ nhất (1NF) yêu cầu mỗi ô chứa một giá trị nguyên tử duy nhất và mỗi hàng là duy nhất. Điều này có nghĩa là không nên có nhóm lặp lại hoặc danh sách giá trị trong một cột duy nhất. Ví dụ, một cột 'phones' chứa '0601, 0602, 0603' vi phạm 1NF. Người ta nên tạo một bảng riêng cho điện thoại hoặc có một hàng cho mỗi số. 1NF là nền tảng mà các dạng chuẩn khác được xây dựng dựa trên.

### #333. Dạng chuẩn thứ hai (2NF) là gì?
**Mức độ:** `Mid-level`

Dạng chuẩn thứ hai (2NF) áp dụng cho các bảng có khóa chính kết hợp. Nó yêu cầu bảng phải ở 1NF và mọi cột không phải khóa phụ thuộc vào toàn bộ khóa chính, không chỉ một phần. Ví dụ, trong bảng (order_id, product_id, product_name, quantity), product_name chỉ phụ thuộc vào product_id (phụ thuộc một phần). Để đạt 2NF, product_name nên được chuyển sang bảng Product riêng.

### #334. Dạng chuẩn thứ ba (3NF) là gì?
**Mức độ:** `Mid-level`

Dạng chuẩn thứ ba (3NF) yêu cầu bảng ở 2NF và không có cột không phải khóa nào phụ thuộc bắc cầu vào cột không phải khóa khác. Ví dụ, trong bảng Employee (ID, name, department_id, department_name), department_name phụ thuộc vào department_id thay vì trực tiếp vào khóa chính ID. Để đạt 3NF, phải tạo bảng Department riêng. 3NF loại bỏ dư thừa dữ liệu và giảm các bất thường khi cập nhật.

### #335. Tại sao phi chuẩn hóa dữ liệu trong một data warehouse?
**Mức độ:** `Mid-level`

Phi chuẩn hóa bao gồm việc cố ý đưa vào sự dư thừa để cải thiện hiệu suất đọc. Trong một data warehouse, các truy vấn phân tích chiếm ưu thế (đọc lớn với tổng hợp), không giống cơ sở dữ liệu OLTP nơi việc ghi thường xuyên. Phi chuẩn hóa giảm số lượng join cần thiết, đơn giản hóa truy vấn cho các nhà phân tích, và cải thiện thời gian phản hồi. Đánh đổi là tăng không gian lưu trữ và độ phức tạp lớn hơn khi thực hiện cập nhật.

### #336. Slowly Changing Dimension (SCD) Type 1 là gì?
**Mức độ:** `Mid-level`

SCD Type 1 ghi đè giá trị cũ bằng giá trị mới mà không giữ lại bất kỳ lịch sử nào. Ví dụ, nếu khách hàng thay đổi địa chỉ, địa chỉ cũ đơn giản được thay thế. Cách tiếp cận này là đơn giản nhất để triển khai và phù hợp khi lịch sử không có giá trị phân tích. Nhược điểm là mất giá trị cũ vĩnh viễn, điều này ngăn cản bất kỳ phân tích hồi cứu nào dựa trên các thuộc tính trong quá khứ.

### #337. Slowly Changing Dimension (SCD) Type 2 là gì?
**Mức độ:** `Mid-level`

SCD Type 2 bảo toàn lịch sử đầy đủ bằng cách thêm một hàng mới cho mỗi thay đổi. Hàng cũ được đánh dấu là không hoạt động (thường có ngày kết thúc và cờ is_current). Hàng mới nhận ngày bắt đầu tương ứng với thay đổi. Cách tiếp cận này cho phép tái tạo trạng thái của dimension tại bất kỳ thời điểm nào, điều này cần thiết cho phân tích lịch sử. Đánh đổi là khối lượng dữ liệu tăng trong dimension table.

### #338. Slowly Changing Dimension (SCD) Type 3 là gì?
**Mức độ:** `Mid-level`

SCD Type 3 thêm một cột phụ để lưu trữ giá trị trước đó của một thuộc tính. Ví dụ, dimension Customer sẽ có các cột current_address và previous_address. Cách tiếp cận này chỉ giữ một cấp độ lịch sử (giá trị trước đó), khiến nó bị giới hạn cho việc theo dõi lịch sử đầy đủ. Nó hữu ích khi chỉ cần so sánh giữa trạng thái hiện tại và trước đó, như thay đổi phân khúc khách hàng.

### #339. Sự khác biệt giữa natural key và surrogate key là gì?
**Mức độ:** `Mid-level`

Natural key là một định danh kinh doanh tồn tại trong thế giới thực (số an sinh xã hội, mã sản phẩm SKU, email). Surrogate key là một định danh kỹ thuật do hệ thống tạo ra (auto-increment, UUID) không có ý nghĩa kinh doanh. Trong một data warehouse, surrogate key được ưu tiên vì chúng ổn định, hiệu suất tốt (số nguyên), và cho phép quản lý SCD Type 2 nơi một thực thể kinh doanh có thể có nhiều hàng lịch sử.

### #340. Sự khác biệt giữa transactional fact table và periodic snapshot fact table là gì?
**Mức độ:** `Mid-level`

Transactional fact table ghi lại một sự kiện điểm thời gian cho mỗi hàng (một lần bán, một lần nhấp, một cuộc gọi). Periodic snapshot fact table nắm bắt trạng thái của một quy trình ở các khoảng đều đặn (số dư hàng ngày, hàng tồn kho hàng tháng, pipeline bán hàng hàng tuần). Snapshot hữu ích khi tập trung vào trạng thái tích lũy tại một điểm nhất định thay vì các sự kiện riêng lẻ. Cũng có accumulating snapshot theo dõi tiến trình quy trình qua các cột mốc.

### #341. Trong star schema cho e-commerce, các dimension nào thường được liên kết với fact table Sales?
**Mức độ:** `Mid-level`

Fact table Sales e-commerce thường được bao quanh bởi các dimension Date (khi nào), Product (cái gì), Customer (ai), Channel (làm thế nào/ở đâu), và tùy chọn Promotion. Mỗi dimension cung cấp một trục phân tích khác nhau. Dimension Date gần như phổ quát trong tất cả các mô hình chiều vì phân tích dựa trên thời gian là cơ bản. Việc lựa chọn các dimension phụ thuộc vào grain được định nghĩa và nhu cầu phân tích của doanh nghiệp.

### #342. Degenerate dimension là gì?
**Mức độ:** `Mid-level`

Degenerate dimension là một thuộc tính chiều được lưu trữ trực tiếp trong fact table, không có dimension table riêng. Ví dụ điển hình là số đơn hàng hoặc số hóa đơn: nó đóng vai trò là định danh để nhóm các hàng trong fact table, nhưng không cần tạo dimension table chuyên dụng vì không có thuộc tính mô tả liên quan. Degenerate dimension đơn giản là một cột của fact table được sử dụng để lọc hoặc nhóm.

### #343. Conformed dimension là gì và tại sao quan trọng?
**Mức độ:** `Mid-level`

Conformed dimension là một dimension được chia sẻ trên nhiều fact table hoặc data mart, với định nghĩa và giá trị giống hệt nhau. Ví dụ, dimension Date hoặc Customer được sử dụng nhất quán trên các fact Sales, Support và Marketing. Conformed dimension cho phép phân tích xuyên domain với kết quả nhất quán. Không có conformed dimension, mỗi phòng ban có thể có định nghĩa riêng về 'customer' hoặc 'product', khiến các phân tích xuyên chức năng không thể thực hiện được.

### #344. Sự khác biệt giữa OLTP và OLAP về mặt mô hình hóa dữ liệu là gì?
**Mức độ:** `Mid-level`

OLTP (Online Transaction Processing) sử dụng các mô hình chuẩn hóa (3NF) được tối ưu hóa cho các thao tác ghi thường xuyên và tính nhất quán giao dịch. OLAP (Online Analytical Processing) sử dụng các mô hình chiều (star/snowflake) được tối ưu hóa cho các lần đọc lớn và tổng hợp. OLTP xử lý các thao tác đơn vị nhanh (chèn một đơn hàng), trong khi OLAP xử lý các truy vấn phức tạp trên khối lượng lớn (doanh thu theo khu vực theo quý). Data warehouse là hệ thống OLAP được cung cấp bởi nguồn OLTP.

### #345. Constellation schema (galaxy schema) trong data modeling là gì?
**Mức độ:** `Mid-level`

Constellation schema là một phần mở rộng của star schema chứa nhiều fact table chia sẻ các conformed dimension. Ví dụ, một data warehouse e-commerce có thể có một fact table Sales và một fact table Returns, chia sẻ các dimension Product, Customer, và Date. Schema này phổ biến trong các data warehouse doanh nghiệp nơi nhiều quy trình kinh doanh cùng tồn tại. Nó cho phép phân tích chéo các quy trình thông qua các dimension được chia sẻ.
