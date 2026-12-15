# 24. Apache Beam & Dataflow

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#471** (`Senior`) — PCollection trong Apache Beam là gì?
- **#472** (`Senior`) — Sự khác biệt chính giữa PCollection bounded và unbounded là gì?
- **#473** (`Senior`) — Vai trò của biến đổi ParDo trong Apache Beam là gì?
- **#474** (`Senior`) — Làm thế nào để sử dụng side inputs trong biến đổi ParDo?
- **#475** (`Senior`) — Sự khác biệt giữa GroupByKey và CoGroupByKey trong Apache Beam là gì?
- **#476** (`Senior`) — Fixed window trong Apache Beam là gì?
- **#477** (`Senior`) — Khi nào sử dụng Sliding window thay vì Fixed window?
- **#478** (`Senior`) — Session window trong Apache Beam hoạt động như thế nào?
- **#479** (`Senior`) — Watermark trong ngữ cảnh streaming Apache Beam là gì?
- **#480** (`Senior`) — Vai trò của trigger trong Apache Beam là gì?
- **#481** (`Senior`) — Làm thế nào để xử lý late data trong Apache Beam?
- **#482** (`Senior`) — Dataflow Runner trong Apache Beam là gì?
- **#483** (`Senior`) — Autoscaling của Dataflow hoạt động như thế nào?
- **#484** (`Senior`) — Dataflow Template là gì và có những loại nào?
- **#485** (`Senior`) — Làm thế nào để tối ưu hiệu suất pipeline Dataflow với Combine?
- **#486** (`Senior`) — Làm thế nào để sử dụng side outputs trong biến đổi ParDo?
- **#487** (`Senior`) — Sự khác biệt giữa event time và processing time trong Apache Beam là gì?
- **#488** (`Senior`) — Làm thế nào để đọc dữ liệu từ Pub/Sub trong pipeline Apache Beam?
- **#489** (`Senior`) — Làm thế nào để ghi dữ liệu vào BigQuery từ pipeline Apache Beam?
- **#490** (`Senior`) — Làm thế nào để gỡ lỗi và giám sát một pipeline Dataflow trong production?

---

## Câu hỏi & Câu trả lời nhanh

### #471. PCollection trong Apache Beam là gì?
**Mức độ:** `Senior`

PCollection là trừu tượng dữ liệu chính trong Apache Beam. Nó đại diện cho một tập dữ liệu phân tán, có khả năng không giới hạn, có thể được xử lý song song. Không giống như collection thông thường, PCollection là bất biến, nghĩa là mỗi transform tạo ra một PCollection mới thay vì sửa đổi bản gốc.

### #472. Sự khác biệt chính giữa PCollection bounded và unbounded là gì?
**Mức độ:** `Senior`

Một PCollection bounded có kích thước hữu hạn và đã biết (như một file hoặc bảng), trong khi unbounded đại diện cho một luồng dữ liệu có khả năng vô hạn (như các sự kiện streaming). Sự phân biệt này ảnh hưởng đến cách Beam xử lý dữ liệu: bounded sử dụng xử lý batch cổ điển, trong khi unbounded yêu cầu windowing và trigger để xử lý luồng liên tục.

### #473. Vai trò của biến đổi ParDo trong Apache Beam là gì?
**Mức độ:** `Senior`

ParDo (Parallel Do) là biến đổi linh hoạt nhất trong Apache Beam. Nó áp dụng một hàm do người dùng định nghĩa (DoFn) cho từng phần tử của PCollection theo cách song song. ParDo có thể tạo ra không, một hoặc nhiều phần tử đầu ra cho mỗi phần tử đầu vào, làm cho nó phù hợp cho việc filtering, mapping và flat-mapping.

### #474. Làm thế nào để sử dụng side inputs trong biến đổi ParDo?
**Mức độ:** `Senior`

Side inputs cho phép truyền dữ liệu bổ sung tới một DoFn ngoài phần tử chính. Chúng hữu ích để làm phong phú dữ liệu với thông tin tham chiếu (bảng lookup, cấu hình). Side inputs được vật chất hóa thành các view (singleton, list, map) và có thể truy cập trong phương thức process của DoFn.

### #475. Sự khác biệt giữa GroupByKey và CoGroupByKey trong Apache Beam là gì?
**Mức độ:** `Senior`

GroupByKey nhóm các phần tử từ một PCollection duy nhất theo key, trong khi CoGroupByKey cho phép join nhiều PCollection theo key. CoGroupByKey tương tự như full outer join: nó nhóm các giá trị từ mỗi PCollection theo key chung, cho phép xử lý dữ liệu từ các nguồn khác nhau cùng nhau.

### #476. Fixed window trong Apache Beam là gì?
**Mức độ:** `Senior`

Fixed (hoặc Tumbling) window chia dữ liệu thành các khoảng thời gian không chồng lấn có kích thước cố định. Ví dụ, window 5 phút tạo các nhóm chứa tất cả sự kiện đến trong mỗi khoảng. Fixed window là loại đơn giản nhất và thường được sử dụng cho các tổng hợp định kỳ như báo cáo theo giờ.

### #477. Khi nào sử dụng Sliding window thay vì Fixed window?
**Mức độ:** `Senior`

Sliding window hữu ích khi tính toán các tổng hợp có chồng lấn, như đường trung bình động. Ví dụ, một window 10 phút trượt mỗi 5 phút cho phép xem các xu hướng mượt mà hơn. Mỗi phần tử có thể thuộc về nhiều window, làm tăng khối lượng dữ liệu cần xử lý.

### #478. Session window trong Apache Beam hoạt động như thế nào?
**Mức độ:** `Senior`

Session window nhóm các sự kiện theo key dựa trên hoạt động. Một session kết thúc sau một khoảng cách không hoạt động có thể cấu hình. Nếu sự kiện mới đến trước khoảng cách, chúng được thêm vào session hiện có. Các session có thể hợp nhất nếu các sự kiện đến trễ lấp đầy khoảng cách giữa hai session ban đầu riêng biệt.

### #479. Watermark trong ngữ cảnh streaming Apache Beam là gì?
**Mức độ:** `Senior`

Watermark là một ước tính của hệ thống cho thấy tất cả dữ liệu có event time nhỏ hơn hoặc bằng watermark đáng lẽ đã đến. Nó giúp xác định khi nào một window có thể được coi là hoàn chỉnh. Watermark tiến triển dựa trên timestamp của các sự kiện đã nhận và có thể bị trì hoãn bởi dữ liệu đến trễ.

### #480. Vai trò của trigger trong Apache Beam là gì?
**Mức độ:** `Senior`

Trigger kiểm soát khi nào kết quả window được phát ra. Theo mặc định, Beam phát kết quả khi watermark vượt qua cuối window. Trigger cho phép phát sớm hơn (speculative) để giảm độ trễ, hoặc phát muộn để bao gồm dữ liệu trễ. Chúng có thể dựa trên thời gian, số lượng phần tử hoặc điều kiện tùy chỉnh.

### #481. Làm thế nào để xử lý late data trong Apache Beam?
**Mức độ:** `Senior`

Apache Beam cung cấp nhiều cơ chế để xử lý late data. Allowed lateness định nghĩa hệ thống giữ trạng thái window trong bao lâu sau watermark để chấp nhận late data. Trigger có thể được cấu hình để phát ra kết quả cập nhật. Dữ liệu đến sau allowed lateness được coi là quá trễ và có thể được gửi đến side output.

### #482. Dataflow Runner trong Apache Beam là gì?
**Mức độ:** `Senior`

Dataflow Runner là triển khai của Google Cloud cho công cụ thực thi Beam. Nó chạy pipeline theo cách phân tán, serverless trên hạ tầng GCP. Nó tự động xử lý việc provisioning tài nguyên, autoscaling, load balancing và checkpointing. Đây là một trong những runner chính cùng với DirectRunner (cục bộ), SparkRunner và FlinkRunner.

### #483. Autoscaling của Dataflow hoạt động như thế nào?
**Mức độ:** `Senior`

Dataflow tự động điều chỉnh số lượng worker dựa trên khối lượng công việc. Đối với streaming, nó giám sát backlog và độ trễ để mở rộng theo chiều ngang. Đối với batch, nó có thể sử dụng shuffling động để phân phối lại công việc. Autoscaling có thể được cấu hình với giới hạn worker min/max và các thuật toán cụ thể (THROUGHPUT_BASED, NONE).

### #484. Dataflow Template là gì và có những loại nào?
**Mức độ:** `Senior`

Dataflow Template cho phép đóng gói pipeline để tái sử dụng mà không cần biên dịch lại. Có hai loại: Classic Templates (graph được biên dịch trước, tham số hạn chế) và Flex Templates (container Docker, linh hoạt hơn, tham số động). Flex Templates được khuyến nghị vì chúng cho phép phụ thuộc tùy chỉnh và quản lý phiên bản tốt hơn.

### #485. Làm thế nào để tối ưu hiệu suất pipeline Dataflow với Combine?
**Mức độ:** `Senior`

Combine là một biến đổi được tối ưu hóa cho các tổng hợp kết hợp và giao hoán (sum, count, mean). Không giống như GroupByKey theo sau bởi ParDo, Combine thực hiện các tổng hợp trước cục bộ trên mỗi worker trước shuffle, giảm đáng kể khối lượng dữ liệu được truyền. Triển khai CombineFn với các phương thức create_accumulator, add_input, merge_accumulators và extract_output.

### #486. Làm thế nào để sử dụng side outputs trong biến đổi ParDo?
**Mức độ:** `Senior`

Side outputs cho phép một ParDo tạo ra nhiều PCollection đầu ra. Định nghĩa các tag (TupleTag) cho mỗi đầu ra, sau đó sử dụng output.with_tag() trong DoFn. Điều này hữu ích để tách dữ liệu hợp lệ khỏi lỗi, hoặc định tuyến dữ liệu đến các nhánh pipeline khác nhau dựa trên nội dung của chúng.

### #487. Sự khác biệt giữa event time và processing time trong Apache Beam là gì?
**Mức độ:** `Senior`

Event time là timestamp khi sự kiện thực sự xảy ra (được nhúng trong dữ liệu), trong khi processing time là khi hệ thống xử lý sự kiện. Để có kết quả có thể tái tạo và chính xác, nên sử dụng event time cho windowing, vì nó độc lập với độ trễ xử lý hoặc replay.

### #488. Làm thế nào để đọc dữ liệu từ Pub/Sub trong pipeline Apache Beam?
**Mức độ:** `Senior`

Apache Beam cung cấp ReadFromPubSub để tiêu thụ các tin nhắn Pub/Sub. Chỉ định topic hoặc subscription, và tùy chọn định dạng timestamp và ID tin nhắn. Tin nhắn được chuyển đổi thành PCollection unbounded. Để xử lý, sau đó định nghĩa windowing và trigger phù hợp để xử lý luồng liên tục.

### #489. Làm thế nào để ghi dữ liệu vào BigQuery từ pipeline Apache Beam?
**Mức độ:** `Senior`

Apache Beam cung cấp WriteToBigQuery với nhiều chế độ ghi: WRITE_TRUNCATE (thay thế), WRITE_APPEND (thêm vào), WRITE_EMPTY (thất bại nếu không trống). Chỉ định schema và phương thức chèn (streaming inserts, file loads, hoặc storage write API). Đối với streaming, streaming inserts hoặc storage write API được khuyến nghị cho độ trễ thấp.

### #490. Làm thế nào để gỡ lỗi và giám sát một pipeline Dataflow trong production?
**Mức độ:** `Senior`

Dataflow cung cấp nhiều công cụ giám sát: console GCP với chế độ xem graph và metrics (throughput, latency, backlog), Cloud Logging cho worker logs, Cloud Monitoring cho cảnh báo. Counter và metrics tùy chỉnh cũng có thể được sử dụng trong code Beam. Để gỡ lỗi, job graph giúp xác định các bước chậm hoặc thất bại.
