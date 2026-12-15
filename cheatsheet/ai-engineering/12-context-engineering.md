# 12. Context Engineering

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 21 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#230** (`Mid-level`) — Trong một agent chạy qua nhiều lượt, context engineering chủ yếu là việc gì?
- **#231** (`Mid-level`) — Vì sao việc thêm mọi tài liệu có thể liên quan vào context của agent lại có thể khiến câu trả lời của nó tệ hơn?
- **#232** (`Mid-level`) — Compaction và context editing khác nhau thế nào trong một agent chạy dài?
- **#233** (`Mid-level`) — Mục tiêu nào mô tả đúng nhất một cách làm context engineering tốt cho agent?
- **#234** (`Mid-level`) — System prompt của một agent đã được tinh chỉnh cho đến khi từng test prompt riêng lẻ đều pass, vậy mà agent vẫn đi lệch hướng sau nhiều tool call. Vì sao chỉ viết lại prompt đó hiếm khi khắc phục được?
- **#235** (`Mid-level`) — Viết system prompt ở đúng "độ cao" (altitude) nghĩa là gì đối với một agent?
- **#236** (`Mid-level`) — Vì sao một file chỉ dẫn của dự án được tải lúc bắt đầu mỗi phiên agent nên được giữ ngắn?
- **#237** (`Mid-level`) — Tên file, đường dẫn, timestamp và kích thước có thể giúp gì cho một agent đang khám phá một repository lớn?
- **#238** (`Mid-level`) — Trong just-in-time retrieval, agent giữ gì trong context trước khi thực sự cần đến dữ liệu?
- **#239** (`Mid-level`) — Trong một prompt chain, nơi một lần gọi trích xuất, lần tiếp theo phân loại và lần cuối soạn bản nháp, mỗi lần gọi nên nhận được gì?
- **#240** (`Mid-level`) — Vì sao nên cung cấp cho coding agent thư mục làm việc, ngày hiện tại và các lệnh có sẵn ngay từ đầu?
- **#241** (`Mid-level`) — Việc ghi chú có cấu trúc (structured note-taking) mang lại gì cho một agent đang làm một tác vụ dài nhiều bước?
- **#242** (`Mid-level`) — Vì sao nên giao một tác vụ tìm kiếm rộng trong codebase cho subagent thay vì chạy nó trong agent chính?
- **#243** (`Mid-level`) — Với một coding agent, bản tóm tắt compaction nên giữ lại những gì để công việc có thể tiếp tục suôn sẻ?
- **#244** (`Mid-level`) — Loại thông tin nào có nguy cơ bị mất cao nhất khi cuộc hội thoại của agent bị compaction?
- **#245** (`Mid-level`) — Khi các tool result cũ bị xóa khỏi context của agent, vì sao những kết quả gần đây nhất lại được giữ lại?
- **#246** (`Mid-level`) — Cách nào hợp lý để xây dựng dần system prompt của agent trong quá trình phát triển?
- **#247** (`Mid-level`) — Vì sao một tập tool lớn và chồng chéo nhau lại gây hại cho agent, ngay cả khi mọi tool đều hoạt động đúng?
- **#248** (`Mid-level`) — Trong hai quy tắc mâu thuẫn nhau, có lần chạy agent làm theo quy tắc này, có lần lại theo quy tắc kia; bạn nên làm gì trước tiên?
- **#249** (`Mid-level`) — Một agent đã thực hiện một tool call sai ở giữa một lần chạy dài; cách đáng tin cậy nhất để tìm ra nguyên nhân là gì?
- **#250** (`Mid-level`) — Cặp tác vụ và kỹ thuật dài hạn (long-horizon) nào tuân theo hướng dẫn thông thường để giữ cho context của agent hữu ích?

---

## Câu hỏi & Câu trả lời nhanh

### #230. Trong một agent chạy qua nhiều lượt, context engineering chủ yếu là việc gì?
**Mức độ:** `Mid-level`

Context engineering coi context là một tài nguyên hữu hạn và chọn lọc những gì model thấy mỗi lần được gọi: system prompt, tool, dữ liệu được truy xuất, lịch sử. Viết tốt một prompt là một phần của việc này, nhưng context của agent thay đổi ở mỗi lượt, nên lựa chọn phải được thực hiện lại ở từng bước.

### #231. Vì sao việc thêm mọi tài liệu có thể liên quan vào context của agent lại có thể khiến câu trả lời của nó tệ hơn?
**Mức độ:** `Mid-level`

Hiện tượng này gọi là context rot: khi số token tăng lên, khả năng model nhớ lại thông tin từ context giảm đi, giống như một ngân sách chú ý có hạn bị dàn mỏng ra. Không có gì bị âm thầm nén lại hay bỏ qua; mọi thứ đều được đọc, nhưng tín hiệu bị pha loãng. Mỗi token thêm vào cũng bị tính phí lại ở mỗi lượt.

### #232. Compaction và context editing khác nhau thế nào trong một agent chạy dài?
**Mức độ:** `Mid-level`

Compaction yêu cầu model viết một bản tóm tắt và thay thế phần lịch sử cũ hơn bằng bản tóm tắt đó. Context editing thì có chọn lọc: API bỏ đi các tool result cũ nhất, hoặc các thinking block cũ, và để lại một placeholder cho biết chúng đã bị xóa. Client vẫn giữ toàn bộ lịch sử chưa chỉnh sửa; editing chỉ thay đổi những gì được gửi tới model.

### #233. Mục tiêu nào mô tả đúng nhất một cách làm context engineering tốt cho agent?
**Mức độ:** `Mid-level`

Vì sự chú ý là một ngân sách có hạn, mỗi token phải xứng đáng với vị trí của nó. Mục tiêu không phải là kích thước tối thiểu chỉ để tối thiểu, cũng không phải một hạn mức cố định: đó là lượng context ít nhất mà vẫn mang đủ những gì tác vụ cần. Lấp đầy window bằng tài liệu chỉ đơn thuần có liên quan sẽ pha loãng những phần thực sự quan trọng.

### #234. System prompt của một agent đã được tinh chỉnh cho đến khi từng test prompt riêng lẻ đều pass, vậy mà agent vẫn đi lệch hướng sau nhiều tool call. Vì sao chỉ viết lại prompt đó hiếm khi khắc phục được?
**Mức độ:** `Mid-level`

Prompt engineering trau chuốt phần văn bản chỉ dẫn, phù hợp với các tác vụ một lượt. Trong một agent, system prompt được gửi lại ở mọi request, nhưng nó nằm giữa các định nghĩa tool, tool result và lịch sử, những thứ tăng lên sau mỗi lượt. Context engineering chọn lọc toàn bộ những thứ đó, nên cách khắc phục thường nằm ở những gì khác được đưa vào window.

### #235. Viết system prompt ở đúng "độ cao" (altitude) nghĩa là gì đối với một agent?
**Mức độ:** `Mid-level`

Hai kiểu thất bại nằm ở hai thái cực: logic hard-code vốn dễ vỡ và tốn kém để bảo trì, và hướng dẫn mơ hồ vốn giả định model có cùng kiến thức nền mà thực ra nó không có. Độ cao phù hợp đưa ra các heuristic rõ ràng trong những phần được tổ chức mạch lạc, để model có thể xử lý cả những trường hợp mà người viết không liệt kê.

### #236. Vì sao một file chỉ dẫn của dự án được tải lúc bắt đầu mỗi phiên agent nên được giữ ngắn?
**Mức độ:** `Mid-level`

Chỉ dẫn luôn tải sẵn được gửi kèm mọi request trong phiên, nên mỗi dòng bị tính phí lặp đi lặp lại và làm loãng phần còn lại. Tài liệu của Claude Code lưu ý rằng file chỉ dẫn dài tiêu tốn nhiều context hơn và có thể làm giảm mức tuân thủ. Những chỉ dẫn chỉ cần cho một số tác vụ nên được đặt trong nội dung tải theo nhu cầu.

### #237. Tên file, đường dẫn, timestamp và kích thước có thể giúp gì cho một agent đang khám phá một repository lớn?
**Mức độ:** `Mid-level`

Một file tên test_utils.py trong thư mục tests mang ý nghĩa khác với file cùng tên trong src, và thời điểm sửa đổi gần đây gợi ý về công việc đang diễn ra. Metadata này tốn ít token, nên agent có thể phân loại với chi phí thấp và chỉ tải nội dung khi cần. Nó định hướng lựa chọn; nó không thay thế việc đọc file khi câu trả lời nằm bên trong.

### #238. Trong just-in-time retrieval, agent giữ gì trong context trước khi thực sự cần đến dữ liệu?
**Mức độ:** `Mid-level`

Agent chỉ tải nội dung qua các tool của nó khi một bước cần đến, giống như cách một người dùng hệ thống file thay vì học thuộc nó. Cách này giữ cho window nhỏ và cho phép agent thấy dữ liệu hiện tại, đổi lại là việc khám phá lúc runtime chậm hơn và cần tool cùng hướng dẫn tốt để tránh đi vào ngõ cụt.

### #239. Trong một prompt chain, nơi một lần gọi trích xuất, lần tiếp theo phân loại và lần cuối soạn bản nháp, mỗi lần gọi nên nhận được gì?
**Mức độ:** `Mid-level`

Trong một workflow, code cố định đường đi, nên nó cũng biết mỗi lần gọi phụ thuộc vào gì. Mỗi lần gọi xử lý output của lần gọi trước; truyền toàn bộ transcript sẽ thêm token và nhiễu không liên quan đến bước hiện tại. Các bước kiểm tra bằng code giữa các bước có thể bắt lỗi trước khi chúng bị truyền tiếp.

### #240. Vì sao nên cung cấp cho coding agent thư mục làm việc, ngày hiện tại và các lệnh có sẵn ngay từ đầu?
**Mức độ:** `Mid-level`

Ví dụ, Claude Code tải thông tin môi trường trước prompt đầu tiên. Nêu sẵn một vài dữ kiện ổn định, dễ cung cấp ngay từ đầu chính là pattern lai: tải trước những gì gần như luôn cần, khám phá phần còn lại lúc runtime. Nếu không, agent có thể tốn nhiều lượt chạy lệnh để tìm ra chúng, hoặc đoán, chẳng hạn như giả định sai ngày.

### #241. Việc ghi chú có cấu trúc (structured note-taking) mang lại gì cho một agent đang làm một tác vụ dài nhiều bước?
**Mức độ:** `Mid-level`

Agent ghi vào một file như danh sách to-do hoặc NOTES.md và đọc lại sau khi reset hoặc compaction, nhờ đó tiến độ được giữ lại ngoài phạm vi window. Ghi chú chỉ là các tool call thông thường trên những file do ứng dụng kiểm soát; không có gì mở rộng window, và chỉ những gì được đọc lại mới đi vào context.

### #242. Vì sao nên giao một tác vụ tìm kiếm rộng trong codebase cho subagent thay vì chạy nó trong agent chính?
**Mức độ:** `Mid-level`

Subagent làm việc trong một context window sạch, có thể dùng nhiều token để khám phá, rồi trả về một bản tóm tắt ngắn. Agent chính giữ một context nhỏ, tập trung vào việc tổng hợp. Việc khám phá không miễn phí: token của nó vẫn bị tính phí và tổng mức sử dụng thường tăng lên; thứ bạn nhận được là một context chính gọn gàng.

### #243. Với một coding agent, bản tóm tắt compaction nên giữ lại những gì để công việc có thể tiếp tục suôn sẻ?
**Mức độ:** `Mid-level`

Hướng dẫn về context engineering khuyên giữ lại các quyết định kiến trúc, bug chưa giải quyết và chi tiết triển khai, đồng thời loại bỏ các tool output dư thừa. Khi tinh chỉnh prompt tóm tắt, hãy ưu tiên recall trước, rồi mới đến precision. Một bản tóm tắt chỉ nhắc lại mục tiêu sẽ buộc agent phải khám phá lại những gì nó đã biết.

### #244. Loại thông tin nào có nguy cơ bị mất cao nhất khi cuộc hội thoại của agent bị compaction?
**Mức độ:** `Mid-level`

Bộ tóm tắt quyết định điều gì quan trọng tại thời điểm compaction, và một chi tiết lúc đó trông có vẻ nhỏ có thể trở nên then chốt về sau. Tài liệu của Claude Code lưu ý rằng một chỉ dẫn chỉ được đưa ra trong cuộc hội thoại có thể biến mất sau compaction, trong khi các file chỉ dẫn gốc được tải lại từ ổ đĩa. Những ràng buộc cần tồn tại lâu dài nên được đặt bên ngoài cuộc hội thoại.

### #245. Khi các tool result cũ bị xóa khỏi context của agent, vì sao những kết quả gần đây nhất lại được giữ lại?
**Mức độ:** `Mid-level`

Khi một tool đã được gọi từ rất sâu trong lịch sử, output thô của nó hiếm khi còn cần lại; một file có thể được đọc lại hoặc một tìm kiếm có thể chạy lại. API xóa các kết quả cũ nhất trước và để lại một placeholder cho biết chúng đã bị xóa. Việc xóa làm thay đổi prefix của prompt, nên nó cũng làm cache mất hiệu lực từ điểm đó trở đi.

### #246. Cách nào hợp lý để xây dựng dần system prompt của agent trong quá trình phát triển?
**Mức độ:** `Mid-level`

Test một prompt tối giản với một model có năng lực sẽ cho thấy nó thực sự sai ở đâu; mỗi phần bổ sung sau đó nhắm vào một kiểu lỗi thực tế và có thể được kiểm chứng với chính lỗi đó. Đưa sẵn các quy tắc cho những trường hợp tưởng tượng sẽ thêm token, có thể tạo ra xung đột và đẩy prompt về phía logic cứng nhắc, khó bảo trì.

### #247. Vì sao một tập tool lớn và chồng chéo nhau lại gây hại cho agent, ngay cả khi mọi tool đều hoạt động đúng?
**Mức độ:** `Mid-level`

Các định nghĩa tool nằm trong context ở mọi request và định hình lựa chọn của agent. Hướng dẫn là dùng một tập tool tối thiểu, tự đứng độc lập, ít chồng chéo và có tham số rõ ràng: nếu một kỹ sư không thể nói nên dùng tool nào, thì không thể kỳ vọng agent làm tốt hơn. Những tập tool cồng kềnh dẫn đến gọi sai và lãng phí lượt.

### #248. Trong hai quy tắc mâu thuẫn nhau, có lần chạy agent làm theo quy tắc này, có lần lại theo quy tắc kia; bạn nên làm gì trước tiên?
**Mức độ:** `Mid-level`

Khi hai chỉ dẫn được tải vào mâu thuẫn nhau, model có thể chọn bất kỳ cái nào, và lựa chọn có thể thay đổi giữa các lần chạy. Nhấn mạnh hay thay đổi vị trí không giải quyết được việc này một cách đáng tin cậy. Cách khắc phục là kiểm tra context thực tế, bao gồm các file chỉ dẫn lồng nhau và các quy tắc tải theo nhu cầu, rồi xóa chỉ dẫn đã lỗi thời. Claude Code có một chế độ xem context cho việc kiểm tra này.

### #249. Một agent đã thực hiện một tool call sai ở giữa một lần chạy dài; cách đáng tin cậy nhất để tìm ra nguyên nhân là gì?
**Mức độ:** `Mid-level`

Model hành động dựa trên những gì nó được cung cấp, nên input ở bước thất bại thường giải thích được output: một dữ kiện bị thiếu, một tool result đã cũ, một mô tả tool gây hiểu lầm. Những framework che giấu prompt và response bên dưới khiến việc này khó hơn. Lời giải thích sau sự việc của model chỉ là một câu chuyện nghe hợp lý, không phải bản log những gì nó đã thấy.

### #250. Cặp tác vụ và kỹ thuật dài hạn (long-horizon) nào tuân theo hướng dẫn thông thường để giữ cho context của agent hữu ích?
**Mức độ:** `Mid-level`

Hướng dẫn ghép compaction với các cuộc hội thoại qua lại kéo dài, ghi chú với công việc lặp có các mốc rõ ràng, và các thiết lập multi-agent với nghiên cứu phức tạp, nơi việc khám phá song song mang lại lợi ích. Subagent trong một cuộc chat thêm chi phí điều phối mà không có lợi ích tương xứng, và một agent duy nhất làm nghiên cứu rộng sẽ lấp đầy window của nó hết nguồn này đến nguồn khác.
