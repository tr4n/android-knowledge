# 05. Vue Router

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#83** (`Junior`) — Vue Router là gì?
- **#84** (`Junior`) — Ưu điểm chính của việc dùng router-link thay vì thẻ <a> là gì?
- **#85** (`Junior`) — Làm thế nào để định nghĩa một route đơn giản trong Vue Router?
- **#86** (`Junior`) — Mục đích của component router-view là gì?
- **#87** (`Junior`) — Thuộc tính nào của router-link xác định đích đến?
- **#88** (`Junior`) — Làm thế nào để thực hiện điều hướng bằng mã trong Vue Router?
- **#89** (`Junior`) — Cú pháp để định nghĩa một route động với tham số id là gì?
- **#90** (`Junior`) — Làm thế nào để truy cập các tham số route trong một component?
- **#91** (`Junior`) — Sự khác biệt giữa route params và query parameters là gì?
- **#92** (`Junior`) — Làm thế nào để truyền query parameters khi điều hướng?
- **#93** (`Junior`) — Phương thức nào cho phép điều hướng bằng cách thay thế mục hiện tại trong lịch sử?
- **#94** (`Junior`) — Làm thế nào để định nghĩa nhiều tham số động trong cùng một route?
- **#95** (`Junior`) — Lợi ích của việc sử dụng named routes là gì?
- **#96** (`Junior`) — Làm thế nào để truy cập query parameters trong một component?
- **#97** (`Junior`) — navigation guard là gì?
- **#98** (`Junior`) — Khi nào nên dùng guard beforeEach?
- **#99** (`Junior`) — Sự khác biệt giữa beforeEnter và beforeEach là gì?
- **#100** (`Junior`) — Mục đích của guard afterEach là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #83. Vue Router là gì?
**Mức độ:** `Junior`

Vue Router là thư viện routing chính thức cho Vue.js. Nó cho phép tạo các ứng dụng single-page với điều hướng giữa các view khác nhau mà không cần tải lại trang. Vue Router quản lý lịch sử trình duyệt, các tham số URL và cung cấp các tính năng nâng cao như navigation guards để kiểm soát quyền truy cập route.

### #84. Ưu điểm chính của việc dùng router-link thay vì thẻ <a> là gì?
**Mức độ:** `Junior`

Khác với thẻ <a> tiêu chuẩn, thành phần router-link ngăn việc tải lại toàn bộ trang khi điều hướng. Nó chặn các cú nhấp chuột để thực hiện điều hướng phía client bằng History API của trình duyệt. Điều này giúp giữ nguyên trạng thái ứng dụng và mang lại trải nghiệm người dùng mượt mà, không có độ trễ tải trang.

### #85. Làm thế nào để định nghĩa một route đơn giản trong Vue Router?
**Mức độ:** `Junior`

Một route đơn giản được định nghĩa bằng cách tạo một đối tượng với các thuộc tính path và component trong mảng routes. Thuộc tính path chỉ ra URL (như /about) và component xác định component Vue cần hiển thị. Cấu hình tối thiểu này đã đủ để tạo điều hướng hoạt động trong ứng dụng.

### #86. Mục đích của component router-view là gì?
**Mức độ:** `Junior`

Component router-view là một phần giữ chỗ hiển thị component khớp với route đang hoạt động. Nó hoạt động như một vùng chứa động được cập nhật tự động khi route thay đổi. Nếu không có router-view trong template, các component route không thể được render lên màn hình.

### #87. Thuộc tính nào của router-link xác định đích đến?
**Mức độ:** `Junior`

Thuộc tính to của component router-link xác định route đích. Nó có thể nhận một chuỗi đại diện cho path hoặc một đối tượng chứa name, params và query. Thuộc tính này tương đương với href của thẻ <a> nhưng được tối ưu hóa cho việc điều hướng của Vue Router.

### #88. Làm thế nào để thực hiện điều hướng bằng mã trong Vue Router?
**Mức độ:** `Junior`

Điều hướng bằng mã được thực hiện bằng cách sử dụng router.push với path hoặc một đối tượng route. Phương thức này cho phép điều hướng từ mã JavaScript mà không cần tương tác trực tiếp của người dùng. Nó hữu ích sau khi xác thực biểu mẫu, sau các hành động bất đồng bộ hoặc theo một logic nghiệp vụ cụ thể.

### #89. Cú pháp để định nghĩa một route động với tham số id là gì?
**Mức độ:** `Junior`

Các route động sử dụng cú pháp dấu hai chấm theo sau là tên tham số trong path. Ví dụ, /users/:id tạo một route khớp với /users/1, /users/42, v.v. Tham số id có thể truy cập được thông qua $route.params.id trong component. Cách tiếp cận này tránh việc phải tạo một route cho mỗi tài nguyên.

### #90. Làm thế nào để truy cập các tham số route trong một component?
**Mức độ:** `Junior`

Các tham số route có thể được truy cập qua $route.params trong template hoặc this.$route.params trong các method. Trong Composition API, phải sử dụng useRoute() để lấy đối tượng route. Các tham số này có tính phản ứng (reactive) và tự động cập nhật khi route thay đổi.

### #91. Sự khác biệt giữa route params và query parameters là gì?
**Mức độ:** `Junior`

route params là một phần của path của route (/users/:id trở thành /users/123) và bắt buộc phải có để route khớp. query parameters là tùy chọn, được thêm vào sau dấu chấm hỏi (/users?sort=name&page=2) và thường dùng cho bộ lọc hoặc tùy chọn. params xác định tài nguyên, còn query cấu hình nó.

### #92. Làm thế nào để truyền query parameters khi điều hướng?
**Mức độ:** `Junior`

Query parameters được truyền thông qua thuộc tính query của một đối tượng route trong router.push hoặc trong to của router-link. Ví dụ, router.push({ path: '/search', query: { term: 'vue' } }) tạo ra URL /search?term=vue. Cách tiếp cận này an toàn hơn việc xây dựng URL thủ công bằng cách nối chuỗi.

### #93. Phương thức nào cho phép điều hướng bằng cách thay thế mục hiện tại trong lịch sử?
**Mức độ:** `Junior`

Phương thức router.replace thay thế mục hiện tại trong lịch sử thay vì thêm một mục mới. Nó hữu ích cho việc chuyển hướng hoặc khi việc quay lại không nên trở về trang trước đó. Ví dụ, sau khi đăng nhập thành công, thay thế trang đăng nhập sẽ ngăn người dùng quay lại trang đó bằng nút quay lại.

### #94. Làm thế nào để định nghĩa nhiều tham số động trong cùng một route?
**Mức độ:** `Junior`

Nhiều tham số động được định nghĩa bằng cách sử dụng nhiều phân đoạn có dấu hai chấm trong path. Ví dụ, /posts/:category/:id cho phép thu thập hai tham số riêng biệt. Tất cả chúng đều có thể truy cập qua $route.params dưới dạng một đối tượng với các khóa tương ứng. Kỹ thuật này phổ biến cho các cấu trúc phân cấp.

### #95. Lợi ích của việc sử dụng named routes là gì?
**Mức độ:** `Junior`

Named routes cho phép tham chiếu một route bằng name của nó thay vì path. Nếu path thay đổi, chỉ cần sửa trong định nghĩa route mà không phải động đến tất cả các điều hướng. Điều này giúp mã dễ bảo trì hơn và tránh lỗi gõ sai trong URL. Việc điều hướng được thực hiện bằng router.push({ name: 'user', params: { id: 123 } }).

### #96. Làm thế nào để truy cập query parameters trong một component?
**Mức độ:** `Junior`

Query parameters có thể được truy cập qua $route.query trong template hoặc this.$route.query trong các method. Với một URL như /search?term=vue&category=tutorial, $route.query sẽ chứa { term: 'vue', category: 'tutorial' }. Các giá trị này luôn là chuỗi và có thể cần chuyển đổi sang số hoặc boolean.

### #97. navigation guard là gì?
**Mức độ:** `Junior`

navigation guard là một hàm chặn quá trình điều hướng để thực thi mã trước, trong hoặc sau khi route thay đổi. Nó cho phép kiểm tra xác thực, xác nhận quyền, tải dữ liệu hoặc hủy điều hướng. Các guard có thể là toàn cục (beforeEach), theo từng route (beforeEnter) hoặc bên trong component (beforeRouteEnter).

### #98. Khi nào nên dùng guard beforeEach?
**Mức độ:** `Junior`

Guard beforeEach được dùng cho logic áp dụng cho mọi lần điều hướng, chẳng hạn như kiểm tra xác thực người dùng trước mỗi lần thay đổi route. Nó được gọi toàn cục trên router và nhận các tham số to, from và next. Đây là nơi lý tưởng để triển khai bảo vệ truy cập tổng quát hoặc ghi log các thay đổi route.

### #99. Sự khác biệt giữa beforeEnter và beforeEach là gì?
**Mức độ:** `Junior`

Guard beforeEach mang tính toàn cục và chạy trước mọi điều hướng của ứng dụng. Guard beforeEnter được định nghĩa trong cấu hình của một route cụ thể và chỉ chạy khi truy cập route đó. beforeEnter tập trung hơn và hiệu quả hơn cho các kiểm tra riêng của một route, chẳng hạn như xác thực vai trò quản trị viên cho một admin dashboard.

### #100. Mục đích của guard afterEach là gì?
**Mức độ:** `Junior`

Guard afterEach chạy sau khi quá trình điều hướng hoàn tất và được xác nhận. Khác với các guard khác, nó không thể thay đổi hoặc hủy điều hướng vì điều hướng đã được thực hiện. Nó hữu ích cho analytics, logging, thay đổi tiêu đề trang hoặc đặt lại các trạng thái toàn cục. Nó nhận các tham số to và from nhưng không nhận next.
