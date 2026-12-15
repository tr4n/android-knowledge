# 04. Xử lý lỗi

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#64** (`Junior`) — Interface nào được dùng để biểu diễn lỗi trong Go?
- **#65** (`Junior`) — Làm thế nào để tạo một lỗi đơn giản với thông điệp tĩnh trong Go?
- **#66** (`Junior`) — Hàm nào cho phép tạo một lỗi với thông điệp được định dạng động?
- **#67** (`Junior`) — Động từ định dạng nào cho phép bao bọc một lỗi với fmt.Errorf()?
- **#68** (`Junior`) — Hàm nào kiểm tra xem một lỗi đã bao bọc có khớp với một lỗi cụ thể không?
- **#69** (`Junior`) — Hàm nào trích xuất một kiểu lỗi cụ thể từ chuỗi các lỗi đã bao bọc?
- **#70** (`Junior`) — Phương thức nào phải được triển khai để tạo một kiểu lỗi tùy chỉnh trong Go?
- **#71** (`Junior`) — Giá trị nào biểu thị sự không có lỗi trong Go?
- **#72** (`Junior`) — Hàm nào lấy ra lỗi bên dưới từ một lỗi đã bao bọc?
- **#73** (`Junior`) — Hàm nào kích hoạt một panic (chấm dứt chương trình đột ngột) trong Go?
- **#74** (`Junior`) — Hàm nào cho phép phục hồi từ một panic và tiếp tục thực thi bình thường?
- **#75** (`Junior`) — recover() phải được gọi trong ngữ cảnh nào để bắt một panic?
- **#76** (`Junior`) — Sự khác biệt chính giữa %v và %w khi định dạng một lỗi với fmt.Errorf() là gì?
- **#77** (`Junior`) — Lỗi sentinel trong Go là gì?
- **#78** (`Junior`) — Cách làm tốt nhất để so sánh một lỗi với một lỗi sentinel đã bao bọc là gì?
- **#79** (`Junior`) — Tại sao nên ưu tiên các lỗi tường minh hơn panic() trong code Go?
- **#80** (`Junior`) — Trường hợp sử dụng hợp lệ của panic() trong Go là gì?
- **#81** (`Junior`) — Làm thế nào để thêm ngữ cảnh nghiệp vụ vào một lỗi trong khi vẫn giữ lỗi gốc?
- **#82** (`Junior`) — errors.As() trả về gì nếu kiểu lỗi cần tìm không có trong chuỗi?
- **#83** (`Junior`) — Quy ước của Go để trả về lỗi trong một hàm trả về nhiều giá trị là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #64. Interface nào được dùng để biểu diễn lỗi trong Go?
**Mức độ:** `Junior`

Interface error là interface được định nghĩa sẵn trong Go để biểu diễn các tình trạng lỗi. Nó chứa một phương thức duy nhất Error() trả về một chuỗi mô tả lỗi. Giá trị nil biểu thị không có lỗi. Đây là interface quy ước được sử dụng bởi tất cả các package của thư viện chuẩn và bởi các lập trình viên Go để báo hiệu và lan truyền lỗi.

### #65. Làm thế nào để tạo một lỗi đơn giản với thông điệp tĩnh trong Go?
**Mức độ:** `Junior`

Hàm errors.New() từ package errors tạo một lỗi đơn giản với thông điệp tĩnh. Nó trả về một kiểu error triển khai interface error với thông điệp được cung cấp. Cách tiếp cận này được khuyến nghị để tạo các lỗi sentinel (các lỗi định nghĩa sẵn như os.ErrNotExist) hoặc các lỗi đơn giản không có ngữ cảnh động. Đối với thông điệp động, hãy dùng fmt.Errorf().

### #66. Hàm nào cho phép tạo một lỗi với thông điệp được định dạng động?
**Mức độ:** `Junior`

Hàm fmt.Errorf() tạo một lỗi với thông điệp được định dạng động bằng cách dùng các động từ định dạng (như %s, %d, %v). Nó cũng hỗ trợ động từ đặc biệt %w để bao bọc một lỗi hiện có, qua đó bảo toàn chuỗi lỗi để kiểm tra về sau. Đây là phương pháp được khuyến nghị để thêm ngữ cảnh vào lỗi trong khi vẫn giữ lỗi gốc.

### #67. Động từ định dạng nào cho phép bao bọc một lỗi với fmt.Errorf()?
**Mức độ:** `Junior`

Động từ %w (wrap) cho phép bao bọc một lỗi hiện có với fmt.Errorf() trong khi thêm ngữ cảnh. Khác với động từ %v vốn chỉ chuyển lỗi thành chuỗi, %w bảo toàn chuỗi lỗi, cho phép errors.Is() và errors.As() kiểm tra lỗi gốc. Thực hành này là thiết yếu để duy trì khả năng truy vết lỗi trong các ứng dụng Go.

### #68. Hàm nào kiểm tra xem một lỗi đã bao bọc có khớp với một lỗi cụ thể không?
**Mức độ:** `Junior`

Hàm errors.Is() kiểm tra xem một lỗi đã bao bọc có khớp với một lỗi đích cụ thể không bằng cách duyệt toàn bộ chuỗi lỗi. Nó so sánh từng lỗi trong chuỗi với lỗi đích được cung cấp, cho phép phát hiện các lỗi sentinel (như os.ErrNotExist) ngay cả khi chúng được bao bọc với ngữ cảnh. Hàm này thay thế cách so sánh trực tiếp cũ err == target vốn không hoạt động với các lỗi đã bao bọc.

### #69. Hàm nào trích xuất một kiểu lỗi cụ thể từ chuỗi các lỗi đã bao bọc?
**Mức độ:** `Junior`

Hàm errors.As() duyệt chuỗi lỗi và trích xuất kiểu lỗi đầu tiên khớp với kiểu đích được cung cấp qua một con trỏ. Nó cho phép lấy các lỗi tùy chỉnh (như *fs.PathError) ngay cả khi chúng được bao bọc, cho phép truy cập các trường có cấu trúc của chúng. Hàm này là thiết yếu để xử lý các kiểu lỗi khác nhau theo bản chất của chúng và lấy thông tin ngữ cảnh cụ thể.

### #70. Phương thức nào phải được triển khai để tạo một kiểu lỗi tùy chỉnh trong Go?
**Mức độ:** `Junior`

Để tạo một kiểu lỗi tùy chỉnh, bạn phải triển khai phương thức Error() string của interface error. Phương thức này phải trả về một biểu diễn dạng văn bản của lỗi. Các lỗi tùy chỉnh có thể chứa các trường bổ sung để lưu trữ ngữ cảnh có cấu trúc (như mã lỗi, dấu thời gian, hoặc chi tiết nghiệp vụ), giúp việc xử lý lỗi phong phú hơn và cho phép nội suy chính xác với errors.As().

### #71. Giá trị nào biểu thị sự không có lỗi trong Go?
**Mức độ:** `Junior`

Giá trị nil biểu thị sự không có lỗi trong Go. Khi trả về từ một hàm, trả về nil làm lỗi cho biết thao tác đã hoàn tất thành công. Đây là một quy ước phổ biến trong Go: luôn kiểm tra xem err != nil trước khi xử lý lỗi. Cách tiếp cận tường minh này buộc các lập trình viên phải xử lý lỗi ở mỗi cấp độ, tránh các thất bại âm thầm.

### #72. Hàm nào lấy ra lỗi bên dưới từ một lỗi đã bao bọc?
**Mức độ:** `Junior`

Hàm errors.Unwrap() trả về lỗi bên dưới từ một lỗi được bao bọc bằng %w, hoặc nil nếu lỗi không được bao bọc. Nó cho phép duyệt thủ công chuỗi lỗi từng bước một. Tuy nhiên, trên thực tế, errors.Is() và errors.As() được ưa chuộng hơn vì chúng tự động duyệt toàn bộ chuỗi để tìm lỗi đích mà không cần unwrap thủ công.

### #73. Hàm nào kích hoạt một panic (chấm dứt chương trình đột ngột) trong Go?
**Mức độ:** `Junior`

Hàm panic() kích hoạt một panic làm dừng đột ngột quá trình thực thi bình thường của chương trình. Nó được dùng cho các lỗi không thể phục hồi (như lỗi lập trình hoặc vi phạm bất biến). Khi một panic xảy ra, tất cả các hàm defer trên stack được thực thi trước khi chương trình kết thúc. Panic nên hiếm khi xảy ra: hãy ưu tiên các lỗi tường minh cho các trường hợp có thể phục hồi.

### #74. Hàm nào cho phép phục hồi từ một panic và tiếp tục thực thi bình thường?
**Mức độ:** `Junior`

Hàm recover() cho phép phục hồi từ một panic và tiếp tục thực thi bình thường chương trình. Nó phải được gọi chỉ bên trong một hàm defer để bắt giá trị được truyền vào panic(). Nếu không có panic nào đang diễn ra, recover() trả về nil. Kỹ thuật này hữu ích để cô lập panic trong các goroutine server hoặc middleware, ngăn một lỗi trong một request làm sập toàn bộ server.

### #75. recover() phải được gọi trong ngữ cảnh nào để bắt một panic?
**Mức độ:** `Junior`

Hàm recover() phải được gọi chỉ bên trong một hàm defer để bắt một panic. Gọi recover() trực tiếp trong một hàm bình thường sẽ luôn trả về nil vì nó chỉ có thể bắt các panic xảy ra trong quá trình thực thi hàm defer. Mẫu thành ngữ là defer func() { if r := recover(); r != nil { /* handle panic */ } }() ở đầu hàm cần bảo vệ.

### #76. Sự khác biệt chính giữa %v và %w khi định dạng một lỗi với fmt.Errorf() là gì?
**Mức độ:** `Junior`

Động từ %w bảo toàn chuỗi lỗi, cho phép kiểm tra với errors.Is() và errors.As(), trong khi %v chỉ chuyển lỗi thành chuỗi, làm đứt chuỗi lỗi. Với %w, lỗi gốc vẫn có thể truy cập để phân tích, trong khi với %v chỉ thông điệp văn bản được giữ lại. Luôn dùng %w để bao bọc lỗi nhằm duy trì khả năng truy vết và cho phép xử lý lỗi chính xác.

### #77. Lỗi sentinel trong Go là gì?
**Mức độ:** `Junior`

Lỗi sentinel là một lỗi được định nghĩa sẵn và toàn cục, dùng để báo hiệu một tình trạng lỗi cụ thể và được công nhận. Ví dụ bao gồm os.ErrNotExist, io.EOF hoặc sql.ErrNoRows. Các lỗi này được so sánh theo định danh với errors.Is() thay vì theo thông điệp. Chúng cho phép xử lý chính xác các trường hợp lỗi đã biết mà không phụ thuộc vào nội dung thông điệp lỗi, giúp mã nguồn mạnh mẽ và dễ bảo trì hơn.

### #78. Cách làm tốt nhất để so sánh một lỗi với một lỗi sentinel đã bao bọc là gì?
**Mức độ:** `Junior`

Sử dụng errors.Is() là cách làm tốt nhất để so sánh với các lỗi sentinel đã bao bọc. So sánh trực tiếp err == os.ErrNotExist chỉ hoạt động nếu lỗi không được bao bọc. errors.Is() duyệt toàn bộ chuỗi lỗi để phát hiện lỗi sentinel đích, ngay cả sau nhiều cấp độ bao bọc. Điều này đảm bảo phát hiện các tình trạng lỗi một cách bền vững bất kể ngữ cảnh được thêm vào.

### #79. Tại sao nên ưu tiên các lỗi tường minh hơn panic() trong code Go?
**Mức độ:** `Junior`

Các lỗi tường minh cho phép phía gọi quyết định cách xử lý lỗi, trong khi panic() áp đặt một sự dừng đột ngột khó phục hồi. Các lỗi thúc đẩy khả năng kết hợp và khả năng kiểm thử, vì mỗi tầng có thể thêm ngữ cảnh và lan truyền lỗi lên trên. panic() được dành cho các lỗi thực sự không thể phục hồi hoặc các bug lập trình được phát hiện lúc runtime, không bao giờ dùng cho logic nghiệp vụ bình thường.

### #80. Trường hợp sử dụng hợp lệ của panic() trong Go là gì?
**Mức độ:** `Junior`

Các lỗi lập trình không thể phục hồi (vi phạm bất biến, trạng thái không thể xảy ra) là một trường hợp sử dụng hợp lệ của panic(). Ví dụ, nếu một hàm nhận một đối số không hợp lệ mà lẽ ra không bao giờ xảy ra trong code đúng, hoặc nếu một assertion thất bại làm lộ ra một bug. panic() báo hiệu rằng điều gì đó không thể xảy ra đã xảy ra và việc tiếp tục có thể làm hỏng dữ liệu. Trong các thư viện, hãy luôn ưu tiên trả về lỗi.

### #81. Làm thế nào để thêm ngữ cảnh nghiệp vụ vào một lỗi trong khi vẫn giữ lỗi gốc?
**Mức độ:** `Junior`

Sử dụng fmt.Errorf() với động từ %w cho phép thêm ngữ cảnh nghiệp vụ trong khi vẫn giữ lỗi gốc. Mẫu thành ngữ là return fmt.Errorf("operation failed: %w", err), bao bọc lỗi với một thông điệp mô tả. Mỗi tầng có thể thêm ngữ cảnh riêng (tên hàm, tham số, bước xử lý), tạo ra một chuỗi lỗi phong phú cho phép gỡ lỗi chính xác với errors.Is() và errors.As().

### #82. errors.As() trả về gì nếu kiểu lỗi cần tìm không có trong chuỗi?
**Mức độ:** `Junior`

Hàm errors.As() trả về false nếu kiểu lỗi cần tìm không có trong chuỗi lỗi, và biến đích vẫn không thay đổi. Nó trả về true nếu tìm thấy kiểu và gán biến đích bằng lỗi có kiểu. Mẫu thành ngữ là if errors.As(err, &target) { /* dùng target */ } để trích xuất và sử dụng an toàn các lỗi tùy chỉnh với các trường có cấu trúc của chúng.

### #83. Quy ước của Go để trả về lỗi trong một hàm trả về nhiều giá trị là gì?
**Mức độ:** `Junior`

Quy ước của Go là trả về lỗi như giá trị trả về cuối cùng. Ví dụ, func Open(name string) (*File, error). Quy ước phổ biến này cho phép dễ dàng kiểm tra lỗi với if err != nil trước khi sử dụng các giá trị trả về khác. Nếu err là nil, các giá trị khác hợp lệ. Nếu err khác nil, các giá trị khác nên được bỏ qua (trừ khi có tài liệu nói khác, như io.Reader có thể trả về dữ liệu + EOF).
