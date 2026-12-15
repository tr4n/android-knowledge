# 12. Serializer Component

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#247** (`Mid-level`) — Vai trò chính của component Serializer trong Symfony là gì?
- **#248** (`Mid-level`) — Hai bước chính của quá trình serialization trong Symfony là gì?
- **#249** (`Mid-level`) — Nên dùng Normalizer nào theo mặc định để serialize các đối tượng PHP tiêu chuẩn trong Symfony?
- **#250** (`Mid-level`) — Làm thế nào để định nghĩa các nhóm serialization trên một entity Symfony?
- **#251** (`Mid-level`) — Làm thế nào để kích hoạt một nhóm serialization khi gọi Serializer?
- **#252** (`Mid-level`) — Sự khác biệt giữa Normalizer và Encoder trong Symfony Serializer là gì?
- **#253** (`Mid-level`) — Làm thế nào để xử lý các tham chiếu vòng tròn trong quá trình serialization ở Symfony?
- **#254** (`Mid-level`) — Những định dạng nào được hỗ trợ sẵn bởi các Encoder của Symfony Serializer?
- **#255** (`Mid-level`) — Làm thế nào để deserialize một chuỗi JSON thành đối tượng PHP với Symfony Serializer?
- **#256** (`Mid-level`) — Tùy chọn context nào cho phép bỏ qua một số thuộc tính trong quá trình serialize?
- **#257** (`Mid-level`) — Làm thế nào để tạo một Normalizer tùy chỉnh trong Symfony?
- **#258** (`Mid-level`) — Sự khác biệt giữa PropertyNormalizer và GetSetMethodNormalizer là gì?
- **#259** (`Mid-level`) — Làm thế nào để xử lý độ sâu serialize tối đa cho các quan hệ lồng nhau?
- **#260** (`Mid-level`) — Làm thế nào để đổi tên một property khi serialize sang JSON?
- **#261** (`Mid-level`) — Nên dùng NameConverter nào để tự động chuyển đổi camelCase sang snake_case?
- **#262** (`Mid-level`) — Làm thế nào để deserialize một mảng JSON thành một collection các đối tượng PHP?
- **#263** (`Mid-level`) — Tùy chọn context nào xử lý các giá trị null trong quá trình serialization?
- **#264** (`Mid-level`) — Làm thế nào để sử dụng Serializer để cập nhật một đối tượng hiện có thay vì tạo một đối tượng mới?
- **#265** (`Mid-level`) — Làm thế nào để định nghĩa các callback tùy chỉnh để biến đổi giá trị trong quá trình serialization?
- **#266** (`Mid-level`) — Làm thế nào để cấu hình Serializer để tự động xử lý các kiểu thuộc tính trong quá trình deserialization?

---

## Câu hỏi & Câu trả lời nhanh

### #247. Vai trò chính của component Serializer trong Symfony là gì?
**Mức độ:** `Mid-level`

Component Serializer chuyển đổi các đối tượng PHP sang nhiều định dạng khác nhau (JSON, XML, CSV, YAML) và ngược lại. Nó đóng vai trò trung tâm trong các REST API bằng cách chuyển đổi các entity thành các phản hồi có cấu trúc và tạo đối tượng từ các yêu cầu đến. Quá trình gồm hai bước: chuẩn hóa (đối tượng sang mảng) và mã hóa (mảng sang định dạng cuối cùng).

### #248. Hai bước chính của quá trình serialization trong Symfony là gì?
**Mức độ:** `Mid-level`

Serialization trong Symfony diễn ra qua hai bước riêng biệt. Đầu tiên, chuẩn hóa biến đối tượng PHP thành một mảng kết hợp bằng cách sử dụng một Normalizer phù hợp với kiểu đối tượng. Sau đó, mã hóa chuyển đổi mảng này thành định dạng cuối cùng như JSON hoặc XML thông qua một Encoder. Sự tách biệt này mang lại sự linh hoạt cao và khả năng tái sử dụng của các component.

### #249. Nên dùng Normalizer nào theo mặc định để serialize các đối tượng PHP tiêu chuẩn trong Symfony?
**Mức độ:** `Mid-level`

ObjectNormalizer là Normalizer linh hoạt nhất và được khuyến nghị cho các đối tượng PHP tiêu chuẩn. Nó sử dụng component PropertyAccess để truy cập các thuộc tính thông qua getters/setters, thuộc tính public hoặc magic method. Nó cũng hỗ trợ các nhóm serialization, callback và xử lý tham chiếu vòng, khiến nó trở thành lựa chọn mặc định trong hầu hết các trường hợp.

### #250. Làm thế nào để định nghĩa các nhóm serialization trên một entity Symfony?
**Mức độ:** `Mid-level`

Các nhóm serialization được định nghĩa bằng cách sử dụng attribute #[Groups] từ namespace Symfony\Component\Serializer\Attribute trên mỗi thuộc tính hoặc phương thức getter. Điều này cho phép kiểm soát chi tiết những thuộc tính nào được bao gồm dựa trên ngữ cảnh (public API, admin, v.v.). Trong quá trình serialization, chỉ cần truyền nhóm mong muốn vào context để lọc các thuộc tính được phơi bày.

### #251. Làm thế nào để kích hoạt một nhóm serialization khi gọi Serializer?
**Mức độ:** `Mid-level`

Để kích hoạt một nhóm serialization, hãy truyền một mảng context với khóa 'groups' chứa một mảng các nhóm mong muốn. Chỉ các thuộc tính được chú thích với ít nhất một trong các nhóm này mới được đưa vào kết quả. Có thể kết hợp nhiều nhóm để có được góc nhìn tổng hợp về dữ liệu tùy theo yêu cầu của endpoint.

### #252. Sự khác biệt giữa Normalizer và Encoder trong Symfony Serializer là gì?
**Mức độ:** `Mid-level`

Normalizer xử lý việc chuyển đổi giữa các đối tượng PHP và mảng kết hợp, làm việc với cấu trúc logic của dữ liệu. Encoder xử lý việc chuyển đổi giữa mảng và các định dạng văn bản như JSON, XML hoặc CSV. Việc tách biệt trách nhiệm này cho phép tái sử dụng cùng các normalizer với các encoder khác nhau tùy theo định dạng đầu ra mong muốn, mang lại tính mô-đun cao.

### #253. Làm thế nào để xử lý các tham chiếu vòng tròn trong quá trình serialization ở Symfony?
**Mức độ:** `Mid-level`

Tham chiếu vòng tròn xảy ra khi hai đối tượng tham chiếu lẫn nhau, tạo ra một vòng lặp vô hạn. Serializer cung cấp tùy chọn 'circular_reference_handler' trong context để định nghĩa một callback tùy chỉnh. callback này nhận đối tượng có vấn đề và phải trả về một giá trị thay thế, thường là định danh của đối tượng hoặc null để tránh CircularReferenceException.

### #254. Những định dạng nào được hỗ trợ sẵn bởi các Encoder của Symfony Serializer?
**Mức độ:** `Mid-level`

Symfony Serializer tích hợp sẵn nhiều encoder: JsonEncoder cho định dạng JSON (phổ biến nhất trong các API), XmlEncoder cho XML, CsvEncoder cho việc xuất dữ liệu dạng bảng và YamlEncoder cho cấu hình. Mỗi encoder có thể được cấu hình với các tùy chọn cụ thể như thụt lề JSON hoặc dấu phân cách CSV tùy theo nhu cầu.

### #255. Làm thế nào để deserialize một chuỗi JSON thành đối tượng PHP với Symfony Serializer?
**Mức độ:** `Mid-level`

Phương thức deserialize() nhận ba tham số bắt buộc: chuỗi dữ liệu, kiểu lớp đích cùng FQCN (Fully Qualified Class Name) của nó và định dạng nguồn. Serializer trước tiên giải mã JSON thành mảng thông qua encoder, sau đó denormalizer khởi tạo đối tượng đích bằng cách dùng setters hoặc reflection tùy theo normalizer được cấu hình.

### #256. Tùy chọn context nào cho phép bỏ qua một số thuộc tính trong quá trình serialize?
**Mức độ:** `Mid-level`

Thuộc tính #[Ignore] từ namespace Symfony\Component\Serializer\Attribute loại trừ vĩnh viễn một thuộc tính khỏi quá trình serialize. Để kiểm soát động, tùy chọn context 'ignored_attributes' nhận một mảng tên thuộc tính cần bỏ qua. Cách tiếp cận này hữu ích để ẩn dữ liệu nhạy cảm như mật khẩu hoặc token mà không cần sửa annotation của entity.

### #257. Làm thế nào để tạo một Normalizer tùy chỉnh trong Symfony?
**Mức độ:** `Mid-level`

Một normalizer tùy chỉnh triển khai NormalizerInterface với các phương thức normalize() và supportsNormalization(). Phương thức supportsNormalization() xác định xem normalizer này có xử lý kiểu đối tượng đã cho hay không, trong khi normalize() thực hiện việc chuyển đổi. DenormalizerInterface cũng có thể được triển khai cho việc deserialize. Service được tự động gắn tag 'serializer.normalizer' nhờ autoconfiguration.

### #258. Sự khác biệt giữa PropertyNormalizer và GetSetMethodNormalizer là gì?
**Mức độ:** `Mid-level`

PropertyNormalizer truy cập trực tiếp các thuộc tính của đối tượng thông qua PHP reflection, bất kể chúng là public, protected hay private. GetSetMethodNormalizer yêu cầu các phương thức getters và setters cho mỗi thuộc tính và chỉ hoạt động với chúng. PropertyNormalizer linh hoạt hơn nhưng bỏ qua tính đóng gói, trong khi GetSetMethodNormalizer tôn trọng các accessor được định nghĩa rõ ràng.

### #259. Làm thế nào để xử lý độ sâu serialize tối đa cho các quan hệ lồng nhau?
**Mức độ:** `Mid-level`

Thuộc tính #[MaxDepth] trên một property giới hạn độ sâu serialize của các quan hệ. Tính năng này cũng phải được bật trong context với 'enable_max_depth' => true. Khi đạt đến độ sâu, quan hệ sẽ không còn được serialize nữa, tránh làm giảm hiệu năng và tạo ra phản hồi quá lớn. 'max_depth_handler' cho phép tùy chỉnh hành vi tại giới hạn.

### #260. Làm thế nào để đổi tên một property khi serialize sang JSON?
**Mức độ:** `Mid-level`

Thuộc tính #[SerializedName('json_name')] định nghĩa một tên khác cho property trong output JSON. Điều này tách rời tên PHP nội bộ khỏi tên được hiển thị qua API. Nó đặc biệt hữu ích để tuân theo các quy ước đặt tên (camelCase trong PHP, snake_case trong JSON) hoặc để duy trì khả năng tương thích với các client hiện có mà không cần sửa code PHP.

### #261. Nên dùng NameConverter nào để tự động chuyển đổi camelCase sang snake_case?
**Mức độ:** `Mid-level`

CamelCaseToSnakeCaseNameConverter tự động chuyển đổi tên property PHP từ camelCase sang snake_case trong output JSON và ngược lại khi deserialize. Nó được inject qua constructor của normalizer hoặc cấu hình toàn cục trong services.yaml. Cách tiếp cận này tránh phải chú thích từng property riêng lẻ bằng #[SerializedName].

### #262. Làm thế nào để deserialize một mảng JSON thành một collection các đối tượng PHP?
**Mức độ:** `Mid-level`

Để deserialize một mảng JSON thành một collection đối tượng, cần chỉ định kiểu bằng cú pháp 'ClassName[]' biểu thị một mảng của lớp đó. Serializer lặp qua từng phần tử JSON và deserialize riêng lẻ từng phần tử thành một instance của lớp. Cú pháp này được hỗ trợ bởi component PropertyInfo, vốn phân giải kiểu thực sự của các phần tử trong collection.

### #263. Tùy chọn context nào xử lý các giá trị null trong quá trình serialization?
**Mức độ:** `Mid-level`

Tùy chọn 'skip_null_values' => true trong context serialization tự động loại trừ các thuộc tính có giá trị null khỏi kết quả cuối cùng. Điều này giảm kích thước phản hồi JSON và tránh phơi bày các trường chưa được điền. Tùy chọn này đặc biệt hữu ích cho các API nơi chỉ dữ liệu hiện có mới được trả về cho client.

### #264. Làm thế nào để sử dụng Serializer để cập nhật một đối tượng hiện có thay vì tạo một đối tượng mới?
**Mức độ:** `Mid-level`

Tùy chọn 'object_to_populate' trong context deserialization cho phép truyền một đối tượng hiện có sẽ được cập nhật bằng dữ liệu JSON thay vì tạo một thể hiện mới. Điều này đặc biệt hữu ích cho các thao tác PATCH nơi chỉ một số thuộc tính được sửa đổi. Đối tượng giữ lại giá trị của nó cho các thuộc tính không có trong JSON.

### #265. Làm thế nào để định nghĩa các callback tùy chỉnh để biến đổi giá trị trong quá trình serialization?
**Mức độ:** `Mid-level`

Tùy chọn 'callbacks' của context chấp nhận một mảng kết hợp trong đó các khóa là tên thuộc tính và các giá trị là callable. Mỗi callback nhận giá trị thuộc tính và đối tượng đầy đủ, rồi trả về giá trị đã được biến đổi. Điều này hữu ích để định dạng ngày tháng, che giấu một phần dữ liệu nhạy cảm hoặc tính toán các giá trị dẫn xuất ngay lập tức.

### #266. Làm thế nào để cấu hình Serializer để tự động xử lý các kiểu thuộc tính trong quá trình deserialization?
**Mức độ:** `Mid-level`

Thành phần PropertyInfo tự động trích xuất thông tin kiểu từ các annotation PHP, docblocks và type hints. Bằng cách bật nó cùng với Serializer, các giá trị JSON được tự động chuyển đổi sang kiểu mà thuộc tính mong đợi. Đối với các đối tượng lồng nhau, Serializer đệ quy tạo ra các thể hiện thích hợp. Việc cấu hình được thực hiện bằng cách inject PropertyInfoExtractor vào normalizer.
