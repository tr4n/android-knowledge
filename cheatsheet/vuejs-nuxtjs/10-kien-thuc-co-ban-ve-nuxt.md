# 10. Kiến thức cơ bản về Nuxt

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#180** (`Mid-level`) — Cấu trúc tối thiểu cần thiết cho một ứng dụng Nuxt 3 là gì?
- **#181** (`Mid-level`) — Định tuyến tự động hoạt động như thế nào trong thư mục pages/?
- **#182** (`Mid-level`) — Vai trò của component <NuxtPage /> trong app.vue là gì?
- **#183** (`Mid-level`) — Làm thế nào để áp dụng một layout cụ thể cho một trang trong Nuxt 3?
- **#184** (`Mid-level`) — Sự khác biệt giữa việc sử dụng <NuxtLayout> trong app.vue và không sử dụng nó là gì?
- **#185** (`Mid-level`) — Làm thế nào để tạo một route động với tham số trong Nuxt 3?
- **#186** (`Mid-level`) — Mục đích của thư mục server/ trong một ứng dụng Nuxt là gì?
- **#187** (`Mid-level`) — Làm thế nào để tạo một endpoint API trong Nuxt 3?
- **#188** (`Mid-level`) — Vai trò của tệp nuxt.config.ts là gì?
- **#189** (`Mid-level`) — Auto-imports hoạt động như thế nào trong Nuxt 3?
- **#190** (`Mid-level`) — Tên của một component được tự động import trong thư mục components/ được xác định như thế nào?
- **#191** (`Mid-level`) — Điều gì xảy ra nếu một layout không chứa component <slot />?
- **#192** (`Mid-level`) — Sự khác biệt giữa named middleware và global middleware trong Nuxt là gì?
- **#193** (`Mid-level`) — Sự khác biệt giữa thư mục public/ và thư mục assets/ trong Nuxt là gì?
- **#194** (`Mid-level`) — Làm thế nào để đăng ký một plugin trong Nuxt 3?
- **#195** (`Mid-level`) — Làm thế nào để tạo và sử dụng một composable tùy chỉnh trong Nuxt 3?
- **#196** (`Mid-level`) — Sự khác biệt giữa thư mục composables/ và thư mục utils/ là gì?
- **#197** (`Mid-level`) — Điều gì xảy ra nếu app.vue tồn tại nhưng không có thư mục pages/?
- **#198** (`Mid-level`) — Làm thế nào để tạo các route lồng nhau (nested routes) trong Nuxt 3?
- **#199** (`Mid-level`) — Sự khác biệt giữa runtimeConfig.public và runtimeConfig.app trong nuxt.config.ts là gì?
- **#200** (`Mid-level`) — Route rules trong nuxt.config.ts được dùng để làm gì?
- **#201** (`Mid-level`) — Làm thế nào để tạo một trang catch-all (404) tùy chỉnh trong Nuxt 3?

---

## Câu hỏi & Câu trả lời nhanh

### #180. Cấu trúc tối thiểu cần thiết cho một ứng dụng Nuxt 3 là gì?
**Mức độ:** `Mid-level`

Một ứng dụng Nuxt 3 chỉ cần một file app.vue hoặc một thư mục pages/ ở thư mục gốc của dự án. Nếu app.vue tồn tại mà không có thư mục pages/, Nuxt tạo một ứng dụng không có Vue Router. Nếu pages/ tồn tại, Nuxt tự động kích hoạt file-based routing và cần <NuxtPage /> trong app.vue để hiển thị các route.

### #181. Định tuyến tự động hoạt động như thế nào trong thư mục pages/?
**Mức độ:** `Mid-level`

Thư mục pages/ của Nuxt sử dụng file-based routing: mỗi file .vue tự động tạo một route tương ứng. Ví dụ, pages/index.vue trở thành route '/', pages/about.vue trở thành '/about', và pages/blog/[id].vue tạo một route động '/blog/:id'. Cách tiếp cận này loại bỏ việc cấu hình router thủ công.

### #182. Vai trò của component <NuxtPage /> trong app.vue là gì?
**Mức độ:** `Mid-level`

Component <NuxtPage /> là một outlet hiển thị nội dung trang đang hoạt động dựa trên route hiện tại. Nó bắt buộc trong app.vue khi thư mục pages/ tồn tại. Nếu không có <NuxtPage />, các route sẽ không được hiển thị. Nó tương đương với <router-view /> trong Vue Router tiêu chuẩn nhưng được điều chỉnh cho Nuxt.

### #183. Làm thế nào để áp dụng một layout cụ thể cho một trang trong Nuxt 3?
**Mức độ:** `Mid-level`

Để áp dụng một layout cụ thể cho một trang, hãy dùng definePageMeta với thuộc tính layout trong <script setup> của trang. Ví dụ: definePageMeta({ layout: 'custom' }) sẽ áp dụng layout layouts/custom.vue. Nếu không chỉ định layout nào, Nuxt sử dụng layouts/default.vue theo mặc định. Layout phải chứa một <slot /> để hiển thị nội dung trang.

### #184. Sự khác biệt giữa việc sử dụng <NuxtLayout> trong app.vue và không sử dụng nó là gì?
**Mức độ:** `Mid-level`

Sử dụng <NuxtLayout> trong app.vue kích hoạt hệ thống layout cho tất cả các trang. Với <NuxtLayout>, các trang có thể chỉ định layout của chúng thông qua definePageMeta và hưởng lợi từ một wrapper chung (header, footer). Không có <NuxtLayout>, các trang hiển thị trực tiếp mà không có layout, điều này hữu ích cho các ứng dụng đơn giản không có cấu trúc chung giữa các trang.

### #185. Làm thế nào để tạo một route động với tham số trong Nuxt 3?
**Mức độ:** `Mid-level`

Để tạo một route động, hãy sử dụng ký hiệu dấu ngoặc vuông trong tên tệp. Ví dụ, pages/blog/[id].vue tạo route '/blog/:id'. Tham số có thể truy cập qua useRoute().params.id trong Composition API hoặc $route.params.id trong template. Đối với tham số tùy chọn, sử dụng [[param]].vue, và đối với catch-all routes, sử dụng [...slug].vue.

### #186. Mục đích của thư mục server/ trong một ứng dụng Nuxt là gì?
**Mức độ:** `Mid-level`

Thư mục server/ chứa mã backend của ứng dụng Nuxt, được thực thi ở phía server. Nó bao gồm server/api/ cho các endpoint API, server/routes/ cho các route server tùy chỉnh, server/middleware/ cho middleware server và server/plugins/ cho plugin server. Các tệp này sử dụng Nitro và H3 để xử lý các yêu cầu HTTP.

### #187. Làm thế nào để tạo một endpoint API trong Nuxt 3?
**Mức độ:** `Mid-level`

Để tạo một endpoint API, hãy thêm một tệp vào server/api/. Ví dụ, server/api/users.ts tạo endpoint '/api/users'. Tệp phải export một event handler bằng defineEventHandler. Các tệp trong server/api/ cũng tuân theo file-based routing: server/api/users/[id].get.ts tạo GET '/api/users/:id'.

### #188. Vai trò của tệp nuxt.config.ts là gì?
**Mức độ:** `Mid-level`

Tệp nuxt.config.ts là tệp cấu hình chính của Nuxt. Nó cho phép cấu hình modules, các biến runtime config, các tùy chọn build, meta tags mặc định, quy tắc routing, plugins và nhiều cài đặt ứng dụng khác. Bất kỳ thay đổi nào đối với tệp này đều yêu cầu khởi động lại server phát triển.

### #189. Auto-imports hoạt động như thế nào trong Nuxt 3?
**Mức độ:** `Mid-level`

Nuxt 3 tự động import các components (components/), composables (composables/), tiện ích (utils/) và các API Vue/Nuxt mà không cần import rõ ràng. Ví dụ, sử dụng useRouter() trực tiếp mà không cần import { useRouter } from 'vue-router'. Auto-imports cải thiện DX nhưng có thể bị tắt trong nuxt.config.ts với imports: { autoImport: false }.

### #190. Tên của một component được tự động import trong thư mục components/ được xác định như thế nào?
**Mức độ:** `Mid-level`

Tên component dựa trên đường dẫn của nó trong thư mục components/. Ví dụ, components/base/Button.vue trở thành <BaseButton />. Các thư mục con tự động được thêm làm tiền tố cho tên component. Để sử dụng một tên rõ ràng khác, hãy thêm một export với defineComponent và thuộc tính name trong component.

### #191. Điều gì xảy ra nếu một layout không chứa component <slot />?
**Mức độ:** `Mid-level`

Nếu một layout không chứa <slot />, nội dung trang sẽ không được hiển thị. <slot /> là điểm chèn nơi Nuxt đưa nội dung của trang đang hoạt động vào. Nếu không có <slot />, chỉ nội dung của chính layout được render, khiến trang trống hoặc chỉ hiển thị các phần tử của layout (header, footer).

### #192. Sự khác biệt giữa named middleware và global middleware trong Nuxt là gì?
**Mức độ:** `Mid-level`

Một named middleware (ví dụ: middleware/auth.ts) phải được áp dụng thủ công cho các trang thông qua definePageMeta({ middleware: 'auth' }). Một global middleware (ví dụ: middleware/analytics.global.ts với hậu tố .global) tự động chạy trên tất cả các route mà không cần cấu hình. Global middleware hữu ích cho logic chung (analytics, auth check), còn named dùng cho logic cụ thể.

### #193. Sự khác biệt giữa thư mục public/ và thư mục assets/ trong Nuxt là gì?
**Mức độ:** `Mid-level`

Thư mục public/ chứa các tệp tĩnh được phục vụ nguyên trạng mà không qua biến đổi (favicon, robots.txt). Chúng có thể được truy cập trực tiếp qua '/file.ext'. Thư mục assets/ chứa các tài nguyên được bundler xử lý (hình ảnh, CSS, fonts) đi qua Vite, cho phép tối ưu hóa, versioning và import trong các components.

### #194. Làm thế nào để đăng ký một plugin trong Nuxt 3?
**Mức độ:** `Mid-level`

Để đăng ký một plugin, tạo một file trong thư mục plugins/ (ví dụ: plugins/myPlugin.ts). Nuxt tự động tải tất cả các file trong thư mục này. Plugin phải export một hàm với export default defineNuxtPlugin. Để kiểm soát thứ tự tải, đặt tiền tố số cho các file (01.myPlugin.ts). Đối với plugin chỉ chạy ở client hoặc chỉ chạy ở server, dùng .client.ts hoặc .server.ts.

### #195. Làm thế nào để tạo và sử dụng một composable tùy chỉnh trong Nuxt 3?
**Mức độ:** `Mid-level`

Để tạo một composable, thêm một file trong composables/ với một hàm có tiền tố 'use' (ví dụ: composables/useCounter.ts với export const useCounter = () => {...}). Nhờ auto-imports, composable có thể được dùng trực tiếp trong các component mà không cần import. Composable cho phép chia sẻ logic reactive giữa các component.

### #196. Sự khác biệt giữa thư mục composables/ và thư mục utils/ là gì?
**Mức độ:** `Mid-level`

Thư mục composables/ chứa logic reactive sử dụng các API của Vue (ref, computed, watch). Thư mục utils/ chứa các hàm tiện ích thuần (helper) không phụ thuộc vào Vue, thường dùng để xử lý dữ liệu hoặc định dạng. Cả hai đều được auto-import, nhưng composables/ dành cho logic gắn với vòng đời của Vue, còn utils/ dành cho các hàm tổng quát.

### #197. Điều gì xảy ra nếu app.vue tồn tại nhưng không có thư mục pages/?
**Mức độ:** `Mid-level`

Nếu app.vue tồn tại mà không có thư mục pages/, Nuxt tạo một ứng dụng không có Vue Router. Điều này hữu ích cho các ứng dụng single-page đơn giản (landing page, SPA đơn giản). Nội dung của app.vue hiển thị trực tiếp mà không có routing. Điều này giảm kích thước bundle do không bao gồm vue-router. Để thêm routing sau này, tạo một thư mục pages/ và thêm <NuxtPage /> vào app.vue.

### #198. Làm thế nào để tạo các route lồng nhau (nested routes) trong Nuxt 3?
**Mức độ:** `Mid-level`

Để tạo các route lồng nhau, hãy tạo một thư mục có cùng tên với một trang. Ví dụ, pages/parent.vue và pages/parent/child.vue tạo ra '/parent' và '/parent/child'. Trang cha phải chứa <NuxtPage /> để hiển thị các route con. Hoặc, sử dụng file pages/parent/index.vue cho route cha.

### #199. Sự khác biệt giữa runtimeConfig.public và runtimeConfig.app trong nuxt.config.ts là gì?
**Mức độ:** `Mid-level`

runtimeConfig.public chứa các biến có thể truy cập ở cả phía client và phía server (ví dụ: URL API công khai). runtimeConfig (không có .public) chứa các biến chỉ truy cập được ở phía server (ví dụ: khóa bí mật API). Trong môi trường production, các biến public được phơi ra cho client, các biến private vẫn ở phía server. Truy cập qua useRuntimeConfig().

### #200. Route rules trong nuxt.config.ts được dùng để làm gì?
**Mức độ:** `Mid-level`

Route rules cho phép định nghĩa các hành vi render cụ thể theo từng route trong nuxt.config.ts. Ví dụ, buộc SSR, SSG hoặc SPA cho một số route, cấu hình cache, headers hoặc chuyển hướng. Ví dụ: routeRules: { '/admin/**': { ssr: false }, '/blog/**': { prerender: true } }. Điều này hữu ích để tối ưu hiệu suất dựa trên loại nội dung.

### #201. Làm thế nào để tạo một trang catch-all (404) tùy chỉnh trong Nuxt 3?
**Mức độ:** `Mid-level`

Để tạo một trang 404 tùy chỉnh, hãy tạo file pages/[...slug].vue hoặc pages/[...catchall].vue. Tên trong dấu ngoặc vuông với ba dấu chấm sẽ bắt tất cả các route không được định nghĩa. Trang này sẽ hiển thị nội dung tùy chỉnh cho tất cả các URL không tìm thấy. Hoặc, sử dụng error.vue ở thư mục gốc để xử lý tất cả lỗi của ứng dụng.
