# 22. Hệ thống multi-agent

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#444** (`Senior`) — Trong thiết kế orchestrator và subagent, công việc luân chuyển giữa agent chính và các subagent của nó như thế nào?
- **#445** (`Senior`) — Theo phân tích của Anthropic về hệ thống research của mình, điều gì chủ yếu giải thích việc nhiều agent làm tốt hơn một agent đơn lẻ ở các tác vụ nghiên cứu khó?
- **#446** (`Senior`) — Tác vụ nào phù hợp với một agent đơn lẻ hơn là với một orchestrator có các subagent chạy song song?
- **#447** (`Senior`) — Một orchestrator giao việc research cho một subagent. Brief nào cung cấp cho subagent những gì nó cần để làm việc mà không chồng chéo với các subagent khác?
- **#448** (`Senior`) — Một agent chính chỉ bảo ba subagent nghiên cứu về tình trạng thiếu hụt chất bán dẫn. Lỗi nào có khả năng xảy ra nhất?
- **#449** (`Senior`) — Vì sao một team phải cân nhắc giá trị của tác vụ trước khi chọn thiết kế multi-agent thay vì một agent đơn lẻ?
- **#450** (`Senior`) — Loại workload nào phù hợp nhất với thiết kế multi-agent?
- **#451** (`Senior`) — Các phiên bản đầu của một research agent tạo ra nhiều subagent ngay cả với câu hỏi đơn giản. Anthropic mô tả cách khắc phục nào?
- **#452** (`Senior`) — Chuyển từ subagent tuần tự sang song song đã giảm mạnh thời gian wall-clock. Team nên chuẩn bị cho rủi ro vận hành mới nào?
- **#453** (`Senior`) — Các phát hiện đi từ subagent, qua bản tóm tắt của agent chính, vào báo cáo cuối cùng, và chi tiết bị thất lạc. Thiết kế nào giảm được sự mất mát này?
- **#454** (`Senior`) — Một agent chính đợi mọi subagent trong một batch hoàn tất rồi mới tiếp tục. Chi phí chính của thiết kế đồng bộ này là gì?
- **#455** (`Senior`) — Năm subagent trả về báo cáo research. Agent chính nên làm gì trước khi trả lời người dùng?
- **#456** (`Senior`) — Một team chạy subagent trên model nhỏ hơn, rẻ hơn và dành model mạnh nhất cho agent chính. Điều này dễ làm giảm chất lượng nhất ở đâu?
- **#457** (`Senior`) — Một subagent báo rằng nó đã hoàn thành nhiệm vụ và đã xác nhận bản fix hoạt động. Vì sao agent chính nên kiểm tra điều này trước khi dựa vào nó?
- **#458** (`Senior`) — Vì sao một agent evaluator riêng thường hiệu quả hơn việc yêu cầu agent generator tự phê bình output của chính nó?
- **#459** (`Senior`) — Hai subagent trả về kết luận mâu thuẫn nhau về cùng một dữ kiện. Điều gì giúp agent chính giải quyết tốt tình huống này?
- **#460** (`Senior`) — Việc phối hợp các agent qua một task list hoặc file dùng chung mang lại gì so với việc gửi message trực tiếp giữa chúng?
- **#461** (`Senior`) — Hai coding agent trong cùng một lượt chạy liên tục ghi đè thay đổi của nhau trên cùng một module. Cách khắc phục nào giải quyết đúng nguyên nhân?
- **#462** (`Senior`) — Một trong sáu subagent của một lượt research kéo dài bị timeout. Orchestration nên hỗ trợ hành vi nào?
- **#463** (`Senior`) — Nền tảng agent của bạn chạy các job research kéo dài nhiều phút. Bạn nên rollout phiên bản mới của code agent như thế nào?
- **#464** (`Senior`) — Khi nào các subagent chuyên biệt, mỗi subagent có prompt và bộ tool riêng, làm tốt hơn nhiều bản sao của cùng một agent đa năng?
- **#465** (`Senior`) — Nếu subagent được phép tạo subagent của riêng nó, vì sao harness nên giới hạn độ sâu lồng nhau?

---

## Câu hỏi & Câu trả lời nhanh

### #444. Trong thiết kế orchestrator và subagent, công việc luân chuyển giữa agent chính và các subagent của nó như thế nào?
**Mức độ:** `Senior`

Agent chính tự quyết định các subtask dựa trên chính yêu cầu, nên chúng không được cố định sẵn trong code, và mỗi subagent khám phá trong một context window sạch trước khi gửi lại kết quả đã cô đọng. Context dùng chung chính là điều mà pattern này tránh: việc tìm kiếm chi tiết được cô lập trong các subagent, còn agent chính lo tổng hợp.

### #445. Theo phân tích của Anthropic về hệ thống research của mình, điều gì chủ yếu giải thích việc nhiều agent làm tốt hơn một agent đơn lẻ ở các tác vụ nghiên cứu khó?
**Mức độ:** `Senior`

Anthropic nhận thấy lượng token sử dụng giải thích phần lớn mức chênh lệch hiệu năng trên một benchmark về browsing: hệ thống multi-agent hiệu quả chủ yếu vì cho phép chi đủ token cho bài toán. Các context window riêng biệt bổ sung năng lực suy luận song song; chúng không dùng chung một bộ nhớ, và việc các agent trao đổi với nhau không phải là thứ tạo ra mức cải thiện.

### #446. Tác vụ nào phù hợp với một agent đơn lẻ hơn là với một orchestrator có các subagent chạy song song?
**Mức độ:** `Senior`

Thiết lập multi-agent đáng giá khi các subtask độc lập với nhau. Các bước gắn chặt với nhau, state dùng chung và công việc tuần tự khiến subagent có ít việc để làm song song và buộc phải bàn giao liên tục; phần lớn tác vụ coding có ít phần chạy song song được hơn so với research. Ngược lại, chia một đợt review thành các góc nhìn độc lập là trường hợp phù hợp đã được ghi nhận.

### #447. Một orchestrator giao việc research cho một subagent. Brief nào cung cấp cho subagent những gì nó cần để làm việc mà không chồng chéo với các subagent khác?
**Mức độ:** `Senior`

Subagent bắt đầu mà không có lịch sử của agent chính, nên brief là tất cả những gì nó biết. Anthropic liệt kê bốn yếu tố: mục tiêu, định dạng output, hướng dẫn về tool và nguồn, và ranh giới nhiệm vụ rõ ràng. Sao chép toàn bộ lịch sử vừa tốn token vừa không cho biết phần nào của bài toán thuộc về subagent này.

### #448. Một agent chính chỉ bảo ba subagent nghiên cứu về tình trạng thiếu hụt chất bán dẫn. Lỗi nào có khả năng xảy ra nhất?
**Mức độ:** `Senior`

Anthropic đã gặp trường hợp này với các brief chỉ một dòng: subagent hiểu sai nhiệm vụ hoặc lặp lại tìm kiếm của nhau, một subagent tìm hiểu một cuộc khủng hoảng cũ hơn trong khi hai subagent khác trùng lặp cùng một góc nhìn hiện tại. Cái giá không chỉ là tốc độ: công sức trùng lặp và những khoảng trống không ai đảm nhận đều làm câu trả lời cuối cùng kém đi.

### #449. Vì sao một team phải cân nhắc giá trị của tác vụ trước khi chọn thiết kế multi-agent thay vì một agent đơn lẻ?
**Mức độ:** `Senior`

Anthropic đo được agent dùng số token gấp vài lần một cuộc chat, còn hệ thống multi-agent lại gấp vài lần hơn nữa, nên chất lượng tăng thêm chỉ hợp lý với những tác vụ đủ giá trị để trả cho nó. Giá mỗi token không đổi: chi phí tăng vì có nhiều context window, mỗi cái đều tiêu tốn token.

### #450. Loại workload nào phù hợp nhất với thiết kế multi-agent?
**Mức độ:** `Senior`

Anthropic liệt kê ba trường hợp phù hợp: công việc theo chiều rộng có thể song song hóa mạnh, lượng thông tin vượt quá một context window, và giao tiếp với nhiều tool phức tạp. Pipeline tuần tự cố định là workflow, còn công việc nhạy cảm với độ trễ hoặc đòi hỏi nhất quán chặt chẽ sẽ chịu thiệt vì chi phí phối hợp và thời gian tăng thêm mà subagent mang lại.

### #451. Các phiên bản đầu của một research agent tạo ra nhiều subagent ngay cả với câu hỏi đơn giản. Anthropic mô tả cách khắc phục nào?
**Mức độ:** `Senior`

Agent đánh giá kém mức công sức mà một yêu cầu xứng đáng, nên các quy tắc co giãn được viết thẳng vào prompt: một agent với vài tool call cho một dữ kiện đơn giản, vài subagent cho một phép so sánh, nhiều subagent với trách nhiệm được phân chia cho research phức tạp. Một giới hạn cố định dùng cho mọi lần cũng sẽ lãng phí y như vậy với các câu hỏi dễ.

### #452. Chuyển từ subagent tuần tự sang song song đã giảm mạnh thời gian wall-clock. Team nên chuẩn bị cho rủi ro vận hành mới nào?
**Mức độ:** `Senior`

Chạy các subagent cùng lúc rút ngắn lượt chạy nhưng dồn cùng lượng token vào một khoảng thời gian ngắn. Rate limit được đặt theo từng tổ chức, tính bằng số request và số token mỗi phút; các đợt tăng đột biến ngắn có thể gây lỗi 429, và ramp limit được áp dụng sau một đợt tăng mạnh. Song song hóa không thay đổi số token của mỗi request, và API stateless giữ các request tách biệt nhau.

### #453. Các phát hiện đi từ subagent, qua bản tóm tắt của agent chính, vào báo cáo cuối cùng, và chi tiết bị thất lạc. Thiết kế nào giảm được sự mất mát này?
**Mức độ:** `Senior`

Mỗi lần đi qua một bản tóm tắt lại rơi mất chi tiết, giống trò tam sao thất bản, và việc dồn mọi output qua agent chính cũng tốn token. Anthropic cho subagent lưu kết quả như code, báo cáo hay visualization vào hệ thống bên ngoài và chỉ gửi lại tham chiếu, để output cuối cùng có thể dùng nguyên vẹn sản phẩm gốc. Thêm các lớp tóm tắt chỉ làm mất mát tệ hơn.

### #454. Một agent chính đợi mọi subagent trong một batch hoàn tất rồi mới tiếp tục. Chi phí chính của thiết kế đồng bộ này là gì?
**Mức độ:** `Senior`

Orchestration đồng bộ dễ phối hợp, đó là lý do Anthropic chọn nó, nhưng agent chính không thể điều hướng subagent và subagent chậm nhất sẽ chặn cả batch. Thực thi bất đồng bộ loại bỏ điểm nghẽn đó, đổi lại là việc phối hợp kết quả, giữ state nhất quán và kiểm soát lan truyền lỗi trở nên khó hơn, chính là những vấn đề mà các phương án còn lại mô tả.

### #455. Năm subagent trả về báo cáo research. Agent chính nên làm gì trước khi trả lời người dùng?
**Mức độ:** `Senior`

Agent chính tổng hợp kết quả và quyết định có cần research thêm hay không, việc này có thể là tạo thêm subagent hoặc thay đổi chiến lược. Việc nối các báo cáo giữ nguyên những chỗ trùng lặp và mâu thuẫn, che mất các khoảng trống, và đẩy việc hiểu cho ra năm báo cáo sang người dùng.

### #456. Một team chạy subagent trên model nhỏ hơn, rẻ hơn và dành model mạnh nhất cho agent chính. Điều này dễ làm giảm chất lượng nhất ở đâu?
**Mức độ:** `Senior`

Hệ thống research của Anthropic dùng một agent chính mạnh hơn cùng các subagent nhỏ hơn, và chuyển các công việc tập trung sang model chi phí thấp là một cách giảm chi phí phổ biến. Nhưng token không phải yếu tố duy nhất: nâng cấp model mang lại mức cải thiện lớn hơn so với tăng gấp đôi ngân sách token, nên các subtask đòi hỏi phán đoán thực sự là nơi model yếu hơn lộ rõ.

### #457. Một subagent báo rằng nó đã hoàn thành nhiệm vụ và đã xác nhận bản fix hoạt động. Vì sao agent chính nên kiểm tra điều này trước khi dựa vào nó?
**Mức độ:** `Senior`

Agent luôn có xu hướng thiên về tích cực khi mô tả hoặc chấm điểm công việc của chính mình, và câu trả lời bị hallucination trả về với cùng giọng điệu như câu trả lời đúng. Yêu cầu subagent đưa ra bằng chứng như nguồn, trích dẫn hoặc output của test giúp agent chính kiểm chứng các nhận định; dù vậy, thông tin quan trọng vẫn cần được xác thực.

### #458. Vì sao một agent evaluator riêng thường hiệu quả hơn việc yêu cầu agent generator tự phê bình output của chính nó?
**Mức độ:** `Senior`

Agent có xu hướng thiên về tích cực khi chấm điểm công việc của chính mình. Tách người làm khỏi giám khảo có ích vì prompt của giám khảo có thể được tinh chỉnh riêng cho đến khi nó giữ được thái độ phê phán. Evaluator vẫn là một model với sự dễ dãi riêng: các phiên bản đầu phát hiện ra vấn đề thật rồi lại tự thuyết phục mình bỏ qua, nên log của nó cần được review.

### #459. Hai subagent trả về kết luận mâu thuẫn nhau về cùng một dữ kiện. Điều gì giúp agent chính giải quyết tốt tình huống này?
**Mức độ:** `Senior`

Các kết luận không kèm bằng chứng thì không thể so sánh với nhau, và giọng điệu tự tin không nói lên điều gì về độ chính xác. Khi các nhận định đi kèm nguồn và trích dẫn, agent chính có thể kiểm tra chúng, ưu tiên nguồn có thẩm quyền hơn nguồn yếu, và loại bỏ những gì không có trích dẫn nào hỗ trợ. Bản thân việc output không nhất quán đã là dấu hiệu cho thấy một nhận định có thể là hallucination.

### #460. Việc phối hợp các agent qua một task list hoặc file dùng chung mang lại gì so với việc gửi message trực tiếp giữa chúng?
**Mức độ:** `Senior`

Task list dùng chung cho phép agent nhận việc, đánh dấu tiến độ và thấy việc nào đang bị chặn, còn các sản phẩm được ghi ra thì tồn tại lâu hơn context của bất kỳ agent nào. Message trực tiếp phù hợp để thảo luận và phản biện phát hiện của nhau, nhưng không cho một góc nhìn duy nhất về trạng thái. Mỗi agent vẫn giữ context window riêng: sản phẩm ghi ra là kênh trao đổi, không phải bộ nhớ dùng chung.

### #461. Hai coding agent trong cùng một lượt chạy liên tục ghi đè thay đổi của nhau trên cùng một module. Cách khắc phục nào giải quyết đúng nguyên nhân?
**Mức độ:** `Senior`

Hai agent cùng sửa một file sẽ dẫn đến ghi đè. Các cách khắc phục được ghi nhận đều mang tính cấu trúc: chia việc để mỗi agent sở hữu các file khác nhau, hoặc cho mỗi agent một bản sao cô lập của repository, chẳng hạn một git worktree riêng, rồi tích hợp thay đổi sau đó. Lưu thường xuyên hơn chỉ khiến bên ghi cuối cùng thắng nhanh hơn.

### #462. Một trong sáu subagent của một lượt research kéo dài bị timeout. Orchestration nên hỗ trợ hành vi nào?
**Mức độ:** `Senior`

Agent có state và lỗi sẽ cộng dồn, nên khởi động lại một lượt chạy dài rất tốn kém. Anthropic tiếp tục từ chỗ xảy ra lỗi và nhận thấy việc báo cho agent biết một tool đang lỗi rồi để nó tự thích ứng mang lại hiệu quả tốt, kết hợp với retry tất định và checkpoint. Giấu lỗi sẽ lấy mất thông tin mà agent chính cần để ra quyết định.

### #463. Nền tảng agent của bạn chạy các job research kéo dài nhiều phút. Bạn nên rollout phiên bản mới của code agent như thế nào?
**Mức độ:** `Senior`

Lượt chạy agent có state và có thể đang làm dở bất cứ lúc nào, nên chuyển tất cả cùng lúc sẽ làm hỏng chúng. Anthropic dùng rainbow deployment, chuyển traffic dần dần từ bản cũ sang bản mới trong khi cả hai cùng chạy. Bản thân API của model là stateless: mọi state mà một lượt chạy cần đều nằm trong hệ thống của bạn, không nằm phía nhà cung cấp.

### #464. Khi nào các subagent chuyên biệt, mỗi subagent có prompt và bộ tool riêng, làm tốt hơn nhiều bản sao của cùng một agent đa năng?
**Mức độ:** `Senior`

Các agent riêng biệt mang lại sự tách biệt trách nhiệm (separation of concerns): tool, prompt và hướng khám phá riêng. Một reviewer duy nhất thường bám chặt vào một loại vấn đề, nên giao cho các reviewer những góc nhìn riêng như bảo mật, hiệu năng và test giúp mỗi góc nhìn được chú ý trọn vẹn. Bộ tool hẹp cũng giới hạn những gì một vai trò có thể làm. Các bản sao giống hệt nhau thì hợp với việc bỏ phiếu cho cùng một tác vụ.

### #465. Nếu subagent được phép tạo subagent của riêng nó, vì sao harness nên giới hạn độ sâu lồng nhau?
**Mức độ:** `Senior`

Mỗi tầng lại có thể tỏa nhánh tiếp, nên số token và số agent tăng theo cấp số nhân và một lượt chạy có thể tiêu tốn vượt xa mức yêu cầu xứng đáng. Ví dụ, Claude Code chỉ cho phép subagent lồng nhau đến một độ sâu có thể cấu hình và không cung cấp tool tạo subagent khi đã chạm giới hạn. Mỗi subagent lồng nhau vẫn có context window riêng.
