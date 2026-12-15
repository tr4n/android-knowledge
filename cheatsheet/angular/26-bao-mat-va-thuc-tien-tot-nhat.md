# 26. Bảo mật và thực tiễn tốt nhất

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#532** (`Senior`) — Tấn công XSS (Cross-Site Scripting) là gì?
- **#533** (`Senior`) — Angular tự động bảo vệ khỏi các cuộc tấn công XSS như thế nào?
- **#534** (`Senior`) — DomSanitizer trong Angular là gì?
- **#535** (`Senior`) — Angular áp dụng sanitization tự động trong các ngữ cảnh nào?
- **#536** (`Senior`) — Tấn công CSRF (Cross-Site Request Forgery) là gì?
- **#537** (`Senior`) — HttpClient bảo vệ khỏi các cuộc tấn công CSRF như thế nào?
- **#538** (`Senior`) — Sự khác biệt giữa bypassSecurityTrustHtml và bypassSecurityTrustUrl là gì?
- **#539** (`Senior`) — Khi nào sử dụng các phương thức bypassSecurityTrust* của DomSanitizer?
- **#540** (`Senior`) — Có giải pháp thay thế an toàn nào để hiển thị HTML động mà không cần bypassSecurityTrustHtml?
- **#541** (`Senior`) — Content Security Policy (CSP) là gì?
- **#542** (`Senior`) — Làm thế nào để cấu hình CSP tương thích với ứng dụng Angular?
- **#543** (`Senior`) — Cấu trúc của JSON Web Token (JWT) là gì?
- **#544** (`Senior`) — Lưu trữ JWT một cách an toàn ở đâu trong ứng dụng Angular?
- **#545** (`Senior`) — Làm thế nào để triển khai việc tự động thêm JWT vào yêu cầu HTTP với HttpInterceptor?
- **#546** (`Senior`) — Chiến lược được khuyến nghị để xử lý việc hết hạn JWT là gì?
- **#547** (`Senior`) — Làm thế nào để triển khai bảo vệ truy cập route?
- **#548** (`Senior`) — Làm thế nào để triển khai hệ thống RBAC (Role-Based Access Control) trong Angular?
- **#549** (`Senior`) — Tại sao xác thực phía máy chủ là cần thiết ngay cả khi có xác thực Angular phía client?
- **#550** (`Senior`) — Làm thế nào để phát hiện và khắc phục các lỗ hổng phụ thuộc trong dự án Angular?
- **#551** (`Senior`) — Phương pháp tốt nhất để bắt buộc sử dụng HTTPS trong ứng dụng Angular là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #532. Tấn công XSS (Cross-Site Scripting) là gì?
**Mức độ:** `Senior`

Tấn công XSS bao gồm việc tiêm mã JavaScript độc hại vào ứng dụng web để thực thi trong trình duyệt của người dùng. Kẻ tấn công khai thác các lỗ hổng xác thực để đánh cắp dữ liệu nhạy cảm (cookie, token) hoặc thao túng DOM. Angular tự động bảo vệ khỏi loại tấn công này thông qua sanitization nội dung được tiêm vào template.

### #533. Angular tự động bảo vệ khỏi các cuộc tấn công XSS như thế nào?
**Mức độ:** `Senior`

Angular tự động sanitize tất cả các giá trị được tiêm vào template thông qua interpolation hoặc property binding. DomSanitizer phân tích nội dung và loại bỏ mọi mã có khả năng gây hại trước khi hiển thị. Sự bảo vệ này được áp dụng theo mặc định mà không cần cấu hình bổ sung, đảm bảo HTML, URL và style không đáng tin cậy được làm sạch.

### #534. DomSanitizer trong Angular là gì?
**Mức độ:** `Senior`

DomSanitizer là một service của Angular dùng để làm sạch nội dung không đáng tin cậy trước khi tiêm vào DOM. Nó phân tích HTML, URL, style và script để phát hiện và loại bỏ các phần tử có khả năng gây hại. Service này cũng cung cấp các phương thức bypassSecurityTrust* để đánh dấu rõ ràng nội dung là an toàn khi nguồn đáng tin cậy và đã được xác minh.

### #535. Angular áp dụng sanitization tự động trong các ngữ cảnh nào?
**Mức độ:** `Senior`

Angular áp dụng sanitization trong quá trình interpolation và property binding trong template. Các ngữ cảnh được sanitize bao gồm HTML, URL (href, src), CSS style và resource. Mỗi ngữ cảnh có quy tắc sanitization riêng được điều chỉnh theo các rủi ro cụ thể. Text content và các thuộc tính tiêu chuẩn cũng được bảo vệ khỏi việc tiêm mã độc hại.

### #536. Tấn công CSRF (Cross-Site Request Forgery) là gì?
**Mức độ:** `Senior`

Tấn công CSRF buộc người dùng đã xác thực thực hiện các hành động không mong muốn trên ứng dụng web mà họ đang đăng nhập. Kẻ tấn công khai thác phiên hoạt động của người dùng để gửi các yêu cầu độc hại mà không có sự đồng ý của họ. Bảo vệ CSRF sử dụng các token duy nhất và không thể đoán trước để xác thực rằng mỗi yêu cầu đến từ ứng dụng hợp pháp chứ không phải từ một trang web bên thứ ba độc hại.

### #537. HttpClient bảo vệ khỏi các cuộc tấn công CSRF như thế nào?
**Mức độ:** `Senior`

HttpClient tự động đọc token CSRF từ một cookie (mặc định XSRF-TOKEN) và thêm nó vào HTTP header (mặc định X-XSRF-TOKEN) cho tất cả các yêu cầu mutating (POST, PUT, DELETE). Máy chủ xác thực rằng token trong header khớp với cookie, chứng minh yêu cầu đến từ ứng dụng hợp pháp. Bảo vệ này được kích hoạt mặc định và có thể cấu hình qua HttpClientXsrfModule.

### #538. Sự khác biệt giữa bypassSecurityTrustHtml và bypassSecurityTrustUrl là gì?
**Mức độ:** `Senior`

bypassSecurityTrustHtml đánh dấu nội dung HTML là an toàn để tiêm vào DOM thông qua innerHTML hoặc directive, trong khi bypassSecurityTrustUrl đánh dấu URL là an toàn cho các thuộc tính điều hướng như href hoặc src. Mỗi phương thức tương ứng với một ngữ cảnh bảo mật cụ thể và chỉ nên được sử dụng khi nguồn dữ liệu hoàn toàn đáng tin cậy và được ứng dụng kiểm soát.

### #539. Khi nào sử dụng các phương thức bypassSecurityTrust* của DomSanitizer?
**Mức độ:** `Senior`

Các phương thức này chỉ nên được sử dụng khi nội dung đến từ nguồn hoàn toàn đáng tin cậy được ứng dụng kiểm soát, chẳng hạn như CMS nội bộ hoặc dữ liệu được tạo ở phía máy chủ sau khi xác thực. Chúng vô hiệu hóa bảo vệ của Angular và đẩy ứng dụng vào các rủi ro XSS nếu nội dung bị xâm phạm. Tốt hơn nên khám phá các giải pháp thay thế an toàn như tái cấu trúc dữ liệu hoặc sử dụng các component Angular native.

### #540. Có giải pháp thay thế an toàn nào để hiển thị HTML động mà không cần bypassSecurityTrustHtml?
**Mức độ:** `Senior`

Tái cấu trúc dữ liệu bằng cách sử dụng các thuộc tính Angular native và các component chuyên dụng là cách tiếp cận an toàn nhất. Ví dụ, chuyển đổi HTML thành các đối tượng JSON chứa văn bản, style và cấu trúc, sau đó sử dụng property binding và directive Angular để render. Phương pháp này hoàn toàn tránh việc tiêm HTML thô đồng thời cho phép hiển thị động và duy trì bảo vệ XSS của Angular.

### #541. Content Security Policy (CSP) là gì?
**Mức độ:** `Senior`

Content Security Policy là một HTTP header xác định các nguồn được phép tải tài nguyên (script, style, hình ảnh, font). Nó thêm một lớp bảo vệ chống lại XSS bằng cách ngăn chặn việc thực thi script inline và tải tài nguyên từ các tên miền chưa được phê duyệt. Một CSP nghiêm ngặt giảm đáng kể bề mặt tấn công ngay cả khi có lỗ hổng XSS trong ứng dụng.

### #542. Làm thế nào để cấu hình CSP tương thích với ứng dụng Angular?
**Mức độ:** `Senior`

Đối với CSP nghiêm ngặt với Angular, script và style phải được ủy quyền bằng nonce hoặc hash được tạo động bởi máy chủ. Angular CLI hỗ trợ tạo CSP thông qua cấu hình máy chủ web (nginx, Apache). Tránh unsafe-inline và unsafe-eval, ưu tiên script-src 'nonce-{random}' và xác định các nguồn rõ ràng cho font, hình ảnh và API bên ngoài. Môi trường phát triển yêu cầu CSP cho phép hơn so với production.

### #543. Cấu trúc của JSON Web Token (JWT) là gì?
**Mức độ:** `Senior`

Một JWT bao gồm ba phần được phân tách bằng dấu chấm: header (thuật toán và loại), payload (claim và dữ liệu người dùng) và signature (xác minh tính toàn vẹn). Ba phần này được mã hóa Base64URL. Header và payload có thể đọc được mà không cần giải mã, vì vậy không nên lưu trữ dữ liệu nhạy cảm ở đó. Signature đảm bảo token không bị sửa đổi và xác thực tính xác thực của nó.

### #544. Lưu trữ JWT một cách an toàn ở đâu trong ứng dụng Angular?
**Mức độ:** `Senior`

Lưu trữ an toàn nhất là bộ nhớ ứng dụng (biến JavaScript) hoặc sessionStorage để tránh tồn tại giữa các phiên. LocalStorage làm cho token bị các cuộc tấn công XSS dai dẳng. Các cookie HttpOnly và Secure cung cấp bảo vệ tốt nhưng yêu cầu một kiến trúc backend phù hợp. Đối với các ứng dụng nhạy cảm, kết hợp access token ngắn hạn trong bộ nhớ với refresh token trong HttpOnly cookie là phương pháp tốt nhất.

### #545. Làm thế nào để triển khai việc tự động thêm JWT vào yêu cầu HTTP với HttpInterceptor?
**Mức độ:** `Senior`

Tạo một HttpInterceptor sao chép mỗi yêu cầu gửi đi và thêm header Authorization với token Bearer. Interceptor lấy JWT từ service xác thực và đính kèm nó chỉ vào các yêu cầu dành cho API backend (xác minh URL). Cách tiếp cận này tập trung quản lý token và tránh trùng lặp mã. Nó cũng phải xử lý lỗi 401 để kích hoạt làm mới token hoặc đăng xuất.

### #546. Chiến lược được khuyến nghị để xử lý việc hết hạn JWT là gì?
**Mức độ:** `Senior`

Sử dụng hai token: access token ngắn hạn (15 phút) cho các yêu cầu API và refresh token dài hạn (7 ngày) được lưu trữ an toàn. Khi access token hết hạn, ứng dụng sử dụng refresh token để lấy một cái mới mà không cần yêu cầu lại thông tin đăng nhập. Cách tiếp cận này hạn chế phơi nhiễm trong trường hợp access token bị đánh cắp đồng thời duy trì trải nghiệm người dùng mượt mà. Một interceptor có thể tự động xử lý refresh trên các lỗi 401.

### #547. Làm thế nào để triển khai bảo vệ truy cập route?
**Mức độ:** `Senior`

Tạo một guard triển khai CanActivate và kiểm tra trạng thái xác thực trong phương thức canActivate. Guard tiêm service xác thực, xác minh tính hợp lệ của JWT token và trả về true để cho phép truy cập hoặc chuyển hướng đến trang đăng nhập bằng cách trả về false. Guard sau đó được gắn vào các route được bảo vệ trong cấu hình router. Đối với authorization, guard cũng có thể kiểm tra vai trò hoặc quyền của người dùng.

### #548. Làm thế nào để triển khai hệ thống RBAC (Role-Based Access Control) trong Angular?
**Mức độ:** `Senior`

Lưu trữ vai trò người dùng trong JWT payload và trích xuất chúng ở phía client sau khi xác thực. Tạo các guard tùy chỉnh xác minh các vai trò cần thiết cho mỗi route và directive cấu trúc để hiển thị/ẩn các phần tử dựa trên quyền. Triển khai một service quyền tập trung phơi bày các phương thức như hasRole() hoặc canAccess(). Xác thực phía máy chủ vẫn cần thiết vì client có thể bị thao túng.

### #549. Tại sao xác thực phía máy chủ là cần thiết ngay cả khi có xác thực Angular phía client?
**Mức độ:** `Senior`

Xác thực phía client có thể bị bỏ qua bằng các công cụ phát triển, yêu cầu HTTP trực tiếp hoặc script độc hại. Kẻ tấn công có thể vô hiệu hóa JavaScript, sửa đổi mã nguồn hoặc gửi yêu cầu từ Postman bỏ qua hoàn toàn giao diện Angular. Xác thực máy chủ là rào cản đáng tin cậy duy nhất để bảo vệ dữ liệu và logic nghiệp vụ. Xác thực client cải thiện UX nhưng không bao giờ nên được coi là một biện pháp bảo mật.

### #550. Làm thế nào để phát hiện và khắc phục các lỗ hổng phụ thuộc trong dự án Angular?
**Mức độ:** `Senior`

Sử dụng npm audit để quét các phụ thuộc và xác định các lỗ hổng đã biết. Lệnh npm audit fix cố gắng tự động sửa chữa bằng cách cập nhật lên các phiên bản đã vá. Đối với các lỗ hổng nghiêm trọng không có bản sửa lỗi tự động, hãy phân tích các giải pháp thay thế hoặc bắt buộc một phiên bản cụ thể. Tích hợp npm audit vào CI/CD để chặn các triển khai có lỗ hổng nghiêm trọng. Các công cụ như Snyk hoặc Dependabot tự động hóa việc giám sát và các pull request cập nhật.

### #551. Phương pháp tốt nhất để bắt buộc sử dụng HTTPS trong ứng dụng Angular là gì?
**Mức độ:** `Senior`

Cấu hình máy chủ web để tự động chuyển hướng HTTP sang HTTPS và kích hoạt HSTS (HTTP Strict Transport Security) buộc trình duyệt sử dụng HTTPS. Trong Angular, cấu hình môi trường production chỉ sử dụng URL HTTPS và phát hiện các kết nối không an toàn. Sử dụng interceptor để chặn các yêu cầu HTTP trong production. HSTS header với thời lượng dài ngăn chặn các cuộc tấn công man-in-the-middle ngay cả ở lần truy cập đầu tiên sau khi caching.
