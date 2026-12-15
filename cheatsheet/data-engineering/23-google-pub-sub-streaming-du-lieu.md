# 23. Google Pub/Sub - Streaming dữ liệu

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#451** (`Senior`) — Đặc điểm kiến trúc chính của Google Pub/Sub là gì?
- **#452** (`Senior`) — Sự khác biệt cơ bản giữa topic và subscription trong Pub/Sub là gì?
- **#453** (`Senior`) — Trong trường hợp nào nên ưu tiên subscription pull hơn subscription push?
- **#454** (`Senior`) — Cơ chế acknowledgement hoạt động như thế nào trong Pub/Sub?
- **#455** (`Senior`) — Vai trò của dead letter topic trong Pub/Sub là gì?
- **#456** (`Senior`) — Làm thế nào để bật ordering tin nhắn trong Pub/Sub?
- **#457** (`Senior`) — Pub/Sub cung cấp đảm bảo gửi nào theo mặc định?
- **#458** (`Senior`) — Làm thế nào Pub/Sub cho phép ngữ nghĩa exactly-once processing?
- **#459** (`Senior`) — Sự khác biệt chính giữa Kafka và Pub/Sub về quản lý phân vùng là gì?
- **#460** (`Senior`) — Làm thế nào để cấu hình flow control trong subscription pull của Pub/Sub?
- **#461** (`Senior`) — Việc sử dụng schema registry với Pub/Sub mang lại lợi thế gì?
- **#462** (`Senior`) — Số liệu Pub/Sub nào nên được giám sát ưu tiên để phát hiện subscriber không theo kịp tốc độ?
- **#463** (`Senior`) — Cách lưu giữ tin nhắn hoạt động như thế nào trong Pub/Sub?
- **#464** (`Senior`) — Lợi ích của việc sử dụng message attributes trong Pub/Sub là gì?
- **#465** (`Senior`) — Làm thế nào để cấu hình filter trên subscription Pub/Sub?
- **#466** (`Senior`) — Sự khác biệt giữa nack và modifyAckDeadline trong Pub/Sub là gì?
- **#467** (`Senior`) — Làm thế nào để sử dụng tính năng seek trong Pub/Sub?
- **#468** (`Senior`) — Mẫu kiến trúc nào nên được sử dụng để tiêu thụ các tin nhắn Pub/Sub song song trong khi đảm bảo thứ tự cho từng thực thể?
- **#469** (`Senior`) — Tại sao Kafka thường được ưa chuộng hơn Pub/Sub cho các trường hợp sử dụng yêu cầu replay tin nhắn?
- **#470** (`Senior`) — Làm thế nào để triển khai mẫu fan-out với Pub/Sub để phân phối tin nhắn đến nhiều dịch vụ độc lập?

---

## Câu hỏi & Câu trả lời nhanh

### #451. Đặc điểm kiến trúc chính của Google Pub/Sub là gì?
**Mức độ:** `Senior`

Google Pub/Sub là dịch vụ nhắn tin bất đồng bộ serverless tách biệt nhà sản xuất với người tiêu thụ tin nhắn. Publisher gửi tin nhắn đến topic mà không cần biết subscriber, và subscriber nhận tin nhắn qua subscription mà không cần biết publisher. Kiến trúc này cho phép mở rộng quy mô ngang độc lập ở cả hai phía.

### #452. Sự khác biệt cơ bản giữa topic và subscription trong Pub/Sub là gì?
**Mức độ:** `Senior`

Topic là một kênh được đặt tên mà publisher gửi tin nhắn đến, trong khi subscription là một thực thể được đặt tên đại diện cho sự quan tâm của subscriber trong việc nhận tin nhắn từ topic. Một topic có thể có nhiều subscription, và mỗi subscription nhận một bản sao của mỗi tin nhắn được công bố trên topic.

### #453. Trong trường hợp nào nên ưu tiên subscription pull hơn subscription push?
**Mức độ:** `Senior`

Subscription pull được ưu tiên khi subscriber cần kiểm soát tốc độ tiêu thụ tin nhắn (flow control), xử lý lô lớn, hoặc khi môi trường thực thi không thể phơi bày endpoint HTTPS công khai. Pull cũng giúp xử lý các đợt tải dễ dàng hơn bằng cách điều chỉnh động số lượng tin nhắn được lấy.

### #454. Cơ chế acknowledgement hoạt động như thế nào trong Pub/Sub?
**Mức độ:** `Senior`

Khi subscriber nhận tin nhắn, nó có thời hạn có thể cấu hình (ack deadline) để gửi acknowledgement xác nhận xử lý thành công. Nếu ack không được nhận trước khi hết hạn, Pub/Sub coi tin nhắn chưa được xử lý và gửi lại. Cơ chế này đảm bảo việc gửi tin nhắn at-least-once.

### #455. Vai trò của dead letter topic trong Pub/Sub là gì?
**Mức độ:** `Senior`

Dead letter topic (DLT) thu thập các tin nhắn không thể được xử lý thành công sau một số lần thử gửi có thể cấu hình. Điều này ngăn chặn các tin nhắn có vấn đề chặn subscription vô thời hạn và cho phép phân tích chúng riêng biệt để xác định và sửa các lỗi xử lý.

### #456. Làm thế nào để bật ordering tin nhắn trong Pub/Sub?
**Mức độ:** `Senior`

Để đảm bảo thứ tự tin nhắn trong Pub/Sub, message ordering phải được bật trên subscription VÀ ordering key phải được sử dụng khi công bố. Các tin nhắn có cùng ordering key sẽ được gửi theo thứ tự công bố. Lưu ý: ordering chỉ được đảm bảo trong cùng một ordering key, không phải toàn cục trên topic.

### #457. Pub/Sub cung cấp đảm bảo gửi nào theo mặc định?
**Mức độ:** `Senior`

Theo mặc định, Pub/Sub đảm bảo gửi at-least-once: mỗi tin nhắn được gửi ít nhất một lần, nhưng có thể được gửi lại trong trường hợp không có acknowledgement hoặc lỗi. Do đó, subscriber phải xử lý tính bất biến (idempotence) để xử lý chính xác các tin nhắn có khả năng bị trùng lặp.

### #458. Làm thế nào Pub/Sub cho phép ngữ nghĩa exactly-once processing?
**Mức độ:** `Senior`

Pub/Sub cung cấp tính năng exactly-once delivery trên subscription kiểu pull với BigQuery hoặc Dataflow. Đối với các trường hợp khác, exactly-once processing đạt được ở phía subscriber bằng cách kết hợp gửi at-least-once với logic idempotence: sử dụng message ID duy nhất để loại bỏ trùng lặp, hoặc thiết kế các thao tác idempotent.

### #459. Sự khác biệt chính giữa Kafka và Pub/Sub về quản lý phân vùng là gì?
**Mức độ:** `Senior`

Kafka phơi bày rõ ràng các phân vùng mà người dùng phải cấu hình và quản lý, trong khi Pub/Sub trừu tượng hóa hoàn toàn khái niệm này. Trong Pub/Sub, partitioning được quản lý tự động bởi dịch vụ mà không cần can thiệp của người dùng, điều này đơn giản hóa hoạt động nhưng cung cấp ít kiểm soát chi tiết hơn đối với việc phân phối tin nhắn.

### #460. Làm thế nào để cấu hình flow control trong subscription pull của Pub/Sub?
**Mức độ:** `Senior`

Flow control trong subscription pull được cấu hình ở phía máy khách qua các tham số max_messages (số lượng tin nhắn tối đa đang xử lý) và max_bytes (kích thước dữ liệu tối đa trong bộ nhớ). Các giới hạn này ngăn chặn sự quá tải của subscriber bằng cách kiểm soát khối lượng tin nhắn nhận được trước khi acknowledgement.

### #461. Việc sử dụng schema registry với Pub/Sub mang lại lợi thế gì?
**Mức độ:** `Senior`

Schema registry của Pub/Sub cho phép xác thực tự động cấu trúc tin nhắn được công bố so với schema Avro hoặc Protocol Buffers đã định nghĩa. Điều này đảm bảo tính tương thích dữ liệu giữa nhà sản xuất và người tiêu thụ, ngăn ngừa lỗi parsing ở phía subscriber, và tạo điều kiện cho sự phát triển schema có kiểm soát.

### #462. Số liệu Pub/Sub nào nên được giám sát ưu tiên để phát hiện subscriber không theo kịp tốc độ?
**Mức độ:** `Senior`

Số liệu oldest_unacked_message_age cho biết tuổi của tin nhắn cũ nhất chưa được xác nhận trong subscription. Giá trị tăng lên báo hiệu rằng subscriber đang tích lũy độ trễ. Số liệu này phù hợp hơn so với số lượng tin nhắn đơn giản vì nó tiết lộ độ trễ xử lý thực tế.

### #463. Cách lưu giữ tin nhắn hoạt động như thế nào trong Pub/Sub?
**Mức độ:** `Senior`

Theo mặc định, Pub/Sub giữ lại các tin nhắn chưa được xác nhận lên đến 7 ngày (có thể cấu hình). Khi một tin nhắn được tất cả subscriber xác nhận, nó sẽ bị xóa. Retention có thể được mở rộng với message retention duration trên subscription, hoặc qua seek để phát lại các tin nhắn lịch sử.

### #464. Lợi ích của việc sử dụng message attributes trong Pub/Sub là gì?
**Mức độ:** `Senior`

Message attributes là các cặp khóa-giá trị metadata được đính kèm với tin nhắn, tách biệt với payload. Chúng cho phép lọc tin nhắn ở phía subscription mà không cần phân tích phần thân, định tuyến đến các logic xử lý khác nhau và mang thông tin theo ngữ cảnh như loại sự kiện hoặc nguồn.

### #465. Làm thế nào để cấu hình filter trên subscription Pub/Sub?
**Mức độ:** `Senior`

Subscription filter cho phép chỉ nhận các tin nhắn khớp với một biểu thức dựa trên attributes. Cú pháp sử dụng so sánh trên attributes của tin nhắn. Chỉ những tin nhắn vượt qua bộ lọc mới được gửi, những tin nhắn khác được tự động xác nhận và không tính phí cho subscription.

### #466. Sự khác biệt giữa nack và modifyAckDeadline trong Pub/Sub là gì?
**Mức độ:** `Senior`

nack (negative acknowledgement) báo hiệu rõ ràng rằng tin nhắn không thể được xử lý và yêu cầu redelivery ngay lập tức. modifyAckDeadline kéo dài thời hạn acknowledgement mà không cần nack hoặc ack, cho phép tiếp tục xử lý mà không cần redelivery. Sử dụng modifyAckDeadline khi xử lý mất nhiều thời gian hơn dự kiến.

### #467. Làm thế nào để sử dụng tính năng seek trong Pub/Sub?
**Mức độ:** `Senior`

Tính năng seek cho phép định vị lại subscription tại một điểm trong thời gian (timestamp) hoặc tại một snapshot. Điều này cho phép phát lại các tin nhắn lịch sử để xử lý lại, hoặc bỏ qua một backlog các tin nhắn có vấn đề. Seek yêu cầu message retention được cấu hình trên subscription để truy cập các tin nhắn quá khứ.

### #468. Mẫu kiến trúc nào nên được sử dụng để tiêu thụ các tin nhắn Pub/Sub song song trong khi đảm bảo thứ tự cho từng thực thể?
**Mức độ:** `Senior`

Sử dụng ordering key với định danh thực thể (vd: user_id, order_id) cho phép xử lý nhiều thực thể song song trong khi đảm bảo thứ tự thời gian của tin nhắn cho mỗi thực thể. Tin nhắn với các ordering key khác nhau có thể được xử lý đồng thời, tối đa hóa throughput.

### #469. Tại sao Kafka thường được ưa chuộng hơn Pub/Sub cho các trường hợp sử dụng yêu cầu replay tin nhắn?
**Mức độ:** `Senior`

Kafka lưu giữ tin nhắn trong một log bất biến với retention có thể cấu hình độc lập với việc tiêu thụ, cho phép replay gốc bằng cách định vị lại offset của consumer. Trong Pub/Sub, replay yêu cầu cấu hình rõ ràng message retention và sử dụng seek, với thời gian tối đa là 31 ngày.

### #470. Làm thế nào để triển khai mẫu fan-out với Pub/Sub để phân phối tin nhắn đến nhiều dịch vụ độc lập?
**Mức độ:** `Senior`

Mẫu fan-out được triển khai bằng cách tạo một subscription riêng biệt cho mỗi dịch vụ tiêu thụ trên cùng một topic. Mỗi subscription nhận một bản sao độc lập của mỗi tin nhắn được công bố, cho phép xử lý song song mà không có sự can thiệp. Subscriber có thể phát triển độc lập mà không sửa đổi publisher hoặc các subscriber khác.
