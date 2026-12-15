# 12. Chế độ API của Rails

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#243** (`Mid-level`) — Lệnh nào tạo một ứng dụng Rails mới ở chế độ API-only?
- **#244** (`Mid-level`) — Trong một ứng dụng Rails API-only, ApplicationController kế thừa từ lớp nào?
- **#245** (`Mid-level`) — Phương thức nào nên được dùng để render một phản hồi JSON trong controller Rails?
- **#246** (`Mid-level`) — Gem nào được khuyến nghị để xử lý CORS (Cross-Origin Resource Sharing) trong một Rails API?
- **#247** (`Mid-level`) — Vai trò của serializer trong một Rails API là gì?
- **#248** (`Mid-level`) — Làm thế nào để cấu hình rack-cors cho phép các request từ bất kỳ origin nào?
- **#249** (`Mid-level`) — Cách tiếp cận nào được khuyến nghị để quản lý phiên bản của một API Rails?
- **#250** (`Mid-level`) — Gem nào phổ biến để tạo JSON serializer trong Rails?
- **#251** (`Mid-level`) — Làm thế nào để trả về lỗi 404 với thông báo JSON tùy chỉnh trong một controller API?
- **#252** (`Mid-level`) — Lợi ích chính của việc sử dụng Jbuilder cho các phản hồi JSON là gì?
- **#253** (`Mid-level`) — Làm thế nào để triển khai xác thực bằng token JWT trong một Rails API?
- **#254** (`Mid-level`) — Phương thức HTTP nào tương ứng với hành động 'update' trong một REST API của Rails?
- **#255** (`Mid-level`) — Làm thế nào để định nghĩa một namespace API có versioning trong routes của Rails?
- **#256** (`Mid-level`) — Mã trạng thái HTTP nào nên được trả về sau khi tạo thành công qua POST?
- **#257** (`Mid-level`) — Làm thế nào để loại trừ các thuộc tính nhạy cảm khi render một model dưới dạng JSON?
- **#258** (`Mid-level`) — Sự khác biệt giữa các phương thức as_json và to_json trong Rails là gì?
- **#259** (`Mid-level`) — Làm thế nào để xử lý phân trang trong một Rails API?
- **#260** (`Mid-level`) — Header HTTP nào được sử dụng để truyền token xác thực API?
- **#261** (`Mid-level`) — Làm thế nào để bao gồm associations trong phản hồi JSON với render json:?
- **#262** (`Mid-level`) — Nên sử dụng cách tiếp cận nào để tài liệu hóa một API Rails?

---

## Câu hỏi & Câu trả lời nhanh

### #243. Lệnh nào tạo một ứng dụng Rails mới ở chế độ API-only?
**Mức độ:** `Mid-level`

Cờ --api khi tạo một ứng dụng Rails sẽ sinh ra một ứng dụng nhẹ được tối ưu cho API. Cấu hình này loại bỏ các middleware liên quan đến view (cookies, sessions, flash), không bao gồm Action View và Action Cable theo mặc định, và cấu hình ApplicationController để kế thừa từ ActionController::API thay vì ActionController::Base. Điều này giảm kích thước ứng dụng và cải thiện hiệu năng cho các trường hợp sử dụng thuần API.

### #244. Trong một ứng dụng Rails API-only, ApplicationController kế thừa từ lớp nào?
**Mức độ:** `Mid-level`

Trong một ứng dụng Rails API-only, ApplicationController kế thừa từ ActionController::API thay vì ActionController::Base. Lớp này là một phiên bản nhẹ không bao gồm các module liên quan đến render HTML, sessions, cookies và flash messages. Nó chỉ giữ lại các chức năng thiết yếu cho một API như routing, tham số, render JSON và callback. Điều này cho phép các controller hiệu năng cao hơn cho REST API.

### #245. Phương thức nào nên được dùng để render một phản hồi JSON trong controller Rails?
**Mức độ:** `Mid-level`

Phương thức render với tùy chọn json: là cách chuẩn để trả về JSON trong Rails. Nó tự động chuyển đổi đối tượng được truyền vào thành JSON thông qua phương thức to_json. Bạn có thể tùy chỉnh mã trạng thái HTTP với tùy chọn status:, loại bỏ các thuộc tính, hoặc sử dụng serializer để kiểm soát chi tiết hơn. Cách tiếp cận này đơn giản và đủ cho hầu hết các trường hợp sử dụng cơ bản.

### #246. Gem nào được khuyến nghị để xử lý CORS (Cross-Origin Resource Sharing) trong một Rails API?
**Mức độ:** `Mid-level`

Gem rack-cors là giải pháp tiêu chuẩn để cấu hình CORS trong Rails. Nó cho phép bạn xác định chính xác origin nào có thể truy cập API, header nào được phép và phương thức HTTP nào được cho phép. Việc cấu hình được thực hiện trong config/initializers/cors.rb. Đối với một API công khai, bạn có thể cho phép tất cả origin bằng '*', nhưng để đảm bảo bảo mật trong production, tốt hơn là liệt kê rõ ràng các domain được ủy quyền.

### #247. Vai trò của serializer trong một Rails API là gì?
**Mức độ:** `Mid-level`

Một serializer cho phép kiểm soát chính xác cấu trúc và nội dung của các phản hồi JSON. Thay vì trả về tất cả các thuộc tính của model, serializer định nghĩa rõ ràng những trường nào được đưa vào, cách định dạng dữ liệu và cách biểu diễn các association. Điều này tách cấu trúc cơ sở dữ liệu khỏi cách biểu diễn API, ngăn việc để lộ dữ liệu nhạy cảm và duy trì một hợp đồng API ổn định ngay cả khi model thay đổi.

### #248. Làm thế nào để cấu hình rack-cors cho phép các request từ bất kỳ origin nào?
**Mức độ:** `Mid-level`

Trong file config/initializers/cors.rb, origins '*' được dùng để cho phép tất cả các origin. Phương thức resource định nghĩa các đường dẫn bị ảnh hưởng và các tùy chọn được phép. Cấu hình này tiện lợi khi phát triển nhưng tiềm ẩn rủi ro trong môi trường production vì nó cho phép bất kỳ trang web nào gọi API. Trong production, nên liệt kê rõ ràng các domain được phép để tăng cường bảo mật.

### #249. Cách tiếp cận nào được khuyến nghị để quản lý phiên bản của một API Rails?
**Mức độ:** `Mid-level`

Sử dụng namespace trong routes với các module cho controller là cách tiếp cận phổ biến nhất để quản lý phiên bản của một API Rails. Phương pháp này tạo ra các URL rõ ràng như /api/v1/users và /api/v2/users, với các controller riêng biệt trong app/controllers/api/v1/ và app/controllers/api/v2/. Cách tiếp cận này giúp việc duy trì nhiều phiên bản đồng thời trở nên dễ dàng và tách biệt code một cách rõ ràng. Phương án dựa trên header cũng hợp lệ nhưng ít rõ ràng hơn.

### #250. Gem nào phổ biến để tạo JSON serializer trong Rails?
**Mức độ:** `Mid-level`

Gem jsonapi-serializer (trước đây là fast_jsonapi của Netflix) rất phổ biến nhờ hiệu năng và sự tuân thủ chuẩn JSON:API. Nó cho phép khai báo thuộc tính, mối quan hệ và thông tin meta theo cách khai báo. Một lựa chọn thay thế phổ biến là ActiveModel::Serializers (AMS), cũ hơn nhưng vẫn được bảo trì. Lựa chọn phụ thuộc vào nhu cầu: jsonapi-serializer cho chuẩn JSON:API, AMS để linh hoạt hơn.

### #251. Làm thế nào để trả về lỗi 404 với thông báo JSON tùy chỉnh trong một controller API?
**Mức độ:** `Mid-level`

Sử dụng render json: với status: :not_found sẽ trả về mã HTTP 404 cùng với một body JSON tùy chỉnh. Cách tiếp cận này được ưu tiên hơn raise ActiveRecord::RecordNotFound vì nó cho phép kiểm soát thông báo lỗi tốt hơn. Để xử lý lỗi tập trung, người ta thường định nghĩa rescue_from trong ApplicationController để bắt các exception và trả về các phản hồi JSON nhất quán.

### #252. Lợi ích chính của việc sử dụng Jbuilder cho các phản hồi JSON là gì?
**Mức độ:** `Mid-level`

Jbuilder cho phép định nghĩa các phản hồi JSON trong các file view (.json.jbuilder) bằng cú pháp DSL Ruby giàu tính biểu đạt. Cách tiếp cận này tách logic trình bày khỏi controller và mang lại sự linh hoạt lớn khi xây dựng các cấu trúc JSON phức tạp. Jbuilder xử lý một cách tự nhiên các điều kiện, vòng lặp và partials. Tuy nhiên, đối với các API có lưu lượng cao, serializer có thể hiệu quả hơn vì chúng tránh việc phân tích template.

### #253. Làm thế nào để triển khai xác thực bằng token JWT trong một Rails API?
**Mức độ:** `Mid-level`

Xác thực JWT trong Rails được triển khai bằng cách sử dụng một gem như jwt để mã hóa/giải mã các token. Luồng điển hình bao gồm: tạo một token khi đăng nhập, client gửi token trong Authorization header, và xác minh token trong before_action của controller. Token thường chứa ID người dùng và ngày hết hạn. Cách tiếp cận này là stateless và rất phù hợp với các API vì nó không yêu cầu session phía máy chủ.

### #254. Phương thức HTTP nào tương ứng với hành động 'update' trong một REST API của Rails?
**Mức độ:** `Mid-level`

Trong Rails, hành động update phản hồi cả hai yêu cầu PATCH và PUT theo mặc định. PATCH về mặt kỹ thuật chính xác hơn cho các cập nhật một phần (sửa đổi một vài thuộc tính), trong khi PUT dùng để thay thế toàn bộ một tài nguyên. Rails chấp nhận cả hai cho cùng một hành động kể từ Rails 4. Quy ước hiện đại ưu tiên PATCH cho các cập nhật vì nó phản ánh tốt hơn hành vi thực tế của việc sửa đổi một phần tài nguyên.

### #255. Làm thế nào để định nghĩa một namespace API có versioning trong routes của Rails?
**Mức độ:** `Mid-level`

Sử dụng namespace :api do namespace :v1 do để tạo một cấu trúc route có versioning. Cấu hình này tạo ra các URL như /api/v1/users và mong đợi controllers nằm trong app/controllers/api/v1/. namespace tự động tạo tiền tố URL và module Ruby tương ứng. Cách tiếp cận này cho phép duy trì nhiều phiên bản API cùng lúc với mã nguồn riêng biệt và gọn gàng.

### #256. Mã trạng thái HTTP nào nên được trả về sau khi tạo thành công qua POST?
**Mức độ:** `Mid-level`

Mã 201 Created là trạng thái phù hợp sau khi tạo tài nguyên thành công qua POST. Trong Rails, status: :created được dùng làm bí danh. Khuyến nghị nên thêm header Location trỏ đến tài nguyên mới và trả về tài nguyên đã tạo trong phần thân phản hồi. Mã 200 OK về mặt kỹ thuật là hợp lệ nhưng kém ngữ nghĩa hơn cho một thao tác tạo mới.

### #257. Làm thế nào để loại trừ các thuộc tính nhạy cảm khi render một model dưới dạng JSON?
**Mức độ:** `Mid-level`

Tùy chọn except: cho phép loại trừ các thuộc tính cụ thể trong quá trình render JSON. Ngoài ra, only: cho phép bạn liệt kê rõ ràng các thuộc tính cần đưa vào, điều này an toàn hơn vì bất kỳ thuộc tính mới nào cũng bị loại trừ theo mặc định. Để có giải pháp mạnh mẽ và tái sử dụng được hơn, nên dùng serializer vì nó tập trung việc định nghĩa các thuộc tính được phơi bày và tránh lặp lại trong từng controller.

### #258. Sự khác biệt giữa các phương thức as_json và to_json trong Rails là gì?
**Mức độ:** `Mid-level`

as_json trả về một Ruby Hash đại diện cho đối tượng, trong khi to_json trả về một JSON String. as_json được to_json gọi trước khi serialize cuối cùng. Sự phân biệt này rất quan trọng: ghi đè as_json trong một model cho phép tùy chỉnh cách biểu diễn mà không cần xử lý việc chuyển đổi sang string. to_json chấp nhận cùng các tùy chọn (only:, except:, include:) và truyền chúng cho as_json.

### #259. Làm thế nào để xử lý phân trang trong một Rails API?
**Mức độ:** `Mid-level`

Các gem kaminari hoặc pagy là các giải pháp tiêu chuẩn cho phân trang trong Rails. Chúng thêm các phương thức như page() và per() vào các truy vấn ActiveRecord. Đối với một API, nên đưa metadata phân trang vào phản hồi (trang hiện tại, tổng số trang, tổng số mục). Pagy thường được ưu tiên về hiệu năng vì nó tránh các COUNT query tốn kém với chế độ arel của nó.

### #260. Header HTTP nào được sử dụng để truyền token xác thực API?
**Mức độ:** `Mid-level`

Header Authorization với scheme Bearer là tiêu chuẩn để truyền token xác thực trong các API REST. Định dạng là Authorization: Bearer <token>. Trong Rails, header này được truy cập qua request.headers['Authorization'] và token được trích xuất bằng cách loại bỏ tiền tố 'Bearer '. Các scheme khác cũng tồn tại (Basic, Digest) nhưng Bearer được sử dụng phổ biến nhất cho token JWT và OAuth 2.0.

### #261. Làm thế nào để bao gồm associations trong phản hồi JSON với render json:?
**Mức độ:** `Mid-level`

Tùy chọn include: cho phép bao gồm associations trong phản hồi JSON. Nó chấp nhận một symbol cho association đơn giản hoặc một hash cho associations lồng nhau. Ví dụ, include: { posts: :comments } bao gồm các posts và bình luận của chúng. Điều quan trọng là phải preload associations bằng includes() để tránh vấn đề N+1. Đối với các trường hợp phức tạp, serializer mang lại nhiều quyền kiểm soát hơn.

### #262. Nên sử dụng cách tiếp cận nào để tài liệu hóa một API Rails?
**Mức độ:** `Mid-level`

Các gem rswag hoặc rspec-openapi cho phép tạo tài liệu OpenAPI/Swagger từ các spec RSpec. Cách tiếp cận này đảm bảo tài liệu luôn đồng bộ với mã nguồn vì nó được tạo ra từ các test. Sau đó, Swagger UI có thể hiển thị tài liệu này một cách tương tác. Ngoài ra, apipie-rails cho phép viết tài liệu trực tiếp trong các controller bằng một DSL chuyên dụng.
