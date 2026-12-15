# 15. Tuần tự hóa JSON

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#286** (`Mid-level`) — Namespace chính cho tuần tự hóa JSON trong .NET hiện đại là gì?
- **#287** (`Mid-level`) — Phương thức nào dùng để tuần tự hóa một đối tượng C# thành chuỗi JSON?
- **#288** (`Mid-level`) — Quy ước đặt tên mặc định của System.Text.Json cho các thuộc tính JSON là gì?
- **#289** (`Mid-level`) — Làm thế nào để giải tuần tự một chuỗi JSON thành một đối tượng C# có kiểu?
- **#290** (`Mid-level`) — Dùng thuộc tính (attribute) nào để bỏ qua một property khi tuần tự hóa JSON?
- **#291** (`Mid-level`) — Làm thế nào để cấu hình System.Text.Json sử dụng camelCase cho tên thuộc tính JSON?
- **#292** (`Mid-level`) — Điều gì xảy ra nếu một property JSON không tồn tại trong lớp C# khi giải tuần tự mặc định?
- **#293** (`Mid-level`) — Làm thế nào để đổi tên một property JSON mà không thay đổi tên property C#?
- **#294** (`Mid-level`) — Trong ASP.NET Core, làm thế nào để cấu hình toàn cục các tùy chọn tuần tự hóa JSON cho tất cả phản hồi API?
- **#295** (`Mid-level`) — Làm thế nào để xử lý các property null khi tuần tự hóa JSON với System.Text.Json?
- **#296** (`Mid-level`) — Làm thế nào để tạo một JsonConverter tùy chỉnh cho một kiểu custom trong System.Text.Json?
- **#297** (`Mid-level`) — Tùy chọn nào cho phép xử lý các comment trong JSON khi giải tuần tự?
- **#298** (`Mid-level`) — Làm thế nào để tuần tự hóa enum dưới dạng chuỗi thay vì giá trị số?
- **#299** (`Mid-level`) — Làm thế nào để xử lý tham chiếu vòng khi tuần tự hóa đối tượng với System.Text.Json?
- **#300** (`Mid-level`) — Sự khác biệt chính giữa System.Text.Json và Newtonsoft.Json (Json.NET) về mặt hiệu năng là gì?
- **#301** (`Mid-level`) — Làm thế nào để dùng JsonSerializerContext với source generators (.NET 6+) để tối ưu hiệu năng?
- **#302** (`Mid-level`) — Làm thế nào để giới hạn độ sâu giải tuần tự JSON nhằm ngăn các tấn công từ chối dịch vụ (DoS)?
- **#303** (`Mid-level`) — Tùy chọn nào cho phép việc giải tuần tự JSON không phân biệt chữ hoa/thường đối với tên property?
- **#304** (`Mid-level`) — Làm thế nào để tuần tự hóa một đối tượng JSON trực tiếp vào một Stream nhằm tối ưu bộ nhớ?
- **#305** (`Mid-level`) — Phương pháp tốt nhất để tái sử dụng JsonSerializerOptions trong một ứng dụng ASP.NET Core là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #286. Namespace chính cho tuần tự hóa JSON trong .NET hiện đại là gì?
**Mức độ:** `Mid-level`

System.Text.Json là namespace chính thức cho tuần tự hóa JSON trong .NET Core 3.0+. Nó dần thay thế Newtonsoft.Json (Json.NET) vì hiệu năng cao hơn, được tích hợp vào framework và tối ưu cho các kịch bản hiện đại. Newtonsoft.Json vẫn có sẵn qua NuGet để tương thích ngược hoặc cho các tính năng nâng cao không có trong System.Text.Json.

### #287. Phương thức nào dùng để tuần tự hóa một đối tượng C# thành chuỗi JSON?
**Mức độ:** `Mid-level`

JsonSerializer.Serialize chuyển một đối tượng C# thành chuỗi JSON. Phương thức tĩnh này nhận đối tượng cần tuần tự hóa và tùy chọn JsonSerializerOptions để tùy chỉnh hành vi. Serialize trả về một string, trong khi SerializeToUtf8Bytes trả về byte[] để tối ưu hiệu năng bằng cách tránh cấp phát string.

### #288. Quy ước đặt tên mặc định của System.Text.Json cho các thuộc tính JSON là gì?
**Mức độ:** `Mid-level`

Theo mặc định, System.Text.Json giữ nguyên chính xác tên thuộc tính C# (PascalCase phân biệt chữ hoa/thường). Nếu một thuộc tính C# có tên UserName, JSON sẽ chứa UserName. Để có camelCase (userName), cần cấu hình JsonSerializerOptions với PropertyNamingPolicy = JsonNamingPolicy.CamelCase. Điều này khác với Newtonsoft.Json vốn dùng camelCase theo mặc định.

### #289. Làm thế nào để giải tuần tự một chuỗi JSON thành một đối tượng C# có kiểu?
**Mức độ:** `Mid-level`

JsonSerializer.Deserialize<T>(jsonString) chuyển một chuỗi JSON thành đối tượng có kiểu T. Tham số kiểu generic T chỉ định kiểu đích, và phương thức tự động ánh xạ các thuộc tính JSON sang các thuộc tính C# theo tên. Nếu JSON không hợp lệ hoặc không tương thích, một JsonException được ném ra. Deserialize trả về null nếu JSON là null hoặc rỗng.

### #290. Dùng thuộc tính (attribute) nào để bỏ qua một property khi tuần tự hóa JSON?
**Mức độ:** `Mid-level`

[JsonIgnore] loại trừ một property khỏi việc tuần tự hóa và giải tuần tự JSON. Thuộc tính này hữu ích để bỏ qua các property được tính toán, nhạy cảm (mật khẩu) hoặc nội bộ. Cũng có JsonIgnoreCondition để bỏ qua có điều kiện (WhenWritingNull, WhenWritingDefault). JsonPropertyName cho phép đổi tên một property mà không bỏ qua nó.

### #291. Làm thế nào để cấu hình System.Text.Json sử dụng camelCase cho tên thuộc tính JSON?
**Mức độ:** `Mid-level`

PropertyNamingPolicy = JsonNamingPolicy.CamelCase trong JsonSerializerOptions chuyển các tên thuộc tính C# PascalCase thành camelCase JSON. Ví dụ, UserName trở thành userName. Tùy chọn này áp dụng toàn cục cho tất cả các thuộc tính trừ những thuộc tính có [JsonPropertyName]. JsonNamingPolicy.CamelCase là policy được định nghĩa sẵn duy nhất, nhưng có thể tạo các policy tùy chỉnh.

### #292. Điều gì xảy ra nếu một property JSON không tồn tại trong lớp C# khi giải tuần tự mặc định?
**Mức độ:** `Mid-level`

Theo mặc định, System.Text.Json âm thầm bỏ qua các property JSON bổ sung không được ánh xạ trong lớp C#. Điều này cho phép khả năng chịu được thay đổi API (thêm field phía server mà không làm hỏng client). Để ném exception trên các property không xác định, đặt AllowTrailingCommas = false là không đủ, hãy dùng UnmappedMemberHandling.Disallow (.NET 7+).

### #293. Làm thế nào để đổi tên một property JSON mà không thay đổi tên property C#?
**Mức độ:** `Mid-level`

[JsonPropertyName("json_name")] cho phép ánh xạ một property C# sang một tên JSON khác. Hữu ích để tuân theo các quy ước API bên ngoài (snake_case, camelCase) trong khi vẫn giữ PascalCase trong C#. Ví dụ, [JsonPropertyName("user_id")] int UserId ánh xạ UserId sang user_id trong JSON. Thuộc tính này hoạt động cho cả tuần tự hóa và giải tuần tự.

### #294. Trong ASP.NET Core, làm thế nào để cấu hình toàn cục các tùy chọn tuần tự hóa JSON cho tất cả phản hồi API?
**Mức độ:** `Mid-level`

builder.Services.Configure<JsonOptions>(options => ...) hoặc AddJsonOptions trong AddControllers cho phép cấu hình toàn cục System.Text.Json cho ASP.NET Core. Tất cả phản hồi API sẽ dùng các tùy chọn này (camelCase, xử lý null, v.v.). Cấu hình tập trung này tránh việc lặp lại tùy chọn ở mỗi lần tuần tự hóa thủ công và đảm bảo tính nhất quán của phản hồi.

### #295. Làm thế nào để xử lý các property null khi tuần tự hóa JSON với System.Text.Json?
**Mức độ:** `Mid-level`

DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull trong JsonSerializerOptions loại trừ các property null khỏi JSON được tuần tự hóa. Điều này giảm kích thước JSON (quan trọng với API có nhiều field tùy chọn). WhenWritingDefault cũng bỏ qua các giá trị mặc định (0, false, v.v.). Cũng có thể dùng [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)] cho từng property.

### #296. Làm thế nào để tạo một JsonConverter tùy chỉnh cho một kiểu custom trong System.Text.Json?
**Mức độ:** `Mid-level`

Kế thừa JsonConverter<T> và triển khai Read (giải tuần tự) và Write (tuần tự hóa) cho phép kiểm soát hoàn toàn việc chuyển đổi JSON của một kiểu. Hữu ích cho các định dạng custom (ngày ISO, enum dạng chuỗi, đối tượng phức tạp). Converter được đăng ký qua [JsonConverter(typeof(MyConverter))] trên property hoặc kiểu, hoặc qua AddJsonOptions cho phạm vi toàn cục.

### #297. Tùy chọn nào cho phép xử lý các comment trong JSON khi giải tuần tự?
**Mức độ:** `Mid-level`

ReadCommentHandling = JsonCommentHandling.Skip trong JsonSerializerOptions cho phép chấp nhận các comment trong JSON (// hoặc /* */). Theo mặc định, các comment gây ra JsonException vì JSON tiêu chuẩn không hỗ trợ chúng. Tùy chọn này hữu ích cho các file cấu hình JSON có comment hoặc JSON được tạo bởi một số công cụ.

### #298. Làm thế nào để tuần tự hóa enum dưới dạng chuỗi thay vì giá trị số?
**Mức độ:** `Mid-level`

Converters.Add(new JsonStringEnumConverter()) trong JsonSerializerOptions chuyển enum thành chuỗi JSON ("Active" thay vì 1). Dễ đọc hơn cho API và bền vững trước các thay đổi thứ tự giá trị enum. JsonStringEnumConverter cũng hỗ trợ một JsonNamingPolicy tùy chọn để biến đổi tên enum (camelCase, v.v.). Không có converter này, enum được tuần tự hóa dưới dạng số theo mặc định.

### #299. Làm thế nào để xử lý tham chiếu vòng khi tuần tự hóa đối tượng với System.Text.Json?
**Mức độ:** `Mid-level`

ReferenceHandler = ReferenceHandler.Preserve trong JsonSerializerOptions thêm metadata $id và $ref để xử lý tham chiếu vòng và các đối tượng trùng lặp. Hữu ích cho các đồ thị đối tượng phức tạp (thực thể EF Core với quan hệ hai chiều). ReferenceHandler.IgnoreCycles (.NET 6+) bỏ qua các vòng thay vì ném JsonException. Không có cấu hình, các vòng gây ra exception.

### #300. Sự khác biệt chính giữa System.Text.Json và Newtonsoft.Json (Json.NET) về mặt hiệu năng là gì?
**Mức độ:** `Mid-level`

System.Text.Json được thiết kế cho hiệu năng cao với việc giảm cấp phát bộ nhớ nhờ Span<T> và stackalloc. Nó nhanh hơn Newtonsoft.Json 2-3 lần trên các benchmark tiêu chuẩn và tạo ra ít garbage collection hơn. System.Text.Json cũng dùng mã được tạo bởi source (.NET 6+) để loại bỏ reflection tại runtime. Tuy nhiên, Newtonsoft.Json cung cấp nhiều tính năng nâng cao hơn.

### #301. Làm thế nào để dùng JsonSerializerContext với source generators (.NET 6+) để tối ưu hiệu năng?
**Mức độ:** `Mid-level`

Tạo một lớp partial kế thừa từ JsonSerializerContext với [JsonSerializable(typeof(MyType))] cho phép tạo mã tuần tự hóa tại thời điểm biên dịch thay vì dùng reflection tại runtime. Điều này loại bỏ chi phí reflection (quan trọng với ứng dụng có hàng nghìn lần tuần tự hóa/giây) và giảm kích thước nhị phân ở trim mode. Dùng JsonSerializer.Serialize(object, MyContext.Default.MyType) để kích hoạt mã được tạo.

### #302. Làm thế nào để giới hạn độ sâu giải tuần tự JSON nhằm ngăn các tấn công từ chối dịch vụ (DoS)?
**Mức độ:** `Mid-level`

MaxDepth = 64 trong JsonSerializerOptions giới hạn độ sâu lồng nhau tối đa của JSON. Theo mặc định, MaxDepth là 64, nhưng có thể giảm (ví dụ: 10-20 cho API đơn giản) để chặn các payload độc hại với các đối tượng lồng cực sâu (tiêu tốn CPU và stack). Một JsonException được ném ra nếu vượt quá độ sâu. Bảo vệ này thiết yếu cho các API công khai.

### #303. Tùy chọn nào cho phép việc giải tuần tự JSON không phân biệt chữ hoa/thường đối với tên property?
**Mức độ:** `Mid-level`

PropertyNameCaseInsensitive = true trong JsonSerializerOptions cho phép ánh xạ các property JSON bất kể chữ hoa/thường. Hữu ích để chấp nhận các biến thể chữ hoa/thường trong API bên ngoài (userId vs UserId vs userid). Lưu ý, tùy chọn này có ảnh hưởng nhẹ đến hiệu năng vì yêu cầu so sánh chuỗi không phân biệt chữ hoa/thường. Theo mặc định, việc ánh xạ phân biệt chữ hoa/thường.

### #304. Làm thế nào để tuần tự hóa một đối tượng JSON trực tiếp vào một Stream nhằm tối ưu bộ nhớ?
**Mức độ:** `Mid-level`

JsonSerializer.SerializeAsync(stream, object) ghi trực tiếp vào một Stream (file, mạng, HTTP response) mà không tạo chuỗi trung gian trong bộ nhớ. Điều này giảm đáng kể cấp phát bộ nhớ và cải thiện hiệu năng cho các đối tượng lớn (vài MB). Async tránh chặn thread trong quá trình I/O. Lý tưởng cho các API trả về các collection lớn hoặc để ghi log các đối tượng lớn.

### #305. Phương pháp tốt nhất để tái sử dụng JsonSerializerOptions trong một ứng dụng ASP.NET Core là gì?
**Mức độ:** `Mid-level`

Tạo một instance singleton của JsonSerializerOptions qua DI và tái sử dụng nó trên toàn ứng dụng giúp tránh tạo lại các tùy chọn ở mỗi lần tuần tự hóa (tốn kém vì JsonSerializerOptions khởi tạo các cache nội bộ). Trong ASP.NET Core, cấu hình qua AddJsonOptions tập trung hóa các tùy chọn. Không bao giờ tạo new JsonSerializerOptions() ở mỗi lần gọi (anti-pattern). Tái sử dụng một instance cải thiện hiệu năng 20-30%.
