# 18. Workflow Component

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#365** (`Mid-level`) — Workflow trong Symfony là gì?
- **#366** (`Mid-level`) — Sự khác biệt chính giữa Workflow và State Machine trong Symfony là gì?
- **#367** (`Mid-level`) — Làm thế nào để định nghĩa type của Workflow trong cấu hình YAML của Symfony?
- **#368** (`Mid-level`) — Place là gì trong ngữ cảnh của component Workflow của Symfony?
- **#369** (`Mid-level`) — Làm thế nào để định nghĩa một transition trong cấu hình Workflow của Symfony?
- **#370** (`Mid-level`) — Vai trò của marking store trong component Workflow là gì?
- **#371** (`Mid-level`) — Sử dụng method nào để kiểm tra xem một transition có khả thi hay không mà không áp dụng nó?
- **#372** (`Mid-level`) — Làm thế nào để áp dụng một transition cho một đối tượng trong component Workflow?
- **#373** (`Mid-level`) — Guard event trong component Workflow của Symfony là gì?
- **#374** (`Mid-level`) — Thứ tự dispatch các sự kiện trong một transition Workflow là gì?
- **#375** (`Mid-level`) — Làm thế nào để lắng nghe một sự kiện guard cho một transition cụ thể của một workflow được đặt tên?
- **#376** (`Mid-level`) — Làm thế nào để cấu hình marking store cho một entity Doctrine với nhiều trạng thái có thể có?
- **#377** (`Mid-level`) — Làm thế nào để lấy danh sách các transition khả dụng cho một đối tượng nhất định?
- **#378** (`Mid-level`) — Làm thế nào để vô hiệu hóa một số sự kiện khi áp dụng một transition?
- **#379** (`Mid-level`) — Làm thế nào để thêm metadata vào một Place hoặc Transition trong cấu hình Workflow?
- **#380** (`Mid-level`) — Làm thế nào để sử dụng PHP Enums để định nghĩa các Place của workflow trong Symfony 7?
- **#381** (`Mid-level`) — Làm thế nào để chặn một transition trong một guard event và cung cấp thông báo lỗi giải thích?
- **#382** (`Mid-level`) — Làm thế nào để inject service Workflow phù hợp vào một controller hoặc service của Symfony?

---

## Câu hỏi & Câu trả lời nhanh

### #365. Workflow trong Symfony là gì?
**Mức độ:** `Mid-level`

Workflow trong Symfony là một mô hình quy trình định nghĩa các bước (places) và hành động (transitions) mà một đối tượng có thể đi theo. Nó quản lý các luồng phức tạp nơi một đối tượng có thể tồn tại đồng thời ở nhiều state, khác với state machine. Workflow dựa trên các khái niệm mạng Petri và phù hợp với các quy trình nghiệp vụ có đường đi song song.

### #366. Sự khác biệt chính giữa Workflow và State Machine trong Symfony là gì?
**Mức độ:** `Mid-level`

Sự khác biệt cơ bản nằm ở số lượng state đồng thời có thể có. Một State Machine chỉ cho phép một state hoạt động tại một thời điểm (single_state), lý tưởng cho các luồng tuyến tính như vòng đời của một đơn hàng. Một Workflow cho phép nhiều state đồng thời (multiple_state), phù hợp với các quy trình song song như việc xác thực tài liệu bởi nhiều phòng ban.

### #367. Làm thế nào để định nghĩa type của Workflow trong cấu hình YAML của Symfony?
**Mức độ:** `Mid-level`

Type của workflow được định nghĩa thông qua tùy chọn type trong cấu hình YAML dưới framework.workflows.[name]. Hai giá trị khả dĩ là workflow để cho phép nhiều state đồng thời, hoặc state_machine để chỉ cho phép một state hoạt động. Lựa chọn này tự động ảnh hưởng đến type của marking store được sử dụng.

### #368. Place là gì trong ngữ cảnh của component Workflow của Symfony?
**Mức độ:** `Mid-level`

Một place đại diện cho một state khả dĩ mà một đối tượng có thể ở trong workflow. Các places được định nghĩa trong cấu hình và tạo thành các bước khác nhau của quy trình, như draft, review, published. Đối tượng phải luôn ở trong ít nhất một place, được định nghĩa bởi initial_marking lúc đầu.

### #369. Làm thế nào để định nghĩa một transition trong cấu hình Workflow của Symfony?
**Mức độ:** `Mid-level`

Một transition được định nghĩa dưới khóa transitions với một tên duy nhất, một điểm xuất phát (from) và một điểm đích (to). Phần from có thể là một place đơn lẻ hoặc một mảng các place khả dĩ, cho phép transition từ nhiều trạng thái. Phần to định nghĩa các place đích sau transition.

### #370. Vai trò của marking store trong component Workflow là gì?
**Mức độ:** `Mid-level`

marking store chịu trách nhiệm lưu trữ trạng thái hiện tại (marking) của một đối tượng trong workflow. Nó định nghĩa cách thức và nơi trạng thái được lưu trên đối tượng, thường thông qua một property. Kiểu method sử dụng getter/setter của một property của đối tượng để đọc và ghi trạng thái hiện tại.

### #371. Sử dụng method nào để kiểm tra xem một transition có khả thi hay không mà không áp dụng nó?
**Mức độ:** `Mid-level`

Method can() của service Workflow kiểm tra xem một transition có khả dụng cho một đối tượng nhất định hay không mà không thực thi nó. Nó trả về một giá trị boolean và xét đến trạng thái hiện tại của đối tượng, các place xuất phát của transition và các guard đã định nghĩa. Điều này cho phép hiển thị có điều kiện các nút hành động trên giao diện người dùng.

### #372. Làm thế nào để áp dụng một transition cho một đối tượng trong component Workflow?
**Mức độ:** `Mid-level`

Phương thức apply() của service Workflow thực thi một transition trên một đối tượng. Nó nhận đối tượng và tên transition làm tham số, xác minh rằng transition là khả thi, cập nhật marking thông qua marking store, và dispatch các sự kiện liên quan. Một LogicException sẽ được ném ra nếu transition không được phép.

### #373. Guard event trong component Workflow của Symfony là gì?
**Mức độ:** `Mid-level`

Guard event là một sự kiện đặc biệt được dispatch trong các lời gọi can(), apply() và getEnabledTransitions(). Nó cho phép chặn một transition một cách động thông qua setBlocked(true) dựa trên logic nghiệp vụ tùy chỉnh. Guard được đánh giá trước bất kỳ transition nào và cho phép triển khai các quy tắc xác thực phức tạp.

### #374. Thứ tự dispatch các sự kiện trong một transition Workflow là gì?
**Mức độ:** `Mid-level`

Thứ tự các sự kiện trong một transition là: guard (xác thực), leave (rời khỏi place hiện tại), transition (trong khi thay đổi), enter (vào place mới), entered (sau khi cập nhật marking). Thứ tự này cho phép can thiệp ở từng bước của quá trình transition.

### #375. Làm thế nào để lắng nghe một sự kiện guard cho một transition cụ thể của một workflow được đặt tên?
**Mức độ:** `Mid-level`

Để lắng nghe một guard cho một transition cụ thể, hãy sử dụng định dạng workflow.[workflow_name].guard.[transition_name]. Ví dụ, workflow.blog_publishing.guard.to_review chỉ nhắm đến transition to_review của workflow blog_publishing. Các sự kiện tổng quát hơn như workflow.guard hoặc workflow.[name].guard cũng tồn tại.

### #376. Làm thế nào để cấu hình marking store cho một entity Doctrine với nhiều trạng thái có thể có?
**Mức độ:** `Mid-level`

Đối với một workflow cho phép nhiều trạng thái đồng thời, thuộc tính phải có kiểu JSON hoặc array trong Doctrine. Marking store kiểu method với một thuộc tính array lưu trữ các place dưới dạng cặp khóa-giá trị. Cấu hình ngầm sử dụng kiểu multiple_state khi type là workflow.

### #377. Làm thế nào để lấy danh sách các transition khả dụng cho một đối tượng nhất định?
**Mức độ:** `Mid-level`

Phương thức getEnabledTransitions() trả về một mảng các Transition objects đại diện cho tất cả các transition hiện có thể thực hiện cho đối tượng. Phương thức này xem xét trạng thái hiện tại của đối tượng và đánh giá các guards cho từng transition tiềm năng, loại bỏ những transition bị chặn.

### #378. Làm thế nào để vô hiệu hóa một số sự kiện khi áp dụng một transition?
**Mức độ:** `Mid-level`

Phương thức apply() chấp nhận tham số context thứ ba với các hằng số như Workflow::DISABLE_ANNOUNCE_EVENT hoặc Workflow::DISABLE_LEAVE_EVENT. Điều này cho phép vô hiệu hóa sự kiện một cách có chọn lọc cho một transition cụ thể, hữu ích để tối ưu hiệu năng hoặc tránh các tác dụng phụ trong một số trường hợp.

### #379. Làm thế nào để thêm metadata vào một Place hoặc Transition trong cấu hình Workflow?
**Mức độ:** `Mid-level`

Metadata được thêm vào thông qua khóa metadata bên dưới một place hoặc transition. Chúng cho phép lưu trữ thông tin bổ sung như mô tả, màu sắc để trực quan hóa, hoặc nhãn tùy chỉnh. Metadata này có thể truy cập qua các phương thức getMetadata() trên đối tượng Place và Transition.

### #380. Làm thế nào để sử dụng PHP Enums để định nghĩa các Place của workflow trong Symfony 7?
**Mức độ:** `Mid-level`

Symfony 7 hỗ trợ PHP Enums một cách nguyên bản trong cấu hình YAML thông qua cú pháp !php/enum. Các place có thể được định nghĩa bằng places: !php/enum App\Enumeration\Status và các transition tham chiếu giá trị enum theo cách tương tự. Điều này cải thiện type-safety và tính năng tự động hoàn thành của IDE.

### #381. Làm thế nào để chặn một transition trong một guard event và cung cấp thông báo lỗi giải thích?
**Mức độ:** `Mid-level`

Trong listener của guard, gọi setBlocked(true, 'message') trên GuardEvent. Tham số đầu tiên chặn transition, tham số thứ hai cung cấp lời giải thích có thể lấy được qua getBlockedReason(). Điều này cho phép hiển thị thông báo rõ ràng cho người dùng giải thích lý do hành động không khả dụng.

### #382. Làm thế nào để inject service Workflow phù hợp vào một controller hoặc service của Symfony?
**Mức độ:** `Mid-level`

Service Workflow có thể được inject thông qua type-hint WorkflowInterface với tên workflow trong một Target attribute. Ví dụ, với blog_publishing: WorkflowInterface $blogPublishingWorkflow. Symfony sử dụng autowiring để inject đúng workflow dựa trên quy ước đặt tên hoặc cấu hình rõ ràng.
