# 29. Phát triển CLI

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#598** (`Senior`) — Vai trò chính của package flag trong Go là gì?
- **#599** (`Senior`) — Làm thế nào để định nghĩa một flag string với package flag và lấy giá trị của nó?
- **#600** (`Senior`) — Sự khác biệt giữa flag.String và flag.StringVar là gì?
- **#601** (`Senior`) — Nên dùng exit code nào khi một ứng dụng CLI gặp lỗi đối số không hợp lệ?
- **#602** (`Senior`) — Lợi thế chính của Cobra so với package flag chuẩn là gì?
- **#603** (`Senior`) — Làm thế nào để đọc dữ liệu từ stdin trong một ứng dụng CLI Go?
- **#604** (`Senior`) — Sự khác biệt giữa việc ghi vào os.Stdout và os.Stderr là gì?
- **#605** (`Senior`) — Vai trò của Viper trong việc phát triển ứng dụng CLI Go là gì?
- **#606** (`Senior`) — Làm thế nào để cấu trúc một ứng dụng CLI Go với nhiều subcommand theo cách dễ bảo trì?
- **#607** (`Senior`) — Làm thế nào để triển khai một thanh tiến trình cho một thao tác dài trong CLI?
- **#608** (`Senior`) — Làm thế nào để kiểm thử một lệnh CLI đọc từ os.Stdin?
- **#609** (`Senior`) — Làm thế nào để tạo shell completion tự động với Cobra?
- **#610** (`Senior`) — Làm thế nào để xử lý các tín hiệu ngắt (Ctrl+C) trong một ứng dụng CLI Go?
- **#611** (`Senior`) — Làm thế nào để phát hiện một CLI đang chạy trong terminal tương tác hay trong một pipe?
- **#612** (`Senior`) — Thực hành tốt nhất để hiển thị các thông báo lỗi trong CLI là gì?
- **#613** (`Senior`) — Làm thế nào để triển khai một chế độ verbose tùy chọn trong CLI Go?
- **#614** (`Senior`) — Viper xử lý mức ưu tiên giữa các nguồn cấu hình khác nhau như thế nào?
- **#615** (`Senior`) — Làm thế nào để kiểm thử một ứng dụng CLI hoàn chỉnh bằng cách chạy tệp nhị phân đã biên dịch?
- **#616** (`Senior`) — Làm thế nào để hiển thị màu sắc trong CLI trong khi vẫn tương thích với các terminal không hỗ trợ ANSI?
- **#617** (`Senior`) — Làm thế nào để triển khai một xác nhận tương tác (y/n) trong CLI Go?

---

## Câu hỏi & Câu trả lời nhanh

### #598. Vai trò chính của package flag trong Go là gì?
**Mức độ:** `Senior`

Package flag cung cấp một API đơn giản để phân tích các đối số dòng lệnh. Nó cho phép định nghĩa các flag với các kiểu được định nghĩa sẵn (string, int, bool, v.v.) và tự động xử lý việc phân tích và xác thực. Package này là một phần của thư viện chuẩn và phù hợp cho các CLI đơn giản.

### #599. Làm thế nào để định nghĩa một flag string với package flag và lấy giá trị của nó?
**Mức độ:** `Senior`

Hàm flag.String trả về một con trỏ tới giá trị của flag. Sau khi gọi flag.Parse(), có thể truy cập giá trị bằng cách dereference con trỏ. Cũng có thể dùng flag.StringVar để liên kết trực tiếp với một biến đã tồn tại.

### #600. Sự khác biệt giữa flag.String và flag.StringVar là gì?
**Mức độ:** `Senior`

flag.String cấp phát một biến mới và trả về con trỏ tới nó, trong khi flag.StringVar liên kết flag với một biến đã tồn tại được truyền qua địa chỉ. StringVar hữu ích khi biến cần được định nghĩa ở cấp package hoặc khi muốn tránh dereference.

### #601. Nên dùng exit code nào khi một ứng dụng CLI gặp lỗi đối số không hợp lệ?
**Mức độ:** `Senior`

Theo quy ước Unix, mã 0 cho biết thành công, 1 là lỗi chung, và 2 là lỗi sử dụng sai (đối số không hợp lệ). Các quy ước này quan trọng cho việc tích hợp với các shell script và pipeline. Go dùng os.Exit() để kết thúc với một mã cụ thể.

### #602. Lợi thế chính của Cobra so với package flag chuẩn là gì?
**Mức độ:** `Senior`

Cobra cung cấp một framework hoàn chỉnh để tạo các CLI với các subcommand lồng nhau (như git commit, docker run). Nó tự động tạo trợ giúp, shell completion và tích hợp với Viper cho cấu hình. Package flag không hỗ trợ subcommand một cách tự nhiên.

### #603. Làm thế nào để đọc dữ liệu từ stdin trong một ứng dụng CLI Go?
**Mức độ:** `Senior`

os.Stdin là một io.Reader đại diện cho đầu vào chuẩn. Có thể dùng nó với bufio.Scanner để đọc từng dòng, hoặc với io.ReadAll để đọc toàn bộ nội dung. Cách tiếp cận này cho phép hỗ trợ các pipeline Unix (echo data | myapp).

### #604. Sự khác biệt giữa việc ghi vào os.Stdout và os.Stderr là gì?
**Mức độ:** `Senior`

os.Stdout dành cho đầu ra bình thường của chương trình (kết quả), trong khi os.Stderr được dành riêng cho các thông báo lỗi và chẩn đoán. Sự phân tách này cho phép chuyển hướng kết quả vào một tệp trong khi vẫn thấy lỗi trên màn hình, điều thiết yếu cho các pipeline Unix.

### #605. Vai trò của Viper trong việc phát triển ứng dụng CLI Go là gì?
**Mức độ:** `Senior`

Viper là một thư viện quản lý cấu hình hỗ trợ nhiều nguồn: tệp (JSON, YAML, TOML), biến môi trường, flag dòng lệnh, và remote config. Nó tích hợp liền mạch với Cobra và cho phép một hệ thống phân cấp cấu hình với các mức ưu tiên.

### #606. Làm thế nào để cấu trúc một ứng dụng CLI Go với nhiều subcommand theo cách dễ bảo trì?
**Mức độ:** `Senior`

Cấu trúc được khuyến nghị là tổ chức mỗi command trong package hoặc tệp riêng của nó dưới cmd/. Tệp root.go định nghĩa command gốc, và mỗi subcommand tự đăng ký thông qua init(). Kiến trúc này phân tách trách nhiệm và tạo thuận lợi cho việc kiểm thử đơn vị.

### #607. Làm thế nào để triển khai một thanh tiến trình cho một thao tác dài trong CLI?
**Mức độ:** `Senior`

Đối với các thanh tiến trình, ghi vào stderr với ký tự carriage return (\r) để cập nhật cùng một dòng. Các thư viện như pb hoặc progressbar xử lý việc render, ước lượng thời gian và thích ứng với chiều rộng terminal. Cũng cần phát hiện xem terminal có tương tác hay không.

### #608. Làm thế nào để kiểm thử một lệnh CLI đọc từ os.Stdin?
**Mức độ:** `Senior`

Để kiểm thử mã đọc stdin, hãy tiêm một io.Reader tùy chỉnh thay vì dùng trực tiếp os.Stdin. Truyền một strings.Reader hoặc bytes.Buffer làm tham số hàm. Cách tiếp cận dependency injection này giúp mã có thể kiểm thử được mà không cần sửa đổi các biến toàn cục.

### #609. Làm thế nào để tạo shell completion tự động với Cobra?
**Mức độ:** `Senior`

Cobra tạo các script completion cho bash, zsh, fish và PowerShell thông qua các phương thức GenBashCompletion, GenZshCompletion, v.v. Thường thì một subcommand 'completion' được thêm vào để xuất ra script. Người dùng sau đó source script này trong shell của họ.

### #610. Làm thế nào để xử lý các tín hiệu ngắt (Ctrl+C) trong một ứng dụng CLI Go?
**Mức độ:** `Senior`

Package signal cho phép lắng nghe các tín hiệu OS như SIGINT (Ctrl+C) và SIGTERM. Tạo một channel với signal.Notify và chờ tín hiệu trong một select. Điều này cho phép dọn dẹp đúng cách (đóng kết nối, lưu trạng thái) trước khi kết thúc.

### #611. Làm thế nào để phát hiện một CLI đang chạy trong terminal tương tác hay trong một pipe?
**Mức độ:** `Senior`

Hàm IsTerminal trong package golang.org/x/term (hoặc isatty) kiểm tra xem một file descriptor có được kết nối với terminal hay không. Điều này cho phép điều chỉnh hành vi: vô hiệu hóa màu ANSI, thanh tiến trình, hoặc yêu cầu xác nhận khi đầu ra bị chuyển hướng.

### #612. Thực hành tốt nhất để hiển thị các thông báo lỗi trong CLI là gì?
**Mức độ:** `Senior`

Các thông báo lỗi nên được ghi vào stderr (không phải stdout), bao gồm tên chương trình để có ngữ cảnh trong các pipeline, và cung cấp thông tin có thể hành động. Định dạng được khuyến nghị là: program_name: error: description. Có thể thêm màu đỏ nếu terminal là tương tác.

### #613. Làm thế nào để triển khai một chế độ verbose tùy chọn trong CLI Go?
**Mức độ:** `Senior`

Định nghĩa một flag boolean -v hoặc --verbose, sau đó điều kiện hóa việc hiển thị thông báo debug dựa trên flag này. Một cách tiếp cận phổ biến là tạo một hàm logVerbose kiểm tra flag trước khi ghi vào stderr. Cũng có thể dùng package log với các cấp độ khác nhau.

### #614. Viper xử lý mức ưu tiên giữa các nguồn cấu hình khác nhau như thế nào?
**Mức độ:** `Senior`

Viper áp dụng thứ tự ưu tiên giảm dần: các giá trị được đặt rõ ràng qua Set() có mức ưu tiên cao nhất, tiếp theo là flag, biến môi trường, tệp config, giá trị remote config, và cuối cùng là các giá trị mặc định. Điều này cho phép override linh hoạt.

### #615. Làm thế nào để kiểm thử một ứng dụng CLI hoàn chỉnh bằng cách chạy tệp nhị phân đã biên dịch?
**Mức độ:** `Senior`

Dùng os/exec để khởi chạy tệp nhị phân trong một subprocess, bắt stdout/stderr, và xác minh exit code. Test trước tiên biên dịch tệp nhị phân trong một thư mục tạm, thực thi nó với các đối số khác nhau, rồi so sánh đầu ra với các giá trị mong đợi.

### #616. Làm thế nào để hiển thị màu sắc trong CLI trong khi vẫn tương thích với các terminal không hỗ trợ ANSI?
**Mức độ:** `Senior`

Trước tiên phát hiện xem terminal có hỗ trợ màu sắc bằng IsTerminal hay không, sau đó kiểm tra các biến NO_COLOR hoặc TERM=dumb. Các thư viện như fatih/color hoặc aurora tự động xử lý việc phát hiện này và vô hiệu hóa màu sắc khi cần thiết.

### #617. Làm thế nào để triển khai một xác nhận tương tác (y/n) trong CLI Go?
**Mức độ:** `Senior`

Đọc từ stdin bằng bufio.Scanner, hiển thị prompt trên stderr, và so sánh đầu vào với y/n. Điều quan trọng là trước tiên phải kiểm tra xem stdin có phải là TTY tương tác hay không, nếu không thì cung cấp tùy chọn --yes cho các script. Các thư viện như promptui hoặc survey cung cấp các prompt tinh vi hơn.
