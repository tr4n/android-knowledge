# 10. Networking & API trong React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#194** (`Mid-level`) — Phương thức JavaScript native để thực hiện các yêu cầu HTTP trong React Native là gì?
- **#195** (`Mid-level`) — Phương thức fetch() trả về gì khi một yêu cầu HTTP thất bại với mã 404 hoặc 500?
- **#196** (`Mid-level`) — Ưu điểm chính của axios so với fetch đối với các yêu cầu HTTP là gì?
- **#197** (`Mid-level`) — Cú pháp đúng để gửi dữ liệu JSON bằng fetch với POST là gì?
- **#198** (`Mid-level`) — async/await đơn giản hóa việc xử lý yêu cầu HTTP như thế nào so với các Promise chuỗi?
- **#199** (`Mid-level`) — Vai trò của AbortController trong các yêu cầu HTTP với fetch là gì?
- **#200** (`Mid-level`) — Làm thế nào để triển khai đúng việc hủy yêu cầu fetch trong một useEffect?
- **#201** (`Mid-level`) — Interceptor của axios là gì và khi nào nên sử dụng nó?
- **#202** (`Mid-level`) — Làm thế nào để xử lý đúng một lỗi mạng với try/catch và async/await?
- **#203** (`Mid-level`) — Sự khác biệt giữa các phương thức response.json() và response.text() của fetch là gì?
- **#204** (`Mid-level`) — Làm thế nào để cấu hình một instance axios với baseURL và các header mặc định?
- **#205** (`Mid-level`) — Vấn đề tiềm ẩn khi thực hiện một yêu cầu API trong useEffect mà không có mảng phụ thuộc là gì?
- **#206** (`Mid-level`) — Làm thế nào để xử lý việc làm mới token tự động với các interceptor của axios?
- **#207** (`Mid-level`) — Phương pháp tốt nhất để quản lý các trạng thái loading, error và data của một yêu cầu API là gì?
- **#208** (`Mid-level`) — Làm thế nào để gửi tệp (hình ảnh) bằng một yêu cầu multipart/form-data trong React Native?
- **#209** (`Mid-level`) — Lỗi nào được ném ra khi một yêu cầu fetch bị hủy qua AbortController?
- **#210** (`Mid-level`) — Làm thế nào để triển khai timeout cho một yêu cầu fetch không có hỗ trợ timeout native?
- **#211** (`Mid-level`) — Sự khác biệt giữa axios.get() và axios({ method: 'GET' }) là gì?
- **#212** (`Mid-level`) — Làm thế nào để cấu trúc một dịch vụ API có thể tái sử dụng cho một ứng dụng React Native?
- **#213** (`Mid-level`) — Lợi ích của việc sử dụng chiến lược thử lại với exponential backoff cho các yêu cầu API là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #194. Phương thức JavaScript native để thực hiện các yêu cầu HTTP trong React Native là gì?
**Mức độ:** `Mid-level`

fetch là API native được tích hợp sẵn trong JavaScript và React Native để thực hiện các yêu cầu HTTP. Nó trả về một Promise và cho phép xử lý các yêu cầu GET, POST, PUT, DELETE mà không cần phụ thuộc bên ngoài. Khác với axios, fetch có sẵn một cách native mà không cần cài đặt gói nào.

### #195. Phương thức fetch() trả về gì khi một yêu cầu HTTP thất bại với mã 404 hoặc 500?
**Mức độ:** `Mid-level`

fetch() luôn resolve Promise thành công miễn là yêu cầu mạng hoàn tất, ngay cả với các mã lỗi HTTP như 404 hoặc 500. Bạn cần kiểm tra response.ok hoặc response.status theo cách thủ công để phát hiện lỗi HTTP. fetch() chỉ reject Promise đối với các lỗi mạng thực sự như không có kết nối.

### #196. Ưu điểm chính của axios so với fetch đối với các yêu cầu HTTP là gì?
**Mức độ:** `Mid-level`

axios tự động chuyển đổi dữ liệu JSON thành các đối tượng JavaScript và xử lý mã lỗi HTTP bằng cách reject Promise. Với fetch, bạn phải gọi response.json() thủ công và kiểm tra response.ok. axios còn cung cấp interceptor, hủy bỏ đơn giản hóa và xử lý timeout mặc định tốt hơn.

### #197. Cú pháp đúng để gửi dữ liệu JSON bằng fetch với POST là gì?
**Mức độ:** `Mid-level`

Để gửi JSON bằng fetch, bạn cần chỉ định method POST, đặt header Content-Type thành application/json và tuần tự hóa dữ liệu bằng JSON.stringify() trong body. Nếu không có header Content-Type, máy chủ có thể không diễn giải đúng phần thân của yêu cầu.

### #198. async/await đơn giản hóa việc xử lý yêu cầu HTTP như thế nào so với các Promise chuỗi?
**Mức độ:** `Mid-level`

async/await cho phép viết mã bất đồng bộ theo cách tuần tự và dễ đọc, tránh các callback lồng nhau và chuỗi .then(). Việc xử lý lỗi được thực hiện tự nhiên với try/catch thay vì .catch(), giúp mã dễ bảo trì hơn và gần với phong cách đồng bộ truyền thống hơn.

### #199. Vai trò của AbortController trong các yêu cầu HTTP với fetch là gì?
**Mức độ:** `Mid-level`

AbortController cho phép hủy một yêu cầu fetch đang diễn ra thông qua phương thức abort(). Bạn truyền controller.signal vào tùy chọn signal của fetch. Điều này rất cần thiết trong React Native để hủy các yêu cầu khi một component bị unmount, từ đó tránh cập nhật state trên một component chưa được mount.

### #200. Làm thế nào để triển khai đúng việc hủy yêu cầu fetch trong một useEffect?
**Mức độ:** `Mid-level`

Trong useEffect, hãy tạo một AbortController, truyền signal của nó vào fetch, sau đó gọi controller.abort() trong hàm cleanup được trả về. Điều này đảm bảo rằng nếu component bị unmount trước khi yêu cầu hoàn tất, yêu cầu sẽ bị hủy gọn gàng mà không gây lỗi memory leak.

### #201. Interceptor của axios là gì và khi nào nên sử dụng nó?
**Mức độ:** `Mid-level`

Interceptor của axios cho phép chặn các yêu cầu trước khi chúng được gửi đi hoặc các phản hồi trước khi chúng được xử lý. Các trường hợp sử dụng phổ biến: thêm auth token vào mỗi yêu cầu, xử lý làm mới token tự động, ghi log các yêu cầu, hoặc chuyển đổi dữ liệu trên toàn cục.

### #202. Làm thế nào để xử lý đúng một lỗi mạng với try/catch và async/await?
**Mức độ:** `Mid-level`

Với async/await, việc bao bọc lời gọi fetch trong khối try/catch sẽ bắt được các lỗi mạng và các reject của Promise. Điều quan trọng là cũng phải kiểm tra response.ok trong khối try vì fetch không reject đối với các lỗi HTTP 4xx/5xx. Khối catch xử lý các lỗi mạng thực sự như không có kết nối.

### #203. Sự khác biệt giữa các phương thức response.json() và response.text() của fetch là gì?
**Mức độ:** `Mid-level`

response.json() tự động phân tích phần thân phản hồi thành một đối tượng JavaScript, trong khi response.text() trả về nội dung thô dưới dạng chuỗi. Dùng json() cho các REST API trả về JSON, text() cho HTML, XML hoặc các định dạng văn bản khác. Cả hai đều bất đồng bộ và trả về Promise.

### #204. Làm thế nào để cấu hình một instance axios với baseURL và các header mặc định?
**Mức độ:** `Mid-level`

axios.create() cho phép tạo một instance được cấu hình với baseURL, các header mặc định, timeout và các tùy chọn khác. Instance này có thể tái sử dụng trong toàn bộ ứng dụng, tránh lặp lại cấu hình. Đây là cách thực hành được khuyến nghị để cấu trúc các lời gọi API trong một ứng dụng React Native.

### #205. Vấn đề tiềm ẩn khi thực hiện một yêu cầu API trong useEffect mà không có mảng phụ thuộc là gì?
**Mức độ:** `Mid-level`

Nếu không có mảng phụ thuộc, useEffect sẽ chạy sau mỗi lần render, gây ra các yêu cầu API vô hạn nếu phản hồi kích hoạt một setState. Điều này tạo ra vòng lặp render-request-setState-render. Hãy luôn chỉ định một mảng phụ thuộc, kể cả rỗng để chỉ chạy khi mount.

### #206. Làm thế nào để xử lý việc làm mới token tự động với các interceptor của axios?
**Mức độ:** `Mid-level`

Một interceptor phản hồi có thể phát hiện lỗi 401, làm mới token thông qua endpoint phù hợp, cập nhật header Authorization, sau đó thực hiện lại yêu cầu ban đầu. Cách tiếp cận này tập trung hóa logic làm mới và làm cho nó trở nên trong suốt đối với phần còn lại của ứng dụng.

### #207. Phương pháp tốt nhất để quản lý các trạng thái loading, error và data của một yêu cầu API là gì?
**Mức độ:** `Mid-level`

Sử dụng ba trạng thái riêng biệt (loading, error, data) giúp biểu diễn rõ ràng trạng thái của yêu cầu và hiển thị giao diện phù hợp. Các thư viện như TanStack Query (React Query) hoặc SWR quản lý các trạng thái này một cách tự động kèm theo caching và loại bỏ trùng lặp như một phần thưởng.

### #208. Làm thế nào để gửi tệp (hình ảnh) bằng một yêu cầu multipart/form-data trong React Native?
**Mức độ:** `Mid-level`

Sử dụng FormData để xây dựng phần thân của yêu cầu, với append() để thêm các tệp. Đối với hình ảnh trong React Native, hãy chỉ định uri, type và name trong đối tượng tệp. Đừng đặt Content-Type thủ công vì fetch/axios tự động tạo nó cùng với boundary.

### #209. Lỗi nào được ném ra khi một yêu cầu fetch bị hủy qua AbortController?
**Mức độ:** `Mid-level`

Khi một yêu cầu bị hủy, fetch ném ra một AbortError với name là 'AbortError'. Trong khối catch, nên kiểm tra error.name === 'AbortError' để phân biệt việc hủy có chủ đích với một lỗi mạng thực sự và tránh hiển thị thông báo lỗi không cần thiết.

### #210. Làm thế nào để triển khai timeout cho một yêu cầu fetch không có hỗ trợ timeout native?
**Mức độ:** `Mid-level`

Kết hợp Promise.race() với một Promise reject sau một độ trễ và yêu cầu fetch. Cũng sử dụng AbortController để thực sự hủy yêu cầu khi hết thời gian chờ. Nếu không có abort, yêu cầu vẫn tiếp tục chạy nền ngay cả sau timeout, gây lãng phí tài nguyên.

### #211. Sự khác biệt giữa axios.get() và axios({ method: 'GET' }) là gì?
**Mức độ:** `Mid-level`

Cả hai cú pháp đều tương đương về mặt chức năng. axios.get() là một dạng viết tắt (alias) cho axios({ method: 'GET' }). axios cung cấp các alias cho tất cả các phương thức HTTP phổ biến: get, post, put, patch, delete, head, options. Sử dụng alias giúp mã ngắn gọn và dễ đọc hơn.

### #212. Làm thế nào để cấu trúc một dịch vụ API có thể tái sử dụng cho một ứng dụng React Native?
**Mức độ:** `Mid-level`

Tạo một module riêng với một instance axios đã được cấu hình (baseURL, interceptor, header mặc định). Xuất các hàm có kiểu cho mỗi endpoint API. Cách tiếp cận này tập trung hóa cấu hình, tạo điều kiện cho việc kiểm thử, cho phép tái sử dụng và duy trì sự tách biệt rõ ràng giữa logic mạng và các component UI.

### #213. Lợi ích của việc sử dụng chiến lược thử lại với exponential backoff cho các yêu cầu API là gì?
**Mức độ:** `Mid-level`

Exponential backoff tăng dần độ trễ giữa các lần thử (1 giây, 2 giây, 4 giây...), tránh làm quá tải một máy chủ vốn đã gặp khó khăn. Nó đặc biệt hữu ích cho các lỗi tạm thời (503, timeout). Thêm jitter (biến thiên ngẫu nhiên) giúp ngăn các yêu cầu đồng bộ từ nhiều client.
