# 21. Thiết kế Agent Harness

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 21
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#423** (`Senior`) — Trong một hệ thống agent, trách nhiệm nào thuộc về harness chứ không phải mô hình?
- **#424** (`Senior`) — Hai nhóm chạy cùng một mô hình trên cùng một benchmark agentic coding và nhận được điểm số rất khác nhau. Lời giải thích khả dĩ nhất là gì?
- **#425** (`Senior`) — Vì sao sandbox cho một agent chạy code cần cả cô lập filesystem lẫn cô lập mạng?
- **#426** (`Senior`) — Đánh đổi chính khi cho agent một shell đa năng thay vì nhiều tool hẹp, chuyên dụng là gì?
- **#427** (`Senior`) — Trong một hệ thống phân quyền được thiết kế tốt cho agent, các quyết định allow, ask và deny nên được đánh giá ở đâu?
- **#428** (`Senior`) — Vì sao việc yêu cầu con người xác nhận từng hành động của agent có thể khiến hệ thống kém an toàn hơn thay vì an toàn hơn?
- **#429** (`Senior`) — Một agent chạy code được sinh ra trong sandbox và phải push lên một git remote. Credential git nên được đặt ở đâu?
- **#430** (`Senior`) — Việc tách bộ não (mô hình và harness) khỏi đôi tay (sandbox và tool) mang lại cho bạn điều gì trong một nền tảng agent?
- **#431** (`Senior`) — Process chạy agent harness của bạn bị crash giữa session. Thiết kế nào cho phép một process mới tiếp tục session mà không mất gì?
- **#432** (`Senior`) — Vì sao session log bền vững của agent nên được tách biệt với những gì gửi cho mô hình trong context window?
- **#433** (`Senior`) — Một checkpoint của agent phải ghi lại những gì để một lần chạy bị gián đoạn có thể tiếp tục với một request mà API vẫn chấp nhận?
- **#434** (`Senior`) — Token budget của một agent sắp cạn giữa chừng một tác vụ. Cách nào tốt hơn để harness dừng nó?
- **#435** (`Senior`) — Một tool có thể trả về lượng văn bản lớn hơn nhiều so với những gì agent cần cho bước tiếp theo. Thiết kế nào xử lý việc này tốt nhất?
- **#436** (`Senior`) — Người dùng hủy trong khi lời gọi tool của agent vẫn đang chạy. Harness phải gửi gì tiếp theo để hội thoại vẫn hợp lệ?
- **#437** (`Senior`) — Một thành phần harness được thêm vào để khắc phục điểm yếu của một mô hình. Điều gì nên xảy ra khi chuyển sang dùng một mô hình mới hơn?
- **#438** (`Senior`) — Người dùng gửi một message mới trong khi agent đang ở giữa một loạt lời gọi tool. Hành vi mặc định hợp lý cho harness là gì?
- **#439** (`Senior`) — Vì sao nên version hóa mô hình, system prompt và các tool của agent thành một release duy nhất mà mỗi session tham chiếu đến?
- **#440** (`Senior`) — Mô hình yêu cầu nhiều lời gọi tool trong một lượt. Harness có thể chạy đồng thời những lời gọi nào một cách an toàn?
- **#441** (`Senior`) — Lợi ích chính và cái giá chính của việc cho agent gọi tool từ code nó tự viết, thay vì mỗi lượt của mô hình một lời gọi, là gì?
- **#442** (`Senior`) — Harness cần báo cho mô hình về một thay đổi trạng thái giữa hội thoại mà không làm mất prompt cache. Nó nên làm gì?
- **#443** (`Senior`) — Một nhóm từ bỏ điều gì khi chạy agent trên một dịch vụ agent được host sẵn thay vì tự viết vòng lặp trên API gốc?

---

## Câu hỏi & Câu trả lời nhanh

### #423. Trong một hệ thống agent, trách nhiệm nào thuộc về harness chứ không phải mô hình?
**Mức độ:** `Senior`

Mô hình là stateless và chỉ tạo ra output tiếp theo: suy luận, một lời gọi tool kèm đối số, hoặc văn bản cuối cùng. Harness chạy vòng lặp bao quanh nó: thực thi tool, áp đặt các điều kiện dừng như giới hạn số lượt, và quyết định nội dung của mỗi request, bao gồm việc giữ lại hay xóa bỏ những kết quả tool nào trước đó.

### #424. Hai nhóm chạy cùng một mô hình trên cùng một benchmark agentic coding và nhận được điểm số rất khác nhau. Lời giải thích khả dĩ nhất là gì?
**Mức độ:** `Senior`

Khi đánh giá một agent, bạn đang đánh giá harness và mô hình cùng hoạt động. Anthropic ghi nhận một điểm benchmark tăng mạnh sau khi sửa lỗi harness và dùng một scaffold ít ràng buộc hơn, với cùng một mô hình. Nếu harness kìm hãm mô hình, chính bài eval cần được điều chỉnh thay vì đổ lỗi cho mô hình.

### #425. Vì sao sandbox cho một agent chạy code cần cả cô lập filesystem lẫn cô lập mạng?
**Mức độ:** `Senior`

Nghiên cứu về sandboxing của Anthropic chỉ ra cả hai lỗ hổng: nếu chỉ cô lập filesystem, một agent bị xâm nhập vẫn có thể gửi SSH key hoặc các bí mật đọc được khác tới một server từ xa; nếu chỉ cô lập mạng, nó có thể sửa file hệ thống để thoát khỏi sandbox và có được quyền truy cập mạng. Lưu lượng đi ra đi qua một proxy bên ngoài sandbox, nơi áp đặt danh sách domain được phép.

### #426. Đánh đổi chính khi cho agent một shell đa năng thay vì nhiều tool hẹp, chuyên dụng là gì?
**Mức độ:** `Senior`

Shell cho phép agent nối chuỗi các lệnh và xử lý những trường hợp không ai lường trước, nhưng khả năng kiểm soát trở nên thô hơn: một deny rule cho rm * không khớp với /bin/rm, và một script do agent chạy có thể mở những file mà các rule theo đường dẫn lẽ ra phải bảo vệ. Anthropic cũng cảnh báo rằng nhiều tool hơn không phải lúc nào cũng cho kết quả tốt hơn, vì các tool chồng chéo nhau làm agent bị phân tâm.

### #427. Trong một hệ thống phân quyền được thiết kế tốt cho agent, các quyết định allow, ask và deny nên được đánh giá ở đâu?
**Mức độ:** `Senior`

Trong Claude Agent SDK, mỗi yêu cầu gọi tool lần lượt đi qua hooks, deny rules, ask rules, permission mode, allow rules và cuối cùng là một approval callback. Một deny rule khớp sẽ chặn lời gọi ngay cả ở mode dễ dãi nhất. Một chỉ dẫn trong prompt có thể bị quên hoặc bị lập luận lách qua; một bước kiểm tra trong code của harness thì không.

### #428. Vì sao việc yêu cầu con người xác nhận từng hành động của agent có thể khiến hệ thống kém an toàn hơn thay vì an toàn hơn?
**Mức độ:** `Senior`

Anthropic gọi hiện tượng này là approval fatigue: người dùng chấp nhận phần lớn các yêu cầu cấp quyền và không còn chú ý kỹ đến những gì mình phê duyệt. Cách khắc phục là đặt ra các ranh giới từ trước, chẳng hạn một sandbox giới hạn file và domain mạng, hoặc các rule cho phép những hành động an toàn, để chỉ những hành động vượt ranh giới mới phải đến tay con người.

### #429. Một agent chạy code được sinh ra trong sandbox và phải push lên một git remote. Credential git nên được đặt ở đâu?
**Mức độ:** `Senior`

Nếu sandbox truy cập được token, một prompt injection có thể khiến code được sinh ra đọc và đánh cắp nó. Anthropic giữ credential git bên ngoài sandbox: sandbox chỉ giữ một credential có phạm vi giới hạn, và một proxy kiểm tra request, chẳng hạn chỉ cho push lên branch đã cấu hình, trước khi gắn token thật vào.

### #430. Việc tách bộ não (mô hình và harness) khỏi đôi tay (sandbox và tool) mang lại cho bạn điều gì trong một nền tảng agent?
**Mức độ:** `Senior`

Trong thiết kế managed agents của Anthropic, harness tiếp cận mọi môi trường thực thi qua cùng một dạng, execute(name, input) trả về một chuỗi, nên nó không quan tâm loại môi trường nào nằm phía sau. Khi một container hỏng, mô hình thấy một lỗi tool và có thể cấp phát container mới, nhờ vậy container trở thành thứ dùng xong có thể bỏ.

### #431. Process chạy agent harness của bạn bị crash giữa session. Thiết kế nào cho phép một process mới tiếp tục session mà không mất gì?
**Mức độ:** `Senior`

Vì session log nằm ngoài harness, không thứ gì trong harness cần tồn tại qua crash: một harness mới được đánh thức với session ID, lấy các event về và tiếp tục từ event cuối cùng, nên bản thân harness có thể stateless. Messages API không giữ lại gì giữa các lần gọi, nên provider không thể làm việc này thay bạn.

### #432. Vì sao session log bền vững của agent nên được tách biệt với những gì gửi cho mô hình trong context window?
**Mức độ:** `Senior`

Rất khó đoán trước những token nào các lượt sau sẽ cần, và một khi bản tóm tắt thay thế lịch sử thì chi tiết đã mất. Managed agents của Anthropic giữ toàn bộ lịch sử dưới dạng một context object bên ngoài context window: mô hình có thể đọc từng phần, tua lại hoặc đọc lại trước khi hành động, và harness quyết định cách các event được biến đổi trước khi đi vào context.

### #433. Một checkpoint của agent phải ghi lại những gì để một lần chạy bị gián đoạn có thể tiếp tục với một request mà API vẫn chấp nhận?
**Mức độ:** `Senior`

Các block tool result phải đứng ngay sau các block tool_use mà chúng trả lời, mỗi lời gọi một block, kể cả khi tool bị lỗi. Một checkpoint được tạo giữa một tool_use và kết quả của nó phải ghi lại những lời gọi nào đang chờ và side effect của chúng đã chạy hay chưa, để lần chạy được khôi phục biết lời gọi nào an toàn để thực thi lại trước khi tiếp tục.

### #434. Token budget của một agent sắp cạn giữa chừng một tác vụ. Cách nào tốt hơn để harness dừng nó?
**Mức độ:** `Senior`

Task budgets của Anthropic cho mô hình một bộ đếm ngược liên tục để nó tự điều chỉnh nhịp độ và kết thúc êm đẹp, bằng cách tóm tắt những gì đã tìm được hoặc báo cáo tiến độ, thay vì bị cắt ngang giữa một hành động. Bộ đếm ngược này chỉ mang tính tham khảo: max_tokens vẫn là mức trần cứng cho mỗi request, nên harness kết hợp cả hai khi cần một giới hạn chắc chắn.

### #435. Một tool có thể trả về lượng văn bản lớn hơn nhiều so với những gì agent cần cho bước tiếp theo. Thiết kế nào xử lý việc này tốt nhất?
**Mức độ:** `Senior`

Anthropic khuyến nghị kết hợp phân trang, chọn phạm vi, lọc và cắt bớt với các giá trị mặc định hợp lý, đồng thời định hướng agent bằng những chỉ dẫn hữu ích khi kết quả bị cắt. Nhiều lời gọi thừa trong một bài eval có thể là dấu hiệu cần điều chỉnh kích thước trang. Trả về mọi thứ sẽ phản tác dụng: khả năng recall giảm dần khi context window đầy lên.

### #436. Người dùng hủy trong khi lời gọi tool của agent vẫn đang chạy. Harness phải gửi gì tiếp theo để hội thoại vẫn hợp lệ?
**Mức độ:** `Senior`

API yêu cầu các block tool_result phải đứng ngay sau các block tool_use mà chúng trả lời, mỗi block một kết quả, kể cả khi tool bị lỗi; nếu không, API sẽ từ chối request. Đánh dấu kết quả là is_error kèm lý do rõ ràng cho mô hình biết chuyện gì đã xảy ra, và mọi văn bản mới từ người dùng được đặt sau các kết quả trong cùng message đó.

### #437. Một thành phần harness được thêm vào để khắc phục điểm yếu của một mô hình. Điều gì nên xảy ra khi chuyển sang dùng một mô hình mới hơn?
**Mức độ:** `Senior`

Harness mã hóa những giả định về việc mô hình không tự làm được gì, và các giả định đó sẽ lỗi thời. Anthropic từng thêm context reset vì một mô hình kết thúc tác vụ sớm khi context của nó đầy dần; với một mô hình sau đó, hành vi này biến mất và các context reset trở thành gánh nặng thừa. Mỗi thành phần cần được đánh giá lại, chứ không mặc định giữ nguyên.

### #438. Người dùng gửi một message mới trong khi agent đang ở giữa một loạt lời gọi tool. Hành vi mặc định hợp lý cho harness là gì?
**Mức độ:** `Senior`

Trong Claude Agent SDK, một message được gửi trong lúc gọi tool sẽ đến mô hình sau khi các lời gọi đó hoàn tất, và mô hình trả lời nó trong cùng response; interrupt() là cách riêng biệt, tường minh để dừng lại. Không gì được chen vào giữa một tool_use và kết quả của nó, nhưng văn bản có thể đứng sau các block tool_result trong cùng một message của người dùng.

### #439. Vì sao nên version hóa mô hình, system prompt và các tool của agent thành một release duy nhất mà mỗi session tham chiếu đến?
**Mức độ:** `Senior`

Trong Claude Managed Agents, một agent đóng gói mô hình, system prompt, tool, MCP server và skill, và mỗi thay đổi tạo ra một version mới. Một session có thể ghim một version, giúp bạn kiểm soát chính xác thứ đang chạy và triển khai theo từng giai đoạn. Thay một phần bên dưới một session đang chạy sẽ trộn lẫn lịch sử được tạo ra dưới những chỉ dẫn hoặc tool khác nhau.

### #440. Mô hình yêu cầu nhiều lời gọi tool trong một lượt. Harness có thể chạy đồng thời những lời gọi nào một cách an toàn?
**Mức độ:** `Senior`

Claude Agent SDK chạy đồng thời các tool chỉ đọc, và chạy tuần tự các tool thay đổi trạng thái như thao tác chỉnh sửa và lệnh shell. Thứ tự khi trả về không phải là vấn đề: mỗi tool_result mang tool_use_id mà nó trả lời, và tất cả kết quả được gửi về cùng nhau trong một message duy nhất của người dùng.

### #441. Lợi ích chính và cái giá chính của việc cho agent gọi tool từ code nó tự viết, thay vì mỗi lượt của mô hình một lời gọi, là gì?
**Mức độ:** `Senior`

Với programmatic tool calling, mô hình viết một script lặp, lọc và tổng hợp kết quả tool trong một container thực thi code; dữ liệu trung gian không bao giờ đi vào context, và nhiều lời gọi chỉ tốn một lần inference. Cái giá là phải chạy code do mô hình viết, vốn được giữ trong sandbox, và chỉ bật tính năng này cho những tool độc lập và an toàn khi thử lại.

### #442. Harness cần báo cho mô hình về một thay đổi trạng thái giữa hội thoại mà không làm mất prompt cache. Nó nên làm gì?
**Mức độ:** `Senior`

Cache là một prefix theo thứ tự tools, system, messages, và để cache hit thì nội dung phải giống hệt cho tới breakpoint; thay đổi bất kỳ block nào phía trước sẽ làm hash thay đổi. Trên các mô hình hỗ trợ, Anthropic đề xuất nối thêm một message có role system vào messages thay vì sửa trường system cấp cao nhất, để prefix đã cache được giữ nguyên.

### #443. Một nhóm từ bỏ điều gì khi chạy agent trên một dịch vụ agent được host sẵn thay vì tự viết vòng lặp trên API gốc?
**Mức độ:** `Senior`

Với API gốc và một client SDK, bạn tự viết vòng lặp tool; Agent SDK cung cấp vòng lặp, tool, cơ chế phân quyền và session của Claude Code dưới dạng thư viện chạy trong một process do bạn vận hành; còn một dịch vụ managed thì host cả harness lẫn sandbox. Anthropic định vị Messages API cho các vòng lặp tùy biến và kiểm soát chi tiết, trong khi harness được host của họ đã bao gồm caching và compaction.
