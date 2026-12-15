# 22. Alerting & Incident Response

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#463** (`Mid-level`) — Runbook trong ngữ cảnh DevOps là gì?
- **#464** (`Mid-level`) — Paging trong ngữ cảnh quản lý sự cố là gì?
- **#465** (`Mid-level`) — Postmortem trong ngữ cảnh quản lý sự cố là gì?
- **#466** (`Mid-level`) — Sự khác biệt giữa event và incident là gì?
- **#467** (`Mid-level`) — MTTA (Mean Time To Acknowledge) có nghĩa là gì?
- **#468** (`Mid-level`) — MTTR (Mean Time To Resolve) có nghĩa là gì?
- **#469** (`Mid-level`) — Mục tiêu chính của một chính sách escalation là gì?
- **#470** (`Mid-level`) — Lợi ích chính của việc sử dụng nhiều mức độ nghiêm trọng cho cảnh báo là gì?
- **#471** (`Mid-level`) — Mệt mỏi cảnh báo (alert fatigue) là gì và làm thế nào để giảm nó?
- **#472** (`Mid-level`) — Incident Commander đóng vai trò gì trong một sự cố lớn?
- **#473** (`Mid-level`) — Tại sao nên áp dụng cách tiếp cận blameless trong postmortem?
- **#474** (`Mid-level`) — Làm thế nào để tổ chức một lịch on-call hiệu quả?
- **#475** (`Mid-level`) — Cách tiếp cận tốt nhất để tạo các cảnh báo có thể hành động là gì?
- **#476** (`Mid-level`) — Khi nào nên escalation một sự cố lên cấp hỗ trợ tiếp theo?
- **#477** (`Mid-level`) — Chiến lược nào nên được áp dụng cho việc troubleshooting ban đầu một cảnh báo độ trễ cao?
- **#478** (`Mid-level`) — Làm thế nào để xác định xem một cảnh báo là dương tính giả hay là một vấn đề thực sự?
- **#479** (`Mid-level`) — Những yếu tố thiết yếu nào nên được ghi lại trong một postmortem?
- **#480** (`Mid-level`) — Làm thế nào để xử lý giao tiếp bên ngoài trong một sự cố lớn ảnh hưởng đến khách hàng?
- **#481** (`Mid-level`) — Sự khác biệt giữa cảnh báo dựa trên triệu chứng và cảnh báo dựa trên nguyên nhân là gì?
- **#482** (`Mid-level`) — Làm thế nào để đo lường hiệu quả tổng thể của chương trình quản lý sự cố?

---

## Câu hỏi & Câu trả lời nhanh

### #463. Runbook trong ngữ cảnh DevOps là gì?
**Mức độ:** `Mid-level`

Runbook là một tài liệu vận hành chứa các quy trình chuẩn hóa để xử lý sự cố hoặc các tác vụ bảo trì lặp lại. Nó cho phép các nhóm on-call tuân theo các bước được xác định trước và đã được xác thực để giải quyết nhanh chóng các vấn đề đã biết, do đó giảm thời gian giải quyết và lỗi của con người. Runbook có thể là thủ công hoặc tự động và là một yếu tố cơ bản của quản lý sự cố.

### #464. Paging trong ngữ cảnh quản lý sự cố là gì?
**Mức độ:** `Mid-level`

Paging là cơ chế cảnh báo thông báo cho các kỹ sư on-call khi xảy ra sự cố nghiêm trọng. Hệ thống này sử dụng nhiều kênh giao tiếp như SMS, cuộc gọi điện thoại hoặc các ứng dụng chuyên dụng để đảm bảo người chịu trách nhiệm được cảnh báo nhanh chóng, ngay cả ngoài giờ làm việc. Một hệ thống paging tốt bao gồm các chính sách escalation tự động nếu người đầu tiên không phản hồi.

### #465. Postmortem trong ngữ cảnh quản lý sự cố là gì?
**Mức độ:** `Mid-level`

Postmortem là một phân tích hồi cứu được thực hiện sau một sự cố quan trọng. Mục tiêu của nó là hiểu các nguyên nhân gốc rễ của sự cố, ghi lại dòng thời gian của các sự kiện, xác định các hành động khắc phục và chia sẻ bài học với nhóm. Một postmortem hiệu quả áp dụng cách tiếp cận blameless, tập trung vào việc cải thiện hệ thống và quy trình thay vì trách nhiệm cá nhân.

### #466. Sự khác biệt giữa event và incident là gì?
**Mức độ:** `Mid-level`

Event là bất kỳ thay đổi trạng thái nào có thể quan sát được trong hệ thống, chẳng hạn như khởi động lại dịch vụ hoặc tăng đột biến CPU. Incident là một event gây ra sự suy giảm hoặc gián đoạn dịch vụ cần can thiệp. Tất cả các incident đều là event, nhưng không phải tất cả event đều là incident. Sự phân biệt này giúp lọc nhiễu và tập trung nỗ lực vào các tình huống thực sự ảnh hưởng đến người dùng.

### #467. MTTA (Mean Time To Acknowledge) có nghĩa là gì?
**Mức độ:** `Mid-level`

MTTA đo thời gian trung bình giữa thời điểm cảnh báo được kích hoạt và thời điểm một kỹ sư xác nhận nó. Chỉ số này rất quan trọng để đánh giá hiệu quả của hệ thống paging và khả năng phản hồi của nhóm on-call. MTTA cao có thể chỉ ra các vấn đề về định tuyến cảnh báo, mệt mỏi cảnh báo hoặc các quy trình on-call được xác định kém. Giảm MTTA đóng góp trực tiếp vào việc giảm tổng thời gian giải quyết sự cố.

### #468. MTTR (Mean Time To Resolve) có nghĩa là gì?
**Mức độ:** `Mid-level`

MTTR đo thời gian trung bình giữa khi bắt đầu sự cố và giải quyết hoàn toàn. Chỉ số này là một chỉ báo quan trọng về khả năng khôi phục dịch vụ của nhóm. MTTR tốt phụ thuộc vào nhiều yếu tố: chất lượng runbook, hiệu quả hệ thống alerting, kỹ năng nhóm on-call và chất lượng observability. Cải thiện MTTR thường là mục tiêu chính của các sáng kiến SRE.

### #469. Mục tiêu chính của một chính sách escalation là gì?
**Mức độ:** `Mid-level`

Một chính sách escalation định nghĩa các quy tắc để chuyển trách nhiệm sự cố lên các cấp cao hơn khi người phản hồi đầu tiên không thể giải quyết vấn đề hoặc không phản hồi trong khung thời gian xác định. Nó đảm bảo rằng không có sự cố nghiêm trọng nào bị bỏ qua và các nguồn lực thích hợp được huy động dần dần. Một chính sách escalation tốt bao gồm timeout rõ ràng, nhiều đường dẫn escalation và các liên hệ dự phòng.

### #470. Lợi ích chính của việc sử dụng nhiều mức độ nghiêm trọng cho cảnh báo là gì?
**Mức độ:** `Mid-level`

Sử dụng nhiều mức độ nghiêm trọng cho phép ưu tiên các phản hồi dựa trên tác động thực tế đến dịch vụ. Cảnh báo nghiêm trọng kích hoạt phản hồi ngay lập tức với paging, trong khi cảnh báo có mức độ nghiêm trọng thấp hơn có thể được xử lý trong giờ làm việc. Cấu trúc phân cấp này giảm mệt mỏi cảnh báo, tối ưu hóa việc sử dụng tài nguyên on-call và đảm bảo các sự cố quan trọng nhất nhận được sự chú ý thích hợp.

### #471. Mệt mỏi cảnh báo (alert fatigue) là gì và làm thế nào để giảm nó?
**Mức độ:** `Mid-level`

Mệt mỏi cảnh báo xảy ra khi các nhóm nhận được quá nhiều cảnh báo, làm giảm sự chú ý của họ và có thể dẫn đến việc bỏ qua các cảnh báo quan trọng. Để giảm nó, việc loại bỏ các cảnh báo không thể hành động, nhóm các cảnh báo có liên quan, tinh chỉnh các ngưỡng để tránh dương tính giả và đảm bảo mỗi cảnh báo có quy trình giải quyết rõ ràng là cần thiết. Chất lượng được ưu tiên hơn số lượng trong alerting.

### #472. Incident Commander đóng vai trò gì trong một sự cố lớn?
**Mức độ:** `Mid-level`

Incident Commander chịu trách nhiệm điều phối tổng thể việc phản hồi sự cố lớn. Họ không trực tiếp giải quyết vấn đề kỹ thuật mà điều phối các nỗ lực của nhóm, đưa ra các quyết định chiến lược, quản lý giao tiếp với các bên liên quan và đảm bảo các nguồn lực cần thiết được huy động. Vai trò này cho phép các chuyên gia kỹ thuật tập trung vào việc giải quyết trong khi việc điều phối được xử lý tập trung.

### #473. Tại sao nên áp dụng cách tiếp cận blameless trong postmortem?
**Mức độ:** `Mid-level`

Cách tiếp cận blameless tập trung vào các lỗi hệ thống thay vì lỗi cá nhân. Nó khuyến khích các thành viên trong nhóm chia sẻ trung thực những gì đã xảy ra mà không sợ bị trả thù. Điều này giúp xác định các nguyên nhân gốc rễ thực sự, cải thiện các quy trình và biện pháp bảo vệ, đồng thời tạo ra văn hóa học hỏi liên tục. Các tổ chức thực hành postmortem blameless thường có khả năng phục hồi và đổi mới hơn.

### #474. Làm thế nào để tổ chức một lịch on-call hiệu quả?
**Mức độ:** `Mid-level`

Một lịch on-call hiệu quả phân bổ tải đều cho các thành viên trong nhóm đồng thời đảm bảo phạm vi bao phủ liên tục. Khuyến nghị giới hạn ca làm việc tối đa một tuần, cung cấp thời gian nghỉ ngơi sau các vòng luân chuyển tích cực, có ít nhất hai người mỗi ca (chính và phụ) và ghi lại các trách nhiệm rõ ràng. Bồi thường cho thời gian on-call cũng phải công bằng để duy trì động lực.

### #475. Cách tiếp cận tốt nhất để tạo các cảnh báo có thể hành động là gì?
**Mức độ:** `Mid-level`

Một cảnh báo có thể hành động phải chỉ rõ vấn đề được phát hiện, tác động tiềm tàng của nó và các bước chẩn đoán hoặc giải quyết đầu tiên. Nó phải được liên kết với một runbook hoặc tài liệu liên quan. Các cảnh báo kích hoạt khi không thể hoặc không cần thiết có hành động nào nên được tránh. Mỗi cảnh báo phải trả lời câu hỏi: người on-call nên làm gì khi nhận được thông báo này?

### #476. Khi nào nên escalation một sự cố lên cấp hỗ trợ tiếp theo?
**Mức độ:** `Mid-level`

Escalation phù hợp khi vấn đề vượt quá kỹ năng hoặc quyền hạn của cấp hiện tại, khi các nỗ lực giải quyết ban đầu đã thất bại sau một thời gian xác định, hoặc khi tác động của sự cố tăng lên. Nó cũng phù hợp để escalate nếu cần thêm nguồn lực hoặc nếu tình huống yêu cầu các quyết định chiến lược. Escalation sớm thường được ưu tiên hơn so với giải quyết muộn.

### #477. Chiến lược nào nên được áp dụng cho việc troubleshooting ban đầu một cảnh báo độ trễ cao?
**Mức độ:** `Mid-level`

Troubleshooting một cảnh báo độ trễ bắt đầu bằng việc xác định phạm vi của vấn đề: nó là toàn cục hay khu trú với một số người dùng hoặc endpoint nhất định? Sau đó, kiểm tra các thay đổi gần đây (triển khai, cấu hình), kiểm tra các phụ thuộc (cơ sở dữ liệu, dịch vụ bên ngoài), phân tích các chỉ số tài nguyên (CPU, bộ nhớ, mạng) và xem xét log để tìm các lỗi liên quan. Cách tiếp cận có phương pháp từ chung đến cụ thể là điều cần thiết.

### #478. Làm thế nào để xác định xem một cảnh báo là dương tính giả hay là một vấn đề thực sự?
**Mức độ:** `Mid-level`

Để phân biệt dương tính giả với một vấn đề thực sự, hãy tương quan cảnh báo với các nguồn dữ liệu khác: chỉ số bổ sung, log ứng dụng, phản hồi của người dùng và trạng thái phụ thuộc. Kiểm tra xem ngưỡng cảnh báo có phù hợp với tình huống hiện tại hay không cũng rất quan trọng. Một dương tính giả riêng lẻ gợi ý điều chỉnh ngưỡng, trong khi nhiều chỉ báo hội tụ xác nhận một sự cố thực sự. Việc đặt vào ngữ cảnh là chìa khóa.

### #479. Những yếu tố thiết yếu nào nên được ghi lại trong một postmortem?
**Mức độ:** `Mid-level`

Một postmortem hoàn chỉnh phải bao gồm: bản tóm tắt điều hành của sự cố, dòng thời gian chi tiết của các sự kiện, phân tích nguyên nhân gốc rễ, tác động được đo lường đối với người dùng và doanh nghiệp, các hành động giảm thiểu đã thực hiện và action item để ngăn chặn tái diễn. Việc ghi lại những gì đã hoạt động tốt trong phản hồi cũng rất hữu ích. Tài liệu phải có thể truy cập và hiểu được bởi những người không phải chuyên gia.

### #480. Làm thế nào để xử lý giao tiếp bên ngoài trong một sự cố lớn ảnh hưởng đến khách hàng?
**Mức độ:** `Mid-level`

Giao tiếp bên ngoài trong một sự cố nên chủ động, trung thực và thường xuyên. Nên cập nhật trang trạng thái ngay khi sự cố được xác nhận, cung cấp ước tính giải quyết thực tế (mà không hứa hẹn thời hạn không thể), và giao tiếp ngay cả khi không có thông tin mới để trấn an khách hàng. Một người quản lý truyền thông chuyên dụng cho phép nhóm kỹ thuật tập trung vào việc giải quyết.

### #481. Sự khác biệt giữa cảnh báo dựa trên triệu chứng và cảnh báo dựa trên nguyên nhân là gì?
**Mức độ:** `Mid-level`

Cảnh báo dựa trên triệu chứng phát hiện tác động hiển thị đến dịch vụ (lỗi HTTP 500, độ trễ cao, giảm tỷ lệ chuyển đổi) trong khi cảnh báo dựa trên nguyên nhân phát hiện các vấn đề cơ bản (CPU bão hòa, ổ đĩa đầy, kết nối cạn kiệt). Cảnh báo dựa trên triệu chứng thường được ưu tiên cho paging vì chúng phản ánh trải nghiệm người dùng thực tế. Cảnh báo dựa trên nguyên nhân hữu ích cho chẩn đoán nhưng có thể tạo nhiễu nếu sử dụng cho paging.

### #482. Làm thế nào để đo lường hiệu quả tổng thể của chương trình quản lý sự cố?
**Mức độ:** `Mid-level`

Hiệu quả của một chương trình quản lý sự cố được đo lường bằng một số chỉ báo: MTTA, MTTR, MTBF (Mean Time Between Failures), số lượng sự cố theo mức độ nghiêm trọng, tỷ lệ tái diễn sự cố, chất lượng postmortem và việc hoàn thành action item. Điều quan trọng là cũng phải đo lường sức khỏe của nhóm on-call (sự hài lòng, kiệt sức). Các chỉ số này nên được phân tích cùng nhau để xác định các lĩnh vực cải thiện chương trình.
