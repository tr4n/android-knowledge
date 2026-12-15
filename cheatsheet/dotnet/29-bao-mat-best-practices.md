# 29. Bảo mật & Best Practices

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#581** (`Senior`) — SQL injection là gì và lỗ hổng này ảnh hưởng đến bảo mật ứng dụng web như thế nào?
- **#582** (`Senior`) — Cross-Site Scripting (XSS) là gì và các loại chính của nó là gì?
- **#583** (`Senior`) — Tấn công CSRF (Cross-Site Request Forgery) là gì và làm thế nào để ngăn chặn nó trong ASP.NET Core?
- **#584** (`Senior`) — Ba kiểm soát bảo mật chính trong OWASP Top 10 là gì?
- **#585** (`Senior`) — Sự khác biệt giữa xác thực và phân quyền trong .NET là gì?
- **#586** (`Senior`) — HTTPS là gì và tại sao nó lại quan trọng đối với bảo mật ứng dụng web?
- **#587** (`Senior`) — Cross-Origin Resource Sharing (CORS) là gì và cách cấu hình nó trong ASP.NET Core?
- **#588** (`Senior`) — Clickjacking là gì và cách ngăn chặn nó trong ASP.NET Core?
- **#589** (`Senior`) — Lợi ích chính của việc sử dụng Data Protection API (DPAPI) trong ASP.NET Core để mã hóa dữ liệu nhạy cảm là gì?
- **#590** (`Senior`) — ASP.NET Core bảo vệ chống lại các cuộc tấn công buffer overflow và lỗ hổng giải tuần tự hóa như thế nào?
- **#591** (`Senior`) — Vai trò của User Secrets trong ASP.NET Core là gì và khi nào nên dùng nó?
- **#592** (`Senior`) — Làm thế nào để áp dụng rate limiting trong ASP.NET Core nhằm ngăn chặn tấn công brute force và lạm dụng?
- **#593** (`Senior`) — Đâu là thực hành tốt nhất để lưu trữ mật khẩu trong cơ sở dữ liệu trong một ứng dụng ASP.NET Core?
- **#594** (`Senior`) — Xác thực dữ liệu phía server là gì và tại sao nó lại thiết yếu trong ASP.NET Core?
- **#595** (`Senior`) — Vai trò của các HTTP security header trong ASP.NET Core là gì và những header nào là thiết yếu?
- **#596** (`Senior`) — Làm thế nào để cấu hình và sử dụng xác thực JWT (JSON Web Tokens) một cách an toàn trong ASP.NET Core?
- **#597** (`Senior`) — Cách tiếp cận tốt nhất để xử lý lỗi trong môi trường production của ASP.NET Core mà không để lộ thông tin nhạy cảm là gì?
- **#598** (`Senior`) — Làm thế nào để ngăn chặn các lỗ hổng deserialization khi sử dụng Entity Framework Core?
- **#599** (`Senior`) — Những lợi ích và trường hợp sử dụng của Azure Key Vault cho việc quản lý secrets trong production là gì?
- **#600** (`Senior`) — Làm thế nào để triển khai quản lý vòng đời secrets và xoay khóa trong ASP.NET Core?
- **#601** (`Senior`) — Content Security Policy (CSP) là gì và cách cấu hình nó trong ASP.NET Core để ngăn chặn tấn công XSS?
- **#602** (`Senior`) — Làm thế nào để kiểm toán và giám sát bảo mật của một ứng dụng ASP.NET Core trong môi trường production?
- **#603** (`Senior`) — Các nguyên tắc của secure coding là gì và làm thế nào để áp dụng chúng trong một ứng dụng ASP.NET Core?
- **#604** (`Senior`) — Làm thế nào để thiết kế một kiến trúc bảo mật cho ứng dụng ASP.NET Core multi-tenant với cô lập dữ liệu?

---

## Câu hỏi & Câu trả lời nhanh

### #581. SQL injection là gì và lỗ hổng này ảnh hưởng đến bảo mật ứng dụng web như thế nào?
**Mức độ:** `Senior`

SQL injection là một cuộc tấn công trong đó mã SQL độc hại được chèn vào các đầu vào của ứng dụng để thao túng các truy vấn cơ sở dữ liệu. Nó cho phép truy cập, sửa đổi hoặc xóa dữ liệu trái phép. Trong ASP.NET Core, việc sử dụng truy vấn có tham số hoặc Entity Framework giúp bảo vệ khỏi mối đe dọa nghiêm trọng này trong OWASP Top 10.

### #582. Cross-Site Scripting (XSS) là gì và các loại chính của nó là gì?
**Mức độ:** `Senior`

XSS là một lỗ hổng cho phép kẻ tấn công chèn mã JavaScript độc hại vào các trang web. Ba loại chính là: stored XSS (dữ liệu lâu dài), reflected XSS (dữ liệu tạm thời) và DOM-based XSS (thao túng phía client). Trong ASP.NET Core, việc mã hóa đầu ra và sử dụng Content Security Policy giúp ngăn chặn các cuộc tấn công này.

### #583. Tấn công CSRF (Cross-Site Request Forgery) là gì và làm thế nào để ngăn chặn nó trong ASP.NET Core?
**Mức độ:** `Senior`

CSRF là một cuộc tấn công trong đó người dùng đã xác thực bị lừa thực hiện các hành động không mong muốn trên một trang web. Kẻ tấn công buộc trình duyệt gửi các yêu cầu đã xác thực đến trang đích. ASP.NET Core ngăn chặn CSRF bằng token anti-forgery (AntiForgeryToken), bằng cách xác thực header origin và Referer, và sử dụng cookies SameSite.

### #584. Ba kiểm soát bảo mật chính trong OWASP Top 10 là gì?
**Mức độ:** `Senior`

Top 3 của OWASP 2021 bao gồm: injection (SQL, OS, biểu thức), lỗi xác thực và lỗi kiểm soát truy cập. Những lỗ hổng này rất nghiêm trọng vì chúng cho phép truy cập trái phép vào dữ liệu và hệ thống. Việc triển khai xác thực đầu vào-đầu ra, sử dụng các cơ chế xác thực mạnh mẽ và áp dụng nguyên tắc đặc quyền tối thiểu giúp giảm thiểu các rủi ro này.

### #585. Sự khác biệt giữa xác thực và phân quyền trong .NET là gì?
**Mức độ:** `Senior`

Xác thực là quá trình xác minh danh tính của người dùng (họ là ai), trong khi phân quyền xác định những gì họ có thể làm (quyền hạn của họ). Trong ASP.NET Core, xác thực sử dụng schemes (cookies, JWT, OpenID) và phân quyền sử dụng policies dựa trên claims, roles hoặc tài nguyên. Hai lớp này độc lập với nhau và thiết yếu cho bảo mật.

### #586. HTTPS là gì và tại sao nó lại quan trọng đối với bảo mật ứng dụng web?
**Mức độ:** `Senior`

HTTPS (HTTP Secure) là một giao thức mã hóa dữ liệu khi truyền giữa máy khách và máy chủ thông qua TLS/SSL. Nó bảo vệ chống lại việc chặn bắt, man-in-the-middle và can thiệp dữ liệu. Trong ASP.NET Core, việc bắt buộc HTTPS (Redirect HTTPS middleware), xác thực chứng chỉ và sử dụng security headers (HSTS) giúp ngăn chặn các cuộc tấn công mạng.

### #587. Cross-Origin Resource Sharing (CORS) là gì và cách cấu hình nó trong ASP.NET Core?
**Mức độ:** `Senior`

CORS là một cơ chế cho phép trình duyệt ủy quyền các yêu cầu cross-origin được kiểm soát. Theo mặc định, trình duyệt chặn các yêu cầu cross-origin vì lý do bảo mật. Trong ASP.NET Core, việc cấu hình CORS qua AddCors và UseCors middleware cho phép xác định các origin được phép, các phương thức HTTP, header và credentials. Cấu hình hạn chế giúp giảm thiểu rủi ro.

### #588. Clickjacking là gì và cách ngăn chặn nó trong ASP.NET Core?
**Mức độ:** `Senior`

Clickjacking là một cuộc tấn công trong đó kẻ tấn công ẩn một trang web hợp pháp bên dưới một phần tử vô hình và đánh lừa người dùng nhấp vào các phần tử bị ẩn. Trong ASP.NET Core, việc sử dụng header X-Frame-Options (DENY hoặc SAMEORIGIN) ngăn chặn việc đóng khung trang. Thêm Content Security Policy với frame-ancestors giúp tăng cường khả năng bảo vệ này.

### #589. Lợi ích chính của việc sử dụng Data Protection API (DPAPI) trong ASP.NET Core để mã hóa dữ liệu nhạy cảm là gì?
**Mức độ:** `Senior`

DPAPI cung cấp khả năng mã hóa đơn giản và an toàn cho dữ liệu nhạy cảm mà không cần quản lý khóa trực tiếp. Nó sử dụng khóa của hệ điều hành và dữ liệu ngữ cảnh để dẫn xuất khóa. Trong ASP.NET Core, IDataProtectionProvider cho phép mã hóa/giải mã dễ dàng. Một lợi ích lớn: xoay khóa tự động và cô lập theo từng ứng dụng, lý tưởng cho dữ liệu tạm thời hoặc dữ liệu session.

### #590. ASP.NET Core bảo vệ chống lại các cuộc tấn công buffer overflow và lỗ hổng giải tuần tự hóa như thế nào?
**Mức độ:** `Senior`

ASP.NET Core sử dụng một môi trường thực thi được quản lý (CLR) giúp ngăn chặn buffer overflow thông qua việc kiểm tra giới hạn mảng và quản lý bộ nhớ tự động. Đối với tuần tự hóa, hãy tránh các định dạng không an toàn (BinaryFormatter, LosFormatter) và sử dụng JSON hoặc XML với xác thực nghiêm ngặt. Entity Framework và model binder thực thi việc xác thực kiểu dữ liệu, hạn chế việc chèn mã. Việc áp dụng JsonSerializerOptions.PropertyNamingPolicy và AllowedTypes giúp tăng cường bảo mật.

### #591. Vai trò của User Secrets trong ASP.NET Core là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

User Secrets là công cụ để lưu trữ dữ liệu nhạy cảm (API key, connection string) trong quá trình phát triển cục bộ, bên ngoài mã nguồn và appsettings.json. Nó dùng một file JSON được lưu bên ngoài thư mục dự án (UserSecretsId trong .csproj). Đây là một thực hành phát triển tuyệt vời để tránh commit các secret. Trong môi trường production, hãy dùng Azure Key Vault thay vì User Secrets.

### #592. Làm thế nào để áp dụng rate limiting trong ASP.NET Core nhằm ngăn chặn tấn công brute force và lạm dụng?
**Mức độ:** `Senior`

Rate limiting giới hạn số lượng request trên mỗi người dùng hoặc IP trong một khoảng thời gian nhất định. Trong ASP.NET Core, hãy dùng middleware như AspNetCoreRateLimit hoặc triển khai một hệ thống dựa trên khóa phân tán (Redis) để giới hạn theo người dùng, endpoint hoặc IP. Kết hợp với các HTTP header (Retry-After) và mã trạng thái (429 Too Many Requests). Rate limiting bảo vệ chống lại các cuộc tấn công brute force và DDoS.

### #593. Đâu là thực hành tốt nhất để lưu trữ mật khẩu trong cơ sở dữ liệu trong một ứng dụng ASP.NET Core?
**Mức độ:** `Senior`

Hãy dùng một thuật toán hashing phù hợp như Argon2, bcrypt hoặc PBKDF2 (không dùng MD5 hay SHA1). Trong ASP.NET Core, hãy dùng PasswordHasher của Identity Framework, vốn dùng PBKDF2 theo mặc định và hỗ trợ Argon2 thông qua extension. Thêm một salt duy nhất cho mỗi người dùng và áp dụng nhiều vòng lặp để làm chậm các cuộc tấn công brute force. Không bao giờ lưu mật khẩu dưới dạng văn bản thuần hoặc đã mã hóa.

### #594. Xác thực dữ liệu phía server là gì và tại sao nó lại thiết yếu trong ASP.NET Core?
**Mức độ:** `Senior`

Xác thực phía server kiểm tra rằng dữ liệu nhận được tuân thủ các quy tắc nghiệp vụ trước khi xử lý. Nó thiết yếu vì xác thực phía client có thể bị vượt qua. Trong ASP.NET Core, hãy dùng Data Annotations (Required, Range, RegularExpression) trên các model và triển khai IValidatableObject cho các xác thực phức tạp. Model binding tự động xác thực và điền vào ModelState. Luôn kiểm tra ModelState.IsValid trước khi tiếp tục.

### #595. Vai trò của các HTTP security header trong ASP.NET Core là gì và những header nào là thiết yếu?
**Mức độ:** `Senior`

Các HTTP security header truyền các chỉ thị bảo mật đến trình duyệt. Những header thiết yếu: Strict-Transport-Security (HSTS buộc dùng HTTPS), X-Content-Type-Options: nosniff (ngăn MIME sniffing), X-Frame-Options: DENY (clickjacking), Content-Security-Policy (XSS), X-XSS-Protection. Trong ASP.NET Core, hãy thêm chúng qua middleware hoặc Helmet. Các header này bảo vệ chống lại nhiều vector tấn công mà không cần thay đổi mã.

### #596. Làm thế nào để cấu hình và sử dụng xác thực JWT (JSON Web Tokens) một cách an toàn trong ASP.NET Core?
**Mức độ:** `Senior`

JWT cho phép xác thực stateless với chữ ký và tùy chọn mã hóa. Trong ASP.NET Core, cấu hình AddAuthentication với scheme JwtBearer. Điểm chính: dùng secret key ngẫu nhiên mạnh, xác thực chữ ký và thời gian hết hạn của token (exp claim), triển khai thu hồi qua blacklist hoặc token ngắn hạn, bắt buộc HTTPS. Lưu secret key trong Azure Key Vault, không bao giờ hardcode. Xác thực các claims quan trọng ở phía server.

### #597. Cách tiếp cận tốt nhất để xử lý lỗi trong môi trường production của ASP.NET Core mà không để lộ thông tin nhạy cảm là gì?
**Mức độ:** `Senior`

Không bao giờ để lộ chi tiết exception trong production (stack traces, đường dẫn, phiên bản). Sử dụng middleware xử lý exception (UseExceptionHandler) bắt lỗi và trả về phản hồi chung (500 Internal Server Error). Ghi log đầy đủ chi tiết ở phía server để debug. Hiển thị cho người dùng một thông báo trung lập. Đối với API, trả về ProblemDetails chuẩn hóa. Trong môi trường development, hiển thị chi tiết qua UseDeveloperExceptionPage hoặc IWebHostEnvironment.IsDevelopment().

### #598. Làm thế nào để ngăn chặn các lỗ hổng deserialization khi sử dụng Entity Framework Core?
**Mức độ:** `Senior`

Entity Framework Core bảo vệ deserialization thông qua model binding và xác thực kiểu. Thực hành tốt nhất: xác thực DTO bằng Data Annotations, dùng JsonSerializerOptions với TypeInfoResolver tùy chỉnh, tránh các kiểu generic mở. Giới hạn ở một kiểu mong đợi duy nhất (AllowedTypes). Đối với API, khai báo rõ ràng các kiểu được chấp nhận qua OpenAPI. Dùng System.Text.Json thay vì Newtonsoft.Json vốn cho phép khai thác nhiều hơn. Triển khai IModelValidator tùy chỉnh cho các quy tắc nghiệp vụ.

### #599. Những lợi ích và trường hợp sử dụng của Azure Key Vault cho việc quản lý secrets trong production là gì?
**Mức độ:** `Senior`

Azure Key Vault cung cấp kho lưu trữ tập trung, an toàn và được kiểm toán cho secrets (API keys, connection strings, chứng chỉ). Lợi ích chính: mã hóa khi lưu trữ và khi truyền, truy cập qua managed identities (MSI), kiểm toán truy cập, xoay khóa tự động, phân tách môi trường. Trong ASP.NET Core, cấu hình qua AddAzureKeyVault và dùng DefaultAzureCredential. Trường hợp sử dụng: production, tích hợp multi-tenant, tuân thủ quy định (HIPAA, PCI-DSS). An toàn hơn User Secrets hoặc appsettings.json.

### #600. Làm thế nào để triển khai quản lý vòng đời secrets và xoay khóa trong ASP.NET Core?
**Mức độ:** `Senior`

Xoay khóa thay đổi khóa mật mã định kỳ để hạn chế thiệt hại nếu bị xâm phạm. Trong ASP.NET Core, dùng Azure Key Vault với xoay tự động hoặc triển khai logic tùy chỉnh: tạo khóa mới, cùng tồn tại với khóa cũ (key versioning), di chuyển dần dần, rồi xóa khóa cũ. Data Protection API tự động hỗ trợ nhiều phiên bản khóa. Kiểm toán: ghi log mỗi lần xoay, ai thực hiện, khi nào. Kiểm thử việc xoay trong staging trước khi đưa lên production.

### #601. Content Security Policy (CSP) là gì và cách cấu hình nó trong ASP.NET Core để ngăn chặn tấn công XSS?
**Mức độ:** `Senior`

CSP là một HTTP header hạn chế các nguồn nội dung được phép (script, stylesheet, hình ảnh). Nó ngăn chặn việc tiêm mã độc bằng cách chỉ định whitelist. Cấu hình: default-src 'none', script-src 'self' trusted-domains, style-src 'unsafe-inline' nếu cần. Trong ASP.NET Core, thêm qua middleware hoặc Action Filter. Tránh 'unsafe-inline' cho script. Dùng nonce cho script inline. Chế độ Report-Only cho phép kiểm thử trước khi triển khai. CSP là phòng thủ nhiều lớp chống lại XSS.

### #602. Làm thế nào để kiểm toán và giám sát bảo mật của một ứng dụng ASP.NET Core trong môi trường production?
**Mức độ:** `Senior`

Kiểm toán và giám sát liên tục phát hiện các sự cố và bất thường. Chiến lược: triển khai Serilog hoặc Application Insights để tập trung hóa log, ghi lại các sự kiện quan trọng (xác thực, ủy quyền, thay đổi dữ liệu, lỗi). Giám sát các KPI: số lần đăng nhập thất bại, lỗi 4xx/5xx, độ trễ. Cấu hình cảnh báo cho các ngưỡng (rate limiting, mẫu đáng ngờ). Tích hợp với SIEM (Azure Sentinel) để phân tích tương quan. Kiểm toán truy cập Key Vault và thay đổi vai trò. Triển khai compliance logging (GDPR, PCI-DSS). Xem xét log thường xuyên.

### #603. Các nguyên tắc của secure coding là gì và làm thế nào để áp dụng chúng trong một ứng dụng ASP.NET Core?
**Mức độ:** `Senior`

Nguyên tắc chính: input validation (xác thực tất cả đầu vào), output encoding (mã hóa trước khi hiển thị), least privilege (quyền truy cập tối thiểu cần thiết), defense in depth (nhiều lớp), fail secure (đóng khi có lỗi). Trong ASP.NET Core: dùng Data Annotations, ModelState, Entity Framework tham số hóa. Áp dụng OWASP Top 10. Thực hiện code review, kiểm thử bảo mật, SAST (SonarQube, Fortify). Dùng các dependency an toàn (luôn cập nhật). Triển khai SDL (Secure Development Lifecycle) với đào tạo liên tục.

### #604. Làm thế nào để thiết kế một kiến trúc bảo mật cho ứng dụng ASP.NET Core multi-tenant với cô lập dữ liệu?
**Mức độ:** `Senior`

Cô lập multi-tenant đòi hỏi sự phân tách dữ liệu nghiêm ngặt theo từng tenant. Cách tiếp cận: 1) Cơ sở dữ liệu cho mỗi tenant (cô lập tối đa nhưng phức tạp), 2) Schema cho mỗi tenant (cân bằng tốt), 3) Dữ liệu trộn lẫn với tenant_id (tiết kiệm nhưng rủi ro). Trong ASP.NET Core: triển khai middleware nhận diện tenant (header, URL, JWT claim). Lọc các yêu cầu bằng query filter (EF Core) tự động thêm WHERE tenant_id=X. Bảo mật các lệnh gọi API liên tenant, kiểm toán truy cập, kiểm thử cô lập. Dùng Key Vault với thông tin xác thực riêng cho từng tenant. Tuân thủ compliance (GDPR, cô lập dữ liệu).
