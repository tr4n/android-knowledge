# 06. Pinia State Management

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#101** (`Junior`) — Pinia store là gì?
- **#102** (`Junior`) — Nên dùng hàm nào để tạo một Pinia store?
- **#103** (`Junior`) — Trong một Pinia store, làm thế nào để định nghĩa dữ liệu state?
- **#104** (`Junior`) — Actions trong một Pinia store là gì?
- **#105** (`Junior`) — Getters trong một Pinia store là gì?
- **#106** (`Junior`) — Làm thế nào để truy cập một Pinia store trong một component Vue?
- **#107** (`Junior`) — Lợi ích chính của việc định nghĩa getters thay vì truy cập trực tiếp vào state là gì?
- **#108** (`Junior`) — Làm thế nào để gọi một action của Pinia store trong một component?
- **#109** (`Junior`) — Sự khác biệt chính giữa Pinia và Vuex là gì?
- **#110** (`Junior`) — Làm thế nào để thay đổi nhiều thuộc tính state trong một thao tác duy nhất trong Pinia?
- **#111** (`Junior`) — Làm thế nào để truy cập state của một store khác từ một Pinia store?
- **#112** (`Junior`) — Điều gì xảy ra nếu truy cập một Pinia store trước khi nó được khởi tạo?
- **#113** (`Junior`) — Làm thế nào để đặt lại một Pinia store về trạng thái ban đầu?
- **#114** (`Junior`) — Làm thế nào để lắng nghe các thay đổi của một Pinia store bên trong một component?
- **#115** (`Junior`) — Làm thế nào để destructure state của Pinia store mà vẫn giữ được tính reactive?
- **#116** (`Junior`) — Setup store trong Pinia là gì và khi nào nên dùng nó?
- **#117** (`Junior`) — Trong một setup store, làm thế nào để định nghĩa state, getters và actions?
- **#118** (`Junior`) — Làm thế nào để dùng một composable trong một setup store của Pinia?
- **#119** (`Junior`) — Làm thế nào để chia sẻ logic giữa nhiều Pinia store?
- **#120** (`Junior`) — Lưu ý quan trọng nào khi dùng Pinia với Server-Side Rendering trong Nuxt?

---

## Câu hỏi & Câu trả lời nhanh

### #101. Pinia store là gì?
**Mức độ:** `Junior`

Pinia store là một đối tượng reactive tập trung chứa state, getters và actions để quản lý trạng thái của ứng dụng. Khác với Vuex, Pinia đơn giản hóa cú pháp bằng cách loại bỏ mutations và cung cấp hỗ trợ TypeScript native. Pinia store cho phép chia sẻ dữ liệu và logic nghiệp vụ giữa nhiều component theo cách có tổ chức và dễ bảo trì.

### #102. Nên dùng hàm nào để tạo một Pinia store?
**Mức độ:** `Junior`

Hàm defineStore là phương pháp tiêu chuẩn để tạo một Pinia store. Nó nhận một định danh duy nhất làm tham số đầu tiên và, làm tham số thứ hai, một đối tượng options (option store) hoặc một hàm setup (setup store). Hàm này trả về một composable có thể được dùng trong các component để truy cập store.

### #103. Trong một Pinia store, làm thế nào để định nghĩa dữ liệu state?
**Mức độ:** `Junior`

Trong một option store của Pinia, state được định nghĩa là một hàm trả về một đối tượng chứa dữ liệu reactive. Cách tiếp cận theo kiểu hàm này đảm bảo mỗi instance của store có trạng thái riêng biệt được cô lập. State tự động trở thành reactive nhờ hệ thống reactivity của Vue, cho phép các component phản ứng với những thay đổi của dữ liệu.

### #104. Actions trong một Pinia store là gì?
**Mức độ:** `Junior`

Actions là các phương thức thay đổi state và có thể chứa logic nghiệp vụ bất đồng bộ. Khác với Vuex vốn bắt buộc dùng mutations cho các thay đổi đồng bộ, Pinia cho phép thay đổi trực tiếp state bên trong actions. Actions có thể gọi các actions khác, truy cập state thông qua this và xử lý các thao tác bất đồng bộ như các lời gọi API.

### #105. Getters trong một Pinia store là gì?
**Mức độ:** `Junior`

Getters là các thuộc tính computed dẫn xuất giá trị từ state. Chúng được lưu vào cache tự động và chỉ tính toán lại khi các phụ thuộc của chúng thay đổi, qua đó tối ưu hiệu năng. Getters có thể truy cập các getters khác trong cùng store và thậm chí các store khác, cho phép tạo ra các giá trị dẫn xuất phức tạp mà không lặp lại logic.

### #106. Làm thế nào để truy cập một Pinia store trong một component Vue?
**Mức độ:** `Junior`

Để truy cập một Pinia store, chỉ cần gọi hàm được trả về bởi defineStore, thường được đặt tên với tiền tố use. Hàm này có thể được gọi trong setup, computed, watcher hoặc các lifecycle hook. Store trả về là reactive và cho phép truy cập trực tiếp vào state, getters và actions thông qua các thuộc tính đơn giản.

### #107. Lợi ích chính của việc định nghĩa getters thay vì truy cập trực tiếp vào state là gì?
**Mức độ:** `Junior`

Getters cung cấp cơ chế cache tự động và chỉ tính toán lại giá trị khi các phụ thuộc của chúng thay đổi. Điều này cải thiện đáng kể hiệu năng vì các phép tính tốn kém không bị lặp lại một cách không cần thiết. Ngoài ra, getters tập trung hóa logic biến đổi dữ liệu, tránh trùng lặp mã trong các component và giúp việc bảo trì dễ dàng hơn.

### #108. Làm thế nào để gọi một action của Pinia store trong một component?
**Mức độ:** `Junior`

Các action của Pinia store có thể được truy cập như những phương thức đơn giản của đối tượng store. Chỉ cần gọi action trực tiếp bằng cú pháp dấu chấm, giống như bất kỳ phương thức JavaScript thông thường nào. Các action có thể đồng bộ hoặc bất đồng bộ và trả về một promise nếu chúng chứa mã bất đồng bộ, cho phép dùng await để chờ chúng hoàn tất.

### #109. Sự khác biệt chính giữa Pinia và Vuex là gì?
**Mức độ:** `Junior`

Pinia loại bỏ khái niệm mutations và cho phép thay đổi state trực tiếp trong actions, qua đó đơn giản hóa đáng kể cú pháp. Vuex áp đặt sự phân tách nghiêm ngặt giữa mutations đồng bộ và actions bất đồng bộ, làm tăng tính dài dòng. Pinia cũng cung cấp hỗ trợ TypeScript native tốt hơn, một API đơn giản hơn và tích hợp tốt hơn với Composition API của Vue 3.

### #110. Làm thế nào để thay đổi nhiều thuộc tính state trong một thao tác duy nhất trong Pinia?
**Mức độ:** `Junior`

Phương thức patch cho phép thay đổi nhiều thuộc tính state trong một thao tác nguyên tử duy nhất. Nó nhận một đối tượng chứa các thay đổi hoặc một hàm nhận state làm tham số. Cách tiếp cận này tối ưu hiệu năng bằng cách gom các cập nhật lại và chỉ kích hoạt một thông báo thay đổi duy nhất tới các component đã đăng ký.

### #111. Làm thế nào để truy cập state của một store khác từ một Pinia store?
**Mức độ:** `Junior`

Để truy cập một store khác từ một Pinia store, chỉ cần gọi hàm của store đích trong một getter hoặc action. Pinia tự động quản lý các phụ thuộc giữa các store và đảm bảo tính reactive. Việc kết hợp store này cho phép tạo ra các kiến trúc mô-đun, trong đó mỗi store có một trách nhiệm cụ thể nhưng vẫn có thể tương tác với các store khác.

### #112. Điều gì xảy ra nếu truy cập một Pinia store trước khi nó được khởi tạo?
**Mức độ:** `Junior`

Pinia sử dụng cơ chế lazy loading, trong đó các store được tạo khi sử dụng lần đầu. Nếu cố truy cập một store trước khi createPinia được cài đặt trong ứng dụng Vue, một lỗi sẽ được ném ra. Vì vậy, điều thiết yếu là cài đặt Pinia bằng app.use trước khi sử dụng các store, thường là trong tệp main hoặc tệp entry của ứng dụng.

### #113. Làm thế nào để đặt lại một Pinia store về trạng thái ban đầu?
**Mức độ:** `Junior`

Phương thức reset cho phép đặt lại một store về trạng thái ban đầu được định nghĩa trong hàm state. Phương thức này đặc biệt hữu ích khi đăng xuất người dùng hoặc để dọn dẹp dữ liệu giữa các ngữ cảnh sử dụng khác nhau. Nó khôi phục tất cả các thuộc tính state về giá trị mặc định mà không ảnh hưởng đến các store khác.

### #114. Làm thế nào để lắng nghe các thay đổi của một Pinia store bên trong một component?
**Mức độ:** `Junior`

Phương thức subscribe cho phép lắng nghe tất cả các thay đổi state của một store và thực thi một callback mỗi khi có thay đổi. Nó nhận một mutation mô tả thay đổi cùng với trạng thái mới. Phương thức này hữu ích để đồng bộ dữ liệu với localStorage, ghi log các thay đổi, hoặc kích hoạt các tác dụng phụ. Listener được tự động dọn dẹp khi component bị hủy.

### #115. Làm thế nào để destructure state của Pinia store mà vẫn giữ được tính reactive?
**Mức độ:** `Junior`

Hàm storeToRefs cho phép destructure state và getters của một store mà vẫn giữ được tính reactive. Nếu không có storeToRefs, việc destructure thông thường sẽ mất tính reactive vì nó tạo ra các bản sao của giá trị. Hàm này rất cần thiết để sử dụng các thuộc tính của store một cách thuận tiện trong template mà không mất đồng bộ tự động với các thay đổi của state.

### #116. Setup store trong Pinia là gì và khi nào nên dùng nó?
**Mức độ:** `Junior`

Một setup store sử dụng Composition API và định nghĩa store như một hàm setup tương tự các component Vue. Cách tiếp cận này mang lại nhiều linh hoạt hơn để tạo logic phức tạp, chia sẻ mã với các composable và tổ chức mã một cách tự do hơn. Setup store phù hợp hơn cho các store phức tạp cần kết hợp nâng cao, trong khi option store phù hợp hơn cho các trường hợp đơn giản.

### #117. Trong một setup store, làm thế nào để định nghĩa state, getters và actions?
**Mức độ:** `Junior`

Trong một setup store, state được tạo bằng ref hoặc reactive, getters là computed, và actions là các hàm đơn giản. Cách tiếp cận này tuân theo chính xác cú pháp Composition API được dùng trong các component Vue. Tất cả các thuộc tính và hàm được trả về bởi hàm setup đều có thể truy cập được trên instance của store.

### #118. Làm thế nào để dùng một composable trong một setup store của Pinia?
**Mức độ:** `Junior`

Setup store cho phép sử dụng trực tiếp các composable của Vue như trong một component thông thường. Chỉ cần gọi composable trong hàm setup của store và trả về các giá trị của nó nếu cần. Cách tiếp cận này giúp dễ dàng tái sử dụng logic được chia sẻ giữa các component và store, chẳng hạn như quản lý yêu cầu API với useFetch hoặc quản lý trạng thái cục bộ với useState.

### #119. Làm thế nào để chia sẻ logic giữa nhiều Pinia store?
**Mức độ:** `Junior`

Việc kết hợp store là phương pháp được khuyến nghị để chia sẻ logic giữa các store. Một store có thể gọi các action hoặc truy cập state của một store khác chỉ bằng cách gọi hàm của nó. Đối với logic có thể tái sử dụng nhưng không gắn riêng với một store, tốt hơn là tạo các composable có thể được dùng trong nhiều setup store. Cách tiếp cận mô-đun này thúc đẩy việc tách biệt trách nhiệm và khả năng tái sử dụng mã.

### #120. Lưu ý quan trọng nào khi dùng Pinia với Server-Side Rendering trong Nuxt?
**Mức độ:** `Junior`

Trong bối cảnh SSR, mỗi yêu cầu phải có instance Pinia riêng để tránh ô nhiễm state giữa các người dùng khác nhau. Nuxt tự động xử lý điều này bằng cách tạo một instance Pinia mới cho mỗi yêu cầu. Điều quan trọng là không tạo trạng thái toàn cục bên ngoài các store và khởi tạo dữ liệu trong actions thay vì trực tiếp trong state để tránh rò rỉ dữ liệu giữa các yêu cầu.
