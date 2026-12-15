# 03. Kiến thức cơ bản về UIKit

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#41** (`Junior`) — UIView là gì?
- **#42** (`Junior`) — Phân cấp view là gì?
- **#43** (`Junior`) — UILabel là gì?
- **#44** (`Junior`) — UIButton dùng để làm gì?
- **#45** (`Junior`) — Vai trò của UIImageView là gì?
- **#46** (`Junior`) — UITextField là gì?
- **#47** (`Junior`) — Lợi thế chính của việc sử dụng IBOutlet là gì?
- **#48** (`Junior`) — IBAction dùng để làm gì?
- **#49** (`Junior`) — Làm thế nào để thêm một subview vào view cha?
- **#50** (`Junior`) — Khi nào nên dùng storyboard thay vì code?
- **#51** (`Junior`) — Auto Layout trong UIKit là gì?
- **#52** (`Junior`) — Làm thế nào để thay đổi văn bản của UILabel bằng lập trình?
- **#53** (`Junior`) — Nên dùng thành phần nào cho nhập văn bản nhiều dòng?
- **#54** (`Junior`) — Lợi thế của việc dùng insertSubview thay vì addSubview là gì?
- **#55** (`Junior`) — Làm thế nào để triển khai một delegate cho UITextField?
- **#56** (`Junior`) — Sự khác biệt giữa frame và bounds là gì?
- **#57** (`Junior`) — Làm thế nào để tổ chức một giao diện phức tạp: storyboard hay code?
- **#58** (`Junior`) — Khi nào nên dùng IBOutlet strong so với weak?

---

## Câu hỏi & Câu trả lời nhanh

### #41. UIView là gì?
**Mức độ:** `Junior`

UIView là lớp cơ sở cho tất cả các thành phần trực quan trong UIKit. Nó xử lý việc hiển thị trên màn hình, các tương tác chạm và phân cấp view. Mọi giao diện người dùng trong ứng dụng iOS đều dựa trên lớp cơ bản này để cấu trúc và hiển thị nội dung.

### #42. Phân cấp view là gì?
**Mức độ:** `Junior`

Phân cấp view là cách tổ chức dạng cây của các UIView trong một ứng dụng iOS. Mỗi view có thể chứa các subview, tạo thành cấu trúc cha-con. Cách tổ chức này quyết định thứ tự hiển thị, sự lan truyền của sự kiện chạm và việc quản lý bố cục các phần tử trên màn hình.

### #43. UILabel là gì?
**Mức độ:** `Junior`

UILabel là một thành phần UIKit dùng để hiển thị văn bản tĩnh hoặc động trên màn hình. Khác với UITextField, người dùng không thể chỉnh sửa UILabel. Đây là thành phần lý tưởng để hiển thị tiêu đề, mô tả hoặc bất kỳ nội dung văn bản không tương tác nào trong giao diện người dùng.

### #44. UIButton dùng để làm gì?
**Mức độ:** `Junior`

UIButton là một thành phần tương tác cho phép người dùng kích hoạt một hành động bằng cách chạm vào nó. Nó tự động xử lý các trạng thái trực quan (bình thường, được nhấn, bị vô hiệu hóa) và có thể hiển thị văn bản hoặc hình ảnh. Đây là phần tử thiết yếu để tạo các tương tác người dùng trong giao diện iOS.

### #45. Vai trò của UIImageView là gì?
**Mức độ:** `Junior`

UIImageView là một thành phần chuyên dụng để hiển thị hình ảnh trong giao diện iOS. Nó xử lý việc thay đổi kích thước, content mode và bộ nhớ đệm hình ảnh. Khác với UIButton, UIImageView mặc định không tương tác và không nhằm mục đích kích hoạt các hành động của người dùng.

### #46. UITextField là gì?
**Mức độ:** `Junior`

UITextField là một thành phần cho phép người dùng nhập văn bản trên một dòng. Nó cung cấp các tính năng như bàn phím ảo, xác thực theo thời gian thực và delegate để xử lý các sự kiện. UITextField rất cần thiết để thu thập dữ liệu người dùng như tên đăng nhập hoặc mật khẩu.

### #47. Lợi thế chính của việc sử dụng IBOutlet là gì?
**Mức độ:** `Junior`

IBOutlet tạo một kết nối trực tiếp giữa một view được định nghĩa trong storyboard và một thuộc tính trong code. Điều này cho phép truy cập view dễ dàng từ controller mà không cần tạo nó bằng lập trình. Lợi thế là tiết kiệm code, tạo điều kiện thuận lợi cho việc thay đổi qua giao diện đồ họa và giảm lỗi cấu hình.

### #48. IBAction dùng để làm gì?
**Mức độ:** `Junior`

IBAction thiết lập một kết nối giữa một sự kiện của người dùng (như chạm vào nút) và một phương thức trong code. Nó cho phép phản hồi các tương tác của người dùng mà không cần quản lý delegate thủ công. IBAction đơn giản hóa đáng kể việc xử lý sự kiện và làm cho code dễ đọc và dễ bảo trì hơn.

### #49. Làm thế nào để thêm một subview vào view cha?
**Mức độ:** `Junior`

Sử dụng phương thức addSubview cho phép thêm một view con vào view cha, qua đó thiết lập quan hệ cha-con trong phân cấp. Phương thức này thêm subview lên trên tất cả các view hiện có. Subview sau đó phụ thuộc vào view cha về vị trí, khả năng hiển thị và vòng đời của nó.

### #50. Khi nào nên dùng storyboard thay vì code?
**Mức độ:** `Junior`

Storyboard lý tưởng cho các giao diện đơn giản và để hình dung nhanh bố cục của các view. Chúng cho phép thiết kế giao diện mà không cần viết code. Tuy nhiên, code được ưu tiên cho các giao diện phức tạp, động hoặc có thể tái sử dụng. Một lập trình viên iOS giỏi biết cách kết hợp cả hai cách tiếp cận tùy theo nhu cầu của dự án.

### #51. Auto Layout trong UIKit là gì?
**Mức độ:** `Junior`

Auto Layout là một hệ thống ràng buộc cho phép tạo ra các giao diện thích ứng và đáp ứng. Thay vì xác định các vị trí cố định, người ta thiết lập các mối quan hệ giữa các view (căn chỉnh, khoảng cách, kích thước). Điều này đảm bảo giao diện tự động thích ứng với các kích thước màn hình, hướng và ngôn ngữ khác nhau mà không cần lặp lại code.

### #52. Làm thế nào để thay đổi văn bản của UILabel bằng lập trình?
**Mức độ:** `Junior`

Truy cập thuộc tính text của UILabel thông qua IBOutlet cho phép thay đổi văn bản một cách động. Thuộc tính này nhận các chuỗi ký tự đơn giản. Đối với văn bản có định dạng (màu sắc, phông chữ khác nhau), cần sử dụng thuộc tính attributedText với NSAttributedString, vốn cung cấp nhiều khả năng kiểm soát hơn đối với cách trình bày.

### #53. Nên dùng thành phần nào cho nhập văn bản nhiều dòng?
**Mức độ:** `Junior`

UITextView là thành phần lý tưởng để cho phép người dùng nhập văn bản nhiều dòng. Khác với UITextField bị giới hạn ở một dòng, UITextView tự động xử lý việc xuống dòng và mở rộng nội dung. Nó cũng cung cấp các delegate để quản lý các sự kiện chỉnh sửa.

### #54. Lợi thế của việc dùng insertSubview thay vì addSubview là gì?
**Mức độ:** `Junior`

insertSubview cho phép kiểm soát thứ tự Z (độ sâu) của một view bằng cách đặt nó ở một vị trí cụ thể trong phân cấp. Điều này cho phép quản lý chính xác các phần chồng lấp trực quan. addSubview chỉ đơn giản đặt view lên trên tất cả các view khác. insertSubview mang lại nhiều linh hoạt hơn cho các giao diện phức tạp có các phần tử chồng lên nhau.

### #55. Làm thế nào để triển khai một delegate cho UITextField?
**Mức độ:** `Junior`

Để triển khai một UITextFieldDelegate, lớp trước tiên phải tuân thủ protocol đó, sau đó gán chính lớp hiện tại làm delegate của UITextField. Điều này cho phép xử lý các sự kiện như kết thúc chỉnh sửa, xác thực theo thời gian thực hoặc giới hạn số ký tự. Delegate rất cần thiết để phản hồi các tương tác của người dùng.

### #56. Sự khác biệt giữa frame và bounds là gì?
**Mức độ:** `Junior`

frame xác định vị trí và kích thước của một view trong hệ tọa độ của view cha. bounds xác định vị trí và kích thước trong hệ tọa độ riêng của view. frame thay đổi khi di chuyển hoặc thay đổi kích thước view, trong khi bounds thường giữ ở mức không. Hiểu sự khác biệt này là rất quan trọng đối với các phép biến đổi và việc tổ chức view.

### #57. Làm thế nào để tổ chức một giao diện phức tạp: storyboard hay code?
**Mức độ:** `Junior`

Đối với một giao diện phức tạp và động, code mang lại nhiều linh hoạt và khả năng bảo trì hơn. Storyboard trở nên khó quản lý khi có nhiều kết nối. Một chiến lược kết hợp thường là tối ưu: dùng storyboard cho cấu trúc cơ bản và code cho các phần tử động và có thể tái sử dụng. Cách tiếp cận này kết hợp sự rõ ràng trực quan với tính linh hoạt trong phát triển.

### #58. Khi nào nên dùng IBOutlet strong so với weak?
**Mức độ:** `Junior`

Sử dụng strong cho một IBOutlet cho phép thuộc tính duy trì một tham chiếu mạnh đến view, điều này thiết yếu nếu view có thể bị giải phóng. Sử dụng weak tránh các tham chiếu vòng khi phân cấp view đã giữ view đó. Quy tắc chung: các view cha giữ tham chiếu strong, các view con dùng weak cho cha của chúng. Chọn đúng giúp ngăn rò rỉ bộ nhớ.
