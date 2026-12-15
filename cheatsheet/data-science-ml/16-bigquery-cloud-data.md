# 16. BigQuery & Cloud Data

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#310** (`Mid-level`) — Google BigQuery là gì?
- **#311** (`Mid-level`) — Lợi thế chính của kiến trúc serverless của BigQuery là gì?
- **#312** (`Mid-level`) — BigQuery tính phí truy vấn ở chế độ on-demand như thế nào?
- **#313** (`Mid-level`) — Dataset trong BigQuery là gì?
- **#314** (`Mid-level`) — Phân vùng bảng trong BigQuery là gì và lợi ích chính của nó là gì?
- **#315** (`Mid-level`) — Sự khác biệt giữa phân vùng và clustering trong BigQuery là gì?
- **#316** (`Mid-level`) — Làm thế nào để truy cập các tập dữ liệu công khai của Google trong BigQuery?
- **#317** (`Mid-level`) — Phương pháp hay nhất nào giúp giảm đáng kể chi phí truy vấn trong BigQuery?
- **#318** (`Mid-level`) — Materialized view trong BigQuery là gì?
- **#319** (`Mid-level`) — BigQuery ML là gì và lợi ích chính của nó là gì?
- **#320** (`Mid-level`) — Sự khác biệt giữa giá on-demand và flat-rate trong BigQuery là gì?
- **#321** (`Mid-level`) — Làm thế nào để sử dụng BigQuery từ Python với client chính thức?
- **#322** (`Mid-level`) — Vai trò của tùy chọn WRITE_DISPOSITION khi tải dữ liệu vào BigQuery là gì?
- **#323** (`Mid-level`) — Làm thế nào để sử dụng các hàm cửa sổ (window functions) trong BigQuery để tính tổng tích lũy?
- **#324** (`Mid-level`) — External table trong BigQuery là gì và khi nào nên sử dụng?
- **#325** (`Mid-level`) — Làm thế nào để ước tính chi phí của một truy vấn BigQuery trước khi thực thi?
- **#326** (`Mid-level`) — Làm thế nào để tối ưu hóa một truy vấn kết hợp một bảng lớn (1 TB) với một bảng nhỏ (100 MB) trong BigQuery?
- **#327** (`Mid-level`) — Lợi ích của việc sử dụng các kiểu dữ liệu STRUCT và ARRAY trong BigQuery cho dữ liệu lồng nhau là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #310. Google BigQuery là gì?
**Mức độ:** `Mid-level`

BigQuery là một kho dữ liệu serverless, có khả năng mở rộng cao và tiết kiệm chi phí được cung cấp bởi Google Cloud Platform. Nó cho phép chạy các truy vấn SQL phân tích trên petabyte dữ liệu trong vài giây nhờ kiến trúc phân tán. Không giống các cơ sở dữ liệu truyền thống, BigQuery tách rời lưu trữ và tính toán, cho phép tính phí theo mức sử dụng và khả năng mở rộng gần như không giới hạn.

### #311. Lợi thế chính của kiến trúc serverless của BigQuery là gì?
**Mức độ:** `Mid-level`

Kiến trúc serverless của BigQuery có nghĩa là không có hạ tầng cần quản lý: không có cấp phát máy chủ, không có cấu hình cụm, không có bảo trì. Google tự động quản lý tài nguyên dựa trên nhu cầu. Điều này cho phép tập trung vào các truy vấn và phân tích thay vì quản trị hệ thống, đồng thời hưởng lợi từ khả năng mở rộng tự động.

### #312. BigQuery tính phí truy vấn ở chế độ on-demand như thế nào?
**Mức độ:** `Mid-level`

Ở chế độ on-demand, BigQuery tính phí dựa trên lượng dữ liệu được quét bởi truy vấn, không phải thời gian thực thi hay số hàng được trả về. Terabyte đầu tiên được quét mỗi tháng là miễn phí. Do đó, việc tối ưu hóa truy vấn bằng cách chỉ chọn các cột cần thiết và sử dụng phân vùng để giảm chi phí là rất quan trọng.

### #313. Dataset trong BigQuery là gì?
**Mức độ:** `Mid-level`

Một dataset trong BigQuery là một container tổ chức nhóm các bảng và view lại với nhau. Nó xác định quyền truy cập ở cấp nhóm bảng và được gắn với một vị trí địa lý cụ thể. Hệ thống phân cấp là: Dự án > Dataset > Bảng. Mỗi dataset có thể chứa nhiều bảng và view chia sẻ cùng cài đặt bảo mật và vị trí.

### #314. Phân vùng bảng trong BigQuery là gì và lợi ích chính của nó là gì?
**Mức độ:** `Mid-level`

Phân vùng chia một bảng thành các phân đoạn dựa trên một cột (thường là ngày hoặc dấu thời gian). Khi truy vấn với bộ lọc trên cột phân vùng, BigQuery chỉ quét các phân vùng liên quan thay vì toàn bộ bảng. Điều này giảm đáng kể lượng dữ liệu được quét, do đó giảm chi phí và thời gian thực thi. Một bảng 10 TB được phân vùng theo ngày sẽ chỉ quét vài GB nếu truy vấn lọc trên một ngày cụ thể.

### #315. Sự khác biệt giữa phân vùng và clustering trong BigQuery là gì?
**Mức độ:** `Mid-level`

Phân vùng chia bảng vật lý thành các phân đoạn riêng biệt dựa trên một cột (ngày, số nguyên hoặc phạm vi), cho phép loại bỏ toàn bộ các phân vùng. Clustering sắp xếp dữ liệu trong mỗi phân vùng theo tối đa 4 cột, tối ưu hóa các truy vấn lọc trên các cột này. Cả hai kỹ thuật đều bổ sung cho nhau: phân vùng theo ngày và clustering theo khu vực cho phép các truy vấn rất hiệu quả lọc trên cả hai.

### #316. Làm thế nào để truy cập các tập dữ liệu công khai của Google trong BigQuery?
**Mức độ:** `Mid-level`

Các tập dữ liệu công khai có sẵn trong dự án bigquery-public-data. Chúng có thể được truy vấn trực tiếp bằng cách tham chiếu các bảng của chúng với cú pháp project.dataset.table. Các tập dữ liệu này bao gồm dữ liệu đa dạng: thời tiết, điều tra dân số, GitHub, Stack Overflow, Wikipedia, dữ liệu tài chính, v.v. Truy cập miễn phí, chỉ dữ liệu được quét trong các truy vấn được tính phí theo mức tiêu chuẩn.

### #317. Phương pháp hay nhất nào giúp giảm đáng kể chi phí truy vấn trong BigQuery?
**Mức độ:** `Mid-level`

Chỉ chọn các cột cần thiết thay vì sử dụng SELECT * giảm đáng kể lượng dữ liệu được quét. BigQuery sử dụng định dạng lưu trữ theo cột, nên chỉ các cột được yêu cầu mới được đọc. Trên một bảng 100 cột, chọn 5 cột có thể giảm chi phí 95%. Kết hợp phương pháp này với lọc trên các cột được phân vùng tối đa hóa khoản tiết kiệm.

### #318. Materialized view trong BigQuery là gì?
**Mức độ:** `Mid-level`

Materialized view là một view có kết quả được tính toán trước và lưu trữ vật lý. Nó được tự động cập nhật khi dữ liệu nguồn thay đổi. Các truy vấn sử dụng materialized view nhanh hơn và rẻ hơn vì chúng đọc kết quả được tính toán trước thay vì tính toán lại. BigQuery cũng có thể tự động viết lại các truy vấn để sử dụng materialized view nếu phù hợp.

### #319. BigQuery ML là gì và lợi ích chính của nó là gì?
**Mức độ:** `Mid-level`

BigQuery ML cho phép tạo và chạy các mô hình machine learning trực tiếp trong BigQuery bằng SQL. Không cần xuất dữ liệu sang môi trường Python hoặc sử dụng các công cụ ML bên ngoài. Các mô hình được hỗ trợ bao gồm hồi quy tuyến tính/logistic, k-means, decision tree và thậm chí là nhập mô hình TensorFlow. Điều này dân chủ hóa ML cho các nhà phân tích SQL.

### #320. Sự khác biệt giữa giá on-demand và flat-rate trong BigQuery là gì?
**Mức độ:** `Mid-level`

Chế độ on-demand tính phí theo terabyte dữ liệu được quét, lý tưởng cho các khối lượng công việc thay đổi hoặc thấp. Chế độ flat-rate (gọi là BigQuery Editions) cung cấp các slot tính toán chuyên dụng với giá hàng tháng cố định, phù hợp cho các khối lượng công việc có thể dự đoán và chuyên sâu. Flat-rate trở nên tiết kiệm khi chi phí on-demand thường xuyên vượt quá giá của các slot được đặt trước.

### #321. Làm thế nào để sử dụng BigQuery từ Python với client chính thức?
**Mức độ:** `Mid-level`

Client chính thức google-cloud-bigquery cho phép thực thi truy vấn, tải dữ liệu và quản lý các bảng từ Python. Sau khi xác thực, các truy vấn có thể được gửi với client.query() và kết quả được truy xuất dưới dạng pandas DataFrame với to_dataframe(). Client tự động xử lý phân trang cho các kết quả lớn và hỗ trợ truy vấn được tham số hóa cho bảo mật.

### #322. Vai trò của tùy chọn WRITE_DISPOSITION khi tải dữ liệu vào BigQuery là gì?
**Mức độ:** `Mid-level`

WRITE_DISPOSITION kiểm soát hành vi khi ghi vào một bảng hiện có. WRITE_TRUNCATE thay thế tất cả dữ liệu hiện có, WRITE_APPEND thêm dữ liệu mới vào dữ liệu hiện có và WRITE_EMPTY thất bại nếu bảng đã chứa dữ liệu. Tham số này rất quan trọng để tránh trùng lặp hoặc mất dữ liệu trong quá trình tải lặp lại.

### #323. Làm thế nào để sử dụng các hàm cửa sổ (window functions) trong BigQuery để tính tổng tích lũy?
**Mức độ:** `Mid-level`

Các hàm cửa sổ cho phép tính toán trên tập hợp các hàng liên quan đến hàng hiện tại. Đối với tổng tích lũy, sử dụng SUM() OVER(ORDER BY date) áp dụng tổng tích lũy theo thứ tự ngày. PARTITION BY cho phép đặt lại tính toán theo nhóm. Các hàm này tránh các self-join tốn kém và được tối ưu hóa trong BigQuery cho các khối lượng lớn.

### #324. External table trong BigQuery là gì và khi nào nên sử dụng?
**Mức độ:** `Mid-level`

External table cho phép truy vấn dữ liệu được lưu trữ bên ngoài BigQuery (Cloud Storage, Drive, Bigtable) mà không cần nhập. Dữ liệu vẫn ở vị trí ban đầu và được đọc với mỗi truy vấn. Điều này hữu ích cho dữ liệu thường xuyên được cập nhật bởi các hệ thống bên ngoài hoặc để tránh trùng lặp. Tuy nhiên, hiệu suất thấp hơn so với bảng gốc do không có tối ưu hóa lưu trữ.

### #325. Làm thế nào để ước tính chi phí của một truy vấn BigQuery trước khi thực thi?
**Mức độ:** `Mid-level`

BigQuery cung cấp một số phương pháp để ước tính chi phí. Trong console, một chỉ báo hiển thị lượng dữ liệu sẽ được quét trước khi thực thi. Trong SQL, tùy chọn dry_run mô phỏng truy vấn mà không thực thi và trả về các byte ước tính. Thông qua API hoặc client Python, tham số dry_run=True cũng cung cấp ước tính này. Chi phí sau đó được tính bằng cách nhân các byte với mức giá mỗi terabyte.

### #326. Làm thế nào để tối ưu hóa một truy vấn kết hợp một bảng lớn (1 TB) với một bảng nhỏ (100 MB) trong BigQuery?
**Mức độ:** `Mid-level`

BigQuery tự động sử dụng broadcast join cho các bảng nhỏ: bảng nhỏ được phân phối đến tất cả các nút tính toán thay vì phân phối lại bảng lớn. Để tối đa hóa tối ưu hóa này, đặt bảng nhỏ ở phía bên phải của JOIN hoặc sử dụng gợi ý truy vấn. Phân vùng bảng lớn trên cột join cũng có thể giảm dữ liệu được quét khi kết hợp với bộ lọc.

### #327. Lợi ích của việc sử dụng các kiểu dữ liệu STRUCT và ARRAY trong BigQuery cho dữ liệu lồng nhau là gì?
**Mức độ:** `Mid-level`

Các kiểu STRUCT và ARRAY cho phép lưu trữ dữ liệu phân cấp trong một bảng duy nhất, tránh các phép join tốn kém. Ví dụ, một bảng đơn hàng có thể chứa một ARRAY các sản phẩm dưới dạng cột, loại bỏ nhu cầu về bảng dòng đơn hàng riêng biệt. BigQuery hiệu quả phi chuẩn hóa các cấu trúc này cho các truy vấn hiệu quả. Điều này giảm độ phức tạp của schema và cải thiện hiệu suất đọc.
