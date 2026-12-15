# 06. Vòng đời của ứng dụng

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#99** (`Junior`) — UIApplicationDelegate là gì?
- **#100** (`Junior`) — Phương thức application(_:didFinishLaunchingWithOptions:) được gọi khi nào?
- **#101** (`Junior`) — Các trạng thái chính trong vòng đời của ứng dụng iOS là gì?
- **#102** (`Junior`) — Sự khác biệt giữa applicationWillResignActive và applicationDidEnterBackground là gì?
- **#103** (`Junior`) — Vai trò của applicationDidBecomeActive là gì?
- **#104** (`Junior`) — SceneDelegate trong iOS 13+ là gì?
- **#105** (`Junior`) — Các dịch vụ mạng của ứng dụng nên được khởi tạo ở đâu?
- **#106** (`Junior`) — Khi nào nên sử dụng applicationDidEnterBackground để lưu dữ liệu?
- **#107** (`Junior`) — Làm thế nào để quản lý các chuyển đổi scene trong iOS 13+?
- **#108** (`Junior`) — Tại sao nên dừng các timer trong applicationWillResignActive?
- **#109** (`Junior`) — Thứ tự gọi các phương thức khi ứng dụng trở lại tiền cảnh là gì?
- **#110** (`Junior`) — Làm thế nào để xử lý các thông báo push nhận được ở nền?
- **#111** (`Junior`) — Phương pháp tốt nhất để giải phóng các tài nguyên tốn kém là gì?
- **#112** (`Junior`) — Làm thế nào để quản lý nhiều scene trên iPad với iOS 13+?
- **#113** (`Junior`) — Khi nào nên gọi setMinimumBackgroundFetchInterval?
- **#114** (`Junior`) — Làm thế nào để xử lý việc lưu trạng thái với backgroundTasks trong iOS 13+?
- **#115** (`Junior`) — Phương pháp tốt để quản lý bộ nhớ trong các chuyển đổi trạng thái là gì?
- **#116** (`Junior`) — Làm thế nào để hỗ trợ các URL scheme tùy chỉnh khi khởi chạy?
- **#117** (`Junior`) — Sự khác biệt giữa sceneWillResignActive và sceneDidEnterBackground là gì?
- **#118** (`Junior`) — Làm thế nào để xử lý khả năng tương thích vòng đời cho iOS 12 và các phiên bản cũ hơn?

---

## Câu hỏi & Câu trả lời nhanh

### #99. UIApplicationDelegate là gì?
**Mức độ:** `Junior`

UIApplicationDelegate là một protocol định nghĩa các phương thức callback cho vòng đời của ứng dụng. Nó cho phép phản hồi các sự kiện quan trọng như khởi chạy, chuyển sang nền hoặc chuyển lên tiền cảnh. Mọi ứng dụng iOS phải triển khai protocol này trong lớp AppDelegate của mình để quản lý vòng đời một cách chính xác. Đây là điểm trung tâm để khởi tạo các dịch vụ bên thứ ba, cấu hình thông báo và quản lý các chuyển đổi trạng thái toàn cục. Từ iOS 13, protocol này chia sẻ trách nhiệm với SceneDelegate để quản lý nhiều cửa sổ.

### #100. Phương thức application(_:didFinishLaunchingWithOptions:) được gọi khi nào?
**Mức độ:** `Junior`

Phương thức này được gọi khi ứng dụng khởi chạy, sau khi khởi tạo UIApplication và trước khi giao diện người dùng được hiển thị. Đây là thời điểm lý tưởng để khởi tạo các dịch vụ bên thứ ba, cấu hình cơ sở dữ liệu, đăng ký thông báo và thiết lập các tham số toàn cục. Nên tránh các thao tác dài vì chúng làm trễ việc hiển thị ban đầu.

### #101. Các trạng thái chính trong vòng đời của ứng dụng iOS là gì?
**Mức độ:** `Junior`

Vòng đời có năm trạng thái chính: Not Running (ứng dụng chưa khởi chạy hoặc đã bị kết thúc), Inactive (ứng dụng ở tiền cảnh nhưng không nhận sự kiện, gián đoạn tạm thời), Active (ứng dụng hoạt động bình thường và nhận sự kiện), Background (ứng dụng chạy ở nền với khoảng 30 giây trước khi bị tạm dừng) và Suspended (ứng dụng bị đóng băng trong bộ nhớ, không thực thi). Hiểu các trạng thái này cho phép quản lý tài nguyên đúng cách, xử lý quyền và tối ưu hóa pin. Việc chuyển đổi giữa các trạng thái này kích hoạt các phương thức AppDelegate hoặc SceneDelegate.

### #102. Sự khác biệt giữa applicationWillResignActive và applicationDidEnterBackground là gì?
**Mức độ:** `Junior`

applicationWillResignActive được gọi khi ứng dụng chuyển từ trạng thái active sang inactive (gián đoạn tạm thời, bảng điều khiển). applicationDidEnterBackground được gọi khi ứng dụng rời tiền cảnh để chạy ở nền. Dùng applicationWillResignActive cho các thao tác nhanh (tạm dừng trò chơi) và applicationDidEnterBackground để lưu trạng thái và giải phóng các tài nguyên tốn kém.

### #103. Vai trò của applicationDidBecomeActive là gì?
**Mức độ:** `Junior`

applicationDidBecomeActive được gọi khi ứng dụng trở nên active và nhận các sự kiện người dùng. Đây là thời điểm thích hợp để tiếp tục các thao tác bị gián đoạn (phát âm thanh, hoạt ảnh, trò chơi), làm mới giao diện người dùng hoặc kết nối lại với các dịch vụ. Phương thức này được gọi sau lần khởi chạy đầu tiên và mỗi khi ứng dụng trở lại tiền cảnh.

### #104. SceneDelegate trong iOS 13+ là gì?
**Mức độ:** `Junior`

SceneDelegate là một protocol được giới thiệu trong iOS 13 để quản lý vòng đời của các scene (windows) thay vì ứng dụng toàn cục. Một ứng dụng có thể có nhiều scene (đa nhiệm trên iPad). SceneDelegate xử lý các sự kiện như scene(_:willConnectTo:options:), sceneDidBecomeActive và sceneDidEnterBackground. UIApplicationDelegate giờ đây quản lý các sự kiện toàn cục như khởi chạy và nhận thông báo.

### #105. Các dịch vụ mạng của ứng dụng nên được khởi tạo ở đâu?
**Mức độ:** `Junior`

Các dịch vụ mạng nên được khởi tạo trong application(_:didFinishLaunchingWithOptions:) để có sẵn ngay từ khi khởi chạy. Tuy nhiên, các thao tác mạng dài (tải dữ liệu ban đầu) nên được thực thi bất đồng bộ để tránh chặn việc hiển thị giao diện. Sử dụng các thuộc tính cấu hình trong didFinishLaunchingWithOptions và các lệnh gọi mạng trong applicationDidBecomeActive hoặc sau khi trở lại tiền cảnh.

### #106. Khi nào nên sử dụng applicationDidEnterBackground để lưu dữ liệu?
**Mức độ:** `Junior`

applicationDidEnterBackground được gọi khi ứng dụng rời tiền cảnh và có khoảng 30 giây trước khi bị tạm dừng. Đây là thời điểm lý tưởng để lưu trạng thái người dùng, đóng các tệp đang mở và giải phóng các tài nguyên tốn kém (kết nối mạng, timer, truy cập camera). Các thao tác phải nhanh để giữ trong thời hạn 30 giây, nếu không ứng dụng có nguy cơ bị watchdog kết thúc. Đối với các thao tác dài hơn, dùng beginBackgroundTask để yêu cầu thêm thời gian. Luôn gọi endBackgroundTask để báo hiệu hoàn tất.

### #107. Làm thế nào để quản lý các chuyển đổi scene trong iOS 13+?
**Mức độ:** `Junior`

Trong iOS 13+, các chuyển đổi scene được quản lý qua SceneDelegate. Triển khai scene(_:willConnectTo:options:) để cấu hình scene đầu tiên, sceneWillResignActive cho trạng thái không hoạt động, sceneDidBecomeActive cho việc kích hoạt và sceneDidEnterBackground cho việc chuyển sang nền. Mỗi scene có UIWindowScene riêng và có thể được quản lý độc lập. Điều này hỗ trợ đúng cách đa nhiệm trên iPad.

### #108. Tại sao nên dừng các timer trong applicationWillResignActive?
**Mức độ:** `Junior`

Dừng các timer trong applicationWillResignActive ngăn chặn các gián đoạn bất ngờ trong cuộc gọi điện thoại, cuộc gọi video hoặc truy cập trung tâm điều khiển. Nếu các timer tiếp tục chạy, chúng có thể gây ra các cập nhật UI không phù hợp hoặc các thao tác mạng trong một gián đoạn tạm thời. Các timer có thể được tiếp tục trong applicationDidBecomeActive để hoạt động bình thường sau gián đoạn. Điều này cũng ngăn chặn các sự cố liên quan đến hoạt ảnh tiếp tục chạy trong khi giao diện bị chặn. Đối với trò chơi, tạm dừng logic gameplay trong phương thức này để tránh tiến trình không công bằng.

### #109. Thứ tự gọi các phương thức khi ứng dụng trở lại tiền cảnh là gì?
**Mức độ:** `Junior`

Thứ tự chính xác là: applicationWillEnterForeground được gọi trước (trước khi ứng dụng trở nên active), sau đó là applicationDidBecomeActive. Đối với iOS 13+, các phương thức tương đương của SceneDelegate là sceneWillEnterForeground và sceneDidBecomeActive. Hiểu thứ tự này cho phép đặt việc khởi tạo đúng chỗ: khôi phục trạng thái trong applicationWillEnterForeground và tiếp tục các thao tác trong applicationDidBecomeActive.

### #110. Làm thế nào để xử lý các thông báo push nhận được ở nền?
**Mức độ:** `Junior`

Các thông báo push nhận được ở nền phải được xử lý trong userNotificationCenter(_:willPresent:withCompletionHandler:) hoặc userNotificationCenter(_:didReceive:withCompletionHandler:). UIApplicationDelegate cũng xử lý application(_:didReceiveRemoteNotification:fetchCompletionHandler:) cho các lệnh gọi từ xa. Điều quan trọng là triển khai một chiến lược làm mới ở nền (Background Modes) nếu nội dung phải được tải xuống trước khi hiển thị.

### #111. Phương pháp tốt nhất để giải phóng các tài nguyên tốn kém là gì?
**Mức độ:** `Junior`

Giải phóng các tài nguyên tốn kém (kết nối mạng, truy cập camera, vị trí) trong applicationDidEnterBackground để tiết kiệm pin và dữ liệu. Tuy nhiên, đối với một số tài nguyên (phát âm thanh ở nền), các ngoại lệ có thể áp dụng qua Background Modes. Khởi tạo lại tài nguyên trong applicationDidBecomeActive hoặc sceneDidBecomeActive. Sử dụng mẫu try-finally để đảm bảo giải phóng ngay cả khi có lỗi.

### #112. Làm thế nào để quản lý nhiều scene trên iPad với iOS 13+?
**Mức độ:** `Junior`

Trong iOS 13+, iPad hỗ trợ nhiều scene của cùng một ứng dụng (kéo và thả từ dock). Mỗi scene có UIWindowScene và vòng đời riêng thông qua SceneDelegate. Để quản lý nhiều scene: triển khai sceneWillConnect để tạo một UIWindow mới, duy trì danh sách các scene đang hoạt động và triển khai application(_:configurationForConnectingSceneSession:options:) để cấu hình các phiên mới. Mỗi scene có thể có trạng thái và giao diện người dùng riêng.

### #113. Khi nào nên gọi setMinimumBackgroundFetchInterval?
**Mức độ:** `Junior`

setMinimumBackgroundFetchInterval nên được gọi trong application(_:didFinishLaunchingWithOptions:) để cấu hình tần suất làm mới ở nền tối thiểu (Background Fetch). Sử dụng UIApplicationBackgroundFetchIntervalMinimum cho việc làm mới thường xuyên nhất hoặc một khoảng thời gian tính bằng giây. Hệ điều hành quyết định thời điểm chính xác dựa trên pin, mức sử dụng và thói quen người dùng thông qua machine learning. Phương thức này không đảm bảo việc thực thi, nó đặt một tùy chọn. Quan trọng: API này đã lỗi thời trong iOS 13+ và được thay thế bằng framework BackgroundTasks cho các ứng dụng mới.

### #114. Làm thế nào để xử lý việc lưu trạng thái với backgroundTasks trong iOS 13+?
**Mức độ:** `Junior`

Trong iOS 13+, sử dụng framework BackgroundTasks cho các tác vụ ở nền. Trong application(_:didFinishLaunchingWithOptions:), đăng ký BGProcessingTaskRequest cho các tác vụ dài (vài phút) và BGAppRefreshTaskRequest cho việc làm mới nhanh (~30 giây). Trong applicationDidEnterBackground, gửi các tác vụ được yêu cầu qua BGTaskScheduler. Triển khai các handler để thực thi logic và gọi setTaskCompletedWithSuccess để báo hiệu hoàn tất. Điều này thay thế Background Fetch cũ. Quan trọng: cấu hình các định danh tác vụ trong Info.plist dưới BGTaskSchedulerPermittedIdentifiers.

### #115. Phương pháp tốt để quản lý bộ nhớ trong các chuyển đổi trạng thái là gì?
**Mức độ:** `Junior`

Để quản lý bộ nhớ: triển khai applicationDidReceiveMemoryWarning (đã lỗi thời nhưng đôi khi vẫn dùng) hoặc quan sát UIApplicationDidReceiveMemoryWarningNotification trong mỗi UIViewController. Trong applicationDidEnterBackground, giải phóng các cache (NSCache, hình ảnh SDWebImage) và các hình ảnh không thiết yếu để giảm dấu chân bộ nhớ. Trong applicationDidBecomeActive, xây dựng lại dữ liệu cần thiết. Sử dụng weak reference cho các delegate và quan sát các thông báo hệ thống. Profiling bằng Instruments (Allocations, Leaks) để xác định rò rỉ và sự tích lũy bộ nhớ. Các ứng dụng sử dụng quá nhiều bộ nhớ sẽ bị hệ thống kết thúc trước tiên.

### #116. Làm thế nào để hỗ trợ các URL scheme tùy chỉnh khi khởi chạy?
**Mức độ:** `Junior`

Để hỗ trợ các URL scheme tùy chỉnh: khai báo scheme trong Info.plist (CFBundleURLSchemes) với một tên duy nhất. Trong application(_:open:options:), kiểm tra sourceApplication và url.scheme để xử lý tùy chỉnh. Khi khởi chạy, các URL này được truyền qua application(_:didFinishLaunchingWithOptions:) với khóa UIApplicationLaunchOptionsURLKey. Triển khai logic định tuyến để phân tích URL (URLComponents) và điều hướng đến đích đúng. Trong iOS 13+, sử dụng scene(_:openURLContexts:) trong SceneDelegate cho các URL scheme. Quan trọng: xác thực nguồn gốc URL để ngăn chặn các cuộc tấn công deep link.

### #117. Sự khác biệt giữa sceneWillResignActive và sceneDidEnterBackground là gì?
**Mức độ:** `Junior`

sceneWillResignActive được gọi khi scene chuyển từ active sang inactive (gián đoạn tạm thời như cuộc gọi điện thoại). sceneDidEnterBackground được gọi khi scene rời tiền cảnh. Thứ tự là: sceneWillResignActive → (tùy chọn) sceneWillEnterForeground → sceneDidEnterBackground. Dùng sceneWillResignActive cho các thao tác nhanh (tạm dừng hoạt ảnh) và sceneDidEnterBackground cho các thao tác nặng (lưu trạng thái).

### #118. Làm thế nào để xử lý khả năng tương thích vòng đời cho iOS 12 và các phiên bản cũ hơn?
**Mức độ:** `Junior`

Để hỗ trợ iOS 12 và cũ hơn, hãy triển khai UIApplicationDelegate vì SceneDelegate chỉ tồn tại từ iOS 13 trở đi. Triển khai cả hai bộ phương thức: các phương thức cũ (applicationWillEnterForeground, applicationDidEnterBackground) vẫn tiếp tục hoạt động trong iOS 13+. Sử dụng kiểm tra phiên bản với @available(iOS 13.0, *) hoặc biên dịch có điều kiện (#if available) để tránh lỗi. Trên thực tế: duy trì UIApplicationDelegate để tương thích và áp dụng SceneDelegate dần dần. Để đơn giản, một số ứng dụng tiếp tục chỉ sử dụng UIApplicationDelegate bằng cách vô hiệu hóa các scene qua Info.plist (UIApplicationSceneManifest).
