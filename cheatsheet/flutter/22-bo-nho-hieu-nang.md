# 22. Bộ nhớ & Hiệu năng

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#420** (`Senior`) — Phương thức nào phải được gọi trong dispose() để tránh rò rỉ bộ nhớ với AnimationController?
- **#421** (`Senior`) — Công cụ Flutter DevTools nào cho phép xác định rò rỉ bộ nhớ?
- **#422** (`Senior`) — Làm thế nào để giảm các lần rebuild widget không cần thiết trong Flutter?
- **#423** (`Senior`) — Nguyên nhân chính gây rò rỉ bộ nhớ với StreamController là gì?
- **#424** (`Senior`) — Nên dùng loại Key nào để tối ưu hiệu năng của ListView với các phần tử có thể sắp xếp lại?
- **#425** (`Senior`) — Làm thế nào để thực thi một thao tác tốn kém mà không chặn giao diện người dùng?
- **#426** (`Senior`) — Cách làm nào gây ra rebuild quá mức trong một StatefulWidget?
- **#427** (`Senior`) — Tab DevTools nào hiển thị biểu đồ frame để phát hiện jank?
- **#428** (`Senior`) — Tại sao nên dùng RepaintBoundary bao quanh một widget?
- **#429** (`Senior`) — Làm thế nào để phát hiện một widget đang bị rebuild quá thường xuyên?
- **#430** (`Senior`) — Hạn chế chính của hàm compute() là gì?
- **#431** (`Senior`) — Làm thế nào để tránh rò rỉ bộ nhớ khi dùng TextEditingController?
- **#432** (`Senior`) — Việc tạo các đối tượng trong phương thức build() có tác động gì?
- **#433** (`Senior`) — Nên dùng chiến lược nào để tối ưu việc tải hình ảnh trong một danh sách?
- **#434** (`Senior`) — Tại sao nên tránh GlobalKey trừ khi thực sự cần thiết?
- **#435** (`Senior`) — Sự khác biệt giữa UI thread và Raster thread trong Flutter là gì?
- **#436** (`Senior`) — Garbage collector của Dart hoạt động như thế nào?
- **#437** (`Senior`) — Nên dùng cách tiếp cận nào để hủy đăng ký Stream một cách đúng đắn?
- **#438** (`Senior`) — Làm thế nào để tối ưu hiệu năng của một CustomPainter?
- **#439** (`Senior`) — Nên dùng widget nào để xây dựng các phần tử của một danh sách dài theo yêu cầu?
- **#440** (`Senior`) — Làm thế nào để xác định rò rỉ bộ nhớ gây ra bởi một closure trong callback?
- **#441** (`Senior`) — Nên áp dụng cách làm nào để tối ưu các bản build ở chế độ release?

---

## Câu hỏi & Câu trả lời nhanh

### #420. Phương thức nào phải được gọi trong dispose() để tránh rò rỉ bộ nhớ với AnimationController?
**Mức độ:** `Senior`

Phương thức dispose() của AnimationController giải phóng các tài nguyên liên quan đến controller animation, bao gồm các listener và timer nội bộ. Không có lời gọi này, controller vẫn tiếp tục chạy ngầm ngay cả sau khi widget bị hủy, gây ra rò rỉ bộ nhớ và có thể gây lỗi nếu controller cố cập nhật một widget đã bị xóa.

### #421. Công cụ Flutter DevTools nào cho phép xác định rò rỉ bộ nhớ?
**Mức độ:** `Senior`

Memory Profiler trong Flutter DevTools cung cấp cái nhìn chi tiết về việc sử dụng bộ nhớ của ứng dụng. Nó cho phép chụp snapshot của heap, phân tích các đối tượng trong bộ nhớ, phát hiện các instance không được garbage collector thu hồi và xác định các tham chiếu ngăn cản việc giải phóng bộ nhớ.

### #422. Làm thế nào để giảm các lần rebuild widget không cần thiết trong Flutter?
**Mức độ:** `Senior`

Sử dụng const trước các constructor của widget cho phép framework tái sử dụng cùng một instance thay vì tạo mới ở mỗi lần build. Điều này tránh các lần rebuild không cần thiết vì Flutter nhận ra widget không thay đổi. Các widget const được tạo tại thời điểm biên dịch và được giữ trong bộ nhớ để tái sử dụng.

### #423. Nguyên nhân chính gây rò rỉ bộ nhớ với StreamController là gì?
**Mức độ:** `Senior`

Một StreamController chưa đóng vẫn giữ tham chiếu đến các listener của nó và ngăn garbage collector giải phóng bộ nhớ liên quan. Ngay cả khi widget bị hủy, StreamController vẫn tồn tại nếu close() không được gọi trong dispose(). Điều này cũng có thể gây lỗi nếu stream cố gửi sự kiện đến các listener đã bị hủy.

### #424. Nên dùng loại Key nào để tối ưu hiệu năng của ListView với các phần tử có thể sắp xếp lại?
**Mức độ:** `Senior`

ValueKey lý tưởng để xác định duy nhất từng phần tử của danh sách dựa trên một giá trị ổn định như ID. Khi các phần tử được sắp xếp lại, Flutter sử dụng key để liên kết chính xác State cũ với widget mới, qua đó tránh rebuild phần tử không cần thiết và bảo toàn trạng thái nội bộ của chúng.

### #425. Làm thế nào để thực thi một thao tác tốn kém mà không chặn giao diện người dùng?
**Mức độ:** `Senior`

Hàm compute() của Flutter thực thi một hàm trong một Isolate riêng, cho phép tính toán nặng mà không chặn luồng chính (UI thread). Điều này tránh jank và giữ giao diện mượt ở 60 FPS. Dữ liệu được tự động sao chép giữa các isolate thông qua truyền thông điệp.

### #426. Cách làm nào gây ra rebuild quá mức trong một StatefulWidget?
**Mức độ:** `Senior`

Gọi setState() với phạm vi quá rộng sẽ rebuild toàn bộ widget và tất cả các phần con của nó, kể cả những phần không thay đổi. Cách làm tốt nhất là giới hạn phạm vi của setState() ở mức tối thiểu cần thiết và tách các phần động ra thành các widget riêng để cô lập việc rebuild.

### #427. Tab DevTools nào hiển thị biểu đồ frame để phát hiện jank?
**Mức độ:** `Senior`

Tab Performance trong Flutter DevTools hiển thị timeline của các frame cùng thời gian render. Nó cho phép trực quan hóa khi một frame vượt quá ngân sách 16ms (cho 60 FPS), gây ra jank. Bạn có thể thấy thời gian dành cho UI thread và Raster thread, và xác định các thao tác tốn kém.

### #428. Tại sao nên dùng RepaintBoundary bao quanh một widget?
**Mức độ:** `Senior`

RepaintBoundary cô lập việc repaint của một widget khỏi các widget lân cận bằng cách tạo một layer riêng trong layer tree. Khi widget con thay đổi, chỉ layer của nó được repaint thay vì toàn bộ vùng cha. Điều này đặc biệt hữu ích cho animation hoặc các widget thay đổi thường xuyên mà không ảnh hưởng đến các widget lân cận.

### #429. Làm thế nào để phát hiện một widget đang bị rebuild quá thường xuyên?
**Mức độ:** `Senior`

Widget Rebuild Tracking của DevTools hoặc thêm debugPrint trong phương thức build() cho phép trực quan hóa từng lần rebuild. DevTools hiển thị bộ đếm rebuild cho mỗi widget và có thể làm nổi bật các widget bị rebuild. Điều này giúp xác định các tối ưu cần thiết như tách widget hoặc dùng const.

### #430. Hạn chế chính của hàm compute() là gì?
**Mức độ:** `Senior`

compute() tạo một Isolate mới cho mỗi lần gọi, kéo theo chi phí tạo và giao tiếp đáng kể. Các Isolate không chia sẻ bộ nhớ nên dữ liệu phải được sao chép qua truyền thông điệp. Với các thao tác nhẹ hoặc thường xuyên, chi phí này có thể vượt quá lợi ích của việc song song hóa.

### #431. Làm thế nào để tránh rò rỉ bộ nhớ khi dùng TextEditingController?
**Mức độ:** `Senior`

TextEditingController phải được gọi dispose() trong phương thức dispose() của State vì nó chứa các listener và tài nguyên gốc không được giải phóng tự động. Không có lời gọi này, controller vẫn nằm trong bộ nhớ và có thể gây lỗi nếu TextField liên quan đã bị hủy nhưng controller vẫn cố cập nhật nó.

### #432. Việc tạo các đối tượng trong phương thức build() có tác động gì?
**Mức độ:** `Senior`

Tạo các đối tượng (như callback, InputDecoration hoặc TextStyle) trong build() có nghĩa là chúng được tạo lại ở mỗi lần rebuild, gây áp lực lên garbage collector và cản trở các tối ưu của framework. Các đối tượng hằng số hoặc được lưu trong biến lớp cho phép tái sử dụng giữa các lần build.

### #433. Nên dùng chiến lược nào để tối ưu việc tải hình ảnh trong một danh sách?
**Mức độ:** `Senior`

CachedNetworkImage hoặc tham số cacheWidth/cacheHeight của Image cho phép cache hình ảnh và đổi kích thước chúng trong bộ nhớ. Điều này tránh tải cùng một hình ảnh nhiều lần và giữ hình ảnh độ phân giải cao trong bộ nhớ khi chúng được hiển thị nhỏ. Widget Image cũng có frameBuilder cho việc tải dần.

### #434. Tại sao nên tránh GlobalKey trừ khi thực sự cần thiết?
**Mức độ:** `Senior`

GlobalKey ngăn cản một số tối ưu của framework vì widget liên quan phải giữ tính duy nhất trong cây. Điều này có thể vô hiệu hóa việc tái sử dụng phần tử, tăng mức tiêu thụ bộ nhớ và tạo ra các phụ thuộc toàn cục khó bảo trì. Các lựa chọn thay thế như ValueKey hoặc ObjectKey được ưa chuộng hơn để nhận diện widget trong danh sách.

### #435. Sự khác biệt giữa UI thread và Raster thread trong Flutter là gì?
**Mức độ:** `Senior`

UI thread thực thi mã Dart và xây dựng layer tree (widget, layout, paint), trong khi Raster thread chuyển đổi layer tree này thành pixel thông qua Skia/Impeller. Nếu UI thread chậm, logic ứng dụng bị ảnh hưởng. Nếu Raster thread chậm, việc render đồ họa gây ra jank. DevTools cho phép phân tích cả hai một cách riêng biệt.

### #436. Garbage collector của Dart hoạt động như thế nào?
**Mức độ:** `Senior`

Dart sử dụng garbage collector theo thế hệ với hai không gian: young space cho các đối tượng mới (thu hồi thường xuyên và nhanh) và old space cho các đối tượng sống sót qua nhiều lần thu hồi (thu hồi ít hơn nhưng tốn kém hơn). Chiến lược này được tối ưu cho các ứng dụng UI nơi nhiều đối tượng tạm thời được tạo ra.

### #437. Nên dùng cách tiếp cận nào để hủy đăng ký Stream một cách đúng đắn?
**Mức độ:** `Senior`

Lưu trữ StreamSubscription được trả về bởi listen() và gọi cancel() trong dispose() là phương pháp đúng. Điều này dừng việc nhận sự kiện và giải phóng tài nguyên liên quan. Không hủy, callback vẫn tiếp tục được gọi ngay cả sau khi widget bị hủy, có thể gây lỗi và rò rỉ bộ nhớ.

### #438. Làm thế nào để tối ưu hiệu năng của một CustomPainter?
**Mức độ:** `Senior`

Triển khai shouldRepaint() đúng cách là điều cốt yếu để tránh các lần repaint không cần thiết. Phương thức này chỉ nên trả về true nếu các thuộc tính ảnh hưởng đến việc vẽ đã thay đổi. Sử dụng RepaintBoundary bao quanh CustomPaint và cache các đối tượng Paint tốn kém cũng cải thiện hiệu năng.

### #439. Nên dùng widget nào để xây dựng các phần tử của một danh sách dài theo yêu cầu?
**Mức độ:** `Senior`

ListView.builder chỉ tạo các phần tử khi chúng trở nên hiển thị (lazy loading), khác với ListView vốn xây dựng tất cả các phần con ngay lập tức. Điều này tiết kiệm bộ nhớ và cải thiện hiệu năng cho các danh sách dài vì chỉ các phần tử hiển thị cộng với một bộ đệm được giữ trong bộ nhớ.

### #440. Làm thế nào để xác định rò rỉ bộ nhớ gây ra bởi một closure trong callback?
**Mức độ:** `Senior`

Các closure bắt giữ ngữ cảnh từ vựng của chúng, có thể bao gồm các tham chiếu đến State hoặc BuildContext. Nếu một callback có closure được truyền cho một đối tượng tồn tại lâu (timer, listener toàn cục), nó có thể ngăn State bị thu hồi. Memory Profiler của DevTools giúp xác định các sự giữ lại này bằng cách hiển thị các đường tham chiếu.

### #441. Nên áp dụng cách làm nào để tối ưu các bản build ở chế độ release?
**Mức độ:** `Senior`

Bật tree shaking và minification thông qua flutter build với --release sẽ loại bỏ mã không dùng đến và giảm kích thước bundle. Cờ --split-debug-info tách các ký hiệu debug để giảm kích thước hơn nữa. Phân tích kích thước với --analyze-size giúp xác định các phụ thuộc lớn cần tối ưu.
