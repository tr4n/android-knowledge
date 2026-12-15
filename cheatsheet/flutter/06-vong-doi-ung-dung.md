# 06. Vòng đời ứng dụng

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#99** (`Junior`) — Nên dùng mixin nào để quan sát các thay đổi trạng thái vòng đời của ứng dụng Flutter?
- **#100** (`Junior`) — Phương thức nào của WidgetsBindingObserver được gọi khi trạng thái vòng đời của ứng dụng thay đổi?
- **#101** (`Junior`) — AppLifecycleState nào cho biết ứng dụng đang hiển thị và phản hồi đầu vào của người dùng?
- **#102** (`Junior`) — Trạng thái AppLifecycleState.inactive xảy ra khi nào trên iOS?
- **#103** (`Junior`) — AppLifecycleState nào cho biết ứng dụng không còn hiển thị với người dùng?
- **#104** (`Junior`) — Làm thế nào để đăng ký đúng cách một observer vòng đời trong một lớp State?
- **#105** (`Junior`) — Nên gỡ bỏ observer vòng đời ở đâu để tránh rò rỉ bộ nhớ?
- **#106** (`Junior`) — AppLifecycleState nào cho biết ứng dụng sắp bị kết thúc?
- **#107** (`Junior`) — Trình tự trạng thái khi quay lại tiền cảnh từ nền là gì?
- **#108** (`Junior`) — Nên thực hiện hành động gì trong didChangeAppLifecycleState khi chuyển sang paused?
- **#109** (`Junior`) — AppLifecycleState nào được giới thiệu trong Flutter 3.13 để cải thiện việc quản lý vòng đời?
- **#110** (`Junior`) — Làm thế nào để lấy trạng thái vòng đời hiện tại của ứng dụng mà không cần quan sát các thay đổi?
- **#111** (`Junior`) — Sự khác biệt nào tồn tại giữa iOS và Android liên quan đến trạng thái detached?
- **#112** (`Junior`) — Nên sử dụng phương pháp nào để lưu dữ liệu quan trọng một cách đáng tin cậy?
- **#113** (`Junior`) — Làm thế nào để xử lý đúng cách một trình phát âm thanh trong các chuyển tiếp vòng đời?
- **#114** (`Junior`) — Trình tự trạng thái khi ứng dụng chuyển sang nền là gì?
- **#115** (`Junior`) — Làm thế nào để xử lý các bộ đếm thời gian và hoạt ảnh khi chuyển sang nền?
- **#116** (`Junior`) — Phương thức nào của WidgetsBindingObserver phản hồi các thay đổi về metrics hệ thống?
- **#117** (`Junior`) — Làm thế nào để phản ứng với các thay đổi ngôn ngữ hoặc khu vực của hệ thống?
- **#118** (`Junior`) — Nên tuân theo phương pháp tốt nhất nào để quản lý tài nguyên mạng trong các chuyển tiếp vòng đời?

---

## Câu hỏi & Câu trả lời nhanh

### #99. Nên dùng mixin nào để quan sát các thay đổi trạng thái vòng đời của ứng dụng Flutter?
**Mức độ:** `Junior`

WidgetsBindingObserver là mixin chính thức của Flutter để quan sát các thay đổi trạng thái vòng đời của ứng dụng. Nó cần được thêm vào lớp State và đăng ký observer bằng WidgetsBinding.instance.addObserver trong initState, sau đó gỡ bỏ trong dispose.

### #100. Phương thức nào của WidgetsBindingObserver được gọi khi trạng thái vòng đời của ứng dụng thay đổi?
**Mức độ:** `Junior`

Phương thức didChangeAppLifecycleState được gọi mỗi khi trạng thái vòng đời của ứng dụng thay đổi. Nó nhận một tham số AppLifecycleState cho biết trạng thái mới của ứng dụng (resumed, inactive, paused, detached, hidden).

### #101. AppLifecycleState nào cho biết ứng dụng đang hiển thị và phản hồi đầu vào của người dùng?
**Mức độ:** `Junior`

Trạng thái resumed cho biết ứng dụng đang hiển thị, ở tiền cảnh và phản hồi đầu vào của người dùng. Đây là trạng thái hoạt động bình thường khi người dùng tương tác tích cực với ứng dụng.

### #102. Trạng thái AppLifecycleState.inactive xảy ra khi nào trên iOS?
**Mức độ:** `Junior`

Trên iOS, trạng thái inactive xảy ra khi ứng dụng hiển thị một phần nhưng không nhận đầu vào của người dùng. Điều này xảy ra khi hiển thị app switcher, trong cuộc gọi đến, hoặc khi Control Center được hiển thị.

### #103. AppLifecycleState nào cho biết ứng dụng không còn hiển thị với người dùng?
**Mức độ:** `Junior`

Trạng thái paused cho biết ứng dụng không còn hiển thị và đang ở nền. Ứng dụng không còn nhận đầu vào của người dùng và nên tạm dừng các thao tác tốn nhiều tài nguyên như hoạt ảnh hoặc luồng video.

### #104. Làm thế nào để đăng ký đúng cách một observer vòng đời trong một lớp State?
**Mức độ:** `Junior`

Để đăng ký một observer, hãy gọi WidgetsBinding.instance.addObserver(this) trong phương thức initState sau super.initState(). Lớp State phải bao gồm mixin WidgetsBindingObserver và triển khai didChangeAppLifecycleState.

### #105. Nên gỡ bỏ observer vòng đời ở đâu để tránh rò rỉ bộ nhớ?
**Mức độ:** `Junior`

Observer phải được gỡ bỏ trong phương thức dispose bằng WidgetsBinding.instance.removeObserver(this) trước khi gọi super.dispose(). Không làm điều này sẽ gây rò rỉ bộ nhớ vì observer vẫn được đăng ký ngay cả sau khi widget bị hủy.

### #106. AppLifecycleState nào cho biết ứng dụng sắp bị kết thúc?
**Mức độ:** `Junior`

Trạng thái detached cho biết ứng dụng sắp bị kết thúc hoặc engine Flutter đã tách khỏi view. Trên Android, trạng thái này không phải lúc nào cũng được kích hoạt một cách đáng tin cậy vì hệ thống có thể hủy tiến trình trực tiếp.

### #107. Trình tự trạng thái khi quay lại tiền cảnh từ nền là gì?
**Mức độ:** `Junior`

Khi quay lại tiền cảnh, ứng dụng chuyển từ paused sang hidden (nếu có), sau đó sang inactive, và cuối cùng là resumed. Trạng thái hidden được thêm vào trong Flutter 3.13 để tương ứng tốt hơn với vòng đời của các nền tảng native.

### #108. Nên thực hiện hành động gì trong didChangeAppLifecycleState khi chuyển sang paused?
**Mức độ:** `Junior`

Khi chuyển sang paused, nên giải phóng các tài nguyên tốn kém như dừng hoạt ảnh, tạm dừng luồng video/audio, hủy các yêu cầu mạng không thiết yếu và lưu trạng thái ứng dụng nếu cần.

### #109. AppLifecycleState nào được giới thiệu trong Flutter 3.13 để cải thiện việc quản lý vòng đời?
**Mức độ:** `Junior`

Trạng thái hidden được giới thiệu trong Flutter 3.13 để phù hợp hơn với vòng đời native của các nền tảng. Nó đại diện cho thời điểm ứng dụng bị ẩn nhưng chưa hoàn toàn bị tạm dừng, cho phép quản lý chuyển tiếp chi tiết hơn.

### #110. Làm thế nào để lấy trạng thái vòng đời hiện tại của ứng dụng mà không cần quan sát các thay đổi?
**Mức độ:** `Junior`

WidgetsBinding.instance.lifecycleState cho phép lấy trạng thái vòng đời hiện tại bất cứ lúc nào. Điều này hữu ích để kiểm tra trạng thái ứng dụng trước khi thực hiện một số thao tác mà không cần triển khai một observer đầy đủ.

### #111. Sự khác biệt nào tồn tại giữa iOS và Android liên quan đến trạng thái detached?
**Mức độ:** `Junior`

Trên Android, trạng thái detached không được đảm bảo sẽ được gọi vì hệ thống có thể hủy tiến trình ứng dụng trực tiếp mà không cần thông báo. Trên iOS, vòng đời dễ dự đoán hơn và detached thường được gọi khi ứng dụng đang đóng.

### #112. Nên sử dụng phương pháp nào để lưu dữ liệu quan trọng một cách đáng tin cậy?
**Mức độ:** `Junior`

Lưu thường xuyên trong quá trình thực thi và khi chuyển sang paused là phương pháp đáng tin cậy nhất. Không chỉ dựa vào detached vì nó có thể không được gọi. Sử dụng SharedPreferences hoặc sqflite để lưu trữ dữ liệu quan trọng.

### #113. Làm thế nào để xử lý đúng cách một trình phát âm thanh trong các chuyển tiếp vòng đời?
**Mức độ:** `Junior`

Tạm dừng trong inactive hoặc paused và tiếp tục trong resumed là phương pháp tốt nhất. Điều này tôn trọng các quy ước hệ thống, theo đó nội dung đa phương tiện nên dừng khi ứng dụng mất focus, và cho phép tiếp tục một cách mượt mà.

### #114. Trình tự trạng thái khi ứng dụng chuyển sang nền là gì?
**Mức độ:** `Junior`

Khi chuyển sang nền, ứng dụng chuyển từ resumed sang inactive (chuyển tiếp), sau đó sang hidden (ẩn nhưng không bị tạm dừng), và cuối cùng sang paused (hoàn toàn ở nền). Trình tự này cho phép giải phóng tài nguyên một cách dần dần.

### #115. Làm thế nào để xử lý các bộ đếm thời gian và hoạt ảnh khi chuyển sang nền?
**Mức độ:** `Junior`

Hủy hoặc tạm dừng các bộ đếm thời gian và dừng hoạt ảnh trong paused là điều cần thiết để tiết kiệm pin và tài nguyên hệ thống. Flutter tự động tạm dừng các hoạt ảnh của framework, nhưng các bộ đếm thời gian tùy chỉnh phải được quản lý thủ công.

### #116. Phương thức nào của WidgetsBindingObserver phản hồi các thay đổi về metrics hệ thống?
**Mức độ:** `Junior`

Phương thức didChangeMetrics được gọi khi kích thước màn hình hoặc metrics hệ thống thay đổi. Điều này bao gồm xoay màn hình, thay đổi kích thước cửa sổ hoặc thay đổi thanh hệ thống. Hữu ích để điều chỉnh UI theo các thay đổi của môi trường.

### #117. Làm thế nào để phản ứng với các thay đổi ngôn ngữ hoặc khu vực của hệ thống?
**Mức độ:** `Junior`

Phương thức didChangeLocales của WidgetsBindingObserver được gọi khi cài đặt bản địa hóa của hệ thống thay đổi. Nó nhận danh sách các locale mới và cho phép cập nhật giao diện người dùng mà không cần khởi động lại ứng dụng.

### #118. Nên tuân theo phương pháp tốt nhất nào để quản lý tài nguyên mạng trong các chuyển tiếp vòng đời?
**Mức độ:** `Junior`

Hủy các yêu cầu không quan trọng trong paused và khởi động lại chúng trong resumed là phương pháp tốt nhất. Điều này tiết kiệm băng thông và pin. Các yêu cầu quan trọng có thể tiếp tục thông qua một dịch vụ nền nếu cần, nhưng điều này yêu cầu cấu hình native.
