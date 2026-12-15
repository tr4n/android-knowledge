# 19. Kiểm thử giao diện người dùng

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#366** (`Mid-level`) — Xác định vai trò chính của framework XCUITest trong phát triển iOS
- **#367** (`Mid-level`) — Định nghĩa vai trò của lớp XCUIApplication trong kiểm thử UI
- **#368** (`Mid-level`) — Giải thích quy trình ghi lại tương tác UI trong Xcode
- **#369** (`Mid-level`) — Mô tả tầm quan trọng của accessibility identifiers trong kiểm thử UI
- **#370** (`Mid-level`) — Xác định lợi ích của việc cấu hình accessibility identifiers trong quá trình phát triển
- **#371** (`Mid-level`) — Xác định cách sử dụng XCUIElementQuery để tìm các phần tử UI
- **#372** (`Mid-level`) — Giải thích vai trò của các assertion về sự tồn tại trong kiểm thử UI
- **#373** (`Mid-level`) — Phân tích cách triển khai các tương tác chạm và vuốt với XCUITest
- **#374** (`Mid-level`) — Xác định cách nhập văn bản vào trường văn bản với XCUITest
- **#375** (`Mid-level`) — Giải thích cách sử dụng predicate để lọc các phần tử UI
- **#376** (`Mid-level`) — Phân tích các chiến lược để chờ cho đến khi một phần tử khả dụng
- **#377** (`Mid-level`) — Xác định cách xác thực các thuộc tính và đặc tính của phần tử UI
- **#378** (`Mid-level`) — Phân tích cách kiểm thử alert và action sheet với XCUITest
- **#379** (`Mid-level`) — Đánh giá ưu điểm và hạn chế của screenshot testing
- **#380** (`Mid-level`) — Xác định cách triển khai mẫu Page Object Model cho các bài kiểm thử UI
- **#381** (`Mid-level`) — Phân tích các chiến lược để cải thiện tính ổn định và độ tin cậy của kiểm thử UI
- **#382** (`Mid-level`) — Xác định các phương pháp tốt nhất để tích hợp kiểm thử UI vào pipeline CI/CD
- **#383** (`Mid-level`) — Đánh giá cách quản lý dữ liệu kiểm thử và các phụ thuộc bên ngoài trong kiểm thử UI

---

## Câu hỏi & Câu trả lời nhanh

### #366. Xác định vai trò chính của framework XCUITest trong phát triển iOS
**Mức độ:** `Mid-level`

XCUITest cho phép tự động hóa kiểm thử giao diện người dùng bằng cách mô phỏng các tương tác thực của người dùng. Framework này được tích hợp vào Xcode và cung cấp một API để truy cập các phần tử UI, thực hiện cử chỉ và xác thực kết quả mong đợi mà không cần can thiệp thủ công.

### #367. Định nghĩa vai trò của lớp XCUIApplication trong kiểm thử UI
**Mức độ:** `Mid-level`

XCUIApplication đại diện cho ứng dụng được kiểm thử và đóng vai trò là điểm truy cập chính để tương tác với nó. Nó cho phép khởi chạy ứng dụng, truy cập hệ thống phân cấp phần tử UI thông qua các truy vấn, và điều hướng giữa các màn hình và trạng thái khác nhau của ứng dụng.

### #368. Giải thích quy trình ghi lại tương tác UI trong Xcode
**Mức độ:** `Mid-level`

Việc ghi lại UI trong Xcode tự động tạo mã kiểm thử bằng cách thực hiện thủ công các thao tác trên ứng dụng. Xcode ghi lại các cử chỉ, nhập liệu văn bản và điều hướng, sau đó tạo mã XCUITest tương đương mà các nhà phát triển có thể tinh chỉnh và tái sử dụng cho kiểm thử tự động.

### #369. Mô tả tầm quan trọng của accessibility identifiers trong kiểm thử UI
**Mức độ:** `Mid-level`

Accessibility identifiers cho phép nhận diện duy nhất và đáng tin cậy các phần tử UI trong kiểm thử. Khác với việc tìm kiếm dựa trên văn bản hoặc thứ tự, accessibility identifiers vẫn ổn định và không bị ảnh hưởng bởi các thay đổi giao diện, làm tăng tính bền vững của kiểm thử.

### #370. Xác định lợi ích của việc cấu hình accessibility identifiers trong quá trình phát triển
**Mức độ:** `Mid-level`

Cấu hình accessibility identifiers ngay từ đầu quá trình phát triển giúp dễ dàng tạo các bài kiểm thử bền vững và dễ bảo trì. Điều này tránh được các tìm kiếm dễ vỡ dựa trên các thuộc tính thay đổi, cải thiện sự cộng tác giữa nhà phát triển và người kiểm thử, và cho phép phát hiện nhanh các hồi quy hình ảnh mà không cần sửa đổi mã kiểm thử.

### #371. Xác định cách sử dụng XCUIElementQuery để tìm các phần tử UI
**Mức độ:** `Mid-level`

XCUIElementQuery là một API cho phép truy vấn các phần tử UI dựa trên thuộc tính, loại và đặc tính của chúng. Nó hỗ trợ các truy vấn chuỗi để điều hướng qua hệ thống phân cấp UI và áp dụng các bộ lọc dựa trên predicate để cô lập các phần tử cụ thể đáp ứng những điều kiện nhất định.

### #372. Giải thích vai trò của các assertion về sự tồn tại trong kiểm thử UI
**Mức độ:** `Mid-level`

Các assertion về sự tồn tại xác minh rằng một phần tử UI có mặt hay vắng mặt tại một thời điểm nhất định trong bài kiểm thử. Chúng xác thực rằng ứng dụng hiển thị đúng các phần tử trong đúng điều kiện, điều này là cốt yếu để đảm bảo logic điều hướng và các chuyển đổi trạng thái hoạt động chính xác.

### #373. Phân tích cách triển khai các tương tác chạm và vuốt với XCUITest
**Mức độ:** `Mid-level`

XCUITest cung cấp các phương thức chuyên dụng để mô phỏng các tương tác chạm phổ biến: phương thức tap thực hiện một thao tác chạm đơn giản trên một phần tử, trong khi phương thức swipe mô phỏng một cử chỉ vuốt theo một hướng nhất định. Những tương tác này cho phép kiểm thử việc điều hướng bằng cử chỉ và phản ứng của giao diện với các sự kiện chạm.

### #374. Xác định cách nhập văn bản vào trường văn bản với XCUITest
**Mức độ:** `Mid-level`

Để nhập văn bản vào một trường, trước tiên cần xác định phần tử TextField thông qua XCUIElementQuery, sau đó sử dụng phương thức typeText và truyền vào chuỗi cần nhập. Trước khi nhập, nên đảm bảo trường đó đang được focus hoặc chạm vào nó một cách rõ ràng để tránh lỗi.

### #375. Giải thích cách sử dụng predicate để lọc các phần tử UI
**Mức độ:** `Mid-level`

Predicate cho phép tạo các bộ lọc phức tạp để cô lập các phần tử UI khớp với các tiêu chí cụ thể. Chúng sử dụng cú pháp khai báo để biểu đạt các điều kiện logic, chẳng hạn như tìm một nút với nhãn cụ thể hoặc một trường với giá trị nhất định, làm cho các truy vấn linh hoạt và chính xác hơn.

### #376. Phân tích các chiến lược để chờ cho đến khi một phần tử khả dụng
**Mức độ:** `Mid-level`

Việc chờ một phần tử trở nên khả dụng là rất quan trọng để tránh các kết quả âm tính giả. Các chiến lược bao gồm sử dụng waitForExistence với một thời gian chờ, triển khai các vòng lặp với XCTest.expectation cho các điều kiện bất đồng bộ, hoặc cấu hình các timeout phù hợp. Những cách tiếp cận này đảm bảo các bài kiểm thử không thất bại do vấn đề thời gian.

### #377. Xác định cách xác thực các thuộc tính và đặc tính của phần tử UI
**Mức độ:** `Mid-level`

Để xác thực các thuộc tính và đặc tính, cần truy cập các thuộc tính của phần tử như label, value, enabled, selected, sau đó so sánh chúng với các giá trị mong đợi thông qua các assertion. XCUIElement cung cấp các thuộc tính như isEnabled và isSelected có thể được kiểm thử trực tiếp để đảm bảo giao diện đang ở trạng thái mong đợi.

### #378. Phân tích cách kiểm thử alert và action sheet với XCUITest
**Mức độ:** `Mid-level`

Để kiểm thử alert và action sheet, cần xác định các phần tử hộp thoại thông qua XCUIElementQuery, định vị các nút theo nhãn của chúng, sau đó chạm vào tùy chọn mong muốn. XCUITest cũng cung cấp các thuộc tính để xác minh xem một alert có hiển thị hay không, cho phép xác thực rằng ứng dụng hiển thị đúng thông báo trong đúng hoàn cảnh.

### #379. Đánh giá ưu điểm và hạn chế của screenshot testing
**Mức độ:** `Mid-level`

Screenshot testing tự động so sánh các ảnh chụp màn hình hiện tại với các hình ảnh tham chiếu để phát hiện những thay đổi hình ảnh ngoài dự kiến. Ưu điểm: dễ dàng phát hiện các hồi quy hình ảnh. Hạn chế: nhạy cảm với các biến thể nhỏ về hình thức, cần bảo trì các hình ảnh tham chiếu, và có thể tạo ra các kết quả dương tính giả trên các độ phân giải hoặc hướng màn hình khác nhau.

### #380. Xác định cách triển khai mẫu Page Object Model cho các bài kiểm thử UI
**Mức độ:** `Mid-level`

Page Object Model tổ chức các bài kiểm thử bằng cách tạo các lớp đại diện cho mỗi màn hình hoặc trang của ứng dụng. Mỗi lớp đóng gói các truy vấn phần tử và các tương tác liên quan, tách logic kiểm thử khỏi cấu trúc UI. Điều này cải thiện khả năng bảo trì: nếu giao diện thay đổi, chỉ cần cập nhật lớp Page Object, không phải tất cả các bài kiểm thử.

### #381. Phân tích các chiến lược để cải thiện tính ổn định và độ tin cậy của kiểm thử UI
**Mức độ:** `Mid-level`

Tính ổn định của kiểm thử bao gồm nhiều thực hành: sử dụng accessibility identifiers ổn định, triển khai các timeout phù hợp thay vì độ trễ cố định, cô lập dữ liệu kiểm thử, tránh các assertion hình ảnh dễ vỡ, và giảm các phụ thuộc bên ngoài. Ngoài ra, chạy kiểm thử trong các môi trường nhất quán và giám sát tính không ổn định (flakiness) giúp xác định và khắc phục các nguồn gây mất ổn định.

### #382. Xác định các phương pháp tốt nhất để tích hợp kiểm thử UI vào pipeline CI/CD
**Mức độ:** `Mid-level`

Việc tích hợp kiểm thử UI vào CI/CD đòi hỏi song song hóa việc thực thi để giảm thời gian, sử dụng trình giả lập hoặc thiết bị ảo để tái lập được, cấu hình các báo cáo chi tiết với video và log khi thất bại, cô lập các bài kiểm thử phụ thuộc vào trạng thái bên ngoài, và chạy chúng vào những thời điểm chiến lược thay vì mỗi lần commit để tối ưu hóa tài nguyên.

### #383. Đánh giá cách quản lý dữ liệu kiểm thử và các phụ thuộc bên ngoài trong kiểm thử UI
**Mức độ:** `Mid-level`

Việc quản lý dữ liệu kiểm thử và các phụ thuộc bên ngoài là rất quan trọng đối với tính ổn định. Các phương pháp tốt nhất bao gồm sử dụng fixture hoặc mock cho các phụ thuộc bên ngoài, chuẩn bị dữ liệu kiểm thử nhất quán và được cô lập trước mỗi bài kiểm thử, dọn dẹp trạng thái sau khi thực thi, và tránh các lệnh gọi thực đến các dịch vụ bên ngoài trong quá trình kiểm thử. Điều này đảm bảo các bài kiểm thử có thể tái lập và độc lập với các yếu tố bên ngoài.
