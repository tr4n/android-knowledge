# 05. React Router

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#86** (`Junior`) — BrowserRouter trong React Router là gì?
- **#87** (`Junior`) — Nên dùng component nào để định nghĩa một route trong React Router?
- **#88** (`Junior`) — Mục đích của component Link trong React Router là gì?
- **#89** (`Junior`) — Vai trò của component Routes là gì?
- **#90** (`Junior`) — Làm thế nào để lấy tham số URL như :id trong /user/:id?
- **#91** (`Junior`) — Làm thế nào để render một component con mặc định tại đúng URL của route cha?
- **#92** (`Junior`) — Mục đích của hook useNavigate là gì?
- **#93** (`Junior`) — Làm thế nào để điều hướng đến trang trước với useNavigate?
- **#94** (`Junior`) — Sự khác biệt giữa useNavigate và component Navigate là gì?
- **#95** (`Junior`) — Làm thế nào để truyền state trong quá trình điều hướng với useNavigate?
- **#96** (`Junior`) — Hook nào để sử dụng để truy cập các query parameter (?page=1&sort=asc)?
- **#97** (`Junior`) — Làm thế nào để tạo route 404 cho các đường dẫn không tìm thấy?
- **#98** (`Junior`) — Một component nên đọc pathname và search hiện tại như thế nào để cập nhật khi điều hướng?
- **#99** (`Junior`) — Thực hành tốt nhất để tạo kiểu cho một Link đang hoạt động là gì?
- **#100** (`Junior`) — Làm thế nào để triển khai các nested routes?
- **#101** (`Junior`) — Component Outlet trong nested routes là gì?
- **#102** (`Junior`) — Làm thế nào để bảo vệ một route yêu cầu xác thực?
- **#103** (`Junior`) — Sự khác biệt giữa path='/users/:id' và path='/users/*' là gì?
- **#104** (`Junior`) — Làm thế nào để tự động chuyển hướng từ /old-path đến /new-path?
- **#105** (`Junior`) — Tại sao sử dụng tùy chọn replace trong navigate hoặc Navigate?

---

## Câu hỏi & Câu trả lời nhanh

### #86. BrowserRouter trong React Router là gì?
**Mức độ:** `Junior`

BrowserRouter sử dụng History API của trình duyệt để tạo URL sạch không có hash. Không giống HashRouter thêm # vào URL, BrowserRouter cung cấp trải nghiệm người dùng và SEO tốt hơn. Tuy nhiên, nó yêu cầu cấu hình máy chủ để xử lý đúng các route trong môi trường production.

### #87. Nên dùng component nào để định nghĩa một route trong React Router?
**Mức độ:** `Junior`

Component Route định nghĩa sự khớp giữa đường dẫn URL và component cần hiển thị. Nó phải được đặt bên trong component Routes để hoạt động đúng. Mỗi Route chỉ định path và element cần render khi URL khớp.

### #88. Mục đích của component Link trong React Router là gì?
**Mức độ:** `Junior`

Link tạo các liên kết điều hướng mà không tải lại trang. Không giống thẻ HTML native <a>, Link chặn các click và sử dụng History API để thay đổi URL. Điều này bảo toàn trạng thái ứng dụng và cung cấp điều hướng nhanh hơn, mượt mà hơn.

### #89. Vai trò của component Routes là gì?
**Mức độ:** `Junior`

Routes đóng vai trò là container kiểm tra tất cả các Route con và render cái khớp nhất với URL hiện tại. Nó thay thế component Switch từ React Router v5 và cung cấp logic khớp tốt hơn. Chỉ một Route con được render tại một thời điểm.

### #90. Làm thế nào để lấy tham số URL như :id trong /user/:id?
**Mức độ:** `Junior`

Hook useParams cung cấp quyền truy cập vào các tham số động được định nghĩa trong path của Route. Nó trả về một đối tượng chứa tất cả các tham số dưới dạng các cặp key-value. Ví dụ, với /user/:id, useParams() sẽ trả về đối tượng có thuộc tính id khớp với giá trị trong URL.

### #91. Làm thế nào để render một component con mặc định tại đúng URL của route cha?
**Mức độ:** `Junior`

Index route được render bên trong Outlet của cha khi URL khớp chính xác với cha, đóng vai trò là route con mặc định. Một route con path='*' khớp với mọi URL không khớp nằm bên dưới cha, không chỉ URL của chính cha; nội dung đặt cạnh Outlet hiển thị trên mọi URL con; còn chuyển hướng bằng Navigate thay đổi URL thay vì render tại URL đó.

### #92. Mục đích của hook useNavigate là gì?
**Mức độ:** `Junior`

useNavigate trả về một hàm để điều hướng theo cách lập trình đến các route khác nhau. Hữu ích cho việc điều hướng sau các hành động của người dùng như gửi form hoặc nhấn nút. Nó có thể chấp nhận một đường dẫn tuyệt đối, một số để điều hướng qua lịch sử, hoặc một đối tượng với các tùy chọn.

### #93. Làm thế nào để điều hướng đến trang trước với useNavigate?
**Mức độ:** `Junior`

Hàm navigate chấp nhận một số âm để quay lại trong lịch sử điều hướng. Truyền -1 tương đương với việc nhấn nút quay lại của trình duyệt. Tính năng này sử dụng History API bên dưới và cho phép quản lý lập trình điều hướng lịch sử.

### #94. Sự khác biệt giữa useNavigate và component Navigate là gì?
**Mức độ:** `Junior`

useNavigate là hook được sử dụng trong code để kích hoạt điều hướng theo cách mệnh lệnh, lý tưởng sau các sự kiện. Navigate là component khai báo chuyển hướng ngay khi render, hoàn hảo cho các chuyển hướng có điều kiện. Navigate phù hợp hơn cho các trường hợp mà chính việc render phải kích hoạt chuyển hướng.

### #95. Làm thế nào để truyền state trong quá trình điều hướng với useNavigate?
**Mức độ:** `Junior`

Hàm navigate chấp nhận đối số đối tượng thứ hai với thuộc tính state để truyền dữ liệu giữa các route. State này sau đó có thể được lấy với useLocation trong component đích. Cách tiếp cận này tránh truyền dữ liệu nhạy cảm trong URL và cho phép chuyển các đối tượng phức tạp.

### #96. Hook nào để sử dụng để truy cập các query parameter (?page=1&sort=asc)?
**Mức độ:** `Junior`

useSearchParams trả về một mảng chứa đối tượng URLSearchParams và một hàm để cập nhật nó. Nó hoạt động như useState nhưng đồng bộ hóa state với các query parameter URL. Điều này giúp dễ dàng quản lý bộ lọc, phân trang và sắp xếp trong URL.

### #97. Làm thế nào để tạo route 404 cho các đường dẫn không tìm thấy?
**Mức độ:** `Junior`

Một Route với path='*' là splat khớp với bất kỳ URL nào mà không route nào khác khớp. Từ v6, React Router xếp hạng các route theo độ cụ thể, nên vị trí của nó trong Routes không quan trọng. Nội dung đặt sau Routes hiển thị trên mọi trang, còn path '/' hoặc '404' chỉ khớp với đúng URL đó, không khớp với các URL không xác định.

### #98. Một component nên đọc pathname và search hiện tại như thế nào để cập nhật khi điều hướng?
**Mức độ:** `Junior`

useLocation trả về đối tượng location của router (pathname, search, hash, state, key) và render lại component mỗi khi điều hướng thay đổi nó. window.location không phải state của React, nên việc đọc nó không khiến component theo dõi điều hướng. useParams chỉ trả về các phân đoạn động, và BrowserRouter không truyền prop location nào.

### #99. Thực hành tốt nhất để tạo kiểu cho một Link đang hoạt động là gì?
**Mức độ:** `Junior`

NavLink là phiên bản chuyên biệt của Link tự động thêm class 'active' vào liên kết khớp với URL hiện tại. Nó cũng chấp nhận hàm className hoặc style nhận đối tượng { isActive } để kiểm soát tốt hơn. Điều này tránh phải so sánh URL thủ công với useLocation.

### #100. Làm thế nào để triển khai các nested routes?
**Mức độ:** `Junior`

Nested routes được định nghĩa bằng cách đặt các component Route bên trong các Route khác. Component cha phải bao gồm Outlet để chỉ ra nơi render các route con. Kiến trúc này cho phép tạo các layout phức tạp với các phần chung và nội dung biến đổi, như dashboard với sidebar cố định.

### #101. Component Outlet trong nested routes là gì?
**Mức độ:** `Junior`

Outlet là một placeholder render component Route con khớp với URL hiện tại. Nó phải được đặt trong component cha để chỉ ra nơi hiển thị các nested route. Không có Outlet, các route con sẽ không được render dù URL có khớp. Đây là tương đương của children trong nested routing.

### #102. Làm thế nào để bảo vệ một route yêu cầu xác thực?
**Mức độ:** `Junior`

Một component wrapper đọc trạng thái auth và render Navigate đến trang đăng nhập, hoặc render children khi người dùng đã đăng nhập. Ẩn link vẫn để URL truy cập được bằng cách gõ trực tiếp, Route path='*' chỉ bắt các URLs không khớp với route nào khác, còn Suspense xử lý trạng thái loading chứ không kiểm soát truy cập.

### #103. Sự khác biệt giữa path='/users/:id' và path='/users/*' là gì?
**Mức độ:** `Junior`

Cái đầu tiên định nghĩa tham số động :id bắt một phân đoạn URL đơn, trong khi dấu hoa thị * bắt tất cả các phân đoạn còn lại sau /users/. Ví dụ, :id chỉ khớp với /users/123, nhưng * khớp với /users/123/profile/settings. Dấu hoa thị hữu ích cho các nested route hoặc wildcard.

### #104. Làm thế nào để tự động chuyển hướng từ /old-path đến /new-path?
**Mức độ:** `Junior`

Tạo Route với path='/old-path' mà element là component Navigate trỏ đến /new-path. Component Navigate tự động kích hoạt chuyển hướng khi render. Có thể thêm tùy chọn replace để thay thế mục lịch sử thay vì thêm mục mới.

### #105. Tại sao sử dụng tùy chọn replace trong navigate hoặc Navigate?
**Mức độ:** `Junior`

Tùy chọn replace thay thế mục lịch sử hiện tại thay vì thêm mục mới. Điều này ngăn người dùng quay lại trang trước bằng nút quay lại. Hữu ích cho các chuyển hướng sau khi đăng nhập hoặc sau khi xóa tài nguyên, nơi việc quay lại trang trước không có ý nghĩa.
