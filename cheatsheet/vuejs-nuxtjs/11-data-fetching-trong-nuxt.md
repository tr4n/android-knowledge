# 11. Data Fetching trong Nuxt

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#202** (`Mid-level`) — Sự khác biệt chính giữa useFetch và useAsyncData trong Nuxt là gì?
- **#203** (`Mid-level`) — Tại sao nên luôn cung cấp một key duy nhất khi sử dụng useAsyncData?
- **#204** (`Mid-level`) — Sự khác biệt giữa $fetch và useFetch trong Nuxt là gì?
- **#205** (`Mid-level`) — Làm thế nào để bật lazy fetching với useFetch hoặc useAsyncData?
- **#206** (`Mid-level`) — Làm thế nào để xử lý lỗi trong quá trình data fetching với useFetch?
- **#207** (`Mid-level`) — Làm thế nào để làm mới thủ công dữ liệu được lấy bằng useFetch?
- **#208** (`Mid-level`) — Caching mặc định hoạt động thế nào với useFetch trong Nuxt?
- **#209** (`Mid-level`) — Điều gì xảy ra khi useFetch được gọi trong một component ở chế độ SSR?
- **#210** (`Mid-level`) — Làm thế nào để giới hạn một request useFetch chỉ ở phía client (bỏ qua SSR)?
- **#211** (`Mid-level`) — Tùy chọn transform trong useFetch dùng để làm gì?
- **#212** (`Mid-level`) — Tùy chọn pick trong useFetch hoạt động thế nào?
- **#213** (`Mid-level`) — Làm thế nào để tự động kích hoạt lại một request useFetch khi một biến reactive thay đổi?
- **#214** (`Mid-level`) — Tùy chọn immediate: false trong useFetch dùng để làm gì?
- **#215** (`Mid-level`) — Làm thế nào để tránh các request trùng lặp khi nhiều component gọi cùng một endpoint với useFetch?
- **#216** (`Mid-level`) — Làm thế nào để cấu hình một baseURL toàn cục cho tất cả các request useFetch trong Nuxt?
- **#217** (`Mid-level`) — Làm thế nào để thêm các headers tùy chỉnh (ví dụ: Authorization) vào tất cả các request useFetch?
- **#218** (`Mid-level`) — Cách tiếp cận tốt nhất để triển khai phân trang vô hạn với useFetch là gì?
- **#219** (`Mid-level`) — Làm thế nào để cấu hình $fetch hoạt động đúng với các API routes nội bộ của Nuxt?
- **#220** (`Mid-level`) — Làm thế nào để triển khai cập nhật lạc quan (optimistic UI) với useFetch?
- **#221** (`Mid-level`) — Làm thế nào để cấu hình timeout và retry tự động cho các yêu cầu useFetch?

---

## Câu hỏi & Câu trả lời nhanh

### #202. Sự khác biệt chính giữa useFetch và useAsyncData trong Nuxt là gì?
**Mức độ:** `Mid-level`

useFetch là một wrapper bao quanh useAsyncData và $fetch, giúp đơn giản hóa các lệnh gọi API thông thường. Nó tự động xử lý việc xây dựng URL và nhận trực tiếp một URL làm đối số đầu tiên, trong khi useAsyncData yêu cầu một key duy nhất và một hàm fetcher tùy chỉnh. Dùng useFetch cho các lệnh gọi API đơn giản, useAsyncData cho logic fetching phức tạp.

### #203. Tại sao nên luôn cung cấp một key duy nhất khi sử dụng useAsyncData?
**Mức độ:** `Mid-level`

Key duy nhất cho phép Nuxt nhận diện và loại bỏ các request trùng lặp giữa server và client trong quá trình hydration SSR. Nếu không có key duy nhất, dữ liệu có thể bị re-fetch không cần thiết ở phía client sau khi render server, hoặc có thể xảy ra xung đột caching. Key cũng được dùng cho caching và quản lý state.

### #204. Sự khác biệt giữa $fetch và useFetch trong Nuxt là gì?
**Mức độ:** `Mid-level`

$fetch là một hàm tiện ích thực hiện các request HTTP đơn giản mà không có quản lý state hay tính phản ứng, tương tự fetch native nhưng có các cải tiến của Nuxt. useFetch là một composable trả về các ref phản ứng (data, pending, error) và xử lý hydration SSR. Dùng $fetch cho các lệnh gọi mệnh lệnh trong event handler, và useFetch cho fetching khai báo trong các component.

### #205. Làm thế nào để bật lazy fetching với useFetch hoặc useAsyncData?
**Mức độ:** `Mid-level`

Truyền tùy chọn lazy: true sẽ bật lazy fetching, nghĩa là request sẽ không chặn việc điều hướng và sẽ được thực thi ở phía client sau lần render ban đầu. Điều này cải thiện hiệu suất cảm nhận đối với dữ liệu không quan trọng. Ngoài ra, có thể dùng useLazyFetch hoặc useLazyAsyncData, vốn là các wrapper với lazy: true theo mặc định.

### #206. Làm thế nào để xử lý lỗi trong quá trình data fetching với useFetch?
**Mức độ:** `Mid-level`

useFetch trả về một error ref chứa lỗi nếu request thất bại. Bạn có thể kiểm tra error.value trong template hoặc bằng một watch. Để xử lý tùy chỉnh, hãy dùng tùy chọn onResponseError hoặc onRequestError. Trong SSR, các lỗi không được xử lý có thể tự động kích hoạt một error page của Nuxt.

### #207. Làm thế nào để làm mới thủ công dữ liệu được lấy bằng useFetch?
**Mức độ:** `Mid-level`

useFetch trả về một hàm refresh() (hoặc execute()) cho phép kích hoạt lại request thủ công. Gọi refresh() sẽ cập nhật các ref data, pending và error. Điều này hữu ích để triển khai nút refresh hoặc phản ứng với các sự kiện của người dùng. Khác biệt với clear() là refresh() re-fetch dữ liệu trong khi clear() đặt lại state.

### #208. Caching mặc định hoạt động thế nào với useFetch trong Nuxt?
**Mức độ:** `Mid-level`

Nuxt tự động caching dữ liệu được fetch theo khóa duy nhất trong quá trình hydration SSR để tránh các request dư thừa. Dữ liệu fetch ở phía server được serialize vào payload và tái sử dụng ở phía client. Cache dựa trên khóa của composable và tồn tại trong suốt vòng đời của trang. Dùng getCachedData để kiểm soát cache tùy chỉnh.

### #209. Điều gì xảy ra khi useFetch được gọi trong một component ở chế độ SSR?
**Mức độ:** `Mid-level`

Trong SSR, useFetch thực thi request ở phía server trong quá trình render, chờ phản hồi (hành vi chặn trừ khi lazy: true), và serialize dữ liệu vào payload HTML. Trong quá trình hydration ở client, Nuxt tái sử dụng dữ liệu này mà không fetch lại. Điều này cải thiện SEO và hiệu suất cảm nhận vì nội dung có sẵn ngay trong HTML ban đầu.

### #210. Làm thế nào để giới hạn một request useFetch chỉ ở phía client (bỏ qua SSR)?
**Mức độ:** `Mid-level`

Truyền tùy chọn server: false trong các tùy chọn của useFetch sẽ tắt việc thực thi ở phía server. Request sẽ chỉ thực thi ở phía client sau khi hydration. Điều này hữu ích cho dữ liệu không quan trọng với SEO hoặc dữ liệu phụ thuộc vào các API chỉ có ở trình duyệt (localStorage, geolocation). Lưu ý, điều này có thể gây ra hiện tượng nhấp nháy nội dung trong khi tải.

### #211. Tùy chọn transform trong useFetch dùng để làm gì?
**Mức độ:** `Mid-level`

Tùy chọn transform cho phép biến đổi dữ liệu trước khi nó được gán cho ref data. Nó hữu ích để chuẩn hóa phản hồi API, trích xuất một tập con dữ liệu, hoặc chuyển đổi định dạng. Việc biến đổi thực thi ở cả phía server và client. Ngoài ra, pick cho phép trích xuất các thuộc tính cụ thể mà không cần hàm tùy chỉnh.

### #212. Tùy chọn pick trong useFetch hoạt động thế nào?
**Mức độ:** `Mid-level`

Tùy chọn pick nhận một mảng các khóa để trích xuất từ phản hồi API. Chỉ các thuộc tính được chỉ định mới được đưa vào data.value, giảm kích thước payload và tối ưu hiệu suất. Nó đơn giản hơn transform đối với các trích xuất cơ bản. Ví dụ: pick: ['id', 'name'] chỉ trích xuất hai trường này từ một đối tượng user phức tạp.

### #213. Làm thế nào để tự động kích hoạt lại một request useFetch khi một biến reactive thay đổi?
**Mức độ:** `Mid-level`

Truyền tùy chọn watch với một mảng các refs cần theo dõi cho phép tự động kích hoạt lại request khi các giá trị này thay đổi. Ví dụ, watch: [searchQuery] tự động refetch khi searchQuery.value thay đổi. Điều này hữu ích cho tìm kiếm thời gian thực hoặc bộ lọc động. Các refs được dùng trong URL sẽ tự động được watch.

### #214. Tùy chọn immediate: false trong useFetch dùng để làm gì?
**Mức độ:** `Mid-level`

Tùy chọn immediate: false ngăn việc tự động thực thi request trong quá trình khởi tạo composable. Request chỉ được chạy khi gọi thủ công execute() hoặc refresh(). Điều này hữu ích cho các request được kích hoạt bởi hành động của người dùng (nhấp nút, gửi biểu mẫu) thay vì khi component được tải.

### #215. Làm thế nào để tránh các request trùng lặp khi nhiều component gọi cùng một endpoint với useFetch?
**Mức độ:** `Mid-level`

Sử dụng một key duy nhất giống nhau trong tất cả các component cho phép Nuxt tự động loại bỏ các request trùng lặp. Chỉ request đầu tiên được thực thi, và tất cả các component sẽ chia sẻ cùng một state (data, pending, error). Điều này tối ưu hiệu năng và tránh quá tải mạng. Ngoài ra, có thể tạo một composable tùy chỉnh với useState.

### #216. Làm thế nào để cấu hình một baseURL toàn cục cho tất cả các request useFetch trong Nuxt?
**Mức độ:** `Mid-level`

Định nghĩa app.baseURL trong nuxt.config.ts cấu hình URL cơ sở cho tất cả các request $fetch và useFetch. Đối với các lệnh gọi API phía server, dùng runtimeConfig.public.apiBase hoặc runtimeConfig.apiBase (riêng tư). Các URL tương đối trong useFetch sẽ tự động được thêm tiền tố baseURL này. Đây là phương pháp được khuyến nghị để quản lý các môi trường dev/staging/prod.

### #217. Làm thế nào để thêm các headers tùy chỉnh (ví dụ: Authorization) vào tất cả các request useFetch?
**Mức độ:** `Mid-level`

Tạo một plugin Nuxt cấu hình $fetch bằng ofetch.create() và định nghĩa các headers mặc định cho phép chặn tất cả các request. Dùng onRequest để sửa đổi headers một cách động (ví dụ: thêm token từ store). Đối với một request cụ thể, truyền tùy chọn headers trực tiếp vào useFetch. Các headers được hợp nhất tự động.

### #218. Cách tiếp cận tốt nhất để triển khai phân trang vô hạn với useFetch là gì?
**Mức độ:** `Mid-level`

Sử dụng useAsyncData với immediate: false và xử lý thủ công việc tích lũy dữ liệu trong một ref riêng. Gọi execute() cho mỗi lần tải trang và nối các kết quả lại. Hoặc, tạo một composable tùy chỉnh bao bọc useAsyncData và xử lý logic phân trang (offset, hasMore, loadMore). Tránh dùng useFetch cơ bản vì nó thay thế data.value ở mỗi lần gọi.

### #219. Làm thế nào để cấu hình $fetch hoạt động đúng với các API routes nội bộ của Nuxt?
**Mức độ:** `Mid-level`

$fetch tự động phát hiện các API routes của Nuxt (/api/*) và gọi chúng trực tiếp ở phía server mà không qua HTTP trong quá trình SSR. Ở phía client, nó thực hiện một yêu cầu HTTP thực sự. Không cần cấu hình đặc biệt. Để buộc gọi HTTP ngay cả trong SSR, hãy dùng $fetch với một URL tuyệt đối. Các API routes được gọi qua các lời gọi hàm trực tiếp trong SSR để tối ưu hiệu năng.

### #220. Làm thế nào để triển khai cập nhật lạc quan (optimistic UI) với useFetch?
**Mức độ:** `Mid-level`

Cập nhật data.value ngay lập tức trước khi gọi refresh(), sau đó xử lý lỗi để rollback nếu thất bại. Ví dụ, với một lượt thích: data.value.likes++, rồi await refresh(). Nếu có error.value, data.value.likes--. Dùng một ref tạm để lưu trạng thái trước đó cho phép rollback gọn gàng. Cách tiếp cận này cải thiện hiệu năng cảm nhận được.

### #221. Làm thế nào để cấu hình timeout và retry tự động cho các yêu cầu useFetch?
**Mức độ:** `Mid-level`

Việc truyền các tùy chọn timeout (tính bằng ms) và retry (số lần thử) cho phép cấu hình hành vi khi timeout hoặc lỗi mạng. Ví dụ: useFetch('/api', { timeout: 5000, retry: 3 }). Mặc định retry sử dụng exponential backoff. Để kiểm soát nâng cao, dùng retryDelay hoặc onRequestError cho logic tùy chỉnh.
