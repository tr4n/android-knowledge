# 20. Zustand State Management

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#393** (`Mid-level`) — Zustand là gì?
- **#394** (`Mid-level`) — Làm thế nào để tạo một Zustand store cơ bản?
- **#395** (`Mid-level`) — Làm thế nào để truy cập state của Zustand store trong một component?
- **#396** (`Mid-level`) — Vai trò của selector trong Zustand là gì?
- **#397** (`Mid-level`) — Làm thế nào để chọn nhiều giá trị của store dưới dạng một object mà không gặp vấn đề re-render?
- **#398** (`Mid-level`) — Làm thế nào để thay đổi state trong một store Zustand?
- **#399** (`Mid-level`) — Lợi thế của middleware Immer trong Zustand là gì?
- **#400** (`Mid-level`) — Mục đích của middleware devtools trong Zustand là gì?
- **#401** (`Mid-level`) — Làm thế nào để lưu trữ vĩnh viễn một store Zustand trong localStorage?
- **#402** (`Mid-level`) — Lợi thế chính của Zustand so với Redux là gì?
- **#403** (`Mid-level`) — Sự khác biệt giữa Zustand và Context API là gì?
- **#404** (`Mid-level`) — Làm thế nào để chia một store Zustand thành nhiều slices?
- **#405** (`Mid-level`) — Làm thế nào để khai báo kiểu đúng cho một store Zustand với TypeScript?
- **#406** (`Mid-level`) — Làm thế nào để ngăn state của store Zustand bị rò rỉ giữa các unit test?
- **#407** (`Mid-level`) — Kỹ thuật nào tối ưu hóa hiệu suất của các selectors phức tạp?
- **#408** (`Mid-level`) — Làm thế nào để reset store Zustand về trạng thái ban đầu?
- **#409** (`Mid-level`) — Làm thế nào để subscribe các thay đổi của store bên ngoài React?
- **#410** (`Mid-level`) — Khi nào nên ưu tiên Zustand hơn các giải pháp state management khác?

---

## Câu hỏi & Câu trả lời nhanh

### #393. Zustand là gì?
**Mức độ:** `Mid-level`

Zustand là một thư viện state management nhỏ gọn cho React. Store được tạo bằng create(), hàm này trả về một hook dùng được trong bất kỳ component nào, nên không cần Provider bọc quanh cây component. Các component subscribe thông qua selectors và chỉ re-render khi phần state được chọn thay đổi, nhờ đó tránh được cả boilerplate của Redux lẫn việc re-render diện rộng do một giá trị Context dùng chung gây ra.

### #394. Làm thế nào để tạo một Zustand store cơ bản?
**Mức độ:** `Mid-level`

Hàm create() được sử dụng để khởi tạo một Zustand store. Nó nhận một hàm callback với set và get làm tham số, cho phép bạn định nghĩa state ban đầu và các actions. Store được trả về là một React hook có thể sử dụng trực tiếp trong các component. Cách tiếp cận này loại bỏ nhu cầu về boilerplate như action creators hay reducers của Redux.

### #395. Làm thế nào để truy cập state của Zustand store trong một component?
**Mức độ:** `Mid-level`

Store được tạo bằng create() trả về một React hook có thể gọi trực tiếp trong các functional component. Hook này nhận một selector tùy chọn để trích xuất chỉ phần state cần thiết. Không có selector, nó trả về toàn bộ state, nhưng điều này có thể gây ra re-render không cần thiết. Cách tiếp cận hook-first làm cho Zustand rất trực quan cho các nhà phát triển React hiện đại.

### #396. Vai trò của selector trong Zustand là gì?
**Mức độ:** `Mid-level`

Selector là một hàm trích xuất một phần cụ thể của state từ store. Bằng cách truyền selector cho store hook, component chỉ re-render khi phần được chọn thay đổi, không phải mỗi khi store thay đổi. Tối ưu hóa này rất quan trọng cho hiệu năng trong các ứng dụng vừa và lớn. Selector cũng cho phép tính toán state phái sinh mà không cần lưu trữ.

### #397. Làm thế nào để chọn nhiều giá trị của store dưới dạng một object mà không gặp vấn đề re-render?
**Mức độ:** `Mid-level`

Trong Zustand v5, hook của store so sánh kết quả selector bằng Object.is và không nhận hàm so sánh bằng nhau. Một selector tạo object hoặc array mới ở mỗi lần gọi sẽ không bao giờ được coi là bằng nhau và có thể dẫn đến vòng lặp Maximum update depth exceeded. useShallow thì so sánh các thuộc tính ở cấp đầu tiên. Truyền shallow làm tham số thứ hai là cách làm của v4 và giờ cần dùng createWithEqualityFn.

### #398. Làm thế nào để thay đổi state trong một store Zustand?
**Mức độ:** `Mid-level`

Hàm set() được cung cấp bởi create() cho phép thay đổi state. Nó chấp nhận một object một phần sẽ được merge với state hiện tại, hoặc một hàm nhận state hiện tại và trả về các thay đổi. Hàm get() cho phép truy cập state hiện tại trong các actions. API đơn giản này loại bỏ nhu cầu sử dụng reducers phức tạp, đồng thời cho phép cả cập nhật đồng bộ và bất đồng bộ.

### #399. Lợi thế của middleware Immer trong Zustand là gì?
**Mức độ:** `Mid-level`

Middleware Immer cho phép viết các mutation dường như trực tiếp lên state trong khi vẫn duy trì tính immutability. Thay vì tạo thủ công các object mới bằng spread operator, bạn có thể sửa đổi draft của state như thể nó là mutable. Immer xử lý việc tạo ra state immutable mới. Điều này đơn giản hóa đáng kể việc quản lý các cấu trúc dữ liệu lồng nhau phức tạp và giảm lỗi.

### #400. Mục đích của middleware devtools trong Zustand là gì?
**Mức độ:** `Mid-level`

Middleware devtools kết nối store với extension trình duyệt Redux DevTools, nhờ đó bạn có thể kiểm tra state, theo dõi lịch sử thay đổi và thực hiện time-travel debugging. Truyền tên action làm tham số thứ ba của set() sẽ gắn nhãn cho từng thay đổi trong timeline. Middleware này thường chỉ được bật trong quá trình phát triển thông qua tùy chọn enabled của nó.

### #401. Làm thế nào để lưu trữ vĩnh viễn một store Zustand trong localStorage?
**Mức độ:** `Mid-level`

Middleware persist() cho phép tự động lưu state vào localStorage hoặc sessionStorage. Bạn phải chỉ định một tên duy nhất cho storage key. Middleware xử lý serialization/deserialization JSON tự động và khôi phục state khi tải trang. Có thể chỉ lưu một phần state với tùy chọn partialize, hoặc tùy chỉnh storage được sử dụng để hỗ trợ các backend khác như IndexedDB.

### #402. Lợi thế chính của Zustand so với Redux là gì?
**Mức độ:** `Mid-level`

Zustand không cần action creators, reducers hay Provider: store là một hook được tạo bằng create(), và actions là các hàm thông thường gọi set(). Code luôn ngắn gọn và gần với React thuần. Redux Toolkit đã giảm bớt boilerplate của Redux nhưng vẫn yêu cầu slices, một store được cấu hình và một Provider.

### #403. Sự khác biệt giữa Zustand và Context API là gì?
**Mức độ:** `Mid-level`

Context API gây ra re-render tất cả các component consumer khi bất kỳ giá trị context nào thay đổi, ngay cả khi một component chỉ sử dụng một phần nhỏ. Zustand cho phép subscription chi tiết thông qua selectors, tránh các re-render không cần thiết. Ngoài ra, Context yêu cầu một Provider trong cây React, trong khi Zustand hoạt động bên ngoài React. Đối với shared state phức tạp, Zustand cung cấp hiệu suất và developer experience tốt hơn.

### #404. Làm thế nào để chia một store Zustand thành nhiều slices?
**Mức độ:** `Mid-level`

Slicing pattern bao gồm việc tạo các hàm riêng biệt cho mỗi domain của state, sau đó kết hợp chúng trong create(). Mỗi slice-function nhận set, get và api, và trả về phần state của nó cùng với các actions. Cách tiếp cận này cải thiện tổ chức code và khả năng bảo trì cho các store phức tạp. Các slices có thể nằm trong các file riêng biệt và được import, giúp code-splitting và unit testing dễ dàng hơn.

### #405. Làm thế nào để khai báo kiểu đúng cho một store Zustand với TypeScript?
**Mức độ:** `Mid-level`

Định nghĩa một interface cho state và actions rồi truyền nó cho create bằng dạng curried create<State>()(...). Lần gọi bổ sung này cho phép TypeScript suy luận type của middleware, trong khi set và get vẫn được khai báo type từ interface. StateCreator được dùng để khai báo type cho các hàm slice trong slices pattern. Cách này mang lại type safety hoàn toàn và autocomplete mà không cần chú thích type cho từng action.

### #406. Làm thế nào để ngăn state của store Zustand bị rò rỉ giữa các unit test?
**Mức độ:** `Mid-level`

Một store được tạo bằng create() tồn tại ở cấp module, nên state của nó được giữ lại từ test này sang test khác, và việc mount lại các component không reset được nó. Hướng dẫn testing của Zustand mock create để mỗi store ghi lại state ban đầu của nó, sau đó gọi setState với state đó và cờ replace trong afterEach. Nhờ vậy mỗi test đều bắt đầu với một store sạch.

### #407. Kỹ thuật nào tối ưu hóa hiệu suất của các selectors phức tạp?
**Mức độ:** `Mid-level`

Selector chạy ở mỗi lần store thay đổi và kết quả của nó được so sánh bằng Object.is. Trả về một object hoặc array mới mỗi lần sẽ làm phép so sánh này mất tác dụng, vì vậy hãy tính các giá trị dẫn xuất từ những tham chiếu ổn định, bọc các selector trả về nhiều giá trị bằng useShallow, và memoize các phép tính tốn kém, ví dụ dùng useMemo trên dữ liệu đã chọn. useTransition và PureComponent không thay đổi giá trị mà selector trả về.

### #408. Làm thế nào để reset store Zustand về trạng thái ban đầu?
**Mức độ:** `Mid-level`

Bạn cần tạo một action reset trong store sử dụng set() để khôi phục state ban đầu. Một thực hành tốt là lưu trữ state ban đầu trong một hằng số và tạo một hàm reset gọi set() với hằng số này. Đối với các store sử dụng persist, bạn cũng cần xóa localStorage. Một số lập trình viên thích định nghĩa nhiều hàm reset từng phần để chỉ reset những phần nhất định của state khi cần.

### #409. Làm thế nào để subscribe các thay đổi của store bên ngoài React?
**Mức độ:** `Mid-level`

Store Zustand cung cấp phương thức subscribe() chấp nhận một callback được gọi mỗi khi state thay đổi. Hàm này trả về một hàm unsubscribe để gọi khi cleanup. Cách tiếp cận này cho phép sử dụng Zustand trong code vanilla JavaScript, workers hoặc các framework không phải React. Cũng có thể truy cập state hiện tại bằng getState() mà không kích hoạt re-render, hữu ích trong các event handler hoặc middleware.

### #410. Khi nào nên ưu tiên Zustand hơn các giải pháp state management khác?
**Mức độ:** `Mid-level`

Zustand phù hợp với client state dùng chung mà nhiều component ở xa nhau cùng đọc, như tùy chọn UI, dữ liệu phiên đăng nhập hoặc giỏ hàng, khi đội ngũ muốn ít thủ tục. Selectors giúp re-render đúng chỗ. Dữ liệu server nên nằm trong một thư viện cache như TanStack Query, còn state chỉ dùng bởi một component thì giữ trong useState. Các đội ngũ lớn hơn vẫn có thể chọn Redux Toolkit vì các quy ước chặt chẽ của nó.
