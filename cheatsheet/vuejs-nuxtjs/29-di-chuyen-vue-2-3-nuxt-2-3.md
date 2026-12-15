# 29. Di chuyển Vue 2→3 & Nuxt 2→3

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#568** (`Senior`) — Sự khác biệt kiến trúc chính giữa Options API của Vue 2 và Composition API của Vue 3 là gì?
- **#569** (`Senior`) — Nuxt 3 đã đưa ra thay đổi lớn nào về auto-imports so với Nuxt 2?
- **#570** (`Senior`) — Trong Vue 3, phương pháp nào thay thế cho các filters của Vue 2 đã bị loại bỏ?
- **#571** (`Senior`) — Build tool mặc định trong Nuxt 3, thay thế cho Webpack của Nuxt 2, là gì?
- **#572** (`Senior`) — Cú pháp v-model đã thay đổi như thế nào giữa Vue 2 và Vue 3 đối với các component tùy chỉnh?
- **#573** (`Senior`) — Lý do chính cho việc loại bỏ this.$set() và this.$delete() trong Vue 3 là gì?
- **#574** (`Senior`) — Trong Nuxt 3, cấu trúc thư mục nào thay thế thư mục static/ của Nuxt 2 cho các tệp tĩnh?
- **#575** (`Senior`) — Khi chuyển đổi một component Options API sang Composition API, làm thế nào để biến đổi thuộc tính data()?
- **#576** (`Senior`) — Làm thế nào để migrate một mixin Vue 2 sang composable Vue 3?
- **#577** (`Senior`) — Đâu là sự tương ứng chính xác của các lifecycle hook giữa Options API và Composition API?
- **#578** (`Senior`) — Làm thế nào để chuyển đổi một computed property từ Options API sang Composition API?
- **#579** (`Senior`) — Sự khác biệt khái niệm chính giữa Vuex và Pinia khi migrate một store là gì?
- **#580** (`Senior`) — Làm thế nào để di chuyển một module Vuex namespaced sang Pinia?
- **#581** (`Senior`) — Trong Nuxt 3, làm thế nào để thay thế asyncData của Nuxt 2 cho việc fetch dữ liệu ở cấp độ trang?
- **#582** (`Senior`) — Sự khác biệt chính giữa useFetch() và useAsyncData() trong Nuxt 3 là gì?
- **#583** (`Senior`) — Làm thế nào để xử lý việc loại bỏ nuxtServerInit trong Nuxt 3?
- **#584** (`Senior`) — Nên áp dụng chiến lược nào để di chuyển dần một dự án Vue 2 lớn sang Vue 3?
- **#585** (`Senior`) — Làm thế nào để xử lý các thư viện bên thứ ba không tương thích với Vue 3 trong quá trình di chuyển?
- **#586** (`Senior`) — Nên ưu tiên cách tiếp cận nào để kiểm thử một ứng dụng Vue 3 được di chuyển từ Vue 2?
- **#587** (`Senior`) — Làm thế nào để xử lý event bus trong quá trình di chuyển từ Vue 2 sang Vue 3?
- **#588** (`Senior`) — Cách tiếp cận tốt nhất để di chuyển các functional components từ Vue 2 sang Vue 3 là gì?
- **#589** (`Senior`) — Làm thế nào để xử lý sự thay đổi hành vi của watchers giữa Vue 2 và Vue 3?

---

## Câu hỏi & Câu trả lời nhanh

### #568. Sự khác biệt kiến trúc chính giữa Options API của Vue 2 và Composition API của Vue 3 là gì?
**Mức độ:** `Senior`

Composition API tổ chức mã theo mối quan tâm logic thay vì theo loại option, cho phép nhóm các đoạn mã liên quan lại với nhau. Cách tiếp cận này cải thiện khả năng đọc và bảo trì của các component phức tạp, khác với Options API vốn tách biệt data, methods và computed properties. Composition API cũng giúp tái sử dụng logic dễ dàng hơn thông qua composables, thay thế hiệu quả cho mixins vốn có thể gây ra xung đột tên.

### #569. Nuxt 3 đã đưa ra thay đổi lớn nào về auto-imports so với Nuxt 2?
**Mức độ:** `Senior`

Nuxt 3 bật auto-imports theo mặc định cho composables, component và các tiện ích của framework, loại bỏ nhu cầu import thủ công. Tính năng này cải thiện trải nghiệm của nhà phát triển và giảm mã boilerplate. Nuxt 2 yêu cầu import tường minh cho hầu hết các chức năng. Có thể tắt tính năng này trong cấu hình nếu cần vì lý do kiểm soát tường minh.

### #570. Trong Vue 3, phương pháp nào thay thế cho các filters của Vue 2 đã bị loại bỏ?
**Mức độ:** `Senior`

Filters đã bị loại bỏ trong Vue 3 vì chúng tạo ra cú pháp tùy chỉnh khó hiểu đối với các nhà phát triển mới và ảnh hưởng đến hiệu năng. Khuyến nghị chính thức là sử dụng computed properties hoặc methods cho việc biến đổi dữ liệu. Computed properties mang lại lợi thế caching tự động cho các phép tính tốn kém, trong khi methods phù hợp với các phép biến đổi đơn giản có tham số.

### #571. Build tool mặc định trong Nuxt 3, thay thế cho Webpack của Nuxt 2, là gì?
**Mức độ:** `Senior`

Nuxt 3 sử dụng Vite làm build tool mặc định, mang lại khởi động tức thì khi phát triển nhờ Hot Module Replacement gốc dựa trên ESM. Vite cải thiện đáng kể trải nghiệm của nhà phát triển với thời gian rebuild gần như tức thì. Webpack vẫn được hỗ trợ qua Nuxt Builder, nhưng Vite được khuyến nghị vì tốc độ của nó. Việc di chuyển này đôi khi yêu cầu điều chỉnh cấu hình của các plugin dành riêng cho Webpack.

### #572. Cú pháp v-model đã thay đổi như thế nào giữa Vue 2 và Vue 3 đối với các component tùy chỉnh?
**Mức độ:** `Senior`

Vue 3 đã chuẩn hóa v-model để sử dụng modelValue làm prop và update:modelValue làm sự kiện, thay thế cho prop value và sự kiện input của Vue 2. Cú pháp mới này cho phép sử dụng nhiều v-model trên cùng một component với các tên tùy chỉnh. Vue 3 cũng hỗ trợ các modifier tùy chỉnh trên v-model. Sự thống nhất này giúp đơn giản hóa việc tạo các component biểu mẫu có thể tái sử dụng.

### #573. Lý do chính cho việc loại bỏ this.$set() và this.$delete() trong Vue 3 là gì?
**Mức độ:** `Senior`

Vue 3 sử dụng Proxy gốc của JavaScript cho tính phản ứng thay vì Object.defineProperty của Vue 2, khiến các API $set và $delete trở nên lỗi thời. Proxy tự động phát hiện việc thêm và xóa thuộc tính, loại bỏ các hạn chế về tính phản ứng của Vue 2. Giờ đây chỉ cần gán trực tiếp thuộc tính hoặc dùng delete là chúng vẫn giữ được tính phản ứng. Cải tiến này giúp đơn giản hóa mã và thu hẹp bề mặt API.

### #574. Trong Nuxt 3, cấu trúc thư mục nào thay thế thư mục static/ của Nuxt 2 cho các tệp tĩnh?
**Mức độ:** `Senior`

Nuxt 3 sử dụng thư mục public/ để phục vụ các tệp tĩnh ở gốc URL, thay thế thư mục static/ của Nuxt 2. Các tệp trong public/ được sao chép nguyên trạng khi build và có thể truy cập trực tiếp qua đường dẫn của chúng. Quy ước này phù hợp với chuẩn của các framework hiện đại khác như Vite và Next.js. Thư mục assets/ vẫn được dùng cho các tài nguyên cần được build tool xử lý.

### #575. Khi chuyển đổi một component Options API sang Composition API, làm thế nào để biến đổi thuộc tính data()?
**Mức độ:** `Senior`

Thuộc tính data() của Options API được chuyển thành các biến phản ứng trong hàm setup() bằng cách dùng ref() cho các giá trị nguyên thủy và reactive() cho các đối tượng. Các biến này phải được setup() trả về để có thể truy cập trong template. ref() tạo một tham chiếu với thuộc tính .value để truy cập trong script, trong khi reactive() làm cho toàn bộ đối tượng trở nên phản ứng. Ưu tiên ref() để nhất quán, trừ trường hợp các đối tượng phức tạp khi reactive() giúp tránh việc destructuring.

### #576. Làm thế nào để migrate một mixin Vue 2 sang composable Vue 3?
**Mức độ:** `Senior`

Một mixin được chuyển thành composable bằng cách tạo một hàm đóng gói logic có thể tái sử dụng và trả về các thuộc tính cùng phương thức cần thiết. Composable sử dụng ref(), reactive() và các lifecycle hook (onMounted, v.v.) thay vì data, methods và mounted. Chúng cung cấp khả năng truy vết nguồn gốc code tốt hơn và tránh xung đột tên của mixin. Tiền tố use theo quy ước (useCounter, useAuth) giúp nhận diện rõ ràng các composable.

### #577. Đâu là sự tương ứng chính xác của các lifecycle hook giữa Options API và Composition API?
**Mức độ:** `Senior`

Các lifecycle hook của Options API chuyển thành các hàm on- trong Composition API: beforeMount trở thành onBeforeMount, mounted trở thành onMounted, beforeUpdate trở thành onBeforeUpdate, updated trở thành onUpdated, beforeUnmount trở thành onBeforeUnmount, và unmounted trở thành onUnmounted. Các hook beforeCreate và created biến mất vì logic của chúng được thực thi trực tiếp trong setup(). Các hàm này được import từ vue và được gọi trong setup().

### #578. Làm thế nào để chuyển đổi một computed property từ Options API sang Composition API?
**Mức độ:** `Senior`

Computed property được chuyển đổi bằng cách dùng hàm computed() được import từ vue trong setup(). Hàm computed() nhận một callback trả về giá trị được tính toán và trả về một ref chỉ đọc. Đối với computed có getter và setter, truyền vào một đối tượng với các thuộc tính get và set. Computed được tự động cache và chỉ tính toán lại khi các phụ thuộc của nó thay đổi, giống như trong Options API.

### #579. Sự khác biệt khái niệm chính giữa Vuex và Pinia khi migrate một store là gì?
**Mức độ:** `Senior`

Pinia loại bỏ các mutation của Vuex, cho phép sửa đổi state trực tiếp trong các action một cách đồng bộ hoặc bất đồng bộ. Sự đơn giản hóa này giảm boilerplate vì không còn cần định nghĩa các mutation riêng cho từng lần thay đổi state. Pinia cũng cung cấp hỗ trợ TypeScript tốt hơn với suy luận kiểu tự động, loại bỏ namespace để dùng nhiều store, và hoạt động tự nhiên với Composition API.

### #580. Làm thế nào để di chuyển một module Vuex namespaced sang Pinia?
**Mức độ:** `Senior`

Một module Vuex namespaced được chuyển thành một store Pinia độc lập được tạo bằng defineStore(). Mỗi store Pinia có một ID duy nhất, state dưới dạng hàm hoặc đối tượng, getters như các computed property, và actions không có mutations. Các store Pinia có thể được import và sử dụng trong các store khác để kết hợp logic. Việc truy cập dữ liệu được thực hiện trực tiếp trên instance của store mà không cần namespace lồng nhau, giúp đơn giản hóa mã.

### #581. Trong Nuxt 3, làm thế nào để thay thế asyncData của Nuxt 2 cho việc fetch dữ liệu ở cấp độ trang?
**Mức độ:** `Senior`

Nuxt 3 thay thế asyncData bằng useFetch() hoặc useAsyncData() hoạt động trong setup() và hỗ trợ Composition API. useFetch() kết hợp useAsyncData và $fetch để có cú pháp đơn giản hơn. Các composable này trả về data, pending, error và refresh, đồng thời tự động xử lý SSR và hydration. Khác với asyncData, chúng có tính phản ứng và có thể được gọi theo điều kiện hoặc nhiều lần trong một component.

### #582. Sự khác biệt chính giữa useFetch() và useAsyncData() trong Nuxt 3 là gì?
**Mức độ:** `Senior`

useFetch() là một wrapper của useAsyncData() tự động tích hợp $fetch cho các yêu cầu HTTP, giúp đơn giản hóa cú pháp. useAsyncData() tổng quát hơn và cho phép thực thi bất kỳ hàm bất đồng bộ nào, không chỉ các yêu cầu HTTP. Hãy dùng useFetch() cho các lệnh gọi API thông thường và useAsyncData() cho các thao tác bất đồng bộ phức tạp cần nhiều quyền kiểm soát hơn hoặc kết hợp nhiều nguồn dữ liệu.

### #583. Làm thế nào để xử lý việc loại bỏ nuxtServerInit trong Nuxt 3?
**Mức độ:** `Senior`

nuxtServerInit đã bị loại bỏ trong Nuxt 3 vì nó gắn liền với Vuex. Giải pháp được khuyến nghị là sử dụng một plugin Nuxt với ngữ cảnh server-side để khởi tạo dữ liệu toàn cục, hoặc dùng useFetch trong một layout hoặc middleware. Đối với Pinia, hãy tạo một action khởi tạo được gọi trong một plugin bằng nuxtApp.hook. Cách tiếp cận này mang lại sự linh hoạt hơn và tích hợp tốt hơn với Composition API cùng các composable.

### #584. Nên áp dụng chiến lược nào để di chuyển dần một dự án Vue 2 lớn sang Vue 3?
**Mức độ:** `Senior`

Migration build với @vue/compat cho phép chạy Vue 3 ở chế độ tương thích Vue 2, cung cấp cảnh báo cho mỗi feature đã lỗi thời được sử dụng. Cách tiếp cận này cho phép di chuyển dần từng component bằng cách tắt cảnh báo từ từ. Cấu hình các compatibility flag ở mức toàn cục rồi theo từng component để có quá trình di chuyển được kiểm soát. Ưu tiên cập nhật các phụ thuộc quan trọng trước khi bắt đầu di chuyển mã ứng dụng.

### #585. Làm thế nào để xử lý các thư viện bên thứ ba không tương thích với Vue 3 trong quá trình di chuyển?
**Mức độ:** `Senior`

Kiểm tra xem có phiên bản tương thích Vue 3 cho từng phụ thuộc hay không, tham khảo các giải pháp thay thế từ cộng đồng nếu cần. Với các thư viện quan trọng không có giải pháp thay thế, hãy cân nhắc tạo một wrapper tương thích hoặc đóng góp vào việc di chuyển upstream. Dùng @vue/compat đôi khi cho phép chạy tạm thời một số thư viện Vue 2. Phương án cuối cùng là viết lại tính năng đó nội bộ hoặc chọn một giải pháp thay thế hiện đại tương thích với Vue 3.

### #586. Nên ưu tiên cách tiếp cận nào để kiểm thử một ứng dụng Vue 3 được di chuyển từ Vue 2?
**Mức độ:** `Senior`

Sử dụng Vue Test Utils v2 tương thích với Vue 3, cung cấp API tương tự v1 nhưng được điều chỉnh cho các tính năng mới. Ưu tiên các bài kiểm thử đầu-cuối với Playwright hoặc Cypress để xác nhận các chức năng quan trọng hoạt động sau khi di chuyển. Cập nhật dần các unit test khi di chuyển từng component. Kiểm thử E2E mang lại độ bao phủ rộng hơn với ít thay đổi cần thiết hơn trong quá trình di chuyển.

### #587. Làm thế nào để xử lý event bus trong quá trình di chuyển từ Vue 2 sang Vue 3?
**Mức độ:** `Senior`

Vue 3 đã loại bỏ các phương thức $on, $off và $once, khiến event bus của Vue 2 trở nên lỗi thời. Các giải pháp được khuyến nghị là dùng mitt hoặc tiny-emitter làm thư viện event emitter bên ngoài, hoặc chuyển sang quản lý state tập trung với Pinia. Đối với giao tiếp cha-con, hãy ưu tiên props và emit. Các composable cũng có thể đóng gói logic sự kiện được chia sẻ giữa các component.

### #588. Cách tiếp cận tốt nhất để di chuyển các functional components từ Vue 2 sang Vue 3 là gì?
**Mức độ:** `Senior`

Vue 3 đã đơn giản hóa functional components bằng cách loại bỏ tùy chọn functional: true và cho phép định nghĩa chúng đơn giản như các hàm JavaScript tiêu chuẩn. Functional components của Vue 3 nhận props và context (chứa attrs, slots, emit) làm tham số. Việc cải thiện hiệu suất của stateful components trong Vue 3 khiến functional components ít cần thiết hơn, ngoại trừ các trường hợp tối ưu hóa cực độ. Hãy cân nhắc chuyển đổi một số functional components thành stateful components nếu độ phức tạp cho phép.

### #589. Làm thế nào để xử lý sự thay đổi hành vi của watchers giữa Vue 2 và Vue 3?
**Mức độ:** `Senior`

Trong Vue 3, không giống Vue 2, watchers không còn được kích hoạt mặc định ở lần mount đầu tiên. Để có hành vi của Vue 2, hãy dùng tùy chọn immediate: true. Watchers trên các đối tượng reactive cần tùy chọn deep: true để theo dõi các thuộc tính lồng nhau. Trong Composition API, watch() và watchEffect() cung cấp nhiều quyền kiểm soát hơn với các tùy chọn như flush để đồng bộ hóa việc thực thi. Hãy kiểm tra tất cả watchers trong quá trình di chuyển để tránh hồi quy.
