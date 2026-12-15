# 19. Triển khai Nuxt & CI/CD

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#360** (`Mid-level`) — Nitro trong bối cảnh Nuxt 3 là gì?
- **#361** (`Mid-level`) — Lệnh nào được sử dụng để tạo phiên bản tĩnh hoàn chỉnh của một ứng dụng Nuxt?
- **#362** (`Mid-level`) — Sự khác biệt chính giữa nuxi build và nuxi generate là gì?
- **#363** (`Mid-level`) — Nên ưu tiên chế độ render nào cho một blog có nội dung được cập nhật hàng ngày?
- **#364** (`Mid-level`) — Vercel tự động phát hiện một dự án là ứng dụng Nuxt như thế nào?
- **#365** (`Mid-level`) — Định nghĩa các redirect vĩnh viễn ở đâu trong một dự án Nuxt được triển khai trên Netlify?
- **#366** (`Mid-level`) — Lợi ích chính của route rules trong Nuxt 3 đối với việc triển khai là gì?
- **#367** (`Mid-level`) — Làm thế nào để hiển thị một biến môi trường ở phía client trong Nuxt 3?
- **#368** (`Mid-level`) — Sự khác biệt giữa các biến trong runtimeConfig và runtimeConfig.public là gì?
- **#369** (`Mid-level`) — Nên lưu trữ các khóa API bí mật ở đâu trong một dự án Nuxt được triển khai trên Vercel?
- **#370** (`Mid-level`) — Nên dùng công cụ nào để quản lý một server Node.js trong production với khả năng khởi động lại tự động?
- **#371** (`Mid-level`) — Làm thế nào để phục vụ một ứng dụng Nuxt SSG trên một dịch vụ hosting tĩnh đơn giản như CDN?
- **#372** (`Mid-level`) — Cấu hình nào cần áp dụng trong nuxt.config.ts để tối ưu các headers cache trong môi trường production?
- **#373** (`Mid-level`) — Làm thế nào để cấu hình một workflow GitHub Actions để tự động triển khai một ứng dụng Nuxt?
- **#374** (`Mid-level`) — Đâu là phương pháp tốt nhất để chạy tests trước khi triển khai trong một pipeline CI/CD?
- **#375** (`Mid-level`) — Làm thế nào để triển khai các bài kiểm tra E2E với Playwright trong pipeline CI/CD cho Nuxt?
- **#376** (`Mid-level`) — Chiến lược triển khai nào cho phép nhanh chóng chuyển về phiên bản trước khi gặp sự cố?
- **#377** (`Mid-level`) — Làm thế nào để cấu hình prerendering có chọn lọc cho một số route trong ứng dụng Nuxt SSR?
- **#378** (`Mid-level`) — Làm thế nào để tích hợp một dịch vụ giám sát lỗi như Sentry vào ứng dụng Nuxt đã triển khai?
- **#379** (`Mid-level`) — Nên dùng cách tiếp cận nào để triển khai dần một phiên bản mới tới một nhóm nhỏ người dùng?
- **#380** (`Mid-level`) — Làm thế nào để tối ưu thời gian build của ứng dụng Nuxt trong pipeline CI/CD?
- **#381** (`Mid-level`) — Nên áp dụng cấu hình nào để bật nén Brotli trên một server Node.js triển khai Nuxt?

---

## Câu hỏi & Câu trả lời nhanh

### #360. Nitro trong bối cảnh Nuxt 3 là gì?
**Mức độ:** `Mid-level`

Nitro là engine máy chủ của Nuxt 3 cho phép tạo các bản build được tối ưu hóa cho nhiều nền tảng khác nhau. Nó hỗ trợ SSR, SSG và rendering lai với route rules. Nitro biên dịch mã máy chủ thành một bundle duy nhất nhẹ và tối ưu, tương thích với Node.js, Deno, Cloudflare Workers và các runtime serverless khác.

### #361. Lệnh nào được sử dụng để tạo phiên bản tĩnh hoàn chỉnh của một ứng dụng Nuxt?
**Mức độ:** `Mid-level`

Lệnh nuxi generate prerender tất cả các route của ứng dụng và tạo ra các file HTML tĩnh. Cách tiếp cận này lý tưởng cho các trang có nội dung chủ yếu là tĩnh và có thể được host trên CDN. Kết quả có thể được triển khai trên các dịch vụ như Netlify, Vercel hoặc GitHub Pages mà không cần máy chủ Node.js.

### #362. Sự khác biệt chính giữa nuxi build và nuxi generate là gì?
**Mức độ:** `Mid-level`

Lệnh nuxi build tạo ra một máy chủ Node.js có khả năng rendering phía máy chủ theo yêu cầu, trong khi nuxi generate prerender tất cả các trang thành HTML tĩnh tại thời điểm build. Bản build máy chủ cho phép nội dung động và API routes, trong khi generate tạo ra các file tĩnh được tối ưu cho CDN nhưng không có khả năng rendering động.

### #363. Nên ưu tiên chế độ render nào cho một blog có nội dung được cập nhật hàng ngày?
**Mức độ:** `Mid-level`

Đối với một blog cập nhật hàng ngày, nên dùng chế độ SSG với revalidation (Incremental Static Regeneration) hoặc hybrid rendering. Các cách tiếp cận này phục vụ các trang tĩnh nhanh trong khi tái tạo nội dung định kỳ. Route rules của Nuxt cho phép định nghĩa chiến lược cache với revalidation tự động, kết hợp hiệu năng và độ mới của nội dung.

### #364. Vercel tự động phát hiện một dự án là ứng dụng Nuxt như thế nào?
**Mức độ:** `Mid-level`

Vercel tự động phát hiện các dự án Nuxt bằng cách phân tích sự hiện diện của các tệp cấu hình cụ thể như nuxt.config.ts hoặc package.json có chứa nuxt trong các dependency. Sau khi phát hiện, Vercel tự động cấu hình các lệnh build phù hợp và kích hoạt preset Vercel của Nitro để tối ưu hóa việc triển khai với hỗ trợ Edge Functions và route rules.

### #365. Định nghĩa các redirect vĩnh viễn ở đâu trong một dự án Nuxt được triển khai trên Netlify?
**Mức độ:** `Mid-level`

Trên Netlify, các redirect có thể được định nghĩa trong tệp netlify.toml ở thư mục gốc của dự án hoặc trong tệp _redirects ở thư mục public. Tệp netlify.toml cho phép cấu hình nâng cao hơn với status codes, headers và các điều kiện. Các redirect được xử lý ở cấp CDN trước cả khi yêu cầu đến máy chủ, đảm bảo hiệu năng tối ưu.

### #366. Lợi ích chính của route rules trong Nuxt 3 đối với việc triển khai là gì?
**Mức độ:** `Mid-level`

Route rules cho phép định nghĩa các chiến lược render và caching khác nhau cho từng route trong một lần triển khai duy nhất, tạo nên một ứng dụng hybrid. Một số trang có thể là tĩnh, số khác là SSR có cache, số khác nữa là động không cache. Mức độ chi tiết này tối ưu hóa hiệu năng và chi phí mà không cần nhiều lần triển khai hay các cấu hình phức tạp ở cấp hạ tầng.

### #367. Làm thế nào để hiển thị một biến môi trường ở phía client trong Nuxt 3?
**Mức độ:** `Mid-level`

Để hiển thị một biến ở phía client, nó phải được khai báo trong runtimeConfig.public trong nuxt.config.ts. Các biến công khai này có thể truy cập qua useRuntimeConfig().public trong cả mã client và server. Lưu ý, các biến này được đóng gói vào JavaScript phía client nên tất cả người dùng đều có thể thấy; tuyệt đối không lưu trữ secret hoặc khóa API riêng tư ở đó.

### #368. Sự khác biệt giữa các biến trong runtimeConfig và runtimeConfig.public là gì?
**Mức độ:** `Mid-level`

Các biến trong runtimeConfig (gốc) chỉ có thể truy cập ở phía server và trong API routes, hoàn hảo cho secret và khóa API. Các biến trong runtimeConfig.public được hiển thị ở cả phía server và client, được đóng gói vào JavaScript nên ai cũng thấy được. Sự phân tách này đảm bảo thông tin nhạy cảm vẫn ở phía server ngay cả sau khi build.

### #369. Nên lưu trữ các khóa API bí mật ở đâu trong một dự án Nuxt được triển khai trên Vercel?
**Mức độ:** `Mid-level`

Các khóa API bí mật phải được lưu trữ trong biến môi trường của Vercel thông qua giao diện web hoặc CLI, sau đó được tham chiếu trong runtimeConfig của nuxt.config.ts. Các biến này được tiêm vào lúc runtime chỉ ở phía server và không bao giờ bị lộ trong bundle client. Tuyệt đối không commit các file .env chứa secret vào repository Git.

### #370. Nên dùng công cụ nào để quản lý một server Node.js trong production với khả năng khởi động lại tự động?
**Mức độ:** `Mid-level`

PM2 là trình quản lý tiến trình Node.js được sử dụng rộng rãi nhất trong production. Nó cung cấp khả năng khởi động lại tự động khi crash, clustering đa nhân, load balancing, log tập trung và monitoring. PM2 giữ ứng dụng online 24/7 và cho phép triển khai zero-downtime với lệnh reload. Lựa chọn thay thế: systemd cho các môi trường Linux gốc.

### #371. Làm thế nào để phục vụ một ứng dụng Nuxt SSG trên một dịch vụ hosting tĩnh đơn giản như CDN?
**Mức độ:** `Mid-level`

Sau khi chạy nuxi generate, chỉ cần tải nội dung của thư mục .output/public lên CDN hoặc hosting tĩnh. Thư mục này chứa tất cả các tệp HTML, CSS, JS và asset đã được prerender. Cấu hình máy chủ để phục vụ index.html trên các route 404 cho phép xử lý các route động ở phía client. Các dịch vụ tương thích: Netlify, Vercel, Cloudflare Pages, AWS S3 với CloudFront, GitHub Pages.

### #372. Cấu hình nào cần áp dụng trong nuxt.config.ts để tối ưu các headers cache trong môi trường production?
**Mức độ:** `Mid-level`

Route rules cho phép định nghĩa các headers cache tùy chỉnh theo từng route. Sử dụng routeRules với thuộc tính headers để định nghĩa Cache-Control theo loại nội dung: max-age dài cho các asset tĩnh có hash, s-maxage cho cache CDN, stale-while-revalidate để phục vụ nội dung đã cache trong quá trình revalidate. Nitro tự động áp dụng các quy tắc này khi triển khai.

### #373. Làm thế nào để cấu hình một workflow GitHub Actions để tự động triển khai một ứng dụng Nuxt?
**Mức độ:** `Mid-level`

Tạo một tệp .github/workflows/deploy.yml với một job chạy khi push lên main. Các bước bao gồm: checkout mã nguồn, setup Node.js, cài đặt dependencies, chạy tests, build ứng dụng, và triển khai qua CLI hoặc API của nền tảng đích. Sử dụng GitHub secrets để lưu trữ các token xác thực và biến môi trường nhạy cảm.

### #374. Đâu là phương pháp tốt nhất để chạy tests trước khi triển khai trong một pipeline CI/CD?
**Mức độ:** `Mid-level`

Pipeline phải chặn việc triển khai nếu tests thất bại bằng cách sử dụng các job có điều kiện. Cấu trúc với một job tests chạy unit và E2E tests, sau đó một job deploy với needs: tests chỉ chạy nếu tests vượt qua. Sử dụng cache cho node_modules và artifacts để chia sẻ build giữa các job. Thêm thông báo khi thất bại để cảnh báo nhóm nhanh chóng.

### #375. Làm thế nào để triển khai các bài kiểm tra E2E với Playwright trong pipeline CI/CD cho Nuxt?
**Mức độ:** `Mid-level`

Cài đặt @playwright/test rồi tạo các bài kiểm tra trong thư mục e2e hoặc tests. Trong GitHub Actions, thêm một step cài đặt trình duyệt Playwright, build ứng dụng, khởi động nó với nuxi preview, chạy các bài kiểm tra, rồi chụp ảnh màn hình và quay video khi thất bại. Sử dụng artifacts để lưu kết quả và trace. Playwright cung cấp hỗ trợ native cho các container CI.

### #376. Chiến lược triển khai nào cho phép nhanh chóng chuyển về phiên bản trước khi gặp sự cố?
**Mức độ:** `Mid-level`

Chiến lược blue-green duy trì hai môi trường production giống hệt nhau: blue (đang hoạt động) và green (phiên bản mới). Lưu lượng chuyển ngay lập tức từ blue sang green sau khi các bài kiểm tra được xác thực. Khi gặp sự cố, chỉ cần chuyển đổi DNS hoặc load balancer đơn giản là có thể quay về blue trong vài giây. Cách tiếp cận này giảm thiểu downtime và tạo điều kiện cho việc rollback mà không cần rebuild.

### #377. Làm thế nào để cấu hình prerendering có chọn lọc cho một số route trong ứng dụng Nuxt SSR?
**Mức độ:** `Mid-level`

Sử dụng routeRules trong nuxt.config.ts với thuộc tính prerender: true cho các route cụ thể cần prerender. Các route được đánh dấu sẽ được tạo dưới dạng HTML tĩnh tại build time ngay cả trong ứng dụng SSR. Kết hợp với wildcards để prerender các mẫu như '/blog/**'. Cách tiếp cận lai này tối ưu hiệu suất trang tĩnh trong khi vẫn giữ tính linh hoạt SSR cho nội dung động.

### #378. Làm thế nào để tích hợp một dịch vụ giám sát lỗi như Sentry vào ứng dụng Nuxt đã triển khai?
**Mức độ:** `Mid-level`

Cài đặt @sentry/nuxt, vốn tự động cấu hình việc theo dõi ở cả phía client và server. Module này thu thập các lỗi Vue, lỗi server Nitro và lỗi mạng. Cấu hình DSN trong runtimeConfig và bật source maps trong production để có stack trace dễ đọc. Sentry cung cấp release tracking, breadcrumbs và performance monitoring để chẩn đoán các vấn đề trong production.

### #379. Nên dùng cách tiếp cận nào để triển khai dần một phiên bản mới tới một nhóm nhỏ người dùng?
**Mức độ:** `Mid-level`

Canary deployment định tuyến một tỷ lệ nhỏ traffic đến phiên bản mới trong khi phần lớn vẫn ở phiên bản ổn định. Cấu hình một load balancer hoặc sử dụng tính năng split testing của các nền tảng như Vercel hay Cloudflare. Theo dõi các chỉ số hiệu năng và lỗi trên canary. Nếu kết quả tích cực, tăng dần tỷ lệ lên 100%, nếu không thì rollback ngay lập tức.

### #380. Làm thế nào để tối ưu thời gian build của ứng dụng Nuxt trong pipeline CI/CD?
**Mức độ:** `Mid-level`

Triển khai caching node_modules giữa các lần chạy bằng actions/cache, dùng runners mạnh hơn, song song hóa các job độc lập như linting và tests, bật build cache của Nuxt với buildCache, và dùng các Nitro presets được tối ưu. Cân nhắc incremental build nếu nền tảng hỗ trợ. Các cache giảm đáng kể thời gian build bằng cách tái sử dụng các artifact trước đó.

### #381. Nên áp dụng cấu hình nào để bật nén Brotli trên một server Node.js triển khai Nuxt?
**Mức độ:** `Mid-level`

Nitro hỗ trợ nén một cách native bằng cách bật compressPublicAssets trong nitro.config. Với một server Node.js tùy chỉnh, hãy dùng một middleware như shrink-ray-current trước Nuxt handler để nén phản hồi bằng Brotli và gzip làm fallback. Hầu hết các nền tảng managed như Vercel và Netlify tự động bật Brotli ở tầng CDN mà không cần cấu hình thêm.
