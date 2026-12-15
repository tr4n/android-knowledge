# 24. Hiệu năng & Tối ưu hóa

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#479** (`Senior`) — Mục đích chính của Symfony Profiler trong chu kỳ phát triển là gì?
- **#480** (`Senior`) — Blackfire khác Symfony Profiler như thế nào trong phân tích hiệu năng?
- **#481** (`Senior`) — Sự khác biệt giữa lazy loading và eager loading trong Doctrine ORM là gì?
- **#482** (`Senior`) — Làm thế nào để xác định và giải quyết vấn đề N+1 queries với Doctrine?
- **#483** (`Senior`) — Nên dùng chiến lược cache nào cho dữ liệu hiếm khi thay đổi nhưng được đọc thường xuyên?
- **#484** (`Senior`) — Doctrine Second Level Cache cải thiện hiệu suất như thế nào?
- **#485** (`Senior`) — Cách tiếp cận tốt nhất để tối ưu hóa một truy vấn DQL trả về số lượng lớn kết quả là gì?
- **#486** (`Senior`) — Làm thế nào để cấu hình HTTP Cache của Symfony nhằm tối đa hóa hiệu suất?
- **#487** (`Senior`) — Tác động của chế độ debug của Symfony đối với hiệu suất trong môi trường production là gì?
- **#488** (`Senior`) — Làm thế nào để tối ưu hóa việc tải service trong container của Symfony?
- **#489** (`Senior`) — Lệnh nào làm nóng trước cache của Symfony trước khi triển khai?
- **#490** (`Senior`) — Làm thế nào để phân tích hiệu suất của một lệnh console Symfony bằng Blackfire?
- **#491** (`Senior`) — Sự khác biệt giữa Doctrine Query Cache và Result Cache là gì?
- **#492** (`Senior`) — Làm thế nào để tối ưu hóa hiệu suất serialization với Symfony Serializer?
- **#493** (`Senior`) — Lợi ích của việc sử dụng Varnish làm reverse proxy phía trước một ứng dụng Symfony là gì?
- **#494** (`Senior`) — Làm thế nào để xác định các truy vấn SQL chậm trong một ứng dụng Symfony?
- **#495** (`Senior`) — Nên áp dụng chiến lược nào để tối ưu hóa việc render các template Twig?
- **#496** (`Senior`) — Preloading của OPcache cải thiện hiệu năng PHP trong môi trường production như thế nào?
- **#497** (`Senior`) — Sử dụng cách tiếp cận nào để xử lý khối lượng dữ liệu lớn mà không làm cạn kiệt bộ nhớ PHP?
- **#498** (`Senior`) — Làm thế nào để tối ưu hiệu năng của Messenger cho các workers có khối lượng lớn?
- **#499** (`Senior`) — Đâu là phương pháp tốt nhất để đánh index cho các cột trong Doctrine nhằm tối ưu truy vấn?
- **#500** (`Senior`) — Làm thế nào để đo lường và so sánh hiệu năng giữa các phiên bản code khác nhau bằng Blackfire?

---

## Câu hỏi & Câu trả lời nhanh

### #479. Mục đích chính của Symfony Profiler trong chu kỳ phát triển là gì?
**Mức độ:** `Senior`

Symfony Profiler là một công cụ gỡ lỗi thu thập thông tin chi tiết về mỗi HTTP request: thời gian thực thi, truy vấn SQL, mức sử dụng bộ nhớ, cache, events và nhiều hơn nữa. Nó giúp xác định các điểm nghẽn và phân tích hành vi của ứng dụng mà không cần sửa code. Khác với log truyền thống, nó cung cấp giao diện đồ họa tương tác có thể truy cập qua Web Debug Toolbar.

### #480. Blackfire khác Symfony Profiler như thế nào trong phân tích hiệu năng?
**Mức độ:** `Senior`

Blackfire là một profiler ứng dụng PHP thực hiện phân tích code chuyên sâu ở cấp độ từng hàm, với call graphs, so sánh profile và phát hiện regression. Khác với Symfony Profiler vốn cung cấp cái nhìn tổng quan theo từng request, Blackfire theo dõi toàn bộ quá trình thực thi code với các chỉ số CPU, bộ nhớ và I/O tại mỗi lần gọi hàm. Nó cũng cho phép so sánh hiệu năng giữa các phiên bản code khác nhau.

### #481. Sự khác biệt giữa lazy loading và eager loading trong Doctrine ORM là gì?
**Mức độ:** `Senior`

Lazy loading chỉ tải các quan hệ khi chúng thực sự được truy cập trong code, giúp giảm tải ban đầu nhưng có thể gây ra vấn đề N+1 với nhiều truy vấn bổ sung. Eager loading tải các quan hệ ngay lập tức cùng với truy vấn chính thông qua JOIN, tránh các truy vấn phụ nhưng có thể làm tăng lượng dữ liệu được truyền. Lựa chọn phụ thuộc vào cách dữ liệu sẽ được sử dụng.

### #482. Làm thế nào để xác định và giải quyết vấn đề N+1 queries với Doctrine?
**Mức độ:** `Senior`

Vấn đề N+1 xảy ra khi Doctrine thực thi một truy vấn ban đầu rồi thêm N truy vấn cho mỗi quan hệ được truy cập. Symfony Profiler hoặc Blackfire giúp xác định nó bằng cách đếm số truy vấn SQL. Giải pháp là sử dụng join tường minh với QueryBuilder hoặc DQL qua leftJoin kèm addSelect, hoặc cấu hình fetch mode EAGER cho các quan hệ thường được dùng cùng nhau.

### #483. Nên dùng chiến lược cache nào cho dữ liệu hiếm khi thay đổi nhưng được đọc thường xuyên?
**Mức độ:** `Senior`

Đối với dữ liệu được đọc thường xuyên nhưng hiếm khi thay đổi, application cache với TTL dài là tối ưu. Trong Symfony, thành phần Cache với adapter Redis hoặc APCu cho phép lưu trữ dữ liệu này với cơ chế vô hiệu hóa dựa trên tag. Cách tiếp cận này giảm đáng kể tải lên cơ sở dữ liệu đồng thời đảm bảo các cập nhật có thể được lan truyền qua việc vô hiệu hóa các tag cụ thể.

### #484. Doctrine Second Level Cache cải thiện hiệu suất như thế nào?
**Mức độ:** `Senior`

Second Level Cache của Doctrine cache các entity ở cấp EntityManager Factory, cho phép chia sẻ dữ liệu giữa nhiều request và người dùng. Khác với first level cache bị giới hạn trong một request HTTP, SLC lưu trữ bền các entity đã được hydrate và các quan hệ của chúng trong Redis hoặc APCu. Nó đặc biệt hiệu quả cho các entity tham chiếu được đọc thường xuyên nhưng hiếm khi thay đổi.

### #485. Cách tiếp cận tốt nhất để tối ưu hóa một truy vấn DQL trả về số lượng lớn kết quả là gì?
**Mức độ:** `Senior`

Đối với các truy vấn trả về nhiều kết quả, việc sử dụng phân trang với QueryBuilder và Paginator của Doctrine tránh tải tất cả entity vào bộ nhớ. Để có hiệu suất tối ưu, hãy kết hợp với các projection một phần (select partial) hoặc DTO chỉ tải các trường cần thiết. ARRAY hydration thay vì OBJECT cũng giảm mức tiêu thụ bộ nhớ khi không cần thao tác trên entity đầy đủ.

### #486. Làm thế nào để cấu hình HTTP Cache của Symfony nhằm tối đa hóa hiệu suất?
**Mức độ:** `Senior`

HTTP Cache của Symfony sử dụng các header Cache-Control, ETag và Last-Modified để cho phép proxy và trình duyệt cache các phản hồi. Đối với các trang công khai, việc thiết lập s-maxage cho phép một reverse proxy như Varnish phục vụ nội dung mà không cần truy cập ứng dụng. ESI (Edge Side Includes) cho phép cache các phân đoạn trang với các TTL khác nhau, từ đó tối ưu hóa các trang động một phần.

### #487. Tác động của chế độ debug của Symfony đối với hiệu suất trong môi trường production là gì?
**Mức độ:** `Senior`

Chế độ debug được bật trong production làm suy giảm đáng kể hiệu suất vì nó biên dịch container ở mỗi request, thu thập dữ liệu cho Profiler và thực hiện các kiểm tra bổ sung. Trong production, APP_DEBUG phải là false và APP_ENV được đặt thành prod để tận dụng container đã biên dịch, cache cấu hình và việc không có Profiler. Những tối ưu hóa này có thể cải thiện thời gian phản hồi lên 10 lần hoặc hơn.

### #488. Làm thế nào để tối ưu hóa việc tải service trong container của Symfony?
**Mức độ:** `Senior`

Symfony mặc định sử dụng các service lazy để trì hoãn việc khởi tạo cho đến lần sử dụng thực sự đầu tiên. Các service được khai báo với lazy: true tạo ra các proxy chỉ tạo instance khi một phương thức được gọi. Kết hợp với container được biên dịch trong production và autowiring tối ưu hóa, điều này giảm đáng kể thời gian bootstrap của ứng dụng.

### #489. Lệnh nào làm nóng trước cache của Symfony trước khi triển khai?
**Mức độ:** `Senior`

Lệnh cache:warmup biên dịch tất cả các cache mà ứng dụng cần: container, routing, template Twig và validator. Chạy nó trong quá trình triển khai với tùy chọn --env=prod đảm bảo request đầu tiên không phải gánh chi phí biên dịch. Bước này rất quan trọng đối với các triển khai zero-downtime vì nó loại bỏ thời gian warm-up trên các instance mới.

### #490. Làm thế nào để phân tích hiệu suất của một lệnh console Symfony bằng Blackfire?
**Mức độ:** `Senior`

Blackfire có thể phân tích các lệnh console bằng cách sử dụng client blackfire với cú pháp blackfire run php bin/console my:command. Điều này tạo ra một hồ sơ đầy đủ giống hệt như các request HTTP, với call graph cùng các chỉ số CPU và bộ nhớ. Cách tiếp cận này rất cần thiết để tối ưu hóa các lệnh batch, các worker Messenger hoặc các tác vụ theo lịch có thể tác động đáng kể đến tài nguyên máy chủ.

### #491. Sự khác biệt giữa Doctrine Query Cache và Result Cache là gì?
**Mức độ:** `Senior`

Query Cache lưu vào cache quá trình chuyển đổi DQL sang SQL, tránh việc phân tích và biên dịch truy vấn trong mỗi lần thực thi. Result Cache lưu trữ chính kết quả truy vấn, do đó tránh việc thực thi SQL. Query Cache gần như trong suốt và luôn có lợi, trong khi Result Cache yêu cầu một chiến lược vô hiệu hóa và phù hợp với dữ liệu ít biến động. Cả hai có thể được kết hợp để đạt lợi ích tối đa.

### #492. Làm thế nào để tối ưu hóa hiệu suất serialization với Symfony Serializer?
**Mức độ:** `Senior`

Symfony Serializer sử dụng metadata để xác định cách serialize các đối tượng. Bật cache metadata với một adapter như APCu giúp tránh việc phân tích annotation trong mỗi request. Đối với khối lượng lớn, việc sử dụng các normalizer tùy chỉnh có mục tiêu thay vì các normalizer chung sẽ cải thiện hiệu suất. Cache metadata biên dịch các thuộc tính và nhóm serialization chỉ một lần.

### #493. Lợi ích của việc sử dụng Varnish làm reverse proxy phía trước một ứng dụng Symfony là gì?
**Mức độ:** `Senior`

Varnish là một bộ tăng tốc HTTP lưu cache toàn bộ phản hồi trong bộ nhớ RAM, cho phép phục vụ nội dung mà không cần chạm đến ứng dụng PHP. Kết hợp với các header Cache-Control của Symfony và ESI, Varnish có thể giảm tải máy chủ tới 90% hoặc hơn cho nội dung có thể cache. Khả năng xử lý hàng nghìn yêu cầu mỗi giây khiến nó lý tưởng cho các trang web có lưu lượng truy cập cao.

### #494. Làm thế nào để xác định các truy vấn SQL chậm trong một ứng dụng Symfony?
**Mức độ:** `Senior`

Symfony Profiler hiển thị tất cả các truy vấn SQL cùng với thời gian thực thi của chúng trong panel Doctrine. Để phân tích sâu hơn, việc bật slow query log của MySQL hoặc PostgreSQL cho phép ghi lại các truy vấn vượt quá một ngưỡng. Blackfire cũng xác định các truy vấn SQL trong call graph cùng với thời gian tích lũy của chúng. Trong môi trường production, các công cụ APM như New Relic hoặc Datadog cung cấp giám sát liên tục.

### #495. Nên áp dụng chiến lược nào để tối ưu hóa việc render các template Twig?
**Mức độ:** `Senior`

Twig biên dịch các template thành PHP gốc để có hiệu năng tối ưu. Trong môi trường production, việc bật Twig cache giúp tránh phải biên dịch lại ở mỗi yêu cầu. Đối với các fragment tốn kém, sử dụng tag cache của Twig kết hợp với component Cache của Symfony cho phép cache các phần của template. Hạn chế gọi service trong template và ưu tiên truyền dữ liệu đã được chuẩn bị từ controller cũng cải thiện hiệu năng.

### #496. Preloading của OPcache cải thiện hiệu năng PHP trong môi trường production như thế nào?
**Mức độ:** `Senior`

Preloading của OPcache nạp các tệp PHP vào bộ nhớ chia sẻ khi máy chủ khởi động, loại bỏ thời gian parsing và biên dịch cho các tệp này. Symfony cung cấp một script preloading được tối ưu hóa, nạp các class của framework và các service đã được biên dịch. Kỹ thuật này giảm đáng kể thời gian bootstrap của mỗi yêu cầu bằng cách tránh nạp lặp lại cùng một class.

### #497. Sử dụng cách tiếp cận nào để xử lý khối lượng dữ liệu lớn mà không làm cạn kiệt bộ nhớ PHP?
**Mức độ:** `Senior`

Để xử lý khối lượng lớn, hãy dùng phương thức iterate của Doctrine, vốn trả về một iterator thay vì tải toàn bộ entity vào bộ nhớ. Gọi clear trên EntityManager theo định kỳ sẽ giải phóng bộ nhớ của các entity đã được xử lý. Đối với các tác vụ export khổng lồ, dùng câu lệnh SQL native với cursors hoặc HTTP response streaming sẽ tránh việc dựng toàn bộ phản hồi trong bộ nhớ.

### #498. Làm thế nào để tối ưu hiệu năng của Messenger cho các workers có khối lượng lớn?
**Mức độ:** `Senior`

Đối với các workers Messenger khối lượng lớn, giới hạn số lượng message được xử lý trước khi khởi động lại bằng --limit sẽ ngăn rò rỉ bộ nhớ. Cấu hình nhiều workers song song bằng supervisord làm tăng throughput. Dùng các transports hiệu năng cao như Redis hoặc RabbitMQ thay vì Doctrine cải thiện độ trễ. Việc batching message và cấu hình retry strategies phù hợp cũng tối ưu throughput tổng thể.

### #499. Đâu là phương pháp tốt nhất để đánh index cho các cột trong Doctrine nhằm tối ưu truy vấn?
**Mức độ:** `Senior`

Doctrine cho phép định nghĩa index thông qua các attribute Index và UniqueConstraint trên entity. Đánh index cho các cột được dùng trong mệnh đề WHERE, ORDER BY và JOIN giúp cải thiện đáng kể hiệu năng truy vấn. Composite indexes hữu ích cho các truy vấn thường xuyên sử dụng nhiều cột. Tuy nhiên, quá nhiều index sẽ làm chậm thao tác ghi, vì vậy cần phân tích các mẫu truy vấn để tìm ra sự cân bằng phù hợp.

### #500. Làm thế nào để đo lường và so sánh hiệu năng giữa các phiên bản code khác nhau bằng Blackfire?
**Mức độ:** `Senior`

Blackfire cho phép tạo builds nhóm nhiều profiles cho cùng một phiên bản code. Tính năng so sánh hiển thị sự khác biệt về hiệu năng giữa hai profiles, xác định các regression và cải tiến theo từng hàm. Các assertions của Blackfire trong file .blackfire.yaml định nghĩa ngưỡng hiệu năng có thể được kiểm tra trong CI/CD để chặn các deployment làm giảm hiệu năng.
