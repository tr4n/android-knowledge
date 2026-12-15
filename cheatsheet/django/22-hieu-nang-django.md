# 22. Hiệu năng Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#453** (`Senior`) — Vấn đề hiệu năng phổ biến nhất liên quan đến các query ORM của Django là gì?
- **#454** (`Senior`) — Nên dùng phương thức nào để giải quyết vấn đề N+1 với quan hệ ForeignKey?
- **#455** (`Senior`) — Khi nào nên dùng prefetch_related() thay vì select_related()?
- **#456** (`Senior`) — Làm thế nào để dùng Prefetch() để tùy chỉnh các query prefetch_related()?
- **#457** (`Senior`) — Lợi ích chính của việc thêm index cơ sở dữ liệu trên một trường là gì?
- **#458** (`Senior`) — Làm thế nào để định nghĩa một index trên một trường model của Django?
- **#459** (`Senior`) — Index tổng hợp là gì và khi nào nên dùng nó?
- **#460** (`Senior`) — Công cụ Django nào cho phép hiển thị các query SQL được ORM tạo ra?
- **#461** (`Senior`) — Sự khác biệt giữa only() và defer() trong Django ORM là gì?
- **#462** (`Senior`) — Connection pooling là gì và tại sao nó quan trọng đối với Django?
- **#463** (`Senior`) — Công cụ bên thứ ba nào thường được dùng cho connection pooling với PostgreSQL và Django?
- **#464** (`Senior`) — Làm thế nào để tránh tải các đối tượng đầy đủ khi chỉ cần một số giá trị nhất định?
- **#465** (`Senior`) — Lợi ích của việc dùng iterator() trên một QuerySet lớn là gì?
- **#466** (`Senior`) — Làm thế nào để profiling hiệu năng của một ứng dụng Django trong môi trường production?
- **#467** (`Senior`) — Cách tiếp cận tốt nhất để tối ưu các thao tác bulk trong Django là gì?
- **#468** (`Senior`) — Làm thế nào để dùng EXPLAIN để phân tích một query Django?
- **#469** (`Senior`) — Tác động của các query count() đến hiệu năng là gì?
- **#470** (`Senior`) — Tùy chọn CONN_MAX_AGE nào cải thiện hiệu năng kết nối trong Django?
- **#471** (`Senior`) — Sự khác biệt giữa index B-tree và index GIN trong PostgreSQL với Django là gì?
- **#472** (`Senior`) — Làm thế nào để tối ưu các query có aggregation trên các bảng lớn?
- **#473** (`Senior`) — Làm thế nào để xác định các query chậm trong log PostgreSQL cho Django?
- **#474** (`Senior`) — Tác động đến hiệu năng của việc sử dụng distinct() sai cách là gì?
- **#475** (`Senior`) — Làm thế nào để tối ưu hiệu năng phân trang trên các bảng lớn?
- **#476** (`Senior`) — Nên dùng cách tiếp cận nào để giám sát hiệu năng Django theo thời gian thực?

---

## Câu hỏi & Câu trả lời nhanh

### #453. Vấn đề hiệu năng phổ biến nhất liên quan đến các query ORM của Django là gì?
**Mức độ:** `Senior`

Vấn đề N+1 là vấn đề hiệu năng phổ biến nhất với Django ORM. Nó xảy ra khi một query ban đầu lấy N đối tượng, sau đó N query bổ sung được thực thi để lấy các đối tượng liên quan. Ví dụ, lặp qua các bài viết và truy cập tác giả của chúng tạo ra một query cho mỗi bài viết thay vì một query join duy nhất.

### #454. Nên dùng phương thức nào để giải quyết vấn đề N+1 với quan hệ ForeignKey?
**Mức độ:** `Senior`

select_related() là phương thức phù hợp để giải quyết vấn đề N+1 với quan hệ ForeignKey và OneToOneField. Nó thực hiện một join SQL và lấy các đối tượng liên quan trong một query duy nhất. prefetch_related() được dùng cho quan hệ ManyToMany hoặc quan hệ ngược (ForeignKey reverse).

### #455. Khi nào nên dùng prefetch_related() thay vì select_related()?
**Mức độ:** `Senior`

prefetch_related() được thiết kế cho quan hệ ManyToMany và quan hệ ngược (ForeignKey reverse). Khác với select_related() thực hiện join SQL, prefetch_related() thực thi một query riêng và thực hiện join trong Python. Điều này tránh việc trùng lặp dữ liệu sẽ xảy ra với join SQL trên các quan hệ many-to-many.

### #456. Làm thế nào để dùng Prefetch() để tùy chỉnh các query prefetch_related()?
**Mức độ:** `Senior`

Đối tượng Prefetch() cho phép tùy chỉnh các query prefetch_related() bằng cách chỉ định một queryset đã được lọc hoặc sắp xếp, và tùy chọn một thuộc tính đích khác. Điều này cung cấp khả năng kiểm soát chi tiết dữ liệu được prefetch, cho phép lọc các đối tượng liên quan hoặc lưu chúng vào một thuộc tính tùy chỉnh.

### #457. Lợi ích chính của việc thêm index cơ sở dữ liệu trên một trường là gì?
**Mức độ:** `Senior`

Index cơ sở dữ liệu tăng tốc đáng kể các thao tác tìm kiếm (WHERE), sắp xếp (ORDER BY) và join bằng cách tạo ra một cấu trúc dữ liệu được tối ưu. Không có index, cơ sở dữ liệu phải thực hiện quét toàn bộ bảng. Tuy nhiên, index làm chậm các thao tác ghi vì chúng cần được cập nhật mỗi khi có sửa đổi.

### #458. Làm thế nào để định nghĩa một index trên một trường model của Django?
**Mức độ:** `Senior`

Để định nghĩa một index trên trường Django, bạn có thể dùng db_index=True trực tiếp trên trường, hoặc định nghĩa các index phức tạp hơn trong lớp Meta với indexes. Phương pháp thứ hai cho phép tạo index tổng hợp (nhiều cột), index một phần, hoặc chỉ định loại index.

### #459. Index tổng hợp là gì và khi nào nên dùng nó?
**Mức độ:** `Senior`

Index tổng hợp (hoặc index nhiều cột) là một index được tạo trên nhiều cột. Nó hiệu quả cho các query lọc hoặc sắp xếp trên nhiều trường cùng lúc. Thứ tự cột quan trọng: index được dùng nếu query lọc trên các cột theo cùng thứ tự (hoặc một tiền tố) như định nghĩa của index.

### #460. Công cụ Django nào cho phép hiển thị các query SQL được ORM tạo ra?
**Mức độ:** `Senior`

Django Debug Toolbar là công cụ toàn diện nhất để hiển thị các query SQL được tạo ra. Nó cho biết số lượng query, thời gian thực thi của chúng và giúp xác định các truy vấn trùng lặp. Ngoài ra, connection.queries ở chế độ DEBUG hoặc queryset.query cũng cho phép xem SQL được tạo.

### #461. Sự khác biệt giữa only() và defer() trong Django ORM là gì?
**Mức độ:** `Senior`

only() chỉ định những trường duy nhất được tải ngay (whitelist), trong khi defer() chỉ định những trường không tải (blacklist). Các trường không được tải sẽ được lấy từ cơ sở dữ liệu nếu được truy cập, tạo ra một query bổ sung. Các phương thức này hữu ích cho các model có TextField hoặc BinaryField lớn.

### #462. Connection pooling là gì và tại sao nó quan trọng đối với Django?
**Mức độ:** `Senior`

Connection pooling duy trì một tập hợp các kết nối cơ sở dữ liệu có thể tái sử dụng, tránh chi phí thiết lập kết nối mới cho mỗi request. Theo mặc định, Django mở một kết nối cho mỗi request HTTP và đóng nó khi kết thúc. Trong môi trường production với lưu lượng cao, một pooler như PgBouncer cải thiện hiệu năng đáng kể.

### #463. Công cụ bên thứ ba nào thường được dùng cho connection pooling với PostgreSQL và Django?
**Mức độ:** `Senior`

PgBouncer là pooler kết nối phổ biến nhất cho PostgreSQL. Nó nằm giữa Django và PostgreSQL, quản lý một pool các kết nối bền vững. Nó hỗ trợ ba chế độ: session pooling, transaction pooling và statement pooling. Transaction pooling thường được khuyến nghị cho Django.

### #464. Làm thế nào để tránh tải các đối tượng đầy đủ khi chỉ cần một số giá trị nhất định?
**Mức độ:** `Senior`

values() và values_list() trả về dictionary hoặc tuple thay vì instance của model, nhẹ hơn về bộ nhớ và nhanh hơn. values_list(flat=True) với một trường duy nhất trả về một danh sách giá trị đơn giản. Các phương thức này tránh việc khởi tạo các đối tượng Python đầy đủ.

### #465. Lợi ích của việc dùng iterator() trên một QuerySet lớn là gì?
**Mức độ:** `Senior`

iterator() không lưu kết quả vào cache trong bộ nhớ, điều này rất quan trọng đối với các QuerySet lớn. Theo mặc định, Django tải tất cả kết quả vào bộ nhớ khi lặp. Với iterator(), các đối tượng được lấy theo lô từ cơ sở dữ liệu, giảm đáng kể mức sử dụng bộ nhớ cho các tập hợp lớn.

### #466. Làm thế nào để profiling hiệu năng của một ứng dụng Django trong môi trường production?
**Mức độ:** `Senior`

Để profiling trong production, các công cụ APM (Application Performance Monitoring) như New Relic, Datadog hoặc Sentry Performance được khuyến nghị. Chúng theo dõi các request HTTP, các query cơ sở dữ liệu và xác định các điểm nghẽn mà không ảnh hưởng đáng kể đến hiệu năng. Django Silk là một giải pháp nhẹ thay thế cho việc profiling request.

### #467. Cách tiếp cận tốt nhất để tối ưu các thao tác bulk trong Django là gì?
**Mức độ:** `Senior`

bulk_create() và bulk_update() cho phép tạo hoặc cập nhật nhiều đối tượng trong một query SQL duy nhất, thay vì một query cho mỗi đối tượng. bulk_create() chấp nhận tham số batch_size để kiểm soát số đối tượng trên mỗi query. Các phương thức này không kích hoạt signal save() và có thể bỏ qua một số validation.

### #468. Làm thế nào để dùng EXPLAIN để phân tích một query Django?
**Mức độ:** `Senior`

Phương thức explain() trên một QuerySet trả về kế hoạch thực thi của query SQL. Nó chấp nhận các tùy chọn như ANALYZE để lấy thống kê thực thi thực tế. Kế hoạch cho biết liệu index có được sử dụng hay không, loại scan (sequential vs index) và chi phí ước tính của mỗi thao tác.

### #469. Tác động của các query count() đến hiệu năng là gì?
**Mức độ:** `Senior`

count() thực thi một query SELECT COUNT(*) có thể chậm trên các bảng lớn nếu không có index phù hợp. Đối với các bảng lớn, các lựa chọn thay thế như exists() (nhanh hơn vì dừng ở kết quả đầu tiên) hoặc các bộ đếm phi chuẩn hóa có thể tốt hơn. PostgreSQL cũng cung cấp ước tính count thông qua pg_class.

### #470. Tùy chọn CONN_MAX_AGE nào cải thiện hiệu năng kết nối trong Django?
**Mức độ:** `Senior`

CONN_MAX_AGE định nghĩa thời gian sống của một kết nối cơ sở dữ liệu. Mặc định là 0, mỗi request mở và đóng một kết nối. Một giá trị như 600 (10 phút) hoặc None (bền vững) tái sử dụng các kết nối, giảm chi phí thiết lập. Lưu ý: với nhiều worker, điều này có thể làm cạn kiệt các kết nối khả dụng.

### #471. Sự khác biệt giữa index B-tree và index GIN trong PostgreSQL với Django là gì?
**Mức độ:** `Senior`

B-tree là index mặc định, tối ưu cho các so sánh bằng và so sánh khoảng trên các giá trị vô hướng. GIN (Generalized Inverted Index) được thiết kế cho các kiểu phức hợp như array, JSONB hoặc full-text search. GIN cho phép tìm kiếm hiệu quả các phần tử trong các cấu trúc phức tạp.

### #472. Làm thế nào để tối ưu các query có aggregation trên các bảng lớn?
**Mức độ:** `Senior`

Đối với aggregation trên các bảng lớn, có nhiều chiến lược: dùng materialized view cho các phép tính thường xuyên, phi chuẩn hóa các bộ đếm vào các trường chuyên dụng, dùng index một phần cho các tập con thường được lọc, hoặc tính aggregation theo cách tăng dần thông qua signal hoặc task Celery.

### #473. Làm thế nào để xác định các query chậm trong log PostgreSQL cho Django?
**Mức độ:** `Senior`

Cấu hình log_min_duration_statement trong PostgreSQL cho phép tự động ghi log các query vượt quá ngưỡng (ví dụ 100ms). pg_stat_statements là một extension thu thập thống kê về tất cả các query được thực thi. Kết hợp các công cụ này giúp xác định các query có vấn đề trong production.

### #474. Tác động đến hiệu năng của việc sử dụng distinct() sai cách là gì?
**Mức độ:** `Senior`

distinct() thêm một thao tác loại bỏ trùng lặp có thể tốn kém, đòi hỏi sắp xếp hoặc băm tất cả kết quả. Trên các bảng lớn, điều này có thể tiêu tốn nhiều bộ nhớ và CPU. Tốt hơn là giải quyết vấn đề trùng lặp tại nguồn (thông qua các quan hệ hoặc logic nghiệp vụ) thay vì lọc sau đó.

### #475. Làm thế nào để tối ưu hiệu năng phân trang trên các bảng lớn?
**Mức độ:** `Senior`

Phân trang cổ điển với OFFSET trở nên chậm trên các bảng lớn vì cơ sở dữ liệu phải quét tất cả các hàng cho đến offset. Phân trang dựa trên con trỏ (keyset pagination) dùng điều kiện WHERE trên một cột được index (như id > last_id) thay vì OFFSET, mang lại hiệu năng ổn định bất kể trang nào.

### #476. Nên dùng cách tiếp cận nào để giám sát hiệu năng Django theo thời gian thực?
**Mức độ:** `Senior`

Để giám sát thời gian thực, nên kết hợp nhiều cách tiếp cận: các chỉ số ứng dụng (thời gian phản hồi, throughput) qua Prometheus/Grafana, distributed tracing (Jaeger, OpenTelemetry) để theo dõi request qua các service, và cảnh báo dựa trên ngưỡng. Logging có cấu trúc giúp việc phân tích vấn đề dễ dàng hơn.
