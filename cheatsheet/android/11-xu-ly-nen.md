# 11. Xử lý nền

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#272** (`Mid-level`) — Service trong Android là gì?
- **#273** (`Mid-level`) — Sự khác biệt giữa Started Service và Bound Service là gì?
- **#274** (`Mid-level`) — Làm thế nào để khởi chạy một Started Service?
- **#275** (`Mid-level`) — Foreground Service là gì?
- **#276** (`Mid-level`) — Làm thế nào để tạo một Foreground Service?
- **#277** (`Mid-level`) — BroadcastReceiver là gì?
- **#278** (`Mid-level`) — WorkManager là gì?
- **#279** (`Mid-level`) — Sự khác biệt giữa OneTimeWorkRequest và PeriodicWorkRequest là gì?
- **#280** (`Mid-level`) — Làm thế nào để chuỗi nhiều tác vụ WorkManager?
- **#281** (`Mid-level`) — WorkInfo trong WorkManager là gì?
- **#282** (`Mid-level`) — AlarmManager là gì?
- **#283** (`Mid-level`) — Chế độ Doze là gì?
- **#284** (`Mid-level`) — App Standby là gì?
- **#285** (`Mid-level`) — Các giới hạn thực thi nền từ Android 8 (Oreo) là gì?
- **#286** (`Mid-level`) — Quyền nào cần thiết cho Foreground Service?
- **#287** (`Mid-level`) — Làm thế nào để dừng Service một cách đúng đắn?
- **#288** (`Mid-level`) — Sự khác biệt giữa sendBroadcast() và sendOrderedBroadcast() là gì?
- **#289** (`Mid-level`) — setBackoffCriteria() trong WorkManager là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #272. Service trong Android là gì?
**Mức độ:** `Mid-level`

Service là một thành phần Android chạy ở nền mà không có giao diện người dùng. Nó cho phép thực hiện các thao tác chạy lâu dài như tải file hoặc phát nhạc. Nó phải được khai báo trong Manifest.

### #273. Sự khác biệt giữa Started Service và Bound Service là gì?
**Mức độ:** `Mid-level`

Started Service được khởi chạy bằng startService() và tiếp tục chạy ở nền độc lập với thành phần đã khởi chạy nó. Bound Service được kết nối với một hoặc nhiều thành phần thông qua bindService(), và tự động dừng khi tất cả các client hủy liên kết. Một service có thể vừa là Started vừa là Bound.

### #274. Làm thế nào để khởi chạy một Started Service?
**Mức độ:** `Mid-level`

Sử dụng startService(Intent) hoặc startForegroundService(Intent) cho Android 8+. Service nhận onStartCommand() và tiếp tục chạy. Nó phải tự dừng bằng stopSelf() hoặc được dừng bằng stopService().

### #275. Foreground Service là gì?
**Mức độ:** `Mid-level`

Foreground Service là một service hiển thị thông báo liên tục để thông báo cho người dùng rằng nó đang chạy. Nó có ưu tiên cao hơn service thông thường và ít bị hệ thống tắt hơn. Nó bắt buộc cho các tác vụ hiển thị như phát nhạc hoặc điều hướng GPS.

### #276. Làm thế nào để tạo một Foreground Service?
**Mức độ:** `Mid-level`

Gọi startForeground(id, notification) trong service, thường trong onCreate() hoặc onStartCommand(). Phải tạo thông báo bằng NotificationCompat.Builder và một channel cho Android 8+. Cần quyền FOREGROUND_SERVICE.

### #277. BroadcastReceiver là gì?
**Mức độ:** `Mid-level`

BroadcastReceiver nhận và phản ứng với các broadcast của hệ thống hoặc ứng dụng. Nó có thể được đăng ký tĩnh trong Manifest hoặc động trong mã nguồn. Hữu ích để phản ứng với các sự kiện hệ thống (pin yếu, kết nối mạng, v.v.).

### #278. WorkManager là gì?
**Mức độ:** `Mid-level`

WorkManager là API Jetpack được khuyến nghị để chạy các tác vụ nền có thể trì hoãn và được đảm bảo, ngay cả khi ứng dụng bị đóng hoặc sau khi khởi động lại thiết bị. Nó lên lịch thực thi một cách thông minh dựa trên các ràng buộc được định nghĩa (mạng, pin, bộ nhớ, v.v.).

### #279. Sự khác biệt giữa OneTimeWorkRequest và PeriodicWorkRequest là gì?
**Mức độ:** `Mid-level`

OneTimeWorkRequest thực thi một lần rồi hoàn thành. PeriodicWorkRequest thực thi lặp lại với khoảng thời gian tối thiểu 15 phút. Cả hai đều có thể có ràng buộc và được chuỗi lại.

### #280. Làm thế nào để chuỗi nhiều tác vụ WorkManager?
**Mức độ:** `Mid-level`

Sử dụng WorkManager.beginWith().then().then().enqueue() để tạo một chuỗi tuần tự. Hoặc beginWith(listOf(...)) để song song hóa. Dữ liệu có thể được truyền giữa các worker bằng Data.Builder(). Chuỗi đảm bảo thứ tự thực thi.

### #281. WorkInfo trong WorkManager là gì?
**Mức độ:** `Mid-level`

WorkInfo đại diện cho trạng thái của một tác vụ được quản lý bởi WorkManager (ENQUEUED, RUNNING, SUCCEEDED, FAILED, BLOCKED hoặc CANCELLED). Nó cho phép theo dõi tiến trình hoặc kết quả của một Work. Có thể quan sát thông qua getWorkInfoByIdLiveData() hoặc getWorkInfoByIdFlow().

### #282. AlarmManager là gì?
**Mức độ:** `Mid-level`

AlarmManager cho phép lên lịch thực thi mã tại một thời điểm cụ thể hoặc sau một khoảng trì hoãn, ngay cả khi ứng dụng hoặc thiết bị đang ở chế độ ngủ. Nó sử dụng PendingIntent để kích hoạt các hành động. Đối với các tác vụ lặp lại hiện đại, nên sử dụng WorkManager.

### #283. Chế độ Doze là gì?
**Mức độ:** `Mid-level`

Chế độ Doze tiết kiệm pin bằng cách giới hạn hoạt động mạng và CPU khi thiết bị đứng yên và không sạc. Các ứng dụng vào trạng thái ngủ sâu. Alarm, đồng bộ và job bị trì hoãn trừ ngoại lệ (whitelist, FCM ưu tiên cao).

### #284. App Standby là gì?
**Mức độ:** `Mid-level`

App Standby phân loại ứng dụng vào các bucket theo mức sử dụng: Active, Working Set, Frequent, Rare, Never. Bucket thấp hơn có hạn chế mạnh hơn về mạng và job. Đặt lại khi người dùng sử dụng ứng dụng.

### #285. Các giới hạn thực thi nền từ Android 8 (Oreo) là gì?
**Mức độ:** `Mid-level`

Kể từ Android 8 (Oreo), các service nền bị hạn chế mạnh: ứng dụng không còn có thể gọi startService() từ nền (thay vào đó sử dụng startForegroundService()), và các broadcast ngầm được khai báo trong Manifest bị giới hạn. Các giải pháp được khuyến nghị bao gồm WorkManager, Foreground Services và JobScheduler.

### #286. Quyền nào cần thiết cho Foreground Service?
**Mức độ:** `Mid-level`

Quyền FOREGROUND_SERVICE phải được khai báo trong Manifest. Kể từ Android 10, có các loại Foreground Service (location, camera, v.v.) có thể yêu cầu quyền bổ sung cụ thể.

### #287. Làm thế nào để dừng Service một cách đúng đắn?
**Mức độ:** `Mid-level`

Đối với Started Service: sử dụng stopSelf() từ bên trong service hoặc stopService(Intent) từ component bên ngoài. Đối với Bound Service: hủy liên kết bằng unbindService(). Đối với Foreground Service: trước tiên gọi stopForeground(true/false) rồi stopSelf().

### #288. Sự khác biệt giữa sendBroadcast() và sendOrderedBroadcast() là gì?
**Mức độ:** `Mid-level`

Phương thức sendBroadcast() gửi broadcast bất đồng bộ đến tất cả các receiver đồng thời. Phương thức sendOrderedBroadcast() gửi tuần tự theo mức ưu tiên; mỗi receiver có thể thay đổi kết quả hoặc dừng broadcast cho các receiver tiếp theo.

### #289. setBackoffCriteria() trong WorkManager là gì?
**Mức độ:** `Mid-level`

Phương thức setBackoffCriteria() định nghĩa chính sách retry khi Worker trả về Result.retry(). Nó cho phép chỉ định thời gian trì hoãn ban đầu và chiến lược retry: LINEAR (trì hoãn cố định) hoặc EXPONENTIAL (trì hoãn tăng gấp đôi mỗi lần thử). Mặc định, WorkManager áp dụng chiến lược exponential với trì hoãn 30 giây.
