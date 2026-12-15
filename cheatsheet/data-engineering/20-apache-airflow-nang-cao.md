# 20. Apache Airflow - Nâng cao

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#391** (`Senior`) — Vai trò chính của một Sensor trong Apache Airflow là gì?
- **#392** (`Senior`) — Sự khác biệt giữa chế độ 'poke' và 'reschedule' cho một Sensor là gì?
- **#393** (`Senior`) — Sensor nào nên được sử dụng để chờ một partition Hive khả dụng?
- **#394** (`Senior`) — Làm thế nào để truyền dữ liệu giữa hai task Airflow?
- **#395** (`Senior`) — Kích thước tối đa được khuyến nghị cho dữ liệu lưu trữ trong XCom là bao nhiêu?
- **#396** (`Senior`) — Ưu điểm chính của TaskFlow API được giới thiệu trong Airflow 2.0 là gì?
- **#397** (`Senior`) — Làm thế nào để định nghĩa một task với TaskFlow API?
- **#398** (`Senior`) — Pools được sử dụng để làm gì trong Airflow?
- **#399** (`Senior`) — Làm thế nào để gán một task vào một pool cụ thể?
- **#400** (`Senior`) — Tham số nào cho phép ưu tiên một số task hơn các task khác trong hàng đợi thực thi?
- **#401** (`Senior`) — Làm thế nào để tạo một DAG động sinh ra các task dựa trên dữ liệu bên ngoài?
- **#402** (`Senior`) — Tính năng chính của Dynamic Task Mapping được giới thiệu trong Airflow 2.3 là gì?
- **#403** (`Senior`) — Ưu điểm chính của việc sử dụng KubernetesPodOperator thay vì PythonOperator là gì?
- **#404** (`Senior`) — Làm thế nào để tạo một custom operator trong Airflow?
- **#405** (`Senior`) — Lệnh nào nên được sử dụng để chạy lại các lần thực thi DAG trong quá khứ (backfill)?
- **#406** (`Senior`) — Sự khác biệt giữa catchup=True và backfill thủ công là gì?
- **#407** (`Senior`) — Làm thế nào để cấu hình cảnh báo email tự động khi một task thất bại?
- **#408** (`Senior`) — Làm thế nào để debug một task Airflow thất bại trong môi trường production?
- **#409** (`Senior`) — Những chỉ số nào nên được giám sát cho sức khỏe của một instance Airflow?
- **#410** (`Senior`) — trigger_rule nào nên được sử dụng để chạy một task dọn dẹp ngay cả khi các task trước đó đã thất bại?

---

## Câu hỏi & Câu trả lời nhanh

### #391. Vai trò chính của một Sensor trong Apache Airflow là gì?
**Mức độ:** `Senior`

Sensor là một operator đặc biệt chờ một điều kiện được đáp ứng trước khi tiếp tục thực thi DAG. Nó kiểm tra định kỳ (poke) xem điều kiện đã được thỏa mãn chưa, chẳng hạn như sự xuất hiện của tệp, tính khả dụng của partition hoặc trạng thái của một task khác. Sensors rất cần thiết để điều phối các workflow phụ thuộc vào các sự kiện bên ngoài.

### #392. Sự khác biệt giữa chế độ 'poke' và 'reschedule' cho một Sensor là gì?
**Mức độ:** `Senior`

Trong chế độ poke, Sensor liên tục chiếm một worker slot và kiểm tra điều kiện theo các khoảng thời gian đều đặn (poke_interval). Trong chế độ reschedule, Sensor giải phóng worker slot giữa các lần kiểm tra và tự lên lịch lại. Chế độ reschedule được khuyến nghị cho các điều kiện chạy lâu vì nó giải phóng tài nguyên cho các task khác.

### #393. Sensor nào nên được sử dụng để chờ một partition Hive khả dụng?
**Mức độ:** `Senior`

HivePartitionSensor kiểm tra sự tồn tại của một partition cụ thể trong một bảng Hive. Nó thường được sử dụng trong các data pipeline để đảm bảo dữ liệu nguồn có sẵn trước khi chạy các phép biến đổi. Nó chấp nhận các tham số như schema, table và partition để xác minh.

### #394. Làm thế nào để truyền dữ liệu giữa hai task Airflow?
**Mức độ:** `Senior`

XCom (Cross-Communication) là cơ chế gốc của Airflow để trao đổi dữ liệu giữa các task. Các task có thể push giá trị tới XCom và pull giá trị từ các task khác. XCom được lưu trữ trong cơ sở dữ liệu Airflow và phù hợp cho dữ liệu nhỏ (vài KB). Đối với dữ liệu lớn, hãy ưu tiên các giải pháp lưu trữ bên ngoài.

### #395. Kích thước tối đa được khuyến nghị cho dữ liệu lưu trữ trong XCom là bao nhiêu?
**Mức độ:** `Senior`

XCom được thiết kế cho metadata nhẹ, không phải cho các tập dữ liệu lớn. Giới hạn thực tế phụ thuộc vào backend (MySQL: mặc định 64KB, PostgreSQL: linh hoạt hơn). Đối với dữ liệu lớn, nên lưu trữ dữ liệu trong hệ thống bên ngoài (S3, GCS, cơ sở dữ liệu) và chỉ truyền tham chiếu qua XCom.

### #396. Ưu điểm chính của TaskFlow API được giới thiệu trong Airflow 2.0 là gì?
**Mức độ:** `Senior`

TaskFlow API cho phép viết DAG theo cách pythonic hơn bằng cách sử dụng decorator (@task). Các phụ thuộc giữa các task được tự động suy ra từ các lệnh gọi hàm, và XCom được xử lý ngầm. Điều này giảm boilerplate và làm cho code dễ đọc hơn so với cách tiếp cận cổ điển với các operator rõ ràng.

### #397. Làm thế nào để định nghĩa một task với TaskFlow API?
**Mức độ:** `Senior`

TaskFlow API sử dụng decorator @task (hoặc @task.python) để chuyển đổi một hàm Python thành task Airflow. Hàm trả về một giá trị được tự động lưu trữ trong XCom. Các tham số của hàm được tự động lấy qua XCom nếu chúng đến từ các task được decorate khác.

### #398. Pools được sử dụng để làm gì trong Airflow?
**Mức độ:** `Senior`

Pools cho phép giới hạn tính song song của một số task nhất định, thường để bảo vệ các tài nguyên bên ngoài như cơ sở dữ liệu hoặc API có giới hạn kết nối. Mỗi pool có số lượng slot có thể cấu hình được. Một task được gán cho một pool chỉ thực thi nếu có slot khả dụng, cho phép kiểm soát tải trên các hệ thống bên ngoài.

### #399. Làm thế nào để gán một task vào một pool cụ thể?
**Mức độ:** `Senior`

Để gán một task vào pool, chỉ cần chỉ định tham số pool với tên pool khi định nghĩa operator hoặc task. Tham số pool_slots cho phép xác định task này tiêu thụ bao nhiêu slot (mặc định 1). Các pool phải được tạo trước thông qua UI hoặc API.

### #400. Tham số nào cho phép ưu tiên một số task hơn các task khác trong hàng đợi thực thi?
**Mức độ:** `Senior`

Tham số priority_weight cho phép xác định mức ưu tiên của một task. Giá trị cao hơn nghĩa là ưu tiên cao hơn. Giá trị mặc định là 1. Scheduler xem xét trọng số này để sắp xếp các task trong hàng đợi. Tham số weight_rule xác định cách tính trọng số (downstream, upstream, absolute).

### #401. Làm thế nào để tạo một DAG động sinh ra các task dựa trên dữ liệu bên ngoài?
**Mức độ:** `Senior`

Các DAG động cho phép tạo các task từ dữ liệu bên ngoài tại thời điểm parsing. Bạn có thể sử dụng vòng lặp Python để tạo task từ danh sách, tệp cấu hình hoặc truy vấn cơ sở dữ liệu. Lưu ý: parsing xảy ra tại thời điểm tải DAG, không phải thời điểm thực thi. Đối với tính năng động trong runtime, sử dụng expand() hoặc Dynamic Task Mapping.

### #402. Tính năng chính của Dynamic Task Mapping được giới thiệu trong Airflow 2.3 là gì?
**Mức độ:** `Senior`

Dynamic Task Mapping cho phép tạo một số task biến đổi tại runtime, không giống như các DAG động cổ điển được đánh giá tại parsing. Với expand(), một task có thể được ánh xạ qua một danh sách giá trị được trả về bởi một task trước đó qua XCom. Điều này cho phép các workflow thực sự động mà không cần biết trước số lượng item cần xử lý.

### #403. Ưu điểm chính của việc sử dụng KubernetesPodOperator thay vì PythonOperator là gì?
**Mức độ:** `Senior`

KubernetesPodOperator chạy mỗi task trong một pod Kubernetes biệt lập với môi trường riêng (Docker image, các phụ thuộc, tài nguyên). Điều này cho phép cách ly hoàn toàn các phụ thuộc giữa các task, quản lý tài nguyên chi tiết (CPU, bộ nhớ) và các image tùy chỉnh. Lý tưởng khi các task có các phụ thuộc xung đột hoặc nhu cầu tài nguyên khác nhau.

### #404. Làm thế nào để tạo một custom operator trong Airflow?
**Mức độ:** `Senior`

Để tạo một custom operator, cần kế thừa từ BaseOperator (hoặc một operator hiện có) và implement phương thức execute(self, context). Phương thức này chứa logic nghiệp vụ và nhận context thực thi (dag_run, task_instance, v.v.). Bạn cũng có thể định nghĩa template_fields cho các tham số hỗ trợ Jinja templating.

### #405. Lệnh nào nên được sử dụng để chạy lại các lần thực thi DAG trong quá khứ (backfill)?
**Mức độ:** `Senior`

Lệnh airflow dags backfill cho phép chạy lại một DAG cho một phạm vi ngày trong quá khứ. Nó hữu ích cho việc xử lý lại dữ liệu lịch sử sau khi sửa lỗi hoặc khởi tạo một pipeline mới. Các tham số --start-date và --end-date xác định phạm vi, và --reset-dagruns cho phép đặt lại các lần chạy hiện có.

### #406. Sự khác biệt giữa catchup=True và backfill thủ công là gì?
**Mức độ:** `Senior`

catchup=True là một tham số DAG tự động tạo các DAG run cho tất cả các ngày giữa start_date và hiện tại tại lần kích hoạt đầu tiên. Backfill là một lệnh CLI thủ công để chạy lại các lần chạy cụ thể, thường sau khi sửa lỗi. Catchup là tự động và xảy ra một lần, backfill là thủ công và có thể lặp lại.

### #407. Làm thế nào để cấu hình cảnh báo email tự động khi một task thất bại?
**Mức độ:** `Senior`

Đối với cảnh báo email, hãy cấu hình SMTP trong airflow.cfg và sử dụng các tham số email và email_on_failure=True trong định nghĩa task hoặc trong default_args của DAG. Bạn cũng có thể sử dụng on_failure_callback cho các thông báo tùy chỉnh (Slack, PagerDuty, v.v.) bằng cách định nghĩa một hàm sẽ được gọi khi thất bại.

### #408. Làm thế nào để debug một task Airflow thất bại trong môi trường production?
**Mức độ:** `Senior`

Để debug, trước tiên kiểm tra log task trong Airflow UI (tab Log). Sử dụng airflow tasks test để chạy một task biệt lập mà không ảnh hưởng đến DAG run. Kiểm tra XCom cho dữ liệu đầu vào. Tại local, tái tạo với airflow dags test. Đối với lỗi phụ thuộc, xác minh trigger_rules và trạng thái của các task upstream.

### #409. Những chỉ số nào nên được giám sát cho sức khỏe của một instance Airflow?
**Mức độ:** `Senior`

Các chỉ số chính bao gồm: scheduler heartbeat (tính hoạt động của scheduler), DAG processing time (thời gian parsing), task duration (thời gian thực thi), pool slots usage (sử dụng pool), queue length (task đang chờ), và failed task count (tỷ lệ thất bại). Airflow đưa ra các chỉ số này thông qua StatsD hoặc Prometheus để tích hợp với Grafana hoặc Datadog.

### #410. trigger_rule nào nên được sử dụng để chạy một task dọn dẹp ngay cả khi các task trước đó đã thất bại?
**Mức độ:** `Senior`

trigger_rule ALL_DONE thực thi task khi tất cả các task cha đã hoàn thành, bất kể trạng thái của chúng (success, failed, skipped). Lý tưởng cho các task dọn dẹp hoặc thông báo cuối cùng. Các tùy chọn hữu ích khác: ONE_FAILED (ít nhất một thất bại), ALL_FAILED (tất cả thất bại), NONE_FAILED (không thất bại nhưng cho phép skip).
