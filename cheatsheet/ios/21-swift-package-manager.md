# 21. Swift Package Manager

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 16
- **Phân bố mức độ:** Junior: 0 | Mid-level: 16 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#400** (`Mid-level`) — Tệp manifest chính bắt buộc để định nghĩa một Swift Package là gì?
- **#401** (`Mid-level`) — Làm thế nào để định nghĩa một executable target trong SPM?
- **#402** (`Mid-level`) — Sự khác biệt giữa target và product trong SPM là gì?
- **#403** (`Mid-level`) — Làm thế nào để khai báo một dependency từ xa trong SPM?
- **#404** (`Mid-level`) — Vai trò của các dependency cục bộ trong SPM là gì?
- **#405** (`Mid-level`) — Làm thế nào để bao gồm các tài nguyên không phải mã trong một package SPM?
- **#406** (`Mid-level`) — Chiến lược semantic versioning mà SPM sử dụng là gì?
- **#407** (`Mid-level`) — Làm thế nào để chỉ định một khoảng phiên bản tương thích trong một dependency?
- **#408** (`Mid-level`) — Tệp SPM nào khóa các phiên bản chính xác của dependency?
- **#409** (`Mid-level`) — Làm thế nào để tổ chức mã nguồn trong một package SPM?
- **#410** (`Mid-level`) — Vai trò của test target trong SPM là gì?
- **#411** (`Mid-level`) — Làm thế nào để định nghĩa các nền tảng được hỗ trợ bởi một package SPM?
- **#412** (`Mid-level`) — SPM xử lý các dependency bắc cầu như thế nào?
- **#413** (`Mid-level`) — Làm thế nào để phát hành một package SPM để phân phối?
- **#414** (`Mid-level`) — Làm thế nào để sử dụng các binary biên dịch sẵn trong SPM?
- **#415** (`Mid-level`) — Làm thế nào để giải quyết xung đột phiên bản dependency trong SPM?

---

## Câu hỏi & Câu trả lời nhanh

### #400. Tệp manifest chính bắt buộc để định nghĩa một Swift Package là gì?
**Mức độ:** `Mid-level`

Tệp Package.swift là manifest bắt buộc cho mọi Swift Package. Nó chứa metadata của package, dependencies, target và product. Nếu không có tệp này tại thư mục gốc của package, Xcode không thể nhận diện cấu trúc như một package hợp lệ.

### #401. Làm thế nào để định nghĩa một executable target trong SPM?
**Mức độ:** `Mid-level`

Một executable target tạo ra một ứng dụng hoặc công cụ dòng lệnh. Nó khác với library target ở chỗ tạo ra một binary thực thi độc lập. Các executable target cần một entry point hợp lệ (tệp main.swift hoặc @main) để biên dịch đúng cách. SPM sử dụng .executableTarget() trong Package.swift để định nghĩa loại target này.

### #402. Sự khác biệt giữa target và product trong SPM là gì?
**Mức độ:** `Mid-level`

Một target là một đơn vị biên dịch chứa mã nguồn, trong khi một product là sản phẩm có thể sử dụng được tạo ra từ một hoặc nhiều target. Một product hiển thị các target ra bên ngoài và xác định cách chúng được phân phối. Ví dụ, cùng một target có thể được hiển thị dưới dạng library tĩnh hoặc động tùy theo product. Sự tách biệt này mang lại tính linh hoạt trong việc phân phối mã đồng thời tập trung hóa logic biên dịch.

### #403. Làm thế nào để khai báo một dependency từ xa trong SPM?
**Mức độ:** `Mid-level`

Một dependency từ xa sử dụng một URL đến repository Git kèm theo yêu cầu phiên bản (from, exact, branch). SPM tự động tải mã nguồn từ repository được chỉ định và phân giải theo các ràng buộc phiên bản đã cung cấp. Cách tiếp cận phi tập trung này cho phép chia sẻ package giữa các dự án mà không cần sao chép cục bộ hay một registry trung tâm như CocoaPods.

### #404. Vai trò của các dependency cục bộ trong SPM là gì?
**Mức độ:** `Mid-level`

Các dependency cục bộ cho phép tham chiếu đến những package nằm trên hệ thống tệp cục bộ mà không cần internet. Chúng hỗ trợ phát triển nhiều package trên cùng một máy bằng đường dẫn tương đối hoặc tuyệt đối. Cách tiếp cận này đặc biệt hữu ích để kiểm thử các thay đổi cross-package trước khi phát hành lên repository từ xa, hoặc để làm việc đồng thời trên nhiều package phụ thuộc lẫn nhau.

### #405. Làm thế nào để bao gồm các tài nguyên không phải mã trong một package SPM?
**Mức độ:** `Mid-level`

SPM bao gồm các tài nguyên không phải mã bằng cách khai báo rõ ràng các tệp hoặc thư mục trong cấu hình tài nguyên của package. Các tài nguyên này có thể là hình ảnh, tệp JSON, template hoặc các asset khác. Nếu không khai báo rõ ràng, các tệp không phải mã sẽ không được sao chép vào bundle cuối cùng.

### #406. Chiến lược semantic versioning mà SPM sử dụng là gì?
**Mức độ:** `Mid-level`

SPM sử dụng semantic versioning (SemVer) với định dạng MAJOR.MINOR.PATCH. Các phiên bản MAJOR đưa ra những thay đổi không tương thích (breaking change), các phiên bản MINOR thêm tính năng tương thích ngược, và các phiên bản PATCH sửa lỗi mà không thay đổi API. Chiến lược này cho phép chỉ định các khoảng phiên bản tương thích cho dependency và đảm bảo các bản cập nhật nhỏ không làm hỏng mã hiện có.

### #407. Làm thế nào để chỉ định một khoảng phiên bản tương thích trong một dependency?
**Mức độ:** `Mid-level`

SPM cho phép chỉ định các khoảng phiên bản bằng các toán tử như from: để chấp nhận tất cả các phiên bản tương thích từ một phiên bản tối thiểu. Toán tử .upToNextMajor(from:) tự động chấp nhận các phiên bản MINOR và PATCH cho đến lần thay đổi MAJOR tiếp theo, đây là hành vi mặc định được khuyến nghị. Sự linh hoạt này cho phép tận dụng các bản cập nhật nhỏ và bản vá trong khi tránh các breaking change.

### #408. Tệp SPM nào khóa các phiên bản chính xác của dependency?
**Mức độ:** `Mid-level`

Tệp Package.resolved được SPM tự động tạo ra để khóa các phiên bản chính xác của những dependency đã được phân giải. Tệp này đảm bảo tất cả lập trình viên dùng cùng phiên bản dependency, bao gồm cả các dependency bắc cầu. Nó nên được commit vào repository để đảm bảo khả năng tái lập của build trên các máy khác nhau và tránh bất ngờ trong quá trình tích hợp liên tục.

### #409. Làm thế nào để tổ chức mã nguồn trong một package SPM?
**Mức độ:** `Mid-level`

SPM mong đợi một cấu trúc quy ước với thư mục Sources/ ở gốc, chứa các thư mục con cho mỗi target. Mỗi thư mục con tương ứng với một target được định nghĩa trong Package.swift và chứa các tệp Swift của target đó. Quy ước dựa trên cấu trúc thư mục này cho phép SPM tự động biên dịch mã mà không cần cấu hình thêm. Các bài kiểm thử được đặt trong một thư mục Tests/ riêng với cùng cấu trúc.

### #410. Vai trò của test target trong SPM là gì?
**Mức độ:** `Mid-level`

Test target (testTarget) cho phép viết unit test để xác thực mã của package. Chúng sử dụng framework XCTest và có thể phụ thuộc vào các target của package cần kiểm thử để import và kiểm thử mã của chúng. SPM tự động tích hợp các test này vào workflow build và cho phép chạy chúng bằng swift test hoặc từ Xcode. Điều này tạo điều kiện cho việc áp dụng phát triển hướng kiểm thử và tích hợp liên tục.

### #411. Làm thế nào để định nghĩa các nền tảng được hỗ trợ bởi một package SPM?
**Mức độ:** `Mid-level`

SPM cho phép chỉ định các nền tảng và phiên bản tối thiểu được hỗ trợ thông qua thuộc tính platforms trong Package.swift. Khai báo này dùng các giá trị như .iOS(.v15) hoặc .macOS(.v12) để định nghĩa yêu cầu triển khai. Nếu không có khai báo này, SPM dùng các phiên bản mặc định thận trọng rất cũ. Việc chỉ định rõ ràng các nền tảng cho phép sử dụng các API hiện đại và truyền đạt rõ ràng các điều kiện tiên quyết đến người dùng package.

### #412. SPM xử lý các dependency bắc cầu như thế nào?
**Mức độ:** `Mid-level`

SPM tự động phân giải các dependency bắc cầu mà không cần can thiệp thủ công. Khi package A phụ thuộc vào B mà B phụ thuộc vào C, SPM tự động tải và biên dịch C bằng cách phân tích toàn bộ đồ thị dependency. Tệp Package.resolved chứa tất cả các dependency bắc cầu đã được phân giải cùng với phiên bản chính xác của chúng. Việc phân giải tự động này đơn giản hóa đáng kể việc quản lý các đồ thị dependency phức tạp.

### #413. Làm thế nào để phát hành một package SPM để phân phối?
**Mức độ:** `Mid-level`

Để phát hành một package SPM, chỉ cần push mã lên một repository Git công khai (GitHub, GitLab, v.v.) và tạo các tag phiên bản ngữ nghĩa (git tag 1.0.0). SPM dùng các tag Git để xác định các phiên bản khả dụng. Người dùng sau đó có thể thêm package qua URL Git của nó mà không cần đăng ký trước. Cách tiếp cận phi tập trung này loại bỏ nhu cầu về một registry trung tâm như CocoaPods và đơn giản hóa đáng kể việc phát hành.

### #414. Làm thế nào để sử dụng các binary biên dịch sẵn trong SPM?
**Mức độ:** `Mid-level`

SPM hỗ trợ các binary target (binaryTarget) để phân phối các framework biên dịch sẵn ở định dạng .xcframework. Cách tiếp cận này giảm đáng kể thời gian biên dịch và bảo vệ mã nguồn độc quyền. Các binary có thể được phân phối qua URL từ xa hoặc đường dẫn cục bộ. SPM xác minh tính toàn vẹn của binary bằng một checksum bắt buộc để đảm bảo an toàn và ngăn ngừa hư hỏng.

### #415. Làm thế nào để giải quyết xung đột phiên bản dependency trong SPM?
**Mức độ:** `Mid-level`

Khi nhiều dependency yêu cầu các phiên bản không tương thích của cùng một package, SPM tạo ra một lỗi phân giải rõ ràng. Giải pháp là điều chỉnh các ràng buộc phiên bản trong Package.swift để tìm một phiên bản chung tương thích với tất cả các dependency. SPM tự động ưu tiên các phiên bản mới nhất trong các khoảng tương thích. Những xung đột không thể giải quyết đòi hỏi cập nhật các package phụ thuộc hoặc liên hệ với những người bảo trì chúng.
