# 17. Angular Signals

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#342** (`Mid-level`) — Signal trong Angular là gì?
- **#343** (`Mid-level`) — Làm thế nào để tạo một signal với giá trị ban đầu?
- **#344** (`Mid-level`) — Làm thế nào để đọc giá trị của một signal?
- **#345** (`Mid-level`) — Phương thức nào được sử dụng để thay thế hoàn toàn giá trị của một signal?
- **#346** (`Mid-level`) — Làm thế nào để cập nhật một signal dựa trên giá trị trước đó?
- **#347** (`Mid-level`) — Computed signal là gì?
- **#348** (`Mid-level`) — Làm thế nào để tạo một computed signal phụ thuộc vào nhiều signals?
- **#349** (`Mid-level`) — Effect là gì trong bối cảnh của Angular signals?
- **#350** (`Mid-level`) — Trong bối cảnh nào có thể tạo một effect?
- **#351** (`Mid-level`) — Làm thế nào để tránh vòng lặp vô hạn với effects?
- **#352** (`Mid-level`) — Sự khác biệt giữa signal() và computed() là gì?
- **#353** (`Mid-level`) — Làm thế nào để sử dụng một signal trong Angular template?
- **#354** (`Mid-level`) — Signal inputs trong Angular là gì?
- **#355** (`Mid-level`) — Làm thế nào để làm cho một signal input bắt buộc?
- **#356** (`Mid-level`) — Signal queries (viewChild, contentChild) là gì?
- **#357** (`Mid-level`) — Sự khác biệt chính giữa signals và RxJS Observables là gì?
- **#358** (`Mid-level`) — Làm thế nào để chuyển đổi một Observable thành signal?
- **#359** (`Mid-level`) — Làm thế nào để chuyển đổi một signal thành Observable?
- **#360** (`Mid-level`) — Lợi ích chính của signals cho change detection là gì?
- **#361** (`Mid-level`) — Signals được giới thiệu trong phiên bản Angular nào?

---

## Câu hỏi & Câu trả lời nhanh

### #342. Signal trong Angular là gì?
**Mức độ:** `Mid-level`

Signal là một primitive reactivity được giới thiệu trong Angular 16+ bao bọc một giá trị và tự động thông báo cho consumer khi giá trị đó thay đổi. Không giống RxJS Observables, signals cung cấp cách tiếp cận đơn giản và hiệu năng hơn để quản lý reactive state. Chúng đồng bộ mặc định và tích hợp natively với hệ thống change detection của Angular.

### #343. Làm thế nào để tạo một signal với giá trị ban đầu?
**Mức độ:** `Mid-level`

Hàm signal() nhận giá trị ban đầu làm tham số: signal(0) tạo một signal chứa 0. Signal được trả về là hàm getter có thể được gọi để đọc giá trị. Để sửa đổi giá trị, sử dụng các phương thức set(), update() hoặc mutate(). Cú pháp ngắn gọn và tránh sự dài dòng của BehaviorSubject RxJS.

### #344. Làm thế nào để đọc giá trị của một signal?
**Mức độ:** `Mid-level`

Gọi signal như một hàm: count() trả về giá trị hiện tại. Cú pháp này cho phép Angular tự động track dependencies trong các context reactive (templates, computed, effect). Không giống Observables yêu cầu subscribe() hoặc async pipe, signals cung cấp việc đọc đồng bộ và trực tiếp.

### #345. Phương thức nào được sử dụng để thay thế hoàn toàn giá trị của một signal?
**Mức độ:** `Mid-level`

Phương thức set() thay thế giá trị hiện tại bằng giá trị mới: count.set(10). Cách tiếp cận này lý tưởng khi giá trị mới không phụ thuộc vào giá trị cũ. Đối với các cập nhật dựa trên giá trị trước đó, hãy ưu tiên update(). Phương thức set() tự động kích hoạt change detection cho tất cả consumer của signal.

### #346. Làm thế nào để cập nhật một signal dựa trên giá trị trước đó?
**Mức độ:** `Mid-level`

Sử dụng update() với hàm callback nhận giá trị hiện tại: count.update(v => v + 1). Cách tiếp cận này đảm bảo tính nhất quán trong các cập nhật đồng thời và tránh lỗi đọc/ghi. Nó tương đương với setState(prev => prev + 1) trong React hoặc thao tác map trên Observable.

### #347. Computed signal là gì?
**Mức độ:** `Mid-level`

Computed signal là một signal phái sinh tự động tính giá trị của nó từ các signals khác. Nó chỉ tính lại khi các dependencies thay đổi nhờ vào tracking tự động. Ví dụ: computed(() => count() * 2). Computed signals là lazy (được tính khi cần) và được memoized (cache kết quả đến lần thay đổi dependency tiếp theo).

### #348. Làm thế nào để tạo một computed signal phụ thuộc vào nhiều signals?
**Mức độ:** `Mid-level`

Hàm computed() nhận một hàm đọc nhiều signals: computed(() => firstName() + ' ' + lastName()). Angular tự động track tất cả các lần đọc signal trong hàm và tính lại computed khi bất kỳ dependency nào thay đổi. Không cần khai báo dependencies rõ ràng như useMemo trong React.

### #349. Effect là gì trong bối cảnh của Angular signals?
**Mức độ:** `Mid-level`

Effect là một thao tác tự động thực thi khi các signals nó đọc thay đổi. Được sử dụng cho side effects (logging, API calls, localStorage). Ví dụ: effect(() => console.log(count())). Effects chạy trong injection context và được tự động dọn dẹp khi component bị hủy. Sử dụng tiết kiệm vì chúng có thể tạo vòng lặp vô hạn.

### #350. Trong bối cảnh nào có thể tạo một effect?
**Mức độ:** `Mid-level`

Effects phải được tạo trong injection context: constructor component, hàm inject(), hoặc với tùy chọn {injector} rõ ràng. Điều này cho phép Angular tự động quản lý lifecycle và cleanup. Nếu được tạo ngoài context, hãy truyền injector thủ công: effect(() => {}, {injector: this.injector}).

### #351. Làm thế nào để tránh vòng lặp vô hạn với effects?
**Mức độ:** `Mid-level`

Không bao giờ sửa đổi một signal trong một effect đọc chính signal đó. Angular phát hiện một số vòng lặp và ném lỗi, nhưng không phải tất cả. Ưu tiên computed() cho các biến đổi signal. Nếu cần side effect, sử dụng untracked() để đọc một signal mà không tạo dependency. Hàm này ngăn chặn tracking tự động và tránh vòng lặp vô hạn khi sửa đổi signals.

### #352. Sự khác biệt giữa signal() và computed() là gì?
**Mức độ:** `Mid-level`

signal() tạo một signal writable (có thể sửa đổi qua set/update) lưu trữ state. computed() tạo một signal read-only suy ra giá trị của nó từ các signals khác. Computed là lazy và được memoized, trong khi writable signals lưu trữ giá trị của chúng. Tương tự: signal = biến state, computed = getter được tính tự động.

### #353. Làm thế nào để sử dụng một signal trong Angular template?
**Mức độ:** `Mid-level`

Signal được gọi như một hàm trong template: {{ count() }}. Không cần async pipe không giống Observables. Angular tự động track các lần đọc signal và tối ưu change detection (chỉ các views phụ thuộc vào signal được cập nhật). Cú pháp ngắn gọn hơn | async và tránh các vấn đề với nhiều subscription.

### #354. Signal inputs trong Angular là gì?
**Mức độ:** `Mid-level`

Signal inputs (Angular 17.1+) cho phép khai báo @Input dưới dạng signals với hàm input(): name = input<string>(). Parent truyền giá trị bình thường [name]="value", và component đọc name() như một signal. Lợi ích: reactivity tự động, không cần ngOnChanges, tương thích với computed(). Dần dần thay thế @Input truyền thống.

### #355. Làm thế nào để làm cho một signal input bắt buộc?
**Mức độ:** `Mid-level`

Hàm input.required() tạo các inputs bắt buộc: name = input.required<string>(). Angular kiểm tra tại thời điểm biên dịch rằng parent cung cấp thuộc tính này. Đối với input có giá trị mặc định, sử dụng input('default'). Signal inputs cũng hỗ trợ transforms: input(0, {transform: numberAttribute}) để chuyển đổi thuộc tính string sang number.

### #356. Signal queries (viewChild, contentChild) là gì?
**Mức độ:** `Mid-level`

Signal queries (Angular 17.2+) thay thế @ViewChild/@ContentChild bằng các hàm trả về signals: child = viewChild<ComponentType>('ref'). Signal tự động cập nhật khi query thay đổi (sau ngAfterViewInit). Không cần ngAfterViewInit để đọc giá trị, sử dụng effect() hoặc computed() để phản ứng với các thay đổi. Cú pháp: viewChild.required() cho query bắt buộc.

### #357. Sự khác biệt chính giữa signals và RxJS Observables là gì?
**Mức độ:** `Mid-level`

Signals là đồng bộ, push-pull (có thể đọc bất cứ lúc nào), và tự động quản lý subscriptions. Observables là bất đồng bộ, push-only (yêu cầu subscribe), và cần unsubscribe thủ công. Signals được tối ưu cho local state và change detection, trong khi RxJS xuất sắc với các luồng async phức tạp (HTTP, WebSocket, các sự kiện theo thời gian với debounce/throttle).

### #358. Làm thế nào để chuyển đổi một Observable thành signal?
**Mức độ:** `Mid-level`

Hàm toSignal() từ @angular/core/rxjs-interop chuyển đổi observables thành signals: const data = toSignal(observable$, {initialValue: []}). Signal tự động cập nhật trên mỗi lần phát của Observable. Tùy chọn initialValue được yêu cầu để tránh undefined. Observable tự động được unsubscribed khi injection context bị hủy. Lý tưởng để tích hợp các APIs RxJS hiện có với signals.

### #359. Làm thế nào để chuyển đổi một signal thành Observable?
**Mức độ:** `Mid-level`

Hàm toObservable() từ @angular/core/rxjs-interop chuyển đổi signals thành observables: const obs$ = toObservable(count). Observable phát ra trên mỗi lần thay đổi signal. Hữu ích để tích hợp signals vào các pipes RxJS hiện có hoặc cho các thao tác async phức tạp (switchMap, debounceTime). Observable hoàn thành khi injection context bị hủy.

### #360. Lợi ích chính của signals cho change detection là gì?
**Mức độ:** `Mid-level`

Signals cho phép change detection chi tiết (fine-grained reactivity): chỉ các phần template phụ thuộc vào một signal được cập nhật khi signal thay đổi. Angular có thể vô hiệu hóa Zone.js với signals, cải thiện hiệu năng đáng kể. Trong tương lai, Angular sẽ sử dụng OnPush làm mặc định với signals, làm cho các apps nhanh hơn mà không cần cấu hình thủ công.

### #361. Signals được giới thiệu trong phiên bản Angular nào?
**Mức độ:** `Mid-level`

Signals được giới thiệu trong Angular 16 (tháng 5 năm 2023) dưới dạng developer preview. Angular 17 (tháng 11 năm 2023) đã ổn định API và thêm signal inputs, model inputs và signal queries. Angular 18+ tiếp tục cải thiện hệ sinh thái signals với zoneless apps và RxJS interop tốt hơn. Signals là hướng đi tương lai của Angular, nhưng RxJS vẫn được hỗ trợ cho các trường hợp sử dụng async phức tạp.
