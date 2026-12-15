# 21. Logging & ELK Stack

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#443** (`Mid-level`) — Elasticsearch trong ELK Stack là gì?
- **#444** (`Mid-level`) — Vai trò chính của Logstash trong ELK Stack là gì?
- **#445** (`Mid-level`) — Chức năng chính của Kibana là gì?
- **#446** (`Mid-level`) — Beats trong hệ sinh thái ELK là gì?
- **#447** (`Mid-level`) — Sự khác biệt chính giữa Filebeat và Logstash là gì?
- **#448** (`Mid-level`) — Index trong Elasticsearch là gì?
- **#449** (`Mid-level`) — Lợi thế chính của việc sử dụng Logstash để xử lý log trước khi lập chỉ mục là gì?
- **#450** (`Mid-level`) — Pipeline Logstash với input-filter-output hoạt động như thế nào?
- **#451** (`Mid-level`) — Pattern Grok trong Logstash là gì?
- **#452** (`Mid-level`) — Khi nào nên sử dụng Filebeat thay vì gửi log trực tiếp đến Logstash?
- **#453** (`Mid-level`) — Index pattern trong Kibana là gì?
- **#454** (`Mid-level`) — Làm thế nào để tạo một dashboard Kibana hiệu quả để giám sát lỗi ứng dụng?
- **#455** (`Mid-level`) — Beat nào nên được sử dụng để thu thập các chỉ số hệ thống như CPU và bộ nhớ?
- **#456** (`Mid-level`) — Phương pháp tốt nhất để đặt tên cho các index log Elasticsearch là gì?
- **#457** (`Mid-level`) — Elasticsearch phân phối dữ liệu qua các shard như thế nào?
- **#458** (`Mid-level`) — Làm thế nào để chẩn đoán vấn đề nhập log trong Elasticsearch?
- **#459** (`Mid-level`) — Chiến lược nào nên được áp dụng để quản lý việc lưu giữ log trong Elasticsearch?
- **#460** (`Mid-level`) — Làm thế nào để tối ưu hóa hiệu suất tìm kiếm trong Elasticsearch cho khối lượng log lớn?
- **#461** (`Mid-level`) — Làm thế nào để xử lý mapping conflict trong Elasticsearch khi nhập log không đồng nhất?
- **#462** (`Mid-level`) — Sự khác biệt giữa query và filter context trong Elasticsearch là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #443. Elasticsearch trong ELK Stack là gì?
**Mức độ:** `Mid-level`

Elasticsearch là một công cụ tìm kiếm và phân tích phân tán dựa trên Apache Lucene. Nó lưu trữ log dưới dạng các tài liệu JSON được lập chỉ mục, cho phép tìm kiếm nhanh chóng và phức tạp theo thời gian thực. Elasticsearch sử dụng inverted index để tối ưu hóa các truy vấn full-text, lý tưởng để phân tích hàng triệu dòng log. Nó là trung tâm của ELK Stack và đóng vai trò là cơ sở dữ liệu chính cho tất cả dữ liệu được thu thập.

### #444. Vai trò chính của Logstash trong ELK Stack là gì?
**Mức độ:** `Mid-level`

Logstash là một pipeline xử lý dữ liệu nhập, chuyển đổi và làm phong phú log trước khi lập chỉ mục chúng trong Elasticsearch. Nó sử dụng kiến trúc input-filter-output để phân tích log thô, trích xuất các trường có cấu trúc với các pattern Grok và thêm metadata. Logstash cho phép chuẩn hóa các định dạng log không đồng nhất từ nhiều nguồn, tạo điều kiện thuận lợi cho việc phân tích sau này trong Kibana.

### #445. Chức năng chính của Kibana là gì?
**Mức độ:** `Mid-level`

Kibana là giao diện trực quan hóa và khám phá dữ liệu cho dữ liệu được lưu trữ trong Elasticsearch. Nó cho phép tạo các dashboard tương tác, biểu đồ tùy chỉnh và tìm kiếm tùy biến trên log. Kibana cũng cung cấp các tính năng nâng cao như Machine Learning để phát hiện bất thường và Timelion để phân tích chuỗi thời gian, làm cho việc phân tích log trở nên dễ tiếp cận mà không cần các truy vấn phức tạp.

### #446. Beats trong hệ sinh thái ELK là gì?
**Mức độ:** `Mid-level`

Beats là các agent thu thập dữ liệu nhẹ được triển khai trên các máy chủ để chuyển tiếp log và metrics đến Logstash hoặc Elasticsearch. Mỗi Beat được chuyên môn hóa: Filebeat cho log file, Metricbeat cho metrics hệ thống, Packetbeat cho lưu lượng mạng và Auditbeat cho bảo mật. Mức sử dụng bộ nhớ và CPU thấp khiến chúng lý tưởng cho việc triển khai quy mô lớn mà không ảnh hưởng đến hiệu suất ứng dụng.

### #447. Sự khác biệt chính giữa Filebeat và Logstash là gì?
**Mức độ:** `Mid-level`

Filebeat là một agent nhẹ được tối ưu hóa để thu thập và chuyển tiếp log file với mức sử dụng tối thiểu, trong khi Logstash là một pipeline xử lý nặng có khả năng thực hiện các chuyển đổi phức tạp như parsing Grok, làm phong phú GeoIP và tổng hợp. Filebeat thường tiêu thụ dưới 50 MB RAM so với vài trăm MB của Logstash. Kiến trúc được khuyến nghị kết hợp cả hai: Filebeat thu thập trên các máy chủ, Logstash xử lý tập trung.

### #448. Index trong Elasticsearch là gì?
**Mức độ:** `Mid-level`

Một index Elasticsearch là một bộ sưu tập logic các tài liệu JSON chia sẻ các đặc tính tương tự, có thể so sánh với một cơ sở dữ liệu trong các hệ thống quan hệ. Mỗi index có một mapping định nghĩa cấu trúc của các trường và loại của chúng. Các index có thể được phân vùng thành các shard để phân phối và sao chép cho tính sẵn sàng cao. Một thực hành tốt là tạo các index dựa trên thời gian như logs-2025-01-15 để tạo điều kiện thuận lợi cho quản lý vòng đời dữ liệu.

### #449. Lợi thế chính của việc sử dụng Logstash để xử lý log trước khi lập chỉ mục là gì?
**Mức độ:** `Mid-level`

Logstash cho phép chuẩn hóa và cấu trúc hóa các log không đồng nhất trước khi lập chỉ mục chúng trong Elasticsearch. Thông qua các bộ lọc Grok, nó trích xuất các trường có cấu trúc từ các log không có cấu trúc, tạo điều kiện thuận lợi cho việc tìm kiếm và tổng hợp sau này. Logstash cũng có thể làm phong phú dữ liệu với GeoIP, xóa các trường nhạy cảm và chuyển đổi các loại dữ liệu. Sự chuyển đổi tập trung này tránh việc lưu trữ các log thô khó truy vấn và tối ưu hóa việc sử dụng lưu trữ Elasticsearch.

### #450. Pipeline Logstash với input-filter-output hoạt động như thế nào?
**Mức độ:** `Mid-level`

Một pipeline Logstash tuân theo ba giai đoạn tuần tự: input lấy dữ liệu từ các nguồn khác nhau như Filebeat hoặc Kafka, filter chuyển đổi và làm phong phú log với các plugin như Grok hoặc GeoIP, và output gửi dữ liệu đã xử lý đến Elasticsearch hoặc các điểm đến khác. Kiến trúc mô-đun này cho phép kết nối nhiều bộ lọc cho các chuyển đổi phức tạp. Mỗi giai đoạn có thể được cấu hình độc lập, tạo điều kiện thuận lợi cho việc gỡ lỗi và tái sử dụng cấu hình từng phần cho các loại log khác nhau.

### #451. Pattern Grok trong Logstash là gì?
**Mức độ:** `Mid-level`

Một pattern Grok là một biểu thức chính quy có tên được sử dụng để trích xuất các trường có cấu trúc từ các log không có cấu trúc. Ví dụ, pattern COMMONAPACHELOG phân tích log Apache để trích xuất IP máy khách, timestamp, phương thức HTTP và mã trạng thái. Grok kết hợp các pattern được xác định trước có thể tái sử dụng để đơn giản hóa việc phân tích phức tạp. Logstash bao gồm hàng trăm pattern tiêu chuẩn, nhưng có thể tạo các pattern tùy chỉnh cho các định dạng độc quyền.

### #452. Khi nào nên sử dụng Filebeat thay vì gửi log trực tiếp đến Logstash?
**Mức độ:** `Mid-level`

Filebeat được ưu tiên cho việc thu thập phi tập trung trên nhiều máy chủ vì dấu chân của nó tối thiểu và nó đảm bảo việc gửi với cơ chế registry. Filebeat có thể đệm log nếu Logstash không khả dụng và tiếp tục truyền tải mà không mất mát. Nó cũng hỗ trợ backpressure để tránh quá tải Logstash. Kiến trúc Filebeat đến Logstash tách biệt việc thu thập khỏi xử lý, cho phép mở rộng độc lập và tập trung hóa logic parsing phức tạp.

### #453. Index pattern trong Kibana là gì?
**Mức độ:** `Mid-level`

Một index pattern là một mẫu định nghĩa các index Elasticsearch nào mà Kibana nên truy vấn cho các trực quan hóa và tìm kiếm. Nó hỗ trợ các ký tự đại diện như logs-* để khớp với nhiều index dựa trên thời gian. Index pattern cũng chỉ định trường timestamp được sử dụng cho các bộ lọc thời gian. Một thực hành tốt là tạo các pattern riêng biệt theo môi trường hoặc loại ứng dụng, tạo điều kiện thuận lợi cho việc cô lập dữ liệu và tối ưu hóa hiệu suất truy vấn Kibana.

### #454. Làm thế nào để tạo một dashboard Kibana hiệu quả để giám sát lỗi ứng dụng?
**Mức độ:** `Mid-level`

Một dashboard hiệu quả kết hợp nhiều trực quan hóa bổ sung: timeline lỗi để xác định đột biến, bảng các lỗi hàng đầu theo loại hoặc thông báo, một chỉ số hiển thị tỷ lệ lỗi tổng thể và bảng chi tiết các lỗi gần đây. Thêm các bộ lọc theo môi trường và dịch vụ giúp tạo điều kiện thuận lợi cho việc khắc phục sự cố. Khuyến nghị lưu các tìm kiếm thường xuyên và sử dụng các khoảng làm mới tự động để giám sát thời gian thực các lỗi nghiêm trọng.

### #455. Beat nào nên được sử dụng để thu thập các chỉ số hệ thống như CPU và bộ nhớ?
**Mức độ:** `Mid-level`

Metricbeat là Beat chuyên thu thập các chỉ số hệ thống và ứng dụng. Nó thu thập CPU, bộ nhớ, đĩa, mạng với các module được cấu hình sẵn cho các hệ thống và dịch vụ khác nhau như Docker, Kubernetes, MySQL hoặc Apache. Metricbeat định kỳ gửi các chỉ số đến Elasticsearch, cho phép tương quan log ứng dụng với các chỉ số cơ sở hạ tầng. Dấu chân của nó nhẹ và nó hỗ trợ hơn 100 module cho nhiều môi trường khác nhau.

### #456. Phương pháp tốt nhất để đặt tên cho các index log Elasticsearch là gì?
**Mức độ:** `Mid-level`

Quy ước dựa trên thời gian như logs-application-2025-01-15 được khuyến nghị vì nó tạo điều kiện thuận lợi cho quản lý vòng đời dữ liệu. Phương pháp này cho phép tự động xóa hoặc lưu trữ các index cũ với Index Lifecycle Management. Tiền tố ứng dụng như logs-frontend hoặc logs-backend cho phép tạo các index pattern riêng biệt trong Kibana. Mức độ chi tiết này tối ưu hóa hiệu suất tìm kiếm bằng cách giới hạn phạm vi và đơn giản hóa việc khắc phục sự cố bằng cách cô lập dữ liệu theo giai đoạn và dịch vụ.

### #457. Elasticsearch phân phối dữ liệu qua các shard như thế nào?
**Mức độ:** `Mid-level`

Elasticsearch sử dụng một thuật toán băm trên document ID để xác định shard mục tiêu, đảm bảo phân phối đồng đều. Mỗi index được chia thành các primary shard khi tạo, và mỗi primary có thể có các replica shard cho tính sẵn sàng cao. Định tuyến mặc định có thể được sửa đổi với khóa định tuyến tùy chỉnh để đặt cùng vị trí các tài liệu liên quan. Số lượng primary shard cố định sau khi tạo, nhưng các replica có thể điều chỉnh động theo nhu cầu hiệu suất và dự phòng.

### #458. Làm thế nào để chẩn đoán vấn đề nhập log trong Elasticsearch?
**Mức độ:** `Mid-level`

Bắt đầu bằng cách kiểm tra log Logstash để xác định lỗi parsing hoặc các vấn đề kết nối Elasticsearch. Sau đó, kiểm tra log Elasticsearch để phát hiện các từ chối do mapping conflict hoặc các hạn chế tài nguyên như heap memory không đủ. Sử dụng các API Elasticsearch như _cat/indices để xác minh việc tạo index và _cluster/health để phát hiện các shard chưa được gán. Kiểm tra pipeline một cách độc lập bằng cách gửi các log mẫu với stdin/stdout để xác thực logic chuyển đổi trước khi gỡ lỗi mạng hoặc quyền.

### #459. Chiến lược nào nên được áp dụng để quản lý việc lưu giữ log trong Elasticsearch?
**Mức độ:** `Mid-level`

Sử dụng Index Lifecycle Management để tự động hóa quản lý vòng đời với các giai đoạn hot-warm-cold-delete. Log gần đây ở lại các node hot với SSD để có hiệu suất, sau đó di chuyển sang warm với đĩa rẻ hơn sau vài ngày và cold để lưu trữ dài hạn. Định nghĩa chính sách xóa tự động sau khi lưu giữ cần thiết, ví dụ 90 ngày cho log ứng dụng. Index dựa trên thời gian như logs-2025-01-15 tạo điều kiện thuận lợi cho quản lý chi tiết theo giai đoạn này.

### #460. Làm thế nào để tối ưu hóa hiệu suất tìm kiếm trong Elasticsearch cho khối lượng log lớn?
**Mức độ:** `Mid-level`

Hạn chế phạm vi thời gian với bộ lọc ngày để truy vấn ít index hơn nhờ các pattern dựa trên thời gian. Sử dụng bộ lọc thay vì truy vấn khi có thể vì chúng được lưu trong bộ nhớ đệm. Định nghĩa các mapping được tối ưu hóa bằng cách tắt việc lập chỉ mục các trường không cần thiết với enabled:false và sử dụng keyword thay vì text cho các trường không full-text. Tăng số lượng shard để song song hóa các tìm kiếm, nhưng tránh quá nhiều shard nhỏ tạo ra chi phí. Cuối cùng, sử dụng các tổng hợp với lấy mẫu cho các dashboard thời gian thực.

### #461. Làm thế nào để xử lý mapping conflict trong Elasticsearch khi nhập log không đồng nhất?
**Mức độ:** `Mid-level`

Mapping conflict xảy ra khi cùng một trường đến với các loại không tương thích như string rồi number. Để tránh chúng, chuẩn hóa các trường trong Logstash trước khi lập chỉ mục với các bộ lọc mutate và convert. Sử dụng dynamic template trong mapping Elasticsearch để xác định các quy tắc gõ tự động dựa trên tên trường. Như một biện pháp cuối cùng, tạo các index riêng biệt theo loại log với các mapping rõ ràng. Tránh dynamic:true trong sản xuất và ưu tiên dynamic:strict để phát hiện vấn đề nhanh chóng.

### #462. Sự khác biệt giữa query và filter context trong Elasticsearch là gì?
**Mức độ:** `Mid-level`

Query context tính toán điểm liên quan cho mỗi tài liệu và ảnh hưởng đến xếp hạng kết quả, được sử dụng cho tìm kiếm full-text. Filter context thực hiện lọc nhị phân có/không mà không tính điểm, và kết quả được cache để cải thiện hiệu suất. Filter nhanh hơn vì tránh tính điểm và hưởng lợi từ cache. Đối với log, ưu tiên filter cho các tiêu chí chính xác như timestamp hoặc level, và query chỉ cho tìm kiếm văn bản như message content.
