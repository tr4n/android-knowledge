# 23. Android Performance and Monitoring

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 13
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 13
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#503** (`Senior`) — Android Profiler là gì và 4 module của nó là gì?
- **#504** (`Senior`) — LeakCanary phát hiện và báo cáo rò rỉ bộ nhớ trong Android như thế nào?
- **#505** (`Senior`) — StrictMode trong Android là gì và được sử dụng để làm gì?
- **#506** (`Senior`) — Layout Inspector trong Android Studio là gì và được sử dụng để làm gì?
- **#507** (`Senior`) — Systrace trong Android là gì và được sử dụng để làm gì?
- **#508** (`Senior`) — Làm thế nào để tối ưu hóa việc tải ảnh với Coil hoặc Glide?
- **#509** (`Senior`) — Lazy Loading trong Android là gì và làm thế nào để triển khai hiệu quả?
- **#510** (`Senior`) — ANR (Application Not Responding) trong Android là gì?
- **#511** (`Senior`) — Làm thế nào để tối ưu hóa việc sử dụng pin trong ứng dụng Android?
- **#512** (`Senior`) — Làm thế nào để sử dụng Paging 3 cho hiệu suất tốt hơn?
- **#513** (`Senior`) — Garbage Collection là gì?
- **#514** (`Senior`) — Baseline Profiles cải thiện hiệu suất ứng dụng Android như thế nào?
- **#515** (`Senior`) — Làm thế nào để giảm kích thước APK?

---

## Câu hỏi & Câu trả lời nhanh

### #503. Android Profiler là gì và 4 module của nó là gì?
**Mức độ:** `Senior`

Android Profiler là một công cụ được tích hợp trong Android Studio để phân tích hiệu suất ứng dụng theo thời gian thực. Nó giúp phát hiện các vấn đề về CPU, bộ nhớ, mạng và pin để tối ưu hóa ứng dụng. 4 module của nó là: CPU Profiler (mức sử dụng CPU và dấu vết cuộc gọi), Memory Profiler (theo dõi heap và phân bổ), Network Profiler (yêu cầu mạng và sử dụng băng thông) và Energy Profiler (tiêu thụ pin và wake locks).

### #504. LeakCanary phát hiện và báo cáo rò rỉ bộ nhớ trong Android như thế nào?
**Mức độ:** `Senior`

LeakCanary là một thư viện tự động giám sát các đối tượng được kỳ vọng sẽ được Garbage Collection thu gom (như Activity hoặc Fragment đã bị hủy). Nếu một đối tượng vẫn tồn tại trong bộ nhớ khi không nên, LeakCanary sẽ phát hiện rò rỉ, phân tích chuỗi giữ lại và hiển thị thông báo với các nguyên nhân có thể và stack trace.

### #505. StrictMode trong Android là gì và được sử dụng để làm gì?
**Mức độ:** `Senior`

StrictMode là một công cụ phát hiện dùng để xác định các thực hành xấu có thể chặn luồng chính, như các thao tác đĩa hoặc mạng trên UI thread. Nó thường được bật trong quá trình phát triển với StrictMode.setThreadPolicy() và StrictMode.setVmPolicy(), thường được bọc trong BuildConfig.DEBUG. Khi phát hiện vi phạm, nó có thể ghi log cảnh báo, ném exception hoặc hiển thị cảnh báo để giúp sửa vấn đề trước khi đưa lên production.

### #506. Layout Inspector trong Android Studio là gì và được sử dụng để làm gì?
**Mức độ:** `Senior`

Layout Inspector là một công cụ trong Android Studio cho phép bạn phân tích cấu trúc và giao diện UI của ứng dụng theo thời gian thực. Nó hiển thị toàn bộ phân cấp view (2D hoặc 3D), thuộc tính của mỗi view (kích thước, lề, ràng buộc) và làm nổi bật các vấn đề tiềm ẩn như layout lồng nhau không cần thiết. Đặc biệt hữu ích để debug các vấn đề UI, tối ưu hóa hiệu suất và hiểu thành phần màn hình.

### #507. Systrace trong Android là gì và được sử dụng để làm gì?
**Mức độ:** `Senior`

Systrace là một công cụ profiling hiệu suất do Android cung cấp, ghi lại các sự kiện hệ thống cấp thấp trong một khoảng thời gian ngắn (render frame, Garbage Collection, lập lịch CPU, I/O đĩa, v.v.). Nó tạo ra một báo cáo timeline HTML tương tác giúp xác định các nút thắt cổ chai, phân tích frame drop trên UI và tối ưu hóa hiệu suất tổng thể của ứng dụng.

### #508. Làm thế nào để tối ưu hóa việc tải ảnh với Coil hoặc Glide?
**Mức độ:** `Senior`

Các kỹ thuật tối ưu hóa: 1) Thay đổi kích thước chính xác (resize, scale), 2) Cache (bộ nhớ + đĩa), 3) Ảnh placeholder/error, 4) Định dạng phù hợp (WebP), 5) Lazy loading, 6) Tải trước ngoài màn hình, 7) downsampling cho ảnh lớn.

### #509. Lazy Loading trong Android là gì và làm thế nào để triển khai hiệu quả?
**Mức độ:** `Senior`

Lazy Loading là một kỹ thuật tối ưu hóa chỉ tải dữ liệu khi cần thiết, thường khi người dùng cuộn và tiến gần đến cuối danh sách. Nó giảm sử dụng bộ nhớ, cải thiện hiệu suất và tải dữ liệu dần dần. Trong Android, có thể triển khai với RecyclerView, LazyColumn trong Jetpack Compose hoặc hiệu quả hơn với thư viện Paging 3.

### #510. ANR (Application Not Responding) trong Android là gì?
**Mức độ:** `Senior`

ANR (Application Not Responding) xảy ra khi luồng chính (UI thread) bị chặn quá lâu: hơn 5 giây khi xử lý đầu vào của người dùng, hoặc hơn 10 giây trong BroadcastReceiver. Điều này ngăn ứng dụng phản hồi và kích hoạt hộp thoại ANR. Nguyên nhân phổ biến bao gồm các thao tác chạy lâu trên luồng chính (gọi mạng, I/O đĩa, tính toán nặng). Để tránh, hãy chuyển các tác vụ này sang luồng nền bằng coroutines, WorkManager hoặc các API bất đồng bộ khác.

### #511. Làm thế nào để tối ưu hóa việc sử dụng pin trong ứng dụng Android?
**Mức độ:** `Senior`

Tối ưu hóa pin có nghĩa là hạn chế các tác vụ tiêu tốn năng lượng và thích ứng với các ràng buộc của hệ thống. Các thực hành tốt bao gồm: hạn chế hoặc giải phóng nhanh wake locks, lên lịch tác vụ với WorkManager hoặc JobScheduler, gộp các yêu cầu mạng, giảm thiểu sử dụng GPS, tuân thủ Doze và tránh sử dụng AlarmManager quá thường xuyên.

### #512. Làm thế nào để sử dụng Paging 3 cho hiệu suất tốt hơn?
**Mức độ:** `Senior`

Paging 3 tối ưu hóa hiệu suất bằng cách tải dữ liệu theo từng phần và phản ứng. Sử dụng PagingSource để định nghĩa nguồn, Pager để cấu hình và PagingData để hiển thị kết quả dưới dạng flow, ứng dụng tránh sử dụng bộ nhớ không cần thiết, giảm overhead mạng và cải thiện độ mượt khi cuộn.

### #513. Garbage Collection là gì?
**Mức độ:** `Senior`

Garbage Collection (GC) là một quá trình tự động giải phóng bộ nhớ được sử dụng bởi các đối tượng không còn cần thiết. Mặc dù ngăn ngừa rò rỉ bộ nhớ, nó có thể gây ra các tạm dừng tạm thời trong quá trình thực thi, ảnh hưởng đến độ mượt và có thể gây ra frame drop. Để giảm thiểu tác động này, hãy giảm các phân bổ thường xuyên, tái sử dụng đối tượng và tránh tạo đối tượng trong các vòng lặp quan trọng về hiệu suất.

### #514. Baseline Profiles cải thiện hiệu suất ứng dụng Android như thế nào?
**Mức độ:** `Senior`

Baseline Profiles cho trình biên dịch biết những phần nào của mã nên được biên dịch trước (AOT) trước khi thực thi. Điều này giảm đáng kể thời gian khởi động và cải thiện hiệu suất lần chạy đầu tiên. Chúng thường được tạo bằng thư viện Macrobenchmark và bao gồm trong APK hoặc AAB.

### #515. Làm thế nào để giảm kích thước APK?
**Mức độ:** `Senior`

Các kỹ thuật chính: 1) Bật ProGuard/R8 để thu gọn và làm rối mã, 2) Sử dụng resource shrinking để loại bỏ tài nguyên không sử dụng, 3) Chuyển đổi ảnh sang định dạng WebP, 4) Ưu tiên Vector Drawables thay vì PNG, 5) Xây dựng App Bundle để phân phối tối ưu, 6) Loại bỏ ngôn ngữ không sử dụng với resConfigs, 7) Chỉ bao gồm các ABI cần thiết cho thư viện native.
