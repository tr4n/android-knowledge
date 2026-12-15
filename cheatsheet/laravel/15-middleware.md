# 15. Middleware

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#295** (`Mid-level`) — Middleware trong Laravel là gì?
- **#296** (`Mid-level`) — Làm thế nào để tạo một middleware mới bằng Artisan?
- **#297** (`Mid-level`) — Phương thức nào của một middleware được tự động gọi khi xử lý một request HTTP?
- **#298** (`Mid-level`) — Làm thế nào để đăng ký một middleware toàn cục cho tất cả các request HTTP trong ứng dụng?
- **#299** (`Mid-level`) — Làm thế nào để gán một middleware cho một route cụ thể?
- **#300** (`Mid-level`) — Middleware group trong Laravel là gì?
- **#301** (`Mid-level`) — Làm thế nào để tạo một alias cho middleware nhằm đơn giản hóa việc sử dụng nó trong các route?
- **#302** (`Mid-level`) — Sự khác biệt giữa before middleware và after middleware là gì?
- **#303** (`Mid-level`) — Làm thế nào để truyền tham số cho một middleware khi gán nó vào một route?
- **#304** (`Mid-level`) — Terminable middleware là gì?
- **#305** (`Mid-level`) — Làm thế nào để áp dụng một middleware cho một nhóm route?
- **#306** (`Mid-level`) — Phương pháp nào được dùng trong một middleware để ngắt việc xử lý request và trả về một response ngay lập tức?
- **#307** (`Mid-level`) — Các middleware before và after thực thi theo thứ tự nào trong một stack middleware?
- **#308** (`Mid-level`) — Làm thế nào để loại trừ một số route khỏi một middleware toàn cục?
- **#309** (`Mid-level`) — Lợi ích chính của việc sử dụng middleware thay vì đặt logic trực tiếp trong controller là gì?
- **#310** (`Mid-level`) — Làm thế nào để xác định thứ tự ưu tiên thực thi của các middleware toàn cục trong Laravel?
- **#311** (`Mid-level`) — Trong những trường hợp nào nên dùng terminable middleware thay vì job trong queue?
- **#312** (`Mid-level`) — Làm thế nào để viết unit test cho một middleware tùy chỉnh?

---

## Câu hỏi & Câu trả lời nhanh

### #295. Middleware trong Laravel là gì?
**Mức độ:** `Mid-level`

Middleware là một cơ chế lọc HTTP kiểm tra và sửa đổi các request đến và/hoặc các response đi. Nó hoạt động như một lớp trung gian giữa request của client và response của ứng dụng, cho phép thực thi code trước hoặc sau khi controller xử lý request. Middleware được dùng cho xác thực, kiểm tra CSRF, logging, sửa đổi header, v.v.

### #296. Làm thế nào để tạo một middleware mới bằng Artisan?
**Mức độ:** `Mid-level`

Lệnh php artisan make:middleware tạo ra một middleware mới trong thư mục app/Http/Middleware. Lệnh này tạo một class với phương thức handle nhận request và một closure next. Sau đó middleware có thể được đăng ký toàn cục, trong một nhóm, hoặc gán cho các route cụ thể thông qua file bootstrap/app.php hoặc trực tiếp trong routes.

### #297. Phương thức nào của một middleware được tự động gọi khi xử lý một request HTTP?
**Mức độ:** `Mid-level`

Phương thức handle được gọi tự động cho mỗi middleware đã đăng ký trên một route. Nó nhận hai tham số: đối tượng Request và một closure next đại diện cho middleware tiếp theo trong stack. Để tiếp tục xử lý, bạn phải gọi next với request. Kiến trúc này cho phép tạo ra một chuỗi trách nhiệm trong đó mỗi middleware có thể kiểm tra, sửa đổi hoặc ngắt luồng xử lý.

### #298. Làm thế nào để đăng ký một middleware toàn cục cho tất cả các request HTTP trong ứng dụng?
**Mức độ:** `Mid-level`

Để đăng ký một middleware toàn cục, hãy dùng phương thức use hoặc append trong file bootstrap/app.php khi cấu hình ứng dụng. Các middleware toàn cục được thực thi cho tất cả các request HTTP, thậm chí trước cả routing. Điều này hữu ích cho các tác vụ như quản lý session, phát hiện locale, hoặc thêm header bảo mật vào tất cả các response của ứng dụng.

### #299. Làm thế nào để gán một middleware cho một route cụ thể?
**Mức độ:** `Mid-level`

Để gán một middleware cho một route, hãy dùng phương thức middleware trên định nghĩa route bằng cách truyền tên middleware hoặc class đầy đủ của nó. Có thể gán nhiều middleware bằng cách truyền chúng dưới dạng một mảng. Cách tiếp cận này cho phép kiểm soát chi tiết: ví dụ, chỉ áp dụng xác thực cho các route được bảo vệ hoặc chỉ áp dụng xác minh email cho các route yêu cầu email đã được xác minh.

### #300. Middleware group trong Laravel là gì?
**Mức độ:** `Mid-level`

Middleware group là một tập hợp middleware có tên, có thể được gán đồng loạt cho các route. Theo mặc định, Laravel định nghĩa các nhóm web và api, chứa các middleware đặc thù cho từng ngữ cảnh. Ví dụ, nhóm web bao gồm quản lý session, CSRF, cookie, trong khi api bao gồm throttling và xử lý stateless. Cách tổ chức này đơn giản hóa việc gán nhiều middleware và duy trì tính nhất quán giữa các route tương tự.

### #301. Làm thế nào để tạo một alias cho middleware nhằm đơn giản hóa việc sử dụng nó trong các route?
**Mức độ:** `Mid-level`

Để tạo một alias cho middleware, hãy sử dụng phương thức alias trong file bootstrap/app.php thông qua hàm withMiddleware. Alias liên kết một tên ngắn với lớp middleware đầy đủ, cho phép sử dụng tên ngắn đó trong các route thay vì lớp đầy đủ. Ví dụ, liên kết 'admin' với EnsureUserIsAdmin::class cho phép viết middleware('admin') thay vì middleware(EnsureUserIsAdmin::class), giúp mã dễ đọc và dễ bảo trì hơn.

### #302. Sự khác biệt giữa before middleware và after middleware là gì?
**Mức độ:** `Mid-level`

Một before middleware thực thi mã của nó trước khi gọi next và do đó trước controller, trong khi một after middleware gọi next ngay lập tức rồi thực thi mã của nó trên Response được trả về. Before middleware hữu ích cho việc xác thực, kiểm tra danh tính hoặc chỉnh sửa Request. After middleware hữu ích cho việc chỉnh sửa header của Response, ghi lại số liệu hoặc dọn dẹp tài nguyên. Sự phân biệt này cho phép kiểm soát chính xác thời điểm logic nghiệp vụ được thực thi trong vòng đời của Request.

### #303. Làm thế nào để truyền tham số cho một middleware khi gán nó vào một route?
**Mức độ:** `Mid-level`

Để truyền tham số cho một middleware, hãy thêm chúng sau tên middleware, phân tách bằng dấu hai chấm. Phương thức handle của middleware nhận các tham số này dưới dạng các đối số bổ sung sau tham số next. Ví dụ, middleware('role:admin,editor') truyền 'admin' và 'editor' làm tham số. Tính năng này giúp middleware có thể tái sử dụng và cấu hình được, chẳng hạn như kiểm tra các vai trò hoặc quyền khác nhau mà không cần tạo một middleware cho mỗi vai trò.

### #304. Terminable middleware là gì?
**Mức độ:** `Mid-level`

Một terminable middleware là một middleware triển khai phương thức terminate, được thực thi sau khi gửi Response cho client. Phương thức này nhận Request và Response làm tham số. Các terminable middleware hữu ích cho việc thực hiện các tác vụ bất đồng bộ như ghi lại số liệu, gửi email hoặc dọn dẹp tài nguyên mà không ảnh hưởng đến thời gian phản hồi mà người dùng cảm nhận. Phương thức terminate được thực thi sau khi Response HTTP đã được gửi đến trình duyệt.

### #305. Làm thế nào để áp dụng một middleware cho một nhóm route?
**Mức độ:** `Mid-level`

Để áp dụng một middleware cho một nhóm route, hãy dùng Route::middleware với một Closure chứa các định nghĩa route. Tất cả các route được định nghĩa bên trong Closure sẽ kế thừa middleware đã chỉ định. Có thể kết hợp nhiều middleware và lồng các nhóm vào nhau. Cách tiếp cận này tránh lặp lại và giữ cho mã routing được tổ chức rõ ràng, đặc biệt hữu ích chẳng hạn khi áp dụng xác thực cho tất cả các route trong một khu vực admin.

### #306. Phương pháp nào được dùng trong một middleware để ngắt việc xử lý request và trả về một response ngay lập tức?
**Mức độ:** `Mid-level`

Để ngắt việc xử lý, chỉ cần trả về một response mà không gọi next. Laravel hỗ trợ nhiều loại response khác nhau: response, redirect, json, abort, v.v. Ví dụ, một middleware xác thực có thể trả về redirect('login') nếu người dùng chưa đăng nhập. Việc ngắt này ngăn các middleware tiếp theo và controller được thực thi. Đây là cơ chế tiêu chuẩn để triển khai guard, kiểm tra quyền hoặc rate limiter.

### #307. Các middleware before và after thực thi theo thứ tự nào trong một stack middleware?
**Mức độ:** `Mid-level`

Các middleware before thực thi theo thứ tự khai báo cho đến controller, sau đó các middleware after thực thi theo thứ tự ngược lại khi trả về response. Ví dụ, với các middleware A, B, C: A-before, B-before, C-before, Controller, C-after, B-after, A-after. Kiến trúc phân lớp này (onion architecture) cho phép mỗi middleware xử lý request đến và response đi một cách nhất quán, giống như những con búp bê Nga.

### #308. Làm thế nào để loại trừ một số route khỏi một middleware toàn cục?
**Mức độ:** `Mid-level`

Để loại trừ các route khỏi một middleware toàn cục, hãy dùng phương thức except trong bootstrap/app.php khi đăng ký middleware qua withMiddleware. Phương thức này nhận vào một mảng các mẫu route cần loại trừ. Ví dụ, loại trừ các route API khỏi việc kiểm tra CSRF hoặc loại trừ các webhook khỏi xác thực. Cách tiếp cận này gọn gàng hơn so với việc thêm điều kiện vào chính middleware và giữ cho logic routing được tập trung.

### #309. Lợi ích chính của việc sử dụng middleware thay vì đặt logic trực tiếp trong controller là gì?
**Mức độ:** `Mid-level`

Middleware cho phép tập trung hóa logic xuyên suốt và tuân thủ nguyên tắc DRY (Don't Repeat Yourself). Thay vì lặp lại việc kiểm tra xác thực trong mỗi controller, một middleware auth duy nhất áp dụng cho tất cả các route được bảo vệ. Điều này cải thiện khả năng bảo trì: thay đổi logic xác thực chỉ cần một thay đổi trong middleware thay vì trong hàng chục controller. Ngoài ra, middleware thúc đẩy việc phân tách trách nhiệm và làm cho code dễ kiểm thử hơn.

### #310. Làm thế nào để xác định thứ tự ưu tiên thực thi của các middleware toàn cục trong Laravel?
**Mức độ:** `Mid-level`

Thứ tự thực thi của các middleware toàn cục được xác định bởi thứ tự đăng ký của chúng thông qua các phương thức use, append hoặc prepend trong bootstrap/app.php. Phương thức use thêm vào cuối, append cũng vậy, trong khi prepend thêm vào đầu stack. Để kiểm soát chi tiết hơn, Laravel cũng sử dụng một thuộc tính priority ngầm định được khai báo trong kernel cho một số middleware hệ thống. Thứ tự thực thi rất quan trọng đối với các phụ thuộc như session, vốn phải chạy trước khi xác thực.

### #311. Trong những trường hợp nào nên dùng terminable middleware thay vì job trong queue?
**Mức độ:** `Mid-level`

Một terminable middleware phù hợp với các tác vụ nhẹ và nhanh phải chạy sau mỗi request, như tăng bộ đếm lượt xem hoặc ghi log số liệu. Các job trong queue phù hợp với các tác vụ nặng, bất đồng bộ và có thể chấp nhận độ trễ, như gửi email hoặc xử lý hình ảnh. terminable middleware chạy trong cùng tiến trình sau khi gửi response, trong khi một job sử dụng worker riêng và cung cấp retry, batching và monitoring qua Horizon.

### #312. Làm thế nào để viết unit test cho một middleware tùy chỉnh?
**Mức độ:** `Mid-level`

Để kiểm thử một middleware, hãy tạo một instance của middleware, tạo một mock Request với dữ liệu cần thiết và một closure next trả về một response thử nghiệm. Sau đó gọi phương thức handle của middleware và kiểm tra hành vi mong đợi bằng các assertion. Cũng có thể dùng các helper kiểm thử của Laravel như actingAs để mô phỏng việc xác thực hoặc withSession cho dữ liệu session. Các test nên bao phủ tất cả các nhánh: chuyển tiếp tới next, ngắt bằng response, và sửa đổi request/response.
