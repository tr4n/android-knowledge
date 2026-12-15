# 19. Mẫu ETL / ELT / ETLT

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#371** (`Senior`) — Sự khác biệt chính giữa ETL và ELT là gì?
- **#372** (`Senior`) — Lợi thế chính của phương pháp ELT so với ETL truyền thống là gì?
- **#373** (`Senior`) — Mẫu ETLT là gì và khi nào nó phù hợp?
- **#374** (`Senior`) — Tính idempotent trong bối cảnh data pipeline là gì?
- **#375** (`Senior`) — Làm thế nào để triển khai tính idempotent khi nạp dữ liệu vào một bảng?
- **#376** (`Senior`) — Sự khác biệt giữa xử lý batch và micro-batch là gì?
- **#377** (`Senior`) — Khi nào nên ưu tiên streaming thời gian thực hơn xử lý batch?
- **#378** (`Senior`) — Dead Letter Queue (DLQ) trong data pipeline là gì?
- **#379** (`Senior`) — Cách xử lý các lỗi biến đổi trong pipeline ELT?
- **#380** (`Senior`) — Data lineage là gì và tại sao nó quan trọng?
- **#381** (`Senior`) — SLA (Service Level Agreement) cho data pipeline là gì?
- **#382** (`Senior`) — Các kiểm tra chất lượng dữ liệu chính (data quality checks) cần triển khai là gì?
- **#383** (`Senior`) — Mẫu "incremental load" là gì và khi nào sử dụng nó?
- **#384** (`Senior`) — Rủi ro chính của mẫu incremental load là gì và làm thế nào để giảm thiểu nó?
- **#385** (`Senior`) — Cách xử lý backfill dữ liệu lịch sử trong pipeline incremental?
- **#386** (`Senior`) — Mẫu "late arriving data" là gì và làm thế nào để xử lý nó?
- **#387** (`Senior`) — Trong trường hợp nào nên ưu tiên full refresh hơn incremental load?
- **#388** (`Senior`) — Semantic exactly-once trong data pipeline là gì?
- **#389** (`Senior`) — Làm thế nào để chọn giữa semantic at-least-once và exactly-once?
- **#390** (`Senior`) — Cách thiết kế pipeline có khả năng phục hồi trước các sự cố của hệ thống nguồn?

---

## Câu hỏi & Câu trả lời nhanh

### #371. Sự khác biệt chính giữa ETL và ELT là gì?
**Mức độ:** `Senior`

Trong ETL (Extract-Transform-Load), dữ liệu được biến đổi trên một server trung gian trước khi được nạp vào đích. Trong ELT (Extract-Load-Transform), dữ liệu thô được nạp trực tiếp vào đích (thường là cloud data warehouse), sau đó được biến đổi trực tiếp trong đó bằng compute power của nó. ELT trở nên phổ biến với các cloud data warehouse như BigQuery, Snowflake hoặc Redshift cung cấp compute power đàn hồi.

### #372. Lợi thế chính của phương pháp ELT so với ETL truyền thống là gì?
**Mức độ:** `Senior`

Phương pháp ELT tận dụng compute power đàn hồi của các cloud data warehouse hiện đại (BigQuery, Snowflake, Redshift). Thay vì duy trì cơ sở hạ tầng biến đổi riêng biệt có thể trở thành điểm nghẽn, các biến đổi sử dụng trực tiếp khả năng scaling của data warehouse. Điều này giảm độ phức tạp vận hành và cho phép xử lý khối lượng dữ liệu lớn hơn nhiều mà không cần cung cấp tài nguyên thủ công.

### #373. Mẫu ETLT là gì và khi nào nó phù hợp?
**Mức độ:** `Senior`

ETLT kết hợp cả hai phương pháp: một biến đổi nhẹ đầu tiên được thực hiện trong quá trình trích xuất (làm sạch, lọc, ẩn danh), sau đó dữ liệu được nạp và các biến đổi phức tạp hơn được áp dụng trong data warehouse. Mẫu này hữu ích khi một số biến đổi phải được thực hiện ở thượng nguồn vì lý do compliance (che giấu dữ liệu nhạy cảm trước khi nạp), giảm khối lượng (lọc sớm) hoặc chuẩn hóa các định dạng nguồn không đồng nhất.

### #374. Tính idempotent trong bối cảnh data pipeline là gì?
**Mức độ:** `Senior`

Tính idempotent đảm bảo rằng chạy một pipeline nhiều lần với cùng dữ liệu đầu vào luôn tạo ra cùng một kết quả cuối cùng, mà không trùng lặp dữ liệu. Điều này rất cần thiết cho độ tin cậy của pipeline vì việc chạy lại là thường xuyên (lỗi, backfill, kiểm thử). Thường được triển khai qua MERGE/UPSERT, DELETE+INSERT, hoặc sử dụng các khóa khử trùng lặp. Không có tính idempotent, việc chạy lại có thể tạo ra các bản sao hoặc không nhất quán dữ liệu.

### #375. Làm thế nào để triển khai tính idempotent khi nạp dữ liệu vào một bảng?
**Mức độ:** `Senior`

Kỹ thuật MERGE (hoặc UPSERT) cho phép chèn các hàng mới và cập nhật các hàng hiện có trong một thao tác nguyên tử duy nhất, dựa trên khóa duy nhất. Một giải pháp thay thế là DELETE+INSERT trong một giao dịch: trước tiên xóa dữ liệu cho khoảng thời gian đã xử lý, sau đó chèn dữ liệu mới. Cả hai phương pháp đều đảm bảo việc chạy lại không tạo ra các bản sao. INSERT APPEND đơn giản không phải là idempotent vì nó tạo ra các bản sao trên mỗi lần chạy.

### #376. Sự khác biệt giữa xử lý batch và micro-batch là gì?
**Mức độ:** `Senior`

Xử lý batch xử lý khối lượng dữ liệu lớn theo khoảng thời gian cố định (ví dụ: một lần mỗi ngày vào nửa đêm). Micro-batch xử lý các batch dữ liệu nhỏ theo khoảng thời gian rất thường xuyên (mỗi vài phút hoặc giây), cung cấp sự cân bằng giữa độ trễ streaming thời gian thực và sự đơn giản của batch. Spark Structured Streaming sử dụng micro-batch theo mặc định. Micro-batch đơn giản hơn để triển khai so với streaming thực sự trong khi cung cấp độ trễ chấp nhận được cho nhiều trường hợp sử dụng.

### #377. Khi nào nên ưu tiên streaming thời gian thực hơn xử lý batch?
**Mức độ:** `Senior`

Streaming thời gian thực phù hợp khi độ trễ là yếu tố quan trọng đối với doanh nghiệp: phát hiện gian lận (quyết định mili giây), giám sát thời gian thực, đề xuất tức thì, cảnh báo vận hành. Batch vẫn phù hợp cho báo cáo phân tích, tổng hợp lịch sử, hoặc khi độ trễ vài giờ là chấp nhận được. Streaming thêm độ phức tạp (quản lý trạng thái, exactly-once, sắp xếp) và chi phí vận hành cao hơn.

### #378. Dead Letter Queue (DLQ) trong data pipeline là gì?
**Mức độ:** `Senior`

Dead Letter Queue là một hàng đợi riêng biệt nơi các tin nhắn/bản ghi không thể xử lý sau nhiều lần thử được gửi đến (định dạng không hợp lệ, lỗi biến đổi, vi phạm ràng buộc). Điều này cho phép pipeline tiếp tục hoạt động mà không bị chặn bởi dữ liệu có vấn đề. Các tin nhắn trong DLQ sau đó có thể được phân tích, sửa và phát lại. Đây là một mẫu cần thiết cho khả năng phục hồi pipeline trong sản xuất.

### #379. Cách xử lý các lỗi biến đổi trong pipeline ELT?
**Mức độ:** `Senior`

Chiến lược được khuyến nghị là nạp tất cả dữ liệu thô vào vùng staging (raw layer), sau đó áp dụng các biến đổi với xử lý lỗi rõ ràng. Các bản ghi thất bại được tách riêng vào một bảng lỗi với thông báo lỗi và ngữ cảnh, trong khi các bản ghi hợp lệ tiếp tục đến các bảng cuối cùng. Phương pháp này bảo tồn tất cả dữ liệu nguồn và cho phép sửa và xử lý lại các lỗi mà không mất dữ liệu.

### #380. Data lineage là gì và tại sao nó quan trọng?
**Mức độ:** `Senior`

Data lineage theo dõi nguồn gốc, các biến đổi và đích đến của dữ liệu trong toàn bộ pipeline. Nó trả lời câu hỏi: dữ liệu này đến từ đâu và được biến đổi như thế nào? Điều này rất quan trọng cho debugging (xác định nơi xảy ra lỗi), tuân thủ quy định (GDPR, kiểm toán), phân tích tác động (bảng nào bị ảnh hưởng nếu tôi sửa đổi mô hình này) và độ tin cậy dữ liệu. Các công cụ như dbt, Marquez hoặc DataHub cung cấp lineage tự động.

### #381. SLA (Service Level Agreement) cho data pipeline là gì?
**Mức độ:** `Senior`

SLA xác định các cam kết về chất lượng dịch vụ của pipeline: độ tươi của dữ liệu (dữ liệu có sẵn trước 8 giờ sáng), tính khả dụng (99.9% uptime), thời gian phản hồi (truy vấn < 5 giây) và tính hoàn chỉnh (100% bản ghi được xử lý). SLA mang tính hợp đồng với người tiêu dùng dữ liệu và phải được giám sát với cảnh báo khi vi phạm. SLO (Service Level Objective) là mục tiêu nội bộ, thường nghiêm ngặt hơn SLA bên ngoài.

### #382. Các kiểm tra chất lượng dữ liệu chính (data quality checks) cần triển khai là gì?
**Mức độ:** `Senior`

Các kiểm tra chất lượng cần thiết bao gồm: tính hoàn chỉnh (không có giá trị NULL không mong muốn), tính duy nhất (không có bản sao trên các khóa), tính hợp lệ (giá trị trong phạm vi chấp nhận được, định dạng đúng), tính nhất quán (các mối quan hệ giữa các bảng được tôn trọng, toàn vẹn tham chiếu) và độ tươi (dữ liệu gần đây tuân thủ SLA). Các thử nghiệm này có thể được triển khai bằng dbt tests, Great Expectations hoặc Soda và nên chạy sau mỗi biến đổi.

### #383. Mẫu "incremental load" là gì và khi nào sử dụng nó?
**Mức độ:** `Senior`

Incremental load chỉ xử lý dữ liệu mới hoặc đã được sửa đổi kể từ lần chạy cuối cùng, được xác định bằng cột ngày (updated_at, created_at) hoặc cơ chế CDC (Change Data Capture). Điều này rất cần thiết đối với các bảng lớn nơi full refresh sẽ quá tốn kém về thời gian và tài nguyên. Incremental load yêu cầu logic merge để xử lý các cập nhật và chèn. Backfill lịch sử cũng phải được xử lý khi cần thiết.

### #384. Rủi ro chính của mẫu incremental load là gì và làm thế nào để giảm thiểu nó?
**Mức độ:** `Senior`

Rủi ro chính là bỏ sót dữ liệu nếu cột watermark (updated_at) không đáng tin cậy hoặc nếu các bản ghi bị sửa đổi hồi tố mà không cập nhật timestamp. Để giảm thiểu: sử dụng CDC (Change Data Capture) ghi nhận tất cả các thay đổi ở cấp cơ sở dữ liệu, triển khai đối chiếu định kỳ (full refresh hàng tuần) và giám sát khoảng cách giữa nguồn và đích bằng row count thường xuyên.

### #385. Cách xử lý backfill dữ liệu lịch sử trong pipeline incremental?
**Mức độ:** `Senior`

Backfill phải được thực hiện theo cách kiểm soát: phân vùng backfill theo các khoảng thời gian (ngày, tuần, tháng) để tránh quá tải hệ thống, chạy trong giờ thấp điểm, tạm thời tắt cảnh báo giám sát và sử dụng cùng logic idempotent như các lần chạy bình thường. Điều quan trọng là xác thực dữ liệu được backfill bằng các kiểm tra chất lượng và ghi lại backfill trong pipeline để có thể truy xuất. Một số orchestrator (Airflow) hỗ trợ backfill nguyên bản với tham số catchup.

### #386. Mẫu "late arriving data" là gì và làm thế nào để xử lý nó?
**Mức độ:** `Senior`

Late arriving data là các bản ghi đến sau khi batch tương ứng với timestamp của chúng đã được xử lý. Ví dụ, một sự kiện ngày 1 tháng 1 đến vào ngày 3 tháng 1 sau khi batch ngày 1 tháng 1 đã đóng. Để xử lý chúng: sử dụng các cửa sổ watermark với độ trễ chấp nhận được (xử lý dữ liệu lên đến 3 ngày trễ), triển khai cơ chế xử lý lại tự động hoặc sử dụng streaming với watermark động và trigger cập nhật.

### #387. Trong trường hợp nào nên ưu tiên full refresh hơn incremental load?
**Mức độ:** `Senior`

Full refresh được ưu tiên khi: bảng nguồn nhỏ (< 1 triệu hàng) và chi phí full refresh không đáng kể, không có cột đáng tin cậy để xác định các thay đổi (không có updated_at), dữ liệu có thể được sửa đổi hoặc xóa hồi tố mà không có dấu vết, logic biến đổi thay đổi thường xuyên yêu cầu tính toán lại hoàn toàn, hoặc cho các bảng tham chiếu (slowly changing dimensions) nơi sự đơn giản quan trọng hơn tối ưu hóa.

### #388. Semantic exactly-once trong data pipeline là gì?
**Mức độ:** `Senior`

Semantic exactly-once đảm bảo rằng mỗi bản ghi được xử lý chính xác một lần, không mất mát hoặc trùng lặp, ngay cả trong trường hợp thất bại và thực thi lại. Đây là mức đảm bảo nghiêm ngặt nhất nhưng cũng khó triển khai nhất. Nó thường dựa vào: tính idempotent của các thao tác, các giao dịch nguyên tử, checkpointing trạng thái và các định danh khử trùng lặp. Trong thực tế, nó thường được xấp xỉ bằng at-least-once + khử trùng lặp phía người tiêu dùng.

### #389. Làm thế nào để chọn giữa semantic at-least-once và exactly-once?
**Mức độ:** `Senior`

At-least-once đơn giản hơn để triển khai và đủ khi: các thao tác là idempotent (upsert), các bản sao có thể được lọc ở hạ lưu, hoặc chi phí của một số bản sao là chấp nhận được. Exactly-once là cần thiết khi: các thao tác có các tác dụng phụ không thể đảo ngược (gửi email, giao dịch tài chính), các bản sao có tác động kinh doanh đáng kể, hoặc các tổng hợp không được tính trùng sự kiện (bộ đếm, tổng). Chi phí phụ của exactly-once (độ trễ, độ phức tạp) phải được biện minh bởi nhu cầu kinh doanh.

### #390. Cách thiết kế pipeline có khả năng phục hồi trước các sự cố của hệ thống nguồn?
**Mức độ:** `Senior`

Một pipeline phục hồi phải: triển khai retry với backoff hàm mũ cho các lỗi tạm thời, sử dụng circuit breaker để tránh làm quá tải một nguồn bị lỗi, lưu trữ trạng thái tiến độ (checkpoint) để tiếp tục sau khi thất bại, lưu trữ dữ liệu thô trong vùng staging trước khi biến đổi để cho phép phát lại, và có cảnh báo được cấu hình với leo thang. Kiến trúc event-driven với queue (Kafka, Pub/Sub) tự nhiên tách rời nguồn và đích, cung cấp khả năng phục hồi cao hơn.
