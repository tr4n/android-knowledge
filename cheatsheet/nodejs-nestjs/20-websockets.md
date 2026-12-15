# 20. WebSockets

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#404** (`Mid-level`) — WebSocket Gateway trong NestJS là gì?
- **#405** (`Mid-level`) — NestJS sử dụng thư viện nào theo mặc định cho WebSockets?
- **#406** (`Mid-level`) — Làm thế nào để lắng nghe một sự kiện WebSocket trong NestJS Gateway?
- **#407** (`Mid-level`) — Phương thức lifecycle nào cho phép thực thi mã khi một client kết nối tới Gateway?
- **#408** (`Mid-level`) — Room trong Socket.io là gì?
- **#409** (`Mid-level`) — Làm thế nào để gửi tin nhắn tới tất cả client ngoại trừ người gửi trong Gateway?
- **#410** (`Mid-level`) — Namespace trong Socket.io là gì?
- **#411** (`Mid-level`) — Làm thế nào để cấu hình CORS cho một WebSocket Gateway trong NestJS?
- **#412** (`Mid-level`) — Làm thế nào để xác thực một kết nối WebSocket bằng JWT trong NestJS?
- **#413** (`Mid-level`) — Làm thế nào để gửi tin nhắn chỉ tới các client trong một room cụ thể?
- **#414** (`Mid-level`) — Lợi thế chính của Socket.io so với WebSocket gốc là gì?
- **#415** (`Mid-level`) — Làm thế nào để lấy dữ liệu được gửi bởi client trong một method @SubscribeMessage()?
- **#416** (`Mid-level`) — Làm thế nào để chia sẻ trạng thái WebSocket giữa nhiều instance của server NestJS?
- **#417** (`Mid-level`) — Làm thế nào để xác thực dữ liệu nhận được trong một sự kiện WebSocket bằng DTO?
- **#418** (`Mid-level`) — Làm thế nào để truy cập instance của Socket.io server trong một Gateway?
- **#419** (`Mid-level`) — Làm thế nào để triển khai một acknowledgement (callback) để xác nhận việc nhận một sự kiện WebSocket?
- **#420** (`Mid-level`) — Phương thức nào cho phép phát hiện việc ngắt kết nối của một client WebSocket?
- **#421** (`Mid-level`) — Làm thế nào để xử lý lỗi trong một WebSocket Gateway với NestJS?
- **#422** (`Mid-level`) — Làm thế nào để một Gateway có sẵn trong các module NestJS khác?
- **#423** (`Mid-level`) — Làm thế nào để kiểm thử một WebSocket Gateway trong NestJS bằng unit test?

---

## Câu hỏi & Câu trả lời nhanh

### #404. WebSocket Gateway trong NestJS là gì?
**Mức độ:** `Mid-level`

WebSocket Gateway là một class được trang trí bằng @WebSocketGateway() để xử lý các kết nối WebSocket và các sự kiện real-time. Nó hoạt động như một điểm vào cho giao tiếp hai chiều giữa server và client. Các gateway sử dụng Socket.io theo mặc định và cho phép xử lý các sự kiện đến và đi thông qua các decorator như @SubscribeMessage().

### #405. NestJS sử dụng thư viện nào theo mặc định cho WebSockets?
**Mức độ:** `Mid-level`

NestJS sử dụng Socket.io theo mặc định cho WebSockets. Socket.io cung cấp các tính năng nâng cao như rooms, namespaces, tự động kết nối lại và fallback sang long-polling. Có thể sử dụng ws (WebSocket gốc) bằng cách chỉ định adapter, nhưng Socket.io vẫn là lựa chọn được khuyến nghị cho hầu hết các trường hợp sử dụng.

### #406. Làm thế nào để lắng nghe một sự kiện WebSocket trong NestJS Gateway?
**Mức độ:** `Mid-level`

Để lắng nghe một sự kiện, hãy sử dụng decorator @SubscribeMessage('eventName') trên một method của Gateway. Method này tự động nhận dữ liệu được gửi từ client. Decorator xử lý việc đăng ký sự kiện và cho phép trả về phản hồi cho client hoặc broadcast tới nhiều client.

### #407. Phương thức lifecycle nào cho phép thực thi mã khi một client kết nối tới Gateway?
**Mức độ:** `Mid-level`

Phương thức handleConnection() của interface OnGatewayConnection được gọi tự động mỗi khi có kết nối client mới. Nó nhận socket của client làm tham số, cho phép truy cập thông tin kết nối, xác thực người dùng hoặc ghi log sự kiện. Phương thức này bổ trợ cho handleDisconnect() để quản lý toàn bộ vòng đời.

### #408. Room trong Socket.io là gì?
**Mức độ:** `Mid-level`

Room là một kênh ảo cho phép nhóm các socket lại với nhau để gửi tin nhắn có mục tiêu. Room cho phép broadcast chỉ tới một tập hợp con của các client đã kết nối, ví dụ tất cả người dùng trong cùng một chat hoặc cùng một phiên game. Mỗi socket có thể tham gia nhiều Room cùng lúc với socket.join(roomName).

### #409. Làm thế nào để gửi tin nhắn tới tất cả client ngoại trừ người gửi trong Gateway?
**Mức độ:** `Mid-level`

Hãy sử dụng client.broadcast.emit('eventName', data) trong đó client là socket của người gửi. Phương thức broadcast tự động loại trừ socket người gửi khỏi việc phát tin. Điều này hữu ích để thông báo cho người dùng khác về một hành động mà không gửi lại thông tin cho người đã kích hoạt nó, ví dụ trong một chat hoặc game nhiều người chơi.

### #410. Namespace trong Socket.io là gì?
**Mức độ:** `Mid-level`

Namespace là một endpoint tách biệt với cấu hình và sự kiện riêng của nó. Namespace cho phép tách biệt một cách logic các chức năng khác nhau trên cùng một server, ví dụ /chat và /notifications. Mỗi namespace có thể có middleware, room và logic xác thực riêng của nó.

### #411. Làm thế nào để cấu hình CORS cho một WebSocket Gateway trong NestJS?
**Mức độ:** `Mid-level`

Hãy truyền tùy chọn cors trong decorator @WebSocketGateway({ cors: { origin: 'http://localhost:3000' } }). Cấu hình này cho phép chỉ định origin nào có thể kết nối tới Gateway, tránh lỗi CORS khi phát triển và bảo mật các kết nối trong production. Có thể cấu hình các tùy chọn nâng cao như credentials hoặc methods.

### #412. Làm thế nào để xác thực một kết nối WebSocket bằng JWT trong NestJS?
**Mức độ:** `Mid-level`

Hãy trích xuất token JWT từ handshake (socket.handshake.auth.token hoặc headers) trong handleConnection(), sau đó xác thực nó với service xác thực. Nếu token không hợp lệ, ngắt kết nối socket bằng socket.disconnect(). Nên tạo một WsGuard có thể tái sử dụng hoặc triển khai logic trong handleConnection() để tập trung hóa bảo mật.

### #413. Làm thế nào để gửi tin nhắn chỉ tới các client trong một room cụ thể?
**Mức độ:** `Mid-level`

Hãy sử dụng this.server.to('roomName').emit('eventName', data) trong đó server là instance của Socket.io server được inject bằng @WebSocketServer(). Phương thức to() chỉ nhắm tới các socket có mặt trong room được chỉ định. Điều này cho phép broadcast thông tin theo ngữ cảnh, như tin nhắn chat nhóm hoặc cập nhật game.

### #414. Lợi thế chính của Socket.io so với WebSocket gốc là gì?
**Mức độ:** `Mid-level`

Socket.io cung cấp fallback tự động sang long-polling nếu WebSocket không được hỗ trợ hoặc bị chặn bởi proxy. Nó cũng bổ sung các tính năng như tự động kết nối lại, rooms, namespaces, acknowledgements và phát hiện ngắt kết nối. Các tính năng này đơn giản hóa đáng kể việc phát triển các ứng dụng real-time mạnh mẽ so với WebSocket gốc.

### #415. Làm thế nào để lấy dữ liệu được gửi bởi client trong một method @SubscribeMessage()?
**Mức độ:** `Mid-level`

Hãy sử dụng decorator @MessageBody() trên một tham số của method để tự động inject dữ liệu. Ví dụ @MessageBody() data: CreateMessageDto lấy payload và xác thực nó nếu một DTO được chỉ định. Cũng có thể sử dụng @ConnectedSocket() để truy cập socket client và @MessageBody('field') để trích xuất một field cụ thể.

### #416. Làm thế nào để chia sẻ trạng thái WebSocket giữa nhiều instance của server NestJS?
**Mức độ:** `Mid-level`

Hãy sử dụng một adapter Redis cho Socket.io với @nestjs/platform-socket.io. Adapter Redis đồng bộ hóa rooms, namespaces và sự kiện trên tất cả các instance của server, cho phép cân bằng tải theo chiều ngang. Không có adapter, mỗi instance sẽ có trạng thái tách biệt riêng và các client kết nối tới các instance khác nhau không thể giao tiếp.

### #417. Làm thế nào để xác thực dữ liệu nhận được trong một sự kiện WebSocket bằng DTO?
**Mức độ:** `Mid-level`

Hãy tạo một DTO với các decorator class-validator và sử dụng @MessageBody() với kiểu của DTO. NestJS tự động xác thực dữ liệu nếu ValidationPipe toàn cục được cấu hình trong main.ts. Đối với xác thực riêng cho Gateway, sử dụng @UsePipes(new ValidationPipe()) trên method hoặc class.

### #418. Làm thế nào để truy cập instance của Socket.io server trong một Gateway?
**Mức độ:** `Mid-level`

Hãy sử dụng decorator @WebSocketServer() trên một thuộc tính của class Gateway để tự động inject instance của server. Instance này cho phép phát sự kiện tới tất cả client, quản lý room và truy cập namespace. Decorator hoạt động tương tự như @InjectRepository() đối với TypeORM.

### #419. Làm thế nào để triển khai một acknowledgement (callback) để xác nhận việc nhận một sự kiện WebSocket?
**Mức độ:** `Mid-level`

Chỉ cần trả về một giá trị hoặc đối tượng từ method @SubscribeMessage(). Socket.io tự động xử lý acknowledgement và gửi giá trị được trả về tới client dưới dạng callback. Ở phía client, truyền một hàm callback làm tham số cuối cùng của emit() để nhận nó. Điều này cho phép xác nhận các thao tác quan trọng như gửi tin nhắn.

### #420. Phương thức nào cho phép phát hiện việc ngắt kết nối của một client WebSocket?
**Mức độ:** `Mid-level`

Phương thức handleDisconnect() của interface OnGatewayDisconnect được gọi tự động khi một client ngắt kết nối. Nó nhận socket đã ngắt kết nối làm tham số, cho phép dọn dẹp tài nguyên, ghi log sự kiện hoặc thông báo cho người dùng khác. Việc triển khai phương thức này rất quan trọng để tránh rò rỉ bộ nhớ do các tham chiếu socket lỗi thời.

### #421. Làm thế nào để xử lý lỗi trong một WebSocket Gateway với NestJS?
**Mức độ:** `Mid-level`

Hãy ném một WsException trong các method của Gateway. NestJS tự động bắt exception và gửi nó tới client với định dạng chuẩn hóa. Có thể tạo một exception filter tùy chỉnh với @Catch(WsException) để tùy chỉnh định dạng lỗi hoặc ghi log exception. WsException không được xử lý bởi các exception filter HTTP cổ điển.

### #422. Làm thế nào để một Gateway có sẵn trong các module NestJS khác?
**Mức độ:** `Mid-level`

Hãy khai báo Gateway trong providers của module và export nó trong mảng exports. Các module khác sau đó có thể import module này để inject và sử dụng Gateway. Điều này cho phép tập trung hóa logic WebSocket và kích hoạt sự kiện từ các phần khác của ứng dụng, như controller hoặc service.

### #423. Làm thế nào để kiểm thử một WebSocket Gateway trong NestJS bằng unit test?
**Mức độ:** `Mid-level`

Hãy tạo một module test với Test.createTestingModule(), mock các phụ thuộc và tạo một mock socket client với các thuộc tính như id, emit, join. Kiểm thử các method của Gateway bằng cách truyền socket đã mock và xác minh các lệnh gọi với expect(socket.emit).toHaveBeenCalledWith(). Đối với test e2e, sử dụng socket.io-client để thực sự kết nối tới server test.
