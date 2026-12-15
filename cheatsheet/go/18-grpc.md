# 18. gRPC

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#356** (`Mid-level`) — gRPC là gì?
- **#357** (`Mid-level`) — Vai trò chính của Protocol Buffers trong gRPC là gì?
- **#358** (`Mid-level`) — Sự khác biệt giữa một lệnh gọi gRPC Unary và một lệnh gọi Server Streaming là gì?
- **#359** (`Mid-level`) — Package Go nào được dùng để tạo một server gRPC?
- **#360** (`Mid-level`) — Làm thế nào để định nghĩa một dịch vụ gRPC trong file .proto?
- **#361** (`Mid-level`) — Interceptor gRPC là gì và nó được dùng để làm gì?
- **#362** (`Mid-level`) — Làm thế nào để xử lý lỗi trong gRPC với Go?
- **#363** (`Mid-level`) — Sự khác biệt giữa Client Streaming và Bidirectional Streaming trong gRPC là gì?
- **#364** (`Mid-level`) — Làm thế nào để thêm metadata (header) vào một request gRPC trong Go?
- **#365** (`Mid-level`) — Ưu điểm chính của HTTP/2 đối với gRPC so với HTTP/1.1 là gì?
- **#366** (`Mid-level`) — Làm thế nào để triển khai timeout cho một lệnh gọi gRPC ở phía client trong Go?
- **#367** (`Mid-level`) — Sự khác biệt giữa grpc.Dial() và grpc.DialContext() là gì?
- **#368** (`Mid-level`) — Làm thế nào để bật TLS/SSL nhằm bảo mật một kết nối gRPC?
- **#369** (`Mid-level`) — Làm thế nào để triển khai health check cho một dịch vụ gRPC?
- **#370** (`Mid-level`) — Phương pháp tốt nhất để xử lý kết nối lại tự động của một client gRPC là gì?
- **#371** (`Mid-level`) — Vai trò của protoc trong phát triển gRPC là gì?
- **#372** (`Mid-level`) — Làm thế nào để triển khai cân bằng tải phía client cho gRPC trong Go?
- **#373** (`Mid-level`) — Sự khác biệt giữa grpc.ServerStream và grpc.ClientStream là gì?
- **#374** (`Mid-level`) — Làm thế nào để xử lý việc lan truyền context.Context trong một lệnh gọi gRPC streaming?
- **#375** (`Mid-level`) — Ưu điểm chính của Protocol Buffers so với JSON đối với gRPC là gì?
- **#376** (`Mid-level`) — Làm thế nào để triển khai xử lý backpressure trong streaming gRPC hai chiều?
- **#377** (`Mid-level`) — Trong trường hợp nào nên ưu tiên gRPC thay vì REST cho một API?

---

## Câu hỏi & Câu trả lời nhanh

### #356. gRPC là gì?
**Mức độ:** `Mid-level`

gRPC là một framework RPC (Remote Procedure Call) mã nguồn mở do Google phát triển, sử dụng HTTP/2 làm giao thức truyền tải và Protocol Buffers làm định dạng serialization mặc định. Khác với REST sử dụng JSON và HTTP/1.1, gRPC mang lại hiệu năng tốt hơn nhờ định dạng nhị phân của Protocol Buffers và các tính năng nâng cao của HTTP/2 (multiplexing, nén header, server push). gRPC được sử dụng rộng rãi cho giao tiếp giữa các microservice vì nó hỗ trợ nguyên bản streaming hai chiều, sinh mã client/server và kiểu dữ liệu được định kiểu chặt chẽ.

### #357. Vai trò chính của Protocol Buffers trong gRPC là gì?
**Mức độ:** `Mid-level`

Protocol Buffers (protobuf) là ngôn ngữ định nghĩa giao diện (IDL) và định dạng serialization nhị phân được dùng mặc định trong gRPC. Nó cho phép định nghĩa cấu trúc của các message và dịch vụ trong các file .proto, sau đó được biên dịch để tự động sinh mã client và server trong nhiều ngôn ngữ khác nhau. Định dạng nhị phân của protobuf nhỏ gọn hơn JSON từ 3 đến 10 lần và mang lại hiệu năng serialization/deserialization vượt trội đáng kể (nhanh hơn tới 20 lần). Điều này khiến gRPC đặc biệt phù hợp cho giao tiếp tần suất cao giữa các microservice.

### #358. Sự khác biệt giữa một lệnh gọi gRPC Unary và một lệnh gọi Server Streaming là gì?
**Mức độ:** `Mid-level`

Lệnh gọi Unary là loại lệnh gọi gRPC đơn giản nhất: client gửi một request duy nhất và nhận một response duy nhất, tương tự một request HTTP REST cổ điển. Lệnh gọi Server Streaming cho phép client gửi một request duy nhất nhưng nhận một luồng (stream) gồm nhiều response từ server. Ví dụ, một API thông báo có thể dùng Server Streaming để gửi nhiều cập nhật cho client mà không cần client phải polling. Điều này giảm độ trễ và tải mạng so với các lệnh gọi Unary lặp lại.

### #359. Package Go nào được dùng để tạo một server gRPC?
**Mức độ:** `Mid-level`

Package google.golang.org/grpc là package chính thức của Google để triển khai server và client gRPC trong Go. Nó cung cấp grpc.NewServer() để tạo một server, cùng với tất cả các phương thức cần thiết để đăng ký dịch vụ, quản lý kết nối và cấu hình interceptor. Mã được sinh ra từ các file .proto sử dụng package này để phơi bày các giao diện server mà chúng ta triển khai. Package này tự động xử lý serialization/deserialization với Protocol Buffers và giao tiếp qua HTTP/2.

### #360. Làm thế nào để định nghĩa một dịch vụ gRPC trong file .proto?
**Mức độ:** `Mid-level`

Một dịch vụ gRPC được định nghĩa bằng từ khóa 'service' theo sau là tên dịch vụ và các phương thức RPC trong dấu ngoặc nhọn. Mỗi phương thức dùng từ khóa 'rpc', chỉ định tên phương thức, kiểu message đầu vào trong dấu ngoặc đơn, và kiểu message đầu ra sau 'returns'. Đối với streaming, dùng 'stream' trước kiểu message. Ví dụ: 'rpc GetUser(UserRequest) returns (UserResponse) {}' cho lệnh gọi Unary, hoặc 'rpc StreamUsers(UserRequest) returns (stream UserResponse) {}' cho Server Streaming.

### #361. Interceptor gRPC là gì và nó được dùng để làm gì?
**Mức độ:** `Mid-level`

Một interceptor gRPC tương đương với middleware trong HTTP: đó là một hàm chặn các lệnh gọi RPC trước khi chúng đến handler của dịch vụ (phía server) hoặc trước khi gửi request (phía client). Interceptor cho phép triển khai các mối quan tâm xuyên suốt như xác thực (kiểm tra token), logging (theo dõi request), số liệu (đo độ trễ), xử lý lỗi hoặc rate limiting. Có hai loại: UnaryInterceptor cho các lệnh gọi Unary và StreamInterceptor cho các lệnh gọi streaming.

### #362. Làm thế nào để xử lý lỗi trong gRPC với Go?
**Mức độ:** `Mid-level`

Lỗi gRPC sử dụng package google.golang.org/grpc/status. Để trả về lỗi, dùng status.Error(codes.NotFound, "message") trong đó 'codes' là mã lỗi gRPC chuẩn (NotFound, InvalidArgument, Internal, v.v.). Để trích xuất lỗi gRPC, dùng status.FromError(err) trả về một đối tượng status với mã và thông điệp. Khác với lỗi Go thông thường, lỗi gRPC được serialize và truyền tới client qua giao thức, cho phép xử lý lỗi phong phú và chuẩn hóa. Không bao giờ trả về lỗi Go thô từ một handler gRPC, luôn dùng status.Error().

### #363. Sự khác biệt giữa Client Streaming và Bidirectional Streaming trong gRPC là gì?
**Mức độ:** `Mid-level`

Client Streaming cho phép client gửi một luồng gồm nhiều request và nhận một response duy nhất từ server ở cuối. Ví dụ, tải lên một file theo từng chunk. Bidirectional Streaming cho phép cả client và server gửi và nhận các luồng message một cách độc lập và bất đồng bộ, giống như một cuộc trò chuyện thời gian thực. Trong Client Streaming, server chờ luồng của client kết thúc trước khi phản hồi. Trong Bidirectional Streaming, cả hai bên có thể đọc và ghi đồng thời mà không có thứ tự bắt buộc.

### #364. Làm thế nào để thêm metadata (header) vào một request gRPC trong Go?
**Mức độ:** `Mid-level`

Metadata gRPC (tương đương HTTP header) sử dụng package google.golang.org/grpc/metadata. Ở phía client, tạo một metadata.MD (map[string][]string) và gắn nó vào context bằng metadata.NewOutgoingContext(ctx, md). Ở phía server, trích xuất metadata bằng metadata.FromIncomingContext(ctx). Metadata hữu ích để truyền thông tin xuyên suốt như token xác thực, request ID hoặc tracing header. Để gửi metadata từ server tới client (trailers), dùng grpc.SetTrailer() hoặc grpc.SendHeader().

### #365. Ưu điểm chính của HTTP/2 đối với gRPC so với HTTP/1.1 là gì?
**Mức độ:** `Mid-level`

HTTP/2 mang lại multiplexing: nhiều request/response gRPC có thể được gửi đồng thời trên một kết nối TCP duy nhất mà không bị chặn (khác với HTTP/1.1 nơi mỗi request chặn kết nối). Điều này giảm đáng kể độ trễ cho giao tiếp tần suất cao giữa các microservice. HTTP/2 cũng cung cấp nén header (HPACK), server push và hỗ trợ nguyên bản streaming hai chiều. Những tính năng này cho phép gRPC đạt hiệu năng cao hơn tới 7 lần so với REST/HTTP/1.1 cho các khối lượng công việc nặng.

### #366. Làm thế nào để triển khai timeout cho một lệnh gọi gRPC ở phía client trong Go?
**Mức độ:** `Mid-level`

Để triển khai timeout gRPC, dùng context.WithTimeout() hoặc context.WithDeadline() để tạo một context có giới hạn thời gian, rồi truyền context này vào lệnh gọi RPC. Ví dụ: 'ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second); defer cancel(); response, err := client.GetUser(ctx, request)'. Nếu vượt quá timeout, lỗi trả về sẽ có mã 'codes.DeadlineExceeded'. Cách tiếp cận này cho phép kiểm soát timeout chi tiết ở phía client và tránh các lệnh gọi treo vô thời hạn.

### #367. Sự khác biệt giữa grpc.Dial() và grpc.DialContext() là gì?
**Mức độ:** `Mid-level`

grpc.Dial() đã bị deprecated kể từ gRPC-Go v1.50. Hãy dùng grpc.NewClient() thay thế. Trước đây, grpc.DialContext() cho phép truyền một context để kiểm soát timeout/hủy của kết nối ban đầu, trong khi grpc.Dial() dùng một context mặc định. grpc.NewClient() hiện là phương thức được khuyến nghị và không còn chặn khi tạo client (kết nối lazy). Để kiểm soát kết nối, truyền các tùy chọn như grpc.WithBlock() để chờ kết nối, hoặc grpc.WithTimeout() để giới hạn thời gian thiết lập.

### #368. Làm thế nào để bật TLS/SSL nhằm bảo mật một kết nối gRPC?
**Mức độ:** `Mid-level`

Ở phía server, dùng credentials.NewServerTLSFromFile(certFile, keyFile) để tạo TLS credentials, rồi truyền các credentials này vào grpc.NewServer(grpc.Creds(creds)). Ở phía client, dùng credentials.NewClientTLSFromFile(certFile, serverNameOverride) rồi grpc.NewClient(addr, grpc.WithTransportCredentials(creds)). Đối với môi trường production, dùng các chứng chỉ được ký bởi một CA (Certificate Authority). Đối với phát triển cục bộ, dùng grpc.WithInsecure() (đã deprecated) hoặc grpc.WithTransportCredentials(insecure.NewCredentials()). Không bao giờ dùng insecure trong production.

### #369. Làm thế nào để triển khai health check cho một dịch vụ gRPC?
**Mức độ:** `Mid-level`

gRPC cung cấp một giao thức health check chuẩn hóa thông qua package google.golang.org/grpc/health. Triển khai interface health.HealthServer và đăng ký dịch vụ bằng healthpb.RegisterHealthServer(). Dịch vụ phơi bày một phương thức Check() trả về trạng thái (SERVING, NOT_SERVING, UNKNOWN) cho từng dịch vụ. Ở phía client, dùng healthpb.NewHealthClient() để kiểm tra tình trạng server. Các orchestrator như Kubernetes có thể gọi endpoint này để phát hiện dịch vụ không khỏe mạnh và chỉ định tuyến lưu lượng tới các instance khỏe mạnh.

### #370. Phương pháp tốt nhất để xử lý kết nối lại tự động của một client gRPC là gì?
**Mức độ:** `Mid-level`

gRPC-Go tự động xử lý kết nối lại theo mặc định nhờ cơ chế phân giải tên và cân bằng tải tích hợp. Khi một kết nối thất bại, client tự động thử kết nối lại với backoff theo cấp số mũ. Để tùy chỉnh hành vi này, dùng grpc.WithConnectParams() để cấu hình các tham số kết nối lại (backoff, max delay). KHÔNG tạo lại client thủ công mỗi khi có lỗi, vì điều đó làm mất trạng thái kết nối và lợi ích của connection pooling. Chỉ dùng grpc.WithBlock() nếu bạn muốn chờ kết nối ban đầu trước khi tiếp tục.

### #371. Vai trò của protoc trong phát triển gRPC là gì?
**Mức độ:** `Mid-level`

protoc (Protocol Buffers Compiler) là công cụ biên dịch các file .proto thành mã nguồn Go (hoặc các ngôn ngữ khác). Nó tự động sinh ra các cấu trúc dữ liệu (message) và giao diện client/server cho các dịch vụ gRPC được định nghĩa trong .proto. Đối với Go, dùng 'protoc --go_out=. --go-grpc_out=. file.proto' với plugin protoc-gen-go (sinh message) và protoc-gen-go-grpc (sinh dịch vụ). Mã được sinh ra chứa toàn bộ logic serialization/deserialization và các stub để triển khai dịch vụ, cho phép phát triển an toàn về kiểu.

### #372. Làm thế nào để triển khai cân bằng tải phía client cho gRPC trong Go?
**Mức độ:** `Mid-level`

gRPC hỗ trợ cân bằng tải phía client thông qua resolver và balancer. Để cân bằng tải đơn giản, dùng resolver 'dns' với round-robin: 'grpc.NewClient("dns:///service.example.com", grpc.WithDefaultServiceConfig(

### #373. Sự khác biệt giữa grpc.ServerStream và grpc.ClientStream là gì?
**Mức độ:** `Mid-level`

grpc.ServerStream là interface được dùng ở phía server để xử lý các streaming RPC. Nó cung cấp các phương thức Send() để gửi message tới client và Recv() để nhận message từ client (trong Bidirectional Streaming). grpc.ClientStream là interface được dùng ở phía client, với các phương thức Recv() để nhận message từ server và Send() để gửi message (trong Client/Bidirectional Streaming). Cả hai interface đều kế thừa từ grpc.Stream cung cấp Context(), SendMsg() và RecvMsg(). Các interface này cho phép xử lý luồng message an toàn về kiểu.

### #374. Làm thế nào để xử lý việc lan truyền context.Context trong một lệnh gọi gRPC streaming?
**Mức độ:** `Mid-level`

Trong một lệnh gọi streaming, context được lan truyền tự động qua đối tượng stream (ServerStream hoặc ClientStream). Ở phía server, truy cập context bằng 'stream.Context()' để kiểm tra timeout, hủy, hoặc metadata. Nếu context bị hủy (ví dụ: client ngắt kết nối), stream.Send() hoặc stream.Recv() trả về lỗi. Điều cốt yếu là kiểm tra thường xuyên 'stream.Context().Done()' trong các vòng lặp streaming để dừng xử lý ngay khi client ngắt kết nối, qua đó tránh lãng phí tài nguyên. Context giữ nguyên trong suốt thời gian của stream.

### #375. Ưu điểm chính của Protocol Buffers so với JSON đối với gRPC là gì?
**Mức độ:** `Mid-level`

Protocol Buffers cung cấp một định dạng nhị phân nhỏ gọn và hiệu năng hơn nhiều so với JSON. Serialization/deserialization nhanh hơn tới 20 lần và kích thước message giảm từ 3 đến 10 lần. Ví dụ, một message 1KB ở JSON có thể chỉ còn 100-200 byte ở protobuf. Ngoài ra, protobuf cung cấp kiểu dữ liệu chặt chẽ với xác thực tự động, tương thích ngược qua versioning schema, và sinh mã client/server trong nhiều ngôn ngữ. Đối với giao tiếp tần suất cao giữa các microservice (ví dụ: 10000 req/s), điều này giảm đáng kể độ trễ và băng thông.

### #376. Làm thế nào để triển khai xử lý backpressure trong streaming gRPC hai chiều?
**Mức độ:** `Mid-level`

Backpressure trong streaming gRPC được xử lý một cách tự nhiên bởi HTTP/2 flow control. Nếu client không tiêu thụ đủ nhanh, buffer phía server sẽ đầy và stream.Send() tự động chặn cho đến khi client đọc message. Để xử lý tường minh, kiểm tra context bằng select trên stream.Context().Done() và giới hạn tốc độ gửi. Ở phía client, xử lý message ngay khi nhận được để tránh chặn server. Đối với các trường hợp nâng cao, hãy triển khai một hệ thống windowing với message ACK để kiểm soát throughput giữa client và server.

### #377. Trong trường hợp nào nên ưu tiên gRPC thay vì REST cho một API?
**Mức độ:** `Mid-level`

Ưu tiên gRPC cho giao tiếp nội bộ giữa các microservice nơi hiệu năng là yếu tố then chốt (độ trễ < 10ms, throughput > 10000 req/s), cho các ứng dụng cần streaming hai chiều thời gian thực (chat, IoT, monitoring), hoặc khi kiểu dữ liệu chặt chẽ và sinh mã là thiết yếu. REST vẫn tốt hơn cho các API công khai truy cập được từ trình duyệt web, cho việc tích hợp với các hệ thống bên ngoài không hỗ trợ gRPC, hoặc khi tính đơn giản và dễ đọc (JSON) là ưu tiên. gRPC được tối ưu cho hiệu năng và giao tiếp máy-với-máy, còn REST cho khả năng truy cập và tính chuẩn hóa.
