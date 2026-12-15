# 01. Quản lý phiên bản & Git

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Git là gì?
- **#2** (`Junior`) — Lệnh nào khởi tạo một repository Git mới trong một thư mục?
- **#3** (`Junior`) — Lệnh nào thêm tệp vào staging area (index) trước khi commit?
- **#4** (`Junior`) — Lệnh nào ghi lại các thay đổi từ staging area vào lịch sử Git?
- **#5** (`Junior`) — Làm thế nào để tạo một branch Git mới và chuyển sang nó ngay lập tức?
- **#6** (`Junior`) — Lệnh nào liệt kê tất cả branch local và chỉ ra branch đang hoạt động?
- **#7** (`Junior`) — Làm thế nào để merge một feature branch vào branch main?
- **#8** (`Junior`) — Sự khác biệt chính giữa git merge và git rebase là gì?
- **#9** (`Junior`) — Làm thế nào để xác định các tệp xung đột trong quá trình merge?
- **#10** (`Junior`) — Lệnh nào thêm một repository remote có tên origin trỏ tới một URL?
- **#11** (`Junior`) — Làm thế nào để gửi các commit local đến repository remote origin trên branch main?
- **#12** (`Junior`) — Sự khác biệt giữa git pull và git fetch là gì?
- **#13** (`Junior`) — Pull Request (PR) trong workflow Git là gì?
- **#14** (`Junior`) — Trong workflow Gitflow, branch nào đóng vai trò là cơ sở cho các tính năng mới?
- **#15** (`Junior`) — Theo quy ước commit (Conventional Commits), tiền tố nào được sử dụng cho việc sửa lỗi?
- **#16** (`Junior`) — Lệnh nào hiển thị lịch sử commit ở định dạng nén (một commit mỗi dòng)?
- **#17** (`Junior`) — Làm thế nào để hủy bỏ các thay đổi chưa commit trong một tệp và trở về trạng thái commit cuối cùng?
- **#18** (`Junior`) — Lệnh nào tạm thời gác các thay đổi local sang một bên để làm việc khác?
- **#19** (`Junior`) — Làm thế nào để xóa một branch local đã được merge?
- **#20** (`Junior`) — Mục đích của tệp .gitignore là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Git là gì?
**Mức độ:** `Junior`

Git là một hệ thống quản lý phiên bản phân tán theo dõi các thay đổi của mã nguồn theo thời gian. Mỗi developer có một bản sao đầy đủ lịch sử dự án trên máy local của mình, khác với các hệ thống tập trung như SVN. Điều này cho phép làm việc offline và cung cấp khả năng phục hồi tốt hơn vì không có điểm thất bại duy nhất.

### #2. Lệnh nào khởi tạo một repository Git mới trong một thư mục?
**Mức độ:** `Junior`

Lệnh git init tạo một repository Git local mới trong thư mục hiện tại bằng cách tạo một thư mục con ẩn .git chứa tất cả các tệp metadata của repository. Lệnh này là bước đầu tiên để bắt đầu theo dõi các thay đổi với Git trong một dự án hiện có hoặc mới.

### #3. Lệnh nào thêm tệp vào staging area (index) trước khi commit?
**Mức độ:** `Junior`

Lệnh git add cho phép thêm các thay đổi của tệp vào staging area (vùng trung chuyển). Bước trung gian giữa sửa đổi và commit này cho phép bạn chọn chính xác những thay đổi nào sẽ được đưa vào commit tiếp theo. Ví dụ, git add . thêm tất cả các tệp đã sửa đổi, trong khi git add file.txt chỉ thêm tệp cụ thể đó.

### #4. Lệnh nào ghi lại các thay đổi từ staging area vào lịch sử Git?
**Mức độ:** `Junior`

Lệnh git commit tạo một điểm mới trong lịch sử dự án (snapshot) chứa tất cả các thay đổi có trong staging area. Tùy chọn -m cho phép bạn thêm trực tiếp một thông điệp commit mô tả. Một commit đại diện cho một đơn vị thay đổi nguyên tử và nên đi kèm với một thông điệp rõ ràng giải thích lý do thay đổi được thực hiện, không chỉ những gì đã thay đổi.

### #5. Làm thế nào để tạo một branch Git mới và chuyển sang nó ngay lập tức?
**Mức độ:** `Junior`

Lệnh git checkout -b new-branch tạo một branch mới và tự động chuyển sang nó trong một lệnh. Từ Git 2.23, được khuyến nghị sử dụng git switch -c new-branch có cùng chức năng nhưng cú pháp trực quan hơn. Branches cho phép phát triển các tính năng hoặc sửa lỗi một cách độc lập mà không ảnh hưởng đến branch chính.

### #6. Lệnh nào liệt kê tất cả branch local và chỉ ra branch đang hoạt động?
**Mức độ:** `Junior`

Lệnh git branch (không có đối số) hiển thị tất cả các branch local, với dấu hoa thị trước branch hiện tại. Để xem cả các branch remote, sử dụng git branch -a (tất cả) hoặc git branch -r (chỉ remote). Branch đang hoạt động là branch mà các commit tiếp theo sẽ được ghi vào.

### #7. Làm thế nào để merge một feature branch vào branch main?
**Mức độ:** `Junior`

Để merge một feature branch vào main, đầu tiên chuyển sang main bằng git checkout main, sau đó thực thi git merge feature. Lệnh này tích hợp tất cả các commit từ feature branch vào main. Nếu không có xung đột, Git tự động tạo một merge commit. Trong trường hợp có xung đột, chúng phải được giải quyết thủ công trước khi hoàn tất merge.

### #8. Sự khác biệt chính giữa git merge và git rebase là gì?
**Mức độ:** `Junior`

Git merge tạo một merge commit mới kết hợp lịch sử của hai branch, bảo toàn lịch sử theo thứ tự thời gian đầy đủ. Git rebase viết lại lịch sử bằng cách phát lại các commit từ một branch lên trên một branch khác, tạo ra một lịch sử tuyến tính sạch hơn. Rebase lý tưởng để dọn dẹp lịch sử trước khi merge vào main, nhưng không bao giờ nên được sử dụng trên các branch công khai chia sẻ vì nó viết lại lịch sử.

### #9. Làm thế nào để xác định các tệp xung đột trong quá trình merge?
**Mức độ:** `Junior`

Lệnh git status hiển thị trạng thái repository và liệt kê các tệp xung đột với trạng thái "both modified" hoặc "Unmerged paths". Các tệp xung đột chứa các dấu hiệu xung đột <<<<<<<, =======, và >>>>>>> phân định các phiên bản xung đột. Sau khi giải quyết xung đột thủ công bằng cách chỉnh sửa các tệp, chúng phải được thêm bằng git add rồi hoàn tất bằng git commit.

### #10. Lệnh nào thêm một repository remote có tên origin trỏ tới một URL?
**Mức độ:** `Junior`

Lệnh git remote add origin <url> thêm một repository remote với tên quy ước "origin". Tên này được sử dụng mặc định khi clone một repository. Các repository remote cho phép đồng bộ hóa mã với các máy chủ như GitHub, GitLab hoặc Bitbucket. Bạn có thể liệt kê các repository remote bằng git remote -v và thêm nhiều cái với các tên khác nhau để cộng tác với nhiều nguồn.

### #11. Làm thế nào để gửi các commit local đến repository remote origin trên branch main?
**Mức độ:** `Junior`

Lệnh git push origin main gửi các commit từ branch local main đến repository remote origin. Tùy chọn -u (hoặc --set-upstream) có thể được thêm trong lần push đầu tiên để cấu hình theo dõi tự động: git push -u origin main. Sau đó, một git push đơn giản sẽ đủ vì Git sẽ biết branch remote liên kết. Push thất bại nếu branch remote có commit không có cục bộ, yêu cầu git pull trước.

### #12. Sự khác biệt giữa git pull và git fetch là gì?
**Mức độ:** `Junior`

Git fetch tải các thay đổi từ repository remote mà không merge chúng với branch local, cho phép kiểm tra các thay đổi trước khi tích hợp. Git pull tương đương với git fetch theo sau là git merge: nó tải và tự động merge các thay đổi remote vào branch hiện tại. Sử dụng fetch an toàn hơn vì nó cho phép kiểm tra các thay đổi trước khi tích hợp, tránh xung đột bất ngờ.

### #13. Pull Request (PR) trong workflow Git là gì?
**Mức độ:** `Junior`

Pull Request là một tính năng của các nền tảng như GitHub, GitLab (Merge Request) và Bitbucket cho phép đề xuất thay đổi từ branch này sang branch khác (thường là feature sang main). Nó tạo điều kiện cho code review, thảo luận và phê duyệt cộng tác trước khi merge. PR cho phép comment trên mã từng dòng, chạy các test tự động qua CI/CD và đảm bảo chất lượng mã trước khi tích hợp vào branch chính.

### #14. Trong workflow Gitflow, branch nào đóng vai trò là cơ sở cho các tính năng mới?
**Mức độ:** `Junior`

Trong Gitflow, branch develop đóng vai trò là branch tích hợp cho các tính năng mới. Các developer tạo các feature branch từ develop, sau đó merge các thay đổi của họ trở lại develop khi hoàn thành. Branch main (hoặc master) chỉ chứa mã sản xuất, ổn định và đã được kiểm thử. Các release branch chuẩn bị các phiên bản mới trước khi merge vào main và develop, và các hotfix branch cho phép sửa nhanh các lỗi sản xuất.

### #15. Theo quy ước commit (Conventional Commits), tiền tố nào được sử dụng cho việc sửa lỗi?
**Mức độ:** `Junior`

Quy ước Conventional Commits khuyến nghị tiền tố "fix:" cho việc sửa lỗi. Các tiền tố phổ biến khác bao gồm "feat:" cho tính năng mới, "docs:" cho tài liệu, "refactor:" cho refactoring, "test:" cho test, "chore:" cho các tác vụ bảo trì, và "perf:" cho tối ưu hóa hiệu suất. Các quy ước này tạo điều kiện cho việc tạo changelog tự động và semantic versioning (SemVer).

### #16. Lệnh nào hiển thị lịch sử commit ở định dạng nén (một commit mỗi dòng)?
**Mức độ:** `Junior`

Lệnh git log --oneline hiển thị lịch sử commit ở định dạng nén với một commit mỗi dòng, chỉ hiển thị hash ngắn và thông điệp commit. Chế độ xem này lý tưởng để có cái nhìn tổng quan nhanh về lịch sử. Các tùy chọn hữu ích khác bao gồm git log --graph để trực quan hóa các branch theo dạng đồ họa, --all cho tất cả các branch, và --decorate để hiển thị các tham chiếu (branches, tags).

### #17. Làm thế nào để hủy bỏ các thay đổi chưa commit trong một tệp và trở về trạng thái commit cuối cùng?
**Mức độ:** `Junior`

Lệnh git restore file.txt (hoặc git checkout -- file.txt trong các phiên bản cũ) khôi phục tệp về trạng thái commit cuối cùng của nó, hủy bỏ tất cả các thay đổi cục bộ chưa commit. Thao tác này có tính phá hủy và không thể đảo ngược. Để chỉ unstage các thay đổi mà không xóa chúng, sử dụng git restore --staged file.txt. Từ Git 2.23, git restore dần thay thế git checkout cho việc khôi phục tệp.

### #18. Lệnh nào tạm thời gác các thay đổi local sang một bên để làm việc khác?
**Mức độ:** `Junior`

Lệnh git stash tạm thời lưu các thay đổi local (các tệp được theo dõi) vào một stack, làm sạch thư mục làm việc để cho phép chuyển đổi branch hoặc làm việc khác. Để lấy lại các thay đổi sau, sử dụng git stash pop (áp dụng và xóa khỏi stash) hoặc git stash apply (áp dụng mà không xóa). git stash list hiển thị tất cả các stash đã lưu. Hữu ích để quản lý các thay đổi chưa hoàn thành khi một tác vụ khẩn cấp đến.

### #19. Làm thế nào để xóa một branch local đã được merge?
**Mức độ:** `Junior`

Lệnh git branch -d branch-name xóa một branch local đã được merge vào branch hiện tại. Tùy chọn -d (delete) an toàn vì Git từ chối xóa một branch chưa được merge để tránh mất mã. Để buộc xóa một branch chưa được merge, sử dụng -D (chữ hoa). Để xóa một branch remote, sử dụng git push origin --delete branch-name. Dọn dẹp các branch cũ thường xuyên cải thiện khả năng đọc của repository.

### #20. Mục đích của tệp .gitignore là gì?
**Mức độ:** `Junior`

Tệp .gitignore xác định cố ý những tệp hoặc thư mục nào mà Git nên bỏ qua và không theo dõi trong kiểm soát phiên bản. Nó cần thiết để loại trừ các tệp được tạo tự động (node_modules/, .env, build/, logs/), các tệp cấu hình dành riêng cho IDE, hoặc các tệp nhạy cảm. Mỗi dòng trong .gitignore chứa một pattern (hỗ trợ wildcard) khớp với các tệp cần bỏ qua. Các mẫu .gitignore tồn tại cho mỗi ngôn ngữ/framework trên gitignore.io.
