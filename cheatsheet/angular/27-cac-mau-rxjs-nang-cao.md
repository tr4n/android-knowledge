# 27. Các mẫu RxJS nâng cao

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#552** (`Senior`) — Sự khác biệt chính giữa switchMap và mergeMap khi xử lý các yêu cầu HTTP đồng thời là gì?
- **#553** (`Senior`) — Khi nào nên dùng concatMap thay vì mergeMap để xử lý hàng đợi hành động của người dùng?
- **#554** (`Senior`) — Higher-order observable là gì và tại sao cần toán tử flattening?
- **#555** (`Senior`) — Nên dùng toán tử nào để tự động hủy tìm kiếm đang diễn ra khi người dùng nhập mới?
- **#556** (`Senior`) — exhaustMap khác switchMap như thế nào trong xử lý các yêu cầu quan trọng?
- **#557** (`Senior`) — Trong ứng dụng chat, nên dùng toán tử nào để đảm bảo thứ tự thời gian của các tin nhắn được gửi?
- **#558** (`Senior`) — Tại sao mergeMap có thể gây ra vấn đề bộ nhớ với số lượng lớn các observable bên trong đồng thời?
- **#559** (`Senior`) — Sự khác biệt giữa cold observable và hot observable là gì?
- **#560** (`Senior`) — Tại sao dùng shareReplay(1) thay vì share() để cache kết quả yêu cầu HTTP?
- **#561** (`Senior`) — Vấn đề của đoạn code sau là gì và làm thế nào để sửa nó bằng share operator? const data$ = http.get('/api').pipe(map(transform)); data$.subscribe(); data$.subscribe();
- **#562** (`Senior`) — Sự khác biệt giữa shareReplay({ bufferSize: 1, refCount: true }) và shareReplay(1) là gì?
- **#563** (`Senior`) — Khi nào nên dùng publish() với connect() thay vì share()?
- **#564** (`Senior`) — Sự khác biệt giữa catchError và retry trong xử lý lỗi RxJS là gì?
- **#565** (`Senior`) — Làm thế nào để triển khai chiến lược retry với backoff theo cấp số nhân trong RxJS?
- **#566** (`Senior`) — Tại sao catchError phải luôn trả về observable và không bao giờ throw lỗi?
- **#567** (`Senior`) — Trong ứng dụng thời gian thực, làm thế nào để xử lý kết nối lại WebSocket tự động với retry giới hạn?
- **#568** (`Senior`) — Sự khác biệt giữa retryWhen và retry(n) trong xử lý các lỗi mạng không liên tục là gì?
- **#569** (`Senior`) — Backpressure trong RxJS là gì và throttleTime giúp quản lý nó như thế nào?
- **#570** (`Senior`) — Làm thế nào để tạo một toán tử RxJS tùy chỉnh có thể tái sử dụng?
- **#571** (`Senior`) — Trong autocomplete, tại sao kết hợp debounceTime và distinctUntilChanged?
- **#572** (`Senior`) — Làm thế nào để ngăn memory leak với các đăng ký trong component Angular?
- **#573** (`Senior`) — Sự khác biệt giữa auditTime và throttleTime để giới hạn phát của observable là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #552. Sự khác biệt chính giữa switchMap và mergeMap khi xử lý các yêu cầu HTTP đồng thời là gì?
**Mức độ:** `Senior`

switchMap hủy các yêu cầu trước khi có giá trị mới đến, trong khi mergeMap duy trì tất cả các đăng ký hoạt động đồng thời. Trong thanh tìm kiếm, switchMap tự động hủy các yêu cầu đang chạy khi có đầu vào mới, ngăn kết quả lỗi thời. mergeMap phù hợp với các hành động độc lập đều phải hoàn tất, như tải lên file song song.

### #553. Khi nào nên dùng concatMap thay vì mergeMap để xử lý hàng đợi hành động của người dùng?
**Mức độ:** `Senior`

concatMap đảm bảo thứ tự thực thi bằng cách chờ mỗi observable bên trong hoàn tất trước khi xử lý cái tiếp theo, trong khi mergeMap xử lý tất cả hành động song song mà không đảm bảo thứ tự. Dùng concatMap cho các thao tác quan trọng cần thứ tự nghiêm ngặt, như giao dịch ngân hàng tuần tự hoặc gửi tin nhắn chat. mergeMap phù hợp cho các hành động độc lập có thể chạy song song.

### #554. Higher-order observable là gì và tại sao cần toán tử flattening?
**Mức độ:** `Senior`

Higher-order observable là một observable phát ra các observable khác. Ví dụ, một observable click phát ra một observable yêu cầu HTTP cho mỗi lần click. Không có toán tử flattening (switchMap, mergeMap, concatMap), bạn sẽ có cấu trúc lồng nhau Observable<Observable<T>> không thể sử dụng trực tiếp. Các toán tử flattening tự động đăng ký vào các observable bên trong và phát giá trị của chúng trong luồng chính.

### #555. Nên dùng toán tử nào để tự động hủy tìm kiếm đang diễn ra khi người dùng nhập mới?
**Mức độ:** `Senior`

switchMap tự động hủy đăng ký vào observable bên trong trước đó khi có giá trị mới đến. Trong trường tìm kiếm, mỗi lần gõ phím kích hoạt một yêu cầu HTTP mới và switchMap hủy yêu cầu trước nếu vẫn đang chạy. Điều này ngăn các race condition khi kết quả cũ đến sau kết quả mới hơn. Kết hợp với debounceTime để tối ưu số lượng yêu cầu.

### #556. exhaustMap khác switchMap như thế nào trong xử lý các yêu cầu quan trọng?
**Mức độ:** `Senior`

exhaustMap bỏ qua các giá trị mới khi observable bên trong đang hoạt động, trong khi switchMap hủy observable trước để xử lý giá trị mới. exhaustMap lý tưởng để ngăn gửi form trùng lặp: nếu người dùng nhấp Submit nhiều lần, chỉ yêu cầu đầu tiên được xử lý và các nhấp chuột tiếp theo bị bỏ qua cho đến khi yêu cầu hoàn tất. switchMap sẽ hủy yêu cầu đang chạy, điều này có vấn đề với các thao tác quan trọng.

### #557. Trong ứng dụng chat, nên dùng toán tử nào để đảm bảo thứ tự thời gian của các tin nhắn được gửi?
**Mức độ:** `Senior`

concatMap đảm bảo thứ tự thực thi bằng cách chờ mỗi lần gửi hoàn tất trước khi xử lý tin nhắn tiếp theo. Điều này đảm bảo các tin nhắn đến máy chủ theo đúng thứ tự người dùng đã gửi, ngay cả khi một số yêu cầu chậm hơn. mergeMap sẽ xử lý tin nhắn song song, có nguy cơ đến không đúng thứ tự. switchMap sẽ hủy các tin nhắn trước, điều này không chấp nhận được trong chat.

### #558. Tại sao mergeMap có thể gây ra vấn đề bộ nhớ với số lượng lớn các observable bên trong đồng thời?
**Mức độ:** `Senior`

mergeMap duy trì tất cả các đăng ký hoạt động đồng thời không giới hạn mặc định, tạo ra khả năng rò rỉ bộ nhớ nếu hàng nghìn observable bên trong vẫn hoạt động. Ví dụ, một luồng sự kiện nhanh kích hoạt các yêu cầu HTTP có thể tạo ra hàng trăm đăng ký đồng thời. Giải pháp: dùng mergeMap với tham số concurrent (ví dụ: mergeMap(fn, 5)) để giới hạn tối đa 5 đăng ký hoạt động, hoặc chọn switchMap nếu chỉ giá trị mới nhất quan trọng.

### #559. Sự khác biệt giữa cold observable và hot observable là gì?
**Mức độ:** `Senior`

Cold observable tạo một lần thực thi mới cho mỗi đăng ký (unicast), trong khi hot observable chia sẻ cùng một lần thực thi giữa tất cả các đăng ký (multicast). Các yêu cầu HTTP là cold: mỗi lần subscribe kích hoạt một yêu cầu mới. Một sự kiện DOM như click là hot: tất cả người đăng ký nhận cùng một sự kiện. Chuyển đổi cold sang hot yêu cầu một toán tử sharing như share(), shareReplay() hoặc publish().

### #560. Tại sao dùng shareReplay(1) thay vì share() để cache kết quả yêu cầu HTTP?
**Mức độ:** `Senior`

shareReplay(1) lưu giá trị được phát cuối cùng và phát lại ngay lập tức cho người đăng ký mới, ngay cả sau khi observable nguồn hoàn tất. share() chỉ chia sẻ thực thi khi có người đăng ký hoạt động, nhưng đăng ký mới sau khi unsubscribe chung sẽ kích hoạt yêu cầu HTTP mới. shareReplay(1) lý tưởng để cache dữ liệu tham chiếu hiếm khi thay đổi, tránh các yêu cầu mạng không cần thiết.

### #561. Vấn đề của đoạn code sau là gì và làm thế nào để sửa nó bằng share operator? const data$ = http.get('/api').pipe(map(transform)); data$.subscribe(); data$.subscribe();
**Mức độ:** `Senior`

Đoạn code này kích hoạt hai yêu cầu HTTP giống hệt nhau vì http.get() là cold observable: mỗi subscribe tạo một lần thực thi mới. Giải pháp: thêm share() hoặc shareReplay(1) vào pipe để chuyển observable thành hot và chia sẻ cùng yêu cầu giữa hai người đăng ký. Với shareReplay(1), giá trị được cache và các đăng ký tiếp theo không kích hoạt yêu cầu bổ sung, ngay cả sau khi hoàn tất.

### #562. Sự khác biệt giữa shareReplay({ bufferSize: 1, refCount: true }) và shareReplay(1) là gì?
**Mức độ:** `Senior`

shareReplay(1) giữ giá trị trong bộ nhớ vô thời hạn, ngay cả khi không có người đăng ký hoạt động, có thể gây rò rỉ bộ nhớ. shareReplay({ bufferSize: 1, refCount: true }) reset khi tất cả người đăng ký hủy đăng ký, cho phép thực thi mới trong lần đăng ký tiếp theo. refCount: true được khuyến nghị để ngăn rò rỉ bộ nhớ trong các component Angular thường xuyên bị hủy và tạo lại.

### #563. Khi nào nên dùng publish() với connect() thay vì share()?
**Mức độ:** `Senior`

publish() với connect() cho phép kiểm soát thủ công thời điểm thực thi bắt đầu, độc lập với đăng ký. Điều này hữu ích để chuẩn bị nhiều người đăng ký trước khi khởi động một nguồn tốn kém (như WebSocket), đảm bảo không người đăng ký nào bỏ lỡ các giá trị đầu tiên. share() tự động bắt đầu khi đăng ký đầu tiên, có nguy cơ người đăng ký muộn bỏ lỡ giá trị. publish() yêu cầu gọi connect() rõ ràng để bắt đầu.

### #564. Sự khác biệt giữa catchError và retry trong xử lý lỗi RxJS là gì?
**Mức độ:** `Senior`

catchError chặn một lỗi và trả về một observable thay thế, cho phép luồng tiếp tục hoặc kết thúc một cách duyên dáng. retry tự động đăng ký lại observable nguồn một số lần nhất định sau khi có lỗi, hy vọng lần thử tiếp theo thành công. Dùng retry cho các lỗi tạm thời (mạng không ổn định) và catchError để xử lý các lỗi xác định hoặc cung cấp giá trị mặc định. Kết hợp cả hai: retry rồi catchError nếu tất cả các lần thử thất bại.

### #565. Làm thế nào để triển khai chiến lược retry với backoff theo cấp số nhân trong RxJS?
**Mức độ:** `Senior`

Dùng retryWhen với timer và delay tăng theo cấp số nhân: chờ 1 giây sau lỗi đầu tiên, 2 giây sau lần hai, 4 giây sau lần ba, v.v. Backoff theo cấp số nhân ngăn quá tải máy chủ bị lỗi và tôn trọng các thực hành rate limiting. Toán tử mergeMap cho phép chuyển mỗi lỗi thành độ trễ theo thời gian. Lựa chọn thay thế: dùng thư viện retry-backoff cho triển khai sẵn sàng với jitter ngẫu nhiên.

### #566. Tại sao catchError phải luôn trả về observable và không bao giờ throw lỗi?
**Mức độ:** `Senior`

catchError chuyển luồng lỗi thành luồng giá trị, cho phép pipeline RxJS tiếp tục. Nếu catchError throw lỗi thay vì trả về observable, nó phá vỡ chuỗi phản ứng và lỗi trở nên không được xử lý. Trả về of(defaultValue) cung cấp giá trị dự phòng. Trả về throwError(newError) truyền lỗi đã chuyển đổi. Trả về EMPTY hoàn tất luồng một cách im lặng. Luôn trả về observable để duy trì thành phần hàm.

### #567. Trong ứng dụng thời gian thực, làm thế nào để xử lý kết nối lại WebSocket tự động với retry giới hạn?
**Mức độ:** `Senior`

Dùng retryWhen với delay và giới hạn số lần thử qua take. Chờ 2 giây giữa mỗi lần thử, giới hạn tối đa 5 lần thử, sau đó truyền lỗi cuối cùng nếu tất cả các lần thử thất bại. Đối với backoff theo cấp số nhân, kết hợp với scan để tích lũy số lần thử và tính delay tăng dần. Thêm tap để log mỗi lần thử kết nối lại. Kết hợp với catchError cuối cùng để xử lý thất bại xác định và hiển thị thông báo người dùng.

### #568. Sự khác biệt giữa retryWhen và retry(n) trong xử lý các lỗi mạng không liên tục là gì?
**Mức độ:** `Senior`

retry(n) đăng ký lại ngay vào nguồn n lần mà không có delay hoặc logic điều kiện. retryWhen cung cấp kiểm soát hoàn toàn: thêm delay giữa các lần thử, triển khai backoff theo cấp số nhân, lọc một số lỗi để không retry (ví dụ: 404), hoặc thêm logic nghiệp vụ. Đối với các lỗi mạng không liên tục, retryWhen với delay tránh làm quá tải mạng với các yêu cầu tức thì. retry(n) chỉ phù hợp cho các trường hợp đơn giản không có delay.

### #569. Backpressure trong RxJS là gì và throttleTime giúp quản lý nó như thế nào?
**Mức độ:** `Senior`

Backpressure xảy ra khi nguồn phát giá trị nhanh hơn khả năng xử lý của người tiêu thụ, tạo ra điểm nghẽn. throttleTime giới hạn phát bằng cách chỉ cho một giá trị qua mỗi khoảng thời gian, bỏ qua các giá trị trung gian. Ví dụ, throttleTime(300) trên các sự kiện scroll phát tối đa một giá trị mỗi 300ms, giảm đáng kể các thao tác tốn kém. Lựa chọn thay thế: debounceTime chờ sự im lặng, throttleTime phát định kỳ.

### #570. Làm thế nào để tạo một toán tử RxJS tùy chỉnh có thể tái sử dụng?
**Mức độ:** `Senior`

Tạo một hàm trả về một hàm toán tử chấp nhận một Observable nguồn và trả về một Observable đã được biến đổi. Toán tử nhận observable nguồn và trả về một observable mới được biến đổi qua pipe. Dùng pipe bên trong để kết hợp các toán tử RxJS hiện có. Ví dụ cụ thể: tạo toán tử retryWithBackoff bao bọc logic retry với delay theo cấp số nhân. Sau đó dùng như bất kỳ toán tử RxJS chuẩn nào trong chuỗi pipe. Đánh kiểu chính xác với generics TypeScript để đảm bảo an toàn kiểu.

### #571. Trong autocomplete, tại sao kết hợp debounceTime và distinctUntilChanged?
**Mức độ:** `Senior`

debounceTime(300) chờ người dùng ngừng gõ 300ms trước khi phát, giảm các yêu cầu HTTP trong khi gõ nhanh. distinctUntilChanged() lọc các giá trị giống nhau liên tiếp, tránh yêu cầu nếu người dùng gõ, xóa, sau đó gõ lại cùng văn bản. Sự kết hợp tối ưu hóa đáng kể: không yêu cầu trong khi gõ nhanh nhờ debounceTime, và không yêu cầu trùng lặp nhờ distinctUntilChanged. Thứ tự quan trọng: distinctUntilChanged sau debounceTime.

### #572. Làm thế nào để ngăn memory leak với các đăng ký trong component Angular?
**Mức độ:** `Senior`

Nhiều chiến lược: dùng async pipe (khuyến nghị, tự xử lý unsubscribe), lưu các đăng ký và unsubscribe trong ngOnDestroy, dùng pattern takeUntil với Subject bị hủy trong ngOnDestroy, hoặc dùng DestroyRef với takeUntilDestroyed() (Angular 16+). Async pipe an toàn nhất vì khai báo. takeUntil(destroy$) mạnh mẽ để xử lý nhiều đăng ký. Không bao giờ quên unsubscribe, nếu không các callback vẫn còn trong bộ nhớ ngay cả sau khi component bị hủy.

### #573. Sự khác biệt giữa auditTime và throttleTime để giới hạn phát của observable là gì?
**Mức độ:** `Senior`

throttleTime phát giá trị đầu tiên rồi bỏ qua các giá trị sau trong khoảng thời gian. auditTime chờ kết thúc khoảng thời gian rồi phát giá trị cuối nhận được trong khoảng đó. Trên các sự kiện scroll nhanh, throttleTime(1000) phát ngay rồi chờ 1s, trong khi auditTime(1000) chờ 1s rồi phát vị trí scroll gần nhất. auditTime đảm bảo phát trạng thái cuối cùng cập nhật nhất, throttleTime phản ứng nhanh hơn nhưng có thể bỏ lỡ trạng thái cuối cùng.
