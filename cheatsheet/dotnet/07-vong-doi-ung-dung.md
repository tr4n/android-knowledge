# 07. Vòng đời ứng dụng

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#119** (`Junior`) — Vai trò chính của tệp Program.cs trong ứng dụng ASP.NET Core là gì?
- **#120** (`Junior`) — Sử dụng phương thức nào để tạo WebApplicationBuilder với các thiết lập mặc định?
- **#121** (`Junior`) — Cấu hình các service mà ứng dụng cần ở đâu trước khi build WebApplication?
- **#122** (`Junior`) — Gọi phương thức nào trên WebApplicationBuilder để build ứng dụng?
- **#123** (`Junior`) — Trong một ứng dụng ASP.NET Core, middleware nào nên được đăng ký đầu tiên để đảm bảo bảo mật?
- **#124** (`Junior`) — Triển khai interface nào để tạo một hosted service trong ASP.NET Core?
- **#125** (`Junior`) — Lợi ích của việc kế thừa từ BackgroundService thay vì triển khai trực tiếp IHostedService là gì?
- **#126** (`Junior`) — Điều gì xảy ra nếu ExecuteAsync() của một BackgroundService thực hiện công việc chặn trước một await?
- **#127** (`Junior`) — Khi nào CancellationToken của một BackgroundService được kích hoạt?
- **#128** (`Junior`) — Làm thế nào để sử dụng một service scoped trong một BackgroundService vốn là singleton theo mặc định?
- **#129** (`Junior`) — Lệnh gọi app.Run() trong Program.cs làm gì?
- **#130** (`Junior`) — Sự khác biệt giữa app.UseRouting() và app.UseEndpoints() (trước .NET 6) là gì?
- **#131** (`Junior`) — Làm thế nào để phát hiện ứng dụng đang chạy trong môi trường development trong Program.cs?
- **#132** (`Junior`) — Tại sao chỉ kích hoạt app.UseDeveloperExceptionPage() trong môi trường Development?
- **#133** (`Junior`) — Kích hoạt middleware nào trong production để buộc trình duyệt sử dụng HTTPS?
- **#134** (`Junior`) — Làm thế nào để đăng ký một BackgroundService trong container service?
- **#135** (`Junior`) — Các nguồn cấu hình được tải theo thứ tự nào theo mặc định trong WebApplicationBuilder?
- **#136** (`Junior`) — Máy chủ web mặc định mà ASP.NET Core sử dụng là gì?
- **#137** (`Junior`) — Thứ tự thực thi đúng trong quá trình khởi động ứng dụng ASP.NET Core là gì?
- **#138** (`Junior`) — Điều gì xảy ra nếu một BackgroundService không kết thúc trong thời gian timeout tắt mặc định?

---

## Câu hỏi & Câu trả lời nhanh

### #119. Vai trò chính của tệp Program.cs trong ứng dụng ASP.NET Core là gì?
**Mức độ:** `Junior`

Tệp Program.cs tập trung mã khởi động của ứng dụng, bao gồm việc cấu hình các service cần thiết qua Dependency Injection và định nghĩa pipeline xử lý request dưới dạng các thành phần middleware. Cách tiếp cận này hợp nhất toàn bộ cấu hình vào một tệp duy nhất, giúp dễ quản lý và hiểu thiết lập của ứng dụng hơn.

### #120. Sử dụng phương thức nào để tạo WebApplicationBuilder với các thiết lập mặc định?
**Mức độ:** `Junior`

WebApplication.CreateBuilder() là phương thức tiêu chuẩn để khởi tạo WebApplicationBuilder với cấu hình mặc định. Phương thức này tự động cấu hình logging, cấu hình (appsettings.json, biến môi trường), máy chủ Kestrel và các thiết lập thiết yếu khác để khởi động một ứng dụng ASP.NET Core hiện đại.

### #121. Cấu hình các service mà ứng dụng cần ở đâu trước khi build WebApplication?
**Mức độ:** `Junior`

Thuộc tính builder.Services của WebApplicationBuilder cung cấp quyền truy cập vào container Dependency Injection, nơi tất cả các service được đăng ký trước khi build ứng dụng. Đây là nơi thích hợp để thêm các service như AddControllers(), AddDbContext(), hoặc bất kỳ service tùy chỉnh nào với các lifetime phù hợp (singleton, scoped, transient).

### #122. Gọi phương thức nào trên WebApplicationBuilder để build ứng dụng?
**Mức độ:** `Junior`

builder.Build() build WebApplication bằng cách sử dụng tất cả các service và cấu hình đã định nghĩa trước đó. Phương thức này đánh dấu sự chuyển tiếp giữa giai đoạn cấu hình và giai đoạn thực thi của ứng dụng. Sau Build(), bạn không thể thêm service nữa, nhưng bạn có thể cấu hình pipeline middleware.

### #123. Trong một ứng dụng ASP.NET Core, middleware nào nên được đăng ký đầu tiên để đảm bảo bảo mật?
**Mức độ:** `Junior`

app.UseHttpsRedirection() nên được đặt sớm trong pipeline để đảm bảo tất cả các request HTTP được chuyển hướng sang HTTPS trước bất kỳ xử lý nhạy cảm nào. Đặt middleware này đầu tiên ngăn dữ liệu nhạy cảm bị xử lý trên kết nối không an toàn. Thứ tự middleware rất quan trọng vì mỗi middleware có thể sửa đổi request hoặc response.

### #124. Triển khai interface nào để tạo một hosted service trong ASP.NET Core?
**Mức độ:** `Junior`

IHostedService là interface tiêu chuẩn để tạo các tác vụ nền trong ASP.NET Core. Nó định nghĩa hai phương thức: StartAsync() được gọi khi ứng dụng khởi động trước khi pipeline request được cấu hình, và StopAsync() được gọi trong quá trình tắt ứng dụng một cách an toàn. Interface này cho phép chạy mã song song với việc xử lý request HTTP.

### #125. Lợi ích của việc kế thừa từ BackgroundService thay vì triển khai trực tiếp IHostedService là gì?
**Mức độ:** `Junior`

BackgroundService là một lớp cơ sở giúp đơn giản hóa việc triển khai IHostedService bằng cách cung cấp một cấu trúc sẵn sàng sử dụng. Bạn chỉ cần override phương thức ExecuteAsync() chứa logic nghiệp vụ, thay vì triển khai thủ công StartAsync() và StopAsync(). BackgroundService tự động xử lý CancellationToken và đảm bảo tắt service một cách an toàn.

### #126. Điều gì xảy ra nếu ExecuteAsync() của một BackgroundService thực hiện công việc chặn trước một await?
**Mức độ:** `Junior`

Nếu ExecuteAsync() thực hiện công việc chặn trước một await, việc khởi động ứng dụng sẽ bị trì hoãn vì các hosted service chạy tuần tự. Không có service nào khác khởi động cho đến khi ExecuteAsync() trở nên bất đồng bộ (qua một await). Nên tránh các công việc khởi tạo dài và chặn trong ExecuteAsync(), ưu tiên một await nhanh để giải phóng thread.

### #127. Khi nào CancellationToken của một BackgroundService được kích hoạt?
**Mức độ:** `Junior`

CancellationToken được kích hoạt khi IHostedService.StopAsync() được gọi, thường là trong quá trình tắt ứng dụng. Việc triển khai ExecuteAsync() phải phản ứng nhanh với tín hiệu này để kết thúc một cách sạch sẽ và cho phép tắt an toàn. Nếu ExecuteAsync() không kết thúc nhanh chóng, service sẽ bị dừng cưỡng bức sau một khoảng timeout tắt.

### #128. Làm thế nào để sử dụng một service scoped trong một BackgroundService vốn là singleton theo mặc định?
**Mức độ:** `Junior`

Các instance BackgroundService mặc định là singleton, vì vậy chúng không thể inject trực tiếp các service scoped. Bạn phải tạo thủ công một scope với IServiceScopeFactory, sau đó resolve service scoped từ scope đó. Cách tiếp cận này đảm bảo các service scoped có lifetime chính xác và được dispose đúng cách sau khi sử dụng.

### #129. Lệnh gọi app.Run() trong Program.cs làm gì?
**Mức độ:** `Junior`

app.Run() khởi động ứng dụng và chặn thread chính cho đến khi ứng dụng bị dừng (qua Ctrl+C hoặc tắt an toàn). Phương thức này khởi động máy chủ web Kestrel, kích hoạt tất cả các hosted service và bắt đầu lắng nghe các request HTTP trên các cổng đã cấu hình. Không có lệnh gọi này, ứng dụng sẽ kết thúc ngay lập tức.

### #130. Sự khác biệt giữa app.UseRouting() và app.UseEndpoints() (trước .NET 6) là gì?
**Mức độ:** `Junior`

UseRouting() xác định endpoint nào khớp với request đến, trong khi UseEndpoints() thực thi endpoint đã chọn. Giữa hai lệnh gọi này, middleware như UseAuthentication() hoặc UseAuthorization() có thể chạy trong khi có quyền truy cập vào endpoint đã được resolve. Kể từ .NET 6, MapControllers() và các Map* khác tự động kết hợp hai bước này.

### #131. Làm thế nào để phát hiện ứng dụng đang chạy trong môi trường development trong Program.cs?
**Mức độ:** `Junior`

app.Environment.IsDevelopment() (hoặc builder.Environment.IsDevelopment() trước Build()) trả về true nếu biến môi trường ASPNETCORE_ENVIRONMENT được đặt thành Development. Phương thức này cho phép kích hoạt các tính năng dành riêng cho development như trang lỗi chi tiết hoặc tự động tải lại cấu hình.

### #132. Tại sao chỉ kích hoạt app.UseDeveloperExceptionPage() trong môi trường Development?
**Mức độ:** `Junior`

Trang exception dành cho nhà phát triển hiển thị thông tin kỹ thuật chi tiết (stack trace, biến, mã nguồn) có thể tiết lộ dữ liệu nhạy cảm về kiến trúc của ứng dụng. Trong production, thông tin này sẽ giúp kẻ tấn công hiểu hệ thống. Thay vào đó, hãy sử dụng app.UseExceptionHandler() để hiển thị một trang lỗi chung không có chi tiết kỹ thuật.

### #133. Kích hoạt middleware nào trong production để buộc trình duyệt sử dụng HTTPS?
**Mức độ:** `Junior`

app.UseHsts() kích hoạt HTTP Strict Transport Security, gửi một header chỉ thị cho trình duyệt luôn sử dụng HTTPS cho domain này trong một khoảng thời gian xác định (mặc định 30 ngày). Điều này bảo vệ khỏi các cuộc tấn công man-in-the-middle bằng cách ngăn trình duyệt kết nối qua HTTP ngay cả khi người dùng gõ http:// trong URL.

### #134. Làm thế nào để đăng ký một BackgroundService trong container service?
**Mức độ:** `Junior`

builder.Services.AddHostedService<T>() là phương thức tiêu chuẩn để đăng ký một IHostedService hoặc BackgroundService. Phương thức này tự động đăng ký service dưới dạng singleton và thêm nó vào tập hợp hosted service sẽ được khởi động khi ứng dụng chạy. Thứ tự đăng ký quyết định thứ tự khởi động của các service.

### #135. Các nguồn cấu hình được tải theo thứ tự nào theo mặc định trong WebApplicationBuilder?
**Mức độ:** `Junior`

Thứ tự mặc định là: appsettings.json, appsettings.{Environment}.json, User Secrets (trong dev), biến môi trường, rồi đến đối số dòng lệnh. Các nguồn được tải sau cùng ghi đè các nguồn trước đó, vì vậy đối số dòng lệnh có độ ưu tiên cao nhất. Thứ tự này cho phép dễ dàng ghi đè cấu hình trong production thông qua biến môi trường.

### #136. Máy chủ web mặc định mà ASP.NET Core sử dụng là gì?
**Mức độ:** `Junior`

Kestrel là máy chủ web đa nền tảng mặc định trong ASP.NET Core. Nó được tối ưu hóa cho hiệu năng và có thể được sử dụng độc lập trong development, hoặc đứng sau một reverse proxy (IIS, Nginx, Apache) trong production. Kestrel hỗ trợ HTTP/1.1, HTTP/2, WebSockets và có thể xử lý hàng nghìn kết nối đồng thời nhờ kiến trúc bất đồng bộ của nó.

### #137. Thứ tự thực thi đúng trong quá trình khởi động ứng dụng ASP.NET Core là gì?
**Mức độ:** `Junior`

Thứ tự là: tạo WebApplicationBuilder, cấu hình service (builder.Services), build WebApplication (builder.Build()), cấu hình pipeline middleware, khởi động hosted service (StartAsync), rồi bắt đầu lắng nghe request HTTP (app.Run()). Hiểu thứ tự này rất quan trọng để cấu hình ứng dụng đúng cách và tránh các lỗi vòng đời.

### #138. Điều gì xảy ra nếu một BackgroundService không kết thúc trong thời gian timeout tắt mặc định?
**Mức độ:** `Junior`

Nếu một BackgroundService không kết thúc trong khoảng timeout tắt (mặc định 30 giây, có thể cấu hình qua ShutdownTimeout), ứng dụng buộc tắt mà không chờ ExecuteAsync() hoàn tất. Điều này có thể dẫn đến mất dữ liệu hoặc trạng thái không nhất quán. Do đó, điều quan trọng là ExecuteAsync() phản ứng nhanh với CancellationToken để cho phép tắt an toàn.
