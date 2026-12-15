# 25. Kubernetes - Production và Scaling

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#491** (`Senior`) — Vai trò chính của Helm trong hệ sinh thái Kubernetes là gì?
- **#492** (`Senior`) — Sự khác biệt cơ bản giữa Deployment và StatefulSet là gì?
- **#493** (`Senior`) — Horizontal Pod Autoscaler (HPA) hoạt động như thế nào để điều chỉnh số lượng replicas?
- **#494** (`Senior`) — Sự khác biệt giữa HPA (Horizontal Pod Autoscaler) và VPA (Vertical Pod Autoscaler) là gì?
- **#495** (`Senior`) — Vai trò của PersistentVolume (PV) và PersistentVolumeClaim (PVC) trong Kubernetes là gì?
- **#496** (`Senior`) — Làm thế nào để cấu hình resource limits và requests cho container trong Kubernetes?
- **#497** (`Senior`) — Vai trò của RBAC (Role-Based Access Control) trong Kubernetes là gì?
- **#498** (`Senior`) — Sự khác biệt giữa Role và ClusterRole trong Kubernetes RBAC là gì?
- **#499** (`Senior`) — Liveness probe hoạt động như thế nào trong Kubernetes?
- **#500** (`Senior`) — Sự khác biệt giữa liveness probe và readiness probe là gì?
- **#501** (`Senior`) — Ưu điểm chính của Google Kubernetes Engine (GKE) Autopilot so với chế độ Standard là gì?
- **#502** (`Senior`) — Prometheus thu thập metrics trong một Kubernetes cluster như thế nào?
- **#503** (`Senior`) — Vai trò của Grafana trong stack monitoring Kubernetes là gì?
- **#504** (`Senior`) — Dynamic provisioning của PersistentVolumes với StorageClasses hoạt động như thế nào?
- **#505** (`Senior`) — Vai trò của startup probe trong Kubernetes là gì?
- **#506** (`Senior`) — Cách cấu hình một Helm chart để sử dụng các giá trị khác nhau tùy theo môi trường (dev, staging, prod) là gì?
- **#507** (`Senior`) — Vai trò của ServiceAccount trong Kubernetes là gì và nó được sử dụng với RBAC như thế nào?
- **#508** (`Senior`) — Pod Disruption Budget (PDB) hoạt động như thế nào và tại sao nó quan trọng trong production?
- **#509** (`Senior`) — Ưu điểm của việc sử dụng Helm hooks trong một Kubernetes deployment là gì?
- **#510** (`Senior`) — Cách cấu hình pod affinity để đảm bảo phân phối chúng trên các nodes khác nhau là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #491. Vai trò chính của Helm trong hệ sinh thái Kubernetes là gì?
**Mức độ:** `Senior`

Helm là package manager dành cho Kubernetes. Nó cho phép định nghĩa, cài đặt và nâng cấp các ứng dụng phức tạp thông qua các chart, là tập hợp các file YAML đã được template hóa. Helm đơn giản hóa việc triển khai bằng cách quản lý dependencies, versions và configurations một cách có thể tái sản xuất.

### #492. Sự khác biệt cơ bản giữa Deployment và StatefulSet là gì?
**Mức độ:** `Senior`

StatefulSet đảm bảo identity ổn định và persistent cho mỗi pod (tên mạng, storage) trong khi Deployment coi các pod là có thể thay thế cho nhau. StatefulSet rất quan trọng đối với các ứng dụng stateful như database nơi mỗi instance phải giữ lại identity và dữ liệu của mình qua các lần restart.

### #493. Horizontal Pod Autoscaler (HPA) hoạt động như thế nào để điều chỉnh số lượng replicas?
**Mức độ:** `Senior`

HPA giám sát các metrics của pod (CPU, memory hoặc custom metrics) thông qua Metrics Server và tự động điều chỉnh số lượng replicas để duy trì utilization mục tiêu. Nó tính toán tỷ lệ giữa mức sử dụng hiện tại và mục tiêu, sau đó scale up hoặc down tương ứng với cooldown periods để tránh thrashing.

### #494. Sự khác biệt giữa HPA (Horizontal Pod Autoscaler) và VPA (Vertical Pod Autoscaler) là gì?
**Mức độ:** `Senior`

HPA điều chỉnh số lượng replicas của pod (scaling ngang) trong khi VPA điều chỉnh tài nguyên CPU và memory được cấp cho mỗi pod (scaling dọc). HPA lý tưởng cho các ứng dụng stateless có thể replicate được, VPA phù hợp hơn cho các ứng dụng không thể dễ dàng replicate nhưng cần thêm tài nguyên.

### #495. Vai trò của PersistentVolume (PV) và PersistentVolumeClaim (PVC) trong Kubernetes là gì?
**Mức độ:** `Senior`

PersistentVolume là tài nguyên storage được provision bởi administrator hoặc dynamically, độc lập với lifecycle của pod. PersistentVolumeClaim là yêu cầu storage của người dùng được bind với PV phù hợp. Trừu tượng này cho phép tách biệt việc tiêu thụ storage khỏi việc provisioning.

### #496. Làm thế nào để cấu hình resource limits và requests cho container trong Kubernetes?
**Mức độ:** `Senior`

Requests định nghĩa lượng tài nguyên tối thiểu được đảm bảo cho container (dùng cho scheduling), trong khi limits định nghĩa mức tối đa cho phép. Nếu container vượt quá memory limit, nó bị OOMKilled. Nếu vượt quá CPU limit, nó bị throttled. Các cấu hình này rất quan trọng cho tính ổn định của cluster.

### #497. Vai trò của RBAC (Role-Based Access Control) trong Kubernetes là gì?
**Mức độ:** `Senior`

RBAC cho phép kiểm soát chi tiết về việc ai có thể thực hiện hành động nào trên các tài nguyên cluster nào. Nó sử dụng Roles (phạm vi namespace) hoặc ClusterRoles (toàn cluster) để định nghĩa quyền, và RoleBindings hoặc ClusterRoleBindings để gán chúng cho users, groups hoặc service accounts.

### #498. Sự khác biệt giữa Role và ClusterRole trong Kubernetes RBAC là gì?
**Mức độ:** `Senior`

Role định nghĩa các quyền giới hạn trong một namespace cụ thể, trong khi ClusterRole định nghĩa các quyền ở cấp toàn bộ cluster hoặc trên các tài nguyên non-namespaced (nodes, PersistentVolumes). ClusterRoles cũng có thể được sử dụng trên nhiều namespaces qua ClusterRoleBindings.

### #499. Liveness probe hoạt động như thế nào trong Kubernetes?
**Mức độ:** `Senior`

Liveness probe định kỳ kiểm tra xem một container có còn hoạt động hay không. Nếu probe thất bại nhiều lần liên tiếp (dựa trên failureThreshold), Kubernetes sẽ restart container. Có thể được cấu hình qua HTTP GET, TCP socket hoặc lệnh exec. Rất quan trọng để phát hiện deadlocks hoặc stuck states.

### #500. Sự khác biệt giữa liveness probe và readiness probe là gì?
**Mức độ:** `Senior`

Liveness probe xác định xem container có nên được restart hay không (phát hiện stuck states), trong khi readiness probe xác định xem pod có thể nhận traffic qua Service hay không (warm-up period, dependencies). Một non-ready pod vẫn hoạt động nhưng bị xóa khỏi Service endpoints cho đến khi trở lại trạng thái ready.

### #501. Ưu điểm chính của Google Kubernetes Engine (GKE) Autopilot so với chế độ Standard là gì?
**Mức độ:** `Senior`

GKE Autopilot quản lý hoàn toàn cơ sở hạ tầng node (provisioning, scaling, security, updates) và chỉ tính phí cho tài nguyên pod. Trong chế độ Standard, người dùng quản lý node pools và trả tiền cho toàn bộ node. Autopilot cũng áp dụng các security best practices theo mặc định.

### #502. Prometheus thu thập metrics trong một Kubernetes cluster như thế nào?
**Mức độ:** `Senior`

Prometheus sử dụng pull model trong đó nó định kỳ scrape các HTTP endpoints của targets cung cấp metrics ở định dạng Prometheus. Trong Kubernetes, nó tự động khám phá targets thông qua service discovery (annotations, ServiceMonitors). Các ứng dụng phải expose endpoint /metrics với metrics đã được format.

### #503. Vai trò của Grafana trong stack monitoring Kubernetes là gì?
**Mức độ:** `Senior`

Grafana là công cụ visualization tạo ra các dashboards tương tác từ dữ liệu được lấy từ nhiều backends khác nhau (Prometheus, Loki, v.v.). Nó cung cấp các tính năng alerting, templating và chia sẻ dashboard. Nó không lưu trữ dữ liệu mà truy vấn real-time từ các datasources được cấu hình.

### #504. Dynamic provisioning của PersistentVolumes với StorageClasses hoạt động như thế nào?
**Mức độ:** `Senior`

Một StorageClass định nghĩa một provisioner (ví dụ: pd-standard GCE, gp2 AWS) và các tham số storage. Khi một PVC tham chiếu đến một StorageClass, provisioner tự động tạo ra một PV phù hợp. Điều này loại bỏ nhu cầu pre-provision volumes thủ công và cho phép scaling storage động.

### #505. Vai trò của startup probe trong Kubernetes là gì?
**Mức độ:** `Senior`

Startup probe được sử dụng cho các ứng dụng có thời gian startup dài. Nó tạm thời disable liveness và readiness probes cho đến khi ứng dụng được khởi tạo. Điều này ngăn Kubernetes kill sớm một container cần thời gian để start, đồng thời cho phép health checks bình thường sau đó.

### #506. Cách cấu hình một Helm chart để sử dụng các giá trị khác nhau tùy theo môi trường (dev, staging, prod) là gì?
**Mức độ:** `Senior`

Helm cho phép sử dụng nhiều file values.yaml chồng lên nhau qua flag -f. Thông thường, một values.yaml cơ sở được tạo cùng với các file values-dev.yaml, values-staging.yaml, values-prod.yaml override các giá trị cụ thể. Thứ tự của các flag -f xác định độ ưu tiên (cái cuối thắng).

### #507. Vai trò của ServiceAccount trong Kubernetes là gì và nó được sử dụng với RBAC như thế nào?
**Mức độ:** `Senior`

ServiceAccount cung cấp identity cho các process chạy trong pod. Pods sử dụng token ServiceAccount để xác thực với API server. Kết hợp với RBAC, một ServiceAccount được bind với Role hoặc ClusterRole qua RoleBinding để kiểm soát quyền ứng dụng.

### #508. Pod Disruption Budget (PDB) hoạt động như thế nào và tại sao nó quan trọng trong production?
**Mức độ:** `Senior`

PDB định nghĩa số lượng pod tối thiểu phải còn khả dụng (minAvailable) hoặc tối đa có thể không khả dụng (maxUnavailable) trong các voluntary disruptions (upgrades, drain). Điều này đảm bảo high availability trong khi maintenance bằng cách ngăn Kubernetes xóa quá nhiều pods đồng thời.

### #509. Ưu điểm của việc sử dụng Helm hooks trong một Kubernetes deployment là gì?
**Mức độ:** `Senior`

Helm hooks cho phép thực thi các hành động tại các thời điểm cụ thể trong release lifecycle: pre-install, post-install, pre-upgrade, post-upgrade, pre-delete, v.v. Chúng hữu ích cho các tác vụ như database migrations trước upgrade, backup trước khi xóa, hoặc validation sau khi deploy.

### #510. Cách cấu hình pod affinity để đảm bảo phân phối chúng trên các nodes khác nhau là gì?
**Mức độ:** `Senior`

Pod anti-affinity với topologyKey kubernetes.io/hostname đảm bảo các pods từ cùng deployment được đặt trên các nodes khác nhau. Sử dụng requiredDuringSchedulingIgnoredDuringExecution cho strict constraint hoặc preferredDuringSchedulingIgnoredDuringExecution cho soft preference. Nó rất quan trọng cho high availability.
