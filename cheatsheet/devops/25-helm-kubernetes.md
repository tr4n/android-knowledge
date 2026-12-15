# 25. Helm & Kubernetes

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#525** (`Mid-level`) — Helm chart là gì?
- **#526** (`Mid-level`) — Lệnh nào để cài đặt một Helm chart?
- **#527** (`Mid-level`) — File nào chứa các giá trị cấu hình mặc định của một Helm chart?
- **#528** (`Mid-level`) — Helm release là gì?
- **#529** (`Mid-level`) — Lệnh nào liệt kê tất cả các Helm release đã cài đặt?
- **#530** (`Mid-level`) — Làm thế nào để thêm một repository Helm từ xa?
- **#531** (`Mid-level`) — Tại sao nên sử dụng Helm thay vì kubectl apply để deploy các ứng dụng phức tạp?
- **#532** (`Mid-level`) — Làm thế nào để ghi đè các giá trị mặc định khi cài đặt một chart?
- **#533** (`Mid-level`) — Sự khác biệt giữa helm install và helm upgrade là gì?
- **#534** (`Mid-level`) — Làm thế nào để rollback về phiên bản trước của một release?
- **#535** (`Mid-level`) — Vai trò của file Chart.yaml trong một Helm chart là gì?
- **#536** (`Mid-level`) — Thực hành tốt nhất để quản lý secrets trong một Helm chart là gì?
- **#537** (`Mid-level`) — Làm thế nào để kiểm tra một Helm chart trước khi cài đặt nó trên cluster?
- **#538** (`Mid-level`) — Thư mục nào chứa các template Kubernetes trong một Helm chart?
- **#539** (`Mid-level`) — Làm thế nào để cập nhật danh sách các chart có sẵn từ các repository đã cấu hình?
- **#540** (`Mid-level`) — Lệnh nào hiển thị lịch sử revision của một release?
- **#541** (`Mid-level`) — Làm thế nào để quản lý các dependency giữa các Helm chart?
- **#542** (`Mid-level`) — Tại sao một Helm release có thể thất bại trong quá trình upgrade?
- **#543** (`Mid-level`) — Làm thế nào để debug một Helm chart không deploy đúng cách?
- **#544** (`Mid-level`) — Chiến lược nào nên áp dụng để phiên bản hóa các Helm chart trong pipeline CI/CD?

---

## Câu hỏi & Câu trả lời nhanh

### #525. Helm chart là gì?
**Mức độ:** `Mid-level`

Helm chart là một package có thể tái sử dụng chứa tất cả các file cần thiết để deploy một ứng dụng trên Kubernetes. Nó nhóm các manifest YAML, template có thể tham số hóa và các giá trị cấu hình trong một cấu trúc chuẩn hóa. Chart cho phép chia sẻ và phiên bản hóa các ứng dụng phức tạp một cách nhất quán và có thể tái tạo.

### #526. Lệnh nào để cài đặt một Helm chart?
**Mức độ:** `Mid-level`

Lệnh helm install deploy một chart trên cluster Kubernetes bằng cách tạo một release mới. Nó chấp nhận một tên release và đường dẫn hoặc tham chiếu của chart cần cài đặt. Lệnh này khởi tạo các tài nguyên được định nghĩa trong chart và deploy chúng theo các giá trị được cấu hình, đồng thời duy trì lịch sử cho các rollback trong tương lai.

### #527. File nào chứa các giá trị cấu hình mặc định của một Helm chart?
**Mức độ:** `Mid-level`

File values.yaml chứa tất cả các giá trị cấu hình mặc định được sử dụng bởi các template của chart. File này tập trung các tham số có thể cấu hình như tên image, replica, tài nguyên hoặc port. Người dùng có thể ghi đè các giá trị này trong quá trình cài đặt với tùy chọn --values hoặc --set để điều chỉnh deployment cho phù hợp với môi trường của họ.

### #528. Helm release là gì?
**Mức độ:** `Mid-level`

Helm release là một instance được deploy của một chart trên cluster Kubernetes, được xác định bằng một tên duy nhất. Mỗi lần cài đặt tạo ra một release mới với lịch sử phiên bản và cấu hình riêng. Helm duy trì trạng thái của mỗi release để cho phép cập nhật tăng dần, rollback và quản lý vòng đời của các ứng dụng đã deploy.

### #529. Lệnh nào liệt kê tất cả các Helm release đã cài đặt?
**Mức độ:** `Mid-level`

Lệnh helm list hiển thị tất cả các release được deploy trong namespace hiện tại với các thông tin chính như tên, namespace, revision, trạng thái và chart được sử dụng. Tùy chọn --all-namespaces liệt kê các release từ tất cả các namespace. Lệnh này rất cần thiết để kiểm tra và giám sát các ứng dụng được deploy qua Helm trên cluster.

### #530. Làm thế nào để thêm một repository Helm từ xa?
**Mức độ:** `Mid-level`

Lệnh helm repo add đăng ký một repository từ xa trong cấu hình Helm cục bộ bằng cách cung cấp cho nó một alias và URL. Sau khi thêm, helm repo update phải được thực thi để tải xuống chỉ mục của các chart có sẵn. Repository cho phép tập trung hóa và chia sẻ các chart công khai hoặc riêng tư, tạo điều kiện khám phá và cài đặt chúng.

### #531. Tại sao nên sử dụng Helm thay vì kubectl apply để deploy các ứng dụng phức tạp?
**Mức độ:** `Mid-level`

Helm cung cấp quản lý phiên bản, template hóa có thể tham số hóa và đóng gói tái sử dụng, không giống như kubectl apply chỉ áp dụng các manifest tĩnh. Với Helm, có thể duy trì lịch sử deployment, thực hiện rollback dễ dàng và chia sẻ cấu hình qua repository. Đối với các ứng dụng có nhiều môi trường hoặc instance, Helm giảm đáng kể sự trùng lặp và lỗi cấu hình.

### #532. Làm thế nào để ghi đè các giá trị mặc định khi cài đặt một chart?
**Mức độ:** `Mid-level`

Có hai phương pháp chính để ghi đè giá trị: sử dụng --values với một file YAML tùy chỉnh, hoặc --set để định nghĩa các giá trị riêng lẻ trên dòng lệnh. Tùy chọn --values được ưu tiên cho các cấu hình phức tạp hoặc được chia sẻ giữa các nhóm, trong khi --set phù hợp cho các sửa đổi một lần. Các giá trị được ghi đè sẽ hợp nhất với values.yaml mặc định của chart.

### #533. Sự khác biệt giữa helm install và helm upgrade là gì?
**Mức độ:** `Mid-level`

Lệnh helm install tạo một release mới từ đầu và thất bại nếu một release có cùng tên đã tồn tại. Ngược lại, helm upgrade sửa đổi một release hiện có bằng cách áp dụng các thay đổi cấu hình hoặc phiên bản chart, đồng thời bảo toàn lịch sử. Tùy chọn --install kết hợp với upgrade cho phép tạo release nếu nó không tồn tại hoặc cập nhật nó nếu ngược lại.

### #534. Làm thế nào để rollback về phiên bản trước của một release?
**Mức độ:** `Mid-level`

Lệnh helm rollback cho phép quay lại một revision trước bằng cách chỉ định tên release và số revision mong muốn. Helm tự động duy trì lịch sử deployment, làm cho việc rollback nhanh chóng và an toàn. Bạn có thể tham khảo lịch sử bằng helm history để xác định revision cần khôi phục, hoặc sử dụng helm rollback không có số để quay lại phiên bản ngay trước đó.

### #535. Vai trò của file Chart.yaml trong một Helm chart là gì?
**Mức độ:** `Mid-level`

File Chart.yaml chứa metadata thiết yếu của chart như tên, phiên bản, mô tả, người duy trì và các dependency đến các chart khác. File này xác định danh tính của chart và là bắt buộc để chart hợp lệ. Phiên bản chart tuân theo semantic versioning và cho phép quản lý release nhất quán trong quá trình cập nhật hoặc chia sẻ qua repository.

### #536. Thực hành tốt nhất để quản lý secrets trong một Helm chart là gì?
**Mức độ:** `Mid-level`

Không bao giờ lưu trữ secrets ở dạng văn bản thuần trong values.yaml hoặc templates. Các thực hành tốt nhất bao gồm sử dụng các giải pháp bên ngoài như Sealed Secrets, Vault hoặc SOPS để mã hóa secrets, hoặc tham chiếu các Kubernetes Secrets hiện có được tạo độc lập. Các giá trị nhạy cảm cũng có thể được tiêm vào qua các công cụ CI/CD trong quá trình deployment với --set-string hoặc các file values được mã hóa.

### #537. Làm thế nào để kiểm tra một Helm chart trước khi cài đặt nó trên cluster?
**Mức độ:** `Mid-level`

Lệnh helm template tạo ra các manifest YAML cuối cùng mà không áp dụng chúng, cho phép xác minh việc render template với các giá trị được cung cấp. Tùy chọn --dry-run với helm install mô phỏng việc cài đặt và xác thực các tài nguyên với API Kubernetes mà không thực sự tạo ra chúng. Kết hợp hai cách tiếp cận này với helm lint để xác thực cú pháp chart đảm bảo deployment không có lỗi.

### #538. Thư mục nào chứa các template Kubernetes trong một Helm chart?
**Mức độ:** `Mid-level`

Thư mục templates chứa tất cả các file template Kubernetes ở định dạng Go template sẽ được render với các giá trị cấu hình. Các file này sử dụng cú pháp templating để chèn động các giá trị từ values.yaml hoặc các nguồn khác. Helpers và các hàm có thể tái sử dụng được định nghĩa trong templates/_helpers.tpl để phân tách logic chung giữa các template.

### #539. Làm thế nào để cập nhật danh sách các chart có sẵn từ các repository đã cấu hình?
**Mức độ:** `Mid-level`

Lệnh helm repo update tải xuống các chỉ mục mới nhất từ tất cả các repository được cấu hình cục bộ để đồng bộ hóa danh sách các chart có sẵn. Lệnh này nên được thực thi thường xuyên, đặc biệt là trước khi tìm kiếm hoặc cài đặt một chart, để đảm bảo truy cập các phiên bản mới nhất. Không có bản cập nhật này, Helm sẽ sử dụng cache cục bộ có khả năng đã lỗi thời.

### #540. Lệnh nào hiển thị lịch sử revision của một release?
**Mức độ:** `Mid-level`

Lệnh helm history hiển thị tất cả các revision của một release với số của chúng, ngày deployment, trạng thái và mô tả thay đổi. Lịch sử này rất quan trọng để chẩn đoán vấn đề, xác định phiên bản ổn định cuối cùng và thực hiện rollback chính xác. Mỗi hoạt động upgrade hoặc rollback tạo ra một revision mới trong lịch sử này.

### #541. Làm thế nào để quản lý các dependency giữa các Helm chart?
**Mức độ:** `Mid-level`

Các dependency được khai báo trong Chart.yaml dưới phần dependencies với tên, phiên bản và repository của mỗi chart cần thiết. Lệnh helm dependency update tải xuống các chart phụ thuộc này vào thư mục charts/ của chart cha. Cách tiếp cận này cho phép soạn các ứng dụng phức tạp bằng cách tái sử dụng các chart hiện có như cơ sở dữ liệu hoặc các thành phần hạ tầng.

### #542. Tại sao một Helm release có thể thất bại trong quá trình upgrade?
**Mức độ:** `Mid-level`

Lỗi upgrade thường xuất phát từ các tài nguyên Kubernetes không hợp lệ được tạo bởi template, xung đột với các tài nguyên hiện có không được quản lý bởi Helm, vượt quá quota hoặc hook thất bại. Sự không tương thích phiên bản chart, các giá trị cấu hình sai hoặc các ràng buộc của API Kubernetes cũng có thể gây ra việc từ chối. Sử dụng --dry-run và helm template trước khi upgrade giúp xác định những vấn đề này trước.

### #543. Làm thế nào để debug một Helm chart không deploy đúng cách?
**Mức độ:** `Mid-level`

Bắt đầu với helm template để xác minh việc render manifest YAML và xác định các lỗi templating. Sử dụng --debug với helm install hoặc upgrade để có log chi tiết của quá trình. Kiểm tra kubectl describe và kubectl logs trên các tài nguyên đã tạo để chẩn đoán các vấn đề Kubernetes. Lệnh helm get manifest cho phép kiểm tra những gì thực sự đã được deploy để so sánh với mong đợi.

### #544. Chiến lược nào nên áp dụng để phiên bản hóa các Helm chart trong pipeline CI/CD?
**Mức độ:** `Mid-level`

Áp dụng semantic versioning trong Chart.yaml bằng cách đồng bộ hóa phiên bản chart với phiên bản ứng dụng hoặc quản lý nó độc lập dựa trên các thay đổi cấu hình. Tự động hóa việc tăng phiên bản qua pipeline và đóng gói chart với helm package trước khi xuất bản nó lên repository Helm. Gắn thẻ các commit Git tương ứng và duy trì changelog tạo điều kiện theo dõi các thay đổi và rollback.
