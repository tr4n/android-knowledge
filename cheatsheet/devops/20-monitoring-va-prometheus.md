# 20. Monitoring và Prometheus

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#421** (`Mid-level`) — Metric kiểu Counter trong Prometheus là gì?
- **#422** (`Mid-level`) — Mô hình thu thập metric mặc định mà Prometheus sử dụng là gì?
- **#423** (`Mid-level`) — Exporter trong hệ sinh thái Prometheus là gì?
- **#424** (`Mid-level`) — Sự khác biệt chính giữa Gauge và Counter là gì?
- **#425** (`Mid-level`) — Endpoint /metrics được sử dụng để làm gì trong một ứng dụng được instrument hóa?
- **#426** (`Mid-level`) — Label trong Prometheus là gì?
- **#427** (`Mid-level`) — Thời gian lưu giữ dữ liệu mặc định trong Prometheus là gì?
- **#428** (`Mid-level`) — Hàm rate() trong PromQL làm gì?
- **#429** (`Mid-level`) — Khi nào nên dùng Histogram thay vì Summary?
- **#430** (`Mid-level`) — Cardinality cao là gì và tại sao nó gây vấn đề?
- **#431** (`Mid-level`) — Làm thế nào để lọc metric theo label trong PromQL?
- **#432** (`Mid-level`) — Sự khác biệt giữa rate() và irate() là gì?
- **#433** (`Mid-level`) — Sử dụng exporter nào để giám sát máy chủ MySQL?
- **#434** (`Mid-level`) — Toán tử tổng hợp sum() trong PromQL làm gì?
- **#435** (`Mid-level`) — Làm thế nào để xử lý metric từ các job tạm thời kết thúc nhanh chóng?
- **#436** (`Mid-level`) — Cú pháp để định nghĩa một cửa sổ thời gian trong PromQL là gì?
- **#437** (`Mid-level`) — Vai trò của Alertmanager trong hệ sinh thái Prometheus là gì?
- **#438** (`Mid-level`) — Làm thế nào để cấu hình một quy tắc cảnh báo cơ bản trong Prometheus?
- **#439** (`Mid-level`) — Grafana kết nối với Prometheus như thế nào?
- **#440** (`Mid-level`) — Tại sao một số metric bị thiếu trong khi scrape?
- **#441** (`Mid-level`) — Thực hành tốt nhất để đặt tên các metric Prometheus là gì?
- **#442** (`Mid-level`) — Làm thế nào để chẩn đoán việc tiêu thụ bộ nhớ quá mức trong Prometheus?

---

## Câu hỏi & Câu trả lời nhanh

### #421. Metric kiểu Counter trong Prometheus là gì?
**Mức độ:** `Mid-level`

Counter là một metric chỉ có thể tăng hoặc được đặt lại về 0 khi khởi động lại. Nó lý tưởng để đếm các sự kiện tích lũy như số request HTTP, lỗi hoặc tin nhắn đã xử lý. Để tính tốc độ thay đổi, hãy sử dụng hàm PromQL rate() hoặc irate() tự động xử lý việc đặt lại.

### #422. Mô hình thu thập metric mặc định mà Prometheus sử dụng là gì?
**Mức độ:** `Mid-level`

Prometheus sử dụng mô hình pull, trong đó server chủ động scrape các metric từ các target theo các khoảng thời gian định kỳ đã định nghĩa. Mô hình này tập trung hóa cấu hình, dễ dàng phát hiện các target bị down và ngăn các ứng dụng làm quá tải server. Push gateway tồn tại cho các job tạm thời nhưng đại diện cho một mẫu ngoại lệ, không phải chuẩn.

### #423. Exporter trong hệ sinh thái Prometheus là gì?
**Mức độ:** `Mid-level`

Exporter là một thành phần để lộ các metric từ các hệ thống bên thứ ba theo định dạng Prometheus. Nó dịch các metric native từ các ứng dụng như MySQL, Redis hoặc NGINX thành các metric tương thích có thể truy cập qua HTTP. Các exporter chính thức tuân theo các quy ước đặt tên nghiêm ngặt và được duy trì bởi cộng đồng Prometheus.

### #424. Sự khác biệt chính giữa Gauge và Counter là gì?
**Mức độ:** `Mid-level`

Gauge có thể tăng và giảm tự do để biểu thị giá trị tức thời như nhiệt độ, mức sử dụng CPU hoặc số kết nối đang hoạt động. Counter chỉ có thể tăng hoặc đặt lại về 0, được sử dụng để đếm các sự kiện tích lũy. Sử dụng sai kiểu làm hỏng các tính toán PromQL như rate() chỉ hoạt động trên Counter.

### #425. Endpoint /metrics được sử dụng để làm gì trong một ứng dụng được instrument hóa?
**Mức độ:** `Mid-level`

Endpoint /metrics để lộ các metric ở định dạng văn bản Prometheus mà server có thể scrape. Nó trả về tất cả các metric có sẵn cùng với label và giá trị hiện tại trong phản hồi HTTP GET. Endpoint này phải có hiệu suất cao vì nó được gọi thường xuyên và không được ảnh hưởng đến hiệu suất ứng dụng.

### #426. Label trong Prometheus là gì?
**Mức độ:** `Mid-level`

Label là các cặp khóa-giá trị được gắn vào metric cho phép lọc và tổng hợp dữ liệu trong PromQL. Ví dụ, một metric http_requests_total có thể có các label method, status và endpoint. Mỗi tổ hợp label duy nhất tạo ra một time series riêng biệt, do đó tầm quan trọng của việc giới hạn cardinality để tránh bùng nổ bộ nhớ.

### #427. Thời gian lưu giữ dữ liệu mặc định trong Prometheus là gì?
**Mức độ:** `Mid-level`

Prometheus lưu giữ dữ liệu trong 15 ngày theo mặc định, sau đó tự động bị xóa. Thời gian này có thể cấu hình thông qua flag --storage.tsdb.retention.time. Để lưu trữ dài hạn, hãy sử dụng các giải pháp remote storage như Thanos, Cortex hoặc VictoriaMetrics cung cấp lưu giữ không giới hạn với nén.

### #428. Hàm rate() trong PromQL làm gì?
**Mức độ:** `Mid-level`

Hàm rate() tính tốc độ thay đổi mỗi giây của một Counter trong một cửa sổ thời gian nhất định. Nó tự động xử lý việc đặt lại Counter và trả về giá trị trung bình. Ví dụ, rate(http_requests_total[5m]) cho ra số request mỗi giây trung bình trong 5 phút qua. Nó chỉ hoạt động với Counter.

### #429. Khi nào nên dùng Histogram thay vì Summary?
**Mức độ:** `Mid-level`

Histogram được ưu tiên khi tính phân vị phía server với aggregation_over_time() trên nhiều instance, hoặc khi ngưỡng bucket đã biết trước. Summary tính phân vị phía client, ngăn chặn tổng hợp đa instance. Histogram cũng hiệu quả hơn vì sử dụng các bucket có thể cấu hình được định nghĩa trước.

### #430. Cardinality cao là gì và tại sao nó gây vấn đề?
**Mức độ:** `Mid-level`

Cardinality cao xảy ra khi label có quá nhiều giá trị duy nhất, tạo ra sự bùng nổ về số lượng time series. Ví dụ, thêm label user_id với hàng triệu người dùng tạo ra hàng triệu series riêng biệt, làm bão hòa bộ nhớ Prometheus. Giới hạn label ở các giá trị cardinality thấp như region, environment hoặc status_code.

### #431. Làm thế nào để lọc metric theo label trong PromQL?
**Mức độ:** `Mid-level`

Sử dụng dấu ngoặc nhọn với matcher sau tên metric. Ví dụ, http_requests_total{method="GET", status="200"} lọc các request GET có status 200. Các toán tử có sẵn là = (bằng), != (khác), =~ (regex match) và !~ (regex non-match). Nhiều matcher có thể được kết hợp phân tách bằng dấu phẩy.

### #432. Sự khác biệt giữa rate() và irate() là gì?
**Mức độ:** `Mid-level`

Hàm rate() tính tốc độ trung bình trong toàn bộ cửa sổ thời gian, làm mượt các biến động. Hàm irate() tính tốc độ tức thời chỉ giữa hai điểm cuối cùng, phát hiện tốt hơn các đỉnh và thay đổi đột ngột. Sử dụng irate() cho cảnh báo nhanh và rate() cho biểu đồ đã làm mượt và xu hướng dài hạn.

### #433. Sử dụng exporter nào để giám sát máy chủ MySQL?
**Mức độ:** `Mid-level`

mysqld_exporter là exporter chính thức cho MySQL. Nó để lộ các metric về kết nối, truy vấn, replication, InnoDB và performance schema. Nó kết nối với MySQL qua thông tin xác thực được cung cấp và để lộ các metric ở định dạng Prometheus. Cấu hình được thực hiện qua biến môi trường hoặc tệp cấu hình với quyền truy cập phù hợp.

### #434. Toán tử tổng hợp sum() trong PromQL làm gì?
**Mức độ:** `Mid-level`

Toán tử sum() cộng các giá trị của tất cả các time series khớp với truy vấn. Ví dụ, sum(http_requests_total) trả về tổng số request trên tất cả các instance. Nhóm theo label với sum by (label) để có tổng phụ. Nó hữu ích để tổng hợp metric từ nhiều pod, node hoặc khu vực.

### #435. Làm thế nào để xử lý metric từ các job tạm thời kết thúc nhanh chóng?
**Mức độ:** `Mid-level`

Sử dụng Pushgateway nơi các job tạm thời đẩy metric của chúng trước khi kết thúc. Prometheus sau đó scrape Pushgateway để lấy các metric này. Cảnh báo, Pushgateway không nên được sử dụng cho các dịch vụ chạy dài hạn vì nó trở thành điểm thất bại đơn lẻ và không thể phát hiện các instance bị down.

### #436. Cú pháp để định nghĩa một cửa sổ thời gian trong PromQL là gì?
**Mức độ:** `Mid-level`

Sử dụng dấu ngoặc vuông sau bộ chọn metric với khoảng thời gian như [5m] cho 5 phút, [1h] cho 1 giờ hoặc [30s] cho 30 giây. Các đơn vị có sẵn là s (giây), m (phút), h (giờ), d (ngày) và w (tuần). Ví dụ, rate(http_requests_total[5m]) tính tốc độ trong 5 phút qua.

### #437. Vai trò của Alertmanager trong hệ sinh thái Prometheus là gì?
**Mức độ:** `Mid-level`

Alertmanager nhận các cảnh báo do Prometheus gửi, nhóm, loại bỏ trùng lặp và định tuyến chúng đến đúng người nhận theo các quy tắc có thể cấu hình. Nó xử lý silencing tạm thời, ức chế cảnh báo và gửi qua email, Slack, PagerDuty hoặc webhook. Nó tách phát hiện cảnh báo (Prometheus) khỏi quản lý và thông báo (Alertmanager).

### #438. Làm thế nào để cấu hình một quy tắc cảnh báo cơ bản trong Prometheus?
**Mức độ:** `Mid-level`

Các quy tắc cảnh báo được định nghĩa trong các tệp YAML được tải qua cấu hình. Một quy tắc chứa tên, biểu thức PromQL, thời lượng for tùy chọn và labels/annotations. Ví dụ, kích hoạt cảnh báo nếu mức sử dụng CPU vượt quá 80% trong 5 phút. Các quy tắc được đánh giá định kỳ và các cảnh báo đang hoạt động được gửi đến Alertmanager.

### #439. Grafana kết nối với Prometheus như thế nào?
**Mức độ:** `Mid-level`

Grafana kết nối với Prometheus thông qua datasource được cấu hình trỏ đến URL API HTTP của Prometheus. Grafana gửi các truy vấn PromQL đến Prometheus và nhận kết quả JSON để tạo biểu đồ. Kết nối có thể trực tiếp từ trình duyệt hoặc qua server Grafana tùy thuộc vào cấu hình proxy.

### #440. Tại sao một số metric bị thiếu trong khi scrape?
**Mức độ:** `Mid-level`

Nguyên nhân phổ biến là timeout scrape quá ngắn, endpoint /metrics chậm hoặc quá tải, các label với cardinality quá cao làm bão hòa bộ nhớ, hoặc lỗi mạng. Kiểm tra log Prometheus, metric up để phát hiện lỗi scrape và tăng scrape_timeout nếu cần. Exporter cũng có thể lọc một số metric theo cấu hình.

### #441. Thực hành tốt nhất để đặt tên các metric Prometheus là gì?
**Mức độ:** `Mid-level`

Sử dụng định dạng namespace_subsystem_unit_suffix với snake_case. Tên phải mô tả những gì được đo, không phải cách thức. Ví dụ, http_requests_total (Counter), process_cpu_seconds_total hoặc database_connections_active. Các hậu tố thông thường là _total cho Counter, _count/_sum/_bucket cho Histogram và không có hậu tố cho Gauge. Tránh các viết tắt mơ hồ.

### #442. Làm thế nào để chẩn đoán việc tiêu thụ bộ nhớ quá mức trong Prometheus?
**Mức độ:** `Mid-level`

Kiểm tra cardinality của metric với prometheus_tsdb_symbol_table_size_bytes và scrape_samples_scraped. Xác định các metric với quá nhiều label duy nhất gây ra bùng nổ time series. Phân tích log để phát hiện các target có vấn đề. Sử dụng promtool tsdb analyze để kiểm tra TSDB. Giảm lưu giữ hoặc lọc các metric không cần thiết với relabel_configs.
