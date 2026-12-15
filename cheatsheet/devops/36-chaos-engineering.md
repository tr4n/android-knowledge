# 36. Chaos Engineering

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#765** (`Senior`) — Chaos Engineering là gì?
- **#766** (`Senior`) — Nguyên tắc cơ bản của steady state hypothesis trong Chaos Engineering là gì?
- **#767** (`Senior`) — Blast radius trong bối cảnh Chaos Engineering là gì?
- **#768** (`Senior`) — Vai trò ban đầu của Chaos Monkey tại Netflix là gì?
- **#769** (`Senior`) — Sự khác biệt giữa Chaos Monkey và Chaos Gorilla trong Simian Army của Netflix là gì?
- **#770** (`Senior`) — Litmus Chaos là gì?
- **#771** (`Senior`) — Tại sao nên chạy các thử nghiệm chaos trong production thay vì chỉ trong staging?
- **#772** (`Senior`) — Gameday trong bối cảnh Chaos Engineering là gì?
- **#773** (`Senior`) — Loại tiêm lỗi nào liên quan đến việc xóa ngẫu nhiên các pod Kubernetes?
- **#774** (`Senior`) — Tại sao observability lại thiết yếu đối với Chaos Engineering?
- **#775** (`Senior`) — Những chỉ số nào quan trọng cần giám sát trong một thử nghiệm Chaos Engineering?
- **#776** (`Senior`) — Làm thế nào để giới hạn blast radius của một thử nghiệm Chaos Engineering?
- **#777** (`Senior`) — Nên áp dụng chiến lược rollback nào nếu một thử nghiệm Chaos Engineering gây ra sự suy giảm nghiêm trọng?
- **#778** (`Senior`) — Tại sao nên tổ chức gameday định kỳ với nhiều nhóm?
- **#779** (`Senior`) — Làm thế nào để tự động hóa các thử nghiệm Chaos Engineering trong một pipeline CI/CD?
- **#780** (`Senior`) — Làm thế nào để sử dụng Istio nhằm tiêm các lỗi mạng vào một service mesh?
- **#781** (`Senior`) — AWS Fault Injection Simulator (FIS) là gì?
- **#782** (`Senior`) — Làm thế nào để học hỏi hiệu quả từ các thử nghiệm chaos nhằm cải thiện khả năng phục hồi?
- **#783** (`Senior`) — Những pattern khả năng phục hồi nào có thể được kiểm chứng bằng Chaos Engineering?
- **#784** (`Senior`) — Chaos Engineering Maturity Model là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #765. Chaos Engineering là gì?
**Mức độ:** `Senior`

Chaos Engineering là một lĩnh vực thực hiện thí nghiệm trên hệ thống phân tán để xây dựng niềm tin vào khả năng của hệ thống chịu được các điều kiện hỗn loạn trong môi trường production. Cách tiếp cận chủ động này giúp xác định các điểm yếu trước khi chúng gây ra sự cố nghiêm trọng. Không giống như kiểm thử truyền thống, Chaos Engineering tập trung vào việc quan sát hành vi toàn hệ thống thay vì xác minh các thành phần riêng lẻ.

### #766. Nguyên tắc cơ bản của steady state hypothesis trong Chaos Engineering là gì?
**Mức độ:** `Senior`

Steady state hypothesis định nghĩa trạng thái bình thường của hệ thống dựa trên các chỉ số có thể quan sát được trước khi chạy một thí nghiệm chaos. Nó cho phép đo lường khách quan xem hệ thống có duy trì khả năng phục hồi trong và sau khi tiêm lỗi hay không. Nếu không có giả thuyết được định nghĩa rõ ràng này, việc xác định thí nghiệm thành công hay thất bại trở nên bất khả thi, vì không có đường cơ sở để so sánh hành vi của hệ thống.

### #767. Blast radius trong bối cảnh Chaos Engineering là gì?
**Mức độ:** `Senior`

Blast radius thể hiện phạm vi tác động tiềm năng của một thí nghiệm chaos lên hệ thống và người dùng của nó. Giới hạn blast radius là một thực hành thiết yếu để ngăn một thí nghiệm gây ra thiệt hại không tương xứng. Điều này có thể đạt được bằng cách nhắm vào một tập con các instance, giới hạn thí nghiệm theo địa lý, hoặc sử dụng feature flags để kiểm soát mức độ ảnh hưởng đến người dùng.

### #768. Vai trò ban đầu của Chaos Monkey tại Netflix là gì?
**Mức độ:** `Senior`

Chaos Monkey được Netflix phát triển để ngẫu nhiên dừng các instance máy ảo trong môi trường production trong giờ làm việc. Công cụ này buộc các nhóm kỹ thuật phải xây dựng các dịch vụ có khả năng phục hồi, có thể xử lý lỗi của từng instance riêng lẻ. Cách tiếp cận của Netflix đã cách mạng hóa ngành công nghiệp bằng cách chứng minh rằng việc cố ý tiêm lỗi vào production cải thiện khả năng phục hồi tổng thể của hệ thống.

### #769. Sự khác biệt giữa Chaos Monkey và Chaos Gorilla trong Simian Army của Netflix là gì?
**Mức độ:** `Senior`

Chaos Monkey dừng các instance riêng lẻ trong khi Chaos Gorilla mô phỏng sự cố hoàn toàn của một availability zone. Sự phân biệt này phản ánh các mức độ nghiêm trọng khác nhau trong các kịch bản sự cố. Chaos Gorilla kiểm thử khả năng của hệ thống trong việc xử lý các sự cố quy mô lớn, điều này rất quan trọng đối với các kiến trúc đa vùng. Simian Army cũng bao gồm các công cụ khác như Latency Monkey và Conformity Monkey cho các loại gián đoạn khác nhau.

### #770. Litmus Chaos là gì?
**Mức độ:** `Senior`

Litmus Chaos là một framework mã nguồn mở được thiết kế đặc biệt để điều phối các thử nghiệm chaos trên Kubernetes. Nó cung cấp các CRD (Custom Resource Definitions) gốc của Kubernetes để định nghĩa và thực thi các thử nghiệm chaos một cách khai báo. Litmus cung cấp một thư viện mở rộng gồm các thử nghiệm dựng sẵn và tích hợp tự nhiên với các quy trình GitOps và CI/CD. Nó cho phép kiểm tra khả năng phục hồi của các ứng dụng cloud-native trực tiếp trong môi trường chạy của chúng.

### #771. Tại sao nên chạy các thử nghiệm chaos trong production thay vì chỉ trong staging?
**Mức độ:** `Senior`

Môi trường staging không bao giờ tái tạo hoàn hảo production về mặt tải, cấu hình, phụ thuộc và mẫu lưu lượng. Các hành vi quan sát được trong staging có thể khác biệt đáng kể so với production. Chạy các thử nghiệm trong production với blast radius được kiểm soát cho phép kiểm tra khả năng phục hồi trong điều kiện thực tế. Cách tiếp cận này phát hiện các vấn đề mà thử nghiệm staging không thể phát hiện, chẳng hạn như các tương tác phức tạp giữa các dịch vụ dưới tải thực tế.

### #772. Gameday trong bối cảnh Chaos Engineering là gì?
**Mức độ:** `Senior`

Gameday là một sự kiện được lên kế hoạch và có cấu trúc, trong đó các nhóm cố ý mô phỏng các sự cố lớn để kiểm tra khả năng phục hồi của hệ thống và các quy trình ứng phó sự cố. Các bài tập này thường liên quan đến nhiều nhóm và kiểm tra không chỉ các khía cạnh kỹ thuật mà còn cả giao tiếp và quy trình. Gameday giúp xác định các lỗ hổng trong runbook, đào tạo các nhóm cho tình huống khủng hoảng và cải thiện sự phối hợp giữa các nhóm. Chúng mang lại cơ hội quý giá để cùng nhau học hỏi từ các kịch bản sự cố phức tạp.

### #773. Loại tiêm lỗi nào liên quan đến việc xóa ngẫu nhiên các pod Kubernetes?
**Mức độ:** `Senior`

Pod kill là một kiểu tiêm lỗi đột ngột chấm dứt các pod Kubernetes để kiểm tra khả năng tự phục hồi của Deployments và StatefulSets. Kỹ thuật này xác minh rằng các cơ chế self-healing của Kubernetes hoạt động chính xác và rằng các ứng dụng có thể xử lý việc khởi động lại bất ngờ. Pod kill cũng kiểm tra tính bền vững của dữ liệu, việc xử lý các kết nối đang hoạt động và khả năng của hệ thống trong việc duy trì dịch vụ trong quá trình tái tạo pod.

### #774. Tại sao observability lại thiết yếu đối với Chaos Engineering?
**Mức độ:** `Senior`

Nếu không có observability mạnh mẽ, không thể đo lường tác động của các thử nghiệm chaos và xác minh steady state hypothesis. Observability cung cấp các số liệu, log và trace cần thiết để hiểu cách hệ thống phản ứng với các sự cố được tiêm vào. Nó cho phép phát hiện nhanh các suy giảm, xác định nguyên nhân gốc rễ và quyết định có nên dừng thử nghiệm hay không. Một stack observability hoàn chỉnh bao gồm số liệu nghiệp vụ, số liệu kỹ thuật và distributed tracing là điều thiết yếu cho các thử nghiệm chaos hiệu quả.

### #775. Những chỉ số nào quan trọng cần giám sát trong một thử nghiệm Chaos Engineering?
**Mức độ:** `Senior`

Các chỉ số quan trọng kết hợp các chỉ báo kỹ thuật như độ trễ, tỷ lệ lỗi và mức bão hòa tài nguyên với các chỉ số kinh doanh như tỷ lệ chuyển đổi và doanh thu. Cách tiếp cận toàn diện này cho phép phát hiện cả sự suy giảm kỹ thuật lẫn tác động thực tế đến người dùng và hoạt động kinh doanh. Các SLI (Service Level Indicators) được định nghĩa trong SLO cần được giám sát ưu tiên. Việc giám sát các phụ thuộc bên ngoài và hàng đợi tin nhắn cũng quan trọng để phát hiện các hiệu ứng dây chuyền.

### #776. Làm thế nào để giới hạn blast radius của một thử nghiệm Chaos Engineering?
**Mức độ:** `Senior`

Giới hạn blast radius bao gồm việc nhắm vào một tập hợp con được kiểm soát của hệ thống, chẳng hạn như một tỷ lệ phần trăm các instance, một khu vực địa lý cụ thể, hoặc một phân khúc người dùng thông qua feature flags. Cách tiếp cận này cho phép quan sát tác động của sự cố mà không ảnh hưởng đến toàn bộ người dùng. Cũng có thể sử dụng canary deployments, traffic shadowing hoặc blue-green environments. Blast radius nên được tăng dần khi niềm tin vào khả năng phục hồi của hệ thống tăng lên.

### #777. Nên áp dụng chiến lược rollback nào nếu một thử nghiệm Chaos Engineering gây ra sự suy giảm nghiêm trọng?
**Mức độ:** `Senior`

Rollback phải được thực hiện ngay lập tức và tự động ngay khi các chỉ số vi phạm các ngưỡng được định nghĩa trong steady state hypothesis. Các thử nghiệm Chaos Engineering phải bao gồm các cơ chế circuit breaker tự động dừng việc tiêm lỗi nếu các SLO bị đe dọa. Các playbook được chuẩn bị sẵn là điều cần thiết để nhanh chóng khôi phục hệ thống về trạng thái bình thường. Khả năng rollback nhanh chóng là một phần không thể thiếu trong việc thiết kế một thử nghiệm Chaos Engineering có trách nhiệm.

### #778. Tại sao nên tổ chức gameday định kỳ với nhiều nhóm?
**Mức độ:** `Senior`

Gameday đa nhóm không chỉ kiểm tra khả năng phục hồi kỹ thuật mà còn cả các quy trình giao tiếp, phối hợp và leo thang giữa các nhóm. Chúng làm lộ ra các silo tổ chức và những thiếu sót trong runbook. Các bài tập này huấn luyện các nhóm xử lý các sự cố phức tạp liên quan đến nhiều dịch vụ. Việc tổ chức gameday định kỳ giúp duy trì các kỹ năng ứng phó sự cố luôn cập nhật và củng cố văn hóa phục hồi của tổ chức. Chúng cũng là một khoảnh khắc học tập tập thể quý giá.

### #779. Làm thế nào để tự động hóa các thử nghiệm Chaos Engineering trong một pipeline CI/CD?
**Mức độ:** `Senior`

Việc tự động hóa các thử nghiệm Chaos Engineering trong CI/CD bao gồm tích hợp các chaos test như những bước xác thực sau khi triển khai, tương tự như integration test. Có thể sử dụng các công cụ như Litmus Chaos với các ChaosEngines khai báo được quản lý phiên bản trong Git. Các thử nghiệm nên được kích hoạt tự động sau mỗi lần triển khai trong môi trường tiền sản xuất hoặc sản xuất với blast radius hạn chế. Kết quả nên làm pipeline thất bại nếu steady state hypothesis không được đáp ứng, qua đó ngăn chặn việc rollout đầy đủ các phiên bản không có khả năng phục hồi.

### #780. Làm thế nào để sử dụng Istio nhằm tiêm các lỗi mạng vào một service mesh?
**Mức độ:** `Senior`

Istio cho phép tiêm lỗi mạng thông qua VirtualService resources bằng cách định nghĩa các fault injection rules như delays (độ trễ) và aborts (lỗi HTTP). Cách tiếp cận ở cấp service mesh này không xâm lấn vì không yêu cầu sửa đổi mã ứng dụng. Fault injection của Istio có thể nhắm vào các route cụ thể, các header cụ thể hoặc tỷ lệ phần trăm lưu lượng. Chúng cho phép kiểm tra khả năng phục hồi của timeout, retry và circuit breaker được cấu hình trong mesh mà không cần triển khai thêm mã.

### #781. AWS Fault Injection Simulator (FIS) là gì?
**Mức độ:** `Senior`

AWS FIS là một dịch vụ được quản lý cho phép điều phối các thử nghiệm chaos trên hạ tầng AWS một cách có kiểm soát và an toàn. Nó cung cấp các template hành động dựng sẵn để tiêm các lỗi phổ biến như chấm dứt instance EC2, throttling API hoặc gián đoạn mạng. FIS tích hợp với CloudWatch để giám sát và cho phép định nghĩa các stop conditions tự động dừng thử nghiệm nếu vượt qua một số ngưỡng nhất định. Dịch vụ này giúp việc áp dụng Chaos Engineering trên AWS trở nên dễ dàng mà không cần phát triển công cụ tùy chỉnh.

### #782. Làm thế nào để học hỏi hiệu quả từ các thử nghiệm chaos nhằm cải thiện khả năng phục hồi?
**Mức độ:** `Senior`

Việc học hỏi hiệu quả đòi hỏi phải ghi chép tỉ mỉ từng thử nghiệm cùng với các giả thuyết, quan sát và sự cố được phát hiện trong một chaos engineering repository tập trung. Các post-mortem không đổ lỗi phải xác định nguyên nhân gốc rễ và tạo ra các action item cụ thể để cải thiện khả năng phục hồi. Kết quả nên được chia sẻ rộng rãi trong toàn tổ chức để phổ biến những bài học. Sự tiến triển của khả năng phục hồi theo thời gian nên được đo lường bằng cách lặp lại cùng các thử nghiệm và theo dõi những cải tiến được thực hiện dựa trên các insight đã phát hiện.

### #783. Những pattern khả năng phục hồi nào có thể được kiểm chứng bằng Chaos Engineering?
**Mức độ:** `Senior`

Chaos Engineering cho phép kiểm chứng việc triển khai đúng đắn các pattern như circuit breaker dừng các lời gọi đến những dịch vụ bị lỗi, retry với exponential backoff xử lý các lỗi tạm thời, và timeout phù hợp ngăn chặn các chuỗi độ trễ. Nó cũng kiểm tra bulkhead cô lập các pool tài nguyên, fallback cung cấp phản hồi suy giảm, và health check nhanh chóng phát hiện các instance không khỏe mạnh. Cùng nhau, các pattern này hình thành kiến trúc khả năng phục hồi của một hệ thống phân tán hiện đại.

### #784. Chaos Engineering Maturity Model là gì?
**Mức độ:** `Senior`

Chaos Engineering Maturity Model mô tả các mức độ trưởng thành khác nhau trong việc áp dụng Chaos Engineering trong một tổ chức, trải dài từ các thử nghiệm thủ công ad-hoc đến tự động hóa hoàn toàn được tích hợp vào CI/CD với continuous verification. Các mức độ thường tiến triển từ các bài kiểm tra đơn giản trên staging đến các thử nghiệm trên production, sau đó đến các gameday định kỳ, và cuối cùng đến một văn hóa nơi chaos được tích hợp mặc định trong mọi quy trình. Mô hình này giúp các tổ chức đánh giá vị trí hiện tại và lập kế hoạch cho sự tiến bộ hướng tới khả năng phục hồi trưởng thành và có hệ thống.
