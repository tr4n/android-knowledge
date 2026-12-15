# 28. Custom Painting

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#562** (`Senior`) — Nên dùng widget nào để vẽ đồ họa tùy chỉnh trong Flutter?
- **#563** (`Senior`) — Hai phương thức bắt buộc phải triển khai trong một CustomPainter là gì?
- **#564** (`Senior`) — Vai trò của đối tượng Paint trong vẽ tùy chỉnh của Flutter là gì?
- **#565** (`Senior`) — Sự khác biệt giữa PaintingStyle.fill và PaintingStyle.stroke là gì?
- **#566** (`Senior`) — Làm thế nào để vẽ một hình tròn trên Canvas của Flutter?
- **#567** (`Senior`) — Nên dùng phương thức nào để vẽ một hình chữ nhật trên Canvas?
- **#568** (`Senior`) — Làm thế nào để tạo một Path để vẽ các hình phức tạp?
- **#569** (`Senior`) — Tầm quan trọng của phương thức shouldRepaint() đối với hiệu năng là gì?
- **#570** (`Senior`) — Làm thế nào để áp dụng clipping hình chữ nhật trên Canvas?
- **#571** (`Senior`) — Làm thế nào để xoay Canvas quanh một điểm cụ thể?
- **#572** (`Senior`) — Mục đích của các phương thức canvas.save() và canvas.restore() là gì?
- **#573** (`Senior`) — Làm thế nào để vẽ văn bản trên Canvas của Flutter?
- **#574** (`Senior`) — Làm thế nào để vẽ một hình ảnh trên Canvas của Flutter?
- **#575** (`Senior`) — Sự khác biệt giữa thuộc tính foregroundPainter và painter của CustomPaint là gì?
- **#576** (`Senior`) — Làm thế nào để vẽ một đường cong Bézier bậc hai trên một Path?
- **#577** (`Senior`) — Làm thế nào để áp dụng dải màu chuyển tuyến tính cho một Paint?
- **#578** (`Senior`) — Làm thế nào để vẽ một cung tròn trên Canvas?
- **#579** (`Senior`) — Mục đích của thuộc tính blendMode của một đối tượng Paint là gì?
- **#580** (`Senior`) — Làm thế nào để tối ưu một CustomPainter vẽ các phần tử tĩnh?
- **#581** (`Senior`) — Làm thế nào để dùng canvas.scale() để thay đổi kích thước bản vẽ?
- **#582** (`Senior`) — Làm thế nào để dùng hitTest trong một CustomPainter để phát hiện chạm?
- **#583** (`Senior`) — Làm thế nào để kết hợp nhiều layer với canvas.saveLayer() cho các hiệu ứng phức tạp?

---

## Câu hỏi & Câu trả lời nhanh

### #562. Nên dùng widget nào để vẽ đồ họa tùy chỉnh trong Flutter?
**Mức độ:** `Senior`

CustomPaint là widget chuyên dụng để vẽ tùy chỉnh trong Flutter. Nó nhận một CustomPainter làm tham số, chứa logic vẽ thông qua phương thức paint(). Widget này tạo ra một canvas nơi có thể vẽ các hình, văn bản và hình ảnh với toàn quyền kiểm soát từng pixel.

### #563. Hai phương thức bắt buộc phải triển khai trong một CustomPainter là gì?
**Mức độ:** `Senior`

Một CustomPainter phải triển khai paint() để xác định những gì được vẽ trên Canvas, và shouldRepaint() để cho biết widget có cần vẽ lại khi painter thay đổi hay không. shouldRepaint() trả về một boolean và nhận painter cũ làm tham số để so sánh trạng thái.

### #564. Vai trò của đối tượng Paint trong vẽ tùy chỉnh của Flutter là gì?
**Mức độ:** `Senior`

Đối tượng Paint xác định kiểu vẽ: màu sắc, độ dày nét, kiểu tô (fill hoặc stroke), kiểu nối đường, hiệu ứng shader và bộ lọc. Nó hoạt động như một cây cọ có thể cấu hình, quyết định diện mạo của mọi thứ được vẽ trên Canvas.

### #565. Sự khác biệt giữa PaintingStyle.fill và PaintingStyle.stroke là gì?
**Mức độ:** `Senior`

PaintingStyle.fill tô đầy phần bên trong của hình bằng màu của Paint, trong khi PaintingStyle.stroke chỉ vẽ đường viền của hình. Theo mặc định, Paint dùng fill. Để vẽ một hình tròn rỗng chỉ hiển thị đường viền, cần đặt style thành stroke.

### #566. Làm thế nào để vẽ một hình tròn trên Canvas của Flutter?
**Mức độ:** `Senior`

Phương thức canvas.drawCircle() nhận ba tham số: tâm hình tròn (Offset), bán kính (double) và đối tượng Paint xác định kiểu vẽ. Ví dụ, canvas.drawCircle(Offset(100, 100), 50, paint) vẽ một hình tròn bán kính 50 có tâm tại (100, 100).

### #567. Nên dùng phương thức nào để vẽ một hình chữ nhật trên Canvas?
**Mức độ:** `Senior`

canvas.drawRect() nhận một đối tượng Rect và một Paint. Rect có thể được tạo theo nhiều cách: Rect.fromLTWH(left, top, width, height), Rect.fromLTRB(left, top, right, bottom) hoặc Rect.fromCenter(). Đối với hình chữ nhật bo góc, dùng drawRRect() với một RRect.

### #568. Làm thế nào để tạo một Path để vẽ các hình phức tạp?
**Mức độ:** `Senior`

Lớp Path cho phép tạo các hình phức tạp bằng cách kết hợp nhiều thao tác: moveTo() để đặt vị trí con trỏ, lineTo() để vẽ đường thẳng, quadraticBezierTo() và cubicTo() cho các đường cong, close() để đóng đường. Sau đó, canvas.drawPath() vẽ kết quả.

### #569. Tầm quan trọng của phương thức shouldRepaint() đối với hiệu năng là gì?
**Mức độ:** `Senior`

shouldRepaint() được gọi mỗi khi widget rebuild để xác định có nên thực thi lại paint() hay không. Trả về false khi dữ liệu không thay đổi sẽ tránh các lần vẽ lại tốn kém. Cần so sánh các thuộc tính của painter mới với painter cũ để tối ưu hiệu năng.

### #570. Làm thế nào để áp dụng clipping hình chữ nhật trên Canvas?
**Mức độ:** `Senior`

canvas.clipRect() giới hạn các thao tác vẽ sau đó trong vùng được xác định bởi Rect. Bất cứ thứ gì vẽ ngoài vùng này sẽ không hiển thị. Clipping cũng có thể được thực hiện bằng clipPath() cho các hình phức tạp hoặc clipRRect() cho hình chữ nhật bo góc.

### #571. Làm thế nào để xoay Canvas quanh một điểm cụ thể?
**Mức độ:** `Senior`

Để xoay quanh một điểm cụ thể, trước tiên cần dịch chuyển Canvas đến điểm đó bằng canvas.translate(), rồi áp dụng phép xoay bằng canvas.rotate() theo radian, và cuối cùng dịch chuyển ngược lại. Nếu không, phép xoay sẽ diễn ra quanh gốc tọa độ (0,0).

### #572. Mục đích của các phương thức canvas.save() và canvas.restore() là gì?
**Mức độ:** `Senior`

canvas.save() lưu trạng thái hiện tại của Canvas (các phép biến đổi, clipping) vào một ngăn xếp. canvas.restore() khôi phục trạng thái được lưu gần nhất. Điều này cho phép áp dụng các phép biến đổi tạm thời mà không ảnh hưởng đến các nét vẽ sau, rất cần thiết cho các bố cục phức tạp.

### #573. Làm thế nào để vẽ văn bản trên Canvas của Flutter?
**Mức độ:** `Senior`

Việc vẽ văn bản cần một TextPainter được cấu hình với TextSpan và TextDirection. Gọi layout() để tính toán kích thước, rồi paint() với canvas và vị trí. Khác với các hình đơn giản, văn bản cần cấu hình sơ bộ này để render.

### #574. Làm thế nào để vẽ một hình ảnh trên Canvas của Flutter?
**Mức độ:** `Senior`

canvas.drawImage() nhận một đối tượng ui.Image, một Offset đích và một Paint. Hình ảnh phải được tải bất đồng bộ qua ImageProvider hoặc asset. Để thay đổi kích thước, dùng drawImageRect() cho phép xác định các hình chữ nhật nguồn và đích.

### #575. Sự khác biệt giữa thuộc tính foregroundPainter và painter của CustomPaint là gì?
**Mức độ:** `Senior`

Thuộc tính painter vẽ ở nền, trước các widget con của CustomPaint. foregroundPainter vẽ ở tiền cảnh, sau các widget con. Điều này cho phép tạo các hiệu ứng như lớp phủ (overlay) hoặc trang trí xuất hiện phía trên nội dung.

### #576. Làm thế nào để vẽ một đường cong Bézier bậc hai trên một Path?
**Mức độ:** `Senior`

path.quadraticBezierTo(x1, y1, x2, y2) vẽ một đường cong Bézier bậc hai từ điểm hiện tại. (x1, y1) là điểm điều khiển xác định độ cong, và (x2, y2) là điểm cuối. Đối với đường cong bậc ba với hai điểm điều khiển, dùng cubicTo().

### #577. Làm thế nào để áp dụng dải màu chuyển tuyến tính cho một Paint?
**Mức độ:** `Senior`

Đặt paint.shader bằng LinearGradient.createShader() và truyền một Rect làm bounds. LinearGradient nhận một danh sách màu, các stops tùy chọn và các điểm begin/end để xác định hướng. Shader cũng cho phép dải màu chuyển hướng tâm (radial) và các mẫu hình ảnh.

### #578. Làm thế nào để vẽ một cung tròn trên Canvas?
**Mức độ:** `Senior`

canvas.drawArc() nhận một Rect xác định hình chữ nhật bao quanh của hình elip, một góc bắt đầu tính bằng radian, một góc quét tính bằng radian, một boolean useCenter để nối với tâm, và một Paint. Đối với cung 90 độ, góc quét sẽ là pi/2.

### #579. Mục đích của thuộc tính blendMode của một đối tượng Paint là gì?
**Mức độ:** `Senior`

blendMode xác định cách các màu vẽ kết hợp với các màu đã có trên Canvas. BlendMode.srcOver (mặc định) vẽ đè lên trên, multiply nhân các màu, screen làm chúng sáng lên. Điều này cho phép các hiệu ứng hình ảnh như độ trong suốt hoặc tạo mặt nạ (masking).

### #580. Làm thế nào để tối ưu một CustomPainter vẽ các phần tử tĩnh?
**Mức độ:** `Senior`

Đối với các phần tử tĩnh, shouldRepaint() nên trả về false để tránh các lần vẽ lại không cần thiết. Dùng RepaintBoundary bao quanh CustomPaint để cô lập widget khỏi các lần rebuild của widget cha. Các đối tượng Paint có thể được tạo một lần và tái sử dụng thay vì tạo lại mỗi lần gọi paint().

### #581. Làm thế nào để dùng canvas.scale() để thay đổi kích thước bản vẽ?
**Mức độ:** `Senior`

canvas.scale(sx, sy) áp dụng phép biến đổi tỷ lệ cho các thao tác vẽ sau đó. sx là hệ số ngang, sy là hệ số dọc. Hệ số 2.0 nhân đôi kích thước, 0.5 giảm một nửa. Việc tỷ lệ được áp dụng từ gốc tọa độ; kết hợp với translate() để dùng điểm pivot khác.

### #582. Làm thế nào để dùng hitTest trong một CustomPainter để phát hiện chạm?
**Mức độ:** `Senior`

Ghi đè hitTest(Offset position) trong CustomPainter để xác định các vùng phản hồi chạm. Phương thức này trả về true nếu vị trí nằm trong một vùng tương tác. Theo mặc định, hitTest trả về null, ủy thác quyết định cho hành vi tiêu chuẩn của widget cha.

### #583. Làm thế nào để kết hợp nhiều layer với canvas.saveLayer() cho các hiệu ứng phức tạp?
**Mức độ:** `Senior`

canvas.saveLayer() tạo một layer vẽ độc lập mới với bounds tùy chọn và một Paint cho các hiệu ứng. Các thao tác vẽ áp dụng cho layer này. Gọi canvas.restore() sẽ hợp nhất layer với canvas chính, áp dụng các hiệu ứng Paint như độ mờ đục hoặc blendMode.
