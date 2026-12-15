# 16. Change Detection

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#322** (`Mid-level`) — Cơ chế change detection trong Angular là gì?
- **#323** (`Mid-level`) — Vai trò của Zone.js trong Angular change detection là gì?
- **#324** (`Mid-level`) — Sự khác biệt giữa chiến lược Default và OnPush là gì?
- **#325** (`Mid-level`) — Làm cách nào để kích hoạt chiến lược OnPush trên một component?
- **#326** (`Mid-level`) — Mục đích của ChangeDetectorRef trong một component Angular là gì?
- **#327** (`Mid-level`) — Khi nào sử dụng markForCheck() với OnPush?
- **#328** (`Mid-level`) — Sự khác biệt giữa detectChanges() và markForCheck() là gì?
- **#329** (`Mid-level`) — Tại sao tính bất biến của dữ liệu lại quan trọng với OnPush?
- **#330** (`Mid-level`) — Lợi thế của async pipe với OnPush là gì?
- **#331** (`Mid-level`) — detach() và reattach() từ ChangeDetectorRef được sử dụng để làm gì?
- **#332** (`Mid-level`) — Lỗi ExpressionChangedAfterItHasBeenCheckedError có nghĩa là gì?
- **#333** (`Mid-level`) — Chế độ zoneless trong Angular hiện đại là gì?
- **#334** (`Mid-level`) — trackBy tối ưu hiệu năng của ngFor như thế nào?
- **#335** (`Mid-level`) — Những sự kiện nào tự động kích hoạt change detection?
- **#336** (`Mid-level`) — Làm thế nào để xử lý observable subscribe() thủ công với OnPush?
- **#337** (`Mid-level`) — Sự kết hợp nào tối ưu việc render list lớn với change detection?
- **#338** (`Mid-level`) — Angular Signals ảnh hưởng đến change detection như thế nào?
- **#339** (`Mid-level`) — NgZone.runOutsideAngular() được sử dụng để làm gì?
- **#340** (`Mid-level`) — Chiến lược OnPush lan truyền trong cây component như thế nào?
- **#341** (`Mid-level`) — Làm thế nào để xác định các vấn đề hiệu năng liên quan đến change detection?

---

## Câu hỏi & Câu trả lời nhanh

### #322. Cơ chế change detection trong Angular là gì?
**Mức độ:** `Mid-level`

Change detection là quy trình mà Angular phát hiện các thay đổi trong trạng thái ứng dụng và cập nhật DOM tương ứng. Theo mặc định, Angular sử dụng Zone.js để tự động phát hiện các sự kiện bất đồng bộ (clicks, HTTP requests, timers) và kích hoạt việc kiểm tra component từ gốc. Quá trình kiểm tra này duyệt cây component để xác định các sửa đổi cần áp dụng vào DOM.

### #323. Vai trò của Zone.js trong Angular change detection là gì?
**Mức độ:** `Mid-level`

Zone.js là một thư viện vá các API bất đồng bộ gốc của trình duyệt (setTimeout, Promise, addEventListener, v.v.) để chặn việc thực thi của chúng. Khi một thao tác bất đồng bộ hoàn tất, Zone.js thông báo cho Angular, và Angular tự động kích hoạt change detection từ component gốc. Điều này cho phép Angular phát hiện thay đổi mà không cần can thiệp thủ công của lập trình viên.

### #324. Sự khác biệt giữa chiến lược Default và OnPush là gì?
**Mức độ:** `Mid-level`

Chiến lược Default kiểm tra tất cả các component trong cây ở mỗi chu kỳ change detection, điều này có thể tốn kém. OnPush tối ưu bằng cách chỉ kiểm tra một component nếu các input của nó thay đổi (tham chiếu bất biến), nếu một sự kiện được phát ra từ template của nó, nếu async pipe nhận giá trị mới, hoặc nếu markForCheck() được gọi thủ công. OnPush giảm đáng kể số lần kiểm tra và cải thiện hiệu năng.

### #325. Làm cách nào để kích hoạt chiến lược OnPush trên một component?
**Mức độ:** `Mid-level`

Để kích hoạt OnPush, thêm thuộc tính changeDetection trong decorator @Component với giá trị ChangeDetectionStrategy.OnPush. Cấu hình này yêu cầu Angular chỉ kiểm tra component này khi đáp ứng các điều kiện cụ thể (thay đổi input, sự kiện, async pipe hoặc markForCheck thủ công). OnPush thường yêu cầu sử dụng dữ liệu bất biến để hoạt động chính xác.

### #326. Mục đích của ChangeDetectorRef trong một component Angular là gì?
**Mức độ:** `Mid-level`

ChangeDetectorRef cho phép kiểm soát thủ công change detection của một component. Nó cung cấp các phương thức như markForCheck() (đánh dấu component để kiểm tra ở chu kỳ tiếp theo), detectChanges() (buộc kiểm tra ngay lập tức), detach() (gỡ component khỏi cây phát hiện) và reattach() (gắn lại). Rất hữu ích với OnPush để buộc cập nhật sau khi thay đổi trạng thái không được phát hiện tự động.

### #327. Khi nào sử dụng markForCheck() với OnPush?
**Mức độ:** `Mid-level`

markForCheck() cần thiết với OnPush khi trạng thái component thay đổi mà Angular không phát hiện tự động. Ví dụ, trong khi đột biến trực tiếp một đối tượng @Input, cập nhật từ callback bên ngoài (WebSocket, setTimeout ngoài Zone) hoặc thay đổi trạng thái nội bộ không được kích hoạt bởi sự kiện template. markForCheck() đánh dấu component và các tổ tiên của nó để kiểm tra ở chu kỳ tiếp theo mà không buộc phát hiện ngay lập tức.

### #328. Sự khác biệt giữa detectChanges() và markForCheck() là gì?
**Mức độ:** `Mid-level`

detectChanges() ngay lập tức buộc kiểm tra component và các con của nó, bên ngoài chu kỳ change detection thông thường. Hữu ích cho các cập nhật đồng bộ nhưng có thể tạo ra lỗi ExpressionChangedAfterItHasBeenCheckedError. markForCheck() nhẹ hơn: chỉ đánh dấu component và các tổ tiên của nó là dirty cho chu kỳ tiếp theo, mà không buộc kiểm tra ngay lập tức. markForCheck() được ưa chuộng hơn trong hầu hết các trường hợp với OnPush.

### #329. Tại sao tính bất biến của dữ liệu lại quan trọng với OnPush?
**Mức độ:** `Mid-level`

OnPush phát hiện các thay đổi input chỉ bằng so sánh tham chiếu (===), không bằng so sánh sâu. Nếu một đối tượng @Input bị mutate trực tiếp (ví dụ: array.push(), obj.prop = val), tham chiếu của nó vẫn giữ nguyên và OnPush sẽ không kích hoạt kiểm tra. Tính bất biến buộc phải tạo tham chiếu mới (ví dụ: [...array, item], {...obj, prop: val}), điều đảm bảo việc phát hiện bởi OnPush. Điều này cũng cải thiện khả năng dự đoán của mã và tạo điều kiện cho việc gỡ lỗi.

### #330. Lợi thế của async pipe với OnPush là gì?
**Mức độ:** `Mid-level`

Async pipe tự động gọi markForCheck() trên mỗi giá trị mới được phát ra bởi observable hoặc promise, kích hoạt change detection cho component OnPush. Điều này tránh phải quản lý thủ công các subscription và lệnh gọi markForCheck(). Async pipe cũng tự động xử lý unsubscribe khi component bị hủy, ngăn ngừa rò rỉ bộ nhớ. Đây là sự kết hợp lý tưởng cho các component OnPush với dữ liệu bất đồng bộ.

### #331. detach() và reattach() từ ChangeDetectorRef được sử dụng để làm gì?
**Mức độ:** `Mid-level`

detach() ngắt hoàn toàn component khỏi cây change detection, Angular sẽ không còn tự động kiểm tra nó ngay cả với các sự kiện. Hữu ích để tối ưu các component với nhiều cập nhật được kiểm soát thủ công (ví dụ: animation phức tạp, streaming dữ liệu). reattach() kết nối lại component với cây. Giữa hai phương thức, chỉ detectChanges() hoặc markForCheck() mới có thể kích hoạt kiểm tra. Sử dụng cẩn thận vì có thể tạo ra các bug khó debug.

### #332. Lỗi ExpressionChangedAfterItHasBeenCheckedError có nghĩa là gì?
**Mức độ:** `Mid-level`

Lỗi này xảy ra trong môi trường phát triển khi giá trị template thay đổi sau khi Angular đã kiểm tra component này trong chu kỳ hiện tại. Angular thực hiện chu kỳ kiểm tra thứ hai ở chế độ dev để phát hiện loại vấn đề này. Nguyên nhân phổ biến: sửa đổi thuộc tính cha từ ngAfterViewInit của con, hoặc gọi detectChanges() làm sửa đổi các binding đã được kiểm tra. Giải pháp: trì hoãn sửa đổi bằng setTimeout, hoặc dùng markForCheck() thay vì detectChanges().

### #333. Chế độ zoneless trong Angular hiện đại là gì?
**Mức độ:** `Mid-level`

Chế độ zoneless (Angular 14+) cho phép vô hiệu hóa Zone.js và kích hoạt change detection thủ công hoặc thông qua các API phản ứng như Signals. Lợi ích: bundle nhẹ hơn (-30KB), hiệu năng tốt hơn, kiểm soát tốt hơn, khả năng tương tác với các thư viện không phải Angular. Với zoneless, phải dùng markForCheck() một cách rõ ràng hoặc dùng Signals tự động kích hoạt phát hiện. Angular 17+ khuyến nghị Signals như một lựa chọn thay thế cho Zone.js để có tính phản ứng.

### #334. trackBy tối ưu hiệu năng của ngFor như thế nào?
**Mức độ:** `Mid-level`

Theo mặc định, ngFor xác định từng phần tử bằng tham chiếu đối tượng. Nếu list được thay thế bằng một tham chiếu mới với cùng dữ liệu, Angular tạo lại tất cả các phần tử DOM. trackBy cho phép định nghĩa một hàm trả về khóa duy nhất (thường là ID) để xác định từng phần tử. Vì vậy, trong quá trình cập nhật list, Angular sử dụng lại các phần tử DOM hiện có thay vì tạo lại chúng, giảm đáng kể các thao tác DOM và cải thiện hiệu năng, đặc biệt với các list lớn.

### #335. Những sự kiện nào tự động kích hoạt change detection?
**Mức độ:** `Mid-level`

Với chiến lược Default và Zone.js đang hoạt động, tất cả các sự kiện bất đồng bộ đều kích hoạt change detection: sự kiện DOM (click, input, v.v.), timer (setTimeout, setInterval), HTTP request, WebSocket, promise, requestAnimationFrame. Với OnPush, chỉ các sự kiện template của component, thay đổi input theo tham chiếu và phát ra của async pipe mới kích hoạt phát hiện. Zone.js chặn tất cả các sự kiện này tự động trong chế độ Default.

### #336. Làm thế nào để xử lý observable subscribe() thủ công với OnPush?
**Mức độ:** `Mid-level`

Khi dùng subscribe() thủ công trong một component OnPush, cập nhật thuộc tính trong callback không tự động kích hoạt change detection. Phải dùng async pipe (khuyến nghị) hoặc gọi markForCheck() thủ công trong subscribe. Ví dụ: this.data$.subscribe(data => { this.data = data; this.cdr.markForCheck(); }). Async pipe vẫn là giải pháp tốt nhất vì nó tự động xử lý markForCheck() và unsubscribe mà không cần mã bổ sung.

### #337. Sự kết hợp nào tối ưu việc render list lớn với change detection?
**Mức độ:** `Mid-level`

Để tối ưu các list lớn (>100 item), phải kết hợp nhiều kỹ thuật: 1) Sử dụng OnPush trên các component item để hạn chế kiểm tra, 2) Thêm trackBy vào ngFor để tái sử dụng các phần tử DOM hiện có thay vì tạo lại, 3) Dùng CDK virtual scrolling để chỉ render các phần tử hiển thị. Sự kết hợp này giảm đáng kể các thao tác DOM và chu kỳ change detection, cho phép xử lý hàng nghìn item với hiệu năng mượt mà.

### #338. Angular Signals ảnh hưởng đến change detection như thế nào?
**Mức độ:** `Mid-level`

Signals (Angular 16+) là các primitive phản ứng tự động thông báo cho Angular khi có sửa đổi, kích hoạt change detection chỉ trên các component sử dụng các signal này. Khác với Zone.js kiểm tra toàn bộ cây, Signals cho phép phát hiện chi tiết và có mục tiêu. Khi dùng trong template, chúng tự động đánh dấu component để kiểm tra. Signals được thiết kế để hoạt động mà không cần Zone.js (chế độ zoneless) và mang lại hiệu năng tốt hơn RxJS cho trạng thái đồng bộ.

### #339. NgZone.runOutsideAngular() được sử dụng để làm gì?
**Mức độ:** `Mid-level`

runOutsideAngular() thực thi mã bên ngoài Angular Zone, ngăn việc tự động kích hoạt change detection. Rất hữu ích cho các thao tác thường xuyên không cần cập nhật UI: animation 60fps, polling chuyên sâu, scroll listener, mousemove. Sau các thao tác bên ngoài Zone, dùng NgZone.run() hoặc markForCheck() để trở lại Angular và cập nhật view. Cải thiện hiệu năng đáng kể bằng cách tránh các chu kỳ phát hiện không cần thiết.

### #340. Chiến lược OnPush lan truyền trong cây component như thế nào?
**Mức độ:** `Mid-level`

OnPush không tự động lan truyền: mỗi component phải định nghĩa rõ ràng chiến lược của nó. Nếu một cha là OnPush và một con là Default, con sẽ được kiểm tra mỗi chu kỳ ngay cả khi cha không. Nếu một cha là Default và một con là OnPush, con sẽ chỉ được kiểm tra theo các quy tắc của OnPush. Thực hành tốt nhất: dùng OnPush ở mọi nơi để có tính nhất quán, hoặc ít nhất trên các component lá (presentational) với cha Default (smart component). Tránh trộn ngẫu nhiên.

### #341. Làm thế nào để xác định các vấn đề hiệu năng liên quan đến change detection?
**Mức độ:** `Mid-level`

Một số công cụ cho phép profiling change detection: 1) Angular DevTools (tab Profiler) để hiển thị các chu kỳ và thời gian kiểm tra cho từng component, 2) Chrome DevTools Performance với User Timing API để xem flamegraph, 3) ng.profiler.timeChangeDetection() trong console để đo các chu kỳ, 4) Bật enableDebugTools() để có các số liệu chi tiết. Các chỉ số vấn đề: chu kỳ thường xuyên (>10/giây), các component được kiểm tra không cần thiết, thời gian >16ms. Giải pháp: OnPush, trackBy, gỡ component, runOutsideAngular.
