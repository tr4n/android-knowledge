# 18. Events & Listeners

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#355** (`Mid-level`) — Event trong Laravel là gì?
- **#356** (`Mid-level`) — Làm thế nào để tạo một Event và Listener liên quan với Artisan?
- **#357** (`Mid-level`) — Đăng ký mapping giữa Event và Listener ở đâu trong Laravel?
- **#358** (`Mid-level`) — Làm thế nào để dispatch (kích hoạt) một Event trong Laravel?
- **#359** (`Mid-level`) — Cấu trúc cơ bản của một Listener trong Laravel là gì?
- **#360** (`Mid-level`) — Lợi ích chính của hệ thống Events & Listeners so với việc gọi method trực tiếp là gì?
- **#361** (`Mid-level`) — Làm thế nào để một Listener thực thi bất đồng bộ (trong queue)?
- **#362** (`Mid-level`) — Event Subscriber là gì và nó khác với Listener thông thường như thế nào?
- **#363** (`Mid-level`) — Những Eloquent Event nào được Laravel tự động dispatch trong các thao tác trên model?
- **#364** (`Mid-level`) — Làm thế nào để ngăn Event lan truyền đến các Listener tiếp theo?
- **#365** (`Mid-level`) — Khi nào nên dùng Model Observer thay vì Event Listener trực tiếp?
- **#366** (`Mid-level`) — Làm thế nào để kiểm thử rằng một Event đã được dispatch trong test PHPUnit?
- **#367** (`Mid-level`) — Broadcast Event là gì và trường hợp sử dụng chính của nó là gì?
- **#368** (`Mid-level`) — Sự khác biệt giữa channel 'public', 'private' và 'presence' cho Broadcast Event là gì?
- **#369** (`Mid-level`) — Làm thế nào để tùy chỉnh dữ liệu được gửi khi broadcast một Event?
- **#370** (`Mid-level`) — Làm thế nào để xử lý lỗi trong một Listener triển khai ShouldQueue?
- **#371** (`Mid-level`) — Vấn đề nào có thể xảy ra với Events/Listeners và làm thế nào để tránh nó trong môi trường production?
- **#372** (`Mid-level`) — Thực hành tốt nhất để đặt tên Event và Listener trong một ứng dụng Laravel là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #355. Event trong Laravel là gì?
**Mức độ:** `Mid-level`

Event là một class biểu diễn một hành động hoặc sự kiện quan trọng đã xảy ra trong ứng dụng. Nó đóng vai trò như một thông điệp mang dữ liệu, có thể được dispatch và được lắng nghe bởi nhiều Listener theo cách tách rời (decoupled). Event giúp tuân thủ nguyên tắc Open/Closed bằng cách thêm hành vi mà không cần sửa đổi code hiện có.

### #356. Làm thế nào để tạo một Event và Listener liên quan với Artisan?
**Mức độ:** `Mid-level`

Lệnh 'php artisan make:event' tạo một Event, và 'php artisan make:listener' tạo một Listener. Khi thêm tùy chọn --event=EventName, Listener sẽ tự động được định kiểu để nhận Event đó. Cũng có thể định nghĩa mapping trong EventServiceProvider rồi chạy 'php artisan event:generate' để tự động sinh ra tất cả Event và Listener còn thiếu.

### #357. Đăng ký mapping giữa Event và Listener ở đâu trong Laravel?
**Mức độ:** `Mid-level`

Việc mapping Event-Listener được thực hiện trong thuộc tính $listen của EventServiceProvider (App\Providers\EventServiceProvider). Mỗi key là tên đầy đủ (fully qualified) của class Event, và value là một mảng các Listener. Từ Laravel 11, cũng có thể dùng auto-discovery với thuộc tính PHP 8 #[ListensTo] để tránh phải đăng ký thủ công.

### #358. Làm thế nào để dispatch (kích hoạt) một Event trong Laravel?
**Mức độ:** `Mid-level`

Laravel cung cấp nhiều cách để dispatch một Event: hàm helper event(new MyEvent($data)), facade Event::dispatch(new MyEvent($data)), hoặc trực tiếp MyEvent::dispatch($data) nếu Event sử dụng trait Dispatchable. Cách hiện đại và ngắn gọn nhất là dùng trait Dispatchable, vốn thêm method tĩnh dispatch() trực tiếp vào class Event.

### #359. Cấu trúc cơ bản của một Listener trong Laravel là gì?
**Mức độ:** `Mid-level`

Listener là một class có method handle() nhận Event đã được định kiểu làm tham số. Method này chứa logic nghiệp vụ cần thực thi để phản hồi Event. Listener có thể inject dependency thông qua constructor nhờ service container. Nếu method handle() trả về false, sự lan truyền của Event sẽ dừng lại và các Listener tiếp theo không được thực thi.

### #360. Lợi ích chính của hệ thống Events & Listeners so với việc gọi method trực tiếp là gì?
**Mức độ:** `Mid-level`

Hệ thống Events & Listeners cho phép tách rời (decoupling) các thành phần của ứng dụng. Code dispatch Event không cần biết về các Listener hay cách triển khai của chúng. Có thể thêm hoặc bớt Listener mà không cần sửa code dispatch Event, qua đó tuân thủ nguyên tắc Open/Closed. Điều này cũng giúp việc kiểm thử dễ dàng hơn bằng cách mock Event thay vì mock toàn bộ dependency.

### #361. Làm thế nào để một Listener thực thi bất đồng bộ (trong queue)?
**Mức độ:** `Mid-level`

Chỉ cần triển khai interface ShouldQueue trên class Listener. Laravel sẽ tự động phát hiện interface này và đưa việc thực thi Listener vào queue thay vì chạy đồng bộ. Có thể cấu hình connection, queue và delay bằng cách định nghĩa các thuộc tính $connection, $queue và $delay trên Listener. Để retry tự động, dùng trait InteractsWithQueue.

### #362. Event Subscriber là gì và nó khác với Listener thông thường như thế nào?
**Mức độ:** `Mid-level`

Event Subscriber là một class có thể lắng nghe nhiều Event khác nhau ở một nơi thông qua method subscribe(). Khác với Listener thông thường chỉ xử lý một Event, Subscriber cho phép nhóm nhiều Listener liên quan một cách logic. Hữu ích để tổ chức Listener theo miền nghiệp vụ (business domain) thay vì theo Event. Subscriber được đăng ký trong EventServiceProvider với thuộc tính $subscribe.

### #363. Những Eloquent Event nào được Laravel tự động dispatch trong các thao tác trên model?
**Mức độ:** `Mid-level`

Laravel tự động dispatch các Eloquent Event: retrieved (sau khi truy xuất), creating/created (trước/sau khi tạo), updating/updated (trước/sau khi cập nhật), saving/saved (trước/sau khi save), deleting/deleted (trước/sau khi xóa), restoring/restored (soft delete), forceDeleting/forceDeleted (xóa vĩnh viễn) và replicating (khi nhân bản). Các Event 'ing' (creating, updating) là đồng bộ và có thể hủy thao tác.

### #364. Làm thế nào để ngăn Event lan truyền đến các Listener tiếp theo?
**Mức độ:** `Mid-level`

Để dừng việc lan truyền Event, Listener phải trả về false trong method handle() của nó. Khi false được trả về, Laravel dừng thực thi các Listener tiếp theo cho Event này. Điều này cho phép triển khai logic có điều kiện, trong đó một Listener có thể quyết định các Listener khác có nên thực thi hay không, ví dụ khi có lỗi hoặc điều kiện nghiệp vụ không được đáp ứng.

### #365. Khi nào nên dùng Model Observer thay vì Event Listener trực tiếp?
**Mức độ:** `Mid-level`

Một Model Observer gom tất cả Listener liên quan đến một Model cụ thể vào một class duy nhất, với các method được đặt tên theo các Eloquent Event (created, updated, deleted, v.v.). Dùng Observer khi logic chủ yếu liên quan đến một Model duy nhất và tất cả Eloquent Event cần được xử lý ở cùng một nơi. Nên dùng Event Listener thông thường cho logic nghiệp vụ liên quan đến nhiều Model hoặc Event tùy chỉnh.

### #366. Làm thế nào để kiểm thử rằng một Event đã được dispatch trong test PHPUnit?
**Mức độ:** `Mid-level`

Laravel cung cấp facade Event::fake() để mock hệ thống Event trong các test. Sau khi gọi Event::fake(), thực thi code cần kiểm thử, rồi dùng Event::assertDispatched(MyEvent::class) để xác minh một Event đã được dispatch. Có thể thêm một closure để kiểm tra dữ liệu của Event, hoặc Event::assertNotDispatched() để xác minh một Event không được dispatch.

### #367. Broadcast Event là gì và trường hợp sử dụng chính của nó là gì?
**Mức độ:** `Mid-level`

Broadcast Event là một Event triển khai ShouldBroadcast và được tự động gửi đến các client frontend đang kết nối qua WebSockets (Pusher, Ably, Laravel WebSockets). Method broadcastOn() định nghĩa các channel nơi Event được broadcast. Trường hợp sử dụng: thông báo thời gian thực, chat, dashboard trực tiếp, thông báo người dùng. Các Broadcast Event có thể được lắng nghe ở frontend bằng Laravel Echo.

### #368. Sự khác biệt giữa channel 'public', 'private' và 'presence' cho Broadcast Event là gì?
**Mức độ:** `Mid-level`

Public channel (Channel) có thể truy cập mà không cần xác thực. Private channel (PrivateChannel) yêu cầu người dùng phải được xác thực và ủy quyền qua routes/channels.php. Presence channel (PresenceChannel) giống private nhưng còn bao gồm danh sách người dùng đang kết nối tới channel, hữu ích để biết 'ai đang online'. Presence channel rất phù hợp cho chat và cộng tác thời gian thực.

### #369. Làm thế nào để tùy chỉnh dữ liệu được gửi khi broadcast một Event?
**Mức độ:** `Mid-level`

Method broadcastWith() trả về một mảng dữ liệu cần broadcast. Mặc định, tất cả thuộc tính public của Event đều được broadcast. Việc định nghĩa broadcastWith() cho phép chọn chính xác dữ liệu nào cần gửi, biến đổi dữ liệu, hoặc ẩn thông tin nhạy cảm. Method broadcastAs() cho phép thay đổi tên Event ở phía frontend (mặc định là tên class).

### #370. Làm thế nào để xử lý lỗi trong một Listener triển khai ShouldQueue?
**Mức độ:** `Mid-level`

Một Listener trong queue có thể dùng trait InteractsWithQueue để truy cập các method fail(), release() và delete(). Method failed($event, $exception) được tự động gọi khi thất bại sau tất cả các lần retry. Định nghĩa các thuộc tính $tries (số lần thử) và $retryAfter (độ trễ giữa các lần thử) cho phép cấu hình retry tự động. Có thể ghi log exception trong failed() để debug.

### #371. Vấn đề nào có thể xảy ra với Events/Listeners và làm thế nào để tránh nó trong môi trường production?
**Mức độ:** `Mid-level`

Vấn đề chính là độ phức tạp ẩn: dispatch một Event có thể kích hoạt nhiều Listener, khiến code khó debug và gây vấn đề hiệu năng nếu quá nhiều Listener đồng bộ được thực thi. Giải pháp: dùng ShouldQueue cho các xử lý dài, giới hạn số Listener trên mỗi Event, ghi tài liệu rõ ràng cho Event, dùng Laravel Telescope để truy vết Event khi phát triển, và giám sát hiệu năng trên production.

### #372. Thực hành tốt nhất để đặt tên Event và Listener trong một ứng dụng Laravel là gì?
**Mức độ:** `Mid-level`

Event nên được đặt tên ở thì quá khứ để chỉ ra điều gì đó đã xảy ra: OrderShipped, UserRegistered, PaymentProcessed. Listener nên được đặt tên bằng một động từ hành động mô tả việc chúng làm: SendShipmentNotification, UpdateInventory, LogPayment. Quy ước này giúp code dễ đọc hơn và dễ hiểu luồng nghiệp vụ hơn. Tránh các tên chung chung như ProcessEvent hay HandleOrder.
