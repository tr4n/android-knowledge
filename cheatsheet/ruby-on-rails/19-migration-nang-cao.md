# 19. Migration nâng cao

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#383** (`Mid-level`) — Sự khác biệt giữa các method change và up/down trong một migration Rails là gì?
- **#384** (`Mid-level`) — Làm thế nào để một migration có thể reversible khi Rails không thể tự động suy ra thao tác ngược lại?
- **#385** (`Mid-level`) — Lệnh nào cho phép rollback nhiều migration trong một thao tác duy nhất?
- **#386** (`Mid-level`) — Tại sao nên tránh sử dụng các tham chiếu đến model ActiveRecord trong các migration dữ liệu?
- **#387** (`Mid-level`) — Phương pháp tốt nhất để thực hiện di chuyển dữ liệu trong môi trường production trên một bảng lớn là gì?
- **#388** (`Mid-level`) — Sự khác biệt chính giữa một ràng buộc cơ sở dữ liệu và một validation ActiveRecord là gì?
- **#389** (`Mid-level`) — Làm thế nào để thêm ràng buộc NOT NULL trên một cột hiện có đã chứa các giá trị NULL?
- **#390** (`Mid-level`) — Lợi ích của việc sử dụng add_foreign_key trong một migration thay vì chỉ định nghĩa association trong model là gì?
- **#391** (`Mid-level`) — Nên dùng phương thức nào để ngăn việc rollback một migration không thể đảo ngược?
- **#392** (`Mid-level`) — Làm thế nào để chạy một migration cụ thể theo phiên bản của nó mà không chạy các migration trung gian?
- **#393** (`Mid-level`) — Rủi ro chính của việc chạy rails db:schema:load trong production thay vì rails db:migrate là gì?
- **#394** (`Mid-level`) — Làm thế nào để đảm bảo một migration chạy trong một transaction nhằm cho phép rollback tự động khi có lỗi?
- **#395** (`Mid-level`) — Tại sao nên dùng disable_ddl_transaction! khi tạo một index concurrent trên PostgreSQL?
- **#396** (`Mid-level`) — Cách tiếp cận tốt nhất để đổi tên một cột trong môi trường production mà không có downtime là gì?
- **#397** (`Mid-level`) — Rails sử dụng file nào để theo dõi các migration đã được thực thi?
- **#398** (`Mid-level`) — Làm thế nào để thêm một unique index trên một cột đã chứa các giá trị trùng lặp?
- **#399** (`Mid-level`) — Gem nào thường được dùng để bảo vệ các migration trong môi trường production và phát hiện các thao tác nguy hiểm?
- **#400** (`Mid-level`) — Phương thức nào cho phép chạy code Ruby chỉ khi up nhưng không chạy khi rollback trong một migration change?
- **#401** (`Mid-level`) — Làm thế nào để xử lý trường hợp cần thêm một cột với giá trị mặc định được tính toán động?
- **#402** (`Mid-level`) — Sự khác biệt giữa db/schema.rb và db/structure.sql trong Rails là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #383. Sự khác biệt giữa các method change và up/down trong một migration Rails là gì?
**Mức độ:** `Mid-level`

Method change là cú pháp đơn giản hóa được giới thiệu trong Rails 3.1, cho phép Rails tự động suy ra thao tác ngược lại. Nó hoạt động cho hầu hết các thao tác phổ biến như add_column hoặc create_table. Các method up và down cung cấp khả năng kiểm soát rõ ràng đối với các thao tác áp dụng và rollback, điều này cần thiết khi Rails không thể tự động suy ra thao tác ngược, chẳng hạn như khi xóa dữ liệu hoặc thực hiện các phép biến đổi phức tạp.

### #384. Làm thế nào để một migration có thể reversible khi Rails không thể tự động suy ra thao tác ngược lại?
**Mức độ:** `Mid-level`

Block reversible cho phép định nghĩa rõ ràng các thao tác up và down bên trong một method change. Điều này đặc biệt hữu ích cho các thao tác như remove_column, nơi Rails cần biết kiểu và các tùy chọn của cột để tạo lại nó trong quá trình rollback. Block reversible mang lại sự linh hoạt của up/down trong khi vẫn giữ được cú pháp hiện đại của change.

### #385. Lệnh nào cho phép rollback nhiều migration trong một thao tác duy nhất?
**Mức độ:** `Mid-level`

Lệnh rails db:rollback STEP=n cho phép rollback n migration được thực thi gần nhất. Ví dụ, STEP=3 sẽ rollback ba migration gần nhất theo thứ tự ngược lại so với thứ tự thực thi của chúng. Nếu không có tùy chọn STEP, chỉ migration cuối cùng được rollback. Lệnh này hữu ích để nhanh chóng quay lại trạng thái database trước đó trong quá trình phát triển.

### #386. Tại sao nên tránh sử dụng các tham chiếu đến model ActiveRecord trong các migration dữ liệu?
**Mức độ:** `Mid-level`

Các model ActiveRecord có thể thay đổi theo thời gian với các validation, callbacks hoặc association mới. Một migration được viết hôm nay có thể thất bại vào ngày mai nếu model được tham chiếu bị sửa đổi. Tốt hơn là nên dùng các truy vấn SQL thô hoặc định nghĩa một lớp model tối thiểu trực tiếp trong migration để đảm bảo nó vẫn hoạt động bất kể code ứng dụng thay đổi như thế nào.

### #387. Phương pháp tốt nhất để thực hiện di chuyển dữ liệu trong môi trường production trên một bảng lớn là gì?
**Mức độ:** `Mid-level`

Đối với các bảng lớn, nên xử lý dữ liệu theo từng lô (batch) thay vì tải tất cả vào bộ nhớ. Phương thức find_each hoặc find_in_batches cho phép xử lý các bản ghi theo nhóm 1000 theo mặc định, tránh các vấn đề về bộ nhớ và khóa cơ sở dữ liệu kéo dài. Điều này cũng cho phép commit các thay đổi theo từng lô, giảm rủi ro timeout.

### #388. Sự khác biệt chính giữa một ràng buộc cơ sở dữ liệu và một validation ActiveRecord là gì?
**Mức độ:** `Mid-level`

Các ràng buộc cơ sở dữ liệu được áp dụng ở cấp DBMS và đảm bảo tính toàn vẹn của dữ liệu ngay cả khi mã ứng dụng bị bỏ qua hoặc các ứng dụng khác truy cập cơ sở dữ liệu. Các validation ActiveRecord chạy ở cấp Ruby trước khi chèn và cung cấp thông báo lỗi phong phú hơn. Thực hành tốt nhất là sử dụng cả hai: validation cho trải nghiệm người dùng và ràng buộc để đảm bảo tính toàn vẹn.

### #389. Làm thế nào để thêm ràng buộc NOT NULL trên một cột hiện có đã chứa các giá trị NULL?
**Mức độ:** `Mid-level`

Trước khi thêm ràng buộc NOT NULL, bạn phải cập nhật các bản ghi hiện có bằng một giá trị mặc định trước. Việc migration nên được thực hiện theo hai bước: đầu tiên là một data migration để thay thế các NULL bằng một giá trị phù hợp, sau đó là một migration thứ hai để thêm ràng buộc. Việc cố gắng thêm ràng buộc trực tiếp sẽ thất bại nếu cột tồn tại các NULL.

### #390. Lợi ích của việc sử dụng add_foreign_key trong một migration thay vì chỉ định nghĩa association trong model là gì?
**Mức độ:** `Mid-level`

Một khóa ngoại ở cấp cơ sở dữ liệu đảm bảo tính toàn vẹn tham chiếu ngay cả khi dữ liệu bị sửa đổi trực tiếp qua SQL, qua một console cơ sở dữ liệu, hoặc bởi một ứng dụng khác. Nó ngăn việc tạo ra các bản ghi mồ côi và có thể định nghĩa các hành vi như ON DELETE CASCADE. Chỉ riêng các association ActiveRecord không bảo vệ chống lại các sửa đổi trực tiếp cơ sở dữ liệu.

### #391. Nên dùng phương thức nào để ngăn việc rollback một migration không thể đảo ngược?
**Mức độ:** `Mid-level`

Gọi raise ActiveRecord::IrreversibleMigration trong phương thức down báo hiệu rõ ràng rằng migration này không thể được rollback. Điều này phù hợp với các thao tác phá hủy như xóa dữ liệu hoặc đổi tên cột làm mất thông tin. Khi cố gắng rollback, Rails sẽ hiển thị một thông báo lỗi rõ ràng thay vì hành vi không mong muốn.

### #392. Làm thế nào để chạy một migration cụ thể theo phiên bản của nó mà không chạy các migration trung gian?
**Mức độ:** `Mid-level`

Lệnh rails db:migrate:up VERSION=timestamp chỉ chạy migration có timestamp được chỉ định mà không động đến các migration khác. Tương tự, rails db:migrate:down VERSION=timestamp chỉ rollback migration đó. Điều này hữu ích khi gỡ lỗi hoặc áp dụng lại một migration cụ thể mà không ảnh hưởng đến trạng thái của các migration khác trong cơ sở dữ liệu.

### #393. Rủi ro chính của việc chạy rails db:schema:load trong production thay vì rails db:migrate là gì?
**Mức độ:** `Mid-level`

Lệnh db:schema:load tạo lại cơ sở dữ liệu từ tệp schema.rb và xóa toàn bộ dữ liệu hiện có. Nó chỉ nên được dùng trên cơ sở dữ liệu trống, thường là khi thiết lập ban đầu hoặc cho mục đích kiểm thử. Trong production, luôn dùng db:migrate, vì lệnh này áp dụng các migration một cách tăng dần trong khi vẫn giữ lại dữ liệu hiện có.

### #394. Làm thế nào để đảm bảo một migration chạy trong một transaction nhằm cho phép rollback tự động khi có lỗi?
**Mức độ:** `Mid-level`

Theo mặc định, Rails bọc mỗi migration trong một transaction (trên các cơ sở dữ liệu hỗ trợ điều đó). Đối với các thao tác không thể nằm trong một transaction như một số DDL trên MySQL hoặc các thay đổi index concurrent trên PostgreSQL, bạn có thể tắt hành vi này bằng disable_ddl_transaction!. Transaction mặc định đảm bảo trạng thái nhất quán khi migration thất bại một phần.

### #395. Tại sao nên dùng disable_ddl_transaction! khi tạo một index concurrent trên PostgreSQL?
**Mức độ:** `Mid-level`

PostgreSQL không cho phép tạo index với tùy chọn CONCURRENTLY bên trong một transaction. Index concurrent cho phép tạo index mà không khóa bảng để ghi, điều này rất quan trọng đối với các bảng lớn trong môi trường production. Nếu không có disable_ddl_transaction!, Rails sẽ cố chạy lệnh bên trong một transaction, gây ra lỗi PostgreSQL.

### #396. Cách tiếp cận tốt nhất để đổi tên một cột trong môi trường production mà không có downtime là gì?
**Mức độ:** `Mid-level`

Chiến lược triển khai nhiều bước được khuyến nghị: 1) Thêm cột mới, 2) Triển khai code ghi vào cả hai cột, 3) Di chuyển dữ liệu hiện có, 4) Triển khai code chỉ đọc từ cột mới, 5) Xóa cột cũ. Cách tiếp cận này tránh được lỗi trong quá trình triển khai khi code cũ vẫn đang chạy trên các server cũ.

### #397. Rails sử dụng file nào để theo dõi các migration đã được thực thi?
**Mức độ:** `Mid-level`

Rails sử dụng bảng schema_migrations trong cơ sở dữ liệu để theo dõi các migration đã thực thi. Mỗi migration được thực thi thành công sẽ có timestamp của nó được thêm vào bảng này. Trong quá trình rails db:migrate, Rails so sánh timestamp của các file migration với những timestamp trong bảng để xác định migration nào vẫn cần được thực thi. Đây không phải là một file mà là một bảng metadata.

### #398. Làm thế nào để thêm một unique index trên một cột đã chứa các giá trị trùng lặp?
**Mức độ:** `Mid-level`

Trước khi thêm một unique index, bạn phải làm sạch dữ liệu trước bằng cách xóa hoặc hợp nhất các bản trùng lặp. Một cách tiếp cận phổ biến là xác định các bản trùng lặp bằng truy vấn GROUP BY HAVING COUNT > 1, sau đó quyết định giữ lại bản ghi nào (thường là bản mới nhất hoặc bản có ID thấp nhất). Migration phải bao gồm bước làm sạch này trước khi tạo index.

### #399. Gem nào thường được dùng để bảo vệ các migration trong môi trường production và phát hiện các thao tác nguy hiểm?
**Mức độ:** `Mid-level`

Strong Migrations là một gem phổ biến phân tích các migration và chặn những thao tác có khả năng gây nguy hiểm như thêm cột với giá trị mặc định trên một bảng lớn, đổi tên cột, hoặc xóa các cột đang được code sử dụng. Nó cung cấp hướng dẫn để thực hiện các thao tác này một cách an toàn trong môi trường production mà không gây gián đoạn.

### #400. Phương thức nào cho phép chạy code Ruby chỉ khi up nhưng không chạy khi rollback trong một migration change?
**Mức độ:** `Mid-level`

Phương thức up_only cho phép chạy code chỉ khi áp dụng migration và bỏ qua nó khi rollback. Nó hữu ích cho các migration dữ liệu mà việc đảo ngược thao tác không có ý nghĩa, hoặc cho các thao tác như gửi thông báo không nên lặp lại khi rollback. Nó được dùng bên trong phương thức change.

### #401. Làm thế nào để xử lý trường hợp cần thêm một cột với giá trị mặc định được tính toán động?
**Mức độ:** `Mid-level`

Đối với các giá trị mặc định động, hãy thực hiện theo ba bước trong migration: 1) Thêm cột không có ràng buộc NOT NULL, 2) Cập nhật các bản ghi hiện có với giá trị đã tính qua update_all hoặc find_each, 3) Thêm ràng buộc NOT NULL nếu cần. Một giá trị mặc định SQL tĩnh không thể chứa logic Ruby hoặc tham chiếu đến các cột khác.

### #402. Sự khác biệt giữa db/schema.rb và db/structure.sql trong Rails là gì?
**Mức độ:** `Mid-level`

schema.rb là một tệp Ruby được tạo ra biểu diễn cấu trúc cơ sở dữ liệu theo cách không phụ thuộc vào DBMS. structure.sql là một bản dump SQL gốc nắm bắt tất cả các tính năng đặc thù của DBMS như stored procedure, trigger, view hoặc các kiểu tùy chỉnh. Bạn chuyển sang structure.sql qua config.active_record.schema_format = :sql khi sử dụng các tính năng nâng cao của DBMS.
