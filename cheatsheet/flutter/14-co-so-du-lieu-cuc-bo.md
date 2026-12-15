# 14. Cơ sở dữ liệu cục bộ

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#270** (`Mid-level`) — Package nào được sử dụng phổ biến nhất để triển khai cơ sở dữ liệu SQLite trong ứng dụng Flutter?
- **#271** (`Mid-level`) — Hàm sqflite nào mở một cơ sở dữ liệu và tạo nó nếu chưa tồn tại?
- **#272** (`Mid-level`) — Package bổ trợ nào thường được sử dụng cùng sqflite để lấy đường dẫn thư mục documents của ứng dụng?
- **#273** (`Mid-level`) — Phương thức sqflite nào chèn một hàng mới vào bảng và trả về ID của hàng đã chèn?
- **#274** (`Mid-level`) — Phương thức sqflite nào lấy nhiều hàng từ một bảng dưới dạng List<Map<String, dynamic>>?
- **#275** (`Mid-level`) — Làm thế nào để cập nhật dữ liệu bằng sqflite nhắm vào các hàng cụ thể?
- **#276** (`Mid-level`) — Phương thức sqflite nào xóa các hàng khỏi bảng và trả về số hàng bị ảnh hưởng?
- **#277** (`Mid-level`) — Phương thức nào thực thi một truy vấn SQL thô với sqflite cho các thao tác phức tạp?
- **#278** (`Mid-level`) — Làm thế nào để xử lý migration schema cơ sở dữ liệu với sqflite khi cấu trúc thay đổi?
- **#279** (`Mid-level`) — Phương pháp tốt nhất để xử lý nhiều migration schema liên tiếp trong sqflite là gì?
- **#280** (`Mid-level`) — Lợi ích chính của việc sử dụng transaction trong sqflite là gì?
- **#281** (`Mid-level`) — Làm thế nào để thực thi nhiều thao tác trong một transaction bằng sqflite?
- **#282** (`Mid-level`) — Lợi ích của việc sử dụng Batch trong sqflite so với các thao tác riêng lẻ là gì?
- **#283** (`Mid-level`) — Làm thế nào để triển khai quan hệ one-to-many giữa hai bảng trong sqflite?
- **#284** (`Mid-level`) — Làm thế nào để triển khai quan hệ many-to-many giữa hai bảng trong sqflite?
- **#285** (`Mid-level`) — Làm thế nào để thực hiện join giữa hai bảng với sqflite?
- **#286** (`Mid-level`) — Làm thế nào để tạo một index nhằm cải thiện hiệu suất truy vấn trong sqflite?
- **#287** (`Mid-level`) — Tham số openDatabase nào cấu hình chế độ journaling để cải thiện hiệu suất ghi?
- **#288** (`Mid-level`) — Làm thế nào để tránh các vấn đề về tương tranh khi truy cập cơ sở dữ liệu từ nhiều Isolate?
- **#289** (`Mid-level`) — Sự khác biệt giữa ConflictAlgorithm.replace và ConflictAlgorithm.abort trong sqflite là gì?
- **#290** (`Mid-level`) — Làm thế nào để đóng kết nối cơ sở dữ liệu sqflite đúng cách nhằm giải phóng tài nguyên?
- **#291** (`Mid-level`) — Cách tiếp cận nào được khuyến nghị để kiểm thử các thao tác cơ sở dữ liệu sqflite trong Flutter?

---

## Câu hỏi & Câu trả lời nhanh

### #270. Package nào được sử dụng phổ biến nhất để triển khai cơ sở dữ liệu SQLite trong ứng dụng Flutter?
**Mức độ:** `Mid-level`

Package sqflite là tiêu chuẩn thực tế cho SQLite trong Flutter. Nó cung cấp một API bất đồng bộ để tương tác với SQLite, hỗ trợ các thao tác CRUD, transaction và truy vấn raw SQL. Nó được duy trì bởi nhóm Flutter và cung cấp khả năng tương thích tối ưu với Android và iOS.

### #271. Hàm sqflite nào mở một cơ sở dữ liệu và tạo nó nếu chưa tồn tại?
**Mức độ:** `Mid-level`

Hàm openDatabase là phương thức chính để khởi tạo cơ sở dữ liệu sqflite. Nó nhận một đường dẫn file và một callback onCreate chỉ được gọi nếu cơ sở dữ liệu chưa tồn tại. Điều này cho phép định nghĩa schema ban đầu với các bảng cần thiết.

### #272. Package bổ trợ nào thường được sử dụng cùng sqflite để lấy đường dẫn thư mục documents của ứng dụng?
**Mức độ:** `Mid-level`

Package path_provider cung cấp đường dẫn đến các thư mục hệ thống như documents hoặc cache. Khi kết hợp với sqflite, nó cho phép xác định nơi lưu trữ file cơ sở dữ liệu. Hàm getApplicationDocumentsDirectory trả về một thư mục bền vững chỉ ứng dụng mới truy cập được.

### #273. Phương thức sqflite nào chèn một hàng mới vào bảng và trả về ID của hàng đã chèn?
**Mức độ:** `Mid-level`

Phương thức insert nhận tên bảng và một Map chứa các cột và giá trị. Nó trả về một Future<int> đại diện cho rowid của hàng đã chèn. Nếu bảng sử dụng INTEGER PRIMARY KEY AUTOINCREMENT, giá trị này tương ứng với khóa chính được tạo tự động.

### #274. Phương thức sqflite nào lấy nhiều hàng từ một bảng dưới dạng List<Map<String, dynamic>>?
**Mức độ:** `Mid-level`

Phương thức query trả về một List<Map<String, dynamic>> trong đó mỗi Map đại diện cho một hàng với tên cột làm khóa. Nó nhận các tham số tùy chọn như where, whereArgs, orderBy, limit và offset để lọc và phân trang kết quả một cách an toàn.

### #275. Làm thế nào để cập nhật dữ liệu bằng sqflite nhắm vào các hàng cụ thể?
**Mức độ:** `Mid-level`

Phương thức update nhận tên bảng, một Map các giá trị cần sửa đổi, một mệnh đề where và whereArgs cho các tham số. Nó trả về số hàng bị ảnh hưởng. Sử dụng whereArgs thay vì nối chuỗi giúp ngăn chặn SQL injection và cải thiện bảo mật.

### #276. Phương thức sqflite nào xóa các hàng khỏi bảng và trả về số hàng bị ảnh hưởng?
**Mức độ:** `Mid-level`

Phương thức delete nhận tên bảng, một mệnh đề where tùy chọn và whereArgs cho các tham số. Nó trả về một Future<int> cho biết số hàng đã bị xóa. Không có mệnh đề where, tất cả các hàng trong bảng sẽ bị xóa, tương đương với TRUNCATE.

### #277. Phương thức nào thực thi một truy vấn SQL thô với sqflite cho các thao tác phức tạp?
**Mức độ:** `Mid-level`

Phương thức rawQuery thực thi các truy vấn SELECT SQL tùy chỉnh và trả về một List<Map>. Đối với các truy vấn INSERT, UPDATE hoặc DELETE, hãy dùng rawInsert, rawUpdate hoặc rawDelete tương ứng. Các phương thức này mang lại sự linh hoạt hơn cho các join phức tạp hoặc các hàm tổng hợp.

### #278. Làm thế nào để xử lý migration schema cơ sở dữ liệu với sqflite khi cấu trúc thay đổi?
**Mức độ:** `Mid-level`

Callback onUpgrade được gọi khi phiên bản truyền vào openDatabase cao hơn phiên bản hiện tại của cơ sở dữ liệu. Nó nhận cơ sở dữ liệu, phiên bản cũ và phiên bản mới, cho phép thực thi các migration cần thiết như ALTER TABLE hoặc tạo bảng mới.

### #279. Phương pháp tốt nhất để xử lý nhiều migration schema liên tiếp trong sqflite là gì?
**Mức độ:** `Mid-level`

Sử dụng switch hoặc các điều kiện if/else trong onUpgrade cho phép áp dụng migration theo từng bước. Mỗi phiên bản trung gian phải được xử lý để đảm bảo người dùng nâng cấp từ bất kỳ phiên bản cũ nào đều có thể migrate đúng cách lên phiên bản mới nhất.

### #280. Lợi ích chính của việc sử dụng transaction trong sqflite là gì?
**Mức độ:** `Mid-level`

Transaction đảm bảo tính nguyên tử: hoặc tất cả các thao tác thành công, hoặc không có thao tác nào được áp dụng. Điều này duy trì tính nhất quán của dữ liệu trong trường hợp xảy ra lỗi hoặc crash. Ngoài ra, gom nhiều thao tác trong một transaction cải thiện đáng kể hiệu suất bằng cách giảm truy cập đĩa.

### #281. Làm thế nào để thực thi nhiều thao tác trong một transaction bằng sqflite?
**Mức độ:** `Mid-level`

Phương thức transaction nhận một hàm async nhận vào một đối tượng Transaction. Tất cả các thao tác thực hiện qua đối tượng này được gom lại với nhau. Nếu một exception được ném ra, tất cả các thay đổi sẽ tự động được rollback, đảm bảo tính toàn vẹn dữ liệu.

### #282. Lợi ích của việc sử dụng Batch trong sqflite so với các thao tác riêng lẻ là gì?
**Mức độ:** `Mid-level`

Một Batch tích lũy nhiều thao tác và thực thi chúng trong một transaction được tối ưu hóa duy nhất. Không giống như vòng lặp các insert riêng lẻ, batch giảm thiểu số lần đi lại tới cơ sở dữ liệu và overhead đồng bộ hóa, cải thiện đáng kể hiệu suất cho các thao tác hàng loạt.

### #283. Làm thế nào để triển khai quan hệ one-to-many giữa hai bảng trong sqflite?
**Mức độ:** `Mid-level`

Quan hệ one-to-many được triển khai bằng một khóa ngoại trong bảng con tham chiếu đến khóa chính của bảng cha. Trong SQLite, thêm REFERENCES vào CREATE TABLE sẽ ghi nhận quan hệ, nhưng ràng buộc FOREIGN KEY yêu cầu bật PRAGMA foreign_keys = ON.

### #284. Làm thế nào để triển khai quan hệ many-to-many giữa hai bảng trong sqflite?
**Mức độ:** `Mid-level`

Quan hệ many-to-many cần một bảng nối (hoặc bảng pivot) chứa các khóa ngoại của cả hai bảng. Bảng trung gian này lưu trữ mỗi liên kết dưới dạng một hàng riêng biệt, cho phép nhiều bản ghi từ một bảng liên kết với nhiều bản ghi từ bảng kia.

### #285. Làm thế nào để thực hiện join giữa hai bảng với sqflite?
**Mức độ:** `Mid-level`

sqflite không cung cấp phương thức join cấp cao. Bạn cần sử dụng rawQuery với một truy vấn SQL JOIN tiêu chuẩn. Điều này mang lại sự linh hoạt hoàn toàn cho INNER JOIN, LEFT JOIN hoặc các loại join khác, cũng như các điều kiện ON phức tạp.

### #286. Làm thế nào để tạo một index nhằm cải thiện hiệu suất truy vấn trong sqflite?
**Mức độ:** `Mid-level`

Index được thêm thông qua CREATE INDEX trong một truy vấn execute. Chúng tăng tốc đáng kể việc tìm kiếm trên các cột được lập chỉ mục, đặc biệt là với các mệnh đề WHERE thường xuyên. Tuy nhiên, chúng làm chậm việc chèn một chút và tăng kích thước cơ sở dữ liệu.

### #287. Tham số openDatabase nào cấu hình chế độ journaling để cải thiện hiệu suất ghi?
**Mức độ:** `Mid-level`

Chế độ WAL (Write-Ahead Logging) có thể được bật thông qua một truy vấn PRAGMA sau khi mở cơ sở dữ liệu. Nó cải thiện hiệu suất bằng cách cho phép đọc đồng thời trong khi ghi và giảm sự phân mảnh của file cơ sở dữ liệu.

### #288. Làm thế nào để tránh các vấn đề về tương tranh khi truy cập cơ sở dữ liệu từ nhiều Isolate?
**Mức độ:** `Mid-level`

Mỗi Isolate phải mở kết nối cơ sở dữ liệu riêng vì các instance Database không thể được chia sẻ giữa các Isolate. Sử dụng chế độ WAL cho phép đọc đồng thời an toàn. Đối với việc ghi, hãy triển khai một mẫu serialization hoặc sử dụng một Isolate chuyên dụng duy nhất.

### #289. Sự khác biệt giữa ConflictAlgorithm.replace và ConflictAlgorithm.abort trong sqflite là gì?
**Mức độ:** `Mid-level`

ConflictAlgorithm.replace xóa hàng hiện có bị xung đột và chèn hàng mới, hữu ích cho upsert. ConflictAlgorithm.abort hủy thao tác và ném ra một exception, giữ nguyên dữ liệu hiện có. Lựa chọn phụ thuộc vào hành vi mong muốn khi khóa bị trùng.

### #290. Làm thế nào để đóng kết nối cơ sở dữ liệu sqflite đúng cách nhằm giải phóng tài nguyên?
**Mức độ:** `Mid-level`

Phương thức close giải phóng các tài nguyên native và đóng file cơ sở dữ liệu. Điều quan trọng là phải gọi nó trước khi xóa file hoặc khi đóng ứng dụng. Sau close, bất kỳ thao tác nào trên instance Database sẽ ném ra một exception.

### #291. Cách tiếp cận nào được khuyến nghị để kiểm thử các thao tác cơ sở dữ liệu sqflite trong Flutter?
**Mức độ:** `Mid-level`

Sử dụng cơ sở dữ liệu in-memory với inMemoryDatabasePath cho phép kiểm thử nhanh và độc lập. Package sqflite_common_ffi cung cấp một triển khai tương thích với kiểm thử trên desktop. Mỗi bài test nên tạo và hủy cơ sở dữ liệu riêng để đảm bảo sự độc lập.
