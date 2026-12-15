# 11. Networking Kubernetes

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#219** (`Mid-level`) — CNI (Container Network Interface) trong Kubernetes là gì?
- **#220** (`Mid-level`) — Vai trò chính của kube-proxy trong cluster Kubernetes là gì?
- **#221** (`Mid-level`) — Chức năng của CoreDNS trong Kubernetes là gì?
- **#222** (`Mid-level`) — Loại Service Kubernetes nào hiển thị một port trên mỗi node của cluster?
- **#223** (`Mid-level`) — Sự khác biệt chính giữa Calico và Flannel là gì?
- **#224** (`Mid-level`) — Thuật ngữ IPAM trong ngữ cảnh CNI Kubernetes có nghĩa là gì?
- **#225** (`Mid-level`) — Sự khác biệt giữa kube-proxy ở chế độ iptables và IPVS là gì?
- **#226** (`Mid-level`) — NetworkPolicy hoạt động như thế nào trong Kubernetes?
- **#227** (`Mid-level`) — Hành vi mặc định của một pod không có NetworkPolicy được áp dụng là gì?
- **#228** (`Mid-level`) — Tại sao sử dụng namespaceSelector trong NetworkPolicy?
- **#229** (`Mid-level`) — Làm thế nào để chẩn đoán độ trễ DNS cao trong cluster Kubernetes?
- **#230** (`Mid-level`) — Tác động của tham số ndots trong cấu hình DNS của pod là gì?
- **#231** (`Mid-level`) — Cilium mang lại lợi thế gì so với các CNI truyền thống?
- **#232** (`Mid-level`) — Làm thế nào để kiểm tra xem NetworkPolicy có chặn lưu lượng đúng cách không?
- **#233** (`Mid-level`) — Tại sao sử dụng Service loại ExternalName?
- **#234** (`Mid-level`) — Sự khác biệt giữa Service ClusterIP và Headless là gì?
- **#235** (`Mid-level`) — Calico triển khai NetworkPolicies mà không cần đóng gói như thế nào?
- **#236** (`Mid-level`) — Service Mesh là gì và nó tương tác với Kubernetes như thế nào?
- **#237** (`Mid-level`) — Khi nào sử dụng NetworkPolicy egress hạn chế?
- **#238** (`Mid-level`) — Cilium có thể thay thế kube-proxy như thế nào?
- **#239** (`Mid-level`) — Tác động của session affinity đối với load balancing của Service là gì?
- **#240** (`Mid-level`) — Làm thế nào để khắc phục sự cố kết nối giữa các pod trong Kubernetes?
- **#241** (`Mid-level`) — Sự khác biệt giữa plugin CNI và triển khai IPAM là gì?
- **#242** (`Mid-level`) — Làm thế nào để tối ưu hóa CoreDNS cho cluster sản xuất quy mô lớn?

---

## Câu hỏi & Câu trả lời nhanh

### #219. CNI (Container Network Interface) trong Kubernetes là gì?
**Mức độ:** `Mid-level`

CNI là một plugin triển khai giao diện mạng cho các container trong Kubernetes. Nó chịu trách nhiệm cấp phát địa chỉ IP cho các pod và cấu hình mạng để cho phép giao tiếp giữa các pod. Mọi cluster Kubernetes đều cần CNI để hoạt động, và lựa chọn CNI ảnh hưởng đến các tính năng mạng có sẵn như NetworkPolicies hoặc hiệu suất.

### #220. Vai trò chính của kube-proxy trong cluster Kubernetes là gì?
**Mức độ:** `Mid-level`

kube-proxy duy trì các quy tắc mạng trên mỗi node để cho phép giao tiếp với Services Kubernetes. Nó triển khai khái niệm Service bằng cách cấu hình các quy tắc iptables, IPVS hoặc nftables để định tuyến lưu lượng đến các pod tương ứng. Nếu không có kube-proxy, Services sẽ không hoạt động và các ứng dụng không thể giao tiếp qua các địa chỉ ClusterIP ổn định.

### #221. Chức năng của CoreDNS trong Kubernetes là gì?
**Mức độ:** `Mid-level`

CoreDNS cung cấp khả năng phân giải DNS trong cluster Kubernetes, cho phép các pod khám phá Services theo tên. Nó tự động phân giải các tên ở định dạng service.namespace.svc.cluster.local thành các địa chỉ ClusterIP tương ứng. CoreDNS rất cần thiết cho giao tiếp service-to-service và đã thay thế kube-dns kể từ Kubernetes 1.13.

### #222. Loại Service Kubernetes nào hiển thị một port trên mỗi node của cluster?
**Mức độ:** `Mid-level`

Service loại NodePort hiển thị một port tĩnh trên mỗi node của cluster, cho phép truy cập bên ngoài đến Service qua NodeIP:NodePort. Loại này hữu ích cho các môi trường không có load balancer bên ngoài, mặc dù kém linh hoạt hơn LoadBalancer. Port có thể được chỉ định thủ công hoặc cấp phát tự động từ phạm vi mặc định 30000-32767.

### #223. Sự khác biệt chính giữa Calico và Flannel là gì?
**Mức độ:** `Mid-level`

Calico hỗ trợ NetworkPolicies một cách tự nhiên và cung cấp các tính năng bảo mật mạng nâng cao, trong khi Flannel là một CNI đơn giản tập trung vào kết nối cơ bản mà không hỗ trợ NetworkPolicy. Calico sử dụng BGP cho định tuyến và có thể hoạt động mà không cần đóng gói, mang lại hiệu suất tốt hơn. Flannel dễ cấu hình hơn nhưng cần một CNI bổ sung như Canal cho NetworkPolicies.

### #224. Thuật ngữ IPAM trong ngữ cảnh CNI Kubernetes có nghĩa là gì?
**Mức độ:** `Mid-level`

IPAM là viết tắt của IP Address Management và đề cập đến việc quản lý các pool địa chỉ IP được cấp phát cho các pod. Mỗi CNI triển khai chiến lược IPAM riêng để tránh xung đột địa chỉ và đảm bảo tính duy nhất của IP trong cluster. IPAM có thể được tập trung qua một thành phần chuyên dụng hoặc phân tán trên các node tùy thuộc vào CNI được sử dụng.

### #225. Sự khác biệt giữa kube-proxy ở chế độ iptables và IPVS là gì?
**Mức độ:** `Mid-level`

Chế độ IPVS cung cấp hiệu suất tốt hơn iptables cho các cluster có nhiều Services, nhờ vào các thuật toán load balancing được tối ưu hóa trong kernel space. IPVS hỗ trợ nhiều thuật toán lập lịch như round-robin, least connection và source hashing, khác với iptables chỉ sử dụng random. Đối với các cluster sản xuất có hơn 1000 Services, IPVS được khuyến nghị.

### #226. NetworkPolicy hoạt động như thế nào trong Kubernetes?
**Mức độ:** `Mid-level`

NetworkPolicy định nghĩa các quy tắc firewall ở cấp độ pod để kiểm soát lưu lượng ingress và egress. Nó sử dụng label selector để nhắm mục tiêu các pod cụ thể và xác định các nguồn nào có thể giao tiếp với chúng. NetworkPolicies được triển khai bởi CNI và yêu cầu một plugin tương thích như Calico hoặc Cilium để hoạt động, vì chúng không được hỗ trợ tự nhiên bởi tất cả các CNI.

### #227. Hành vi mặc định của một pod không có NetworkPolicy được áp dụng là gì?
**Mức độ:** `Mid-level`

Theo mặc định, một pod không có NetworkPolicy chấp nhận tất cả lưu lượng ingress và egress mà không có hạn chế. Ngay khi một NetworkPolicy chọn một pod, pod đó trở nên bị cô lập và chỉ lưu lượng được cho phép rõ ràng trong policy mới được phép. Cách tiếp cận default-open này tạo điều kiện cho việc phát triển nhưng yêu cầu một chiến lược bảo mật rõ ràng trong production để áp dụng nguyên tắc đặc quyền tối thiểu.

### #228. Tại sao sử dụng namespaceSelector trong NetworkPolicy?
**Mức độ:** `Mid-level`

namespaceSelector cho phép ủy quyền lưu lượng từ các pod trong các namespace cụ thể, được xác định bằng label. Điều này rất quan trọng để triển khai micro-segmentation đa người thuê nơi các nhóm hoặc ứng dụng khác nhau chia sẻ cluster. Không có namespaceSelector, một policy chỉ có thể ủy quyền các pod từ cùng namespace, hạn chế các kiến trúc phân tán.

### #229. Làm thế nào để chẩn đoán độ trễ DNS cao trong cluster Kubernetes?
**Mức độ:** `Mid-level`

Bắt đầu bằng cách kiểm tra log và metric của CoreDNS để xác định timeout hoặc lỗi. Kiểm tra bộ nhớ đệm DNS và cấu hình ndots trong các pod, vì giá trị ndots cao làm tăng số lượng truy vấn DNS. Cũng xác minh tải CPU/bộ nhớ trên các pod CoreDNS và tăng số bản sao nếu cần. NetworkPolicies quá hạn chế cũng có thể chặn lưu lượng DNS.

### #230. Tác động của tham số ndots trong cấu hình DNS của pod là gì?
**Mức độ:** `Mid-level`

Tham số ndots xác định bao nhiêu dấu chấm phải có trong một tên trước khi nó được coi là tuyệt đối. Mặc định là 5 trong Kubernetes, điều này có nghĩa là service.namespace.svc.cluster.local yêu cầu 5 truy vấn DNS trước khi phân giải. Giảm ndots xuống 1 hoặc 2 làm giảm đáng kể các truy vấn DNS không cần thiết và cải thiện hiệu suất, đặc biệt đối với các ứng dụng thực hiện nhiều cuộc gọi bên ngoài.

### #231. Cilium mang lại lợi thế gì so với các CNI truyền thống?
**Mức độ:** `Mid-level`

Cilium sử dụng eBPF để triển khai NetworkPolicies trực tiếp trong kernel Linux, cung cấp hiệu suất vượt trội và khả năng giám sát mạng nâng cao. Không giống các CNI dựa trên iptables, Cilium tránh các chuỗi quy tắc phức tạp và hỗ trợ policy lớp 7 với kiểm tra lưu lượng HTTP/gRPC. Nó cũng cung cấp service mesh native mà không cần proxy sidecar, giảm độ trễ và mức tiêu thụ tài nguyên.

### #232. Làm thế nào để kiểm tra xem NetworkPolicy có chặn lưu lượng đúng cách không?
**Mức độ:** `Mid-level`

Sử dụng các pod thử nghiệm với label cụ thể để xác minh các quy tắc ingress và egress. Chạy các lệnh như curl hoặc netcat từ pod nguồn đến pod đích và kiểm tra xem kết nối thành công hay thất bại theo policy. Các công cụ như kubectl exec cho phép thử nghiệm tương tác, trong khi các giải pháp như Network Policy Editor cung cấp xác minh trực quan. Luôn kiểm tra cả trường hợp được phép và bị chặn.

### #233. Tại sao sử dụng Service loại ExternalName?
**Mức độ:** `Mid-level`

Một Service ExternalName tạo bí danh DNS cho một dịch vụ bên ngoài cluster, trả về bản ghi CNAME thay vì ClusterIP. Điều này cho phép các pod sử dụng tên Service Kubernetes để truy cập cơ sở dữ liệu bên ngoài hoặc API bên thứ ba, tạo điều kiện cho việc di chuyển dần dần sang cluster. ExternalName không thực hiện proxy, việc phân giải DNS được thực hiện trực tiếp bởi CoreDNS.

### #234. Sự khác biệt giữa Service ClusterIP và Headless là gì?
**Mức độ:** `Mid-level`

Một Service Headless sử dụng ClusterIP: None và trả về trực tiếp các địa chỉ IP pod qua DNS thay vì một IP ảo duy nhất. Điều này cho phép các client khám phá và kết nối trực tiếp đến các pod riêng lẻ, hữu ích cho các cơ sở dữ liệu StatefulSet yêu cầu danh tính ổn định. Các Service ClusterIP thông thường thực hiện load balancing qua kube-proxy, trong khi Headless ủy quyền trách nhiệm này cho client.

### #235. Calico triển khai NetworkPolicies mà không cần đóng gói như thế nào?
**Mức độ:** `Mid-level`

Calico sử dụng BGP để quảng bá các tuyến pod trực tiếp đến các bộ định tuyến mạng vật lý, tránh được chi phí đóng gói VXLAN hoặc GRE. Mỗi node duy trì một bảng định tuyến với các tiền tố IP của pod và áp dụng NetworkPolicies cục bộ qua iptables hoặc eBPF. Chế độ này yêu cầu mạng L3 có thể định tuyến nhưng mang lại hiệu suất tốt nhất, lý tưởng cho các môi trường bare-metal hoặc on-premise với khả năng kiểm soát mạng.

### #236. Service Mesh là gì và nó tương tác với Kubernetes như thế nào?
**Mức độ:** `Mid-level`

Service Mesh là một lớp cơ sở hạ tầng chuyên dụng để quản lý giao tiếp service-to-service, cung cấp các tính năng như mã hóa mTLS tự động, retry, circuit breaking và khả năng quan sát nâng cao. Nó thường tiêm sidecar proxy vào mỗi pod để chặn lưu lượng mạng. Không giống NetworkPolicies kiểm soát truy cập, Service Mesh quản lý độ tin cậy và bảo mật của giao tiếp ở cấp ứng dụng.

### #237. Khi nào sử dụng NetworkPolicy egress hạn chế?
**Mức độ:** `Mid-level`

Sử dụng policy egress hạn chế để áp dụng nguyên tắc đặc quyền tối thiểu và hạn chế bề mặt tấn công trong trường hợp pod bị xâm phạm. Điều này ngăn các pod bị xâm phạm khỏi việc trích xuất dữ liệu hoặc liên lạc với máy chủ command and control. Đặc biệt quan trọng đối với các workload xử lý dữ liệu nhạy cảm hoặc trong các môi trường đa người thuê. Chỉ rõ ràng cho phép các đích cần thiết như Services nội bộ hoặc API bên ngoài cụ thể.

### #238. Cilium có thể thay thế kube-proxy như thế nào?
**Mức độ:** `Mid-level`

Cilium có thể triển khai logic Service trực tiếp qua eBPF mà không cần kube-proxy, quản lý load balancing và dịch địa chỉ trong kernel. Cách tiếp cận kube-proxy-free này giảm độ trễ và cải thiện hiệu suất bằng cách tránh đi qua các chuỗi iptables. Cilium hỗ trợ tất cả các loại Service và cung cấp các tính năng nâng cao như Direct Server Return và Maglev hashing để phân phối lưu lượng tối ưu.

### #239. Tác động của session affinity đối với load balancing của Service là gì?
**Mức độ:** `Mid-level`

Session affinity đảm bảo rằng các yêu cầu từ cùng một client luôn được định tuyến đến cùng một pod backend, dựa trên IP nguồn của client. Điều này rất quan trọng đối với các ứng dụng stateful yêu cầu phiên liên tục nhưng có thể tạo ra mất cân bằng tải nếu một số client tạo ra nhiều lưu lượng hơn. Affinity mặc định là None, và ClientIP có thể được cấu hình với thời gian chờ tùy chỉnh.

### #240. Làm thế nào để khắc phục sự cố kết nối giữa các pod trong Kubernetes?
**Mức độ:** `Mid-level`

Bắt đầu bằng cách xác minh rằng các pod đã được cấp phát IP và ở trạng thái Running. Kiểm tra kết nối mạng cơ bản với ping giữa các pod, sau đó kiểm tra NetworkPolicies có thể chặn lưu lượng. Kiểm tra log CNI và xác minh các tuyến với ip route trên các node. Sử dụng các công cụ như tcpdump hoặc Cilium Hubble để quan sát lưu lượng mạng. Cũng kiểm tra các quy tắc iptables hoặc IPVS tùy thuộc vào chế độ kube-proxy.

### #241. Sự khác biệt giữa plugin CNI và triển khai IPAM là gì?
**Mức độ:** `Mid-level`

Một plugin CNI quản lý cấu hình mạng pod hoàn chỉnh bao gồm giao diện, tuyến và quy tắc bảo mật, trong khi IPAM chỉ tập trung vào việc cấp phát và quản lý địa chỉ IP. Hầu hết các CNI bao gồm IPAM riêng nhưng cũng có thể sử dụng IPAM bên ngoài như host-local hoặc dhcp. IPAM có thể được tập trung với cơ sở dữ liệu chia sẻ hoặc phân tán trên các node tùy thuộc vào kiến trúc.

### #242. Làm thế nào để tối ưu hóa CoreDNS cho cluster sản xuất quy mô lớn?
**Mức độ:** `Mid-level`

Tăng bản sao CoreDNS tỷ lệ thuận với kích thước cluster và bật autoscaling theo chiều ngang. Cấu hình bộ nhớ đệm DNS với TTL phù hợp và bật negative caching để giảm các truy vấn lặp lại. Sử dụng cấu hình autopath để tối ưu hóa các tìm kiếm trong các tên miền tìm kiếm. Triển khai node-local DNS cache để giảm độ trễ bằng cách lưu cache các phân giải cục bộ trên mỗi node. Giám sát các chỉ số CoreDNS và điều chỉnh tài nguyên CPU/bộ nhớ dựa trên tải.
