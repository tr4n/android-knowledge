# 30. Progressive Delivery

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#637** (`Senior`) — Progressive Delivery trong bối cảnh DevOps là gì?
- **#638** (`Senior`) — Canary deployment là gì?
- **#639** (`Senior`) — Blue-green deployment là gì?
- **#640** (`Senior`) — Argo Rollouts là gì?
- **#641** (`Senior`) — Flagger là gì?
- **#642** (`Senior`) — Sự khác biệt chính giữa canary deployment và blue-green deployment là gì?
- **#643** (`Senior`) — Lợi thế chính của việc sử dụng Argo Rollouts thay vì Deployments gốc của Kubernetes là gì?
- **#644** (`Senior`) — Traffic splitting trong bối cảnh Progressive Delivery là gì?
- **#645** (`Senior`) — Số liệu đóng vai trò gì trong các deployment tiến triển tự động?
- **#646** (`Senior`) — Trong Argo Rollouts, một AnalysisTemplate đại diện cho điều gì?
- **#647** (`Senior`) — Khi nào nên dùng blue-green deployment thay vì canary?
- **#648** (`Senior`) — Flagger phát hiện rằng một canary deployment cần được rollback bằng cách nào?
- **#649** (`Senior`) — Sự khác biệt giữa Argo Rollouts và Flagger trong traffic management là gì?
- **#650** (`Senior`) — Automated rollback có nghĩa là gì trong bối cảnh Progressive Delivery?
- **#651** (`Senior`) — Làm thế nào để tích hợp Progressive Delivery với GitOps (ArgoCD)?
- **#652** (`Senior`) — Vai trò của Istio VirtualService trong một canary deployment với Argo Rollouts là gì?
- **#653** (`Senior`) — Lợi ích của việc kết hợp Progressive Delivery với khả năng quan sát (Prometheus, Grafana) là gì?
- **#654** (`Senior`) — Làm thế nào để quản lý các deployment Progressive Delivery trong môi trường Kubernetes multi-cluster?
- **#655** (`Senior`) — Những chỉ số nào là quan trọng nhất cần theo dõi trong một canary deployment?
- **#656** (`Senior`) — Những thách thức chính khi áp dụng Progressive Delivery trong một tổ chức là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #637. Progressive Delivery trong bối cảnh DevOps là gì?
**Mức độ:** `Senior`

Progressive Delivery là một phương pháp triển khai cho phép phát hành dần dần các phiên bản ứng dụng mới bằng cách kiểm soát chặt chẽ mức độ tiếp xúc lưu lượng. Khác với triển khai truyền thống nơi toàn bộ lưu lượng chuyển đổi ngay lập tức, Progressive Delivery sử dụng các chiến lược như canary hoặc blue-green để dần dần phơi bày phiên bản mới. Điều này giảm rủi ro bằng cách cho phép xác thực dần dần, rollback nhanh và phân tích metric trước khi rollout hoàn chỉnh.

### #638. Canary deployment là gì?
**Mức độ:** `Senior`

Canary deployment là một chiến lược triển khai trong đó phiên bản mới được hiển thị trước tiên cho một tỷ lệ nhỏ người dùng (5-10%) trước khi được triển khai dần dần đến toàn bộ lưu lượng. Thuật ngữ này bắt nguồn từ những con chim hoàng yến được sử dụng trong các hầm mỏ để phát hiện khí độc. Cách tiếp cận này cho phép xác thực phiên bản mới trong production với rủi ro hạn chế, phân tích metric (lỗi, độ trễ) và rollback nhanh chóng nếu phát hiện sự cố.

### #639. Blue-green deployment là gì?
**Mức độ:** `Senior`

Blue-green deployment là một chiến lược trong đó hai môi trường giống hệt nhau (blue và green) được duy trì song song. Phiên bản mới được triển khai lên môi trường không hoạt động trong khi môi trường đang hoạt động tiếp tục phục vụ lưu lượng, sau đó lưu lượng chuyển ngay sang môi trường mới. Cách tiếp cận này cho phép rollback ngay lập tức bằng cách chuyển hướng lưu lượng về môi trường cũ nếu xảy ra sự cố, nhưng đòi hỏi gấp đôi tài nguyên.

### #640. Argo Rollouts là gì?
**Mức độ:** `Senior`

Argo Rollouts là một controller Kubernetes cung cấp các chiến lược triển khai nâng cao (canary, blue-green) với phân tích metric tự động và rollback thông minh. Khác với Deployment Kubernetes native chỉ hỗ trợ rolling updates cơ bản, Argo Rollouts cho phép kiểm soát traffic splitting chi tiết, tích hợp phân tích Prometheus/Datadog để xác thực tự động, và tự động rollback nếu vượt ngưỡng metric. Nó tích hợp với các service mesh (Istio, Linkerd) và ingress controller.

### #641. Flagger là gì?
**Mức độ:** `Senior`

Flagger là một operator Kubernetes tự động hóa các triển khai dần dần bằng cách sử dụng service mesh (Istio, Linkerd, App Mesh) hoặc ingress controller (NGINX, Contour). Nó tự động xử lý traffic shifting, phân tích metric thông qua Prometheus và rollback nếu vượt ngưỡng đã định nghĩa. Flagger hỗ trợ canary, A/B testing và blue-green deployments, với tích hợp webhook native (Slack, Teams) để thông báo. Khác với Argo Rollouts, Flagger yêu cầu một service mesh hoặc ingress controller để quản lý lưu lượng.

### #642. Sự khác biệt chính giữa canary deployment và blue-green deployment là gì?
**Mức độ:** `Senior`

Sự khác biệt chính nằm ở chiến lược chuyển đổi traffic. Canary deployment dần dần đưa phiên bản mới đến một tỷ lệ người dùng tăng dần (5%, 25%, 50%, 100%) với việc xác thực số liệu giữa mỗi bước, trong khi blue-green chuyển ngay lập tức 100% traffic sang phiên bản mới sau khi triển khai hoàn tất. Canary giảm rủi ro bằng cách giới hạn tác động ban đầu nhưng cần nhiều thời gian hơn, blue-green cho phép rollback ngay lập tức nhưng đưa tất cả người dùng tiếp xúc cùng lúc. Canary được khuyến nghị cho các ứng dụng quan trọng, blue-green cho rollback nhanh.

### #643. Lợi thế chính của việc sử dụng Argo Rollouts thay vì Deployments gốc của Kubernetes là gì?
**Mức độ:** `Senior`

Lợi thế chính là khả năng triển khai các chiến lược deployment nâng cao (canary, blue-green) với phân tích số liệu tự động và rollback thông minh. Deployments gốc chỉ hỗ trợ rolling update cơ bản mà không có kiểm soát traffic chi tiết hay xác thực số liệu. Argo Rollouts cho phép định nghĩa các bước tiến trình (10%, 25%, 50%), tích hợp Prometheus/Datadog để tự động phân tích số liệu (tỷ lệ lỗi, độ trễ) và tự động rollback nếu vượt ngưỡng. Điều này giảm đáng kể rủi ro deployment trong môi trường production.

### #644. Traffic splitting trong bối cảnh Progressive Delivery là gì?
**Mức độ:** `Senior`

Traffic splitting là khả năng phân phối traffic mạng giữa nhiều phiên bản của một ứng dụng theo các tỷ lệ đã định nghĩa. Ví dụ, gửi 10% traffic đến phiên bản mới (canary) và 90% đến phiên bản cũ (stable) cho phép xác thực dần phiên bản mới với tác động hạn chế. Traffic splitting có thể được triển khai qua service mesh (Istio VirtualService, Linkerd TrafficSplit), ingress controller (NGINX weighted routing) hoặc load balancer trên cloud. Nó cho phép xác thực trong điều kiện thực tế, phân tích so sánh số liệu và giảm rủi ro deployment.

### #645. Số liệu đóng vai trò gì trong các deployment tiến triển tự động?
**Mức độ:** `Senior`

Số liệu cho phép tự động xác thực tình trạng của phiên bản mới ở mỗi bước của deployment tiến triển và kích hoạt rollback tự động nếu vượt ngưỡng. Các số liệu chính như tỷ lệ lỗi HTTP 5xx, độ trễ p99, tỷ lệ thành công của request hoặc các số liệu nghiệp vụ tùy chỉnh được phân tích theo thời gian thực. Argo Rollouts và Flagger tích hợp với Prometheus, Datadog, New Relic để so sánh số liệu giữa phiên bản canary và stable. Nếu canary làm suy giảm số liệu vượt ngưỡng đã định nghĩa, rollback tự động ngay lập tức. Điều này loại bỏ nhu cầu xác thực thủ công và giảm MTTR.

### #646. Trong Argo Rollouts, một AnalysisTemplate đại diện cho điều gì?
**Mức độ:** `Senior`

AnalysisTemplate là một resource Kubernetes có thể tái sử dụng, định nghĩa cách phân tích số liệu trong quá trình deployment tiến triển. Nó chỉ định các truy vấn Prometheus/Datadog cần thực thi, các ngưỡng thành công/thất bại và tần suất đánh giá. Ví dụ, xác minh rằng tỷ lệ lỗi HTTP 5xx duy trì dưới 1% trong 5 phút. AnalysisTemplate có thể được tham chiếu bởi nhiều Rollouts để chuẩn hóa các tiêu chí xác thực. Chúng hỗ trợ nhiều provider (Prometheus, Datadog, New Relic, Wavefront, Kayenta) và cho phép xác thực số liệu phức tạp với các điều kiện AND/OR.

### #647. Khi nào nên dùng blue-green deployment thay vì canary?
**Mức độ:** `Senior`

Sử dụng blue-green khi rollback ngay lập tức và toàn diện là ưu tiên, hoặc khi không thể kiểm thử dần dần (ví dụ: thay đổi schema database không tương thích giữa các phiên bản, migration dữ liệu). Blue-green phù hợp với các ứng dụng chịu được việc chuyển đổi tức thì và có nhu cầu cao về rollback nhanh khi xảy ra sự cố. Canary tốt hơn cho các ứng dụng quan trọng cần xác thực dần dần với phân tích metric, giảm rủi ro tác động lớn, hoặc khi tài nguyên hạn chế (blue-green cần gấp đôi công suất). Blue-green được khuyến nghị nếu yêu cầu zero downtime tuyệt đối và có ngân sách hạ tầng.

### #648. Flagger phát hiện rằng một canary deployment cần được rollback bằng cách nào?
**Mức độ:** `Senior`

Flagger tự động phân tích các metric Prometheus được định nghĩa trong resource Canary (ví dụ: tỷ lệ lỗi HTTP 5xx, độ trễ p99) ở mỗi bước traffic shifting. Nếu metric của canary làm xấu các ngưỡng đã định nghĩa (thresholdRange) so với baseline ổn định, hoặc nếu số lần check thất bại liên tiếp vượt threshold, Flagger kích hoạt rollback tự động. Flagger cũng hỗ trợ webhook để xác thực bên ngoài (acceptance test, smoke test) và có thể rollback nếu webhook trả về lỗi. Các metric được so sánh giữa canary và primary để phát hiện hồi quy tương đối, không phải tuyệt đối.

### #649. Sự khác biệt giữa Argo Rollouts và Flagger trong traffic management là gì?
**Mức độ:** `Senior`

Argo Rollouts tích hợp trực tiếp traffic management thông qua plugin cho service mesh (Istio, Linkerd, SMI) và ingress controller (NGINX, ALB, Traefik) mà không bắt buộc phụ thuộc bên ngoài. Nó cũng có thể dùng Service Kubernetes gốc với replica có trọng số. Flagger bắt buộc cần một service mesh hoặc ingress controller để quản lý traffic splitting, vì nó hoạt động như một orchestrator trên các thành phần này. Argo Rollouts cung cấp nhiều linh hoạt và kiểm soát trực tiếp hơn, Flagger đơn giản hóa cấu hình nhưng thêm phụ thuộc kiến trúc. Lựa chọn phụ thuộc vào stack hiện có và sở thích của nhóm.

### #650. Automated rollback có nghĩa là gì trong bối cảnh Progressive Delivery?
**Mức độ:** `Senior`

Automated rollback có nghĩa là hệ thống tự động phát hiện sự suy giảm của phiên bản mới thông qua phân tích metric và tự động quay về phiên bản ổn định mà không cần can thiệp của con người. Ví dụ, nếu tỷ lệ lỗi HTTP 5xx của canary vượt 1% trong 2 phút liên tiếp, Argo Rollouts hoặc Flagger sẽ tự động rollback bằng cách giảm lưu lượng canary về 0% và khôi phục 100% lưu lượng về stable. Điều này giảm MTTR (Mean Time To Recovery) từ vài phút/giờ xuống vài giây, loại bỏ nhu cầu trực on-call phản ứng của con người, và giới hạn blast radius của các sự cố production.

### #651. Làm thế nào để tích hợp Progressive Delivery với GitOps (ArgoCD)?
**Mức độ:** `Senior`

ArgoCD quản lý việc đồng bộ khai báo các manifest Kubernetes từ Git, trong khi Argo Rollouts quản lý các chiến lược triển khai dần dần. ArgoCD phát hiện thay đổi trong Git (image tag mới trong Rollout), đồng bộ cluster với manifest, sau đó Argo Rollouts tiếp quản để quản lý tiến trình canary, phân tích metric và rollback. Cả hai công cụ phối hợp: ArgoCD đảm bảo GitOps (Git là source of truth), Argo Rollouts đảm bảo Progressive Delivery (chiến lược nâng cao). Cài đặt Argo Rollouts qua ArgoCD Application, định nghĩa các resource Rollout trong Git, và sync của ArgoCD kích hoạt tiến trình tự động của Argo Rollouts. Flagger cũng có thể tích hợp với FluxCD theo cách tương tự.

### #652. Vai trò của Istio VirtualService trong một canary deployment với Argo Rollouts là gì?
**Mức độ:** `Senior`

Istio VirtualService định nghĩa các quy tắc routing L7 (HTTP/gRPC) để phân phối lưu lượng giữa các phiên bản canary và stable theo các trọng số có thể cấu hình. Argo Rollouts tự động sửa đổi trọng số của VirtualService ở mỗi bước canary (ví dụ: 90/10, 75/25, 50/50) mà không cần can thiệp thủ công. VirtualService cho phép traffic splitting ở cấp độ ứng dụng (headers, URI, phương thức HTTP) thay vì chỉ load balancing L4 đơn giản. Argo Rollouts cũng quản lý DestinationRule để định nghĩa subsets (canary và stable). Sự tích hợp này cho phép kiểm soát lưu lượng chi tiết với các khả năng nâng cao của Istio (retry, timeout, circuit breaking) kết hợp với Progressive Delivery của Argo Rollouts.

### #653. Lợi ích của việc kết hợp Progressive Delivery với khả năng quan sát (Prometheus, Grafana) là gì?
**Mức độ:** `Senior`

Khả năng quan sát cho phép xác thực tự động và khách quan các deployment tăng dần bằng cách so sánh các chỉ số giữa phiên bản canary và stable theo thời gian thực. Prometheus thu thập các chỉ số chính (tỷ lệ lỗi, độ trễ p99, throughput), Argo Rollouts/Flagger tự động phân tích các chỉ số này thông qua PromQL queries để quyết định tiến triển hay rollback. Grafana trực quan hóa sự so sánh canary và stable bằng các dashboard chuyên dụng, cảnh báo tự động nếu phát hiện suy giảm. Điều này loại bỏ việc xác thực thủ công chủ quan, giảm MTTR thông qua rollback tự động dựa trên dữ liệu, và cho phép các deployment an toàn 24/7 mà không cần giám sát liên tục của con người. Nếu không có khả năng quan sát, Progressive Delivery mất 80% giá trị của nó (không có rollback tự động).

### #654. Làm thế nào để quản lý các deployment Progressive Delivery trong môi trường Kubernetes multi-cluster?
**Mức độ:** `Senior`

Trong môi trường multi-cluster, sử dụng ArgoCD ApplicationSet để triển khai Rollouts đến nhiều cluster cùng lúc từ một repo Git duy nhất, với Argo Rollouts được cài đặt trong mỗi cluster để quản lý canary cục bộ. Cách tiếp cận được khuyến nghị: triển khai canary tăng dần theo từng cluster (staging cluster trước, sau đó các production cluster lần lượt) thay vì đồng thời. Để đồng bộ multi-cluster, sử dụng ArgoCD cluster secrets và Rollout resources với traffic management cục bộ (Istio multi-cluster mesh hoặc ingress theo từng cluster). Flagger cũng hỗ trợ multi-cluster thông qua Flux multi-tenancy. Thách thức: quản lý chỉ số xuyên cluster (Prometheus federation), traffic splitting toàn cục (service mesh multi-cluster), tính nhất quán phiên bản.

### #655. Những chỉ số nào là quan trọng nhất cần theo dõi trong một canary deployment?
**Mức độ:** `Senior`

Các chỉ số quan trọng bao gồm tỷ lệ lỗi HTTP (5xx, 4xx), độ trễ (p50, p95, p99), throughput (requests per second) và các chỉ số nghiệp vụ tùy chỉnh (tỷ lệ chuyển đổi, payment success rate). So sánh các chỉ số này giữa canary và stable để phát hiện các hồi quy tương đối, không phải tuyệt đối. Ví dụ: nếu độ trễ p99 của canary là 500ms so với 200ms của stable, hãy rollback ngay cả khi 500ms là chấp nhận được khi xét riêng. Cũng phân tích mức sử dụng CPU/bộ nhớ để phát hiện resource leaks và các chỉ số bão hòa (queue depth, connection pool). Tránh các vanity metrics (total requests) không phản ánh vấn đề chất lượng. Xác định SLIs rõ ràng trước khi triển khai, sử dụng PromQL queries trong AnalysisTemplate để tự động hóa.

### #656. Những thách thức chính khi áp dụng Progressive Delivery trong một tổ chức là gì?
**Mức độ:** `Senior`

Các thách thức bao gồm: độ phức tạp kỹ thuật ban đầu (cài đặt Argo Rollouts/Flagger, tích hợp service mesh/ingress, cấu hình chỉ số Prometheus), thay đổi văn hóa (tin tưởng vào rollback tự động so với xác thực thủ công), định nghĩa đúng SLIs và ngưỡng chỉ số (quá nghiêm ngặt sẽ chặn các deployment, quá lỏng lẻo sẽ bỏ sót vấn đề), đầu tư vào khả năng quan sát (Prometheus, dashboard Grafana, alerting), đào tạo đội DevOps, quản lý chi phí hạ tầng bổ sung (canary cần thêm pod tạm thời), di chuyển các ứng dụng legacy chưa được trang bị công cụ đo, và phối hợp với các đội bảo mật/compliance. Khuyến nghị: bắt đầu nhỏ với ứng dụng không quan trọng, lặp lại điều chỉnh ngưỡng chỉ số, ghi tài liệu runbook sự cố, đo lường cải thiện MTTR để biện minh cho việc áp dụng rộng rãi.
