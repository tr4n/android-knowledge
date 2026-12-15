# 06. Configuration & Settings

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#99** (`Junior`) — Thứ tự ưu tiên mặc định của các nguồn cấu hình trong ASP.NET Core là gì?
- **#100** (`Junior`) — Lợi ích chính của việc sử dụng các tệp appsettings.{Environment}.json riêng biệt là gì?
- **#101** (`Junior`) — Vai trò chính của User Secrets trong ASP.NET Core là gì?
- **#102** (`Junior`) — Sự khác biệt chính giữa IOptions<T> và IOptionsSnapshot<T> là gì?
- **#103** (`Junior`) — Khi nào nên dùng IOptionsMonitor<T> thay vì IOptionsSnapshot<T>?
- **#104** (`Junior`) — Làm thế nào để bind tự động một section của appsettings.json vào một lớp POCO?
- **#105** (`Junior`) — Định dạng của các khóa environment variable để ghi đè cấu hình JSON phân cấp là gì?
- **#106** (`Junior`) — Làm thế nào để validate tự động các tùy chọn cấu hình khi khởi động ứng dụng?
- **#107** (`Junior`) — Theo mặc định, điều gì xảy ra khi appsettings.json được sửa đổi trong khi ứng dụng đang chạy?
- **#108** (`Junior`) — Làm thế nào để định nghĩa môi trường thực thi của một ứng dụng ASP.NET Core?
- **#109** (`Junior`) — Sự khác biệt giữa Configuration.GetValue<T>("Key") và Configuration.GetSection("Key") là gì?
- **#110** (`Junior`) — Vai trò của launchSettings.json trong cấu hình ASP.NET Core là gì?
- **#111** (`Junior`) — Tại sao nên dùng Azure Key Vault thay vì environment variables cho các secret trong production?
- **#112** (`Junior`) — Làm thế nào để cấu hình nhiều instance tùy chọn cho cùng một lớp POCO với các giá trị khác nhau?
- **#113** (`Junior`) — Thực hành tốt nhất để quản lý các secret nhạy cảm (API keys, passwords) trong production là gì?
- **#114** (`Junior`) — Khi nào nên inject IConfiguration trực tiếp thay vì IOptions<T>?
- **#115** (`Junior`) — Điều gì xảy ra nếu một khóa cấu hình tồn tại trong cả appsettings.json VÀ một environment variable?
- **#116** (`Junior`) — Làm thế nào để thêm một nguồn cấu hình tùy chỉnh (ví dụ: cơ sở dữ liệu) vào hệ thống cấu hình?
- **#117** (`Junior`) — Làm thế nào để bind một mảng JSON từ appsettings.json vào một thuộc tính List<string> trong một lớp options?
- **#118** (`Junior`) — Việc tự động tải lại appsettings.json (reloadOnChange: true) có tác động gì đến hiệu suất production?

---

## Câu hỏi & Câu trả lời nhanh

### #99. Thứ tự ưu tiên mặc định của các nguồn cấu hình trong ASP.NET Core là gì?
**Mức độ:** `Junior`

Các nguồn cấu hình được đọc theo một thứ tự cụ thể, trong đó các nguồn sau ghi đè các nguồn trước. Environment variables có ưu tiên cao nhất, tiếp theo là appsettings.{Environment}.json, rồi đến appsettings.json. User Secrets chỉ được tải trong môi trường Development và có ưu tiên thấp hơn environment variables.

### #100. Lợi ích chính của việc sử dụng các tệp appsettings.{Environment}.json riêng biệt là gì?
**Mức độ:** `Junior`

Các tệp appsettings.{Environment}.json cho phép định nghĩa các cấu hình đặc thù theo môi trường mà không thay đổi code. Ví dụ, một connection string cục bộ trong Development và một connection string Azure trong Production. Điều này tránh việc hardcode giá trị hoặc sửa đổi code khi deploy.

### #101. Vai trò chính của User Secrets trong ASP.NET Core là gì?
**Mức độ:** `Junior`

User Secrets lưu trữ các secret (API keys, connection strings) trong một tệp JSON cục bộ nằm bên ngoài dự án, thường ở thư mục người dùng. Điều này ngăn việc vô tình commit secret vào Git. User Secrets chỉ được tải trong môi trường Development và không bao giờ nên dùng trong production.

### #102. Sự khác biệt chính giữa IOptions<T> và IOptionsSnapshot<T> là gì?
**Mức độ:** `Junior`

IOptions<T> là singleton và đọc cấu hình một lần khi khởi động. IOptionsSnapshot<T> là scoped (theo mỗi request) và đọc lại cấu hình trên mỗi request, cho phép phát hiện các thay đổi trong appsettings.json mà không cần khởi động lại app. Dùng IOptionsSnapshot cho các cấu hình có thể thay đổi thường xuyên.

### #103. Khi nào nên dùng IOptionsMonitor<T> thay vì IOptionsSnapshot<T>?
**Mức độ:** `Junior`

IOptionsMonitor<T> là singleton và cho phép phản ứng với các thay đổi cấu hình thông qua OnChange. Điều này hữu ích cho các service singleton (ví dụ: cache, logger) cần điều chỉnh hành vi khi appsettings.json thay đổi. IOptionsSnapshot chỉ hoạt động trong một HTTP scope và không thể được inject vào một singleton.

### #104. Làm thế nào để bind tự động một section của appsettings.json vào một lớp POCO?
**Mức độ:** `Junior`

Việc binding tự động được thực hiện qua Configure<T>(GetSection("SectionName")) ánh xạ các thuộc tính JSON sang các thuộc tính C#. Sau đó, inject IOptions<T> vào các service để truy cập các giá trị có kiểu. Điều này tránh magic strings và cung cấp validation tại thời điểm build.

### #105. Định dạng của các khóa environment variable để ghi đè cấu hình JSON phân cấp là gì?
**Mức độ:** `Junior`

Các environment variable sử dụng dấu gạch dưới kép __ để biểu diễn các cấp phân cấp JSON vì một số OS không chấp nhận dấu chấm trong tên biến. Ví dụ, "ConnectionStrings__DefaultConnection" tương ứng với { "ConnectionStrings": { "DefaultConnection": "..." } } trong JSON.

### #106. Làm thế nào để validate tự động các tùy chọn cấu hình khi khởi động ứng dụng?
**Mức độ:** `Junior`

ValidateDataAnnotations() bật validation thông qua DataAnnotations ([Required], [Range], v.v.) và ValidateOnStart() buộc validation khi khởi động thay vì lần sử dụng đầu tiên. Điều này cho phép fail-fast nếu cấu hình không hợp lệ thay vì chờ request HTTP đầu tiên. Validation cũng có thể tùy chỉnh qua Validate().

### #107. Theo mặc định, điều gì xảy ra khi appsettings.json được sửa đổi trong khi ứng dụng đang chạy?
**Mức độ:** `Junior`

ASP.NET Core bật tự động tải lại các tệp appsettings.json theo mặc định (reloadOnChange: true). IOptionsSnapshot và IOptionsMonitor lấy các giá trị mới, nhưng IOptions<T> vẫn bị đóng băng. Trong production, hãy tắt việc tải lại nếu các cấu hình không bao giờ được thay đổi trong khi thực thi để tránh các hành vi không nhất quán.

### #108. Làm thế nào để định nghĩa môi trường thực thi của một ứng dụng ASP.NET Core?
**Mức độ:** `Junior`

ASPNETCORE_ENVIRONMENT xác định tệp appsettings.{Environment}.json nào sẽ được tải và liệu User Secrets có được bật hay không. Các giá trị tiêu chuẩn là Development, Staging, Production. Trong Development, các tính năng như Developer Exception Page và User Secrets được bật. Trong Production, các tính năng này bị tắt vì lý do bảo mật.

### #109. Sự khác biệt giữa Configuration.GetValue<T>("Key") và Configuration.GetSection("Key") là gì?
**Mức độ:** `Junior`

GetValue<T>("Key") đọc một giá trị đơn giản và chuyển đổi nó sang kiểu T (ví dụ: int, bool, string). GetSection("Key") trả về một đối tượng IConfigurationSection cho phép điều hướng các sub-section hoặc bind vào một lớp thông qua Bind(). Dùng GetValue cho các giá trị scalar đơn giản, GetSection cho các đối tượng phức tạp.

### #110. Vai trò của launchSettings.json trong cấu hình ASP.NET Core là gì?
**Mức độ:** `Junior`

launchSettings.json được Visual Studio và dotnet run sử dụng để định nghĩa các profile khởi động (IIS Express, Kestrel) và các environment variable cục bộ. Tệp này không bao giờ được deploy lên production và chỉ dành cho development cục bộ. Các thiết lập production thực sự nên nằm trong appsettings.Production.json hoặc environment variables.

### #111. Tại sao nên dùng Azure Key Vault thay vì environment variables cho các secret trong production?
**Mức độ:** `Junior`

Azure Key Vault tập trung hóa việc quản lý secret với xoay vòng tự động, kiểm toán truy cập, kiểm soát truy cập dựa trên Azure AD và mã hóa phần cứng (HSM). Điều này giảm rủi ro bị lộ so với environment variables vốn có thể bị phơi bày qua process dumps hoặc log. Việc tích hợp với ASP.NET Core được thực hiện qua gói Azure.Extensions.AspNetCore.Configuration.Secrets.

### #112. Làm thế nào để cấu hình nhiều instance tùy chọn cho cùng một lớp POCO với các giá trị khác nhau?
**Mức độ:** `Junior`

Named Options cho phép có nhiều cấu hình cho cùng một lớp thông qua một tên duy nhất. Ví dụ, nhiều kết nối DB hoặc HTTP client. Configure<T>("Name", ...) đăng ký một config có tên, sau đó IOptionsSnapshot.Get("Name") hoặc IOptionsMonitor.Get("Name") lấy instance mong muốn. Hữu ích cho multi-tenancy hoặc nhiều API bên thứ ba.

### #113. Thực hành tốt nhất để quản lý các secret nhạy cảm (API keys, passwords) trong production là gì?
**Mức độ:** `Junior`

Các secret không bao giờ nên nằm trong các tệp appsettings.json (rủi ro commit nhầm) hoặc hardcode. Trong production, hãy dùng một secret manager (Azure Key Vault, AWS Secrets Manager) với xoay vòng tự động và kiểm toán. Trong development, User Secrets là đủ. Environment variables có thể chấp nhận được nhưng kém an toàn hơn các secret manager.

### #114. Khi nào nên inject IConfiguration trực tiếp thay vì IOptions<T>?
**Mức độ:** `Junior`

IOptions<T> cung cấp strong typing, validation và sự tách biệt các mối quan tâm. Inject IConfiguration trực tiếp tạo ra sự liên kết chặt chẽ với hệ thống cấu hình và mất đi typing. Hãy dành IConfiguration cho các trường hợp cấu trúc cấu hình thực sự động hoặc để cấu hình chính các tùy chọn. Trong 90% trường hợp, hãy ưu tiên IOptions.

### #115. Điều gì xảy ra nếu một khóa cấu hình tồn tại trong cả appsettings.json VÀ một environment variable?
**Mức độ:** `Junior`

Các provider cấu hình được tải theo một thứ tự cụ thể, trong đó cái sau ghi đè cái trước. Environment variables được thêm vào sau appsettings.json nên chúng thắng. Điều này cho phép dễ dàng ghi đè cấu hình trong production qua env vars mà không cần đụng đến các tệp. Thứ tự chính xác được định nghĩa trong CreateDefaultBuilder.

### #116. Làm thế nào để thêm một nguồn cấu hình tùy chỉnh (ví dụ: cơ sở dữ liệu) vào hệ thống cấu hình?
**Mức độ:** `Junior`

Các nguồn cấu hình tùy chỉnh triển khai IConfigurationSource (factory) và IConfigurationProvider (tải dữ liệu). builder.Configuration.Add() đăng ký nguồn sẽ được tải tại thời điểm build. Hữu ích để tải cấu hình từ DB, API bên ngoài hoặc định dạng tùy chỉnh. Hãy chú ý đến các phụ thuộc vòng nếu chính nguồn tùy chỉnh cần cấu hình.

### #117. Làm thế nào để bind một mảng JSON từ appsettings.json vào một thuộc tính List<string> trong một lớp options?
**Mức độ:** `Junior`

Binding hỗ trợ sẵn các mảng JSON sang List<T>, T[], IEnumerable<T>. Ví dụ: { "AllowedHosts": ["localhost", "example.com"] } tự động bind vào public List<string> AllowedHosts { get; set; }. Các chỉ số mảng cũng có thể được ghi đè qua env vars với cú pháp AllowedHosts__0, AllowedHosts__1.

### #118. Việc tự động tải lại appsettings.json (reloadOnChange: true) có tác động gì đến hiệu suất production?
**Mức độ:** `Junior`

Việc tải lại giám sát tệp qua FileSystemWatcher (overhead CPU thấp). Rủi ro chính là sự không nhất quán: một request có thể đọc cấu hình cũ, request tiếp theo đọc cấu hình mới. Nếu cấu hình tĩnh trong production, hãy tắt reloadOnChange qua WebApplicationBuilder.Configuration.Sources để tránh bất ngờ. Trong dev, việc tải lại hữu ích để kiểm thử mà không cần khởi động lại.
