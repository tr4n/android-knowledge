# 08. Lấy dữ liệu & API

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#144** (`Mid-level`) — Phương thức fetch() trả về gì khi được gọi?
- **#145** (`Mid-level`) — Làm thế nào để trích xuất dữ liệu JSON từ một đối tượng Response nhận được từ fetch()?
- **#146** (`Mid-level`) — Thuộc tính nào của đối tượng Response cho phép kiểm tra xem request HTTP có thành công hay không?
- **#147** (`Mid-level`) — Một dashboard tải song song ba APIs độc lập và vẫn phải render các panel có request thành công. Lời gọi nào phù hợp với nhu cầu này?
- **#148** (`Mid-level`) — Một ứng dụng React gọi API ở một origin khác dựa vào cookie session, nhưng cookie không bao giờ được gửi đi. Lời gọi fetch() phải có thêm gì?
- **#149** (`Mid-level`) — Một fetch() bên trong useEffect bị hủy bởi hàm cleanup của effect. Khối catch nên xử lý lỗi phát sinh như thế nào?
- **#150** (`Mid-level`) — Sự khác biệt chính giữa fetch() và axios trong việc xử lý lỗi HTTP là gì?
- **#151** (`Mid-level`) — Tại sao nên quản lý trạng thái loading khi fetch dữ liệu trong React?
- **#152** (`Mid-level`) — Trong một useEffect fetch dữ liệu, hàm fetching nên được đặt ở đâu?
- **#153** (`Mid-level`) — Tại sao nhiều developer React thay các boolean isLoading và isError riêng biệt bằng một giá trị status duy nhất khi fetch dữ liệu?
- **#154** (`Mid-level`) — Tại sao nên sử dụng AbortController khi fetch dữ liệu trong useEffect?
- **#155** (`Mid-level`) — Làm thế nào để truyền signal AbortController vào một yêu cầu fetch()?
- **#156** (`Mid-level`) — API nào của axios cho phép xử lý mọi response 401 tại một chỗ, ví dụ để chuyển hướng người dùng đến trang đăng nhập?
- **#157** (`Mid-level`) — Làm thế nào để thực hiện một yêu cầu POST với fetch() gửi dữ liệu JSON?
- **#158** (`Mid-level`) — Cách xử lý timeout khác nhau thế nào giữa axios và API fetch() gốc?
- **#159** (`Mid-level`) — Khi thêm logic retry tự động cho các lời gọi API, thường nên retry những loại thất bại nào?
- **#160** (`Mid-level`) — Tại sao việc định nghĩa dependency array trong useEffect khi fetching lại quan trọng?
- **#161** (`Mid-level`) — Lỗi phổ biến nào xảy ra khi gọi trực tiếp một hàm async trong useEffect?
- **#162** (`Mid-level`) — Làm thế nào để xử lý các request đồng thời trong React nhằm tránh race conditions?
- **#163** (`Mid-level`) — Chiến lược stale-while-revalidate làm gì khi người dùng quay lại một màn hình có dữ liệu đã được tải trước đó?

---

## Câu hỏi & Câu trả lời nhanh

### #144. Phương thức fetch() trả về gì khi được gọi?
**Mức độ:** `Mid-level`

fetch() trả về một Promise được resolve với một đối tượng Response ngay khi có phản hồi, không chờ body. Lúc đó đã có thể đọc status và headers, còn body phải được đọc riêng bằng một trong các phương thức đọc body của Response, mỗi phương thức lại trả về một Promise khác.

### #145. Làm thế nào để trích xuất dữ liệu JSON từ một đối tượng Response nhận được từ fetch()?
**Mức độ:** `Mid-level`

Đối tượng Response có phương thức json() trả về một Promise được resolve với dữ liệu đã được parse. Phương thức này là bất đồng bộ vì nó đọc body của response một cách tuần tự. Điều quan trọng là phải kiểm tra response.ok trước khi gọi json() để đảm bảo request đã thành công.

### #146. Thuộc tính nào của đối tượng Response cho phép kiểm tra xem request HTTP có thành công hay không?
**Mức độ:** `Mid-level`

response.ok là true khi status nằm trong khoảng 200 đến 299. Cách này chắc chắn hơn so với việc so sánh status với 200, vì 201 Created và 204 No Content cũng là thành công. Kiểm tra nó trước khi đọc body giúp tránh việc một trang lỗi hay một payload lỗi bị coi là dữ liệu hợp lệ.

### #147. Một dashboard tải song song ba APIs độc lập và vẫn phải render các panel có request thành công. Lời gọi nào phù hợp với nhu cầu này?
**Mức độ:** `Mid-level`

Promise.allSettled() chờ mọi Promise và trả về một mảng các đối tượng có status là fulfilled hoặc rejected, nhờ đó mỗi panel có thể render dữ liệu của nó hoặc lỗi riêng của nó. Promise.all() reject ngay khi một request thất bại, Promise.any() chỉ trả về kết quả thành công đầu tiên, còn Promise.race() kết thúc theo request nào xong trước.

### #148. Một ứng dụng React gọi API ở một origin khác dựa vào cookie session, nhưng cookie không bao giờ được gửi đi. Lời gọi fetch() phải có thêm gì?
**Mức độ:** `Mid-level`

Mặc định fetch() dùng credentials: 'same-origin', nên cookie chỉ được gửi tới chính origin của trang. credentials: 'include' gửi cookie sang origin khác, nhưng server cũng phải trả về Access-Control-Allow-Credentials: true và một origin cụ thể, không phải wildcard. Cookie là một forbidden header mà script không thể đặt.

### #149. Một fetch() bên trong useEffect bị hủy bởi hàm cleanup của effect. Khối catch nên xử lý lỗi phát sinh như thế nào?
**Mức độ:** `Mid-level`

Khi cleanup gọi abort() mà không truyền lý do, fetch() đang chờ sẽ reject với một DOMException tên là AbortError. Đây là việc hủy có chủ đích, thường do một dependency thay đổi hoặc do Strict Mode chạy effect hai lần trong môi trường development, nên hiển thị nó như một lỗi hay thử lại request đều là bug.

### #150. Sự khác biệt chính giữa fetch() và axios trong việc xử lý lỗi HTTP là gì?
**Mức độ:** `Mid-level`

fetch() chỉ reject Promise đối với lỗi mạng, không phải đối với mã HTTP 4xx hoặc 5xx. Bạn phải kiểm tra response.ok một cách thủ công. axios tự động reject Promise cho tất cả các mã lỗi HTTP, giúp đơn giản hóa việc xử lý lỗi trong khối catch. Sự khác biệt này ảnh hưởng đáng kể đến cấu trúc mã xử lý lỗi.

### #151. Tại sao nên quản lý trạng thái loading khi fetch dữ liệu trong React?
**Mức độ:** `Mid-level`

Quản lý trạng thái loading cho phép hiển thị chỉ báo trực quan (spinner, skeleton) trong khi dữ liệu đang được tải, cải thiện trải nghiệm người dùng. Điều này ngăn chặn màn hình trống hoặc dữ liệu cũ trong quá trình yêu cầu. Các trạng thái loading, error và data tạo thành mẫu tiêu chuẩn để quản lý các yêu cầu bất đồng bộ trong React.

### #152. Trong một useEffect fetch dữ liệu, hàm fetching nên được đặt ở đâu?
**Mức độ:** `Mid-level`

Định nghĩa hàm fetch bên trong effect giúp linter thấy được mọi giá trị mà hàm đọc, nhờ đó dependency array luôn chính xác. Một hàm không đọc props hay state nào cũng có thể đặt bên ngoài component. Một hàm khai báo trong thân component sẽ được tạo lại ở mỗi lần render, nên khi là dependency, nó khiến effect chạy lại mỗi lần, trừ khi được bọc trong useCallback.

### #153. Tại sao nhiều developer React thay các boolean isLoading và isError riêng biệt bằng một giá trị status duy nhất khi fetch dữ liệu?
**Mức độ:** `Mid-level`

Với các boolean riêng biệt, không gì ngăn isLoading và isError cùng là true sau một lần quên cập nhật. Một status duy nhất như 'idle', 'loading', 'success' hoặc 'error' khiến các state mâu thuẫn đó không thể xảy ra, đúng như tài liệu React khuyến nghị cho các boolean có liên quan với nhau. Nó không ảnh hưởng gì đến re-render hay Suspense.

### #154. Tại sao nên sử dụng AbortController khi fetch dữ liệu trong useEffect?
**Mức độ:** `Mid-level`

AbortController cho phép cleanup của effect hủy một yêu cầu fetch đang thực hiện khi component bị unmount, nhờ đó trình duyệt dừng một lượt tải không còn ai cần và không có cập nhật state nào chạy cho một màn hình đã biến mất. React 18 đã bỏ cảnh báo cũ về việc set state trên component đã unmount, nên mục đích ở đây là tránh công việc thừa, không phải tránh cảnh báo.

### #155. Làm thế nào để truyền signal AbortController vào một yêu cầu fetch()?
**Mức độ:** `Mid-level`

Signal được đặt trong thuộc tính signal của đối tượng tùy chọn của fetch(). Khi đó fetch() lắng nghe nó và dừng yêu cầu khi controller.abort() được gọi. Truyền chính controller, truyền signal làm toàn bộ đối số thứ hai, hoặc gửi nó dưới dạng header đều không cho fetch() thứ gì để lắng nghe, nên abort() không có tác dụng.

### #156. API nào của axios cho phép xử lý mọi response 401 tại một chỗ, ví dụ để chuyển hướng người dùng đến trang đăng nhập?
**Mức độ:** `Mid-level`

Một response interceptor đăng ký bằng axios.interceptors.response.use() chạy cho mọi response của instance đó, và callback thứ hai của nó nhận mọi lỗi, nên một response 401 có thể kích hoạt chuyển hướng tại một chỗ duy nhất. Request interceptor chạy trước khi gửi, validateStatus chỉ quyết định thế nào là lỗi, còn các header mặc định không bao giờ kiểm tra response.

### #157. Làm thế nào để thực hiện một yêu cầu POST với fetch() gửi dữ liệu JSON?
**Mức độ:** `Mid-level`

fetch() không tự chuyển đổi đối tượng thành JSON: body phải là một chuỗi được tạo bằng JSON.stringify(), và header Content-Type: application/json cho server biết cách parse nó. Một đối tượng thông thường không phải là kiểu body mà fetch() gửi dưới dạng JSON, data là tùy chọn của axios mà fetch() bỏ qua, còn Accept chỉ mô tả response mong đợi.

### #158. Cách xử lý timeout khác nhau thế nào giữa axios và API fetch() gốc?
**Mức độ:** `Mid-level`

axios nhận tùy chọn timeout tính bằng mili giây và reject Promise khi vượt quá thời gian này; giá trị mặc định là 0, nghĩa là không có timeout. fetch() không có tùy chọn timeout, nhưng truyền signal: AbortSignal.timeout(5000) sẽ khiến nó reject với một TimeoutError, không cần setTimeout thủ công. Không cái nào cần tự viết một cuộc chạy đua.

### #159. Khi thêm logic retry tự động cho các lời gọi API, thường nên retry những loại thất bại nào?
**Mức độ:** `Mid-level`

Retry hữu ích với các lỗi tạm thời: lỗi mạng, timeout, và các status như 503 hoặc 429, những response này có thể kèm header Retry-After cho biết khi nào nên thử lại. Một lỗi 400 hoặc 404 sẽ thất bại y hệt ở mọi lần thử, nên retry chỉ làm tăng tải. Các request không idempotent như POST cũng cần cẩn thận, vì một lần retry có thể thực hiện hành động hai lần.

### #160. Tại sao việc định nghĩa dependency array trong useEffect khi fetching lại quan trọng?
**Mức độ:** `Mid-level`

Dependency array kiểm soát thời điểm useEffect thực thi: không có array, nó chạy mỗi lần render (nguy cơ vòng lặp vô hạn). Với array rỗng, nó chạy một lần khi mount. Với các dependency, nó chạy khi chúng thay đổi, cho phép re-fetching khi ID hoặc tham số thay đổi. Điều này rất cần thiết để tránh các request không cần thiết.

### #161. Lỗi phổ biến nào xảy ra khi gọi trực tiếp một hàm async trong useEffect?
**Mức độ:** `Mid-level`

useEffect không thể được đánh dấu trực tiếp là async vì nó phải trả về một hàm cleanup (hoặc không trả về gì), không phải Promise. Giải pháp là khai báo một hàm async bên trong useEffect và gọi nó ngay lập tức, hoặc sử dụng then/catch. Hạn chế này là nguồn lỗi thường gặp đối với người mới bắt đầu.

### #162. Làm thế nào để xử lý các request đồng thời trong React nhằm tránh race conditions?
**Mức độ:** `Mid-level`

Response chậm của một truy vấn cũ có thể đến sau response của truy vấn hiện tại và ghi đè lên nó. Cleanup của effect khắc phục điều này bằng cách đặt một ignore flag hoặc hủy bằng AbortController, để chỉ request mới nhất cập nhật state. await không sắp xếp thứ tự giữa các request riêng biệt, còn useCallback hay một ref không chặn được các response đến muộn.

### #163. Chiến lược stale-while-revalidate làm gì khi người dùng quay lại một màn hình có dữ liệu đã được tải trước đó?
**Mức độ:** `Mid-level`

Stale-while-revalidate trả về dữ liệu cache ngay lập tức, kể cả khi dữ liệu có thể đã cũ, rồi fetch lại ở background để thay thế khi dữ liệu mới về. Tên gọi này bắt nguồn từ một directive Cache-Control của HTTP. Trong TanStack Query, staleTime xác định dữ liệu được coi là mới trong bao lâu, và từ v5 gcTime đã thay thế cacheTime.
