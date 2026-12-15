# 12. Kiến Thức Cơ Bản RxJS

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#234** (`Mid-level`) — Observable trong RxJS là gì?
- **#235** (`Mid-level`) — Sự khác biệt chính giữa Observable và Promise là gì?
- **#236** (`Mid-level`) — Làm thế nào để tạo một Observable đơn giản phát ra các giá trị 1, 2, 3?
- **#237** (`Mid-level`) — Điều gì xảy ra nếu bạn không unsubscribe từ một Observable?
- **#238** (`Mid-level`) — Subject trong RxJS là gì?
- **#239** (`Mid-level`) — Đặc điểm chính của BehaviorSubject là gì?
- **#240** (`Mid-level`) — Sự khác biệt giữa ReplaySubject và BehaviorSubject là gì?
- **#241** (`Mid-level`) — Cold Observable là gì?
- **#242** (`Mid-level`) — Hot Observable là gì?
- **#243** (`Mid-level`) — Cách tốt nhất để unsubscribe khỏi Observable trong một component Angular là gì?
- **#244** (`Mid-level`) — Làm thế nào để tạo một Observable phát ra một giá trị mỗi giây?
- **#245** (`Mid-level`) — Phương thức subscribe() làm gì trên một Observable?
- **#246** (`Mid-level`) — Vai trò của operator pipe() trong RxJS là gì?
- **#247** (`Mid-level`) — Làm thế nào để xử lý lỗi trong một luồng Observable?
- **#248** (`Mid-level`) — Sự khác biệt giữa next(), error() và complete() trong một Observer là gì?
- **#249** (`Mid-level`) — Khi nào sử dụng AsyncSubject?
- **#250** (`Mid-level`) — Làm thế nào để chuyển đổi một Promise thành Observable?
- **#251** (`Mid-level`) — Lợi thế của pattern takeUntil() để quản lý unsubscription là gì?
- **#252** (`Mid-level`) — Tại sao các request HttpClient là cold Observable?
- **#253** (`Mid-level`) — Sự khác biệt giữa unsubscribe() và complete() là gì?
- **#254** (`Mid-level`) — Trong trường hợp nào một Observable complete tự động?
- **#255** (`Mid-level`) — Tại sao sử dụng BehaviorSubject thay vì Subject thông thường để quản lý state trong một service Angular?

---

## Câu hỏi & Câu trả lời nhanh

### #234. Observable trong RxJS là gì?
**Mức độ:** `Mid-level`

Observable là một collection lazy của nhiều giá trị theo thời gian. Nó đại diện cho một luồng dữ liệu có thể phát ra không, một hoặc nhiều giá trị một cách đồng bộ hoặc bất đồng bộ. Không giống như Promise chỉ phát ra một giá trị duy nhất, Observable có thể phát ra nhiều giá trị và hỗ trợ hủy bỏ thông qua unsubscribe.

### #235. Sự khác biệt chính giữa Observable và Promise là gì?
**Mức độ:** `Mid-level`

Observable có thể phát ra nhiều giá trị theo thời gian và có thể hủy bằng unsubscribe, trong khi Promise chỉ phát ra một giá trị duy nhất (resolve hoặc reject) và không thể hủy sau khi bắt đầu. Ngoài ra, Observable là lazy (chỉ thực thi khi subscription) trong khi Promise là eager (thực thi ngay lập tức).

### #236. Làm thế nào để tạo một Observable đơn giản phát ra các giá trị 1, 2, 3?
**Mức độ:** `Mid-level`

Phương thức of() của RxJS tạo một Observable phát ra các giá trị được cung cấp dưới dạng đối số một cách đồng bộ, sau đó complete. Đây là creation operator đơn giản nhất cho các giá trị đã biết. Lựa chọn thay thế: from() để chuyển đổi array/iterable, hoặc new Observable() để kiểm soát hoàn toàn luồng phát.

### #237. Điều gì xảy ra nếu bạn không unsubscribe từ một Observable?
**Mức độ:** `Mid-level`

Không unsubscribe khỏi Observable có thể gây ra memory leak vì subscription tiếp tục lắng nghe các emission ngay cả khi component bị hủy. Điều này giữ các tham chiếu trong bộ nhớ và có thể gây ra các thực thi không mong muốn. Sử dụng các chiến lược như takeUntil, async pipe hoặc DestroyRef để tự động quản lý unsubscription.

### #238. Subject trong RxJS là gì?
**Mức độ:** `Mid-level`

Subject vừa là Observable vừa là Observer. Nó có thể phát ra các giá trị với next() và cho phép nhiều Observer subscribe và nhận cùng các giá trị (multicast). Không giống như Observable thông thường là unicast, Subject chia sẻ cùng một thực thi giữa tất cả các subscriber. Hữu ích cho việc triển khai event bus hoặc chia sẻ dữ liệu.

### #239. Đặc điểm chính của BehaviorSubject là gì?
**Mức độ:** `Mid-level`

BehaviorSubject lưu trữ giá trị được phát cuối cùng và phát lại nó ngay lập tức cho các subscriber mới. Nó yêu cầu giá trị khởi tạo khi tạo. Rất hữu ích để quản lý state được chia sẻ trong các service Angular vì nó đảm bảo mỗi subscriber mới ngay lập tức nhận được giá trị cuối cùng đã biết, ngay cả khi subscribe sau khi phát.

### #240. Sự khác biệt giữa ReplaySubject và BehaviorSubject là gì?
**Mức độ:** `Mid-level`

ReplaySubject có thể lưu trữ và phát lại N giá trị trong quá khứ cho subscriber mới (có thể cấu hình qua buffer size), trong khi BehaviorSubject chỉ lưu trữ và phát lại giá trị cuối cùng. ReplaySubject không yêu cầu giá trị khởi tạo và có thể phát lại lịch sử đầy đủ. Sử dụng ReplaySubject khi lịch sử quan trọng, BehaviorSubject cho state hiện tại đơn giản.

### #241. Cold Observable là gì?
**Mức độ:** `Mid-level`

Cold Observable tạo một thực thi độc lập mới cho mỗi subscriber (unicast). Các giá trị được tạo ra chỉ khi subscription và mỗi subscriber nhận luồng dữ liệu riêng từ đầu. HTTP request trong Angular là cold: mỗi subscription kích hoạt một request mới. Đây là hành vi mặc định của Observable.

### #242. Hot Observable là gì?
**Mức độ:** `Mid-level`

Hot Observable chia sẻ cùng một thực thi giữa tất cả subscriber (multicast) và có thể phát ra các giá trị ngay cả khi không có subscriber. Các subscriber mới chỉ nhận các giá trị được phát sau subscription của họ, không phải trước đó. Ví dụ: DOM events, WebSocket streams, Subject. Được sử dụng khi nguồn dữ liệu là bên ngoài và tiếp tục phát độc lập với các subscription.

### #243. Cách tốt nhất để unsubscribe khỏi Observable trong một component Angular là gì?
**Mức độ:** `Mid-level`

Sử dụng async pipe là phương pháp được khuyến nghị vì nó tự động xử lý subscription và unsubscription khi component bị hủy. Lựa chọn thay thế hiện đại: takeUntilDestroyed() với inject(DestroyRef) trong Angular 16+. Các pattern khác: takeUntil với Subject destroy, hoặc lưu trữ Subscription và unsubscribe trong ngOnDestroy. Async pipe loại bỏ code boilerplate và ngăn chặn memory leak.

### #244. Làm thế nào để tạo một Observable phát ra một giá trị mỗi giây?
**Mức độ:** `Mid-level`

Hàm interval(1000) tạo một Observable phát các số tuần tự (0, 1, 2...) mỗi 1000ms. Lựa chọn thay thế: timer(delay, period) cho delay khởi tạo tùy chỉnh. Các Observable này không bao giờ complete tự nhiên, vì vậy unsubscribe là cần thiết để tránh memory leak. Sử dụng take(n) hoặc takeUntil() để giới hạn phát.

### #245. Phương thức subscribe() làm gì trên một Observable?
**Mức độ:** `Mid-level`

subscribe() kích hoạt thực thi Observable (vì chúng là lazy) và đăng ký callback để phản ứng với các phát (next), lỗi (error) và completion (complete). Nó trả về một đối tượng Subscription cho phép hủy qua unsubscribe(). Không có subscribe(), Observable không làm gì cả. Đó là điểm khởi đầu cho mọi tương tác với luồng Observable.

### #246. Vai trò của operator pipe() trong RxJS là gì?
**Mức độ:** `Mid-level`

pipe() cho phép kết hợp và xâu chuỗi nhiều operator RxJS theo cách dễ đọc và hàm. Nó lấy các operator làm tham số và trả về một Observable mới được biến đổi mà không thay đổi bản gốc (tính bất biến). Phương pháp kết hợp này tạo điều kiện thuận lợi cho việc tạo các pipeline biến đổi dữ liệu phức tạp và có thể bảo trì. Thay thế cú pháp chained methods đã deprecated.

### #247. Làm thế nào để xử lý lỗi trong một luồng Observable?
**Mức độ:** `Mid-level`

Sử dụng callback error trong subscribe() để phản ứng với lỗi, hoặc operator catchError trong pipe() để chặn và xử lý lỗi một cách khai báo. catchError cho phép trả về Observable thay thế hoặc throw lại lỗi. Một lỗi không được xử lý sẽ kết thúc luồng Observable. Best practice: xử lý lỗi ở phía operator thay vì trong subscribe để dễ bảo trì hơn.

### #248. Sự khác biệt giữa next(), error() và complete() trong một Observer là gì?
**Mức độ:** `Mid-level`

next() phát một giá trị mới trong luồng (có thể được gọi nhiều lần), error() báo hiệu lỗi và kết thúc luồng ngay lập tức (terminal), complete() báo hiệu kết thúc bình thường của luồng mà không có lỗi (cũng là terminal). Sau error() hoặc complete(), không có giá trị bổ sung nào có thể được phát. Ba phương thức này tạo thành hợp đồng Observer trong mẫu Observer của RxJS.

### #249. Khi nào sử dụng AsyncSubject?
**Mức độ:** `Mid-level`

AsyncSubject chỉ phát giá trị cuối cùng và chỉ sau khi Subject đã gọi complete(). Nó không truyền bất kỳ giá trị nào cho đến khi luồng kết thúc. Hữu ích khi chỉ có kết quả cuối cùng quan trọng, tương tự như Promise nhưng với khả năng multicast. Trường hợp sử dụng hiếm: các thao tác mà chỉ giá trị cuối cùng có liên quan sau một quy trình hoàn chỉnh.

### #250. Làm thế nào để chuyển đổi một Promise thành Observable?
**Mức độ:** `Mid-level`

Sử dụng from(promise) tạo một Observable phát giá trị resolve của Promise sau đó complete, hoặc phát lỗi nếu Promise bị reject. Lựa chọn thay thế: defer(() => promise) để tạo Promise chỉ khi subscription (lazy evaluation). Hữu ích để tích hợp code async/await hiện có vào pipeline RxJS và hưởng lợi từ các operator biến đổi.

### #251. Lợi thế của pattern takeUntil() để quản lý unsubscription là gì?
**Mức độ:** `Mid-level`

takeUntil(notifier$) cho phép tập trung hóa logic unsubscription bằng cách sử dụng một Subject destroy$ phát trong ngOnDestroy(). Tất cả subscription sử dụng takeUntil tự động unsubscribe khi destroy$ phát. Điều này tránh lưu trữ thủ công từng Subscription và giảm code boilerplate. Pattern có khả năng mở rộng để quản lý nhiều Observable đồng thời. Lựa chọn thay thế hiện đại: takeUntilDestroyed() với DestroyRef.

### #252. Tại sao các request HttpClient là cold Observable?
**Mức độ:** `Mid-level`

Mỗi subscription đến một request HttpClient kích hoạt một request HTTP độc lập mới đến server. Đây là hành vi cold (unicast): nếu hai component subscribe, hai request HTTP được gửi. Để chia sẻ kết quả của một request duy nhất giữa nhiều subscriber, sử dụng operator share() hoặc shareReplay() chuyển cold Observable thành hot Observable (multicast).

### #253. Sự khác biệt giữa unsubscribe() và complete() là gì?
**Mức độ:** `Mid-level`

unsubscribe() được gọi bởi subscriber để dừng nhận các giá trị (unsubscription phía consumer), trong khi complete() được gọi bởi producer để báo hiệu kết thúc luồng bình thường cho tất cả subscriber. unsubscribe() chỉ ảnh hưởng đến subscription cụ thể, complete() kết thúc luồng cho mọi người. Một Observable có thể tiếp tục phát sau unsubscribe (các subscriber khác), nhưng không sau complete().

### #254. Trong trường hợp nào một Observable complete tự động?
**Mức độ:** `Mid-level`

Observable complete tự động trong một số trường hợp: of() và from() complete sau khi phát tất cả giá trị của chúng, các request HttpClient complete sau khi có response, take(n) complete sau n giá trị, first() complete sau giá trị đầu tiên. Nhưng interval(), fromEvent(), Subject thủ công không bao giờ complete tự động và yêu cầu quản lý unsubscription rõ ràng để tránh memory leak.

### #255. Tại sao sử dụng BehaviorSubject thay vì Subject thông thường để quản lý state trong một service Angular?
**Mức độ:** `Mid-level`

BehaviorSubject đảm bảo rằng bất kỳ subscriber mới nào cũng ngay lập tức nhận giá trị state cuối cùng đã biết, ngay cả khi subscribe muộn sau khi phát. Điều này tránh các state undefined ban đầu và đảm bảo tính nhất quán của state trên toàn ứng dụng. Giá trị khởi tạo bắt buộc bắt buộc định nghĩa một state mặc định hợp lệ. Đối với state management, sự đảm bảo đồng bộ hóa ngay lập tức này là điều cần thiết cho trải nghiệm người dùng.
