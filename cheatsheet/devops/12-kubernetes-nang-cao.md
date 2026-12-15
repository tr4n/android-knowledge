# 12. Kubernetes Nâng cao

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#243** (`Mid-level`) — StatefulSet trong Kubernetes là gì?
- **#244** (`Mid-level`) — DaemonSet trong Kubernetes là gì?
- **#245** (`Mid-level`) — Job trong Kubernetes là gì?
- **#246** (`Mid-level`) — Sự khác biệt chính giữa Job và CronJob là gì?
- **#247** (`Mid-level`) — Sự khác biệt giữa PersistentVolume (PV) và PersistentVolumeClaim (PVC) là gì?
- **#248** (`Mid-level`) — Sự khác biệt giữa requests và limits cho tài nguyên CPU và bộ nhớ là gì?
- **#249** (`Mid-level`) — Horizontal Pod Autoscaler (HPA) trong Kubernetes là gì?
- **#250** (`Mid-level`) — OOMKilled trong Kubernetes có nghĩa là gì?
- **#251** (`Mid-level`) — Khi nào sử dụng StatefulSet thay vì Deployment?
- **#252** (`Mid-level`) — Vai trò của Headless Service với StatefulSet là gì?
- **#253** (`Mid-level`) — Các trường hợp sử dụng điển hình cho DaemonSet là gì?
- **#254** (`Mid-level`) — Làm thế nào để giới hạn DaemonSet vào các node cụ thể?
- **#255** (`Mid-level`) — Sự khác biệt giữa completions và parallelism trong một Job là gì?
- **#256** (`Mid-level`) — RestartPolicy nào nên được sử dụng cho một Job?
- **#257** (`Mid-level`) — Mục đích của trường concurrencyPolicy trong CronJob là gì?
- **#258** (`Mid-level`) — Ba chế độ truy cập có sẵn cho PersistentVolumes là gì?
- **#259** (`Mid-level`) — Sự khác biệt giữa Reclaim Policy Retain, Delete và Recycle là gì?
- **#260** (`Mid-level`) — StorageClass là gì và nó được sử dụng để làm gì?
- **#261** (`Mid-level`) — Ba lớp QoS (Quality of Service) trong Kubernetes là gì?
- **#262** (`Mid-level`) — Làm thế nào để khắc phục sự cố pod ở trạng thái OOMKilled lặp lại?
- **#263** (`Mid-level`) — Sự khác biệt giữa RollingUpdate và OnDelete updateStrategy cho StatefulSet là gì?
- **#264** (`Mid-level`) — Làm thế nào để cấu hình HPA scale theo các metric tùy chỉnh (không phải CPU/bộ nhớ)?
- **#265** (`Mid-level`) — Sự khác biệt giữa VPA (Vertical Pod Autoscaler) và HPA (Horizontal Pod Autoscaler) là gì?
- **#266** (`Mid-level`) — Làm thế nào để đảm bảo thứ tự khởi động của các pod trong StatefulSet có phụ thuộc giữa chúng?

---

## Câu hỏi & Câu trả lời nhanh

### #243. StatefulSet trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Một StatefulSet đảm bảo danh tính ổn định và có thể dự đoán được cho mỗi pod (pod-0, pod-1, v.v.) cùng với lưu trữ persistent riêng lẻ. Không giống Deployments được thiết kế cho các ứng dụng stateless, StatefulSets duy trì thứ tự khởi động và tắt pod. Chúng cần thiết cho các cơ sở dữ liệu phân tán, hệ thống cache như Redis Cluster hoặc các ứng dụng yêu cầu danh tính mạng ổn định.

### #244. DaemonSet trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Một DaemonSet đảm bảo rằng một bản sao của pod chạy trên tất cả (hoặc một số) node trong cluster. Nó chủ yếu được sử dụng cho các agent hệ thống như log collector (Fluentd), monitoring agent (Prometheus Node Exporter) hoặc network plugin (CNI). Không giống Deployments nhắm đến số lượng replica cố định, DaemonSets tự động thích ứng với số lượng node.

### #245. Job trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Một Job tạo một hoặc nhiều pod và đảm bảo rằng số lượng được chỉ định kết thúc thành công. Không giống các controller chạy lâu dài như Deployments, Jobs được thiết kế cho các tác vụ một lần như di chuyển cơ sở dữ liệu, xử lý batch hoặc script bảo trì. Khi tác vụ hoàn thành, pod vẫn có sẵn để kiểm tra log trước khi dọn dẹp thủ công hoặc tự động.

### #246. Sự khác biệt chính giữa Job và CronJob là gì?
**Mức độ:** `Mid-level`

Một Job chạy một tác vụ một lần, trong khi CronJob tự động tạo các Jobs theo lịch đã định nghĩa (định dạng cron). CronJobs được sử dụng cho sao lưu định kỳ, báo cáo hàng ngày hoặc dọn dẹp định kỳ. Trường schedule sử dụng cú pháp cron tiêu chuẩn (phút, giờ, ngày trong tháng, tháng, ngày trong tuần).

### #247. Sự khác biệt giữa PersistentVolume (PV) và PersistentVolumeClaim (PVC) là gì?
**Mức độ:** `Mid-level`

Một PersistentVolume là một tài nguyên lưu trữ được cấp phép bởi quản trị viên hoặc động qua StorageClass, đại diện cho một volume vật lý có sẵn trong cluster. Một PersistentVolumeClaim là một yêu cầu lưu trữ được thực hiện bởi người dùng, chỉ định kích thước và chế độ truy cập yêu cầu. PVC tự động liên kết với một PV tương thích có sẵn, trừu tượng hóa các chi tiết triển khai lưu trữ cho các nhà phát triển.

### #248. Sự khác biệt giữa requests và limits cho tài nguyên CPU và bộ nhớ là gì?
**Mức độ:** `Mid-level`

Requests xác định lượng tài nguyên tối thiểu được đảm bảo mà pod sẽ nhận, được scheduler sử dụng để đặt pod trên một node có đủ dung lượng. Limits xác định lượng tối đa mà pod có thể tiêu thụ. Nếu pod vượt quá giới hạn bộ nhớ, nó sẽ bị giết (OOMKilled). Nếu vượt quá giới hạn CPU, nó sẽ bị throttle nhưng không bị giết. Sự khác biệt này rất quan trọng để ngăn các pod độc chiếm tài nguyên node.

### #249. Horizontal Pod Autoscaler (HPA) trong Kubernetes là gì?
**Mức độ:** `Mid-level`

HPA tự động điều chỉnh số lượng replica của một Deployment, ReplicaSet hoặc StatefulSet dựa trên các metric quan sát được như sử dụng CPU, bộ nhớ hoặc metric tùy chỉnh. Nó định kỳ đánh giá các metric và so sánh giá trị hiện tại với mục tiêu đã định nghĩa để tăng hoặc giảm số lượng pod. HPA yêu cầu metrics-server được cài đặt và các pod có resource requests được cấu hình.

### #250. OOMKilled trong Kubernetes có nghĩa là gì?
**Mức độ:** `Mid-level`

OOMKilled (Out Of Memory Killed) có nghĩa là pod đã bị giết vì vượt quá giới hạn bộ nhớ được cấu hình. Kernel Linux phát hiện tình huống này và kết thúc tiến trình để bảo vệ node. Để giải quyết vấn đề này, hãy tăng memory limit của pod hoặc tối ưu hóa ứng dụng để giảm tiêu thụ bộ nhớ. Phân tích log và metric trước khi crash giúp xác định nguyên nhân gốc rễ.

### #251. Khi nào sử dụng StatefulSet thay vì Deployment?
**Mức độ:** `Mid-level`

Một StatefulSet nên được sử dụng cho các ứng dụng yêu cầu danh tính mạng ổn định, lưu trữ persistent riêng lẻ cho mỗi pod hoặc thứ tự khởi động và tắt nghiêm ngặt. Các trường hợp sử dụng điển hình bao gồm các cơ sở dữ liệu phân tán (MongoDB, Cassandra, PostgreSQL với sao chép), hệ thống nhắn tin (Kafka, RabbitMQ) và các ứng dụng stateful như Elasticsearch. Deployments phù hợp hơn cho các ứng dụng stateless nơi các pod có thể thay thế lẫn nhau.

### #252. Vai trò của Headless Service với StatefulSet là gì?
**Mức độ:** `Mid-level`

Một Headless Service (với clusterIP: None) cho phép mỗi pod trong StatefulSet có tên DNS ổn định và có thể dự đoán. Thay vì cân bằng tải lưu lượng, dịch vụ DNS trực tiếp trả về IP của từng pod. Mỗi pod có thể truy cập thông qua mẫu pod-name.service-name.namespace.svc.cluster.local, cần thiết cho các cơ sở dữ liệu phân tán nơi khách hàng phải kết nối với một pod cụ thể (ví dụ master).

### #253. Các trường hợp sử dụng điển hình cho DaemonSet là gì?
**Mức độ:** `Mid-level`

DaemonSets được sử dụng để triển khai các thành phần hệ thống phải chạy trên mọi node. Ví dụ bao gồm log collector (Fluentd, Filebeat), monitoring agent (Prometheus Node Exporter, Datadog Agent), network plugin (Calico, Weave CNI) và hệ thống lưu trữ phân tán (Ceph, GlusterFS). Các ứng dụng này yêu cầu sự hiện diện trên mỗi node để thu thập metric, quản lý mạng hoặc cung cấp lưu trữ cục bộ.

### #254. Làm thế nào để giới hạn DaemonSet vào các node cụ thể?
**Mức độ:** `Mid-level`

Một DaemonSet có thể được giới hạn vào các node nhất định thông qua nodeSelector, nodeAffinity hoặc tolerations. NodeSelector đơn giản nhưng có giới hạn (bằng nhau chính xác trên label). NodeAffinity cung cấp các lựa chọn phức tạp hơn với các toán tử In, NotIn, Exists. Tolerations cho phép DaemonSet chạy trên các node có taints cụ thể. Sự kết hợp này hữu ích để chạy các agent nhất định chỉ trên các node GPU, node master hoặc các vùng địa lý cụ thể.

### #255. Sự khác biệt giữa completions và parallelism trong một Job là gì?
**Mức độ:** `Mid-level`

Trường completions chỉ định bao nhiêu pod phải kết thúc thành công để Job được coi là hoàn tất (mặc định 1). Trường parallelism định nghĩa bao nhiêu pod có thể chạy đồng thời (mặc định 1). Ví dụ, một Job với completions=10 và parallelism=3 sẽ tạo tổng cộng 10 pod, nhưng chỉ 3 cùng một lúc. Sự kết hợp này hữu ích cho xử lý song song lượng dữ liệu lớn trong khi kiểm soát tải cluster.

### #256. RestartPolicy nào nên được sử dụng cho một Job?
**Mức độ:** `Mid-level`

Một Job phải sử dụng RestartPolicy OnFailure hoặc Never. OnFailure khởi động lại container khi thất bại cho đến khi thành công hoặc đạt đến backoffLimit. Never không bao giờ khởi động lại container, và Job tạo một pod mới khi thất bại. Chính sách Always không được phép cho Jobs vì sẽ tạo pod trong vòng lặp vô hạn. Việc chọn giữa OnFailure và Never phụ thuộc vào việc bạn có muốn giữ log và trạng thái container sau khi thất bại hay không.

### #257. Mục đích của trường concurrencyPolicy trong CronJob là gì?
**Mức độ:** `Mid-level`

concurrencyPolicy kiểm soát cách xử lý các lần thực thi đồng thời nếu một lần chạy mới bắt đầu trong khi lần trước chưa hoàn thành. Allow cho phép nhiều Jobs đồng thời (mặc định). Forbid ngăn bắt đầu nếu Job trước vẫn đang hoạt động. Replace dừng Job hiện tại và bắt đầu Job mới. Tham số này rất quan trọng để tránh xung đột trong các tác vụ bảo trì, sao lưu hoặc xử lý batch dài.

### #258. Ba chế độ truy cập có sẵn cho PersistentVolumes là gì?
**Mức độ:** `Mid-level`

Ba chế độ truy cập là ReadWriteOnce (RWO), ReadOnlyMany (ROX) và ReadWriteMany (RWX). ReadWriteOnce cho phép đọc-ghi bởi một node tại một thời điểm, được sử dụng cho hầu hết các cơ sở dữ liệu. ReadOnlyMany cho phép đọc đồng thời bởi nhiều node, hữu ích cho dữ liệu tĩnh chia sẻ. ReadWriteMany cho phép đọc-ghi đồng thời bởi nhiều node, yêu cầu backend lưu trữ mạng như NFS hoặc CephFS. Lựa chọn phụ thuộc vào khả năng của backend lưu trữ và nhu cầu ứng dụng.

### #259. Sự khác biệt giữa Reclaim Policy Retain, Delete và Recycle là gì?
**Mức độ:** `Mid-level`

Reclaim Policy xác định điều gì xảy ra với PersistentVolume sau khi xóa PVC. Retain bảo tồn volume và dữ liệu của nó, yêu cầu dọn dẹp thủ công (hữu ích cho sao lưu). Delete tự động xóa volume và dữ liệu của nó (mặc định cho provisioning động). Recycle đã deprecated, thực hiện rm -rf đơn giản trước khi làm cho volume khả dụng. Cho production, Retain được khuyến nghị cho dữ liệu quan trọng để tránh mất mát ngẫu nhiên.

### #260. StorageClass là gì và nó được sử dụng để làm gì?
**Mức độ:** `Mid-level`

Một StorageClass cho phép provisioning động của PersistentVolumes. Nó định nghĩa loại lưu trữ (SSD, HDD), provisioner (AWS EBS, GCE PD, Azure Disk, NFS) và các tham số cụ thể như IOPS, vùng khả dụng hoặc chế độ sao chép. Khi một PVC tham chiếu đến một StorageClass, Kubernetes tự động tạo một PV tương ứng mà không cần can thiệp thủ công của quản trị viên. Điều này đơn giản hóa đáng kể việc quản lý lưu trữ trong các cluster multi-tenant.

### #261. Ba lớp QoS (Quality of Service) trong Kubernetes là gì?
**Mức độ:** `Mid-level`

Ba lớp QoS là Guaranteed, Burstable và BestEffort. Guaranteed yêu cầu requests bằng limits cho CPU và bộ nhớ trên tất cả các container, cung cấp ưu tiên cao nhất. Burstable có ít nhất một container với requests hoặc limits được định nghĩa nhưng không bằng nhau, ưu tiên trung bình. BestEffort không có requests hoặc limits, ưu tiên thấp nhất. Dưới áp lực bộ nhớ của node, kubelet trước tiên đuổi BestEffort, sau đó Burstable và cuối cùng Guaranteed để bảo vệ các workload quan trọng.

### #262. Làm thế nào để khắc phục sự cố pod ở trạng thái OOMKilled lặp lại?
**Mức độ:** `Mid-level`

Để khắc phục OOMKilled lặp lại, phân tích các metric bộ nhớ trước khi crash bằng kubectl top pod, kiểm tra log để xác định các thao tác tiêu tốn nhiều bộ nhớ, kiểm tra các resource requests và limits hiện tại, và sử dụng các công cụ monitoring như Prometheus để xem xu hướng. Các giải pháp bao gồm tăng memory limit nếu ứng dụng bình thường, tối ưu hóa mã để giảm tiêu thụ (rò rỉ bộ nhớ, cache quá lớn) hoặc điều chỉnh các tham số JVM/runtime nếu áp dụng.

### #263. Sự khác biệt giữa RollingUpdate và OnDelete updateStrategy cho StatefulSet là gì?
**Mức độ:** `Mid-level`

Với RollingUpdate, Kubernetes tự động cập nhật các pod từng cái một theo thứ tự ngược (từ thứ tự cao nhất đến thấp nhất), đợi mỗi pod sẵn sàng (Ready) trước khi tiếp tục. OnDelete chỉ cập nhật pod khi nó bị xóa thủ công, cung cấp toàn quyền kiểm soát thời gian cập nhật. OnDelete hữu ích cho các cơ sở dữ liệu quan trọng yêu cầu phối hợp thủ công, di chuyển dữ liệu hoặc kiểm tra trước mỗi lần cập nhật.

### #264. Làm thế nào để cấu hình HPA scale theo các metric tùy chỉnh (không phải CPU/bộ nhớ)?
**Mức độ:** `Mid-level`

Để scale theo metric tùy chỉnh, triển khai một metrics adapter (như Prometheus Adapter hoặc custom metrics API) hiển thị metric ở định dạng Kubernetes. Trong HPA, sử dụng metrics type: custom hoặc external với tên metric và giá trị mục tiêu. Ví dụ, scale theo số lượng tin nhắn trong queue RabbitMQ, độ trễ request trung bình hoặc các metric kinh doanh như giao dịch mỗi giây. HPA thường xuyên truy vấn API metric và điều chỉnh replica bằng công thức desiredReplicas = ceil[currentReplicas * (currentMetricValue / targetMetricValue)].

### #265. Sự khác biệt giữa VPA (Vertical Pod Autoscaler) và HPA (Horizontal Pod Autoscaler) là gì?
**Mức độ:** `Mid-level`

HPA tăng hoặc giảm số lượng replica (scaling theo chiều ngang) trong khi VPA điều chỉnh resource requests và limits của các pod hiện có (scaling theo chiều dọc). HPA phù hợp với các ứng dụng stateless có thể scale theo chiều ngang. VPA hữu ích cho các ứng dụng không hỗ trợ scaling theo chiều ngang (cơ sở dữ liệu single-instance, cache) hoặc cho rightsizing tài nguyên tự động. Cảnh báo: VPA và HPA trên CPU/bộ nhớ không nên được sử dụng cùng nhau để tránh xung đột. Có thể kết hợp HPA trên metric tùy chỉnh với VPA.

### #266. Làm thế nào để đảm bảo thứ tự khởi động của các pod trong StatefulSet có phụ thuộc giữa chúng?
**Mức độ:** `Mid-level`

StatefulSet đảm bảo nguyên bản việc khởi động tuần tự (pod-0 Ready trước pod-1, v.v.) với chính sách podManagementPolicy: OrderedReady (mặc định). Đối với các phụ thuộc phức tạp, sử dụng Init Containers để kiểm tra rằng các pod trước đó đã sẵn sàng thông qua các truy vấn DNS hoặc health check. Kết hợp với readinessProbe nghiêm ngặt đảm bảo mỗi pod hoạt động trước pod tiếp theo. Đối với khởi động song song (nếu không có phụ thuộc nghiêm ngặt), sử dụng podManagementPolicy: Parallel. Cách tiếp cận này rất cần thiết cho các cluster cơ sở dữ liệu có sao chép master-slave.
