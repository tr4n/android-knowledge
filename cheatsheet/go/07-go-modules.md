# 07. Go Modules

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#126** (`Mid-level`) — go.mod trong một dự án Go là gì?
- **#127** (`Mid-level`) — Vai trò của file go.sum là gì?
- **#128** (`Mid-level`) — Làm thế nào để khởi tạo một module Go mới trong dự án?
- **#129** (`Mid-level`) — Lệnh 'go mod tidy' làm gì?
- **#130** (`Mid-level`) — Cú pháp semantic versioning trong go.mod là gì?
- **#131** (`Mid-level`) — Làm thế nào để thêm một dependency cụ thể bằng go get?
- **#132** (`Mid-level`) — Chỉ thị 'replace' trong go.mod được dùng để làm gì?
- **#133** (`Mid-level`) — Sự khác biệt giữa dependency trực tiếp và gián tiếp trong go.mod là gì?
- **#134** (`Mid-level`) — Làm thế nào để cập nhật tất cả dependencies lên phiên bản minor/patch mới nhất?
- **#135** (`Mid-level`) — Các module đã tải về được lưu trữ ở đâu?
- **#136** (`Mid-level`) — Sự khác biệt giữa 'go get' và 'go install' là gì?
- **#137** (`Mid-level`) — Làm thế nào để sử dụng vendoring với Go modules?
- **#138** (`Mid-level`) — Phiên bản 'v0.0.0-20230101120000-abcdef123456' trong go.mod có nghĩa là gì?
- **#139** (`Mid-level`) — Làm thế nào để buộc Go sử dụng một phiên bản Go cụ thể cho một module?
- **#140** (`Mid-level`) — Lợi ích của module proxy (GOPROXY) là gì?
- **#141** (`Mid-level`) — Làm thế nào để loại trừ một phiên bản cụ thể của một dependency?
- **#142** (`Mid-level`) — Lệnh nào hiển thị đồ thị dependency đầy đủ?
- **#143** (`Mid-level`) — Làm thế nào để quản lý các module riêng tư được host nội bộ?

---

## Câu hỏi & Câu trả lời nhanh

### #126. go.mod trong một dự án Go là gì?
**Mức độ:** `Mid-level`

File go.mod là file định nghĩa module Go. Nó chứa tên module, phiên bản Go yêu cầu và danh sách các dependencies trực tiếp cùng với phiên bản của chúng. Nó được tạo bằng 'go mod init' và cho phép quản lý dependencies một cách xác định, không giống như GOPATH cũ.

### #127. Vai trò của file go.sum là gì?
**Mức độ:** `Mid-level`

File go.sum chứa các checksum mật mã (hash) của tất cả dependencies trực tiếp và gián tiếp. Nó đảm bảo tính toàn vẹn và khả năng tái tạo của các bản build bằng cách xác minh rằng các dependencies đã tải về không bị thay đổi. Không giống go.mod chỉ liệt kê các dependencies trực tiếp, go.sum bao gồm tất cả dependencies bắc cầu.

### #128. Làm thế nào để khởi tạo một module Go mới trong dự án?
**Mức độ:** `Mid-level`

Lệnh 'go mod init <tên_module>' khởi tạo một module mới bằng cách tạo file go.mod. Tên module thường là đường dẫn repository (vd: github.com/user/project). Lệnh này nên được chạy ở thư mục gốc của dự án, chỉ một lần khi tạo module.

### #129. Lệnh 'go mod tidy' làm gì?
**Mức độ:** `Mid-level`

Lệnh 'go mod tidy' dọn dẹp file go.mod bằng cách thêm các dependencies bị thiếu được dùng trong code và loại bỏ các dependencies không dùng đến. Nó cũng cập nhật go.sum với checksum của các dependencies mới. Đây là lệnh nên chạy thường xuyên để duy trì tính nhất quán giữa code và các dependencies đã khai báo.

### #130. Cú pháp semantic versioning trong go.mod là gì?
**Mức độ:** `Mid-level`

Go sử dụng semantic versioning (semver) với định dạng v<MAJOR>.<MINOR>.<PATCH> (vd: v1.2.3). Các phiên bản major ≥2 phải bao gồm phiên bản major trong đường dẫn module (vd: github.com/user/project/v2). Các phiên bản v0.x.x và v1.x.x không có hậu tố phiên bản trong đường dẫn. Điều này cho phép import nhiều phiên bản major khác nhau cùng lúc.

### #131. Làm thế nào để thêm một dependency cụ thể bằng go get?
**Mức độ:** `Mid-level`

Lệnh 'go get <package>@<version>' thêm một dependency với phiên bản cụ thể. Bạn có thể dùng @latest cho phiên bản mới nhất, @v1.2.3 cho phiên bản chính xác, hoặc @commit_hash cho một commit cụ thể. Dependency được tự động thêm vào go.mod và code có thể được tải về module cache.

### #132. Chỉ thị 'replace' trong go.mod được dùng để làm gì?
**Mức độ:** `Mid-level`

Chỉ thị 'replace' cho phép thay thế một dependency bằng phiên bản khác hoặc đường dẫn local. Hữu ích để kiểm thử các sửa đổi local của một dependency (replace github.com/user/lib => ./local/lib), fork một dependency, hoặc tạm thời khắc phục một bug. Không nên dùng trong các thư viện đã phát hành vì nó ảnh hưởng đến tất cả người dùng module.

### #133. Sự khác biệt giữa dependency trực tiếp và gián tiếp trong go.mod là gì?
**Mức độ:** `Mid-level`

Dependency trực tiếp là một package được import trực tiếp trong code dự án. Dependency gián tiếp (được đánh dấu '// indirect') là dependency cấp hai, được dùng bởi một dependency trực tiếp nhưng không trực tiếp bởi code dự án. Các dependencies gián tiếp chỉ xuất hiện trong go.mod nếu cần để đảm bảo tính tương thích phiên bản.

### #134. Làm thế nào để cập nhật tất cả dependencies lên phiên bản minor/patch mới nhất?
**Mức độ:** `Mid-level`

Lệnh 'go get -u ./...' cập nhật tất cả dependencies trực tiếp lên phiên bản minor/patch tương thích mới nhất. Để chỉ cập nhật patch (an toàn hơn), dùng 'go get -u=patch ./...'. Các lệnh này tuân theo semantic versioning và không tự động cập nhật major, do đó tránh được breaking changes.

### #135. Các module đã tải về được lưu trữ ở đâu?
**Mức độ:** `Mid-level`

Các module đã tải về được lưu trong module cache, mặc định nằm ở $GOPATH/pkg/mod (thường là ~/go/pkg/mod). Cache này được chia sẻ giữa tất cả các dự án Go trên máy, tránh tải cùng một dependency nhiều lần. Bạn có thể dọn cache bằng 'go clean -modcache'.

### #136. Sự khác biệt giữa 'go get' và 'go install' là gì?
**Mức độ:** `Mid-level`

Từ Go 1.18, 'go get' chỉ được dùng để quản lý dependencies trong go.mod (thêm/cập nhật package). 'go install' biên dịch và cài đặt các binary vào $GOPATH/bin mà không sửa go.mod. Để cài một công cụ CLI, dùng 'go install package@version'. Để thêm một dependency vào dự án, dùng 'go get package@version'.

### #137. Làm thế nào để sử dụng vendoring với Go modules?
**Mức độ:** `Mid-level`

Lệnh 'go mod vendor' sao chép tất cả dependencies vào một thư mục vendor/ cục bộ. Điều này cho phép quản lý phiên bản dependencies cùng với code (hữu ích cho build offline hoặc môi trường hạn chế). Để dùng vendor khi build, thêm cờ '-mod=vendor' vào các lệnh go. Vendoring là tùy chọn với Go modules, không giống hệ thống GOPATH cũ.

### #138. Phiên bản 'v0.0.0-20230101120000-abcdef123456' trong go.mod có nghĩa là gì?
**Mức độ:** `Mid-level`

Đây là một pseudo-version được dùng cho một commit cụ thể không có tag phiên bản. Định dạng là vX.Y.Z-yyyymmddhhmmss-commit_hash. Nó được tạo tự động khi dùng 'go get package@commit_hash' hoặc cho các dependencies không có tag. Timestamp tương ứng với ngày commit, cho phép sắp xếp các pseudo-version theo thứ tự thời gian.

### #139. Làm thế nào để buộc Go sử dụng một phiên bản Go cụ thể cho một module?
**Mức độ:** `Mid-level`

Trong go.mod, chỉ thị 'go 1.21' chỉ định phiên bản Go tối thiểu cần thiết để biên dịch module. Nếu dùng phiên bản cũ hơn, việc biên dịch sẽ thất bại. Từ Go 1.21, cũng có thể dùng 'toolchain go1.21.3' để chỉ định một phiên bản toolchain chính xác. Điều này đảm bảo tính tương thích và việc sử dụng các tính năng của phiên bản được chỉ định.

### #140. Lợi ích của module proxy (GOPROXY) là gì?
**Mức độ:** `Mid-level`

GOPROXY (mặc định proxy.golang.org) đóng vai trò là cache trung tâm cho các Go module. Nó cải thiện tính khả dụng (các module vẫn có sẵn ngay cả khi repo nguồn bị xóa), tốc độ tải về và bảo mật (xác minh checksum qua GOSUMDB). Nó cũng cho phép làm việc trong môi trường doanh nghiệp với các proxy riêng để kiểm soát các dependencies được phép.

### #141. Làm thế nào để loại trừ một phiên bản cụ thể của một dependency?
**Mức độ:** `Mid-level`

Chỉ thị 'exclude' trong go.mod cho phép chặn một phiên bản cụ thể của một dependency (vd: exclude github.com/user/lib v1.2.3). Hữu ích để tránh các phiên bản lỗi hoặc dễ bị tấn công. Không giống 'replace', 'exclude' không chỉ định phần thay thế, Go sẽ tự động chọn một phiên bản tương thích khác. Chỉ thị này chỉ ảnh hưởng đến module hiện tại, không ảnh hưởng đến các dependencies bắc cầu.

### #142. Lệnh nào hiển thị đồ thị dependency đầy đủ?
**Mức độ:** `Mid-level`

Lệnh 'go mod graph' hiển thị đồ thị đầy đủ của tất cả dependencies trực tiếp và bắc cầu dưới dạng các cặp module1 module2. Hữu ích để gỡ lỗi xung đột phiên bản và hiểu một dependency bắc cầu đến từ đâu. Để có cái nhìn dễ đọc hơn, dùng 'go mod why <package>' để biết tại sao một dependency được yêu cầu.

### #143. Làm thế nào để quản lý các module riêng tư được host nội bộ?
**Mức độ:** `Mid-level`

Đối với các module riêng tư, cấu hình GOPRIVATE với các domain riêng (vd: GOPRIVATE=github.com/company/*). Điều này ngăn Go đi qua proxy công khai và gửi checksum đến GOSUMDB. Để xác thực Git, cấu hình thông tin đăng nhập qua SSH hoặc HTTPS với .netrc. Bạn cũng có thể dùng GONOPROXY và GONOSUMDB để kiểm soát chi tiết hơn.
