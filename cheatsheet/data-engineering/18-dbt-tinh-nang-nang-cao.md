# 18. dbt - Tính năng nâng cao

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#351** (`Senior`) — Trong dbt, mục đích chính của macro Jinja là gì?
- **#352** (`Senior`) — Làm thế nào để định nghĩa một macro dbt có thể tái sử dụng trong một file?
- **#353** (`Senior`) — Sự khác biệt giữa chiến lược 'timestamp' và 'check' cho dbt snapshots là gì?
- **#354** (`Senior`) — Những cột nào được dbt tự động thêm khi tạo snapshot?
- **#355** (`Senior`) — Làm thế nào để cấu hình một model incremental với chiến lược 'merge' trong dbt?
- **#356** (`Senior`) — Mục đích của biến {{ this }} trong một model incremental dbt là gì?
- **#357** (`Senior`) — Làm thế nào để tạo một test chung tùy chỉnh (custom generic test) trong dbt?
- **#358** (`Senior`) — Sự khác biệt giữa pre-hook và post-hook trong dbt là gì?
- **#359** (`Senior`) — Làm thế nào để cài đặt và sử dụng một package dbt từ dbt Hub?
- **#360** (`Senior`) — 'Slim CI' trong dbt là gì và cách kích hoạt nó như thế nào?
- **#361** (`Senior`) — 'Exposure' trong dbt là gì và nó được sử dụng để làm gì?
- **#362** (`Senior`) — Hàm is_incremental() hoạt động như thế nào trong một model dbt?
- **#363** (`Senior`) — Mục đích của package dbt-utils là gì và nó chứa những macro phổ biến nào?
- **#364** (`Senior`) — Làm thế nào để xử lý hard deletes trong dbt snapshots?
- **#365** (`Senior`) — Sự khác biệt giữa dbt Cloud và dbt Core là gì?
- **#366** (`Senior`) — Làm thế nào để truy cập biến môi trường trong macro hoặc model dbt?
- **#367** (`Senior`) — Vai trò của tệp manifest.json được tạo bởi dbt là gì?
- **#368** (`Senior`) — Làm thế nào để định nghĩa các cột cụ thể cần cập nhật với chiến lược merge incremental?
- **#369** (`Senior`) — Làm thế nào để phát sinh lỗi biên dịch tùy chỉnh trong macro dbt?
- **#370** (`Senior`) — Sử dụng selector nào để chạy một model và tất cả các phụ thuộc xuôi dòng (downstream)?

---

## Câu hỏi & Câu trả lời nhanh

### #351. Trong dbt, mục đích chính của macro Jinja là gì?
**Mức độ:** `Senior`

Macro Jinja cho phép tái sử dụng mã trên nhiều model dbt. Chúng hoạt động như các hàm nhận tham số và trả về mã SQL được tạo động. Điều này tránh trùng lặp mã và giúp dễ bảo trì các phép biến đổi phức tạp trong toàn bộ dự án.

### #352. Làm thế nào để định nghĩa một macro dbt có thể tái sử dụng trong một file?
**Mức độ:** `Senior`

Một macro dbt được định nghĩa bằng cú pháp macro/endmacro của Jinja trong tệp .sql trong thư mục macros. Tên macro được chỉ định sau từ khóa macro, theo sau là các tham số trong dấu ngoặc đơn. Macro này sau đó có thể được gọi từ bất kỳ model nào trong dự án.

### #353. Sự khác biệt giữa chiến lược 'timestamp' và 'check' cho dbt snapshots là gì?
**Mức độ:** `Senior`

Chiến lược timestamp so sánh cột ngày cập nhật (updated_at) để phát hiện thay đổi, hiệu suất cao hơn vì chỉ so sánh một cột. Chiến lược check so sánh các giá trị của các cột được chỉ định (check_cols) để phát hiện bất kỳ thay đổi nào, hữu ích khi không có cột timestamp đáng tin cậy.

### #354. Những cột nào được dbt tự động thêm khi tạo snapshot?
**Mức độ:** `Senior`

dbt tự động thêm bốn cột metadata vào snapshots: dbt_scd_id (định danh phiên bản duy nhất), dbt_updated_at (timestamp khi phát hiện thay đổi), dbt_valid_from (bắt đầu hiệu lực) và dbt_valid_to (kết thúc hiệu lực, null nếu đang hoạt động). Các cột này cho phép theo dõi lịch sử thay đổi đầy đủ.

### #355. Làm thế nào để cấu hình một model incremental với chiến lược 'merge' trong dbt?
**Mức độ:** `Senior`

Chiến lược merge yêu cầu chỉ định materialized='incremental', incremental_strategy='merge' và một unique_key trong khối config. unique_key cho phép dbt xác định các hàng hiện có để cập nhật thay vì chèn các bản sao. Chiến lược này thực hiện SQL MERGE (upsert) trên dữ liệu.

### #356. Mục đích của biến {{ this }} trong một model incremental dbt là gì?
**Mức độ:** `Senior`

Biến {{ this }} tham chiếu đến bảng đích của model incremental hiện tại trong data warehouse. Nó được sử dụng trong mệnh đề WHERE với is_incremental() để lọc dữ liệu mới so với dữ liệu hiện có, ví dụ để chọn chỉ các hàng có ngày lớn hơn giá trị tối đa hiện có.

### #357. Làm thế nào để tạo một test chung tùy chỉnh (custom generic test) trong dbt?
**Mức độ:** `Senior`

Một test chung tùy chỉnh được tạo dưới dạng macro trong thư mục tests/generic hoặc macros, với tên bắt đầu bằng test_. Macro nhận model và cột làm tham số và phải trả về truy vấn SQL trả về các hàng thất bại. Nếu truy vấn không trả về gì, test sẽ pass.

### #358. Sự khác biệt giữa pre-hook và post-hook trong dbt là gì?
**Mức độ:** `Senior`

Pre-hooks thực thi trước khi model được tạo/cập nhật, hữu ích để chuẩn bị môi trường (grants, truncate). Post-hooks thực thi sau, hữu ích cho các hành động dọn dẹp, tạo index hoặc cập nhật metadata. Cả hai đều chấp nhận câu lệnh SQL hoặc gọi macro.

### #359. Làm thế nào để cài đặt và sử dụng một package dbt từ dbt Hub?
**Mức độ:** `Senior`

Để sử dụng một package dbt, trước tiên thêm nó vào tệp packages.yml với tên và phiên bản, sau đó chạy dbt deps để tải xuống các phụ thuộc. Các macro và test của package sau đó có sẵn trên toàn bộ dự án. Các package phổ biến bao gồm dbt-utils, dbt-expectations và audit-helper.

### #360. 'Slim CI' trong dbt là gì và cách kích hoạt nó như thế nào?
**Mức độ:** `Senior`

Slim CI cho phép chạy chỉ các model đã sửa đổi và các phụ thuộc của chúng bằng cách so sánh mã hiện tại với trạng thái tham chiếu (production). Nó sử dụng selector state:modified+ với các flag --defer và --state trỏ đến artifacts production (manifest.json). Điều này tăng tốc đáng kể các pipeline CI.

### #361. 'Exposure' trong dbt là gì và nó được sử dụng để làm gì?
**Mức độ:** `Senior`

Một exposure định nghĩa các sử dụng downstream của dữ liệu dbt như dashboards, ứng dụng hoặc báo cáo. Nó tài liệu hóa ai sử dụng các model, giúp hiểu tác động của các thay đổi và xác định các bên liên quan. Exposures được định nghĩa trong các tệp YAML của dự án.

### #362. Hàm is_incremental() hoạt động như thế nào trong một model dbt?
**Mức độ:** `Senior`

is_incremental() chỉ trả về True khi ba điều kiện được đáp ứng: model được cấu hình là incremental, bảng đích đã tồn tại và flag --full-refresh không được sử dụng. Điều này cho phép viết logic có điều kiện để xử lý các lần chạy đầy đủ và incremental khác nhau.

### #363. Mục đích của package dbt-utils là gì và nó chứa những macro phổ biến nào?
**Mức độ:** `Senior`

dbt-utils là một package chính thức chứa các macro có thể tái sử dụng cho các tác vụ thông thường. Nó bao gồm các macro như surrogate_key (tạo khóa), date_spine (tạo chuỗi ngày), pivot/unpivot (chuyển đổi dữ liệu), get_column_values và union_relations. Các macro này tránh việc viết lại các mẫu mã tiêu chuẩn.

### #364. Làm thế nào để xử lý hard deletes trong dbt snapshots?
**Mức độ:** `Senior`

Bắt đầu từ dbt v1.9, tùy chọn hard_deletes thay thế invalidate_hard_deletes. Nó chấp nhận ba giá trị: 'ignore' (mặc định, không hành động), 'invalidate' (đặt dbt_valid_to thành ngày hiện tại) và 'new_record' (tạo hàng mới với dbt_is_deleted=true). Điều này cho phép theo dõi các xóa trong lịch sử.

### #365. Sự khác biệt giữa dbt Cloud và dbt Core là gì?
**Mức độ:** `Senior`

dbt Core là công cụ dòng lệnh mã nguồn mở cho các phép biến đổi. dbt Cloud là nền tảng SaaS bổ sung giao diện web, trình lập lịch tích hợp, quản lý môi trường, phiên bản, logs tập trung và các tính năng cộng tác như CI/CD tự động và thông báo.

### #366. Làm thế nào để truy cập biến môi trường trong macro hoặc model dbt?
**Mức độ:** `Senior`

Hàm env_var() cho phép truy cập các biến môi trường trong dbt. Nó chấp nhận tên biến và tùy chọn giá trị mặc định. Điều này hữu ích cho secrets (token API), cấu hình theo môi trường hoặc tham số động mà không cần hardcode trong mã.

### #367. Vai trò của tệp manifest.json được tạo bởi dbt là gì?
**Mức độ:** `Senior`

manifest.json là artifact được tạo trong mỗi lần chạy dbt chứa biểu diễn đầy đủ của dự án: models, sources, tests, macros, phụ thuộc và cấu hình. Nó cần thiết cho Slim CI (so sánh trạng thái), tài liệu, lineage và tích hợp với các công cụ bên ngoài.

### #368. Làm thế nào để định nghĩa các cột cụ thể cần cập nhật với chiến lược merge incremental?
**Mức độ:** `Senior`

Tùy chọn merge_update_columns trong khối config cho phép chỉ định chính xác cột nào cần cập nhật trong quá trình merge. Nếu không có tùy chọn này, tất cả các cột sẽ được cập nhật. Điều này hữu ích để bảo tồn một số cột (như created_at) hoặc tối ưu hiệu suất bằng cách giới hạn ghi.

### #369. Làm thế nào để phát sinh lỗi biên dịch tùy chỉnh trong macro dbt?
**Mức độ:** `Senior`

Hàm exceptions.raise_compiler_error() cho phép phát sinh lỗi tùy chỉnh trong quá trình biên dịch dbt. Điều này hữu ích để xác thực đầu vào, thực thi quy ước đặt tên hoặc kiểm tra điều kiện tiên quyết. Lỗi dừng biên dịch và hiển thị thông báo được chỉ định.

### #370. Sử dụng selector nào để chạy một model và tất cả các phụ thuộc xuôi dòng (downstream)?
**Mức độ:** `Senior`

Hậu tố + sau tên model chọn model và tất cả các phụ thuộc xuôi dòng (các model phụ thuộc vào nó). Ví dụ, dbt run -s stg_orders+ chạy stg_orders và tất cả các model downstream. Tiền tố + chọn các tổ tiên. Kết hợp +model+ chọn cả tổ tiên và con cháu.
