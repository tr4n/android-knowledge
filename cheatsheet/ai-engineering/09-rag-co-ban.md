# 09. RAG cơ bản

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 21 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#166** (`Mid-level`) — Khi người dùng đặt câu hỏi, retrieval-augmented generation làm gì?
- **#167** (`Mid-level`) — Một nhóm thêm wiki nội bộ vào index RAG. Điều gì thay đổi trong chính model?
- **#168** (`Mid-level`) — Vì sao một pipeline RAG chia tài liệu thành các chunk trước khi embedding và index chúng?
- **#169** (`Mid-level`) — Trong một hệ thống RAG cơ bản, những bước nào chạy offline lúc indexing thay vì chạy cho mỗi câu hỏi của người dùng?
- **#170** (`Mid-level`) — Các chunk của bạn rất lớn và tìm kiếm trả về những phần dài, trong đó câu liên quan bị chìm lấp. Đây là sự đánh đổi nào?
- **#171** (`Mid-level`) — Vì sao nhiều cấu hình chunking kích thước cố định lặp lại một phần văn bản ở cuối chunk này và đầu chunk kế tiếp?
- **#172** (`Mid-level`) — Khi nào việc chia theo tiêu đề và đoạn văn thường tốt hơn cắt chunk kích thước cố định?
- **#173** (`Mid-level`) — Câu trả lời thường bỏ sót những thông tin có trong kho tài liệu, và bước truy xuất chỉ trả về 3 chunk hàng đầu. Bước đầu tiên hợp lý là gì, và cái giá của nó?
- **#174** (`Mid-level`) — Nên đặt các đoạn văn đã truy xuất trong prompt như thế nào cho một câu trả lời RAG?
- **#175** (`Mid-level`) — Chỉ dẫn nào giúp trợ lý RAG an toàn hơn khi các đoạn văn truy xuất được không chứa câu trả lời?
- **#176** (`Mid-level`) — Một bot RAG đưa ra câu trả lời sai. Bạn nên kiểm tra gì trước tiên để xác định chỗ lỗi?
- **#177** (`Mid-level`) — Vì sao nên yêu cầu model RAG gắn mỗi nhận định trong câu trả lời với một đoạn văn cụ thể?
- **#178** (`Mid-level`) — Khi bật citations cho một tài liệu trong Claude API, điều gì được trả về kèm mỗi nhận định có căn cứ?
- **#179** (`Mid-level`) — Các chunk đã truy xuất của bạn vốn là những đơn vị bạn muốn người dùng thấy được trích dẫn. Bạn truyền chúng vào tính năng citations của Claude như thế nào?
- **#180** (`Mid-level`) — Vì sao nên lưu các trường như nguồn, tiêu đề, ngày và mục kèm theo mỗi chunk trong index?
- **#181** (`Mid-level`) — Một chính sách đã thay đổi từ tháng trước nhưng bot RAG vẫn khẳng định quy định cũ với sự tự tin hoàn toàn. Nguyên nhân khả dĩ nhất là gì?
- **#182** (`Mid-level`) — Toàn bộ knowledge base của bạn chỉ vài chục trang và hiếm khi thay đổi. Điều gì thường đơn giản hơn việc xây dựng pipeline RAG?
- **#183** (`Mid-level`) — Các chunk truy xuất từ các PDFs của bạn chứa dòng bảng bị vỡ, header trang và văn bản rỗng từ bản scan. Bạn nên sửa ở đâu?
- **#184** (`Mid-level`) — Một chunk có nội dung 'Doanh thu của công ty tăng 3% so với quý trước.' Vì sao nó khó được truy xuất và sử dụng khi đứng riêng?
- **#185** (`Mid-level`) — So với một lệnh gọi model thông thường, một câu trả lời RAG cơ bản tăng thêm độ trễ và chi phí nào?
- **#186** (`Mid-level`) — Một tài liệu nội bộ được truy xuất mâu thuẫn với điều model sẽ trả lời dựa trên dữ liệu huấn luyện. Prompt nên xử lý việc này thế nào?

---

## Câu hỏi & Câu trả lời nhanh

### #166. Khi người dùng đặt câu hỏi, retrieval-augmented generation làm gì?
**Mức độ:** `Mid-level`

RAG chạy ba bước: truy xuất các đoạn văn từ một knowledge base, thêm chúng vào prompt bên cạnh câu hỏi, rồi để model sinh câu trả lời dựa trên các đoạn đó. Tìm kiếm thông thường dừng lại sau bước truy xuất, còn huấn luyện lại thì thay đổi chính model, điều mà RAG không bao giờ làm. Vì vậy, chất lượng câu trả lời phụ thuộc rất nhiều vào những gì bước truy xuất mang về.

### #167. Một nhóm thêm wiki nội bộ vào index RAG. Điều gì thay đổi trong chính model?
**Mức độ:** `Mid-level`

RAG đưa văn bản đã truy xuất vào context window tại thời điểm request; model đọc nó như mọi đầu vào khác và không giữ lại gì sau đó. Fine-tuning mới là cách tiếp tục huấn luyện và thay đổi trọng số. Hệ quả thực tế: xóa một tài liệu khỏi index sẽ loại nó khỏi câu trả lời ngay lập tức, không cần bước huấn luyện lại nào.

### #168. Vì sao một pipeline RAG chia tài liệu thành các chunk trước khi embedding và index chúng?
**Mức độ:** `Mid-level`

Model embedding chỉ nhận một số lượng token đầu vào giới hạn, nên tài liệu dài được cắt thành nhiều phần vừa với giới hạn đó; nếu không, phần văn bản vượt giới hạn có thể bị mất do bị cắt bớt (truncation). Các đơn vị nhỏ hơn cũng giúp việc tìm kiếm trả về đúng phần trả lời câu hỏi, nên prompt chứa ít token không liên quan hơn. Chunking là một quyết định về truy xuất; nó không bao giờ huấn luyện model.

### #169. Trong một hệ thống RAG cơ bản, những bước nào chạy offline lúc indexing thay vì chạy cho mỗi câu hỏi của người dùng?
**Mức độ:** `Mid-level`

Indexing là một tác vụ batch: tải các nguồn, chia chúng thành chunk, embedding từng chunk và lưu các vector cùng văn bản của chúng. Việc trả lời chạy theo từng request: embedding truy vấn, truy xuất, ghép prompt và sinh câu trả lời. Tính trước câu trả lời là một cache, không phải RAG, và nó hỏng ngay với bất kỳ câu hỏi nào không ai lường trước.

### #170. Các chunk của bạn rất lớn và tìm kiếm trả về những phần dài, trong đó câu liên quan bị chìm lấp. Đây là sự đánh đổi nào?
**Mức độ:** `Mid-level`

Một chunk trở thành một vector, nên chunk trộn nhiều chủ đề sẽ khớp yếu với từng chủ đề. Chunk nhỏ khớp chính xác nhưng mất đi các câu xung quanh vốn giải thích một giá trị hay một tham chiếu. Không có kích thước chung cho mọi trường hợp: nó phụ thuộc vào dạng tài liệu và loại truy vấn, và được tinh chỉnh bằng cách kiểm thử truy xuất trên các câu hỏi thực tế.

### #171. Vì sao nhiều cấu hình chunking kích thước cố định lặp lại một phần văn bản ở cuối chunk này và đầu chunk kế tiếp?
**Mức độ:** `Mid-level`

Chia theo kích thước cố định bỏ qua ý nghĩa, nên ranh giới có thể rơi vào giữa câu; một phần overlap nhỏ giữ được sự liền mạch. Cái giá là sự trùng lặp: nhiều chunk hơn để embedding và lưu trữ, và các đoạn gần như giống hệt nhau có thể cùng được truy xuất và chiếm chỗ trong prompt. Overlap quá lớn làm tăng số chunk mà không thêm thông tin.

### #172. Khi nào việc chia theo tiêu đề và đoạn văn thường tốt hơn cắt chunk kích thước cố định?
**Mức độ:** `Mid-level`

Cửa sổ kích thước cố định nhanh và hợp với văn bản ít cấu trúc ngữ nghĩa như log, nhưng có thể cắt đứt câu và đoạn văn. Chia theo tiêu đề và đoạn văn, hoặc theo hàm trong code, giữ mỗi chunk xoay quanh một nội dung, điều này giúp cả việc khớp lẫn câu trả lời. Cái giá là cần một parser cho mỗi định dạng và các chunk có độ dài không đều.

### #173. Câu trả lời thường bỏ sót những thông tin có trong kho tài liệu, và bước truy xuất chỉ trả về 3 chunk hàng đầu. Bước đầu tiên hợp lý là gì, và cái giá của nó?
**Mức độ:** `Mid-level`

Nếu đoạn văn chứa câu trả lời xếp thứ tư, top-k bằng ba sẽ không bao giờ cho model thấy nó. Tăng k cải thiện khả năng đưa đoạn đó vào, nhưng mỗi chunk thêm vào đều cộng thêm token đầu vào, độ trễ và có thể gây nhiễu. Microsoft đặt mục tiêu là kết quả liên quan và ngắn gọn thay vì đổ toàn bộ tài liệu vào, nên k được tinh chỉnh bằng cách kiểm thử với các câu hỏi thực tế.

### #174. Nên đặt các đoạn văn đã truy xuất trong prompt như thế nào cho một câu trả lời RAG?
**Mức độ:** `Mid-level`

Hướng dẫn về long context của Anthropic đặt tài liệu ở gần đầu và truy vấn ở cuối, cách này cải thiện chất lượng với đầu vào nhiều tài liệu. Bọc mỗi đoạn văn trong tag kèm nguồn của nó giúp tách biệt các đoạn, cho phép model tham chiếu đến chúng và tách dữ liệu khỏi chỉ dẫn. Văn bản không có nhãn khiến không thể biết một nhận định đến từ đâu.

### #175. Chỉ dẫn nào giúp trợ lý RAG an toàn hơn khi các đoạn văn truy xuất được không chứa câu trả lời?
**Mức độ:** `Mid-level`

Anthropic liệt kê hai kỹ thuật đi đôi với nhau để chống hallucination: cho phép model nói rõ rằng nó không biết, và giới hạn nó trong các tài liệu được cung cấp thay vì kiến thức chung. Không có sự cho phép đó, một model được yêu cầu luôn phải trả lời có xu hướng tạo ra thứ gì đó nghe hợp lý. Không chỉ dẫn nào là sự bảo đảm, nên các câu trả lời quan trọng vẫn cần được kiểm tra.

### #176. Một bot RAG đưa ra câu trả lời sai. Bạn nên kiểm tra gì trước tiên để xác định chỗ lỗi?
**Mức độ:** `Mid-level`

Nếu đoạn văn chưa bao giờ được truy xuất, không thay đổi prompt nào giúp được: hãy xem lại chunking, truy vấn và cấu hình tìm kiếm. Nếu nó đã được truy xuất mà câu trả lời vẫn sai, lỗi nằm ở bước sinh câu trả lời: prompt, thứ tự các đoạn, nhiễu hoặc model hiểu sai. Microsoft nêu cả hai trường hợp: đoạn văn không liên quan dẫn đến câu trả lời tệ, và model vẫn có thể thiếu chính xác dù được grounding tốt.

### #177. Vì sao nên yêu cầu model RAG gắn mỗi nhận định trong câu trả lời với một đoạn văn cụ thể?
**Mức độ:** `Mid-level`

Anthropic khuyến nghị làm cho câu trả lời có thể kiểm chứng: trích dẫn một câu nguyên văn cho mỗi nhận định, và tùy chọn yêu cầu model tìm câu trích dẫn hỗ trợ sau đó rồi rút lại mọi nhận định mà nó không chứng minh được. Trích dẫn cho thấy nhận định đến từ đâu; nó không chứng minh rằng nhận định suy ra được từ đoạn văn, nên người đọc hoặc một bước kiểm tra tự động vẫn phải xác minh.

### #178. Khi bật citations cho một tài liệu trong Claude API, điều gì được trả về kèm mỗi nhận định có căn cứ?
**Mức độ:** `Mid-level`

Các text block mang một danh sách citations; mỗi mục có cited_text cùng một vị trí, như chỉ số ký tự với văn bản thuần hoặc số trang với PDFs. API tự trích xuất cited_text, nên các con trỏ đến tài liệu luôn hợp lệ, và phần văn bản đó không bị tính phí như output token. Không thể kết hợp citations với structured outputs trong cùng một request.

### #179. Các chunk đã truy xuất của bạn vốn là những đơn vị bạn muốn người dùng thấy được trích dẫn. Bạn truyền chúng vào tính năng citations của Claude như thế nào?
**Mức độ:** `Mid-level`

Tài liệu plain text và PDF được API chia thành các câu, và model có thể trích dẫn một câu hoặc nối nhiều câu liên tiếp. Tài liệu custom content không bị chia nhỏ thêm, nên mỗi block bạn gửi là đơn vị nhỏ nhất có thể trích dẫn, và citations trả về chỉ số của block. Cách này phù hợp với chunk RAG, các mục trong danh sách hoặc bản ghi hội thoại (transcript).

### #180. Vì sao nên lưu các trường như nguồn, tiêu đề, ngày và mục kèm theo mỗi chunk trong index?
**Mức độ:** `Mid-level`

Các trường có thể lọc cho phép truy vấn giới hạn kết quả, ví dụ trong một sản phẩm hoặc các tài liệu gần đây. Tiêu đề, URLs và tên file cũng cải thiện chất lượng trích dẫn, vì ứng dụng có thể hiển thị một nguồn dễ đọc. Metadata không được embedding trừ khi bạn tự thêm nó vào văn bản của chunk, nên chỉ lưu nó thôi thì không làm thay đổi vector.

### #181. Một chính sách đã thay đổi từ tháng trước nhưng bot RAG vẫn khẳng định quy định cũ với sự tự tin hoàn toàn. Nguyên nhân khả dĩ nhất là gì?
**Mức độ:** `Mid-level`

Model trả lời từ bất cứ thứ gì được truy xuất, nên một chunk lỗi thời sẽ cho ra câu trả lời trôi chảy, tự tin và lỗi thời. Index được giữ cập nhật nhờ incremental indexing: cơ chế phát hiện thay đổi định kỳ nhận diện tài liệu mới hoặc đã sửa, và việc xóa tài liệu cũng phải được phát hiện, nếu không các trang đã bị gỡ vẫn tiếp tục được trích dẫn.

### #182. Toàn bộ knowledge base của bạn chỉ vài chục trang và hiếm khi thay đổi. Điều gì thường đơn giản hơn việc xây dựng pipeline RAG?
**Mức độ:** `Mid-level`

Anthropic lưu ý rằng một knowledge base đủ nhỏ để vừa context window có thể được đưa nguyên vào prompt, không có bước truy xuất nào cần tinh chỉnh hay có thể thất bại. Prompt caching giúp phần prefix lặp lại rẻ hơn và nhanh hơn nhiều ở các request sau. RAG trở nên đáng giá khi kho tài liệu vượt quá context window hoặc chi phí token cho mỗi request.

### #183. Các chunk truy xuất từ các PDFs của bạn chứa dòng bảng bị vỡ, header trang và văn bản rỗng từ bản scan. Bạn nên sửa ở đâu?
**Mức độ:** `Mid-level`

Indexer không sửa chất lượng dữ liệu, và văn bản đã là rác khi trích xuất thì vẫn là rác sau khi embedding. Các layout model trích xuất văn bản, bảng và cấu trúc, đồng thời chạy OCR trên các trang scan. Bản scan cũng ảnh hưởng đến trích dẫn: tính năng citations của Claude không thể trích dẫn một PDF là bản scan không có văn bản trích xuất được.

### #184. Một chunk có nội dung 'Doanh thu của công ty tăng 3% so với quý trước.' Vì sao nó khó được truy xuất và sử dụng khi đứng riêng?
**Mức độ:** `Mid-level`

Các tham chiếu như 'công ty' hay 'phiên bản này' dựa vào phần văn bản mà chunk đã bỏ lại, nên cả bước tìm kiếm lẫn model đều không biết nó nói về điều gì. Một cách sửa phổ biến là giữ tiêu đề tài liệu và tiêu đề mục kèm theo mỗi chunk; Microsoft gợi ý thêm tiêu đề vào các chunk lấy từ giữa những tài liệu dài.

### #185. So với một lệnh gọi model thông thường, một câu trả lời RAG cơ bản tăng thêm độ trễ và chi phí nào?
**Mức độ:** `Mid-level`

Vector search cần embedding câu hỏi lúc truy vấn, rồi tra cứu index, trước khi bắt đầu sinh câu trả lời. Các đoạn văn truy xuất được là token đầu vào, nên top-k lớn hơn hoặc chunk dài hơn sẽ làm tăng chi phí và thời gian đến token đầu tiên ở mọi request. Tài liệu được embedding một lần lúc indexing, không phải cho mỗi câu hỏi.

### #186. Một tài liệu nội bộ được truy xuất mâu thuẫn với điều model sẽ trả lời dựa trên dữ liệu huấn luyện. Prompt nên xử lý việc này thế nào?
**Mức độ:** `Mid-level`

RAG tồn tại vì những thông tin riêng tư hoặc thay đổi mà model chưa thấy khi huấn luyện, nên các đoạn văn được cung cấp phải được ưu tiên, và prompt phải nói rõ điều đó: trả lời dựa trên tài liệu, không dựa trên kiến thức chung. Nếu không nói rõ, model có thể trộn lẫn cả hai. Nếu các đoạn văn có thể đã cũ, hãy sửa kho tài liệu hoặc hiển thị ngày của nguồn thay vì quay về dựa vào dữ liệu huấn luyện.
