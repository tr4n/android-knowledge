# 13. Events & Event Subscribers

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#267** (`Mid-level`) — Vai trò chính của component EventDispatcher trong Symfony là gì?
- **#268** (`Mid-level`) — Sự khác biệt chính giữa Event Listener và Event Subscriber trong Symfony là gì?
- **#269** (`Mid-level`) — Làm thế nào để khai báo một Event Subscriber trong Symfony với interface phù hợp?
- **#270** (`Mid-level`) — Sự kiện kernel nào được kích hoạt đầu tiên khi xử lý một yêu cầu HTTP trong Symfony?
- **#271** (`Mid-level`) — Hệ thống độ ưu tiên sự kiện trong Symfony hoạt động như thế nào?
- **#272** (`Mid-level`) — Làm thế nào để dừng sự lan truyền của event nhằm ngăn các listener tiếp theo thực thi?
- **#273** (`Mid-level`) — Sự kiện kernel nào cho phép biến đổi giá trị trả về của controller mà không phải là Response?
- **#274** (`Mid-level`) — Làm thế nào để tạo một event tùy chỉnh trong Symfony?
- **#275** (`Mid-level`) — Làm thế nào để dispatch một event tùy chỉnh trong Symfony?
- **#276** (`Mid-level`) — Sự kiện kernel.exception được kích hoạt vào lúc nào trong vòng đời của một request?
- **#277** (`Mid-level`) — Làm thế nào để sử dụng thuộc tính #[AsEventListener] để khai báo một listener trong Symfony 6+?
- **#278** (`Mid-level`) — Thứ tự của các sự kiện kernel trong một yêu cầu HTTP thành công ở Symfony là gì?
- **#279** (`Mid-level`) — Làm thế nào để trả về một Response sớm từ một listener của kernel.request?
- **#280** (`Mid-level`) — Interface nào cho phép định nghĩa nhiều phương thức cho cùng một sự kiện trong một Subscriber?
- **#281** (`Mid-level`) — Sự kiện kernel nào cho phép sửa đổi các đối số được truyền vào controller trước khi nó thực thi?
- **#282** (`Mid-level`) — Làm thế nào để truy cập các service trong một Event Subscriber mà không dùng constructor injection?
- **#283** (`Mid-level`) — Sự kiện kernel nào được kích hoạt sau khi Response được gửi đến client?
- **#284** (`Mid-level`) — Làm thế nào để lấy danh sách tất cả các listener đã đăng ký cho một sự kiện cụ thể?
- **#285** (`Mid-level`) — Cách thực hành tốt nhất để đặt tên cho một sự kiện tùy chỉnh trong Symfony là gì?
- **#286** (`Mid-level`) — Làm thế nào để kiểm thử một Event Subscriber một cách độc lập trong unit test?

---

## Câu hỏi & Câu trả lời nhanh

### #267. Vai trò chính của component EventDispatcher trong Symfony là gì?
**Mức độ:** `Mid-level`

Component EventDispatcher triển khai Observer pattern và cho phép tách rời các phần khác nhau của một ứng dụng. Nó tập trung hóa việc quản lý sự kiện bằng cách cho phép listeners phản ứng với các sự kiện được dispatch mà các component không cần biết nhau trực tiếp. Điều này thúc đẩy một kiến trúc mô-đun và có thể mở rộng, nơi các tính năng mới có thể được thêm vào mà không cần sửa đổi mã hiện có.

### #268. Sự khác biệt chính giữa Event Listener và Event Subscriber trong Symfony là gì?
**Mức độ:** `Mid-level`

Một Event Subscriber triển khai EventSubscriberInterface và định nghĩa các sự kiện được lắng nghe thông qua phương thức tĩnh getSubscribedEvents(). Một Listener là một class hoặc callable được cấu hình qua services.yaml hoặc attribute #[AsEventListener]. Subscriber có tính tự mô tả và dễ di chuyển hơn, trong khi Listener mang lại nhiều linh hoạt hơn trong cấu hình bên ngoài.

### #269. Làm thế nào để khai báo một Event Subscriber trong Symfony với interface phù hợp?
**Mức độ:** `Mid-level`

Một Event Subscriber phải triển khai EventSubscriberInterface và định nghĩa phương thức tĩnh getSubscribedEvents() trả về một mảng kết hợp. Các khóa là tên sự kiện và các giá trị có thể là tên phương thức, một mảng gồm phương thức và độ ưu tiên, hoặc một mảng của các mảng cho nhiều phương thức trên cùng một sự kiện.

### #270. Sự kiện kernel nào được kích hoạt đầu tiên khi xử lý một yêu cầu HTTP trong Symfony?
**Mức độ:** `Mid-level`

Sự kiện kernel.request được kích hoạt đầu tiên trong vòng đời của một yêu cầu HTTP. Nó cho phép chặn yêu cầu trước khi routing và thực thi controller. Đây là nơi lý tưởng cho các kiểm tra sơ bộ như xác thực, xác minh token, hoặc chuyển hướng dựa trên các tiêu chí cụ thể.

### #271. Hệ thống độ ưu tiên sự kiện trong Symfony hoạt động như thế nào?
**Mức độ:** `Mid-level`

Độ ưu tiên trong Symfony là các số nguyên, trong đó giá trị cao hơn nghĩa là thực thi sớm hơn. Độ ưu tiên mặc định là 0. Một listener có độ ưu tiên 100 thực thi trước một listener có độ ưu tiên 50, listener này lại thực thi trước một listener có độ ưu tiên 0 hoặc -100. Điều này cho phép kiểm soát chính xác thứ tự thực thi của các listener trên cùng một sự kiện.

### #272. Làm thế nào để dừng sự lan truyền của event nhằm ngăn các listener tiếp theo thực thi?
**Mức độ:** `Mid-level`

Để dừng sự lan truyền, event phải triển khai StoppableEventInterface và listener gọi stopPropagation() trên đối tượng event. Khi đã được gọi, isPropagationStopped() trả về true và dispatcher bỏ qua các listener còn lại. Kỹ thuật này hữu ích khi một listener đã xử lý hoàn toàn tình huống và các listener tiếp theo không nên can thiệp.

### #273. Sự kiện kernel nào cho phép biến đổi giá trị trả về của controller mà không phải là Response?
**Mức độ:** `Mid-level`

Sự kiện kernel.view được kích hoạt khi controller trả về thứ gì đó khác với một đối tượng Response. Nó cho phép các listener biến đổi giá trị trả về này (array, object, string) thành một Response hợp lệ. FOSRestBundle và API Platform sử dụng cơ chế này để tự động chuyển đổi entity sang JSON. Sự kiện này nhận một ViewEvent chứa giá trị trả về của controller.

### #274. Làm thế nào để tạo một event tùy chỉnh trong Symfony?
**Mức độ:** `Mid-level`

Một event tùy chỉnh là một lớp kế thừa Symfony\Contracts\EventDispatcher\Event hoặc đơn giản triển khai interface đó. Lớp này có thể chứa các thuộc tính và phương thức để mang dữ liệu giữa đoạn mã kích hoạt và các listener. Kể từ Symfony 5, việc sử dụng lớp từ gói contracts được khuyến nghị thay vì lớp Event cũ từ thành phần EventDispatcher.

### #275. Làm thế nào để dispatch một event tùy chỉnh trong Symfony?
**Mức độ:** `Mid-level`

Để dispatch một event, hãy tiêm EventDispatcherInterface vào service hoặc controller, sau đó gọi phương thức dispatch() truyền vào đối tượng event. Kể từ Symfony 4.3, đối số đầu tiên là đối tượng event và đối số thứ hai (tùy chọn) là tên event. Nếu không cung cấp tên, FQCN của lớp event được dùng làm tên.

### #276. Sự kiện kernel.exception được kích hoạt vào lúc nào trong vòng đời của một request?
**Mức độ:** `Mid-level`

Sự kiện kernel.exception được kích hoạt khi một exception chưa được bắt bị ném ra trong quá trình xử lý request. Nó cho phép các listener xử lý exception bằng cách tạo một Response phù hợp (trang lỗi, JSON lỗi cho API). Nếu không listener nào thiết lập Response, Symfony sử dụng trình xử lý lỗi mặc định. ExceptionEvent cung cấp quyền truy cập vào exception và cho phép thiết lập một Response.

### #277. Làm thế nào để sử dụng thuộc tính #[AsEventListener] để khai báo một listener trong Symfony 6+?
**Mức độ:** `Mid-level`

Thuộc tính #[AsEventListener] khai báo một listener trực tiếp trên lớp hoặc phương thức mà không cần cấu hình YAML. Bạn có thể chỉ định event, phương thức cần gọi, độ ưu tiên và dispatcher đích. Nếu đặt trên lớp mà không có tham số method, __invoke() sẽ được dùng. Cách tiếp cận này giảm cấu hình và giữ cho mã tự mô tả.

### #278. Thứ tự của các sự kiện kernel trong một yêu cầu HTTP thành công ở Symfony là gì?
**Mức độ:** `Mid-level`

Thứ tự sự kiện kernel cho một yêu cầu thành công là: kernel.request (tiếp nhận), kernel.controller (trước controller), kernel.controller_arguments (đối số đã được giải quyết), sau đó nếu controller không trả về Response: kernel.view. Tiếp theo là kernel.response (trước khi gửi) và cuối cùng là kernel.finish_request và kernel.terminate (sau khi gửi). Sự kiện kernel.exception chỉ xảy ra khi có lỗi.

### #279. Làm thế nào để trả về một Response sớm từ một listener của kernel.request?
**Mức độ:** `Mid-level`

Để rút ngắn quá trình xử lý và trả về một Response ngay lập tức, listener phải gọi setResponse() trên đối tượng RequestEvent. Khi một Response đã được đặt, kernel nhảy thẳng đến kernel.response mà không đi qua routing hay controller. Kỹ thuật này được dùng cho chuyển hướng, chế độ bảo trì, hoặc chặn các yêu cầu không được phép.

### #280. Interface nào cho phép định nghĩa nhiều phương thức cho cùng một sự kiện trong một Subscriber?
**Mức độ:** `Mid-level`

Interface EventSubscriberInterface cho phép định nghĩa nhiều phương thức cho cùng một sự kiện thông qua getSubscribedEvents(). Trả về một mảng các mảng cho sự kiện: ['event' => [['method1', priority1], ['method2', priority2]]]. Mỗi mảng con chứa tên phương thức và tùy chọn là độ ưu tiên của nó. Điều này cho phép phân tách logic thành các phương thức chuyên biệt.

### #281. Sự kiện kernel nào cho phép sửa đổi các đối số được truyền vào controller trước khi nó thực thi?
**Mức độ:** `Mid-level`

Sự kiện kernel.controller_arguments (ControllerArgumentsEvent) được kích hoạt sau khi các đối số được giải quyết và cho phép sửa đổi chúng trước khi controller thực thi. Có thể truy cập các đối số qua getArguments(), sửa đổi và định nghĩa lại qua setArguments(). Sự kiện này hữu ích để tiêm dữ liệu bổ sung hoặc biến đổi các tham số đã được giải quyết.

### #282. Làm thế nào để truy cập các service trong một Event Subscriber mà không dùng constructor injection?
**Mức độ:** `Mid-level`

Tiêm phụ thuộc qua constructor vẫn là phương pháp được khuyến nghị. Tuy nhiên, đối với những trường hợp một service chỉ được dùng trong một số điều kiện nhất định, có thể sử dụng service locator thông qua ServiceSubscriberInterface. Cách này khai báo các service cần thiết và lấy chúng một cách lười (lazy) qua container được tiêm vào, tránh việc khởi tạo không cần thiết các service nặng.

### #283. Sự kiện kernel nào được kích hoạt sau khi Response được gửi đến client?
**Mức độ:** `Mid-level`

Sự kiện kernel.terminate được kích hoạt sau khi Response được gửi đến client. Nó cho phép thực hiện các tác vụ nặng mà không ảnh hưởng đến thời gian phản hồi mà người dùng cảm nhận: gửi email, ghi log, dọn dẹp cache, phân tích. Trình duyệt đã nhận được phản hồi nên các thao tác này là trong suốt. Sự kiện này chỉ khả dụng với một số server nhất định (không có với server tích hợp sẵn của PHP).

### #284. Làm thế nào để lấy danh sách tất cả các listener đã đăng ký cho một sự kiện cụ thể?
**Mức độ:** `Mid-level`

Phương thức getListeners() của EventDispatcher trả về tất cả các listener đã đăng ký cho một sự kiện nhất định, được sắp xếp theo độ ưu tiên. Để gỡ lỗi, lệnh debug:event-dispatcher hiển thị tất cả các listener cùng với độ ưu tiên của chúng. Bạn cũng có thể dùng getListenerPriority() để lấy độ ưu tiên của một listener cụ thể và hasListeners() để kiểm tra xem listener có tồn tại hay không.

### #285. Cách thực hành tốt nhất để đặt tên cho một sự kiện tùy chỉnh trong Symfony là gì?
**Mức độ:** `Mid-level`

Quy ước hiện đại được khuyến nghị là sử dụng FQCN (Fully Qualified Class Name) của lớp sự kiện làm tên. Điều này tránh xung đột tên và làm cho mã rõ ràng hơn. Quy ước cũ sử dụng các chuỗi như 'app.order.created', nhưng FQCN được ưa chuộng vì nó là duy nhất và cho phép tự động hoàn thành. Kể từ Symfony 4.3, nếu không cung cấp tên cho dispatch(), FQCN sẽ được sử dụng tự động.

### #286. Làm thế nào để kiểm thử một Event Subscriber một cách độc lập trong unit test?
**Mức độ:** `Mid-level`

Để kiểm thử một subscriber một cách độc lập, hãy tạo một instance subscriber với các phụ thuộc đã được mock, tạo một sự kiện thử nghiệm, rồi gọi trực tiếp phương thức của subscriber. Bạn cũng có thể dùng một EventDispatcher thực, thêm subscriber, dispatch sự kiện và kiểm tra các tác động. PHPUnit cho phép mock các phụ thuộc và assert các thay đổi trên sự kiện.
