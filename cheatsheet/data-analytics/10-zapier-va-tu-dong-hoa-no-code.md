# 10. Zapier và tự động hóa No-Code

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#186** (`Junior`) — Workflow tự động trong Zapier được gọi là gì?
- **#187** (`Junior`) — Vai trò của trigger trong Zap là gì?
- **#188** (`Junior`) — Sự khác biệt giữa instant trigger và polling trigger trong Zapier là gì?
- **#189** (`Junior`) — Vai trò của action trong Zap là gì?
- **#190** (`Junior`) — Một Zap có thể chứa bao nhiêu trigger?
- **#191** (`Junior`) — Mục đích của filter trong Zap nhiều bước là gì?
- **#192** (`Junior`) — Công cụ Zapier nào cho phép định dạng lại ngày tháng, văn bản hoặc số giữa hai bước?
- **#193** (`Junior`) — Multi-step Zap là gì?
- **#194** (`Junior`) — Tính năng Paths trong Zapier cho phép làm gì?
- **#195** (`Junior`) — Webhooks by Zapier hoạt động như một trigger như thế nào?
- **#196** (`Junior`) — Khái niệm 'task' trong mô hình tính phí của Zapier là gì?
- **#197** (`Junior`) — Làm thế nào để sử dụng Zap để tự động thêm lead từ form web vào CRM?
- **#198** (`Junior`) — Tính năng Zapier nào cho phép tìm kiếm trong ứng dụng trước khi tạo bản ghi?
- **#199** (`Junior`) — Mục đích của công cụ Delay by Zapier trong workflow là gì?
- **#200** (`Junior`) — Zapier xử lý lỗi trong quá trình thực thi Zap như thế nào?
- **#201** (`Junior`) — Công cụ Zapier tích hợp nào cho phép chạy code tùy chỉnh (JavaScript hoặc Python) trong Zap?
- **#202** (`Junior`) — Lookup Table trong Zapier là gì và khi nào nên sử dụng?
- **#203** (`Junior`) — Làm thế nào để tạo Zap gửi tin nhắn Slack khác nhau dựa trên số tiền đơn hàng?
- **#204** (`Junior`) — Sự khác biệt giữa Zapier và Make (trước đây là Integromat) về cách tiếp cận tự động hóa là gì?
- **#205** (`Junior`) — Best practice nào nên áp dụng để tổ chức và bảo trì số lượng lớn Zap trong production?

---

## Câu hỏi & Câu trả lời nhanh

### #186. Workflow tự động trong Zapier được gọi là gì?
**Mức độ:** `Junior`

Trong Zapier, một workflow tự động được gọi là Zap. Mỗi Zap bao gồm một trigger (sự kiện kích hoạt) và một hoặc nhiều action (tác vụ được thực hiện tự động). Zap cho phép kết nối các ứng dụng khác nhau với nhau mà không cần viết code, khiến nó trở thành công cụ trung tâm của tự động hóa no-code.

### #187. Vai trò của trigger trong Zap là gì?
**Mức độ:** `Junior`

Trigger là sự kiện kích hoạt tự động khởi động một Zap. Nó giám sát ứng dụng nguồn và phát hiện một sự kiện cụ thể, chẳng hạn như nhận email, gửi form hoặc thêm hàng vào bảng tính. Mỗi Zap chỉ có thể có một trigger, luôn phải là bước đầu tiên của workflow.

### #188. Sự khác biệt giữa instant trigger và polling trigger trong Zapier là gì?
**Mức độ:** `Junior`

Instant trigger sử dụng webhook để thông báo cho Zapier theo thời gian thực ngay khi sự kiện xảy ra, cho phép thực thi gần như ngay lập tức. Polling trigger kiểm tra định kỳ ứng dụng nguồn (mỗi 1 đến 15 phút tùy thuộc vào gói) để phát hiện dữ liệu mới. Instant trigger nhanh hơn nhưng phụ thuộc vào hỗ trợ webhook từ ứng dụng được kết nối.

### #189. Vai trò của action trong Zap là gì?
**Mức độ:** `Junior`

Action là tác vụ được thực hiện tự động trong ứng dụng đích sau khi trigger kích hoạt. Ví dụ: tạo liên hệ trong CRM, gửi email hoặc thêm hàng vào Google Sheets. Một Zap có thể chứa nhiều action tuần tự, mỗi action sử dụng dữ liệu từ trigger hoặc các action trước đó.

### #190. Một Zap có thể chứa bao nhiêu trigger?
**Mức độ:** `Junior`

Một Zap chỉ có thể chứa một trigger, luôn là bước đầu tiên của workflow. Trigger này xác định sự kiện kích hoạt tất cả các action tiếp theo. Để phản ứng với nhiều sự kiện khác nhau, cần tạo các Zap riêng biệt hoặc sử dụng các tính năng như webhook kết hợp với filter và paths.

### #191. Mục đích của filter trong Zap nhiều bước là gì?
**Mức độ:** `Junior`

Filter cho phép xác định các điều kiện để Zap tiếp tục hoặc dừng lại. Chỉ những dữ liệu phù hợp với tiêu chí đã xác định mới chuyển sang bước tiếp theo. Ví dụ, chỉ xử lý lead từ một quốc gia cụ thể hoặc đơn hàng vượt quá một số tiền nhất định. Filter không sửa đổi dữ liệu, nó chỉ kiểm soát luồng thực thi.

### #192. Công cụ Zapier nào cho phép định dạng lại ngày tháng, văn bản hoặc số giữa hai bước?
**Mức độ:** `Junior`

Formatter by Zapier là một công cụ tích hợp để chuyển đổi dữ liệu giữa các bước Zap. Nó cung cấp các chức năng định dạng cho ngày tháng (thay đổi định dạng), văn bản (chữ hoa, trích xuất, thay thế) và số (làm tròn, chuyển đổi tiền tệ). Điều này tránh cần một ứng dụng bên ngoài cho các chuyển đổi đơn giản.

### #193. Multi-step Zap là gì?
**Mức độ:** `Junior`

Multi-step Zap là một workflow chứa một trigger theo sau là hai hoặc nhiều action. Điều này cho phép kết nối nhiều tác vụ tự động qua các ứng dụng khác nhau trong một Zap duy nhất. Ví dụ: nhận form gửi (trigger), tạo liên hệ trong CRM (action 1), gửi email chào mừng (action 2) và thêm hàng vào bảng tính (action 3).

### #194. Tính năng Paths trong Zapier cho phép làm gì?
**Mức độ:** `Junior`

Paths cho phép tạo các nhánh điều kiện trong Zap, tương tự như if/else trong lập trình. Mỗi nhánh (path) có các quy tắc lọc và action riêng. Điều này cho phép xử lý các kịch bản khác nhau trong một Zap duy nhất thay vì tạo nhiều Zap riêng biệt. Ví dụ, gửi email khác nhau tùy theo quốc gia của lead hoặc số tiền đơn hàng.

### #195. Webhooks by Zapier hoạt động như một trigger như thế nào?
**Mức độ:** `Junior`

Webhooks by Zapier cung cấp một URL duy nhất (catch hook) có thể nhận dữ liệu được gửi qua các yêu cầu HTTP POST. Bất kỳ ứng dụng nào có khả năng gửi webhook đều có thể kích hoạt Zap bằng cách gửi dữ liệu đến URL này. Điều này cho phép tích hợp với các ứng dụng không được Zapier hỗ trợ nguyên gốc, hoặc kết nối các hệ thống nội bộ và script tùy chỉnh.

### #196. Khái niệm 'task' trong mô hình tính phí của Zapier là gì?
**Mức độ:** `Junior`

Một task tương ứng với một action được thực thi thành công trong Zap. Trigger không được tính là task, nhưng mỗi action chạy sẽ tiêu thụ một task. Các gói Zapier được tính phí dựa trên số lượng task hàng tháng. Các filter và paths chặn việc thực thi không tiêu thụ task, vì không có action nào thực sự được thực hiện trong những trường hợp đó.

### #197. Làm thế nào để sử dụng Zap để tự động thêm lead từ form web vào CRM?
**Mức độ:** `Junior`

Kịch bản cổ điển sử dụng việc gửi form làm trigger (ví dụ: Typeform, Google Forms) và việc tạo liên hệ hoặc lead trong CRM làm action (ví dụ: HubSpot, Salesforce). Zapier tự động ánh xạ các trường form sang các trường CRM. Đây là một trong những trường hợp sử dụng phổ biến nhất cho các nhóm tiếp thị và bán hàng.

### #198. Tính năng Zapier nào cho phép tìm kiếm trong ứng dụng trước khi tạo bản ghi?
**Mức độ:** `Junior`

Action Search or Create cho phép tìm kiếm bản ghi hiện có trong ứng dụng và chỉ tạo nó nếu nó không tồn tại. Điều này ngăn chặn trùng lặp trong CRM, cơ sở dữ liệu hoặc bảng tính. Ví dụ: tìm kiếm liên hệ theo email trong HubSpot trước khi tạo mới, đảm bảo tính toàn vẹn dữ liệu trong các workflow tự động.

### #199. Mục đích của công cụ Delay by Zapier trong workflow là gì?
**Mức độ:** `Junior`

Delay by Zapier cho phép giới thiệu một khoảng dừng giữa hai bước của Zap. Có ba loại delay: thời gian cố định (ví dụ: 30 phút), cho đến một ngày/giờ cụ thể, hoặc cho đến khi đáp ứng các điều kiện nhất định. Điều này hữu ích cho các workflow theo dõi (gửi email theo dõi 3 ngày sau khi đăng ký) hoặc để đồng bộ hóa các action với các sự kiện đã lên kế hoạch.

### #200. Zapier xử lý lỗi trong quá trình thực thi Zap như thế nào?
**Mức độ:** `Junior`

Khi action thất bại trong Zap, Zapier ghi lỗi vào Task History và gửi thông báo email cho người dùng. Zap tiếp tục chạy cho các lần thực thi trong tương lai; chỉ lần thực thi thất bại bị dừng lại. Zapier cũng cung cấp cơ chế replay tự động để thử lại các tác vụ thất bại, và có thể xem các log chi tiết để chẩn đoán vấn đề.

### #201. Công cụ Zapier tích hợp nào cho phép chạy code tùy chỉnh (JavaScript hoặc Python) trong Zap?
**Mức độ:** `Junior`

Code by Zapier cho phép chạy JavaScript hoặc Python trực tiếp trong Zap. Điều này hữu ích cho các chuyển đổi dữ liệu phức tạp mà Formatter không thể xử lý, chẳng hạn như tính toán nâng cao, thao tác JSON hoặc các cuộc gọi API tùy chỉnh. Code có thể sử dụng dữ liệu từ các bước trước làm đầu vào và trả về các giá trị có thể sử dụng được trong các bước tiếp theo.

### #202. Lookup Table trong Zapier là gì và khi nào nên sử dụng?
**Mức độ:** `Junior`

Lookup Table là một công cụ tích hợp của Storage by Zapier lưu trữ các cặp khóa-giá trị. Nó hữu ích để ánh xạ dữ liệu giữa các ứng dụng mà không cần logic phức tạp. Ví dụ, liên kết mã quốc gia với tên nhân viên bán hàng phụ trách, hoặc chuyển đổi ID sản phẩm thành danh mục. Đây là một giải pháp thay thế đơn giản cho cơ sở dữ liệu trong các workflow yêu cầu ánh xạ cố định.

### #203. Làm thế nào để tạo Zap gửi tin nhắn Slack khác nhau dựa trên số tiền đơn hàng?
**Mức độ:** `Junior`

Tính năng Paths cho phép tạo các nhánh điều kiện dựa trên số tiền đơn hàng. Ví dụ, Path A cho đơn hàng trên 1000 euro gửi cảnh báo đến kênh #premium-sales và Path B cho các đơn hàng thấp hơn gửi tin nhắn đến #standard-sales. Mỗi path có điều kiện lọc và action riêng.

### #204. Sự khác biệt giữa Zapier và Make (trước đây là Integromat) về cách tiếp cận tự động hóa là gì?
**Mức độ:** `Junior`

Zapier cung cấp cách tiếp cận tuyến tính và tuần tự với workflow, được tối ưu hóa cho sự đơn giản và thiết lập nhanh chóng. Make cung cấp cách tiếp cận trực quan hơn với các kịch bản phức tạp hỗ trợ vòng lặp, iterator và luồng song song. Zapier được ưa chuộng cho tự động hóa đơn giản đến trung bình, trong khi Make thường được chọn cho các workflow phức tạp hơn yêu cầu kiểm soát chi tiết luồng dữ liệu.

### #205. Best practice nào nên áp dụng để tổ chức và bảo trì số lượng lớn Zap trong production?
**Mức độ:** `Junior`

Tổ chức Zap thành các thư mục theo chủ đề (theo nhóm, quy trình hoặc ứng dụng) là điều cần thiết cho khả năng bảo trì. Cũng nên đặt tên Zap một cách mô tả với định dạng nhất quán (ví dụ: [Nhóm] Trigger → Action), ghi tài liệu các workflow quan trọng và thường xuyên giám sát Task History để phát hiện lỗi. Kỷ luật này trở nên không thể thiếu khi số lượng Zap vượt quá mười.
