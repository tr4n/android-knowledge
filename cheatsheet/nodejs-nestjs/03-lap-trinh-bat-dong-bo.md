# 03. Lập trình bất đồng bộ

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#46** (`Junior`) — Trong NestJS, làm thế nào để biến một controller method thành bất đồng bộ?
- **#47** (`Junior`) — Vấn đề chính của callback trong JavaScript là gì?
- **#48** (`Junior`) — Promise trong JavaScript là gì?
- **#49** (`Junior`) — Ba trạng thái có thể có của một Promise là gì?
- **#50** (`Junior`) — Làm thế nào để xử lý lỗi với Promise?
- **#51** (`Junior`) — Promise.all() làm gì?
- **#52** (`Junior`) — Sự khác biệt giữa Promise.all() và Promise.race() là gì?
- **#53** (`Junior`) — Từ khóa async trước một hàm làm gì?
- **#54** (`Junior`) — Từ khóa await làm gì?
- **#55** (`Junior`) — Làm thế nào để xử lý lỗi với async/await?
- **#56** (`Junior`) — Chúng ta có thể sử dụng await bên ngoài một hàm async không?
- **#57** (`Junior`) — Làm thế nào để thực thi nhiều thao tác bất đồng bộ song song với async/await?
- **#58** (`Junior`) — Một hàm async không có return rõ ràng sẽ trả về gì?
- **#59** (`Junior`) — Làm thế nào để tạo một Promise theo cách thủ công?
- **#60** (`Junior`) — Promise.allSettled() làm gì?
- **#61** (`Junior`) — Sự khác biệt giữa Promise.resolve() và new Promise(resolve => resolve()) là gì?
- **#62** (`Junior`) — Làm thế nào để triển khai timeout cho một Promise?
- **#63** (`Junior`) — Điều gì xảy ra nếu chúng ta ném (throw) một lỗi trong một hàm async?
- **#64** (`Junior`) — Lợi thế chính của async/await so với Promise dùng .then() là gì?
- **#65** (`Junior`) — Làm thế nào để chuyển đổi một hàm callback thành Promise (promisification)?
- **#66** (`Junior`) — Promise.any() làm gì?
- **#67** (`Junior`) — Chúng ta có thể sử dụng await trong vòng lặp for không? Hậu quả là gì?
- **#68** (`Junior`) — Sự khác biệt giữa .then() và await khi lấy kết quả của một Promise là gì?
- **#69** (`Junior`) — Làm thế nào để xử lý nhiều lỗi khác nhau trong một chuỗi Promise?
- **#70** (`Junior`) — Trong NestJS, làm thế nào để biến một controller method thành bất đồng bộ?

---

## Câu hỏi & Câu trả lời nhanh

### #46. Trong NestJS, làm thế nào để biến một controller method thành bất đồng bộ?
**Mức độ:** `Junior`

Thêm từ khóa async trước method và nó sẽ tự động trả về một Promise. NestJS tự động xử lý việc resolve Promise và gửi kết quả đến client. Bạn cũng có thể trả về trực tiếp một Promise mà không cần async nếu cần. NestJS cũng hỗ trợ Observable của RxJS. Sử dụng async/await làm cho code dễ đọc hơn cho các thao tác bất đồng bộ (DB, API bên ngoài, v.v.).

### #47. Vấn đề chính của callback trong JavaScript là gì?
**Mức độ:** `Junior`

Callback hell (kim tự tháp diệt vong) xảy ra khi nhiều thao tác bất đồng bộ được lồng vào nhau, tạo ra code khó đọc và khó bảo trì. Mỗi cấp độ thụt lề làm tăng độ phức tạp. Promise và async/await được giới thiệu để giải quyết vấn đề này bằng cách cho phép viết code bất đồng bộ tuyến tính hơn.

### #48. Promise trong JavaScript là gì?
**Mức độ:** `Junior`

Promise là một object đại diện cho việc hoàn thành (hoặc thất bại) cuối cùng của một thao tác bất đồng bộ và giá trị kết quả của nó. Nó có thể ở một trong ba trạng thái: pending, fulfilled (resolve thành công), hoặc rejected (thất bại với một lỗi). Promise cho phép xâu chuỗi các thao tác bất đồng bộ với .then() và .catch().

### #49. Ba trạng thái có thể có của một Promise là gì?
**Mức độ:** `Junior`

Ba trạng thái của một Promise là pending (đang chờ được resolve hoặc reject), fulfilled (đã resolve thành công với một giá trị), và rejected (thất bại với một lỗi). Một Promise luôn bắt đầu ở trạng thái pending và chỉ có thể chuyển đổi một lần sang fulfilled hoặc rejected. Một khi đã settled (fulfilled hoặc rejected), trạng thái không thể thay đổi.

### #50. Làm thế nào để xử lý lỗi với Promise?
**Mức độ:** `Junior`

Lỗi trong Promise được xử lý bằng .catch() để bắt các trường hợp bị reject trong chuỗi Promise. Bạn có thể thêm .catch() ở bất kỳ đâu trong chuỗi hoặc ở cuối. Một cách thay thế là sử dụng tham số thứ hai của .then(onFulfilled, onRejected). Nếu không có .catch(), một Promise bị reject sẽ gây ra UnhandledPromiseRejectionWarning.

### #51. Promise.all() làm gì?
**Mức độ:** `Junior`

Promise.all() nhận một mảng các Promise và trả về một Promise mới được resolve khi tất cả các Promise trong mảng đã được resolve, với một mảng các giá trị theo cùng thứ tự. Nếu bất kỳ Promise nào bị reject, Promise.all() lập tức reject với lỗi đó (fail-fast). Dùng để thực thi nhiều thao tác song song và chờ tất cả hoàn thành.

### #52. Sự khác biệt giữa Promise.all() và Promise.race() là gì?
**Mức độ:** `Junior`

Promise.all() chờ tất cả các Promise được resolve và trả về một mảng kết quả (hoặc reject nếu bất kỳ cái nào thất bại). Promise.race() trả về ngay khi Promise đầu tiên được settled (resolve hoặc reject), với giá trị hoặc lỗi của nó. Promise.race() hữu ích để triển khai timeout hoặc chọn nguồn nhanh nhất trong nhiều lựa chọn.

### #53. Từ khóa async trước một hàm làm gì?
**Mức độ:** `Junior`

Từ khóa async tự động chuyển đổi một hàm để luôn trả về một Promise. Nếu hàm trả về một giá trị, nó sẽ tự động được bọc trong một Promise đã resolve. Nếu một lỗi được ném ra, nó sẽ được chuyển thành một Promise bị reject. Điều này cho phép sử dụng await bên trong hàm để có cú pháp code bất đồng bộ dễ đọc hơn.

### #54. Từ khóa await làm gì?
**Mức độ:** `Junior`

Từ khóa await tạm dừng việc thực thi hàm async cho đến khi Promise được settled (resolve hoặc reject). Nếu resolve, await trả về giá trị. Nếu reject, await ném ra lỗi có thể được bắt bằng try-catch. await chỉ có thể được sử dụng bên trong một hàm async (ngoại trừ ở top-level trong các module ES6). Điều này làm cho code bất đồng bộ dễ đọc như code đồng bộ.

### #55. Làm thế nào để xử lý lỗi với async/await?
**Mức độ:** `Junior`

Với async/await, sử dụng các khối try-catch để bắt lỗi. Code await mà reject một Promise sẽ ném ra một exception có thể được bắt trong khối catch. Cách này dễ đọc hơn .catch() vì nó giống với xử lý lỗi đồng bộ. Bạn có thể có nhiều khối try-catch hoặc một khối global duy nhất. Nếu không có try-catch, lỗi sẽ lan lên trên và reject Promise được trả về bởi hàm async.

### #56. Chúng ta có thể sử dụng await bên ngoài một hàm async không?
**Mức độ:** `Junior`

Trước đây, await chỉ có thể được sử dụng bên trong một hàm async. Kể từ ES2022, top-level await có sẵn trong các module ES6, cho phép sử dụng await ở cấp root của một module (không phải trong các script cổ điển). Điều này đơn giản hóa việc khởi tạo module bất đồng bộ. Trong tất cả các trường hợp khác, await vẫn yêu cầu phải nằm trong một hàm async.

### #57. Làm thế nào để thực thi nhiều thao tác bất đồng bộ song song với async/await?
**Mức độ:** `Junior`

Để thực thi song song, hãy bắt đầu tất cả các Promise trước mà không có await, sau đó sử dụng Promise.all() với await để chờ tất cả kết quả. Nếu bạn sử dụng await trực tiếp lần lượt, các thao tác sẽ thực thi tuần tự (mỗi await chặn cho đến khi resolve). Mẫu song song hiệu quả hơn nhiều khi các thao tác độc lập với nhau.

### #58. Một hàm async không có return rõ ràng sẽ trả về gì?
**Mức độ:** `Junior`

Một hàm async không có return rõ ràng sẽ tự động trả về Promise.resolve(undefined). Điều này tương đương với return undefined trong một hàm async. Mọi hàm async luôn trả về một Promise, ngay cả khi nó không làm gì bất đồng bộ. Đây là một khác biệt quan trọng so với các hàm thông thường trả về undefined trực tiếp.

### #59. Làm thế nào để tạo một Promise theo cách thủ công?
**Mức độ:** `Junior`

Để tạo một Promise, sử dụng constructor new Promise() nhận một hàm executor với hai tham số resolve và reject. Gọi resolve(value) để resolve Promise với một giá trị, hoặc reject(error) để reject nó với một lỗi. Executor thực thi ngay lập tức và đồng bộ. Mẫu này hữu ích để promisify các API callback hoặc tạo các độ trễ tùy chỉnh.

### #60. Promise.allSettled() làm gì?
**Mức độ:** `Junior`

Promise.allSettled() chờ tất cả các Promise được settled (resolve hoặc reject) và trả về một mảng các object mô tả kết quả của mỗi Promise. Mỗi object chứa status ('fulfilled' hoặc 'rejected') và value (nếu fulfilled) hoặc reason (nếu rejected). Không giống như Promise.all(), nó không bao giờ reject và luôn chờ tất cả các Promise. Hữu ích khi tất cả các thao tác phải hoàn thành, ngay cả khi có lỗi.

### #61. Sự khác biệt giữa Promise.resolve() và new Promise(resolve => resolve()) là gì?
**Mức độ:** `Junior`

Promise.resolve(value) là một phương thức tĩnh tạo trực tiếp một Promise đã resolve với giá trị được cung cấp. Nó ngắn gọn hơn và hiệu quả hơn new Promise(resolve => resolve(value)). Nếu giá trị đã là một Promise, Promise.resolve() trả về nó trực tiếp (hoặc tạo một Promise theo sau nó). Sử dụng Promise.resolve() để nhanh chóng chuyển đổi một giá trị thành Promise hoặc chuẩn hóa một kết quả có thể là Promise hoặc một giá trị.

### #62. Làm thế nào để triển khai timeout cho một Promise?
**Mức độ:** `Junior`

Để thêm timeout, sử dụng Promise.race() với Promise gốc và một Promise timeout reject sau một khoảng trễ. Promise đầu tiên settled sẽ thắng cuộc đua. Nếu timeout đến trước, thao tác được coi là thất bại. Mẫu này rất cần thiết để tránh chờ vô thời hạn các thao tác mạng hoặc I/O có thể bị chặn.

### #63. Điều gì xảy ra nếu chúng ta ném (throw) một lỗi trong một hàm async?
**Mức độ:** `Junior`

Ném (throw) một lỗi trong một hàm async sẽ tự động reject Promise được trả về bởi hàm đó với lỗi đó. Điều này tương đương với return Promise.reject(error). Lỗi có thể được bắt bằng .catch() khi gọi hàm hoặc bằng try-catch nếu hàm được gọi với await. Cơ chế này thống nhất việc xử lý lỗi đồng bộ và bất đồng bộ.

### #64. Lợi thế chính của async/await so với Promise dùng .then() là gì?
**Mức độ:** `Junior`

Async/await cung cấp cú pháp dễ đọc và tuyến tính hơn trông giống như code đồng bộ, trong khi vẫn không chặn. Code dễ debug hơn với stack trace rõ ràng hơn. Các cấu trúc điều khiển (if, for, while) hoạt động tự nhiên. Xử lý lỗi với try-catch trực quan hơn các chuỗi .catch(). Code dễ bảo trì hơn, đặc biệt với các thao tác phức tạp.

### #65. Làm thế nào để chuyển đổi một hàm callback thành Promise (promisification)?
**Mức độ:** `Junior`

Tạo một Promise mới và gọi hàm callback bên trong executor. Trong callback, gọi resolve() khi thành công và reject() khi có lỗi. Node.js cung cấp util.promisify() tự động hóa việc chuyển đổi này cho các hàm tuân theo quy ước (err, result). Promisification cho phép sử dụng các API callback cũ với async/await.

### #66. Promise.any() làm gì?
**Mức độ:** `Junior`

Promise.any() trả về ngay khi một Promise trong mảng được resolve thành công (fulfilled), bỏ qua các trường hợp reject. Nếu tất cả các Promise đều bị reject, Promise.any() reject với một AggregateError chứa tất cả các lỗi. Nó ngược lại với Promise.all(): Promise.any() cần một thành công, Promise.all() cần tất cả thành công. Hữu ích để thử nhiều nguồn thay thế (mẫu fallback).

### #67. Chúng ta có thể sử dụng await trong vòng lặp for không? Hậu quả là gì?
**Mức độ:** `Junior`

Có, chúng ta có thể sử dụng await trong vòng lặp for, điều này thực thi các thao tác tuần tự (lần lượt từng cái). Mỗi lần lặp chờ Promise trước đó được resolve trước khi tiếp tục. Điều này hữu ích khi thứ tự quan trọng hoặc khi mỗi thao tác phụ thuộc vào thao tác trước đó. Để thực thi song song, hãy tạo một mảng các Promise và sử dụng Promise.all().

### #68. Sự khác biệt giữa .then() và await khi lấy kết quả của một Promise là gì?
**Mức độ:** `Junior`

Await tạm dừng việc thực thi hàm async cho đến khi resolve và trả về giá trị trực tiếp. .then() ngay lập tức trả về một Promise mới và thực thi callback khi Promise được resolve. Await tạo ra code tuyến tính và dễ đọc hơn. .then() cho phép chaining nhiều thao tác bất đồng bộ. Cả hai đều non-blocking đối với event loop. Await yêu cầu một hàm async, còn .then() có thể được dùng ở bất cứ đâu.

### #69. Làm thế nào để xử lý nhiều lỗi khác nhau trong một chuỗi Promise?
**Mức độ:** `Junior`

Với .then().catch(), thêm nhiều .catch() ở các vị trí khác nhau trong chuỗi để xử lý các lỗi cụ thể, hoặc kiểm tra loại lỗi trong một .catch() toàn cục duy nhất. Với async/await, sử dụng nhiều khối try-catch lồng nhau hoặc kiểm tra loại lỗi trong catch bằng instanceof. Bạn có thể ném lại (rethrow) một lỗi sau khi xử lý để nó lan truyền lên trên. Sử dụng các lớp lỗi tùy chỉnh để phân biệt các loại lỗi.

### #70. Trong NestJS, làm thế nào để biến một controller method thành bất đồng bộ?
**Mức độ:** `Junior`

Thêm từ khóa async trước method và nó sẽ tự động trả về một Promise. NestJS tự động xử lý việc resolve Promise và gửi kết quả đến client. Bạn cũng có thể trả về trực tiếp một Promise mà không cần async nếu cần. NestJS cũng hỗ trợ Observable của RxJS. Sử dụng async/await làm cho code dễ đọc hơn cho các thao tác bất đồng bộ (DB, API bên ngoài, v.v.).
