# 21. Tối ưu hóa hiệu năng

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 26
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#421** (`Senior`) — Mục đích chính của việc thêm index trên một cột cơ sở dữ liệu là gì?
- **#422** (`Senior`) — Làm thế nào để tạo một index tổng hợp trên các cột user_id và created_at trong một migration của Rails?
- **#423** (`Senior`) — Vấn đề N+1 trong ngữ cảnh của ActiveRecord là gì?
- **#424** (`Senior`) — Nên dùng phương thức ActiveRecord nào để giải quyết vấn đề N+1 bằng cách tải các liên kết trước?
- **#425** (`Senior`) — Vai trò của gem Bullet trong việc tối ưu hóa hiệu năng Rails là gì?
- **#426** (`Senior`) — Sự khác biệt chính giữa includes và joins trong ActiveRecord là gì?
- **#427** (`Senior`) — Công cụ nào cho phép profiling hiệu năng ứng dụng Rails trực tiếp trong trình duyệt?
- **#428** (`Senior`) — Làm thế nào để sử dụng EXPLAIN để phân tích kế hoạch thực thi của một truy vấn ActiveRecord?
- **#429** (`Senior`) — Vai trò của máy chủ Puma trong một ứng dụng Rails là gì và nó ảnh hưởng đến hiệu năng như thế nào?
- **#430** (`Senior`) — Làm thế nào để cấu hình số lượng workers và threads trong Puma để tối ưu hóa hiệu năng?
- **#431** (`Senior`) — thread-safety là gì và tại sao nó quan trọng trong một ứng dụng Rails multi-threaded?
- **#432** (`Senior`) — connection pool trong ActiveRecord là gì và làm thế nào để cấu hình nó?
- **#433** (`Senior`) — Phương thức select của ActiveRecord có thể cải thiện hiệu suất truy vấn như thế nào?
- **#434** (`Senior`) — Sự khác biệt giữa preload và eager_load trong ActiveRecord là gì?
- **#435** (`Senior`) — Làm thế nào để xử lý hiệu quả một số lượng lớn bản ghi mà không làm cạn kiệt bộ nhớ?
- **#436** (`Senior`) — Khi nào nên dùng pluck thay vì map để trích xuất giá trị từ một collection ActiveRecord?
- **#437** (`Senior`) — Làm thế nào để xác định các truy vấn SQL chậm trong log Rails ở môi trường production?
- **#438** (`Senior`) — Nên dùng loại index nào để tối ưu hóa các truy vấn với LIKE 'prefix%' trong PostgreSQL?
- **#439** (`Senior`) — Tác động của index đến các thao tác ghi (INSERT, UPDATE, DELETE) là gì?
- **#440** (`Senior`) — Làm thế nào để tránh full table scans khi dùng các hàm SQL trong mệnh đề WHERE?
- **#441** (`Senior`) — Làm thế nào để dùng counter cache nhằm tránh các truy vấn COUNT(*) lặp đi lặp lại?
- **#442** (`Senior`) — Partial index là gì và khi nào nên dùng để tối ưu hiệu năng?
- **#443** (`Senior`) — Ruby on Rails xử lý Global Interpreter Lock (GIL) như thế nào và tác động đến tính đồng thời ra sao?
- **#444** (`Senior`) — Làm thế nào để tối ưu các cập nhật hàng loạt mà không khởi tạo từng đối tượng ActiveRecord?
- **#445** (`Senior`) — Làm thế nào để đo mức tiêu thụ bộ nhớ của ứng dụng Rails và xác định rò rỉ?
- **#446** (`Senior`) — Nên áp dụng chiến lược nào để quản lý các kết nối cơ sở dữ liệu trong môi trường multi-threaded với Sidekiq?

---

## Câu hỏi & Câu trả lời nhanh

### #421. Mục đích chính của việc thêm index trên một cột cơ sở dữ liệu là gì?
**Mức độ:** `Senior`

Một index tăng tốc các truy vấn tìm kiếm bằng cách tạo ra một cấu trúc dữ liệu được tối ưu hóa (thường là B-tree) giúp tránh quét tất cả các hàng trong bảng. Nếu không có index, cơ sở dữ liệu thực hiện sequential scan có thể rất chậm trên các bảng lớn. Các cột thường được dùng trong mệnh đề WHERE, ORDER BY hoặc join là ứng viên lý tưởng để lập chỉ mục.

### #422. Làm thế nào để tạo một index tổng hợp trên các cột user_id và created_at trong một migration của Rails?
**Mức độ:** `Senior`

Phương thức add_index nhận một mảng các cột để tạo một index tổng hợp. Thứ tự cột rất quan trọng: index sẽ hiệu quả cho các truy vấn lọc trước theo user_id, sau đó created_at, nhưng không hiệu quả cho các truy vấn chỉ lọc theo created_at. Một index tổng hợp là tối ưu cho các truy vấn sử dụng các cột từ trái sang phải.

### #423. Vấn đề N+1 trong ngữ cảnh của ActiveRecord là gì?
**Mức độ:** `Senior`

Vấn đề N+1 xảy ra khi một truy vấn ban đầu lấy về N bản ghi, sau đó N truy vấn bổ sung được thực thi để tải các liên kết của mỗi bản ghi. Ví dụ, tải 100 posts rồi thực hiện 100 truy vấn riêng lẻ cho các tác giả. Mẫu này nhân số lượng truy vấn lên và làm giảm hiệu năng nghiêm trọng. Giải pháp là sử dụng includes, preload hoặc eager_load để tải các liên kết trong một hoặc hai truy vấn.

### #424. Nên dùng phương thức ActiveRecord nào để giải quyết vấn đề N+1 bằng cách tải các liên kết trước?
**Mức độ:** `Senior`

Phương thức includes tải các liên kết trước (eager loading) để tránh các truy vấn N+1. Rails tự động chọn giữa preload (các truy vấn riêng biệt) và eager_load (LEFT OUTER JOIN) tùy theo ngữ cảnh. Đối với danh sách posts kèm tác giả của chúng, Post.includes(:author).all chỉ tạo ra 2 truy vấn thay vì N+1. Sử dụng preload một cách rõ ràng nếu muốn buộc dùng các truy vấn riêng biệt.

### #425. Vai trò của gem Bullet trong việc tối ưu hóa hiệu năng Rails là gì?
**Mức độ:** `Senior`

Bullet tự động phát hiện các vấn đề N+1 và việc tải liên kết không cần thiết (unused eager loading) trong quá trình phát triển. Nó hiển thị cảnh báo trong trình duyệt, log hoặc qua popup JavaScript khi phát hiện các vấn đề này. Điều này cho phép sửa các truy vấn kém hiệu quả trước khi đưa lên production. Bullet là công cụ chỉ dành cho phát triển, không nên bật ở môi trường production.

### #426. Sự khác biệt chính giữa includes và joins trong ActiveRecord là gì?
**Mức độ:** `Senior`

joins thực hiện một SQL INNER JOIN và không tải dữ liệu liên kết vào bộ nhớ - nó chỉ dùng để lọc hoặc sắp xếp theo các liên kết. includes thực sự tải dữ liệu liên kết vào bộ nhớ để tránh các truy vấn N+1. Dùng joins để lọc khi không cần dữ liệu liên kết, và dùng includes khi bạn muốn truy cập dữ liệu liên kết trong mã Ruby.

### #427. Công cụ nào cho phép profiling hiệu năng ứng dụng Rails trực tiếp trong trình duyệt?
**Mức độ:** `Senior`

rack-mini-profiler hiển thị một huy hiệu hiệu năng ở góc trang web, cho thấy thời gian render, các truy vấn SQL đã thực thi và thời lượng của chúng. Nó cho phép nhanh chóng xác định các trang chậm và các truy vấn có vấn đề. Công cụ này có thể được cấu hình để lưu kết quả vào Redis nhằm phân tích trên môi trường staging hoặc production.

### #428. Làm thế nào để sử dụng EXPLAIN để phân tích kế hoạch thực thi của một truy vấn ActiveRecord?
**Mức độ:** `Senior`

Phương thức explain hiển thị kế hoạch thực thi của truy vấn SQL, cho thấy cách cơ sở dữ liệu sẽ thực thi truy vấn (sequential scan, sử dụng index, join). Điều này giúp xác định các truy vấn không hiệu quả không dùng index hoặc thực hiện quét toàn bộ bảng. Trong PostgreSQL, thêm analyze: true sẽ hiển thị thời gian thực thi thực tế.

### #429. Vai trò của máy chủ Puma trong một ứng dụng Rails là gì và nó ảnh hưởng đến hiệu năng như thế nào?
**Mức độ:** `Senior`

Puma là máy chủ HTTP mặc định của Rails 5+. Nó sử dụng mô hình lai đa luồng và đa tiến trình (workers) để xử lý nhiều yêu cầu đồng thời. Mỗi worker là một tiến trình riêng biệt với thread pool của riêng nó. Kiến trúc này xử lý tính đồng thời một cách hiệu quả và tận dụng các bộ xử lý đa lõi.

### #430. Làm thế nào để cấu hình số lượng workers và threads trong Puma để tối ưu hóa hiệu năng?
**Mức độ:** `Senior`

Cấu hình Puma được thực hiện trong config/puma.rb. Số lượng workers nên khớp với số CPU core khả dụng (WEB_CONCURRENCY). Số lượng threads phụ thuộc vào bản chất của ứng dụng: nhiều thread hơn cho ứng dụng I/O-bound, ít hơn cho ứng dụng CPU-bound. Một công thức phổ biến là 2-5 thread cho mỗi worker với số worker bằng số CPU core.

### #431. thread-safety là gì và tại sao nó quan trọng trong một ứng dụng Rails multi-threaded?
**Mức độ:** `Senior`

thread-safety đảm bảo rằng mã hoạt động chính xác khi được thực thi bởi nhiều thread cùng lúc. Vấn đề phát sinh khi các thread sửa đổi dữ liệu được chia sẻ (biến lớp, biến toàn cục) mà không có sự đồng bộ hóa. Bản thân Rails đã thread-safe từ phiên bản 4, nhưng các gem và mã ứng dụng cũng phải như vậy. Tránh các biến mutable được chia sẻ và sử dụng mutex nếu cần.

### #432. connection pool trong ActiveRecord là gì và làm thế nào để cấu hình nó?
**Mức độ:** `Senior`

connection pool quản lý một tập hợp các kết nối cơ sở dữ liệu có thể tái sử dụng. Mỗi thread cần một kết nối để thực thi các truy vấn. Kích thước pool phải ít nhất bằng số thread trên mỗi worker. Việc cấu hình được thực hiện trong database.yml với tùy chọn pool. Pool quá nhỏ gây ra timeout, pool quá lớn lãng phí tài nguyên máy chủ cơ sở dữ liệu.

### #433. Phương thức select của ActiveRecord có thể cải thiện hiệu suất truy vấn như thế nào?
**Mức độ:** `Senior`

Phương thức select cho phép chỉ truy xuất các cột cần thiết thay vì tất cả các cột (SELECT *). Điều này giảm lượng dữ liệu được chuyển từ cơ sở dữ liệu và bộ nhớ mà các đối tượng Ruby sử dụng. Ví dụ, User.select(:id, :name) hiệu quả hơn User.all nếu chỉ id và name được sử dụng. Lưu ý: các thuộc tính không được chọn sẽ không thể truy cập.

### #434. Sự khác biệt giữa preload và eager_load trong ActiveRecord là gì?
**Mức độ:** `Senior`

preload thực thi các truy vấn riêng biệt cho mỗi association (SELECT * FROM posts; SELECT * FROM authors WHERE id IN (...)). eager_load sử dụng LEFT OUTER JOIN để tải mọi thứ trong một truy vấn duy nhất. preload thường hiệu quả hơn trừ khi lọc trên các association. includes tự động chọn giữa hai phương án dựa trên ngữ cảnh (sử dụng eager_load nếu các điều kiện áp dụng cho association).

### #435. Làm thế nào để xử lý hiệu quả một số lượng lớn bản ghi mà không làm cạn kiệt bộ nhớ?
**Mức độ:** `Senior`

Phương thức find_each tải các bản ghi theo batch (mặc định 1000) thay vì tải tất cả vào bộ nhớ. Khác với all.each tải mọi thứ vào bộ nhớ, find_each thực hiện các truy vấn phân trang với LIMIT và OFFSET. Phương thức in_batches cho phép làm việc trên các batch ActiveRecord::Relation cho các thao tác theo nhóm như update hàng loạt.

### #436. Khi nào nên dùng pluck thay vì map để trích xuất giá trị từ một collection ActiveRecord?
**Mức độ:** `Senior`

pluck thực thi một truy vấn SQL chọn lọc (SELECT column) và trả về trực tiếp một mảng các giá trị mà không khởi tạo các đối tượng ActiveRecord. Cách này hiệu quả hơn nhiều so với User.all.map(&:email), vốn khởi tạo tất cả các đối tượng trước khi trích xuất email. Hãy dùng pluck khi chỉ cần các giá trị chứ không cần các đối tượng đầy đủ. pluck kích hoạt truy vấn SQL ngay lập tức.

### #437. Làm thế nào để xác định các truy vấn SQL chậm trong log Rails ở môi trường production?
**Mức độ:** `Senior`

Rails tự động ghi log thời lượng của mỗi truy vấn SQL. Cấu hình config.active_record.warn_on_records_fetched_greater_than để cảnh báo khi quá nhiều bản ghi được tải. Các công cụ như New Relic, Skylight hoặc Scout APM cung cấp phân tích chi tiết về các truy vấn chậm. Trong môi trường phát triển, rack-mini-profiler và gem query_track giúp xác định các vấn đề về hiệu năng.

### #438. Nên dùng loại index nào để tối ưu hóa các truy vấn với LIKE 'prefix%' trong PostgreSQL?
**Mức độ:** `Senior`

Đối với tìm kiếm theo tiền tố (LIKE 'abc%'), có thể dùng index B-tree tiêu chuẩn với operator class varchar_pattern_ops hoặc text_pattern_ops. Điều này cho phép PostgreSQL dùng index cho các tìm kiếm bắt đầu bằng một tiền tố. Đối với tìm kiếm dạng LIKE '%abc%', cần một index GIN với pg_trgm vì index B-tree không hoạt động với các wildcards ở đầu.

### #439. Tác động của index đến các thao tác ghi (INSERT, UPDATE, DELETE) là gì?
**Mức độ:** `Senior`

Mỗi index phải được cập nhật trong các thao tác ghi, điều này làm chậm INSERT, UPDATE và DELETE. Một bảng càng có nhiều index thì ghi càng chậm. Cần tìm sự cân bằng giữa hiệu năng đọc (được cải thiện nhờ index) và hiệu năng ghi (bị giảm do index). Hãy loại bỏ các index không dùng hoặc dư thừa để tối ưu hóa việc ghi.

### #440. Làm thế nào để tránh full table scans khi dùng các hàm SQL trong mệnh đề WHERE?
**Mức độ:** `Senior`

Khi một hàm được áp dụng lên một cột đã được lập index (WHERE LOWER(email) = 'test'), index tiêu chuẩn sẽ không được dùng vì các giá trị đã lưu không khớp với các giá trị đã biến đổi. Giải pháp là tạo một index hàm (expression index) trên kết quả của hàm. Trong Rails: add_index :users, 'LOWER(email)'. Điều này cho phép cơ sở dữ liệu dùng index cho các truy vấn với hàm này.

### #441. Làm thế nào để dùng counter cache nhằm tránh các truy vấn COUNT(*) lặp đi lặp lại?
**Mức độ:** `Senior`

Counter cache lưu số lượng liên kết trong một cột riêng của bản ghi cha (ví dụ: posts_count trên users). Rails tự động tăng/giảm bộ đếm này khi tạo và xóa. Điều này tránh được truy vấn COUNT(*) mỗi lần hiển thị. Thêm counter_cache: true vào liên kết belongs_to và tạo cột với hậu tố _count trong bảng cha.

### #442. Partial index là gì và khi nào nên dùng để tối ưu hiệu năng?
**Mức độ:** `Senior`

Partial index chỉ lập index cho một tập con các hàng dựa trên điều kiện WHERE. Ví dụ, chỉ lập index cho người dùng đang hoạt động: add_index :users, :email, where: 'active = true'. Điều này giảm kích thước index và tăng tốc các truy vấn khớp với điều kiện này. Lý tưởng cho các cột có phân bố không đồng đều, nơi đa số truy vấn nhắm vào một tập con cụ thể.

### #443. Ruby on Rails xử lý Global Interpreter Lock (GIL) như thế nào và tác động đến tính đồng thời ra sao?
**Mức độ:** `Senior`

GIL (Global VM Lock trong Ruby) ngăn việc thực thi song song mã Ruby trên nhiều core CPU trong cùng một process. Tuy nhiên, GIL được giải phóng trong các thao tác I/O (truy vấn DB, gọi HTTP). Để có song song CPU-bound thực sự, hãy dùng nhiều Puma workers (process riêng biệt). Với các thao tác I/O-bound, thread hiệu quả vì GIL được giải phóng trong khi chờ.

### #444. Làm thế nào để tối ưu các cập nhật hàng loạt mà không khởi tạo từng đối tượng ActiveRecord?
**Mức độ:** `Senior`

Phương thức update_all thực thi một UPDATE SQL trực tiếp mà không khởi tạo đối tượng hay kích hoạt callback. Nó nhanh hơn nhiều so với việc lặp qua từng record bằng save. Ví dụ, User.where(active: false).update_all(deleted_at: Time.current). Lưu ý: các validation và callback không được thực thi. Đối với chèn hàng loạt, dùng insert_all (Rails 6+).

### #445. Làm thế nào để đo mức tiêu thụ bộ nhớ của ứng dụng Rails và xác định rò rỉ?
**Mức độ:** `Senior`

Các gem memory_profiler và derailed_benchmarks cho phép profiling bộ nhớ. memory_profiler phân tích việc cấp phát đối tượng trong một khối mã. derailed_benchmarks đo bộ nhớ lúc khởi động và trong các request. Trên production, các công cụ như Scout hay Skylight giám sát bộ nhớ. Các rò rỉ thường gặp bao gồm biến lớp ngày càng phình to, cache không giới hạn và các kết nối không được đóng.

### #446. Nên áp dụng chiến lược nào để quản lý các kết nối cơ sở dữ liệu trong môi trường multi-threaded với Sidekiq?
**Mức độ:** `Senior`

Sidekiq dùng thread để thực thi các job song song. Mỗi thread cần một kết nối cơ sở dữ liệu. Connection pool (database.yml) phải được cấu hình với ít nhất số lượng kết nối bằng số thread của Sidekiq (concurrency). Một thực hành tốt là pool = Sidekiq concurrency + buffer. Sidekiq tự động giải phóng kết nối sau mỗi job thông qua middleware Sidekiq::Middleware::Server::ActiveRecord.
