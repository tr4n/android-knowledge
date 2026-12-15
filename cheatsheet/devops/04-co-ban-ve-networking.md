# 04. Cơ bản về Networking

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#63** (`Junior`) — Giao thức TCP là gì?
- **#64** (`Junior`) — Sự khác biệt chính giữa TCP và UDP là gì?
- **#65** (`Junior`) — Vai trò chính của DNS (Domain Name System) là gì?
- **#66** (`Junior`) — Sự khác biệt giữa HTTP và HTTPS là gì?
- **#67** (`Junior`) — Địa chỉ IP là gì?
- **#68** (`Junior`) — DNS thường dùng giao thức nào cho các truy vấn của nó?
- **#69** (`Junior`) — Dải địa chỉ IP riêng lớp A theo RFC 1918 là gì?
- **#70** (`Junior`) — SSL/TLS là gì?
- **#71** (`Junior`) — Cổng mặc định cho HTTPS là gì?
- **#72** (`Junior`) — Firewall là gì?
- **#73** (`Junior`) — SSH dùng cổng nào theo mặc định?
- **#74** (`Junior`) — Chứng chỉ SSL/TLS là gì?
- **#75** (`Junior`) — Sự khác biệt giữa cổng well-known và cổng động là gì?
- **#76** (`Junior`) — NAT (Network Address Translation) là gì?
- **#77** (`Junior`) — Lệnh nào được dùng để kiểm tra kết nối mạng tới một host?
- **#78** (`Junior`) — Load balancer là gì?
- **#79** (`Junior`) — Lệnh nào được dùng để truy vết đường đi mạng tới một đích?
- **#80** (`Junior`) — Thuật toán cân bằng tải nào gửi mỗi yêu cầu đến máy chủ tiếp theo theo thứ tự?
- **#81** (`Junior`) — Bản ghi DNS loại A là gì?
- **#82** (`Junior`) — Một máy chủ web không phản hồi. Bước khắc phục sự cố đầu tiên là gì?
- **#83** (`Junior`) — Lệnh nào được dùng để kiểm tra các kết nối mạng đang hoạt động và các cổng đang lắng nghe?
- **#84** (`Junior`) — TTL (Time To Live) trong một gói tin IP là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #63. Giao thức TCP là gì?
**Mức độ:** `Junior`

TCP (Transmission Control Protocol) là một giao thức truyền tải đáng tin cậy đảm bảo việc gửi dữ liệu đúng thứ tự. Nó thiết lập kết nối trước khi gửi dữ liệu (handshake 3 bước) và xác minh rằng mỗi gói tin được nhận thông qua xác nhận. Hãy dùng TCP cho các ứng dụng yêu cầu độ tin cậy như HTTP, HTTPS, SSH hoặc FTP.

### #64. Sự khác biệt chính giữa TCP và UDP là gì?
**Mức độ:** `Junior`

TCP hướng kết nối và đảm bảo việc gửi dữ liệu đáng tin cậy, đúng thứ tự kèm xác minh, trong khi UDP không kết nối và gửi dữ liệu mà không đảm bảo việc nhận. TCP lý tưởng cho HTTP, SSH, cơ sở dữ liệu nơi độ tin cậy là yếu tố then chốt. UDP được ưu tiên cho phát video trực tuyến, DNS, game nơi độ trễ thấp quan trọng hơn độ tin cậy.

### #65. Vai trò chính của DNS (Domain Name System) là gì?
**Mức độ:** `Junior`

DNS dịch các tên miền dễ đọc với con người (như example.com) thành các địa chỉ IP dạng số (như 93.184.216.34) mà máy móc dùng để giao tiếp. Nếu không có DNS, ta sẽ phải ghi nhớ địa chỉ IP của mọi website. DNS dùng các máy chủ phân cấp (root, TLD, authoritative) để phân giải truy vấn một cách hiệu quả.

### #66. Sự khác biệt giữa HTTP và HTTPS là gì?
**Mức độ:** `Junior`

HTTPS (HTTP Secure) là HTTP với lớp mã hóa TLS/SSL bảo vệ dữ liệu đang truyền giữa máy khách và máy chủ. HTTP truyền dữ liệu ở dạng văn bản thuần, dễ bị chặn (man-in-the-middle). HTTPS dùng cổng 443 thay vì 80, cần một chứng chỉ SSL/TLS hợp lệ và hiển thị biểu tượng ổ khóa trong trình duyệt. Hãy dùng HTTPS cho mọi dữ liệu nhạy cảm.

### #67. Địa chỉ IP là gì?
**Mức độ:** `Junior`

Địa chỉ IP (Internet Protocol) là một định danh số duy nhất được gán cho mỗi thiết bị kết nối với mạng sử dụng giao thức Internet. IPv4 dùng 32 bit (vd: 192.168.1.10), IPv6 dùng 128 bit (vd: 2001:0db8::1). Địa chỉ IP cho phép định tuyến gói tin giữa các máy. Chúng có thể là tĩnh (cố định) hoặc động (do DHCP gán).

### #68. DNS thường dùng giao thức nào cho các truy vấn của nó?
**Mức độ:** `Junior`

DNS chủ yếu dùng UDP trên cổng 53 cho các truy vấn tiêu chuẩn vì nó nhanh hơn và đủ cho các phản hồi nhỏ. Nếu phản hồi vượt quá 512 byte (hoặc 4096 với EDNS), DNS tự động chuyển sang TCP. Việc truyền vùng DNS (AXFR) giữa các máy chủ luôn dùng TCP để đảm bảo độ tin cậy. DNS-over-HTTPS (DoH) và DNS-over-TLS (DoT) dùng TCP để mã hóa.

### #69. Dải địa chỉ IP riêng lớp A theo RFC 1918 là gì?
**Mức độ:** `Junior`

RFC 1918 định nghĩa 10.0.0.0/8 (10.0.0.0 đến 10.255.255.255) là dải địa chỉ IP riêng lớp A. Các địa chỉ này không thể định tuyến trên Internet và được dành cho mạng cục bộ. Các dải riêng khác là 172.16.0.0/12 (lớp B) và 192.168.0.0/16 (lớp C). Sử dụng địa chỉ riêng giúp tiết kiệm địa chỉ IPv4 công cộng và cải thiện bảo mật thông qua NAT.

### #70. SSL/TLS là gì?
**Mức độ:** `Junior`

SSL (Secure Sockets Layer) và phiên bản kế nhiệm TLS (Transport Layer Security) là các giao thức mật mã bảo vệ giao tiếp mạng. TLS 1.2 và 1.3 là các phiên bản hiện đại được khuyến nghị, SSL đã lỗi thời và dễ bị tấn công. Chúng cung cấp mã hóa, xác thực qua chứng chỉ X.509 và tính toàn vẹn dữ liệu. Được dùng đặc biệt cho HTTPS, SMTP bảo mật và VPN.

### #71. Cổng mặc định cho HTTPS là gì?
**Mức độ:** `Junior`

Cổng 443 là cổng tiêu chuẩn cho HTTPS (HTTP qua TLS/SSL). Trình duyệt tự động kết nối tới cổng 443 khi URL bắt đầu bằng https://. Cổng 80 dành cho HTTP không mã hóa. Có thể tùy chỉnh cổng (vd: 8443) nhưng dùng cổng tiêu chuẩn cải thiện khả năng tương thích và tránh phải cấu hình firewall thủ công.

### #72. Firewall là gì?
**Mức độ:** `Junior`

Firewall là một hệ thống bảo mật mạng lọc lưu lượng vào và ra dựa trên các quy tắc được xác định. Nó có thể dựa trên phần mềm (iptables, firewalld, Windows Defender) hoặc phần cứng. Firewall thường hoạt động ở chế độ stateful (theo dõi kết nối) hoặc stateless. Chúng chặn các cổng không được phép, lọc theo địa chỉ IP nguồn/đích và bảo vệ chống truy cập trái phép.

### #73. SSH dùng cổng nào theo mặc định?
**Mức độ:** `Junior`

SSH (Secure Shell) dùng cổng 22 theo mặc định cho các kết nối từ xa an toàn. SSH thay thế Telnet (cổng 23, không mã hóa) bằng cách cung cấp xác thực và mã hóa. Để cải thiện bảo mật, nên đổi cổng SSH (vd: 2222) để giảm các lần quét tự động, vô hiệu hóa truy cập root và dùng khóa SSH thay vì mật khẩu.

### #74. Chứng chỉ SSL/TLS là gì?
**Mức độ:** `Junior`

Chứng chỉ SSL/TLS là một tệp số X.509 xác thực danh tính của máy chủ và chứa khóa công khai của nó để mã hóa. Được cấp bởi các tổ chức chứng nhận (CA) đáng tin cậy như Let's Encrypt, DigiCert hoặc GlobalSign. Chứng chỉ liên kết một tên miền với một thực thể và được trình duyệt xác thực. Nó thường hết hạn sau 90 ngày (Let's Encrypt) hoặc 1 năm (CA trả phí).

### #75. Sự khác biệt giữa cổng well-known và cổng động là gì?
**Mức độ:** `Junior`

Các cổng well-known (0-1023) được dành cho các dịch vụ tiêu chuẩn như HTTP (80), HTTPS (443), SSH (22), do IANA định nghĩa. Các cổng đã đăng ký (1024-49151) được gán cho các ứng dụng cụ thể. Các cổng động hoặc tạm thời (49152-65535) được hệ thống gán tạm thời cho các kết nối đi ra. Tránh dùng các cổng well-known cho ứng dụng tùy chỉnh mà không có quyền root.

### #76. NAT (Network Address Translation) là gì?
**Mức độ:** `Junior`

NAT dịch các địa chỉ IP riêng từ mạng cục bộ thành các địa chỉ IP công cộng để giao tiếp trên Internet. Điều này cho phép nhiều thiết bị chia sẻ một IP công cộng duy nhất, tiết kiệm các địa chỉ IPv4 hạn chế. NAT cũng cải thiện bảo mật bằng cách ẩn cấu trúc nội bộ. Các loại bao gồm SNAT (Source NAT), DNAT (Destination NAT) và PAT (Port Address Translation). Thường được triển khai trong router và firewall.

### #77. Lệnh nào được dùng để kiểm tra kết nối mạng tới một host?
**Mức độ:** `Junior`

Lệnh ping dùng giao thức ICMP để kiểm tra kết nối mạng và đo độ trễ (round-trip time). Nó gửi các gói ICMP Echo Request và chờ phản hồi Echo Reply. Hữu ích để chẩn đoán sự cố mạng, kiểm tra xem host có thể truy cập được không và đo lượng gói tin bị mất. Một số firewall chặn ICMP, nên không có phản hồi không phải lúc nào cũng có nghĩa là host bị down.

### #78. Load balancer là gì?
**Mức độ:** `Junior`

Load balancer phân phối lưu lượng mạng đến trên nhiều máy chủ để cải thiện tính khả dụng và hiệu suất. Nó có thể hoạt động ở Layer 4 (TCP/UDP) hoặc Layer 7 (HTTP/HTTPS). Các thuật toán phổ biến: round-robin, least connections, IP hash. Load balancer thực hiện health check để loại bỏ các máy chủ bị lỗi. Ví dụ: NGINX, HAProxy, AWS ELB, GCP Load Balancer.

### #79. Lệnh nào được dùng để truy vết đường đi mạng tới một đích?
**Mức độ:** `Junior`

Lệnh traceroute (hoặc tracert trên Windows) hiển thị đường đi mà các gói tin đi qua để đến đích. Nó hiển thị từng router trung gian (hop) và đo độ trễ tại mỗi bước. Hữu ích để chẩn đoán nơi xảy ra sự cố mạng (mất gói, độ trễ cao). Traceroute dùng các giá trị TTL (Time To Live) tăng dần để khám phá từng hop kế tiếp.

### #80. Thuật toán cân bằng tải nào gửi mỗi yêu cầu đến máy chủ tiếp theo theo thứ tự?
**Mức độ:** `Junior`

Round-robin phân phối các yêu cầu tuần tự đến từng máy chủ theo thứ tự, theo vòng lặp. Đơn giản và hiệu quả khi tất cả máy chủ có cùng dung lượng. Biến thể: weighted round-robin (trọng số theo dung lượng), least connections (gửi đến máy chủ có ít kết nối hoạt động nhất), IP hash (cùng client đến cùng máy chủ). Round-robin không xét đến tải thực tế của máy chủ.

### #81. Bản ghi DNS loại A là gì?
**Mức độ:** `Junior`

Bản ghi A (Address) ánh xạ một tên miền tới một địa chỉ IPv4 (32 bit). Ví dụ, example.com → 93.184.216.34. Đây là loại bản ghi DNS phổ biến nhất để phân giải tên miền. Đối với IPv6, dùng bản ghi AAAA. Các loại khác bao gồm CNAME (alias), MX (mail), TXT (văn bản tùy ý), NS (nameserver).

### #82. Một máy chủ web không phản hồi. Bước khắc phục sự cố đầu tiên là gì?
**Mức độ:** `Junior`

Kiểm tra kết nối mạng cơ bản bằng ping để xác nhận máy chủ có thể truy cập được trên mạng. Nếu ping thất bại, kiểm tra cấu hình mạng, cáp, firewall. Nếu ping hoạt động, kiểm tra dịch vụ web (cổng 80/443 có mở không bằng telnet hoặc curl), log máy chủ web, cấu hình máy chủ. Cách tiếp cận có phương pháp: kết nối → dịch vụ → cấu hình → log.

### #83. Lệnh nào được dùng để kiểm tra các kết nối mạng đang hoạt động và các cổng đang lắng nghe?
**Mức độ:** `Junior`

Lệnh netstat hiển thị các kết nối mạng đang hoạt động, các cổng đang lắng nghe, bảng định tuyến và thống kê giao diện. Các tùy chọn hữu ích: netstat -tuln (các cổng TCP/UDP đang lắng nghe), netstat -an (tất cả kết nối), netstat -r (bảng định tuyến). Lựa chọn thay thế hiện đại: ss (socket statistics) nhanh hơn và được khuyến nghị trên Linux. Hữu ích để phát hiện các dịch vụ trái phép hoặc chẩn đoán sự cố kết nối.

### #84. TTL (Time To Live) trong một gói tin IP là gì?
**Mức độ:** `Junior`

TTL là một trường trong header IP giới hạn thời gian tồn tại của một gói tin trên mạng. Nó được giảm đi 1 tại mỗi router đi qua. Khi TTL đạt 0, gói tin bị loại bỏ và một thông báo ICMP Time Exceeded được trả về. Điều này ngăn chặn các vòng lặp định tuyến vô hạn làm bão hòa mạng. Giá trị ban đầu điển hình: 64 hoặc 128. Traceroute khai thác TTL để khám phá các router trung gian.
