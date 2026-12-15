# 14. Console & Commands

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#287** (`Mid-level`) — Lớp cơ sở nào cần được kế thừa để tạo một console command tùy chỉnh trong Symfony?
- **#288** (`Mid-level`) — Thuộc tính PHP nào cho phép cấu hình một command Symfony theo cách khai báo kể từ PHP 8?
- **#289** (`Mid-level`) — Sự khác biệt cơ bản giữa argument và option trong một command console của Symfony là gì?
- **#290** (`Mid-level`) — Method nào của command chứa logic chính cần thực thi?
- **#291** (`Mid-level`) — Làm thế nào để định nghĩa một argument bắt buộc trong một command Symfony?
- **#292** (`Mid-level`) — Nên sử dụng hằng số nào cho một option chấp nhận giá trị tùy chọn?
- **#293** (`Mid-level`) — Làm thế nào để lấy giá trị của một argument tên là 'username' trong phương thức execute()?
- **#294** (`Mid-level`) — Nên dùng lớp helper nào để hiển thị thanh tiến trình trong một lệnh?
- **#295** (`Mid-level`) — Lợi ích chính của việc dùng SymfonyStyle cho đầu ra console là gì?
- **#296** (`Mid-level`) — Làm thế nào để đặt một câu hỏi tương tác cho người dùng với SymfonyStyle?
- **#297** (`Mid-level`) — Giá trị nào nên được trả về từ execute() để cho biết thành công?
- **#298** (`Mid-level`) — Làm thế nào để hiển thị một bảng được định dạng trong console với SymfonyStyle?
- **#299** (`Mid-level`) — Nên sử dụng helper nào để xác thực đầu vào của người dùng với các quy tắc tùy chỉnh?
- **#300** (`Mid-level`) — Làm thế nào để định nghĩa một tùy chọn có thể lặp lại nhiều lần (ví dụ: --tag=a --tag=b)?
- **#301** (`Mid-level`) — Làm thế nào để thực thi một lệnh khác từ bên trong một lệnh hiện có?
- **#302** (`Mid-level`) — Nên dùng phương thức nào để ẩn dữ liệu nhập của người dùng khi yêu cầu mật khẩu?
- **#303** (`Mid-level`) — Làm thế nào để định nghĩa một alias (tên thay thế) cho một Command của Symfony?
- **#304** (`Mid-level`) — Phương thức nào cho phép thực thi mã khởi tạo trước execute() nhưng sau khi xác thực input?

---

## Câu hỏi & Câu trả lời nhanh

### #287. Lớp cơ sở nào cần được kế thừa để tạo một console command tùy chỉnh trong Symfony?
**Mức độ:** `Mid-level`

Để tạo một console command trong Symfony, lớp Command của thành phần Console phải được kế thừa. Lớp này cung cấp tất cả các phương thức cần thiết để định nghĩa tên, mô tả, đối số và tùy chọn của lệnh, cũng như phương thức execute() chứa logic nghiệp vụ. Thuộc tính #[AsCommand] cho phép cấu hình lệnh theo cách khai báo.

### #288. Thuộc tính PHP nào cho phép cấu hình một command Symfony theo cách khai báo kể từ PHP 8?
**Mức độ:** `Mid-level`

Thuộc tính #[AsCommand] được giới thiệu trong Symfony 6 cho phép cấu hình command theo cách khai báo. Nó nhận tên command làm đối số đầu tiên và tùy chọn một mô tả. Điều này thay thế cấu hình trong method configure() đối với các thông tin cơ bản, giúp mã dễ đọc và ngắn gọn hơn, đồng thời vẫn cho phép dùng configure() cho các cấu hình phức tạp hơn.

### #289. Sự khác biệt cơ bản giữa argument và option trong một command console của Symfony là gì?
**Mức độ:** `Mid-level`

Một argument là một giá trị theo vị trí, bắt buộc hoặc tùy chọn, được truyền trực tiếp sau tên command (ví dụ: app:user:create john). Một option được tiền tố bằng -- (hoặc -) và có thể có giá trị hoặc là một flag boolean (ví dụ: --verbose, --format=json). Các argument có thứ tự và được xác định theo vị trí, trong khi các option có thể xuất hiện theo bất kỳ thứ tự nào.

### #290. Method nào của command chứa logic chính cần thực thi?
**Mức độ:** `Mid-level`

Method execute() là điểm vào cho logic nghiệp vụ của command. Nó nhận hai tham số: InputInterface để truy cập các arguments và options, và OutputInterface để ghi ra console. Nó phải trả về một exit code (0 cho thành công, giá trị khác cho lỗi). Các hằng số Command::SUCCESS và Command::FAILURE giúp quản lý mã trả về dễ dàng hơn.

### #291. Làm thế nào để định nghĩa một argument bắt buộc trong một command Symfony?
**Mức độ:** `Mid-level`

Để định nghĩa một argument bắt buộc, hãy dùng method addArgument() với InputArgument::REQUIRED làm mode. Theo mặc định, các arguments là tùy chọn. Tham số đầu tiên là tên argument, tham số thứ hai là mode (REQUIRED, OPTIONAL, IS_ARRAY), tham số thứ ba là mô tả, và tham số thứ tư là giá trị mặc định (chỉ dành cho các arguments tùy chọn).

### #292. Nên sử dụng hằng số nào cho một option chấp nhận giá trị tùy chọn?
**Mức độ:** `Mid-level`

InputOption::VALUE_OPTIONAL cho phép định nghĩa một option có thể dùng kèm hoặc không kèm giá trị. Ví dụ --format có thể dùng đơn lẻ (dùng giá trị mặc định) hoặc kèm giá trị --format=json. Điều này khác với VALUE_REQUIRED vốn yêu cầu một giá trị, VALUE_NONE cho cờ boolean, và VALUE_IS_ARRAY để chấp nhận nhiều giá trị.

### #293. Làm thế nào để lấy giá trị của một argument tên là 'username' trong phương thức execute()?
**Mức độ:** `Mid-level`

Phương thức getArgument() của đối tượng InputInterface lấy giá trị của một argument theo tên. Nó trả về null nếu argument không tồn tại hoặc không được cung cấp (và không có giá trị mặc định). Đối với option, phương thức tương đương là getOption(). Các phương thức này được dùng phổ biến nhất để truy cập dữ liệu nhập của người dùng.

### #294. Nên dùng lớp helper nào để hiển thị thanh tiến trình trong một lệnh?
**Mức độ:** `Mid-level`

ProgressBar là lớp chuyên dụng để hiển thị thanh tiến trình. Nó được khởi tạo với OutputInterface và tổng số bước. Các phương thức start(), advance() và finish() điều khiển hành vi của nó. Có thể tùy chỉnh định dạng bằng setFormat() và thêm thông tin ngữ cảnh bằng setMessage(). Thanh được cập nhật theo thời gian thực trong terminal.

### #295. Lợi ích chính của việc dùng SymfonyStyle cho đầu ra console là gì?
**Mức độ:** `Mid-level`

SymfonyStyle là một wrapper bao quanh InputInterface và OutputInterface, cung cấp các phương thức cấp cao để định dạng đầu ra một cách nhất quán và hấp dẫn. Nó cung cấp các phương thức như title(), section(), success(), error(), warning(), table(), ask(), confirm() tạo ra kết quả hiển thị chuyên nghiệp được chuẩn hóa. Điều này tránh phải xử lý thủ công các thẻ định dạng và đảm bảo trải nghiệm console đồng nhất.

### #296. Làm thế nào để đặt một câu hỏi tương tác cho người dùng với SymfonyStyle?
**Mức độ:** `Mid-level`

SymfonyStyle cung cấp một số phương thức để tương tác với người dùng: ask() cho các câu hỏi mở với câu trả lời tự do, confirm() cho các câu hỏi có/không trả về một boolean, choice() để chọn trong số các tùy chọn, và askHidden() cho đầu vào bị ẩn như mật khẩu. Các phương thức này chặn việc thực thi cho đến khi người dùng phản hồi.

### #297. Giá trị nào nên được trả về từ execute() để cho biết thành công?
**Mức độ:** `Mid-level`

Phương thức execute() phải trả về một số nguyên đại diện cho mã thoát. Quy ước POSIX định nghĩa 0 là thành công và bất kỳ giá trị nào khác là lỗi. Symfony cung cấp các hằng số Command::SUCCESS (0), Command::FAILURE (1) và Command::INVALID (2) để dễ đọc hơn. Các mã này cho phép các script shell phát hiện lệnh đã thành công hay thất bại.

### #298. Làm thế nào để hiển thị một bảng được định dạng trong console với SymfonyStyle?
**Mức độ:** `Mid-level`

Phương thức table() của SymfonyStyle nhận hai tham số: một mảng các tiêu đề và một mảng các hàng (mỗi hàng là một mảng các giá trị). Nó tự động tạo ra một bảng ASCII được định dạng tốt với đường viền và căn chỉnh. Để kiểm soát nhiều hơn, có thể sử dụng trực tiếp lớp Table với các phương thức setHeaders(), setRows(), render(). SymfonyStyle cũng cung cấp horizontalTable() để hiển thị theo chiều ngang.

### #299. Nên sử dụng helper nào để xác thực đầu vào của người dùng với các quy tắc tùy chỉnh?
**Mức độ:** `Mid-level`

Lớp Question cho phép định nghĩa các validator tùy chỉnh thông qua setValidator(). Validator là một callable nhận phản hồi và phải trả về giá trị đã được xác thực hoặc ném ra một ngoại lệ khi có lỗi. setMaxAttempts() giới hạn số lần thử. setNormalizer() cũng có thể được dùng để biến đổi phản hồi trước khi xác thực (ví dụ: trim, strtolower).

### #300. Làm thế nào để định nghĩa một tùy chọn có thể lặp lại nhiều lần (ví dụ: --tag=a --tag=b)?
**Mức độ:** `Mid-level`

Chế độ InputOption::VALUE_IS_ARRAY cho phép định nghĩa một tùy chọn chấp nhận nhiều giá trị. Mỗi lần tùy chọn xuất hiện sẽ thêm một giá trị vào mảng kết quả. Nó có thể được kết hợp với VALUE_REQUIRED hoặc VALUE_OPTIONAL. Khi đó getOption() sẽ trả về một mảng chứa tất cả các giá trị được cung cấp. Điều này hữu ích cho các bộ lọc, tag hoặc bất kỳ danh sách giá trị nào.

### #301. Làm thế nào để thực thi một lệnh khác từ bên trong một lệnh hiện có?
**Mức độ:** `Mid-level`

Để thực thi một lệnh khác, hãy dùng getApplication()->find('command:name') để lấy lệnh đó, rồi thực thi nó bằng run() và truyền vào một ArrayInput chứa các đối số/tùy chọn. Ngoài ra, kể từ Symfony 4.4, các lệnh có thể được inject trực tiếp dưới dạng service. Mã trả về của lệnh được gọi có thể được kiểm tra để xử lý lỗi.

### #302. Nên dùng phương thức nào để ẩn dữ liệu nhập của người dùng khi yêu cầu mật khẩu?
**Mức độ:** `Mid-level`

SymfonyStyle::askHidden() ẩn dữ liệu nhập của người dùng khi gõ, lý tưởng cho mật khẩu. Lớp Question cung cấp setHidden(true) cho cùng hiệu ứng. setHiddenFallback(false) vô hiệu hóa việc dự phòng sang nhập liệu hiển thị nếu việc ẩn không được hỗ trợ (điều này sẽ ném ra một exception). Các phương thức này dùng stty trên Unix và lời gọi hệ thống trên Windows.

### #303. Làm thế nào để định nghĩa một alias (tên thay thế) cho một Command của Symfony?
**Mức độ:** `Mid-level`

Alias cho phép gọi một command bằng nhiều tên khác nhau. Trong #[AsCommand], tham số aliases nhận một mảng các tên thay thế. Trong configure(), phương thức setAliases() thực hiện điều tương tự. Alias hữu ích cho khả năng tương thích ngược khi đổi tên command hoặc để cung cấp các lối tắt dễ nhớ. Phần trợ giúp của command tự động liệt kê các alias khả dụng.

### #304. Phương thức nào cho phép thực thi mã khởi tạo trước execute() nhưng sau khi xác thực input?
**Mức độ:** `Mid-level`

Phương thức initialize() được gọi sau khi đối số và tùy chọn được phân giải nhưng trước execute(). Nó cho phép chuẩn bị tài nguyên hoặc thực hiện các kiểm tra sơ bộ. Phương thức interact() được gọi giữa initialize() và execute() cho các tương tác bổ sung với người dùng. Các hook này cung cấp các điểm mở rộng để tùy chỉnh vòng đời của command.
