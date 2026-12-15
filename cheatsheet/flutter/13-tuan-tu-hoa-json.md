# 13. Tuần tự hóa JSON

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#250** (`Mid-level`) — Package Flutter nào thường được dùng để tạo mã tuần tự hóa JSON tự động?
- **#251** (`Mid-level`) — Annotation nào phải được đặt trên một class để bật tính năng tạo mã json_serializable?
- **#252** (`Mid-level`) — Lệnh nào cần chạy để tạo mã tuần tự hóa với build_runner?
- **#253** (`Mid-level`) — File nào được json_serializable tạo ra cho một class User được định nghĩa trong user.dart?
- **#254** (`Mid-level`) — Chỉ thị Dart nào liên kết file .g.dart được tạo ra với class nguồn?
- **#255** (`Mid-level`) — Sử dụng annotation nào để ánh xạ một trường Dart tới một khóa JSON khác?
- **#256** (`Mid-level`) — Làm thế nào để cấu hình json_serializable tự động chuyển đổi tên trường sang snake_case?
- **#257** (`Mid-level`) — Làm thế nào để loại trừ một trường khỏi quá trình tuần tự hóa JSON với json_serializable?
- **#258** (`Mid-level`) — Làm thế nào để chỉ định giá trị mặc định cho một trường nullable không có trong JSON?
- **#259** (`Mid-level`) — Làm thế nào để tuần tự hóa một đối tượng DateTime sang JSON với json_serializable?
- **#260** (`Mid-level`) — Làm thế nào để tạo một converter tùy chỉnh để tuần tự hóa một kiểu phức tạp với json_serializable?
- **#261** (`Mid-level`) — Sự khác biệt giữa json_serializable và tuần tự hóa thủ công với dart:convert là gì?
- **#262** (`Mid-level`) — Làm thế nào để xử lý các đối tượng JSON lồng nhau với json_serializable?
- **#263** (`Mid-level`) — Làm thế nào để tuần tự hóa một danh sách các đối tượng tùy chỉnh với json_serializable?
- **#264** (`Mid-level`) — Tham số @JsonSerializable nào chỉ đưa các trường không null vào JSON được tạo ra?
- **#265** (`Mid-level`) — Làm thế nào để xử lý lỗi phân tích JSON với json_serializable?
- **#266** (`Mid-level`) — Lợi ích của việc dùng chế độ watch của build_runner trong quá trình phát triển là gì?
- **#267** (`Mid-level`) — Làm thế nào để tuần tự hóa một enum với các giá trị tùy chỉnh sang JSON?
- **#268** (`Mid-level`) — Làm thế nào để cấu hình json_serializable ở cấp dự án thay vì theo từng class?
- **#269** (`Mid-level`) — Thực hành tốt nhất để tổ chức các model JSON trong một dự án Flutter là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #250. Package Flutter nào thường được dùng để tạo mã tuần tự hóa JSON tự động?
**Mức độ:** `Mid-level`

Package json_serializable tự động tạo mã tuần tự hóa fromJson và toJson từ các annotation. Nó hoạt động với build_runner để phân tích các annotation và tạo file .g.dart tương ứng, giảm mã boilerplate và lỗi thủ công.

### #251. Annotation nào phải được đặt trên một class để bật tính năng tạo mã json_serializable?
**Mức độ:** `Mid-level`

Annotation @JsonSerializable() báo cho build_runner biết rằng class này nên được tạo mã tuần tự hóa tự động. Nó được đặt ngay trước phần khai báo class và có thể nhận các tham số tùy chọn để tùy chỉnh hành vi tuần tự hóa.

### #252. Lệnh nào cần chạy để tạo mã tuần tự hóa với build_runner?
**Mức độ:** `Mid-level`

Lệnh flutter pub run build_runner build kích hoạt việc tạo mã cho tất cả các file có annotation. Tùy chọn --delete-conflicting-outputs xóa các file đã tạo trước đó trước khi tạo file mới, tránh xung đột phiên bản.

### #253. File nào được json_serializable tạo ra cho một class User được định nghĩa trong user.dart?
**Mức độ:** `Mid-level`

build_runner tạo ra một file có hậu tố .g.dart cho mỗi file nguồn chứa annotation @JsonSerializable. File này chứa các hàm _$UserFromJson và _$UserToJson thực hiện logic tuần tự hóa. File phải được import bằng part 'user.g.dart' trong file nguồn.

### #254. Chỉ thị Dart nào liên kết file .g.dart được tạo ra với class nguồn?
**Mức độ:** `Mid-level`

Chỉ thị part 'filename.g.dart' trong file nguồn cho biết file được tạo ra là một phần của cùng một thư viện. File được tạo ra chứa chỉ thị part of tương ứng. Điều này cho phép các hàm private được tạo ra truy cập các thành viên của class nguồn.

### #255. Sử dụng annotation nào để ánh xạ một trường Dart tới một khóa JSON khác?
**Mức độ:** `Mid-level`

Annotation @JsonKey(name: 'json_key') cho phép chỉ định tên khóa JSON khác với tên trường Dart. Điều này hữu ích khi API dùng snake_case và mã Dart dùng camelCase, hoặc khi tên trường là từ khóa được dành riêng.

### #256. Làm thế nào để cấu hình json_serializable tự động chuyển đổi tên trường sang snake_case?
**Mức độ:** `Mid-level`

Tham số fieldRename: FieldRename.snake trong @JsonSerializable tự động chuyển đổi tên camelCase sang snake_case cho tất cả các khóa JSON. Điều này tránh việc phải chú thích từng trường riêng lẻ và đảm bảo tính nhất quán với các REST API thường dùng snake_case.

### #257. Làm thế nào để loại trừ một trường khỏi quá trình tuần tự hóa JSON với json_serializable?
**Mức độ:** `Mid-level`

Annotation @JsonKey(includeFromJson: false, includeToJson: false) loại trừ một trường khỏi quá trình tuần tự hóa theo cả hai chiều. Điều này hữu ích cho các trường tính toán, tham chiếu vòng, hoặc dữ liệu nhạy cảm không nên được lộ ra trong JSON.

### #258. Làm thế nào để chỉ định giá trị mặc định cho một trường nullable không có trong JSON?
**Mức độ:** `Mid-level`

Annotation @JsonKey(defaultValue: 0) định nghĩa giá trị mặc định khi khóa không có trong JSON hoặc có giá trị null. Điều này cho phép xử lý một cách uyển chuyển các API không phải lúc nào cũng trả về tất cả các trường và tránh lỗi null.

### #259. Làm thế nào để tuần tự hóa một đối tượng DateTime sang JSON với json_serializable?
**Mức độ:** `Mid-level`

json_serializable tự động xử lý việc tuần tự hóa DateTime sang định dạng ISO 8601. Không cần cấu hình bổ sung cho các trường DateTime tiêu chuẩn. Đối với định dạng tùy chỉnh, có thể dùng JsonConverter hoặc các tham số toJson và fromJson của @JsonKey.

### #260. Làm thế nào để tạo một converter tùy chỉnh để tuần tự hóa một kiểu phức tạp với json_serializable?
**Mức độ:** `Mid-level`

Triển khai JsonConverter bằng cách mở rộng class và định nghĩa các phương thức fromJson và toJson. Sau đó converter được áp dụng cho trường bằng @JsonKey(converter) hoặc toàn cục trong @JsonSerializable. Điều này xử lý các kiểu như Color, Enum tùy chỉnh, hoặc các định dạng ngày cụ thể.

### #261. Sự khác biệt giữa json_serializable và tuần tự hóa thủ công với dart:convert là gì?
**Mức độ:** `Mid-level`

json_serializable tự động tạo mã tuần tự hóa tại thời điểm biên dịch thông qua build_runner, giảm boilerplate và lỗi. Tuần tự hóa thủ công với dart:convert yêu cầu viết fromJson và toJson thủ công, dễ gây lỗi hơn nhưng cung cấp toàn quyền kiểm soát mà không cần phụ thuộc bổ sung.

### #262. Làm thế nào để xử lý các đối tượng JSON lồng nhau với json_serializable?
**Mức độ:** `Mid-level`

Mỗi class lồng nhau phải được chú thích bằng @JsonSerializable và có các phương thức fromJson và toJson được tạo riêng. Tham số explicitToJson: true trong @JsonSerializable đảm bảo toJson gọi đệ quy các phương thức toJson của các đối tượng lồng nhau thay vì chỉ trả về đối tượng.

### #263. Làm thế nào để tuần tự hóa một danh sách các đối tượng tùy chỉnh với json_serializable?
**Mức độ:** `Mid-level`

Khai báo trường là List<CustomType> trong đó CustomType là một class được chú thích @JsonSerializable. Mã được tạo ra tự động xử lý việc tuần tự hóa danh sách bằng cách lặp qua từng phần tử và gọi fromJson hoặc toJson. Không cần chú thích bổ sung.

### #264. Tham số @JsonSerializable nào chỉ đưa các trường không null vào JSON được tạo ra?
**Mức độ:** `Mid-level`

Tham số includeIfNull: false loại trừ các trường có giá trị null khỏi JSON được tạo ra bởi toJson. Điều này tạo ra JSON gọn hơn và tránh gửi dữ liệu không cần thiết. Theo mặc định, các trường null được đưa vào với giá trị null.

### #265. Làm thế nào để xử lý lỗi phân tích JSON với json_serializable?
**Mức độ:** `Mid-level`

Lỗi phân tích ném ra các ngoại lệ như FormatException hoặc TypeError. Bao bọc lời gọi fromJson trong try-catch xử lý các lỗi này một cách uyển chuyển. Để xác thực chặt chẽ hơn, tham số checked: true tạo ra mã ném ra CheckedFromJsonException với các thông báo lỗi chi tiết.

### #266. Lợi ích của việc dùng chế độ watch của build_runner trong quá trình phát triển là gì?
**Mức độ:** `Mid-level`

Lệnh flutter pub run build_runner watch giám sát các file nguồn và tự động tạo lại mã mỗi khi có thay đổi. Điều này tránh việc chạy build thủ công sau mỗi lần thay đổi model, tăng tốc chu kỳ phát triển và giảm lỗi do mã được tạo bị lỗi thời.

### #267. Làm thế nào để tuần tự hóa một enum với các giá trị tùy chỉnh sang JSON?
**Mức độ:** `Mid-level`

Annotation @JsonValue trên mỗi giá trị enum cho phép chỉ định biểu diễn JSON. Ngoài ra, @JsonEnum(valueField: 'fieldName') có thể dùng một trường từ enhanced enum. Không có annotation, enum được tuần tự hóa theo tên của nó theo mặc định.

### #268. Làm thế nào để cấu hình json_serializable ở cấp dự án thay vì theo từng class?
**Mức độ:** `Mid-level`

Tạo một file build.yaml ở thư mục gốc của dự án cho phép định nghĩa các tùy chọn mặc định cho json_serializable. Các tùy chọn này áp dụng cho tất cả các class được chú thích, tránh việc lặp lại cùng các tham số như fieldRename hoặc explicitToJson trên mỗi @JsonSerializable.

### #269. Thực hành tốt nhất để tổ chức các model JSON trong một dự án Flutter là gì?
**Mức độ:** `Mid-level`

Nhóm các model trong một thư mục riêng như lib/models hoặc lib/data/models với một file barrel (models.dart) export tất cả các class. Điều này tạo thuận lợi cho việc import, duy trì cấu trúc rõ ràng và giúp dễ dàng tìm thấy tất cả các model dữ liệu. Các file .g.dart được tạo ra vẫn nằm cạnh các file nguồn của chúng.
