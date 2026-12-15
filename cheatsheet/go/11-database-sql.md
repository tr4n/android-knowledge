# 11. Database/SQL

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#206** (`Mid-level`) — Sự khác biệt chính giữa DB.Query và DB.Exec là gì?
- **#207** (`Mid-level`) — Tại sao việc đóng đối tượng Rows sau một truy vấn lại quan trọng?
- **#208** (`Mid-level`) — Nên dùng phương thức nào để lấy một hàng kết quả duy nhất?
- **#209** (`Mid-level`) — Làm thế nào để mở kết nối đến cơ sở dữ liệu với database/sql?
- **#210** (`Mid-level`) — Phương thức rows.Scan() trả về gì?
- **#211** (`Mid-level`) — Làm thế nào để duyệt đúng qua kết quả của một Query?
- **#212** (`Mid-level`) — Chức năng của sql.DB trong database/sql là gì?
- **#213** (`Mid-level`) — Làm thế nào để ngăn chặn SQL injection với database/sql?
- **#214** (`Mid-level`) — Mục đích của prepared statement là gì?
- **#215** (`Mid-level`) — Làm thế nào để xử lý một cột SQL nullable trong quá trình scan?
- **#216** (`Mid-level`) — Làm thế nào để bắt đầu một transaction với database/sql?
- **#217** (`Mid-level`) — Điều gì xảy ra nếu bạn không gọi cả Commit lẫn Rollback trên một transaction?
- **#218** (`Mid-level`) — Trong trường hợp nào nên dùng DB.QueryRow thay vì DB.Query?
- **#219** (`Mid-level`) — Làm thế nào để chuẩn bị một query để thực thi nhiều lần?
- **#220** (`Mid-level`) — Sự khác biệt giữa sql.NullString và *string khi scan một cột nullable là gì?
- **#221** (`Mid-level`) — Làm thế nào để cấu hình số lượng kết nối mở tối đa trong pool?
- **#222** (`Mid-level`) — Tại sao nên dùng context.Context với các phương thức của database/sql?
- **#223** (`Mid-level`) — Result.RowsAffected() trả về gì sau một Exec?
- **#224** (`Mid-level`) — Làm thế nào để xử lý lỗi đúng cách khi sử dụng transaction?
- **#225** (`Mid-level`) — Đâu là cách thực hành tốt nhất để chia sẻ một instance sql.DB trong một ứng dụng?
- **#226** (`Mid-level`) — Làm thế nào để phát hiện rằng một truy vấn QueryRow không trả về hàng nào?
- **#227** (`Mid-level`) — Tại sao nên sử dụng db.Ping() sau sql.Open()?

---

## Câu hỏi & Câu trả lời nhanh

### #206. Sự khác biệt chính giữa DB.Query và DB.Exec là gì?
**Mức độ:** `Mid-level`

DB.Query được dùng để thực thi các truy vấn SELECT trả về các hàng dữ liệu, trong khi DB.Exec dùng để thực thi các lệnh SQL không trả về kết quả (INSERT, UPDATE, DELETE). Query trả về một đối tượng Rows phải được duyệt qua và đóng bằng rows.Close(), còn Exec trả về một Result chứa số hàng bị ảnh hưởng và ID được chèn cuối cùng.

### #207. Tại sao việc đóng đối tượng Rows sau một truy vấn lại quan trọng?
**Mức độ:** `Mid-level`

Đóng Rows bằng rows.Close() giải phóng các tài nguyên kết nối database, cho phép kết nối trở về pool. Nếu không đóng, các kết nối vẫn bận và pool có thể cạn kiệt, gây tắc nghẽn. Nên dùng defer rows.Close() ngay sau khi kiểm tra lỗi của Query để đảm bảo việc đóng ngay cả khi có lỗi xảy ra sau đó.

### #208. Nên dùng phương thức nào để lấy một hàng kết quả duy nhất?
**Mức độ:** `Mid-level`

DB.QueryRow được thiết kế riêng để lấy một hàng duy nhất và trả về một đối tượng Row (số ít). Khác với Query trả về Rows và yêu cầu duyệt bằng rows.Next(), QueryRow đơn giản hóa mã bằng cách cho phép scan trực tiếp. Việc xử lý lỗi diễn ra trong quá trình Scan, trong đó sql.ErrNoRows cho biết không tìm thấy hàng nào.

### #209. Làm thế nào để mở kết nối đến cơ sở dữ liệu với database/sql?
**Mức độ:** `Mid-level`

Việc mở kết nối được thực hiện bằng sql.Open, nhận tên driver và một chuỗi kết nối (DSN). Hàm này thực sự không kiểm tra kết nối, nó chỉ xác thực các tham số. Để xác minh rằng cơ sở dữ liệu có thể truy cập được, bạn phải gọi db.Ping() sau Open. driver phải được import bằng blank identifier.

### #210. Phương thức rows.Scan() trả về gì?
**Mức độ:** `Mid-level`

Phương thức Scan chỉ trả về một lỗi (hoặc nil khi thành công). Nó sao chép các giá trị cột của hàng hiện tại vào các biến được truyền làm tham số bằng con trỏ. Số lượng đích phải khớp chính xác với số cột trong SELECT. Việc chuyển đổi kiểu được driver xử lý tự động theo các kiểu Go được cung cấp.

### #211. Làm thế nào để duyệt đúng qua kết quả của một Query?
**Mức độ:** `Mid-level`

Việc duyệt được thực hiện bằng vòng lặp for có rows.Next() làm điều kiện. Next() chuyển sang hàng tiếp theo và trả về false khi không còn hàng nào hoặc khi có lỗi. Sau vòng lặp, bạn phải kiểm tra rows.Err() để phát hiện các lỗi xảy ra trong khi duyệt. Scan() phải được gọi ở mỗi lần lặp để lấy các giá trị của hàng hiện tại.

### #212. Chức năng của sql.DB trong database/sql là gì?
**Mức độ:** `Mid-level`

sql.DB đại diện cho một connection pool đến cơ sở dữ liệu, không phải một kết nối duy nhất. Nó tự động quản lý việc tạo, tái sử dụng và đóng các kết nối khi cần. Đối tượng DB là thread-safe và nên được chia sẻ trong toàn bộ ứng dụng thay vì tạo cho mỗi truy vấn. Các tham số của pool có thể được cấu hình bằng SetMaxOpenConns và SetMaxIdleConns.

### #213. Làm thế nào để ngăn chặn SQL injection với database/sql?
**Mức độ:** `Mid-level`

Việc ngăn chặn SQL injection được thực hiện bằng cách sử dụng placeholder với các phương thức Query, Exec, v.v. Các giá trị được truyền riêng biệt với query SQL và được driver tự động escape. Đừng bao giờ nối chuỗi giá trị của người dùng trực tiếp vào chuỗi SQL. Placeholder khác nhau tùy theo driver: ? cho MySQL, $1 $2 cho PostgreSQL, :name cho Oracle.

### #214. Mục đích của prepared statement là gì?
**Mức độ:** `Mid-level`

Prepared statement cho phép chuẩn bị một query một lần rồi thực thi nó nhiều lần với các tham số khác nhau, giúp cải thiện hiệu năng. Cơ sở dữ liệu biên dịch và tối ưu query trong quá trình chuẩn bị. Ngoài ra, chúng tăng cường bảo mật chống lại SQL injection bằng cách tách biệt nghiêm ngặt cấu trúc query khỏi dữ liệu. Statement phải được đóng bằng Close() sau khi sử dụng.

### #215. Làm thế nào để xử lý một cột SQL nullable trong quá trình scan?
**Mức độ:** `Mid-level`

Để xử lý các cột NULL, bạn phải sử dụng các kiểu sql.NullString, sql.NullInt64, sql.NullBool, v.v. Các kiểu này có một trường Valid cho biết giá trị có phải không-NULL hay không và một trường chứa giá trị thực tế. Scan trực tiếp vào một kiểu Go gốc (string, int) sẽ gây ra lỗi nếu cột chứa NULL. Con trỏ cũng hoạt động nhưng các kiểu Null cung cấp ngữ nghĩa tốt hơn.

### #216. Làm thế nào để bắt đầu một transaction với database/sql?
**Mức độ:** `Mid-level`

Transaction được bắt đầu bằng db.Begin() hoặc db.BeginTx() để kiểm soát nhiều hơn (timeout, isolation). Các phương thức này trả về một đối tượng *sql.Tx có các phương thức Query, Exec, v.v. riêng. Transaction phải kết thúc bằng tx.Commit() khi thành công hoặc tx.Rollback() khi có lỗi. Nên dùng defer để đảm bảo rollback trong trường hợp panic.

### #217. Điều gì xảy ra nếu bạn không gọi cả Commit lẫn Rollback trên một transaction?
**Mức độ:** `Mid-level`

Nếu cả Commit lẫn Rollback đều không được gọi, transaction vẫn mở và giữ kết nối database của nó cho đến khi hết hạn (timeout) hoặc chương trình kết thúc. Điều này chặn một connection từ pool, giảm tài nguyên khả dụng và có thể gây ra deadlock. Transaction cuối cùng sẽ bị máy chủ hủy nhưng với tác động tiêu cực đến hiệu năng. Luôn dùng defer tx.Rollback() ngay từ đầu.

### #218. Trong trường hợp nào nên dùng DB.QueryRow thay vì DB.Query?
**Mức độ:** `Mid-level`

QueryRow là tối ưu khi mong đợi lấy chính xác một hàng, ví dụ khi tìm kiếm theo ID duy nhất hoặc một phép tổng hợp như COUNT. Nó đơn giản hóa mã bằng cách tránh vòng lặp Next() và việc đóng Rows một cách rõ ràng. Nếu không tìm thấy hàng nào, Scan() trả về sql.ErrNoRows. Nếu query có thể trả về không hoặc nhiều hàng, hãy dùng Query thay thế.

### #219. Làm thế nào để chuẩn bị một query để thực thi nhiều lần?
**Mức độ:** `Mid-level`

Bạn phải dùng db.Prepare() để biên dịch query và trả về một *sql.Stmt. Statement này có các phương thức Exec(), Query() và QueryRow() riêng nhận các tham số placeholder. Statement có thể được thực thi nhiều lần với các tham số khác nhau mà không cần biên dịch lại. Sau khi dùng, bạn phải đóng statement bằng stmt.Close() để giải phóng tài nguyên, thường là với defer.

### #220. Sự khác biệt giữa sql.NullString và *string khi scan một cột nullable là gì?
**Mức độ:** `Mid-level`

sql.NullString có một trường Valid giúp phân biệt rõ ràng giá trị NULL với chuỗi rỗng, từ đó cải thiện độ rõ ràng của mã. Một con trỏ *string sẽ là nil cho NULL và là con trỏ tới chuỗi rỗng cho giá trị rỗng, điều này có thể gây nhầm lẫn. NullString mang lại ngữ nghĩa nghiệp vụ tốt hơn và tránh được lỗi diễn giải, mặc dù cả hai cách tiếp cận đều hoạt động về mặt kỹ thuật.

### #221. Làm thế nào để cấu hình số lượng kết nối mở tối đa trong pool?
**Mức độ:** `Mid-level`

Việc cấu hình được thực hiện bằng db.SetMaxOpenConns(n), thiết lập số lượng kết nối đồng thời tối đa. Giá trị quá thấp có thể gây ra chờ đợi không cần thiết, giá trị quá cao có thể làm quá tải cơ sở dữ liệu. Giá trị mặc định là không giới hạn, điều này có thể nguy hiểm. Bạn cũng nên cấu hình SetMaxIdleConns cho số lượng kết nối nhàn rỗi cần giữ lại và SetConnMaxLifetime cho thời gian sống tối đa.

### #222. Tại sao nên dùng context.Context với các phương thức của database/sql?
**Mức độ:** `Mid-level`

Các phương thức có Context (QueryContext, ExecContext, v.v.) cho phép quản lý timeout, hủy bỏ và deadline để tránh các truy vấn chạy vô thời hạn. context có thể lan truyền việc hủy từ một yêu cầu HTTP xuống tới cơ sở dữ liệu. Khi bị hủy, kết nối được trả về pool và truy vấn bị ngắt. Điều này rất quan trọng cho tính bền vững của ứng dụng production.

### #223. Result.RowsAffected() trả về gì sau một Exec?
**Mức độ:** `Mid-level`

RowsAffected() trả về số hàng bị thay đổi bởi truy vấn (INSERT, UPDATE, DELETE) dưới dạng int64 và một lỗi có thể xảy ra. Thông tin này hữu ích để xác minh rằng một thao tác đã ảnh hưởng đến các hàng như mong đợi. Lưu ý: một số driver không hỗ trợ tính năng này cho tất cả các loại truy vấn. Với INSERT có auto-increment, hãy dùng LastInsertId() để lấy ID được tạo ra.

### #224. Làm thế nào để xử lý lỗi đúng cách khi sử dụng transaction?
**Mức độ:** `Mid-level`

Bạn phải kiểm tra mọi lỗi ở từng bước và gọi tx.Rollback() ngay lập tức khi có lỗi. Thực hành tốt nhất là dùng defer tx.Rollback() ngay từ đầu, vì Rollback() trên một transaction đã commit sẽ không có tác dụng. Nếu tất cả các thao tác thành công, hãy gọi tx.Commit() ở cuối. Cách tiếp cận này đảm bảo một transaction không bao giờ bị để mở trong trường hợp panic hoặc có lỗi giữa chừng.

### #225. Đâu là cách thực hành tốt nhất để chia sẻ một instance sql.DB trong một ứng dụng?
**Mức độ:** `Mid-level`

Đối tượng sql.DB nên được tạo một lần khi khởi động ứng dụng và chia sẻ toàn cục hoặc qua dependency injection. Vì nó thread-safe và quản lý một connection pool, nó được thiết kế để tái sử dụng bởi tất cả các goroutine. Tạo một instance DB mới cho mỗi truy vấn sẽ lãng phí tài nguyên và làm giảm hiệu năng. Không bao giờ đóng DB khi ứng dụng đang chạy, chỉ đóng khi shutdown.

### #226. Làm thế nào để phát hiện rằng một truy vấn QueryRow không trả về hàng nào?
**Mức độ:** `Mid-level`

Khi gọi Scan() trên một Row, nếu không có hàng nào tồn tại, lỗi trả về sẽ là sql.ErrNoRows. Bạn phải so sánh lỗi một cách rõ ràng với giá trị này bằng errors.Is(err, sql.ErrNoRows) đối với Go 1.13+. Lỗi này khác biệt với các lỗi SQL khác và cho phép xử lý trường hợp "không tìm thấy" khác với một lỗi kỹ thuật. Đừng nhầm lẫn với lỗi kết nối hoặc lỗi cú pháp SQL.

### #227. Tại sao nên sử dụng db.Ping() sau sql.Open()?
**Mức độ:** `Mid-level`

sql.Open() chỉ xác thực định dạng tham số nhưng không thực sự thiết lập kết nối đến cơ sở dữ liệu. Gọi db.Ping() buộc mở một kết nối và xác minh rằng cơ sở dữ liệu có thể truy cập được và credentials hợp lệ. Nếu không có Ping, lỗi kết nối chỉ được phát hiện trong query thực sự đầu tiên, điều này có thể che giấu các vấn đề cấu hình khi khởi động ứng dụng.
