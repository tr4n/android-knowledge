# 13. Data Modeling cho Data Engineering

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#251** (`Mid-level`) — Star schema là gì?
- **#252** (`Mid-level`) — Sự khác biệt giữa fact table và dimension table là gì?
- **#253** (`Mid-level`) — Grain của fact table là gì?
- **#254** (`Mid-level`) — Sự khác biệt giữa star schema và snowflake schema là gì?
- **#255** (`Mid-level`) — Conformed dimension là gì?
- **#256** (`Mid-level`) — Metric cộng được là gì?
- **#257** (`Mid-level`) — Metric bán cộng được là gì?
- **#258** (`Mid-level`) — Metric không cộng được là gì?
- **#259** (`Mid-level`) — Chuẩn hóa dạng chuẩn thứ nhất (1NF) là gì?
- **#260** (`Mid-level`) — Dạng chuẩn thứ hai (2NF) là gì?
- **#261** (`Mid-level`) — Dạng chuẩn thứ ba (3NF) là gì?
- **#262** (`Mid-level`) — Slowly Changing Dimension Type 1 (SCD Type 1) là gì?
- **#263** (`Mid-level`) — Slowly Changing Dimension Type 2 (SCD Type 2) là gì?
- **#264** (`Mid-level`) — Slowly Changing Dimension Type 3 (SCD Type 3) là gì?
- **#265** (`Mid-level`) — Data Vault 2.0 là gì?
- **#266** (`Mid-level`) — Vai trò của Hub trong Data Vault là gì?
- **#267** (`Mid-level`) — Vai trò của Satellite trong Data Vault là gì?
- **#268** (`Mid-level`) — Sự khác biệt giữa natural key và surrogate key là gì?
- **#269** (`Mid-level`) — Trong bối cảnh nào nên ưu tiên star schema hơn snowflake schema?
- **#270** (`Mid-level`) — Degenerate dimension là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #251. Star schema là gì?
**Mức độ:** `Mid-level`

Star schema là một mô hình dữ liệu chiều, trong đó một fact table trung tâm được bao quanh bởi các dimension table. Fact table chứa các metric và foreign key đến các dimension, các dimension chứa các thuộc tính mô tả. Cấu trúc đơn giản, đã denormalize này tối ưu hóa hiệu suất truy vấn phân tích bằng cách giảm thiểu các join.

### #252. Sự khác biệt giữa fact table và dimension table là gì?
**Mức độ:** `Mid-level`

Fact table chứa các phép đo định lượng (metric) và foreign key đến các dimension. Nó ghi lại các sự kiện hoặc giao dịch. Dimension table chứa các thuộc tính mô tả (ai, cái gì, ở đâu, khi nào) cho phép lọc và nhóm các fact. Fact là số và có thể tổng hợp, dimension là văn bản và mô tả.

### #253. Grain của fact table là gì?
**Mức độ:** `Mid-level`

Grain định nghĩa mức độ chi tiết của một dòng trong fact table. Nó trả lời câu hỏi: một dòng thực sự đại diện cho điều gì? Ví dụ, một giao dịch bán hàng mỗi dòng, một giao dịch bán hàng mỗi ngày mỗi sản phẩm, hoặc một giao dịch bán hàng mỗi giờ. Định nghĩa grain là bước đầu tiên trong dimensional modeling vì nó xác định dimension nào cần thiết và mức độ tổng hợp nào được lưu trữ.

### #254. Sự khác biệt giữa star schema và snowflake schema là gì?
**Mức độ:** `Mid-level`

Trong star schema, các dimension được denormalize (một bảng cho mỗi dimension). Trong snowflake schema, các dimension được chuẩn hóa thành nhiều bảng có liên quan. Ví dụ, một dimension Product có thể được tách thành các bảng Product, Category và Subcategory. Snowflake tiết kiệm dung lượng nhưng yêu cầu nhiều join hơn.

### #255. Conformed dimension là gì?
**Mức độ:** `Mid-level`

Conformed dimension là một dimension được chia sẻ giống hệt nhau giữa nhiều fact table hoặc data mart. Nó đảm bảo cùng các thuộc tính, key và giá trị được sử dụng ở mọi nơi, cho phép phân tích chéo nhất quán. Ví dụ, conformed Date hoặc Customer dimension đảm bảo các báo cáo bán hàng và hỗ trợ sử dụng cùng định nghĩa về khách hàng.

### #256. Metric cộng được là gì?
**Mức độ:** `Mid-level`

Một metric cộng được có thể được tính tổng trên tất cả các dimension mà không mất đi ý nghĩa. Số tiền bán hàng, số lượng bán hoặc số lần click là các ví dụ điển hình. Các metric này cho phép tổng hợp linh hoạt: tổng theo ngày, theo khu vực, theo sản phẩm, v.v. Chúng chiếm phần lớn các metric trong fact table.

### #257. Metric bán cộng được là gì?
**Mức độ:** `Mid-level`

Một metric bán cộng được có thể được tính tổng trên một số dimension nhưng không phải tất cả. Số dư tài khoản ngân hàng là ví dụ điển hình: có thể tính tổng theo khách hàng nhưng không theo ngày (nếu không bạn sẽ cộng nhiều trạng thái của cùng một tài khoản). Tồn kho có sẵn là một ví dụ điển hình khác. Các metric này yêu cầu các hàm tổng hợp cụ thể như LAST_VALUE hoặc AVG tùy theo ngữ cảnh.

### #258. Metric không cộng được là gì?
**Mức độ:** `Mid-level`

Một metric không cộng được không bao giờ có thể được tính tổng một cách có ý nghĩa trên bất kỳ dimension nào. Tỷ lệ, phần trăm và trung bình là các ví dụ điển hình. Tỷ lệ chuyển đổi hoặc lợi nhuận không thể cộng. Các metric này phải được tính lại từ các thành phần cộng được cơ bản trong mỗi lần tổng hợp.

### #259. Chuẩn hóa dạng chuẩn thứ nhất (1NF) là gì?
**Mức độ:** `Mid-level`

Dạng chuẩn thứ nhất (1NF) yêu cầu mỗi cột chứa một giá trị nguyên tử duy nhất (không thể chia nhỏ) và không có nhóm lặp lại. Ví dụ, lưu trữ nhiều số điện thoại trong một cột vi phạm 1NF. Mỗi giá trị phải là nguyên tử và bảng phải có một primary key. Đây là cấp độ cơ bản của chuẩn hóa.

### #260. Dạng chuẩn thứ hai (2NF) là gì?
**Mức độ:** `Mid-level`

Dạng chuẩn thứ hai (2NF) trước hết yêu cầu 1NF, sau đó tất cả các thuộc tính không phải key phải phụ thuộc vào toàn bộ primary key (không chỉ một phần). Nếu key bao gồm nhiều cột, mỗi thuộc tính phải phụ thuộc vào toàn bộ. Ví dụ, trong một bảng với key (order_id, product_id), product_name chỉ phụ thuộc vào product_id và do đó vi phạm 2NF.

### #261. Dạng chuẩn thứ ba (3NF) là gì?
**Mức độ:** `Mid-level`

Dạng chuẩn thứ ba (3NF) trước hết yêu cầu 2NF, sau đó không có thuộc tính không phải key nào phụ thuộc bắc cầu vào một thuộc tính không phải key khác. Nói cách khác, mỗi thuộc tính không phải key phải phụ thuộc trực tiếp vào primary key. Ví dụ, nếu city phụ thuộc vào postal_code và postal_code phụ thuộc vào key, có sự phụ thuộc bắc cầu vi phạm 3NF.

### #262. Slowly Changing Dimension Type 1 (SCD Type 1) là gì?
**Mức độ:** `Mid-level`

SCD Type 1 bao gồm việc ghi đè trực tiếp giá trị cũ bằng giá trị mới mà không giữ lại lịch sử. Khi địa chỉ của khách hàng thay đổi, giá trị cũ chỉ đơn giản là được thay thế bằng giá trị mới. Đây là phương pháp đơn giản nhất nhưng lịch sử bị mất. Nó phù hợp cho việc sửa lỗi hoặc các thuộc tính có lịch sử không liên quan đến phân tích.

### #263. Slowly Changing Dimension Type 2 (SCD Type 2) là gì?
**Mức độ:** `Mid-level`

SCD Type 2 bảo toàn lịch sử đầy đủ bằng cách tạo một dòng mới cho mỗi thay đổi. Các cột như effective_date, end_date và is_current được sử dụng để quản lý các phiên bản. Surrogate key khác nhau cho mỗi phiên bản trong khi natural key vẫn giống hệt nhau. Phương pháp này cho phép phân tích lịch sử nhưng làm tăng khối lượng dữ liệu.

### #264. Slowly Changing Dimension Type 3 (SCD Type 3) là gì?
**Mức độ:** `Mid-level`

SCD Type 3 thêm một cột bổ sung để lưu trữ giá trị trước đó (ví dụ, previous_address ngoài current_address). Chỉ lịch sử hạn chế (thường là một giá trị trước đó) được giữ lại. Phương pháp này hữu ích khi bạn muốn so sánh trạng thái hiện tại với trạng thái trước đó mà không cần lưu trữ toàn bộ lịch sử.

### #265. Data Vault 2.0 là gì?
**Mức độ:** `Mid-level`

Data Vault 2.0 là một phương pháp luận mô hình hóa data warehouse với ba loại bảng: Hubs (key nghiệp vụ duy nhất), Links (quan hệ giữa các hub) và Satellites (thuộc tính mô tả và lịch sử). Cách tiếp cận này được thiết kế để tính linh hoạt, khả năng kiểm toán và tích hợp đa nguồn. Nó tách các business key khỏi các thuộc tính, tạo điều kiện cho sự phát triển của mô hình.

### #266. Vai trò của Hub trong Data Vault là gì?
**Mức độ:** `Mid-level`

Hub chứa các business key duy nhất của một thực thể (ví dụ, customer_id, product_sku). Nó không lưu các thuộc tính mô tả, chỉ lưu business key, một surrogate key (hash key), ngày tải và nguồn. Hub đại diện cho các khái niệm nghiệp vụ cơ bản và là điểm neo cho Links và Satellites.

### #267. Vai trò của Satellite trong Data Vault là gì?
**Mức độ:** `Mid-level`

Satellite lưu trữ các thuộc tính mô tả và lịch sử thay đổi của một Hub hoặc Link. Nó chứa foreign key tới phần tử cha, các thuộc tính, ngày tải và nguồn. Mỗi thay đổi thuộc tính tạo ra một dòng mới, cho phép tái tạo trạng thái tại bất kỳ thời điểm nào. Một Hub có thể có nhiều Satellite để phân tách các thuộc tính theo nguồn hoặc miền.

### #268. Sự khác biệt giữa natural key và surrogate key là gì?
**Mức độ:** `Mid-level`

Natural key là một định danh nghiệp vụ tồn tại trong dữ liệu nguồn (email, số an sinh xã hội, SKU sản phẩm). Surrogate key là một định danh kỹ thuật được hệ thống tạo ra (auto-increment, UUID, hash). Surrogate key được ưa chuộng trong data warehouse vì chúng ổn định, hiệu quả và độc lập với hệ thống nguồn.

### #269. Trong bối cảnh nào nên ưu tiên star schema hơn snowflake schema?
**Mức độ:** `Mid-level`

Star schema được ưa chuộng khi hiệu suất đọc là ưu tiên và dung lượng ổ đĩa không phải là hạn chế chính. Các công cụ BI hiện đại và data warehouse trên đám mây được tối ưu hóa cho các join đơn giản của star schema. Snowflake hữu ích khi dung lượng là quan trọng hoặc để duy trì chuẩn hóa nghiêm ngặt. Trên thực tế, star schema là lựa chọn mặc định cho hầu hết các data warehouse phân tích.

### #270. Degenerate dimension là gì?
**Mức độ:** `Mid-level`

Degenerate dimension là một thuộc tính dimension được lưu trữ trực tiếp trong fact table thay vì trong một dimension table riêng biệt. Số đơn hàng, số hóa đơn hoặc số giao dịch là các ví dụ điển hình. Các giá trị này không có thuộc tính mô tả bổ sung để chứng minh cho một bảng chuyên dụng nhưng cho phép nhóm hoặc lọc các fact.
