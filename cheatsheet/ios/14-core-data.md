# 14. Core Data

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#266** (`Mid-level`) — NSPersistentContainer trong Core Data là gì?
- **#267** (`Mid-level`) — Vai trò chính của NSManagedObjectContext là gì?
- **#268** (`Mid-level`) — NSManagedObject là gì?
- **#269** (`Mid-level`) — Làm thế nào để khởi tạo một NSFetchRequest để truy xuất các entity?
- **#270** (`Mid-level`) — Đối tượng nào chịu trách nhiệm giao tiếp với lớp lưu trữ?
- **#271** (`Mid-level`) — Cần áp dụng protocol nào để tạo một lớp con NSManagedObject tùy chỉnh?
- **#272** (`Mid-level`) — Tại sao sử dụng NSPredicate để lọc kết quả Core Data?
- **#273** (`Mid-level`) — Lợi ích của NSSortDescriptor trong NSFetchRequest là gì?
- **#274** (`Mid-level`) — Làm thế nào để định nghĩa mối quan hệ một-nhiều giữa hai entity Core Data?
- **#275** (`Mid-level`) — Hành vi của cascade delete trong Core Data là gì?
- **#276** (`Mid-level`) — Làm thế nào để sử dụng @FetchRequest trong SwiftUI để truy vấn Core Data?
- **#277** (`Mid-level`) — Sử dụng pattern nào để lưu các thay đổi Core Data mà không chặn giao diện?
- **#278** (`Mid-level`) — Tại sao Core Data phân biệt giữa migration nhẹ và migration nặng?
- **#279** (`Mid-level`) — Trường hợp sử dụng chính của NSBatchDeleteRequest là gì?
- **#280** (`Mid-level`) — Khi nào sử dụng NSBatchUpdateRequest thay vì cập nhật từng đối tượng?
- **#281** (`Mid-level`) — Tại sao xếp chồng các context parent-child trong Core Data?
- **#282** (`Mid-level`) — Làm thế nào để quản lý các thao tác Core Data với tính đồng thời thread-safe?
- **#283** (`Mid-level`) — Những rủi ro của một migration heavyweight được triển khai kém là gì?
- **#284** (`Mid-level`) — Tại sao giới hạn số lượng kết quả với fetchLimit trong NSFetchRequest?
- **#285** (`Mid-level`) — Làm thế nào để tối ưu hiệu năng Core Data cho các truy vấn phức tạp?
- **#286** (`Mid-level`) — Tác động của faultingObjects đến hiệu năng Core Data là gì?
- **#287** (`Mid-level`) — Làm thế nào để triển khai đúng cách việc đồng bộ với iCloud CloudKit từ Core Data?

---

## Câu hỏi & Câu trả lời nhanh

### #266. NSPersistentContainer trong Core Data là gì?
**Mức độ:** `Mid-level`

NSPersistentContainer đóng gói toàn bộ Core Data stack bao gồm NSPersistentStoreCoordinator, NSManagedObjectContext và NSPersistentStore. Nó đơn giản hóa việc khởi tạo bằng cách tự động quản lý các cấu hình và giảm mã boilerplate so với cách tiếp cận thủ công cũ. Sử dụng NSPersistentContainer là phương pháp được khuyến nghị kể từ iOS 10 để thiết lập Core Data nhanh chóng và thread-safe.

### #267. Vai trò chính của NSManagedObjectContext là gì?
**Mức độ:** `Mid-level`

NSManagedObjectContext hoạt động như một vùng nháp trong bộ nhớ giữa ứng dụng và lớp lưu trữ bền vững. Nó quản lý các thao tác CRUD, theo dõi mọi thay đổi với undo/redo và điều phối việc lưu vào persistent store. Một context được gắn với một queue cụ thể và không bao giờ được chia sẻ giữa các thread. Sử dụng perform() cho mọi tương tác thread-safe.

### #268. NSManagedObject là gì?
**Mức độ:** `Mid-level`

NSManagedObject là lớp cơ sở cho tất cả các đối tượng bền vững trong Core Data. Nó đại diện cho một instance duy nhất của một entity được định nghĩa trong mô hình dữ liệu với một objectID duy nhất. NSManagedObject tự động quản lý các thuộc tính qua KVC, các mối quan hệ hai chiều và trạng thái đối tượng (inserted, updated, deleted) bên trong context. Tạo lớp con của NSManagedObject cho phép thêm logic nghiệp vụ.

### #269. Làm thế nào để khởi tạo một NSFetchRequest để truy xuất các entity?
**Mức độ:** `Mid-level`

Khởi tạo NSFetchRequest bằng cách chỉ định tên entity, rồi thực thi trên context với context.fetch(request). NSFetchRequest cho phép định nghĩa predicate để lọc, NSSortDescriptor để sắp xếp và fetchLimit để giới hạn kết quả. Đây là cơ chế tiêu chuẩn và hiệu quả để truy vấn cơ sở dữ liệu Core Data.

### #270. Đối tượng nào chịu trách nhiệm giao tiếp với lớp lưu trữ?
**Mức độ:** `Mid-level`

NSPersistentStoreCoordinator quản lý giao tiếp giữa NSManagedObjectContext và bộ lưu trữ bền vững (NSPersistentStore). Nó điều phối quyền truy cập đồng thời vào các store SQLite, nhị phân hoặc in-memory và đảm bảo tính nhất quán dữ liệu bằng lock. Tất cả các context phải sử dụng cùng một coordinator để truy cập cùng dữ liệu và hưởng lợi từ các tối ưu hóa. NSPersistentContainer tự động tạo coordinator.

### #271. Cần áp dụng protocol nào để tạo một lớp con NSManagedObject tùy chỉnh?
**Mức độ:** `Mid-level`

Tạo một lớp con kế thừa trực tiếp từ NSManagedObject mà không cần protocol bắt buộc. Xcode tự động tạo các lớp con với các thuộc tính chính xác qua Core Data Model Editor bằng cách chọn Class Definition. Thêm các phương thức tùy chỉnh, thuộc tính tính toán hoặc logic xác thực vào lớp con làm phong phú mô hình và tập trung hóa logic nghiệp vụ.

### #272. Tại sao sử dụng NSPredicate để lọc kết quả Core Data?
**Mức độ:** `Mid-level`

NSPredicate lọc dữ liệu trực tiếp ở cấp cơ sở dữ liệu SQLite thay vì trong bộ nhớ sau khi truy xuất đầy đủ. Điều này giảm đáng kể dữ liệu được truyền, bộ nhớ tiêu thụ và cải thiện thời gian phản hồi. Sử dụng NSPredicate với các biểu thức như NSPredicate(format: "name == %@", value) tối ưu hiệu năng và làm cho mã dễ đọc hơn so với lọc thủ công.

### #273. Lợi ích của NSSortDescriptor trong NSFetchRequest là gì?
**Mức độ:** `Mid-level`

NSSortDescriptor định nghĩa thứ tự sắp xếp kết quả trực tiếp ở cấp cơ sở dữ liệu SQLite với index. Điều này tránh việc tải toàn bộ dữ liệu vào bộ nhớ rồi mới sắp xếp. Sử dụng NSSortDescriptor(key: "name", ascending: true) cải thiện hiệu năng và cho phép sắp xếp phức tạp theo nhiều khóa theo tầng. Thiết yếu cho UITableView và các danh sách đã sắp xếp.

### #274. Làm thế nào để định nghĩa mối quan hệ một-nhiều giữa hai entity Core Data?
**Mức độ:** `Mid-level`

Sử dụng Core Data Model Editor để tạo một mối quan hệ kiểu to-many. Bắt buộc thêm một mối quan hệ nghịch đảo (inverse) để Core Data tự động duy trì tính nhất quán hai chiều. Các mối quan hệ nghịch đảo cho phép Core Data lan truyền thay đổi và tuân thủ các quy tắc xóa như cascade delete.

### #275. Hành vi của cascade delete trong Core Data là gì?
**Mức độ:** `Mid-level`

Quy tắc cascade delete tự động xóa tất cả các đối tượng được liên kết khi đối tượng cha bị xóa khỏi context. Điều này duy trì tính toàn vẹn tham chiếu của cơ sở dữ liệu. Sử dụng cascade delete thay vì xử lý xóa thủ công giúp giảm lỗi và đơn giản hóa logic nghiệp vụ. Có các quy tắc khác như nullify (đặt mối quan hệ về nil) hoặc deny (chặn xóa nếu còn mối quan hệ).

### #276. Làm thế nào để sử dụng @FetchRequest trong SwiftUI để truy vấn Core Data?
**Mức độ:** `Mid-level`

@FetchRequest là một property wrapper của SwiftUI thực thi một NSFetchRequest và tự động quan sát các thay đổi trong Core Data. Kết quả được cập nhật theo thời gian thực khi dữ liệu thay đổi trong context. Sử dụng @FetchRequest loại bỏ nhu cầu dùng NSFetchedResultsController và đơn giản hóa đáng kể việc tích hợp Core Data với SwiftUI cho các danh sách và view phản ứng.

### #277. Sử dụng pattern nào để lưu các thay đổi Core Data mà không chặn giao diện?
**Mức độ:** `Mid-level`

Tạo một background context với newBackgroundContext() hoặc performBackgroundTask() trên NSPersistentContainer cho các thao tác lưu nặng. Main context viewContext vẫn ở main thread để cập nhật UI. Đồng bộ các thay đổi giữa các context qua thông báo NSManagedObjectContextDidSave hoặc sử dụng parent-child context để tự động hợp nhất các sửa đổi.

### #278. Tại sao Core Data phân biệt giữa migration nhẹ và migration nặng?
**Mức độ:** `Mid-level`

Migration nhẹ là tự động cho các thay đổi đơn giản như thêm một thuộc tính, đổi tên một entity hoặc thay đổi kiểu của thuộc tính. Migration nặng yêu cầu mã tùy chỉnh với NSMappingModel cho các phép biến đổi phức tạp như hợp nhất các entity hoặc biến đổi dữ liệu. Ưu tiên migration nhẹ giúp giảm mã và lỗi.

### #279. Trường hợp sử dụng chính của NSBatchDeleteRequest là gì?
**Mức độ:** `Mid-level`

NSBatchDeleteRequest xóa trực tiếp các đối tượng trong cơ sở dữ liệu SQLite mà không tải chúng vào bộ nhớ. Thiết yếu để xóa hàng nghìn đối tượng một cách hiệu quả. Sử dụng NSBatchDeleteRequest thay vì lặp qua các đối tượng giảm đáng kể mức tiêu thụ bộ nhớ và cải thiện hiệu năng. Lưu ý, các quy tắc xóa như cascade không được áp dụng tự động với batch delete.

### #280. Khi nào sử dụng NSBatchUpdateRequest thay vì cập nhật từng đối tượng?
**Mức độ:** `Mid-level`

Sử dụng NSBatchUpdateRequest để cập nhật hàng trăm hoặc hàng nghìn đối tượng mà không tải chúng vào bộ nhớ. Cách tiếp cận này cải thiện đáng kể hiệu năng cho các cập nhật hàng loạt. NSBatchUpdateRequest thực thi trực tiếp ở cấp SQLite và vô hiệu hóa cache sau đó. Quan trọng: đặt resultType để lấy các objectID đã sửa đổi và làm mới UI đúng cách.

### #281. Tại sao xếp chồng các context parent-child trong Core Data?
**Mức độ:** `Mid-level`

Các context parent-child cho phép cô lập các thay đổi tạm thời. Một child context lưu vào parent thay vì trực tiếp xuống đĩa. Điều này cho phép hủy bỏ dễ dàng qua rollback mà không ảnh hưởng đến parent và lưu nhiều thay đổi một cách nguyên tử. Sử dụng các context lồng nhau là lý tưởng cho các biểu mẫu chỉnh sửa có chức năng hủy.

### #282. Làm thế nào để quản lý các thao tác Core Data với tính đồng thời thread-safe?
**Mức độ:** `Mid-level`

Mỗi context phải thực thi trên thread riêng của nó qua perform() cho async hoặc performAndWait() cho sync. Sử dụng perform() cho phép context quản lý queue nội bộ của nó một cách an toàn. Không bao giờ truy cập trực tiếp NSManagedObject hoặc context từ một thread khác. iOS 15+ hỗ trợ async/await với các phương thức perform(schedule:_) cho cú pháp hiện đại và an toàn.

### #283. Những rủi ro của một migration heavyweight được triển khai kém là gì?
**Mức độ:** `Mid-level`

Một migration nặng được triển khai kém có thể làm mất dữ liệu, làm hỏng cơ sở dữ liệu SQLite hoặc chặn người dùng trong khi cập nhật. Việc kiểm thử migration trên các bản sao production là rất quan trọng trước khi triển khai. Duy trì nhiều phiên bản mô hình cho rollback, ghi lại logic biến đổi và tạo bản sao lưu tự động sẽ giảm đáng kể rủi ro.

### #284. Tại sao giới hạn số lượng kết quả với fetchLimit trong NSFetchRequest?
**Mức độ:** `Mid-level`

fetchLimit giảm bộ nhớ sử dụng và cải thiện thời gian phản hồi bằng cách chỉ tải N kết quả đầu tiên cần thiết. Kết hợp với fetchOffset để bỏ qua kết quả, nó cho phép triển khai phân trang vô hạn hiệu quả. Sử dụng fetchLimit là thiết yếu cho các tập hợp lớn để tránh tải hàng nghìn đối tượng vào bộ nhớ một cách không cần thiết.

### #285. Làm thế nào để tối ưu hiệu năng Core Data cho các truy vấn phức tạp?
**Mức độ:** `Mid-level`

Sử dụng NSPredicate và NSSortDescriptor ở cấp cơ sở dữ liệu để lọc và sắp xếp trước khi tải vào bộ nhớ. Đặt fetchLimit để phân trang, bật index trong mô hình trên các thuộc tính thường được truy vấn và sử dụng returnsObjectsAsFaults để chỉ tải các định danh. NSFetchedResultsController tối ưu các bảng. Profiling với template Core Data của Instruments để xác định các truy vấn chậm.

### #286. Tác động của faultingObjects đến hiệu năng Core Data là gì?
**Mức độ:** `Mid-level`

Buộc các đối tượng trở thành fault với context.refresh(object, mergeChanges: false) giải phóng bộ nhớ của các thuộc tính mà không mất tham chiếu. Khi được truy cập lại, các đối tượng tự động được tải lại từ cơ sở dữ liệu SQLite. Sử dụng refreshAllObjects() hoặc faultingObjects giảm dấu chân bộ nhớ cho các ứng dụng xử lý khối lượng lớn. Các fault vẫn gắn với context và giữ objectID của chúng.

### #287. Làm thế nào để triển khai đúng cách việc đồng bộ với iCloud CloudKit từ Core Data?
**Mức độ:** `Mid-level`

Sử dụng NSPersistentCloudKitContainer thay vì NSPersistentContainer để bật đồng bộ iCloud CloudKit tự động. Cấu hình các entity trong mô hình và bật các capability CloudKit trong dự án Xcode. Container tự động quản lý các thay đổi cục bộ và từ xa với lịch sử đồng bộ. Xử lý xung đột bằng merge policy và theo dõi các thông báo NSPersistentCloudKitContainer.eventChangedNotification.
