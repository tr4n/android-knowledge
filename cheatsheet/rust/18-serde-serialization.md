# 18. Serde & Serialization

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#346** (`Mid-level`) — Vai trò chính của crate serde trong Rust là gì?
- **#347** (`Mid-level`) — Cú pháp đúng để bật serialization tự động trên một struct với serde là gì?
- **#348** (`Mid-level`) — Nên dùng hàm nào để chuyển đổi một struct Rust thành chuỗi JSON với serde_json?
- **#349** (`Mid-level`) — Làm thế nào để deserialize một chuỗi JSON thành struct Rust với serde_json?
- **#350** (`Mid-level`) — Nên dùng thuộc tính serde nào để đổi tên một field trong quá trình serialization?
- **#351** (`Mid-level`) — Làm thế nào để loại trừ một field khỏi serialization với serde?
- **#352** (`Mid-level`) — Nên dùng crate nào để serialize dữ liệu Rust sang định dạng YAML?
- **#353** (`Mid-level`) — Lợi thế của việc dùng Cow<'a, str> với serde cho deserialization là gì?
- **#354** (`Mid-level`) — Làm thế nào để định nghĩa giá trị mặc định cho một field tùy chọn trong quá trình deserialization?
- **#355** (`Mid-level`) — Nên dùng thuộc tính nào để tự động chuyển đổi tên field sang camelCase trong quá trình serialization?
- **#356** (`Mid-level`) — Theo mặc định, serde serialize một enum Rust sang JSON như thế nào?
- **#357** (`Mid-level`) — Sự khác biệt giữa serde_json::from_str và serde_json::from_slice là gì?
- **#358** (`Mid-level`) — Làm thế nào để triển khai serialization tùy chỉnh cho một field cụ thể?
- **#359** (`Mid-level`) — Nên dùng thuộc tính nào để làm phẳng một struct lồng nhau trong quá trình serialization?
- **#360** (`Mid-level`) — Làm thế nào để xử lý deserialization của một field có thể vắng mặt hoặc null trong JSON?
- **#361** (`Mid-level`) — Nên dùng crate nào để serialize dữ liệu Rust sang định dạng TOML?
- **#362** (`Mid-level`) — Tác dụng của thuộc tính #[serde(transparent)] trên một struct là gì?
- **#363** (`Mid-level`) — Làm thế nào để tránh serialize một field nếu giá trị của nó là mặc định?
- **#364** (`Mid-level`) — Làm thế nào để dùng serde để deserialize vào kiểu động serde_json::Value?
- **#365** (`Mid-level`) — Làm thế nào để dùng #[serde(tag = "type")] để serialize một enum theo kiểu internally tagged?

---

## Câu hỏi & Câu trả lời nhanh

### #346. Vai trò chính của crate serde trong Rust là gì?
**Mức độ:** `Mid-level`

Serde là một framework serialization và deserialization tổng quát cho Rust. Tên của nó bắt nguồn từ "SERialize DEserialize". Nó cho phép chuyển đổi các cấu trúc dữ liệu Rust sang và từ nhiều định dạng dữ liệu khác nhau (JSON, YAML, TOML, v.v.) một cách hiệu quả và type-safe. Serde sử dụng hệ thống trait của Rust để cung cấp một abstraction không tốn chi phí runtime.

### #347. Cú pháp đúng để bật serialization tự động trên một struct với serde là gì?
**Mức độ:** `Mid-level`

Thuộc tính #[derive(Serialize, Deserialize)] tự động sinh ra các implementation của trait Serialize và Deserialize cho một struct. Procedural macro này phân tích cấu trúc field và sinh mã cần thiết tại thời điểm biên dịch. Bạn cần import các trait từ serde bằng use serde::{Serialize, Deserialize}.

### #348. Nên dùng hàm nào để chuyển đổi một struct Rust thành chuỗi JSON với serde_json?
**Mức độ:** `Mid-level`

Hàm serde_json::to_string() chuyển đổi một giá trị implement Serialize thành chuỗi JSON. Nó trả về Result<String, Error> vì serialization có thể thất bại trong một số trường hợp. Để có output được định dạng với thụt lề, hãy dùng serde_json::to_string_pretty(). Để ghi trực tiếp vào một Writer, hãy dùng serde_json::to_writer().

### #349. Làm thế nào để deserialize một chuỗi JSON thành struct Rust với serde_json?
**Mức độ:** `Mid-level`

Hàm serde_json::from_str() deserialize một chuỗi JSON thành một kiểu Rust implement Deserialize. Nó dùng suy luận kiểu hoặc turbofish (::<Type>) để xác định kiểu đích. Hàm trả về Result vì việc parsing có thể thất bại nếu JSON không hợp lệ hoặc không khớp với cấu trúc mong đợi.

### #350. Nên dùng thuộc tính serde nào để đổi tên một field trong quá trình serialization?
**Mức độ:** `Mid-level`

Thuộc tính #[serde(rename = "new_name")] cho phép chỉ định một tên khác cho field trong quá trình serialization và deserialization. Điều này hữu ích khi tên field Rust không khớp với quy ước đặt tên của định dạng đích, ví dụ snake_case trong Rust so với camelCase trong JSON đến từ một API bên ngoài.

### #351. Làm thế nào để loại trừ một field khỏi serialization với serde?
**Mức độ:** `Mid-level`

Thuộc tính #[serde(skip)] loại trừ một field khỏi cả serialization lẫn deserialization. Để kiểm soát chi tiết hơn, #[serde(skip_serializing)] chỉ loại trừ khỏi serialization, trong khi #[serde(skip_deserializing)] chỉ loại trừ khỏi deserialization. Field phải implement Default cho deserialization nếu dùng skip hoặc skip_deserializing.

### #352. Nên dùng crate nào để serialize dữ liệu Rust sang định dạng YAML?
**Mức độ:** `Mid-level`

Crate serde_yaml cung cấp các hàm serialization và deserialization cho định dạng YAML, sử dụng hệ sinh thái serde. Nó cung cấp các hàm tương tự serde_json: serde_yaml::to_string(), serde_yaml::from_str(), v.v. Thiết kế mô-đun của serde cho phép dùng cùng các derive Serialize/Deserialize cho mọi định dạng.

### #353. Lợi thế của việc dùng Cow<'a, str> với serde cho deserialization là gì?
**Mức độ:** `Mid-level`

Cow (Clone-on-Write) cho phép deserialization zero-copy khi có thể. Nếu chuỗi JSON không cần sửa đổi (không có escaping), Cow mượn trực tiếp từ buffer nguồn. Nếu cần biến đổi, Cow cấp phát một String. Điều này tối ưu hiệu năng bằng cách tránh các cấp phát không cần thiết cho các chuỗi đơn giản.

### #354. Làm thế nào để định nghĩa giá trị mặc định cho một field tùy chọn trong quá trình deserialization?
**Mức độ:** `Mid-level`

Thuộc tính #[serde(default)] dùng implementation Default của kiểu để cung cấp một giá trị khi field vắng mặt trong JSON. Đối với một giá trị tùy chỉnh, hãy dùng #[serde(default = "path::to::function")] gọi một hàm trả về giá trị mặc định. Hàm phải không nhận tham số và trả về kiểu của field.

### #355. Nên dùng thuộc tính nào để tự động chuyển đổi tên field sang camelCase trong quá trình serialization?
**Mức độ:** `Mid-level`

Thuộc tính #[serde(rename_all = "camelCase")] áp dụng ở cấp struct sẽ tự động chuyển đổi tất cả tên field snake_case sang camelCase. Có sẵn các quy ước khác: PascalCase, SCREAMING_SNAKE_CASE, kebab-case, v.v. Điều này tránh việc đổi tên thủ công từng field và đảm bảo tính nhất quán.

### #356. Theo mặc định, serde serialize một enum Rust sang JSON như thế nào?
**Mức độ:** `Mid-level`

Theo mặc định, serde serialize các enum có variant bằng cách dùng biểu diễn "externally tagged": một đối tượng JSON với một khóa tương ứng với tên variant. Đối với unit variant (không có dữ liệu), chỉ tên được serialize dưới dạng chuỗi. Biểu diễn này có thể được thay đổi với #[serde(tag = "type")] cho internal tagging hoặc #[serde(untagged)] cho serialization không tag.

### #357. Sự khác biệt giữa serde_json::from_str và serde_json::from_slice là gì?
**Mức độ:** `Mid-level`

serde_json::from_str() nhận một tham chiếu &str (chuỗi UTF-8 đã được kiểm tra) trong khi from_slice() nhận một tham chiếu &[u8] (slice byte). from_slice() có hiệu năng cao hơn khi dữ liệu đã ở dạng byte vì nó tránh việc chuyển đổi trước sang str. Nó cũng kiểm tra UTF-8 trong quá trình parsing thay vì trước đó.

### #358. Làm thế nào để triển khai serialization tùy chỉnh cho một field cụ thể?
**Mức độ:** `Mid-level`

Thuộc tính #[serde(serialize_with = "path::to::function")] cho phép chỉ định một hàm serialization tùy chỉnh cho một field. Hàm phải có chữ ký fn<S>(&T, S) -> Result<S::Ok, S::Error> where S: Serializer. Tương tự, #[serde(deserialize_with = ...)] cho phép deserialization tùy chỉnh. Thuộc tính #[serde(with = "module")] kết hợp cả hai.

### #359. Nên dùng thuộc tính nào để làm phẳng một struct lồng nhau trong quá trình serialization?
**Mức độ:** `Mid-level`

Thuộc tính #[serde(flatten)] làm phẳng các field của một struct lồng nhau lên cấp cha. Thay vì có một đối tượng JSON lồng nhau, các field của struct bên trong được serialize trực tiếp ở cùng cấp với các field khác. Điều này hữu ích cho việc kết hợp và để khớp với các định dạng JSON hiện có.

### #360. Làm thế nào để xử lý deserialization của một field có thể vắng mặt hoặc null trong JSON?
**Mức độ:** `Mid-level`

Dùng Option<T> cho kiểu của field sẽ xử lý cả sự vắng mặt lẫn giá trị null. Theo mặc định, một field Option vắng mặt trở thành None. Để phân biệt vắng mặt với null, hãy kết hợp với #[serde(default)] và #[serde(skip_serializing_if = "Option::is_none")]. Đối với các trường hợp phức tạp hơn, hãy dùng một enum tùy chỉnh với ba variant.

### #361. Nên dùng crate nào để serialize dữ liệu Rust sang định dạng TOML?
**Mức độ:** `Mid-level`

Crate toml cung cấp tích hợp serde cho định dạng TOML, thường được dùng cho các file cấu hình Rust (Cargo.toml). Nó cung cấp các hàm như toml::to_string() và toml::from_str(). TOML có những ràng buộc cụ thể (không có giá trị null, các table phải ở cuối tài liệu), nên một số cấu trúc cần các thuộc tính serde để serialization đúng cách.

### #362. Tác dụng của thuộc tính #[serde(transparent)] trên một struct là gì?
**Mức độ:** `Mid-level`

Thuộc tính #[serde(transparent)] làm cho một struct có một field duy nhất được serialize như thể nó chính là field đó, không có wrapper. Điều này lý tưởng cho các newtype pattern khi struct wrapper không nên xuất hiện trong serialization. Field duy nhất có thể có tên hoặc theo kiểu tuple, và các thuộc tính serde khác vẫn áp dụng được.

### #363. Làm thế nào để tránh serialize một field nếu giá trị của nó là mặc định?
**Mức độ:** `Mid-level`

Thuộc tính #[serde(skip_serializing_if = "predicate")] cho phép serialize field theo điều kiện. Predicate là một hàm nhận &T và trả về bool. Đối với các giá trị mặc định, hãy dùng #[serde(skip_serializing_if = "is_default")] với một hàm helper, hoặc các helper chuẩn như Option::is_none cho các kiểu optional.

### #364. Làm thế nào để dùng serde để deserialize vào kiểu động serde_json::Value?
**Mức độ:** `Mid-level`

Kiểu serde_json::Value đại diện cho một giá trị JSON tùy ý và implement Deserialize. Nó cho phép parse JSON mà không cần biết trước cấu trúc của nó. Sau đó bạn có thể truy cập dữ liệu qua các method as_str(), as_object(), lập chỉ mục bằng [], hoặc pattern matching trên các variant (Object, Array, String, Number, Bool, Null).

### #365. Làm thế nào để dùng #[serde(tag = "type")] để serialize một enum theo kiểu internally tagged?
**Mức độ:** `Mid-level`

Thuộc tính #[serde(tag = "type")] trên một enum tạo ra biểu diễn "internally tagged" trong đó discriminant của variant là một field bên trong đối tượng JSON. Không giống tagging bên ngoài mặc định, dữ liệu variant ở cùng cấp với tag. Biểu diễn này gọn hơn và phổ biến trong các API. Nó chỉ hoạt động với các variant struct hoặc unit.
