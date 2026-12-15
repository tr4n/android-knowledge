# 27. Offline-First Architecture

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#536** (`Senior`) — Kiến trúc offline-first trong bối cảnh ứng dụng di động là gì?
- **#537** (`Senior`) — Nên dùng package nào để phát hiện trạng thái kết nối mạng trong React Native?
- **#538** (`Senior`) — Làm thế nào để sử dụng NetInfo để lắng nghe các thay đổi kết nối theo thời gian thực?
- **#539** (`Senior`) — Sự khác biệt giữa isConnected và isInternetReachable trong NetInfo là gì?
- **#540** (`Senior`) — Nên dùng chiến lược đồng bộ nào cho ứng dụng ghi chú offline-first?
- **#541** (`Senior`) — Làm thế nào để triển khai một mutations queue bền vững cho các thao tác offline?
- **#542** (`Senior`) — Chiến lược giải quyết xung đột nào nên áp dụng khi một tài liệu được hai người dùng chỉnh sửa offline?
- **#543** (`Senior`) — Làm thế nào để quản lý hiệu quả cache dữ liệu API trong một ứng dụng offline-first?
- **#544** (`Senior`) — Nên dùng pattern nào để làm cho các thao tác đồng bộ trở nên idempotent?
- **#545** (`Senior`) — Làm thế nào để thông báo cho người dùng về trạng thái đồng bộ trong ứng dụng offline-first?
- **#546** (`Senior`) — Nên dùng cách tiếp cận nào để đồng bộ dữ liệu lớn (hình ảnh, tệp) ở chế độ offline?
- **#547** (`Senior`) — Làm thế nào để xử lý lỗi đồng bộ hóa trong một mutations queue offline?
- **#548** (`Senior`) — Cách tốt nhất để quản lý thứ tự các thao tác trong một hàng đợi đồng bộ hóa là gì?
- **#549** (`Senior`) — Làm thế nào để triển khai delta sync (incremental sync) thay vì đồng bộ hóa toàn bộ?
- **#550** (`Senior`) — Cơ sở dữ liệu cục bộ nào phù hợp nhất cho một ứng dụng offline-first phức tạp?
- **#551** (`Senior`) — Làm thế nào để xử lý các hành động bắt buộc cần kết nối (thanh toán, authentication)?
- **#552** (`Senior`) — Nên áp dụng chiến lược nào để quản lý phiên bản schema dữ liệu cục bộ?
- **#553** (`Senior`) — Làm thế nào để kiểm thử hiệu quả một ứng dụng offline-first?
- **#554** (`Senior`) — Làm thế nào để tối ưu hóa mức tiêu thụ pin trong quá trình đồng bộ hóa ở background?
- **#555** (`Senior`) — Nên đề xuất kiến trúc nào cho một ứng dụng React Native offline-first quy mô lớn?

---

## Câu hỏi & Câu trả lời nhanh

### #536. Kiến trúc offline-first trong bối cảnh ứng dụng di động là gì?
**Mức độ:** `Senior`

Kiến trúc offline-first là một cách tiếp cận thiết kế trong đó ứng dụng được xây dựng để hoạt động chủ yếu với dữ liệu cục bộ, còn việc đồng bộ với máy chủ là thứ yếu. Dữ liệu được lưu cục bộ trước và đồng bộ với backend khi có kết nối. Cách tiếp cận này đảm bảo trải nghiệm người dùng mượt mà ngay cả khi không có kết nối mạng, không giống như cách tiếp cận online-first vốn phụ thuộc vào kết nối để hoạt động.

### #537. Nên dùng package nào để phát hiện trạng thái kết nối mạng trong React Native?
**Mức độ:** `Senior`

@react-native-community/netinfo là package tiêu chuẩn để phát hiện trạng thái kết nối mạng trong React Native. Nó cung cấp thông tin về việc thiết bị có được kết nối hay không, loại kết nối (WiFi, di động), và cung cấp các listener để phản ứng với thay đổi kết nối theo thời gian thực. Đây là một thành phần thiết yếu để triển khai kiến trúc offline-first.

### #538. Làm thế nào để sử dụng NetInfo để lắng nghe các thay đổi kết nối theo thời gian thực?
**Mức độ:** `Senior`

NetInfo.addEventListener cho phép đăng ký lắng nghe các thay đổi kết nối và trả về một hàm hủy đăng ký. Hàm này nên được gọi trong cleanup của useEffect để tránh rò rỉ bộ nhớ. callback nhận một đối tượng state chứa isConnected, type và các thông tin khác về kết nối hiện tại. Cách tiếp cận này rất cần thiết để phản ứng linh hoạt với các thay đổi mạng.

### #539. Sự khác biệt giữa isConnected và isInternetReachable trong NetInfo là gì?
**Mức độ:** `Senior`

isConnected cho biết thiết bị có được kết nối với mạng cục bộ (WiFi, cellular) hay không, trong khi isInternetReachable kiểm tra xem Internet có thực sự truy cập được từ mạng đó hay không. Một thiết bị có thể được kết nối WiFi nhưng không có truy cập Internet (captive portal, mạng riêng không có Internet). Đối với ứng dụng offline-first, việc kiểm tra isInternetReachable trước khi thử đồng bộ với máy chủ là rất quan trọng.

### #540. Nên dùng chiến lược đồng bộ nào cho ứng dụng ghi chú offline-first?
**Mức độ:** `Senior`

Optimistic synchronization với mutations queue là lựa chọn lý tưởng cho ứng dụng ghi chú. Các thay đổi được áp dụng ngay lập tức ở local để có UX mượt mà, sau đó được thêm vào một queue để đồng bộ về sau. Queue lưu giữ các thao tác và phát lại chúng khi kết nối trở lại, đảm bảo không mất dữ liệu. Cách tiếp cận này mang lại sự cân bằng tốt nhất giữa khả năng phản hồi và độ tin cậy.

### #541. Làm thế nào để triển khai một mutations queue bền vững cho các thao tác offline?
**Mức độ:** `Senior`

Một mutations queue bền vững nên lưu trữ các thao tác trong AsyncStorage hoặc MMKV với một định danh duy nhất, timestamp, loại thao tác và payload. Mỗi mutation phải idempotent để cho phép retry mà không gây ra tác dụng phụ. Queue được xử lý tuần tự khi kết nối được khôi phục, kèm theo xử lý lỗi và retry với exponential backoff. Các mutation thành công sẽ được xóa khỏi queue.

### #542. Chiến lược giải quyết xung đột nào nên áp dụng khi một tài liệu được hai người dùng chỉnh sửa offline?
**Mức độ:** `Senior`

Last-Write-Wins (LWW) với timestamp thì đơn giản nhưng có thể làm mất dữ liệu. Một cách tiếp cận tốt hơn cho tài liệu là merge tự động ở cấp field với việc phát hiện xung đột theo từng field. Đối với các xung đột không thể giải quyết tự động, hãy trình bày cả hai phiên bản cho người dùng để quyết định thủ công. CRDTs (Conflict-free Replicated Data Types) cung cấp giải pháp tự động không mất dữ liệu cho một số loại dữ liệu nhất định.

### #543. Làm thế nào để quản lý hiệu quả cache dữ liệu API trong một ứng dụng offline-first?
**Mức độ:** `Senior`

Một chiến lược hiệu quả sử dụng nhiều lớp: cache bộ nhớ cho các truy cập thường xuyên, cache bền vững (AsyncStorage/MMKV) để tồn tại qua các lần khởi động lại, và chính sách vô hiệu hóa dựa trên TTL (Time To Live) hoặc versioning. React Query hoặc SWR có thể tự động xử lý stale-while-revalidate: phục vụ cache ngay lập tức rồi cập nhật ở chế độ nền khi có mạng.

### #544. Nên dùng pattern nào để làm cho các thao tác đồng bộ trở nên idempotent?
**Mức độ:** `Senior`

Idempotency rất quan trọng cho việc retry mà không gây tác dụng phụ. Hãy dùng một identifier duy nhất ở phía client (UUID) cho mỗi thao tác, mà server sử dụng để phát hiện bản trùng lặp. Server duy trì một log các thao tác đã xử lý và trả về cùng một kết quả cho các request trùng lặp thay vì thực thi lại. Điều này cho phép phát lại mutations queue một cách an toàn sau khi xảy ra lỗi một phần.

### #545. Làm thế nào để thông báo cho người dùng về trạng thái đồng bộ trong ứng dụng offline-first?
**Mức độ:** `Senior`

UX offline tốt cần các chỉ báo rõ ràng: banner kín đáo cho biết offline mode, badge trên các mục đang chờ đồng bộ, chỉ báo tiến trình trong khi sync và thông báo thành công/lỗi. Tránh các modal chặn cho offline mode - người dùng phải có thể tiếp tục làm việc. Các animation tinh tế (pulse, opacity) báo hiệu trạng thái sync mà không làm gián đoạn luồng.

### #546. Nên dùng cách tiếp cận nào để đồng bộ dữ liệu lớn (hình ảnh, tệp) ở chế độ offline?
**Mức độ:** `Senior`

Đối với dữ liệu lớn, hãy dùng background upload với resumable uploads. Lưu metadata cục bộ ngay lập tức và tải tệp lên qua react-native-background-upload hoặc expo-file-system có hỗ trợ tiếp tục. Triển khai chunking cho các tệp lớn và cho phép tiếp tục sau khi bị gián đoạn. Nén hình ảnh trước khi tải lên và dùng placeholders trong khi chờ tải xuống hoàn tất.

### #547. Làm thế nào để xử lý lỗi đồng bộ hóa trong một mutations queue offline?
**Mức độ:** `Senior`

Triển khai chiến lược retry với exponential backoff cho các lỗi tạm thời (mạng, timeout, 5xx). Đối với các lỗi vĩnh viễn (4xx, validation), đánh dấu mutation là failed và thông báo cho người dùng kèm tùy chọn retry thủ công hoặc xóa. Lưu giữ lịch sử lỗi để debugging. Giới hạn số lần retry và cung cấp cơ chế dead-letter cho các mutations không thể khôi phục.

### #548. Cách tốt nhất để quản lý thứ tự các thao tác trong một hàng đợi đồng bộ hóa là gì?
**Mức độ:** `Senior`

Thứ tự rất quan trọng để duy trì tính nhất quán của dữ liệu. Xử lý các thao tác theo thứ tự thời gian (FIFO) tôn trọng các causal dependencies. Một mục được tạo phải được đồng bộ trước các sửa đổi của nó. Sử dụng timestamps hoặc vector clocks để sắp xếp thứ tự. Đối với các thao tác độc lập, parallelism là khả thi nhưng hãy cẩn thận với các race conditions phía server.

### #549. Làm thế nào để triển khai delta sync (incremental sync) thay vì đồng bộ hóa toàn bộ?
**Mức độ:** `Senior`

Delta sync chỉ truyền các thay đổi kể từ lần sync trước. Lưu trữ một cursor hoặc timestamp của lần đồng bộ gần nhất ở phía client. Server cung cấp một endpoint chỉ trả về các mục đã được sửa đổi kể từ cursor đó. Sử dụng trường updatedAt của các entity và bao gồm cả các thao tác xóa (soft delete với deletedAt). Điều này giảm đáng kể bandwidth và thời gian đồng bộ hóa.

### #550. Cơ sở dữ liệu cục bộ nào phù hợp nhất cho một ứng dụng offline-first phức tạp?
**Mức độ:** `Senior`

WatermelonDB được tối ưu hóa cho các ứng dụng React Native offline-first có đồng bộ. Nó sử dụng SQLite một cách native, cung cấp một API phản ứng với observables và tích hợp một hệ thống đồng bộ push/pull có thể cấu hình. Với các trường hợp đơn giản hơn, Realm cũng cho hiệu năng xuất sắc với đồng bộ tích hợp sẵn. SQLite thuần qua expo-sqlite phù hợp nếu bạn muốn kiểm soát hoàn toàn schema và các truy vấn.

### #551. Làm thế nào để xử lý các hành động bắt buộc cần kết nối (thanh toán, authentication)?
**Mức độ:** `Senior`

Một số hành động không thể thực hiện khi offline và phải được xác định rõ ràng. Hãy vô hiệu hóa trực quan các hành động này ở offline mode kèm theo lời giải thích rõ ràng (nút bị làm mờ + tooltip). Cung cấp giải pháp thay thế khi có thể: lưu giỏ hàng để thanh toán sau, sử dụng auth tokens có thời hạn dài. Đừng bao giờ giả lập một hành động quan trọng; hãy thông báo rõ ràng cho người dùng về yêu cầu kết nối.

### #552. Nên áp dụng chiến lược nào để quản lý phiên bản schema dữ liệu cục bộ?
**Mức độ:** `Senior`

Triển khai một hệ thống migration với số phiên bản được lưu trữ cục bộ. Mỗi lần cập nhật ứng dụng sẽ kiểm tra phiên bản và thực thi các migrations cần thiết một cách tuần tự. Các migrations nên có thể đảo ngược khi có thể và được kiểm thử kỹ lưỡng. Hãy lên kế hoạch backups trước các migrations quan trọng. WatermelonDB và Realm cung cấp các hệ thống migration tích hợp giúp đơn giản hóa quá trình này.

### #553. Làm thế nào để kiểm thử hiệu quả một ứng dụng offline-first?
**Mức độ:** `Senior`

Kiểm thử các kịch bản offline bằng cách mock NetInfo để mô phỏng các trạng thái kết nối khác nhau. Sử dụng integration tests để xác minh mutations queue và conflict resolution. Kiểm thử các lần chuyển đổi online/offline lặp lại, gián đoạn trong khi sync và khôi phục sau crash. Detox hoặc Maestro cho phép thực hiện E2E tests bao gồm các kịch bản kết nối mô phỏng trên thiết bị thật.

### #554. Làm thế nào để tối ưu hóa mức tiêu thụ pin trong quá trình đồng bộ hóa ở background?
**Mức độ:** `Senior`

Gộp các yêu cầu mạng (batching) thay vì các lệnh gọi riêng lẻ thường xuyên. Sử dụng các API background fetch của hệ thống để tối ưu hóa dựa trên trạng thái pin và kết nối. Tránh polling thường xuyên - nên dùng push notifications để kích hoạt sync. Điều chỉnh tần suất sync dựa trên loại kết nối (WiFi vs cellular) và mức sạc của pin.

### #555. Nên đề xuất kiến trúc nào cho một ứng dụng React Native offline-first quy mô lớn?
**Mức độ:** `Senior`

Một kiến trúc phân lớp (layered architecture) tách biệt rõ ràng lớp lưu trữ cục bộ (Repository), logic đồng bộ (SyncManager) và lớp presentation. Dùng pattern CQRS để tách các thao tác đọc (từ cache cục bộ) khỏi các thao tác ghi (vào mutations queue). Redux hoặc Zustand quản lý state ứng dụng, trong khi WatermelonDB hoặc Realm xử lý việc lưu trữ. React Query có thể điều phối cache mạng với invalidation thông minh.
