# 19. Reflection

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#378** (`Senior`) — Package reflect trong Go là gì?
- **#379** (`Senior`) — Làm thế nào để lấy kiểu của một biến với package reflect?
- **#380** (`Senior`) — Sự khác biệt giữa reflect.Type và reflect.Value là gì?
- **#381** (`Senior`) — Làm thế nào để sửa đổi giá trị của một biến thông qua reflection?
- **#382** (`Senior`) — reflect.Kind là gì?
- **#383** (`Senior`) — Làm thế nào để lặp qua các trường của một struct thông qua reflection?
- **#384** (`Senior`) — Làm thế nào để đọc một struct tag thông qua reflection?
- **#385** (`Senior`) — Làm thế nào để gọi một phương thức một cách động thông qua reflection?
- **#386** (`Senior`) — Hiệu năng của reflection so với code type-safe như thế nào?
- **#387** (`Senior`) — Khi nào nên sử dụng reflection trong Go?
- **#388** (`Senior`) — Làm thế nào để tạo một instance mới của một kiểu một cách động?
- **#389** (`Senior`) — reflect.DeepEqual() làm gì?
- **#390** (`Senior`) — Làm thế nào để kiểm tra một reflect.Value có hợp lệ và settable hay không?
- **#391** (`Senior`) — Làm thế nào để tạo một slice một cách động thông qua reflection?
- **#392** (`Senior`) — Làm thế nào để truy cập một trường không export (unexported) của một struct thông qua reflection?
- **#393** (`Senior`) — Sự khác biệt giữa reflect.ValueOf(x).Type() và reflect.TypeOf(x) là gì?
- **#394** (`Senior`) — Làm thế nào để kiểm tra một kiểu có triển khai một interface thông qua reflection?
- **#395** (`Senior`) — Tại sao nên tránh reflection trong các hot path (code quan trọng về hiệu năng)?
- **#396** (`Senior`) — Làm thế nào để tạo một kiểu hàm một cách động thông qua reflection?
- **#397** (`Senior`) — Giải pháp thay thế hiện đại cho reflection đối với code tổng quát trong Go là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #378. Package reflect trong Go là gì?
**Mức độ:** `Senior`

Package reflect cho phép kiểm tra và thao tác các kiểu và giá trị tại thời điểm chạy (runtime). Nó được dùng để triển khai các thư viện tổng quát (marshaling JSON, ORM), nhưng việc sử dụng trực tiếp trong code ứng dụng không được khuyến khích vì nó hy sinh tính an toàn kiểu và hiệu năng.

### #379. Làm thế nào để lấy kiểu của một biến với package reflect?
**Mức độ:** `Senior`

Hàm reflect.TypeOf() trả về một reflect.Type biểu diễn kiểu động của interface được truyền làm đối số. Nếu biến là nil, reflect.TypeOf() trả về nil. Sử dụng .Kind() trên Type trả về cho phép lấy danh mục kiểu (int, string, struct, v.v.).

### #380. Sự khác biệt giữa reflect.Type và reflect.Value là gì?
**Mức độ:** `Senior`

reflect.Type biểu diễn metadata của kiểu (tên, kind, các phương thức, các trường) và được lấy qua reflect.TypeOf(). reflect.Value biểu diễn giá trị cụ thể và cho phép đọc hoặc sửa đổi nó qua reflect.ValueOf(). Cả hai bổ sung cho nhau: Type mô tả 'cái gì' và Value chứa 'dữ liệu'.

### #381. Làm thế nào để sửa đổi giá trị của một biến thông qua reflection?
**Mức độ:** `Senior`

Bạn phải truyền một con trỏ vào reflect.ValueOf() rồi gọi .Elem() để lấy giá trị được trỏ tới. Kiểm tra .CanSet() trước khi sửa đổi. Sử dụng .SetInt(), .SetString(), v.v. tùy theo kiểu. Không có con trỏ, giá trị sẽ không settable vì reflect làm việc trên một bản sao.

### #382. reflect.Kind là gì?
**Mức độ:** `Senior`

reflect.Kind là một kiểu liệt kê (int, string, struct, slice, map, v.v.) biểu diễn danh mục kiểu. Nhiều kiểu có thể chia sẻ cùng một Kind (ví dụ: type MyInt int và int đều có Kind=Int). Kind cho phép xử lý các họ kiểu một cách tổng quát.

### #383. Làm thế nào để lặp qua các trường của một struct thông qua reflection?
**Mức độ:** `Senior`

Lấy reflect.Type của struct, kiểm tra Kind() == Struct, rồi dùng .NumField() để lấy số lượng trường và .Field(i) để truy cập từng trường. Mỗi Field trả về một reflect.StructField chứa Name, Type, Tag, v.v.

### #384. Làm thế nào để đọc một struct tag thông qua reflection?
**Mức độ:** `Senior`

Lấy reflect.StructField qua .Field(i) trên Type của struct, rồi gọi .Tag.Get("key") để truy xuất giá trị của tag. Các tag được dùng cho marshaling JSON, xác thực, ORM, v.v. Ví dụ: json:"name,omitempty".

### #385. Làm thế nào để gọi một phương thức một cách động thông qua reflection?
**Mức độ:** `Senior`

Lấy reflect.Value của đối tượng, gọi .MethodByName("MethodName") để lấy một Value biểu diễn phương thức, rồi gọi .Call([]reflect.Value{args}) trả về []reflect.Value. Kiểm tra phương thức tồn tại trước khi gọi để tránh panic.

### #386. Hiệu năng của reflection so với code type-safe như thế nào?
**Mức độ:** `Senior`

Reflection chậm hơn code type-safe 10-100 lần vì nó bỏ qua các tối ưu hóa của trình biên dịch và yêu cầu cấp phát động. Nó nên được dành cho các thư viện tổng quát (JSON, ORM) nơi chi phí có thể chấp nhận được. Trong code ứng dụng, hãy ưu tiên interface và generics.

### #387. Khi nào nên sử dụng reflection trong Go?
**Mức độ:** `Senior`

Sử dụng reflection để triển khai các thư viện tổng quát (marshaling, serialization, ORM, xác thực) nơi kiểu không được biết tại thời điểm biên dịch. Tránh dùng trong code ứng dụng vì nó hy sinh tính an toàn kiểu và hiệu năng. Ưu tiên interface và generics (Go 1.18+) khi có thể.

### #388. Làm thế nào để tạo một instance mới của một kiểu một cách động?
**Mức độ:** `Senior`

Sử dụng reflect.New(typ) trả về một reflect.Value trỏ tới một instance mới được cấp phát của kiểu. Để lấy một con trỏ Go chuẩn, gọi .Interface() rồi type assertion. reflect.New() được json.Unmarshal sử dụng để tạo các instance của các kiểu không xác định.

### #389. reflect.DeepEqual() làm gì?
**Mức độ:** `Senior`

reflect.DeepEqual() so sánh đệ quy hai giá trị của bất kỳ kiểu nào, bao gồm slice, map, struct lồng nhau. Nó trả về true nếu cấu trúc và giá trị giống hệt nhau. Được dùng để kiểm thử, nhưng lưu ý: slice nil và slice rỗng là khác nhau.

### #390. Làm thế nào để kiểm tra một reflect.Value có hợp lệ và settable hay không?
**Mức độ:** `Senior`

Sử dụng .IsValid() để kiểm tra Value không phải là giá trị zero (lấy từ một trường không tồn tại). Sử dụng .CanSet() để kiểm tra nó có thể sửa đổi được (yêu cầu đã truyền một con trỏ và gọi .Elem()). Không có các kiểm tra này, các lệnh gọi Set sẽ panic.

### #391. Làm thế nào để tạo một slice một cách động thông qua reflection?
**Mức độ:** `Senior`

Sử dụng reflect.MakeSlice(sliceType, len, cap) trả về một reflect.Value của một slice mới. Để lấy một slice Go chuẩn, gọi .Interface() rồi type assertion. reflect.Append() cho phép thêm phần tử. Được json.Unmarshal sử dụng để tạo các slice của các kiểu không xác định.

### #392. Làm thế nào để truy cập một trường không export (unexported) của một struct thông qua reflection?
**Mức độ:** `Senior`

reflect cho phép đọc các trường không export qua .Field(i), nhưng .CanSet() sẽ trả về false và mọi nỗ lực sửa đổi sẽ panic. Để sửa đổi một trường không export, bạn phải dùng package unsafe (rất không khuyến khích vì nó phá vỡ tính đóng gói).

### #393. Sự khác biệt giữa reflect.ValueOf(x).Type() và reflect.TypeOf(x) là gì?
**Mức độ:** `Senior`

Cả hai đều trả về cùng một reflect.Type. reflect.TypeOf(x) là một lối tắt trực tiếp và hiệu năng hơn. Sử dụng .Type() trên một Value đã có khi bạn đã có Value, nếu không thì ưu tiên TypeOf(). Trong nội bộ, TypeOf() gọi ValueOf() rồi .Type().

### #394. Làm thế nào để kiểm tra một kiểu có triển khai một interface thông qua reflection?
**Mức độ:** `Senior`

Sử dụng typ.Implements(interfaceType) trả về bool. interfaceType phải được lấy qua reflect.TypeOf((*InterfaceName)(nil)).Elem(). Lưu ý: Implements() kiểm tra kiểu chính xác, không phải con trỏ. Để kiểm tra *T triển khai I, dùng reflect.PtrTo(typ).Implements(interfaceType).

### #395. Tại sao nên tránh reflection trong các hot path (code quan trọng về hiệu năng)?
**Mức độ:** `Senior`

Reflection bỏ qua các tối ưu hóa của trình biên dịch (inlining, escape analysis), yêu cầu cấp phát heap thường xuyên và mất tính an toàn kiểu (lỗi tại thời điểm chạy thay vì biên dịch). Trong các hot path (vòng lặp chặt, HTTP handler), chi phí phụ này có thể làm giảm hiệu năng 10-100 lần.

### #396. Làm thế nào để tạo một kiểu hàm một cách động thông qua reflection?
**Mức độ:** `Senior`

Sử dụng reflect.MakeFunc(funcType, handler) trong đó funcType là reflect.Type của hàm và handler là một hàm nhận []reflect.Value và trả về []reflect.Value. MakeFunc trả về một Value biểu diễn một hàm có thể gọi được. Được dùng để tạo các proxy động.

### #397. Giải pháp thay thế hiện đại cho reflection đối với code tổng quát trong Go là gì?
**Mức độ:** `Senior`

Generics (Go 1.18+) cho phép viết code type-safe và hiệu năng cho các kiểu không xác định tại thời điểm biên dịch. Không như reflection, chúng bảo toàn các tối ưu hóa của trình biên dịch. Sử dụng generics khi có thể, dành reflection cho các trường hợp cần introspection tại runtime (struct tags, JSON).
