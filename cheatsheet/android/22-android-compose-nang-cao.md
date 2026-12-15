# 22. Android Compose Nâng cao

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 17
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 17
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#486** (`Senior`) — Cách tạo Custom Layout trong Compose?
- **#487** (`Senior`) — SubcomposeLayout là gì?
- **#488** (`Senior`) — 3 giai đoạn của vòng đời Compose là gì?
- **#489** (`Senior`) — derivedStateOf dùng để làm gì?
- **#490** (`Senior`) — Cách tối ưu hóa recomposition trong Compose?
- **#491** (`Senior`) — CompositionLocal là gì?
- **#492** (`Senior`) — Cách phát hiện cử chỉ?
- **#493** (`Senior`) — Animatable là gì?
- **#494** (`Senior`) — AnimatedVisibility hoạt động như thế nào trong Jetpack Compose?
- **#495** (`Senior`) — Cách sử dụng Paging 3 với Jetpack Compose?
- **#496** (`Senior`) — @Stable và @Immutable annotation dùng để làm gì trong Compose?
- **#497** (`Senior`) — Các phương pháp tốt nhất để tối ưu hóa hiệu suất LazyColumn là gì?
- **#498** (`Senior`) — Sự khác biệt trong cách sử dụng giữa staticCompositionLocalOf và compositionLocalOf là gì?
- **#499** (`Senior`) — SideEffect dùng để làm gì?
- **#500** (`Senior`) — Intrinsic measurements dùng để làm gì trong Custom Layout của Compose?
- **#501** (`Senior`) — Sự khác biệt giữa AnimatedContent và AnimatedVisibility trong Compose là gì?
- **#502** (`Senior`) — Cách vẽ các hình dạng phức tạp bằng Canvas và Path?

---

## Câu hỏi & Câu trả lời nhanh

### #486. Cách tạo Custom Layout trong Compose?
**Mức độ:** `Senior`

Sử dụng hàm Layout { measurables, constraints -> }. Nó cho phép đo các phần tử con bằng measurables.forEach { it.measure(constraints) }, sau đó đặt chúng bằng layout(width, height) { placeables.forEach { it.place(x, y) } }.

### #487. SubcomposeLayout là gì?
**Mức độ:** `Senior`

SubcomposeLayout cho phép tạo các phần tử con một cách động dựa trên ràng buộc hoặc phép đo của các phần tử con khác. Hữu ích cho các layout mà kích thước của một phần tử phụ thuộc vào phần tử khác (ví dụ: đo header trước khi tạo body).

### #488. 3 giai đoạn của vòng đời Compose là gì?
**Mức độ:** `Senior`

3 giai đoạn là: 1) Composition (tạo cây UI, thực thi @Composable), 2) Layout (đo lường và đặt vị trí các phần tử), 3) Drawing (vẽ lên màn hình). Hiểu các giai đoạn này giúp tối ưu hóa hiệu suất.

### #489. derivedStateOf dùng để làm gì?
**Mức độ:** `Senior`

derivedStateOf cho phép tạo một trạng thái phái sinh dựa trên các trạng thái khác. Nó chỉ cập nhật khi các trạng thái nguồn thay đổi, tránh các recomposition không cần thiết và cải thiện hiệu suất. Ví dụ: val isScrollingUp = remember { derivedStateOf { scrollState.value < previousScroll } }.

### #490. Cách tối ưu hóa recomposition trong Compose?
**Mức độ:** `Senior`

Một số kỹ thuật: 1) Dùng remember để tránh tính toán lại, 2) derivedStateOf cho trạng thái phái sinh, 3) Đưa trạng thái xuống dưới (chỉ hoist khi cần), 4) Dùng key() cho danh sách, 5) Đánh dấu data class bằng @Stable/@Immutable, 6) Tránh lambda được tạo mỗi lần recomposition.

### #491. CompositionLocal là gì?
**Mức độ:** `Senior`

CompositionLocal cho phép truyền dữ liệu ngầm qua cây composition mà không cần tham số rõ ràng. Ví dụ: LocalContext, LocalConfiguration. Tạo bằng compositionLocalOf {} hoặc staticCompositionLocalOf {}.

### #492. Cách phát hiện cử chỉ?
**Mức độ:** `Senior`

Modifier.pointerInput(key) { detectTapGestures { }, detectDragGestures { }, detectTransformGestures { } } phát hiện tap, drag, transform (pinch, rotate). Tham số key khởi động lại coroutine nếu thay đổi.

### #493. Animatable là gì?
**Mức độ:** `Senior`

Animatable cho phép tạo hoạt ảnh mệnh lệnh được điều khiển bằng coroutine. Hữu ích cho các hoạt ảnh phức tạp, chuỗi hoặc có thể ngắt. Ví dụ: val offset = remember { Animatable(0f) }; LaunchedEffect { offset.animateTo(100f) }.

### #494. AnimatedVisibility hoạt động như thế nào trong Jetpack Compose?
**Mức độ:** `Senior`

AnimatedVisibility tạo hoạt ảnh cho sự xuất hiện và biến mất của một composable dựa trên điều kiện boolean. Bạn có thể tùy chỉnh chuyển tiếp bằng hoạt ảnh vào (fadeIn, slideIn, expandIn) và hoạt ảnh ra (fadeOut, slideOut, shrinkOut). Khi visibility là false, composable bị xóa khỏi composition tree.

### #495. Cách sử dụng Paging 3 với Jetpack Compose?
**Mức độ:** `Senior`

Để tích hợp Paging 3 vào Compose, chuyển đổi Flow<PagingData> thành LazyPagingItems bằng collectAsLazyPagingItems(). Sau đó sử dụng trong LazyColumn với items(count) để hiển thị dữ liệu. Nên xử lý loadState cho trạng thái tải và lỗi.

### #496. @Stable và @Immutable annotation dùng để làm gì trong Compose?
**Mức độ:** `Senior`

@Immutable chỉ ra rằng một đối tượng không bao giờ thay đổi sau khi tạo (tất cả thuộc tính là hằng). @Stable nghĩa là nếu thuộc tính thay đổi, Compose sẽ được thông báo và chỉ các recomposition cần thiết mới xảy ra. Các annotation này giúp trình biên dịch tối ưu hóa recomposition bằng cách bỏ qua composable có tham số không đổi.

### #497. Các phương pháp tốt nhất để tối ưu hóa hiệu suất LazyColumn là gì?
**Mức độ:** `Senior`

Để tối ưu LazyColumn: 1) Cung cấp key() duy nhất cho mỗi item để cải thiện tái sử dụng, 2) Tránh tính toán nặng trong item bằng remember, 3) Dùng contentType để tái sử dụng view tương tự, 4) Ưu tiên items(list) hơn itemsIndexed nếu không cần index, 5) Giảm thiểu hoặc tránh nested scrolling.

### #498. Sự khác biệt trong cách sử dụng giữa staticCompositionLocalOf và compositionLocalOf là gì?
**Mức độ:** `Senior`

staticCompositionLocalOf chỉ recompose các composable đọc trực tiếp giá trị khi nó thay đổi. compositionLocalOf recompose toàn bộ cây con dưới CompositionLocalProvider. Dùng static cho giá trị ổn định, hiếm khi thay đổi (như Context hoặc theme), và compositionLocalOf cho dữ liệu thay đổi thường xuyên.

### #499. SideEffect dùng để làm gì?
**Mức độ:** `Senior`

SideEffect chạy mã sau mỗi lần recomposition thành công. Được dùng để gửi thông tin từ thế giới Compose sang mã bên ngoài (analytics, log, callback, v.v.). Khác với LaunchedEffect, nó không thể suspend và chạy ở mỗi lần recomposition.

### #500. Intrinsic measurements dùng để làm gì trong Custom Layout của Compose?
**Mức độ:** `Senior`

Intrinsic measurements cho phép xác định kích thước tối thiểu hoặc tối đa mà composable có thể có trước layout cuối cùng. Hữu ích khi kích thước của phần tử con ảnh hưởng đến các phần tử khác (ví dụ: căn chỉnh chiều cao cột). Triển khai minIntrinsicWidth/Height và maxIntrinsicWidth/Height.

### #501. Sự khác biệt giữa AnimatedContent và AnimatedVisibility trong Compose là gì?
**Mức độ:** `Senior`

AnimatedVisibility tạo hoạt ảnh cho sự xuất hiện hoặc biến mất của composable (visible ↔ invisible). AnimatedContent tạo hoạt ảnh cho chuyển tiếp giữa các nội dung khác nhau dựa trên key (ví dụ: thay đổi trạng thái). Cũng có thể tạo hoạt ảnh thay đổi kích thước với SizeTransform.

### #502. Cách vẽ các hình dạng phức tạp bằng Canvas và Path?
**Mức độ:** `Senior`

Đầu tiên tạo Path: dùng moveTo(x, y) để đặt điểm bắt đầu, lineTo/quadraticBezierTo/cubicTo để vẽ đoạn thẳng hoặc đường cong, và addOval/addRoundRect để thêm hình. Path.Op có thể kết hợp các path (union, intersect). Cuối cùng dùng drawPath(path, paint) để vẽ lên Canvas.
