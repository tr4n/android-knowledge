# 21. Các mẫu nâng cao trong Vue

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#404** (`Senior`) — Mục đích chính của provide/inject trong Vue 3 là gì?
- **#405** (`Senior`) — Làm thế nào để khai báo một giá trị bằng provide trong một component sử dụng Composition API?
- **#406** (`Senior`) — Chức năng chính của directive Teleport trong Vue 3 là gì?
- **#407** (`Senior`) — Thuộc tính nào là bắt buộc để sử dụng Teleport trong Vue 3?
- **#408** (`Senior`) — Custom directive trong Vue là gì?
- **#409** (`Senior`) — Hook directive nào được gọi khi một phần tử được mount vào DOM?
- **#410** (`Senior`) — Vai trò của Suspense trong Vue 3 là gì?
- **#411** (`Senior`) — Đâu là cách thực hành tốt nhất để đảm bảo tính reactivity của một giá trị được cung cấp bằng provide?
- **#412** (`Senior`) — Làm thế nào để cung cấp một giá trị mặc định khi sử dụng inject?
- **#413** (`Senior`) — Khi nào nên dùng Teleport thay vì định vị CSS absolute?
- **#414** (`Senior`) — Lợi ích chính của việc dùng Symbol làm key cho provide/inject là gì?
- **#415** (`Senior`) — Làm thế nào để tạo một custom directive toàn cục trong Vue 3?
- **#416** (`Senior`) — Nên dùng hook directive nào để dọn dẹp tài nguyên trước khi phần tử bị xóa?
- **#417** (`Senior`) — Hai slot mà component Suspense yêu cầu là gì?
- **#418** (`Senior`) — Làm thế nào để tạm thời vô hiệu hóa một Teleport?
- **#419** (`Senior`) — Hạn chế quan trọng nào của Suspense cần biết trong Vue 3?
- **#420** (`Senior`) — Làm thế nào để truyền tham số cho một custom directive?
- **#421** (`Senior`) — Render function trong Vue 3 là gì?
- **#422** (`Senior`) — Dùng hàm nào để tạo vnode trong một render function ở Vue 3?
- **#423** (`Senior`) — Plugin Vite nào cần thiết để sử dụng JSX trong Vue 3?
- **#424** (`Senior`) — Khi nào nên ưu tiên render function thay vì template Vue?
- **#425** (`Senior`) — Làm thế nào để định nghĩa một async component trong Vue 3?
- **#426** (`Senior`) — Sự khác biệt giữa một async component và một component sử dụng await trong setup là gì?
- **#427** (`Senior`) — Làm thế nào để định kiểu đúng cho một giá trị inject với TypeScript trong Vue 3?

---

## Câu hỏi & Câu trả lời nhanh

### #404. Mục đích chính của provide/inject trong Vue 3 là gì?
**Mức độ:** `Senior`

Provide/inject cho phép truyền dữ liệu từ một component cha tới bất kỳ component con cháu nào mà không cần truyền props qua từng cấp trung gian. Điều này tránh được 'props drilling', nơi props phải được truyền qua nhiều cấp component không cần đến chúng. Đặc biệt hữu ích để chia sẻ dữ liệu toàn cục như cấu hình theme hoặc trạng thái xác thực.

### #405. Làm thế nào để khai báo một giá trị bằng provide trong một component sử dụng Composition API?
**Mức độ:** `Senior`

Trong Composition API, sử dụng hàm provide với hai đối số: một key (string hoặc Symbol) và giá trị cần cung cấp. Ví dụ trong setup. Giá trị này sẽ có thể được truy cập bởi các component con cháu thông qua inject. Sử dụng Symbol làm key đảm bảo tính duy nhất và tránh xung đột tên.

### #406. Chức năng chính của directive Teleport trong Vue 3 là gì?
**Mức độ:** `Senior`

Teleport cho phép render nội dung của một component vào một node DOM khác với vị trí của nó trong cây component của Vue. Thường được dùng cho modal, tooltip và thông báo cần được render ở gốc của tài liệu để tránh các vấn đề về z-index và định vị CSS. Component vẫn giữ được context Vue của nó và có thể truy cập dữ liệu của component cha.

### #407. Thuộc tính nào là bắt buộc để sử dụng Teleport trong Vue 3?
**Mức độ:** `Senior`

Thuộc tính to là bắt buộc và chỉ định CSS selector của node DOM đích nơi nội dung sẽ được teleport tới. Có thể là một ID, một class hoặc bất kỳ CSS selector hợp lệ nào. Node đích phải tồn tại trong DOM trước khi component được mount. Nếu selector không khớp với phần tử nào, Vue sẽ phát ra một cảnh báo và nội dung sẽ không được render.

### #408. Custom directive trong Vue là gì?
**Mức độ:** `Senior`

Một custom directive cho phép áp dụng logic tái sử dụng trực tiếp lên các phần tử DOM, vượt ra ngoài các directive tích hợp sẵn như v-if hay v-bind. Hữu ích cho các thao tác DOM cấp thấp như auto-focus, animation hoặc tích hợp thư viện bên thứ ba. Các directive có quyền truy cập vào lifecycle hooks để phản ứng với những thay đổi của phần tử.

### #409. Hook directive nào được gọi khi một phần tử được mount vào DOM?
**Mức độ:** `Senior`

Hook mounted được gọi sau khi phần tử đã được chèn vào DOM. Đây là thời điểm lý tưởng để thực hiện các thao tác DOM yêu cầu phần tử phải tồn tại, chẳng hạn như gọi focus hoặc khởi tạo một thư viện bên thứ ba. Hook này nhận phần tử, bindings, vnode và vnode trước đó làm các đối số.

### #410. Vai trò của Suspense trong Vue 3 là gì?
**Mức độ:** `Senior`

Suspense cho phép quản lý các trạng thái tải bất đồng bộ một cách khai báo bằng cách hiển thị nội dung fallback trong khi các component con tải dữ liệu async. Đặc biệt hữu ích với các component async và Composition API. Suspense điều phối nhiều thao tác async và hiển thị fallback miễn là còn bất kỳ thao tác nào đang chờ xử lý.

### #411. Đâu là cách thực hành tốt nhất để đảm bảo tính reactivity của một giá trị được cung cấp bằng provide?
**Mức độ:** `Senior`

Sử dụng ref hoặc reactive để bao bọc giá trị được cung cấp đảm bảo các component con cháu sẽ nhận được các cập nhật. Nếu một giá trị primitive được cung cấp trực tiếp, nó sẽ không có tính reactivity. Khi đó các component con cháu có thể dùng giá trị reactive đó như nó vốn có hoặc destructure nó theo nhu cầu. Đừng quên ghi tài liệu cho các giá trị được cung cấp để dễ bảo trì hơn.

### #412. Làm thế nào để cung cấp một giá trị mặc định khi sử dụng inject?
**Mức độ:** `Senior`

Truyền một đối số thứ hai cho inject, giá trị này sẽ được dùng nếu không có tổ tiên (ancestor) nào cung cấp key được yêu cầu. Điều này giúp tránh lỗi và làm cho component bền vững hơn. Giá trị mặc định có thể là một primitive, một object hoặc thậm chí một hàm. Đặc biệt hữu ích để tạo các component tái sử dụng hoạt động được dù có hay không có một context cụ thể.

### #413. Khi nào nên dùng Teleport thay vì định vị CSS absolute?
**Mức độ:** `Senior`

Dùng Teleport khi component cần thoát khỏi các ràng buộc overflow, z-index hoặc position của các phần tử tổ tiên. Phổ biến cho modal, tooltip, dropdown hoặc thông báo. Định vị CSS absolute vẫn bị ràng buộc bởi thuộc tính của phần tử cha, trong khi Teleport thực sự di chuyển nội dung sang một node DOM khác, tránh được mọi vấn đề về stacking context.

### #414. Lợi ích chính của việc dùng Symbol làm key cho provide/inject là gì?
**Mức độ:** `Senior`

Symbol là duy nhất theo định nghĩa, điều này loại bỏ hoàn toàn nguy cơ trùng tên giữa các thư viện hoặc module khác nhau. Hai Symbol có cùng description vẫn khác biệt. Nên export Symbol từ một file riêng để chia sẻ giữa các component. Điều này cũng giúp code dễ bảo trì hơn và TypeScript có thể định kiểu cho các injection tốt hơn.

### #415. Làm thế nào để tạo một custom directive toàn cục trong Vue 3?
**Mức độ:** `Senior`

Dùng app.directive với tên directive và một object định nghĩa các hook hoặc một hàm rút gọn. Các directive toàn cục có sẵn trong mọi component của ứng dụng mà không cần import. Nên dùng directive cục bộ để giới hạn phạm vi. Cú pháp rút gọn dùng một hàm duy nhất tương đương với hook mounted và updated kết hợp lại.

### #416. Nên dùng hook directive nào để dọn dẹp tài nguyên trước khi phần tử bị xóa?
**Mức độ:** `Senior`

Hook unmounted được gọi ngay trước khi phần tử bị xóa khỏi DOM, cho phép dọn dẹp các event listener, timer hoặc subscription đã tạo. Rất quan trọng để tránh rò rỉ bộ nhớ. Trong Vue 2, hook này được gọi là unbind. Luôn dọn dẹp tài nguyên để duy trì hiệu năng tốt, đặc biệt với các directive áp dụng cho nhiều phần tử.

### #417. Hai slot mà component Suspense yêu cầu là gì?
**Mức độ:** `Senior`

Suspense yêu cầu một slot default cho nội dung chính có thể bất đồng bộ, và một slot fallback cho nội dung hiển thị trong khi đang tải. Slot default có thể chứa nhiều component async. Suspense sẽ chờ tất cả được resolve trước khi thay thế fallback. Nếu xảy ra lỗi, hãy dùng onErrorCaptured hoặc một error boundary để xử lý.

### #418. Làm thế nào để tạm thời vô hiệu hóa một Teleport?
**Mức độ:** `Senior`

Sử dụng thuộc tính boolean disabled trên component Teleport. Khi disabled là true, nội dung được render tại vị trí bình thường của nó trong cây component thay vì được teleport. Hữu ích cho hành vi teleport có điều kiện, ví dụ vô hiệu hóa teleport trên mobile nhưng bật trên desktop. Nội dung vẫn reactive và hoạt động bình thường trong cả hai trường hợp.

### #419. Hạn chế quan trọng nào của Suspense cần biết trong Vue 3?
**Mức độ:** `Senior`

Suspense vẫn là một tính năng thử nghiệm trong Vue 3 và API của nó có thể thay đổi. Không sử dụng trong production khi chưa hiểu rõ các rủi ro. Việc xử lý lỗi cần thêm error boundary. Suspense không tự động xử lý lỗi tải, chỉ xử lý các trạng thái pending/resolved. Để có code sẵn sàng cho production, hãy kết hợp với onErrorCaptured.

### #420. Làm thế nào để truyền tham số cho một custom directive?
**Mức độ:** `Senior`

Các tham số được truyền qua thuộc tính value của directive và có thể truy cập trong binding.value bên trong các hook. Có thể truyền một object cho nhiều giá trị. Các modifier có thể truy cập qua binding.modifiers. Tham số của directive có thể truy cập qua binding.arg. Tính linh hoạt này cho phép tạo các directive có khả năng cấu hình cao và tái sử dụng.

### #421. Render function trong Vue 3 là gì?
**Mức độ:** `Senior`

Một render function cho phép tạo Virtual DOM theo cách lập trình bằng JavaScript thay vì dùng template. Nó trả về các vnode được tạo bằng hàm h. Cung cấp toàn bộ sự linh hoạt của JavaScript để tạo các component động phức tạp. Hữu ích cho các component có tính động cao, các wrapper thư viện hoặc khi logic render quá phức tạp đối với template.

### #422. Dùng hàm nào để tạo vnode trong một render function ở Vue 3?
**Mức độ:** `Senior`

Hàm h (viết tắt của hyperscript) được dùng để tạo vnode. Nó nhận ba tham số: kiểu element hoặc component, các props và thuộc tính, và các children. Được import từ vue. Trong Vue 3, h thay thế createElement của Vue 2. Hàm h được tối ưu hóa và trả về các object vnode nhẹ sẽ được Virtual DOM diff.

### #423. Plugin Vite nào cần thiết để sử dụng JSX trong Vue 3?
**Mức độ:** `Senior`

Plugin @vitejs/plugin-vue-jsx cho phép sử dụng JSX trong các component Vue. Nó chuyển đổi cú pháp JSX thành các lời gọi hàm h của Vue. Phải được thêm vào vite.config.ts cùng với plugin Vue tiêu chuẩn. JSX cung cấp cú pháp quen thuộc hơn cho một số nhà phát triển đến từ React, đồng thời vẫn giữ các tính năng của Vue như directives.

### #424. Khi nào nên ưu tiên render function thay vì template Vue?
**Mức độ:** `Senior`

Sử dụng render function khi logic render rất động và phức tạp, khó diễn đạt bằng các directives của template. Các trường hợp điển hình: component wrapper tổng quát, tạo component dựa trên cấu hình, render có điều kiện phức tạp với nhiều biến thể. Template vẫn được ưu tiên trong hầu hết các trường hợp vì dễ đọc hơn và được trình biên dịch tối ưu hóa.

### #425. Làm thế nào để định nghĩa một async component trong Vue 3?
**Mức độ:** `Senior`

Sử dụng defineAsyncComponent với một hàm trả về dynamic import. Vue sẽ chỉ tải component khi cần, giảm kích thước bundle ban đầu. Có thể cấu hình loading component, error component, delay và timeout. Hoàn hảo cho code splitting và lazy loading, cải thiện đáng kể hiệu suất ban đầu.

### #426. Sự khác biệt giữa một async component và một component sử dụng await trong setup là gì?
**Mức độ:** `Senior`

Một async component (defineAsyncComponent) được tải lazy (code splitting), trong khi await trong setup tạm dừng việc render cho đến khi promise được giải quyết nhưng mã của component vẫn nằm trong bundle chính. Await trong setup cần Suspense để xử lý trạng thái loading. Async component dùng để tối ưu bundle, còn await trong setup dùng cho các thao tác async tại thời điểm setup.

### #427. Làm thế nào để định kiểu đúng cho một giá trị inject với TypeScript trong Vue 3?
**Mức độ:** `Senior`

Sử dụng một InjectionKey đã được định kiểu, được export từ một tệp riêng, kết hợp với provide và inject dạng generic. InjectionKey là một kiểu của Vue kết hợp Symbol và kiểu generic. Điều này đảm bảo tính nhất quán về kiểu giữa provide và inject, và TypeScript có thể tự động suy luận kiểu. Đây là phương pháp tốt nhất cho các ứng dụng TypeScript type-safe với dependency injection.
