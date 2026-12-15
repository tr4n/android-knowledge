# 06. BigQuery - Kiến thức cơ bản

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#106** (`Junior`) — BigQuery là gì?
- **#107** (`Junior`) — Đặc điểm chính của kiến trúc BigQuery là gì?
- **#108** (`Junior`) — Dataset trong BigQuery là gì?
- **#109** (`Junior`) — Hệ thống phân cấp tổ chức các tài nguyên trong BigQuery là gì?
- **#110** (`Junior`) — Cách tham chiếu một bảng trong truy vấn BigQuery như thế nào?
- **#111** (`Junior`) — BigQuery sử dụng định dạng lưu trữ nào trong nội bộ?
- **#112** (`Junior`) — Lợi ích của storage theo cột đối với các truy vấn phân tích là gì?
- **#113** (`Junior`) — Hai mô hình giá chính của BigQuery cho các truy vấn là gì?
- **#114** (`Junior`) — Cách giảm chi phí của một truy vấn BigQuery ở chế độ on-demand như thế nào?
- **#115** (`Junior`) — Slot trong BigQuery là gì?
- **#116** (`Junior`) — Có những loại bảng nào trong BigQuery?
- **#117** (`Junior`) — Các loại dữ liệu scalar chính có sẵn trong BigQuery là gì?
- **#118** (`Junior`) — Sự khác biệt giữa DATE, DATETIME và TIMESTAMP trong BigQuery là gì?
- **#119** (`Junior`) — Cách tạo một dataset trong BigQuery thông qua console như thế nào?
- **#120** (`Junior`) — Đặc điểm cụ thể về vị trí của một dataset trong BigQuery là gì?
- **#121** (`Junior`) — Cách định nghĩa schema khi tạo bảng trong BigQuery như thế nào?
- **#122** (`Junior`) — Vai trò của tab 'Preview' trong console BigQuery là gì?
- **#123** (`Junior`) — Bộ nhớ đệm kết quả trong BigQuery hoạt động như thế nào?
- **#124** (`Junior`) — Khối lượng dữ liệu miễn phí mà BigQuery cung cấp mỗi tháng ở chế độ on-demand là bao nhiêu?
- **#125** (`Junior`) — Cách ước tính chi phí của một truy vấn trước khi chạy nó trong BigQuery như thế nào?

---

## Câu hỏi & Câu trả lời nhanh

### #106. BigQuery là gì?
**Mức độ:** `Junior`

BigQuery là data warehouse được quản lý hoàn toàn và serverless của Google Cloud Platform. Nó cho phép chạy các truy vấn SQL phân tích trên khối lượng dữ liệu rất lớn (petabyte) mà không cần quản lý bất kỳ cơ sở hạ tầng nào. Kiến trúc của nó tách biệt storage và compute, cho phép mỗi thành phần mở rộng độc lập theo nhu cầu.

### #107. Đặc điểm chính của kiến trúc BigQuery là gì?
**Mức độ:** `Junior`

BigQuery được xây dựng trên kiến trúc tách biệt storage (Colossus) và compute (Dremel). Sự tách biệt này cho phép lưu trữ khối lượng dữ liệu lớn với chi phí thấp đồng thời cấp phát động sức mạnh compute cần thiết chỉ khi các truy vấn được thực thi. Điều này tránh việc cấp phát và duy trì các cluster cố định.

### #108. Dataset trong BigQuery là gì?
**Mức độ:** `Junior`

Dataset trong BigQuery là một container logic nhóm các bảng, view và hàm. Nó đóng vai trò tương tự như schema trong cơ sở dữ liệu truyền thống. Mỗi dataset được liên kết với một dự án Google Cloud và có cài đặt vị trí địa lý và kiểm soát truy cập riêng.

### #109. Hệ thống phân cấp tổ chức các tài nguyên trong BigQuery là gì?
**Mức độ:** `Junior`

BigQuery tổ chức tài nguyên theo hệ thống phân cấp: Dự án > Dataset > Bảng. Dự án là cấp cao nhất, tương ứng với dự án Google Cloud. Mỗi dự án có thể chứa nhiều dataset, và mỗi dataset có thể chứa nhiều bảng, view và routine. Cấu trúc này cho phép quản lý quyền truy cập và thanh toán ở các cấp khác nhau.

### #110. Cách tham chiếu một bảng trong truy vấn BigQuery như thế nào?
**Mức độ:** `Junior`

Trong BigQuery, một bảng được tham chiếu bằng đường dẫn đầy đủ theo dạng dự_án.dataset.bảng, sử dụng ký pháp backtick khi cần thiết. Có thể bỏ qua dự án nếu truy vấn được thực thi trong cùng dự án. Quy ước này cho phép truy cập các bảng nằm trong các dự án khác mà người dùng có quyền truy cập.

### #111. BigQuery sử dụng định dạng lưu trữ nào trong nội bộ?
**Mức độ:** `Junior`

BigQuery sử dụng định dạng lưu trữ theo cột (columnar) gọi là Capacitor. Định dạng này được tối ưu hóa cho các truy vấn phân tích vì nó cho phép đọc chỉ các cột cần thiết cho truy vấn thay vì quét tất cả các hàng. Điều này giảm đáng kể khối lượng dữ liệu được quét và do đó chi phí và thời gian thực thi của truy vấn.

### #112. Lợi ích của storage theo cột đối với các truy vấn phân tích là gì?
**Mức độ:** `Junior`

Storage theo cột cho phép đọc chỉ các cột được chỉ định trong truy vấn SELECT, thay vì tải toàn bộ hàng. Đối với một bảng có 100 cột, truy vấn trên 3 cột sẽ chỉ quét 3% dữ liệu. Điều này giảm khối lượng dữ liệu đọc, tăng tốc thực thi và giảm chi phí trong mô hình giá on-demand của BigQuery.

### #113. Hai mô hình giá chính của BigQuery cho các truy vấn là gì?
**Mức độ:** `Junior`

BigQuery cung cấp hai mô hình giá cho các truy vấn: on-demand tính phí theo terabyte dữ liệu được quét, và capacity-based dành riêng các slot compute với mức giá cố định. Mô hình on-demand phù hợp với việc sử dụng biến đổi, trong khi mô hình capacity tiết kiệm chi phí hơn cho các khối lượng công việc có thể dự đoán và nặng.

### #114. Cách giảm chi phí của một truy vấn BigQuery ở chế độ on-demand như thế nào?
**Mức độ:** `Junior`

Trong chế độ on-demand, hóa đơn dựa trên khối lượng dữ liệu được quét. Phương pháp tốt nhất để giảm chi phí là chỉ chọn các cột cần thiết thay vì sử dụng SELECT *. Nhờ storage theo cột, chỉ các cột được đề cập trong SELECT được đọc và tính phí. Phân vùng và clustering bảng cũng giúp hạn chế việc quét.

### #115. Slot trong BigQuery là gì?
**Mức độ:** `Junior`

Slot trong BigQuery là một đơn vị dung lượng compute được sử dụng để thực thi các truy vấn SQL. Mỗi truy vấn được chia thành các giai đoạn thực thi được phân phối trên nhiều slot song song. Trong chế độ on-demand, BigQuery tự động cấp phát các slot cần thiết. Trong chế độ capacity, có thể dành riêng một số slot cố định để đảm bảo hiệu suất có thể dự đoán.

### #116. Có những loại bảng nào trong BigQuery?
**Mức độ:** `Junior`

BigQuery cung cấp ba loại bảng: bảng native (dữ liệu được lưu trữ trong BigQuery), bảng external (dữ liệu được đọc từ một nguồn bên ngoài như Cloud Storage mà không được sao chép), và view (các truy vấn được lưu thực thi mỗi khi gọi). Bảng native cung cấp hiệu suất tốt nhất vì dữ liệu được tối ưu hóa ở định dạng Capacitor.

### #117. Các loại dữ liệu scalar chính có sẵn trong BigQuery là gì?
**Mức độ:** `Junior`

BigQuery hỗ trợ các kiểu scalar phổ biến: STRING cho văn bản, INT64 cho số nguyên, FLOAT64 cho số dấu phẩy động, NUMERIC/BIGNUMERIC cho các tính toán chính xác, BOOL cho boolean, DATE/DATETIME/TIMESTAMP cho dữ liệu thời gian và BYTES cho dữ liệu nhị phân. Việc lựa chọn kiểu ảnh hưởng đến lưu trữ và độ chính xác của tính toán.

### #118. Sự khác biệt giữa DATE, DATETIME và TIMESTAMP trong BigQuery là gì?
**Mức độ:** `Junior`

DATE chỉ lưu ngày (năm-tháng-ngày) không có thông tin thời gian. DATETIME lưu ngày và giờ không có múi giờ, đại diện cho một thời điểm dân sự. TIMESTAMP lưu một thời điểm tuyệt đối ở UTC, bao gồm ngày, giờ và múi giờ. Đối với dữ liệu phân tích quốc tế, TIMESTAMP được khuyến nghị vì nó cho phép chuyển đổi sang bất kỳ múi giờ nào.

### #119. Cách tạo một dataset trong BigQuery thông qua console như thế nào?
**Mức độ:** `Junior`

Để tạo một dataset thông qua console BigQuery, nhấp vào dự án trong trình khám phá và chọn 'Tạo dataset'. Các thiết lập bắt buộc là ID dataset và vị trí địa lý. Vị trí rất quan trọng vì khi đã được đặt thì không thể thay đổi, và các bảng trong một dataset phải nằm trong cùng khu vực với dữ liệu mà chúng nối.

### #120. Đặc điểm cụ thể về vị trí của một dataset trong BigQuery là gì?
**Mức độ:** `Junior`

Vị trí của một dataset trong BigQuery được đặt tại thời điểm tạo và không thể thay đổi sau đó. Các truy vấn nối các bảng phải sử dụng dữ liệu nằm trong cùng khu vực. BigQuery cung cấp các vị trí khu vực (ví dụ: europe-west1) và đa khu vực (ví dụ: EU, US). Sự lựa chọn ảnh hưởng đến việc tuân thủ GDPR, độ trễ và chi phí chuyển dữ liệu.

### #121. Cách định nghĩa schema khi tạo bảng trong BigQuery như thế nào?
**Mức độ:** `Junior`

Một schema BigQuery có thể được định nghĩa theo ba cách: thủ công bằng cách chỉ định mỗi cột với tên, kiểu và chế độ (NULLABLE, REQUIRED, REPEATED), tự động thông qua phát hiện tự động khi tải dữ liệu, hoặc sử dụng câu lệnh DDL CREATE TABLE với định nghĩa cột. Chế độ REPEATED cho phép lưu mảng trong một cột.

### #122. Vai trò của tab 'Preview' trong console BigQuery là gì?
**Mức độ:** `Junior`

Tab Preview trong console BigQuery cho phép xem mẫu dữ liệu của một bảng mà không cần chạy truy vấn và do đó không tốn chi phí. Đây là cách nhanh chóng để kiểm tra cấu trúc và nội dung của một bảng. Ngược lại, chạy SELECT * để xem dữ liệu sẽ kích hoạt quét toàn bộ bảng và phát sinh chi phí trong chế độ on-demand.

### #123. Bộ nhớ đệm kết quả trong BigQuery hoạt động như thế nào?
**Mức độ:** `Junior`

BigQuery tự động lưu cache kết quả truy vấn trong 24 giờ. Nếu một truy vấn giống hệt được chạy lại và dữ liệu cơ bản không thay đổi, BigQuery trả về kết quả cache mà không tốn phí và gần như tức thì. Cache dành riêng cho người dùng và dự án. Các truy vấn không xác định (như CURRENT_TIMESTAMP) hoặc sử dụng bảng streaming không được hưởng lợi từ caching.

### #124. Khối lượng dữ liệu miễn phí mà BigQuery cung cấp mỗi tháng ở chế độ on-demand là bao nhiêu?
**Mức độ:** `Junior`

BigQuery cung cấp một free tier bao gồm 1 TB dữ liệu được xử lý bởi các truy vấn và 10 GB lưu trữ miễn phí mỗi tháng. Hạn ngạch này đủ cho mục đích học tập hoặc các dự án phân tích nhỏ. Vượt quá đó, hóa đơn áp dụng ở mức $6,25 USD mỗi TB được quét ở chế độ on-demand và khoảng $0,02 USD mỗi GB lưu trữ hoạt động mỗi tháng.

### #125. Cách ước tính chi phí của một truy vấn trước khi chạy nó trong BigQuery như thế nào?
**Mức độ:** `Junior`

BigQuery hiển thị một ước tính về khối lượng dữ liệu sẽ được quét ở góc trên bên phải của trình soạn thảo truy vấn trước khi thực thi. Cũng có thể sử dụng cờ --dry_run thông qua bq CLI hoặc tham số dryRun thông qua API để có ước tính này mà không chạy truy vấn. Phương pháp này giúp tránh các truy vấn đắt tiền không cố ý, đặc biệt là trên các bảng lớn.
