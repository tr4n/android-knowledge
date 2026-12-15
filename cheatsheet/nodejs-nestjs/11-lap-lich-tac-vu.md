# 11. Lập lịch tác vụ

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 15
- **Phân bố mức độ:** Junior: 15 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#214** (`Junior`) — Gói npm chính thức nào được NestJS sử dụng để quản lý các tác vụ được lập lịch?
- **#215** (`Junior`) — Làm thế nào để bật module lập lịch trong một ứng dụng NestJS?
- **#216** (`Junior`) — Cú pháp cron nào cho phép thực thi một tác vụ mỗi ngày vào lúc nửa đêm?
- **#217** (`Junior`) — Làm thế nào để tạo một cron job chạy mỗi 5 phút trong NestJS?
- **#218** (`Junior`) — Lợi ích của việc sử dụng CronExpression.EVERY_HOUR thay vì '0 * * * *' là gì?
- **#219** (`Junior`) — Sự khác biệt giữa @Cron và @Interval khi lập lịch một tác vụ là gì?
- **#220** (`Junior`) — Decorator @Timeout làm gì trong NestJS?
- **#221** (`Junior`) — Làm thế nào để tạo một cron job động có thể được lập lịch khi chạy?
- **#222** (`Junior`) — Làm thế nào để dừng một cron job động được tạo bằng SchedulerRegistry?
- **#223** (`Junior`) — Làm thế nào để chỉ định múi giờ cho một cron job trong NestJS?
- **#224** (`Junior`) — Cách thực hành tốt nhất để xử lý lỗi trong một tác vụ được lập lịch là gì?
- **#225** (`Junior`) — Vấn đề gì có thể xảy ra với các tác vụ được lập lịch trong một môi trường phân tán với nhiều instance ứng dụng?
- **#226** (`Junior`) — Giải pháp được khuyến nghị để tránh việc thực thi trùng lặp các tác vụ được lập lịch trong một cluster là gì?
- **#227** (`Junior`) — @Timeout được khuyến nghị sử dụng cho tác vụ nào khi ứng dụng khởi động?
- **#228** (`Junior`) — Làm thế nào để xác minh rằng một cron job đang chạy đúng trong môi trường production?

---

## Câu hỏi & Câu trả lời nhanh

### #214. Gói npm chính thức nào được NestJS sử dụng để quản lý các tác vụ được lập lịch?
**Mức độ:** `Junior`

@nestjs/schedule là gói chính thức được tích hợp với NestJS để quản lý cron jobs, intervals và timeouts. Nó dựa trên gói node-cron ở bên dưới. Cài đặt gói này cho phép sử dụng các decorator @Cron, @Interval và @Timeout trong các provider.

### #215. Làm thế nào để bật module lập lịch trong một ứng dụng NestJS?
**Mức độ:** `Junior`

Việc import ScheduleModule.forRoot() trong module gốc của ứng dụng sẽ bật hệ thống lập lịch. Phương thức này khởi tạo scheduler và cho phép sử dụng các decorator tác vụ được lập lịch trong toàn bộ ứng dụng. Nếu không import, các tác vụ được lập lịch sẽ không chạy.

### #216. Cú pháp cron nào cho phép thực thi một tác vụ mỗi ngày vào lúc nửa đêm?
**Mức độ:** `Junior`

Cú pháp cron '0 0 * * *' có nghĩa là: phút 0, giờ 0, mọi ngày trong tháng, mọi tháng, mọi ngày trong tuần. Đây là biểu thức tiêu chuẩn để lập lịch một tác vụ hằng ngày vào lúc nửa đêm. Định dạng cron tuân theo thứ tự: phút giờ ngày tháng ngày-trong-tuần.

### #217. Làm thế nào để tạo một cron job chạy mỗi 5 phút trong NestJS?
**Mức độ:** `Junior`

Decorator @Cron('*/5 * * * *') tạo một tác vụ chạy mỗi 5 phút. Biểu thức */5 ở trường đầu tiên có nghĩa là 'mỗi 5 phút'. Decorator phải được đặt trên một phương thức của một provider hoặc service đã đăng ký trong module.

### #218. Lợi ích của việc sử dụng CronExpression.EVERY_HOUR thay vì '0 * * * *' là gì?
**Mức độ:** `Junior`

CronExpression cung cấp các hằng số được định nghĩa sẵn giúp cải thiện khả năng đọc code và giảm lỗi cú pháp. Các enum này tự mô tả và tránh nhầm lẫn với cú pháp cron. Sử dụng EVERY_HOUR làm cho code dễ bảo trì hơn so với một chuỗi khó hiểu.

### #219. Sự khác biệt giữa @Cron và @Interval khi lập lịch một tác vụ là gì?
**Mức độ:** `Junior`

@Cron sử dụng cú pháp cron để lập lịch vào các thời điểm cụ thể (ví dụ: mỗi ngày lúc 2 giờ sáng), trong khi @Interval thực thi một tác vụ theo các khoảng thời gian đều đặn tính bằng mili giây (ví dụ: mỗi 10 giây). @Interval đơn giản hơn cho các lần lặp đều đặn, @Cron cung cấp nhiều linh hoạt hơn cho các lịch phức tạp.

### #220. Decorator @Timeout làm gì trong NestJS?
**Mức độ:** `Junior`

@Timeout thực thi một phương thức một lần sau một độ trễ được chỉ định bằng mili giây. Không giống @Interval lặp lại, @Timeout chỉ chạy một lần sau khi ứng dụng khởi động. Sử dụng @Timeout(5000) sẽ kích hoạt tác vụ 5 giây sau khi khởi tạo.

### #221. Làm thế nào để tạo một cron job động có thể được lập lịch khi chạy?
**Mức độ:** `Junior`

Việc inject SchedulerRegistry cho phép tạo các tác vụ động thông qua addCronJob hoặc addInterval. Không giống các decorator tĩnh, cách tiếp cận này cho phép lập lịch các tác vụ dựa trên dữ liệu trong cơ sở dữ liệu hoặc cấu hình của người dùng. SchedulerRegistry cũng cung cấp các phương thức để liệt kê, xóa hoặc sửa đổi các tác vụ được lập lịch.

### #222. Làm thế nào để dừng một cron job động được tạo bằng SchedulerRegistry?
**Mức độ:** `Junior`

Phương thức deleteCronJob(name) của SchedulerRegistry xóa và dừng vĩnh viễn một cron job được xác định bằng tên của nó. Việc quản lý tốt tên các tác vụ là quan trọng để có thể thao tác với chúng. Một giải pháp thay thế là getCronJob(name).stop() dừng tạm thời mà không xóa.

### #223. Làm thế nào để chỉ định múi giờ cho một cron job trong NestJS?
**Mức độ:** `Junior`

Việc truyền một đối tượng có cronTime và timeZone vào decorator @Cron cho phép định nghĩa múi giờ. Ví dụ @Cron({ cronTime: '0 0 * * *', timeZone: 'Europe/Paris' }) thực thi tác vụ vào lúc nửa đêm theo giờ Paris. Nếu không chỉ định, máy chủ sử dụng múi giờ cục bộ của nó theo mặc định.

### #224. Cách thực hành tốt nhất để xử lý lỗi trong một tác vụ được lập lịch là gì?
**Mức độ:** `Junior`

Việc bao bọc code bằng try-catch và ghi log lỗi ngăn các ngoại lệ làm dừng scheduler. Các lỗi không được xử lý trong các tác vụ được lập lịch có thể gây ra các lỗi âm thầm. Sử dụng một logger như Winston hoặc Pino cho phép theo dõi các lỗi và cảnh báo về các vấn đề lặp lại.

### #225. Vấn đề gì có thể xảy ra với các tác vụ được lập lịch trong một môi trường phân tán với nhiều instance ứng dụng?
**Mức độ:** `Junior`

Các tác vụ thực thi đồng thời trên mỗi instance, điều này có thể gây ra trùng lặp hoặc xung đột. Ví dụ, một cron job gửi email sẽ chạy 3 lần nếu có 3 instance đang chạy. Để ngăn chặn điều này, hãy sử dụng một hệ thống khóa phân tán (Redis) hoặc một giải pháp như Bull để tập trung hóa các tác vụ.

### #226. Giải pháp được khuyến nghị để tránh việc thực thi trùng lặp các tác vụ được lập lịch trong một cluster là gì?
**Mức độ:** `Junior`

Sử dụng Bull với Redis để tập trung hóa các tác vụ được lập lịch đảm bảo chỉ một instance thực thi mỗi job. Bull tự động xử lý việc phân phối tác vụ và khóa. Giải pháp thay thế: triển khai một hệ thống khóa phân tán với Redis (SET NX) hoặc sử dụng các giải pháp như Redlock.

### #227. @Timeout được khuyến nghị sử dụng cho tác vụ nào khi ứng dụng khởi động?
**Mức độ:** `Junior`

@Timeout lý tưởng cho các tác vụ khởi tạo cần chạy một lần sau khi khởi động, chẳng hạn như tải trước một cache, dọn dẹp dữ liệu tạm thời, hoặc kiểm tra kết nối đến các dịch vụ bên ngoài. Không giống onModuleInit, @Timeout cho phép trì hoãn việc thực thi một chút để ứng dụng ổn định.

### #228. Làm thế nào để xác minh rằng một cron job đang chạy đúng trong môi trường production?
**Mức độ:** `Junior`

Việc thêm các log có cấu trúc vào đầu và cuối mỗi tác vụ cho phép theo dõi các lần thực thi trong các công cụ giám sát. Ghi lại timestamp, thời lượng thực thi và trạng thái (thành công/thất bại) giúp việc debug. Các công cụ như Winston, Pino hoặc các giải pháp APM (Datadog, New Relic) cho phép cảnh báo khi không thực thi.
