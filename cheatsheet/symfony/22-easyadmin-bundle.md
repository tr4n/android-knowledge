# 22. EasyAdmin Bundle

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#437** (`Mid-level`) — Vai trò chính của EasyAdmin trong một ứng dụng Symfony là gì?
- **#438** (`Mid-level`) — Cần kế thừa lớp nào để tạo một Dashboard Controller trong EasyAdmin 4?
- **#439** (`Mid-level`) — Phương thức nào cho phép cấu hình các field hiển thị trong danh sách entity của một CRUD Controller?
- **#440** (`Mid-level`) — Làm thế nào để tạo một liên kết đến CRUD Controller trong menu Dashboard của EasyAdmin?
- **#441** (`Mid-level`) — Loại field nào nên được sử dụng để hiển thị một mối quan hệ ManyToOne trong form EasyAdmin?
- **#442** (`Mid-level`) — Làm thế nào để thêm một action tùy chỉnh trên trang index của một CRUD Controller?
- **#443** (`Mid-level`) — Phương thức nào nên được sử dụng để lọc các kết quả hiển thị trong danh sách của một CRUD Controller?
- **#444** (`Mid-level`) — Làm thế nào để cấu hình các bộ lọc tìm kiếm có sẵn trong giao diện quản trị EasyAdmin?
- **#445** (`Mid-level`) — Phương thức nào cho phép tùy chỉnh template Twig của một trang CRUD cụ thể?
- **#446** (`Mid-level`) — Làm thế nào để hạn chế quyền truy cập vào một CRUD Controller cho người dùng có một vai trò cụ thể?
- **#447** (`Mid-level`) — Nên sử dụng loại field nào để cho phép tải lên tệp trong một biểu mẫu EasyAdmin?
- **#448** (`Mid-level`) — Làm thế nào để tạo một submenu trong điều hướng Dashboard EasyAdmin?
- **#449** (`Mid-level`) — Làm thế nào để tùy chỉnh hiển thị một field trong chế độ xem chi tiết của một entity EasyAdmin?
- **#450** (`Mid-level`) — Phương thức nào cho phép sửa đổi một entity trước khi lưu trữ trong một CRUD Controller EasyAdmin?
- **#451** (`Mid-level`) — Làm thế nào để cấu hình phân trang trong danh sách entity của một CRUD Controller EasyAdmin?
- **#452** (`Mid-level`) — Làm thế nào để bật tự động hoàn thành AJAX cho một AssociationField có nhiều entity?
- **#453** (`Mid-level`) — Làm thế nào để định nghĩa thứ tự sắp xếp mặc định cho danh sách entity trong một CRUD Controller của EasyAdmin?
- **#454** (`Mid-level`) — Làm thế nào để triển khai một batch action để xử lý nhiều entity cùng lúc trong EasyAdmin?

---

## Câu hỏi & Câu trả lời nhanh

### #437. Vai trò chính của EasyAdmin trong một ứng dụng Symfony là gì?
**Mức độ:** `Mid-level`

EasyAdmin là một bundle Symfony tự động tạo ra một giao diện quản trị backend hoàn chỉnh để quản lý các entity Doctrine. Nó cung cấp chức năng CRUD sẵn dùng, một giao diện người dùng hiện đại và cấu hình linh hoạt thông qua PHP attribute hoặc file YAML. Khác với việc phát triển giao diện admin thủ công, EasyAdmin giảm đáng kể thời gian phát triển.

### #438. Cần kế thừa lớp nào để tạo một Dashboard Controller trong EasyAdmin 4?
**Mức độ:** `Mid-level`

Trong EasyAdmin 4, Dashboard Controller phải kế thừa AbstractDashboardController. Lớp abstract này cung cấp các phương thức cơ bản để cấu hình dashboard, bao gồm configureDashboard() cho các thiết lập chung và configureMenuItems() cho menu điều hướng. Dashboard là điểm vào của giao diện admin.

### #439. Phương thức nào cho phép cấu hình các field hiển thị trong danh sách entity của một CRUD Controller?
**Mức độ:** `Mid-level`

Phương thức configureFields() trong một CRUD Controller định nghĩa những field nào được hiển thị và chúng được cấu hình như thế nào. Phương thức này nhận một tham số pageName cho biết ngữ cảnh (index, detail, new, edit), cho phép hiển thị các field khác nhau tùy theo trang. Từ khóa yield được dùng để trả về các đối tượng Field đã cấu hình.

### #440. Làm thế nào để tạo một liên kết đến CRUD Controller trong menu Dashboard của EasyAdmin?
**Mức độ:** `Mid-level`

Phương thức MenuItem::linkToCrud() tạo một liên kết đến CRUD Controller trong menu. Nó nhận các tham số là nhãn menu, một icon tùy chọn và lớp entity được quản lý. EasyAdmin tự động phân giải CRUD Controller liên kết với entity. Cách tiếp cận này cho phép cấu hình menu theo kiểu khai báo và type-safe.

### #441. Loại field nào nên được sử dụng để hiển thị một mối quan hệ ManyToOne trong form EasyAdmin?
**Mức độ:** `Mid-level`

AssociationField là loại field được thiết kế để xử lý các mối quan hệ Doctrine trong EasyAdmin. Nó tự động phát hiện loại quan hệ (ManyToOne, OneToMany, ManyToMany) và hiển thị widget phù hợp. Đối với mối quan hệ ManyToOne, nó tạo ra một select dropdown. Các phương thức như autocomplete() tối ưu hóa các danh sách lớn với tìm kiếm AJAX.

### #442. Làm thế nào để thêm một action tùy chỉnh trên trang index của một CRUD Controller?
**Mức độ:** `Mid-level`

Phương thức configureActions() cho phép tùy chỉnh các action có sẵn trên mỗi trang CRUD. Để thêm một action tùy chỉnh, tạo một đối tượng Action bằng Action::new(), sau đó thêm nó bằng phương thức add() trên đối tượng Actions. Action có thể được liên kết với một URL, một route Symfony hoặc một phương thức của controller thông qua linkToCrudAction().

### #443. Phương thức nào nên được sử dụng để lọc các kết quả hiển thị trong danh sách của một CRUD Controller?
**Mức độ:** `Mid-level`

Phương thức createIndexQueryBuilder() cho phép sửa đổi QueryBuilder được sử dụng để lấy các entity trên trang index. Bằng cách override phương thức này, có thể thêm các điều kiện WHERE, join hoặc sắp xếp tùy chỉnh. Điều này cho phép, ví dụ, lọc các entity dựa trên người dùng đã đăng nhập hoặc loại trừ một số bản ghi nhất định.

### #444. Làm thế nào để cấu hình các bộ lọc tìm kiếm có sẵn trong giao diện quản trị EasyAdmin?
**Mức độ:** `Mid-level`

Phương thức configureFilters() trong một CRUD Controller định nghĩa các bộ lọc tìm kiếm có sẵn trên trang index. EasyAdmin cung cấp một số loại bộ lọc được định nghĩa sẵn như EntityFilter cho các quan hệ, ChoiceFilter cho các giá trị được định nghĩa sẵn, DateTimeFilter cho ngày tháng và BooleanFilter cho giá trị boolean. Các bộ lọc này tự động tạo ra giao diện người dùng phù hợp.

### #445. Phương thức nào cho phép tùy chỉnh template Twig của một trang CRUD cụ thể?
**Mức độ:** `Mid-level`

Phương thức configureCrud() cho phép định nghĩa các template tùy chỉnh cho mỗi trang CRUD thông qua các phương thức overrideTemplate() hoặc overrideTemplates(). Có thể ghi đè template cho các trang index, detail, new, edit và form. Các template tùy chỉnh phải kế thừa các template cơ sở của EasyAdmin và có thể sử dụng các block Twig để sửa đổi những phần cụ thể.

### #446. Làm thế nào để hạn chế quyền truy cập vào một CRUD Controller cho người dùng có một vai trò cụ thể?
**Mức độ:** `Mid-level`

Attribute #[IsGranted] của Symfony có thể được sử dụng ở cấp độ lớp CRUD Controller để hạn chế quyền truy cập toàn cục. Để kiểm soát chi tiết hơn, phương thức configureActions() cho phép định nghĩa quyền cho từng action với setPermission(). EasyAdmin tích hợp với hệ thống bảo mật của Symfony, hỗ trợ voter và biểu thức bảo mật.

### #447. Nên sử dụng loại field nào để cho phép tải lên tệp trong một biểu mẫu EasyAdmin?
**Mức độ:** `Mid-level`

ImageField và FileField là các loại field dành riêng cho việc tải lên tệp trong EasyAdmin. ImageField chuyên dùng cho hình ảnh có xem trước, trong khi FileField xử lý mọi loại tệp. Các field này sử dụng VichUploaderBundle hoặc cấu hình native để quản lý lưu trữ, với các phương thức như setBasePath() và setUploadDir() để cấu hình.

### #448. Làm thế nào để tạo một submenu trong điều hướng Dashboard EasyAdmin?
**Mức độ:** `Mid-level`

MenuItem::subMenu() tạo một phần tử menu thả xuống chứa các mục khác. Truyền label và biểu tượng làm tham số, sau đó dùng setSubItems() với một mảng MenuItem để định nghĩa các phần tử con. Cấu trúc này tổ chức menu theo các danh mục logic và cải thiện điều hướng trong các ứng dụng lớn.

### #449. Làm thế nào để tùy chỉnh hiển thị một field trong chế độ xem chi tiết của một entity EasyAdmin?
**Mức độ:** `Mid-level`

Phương thức formatValue() trên một đối tượng Field cho phép tùy chỉnh hiển thị giá trị. Nó nhận một closure với giá trị và entity làm tham số. Để kiểm soát hoàn toàn, setTemplatePath() có thể định nghĩa một template Twig tùy chỉnh. Phương thức onlyOnDetail() cho phép chỉ hiển thị field trên trang chi tiết.

### #450. Phương thức nào cho phép sửa đổi một entity trước khi lưu trữ trong một CRUD Controller EasyAdmin?
**Mức độ:** `Mid-level`

Phương thức persistEntity() có thể được ghi đè để thực thi logic tùy chỉnh trước khi tạo một entity. Tương tự, updateEntity() xử lý các sửa đổi. Các phương thức này nhận EntityManagerInterface và entity. Điều này cho phép thiết lập giá trị mặc định, lưu tệp, gửi thông báo hoặc thực hiện xác thực nghiệp vụ trước khi flush().

### #451. Làm thế nào để cấu hình phân trang trong danh sách entity của một CRUD Controller EasyAdmin?
**Mức độ:** `Mid-level`

Phương thức configureCrud() cho phép định nghĩa các tham số phân trang qua setPaginatorPageSize() cho số mục mỗi trang và setPaginatorRangeSize() cho số trang được hiển thị. setPaginatorFetchJoinCollection() cũng có thể tối ưu các truy vấn có join. Các tham số này cải thiện hiệu năng và trải nghiệm người dùng.

### #452. Làm thế nào để bật tự động hoàn thành AJAX cho một AssociationField có nhiều entity?
**Mức độ:** `Mid-level`

Phương thức autocomplete() trên AssociationField bật tìm kiếm AJAX thay vì tải tất cả các entity vào một select. EasyAdmin sau đó thực hiện các yêu cầu khi người dùng gõ. Việc tìm kiếm có thể được tùy chỉnh bằng setQueryBuilder() để thay đổi tiêu chí lọc hoặc giới hạn kết quả trả về.

### #453. Làm thế nào để định nghĩa thứ tự sắp xếp mặc định cho danh sách entity trong một CRUD Controller của EasyAdmin?
**Mức độ:** `Mid-level`

Phương thức setDefaultSort() trong configureCrud() định nghĩa cách sắp xếp mặc định của danh sách. Nó nhận một mảng kết hợp trong đó key là tên trường và value là hướng ('ASC' hoặc 'DESC'). Có thể sắp xếp nhiều cột bằng cách thêm nhiều cặp key/value. Cách sắp xếp này được áp dụng khi tải trang index ban đầu.

### #454. Làm thế nào để triển khai một batch action để xử lý nhiều entity cùng lúc trong EasyAdmin?
**Mức độ:** `Mid-level`

Để tạo một batch action, sử dụng Action::new() với phương thức addBatchAction() trong configureActions(). Action phải được liên kết với một phương thức của controller thông qua linkToCrudAction(). Phương thức này nhận một BatchActionDto chứa ID của các entity đã chọn. EasyAdmin tự động xử lý giao diện với các checkbox chọn trên danh sách.
