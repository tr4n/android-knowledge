# 27. Guardrail và giám sát của con người

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#551** (`Senior`) — Trong một ứng dụng LLM, guardrail là gì theo nghĩa mà các team vận hành những hệ thống này trên production hiểu?
- **#552** (`Senior`) — Model của nhà cung cấp đã từ chối các yêu cầu rõ ràng là độc hại. Vì sao ứng dụng của bạn vẫn cần chính sách nội dung riêng?
- **#553** (`Senior`) — Một agent có thể đọc bản ghi, soạn email, hoàn tiền và xóa tài khoản. Bạn nên quyết định thế nào xem hành động nào của nó cần con người phê duyệt trước?
- **#554** (`Senior`) — Vì sao một team nên viết chính sách guardrail của mình, kèm các ví dụ ranh giới, trước khi chọn classifier hay prompt?
- **#555** (`Senior`) — Lợi ích chính của việc sàng lọc request của người dùng bằng một guardrail đầu vào trước lần gọi model chính là gì?
- **#556** (`Senior`) — Một bot hỗ trợ vượt qua mọi bước kiểm tra đầu vào. Rủi ro nào chỉ guardrail đầu ra mới bắt được trước khi người dùng nhìn thấy?
- **#557** (`Senior`) — Khi nào bạn nên chọn một model thứ hai làm bộ kiểm tra guardrail thay vì regular expression hay một classifier chuyên dụng?
- **#558** (`Senior`) — Bạn sàng lọc trước các request bằng một model nhỏ, nhanh. Vì sao kết luận của nó nên là một giá trị bị ràng buộc theo schema thay vì văn bản tự do?
- **#559** (`Senior`) — Bạn nên đặt ngưỡng chặn của một classifier guardrail cho một sản phẩm cụ thể như thế nào?
- **#560** (`Senior`) — Bước kiểm tra an toàn nội dung của bạn bị timeout trên một request. Fail-closed nghĩa là gì, và khi nào đó là lựa chọn đúng?
- **#561** (`Senior`) — Một trợ lý hỗ trợ khách hàng xử lý tên khách hàng và số thẻ. Cách nào hợp lý để xử lý dữ liệu cá nhân này?
- **#562** (`Senior`) — Trong một trợ lý RAG, bước kiểm tra groundedness xác minh điều gì trước khi câu trả lời được hiển thị cho người dùng?
- **#563** (`Senior`) — Một agent yêu cầu một quản lý phê duyệt một bước. Yêu cầu phê duyệt phải hiển thị gì để quyết định thực sự có ý nghĩa?
- **#564** (`Senior`) — Điều gì phân biệt thiết kế human-on-the-loop với thiết kế human-in-the-loop cho các hành động của agent?
- **#565** (`Senior`) — Khi nào một bot hỗ trợ nên chuyển cho nhân viên là người thật, và những gì nên được chuyển kèm theo cuộc hội thoại?
- **#566** (`Senior`) — Một agent cần sự phê duyệt của quản lý, việc này có thể mất hàng giờ. Nó nên chờ quyết định như thế nào?
- **#567** (`Senior`) — Một bản ghi audit cho hành động agent đã được phê duyệt nên chứa gì để hữu ích cho lần rà soát sau này?
- **#568** (`Senior`) — Vì sao nên thực thi hạn mức hoàn tiền hay danh sách domain người nhận được phép bằng code thay vì trong system prompt?
- **#569** (`Senior`) — Khi chuyển từ trợ lý chat sang agent có tool, guardrail phải kiểm tra thêm điều gì mà trước đây chúng không kiểm tra?
- **#570** (`Senior`) — Ba bước kiểm tra guardrail độc lập, mỗi bước đều làm tăng độ trễ. Làm sao hạn chế độ trễ chúng thêm vào mà không bỏ bước nào?
- **#571** (`Senior`) — Một người dùng liên tục kích hoạt cùng một lời từ chối bằng các lần thử jailbreak được diễn đạt lại. Ngoài việc chặn từng request, hệ thống nên làm gì?
- **#572** (`Senior`) — Một team nên test guardrail của mình như thế nào để một thay đổi về prompt hay model không âm thầm làm chúng yếu đi?

---

## Câu hỏi & Câu trả lời nhanh

### #551. Trong một ứng dụng LLM, guardrail là gì theo nghĩa mà các team vận hành những hệ thống này trên production hiểu?
**Mức độ:** `Senior`

Guardrail là các biện pháp kiểm soát mà ứng dụng áp đặt xung quanh model: sàng lọc đầu vào, kiểm tra đầu ra, giới hạn hành động. System prompt giúp model cư xử đúng, nhưng nó vẫn chỉ là một chỉ dẫn mà một cuộc tấn công có thể ghi đè; guardrail là code hoặc một bước kiểm tra riêng, và ứng dụng hành động theo kết luận của nó, bất kể model đã sinh ra gì.

### #552. Model của nhà cung cấp đã từ chối các yêu cầu rõ ràng là độc hại. Vì sao ứng dụng của bạn vẫn cần chính sách nội dung riêng?
**Mức độ:** `Senior`

Tính năng an toàn có sẵn bao quát các tác hại chung. Việc một trợ lý ngân hàng có được nói về đối thủ cạnh tranh, tư vấn thuế hay chấp nhận chuyện ngoài lề hay không là quyết định của bạn, và bạn thực thi nó bằng các bộ lọc, blocklist và bước kiểm tra có thể cấu hình của riêng mình. Chính sách sử dụng của nhà cung cấp vẫn áp dụng chồng lên: chính sách của bạn thu hẹp những gì được phép, nó không thay thế các quy tắc của nhà cung cấp.

### #553. Một agent có thể đọc bản ghi, soạn email, hoàn tiền và xóa tài khoản. Bạn nên quyết định thế nào xem hành động nào của nó cần con người phê duyệt trước?
**Mức độ:** `Senior`

Việc đọc dữ liệu có thể để tự động; một lần hoàn tiền hay một lần xóa thay đổi thế giới thực và có thể không hoàn tác được, nên phải có người đồng ý trước khi nó chạy. Framework agent của Anthropic đi theo đúng ranh giới đó: mặc định chỉ đọc, phải phê duyệt trước khi sửa đổi hệ thống. Để model tự chấm độ tự tin của mình là chuyển quyết định vào chính thành phần mà bạn đang cố kiểm soát.

### #554. Vì sao một team nên viết chính sách guardrail của mình, kèm các ví dụ ranh giới, trước khi chọn classifier hay prompt?
**Mức độ:** `Senior`

Hướng dẫn moderation của Anthropic bắt đầu bằng việc liệt kê nội dung nên và không nên bị gắn cờ, kể cả các trường hợp biên, và chỉ sau đó mới rút ra các danh mục. Trường hợp rõ ràng thì dễ; phần khó là một phép ẩn dụ như killed it, hay một yêu cầu nằm sát ranh giới phạm vi. Một chính sách chỉ bao gồm các trường hợp hiển nhiên sẽ phó mặc mọi quyết định ranh giới cho việc classifier tình cờ làm gì.

### #555. Lợi ích chính của việc sàng lọc request của người dùng bằng một guardrail đầu vào trước lần gọi model chính là gì?
**Mức độ:** `Senior`

Một model nhẹ, một blocklist hay một classifier có thể từ chối request với chi phí thấp, trước lần gọi tốn kém và trước khi bất kỳ tool nào nhìn thấy nó. Nó không làm phần còn lại trở nên an toàn: một request trông vô hại vẫn có thể tạo ra câu trả lời có vấn đề hoặc kéo văn bản độc hại từ một tài liệu vào, đó là lý do các bước kiểm tra đầu ra vẫn được giữ lại.

### #556. Một bot hỗ trợ vượt qua mọi bước kiểm tra đầu vào. Rủi ro nào chỉ guardrail đầu ra mới bắt được trước khi người dùng nhìn thấy?
**Mức độ:** `Senior`

Bước sàng lọc đầu vào đánh giá những gì người dùng gửi; nó không thể thấy những gì model viết ra. Bộ lọc đầu ra kiểm tra văn bản được sinh ra, ví dụ tìm dữ liệu cá nhân hoặc nội dung được bảo hộ, và có thể chặn nó trước khi đến tay người dùng hoặc được chuyển cho một tool. Cả hai lớp đều chạy vì mỗi lớp thấy được điều mà lớp kia không thấy.

### #557. Khi nào bạn nên chọn một model thứ hai làm bộ kiểm tra guardrail thay vì regular expression hay một classifier chuyên dụng?
**Mức độ:** `Senior`

Quy tắc nhanh, rẻ và dễ đoán nhưng chỉ khớp với những gì bạn đã viết. Một classifier đã huấn luyện bao quát các danh mục cố định ở quy mô lớn. Một model thì đọc được ngữ cảnh: hướng dẫn eval của Anthropic dùng model để phát hiện thông tin sức khỏe ngầm định mà các hệ thống dựa trên quy tắc bỏ sót. Cái giá là độ trễ, chi phí, kết quả dao động giữa các lần chạy, và việc nó chịu ảnh hưởng từ chính văn bản mà nó đang đánh giá.

### #558. Bạn sàng lọc trước các request bằng một model nhỏ, nhanh. Vì sao kết luận của nó nên là một giá trị bị ràng buộc theo schema thay vì văn bản tự do?
**Mức độ:** `Senior`

Bước sàng lọc mức độ vô hại của Anthropic ràng buộc câu trả lời của model nhỏ thành một giá trị boolean bằng structured outputs, để code có thể hành động trực tiếp dựa trên nó. Schema chi phối hình thức, không chi phối phán đoán hay tính đầy đủ: model sàng lọc vẫn có thể tự từ chối chính request đó, và tài liệu khuyên coi một response có stop_reason là refusal là một kết luận độc hại.

### #559. Bạn nên đặt ngưỡng chặn của một classifier guardrail cho một sản phẩm cụ thể như thế nào?
**Mức độ:** `Senior`

Ngưỡng là sự đánh đổi giữa false positive và false negative. Hướng dẫn của scikit-learn lưu ý rằng một ngưỡng mặc định cố định hiếm khi là lý tưởng, và đưa ra một ví dụ y khoa trong đó bỏ sót một ca dương tính tốn kém hơn nhiều so với một lần xét nghiệm thêm, nên ngưỡng được hạ xuống. Một ứng dụng cho trẻ em và một công cụ nội bộ cho nhà phân tích cân nhắc hai loại sai lầm đó rất khác nhau.

### #560. Bước kiểm tra an toàn nội dung của bạn bị timeout trên một request. Fail-closed nghĩa là gì, và khi nào đó là lựa chọn đúng?
**Mức độ:** `Senior`

Fail-open cho lưu lượng đi qua khi guardrail gặp lỗi, ưu tiên tính sẵn sàng; fail-closed chặn lại, ưu tiên an toàn. Đừng giả định có sẵn một hành vi mặc định: khi content filter của Azure không khả dụng, completion được trả về mà không qua lọc, kèm một lỗi trong content_filter_results, nên một ứng dụng không bao giờ đọc trường đó đang fail-open mà không hề biết.

### #561. Một trợ lý hỗ trợ khách hàng xử lý tên khách hàng và số thẻ. Cách nào hợp lý để xử lý dữ liệu cá nhân này?
**Mức độ:** `Senior`

Các dịch vụ phát hiện PII tìm ra tên, địa chỉ và số tài khoản rồi trả về văn bản đã được che, dùng trước khi lưu trữ, phân tích dữ liệu hoặc xử lý AI ở các bước sau. Placeholder giữ cho văn bản vẫn dùng được với model; ứng dụng nắm bảng ánh xạ, nên có thể hiển thị giá trị thật cho người dùng được phép, như trợ lý của Elastic làm với hai chế độ xem ẩn danh và văn bản gốc.

### #562. Trong một trợ lý RAG, bước kiểm tra groundedness xác minh điều gì trước khi câu trả lời được hiển thị cho người dùng?
**Mức độ:** `Senior`

Groundedness so sánh response với các nguồn grounding của nó: một câu trả lời nói 5% trong khi nguồn ghi 4.5% là không grounded, kể cả khi 5% đúng ở nơi khác. Bạn có thể yêu cầu model tìm một trích dẫn hỗ trợ cho từng khẳng định và rút lại những khẳng định nó không chứng minh được, hoặc chạy một detector riêng. Bước này kiểm tra độ trung thành với nguồn, chứ không kiểm tra việc truy xuất có tìm đúng nguồn hay không.

### #563. Một agent yêu cầu một quản lý phê duyệt một bước. Yêu cầu phê duyệt phải hiển thị gì để quyết định thực sự có ý nghĩa?
**Mức độ:** `Senior`

Agent Framework của Microsoft đưa cho người phê duyệt lời gọi function đang chờ, kèm tên và tham số. Bản tóm tắt do model viết có thể bỏ sót hoặc mô tả sai những gì sẽ chạy, và văn bản bị inject có thể định hướng nó. Lần phê duyệt cũng gắn chặt với đúng lời gọi đó: framework bỏ qua một phê duyệt không khớp với request nào đang chờ, nên một response bị phát lại không thể cho phép một hành động khác.

### #564. Điều gì phân biệt thiết kế human-on-the-loop với thiết kế human-in-the-loop cho các hành động của agent?
**Mức độ:** `Senior`

Xem xét sau sự việc chỉ hiệu quả khi việc hoàn tác là có thật. Checkpoint của Claude Code khôi phục các file mà tool chỉnh sửa của nó đã thay đổi, nhưng một file chỉ bị thay đổi bởi lệnh shell vẫn giữ nguyên như vậy, và không gì có thể tua lại một tác động nằm ngoài máy. Vì vậy, một thiết kế xem xét sau chỉ an toàn ngang với đường hoàn tác mà nó dựa vào.

### #565. Khi nào một bot hỗ trợ nên chuyển cho nhân viên là người thật, và những gì nên được chuyển kèm theo cuộc hội thoại?
**Mức độ:** `Senior`

Copilot Studio chuyển tiếp ngầm định khi người dùng yêu cầu gặp người thật hoặc khi nó không xác định được ý định, và chuyển tiếp tường minh từ các topic cần đến con người. Nó chuyển giao toàn bộ cuộc hội thoại cùng các biến context để nhân viên trực có thể tiếp tục từ chỗ bot dừng lại. Giữ chân một người dùng đã yêu cầu rõ ràng được gặp người thật chỉ gây thêm phiền toái.

### #566. Một agent cần sự phê duyệt của quản lý, việc này có thể mất hàng giờ. Nó nên chờ quyết định như thế nào?
**Mức độ:** `Senior`

Mẫu durable human interaction thông báo cho người phê duyệt, rồi cho một durable timer chạy đua với một sự kiện bên ngoài, với trạng thái do runtime quản lý nên không có gì phải tiếp tục chạy. Nếu người đó trả lời trước, workflow tiếp tục; nếu timer thắng, một nhánh định sẵn sẽ chạy, chẳng hạn từ chối request. Chờ mãi mãi khiến công việc bị kẹt mà không ai chịu trách nhiệm.

### #567. Một bản ghi audit cho hành động agent đã được phê duyệt nên chứa gì để hữu ích cho lần rà soát sau này?
**Mức độ:** `Senior`

Audit log cho ứng dụng AI ghi lại người dùng nào đã tương tác, khi nào và ở đâu, các tài nguyên được truy cập và bất kỳ chính sách nào đã chặn truy cập. Với một lần phê duyệt, điều mấu chốt là những gì người phê duyệt thực sự đã thấy: dữ liệu đã thay đổi kể từ đó không thể dựng lại được, và một bản tóm tắt không thể cho thấy các tham số được duyệt có đúng là những tham số đã chạy hay không.

### #568. Vì sao nên thực thi hạn mức hoàn tiền hay danh sách domain người nhận được phép bằng code thay vì trong system prompt?
**Mức độ:** `Senior`

Prompt chỉ yêu cầu; code mới thực thi. Một gateway có thể giới hạn token theo từng key bằng quota trả về 403 khi vượt mức, và tool web fetch nhận danh sách allowed_domains và max_uses. Những giới hạn này vẫn giữ vững ngay cả khi một chỉ dẫn bị inject hay một kế hoạch rối rắm đẩy model thử làm điều khác, đó là lý do giới hạn nên đặt ở nơi hành động được thực thi.

### #569. Khi chuyển từ trợ lý chat sang agent có tool, guardrail phải kiểm tra thêm điều gì mà trước đây chúng không kiểm tra?
**Mức độ:** `Senior`

Trong chat, rủi ro nằm ở văn bản. Agent thì thay đổi hệ thống, nên một bước gây hại có thể nằm trọn trong tên tool và tham số của nó trong khi phần văn bản hiển thị trông vẫn ổn. Bước kiểm tra task adherence của Azure gắn cờ các lời gọi tool hoặc đầu vào lệch với ý định của người dùng, và Anthropic cũng khuyên nên sàng lọc đầu ra của tool trước khi agent hành động dựa trên chúng.

### #570. Ba bước kiểm tra guardrail độc lập, mỗi bước đều làm tăng độ trễ. Làm sao hạn chế độ trễ chúng thêm vào mà không bỏ bước nào?
**Mức độ:** `Senior`

Anthropic mô tả guardrail như một trường hợp của parallelization: một instance model trả lời trong khi một instance khác sàng lọc, cách này thường tốt hơn một lần gọi làm cả hai việc. Các bước kiểm tra song song chỉ thêm độ trễ của bước chậm nhất, nhưng lời gọi chính vẫn bị tính phí ngay cả khi một bước kiểm tra sau đó chặn nó. Chế độ chạy cũng quan trọng: groundedness detection của Azure có chế độ nhanh cho sử dụng online và chế độ reasoning để debug.

### #571. Một người dùng liên tục kích hoạt cùng một lời từ chối bằng các lần thử jailbreak được diễn đạt lại. Ngoài việc chặn từng request, hệ thống nên làm gì?
**Mức độ:** `Senior`

Từng request riêng lẻ có thể chỉ trông như nằm ở ranh giới; chính sự lặp lại mới là tín hiệu. Anthropic gợi ý cảnh báo những người vi phạm nhiều lần và throttle hoặc cấm họ, còn abuse monitoring của Azure chấm điểm tần suất, mức độ nghiêm trọng và ý định theo thời gian, có thông báo trước khi đình chỉ, trừ các trường hợp nghiêm trọng. Siết bộ lọc với tất cả mọi người là trừng phạt người dùng hợp lệ vì hành vi của một tài khoản.

### #572. Một team nên test guardrail của mình như thế nào để một thay đổi về prompt hay model không âm thầm làm chúng yếu đi?
**Mức độ:** `Senior`

Guardrail có thể thất bại theo cả hai chiều, nên bộ test cần các request vô hại phải được cho qua, các cuộc tấn công phải bị chặn, và các trường hợp mơ hồ. Hướng dẫn eval của Anthropic khuyên đưa vào các trường hợp biên và tự động hóa việc chấm điểm, ưu tiên số lượng lớn hơn là một vài trường hợp chấm tay. Red-teaming với các tài liệu chứa chỉ dẫn bị inject cũng thuộc về cùng bộ test đó.
