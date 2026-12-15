# 23. Cloud Identity & Secrets

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#483** (`Mid-level`) — Lợi ích chính của việc sử dụng IRSA (IAM Roles for Service Accounts) trong cluster EKS thay vì các access key AWS tĩnh là gì?
- **#484** (`Mid-level`) — Trong GCP, Workload Identity Federation cho phép pod GKE truy cập tài nguyên Google Cloud như thế nào?
- **#485** (`Mid-level`) — Sự khác biệt chính giữa Azure Managed Identity và service principal truyền thống là gì?
- **#486** (`Mid-level`) — External Secrets Operator đồng bộ hóa secret từ nhà cung cấp bên ngoài (AWS Secrets Manager, Vault) đến Kubernetes như thế nào?
- **#487** (`Mid-level`) — Vai trò của mutating admission webhook controller trong việc tiêm secret tự động qua Vault Agent Injector là gì?
- **#488** (`Mid-level`) — Tại sao việc luân chuyển secret tự động khó triển khai trong Kubernetes hơn so với các hệ thống cloud-native như AWS Lambda?
- **#489** (`Mid-level`) — Trong kiến trúc multi-cloud, pattern nào cho phép tập trung quản lý secret cho Kubernetes trong khi hỗ trợ AWS, Azure và GCP?
- **#490** (`Mid-level`) — Làm thế nào để cấu hình một Kubernetes ServiceAccount sử dụng IRSA trong cluster EKS?
- **#491** (`Mid-level`) — Annotation nào liên kết một Kubernetes ServiceAccount với một Google Service Account bằng Workload Identity trong GKE?
- **#492** (`Mid-level`) — Trong Azure AKS, làm thế nào để cấu hình một pod sử dụng Managed Identity qua AAD Pod Identity?
- **#493** (`Mid-level`) — Vai trò của CRD SecretStore trong External Secrets Operator là gì?
- **#494** (`Mid-level`) — External Secrets Operator xử lý việc luân chuyển secret tự động sau khi chúng được cập nhật trong provider bên ngoài như thế nào?
- **#495** (`Mid-level`) — Trong Vault, sự khác biệt giữa Kubernetes auth method và AppRole auth method là gì?
- **#496** (`Mid-level`) — Tại sao sử dụng Sealed Secrets (Bitnami) thay vì lưu trữ Secret Kubernetes trực tiếp trong Git?
- **#497** (`Mid-level`) — Secrets Store CSI Driver hoạt động như thế nào để mount secret từ provider bên ngoài trực tiếp vào pod?
- **#498** (`Mid-level`) — Nhược điểm chính của việc lưu trữ secret dưới dạng biến môi trường trong pod so với volume mount là gì?
- **#499** (`Mid-level`) — Trong Vault, làm thế nào để cấu hình policy để cấp quyền truy cập chỉ đọc cho secret cụ thể tại path secret/data/myapp/*?
- **#500** (`Mid-level`) — Tại sao encryption-at-rest trong etcd không đủ để bảo mật Secret Kubernetes trong production?
- **#501** (`Mid-level`) — Làm thế nào để quản lý việc luân chuyển khóa mã hóa KMS được sử dụng cho encryption-at-rest của etcd trong cluster Kubernetes được quản lý (EKS/AKS/GKE)?
- **#502** (`Mid-level`) — Trong môi trường Kubernetes multi-tenant, làm thế nào để cô lập các secret giữa các namespace để ngăn truy cập trái phép?
- **#503** (`Mid-level`) — Pattern nào cho phép quản lý các secret khác nhau giữa các môi trường (dev/staging/prod) với GitOps trong khi giữ nguyên các manifest Kubernetes?
- **#504** (`Mid-level`) — Làm thế nào để phát hiện và kiểm toán quyền truy cập vào các Secret Kubernetes trong một cluster để tuân thủ các yêu cầu bảo mật (SOC2, ISO 27001)?

---

## Câu hỏi & Câu trả lời nhanh

### #483. Lợi ích chính của việc sử dụng IRSA (IAM Roles for Service Accounts) trong cluster EKS thay vì các access key AWS tĩnh là gì?
**Mức độ:** `Mid-level`

IRSA cho phép các pod Kubernetes đảm nhận các IAM role tạm thời thông qua OIDC, loại bỏ nhu cầu lưu trữ credential tĩnh trong Secret. Quyền được phạm vi hóa theo từng ServiceAccount, tuân theo nguyên tắc đặc quyền tối thiểu. Credential được tự động luân chuyển bởi AWS STS (Security Token Service), giảm bề mặt tấn công nếu pod bị xâm phạm.

### #484. Trong GCP, Workload Identity Federation cho phép pod GKE truy cập tài nguyên Google Cloud như thế nào?
**Mức độ:** `Mid-level`

Workload Identity liên kết một Kubernetes ServiceAccount với một Google Service Account thông qua annotation. Pod nhận được token OIDC từ Kubernetes API server, được trao đổi để lấy token GCP thông qua metadata server. Điều này tránh việc lưu trữ key JSON service account tĩnh trong cluster, tuân theo mô hình zero-trust và cho phép luân chuyển credential tự động.

### #485. Sự khác biệt chính giữa Azure Managed Identity và service principal truyền thống là gì?
**Mức độ:** `Mid-level`

Managed Identity loại bỏ nhu cầu quản lý thủ công các credential (client secret, certificate). Azure tự động xử lý vòng đời credential, bao gồm cả việc luân chuyển. Managed Identity có thể là system-assigned (gắn với vòng đời của tài nguyên) hoặc user-assigned (độc lập). Điều này giảm rủi ro rò rỉ secret so với service principal nơi secret phải được lưu trữ và luân chuyển thủ công.

### #486. External Secrets Operator đồng bộ hóa secret từ nhà cung cấp bên ngoài (AWS Secrets Manager, Vault) đến Kubernetes như thế nào?
**Mức độ:** `Mid-level`

External Secrets Operator sử dụng hai CRD: SecretStore (cấu hình provider bên ngoài với credential truy cập) và ExternalSecret (xác định secret bên ngoài nào cần đồng bộ và nơi tạo trong Kubernetes). Operator liên tục reconcile, lấy secret từ provider bên ngoài và tạo/cập nhật Secret Kubernetes native. Điều này tập trung quản lý secret và cho phép luân chuyển tự động mà không cần triển khai lại ứng dụng.

### #487. Vai trò của mutating admission webhook controller trong việc tiêm secret tự động qua Vault Agent Injector là gì?
**Mức độ:** `Mid-level`

Mutating admission webhook chặn các thao tác tạo/sửa đổi pod. Khi một pod chứa annotation Vault cụ thể, webhook sửa đổi spec của pod để tiêm một init container và sidecar Vault Agent. Init container lấy secret từ Vault trước khi ứng dụng khởi động, và sidecar giữ cho secret luôn được cập nhật qua một template được ghi vào volume chia sẻ mà ứng dụng có thể truy cập. Điều này tránh việc tạo Secret Kubernetes.

### #488. Tại sao việc luân chuyển secret tự động khó triển khai trong Kubernetes hơn so với các hệ thống cloud-native như AWS Lambda?
**Mức độ:** `Mid-level`

Trong Kubernetes, các secret được mount như volume không tự động được tải lại bởi ứng dụng khi chúng thay đổi. Ứng dụng phải triển khai một filesystem watch hoặc khởi động lại pod. Ngược lại, AWS Lambda tái tạo môi trường ở mỗi lần invocation, tự động lấy các secret được cập nhật. Đối với Kubernetes, cần các giải pháp như External Secrets Operator với restartPolicy hoặc triển khai hot-reload trong chính ứng dụng.

### #489. Trong kiến trúc multi-cloud, pattern nào cho phép tập trung quản lý secret cho Kubernetes trong khi hỗ trợ AWS, Azure và GCP?
**Mức độ:** `Mid-level`

HashiCorp Vault hoạt động như một lớp trừu tượng tập trung, hỗ trợ các auth method cho mỗi cloud (aws auth, azure auth, gcp auth) và cho phép lưu trữ secret thống nhất. Các cluster Kubernetes trên mỗi cloud xác thực qua kubernetes auth method và truy xuất secret qua Vault Agent Injector hoặc External Secrets Operator với Vault SecretStore. Điều này tránh trùng lặp secret trên AWS Secrets Manager, Azure Key Vault và GCP Secret Manager.

### #490. Làm thế nào để cấu hình một Kubernetes ServiceAccount sử dụng IRSA trong cluster EKS?
**Mức độ:** `Mid-level`

ServiceAccount phải được chú thích bằng eks.amazonaws.com/role-arn trỏ đến IAM role được tạo với trust policy ủy quyền cho nhà cung cấp OIDC của cluster EKS. IAM role phải có điều kiện trên sts:AssumeRoleWithWebIdentity xác minh namespace và tên ServiceAccount. Sau đó, chỉ định ServiceAccount này trong spec của pod cho phép các container tự động đảm nhận IAM role qua AWS SDK.

### #491. Annotation nào liên kết một Kubernetes ServiceAccount với một Google Service Account bằng Workload Identity trong GKE?
**Mức độ:** `Mid-level`

Annotation iam.gke.io/gcp-service-account trên Kubernetes ServiceAccount chỉ định email của Google Service Account (ví dụ: my-app@project-id.iam.gserviceaccount.com). Phía GCP, một IAM binding phải được tạo cấp cho Kubernetes ServiceAccount role roles/iam.workloadIdentityUser trên Google Service Account. Điều này cho phép pod trao đổi token Kubernetes của nó để lấy credential GCP.

### #492. Trong Azure AKS, làm thế nào để cấu hình một pod sử dụng Managed Identity qua AAD Pod Identity?
**Mức độ:** `Mid-level`

AAD Pod Identity sử dụng hai CRD: AzureIdentity (định nghĩa Azure Managed Identity với clientID và resourceID) và AzureIdentityBinding (liên kết AzureIdentity với pod selector). Các pod phải có label khớp với selector. Pod Node Managed Identity (NMI) chặn các yêu cầu đến Azure metadata server và trả về token của Managed Identity được cấu hình. Giải pháp này sẽ bị deprecated để chuyển sang Workload Identity for AKS.

### #493. Vai trò của CRD SecretStore trong External Secrets Operator là gì?
**Mức độ:** `Mid-level`

SecretStore xác định cấu hình kết nối đến một nhà cung cấp secret bên ngoài (AWS Secrets Manager, Vault, Azure Key Vault, GCP Secret Manager). Nó chứa credential truy cập (qua tham chiếu đến Kubernetes Secret hoặc cloud identity như IRSA) và endpoint của nhà cung cấp. Nó được phạm vi hóa ở namespace. ClusterSecretStore hoạt động tương tự nhưng được phạm vi hóa ở cấp cluster, cho phép chia sẻ cấu hình giữa các namespace.

### #494. External Secrets Operator xử lý việc luân chuyển secret tự động sau khi chúng được cập nhật trong provider bên ngoài như thế nào?
**Mức độ:** `Mid-level`

Operator liên tục reconcile theo refreshInterval (mặc định 1 giờ, có thể cấu hình trong ExternalSecret). Nó so sánh hash của secret Kubernetes với hash của provider bên ngoài. Nếu phát hiện sự khác biệt, nó cập nhật Secret Kubernetes. Để kích hoạt khởi động lại pod sau khi luân chuyển, có thể sử dụng Reloader, wave, hoặc các annotation cụ thể để theo dõi thay đổi Secret và kích hoạt rolling restart.

### #495. Trong Vault, sự khác biệt giữa Kubernetes auth method và AppRole auth method là gì?
**Mức độ:** `Mid-level`

Kubernetes auth method cho phép các pod xác thực với Vault sử dụng token JWT ServiceAccount của chúng. Vault xác thực token với Kubernetes API server rồi trả về token Vault. AppRole là một auth method chung dựa trên role_id (công khai) và secret_id (bí mật), có thể sử dụng ngoài Kubernetes. Kubernetes auth được ưu tiên trong K8s vì không yêu cầu lưu trữ secret_id trong cluster.

### #496. Tại sao sử dụng Sealed Secrets (Bitnami) thay vì lưu trữ Secret Kubernetes trực tiếp trong Git?
**Mức độ:** `Mid-level`

Secret Kubernetes chỉ được encode base64, không mã hóa, do đó không an toàn trong Git. Sealed Secrets mã hóa secret bằng public key (bất đối xứng). Chỉ có controller Sealed Secrets trong cluster mới có private key để giải mã. Điều này cho phép lưu trữ SealedSecret trong Git một cách an toàn và tuân theo workflow GitOps. Controller tự động tạo lại Secret Kubernetes từ SealedSecret.

### #497. Secrets Store CSI Driver hoạt động như thế nào để mount secret từ provider bên ngoài trực tiếp vào pod?
**Mức độ:** `Mid-level`

CSI driver mount secret như một volume trong pod. Trong quá trình scheduling pod, driver giao tiếp với provider bên ngoài (AWS Secrets Manager, Vault, Azure Key Vault) qua provider plugin, lấy secret và ghi chúng vào tmpfs volume được mount trong pod. Secret không bao giờ được lưu trong etcd dưới dạng Secret Kubernetes (trừ khi syncSecret: true được cấu hình để tạo Secret K8s từ volume).

### #498. Nhược điểm chính của việc lưu trữ secret dưới dạng biến môi trường trong pod so với volume mount là gì?
**Mức độ:** `Mid-level`

Biến môi trường hiển thị trong log tiến trình (ps aux, /proc/PID/environ), trong crash dump, và không thể cập nhật mà không khởi động lại pod. Volume được mount cho phép luân chuyển secret mà không cần khởi động lại nếu ứng dụng triển khai filesystem watch. Ngoài ra, env var có thể vô tình bị lộ trong stack trace hoặc log ứng dụng.

### #499. Trong Vault, làm thế nào để cấu hình policy để cấp quyền truy cập chỉ đọc cho secret cụ thể tại path secret/data/myapp/*?
**Mức độ:** `Mid-level`

Một policy Vault sử dụng cú pháp HCL với định dạng 'path "secret/data/myapp/*" { capabilities = ["read"] }'. Prefix secret/data/ là bắt buộc cho engine KV v2 (secret/metadata/ cho metadata). Capabilities có thể là create, read, update, delete, list. Wildcard * cho phép truy cập đến tất cả các sub-path. Policy này được gắn vào một role Kubernetes auth hoặc AppRole trả về một token có phạm vi.

### #500. Tại sao encryption-at-rest trong etcd không đủ để bảo mật Secret Kubernetes trong production?
**Mức độ:** `Mid-level`

Encryption-at-rest chỉ bảo vệ chống trộm vật lý đĩa etcd. Secret vẫn có thể truy cập dạng cleartext qua kubectl get secret bởi bất kỳ người dùng nào có quyền RBAC phù hợp. Secret cũng có thể giải mã base64 trong các bản backup etcd không mã hóa. Các ứng dụng truy cập secret qua API server hoặc volume nhận chúng ở dạng cleartext. Phải kết hợp với External Secrets Operator hoặc CSI driver để không bao giờ lưu trữ secret trong etcd.

### #501. Làm thế nào để quản lý việc luân chuyển khóa mã hóa KMS được sử dụng cho encryption-at-rest của etcd trong cluster Kubernetes được quản lý (EKS/AKS/GKE)?
**Mức độ:** `Mid-level`

Các nhà cung cấp cloud (AWS KMS, Azure Key Vault, GCP Cloud KMS) hỗ trợ luân chuyển khóa tự động (mặc định hàng năm). Kubernetes hỗ trợ mã hóa lại các secret hiện có thông qua lệnh kubectl. Trong EKS, bật automatic key rotation trong AWS KMS rồi sử dụng kubectl để buộc ghi lại tất cả secret với khóa mới. Các phiên bản khóa cũ vẫn có sẵn để giải mã dữ liệu cũ.

### #502. Trong môi trường Kubernetes multi-tenant, làm thế nào để cô lập các secret giữa các namespace để ngăn truy cập trái phép?
**Mức độ:** `Mid-level`

Secret Kubernetes được giới hạn theo namespace một cách native. Cần áp dụng RBAC nghiêm ngặt với Role/RoleBinding giới hạn get/list/watch của secret cho namespace cụ thể. Sử dụng NetworkPolicy để cô lập mạng giữa các namespace. Đối với multi-tenancy mạnh, triển khai SecretStore (External Secrets Operator) theo từng namespace với credential khác nhau cho mỗi tenant. Cân nhắc Hierarchical Namespaces hoặc vCluster để cô lập thêm.

### #503. Pattern nào cho phép quản lý các secret khác nhau giữa các môi trường (dev/staging/prod) với GitOps trong khi giữ nguyên các manifest Kubernetes?
**Mức độ:** `Mid-level`

Sử dụng External Secrets Operator với một SecretStore cho mỗi môi trường trỏ đến các backend khác nhau (ví dụ: AWS Secrets Manager với prefix /dev/, /staging/, /prod/). Manifest ExternalSecret vẫn giữ nguyên, chỉ SecretStore thay đổi theo môi trường. Ngoài ra, có thể sử dụng Vault namespace hoặc Kustomize overlay với sealed-secrets. ArgoCD cũng hỗ trợ value env-specific qua ApplicationSet generator.

### #504. Làm thế nào để phát hiện và kiểm toán quyền truy cập vào các Secret Kubernetes trong một cluster để tuân thủ các yêu cầu bảo mật (SOC2, ISO 27001)?
**Mức độ:** `Mid-level`

Bật audit logging Kubernetes với một policy bắt get/list/watch trên các resource secret. Audit log được gửi đến một backend (CloudWatch, Stackdriver, Elasticsearch). Sử dụng Falco với các rule tùy chỉnh để phát hiện truy cập secret đáng ngờ. Triển khai admission controller (OPA, Kyverno) để ghi log và xác thực truy cập. Để tuân thủ SOC2/ISO27001, tập trung log trong một SIEM với khả năng giữ lại bất biến và cảnh báo.
