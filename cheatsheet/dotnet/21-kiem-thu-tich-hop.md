# 21. Kiểm thử tích hợp

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#413** (`Mid-level`) — WebApplicationFactory trong ASP.NET Core là gì?
- **#414** (`Mid-level`) — Lợi ích chính của việc sử dụng WebApplicationFactory thay vì một HTTP server thực trong kiểm thử tích hợp là gì?
- **#415** (`Mid-level`) — Sự khác biệt giữa unit test và integration test trong ASP.NET Core là gì?
- **#416** (`Mid-level`) — Gói NuGet nào cần thiết để sử dụng WebApplicationFactory trong kiểm thử tích hợp?
- **#417** (`Mid-level`) — Làm thế nào để tạo một HTTP client để kiểm thử một API với WebApplicationFactory?
- **#418** (`Mid-level`) — Vai trò của TestServer trong kiểm thử tích hợp ASP.NET Core là gì?
- **#419** (`Mid-level`) — Làm thế nào để thay thế một service trong WebApplicationFactory cho việc kiểm thử?
- **#420** (`Mid-level`) — Cách tiếp cận tốt nhất để kiểm thử với database trong kiểm thử tích hợp ASP.NET Core là gì?
- **#421** (`Mid-level`) — Test fixture trong xUnit là gì và tại sao sử dụng nó với WebApplicationFactory?
- **#422** (`Mid-level`) — Làm thế nào để cấu hình một database SQLite trong bộ nhớ cho kiểm thử tích hợp với Entity Framework Core?
- **#423** (`Mid-level`) — Sự khác biệt giữa UseInMemoryDatabase và SQLite trong bộ nhớ cho việc kiểm thử là gì?
- **#424** (`Mid-level`) — Làm thế nào để thêm dữ liệu kiểm thử (seed data) vào database trước khi chạy một bài kiểm thử tích hợp?
- **#425** (`Mid-level`) — Làm thế nào để kiểm thử xác thực trong kiểm thử tích hợp ASP.NET Core?
- **#426** (`Mid-level`) — Làm thế nào để xác minh mã trạng thái HTTP và nội dung phản hồi trong một bài kiểm thử tích hợp?
- **#427** (`Mid-level`) — Làm thế nào để cô lập các bài kiểm thử tích hợp để tránh chúng can thiệp lẫn nhau qua database?
- **#428** (`Mid-level`) — Làm thế nào để tạo một WebApplicationFactory tùy chỉnh có thể tái sử dụng cho nhiều lớp kiểm thử?
- **#429** (`Mid-level`) — Làm thế nào để cấu hình môi trường kiểm thử (Development, Staging, v.v.) trong WebApplicationFactory?
- **#430** (`Mid-level`) — Những nhược điểm chính của kiểm thử tích hợp so với unit test trong ASP.NET Core là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #413. WebApplicationFactory trong ASP.NET Core là gì?
**Mức độ:** `Mid-level`

WebApplicationFactory là một lớp do gói Microsoft.AspNetCore.Mvc.Testing cung cấp, cho phép tạo một test server trong bộ nhớ để kiểm thử tích hợp. Nó khởi tạo ứng dụng ASP.NET Core với tất cả các dependency mà không cần triển khai thực tế, giúp các bài kiểm thử nhanh và độc lập. Cách tiếp cận này được khuyến nghị vì nó kiểm thử ứng dụng trong môi trường gần với production trong khi tránh được chi phí thiết lập một server thực.

### #414. Lợi ích chính của việc sử dụng WebApplicationFactory thay vì một HTTP server thực trong kiểm thử tích hợp là gì?
**Mức độ:** `Mid-level`

WebApplicationFactory tạo một test server trong bộ nhớ, loại bỏ độ trễ mạng và chi phí triển khai đồng thời cung cấp toàn quyền kiểm soát cấu hình. Các bài kiểm thử chạy nhanh hơn nhiều vì không có giao tiếp mạng thực hay tiến trình riêng cần quản lý. Ngoài ra, các service có thể được thay thế thông qua ConfigureTestServices, giúp việc cô lập kiểm thử và mô phỏng các kịch bản khác nhau trở nên dễ dàng mà không cần hạ tầng bên ngoài.

### #415. Sự khác biệt giữa unit test và integration test trong ASP.NET Core là gì?
**Mức độ:** `Mid-level`

Unit test cô lập và kiểm thử một đơn vị mã đơn lẻ (phương thức, lớp) bằng cách mock tất cả các dependency, trong khi integration test xác minh rằng nhiều thành phần hoạt động cùng nhau chính xác, bao gồm database, middleware và các service thực. Unit test nhanh hơn và đơn giản hơn nhưng không phát hiện các vấn đề tích hợp, trong khi integration test chậm hơn nhưng xác thực hành vi tổng thể của ứng dụng. Một chiến lược cân bằng kết hợp cả hai cách tiếp cận.

### #416. Gói NuGet nào cần thiết để sử dụng WebApplicationFactory trong kiểm thử tích hợp?
**Mức độ:** `Mid-level`

Gói Microsoft.AspNetCore.Mvc.Testing chứa lớp WebApplicationFactory và các công cụ cần thiết để tạo các bài kiểm thử tích hợp trong ASP.NET Core. Nó cần được cài đặt trong dự án kiểm thử thông qua NuGet, thường kèm theo một tham chiếu đến dự án web cần kiểm thử. Gói này cũng bao gồm TestServer và các tiện ích khác để hỗ trợ việc cấu hình và thực thi các bài kiểm thử tích hợp với một codebase thực.

### #417. Làm thế nào để tạo một HTTP client để kiểm thử một API với WebApplicationFactory?
**Mức độ:** `Mid-level`

Phải gọi phương thức CreateClient trên instance của WebApplicationFactory để lấy một HttpClient đã được cấu hình, giao tiếp với test server trong bộ nhớ. Client này hoạt động như một HTTP client bình thường nhưng gửi các request trực tiếp đến test server mà không đi qua mạng. Điều quan trọng là không dispose client này thủ công vì WebApplicationFactory tự động quản lý vòng đời của nó.

### #418. Vai trò của TestServer trong kiểm thử tích hợp ASP.NET Core là gì?
**Mức độ:** `Mid-level`

TestServer là HTTP server trong bộ nhớ được tạo bởi WebApplicationFactory để host ứng dụng ASP.NET Core trong quá trình kiểm thử. Nó chặn các HTTP request từ test client và xử lý chúng qua toàn bộ middleware pipeline của ứng dụng mà không cần cổng mạng hay tiến trình riêng. WebApplicationFactory đóng gói TestServer để đơn giản hóa việc sử dụng, vì vậy nó hiếm khi được thao tác trực tiếp trong các bài kiểm thử hiện đại.

### #419. Làm thế nào để thay thế một service trong WebApplicationFactory cho việc kiểm thử?
**Mức độ:** `Mid-level`

Phải override phương thức ConfigureWebHost trong một lớp tùy chỉnh kế thừa từ WebApplicationFactory, sau đó dùng builder.ConfigureTestServices để thay thế các service đã đăng ký. Phương thức này thực thi sau khi cấu hình bình thường của ứng dụng, cho phép thay thế các service thực bằng mock hoặc các triển khai kiểm thử. Đây là phương pháp được khuyến nghị để cô lập các bài kiểm thử khỏi các dependency bên ngoài như database hoặc API bên thứ ba.

### #420. Cách tiếp cận tốt nhất để kiểm thử với database trong kiểm thử tích hợp ASP.NET Core là gì?
**Mức độ:** `Mid-level`

Sử dụng database SQLite trong bộ nhớ mang lại sự cân bằng tốt nhất giữa tốc độ và tính thực tế cho hầu hết các kịch bản. SQLite ở chế độ In-Memory nhanh, không cần hạ tầng bên ngoài và hỗ trợ hầu hết các thao tác Entity Framework Core. Database InMemory của EF Core nhanh hơn nhưng không xác thực các ràng buộc SQL thực, trong khi database thực (qua Docker) chậm hơn nhưng đảm bảo hành vi giống hệt production.

### #421. Test fixture trong xUnit là gì và tại sao sử dụng nó với WebApplicationFactory?
**Mức độ:** `Mid-level`

Một test fixture (IClassFixture hoặc ICollectionFixture) cho phép chia sẻ một instance tài nguyên tốn kém giữa nhiều bài kiểm thử, như WebApplicationFactory. Tạo một WebApplicationFactory cho mỗi bài kiểm thử sẽ quá chậm vì nó khởi tạo toàn bộ ứng dụng mỗi lần. Bằng cách sử dụng IClassFixture, instance chỉ được tạo một lần cho tất cả các bài kiểm thử trong lớp, cải thiện đáng kể hiệu suất. ICollectionFixture cho phép chia sẻ giữa nhiều lớp kiểm thử.

### #422. Làm thế nào để cấu hình một database SQLite trong bộ nhớ cho kiểm thử tích hợp với Entity Framework Core?
**Mức độ:** `Mid-level`

Phải dùng UseSqlite với chuỗi kết nối DataSource=:memory: trong ConfigureTestServices, sau đó mở kết nối một cách rõ ràng và giữ nó mở trong suốt thời gian kiểm thử. SQLite trong bộ nhớ xóa database ngay khi kết nối đóng, vì vậy giữ kết nối mở là điều thiết yếu. Sau đó, gọi EnsureCreated để tạo schema database trước khi chạy các bài kiểm thử.

### #423. Sự khác biệt giữa UseInMemoryDatabase và SQLite trong bộ nhớ cho việc kiểm thử là gì?
**Mức độ:** `Mid-level`

UseInMemoryDatabase là một provider EF Core mô phỏng một database nhưng không xác thực các ràng buộc SQL (khóa ngoại, kiểu dữ liệu, ràng buộc unique). SQLite trong bộ nhớ là một database quan hệ thực thi hành tất cả các ràng buộc SQL, do đó phát hiện nhiều lỗi tiềm ẩn hơn. UseInMemoryDatabase nhanh hơn và đơn giản hơn cho các bài kiểm thử cơ bản, trong khi SQLite trong bộ nhớ mang lại độ trung thực cao hơn với database production.

### #424. Làm thế nào để thêm dữ liệu kiểm thử (seed data) vào database trước khi chạy một bài kiểm thử tích hợp?
**Mức độ:** `Mid-level`

Phải tạo một service scope bằng factory.Services.CreateScope, lấy DbContext qua GetRequiredService, thêm các entity bằng context.Add hoặc context.AddRange, sau đó gọi SaveChanges. Cách tiếp cận này đảm bảo dữ liệu được chèn qua Entity Framework Core với tất cả các xác thực và quy ước. Nên thực hiện điều này trong một phương thức khởi tạo hoặc ở đầu mỗi bài kiểm thử để đảm bảo sự cô lập.

### #425. Làm thế nào để kiểm thử xác thực trong kiểm thử tích hợp ASP.NET Core?
**Mức độ:** `Mid-level`

Nên thay thế authentication scheme bằng một test scheme tùy chỉnh thông qua ConfigureTestServices. Tạo một test authentication handler tự động tạo ra một ClaimsPrincipal với các claim cần thiết, mà không cần JWT token hay cookie thực. Cách tiếp cận này tránh được sự phức tạp của việc tạo token thực đồng thời cho phép kiểm thử các kịch bản phân quyền với các role và claim khác nhau.

### #426. Làm thế nào để xác minh mã trạng thái HTTP và nội dung phản hồi trong một bài kiểm thử tích hợp?
**Mức độ:** `Mid-level`

Dùng response.EnsureSuccessStatusCode để xác minh mã trạng thái là 2xx, hoặc response.StatusCode để so sánh với một mã cụ thể. Đối với nội dung, đọc bằng response.Content.ReadAsStringAsync và deserialize thành một đối tượng bằng JsonSerializer.Deserialize để xác thực cấu trúc và giá trị. FluentAssertions có thể cải thiện khả năng đọc của các assertion phức tạp trên các đối tượng phản hồi.

### #427. Làm thế nào để cô lập các bài kiểm thử tích hợp để tránh chúng can thiệp lẫn nhau qua database?
**Mức độ:** `Mid-level`

Sử dụng một database khác nhau cho mỗi lớp kiểm thử (qua một tên duy nhất trong chuỗi kết nối) hoặc dọn sạch database sau mỗi bài kiểm thử. Đối với SQLite trong bộ nhớ, tạo một kết nối mới cho mỗi bài kiểm thử đảm bảo cô lập hoàn toàn. Một cách tiếp cận khác là sử dụng các transaction được rollback sau mỗi bài kiểm thử, mặc dù điều này có thể làm phức tạp một số kịch bản. Cô lập hoàn toàn rất quan trọng cho các bài kiểm thử đáng tin cậy và có thể tái lập.

### #428. Làm thế nào để tạo một WebApplicationFactory tùy chỉnh có thể tái sử dụng cho nhiều lớp kiểm thử?
**Mức độ:** `Mid-level`

Tạo một lớp kế thừa từ WebApplicationFactory<TEntryPoint>, override ConfigureWebHost để cấu hình các service kiểm thử chung, sau đó dùng ICollectionFixture để chia sẻ instance này giữa nhiều lớp kiểm thử. Điều này tập trung hóa cấu hình kiểm thử (database kiểm thử, các service được mock, môi trường) và cải thiện khả năng bảo trì bằng cách tránh trùng lặp mã. Các bài kiểm thử sau đó có thể inject factory này qua constructor của lớp kiểm thử.

### #429. Làm thế nào để cấu hình môi trường kiểm thử (Development, Staging, v.v.) trong WebApplicationFactory?
**Mức độ:** `Mid-level`

Gọi builder.UseEnvironment trong phương thức ConfigureWebHost để thiết lập môi trường mong muốn (Development, Testing, Staging). Điều này cho phép tải các file cấu hình theo môi trường như appsettings.Testing.json và bật hoặc tắt một số hành vi nhất định dựa trên môi trường. Theo mặc định, WebApplicationFactory sử dụng môi trường Development, nhưng nên tạo một môi trường Testing chuyên dụng để tránh các hành vi không mong muốn.

### #430. Những nhược điểm chính của kiểm thử tích hợp so với unit test trong ASP.NET Core là gì?
**Mức độ:** `Mid-level`

Kiểm thử tích hợp chậm hơn vì chúng khởi tạo toàn bộ ứng dụng và các dependency của nó (database, service), làm tăng tổng thời gian thực thi. Chúng cũng khó debug hơn vì lỗi có thể đến từ bất kỳ thành phần nào trong chuỗi (middleware, service, database). Ngoài ra, chúng cần nhiều hạ tầng và cấu hình hơn. Tuy nhiên, chúng mang lại sự tin cậy cao hơn về hành vi tổng thể của ứng dụng, do đó bổ sung cho các unit test nhanh nhưng độc lập.
