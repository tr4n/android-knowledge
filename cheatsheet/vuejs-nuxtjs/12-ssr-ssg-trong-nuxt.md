# 12. SSR & SSG trong Nuxt

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#222** (`Mid-level`) — Server-Side Rendering (SSR) trong Nuxt là gì?
- **#223** (`Mid-level`) — Static Site Generation (SSG) trong Nuxt là gì?
- **#224** (`Mid-level`) — Nên dùng lệnh Nuxt nào để tạo một trang tĩnh?
- **#225** (`Mid-level`) — Lợi ích chính của SSR đối với SEO là gì?
- **#226** (`Mid-level`) — Hybrid rendering trong Nuxt là gì?
- **#227** (`Mid-level`) — Nitro trong Nuxt 3 là gì?
- **#228** (`Mid-level`) — Làm thế nào để cấu hình một route cụ thể thành SSG trong một dự án Nuxt SSR?
- **#229** (`Mid-level`) — Sự khác biệt giữa prerender và SSR là gì?
- **#230** (`Mid-level`) — Làm thế nào để vô hiệu hóa hoàn toàn SSR trong Nuxt 3?
- **#231** (`Mid-level`) — Lợi ích của việc dùng routeRules để cấu hình caching là gì?
- **#232** (`Mid-level`) — Làm thế nào để tạo route động cho SSG với nội dung từ bên ngoài?
- **#233** (`Mid-level`) — Nên chọn chiến lược rendering nào cho một blog đăng bài hằng ngày?
- **#234** (`Mid-level`) — Hydration trong bối cảnh SSR là gì?
- **#235** (`Mid-level`) — Làm thế nào để phát hiện code đang chạy phía máy chủ hay phía client trong Nuxt?
- **#236** (`Mid-level`) — Lợi ích của việc cấu hình swr trong routeRules là gì?
- **#237** (`Mid-level`) — Làm thế nào để buộc một route chỉ được render ở phía client?
- **#238** (`Mid-level`) — Hạn chế chính của SSG đối với các route động là gì?
- **#239** (`Mid-level`) — Làm thế nào để cấu hình Nitro để triển khai trên Cloudflare Workers?
- **#240** (`Mid-level`) — Payload extraction trong Nuxt SSG là gì?
- **#241** (`Mid-level`) — Làm thế nào để triển khai một chiến lược kiểu ISR trong Nuxt 3?
- **#242** (`Mid-level`) — Sự khác biệt giữa routeRules và definePageMeta khi cấu hình rendering là gì?
- **#243** (`Mid-level`) — Khi nào nên ưu tiên SSR hơn SSG cho một trang web e-commerce?

---

## Câu hỏi & Câu trả lời nhanh

### #222. Server-Side Rendering (SSR) trong Nuxt là gì?
**Mức độ:** `Mid-level`

SSR tạo ra HTML hoàn chỉnh trên máy chủ với mỗi yêu cầu, rồi gửi đến client. Điều này cải thiện SEO vì các công cụ tìm kiếm nhận được nội dung HTML có thể truy cập ngay lập tức, đồng thời cải thiện thời gian đến first paint. SSR là chế độ render mặc định trong Nuxt 3, khác với render phía client nơi JavaScript tạo nội dung trong trình duyệt.

### #223. Static Site Generation (SSG) trong Nuxt là gì?
**Mức độ:** `Mid-level`

SSG tạo ra tất cả các trang dưới dạng HTML tĩnh tại thời điểm build, cho phép phục vụ các tệp được tạo sẵn rất nhanh. Cách tiếp cận này lý tưởng cho các trang có nội dung không thay đổi thường xuyên, như blog hoặc tài liệu. Trong Nuxt 3, sử dụng nuxt generate sẽ kích hoạt SSG, tạo các tệp HTML cho mỗi route đã cấu hình.

### #224. Nên dùng lệnh Nuxt nào để tạo một trang tĩnh?
**Mức độ:** `Mid-level`

Lệnh nuxt generate (hoặc npm run generate nếu được cấu hình trong package.json) kích hoạt việc tạo tĩnh tất cả các trang. Nuxt duyệt qua các route và tạo một tệp HTML cho mỗi route, được đặt trong thư mục .output/public. Lệnh này được dùng để triển khai lên các dịch vụ lưu trữ tĩnh như Netlify, Vercel hoặc GitHub Pages.

### #225. Lợi ích chính của SSR đối với SEO là gì?
**Mức độ:** `Mid-level`

SSR gửi HTML hoàn chỉnh đến các công cụ tìm kiếm ngay từ yêu cầu đầu tiên, cho phép lập chỉ mục nội dung ngay lập tức. Các bot của Google, Bing và những công cụ khác có thể đọc nội dung mà không cần chờ JavaScript thực thi. Điều này đảm bảo khả năng hiển thị tốt hơn trong kết quả tìm kiếm, khác với các SPA thuần phía client nơi bot có thể gặp khó khăn khi lập chỉ mục nội dung động.

### #226. Hybrid rendering trong Nuxt là gì?
**Mức độ:** `Mid-level`

Hybrid rendering cho phép kết hợp các chế độ rendering khác nhau trong cùng một ứng dụng, bằng cách cấu hình chiến lược riêng cho từng route. Ví dụ, một trang marketing có thể dùng SSG để có hiệu năng tốt hơn, trong khi dashboard người dùng vẫn dùng SSR để hiển thị dữ liệu mới. Tính linh hoạt này được cấu hình qua routeRules trong nuxt.config.ts.

### #227. Nitro trong Nuxt 3 là gì?
**Mức độ:** `Mid-level`

Nitro là engine server đa năng của Nuxt 3, mang lại hiệu năng vượt trội và khả năng triển khai trên bất kỳ nền tảng nào. Nó xử lý SSR, API routes, middleware và có thể tạo các bản build được tối ưu cho nhiều mục tiêu khác nhau (Node.js, Cloudflare Workers, Vercel Edge, v.v.). Nitro thay thế server cũ của Nuxt 2 và mang lại hot module replacement phía server khi phát triển.

### #228. Làm thế nào để cấu hình một route cụ thể thành SSG trong một dự án Nuxt SSR?
**Mức độ:** `Mid-level`

Sử dụng routeRules trong nuxt.config.ts với thuộc tính prerender: true cho phép tạo trước các route cụ thể tại build time, ngay cả trong một app SSR. Kỹ thuật hybrid rendering này lý tưởng cho các trang tĩnh (about, pricing) trong một app động. Nitro phát hiện các quy tắc này và chỉ tạo HTML tĩnh cho những route đó.

### #229. Sự khác biệt giữa prerender và SSR là gì?
**Mức độ:** `Mid-level`

Prerender (SSG) tạo HTML một lần tại build time và phục vụ nó dưới dạng tĩnh, trong khi SSR tạo HTML cho mỗi request trên server. Prerender tối ưu cho nội dung ít thay đổi (landing page, blog), vì nó mang lại hiệu năng tốt nhất. SSR cần thiết cho nội dung được cá nhân hóa hoặc thay đổi thường xuyên (dashboard, hồ sơ người dùng).

### #230. Làm thế nào để vô hiệu hóa hoàn toàn SSR trong Nuxt 3?
**Mức độ:** `Mid-level`

Đặt ssr: false trong nuxt.config.ts sẽ chuyển ứng dụng thành một SPA (Single Page Application) thuần phía client. Ở chế độ này, máy chủ chỉ gửi một HTML shell tối thiểu và JavaScript tạo toàn bộ nội dung trong trình duyệt. Chế độ này hữu ích cho các ứng dụng nội bộ hoặc dashboard nơi SEO không phải là ưu tiên, nhưng nó hy sinh các lợi ích của SSR.

### #231. Lợi ích của việc dùng routeRules để cấu hình caching là gì?
**Mức độ:** `Mid-level`

RouteRules cho phép định nghĩa các chiến lược caching chi tiết theo từng route, tối ưu hiệu năng mà không hy sinh độ mới của dữ liệu. Ví dụ, cache các trang marketing trong 1 giờ nhưng không cache các trang hồ sơ. Nitro dùng các quy tắc này để tự động cấu hình HTTP cache header và server cache, mang lại sự kiểm soát tinh tế đối với sự đánh đổi giữa hiệu năng và độ mới.

### #232. Làm thế nào để tạo route động cho SSG với nội dung từ bên ngoài?
**Mức độ:** `Mid-level`

Sử dụng nitro.prerender.routes trong nuxt.config.ts hoặc hook nitro:config để cung cấp danh sách các route cần pre-generate. Ví dụ, fetch danh sách bài viết blog từ một CMS API rồi trả về một mảng các đường dẫn. Nitro sẽ duyệt qua các route này tại thời điểm build và tạo HTML tĩnh cho từng route, lý tưởng cho các trang nội dung có slug động.

### #233. Nên chọn chiến lược rendering nào cho một blog đăng bài hằng ngày?
**Mức độ:** `Mid-level`

SSG kèm tái tạo (giống ISR) là lựa chọn lý tưởng: pre-generate lúc build rồi dùng webhook CMS để tự động re-build mỗi khi xuất bản. Hoặc, dùng routeRules với cache ngắn (5-10 phút) trong SSR là một sự thỏa hiệp tốt. SSG thuần sẽ cần re-build thủ công, còn SSR không có cache sẽ kém tối ưu cho nội dung ít thay đổi.

### #234. Hydration trong bối cảnh SSR là gì?
**Mức độ:** `Mid-level`

Hydration là quá trình Vue tiếp quản phần HTML tĩnh do máy chủ gửi và làm cho nó trở nên tương tác bằng cách gắn các event listener và tính phản ứng. Máy chủ gửi HTML hoàn chỉnh, sau đó JavaScript phía client hydrate phần HTML này để biến nó thành ứng dụng Vue có tính phản ứng. Lỗi hydration xảy ra nếu HTML phía client không khớp chính xác với HTML phía máy chủ.

### #235. Làm thế nào để phát hiện code đang chạy phía máy chủ hay phía client trong Nuxt?
**Mức độ:** `Mid-level`

Sử dụng process.server và process.client cho phép điều kiện hóa việc thực thi code theo môi trường. Ví dụ, hãy dùng process.client trước khi truy cập window hoặc localStorage. Ngoài ra, các thành phần có thể dùng onMounted vốn chỉ chạy ở phía client. Việc phát hiện này rất quan trọng để tránh các lỗi SSR khi các API trình duyệt không khả dụng.

### #236. Lợi ích của việc cấu hình swr trong routeRules là gì?
**Mức độ:** `Mid-level`

Chiến lược stale-while-revalidate (swr) phục vụ ngay lập tức nội dung đã được lưu cache trong khi làm mới nó ở chế độ nền, mang lại sự cân bằng tốt nhất giữa hiệu suất và độ mới. Người dùng thấy nội dung ngay lập tức (dù hơi cũ) trong khi Nitro cập nhật cache. Lý tưởng cho các trang có lưu lượng truy cập cao nơi mỗi mili-giây đều quan trọng, như trang sản phẩm thương mại điện tử.

### #237. Làm thế nào để buộc một route chỉ được render ở phía client?
**Mức độ:** `Mid-level`

Đặt ssr: false trong routeRules cho một route cụ thể chỉ chuyển route đó sang chế độ SPA, trong khi phần còn lại của ứng dụng vẫn là SSR. Hữu ích cho các trang cần các API trình duyệt không khả dụng phía máy chủ, như các trang dùng canvas, geolocation hoặc một số thư viện bên thứ ba. Máy chủ gửi một khung HTML tối thiểu và để client tạo nội dung.

### #238. Hạn chế chính của SSG đối với các route động là gì?
**Mức độ:** `Mid-level`

SSG yêu cầu biết trước tất cả các route tại thời điểm build, điều này có thể khó khăn với hàng nghìn route động hoặc nội dung được tạo sau khi triển khai. Với một blog có 10.000 bài viết, quá trình build sẽ mất rất nhiều thời gian và đòi hỏi dung lượng lưu trữ đáng kể. Các giải pháp bao gồm hybrid rendering, chỉ tạo các trang phổ biến dưới dạng SSG, hoặc sử dụng ISR patterns với on-demand revalidation.

### #239. Làm thế nào để cấu hình Nitro để triển khai trên Cloudflare Workers?
**Mức độ:** `Mid-level`

Nitro tự động phát hiện nền tảng đích thông qua các biến môi trường, nhưng bạn có thể buộc preset bằng nitro.preset: 'cloudflare' trong nuxt.config.ts. Khi đó Nitro sẽ tạo ra một bản build được tối ưu cho Cloudflare Workers với các ràng buộc của môi trường (không có Node.js standard library, V8 runtime cô lập). Việc phát hiện tự động thường hoạt động với các công cụ CLI chính thức như wrangler.

### #240. Payload extraction trong Nuxt SSG là gì?
**Mức độ:** `Mid-level`

Payload extraction tách dữ liệu đã fetch (qua useFetch/useAsyncData) khỏi HTML tĩnh và lưu chúng trong các tệp JSON riêng. Khi điều hướng phía client giữa các trang SSG, Nuxt chỉ tải payload JSON thay vì fetch lại dữ liệu, giúp cải thiện hiệu năng SPA. Cơ chế này tự động trong Nuxt 3 và giảm trùng lặp dữ liệu trong các tệp HTML.

### #241. Làm thế nào để triển khai một chiến lược kiểu ISR trong Nuxt 3?
**Mức độ:** `Mid-level`

Kết hợp SSG ban đầu với CMS webhooks kích hoạt re-build có chủ đích cho các trang được thay đổi, hoặc dùng routeRules với swr và thời gian cache dài (ví dụ 3600 giây) để mô phỏng ISR của Next.js. Nitro tự động tái tạo cache sau khi hết hạn ở lần yêu cầu tiếp theo. Cách tiếp cận này mang lại lợi ích của SSG cùng độ tươi mới của nội dung SSR mà không cần một server mạnh.

### #242. Sự khác biệt giữa routeRules và definePageMeta khi cấu hình rendering là gì?
**Mức độ:** `Mid-level`

routeRules trong nuxt.config.ts cấu hình hành vi của Nitro server (cache, prerender, redirects) một cách toàn cục và tập trung, lý tưởng cho các quy tắc routing nâng cao. definePageMeta trong các page cấu hình metadata riêng của từng page (middleware, layout, transition) ở cấp độ component. Đối với rendering SSR/SSG, routeRules là phương pháp được khuyến nghị vì nó ảnh hưởng đến build và server.

### #243. Khi nào nên ưu tiên SSR hơn SSG cho một trang web e-commerce?
**Mức độ:** `Mid-level`

SSR thích hợp hơn cho các page có dữ liệu thời gian thực (tồn kho sản phẩm, giá động, cá nhân hóa người dùng, giỏ hàng, tài khoản khách hàng) liên tục thay đổi và cần luôn mới. SSG phù hợp với các page marketing tĩnh (landing page, danh mục) hiếm khi thay đổi. Kiến trúc hybrid là tối ưu: SSG cho marketing, SSR cho catalog sản phẩm, SPA cho giỏ hàng và checkout.
