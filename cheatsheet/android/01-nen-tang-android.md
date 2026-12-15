# 01. Nền tảng Android

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 24 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Activity trong Android là gì?
- **#2** (`Junior`) — Sự khác biệt chính giữa Activity và Fragment là gì?
- **#3** (`Junior`) — Tệp AndroidManifest.xml được sử dụng để làm gì?
- **#4** (`Junior`) — Làm thế nào để khai báo một Activity trong AndroidManifest.xml?
- **#5** (`Junior`) — Intent trong Android là gì?
- **#6** (`Junior`) — Intent tường minh là gì?
- **#7** (`Junior`) — Intent ngầm định là gì?
- **#8** (`Junior`) — Làm thế nào để truyền dữ liệu từ Activity này sang Activity khác bằng Intent?
- **#9** (`Junior`) — Intent Filter là gì?
- **#10** (`Junior`) — Service trong Android là gì?
- **#11** (`Junior`) — BroadcastReceiver là gì?
- **#12** (`Junior`) — ContentProvider là gì?
- **#13** (`Junior`) — 4 thành phần chính của ứng dụng Android là gì?
- **#14** (`Junior`) — Context trong Android được sử dụng để làm gì?
- **#15** (`Junior`) — Sự khác biệt giữa Application Context và Activity Context là gì?
- **#16** (`Junior`) — Task (ngăn xếp tác vụ) trong Android là gì?
- **#17** (`Junior`) — Điều gì xảy ra khi người dùng nhấn nút Quay lại?
- **#18** (`Junior`) — Launch Mode trong Android là gì?
- **#19** (`Junior`) — 'adb' có nghĩa là gì trong phát triển Android?
- **#20** (`Junior`) — Intent Filter phải chứa gì để Activity trở thành điểm vào của ứng dụng?
- **#21** (`Junior`) — Tại sao tất cả các thành phần phải được khai báo trong AndroidManifest.xml?
- **#22** (`Junior`) — Có thể có nhiều Activity với intent-filter LAUNCHER trong một ứng dụng không?
- **#23** (`Junior`) — Làm thế nào để khởi động một Activity với Intent tường minh?
- **#24** (`Junior`) — Quyền nào phải được khai báo trong Manifest để truy cập Internet?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Activity trong Android là gì?
**Mức độ:** `Junior`

Activity đại diện cho một màn hình đơn trong ứng dụng Android. Đây là thành phần cơ bản quản lý giao diện người dùng và các tương tác. Nó phải được khai báo trong AndroidManifest.xml để có thể sử dụng.

### #2. Sự khác biệt chính giữa Activity và Fragment là gì?
**Mức độ:** `Junior`

Fragment là một thành phần con có tính mô-đun và tái sử dụng, phải được chứa trong một Activity. Activity là một thành phần độc lập đại diện cho một màn hình hoàn chỉnh. Một Activity có thể chứa nhiều Fragment, nhưng Fragment không thể tồn tại mà không có Activity.

### #3. Tệp AndroidManifest.xml được sử dụng để làm gì?
**Mức độ:** `Junior`

Tệp AndroidManifest.xml rất quan trọng đối với mọi ứng dụng Android. Nó khai báo tất cả các thành phần của ứng dụng (Activities, Services, Receivers, Providers), định nghĩa các quyền, intent-filters, chỉ định metadata và phiên bản Android tối thiểu được hỗ trợ.

### #4. Làm thế nào để khai báo một Activity trong AndroidManifest.xml?
**Mức độ:** `Junior`

Activity được khai báo bằng thẻ <activity> trong Manifest, với thuộc tính android:name chỉ định tên đầy đủ của lớp. Đối với Activity chính, thêm intent-filter với hành động MAIN và danh mục LAUNCHER.

### #5. Intent trong Android là gì?
**Mức độ:** `Junior`

Intent là một đối tượng thông điệp được sử dụng để yêu cầu một hành động từ thành phần khác. Nó cho phép khởi động Activities, Services, gửi Broadcasts và truyền dữ liệu giữa các thành phần. Đây là cơ chế giao tiếp chính giữa các thành phần.

### #6. Intent tường minh là gì?
**Mức độ:** `Junior`

Intent tường minh chỉ định chính xác thành phần cần khởi động bằng cách nêu tên lớp. Nó được sử dụng để điều hướng giữa các thành phần trong ứng dụng của bạn. Ví dụ: Intent(this, SecondActivity.class).

### #7. Intent ngầm định là gì?
**Mức độ:** `Junior`

Intent ngầm định không chỉ định thành phần chính xác mà khai báo một hành động cần thực hiện (ACTION_VIEW, ACTION_SEND, ACTION_DIAL, v.v.). Hệ thống Android tìm các ứng dụng có khả năng xử lý hành động này thông qua intent-filters. Ví dụ: chia sẻ nội dung, mở URL, thực hiện cuộc gọi.

### #8. Làm thế nào để truyền dữ liệu từ Activity này sang Activity khác bằng Intent?
**Mức độ:** `Junior`

Để truyền dữ liệu giữa các Activity, sử dụng putExtra() để thêm dữ liệu (String, Int, Boolean, Parcelable, v.v.) vào Intent, và getIntent().getStringExtra(), getIntExtra(), v.v. để lấy dữ liệu trong Activity đích.

### #9. Intent Filter là gì?
**Mức độ:** `Junior`

Intent Filter khai báo trong Manifest các khả năng của thành phần: những hành động có thể xử lý (ACTION_VIEW, ACTION_SEND...), dữ liệu chấp nhận (http://, image/*, v.v.) và các danh mục thuộc về. Nó cho phép ứng dụng của bạn phản hồi các Intent ngầm định.

### #10. Service trong Android là gì?
**Mức độ:** `Junior`

Service là một thành phần thực hiện các thao tác chạy dài trong nền mà không có giao diện người dùng. Nó tiếp tục chạy ngay cả khi người dùng chuyển sang ứng dụng khác. Nó phải được khai báo trong Manifest. Ví dụ: phát nhạc, tải tệp, đồng bộ dữ liệu.

### #11. BroadcastReceiver là gì?
**Mức độ:** `Junior`

BroadcastReceiver là một thành phần lắng nghe và phản hồi các broadcast toàn hệ thống hoặc ứng dụng. Nó cho phép phản ứng với các sự kiện như khởi động hệ thống, thay đổi pin, kết nối mạng, v.v. Có thể đăng ký trong Manifest (tĩnh) hoặc trong code (động).

### #12. ContentProvider là gì?
**Mức độ:** `Junior`

ContentProvider quản lý quyền truy cập vào một tập dữ liệu có cấu trúc. Nó đóng gói dữ liệu và cung cấp các cơ chế bảo mật. Cho phép chia sẻ dữ liệu giữa các ứng dụng thông qua giao diện chuẩn hóa (URI). Ví dụ hệ thống: danh bạ, lịch, tệp đa phương tiện.

### #13. 4 thành phần chính của ứng dụng Android là gì?
**Mức độ:** `Junior`

4 thành phần chính là: Activity (màn hình UI), Service (công việc nền), BroadcastReceiver (lắng nghe sự kiện) và ContentProvider (chia sẻ dữ liệu). Tất cả phải được khai báo trong AndroidManifest.xml để sử dụng.

### #14. Context trong Android được sử dụng để làm gì?
**Mức độ:** `Junior`

Context là một giao diện trừu tượng đến thông tin toàn cục về môi trường ứng dụng. Nó cho phép truy cập tài nguyên (getString, getDrawable), dịch vụ hệ thống (getSystemService), khởi chạy Activities, tạo Views, truy cập tệp và cơ sở dữ liệu.

### #15. Sự khác biệt giữa Application Context và Activity Context là gì?
**Mức độ:** `Junior`

Application Context (getApplicationContext()) được gắn với toàn bộ vòng đời của ứng dụng và nên được sử dụng cho singleton hoặc các thao tác chạy dài. Activity Context (this trong Activity) được gắn với vòng đời của Activity. Sử dụng Activity Context cho singleton có thể gây rò rỉ bộ nhớ.

### #16. Task (ngăn xếp tác vụ) trong Android là gì?
**Mức độ:** `Junior`

Task là một ngăn xếp các Activity đại diện cho hành trình điều hướng của người dùng. Khi khởi chạy Activity mới, nó được đẩy lên đỉnh. Nút quay lại sẽ lấy Activity ra khỏi ngăn xếp. Một ứng dụng có thể có nhiều Task.

### #17. Điều gì xảy ra khi người dùng nhấn nút Quay lại?
**Mức độ:** `Junior`

Nút Quay lại loại bỏ (pop) Activity hiện tại khỏi ngăn xếp Task và hủy Activity đó. Activity trước đó trong ngăn xếp trở nên hiển thị. Nếu ngăn xếp trống, người dùng quay về màn hình chính.

### #18. Launch Mode trong Android là gì?
**Mức độ:** `Junior`

Launch Mode định nghĩa cách một Activity được khởi tạo trong ngăn xếp Task. Standard (tạo instance mới mỗi lần), SingleTop (tái sử dụng nếu ở đầu), SingleTask (một instance duy nhất cho mỗi Task), SingleInstance (Activity duy nhất trong Task). Được định nghĩa trong Manifest với android:launchMode.

### #19. 'adb' có nghĩa là gì trong phát triển Android?
**Mức độ:** `Junior`

ADB (Android Debug Bridge) là một công cụ dòng lệnh cho phép giao tiếp với thiết bị Android vật lý hoặc trình giả lập. Nó là một phần của Android SDK và cho phép cài đặt APK, gỡ lỗi ứng dụng, truy cập shell hệ thống, xem log, truyền tệp.

### #20. Intent Filter phải chứa gì để Activity trở thành điểm vào của ứng dụng?
**Mức độ:** `Junior`

Để Activity trở thành điểm vào (launcher), intent-filter phải chứa hành động android.intent.action.MAIN và danh mục android.intent.category.LAUNCHER. Điều này cho hệ thống biết rằng Activity này phải xuất hiện trong launcher ứng dụng.

### #21. Tại sao tất cả các thành phần phải được khai báo trong AndroidManifest.xml?
**Mức độ:** `Junior`

Hệ thống Android phải biết tất cả các thành phần của ứng dụng trước khi sử dụng vì lý do bảo mật và tối ưu hóa. Các thành phần không được khai báo trong Manifest không thể được hệ thống khởi tạo, điều này sẽ gây ra ngoại lệ runtime.

### #22. Có thể có nhiều Activity với intent-filter LAUNCHER trong một ứng dụng không?
**Mức độ:** `Junior`

Có, một ứng dụng có thể có nhiều điểm vào (LAUNCHER). Mỗi Activity có LAUNCHER sẽ xuất hiện dưới dạng biểu tượng riêng biệt trong launcher ứng dụng. Điều này được sử dụng ví dụ bởi các ứng dụng hệ thống cung cấp nhiều chức năng độc lập.

### #23. Làm thế nào để khởi động một Activity với Intent tường minh?
**Mức độ:** `Junior`

Để khởi động Activity, tạo Intent tường minh với Intent(this, TargetActivity::class.java) rồi gọi startActivity(intent). Bạn cũng có thể thêm dữ liệu với intent.putExtra() trước khi khởi động Activity.

### #24. Quyền nào phải được khai báo trong Manifest để truy cập Internet?
**Mức độ:** `Junior`

Quyền <uses-permission android:name="android.permission.INTERNET" /> phải được khai báo trong Manifest để cho phép ứng dụng truy cập mạng. Đây là quyền bình thường không yêu cầu yêu cầu runtime.
