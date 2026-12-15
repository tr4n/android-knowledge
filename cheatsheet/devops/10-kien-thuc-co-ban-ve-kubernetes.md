# 10. Kiến thức cơ bản về Kubernetes

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 0 | Mid-level: 26 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#193** (`Mid-level`) — Pod trong Kubernetes là gì?
- **#194** (`Mid-level`) — Hai thành phần chính của control plane Kubernetes là gì?
- **#195** (`Mid-level`) — Vai trò của kubelet trong một node Kubernetes là gì?
- **#196** (`Mid-level`) — Sự khác biệt giữa liveness probe và readiness probe là gì?
- **#197** (`Mid-level`) — Label được sử dụng để làm gì trong Kubernetes?
- **#198** (`Mid-level`) — Lệnh kubectl nào hiển thị các sự kiện cho một Pod cụ thể?
- **#199** (`Mid-level`) — Namespace trong Kubernetes là gì?
- **#200** (`Mid-level`) — Kubernetes đảm bảo tính khả dụng cao của ứng dụng như thế nào?
- **#201** (`Mid-level`) — Deployment trong Kubernetes là gì?
- **#202** (`Mid-level`) — Sự khác biệt giữa ReplicaSet và Deployment là gì?
- **#203** (`Mid-level`) — Service trong Kubernetes là gì và tại sao nó cần thiết?
- **#204** (`Mid-level`) — Sự khác biệt giữa ClusterIP, NodePort và LoadBalancer là gì?
- **#205** (`Mid-level`) — Service chọn các Pod để định tuyến lưu lượng đến chúng như thế nào?
- **#206** (`Mid-level`) — Chiến lược triển khai nào cho phép cập nhật ứng dụng không downtime?
- **#207** (`Mid-level`) — Làm thế nào để rollback một Deployment về phiên bản trước?
- **#208** (`Mid-level`) — ConfigMap được dùng để làm gì trong Kubernetes?
- **#209** (`Mid-level`) — Sự khác biệt giữa ConfigMap và Secret là gì?
- **#210** (`Mid-level`) — Làm thế nào để inject ConfigMap vào Pod như một biến môi trường?
- **#211** (`Mid-level`) — Làm thế nào để mount Secret như một volume trong Pod?
- **#212** (`Mid-level`) — Điều gì xảy ra nếu Pod tham chiếu đến một ConfigMap chưa tồn tại?
- **#213** (`Mid-level`) — Lệnh kubectl nào lấy log từ một Pod có nhiều container?
- **#214** (`Mid-level`) — Trạng thái CrashLoopBackOff của một Pod có nghĩa là gì?
- **#215** (`Mid-level`) — Làm thế nào để debug một Pod vẫn ở trạng thái Pending?
- **#216** (`Mid-level`) — Lệnh nào cho phép thực thi một lệnh tương tác trong một container đang chạy?
- **#217** (`Mid-level`) — Làm thế nào để xác định giới hạn tài nguyên (CPU và bộ nhớ) cho một container?
- **#218** (`Mid-level`) — Phương pháp tốt nhất để quản lý secrets nhạy cảm trong Kubernetes là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #193. Pod trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Pod là đơn vị triển khai nhỏ nhất trong Kubernetes. Nó đóng gói một hoặc nhiều container chia sẻ cùng namespace mạng, không gian lưu trữ và địa chỉ IP. Các container trong cùng một Pod có thể giao tiếp qua localhost và chia sẻ cùng vòng đời. Trong hầu hết các trường hợp, một Pod chứa một container chính duy nhất, nhưng các container sidecar có thể được thêm vào để cung cấp các tính năng như logging hoặc monitoring.

### #194. Hai thành phần chính của control plane Kubernetes là gì?
**Mức độ:** `Mid-level`

Control plane Kubernetes chủ yếu bao gồm API Server (kube-apiserver) - thành phần hiển thị API Kubernetes và đóng vai trò là điểm vào cho tất cả các thao tác, và etcd - cơ sở dữ liệu khóa-giá trị phân tán lưu trữ trạng thái cluster. Các thành phần khác bao gồm scheduler (kube-scheduler) gán Pods cho các node, và controller manager (kube-controller-manager) chạy các vòng lặp điều khiển. API Server là thành phần trung tâm mà tất cả các thành phần khác giao tiếp với nó.

### #195. Vai trò của kubelet trong một node Kubernetes là gì?
**Mức độ:** `Mid-level`

Kubelet là một agent chạy trên mỗi worker node của cluster. Nó chịu trách nhiệm quản lý Pods trên node của mình: theo dõi các thông số kỹ thuật Pod được API Server gán, khởi động và dừng container thông qua container runtime, theo dõi tình trạng của chúng thông qua các probe (liveness, readiness) và báo cáo trạng thái cho control plane. Kubelet đảm bảo các container được định nghĩa trong PodSpecs đang chạy và khỏe mạnh.

### #196. Sự khác biệt giữa liveness probe và readiness probe là gì?
**Mức độ:** `Mid-level`

Liveness probe kiểm tra xem container có còn sống và hoạt động đúng không. Nếu thất bại, Kubernetes sẽ khởi động lại container. Nó phát hiện các deadlock hoặc tắc nghẽn không thể khôi phục. Readiness probe kiểm tra xem container đã sẵn sàng nhận lưu lượng truy cập chưa. Nếu thất bại, Pod tạm thời bị loại khỏi Service mà không được khởi động lại. Sử dụng readiness cho các phụ thuộc bên ngoài (cơ sở dữ liệu không khả dụng) và liveness cho các tắc nghẽn nội bộ.

### #197. Label được sử dụng để làm gì trong Kubernetes?
**Mức độ:** `Mid-level`

Label là các cặp key-value gắn liền với các đối tượng Kubernetes (Pods, Services, Deployments) để tổ chức và xác định chúng. Chúng cho phép chọn nhóm đối tượng thông qua selector, đặc biệt để kết nối Service với Pods, nhắm vào Pods trong một Deployment, hoặc lọc tài nguyên với kubectl. Label linh hoạt và có thể đại diện cho môi trường (prod, staging), phiên bản ứng dụng, hoặc nhóm sở hữu. Chúng rất quan trọng đối với hoạt động nội bộ của Kubernetes.

### #198. Lệnh kubectl nào hiển thị các sự kiện cho một Pod cụ thể?
**Mức độ:** `Mid-level`

Lệnh kubectl describe pod hiển thị thông tin chi tiết về một Pod, bao gồm các sự kiện gần đây. Các sự kiện này cho thấy hành động từ scheduler, kubelet và controller manager: gán Pod, pulling image, khởi động container, các lỗi probe, v.v. Các sự kiện rất cần thiết cho việc khắc phục sự cố vì chúng tiết lộ các vấn đề scheduling, image pull, hoặc các vấn đề về sức khỏe container. Ngoài ra, kubectl get events --field-selector involvedObject.name=podname lọc các sự kiện toàn cục.

### #199. Namespace trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Namespace là cơ chế phân vùng logic của cluster Kubernetes cho phép cô lập các nhóm tài nguyên. Nó tạo điều kiện thuận lợi cho việc tổ chức đa nhóm, đa môi trường (dev, staging, prod) hoặc đa dự án trong cùng một cluster. Namespace cho phép áp dụng hạn ngạch tài nguyên, các chính sách RBAC cụ thể và tránh xung đột tên. Theo mặc định, Kubernetes tạo các namespace default, kube-system (thành phần hệ thống) và kube-public. Các tài nguyên như Pods, Services và Deployments được phân chia theo namespace.

### #200. Kubernetes đảm bảo tính khả dụng cao của ứng dụng như thế nào?
**Mức độ:** `Mid-level`

Kubernetes đảm bảo tính khả dụng cao thông qua nhiều cơ chế. Deployments duy trì số lượng bản sao mong muốn bằng cách tự động tạo Pod mới nếu một số Pod bị lỗi. Scheduler phân phối Pod trên các node khác nhau để tránh điểm lỗi đơn lẻ. Health probe (liveness/readiness) phát hiện và khởi động lại các container bị lỗi. Service với load balancing phân phối lưu lượng giữa các Pod có sẵn. Các chiến lược rolling update cho phép triển khai không downtime. Cùng nhau, các cơ chế này đảm bảo khả năng phục hồi và tính liên tục của dịch vụ.

### #201. Deployment trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Deployment là một đối tượng Kubernetes quản lý việc triển khai và cập nhật khai báo của Pods thông qua ReplicaSets. Nó tự động duy trì số lượng bản sao đang chạy mong muốn và tạo điều kiện thuận lợi cho rolling update không downtime. Deployment tạo và giám sát một ReplicaSet quản lý các Pod. Nó cho phép xác định chiến lược triển khai (RollingUpdate, Recreate), số lượng bản sao và image container. Trong quá trình cập nhật, nó tạo dần các Pod mới đồng thời loại bỏ các Pod cũ, cho phép rollback dễ dàng.

### #202. Sự khác biệt giữa ReplicaSet và Deployment là gì?
**Mức độ:** `Mid-level`

ReplicaSet đảm bảo một số lượng cụ thể các bản sao Pod đang chạy mọi lúc, tạo hoặc xóa Pod khi cần. Deployment là mức trừu tượng cao hơn quản lý ReplicaSets và thêm các tính năng cập nhật khai báo, rolling update, rollback và lịch sử phiên bản. Trong thực tế, khuyến nghị sử dụng Deployments thay vì ReplicaSets trực tiếp, vì Deployment cung cấp nhiều quyền kiểm soát hơn đối với vòng đời ứng dụng.

### #203. Service trong Kubernetes là gì và tại sao nó cần thiết?
**Mức độ:** `Mid-level`

Service là một trừu tượng xác định một tập hợp logic của các Pod và một chính sách truy cập. Nó cần thiết vì các Pod là tạm thời với các địa chỉ IP thay đổi. Service cung cấp một địa chỉ IP ổn định và tên DNS để truy cập Pods thông qua label selector. Nó phân phối lưu lượng giữa các Pod có sẵn (load balancing nội bộ). Các loại bao gồm ClusterIP (chỉ nội bộ), NodePort (được hiển thị trên cổng node) và LoadBalancer (load balancer cloud bên ngoài). Service tách rời người dùng khỏi các Pod cơ bản.

### #204. Sự khác biệt giữa ClusterIP, NodePort và LoadBalancer là gì?
**Mức độ:** `Mid-level`

ClusterIP (mặc định) chỉ hiển thị Service nội bộ trên một IP ảo của cluster, chỉ có thể truy cập từ các Pod. NodePort hiển thị Service trên một cổng tĩnh của mỗi node (30000-32767), có thể truy cập từ bên ngoài qua NodeIP:NodePort. LoadBalancer (chỉ cloud) cung cấp một load balancer bên ngoài của nhà cung cấp cloud định tuyến lưu lượng đến các NodePort. ClusterIP cho giao tiếp nội bộ, NodePort cho kiểm thử hoặc phơi bày nhỏ, LoadBalancer cho production với nhà cung cấp cloud được hỗ trợ.

### #205. Service chọn các Pod để định tuyến lưu lượng đến chúng như thế nào?
**Mức độ:** `Mid-level`

Service sử dụng selector dựa trên label để xác định các Pod mục tiêu. Service xác định một tập hợp các cặp key-value trong trường selector của nó, và tất cả các Pod có label khớp sẽ tự động trở thành endpoint của Service. Ví dụ, selector app: backend sẽ chọn tất cả các Pod có label app=backend. Kubernetes liên tục giám sát các Pod và tự động cập nhật danh sách endpoint khi các Pod được tạo hoặc xóa, đảm bảo định tuyến động mà không cần cấu hình lại thủ công.

### #206. Chiến lược triển khai nào cho phép cập nhật ứng dụng không downtime?
**Mức độ:** `Mid-level`

Chiến lược RollingUpdate cho phép cập nhật ứng dụng dần dần mà không downtime. Nó dần dần thay thế các Pod cũ bằng Pod mới, đảm bảo một số lượng Pod tối thiểu vẫn có sẵn trong quá trình cập nhật. Các tham số maxUnavailable (số Pod tối đa không khả dụng) và maxSurge (số Pod tối đa bổ sung được tạo tạm thời) kiểm soát tốc độ và độ an toàn của rolling update. Service tiếp tục định tuyến lưu lượng đến các Pod có sẵn trong suốt thời gian cập nhật.

### #207. Làm thế nào để rollback một Deployment về phiên bản trước?
**Mức độ:** `Mid-level`

Lệnh kubectl rollout undo deployment tên-deployment quay lại phiên bản trước. Kubernetes duy trì lịch sử ReplicaSets của các deployment trước. Để xem lịch sử, sử dụng kubectl rollout history deployment tên-deployment. Để quay lại phiên bản cụ thể, thêm --to-revision=N. Rollback nhanh chóng vì ReplicaSets cũ được giữ lại với cấu hình đầy đủ. Số phiên bản được giữ được kiểm soát bởi revisionHistoryLimit (mặc định là 10). Rollback theo cùng chiến lược RollingUpdate để tránh downtime.

### #208. ConfigMap được dùng để làm gì trong Kubernetes?
**Mức độ:** `Mid-level`

ConfigMap lưu trữ dữ liệu cấu hình không bí mật dưới dạng cặp key-value. Nó cho phép tách rời cấu hình khỏi mã ứng dụng, tạo điều kiện thay đổi mà không cần rebuild image. Pod có thể sử dụng ConfigMap thông qua biến môi trường, đối số lệnh hoặc các tệp được mount như volume. ConfigMap lý tưởng cho các tệp cấu hình, tham số ứng dụng hoặc script. Lưu ý rằng dữ liệu không được mã hóa, vì vậy đối với thông tin nhạy cảm như mật khẩu hoặc token, hãy sử dụng Secrets thay thế.

### #209. Sự khác biệt giữa ConfigMap và Secret là gì?
**Mức độ:** `Mid-level`

ConfigMap lưu trữ dữ liệu cấu hình không nhạy cảm ở dạng văn bản thuần túy, trong khi Secret lưu trữ dữ liệu nhạy cảm (mật khẩu, token, khóa SSH) được mã hóa base64. Secret được hưởng các biện pháp bảo mật bổ sung: mã hóa khi nghỉ trong etcd (tùy chọn nhưng được khuyến nghị), truyền an toàn đến Pod và hạn chế truy cập RBAC nghiêm ngặt hơn. Secret không được hiển thị trong logs kubectl theo mặc định. Mặc dù base64 không phải là mã hóa, nó ngăn chặn việc tiết lộ vô tình. Để tăng cường bảo mật, sử dụng các giải pháp như External Secrets Operator với Vault.

### #210. Làm thế nào để inject ConfigMap vào Pod như một biến môi trường?
**Mức độ:** `Mid-level`

Để inject ConfigMap như một biến môi trường, sử dụng trường env hoặc envFrom trong đặc tả container. Với env, định nghĩa valueFrom.configMapKeyRef để ánh xạ key ConfigMap cụ thể đến một biến. Với envFrom.configMapRef, tất cả các key ConfigMap tự động trở thành biến môi trường. Phương pháp đầu tiên cung cấp kiểm soát chi tiết, phương pháp thứ hai nhanh hơn để tải nhiều biến. Pod phải tham chiếu một ConfigMap hiện có, nếu không nó sẽ vẫn ở trạng thái Pending cho đến khi ConfigMap được tạo.

### #211. Làm thế nào để mount Secret như một volume trong Pod?
**Mức độ:** `Mid-level`

Để mount Secret như một volume, định nghĩa một volume kiểu secret trong spec Pod với secretName, sau đó mount volume này vào container qua volumeMounts với mountPath. Mỗi key Secret trở thành một tệp trong thư mục được mount, với giá trị được giải mã làm nội dung. Phương pháp này được ưa chuộng hơn so với biến môi trường cho các tệp cấu hình nhạy cảm (chứng chỉ TLS, khóa SSH). Secret được mount như volume được hưởng lợi từ cập nhật tự động nếu Secret được sửa đổi, không giống như biến môi trường yêu cầu khởi động lại Pod.

### #212. Điều gì xảy ra nếu Pod tham chiếu đến một ConfigMap chưa tồn tại?
**Mức độ:** `Mid-level`

Nếu Pod tham chiếu đến một ConfigMap không tồn tại, nó sẽ bị kẹt ở trạng thái Pending và không khởi động. Kubelet sẽ đợi ConfigMap được tạo trước khi khởi chạy container. Các sự kiện Pod sẽ chỉ ra lỗi loại configmap not found. Sự phụ thuộc nghiêm ngặt này đảm bảo Pod không bao giờ khởi động với cấu hình bị thiếu hoặc không đầy đủ. Để tránh vấn đề này, tạo ConfigMaps và Secrets trước khi triển khai Pod, hoặc sử dụng tùy chọn optional: true trong tham chiếu ConfigMap để cho phép khởi động ngay cả khi không có ConfigMap.

### #213. Lệnh kubectl nào lấy log từ một Pod có nhiều container?
**Mức độ:** `Mid-level`

Đối với Pod có nhiều container, sử dụng kubectl logs pod-name -c container-name để chỉ định container mục tiêu. Không có tùy chọn -c, kubectl sẽ trả về lỗi yêu cầu chỉ định container. Để theo dõi log theo thời gian thực, thêm -f (follow). Để xem log container trước đó sau khi crash, sử dụng --previous. Tùy chọn --all-containers=true hiển thị log từ tất cả các container đồng thời, hữu ích cho việc debugging. Log bị giới hạn về kích thước và thời gian, để lưu trữ vĩnh viễn sử dụng giải pháp log aggregation như ELK hoặc Loki.

### #214. Trạng thái CrashLoopBackOff của một Pod có nghĩa là gì?
**Mức độ:** `Mid-level`

CrashLoopBackOff cho biết container khởi động rồi crash ngay lập tức một cách lặp đi lặp lại. Kubernetes áp dụng độ trễ theo cấp số nhân (backoff) giữa mỗi lần thử khởi động lại để tránh làm quá tải hệ thống. Các nguyên nhân phổ biến bao gồm: lỗi trong code ứng dụng, lệnh entrypoint không đúng, thiếu dependencies, vấn đề cấu hình, hoặc lỗi liveness probe quá khắt khe. Để chẩn đoán, kiểm tra log với kubectl logs, xác minh các event với kubectl describe pod, và xem xét cấu hình container. Bộ đếm restart tăng với mỗi lần crash.

### #215. Làm thế nào để debug một Pod vẫn ở trạng thái Pending?
**Mức độ:** `Mid-level`

Một Pod ở trạng thái Pending chưa được lên lịch trên một node. Sử dụng kubectl describe pod để kiểm tra các event tiết lộ nguyên nhân: tài nguyên không đủ (CPU/bộ nhớ), không có node nào khớp với nodeSelector hoặc affinity rules, PersistentVolumeClaim không được đáp ứng, taints trên các node không có tolerations tương ứng, hoặc registry image không thể truy cập. Cũng kiểm tra kubectl get nodes để biết trạng thái node. Các thông báo event như FailedScheduling hoặc Insufficient cpu chỉ ra vấn đề chính xác. Giải quyết bằng cách điều chỉnh tài nguyên, ràng buộc scheduling, hoặc dung lượng cluster.

### #216. Lệnh nào cho phép thực thi một lệnh tương tác trong một container đang chạy?
**Mức độ:** `Mid-level`

Lệnh kubectl exec -it pod-name -- command cho phép thực thi lệnh tương tác trong một container. Tùy chọn -i (stdin) giữ stdin mở, -t cấp phát pseudo-TTY cho phiên tương tác. Đối với shell tương tác, sử dụng kubectl exec -it pod-name -- /bin/bash hoặc /bin/sh. Với nhiều container, chỉ định -c container-name. Lệnh này rất cần thiết cho việc debugging: kiểm tra filesystem, kiểm tra kết nối mạng, kiểm tra biến môi trường, hoặc chẩn đoán các vấn đề ứng dụng. Tránh sử dụng exec để sửa đổi trạng thái container trong production.

### #217. Làm thế nào để xác định giới hạn tài nguyên (CPU và bộ nhớ) cho một container?
**Mức độ:** `Mid-level`

Giới hạn tài nguyên được xác định trong spec của container thông qua resources.requests (mức tối thiểu được đảm bảo) và resources.limits (tối đa được phép). Requests ảnh hưởng đến scheduling (scheduler chọn node có đủ dung lượng), limits kiểm soát thực thi (container không thể vượt quá). Đối với CPU, sử dụng millicores (500m = 0.5 CPU) hoặc đơn vị nguyên (1, 2). Đối với bộ nhớ, sử dụng Mi (Mebibytes) hoặc Gi (Gibibytes). Nếu container vượt quá giới hạn bộ nhớ, nó sẽ bị kill (OOMKilled). Vượt quá CPU gây ra throttling. Thiết lập requests và limits phù hợp cải thiện sự ổn định và sử dụng tài nguyên cluster.

### #218. Phương pháp tốt nhất để quản lý secrets nhạy cảm trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Phương pháp tốt nhất là sử dụng giải pháp quản lý secrets bên ngoài như HashiCorp Vault, AWS Secrets Manager, hoặc Azure Key Vault, kết hợp với External Secrets Operator tự động đồng bộ hóa secrets trong Kubernetes. Bật mã hóa at-rest trong etcd qua EncryptionConfiguration. Sử dụng RBAC nghiêm ngặt để giới hạn quyền truy cập Secret. Tránh commit Secrets vào Git (sử dụng sealed-secrets cho GitOps). Ưu tiên volume mounts hơn biến môi trường. Sử dụng các identity cloud-native (IRSA, Workload Identity) thay vì credentials tĩnh. Kiểm tra định kỳ quyền truy cập secret và triển khai xoay vòng tự động.
