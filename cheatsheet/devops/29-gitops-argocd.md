# 29. GitOps & ArgoCD

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#615** (`Senior`) — Nguyên tắc cơ bản của GitOps là gì?
- **#616** (`Senior`) — Kiến trúc chính của ArgoCD là gì?
- **#617** (`Senior`) — Sự khác biệt giữa ArgoCD Application và ApplicationSet là gì?
- **#618** (`Senior`) — Trạng thái OutOfSync trong ArgoCD có nghĩa là gì?
- **#619** (`Senior`) — Sự khác biệt giữa Continuous Delivery (CD) và Continuous Deployment trong bối cảnh GitOps là gì?
- **#620** (`Senior`) — Lợi thế chính của mô hình pull-based của ArgoCD so với mô hình push-based truyền thống là gì?
- **#621** (`Senior`) — ArgoCD phát hiện các thay đổi trong Git như thế nào?
- **#622** (`Senior`) — Vai trò của Repo Server trong kiến trúc ArgoCD là gì?
- **#623** (`Senior`) — Tùy chọn syncPolicy.automated.prune trong ArgoCD có nghĩa là gì?
- **#624** (`Senior`) — Tùy chọn syncPolicy.automated.selfHeal trong ArgoCD có nghĩa là gì?
- **#625** (`Senior`) — Sự khác biệt giữa chiến lược đồng bộ RollingSync và AllAtOnce trong ApplicationSet là gì?
- **#626** (`Senior`) — Làm thế nào để thực hiện rollback trong ArgoCD?
- **#627** (`Senior`) — Sự khác biệt giữa các giai đoạn PreSync, Sync và PostSync trong ArgoCD là gì?
- **#628** (`Senior`) — Sự khác biệt giữa Application source.path và source.chart trong ArgoCD là gì?
- **#629** (`Senior`) — Phương pháp tốt nhất để quản lý secret trong workflow GitOps với ArgoCD là gì?
- **#630** (`Senior`) — Làm thế nào để chẩn đoán vấn đề đồng bộ khi ArgoCD hiển thị ComparisonError?
- **#631** (`Senior`) — Trạng thái Degraded trong ArgoCD có nghĩa là gì và làm thế nào để giải quyết?
- **#632** (`Senior`) — ArgoCD xử lý Custom Resource Definitions (CRDs) trong quá trình đồng bộ như thế nào?
- **#633** (`Senior`) — Sự khác biệt giữa mẫu App of Apps và ApplicationSet để quản lý nhiều ứng dụng là gì?
- **#634** (`Senior`) — ArgoCD xử lý triển khai đa cluster như thế nào?
- **#635** (`Senior`) — Cách tiếp cận tốt nhất để triển khai progressive deployment (canary, blue-green) với ArgoCD là gì?
- **#636** (`Senior`) — Làm thế nào để debug một Application ArgoCD bị kẹt ở trạng thái Progressing hơn 5 phút?

---

## Câu hỏi & Câu trả lời nhanh

### #615. Nguyên tắc cơ bản của GitOps là gì?
**Mức độ:** `Senior`

Nguyên tắc cơ bản của GitOps là sử dụng Git làm nguồn sự thật duy nhất (single source of truth) cho hạ tầng và ứng dụng. Mọi thay đổi hạ tầng đều thông qua các commit Git, mang lại khả năng kiểm toán, quản lý phiên bản và rollback dễ dàng. Các công cụ GitOps như ArgoCD tự động đồng bộ hóa trạng thái cluster với trạng thái được khai báo trong Git.

### #616. Kiến trúc chính của ArgoCD là gì?
**Mức độ:** `Senior`

ArgoCD sử dụng kiến trúc pull-based với nhiều thành phần: Application Controller (đồng bộ trạng thái), Repo Server (lấy manifest từ Git), API Server (cung cấp REST API) và Redis (caching). Kiến trúc pull này cho phép cluster lấy thay đổi từ Git thay vì nhận push deployment từ CI/CD, cải thiện bảo mật và độ tin cậy.

### #617. Sự khác biệt giữa ArgoCD Application và ApplicationSet là gì?
**Mức độ:** `Senior`

Một ArgoCD Application triển khai một ứng dụng đến một cluster và namespace cụ thể. Một ApplicationSet tự động tạo nhiều Application từ template, lý tưởng để quản lý nhiều môi trường (dev, staging, prod) hoặc nhiều cluster với cùng cấu hình cơ sở. ApplicationSet sử dụng các generator (Git, List, Cluster, Matrix) để tạo Application động.

### #618. Trạng thái OutOfSync trong ArgoCD có nghĩa là gì?
**Mức độ:** `Senior`

Trạng thái OutOfSync có nghĩa là trạng thái thực tế của các tài nguyên trong cluster Kubernetes không khớp với trạng thái mong muốn được định nghĩa trong Git. Điều này có thể xảy ra nếu ai đó sửa đổi tài nguyên cluster theo cách thủ công, nếu Git được cập nhật mà không đồng bộ, hoặc nếu đồng bộ tự động bị tắt. ArgoCD phát hiện những khác biệt này bằng cách so sánh manifest Git với trạng thái cluster.

### #619. Sự khác biệt giữa Continuous Delivery (CD) và Continuous Deployment trong bối cảnh GitOps là gì?
**Mức độ:** `Senior`

Continuous Delivery có nghĩa là các thay đổi được tự động chuẩn bị cho production nhưng yêu cầu phê duyệt thủ công trước khi triển khai (sync thủ công trong ArgoCD). Continuous Deployment có nghĩa là các thay đổi đã được xác thực trong Git được tự động triển khai vào production mà không cần can thiệp của con người (syncPolicy automated). Trong GitOps, sự khác biệt này được cấu hình thông qua sync policies của ArgoCD.

### #620. Lợi thế chính của mô hình pull-based của ArgoCD so với mô hình push-based truyền thống là gì?
**Mức độ:** `Senior`

Mô hình pull-based cải thiện bảo mật bằng cách tránh phơi bày credential Kubernetes cho CI/CD. Cluster lấy thay đổi từ Git, loại bỏ nhu cầu cấp quyền truy cập kubectl cho các pipeline. Ngoài ra, nó tập trung logic triển khai trong cluster và cho phép tự động reconciliation liên tục trong trường hợp drift giữa Git và cluster.

### #621. ArgoCD phát hiện các thay đổi trong Git như thế nào?
**Mức độ:** `Senior`

ArgoCD sử dụng hai cơ chế để phát hiện thay đổi: polling định kỳ (mặc định mỗi 3 phút) và webhook tùy chọn. Polling thường xuyên tự động kiểm tra các commit mới trong Git. Webhook cho phép đồng bộ gần như tức thì bằng cách thông báo cho ArgoCD khi có Git push. Sự kết hợp của cả hai đảm bảo phát hiện đáng tin cậy ngay cả khi webhook thất bại.

### #622. Vai trò của Repo Server trong kiến trúc ArgoCD là gì?
**Mức độ:** `Senior`

Repo Server chịu trách nhiệm lấy và render các manifest Kubernetes từ các repository Git. Nó clone repo, thực thi các công cụ templating (Helm, Kustomize, Jsonnet) và tạo các manifest cuối cùng sẽ được so sánh với trạng thái cluster. Nó cache kết quả để cải thiện hiệu suất và giảm số lần gọi Git.

### #623. Tùy chọn syncPolicy.automated.prune trong ArgoCD có nghĩa là gì?
**Mức độ:** `Senior`

Tùy chọn prune cho phép ArgoCD tự động xóa các tài nguyên Kubernetes không còn tồn tại trong Git. Không có prune, nếu một Deployment bị xóa khỏi repo Git, nó vẫn sẽ tồn tại trong cluster. Khi bật prune, ArgoCD phát hiện các tài nguyên mồ côi này và xóa chúng để giữ trạng thái cluster luôn khớp chặt chẽ với Git.

### #624. Tùy chọn syncPolicy.automated.selfHeal trong ArgoCD có nghĩa là gì?
**Mức độ:** `Senior`

Tùy chọn selfHeal buộc ArgoCD tự động đồng bộ lại nếu ai đó sửa đổi tài nguyên trong cluster theo cách thủ công (kubectl edit, kubectl patch). Không có selfHeal, ArgoCD phát hiện drift nhưng chờ đồng bộ thủ công. Với selfHeal, ArgoCD tự động khôi phục trạng thái được định nghĩa trong Git, ngăn các sửa đổi thủ công trái phép tồn tại.

### #625. Sự khác biệt giữa chiến lược đồng bộ RollingSync và AllAtOnce trong ApplicationSet là gì?
**Mức độ:** `Senior`

RollingSync đồng bộ các ứng dụng theo từng bước được xác định (dev rồi staging rồi prod), chờ mỗi nhóm trở nên healthy trước khi tiếp tục. AllAtOnce đồng bộ tất cả ứng dụng đồng thời mà không cần chờ. RollingSync giảm rủi ro bằng cách phát hiện vấn đề ở các môi trường đầu tiên trước khi tiếp tục, trong khi AllAtOnce nhanh hơn nhưng có nguy cơ phá vỡ tất cả môi trường đồng thời.

### #626. Làm thế nào để thực hiện rollback trong ArgoCD?
**Mức độ:** `Senior`

Rollback trong ArgoCD được thực hiện bằng cách sửa đổi Git để quay lại commit trước đó (git revert hoặc thay đổi targetRevision trong Application). ArgoCD phát hiện thay đổi Git và đồng bộ cluster về trạng thái cũ. Ngoài ra, bạn có thể sử dụng lịch sử UI của ArgoCD để chọn một phiên bản trước và đồng bộ lại. Cách tiếp cận GitOps này đảm bảo Git vẫn là nguồn sự thật ngay cả cho rollback.

### #627. Sự khác biệt giữa các giai đoạn PreSync, Sync và PostSync trong ArgoCD là gì?
**Mức độ:** `Senior`

PreSync thực thi các tài nguyên (Jobs, Hooks) trước khi đồng bộ chính, hữu ích cho việc migration database hoặc xác thực sơ bộ. Sync áp dụng các tài nguyên chính của ứng dụng (Deployments, Services). PostSync thực thi các tài nguyên sau khi đồng bộ, lý tưởng cho smoke test, thông báo hoặc dọn dẹp. Các hook này cho phép điều phối các triển khai phức tạp với phụ thuộc thời gian.

### #628. Sự khác biệt giữa Application source.path và source.chart trong ArgoCD là gì?
**Mức độ:** `Senior`

source.path trỏ đến một thư mục trong repository Git chứa các manifest Kubernetes (YAML thô, Kustomize, Jsonnet). source.chart trỏ đến một Helm chart trong Helm repository (ChartMuseum, Harbor, Artifact Hub). path được dùng cho các triển khai GitOps thuần với manifest được quản lý phiên bản trong Git, trong khi chart lấy chart từ các registry Helm bên ngoài.

### #629. Phương pháp tốt nhất để quản lý secret trong workflow GitOps với ArgoCD là gì?
**Mức độ:** `Senior`

Secret không bao giờ được lưu trữ dưới dạng văn bản thuần trong Git. Các phương pháp tốt nhất bao gồm sử dụng Sealed Secrets (mã hóa bất đối xứng), External Secrets Operator (lấy từ Vault, AWS Secrets Manager), hoặc SOPS (mã hóa với KMS). Các công cụ này cho phép lưu trữ secret đã mã hóa trong Git đồng thời tự động giải mã chúng trong cluster, tuân thủ các nguyên tắc GitOps mà không làm tổn hại đến bảo mật.

### #630. Làm thế nào để chẩn đoán vấn đề đồng bộ khi ArgoCD hiển thị ComparisonError?
**Mức độ:** `Senior`

ComparisonError cho biết ArgoCD không thể so sánh trạng thái Git với cluster, thường do lỗi templating (Helm values không hợp lệ, cú pháp Kustomize sai), thiếu CRD, hoặc lỗi trong manifest YAML. Để chẩn đoán: kiểm tra log Repo Server, kiểm tra rendering cục bộ (helm template, kustomize build), xác thực cú pháp YAML, và đảm bảo các CRD cần thiết được cài đặt.

### #631. Trạng thái Degraded trong ArgoCD có nghĩa là gì và làm thế nào để giải quyết?
**Mức độ:** `Senior`

Degraded có nghĩa là tài nguyên đã được đồng bộ nhưng không ở trạng thái healthy (Pod ở CrashLoopBackOff, Deployment không có replica khả dụng, Service không có endpoint). Để giải quyết: kiểm tra log Pod bằng kubectl logs, kiểm tra sự kiện bằng kubectl describe, xác minh health check (liveness/readiness probe), và sửa lỗi ứng dụng hoặc cấu hình. Trạng thái Degraded không phải vấn đề đồng bộ mà là vấn đề sức khỏe ứng dụng.

### #632. ArgoCD xử lý Custom Resource Definitions (CRDs) trong quá trình đồng bộ như thế nào?
**Mức độ:** `Senior`

ArgoCD áp dụng CRD trước trong quá trình đồng bộ nhờ cơ chế sync waves và phases. Theo mặc định, CRD có ưu tiên cao hơn Custom Resources. Để đảm bảo thứ tự, sử dụng annotation argocd.argoproj.io/sync-wave với giá trị âm cho CRD (ví dụ: -1) và giá trị dương cho CR. Điều này tránh lỗi "no matches for kind" khi triển khai ứng dụng với CRD tùy chỉnh.

### #633. Sự khác biệt giữa mẫu App of Apps và ApplicationSet để quản lý nhiều ứng dụng là gì?
**Mức độ:** `Senior`

App of Apps sử dụng một Application ArgoCD cha triển khai các Application con khác qua manifest YAML tĩnh trong Git. ApplicationSet sử dụng các generator động (Git, List, Cluster) để tự động tạo Application mà không cần viết từng manifest. ApplicationSet có khả năng mở rộng và dễ bảo trì hơn để quản lý hàng chục môi trường hoặc cluster, trong khi App of Apps cung cấp khả năng kiểm soát rõ ràng hơn nhưng cần nhiều YAML thủ công hơn.

### #634. ArgoCD xử lý triển khai đa cluster như thế nào?
**Mức độ:** `Senior`

ArgoCD hỗ trợ đa cluster bằng cách đăng ký nhiều cluster qua argocd cluster add. Một instance ArgoCD trung tâm có thể triển khai đến nhiều cluster từ xa bằng cách lưu trữ kubeconfig của chúng một cách an toàn. Sử dụng ApplicationSet với generator Cluster cho phép tự động triển khai cùng một ứng dụng trên tất cả cluster đã đăng ký. Cách tiếp cận này tập trung hóa quản lý GitOps trong khi triển khai đến hạ tầng phân tán.

### #635. Cách tiếp cận tốt nhất để triển khai progressive deployment (canary, blue-green) với ArgoCD là gì?
**Mức độ:** `Senior`

ArgoCD tập trung vào đồng bộ GitOps, không phải các chiến lược triển khai nâng cao. Đối với canary/blue-green, tích hợp Argo Rollouts (Rollout CRD thay vì Deployment) để xử lý phân chia traffic dần dần. ArgoCD đồng bộ manifest Rollout từ Git, Argo Rollouts kiểm soát điều phối triển khai với promotion tự động hoặc thủ công. Ngoài ra, sử dụng Flagger với Istio/Linkerd cho progressive delivery.

### #636. Làm thế nào để debug một Application ArgoCD bị kẹt ở trạng thái Progressing hơn 5 phút?
**Mức độ:** `Senior`

Progressing bị kẹt cho biết đồng bộ đã bắt đầu nhưng không hoàn thành. Nguyên nhân phổ biến: Pod ở ImagePullBackOff (image không tồn tại), replica không bao giờ ready (probe thất bại), Job không hoàn thành, hoặc hook PreSync/PostSync bị kẹt. Để debug: kubectl get pods để xem trạng thái, kubectl describe pods cho event, kubectl logs cho lỗi ứng dụng, và kiểm tra sync hook trong ArgoCD UI.
