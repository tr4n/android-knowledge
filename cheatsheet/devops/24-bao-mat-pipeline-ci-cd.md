# 24. Bảo mật Pipeline CI/CD

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#505** (`Mid-level`) — OIDC (OpenID Connect) là gì trong bối cảnh pipeline CI/CD?
- **#506** (`Mid-level`) — Ưu điểm chính của External Secrets Operator trong Kubernetes là gì?
- **#507** (`Mid-level`) — Nguyên tắc least privilege có nghĩa là gì trong bối cảnh pipeline CI/CD?
- **#508** (`Mid-level`) — SBOM (Software Bill of Materials) là gì?
- **#509** (`Mid-level`) — Tại sao nên dùng HashiCorp Vault thay vì biến môi trường để lưu trữ secret?
- **#510** (`Mid-level`) — Token claim trong JWT OIDC được GitHub Actions sử dụng là gì?
- **#511** (`Mid-level`) — Tại sao dùng OIDC thay vì secret tĩnh để xác thực tới AWS từ GitHub Actions?
- **#512** (`Mid-level`) — Làm thế nào để cấu hình External Secrets Operator để lấy secret từ AWS Secrets Manager?
- **#513** (`Mid-level`) — Đâu là thực tiễn tốt nhất để quản lý quyền của một service account Kubernetes được pipeline sử dụng?
- **#514** (`Mid-level`) — Công cụ nào cho phép quét image Docker tự động để phát hiện lỗ hổng trong các phụ thuộc?
- **#515** (`Mid-level`) — Tại sao dùng secret xoay vòng thay vì secret tĩnh trong pipeline CI/CD?
- **#516** (`Mid-level`) — Làm thế nào để ngăn pipeline GitHub Actions chạy từ pull request của một fork độc hại?
- **#517** (`Mid-level`) — Sự khác biệt giữa GitHub Secrets và GitHub Variables trong workflow Actions là gì?
- **#518** (`Mid-level`) — Làm thế nào để phát hiện secret bị commit vô tình trong repository Git?
- **#519** (`Mid-level`) — Đâu là rủi ro khi cấp quyền write trên contents cho workflow GitHub Actions?
- **#520** (`Mid-level`) — SLSA (Supply-chain Levels for Software Artifacts) là gì?
- **#521** (`Mid-level`) — Sự khác biệt giữa SLSA Level 2 và SLSA Level 3 là gì?
- **#522** (`Mid-level`) — Làm thế nào để tạo một attestation provenance SLSA trong pipeline GitHub Actions?
- **#523** (`Mid-level`) — Đâu là rủi ro của một cuộc tấn công kiểu dependency confusion trong pipeline CI/CD?
- **#524** (`Mid-level`) — Tại sao nên quét các dependency npm bằng npm audit hoặc Snyk trong pipeline CI/CD?

---

## Câu hỏi & Câu trả lời nhanh

### #505. OIDC (OpenID Connect) là gì trong bối cảnh pipeline CI/CD?
**Mức độ:** `Mid-level`

OIDC là một giao thức xác thực cho phép các pipeline CI/CD xác thực với các nhà cung cấp cloud mà không cần dùng secret tĩnh. Thay vì lưu trữ credential dài hạn, pipeline trao đổi một JWT token đã ký để lấy credential tạm thời. Cách tiếp cận này loại bỏ rủi ro liên quan đến việc lưu trữ và xoay vòng secret, đồng thời mang lại khả năng truy vết tốt hơn nhờ các claim của token xác định chính xác workflow và repository.

### #506. Ưu điểm chính của External Secrets Operator trong Kubernetes là gì?
**Mức độ:** `Mid-level`

External Secrets Operator tự động đồng bộ secret từ các trình quản lý bên ngoài (Vault, AWS Secrets Manager, Azure Key Vault) sang Secrets gốc của Kubernetes. Cách tiếp cận này tập trung quản lý secret trong một hệ thống chuyên dụng đồng thời cho phép ứng dụng sử dụng secret theo cách chuẩn. Nó cũng giúp xoay vòng secret tự động và tránh lưu trữ credential nhạy cảm trực tiếp trong manifest Kubernetes hoặc repository Git.

### #507. Nguyên tắc least privilege có nghĩa là gì trong bối cảnh pipeline CI/CD?
**Mức độ:** `Mid-level`

Nguyên tắc least privilege là cấp cho pipeline chỉ những quyền thực sự cần thiết để hoàn thành nhiệm vụ. Ví dụ, một pipeline build chỉ nên có quyền đọc mã nguồn, trong khi một pipeline deployment chỉ truy cập tài nguyên trong môi trường đích. Cách tiếp cận này giới hạn thiệt hại khi pipeline bị xâm phạm và giảm bề mặt tấn công tổng thể của hạ tầng.

### #508. SBOM (Software Bill of Materials) là gì?
**Mức độ:** `Mid-level`

SBOM là một bản kiểm kê đầy đủ tất cả các thành phần phần mềm được sử dụng trong một ứng dụng, bao gồm các phụ thuộc trực tiếp và truyền dẫn cùng với phiên bản của chúng. Nó cho phép truy vết nhanh các lỗ hổng đã biết ảnh hưởng đến ứng dụng và tạo điều kiện cho việc ứng phó sự cố bảo mật. Trong các pipeline CI/CD, tự động tạo SBOM cho mỗi lần build cải thiện tính minh bạch của supply chain và cho phép kiểm tra chính xác những gì được triển khai vào production.

### #509. Tại sao nên dùng HashiCorp Vault thay vì biến môi trường để lưu trữ secret?
**Mức độ:** `Mid-level`

Vault cung cấp mã hóa secret khi lưu trữ, kiểm soát truy cập chi tiết dựa trên policy, audit trail đầy đủ của mọi lượt truy cập và xoay vòng credential tự động. Biến môi trường hiển thị dưới dạng văn bản thuần trong các tiến trình và log, khó kiểm tra và không hỗ trợ xoay vòng một cách bản địa. Vault cũng cho phép tạo ra credential động với thời gian tồn tại hạn chế, giảm đáng kể cửa sổ khai thác khi bị xâm phạm.

### #510. Token claim trong JWT OIDC được GitHub Actions sử dụng là gì?
**Mức độ:** `Mid-level`

Claim là các thuộc tính được mã hóa trong JWT token xác định bối cảnh thực thi workflow. Chúng đặc biệt bao gồm repository, branch, môi trường đích và SHA của commit. Các nhà cung cấp cloud sử dụng các claim này trong trust policy để cho phép hoặc từ chối truy cập tài nguyên. Ví dụ, một policy có thể chỉ giới hạn quyền truy cập cho workflow từ một branch main cụ thể, ngăn kẻ tấn công xâm phạm hạ tầng qua một pull request độc hại.

### #511. Tại sao dùng OIDC thay vì secret tĩnh để xác thực tới AWS từ GitHub Actions?
**Mức độ:** `Mid-level`

OIDC loại bỏ nhu cầu lưu trữ AWS Access Keys dài hạn trong GitHub Secrets. Credential được tạo qua OIDC là tạm thời và tự động bị thu hồi sau khi hết hạn, giảm rủi ro khi bị rò rỉ. Thêm vào đó, các trust policy IAM dựa trên claim của token cho phép giới hạn chính xác workflow nào có thể đảm nhận role nào, cung cấp độ chi tiết không thể có với secret tĩnh. Điều này cũng loại bỏ gánh nặng vận hành của việc xoay vòng credential thủ công.

### #512. Làm thế nào để cấu hình External Secrets Operator để lấy secret từ AWS Secrets Manager?
**Mức độ:** `Mid-level`

Cần tạo hai tài nguyên Kubernetes: một SecretStore xác định kết nối tới AWS Secrets Manager với credential hoặc IAM role để xác thực, và một ExternalSecret tham chiếu đến store này và chỉ định secret AWS nào cần lấy. Sau đó, operator tự động đồng bộ secret vào một Secret Kubernetes gốc mà các pod có thể sử dụng. Kiến trúc này tách biệt cấu hình kết nối nhà cung cấp khỏi định nghĩa các secret cần lấy, cho phép sử dụng lại cùng một SecretStore cho nhiều ExternalSecrets.

### #513. Đâu là thực tiễn tốt nhất để quản lý quyền của một service account Kubernetes được pipeline sử dụng?
**Mức độ:** `Mid-level`

Tạo một Role hoặc ClusterRole chuyên dụng chỉ với các verb và resource cần thiết cho pipeline, sau đó gắn role này vào service account thông qua RoleBinding hoặc ClusterRoleBinding. Ví dụ, pipeline deployment có thể có create và update trên Deployments, nhưng không có delete cũng như không truy cập Secrets. Tránh sử dụng các service account mặc định hoặc cấp quyền cluster-admin sẽ cấp quyền truy cập đầy đủ vào cluster. Cách tiếp cận này tuân theo nguyên tắc least privilege và hạn chế thiệt hại khi bị xâm phạm.

### #514. Công cụ nào cho phép quét image Docker tự động để phát hiện lỗ hổng trong các phụ thuộc?
**Mức độ:** `Mid-level`

Trivy là một scanner lỗ hổng mã nguồn mở được sử dụng rộng rãi, phân tích image Docker để phát hiện CVE trong các package OS và phụ thuộc ứng dụng. Có thể dễ dàng tích hợp vào pipeline CI/CD để tự động chặn việc triển khai image dễ bị tấn công. Grype là một lựa chọn thay thế phổ biến, trong khi Snyk và Aqua Security cung cấp các giải pháp thương mại với các tính năng tiên tiến. Tích hợp các công cụ này vào pipeline cho phép phát hiện lỗ hổng trước khi vào production.

### #515. Tại sao dùng secret xoay vòng thay vì secret tĩnh trong pipeline CI/CD?
**Mức độ:** `Mid-level`

Việc xoay vòng secret thường xuyên giảm cửa sổ khai thác khi bị xâm phạm. Nếu một secret vô tình bị lộ trong log hoặc commit, nó sẽ tự động bị vô hiệu hóa trong lần xoay vòng tiếp theo. Các hệ thống như Vault cho phép tự động hóa xoay vòng này và tạo credential động với thời gian tồn tại ngắn. Cách tiếp cận này đặc biệt quan trọng đối với các secret truy cập database hoặc API quan trọng, nơi rò rỉ kéo dài có thể làm tổn hại nghiêm trọng đến bảo mật.

### #516. Làm thế nào để ngăn pipeline GitHub Actions chạy từ pull request của một fork độc hại?
**Mức độ:** `Mid-level`

Sử dụng trigger pull_request_target một cách thận trọng và cấu hình các môi trường được bảo vệ yêu cầu phê duyệt thủ công cho PR bên ngoài. Trigger pull_request_target thực thi workflow trong bối cảnh branch cơ sở với quyền truy cập secret, điều này nguy hiểm nếu mã PR không được xác minh. Cách tiếp cận tốt hơn là sử dụng pull_request cho fork và hạn chế truy cập secret nhạy cảm chỉ cho các workflow được kích hoạt từ branch của repository chính qua các điều kiện if trên github.event.pull_request.head.repo.full_name.

### #517. Sự khác biệt giữa GitHub Secrets và GitHub Variables trong workflow Actions là gì?
**Mức độ:** `Mid-level`

Secret được mã hóa và ẩn trong log, được thiết kế để lưu trữ các credential nhạy cảm như API token hoặc mật khẩu. Chúng không bao giờ được hiển thị dưới dạng văn bản thuần trong log hoặc output. Variable là các giá trị cấu hình không nhạy cảm được lưu trữ dưới dạng văn bản thuần và hiển thị trong log, như tên môi trường hoặc tham số build. Sử dụng Variable cho dữ liệu không nhạy cảm cải thiện khả năng đọc log và dễ debug, trong khi Secret nên dành cho credential cần được bảo vệ.

### #518. Làm thế nào để phát hiện secret bị commit vô tình trong repository Git?
**Mức độ:** `Mid-level`

Sử dụng các công cụ như GitLeaks, TruffleHog hoặc Gitleaks trong các pre-commit hook hoặc pipeline CI/CD để quét lịch sử Git và phát hiện các pattern của secret. Các công cụ này sử dụng biểu thức chính quy để xác định khóa API, token, mật khẩu và các credential khác. Việc quét không chỉ commit mới mà còn cả lịch sử đầy đủ là rất quan trọng, vì một secret được commit dù chỉ trong thời gian ngắn vẫn còn trong lịch sử Git. Khi phát hiện, secret bị xâm phạm phải được thu hồi ngay lập tức và sử dụng git-filter-repo để dọn dẹp lịch sử.

### #519. Đâu là rủi ro khi cấp quyền write trên contents cho workflow GitHub Actions?
**Mức độ:** `Mid-level`

Một workflow với quyền write trên contents có thể sửa đổi mã repository, tạo commit, push branch và có thể tiêm mã độc. Nếu workflow được kích hoạt bởi một sự kiện do kẻ tấn công kiểm soát như một issue hoặc pull request bên ngoài, điều này có thể cho phép xâm phạm repository. Thực hành tốt nhất là sử dụng read-only theo mặc định và chỉ cấp write cho các workflow release hoặc deployment thực sự cần, bảo vệ chúng bằng môi trường yêu cầu phê duyệt thủ công.

### #520. SLSA (Supply-chain Levels for Software Artifacts) là gì?
**Mức độ:** `Mid-level`

SLSA là một framework bảo mật supply chain xác định bốn cấp độ trưởng thành để đảm bảo tính toàn vẹn của các artifact phần mềm từ mã nguồn đến triển khai. Nó thiết lập các yêu cầu về nguồn gốc build, sự cô lập của môi trường build và khả năng không bị làm giả của metadata. Ví dụ, SLSA Level 3 yêu cầu build có thể tái tạo trên các runner cô lập với việc tạo ra các attestation nguồn gốc bằng mật mã. Framework này giúp ngăn các cuộc tấn công supply chain như SolarWinds bằng cách đảm bảo một artifact thực sự đến từ mã nguồn hợp pháp.

### #521. Sự khác biệt giữa SLSA Level 2 và SLSA Level 3 là gì?
**Mức độ:** `Mid-level`

SLSA Level 2 yêu cầu provenance đã ký được tạo tự động bởi dịch vụ build, nhưng build có thể chạy trên runner dùng chung hoặc do người dùng kiểm soát. SLSA Level 3 yêu cầu build trên các runner cô lập tạm thời không thể kiểm soát bởi người dùng, đảm bảo rằng kẻ tấn công không thể thao túng môi trường build. Level 3 cung cấp bảo vệ chống lại sự xâm phạm chính cơ sở hạ tầng build, không chỉ mã nguồn. GitHub Actions với runner được host có thể đạt Level 3 nếu được cấu hình đúng.

### #522. Làm thế nào để tạo một attestation provenance SLSA trong pipeline GitHub Actions?
**Mức độ:** `Mid-level`

Sử dụng action chính thức slsa-framework/slsa-github-generator để tự động tạo một attestation provenance ở định dạng in-toto bao gồm SHA của commit, metadata workflow và môi trường build. Attestation này được ký bằng mật mã và có thể được xác minh sau đó để chứng minh rằng artifact thực sự đến từ mã nguồn và workflow hợp pháp. Attestation thường được lưu trong artifact registry cùng với image hoặc binary, cho phép người dùng xác minh tính toàn vẹn trước khi triển khai.

### #523. Đâu là rủi ro của một cuộc tấn công kiểu dependency confusion trong pipeline CI/CD?
**Mức độ:** `Mid-level`

Một cuộc tấn công dependency confusion khai thác mức ưu tiên giải quyết package để cài đặt một phụ thuộc độc hại từ registry công cộng thay vì package nội bộ hợp pháp. Kẻ tấn công xuất bản một package có cùng tên với package riêng tư của công ty nhưng với số phiên bản cao hơn trên npm hoặc PyPI. Nếu pipeline không được cấu hình để ưu tiên registry riêng tư, nó sẽ cài đặt package độc hại có thể rò rỉ secret hoặc xâm phạm build. Cách giảm thiểu là cấu hình rõ ràng các registry và sử dụng scope cho các package nội bộ.

### #524. Tại sao nên quét các dependency npm bằng npm audit hoặc Snyk trong pipeline CI/CD?
**Mức độ:** `Mid-level`

Các công cụ này phát hiện các lỗ hổng đã biết trong các dependency npm bằng cách so sánh các package đã cài đặt với cơ sở dữ liệu CVE. Việc tích hợp quét này vào pipeline cho phép tự động chặn deployment của code chứa các lỗ hổng nghiêm trọng trước khi đưa lên production. npm audit miễn phí nhưng chỉ giới hạn ở các lỗ hổng đã biết, trong khi Snyk cung cấp các tính năng nâng cao như phát hiện malware, đề xuất fix tự động và giám sát liên tục. Thực hành này là thiết yếu vì phần lớn các lỗ hổng ứng dụng đến từ các dependency của bên thứ ba.
