# 24. Tính năng nâng cao của Next.js

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#471** (`Senior`) — Lợi thế chính của việc sử dụng next/image so với thẻ img tiêu chuẩn là gì?
- **#472** (`Senior`) — Trong Next.js 16, khi nào nên đặt prop preload trên component next/image?
- **#473** (`Senior`) — Cấu hình next/image nào cho phép phục vụ hình ảnh từ domain bên ngoài?
- **#474** (`Senior`) — Điều gì xảy ra khi next/image dùng fill mà không có prop sizes?
- **#475** (`Senior`) — Làm thế nào để tối ưu hóa hình ảnh tĩnh được import cục bộ với next/image?
- **#476** (`Senior`) — Tác động của thuộc tính quality trên next/image về mặt hiệu suất là gì?
- **#477** (`Senior`) — Lợi thế chính của next/font so với việc tải Google Fonts qua CDN là gì?
- **#478** (`Senior`) — Làm thế nào để tải font cục bộ với next/font/local?
- **#479** (`Senior`) — Tùy chọn subsets của next/font/google kiểm soát điều gì?
- **#480** (`Senior`) — Làm thế nào để áp dụng font next/font toàn cục cho toàn bộ ứng dụng?
- **#481** (`Senior`) — Chiến lược next/script nào tải script ngay lập tức trong head?
- **#482** (`Senior`) — Sự khác biệt giữa afterInteractive và lazyOnload cho next/script là gì?
- **#483** (`Senior`) — Một widget next/script phải khởi tạo lại mỗi lần component của nó được mount sau khi điều hướng phía client. Callback nào phù hợp?
- **#484** (`Senior`) — Module Next.js nào cho phép đo Core Web Vitals ở phía client?
- **#485** (`Senior`) — Làm thế nào để tích hợp Vercel Speed Insights vào ứng dụng Next.js?
- **#486** (`Senior`) — API Next.js nào cho phép đo thời gian render server và tạo trang?
- **#487** (`Senior`) — Trạng thái của Edge Runtime cho pages và route handlers trong Next.js 16 là gì?
- **#488** (`Senior`) — proxy.ts có thể chạy trên Edge runtime trong Next.js 16 không?
- **#489** (`Senior`) — Những hạn chế chính của Edge Runtime so với Node.js Runtime là gì?
- **#490** (`Senior`) — Trong Next.js 16, công việc nào thuộc về proxy.ts, trước đây là middleware.ts?
- **#491** (`Senior`) — Làm thế nào để xử lý kết nối cơ sở dữ liệu trong Edge Runtime?
- **#492** (`Senior`) — Làm thế nào để có Partial Prerendering trên một route trong Next.js 16?
- **#493** (`Senior`) — Một dự án có hàm webpack tùy chỉnh trong next.config nâng cấp lên Next.js 16. next build sẽ làm gì?
- **#494** (`Senior`) — Khi bật Cache Components trong Next.js 16, làm thế nào để cache kết quả của một hàm dữ liệu async?

---

## Câu hỏi & Câu trả lời nhanh

### #471. Lợi thế chính của việc sử dụng next/image so với thẻ img tiêu chuẩn là gì?
**Mức độ:** `Senior`

next/image tạo nhiều độ rộng trong một srcset, phục vụ định dạng hiện đại như WebP (có thể bật AVIF trong images.formats) và lazy load theo mặc định. Với width và height, hoặc một static import, nó giữ sẵn chỗ để hình ảnh không gây layout shift. Thẻ img thông thường luôn gửi file gốc với kích thước gốc.

### #472. Trong Next.js 16, khi nào nên đặt prop preload trên component next/image?
**Mức độ:** `Senior`

Next.js 16 đánh dấu priority là lỗi thời và thay bằng preload, prop này chèn thẻ link preload vào head để trình duyệt bắt đầu tải hình ảnh LCP trước khi gặp thẻ img. Tài liệu khuyên không dùng khi nhiều hình ảnh có thể là LCP tùy viewport, và cho biết loading eager hoặc fetchPriority high thường là đủ.

### #473. Cấu hình next/image nào cho phép phục vụ hình ảnh từ domain bên ngoài?
**Mức độ:** `Senior`

Thuộc tính remotePatterns trong next.config.js cho phép xác định các domain bên ngoài được phép phục vụ hình ảnh, với kiểm soát chi tiết về giao thức, hostname, cổng và pathname. Cách tiếp cận này thay thế thuộc tính domains đã lỗi thời và cung cấp bảo mật nâng cao bằng cách giới hạn chính xác các nguồn được phép. Cấu hình remotePatterns ngăn lỗi 400 khi tải hình ảnh được lưu trữ trên CDN hoặc dịch vụ bên thứ ba như Cloudinary hay AWS S3.

### #474. Điều gì xảy ra khi next/image dùng fill mà không có prop sizes?
**Mức độ:** `Senior`

Khi không có sizes, trình duyệt giả định hình ảnh trải rộng toàn bộ viewport, và với hình ảnh fill, Next.js chỉ tạo srcset từ deviceSizes. Khi đó một hình ảnh card nhỏ có thể kéo về một file rất rộng. Đặt sizes khớp với layout giúp trình duyệt chọn ứng viên nhỏ hơn. Phần tử cha của hình ảnh fill cũng phải được định vị (có position).

### #475. Làm thế nào để tối ưu hóa hình ảnh tĩnh được import cục bộ với next/image?
**Mức độ:** `Senior`

Static import cho phép Next.js đọc file trong quá trình build, nên tự điền width, height và blurDataURL, nhờ đó giữ sẵn chỗ và tránh layout shift. String path tới /public vẫn hoạt động, nhưng phải tự truyền width và height. Trong Server Component, import() động của hình ảnh cũng cung cấp cùng metadata đó.

### #476. Tác động của thuộc tính quality trên next/image về mặt hiệu suất là gì?
**Mức độ:** `Senior`

Quality quyết định mức nén: giá trị cao hơn cho file sắc nét hơn nhưng nặng hơn, có thể làm chậm LCP. Từ Next.js 16, images.qualities mặc định là [75] và mọi giá trị prop quality khác bị ép về giá trị cho phép gần nhất, nên việc thay đổi quality cho từng hình ảnh chỉ có tác dụng sau khi thêm các giá trị đó vào images.qualities.

### #477. Lợi thế chính của next/font so với việc tải Google Fonts qua CDN là gì?
**Mức độ:** `Senior`

next/font tải xuống các file font trong quá trình build và phục vụ chúng từ cùng domain với ứng dụng, loại bỏ các yêu cầu bên ngoài đến máy chủ Google và cải thiện quyền riêng tư (không theo dõi). Cách tiếp cận này cũng loại bỏ layout shift do tải font không đồng bộ và cải thiện hiệu suất bằng cách giảm DNS lookup và kết nối bên ngoài. Font được tự động tối ưu hóa với font-display swap và subsetting để giảm kích thước file.

### #478. Làm thế nào để tải font cục bộ với next/font/local?
**Mức độ:** `Senior`

next/font/local cho phép tải font tùy chỉnh bằng cách chỉ định đường dẫn đến các file font trong thư mục dự án, thường trong /public/fonts hoặc /src/fonts. Xác định thuộc tính src với đường dẫn tương đối hoặc mảng đường dẫn cho nhiều trọng số/kiểu, sau đó áp dụng className được tạo hoặc biến CSS được tạo. Cách tiếp cận này hỗ trợ định dạng woff, woff2, ttf, otf và tự động tạo @font-face với tối ưu hóa (preload, font-display swap, subsetting tùy chọn).

### #479. Tùy chọn subsets của next/font/google kiểm soát điều gì?
**Mức độ:** `Senior`

Tài liệu định nghĩa subsets là danh sách các subset muốn preload: các file của chúng được chèn thẻ link preload vào head khi tùy chọn preload là true, vốn là giá trị mặc định. Chỉ liệt kê các subset mà nội dung thực sự dùng giúp tránh preload những file trang không bao giờ cần. Weights, font dự phòng và display là các tùy chọn riêng.

### #480. Làm thế nào để áp dụng font next/font toàn cục cho toàn bộ ứng dụng?
**Mức độ:** `Senior`

Xác định font trong Root Layout (app/layout.tsx) và áp dụng className được tạo trực tiếp vào thẻ html hoặc body. Cách tiếp cận này đảm bảo font được tải một lần và có sẵn cho tất cả các component ứng dụng mà không bị trùng lặp. Hoặc sử dụng thuộc tính variable để tạo biến CSS (ví dụ: --font-sans) và áp dụng trong tailwind.config.js hoặc globals.css để tích hợp với design system. Phương pháp này tránh re-render và tối ưu hóa việc tải ban đầu.

### #481. Chiến lược next/script nào tải script ngay lập tức trong head?
**Mức độ:** `Senior`

beforeInteractive chèn script vào head của HTML ban đầu và tải nó trước mọi code Next.js và trước hydration, mà không chặn hydration. Script này nên đặt trong root layout và phù hợp với các script mà toàn bộ site cần sớm, như trình phát hiện bot hoặc trình quản lý consent. Hầu hết các script bên thứ ba nên dùng afterInteractive hoặc lazyOnload.

### #482. Sự khác biệt giữa afterInteractive và lazyOnload cho next/script là gì?
**Mức độ:** `Senior`

afterInteractive là mặc định: script được tải sớm ở phía client, sau khi một phần hydration đã diễn ra, phù hợp với tag manager và analytics. lazyOnload chờ đến khi trình duyệt rảnh rỗi, phù hợp với chat widget hoặc nhúng mạng xã hội có thể đến muộn. Cả hai chiến lược đều không chặn lần render HTML ban đầu.

### #483. Một widget next/script phải khởi tạo lại mỗi lần component của nó được mount sau khi điều hướng phía client. Callback nào phù hợp?
**Mức độ:** `Senior`

onLoad chạy một lần, khi script đã tải xong, và không dùng được cùng beforeInteractive. Sau khi điều hướng phía client, script đã được tải rồi nên onLoad không kích hoạt lại. onReady chạy sau lần tải đầu tiên rồi chạy lại mỗi lần component được mount, nên đó là chỗ để khởi tạo lại một widget.

### #484. Module Next.js nào cho phép đo Core Web Vitals ở phía client?
**Mức độ:** `Senior`

useReportWebVitals đến từ next/web-vitals và phải chạy trong một Client Component, thường là một component nhỏ được render từ root layout. Hook này báo cáo TTFB, FCP, LCP, CLS và INP (chỉ số đã thay thế FID làm Core Web Vital từ năm 2024) cho một callback, có thể chuyển tiếp đến bất kỳ endpoint analytics nào.

### #485. Làm thế nào để tích hợp Vercel Speed Insights vào ứng dụng Next.js?
**Mức độ:** `Senior`

Cài đặt gói @vercel/speed-insights và import component SpeedInsights trong Root Layout để tự động kích hoạt thu thập metrics Real User Monitoring (RUM) trong môi trường production. Speed Insights thu thập Core Web Vitals từ người dùng thực và cung cấp dashboard Vercel với p75, p95, xu hướng theo thời gian và phân đoạn theo route, thiết bị, khu vực. Giải pháp này zero-config với Next.js và thêm ít hơn 1KB vào bundle. Hoặc sử dụng gói @vercel/analytics cho các sự kiện tùy chỉnh và theo dõi chuyển đổi.

### #486. API Next.js nào cho phép đo thời gian render server và tạo trang?
**Mức độ:** `Senior`

Instrumentation qua instrumentation.ts (Node.js Instrumentation) cho phép đăng ký các hook tùy chỉnh chạy khi server khởi động, cung cấp điểm injection cho các công cụ như OpenTelemetry, Sentry hoặc Datadog. Các công cụ này tự động thu thập trace của API routes, render Server Components, thực thi middleware và truy vấn cơ sở dữ liệu. Kết hợp với Server Timing headers để hiển thị metrics cho browser qua Performance API. Cách tiếp cận này cung cấp khả năng quan sát hoàn chỉnh về pipeline SSR/SSG và cho phép xác định các nút thắt cổ chai phía server.

### #487. Trạng thái của Edge Runtime cho pages và route handlers trong Next.js 16 là gì?
**Mức độ:** `Senior`

Tùy chọn route segment runtime hiện liệt kê edge là lỗi thời, và tài liệu nói nên xóa export đó vì Node.js là mặc định. Khi bật Cache Components, export runtime phải được xóa hoàn toàn, kể cả với giá trị nodejs. Edge Runtime vẫn tồn tại, nhưng code route mới nên giữ trên Node.js.

### #488. proxy.ts có thể chạy trên Edge runtime trong Next.js 16 không?
**Mức độ:** `Senior`

Next.js 16 đổi tên middleware thành proxy và cố định runtime của nó là Node.js. Tùy chọn runtime không có trong các file proxy và việc đặt nó sẽ gây lỗi. Hướng dẫn nâng cấp cho biết một dự án buộc phải ở lại trên Edge runtime thì giữ file middleware (đã lỗi thời) thay vì đổi tên.

### #489. Những hạn chế chính của Edge Runtime so với Node.js Runtime là gì?
**Mức độ:** `Senior`

Edge Runtime chỉ cung cấp các Web APIs như fetch, Request, Response và Web Crypto, cùng với một polyfill của Next.js cho AsyncLocalStorage. Các Node.js APIs native không được hỗ trợ, nên không có quyền truy cập filesystem, và các gói npm chỉ hoạt động nếu dùng ES Modules và tránh các Node.js APIs native. Gọi require trực tiếp và eval cũng không được phép.

### #490. Trong Next.js 16, công việc nào thuộc về proxy.ts, trước đây là middleware.ts?
**Mức độ:** `Senior`

Proxy chạy trước khi các route render, nên phù hợp cho các quyết định nhanh trên request: chuyển hướng người dùng chưa xác thực, rewrite đường dẫn, đặt header hoặc cookie. Tài liệu gọi nó là giải pháp cuối cùng và cảnh báo rằng một thay đổi matcher có thể âm thầm làm mất phạm vi bảo vệ, nên việc phân quyền vẫn phải được kiểm tra bên trong mỗi Server Function.

### #491. Làm thế nào để xử lý kết nối cơ sở dữ liệu trong Edge Runtime?
**Mức độ:** `Senior`

Edge Runtime không hỗ trợ các Node.js APIs native như raw TCP socket, nên driver PostgreSQL hoặc MySQL cổ điển với connection pool liên tục không thể chạy ở đó. Thay vào đó, các cơ sở dữ liệu hoặc proxy truy cập qua HTTP thì hoạt động. Trong Next.js 16, lựa chọn đơn giản hơn thường là giữ route trên Node.js runtime mặc định với một driver có connection pool thông thường.

### #492. Làm thế nào để có Partial Prerendering trên một route trong Next.js 16?
**Mức độ:** `Senior`

Next.js 16 đã loại bỏ experimental.ppr, export segment experimental_ppr và cờ dynamicIO. PPR giờ đi kèm với cacheComponents: true. Nội dung đọc dữ liệu request hoặc I/O không được cache phải nằm trong một Suspense boundary, để shell tĩnh được prerender và các phần đó được stream vào lúc request.

### #493. Một dự án có hàm webpack tùy chỉnh trong next.config nâng cấp lên Next.js 16. next build sẽ làm gì?
**Mức độ:** `Senior`

Turbopack là bundler mặc định cho next dev và next build trong Next.js 16. Khi phát hiện cấu hình webpack tùy chỉnh, next build cố ý thất bại để tránh cấu hình sai một cách âm thầm. Có thể di chuyển cấu hình sang các tùy chọn turbopack ở cấp cao nhất, hoặc từ chối bằng cờ --webpack.

### #494. Khi bật Cache Components trong Next.js 16, làm thế nào để cache kết quả của một hàm dữ liệu async?
**Mức độ:** `Senior`

Với Cache Components, một fetch hay truy vấn database sẽ không được cache trừ khi nó chạy bên trong một phạm vi 'use cache'. Directive được đặt ở đầu một hàm async, một component hoặc cả file, và cache giá trị trả về. Cache key được tạo từ các đối số và từ các giá trị được bắt từ scope cha, nên mỗi tổ hợp đầu vào có một entry cache riêng. cacheLife quy định entry sống bao lâu và cacheTag gắn cho nó một tag để vô hiệu hóa theo yêu cầu. Các tùy chọn segment revalidate, dynamic và fetchCache được thay thế bằng mô hình này, còn cache() của React chỉ loại bỏ lời gọi trùng lặp trong cùng một request. Code được cache không thể đọc trực tiếp cookies() hay headers(): hãy đọc ở bên ngoài rồi truyền giá trị vào dưới dạng đối số.
