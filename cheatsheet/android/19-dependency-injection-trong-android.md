# 19. Dependency Injection trong Android

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 15
- **Phân bố mức độ:** Junior: 0 | Mid-level: 15 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#433** (`Mid-level`) — Dependency Injection (DI) là gì?
- **#434** (`Mid-level`) — Hilt là gì?
- **#435** (`Mid-level`) — Annotation @HiltAndroidApp dùng để làm gì?
- **#436** (`Mid-level`) — Annotation @AndroidEntryPoint dùng để làm gì?
- **#437** (`Mid-level`) — Annotation @Inject dùng để làm gì?
- **#438** (`Mid-level`) — @Module trong Hilt/Dagger là gì?
- **#439** (`Mid-level`) — Sự khác biệt giữa @Provides và @Binds là gì?
- **#440** (`Mid-level`) — Annotation @Singleton dùng để làm gì?
- **#441** (`Mid-level`) — @ViewModelScoped dùng để làm gì?
- **#442** (`Mid-level`) — Các annotation Qualifier dùng để làm gì?
- **#443** (`Mid-level`) — Koin là gì?
- **#444** (`Mid-level`) — Component trong Dagger/Hilt là gì?
- **#445** (`Mid-level`) — Annotation nào tích hợp ViewModel với Hilt để thực hiện dependency injection?
- **#446** (`Mid-level`) — Làm thế nào để cài đặt một Hilt module vào một component cụ thể?
- **#447** (`Mid-level`) — Entry Point trong Hilt là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #433. Dependency Injection (DI) là gì?
**Mức độ:** `Mid-level`

Dependency Injection là một mẫu thiết kế cung cấp các phụ thuộc của một lớp từ bên ngoài thay vì tạo chúng bên trong. Điều này cải thiện khả năng kiểm thử, tính mô-đun và giảm sự liên kết giữa các thành phần.

### #434. Hilt là gì?
**Mức độ:** `Mid-level`

Hilt là một thư viện DI xây dựng trên Dagger 2, được thiết kế đặc biệt cho Android. Nó đơn giản hóa cấu hình DI với các annotation tiêu chuẩn và tự động quản lý các thành phần Android (Activities, Fragments, ViewModels).

### #435. Annotation @HiltAndroidApp dùng để làm gì?
**Mức độ:** `Mid-level`

@HiltAndroidApp được áp dụng trên lớp Application và kích hoạt việc sinh code của Hilt. Nó tạo ra component gốc của ứng dụng và cho phép dependency injection trong toàn bộ app. Bắt buộc để sử dụng Hilt.

### #436. Annotation @AndroidEntryPoint dùng để làm gì?
**Mức độ:** `Mid-level`

@AndroidEntryPoint đánh dấu các lớp Android (Activity, Fragment, Service, BroadcastReceiver) để kích hoạt dependency injection. Nó tạo ra một component Hilt cho lớp này và cho phép sử dụng @Inject trong các trường của nó.

### #437. Annotation @Inject dùng để làm gì?
**Mức độ:** `Mid-level`

@Inject yêu cầu Hilt/Dagger inject một dependency. Có thể dùng trên constructor (constructor injection), field (field injection) hoặc method. Constructor injection được khuyến nghị.

### #438. @Module trong Hilt/Dagger là gì?
**Mức độ:** `Mid-level`

@Module là một lớp cung cấp các dependency mà Hilt không thể tự động xây dựng (interface, class bên thứ ba, cấu hình cụ thể). Nó chứa các phương thức @Provides hoặc @Binds.

### #439. Sự khác biệt giữa @Provides và @Binds là gì?
**Mức độ:** `Mid-level`

@Provides được dùng khi bạn cần tạo hoặc cấu hình một instance thủ công trong một hàm có triển khai. Ngược lại, @Binds chỉ đơn giản liên kết một interface với implementation của nó bằng hàm trừu tượng. @Binds thường hiệu quả hơn vì sinh ít code hơn.

### #440. Annotation @Singleton dùng để làm gì?
**Mức độ:** `Mid-level`

@Singleton yêu cầu Hilt/Dagger chỉ khởi tạo một dependency một lần trong suốt vòng đời của ứng dụng. Instance duy nhất này được tái sử dụng ở bất cứ nơi nào nó được inject. Đặc biệt hữu ích cho các thành phần như Repositories, API client hoặc database.

### #441. @ViewModelScoped dùng để làm gì?
**Mức độ:** `Mid-level`

@ViewModelScoped chỉ ra rằng thời gian sống của một dependency được gắn với một ViewModel. Một instance duy nhất được tạo cho mỗi ViewModel và tự động hủy khi ViewModel bị xóa. Điều này hữu ích để liên kết các dependency (như UseCases) với một ViewModel cụ thể mà không cần tạo lại không cần thiết.

### #442. Các annotation Qualifier dùng để làm gì?
**Mức độ:** `Mid-level`

Qualifier cho phép phân biệt nhiều dependency cùng kiểu. Ví dụ, hai String khác nhau hoặc hai instance Retrofit. Tạo annotation tùy chỉnh với @Qualifier.

### #443. Koin là gì?
**Mức độ:** `Mid-level`

Koin là một thư viện DI nhẹ cho Kotlin, không có sinh code. Sử dụng code Kotlin thuần (DSL) để khai báo dependency. Đơn giản hơn Hilt/Dagger nhưng ít kiểm tra tại compile-time hơn.

### #444. Component trong Dagger/Hilt là gì?
**Mức độ:** `Mid-level`

Component là một đồ thị phụ thuộc được Dagger/Hilt tạo ra, kết nối các module với các lớp cần dependency. Nó điều phối injection bằng cách xây dựng các đối tượng cần thiết và inject chúng khi cần. Hilt tự động tạo ra một hệ thống phân cấp component cho Activity, Fragment, ViewModel và nhiều hơn nữa.

### #445. Annotation nào tích hợp ViewModel với Hilt để thực hiện dependency injection?
**Mức độ:** `Mid-level`

Sử dụng @HiltViewModel để yêu cầu Hilt xử lý việc tạo và inject một ViewModel. Constructor sau đó có thể nhận dependency tự động qua @Inject.

### #446. Làm thế nào để cài đặt một Hilt module vào một component cụ thể?
**Mức độ:** `Mid-level`

Dùng @InstallIn với component mong muốn: @InstallIn(SingletonComponent::class) cho cấp app, @InstallIn(ActivityComponent::class) cho Activity, @InstallIn(ViewModelComponent::class) cho ViewModel, v.v.

### #447. Entry Point trong Hilt là gì?
**Mức độ:** `Mid-level`

Entry Point cho phép inject dependency vào các lớp không phải Android (WorkManager, ContentProvider) không thể dùng @AndroidEntryPoint. Tạo một interface với @EntryPoint và @InstallIn, sau đó truy xuất qua EntryPointAccessors.
