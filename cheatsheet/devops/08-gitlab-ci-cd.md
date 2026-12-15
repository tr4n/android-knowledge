# 08. GitLab CI/CD

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#149** (`Mid-level`) — Tên của tệp cấu hình để định nghĩa các pipeline GitLab CI/CD là gì?
- **#150** (`Mid-level`) — Một 'stage' đại diện cho điều gì trong GitLab CI/CD?
- **#151** (`Mid-level`) — Sự khác biệt chính giữa 'artifacts' và 'cache' trong GitLab CI là gì?
- **#152** (`Mid-level`) — Từ khóa nào kiểm soát thời điểm một job thực thi trong GitLab CI?
- **#153** (`Mid-level`) — GitLab Runner là gì?
- **#154** (`Mid-level`) — Làm thế nào để định nghĩa các stages tùy chỉnh trong GitLab CI?
- **#155** (`Mid-level`) — Từ khóa nào chỉ định Docker image dùng cho một job?
- **#156** (`Mid-level`) — Khi nào nên dùng 'needs' thay vì chỉ dựa vào các stage?
- **#157** (`Mid-level`) — Làm thế nào để bảo vệ các secret nhạy cảm trong GitLab CI?
- **#158** (`Mid-level`) — Một 'environment' đại diện cho điều gì trong GitLab CI/CD?
- **#159** (`Mid-level`) — Làm thế nào để tái sử dụng cấu hình chung trên nhiều job GitLab CI?
- **#160** (`Mid-level`) — Làm thế nào để kích hoạt một job chỉ trên branch main?
- **#161** (`Mid-level`) — Lợi ích chính của từ khóa 'dependencies' trong GitLab CI là gì?
- **#162** (`Mid-level`) — Làm thế nào để thực thi một job thủ công thay vì tự động?
- **#163** (`Mid-level`) — Làm thế nào để cấu hình cache nhằm tăng tốc các build npm trong GitLab CI?
- **#164** (`Mid-level`) — Từ khóa 'services' cho phép làm gì trong GitLab CI?
- **#165** (`Mid-level`) — Làm thế nào để debug một job GitLab CI thất bại với lỗi khó hiểu?
- **#166** (`Mid-level`) — Làm thế nào để tối ưu hóa một pipeline GitLab CI mất 30 phút?
- **#167** (`Mid-level`) — Làm thế nào để kích hoạt một pipeline trên một dự án GitLab khác?
- **#168** (`Mid-level`) — Làm thế nào để ngăn pipeline chạy trên các commit merge tự động?
- **#169** (`Mid-level`) — Lợi ích của việc sử dụng 'include' với các template từ xa là gì?
- **#170** (`Mid-level`) — Làm thế nào để quản lý các deployment với rollback tự động khi thất bại trong GitLab CI?

---

## Câu hỏi & Câu trả lời nhanh

### #149. Tên của tệp cấu hình để định nghĩa các pipeline GitLab CI/CD là gì?
**Mức độ:** `Mid-level`

Tệp .gitlab-ci.yml nằm ở thư mục gốc của repository định nghĩa tất cả các pipeline, stages, jobs và cấu hình CI/CD. GitLab tự động phát hiện tệp này và thực thi pipeline trên mỗi push hoặc merge request. Định dạng YAML cung cấp cú pháp khai báo để định nghĩa hạ tầng pipeline dưới dạng mã.

### #150. Một 'stage' đại diện cho điều gì trong GitLab CI/CD?
**Mức độ:** `Mid-level`

Stage là một giai đoạn logic của pipeline nhóm nhiều jobs được thực thi song song. Các stages chạy tuần tự theo thứ tự đã định (ví dụ: build → test → deploy). Các jobs trong cùng một stage có thể chạy song song nếu có nhiều runners khả dụng. Nếu một job thất bại trong một stage, pipeline sẽ dừng theo mặc định.

### #151. Sự khác biệt chính giữa 'artifacts' và 'cache' trong GitLab CI là gì?
**Mức độ:** `Mid-level`

Artifacts là các tệp được tạo bởi một job và chuyển cho các jobs tiếp theo hoặc có thể tải xuống (ví dụ: binary đã biên dịch, báo cáo test). Cache lưu trữ các dependency để tăng tốc build (ví dụ: node_modules, .m2). Artifacts được đảm bảo giữa các jobs, cache là best-effort. Cache sử dụng một key để chia sẻ giữa các pipeline, artifacts theo từng pipeline.

### #152. Từ khóa nào kiểm soát thời điểm một job thực thi trong GitLab CI?
**Mức độ:** `Mid-level`

Từ khóa 'rules' định nghĩa các điều kiện thực thi của một job với cú pháp khai báo hiện đại (if, changes, exists). Nó thay thế cú pháp 'only/except' cũ. Rules cho phép kiểm soát việc thực thi dựa trên branch, thay đổi tệp, biến, hoặc merge request. Đây là tiêu chuẩn được khuyến nghị kể từ GitLab 12.3.

### #153. GitLab Runner là gì?
**Mức độ:** `Mid-level`

GitLab Runner là một agent thực thi các jobs được định nghĩa trong .gitlab-ci.yml. Runners có thể là shared (chia sẻ giữa các dự án), specific (dành riêng cho một dự án), hoặc group (chia sẻ ở cấp group). Chúng hỗ trợ nhiều executors (shell, docker, kubernetes). Runners đăng ký với instance GitLab và lấy các jobs để thực thi.

### #154. Làm thế nào để định nghĩa các stages tùy chỉnh trong GitLab CI?
**Mức độ:** `Mid-level`

Phần 'stages' ở cấp gốc định nghĩa các stages tùy chỉnh theo thứ tự thực thi mong muốn. Theo mặc định, GitLab sử dụng build, test, deploy. Sau đó các jobs tham chiếu các stages này qua từ khóa 'stage'. Thứ tự các stages trong danh sách quyết định thứ tự thực thi pipeline. Nếu một stage không có jobs, nó sẽ bị bỏ qua.

### #155. Từ khóa nào chỉ định Docker image dùng cho một job?
**Mức độ:** `Mid-level`

Từ khóa 'image' định nghĩa Docker image mà job được thực thi bên trong. Nó có thể được định nghĩa ở cấp toàn cục (tất cả các job) hoặc theo từng job. Image phải có sẵn trên Docker Hub hoặc một registry riêng đã được cấu hình. Việc dùng 'image' mang lại môi trường thực thi cô lập và có thể tái tạo cho mỗi job.

### #156. Khi nào nên dùng 'needs' thay vì chỉ dựa vào các stage?
**Mức độ:** `Mid-level`

Từ khóa 'needs' tạo các phụ thuộc rõ ràng giữa các job mà không phải chờ toàn bộ stage trước hoàn tất, qua đó kích hoạt DAG (Directed Acyclic Graphs). Điều này cho phép chạy job ngay khi các phụ thuộc của chúng được thỏa mãn, giảm tổng thời gian pipeline. Hữu ích để tối đa hóa song song hóa và tối ưu thời lượng của các pipeline phức tạp.

### #157. Làm thế nào để bảo vệ các secret nhạy cảm trong GitLab CI?
**Mức độ:** `Mid-level`

Sử dụng CI/CD Variables trong Settings > CI/CD > Variables với tùy chọn 'Masked' để ẩn giá trị trong log và 'Protected' để giới hạn ở các branch được bảo vệ. Các biến được mã hóa khi lưu trữ. Để tăng cường bảo mật, tích hợp HashiCorp Vault hoặc dùng OIDC với cloud providers. Không bao giờ hardcode secret trong .gitlab-ci.yml.

### #158. Một 'environment' đại diện cho điều gì trong GitLab CI/CD?
**Mức độ:** `Mid-level`

Một environment đại diện cho một môi trường triển khai (staging, production, review apps) với theo dõi triển khai, rollback và lịch sử. GitLab hiển thị trạng thái environment trong Operations > Environments. Environment cho phép định nghĩa URL triển khai, cấu hình auto-stop cho review apps và quản lý triển khai thủ công hoặc tự động.

### #159. Làm thế nào để tái sử dụng cấu hình chung trên nhiều job GitLab CI?
**Mức độ:** `Mid-level`

Dùng từ khóa 'extends' để kế thừa từ một template hoặc 'include' để nhập các file YAML bên ngoài. Mẫu YAML anchors (&, *, <<) cũng cho phép tái sử dụng các khối. Template có thể là cục bộ hoặc từ xa (repo khác, URL). 'extends' cho phép tạo các cấu hình phức tạp bằng cách kế thừa từ nhiều template.

### #160. Làm thế nào để kích hoạt một job chỉ trên branch main?
**Mức độ:** `Mid-level`

Dùng 'rules' với điều kiện 'if: $CI_COMMIT_BRANCH == "main"' để chạy job chỉ trên main. Cách tiếp cận hiện đại này thay thế cho 'only: - main'. Có thể kết hợp nhiều điều kiện với các toán tử logic cho các quy tắc phức tạp. Các predefined variables CI/CD giúp dễ dàng nhắm tới branch, tag, merge request.

### #161. Lợi ích chính của từ khóa 'dependencies' trong GitLab CI là gì?
**Mức độ:** `Mid-level`

Từ khóa 'dependencies' cho phép chỉ định chính xác nhận artifacts từ những job nào, thay vì nhận tất cả artifacts từ các stage trước đó. Điều này giảm thời gian tải xuống và dung lượng đĩa, cải thiện hiệu suất pipeline. Hữu ích khi một job chỉ cần một số artifacts cụ thể. Với 'dependencies: []', không có artifacts nào được tải xuống.

### #162. Làm thế nào để thực thi một job thủ công thay vì tự động?
**Mức độ:** `Mid-level`

Sử dụng 'when: manual' để tạo một job chờ can thiệp thủ công trước khi thực thi. Job hiển thị với nút play trong giao diện GitLab. Hữu ích cho các lần triển khai production cần sự phê duyệt của con người. Có thể kết hợp với 'allow_failure: false' để chặn pipeline cho đến khi job thủ công được kích hoạt.

### #163. Làm thế nào để cấu hình cache nhằm tăng tốc các build npm trong GitLab CI?
**Mức độ:** `Mid-level`

Định nghĩa cache với key dựa trên lock file và path trỏ tới node_modules. Key 'files: [package-lock.json]' chỉ tái tạo cache khi các dependency thay đổi. Policy 'pull-push' tải xuống và cập nhật cache. Điều này tránh việc cài lại tất cả dependency ở mỗi pipeline, giảm đáng kể thời gian build.

### #164. Từ khóa 'services' cho phép làm gì trong GitLab CI?
**Mức độ:** `Mid-level`

Từ khóa 'services' cho phép khởi động các container Docker bổ sung (databases, cache, v.v.) có thể truy cập từ job chính qua hostname của chúng. Hữu ích cho các bài test tích hợp cần PostgreSQL, MySQL, Redis, v.v. Các service chạy song song với job và tự động dừng khi kết thúc. Alias cho phép tùy chỉnh hostname.

### #165. Làm thế nào để debug một job GitLab CI thất bại với lỗi khó hiểu?
**Mức độ:** `Mid-level`

Bật 'CI_DEBUG_TRACE: "true"' trong các biến CI/CD để có log chi tiết với tất cả các lệnh được thực thi. Sử dụng 'artifacts: paths: [logs/]' để thu thập log ứng dụng. Kiểm tra các biến môi trường bằng 'printenv'. Test cục bộ bằng 'gitlab-runner exec docker'. Kiểm tra log của runner để tìm lỗi hệ thống.

### #166. Làm thế nào để tối ưu hóa một pipeline GitLab CI mất 30 phút?
**Mức độ:** `Mid-level`

Sử dụng DAG với 'needs' để song song hóa việc thực thi, cấu hình cache hiệu quả cho các dependency, giảm kích thước image Docker bằng multi-stage builds, giới hạn artifacts truyền đi với 'dependencies', dùng 'interruptible: true' để hủy các job lỗi thời. Chia các test thành nhiều job song song. Giám sát bằng GitLab Pipeline Analytics để xác định các điểm nghẽn.

### #167. Làm thế nào để kích hoạt một pipeline trên một dự án GitLab khác?
**Mức độ:** `Mid-level`

Sử dụng từ khóa 'trigger' với path của dự án để kích hoạt một downstream pipeline trong dự án khác. Điều này tạo ra multi-project pipelines. Biến có thể được truyền qua 'variables:'. Dùng 'strategy: depend' để chờ pipeline được kích hoạt hoàn tất. Trigger token cũng cho phép kích hoạt qua API cho các tích hợp bên ngoài.

### #168. Làm thế nào để ngăn pipeline chạy trên các commit merge tự động?
**Mức độ:** `Mid-level`

Sử dụng 'rules' với điều kiện 'if: $CI_COMMIT_MESSAGE !~ /^Merge branch/' hoặc 'workflow: rules' để kiểm soát việc thực thi pipeline trên toàn cục. Biến CI_MERGE_REQUEST_ID phát hiện các merge request. Kết hợp nhiều điều kiện với toán tử regex để lọc tinh vi. Workflow rules được áp dụng trước tất cả các job để tối ưu hóa tài nguyên.

### #169. Lợi ích của việc sử dụng 'include' với các template từ xa là gì?
**Mức độ:** `Mid-level`

Cho phép tập trung hóa các cấu hình CI/CD chung trong một repository chuyên dụng và tái sử dụng chúng trên tất cả các dự án. Giúp việc bảo trì dễ dàng hơn, đảm bảo tính nhất quán của các thực hành và cho phép cập nhật tập trung. Hỗ trợ include: local, file, remote, template. Các template chính thức của GitLab (Auto-DevOps, Security) cũng có sẵn. Quản lý phiên bản các include với các ref cụ thể.

### #170. Làm thế nào để quản lý các deployment với rollback tự động khi thất bại trong GitLab CI?
**Mức độ:** `Mid-level`

Sử dụng 'environment: action: rollback' trong một job được điều kiện hóa bởi sự thất bại của deployment với 'when: on_failure'. Kết hợp với GitLab environments để theo dõi. Lưu trạng thái trước đó trong artifacts hoặc external state (S3, v.v.). Triển khai các health check sau deployment. Đối với Kubernetes, sử dụng Helm rollback hoặc ArgoCD sync với auto-rollback. Định nghĩa các chỉ số SLO để kích hoạt rollback tự động.
