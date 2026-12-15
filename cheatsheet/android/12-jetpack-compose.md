# 12. Jetpack Compose

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 28
- **Phân bố mức độ:** Junior: 0 | Mid-level: 28 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#290** (`Mid-level`) — Jetpack Compose là gì?
- **#291** (`Mid-level`) — Hàm Composable là gì?
- **#292** (`Mid-level`) — 'remember' dùng để làm gì trong Jetpack Compose?
- **#293** (`Mid-level`) — Sự khác biệt giữa 'remember' và 'rememberSaveable' là gì?
- **#294** (`Mid-level`) — State trong Compose là gì?
- **#295** (`Mid-level`) — Recomposition trong Compose là gì?
- **#296** (`Mid-level`) — Modifier trong Jetpack Compose là gì?
- **#297** (`Mid-level`) — Làm thế nào để tạo layout dọc trong Compose?
- **#298** (`Mid-level`) — Sự khác biệt giữa Column/Row và LazyColumn/LazyRow là gì?
- **#299** (`Mid-level`) — Box trong Jetpack Compose dùng để làm gì?
- **#300** (`Mid-level`) — Làm thế nào để hiển thị văn bản trong Compose?
- **#301** (`Mid-level`) — Làm thế nào để tạo nút có thể nhấp trong Compose?
- **#302** (`Mid-level`) — Scaffold trong Jetpack Compose là gì?
- **#303** (`Mid-level`) — Làm thế nào để xử lý nhập văn bản trong Compose?
- **#304** (`Mid-level`) — Làm thế nào để điều hướng giữa các màn hình trong Compose?
- **#305** (`Mid-level`) — LaunchedEffect dùng để làm gì trong Jetpack Compose?
- **#306** (`Mid-level`) — Sự khác biệt giữa LaunchedEffect và DisposableEffect là gì?
- **#307** (`Mid-level`) — Làm thế nào để áp dụng theme Material trong Compose?
- **#308** (`Mid-level`) — Làm thế nào để hiển thị hình ảnh trong Compose?
- **#309** (`Mid-level`) — State hoisting trong Jetpack Compose là gì?
- **#310** (`Mid-level`) — Làm thế nào để tạo danh sách các mục trong Compose?
- **#311** (`Mid-level`) — Làm thế nào để áp dụng padding trong Jetpack Compose?
- **#312** (`Mid-level`) — Modifier.fillMaxSize() làm gì?
- **#313** (`Mid-level`) — Làm thế nào để căn giữa nội dung trong Compose?
- **#314** (`Mid-level`) — Làm thế nào để xử lý click trên Composable tùy chỉnh?
- **#315** (`Mid-level`) — Làm thế nào để quan sát LiveData trong Composable?
- **#316** (`Mid-level`) — Làm thế nào để thu thập Flow trong Composable?
- **#317** (`Mid-level`) — Tại sao truyền key cho remember trong Compose?

---

## Câu hỏi & Câu trả lời nhanh

### #290. Jetpack Compose là gì?
**Mức độ:** `Mid-level`

Jetpack Compose là bộ công cụ hiện đại của Google để xây dựng UI Android native theo cách khai báo. Nó đơn giản hóa và tăng tốc phát triển UI bằng Kotlin. Compose đang dần thay thế XML Views truyền thống.

### #291. Hàm Composable là gì?
**Mức độ:** `Mid-level`

Hàm Composable là hàm được đánh dấu bằng @Composable, mô tả một phần của UI. Nó chỉ có thể được gọi từ các Composable khác. Compose gọi các hàm này để xây dựng và cập nhật UI.

### #292. 'remember' dùng để làm gì trong Jetpack Compose?
**Mức độ:** `Mid-level`

Hàm remember cho phép giữ lại một giá trị giữa các lần recomposition của Composable. Không có nó, các biến cục bộ sẽ bị reset mỗi lần recomposition. Nó giữ giá trị trong bộ nhớ chừng nào Composable còn trong composition.

### #293. Sự khác biệt giữa 'remember' và 'rememberSaveable' là gì?
**Mức độ:** `Mid-level`

remember giữ giá trị trong suốt quá trình composition nhưng mất khi thay đổi cấu hình (xoay màn hình). rememberSaveable dùng cơ chế tương tự onSaveInstanceState và tồn tại qua thay đổi cấu hình và process death.

### #294. State trong Compose là gì?
**Mức độ:** `Mid-level`

State<T> là kiểu có thể quan sát, tự động kích hoạt recomposition khi giá trị thay đổi. MutableState<T> cho phép sửa đổi giá trị. Tạo State bằng mutableStateOf() hoặc remember { mutableStateOf() }.

### #295. Recomposition trong Compose là gì?
**Mức độ:** `Mid-level`

Recomposition là quá trình Compose thực thi lại các hàm Composable khi dữ liệu (State) thay đổi. Compose thông minh và chỉ recompose các phần UI đã thay đổi, không phải toàn bộ cây.

### #296. Modifier trong Jetpack Compose là gì?
**Mức độ:** `Mid-level`

Modifier được dùng để làm phong phú, tạo kiểu hoặc biến đổi Composable: kích thước, padding, căn chỉnh, xử lý click, màu nền, v.v. Chúng được kết nối thành chuỗi bằng fluent API. Thứ tự Modifier quan trọng vì chúng được áp dụng tuần tự.

### #297. Làm thế nào để tạo layout dọc trong Compose?
**Mức độ:** `Mid-level`

Dùng Column { } để sắp xếp các phần tử con theo chiều dọc. Có thể thêm modifier cho khoảng cách (verticalArrangement), căn chỉnh (horizontalAlignment) và các thuộc tính khác. Tương đương với LinearLayout dọc.

### #298. Sự khác biệt giữa Column/Row và LazyColumn/LazyRow là gì?
**Mức độ:** `Mid-level`

Composable Column và Row render tất cả các phần tử con cùng một lúc, có thể gây vấn đề hiệu suất với danh sách dài. LazyColumn và LazyRow chỉ compose các mục hiển thị trên màn hình (lazy loading), tương tự RecyclerView. Chúng được thiết kế cho tập dữ liệu lớn.

### #299. Box trong Jetpack Compose dùng để làm gì?
**Mức độ:** `Mid-level`

Composable Box xếp chồng các phần tử con lên nhau, tương tự FrameLayout truyền thống. Hữu ích để chồng lớp các phần tử hoặc căn giữa nội dung. Căn chỉnh của các phần tử con có thể được kiểm soát bằng tham số contentAlignment.

### #300. Làm thế nào để hiển thị văn bản trong Compose?
**Mức độ:** `Mid-level`

Dùng Text("nội dung") hoặc Text(text = "nội dung"). Có thể tùy chỉnh với fontSize, fontWeight, color, textAlign, maxLines, overflow, v.v. Text là tương đương của TextView.

### #301. Làm thế nào để tạo nút có thể nhấp trong Compose?
**Mức độ:** `Mid-level`

Dùng Button(onClick = { /* hành động */ }) { Text("Nhãn") }. Nội dung nút được định nghĩa trong lambda cuối. Cũng có thể dùng Modifier.clickable() trên bất kỳ Composable nào để làm cho nó có thể nhấp.

### #302. Scaffold trong Jetpack Compose là gì?
**Mức độ:** `Mid-level`

Composable Scaffold cung cấp cấu trúc layout theo nguyên tắc Material Design. Nó quản lý các phần tử UI chuẩn như TopAppBar, BottomNavigation, FloatingActionButton, Drawer, v.v. Tự động xử lý việc định vị và padding cho các thành phần này.

### #303. Làm thế nào để xử lý nhập văn bản trong Compose?
**Mức độ:** `Mid-level`

Dùng TextField(value, onValueChange) với State. Mẫu: val text = remember { mutableStateOf("") }; TextField(value = text.value, onValueChange = { text.value = it }). TextField là tương đương của EditText.

### #304. Làm thế nào để điều hướng giữa các màn hình trong Compose?
**Mức độ:** `Mid-level`

Dùng Navigation Compose với NavHost và NavController. Tạo NavController bằng rememberNavController(), định nghĩa các đích đến bằng composable() trong NavHost và điều hướng bằng navController.navigate("route").

### #305. LaunchedEffect dùng để làm gì trong Jetpack Compose?
**Mức độ:** `Mid-level`

LaunchedEffect là một composable side-effect khởi chạy coroutine gắn liền với vòng đời của Composable. Nó chạy khi Composable vào composition và bị hủy rồi khởi chạy lại nếu một trong các key thay đổi. Thường dùng cho các tác vụ bất đồng bộ như gọi API hay animation.

### #306. Sự khác biệt giữa LaunchedEffect và DisposableEffect là gì?
**Mức độ:** `Mid-level`

LaunchedEffect được dùng để khởi chạy các hiệu ứng bất đồng bộ bằng coroutine khi Composable vào composition. DisposableEffect thì dành cho các hiệu ứng cần dọn dẹp khi Composable rời composition. Nó cung cấp khối onDispose { } để giải phóng tài nguyên, như hủy đăng ký listener hoặc hủy callback.

### #307. Làm thế nào để áp dụng theme Material trong Compose?
**Mức độ:** `Mid-level`

Dùng MaterialTheme { } cung cấp colors, typography và shapes. Có thể tùy chỉnh với MaterialTheme(colors = ..., typography = ...). Các Composable Material tự động dùng theme môi trường.

### #308. Làm thế nào để hiển thị hình ảnh trong Compose?
**Mức độ:** `Mid-level`

Dùng Image(painter, contentDescription) trong đó painter có thể là painterResource(id) cho tài nguyên drawable, hoặc rememberImagePainter() để tải từ URL (với Coil). AsyncImage được khuyến nghị cho ảnh mạng.

### #309. State hoisting trong Jetpack Compose là gì?
**Mức độ:** `Mid-level`

State hoisting có nghĩa là chuyển quản lý state từ Composable con lên cha, giúp con trở nên stateless và có thể tái sử dụng. Cha giữ nguồn sự thật duy nhất và truyền cả giá trị lẫn hàm cập nhật (value + onValueChange). Mẫu này cải thiện khả năng tái sử dụng và khả năng kiểm thử.

### #310. Làm thế nào để tạo danh sách các mục trong Compose?
**Mức độ:** `Mid-level`

Với danh sách dài, dùng LazyColumn { items(list) { item -> ... } } hoặc items(count) { index -> ... }. Với danh sách ngắn, Column với forEach là chấp nhận được. LazyColumn tái sử dụng view như RecyclerView.

### #311. Làm thế nào để áp dụng padding trong Jetpack Compose?
**Mức độ:** `Mid-level`

Padding được áp dụng bằng Modifier.padding(). Bạn có thể đặt padding đồng đều (Modifier.padding(16.dp)), chỉ định giá trị ngang và dọc (Modifier.padding(horizontal = 8.dp, vertical = 4.dp)), hoặc định nghĩa từng cạnh riêng lẻ (start, top, end, bottom).

### #312. Modifier.fillMaxSize() làm gì?
**Mức độ:** `Mid-level`

fillMaxSize() làm cho Composable chiếm toàn bộ không gian có sẵn từ cha (100% chiều rộng và chiều cao). Cũng có fillMaxWidth() và fillMaxHeight() cho một chiều.

### #313. Làm thế nào để căn giữa nội dung trong Compose?
**Mức độ:** `Mid-level`

Trong Box, dùng contentAlignment = Alignment.Center. Trong Column, horizontalAlignment = Alignment.CenterHorizontally. Trong Row, verticalAlignment = Alignment.CenterVertically. Hoặc Modifier.align(Alignment.Center) trong phạm vi có thể căn chỉnh.

### #314. Làm thế nào để xử lý click trên Composable tùy chỉnh?
**Mức độ:** `Mid-level`

Thêm Modifier.clickable { /* hành động */ } vào Composable. Để có hiệu ứng ripple Material, Modifier.clickable() là đủ. Để tắt ripple, dùng Modifier.clickable(indication = null).

### #315. Làm thế nào để quan sát LiveData trong Composable?
**Mức độ:** `Mid-level`

Dùng observeAsState() để chuyển đổi LiveData thành Compose State. Ví dụ: val value by liveData.observeAsState(initial = defaultValue). Composable tự động recompose khi LiveData thay đổi.

### #316. Làm thế nào để thu thập Flow trong Composable?
**Mức độ:** `Mid-level`

Dùng collectAsState() hoặc collectAsStateWithLifecycle() để chuyển đổi Flow thành State. Ví dụ: val value by flow.collectAsState(initial = defaultValue). Việc thu thập bắt đầu khi Composable vào composition.

### #317. Tại sao truyền key cho remember trong Compose?
**Mức độ:** `Mid-level`

Key cho Compose biết khi nào cần reset giá trị được ghi nhớ. Không có key, remember giữ giá trị miễn là Composable ở cùng vị trí trong cây composition. Với key, giá trị được tự động tính lại khi key thay đổi — hữu ích cho các trạng thái phụ thuộc vào tham số như userId.
