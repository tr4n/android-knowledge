# 02. Git & GitHub - Kiến thức cơ bản

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#21** (`Junior`) — Lệnh nào khởi tạo một Git repository mới trong thư mục hiện có?
- **#22** (`Junior`) — Sự khác biệt giữa git clone và git init là gì?
- **#23** (`Junior`) — Lệnh nào tạo một nhánh mới và chuyển sang nó trong một thao tác duy nhất?
- **#24** (`Junior`) — Sự khác biệt chính giữa git merge và git rebase là gì?
- **#25** (`Junior`) — Tại sao nên tránh rebase các commit đã được push lên một nhánh chia sẻ?
- **#26** (`Junior`) — Pull Request (hoặc Merge Request) trên GitHub/GitLab là gì?
- **#27** (`Junior`) — Trong mô hình Gitflow, vai trò của nhánh develop là gì?
- **#28** (`Junior`) — Nhánh hotfix trong mô hình Gitflow là gì?
- **#29** (`Junior`) — Mục đích của tệp .gitignore là gì?
- **#30** (`Junior`) — Làm thế nào để bỏ qua một tệp đã được Git theo dõi sau khi thêm vào .gitignore?
- **#31** (`Junior`) — Git hook là gì và chúng được lưu trữ trong thư mục nào?
- **#32** (`Junior`) — Hook pre-commit được dùng để làm gì và trường hợp sử dụng điển hình là gì?
- **#33** (`Junior`) — GitHub Actions là gì và workflow được kích hoạt như thế nào?
- **#34** (`Junior`) — Cấu trúc cơ bản của một tệp workflow GitHub Actions là gì?
- **#35** (`Junior`) — Lệnh nào hiển thị lịch sử commit ở định dạng cô đọng với một dòng cho mỗi commit?
- **#36** (`Junior`) — Sự khác biệt giữa git fetch và git pull là gì?
- **#37** (`Junior`) — Làm thế nào để hoàn tác commit cuối cùng trong khi vẫn giữ các thay đổi trong working directory?
- **#38** (`Junior`) — Sự khác biệt giữa git reset và git revert là gì?
- **#39** (`Junior`) — Làm thế nào để giải quyết xung đột merge trong Git?
- **#40** (`Junior`) — git stash được dùng để làm gì và khi nào nên sử dụng?

---

## Câu hỏi & Câu trả lời nhanh

### #21. Lệnh nào khởi tạo một Git repository mới trong thư mục hiện có?
**Mức độ:** `Junior`

Lệnh git init tạo một Git repository mới trong thư mục hiện tại bằng cách khởi tạo thư mục con .git chứa tất cả các tệp cần thiết cho việc quản lý phiên bản. Lệnh này là bước đầu tiên để bắt đầu theo dõi các thay đổi của một dự án hiện có.

### #22. Sự khác biệt giữa git clone và git init là gì?
**Mức độ:** `Junior`

git init tạo một repository trống mới trong thư mục hiện tại, trong khi git clone sao chép một repository remote hiện có sang máy cục bộ, bao gồm toàn bộ lịch sử commit và các nhánh. git clone cũng tự động thiết lập kết nối với repository remote (origin).

### #23. Lệnh nào tạo một nhánh mới và chuyển sang nó trong một thao tác duy nhất?
**Mức độ:** `Junior`

Lệnh git checkout -b tên_nhánh tạo một nhánh mới và chuyển sang nó ngay lập tức. Từ Git 2.23, có thể dùng git switch -c tên_nhánh rõ ràng hơn. Các lệnh này tránh việc phải làm git branch rồi git checkout.

### #24. Sự khác biệt chính giữa git merge và git rebase là gì?
**Mức độ:** `Junior`

git merge tạo một merge commit bảo toàn lịch sử của cả hai nhánh, hiển thị rõ khi chúng phân nhánh và hợp nhất. git rebase viết lại lịch sử bằng cách di chuyển commit từ một nhánh sang nhánh khác, tạo ra lịch sử tuyến tính nhưng thay đổi SHA của commit.

### #25. Tại sao nên tránh rebase các commit đã được push lên một nhánh chia sẻ?
**Mức độ:** `Junior`

Rebase viết lại lịch sử bằng cách tạo các commit mới với SHA khác. Nếu các nhà phát triển khác đã dựa công việc của họ trên các commit cũ, họ sẽ gặp xung đột và cần đồng bộ lại công việc. Đây là quy tắc vàng: không bao giờ rebase các commit công khai.

### #26. Pull Request (hoặc Merge Request) trên GitHub/GitLab là gì?
**Mức độ:** `Junior`

Pull Request là yêu cầu hợp nhất một nhánh vào nhánh khác, thường là từ một nhánh feature vào main. Nó cho phép review code đồng nghiệp, thảo luận, kiểm thử tự động qua CI/CD và phê duyệt trước khi tích hợp. Đây là yếu tố trung tâm của workflow cộng tác hiện đại.

### #27. Trong mô hình Gitflow, vai trò của nhánh develop là gì?
**Mức độ:** `Junior`

Trong Gitflow, develop là nhánh tích hợp chính nơi tất cả các feature được hợp nhất sau khi hoàn thành. Nó đại diện cho trạng thái phát triển mới nhất và là nền tảng để tạo các nhánh release. Nhánh main chỉ nhận code đã được xác thực để sản xuất.

### #28. Nhánh hotfix trong mô hình Gitflow là gì?
**Mức độ:** `Junior`

Nhánh hotfix được tạo trực tiếp từ main để sửa một lỗi nghiêm trọng trong sản xuất. Khi bản sửa lỗi được xác thực, nó được merge vào cả main (để triển khai ngay lập tức) và develop (để bản sửa lỗi được đưa vào các phát triển tương lai).

### #29. Mục đích của tệp .gitignore là gì?
**Mức độ:** `Junior`

Tệp .gitignore chỉ định các tệp và thư mục mà Git nên bỏ qua và không theo dõi. Nó cần thiết để loại trừ các tệp được tạo (node_modules, __pycache__), các tệp cấu hình cục bộ (.env), các artifact của build và các tệp nhạy cảm chứa secrets.

### #30. Làm thế nào để bỏ qua một tệp đã được Git theo dõi sau khi thêm vào .gitignore?
**Mức độ:** `Junior`

Việc thêm tệp vào .gitignore là không đủ nếu tệp đã được theo dõi. Đầu tiên xóa nó khỏi theo dõi bằng git rm --cached file, sau đó commit thay đổi đó. Tệp sẽ vẫn ở trên đĩa nhưng không còn được quản lý phiên bản nữa. Đối với thư mục, sử dụng git rm -r --cached directory.

### #31. Git hook là gì và chúng được lưu trữ trong thư mục nào?
**Mức độ:** `Junior`

Git hooks là các script được thực thi tự động trong các sự kiện Git cụ thể (commit, push, merge). Chúng được lưu trữ trong thư mục .git/hooks của repository. Các hook phổ biến bao gồm pre-commit (kiểm tra trước khi commit), pre-push (kiểm thử trước khi push), và commit-msg (xác thực thông điệp).

### #32. Hook pre-commit được dùng để làm gì và trường hợp sử dụng điển hình là gì?
**Mức độ:** `Junior`

Hook pre-commit chạy trước mỗi commit và có thể hủy nó nếu script trả về mã lỗi khác không. Nó thường được sử dụng để chạy các linter (Ruff, ESLint), bộ định dạng mã (Black, Prettier) hoặc các bài kiểm thử nhanh để đảm bảo chất lượng mã trước khi nó đi vào lịch sử.

### #33. GitHub Actions là gì và workflow được kích hoạt như thế nào?
**Mức độ:** `Junior`

GitHub Actions là một nền tảng CI/CD được tích hợp vào GitHub để tự động hóa các workflow. Một workflow được định nghĩa trong tệp YAML trong .github/workflows/ và có thể được kích hoạt bởi các sự kiện (push, pull_request, schedule) hoặc thủ công (workflow_dispatch). Nó thực thi các job trên các runner.

### #34. Cấu trúc cơ bản của một tệp workflow GitHub Actions là gì?
**Mức độ:** `Junior`

Một workflow GitHub Actions chứa một tên (name), các trigger (on) và các job. Mỗi job xác định một runner (runs-on) và các step. Các step có thể sử dụng các action được định nghĩa sẵn (uses) hoặc chạy các lệnh (run). Các job chạy song song theo mặc định trừ khi needs được chỉ định.

### #35. Lệnh nào hiển thị lịch sử commit ở định dạng cô đọng với một dòng cho mỗi commit?
**Mức độ:** `Junior`

Lệnh git log --oneline hiển thị mỗi commit trên một dòng duy nhất với SHA viết tắt và thông điệp. Các tùy chọn hữu ích khác bao gồm --graph để trực quan hóa các nhánh, --all để xem tất cả các nhánh và -n để giới hạn số lượng commit được hiển thị.

### #36. Sự khác biệt giữa git fetch và git pull là gì?
**Mức độ:** `Junior`

git fetch tải xuống các commit và tham chiếu từ repository remote mà không sửa đổi nhánh cục bộ, cho phép xem các thay đổi trước khi tích hợp chúng. git pull kết hợp git fetch và git merge (hoặc rebase nếu được cấu hình), trực tiếp áp dụng các thay đổi remote vào nhánh cục bộ.

### #37. Làm thế nào để hoàn tác commit cuối cùng trong khi vẫn giữ các thay đổi trong working directory?
**Mức độ:** `Junior`

Lệnh git reset --soft HEAD~1 hoàn tác commit cuối cùng trong khi vẫn giữ các thay đổi đã staged. Với --mixed (mặc định), các thay đổi được unstaged nhưng vẫn ở trong working directory. Với --hard, tất cả các thay đổi đều bị mất, điều này là phá hủy.

### #38. Sự khác biệt giữa git reset và git revert là gì?
**Mức độ:** `Junior`

git reset sửa đổi lịch sử bằng cách di chuyển HEAD đến một commit trước đó, có thể gây ra vấn đề trên các nhánh chia sẻ. git revert tạo một commit mới hoàn tác các thay đổi từ một commit cụ thể mà không sửa đổi lịch sử hiện có, làm cho nó an toàn cho các nhánh chia sẻ.

### #39. Làm thế nào để giải quyết xung đột merge trong Git?
**Mức độ:** `Junior`

Khi có xung đột, Git đánh dấu các tệp bị ảnh hưởng bằng các dấu hiệu xung đột (<<<<<<<, =======, >>>>>>>). Chỉnh sửa thủ công mỗi tệp để chọn hoặc kết hợp các thay đổi, sau đó xóa các dấu hiệu. Sau đó sử dụng git add trên các tệp đã giải quyết và git commit để hoàn tất merge.

### #40. git stash được dùng để làm gì và khi nào nên sử dụng?
**Mức độ:** `Junior`

git stash tạm thời lưu các thay đổi chưa commit (staged và unstaged) vào một stack, cho phép trở về working directory sạch. Nó hữu ích để chuyển nhánh nhanh chóng mà không cần commit công việc chưa hoàn thành, hoặc áp dụng hotfix khẩn cấp. git stash pop khôi phục các thay đổi.
