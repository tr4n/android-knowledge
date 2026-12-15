# 32. Disaster Recovery & Backup

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#679** (`Senior`) — RPO (Recovery Point Objective) là gì trong bối cảnh disaster recovery?
- **#680** (`Senior`) — RTO (Recovery Time Objective) đại diện cho điều gì trong một chiến lược DR?
- **#681** (`Senior`) — Sự khác biệt chính giữa full backup và incremental backup là gì?
- **#682** (`Senior`) — Snapshot là gì trong bối cảnh các chiến lược backup?
- **#683** (`Senior`) — Sự khác biệt giữa kiến trúc active-active và active-passive cho high availability là gì?
- **#684** (`Senior`) — Failover tự động là gì và khi nào nên sử dụng nó?
- **#685** (`Senior`) — Trong một kịch bản disaster recovery, chiến lược backup nào mang lại RTO tốt nhất cho một cơ sở dữ liệu quan trọng?
- **#686** (`Senior`) — Vai trò của health checks trong một chiến lược disaster recovery là gì?
- **#687** (`Senior`) — Sự khác biệt giữa disaster recovery và high availability là gì?
- **#688** (`Senior`) — Chiến lược failback là gì và tại sao nó quan trọng?
- **#689** (`Senior`) — Trong một triển khai multi-region AWS, cách tiếp cận nào đảm bảo RPO tốt nhất cho một ứng dụng quan trọng?
- **#690** (`Senior`) — Chiến lược pilot light là gì trong bối cảnh disaster recovery trên cloud?
- **#691** (`Senior`) — DNS failover hoạt động như thế nào trong một kiến trúc multi-region?
- **#692** (`Senior`) — Sự khác biệt giữa warm standby và hot standby là gì?
- **#693** (`Senior`) — Chiến lược lưu giữ backup nào được khuyến nghị để đáp ứng các yêu cầu tuân thủ?
- **#694** (`Senior`) — Replication cross-region cải thiện khả năng phục hồi của một ứng dụng như thế nào?
- **#695** (`Senior`) — Trong một bài kiểm tra disaster recovery, việc khôi phục thất bại với lỗi permission. Nguyên nhân nào có khả năng nhất?
- **#696** (`Senior`) — DR gameday là gì và tại sao việc tổ chức nó thường xuyên lại quan trọng?
- **#697** (`Senior`) — Làm thế nào để tối ưu chi phí của một hạ tầng disaster recovery trên cloud mà không ảnh hưởng đến RTO?
- **#698** (`Senior`) — Trong một kiến trúc multi-cloud, đâu là những thách thức chính khi triển khai một chiến lược disaster recovery hiệu quả?

---

## Câu hỏi & Câu trả lời nhanh

### #679. RPO (Recovery Point Objective) là gì trong bối cảnh disaster recovery?
**Mức độ:** `Senior`

RPO định nghĩa lượng dữ liệu tối đa mà một tổ chức có thể chấp nhận mất trong một thảm họa, thường được biểu thị bằng phút hoặc giờ. RPO 1 giờ có nghĩa là backup phải được thực hiện ít nhất mỗi giờ để giới hạn mất dữ liệu trong khung thời gian đó. Các chiến lược để đạt RPO thấp bao gồm backup liên tục (CDC), snapshot thường xuyên, hoặc replication đồng bộ để đạt RPO gần bằng không trong các hệ thống quan trọng.

### #680. RTO (Recovery Time Objective) đại diện cho điều gì trong một chiến lược DR?
**Mức độ:** `Senior`

RTO tương ứng với thời gian tối đa có thể chấp nhận để khôi phục một dịch vụ sau sự cố trước khi tác động đến hoạt động kinh doanh trở nên không thể chấp nhận. Ví dụ, RTO 4 giờ có nghĩa là dịch vụ phải được khôi phục trong khoảng thời gian này. RTO ảnh hưởng trực tiếp đến lựa chọn kiến trúc DR: RTO ngắn đòi hỏi các giải pháp như hot standby hoặc active-active, trong khi RTO dài hơn có thể sử dụng các cách tiếp cận ít tốn kém hơn như pilot light hoặc cold backup.

### #681. Sự khác biệt chính giữa full backup và incremental backup là gì?
**Mức độ:** `Senior`

Full backup sao chép toàn bộ dữ liệu mỗi lần thực thi, trong khi incremental backup chỉ lưu dữ liệu đã thay đổi kể từ lần backup gần nhất (full hoặc incremental). Incremental backup nhanh hơn và tiêu tốn ít dung lượng hơn, nhưng việc khôi phục phức tạp hơn vì cần full backup gần nhất cộng với tất cả các incremental. Một chiến lược phổ biến kết hợp full backup hàng tuần với incremental hàng ngày để cân bằng hiệu năng và sự dễ dàng khi khôi phục.

### #682. Snapshot là gì trong bối cảnh các chiến lược backup?
**Mức độ:** `Senior`

Snapshot là một bản sao tức thời của trạng thái một volume lưu trữ hoặc một hệ thống tại một thời điểm cụ thể, được tạo mà không làm gián đoạn hoạt động. Snapshot thường sử dụng kỹ thuật copy-on-write để giảm thiểu tác động đến hiệu năng và dung lượng đĩa. Chúng cho phép khôi phục nhanh về các thời điểm cụ thể và đặc biệt hữu ích cho cơ sở dữ liệu và máy ảo. Tuy nhiên, snapshot riêng lẻ không tạo thành một chiến lược backup hoàn chỉnh vì chúng nằm trên cùng một hạ tầng.

### #683. Sự khác biệt giữa kiến trúc active-active và active-passive cho high availability là gì?
**Mức độ:** `Senior`

Trong active-active, tất cả các instance đồng thời xử lý lưu lượng, mang lại việc sử dụng tài nguyên tốt hơn và hiệu năng cao hơn. Trong active-passive, chỉ instance chính xử lý lưu lượng trong khi instance phụ ở chế độ standby và chỉ kích hoạt khi xảy ra sự cố. Active-active đòi hỏi đồng bộ hai chiều và quản lý xung đột phức tạp, nhưng loại bỏ tài nguyên không sử dụng. Active-passive đơn giản hơn để triển khai nhưng lãng phí 50% công suất và có thời gian failover dài hơn.

### #684. Failover tự động là gì và khi nào nên sử dụng nó?
**Mức độ:** `Senior`

Failover tự động phát hiện sự cố qua health checks và tự động chuyển lưu lượng sang các instance dự phòng mà không cần con người can thiệp. Cách tiếp cận này giảm thiểu RTO và loại bỏ độ trễ liên quan đến leo thang và ra quyết định. Nó thiết yếu cho các dịch vụ quan trọng cần khả dụng 24/7 như hệ thống thanh toán hoặc ứng dụng y tế. Tuy nhiên, nó đòi hỏi cơ chế phát hiện mạnh mẽ để tránh dương tính giả có thể gây ra các lần failover không cần thiết và mất ổn định.

### #685. Trong một kịch bản disaster recovery, chiến lược backup nào mang lại RTO tốt nhất cho một cơ sở dữ liệu quan trọng?
**Mức độ:** `Senior`

Replication đồng bộ đến một instance hot standby mang lại RTO tốt nhất vì instance phụ đã hoạt động và được đồng bộ theo thời gian thực. Failover chỉ cần thay đổi DNS hoặc load balancer, thường trong vài giây hoặc vài phút. Backup truyền thống (full, incremental) đòi hỏi khôi phục hoàn toàn có thể mất hàng giờ. Pilot light giảm RTO so với backup, nhưng vẫn cần khởi động và cấu hình hạ tầng, mất nhiều thời gian hơn hot standby.

### #686. Vai trò của health checks trong một chiến lược disaster recovery là gì?
**Mức độ:** `Senior`

Health checks chủ động phát hiện sự cố bằng cách liên tục giám sát trạng thái dịch vụ và tự động kích hoạt cơ chế failover khi phát hiện bất thường. Chúng phải xác minh không chỉ tính khả dụng của dịch vụ mà còn khả năng xử lý đúng các yêu cầu. Health checks được cấu hình tốt bao gồm các timeout phù hợp, ngưỡng dung sai, và kiểm tra đa cấp (mạng, ứng dụng, cơ sở dữ liệu). Các check quá nhạy gây ra dương tính giả, trong khi các check không đủ sẽ làm chậm việc phát hiện sự cố thực sự.

### #687. Sự khác biệt giữa disaster recovery và high availability là gì?
**Mức độ:** `Senior`

High availability (HA) nhằm duy trì hoạt động dịch vụ liên tục thông qua dự phòng và failover tự động, thường hướng đến uptime 99,9% trở lên. Disaster recovery (DR) liên quan đến khả năng khôi phục dịch vụ sau một sự kiện thảm họa lớn (hỏa hoạn, lũ lụt, tấn công mạng). HA xử lý các sự cố phổ biến và có thể dự đoán, trong khi DR giải quyết các kịch bản mất hoàn toàn một datacenter. Một kiến trúc hoàn chỉnh cần cả hai: HA cho các sự cố hàng ngày và DR cho các thảm họa hiếm gặp nhưng nghiêm trọng.

### #688. Chiến lược failback là gì và tại sao nó quan trọng?
**Mức độ:** `Senior`

Failback là quá trình quay trở lại site chính sau khi vấn đề gây ra failover đã được giải quyết. Một chiến lược failback được lập kế hoạch tốt tránh mất dữ liệu khi quay về và giảm thiểu gián đoạn dịch vụ. Failback có thể tự động hoặc thủ công tùy theo mức độ quan trọng và độ phức tạp. Việc kiểm tra failback thường xuyên là rất quan trọng vì hoạt động vô thời hạn trên site dự phòng làm tăng rủi ro (chi phí, hiệu năng giảm, thiếu dự phòng). Failback thường đòi hỏi đồng bộ lại dữ liệu và xác thực kỹ lưỡng.

### #689. Trong một triển khai multi-region AWS, cách tiếp cận nào đảm bảo RPO tốt nhất cho một ứng dụng quan trọng?
**Mức độ:** `Senior`

Replication đồng bộ cross-region với Aurora Global Database hoặc DynamoDB Global Tables mang lại RPO tốt nhất (gần bằng không) vì mỗi lần ghi được sao chép theo thời gian thực đến tất cả các vùng trước khi xác nhận giao dịch. Backup tự động hàng ngày mang lại RPO tối đa 24 giờ. Snapshot thủ công hàng tuần có thể mất tới 7 ngày dữ liệu. Replication bất đồng bộ cải thiện RPO nhưng có độ trễ lan truyền (vài giây đến vài phút), điều này có thể gây mất dữ liệu nhẹ trong một thảm họa.

### #690. Chiến lược pilot light là gì trong bối cảnh disaster recovery trên cloud?
**Mức độ:** `Senior`

Pilot light duy trì một phiên bản tối thiểu của môi trường luôn hoạt động trong vùng backup (thường chỉ là cơ sở dữ liệu được replicate và các thành phần quan trọng), sẵn sàng được mở rộng nhanh chóng khi xảy ra thảm họa. Cách tiếp cận này giảm chi phí so với hot standby trong khi mang lại RTO hợp lý (vài phút đến vài giờ). Khi xảy ra thảm họa, chỉ cần provisioning các server ứng dụng và chuyển hướng lưu lượng. Pilot light lý tưởng cho các ứng dụng có ràng buộc RTO vừa phải cần tối ưu chi phí DR.

### #691. DNS failover hoạt động như thế nào trong một kiến trúc multi-region?
**Mức độ:** `Senior`

DNS failover sử dụng health checks để giám sát tính khả dụng của site chính và tự động chuyển hướng lưu lượng sang site phụ bằng cách sửa đổi các bản ghi DNS khi phát hiện sự cố. Các dịch vụ như Route 53 hỗ trợ routing policies (failover, geolocation, latency-based) và health checks chủ động. Nhược điểm chính là độ trễ lan truyền DNS và cache TTL có thể trì hoãn failover vài phút. Để giảm thiểu độ trễ này, nên sử dụng TTL ngắn (60 giây) và health checks thường xuyên, mặc dù điều này làm tăng số truy vấn DNS.

### #692. Sự khác biệt giữa warm standby và hot standby là gì?
**Mức độ:** `Senior`

Hot standby duy trì một hạ tầng hoàn chỉnh và hoạt động đầy đủ, replicate tất cả dữ liệu theo thời gian thực, cho phép failover gần như tức thời (RTO từ vài giây đến vài phút). Warm standby cũng duy trì hạ tầng hoàn chỉnh nhưng với công suất giảm (scaled-down) và cần scale-up khi failover, dẫn đến RTO từ vài phút đến một giờ. Hot standby mang lại RTO tốt nhất nhưng chi phí gấp 2 lần, trong khi warm standby cân bằng chi phí và hiệu năng cho nhu cầu RTO vừa phải.

### #693. Chiến lược lưu giữ backup nào được khuyến nghị để đáp ứng các yêu cầu tuân thủ?
**Mức độ:** `Senior`

Chiến lược 3-2-1 khuyến nghị giữ 3 bản sao dữ liệu trên 2 phương tiện khác nhau với 1 bản sao off-site (ngoài site). Cách tiếp cận này bảo vệ khỏi lỗi phần cứng, hỏng dữ liệu, lỗi con người và thảm họa cục bộ. Để tuân thủ quy định (GDPR, SOX, HIPAA), thường cần thêm backup bất biến (write-once-read-many) và lưu giữ lâu dài (7 năm đối với một số dữ liệu tài chính). Các chính sách thường bao gồm backup hàng ngày giữ 30 ngày, hàng tuần giữ 12 tháng và hàng tháng giữ 7 năm.

### #694. Replication cross-region cải thiện khả năng phục hồi của một ứng dụng như thế nào?
**Mức độ:** `Senior`

Replication cross-region bảo vệ khỏi các sự cố toàn vùng (thiên tai, mất điện diện rộng, lỗi hạ tầng cloud) bằng cách duy trì các bản sao dữ liệu được đồng bộ ở các vùng địa lý khác nhau. Nó cũng giảm độ trễ cho người dùng toàn cầu thông qua các lần đọc cục bộ. Tuy nhiên, replication cross-region làm tăng chi phí (truyền dữ liệu, lưu trữ trùng lặp) và độ phức tạp (quản lý xung đột, eventual consistency). Các dịch vụ được quản lý như Aurora Global Database hoặc Cosmos DB đơn giản hóa việc triển khai này với RPO/RTO tối ưu.

### #695. Trong một bài kiểm tra disaster recovery, việc khôi phục thất bại với lỗi permission. Nguyên nhân nào có khả năng nhất?
**Mức độ:** `Senior`

Lỗi permission trong quá trình khôi phục thường xuất phát từ credentials hoặc IAM roles bị thiếu hoặc hết hạn trong môi trường backup. Backup thường được tạo với quyền của site chính, nhưng site backup cần các policy IAM riêng để truy cập backup cross-region. Giải pháp: xác minh các IAM role tồn tại trong vùng DR, xác thực các policy S3 bucket để cho phép khôi phục cross-account/cross-region, và thường xuyên kiểm tra các quy trình khôi phục với credentials DR thực, không phải của production.

### #696. DR gameday là gì và tại sao việc tổ chức nó thường xuyên lại quan trọng?
**Mức độ:** `Senior`

DR gameday là một bài tập mô phỏng thảm họa trong đó các đội thực thi các quy trình disaster recovery trong điều kiện thực tế để xác thực tính hiệu quả của chúng. Các bài kiểm tra này xác định các lỗ hổng trong tài liệu, lỗi cấu hình, các dependency bị thiếu và các vấn đề về kỹ năng trước khi xảy ra thảm họa thực sự. Gameday nên được tổ chức ít nhất hàng quý và bao gồm các kịch bản đa dạng (lỗi vùng, hỏng dữ liệu, tấn công mạng). Chúng cải thiện sự tự tin của đội ngũ và đảm bảo RTO/RPO lý thuyết thực sự có thể đạt được.

### #697. Làm thế nào để tối ưu chi phí của một hạ tầng disaster recovery trên cloud mà không ảnh hưởng đến RTO?
**Mức độ:** `Senior`

Một số chiến lược tối ưu chi phí DR trong khi vẫn duy trì RTO: sử dụng instance spot hoặc reserved cho hạ tầng standby, triển khai tiered storage (S3 Glacier cho lưu trữ, S3 Standard cho backup gần đây), tự động scale-down các tài nguyên không quan trọng ngoài giờ làm việc, và chọn chiến lược DR phù hợp với RTO thực tế (pilot light thay vì hot standby nếu RTO 1 giờ là chấp nhận được). Snapshot incremental giảm đáng kể chi phí lưu trữ. Cuối cùng, kiểm tra và xác thực thường xuyên giúp xác định các tài nguyên được provisioning quá mức.

### #698. Trong một kiến trúc multi-cloud, đâu là những thách thức chính khi triển khai một chiến lược disaster recovery hiệu quả?
**Mức độ:** `Senior`

Các thách thức lớn của DR multi-cloud bao gồm: quản lý sự không đồng nhất của API và dịch vụ (S3 vs Azure Blob vs GCS), độ phức tạp của việc điều phối failover giữa các provider khác nhau, thiếu replication cross-cloud gốc đòi hỏi công cụ bên thứ ba, chi phí truyền dữ liệu cao giữa các cloud (egress fees), và độ phức tạp vận hành tăng lên để duy trì chuyên môn trên nhiều nền tảng. Lợi ích là sự độc lập khỏi một nhà cung cấp duy nhất và bảo vệ khỏi các sự cố lớn của một provider. Giải pháp: sử dụng công cụ trừu tượng hóa (Terraform, Kubernetes), tối đa hóa tự động hóa, ưu tiên các dịch vụ tương thích.
