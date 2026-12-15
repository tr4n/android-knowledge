# 07. GitHub Actions

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#127** (`Mid-level`) — Workflow trong GitHub Actions là gì?
- **#128** (`Mid-level`) — Cú pháp đúng để kích hoạt một workflow mỗi khi push lên nhánh main là gì?
- **#129** (`Mid-level`) — Sự khác biệt giữa job và step trong GitHub Actions là gì?
- **#130** (`Mid-level`) — Làm thế nào để tham chiếu một secret trong workflow GitHub Actions?
- **#131** (`Mid-level`) — Sự kiện nào kích hoạt một workflow khi tạo pull request?
- **#132** (`Mid-level`) — Làm thế nào để chỉ định hệ điều hành của runner trong một job?
- **#133** (`Mid-level`) — Action GitHub nào cho phép lấy mã của repository trong một workflow?
- **#134** (`Mid-level`) — Làm thế nào để chạy nhiều jobs song song trong một workflow?
- **#135** (`Mid-level`) — Lợi ích chính của việc sử dụng matrix strategy trong GitHub Actions là gì?
- **#136** (`Mid-level`) — Làm thế nào để tạo phụ thuộc giữa hai jobs trong GitHub Actions?
- **#137** (`Mid-level`) — Làm thế nào để cache các phụ thuộc npm trong workflow GitHub Actions?
- **#138** (`Mid-level`) — Lợi ích của việc dùng OIDC thay vì token tĩnh trong GitHub Actions là gì?
- **#139** (`Mid-level`) — Làm thế nào để sử dụng một action từ marketplace GitHub trong một workflow?
- **#140** (`Mid-level`) — Làm thế nào để truyền biến môi trường vào một step trong GitHub Actions?
- **#141** (`Mid-level`) — Cú pháp nào cho phép chạy một workflow thủ công từ giao diện GitHub?
- **#142** (`Mid-level`) — Làm thế nào để thực thi một step có điều kiện trong GitHub Actions?
- **#143** (`Mid-level`) — Làm thế nào để chia sẻ dữ liệu giữa các jobs trong cùng một workflow?
- **#144** (`Mid-level`) — Phương pháp tốt nhất để quản lý quyền trong workflow GitHub Actions là gì?
- **#145** (`Mid-level`) — Làm thế nào để tạo một workflow có thể tái sử dụng trong GitHub Actions?
- **#146** (`Mid-level`) — Làm thế nào để gỡ lỗi một workflow bị lỗi trong GitHub Actions?
- **#147** (`Mid-level`) — Lợi ích của việc sử dụng concurrency groups trong GitHub Actions là gì?
- **#148** (`Mid-level`) — Làm thế nào để tối ưu hóa thời gian thực thi của một workflow GitHub Actions?

---

## Câu hỏi & Câu trả lời nhanh

### #127. Workflow trong GitHub Actions là gì?
**Mức độ:** `Mid-level`

Workflow là một quy trình tự động có thể cấu hình được định nghĩa trong tệp YAML trong thư mục .github/workflows. Nó chứa một hoặc nhiều jobs được thực thi dựa trên các sự kiện trigger cụ thể. Workflows cho phép tự động hóa build, kiểm thử, triển khai và các tác vụ CI/CD khác trực tiếp từ GitHub.

### #128. Cú pháp đúng để kích hoạt một workflow mỗi khi push lên nhánh main là gì?
**Mức độ:** `Mid-level`

Cú pháp on: push: branches: [main] chỉ kích hoạt một workflow khi có push lên nhánh main. Cấu hình này rất phổ biến cho các workflow CI cần chạy mỗi khi có thay đổi mã trên nhánh chính.

### #129. Sự khác biệt giữa job và step trong GitHub Actions là gì?
**Mức độ:** `Mid-level`

Job là một đơn vị thực thi chứa nhiều steps và chạy trên một runner riêng. Steps là các tác vụ riêng lẻ được thực thi tuần tự trong cùng một job. Theo mặc định, các jobs có thể chạy song song, trong khi các steps trong một job luôn được thực thi theo thứ tự đã định nghĩa.

### #130. Làm thế nào để tham chiếu một secret trong workflow GitHub Actions?
**Mức độ:** `Mid-level`

Secrets được tham chiếu bằng cú pháp secrets.SECRET_NAME, trong đó SECRET_NAME là tên của secret được định nghĩa trong cài đặt repository. Cách tiếp cận này bảo vệ thông tin nhạy cảm như token API hoặc credentials bằng cách che giấu chúng trong logs và hạn chế quyền truy cập.

### #131. Sự kiện nào kích hoạt một workflow khi tạo pull request?
**Mức độ:** `Mid-level`

Sự kiện pull_request kích hoạt một workflow trong các hành động trên pull request, đặc biệt là khi tạo, cập nhật hoặc đóng. Sự kiện này rất cần thiết cho các workflow CI phải xác thực mã trước khi merge. Có thể lọc theo loại hành động như opened, synchronize hoặc closed.

### #132. Làm thế nào để chỉ định hệ điều hành của runner trong một job?
**Mức độ:** `Mid-level`

Khóa runs-on cho phép chỉ định hệ điều hành của runner. Các giá trị phổ biến là ubuntu-latest, windows-latest và macos-latest. GitHub cung cấp các runner được lưu trữ với nhiều OS khác nhau, và cũng có thể sử dụng self-hosted runner với các label tùy chỉnh.

### #133. Action GitHub nào cho phép lấy mã của repository trong một workflow?
**Mức độ:** `Mid-level`

Action actions/checkout được dùng để clone mã của repository vào runner. Action này hầu như luôn là step đầu tiên của một workflow vì nó cung cấp quyền truy cập vào mã nguồn để build, kiểm thử hoặc triển khai. Nó hỗ trợ checkout các nhánh cụ thể, commit chính xác và submodule.

### #134. Làm thế nào để chạy nhiều jobs song song trong một workflow?
**Mức độ:** `Mid-level`

Theo mặc định, các jobs được định nghĩa trong một workflow chạy song song trừ khi các phụ thuộc được chỉ định bằng khóa needs. Việc thực thi song song này giúp giảm tổng thời gian của workflow. Để buộc thực thi tuần tự, phải dùng needs để định nghĩa thứ tự thực thi.

### #135. Lợi ích chính của việc sử dụng matrix strategy trong GitHub Actions là gì?
**Mức độ:** `Mid-level`

Matrix strategy cho phép chạy một job với nhiều tổ hợp biến bằng cách tự động tạo các phiên bản job song song. Điều này rất hữu ích để kiểm thử trên các phiên bản ngôn ngữ, hệ điều hành hoặc cấu hình khác nhau mà không cần nhân bản mã workflow. Ví dụ, kiểm thử với Node 16, 18 và 20 cùng lúc.

### #136. Làm thế nào để tạo phụ thuộc giữa hai jobs trong GitHub Actions?
**Mức độ:** `Mid-level`

Khóa needs cho phép định nghĩa rằng một job phải đợi một hoặc nhiều jobs khác hoàn thành trước khi thực thi. Điều này tạo ra một chuỗi phụ thuộc và đảm bảo thứ tự thực thi. Nếu job được phụ thuộc bị lỗi, job phụ thuộc sẽ không thực thi trừ khi được cấu hình khác đi.

### #137. Làm thế nào để cache các phụ thuộc npm trong workflow GitHub Actions?
**Mức độ:** `Mid-level`

Action actions/cache cho phép cache các phụ thuộc để tăng tốc build. Đối với npm, bạn phải chỉ định đường dẫn cache npm và một key dựa trên hash của package-lock.json. Điều này tránh tải lại các phụ thuộc trong mỗi lần chạy nếu chúng không thay đổi.

### #138. Lợi ích của việc dùng OIDC thay vì token tĩnh trong GitHub Actions là gì?
**Mức độ:** `Mid-level`

OIDC cho phép xác thực không cần secrets bằng cách dùng token JWT có thời hạn ngắn được GitHub tự động tạo. Điều này loại bỏ nhu cầu lưu trữ credentials tĩnh và giảm rủi ro bảo mật từ secrets bị xâm phạm. OIDC đặc biệt được dùng để xác thực AWS qua IRSA hoặc Azure qua Managed Identity.

### #139. Làm thế nào để sử dụng một action từ marketplace GitHub trong một workflow?
**Mức độ:** `Mid-level`

Để sử dụng một action marketplace, hãy chỉ định uses theo sau là định danh của action ở định dạng owner/repo@version. Ví dụ, uses: actions/setup-node@v4 để cài đặt Node.js. Nên chỉ định một phiên bản hoặc tag chính xác để đảm bảo khả năng tái lập của build.

### #140. Làm thế nào để truyền biến môi trường vào một step trong GitHub Actions?
**Mức độ:** `Mid-level`

Biến môi trường có thể được định nghĩa ở cấp workflow, job hoặc step bằng khóa env. Các biến được định nghĩa ở cấp cao hơn được kế thừa bởi các cấp thấp hơn. Có thể tham chiếu secrets, outputs từ các jobs trước hoặc các ngữ cảnh GitHub trong các biến này.

### #141. Cú pháp nào cho phép chạy một workflow thủ công từ giao diện GitHub?
**Mức độ:** `Mid-level`

Sự kiện workflow_dispatch cho phép kích hoạt thủ công một workflow từ tab Actions của GitHub. Có thể định nghĩa inputs để cho phép người dùng chỉ định tham số trong quá trình kích hoạt thủ công. Sự kiện này rất hữu ích cho việc triển khai thủ công hoặc các tác vụ bảo trì.

### #142. Làm thế nào để thực thi một step có điều kiện trong GitHub Actions?
**Mức độ:** `Mid-level`

Khóa if cho phép định nghĩa một điều kiện cho việc thực thi step hoặc job. Các điều kiện sử dụng biểu thức GitHub Actions và có thể kiểm tra trạng thái của các jobs trước, nhánh hiện tại, biến môi trường hoặc các ngữ cảnh khác. Ví dụ, if: success() hoặc if: github.ref == 'refs/heads/main'.

### #143. Làm thế nào để chia sẻ dữ liệu giữa các jobs trong cùng một workflow?
**Mức độ:** `Mid-level`

Để chia sẻ dữ liệu giữa các jobs, hãy sử dụng job outputs kết hợp với khóa needs. Một job có thể định nghĩa các outputs mà các jobs phụ thuộc có thể truy cập qua needs.job_name.outputs.output_name. Một phương pháp khác là dùng artifacts để chia sẻ tệp giữa các jobs.

### #144. Phương pháp tốt nhất để quản lý quyền trong workflow GitHub Actions là gì?
**Mức độ:** `Mid-level`

Nguyên tắc đặc quyền tối thiểu khuyến nghị định nghĩa rõ ràng các quyền tối thiểu cần thiết bằng khóa permissions ở cấp workflow hoặc job. Theo mặc định, GITHUB_TOKEN có quyền rộng, nhưng an toàn hơn khi chỉ định chỉ contents: read, issues: write hoặc các quyền thực sự cần thiết.

### #145. Làm thế nào để tạo một workflow có thể tái sử dụng trong GitHub Actions?
**Mức độ:** `Mid-level`

Một workflow có thể tái sử dụng được định nghĩa bằng sự kiện workflow_call và có thể nhận inputs và secrets. Sau đó nó có thể được gọi từ các workflows khác bằng khóa uses ở cấp job. Điều này cho phép tập trung hóa logic chung và giảm trùng lặp mã giữa các workflows.

### #146. Làm thế nào để gỡ lỗi một workflow bị lỗi trong GitHub Actions?
**Mức độ:** `Mid-level`

Để gỡ lỗi một workflow, hãy kiểm tra logs chi tiết của từng step trong giao diện Actions của GitHub. Có thể bật debug logging bằng các secrets ACTIONS_STEP_DEBUG và ACTIONS_RUNNER_DEBUG. Sử dụng các steps với echo để hiển thị biến, hoặc tmate để truy cập SSH tương tác vào runner cũng là các kỹ thuật hữu ích.

### #147. Lợi ích của việc sử dụng concurrency groups trong GitHub Actions là gì?
**Mức độ:** `Mid-level`

Concurrency groups cho phép giới hạn số lần thực thi workflow đồng thời bằng cách tự động hủy các runs đang chạy khi một run mới bắt đầu trên cùng một nhóm. Điều này hữu ích để tránh xung đột trong quá trình triển khai hoặc tiết kiệm số phút Actions bằng cách hủy các builds lỗi thời.

### #148. Làm thế nào để tối ưu hóa thời gian thực thi của một workflow GitHub Actions?
**Mức độ:** `Mid-level`

Để tối ưu hóa một workflow, hãy dùng cache cho các phụ thuộc, chạy các jobs song song khi có thể, bỏ qua các bước không cần thiết bằng điều kiện, dùng matrix strategies để chạy song song các bài kiểm thử, và chọn runner phù hợp dựa trên tải. Giảm các builds không cần thiết bằng path filters cũng là một thực hành tốt.
