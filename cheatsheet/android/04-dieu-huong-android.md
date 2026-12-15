# 04. Điều hướng Android

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 26 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#85** (`Junior`) — Navigation Component của Jetpack là gì?
- **#86** (`Junior`) — Navigation Graph là gì?
- **#87** (`Junior`) — NavController là gì?
- **#88** (`Junior`) — NavHost là gì?
- **#89** (`Junior`) — Cách điều hướng đến một đích với NavController?
- **#90** (`Junior`) — SafeArgs là gì?
- **#91** (`Junior`) — Cách lấy các đối số trong một đích với SafeArgs?
- **#92** (`Junior`) — Deep Link trong Navigation Component là gì?
- **#93** (`Junior`) — Cách tích hợp BottomNavigationView với Navigation Component?
- **#94** (`Junior`) — Cách tích hợp NavigationDrawer với Navigation Component?
- **#95** (`Junior`) — Sự khác biệt giữa nút Back (hệ thống) và nút Up (Toolbar) là gì?
- **#96** (`Junior`) — Thuộc tính popUpTo được sử dụng để làm gì trong một action?
- **#97** (`Junior`) — Phương thức popBackStack() làm gì?
- **#98** (`Junior`) — Global Action là gì?
- **#99** (`Junior`) — Cách truyền đối số động qua Deep Link?
- **#100** (`Junior`) — Tùy chọn launchSingleTop là gì?
- **#101** (`Junior`) — Cách lắng nghe thay đổi đích?
- **#102** (`Junior`) — Nested Navigation Graph là gì?
- **#103** (`Junior`) — Cách cấu hình hoạt ảnh chuyển tiếp?
- **#104** (`Junior`) — SafeArgs hỗ trợ những kiểu đối số nào?
- **#105** (`Junior`) — Cách lấy đích hiện tại từ NavController?
- **#106** (`Junior`) — Có thể có nhiều NavHostFragments trong một Activity không?
- **#107** (`Junior`) — Cách điều hướng đến Activity khác với Navigation Component?
- **#108** (`Junior`) — Cách định nghĩa giá trị mặc định cho một đối số?
- **#109** (`Junior`) — NavOptions là gì và được sử dụng để làm gì?
- **#110** (`Junior`) — Lợi thế chính của Navigation Component so với Intents là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #85. Navigation Component của Jetpack là gì?
**Mức độ:** `Junior`

Navigation Component là một thư viện Jetpack đơn giản hóa việc điều hướng giữa các đích (fragments/activities). Nó cung cấp quản lý back stack tự động, SafeArgs cho các đối số type-safe, trực quan hóa navigation graph và xử lý deep links. Đây là giải pháp được Google khuyến nghị cho điều hướng trong các ứng dụng Android hiện đại.

### #86. Navigation Graph là gì?
**Mức độ:** `Junior`

Navigation Graph là một file XML (được lưu trong res/navigation/) định nghĩa trực quan tất cả các đích điều hướng (fragments, activities) và các action chuyển tiếp giữa chúng. Nó cho phép trực quan hóa luồng điều hướng của ứng dụng và định nghĩa các đối số được truyền giữa các đích. Đây là file trung tâm của Navigation Component.

### #87. NavController là gì?
**Mức độ:** `Junior`

NavController là đối tượng trung tâm quản lý điều hướng trong một NavHost. Nó cho phép điều hướng giữa các đích (navigate()), quay lại (popBackStack()) và quản lý back stack. Được lấy thông qua findNavController() từ một Fragment hoặc Navigation.findNavController(view). Nó thực thi các action được định nghĩa trong Navigation Graph.

### #88. NavHost là gì?
**Mức độ:** `Junior`

NavHost là một container rỗng (thường là FragmentContainerView) hiển thị các đích từ Navigation Graph. Nó host NavController và thay đổi nội dung của nó trong quá trình điều hướng. Được cấu hình trong XML với app:navGraph và app:defaultNavHost='true' để tự động xử lý nút back.

### #89. Cách điều hướng đến một đích với NavController?
**Mức độ:** `Junior`

Để điều hướng, sử dụng findNavController().navigate(R.id.action_or_destination) truyền ID của một action được định nghĩa trong graph hoặc trực tiếp ID đích. Đối số có thể được thêm qua Bundle hoặc sử dụng SafeArgs để an toàn hơn. Phương thức navigate() tự động quản lý back stack.

### #90. SafeArgs là gì?
**Mức độ:** `Junior`

SafeArgs là một plugin Gradle (androidx.navigation.safeargs.kotlin) tạo ra các class type-safe để truyền đối số giữa các đích. Thay vì sử dụng Bundle thủ công, hãy sử dụng các class được tạo như HomeFragmentDirections.actionToDetail(userId = 123). Điều này ngăn lỗi kiểu dữ liệu và khóa không chính xác. Các đối số được định nghĩa trong Navigation Graph với <argument>.

### #91. Cách lấy các đối số trong một đích với SafeArgs?
**Mức độ:** `Junior`

Trong fragment đích, sử dụng delegate by navArgs() với class được tạo bởi SafeArgs: val args: DetailFragmentArgs by navArgs(). Sau đó bạn có thể truy cập đối số theo cách type-safe: args.userId, args.userName. Cách tiếp cận này an toàn hơn việc lấy thủ công từ arguments?.

### #92. Deep Link trong Navigation Component là gì?
**Mức độ:** `Junior`

Deep Link là một URI cho phép mở trực tiếp một đích cụ thể trong ứng dụng. Chúng được định nghĩa trong Navigation Graph với <deepLink app:uri='myapp://detail/{id}' />. Navigation Component tự động xử lý các intent với các URI này. Bạn phải thêm <nav-graph> trong Manifest để bật deep link.

### #93. Cách tích hợp BottomNavigationView với Navigation Component?
**Mức độ:** `Junior`

Tạo một menu với các item có cùng ID với các đích trong graph, sau đó sử dụng setupWithNavController(): bottomNav.setupWithNavController(navController). Đồng bộ hóa tự động: chọn một item sẽ điều hướng đến đích, thay đổi đích cập nhật item được chọn. Back stack được quản lý thông minh.

### #94. Cách tích hợp NavigationDrawer với Navigation Component?
**Mức độ:** `Junior`

Sử dụng AppBarConfiguration với top-level destinations và DrawerLayout: val appBarConfig = AppBarConfiguration(setOf(R.id.home, R.id.settings), drawerLayout). Sau đó setupActionBarWithNavController(navController, appBarConfig) và navView.setupWithNavController(navController). Drawer tự động đóng khi điều hướng.

### #95. Sự khác biệt giữa nút Back (hệ thống) và nút Up (Toolbar) là gì?
**Mức độ:** `Junior`

Nút Back (hệ thống) điều hướng qua lịch sử thời gian của back stack và có thể thoát khỏi ứng dụng. Nút Up (Toolbar) điều hướng theo phân cấp đến parent được định nghĩa trong graph và ở lại trong ứng dụng. AppBarConfiguration định nghĩa các top-level destinations không hiển thị nút Up.

### #96. Thuộc tính popUpTo được sử dụng để làm gì trong một action?
**Mức độ:** `Junior`

popUpTo dọn dẹp back stack trước khi điều hướng. Ví dụ, app:popUpTo='@id/login' app:popUpToInclusive='true' trong một action đến home loại bỏ login và mọi thứ phía trên nó khỏi back stack. Điều này ngăn việc quay lại màn hình login bằng nút back sau khi đăng nhập thành công.

### #97. Phương thức popBackStack() làm gì?
**Mức độ:** `Junior`

popBackStack() loại bỏ đích hiện tại khỏi back stack và quay lại đích trước đó. Trả về true nếu thành công, false nếu back stack rỗng. Biến thể: popBackStack(destinationId, inclusive) loại bỏ tất cả các đích đến destinationId. Hữu ích để đóng một màn hình sau khi action thành công.

### #98. Global Action là gì?
**Mức độ:** `Junior`

Global Action là một action được định nghĩa trực tiếp dưới <navigation> (không phải dưới một fragment) có thể truy cập từ bất kỳ đích nào trong graph. Ví dụ: <action android:id='@+id/action_global_settings' app:destination='@id/settings' />. Hữu ích để điều hướng đến settings hoặc profile từ bất kỳ đâu.

### #99. Cách truyền đối số động qua Deep Link?
**Mức độ:** `Junior`

Sử dụng placeholder trong URI: <deepLink app:uri='myapp://product/{productId}' /> với một đối số tương ứng <argument android:name='productId' app:argType='integer' />. Đối số được tự động trích xuất từ URL. Bạn cũng có thể sử dụng query parameters: myapp://product?id={productId}.

### #100. Tùy chọn launchSingleTop là gì?
**Mức độ:** `Junior`

launchSingleTop ngăn tạo một instance mới nếu đích đã ở trên cùng của back stack. Cấu hình: app:launchSingleTop='true' trong graph hoặc NavOptions.setLaunchSingleTop(true). Nếu điều hướng đến DetailFragment đã ở trên cùng, không có instance mới nhưng đối số được cập nhật.

### #101. Cách lắng nghe thay đổi đích?
**Mức độ:** `Junior`

Sử dụng OnDestinationChangedListener: navController.addOnDestinationChangedListener { controller, destination, arguments -> ... }. Bạn nhận được ID và label của đích. Hữu ích để hiển thị/ẩn bottom nav dựa trên đích, làm analytics, v.v. Quan trọng: hủy đăng ký để tránh memory leak.

### #102. Nested Navigation Graph là gì?
**Mức độ:** `Junior`

Nested Navigation Graph là một subgraph được lồng bên trong một graph khác. Nó cho phép module hóa điều hướng: nhóm các màn hình liên quan (ví dụ: flow xác thực login/register/forgot), đóng gói các chi tiết bên trong và tái sử dụng subgraph. Bạn điều hướng đến nested graph như đến một đích bình thường.

### #103. Cách cấu hình hoạt ảnh chuyển tiếp?
**Mức độ:** `Junior`

Định nghĩa trong action: app:enterAnim='@anim/slide_in_right' app:exitAnim='@anim/slide_out_left' app:popEnterAnim='@anim/slide_in_left' app:popExitAnim='@anim/slide_out_right'. enterAnim: đích đi vào, exitAnim: đích đi ra, popEnterAnim: hoạt ảnh quay lại, popExitAnim: hoạt ảnh biến mất khi quay lại.

### #104. SafeArgs hỗ trợ những kiểu đối số nào?
**Mức độ:** `Junior`

Kiểu nguyên thủy: integer, long, float, boolean, string. Kiểu Android: reference (resource ID). Kiểu tùy chỉnh: Parcelable, Serializable, Enum. Mảng: integer[], string[]. Nullable: app:nullable='true'. Cấu hình: app:argType='integer' hoặc app:argType='com.example.User' cho Parcelable.

### #105. Cách lấy đích hiện tại từ NavController?
**Mức độ:** `Junior`

Sử dụng navController.currentDestination trả về một NavDestination? với các thuộc tính id, label, navigatorName. Hoặc navController.currentBackStackEntry?.destination. Hữu ích để kiểm tra chúng ta đang ở đâu trước khi điều hướng, hiển thị/ẩn UI có điều kiện, analytics, debugging.

### #106. Có thể có nhiều NavHostFragments trong một Activity không?
**Mức độ:** `Junior`

Có, có thể nhưng hiếm. Trường hợp sử dụng: màn hình list-detail trên tablet, hai panel độc lập với điều hướng riêng. Mỗi NavHostFragment có NavController và back stack riêng. Cấu hình: hai FragmentContainerView với ID và navGraphs khác nhau. Đối với hầu hết ứng dụng, một là đủ.

### #107. Cách điều hướng đến Activity khác với Navigation Component?
**Mức độ:** `Junior`

Định nghĩa một đích <activity> trong graph: <activity android:id='@+id/secondActivity' android:name='.SecondActivity' />. Điều hướng: findNavController().navigate(R.id.secondActivity). Tuy nhiên, Navigation Component ưu tiên kiến trúc single-activity với fragments. Intent cổ điển vẫn hợp lệ cho các phân tách Activity thực sự.

### #108. Cách định nghĩa giá trị mặc định cho một đối số?
**Mức độ:** `Junior`

Sử dụng app:defaultValue trong <argument>: <argument android:name='userId' app:argType='integer' app:defaultValue='0' />. Với SafeArgs, đối số trở thành tùy chọn: HomeFragmentDirections.actionToDetail() sử dụng 0, hoặc actionToDetail(userId = 123) truyền 123. Tránh phải luôn truyền tất cả đối số.

### #109. NavOptions là gì và được sử dụng để làm gì?
**Mức độ:** `Junior`

NavOptions cho phép cấu hình điều hướng theo lập trình: NavOptions.Builder().setLaunchSingleTop(true).setEnterAnim(...).setPopUpTo(...).build(). Truyền nó vào navigate(destination, bundle, navOptions). Cho phép kiểm soát hoạt ảnh, popUpTo, launchSingleTop, saveState/restoreState mà không cần định nghĩa chúng trong XML.

### #110. Lợi thế chính của Navigation Component so với Intents là gì?
**Mức độ:** `Junior`

Quản lý back stack tự động, đối số type-safe với SafeArgs, trực quan hóa flow điều hướng, deep link tích hợp, hỗ trợ native Bottom Nav và Drawer, kiến trúc single-activity, khả năng kiểm thử. Intent vẫn hữu ích cho điều hướng đến ứng dụng khác hoặc các thành phần hệ thống. Navigation Component đơn giản hóa rất nhiều việc điều hướng nội bộ.
