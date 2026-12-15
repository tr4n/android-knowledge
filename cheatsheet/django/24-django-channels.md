# 24. Django Channels

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#499** (`Senior`) — Django Channels là gì?
- **#500** (`Senior`) — Sự khác biệt chính giữa WSGI và ASGI là gì?
- **#501** (`Senior`) — Consumer trong Django Channels là gì?
- **#502** (`Senior`) — Phương thức nào của Consumer được gọi khi một kết nối WebSocket được thiết lập?
- **#503** (`Senior`) — Scope trong Django Channels là gì?
- **#504** (`Senior`) — Vai trò của ProtocolTypeRouter trong Django Channels là gì?
- **#505** (`Senior`) — Channel Layer trong Django Channels là gì?
- **#506** (`Senior`) — Làm thế nào để cấu hình Redis làm backend Channel Layer trong settings.py?
- **#507** (`Senior`) — Sự khác biệt giữa WebsocketConsumer và AsyncWebsocketConsumer là gì?
- **#508** (`Senior`) — Làm thế nào để gửi tin nhắn đến tất cả thành viên của một nhóm bằng Channel Layer?
- **#509** (`Senior`) — Làm thế nào để thêm một Consumer vào một nhóm trong phương thức connect()?
- **#510** (`Senior`) — Vai trò của AuthMiddlewareStack trong Django Channels là gì?
- **#511** (`Senior`) — Làm thế nào để truy cập người dùng đã xác thực trong một Consumer của Django Channels?
- **#512** (`Senior`) — Vai trò của AllowedHostsOriginValidator trong Django Channels là gì?
- **#513** (`Senior`) — Làm thế nào để định nghĩa các route WebSocket trong Django Channels?
- **#514** (`Senior`) — Tại sao dùng database_sync_to_async với Django ORM trong một AsyncWebsocketConsumer?
- **#515** (`Senior`) — Trường 'type' hoạt động như thế nào trong các tin nhắn group_send()?
- **#516** (`Senior`) — Sự khác biệt giữa self.channel_name và tên nhóm là gì?
- **#517** (`Senior`) — Làm thế nào để trích xuất tham số URL trong một Consumer của Django Channels?
- **#518** (`Senior`) — Làm thế nào để rời khỏi nhóm một cách đúng đắn khi một Consumer ngắt kết nối?
- **#519** (`Senior`) — Làm thế nào để gửi dữ liệu JSON qua WebSocket trong một Consumer?
- **#520** (`Senior`) — Nên dùng máy chủ ASGI nào để triển khai Django Channels trong môi trường production?
- **#521** (`Senior`) — Làm thế nào để triển khai xác thực tùy chỉnh cho các kết nối WebSocket?
- **#522** (`Senior`) — Làm thế nào để gửi tin nhắn WebSocket từ một view Django thông thường hoặc một task Celery?

---

## Câu hỏi & Câu trả lời nhanh

### #499. Django Channels là gì?
**Mức độ:** `Senior`

Django Channels là một extension bổ sung hỗ trợ các giao thức bất đồng bộ cho Django, cho phép sử dụng WebSockets, HTTP2 và các giao thức không phải HTTP khác. Nó mở rộng mô hình request-response đồng bộ của Django bằng cách dùng ASGI (Asynchronous Server Gateway Interface) thay vì WSGI, cho phép các tính năng thời gian thực như chat hoặc push notification.

### #500. Sự khác biệt chính giữa WSGI và ASGI là gì?
**Mức độ:** `Senior`

WSGI (Web Server Gateway Interface) là đồng bộ và chỉ xử lý một yêu cầu tại một thời điểm cho mỗi worker, trong khi ASGI (Asynchronous Server Gateway Interface) hỗ trợ các thao tác bất đồng bộ và kết nối liên tục như WebSockets. ASGI có thể xử lý nhiều kết nối đồng thời mà không bị chặn, điều này rất quan trọng đối với các ứng dụng thời gian thực.

### #501. Consumer trong Django Channels là gì?
**Mức độ:** `Senior`

Consumer là tương đương của một view Django cho các kết nối bất đồng bộ. Nó xử lý toàn bộ vòng đời của một kết nối WebSocket: kết nối, nhận tin nhắn, gửi phản hồi và ngắt kết nối. Consumer có thể là đồng bộ (WebsocketConsumer) hoặc bất đồng bộ (AsyncWebsocketConsumer) và cho phép cấu trúc logic nghiệp vụ cho từng loại kết nối.

### #502. Phương thức nào của Consumer được gọi khi một kết nối WebSocket được thiết lập?
**Mức độ:** `Senior`

Phương thức connect() được gọi tự động khi một client cố gắng thiết lập kết nối WebSocket. Trong phương thức này, bạn có thể chấp nhận kết nối bằng self.accept(), từ chối bằng self.close(), tham gia các nhóm channel layer, hoặc thực hiện kiểm tra xác thực. Đây là điểm vào của vòng đời kết nối WebSocket.

### #503. Scope trong Django Channels là gì?
**Mức độ:** `Senior`

scope là một dictionary chứa tất cả thông tin về kết nối hiện tại: loại giao thức, URL, header, người dùng đã xác thực, phiên, query string, v.v. Nó tương tự đối tượng request của Django nhưng tồn tại trong suốt thời gian kết nối WebSocket. Nó được truy cập qua self.scope trong Consumer để lấy thông tin như người dùng hoặc tham số URL.

### #504. Vai trò của ProtocolTypeRouter trong Django Channels là gì?
**Mức độ:** `Senior`

ProtocolTypeRouter là router ASGI chính, định tuyến các kết nối đến tới các handler khác nhau dựa trên loại giao thức. Nó cho phép định nghĩa các handler khác nhau cho HTTP (đến Django ASGI) và WebSocket (đến các Consumer). Đây là điểm vào của ứng dụng ASGI, tách biệt lưu lượng HTTP thông thường khỏi các kết nối WebSocket.

### #505. Channel Layer trong Django Channels là gì?
**Mức độ:** `Senior`

Channel Layer là một lớp giao tiếp cho phép các instance ứng dụng khác nhau giao tiếp với nhau. Nó thường sử dụng Redis làm backend và cho phép gửi tin nhắn giữa các Consumer, đặc biệt cho chức năng broadcast. Tin nhắn được gửi đến các channel riêng lẻ hoặc nhóm channel để giao tiếp thời gian thực.

### #506. Làm thế nào để cấu hình Redis làm backend Channel Layer trong settings.py?
**Mức độ:** `Senior`

Cấu hình Redis Channel Layer được thực hiện trong CHANNEL_LAYERS với backend channels_redis.core.RedisChannelLayer. CONFIG chứa danh sách các host Redis dưới dạng tuple (host, port). Cấu hình này cho phép các instance ứng dụng khác nhau giao tiếp qua Redis để broadcast tin nhắn thời gian thực.

### #507. Sự khác biệt giữa WebsocketConsumer và AsyncWebsocketConsumer là gì?
**Mức độ:** `Senior`

WebsocketConsumer là đồng bộ và chạy trong thread pool, cho phép sử dụng mã Django đồng bộ trực tiếp (như ORM). AsyncWebsocketConsumer dùng async/await và chạy trong vòng lặp sự kiện asyncio, mang lại hiệu năng tốt hơn cho các thao tác I/O nhưng cần database_sync_to_async cho ORM Django vốn vẫn đồng bộ.

### #508. Làm thế nào để gửi tin nhắn đến tất cả thành viên của một nhóm bằng Channel Layer?
**Mức độ:** `Senior`

Để gửi tin nhắn đến một nhóm, dùng channel_layer.group_send() với tên nhóm và một dictionary bắt buộc phải chứa khóa 'type' xác định phương thức Consumer nào sẽ được gọi. Trong Consumer đồng bộ, lời gọi phải được bọc bằng async_to_sync(). type dùng dấu chấm, được chuyển thành dấu gạch dưới cho tên phương thức.

### #509. Làm thế nào để thêm một Consumer vào một nhóm trong phương thức connect()?
**Mức độ:** `Senior`

Để thêm một Consumer vào nhóm, dùng channel_layer.group_add() với tên nhóm và self.channel_name (định danh duy nhất của channel của Consumer này). Trong Consumer đồng bộ, bọc bằng async_to_sync(). Điều này cho phép nhận tin nhắn gửi đến nhóm qua group_send() và triển khai các tính năng như phòng chat.

### #510. Vai trò của AuthMiddlewareStack trong Django Channels là gì?
**Mức độ:** `Senior`

AuthMiddlewareStack kết hợp nhiều middleware (SessionMiddleware, CookieMiddleware, AuthMiddleware) để xác thực các kết nối WebSocket. Nó điền vào self.scope['user'] với người dùng Django đã xác thực bằng cookie phiên. Điều này cho phép truy cập người dùng trong Consumer giống như trong các view Django thông thường.

### #511. Làm thế nào để truy cập người dùng đã xác thực trong một Consumer của Django Channels?
**Mức độ:** `Senior`

Người dùng đã xác thực có thể truy cập qua self.scope['user'] sau khi cấu hình AuthMiddlewareStack trong routing. Đối tượng này giống hệt request.user của Django và có thể là người dùng đã xác thực hoặc AnonymousUser. Nó có sẵn trong tất cả các phương thức Consumer (connect, receive, disconnect) trong suốt thời gian kết nối.

### #512. Vai trò của AllowedHostsOriginValidator trong Django Channels là gì?
**Mức độ:** `Senior`

AllowedHostsOriginValidator là một middleware bảo mật xác minh rằng origin của các kết nối WebSocket khớp với các host được phép trong ALLOWED_HOSTS của Django. Nó bảo vệ chống lại các cuộc tấn công Cross-Site WebSocket Hijacking bằng cách từ chối các kết nối từ origin không được phép. Nó nên bọc AuthMiddlewareStack trong cấu hình routing.

### #513. Làm thế nào để định nghĩa các route WebSocket trong Django Channels?
**Mức độ:** `Senior`

Các route WebSocket được định nghĩa trong tệp routing.py bằng URLRouter với các pattern re_path hoặc path. Mỗi pattern ánh xạ một regex URL tới một Consumer thông qua phương thức .as_asgi() của nó. Các route này sau đó được tích hợp vào ProtocolTypeRouter dưới khóa 'websocket'. Các pattern hỗ trợ bắt nhóm để trích xuất tham số URL.

### #514. Tại sao dùng database_sync_to_async với Django ORM trong một AsyncWebsocketConsumer?
**Mức độ:** `Senior`

ORM của Django là đồng bộ và sẽ chặn vòng lặp sự kiện asyncio nếu được gọi trực tiếp trong một Consumer async. database_sync_to_async thực thi mã ORM trong một thread pool riêng và trả về một coroutine có thể await. Nó cũng đảm bảo quản lý kết nối cơ sở dữ liệu đúng cách bằng cách đóng chúng sau mỗi lần gọi.

### #515. Trường 'type' hoạt động như thế nào trong các tin nhắn group_send()?
**Mức độ:** `Senior`

Trường 'type' trong tin nhắn group_send() xác định phương thức Consumer nào sẽ được gọi để xử lý tin nhắn này. Dấu chấm trong type được chuyển thành dấu gạch dưới cho tên phương thức. Ví dụ, 'chat.message' sẽ gọi phương thức chat_message(self, event). event chứa toàn bộ dictionary được gửi, cho phép truyền thêm dữ liệu.

### #516. Sự khác biệt giữa self.channel_name và tên nhóm là gì?
**Mức độ:** `Senior`

self.channel_name là một định danh duy nhất được tự động gán cho mỗi instance Consumer, đại diện cho một kênh giao tiếp đơn lẻ. Một nhóm là một tập hợp channel có tên cho phép broadcast. Có thể gửi tin nhắn đến một channel_name cụ thể để giao tiếp điểm-điểm, hoặc đến một nhóm để phát tới nhiều Consumer cùng lúc.

### #517. Làm thế nào để trích xuất tham số URL trong một Consumer của Django Channels?
**Mức độ:** `Senior`

Các tham số URL được bắt bởi các nhóm regex trong routing có sẵn trong self.scope['url_route']['kwargs']. Ví dụ, với route r'^ws/chat/(?P<room_name>\w+)/$', tên room được truy cập qua self.scope['url_route']['kwargs']['room_name']. Nó tương tự kwargs trong các view Django nhưng được truy cập qua scope.

### #518. Làm thế nào để rời khỏi nhóm một cách đúng đắn khi một Consumer ngắt kết nối?
**Mức độ:** `Senior`

Trong phương thức disconnect(), dùng channel_layer.group_discard() với tên nhóm và self.channel_name để xóa Consumer khỏi nhóm. Ở chế độ đồng bộ, bọc bằng async_to_sync(). Điều này ngăn tin nhắn được gửi đến một channel không còn tồn tại và giải phóng đúng cách các tài nguyên channel layer.

### #519. Làm thế nào để gửi dữ liệu JSON qua WebSocket trong một Consumer?
**Mức độ:** `Senior`

Dùng self.send(text_data=json.dumps(data)) để tuần tự hóa và gửi dữ liệu JSON. Ngoài ra, JsonWebsocketConsumer cung cấp phương thức self.send_json(content) tự động xử lý tuần tự hóa. Ở phía nhận, json.loads(text_data) giải tuần tự hóa các tin nhắn đến. Định dạng JSON là tiêu chuẩn cho giao tiếp WebSocket thời gian thực.

### #520. Nên dùng máy chủ ASGI nào để triển khai Django Channels trong môi trường production?
**Mức độ:** `Senior`

Daphne là máy chủ ASGI tham chiếu được phát triển bởi đội ngũ Django Channels, tối ưu cho các kết nối WebSocket lâu dài. Uvicorn là một lựa chọn thay thế hiệu năng cao dựa trên uvloop. Các máy chủ này thay thế Gunicorn/uWSGI cho các ứng dụng ASGI và được đặt sau nginx hoặc một load balancer để xử lý SSL termination và proxy.

### #521. Làm thế nào để triển khai xác thực tùy chỉnh cho các kết nối WebSocket?
**Mức độ:** `Senior`

Tạo một middleware ASGI tùy chỉnh chặn kết nối và điền vào scope['user']. Middleware nhận scope, receive và send, trích xuất thông tin xác thực (token query string, header, v.v.), xác thực người dùng và thêm họ vào scope trước khi gọi ứng dụng tiếp theo. database_sync_to_async là cần thiết cho các truy vấn ORM trong middleware async.

### #522. Làm thế nào để gửi tin nhắn WebSocket từ một view Django thông thường hoặc một task Celery?
**Mức độ:** `Senior`

Dùng get_channel_layer() để lấy một instance channel layer, sau đó group_send() hoặc send() để gửi tin nhắn. Trong mã đồng bộ, bọc bằng async_to_sync(). Điều này cho phép thông báo cho các client WebSocket đang kết nối từ bất kỳ phần nào của ứng dụng, chẳng hạn sau khi tạo bản ghi trong cơ sở dữ liệu hoặc hoàn thành một task bất đồng bộ.
