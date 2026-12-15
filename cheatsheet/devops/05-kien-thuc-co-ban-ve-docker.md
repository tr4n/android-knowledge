# 05. Kiến thức cơ bản về Docker

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 24 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#85** (`Junior`) — Sự khác biệt chính giữa một container Docker và một máy ảo là gì?
- **#86** (`Junior`) — Image Docker là gì?
- **#87** (`Junior`) — Lệnh Dockerfile nào định nghĩa image cơ sở?
- **#88** (`Junior`) — Sự khác biệt giữa CMD và ENTRYPOINT trong Dockerfile là gì?
- **#89** (`Junior`) — Lệnh Dockerfile nào sao chép tệp từ host vào image?
- **#90** (`Junior`) — Multi-stage build trong Docker là gì?
- **#91** (`Junior`) — Lệnh nào tạo một image Docker từ một Dockerfile?
- **#92** (`Junior`) — Volume Docker là gì và tại sao nên dùng nó?
- **#93** (`Junior`) — Sự khác biệt giữa volume và bind mount là gì?
- **#94** (`Junior`) — Sử dụng network Docker nào để cho phép nhiều container giao tiếp với nhau?
- **#95** (`Junior`) — Lệnh nào hiển thị log của một container đang chạy?
- **#96** (`Junior`) — docker-compose là gì và được dùng để làm gì?
- **#97** (`Junior`) — Trong docker-compose, làm thế nào để chỉ định rằng một service phụ thuộc vào một service khác?
- **#98** (`Junior`) — Lệnh nào đẩy một image Docker lên một registry từ xa?
- **#99** (`Junior`) — Amazon ECR (Elastic Container Registry) là gì?
- **#100** (`Junior`) — Làm thế nào để giới hạn bộ nhớ mà một container Docker có thể sử dụng?
- **#101** (`Junior`) — Lệnh Dockerfile nào thực thi các lệnh trong quá trình build image?
- **#102** (`Junior`) — Lệnh nào xóa tất cả các container đã dừng?
- **#103** (`Junior`) — Healthcheck trong Docker là gì và tại sao nên dùng nó?
- **#104** (`Junior`) — Làm thế nào để debug một container bị crash ngay khi khởi động?
- **#105** (`Junior`) — Đâu là phương pháp tốt nhất để quản lý secret trong Docker?
- **#106** (`Junior`) — Tệp .dockerignore có công dụng gì?
- **#107** (`Junior`) — Làm thế nào để chia sẻ một volume giữa nhiều container trong docker-compose?
- **#108** (`Junior`) — Google Container Registry (GCR) là gì và đặc điểm của nó là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #85. Sự khác biệt chính giữa một container Docker và một máy ảo là gì?
**Mức độ:** `Junior`

Một container chia sẻ kernel của hệ điều hành host và chỉ cô lập các tiến trình, trong khi một máy ảo bao gồm một OS đầy đủ với kernel riêng. Do đó, container nhẹ hơn nhiều (vài MB so với vài GB) và khởi động trong vài giây thay vì vài phút. Sự khác biệt về kiến trúc này khiến container lý tưởng cho việc triển khai nhanh và khả năng mở rộng theo chiều ngang.

### #86. Image Docker là gì?
**Mức độ:** `Junior`

Một image Docker là một template bất biến, chỉ đọc, chứa mọi thứ cần thiết để chạy một ứng dụng: mã nguồn, runtime, thư viện, biến môi trường và tệp cấu hình. Image được tạo thành từ các layer xếp chồng, mỗi layer đại diện cho một thay đổi của filesystem. Kiến trúc phân lớp này cho phép tái sử dụng và chia sẻ image hiệu quả giữa các container.

### #87. Lệnh Dockerfile nào định nghĩa image cơ sở?
**Mức độ:** `Junior`

Lệnh FROM định nghĩa image cơ sở để xây dựng từ đó. Nó phải là lệnh đầu tiên (sau ARG tùy chọn) trong Dockerfile. Ví dụ, FROM node:18-alpine sử dụng image Node.js 18 dựa trên Alpine Linux. Việc chọn một image cơ sở phù hợp (kích thước, bảo mật, khả năng tương thích) là rất quan trọng để tối ưu hóa build và giảm lỗ hổng.

### #88. Sự khác biệt giữa CMD và ENTRYPOINT trong Dockerfile là gì?
**Mức độ:** `Junior`

ENTRYPOINT định nghĩa tệp thực thi chính luôn được chạy (không dễ thay thế), trong khi CMD cung cấp các đối số mặc định có thể ghi đè khi khởi chạy container. Kết hợp ENTRYPOINT và CMD cho phép tạo các image linh hoạt: ENTRYPOINT cố định lệnh cơ sở, CMD cung cấp các tùy chọn mặc định. Ví dụ, ENTRYPOINT ["nginx"] với CMD ["-g", "daemon off;"] chạy nginx theo mặc định nhưng cho phép thay đổi các đối số.

### #89. Lệnh Dockerfile nào sao chép tệp từ host vào image?
**Mức độ:** `Junior`

Hai lệnh cho phép sao chép tệp: COPY và ADD. COPY được khuyến nghị cho hầu hết các trường hợp vì nó chỉ đơn giản sao chép các tệp/thư mục cục bộ vào image. ADD cung cấp các tính năng bổ sung (tự động giải nén tar, tải xuống URL) nhưng không được khuyến khích trừ khi các tính năng này thực sự cần thiết. Ưu tiên COPY giúp cải thiện khả năng đọc và tránh các hành vi không mong muốn.

### #90. Multi-stage build trong Docker là gì?
**Mức độ:** `Junior`

Multi-stage build sử dụng nhiều lệnh FROM trong một Dockerfile duy nhất để tạo các build trung gian và chỉ giữ lại các artifact cần thiết trong image cuối cùng. Điều này giảm đáng kể kích thước image bằng cách loại bỏ các công cụ build (trình biên dịch, phụ thuộc phát triển). Ví dụ, biên dịch một ứng dụng Go trong stage đầu tiên với golang:1.21, sau đó chỉ sao chép binary vào stage cuối cùng scratch hoặc alpine.

### #91. Lệnh nào tạo một image Docker từ một Dockerfile?
**Mức độ:** `Junior`

Lệnh docker build xây dựng một image từ một Dockerfile. Cú pháp điển hình là docker build -t name:tag . trong đó -t chỉ định tên và tag của image, và . cho biết build context (thư mục hiện tại). Build context chứa tất cả các tệp mà Dockerfile có thể truy cập qua COPY/ADD. Tối ưu hóa context bằng .dockerignore giúp giảm thời gian build.

### #92. Volume Docker là gì và tại sao nên dùng nó?
**Mức độ:** `Junior`

Một volume Docker là một cơ chế lưu trữ dữ liệu bền vững do Docker quản lý, độc lập với vòng đời của container. Không giống filesystem của container (tạm thời và bị hủy khi xóa), volume vẫn tồn tại ngay cả sau khi container bị xóa. Chúng mang lại hiệu suất tốt hơn bind mount, có thể di chuyển giữa các host và tạo điều kiện sao lưu. Volume rất cần thiết cho cơ sở dữ liệu, log và bất kỳ kho lưu trữ nào cần tồn tại qua các lần khởi động lại.

### #93. Sự khác biệt giữa volume và bind mount là gì?
**Mức độ:** `Junior`

Một volume được Docker quản lý trong thư mục chuyên biệt của nó (/var/lib/docker/volumes/) và mang lại sự cô lập, tính di động và hiệu năng tốt hơn. Một bind mount gắn trực tiếp một đường dẫn của host vào container, cung cấp quyền truy cập tức thì nhưng phụ thuộc vào cấu trúc filesystem của host. Volume được khuyến nghị cho production (cô lập tốt hơn, sao lưu dễ dàng hơn), trong khi bind mount tiện lợi trong quá trình phát triển để đồng bộ mã nguồn theo thời gian thực.

### #94. Sử dụng network Docker nào để cho phép nhiều container giao tiếp với nhau?
**Mức độ:** `Junior`

Network bridge (network mặc định) cho phép các container trên cùng một host giao tiếp thông qua tên container của chúng làm DNS. Để có sự cô lập và service discovery tốt hơn, nên tạo một user-defined bridge network (docker network create): các container có thể tự động phân giải lẫn nhau theo tên, và sự cô lập network tốt hơn so với bridge mặc định. Network overlay được dùng để giao tiếp giữa các container trên các host Docker Swarm khác nhau.

### #95. Lệnh nào hiển thị log của một container đang chạy?
**Mức độ:** `Junior`

Lệnh docker logs <container> hiển thị log stdout/stderr của container. Tùy chọn -f (follow) cho phép theo dõi log theo thời gian thực như tail -f. Tùy chọn --tail N giới hạn hiển thị ở N dòng cuối cùng. Log rất cần thiết để debug các vấn đề khởi động, lỗi ứng dụng và giám sát hành vi của container. Đối với môi trường production, nên tập trung log bằng một hệ thống bên ngoài (ELK, Loki).

### #96. docker-compose là gì và được dùng để làm gì?
**Mức độ:** `Junior`

docker-compose là một công cụ để định nghĩa và điều phối các ứng dụng đa container thông qua một file YAML (docker-compose.yml). Nó cho phép mô tả các service, network, volume, biến môi trường và các phụ thuộc giữa các service. Một lệnh duy nhất (docker-compose up) khởi động toàn bộ ứng dụng. docker-compose đơn giản hóa việc phát triển cục bộ bằng cách tránh chạy thủ công nhiều lệnh docker run với vô số tham số của chúng. Nó tự động quản lý network và phân giải DNS giữa các service.

### #97. Trong docker-compose, làm thế nào để chỉ định rằng một service phụ thuộc vào một service khác?
**Mức độ:** `Junior`

Chỉ thị depends_on cho phép định nghĩa các phụ thuộc giữa các service, kiểm soát thứ tự khởi động. Ví dụ, một ứng dụng web có thể phụ thuộc vào một database. Lưu ý: depends_on chỉ chờ container khởi động, chứ không chờ service thực sự sẵn sàng. Để chờ một service sẵn sàng chấp nhận kết nối, hãy dùng healthcheck hoặc script wait-for-it. depends_on rất cần thiết để tránh lỗi kết nối khi khởi động.

### #98. Lệnh nào đẩy một image Docker lên một registry từ xa?
**Mức độ:** `Junior`

Lệnh docker push <image:tag> gửi một image đến một registry từ xa (Docker Hub, ECR, GCR, ACR, Harbor). Image phải được gắn tag với định dạng registry/repository:tag (ví dụ: myregistry.azurecr.io/myapp:v1.0). Cần xác thực trước (docker login). Đẩy lên một registry riêng cho phép phân phối trong production, chia sẻ giữa các nhóm và quản lý phiên bản. Các registry trên cloud cung cấp tính năng quét lỗ hổng bảo mật.

### #99. Amazon ECR (Elastic Container Registry) là gì?
**Mức độ:** `Junior`

ECR là registry Docker riêng được AWS quản lý, tích hợp với IAM để quản lý quyền truy cập. Nó cung cấp mã hóa khi lưu trữ, quét lỗ hổng tự động và sao chép đa khu vực. ECR tích hợp liền mạch với ECS, EKS và Lambda để triển khai container trên AWS. Không giống Docker Hub, ECR yêu cầu xác thực thông qua AWS CLI (aws ecr get-login-password) và tính phí lưu trữ/truyền tải. ECR được ưa chuộng cho các workload AWS nhờ tính bảo mật và hiệu năng network của nó.

### #100. Làm thế nào để giới hạn bộ nhớ mà một container Docker có thể sử dụng?
**Mức độ:** `Junior`

Sử dụng tùy chọn --memory (hoặc -m) khi docker run: docker run --memory=512m myapp giới hạn container ở 512MB RAM. Nếu container vượt quá giới hạn này, nó sẽ bị kernel (OOM killer) kết thúc. Nên định nghĩa thêm --memory-reservation cho giới hạn mềm và --memory-swap để kiểm soát swap. Việc giới hạn tài nguyên ngăn một container độc chiếm host và ảnh hưởng đến các container khác. Trong production với Kubernetes, hãy dùng resources.limits.memory.

### #101. Lệnh Dockerfile nào thực thi các lệnh trong quá trình build image?
**Mức độ:** `Junior`

Lệnh RUN thực thi các lệnh shell trong quá trình build image và tạo một layer mới với các thay đổi filesystem. RUN được dùng để cài đặt package (apt-get, yum), biên dịch mã, tạo thư mục, v.v. Mỗi RUN tạo một layer, nên việc nối nhiều lệnh bằng && làm giảm số lượng layer và kích thước image. RUN chạy lúc build, khác với CMD/ENTRYPOINT chạy lúc runtime của container.

### #102. Lệnh nào xóa tất cả các container đã dừng?
**Mức độ:** `Junior`

Lệnh docker container prune xóa tất cả các container đã dừng cùng một lúc, giải phóng dung lượng đĩa. Tùy chọn -f (force) bỏ qua xác nhận tương tác. Lệnh này hữu ích để dọn dẹp môi trường Docker định kỳ và tránh tích tụ các container vô dụng. Để xóa cả image không dùng, volume mồ côi và network: docker system prune -a --volumes (cảnh báo: rất phá hủy). Nên tự động hóa việc dọn dẹp bằng cron job.

### #103. Healthcheck trong Docker là gì và tại sao nên dùng nó?
**Mức độ:** `Junior`

Healthcheck là một lệnh kiểm tra định kỳ xem container có hoạt động đúng hay không. Được định nghĩa trong Dockerfile (HEALTHCHECK CMD ...) hoặc docker-compose (healthcheck:), nó thực thi một lệnh (ví dụ: curl localhost:8080/health) theo các khoảng thời gian đều đặn. Nếu lệnh thất bại nhiều lần liên tiếp, container chuyển sang trạng thái unhealthy. Các orchestrator (Kubernetes, Docker Swarm, ECS) sử dụng healthcheck để tự động khởi động lại các container bị lỗi hoặc tránh định tuyến lưu lượng đến chúng.

### #104. Làm thế nào để debug một container bị crash ngay khi khởi động?
**Mức độ:** `Junior`

Một số kỹ thuật: 1) Kiểm tra log bằng docker logs <container> để xem lỗi stdout/stderr. 2) Khởi chạy container với một entrypoint thay thế: docker run --entrypoint /bin/sh -it myimage để khám phá image một cách tương tác. 3) Kiểm tra container bằng docker inspect để xem cấu hình và trạng thái. 4) Nếu container dừng quá nhanh, dùng docker run với --rm=false để giữ lại container và kiểm tra log. Phân tích mã thoát (docker inspect --format='{{.State.ExitCode}}') giúp xác định nguyên nhân.

### #105. Đâu là phương pháp tốt nhất để quản lý secret trong Docker?
**Mức độ:** `Junior`

Không bao giờ hardcode secret trong Dockerfile hoặc image (rủi ro rò rỉ qua docker history). Sử dụng biến môi trường lúc runtime (docker run -e SECRET=value) hoặc tốt hơn là các trình quản lý secret bên ngoài: Docker Secrets (Swarm), Kubernetes Secrets, AWS Secrets Manager, HashiCorp Vault. Đối với docker-compose, dùng tệp .env (loại khỏi git). Tránh COPY các tệp secret vào image. Trong môi trường production, ưu tiên các giải pháp cloud-native (IRSA trên AWS, Workload Identity trên GCP) tiêm secret động mà không lưu trữ chúng.

### #106. Tệp .dockerignore có công dụng gì?
**Mức độ:** `Junior`

Tệp .dockerignore loại trừ các tệp và thư mục khỏi build context của Docker, tương tự như .gitignore. Loại trừ node_modules, .git, log, tệp tạm thời giúp giảm đáng kể kích thước context gửi đến Docker daemon, tăng tốc build. Điều này cũng ngăn việc vô tình sao chép secret hoặc dữ liệu nhạy cảm vào image. Một .dockerignore được tối ưu cải thiện hiệu suất build và bảo mật. Ví dụ điển hình: bỏ qua *.md, .git, node_modules, dist, coverage.

### #107. Làm thế nào để chia sẻ một volume giữa nhiều container trong docker-compose?
**Mức độ:** `Junior`

Khai báo một volume có tên trong phần volumes: ở cấp gốc, sau đó mount nó vào nhiều dịch vụ. Ví dụ, một volume shared_data có thể được mount vào app và worker để chia sẻ tệp. Các container có thể đọc/ghi đồng thời trong volume. Cẩn thận với các vấn đề tương tranh nếu nhiều tiến trình ghi cùng lúc. Đối với các trường hợp sử dụng phức tạp, dùng volume NFS hoặc filesystem phân tán (GlusterFS). Các volume có tên vẫn tồn tại ngay cả sau docker-compose down.

### #108. Google Container Registry (GCR) là gì và đặc điểm của nó là gì?
**Mức độ:** `Junior`

GCR là Docker registry riêng tư do Google Cloud Platform quản lý, lưu trữ image trong Google Cloud Storage. Đặc điểm của nó: xác thực qua gcloud (gcloud auth configure-docker) và tích hợp IAM để quản lý truy cập chi tiết. GCR cung cấp vulnerability scanning tự động, sao chép địa lý để giảm độ trễ, và tích hợp liền mạch với GKE (Google Kubernetes Engine). Image được gắn tag với gcr.io/PROJECT_ID/image:tag. GCR hiện đang dần được thay thế bằng Artifact Registry (hiện đại hơn, đa định dạng).
