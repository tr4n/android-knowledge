# 15. Quản lý state cơ bản

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#302** (`Mid-level`) — Cách đơn giản nhất để khai báo state cục bộ trong một component Angular là gì?
- **#303** (`Mid-level`) — Đặc điểm chính của một component stateless là gì?
- **#304** (`Mid-level`) — Tại sao sử dụng BehaviorSubject thay vì Subject để quản lý state?
- **#305** (`Mid-level`) — Phương pháp tốt nhất để hiển thị state được quản lý bởi một Angular service là gì?
- **#306** (`Mid-level`) — Làm thế nào để chia sẻ state giữa nhiều component không có quan hệ parent-child?
- **#307** (`Mid-level`) — Tại sao việc không thay đổi trực tiếp state trong một Angular service là quan trọng?
- **#308** (`Mid-level`) — Phương thức nào cho phép cập nhật một đối tượng state theo cách bất biến?
- **#309** (`Mid-level`) — Trong trường hợp nào có thể chấp nhận sử dụng getValue() trên một BehaviorSubject?
- **#310** (`Mid-level`) — Phương pháp tốt nhất để một component con giao tiếp với parent của nó để sửa đổi state là gì?
- **#311** (`Mid-level`) — Lợi thế chính của việc sử dụng async pipe để hiển thị state Observable trong template là gì?
- **#312** (`Mid-level`) — Giá trị ban đầu nào nên được cung cấp cho BehaviorSubject cho state tùy chọn?
- **#313** (`Mid-level`) — Làm thế nào để tạo state dẫn xuất từ một Observable hiện có?
- **#314** (`Mid-level`) — Toán tử RxJS nào cho phép kết hợp nhiều state Observable thành một?
- **#315** (`Mid-level`) — Cấu trúc nào được khuyến nghị cho một service quản lý state đơn giản?
- **#316** (`Mid-level`) — Chiến lược OnPush tương tác với việc quản lý state dựa trên Observable như thế nào?
- **#317** (`Mid-level`) — Làm thế nào để đặt lại state của service về giá trị ban đầu một cách đúng đắn?
- **#318** (`Mid-level`) — Phương pháp nào được khuyến nghị để quản lý state loading và error?
- **#319** (`Mid-level`) — Trong trường hợp nào sử dụng ReplaySubject thay vì BehaviorSubject để quản lý state?
- **#320** (`Mid-level`) — Vai trò chính của smart component trong kiến trúc quản lý state là gì?
- **#321** (`Mid-level`) — Làm thế nào để kiểm thử hiệu quả một service quản lý state với BehaviorSubject?

---

## Câu hỏi & Câu trả lời nhanh

### #302. Cách đơn giản nhất để khai báo state cục bộ trong một component Angular là gì?
**Mức độ:** `Mid-level`

Khai báo một class property trực tiếp trong component là phương pháp đơn giản nhất để quản lý state cục bộ. Cách tiếp cận này hoàn hảo cho dữ liệu chỉ được sử dụng bởi component này và không cần được chia sẻ. Các property tự động có thể truy cập trong template và có thể được sửa đổi trực tiếp.

### #303. Đặc điểm chính của một component stateless là gì?
**Mức độ:** `Mid-level`

Một component stateless không có state nội bộ và chỉ dựa vào @Input để nhận dữ liệu. Các component này hoàn toàn để hiển thị và phát ra event qua @Output để giao tiếp với parent của chúng. Kiến trúc này cải thiện khả năng tái sử dụng và tạo điều kiện thuận lợi cho việc kiểm thử.

### #304. Tại sao sử dụng BehaviorSubject thay vì Subject để quản lý state?
**Mức độ:** `Mid-level`

BehaviorSubject luôn lưu trữ giá trị được phát ra cuối cùng và ngay lập tức gửi nó đến các subscriber mới. Đặc điểm này rất cần thiết cho việc quản lý state vì các component cần truy cập state hiện tại ngay khi chúng khởi tạo, mà không cần chờ đợi một lần phát mới. Subject không giữ giá trị nào và các subscriber mới chỉ nhận được các lần phát trong tương lai.

### #305. Phương pháp tốt nhất để hiển thị state được quản lý bởi một Angular service là gì?
**Mức độ:** `Mid-level`

Hiển thị một Observable chỉ đọc cho phép đóng gói state và ngăn các component sửa đổi trực tiếp. Service giữ BehaviorSubject ở chế độ private và chỉ hiển thị một Observable qua asObservable, đảm bảo kiểm soát hoàn toàn các thay đổi state. Cách tiếp cận này tuân theo nguyên tắc đóng gói và tránh các lỗi khó theo dõi.

### #306. Làm thế nào để chia sẻ state giữa nhiều component không có quan hệ parent-child?
**Mức độ:** `Mid-level`

Tạo một service singleton với providedIn root cho phép chia sẻ state toàn cục có thể truy cập từ bất kỳ component nào trong ứng dụng. Angular đảm bảo chỉ tồn tại một instance duy nhất của service, đảm bảo tính nhất quán của state. Cách tiếp cận này lý tưởng cho dữ liệu người dùng, tùy chọn, hoặc state xác thực được chia sẻ giữa các phần khác nhau của ứng dụng.

### #307. Tại sao việc không thay đổi trực tiếp state trong một Angular service là quan trọng?
**Mức độ:** `Mid-level`

Việc thay đổi trực tiếp state có thể ngăn change detection phát hiện các sửa đổi, đặc biệt với chiến lược OnPush. Tạo một đối tượng mới cho mỗi sửa đổi đảm bảo các tham chiếu thay đổi, kích hoạt change detection. Cách tiếp cận này cũng tạo điều kiện cho việc debug với các công cụ như Redux DevTools và làm cho code dễ dự đoán hơn.

### #308. Phương thức nào cho phép cập nhật một đối tượng state theo cách bất biến?
**Mức độ:** `Mid-level`

Toán tử spread tạo một bản sao nông của đối tượng hiện có và cho phép sửa đổi chỉ các property mong muốn. Cú pháp này đảm bảo tính bất biến bằng cách tạo một đối tượng mới với tham chiếu mới, điều này rất cần thiết cho change detection. Đây là phương pháp ngắn gọn và dễ đọc nhất cho các cập nhật đơn giản.

### #309. Trong trường hợp nào có thể chấp nhận sử dụng getValue() trên một BehaviorSubject?
**Mức độ:** `Mid-level`

getValue chỉ nên được sử dụng trong service để đọc state hiện tại trong quá trình cập nhật đồng bộ. Phương thức này tránh một subscription không cần thiết khi bạn cần giá trị hiện tại để tính giá trị tiếp theo. Tuy nhiên, các component nên luôn sử dụng Observable để duy trì khả năng phản ứng với các thay đổi.

### #310. Phương pháp tốt nhất để một component con giao tiếp với parent của nó để sửa đổi state là gì?
**Mức độ:** `Mid-level`

Phát ra một event qua @Output cho phép component con vẫn ở trạng thái stateless và có thể tái sử dụng. Parent giữ lại trách nhiệm quản lý state và quyết định cách phản ứng với event. Việc phân tách trách nhiệm này tuân theo nguyên tắc luồng dữ liệu một chiều và tạo điều kiện thuận lợi cho việc kiểm thử và bảo trì.

### #311. Lợi thế chính của việc sử dụng async pipe để hiển thị state Observable trong template là gì?
**Mức độ:** `Mid-level`

Async pipe tự động xử lý subscription và unsubscription khi component bị hủy. Điều này ngăn rò rỉ bộ nhớ và đơn giản hóa code bằng cách loại bỏ nhu cầu quản lý thủ công các subscription trong ngOnDestroy. Ngoài ra, nó tự động kích hoạt change detection khi giá trị mới đến.

### #312. Giá trị ban đầu nào nên được cung cấp cho BehaviorSubject cho state tùy chọn?
**Mức độ:** `Mid-level`

Sử dụng null hoặc undefined làm giá trị ban đầu là phương pháp tốt nhất cho state chưa được tải. Điều này cho phép phân biệt rõ ràng giữa sự vắng mặt của dữ liệu và giá trị rỗng hoặc mặc định. Kiểu TypeScript nên phản ánh khả năng này với một kiểu union bao gồm null hoặc undefined để đảm bảo type safety.

### #313. Làm thế nào để tạo state dẫn xuất từ một Observable hiện có?
**Mức độ:** `Mid-level`

Toán tử map cho phép biến đổi các giá trị được phát ra bởi một Observable mà không cần tạo một BehaviorSubject mới. Cách tiếp cận này tạo ra một luồng reactive dẫn xuất tự động cập nhật khi nguồn thay đổi. Nó hiệu suất hơn và dễ bảo trì hơn so với việc tạo một state riêng cần đồng bộ thủ công.

### #314. Toán tử RxJS nào cho phép kết hợp nhiều state Observable thành một?
**Mức độ:** `Mid-level`

combineLatest phát ra một mảng chứa giá trị mới nhất từ mỗi Observable nguồn ngay khi tất cả đã phát ít nhất một lần. Sau đó, nó phát mỗi khi bất kỳ nguồn nào phát một giá trị mới. Lý tưởng để tạo state tổng hợp phụ thuộc vào nhiều nguồn độc lập.

### #315. Cấu trúc nào được khuyến nghị cho một service quản lý state đơn giản?
**Mức độ:** `Mid-level`

Một BehaviorSubject private với các phương thức public để sửa đổi state tuân theo nguyên tắc đóng gói. Service hiển thị một Observable chỉ đọc và cung cấp các phương thức rõ ràng cho mỗi loại sửa đổi. Cấu trúc này tập trung logic nghiệp vụ và đảm bảo tất cả các thay đổi đều đi qua các điểm vào được kiểm soát.

### #316. Chiến lược OnPush tương tác với việc quản lý state dựa trên Observable như thế nào?
**Mức độ:** `Mid-level`

Với OnPush, change detection chỉ kích hoạt khi thay đổi tham chiếu @Input, sự kiện template, hoặc các lần phát Observable được sử dụng với async pipe. Async pipe tự động đánh dấu component để kiểm tra khi Observable phát, làm cho OnPush và Observable hoàn toàn tương thích cho hiệu suất tối ưu.

### #317. Làm thế nào để đặt lại state của service về giá trị ban đầu một cách đúng đắn?
**Mức độ:** `Mid-level`

Gọi next với giá trị ban đầu trên BehaviorSubject là phương pháp chuẩn để đặt lại state. Khuyến nghị lưu trữ giá trị ban đầu trong một hằng số để tái sử dụng. Cách tiếp cận này thông báo cho tất cả subscriber về thay đổi và duy trì khả năng phản ứng của hệ thống.

### #318. Phương pháp nào được khuyến nghị để quản lý state loading và error?
**Mức độ:** `Mid-level`

Tạo một đối tượng state tổng hợp chứa các property data, loading và error cho phép quản lý tất cả các state một cách tập trung và có kiểu. Cấu trúc này tạo điều kiện cho việc hiển thị có điều kiện trong template và ngăn chặn các state không nhất quán. Đây là một pattern phổ biến trong quản lý state hiện đại.

### #319. Trong trường hợp nào sử dụng ReplaySubject thay vì BehaviorSubject để quản lý state?
**Mức độ:** `Mid-level`

ReplaySubject hữu ích khi muốn giữ lịch sử của N giá trị cuối cùng thay vì chỉ giá trị mới nhất. Tuy nhiên, đối với quản lý state đơn giản, BehaviorSubject thường được ưu tiên vì nó yêu cầu giá trị ban đầu và chỉ lưu trữ một giá trị. ReplaySubject phù hợp hơn cho log hoặc event muốn được phát lại.

### #320. Vai trò chính của smart component trong kiến trúc quản lý state là gì?
**Mức độ:** `Mid-level`

Một smart component (hoặc container component) inject các service, quản lý các subscription và điều phối các tương tác state. Sau đó nó truyền dữ liệu đến các presentational component qua @Input và phản ứng với @Output của chúng. Sự phân tách này cải thiện khả năng tái sử dụng của presentational component và tập trung logic nghiệp vụ.

### #321. Làm thế nào để kiểm thử hiệu quả một service quản lý state với BehaviorSubject?
**Mức độ:** `Mid-level`

Subscribe vào Observable được hiển thị và xác minh các giá trị được phát ra cho phép kiểm thử hành vi reactive của service một cách đơn giản và trực tiếp. Các kỹ thuật như subscription đồng bộ hoặc RxJS testing utilities có thể được sử dụng để bắt các lần phát. Cách tiếp cận này kiểm thử giao diện công khai của service mà không phụ thuộc vào chi tiết triển khai.
