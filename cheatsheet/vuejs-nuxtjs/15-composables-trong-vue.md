# 15. Composables trong Vue

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#282** (`Mid-level`) — Composable trong Vue 3 và Nuxt 3 là gì?
- **#283** (`Mid-level`) — Quy ước đặt tên được khuyến nghị cho composable là gì?
- **#284** (`Mid-level`) — Composable nên được đặt ở đâu trong một dự án Nuxt 3?
- **#285** (`Mid-level`) — Lợi thế chính của useState so với ref trong Nuxt 3 là gì?
- **#286** (`Mid-level`) — Làm thế nào để truy cập các tham số của route hiện tại trong một composable Nuxt?
- **#287** (`Mid-level`) — Sự khác biệt giữa useRoute và useRouter trong Nuxt 3 là gì?
- **#288** (`Mid-level`) — Làm thế nào để chia sẻ state giữa nhiều component bằng một composable?
- **#289** (`Mid-level`) — Một composable sử dụng useState hoạt động như thế nào khi route thay đổi?
- **#290** (`Mid-level`) — Làm thế nào để tạo một composable thực hiện yêu cầu HTTP trong Nuxt 3?
- **#291** (`Mid-level`) — Phương pháp tốt nhất để đặt tên cho key của useState trong Nuxt là gì?
- **#292** (`Mid-level`) — Làm thế nào để điều hướng đến một trang mới bằng useRouter trong một composable?
- **#293** (`Mid-level`) — Lợi ích của việc dùng computed trong một composable thay vì một hàm thông thường là gì?
- **#294** (`Mid-level`) — Làm thế nào để truy cập query parameters trong một composable Nuxt?
- **#295** (`Mid-level`) — Sự khác biệt giữa ref và reactive trong một composable là gì?
- **#296** (`Mid-level`) — Làm thế nào để xử lý side effect trong một composable với Composition API?
- **#297** (`Mid-level`) — Cách tiếp cận tốt nhất để tạo một composable bất đồng bộ trong Nuxt 3 là gì?
- **#298** (`Mid-level`) — Làm thế nào để dọn dẹp tài nguyên trong một composable khi component bị hủy?
- **#299** (`Mid-level`) — Sự khác biệt giữa navigateTo và useRouter().push trong Nuxt 3 là gì?
- **#300** (`Mid-level`) — Làm thế nào để định kiểu (type) đúng cho một composable bằng TypeScript trong Nuxt 3?
- **#301** (`Mid-level`) — Đâu là cách làm tốt nhất để quản lý state toàn cục được chia sẻ giữa nhiều composable?

---

## Câu hỏi & Câu trả lời nhanh

### #282. Composable trong Vue 3 và Nuxt 3 là gì?
**Mức độ:** `Mid-level`

Composable là một hàm đóng gói logic có thể tái sử dụng bằng cách dùng Composition API của Vue. Composable cho phép chia sẻ state và side effect giữa các component mà không cần dùng đến mixin. Theo quy ước, tên của một composable luôn bắt đầu bằng tiền tố use, giúp dễ dàng nhận diện trong code.

### #283. Quy ước đặt tên được khuyến nghị cho composable là gì?
**Mức độ:** `Mid-level`

Composable luôn nên bắt đầu bằng tiền tố use theo sau là một tên mô tả viết theo camelCase. Quy ước này cho phép nhanh chóng nhận diện composable trong code và phân biệt chúng với các hàm tiện ích thông thường. Ví dụ, useCounter, useFetch hoặc useAuth là những tên phù hợp cho composable.

### #284. Composable nên được đặt ở đâu trong một dự án Nuxt 3?
**Mức độ:** `Mid-level`

Composable nên được đặt trong thư mục composables ở gốc của dự án. Nuxt 3 tự động import tất cả các file từ thư mục này, cho phép sử dụng composable mà không cần import chúng thủ công. Việc auto-import này cải thiện trải nghiệm của lập trình viên và giảm code boilerplate.

### #285. Lợi thế chính của useState so với ref trong Nuxt 3 là gì?
**Mức độ:** `Mid-level`

useState tạo ra một state dùng chung ở cấp ứng dụng, được giữ lại giữa các lần điều hướng và được đồng bộ ở phía server và client trong quá trình SSR. Khác với ref vốn tạo ra state cục bộ của component, useState cho phép chia sẻ dữ liệu giữa nhiều component mà không cần prop drilling và duy trì tính nhất quán của state trong quá trình hydration.

### #286. Làm thế nào để truy cập các tham số của route hiện tại trong một composable Nuxt?
**Mức độ:** `Mid-level`

Để truy cập các tham số của route hiện tại, hãy dùng composable useRoute do Nuxt cung cấp. Composable này trả về một object reactive chứa toàn bộ thông tin về route hiện tại, bao gồm params, query, path và meta. Object được trả về là reactive, nghĩa là các thay đổi route được phát hiện tự động.

### #287. Sự khác biệt giữa useRoute và useRouter trong Nuxt 3 là gì?
**Mức độ:** `Mid-level`

useRoute trả về một đối tượng reactive chỉ đọc chứa thông tin về route hiện tại như params, query và path. useRouter trả về instance của router với các phương thức điều hướng như push, replace và back. Tóm lại, useRoute được dùng để đọc trạng thái route hiện tại, còn useRouter được dùng để điều hướng và thay đổi các route.

### #288. Làm thế nào để chia sẻ state giữa nhiều component bằng một composable?
**Mức độ:** `Mid-level`

Để chia sẻ state giữa các component, hãy định nghĩa state reactive bên ngoài hàm composable, ở cấp module. Bằng cách này, state chỉ được tạo một lần và được chia sẻ bởi tất cả các instance sử dụng composable đó. Ngoài ra, dùng useState trong Nuxt 3 sẽ tự động tạo ra một state được chia sẻ ở cấp ứng dụng.

### #289. Một composable sử dụng useState hoạt động như thế nào khi route thay đổi?
**Mức độ:** `Mid-level`

Một composable sử dụng useState vẫn giữ nguyên state khi route thay đổi vì useState tạo ra state có phạm vi ở cấp ứng dụng, không phải cấp component. Điều này có nghĩa là dữ liệu được duy trì trong suốt phiên làm việc của người dùng, ngay cả khi điều hướng giữa các trang khác nhau. Đối với state cục bộ của một trang, hãy dùng ref hoặc reactive thay thế.

### #290. Làm thế nào để tạo một composable thực hiện yêu cầu HTTP trong Nuxt 3?
**Mức độ:** `Mid-level`

Để tạo một composable thực hiện yêu cầu HTTP, hãy dùng useFetch hoặc useAsyncData với $fetch. Các composable này tự động xử lý SSR, loại bỏ trùng lặp yêu cầu và caching. useFetch là cách viết tắt của useAsyncData với $fetch, trong khi useAsyncData mang lại sự linh hoạt hơn cho nhiều nguồn dữ liệu khác nhau.

### #291. Phương pháp tốt nhất để đặt tên cho key của useState trong Nuxt là gì?
**Mức độ:** `Mid-level`

Key của useState phải là duy nhất trên toàn bộ ứng dụng để tránh xung đột state. Nên dùng một tên mô tả và cụ thể, thường có tiền tố liên quan đến miền chức năng. Ví dụ, user-profile, cart-items hoặc auth-token. Một key duy nhất đảm bảo mỗi state luôn được cô lập và ngăn ngừa các lỗi liên quan đến việc chia sẻ dữ liệu ngoài ý muốn.

### #292. Làm thế nào để điều hướng đến một trang mới bằng useRouter trong một composable?
**Mức độ:** `Mid-level`

Để điều hướng đến một trang mới, hãy gọi phương thức push trên thể hiện router do useRouter trả về. Phương thức này nhận một path dạng chuỗi hoặc một đối tượng route với name, params và query. Điều hướng bằng push thêm một mục mới vào lịch sử trình duyệt, cho phép người dùng quay lại.

### #293. Lợi ích của việc dùng computed trong một composable thay vì một hàm thông thường là gì?
**Mức độ:** `Mid-level`

Một thuộc tính computed lưu cache kết quả của nó và chỉ tính lại khi các phụ thuộc phản ứng của nó thay đổi. Một hàm thông thường thực thi mỗi lần được gọi, ngay cả khi dữ liệu không thay đổi. Điều này cải thiện hiệu năng bằng cách tránh các tính toán không cần thiết, đặc biệt với các thao tác tốn kém như lọc danh sách lớn hoặc các phép biến đổi phức tạp.

### #294. Làm thế nào để truy cập query parameters trong một composable Nuxt?
**Mức độ:** `Mid-level`

Để truy cập query parameters, hãy dùng useRoute và đọc thuộc tính query của đối tượng được trả về. Thuộc tính này chứa tất cả các tham số truy vấn dưới dạng một đối tượng phản ứng. Ví dụ, với một URL như /page?search=test&page=2, route.query sẽ chứa một đối tượng có các thuộc tính search và page.

### #295. Sự khác biệt giữa ref và reactive trong một composable là gì?
**Mức độ:** `Mid-level`

ref bao bọc một giá trị primitive hoặc một object trong một wrapper reactive truy cập qua .value, trong khi reactive tạo một proxy reactive chỉ dành cho object. ref hoạt động với mọi kiểu dữ liệu và cho phép thay thế hoàn toàn giá trị. reactive chỉ hoạt động với object và mảng, nhưng cho phép truy cập thuộc tính trực tiếp mà không cần .value.

### #296. Làm thế nào để xử lý side effect trong một composable với Composition API?
**Mức độ:** `Mid-level`

Để xử lý side effect, hãy dùng watchEffect hoặc watch. watchEffect tự động thực thi callback của nó và theo dõi các phụ thuộc reactive, trong khi watch yêu cầu chỉ định rõ ràng các nguồn cần theo dõi. Cả hai đều tự động dọn dẹp side effect khi component bị unmount. Đối với các side effect cần chạy ngay lúc setup, onMounted cũng phù hợp.

### #297. Cách tiếp cận tốt nhất để tạo một composable bất đồng bộ trong Nuxt 3 là gì?
**Mức độ:** `Mid-level`

Đối với một composable bất đồng bộ, hãy dùng useAsyncData hoặc useFetch vốn xử lý SSR và hydration. Các composable này tự động chờ ở phía server trước khi render trang, sau đó chuyển state sang client. Đối với các thao tác async tùy chỉnh, hãy dùng useAsyncData với một hàm async. Tránh async/await trực tiếp trong setup vì nó chặn hydration.

### #298. Làm thế nào để dọn dẹp tài nguyên trong một composable khi component bị hủy?
**Mức độ:** `Mid-level`

Để dọn dẹp tài nguyên, hãy dùng lifecycle hook onUnmounted vốn được thực thi khi component bị hủy. Hook này lý tưởng để hủy timers, đóng kết nối WebSocket hoặc gỡ bỏ event listeners. Các watcher được tạo bằng watch hoặc watchEffect được dọn dẹp tự động, nhưng các tài nguyên bên ngoài cần được dọn dẹp thủ công.

### #299. Sự khác biệt giữa navigateTo và useRouter().push trong Nuxt 3 là gì?
**Mức độ:** `Mid-level`

navigateTo là một hàm tiện ích của Nuxt có thể được dùng ở bất cứ đâu, kể cả trong middleware và API routes, và hỗ trợ điều hướng SSR. useRouter().push chỉ hoạt động trong các component Vue và cần một ngữ cảnh composable. navigateTo còn cung cấp các tùy chọn bổ sung như replace và external để kiểm soát điều hướng tốt hơn.

### #300. Làm thế nào để định kiểu (type) đúng cho một composable bằng TypeScript trong Nuxt 3?
**Mức độ:** `Mid-level`

Để định kiểu cho một composable, hãy chỉ định kiểu trả về của hàm và định kiểu cho các tham số đầu vào. Dùng generics cho các composable tái sử dụng với những kiểu dữ liệu khác nhau. Ref và reactive được hưởng lợi từ suy luận kiểu tự động, nhưng nên chú thích kiểu một cách rõ ràng để tránh lỗi. Với useState, việc truyền kiểu dưới dạng generic giúp suy luận tốt hơn.

### #301. Đâu là cách làm tốt nhất để quản lý state toàn cục được chia sẻ giữa nhiều composable?
**Mức độ:** `Mid-level`

Đối với state toàn cục được chia sẻ, hãy tạo một composable chuyên dụng đóng gói state bằng useState và cung cấp các phương thức để thao tác với nó. Cách tiếp cận này tập trung hóa logic nghiệp vụ và tránh trùng lặp code. Ngoài ra, Pinia có thể được dùng cho các nhu cầu state management phức tạp hơn với các action bất đồng bộ và các module riêng biệt.
