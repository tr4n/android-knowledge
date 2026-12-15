# 04. Docker - Cơ bản

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#66** (`Junior`) — Docker container là gì?
- **#67** (`Junior`) — Docker image là gì?
- **#68** (`Junior`) — Mục đích của Dockerfile là gì?
- **#69** (`Junior`) — Chỉ thị Dockerfile nào chỉ định base image?
- **#70** (`Junior`) — Sự khác biệt giữa chỉ thị COPY và ADD trong Dockerfile là gì?
- **#71** (`Junior`) — Chỉ thị Dockerfile nào thực thi các lệnh trong quá trình build image?
- **#72** (`Junior`) — Sự khác biệt giữa CMD và ENTRYPOINT trong Dockerfile là gì?
- **#73** (`Junior`) — Lệnh nào build một Docker image từ Dockerfile?
- **#74** (`Junior`) — Lệnh nào khởi động một Docker container từ một image?
- **#75** (`Junior`) — Docker volume là gì và tại sao sử dụng nó?
- **#76** (`Junior`) — Sự khác biệt giữa volume và bind mount là gì?
- **#77** (`Junior`) — Docker network là gì?
- **#78** (`Junior`) — Driver mạng mặc định trong Docker là gì và hành vi của nó là gì?
- **#79** (`Junior`) — Làm thế nào để mở port container ra host?
- **#80** (`Junior`) — Docker registry là gì và registry công cộng mặc định là gì?
- **#81** (`Junior`) — Lệnh nào push và pull một image đến/từ registry?
- **#82** (`Junior`) — Multi-stage build là gì và nó giải quyết vấn đề gì?
- **#83** (`Junior`) — Làm thế nào để sao chép một tệp từ giai đoạn build trước trong multi-stage build?
- **#84** (`Junior`) — Tệp .dockerignore là gì và tại sao sử dụng nó?
- **#85** (`Junior`) — Làm thế nào để định nghĩa một biến môi trường trong Docker container?
- **#86** (`Junior`) — Chỉ thị Dockerfile nào định nghĩa thư mục làm việc?
- **#87** (`Junior`) — Lệnh nào hiển thị logs của một Docker container đang chạy?
- **#88** (`Junior`) — Làm thế nào để thực thi một lệnh trong Docker container đang chạy?
- **#89** (`Junior`) — Phương pháp hay nhất nào giúp giảm kích thước Docker image?
- **#90** (`Junior`) — Tại sao nên sử dụng user non-root trong các Docker container?

---

## Câu hỏi & Câu trả lời nhanh

### #66. Docker container là gì?
**Mức độ:** `Junior`

Docker container là một instance có thể chạy được của một Docker image. Nó đóng gói một ứng dụng và tất cả các dependency của nó trong một môi trường biệt lập và di động. Không giống như máy ảo, container chia sẻ kernel của hệ thống host, làm cho chúng nhẹ hơn và khởi động nhanh hơn nhiều. Mỗi container có hệ thống tập tin, network stack và các tiến trình biệt lập riêng.

### #67. Docker image là gì?
**Mức độ:** `Junior`

Docker image là một template chỉ đọc chứa các chỉ thị để tạo container. Nó bao gồm mã ứng dụng, thư viện, dependency, công cụ và các tệp cần thiết để thực thi. Image được build từ Dockerfile và bao gồm các layer xếp chồng. Mỗi chỉ thị Dockerfile tạo ra một layer mới, cho phép chia sẻ và tái sử dụng hiệu quả các layer chung giữa các image.

### #68. Mục đích của Dockerfile là gì?
**Mức độ:** `Junior`

Dockerfile là một tệp văn bản chứa một loạt các chỉ thị để tự động build một Docker image. Mỗi chỉ thị (FROM, RUN, COPY, v.v.) tạo ra một layer trong image cuối cùng. Dockerfile cho phép định nghĩa môi trường runtime của ứng dụng theo cách khai báo và có thể tái lập. Nó đảm bảo image sẽ giống nhau ở mỗi lần build, tạo điều kiện thuận lợi cho việc triển khai và cộng tác nhóm.

### #69. Chỉ thị Dockerfile nào chỉ định base image?
**Mức độ:** `Junior`

Chỉ thị FROM định nghĩa base image để build từ đó. Nó phải là chỉ thị đầu tiên trong Dockerfile (ngoại trừ comment và ARG cho các đối số build). Nó chỉ định image cha cung cấp hệ thống tập tin ban đầu. Ví dụ, FROM python:3.11 sử dụng image chính thức Python 3.11 làm base, bao gồm trình thông dịch Python và các thư viện chuẩn.

### #70. Sự khác biệt giữa chỉ thị COPY và ADD trong Dockerfile là gì?
**Mức độ:** `Junior`

COPY chỉ đơn giản là sao chép các tệp cục bộ vào image, trong khi ADD có các tính năng bổ sung: tự động giải nén kho lưu trữ tar và tải xuống từ URL. Phương pháp hay nhất khuyến nghị sử dụng COPY theo mặc định vì tính minh bạch và khả năng dự đoán của nó. ADD chỉ nên được sử dụng khi các tính năng cụ thể của nó là cần thiết, chẳng hạn như tự động giải nén một kho lưu trữ tar cục bộ.

### #71. Chỉ thị Dockerfile nào thực thi các lệnh trong quá trình build image?
**Mức độ:** `Junior`

Chỉ thị RUN thực thi các lệnh trong một layer mới trên image hiện tại và commit kết quả. Nó được sử dụng để cài đặt package, cấu hình môi trường hoặc thực hiện bất kỳ thao tác nào cần thiết trong quá trình build. Mỗi chỉ thị RUN tạo ra một layer mới, vì vậy nên kết hợp nhiều lệnh với && để giảm số lượng layer và kích thước image cuối cùng.

### #72. Sự khác biệt giữa CMD và ENTRYPOINT trong Dockerfile là gì?
**Mức độ:** `Junior`

ENTRYPOINT định nghĩa lệnh chính sẽ luôn được thực thi khi container khởi động, trong khi CMD cung cấp các đối số mặc định có thể bị ghi đè khi docker run. Khi cả hai được sử dụng cùng nhau, ENTRYPOINT định nghĩa tệp thực thi và CMD định nghĩa các đối số mặc định. Ví dụ, ENTRYPOINT ["python"] với CMD ["app.py"] chạy python app.py theo mặc định, nhưng docker run image script.py sẽ chạy python script.py.

### #73. Lệnh nào build một Docker image từ Dockerfile?
**Mức độ:** `Junior`

Lệnh docker build cho phép build một image từ Dockerfile và một build context. Context thường là thư mục chứa Dockerfile và các tệp cần thiết. Tùy chọn -t (hoặc --tag) cho phép đặt tên và gắn tag cho image. Ví dụ, docker build -t myapp:1.0 . build image với tag myapp:1.0 sử dụng thư mục hiện tại làm context.

### #74. Lệnh nào khởi động một Docker container từ một image?
**Mức độ:** `Junior`

Lệnh docker run tạo và khởi động một container mới từ một image. Nó kết hợp các hoạt động docker create và docker start. Các tùy chọn phổ biến bao gồm -d (chế độ detached), -p (mapping port), -v (mount volume), --name (tên container) và -e (biến môi trường). Ví dụ, docker run -d -p 8080:80 --name web nginx khởi động một container nginx trong nền với port 80 được ánh xạ tới 8080.

### #75. Docker volume là gì và tại sao sử dụng nó?
**Mức độ:** `Junior`

Docker volume là một cơ chế lưu trữ dữ liệu tồn tại độc lập với vòng đời container. Dữ liệu được ghi vào volume sẽ tồn tại ngay cả khi container bị xóa. Volume được Docker quản lý và lưu trữ trong một phần của hệ thống tập tin host. Chúng cần thiết cho cơ sở dữ liệu, tệp cấu hình và bất kỳ nội dung nào phải tồn tại giữa các lần khởi động lại hoặc được chia sẻ giữa các container.

### #76. Sự khác biệt giữa volume và bind mount là gì?
**Mức độ:** `Junior`

Volume được Docker quản lý hoàn toàn và lưu trữ trong một thư mục Docker cụ thể, trong khi bind mount mount trực tiếp một thư mục hoặc tệp hệ thống host vào container. Volume cung cấp khả năng di chuyển tốt hơn và được khuyến nghị cho production vì chúng độc lập với cấu trúc hệ thống tập tin host. Bind mount hữu ích trong phát triển để đồng bộ mã nguồn thời gian thực.

### #77. Docker network là gì?
**Mức độ:** `Junior`

Docker network cho phép các container giao tiếp với nhau và với thế giới bên ngoài. Docker cung cấp một số driver mạng: bridge (mặc định, mạng cô lập trên host), host (chia sẻ mạng của host), none (không có mạng) và overlay (đa host cho Swarm). Các container trên cùng một mạng có thể khám phá lẫn nhau theo tên container thông qua DNS nội bộ của Docker.

### #78. Driver mạng mặc định trong Docker là gì và hành vi của nó là gì?
**Mức độ:** `Junior`

Driver bridge là driver mạng mặc định của Docker. Nó tạo ra một mạng nội bộ riêng tư trên host nơi các container có thể giao tiếp với nhau. Các container trên mạng bridge mặc định chỉ có thể giao tiếp bằng địa chỉ IP. Để khám phá theo tên, phải tạo một mạng bridge tùy chỉnh. Driver bridge cô lập các container khỏi mạng bên ngoài đồng thời cho phép xuất bản port cụ thể.

### #79. Làm thế nào để mở port container ra host?
**Mức độ:** `Junior`

Để mở port, sử dụng tùy chọn -p hoặc --publish với docker run theo định dạng host_port:container_port. Ví dụ, -p 8080:80 ánh xạ port 80 của container tới port 8080 của host. Chỉ thị EXPOSE trong Dockerfile ghi lại các port mà container lắng nghe nhưng không thực sự xuất bản chúng. Tùy chọn -p tại runtime thực hiện ánh xạ port thực tế.

### #80. Docker registry là gì và registry công cộng mặc định là gì?
**Mức độ:** `Junior`

Docker registry là một dịch vụ để lưu trữ và phân phối Docker image. Nó cho phép push và pull image. Docker Hub là registry công cộng mặc định, lưu trữ hàng triệu image chính thức và cộng đồng. Cũng có registry riêng (Amazon ECR, Google Container Registry, Azure Container Registry) và tùy chọn lưu trữ registry của riêng bạn với Docker Registry hoặc Harbor.

### #81. Lệnh nào push và pull một image đến/từ registry?
**Mức độ:** `Junior`

Lệnh docker push và docker pull tương ứng gửi và tải xuống image từ một registry. Trước khi push, image phải được gắn tag với tên registry. Ví dụ, docker tag myapp:1.0 myregistry.com/myapp:1.0 sau đó docker push myregistry.com/myapp:1.0. Đối với registry riêng, cần docker login trước để xác thực.

### #82. Multi-stage build là gì và nó giải quyết vấn đề gì?
**Mức độ:** `Junior`

Multi-stage build sử dụng nhiều chỉ thị FROM trong cùng một Dockerfile để tạo nhiều giai đoạn build trung gian. Điều này cho phép tách môi trường biên dịch (với tất cả công cụ build) khỏi image production cuối cùng chỉ chứa các artifact cần thiết. Kết quả là một image cuối cùng nhẹ hơn và an toàn hơn nhiều, không có công cụ build, dependency phát triển hoặc tệp nguồn.

### #83. Làm thế nào để sao chép một tệp từ giai đoạn build trước trong multi-stage build?
**Mức độ:** `Junior`

Tùy chọn --from cho phép sao chép tệp từ một giai đoạn build trước đó. Giai đoạn nguồn có thể được tham chiếu bằng chỉ mục số (bắt đầu từ 0) hoặc bằng tên được đặt với AS trong chỉ thị FROM. Ví dụ, FROM golang:1.21 AS builder sau đó COPY --from=builder /app/binary /app/binary. Điều này cho phép chỉ truy xuất các artifact đã biên dịch mà không có công cụ build.

### #84. Tệp .dockerignore là gì và tại sao sử dụng nó?
**Mức độ:** `Junior`

Tệp .dockerignore chỉ định các tệp và thư mục cần loại trừ khỏi build context được gửi tới Docker daemon. Nó hoạt động giống .gitignore và giúp tăng tốc build bằng cách giảm kích thước context, tránh bao gồm các tệp nhạy cảm (secrets, .env) hoặc các tệp không cần thiết (node_modules, .git, tệp test) trong image. Một .dockerignore tốt là cần thiết cho các build nhanh và image nhẹ.

### #85. Làm thế nào để định nghĩa một biến môi trường trong Docker container?
**Mức độ:** `Junior`

Biến môi trường có thể được định nghĩa ở nhiều cấp độ: trong Dockerfile với chỉ thị ENV cho giá trị mặc định, tại runtime với tùy chọn -e hoặc --env của docker run cho các giá trị cụ thể khi thực thi, hoặc qua một tệp với --env-file. Ví dụ, docker run -e DATABASE_URL=postgres://... myapp tiêm biến vào khi container khởi động, cho phép cấu hình ứng dụng mà không cần sửa đổi image.

### #86. Chỉ thị Dockerfile nào định nghĩa thư mục làm việc?
**Mức độ:** `Junior`

Chỉ thị WORKDIR đặt thư mục làm việc cho các chỉ thị RUN, CMD, ENTRYPOINT, COPY và ADD tiếp theo. Nếu thư mục không tồn tại, nó được tạo tự động. Nên sử dụng WORKDIR thay vì RUN cd /path vì WORKDIR tồn tại giữa các chỉ thị và làm cho Dockerfile dễ đọc hơn. Nhiều chỉ thị WORKDIR có thể được sử dụng để thay đổi thư mục trong quá trình build.

### #87. Lệnh nào hiển thị logs của một Docker container đang chạy?
**Mức độ:** `Junior`

Lệnh docker logs hiển thị đầu ra chuẩn (stdout) và lỗi (stderr) của một container. Tùy chọn -f (follow) cho phép theo dõi logs trong thời gian thực, như tail -f. Tùy chọn --tail N hiển thị N dòng cuối cùng, và --since lọc theo ngày. Các logs này đến từ các tiến trình ghi vào stdout/stderr trong container, đó là phương pháp hay nhất cho các ứng dụng được container hóa.

### #88. Làm thế nào để thực thi một lệnh trong Docker container đang chạy?
**Mức độ:** `Junior`

Lệnh docker exec chạy một lệnh trong một container đang chạy. Tùy chọn -it (interactive + tty) được sử dụng cho các lệnh tương tác như khởi chạy shell. Ví dụ, docker exec -it container_id bash mở một shell bash tương tác trong container. Không có -it, lệnh thực thi và trả về kết quả mà không có tương tác.

### #89. Phương pháp hay nhất nào giúp giảm kích thước Docker image?
**Mức độ:** `Junior`

Một số phương pháp hay nhất giảm kích thước image: sử dụng image cơ sở nhẹ (Alpine, slim, distroless), kết hợp các lệnh RUN với && để giảm số lượng layer, dọn dẹp cache và tệp tạm thời trong cùng layer với việc tạo ra chúng, sử dụng multi-stage build để loại trừ công cụ build và một .dockerignore hiệu quả. Mỗi layer không cần thiết hoặc tệp thừa sẽ tăng kích thước cuối cùng.

### #90. Tại sao nên sử dụng user non-root trong các Docker container?
**Mức độ:** `Junior`

Chạy container với quyền root tạo ra các rủi ro bảo mật: trong trường hợp có lỗ hổng container escape, kẻ tấn công sẽ có quyền root trên host. Chỉ thị USER trong Dockerfile cho phép chỉ định một user non-root để thực thi. Đây là một best practice bảo mật khi tạo một user chuyên dụng với quyền tối thiểu (nguyên tắc least privilege) để chạy ứng dụng.
