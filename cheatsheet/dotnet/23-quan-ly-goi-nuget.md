# 23. Quản lý gói NuGet

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 16
- **Phân bố mức độ:** Junior: 0 | Mid-level: 16 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#447** (`Mid-level`) — Gói NuGet là gì?
- **#448** (`Mid-level`) — Định dạng nào được khuyến nghị để quản lý tham chiếu gói trong các dự án .NET hiện đại?
- **#449** (`Mid-level`) — Nguồn gói NuGet công khai mặc định là gì?
- **#450** (`Mid-level`) — Làm thế nào để thêm một gói NuGet vào dự án bằng dòng lệnh .NET CLI?
- **#451** (`Mid-level`) — Phụ thuộc bắc cầu trong ngữ cảnh NuGet là gì?
- **#452** (`Mid-level`) — Lệnh nào khôi phục các gói NuGet của một dự án hoặc solution?
- **#453** (`Mid-level`) — Ràng buộc phiên bản [1.0,2.0) trong một tham chiếu PackageReference có nghĩa là gì?
- **#454** (`Mid-level`) — Ba thành phần của semantic versioning (SemVer) theo thứ tự là gì?
- **#455** (`Mid-level`) — Làm thế nào để liệt kê các gói NuGet có bản cập nhật khả dụng trong một dự án?
- **#456** (`Mid-level`) — Vai trò của tệp packages.lock.json trong một dự án .NET là gì?
- **#457** (`Mid-level`) — Sự khác biệt giữa phiên bản floating và phiên bản cố định là gì?
- **#458** (`Mid-level`) — Lệnh nào tạo một gói NuGet từ một dự án .NET?
- **#459** (`Mid-level`) — Khi nào nên dùng tệp .nuspec tùy chỉnh khi tạo một gói?
- **#460** (`Mid-level`) — Lệnh nào xuất bản một gói NuGet lên một nguồn từ xa?
- **#461** (`Mid-level`) — Làm thế nào để cấu hình một nguồn gói NuGet riêng tư trong một dự án?
- **#462** (`Mid-level`) — NuGet giải quyết xung đột như thế nào khi nhiều gói yêu cầu các phiên bản khác nhau của cùng một phụ thuộc?

---

## Câu hỏi & Câu trả lời nhanh

### #447. Gói NuGet là gì?
**Mức độ:** `Mid-level`

Gói NuGet là một kho lưu trữ ZIP với phần mở rộng .nupkg chứa mã đã biên dịch (DLL), các tệp liên quan và một manifest mô tả nội dung cùng metadata của gói. Đây là cơ chế tiêu chuẩn để phân phối và chia sẻ mã có thể tái sử dụng trong hệ sinh thái .NET. Các gói có thể được lưu trữ trên nuget.org hoặc trên các nguồn riêng tư để thuận tiện cho việc tái sử dụng trong một tổ chức.

### #448. Định dạng nào được khuyến nghị để quản lý tham chiếu gói trong các dự án .NET hiện đại?
**Mức độ:** `Mid-level`

PackageReference là định dạng quản lý gói NuGet hiện đại, được giới thiệu cùng .NET Core và được khuyến nghị cho tất cả các dự án mới. Khác với packages.config, nó lưu trữ tham chiếu trực tiếp trong tệp .csproj, cung cấp khả năng quản lý phụ thuộc bắc cầu tốt hơn, khôi phục nhanh hơn và tích hợp MSBuild gốc. Định dạng này cũng đơn giản hóa việc cập nhật gói và giảm xung đột merge.

### #449. Nguồn gói NuGet công khai mặc định là gì?
**Mức độ:** `Mid-level`

nuget.org là thư viện gói NuGet công khai chính thức, lưu trữ hàng trăm nghìn gói miễn phí và mã nguồn mở. Đây là nguồn được cấu hình mặc định trong các công cụ .NET và Visual Studio. Các nhà phát triển cũng có thể cấu hình các nguồn riêng tư như Azure Artifacts hoặc GitHub Packages để lưu trữ các gói nội bộ của tổ chức mình.

### #450. Làm thế nào để thêm một gói NuGet vào dự án bằng dòng lệnh .NET CLI?
**Mức độ:** `Mid-level`

Lệnh dotnet add package cho phép thêm một tham chiếu gói vào tệp .csproj của dự án hiện tại. Nó tự động tải gói từ các nguồn đã cấu hình và thêm mục PackageReference phù hợp. Có thể chỉ định một phiên bản cụ thể với tùy chọn --version, nếu không phiên bản ổn định mới nhất sẽ được dùng theo mặc định.

### #451. Phụ thuộc bắc cầu trong ngữ cảnh NuGet là gì?
**Mức độ:** `Mid-level`

Phụ thuộc bắc cầu là một gói mà một gói khác được dự án tham chiếu trực tiếp phụ thuộc vào. Ví dụ, nếu dự án tham chiếu gói A vốn phụ thuộc vào gói B, thì B là phụ thuộc bắc cầu. Định dạng PackageReference tự động quản lý các phụ thuộc bắc cầu này, khác với packages.config vốn yêu cầu khai báo rõ ràng.

### #452. Lệnh nào khôi phục các gói NuGet của một dự án hoặc solution?
**Mức độ:** `Mid-level`

Lệnh dotnet restore tải xuống và cài đặt tất cả các gói NuGet được tham chiếu trong các tệp .csproj của solution hoặc dự án. Lệnh này thường được thực thi tự động trong quá trình build với dotnet build. Việc khôi phục sử dụng các nguồn được cấu hình trong nuget.config và lưu các gói vào bộ nhớ đệm toàn cục của người dùng.

### #453. Ràng buộc phiên bản [1.0,2.0) trong một tham chiếu PackageReference có nghĩa là gì?
**Mức độ:** `Mid-level`

Ký hiệu [1.0,2.0) sử dụng quy ước khoảng toán học: dấu ngoặc vuông [ bao gồm cận và dấu ngoặc tròn ) loại trừ nó. Do đó ràng buộc này chấp nhận các phiên bản lớn hơn hoặc bằng 1.0 và nhỏ hơn 2.0 một cách nghiêm ngặt. Cú pháp này hữu ích để chấp nhận các bản cập nhật minor và patch trong khi tránh các thay đổi major có thể không tương thích.

### #454. Ba thành phần của semantic versioning (SemVer) theo thứ tự là gì?
**Mức độ:** `Mid-level`

Semantic versioning (SemVer) sử dụng định dạng Major.Minor.Patch. Phiên bản major thay đổi khi có sửa đổi API không tương thích, phiên bản minor khi thêm tính năng tương thích ngược, và patch cho các bản sửa lỗi tương thích ngược. Quy ước này cho phép người dùng hiểu tác động của các bản cập nhật và định nghĩa các ràng buộc phiên bản phù hợp.

### #455. Làm thế nào để liệt kê các gói NuGet có bản cập nhật khả dụng trong một dự án?
**Mức độ:** `Mid-level`

Lệnh dotnet list package --outdated hiển thị tất cả các gói trong dự án có phiên bản mới hơn khả dụng. Nó cho biết phiên bản hiện tại, phiên bản được yêu cầu mới nhất và phiên bản khả dụng mới nhất. Lệnh này rất cần thiết để giữ các phụ thuộc luôn được cập nhật và xác định các gói cần được chú ý về bảo mật.

### #456. Vai trò của tệp packages.lock.json trong một dự án .NET là gì?
**Mức độ:** `Mid-level`

Tệp packages.lock.json khóa các phiên bản chính xác của tất cả các gói, bao gồm cả phụ thuộc bắc cầu, đảm bảo các bản build có thể tái tạo. Nó được tạo bằng cách bật RestorePackagesWithLockFile trong .csproj. Trong quá trình khôi phục, NuGet kiểm tra các phiên bản khớp với lockfile, ngăn chặn những bất ngờ từ việc tự động cập nhật phụ thuộc bắc cầu.

### #457. Sự khác biệt giữa phiên bản floating và phiên bản cố định là gì?
**Mức độ:** `Mid-level`

Phiên bản cố định chỉ định một phiên bản chính xác như 1.2.3, đảm bảo sử dụng đúng phiên bản đó. Phiên bản floating sử dụng ký tự đại diện hoặc phạm vi như 1.* hoặc 1.2.*, cho phép NuGet tự động chọn phiên bản phù hợp mới nhất. Phiên bản cố định mang lại sự ổn định cao hơn trong khi phiên bản floating tạo điều kiện cho việc cập nhật tự động.

### #458. Lệnh nào tạo một gói NuGet từ một dự án .NET?
**Mức độ:** `Mid-level`

Lệnh dotnet pack biên dịch dự án và tạo một tệp .nupkg trong thư mục đầu ra. Metadata của gói đến từ các thuộc tính MSBuild được định nghĩa trong .csproj như PackageId, Version, Authors, v.v. Có thể tùy chỉnh cấu hình bằng tệp .nuspec hoặc bằng cách truyền các tham số như -c Release để build tối ưu.

### #459. Khi nào nên dùng tệp .nuspec tùy chỉnh khi tạo một gói?
**Mức độ:** `Mid-level`

Tệp .nuspec tùy chỉnh hữu ích cho các kịch bản nâng cao khi các thuộc tính MSBuild trong .csproj không đủ. Điều này bao gồm việc đóng gói các dự án non-SDK, bao gồm các tệp tùy ý như script hoặc công cụ, định nghĩa các phụ thuộc có điều kiện theo target framework, hoặc tạo các gói nội dung không có assembly. Đối với các dự án SDK tiêu chuẩn, các thuộc tính .csproj thường là đủ.

### #460. Lệnh nào xuất bản một gói NuGet lên một nguồn từ xa?
**Mức độ:** `Mid-level`

Lệnh dotnet nuget push tải một tệp .nupkg lên một nguồn NuGet như nuget.org hoặc một feed riêng tư. Phải chỉ định đường dẫn gói và nguồn đích bằng --source. Việc xác thực thường được thực hiện qua một khóa API cung cấp bằng --api-key. Đối với nuget.org, khóa API được lấy từ tài khoản người dùng trên trang web.

### #461. Làm thế nào để cấu hình một nguồn gói NuGet riêng tư trong một dự án?
**Mức độ:** `Mid-level`

Việc cấu hình các nguồn NuGet được thực hiện trong tệp nuget.config đặt ở thư mục gốc của dự án hoặc solution. Tệp XML này cho phép định nghĩa các nguồn bổ sung với URL và thông tin xác thực của chúng nếu cần. Các nguồn riêng tư như Azure Artifacts hoặc GitHub Packages thường yêu cầu xác thực bằng token. Tệp nuget.config có thể được quản lý phiên bản để chia sẻ cấu hình trong nhóm.

### #462. NuGet giải quyết xung đột như thế nào khi nhiều gói yêu cầu các phiên bản khác nhau của cùng một phụ thuộc?
**Mức độ:** `Mid-level`

NuGet sử dụng chiến lược "gần nhất thắng" (nearest wins): phiên bản được yêu cầu bởi gói gần nhất trong đồ thị phụ thuộc sẽ được chọn. Nếu nhiều gói ở cùng cấp độ yêu cầu các phiên bản khác nhau, phiên bản tương thích cao nhất sẽ được chọn. Có thể buộc một phiên bản cụ thể bằng cách thêm một tham chiếu trực tiếp đến gói trong dự án chính.
