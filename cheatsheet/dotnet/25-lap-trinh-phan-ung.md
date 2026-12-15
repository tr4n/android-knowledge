# 25. Lập trình phản ứng

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#485** (`Senior`) — Interface IObservable<T> trong Reactive Extensions (Rx.NET) là gì?
- **#486** (`Senior`) — Ba phương thức của interface IObserver<T> trong Rx.NET là gì?
- **#487** (`Senior`) — Sự khác biệt chính giữa IEnumerable<T> và IObservable<T> là gì?
- **#488** (`Senior`) — Vai trò của operator Select trong Rx.NET là gì?
- **#489** (`Senior`) — Operator Where hoạt động như thế nào trong Rx.NET?
- **#490** (`Senior`) — Subject<T> trong Rx.NET là gì và khi nào nên dùng nó?
- **#491** (`Senior`) — Sự khác biệt giữa BehaviorSubject<T> và Subject<T> là gì?
- **#492** (`Senior`) — Mục đích của operator SelectMany trong Rx.NET là gì?
- **#493** (`Senior`) — Vai trò của operator Merge trong Rx.NET là gì?
- **#494** (`Senior`) — Operator Buffer trong Rx.NET hoạt động như thế nào?
- **#495** (`Senior`) — Sự khác biệt giữa Hot observable và Cold observable là gì?
- **#496** (`Senior`) — IScheduler trong Rx.NET là gì và nó được dùng để làm gì?
- **#497** (`Senior`) — Khi nào nên dùng ThreadPoolScheduler trong Rx.NET?
- **#498** (`Senior`) — Toán tử Delay hoạt động như thế nào trong Rx.NET?
- **#499** (`Senior`) — ReplaySubject<T> là gì và khi nào nên dùng nó?
- **#500** (`Senior`) — Mục đích của toán tử Throttle (hoặc Sample) trong Rx.NET là gì?
- **#501** (`Senior`) — Làm thế nào để xử lý lỗi trong một observable sequence với Rx.NET?
- **#502** (`Senior`) — Toán tử CombineLatest là gì và khi nào nên dùng nó?
- **#503** (`Senior`) — Toán tử Zip hoạt động như thế nào trong Rx.NET?
- **#504** (`Senior`) — Toán tử DistinctUntilChanged là gì và dùng để làm gì?
- **#505** (`Senior`) — Làm thế nào để dùng toán tử Publish để chuyển một observable Cold thành Hot?
- **#506** (`Senior`) — Backpressure trong lập trình reactive là gì và làm thế nào để xử lý nó trong Rx.NET?
- **#507** (`Senior`) — Sự khác biệt giữa ObserveOn và SubscribeOn trong Rx.NET là gì?
- **#508** (`Senior`) — Tại sao việc dispose các subscription Rx.NET lại quan trọng và làm thế nào để thực hiện?

---

## Câu hỏi & Câu trả lời nhanh

### #485. Interface IObservable<T> trong Reactive Extensions (Rx.NET) là gì?
**Mức độ:** `Senior`

IObservable<T> là interface cơ bản trong Rx.NET đại diện cho một nguồn dữ liệu dựa trên push. Nó cung cấp phương thức Subscribe cho phép các observer đăng ký để nhận thông báo bất đồng bộ. Đây là đối tác reactive của IEnumerable<T>: trong khi IEnumerable kéo (pull) dữ liệu một cách đồng bộ, IObservable đẩy (push) dữ liệu một cách bất đồng bộ tới các subscriber.

### #486. Ba phương thức của interface IObserver<T> trong Rx.NET là gì?
**Mức độ:** `Senior`

IObserver<T> định nghĩa ba phương thức: OnNext(T value) để nhận từng phần tử của chuỗi, OnError(Exception error) để xử lý lỗi và báo hiệu kết thúc chuỗi khi thất bại, và OnCompleted() để cho biết chuỗi đã hoàn thành thành công. Ba phương thức này tạo thành hợp đồng observer, đảm bảo rằng sau OnError hoặc OnCompleted sẽ không có OnNext nào được gọi nữa.

### #487. Sự khác biệt chính giữa IEnumerable<T> và IObservable<T> là gì?
**Mức độ:** `Senior`

IEnumerable<T> là một mô hình pull trong đó bên tiêu thụ yêu cầu dữ liệu một cách đồng bộ với GetEnumerator() và MoveNext(). IObservable<T> là một mô hình push trong đó nguồn đẩy dữ liệu một cách bất đồng bộ tới các subscriber thông qua Subscribe(). IEnumerable chặn thread gọi trong quá trình lặp, trong khi IObservable cho phép các thao tác không chặn và việc kết hợp các sự kiện bất đồng bộ với các operators LINQ.

### #488. Vai trò của operator Select trong Rx.NET là gì?
**Mức độ:** `Senior`

Select là một operator biến đổi, chiếu mỗi phần tử của một observable sequence sang một dạng mới bằng cách áp dụng một hàm. Đây là tương đương reactive của LINQ Select dành cho IEnumerable. Ví dụ, observable.Select(x => x * 2) nhân mỗi giá trị với 2. Select giữ nguyên thứ tự và thời điểm phát trong khi biến đổi giá trị, đồng thời lan truyền lỗi và sự hoàn thành từ nguồn.

### #489. Operator Where hoạt động như thế nào trong Rx.NET?
**Mức độ:** `Senior`

Where là một operator lọc chỉ chuyển tiếp các phần tử của một observable sequence thỏa mãn một vị từ được chỉ định. Nó áp dụng một hàm boolean cho mỗi phần tử và chỉ phát ra những phần tử mà nó trả về true. Operator này duy trì thứ tự phần tử, giữ nguyên thời điểm phát tương đối, và tự động lan truyền OnError và OnCompleted từ nguồn tới các subscriber phía sau.

### #490. Subject<T> trong Rx.NET là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

Subject<T> là một class triển khai cả IObservable<T> lẫn IObserver<T>, đóng vai trò cầu nối giữa hai bên. Nó cho phép đẩy giá trị thủ công bằng OnNext() đồng thời đóng vai trò là nguồn observable mà các observer có thể đăng ký. Hãy dùng Subject khi cần chuyển đổi mã mệnh lệnh sang observable sequence, hoặc để multicast sự kiện thủ công tới nhiều subscriber. Cẩn thận với rò rỉ bộ nhớ nếu các đăng ký không được dispose.

### #491. Sự khác biệt giữa BehaviorSubject<T> và Subject<T> là gì?
**Mức độ:** `Senior`

BehaviorSubject<T> lưu trữ giá trị được phát ra cuối cùng và phát lại ngay lập tức cho các subscriber mới, đảm bảo họ luôn nhận được một giá trị ban đầu. Nó yêu cầu một giá trị ban đầu tại thời điểm khởi tạo. Subject<T> không có bộ nhớ: các subscriber mới chỉ nhận được các giá trị được phát ra sau khi đăng ký. Dùng BehaviorSubject để biểu diễn trạng thái hiện tại như trạng thái kết nối của người dùng, và Subject cho các luồng sự kiện đơn giản.

### #492. Mục đích của operator SelectMany trong Rx.NET là gì?
**Mức độ:** `Senior`

SelectMany (còn gọi là FlatMap) chiếu mỗi phần tử của một observable sequence thành một observable sequence mới, sau đó làm phẳng tất cả các sequence kết quả thành một sequence duy nhất. Nó cần thiết để xử lý các thao tác bất đồng bộ lồng nhau: ví dụ, với mỗi người dùng, thực hiện một lệnh gọi API bất đồng bộ và hợp nhất tất cả kết quả. SelectMany cũng cho phép kết hợp các thao tác phụ thuộc và tự động xử lý tính đồng thời của các observable bên trong.

### #493. Vai trò của operator Merge trong Rx.NET là gì?
**Mức độ:** `Senior`

Merge kết hợp nhiều observable sequence thành một sequence duy nhất bằng cách đan xen các lần phát ra của chúng theo thứ tự thời gian đến. Các phần tử từ tất cả nguồn được chuyển tiếp ngay khi chúng đến, không chờ các nguồn khác. Sequence kết quả hoàn thành khi tất cả các nguồn đã hoàn thành. Nếu một nguồn phát ra OnError, lỗi được lan truyền ngay lập tức và tất cả các nguồn khác bị hủy đăng ký. Merge hữu ích để kết hợp các luồng sự kiện độc lập như nhiều WebSockets.

### #494. Operator Buffer trong Rx.NET hoạt động như thế nào?
**Mức độ:** `Senior`

Buffer tích lũy các phần tử của một observable sequence vào các list và phát ra mỗi list hoàn chỉnh theo một tiêu chí được chỉ định: kích thước cố định, khoảng thời gian, hoặc tín hiệu từ một observable khác. Ví dụ, Buffer(10) nhóm thành các lô 10 phần tử, hoặc Buffer(TimeSpan.FromSeconds(5)) nhóm các phần tử đến trong 5 giây. Nó hữu ích cho xử lý theo lô, giảm tần suất thông báo, hoặc tổng hợp dữ liệu trước khi xử lý.

### #495. Sự khác biệt giữa Hot observable và Cold observable là gì?
**Mức độ:** `Senior`

Một Cold observable chỉ bắt đầu phát ra khi một observer đăng ký và mỗi subscriber nhận được sequence hoàn chỉnh của riêng mình từ đầu. Ví dụ: Observable.Range(1, 10). Một Hot observable phát ra độc lập với các subscription và tất cả subscriber chia sẻ cùng một sequence đang diễn ra. Các subscriber mới chỉ thấy các sự kiện trong tương lai. Ví dụ: Subject<T>, sự kiện UI, hoặc luồng thời gian thực. Dùng Publish() hoặc Share() để chuyển Cold thành Hot.

### #496. IScheduler trong Rx.NET là gì và nó được dùng để làm gì?
**Mức độ:** `Senior`

IScheduler là một abstraction kiểm soát nơi và thời điểm các hành động Rx được thực thi. Nó xác định ngữ cảnh thực thi (thread) và thời điểm của các thao tác bất đồng bộ. IScheduler cung cấp các phương thức Schedule để lập lịch các hành động ngay lập tức, có độ trễ, hoặc tại một thời điểm chính xác. Nó cho phép kiểm soát tính đồng thời, tránh deadlock, và kiểm thử mã liên quan đến thời gian một cách xác định với TestScheduler. Các scheduler phổ biến bao gồm CurrentThreadScheduler, ThreadPoolScheduler, và EventLoopScheduler.

### #497. Khi nào nên dùng ThreadPoolScheduler trong Rx.NET?
**Mức độ:** `Senior`

ThreadPoolScheduler thực thi các action Rx trên các thread của ThreadPool .NET, phù hợp cho các thao tác CPU-bound ngắn và có thể song song hóa. Dùng để chuyển công việc ra khỏi thread UI hoặc thread chính nhằm tránh bị chặn. Ví dụ: Observable.Range(1, 100, Scheduler.ThreadPool) tạo các giá trị trên một thread pool. Cẩn thận với race condition và đồng bộ hóa khi nhiều observable chia sẻ trạng thái có thể thay đổi. Không dùng cho các thao tác I/O-bound dài có thể làm bão hòa pool.

### #498. Toán tử Delay hoạt động như thế nào trong Rx.NET?
**Mức độ:** `Senior`

Delay dịch chuyển theo thời gian tất cả các thông báo của một observable sequence một khoảng thời gian xác định. Nó dùng một scheduler để lập lịch các phát ra bị trì hoãn trên một thread phù hợp. Ví dụ, observable.Delay(TimeSpan.FromSeconds(2)) phát ra mỗi giá trị 2 giây sau khi phát ra ban đầu, giữ nguyên khoảng cách tương đối giữa các phần tử. Delay cũng giữ nguyên thứ tự phát ra và truyền OnCompleted và OnError với cùng độ trễ. Hữu ích để triển khai timeout, debouncing hoặc mô phỏng độ trễ mạng.

### #499. ReplaySubject<T> là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

ReplaySubject<T> là một Subject ghi nhớ N giá trị cuối cùng (hoặc tất cả giá trị, hoặc những giá trị phát ra trong một khoảng thời gian) và phát lại ngay lập tức cho các subscriber mới. Ví dụ: ReplaySubject<int>(3) phát lại 3 giá trị cuối cùng. Hữu ích cho các kịch bản cache, log sự kiện hoặc đồng bộ trạng thái cho các subscriber đến muộn. Cẩn thận với mức tiêu thụ bộ nhớ nếu lưu trữ quá nhiều giá trị. Khác với BehaviorSubject vốn chỉ lưu giá trị cuối cùng.

### #500. Mục đích của toán tử Throttle (hoặc Sample) trong Rx.NET là gì?
**Mức độ:** `Senior`

Throttle chỉ phát ra phần tử cuối cùng của một observable sequence sau một khoảng thời gian không hoạt động xác định, bỏ qua tất cả các phần tử trung gian phát ra quá nhanh. Nó hữu ích để xử lý các sự kiện tần suất cao như nhập liệu của người dùng trong thanh tìm kiếm: đợi 300ms không hoạt động trước khi gửi yêu cầu API. Sample tương tự nhưng phát ra phần tử cuối cùng theo chu kỳ với một khoảng cố định. Các toán tử này giảm tải đáng kể bằng cách lọc các phát ra dư thừa.

### #501. Làm thế nào để xử lý lỗi trong một observable sequence với Rx.NET?
**Mức độ:** `Senior`

Rx.NET cung cấp nhiều toán tử để xử lý lỗi: Catch để bắt một exception và chuyển sang một observable dự phòng, Retry để tự động thử lại N lần khi gặp lỗi, OnErrorResumeNext để tiếp tục với một observable khác sau lỗi. Lỗi có thể được xử lý trong Subscribe với callback onError. Khi OnError được gọi, sequence kết thúc và sẽ không có OnNext nào được phát ra nữa. Luôn xử lý lỗi để tránh các exception không được xử lý làm crash ứng dụng.

### #502. Toán tử CombineLatest là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

CombineLatest kết hợp các giá trị mới nhất từ nhiều observable sequence bằng cách áp dụng một hàm selector và phát ra một kết quả mới mỗi khi ít nhất một trong các nguồn thay đổi. Nó đợi tất cả các nguồn phát ra ít nhất một giá trị trước lần phát đầu tiên. Hữu ích để kết hợp nhiều trạng thái phản ứng: ví dụ, chỉ kích hoạt nút Submit nếu cả tên VÀ email đều hợp lệ. Khác với Zip vốn phát ra theo các cặp chỉ số tương ứng, CombineLatest phát lại mỗi khi nguồn thay đổi.

### #503. Toán tử Zip hoạt động như thế nào trong Rx.NET?
**Mức độ:** `Senior`

Zip kết hợp các phần tử từ nhiều sequence observable thành các tuple theo chỉ số tương ứng: phần tử thứ 1 của mỗi nguồn tạo thành tuple thứ 1, phần tử thứ 2 của mỗi nguồn tạo thành tuple thứ 2, v.v. Một tuple chỉ được phát ra khi tất cả các nguồn đã phát ra tại chỉ số tương ứng. Sequence kết quả hoàn tất khi nguồn ngắn nhất hoàn tất. Hữu ích để đồng bộ các luồng thời gian khác nhau hoặc kết hợp kết quả theo các cặp có thứ tự. Khác với CombineLatest vốn phát lại mỗi khi có thay đổi.

### #504. Toán tử DistinctUntilChanged là gì và dùng để làm gì?
**Mức độ:** `Senior`

DistinctUntilChanged lọc các phần tử trùng lặp liên tiếp bằng cách chỉ chuyển tiếp một phần tử nếu nó khác với phần tử trước đó. Ví dụ, sequence 1, 1, 2, 2, 2, 3, 1 trở thành 1, 2, 3, 1. Hữu ích để tránh xử lý dư thừa trong các UI reactive: nếu một state thay đổi từ A sang A thì không render lại. Mặc định dùng so sánh bằng mặc định nhưng chấp nhận comparer tùy chỉnh. DistinctUntilChanged chỉ so sánh các phần tử liên tiếp, khác với Distinct vốn loại bỏ mọi bản trùng trên toàn bộ sequence.

### #505. Làm thế nào để dùng toán tử Publish để chuyển một observable Cold thành Hot?
**Mức độ:** `Senior`

Publish chuyển một observable Cold thành ConnectableObservable Hot chia sẻ một subscription nguồn duy nhất giữa tất cả người đăng ký. Gọi Publish() trả về một ConnectableObservable chỉ bắt đầu phát ra khi Connect() được gọi. Mọi người đăng ký trước và sau Connect() đều chia sẻ cùng một sequence. Dùng RefCount() sau Publish() để tự động kết nối/ngắt kết nối dựa trên số người đăng ký đang hoạt động. PublishLast, PublishReplay cũng tồn tại cho các hành vi caching khác nhau. Thiết yếu để tránh nhiều side effects như nhiều lệnh gọi HTTP.

### #506. Backpressure trong lập trình reactive là gì và làm thế nào để xử lý nó trong Rx.NET?
**Mức độ:** `Senior`

Backpressure xảy ra khi producer phát ra các event nhanh hơn tốc độ consumer có thể xử lý, gây quá tải bộ nhớ hoặc mất dữ liệu. Rx.NET không có hỗ trợ backpressure native như RxJava, nhưng cung cấp các chiến lược: Throttle/Sample để bỏ qua phần tử, Buffer để tích lũy theo lô, Window để xử lý theo cửa sổ thời gian, hoặc ObserveOn với scheduler để ủy thác cho một thread chuyên dụng. Để kiểm soát chặt chẽ, dùng một channel bất đồng bộ với System.Threading.Channels hoặc IAsyncEnumerable.

### #507. Sự khác biệt giữa ObserveOn và SubscribeOn trong Rx.NET là gì?
**Mức độ:** `Senior`

SubscribeOn chỉ định scheduler nơi subscription ban đầu và việc sinh phần tử diễn ra (ảnh hưởng đến toàn bộ chuỗi upstream). ObserveOn chỉ định scheduler nơi observer nhận các thông báo OnNext, OnError, OnCompleted (chỉ ảnh hưởng downstream). Ví dụ: observable.SubscribeOn(ThreadPool).ObserveOn(UIScheduler) sinh dữ liệu trên một thread pool nhưng thông báo cho UI trên thread UI. SubscribeOn có thể đặt ở bất kỳ đâu, ObserveOn ảnh hưởng kể từ vị trí của nó.

### #508. Tại sao việc dispose các subscription Rx.NET lại quan trọng và làm thế nào để thực hiện?
**Mức độ:** `Senior`

Không dispose các subscription Rx gây rò rỉ bộ nhớ vì observable giữ một tham chiếu đến observer, ngăn cản garbage collection. Subscribe() trả về một IDisposable cần được gọi để hủy subscription. Dùng using để dispose tự động, lưu trong CompositeDisposable để gom nhiều subscription, hoặc dùng TakeUntil để tự động kết thúc khi có một event. Trong các UI, dispose trong OnDestroy/Dispose. Các observable hoàn tất tự nhiên sẽ tự dispose, nhưng các observable vô hạn như Interval thì không.
