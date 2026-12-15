# 21. Android Clean Architecture

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 21
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#465** (`Senior`) — 3 tầng chính của Clean Architecture là gì?
- **#466** (`Senior`) — Use Case trong Clean Architecture là gì?
- **#467** (`Senior`) — Repository pattern là gì?
- **#468** (`Senior`) — Các loại Data Sources trong Clean Architecture là gì?
- **#469** (`Senior`) — Sự khác biệt giữa Domain Models và Data Models là gì?
- **#470** (`Senior`) — Mappers được sử dụng để làm gì trong Clean Architecture?
- **#471** (`Senior`) — Dependency Rule trong Clean Architecture có ý nghĩa gì?
- **#472** (`Senior`) — Tầng Domain duy trì sự độc lập với framework như thế nào?
- **#473** (`Senior`) — Single Responsibility Principle (SRP) là gì?
- **#474** (`Senior`) — Những lợi ích của Clean Architecture cho việc kiểm thử là gì?
- **#475** (`Senior`) — Cấu trúc package được khuyến nghị cho Clean Architecture là gì?
- **#476** (`Senior`) — Lỗi được xử lý như thế nào trong Clean Architecture?
- **#477** (`Senior`) — Tầng Presentation chứa những gì?
- **#478** (`Senior`) — Tầng Domain chứa những gì?
- **#479** (`Senior`) — Tầng Data chứa những gì?
- **#480** (`Senior`) — Cách inject dependency trong Clean Architecture?
- **#481** (`Senior`) — Use Case tương tác với Repository như thế nào?
- **#482** (`Senior`) — Trong những trường hợp nào nên sử dụng Clean Architecture?
- **#483** (`Senior`) — Vai trò của ViewModel trong Clean Architecture là gì?
- **#484** (`Senior`) — Multi-module trong Android Clean Architecture là gì?
- **#485** (`Senior`) — Cách tổ chức kiến trúc theo feature modules?

---

## Câu hỏi & Câu trả lời nhanh

### #465. 3 tầng chính của Clean Architecture là gì?
**Mức độ:** `Senior`

Clean Architecture bao gồm 3 tầng: Presentation (UI, ViewModels), Domain (Use Cases, thực thể nghiệp vụ) và Data (repositories, data sources). Mỗi tầng có trách nhiệm riêng và chỉ phụ thuộc vào các tầng bên trong.

### #466. Use Case trong Clean Architecture là gì?
**Mức độ:** `Senior`

Use Case (hay Interactor) là một lớp đóng gói một hành động nghiệp vụ duy nhất của ứng dụng. Nó chứa logic nghiệp vụ cụ thể cho một trường hợp sử dụng và điều phối các lời gọi đến Repository. Ví dụ: LoginUseCase, GetUserProfileUseCase.

### #467. Repository pattern là gì?
**Mức độ:** `Senior`

Repository là một lớp trừu tượng cung cấp giao diện để truy cập dữ liệu, ẩn đi nguồn thực tế (API, DB cục bộ, cache). Nó điều phối các data sources khác nhau và trả về các thực thể Domain. Nó tập trung hóa logic truy cập dữ liệu.

### #468. Các loại Data Sources trong Clean Architecture là gì?
**Mức độ:** `Senior`

Có 3 loại Data Sources: Remote (API mạng), Local (cơ sở dữ liệu cục bộ Room) và Cache (bộ nhớ, SharedPreferences). Repository quyết định sử dụng nguồn nào dựa trên chiến lược (cache-first, network-first, v.v.).

### #469. Sự khác biệt giữa Domain Models và Data Models là gì?
**Mức độ:** `Senior`

Domain Models đại diện cho các thực thể nghiệp vụ thuần túy không phụ thuộc framework (ví dụ: User). Data Models được gắn với nguồn dữ liệu bằng các annotation (@Entity cho Room, @SerializedName cho Retrofit). Mappers được sử dụng để chuyển đổi giữa chúng.

### #470. Mappers được sử dụng để làm gì trong Clean Architecture?
**Mức độ:** `Senior`

Mappers (hay Converters) chuyển đổi Data Models thành Domain Models và ngược lại. Ví dụ: UserEntityMapper chuyển đổi UserEntity (Room) thành User (Domain). Điều này duy trì sự tách biệt giữa các tầng và tránh phụ thuộc giữa chúng.

### #471. Dependency Rule trong Clean Architecture có ý nghĩa gì?
**Mức độ:** `Senior`

Dependency Rule yêu cầu các phụ thuộc luôn hướng vào trong: các tầng bên ngoài (Data, Presentation) phụ thuộc vào tầng Domain, nhưng không bao giờ ngược lại. Điều này giữ cho Domain độc lập với framework hoặc triển khai.

### #472. Tầng Domain duy trì sự độc lập với framework như thế nào?
**Mức độ:** `Senior`

Tầng Domain chỉ sử dụng Kotlin thuần túy, không phụ thuộc vào Android, Room hay Retrofit. Nó chỉ biết đến các interface (ví dụ: UserRepository), được triển khai ở tầng Data. Điều này đảm bảo khả năng kiểm thử và tính độc lập.

### #473. Single Responsibility Principle (SRP) là gì?
**Mức độ:** `Senior`

SRP, một trong các nguyên tắc SOLID, quy định rằng một lớp chỉ nên có một trách nhiệm duy nhất và do đó chỉ có một lý do để thay đổi. Trong Clean Architecture, điều này có nghĩa là một Use Case chỉ nên xử lý một phần logic nghiệp vụ duy nhất, giúp mã dễ bảo trì và kiểm thử hơn.

### #474. Những lợi ích của Clean Architecture cho việc kiểm thử là gì?
**Mức độ:** `Senior`

Clean Architecture cải thiện đáng kể khả năng kiểm thử: 1) tầng Domain được viết bằng Kotlin thuần túy không phụ thuộc Android, cho phép kiểm thử JVM nhanh, 2) Use Cases được cách ly và dễ dàng kiểm thử đơn vị, 3) interface giúp mocking dễ dàng, và 4) sự tách biệt trách nhiệm rõ ràng đơn giản hóa kiểm thử có mục tiêu.

### #475. Cấu trúc package được khuyến nghị cho Clean Architecture là gì?
**Mức độ:** `Senior`

Cấu trúc theo tầng: domain/ (entities, usecases, interface repository), data/ (impl repository, datasources, models), presentation/ (ui, viewmodels). Thay thế: theo feature với các sub-package domain/data/presentation.

### #476. Lỗi được xử lý như thế nào trong Clean Architecture?
**Mức độ:** `Senior`

Trong Clean Architecture, lỗi chảy từ tầng Data đến Domain, rồi đến Presentation. Trong Domain, một sealed class (như Result<T> hoặc Resource<T>) đóng gói thành công hoặc thất bại. Repository bắt các exception và chuyển đổi chúng thành kết quả nghiệp vụ, mà Use Cases truyền đến ViewModel để UI có thể phản ánh trạng thái phù hợp.

### #477. Tầng Presentation chứa những gì?
**Mức độ:** `Senior`

Tầng Presentation chứa mọi thứ liên quan đến giao diện người dùng: Activities, Fragments, Composables, ViewModels, adapter RecyclerView, UI models. Nó quan sát Domain (thông qua ViewModels) và hiển thị dữ liệu.

### #478. Tầng Domain chứa những gì?
**Mức độ:** `Senior`

Tầng Domain chứa: Entities (mô hình nghiệp vụ thuần túy), Use Cases (logic nghiệp vụ), interface Repository (hợp đồng truy cập dữ liệu). Đây là lõi ứng dụng, độc lập với framework.

### #479. Tầng Data chứa những gì?
**Mức độ:** `Senior`

Tầng Data chứa: triển khai Repository (triển khai interface Domain), Data Sources (Remote API, Local DB), Data Models (với annotation framework), Mappers. Nó xử lý việc truy cập dữ liệu cụ thể.

### #480. Cách inject dependency trong Clean Architecture?
**Mức độ:** `Senior`

Sử dụng Hilt hoặc Dagger cho dependency injection. Tạo các module Hilt cho mỗi tầng: DataModule (cung cấp Retrofit, Room), DomainModule (cung cấp Use Cases), RepositoryModule (cung cấp Repository impl). Tuân thủ Dependency Rule.

### #481. Use Case tương tác với Repository như thế nào?
**Mức độ:** `Senior`

Use Case nhận instance Repository thông qua dependency injection (thường qua constructor). Sau đó gọi các phương thức của nó để lấy hoặc gửi dữ liệu trong khi áp dụng logic nghiệp vụ cụ thể. Use Case chỉ phụ thuộc vào interface của Repository, không phải triển khai cụ thể.

### #482. Trong những trường hợp nào nên sử dụng Clean Architecture?
**Mức độ:** `Senior`

Clean Architecture đặc biệt phù hợp cho các dự án vừa đến lớn, ứng dụng dài hạn, bối cảnh có nhiều đội hoặc các trường hợp yêu cầu cao về khả năng kiểm thử và bảo trì. Đối với ứng dụng nhỏ và đơn giản, kiến trúc nhẹ hơn như MVVM có thể đủ.

### #483. Vai trò của ViewModel trong Clean Architecture là gì?
**Mức độ:** `Senior`

ViewModel (tầng Presentation) điều phối các Use Cases, chuyển đổi kết quả Domain thành UI State và cung cấp LiveData/StateFlow cho View. Nó quản lý lifecycle và tồn tại qua các thay đổi cấu hình. Nó không chứa logic nghiệp vụ.

### #484. Multi-module trong Android Clean Architecture là gì?
**Mức độ:** `Senior`

Multi-module tách ứng dụng thành các module Gradle độc lập (:domain, :data, :presentation). Lợi ích: biên dịch song song nhanh hơn, thực thi phụ thuộc tại build-time, tái sử dụng, cách ly tầng nghiêm ngặt. Gradle ngăn :presentation phụ thuộc trực tiếp vào :data.

### #485. Cách tổ chức kiến trúc theo feature modules?
**Mức độ:** `Senior`

Tổ chức theo feature: :feature-login (domain, data, presentation), :feature-profile, v.v. Mỗi feature tự chủ với 3 tầng của nó. Lợi ích: khả năng mở rộng, quyền sở hữu theo đội, phát triển song song. Module :core-domain cho các thực thể dùng chung.
