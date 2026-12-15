# 16. Apache Airflow - Cơ bản

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#311** (`Mid-level`) — DAG trong Apache Airflow là gì?
- **#312** (`Mid-level`) — Tham số DAG nào xác định ngày mà scheduler bắt đầu lập lịch các lần chạy?
- **#313** (`Mid-level`) — Operator nào nên được sử dụng để thực thi một hàm Python trong một DAG Airflow?
- **#314** (`Mid-level`) — Làm thế nào để xác định một phụ thuộc giữa hai task task_a và task_b để task_b chạy sau task_a?
- **#315** (`Mid-level`) — Biểu thức cron nào đại diện cho việc thực thi hàng ngày vào nửa đêm?
- **#316** (`Mid-level`) — Connection được sử dụng để làm gì trong Airflow?
- **#317** (`Mid-level`) — Sự khác biệt chính giữa Variable và Connection trong Airflow là gì?
- **#318** (`Mid-level`) — Thành phần Airflow nào chịu trách nhiệm xác định khi nào các DAG nên chạy?
- **#319** (`Mid-level`) — Operator nào nên được sử dụng để thực thi một lệnh shell trong Airflow?
- **#320** (`Mid-level`) — Tham số DAG nào ngăn chặn backfill tự động các lần chạy trong quá khứ?
- **#321** (`Mid-level`) — Trong Airflow UI, chế độ xem Tree (hoặc Grid trong các phiên bản gần đây) đại diện cho điều gì?
- **#322** (`Mid-level`) — Trigger rule nào cho phép một task chạy ngay cả khi một số task cha của nó đã thất bại?
- **#323** (`Mid-level`) — Làm thế nào để lấy giá trị của một Airflow Variable có tên 'my_config' trong một DAG?
- **#324** (`Mid-level`) — Trigger rule mặc định cho một task Airflow là gì?
- **#325** (`Mid-level`) — Tham số task nào cấu hình số lần thử retry tự động khi thất bại?
- **#326** (`Mid-level`) — Làm thế nào để chạy nhiều task song song trong một DAG Airflow?
- **#327** (`Mid-level`) — data_interval đại diện cho điều gì trong Airflow 2.x và nó liên quan đến ngày thực thi như thế nào?
- **#328** (`Mid-level`) — Preset Airflow nào có thể thay thế biểu thức cron '0 0 * * 0' cho việc thực thi hàng tuần?
- **#329** (`Mid-level`) — Lợi ích của việc sử dụng default_args trong định nghĩa DAG là gì?
- **#330** (`Mid-level`) — Làm thế nào để kích hoạt thủ công một DAG từ Airflow UI?

---

## Câu hỏi & Câu trả lời nhanh

### #311. DAG trong Apache Airflow là gì?
**Mức độ:** `Mid-level`

Một DAG (Directed Acyclic Graph) là một tập hợp các task được tổ chức với các phụ thuộc và mối quan hệ, đại diện cho một workflow hoàn chỉnh. Tính phi chu trình nghĩa là không thể có vòng lặp trong graph phụ thuộc, điều này đảm bảo mỗi task được thực thi đúng một lần mỗi lần chạy. DAG xác định khi nào và cách thức các task chạy, nhưng không xác định cụ thể chúng làm gì.

### #312. Tham số DAG nào xác định ngày mà scheduler bắt đầu lập lịch các lần chạy?
**Mức độ:** `Mid-level`

Tham số start_date xác định ngày mà Airflow bắt đầu lập lịch các lần chạy DAG. Ngày này được sử dụng kết hợp với schedule_interval để xác định data intervals. Một điểm quan trọng: nếu start_date ở quá khứ, Airflow có thể kích hoạt backfill để bù lại các lần chạy bị bỏ lỡ, trừ khi catchup=False được cấu hình.

### #313. Operator nào nên được sử dụng để thực thi một hàm Python trong một DAG Airflow?
**Mức độ:** `Mid-level`

PythonOperator cho phép thực thi một hàm Python callable trong một DAG Airflow. Hàm được truyền qua tham số python_callable và có thể nhận các đối số qua op_args (danh sách) hoặc op_kwargs (từ điển). PythonOperator là một trong những operator được sử dụng phổ biến nhất vì nó cung cấp sự linh hoạt cao để chạy mã Python tùy chỉnh.

### #314. Làm thế nào để xác định một phụ thuộc giữa hai task task_a và task_b để task_b chạy sau task_a?
**Mức độ:** `Mid-level`

Cú pháp task_a >> task_b sử dụng toán tử bitshift để xác định rằng task_b phụ thuộc vào task_a. Cú pháp này tương đương với task_a.set_downstream(task_b) hoặc task_b.set_upstream(task_a). Toán tử >> được ưu tiên vì nó làm cho mã dễ đọc hơn và cho phép dễ dàng nối nhiều phụ thuộc như task_a >> task_b >> task_c.

### #315. Biểu thức cron nào đại diện cho việc thực thi hàng ngày vào nửa đêm?
**Mức độ:** `Mid-level`

Biểu thức cron 0 0 * * * có nghĩa là: phút 0, giờ 0, mọi ngày trong tháng, mọi tháng, mọi ngày trong tuần. Trong Airflow, các preset cũng có sẵn như @daily tương đương với biểu thức này. Điều quan trọng cần lưu ý là thời gian theo mặc định là UTC, trừ khi múi giờ khác được cấu hình trong DAG.

### #316. Connection được sử dụng để làm gì trong Airflow?
**Mức độ:** `Mid-level`

Một Connection trong Airflow lưu trữ thông tin kết nối đến các hệ thống bên ngoài như cơ sở dữ liệu, API, dịch vụ cloud, v.v. Nó thường chứa host, port, login, password và extra params ở định dạng JSON. Connection được quản lý qua Airflow UI hoặc qua biến môi trường (AIRFLOW_CONN_*), cho phép tách cấu hình khỏi mã.

### #317. Sự khác biệt chính giữa Variable và Connection trong Airflow là gì?
**Mức độ:** `Mid-level`

Variable là các cặp khóa-giá trị chung để lưu trữ các cấu hình đơn giản (đường dẫn, cờ, tham số), trong khi Connection được cấu trúc đặc biệt cho thông tin kết nối hệ thống bên ngoài với các trường được định nghĩa trước (host, port, login, password). Variable được lấy qua Variable.get() và Connection qua các hook cụ thể như PostgresHook.

### #318. Thành phần Airflow nào chịu trách nhiệm xác định khi nào các DAG nên chạy?
**Mức độ:** `Mid-level`

Scheduler là thành phần trung tâm giám sát tất cả các DAG và task của chúng, sau đó kích hoạt các task instance khi phụ thuộc của chúng được đáp ứng. Nó thường xuyên phân tích thư mục DAG để phát hiện thay đổi, tính toán các lần chạy tiếp theo dựa trên schedule_interval và gửi task đến Executor để thực thi. Không có scheduler hoạt động, không có DAG nào có thể được kích hoạt tự động.

### #319. Operator nào nên được sử dụng để thực thi một lệnh shell trong Airflow?
**Mức độ:** `Mid-level`

BashOperator cho phép thực thi các lệnh shell hoặc script bash trong một DAG Airflow. Lệnh được truyền qua tham số bash_command và có thể bao gồm các template Jinja để truy cập biến ngữ cảnh. BashOperator hữu ích để gọi các script bên ngoài, lệnh hệ thống hoặc giao tiếp với các công cụ CLI không có operator gốc.

### #320. Tham số DAG nào ngăn chặn backfill tự động các lần chạy trong quá khứ?
**Mức độ:** `Mid-level`

Tham số catchup=False ngăn Airflow tự động tạo các DAG run cho các khoảng thời gian trong quá khứ giữa start_date và ngày hiện tại. Theo mặc định, catchup là True, có nghĩa là Airflow sẽ cố gắng bắt kịp tất cả các lần chạy bị bỏ lỡ. Đặt catchup=False được khuyến nghị cho các DAG không yêu cầu xử lý lại lịch sử hoặc để tránh quá tải hệ thống khi khởi động lần đầu.

### #321. Trong Airflow UI, chế độ xem Tree (hoặc Grid trong các phiên bản gần đây) đại diện cho điều gì?
**Mức độ:** `Mid-level`

Chế độ xem Tree (trở thành Grid trong Airflow 2.3+) hiển thị lịch sử các DAG run với trạng thái của mỗi task cho mỗi lần thực thi. Mỗi cột đại diện cho một DAG run và mỗi hàng đại diện cho một task, với các màu sắc chỉ ra trạng thái (xanh lá cây cho success, đỏ cho failed, v.v.). Chế độ xem này rất quan trọng để chẩn đoán nhanh các vấn đề và trực quan hóa tình trạng tổng thể của pipeline qua nhiều lần chạy.

### #322. Trigger rule nào cho phép một task chạy ngay cả khi một số task cha của nó đã thất bại?
**Mức độ:** `Mid-level`

Trigger rule all_done kích hoạt task ngay khi tất cả các task cha hoàn thành, bất kể trạng thái của chúng (success, failed hoặc skipped). Hữu ích cho các task cleanup hoặc thông báo phải chạy độc lập với sự thành công hoặc thất bại của các task trước đó. Các tùy chọn khác bao gồm one_failed (ít nhất một thất bại) hoặc all_failed (tất cả thất bại).

### #323. Làm thế nào để lấy giá trị của một Airflow Variable có tên 'my_config' trong một DAG?
**Mức độ:** `Mid-level`

Phương thức Variable.get('my_config') lấy giá trị của một Variable được lưu trữ trong Airflow. Có thể cung cấp giá trị mặc định với tham số default_var và tự động deserialize JSON với deserialize_json=True. Lưu ý: tránh gọi Variable.get() ở cấp độ DAG toàn cục vì điều này tạo ra truy vấn cơ sở dữ liệu trên mỗi lần phân tích DAG.

### #324. Trigger rule mặc định cho một task Airflow là gì?
**Mức độ:** `Mid-level`

Trigger rule mặc định là all_success, có nghĩa là một task sẽ chỉ chạy nếu tất cả các task cha (upstream) của nó đã thành công. Nếu một task cha duy nhất thất bại hoặc bị bỏ qua, task downstream sẽ không được kích hoạt và sẽ vẫn ở trạng thái upstream_failed. Hành vi này đảm bảo tính toàn vẹn của pipeline nhưng có thể cần điều chỉnh cho một số trường hợp sử dụng nhất định.

### #325. Tham số task nào cấu hình số lần thử retry tự động khi thất bại?
**Mức độ:** `Mid-level`

Tham số retries xác định bao nhiêu lần Airflow nên tự động thử lại một task thất bại trước khi đánh dấu nó dứt khoát là failed. Nó thường được sử dụng với retry_delay để đặt độ trễ giữa các lần thử. Các tham số này có thể được định nghĩa ở cấp độ task hoặc trong default_args để áp dụng cho tất cả các task trong DAG.

### #326. Làm thế nào để chạy nhiều task song song trong một DAG Airflow?
**Mức độ:** `Mid-level`

Trong Airflow, các task không có phụ thuộc giữa chúng sẽ tự động chạy song song. Cú pháp task_a >> [task_b, task_c] xác định rằng task_b và task_c đều phụ thuộc vào task_a nhưng độc lập với nhau, do đó được thực thi song song. Mức độ song song được kiểm soát bởi cấu hình Executor và pool.

### #327. data_interval đại diện cho điều gì trong Airflow 2.x và nó liên quan đến ngày thực thi như thế nào?
**Mức độ:** `Mid-level`

data_interval đại diện cho khoảng thời gian dữ liệu mà DAG run được cho là sẽ xử lý, được xác định bởi data_interval_start và data_interval_end. Trong Airflow 2.x, execution_date trước đây bây giờ tương ứng với data_interval_start. Một DAG được lên lịch hàng ngày cho ngày 1 tháng 1 sẽ có data_interval_start=1 tháng 1 00:00 và data_interval_end=2 tháng 1 00:00, và sẽ chạy sau data_interval_end.

### #328. Preset Airflow nào có thể thay thế biểu thức cron '0 0 * * 0' cho việc thực thi hàng tuần?
**Mức độ:** `Mid-level`

Preset @weekly tương ứng với biểu thức cron 0 0 * * 0, nghĩa là thực thi mỗi Chủ nhật vào nửa đêm UTC. Airflow cung cấp một số preset thuận tiện: @hourly, @daily, @weekly, @monthly, @yearly và @once để thực thi một lần. Các preset này cải thiện khả năng đọc mã nhưng tương đương với các biểu thức cron tương ứng của chúng.

### #329. Lợi ích của việc sử dụng default_args trong định nghĩa DAG là gì?
**Mức độ:** `Mid-level`

Từ điển default_args cho phép xác định các tham số chung sẽ được áp dụng cho tất cả các task trong DAG (owner, retries, retry_delay, email_on_failure, v.v.). Điều này tránh trùng lặp mã và đảm bảo tính nhất quán giữa các task. Các tham số được định nghĩa rõ ràng trên một task riêng lẻ sẽ ghi đè default_args.

### #330. Làm thế nào để kích hoạt thủ công một DAG từ Airflow UI?
**Mức độ:** `Mid-level`

Nút Trigger DAG (biểu tượng play) trong giao diện Airflow cho phép kích hoạt thủ công một DAG run. Có thể truyền các tham số JSON qua conf trong quá trình kích hoạt thủ công, sau đó có thể truy cập thông qua ngữ cảnh task. Kích hoạt thủ công tạo ra một DAG run với run_type=manual, khác biệt với các run được lên lịch (scheduled) hoặc được kích hoạt bởi API (triggered).
