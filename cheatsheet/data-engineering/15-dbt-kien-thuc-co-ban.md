# 15. dbt - Kiến thức cơ bản

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#291** (`Mid-level`) — dbt (data build tool) là gì?
- **#292** (`Mid-level`) — Cấu trúc cơ bản của một dự án dbt là gì?
- **#293** (`Mid-level`) — Vai trò của tệp profiles.yml trong dbt là gì?
- **#294** (`Mid-level`) — Model trong dbt là gì?
- **#295** (`Mid-level`) — Vai trò của hàm ref() trong dbt là gì?
- **#296** (`Mid-level`) — Sự khác biệt giữa ref() và source() trong dbt là gì?
- **#297** (`Mid-level`) — Ba materializations chính trong dbt là gì?
- **#298** (`Mid-level`) — Khi nào sử dụng incremental materialization thay vì table?
- **#299** (`Mid-level`) — Vai trò của tệp schema.yml trong dbt là gì?
- **#300** (`Mid-level`) — Bốn tests chung được tích hợp sẵn trong dbt là gì?
- **#301** (`Mid-level`) — Seed trong dbt là gì?
- **#302** (`Mid-level`) — dbt tạo tài liệu dự án như thế nào?
- **#303** (`Mid-level`) — Quy ước đặt tên được khuyến nghị để tổ chức các dbt models theo lớp là gì?
- **#304** (`Mid-level`) — Làm thế nào để cấu hình materialization của một model trong dbt?
- **#305** (`Mid-level`) — Sử dụng lệnh nào để chỉ chạy một model cụ thể và các phụ thuộc upstream của nó?
- **#306** (`Mid-level`) — Macro is_incremental() hoạt động như thế nào trong một incremental model?
- **#307** (`Mid-level`) — Sự khác biệt giữa dbt Core và dbt Cloud là gì?
- **#308** (`Mid-level`) — Làm thế nào để khai báo và sử dụng source trong dbt?
- **#309** (`Mid-level`) — Vai trò của lệnh dbt compile là gì?
- **#310** (`Mid-level`) — Làm thế nào để cấu hình kiểm tra freshness trên một dbt source?

---

## Câu hỏi & Câu trả lời nhanh

### #291. dbt (data build tool) là gì?
**Mức độ:** `Mid-level`

dbt là một công cụ biến đổi dữ liệu cho phép viết các biến đổi bằng SQL và thực thi chúng trong data warehouse. Nó áp dụng các nguyên tắc kỹ thuật phần mềm (quản lý phiên bản, tests, tài liệu) vào công việc biến đổi dữ liệu. dbt không xử lý việc trích xuất hoặc tải (E và L của ELT), chỉ thực hiện biến đổi.

### #292. Cấu trúc cơ bản của một dự án dbt là gì?
**Mức độ:** `Mid-level`

Một dự án dbt chứa tệp dbt_project.yml ở thư mục gốc xác định cấu hình dự án. Các thư mục chính là models (chứa các tệp SQL), tests cho các tests tùy chỉnh, macros cho Jinja macros, seeds cho các tệp CSV, và snapshots cho việc chụp dữ liệu lịch sử. Tệp profiles.yml (thường nằm ngoài dự án) xác định các kết nối tới warehouse.

### #293. Vai trò của tệp profiles.yml trong dbt là gì?
**Mức độ:** `Mid-level`

Tệp profiles.yml chứa thông tin kết nối tới các data warehouse (BigQuery, Snowflake, Redshift, PostgreSQL, v.v.). Nó thường được lưu trữ trong thư mục ~/.dbt/ chứ không phải trong dự án để tránh versioning các credentials nhạy cảm. Mỗi profile có thể có nhiều target (dev, prod) cho phép chuyển đổi dễ dàng giữa các môi trường.

### #294. Model trong dbt là gì?
**Mức độ:** `Mid-level`

Một dbt model là một tệp SQL chứa câu lệnh SELECT định nghĩa một biến đổi. Khi được thực thi với dbt run, SELECT này được materialized trong data warehouse dưới dạng table hoặc view tùy thuộc vào cấu hình. Models có thể tham chiếu các models khác thông qua hàm ref(), tạo ra DAG (directed acyclic graph) của các phụ thuộc.

### #295. Vai trò của hàm ref() trong dbt là gì?
**Mức độ:** `Mid-level`

Hàm ref() cho phép tham chiếu một dbt model khác trong truy vấn SQL. Nó tự động tạo phụ thuộc giữa các models, cho phép dbt xây dựng DAG và thực thi các models theo thứ tự đúng. ref() cũng xử lý việc giải quyết tên schema dựa trên môi trường (dev/prod), giúp mã có thể di chuyển giữa các môi trường.

### #296. Sự khác biệt giữa ref() và source() trong dbt là gì?
**Mức độ:** `Mid-level`

ref() tham chiếu các dbt models (bảng được tạo bởi dbt), trong khi source() tham chiếu các bảng thô bên ngoài đã tồn tại trong warehouse (dữ liệu được tải bởi Fivetran, Airbyte, v.v.). Sources được khai báo trong tệp schema.yml với schema và bảng của chúng. Sử dụng source() cho phép ghi tài liệu sources, kiểm tra freshness của chúng và tập trung cấu hình.

### #297. Ba materializations chính trong dbt là gì?
**Mức độ:** `Mid-level`

Ba materializations chính là: view (tạo SQL view, được tính lại trên mỗi truy vấn), table (tạo bảng vật lý, được tạo lại hoàn toàn trên mỗi run), và incremental (chỉ thêm hoặc cập nhật dữ liệu mới). Lựa chọn phụ thuộc vào kích thước dữ liệu và tần suất truy cập. Ephemeral cũng tồn tại (CTE, không có bảng được tạo).

### #298. Khi nào sử dụng incremental materialization thay vì table?
**Mức độ:** `Mid-level`

Incremental materialization được khuyến nghị cho các bảng lớn nơi việc tạo lại toàn bộ bảng sẽ tốn kém hoặc tốn thời gian. Nó yêu cầu xác định logic để nhận diện các hàng mới (thông qua is_incremental() và bộ lọc trên cột ngày tháng chẳng hạn). Đánh đổi là độ phức tạp tăng và rủi ro drift nếu logic incremental có lỗi.

### #299. Vai trò của tệp schema.yml trong dbt là gì?
**Mức độ:** `Mid-level`

Tệp schema.yml (hoặc bất kỳ tệp .yml nào trong thư mục models) được sử dụng để ghi tài liệu models và các cột của chúng, khai báo sources bên ngoài và cấu hình tests. Nó định nghĩa các mô tả cho tài liệu được tự động tạo, các tests chung (unique, not_null, accepted_values, relationships) và metadata của sources. Có thể có nhiều tệp YAML trong một dự án.

### #300. Bốn tests chung được tích hợp sẵn trong dbt là gì?
**Mức độ:** `Mid-level`

Bốn tests chung gốc của dbt là: unique (xác minh tính duy nhất của giá trị), not_null (xác minh không có giá trị NULL), accepted_values (xác minh giá trị nằm trong danh sách được định nghĩa) và relationships (xác minh tính toàn vẹn tham chiếu tới bảng khác). Các tests này được khai báo trong schema.yml và thực thi qua dbt test.

### #301. Seed trong dbt là gì?
**Mức độ:** `Mid-level`

Một dbt seed là một tệp CSV được lưu trữ trong thư mục seeds của dự án. Lệnh dbt seed tải các tệp CSV này trực tiếp vào data warehouse dưới dạng các bảng. Seeds hữu ích cho các bảng tham chiếu nhỏ (ánh xạ mã, danh sách quốc gia, cấu hình) ít thay đổi và được versioning cùng với mã. Đối với dữ liệu lớn, hãy sử dụng công cụ ingestion thay thế.

### #302. dbt tạo tài liệu dự án như thế nào?
**Mức độ:** `Mid-level`

dbt tạo tài liệu thông qua hai lệnh: dbt docs generate tạo một catalog JSON chứa metadata của tất cả models, sources, tests và mô tả của chúng (từ schema.yml). Sau đó dbt docs serve khởi chạy một máy chủ web cục bộ để trực quan hóa tài liệu này, bao gồm lineage graph tương tác hiển thị các phụ thuộc giữa models.

### #303. Quy ước đặt tên được khuyến nghị để tổ chức các dbt models theo lớp là gì?
**Mức độ:** `Mid-level`

Quy ước được khuyến nghị tổ chức models thành ba lớp: staging (stg_) chứa các models 1:1 với sources, thực hiện đổi tên và gõ kiểu. Intermediate (int_) chứa các biến đổi trung gian và phép nối. Marts (fct_ cho facts, dim_ cho dimensions) chứa các bảng cuối định hướng nghiệp vụ. Cấu trúc này tạo điều kiện cho việc bảo trì và hiểu DAG.

### #304. Làm thế nào để cấu hình materialization của một model trong dbt?
**Mức độ:** `Mid-level`

Materialization có thể được cấu hình ở nhiều cấp độ: trong dbt_project.yml cho toàn bộ thư mục (được khuyến nghị cho quy ước toàn cục), hoặc trong chính model thông qua khối config ở đầu tệp SQL. Cấu hình model được ưu tiên hơn cấu hình dự án. schema.yml cũng có thể được sử dụng, nhưng ít phổ biến hơn cho materialization.

### #305. Sử dụng lệnh nào để chỉ chạy một model cụ thể và các phụ thuộc upstream của nó?
**Mức độ:** `Mid-level`

Lệnh dbt run --select +model_name thực thi model được chỉ định và tất cả tổ tiên của nó (phụ thuộc upstream). Dấu + trước tên chỉ ra phụ thuộc upstream. Dấu + sau (model_name+) chỉ ra phụ thuộc downstream. Có thể kết hợp cả hai (+model_name+) để thực thi toàn bộ chuỗi. Lựa chọn này rất quan trọng cho phát triển và debug có mục tiêu.

### #306. Macro is_incremental() hoạt động như thế nào trong một incremental model?
**Mức độ:** `Mid-level`

Macro is_incremental() chỉ trả về true trong khi chạy incremental (khi bảng đích đã tồn tại và flag --full-refresh không được sử dụng). Nó cho phép điều kiện hóa bộ lọc WHERE để chỉ chọn dữ liệu mới trong các lần chạy incremental, đồng thời cho phép full refresh ban đầu hoặc theo yêu cầu để tải tất cả dữ liệu.

### #307. Sự khác biệt giữa dbt Core và dbt Cloud là gì?
**Mức độ:** `Mid-level`

dbt Core là công cụ dòng lệnh mã nguồn mở thực thi các biến đổi. dbt Cloud là một nền tảng SaaS bổ sung giao diện web, lập lịch job, quản lý môi trường, CI/CD tích hợp, cảnh báo và cộng tác nhóm. dbt Core miễn phí, dbt Cloud có các tier miễn phí và trả phí với các tính năng bổ sung.

### #308. Làm thế nào để khai báo và sử dụng source trong dbt?
**Mức độ:** `Mid-level`

Sources được khai báo trong tệp YAML (thường là schema.yml hoặc sources.yml) với khối sources, chỉ định tên, schema cơ sở dữ liệu và các bảng. Sau đó, trong các models SQL, hàm source('source_name', 'table_name') được sử dụng để tham chiếu các bảng này. Điều này cho phép ghi tài liệu sources, kiểm tra freshness của chúng và tập trung cấu hình.

### #309. Vai trò của lệnh dbt compile là gì?
**Mức độ:** `Mid-level`

Lệnh dbt compile chuyển đổi các tệp SQL chứa Jinja thành SQL thuần túy mà không thực thi các truy vấn trong warehouse. Các tệp đã biên dịch được tạo trong thư mục target/compiled. Lệnh này hữu ích cho việc debug Jinja macros, xác minh SQL đã tạo trước khi thực thi và hiểu cách dbt giải quyết các tham chiếu ref() và source().

### #310. Làm thế nào để cấu hình kiểm tra freshness trên một dbt source?
**Mức độ:** `Mid-level`

Kiểm tra freshness được cấu hình trong tệp YAML của sources với khối freshness, chỉ định warn_after và error_after với các khoảng thời gian (ví dụ: 24 hours). Cột loaded_at_field chứa timestamp tải cũng phải được chỉ định. Lệnh dbt source freshness sau đó xác minh rằng dữ liệu không quá cũ theo các ngưỡng này.
