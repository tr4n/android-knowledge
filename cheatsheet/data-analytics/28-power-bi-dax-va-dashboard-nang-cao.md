# 28. Power BI - DAX và Dashboard Nâng Cao

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#546** (`Senior`) — Sự khác biệt cơ bản giữa measure và calculated column trong DAX là gì?
- **#547** (`Senior`) — Vai trò chính của hàm CALCULATE trong DAX là gì?
- **#548** (`Senior`) — Hàm DAX nào nên được sử dụng để loại bỏ tất cả các filter khỏi một bảng hoặc cột trong một measure?
- **#549** (`Senior`) — Cách tính phần trăm đóng góp của một danh mục so với tổng cộng trong DAX?
- **#550** (`Senior`) — Sự khác biệt giữa ALL và ALLEXCEPT trong DAX là gì?
- **#551** (`Senior`) — Hàm DAX nào nên được sử dụng để tính doanh số tích lũy từ đầu năm (Year-to-Date)?
- **#552** (`Senior`) — Cách so sánh doanh số tháng hiện tại với cùng tháng năm trước trong DAX?
- **#553** (`Senior`) — Vai trò của FILTER trong DAX là gì và nó khác với filter trong CALCULATE như thế nào?
- **#554** (`Senior`) — Row context trong DAX là gì và khi nào nó được tạo?
- **#555** (`Senior`) — Cách tạo một measure trung bình động 3 tháng trong DAX?
- **#556** (`Senior`) — Drill-down trong Power BI là gì và làm thế nào để cấu hình nó cho hệ thống phân cấp date?
- **#557** (`Senior`) — Bookmarks được dùng để làm gì trong Power BI và trường hợp sử dụng chính của chúng là gì?
- **#558** (`Senior`) — Cách triển khai Row-Level Security (RLS) trong Power BI để hạn chế truy cập dữ liệu theo người dùng?
- **#559** (`Senior`) — Sự khác biệt giữa SUMX và SUM trong DAX là gì?
- **#560** (`Senior`) — Cách xuất bản báo cáo Power BI Desktop lên Power BI Service và các tùy chọn chia sẻ là gì?
- **#561** (`Senior`) — Hàm DAX nào nên được sử dụng để tính xếp hạng (rank) các sản phẩm theo doanh số trong ngữ cảnh hiện tại?
- **#562** (`Senior`) — Cách sử dụng SWITCH để tạo một measure động thay đổi dựa trên lựa chọn của người dùng?
- **#563** (`Senior`) — Sự khác biệt giữa DATEADD và PARALLELPERIOD trong DAX Time Intelligence là gì?
- **#564** (`Senior`) — Cách tạo một bảng date hoàn chỉnh đáp ứng yêu cầu của Time Intelligence trong DAX?
- **#565** (`Senior`) — Đâu là thực tiễn tốt nhất để tối ưu hóa hiệu suất của các measures DAX phức tạp?

---

## Câu hỏi & Câu trả lời nhanh

### #546. Sự khác biệt cơ bản giữa measure và calculated column trong DAX là gì?
**Mức độ:** `Senior`

Measure được tính toán động với mỗi tương tác người dùng (filter, slicer) trong ngữ cảnh hiển thị hiện tại, trong khi calculated column được đánh giá một lần khi tải dữ liệu và lưu trong bộ nhớ của bảng. Measures tối ưu cho việc tổng hợp và KPI thay đổi theo ngữ cảnh, calculated columns dành cho các thuộc tính cố định cần sắp xếp hoặc nhóm.

### #547. Vai trò chính của hàm CALCULATE trong DAX là gì?
**Mức độ:** `Senior`

CALCULATE là hàm DAX mạnh mẽ nhất vì nó cho phép sửa đổi ngữ cảnh filter mà biểu thức được đánh giá. Nó nhận một biểu thức làm đối số đầu tiên, theo sau là một hoặc nhiều filter thay thế hoặc sửa đổi ngữ cảnh hiện tại. Điều này cho phép tạo measures bỏ qua các filter nhất định hoặc thêm các filter mới, bất kể slicer được áp dụng bởi người dùng.

### #548. Hàm DAX nào nên được sử dụng để loại bỏ tất cả các filter khỏi một bảng hoặc cột trong một measure?
**Mức độ:** `Senior`

Hàm ALL loại bỏ tất cả các filter được áp dụng cho bảng hoặc cột được chỉ định, cho phép lấy tổng cộng bất kể slicer đang hoạt động. Nó thường được sử dụng với CALCULATE để tính phần trăm của tổng hoặc so sánh với toàn bộ tập dữ liệu. ALLEXCEPT là biến thể loại bỏ tất cả các filter ngoại trừ những filter từ các cột cụ thể.

### #549. Cách tính phần trăm đóng góp của một danh mục so với tổng cộng trong DAX?
**Mức độ:** `Senior`

Để tính phần trăm của tổng, chia giá trị trong ngữ cảnh hiện tại cho tổng không lọc. Công thức điển hình là DIVIDE(SUM(cột), CALCULATE(SUM(cột), ALL(bảng))). CALCULATE với ALL loại bỏ các filter ngữ cảnh để lấy tổng cộng. DIVIDE tự động xử lý chia cho không bằng cách trả về BLANK hoặc giá trị thay thế.

### #550. Sự khác biệt giữa ALL và ALLEXCEPT trong DAX là gì?
**Mức độ:** `Senior`

ALL loại bỏ tất cả các filter khỏi một bảng hoặc các cột được chỉ định, trong khi ALLEXCEPT loại bỏ tất cả các filter khỏi một bảng NGOẠI TRỪ những filter từ các cột được liệt kê làm tham số. ALLEXCEPT hữu ích để tính tổng phụ theo danh mục trong khi bỏ qua các filter khác. Ví dụ, ALLEXCEPT(Sales, Sales[Region]) loại bỏ tất cả các filter ngoại trừ filter trên Region.

### #551. Hàm DAX nào nên được sử dụng để tính doanh số tích lũy từ đầu năm (Year-to-Date)?
**Mức độ:** `Senior`

TOTALYTD là một hàm Time Intelligence tự động tính tổng tích lũy từ đầu năm đến ngày trong ngữ cảnh hiện tại. Nó yêu cầu một bảng date được đánh dấu là date table trong mô hình. Cú pháp là TOTALYTD(biểu thức, cột_ngày). Các hàm tương tự tồn tại cho quý (TOTALQTD) và tháng (TOTALMTD).

### #552. Cách so sánh doanh số tháng hiện tại với cùng tháng năm trước trong DAX?
**Mức độ:** `Senior`

SAMEPERIODLASTYEAR trả về bảng date tương ứng với cùng kỳ năm trước. Kết hợp với CALCULATE, nó cho phép so sánh năm trên năm (YoY). Công thức điển hình là CALCULATE(SUM(Sales), SAMEPERIODLASTYEAR(Dates[Date])). Hàm này là một phần của các hàm Time Intelligence yêu cầu một bảng date hợp lệ.

### #553. Vai trò của FILTER trong DAX là gì và nó khác với filter trong CALCULATE như thế nào?
**Mức độ:** `Senior`

FILTER trả về một bảng được lọc theo điều kiện boolean, cho phép các filter phức tạp mà không thể thực hiện với các filter đơn giản của CALCULATE. Filter của CALCULATE là biểu thức cột đơn giản (Cột = Giá trị), trong khi FILTER cho phép các điều kiện đa cột hoặc so sánh với các measures khác. FILTER linh hoạt hơn nhưng kém hiệu suất hơn vì nó lặp qua từng hàng của bảng.

### #554. Row context trong DAX là gì và khi nào nó được tạo?
**Mức độ:** `Senior`

Row context được tạo tự động trong calculated columns (một hàng = một ngữ cảnh) và rõ ràng bởi các hàm iterator như SUMX, AVERAGEX, FILTER. Nó cho phép truy cập các giá trị riêng lẻ từ mỗi hàng. Row context không tồn tại trong measures trừ khi một hàm iterator được sử dụng. RELATED cho phép điều hướng đến các bảng liên quan từ row context.

### #555. Cách tạo một measure trung bình động 3 tháng trong DAX?
**Mức độ:** `Senior`

Đối với trung bình động 3 tháng, sử dụng AVERAGEX kết hợp với DATESINPERIOD để xác định cửa sổ thời gian. Công thức điển hình là AVERAGEX(DATESINPERIOD(Dates[Date], MAX(Dates[Date]), -3, MONTH), [Measure]). DATESINPERIOD tạo bảng date bao phủ 3 tháng trước, và AVERAGEX lặp qua khoảng thời gian này để tính trung bình. Phương pháp này cho phép cửa sổ trượt linh hoạt.

### #556. Drill-down trong Power BI là gì và làm thế nào để cấu hình nó cho hệ thống phân cấp date?
**Mức độ:** `Senior`

Drill-down cho phép điều hướng qua hệ thống phân cấp dữ liệu, từ cấp tổng hợp (năm) đến chi tiết (quý, tháng, ngày). Đối với các ngày, Power BI tự động tạo hệ thống phân cấp Năm > Quý > Tháng > Ngày. Chỉ cần đặt cột date vào trục của một visual và sử dụng các biểu tượng điều hướng (mũi tên xuống để drill down, mũi tên đôi để xem tất cả các cấp). Các hệ thống phân cấp tùy chỉnh được tạo bằng cách kéo các cột vào ngăn Fields.

### #557. Bookmarks được dùng để làm gì trong Power BI và trường hợp sử dụng chính của chúng là gì?
**Mức độ:** `Senior`

Bookmarks ghi lại trạng thái hiện tại của báo cáo: filters, slicers, hiển thị visuals, trang đang hoạt động và lựa chọn. Chúng cho phép tạo trải nghiệm tương tác như các nút điều hướng, bài thuyết trình có hướng dẫn, hoặc các chế độ xem tùy chỉnh (Sales view vs Marketing view). Kết hợp với các nút và hành động, chúng biến báo cáo tĩnh thành ứng dụng tương tác. Bookmarks có thể ẩn/hiện visuals để mô phỏng các tab.

### #558. Cách triển khai Row-Level Security (RLS) trong Power BI để hạn chế truy cập dữ liệu theo người dùng?
**Mức độ:** `Senior`

RLS được cấu hình theo hai bước: tạo các vai trò với quy tắc filter DAX trong Power BI Desktop (tab Modeling > Manage roles), sau đó gán người dùng cho các vai trò trong Power BI Service. Quy tắc sử dụng các biểu thức DAX như [Region] = "France" hoặc USERNAME() = [Email]. USERPRINCIPALNAME() cho phép lọc động dựa trên người dùng đã kết nối. Kiểm tra các vai trò với "View as role" là cần thiết.

### #559. Sự khác biệt giữa SUMX và SUM trong DAX là gì?
**Mức độ:** `Senior`

SUM là một hàm tổng hợp đơn giản cộng các giá trị từ một cột hiện có. SUMX là một hàm iterator đánh giá một biểu thức theo từng hàng trước khi tổng hợp kết quả. SUMX cho phép các phép tính phức tạp như SUMX(Sales, [Quantity] * [Price]) để nhân trước khi tổng hợp, điều này không thể thực hiện với SUM. Các hàm X (SUMX, AVERAGEX, COUNTX) tạo row context và linh hoạt hơn nhưng có thể kém hiệu suất hơn.

### #560. Cách xuất bản báo cáo Power BI Desktop lên Power BI Service và các tùy chọn chia sẻ là gì?
**Mức độ:** `Senior`

Xuất bản được thực hiện qua nút "Publish" trong Power BI Desktop đến một workspace. Các tùy chọn chia sẻ bao gồm: chia sẻ trực tiếp với người dùng (chỉ đọc), tạo một ứng dụng nhóm nhiều báo cáo, xuất bản lên web (công khai), hoặc nhúng vào Teams/SharePoint. Workspaces cho phép cộng tác giữa những người tạo nội dung. Cần có giấy phép Pro hoặc Premium để chia sẻ với người dùng bên ngoài workspace.

### #561. Hàm DAX nào nên được sử dụng để tính xếp hạng (rank) các sản phẩm theo doanh số trong ngữ cảnh hiện tại?
**Mức độ:** `Senior`

RANKX xếp hạng các hàng của một bảng theo một biểu thức, trong ngữ cảnh hiện tại. Cú pháp là RANKX(ALL(Products), [Sales]). ALL được sử dụng để đánh giá xếp hạng trên tất cả các sản phẩm, không chỉ những sản phẩm trong ngữ cảnh hiện tại. Tham số thứ ba tùy chọn chỉ định thứ tự (DESC hoặc ASC) và thứ tư xử lý hòa (Dense hoặc Skip). RANKX tạo row context cho mỗi lần lặp.

### #562. Cách sử dụng SWITCH để tạo một measure động thay đổi dựa trên lựa chọn của người dùng?
**Mức độ:** `Senior`

SWITCH trả về các giá trị khác nhau dựa trên một biểu thức, tương tự như switch/case trong lập trình. Đối với một measure động, kết hợp SWITCH với SELECTEDVALUE trên bảng tham số. Ví dụ: SWITCH(SELECTEDVALUE(Parameters[Choice]), "Sales", [Total Sales], "Margin", [Margin], [Total Sales]). SELECTEDVALUE trả về giá trị được chọn trong một slicer. Kỹ thuật này cho phép thay đổi KPI hiển thị mà không cần sao chép visuals.

### #563. Sự khác biệt giữa DATEADD và PARALLELPERIOD trong DAX Time Intelligence là gì?
**Mức độ:** `Senior`

DATEADD dịch chuyển mỗi ngày trong ngữ cảnh bằng một khoảng được chỉ định (ngày, tháng, năm), giữ nguyên độ chi tiết. PARALLELPERIOD trả về một kỳ song song hoàn chỉnh (toàn bộ tháng trước, toàn bộ năm trước). Ví dụ: nếu ngữ cảnh là "15 tháng 1", DATEADD(-1, MONTH) trả về "15 tháng 12", trong khi PARALLELPERIOD(-1, MONTH) trả về toàn bộ tháng 12. Sử dụng DATEADD cho so sánh điểm-điểm, PARALLELPERIOD cho các kỳ hoàn chỉnh.

### #564. Cách tạo một bảng date hoàn chỉnh đáp ứng yêu cầu của Time Intelligence trong DAX?
**Mức độ:** `Senior`

Sử dụng CALENDAR hoặc CALENDARAUTO để tạo một bảng date liên tục không có khoảng trống. CALENDAR(DATE(2020,1,1), DATE(2025,12,31)) tạo một phạm vi tùy chỉnh. Sau đó, thêm calculated columns cho Năm, Tháng, Quý, Ngày trong tuần. Điều quan trọng là đánh dấu bảng là "Date table" trong các thuộc tính của mô hình và tạo mối quan hệ với bảng fact. CALENDARAUTO tự động phát hiện phạm vi date từ dữ liệu.

### #565. Đâu là thực tiễn tốt nhất để tối ưu hóa hiệu suất của các measures DAX phức tạp?
**Mức độ:** `Senior`

Các thực tiễn tốt nhất bao gồm: sử dụng các biến (VAR) để lưu trữ kết quả trung gian và tránh các tính toán lặp lại, ưu tiên các filter đơn giản trong CALCULATE hơn FILTER, tránh calculated columns khi một measure là đủ, sử dụng DISTINCTCOUNT thay vì COUNTROWS(DISTINCT()), và giới hạn việc sử dụng SUMX trên các bảng lớn. Performance Analyzer trong Power BI Desktop giúp xác định các measures chậm và các truy vấn DAX được tạo.
