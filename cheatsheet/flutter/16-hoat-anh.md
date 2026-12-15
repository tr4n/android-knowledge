# 16. Hoạt ảnh

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#312** (`Mid-level`) — AnimationController trong Flutter là gì?
- **#313** (`Mid-level`) — Tại sao nên dùng SingleTickerProviderStateMixin trong một State chứa AnimationController?
- **#314** (`Mid-level`) — Sự khác biệt giữa SingleTickerProviderStateMixin và TickerProviderStateMixin là gì?
- **#315** (`Mid-level`) — Tween trong Flutter là gì và dùng để làm gì?
- **#316** (`Mid-level`) — Làm thế nào để áp dụng một đường cong gia tốc (Curve) cho một hoạt ảnh Flutter?
- **#317** (`Mid-level`) — Sự khác biệt giữa hoạt ảnh ngầm định và tường minh trong Flutter là gì?
- **#318** (`Mid-level`) — Nên dùng widget nào để tự động tạo hoạt ảnh cho thay đổi kích thước và màu sắc của một container?
- **#319** (`Mid-level`) — Widget Hero hoạt động như thế nào cho các chuyển cảnh giữa các màn hình?
- **#320** (`Mid-level`) — AnimatedBuilder được dùng để làm gì trong một hoạt ảnh tường minh?
- **#321** (`Mid-level`) — Tại sao việc dispose một AnimationController lại quan trọng?
- **#322** (`Mid-level`) — Nên dùng Curve nào cho một hoạt ảnh tăng tốc dần ở đầu?
- **#323** (`Mid-level`) — Làm thế nào để lặp lại một hoạt ảnh vô hạn với AnimationController?
- **#324** (`Mid-level`) — Nên dùng widget nào để tạo hoạt ảnh mờ dần (fade) độ mờ một cách ngầm định?
- **#325** (`Mid-level`) — Làm thế nào để lắng nghe trạng thái của một hoạt ảnh để biết khi nào nó hoàn tất?
- **#326** (`Mid-level`) — Làm thế nào để tạo hoạt ảnh xoay với Transform.rotate và một AnimationController?
- **#327** (`Mid-level`) — TweenAnimationBuilder là gì và khi nào nên dùng nó?
- **#328** (`Mid-level`) — Làm thế nào để nối chuỗi nhiều hoạt ảnh theo trình tự (cái này sau cái kia)?
- **#329** (`Mid-level`) — Sự khác biệt giữa SlideTransition và AnimatedPositioned là gì?
- **#330** (`Mid-level`) — Làm thế nào để tạo hoạt ảnh cho nhiều thuộc tính cùng lúc với một AnimationController duy nhất?
- **#331** (`Mid-level`) — Lợi ích của việc dùng AnimatedSwitcher cho các chuyển đổi nội dung là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #312. AnimationController trong Flutter là gì?
**Mức độ:** `Mid-level`

AnimationController là đối tượng trung tâm điều khiển một hoạt ảnh trong Flutter. Nó tạo ra các giá trị từ 0.0 đến 1.0 trong một khoảng thời gian xác định, cho phép bắt đầu, dừng, đảo ngược hoặc lặp lại hoạt ảnh. Nó cần một TickerProvider (thông qua SingleTickerProviderStateMixin hoặc TickerProviderStateMixin) để đồng bộ các khung hình.

### #313. Tại sao nên dùng SingleTickerProviderStateMixin trong một State chứa AnimationController?
**Mức độ:** `Mid-level`

SingleTickerProviderStateMixin cung cấp một Ticker duy nhất cho State, cần thiết để AnimationController có thể đồng bộ các khung hình của nó với công cụ kết xuất. Ticker phát một tín hiệu ở mỗi khung hình (60 lần mỗi giây) để cập nhật giá trị hoạt ảnh. Dùng mixin này giúp tối ưu tài nguyên khi chỉ cần một controller.

### #314. Sự khác biệt giữa SingleTickerProviderStateMixin và TickerProviderStateMixin là gì?
**Mức độ:** `Mid-level`

SingleTickerProviderStateMixin được tối ưu cho một AnimationController duy nhất và sử dụng ít tài nguyên hơn. TickerProviderStateMixin cho phép tạo nhiều Ticker để quản lý nhiều AnimationController trong cùng một State. Dùng SingleTickerProviderStateMixin khi chỉ cần một controller, nếu không hãy chọn TickerProviderStateMixin.

### #315. Tween trong Flutter là gì và dùng để làm gì?
**Mức độ:** `Mid-level`

Một Tween (between) định nghĩa một dải giá trị giữa điểm bắt đầu (begin) và điểm kết thúc (end). Nó biến đổi các giá trị 0.0-1.0 của AnimationController thành các giá trị sử dụng được như màu sắc, kích thước, vị trí. Ví dụ, Tween(begin: 0.0, end: 200.0) chuyển 0.5 thành 100.0. Có các Tween chuyên biệt như ColorTween, SizeTween, v.v.

### #316. Làm thế nào để áp dụng một đường cong gia tốc (Curve) cho một hoạt ảnh Flutter?
**Mức độ:** `Mid-level`

Một Curve thay đổi tiến trình của hoạt ảnh để tạo ra các hiệu ứng tự nhiên. Nó được áp dụng bằng CurvedAnimation, nhận một parent (AnimationController) và một curve. Ví dụ: Curves.easeIn tăng tốc ở đầu, Curves.bounceOut nảy ở cuối. Curve biến đổi tiến trình tuyến tính 0.0-1.0 thành một đường cong phi tuyến.

### #317. Sự khác biệt giữa hoạt ảnh ngầm định và tường minh trong Flutter là gì?
**Mức độ:** `Mid-level`

Hoạt ảnh ngầm định (AnimatedContainer, AnimatedOpacity) tự động quản lý AnimationController bên trong. Chỉ cần thay đổi một thuộc tính và widget sẽ tạo hoạt ảnh cho quá trình chuyển đổi. Hoạt ảnh tường minh đòi hỏi tạo và quản lý AnimationController thủ công, cho phép kiểm soát nhiều hơn nhưng cần nhiều mã hơn.

### #318. Nên dùng widget nào để tự động tạo hoạt ảnh cho thay đổi kích thước và màu sắc của một container?
**Mức độ:** `Mid-level`

AnimatedContainer là widget lý tưởng để tự động tạo hoạt ảnh cho nhiều thuộc tính cùng lúc (kích thước, màu sắc, padding, margin, v.v.). Nó phát hiện thay đổi thuộc tính và tạo hoạt ảnh cho quá trình chuyển đổi trong khoảng thời gian đã chỉ định. Đây là hoạt ảnh ngầm định giúp đơn giản hóa mã rất nhiều so với AnimationController thủ công.

### #319. Widget Hero hoạt động như thế nào cho các chuyển cảnh giữa các màn hình?
**Mức độ:** `Mid-level`

Hero tạo ra một hoạt ảnh bay giữa hai màn hình bằng cách kết nối hai widget thông qua một tag giống nhau. Trong khi điều hướng, Flutter phát hiện các Hero có cùng tag và tự động tạo hoạt ảnh cho quá trình chuyển đổi vị trí và kích thước. Widget thực sự bay từ màn hình này sang màn hình khác, tạo ra sự liên tục trực quan mượt mà.

### #320. AnimatedBuilder được dùng để làm gì trong một hoạt ảnh tường minh?
**Mức độ:** `Mid-level`

AnimatedBuilder xây dựng lại child của nó ở mỗi khung hình hoạt ảnh mà không xây dựng lại toàn bộ cây widget. Nó nhận một Animation và một builder trả về widget cần tạo hoạt ảnh. Điều này tối ưu hiệu năng bằng cách cô lập việc xây dựng lại. Cách này tốt hơn một addListener trên controller vốn sẽ gọi setState ở mỗi khung hình.

### #321. Tại sao việc dispose một AnimationController lại quan trọng?
**Mức độ:** `Mid-level`

Một AnimationController phải được dispose trong phương thức dispose() của State để giải phóng tài nguyên của Ticker. Nếu không, Ticker tiếp tục phát tín hiệu ngay cả sau khi widget bị hủy, gây rò rỉ bộ nhớ và có thể gây lỗi nếu hoạt ảnh cố gắng sửa đổi một State đã bị dispose.

### #322. Nên dùng Curve nào cho một hoạt ảnh tăng tốc dần ở đầu?
**Mức độ:** `Mid-level`

Curves.easeIn tăng tốc dần ở đầu rồi duy trì tốc độ không đổi về cuối. Nó lý tưởng cho các phần tử bắt đầu chậm rồi tăng tốc. Ngược lại, Curves.easeOut chậm lại ở cuối, và Curves.easeInOut kết hợp cả hai hiệu ứng để chuyển động tự nhiên hơn.

### #323. Làm thế nào để lặp lại một hoạt ảnh vô hạn với AnimationController?
**Mức độ:** `Mid-level`

Phương thức repeat() của AnimationController chạy hoạt ảnh theo vòng lặp vô hạn. Nó có thể nhận một tham số reverse để luân phiên giữa tiến và lùi. forward() chạy một lần, reverse() chạy ngược một lần, và repeat() lặp vô hạn cho đến khi dừng thủ công hoặc controller bị hủy.

### #324. Nên dùng widget nào để tạo hoạt ảnh mờ dần (fade) độ mờ một cách ngầm định?
**Mức độ:** `Mid-level`

AnimatedOpacity tự động tạo hoạt ảnh cho các chuyển đổi độ mờ. Chỉ cần sửa đổi thuộc tính opacity và chỉ định một duration. Widget quản lý AnimationController bên trong. Cách này đơn giản hơn việc tạo một FadeTransition với AnimationController thủ công cho các trường hợp sử dụng cơ bản.

### #325. Làm thế nào để lắng nghe trạng thái của một hoạt ảnh để biết khi nào nó hoàn tất?
**Mức độ:** `Mid-level`

AnimationController cung cấp addStatusListener nhận một callback với AnimationStatus. Các trạng thái có thể có là: dismissed (vị trí 0), forward (đang tiến về 1), reverse (đang tiến về 0), completed (vị trí 1). Điều này cho phép kích hoạt hành động khi kết thúc hoạt ảnh hoặc nối chuỗi các hoạt ảnh.

### #326. Làm thế nào để tạo hoạt ảnh xoay với Transform.rotate và một AnimationController?
**Mức độ:** `Mid-level`

Để tạo hoạt ảnh xoay, hãy dùng một Tween với các giá trị radian (0 đến 2*pi cho một vòng đầy đủ) được nối với animate() trên controller. Trong AnimatedBuilder, dùng Transform.rotate với angle bằng giá trị hoạt ảnh. Điều này cho phép xoay bất kỳ widget nào một cách mượt mà.

### #327. TweenAnimationBuilder là gì và khi nào nên dùng nó?
**Mức độ:** `Mid-level`

TweenAnimationBuilder là một widget tạo hoạt ảnh tường minh mà không cần quản lý AnimationController thủ công. Nó nhận một Tween, một duration và một builder. Lý tưởng cho các hoạt ảnh một lần không cần kiểm soát tinh tế (tạm dừng, reverse). Nó tự động quản lý vòng đời của controller.

### #328. Làm thế nào để nối chuỗi nhiều hoạt ảnh theo trình tự (cái này sau cái kia)?
**Mức độ:** `Mid-level`

Để nối chuỗi hoạt ảnh, hãy dùng addStatusListener và chờ AnimationStatus.completed trước khi bắt đầu cái tiếp theo. Hoặc, dùng Interval với một controller duy nhất để chia dòng thời gian thành các đoạn. Mỗi Interval xác định khi nào một hoạt ảnh chạy trong dòng thời gian tổng thể (ví dụ: 0.0-0.5 rồi 0.5-1.0).

### #329. Sự khác biệt giữa SlideTransition và AnimatedPositioned là gì?
**Mức độ:** `Mid-level`

SlideTransition là một hoạt ảnh tường minh cần AnimationController và sử dụng một Offset tương đối so với kích thước widget. AnimatedPositioned là một hoạt ảnh ngầm định tự động tạo hoạt ảnh cho các thay đổi vị trí tuyệt đối (top, left, v.v.) bên trong một Stack. SlideTransition cho phép kiểm soát nhiều hơn, AnimatedPositioned đơn giản hơn.

### #330. Làm thế nào để tạo hoạt ảnh cho nhiều thuộc tính cùng lúc với một AnimationController duy nhất?
**Mức độ:** `Mid-level`

Một AnimationController duy nhất có thể điều khiển nhiều Tween. Tạo nhiều hoạt ảnh bằng cách nối Tween.animate() trên cùng một controller. Trong builder, dùng các giá trị hoạt ảnh khác nhau cho từng thuộc tính. Điều này đảm bảo đồng bộ hoàn hảo vì tất cả hoạt ảnh dùng chung một dòng thời gian.

### #331. Lợi ích của việc dùng AnimatedSwitcher cho các chuyển đổi nội dung là gì?
**Mức độ:** `Mid-level`

AnimatedSwitcher tự động tạo hoạt ảnh cho quá trình chuyển đổi giữa hai widget con khác nhau. Khi child thay đổi (được phát hiện qua key của nó), nó áp dụng một hoạt ảnh chuyển đổi (mặc định là fadeIn, có thể tùy chỉnh). Lý tưởng cho các thay đổi nội dung động như màn hình tải, trạng thái lỗi hoặc danh sách có hoạt ảnh.
