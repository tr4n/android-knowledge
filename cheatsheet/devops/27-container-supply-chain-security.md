# 27. Container Supply Chain Security

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#569** (`Senior`) — SBOM (Software Bill of Materials) trong bối cảnh bảo mật container là gì?
- **#570** (`Senior`) — Định dạng tiêu chuẩn nào được CycloneDX sử dụng để biểu diễn SBOM?
- **#571** (`Senior`) — Cosign trong hệ sinh thái Sigstore là gì?
- **#572** (`Senior`) — Đặc điểm chính của tiêu chuẩn OCI (Open Container Initiative) cho image là gì?
- **#573** (`Senior`) — Syft tạo ra gì khi phân tích một image container?
- **#574** (`Senior`) — Trong tình huống nào nên sử dụng Cosign để ký image thay vì chữ ký GPG truyền thống?
- **#575** (`Senior`) — Sự khác biệt chính giữa Syft và Trivy trong việc tạo SBOM là gì?
- **#576** (`Senior`) — Khi nào nên xác minh chữ ký image trong pipeline CI/CD?
- **#577** (`Senior`) — Việc sử dụng Rekor mang lại lợi ích gì trong hệ sinh thái Sigstore?
- **#578** (`Senior`) — Cosign xử lý chữ ký keyless qua OIDC như thế nào?
- **#579** (`Senior`) — Chiến lược nào nên được áp dụng để quét lỗ hổng trong image Docker đa giai đoạn?
- **#580** (`Senior`) — Tại sao điều quan trọng là phải xác minh SBOM ngoài việc quét lỗ hổng?
- **#581** (`Senior`) — Thực hành tốt nhất để lưu trữ chữ ký Cosign trong registry OCI là gì?
- **#582** (`Senior`) — Làm thế nào để tự động hóa việc tạo SBOM trong pipeline GitLab CI/CD?
- **#583** (`Senior`) — Fulcio đóng vai trò gì trong hệ sinh thái Sigstore?
- **#584** (`Senior`) — Làm thế nào để triển khai chính sách bảo mật ngăn chặn việc triển khai các image chưa ký trong Kubernetes?
- **#585** (`Senior`) — Chiến lược nào nên được áp dụng để quản lý secret và credential trong SBOM mà không ảnh hưởng đến bảo mật?
- **#586** (`Senior`) — Làm thế nào để phát hiện một cuộc tấn công supply chain thông qua việc thay thế một image đã ký bằng phiên bản bị xâm phạm?
- **#587** (`Senior`) — Phương pháp keyless của Cosign có hạn chế gì và làm thế nào để giảm thiểu nó?
- **#588** (`Senior`) — Làm thế nào để đảm bảo tính toàn vẹn của chính SBOM để ngăn chặn việc làm giả nó?
- **#589** (`Senior`) — Nên áp dụng chiến lược cache nào để tối ưu hóa hiệu suất xác minh chữ ký trong cụm Kubernetes có tần suất triển khai cao?
- **#590** (`Senior`) — Làm thế nào để kiểm tra và theo dõi các thao tác ký image trong môi trường nhiều nhóm để đảm bảo tính không thể chối bỏ và trách nhiệm giải trình?

---

## Câu hỏi & Câu trả lời nhanh

### #569. SBOM (Software Bill of Materials) trong bối cảnh bảo mật container là gì?
**Mức độ:** `Senior`

SBOM là một bản kiểm kê toàn diện tất cả các thành phần phần mềm có trong một image container, bao gồm các thư viện, dependency và phiên bản của chúng. Nó cho phép xác định nhanh các lỗ hổng đã biết và theo dõi các thành phần có rủi ro trong supply chain. Việc tạo SBOM tự động với các công cụ như Syft hoặc CycloneDX đã trở thành thực hành thiết yếu để duy trì khả năng hiển thị các dependency bắc cầu và đáp ứng các yêu cầu tuân thủ.

### #570. Định dạng tiêu chuẩn nào được CycloneDX sử dụng để biểu diễn SBOM?
**Mức độ:** `Senior`

CycloneDX chủ yếu sử dụng định dạng JSON và XML để biểu diễn SBOM, theo đặc tả OWASP CycloneDX. Các định dạng có cấu trúc này cho phép khả năng tương tác giữa các công cụ bảo mật khác nhau và tạo điều kiện tích hợp vào pipeline CI/CD. Định dạng JSON thường được ưa chuộng vì tính nhẹ và dễ phân tích cú pháp, trong khi XML cung cấp xác thực schema nghiêm ngặt hơn cho các môi trường doanh nghiệp đòi hỏi cao.

### #571. Cosign trong hệ sinh thái Sigstore là gì?
**Mức độ:** `Senior`

Cosign là một công cụ ký và xác minh artifact container được phát triển như một phần của dự án Sigstore. Nó cho phép ký mã hóa các image OCI và xác minh tính xác thực của chúng mà không cần cơ sở hạ tầng PKI phức tạp. Cosign tích hợp dễ dàng vào các workflow CI/CD và hỗ trợ chữ ký keyless thông qua OIDC, đơn giản hóa đáng kể việc quản lý khóa so với các phương pháp truyền thống như GPG.

### #572. Đặc điểm chính của tiêu chuẩn OCI (Open Container Initiative) cho image là gì?
**Mức độ:** `Senior`

Tiêu chuẩn OCI định nghĩa một đặc tả mở và trung lập cho định dạng image container và phân phối của chúng. Nó đảm bảo khả năng tương tác giữa các runtime container khác nhau như Docker, containerd và CRI-O. Tiêu chuẩn hóa này cho phép xây dựng image một lần và chạy chúng trên bất kỳ nền tảng tương thích OCI nào, đồng thời đảm bảo tính di động của các công cụ bảo mật như trình quét lỗ hổng và hệ thống ký.

### #573. Syft tạo ra gì khi phân tích một image container?
**Mức độ:** `Senior`

Syft tạo ra một SBOM chi tiết liệt kê tất cả các package, library và dependency có trong một image container. Được phát triển bởi Anchore, nó hỗ trợ nhiều định dạng đầu ra bao gồm CycloneDX và SPDX, và có thể phân tích các nguồn khác nhau như image Docker, hệ thống tệp và tệp lưu trữ. Khả năng tạo SBOM tự động này rất quan trọng để xác định nhanh các thành phần dễ bị tổn thương và duy trì khả năng truy xuất nguồn gốc của supply chain phần mềm.

### #574. Trong tình huống nào nên sử dụng Cosign để ký image thay vì chữ ký GPG truyền thống?
**Mức độ:** `Senior`

Cosign đặc biệt phù hợp với môi trường cloud-native nơi việc quản lý khóa GPG trở nên phức tạp và xác thực OIDC có sẵn. Chữ ký keyless của Cosign loại bỏ nhu cầu phân phối và lưu trữ khóa riêng, giảm rủi ro xâm phạm. Tích hợp native với registry OCI và tính minh bạch qua Rekor làm cho Cosign trở nên lý tưởng cho các pipeline CI/CD tự động yêu cầu xác minh artifact nhanh chóng và có thể kiểm tra được.

### #575. Sự khác biệt chính giữa Syft và Trivy trong việc tạo SBOM là gì?
**Mức độ:** `Senior`

Syft chuyên biệt độc quyền trong việc tạo SBOM với trọng tâm vào độ chính xác và sự phong phú của metadata được trích xuất, hỗ trợ nhiều định dạng đầu ra. Trivy là một trình quét bảo mật tất cả trong một cũng tạo SBOM nhưng chủ yếu tập trung vào phát hiện lỗ hổng, secret và cấu hình sai. Đối với SBOM chi tiết và toàn diện, Syft thường được ưa chuộng, trong khi Trivy vượt trội trong các workflow yêu cầu cả SBOM và phân tích bảo mật tích hợp.

### #576. Khi nào nên xác minh chữ ký image trong pipeline CI/CD?
**Mức độ:** `Senior`

Việc xác minh chữ ký phải xảy ra trước bất kỳ việc sử dụng image nào, lý tưởng là ngay sau khi pull từ registry và trước khi triển khai vào môi trường production. Thực hành này đảm bảo rằng chỉ những image từ nguồn được ủy quyền và không bị thay đổi mới được triển khai. Xác minh bổ sung ở cấp độ admission controller Kubernetes thông qua các công cụ như Kyverno hoặc Gatekeeper tăng cường bảo mật bằng cách ngăn chặn việc thực thi các image chưa ký hoặc có chữ ký không hợp lệ.

### #577. Việc sử dụng Rekor mang lại lợi ích gì trong hệ sinh thái Sigstore?
**Mức độ:** `Senior`

Rekor cung cấp một registry minh bạch bất biến và công khai ghi lại tất cả các chữ ký artifact theo cách có thể xác minh được. Phương pháp này được lấy cảm hứng từ Certificate Transparency log và cho phép phát hiện các chữ ký gian lận hoặc xâm phạm khóa sau khi xảy ra. Tính bất biến mật mã của Rekor đảm bảo không có chữ ký nào có thể bị xóa hoặc sửa đổi hồi tố, tạo ra một dấu vết kiểm tra hoàn chỉnh cho tất cả các hoạt động ký trong supply chain.

### #578. Cosign xử lý chữ ký keyless qua OIDC như thế nào?
**Mức độ:** `Senior`

Cosign sử dụng xác thực OIDC để tạo các chứng chỉ ký tạm thời mà không cần quản lý khóa riêng vĩnh viễn. Danh tính của người ký được xác minh thông qua nhà cung cấp OIDC như Google, GitHub hoặc Azure AD, sau đó Fulcio cấp một chứng chỉ ngắn hạn. Chứng chỉ này được sử dụng để ký artifact, và chữ ký được ghi lại trong Rekor để xác minh sau này. Phương pháp này loại bỏ các rủi ro liên quan đến việc lưu trữ và luân chuyển khóa riêng dài hạn.

### #579. Chiến lược nào nên được áp dụng để quét lỗ hổng trong image Docker đa giai đoạn?
**Mức độ:** `Senior`

Chỉ quét image cuối cùng được tạo ra bởi giai đoạn cuối là chiến lược được khuyến nghị vì đây là image sẽ được triển khai vào production. Các giai đoạn trung gian thường chứa các công cụ build không có trong artifact cuối cùng và tạo ra các kết quả dương tính giả không cần thiết. Tuy nhiên, quét các image cơ sở từ các giai đoạn ban đầu có thể hữu ích để phát hiện các lỗ hổng có thể khai thác trong giai đoạn build, đặc biệt trong các môi trường CI/CD chia sẻ nơi kẻ tấn công có thể xâm phạm quá trình biên dịch.

### #580. Tại sao điều quan trọng là phải xác minh SBOM ngoài việc quét lỗ hổng?
**Mức độ:** `Senior`

SBOM cung cấp khả năng hiển thị đầy đủ về tất cả các thành phần có trong một image, bao gồm cả những thành phần hiện không có lỗ hổng đã biết. Sự minh bạch này cho phép phản ứng nhanh chóng khi CVE mới được công bố và xác định các thành phần có thể bị giới hạn về giấy phép hoặc tuân thủ. Việc quét lỗ hổng là tại thời điểm trong khi SBOM cung cấp một kho lưu trữ vĩnh viễn cho phép giám sát supply chain liên tục và phản ứng chủ động trước các mối đe dọa mới nổi.

### #581. Thực hành tốt nhất để lưu trữ chữ ký Cosign trong registry OCI là gì?
**Mức độ:** `Senior`

Cosign tự động lưu trữ chữ ký dưới dạng artifact OCI riêng biệt trong cùng registry với image, sử dụng tag dẫn xuất dựa trên digest SHA256 của image đã ký. Phương pháp này đảm bảo tính nguyên tử giữa image và chữ ký của nó, tạo điều kiện thuận lợi cho việc phân phối và sao chép, và tránh nhu cầu cơ sở hạ tầng lưu trữ riêng biệt. Chữ ký đi theo image trong các thao tác sao chép hoặc thăng tiến giữa các môi trường, đơn giản hóa đáng kể việc quản lý vòng đời của các artifact đã ký.

### #582. Làm thế nào để tự động hóa việc tạo SBOM trong pipeline GitLab CI/CD?
**Mức độ:** `Senior`

Tích hợp Syft như một bước pipeline sau khi build image cho phép tạo SBOM tự động. Lệnh Syft có thể phân tích image trực tiếp từ registry hoặc daemon Docker cục bộ, sau đó lưu trữ kết quả dưới dạng artifact của job GitLab. Khuyến nghị xuất bản SBOM vào registry OCI cùng với image hoặc lưu trữ nó trong một hệ thống quản lý artifact để đảm bảo tính khả dụng trong các cuộc kiểm tra bảo mật và tạo điều kiện thuận lợi cho việc tích hợp với các công cụ quản trị supply chain.

### #583. Fulcio đóng vai trò gì trong hệ sinh thái Sigstore?
**Mức độ:** `Senior`

Fulcio là một cơ quan cấp chứng chỉ phát hành các chứng chỉ ký mã ngắn hạn dựa trên xác thực OIDC. Các chứng chỉ tạm thời này cho phép ký artifact mà không cần quản lý khóa riêng dài hạn, giảm đáng kể các rủi ro xâm phạm. Fulcio xác minh danh tính của người yêu cầu thông qua nhà cung cấp OIDC đáng tin cậy, sau đó phát hành chứng chỉ chỉ có hiệu lực trong vài phút. Phương pháp tạm thời này kết hợp với việc đăng ký Rekor đảm bảo không thể chối bỏ và khả năng truy xuất nguồn gốc mà không có những nhược điểm của PKI truyền thống.

### #584. Làm thế nào để triển khai chính sách bảo mật ngăn chặn việc triển khai các image chưa ký trong Kubernetes?
**Mức độ:** `Senior`

Sử dụng một admission controller như Kyverno hoặc Gatekeeper cho phép định nghĩa các policy xác minh sự hiện diện và tính hợp lệ của chữ ký Cosign trước khi cho phép tạo pod. Các controller này chặn các request admission ở cấp Kubernetes API Server và tự động từ chối bất kỳ việc triển khai nào của image chưa ký hoặc image có chữ ký không thể xác minh được. Phương pháp này đảm bảo việc thực thi nhất quán chính sách bảo mật ở cấp cluster, bất kể phương thức triển khai được sử dụng.

### #585. Chiến lược nào nên được áp dụng để quản lý secret và credential trong SBOM mà không ảnh hưởng đến bảo mật?
**Mức độ:** `Senior`

SBOM không bao giờ nên chứa secret hoặc credential vì chúng thường được chia sẻ công khai hoặc được lưu trữ trong các hệ thống quản lý artifact. Thực hành tốt nhất là loại trừ rõ ràng thông tin nhạy cảm trong quá trình tạo với các công cụ như Syft bằng cách cấu hình các bộ lọc thích hợp. Metadata của thành phần nên giới hạn ở tên, phiên bản và giấy phép mà không bao gồm chi tiết xác thực. Đối với các môi trường yêu cầu theo dõi nguồn dependency riêng tư, sử dụng các định danh ẩn danh hoặc tham chiếu gián tiếp thay vì URL đầy đủ chứa token.

### #586. Làm thế nào để phát hiện một cuộc tấn công supply chain thông qua việc thay thế một image đã ký bằng phiên bản bị xâm phạm?
**Mức độ:** `Senior`

Việc xác minh có hệ thống digest SHA256 của image ngoài chữ ký cho phép phát hiện bất kỳ sự thay thế độc hại nào. Chữ ký Cosign được liên kết bằng mật mã với digest chính xác của image, vì vậy ngay cả khi kẻ tấn công sử dụng lại cùng một tag, digest sẽ khác và xác minh chữ ký sẽ thất bại. Việc sử dụng admission controller được cấu hình để xác thực cả chữ ký và digest đã biết đảm bảo rằng không có image nào bị sửa đổi có thể được triển khai, ngay cả khi nó có cùng tên và tag như một phiên bản hợp pháp đã được ký trước đó.

### #587. Phương pháp keyless của Cosign có hạn chế gì và làm thế nào để giảm thiểu nó?
**Mức độ:** `Senior`

Sự phụ thuộc vào hạ tầng Sigstore công cộng và kết nối internet tạo nên hạn chế chính của phương pháp keyless. Nếu Fulcio hoặc Rekor không khả dụng, sẽ không thể tạo chữ ký mới hoặc xác minh chữ ký hiện có mà không có quyền truy cập vào transparency registry. Để giảm thiểu rủi ro này, có thể triển khai một instance Sigstore riêng cho các môi trường quan trọng hoặc kết hợp phương pháp keyless với chữ ký truyền thống dựa trên khóa để đảm bảo khả năng phục hồi trong trường hợp dịch vụ công cộng gặp sự cố.

### #588. Làm thế nào để đảm bảo tính toàn vẹn của chính SBOM để ngăn chặn việc làm giả nó?
**Mức độ:** `Senior`

Việc ký mã hóa SBOM bằng Cosign theo cách tương tự như image container đảm bảo tính xác thực và toàn vẹn của nó. SBOM có thể được lưu trữ dưới dạng OCI artifact đính kèm với image và được ký độc lập, tạo ra một chuỗi tin cậy có thể xác minh. Trong quá trình xác minh, việc xác thực cả chữ ký image và chữ ký SBOM liên quan đảm bảo không có cái nào bị sửa đổi. Phương pháp này cũng cho phép kiểm tra hồi cứu các thành phần có trong image được triển khai trong production với đảm bảo mã hóa về việc không bị giả mạo.

### #589. Nên áp dụng chiến lược cache nào để tối ưu hóa hiệu suất xác minh chữ ký trong cụm Kubernetes có tần suất triển khai cao?
**Mức độ:** `Senior`

Việc triển khai cache cục bộ của kết quả xác minh dựa trên digest của image giúp tránh các cuộc gọi lặp lại đến Rekor và các dịch vụ xác minh. Một DaemonSet caching proxy hoặc sử dụng policies Kyverno với cache tích hợp có thể giảm đáng kể độ trễ admission. Tuy nhiên, điều quan trọng là xác định TTL cache phù hợp để phát hiện nhanh các thu hồi chữ ký hoặc xâm phạm. TTL từ 5 đến 15 phút cung cấp sự cân bằng tốt giữa hiệu suất và bảo mật cho hầu hết các môi trường production.

### #590. Làm thế nào để kiểm tra và theo dõi các thao tác ký image trong môi trường nhiều nhóm để đảm bảo tính không thể chối bỏ và trách nhiệm giải trình?
**Mức độ:** `Senior`

Việc tận dụng các mục Rekor tự động ghi lại mỗi chữ ký với danh tính OIDC của người ký và dấu thời gian mã hóa cung cấp một audit trail bất biến và có thể xác minh được. Việc kết hợp các log này với giải pháp SIEM hoặc hệ thống tập trung log cho phép tương quan chữ ký với các sự kiện CI/CD và xác định các bất thường. Để truy xuất nguồn gốc đầy đủ, việc tích hợp webhook pipeline với hệ thống ticketing liên kết mỗi chữ ký với một thay đổi đã được phê duyệt đảm bảo trách nhiệm giải trình của tổ chức và tạo điều kiện thuận lợi cho các cuộc điều tra sau sự cố.
