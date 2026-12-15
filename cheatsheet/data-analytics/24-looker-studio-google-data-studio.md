# 24. Looker Studio (Google Data Studio)

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#466** (`Mid-level`) — Looker Studio (trước đây là Google Data Studio) là gì?
- **#467** (`Mid-level`) — Sự khác biệt giữa nguồn dữ liệu và connector trong Looker Studio là gì?
- **#468** (`Mid-level`) — Looker Studio cung cấp những loại connector gốc nào?
- **#469** (`Mid-level`) — Cách tạo trường tính toán trong Looker Studio?
- **#470** (`Mid-level`) — Cú pháp đúng để tạo trường tính toán phân loại doanh số là 'Small', 'Medium' hoặc 'Large' dựa trên số lượng là gì?
- **#471** (`Mid-level`) — Sự khác biệt giữa bộ lọc cấp báo cáo và bộ lọc cấp biểu đồ là gì?
- **#472** (`Mid-level`) — Tham số trong Looker Studio là gì và được sử dụng để làm gì?
- **#473** (`Mid-level`) — Làm thế nào để cho phép người dùng thay đổi giá trị mục tiêu một cách động trong báo cáo?
- **#474** (`Mid-level`) — Data blending trong Looker Studio là gì?
- **#475** (`Mid-level`) — Hạn chế chính của data blending trong Looker Studio là gì?
- **#476** (`Mid-level`) — Có thể tạo các loại biểu đồ tương tác nào trong Looker Studio?
- **#477** (`Mid-level`) — Cross-filtering hoạt động như thế nào trong Looker Studio?
- **#478** (`Mid-level`) — Các loại điều khiển tương tác khác nhau có sẵn trong Looker Studio là gì?
- **#479** (`Mid-level`) — Các tùy chọn chia sẻ nào có sẵn cho báo cáo Looker Studio?
- **#480** (`Mid-level`) — Làm thế nào để nhúng báo cáo Looker Studio vào trang web hoặc ứng dụng?
- **#481** (`Mid-level`) — Làm thế nào để tạo báo cáo Looker Studio với nhiều trang?
- **#482** (`Mid-level`) — Làm thế nào để tối ưu hóa hiệu suất của báo cáo Looker Studio với khối lượng dữ liệu lớn?
- **#483** (`Mid-level`) — Trích xuất dữ liệu (data extract) trong Looker Studio là gì và khi nào sử dụng?
- **#484** (`Mid-level`) — Làm thế nào để thêm so sánh thời gian (năm trước, tháng trước) trong Looker Studio?
- **#485** (`Mid-level`) — Các phương pháp hay nhất để thiết kế dashboard hiệu quả trong Looker Studio là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #466. Looker Studio (trước đây là Google Data Studio) là gì?
**Mức độ:** `Mid-level`

Looker Studio là công cụ trực quan hóa dữ liệu miễn phí của Google cho phép tạo báo cáo và dashboard tương tác. Nó kết nối với nhiều nguồn dữ liệu (Google Analytics, BigQuery, Google Sheets, v.v.) và cho phép chia sẻ báo cáo dễ dàng với các nhóm.

### #467. Sự khác biệt giữa nguồn dữ liệu và connector trong Looker Studio là gì?
**Mức độ:** `Mid-level`

Connector là liên kết kỹ thuật đến một loại hệ thống bên ngoài (BigQuery, Google Sheets, MySQL). Nguồn dữ liệu là một thể hiện đã cấu hình của connector đó với các tham số cụ thể (bảng nào, trường nào). Nhiều nguồn dữ liệu có thể sử dụng cùng một connector.

### #468. Looker Studio cung cấp những loại connector gốc nào?
**Mức độ:** `Mid-level`

Looker Studio cung cấp các connector gốc của Google (Analytics, BigQuery, Sheets, Ads, Search Console) và các connector bên thứ ba qua thư viện connector đối tác. Các connector gốc của Google miễn phí và được tối ưu hóa, trong khi một số connector đối tác có thể phải trả phí.

### #469. Cách tạo trường tính toán trong Looker Studio?
**Mức độ:** `Mid-level`

Trường tính toán được tạo ở cấp độ nguồn dữ liệu (có sẵn cho tất cả báo cáo sử dụng nguồn đó) hoặc ở cấp độ biểu đồ (dành riêng cho biểu đồ đó). Nó sử dụng cú pháp riêng của Looker Studio với các hàm như CASE, IF, CONCAT và các toán tử số học.

### #470. Cú pháp đúng để tạo trường tính toán phân loại doanh số là 'Small', 'Medium' hoặc 'Large' dựa trên số lượng là gì?
**Mức độ:** `Mid-level`

Looker Studio sử dụng hàm CASE để tạo nhiều điều kiện. Cú pháp là CASE WHEN điều_kiện THEN giá_trị END. Nhiều mệnh đề WHEN có thể được nối với nhau và kết thúc bằng ELSE cho các trường hợp không được bao gồm. Cách tiếp cận này tương tự CASE của SQL.

### #471. Sự khác biệt giữa bộ lọc cấp báo cáo và bộ lọc cấp biểu đồ là gì?
**Mức độ:** `Mid-level`

Bộ lọc báo cáo áp dụng cho tất cả các biểu đồ trong báo cáo sử dụng cùng nguồn dữ liệu. Bộ lọc biểu đồ chỉ áp dụng cho biểu đồ cụ thể đó. Bộ lọc báo cáo hữu ích cho tính nhất quán toàn cục, bộ lọc biểu đồ cho các trường hợp cụ thể.

### #472. Tham số trong Looker Studio là gì và được sử dụng để làm gì?
**Mức độ:** `Mid-level`

Tham số là giá trị động mà người dùng báo cáo có thể sửa đổi để tùy chỉnh các phép tính. Không giống bộ lọc loại trừ dữ liệu, tham số đưa giá trị vào các trường tính toán (ví dụ: mục tiêu doanh số, tỷ giá hối đoái, ngưỡng cảnh báo).

### #473. Làm thế nào để cho phép người dùng thay đổi giá trị mục tiêu một cách động trong báo cáo?
**Mức độ:** `Mid-level`

Tạo tham số với kiểu phù hợp (số, văn bản, danh sách) rồi thêm điều khiển tham số vào báo cáo. Điều khiển này hiển thị trường nhập hoặc dropdown. Tham số có thể được tham chiếu trong các trường tính toán để so sánh dữ liệu với giá trị mục tiêu này.

### #474. Data blending trong Looker Studio là gì?
**Mức độ:** `Mid-level`

Data blending cho phép kết hợp dữ liệu từ nhiều nguồn trong cùng một biểu đồ bằng cách xác định khóa join chung. Nó hoạt động như LEFT JOIN: nguồn đầu tiên là chính, các nguồn khác được join vào nó. Hữu ích để tham chiếu chéo dữ liệu từ các hệ thống khác nhau.

### #475. Hạn chế chính của data blending trong Looker Studio là gì?
**Mức độ:** `Mid-level`

Data blending thực hiện LEFT JOIN, vì vậy chỉ dữ liệu từ nguồn chính xuất hiện ngay cả khi nguồn phụ chứa các hàng không khớp. Ngoài ra, các tổng hợp phức tạp và một số hàm không được hỗ trợ trong các biểu đồ đã trộn.

### #476. Có thể tạo các loại biểu đồ tương tác nào trong Looker Studio?
**Mức độ:** `Mid-level`

Looker Studio cung cấp nhiều biểu đồ: thanh, đường, vùng, biểu đồ tròn, scatter plot, geo map, bảng, gauge, bullet chart, treemap. Tất cả đều hỗ trợ tương tác qua cross-filter và liên kết drill-down đến các trang hoặc báo cáo khác.

### #477. Cross-filtering hoạt động như thế nào trong Looker Studio?
**Mức độ:** `Mid-level`

Khi người dùng nhấp vào phần tử biểu đồ (thanh, lát biểu đồ tròn), tất cả các biểu đồ khác trên trang sử dụng cùng nguồn dữ liệu sẽ tự động lọc dựa trên lựa chọn đó. Tính năng này được bật mặc định và có thể tắt theo từng biểu đồ.

### #478. Các loại điều khiển tương tác khác nhau có sẵn trong Looker Studio là gì?
**Mức độ:** `Mid-level`

Looker Studio cung cấp nhiều điều khiển: bộ chọn khoảng ngày, danh sách dropdown, checkbox, trường nhập, slider và điều khiển tham số. Các điều khiển này cho phép người dùng lọc dữ liệu hoặc sửa đổi tham số mà không cần truy cập chế độ chỉnh sửa.

### #479. Các tùy chọn chia sẻ nào có sẵn cho báo cáo Looker Studio?
**Mức độ:** `Mid-level`

Báo cáo có thể được chia sẻ theo nhiều cách: liên kết chia sẻ (xem hoặc chỉnh sửa), nhúng iframe, tải xuống PDF, gửi email theo lịch trình. Quyền cho phép kiểm soát ai có thể xem, chỉnh sửa hoặc sao chép báo cáo.

### #480. Làm thế nào để nhúng báo cáo Looker Studio vào trang web hoặc ứng dụng?
**Mức độ:** `Mid-level`

Looker Studio tạo mã nhúng iframe qua menu Tệp > Nhúng báo cáo. Kích thước có thể được tùy chỉnh và một số phần tử có thể bị ẩn. Quyền truy cập có thể là công khai hoặc hạn chế cho người dùng trong miền Google Workspace của tổ chức.

### #481. Làm thế nào để tạo báo cáo Looker Studio với nhiều trang?
**Mức độ:** `Mid-level`

Các trang được tạo qua menu Trang > Thêm trang hoặc biểu tượng + trong bảng các trang. Mỗi trang có thể có chủ đề, biểu đồ và bộ lọc riêng. Điều hướng được thực hiện qua menu hoặc liên kết giữa các trang. Điều này cho phép sắp xếp dashboard theo chủ đề.

### #482. Làm thế nào để tối ưu hóa hiệu suất của báo cáo Looker Studio với khối lượng dữ liệu lớn?
**Mức độ:** `Mid-level`

Có nhiều kỹ thuật: sử dụng trích xuất dữ liệu để tạo snapshot định kỳ, bật bộ nhớ đệm dữ liệu, giới hạn khoảng ngày mặc định, giảm số lượng biểu đồ trên mỗi trang và tổng hợp trước dữ liệu tại nguồn (BigQuery, dbt).

### #483. Trích xuất dữ liệu (data extract) trong Looker Studio là gì và khi nào sử dụng?
**Mức độ:** `Mid-level`

Một trích xuất tạo snapshot dữ liệu được lưu trữ trong Google, được làm mới theo lịch trình đã xác định. Điều này cải thiện hiệu suất vì các truy vấn không còn đi đến nguồn gốc nữa. Hữu ích cho các nguồn chậm, khối lượng lớn hoặc khi dữ liệu ít thay đổi.

### #484. Làm thế nào để thêm so sánh thời gian (năm trước, tháng trước) trong Looker Studio?
**Mức độ:** `Mid-level`

Trong thuộc tính của biểu đồ dựa trên thời gian, tùy chọn 'Khoảng ngày so sánh' cho phép so sánh với khoảng thời gian trước đó. Các tùy chọn bao gồm: năm trước, khoảng thời gian trước (cùng thời lượng) hoặc khoảng tùy chỉnh. Biểu đồ sau đó hiển thị cả hai chuỗi với phần trăm thay đổi.

### #485. Các phương pháp hay nhất để thiết kế dashboard hiệu quả trong Looker Studio là gì?
**Mức độ:** `Mid-level`

Các phương pháp hay nhất bao gồm: đặt các KPI chính ở trên cùng, sử dụng hệ thống phân cấp trực quan rõ ràng, giới hạn số lượng biểu đồ trên mỗi trang (tối đa 5-7), chọn loại biểu đồ phù hợp với dữ liệu, sử dụng màu sắc nhất quán và thêm điều khiển bộ lọc để tương tác.
