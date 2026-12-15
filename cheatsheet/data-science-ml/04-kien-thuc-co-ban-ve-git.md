# 04. Kiến Thức Cơ Bản về Git

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#66** (`Junior`) — Git là gì?
- **#67** (`Junior`) — Lệnh nào khởi tạo một kho Git mới trong một thư mục?
- **#68** (`Junior`) — Sự khác biệt giữa git add và git commit là gì?
- **#69** (`Junior`) — Commit trong Git là gì?
- **#70** (`Junior`) — Lệnh nào hiển thị trạng thái hiện tại của kho Git?
- **#71** (`Junior`) — Branch trong Git là gì?
- **#72** (`Junior`) — Lệnh nào tạo một branch mới và chuyển ngay sang nó?
- **#73** (`Junior`) — Sự khác biệt giữa git merge và git rebase là gì?
- **#74** (`Junior`) — Làm thế nào để giải quyết xung đột merge trong Git?
- **#75** (`Junior`) — Sự khác biệt giữa git pull và git fetch là gì?
- **#76** (`Junior`) — Pull Request (hoặc Merge Request) là gì?
- **#77** (`Junior`) — Lệnh nào gửi các commit cục bộ tới một kho từ xa?
- **#78** (`Junior`) — Tệp .gitignore là gì?
- **#79** (`Junior`) — Lệnh nào hiển thị lịch sử commit?
- **#80** (`Junior`) — Git stash là gì và khi nào nên sử dụng nó?
- **#81** (`Junior`) — Quy trình làm việc Git Flow là gì?
- **#82** (`Junior`) — Làm thế nào để hoàn tác commit cuối cùng nhưng vẫn giữ các thay đổi trong thư mục làm việc?
- **#83** (`Junior`) — Sự khác biệt giữa fork và clone trên GitHub là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #66. Git là gì?
**Mức độ:** `Junior`

Git là một hệ thống kiểm soát phiên bản phân tán được tạo ra bởi Linus Torvalds vào năm 2005. Không giống như các hệ thống tập trung như SVN, mỗi developer có một bản sao đầy đủ của lịch sử dự án trên máy cục bộ. Điều này cho phép làm việc offline và mang lại sự linh hoạt lớn cho các quy trình làm việc cộng tác.

### #67. Lệnh nào khởi tạo một kho Git mới trong một thư mục?
**Mức độ:** `Junior`

Lệnh git init tạo một kho Git mới trong thư mục hiện tại. Nó tạo ra một thư mục ẩn .git chứa toàn bộ cấu trúc cần thiết để theo dõi phiên bản: lịch sử commit, các branch, cấu hình cục bộ và các đối tượng Git.

### #68. Sự khác biệt giữa git add và git commit là gì?
**Mức độ:** `Junior`

Git sử dụng một khu vực staging (index) trung gian giữa các tệp đã sửa đổi và lịch sử. git add di chuyển các thay đổi sang khu vực staging này, chuẩn bị các tệp cho commit tiếp theo. Sau đó git commit ghi nội dung của khu vực staging vào lịch sử vĩnh viễn của kho.

### #69. Commit trong Git là gì?
**Mức độ:** `Junior`

Một commit là một bản chụp nhanh trạng thái của dự án tại một thời điểm nhất định. Mỗi commit có một định danh SHA-1 duy nhất, một thông điệp mô tả, một tác giả, một ngày và một con trỏ tới commit cha. Các commit cùng nhau tạo thành lịch sử dự án dưới dạng đồ thị có hướng không chu kỳ.

### #70. Lệnh nào hiển thị trạng thái hiện tại của kho Git?
**Mức độ:** `Junior`

Lệnh git status hiển thị trạng thái của thư mục làm việc và khu vực staging. Nó cho biết những tệp nào đã được sửa đổi, những tệp nào đang ở staging sẵn sàng để commit, và những tệp nào không được Git theo dõi. Đây là một lệnh thiết yếu để hiểu trạng thái công việc hiện tại.

### #71. Branch trong Git là gì?
**Mức độ:** `Junior`

Một Git branch là một con trỏ có thể di chuyển đến một commit cụ thể. Tạo một branch chỉ đơn giản là tạo một con trỏ mới, đây là một thao tác rất nhẹ. Các branch cho phép phát triển các tính năng một cách độc lập mà không ảnh hưởng đến branch chính, tạo điều kiện cho công việc song song của nhóm.

### #72. Lệnh nào tạo một branch mới và chuyển ngay sang nó?
**Mức độ:** `Junior`

Lệnh git checkout -b tên-branch kết hợp hai thao tác: tạo branch và chuyển sang nó. Kể từ Git 2.23, git switch -c cung cấp chức năng tương tự với cú pháp trực quan hơn. Lệnh này thường được sử dụng để bắt đầu phát triển một tính năng mới.

### #73. Sự khác biệt giữa git merge và git rebase là gì?
**Mức độ:** `Junior`

git merge tạo một merge commit kết hợp hai branch trong khi vẫn giữ nguyên toàn bộ lịch sử với các phân kỳ của nó. git rebase viết lại lịch sử bằng cách phát lại các commit từ một branch lên một branch khác, tạo ra một dòng lịch sử tuyến tính. Rebase tạo ra lịch sử sạch hơn nhưng sửa đổi các commit hiện có.

### #74. Làm thế nào để giải quyết xung đột merge trong Git?
**Mức độ:** `Junior`

Xung đột xảy ra khi Git không thể tự động merge các thay đổi trên cùng các dòng. Mở các tệp xung đột, xác định các dấu xung đột (<<<<<<<, =======, >>>>>>>), chọn hoặc kết hợp các phiên bản mong muốn, xóa các dấu, sau đó git add và git commit để hoàn tất.

### #75. Sự khác biệt giữa git pull và git fetch là gì?
**Mức độ:** `Junior`

git fetch tải xuống các commit và tham chiếu từ kho từ xa mà không sửa đổi branch cục bộ đang hoạt động. git pull kết hợp fetch và merge: nó lấy các thay đổi từ xa sau đó tự động merge chúng vào branch hiện tại. Fetch an toàn hơn vì nó cho phép xem các thay đổi trước khi tích hợp chúng.

### #76. Pull Request (hoặc Merge Request) là gì?
**Mức độ:** `Junior`

Pull Request là một tính năng của các nền tảng như GitHub/GitLab cho phép đề xuất các thay đổi từ một branch sang một branch khác. Nó tạo điều kiện cho việc xem xét mã của nhóm trước khi tích hợp, cho phép thêm bình luận, yêu cầu thay đổi và chạy các bài kiểm tra tự động qua CI/CD.

### #77. Lệnh nào gửi các commit cục bộ tới một kho từ xa?
**Mức độ:** `Junior`

Lệnh git push gửi các commit cục bộ tới kho từ xa được chỉ định. Cú pháp đầy đủ là git push origin tên-branch. Tùy chọn -u (upstream) liên kết branch cục bộ với branch từ xa cho các lần push/pull trong tương lai. Nếu không có liên kết này, đích đến phải được chỉ định mỗi lần.

### #78. Tệp .gitignore là gì?
**Mức độ:** `Junior`

Tệp .gitignore chỉ định các tệp và thư mục mà Git nên bỏ qua và không theo dõi. Nó cần thiết để loại trừ các tệp được tạo ra (node_modules, __pycache__), tệp cấu hình cục bộ, secrets (.env) và các tệp tạm thời. Các mẫu hỗ trợ ký tự đại diện như *.log hoặc folder/.

### #79. Lệnh nào hiển thị lịch sử commit?
**Mức độ:** `Junior`

Lệnh git log hiển thị lịch sử commit với hash SHA-1, tác giả, ngày và thông điệp. Các tùy chọn hữu ích bao gồm --oneline để hiển thị gọn, --graph để hiển thị các branch, --all để xem tất cả các branch và -n để giới hạn số lượng commit hiển thị.

### #80. Git stash là gì và khi nào nên sử dụng nó?
**Mức độ:** `Junior`

git stash tạm thời lưu các thay đổi chưa commit trong một stack và khôi phục thư mục làm việc sạch. Nó hữu ích để chuyển đổi branch nhanh chóng mà không cần commit công việc đang tiến hành, hoặc để áp dụng hotfix khẩn cấp. git stash pop khôi phục các thay đổi đã lưu.

### #81. Quy trình làm việc Git Flow là gì?
**Mức độ:** `Junior`

Git Flow là một mô hình branching xác định các branch với các vai trò cụ thể: main (sản phẩm ổn định), develop (tích hợp), feature/* (tính năng mới), release/* (chuẩn bị phiên bản) và hotfix/* (sửa chữa khẩn cấp). Quy trình này phù hợp với các dự án có chu kỳ phát hành được lên kế hoạch.

### #82. Làm thế nào để hoàn tác commit cuối cùng nhưng vẫn giữ các thay đổi trong thư mục làm việc?
**Mức độ:** `Junior`

Lệnh git reset --soft HEAD~1 di chuyển con trỏ HEAD lùi một commit trong khi vẫn giữ các thay đổi trong khu vực staging. git reset --mixed HEAD~1 (hoặc đơn giản là git reset HEAD~1) giữ các thay đổi trong thư mục làm việc mà không có staging. Điều này cho phép làm lại commit.

### #83. Sự khác biệt giữa fork và clone trên GitHub là gì?
**Mức độ:** `Junior`

Fork tạo một bản sao đầy đủ của kho trên tài khoản GitHub của bạn, cho phép đóng góp vào các dự án mà bạn không phải là cộng tác viên. Clone tải xuống kho cục bộ về máy của bạn. Để đóng góp cho một dự án mã nguồn mở, hãy fork trước, sau đó clone fork, thực hiện các thay đổi và gửi Pull Request.
