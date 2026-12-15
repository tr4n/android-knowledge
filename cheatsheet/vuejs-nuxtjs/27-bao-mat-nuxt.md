# 27. Bảo mật Nuxt

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#530** (`Senior`) — Module Nuxt Security là gì?
- **#531** (`Senior`) — Directive CSP mặc định cho script-src trong Nuxt Security là gì?
- **#532** (`Senior`) — Nonce trong ngữ cảnh Content Security Policy là gì?
- **#533** (`Senior`) — HTTP header nào bảo vệ chống lại các cuộc tấn công clickjacking?
- **#534** (`Senior`) — Sự khác biệt giữa SSR và SSG đối với Content Security Policy trong Nuxt Security là gì?
- **#535** (`Senior`) — Header X-Content-Type-Options: nosniff làm gì?
- **#536** (`Senior`) — CSRF là gì và Nuxt Security xử lý nó như thế nào?
- **#537** (`Senior`) — Làm thế nào để bật rate limiting trong Nuxt Security?
- **#538** (`Senior`) — Làm thế nào để cấu hình CSP theo từng route với routeRules?
- **#539** (`Senior`) — Sự khác biệt giữa 'strict-dynamic' và 'unsafe-inline' trong CSP là gì?
- **#540** (`Senior`) — Làm thế nào để loại trừ một route cụ thể khỏi bảo vệ CSRF?
- **#541** (`Senior`) — Middleware nào giới hạn kích thước request trong Nuxt Security?
- **#542** (`Senior`) — Làm thế nào để sử dụng composable useCsrf() trong một request API?
- **#543** (`Senior`) — Middleware XSS Validator trong Nuxt Security làm gì?
- **#544** (`Senior`) — Tại sao 'nonce-{{nonce}}' không hoạt động ở chế độ SSG (Static Site Generation)?
- **#545** (`Senior`) — Làm thế nào để cấu hình Strict Transport Security (HSTS) trong Nuxt Security?
- **#546** (`Senior`) — Chiến lược được khuyến nghị cho CSP ở chế độ SSG với hashScripts là gì?
- **#547** (`Senior`) — Làm thế nào để xử lý các script bên ngoài với một CSP nghiêm ngặt sử dụng 'strict-dynamic'?
- **#548** (`Senior`) — Sự khác biệt giữa CORS và CSRF về mặt bảo vệ là gì?
- **#549** (`Senior`) — Làm thế nào để cấu hình header Permissions-Policy trong Nuxt Security?

---

## Câu hỏi & Câu trả lời nhanh

### #530. Module Nuxt Security là gì?
**Mức độ:** `Senior`

Nuxt Security là một module chính thức tự động cấu hình ứng dụng Nuxt 3 để tuân theo các mẫu bảo mật OWASP bằng cách sử dụng HTTP Headers và Middleware. Nó bao gồm các tính năng như CSP (Content Security Policy), rate limiting, kiểm tra XSS, bảo vệ CSRF và cấu hình security header. Module áp dụng các giá trị mặc định an toàn đồng thời cho phép tùy chỉnh chi tiết theo từng route thông qua routeRules.

### #531. Directive CSP mặc định cho script-src trong Nuxt Security là gì?
**Mức độ:** `Senior`

Directive script-src mặc định sử dụng 'self' (script cùng origin), https: (script HTTPS), 'unsafe-inline' (script inline), 'strict-dynamic' (cấp quyền động cho script) và 'nonce-{{nonce}}' (nonce cho script inline trong SSR). Sự kết hợp này cân bằng giữa bảo mật và khả năng tương thích, mặc dù 'strict-dynamic' được khuyến nghị để bảo mật nghiêm ngặt trong production.

### #532. Nonce trong ngữ cảnh Content Security Policy là gì?
**Mức độ:** `Senior`

Nonce (number used once) là một token ngẫu nhiên duy nhất được tạo phía server cho mỗi request và được đưa vào cả header CSP lẫn các thẻ script inline. Nó chỉ cho phép các script inline có nonce cụ thể này, qua đó chặn các script bị tiêm bởi XSS vốn không có nonce đúng. Trong Nuxt Security, nonce được bật mặc định ở SSR với security.nonce: true và placeholder 'nonce-{{nonce}}' trong script-src.

### #533. HTTP header nào bảo vệ chống lại các cuộc tấn công clickjacking?
**Mức độ:** `Senior`

Header X-Frame-Options bảo vệ chống clickjacking bằng cách kiểm soát liệu trang có thể được hiển thị trong một iframe hay không. Nuxt Security mặc định đặt X-Frame-Options: SAMEORIGIN, chỉ cho phép hiển thị trong các iframe cùng origin. Các giá trị có thể là DENY (không iframe), SAMEORIGIN (chỉ cùng origin) hoặc ALLOW-FROM (origin cụ thể). Directive CSP frame-ancestors cung cấp khả năng bảo vệ tương tự nhưng hiện đại và linh hoạt hơn.

### #534. Sự khác biệt giữa SSR và SSG đối với Content Security Policy trong Nuxt Security là gì?
**Mức độ:** `Senior`

Trong SSR, nonce có thể được tạo động cho mỗi request bằng 'nonce-{{nonce}}', cho phép cấp quyền cho các script inline được tạo phía server. Trong SSG, nonce không hoạt động vì các trang là tĩnh. Thay vào đó, Nuxt Security dùng hashScripts: true để tính các hash SHA-256 của script inline và đưa chúng vào một meta tag CSP. Các script bên ngoài phải được whitelist theo URL đầy đủ hoặc domain tin cậy.

### #535. Header X-Content-Type-Options: nosniff làm gì?
**Mức độ:** `Senior`

Header X-Content-Type-Options: nosniff ngăn trình duyệt đoán MIME type của một file (MIME sniffing) và buộc sử dụng nghiêm ngặt Content-Type do server khai báo. Điều này bảo vệ chống lại các cuộc tấn công trong đó một file độc hại (ví dụ image.jpg chứa JavaScript) sẽ bị thực thi như một script nếu trình duyệt đoán sai kiểu của nó. Nuxt Security bật header này theo mặc định với xContentTypeOptions: 'nosniff'.

### #536. CSRF là gì và Nuxt Security xử lý nó như thế nào?
**Mức độ:** `Senior`

CSRF (Cross-Site Request Forgery) là một cuộc tấn công trong đó một trang web độc hại buộc người dùng thực hiện các hành động không mong muốn trên một trang web mà họ đã xác thực. Nuxt Security tích hợp nuxt-csurf, tạo ra một token CSRF được lưu trong cookie và cung cấp composable useCsrf() để lấy token. Token này phải được đưa vào header của các request POST/PUT/DELETE. Cấu hình cho phép định nghĩa methodsToProtect và excludedUrls để tùy chỉnh bảo vệ.

### #537. Làm thế nào để bật rate limiting trong Nuxt Security?
**Mức độ:** `Senior`

Rate limiting được bật theo mặc định với tokensPerInterval: 150 request mỗi interval: 300000ms (5 phút). Việc cấu hình được thực hiện qua security.rateLimiter trong nuxt.config với các tùy chọn tokensPerInterval (số lượng request), interval (khoảng thời gian tính bằng ms), headers (hiển thị thông tin trong header), driver (backend lưu trữ như lruCache) và throwError (ném lỗi hoặc trả về object). Có thể cấu hình hạn mức khác nhau cho từng route bằng routeRules.

### #538. Làm thế nào để cấu hình CSP theo từng route với routeRules?
**Mức độ:** `Senior`

Cấu hình CSP theo từng route được thực hiện qua routeRules trong nuxt.config bằng cách sử dụng khóa security.headers.contentSecurityPolicy. Mỗi route có thể có các directive CSP riêng áp dụng cho path đó và các route con của nó. Các quy tắc lồng nhau được giải quyết theo cách thay thế, cho phép tinh chỉnh bảo mật cho từng phần của ứng dụng. Ví dụ, cho phép img-src 'self' trên toàn cục nhưng thêm https: cho một số route nhất định.

### #539. Sự khác biệt giữa 'strict-dynamic' và 'unsafe-inline' trong CSP là gì?
**Mức độ:** `Senior`

'strict-dynamic' cho phép các script được ủy quyền (bằng nonce hoặc hash) tải động các script khác trong khi bỏ qua các whitelist tên miền, cung cấp bảo mật nghiêm ngặt. 'unsafe-inline' cho phép tất cả các script inline không hạn chế, điều này nguy hiểm vì nó cho phép thực thi các script bị tiêm qua XSS. Khi có nonce hoặc hash, 'unsafe-inline' bị các trình duyệt hiện đại bỏ qua. Nuxt Security khuyến nghị dùng 'strict-dynamic' + nonce cho SSR và vô hiệu hóa 'unsafe-inline'.

### #540. Làm thế nào để loại trừ một route cụ thể khỏi bảo vệ CSRF?
**Mức độ:** `Senior`

Để loại trừ một route khỏi bảo vệ CSRF, hãy cấu hình routeRules trong nuxt.config với csurf: false cho path cụ thể. Điều này vô hiệu hóa hoàn toàn việc xác minh token CSRF cho route đó. Cách tiếp cận này hữu ích cho các endpoint công khai hoặc webhook của bên thứ ba không thể đính kèm token CSRF. Ngoài ra, có thể dùng excludedUrls trong cấu hình security.csrf để loại trừ nhiều route.

### #541. Middleware nào giới hạn kích thước request trong Nuxt Security?
**Mức độ:** `Senior`

Middleware requestSizeLimiter giới hạn kích thước request với hai tùy chọn: maxRequestSizeInBytes (mặc định: 2000000 bytes tức 2MB) cho các request thông thường, và maxUploadFileRequestInBytes (mặc định: 8000000 bytes tức 8MB) cho việc upload file. Tham số throwError: true tự động ném ra một lỗi Nuxt nếu vượt quá giới hạn. Middleware này bảo vệ chống lại các cuộc tấn công DoS thông qua việc upload file lớn và các request JSON khổng lồ.

### #542. Làm thế nào để sử dụng composable useCsrf() trong một request API?
**Mức độ:** `Senior`

Composable useCsrf() trả về một object chứa token CSRF thông qua thuộc tính csrf. Bạn cần lấy token này và đưa nó vào headers của request với khóa 'csrf-token'. Ví dụ, trong $fetch hoặc useFetch, thêm headers: { 'csrf-token': csrf } vào các tùy chọn. Đối với tRPC, tích hợp token vào httpBatchLink. Token được tự động kiểm tra ở phía server bởi middleware CSRF cho các phương thức POST, PUT, DELETE.

### #543. Middleware XSS Validator trong Nuxt Security làm gì?
**Mức độ:** `Senior`

Middleware xssValidator phân tích các tham số của request (query params, body, route params) để phát hiện các mẫu tấn công XSS như thẻ script, thuộc tính JavaScript, hoặc các mã hóa đáng ngờ. Nếu phát hiện một mối đe dọa và throwError: true (mặc định), nó tự động ném ra một lỗi 400. Middleware này bổ sung cho bảo vệ CSP bằng cách kiểm tra đầu vào ở phía server trước khi xử lý, cung cấp phòng thủ theo chiều sâu chống lại các cuộc tấn công XSS.

### #544. Tại sao 'nonce-{{nonce}}' không hoạt động ở chế độ SSG (Static Site Generation)?
**Mức độ:** `Senior`

Trong SSG, các trang được tạo trước tại build time và phục vụ dưới dạng file tĩnh, vì vậy không có server nào để tạo một nonce duy nhất cho mỗi request. Placeholder {{nonce}} không thể được thay thế động. Giải pháp là sử dụng ssg.hashScripts: true, công cụ này tính toán các hash SHA-256 của các script inline tại build time và đưa chúng vào một CSP meta tag. Các script bên ngoài phải được đưa vào whitelist theo URL đầy đủ hoặc domain đáng tin cậy thay vì sử dụng nonce.

### #545. Làm thế nào để cấu hình Strict Transport Security (HSTS) trong Nuxt Security?
**Mức độ:** `Senior`

HSTS được cấu hình thông qua security.headers.strictTransportSecurity với object { maxAge, includeSubdomains, preload }. Mặc định, maxAge: 15552000 (180 ngày) và includeSubdomains: true. Header này buộc trình duyệt luôn sử dụng HTTPS để truy cập trang. Tham số preload: true cho phép gửi domain vào preload list của các trình duyệt để được bảo vệ ngay từ lần truy cập đầu tiên. HSTS bảo vệ chống lại các cuộc tấn công man-in-the-middle bằng cách ngăn chặn việc downgrade xuống HTTP.

### #546. Chiến lược được khuyến nghị cho CSP ở chế độ SSG với hashScripts là gì?
**Mức độ:** `Senior`

Trong SSG với hashScripts: true, Nuxt Security tự động tính toán các hash SHA-256 của tất cả các script inline được tạo ra lúc build và đưa chúng vào một CSP meta tag trong head HTML. Đối với các script bên ngoài, chúng phải được đưa vào whitelist bằng URL đầy đủ (https://domain.com/script.js), bằng domain tin cậy (https://trusted-domain.com), hoặc bằng hash toàn vẹn SRI (sha384-...). Tránh 'unsafe-inline' vì nó sẽ vô hiệu hóa các hash. Chiến lược này cung cấp sự bảo vệ nghiêm ngặt mà không cần server động.

### #547. Làm thế nào để xử lý các script bên ngoài với một CSP nghiêm ngặt sử dụng 'strict-dynamic'?
**Mức độ:** `Senior`

Với 'strict-dynamic', chỉ các script được ủy quyền bằng nonce hoặc hash mới có thể tải động các script khác, và whitelist domain bị bỏ qua. Đối với các script bên ngoài, có ba cách tiếp cận: 1) Tải script với thuộc tính nonce khớp với nonce SSR, 2) Tính hash SRI của script và thêm vào script-src, 3) Để một script có nonce tải động script bên ngoài (sẽ được tự động cho phép). 'strict-dynamic' mang lại sự bảo vệ XSS tốt nhất trong khi vẫn giữ được tính linh hoạt.

### #548. Sự khác biệt giữa CORS và CSRF về mặt bảo vệ là gì?
**Mức độ:** `Senior`

CORS (Cross-Origin Resource Sharing) kiểm soát những origin nào có thể truy cập tài nguyên server qua các yêu cầu cross-origin, được cấu hình với corsHandler (origin, methods). Nó bảo vệ tài nguyên server khỏi truy cập trái phép từ các domain khác. CSRF (Cross-Site Request Forgery) bảo vệ chống lại các yêu cầu giả mạo, trong đó một trang web độc hại buộc người dùng thực hiện các hành động không mong muốn trên một trang web mà họ đã xác thực, thông qua một CSRF token. CORS quản lý truy cập cross-origin, CSRF xác thực ý định của người dùng.

### #549. Làm thế nào để cấu hình header Permissions-Policy trong Nuxt Security?
**Mức độ:** `Senior`

Header Permissions-Policy được cấu hình qua security.headers.permissionsPolicy với một object trong đó mỗi key là một feature (camera, microphone, geolocation, v.v.) và giá trị là một mảng các origin được phép. Theo mặc định, Nuxt Security vô hiệu hóa một số feature bằng các mảng rỗng (camera: [], microphone: [], geolocation: []). Để cho phép, dùng ['self'] cho cùng origin, ['*'] cho tất cả, hoặc ['https://trusted-domain.com'] cho các domain cụ thể. Header này kiểm soát quyền truy cập vào các API của trình duyệt.
