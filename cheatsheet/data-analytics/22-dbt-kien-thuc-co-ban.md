# 22. dbt - Kiến thức cơ bản

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#426** (`Mid-level`) — dbt (data build tool) là gì?
- **#427** (`Mid-level`) — Cấu trúc cơ bản của một dự án dbt là gì?
- **#428** (`Mid-level`) — Model trong dbt là gì?
- **#429** (`Mid-level`) — Mục đích của hàm ref() trong dbt là gì?
- **#430** (`Mid-level`) — Source trong dbt là gì và làm thế nào để khai báo nó?
- **#431** (`Mid-level`) — Sự khác biệt giữa ref() và source() trong dbt là gì?
- **#432** (`Mid-level`) — Ba loại materialization phổ biến nhất trong dbt là gì?
- **#433** (`Mid-level`) — Làm thế nào để cấu hình materialization của một dbt model?
- **#434** (`Mid-level`) — Khi nào nên ưu tiên materialization 'view' hơn 'table'?
- **#435** (`Mid-level`) — Seed trong dbt là gì?
- **#436** (`Mid-level`) — Các test generic tích hợp trong dbt là gì?
- **#437** (`Mid-level`) — Làm thế nào để khai báo test not_null trên một cột trong dbt?
- **#438** (`Mid-level`) — Lệnh nào để thực thi tất cả các dbt model trong dự án?
- **#439** (`Mid-level`) — DAG trong bối cảnh dbt là gì?
- **#440** (`Mid-level`) — Làm thế nào để tài liệu hóa một model và các cột của nó trong dbt?
- **#441** (`Mid-level`) — Quy ước đặt tên được khuyến nghị để tổ chức các dbt model thành các lớp là gì?
- **#442** (`Mid-level`) — Một model incremental hoạt động như thế nào trong dbt?
- **#443** (`Mid-level`) — Vai trò của file profiles.yml trong dbt là gì?
- **#444** (`Mid-level`) — Sự khác biệt giữa dbt run và dbt build là gì?
- **#445** (`Mid-level`) — Làm thế nào để cấu hình source freshness trong dbt để kiểm tra độ tươi mới của dữ liệu source?

---

## Câu hỏi & Câu trả lời nhanh

### #426. dbt (data build tool) là gì?
**Mức độ:** `Mid-level`

dbt là một công cụ chuyển đổi dữ liệu cho phép các nhà phân tích và kỹ sư dữ liệu viết các chuyển đổi bằng SQL hoặc Python trực tiếp trong data warehouse. Nó tuân theo cách tiếp cận ELT (Extract, Load, Transform) trong đó dữ liệu được tải vào warehouse trước rồi được chuyển đổi tại chỗ, không giống như ETL truyền thống chuyển đổi trước khi tải. dbt tự động quản lý các phụ thuộc giữa các model, test và tài liệu.

### #427. Cấu trúc cơ bản của một dự án dbt là gì?
**Mức độ:** `Mid-level`

Một dự án dbt được tổ chức xung quanh các thư mục chính: models/ chứa các file SQL định nghĩa các phép chuyển đổi, seeds/ chứa các file CSV được tải dưới dạng bảng, tests/ lưu trữ các test tùy chỉnh, macros/ có các hàm Jinja có thể tái sử dụng, và snapshots/ giữ các bản chụp trạng thái. File dbt_project.yml ở thư mục gốc cấu hình dự án (tên, phiên bản, materialization mặc định), trong khi profiles.yml định nghĩa các kết nối đến warehouse.

### #428. Model trong dbt là gì?
**Mức độ:** `Mid-level`

Một dbt model là một file SQL chứa câu lệnh SELECT định nghĩa một phép chuyển đổi dữ liệu. Mỗi model tương ứng với một file .sql trong thư mục models/ và tạo ra một bảng hoặc view trong data warehouse khi được thực thi. Các model có thể tham chiếu các model khác thông qua hàm ref(), tạo ra một đồ thị phụ thuộc (DAG) mà dbt thực thi theo đúng thứ tự.

### #429. Mục đích của hàm ref() trong dbt là gì?
**Mức độ:** `Mid-level`

Hàm ref() là cơ chế cốt lõi của dbt để tạo các phụ thuộc giữa các model. Thay vì viết tên đầy đủ của bảng (schema.table), ref('tên_model') được sử dụng trong các truy vấn SQL. dbt tự động giải quyết các tham chiếu này đến đúng schema và bảng, và xây dựng một DAG (Directed Acyclic Graph) xác định thứ tự thực thi của các model.

### #430. Source trong dbt là gì và làm thế nào để khai báo nó?
**Mức độ:** `Mid-level`

Một source trong dbt đại diện cho một bảng thô đã có trong data warehouse, thường được tải bởi một công cụ ingestion như Fivetran hoặc Airbyte. Source được khai báo trong file YAML (thường là sources.yml hoặc schema.yml) và được tham chiếu trong các model thông qua hàm source('tên_source', 'tên_bảng'). Điều này tập trung cấu hình bảng source, kích hoạt freshness checking và ghi lại nguồn gốc dữ liệu.

### #431. Sự khác biệt giữa ref() và source() trong dbt là gì?
**Mức độ:** `Mid-level`

ref() được sử dụng để tham chiếu một dbt model (một phép chuyển đổi được tạo bởi dự án), trong khi source() tham chiếu một bảng thô bên ngoài được tải vào warehouse bởi công cụ ingestion. Sự phân biệt này là cơ bản vì nó cho phép dbt theo dõi lineage dữ liệu hoàn chỉnh: từ các bảng source thô đến các model cuối cùng, qua tất cả các phép chuyển đổi trung gian.

### #432. Ba loại materialization phổ biến nhất trong dbt là gì?
**Mức độ:** `Mid-level`

Ba materialization chính là: view (tạo một SQL view, tính toán lại trên mỗi truy vấn, lý tưởng cho các phép chuyển đổi nhẹ), table (tạo một bảng vật lý, tạo lại hoàn toàn trên mỗi dbt run, phù hợp cho dữ liệu được truy vấn thường xuyên) và incremental (chỉ thêm các hàng mới vào bảng hiện có, tối ưu cho khối lượng dữ liệu lớn nơi việc tạo lại bảng sẽ quá tốn kém).

### #433. Làm thế nào để cấu hình materialization của một dbt model?
**Mức độ:** `Mid-level`

Materialization có thể được cấu hình ở nhiều cấp độ. Ở cấp dự án thông qua dbt_project.yml với thuộc tính materialized dưới models, áp dụng cho tất cả các model trong một thư mục. Ở cấp độ model riêng lẻ thông qua một khối config ở đầu file SQL. Cấu hình model riêng lẻ luôn ghi đè lên cấu hình cấp dự án, cho phép các ngoại lệ có mục tiêu.

### #434. Khi nào nên ưu tiên materialization 'view' hơn 'table'?
**Mức độ:** `Mid-level`

View materialization được ưa chuộng khi phép chuyển đổi nhẹ (ít join, không có aggregation nặng), khi dữ liệu nguồn thay đổi thường xuyên và luôn cần kết quả mới, hoặc khi model hiếm khi được truy vấn. View không lưu trữ dữ liệu và tính toán lại trên mỗi truy vấn. Ngược lại, đối với các phép chuyển đổi phức tạp hoặc được truy vấn thường xuyên, bảng có hiệu suất tốt hơn vì kết quả được tính toán trước.

### #435. Seed trong dbt là gì?
**Mức độ:** `Mid-level`

Một dbt seed là một file CSV được đặt trong thư mục seeds/ của dự án, được tải dưới dạng bảng trong data warehouse thông qua lệnh dbt seed. Seed hữu ích cho dữ liệu tham chiếu tĩnh hoặc hiếm khi thay đổi: bảng tra cứu (mã quốc gia, danh mục), danh sách giá trị được phép hoặc dữ liệu ánh xạ. Chúng được kiểm soát phiên bản trong Git cùng với mã, đảm bảo khả năng truy xuất các thay đổi.

### #436. Các test generic tích hợp trong dbt là gì?
**Mức độ:** `Mid-level`

dbt cung cấp bốn test generic sẵn sàng sử dụng: unique (kiểm tra một cột không có bản sao), not_null (kiểm tra không có giá trị null), accepted_values (kiểm tra giá trị nằm trong danh sách được xác định) và relationships (kiểm tra tính toàn vẹn tham chiếu với một bảng khác). Các test này được khai báo trong file YAML trong thư mục models/ và chạy thông qua lệnh dbt test.

### #437. Làm thế nào để khai báo test not_null trên một cột trong dbt?
**Mức độ:** `Mid-level`

Các test generic được khai báo trong các file YAML liên kết với các model (thường được đặt tên là schema.yml). Dưới phần models, tên model được chỉ định, sau đó là các cột của nó, và cho mỗi cột là danh sách các test sẽ áp dụng. Test not_null được thêm đơn giản vào danh sách tests của cột liên quan. dbt sau đó tự động tạo một truy vấn để kiểm tra sự vắng mặt của giá trị null khi chạy dbt test.

### #438. Lệnh nào để thực thi tất cả các dbt model trong dự án?
**Mức độ:** `Mid-level`

Lệnh dbt run thực thi tất cả các model trong dự án theo thứ tự được xác định bởi DAG (đồ thị phụ thuộc). dbt tự động giải quyết các phụ thuộc thông qua các hàm ref() và source(), sau đó thực thi mỗi model theo đúng thứ tự. Có thể nhắm mục tiêu các model cụ thể với dbt run --select tên_model, hoặc toàn bộ thư mục với dbt run --select path.to.folder.

### #439. DAG trong bối cảnh dbt là gì?
**Mức độ:** `Mid-level`

DAG (Directed Acyclic Graph) là đồ thị phụ thuộc được tự động xây dựng bởi dbt từ các hàm ref() và source() được sử dụng trong các model. Mỗi nút đại diện cho một model, source hoặc test, và các cạnh đại diện cho các phụ thuộc. Tính chất không có chu trình đảm bảo không có phụ thuộc vòng. dbt sử dụng đồ thị này để xác định thứ tự thực thi và kích hoạt lựa chọn model có mục tiêu với toán tử + (upstream/downstream).

### #440. Làm thế nào để tài liệu hóa một model và các cột của nó trong dbt?
**Mức độ:** `Mid-level`

Tài liệu trong dbt được thực hiện thông qua các file YAML (schema.yml) liên kết với các model. Thuộc tính description được thêm vào cấp độ model và cho mỗi cột. dbt sau đó tạo một trang tài liệu tương tác thông qua lệnh dbt docs generate theo sau là dbt docs serve. Trang này bao gồm DAG trực quan, mô tả, test được cấu hình và thống kê cột, cung cấp cái nhìn toàn diện về dự án.

### #441. Quy ước đặt tên được khuyến nghị để tổ chức các dbt model thành các lớp là gì?
**Mức độ:** `Mid-level`

Quy ước được khuyến nghị bởi dbt Labs tổ chức các model thành ba lớp: staging (stg_), intermediate (int_) và marts (fct_ cho fact, dim_ cho dimension). Các model staging làm sạch và đổi tên các cột từ các source thô (một model trên mỗi source). Các model intermediate đóng gói logic nghiệp vụ phức tạp. Marts tạo ra các bảng cuối cùng được sử dụng bởi các công cụ BI và các nhà phân tích.

### #442. Một model incremental hoạt động như thế nào trong dbt?
**Mức độ:** `Mid-level`

Một model incremental chỉ xử lý dữ liệu mới kể từ lần chạy cuối, thay vì tạo lại toàn bộ bảng. Nó sử dụng khối điều kiện is_incremental() trong SQL để lọc các hàng đã được xử lý, thường thông qua cột ngày (WHERE updated_at > select max(updated_at) from this). Trong lần chạy đầu tiên, bảng đầy đủ được tạo. Các lần chạy tiếp theo chỉ thêm hoặc cập nhật các hàng mới, giảm đáng kể thời gian và chi phí xử lý.

### #443. Vai trò của file profiles.yml trong dbt là gì?
**Mức độ:** `Mid-level`

File profiles.yml chứa thông tin kết nối đến data warehouse (loại database, dự án, dataset/schema, phương thức xác thực). Nó thường được đặt trong thư mục home của người dùng (~/.dbt/profiles.yml) thay vì trong dự án, để tránh commit credentials vào Git. Mỗi profile có thể định nghĩa nhiều target (dev, prod) cho phép chuyển đổi giữa các môi trường.

### #444. Sự khác biệt giữa dbt run và dbt build là gì?
**Mức độ:** `Mid-level`

dbt run chỉ thực thi các SQL model của dự án. dbt build là một lệnh toàn diện hơn chạy tuần tự seeds (dbt seed), models (dbt run), snapshots (dbt snapshot) và tests (dbt test) theo đúng thứ tự DAG. Với dbt build, các test của một model chạy ngay sau model đó, và nếu một test thất bại, các model phụ thuộc sẽ không được thực thi, bảo vệ chất lượng dữ liệu hạ nguồn.

### #445. Làm thế nào để cấu hình source freshness trong dbt để kiểm tra độ tươi mới của dữ liệu source?
**Mức độ:** `Mid-level`

Source freshness được cấu hình trong file YAML của sources bằng cách thêm thuộc tính loaded_at_field (cột timestamp tải) và freshness với ngưỡng warn_after và error_after (ví dụ: cảnh báo sau 12h, lỗi sau 24h). Lệnh dbt source freshness sau đó kiểm tra xem dữ liệu source đã được cập nhật gần đây hay chưa. Tính năng này rất cần thiết để phát hiện lỗi pipeline ingestion upstream.
