# 13. Google Sheets - Dashboard tự động

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#246** (`Mid-level`) — Loại biểu đồ nào phù hợp nhất để hiển thị sự thay đổi doanh thu hàng tháng trong một năm trên dashboard Google Sheets?
- **#247** (`Mid-level`) — Hàm nào cho phép chèn biểu đồ thu nhỏ trực tiếp vào ô Google Sheets?
- **#248** (`Mid-level`) — Cú pháp nào nên được sử dụng để tạo sparkline thanh ngang trong Google Sheets?
- **#249** (`Mid-level`) — Lợi ích chính của việc sử dụng dải đặt tên (named ranges) trong dashboard Google Sheets là gì?
- **#250** (`Mid-level`) — Cách tiếp cận nào cho phép tạo dải động tự động điều chỉnh khi có dữ liệu mới được thêm vào?
- **#251** (`Mid-level`) — Trong dashboard Google Sheets, làm thế nào để cho phép người dùng lọc dữ liệu hiển thị trong biểu đồ thông qua danh sách thả xuống?
- **#252** (`Mid-level`) — Thực hành tốt nhất để tổ chức cấu trúc của dashboard Google Sheets có nhiều chỉ số là gì?
- **#253** (`Mid-level`) — Loại sparkline nào nên được sử dụng để hiển thị mỗi ngày trong một khoảng thời gian là dương hay âm (thắng/thua)?
- **#254** (`Mid-level`) — Làm thế nào để tùy chỉnh màu sắc của sparkline kiểu line trong Google Sheets?
- **#255** (`Mid-level`) — Hàm Google Sheets nào hiệu quả nhất để cung cấp dữ liệu đã lọc và tổng hợp từ sheet nguồn cho dashboard?
- **#256** (`Mid-level`) — Google Apps Script là gì và nó tích hợp với Google Sheets như thế nào?
- **#257** (`Mid-level`) — Làm thế nào để truy cập giá trị của một ô cụ thể trong Apps Script?
- **#258** (`Mid-level`) — Loại trigger Apps Script nào cho phép tự động chạy một hàm mỗi sáng lúc 8 giờ?
- **#259** (`Mid-level`) — Làm thế nào để tạo menu tùy chỉnh trong Google Sheets thông qua Apps Script để truy cập các chức năng dashboard?
- **#260** (`Mid-level`) — Sự khác biệt giữa biểu đồ nhúng (embedded chart) và biểu đồ trên sheet riêng trong Google Sheets là gì?
- **#261** (`Mid-level`) — Làm thế nào để tự động gửi báo cáo PDF của dashboard mỗi tuần qua email thông qua Apps Script?
- **#262** (`Mid-level`) — Hạn chế chính của trigger đơn giản (simple triggers) như onOpen và onEdit trong Apps Script là gì?
- **#263** (`Mid-level`) — Làm thế nào để sử dụng Apps Script để tự động nhập dữ liệu từ API bên ngoài vào dashboard Google Sheets?
- **#264** (`Mid-level`) — Chiến lược nào nên được áp dụng để tối ưu hóa hiệu suất của dashboard Google Sheets chứa nhiều công thức phức tạp?
- **#265** (`Mid-level`) — Làm thế nào để bảo vệ dashboard Google Sheets để người dùng có thể tương tác với bộ lọc mà không sửa đổi công thức?

---

## Câu hỏi & Câu trả lời nhanh

### #246. Loại biểu đồ nào phù hợp nhất để hiển thị sự thay đổi doanh thu hàng tháng trong một năm trên dashboard Google Sheets?
**Mức độ:** `Mid-level`

Biểu đồ đường (line chart) là lựa chọn tối ưu để trực quan hóa sự thay đổi theo chuỗi thời gian liên tục. Nó làm nổi bật các xu hướng, đỉnh và đáy trong một khoảng thời gian nhất định. Biểu đồ thanh phù hợp hơn cho so sánh phân loại, biểu đồ tròn cho tỷ lệ của tổng thể và biểu đồ phân tán cho tương quan giữa hai biến.

### #247. Hàm nào cho phép chèn biểu đồ thu nhỏ trực tiếp vào ô Google Sheets?
**Mức độ:** `Mid-level`

Hàm SPARKLINE tạo biểu đồ thu nhỏ bên trong một ô đơn. Nó lý tưởng cho dashboard vì cung cấp khả năng trực quan hóa nhỏ gọn mà không chiếm thêm không gian. SPARKLINE hỗ trợ nhiều loại: line, bar, column và winloss.

### #248. Cú pháp nào nên được sử dụng để tạo sparkline thanh ngang trong Google Sheets?
**Mức độ:** `Mid-level`

Cú pháp chính xác là SPARKLINE(data, {"charttype","bar"}) để có thanh ngang xếp chồng. Tham số charttype chấp nhận các giá trị line (mặc định), bar, column và winloss. Loại bar hiển thị một thanh ngang theo tỷ lệ, hữu ích để hiển thị tiến độ hoặc thị phần trong dashboard.

### #249. Lợi ích chính của việc sử dụng dải đặt tên (named ranges) trong dashboard Google Sheets là gì?
**Mức độ:** `Mid-level`

Dải đặt tên thay thế các tham chiếu ô phức tạp bằng các tên rõ ràng, làm cho công thức dễ đọc hơn và dễ bảo trì dashboard. Ví dụ, sử dụng "Sales_Q1" thay vì "Sheet2!B3:B15" cải thiện khả năng hiểu. Ngoài ra, sửa đổi một dải đặt tên sẽ tự động cập nhật tất cả các công thức tham chiếu đến nó.

### #250. Cách tiếp cận nào cho phép tạo dải động tự động điều chỉnh khi có dữ liệu mới được thêm vào?
**Mức độ:** `Mid-level`

Kết hợp INDIRECT + COUNTA cho phép xây dựng các dải động. Ví dụ, INDIRECT("A1:A"&COUNTA(A:A)) tự động mở rộng khi các hàng mới được thêm vào. Điều này rất cần thiết trong dashboard để tránh phải cập nhật thủ công các dải dữ liệu của biểu đồ với mỗi lần bổ sung.

### #251. Trong dashboard Google Sheets, làm thế nào để cho phép người dùng lọc dữ liệu hiển thị trong biểu đồ thông qua danh sách thả xuống?
**Mức độ:** `Mid-level`

Phương pháp này liên quan đến việc tạo một ô có xác thực dữ liệu (danh sách thả xuống), sau đó sử dụng các công thức điều kiện (FILTER, QUERY hoặc IF) tham chiếu đến ô này để cung cấp cho biểu đồ. Khi người dùng thay đổi lựa chọn, dữ liệu đã lọc được cập nhật và biểu đồ tự động làm mới.

### #252. Thực hành tốt nhất để tổ chức cấu trúc của dashboard Google Sheets có nhiều chỉ số là gì?
**Mức độ:** `Mid-level`

Tách dữ liệu thô, các phép tính và trực quan hóa trên các sheet riêng biệt là thực hành tốt nhất cơ bản. Sheet dữ liệu thô đóng vai trò là nguồn sự thật duy nhất, sheet tính toán chứa các công thức trung gian và sheet dashboard chỉ hiển thị biểu đồ và KPI. Điều này tạo điều kiện cho việc bảo trì và ngăn ngừa lỗi thao tác.

### #253. Loại sparkline nào nên được sử dụng để hiển thị mỗi ngày trong một khoảng thời gian là dương hay âm (thắng/thua)?
**Mức độ:** `Mid-level`

Loại winloss hiển thị các thanh đồng nhất chỉ lên (giá trị dương) hoặc xuống (giá trị âm). Nó không hiển thị biên độ mà chỉ hiển thị hướng, lý tưởng để trực quan hóa nhanh các chuỗi thắng và thua. Cú pháp là SPARKLINE(data, {"charttype","winloss"}).

### #254. Làm thế nào để tùy chỉnh màu sắc của sparkline kiểu line trong Google Sheets?
**Mức độ:** `Mid-level`

Các tùy chọn màu được truyền vào đối số thứ hai của SPARKLINE dưới dạng cặp khóa-giá trị. Đối với sparkline line, các tùy chọn có sẵn bao gồm color (màu đường), linewidth (độ dày), highcolor và lowcolor (điểm cực trị), và empty (xử lý khoảng trống). Ví dụ: SPARKLINE(A1:F1, {"color","green";"linewidth",2}).

### #255. Hàm Google Sheets nào hiệu quả nhất để cung cấp dữ liệu đã lọc và tổng hợp từ sheet nguồn cho dashboard?
**Mức độ:** `Mid-level`

Hàm QUERY sử dụng cú pháp giống SQL và cho phép lọc, sắp xếp, nhóm và tổng hợp dữ liệu trong một công thức duy nhất. Nó lý tưởng cho dashboard vì tránh phải xâu chuỗi FILTER, SORT và SUMIF. Ví dụ, QUERY(data, "SELECT B, SUM(C) WHERE A='2024' GROUP BY B") trực tiếp tạo ra một bảng sẵn sàng để trực quan hóa.

### #256. Google Apps Script là gì và nó tích hợp với Google Sheets như thế nào?
**Mức độ:** `Mid-level`

Google Apps Script là môi trường phát triển dựa trên JavaScript được lưu trữ trong đám mây Google. Nó cho phép tự động hóa các tác vụ trong Google Sheets thông qua trình chỉnh sửa tích hợp (Tiện ích mở rộng > Apps Script). Nó truy cập dữ liệu bảng tính một cách tự nhiên, có thể tạo menu tùy chỉnh, trình kích hoạt tự động và tương tác với các dịch vụ Google khác.

### #257. Làm thế nào để truy cập giá trị của một ô cụ thể trong Apps Script?
**Mức độ:** `Mid-level`

Chuỗi cuộc gọi tiêu chuẩn là SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Sheet").getRange("A1").getValue(). SpreadsheetApp là điểm vào để tương tác với workbook. getRange chọn một ô hoặc dải, và getValue() trả về giá trị ô. Đối với dải, sử dụng getValues() trả về mảng 2D.

### #258. Loại trigger Apps Script nào cho phép tự động chạy một hàm mỗi sáng lúc 8 giờ?
**Mức độ:** `Mid-level`

Trình kích hoạt theo thời gian (time-driven triggers) cho phép lập lịch thực thi hàm theo các khoảng thời gian đều đặn hoặc thời gian cụ thể. Chúng được cấu hình thông qua ScriptApp.newTrigger("myFunction").timeBased().atHour(8).everyDays(1).create(). Điều này rất cần thiết để tự động hóa việc cập nhật dashboard mỗi sáng mà không cần can thiệp thủ công.

### #259. Làm thế nào để tạo menu tùy chỉnh trong Google Sheets thông qua Apps Script để truy cập các chức năng dashboard?
**Mức độ:** `Mid-level`

Hàm onOpen là một trigger đơn giản chạy tự động khi tệp mở. Sử dụng SpreadsheetApp.getUi().createMenu("Dashboard").addItem("Refresh", "refresh").addToUi() thêm menu tùy chỉnh vào thanh menu. Mỗi mục được liên kết với một hàm script, cung cấp giao diện người dùng trực quan.

### #260. Sự khác biệt giữa biểu đồ nhúng (embedded chart) và biểu đồ trên sheet riêng trong Google Sheets là gì?
**Mức độ:** `Mid-level`

Biểu đồ nhúng phủ lên các ô trên sheet đang hoạt động và có thể cùng tồn tại với các phần tử khác. Biểu đồ trên sheet riêng chiếm toàn bộ một sheet chuyên dụng và cung cấp nhiều không gian trực quan hóa hơn. Đối với dashboard, biểu đồ nhúng được ưu tiên vì cho phép hiển thị nhiều chỉ số cạnh nhau trên cùng một sheet.

### #261. Làm thế nào để tự động gửi báo cáo PDF của dashboard mỗi tuần qua email thông qua Apps Script?
**Mức độ:** `Mid-level`

Apps Script cho phép chuyển đổi bảng tính sang PDF với getAs('application/pdf'), sau đó gửi email đó bằng MailApp.sendEmail() dưới dạng tệp đính kèm. Kết hợp với trigger theo thời gian hàng tuần, điều này hoàn toàn tự động hóa việc gửi báo cáo. Phương thức getAs() của đối tượng Blob tự nhiên chuyển đổi nội dung sang định dạng mong muốn.

### #262. Hạn chế chính của trigger đơn giản (simple triggers) như onOpen và onEdit trong Apps Script là gì?
**Mức độ:** `Mid-level`

Các trigger đơn giản chạy trong ngữ cảnh bảo mật bị hạn chế. Chúng không thể truy cập các dịch vụ yêu cầu ủy quyền (như MailApp, UrlFetchApp hoặc API bên ngoài). Để vượt qua hạn chế này, phải sử dụng các trigger có thể cài đặt (installable triggers) được tạo qua ScriptApp.newTrigger(), được hưởng lợi từ ủy quyền của người dùng.

### #263. Làm thế nào để sử dụng Apps Script để tự động nhập dữ liệu từ API bên ngoài vào dashboard Google Sheets?
**Mức độ:** `Mid-level`

UrlFetchApp.fetch() gửi yêu cầu HTTP từ Apps Script. Phản hồi được phân tích cú pháp với JSON.parse(response.getContentText()), sau đó dữ liệu được ghi vào sheet bằng setValues(). Kết hợp với trigger theo thời gian, điều này cho phép tự động làm mới dữ liệu dashboard từ bất kỳ REST API nào.

### #264. Chiến lược nào nên được áp dụng để tối ưu hóa hiệu suất của dashboard Google Sheets chứa nhiều công thức phức tạp?
**Mức độ:** `Mid-level`

Thay thế các công thức biến đổi (NOW, TODAY, RAND) bằng các giá trị tĩnh được cập nhật bởi script, hạn chế các lệnh gọi IMPORTRANGE và ưu tiên QUERY trên các dải xác định thay vì toàn bộ cột giảm đáng kể thời gian tính toán. Các công thức sử dụng toàn bộ cột (A:A) buộc Google Sheets phải quét hàng nghìn ô trống một cách không cần thiết.

### #265. Làm thế nào để bảo vệ dashboard Google Sheets để người dùng có thể tương tác với bộ lọc mà không sửa đổi công thức?
**Mức độ:** `Mid-level`

Bảo vệ sheet và dải cho phép khóa các ô chứa công thức trong khi giữ các ô tương tác (danh sách thả xuống, ô nhập) có thể chỉnh sửa. Điều này được cấu hình qua Dữ liệu > Sheet và dải được bảo vệ, chỉ định ngoại lệ cho các ô tương tác. Điều này đảm bảo tính toàn vẹn của dashboard trong khi cho phép sử dụng bộ lọc.
