# 09. Điều hướng & Routing

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#168** (`Mid-level`) — Nên dùng phương thức nào để điều hướng đến màn hình mới với Navigator 1.0?
- **#169** (`Mid-level`) — Navigator.pop() trả về gì khi gửi dữ liệu trở lại màn hình trước đó?
- **#170** (`Mid-level`) — Vai trò của MaterialPageRoute trong điều hướng Flutter là gì?
- **#171** (`Mid-level`) — Làm thế nào để định nghĩa các named route trong một ứng dụng Flutter?
- **#172** (`Mid-level`) — Sự khác biệt giữa Navigator.pushReplacement() và Navigator.push() là gì?
- **#173** (`Mid-level`) — Làm thế nào để truyền đối số cho một màn hình thông qua một named route?
- **#174** (`Mid-level`) — onGenerateRoute trong MaterialApp dùng để làm gì?
- **#175** (`Mid-level`) — Động lực chính của Navigator 2.0 so với Navigator 1.0 là gì?
- **#176** (`Mid-level`) — Vai trò của RouteInformationParser trong Navigator 2.0 là gì?
- **#177** (`Mid-level`) — Vai trò của RouterDelegate trong Navigator 2.0 là gì?
- **#178** (`Mid-level`) — Tại sao package go_router được khuyến nghị cho điều hướng Flutter hiện đại?
- **#179** (`Mid-level`) — Làm thế nào để định nghĩa một route với tham số động trong go_router?
- **#180** (`Mid-level`) — Làm thế nào để triển khai một authentication guard với go_router?
- **#181** (`Mid-level`) — Làm thế nào để cấu hình deep linking cho một ứng dụng Flutter?
- **#182** (`Mid-level`) — Sự khác biệt giữa context.go() và context.push() trong go_router là gì?
- **#183** (`Mid-level`) — Làm thế nào để xử lý nested navigation (điều hướng lồng nhau) với go_router?
- **#184** (`Mid-level`) — Làm thế nào để chặn nút back của hệ thống để xác nhận trước khi rời khỏi một màn hình?
- **#185** (`Mid-level`) — Nên dùng phương thức nào để xóa hoàn toàn navigation stack và đi đến một màn hình?
- **#186** (`Mid-level`) — Làm thế nào để tạo một hiệu ứng chuyển trang tùy chỉnh trong Flutter?
- **#187** (`Mid-level`) — Nên dùng widget nào để tạo một animation Hero giữa hai màn hình điều hướng?
- **#188** (`Mid-level`) — Làm thế nào để lắng nghe các thay đổi route trong một ứng dụng Flutter?
- **#189** (`Mid-level`) — Sự khác biệt giữa Navigator.of(context) và Navigator.of(context, rootNavigator: true) là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #168. Nên dùng phương thức nào để điều hướng đến màn hình mới với Navigator 1.0?
**Mức độ:** `Mid-level`

Navigator.push() thêm một route mới vào navigation stack, cho phép điều hướng đến màn hình mới trong khi vẫn giữ màn hình trước đó trong stack. Phương thức này nhận context và một Route (thường là MaterialPageRoute) làm tham số. Push đẩy route mới vào stack, còn pop loại bỏ nó khỏi stack.

### #169. Navigator.pop() trả về gì khi gửi dữ liệu trở lại màn hình trước đó?
**Mức độ:** `Mid-level`

Navigator.pop() có thể nhận một đối số tùy chọn, đối số này sẽ được trả về màn hình trước đó thông qua Future mà Navigator.push() trả về. Điều này cho phép gửi một kết quả (xác nhận, lựa chọn, dữ liệu đã chỉnh sửa) trở lại màn hình đã khởi tạo việc điều hướng. Dùng await với push() để lấy kết quả này.

### #170. Vai trò của MaterialPageRoute trong điều hướng Flutter là gì?
**Mức độ:** `Mid-level`

MaterialPageRoute là một route sử dụng các hiệu ứng chuyển cảnh của Material Design (trượt từ phải trên iOS, fade trên Android). Nó nhận một builder trả về widget đích. Nó tự động xử lý các animation chuyển cảnh và tuân theo quy ước của nền tảng để mang lại trải nghiệm người dùng native.

### #171. Làm thế nào để định nghĩa các named route trong một ứng dụng Flutter?
**Mức độ:** `Mid-level`

Các named route được định nghĩa trong tham số routes của MaterialApp dưới dạng một Map liên kết tên route (String bắt đầu bằng /) với một builder widget. Cách tiếp cận này tập trung hóa định nghĩa route và cho phép điều hướng với Navigator.pushNamed(). Đối với route ban đầu, dùng initialRoute.

### #172. Sự khác biệt giữa Navigator.pushReplacement() và Navigator.push() là gì?
**Mức độ:** `Mid-level`

pushReplacement() thay thế route hiện tại bằng route mới, nghĩa là route trước đó bị xóa khỏi stack. Điều này ngăn việc quay lại bằng nút back. Hữu ích sau khi đăng nhập (ngăn quay lại màn hình đăng nhập) hoặc cho các luồng mà việc quay lại không có ý nghĩa.

### #173. Làm thế nào để truyền đối số cho một màn hình thông qua một named route?
**Mức độ:** `Mid-level`

Dùng tham số arguments của Navigator.pushNamed() để truyền dữ liệu. Ở màn hình đích, lấy đối số bằng ModalRoute.of(context)?.settings.arguments. Phương pháp này cho phép truyền mọi loại đối tượng (Map, lớp tùy chỉnh, kiểu nguyên thủy) giữa các màn hình theo cách tách rời.

### #174. onGenerateRoute trong MaterialApp dùng để làm gì?
**Mức độ:** `Mid-level`

onGenerateRoute được gọi khi một named route không được tìm thấy trong Map routes. Nó cho phép tạo route động, trích xuất tham số từ URL (ví dụ: /user/123) và triển khai logic định tuyến tùy chỉnh. Trả về null sẽ chuyển các route chưa được xử lý cho onUnknownRoute.

### #175. Động lực chính của Navigator 2.0 so với Navigator 1.0 là gì?
**Mức độ:** `Mid-level`

Navigator 2.0 giới thiệu một API khai báo cho phép mô tả navigation stack dưới dạng một danh sách các trang, được đồng bộ với trạng thái ứng dụng. Điều này giải quyết các vấn đề về deep linking, nút back của Android và điều hướng web. Widget Router quản lý sự đồng bộ này giữa URL và trạng thái ứng dụng.

### #176. Vai trò của RouteInformationParser trong Navigator 2.0 là gì?
**Mức độ:** `Mid-level`

RouteInformationParser chuyển đổi thông tin route (URL) thành một trạng thái cấu hình có kiểu mà ứng dụng có thể sử dụng, và ngược lại. Nó làm cầu nối giữa URL của trình duyệt và trạng thái điều hướng nội bộ. Lớp trừu tượng này phải được kế thừa để định nghĩa logic parsing riêng cho ứng dụng.

### #177. Vai trò của RouterDelegate trong Navigator 2.0 là gì?
**Mức độ:** `Mid-level`

RouterDelegate xây dựng Navigator với ngăn xếp trang phù hợp dựa trên trạng thái cấu hình. Nó triển khai phương thức build() trả về một Navigator với các trang tương ứng với trạng thái hiện tại. Nó cũng xử lý việc đồng bộ giữa trạng thái điều hướng và URL thông qua setNewRoutePath().

### #178. Tại sao package go_router được khuyến nghị cho điều hướng Flutter hiện đại?
**Mức độ:** `Mid-level`

go_router đơn giản hóa Navigator 2.0 với một API khai báo trực quan, hỗ trợ deep linking native, redirect, authentication guard và nested navigation. Nó tự động xử lý việc đồng bộ URL/trạng thái và nút back. Được đội ngũ Flutter duy trì, nó đã trở thành tiêu chuẩn cho điều hướng phức tạp.

### #179. Làm thế nào để định nghĩa một route với tham số động trong go_router?
**Mức độ:** `Mid-level`

Trong go_router, dùng cú pháp :param trong path (ví dụ: /user/:id). Tham số có thể lấy được qua GoRouterState.pathParameters. Đối với query parameter, dùng state.uri.queryParameters. Cú pháp này cho phép định nghĩa các route động có kiểu một cách khai báo.

### #180. Làm thế nào để triển khai một authentication guard với go_router?
**Mức độ:** `Mid-level`

Dùng tham số redirect của GoRouter hoặc GoRoute để kiểm tra trạng thái xác thực. Hàm này nhận BuildContext và GoRouterState, trả về null để tiếp tục hoặc một path để chuyển hướng. Điều này cho phép bảo vệ các route và chuyển hướng đến login nếu chưa xác thực, hoặc chuyển hướng khỏi login nếu đã đăng nhập.

### #181. Làm thế nào để cấu hình deep linking cho một ứng dụng Flutter?
**Mức độ:** `Mid-level`

Deep linking yêu cầu cấu hình native (AndroidManifest.xml cho Android, Info.plist cho iOS) cùng với một router hỗ trợ URL. Với go_router, cấu hình routes tự động xử lý việc ánh xạ URL/màn hình. Đối với Universal Links/App Links, hãy thêm các file xác minh tên miền (assetlinks.json, apple-app-site-association).

### #182. Sự khác biệt giữa context.go() và context.push() trong go_router là gì?
**Mức độ:** `Mid-level`

context.go() điều hướng đến một location mới bằng cách xây dựng lại navigation stack theo hệ thống phân cấp route (hành vi web). context.push() thêm một trang vào stack hiện có (hành vi mobile truyền thống). go() được ưu tiên cho deep linking vì nó xây dựng stack đúng cách từ bất kỳ URL nào.

### #183. Làm thế nào để xử lý nested navigation (điều hướng lồng nhau) với go_router?
**Mức độ:** `Mid-level`

Dùng ShellRoute trong go_router để tạo nested navigation với một shell UI cố định (ví dụ: bottom navigation bar). Các route con được hiển thị trong child của builder thuộc ShellRoute. Điều này cho phép giữ trạng thái điều hướng cha trong khi thay đổi nội dung con.

### #184. Làm thế nào để chặn nút back của hệ thống để xác nhận trước khi rời khỏi một màn hình?
**Mức độ:** `Mid-level`

Dùng PopScope (trước đây là WillPopScope) để chặn các lần điều hướng quay lại. Callback canPop xác định liệu việc điều hướng có thể diễn ra trực tiếp hay không, và onPopInvokedWithResult được gọi khi có lần thử pop. Điều này cho phép hiển thị xác nhận trước khi mất dữ liệu chưa lưu.

### #185. Nên dùng phương thức nào để xóa hoàn toàn navigation stack và đi đến một màn hình?
**Mức độ:** `Mid-level`

Navigator.pushAndRemoveUntil() cho phép đẩy một route mới đồng thời xóa tất cả các route trước đó dựa trên một điều kiện. Dùng (route) => false làm predicate sẽ xóa tất cả các route. Lý tưởng sau khi đăng xuất để ngăn quay lại các màn hình đã xác thực bằng nút back.

### #186. Làm thế nào để tạo một hiệu ứng chuyển trang tùy chỉnh trong Flutter?
**Mức độ:** `Mid-level`

Dùng PageRouteBuilder với transitionsBuilder để định nghĩa một animation tùy chỉnh. transitionsBuilder nhận context, animation, secondaryAnimation và child. Animation có thể được kết hợp với các widget như FadeTransition, SlideTransition hoặc ScaleTransition để tạo các hiệu ứng hình ảnh độc đáo.

### #187. Nên dùng widget nào để tạo một animation Hero giữa hai màn hình điều hướng?
**Mức độ:** `Mid-level`

Widget Hero tạo một animation mượt mà của một phần tử chuyển tiếp giữa hai màn hình. Cả hai widget Hero phải có cùng một tag (String duy nhất). Animation được Flutter xử lý tự động trong các lần chuyển cảnh điều hướng, tạo hiệu ứng liên tục về mặt hình ảnh giữa các màn hình.

### #188. Làm thế nào để lắng nghe các thay đổi route trong một ứng dụng Flutter?
**Mức độ:** `Mid-level`

Dùng NavigatorObserver bằng cách tạo một lớp con và thêm nó vào navigatorObservers của MaterialApp hoặc GoRouter. Các phương thức didPush, didPop, didReplace được gọi khi route thay đổi. Điều này cho phép triển khai analytics điều hướng, logging hoặc các side effect liên quan đến chuyển cảnh màn hình.

### #189. Sự khác biệt giữa Navigator.of(context) và Navigator.of(context, rootNavigator: true) là gì?
**Mức độ:** `Mid-level`

Navigator.of(context) trả về Navigator gần nhất trong cây widget, có thể là một Navigator lồng nhau. Với rootNavigator: true, nó luôn trả về Navigator gốc, bỏ qua các navigator lồng nhau. Hữu ích để hiển thị modal hoặc dialog phía trên toàn bộ giao diện, không chỉ trong ngữ cảnh cục bộ.
