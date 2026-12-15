# 25. Power BI - Kiến Thức Cơ Bản

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#486** (`Mid-level`) — Sự khác biệt chính giữa Power BI Desktop và Power BI Service là gì?
- **#487** (`Mid-level`) — Vai trò chính của Power Query trong Power BI là gì?
- **#488** (`Mid-level`) — Ngôn ngữ nào được Power Query sử dụng ở hậu trường để chuyển đổi dữ liệu?
- **#489** (`Mid-level`) — Chức năng của slicer trong báo cáo Power BI là gì?
- **#490** (`Mid-level`) — Loại quan hệ nào được khuyến nghị giữa bảng fact và bảng dimension trong Power BI?
- **#491** (`Mid-level`) — Nguồn dữ liệu nào KHÔNG được Power BI Desktop hỗ trợ trực tiếp để nhập?
- **#492** (`Mid-level`) — Mục đích của 'Applied Steps' (Các bước đã áp dụng) trong Power Query là gì?
- **#493** (`Mid-level`) — Sự khác biệt giữa bộ lọc báo cáo và bộ lọc trang trong Power BI là gì?
- **#494** (`Mid-level`) — Làm thế nào để xác định mối quan hệ giữa hai bảng trong mô hình dữ liệu Power BI?
- **#495** (`Mid-level`) — Ưu điểm chính của việc sử dụng DirectQuery thay vì nhập dữ liệu trong Power BI là gì?
- **#496** (`Mid-level`) — Phép biến đổi Power Query nào nên được sử dụng để kết hợp các hàng từ nhiều bảng có cùng cấu trúc?
- **#497** (`Mid-level`) — Loại trực quan hóa nào phù hợp nhất để hiển thị sự phát triển của một giá trị theo thời gian?
- **#498** (`Mid-level`) — Chức năng của cardinality (lực lượng) trong mối quan hệ Power BI là gì?
- **#499** (`Mid-level`) — Làm thế nào để đổi tên cột trong Power Query?
- **#500** (`Mid-level`) — Chức năng của nút 'Refresh' (Làm mới) trong Power BI Desktop là gì?
- **#501** (`Mid-level`) — Làm thế nào để tạo phân cấp trong Power BI để cho phép drill-down?
- **#502** (`Mid-level`) — Sự khác biệt giữa 'Close & Apply' và 'Apply' trong Power Query Editor là gì?
- **#503** (`Mid-level`) — Vai trò của hướng lọc chéo (cross-filter direction) trong mối quan hệ Power BI là gì?
- **#504** (`Mid-level`) — Chế độ xem Power BI Desktop nào cho phép xem các bảng và mối quan hệ của chúng dưới dạng sơ đồ?
- **#505** (`Mid-level`) — Làm thế nào để cấu hình slicer cho phép chọn nhiều giá trị cùng lúc?

---

## Câu hỏi & Câu trả lời nhanh

### #486. Sự khác biệt chính giữa Power BI Desktop và Power BI Service là gì?
**Mức độ:** `Mid-level`

Power BI Desktop là một ứng dụng Windows miễn phí để tạo báo cáo và mô hình dữ liệu cục bộ. Power BI Service là nền tảng đám mây để xuất bản, chia sẻ và cộng tác trên các báo cáo. Quy trình làm việc điển hình bao gồm phát triển trong Desktop sau đó xuất bản lên Service để phân phối.

### #487. Vai trò chính của Power Query trong Power BI là gì?
**Mức độ:** `Mid-level`

Power Query là trình chỉnh sửa chuyển đổi dữ liệu được tích hợp sẵn trong Power BI. Nó cho phép nhập dữ liệu từ nhiều nguồn khác nhau, làm sạch, chuyển đổi và chuẩn bị dữ liệu trước khi tải vào mô hình dữ liệu. Tất cả các bước chuyển đổi đều được ghi lại và có thể được tự động áp dụng lại trong quá trình làm mới.

### #488. Ngôn ngữ nào được Power Query sử dụng ở hậu trường để chuyển đổi dữ liệu?
**Mức độ:** `Mid-level`

Power Query sử dụng ngôn ngữ M (còn được gọi là Power Query Formula Language) để xác định các phép biến đổi. Mỗi hành động trong giao diện đồ họa tạo ra mã M. Có thể sửa đổi mã này theo cách thủ công thông qua Trình chỉnh sửa nâng cao cho các phép biến đổi phức tạp hoặc tùy chỉnh hơn.

### #489. Chức năng của slicer trong báo cáo Power BI là gì?
**Mức độ:** `Mid-level`

Slicer là một phần tử trực quan lọc tương tác cho phép người dùng lọc dữ liệu được hiển thị trong các trực quan hóa khác trên cùng một trang hoặc báo cáo. Các slicer cung cấp trải nghiệm lọc trực quan với các tùy chọn như danh sách, ngày tháng hoặc phạm vi giá trị.

### #490. Loại quan hệ nào được khuyến nghị giữa bảng fact và bảng dimension trong Power BI?
**Mức độ:** `Mid-level`

Mối quan hệ Many-to-One được khuyến nghị, trong đó bảng fact (phía nhiều) chứa nhiều hàng tham chiếu đến một hàng duy nhất trong bảng dimension (phía một). Cấu hình này tối ưu hóa hiệu suất và tuân theo các thực tiễn tốt nhất của star schema.

### #491. Nguồn dữ liệu nào KHÔNG được Power BI Desktop hỗ trợ trực tiếp để nhập?
**Mức độ:** `Mid-level`

Power BI hỗ trợ nhiều nguồn một cách tự nhiên: Excel, CSV, cơ sở dữ liệu SQL, dịch vụ đám mây (Azure, Salesforce, Google Analytics), tệp JSON và XML. Tệp âm thanh không chứa dữ liệu dạng bảng có thể sử dụng được và do đó không phải là nguồn dữ liệu được hỗ trợ trong Power BI.

### #492. Mục đích của 'Applied Steps' (Các bước đã áp dụng) trong Power Query là gì?
**Mức độ:** `Mid-level`

Applied Steps hiển thị danh sách có thứ tự của tất cả các phép biến đổi được áp dụng cho dữ liệu. Mỗi bước có thể được chọn để xem trạng thái dữ liệu tại thời điểm đó, được sửa đổi, xóa hoặc sắp xếp lại. Khả năng truy xuất này giúp tài liệu hóa và duy trì các phép biến đổi dữ liệu.

### #493. Sự khác biệt giữa bộ lọc báo cáo và bộ lọc trang trong Power BI là gì?
**Mức độ:** `Mid-level`

Bộ lọc báo cáo áp dụng cho tất cả các trang và trực quan hóa trong toàn bộ báo cáo, trong khi bộ lọc trang chỉ ảnh hưởng đến các trực quan hóa trên trang cụ thể nơi nó được xác định. Cũng có các bộ lọc cấp độ trực quan chỉ ảnh hưởng đến một trực quan duy nhất.

### #494. Làm thế nào để xác định mối quan hệ giữa hai bảng trong mô hình dữ liệu Power BI?
**Mức độ:** `Mid-level`

Các mối quan hệ được tạo trong chế độ xem Model bằng cách kéo một trường từ một bảng sang trường tương ứng trong bảng khác, hoặc thông qua menu Quản lý mối quan hệ. Power BI cũng có thể tự động phát hiện các mối quan hệ dựa trên tên cột tương tự trong quá trình nhập.

### #495. Ưu điểm chính của việc sử dụng DirectQuery thay vì nhập dữ liệu trong Power BI là gì?
**Mức độ:** `Mid-level`

DirectQuery truy vấn nguồn dữ liệu theo thời gian thực với mỗi tương tác, đảm bảo dữ liệu luôn được cập nhật. Nhập tải dữ liệu cục bộ, yêu cầu làm mới theo lịch. DirectQuery phù hợp với khối lượng dữ liệu lớn hoặc khi tính mới mẻ là quan trọng, nhưng có thể chậm hơn.

### #496. Phép biến đổi Power Query nào nên được sử dụng để kết hợp các hàng từ nhiều bảng có cùng cấu trúc?
**Mức độ:** `Mid-level`

Append Queries xếp các hàng theo chiều dọc từ các bảng có cùng cột. Đây là tương đương với UNION trong SQL. Mặt khác, Merge Queries kết hợp các bảng theo chiều ngang dựa trên khóa chung, tương tự như SQL JOIN.

### #497. Loại trực quan hóa nào phù hợp nhất để hiển thị sự phát triển của một giá trị theo thời gian?
**Mức độ:** `Mid-level`

Biểu đồ đường (line chart) là lý tưởng để trực quan hóa xu hướng thời gian vì nó kết nối các điểm dữ liệu liên tục, giúp dễ dàng xác định các mẫu, xu hướng và biến thể theo thời gian. Biểu đồ thanh phù hợp hơn cho các so sánh phân loại.

### #498. Chức năng của cardinality (lực lượng) trong mối quan hệ Power BI là gì?
**Mức độ:** `Mid-level`

Cardinality xác định loại tương ứng giữa các bảng: một-đến-một, một-đến-nhiều, nhiều-đến-một hoặc nhiều-đến-nhiều. Nó tác động trực tiếp đến cách Power BI truyền bá các bộ lọc giữa các bảng và tính toán các tổng hợp trong các trực quan hóa.

### #499. Làm thế nào để đổi tên cột trong Power Query?
**Mức độ:** `Mid-level`

Để đổi tên cột trong Power Query, hãy nhấp đúp vào tiêu đề cột và nhập tên mới. Cũng có thể nhấp chuột phải vào tiêu đề và chọn Đổi tên. Phép biến đổi này tạo một bước mới trong Applied Steps.

### #500. Chức năng của nút 'Refresh' (Làm mới) trong Power BI Desktop là gì?
**Mức độ:** `Mid-level`

Nút Refresh tải lại dữ liệu từ các nguồn ban đầu bằng cách thực hiện lại tất cả các bước biến đổi Power Query. Điều này cho phép cập nhật báo cáo với dữ liệu mới nhất mà không cần phải cấu hình lại các kết nối hoặc biến đổi.

### #501. Làm thế nào để tạo phân cấp trong Power BI để cho phép drill-down?
**Mức độ:** `Mid-level`

Để tạo phân cấp, kéo một trường lên trường khác trong ngăn Fields, hoặc nhấp chuột phải vào một trường và chọn Tạo phân cấp. Phân cấp cho phép drill-down/drill-up trong các trực quan hóa, ví dụ từ năm đến quý rồi đến tháng.

### #502. Sự khác biệt giữa 'Close & Apply' và 'Apply' trong Power Query Editor là gì?
**Mức độ:** `Mid-level`

Close & Apply tải dữ liệu đã biến đổi vào mô hình Power BI và đóng Power Query Editor. Apply tải dữ liệu nhưng giữ trình chỉnh sửa mở để tiếp tục sửa đổi các biến đổi. Cả hai tùy chọn đều kích hoạt việc tải dữ liệu.

### #503. Vai trò của hướng lọc chéo (cross-filter direction) trong mối quan hệ Power BI là gì?
**Mức độ:** `Mid-level`

Hướng lọc chéo xác định cách các bộ lọc lan truyền giữa các bảng liên quan. Theo mặc định, các bộ lọc đi từ phía một sang phía nhiều (Single). Chế độ hai chiều (Both) cho phép các bộ lọc chảy theo cả hai hướng, hữu ích cho một số kịch bản nhất định nhưng có thể ảnh hưởng đến hiệu suất.

### #504. Chế độ xem Power BI Desktop nào cho phép xem các bảng và mối quan hệ của chúng dưới dạng sơ đồ?
**Mức độ:** `Mid-level`

Chế độ xem Model hiển thị tất cả các bảng trong mô hình dữ liệu với các mối quan hệ của chúng dưới dạng sơ đồ tương tác. Nó cho phép tạo, sửa đổi hoặc xóa các mối quan hệ, xem cardinality và hướng lọc, và tổ chức mô hình một cách trực quan.

### #505. Làm thế nào để cấu hình slicer cho phép chọn nhiều giá trị cùng lúc?
**Mức độ:** `Mid-level`

Theo mặc định, các slicer đã cho phép chọn nhiều giá trị bằng cách nhấp vào nhiều giá trị. Đối với chọn đơn, bật tùy chọn Chọn đơn trong cài đặt slicer. Tùy chọn Ctrl-nhấp hoặc Chọn tất cả tạo điều kiện thuận lợi cho việc chọn nhiều giá trị tùy thuộc vào loại slicer.
