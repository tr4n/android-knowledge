# 20. Xcode & Hệ thống Build

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 16
- **Phân bố mức độ:** Junior: 0 | Mid-level: 16 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#384** (`Mid-level`) — Mục đích của cấu hình Debug so với Release là gì?
- **#385** (`Mid-level`) — Các thành phần chính hiển thị trong project navigator của Xcode là gì?
- **#386** (`Mid-level`) — Vai trò của scheme trong một project Xcode là gì?
- **#387** (`Mid-level`) — Làm thế nào để thêm một target mới vào project Xcode?
- **#388** (`Mid-level`) — Tầm quan trọng của code signing trong chu trình phát triển iOS là gì?
- **#389** (`Mid-level`) — Mối quan hệ giữa provisioning profile và target của app là gì?
- **#390** (`Mid-level`) — Vai trò của build phases trong Xcode là gì?
- **#391** (`Mid-level`) — Mục đích của build settings là gì?
- **#392** (`Mid-level`) — Làm thế nào để quản lý nhiều build configuration (Debug, Release, Staging)?
- **#393** (`Mid-level`) — Các bước để phân phối một app ở phiên bản beta qua TestFlight là gì?
- **#394** (`Mid-level`) — Thông tin gì được lưu trữ trong một provisioning profile?
- **#395** (`Mid-level`) — App thinning trong bối cảnh phân phối iOS là gì?
- **#396** (`Mid-level`) — Tầm quan trọng của symbolication đối với chẩn đoán crash là gì?
- **#397** (`Mid-level`) — Lợi ích của việc sử dụng Xcode Cloud cho continuous integration là gì?
- **#398** (`Mid-level`) — Quy trình để triển khai một app lên production qua App Store là gì?
- **#399** (`Mid-level`) — Làm thế nào để quản lý hiệu quả chứng chỉ và provisioning profile trong một nhóm?

---

## Câu hỏi & Câu trả lời nhanh

### #384. Mục đích của cấu hình Debug so với Release là gì?
**Mức độ:** `Mid-level`

Debug ưu tiên chẩn đoán bằng cách giữ lại các symbol và tắt tối ưu hóa để dễ debug. Release tối ưu hiệu năng bằng cách loại bỏ các symbol không cần thiết và áp dụng các tối ưu hóa của compiler cho việc phân phối.

### #385. Các thành phần chính hiển thị trong project navigator của Xcode là gì?
**Mức độ:** `Mid-level`

Navigator hiển thị cấu trúc phân cấp với project gốc chứa các target, nhóm file, tài nguyên và framework. Cách tổ chức này cho phép điều hướng và quản lý tất cả các thành phần của project một cách logic.

### #386. Vai trò của scheme trong một project Xcode là gì?
**Mức độ:** `Mid-level`

Một scheme có tên đóng gói các chỉ dẫn để build, chạy, kiểm thử và archive project. Nó liên kết các target với các action và cấu hình cụ thể, cho phép quản lý nhiều biến thể như production và staging.

### #387. Làm thế nào để thêm một target mới vào project Xcode?
**Mức độ:** `Mid-level`

Thêm một target bao gồm việc tạo một mục mới trong danh sách target của project với các tham số build và tài nguyên riêng. Mỗi target có thể sử dụng các file nguồn khác nhau và có cấu hình riêng tùy theo mục đích.

### #388. Tầm quan trọng của code signing trong chu trình phát triển iOS là gì?
**Mức độ:** `Mid-level`

Code signing xác thực ứng dụng và cho phép cài đặt nó trên các thiết bị iOS. Nó bao gồm chứng chỉ development, định danh duy nhất và provisioning profile để thiết lập sự tin cậy giữa nhà phát triển và Apple.

### #389. Mối quan hệ giữa provisioning profile và target của app là gì?
**Mức độ:** `Mid-level`

Một provisioning profile liên kết định danh app với các thiết bị và chứng chỉ được ủy quyền. Nó cho phép một target app triển khai trên các thiết bị cụ thể bằng cách xác thực rằng app, chứng chỉ và thiết bị đã được đăng ký với Apple.

### #390. Vai trò của build phases trong Xcode là gì?
**Mức độ:** `Mid-level`

Build phases điều phối các bước trong quá trình biên dịch: biên dịch source, liên kết framework, sao chép tài nguyên và thực thi các script tùy chỉnh. Mỗi phase thực thi theo một thứ tự cụ thể để tạo ra app cuối cùng.

### #391. Mục đích của build settings là gì?
**Mức độ:** `Mid-level`

Build settings kiểm soát hành vi của compiler và linker, chẳng hạn như mức tối ưu hóa, đường dẫn tìm kiếm và flag. Chúng thay đổi theo cấu hình (Debug/Release) để điều chỉnh quá trình phù hợp với các mục tiêu cụ thể.

### #392. Làm thế nào để quản lý nhiều build configuration (Debug, Release, Staging)?
**Mức độ:** `Mid-level`

Duy trì nhiều cấu hình bao gồm việc định nghĩa các tham số riêng cho Debug, Release và có thể là Staging. Điều này cho phép quản lý sự khác biệt giữa các môi trường trong khi tái sử dụng mã nguồn chung và giúp việc chuyển sang production dễ dàng hơn.

### #393. Các bước để phân phối một app ở phiên bản beta qua TestFlight là gì?
**Mức độ:** `Mid-level`

Phân phối beta bao gồm việc archive target, ký bằng provisioning profile phù hợp và tải lên TestFlight. Các bước này đảm bảo phiên bản beta được xác thực, có thể kiểm thử trên các thiết bị được ủy quyền và sẵn sàng cho người kiểm thử bên ngoài.

### #394. Thông tin gì được lưu trữ trong một provisioning profile?
**Mức độ:** `Mid-level`

Một provisioning profile chứa định danh app, các chứng chỉ development, định danh của các thiết bị được ủy quyền và entitlements. Thông tin này cho phép Xcode xác thực rằng app có thể chạy trên các thiết bị được chỉ định.

### #395. App thinning trong bối cảnh phân phối iOS là gì?
**Mức độ:** `Mid-level`

App thinning tối ưu hóa việc phân phối bằng cách chỉ cung cấp các asset cần thiết cho mỗi thiết bị dựa trên kiến trúc và khả năng của nó. Điều này bao gồm slicing cho các kiến trúc khác nhau, loại bỏ các tài nguyên không dùng đến và tải theo nhu cầu.

### #396. Tầm quan trọng của symbolication đối với chẩn đoán crash là gì?
**Mức độ:** `Mid-level`

Symbolication chuyển đổi các địa chỉ bộ nhớ thô thành tên hàm và tên file nguồn. Nó cần các file dSYM được tạo trong quá trình biên dịch và cho phép phân tích crash report để xác định chính xác nơi app bị crash.

### #397. Lợi ích của việc sử dụng Xcode Cloud cho continuous integration là gì?
**Mức độ:** `Mid-level`

Xcode Cloud tự động hóa các build, kiểm thử và phân phối trực tiếp từ Xcode. Nó cung cấp một môi trường build trên cloud an toàn, giảm công việc thủ công, tạo điều kiện cộng tác và đảm bảo tính nhất quán của build mà không cần hạ tầng cục bộ phức tạp.

### #398. Quy trình để triển khai một app lên production qua App Store là gì?
**Mức độ:** `Mid-level`

Triển khai production bao gồm việc archive target với cấu hình Release, xác thực chứng chỉ distribution và provisioning profile, tải lên App Store và quản lý việc nộp đang chờ Apple phê duyệt.

### #399. Làm thế nào để quản lý hiệu quả chứng chỉ và provisioning profile trong một nhóm?
**Mức độ:** `Mid-level`

Quản lý chứng chỉ trong nhóm đòi hỏi chia sẻ chứng chỉ development qua các hệ thống an toàn, duy trì quy ước đặt tên rõ ràng, gia hạn định kỳ các chứng chỉ hết hạn và lập tài liệu cho profile của từng target và môi trường.
