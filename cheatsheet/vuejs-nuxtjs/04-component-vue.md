# 04. Component Vue

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#63** (`Junior`) — Component Vue là gì?
- **#64** (`Junior`) — Làm thế nào để khai báo props trong một component Vue 3 với script setup?
- **#65** (`Junior`) — Hook onMounted() có chức năng gì trong lifecycle của một component?
- **#66** (`Junior`) — Làm thế nào để một component con emit một event đến component cha của nó?
- **#67** (`Junior`) — Slots được dùng để làm gì trong một component Vue?
- **#68** (`Junior`) — Thuộc tính scoped trên thẻ <style> cho phép điều gì trong một component Vue?
- **#69** (`Junior`) — Sự khác biệt giữa props và data trong một component Vue là gì?
- **#70** (`Junior`) — Làm thế nào để tạo một named slot trong một component?
- **#71** (`Junior`) — Nên dùng hook nào để dọn dẹp tài nguyên (timer, event listener) trước khi component bị hủy?
- **#72** (`Junior`) — Trong MVVM, lợi ích chính của việc validate props với kiểu dữ liệu và validator là gì?
- **#73** (`Junior`) — Scoped slot là gì và khi nào nên sử dụng nó?
- **#74** (`Junior`) — Sự khác biệt giữa đăng ký component toàn cục và cục bộ là gì?
- **#75** (`Junior`) — Làm thế nào để triển khai một v-model tùy chỉnh trong component con với Vue 3?
- **#76** (`Junior`) — Vai trò của component <component :is="..." /> đối với các component động là gì?
- **#77** (`Junior`) — Component <keep-alive> trong Vue được dùng để làm gì?
- **#78** (`Junior`) — Phương pháp tốt nhất để giao tiếp giữa các component anh em (sibling) là gì?
- **#79** (`Junior`) — provide/inject hoạt động như thế nào để chia sẻ dữ liệu giữa các component tổ tiên và component con cháu?
- **#80** (`Junior`) — Khi nào nên dùng onBeforeUpdate và onUpdated trong lifecycle của một component?
- **#81** (`Junior`) — Tại sao nên tránh thay đổi trực tiếp props trong một component con?
- **#82** (`Junior`) — Sự khác biệt giữa fallthrough attributes và defineOptions({ inheritAttrs: false }) là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #63. Component Vue là gì?
**Mức độ:** `Junior`

Component Vue là một Vue instance có thể tái sử dụng và có tên. Nó đóng gói HTML, CSS và JavaScript thành một đơn vị logic độc lập. Các component cho phép chia giao diện người dùng thành những phần có thể tái sử dụng và dễ bảo trì. Mỗi component có template, logic và style riêng, giúp việc tổ chức mã nguồn và tái sử dụng trở nên dễ dàng hơn.

### #64. Làm thế nào để khai báo props trong một component Vue 3 với script setup?
**Mức độ:** `Junior`

Trong Vue 3 với script setup, defineProps() là một compiler macro cho phép khai báo props mà không cần import tường minh. Macro này tự động tạo ra mã cần thiết và đưa props vào template. Nó hỗ trợ kiểm tra kiểu của TypeScript và JavaScript, giúp mã ngắn gọn và an toàn về kiểu hơn so với cách tiếp cận Options API.

### #65. Hook onMounted() có chức năng gì trong lifecycle của một component?
**Mức độ:** `Junior`

Hook onMounted() được thực thi sau khi component đã được mount vào DOM. Đây là thời điểm lý tưởng để thực hiện các thao tác cần truy cập DOM, như khởi tạo thư viện bên thứ ba, lấy dữ liệu qua API, hoặc thao tác trực tiếp với các phần tử DOM. Ở giai đoạn này, template đã được render và có thể truy cập các refs.

### #66. Làm thế nào để một component con emit một event đến component cha của nó?
**Mức độ:** `Junior`

Một component con dùng defineEmits() để khai báo các event mà nó có thể emit, sau đó gọi hàm emit được trả về để kích hoạt event. Component cha lắng nghe event này bằng v-on hoặc @. Mẫu này cho phép giao tiếp một chiều từ dưới lên, tuân theo nguyên tắc luồng dữ liệu của Vue, trong đó props chảy xuống còn event chảy lên.

### #67. Slots được dùng để làm gì trong một component Vue?
**Mức độ:** `Junior`

Slots cho phép component cha truyền nội dung HTML tùy chỉnh vào template của component con. Phần tử <slot> đóng vai trò như một placeholder nơi nội dung của component cha sẽ được chèn vào. Điều này giúp các component linh hoạt và tái sử dụng hơn, cho phép tạo các component wrapper tổng quát như modal, card hoặc layout chấp nhận nội dung thay đổi.

### #68. Thuộc tính scoped trên thẻ <style> cho phép điều gì trong một component Vue?
**Mức độ:** `Junior`

Thuộc tính scoped giới hạn việc áp dụng các style CSS chỉ cho component hiện tại, tránh xung đột style với các component khác. Vue tự động thêm một thuộc tính data duy nhất vào các phần tử của component và các selector CSS. Điều này đảm bảo việc đóng gói style mà không ảnh hưởng đến phần còn lại của ứng dụng, giúp dễ bảo trì hơn và ngăn rò rỉ style toàn cục.

### #69. Sự khác biệt giữa props và data trong một component Vue là gì?
**Mức độ:** `Junior`

Props là dữ liệu được truyền từ component cha sang component con và chỉ đọc trong component con, theo luồng một chiều. Data (hoặc các biến phản ứng với ref/reactive trong Composition API) là dữ liệu nội bộ mà chính component quản lý và có thể thay đổi. Props cho phép giao tiếp giữa cha và con, trong khi data quản lý trạng thái cục bộ của component.

### #70. Làm thế nào để tạo một named slot trong một component?
**Mức độ:** `Junior`

Một named slot được tạo bằng thuộc tính name trên phần tử <slot> trong component con, ví dụ <slot name="header">. Component cha sử dụng v-slot:slotName (hoặc #slotName ở dạng viết tắt) trên một phần tử <template> để nhắm đến slot cụ thể này. Named slot cho phép có nhiều vùng nội dung tùy chỉnh trong cùng một component, như header, body và footer của một card.

### #71. Nên dùng hook nào để dọn dẹp tài nguyên (timer, event listener) trước khi component bị hủy?
**Mức độ:** `Junior`

Hook onUnmounted() (hoặc onBeforeUnmount()) thực thi ngay trước hoặc sau khi component bị hủy. Đây là thời điểm lý tưởng để dọn dẹp tài nguyên: clearInterval/clearTimeout cho timer, removeEventListener cho event listener, hoặc hủy các request đang chạy. Không dọn dẹp có thể gây ra memory leak, khi các tham chiếu vẫn tồn tại sau khi component bị hủy.

### #72. Trong MVVM, lợi ích chính của việc validate props với kiểu dữ liệu và validator là gì?
**Mức độ:** `Junior`

Việc validate props cho phép phát hiện sớm các lỗi kiểu dữ liệu và giá trị không hợp lệ ngay trong quá trình phát triển, nâng cao độ bền vững của mã. Nó cũng ghi lại giao diện công khai của component, đóng vai trò như một hợp đồng giữa component cha và con. Vue hiển thị warning ở chế độ development nếu props không đáp ứng các ràng buộc đã định nghĩa, giúp việc debug dễ dàng hơn và làm cho component dễ dự đoán và dễ bảo trì hơn.

### #73. Scoped slot là gì và khi nào nên sử dụng nó?
**Mức độ:** `Junior`

Scoped slot cho phép component con truyền dữ liệu vào nội dung slot do component cha cung cấp. Component con phơi bày dữ liệu qua v-bind trên <slot>, và component cha truy cập nó bằng v-slot="slotProps". Điều này hữu ích để tạo các component danh sách có thể tái sử dụng, trong đó component cha kiểm soát cách render của từng mục trong khi vẫn tận dụng logic của component con (phân trang, lọc, sắp xếp).

### #74. Sự khác biệt giữa đăng ký component toàn cục và cục bộ là gì?
**Mức độ:** `Junior`

Đăng ký toàn cục với app.component() làm cho component có sẵn ở mọi nơi trong ứng dụng mà không cần import rõ ràng, nhưng bao gồm tất cả các component toàn cục trong bundle ngay cả khi không được sử dụng. Đăng ký cục bộ yêu cầu import và khai báo component trong mỗi file sử dụng nó, cho phép tree-shaking và giảm kích thước bundle. Trong Vue 3 với script setup, chỉ cần import là đủ để đăng ký cục bộ.

### #75. Làm thế nào để triển khai một v-model tùy chỉnh trong component con với Vue 3?
**Mức độ:** `Junior`

Trong Vue 3, v-model mặc định sử dụng một prop modelValue và một sự kiện update:modelValue. Component con nhận modelValue qua defineProps() và emit update:modelValue bằng defineEmits(). Component cha có thể dùng v-model="value" như cách viết tắt của :modelValue="value" @update:modelValue="value = $event". Vue 3 cũng cho phép nhiều v-model với tên tùy chỉnh như v-model:title.

### #76. Vai trò của component <component :is="..." /> đối với các component động là gì?
**Mức độ:** `Junior`

Component <component> với thuộc tính động :is cho phép chuyển đổi giữa nhiều component tại runtime dựa trên một giá trị reactive. Giá trị có thể là tên của một component đã đăng ký hoặc một tham chiếu component đã import. Điều này hữu ích để tạo các tab, wizard hoặc giao diện với các trạng thái hiển thị khác nhau. Theo mặc định, các component bị hủy/tạo lại sau mỗi thay đổi, nhưng <keep-alive> có thể giữ lại trạng thái của chúng.

### #77. Component <keep-alive> trong Vue được dùng để làm gì?
**Mức độ:** `Junior`

Component <keep-alive> giữ lại trạng thái của các component động hoặc có điều kiện thay vì hủy và tạo lại chúng sau mỗi thay đổi. Điều này cải thiện hiệu suất bằng cách tránh khởi tạo lại dữ liệu và lặp lại các lệnh gọi API. Các component bên trong <keep-alive> có quyền truy cập vào các hook đặc biệt onActivated và onDeactivated. Các thuộc tính include/exclude cho phép lọc những component nào nên được cache.

### #78. Phương pháp tốt nhất để giao tiếp giữa các component anh em (sibling) là gì?
**Mức độ:** `Junior`

Đối với các component anh em, phương pháp tốt nhất là sử dụng trạng thái chia sẻ thông qua Pinia hoặc provide/inject thay vì emit sự kiện lên component cha chung rồi truyền xuống qua props (prop drilling). Với các trường hợp đơn giản, hãy emit sự kiện lên component cha để cha cập nhật một prop được truyền cho cả hai con. Tránh dùng event bus toàn cục vốn phổ biến ở Vue 2 nhưng đã bị deprecated ở Vue 3.

### #79. provide/inject hoạt động như thế nào để chia sẻ dữ liệu giữa các component tổ tiên và component con cháu?
**Mức độ:** `Junior`

provide() trong một component tổ tiên làm cho dữ liệu khả dụng cho tất cả các component con cháu của nó, bất kể độ sâu của cây. inject() trong một component con cháu lấy dữ liệu này mà không cần đi qua các props trung gian. Để làm cho dữ liệu reactive, provide phải truyền ref() hoặc reactive(). Điều này hữu ích để chia sẻ theme, cấu hình hoặc context mà không cần prop drilling, nhưng hãy dùng một cách tiết kiệm vì nó tạo ra một phụ thuộc ngầm.

### #80. Khi nào nên dùng onBeforeUpdate và onUpdated trong lifecycle của một component?
**Mức độ:** `Junior`

onBeforeUpdate chạy ngay trước khi DOM được cập nhật sau một thay đổi dữ liệu reactive, cho phép truy cập DOM trước khi sửa đổi. onUpdated chạy sau khi DOM được cập nhật, hữu ích để thực hiện các thao tác cần DOM cuối cùng như đo kích thước hoặc khởi tạo lại các plugin. Các hook này chỉ chạy nếu component có thay đổi dữ liệu, khác với watch có thể cụ thể hơn.

### #81. Tại sao nên tránh thay đổi trực tiếp props trong một component con?
**Mức độ:** `Junior`

Việc thay đổi trực tiếp props vi phạm nguyên tắc luồng dữ liệu một chiều của Vue và làm cho mã trở nên khó dự đoán. Props thuộc về component cha, nơi kiểm soát trạng thái của chúng. Nếu component con thay đổi chúng, điều đó có thể gây ra sự không nhất quán giữa cha và con, khiến việc debug trở nên khó khăn. Vue hiển thị warning ở chế độ dev. Giải pháp là emit một event đến component cha hoặc tạo một bản sao reactive cục bộ của prop nếu cần.

### #82. Sự khác biệt giữa fallthrough attributes và defineOptions({ inheritAttrs: false }) là gì?
**Mức độ:** `Junior`

Theo mặc định, các thuộc tính không được khai báo là props (class, id, data-*, event listeners) sẽ tự động được truyền đến phần tử gốc của template (fallthrough attributes). defineOptions({ inheritAttrs: false }) vô hiệu hóa hành vi tự động này, cho phép kiểm soát thủ công nơi áp dụng các thuộc tính này bằng v-bind="$attrs". Điều này hữu ích cho các component wrapper có nhiều phần tử gốc hoặc khi muốn áp dụng các thuộc tính cho một phần tử cụ thể thay vì phần tử gốc.
