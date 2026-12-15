# 09. Jenkins

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#171** (`Mid-level`) — Jenkinsfile là gì?
- **#172** (`Mid-level`) — Sự khác biệt chính giữa pipeline declarative và scripted trong Jenkins là gì?
- **#173** (`Mid-level`) — Mục đích của directive agent trong Jenkinsfile declarative là gì?
- **#174** (`Mid-level`) — Vai trò của phần stages trong pipeline declarative là gì?
- **#175** (`Mid-level`) — Làm thế nào để quản lý credentials một cách an toàn trong Jenkinsfile?
- **#176** (`Mid-level`) — Agent label trong Jenkins là gì?
- **#177** (`Mid-level`) — Directive post cho phép làm gì trong một declarative pipeline?
- **#178** (`Mid-level`) — Làm thế nào để thực thi nhiều stage song song trong một declarative pipeline?
- **#179** (`Mid-level`) — Lợi ích chính của việc sử dụng plugin Jenkins là gì?
- **#180** (`Mid-level`) — Directive environment cho phép làm gì trong một Jenkinsfile?
- **#181** (`Mid-level`) — Phương pháp tốt nhất để định nghĩa một agent trong pipeline có nhiều stage với các nhu cầu khác nhau là gì?
- **#182** (`Mid-level`) — Làm thế nào để lưu trữ các artifact build trong một pipeline Jenkins?
- **#183** (`Mid-level`) — Chỉ thị nào cho phép định nghĩa các điều kiện để thực thi một stage trong pipeline declarative?
- **#184** (`Mid-level`) — Làm thế nào để tự động kích hoạt một pipeline Jenkins khi có push Git?
- **#185** (`Mid-level`) — Shared Library trong Jenkins là gì và ưu điểm chính của nó là gì?
- **#186** (`Mid-level`) — Làm thế nào để thực thi một pipeline Jenkins trong một container Docker?
- **#187** (`Mid-level`) — Sự khác biệt giữa agent và node trong Jenkins là gì?
- **#188** (`Mid-level`) — Blue Ocean trong Jenkins là gì?
- **#189** (`Mid-level`) — Làm thế nào để debug một pipeline Jenkins thất bại không liên tục?
- **#190** (`Mid-level`) — Phương pháp tốt nhất để quản lý timeout trong một pipeline Jenkins là gì?
- **#191** (`Mid-level`) — Làm thế nào để triển khai một hệ thống retry tự động cho các step có thể thất bại tạm thời?
- **#192** (`Mid-level`) — Sự khác biệt giữa phần options và parameters trong một pipeline declarative là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #171. Jenkinsfile là gì?
**Mức độ:** `Mid-level`

Jenkinsfile là một tệp văn bản chứa định nghĩa của một pipeline Jenkins, được lưu trong repository của dự án. Nó cho phép quản lý phiên bản cấu hình pipeline cùng với mã nguồn, giúp việc truy vết và cộng tác dễ dàng hơn. Sử dụng Jenkinsfile theo hướng tiếp cận Pipeline as Code là một best practice được Jenkins khuyến nghị.

### #172. Sự khác biệt chính giữa pipeline declarative và scripted trong Jenkins là gì?
**Mức độ:** `Mid-level`

Pipeline declarative sử dụng cú pháp có cấu trúc và được định nghĩa sẵn với các phần bắt buộc như agent và stages, mang lại cách tiếp cận đơn giản và dễ đọc hơn. Pipeline scripted sử dụng mã Groovy thuần, mang lại sự linh hoạt cao hơn nhưng đòi hỏi chuyên môn lập trình. Trong hầu hết các trường hợp, declarative được khuyến nghị vì sự đơn giản và dễ bảo trì.

### #173. Mục đích của directive agent trong Jenkinsfile declarative là gì?
**Mức độ:** `Mid-level`

Directive agent xác định pipeline sẽ chạy ở đâu và như thế nào. Nó có thể được định nghĩa toàn cục cho toàn bộ pipeline hoặc riêng theo từng stage. Các tùy chọn gồm any để chạy trên bất kỳ agent nào có sẵn, none để định nghĩa agent cụ thể theo từng stage, hoặc label để nhắm đến các agent có label cụ thể. Cấu hình agent đúng cách giúp tối ưu việc sử dụng tài nguyên và hiệu năng build.

### #174. Vai trò của phần stages trong pipeline declarative là gì?
**Mức độ:** `Mid-level`

Phần stages chứa một chuỗi các stage định nghĩa những giai đoạn khác nhau của pipeline. Mỗi stage đại diện cho một bước logic như Build, Test, Deploy và chứa các step để thực thi. Theo mặc định, các stage chạy tuần tự nhưng cũng có thể chạy song song. Cách tổ chức này giúp cấu trúc pipeline rõ ràng và dễ dàng trực quan hóa tiến trình build trên giao diện Jenkins.

### #175. Làm thế nào để quản lý credentials một cách an toàn trong Jenkinsfile?
**Mức độ:** `Mid-level`

Sử dụng directive credentials hoặc withCredentials để chèn an toàn các credentials được lưu trong Jenkins. Không bao giờ hardcode credentials dưới dạng văn bản thuần trong Jenkinsfile. Credentials được lưu trữ ở dạng mã hóa trong Jenkins và được hiển thị dưới dạng biến môi trường tạm thời trong quá trình thực thi. Sử dụng các loại phù hợp như usernamePassword, sshUserPrivateKey hoặc secretText tùy theo nhu cầu.

### #176. Agent label trong Jenkins là gì?
**Mức độ:** `Mid-level`

Label là một thẻ được gán cho các agent Jenkins để nhận diện và nhóm chúng theo năng lực hoặc môi trường. Sử dụng label cho phép nhắm đến các agent cụ thể để thực thi một số stage nhất định, chẳng hạn như linux cho các build Linux hoặc docker cho các agent đã cài Docker. Cách tiếp cận này giúp tối ưu hóa việc phân bổ tài nguyên và đảm bảo các job chạy trên các agent phù hợp với những công cụ cần thiết.

### #177. Directive post cho phép làm gì trong một declarative pipeline?
**Mức độ:** `Mid-level`

Directive post cho phép định nghĩa các hành động sẽ thực thi sau khi pipeline hoặc stage kết thúc, tùy theo kết quả. Các điều kiện bao gồm always để luôn thực thi, success để chỉ thực thi nếu build thành công, failure để chỉ thực thi khi thất bại, hoặc unstable cho các build không ổn định. Sử dụng post là điều thiết yếu cho việc thông báo, dọn dẹp tài nguyên hoặc triển khai có điều kiện.

### #178. Làm thế nào để thực thi nhiều stage song song trong một declarative pipeline?
**Mức độ:** `Mid-level`

Sử dụng directive parallel bên trong một stage để thực thi nhiều stage cùng lúc. Mỗi branch của khối parallel chạy độc lập trên các agent có thể khác nhau. Cách tiếp cận này giúp giảm đáng kể tổng thời gian thực thi pipeline bằng cách song song hóa các tác vụ độc lập như unit test, integration test và phân tích mã. Hãy cẩn thận quản lý tốt các tài nguyên dùng chung và phụ thuộc giữa các stage song song.

### #179. Lợi ích chính của việc sử dụng plugin Jenkins là gì?
**Mức độ:** `Mid-level`

Các plugin cho phép mở rộng các chức năng của Jenkins mà không cần sửa đổi core. Có hơn 1800 plugin bao gồm tích hợp với các công cụ bên thứ ba như Docker, Kubernetes, GitHub, Slack, hoặc bổ sung các tính năng như Blue Ocean, pipeline libraries hoặc security scanning. Kiến trúc mô-đun này cho phép tùy chỉnh Jenkins theo nhu cầu cụ thể của nhóm trong khi vẫn duy trì một nền tảng ổn định. Tuy nhiên, hãy cẩn thận không làm Jenkins quá tải với quá nhiều plugin để tránh các vấn đề về hiệu năng và bảo trì.

### #180. Directive environment cho phép làm gì trong một Jenkinsfile?
**Mức độ:** `Mid-level`

Directive environment cho phép định nghĩa các biến môi trường có thể truy cập trong pipeline. Nó có thể được dùng toàn cục cho toàn bộ pipeline hoặc cục bộ trong một stage cụ thể. Các biến này có thể chứa các cấu hình như URL, phiên bản, đường dẫn hoặc build flag. Sử dụng environment cải thiện khả năng tái sử dụng và bảo trì mã bằng cách tập trung hóa các giá trị có thể cấu hình và tránh trùng lặp.

### #181. Phương pháp tốt nhất để định nghĩa một agent trong pipeline có nhiều stage với các nhu cầu khác nhau là gì?
**Mức độ:** `Mid-level`

Sử dụng agent none ở cấp độ toàn cục và định nghĩa các agent cụ thể trong mỗi stage theo nhu cầu của chúng. Điều này cho phép tối ưu hóa việc sử dụng tài nguyên bằng cách gán agent phù hợp cho từng tác vụ. Ví dụ, một stage build có thể sử dụng agent có Docker, trong khi một stage test có thể cần agent có Kubernetes. Cách tiếp cận này tránh chiếm dụng tài nguyên không cần thiết và cải thiện hiệu suất tổng thể của pipeline.

### #182. Làm thế nào để lưu trữ các artifact build trong một pipeline Jenkins?
**Mức độ:** `Mid-level`

Sử dụng step archiveArtifacts với một mẫu file để lưu trữ, như archiveArtifacts artifacts để lưu các file JAR, WAR hoặc ZIP được tạo trong quá trình build. Các artifact đã lưu trữ được Jenkins lưu giữ và có thể truy cập từ giao diện web để tải xuống hoặc triển khai sau này. Phương pháp này rất cần thiết để theo dõi các build và cho phép rollback nhanh chóng. Kết hợp với fingerprinting cho phép theo dõi việc sử dụng artifact giữa các job khác nhau.

### #183. Chỉ thị nào cho phép định nghĩa các điều kiện để thực thi một stage trong pipeline declarative?
**Mức độ:** `Mid-level`

Chỉ thị when cho phép định nghĩa các điều kiện để thực thi một stage một cách có điều kiện. Các điều kiện bao gồm branch để nhắm đến một branch Git cụ thể, environment để kiểm tra một biến môi trường, hoặc expression để đánh giá một biểu thức Groovy. Sử dụng when cho phép tối ưu hóa pipeline bằng cách tránh thực thi các stage không cần thiết, ví dụ chỉ triển khai từ branch main hoặc chỉ chạy kiểm thử hiệu năng cho pull request.

### #184. Làm thế nào để tự động kích hoạt một pipeline Jenkins khi có push Git?
**Mức độ:** `Mid-level`

Sử dụng chỉ thị triggers với pollSCM để định kỳ kiểm tra các thay đổi, hoặc cấu hình một webhook GitHub hay GitLab để thông báo cho Jenkins ngay lập tức khi có push. Webhook là phương pháp được khuyến nghị vì nó tránh việc polling không cần thiết và giảm độ trễ giữa push và việc kích hoạt build. Cấu hình webhook yêu cầu phải đưa Jenkins ra công khai hoặc dùng một proxy như ngrok trong quá trình phát triển. Chỉ thị triggers cũng có thể dùng cron cho các kích hoạt theo lịch.

### #185. Shared Library trong Jenkins là gì và ưu điểm chính của nó là gì?
**Mức độ:** `Mid-level`

Shared Library là một repository Git chứa mã Groovy có thể tái sử dụng được chia sẻ giữa nhiều pipeline Jenkins. Nó cho phép tập trung hóa logic chung như các hàm triển khai, thông báo hoặc xác thực, từ đó tránh trùng lặp mã. Shared Library cải thiện khả năng bảo trì và tính nhất quán của pipeline bằng cách cho phép quản lý phiên bản và kiểm thử mã dùng chung một cách độc lập. Chúng đặc biệt hữu ích trong các tổ chức có nhiều pipeline tương tự nhau.

### #186. Làm thế nào để thực thi một pipeline Jenkins trong một container Docker?
**Mức độ:** `Mid-level`

Sử dụng directive agent với tùy chọn docker để chỉ định một image Docker dùng để thực thi pipeline hoặc một stage. Jenkins sẽ tự động tạo một container tạm thời, thực thi các steps bên trong, sau đó hủy container. Cách tiếp cận này đảm bảo một môi trường build có thể tái tạo và được cô lập, tránh xung đột phụ thuộc. Việc sử dụng image Docker cũng cho phép dễ dàng kiểm thử với các phiên bản ngôn ngữ hoặc công cụ khác nhau mà không cần cấu hình thủ công các agent.

### #187. Sự khác biệt giữa agent và node trong Jenkins là gì?
**Mức độ:** `Mid-level`

Trong pipeline declarative, agent là directive được dùng để chỉ định nơi và cách thực thi pipeline. Trong pipeline scripted, node là khối được dùng để cấp phát một executor trên một agent. Về mặt kỹ thuật, node là một máy vật lý hoặc ảo được cấu hình để thực thi các build Jenkins, trong khi agent đề cập đến cấu hình của việc cấp phát này trong Jenkinsfile. Thuật ngữ agent hiện đại hơn và được ưa chuộng trong pipeline declarative, trong khi node được kế thừa từ pipeline scripted.

### #188. Blue Ocean trong Jenkins là gì?
**Mức độ:** `Mid-level`

Blue Ocean là một giao diện người dùng hiện đại cho Jenkins, mang lại trải nghiệm trực quan được cải thiện để tạo, hiển thị và chẩn đoán các pipeline. Nó cung cấp một trình chỉnh sửa pipeline trực quan, một chế độ xem log được cải thiện với khả năng lọc theo stage, và tích hợp tốt hơn với GitHub và Bitbucket. Blue Ocean đặc biệt hữu ích cho các nhóm thấy giao diện cổ điển của Jenkins quá phức tạp hoặc khó điều hướng. Tuy nhiên, hiện nó đang ở chế độ bảo trì và Jenkins khuyến nghị các giải pháp khác cho các dự án mới.

### #189. Làm thế nào để debug một pipeline Jenkins thất bại không liên tục?
**Mức độ:** `Mid-level`

Kiểm tra log chi tiết của từng step, phân tích các biến môi trường bằng printenv, và sử dụng directive retry để xác định các vấn đề về thời điểm hoặc tài nguyên. Các lỗi không liên tục thường do race condition, timeout mạng, hoặc tranh chấp tài nguyên trên các agent. Thêm dấu thời gian vào log và tăng mức độ chi tiết của plugin có thể hữu ích. Cân nhắc sử dụng retry kèm backoff cho các thao tác mạng, và cô lập các test flaky vào các stage riêng để xác định nguyên nhân.

### #190. Phương pháp tốt nhất để quản lý timeout trong một pipeline Jenkins là gì?
**Mức độ:** `Mid-level`

Sử dụng directive timeout ở cấp độ pipeline toàn cục và trong từng stage riêng lẻ để ngăn các build bị chặn vô thời hạn. Xác định timeout phù hợp tùy theo bản chất của tác vụ, ví dụ 5 phút cho unit test, 30 phút cho build hoàn chỉnh và 1 giờ cho deployment. Timeout bảo vệ chống lại các agent ngừng phản hồi, các tiến trình zombie hoặc các thao tác mạng bị treo. Kết hợp với failFast trong các stage song song cho phép dừng nhanh toàn bộ build nếu một stage thất bại.

### #191. Làm thế nào để triển khai một hệ thống retry tự động cho các step có thể thất bại tạm thời?
**Mức độ:** `Mid-level`

Sử dụng directive retry bao quanh các step có khả năng thất bại tạm thời như các cuộc gọi mạng hoặc tải xuống. Chỉ định số lần thử và kết hợp với sleep để thêm độ trễ giữa các lần thử. Ví dụ, retry 3 để thử lại ba lần trước khi thất bại dứt khoát. Cách tiếp cận này cải thiện độ bền của pipeline trước các vấn đề mạng tạm thời, rate limit của API hoặc timeout không thường xuyên. Hãy cẩn thận để không che giấu các vấn đề thực sự bằng quá nhiều retry.

### #192. Sự khác biệt giữa phần options và parameters trong một pipeline declarative là gì?
**Mức độ:** `Mid-level`

Phần options cấu hình hành vi toàn cục của pipeline như timeout, retry, số lượng build cần giữ lại hoặc timestamp trong log. Phần parameters định nghĩa các tham số đầu vào mà người dùng có thể cung cấp khi kích hoạt build, như lựa chọn branch, cờ boolean hoặc giá trị văn bản. Options là tĩnh và được định nghĩa trong Jenkinsfile, trong khi parameters cho phép tương tác động với người dùng để tùy chỉnh hành vi của build mà không cần sửa đổi mã.
