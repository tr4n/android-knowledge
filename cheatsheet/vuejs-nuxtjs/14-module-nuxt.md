# 14. Module Nuxt

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#264** (`Mid-level`) — Module Nuxt là gì?
- **#265** (`Mid-level`) — Làm thế nào để cài đặt và cấu hình một module Nuxt trong ứng dụng?
- **#266** (`Mid-level`) — Mục đích chính của module @nuxt/content là gì?
- **#267** (`Mid-level`) — Làm thế nào để lấy một tài liệu cụ thể với @nuxt/content?
- **#268** (`Mid-level`) — Lợi thế chính của module @nuxt/image là gì?
- **#269** (`Mid-level`) — Sự khác biệt giữa <NuxtImg> và <NuxtPicture> là gì?
- **#270** (`Mid-level`) — Module @nuxt/ui cung cấp những gì?
- **#271** (`Mid-level`) — Lợi ích của việc dùng @pinia/nuxt thay vì Pinia standalone là gì?
- **#272** (`Mid-level`) — Cấu trúc tối thiểu để tạo một module Nuxt tùy chỉnh là gì?
- **#273** (`Mid-level`) — Một module Nuxt có thể làm gì để mở rộng ứng dụng?
- **#274** (`Mid-level`) — Các hook Nuxt được dùng để làm gì trong một module tùy chỉnh?
- **#275** (`Mid-level`) — Sự khác biệt giữa một module Nuxt và một plugin Nuxt là gì?
- **#276** (`Mid-level`) — Làm thế nào để truyền các tùy chọn cấu hình cho một module Nuxt?
- **#277** (`Mid-level`) — Module @nuxtjs/tailwindcss làm gì?
- **#278** (`Mid-level`) — Làm thế nào một module Nuxt có thể làm cho composables khả dụng trong ứng dụng?
- **#279** (`Mid-level`) — Làm thế nào một module có thể thêm các route server vào ứng dụng Nuxt?
- **#280** (`Mid-level`) — Làm thế nào để cung cấp hỗ trợ TypeScript trong một module Nuxt tùy chỉnh?
- **#281** (`Mid-level`) — Một best practice quan trọng khi tạo module Nuxt là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #264. Module Nuxt là gì?
**Mức độ:** `Mid-level`

Module Nuxt là một hàm chạy trong quá trình khởi động ứng dụng và có thể mở rộng hoặc sửa đổi hành vi mặc định của Nuxt. Các module có thể thêm plugin, cấu hình build, đăng ký hook hoặc tích hợp thư viện bên thứ ba. Chúng cho phép mở rộng Nuxt theo cách có thể tái sử dụng và chia sẻ, như @nuxt/content hoặc @nuxt/image.

### #265. Làm thế nào để cài đặt và cấu hình một module Nuxt trong ứng dụng?
**Mức độ:** `Mid-level`

Để cài đặt một module Nuxt, trước tiên cài đặt nó qua npm/yarn/pnpm, sau đó thêm vào mảng modules trong nuxt.config.ts. Ví dụ: npm install @nuxt/content rồi thêm '@nuxt/content' vào modules: []. Một số module cũng chấp nhận các tùy chọn cấu hình trong cùng tệp nuxt.config.ts.

### #266. Mục đích chính của module @nuxt/content là gì?
**Mức độ:** `Mid-level`

@nuxt/content cho phép tạo các ứng dụng content-driven bằng cách chuyển đổi các tệp Markdown, YAML, CSV và JSON thành một cơ sở dữ liệu có thể truy vấn. Nó cung cấp một hệ thống quản lý nội dung (CMS) dựa trên tệp với hỗ trợ Markdown mở rộng, syntax highlighting, tìm kiếm full-text và tự động tạo mục lục. Lý tưởng cho blog, tài liệu và trang tĩnh.

### #267. Làm thế nào để lấy một tài liệu cụ thể với @nuxt/content?
**Mức độ:** `Mid-level`

Sử dụng queryContent() với đường dẫn tệp để lấy một tài liệu. Ví dụ: const article = await queryContent('/blog/article-1').findOne(). Module cũng cung cấp where(), sort(), limit() để lọc và sắp xếp. Các tài liệu được tự động parse từ thư mục content/ với quyền truy cập vào frontmatter, body và metadata.

### #268. Lợi thế chính của module @nuxt/image là gì?
**Mức độ:** `Mid-level`

@nuxt/image tự động tối ưu hóa hình ảnh bằng cách tạo các kích thước khác nhau (responsive), định dạng hiện đại (WebP, AVIF) và áp dụng lazy loading theo mặc định. Thành phần <NuxtImg> thay thế <img> bằng cách cung cấp khả năng thay đổi kích thước, nén và tối ưu hóa Cumulative Layout Shift (CLS). Nó hỗ trợ nhiều nhà cung cấp (Vercel, Cloudinary, imgix) và cải thiện đáng kể Core Web Vitals.

### #269. Sự khác biệt giữa <NuxtImg> và <NuxtPicture> là gì?
**Mức độ:** `Mid-level`

<NuxtImg> tạo ra một thẻ <img> được tối ưu với srcset cho hình ảnh responsive, trong khi <NuxtPicture> tạo ra một thẻ <picture> với nhiều phần tử <source> để cung cấp các định dạng hình ảnh khác nhau (WebP, AVIF, JPEG) và kích thước dựa trên hỗ trợ của trình duyệt. <NuxtPicture> cung cấp khả năng kiểm soát định dạng nhiều hơn nhưng tạo ra nhiều markup HTML hơn. Hãy dùng <NuxtPicture> để tối đa hóa khả năng tương thích và hiệu suất.

### #270. Module @nuxt/ui cung cấp những gì?
**Mức độ:** `Mid-level`

@nuxt/ui là một thư viện thành phần UI sẵn sàng sử dụng dựa trên TailwindCSS và Headless UI. Nó cung cấp hơn 30 thành phần được định kiểu đầy đủ (Button, Modal, Form, Table, v.v.) với chủ đề tối tích hợp, khả năng truy cập ARIA và tùy chỉnh thông qua TailwindCSS. Các thành phần được tối ưu cho SSR và bao gồm các biểu tượng qua @iconify. Một giải pháp thay thế hiện đại cho các thư viện như Vuetify hoặc Element Plus.

### #271. Lợi ích của việc dùng @pinia/nuxt thay vì Pinia standalone là gì?
**Mức độ:** `Mid-level`

@pinia/nuxt cung cấp tự động import store, hỗ trợ SSR tự động với hydration của state và tích hợp với Nuxt devtools. Nhờ auto-import, các store tự động khả dụng mà không cần import rõ ràng. Module này cũng xử lý việc đồng bộ state giữa máy chủ và máy khách trong quá trình SSR. Điều này đơn giản hóa cấu hình và cải thiện trải nghiệm của nhà phát triển.

### #272. Cấu trúc tối thiểu để tạo một module Nuxt tùy chỉnh là gì?
**Mức độ:** `Mid-level`

Một module Nuxt tùy chỉnh là một hàm async nhận các tùy chọn và đối tượng Nuxt. Cấu trúc tối thiểu: export default defineNuxtModule({ setup(options, nuxt) { // logic here } }). Module có thể dùng addPlugin(), addComponent(), addServerHandler() hoặc nuxt.hook() để mở rộng Nuxt. Các module có thể là cục bộ (trong thư mục modules/) hoặc được xuất bản trên npm.

### #273. Một module Nuxt có thể làm gì để mở rộng ứng dụng?
**Mức độ:** `Mid-level`

Một module Nuxt có thể thêm plugins thông qua addPlugin(), đăng ký các component được tự động import bằng addComponent(), tạo route server với addServerHandler(), sửa đổi cấu hình Vite/Webpack, đăng ký các hook lifecycle, thêm template, tiêm biến runtime và mở rộng nuxt.config. Các module có toàn quyền kiểm soát môi trường build và runtime.

### #274. Các hook Nuxt được dùng để làm gì trong một module tùy chỉnh?
**Mức độ:** `Mid-level`

Các hook cho phép thực thi mã tại những thời điểm cụ thể trong lifecycle của Nuxt (build, generate, render). Ví dụ: nuxt.hook('pages:extend', pages => {}) để sửa đổi các route, hoặc nuxt.hook('build:before', () => {}) cho các hành động trước khi build. Các hook cho phép đồng bộ module với lifecycle của Nuxt và tương tác với các module hoặc plugins khác.

### #275. Sự khác biệt giữa một module Nuxt và một plugin Nuxt là gì?
**Mức độ:** `Mid-level`

Một module chạy trong giai đoạn build/setup và có thể sửa đổi cấu hình Nuxt, thêm tệp và đăng ký hooks. Một plugin chạy tại runtime ở phía client và/hoặc server để mở rộng instance Vue hoặc tiêm các tính năng toàn cục. Các module dùng để mở rộng chính Nuxt, plugins dùng để mở rộng ứng dụng Vue. Một module có thể tạo và đăng ký plugins.

### #276. Làm thế nào để truyền các tùy chọn cấu hình cho một module Nuxt?
**Mức độ:** `Mid-level`

Truyền các tùy chọn trực tiếp trong nuxt.config.ts bằng cách sử dụng một tuple [module, options] hoặc một khóa config riêng. Ví dụ: modules: [['@nuxt/content', { documentDriven: true }]] hoặc content: { documentDriven: true }. Module nhận các tùy chọn này trong hàm setup của nó. Các tùy chọn có thể được định kiểu với ModuleOptions để tự động hoàn thành trong TypeScript.

### #277. Module @nuxtjs/tailwindcss làm gì?
**Mức độ:** `Mid-level`

@nuxtjs/tailwindcss tự động tích hợp TailwindCSS vào Nuxt mà không cần cấu hình. Nó tạo file tailwind.config.js, thêm các directive @tailwind, cấu hình JIT mode và bật tính năng tự động loại bỏ CSS không sử dụng trong môi trường production. Module cũng tự động phát hiện các file cấu hình và hỗ trợ chế độ viewer để trực quan hóa cấu hình Tailwind. Đơn giản hóa đáng kể việc tích hợp TailwindCSS.

### #278. Làm thế nào một module Nuxt có thể làm cho composables khả dụng trong ứng dụng?
**Mức độ:** `Mid-level`

Sử dụng addImports() hoặc addImportsDir() để đăng ký auto-imports. Ví dụ: addImports({ name: 'useMyFeature', from: resolver.resolve('./runtime/composables/useMyFeature') }) hoặc addImportsDir(resolver.resolve('./runtime/composables')). Khi đó các composables sẽ tự động khả dụng trên toàn bộ ứng dụng mà không cần import rõ ràng, giống như các composables Nuxt gốc.

### #279. Làm thế nào một module có thể thêm các route server vào ứng dụng Nuxt?
**Mức độ:** `Mid-level`

Sử dụng addServerHandler() để đăng ký các route API. Ví dụ: addServerHandler({ route: '/api/custom', handler: resolver.resolve('./runtime/server/api/custom') }). Handler có thể là một H3 event handler phản hồi các yêu cầu HTTP. Phương pháp này cho phép các module cung cấp các endpoint API tái sử dụng được mà không cần người dùng tạo file thủ công trong server/api/.

### #280. Làm thế nào để cung cấp hỗ trợ TypeScript trong một module Nuxt tùy chỉnh?
**Mức độ:** `Mid-level`

Tạo một file kiểu (ví dụ runtime/types.d.ts) và sử dụng addTypeTemplate() hoặc khai báo kiểu thông qua module augmentation. Đối với các tùy chọn module, định nghĩa một interface ModuleOptions được export. Sử dụng addTemplate() để tạo các file .d.ts trong .nuxt/types/. Các module cũng có thể mở rộng các kiểu Nuxt toàn cục như RuntimeConfig hoặc NuxtApp thông qua declaration merging.

### #281. Một best practice quan trọng khi tạo module Nuxt là gì?
**Mức độ:** `Mid-level`

Luôn sử dụng resolver được cung cấp bởi @nuxt/kit để giải quyết các đường dẫn file theo cách di động. Ví dụ: const resolver = createResolver(import.meta.url) rồi resolver.resolve('./runtime/plugin.ts'). Điều này đảm bảo các đường dẫn hoạt động chính xác bất kể cấu trúc dự án hay môi trường (monorepo, pnpm, v.v.). Tránh các đường dẫn tương đối hardcoded có thể bị hỏng tùy theo cài đặt.
