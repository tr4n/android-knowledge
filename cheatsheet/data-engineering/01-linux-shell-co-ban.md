# 01. Linux & Shell - Cơ bản

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Lệnh nào hiển thị thư mục làm việc hiện tại trong terminal Linux?
- **#2** (`Junior`) — Làm thế nào để quay lại thư mục cha của thư mục hiện tại?
- **#3** (`Junior`) — Lệnh nào liệt kê các tệp của thư mục bao gồm cả các tệp ẩn?
- **#4** (`Junior`) — Ký hiệu 755 đại diện cho điều gì trong quyền Linux?
- **#5** (`Junior`) — Lệnh nào thay đổi chủ sở hữu của một tệp hoặc thư mục?
- **#6** (`Junior`) — Vai trò của ký tự pipe (|) trong lệnh Linux là gì?
- **#7** (`Junior`) — Sự khác biệt giữa > và >> trong chuyển hướng đầu ra là gì?
- **#8** (`Junior`) — Làm thế nào để chuyển hướng stderr (lỗi chuẩn) sang một tệp trong bash?
- **#9** (`Junior`) — Lệnh grep nào tìm kiếm một mẫu không phân biệt chữ hoa chữ thường?
- **#10** (`Junior`) — Mục đích chính của lệnh sed là gì?
- **#11** (`Junior`) — Trong awk, làm thế nào để chỉ hiển thị cột thứ hai của tệp CSV được phân tách bằng dấu phẩy?
- **#12** (`Junior`) — Dòng nào phải xuất hiện ở dòng đầu tiên của một script bash để chỉ định trình thông dịch?
- **#13** (`Junior`) — Làm thế nào để truy cập đối số đầu tiên được truyền vào một script bash?
- **#14** (`Junior`) — Làm thế nào để định nghĩa và sử dụng một biến môi trường có sẵn cho các tiến trình con?
- **#15** (`Junior`) — Biểu thức cron nào có nghĩa là 'chạy mỗi ngày lúc 2:30 sáng'?
- **#16** (`Junior`) — Làm thế nào để chỉnh sửa crontab của người dùng hiện tại?
- **#17** (`Junior`) — Lệnh nào tìm đệ quy tất cả các tệp .py trong một thư mục?
- **#18** (`Junior`) — Tệp nào được tải khi bắt đầu một phiên bash tương tác để định nghĩa các biến môi trường?
- **#19** (`Junior`) — Làm thế nào để thực thi một lệnh ở chế độ nền trong terminal Linux?
- **#20** (`Junior`) — Chức năng của lệnh chmod +x script.sh là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Lệnh nào hiển thị thư mục làm việc hiện tại trong terminal Linux?
**Mức độ:** `Junior`

Lệnh pwd (print working directory) hiển thị đường dẫn tuyệt đối của thư mục hiện tại. Lệnh này rất cần thiết để xác định vị trí trong cây thư mục, đặc biệt khi điều hướng giữa nhiều thư mục hoặc trong các script bash.

### #2. Làm thế nào để quay lại thư mục cha của thư mục hiện tại?
**Mức độ:** `Junior`

Lệnh cd .. cho phép di chuyển lên một cấp trong cây thư mục. Hai dấu chấm (..) đại diện cho thư mục cha, trong khi một dấu chấm (.) đại diện cho thư mục hiện tại. Ký hiệu này là phổ biến trong các hệ thống Unix/Linux.

### #3. Lệnh nào liệt kê các tệp của thư mục bao gồm cả các tệp ẩn?
**Mức độ:** `Junior`

Tùy chọn -a (all) của lệnh ls hiển thị tất cả các tệp, bao gồm cả các tệp ẩn bắt đầu bằng dấu chấm. Nếu không có tùy chọn này, các tệp như .bashrc, .gitignore hoặc .env sẽ không hiển thị trong danh sách.

### #4. Ký hiệu 755 đại diện cho điều gì trong quyền Linux?
**Mức độ:** `Junior`

Ký hiệu 755 nghĩa là rwxr-xr-x: chủ sở hữu có tất cả các quyền (7 = 4+2+1 = read+write+execute), trong khi nhóm và người dùng khác chỉ có thể đọc và thực thi (5 = 4+1). Quyền này phổ biến cho các script và tệp thực thi được chia sẻ.

### #5. Lệnh nào thay đổi chủ sở hữu của một tệp hoặc thư mục?
**Mức độ:** `Junior`

Lệnh chown (change owner) sửa đổi chủ sở hữu và/hoặc nhóm của một tệp hoặc thư mục. Cú pháp điển hình là chown user:group file. Lệnh này thường yêu cầu quyền root để thay đổi quyền sở hữu sang người dùng khác.

### #6. Vai trò của ký tự pipe (|) trong lệnh Linux là gì?
**Mức độ:** `Junior`

pipe (|) chuyển hướng đầu ra chuẩn (stdout) của một lệnh sang đầu vào chuẩn (stdin) của lệnh khác. Điều này cho phép xâu chuỗi các lệnh để tạo pipeline xử lý, ví dụ cat file.txt | grep error | wc -l để đếm các dòng chứa 'error'.

### #7. Sự khác biệt giữa > và >> trong chuyển hướng đầu ra là gì?
**Mức độ:** `Junior`

Toán tử > ghi đè nội dung hiện có của tệp đích trước khi ghi đầu ra mới. Toán tử >> nối thêm đầu ra vào cuối tệp mà không xóa nội dung hiện có. Sự khác biệt này rất quan trọng đối với các tệp log nơi cần bảo toàn lịch sử.

### #8. Làm thế nào để chuyển hướng stderr (lỗi chuẩn) sang một tệp trong bash?
**Mức độ:** `Junior`

Trong bash, stderr được biểu diễn bằng bộ mô tả tệp 2. Cú pháp 2> file.txt chỉ chuyển hướng lỗi đến tệp. Để chuyển hướng cả stdout và stderr đến cùng một tệp, sử dụng &> hoặc 2>&1. Kỹ thuật này rất cần thiết để ghi lại log lỗi từ các script.

### #9. Lệnh grep nào tìm kiếm một mẫu không phân biệt chữ hoa chữ thường?
**Mức độ:** `Junior`

Tùy chọn -i (ignore-case) của grep tìm kiếm một mẫu bất kể chữ hoa chữ thường. Vì vậy, grep -i error file.txt sẽ tìm thấy 'error', 'Error', 'ERROR', v.v. Tùy chọn này rất hữu ích để tìm kiếm trong log hoặc tệp cấu hình.

### #10. Mục đích chính của lệnh sed là gì?
**Mức độ:** `Junior`

sed (stream editor) là một trình chỉnh sửa luồng biến đổi văn bản theo từng dòng. Cách sử dụng phổ biến nhất là thay thế chuỗi với cú pháp sed 's/old/new/g'. Lệnh này đặc biệt hữu ích trong các pipeline xử lý dữ liệu để sửa đổi tệp mà không cần mở chúng.

### #11. Trong awk, làm thế nào để chỉ hiển thị cột thứ hai của tệp CSV được phân tách bằng dấu phẩy?
**Mức độ:** `Junior`

Tùy chọn -F trong awk chỉ định dấu phân cách trường. Với -F',' chúng ta cho biết các cột được phân tách bằng dấu phẩy. Sau đó, $2 đại diện cho cột thứ hai (các cột được đánh số bắt đầu từ 1). awk rất mạnh mẽ trong việc xử lý dữ liệu dạng bảng.

### #12. Dòng nào phải xuất hiện ở dòng đầu tiên của một script bash để chỉ định trình thông dịch?
**Mức độ:** `Junior`

Shebang #!/bin/bash ở dòng đầu tiên cho hệ thống biết trình thông dịch nào sẽ dùng để thực thi script. Nếu không có dòng này, script có thể bị thông dịch bởi một shell khác. Có các biến thể như #!/usr/bin/env bash để tăng tính di động giữa các hệ thống.

### #13. Làm thế nào để truy cập đối số đầu tiên được truyền vào một script bash?
**Mức độ:** `Junior`

Trong một script bash, các đối số có thể truy cập qua các biến vị trí: $1 cho đối số đầu tiên, $2 cho đối số thứ hai, v.v. $0 chứa tên script, $# là số lượng đối số, và $@ là tất cả các đối số dưới dạng danh sách.

### #14. Làm thế nào để định nghĩa và sử dụng một biến môi trường có sẵn cho các tiến trình con?
**Mức độ:** `Junior`

Lệnh export làm cho một biến có thể truy cập được bởi các tiến trình con (subshells, scripts được gọi, v.v.). Nếu không có export, một biến được định nghĩa trong shell chỉ hiển thị trong shell đó. Điều này rất cần thiết để cấu hình các công cụ như PATH, JAVA_HOME hoặc thông tin xác thực.

### #15. Biểu thức cron nào có nghĩa là 'chạy mỗi ngày lúc 2:30 sáng'?
**Mức độ:** `Junior`

Định dạng cron là: phút giờ ngày_trong_tháng tháng ngày_trong_tuần. Vì vậy, 30 2 * * * nghĩa là: vào phút 30, giờ 2, mỗi ngày trong tháng (*), mỗi tháng (*), mỗi ngày trong tuần (*). Cú pháp này được sử dụng trong crontab và các scheduler như Airflow.

### #16. Làm thế nào để chỉnh sửa crontab của người dùng hiện tại?
**Mức độ:** `Junior`

Lệnh crontab -e mở trình soạn thảo mặc định để sửa đổi các tác vụ đã lên lịch của người dùng hiện tại. Mỗi người dùng có crontab riêng. Để liệt kê các tác vụ hiện có, sử dụng crontab -l. Để xóa tất cả các tác vụ, sử dụng crontab -r một cách thận trọng.

### #17. Lệnh nào tìm đệ quy tất cả các tệp .py trong một thư mục?
**Mức độ:** `Junior`

Lệnh find với tùy chọn -name cho phép tìm kiếm tệp theo tên với các mẫu. Cờ -type f giới hạn tìm kiếm đối với các tệp thông thường (loại trừ thư mục). Lệnh này rất cần thiết cho các script deployment, dọn dẹp hoặc phân tích codebase.

### #18. Tệp nào được tải khi bắt đầu một phiên bash tương tác để định nghĩa các biến môi trường?
**Mức độ:** `Junior`

Tệp ~/.bashrc được thực thi cho mỗi phiên bash tương tác mới (terminal). Đây là nơi lý tưởng để định nghĩa các alias, biến môi trường như PATH và các hàm tùy chỉnh. Tệp ~/.bash_profile được sử dụng nhiều hơn cho các phiên login.

### #19. Làm thế nào để thực thi một lệnh ở chế độ nền trong terminal Linux?
**Mức độ:** `Junior`

Thêm ký hiệu & vào cuối lệnh sẽ khởi chạy nó ở chế độ nền, giải phóng terminal cho các lệnh khác. Shell hiển thị PID của tiến trình. Để đưa một tiến trình lên foreground, sử dụng fg. Để liệt kê các jobs ở nền, sử dụng jobs.

### #20. Chức năng của lệnh chmod +x script.sh là gì?
**Mức độ:** `Junior`

Lệnh chmod +x thêm quyền thực thi vào tệp cho tất cả người dùng (chủ sở hữu, nhóm, người khác). Nếu không có quyền này, script không thể chạy trực tiếp với ./script.sh và phải được gọi qua trình thông dịch (bash script.sh). Đây là bước bắt buộc sau khi tạo một script.
