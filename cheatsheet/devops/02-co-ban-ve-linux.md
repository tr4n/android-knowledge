# 02. Cơ bản về Linux

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#21** (`Junior`) — Thư mục /etc trong Linux là gì?
- **#22** (`Junior`) — Vai trò của thư mục /var trong Linux là gì?
- **#23** (`Junior`) — Lệnh nào liệt kê các tệp và thư mục trong thư mục hiện tại?
- **#24** (`Junior`) — Ký tự đầu tiên trong các quyền của tệp được hiển thị bởi ls -l đại diện cho điều gì?
- **#25** (`Junior`) — Lệnh nào thay đổi thư mục làm việc hiện tại?
- **#26** (`Junior`) — Lệnh nào hiển thị đường dẫn tuyệt đối của thư mục làm việc hiện tại?
- **#27** (`Junior`) — Lệnh nào tạo một thư mục rỗng mới?
- **#28** (`Junior`) — Quyền 755 ở dạng bát phân có ý nghĩa gì đối với một tệp?
- **#29** (`Junior`) — Lệnh nào sửa đổi các quyền của một tệp hoặc thư mục?
- **#30** (`Junior`) — Lệnh nào thay đổi chủ sở hữu của một tệp?
- **#31** (`Junior`) — Lệnh nào hiển thị các tiến trình đang chạy trên hệ thống?
- **#32** (`Junior`) — Lệnh nào dừng một tiến trình bằng PID (Process ID) của nó?
- **#33** (`Junior`) — Các log hệ thống được lưu trữ ở đâu trên hầu hết các bản phân phối Linux hiện đại?
- **#34** (`Junior`) — Lệnh nào hiển thị theo thời gian thực các dòng cuối cùng của một tệp log?
- **#35** (`Junior`) — Sự khác biệt giữa người dùng thông thường và người dùng root trong Linux là gì?
- **#36** (`Junior`) — Lệnh nào tạo một tài khoản người dùng mới trên hệ thống?
- **#37** (`Junior`) — Lệnh nào thêm người dùng vào một nhóm hiện có?
- **#38** (`Junior`) — Trình quản lý dịch vụ mặc định trên hầu hết các bản phân phối Linux hiện đại là gì?
- **#39** (`Junior`) — Lệnh nào khởi động một dịch vụ được quản lý bởi systemd?
- **#40** (`Junior`) — Package manager nào được sử dụng trên các bản phân phối dựa trên Debian như Ubuntu?
- **#41** (`Junior`) — Lệnh nào hiển thị các log hệ thống tập trung trong systemd?
- **#42** (`Junior`) — Làm thế nào để khởi động lại một dịch vụ không phản hồi mà không cần khởi động lại toàn bộ hệ thống?

---

## Câu hỏi & Câu trả lời nhanh

### #21. Thư mục /etc trong Linux là gì?
**Mức độ:** `Junior`

Thư mục /etc chứa các tệp cấu hình hệ thống và ứng dụng được cài đặt trên hệ thống. Đây là vị trí tiêu chuẩn nơi các quản trị viên tìm thấy các tệp cấu hình để sửa đổi nhằm tùy chỉnh hành vi của hệ thống. Các tệp phổ biến bao gồm /etc/passwd cho người dùng, /etc/hosts cho phân giải DNS cục bộ và /etc/fstab cho việc mount file system.

### #22. Vai trò của thư mục /var trong Linux là gì?
**Mức độ:** `Junior`

Thư mục /var lưu trữ dữ liệu biến đổi thay đổi thường xuyên trong quá trình vận hành hệ thống. Điều này bao gồm các log trong /var/log, cache trong /var/cache, spool in trong /var/spool và cơ sở dữ liệu cục bộ. Tên var đến từ variable vì nội dung của nó liên tục thay đổi không giống các tệp tĩnh trong /usr hoặc /etc.

### #23. Lệnh nào liệt kê các tệp và thư mục trong thư mục hiện tại?
**Mức độ:** `Junior`

Lệnh ls liệt kê các tệp và thư mục trong thư mục hiện tại. Nó có thể được sử dụng với nhiều tùy chọn khác nhau như -l để hiển thị chi tiết hiển thị các quyền, -a để hiển thị các tệp ẩn bắt đầu bằng dấu chấm và -h để hiển thị kích thước ở định dạng dễ đọc. Đây là một trong những lệnh Linux được sử dụng phổ biến nhất trong công việc hàng ngày.

### #24. Ký tự đầu tiên trong các quyền của tệp được hiển thị bởi ls -l đại diện cho điều gì?
**Mức độ:** `Junior`

Ký tự đầu tiên cho biết loại tệp: dấu gạch ngang - cho tệp thường, d cho thư mục, l cho liên kết tượng trưng, c cho thiết bị ký tự và b cho thiết bị khối. Sự phân biệt này cho phép xác định nhanh chóng bản chất của mỗi mục trong hệ thống tệp mà không cần kiểm tra thủ công.

### #25. Lệnh nào thay đổi thư mục làm việc hiện tại?
**Mức độ:** `Junior`

Lệnh cd (change directory) cho phép điều hướng giữa các thư mục. Sử dụng cd không có đối số sẽ quay lại thư mục home của người dùng, cd .. di chuyển lên một cấp trong cây và cd - quay lại thư mục trước đó. Đây là một lệnh shell tích hợp thiết yếu để điều hướng hệ thống tệp.

### #26. Lệnh nào hiển thị đường dẫn tuyệt đối của thư mục làm việc hiện tại?
**Mức độ:** `Junior`

Lệnh pwd (print working directory) hiển thị đường dẫn tuyệt đối hoàn chỉnh của thư mục nơi shell hiện đang ở. Nó hữu ích cho việc định hướng trong cây hệ thống tệp, đặc biệt sau nhiều lần thay đổi thư mục. Lệnh này thường không nhận tùy chọn nào và chỉ trả về đường dẫn đầy đủ.

### #27. Lệnh nào tạo một thư mục rỗng mới?
**Mức độ:** `Junior`

Lệnh mkdir (make directory) tạo một thư mục mới. Tùy chọn -p cho phép tạo đệ quy tất cả các thư mục cha cần thiết nếu chúng không tồn tại, tránh lỗi khi đường dẫn đầy đủ không tồn tại. Ví dụ, mkdir -p /var/app/logs tạo tất cả các thư mục trung gian khi cần.

### #28. Quyền 755 ở dạng bát phân có ý nghĩa gì đối với một tệp?
**Mức độ:** `Junior`

Quyền 755 có nghĩa là chủ sở hữu có tất cả các quyền (7 = rwx = đọc + ghi + thực thi), trong khi nhóm và người dùng khác chỉ có quyền đọc và thực thi (5 = r-x). Đây là quyền phổ biến cho các script và tệp nhị phân thực thi mà phải được chạy bởi mọi người nhưng chỉ được sửa đổi bởi chủ sở hữu.

### #29. Lệnh nào sửa đổi các quyền của một tệp hoặc thư mục?
**Mức độ:** `Junior`

Lệnh chmod (change mode) sửa đổi quyền của tệp và thư mục. Nó có thể sử dụng ký pháp bát phân (chmod 644 file) hoặc ký pháp tượng trưng (chmod u+x file để thêm quyền thực thi cho chủ sở hữu). Tùy chọn -R áp dụng các thay đổi đệ quy cho tất cả các tệp trong một thư mục và các thư mục con của nó.

### #30. Lệnh nào thay đổi chủ sở hữu của một tệp?
**Mức độ:** `Junior`

Lệnh chown (change owner) sửa đổi chủ sở hữu và tùy chọn nhóm của một tệp. Cú pháp chown user:group file cho phép thay đổi cả hai cùng lúc. Chỉ user root hoặc user có quyền sudo mới có thể sử dụng lệnh này vì lý do bảo mật để ngăn chặn việc chuyển giao quyền sở hữu trái phép.

### #31. Lệnh nào hiển thị các tiến trình đang chạy trên hệ thống?
**Mức độ:** `Junior`

Lệnh ps (process status) hiển thị các tiến trình đang chạy. Tùy chọn ps aux hiển thị tất cả các tiến trình của tất cả người dùng với thông tin chi tiết bao gồm CPU, bộ nhớ và thời gian thực thi. Để hiển thị động với làm mới tự động, có thể sử dụng lệnh top hoặc htop cung cấp giao diện tương tác.

### #32. Lệnh nào dừng một tiến trình bằng PID (Process ID) của nó?
**Mức độ:** `Junior`

Lệnh kill gửi tín hiệu đến một tiến trình được xác định bởi PID của nó. Theo mặc định, nó gửi tín hiệu TERM (15) yêu cầu tiến trình kết thúc một cách sạch sẽ. Tín hiệu KILL (9) qua kill -9 buộc kết thúc ngay lập tức mà không dọn dẹp, chỉ được sử dụng nếu tiến trình không phản hồi với tín hiệu TERM thông thường.

### #33. Các log hệ thống được lưu trữ ở đâu trên hầu hết các bản phân phối Linux hiện đại?
**Mức độ:** `Junior`

Các log hệ thống được lưu trữ trong thư mục /var/log trên hầu hết các bản phân phối Linux. Các tệp phổ biến bao gồm /var/log/syslog hoặc /var/log/messages cho các log hệ thống chung, /var/log/auth.log cho xác thực và /var/log/kern.log cho các thông báo kernel. Trên các hệ thống sử dụng systemd, journalctl cũng cho phép xem các log tập trung.

### #34. Lệnh nào hiển thị theo thời gian thực các dòng cuối cùng của một tệp log?
**Mức độ:** `Junior`

Lệnh tail -f (follow) hiển thị theo thời gian thực các dòng mới được thêm vào một tệp, điều này lý tưởng để giám sát các log đang hoạt động. Tùy chọn -n chỉ định số dòng hiển thị ban đầu, ví dụ tail -f -n 100 /var/log/syslog. Để dừng hiển thị, chỉ cần sử dụng Ctrl+C.

### #35. Sự khác biệt giữa người dùng thông thường và người dùng root trong Linux là gì?
**Mức độ:** `Junior`

Người dùng root (UID 0) có tất cả các quyền trên hệ thống và có thể thực hiện bất kỳ thao tác nào mà không bị hạn chế, bao gồm sửa đổi các tệp hệ thống quan trọng, cài đặt phần mềm và quản lý người dùng. Người dùng thông thường có quyền hạn chế vì lý do bảo mật. Khuyến nghị sử dụng sudo để thực thi các lệnh đặc quyền thỉnh thoảng thay vì duy trì đăng nhập với tư cách root.

### #36. Lệnh nào tạo một tài khoản người dùng mới trên hệ thống?
**Mức độ:** `Junior`

Lệnh useradd tạo một tài khoản người dùng mới trên hệ thống. Các tùy chọn phổ biến bao gồm -m để tạo thư mục home tự động, -s để chỉ định shell mặc định và -G để thêm người dùng vào các nhóm bổ sung. Sau khi tạo, cần sử dụng passwd để đặt mật khẩu cho người dùng mới.

### #37. Lệnh nào thêm người dùng vào một nhóm hiện có?
**Mức độ:** `Junior`

Lệnh usermod -aG group_name user_name thêm người dùng vào một nhóm bổ sung. Tùy chọn -a (append) rất quan trọng vì nếu không có nó, tùy chọn -G sẽ thay thế tất cả các nhóm hiện có của người dùng bằng nhóm mới. Các nhóm kiểm soát quyền truy cập vào tài nguyên hệ thống và các tệp được chia sẻ giữa người dùng.

### #38. Trình quản lý dịch vụ mặc định trên hầu hết các bản phân phối Linux hiện đại là gì?
**Mức độ:** `Junior`

systemd là service manager và hệ thống init tiêu chuẩn trên hầu hết các bản phân phối Linux hiện đại như Ubuntu, Debian, CentOS và Fedora. Nó thay thế các hệ thống cũ hơn SysVinit và Upstart bằng cách cung cấp khởi động song song nhanh hơn, quản lý log tập trung qua journald và cú pháp cấu hình thống nhất với các tệp unit.

### #39. Lệnh nào khởi động một dịch vụ được quản lý bởi systemd?
**Mức độ:** `Junior`

Lệnh systemctl start service_name khởi động một dịch vụ được quản lý bởi systemd. Để kiểm tra trạng thái, sử dụng systemctl status service_name. Để bật khởi động tự động khi boot, sử dụng systemctl enable service_name. Các lệnh systemctl thường yêu cầu quyền root hoặc sudo để quản lý các dịch vụ hệ thống.

### #40. Package manager nào được sử dụng trên các bản phân phối dựa trên Debian như Ubuntu?
**Mức độ:** `Junior`

apt (Advanced Package Tool) là package manager cho các bản phân phối dựa trên Debian như Ubuntu và Debian. Các lệnh phổ biến bao gồm apt update để làm mới danh sách các package có sẵn, apt upgrade để cập nhật các package đã cài đặt và apt install để cài đặt phần mềm mới. apt là phiên bản hiện đại thay thế apt-get với giao diện thân thiện hơn.

### #41. Lệnh nào hiển thị các log hệ thống tập trung trong systemd?
**Mức độ:** `Junior`

Lệnh journalctl hiển thị các log hệ thống tập trung được quản lý bởi systemd-journald. Các tùy chọn hữu ích bao gồm -f để theo dõi log theo thời gian thực (giống tail -f), -u service_name để lọc theo dịch vụ cụ thể, --since để lọc theo ngày, và -n để giới hạn số dòng. journalctl cung cấp giao diện mạnh mẽ cho troubleshooting với tìm kiếm và lọc nâng cao.

### #42. Làm thế nào để khởi động lại một dịch vụ không phản hồi mà không cần khởi động lại toàn bộ hệ thống?
**Mức độ:** `Junior`

Sử dụng systemctl restart service_name cho phép khởi động lại một dịch vụ cụ thể mà không ảnh hưởng đến phần còn lại của hệ thống. Cách tiếp cận này dừng dịch vụ một cách sạch sẽ rồi khởi động lại, giải quyết hầu hết các vấn đề tạm thời như deadlock hoặc memory leak. Nếu dịch vụ không dừng sạch sẽ, systemctl kill service_name buộc kết thúc trước khi khởi động lại nó thủ công.
