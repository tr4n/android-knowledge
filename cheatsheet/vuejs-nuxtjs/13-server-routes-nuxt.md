# 13. Server Routes Nuxt

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#244** (`Mid-level`) — Cần tạo file trong thư mục nào để expose một API route truy cập được tại /api/users?
- **#245** (`Mid-level`) — Nên dùng hàm nào để định nghĩa event handler trong một API route của Nuxt?
- **#246** (`Mid-level`) — H3 là gì trong ngữ cảnh server routes của Nuxt?
- **#247** (`Mid-level`) — Làm thế nào để truy cập query parameters trong một API route của Nuxt?
- **#248** (`Mid-level`) — Cấu trúc tệp đúng để tạo một API route động /api/users/[id] là gì?
- **#249** (`Mid-level`) — Hàm nào cho phép đọc phần thân (body) của một request POST trong một API route?
- **#250** (`Mid-level`) — Làm thế nào để lấy một tham số động trong route /api/posts/[slug]?
- **#251** (`Mid-level`) — Sự khác biệt chính giữa getQuery và readBody là gì?
- **#252** (`Mid-level`) — Làm thế nào để trả về lỗi HTTP 404 với thông báo tùy chỉnh trong một route API?
- **#253** (`Mid-level`) — Phương thức HTTP nào nên được sử dụng để tạo một tài nguyên mới thông qua REST API?
- **#254** (`Mid-level`) — Làm thế nào để xử lý các phương thức HTTP khác nhau trong cùng một tệp route API?
- **#255** (`Mid-level`) — Đặt tệp middleware cần chạy trước tất cả các route API ở đâu?
- **#256** (`Mid-level`) — Làm thế nào để xác thực dữ liệu của yêu cầu POST bằng Zod trong một route API?
- **#257** (`Mid-level`) — Hàm nào cho phép sửa đổi mã trạng thái của một phản hồi HTTP mà không làm gián đoạn quá trình thực thi?
- **#258** (`Mid-level`) — Đâu là cách thực hành tốt nhất để xử lý lỗi phân tích body trong một route API?
- **#259** (`Mid-level`) — Làm thế nào để thêm một header tùy chỉnh vào phản hồi HTTP trong một route API?
- **#260** (`Mid-level`) — Sự khác biệt giữa server middleware và event handler trong Nuxt là gì?
- **#261** (`Mid-level`) — Làm thế nào để triển khai phân trang tối ưu trong route API GET /api/posts?
- **#262** (`Mid-level`) — Nên ưu tiên cách tiếp cận nào để xác thực các yêu cầu trong các route API?
- **#263** (`Mid-level`) — Làm thế nào để tối ưu hiệu năng của một route API thực hiện nhiều truy vấn cơ sở dữ liệu?

---

## Câu hỏi & Câu trả lời nhanh

### #244. Cần tạo file trong thư mục nào để expose một API route truy cập được tại /api/users?
**Mức độ:** `Mid-level`

Các API route trong Nuxt được tạo trong thư mục server/api/. Mỗi file export một event handler sẽ tự động truy cập được qua /api/ theo sau là tên file. Quy ước này giúp cấu trúc rõ ràng các endpoint backend đồng thời tận dụng được hot-reload và type-safety của Nuxt.

### #245. Nên dùng hàm nào để định nghĩa event handler trong một API route của Nuxt?
**Mức độ:** `Mid-level`

Hàm defineEventHandler là API chính để tạo route handler trong Nuxt. Nó cung cấp một event context có kiểu, cho phép truy cập các tiện ích H3 để thao tác với request và response. Hàm này thay thế API eventHandler cũ và tích hợp tốt hơn với hệ thống kiểu của Nuxt.

### #246. H3 là gì trong ngữ cảnh server routes của Nuxt?
**Mức độ:** `Mid-level`

H3 là một framework HTTP tối giản, là nền tảng cho engine server của Nuxt. Nó cung cấp một bộ tiện ích để xử lý request và response HTTP một cách hiệu quả và an toàn về kiểu. H3 được thiết kế nhẹ, nhanh và tương thích với nhiều môi trường runtime khác nhau như Node.js, Workers và Deno.

### #247. Làm thế nào để truy cập query parameters trong một API route của Nuxt?
**Mức độ:** `Mid-level`

Hàm getQuery tự động trích xuất query parameters từ URL và trả về dưới dạng một đối tượng có kiểu. Ví dụ, với một request tới /api/users?role=admin&active=true, getQuery trả về một đối tượng có các thuộc tính role và active. Cách tiếp cận này an toàn hơn so với truy cập thủ công vào URL thô.

### #248. Cấu trúc tệp đúng để tạo một API route động /api/users/[id] là gì?
**Mức độ:** `Mid-level`

Các route động trong Nuxt sử dụng quy ước dấu ngoặc vuông để định nghĩa các phân đoạn biến. Một tệp có tên [id].ts trong server/api/users/ sẽ tự động bắt phần động của URL. Tham số id sau đó có thể truy cập được thông qua getRouterParams. Quy ước này nhất quán với hệ thống định tuyến trang của Nuxt.

### #249. Hàm nào cho phép đọc phần thân (body) của một request POST trong một API route?
**Mức độ:** `Mid-level`

Hàm readBody tự động phân tích (parse) phần thân request theo Content-Type của nó và trả về dữ liệu dưới dạng đối tượng JavaScript. Nó xử lý JSON, form-data và các định dạng phổ biến khác một cách tự nhiên. Đây là cách tiếp cận được khuyến nghị vì nó tránh việc thao tác stream thủ công và tự động xử lý các lỗi phân tích.

### #250. Làm thế nào để lấy một tham số động trong route /api/posts/[slug]?
**Mức độ:** `Mid-level`

Hàm getRouterParams trích xuất các tham số động được định nghĩa trong dấu ngoặc vuông ở tên tệp. Nó trả về một đối tượng chứa tất cả các phân đoạn động của route. Ví dụ, với /api/posts/hello-world, getRouterParams sẽ trả về một đối tượng có slug bằng hello-world. Hàm này khác với getQuery, vốn xử lý các query string.

### #251. Sự khác biệt chính giữa getQuery và readBody là gì?
**Mức độ:** `Mid-level`

getQuery trích xuất các tham số có trong URL sau dấu hỏi, trong khi readBody đọc dữ liệu được gửi trong body của yêu cầu HTTP. Query parameters hiển thị trong URL và bị giới hạn kích thước, trong khi body có thể chứa lượng dữ liệu lớn và không hiển thị trong URL. Dùng getQuery cho bộ lọc và phân trang, readBody cho dữ liệu biểu mẫu và payload phức tạp.

### #252. Làm thế nào để trả về lỗi HTTP 404 với thông báo tùy chỉnh trong một route API?
**Mức độ:** `Mid-level`

Hàm createError của H3 cho phép tạo các lỗi HTTP có cấu trúc với mã trạng thái và thông báo. Nó dừng quá trình thực thi của handler và tự động trả về phản hồi lỗi cho client. Cách tiếp cận này được ưu tiên hơn setResponseStatus vì nó dừng xử lý ngay lập tức và tránh thực thi mã không cần thiết sau khi lỗi xảy ra.

### #253. Phương thức HTTP nào nên được sử dụng để tạo một tài nguyên mới thông qua REST API?
**Mức độ:** `Mid-level`

POST là phương thức HTTP tiêu chuẩn để tạo tài nguyên mới trong REST API. Nó gửi dữ liệu trong body của yêu cầu và thường trả về tài nguyên đã tạo với status 201. POST không idempotent, khác với PUT vốn được dùng cho cập nhật toàn bộ hoặc tạo mới với ID đã định trước.

### #254. Làm thế nào để xử lý các phương thức HTTP khác nhau trong cùng một tệp route API?
**Mức độ:** `Mid-level`

Nuxt tự động phát hiện phương thức HTTP và thực thi handler tương ứng nếu tệp export các hàm được đặt tên theo quy ước. Ví dụ, export const GET cho các yêu cầu GET, export const POST cho POST. Bạn cũng có thể kiểm tra event.method thủ công trong một handler duy nhất, nhưng cách tiếp cận bằng named exports rõ ràng hơn và được hưởng lợi từ tree-shaking.

### #255. Đặt tệp middleware cần chạy trước tất cả các route API ở đâu?
**Mức độ:** `Mid-level`

Các middleware máy chủ toàn cục được đặt trong thư mục server/middleware/. Chúng tự động chạy trước tất cả các handler của route API và cho phép triển khai các tính năng xuyên suốt như xác thực, ghi log hoặc xác thực header. Các middleware được thực thi theo thứ tự bảng chữ cái của tên tệp.

### #256. Làm thế nào để xác thực dữ liệu của yêu cầu POST bằng Zod trong một route API?
**Mức độ:** `Mid-level`

Cách tiếp cận được khuyến nghị là đọc body bằng readBody, sau đó dùng schema.parse để xác thực dữ liệu. Nếu xác thực thất bại, Zod ném ra một exception có thể được bắt để trả về lỗi HTTP 400 bằng createError. Việc xác thực phía máy chủ này rất quan trọng vì các xác thực phía client có thể bị bỏ qua.

### #257. Hàm nào cho phép sửa đổi mã trạng thái của một phản hồi HTTP mà không làm gián đoạn quá trình thực thi?
**Mức độ:** `Mid-level`

setResponseStatus cho phép thiết lập mã trạng thái HTTP của phản hồi trong khi vẫn tiếp tục thực thi handler. Điều này hữu ích cho các trường hợp thành công không chuẩn như 201 cho việc tạo mới hoặc 204 cho việc xóa không có nội dung. Ngược lại, createError ngắt thực thi ngay lập tức và nên được dùng cho các lỗi.

### #258. Đâu là cách thực hành tốt nhất để xử lý lỗi phân tích body trong một route API?
**Mức độ:** `Mid-level`

Bao readBody trong một try/catch cho phép bắt các lỗi phân tích JSON không hợp lệ và trả về lỗi HTTP 400 rõ ràng. Nếu không xử lý như vậy, một lỗi 500 sẽ được trả về, điều này không đúng vì vấn đề đến từ phía client. Cách tiếp cận này cải thiện trải nghiệm của nhà phát triển bằng cách cung cấp thông báo lỗi rõ ràng và mã trạng thái phù hợp.

### #259. Làm thế nào để thêm một header tùy chỉnh vào phản hồi HTTP trong một route API?
**Mức độ:** `Mid-level`

Hàm setResponseHeader của H3 cho phép thêm hoặc sửa đổi các header phản hồi. Nó nhận event, tên header và giá trị của nó. Hàm này hữu ích để thiết lập các header cache, CORS hoặc metadata tùy chỉnh. Các header phải được thiết lập trước khi phần thân của phản hồi được gửi đi.

### #260. Sự khác biệt giữa server middleware và event handler trong Nuxt là gì?
**Mức độ:** `Mid-level`

Server middleware chạy trước tất cả các event handler và có thể chỉnh sửa request hoặc dừng quá trình xử lý sớm. Chúng mang tính toàn cục và hữu ích cho việc xác thực hoặc logging. Event handler dành riêng cho một route và xử lý logic nghiệp vụ của route đó. Một middleware có thể gọi next để tiếp tục đến middleware hoặc handler tiếp theo.

### #261. Làm thế nào để triển khai phân trang tối ưu trong route API GET /api/posts?
**Mức độ:** `Mid-level`

Sử dụng getQuery để trích xuất các tham số page và limit từ URL cho phép phân trang linh hoạt do client điều khiển. Nên đặt giá trị mặc định và giới hạn tối đa để ngăn lạm dụng. Ngoài ra, trả về tổng số item và số trang trong phản hồi giúp client xây dựng giao diện phân trang hoàn chỉnh.

### #262. Nên ưu tiên cách tiếp cận nào để xác thực các yêu cầu trong các route API?
**Mức độ:** `Mid-level`

Tạo một middleware server toàn cục cho phép tập trung hóa logic xác thực và tránh trùng lặp mã. Middleware có thể trích xuất và xác thực token, tải người dùng và gắn nó vào event để các handler truy cập. Cách tiếp cận này cũng giúp việc bảo trì dễ dàng hơn và thuận tiện cho việc thêm các route được bảo vệ trong tương lai.

### #263. Làm thế nào để tối ưu hiệu năng của một route API thực hiện nhiều truy vấn cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Sử dụng Promise.all để chạy song song các truy vấn độc lập giúp giảm đáng kể tổng thời gian phản hồi. Thay vì chờ từng truy vấn tuần tự, tất cả được thực thi đồng thời. Kỹ thuật này đặc biệt hiệu quả khi các truy vấn không có sự phụ thuộc lẫn nhau. Tuy nhiên, cần tránh làm quá tải cơ sở dữ liệu với quá nhiều truy vấn song song.
