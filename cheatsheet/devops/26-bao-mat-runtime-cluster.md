# 26. Bảo mật Runtime & Cluster

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#545** (`Senior`) — Ba mức Pod Security Standards được Kubernetes định nghĩa là gì?
- **#546** (`Senior`) — Làm thế nào để áp dụng mức Baseline của Pod Security Standards cho một namespace bằng kubectl?
- **#547** (`Senior`) — Sự khác biệt chính giữa mức Baseline và Restricted của Pod Security Standards là gì?
- **#548** (`Senior`) — Vai trò chính của Falco trong bảo mật runtime Kubernetes là gì?
- **#549** (`Senior`) — Công nghệ nào cho phép Falco giám sát các sự kiện hệ thống mà không cần sửa đổi kernel Linux?
- **#550** (`Senior`) — Falco phát hiện loại sự kiện nào với quy tắc 'Terminal shell in container'?
- **#551** (`Senior`) — Sự khác biệt giữa admission controller 'Validating' và 'Mutating' là gì?
- **#552** (`Senior`) — OPA (Open Policy Agent) sử dụng ngôn ngữ policy nào để định nghĩa các quy tắc admission?
- **#553** (`Senior`) — Kyverno khác OPA Gatekeeper như thế nào trong quản lý policy Kubernetes?
- **#554** (`Senior`) — Kyverno cung cấp tính năng độc đáo nào để tự động hóa việc tạo các tài nguyên bổ sung?
- **#555** (`Senior`) — Chế độ Pod Security Standards nào cho phép audit vi phạm mà không chặn việc tạo pod?
- **#556** (`Senior`) — Mức Restricted của Pod Security Standards yêu cầu drop bắt buộc các Linux capabilities nào?
- **#557** (`Senior`) — Làm thế nào Falco phát hiện rằng một tệp nhạy cảm như /etc/shadow đã được đọc trong một container?
- **#558** (`Senior`) — Best practice nào để loại trừ một số namespace nhất định khỏi Pod Security Standards?
- **#559** (`Senior`) — Chức năng của một ConstraintTemplate trong OPA Gatekeeper là gì?
- **#560** (`Senior`) — Làm thế nào Kyverno có thể xác minh chữ ký của các image container trước khi deploy?
- **#561** (`Senior`) — Mức Restricted của Pod Security Standards yêu cầu profile seccomp nào?
- **#562** (`Senior`) — Làm thế nào để cấu hình Falco gửi cảnh báo đến hệ thống SIEM bên ngoài?
- **#563** (`Senior`) — Mức Baseline áp đặt hạn chế nào lên việc sử dụng hostNetwork?
- **#564** (`Senior`) — Các loại admission controllers khác nhau thực thi theo thứ tự nào trong Kubernetes?
- **#565** (`Senior`) — OPA Gatekeeper xử lý chế độ 'audit' như thế nào để xác định các tài nguyên hiện có không tuân thủ?
- **#566** (`Senior`) — Lợi thế chính của việc sử dụng eBPF thay vì kernel module truyền thống cho Falco là gì?
- **#567** (`Senior`) — Làm thế nào để kết hợp hiệu quả Pod Security Standards với một admission controller bên ngoài như Kyverno?
- **#568** (`Senior`) — Falco sử dụng cơ chế nào để giảm các kết quả dương tính giả trong các cảnh báo runtime?

---

## Câu hỏi & Câu trả lời nhanh

### #545. Ba mức Pod Security Standards được Kubernetes định nghĩa là gì?
**Mức độ:** `Senior`

Kubernetes định nghĩa ba mức Pod Security Standards: Privileged (không hạn chế), Baseline (hạn chế tối thiểu, chặn các hành vi leo thang đặc quyền đã biết như hostNetwork hoặc privileged containers) và Restricted (hạn chế cao, tuân theo các best practice về hardening với runAsNonRoot, seccomp, v.v.). Các mức này cho phép áp dụng bảo mật một cách tiệm tiến dựa trên nhu cầu ứng dụng.

### #546. Làm thế nào để áp dụng mức Baseline của Pod Security Standards cho một namespace bằng kubectl?
**Mức độ:** `Senior`

Sử dụng các label pod-security.kubernetes.io trên namespace cho phép kích hoạt Pod Security Standards. Có ba chế độ: enforce (chặn), warn (cảnh báo) và audit (ghi log). Lệnh kubectl label áp dụng các label này với mức và phiên bản mong muốn.

### #547. Sự khác biệt chính giữa mức Baseline và Restricted của Pod Security Standards là gì?
**Mức độ:** `Senior`

Mức Restricted bắt buộc runAsNonRoot, cấm chạy với quyền root, trong khi Baseline cho phép root nhưng chặn leo thang đặc quyền. Restricted cũng thêm các ràng buộc về capabilities (drop ALL), seccomp (RuntimeDefault) và các volume được phép. Đây là mức được khuyến nghị cho các workload quan trọng.

### #548. Vai trò chính của Falco trong bảo mật runtime Kubernetes là gì?
**Mức độ:** `Senior`

Falco phát hiện các hành vi bất thường và mối đe dọa trong thời gian thực ở cấp độ kernel thông qua eBPF. Nó giám sát các system call (syscalls) để phát hiện các hoạt động đáng ngờ như truy cập tệp nhạy cảm, thực thi shell trong container hoặc các sửa đổi trái phép. Không giống như admission controllers hoạt động khi tạo, Falco giám sát runtime.

### #549. Công nghệ nào cho phép Falco giám sát các sự kiện hệ thống mà không cần sửa đổi kernel Linux?
**Mức độ:** `Senior`

eBPF (Extended Berkeley Packet Filter) cho phép thực thi mã trong kernel Linux một cách an toàn mà không cần kernel modules hoặc sửa đổi. Falco sử dụng eBPF để đo lường các syscall và thu thập sự kiện trong thời gian thực với overhead tối thiểu. Đây là phương pháp hiện đại được khuyến nghị (so với kernel driver kế thừa).

### #550. Falco phát hiện loại sự kiện nào với quy tắc 'Terminal shell in container'?
**Mức độ:** `Senior`

Quy tắc Falco này phát hiện việc thực thi các shell tương tác (bash, sh, zsh) trong các container. Đây là chỉ báo có thể có tổn hại, vì các container production thường không nên có shell tương tác. Falco cảnh báo về các lệnh kubectl exec hoặc docker exec với shell.

### #551. Sự khác biệt giữa admission controller 'Validating' và 'Mutating' là gì?
**Mức độ:** `Senior`

Mutating admission controller sửa đổi tài nguyên trước khi lưu trữ (thêm label, sidecar, giá trị mặc định). Validating kiểm tra tài nguyên theo các quy tắc và có thể từ chối tạo nhưng không bao giờ sửa đổi. Mutating luôn thực thi trước Validating trong chu kỳ admission của Kubernetes.

### #552. OPA (Open Policy Agent) sử dụng ngôn ngữ policy nào để định nghĩa các quy tắc admission?
**Mức độ:** `Senior`

OPA sử dụng Rego, một ngôn ngữ policy khai báo dựa trên logic Datalog. Rego cho phép định nghĩa các quy tắc phức tạp cho ủy quyền và xác thực. Trong Kubernetes, OPA Gatekeeper sử dụng Rego để tạo ConstraintTemplates định nghĩa các policy admission có thể tái sử dụng.

### #553. Kyverno khác OPA Gatekeeper như thế nào trong quản lý policy Kubernetes?
**Mức độ:** `Senior`

Kyverno sử dụng các policy YAML native của Kubernetes thay vì Rego, làm cho việc áp dụng đơn giản hơn cho các nhóm Kubernetes. Kyverno cũng cung cấp các tính năng mutate, generate (tự động tạo tài nguyên) và xác minh image tích hợp sẵn. OPA Gatekeeper linh hoạt hơn nhưng yêu cầu học Rego.

### #554. Kyverno cung cấp tính năng độc đáo nào để tự động hóa việc tạo các tài nguyên bổ sung?
**Mức độ:** `Senior`

Kyverno cung cấp các quy tắc 'generate' tự động tạo các tài nguyên bổ sung. Ví dụ, tự động tạo NetworkPolicy, ResourceQuota hoặc RoleBinding cho mỗi namespace mới. Tính năng này đơn giản hóa quản trị và đảm bảo cấu hình nhất quán mà không cần can thiệp thủ công.

### #555. Chế độ Pod Security Standards nào cho phép audit vi phạm mà không chặn việc tạo pod?
**Mức độ:** `Senior`

Chế độ 'audit' ghi lại các vi phạm trong audit logs của Kubernetes mà không chặn việc tạo pod. Điều này cho phép phân tích tác động tiềm năng của một policy trước khi áp dụng ở chế độ 'enforce'. Các chế độ có sẵn là: enforce (chặn), warn (cảnh báo người dùng) và audit (ghi log).

### #556. Mức Restricted của Pod Security Standards yêu cầu drop bắt buộc các Linux capabilities nào?
**Mức độ:** `Senior`

Mức Restricted yêu cầu drop ALL capabilities qua securityContext.capabilities.drop với ALL. Chỉ NET_BIND_SERVICE có thể được thêm sau đó nếu cần. Điều này tuân theo nguyên tắc đặc quyền tối thiểu bằng cách loại bỏ tất cả capabilities mặc định, giảm đáng kể bề mặt tấn công của các container.

### #557. Làm thế nào Falco phát hiện rằng một tệp nhạy cảm như /etc/shadow đã được đọc trong một container?
**Mức độ:** `Senior`

Falco sử dụng eBPF để chặn các syscall open/openat ở cấp độ kernel. Các quy tắc của nó định nghĩa các mẫu tệp nhạy cảm (như /etc/shadow, /etc/passwd, khóa SSH) và kích hoạt cảnh báo khi các tệp này được truy cập. Falco phân tích toàn bộ ngữ cảnh: tiến trình, người dùng, container và lệnh.

### #558. Best practice nào để loại trừ một số namespace nhất định khỏi Pod Security Standards?
**Mức độ:** `Senior`

Sử dụng trường 'exemptions.namespaces' trong AdmissionConfiguration cho phép loại trừ các namespace hệ thống như kube-system thường yêu cầu đặc quyền cao. Tránh miễn trừ các namespace ứng dụng. Một cách tiếp cận tốt hơn là sử dụng các mức khác nhau (Baseline cho kube-system, Restricted cho ứng dụng) thông qua các label theo namespace.

### #559. Chức năng của một ConstraintTemplate trong OPA Gatekeeper là gì?
**Mức độ:** `Senior`

Một ConstraintTemplate định nghĩa một policy Rego có thể tái sử dụng với các tham số có thể cấu hình. Nó đóng vai trò là template để tạo các Constraints cụ thể. Ví dụ, một template 'RequiredLabels' có thể được khởi tạo với các label bắt buộc khác nhau cho các namespace khác nhau. Điều này cho phép tách logic policy khỏi cấu hình của nó.

### #560. Làm thế nào Kyverno có thể xác minh chữ ký của các image container trước khi deploy?
**Mức độ:** `Senior`

Kyverno cung cấp các quy tắc 'verifyImages' xác minh chữ ký image qua Cosign/Sigstore. Các quy tắc này có thể xác minh rằng các image được ký bởi một khóa công khai cụ thể, đảm bảo tính xác thực và tính toàn vẹn. Đây là một phần của supply chain security và bảo vệ khỏi các image độc hại hoặc bị giả mạo.

### #561. Mức Restricted của Pod Security Standards yêu cầu profile seccomp nào?
**Mức độ:** `Senior`

Mức Restricted yêu cầu profile seccomp RuntimeDefault hoặc Localhost. RuntimeDefault là profile mặc định của container runtime chặn các syscall nguy hiểm. Localhost cho phép sử dụng profile tùy chỉnh. Điều này giảm đáng kể bề mặt tấn công bằng cách hạn chế các syscall có sẵn cho container.

### #562. Làm thế nào để cấu hình Falco gửi cảnh báo đến hệ thống SIEM bên ngoài?
**Mức độ:** `Senior`

Falco có thể gửi cảnh báo qua nhiều phương thức: HTTP webhook (falco.yaml với http_output), gRPC API hoặc file output. Đối với SIEM, phương pháp được khuyến nghị là HTTP webhook đến endpoint SIEM hoặc sử dụng Falcosidekick cung cấp tích hợp native với Slack, Teams, Datadog, Splunk, Elasticsearch, v.v.

### #563. Mức Baseline áp đặt hạn chế nào lên việc sử dụng hostNetwork?
**Mức độ:** `Senior`

Mức Baseline cấm hostNetwork:true vì nó cho phép các pod truy cập mạng của host, bỏ qua NetworkPolicies và lộ ra các dịch vụ nhạy cảm. Baseline cũng chặn hostPID và hostIPC để ngăn leo thang đặc quyền. Chỉ mức Privileged mới cho phép các cấu hình này.

### #564. Các loại admission controllers khác nhau thực thi theo thứ tự nào trong Kubernetes?
**Mức độ:** `Senior`

Thứ tự thực thi là: 1) Mutating admission webhooks (sửa đổi tài nguyên), 2) Schema validation (xác thực theo schema OpenAPI), 3) Validating admission webhooks (kiểm tra quy tắc). Thứ tự này đảm bảo các sửa đổi được áp dụng trước khi xác thực cuối cùng, tránh từ chối các tài nguyên đã được mutate để trở nên tuân thủ.

### #565. OPA Gatekeeper xử lý chế độ 'audit' như thế nào để xác định các tài nguyên hiện có không tuân thủ?
**Mức độ:** `Senior`

OPA Gatekeeper định kỳ kiểm tra các tài nguyên hiện có trong cluster và tạo ra các vi phạm trong các đối tượng Status. Tần suất có thể được cấu hình thông qua --audit-interval. Điều này xác định các tài nguyên được tạo trước khi các policy được kích hoạt hoặc đã trở nên không tuân thủ. Các vi phạm có thể được xem qua kubectl get constraints.

### #566. Lợi thế chính của việc sử dụng eBPF thay vì kernel module truyền thống cho Falco là gì?
**Mức độ:** `Senior`

eBPF chạy trong một sandbox kernel an toàn với xác minh tĩnh, đảm bảo nó không thể làm crash kernel. Các kernel module truyền thống chạy trong chế độ kernel đặc quyền mà không có xác minh. eBPF cũng cho phép tải/dỡ mã động mà không cần khởi động lại, và hoạt động trong các môi trường cloud với kernel bị khóa.

### #567. Làm thế nào để kết hợp hiệu quả Pod Security Standards với một admission controller bên ngoài như Kyverno?
**Mức độ:** `Senior`

Sử dụng Pod Security Standards ở chế độ 'enforce' cho các quy tắc cơ bản (Baseline/Restricted) và Kyverno cho các policy tùy chỉnh nâng cao (quy ước đặt tên, hạn ngạch, tạo tài nguyên). Pod Security Standards cung cấp cơ sở tiêu chuẩn native, Kyverno bổ sung tính linh hoạt. Tránh sự trùng lặp quy tắc để hạn chế độ phức tạp và độ trễ.

### #568. Falco sử dụng cơ chế nào để giảm các kết quả dương tính giả trong các cảnh báo runtime?
**Mức độ:** `Senior`

Falco sử dụng macro và danh sách ngoại lệ trong các quy tắc của nó để lọc các hành vi hợp pháp đã biết. Ví dụ, loại trừ các công cụ quản lý gói (apt, yum) khỏi các cảnh báo sửa đổi binary. Các quy tắc có thể được tùy chỉnh với 'append: true' để thêm các ngoại lệ theo ngữ cảnh mà không sửa đổi các quy tắc upstream.
