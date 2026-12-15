# 04. Components và vòng đời

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#66** (`Junior`) — Lifecycle hook trong Angular là gì?
- **#67** (`Junior`) — ngOnInit được gọi khi nào?
- **#68** (`Junior`) — Sự khác biệt chính giữa ngOnChanges và ngOnInit là gì?
- **#69** (`Junior`) — Tại sao sử dụng ngOnDestroy trong một component?
- **#70** (`Junior`) — Lifecycle hooks được gọi theo thứ tự nào khi tạo một component?
- **#71** (`Junior`) — Khi nào sử dụng ngAfterViewInit?
- **#72** (`Junior`) — Mục đích của decorator @Input trong một component là gì?
- **#73** (`Junior`) — Decorator @Output hoạt động như thế nào?
- **#74** (`Junior`) — Sử dụng kiểu nào với @Output để phát ra sự kiện?
- **#75** (`Junior`) — Đối tượng SimpleChanges được truyền cho ngOnChanges chứa những gì?
- **#76** (`Junior`) — Tại sao ưu tiên ngOnInit hơn constructor cho khởi tạo?
- **#77** (`Junior`) — Làm thế nào để tạo giao tiếp hai chiều giữa cha và con?
- **#78** (`Junior`) — Vai trò của hook ngDoCheck là gì?
- **#79** (`Junior`) — @ViewChild được sử dụng để làm gì trong một component?
- **#80** (`Junior`) — Sự khác biệt giữa ngAfterContentInit và ngAfterViewInit là gì?
- **#81** (`Junior`) — Phương pháp tốt nhất để quản lý subscriptions RxJS trong một component là gì?
- **#82** (`Junior`) — Làm thế nào để đổi tên thuộc tính @Input cho việc sử dụng bên ngoài?
- **#83** (`Junior`) — Chiến lược OnPush change detection ảnh hưởng đến lifecycle hooks như thế nào?
- **#84** (`Junior`) — Lợi thế của việc sử dụng setter với @Input là gì?
- **#85** (`Junior`) — Khi nào sử dụng một service chia sẻ thay vì @Input/@Output?

---

## Câu hỏi & Câu trả lời nhanh

### #66. Lifecycle hook trong Angular là gì?
**Mức độ:** `Junior`

Lifecycle hook là một phương thức đặc biệt được Angular gọi tự động tại các thời điểm quan trọng trong vòng đời của một component hoặc directive. Các hook này cho phép thực thi code tại các giai đoạn cụ thể như tạo, cập nhật hoặc hủy. Các hook phổ biến nhất là ngOnInit, ngOnChanges và ngOnDestroy.

### #67. ngOnInit được gọi khi nào?
**Mức độ:** `Junior`

ngOnInit được gọi một lần sau ngOnChanges đầu tiên, khi tất cả các thuộc tính @Input đã được khởi tạo. Đây là hook lý tưởng để khởi tạo dữ liệu component, bắt đầu subscriptions hoặc gọi services. Nó được ưu tiên hơn constructor cho logic khởi tạo vì tất cả các bindings đều được đảm bảo có sẵn.

### #68. Sự khác biệt chính giữa ngOnChanges và ngOnInit là gì?
**Mức độ:** `Junior`

ngOnChanges được gọi mỗi khi giá trị thuộc tính @Input thay đổi và nhận một đối tượng SimpleChanges chứa giá trị cũ và mới. ngOnInit chỉ được gọi một lần sau lần khởi tạo đầu tiên. Sử dụng ngOnChanges để phản ứng với các thay đổi input và triển khai logic phụ thuộc vào các giá trị @Input. Ưu tiên ngOnInit cho khởi tạo một lần như gọi API hoặc cấu hình ban đầu.

### #69. Tại sao sử dụng ngOnDestroy trong một component?
**Mức độ:** `Junior`

ngOnDestroy là cần thiết để dọn dẹp tài nguyên trước khi hủy component nhằm tránh rò rỉ bộ nhớ. Bạn phải unsubscribe khỏi Observables, tách event listeners, dừng timers và hủy các yêu cầu HTTP đang diễn ra. Không dọn dẹp gây ra rò rỉ bộ nhớ và hành vi không mong muốn.

### #70. Lifecycle hooks được gọi theo thứ tự nào khi tạo một component?
**Mức độ:** `Junior`

Thứ tự trong quá trình tạo là: constructor, ngOnChanges (nếu có @Input), ngOnInit, ngDoCheck, ngAfterContentInit, ngAfterContentChecked, ngAfterViewInit, ngAfterViewChecked. Constructor khởi tạo class, sau đó Angular khởi tạo bindings và gọi các hooks theo thứ tự chính xác này. Hiểu thứ tự này ngăn ngừa các lỗi truy cập dữ liệu sớm.

### #71. Khi nào sử dụng ngAfterViewInit?
**Mức độ:** `Junior`

ngAfterViewInit được gọi một lần sau khi view của component và các view con đã được khởi tạo hoàn toàn. Sử dụng hook này để truy cập các phần tử DOM thông qua @ViewChild, khởi tạo các thư viện bên thứ ba thao tác DOM hoặc đo kích thước phần tử. Truy cập @ViewChild trước hook này sẽ trả về undefined.

### #72. Mục đích của decorator @Input trong một component là gì?
**Mức độ:** `Junior`

@Input cho phép truyền dữ liệu từ component cha sang component con thông qua property binding trong template. Cha sử dụng cú pháp [propertyName]='value' để truyền dữ liệu. Giao tiếp một chiều cha-con này là nền tảng trong kiến trúc Angular để tạo các component có thể tái sử dụng.

### #73. Decorator @Output hoạt động như thế nào?
**Mức độ:** `Junior`

@Output cho phép component con phát ra sự kiện đến cha bằng cách sử dụng EventEmitter. Con gọi eventEmitter.emit(data) và cha lắng nghe với cú pháp (eventName)='handler()'. Giao tiếp con-đến-cha này hoàn thành mẫu giao tiếp một chiều và duy trì tính đóng gói của component.

### #74. Sử dụng kiểu nào với @Output để phát ra sự kiện?
**Mức độ:** `Junior`

EventEmitter là kiểu generic được sử dụng với @Output để tạo các sự kiện tùy chỉnh. Cú pháp là @Output() eventName = new EventEmitter<T>() trong đó T là kiểu dữ liệu được phát ra. EventEmitter mở rộng Subject của RxJS và cung cấp phương thức emit() để kích hoạt sự kiện. Luôn gán kiểu cho EventEmitter để đảm bảo an toàn kiểu.

### #75. Đối tượng SimpleChanges được truyền cho ngOnChanges chứa những gì?
**Mức độ:** `Junior`

SimpleChanges là một đối tượng có khóa là tên của các thuộc tính @Input đã sửa đổi và giá trị là các đối tượng SimpleChange chứa previousValue, currentValue và firstChange. Điều này cho phép so sánh các giá trị cũ và mới để phản ứng thông minh với các thay đổi. Sử dụng firstChange để phát hiện khởi tạo.

### #76. Tại sao ưu tiên ngOnInit hơn constructor cho khởi tạo?
**Mức độ:** `Junior`

Constructor nên đơn giản và chỉ phục vụ cho dependency injection vì các thuộc tính @Input chưa khả dụng. ngOnInit được gọi sau khi tất cả các bindings được khởi tạo, đảm bảo quyền truy cập vào @Input. Ngoài ra, ngOnInit là một phần của vòng đời Angular và cho phép kiểm thử và gỡ lỗi tốt hơn.

### #77. Làm thế nào để tạo giao tiếp hai chiều giữa cha và con?
**Mức độ:** `Junior`

Kết hợp @Input để nhận dữ liệu từ cha và @Output với EventEmitter để phát ra sự kiện đến cha. Cha truyền dữ liệu qua [property] và lắng nghe các thay đổi qua (event). Cách tiếp cận này duy trì tính một chiều của dữ liệu trong khi cho phép phản hồi thông tin. Angular cũng cung cấp cú pháp [(ngModel)] cho two-way binding.

### #78. Vai trò của hook ngDoCheck là gì?
**Mức độ:** `Junior`

ngDoCheck được gọi trong mỗi chu kỳ phát hiện thay đổi và cho phép triển khai logic phát hiện tùy chỉnh cho các thay đổi mà Angular không tự động phát hiện, chẳng hạn như đột biến đối tượng hoặc mảng. Cảnh báo: hook này rất tốn kém vì được gọi thường xuyên. Ưu tiên chiến lược OnPush hoặc Signals để tránh sử dụng nó.

### #79. @ViewChild được sử dụng để làm gì trong một component?
**Mức độ:** `Junior`

@ViewChild cho phép lấy tham chiếu đến phần tử con trong view (phần tử DOM, component con hoặc directive) để truy cập nó trong code TypeScript. Tham chiếu khả dụng trong ngAfterViewInit. Sử dụng @ViewChild để gọi các phương thức trên component con hoặc thao tác DOM trực tiếp nếu cần.

### #80. Sự khác biệt giữa ngAfterContentInit và ngAfterViewInit là gì?
**Mức độ:** `Junior`

ngAfterContentInit được gọi sau khi khởi tạo nội dung được chiếu qua <ng-content>, trong khi ngAfterViewInit được gọi sau khi khởi tạo view của component và các child view. Nội dung được chiếu đến từ cha, view được định nghĩa trong template của component. Sử dụng @ContentChild với ngAfterContentInit và @ViewChild với ngAfterViewInit.

### #81. Phương pháp tốt nhất để quản lý subscriptions RxJS trong một component là gì?
**Mức độ:** `Junior`

Luôn unsubscribe trong ngOnDestroy để tránh rò rỉ bộ nhớ. Các mẫu phổ biến là: lưu trữ subscription và gọi unsubscribe(), sử dụng mẫu takeUntil với một Subject bị hủy trong ngOnDestroy, hoặc sử dụng async pipe trong template tự động xử lý unsubscribe. Async pipe là giải pháp thanh lịch nhất.

### #82. Làm thế nào để đổi tên thuộc tính @Input cho việc sử dụng bên ngoài?
**Mức độ:** `Junior`

Sử dụng alias trong decorator @Input: @Input('externalName') internalName: string. Cha sử dụng [externalName] trong template, nhưng component truy cập thuộc tính thông qua this.internalName. Kỹ thuật này giữ cho API công khai sạch sẽ trong khi có tên nội bộ rõ ràng. Tránh sử dụng alias trừ khi thực sự cần thiết cho khả năng đọc.

### #83. Chiến lược OnPush change detection ảnh hưởng đến lifecycle hooks như thế nào?
**Mức độ:** `Junior`

Với OnPush, Angular chỉ kiểm tra component nếu @Input thay đổi theo tham chiếu, một sự kiện được phát ra hoặc markForCheck được gọi. Các hook như ngDoCheck được kích hoạt ít hơn, cải thiện hiệu suất. ngOnChanges hoạt động bình thường vì nó phụ thuộc vào @Input. OnPush tối ưu hóa đáng kể việc phát hiện thay đổi cho các component có nhiều con.

### #84. Lợi thế của việc sử dụng setter với @Input là gì?
**Mức độ:** `Junior`

Setter @Input cho phép thực thi logic tùy chỉnh mỗi khi giá trị thay đổi, không phụ thuộc vào ngOnChanges. Cú pháp: @Input() set propertyName(value) { /* logic */ }. Hữu ích để chuyển đổi, xác thực hoặc kích hoạt các side effects khi nhận. Setter được gọi trước ngOnChanges và cho phép code dễ đọc hơn cho các phép biến đổi đơn giản.

### #85. Khi nào sử dụng một service chia sẻ thay vì @Input/@Output?
**Mức độ:** `Junior`

Sử dụng một service chia sẻ với BehaviorSubject khi nhiều components không liên quan theo thứ bậc cần chia sẻ dữ liệu, hoặc khi giao tiếp cha-con liên quan đến quá nhiều cấp (tránh prop drilling). Service tập trung trạng thái và đơn giản hóa giao tiếp giữa các components xa nhau. @Input/@Output vẫn được ưu tiên cho các mối quan hệ cha-con trực tiếp.
