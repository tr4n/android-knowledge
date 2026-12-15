# 29. Kiến trúc ứng dụng iOS

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#576** (`Senior`) — Ba lớp chính của Clean Architecture là gì?
- **#577** (`Senior`) — Dependency Rule trong Clean Architecture là gì?
- **#578** (`Senior`) — Vai trò của Use Case trong Clean Architecture là gì?
- **#579** (`Senior`) — Làm thế nào để kiểm thử một Use Case trong Clean Architecture?
- **#580** (`Senior`) — Khái niệm Entities trong Clean Architecture là gì?
- **#581** (`Senior`) — Sự khác biệt về tính độc lập với framework giữa Clean Architecture và MVC truyền thống là gì?
- **#582** (`Senior`) — Liệt kê năm thành phần của mẫu VIPER
- **#583** (`Senior`) — Làm rõ trách nhiệm của Presenter trong VIPER
- **#584** (`Senior`) — Luồng giao tiếp giữa View và Interactor trong VIPER là gì?
- **#585** (`Senior`) — Vai trò của Router trong VIPER là gì?
- **#586** (`Senior`) — Sự khác biệt giữa VIPER và mẫu Coordinator trong quản lý điều hướng là gì?
- **#587** (`Senior`) — Khi nào nên ưu tiên mẫu VIPER trong ứng dụng iOS?
- **#588** (`Senior`) — Kiến trúc mô-đun và các module tính năng trong iOS là gì?
- **#589** (`Senior`) — Tầm quan trọng của dependency injection trong kiến trúc mô-đun là gì?
- **#590** (`Senior`) — Ưu điểm và nhược điểm của container DI tập trung so với phân tán là gì?
- **#591** (`Senior`) — Các chiến lược để tránh phụ thuộc vòng giữa các module là gì?
- **#592** (`Senior`) — Sự khác biệt giữa mô-đun hóa theo lớp kỹ thuật và theo tính năng là gì?
- **#593** (`Senior`) — Khái niệm luồng dữ liệu một chiều trong kiến trúc iOS là gì?
- **#594** (`Senior`) — The Composable Architecture (TCA) và các nguyên tắc chính của nó là gì?
- **#595** (`Senior`) — TCA quản lý side effect và tính bất đồng bộ như thế nào?
- **#596** (`Senior`) — Các chiến lược kiểm thử cho kiến trúc phức tạp với TCA hoặc Clean Architecture là gì?
- **#597** (`Senior`) — Sự đánh đổi giữa độ phức tạp kiến trúc và lợi ích về khả năng bảo trì là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #576. Ba lớp chính của Clean Architecture là gì?
**Mức độ:** `Senior`

Clean Architecture tổ chức mã thành các lớp đồng tâm: Entities (logic nghiệp vụ), Use Cases (quy tắc ứng dụng) và Frameworks/Drivers (chi tiết triển khai). Các phụ thuộc phải luôn hướng vào trong, không bao giờ hướng ra ngoài. Cấu trúc này đảm bảo tính độc lập với framework và khả năng kiểm thử của logic nghiệp vụ.

### #577. Dependency Rule trong Clean Architecture là gì?
**Mức độ:** `Senior`

Dependency Rule quy định rằng các phụ thuộc của mã nguồn chỉ được hướng vào trong. Mã ở các lớp bên ngoài không bao giờ được tham chiếu bởi mã của lớp bên trong. Điều này bảo toàn tính độc lập của các quy tắc nghiệp vụ khỏi các chi tiết kỹ thuật và framework bên ngoài.

### #578. Vai trò của Use Case trong Clean Architecture là gì?
**Mức độ:** `Senior`

Use Case đóng gói các quy tắc đặc thù của ứng dụng, độc lập với framework. Nó điều phối các Entities, xác thực các yêu cầu và tạo ra các phản hồi. Mỗi Use Case đại diện cho một hành động cụ thể của người dùng đồng thời giữ logic nghiệp vụ tách biệt khỏi presentation và persistence.

### #579. Làm thế nào để kiểm thử một Use Case trong Clean Architecture?
**Mức độ:** `Senior`

Use Cases có thể kiểm thử được vì chúng chứa logic nghiệp vụ mà không phụ thuộc vào framework. Unit test có thể xác thực trực tiếp các quy tắc ứng dụng mà không cần mocking phức tạp hay tương tác UI. Điều này giúp kiểm thử nhanh, đáng tin cậy và dễ bảo trì. Các phụ thuộc bên ngoài được tiêm vào dưới dạng interface.

### #580. Khái niệm Entities trong Clean Architecture là gì?
**Mức độ:** `Senior`

Entities đại diện cho lớp trong cùng, đóng gói các quy tắc nghiệp vụ quan trọng. Các đối tượng này chứa logic không bao giờ thay đổi, độc lập với ngữ cảnh ứng dụng. Một Entity có thể tái sử dụng trên nhiều ứng dụng khác nhau và không thay đổi ngay cả khi Use Cases hoặc framework phát triển.

### #581. Sự khác biệt về tính độc lập với framework giữa Clean Architecture và MVC truyền thống là gì?
**Mức độ:** `Senior`

Trong MVC truyền thống, logic nghiệp vụ đan xen với framework. Entities và Use Cases của Clean Architecture cô lập logic, cho phép thay đổi framework mà không cần sửa đổi mã nghiệp vụ. Tính độc lập này cải thiện khả năng bảo trì, khả năng kiểm thử và tuổi thọ của dự án.

### #582. Liệt kê năm thành phần của mẫu VIPER
**Mức độ:** `Senior`

VIPER là viết tắt của View, Interactor, Presenter, Entity, Router. View hiển thị giao diện, Interactor quản lý logic nghiệp vụ, Presenter định dạng dữ liệu, Entity đại diện cho các đối tượng nghiệp vụ, và Router xử lý điều hướng. Mẫu có cấu trúc này thúc đẩy việc phân tách trách nhiệm và khả năng kiểm thử.

### #583. Làm rõ trách nhiệm của Presenter trong VIPER
**Mức độ:** `Senior`

Presenter nhận dữ liệu đã định dạng từ Interactor và chuyển đổi nó thành định dạng có thể hiển thị cho View. Nó chứa logic trình bày mà không tham chiếu đến công nghệ UI. Presenter vẫn có thể kiểm thử và độc lập với View, giao tiếp thông qua các interface được định nghĩa rõ ràng.

### #584. Luồng giao tiếp giữa View và Interactor trong VIPER là gì?
**Mức độ:** `Senior`

View không bao giờ giao tiếp trực tiếp với Interactor. View thông báo cho Presenter về các hành động của người dùng, Presenter ra lệnh cho Interactor thực thi logic nghiệp vụ. Interactor trả kết quả về cho Presenter, Presenter định dạng dữ liệu cho View. Sự gián tiếp này bảo toàn sự phân tách và giúp kiểm thử dễ dàng hơn.

### #585. Vai trò của Router trong VIPER là gì?
**Mức độ:** `Senior`

Router quản lý điều hướng giữa các màn hình và tạo các module VIPER liên quan. Nó giữ một tham chiếu đến ViewController và thực hiện các chuyển cảnh. Router quyết định module nào sẽ được khởi tạo dựa trên hành động. Điều này tập trung hóa logic điều hướng và đơn giản hóa việc sửa đổi luồng.

### #586. Sự khác biệt giữa VIPER và mẫu Coordinator trong quản lý điều hướng là gì?
**Mức độ:** `Senior`

VIPER bao gồm một Router ở cấp độ module, trong khi mẫu Coordinator sử dụng các đối tượng chuyên dụng để điều phối điều hướng toàn cục. Coordinator quản lý nhiều màn hình và các chuyển cảnh phức tạp, mang lại tính linh hoạt cao hơn cho các luồng phi tuyến tính. Coordinator phân tán hóa việc điều hướng.

### #587. Khi nào nên ưu tiên mẫu VIPER trong ứng dụng iOS?
**Mức độ:** `Senior`

VIPER phù hợp với các ứng dụng phức tạp có logic nghiệp vụ đáng kể và điều hướng phức tạp. Mẫu này áp đặt cấu trúc nhưng làm tăng độ phức tạp. Đối với các màn hình đơn giản hoặc nguyên mẫu nhanh, VIPER có thể bị thiết kế quá mức. VIPER tỏa sáng khi khả năng kiểm thử và khả năng bảo trì lâu dài là ưu tiên.

### #588. Kiến trúc mô-đun và các module tính năng trong iOS là gì?
**Mức độ:** `Senior`

Kiến trúc mô-đun chia ứng dụng thành các module độc lập, mỗi module đóng gói một tính năng. Các module tính năng chứa presentation, logic nghiệp vụ và persistence được cô lập. Điều này cho phép tái sử dụng, kiểm thử và làm việc song song. Các phụ thuộc giữa các module là rõ ràng và tối thiểu.

### #589. Tầm quan trọng của dependency injection trong kiến trúc mô-đun là gì?
**Mức độ:** `Senior`

Dependency injection tách rời các module bằng cách tiêm các phụ thuộc thay vì tạo chúng cục bộ. Điều này cho phép thay đổi triển khai mà không cần sửa đổi module tiêu thụ. Các module trở nên có thể kiểm thử thông qua việc tiêm mock. Kiến trúc vẫn linh hoạt và dễ bảo trì ngay cả với nhiều module.

### #590. Ưu điểm và nhược điểm của container DI tập trung so với phân tán là gì?
**Mức độ:** `Senior`

Container tập trung giúp dễ quản lý toàn cục nhưng tạo ra một điểm liên kết. Container phân tán mang lại tính mô-đun cao hơn nhưng làm tăng độ phức tạp. Lựa chọn phụ thuộc vào quy mô và độ phức tạp của dự án. Dự án nhỏ ưu tiên tập trung hóa, dự án lớn ưu tiên phân tán.

### #591. Các chiến lược để tránh phụ thuộc vòng giữa các module là gì?
**Mức độ:** `Senior`

Sử dụng các interface trừu tượng, các mẫu như Mediator hoặc Observer, và xác định hệ thống phân cấp phụ thuộc rõ ràng. Các module cấp thấp không bao giờ được phụ thuộc vào các module cấp cao. Kiểm tra đồ thị phụ thuộc thường xuyên. Kiến trúc mô-đun được thiết kế tốt sẽ tự nhiên ngăn ngừa các vòng lặp.

### #592. Sự khác biệt giữa mô-đun hóa theo lớp kỹ thuật và theo tính năng là gì?
**Mức độ:** `Senior`

Mô-đun hóa theo lớp tách Presentation, Business, Data nhưng tạo ra các phụ thuộc chéo. Mô-đun hóa theo tính năng đóng gói mọi thứ theo feature, cho phép tái sử dụng và phát triển. Đối với các dự án phức tạp đang phát triển, mô-đun hóa theo tính năng mang lại khả năng bảo trì tốt hơn.

### #593. Khái niệm luồng dữ liệu một chiều trong kiến trúc iOS là gì?
**Mức độ:** `Senior`

Luồng một chiều tổ chức dữ liệu lưu thông theo một hướng duy nhất: Action → Reducer → State → View. Điều này ngăn chặn các thay đổi không kiểm soát và giúp gỡ lỗi dễ dàng hơn. Mọi thay đổi state đều bắt nguồn từ một action rõ ràng. Mọi sửa đổi state đều đi qua reducer, đảm bảo tính dự đoán được.

### #594. The Composable Architecture (TCA) và các nguyên tắc chính của nó là gì?
**Mức độ:** `Senior`

TCA là một framework iOS cấu trúc các ứng dụng với State, Action, Reducer và Environment. Các tính năng kết hợp lại để tạo thành một ứng dụng. TCA thực thi luồng một chiều và khuyến khích sự kết hợp. Mỗi reducer có thể kiểm thử độc lập. TCA tập trung hóa side effect và điều hướng.

### #595. TCA quản lý side effect và tính bất đồng bộ như thế nào?
**Mức độ:** `Senior`

TCA tập trung hóa side effect trong Environment được tiêm bởi Reducer. Side effect trả về các effect có thể kết hợp kích hoạt các action. Điều này giúp side effect có thể kiểm thử mà không cần phụ thuộc bên ngoài. Tính bất đồng bộ được quản lý qua các tổ hợp effect khai báo.

### #596. Các chiến lược kiểm thử cho kiến trúc phức tạp với TCA hoặc Clean Architecture là gì?
**Mức độ:** `Senior`

Unit test xác thực các reducer và use case một cách độc lập. Integration test kết hợp các module. Snapshot test cho UI. Mock các phụ thuộc. TCA giúp dễ kiểm thử reducer. Clean Architecture cô lập logic nghiệp vụ. Cả hai cách tiếp cận đều ưu tiên kiến trúc có thể kiểm thử.

### #597. Sự đánh đổi giữa độ phức tạp kiến trúc và lợi ích về khả năng bảo trì là gì?
**Mức độ:** `Senior`

Các kiến trúc phức tạp làm tăng chi phí ban đầu nhưng giảm nợ kỹ thuật về lâu dài. Clean Architecture và TCA đòi hỏi kỷ luật nhưng mang lại khả năng kiểm thử. Đối với các dự án nhỏ, độ phức tạp này có thể quá mức. Quyết định phụ thuộc vào quy mô, đội ngũ và vòng đời dự kiến của dự án.
