# 17. Thông báo Push

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#328** (`Mid-level`) — UNUserNotificationCenter là gì?
- **#329** (`Mid-level`) — Hai loại cấp quyền thông báo có sẵn khi yêu cầu ban đầu là gì?
- **#330** (`Mid-level`) — Sự khác biệt chính giữa thông báo cục bộ và thông báo từ xa là gì?
- **#331** (`Mid-level`) — Làm thế nào để đăng ký ứng dụng nhận thông báo từ xa từ APNs?
- **#332** (`Mid-level`) — Các thành phần chính của một UNNotificationContent là gì?
- **#333** (`Mid-level`) — Những loại trigger nào có sẵn cho thông báo cục bộ?
- **#334** (`Mid-level`) — Khi nào nên dùng UNTimeIntervalNotificationTrigger thay vì UNCalendarNotificationTrigger?
- **#335** (`Mid-level`) — Làm thế nào để thêm các hành động tùy chỉnh vào thông báo?
- **#336** (`Mid-level`) — Cấu trúc của một payload thông báo từ xa gửi qua APNs là gì?
- **#337** (`Mid-level`) — Làm thế nào để xử lý phản hồi thông báo ở chế độ nền trước (foreground)?
- **#338** (`Mid-level`) — Vai trò của một thông báo im lặng (silent notification) với content-available là gì?
- **#339** (`Mid-level`) — Làm thế nào để thêm tệp đính kèm phong phú (hình ảnh, video) vào thông báo?
- **#340** (`Mid-level`) — Vai trò của một Notification Service Extension là gì?
- **#341** (`Mid-level`) — Làm thế nào để quản lý hiệu quả các badge thông báo?
- **#342** (`Mid-level`) — Các phương pháp tốt nhất để tránh các vấn đề về giới hạn tần suất (rate limiting) của APNs là gì?
- **#343** (`Mid-level`) — Làm thế nào để quản lý đúng vòng đời của một thông báo theo lịch?
- **#344** (`Mid-level`) — Các trường hợp biên và cạm bẫy phổ biến với thông báo nền là gì?
- **#345** (`Mid-level`) — Làm thế nào để triển khai một chiến lược thông báo mạnh mẽ nhằm tránh mất tin nhắn?

---

## Câu hỏi & Câu trả lời nhanh

### #328. UNUserNotificationCenter là gì?
**Mức độ:** `Mid-level`

UNUserNotificationCenter là lớp trung tâm để quản lý tất cả thông báo cục bộ và từ xa trên iOS 10+. Nó thay thế API UILocalNotification đã lỗi thời và cung cấp một giao diện thống nhất để yêu cầu quyền, lên lịch thông báo và xử lý tương tác của người dùng. Sử dụng UNUserNotificationCenter là điều thiết yếu để triển khai một chiến lược thông báo hiện đại và tương thích.

### #329. Hai loại cấp quyền thông báo có sẵn khi yêu cầu ban đầu là gì?
**Mức độ:** `Mid-level`

iOS cung cấp hai chế độ cấp quyền: cấp quyền tạm thời (provisional) cho phép gửi thông báo trực tiếp vào lịch sử thông báo mà không hiển thị cảnh báo, trong khi cấp quyền đầy đủ (full) kích hoạt yêu cầu quyền rõ ràng. Sử dụng cấp quyền tạm thời hữu ích để kiểm tra mức độ tương tác trước khi yêu cầu quyền gây phiền nhiễu. Lựa chọn phụ thuộc vào chiến lược của ứng dụng.

### #330. Sự khác biệt chính giữa thông báo cục bộ và thông báo từ xa là gì?
**Mức độ:** `Mid-level`

Thông báo cục bộ được lên lịch bởi chính ứng dụng và được phân phối bởi hệ thống cục bộ, trong khi thông báo từ xa (push) được gửi bởi máy chủ qua APNs và phụ thuộc vào kết nối mạng. Thông báo cục bộ luôn hoạt động mà không cần kết nối. Sử dụng thông báo cục bộ cho lời nhắc nội bộ và thông báo từ xa cho giao tiếp máy chủ-máy khách.

### #331. Làm thế nào để đăng ký ứng dụng nhận thông báo từ xa từ APNs?
**Mức độ:** `Mid-level`

Sau khi nhận được sự cho phép của người dùng, gọi registerForRemoteNotifications() trên UIApplication cho phép iOS yêu cầu một device token từ APNs. Device token này, nhận được qua callback didRegisterForRemoteNotificationsWithDeviceToken, phải được gửi đến máy chủ backend để bật thông báo push. Nếu không có đăng ký này, ứng dụng sẽ không nhận được thông báo từ xa.

### #332. Các thành phần chính của một UNNotificationContent là gì?
**Mức độ:** `Mid-level`

UNNotificationContent đóng gói nội dung thông báo với title (tiêu đề), body (nội dung tin nhắn), badge (số hiển thị trên biểu tượng), sound (âm thanh thông báo), categoryIdentifier (danh mục cho các hành động) và userInfo (từ điển tùy chỉnh). Cấu hình đúng các thuộc tính này cho phép tạo ra các thông báo phong phú và đầy thông tin. title và body là bắt buộc để thông báo được hiển thị.

### #333. Những loại trigger nào có sẵn cho thông báo cục bộ?
**Mức độ:** `Mid-level`

Ba loại trigger chính là: UNTimeIntervalNotificationTrigger (sau một khoảng trễ tính bằng giây), UNCalendarNotificationTrigger (vào một ngày/giờ cụ thể) và UNLocationNotificationTrigger (khi người dùng vào/ra một khu vực). Việc chọn trigger phù hợp tùy thuộc vào trường hợp sử dụng: dùng TimeInterval cho lời nhắc đơn giản, Calendar cho thông báo theo lịch và Location cho geofencing.

### #334. Khi nào nên dùng UNTimeIntervalNotificationTrigger thay vì UNCalendarNotificationTrigger?
**Mức độ:** `Mid-level`

UNTimeIntervalNotificationTrigger lý tưởng cho các lời nhắc tương đối (sau 5 phút) không phụ thuộc vào thời gian tuyệt đối. UNCalendarNotificationTrigger phù hợp hơn cho thông báo vào một thời điểm cụ thể (8 giờ sáng, mỗi thứ Hai). Dùng TimeInterval cho các khoảng trễ động và Calendar cho các sự kiện theo lịch với thời gian cố định.

### #335. Làm thế nào để thêm các hành động tùy chỉnh vào thông báo?
**Mức độ:** `Mid-level`

Tạo một UNNotificationCategory với một định danh duy nhất và thêm nó qua setNotificationCategories() trên UNUserNotificationCenter. Sau đó, tạo UNNotificationAction để định nghĩa các nút và thêm các hành động vào danh mục. Trong UNNotificationContent, đặt categoryIdentifier bằng định danh của danh mục. Các hành động cho phép tương tác phong phú mà không cần mở ứng dụng.

### #336. Cấu trúc của một payload thông báo từ xa gửi qua APNs là gì?
**Mức độ:** `Mid-level`

Một payload APNs sử dụng định dạng JSON với khóa chính 'aps' chứa alert (title và body), badge, sound và các tùy chọn hệ thống khác. Dữ liệu tùy chỉnh được đặt bên ngoài khóa 'aps'. Hiểu cấu trúc này là điều thiết yếu để định dạng thông báo chính xác ở phía máy chủ và tận dụng tất cả các khả năng của APNs.

### #337. Làm thế nào để xử lý phản hồi thông báo ở chế độ nền trước (foreground)?
**Mức độ:** `Mid-level`

Triển khai delegate UNUserNotificationCenterDelegate và định nghĩa userNotificationCenter(_:didReceive:withCompletionHandler:) để xử lý phản hồi hành động. Đối với thông báo hiển thị ở nền trước, triển khai userNotificationCenter(_:willPresent:withCompletionHandler:) và quyết định có hiển thị thông báo hay xử lý im lặng. Cách tiếp cận này cho phép xử lý tùy chỉnh khi ứng dụng đang hoạt động.

### #338. Vai trò của một thông báo im lặng (silent notification) với content-available là gì?
**Mức độ:** `Mid-level`

Một thông báo im lặng với content-available cho phép ứng dụng thực thi mã ở chế độ nền mà không hiển thị thông báo cho người dùng. Hệ thống đánh thức ứng dụng để xử lý payload và cập nhật dữ liệu. Sử dụng thông báo im lặng để đồng bộ dữ liệu, tải xuống nội dung hoặc cập nhật giao diện mà không làm gián đoạn người dùng.

### #339. Làm thế nào để thêm tệp đính kèm phong phú (hình ảnh, video) vào thông báo?
**Mức độ:** `Mid-level`

Tạo một UNNotificationAttachment từ URL hoặc tệp cục bộ, sau đó thêm vào UNNotificationContent.attachments. Tệp đính kèm hỗ trợ hình ảnh, video và GIF. Đối với thông báo từ xa, attachments yêu cầu một Notification Service Extension để tải xuống và xử lý tệp trước khi hiển thị. Tệp đính kèm làm phong phú đáng kể trải nghiệm người dùng.

### #340. Vai trò của một Notification Service Extension là gì?
**Mức độ:** `Mid-level`

Một Notification Service Extension chặn các thông báo từ xa trước khi hiển thị, cho phép tải xuống tệp đính kèm, sửa đổi nội dung hoặc thực hiện xử lý. Nó chạy ở chế độ nền với thời gian chờ giới hạn (30 giây). Sử dụng Service Extension để làm phong phú thông báo từ xa với hình ảnh, giải mã nội dung hoặc định dạng tin nhắn một cách động.

### #341. Làm thế nào để quản lý hiệu quả các badge thông báo?
**Mức độ:** `Mid-level`

Đặt badge trong UNNotificationContent để hiển thị một số trên biểu tượng ứng dụng. Đặt lại badge bằng cách gọi UNUserNotificationCenter.current().setBadgeCount(0) hoặc cập nhật nó khi xử lý thông báo. Badge nên phản ánh trạng thái thực tế (ví dụ: số tin nhắn chưa đọc). Sử dụng badge để báo hiệu nội dung chưa xem và cải thiện mức độ tương tác.

### #342. Các phương pháp tốt nhất để tránh các vấn đề về giới hạn tần suất (rate limiting) của APNs là gì?
**Mức độ:** `Mid-level`

Tránh gửi quá nhiều thông báo nhanh chóng đến cùng một thiết bị, vì APNs áp dụng giới hạn tần suất. Triển khai logic phía máy chủ để gộp các thông báo hoặc thêm độ trễ. Giám sát lỗi 'TooManyRequests' và điều chỉnh chiến lược gửi. Tuân thủ giới hạn tần suất cải thiện độ tin cậy và trải nghiệm người dùng bằng cách ngăn quá tải.

### #343. Làm thế nào để quản lý đúng vòng đời của một thông báo theo lịch?
**Mức độ:** `Mid-level`

Sau khi tạo một UNNotificationRequest với UNNotificationContent và một trigger, thêm nó qua UNUserNotificationCenter.add(). Để sửa đổi hoặc hủy, sử dụng removePendingNotificationRequests(withIdentifiers:) bằng cách truyền định danh của yêu cầu. Kiểm tra getPendingNotificationRequests() để liệt kê các thông báo đang chờ. Quản lý định danh đúng cách ngăn trùng lặp và giúp kiểm soát thông báo dễ dàng hơn.

### #344. Các trường hợp biên và cạm bẫy phổ biến với thông báo nền là gì?
**Mức độ:** `Mid-level`

Hệ thống có thể giới hạn việc thực thi nền nếu thiết bị có ít pin hoặc tài nguyên. Thông báo im lặng có thời gian chờ 30 giây. Thông báo không hiển thị nếu ứng dụng ở nền trước mà không triển khai willPresent. Một service extension cấu hình sai có thể gây ra độ trễ hiển thị. Kiểm tra trên thiết bị thật và giám sát nhật ký hệ thống để xác định các vấn đề về nền.

### #345. Làm thế nào để triển khai một chiến lược thông báo mạnh mẽ nhằm tránh mất tin nhắn?
**Mức độ:** `Mid-level`

Triển khai kiến trúc phía máy chủ có khả năng phục hồi với retry logic và xử lý lỗi APNs, lưu trữ trạng thái thông báo trong cơ sở dữ liệu, xác nhận nhận qua ứng dụng, giám sát các token hết hạn và triển khai chiến lược dự phòng (SMS, email). Sử dụng dịch vụ thông báo bên thứ ba đáng tin cậy cải thiện việc phân phối. Giám sát các chỉ số: tỷ lệ phân phối, tỷ lệ từ chối của APNs, độ trễ xử lý.
