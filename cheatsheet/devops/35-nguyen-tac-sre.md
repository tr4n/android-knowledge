# 35. Nguyên tắc SRE

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#741** (`Senior`) — SLI (Service Level Indicator) trong SRE là gì?
- **#742** (`Senior`) — Sự khác biệt chính giữa SLO và SLA là gì?
- **#743** (`Senior`) — Error budget trong SRE là gì?
- **#744** (`Senior`) — Làm thế nào để tính error budget còn lại cho một dịch vụ?
- **#745** (`Senior`) — Phải làm gì khi error budget của một dịch vụ cạn kiệt?
- **#746** (`Senior`) — Vai trò của Product Management trong việc định nghĩa các SLO là gì?
- **#747** (`Senior`) — Tại sao việc nhắm tới availability 100% là một thông lệ xấu trong SRE?
- **#748** (`Senior`) — Mối quan hệ giữa SLI, SLO và error budget là gì?
- **#749** (`Senior`) — "Toil" trong SRE là gì?
- **#750** (`Senior`) — Theo các nguyên tắc SRE, tối đa bao nhiêu phần trăm thời gian của SRE nên dành cho toil?
- **#751** (`Senior`) — Làm thế nào để xác định các nguồn toil trong một nhóm SRE?
- **#752** (`Senior`) — Sự khác biệt giữa toil và overhead trong SRE là gì?
- **#753** (`Senior`) — Chiến lược tốt nhất để giảm toil là gì?
- **#754** (`Senior`) — Tại sao tự động hóa không phải lúc nào cũng là giải pháp cho toil?
- **#755** (`Senior`) — Vai trò của Incident Commander trong một sự cố lớn là gì?
- **#756** (`Senior`) — Khi nào nên tuyên bố một sự cố là sự cố lớn?
- **#757** (`Senior`) — Ưu tiên tuyệt đối trong một sự cố lớn là gì?
- **#758** (`Senior`) — Trong ví dụ của cuốn sách SRE của Google, điều gì đã xảy ra trong sự cố Shakespeare Search?
- **#759** (`Senior`) — Bao nhiêu alert mỗi ca on-call được coi là lành mạnh đối với một đội SRE?
- **#760** (`Senior`) — Sự khác biệt giữa alert có thể xử lý (actionable) và alert không thể xử lý (non-actionable) là gì?
- **#761** (`Senior`) — Blameless postmortem là gì?
- **#762** (`Senior`) — Theo các nguyên tắc SRE, những yếu tố nào BẮT BUỘC phải có trong một postmortem?
- **#763** (`Senior`) — Khi nào nên viết postmortem sau một sự cố?
- **#764** (`Senior`) — Tại sao thường xuyên hỏi feedback về hiệu quả của quy trình postmortem?

---

## Câu hỏi & Câu trả lời nhanh

### #741. SLI (Service Level Indicator) trong SRE là gì?
**Mức độ:** `Senior`

SLI (Service Level Indicator) là một chỉ số định lượng đo lường một khía cạnh cụ thể của mức độ dịch vụ cung cấp cho người dùng. Các SLI điển hình bao gồm tính khả dụng (uptime), latency (thời gian phản hồi), error rate hoặc throughput. Các chỉ số này được đo lường khách quan bởi hệ thống monitoring và là nền tảng để định nghĩa các SLO. Ví dụ, một SLI về tính khả dụng có thể là tỷ lệ phần trăm các request HTTP thành công (mã 2xx) trên tổng số request.

### #742. Sự khác biệt chính giữa SLO và SLA là gì?
**Mức độ:** `Senior`

SLO (Service Level Objective) là mục tiêu mức độ dịch vụ nội bộ do nhóm định nghĩa để định hướng các nỗ lực SRE, không có hậu quả pháp lý. SLA (Service Level Agreement) là hợp đồng chính thức với khách hàng bao gồm hậu quả (hoàn tiền, phạt) nếu mục tiêu không đạt được. SLO thường nghiêm ngặt hơn SLA để tạo ra một bộ đệm an toàn và tránh vi phạm SLA. Ví dụ, SLO 99,9% với SLA 99,5% mang lại một biên độ an toàn.

### #743. Error budget trong SRE là gì?
**Mức độ:** `Senior`

Error budget là lượng lỗi hoặc thời gian không khả dụng chấp nhận được của một dịch vụ trong một khoảng thời gian nhất định. Nó được tính bằng chênh lệch giữa 100% và SLO. Ví dụ, với SLO 99,9%, error budget là 0,1% (tức khoảng 43 phút downtime mỗi tháng). Error budget này cho phép cân bằng giữa đổi mới và độ tin cậy: chừng nào còn ngân sách, nhóm có thể triển khai tính năng mới nhanh chóng. Nếu cạn kiệt, cần tập trung vào sự ổn định và hoãn các release.

### #744. Làm thế nào để tính error budget còn lại cho một dịch vụ?
**Mức độ:** `Senior`

Error budget còn lại được tính bằng cách so sánh uptime thực tế do hệ thống monitoring đo được với SLO đã định nghĩa. Công thức là: Error Budget Còn Lại = (Uptime Đo Được - SLO) / (100% - SLO). Ví dụ, nếu SLO là 99,9% và uptime đo được là 99,95%, thì error budget còn lại là (99,95% - 99,9%) / (100% - 99,9%) = 0,05% / 0,1% = 50% ngân sách ban đầu. Phép tính này thường được tự động hóa và theo dõi hàng ngày hoặc hàng tuần.

### #745. Phải làm gì khi error budget của một dịch vụ cạn kiệt?
**Mức độ:** `Senior`

Khi error budget cạn kiệt, các release mới phải bị tạm dừng hoặc làm chậm đáng kể và sự tập trung phải chuyển hoàn toàn sang việc cải thiện độ tin cậy. Điều này bao gồm: sửa các bug đã biết, cải thiện monitoring và alerting, giảm toil, tăng cường các bài test tự động và thực hiện postmortem kỹ lưỡng. Quyết định này được chia sẻ giữa SRE và Product Management: accountability cho uptime là trách nhiệm chung. Các sự kiện bên ngoài (sự cố datacenter, outage của cloud provider) cũng tiêu tốn error budget và có thể buộc phải áp dụng hạn chế này.

### #746. Vai trò của Product Management trong việc định nghĩa các SLO là gì?
**Mức độ:** `Senior`

Product Management định nghĩa các SLO khi cộng tác với nhóm SRE, dựa trên nhu cầu người dùng và mục tiêu kinh doanh. PM đặt ra kỳ vọng về tính khả dụng theo quý, có tính đến tác động kinh doanh của các sự cố ngừng hoạt động. Sau đó, nhóm SRE đo lường uptime thực tế thông qua một bên thứ ba trung lập (hệ thống monitoring) và quản lý error budget. Sự phân chia trách nhiệm này đảm bảo cân bằng giữa đổi mới (PM thúc đẩy tính năng) và độ tin cậy (SRE giữ dịch vụ ổn định). SLO trở thành hợp đồng giữa hai nhóm này.

### #747. Tại sao việc nhắm tới availability 100% là một thông lệ xấu trong SRE?
**Mức độ:** `Senior`

Nhắm tới availability 100% vừa không thực tế vừa không mong muốn vì nó kìm hãm sự đổi mới và đòi hỏi các giải pháp quá tốn kém và bảo thủ. SLO 100% nghĩa là không khoan nhượng với lỗi, điều này chặn việc triển khai các tính năng mới (quá rủi ro). Nó cũng dẫn đến các kiến trúc bị over-engineered và rất tốn kém. Ngoài ra, người dùng thường không nhận ra sự khác biệt giữa 99,99% và 100% (53 phút so với 0 downtime mỗi năm). Tốt hơn là chấp nhận một error budget hợp lý cho phép lặp lại nhanh chóng.

### #748. Mối quan hệ giữa SLI, SLO và error budget là gì?
**Mức độ:** `Senior`

SLI là các metric được đo lường (ví dụ: latency, error rate), SLO là các mục tiêu được đặt ra trên các SLI này (ví dụ: 99,9% availability), và error budget là khoảng cách giữa SLO và sự hoàn hảo (0,1% trong ví dụ này). Mối quan hệ này tạo thành một hệ thống: SLI cung cấp dữ liệu thô, SLO xác định mục tiêu chấp nhận được, và error budget trở thành công cụ ra quyết định để cân bằng giữa tốc độ triển khai và độ tin cậy. Khi SLI làm suy giảm SLO, error budget giảm xuống, kích hoạt các hành động khắc phục.

### #749. "Toil" trong SRE là gì?
**Mức độ:** `Senior`

Toil đề cập đến công việc vận hành thủ công, lặp đi lặp lại, không có giá trị dài hạn, có thể tự động hóa và tăng tuyến tính theo dịch vụ. Nó có đặc điểm: thiếu giá trị bền vững (làm lại cùng một công việc vào ngày mai), phản ứng thủ công với các sự kiện chiến thuật, bản chất lặp lại và có thể dự đoán. Ví dụ: triển khai thủ công, restart dịch vụ, các ticket hỗ trợ lặp lại, thay đổi cấu hình từng cái một. Toil tiêu tốn thời gian có thể được đầu tư vào việc cải thiện hệ thống và tự động hóa.

### #750. Theo các nguyên tắc SRE, tối đa bao nhiêu phần trăm thời gian của SRE nên dành cho toil?
**Mức độ:** `Senior`

Theo các nguyên tắc SRE của Google, tối đa 50% thời gian của một SRE nên dành cho toil (công việc vận hành). 50% còn lại phải được đầu tư vào các dự án kỹ thuật giúp giảm toil trong tương lai: tự động hóa, cải thiện monitoring, tối ưu hóa kiến trúc, giảm nợ kỹ thuật. Nếu toil vượt quá 50%, đó là tín hiệu cảnh báo cho thấy nhóm đang ở chế độ phản ứng thuần túy và không có thời gian để cải thiện hệ thống. Khi đó cần tuyển thêm SRE hoặc ưu tiên mạnh mẽ các nỗ lực tự động hóa.

### #751. Làm thế nào để xác định các nguồn toil trong một nhóm SRE?
**Mức độ:** `Senior`

Để xác định toil, cần phân tích: số lượng cảnh báo trên mỗi ca on-call (có bao nhiêu lần gián đoạn?), tỷ lệ cảnh báo có thể xử lý/không thể xử lý (bao nhiêu là hữu ích?), các tác vụ thủ công lặp lại được theo dõi trong các ticket, thời gian dành cho mỗi loại hoạt động (time tracking), và đặt các câu hỏi như 'Dịch vụ nào tạo ra nhiều toil nhất?'. Các postmortem sự cố cũng tiết lộ các mẫu toil lặp lại. Mục tiêu là định lượng chính xác toil để ưu tiên các nỗ lực tự động hóa ở nơi tác động sẽ lớn nhất.

### #752. Sự khác biệt giữa toil và overhead trong SRE là gì?
**Mức độ:** `Senior`

Toil là công việc vận hành thủ công, lặp lại và có thể tự động hóa, tăng theo dịch vụ (ví dụ: restart thủ công, ticket lặp lại). Overhead là công việc hành chính cần thiết nhưng không liên quan trực tiếp đến vận hành: họp nhóm, 1-on-1, planning, đào tạo, code review, tài liệu. Overhead không thể nén lại và là một phần của công việc kỹ thuật bình thường. Toil phải được giảm thiểu vì nó không mang lại giá trị bền vững, trong khi overhead có thể chấp nhận được miễn là vẫn ở mức hợp lý (khoảng 20-30% thời gian).

### #753. Chiến lược tốt nhất để giảm toil là gì?
**Mức độ:** `Senior`

Chiến lược tốt nhất là tự động hóa các tác vụ lặp lại có tác động lớn: xác định toil tiêu tốn nhiều thời gian nhất (qua metrics), ưu tiên tự động hóa các tác vụ quan trọng và thường xuyên, đầu tư vào self-service cho các nhóm dev (internal developer platforms), cải thiện monitoring để giảm cảnh báo sai, và tạo runbook tự động. Cũng phải đo lường hiệu quả: theo dõi thời gian tiết kiệm được sau khi tự động hóa. Mục tiêu không phải tự động hóa mọi thứ, mà là tối đa hóa ROI bằng cách nhắm vào toil tốn kém nhất.

### #754. Tại sao tự động hóa không phải lúc nào cũng là giải pháp cho toil?
**Mức độ:** `Senior`

Tự động hóa không phải lúc nào cũng là giải pháp đúng vì: nó có thể tốn kém về thời gian phát triển ban đầu (ROI âm với các tác vụ hiếm gặp), nó gây ra sự phức tạp và nợ kỹ thuật nếu làm kém, nó cần bảo trì liên tục (bản thân tự động hóa có thể trở thành toil), và một số vấn đề được giải quyết tốt hơn bằng cách thiết kế lại kiến trúc. Đôi khi, loại bỏ hoàn toàn tác vụ (ví dụ: chuyển sang kiến trúc serverless) hiệu quả hơn là tự động hóa nó. Phải tính ROI: thời gian tiết kiệm được vs thời gian đầu tư.

### #755. Vai trò của Incident Commander trong một sự cố lớn là gì?
**Mức độ:** `Senior`

Incident Commander điều phối việc xử lý sự cố mà không tự mình thực hiện công việc kỹ thuật. Trách nhiệm của họ: chính thức tuyên bố sự cố lớn, phân công vai trò rõ ràng (communications, tech lead, scribe), ưu tiên các hành động giảm thiểu, giao tiếp với ban quản lý và stakeholders, đưa ra các quyết định chiến lược (ví dụ: rollback vs debug), và duy trì kỷ luật trong lúc hỗn loạn. Họ đóng vai trò như nhạc trưởng để ngăn nhiều người hành động song song mà không phối hợp, điều thường làm tình hình tệ hơn.

### #756. Khi nào nên tuyên bố một sự cố là sự cố lớn?
**Mức độ:** `Senior`

Một sự cố nên được tuyên bố là lớn khi: nó ảnh hưởng đáng kể đến người dùng (nhiều datacenter ngừng hoạt động, dịch vụ hoàn toàn không khả dụng), error budget có nguy cơ bị ảnh hưởng nghiêm trọng, hoặc nhiều nhóm phải phối hợp xử lý. Tiêu chí thường bao gồm: vi phạm SLO vượt ngưỡng nghiêm trọng (ví dụ: tiêu hết hơn 5% error budget trong vài phút), tác động kinh doanh lớn, hoặc độ phức tạp đòi hỏi phối hợp nhiều nhóm. Tuyên bố sớm còn hơn muộn: cấu trúc xử lý có thể được tháo dỡ nhanh chóng nếu cuối cùng không cần thiết.

### #757. Ưu tiên tuyệt đối trong một sự cố lớn là gì?
**Mức độ:** `Senior`

Ưu tiên tuyệt đối là khôi phục dịch vụ cho người dùng (mitigation), không phải tìm root cause. Trước tiên phải cầm máu: rollback về phiên bản ổn định, chuyển traffic sang datacenter khỏe mạnh, kích hoạt circuit breaker, hoặc triển khai workaround tạm thời. Việc điều tra chi tiết nguyên nhân gốc rễ diễn ra SAU khi khôi phục dịch vụ, trong postmortem. Cách tiếp cận này tránh lãng phí thời gian debugging trong khi người dùng chịu thiệt và error budget cạn kiệt nhanh chóng.

### #758. Trong ví dụ của cuốn sách SRE của Google, điều gì đã xảy ra trong sự cố Shakespeare Search?
**Mức độ:** `Senior`

Trong sự cố Shakespeare Search, nhóm SRE đã xử lý một sự cố do một bài sonnet mới của Shakespeare được phát hiện, gây ra một surge traffic khổng lồ. Các máy chủ bị crash với HTTP 500 do file descriptor exhaustion. Một số khía cạnh hoạt động tốt: monitoring phát hiện bất thường nhanh chóng, và corpus Shakespeare mới được triển khai nhanh. Nhưng nhóm thiếu kinh nghiệm xử lý cascading failures, và error budget bị vượt nghiêm trọng. Sự cố minh họa tầm quan trọng của monitoring, runbook, và sự chuẩn bị cho các kịch bản tải cực đại.

### #759. Bao nhiêu alert mỗi ca on-call được coi là lành mạnh đối với một đội SRE?
**Mức độ:** `Senior`

Không có con số phổ quát nào, nhưng nguyên tắc SRE là alert phải chủ yếu có thể xử lý được (actionable) và không làm quá tải on-call. Một ca với hơn 10 alert trở nên có vấn đề vì nó cản trở công việc kỹ thuật và gây ra burnout. Mục tiêu là có số lượng alert quan trọng thấp (lý tưởng tối đa 1-3 mỗi ca) với tỷ lệ alert có thể xử lý cao so với alert không thể xử lý. Đo lường tỷ lệ này hàng quý giúp xác định các dịch vụ tạo ra nhiễu và cần cải thiện monitoring hoặc kiến trúc.

### #760. Sự khác biệt giữa alert có thể xử lý (actionable) và alert không thể xử lý (non-actionable) là gì?
**Mức độ:** `Senior`

Một alert có thể xử lý đòi hỏi sự can thiệp ngay lập tức của con người để ngăn chặn hoặc giảm thiểu tác động đến người dùng: dịch vụ ngừng hoạt động, SLO violation sắp xảy ra, đĩa đầy 95%. Một alert không thể xử lý không cần hành động ngay lập tức hoặc chỉ mang tính thông tin: cảnh báo sử dụng CPU 60% (cách xa ngưỡng critical), alert dư thừa, hoặc dương tính giả. Các alert không thể xử lý tạo ra mệt mỏi (alert fatigue) và toil. Mục tiêu của SRE là tối đa hóa tỷ lệ có thể xử lý/không thể xử lý bằng cách tinh chỉnh các ngưỡng alert và loại bỏ nhiễu.

### #761. Blameless postmortem là gì?
**Mức độ:** `Senior`

Blameless postmortem là một phân tích sự cố tập trung vào các vấn đề mang tính hệ thống thay vì đổ lỗi cho cá nhân. Cách tiếp cận này giả định rằng mọi người đã cố gắng hết sức với thông tin sẵn có và tìm cách xác định các lỗ hổng trong quy trình, monitoring, kiến trúc hoặc tài liệu đã tạo điều kiện cho sự cố xảy ra. Văn hóa blameless này khuyến khích sự minh bạch: các đội chia sẻ thất bại một cách cởi mở để toàn bộ tổ chức học hỏi. Đổ lỗi cho con người tạo ra văn hóa che giấu, nơi các sự cố bị giấu đi thay vì được thảo luận, cản trở sự cải tiến liên tục.

### #762. Theo các nguyên tắc SRE, những yếu tố nào BẮT BUỘC phải có trong một postmortem?
**Mức độ:** `Senior`

Một postmortem phải chứa: timeline chi tiết của sự cố (khi nào, cái gì, ai làm gì), root cause đã xác định (phân tích sâu, không chỉ triệu chứng), tác động đo được (thời lượng, người dùng bị ảnh hưởng, error budget đã tiêu thụ), những gì hoạt động tốt trong quá trình ứng phó (monitoring hiệu quả, rollback nhanh), những gì diễn ra kém (thiếu runbook, alert sai), và quan trọng nhất là các action item cụ thể với owner được chỉ định và deadline. Postmortem phải được chia sẻ rộng rãi trong tổ chức để tối đa hóa việc học hỏi tập thể.

### #763. Khi nào nên viết postmortem sau một sự cố?
**Mức độ:** `Senior`

Một postmortem nên được viết sau bất kỳ sự cố quan trọng nào, thường được định nghĩa bởi: vi phạm SLO vượt quá ngưỡng (ví dụ: tiêu thụ >5% error budget hàng tháng), tác động lớn đến người dùng (nhiều khách hàng bị ảnh hưởng), hoặc sự cố mà bài học có thể mang lại lợi ích cho tổ chức. KHÔNG nên viết postmortem cho mọi alert nhỏ hoặc sự cố nhỏ được tự động giải quyết, vì điều này sẽ tạo ra toil. Thời điểm rất quan trọng: bắt đầu postmortem trong vòng 24-48 giờ sau sự cố khi các chi tiết còn mới trong trí nhớ, và hoàn thiện trong tối đa 1 tuần.

### #764. Tại sao thường xuyên hỏi feedback về hiệu quả của quy trình postmortem?
**Mức độ:** `Senior`

Google thường xuyên hỏi các đội SRE về feedback đối với quy trình postmortem để liên tục cải thiện nó. Các câu hỏi bao gồm: văn hóa blameless có hỗ trợ công việc của bạn không? Viết postmortem có tạo ra quá nhiều toil không? Bạn khuyến nghị những best practice nào? Bạn muốn thấy những công cụ nào được phát triển? Feedback này giúp xác định các điểm ma sát (postmortem mất quá nhiều thời gian để viết, template không phù hợp, thiếu công cụ) và lặp lại cải tiến quy trình. Mục tiêu là giữ cho postmortem hữu ích và ngăn chúng trở thành toil quan liêu khiến các đội ngại viết.
