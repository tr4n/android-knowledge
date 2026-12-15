# 30. SignalR & Thời gian thực

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#605** (`Senior`) — Hub trong SignalR là gì?
- **#606** (`Senior`) — Làm thế nào để tạo một Hub được định kiểu mạnh (strongly-typed Hub) trong SignalR?
- **#607** (`Senior`) — Sự khác biệt giữa Clients.All và Clients.Others trong một SignalR Hub là gì?
- **#608** (`Senior`) — Làm thế nào để quản lý các nhóm trong SignalR để gửi tin nhắn đến một tập hợp con của client?
- **#609** (`Senior`) — SignalR hỗ trợ những transport nào và chúng được thương lượng theo thứ tự nào?
- **#610** (`Senior`) — Làm thế nào để xử lý kết nối lại tự động ở phía client JavaScript của SignalR?
- **#611** (`Senior`) — Làm thế nào để mở rộng SignalR với Redis backplane trong môi trường đa instance?
- **#612** (`Senior`) — Azure SignalR Service là gì và ưu điểm của nó so với Redis backplane là gì?
- **#613** (`Senior`) — Làm thế nào để triển khai xác thực trong một SignalR Hub?
- **#614** (`Senior`) — Làm thế nào để gửi một thông điệp đến một người dùng cụ thể trong SignalR?
- **#615** (`Senior`) — Điều gì xảy ra khi một client SignalR ngắt kết nối và làm thế nào để xử lý nó?
- **#616** (`Senior`) — Làm thế nào để xử lý lỗi khi gọi các phương thức Hub từ phía client?
- **#617** (`Senior`) — Vai trò của KeepAliveInterval và ClientTimeoutInterval trong SignalR là gì?
- **#618** (`Senior`) — Làm thế nào để stream dữ liệu theo thời gian thực từ server đến client với SignalR?
- **#619** (`Senior`) — Làm thế nào để xử lý streaming từ client đến server trong SignalR?
- **#620** (`Senior`) — Sự khác biệt giữa Server-Sent Events (SSE) và WebSockets trong SignalR là gì?
- **#621** (`Senior`) — Làm thế nào để triển khai thông báo trạng thái hiện diện của người dùng (online/offline) với SignalR?
- **#622** (`Senior`) — Làm thế nào để tối ưu hóa hiệu suất SignalR để hỗ trợ hàng nghìn kết nối đồng thời?
- **#623** (`Senior`) — Làm thế nào để sử dụng MessagePack thay vì JSON trong SignalR và lợi ích là gì?
- **#624** (`Senior`) — Làm thế nào để tích hợp SignalR với ASP.NET Core Identity để gửi thông báo đến những người dùng đã xác thực?
- **#625** (`Senior`) — Chiến lược tốt nhất để broadcast thông báo ở quy mô lớn với SignalR là gì?
- **#626** (`Senior`) — Làm thế nào để kiểm thử một SignalR Hub trong unit test và integration test?

---

## Câu hỏi & Câu trả lời nhanh

### #605. Hub trong SignalR là gì?
**Mức độ:** `Senior`

Hub là một lớp đóng vai trò là điểm giao tiếp trung tâm giữa máy chủ và các client đã kết nối. Nó cho phép gọi các phương thức ở phía client từ máy chủ và ngược lại. Hub tự động xử lý việc kết nối, ngắt kết nối và định tuyến tin nhắn giữa các client đã kết nối. Chúng kế thừa từ lớp Hub do SignalR cung cấp và phơi bày các phương thức công khai mà client có thể gọi.

### #606. Làm thế nào để tạo một Hub được định kiểu mạnh (strongly-typed Hub) trong SignalR?
**Mức độ:** `Senior`

Một Hub được định kiểu mạnh kế thừa từ Hub<T>, trong đó T là một interface định nghĩa các phương thức client. Điều này cung cấp IntelliSense và kiểm tra kiểu khi gọi các phương thức client thông qua Clients.All, Clients.Caller, v.v. Interface định nghĩa hợp đồng của các phương thức mà máy chủ có thể gọi trên client. Cách tiếp cận này giảm lỗi lúc chạy bằng cách phát hiện các vấn đề về kiểu tại thời điểm biên dịch.

### #607. Sự khác biệt giữa Clients.All và Clients.Others trong một SignalR Hub là gì?
**Mức độ:** `Senior`

Clients.All gửi tin nhắn đến tất cả các client đã kết nối, bao gồm cả client đã kích hoạt lệnh gọi. Clients.Others loại trừ client gọi và chỉ gửi tin nhắn đến các client đã kết nối khác. Việc sử dụng Clients.Others hữu ích cho các tình huống như phát thông báo, nơi client phát không cần nhận tin nhắn của chính mình. Clients.Caller cho phép gửi chỉ đến client gọi.

### #608. Làm thế nào để quản lý các nhóm trong SignalR để gửi tin nhắn đến một tập hợp con của client?
**Mức độ:** `Senior`

Sử dụng Groups.AddToGroupAsync(Context.ConnectionId, groupName) để thêm một client vào nhóm và Groups.RemoveFromGroupAsync để xóa nó. Sau đó, Clients.Group(groupName) cho phép gửi tin nhắn chỉ đến các client trong nhóm được chỉ định. Các nhóm được SignalR quản lý tự động trong bộ nhớ. Khi mở rộng quy mô với Redis backplane, thông tin nhóm được đồng bộ giữa các instance.

### #609. SignalR hỗ trợ những transport nào và chúng được thương lượng theo thứ tự nào?
**Mức độ:** `Senior`

SignalR hỗ trợ WebSockets, Server-Sent Events (SSE) và Long Polling. Theo mặc định, SignalR tự động thương lượng transport tốt nhất khả dụng theo thứ tự này: WebSockets (hiệu năng cao nhất), rồi đến SSE, rồi đến Long Polling (dự phòng). WebSockets cung cấp giao tiếp hai chiều full-duplex. SSE là một chiều (từ máy chủ đến client) nhưng hiệu quả hơn Long Polling. Long Polling mô phỏng thời gian thực thông qua các yêu cầu HTTP lặp lại.

### #610. Làm thế nào để xử lý kết nối lại tự động ở phía client JavaScript của SignalR?
**Mức độ:** `Senior`

Sử dụng withAutomaticReconnect() khi cấu hình HubConnectionBuilder. Phương thức này cấu hình các lần thử kết nối lại tự động với độ trễ theo cấp số nhân (mặc định 0s, 2s, 10s, 30s). Độ trễ có thể được tùy chỉnh thông qua withAutomaticReconnect([0, 1000, 5000, 10000]). Xử lý các sự kiện onreconnecting, onreconnected và onclose để hiển thị trạng thái kết nối cho người dùng. Nếu không có cấu hình này, các client bị ngắt kết nối sẽ không tự động kết nối lại.

### #611. Làm thế nào để mở rộng SignalR với Redis backplane trong môi trường đa instance?
**Mức độ:** `Senior`

Cài đặt package Microsoft.AspNetCore.SignalR.StackExchangeRedis và cấu hình AddStackExchangeRedis trong Program.cs với chuỗi kết nối Redis. Redis backplane đồng bộ hóa các thông điệp giữa tất cả các instance server, cho phép các client kết nối với các instance khác nhau giao tiếp với nhau. Nếu không có backplane, một thông điệp gửi từ một instance sẽ chỉ đến được các client kết nối với instance đó. Lựa chọn thay thế: Azure SignalR Service (backplane được quản lý).

### #612. Azure SignalR Service là gì và ưu điểm của nó so với Redis backplane là gì?
**Mức độ:** `Senior`

Azure SignalR Service là một dịch vụ được quản lý cung cấp khả năng mở rộng tự động, quản lý kết nối và đồng bộ hóa mà không cần cấu hình hạ tầng. Không giống như Redis backplane (đòi hỏi quản lý Redis, giám sát, mở rộng), Azure SignalR Service tự động xử lý các kết nối WebSocket, scale-out và dự phòng. Nó hỗ trợ lên đến hàng triệu kết nối đồng thời. Cấu hình đơn giản: thêm package và connection string. Lý tưởng cho môi trường production mà không có chi phí vận hành.

### #613. Làm thế nào để triển khai xác thực trong một SignalR Hub?
**Mức độ:** `Senior`

Thêm thuộc tính [Authorize] vào Hub hoặc các phương thức cụ thể để hạn chế quyền truy cập. Ở phía client, truyền token JWT thông qua accessTokenFactory trong khi kết nối. Hub truy cập người dùng thông qua Context.User và Context.UserIdentifier. Có thể sử dụng các policy ủy quyền ([Authorize(Policy = "AdminOnly")]). Việc xác thực phải được cấu hình trong Program.cs với AddAuthentication. SignalR sử dụng cùng hệ thống auth như ASP.NET Core.

### #614. Làm thế nào để gửi một thông điệp đến một người dùng cụ thể trong SignalR?
**Mức độ:** `Senior`

Sử dụng Clients.User(userId) để gửi một thông điệp đến tất cả các kết nối của một người dùng cụ thể. userId được xác định bởi IUserIdProvider (theo mặc định, sử dụng ClaimTypes.NameIdentifier từ JWT). Một người dùng có thể có nhiều kết nối đồng thời (đa thiết bị), Clients.User gửi đến tất cả. Đối với một kết nối duy nhất, hãy sử dụng Clients.Client(connectionId). Context.UserIdentifier trả về userId của người dùng đang kết nối hiện tại.

### #615. Điều gì xảy ra khi một client SignalR ngắt kết nối và làm thế nào để xử lý nó?
**Mức độ:** `Senior`

Ghi đè OnDisconnectedAsync(Exception exception) trong Hub để xử lý việc ngắt kết nối. Phương thức này được gọi tự động khi kết nối đóng (chủ động hoặc timeout). Cho phép dọn dẹp tài nguyên, xóa người dùng khỏi các nhóm hoặc thông báo cho các client khác. Tham số exception cho biết việc ngắt kết nối là bình thường (null) hay do lỗi. Sử dụng Context.ConnectionAborted để kiểm tra xem việc ngắt kết nối có bị hủy hay không. OnConnectedAsync là phương thức tương đương cho kết nối.

### #616. Làm thế nào để xử lý lỗi khi gọi các phương thức Hub từ phía client?
**Mức độ:** `Senior`

Ở phía client JavaScript, sử dụng try-catch với await khi gọi connection.invoke() hoặc xử lý lỗi bằng .catch(). Ở phía server, ném HubException để gửi lỗi có cấu trúc đến client. Các ngoại lệ không được xử lý trong Hub sẽ tự động được bắt và gửi đến client. Cấu hình EnableDetailedErrors trong môi trường phát triển để có stack trace đầy đủ (tắt trong môi trường production để đảm bảo bảo mật).

### #617. Vai trò của KeepAliveInterval và ClientTimeoutInterval trong SignalR là gì?
**Mức độ:** `Senior`

KeepAliveInterval (mặc định 15 giây) xác định tần suất gửi ping từ server để giữ kết nối hoạt động và phát hiện việc ngắt kết nối. ClientTimeoutInterval (mặc định 30 giây) là khoảng thời gian tối đa không có phản hồi từ client trước khi server coi kết nối là đã chết. ClientTimeoutInterval phải bằng ít nhất 2 lần KeepAliveInterval. Điều chỉnh các giá trị này để cân bằng giữa khả năng phản hồi phát hiện và chi phí mạng. Giảm xuống để phát hiện ngắt kết nối nhanh chóng.

### #618. Làm thế nào để stream dữ liệu theo thời gian thực từ server đến client với SignalR?
**Mức độ:** `Senior`

Trả về IAsyncEnumerable<T> hoặc ChannelReader<T> từ một phương thức Hub để gửi một stream dữ liệu. Ở phía client JavaScript, sử dụng connection.stream() thay vì invoke(). Stream gửi dữ liệu dần dần mà không cần đợi quá trình xử lý hoàn tất. Hữu ích cho lượng dữ liệu lớn (log trực tiếp, kết quả tìm kiếm, tiến độ tác vụ). Cho phép hủy stream bằng CancellationToken. SignalR tự động xử lý backpressure và buffering.

### #619. Làm thế nào để xử lý streaming từ client đến server trong SignalR?
**Mức độ:** `Senior`

Định nghĩa một phương thức Hub chấp nhận IAsyncEnumerable<T> hoặc ChannelReader<T> làm tham số. Ở phía client JavaScript, sử dụng Subject từ RxJS hoặc connection.send() lặp lại. Server có thể tiêu thụ stream bằng await foreach hoặc ChannelReader.ReadAllAsync(). Hữu ích cho việc tải lên tệp dần dần, gửi log của client đến server, hoặc stream dữ liệu thời gian thực (âm thanh, video). Hỗ trợ CancellationToken để hủy stream.

### #620. Sự khác biệt giữa Server-Sent Events (SSE) và WebSockets trong SignalR là gì?
**Mức độ:** `Senior`

WebSockets là song công hai chiều (client và server có thể gửi đồng thời), sử dụng một giao thức chuyên dụng trên TCP. SSE là một chiều (chỉ từ server đến client), sử dụng HTTP/1.1. WebSockets có hiệu suất cao hơn và linh hoạt hơn nhưng có thể bị một số proxy/firewall chặn. SSE đơn giản hơn, hoạt động tốt hơn với proxy HTTP, nhưng client phải gửi các yêu cầu HTTP riêng biệt để giao tiếp với server. SignalR tự động chọn phương thức truyền tải tốt nhất khả dụng.

### #621. Làm thế nào để triển khai thông báo trạng thái hiện diện của người dùng (online/offline) với SignalR?
**Mức độ:** `Senior`

Sử dụng OnConnectedAsync để đánh dấu người dùng là online và thông báo cho các client khác qua Clients.Others. Trong OnDisconnectedAsync, đánh dấu offline (sau khi xác minh đó là kết nối cuối cùng qua Context.UserIdentifier). Lưu trữ trạng thái hiện diện trong bộ nhớ (ConcurrentDictionary) hoặc Redis để scale-out. Xử lý nhiều kết nối (mobile + desktop) bằng cách đếm các kết nối đang hoạt động của mỗi người dùng. Gửi trạng thái đầy đủ ở lần kết nối đầu tiên để đồng bộ hóa UI.

### #622. Làm thế nào để tối ưu hóa hiệu suất SignalR để hỗ trợ hàng nghìn kết nối đồng thời?
**Mức độ:** `Senior`

Sử dụng Azure SignalR Service để tự động mở rộng quy mô vượt quá 5000 kết nối. Bật giao thức MessagePack (gọn hơn JSON) với AddMessagePackProtocol. Giảm kích thước thông điệp, sử dụng nén. Tối ưu hóa KeepAliveInterval và ClientTimeoutInterval. Tránh gửi quá thường xuyên (batching). Sử dụng groups để nhắm mục tiêu các lần gửi. Giám sát các chỉ số (connection count, message throughput). Khi self-hosted, tăng giới hạn Kestrel (MaxConcurrentConnections, MaxRequestBodySize).

### #623. Làm thế nào để sử dụng MessagePack thay vì JSON trong SignalR và lợi ích là gì?
**Mức độ:** `Senior`

Cài đặt Microsoft.AspNetCore.SignalR.Protocols.MessagePack và thêm AddMessagePackProtocol() trong Program.cs. Ở phía client JavaScript, cài đặt @microsoft/signalr-protocol-msgpack và cấu hình withHubProtocol(new MessagePackHubProtocol()). MessagePack là định dạng nhị phân gọn hơn JSON (nhỏ hơn 30-50%), giải tuần tự hóa nhanh hơn. Lý tưởng cho tần suất thông điệp cao hoặc payload lớn. Trade-off: ít dễ đọc hơn khi debug (dùng JSON ở dev, MessagePack ở prod).

### #624. Làm thế nào để tích hợp SignalR với ASP.NET Core Identity để gửi thông báo đến những người dùng đã xác thực?
**Mức độ:** `Senior`

Cấu hình xác thực JWT hoặc Cookie trong Program.cs với AddAuthentication. Thêm [Authorize] trên Hub để hạn chế quyền truy cập. Sử dụng Clients.User(userId) để gửi thông báo đến một người dùng cụ thể. userId đến từ claim ClaimTypes.NameIdentifier của token JWT. Tùy chỉnh IUserIdProvider nếu claim mặc định không phù hợp. Người dùng phải truyền token qua accessTokenFactory khi kết nối với SignalR. Context.User.Identity.Name trả về tên người dùng.

### #625. Chiến lược tốt nhất để broadcast thông báo ở quy mô lớn với SignalR là gì?
**Mức độ:** `Senior`

Sử dụng Azure SignalR Service để tự động xử lý hàng triệu kết nối. Tổ chức client thành các nhóm được nhắm mục tiêu (theo khu vực, sở thích, vai trò) thay vì sử dụng Clients.All một cách có hệ thống. Triển khai batching để kết hợp nhiều thông báo thành một thông điệp duy nhất. Sử dụng MessagePack để giảm kích thước payload. Tránh gửi quá thường xuyên (throttling, debouncing). Giám sát các chỉ số (latency, throughput). Đối với quy mô cực lớn, hãy xem xét các giải pháp thay thế (Kafka, RabbitMQ + WebSockets tùy chỉnh).

### #626. Làm thế nào để kiểm thử một SignalR Hub trong unit test và integration test?
**Mức độ:** `Senior`

Unit test: mock IHubCallerClients và IGroupManager với Moq để xác minh các lệnh gọi phương thức client. Sử dụng Mock<IClientProxy> cho Clients.All, Clients.User, v.v. Integration test: sử dụng WebApplicationFactory với TestServer và HubConnection để thực sự kết nối với Hub. Kiểm thử kết nối, gọi phương thức, nhận thông điệp. Sử dụng xUnit với IClassFixture để chia sẻ test server. Xác minh hành vi end-to-end với xác thực.
