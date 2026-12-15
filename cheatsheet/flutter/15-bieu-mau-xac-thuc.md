# 15. Biểu mẫu & Xác thực

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#292** (`Mid-level`) — Vai trò chính của widget Form trong Flutter là gì?
- **#293** (`Mid-level`) — Làm thế nào để truy cập FormState nhằm kích hoạt việc xác thực biểu mẫu?
- **#294** (`Mid-level`) — Sự khác biệt giữa TextField và TextFormField là gì?
- **#295** (`Mid-level`) — Thuộc tính validator của một TextFormField trả về gì để báo lỗi?
- **#296** (`Mid-level`) — Thuộc tính autovalidateMode của một Form dùng để làm gì?
- **#297** (`Mid-level`) — Làm thế nào để quản lý focus giữa nhiều widget TextFormField trong một biểu mẫu?
- **#298** (`Mid-level`) — Thuộc tính nào của TextFormField xác định loại bàn phím được hiển thị?
- **#299** (`Mid-level`) — Làm thế nào để ẩn văn bản đã nhập trong một trường mật khẩu?
- **#300** (`Mid-level`) — Thuộc tính onSaved của một TextFormField dùng để làm gì?
- **#301** (`Mid-level`) — Làm thế nào để kích hoạt một hành động khi người dùng nhấn nút gửi của bàn phím?
- **#302** (`Mid-level`) — Đâu là cách làm tốt nhất để hiển thị thông báo lỗi tùy chỉnh trong InputDecoration?
- **#303** (`Mid-level`) — Tại sao nên dùng TextEditingController với một TextFormField?
- **#304** (`Mid-level`) — FormState.validate() trả về gì?
- **#305** (`Mid-level`) — Làm thế nào để giới hạn số ký tự trong một TextFormField?
- **#306** (`Mid-level`) — inputFormatters trong một TextFormField được dùng để làm gì?
- **#307** (`Mid-level`) — Sự khác biệt giữa onChanged và onFieldSubmitted trong một TextFormField là gì?
- **#308** (`Mid-level`) — Làm thế nào để tạo một trường biểu mẫu tùy chỉnh tích hợp với Form?
- **#309** (`Mid-level`) — Dùng thuộc tính nào để đặt giá trị ban đầu trong một TextFormField?
- **#310** (`Mid-level`) — Tại sao phải dispose các TextEditingController và FocusNode trong dispose()?
- **#311** (`Mid-level`) — Làm thế nào để triển khai việc xác thực bất đồng bộ trong một biểu mẫu Flutter?

---

## Câu hỏi & Câu trả lời nhanh

### #292. Vai trò chính của widget Form trong Flutter là gì?
**Mức độ:** `Mid-level`

Widget Form đóng vai trò là một vùng chứa để nhóm và quản lý nhiều trường biểu mẫu (FormField). Nó cho phép xác thực, lưu và đặt lại tất cả các trường trong một thao tác duy nhất thông qua FormState. Nếu không có Form, mỗi trường phải được quản lý riêng lẻ.

### #293. Làm thế nào để truy cập FormState nhằm kích hoạt việc xác thực biểu mẫu?
**Mức độ:** `Mid-level`

Để truy cập FormState, cần sử dụng một GlobalKey<FormState> được gán cho thuộc tính key của Form. Sau đó, thuộc tính currentState của key này cung cấp quyền truy cập vào FormState và các phương thức validate(), save() và reset().

### #294. Sự khác biệt giữa TextField và TextFormField là gì?
**Mức độ:** `Mid-level`

TextFormField là một phiên bản của TextField được tích hợp với Form. Nó kế thừa từ FormField và có thuộc tính validator tự động tích hợp với FormState.validate(). TextField không thể trực tiếp tham gia vào việc xác thực theo nhóm của một Form.

### #295. Thuộc tính validator của một TextFormField trả về gì để báo lỗi?
**Mức độ:** `Mid-level`

Validator trả về một String chứa thông báo lỗi nếu việc xác thực thất bại, hoặc null nếu giá trị hợp lệ. Thông báo này được hiển thị tự động bên dưới trường thông qua InputDecoration. Việc xác thực được kích hoạt bởi FormState.validate().

### #296. Thuộc tính autovalidateMode của một Form dùng để làm gì?
**Mức độ:** `Mid-level`

autovalidateMode kiểm soát thời điểm việc xác thực tự động được kích hoạt. AutovalidateMode.disabled tắt xác thực tự động, AutovalidateMode.onUserInteraction xác thực sau khi tương tác, và AutovalidateMode.always xác thực liên tục ở mỗi lần build.

### #297. Làm thế nào để quản lý focus giữa nhiều widget TextFormField trong một biểu mẫu?
**Mức độ:** `Mid-level`

Để quản lý focus, hãy tạo một FocusNode cho mỗi trường và gán nó cho thuộc tính focusNode. Sử dụng FocusScope.of(context).requestFocus(nextFocusNode) hoặc nextFocusNode.requestFocus() để di chuyển focus. Nhớ dispose() các FocusNode trong phương thức dispose().

### #298. Thuộc tính nào của TextFormField xác định loại bàn phím được hiển thị?
**Mức độ:** `Mid-level`

Thuộc tính keyboardType nhận một TextInputType xác định bàn phím nào được hiển thị. Ví dụ TextInputType.emailAddress hiển thị bàn phím có @, TextInputType.number hiển thị bàn phím số, TextInputType.phone hiển thị bàn phím điện thoại.

### #299. Làm thế nào để ẩn văn bản đã nhập trong một trường mật khẩu?
**Mức độ:** `Mid-level`

Thuộc tính obscureText: true ẩn văn bản đã nhập bằng cách hiển thị các dấu chấm hoặc dấu sao. Nó thường được kết hợp với keyboardType: TextInputType.visiblePassword và enableSuggestions: false để tắt gợi ý của bàn phím.

### #300. Thuộc tính onSaved của một TextFormField dùng để làm gì?
**Mức độ:** `Mid-level`

onSaved là một callback được gọi khi FormState.save() được gọi sau khi xác thực thành công. Nó nhận giá trị cuối cùng của trường và cho phép lưu giá trị này vào một biến hoặc mô hình dữ liệu. Đây là thời điểm lý tưởng để thu thập toàn bộ dữ liệu của biểu mẫu.

### #301. Làm thế nào để kích hoạt một hành động khi người dùng nhấn nút gửi của bàn phím?
**Mức độ:** `Mid-level`

Thuộc tính onFieldSubmitted được gọi khi người dùng nhấn phím hành động của bàn phím (Enter, Done, v.v.). textInputAction xác định giao diện của nút này (TextInputAction.done, next, search, send). Kết hợp cả hai cho phép nối tiếp các trường hoặc gửi biểu mẫu.

### #302. Đâu là cách làm tốt nhất để hiển thị thông báo lỗi tùy chỉnh trong InputDecoration?
**Mức độ:** `Mid-level`

Thông báo lỗi được hiển thị tự động qua validator của FormField. Để tùy chỉnh giao diện, hãy dùng InputDecoration với errorStyle cho kiểu chữ, errorBorder cho viền trạng thái lỗi, và errorMaxLines để giới hạn số dòng. Thông báo đến từ validator.

### #303. Tại sao nên dùng TextEditingController với một TextFormField?
**Mức độ:** `Mid-level`

TextEditingController cho phép kiểm soát theo lập trình và lắng nghe các thay đổi văn bản. Nó cung cấp quyền truy cập vào text, selection và addListener(). Nó cho phép điền sẵn trường, sửa đổi văn bản động, hoặc phản hồi với từng ký tự được nhập mà không cần chờ gửi.

### #304. FormState.validate() trả về gì?
**Mức độ:** `Mid-level`

FormState.validate() trả về một boolean: true nếu tất cả các validator của mọi FormField trong Form trả về null (hợp lệ), false nếu có ít nhất một validator trả về thông báo lỗi. Phương thức này cũng kích hoạt việc hiển thị thông báo lỗi trên các trường không hợp lệ.

### #305. Làm thế nào để giới hạn số ký tự trong một TextFormField?
**Mức độ:** `Mid-level`

Thuộc tính maxLength xác định số ký tự tối đa được phép. Một bộ đếm tự động hiển thị bên dưới trường. Để tắt bộ đếm trực quan trong khi vẫn giữ giới hạn, hãy dùng maxLengthEnforcement và counterText rỗng trong InputDecoration.

### #306. inputFormatters trong một TextFormField được dùng để làm gì?
**Mức độ:** `Mid-level`

inputFormatters là một danh sách các TextInputFormatter lọc hoặc biến đổi văn bản theo thời gian thực trong khi nhập. FilteringTextInputFormatter chỉ cho phép một số ký tự nhất định (chữ số, chữ cái). LengthLimitingTextInputFormatter giới hạn độ dài. Các formatter tùy chỉnh có thể định dạng số điện thoại hoặc thẻ tín dụng.

### #307. Sự khác biệt giữa onChanged và onFieldSubmitted trong một TextFormField là gì?
**Mức độ:** `Mid-level`

onChanged được gọi mỗi khi văn bản thay đổi (mỗi ký tự được gõ hoặc xóa), lý tưởng cho việc xác thực theo thời gian thực. onFieldSubmitted chỉ được gọi một lần khi người dùng nhấn nút hành động của bàn phím (Done, Enter), hoàn hảo để chuyển sang trường tiếp theo hoặc gửi.

### #308. Làm thế nào để tạo một trường biểu mẫu tùy chỉnh tích hợp với Form?
**Mức độ:** `Mid-level`

Tạo một widget kế thừa từ FormField<T> trong đó T là kiểu của giá trị. Triển khai builder trả về giao diện của trường, định nghĩa validator và onSaved. Phương thức didChange() cập nhật giá trị và kích hoạt việc xác thực lại. FormFieldState quản lý trạng thái nội bộ.

### #309. Dùng thuộc tính nào để đặt giá trị ban đầu trong một TextFormField?
**Mức độ:** `Mid-level`

Thuộc tính initialValue xác định giá trị hiển thị ở lần build đầu tiên của trường. Không thể dùng nó nếu đã cung cấp một controller vì sẽ xung đột. Với các trường hợp động, hãy dùng TextEditingController với text được đặt trong hàm khởi tạo hoặc trong initState().

### #310. Tại sao phải dispose các TextEditingController và FocusNode trong dispose()?
**Mức độ:** `Mid-level`

TextEditingController và FocusNode là các đối tượng duy trì tài nguyên gốc và listener. Nếu không gọi dispose(), các tài nguyên này không được giải phóng, gây rò rỉ bộ nhớ. Phương thức dispose() của State là thời điểm thích hợp để giải phóng các đối tượng được tạo trong initState().

### #311. Làm thế nào để triển khai việc xác thực bất đồng bộ trong một biểu mẫu Flutter?
**Mức độ:** `Mid-level`

Validator tiêu chuẩn là đồng bộ. Để xác thực bất đồng bộ (kiểm tra email đã tồn tại qua API), hãy dùng onChanged để kích hoạt lệnh gọi bất đồng bộ, lưu kết quả vào state, rồi trong validator kiểm tra kết quả này. Kết hợp với debounce để tránh quá nhiều lệnh gọi API.
