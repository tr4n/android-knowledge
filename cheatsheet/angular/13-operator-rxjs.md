# 13. Operator RxJS

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#256** (`Mid-level`) — Vai trò của operator map trong RxJS là gì?
- **#257** (`Mid-level`) — Vai trò của operator filter trong RxJS là gì?
- **#258** (`Mid-level`) — Làm thế nào để biến đổi một mảng ID thành mảng đối tượng người dùng với map?
- **#259** (`Mid-level`) — Sự khác biệt giữa map của RxJS và map của JavaScript Array là gì?
- **#260** (`Mid-level`) — Làm thế nào để lọc một observable để chỉ nhận các số chẵn?
- **#261** (`Mid-level`) — Sử dụng operator nào để xâu chuỗi map và filter một cách hiệu quả?
- **#262** (`Mid-level`) — Operator map trả về gì nếu hàm biến đổi trả về undefined?
- **#263** (`Mid-level`) — Làm thế nào để trích xuất một thuộc tính cụ thể từ các đối tượng được phát bởi observable?
- **#264** (`Mid-level`) — Hành vi của switchMap khi một giá trị source mới đến là gì?
- **#265** (`Mid-level`) — Sự khác biệt chính giữa switchMap và mergeMap là gì?
- **#266** (`Mid-level`) — Sử dụng operator nào cho các yêu cầu HTTP được kích hoạt bởi tìm kiếm thời gian thực?
- **#267** (`Mid-level`) — Hành vi của concatMap đối với các observable bên trong là gì?
- **#268** (`Mid-level`) — Vai trò của operator debounceTime là gì?
- **#269** (`Mid-level`) — Sự khác biệt giữa debounceTime và throttleTime là gì?
- **#270** (`Mid-level`) — Vai trò của operator distinctUntilChanged là gì?
- **#271** (`Mid-level`) — Làm thế nào để tối ưu hóa tìm kiếm autocomplete với RxJS?
- **#272** (`Mid-level`) — Hành vi của combineLatest với nhiều observable là gì?
- **#273** (`Mid-level`) — Sự khác biệt chính giữa combineLatest và forkJoin là gì?
- **#274** (`Mid-level`) — Sử dụng operator nào để thực thi nhiều yêu cầu HTTP song song và chờ tất cả kết quả?
- **#275** (`Mid-level`) — Hành vi của catchError trong một stream RxJS là gì?
- **#276** (`Mid-level`) — Làm thế nào để xử lý lỗi HTTP mà không làm gián đoạn stream chính?
- **#277** (`Mid-level`) — Điều gì xảy ra nếu một observable trong forkJoin không bao giờ hoàn thành?
- **#278** (`Mid-level`) — Khi nào sử dụng exhaustMap thay vì switchMap?
- **#279** (`Mid-level`) — Làm thế nào để giới hạn số lượng observable bên trong hoạt động đồng thời với mergeMap?

---

## Câu hỏi & Câu trả lời nhanh

### #256. Vai trò của operator map trong RxJS là gì?
**Mức độ:** `Mid-level`

Operator map biến đổi mỗi giá trị được phát ra bởi một observable bằng cách áp dụng một hàm projection. Nó không thay đổi số lượng phát ra hoặc cấu trúc stream, chỉ thay đổi các giá trị riêng lẻ. Operator này là cơ bản cho việc biến đổi dữ liệu, chẳng hạn như chuyển đổi một đối tượng HTTP response thành một mảng các phần tử cụ thể.

### #257. Vai trò của operator filter trong RxJS là gì?
**Mức độ:** `Mid-level`

Operator filter chỉ cho phép các giá trị thỏa mãn điều kiện được xác định bởi một hàm predicate đi qua. Các giá trị không khớp với predicate được bỏ qua và không được phát đến các observer phía sau. Operator này rất cần thiết để giảm luồng dữ liệu chỉ còn các phần tử liên quan.

### #258. Làm thế nào để biến đổi một mảng ID thành mảng đối tượng người dùng với map?
**Mức độ:** `Mid-level`

Operator map áp dụng một hàm biến đổi cho mỗi giá trị được phát ra. Để biến đổi một mảng ID thành các đối tượng, chỉ cần sử dụng map với một hàm tạo các đối tượng mong muốn từ các ID. Cách tiếp cận này phổ biến để làm phong phú dữ liệu thô với các thuộc tính bổ sung hoặc tái cấu trúc chúng theo nhu cầu ứng dụng.

### #259. Sự khác biệt giữa map của RxJS và map của JavaScript Array là gì?
**Mức độ:** `Mid-level`

map của RxJS hoạt động trên các giá trị được phát ra theo thời gian bởi một observable, trong khi Array.map xử lý một mảng hiện có một cách đồng bộ. RxJS map biến đổi mỗi phát ra riêng lẻ trong một stream bất đồng bộ, trong khi Array.map ngay lập tức lặp qua tất cả các phần tử. Sự phân biệt này là cơ bản để hiểu lập trình reactive.

### #260. Làm thế nào để lọc một observable để chỉ nhận các số chẵn?
**Mức độ:** `Mid-level`

Operator filter chấp nhận một hàm predicate trả về boolean. Đối với số chẵn, predicate kiểm tra xem modulo 2 có bằng không không. Chỉ những giá trị mà predicate trả về true mới được phát đến các observer phía sau. Kỹ thuật này thường được sử dụng để xác thực hoặc hạn chế dữ liệu đầu vào.

### #261. Sử dụng operator nào để xâu chuỗi map và filter một cách hiệu quả?
**Mức độ:** `Mid-level`

Hàm pipe cho phép xâu chuỗi nhiều operator một cách dễ đọc và hiệu suất cao. Nó nhận các operator làm đối số và áp dụng chúng tuần tự vào stream. Cách tiếp cận này được ưa thích hơn các lời gọi xâu chuỗi trực tiếp vì nó tạo điều kiện cho composition, tree-shaking và bảo trì mã nguồn.

### #262. Operator map trả về gì nếu hàm biến đổi trả về undefined?
**Mức độ:** `Mid-level`

Operator map phát ra chính xác những gì hàm biến đổi trả về, bao gồm cả undefined. Không giống như filter loại bỏ giá trị, map luôn truyền một giá trị cho mỗi lần phát ra của source. Do đó, điều quan trọng là phải xử lý các trường hợp biên trong hàm biến đổi để tránh các giá trị undefined không mong muốn trong stream.

### #263. Làm thế nào để trích xuất một thuộc tính cụ thể từ các đối tượng được phát bởi observable?
**Mức độ:** `Mid-level`

Operator map lý tưởng để trích xuất các thuộc tính của đối tượng bằng cách sử dụng một hàm truy cập thuộc tính mong muốn. Operator pluck đã tồn tại trước đây nhưng đã bị deprecated để ưu tiên map với destructuring hoặc truy cập thuộc tính trực tiếp. Cách tiếp cận này linh hoạt hơn và cho phép các biến đổi phức tạp hơn nếu cần.

### #264. Hành vi của switchMap khi một giá trị source mới đến là gì?
**Mức độ:** `Mid-level`

switchMap tự động hủy đăng ký với observable bên trong trước đó khi một giá trị source mới đến, sau đó đăng ký với observable mới được tạo. Hành vi này đảm bảo chỉ có một đăng ký bên trong hoạt động tại một thời điểm, do đó tránh được kết quả lỗi thời. Operator này đặc biệt phù hợp cho các yêu cầu tìm kiếm autocomplete.

### #265. Sự khác biệt chính giữa switchMap và mergeMap là gì?
**Mức độ:** `Mid-level`

mergeMap duy trì tất cả các subscription bên trong hoạt động song song mà không hủy bỏ, trong khi switchMap hủy observable trước đó với mỗi lần phát ra mới. mergeMap phù hợp khi tất cả kết quả đều quan trọng bất kể thứ tự, như nhiều thao tác lưu. switchMap phù hợp hơn cho các tìm kiếm chỉ kết quả mới nhất quan trọng.

### #266. Sử dụng operator nào cho các yêu cầu HTTP được kích hoạt bởi tìm kiếm thời gian thực?
**Mức độ:** `Mid-level`

switchMap là operator lý tưởng cho tìm kiếm thời gian thực vì nó tự động hủy yêu cầu trước đó khi người dùng nhập một ký tự mới. Điều này tránh được race condition khi một yêu cầu cũ có thể trả về sau một yêu cầu mới hơn. Kết hợp switchMap với debounceTime tối ưu hóa hiệu suất hơn nữa.

### #267. Hành vi của concatMap đối với các observable bên trong là gì?
**Mức độ:** `Mid-level`

concatMap chờ observable bên trong hiện tại hoàn thành trước khi đăng ký với cái tiếp theo, do đó đảm bảo xử lý tuần tự nghiêm ngặt. Operator này bảo toàn thứ tự phát ra và lý tưởng cho các thao tác phải được thực thi theo thứ tự cụ thể, như giao dịch hoặc upload tuần tự.

### #268. Vai trò của operator debounceTime là gì?
**Mức độ:** `Mid-level`

debounceTime chỉ phát ra một giá trị sau khi một khoảng thời gian được chỉ định đã trôi qua mà không có phát ra mới. Operator này rất cần thiết để hạn chế các cuộc gọi trong quá trình nhập của người dùng, do đó tránh các yêu cầu quá mức. Nó đặt lại bộ đếm thời gian với mỗi giá trị mới, chỉ giữ lại giá trị cuối cùng sau khoảng thời gian im lặng.

### #269. Sự khác biệt giữa debounceTime và throttleTime là gì?
**Mức độ:** `Mid-level`

throttleTime phát ra giá trị đầu tiên rồi bỏ qua các giá trị sau trong khoảng trễ, trong khi debounceTime chờ sự im lặng trước khi phát ra giá trị cuối cùng. throttleTime đảm bảo phát ra ngay lập tức và đều đặn, hữu ích cho sự kiện scroll. debounceTime chờ hoạt động kết thúc, lý tưởng cho trường tìm kiếm.

### #270. Vai trò của operator distinctUntilChanged là gì?
**Mức độ:** `Mid-level`

distinctUntilChanged loại bỏ các phát ra giống hệt nhau liên tiếp bằng cách so sánh mỗi giá trị với giá trị trước đó. Mặc định, nó sử dụng so sánh bằng nghiêm ngặt. Operator này hữu ích để tránh xử lý không cần thiết khi giá trị thực sự không thay đổi, do đó tối ưu hóa hiệu suất stream reactive.

### #271. Làm thế nào để tối ưu hóa tìm kiếm autocomplete với RxJS?
**Mức độ:** `Mid-level`

Kết hợp debounceTime để hạn chế các cuộc gọi khi gõ, distinctUntilChanged để tránh các yêu cầu giống hệt nhau liên tiếp, và switchMap để hủy các yêu cầu lỗi thời tạo nên pattern tối ưu. Sự kết hợp này giảm đáng kể số lượng yêu cầu HTTP trong khi đảm bảo chỉ kết quả liên quan được hiển thị.

### #272. Hành vi của combineLatest với nhiều observable là gì?
**Mức độ:** `Mid-level`

combineLatest phát ra một mảng các giá trị mới nhất từ mỗi observable nguồn khi tất cả đã phát ra ít nhất một lần, sau đó phát ra lại với mỗi lần phát ra mới từ bất kỳ nguồn nào. Operator này lý tưởng để đồng bộ hóa dữ liệu từ nhiều nguồn độc lập cần được kết hợp.

### #273. Sự khác biệt chính giữa combineLatest và forkJoin là gì?
**Mức độ:** `Mid-level`

forkJoin chỉ phát ra một lần khi tất cả các observable nguồn đã hoàn thành, trả về các giá trị cuối cùng của chúng. combineLatest phát ra với mỗi giá trị mới sau khi khởi tạo. forkJoin phù hợp cho các yêu cầu HTTP song song khi chờ tất cả kết quả, trong khi combineLatest phù hợp cho các stream liên tục.

### #274. Sử dụng operator nào để thực thi nhiều yêu cầu HTTP song song và chờ tất cả kết quả?
**Mức độ:** `Mid-level`

forkJoin được thiết kế cho các kịch bản trong đó nhiều observable phải được thực thi song song và tất cả các kết quả đều cần cùng nhau. Nó phát ra một mảng với giá trị cuối cùng từ mỗi observable khi tất cả đã hoàn thành. Lưu ý: nếu một observable thất bại, forkJoin thất bại hoàn toàn.

### #275. Hành vi của catchError trong một stream RxJS là gì?
**Mức độ:** `Mid-level`

catchError chặn các lỗi trong stream và cho phép trả về một observable thay thế hoặc ném lại lỗi. Observable nguồn tự động được hủy đăng ký khi có lỗi. Operator này rất cần thiết cho việc xử lý lỗi một cách duyên dáng, cho phép stream tiếp tục với các giá trị mặc định.

### #276. Làm thế nào để xử lý lỗi HTTP mà không làm gián đoạn stream chính?
**Mức độ:** `Mid-level`

Đặt catchError bên trong flattening operator xử lý lỗi ở cấp độ observable bên trong mà không ảnh hưởng đến stream chính. Bằng cách trả về một giá trị mặc định hoặc observable rỗng, stream bên ngoài tiếp tục hoạt động bình thường cho các phát ra tiếp theo.

### #277. Điều gì xảy ra nếu một observable trong forkJoin không bao giờ hoàn thành?
**Mức độ:** `Mid-level`

Nếu một trong các observable nguồn trong forkJoin không bao giờ hoàn thành, forkJoin sẽ không bao giờ phát ra giá trị. Operator này chờ tất cả các observable hoàn thành trước khi phát ra. Để tránh sự chặn này, nên sử dụng các operator như take hoặc first trên các observable chỉ phát ra một giá trị.

### #278. Khi nào sử dụng exhaustMap thay vì switchMap?
**Mức độ:** `Mid-level`

exhaustMap bỏ qua các giá trị source mới trong khi một observable bên trong đang tiến hành, không giống switchMap hủy bỏ observable đang hoạt động. exhaustMap lý tưởng cho các hành động không nên bị gián đoạn, chẳng hạn như submit form hoặc thanh toán, nơi nhiều lần click nên bị bỏ qua.

### #279. Làm thế nào để giới hạn số lượng observable bên trong hoạt động đồng thời với mergeMap?
**Mức độ:** `Mid-level`

mergeMap chấp nhận một tham số thứ hai tùy chọn xác định số lượng tối đa các observable bên trong hoạt động đồng thời. Khi đạt đến giới hạn, các giá trị mới được xếp hàng. Với giới hạn là 1, hành vi trở nên giống hệt concatMap. Tính năng này cho phép kiểm soát tải tài nguyên.
