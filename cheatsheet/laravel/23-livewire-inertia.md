# 23. Livewire & Inertia

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#453** (`Mid-level`) — Livewire trong ngữ cảnh của Laravel là gì?
- **#454** (`Mid-level`) — Sử dụng modifier nào với wire:model để kích hoạt cập nhật chỉ khi người dùng rời khỏi trường input?
- **#455** (`Mid-level`) — Mục đích của thuộc tính #[Modelable] trong một component con của Livewire là gì?
- **#456** (`Mid-level`) — Directive nào của Livewire cho phép hiển thị chỉ báo trực quan khi một trường có thay đổi chưa được lưu?
- **#457** (`Mid-level`) — Modifier nào của Livewire cho phép trì hoãn các yêu cầu mạng 250ms sau lần gõ phím cuối cùng của người dùng?
- **#458** (`Mid-level`) — Modifier .renderless làm gì trên một directive của Livewire như wire:click?
- **#459** (`Mid-level`) — Phương thức vòng đời nào của Livewire được thực thi trong quá trình khởi tạo component và nhận các tham số được truyền vào?
- **#460** (`Mid-level`) — Inertia.js trong ngữ cảnh của Laravel là gì?
- **#461** (`Mid-level`) — Sử dụng phương thức nào để điều hướng theo lập trình đến một trang khác với Inertia.js?
- **#462** (`Mid-level`) — Làm thế nào để chia sẻ dữ liệu trên tất cả các trang Inertia trong một ứng dụng Laravel?
- **#463** (`Mid-level`) — Tùy chọn 'only' trong router.visit() hoặc router.reload() với Inertia.js cho phép làm gì?
- **#464** (`Mid-level`) — Sự khác biệt giữa các tùy chọn 'only' và 'except' trong partial reload của Inertia là gì?
- **#465** (`Mid-level`) — Middleware nào của Laravel xử lý các yêu cầu Inertia theo mặc định và cung cấp các phương thức share() và version()?
- **#466** (`Mid-level`) — Inertia.js truyền dữ liệu từ máy chủ Laravel đến component frontend (React/Vue/Svelte) như thế nào?
- **#467** (`Mid-level`) — Sự khác biệt kiến trúc chính giữa Livewire và Inertia.js là gì?
- **#468** (`Mid-level`) — Trong trường hợp nào nên ưu tiên Livewire hơn Inertia.js cho một dự án Laravel?
- **#469** (`Mid-level`) — wire:model.live.debounce mang lại lợi thế hiệu suất nào cho một ứng dụng Livewire?
- **#470** (`Mid-level`) — Làm thế nào để tối ưu các yêu cầu Inertia.js khi lọc danh sách người dùng mà không tải lại tất cả props của trang?
- **#471** (`Mid-level`) — Điều gì xảy ra khi dùng wire:model mà không có bất kỳ modifier nào (.live, .blur, .debounce) trong Livewire?
- **#472** (`Mid-level`) — Trong Inertia.js, tại sao dùng router.reload() thay vì router.visit() để tải lại trang hiện tại?

---

## Câu hỏi & Câu trả lời nhanh

### #453. Livewire trong ngữ cảnh của Laravel là gì?
**Mức độ:** `Mid-level`

Livewire là một framework full-stack cho Laravel, cho phép xây dựng giao diện người dùng động và phản hồi hoàn toàn bằng PHP mà không cần viết nhiều JavaScript. Nó tự động xử lý giao tiếp giữa máy chủ và máy khách thông qua các yêu cầu AJAX, cho phép tạo ra các component tương tác tương tự các framework JavaScript hiện đại trong khi vẫn ở trong hệ sinh thái PHP/Laravel.

### #454. Sử dụng modifier nào với wire:model để kích hoạt cập nhật chỉ khi người dùng rời khỏi trường input?
**Mức độ:** `Mid-level`

Modifier .blur kích hoạt cập nhật Livewire chỉ khi người dùng rời khỏi trường (sự kiện blur), ví dụ bằng cách nhấp vào nơi khác hoặc dùng phím Tab. Điều này giảm số yêu cầu mạng so với .live vốn gửi một yêu cầu mỗi lần gõ phím. Nó hữu ích cho các biểu mẫu nơi không cần validation thời gian thực cho từng ký tự được nhập.

### #455. Mục đích của thuộc tính #[Modelable] trong một component con của Livewire là gì?
**Mức độ:** `Mid-level`

Thuộc tính #[Modelable] báo cho Livewire biết rằng một thuộc tính của component con cần được ràng buộc hai chiều với wire:model của component cha. Điều này cho phép tách các trường biểu mẫu thành các component có thể tái sử dụng trong khi vẫn duy trì đồng bộ trạng thái với component cha. Hiện tại, chỉ thuộc tính #[Modelable] đầu tiên trên mỗi component được hỗ trợ.

### #456. Directive nào của Livewire cho phép hiển thị chỉ báo trực quan khi một trường có thay đổi chưa được lưu?
**Mức độ:** `Mid-level`

Directive wire:dirty cho phép hiển thị hoặc ẩn các phần tử, hoặc áp dụng các lớp CSS, dựa trên việc một trường có thay đổi chưa được đồng bộ với máy chủ hay không. Bạn có thể nhắm đến một trường cụ thể bằng wire:target hoặc theo dõi tất cả các trường được ràng buộc. Nó hữu ích để cung cấp phản hồi trực quan cho người dùng trước khi đồng bộ dữ liệu, ví dụ hiển thị 'Thay đổi chưa được lưu' hoặc thay đổi màu viền của trường.

### #457. Modifier nào của Livewire cho phép trì hoãn các yêu cầu mạng 250ms sau lần gõ phím cuối cùng của người dùng?
**Mức độ:** `Mid-level`

Modifier wire:model.live.debounce.250ms trì hoãn việc gửi yêu cầu đến máy chủ cho đến khi người dùng ngừng gõ trong 250 mili giây. Điều này giảm đáng kể số lượng yêu cầu mạng trong khi vẫn mang lại trải nghiệm gần như thời gian thực. Nếu không có debounce, .live sẽ gửi một yêu cầu mỗi lần gõ phím, điều này không hiệu quả. Độ trễ 250ms có thể tùy chỉnh theo nhu cầu.

### #458. Modifier .renderless làm gì trên một directive của Livewire như wire:click?
**Mức độ:** `Mid-level`

Modifier .renderless yêu cầu Livewire thực thi hành động liên quan mà không thực hiện render lại component. Điều này hữu ích cho các hành động không có tác dụng phụ làm thay đổi template Blade, như tăng bộ đếm lượt xem hoặc ghi log. Nó cải thiện hiệu suất bằng cách tránh các lần render không cần thiết. Đây là phiên bản template tương đương với thuộc tính #[Renderless] hoặc phương thức skipRender().

### #459. Phương thức vòng đời nào của Livewire được thực thi trong quá trình khởi tạo component và nhận các tham số được truyền vào?
**Mức độ:** `Mid-level`

Phương thức mount() được thực thi một lần trong quá trình khởi tạo component, tương tự như một hàm khởi tạo của lớp. Nó nhận các tham số được truyền vào component và cho phép khởi tạo các thuộc tính. Khác với hydrate() vốn được thực thi ở mỗi yêu cầu tiếp theo, mount() chỉ chạy ở lần render đầu tiên. Đây là nơi lý tưởng để cấu hình trạng thái ban đầu của component trước khi hiển thị lần đầu.

### #460. Inertia.js trong ngữ cảnh của Laravel là gì?
**Mức độ:** `Mid-level`

Inertia.js là một framework cho phép xây dựng các ứng dụng một trang (SPA) hiện đại bằng cách sử dụng routing phía máy chủ và controller cổ điển của Laravel, mà không cần xây dựng một REST API riêng. Nó làm cầu nối giữa backend Laravel và các framework frontend JavaScript (React, Vue, Svelte), truyền dữ liệu qua các yêu cầu XHR trong khi vẫn duy trì kiến trúc MVC truyền thống.

### #461. Sử dụng phương thức nào để điều hướng theo lập trình đến một trang khác với Inertia.js?
**Mức độ:** `Mid-level`

Phương thức router.visit() cho phép điều hướng theo lập trình đến một URL thông qua yêu cầu XHR của Inertia, kích hoạt chuyển trang mà không cần tải lại toàn bộ. Nó hữu ích cho các điều hướng được kích hoạt bởi các sự kiện khác ngoài việc nhấp vào liên kết, như sau khi một hành động thành công hoặc sau khi người dùng tương tác. Nó chấp nhận các tùy chọn như only, except, method, data, v.v.

### #462. Làm thế nào để chia sẻ dữ liệu trên tất cả các trang Inertia trong một ứng dụng Laravel?
**Mức độ:** `Mid-level`

Middleware HandleInertiaRequests cung cấp phương thức share() cho phép định nghĩa dữ liệu dùng chung được tự động hợp nhất với props của mỗi trang. Điều này hữu ích cho dữ liệu toàn cục như người dùng đã xác thực, cài đặt ứng dụng, hoặc flash message. Dữ liệu này nên được dùng tiết kiệm vì nó được bao gồm trong mọi phản hồi, vì vậy hãy đặt namespace hợp lý để tránh xung đột với props của trang.

### #463. Tùy chọn 'only' trong router.visit() hoặc router.reload() với Inertia.js cho phép làm gì?
**Mức độ:** `Mid-level`

Tùy chọn only cho phép chỉ yêu cầu một tập con cụ thể của props từ máy chủ trong quá trình partial reload, bằng cách truyền một mảng các khóa props cần lấy. Điều này tối ưu hóa hiệu suất bằng cách giảm khối lượng dữ liệu được truyền, đặc biệt hữu ích để cập nhật một phần duy nhất của trang như danh sách người dùng mà không cần tải lại tất cả dữ liệu khác.

### #464. Sự khác biệt giữa các tùy chọn 'only' và 'except' trong partial reload của Inertia là gì?
**Mức độ:** `Mid-level`

Tùy chọn only chỉ định một mảng các props cần bao gồm (cách tiếp cận bao gồm), trong khi except chỉ định một mảng các props cần loại trừ (cách tiếp cận loại trừ). Ví dụ, only: ['users'] chỉ lấy users, trong khi except: ['users'] lấy tất cả props ngoại trừ users. Lựa chọn phụ thuộc vào ngữ cảnh: only thích hợp hơn khi muốn ít props, except khi muốn tất cả ngoại trừ một vài props.

### #465. Middleware nào của Laravel xử lý các yêu cầu Inertia theo mặc định và cung cấp các phương thức share() và version()?
**Mức độ:** `Mid-level`

Middleware HandleInertiaRequests được phát hành trong quá trình cài đặt adapter Inertia và phải được thêm vào nhóm middleware web. Nó cung cấp phương thức version() để quản lý versioning của asset, và share() để định nghĩa dữ liệu dùng chung trên tất cả các trang. Đây là điểm trung tâm để cấu hình hành vi toàn cục của Inertia trong ứng dụng Laravel.

### #466. Inertia.js truyền dữ liệu từ máy chủ Laravel đến component frontend (React/Vue/Svelte) như thế nào?
**Mức độ:** `Mid-level`

Inertia sử dụng các yêu cầu XHR (XMLHttpRequest) để lấy dữ liệu máy chủ dưới dạng JSON chứa tên component, props (dữ liệu), URL và phiên bản asset. Ở lần tải đầu tiên, dữ liệu được nhúng vào HTML ban đầu. Đối với các điều hướng tiếp theo, Inertia gửi các header đặc biệt (X-Inertia, X-Inertia-Version) và nhận một JSON mà frontend dùng để render component phù hợp.

### #467. Sự khác biệt kiến trúc chính giữa Livewire và Inertia.js là gì?
**Mức độ:** `Mid-level`

Livewire tạo HTML ở phía máy chủ và gửi đến máy khách (cách tiếp cận server-side rendering), trong khi Inertia chỉ gửi dữ liệu JSON đến máy khách, sau đó máy khách tạo HTML bằng một framework JavaScript (cách tiếp cận client-side rendering). Livewire cần ít JavaScript và nằm trong hệ sinh thái PHP, trong khi Inertia cần một framework frontend (React/Vue/Svelte) và chuyên môn JavaScript để tạo các component.

### #468. Trong trường hợp nào nên ưu tiên Livewire hơn Inertia.js cho một dự án Laravel?
**Mức độ:** `Mid-level`

Livewire được ưu tiên khi đội ngũ chủ yếu thành thạo PHP và muốn giảm thiểu JavaScript, hoặc cho các ứng dụng có nhiều logic nghiệp vụ phía máy chủ và các tương tác tương đối đơn giản. Nó cũng lý tưởng để thêm tính tương tác dần dần vào một ứng dụng Blade hiện có mà không cần viết lại hoàn toàn. Ngược lại, Inertia tốt hơn cho các UI phức tạp cần một hệ sinh thái JavaScript phong phú (thư viện component, state management) hoặc khi đội ngũ đã có chuyên môn về React/Vue/Svelte.

### #469. wire:model.live.debounce mang lại lợi thế hiệu suất nào cho một ứng dụng Livewire?
**Mức độ:** `Mid-level`

Debounce giảm đáng kể số lượng yêu cầu đến máy chủ bằng cách chờ người dùng ngừng gõ trước khi gửi cập nhật. Không có debounce, wire:model.live sẽ gửi một yêu cầu mỗi lần gõ phím, có thể tạo ra hàng chục yêu cầu cho một từ duy nhất. Với debounce (ví dụ 250ms), chỉ một yêu cầu được gửi 250ms sau lần gõ cuối cùng, giảm tải máy chủ và băng thông trong khi vẫn duy trì UX phản hồi nhanh.

### #470. Làm thế nào để tối ưu các yêu cầu Inertia.js khi lọc danh sách người dùng mà không tải lại tất cả props của trang?
**Mức độ:** `Mid-level`

Sử dụng partial reload với tùy chọn only để chỉ lấy prop users từ máy chủ. Ví dụ, router.visit('/users?status=active', { only: ['users'] }) hoặc thông qua một Link với :only="['users']". Cách này tránh tải lại không cần thiết các props khác của trang (menu, cài đặt, v.v.) và giảm đáng kể kích thước phản hồi cũng như thời gian xử lý của máy chủ trong mỗi lần lọc.

### #471. Điều gì xảy ra khi dùng wire:model mà không có bất kỳ modifier nào (.live, .blur, .debounce) trong Livewire?
**Mức độ:** `Mid-level`

Không có modifier, wire:model dùng hành vi mặc định tương đương với .blur: việc đồng bộ chỉ xảy ra khi người dùng rời khỏi trường (sự kiện blur). Điều này tránh các yêu cầu mạng quá mức trong khi nhập. Đối với các trường văn bản, đây thường là hành vi mong muốn. Nếu muốn đồng bộ thời gian thực, phải thêm .live một cách rõ ràng, có thể kèm .debounce để tối ưu hiệu suất.

### #472. Trong Inertia.js, tại sao dùng router.reload() thay vì router.visit() để tải lại trang hiện tại?
**Mức độ:** `Mid-level`

router.reload() là một lối tắt được thiết kế riêng để tải lại trang hiện tại mà không cần chỉ định URL hiện tại. Nó tự động sử dụng URL hiện tại và rõ ràng hơn về mặt ngữ nghĩa khi biểu thị việc làm mới. Hơn nữa, nó được tối ưu cho partial reload vì luôn tải lại cùng một component. Dùng router.visit(currentUrl) vẫn hoạt động nhưng sẽ dài dòng hơn và kém rõ ràng hơn về ý định của mã.
