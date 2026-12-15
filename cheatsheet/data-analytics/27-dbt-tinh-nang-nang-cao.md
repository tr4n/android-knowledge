# 27. dbt - Tính năng nâng cao

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#526** (`Senior`) — Sự khác biệt giữa macro và model trong dbt là gì?
- **#527** (`Senior`) — Làm thế nào để khai báo macro tùy chỉnh trong dbt?
- **#528** (`Senior`) — Lợi ích chính của incremental models trong dbt là gì?
- **#529** (`Senior`) — Cấu hình nào cần thiết để định nghĩa một incremental model trong dbt?
- **#530** (`Senior`) — Mục đích của chiến lược merge trong incremental model của dbt là gì?
- **#531** (`Senior`) — Vai trò của snapshots trong dbt là gì?
- **#532** (`Senior`) — Sử dụng chiến lược snapshot nào khi bảng nguồn không có cột updated_at?
- **#533** (`Senior`) — Làm thế nào để cài đặt và sử dụng một package dbt bên ngoài?
- **#534** (`Senior`) — Package dbt nào thường được sử dụng để tạo các test chất lượng dữ liệu nâng cao?
- **#535** (`Senior`) — Pre-hook và post-hook được sử dụng để làm gì trong dbt?
- **#536** (`Senior`) — Làm thế nào để tạo một custom test trong dbt?
- **#537** (`Senior`) — Sự khác biệt giữa singular test và generic test trong dbt là gì?
- **#538** (`Senior`) — Làm thế nào để sử dụng biến môi trường trong dự án dbt?
- **#539** (`Senior`) — Lợi thế chính của dbt Cloud so với dbt Core là gì?
- **#540** (`Senior`) — Làm thế nào để cấu hình một job CI/CD cho dbt trong một pipeline GitHub Actions?
- **#541** (`Senior`) — Lệnh nào chỉ chạy các model đã sửa đổi và các model phụ thuộc của chúng?
- **#542** (`Senior`) — Làm thế nào để định nghĩa biến toàn cục có thể tái sử dụng trong dự án dbt?
- **#543** (`Senior`) — Mục đích của hàm generate_surrogate_key từ dbt_utils là gì?
- **#544** (`Senior`) — Làm thế nào để điều phối thực thi dbt với Airflow?
- **#545** (`Senior`) — Phương pháp tốt nhất để quản lý nhiều môi trường (dev, staging, prod) trong dbt là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #526. Sự khác biệt giữa macro và model trong dbt là gì?
**Mức độ:** `Senior`

Macro là một khối mã Jinja có thể tái sử dụng tạo ra SQL động, trong khi model là một file SQL tạo ra bảng hoặc view trong data warehouse. Macro giúp phân tách mã lặp lại và tạo các hàm tùy chỉnh, trong khi model định nghĩa cấu trúc của dữ liệu đã chuyển đổi.

### #527. Làm thế nào để khai báo macro tùy chỉnh trong dbt?
**Mức độ:** `Senior`

Macro dbt được khai báo trong file .sql trong thư mục macros/ bằng cách sử dụng các tag Jinja macro và endmacro. Tên macro được định nghĩa trong tag macro, và có thể nhận tham số. Macro sau đó có thể được gọi trong các model bằng cú pháp dấu ngoặc nhọn kép của Jinja.

### #528. Lợi ích chính của incremental models trong dbt là gì?
**Mức độ:** `Senior`

Incremental models cho phép xử lý chỉ dữ liệu mới hoặc đã sửa đổi kể từ lần chạy cuối, thay vì xây dựng lại toàn bộ bảng. Điều này giảm đáng kể thời gian thực thi và chi phí compute cho các bảng lớn, đồng thời giữ dữ liệu được cập nhật.

### #529. Cấu hình nào cần thiết để định nghĩa một incremental model trong dbt?
**Mức độ:** `Senior`

Để tạo incremental model, đặt materialized='incremental' trong config của model và sử dụng khối is_incremental() để lọc dữ liệu cần xử lý. Khối điều kiện này phân biệt giữa lần chạy đầu tiên (full refresh) và các lần chạy incremental tiếp theo.

### #530. Mục đích của chiến lược merge trong incremental model của dbt là gì?
**Mức độ:** `Senior`

Chiến lược merge cập nhật các dòng hiện có và chèn các dòng mới trong một thao tác duy nhất, dựa trên khóa duy nhất. Nó hữu ích khi dữ liệu nguồn có thể được sửa đổi sau khi chèn ban đầu. Nó sử dụng câu lệnh SQL MERGE (hoặc tương đương tùy thuộc vào warehouse).

### #531. Vai trò của snapshots trong dbt là gì?
**Mức độ:** `Senior`

Snapshots của dbt nắm bắt lịch sử thay đổi của bảng nguồn bằng cách triển khai Slowly Changing Dimensions (SCD Type 2). Chúng ghi lại các phiên bản kế tiếp của bản ghi với các cột tính hợp lệ (dbt_valid_from, dbt_valid_to), cho phép tái tạo trạng thái dữ liệu tại bất kỳ thời điểm nào.

### #532. Sử dụng chiến lược snapshot nào khi bảng nguồn không có cột updated_at?
**Mức độ:** `Senior`

Chiến lược check so sánh giá trị của các cột được chỉ định giữa các lần chạy để phát hiện thay đổi, mà không cần cột ngày sửa đổi. Hữu ích khi nguồn không cung cấp timestamp cập nhật, nhưng có thể tốn nhiều tài nguyên hơn vì nó so sánh giá trị trong mỗi lần chạy.

### #533. Làm thế nào để cài đặt và sử dụng một package dbt bên ngoài?
**Mức độ:** `Senior`

Để sử dụng package dbt, khai báo nó trong file packages.yml ở thư mục gốc của dự án với nguồn của nó (dbt Hub, Git, hoặc cục bộ), sau đó chạy dbt deps để cài đặt. Các macro và test của package sau đó có sẵn trong dự án thông qua namespace của chúng.

### #534. Package dbt nào thường được sử dụng để tạo các test chất lượng dữ liệu nâng cao?
**Mức độ:** `Senior`

Package dbt_utils là một trong những package phổ biến nhất và cung cấp các macro và test có thể tái sử dụng cho chất lượng dữ liệu: test mối quan hệ, biểu thức, so sánh cột, tạo surrogate key, và nhiều hơn nữa. Nó được duy trì bởi dbt Labs và được coi là thiết yếu trong hầu hết các dự án.

### #535. Pre-hook và post-hook được sử dụng để làm gì trong dbt?
**Mức độ:** `Senior`

Pre-hook và post-hook cho phép thực thi các lệnh SQL trước hoặc sau khi materialization của model. Chúng hữu ích cho các thao tác như cấp quyền, tạo index, ghi metadata, hoặc chạy stored procedure. Chúng được cấu hình trong config của model hoặc ở cấp dự án.

### #536. Làm thế nào để tạo một custom test trong dbt?
**Mức độ:** `Senior`

Một custom test được tạo bằng cách định nghĩa một macro trong thư mục macros/ hoặc tests/ trả về các dòng thất bại. Macro phải trả về một SELECT của các bản ghi không vượt qua test. Nếu truy vấn trả về các dòng, test thất bại. Test sau đó có thể được áp dụng trong file schema.yml.

### #537. Sự khác biệt giữa singular test và generic test trong dbt là gì?
**Mức độ:** `Senior`

Singular test là một truy vấn SQL cụ thể cho một trường hợp sử dụng, được lưu trữ trong thư mục tests/. Generic test là một macro có thể tham số hóa và tái sử dụng (như unique, not_null) có thể được áp dụng cho nhiều cột thông qua schema.yml. Generic tests ưu tiên tái sử dụng, singular tests cho phép xác thực phức tạp một lần.

### #538. Làm thế nào để sử dụng biến môi trường trong dự án dbt?
**Mức độ:** `Senior`

Biến môi trường có thể truy cập trong dbt thông qua hàm Jinja env_var(). Chúng hữu ích để lưu trữ thông tin nhạy cảm như credentials hoặc các cấu hình cụ thể cho môi trường. Một giá trị mặc định có thể được đặt làm tham số thứ hai nếu biến không tồn tại.

### #539. Lợi thế chính của dbt Cloud so với dbt Core là gì?
**Mức độ:** `Senior`

dbt Cloud cung cấp giao diện web hoàn chỉnh với scheduling tích hợp, IDE trực tuyến, quản lý môi trường, CI/CD tự động và tài liệu được lưu trữ. Nó đơn giản hóa việc điều phối và cộng tác nhóm mà không cần thiết lập cơ sở hạ tầng, không giống như dbt Core cần các công cụ bên ngoài cho các tính năng này.

### #540. Làm thế nào để cấu hình một job CI/CD cho dbt trong một pipeline GitHub Actions?
**Mức độ:** `Senior`

Một pipeline CI/CD dbt điển hình cài đặt dbt, cấu hình credentials qua GitHub secrets, chạy dbt deps cho các package, sau đó dbt build hoặc dbt run + dbt test. Tài liệu cũng có thể được tạo bằng dbt docs generate. Sử dụng profiles.yml với các biến môi trường bảo mật credentials.

### #541. Lệnh nào chỉ chạy các model đã sửa đổi và các model phụ thuộc của chúng?
**Mức độ:** `Senior`

Lệnh dbt build --select state:modified+ sử dụng so sánh state để xác định các model được sửa đổi từ lần chạy cuối và cũng thực thi các model phụ thuộc của chúng (+ chỉ ra downstream). Điều này tối ưu hóa thời gian CI bằng cách chỉ xây dựng lại những gì cần thiết.

### #542. Làm thế nào để định nghĩa biến toàn cục có thể tái sử dụng trong dự án dbt?
**Mức độ:** `Senior`

Biến toàn cục được định nghĩa trong phần vars của file dbt_project.yml. Chúng có thể truy cập trong các model và macro thông qua hàm var(). Chúng cũng có thể được ghi đè qua dòng lệnh với --vars. Điều này tập trung các cấu hình như ngày bắt đầu, schema mục tiêu, hoặc feature flags.

### #543. Mục đích của hàm generate_surrogate_key từ dbt_utils là gì?
**Mức độ:** `Senior`

Hàm generate_surrogate_key tạo một khóa hash duy nhất từ một hoặc nhiều cột, hữu ích để tạo các khóa chính ổn định trong các bảng fact hoặc dimension. Nó đảm bảo tính duy nhất và khả năng tái tạo của khóa mà không phụ thuộc vào auto-increment, tạo điều kiện cho việc join và versioning.

### #544. Làm thế nào để điều phối thực thi dbt với Airflow?
**Mức độ:** `Senior`

Tích hợp dbt-Airflow sử dụng các operator dành riêng như BashOperator để gọi dbt CLI, hoặc package dbt-airflow cung cấp các operator gốc. DbtCloudRunJobOperator cũng có thể kích hoạt các job dbt Cloud. Điều này tích hợp dbt vào các DAG lớn hơn với các bước ingestion hoặc ML khác.

### #545. Phương pháp tốt nhất để quản lý nhiều môi trường (dev, staging, prod) trong dbt là gì?
**Mức độ:** `Senior`

Quản lý đa môi trường trong dbt dựa vào các target trong profiles.yml, mỗi target trỏ đến một schema hoặc database khác nhau. Các biến và hàm target.name điều chỉnh hành vi. dbt Cloud đơn giản hóa điều này với các môi trường có thể cấu hình và credentials được tách biệt theo từng môi trường.
