# 22. PySpark - Xử lý quy mô lớn

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#431** (`Senior`) — Điểm vào chính để tạo một ứng dụng PySpark là gì?
- **#432** (`Senior`) — Sự khác biệt cơ bản giữa RDD và DataFrame trong PySpark là gì?
- **#433** (`Senior`) — Sự khác biệt giữa transformation và action trong PySpark là gì?
- **#434** (`Senior`) — Trong các thao tác sau, thao tác nào là một action của PySpark?
- **#435** (`Senior`) — Làm thế nào để tạo DataFrame từ tệp Parquet trong PySpark?
- **#436** (`Senior`) — Lợi ích chính của việc sử dụng broadcast variable trong PySpark là gì?
- **#437** (`Senior`) — Phương thức nào sử dụng để persist một DataFrame trong bộ nhớ và trên đĩa để tái sử dụng?
- **#438** (`Senior`) — Làm thế nào để thực thi truy vấn SQL trên một DataFrame trong PySpark?
- **#439** (`Senior`) — Tác động của số lượng partition lên hiệu suất của một job Spark là gì?
- **#440** (`Senior`) — Sự khác biệt giữa repartition() và coalesce() để thay đổi số lượng partition là gì?
- **#441** (`Senior`) — Tại sao UDF Python thường kém hiệu suất hơn các hàm native của Spark?
- **#442** (`Senior`) — Làm thế nào để định nghĩa một UDF chuyển đổi cột string thành chữ in hoa?
- **#443** (`Senior`) — Shuffle trong Spark là gì và tại sao nó tốn kém?
- **#444** (`Senior`) — Làm thế nào để tối ưu hóa một join giữa DataFrame lớn và bảng tham chiếu nhỏ?
- **#445** (`Senior`) — Sự khác biệt giữa show() và take() trong PySpark là gì?
- **#446** (`Senior`) — Làm thế nào để tránh vấn đề data skew (mất cân bằng) khi groupBy?
- **#447** (`Senior`) — Vai trò của Catalyst optimizer trong Spark SQL là gì?
- **#448** (`Senior`) — Làm thế nào để ghi một DataFrame được phân vùng theo ngày vào các tệp Parquet?
- **#449** (`Senior`) — Sự khác biệt giữa map() và flatMap() trên một RDD là gì?
- **#450** (`Senior`) — Làm thế nào để debug một job Spark thất bại với OutOfMemoryError trên các executor?

---

## Câu hỏi & Câu trả lời nhanh

### #431. Điểm vào chính để tạo một ứng dụng PySpark là gì?
**Mức độ:** `Senior`

SparkSession là điểm vào thống nhất được giới thiệu trong Spark 2.0. Nó thay thế các SparkContext, SQLContext và HiveContext cũ bằng một đối tượng duy nhất. SparkSession cho phép tạo DataFrame, thực thi truy vấn SQL và cấu hình ứng dụng Spark theo cách tập trung.

### #432. Sự khác biệt cơ bản giữa RDD và DataFrame trong PySpark là gì?
**Mức độ:** `Senior`

DataFrame có schema có cấu trúc với các cột được đặt tên và kiểu hóa, cho phép Spark tối ưu hóa truy vấn thông qua Catalyst. RDD là một collection phân tán không có cấu trúc nơi Spark không biết cấu trúc dữ liệu bên trong, giới hạn các tối ưu hóa có thể.

### #433. Sự khác biệt giữa transformation và action trong PySpark là gì?
**Mức độ:** `Senior`

Transformation được đánh giá theo kiểu lazy và xây dựng một kế hoạch thực thi mà không kích hoạt tính toán. Action kích hoạt việc thực thi thực sự của kế hoạch trên cluster và trả về kết quả cho driver. Sự phân biệt này cho phép Spark tối ưu hóa kế hoạch trước khi thực thi.

### #434. Trong các thao tác sau, thao tác nào là một action của PySpark?
**Mức độ:** `Senior`

collect() là một action lấy tất cả dữ liệu từ DataFrame về driver. Các thao tác filter(), select() và groupBy() là transformation trả về một DataFrame mới mà không kích hoạt thực thi. Lưu ý: collect() trên dataset lớn có thể gây lỗi bộ nhớ trên driver.

### #435. Làm thế nào để tạo DataFrame từ tệp Parquet trong PySpark?
**Mức độ:** `Senior`

Phương thức spark.read.parquet() đọc một tệp Parquet và tự động suy luận schema từ metadata Parquet. Parquet là định dạng được khuyến nghị cho PySpark vì nó là columnar, được nén và bảo toàn schema, tối ưu hóa hiệu suất đọc.

### #436. Lợi ích chính của việc sử dụng broadcast variable trong PySpark là gì?
**Mức độ:** `Senior`

Broadcast variable gửi một bản sao chỉ đọc của dữ liệu đến mỗi worker chỉ một lần, thay vì gửi nó với mỗi task. Điều này giảm đáng kể lưu lượng mạng cho các join với các bảng tham chiếu nhỏ hoặc dữ liệu lookup.

### #437. Phương thức nào sử dụng để persist một DataFrame trong bộ nhớ và trên đĩa để tái sử dụng?
**Mức độ:** `Senior`

Phương thức persist() với StorageLevel.MEMORY_AND_DISK lưu trữ DataFrame trong bộ nhớ và spill xuống đĩa nếu cần. cache() tương đương với persist(StorageLevel.MEMORY_ONLY). Việc persist hữu ích khi một DataFrame được sử dụng nhiều lần trong pipeline để tránh tính toán lại.

### #438. Làm thế nào để thực thi truy vấn SQL trên một DataFrame trong PySpark?
**Mức độ:** `Senior`

Đầu tiên đăng ký DataFrame như một view tạm thời với createOrReplaceTempView(), sau đó thực thi truy vấn với spark.sql(). Cách tiếp cận này cho phép sử dụng cú pháp SQL chuẩn trong khi hưởng lợi từ các tối ưu hóa Catalyst của Spark.

### #439. Tác động của số lượng partition lên hiệu suất của một job Spark là gì?
**Mức độ:** `Senior`

Số lượng partition quyết định mức độ song song. Quá ít partition không tận dụng được cluster vì một số executor không hoạt động. Quá nhiều partition tạo overhead về scheduling và shuffle. Quy tắc chung là 2-4 partition cho mỗi CPU core khả dụng.

### #440. Sự khác biệt giữa repartition() và coalesce() để thay đổi số lượng partition là gì?
**Mức độ:** `Senior`

coalesce() giảm partition mà không cần shuffle hoàn chỉnh bằng cách hợp nhất partition cục bộ, hiệu suất cao hơn. repartition() phân phối lại dữ liệu với shuffle hoàn chỉnh, cho phép tăng hoặc giảm partition với phân phối đồng đều.

### #441. Tại sao UDF Python thường kém hiệu suất hơn các hàm native của Spark?
**Mức độ:** `Senior`

UDF Python yêu cầu serialization dữ liệu giữa JVM và trình thông dịch Python cho mỗi hàng, tạo ra overhead đáng kể. Các hàm native của Spark thực thi trực tiếp trong JVM mà không có chi phí chuyển đổi này. Ưu tiên sử dụng các hàm native hoặc Pandas UDF được vector hóa khi có thể.

### #442. Làm thế nào để định nghĩa một UDF chuyển đổi cột string thành chữ in hoa?
**Mức độ:** `Senior`

Để tạo một UDF, định nghĩa một hàm Python rồi đăng ký nó bằng udf() với kiểu trả về được chỉ định. Decorator @udf với kiểu trả về là một giải pháp thay thế ngắn gọn. Tuy nhiên, đối với thao tác này, hàm native upper() có hiệu suất cao hơn.

### #443. Shuffle trong Spark là gì và tại sao nó tốn kém?
**Mức độ:** `Senior`

Shuffle phân phối lại dữ liệu giữa các partition qua mạng, bao gồm ghi đĩa, truyền mạng và đọc đĩa. Các thao tác như groupBy, join và repartition kích hoạt shuffle. Giảm thiểu shuffle là yếu tố then chốt để tối ưu hóa hiệu suất Spark.

### #444. Làm thế nào để tối ưu hóa một join giữa DataFrame lớn và bảng tham chiếu nhỏ?
**Mức độ:** `Senior`

Sử dụng broadcast join bằng cách phát bảng nhỏ đến tất cả các worker với broadcast(). Spark gửi bảng một lần đến mỗi executor thay vì thực hiện shuffle tốn kém. Ngưỡng mặc định là 10 MB (spark.sql.autoBroadcastJoinThreshold).

### #445. Sự khác biệt giữa show() và take() trong PySpark là gì?
**Mức độ:** `Senior`

show() hiển thị dữ liệu dạng bảng được định dạng trong console và trả về None. take(n) trả về danh sách n đối tượng Row cho driver để xử lý theo chương trình. Cả hai đều là action kích hoạt việc thực thi kế hoạch.

### #446. Làm thế nào để tránh vấn đề data skew (mất cân bằng) khi groupBy?
**Mức độ:** `Senior`

Salting thêm một khóa ngẫu nhiên để phân phối dữ liệu skewed trên nhiều partition, sau đó tổng hợp theo hai bước. Các kỹ thuật khác bao gồm sử dụng broadcast cho join hoặc tăng spark.sql.shuffle.partitions cho các khóa lớn.

### #447. Vai trò của Catalyst optimizer trong Spark SQL là gì?
**Mức độ:** `Senior`

Catalyst phân tích và tối ưu hóa kế hoạch logic của các truy vấn SQL và DataFrame bằng cách áp dụng các quy tắc như predicate pushdown, projection pruning và join reordering. Sau đó tạo kế hoạch vật lý được tối ưu hóa cho việc thực thi. Đây là lợi thế lớn của DataFrame so với RDD.

### #448. Làm thế nào để ghi một DataFrame được phân vùng theo ngày vào các tệp Parquet?
**Mức độ:** `Senior`

Phương thức partitionBy() tạo một cấu trúc thư mục phân cấp dựa trên giá trị các cột được chỉ định. Điều này cho phép Spark chỉ đọc các partition cần thiết trong các truy vấn được lọc (partition pruning), cải thiện hiệu suất đáng kể.

### #449. Sự khác biệt giữa map() và flatMap() trên một RDD là gì?
**Mức độ:** `Senior`

map() áp dụng một hàm cho mỗi phần tử và trả về chính xác một phần tử trên mỗi đầu vào (1:1). flatMap() áp dụng một hàm có thể trả về 0, 1 hoặc nhiều phần tử, sau đó làm phẳng kết quả thành một RDD duy nhất. Hữu ích để tách dòng thành từ chẳng hạn.

### #450. Làm thế nào để debug một job Spark thất bại với OutOfMemoryError trên các executor?
**Mức độ:** `Senior`

Phân tích Spark UI để xác định các stage có task skewed hoặc shuffle lớn. Các giải pháp phổ biến: tăng số lượng partition, sử dụng broadcast cho các bảng nhỏ, tránh collect() trên dataset lớn, hoặc điều chỉnh spark.executor.memory và spark.memory.fraction.
