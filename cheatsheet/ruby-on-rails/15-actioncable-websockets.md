# 15. ActionCable & WebSockets

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#307** (`Mid-level`) — ActionCable trong Ruby on Rails là gì?
- **#308** (`Mid-level`) — File cấu hình nào định nghĩa adapter mà ActionCable dùng cho pub/sub?
- **#309** (`Mid-level`) — Các channel ActionCable phía server thường được đặt trong thư mục nào?
- **#310** (`Mid-level`) — Nên dùng phương thức nào trong một channel để đăng ký vào một luồng tin nhắn được xác định bằng một chuỗi?
- **#311** (`Mid-level`) — Sự khác biệt giữa stream_from và stream_for trong ActionCable là gì?
- **#312** (`Mid-level`) — Làm thế nào để broadcast một tin nhắn đến tất cả người đăng ký của một luồng từ bất kỳ đâu trong ứng dụng Rails?
- **#313** (`Mid-level`) — Vai trò của lớp ApplicationCable::Connection là gì?
- **#314** (`Mid-level`) — Làm thế nào để từ chối một kết nối WebSocket không được phép trong ApplicationCable::Connection?
- **#315** (`Mid-level`) — Hai callback chính được định nghĩa trong một channel ActionCable là gì?
- **#316** (`Mid-level`) — Làm thế nào để định nghĩa một action tùy chỉnh mà client có thể gọi trong một channel ActionCable?
- **#317** (`Mid-level`) — Adapter nào được khuyến nghị cho ActionCable trong môi trường production nhiều server?
- **#318** (`Mid-level`) — Làm thế nào để truy cập các tham số được truyền khi đăng ký vào một channel ở phía server?
- **#319** (`Mid-level`) — Làm thế nào để gửi tin nhắn chỉ đến kết nối hiện tại từ một channel (không broadcast)?
- **#320** (`Mid-level`) — Làm thế nào để tạo một channel ActionCable bằng generator của Rails?
- **#321** (`Mid-level`) — Làm thế nào để test một channel ActionCable bằng RSpec hoặc Minitest?
- **#322** (`Mid-level`) — Endpoint mặc định cho các kết nối WebSocket của ActionCable là gì?
- **#323** (`Mid-level`) — Làm thế nào để cấu hình các origin được phép cho các kết nối ActionCable trong production?
- **#324** (`Mid-level`) — Làm thế nào để broadcast một tin nhắn từ một job ActiveJob đến một channel ActionCable?

---

## Câu hỏi & Câu trả lời nhanh

### #307. ActionCable trong Ruby on Rails là gì?
**Mức độ:** `Mid-level`

ActionCable là một framework tích hợp sẵn trong Rails cho phép triển khai các tính năng thời gian thực thông qua WebSockets. Nó cung cấp một lớp trừu tượng phía server bằng Ruby và phía client bằng JavaScript để thiết lập các kết nối hai chiều bền vững giữa trình duyệt và server. ActionCable tích hợp tự nhiên với phần còn lại của ứng dụng Rails, cho phép truy cập vào models và các thành phần khác.

### #308. File cấu hình nào định nghĩa adapter mà ActionCable dùng cho pub/sub?
**Mức độ:** `Mid-level`

File cable.yml nằm trong config/ định nghĩa adapter pub/sub mà ActionCable sử dụng. File này chỉ định các adapter khác nhau theo từng môi trường: async cho development (trong bộ nhớ, một tiến trình), redis hoặc postgresql cho production (cho phép giao tiếp giữa nhiều tiến trình/server). Cấu hình thường bao gồm URL của server Redis và channel cần sử dụng.

### #309. Các channel ActionCable phía server thường được đặt trong thư mục nào?
**Mức độ:** `Mid-level`

Các channel ActionCable phía server được đặt trong app/channels/. Thư mục này chứa ApplicationCable::Connection (quản lý kết nối và xác thực) và ApplicationCable::Channel (lớp cơ sở cho tất cả các channel). Các channel tùy chỉnh kế thừa từ ApplicationCable::Channel và định nghĩa logic nghiệp vụ cho từng loại giao tiếp thời gian thực.

### #310. Nên dùng phương thức nào trong một channel để đăng ký vào một luồng tin nhắn được xác định bằng một chuỗi?
**Mức độ:** `Mid-level`

Phương thức stream_from đăng ký vào một luồng tin nhắn được xác định bằng một chuỗi (ví dụ: 'chat_room_42'). Phương thức này được gọi trong callback subscribed của channel. Tất cả tin nhắn được broadcast tới luồng này sẽ tự động được truyền đến các client đã đăng ký. Đối với các luồng gắn với một model, nên dùng stream_for vì nó tự động tạo tên luồng duy nhất dựa trên model.

### #311. Sự khác biệt giữa stream_from và stream_for trong ActionCable là gì?
**Mức độ:** `Mid-level`

stream_from nhận một chuỗi tùy ý làm tên luồng (ví dụ: 'notifications_user_42'). stream_for nhận một đối tượng model và tự động tạo tên luồng duy nhất dựa trên GlobalID của model (ví dụ: ChatRoom.find(1) trở thành 'chat_rooms:Z2lkOi8v...'). stream_for an toàn và dễ bảo trì hơn vì tên luồng nhất quán và không phụ thuộc vào quy ước đặt tên thủ công.

### #312. Làm thế nào để broadcast một tin nhắn đến tất cả người đăng ký của một luồng từ bất kỳ đâu trong ứng dụng Rails?
**Mức độ:** `Mid-level`

ActionCable.server.broadcast gửi tin nhắn đến tất cả người đăng ký của một luồng từ bất kỳ đâu trong ứng dụng (controller, model, job, v.v.). Tham số đầu tiên là tên luồng, tham số thứ hai là một hash sẽ được serialize thành JSON. Để broadcast tới một luồng dựa trên model, dùng ChatRoomChannel.broadcast_to(room, message), nó tự động xử lý việc đặt tên luồng.

### #313. Vai trò của lớp ApplicationCable::Connection là gì?
**Mức độ:** `Mid-level`

ApplicationCable::Connection chịu trách nhiệm xác thực và nhận diện các kết nối WebSocket. Nó định nghĩa phương thức connect được gọi khi mỗi kết nối được thiết lập. Đây là nơi danh tính người dùng được xác minh (qua cookies, token) và các kết nối không được phép bị từ chối. Thuộc tính identified_by định nghĩa định danh duy nhất của kết nối (thường là current_user).

### #314. Làm thế nào để từ chối một kết nối WebSocket không được phép trong ApplicationCable::Connection?
**Mức độ:** `Mid-level`

Để từ chối một kết nối WebSocket không được phép, hãy gọi reject_unauthorized_connection trong phương thức connect. Phương thức này đóng kết nối WebSocket ngay lập tức và ngăn việc thiết lập phiên. Nó thường được gọi khi người dùng chưa được xác thực hoặc thiếu quyền cần thiết. Khi đó client nhận được một lỗi kết nối có thể xử lý ở phía JavaScript.

### #315. Hai callback chính được định nghĩa trong một channel ActionCable là gì?
**Mức độ:** `Mid-level`

Hai callback chính của một channel là subscribed và unsubscribed. subscribed được gọi khi một client đăng ký vào channel (thường để thiết lập các luồng qua stream_from hoặc stream_for). unsubscribed được gọi khi client ngắt kết nối hoặc hủy đăng ký (để dọn dẹp tài nguyên, cập nhật bộ đếm hiện diện, v.v.).

### #316. Làm thế nào để định nghĩa một action tùy chỉnh mà client có thể gọi trong một channel ActionCable?
**Mức độ:** `Mid-level`

Để định nghĩa một action tùy chỉnh trong một channel, chỉ cần tạo một phương thức public trong lớp channel. Sau đó client JavaScript có thể gọi action này qua channel.perform('action_name', data). Dữ liệu do client gửi được truyền làm đối số cho phương thức. Ví dụ, một phương thức speak(data) có thể được gọi ở phía client với channel.perform('speak', { message: 'Hello' }).

### #317. Adapter nào được khuyến nghị cho ActionCable trong môi trường production nhiều server?
**Mức độ:** `Mid-level`

Adapter Redis được khuyến nghị cho môi trường production nhiều server vì nó cho phép giao tiếp giữa các instance khác nhau của ứng dụng. Redis hoạt động như một message broker tập trung: khi một server broadcast một tin nhắn, Redis phân phối nó đến tất cả các server, sau đó các server truyền nó tới các client đang kết nối. PostgreSQL cũng có thể được dùng qua LISTEN/NOTIFY, nhưng Redis có hiệu năng tốt hơn cho trường hợp này.

### #318. Làm thế nào để truy cập các tham số được truyền khi đăng ký vào một channel ở phía server?
**Mức độ:** `Mid-level`

Các tham số được truyền khi đăng ký có thể truy cập qua hash params trong channel. Ví dụ, nếu client đăng ký bằng createSubscription({ channel: 'ChatChannel', room_id: 42 }), server có thể truy cập room_id qua params[:room_id]. Các tham số này có sẵn trong tất cả các phương thức của channel (subscribed, action tùy chỉnh, v.v.) và cho phép tùy chỉnh hành vi theo ngữ cảnh.

### #319. Làm thế nào để gửi tin nhắn chỉ đến kết nối hiện tại từ một channel (không broadcast)?
**Mức độ:** `Mid-level`

Phương thức transmit gửi tin nhắn chỉ đến kết nối hiện tại, mà không broadcast nó tới những người đăng ký khác của luồng. Điều này hữu ích để gửi xác nhận, lỗi tùy chỉnh hoặc dữ liệu riêng cho từng client. Ví dụ, sau khi một người dùng gửi tin nhắn, bạn có thể xác nhận đã nhận qua transmit({ status: 'received' }) trước khi broadcast tin nhắn đến những người khác.

### #320. Làm thế nào để tạo một channel ActionCable bằng generator của Rails?
**Mức độ:** `Mid-level`

Lệnh rails generate channel ChannelName tạo các file cần thiết cho một channel mới. Nó tạo file Ruby phía server trong app/channels/ (ví dụ: chat_channel.rb) và file JavaScript phía client trong app/javascript/channels/ (ví dụ: chat_channel.js). Bạn cũng có thể chỉ định các action để tạo: rails generate channel Chat speak sẽ tạo một phương thức speak trong channel.

### #321. Làm thế nào để test một channel ActionCable bằng RSpec hoặc Minitest?
**Mức độ:** `Mid-level`

Rails cung cấp ActionCable::Channel::TestCase để test các channel. Lớp này cung cấp các helper như subscribe (để mô phỏng việc đăng ký), perform (để gọi action) và các assertion như assert_has_stream, assert_broadcast_on. Với RSpec, dùng các matcher have_stream_from và have_broadcasted_to. Các test kiểm tra rằng các luồng được cấu hình đúng và tin nhắn được broadcast như mong đợi.

### #322. Endpoint mặc định cho các kết nối WebSocket của ActionCable là gì?
**Mức độ:** `Mid-level`

Endpoint mặc định cho ActionCable là /cable. Nó được cấu hình trong config/routes.rb qua mount ActionCable.server => '/cable'. Client JavaScript kết nối đến đường dẫn này qua WebSocket (ws:// hoặc wss:// cho HTTPS). Trong production, điều quan trọng là cấu hình đúng web server (Nginx, Apache) để proxy các kết nối WebSocket đến endpoint này.

### #323. Làm thế nào để cấu hình các origin được phép cho các kết nối ActionCable trong production?
**Mức độ:** `Mid-level`

Các origin được phép được cấu hình qua config.action_cable.allowed_request_origins trong môi trường production. Tùy chọn này nhận một mảng các URL hoặc một biểu thức chính quy. Ví dụ: config.action_cable.allowed_request_origins = ['https://example.com', /https:\/\/.*\.example\.com/]. Nếu không có cấu hình này, ActionCable từ chối các kết nối cross-origin trong production vì lý do bảo mật.

### #324. Làm thế nào để broadcast một tin nhắn từ một job ActiveJob đến một channel ActionCable?
**Mức độ:** `Mid-level`

Từ một job ActiveJob, dùng ActionCable.server.broadcast hoặc ChannelName.broadcast_to để gửi tin nhắn. Cách tiếp cận này phổ biến cho các tác vụ chạy lâu: job xử lý dữ liệu ở nền rồi thông báo cho client theo thời gian thực qua ActionCable. Ví dụ, sau khi tạo một báo cáo, job có thể broadcast { status: 'completed', url: report_url } để client hiển thị kết quả mà không cần tải lại trang.
