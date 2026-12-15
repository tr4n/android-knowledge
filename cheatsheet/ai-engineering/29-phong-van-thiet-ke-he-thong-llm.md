# 29. Phỏng vấn thiết kế hệ thống LLM

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 21
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#594** (`Senior`) — Người phỏng vấn yêu cầu bạn thiết kế một trợ lý AI cho đội xử lý bồi thường của một công ty bảo hiểm. Bạn cần chốt điều gì trước tiên, trước khi vẽ bất kỳ thành phần nào?
- **#595** (`Senior`) — Bạn phải thiết kế một trợ lý hỗ trợ khách hàng trả lời dựa trên knowledge base về sản phẩm. Bạn nên đặt những câu hỏi nào trước khi chọn bất kỳ thành phần nào?
- **#596** (`Senior`) — Email hỗ trợ gửi đến phải được gắn một trong tám danh mục đã biết và chuyển vào hàng đợi tương ứng. Mức độ tự chủ nào phù hợp với tính năng này?
- **#597** (`Senior`) — Bạn phải trích xuất các trường từ hàng triệu hóa đơn lưu trữ trong một đêm, và bộ phận tài chính cần các con số tổng có thể tin cậy được. Thiết kế nào phù hợp?
- **#598** (`Senior`) — Một tính năng tương tác tốn chi phí gọi model cho mỗi thao tác người dùng nhiều hơn số tiền nó mang lại, và mọi request đều lặp lại cùng những chỉ dẫn và tài liệu dài. Đòn bẩy nào nên dùng trước tiên?
- **#599** (`Senior`) — Để tóm tắt các transcript dài hơn context window, bạn tóm tắt riêng từng phần rồi tóm tắt lại các bản tóm tắt đó. Thiết kế này có nguy cơ làm mất điều gì?
- **#600** (`Senior`) — Bot review pull request của bạn đăng hàng chục comment cho mỗi thay đổi và giờ các kỹ sư bỏ qua nó. Thay đổi nào giải quyết đúng nguyên nhân?
- **#601** (`Senior`) — Một công ty muốn có chat trên tài liệu nội bộ, và mỗi nhân viên chỉ được xem một số tài liệu. Quyền truy cập tài liệu phải được thực thi ở đâu?
- **#602** (`Senior`) — Một trợ lý tương tác chạy retrieval, rồi một prompt dài, rồi một câu trả lời dài, tất cả nối tiếp nhau, và người dùng thấy nó chậm. Kế hoạch nào phù hợp với một ngân sách độ trễ?
- **#603** (`Senior`) — Một sản phẩm chat cho phép người dùng tiếp tục cùng một cuộc hội thoại trên điện thoại và laptop. Lịch sử hội thoại nên được lưu ở đâu?
- **#604** (`Senior`) — Trợ lý B2B của bạn phục vụ nhiều công ty khách hàng từ một index dùng chung và một response cache. Điều gì ngăn dữ liệu của tenant này xuất hiện trong câu trả lời cho tenant khác?
- **#605** (`Senior`) — Một trợ lý có lưu lượng cao dựng mỗi prompt từ định nghĩa tool, chỉ dẫn chung, chính sách của tenant, hồ sơ người dùng và tin nhắn mới. Bạn sắp xếp chúng theo thứ tự nào?
- **#606** (`Senior`) — Pipeline của bạn có một bước routing với khối lượng lớn và một bước soạn thảo khó nhưng hiếm. Một đồng nghiệp đề xuất cascade ba model cho mọi bước. Bạn lập luận thế nào?
- **#607** (`Senior`) — Một agent có thể hoàn tiền và hủy gói đăng ký cho khách hàng. Thiết kế nào ngăn một hành động sai trở thành sự cố tốn kém?
- **#608** (`Senior`) — Các job đánh giá chạy hằng đêm dùng cạn rate limit theo phút dùng chung, và người dùng trợ lý đang chạy production bắt đầu gặp lỗi 429. Bạn thay đổi gì?
- **#609** (`Senior`) — Bạn trình bày kế hoạch đánh giá cho một tính năng trích xuất điều khoản từ hợp đồng. Điều gì nên là điều kiện chặn cho mỗi lần release?
- **#610** (`Senior`) — Các nhà phân tích đặt câu hỏi bằng ngôn ngữ tự nhiên, model chuyển chúng thành SQL chạy trên database production. Biện pháp bảo vệ nào vẫn đứng vững ngay cả khi một query được sinh ra là độc hại?
- **#611** (`Senior`) — Một báo cáo kinh doanh hằng tuần phải hiển thị doanh thu, tốc độ tăng trưởng và các sản phẩm bán chạy nhất từ database bán hàng. Bạn chia việc giữa code và model thế nào?
- **#612** (`Senior`) — Nhiều nhân viên hỏi trợ lý HR cùng những câu hỏi về chính sách, nên bạn cache toàn bộ câu trả lời phía trước model. Chính sách được sửa đổi vài lần mỗi năm. Thiết kế cache phải bao gồm điều gì?
- **#613** (`Senior`) — Một khách hàng ngân hàng yêu cầu provider model không lưu giữ prompt nào sau mỗi response và inference phải diễn ra tại Mỹ. Điều đó định hình thiết kế như thế nào?
- **#614** (`Senior`) — Bạn đã đề xuất các lệnh gọi đồng bộ tới một model cỡ trung cho giai đoạn pilot vài nghìn request mỗi ngày. Người phỏng vấn hỏi điều gì sẽ thay đổi khi khối lượng gấp một trăm lần.

---

## Câu hỏi & Câu trả lời nhanh

### #594. Người phỏng vấn yêu cầu bạn thiết kế một trợ lý AI cho đội xử lý bồi thường của một công ty bảo hiểm. Bạn cần chốt điều gì trước tiên, trước khi vẽ bất kỳ thành phần nào?
**Mức độ:** `Senior`

Hướng dẫn về đánh giá của Anthropic bắt đầu từ các tiêu chí thành công cụ thể, đo được, bao gồm cả độ trễ và giá, và hướng dẫn về agent của họ khuyên chọn giải pháp đơn giản nhất đáp ứng được các tiêu chí đó. Chọn model, kiến trúc hay prompt trước tiên là chốt đáp án trước khi hiểu bài toán: không thể đánh giá kiến trúc nào nếu không có ngưỡng mà nó phải vượt qua.

### #595. Bạn phải thiết kế một trợ lý hỗ trợ khách hàng trả lời dựa trên knowledge base về sản phẩm. Bạn nên đặt những câu hỏi nào trước khi chọn bất kỳ thành phần nào?
**Mức độ:** `Senior`

Khối lượng quyết định chi phí và rate limit, ngưỡng độ chính xác quyết định cách đánh giá và lúc nào cần chuyển cho người xử lý, các hành động được phép quyết định trợ lý chỉ đọc hay cần phê duyệt và audit, còn ngôn ngữ ảnh hưởng đến retrieval và bộ test. Cấu hình index và framework tính sau, và được tinh chỉnh dựa trên eval.

### #596. Email hỗ trợ gửi đến phải được gắn một trong tám danh mục đã biết và chuyển vào hàng đợi tương ứng. Mức độ tự chủ nào phù hợp với tính năng này?
**Mức độ:** `Senior`

Phân loại vào các danh mục đã biết là tác vụ một bước, được định nghĩa rõ: pattern routing chính là một bộ phân loại mà code thông thường hành động dựa trên output của nó. Agent đánh đổi độ trễ và chi phí lấy sự linh hoạt cho những việc có tính mở, và thêm lỗi cộng dồn ở nơi chẳng có gì cần khám phá. Sự tự chủ chỉ đáng giá khi không thể đoán trước các bước.

### #597. Bạn phải trích xuất các trường từ hàng triệu hóa đơn lưu trữ trong một đêm, và bộ phận tài chính cần các con số tổng có thể tin cậy được. Thiết kế nào phù hợp?
**Mức độ:** `Senior`

Không có gì ở đây cần câu trả lời ngay, nên batch API là phù hợp: bất đồng bộ, giá chỉ bằng một nửa, kết quả được ghép theo custom_id. Structured outputs đảm bảo hình dạng của từng bản ghi, chứ không đảm bảo con số tổng là đúng, và một lần từ chối hay bị cắt cụt sẽ phá vỡ schema. Code kiểm tra các quy tắc nghiệp vụ và chuyển những trường hợp không đạt cho người duyệt.

### #598. Một tính năng tương tác tốn chi phí gọi model cho mỗi thao tác người dùng nhiều hơn số tiền nó mang lại, và mọi request đều lặp lại cùng những chỉ dẫn và tài liệu dài. Đòn bẩy nào nên dùng trước tiên?
**Mức độ:** `Senior`

Prompt caching tái sử dụng một prefix giống hệt, và đọc từ cache chỉ tốn một phần nhỏ giá input thông thường, nên một prefix dài lặp lại là chỗ tiết kiệm dễ nhất. Cache chỉ khớp từ đầu prompt, nên chuyển tài liệu xuống cuối sẽ làm nó mất tác dụng. Batch API phù hợp với việc không cần câu trả lời ngay, còn effort cao hơn tiêu tốn nhiều token hơn chứ không ít hơn.

### #599. Để tóm tắt các transcript dài hơn context window, bạn tóm tắt riêng từng phần rồi tóm tắt lại các bản tóm tắt đó. Thiết kế này có nguy cơ làm mất điều gì?
**Mức độ:** `Senior`

Mỗi lệnh gọi map chỉ thấy một phần, nên bất cứ điều gì chỉ có nghĩa khi xét xuyên suốt các phần, như một sự đảo ngược hay một tổng cộng dồn, có thể biến mất trước bước reduce. Mang theo một bản tóm tắt cuốn chiếu từ phần này sang phần khác giữ được trạng thái đó nhưng buộc các lệnh gọi phải chạy tuần tự. Các lệnh gọi map độc lập với nhau, nên chạy song song được và số lượng của chúng tăng tuyến tính.

### #600. Bot review pull request của bạn đăng hàng chục comment cho mỗi thay đổi và giờ các kỹ sư bỏ qua nó. Thay đổi nào giải quyết đúng nguyên nhân?
**Mức độ:** `Senior`

Nhiễu chính là thứ khiến người review ngừng đọc. Một bot hữu ích đọc diff cùng với code xung quanh, đối chiếu từng phát hiện tiềm năng với code để loại bỏ false positive, loại trùng lặp, xếp hạng theo mức nghiêm trọng và comment inline. Thêm context hay gộp vào một comment tóm tắt không loại bỏ được false positive, và một lời yêu cầu cẩn thận không phải là một bước kiểm tra.

### #601. Một công ty muốn có chat trên tài liệu nội bộ, và mỗi nhân viên chỉ được xem một số tài liệu. Quyền truy cập tài liệu phải được thực thi ở đâu?
**Mức độ:** `Senior`

Security trimming thuộc về bước retrieval: lọc mọi truy vấn theo quyền của người dùng trước khi dữ liệu grounding đến được model, vì bất cứ thứ gì nằm trong prompt đều có thể lộ ra trong câu trả lời. Ở quy mô lớn, chỗ hỏng đầu tiên thường là ingestion: mỗi tài liệu phải mang theo quyền hiện tại và các cập nhật của nó, nếu không câu trả lời sẽ trích dẫn nội dung đã bị thu hồi quyền hoặc đã lỗi thời.

### #602. Một trợ lý tương tác chạy retrieval, rồi một prompt dài, rồi một câu trả lời dài, tất cả nối tiếp nhau, và người dùng thấy nó chậm. Kế hoạch nào phù hợp với một ngân sách độ trễ?
**Mức độ:** `Senior`

Streaming cho phép người dùng đọc trong khi model vẫn đang viết, điều này rút ngắn độ trễ cảm nhận được hơn bất cứ thứ gì sau token đầu tiên. Các lookup độc lập có thể chạy đồng thời, và nội dung ổn định có thể được tính trước hoặc cache, điều này cũng cải thiện time to first token. max_tokens chỉ là giới hạn độ dài, nó không làm việc sinh output nhanh hơn.

### #603. Một sản phẩm chat cho phép người dùng tiếp tục cùng một cuộc hội thoại trên điện thoại và laptop. Lịch sử hội thoại nên được lưu ở đâu?
**Mức độ:** `Senior`

Messages API mặc định không lưu cuộc hội thoại: mỗi request mang theo phần lịch sử nó cần, và prompt caching thay đổi chi phí của phần lịch sử đó chứ không thay đổi việc có gửi nó hay không. Một store phía server là nguồn sự thật duy nhất giữa các thiết bị, và một bước kiểm tra version ở mỗi lần append ngăn hai thiết bị ghi các lượt xung đột nhau.

### #604. Trợ lý B2B của bạn phục vụ nhiều công ty khách hàng từ một index dùng chung và một response cache. Điều gì ngăn dữ liệu của tenant này xuất hiện trong câu trả lời cho tenant khác?
**Mức độ:** `Senior`

Mọi lần retrieval từ một store dùng chung phải mang theo tenant ID và các bộ lọc của người dùng trước khi dữ liệu đến model, lý tưởng là đặt sau một lớp API duy nhất cũng ghi log truy cập. Prompt cache của provider vốn đã được cô lập giữa các tổ chức và yêu cầu khớp chính xác, nên tắt nó chẳng sửa được gì; rủi ro nằm ở index dùng chung và response cache.

### #605. Một trợ lý có lưu lượng cao dựng mỗi prompt từ định nghĩa tool, chỉ dẫn chung, chính sách của tenant, hồ sơ người dùng và tin nhắn mới. Bạn sắp xếp chúng theo thứ tự nào?
**Mức độ:** `Senior`

Prompt cache khớp prefix theo thứ tự tools, system, messages, và bất kỳ thay đổi nào cũng làm mất hiệu lực mọi thứ phía sau nó. Sắp xếp từ phần dùng chung nhiều nhất đến phần thay đổi nhiều nhất, đặt một breakpoint sau mỗi lớp, giúp mọi người dùng của một tenant chia sẻ chung prefix của tenant đó. Prompt caching cần khớp chính xác; khớp theo ngữ nghĩa là một loại cache khác, ở tầng ứng dụng.

### #606. Pipeline của bạn có một bước routing với khối lượng lớn và một bước soạn thảo khó nhưng hiếm. Một đồng nghiệp đề xuất cascade ba model cho mọi bước. Bạn lập luận thế nào?
**Mức độ:** `Senior`

Pattern routing đưa việc dễ, khối lượng lớn sang một model nhỏ hơn, rẻ hơn. Với bước khó, effort cho phép một model đánh đổi độ kỹ lưỡng lấy chi phí token, cách này đơn giản hơn để vận hành và đánh giá so với leo thang qua nhiều model, mỗi model lại thêm lệnh gọi và độ trễ. Effort thấp hơn chỉ được giữ ở những chỗ eval cho thấy chất lượng vẫn đảm bảo.

### #607. Một agent có thể hoàn tiền và hủy gói đăng ký cho khách hàng. Thiết kế nào ngăn một hành động sai trở thành sự cố tốn kém?
**Mức độ:** `Senior`

Nguyên tắc least privilege giới hạn những gì một agent bị thao túng hoặc mắc lỗi có thể làm, và các giới hạn kiểm tra trong code luôn giữ vững bất kể model viết gì. Hướng dẫn về agent của Anthropic bổ sung các checkpoint có con người cho hành động rủi ro và kiểm thử trong sandbox. Prompt không phải là một biện pháp kiểm soát, và review hằng đêm chỉ phát hiện một khoản hoàn tiền sai sau khi tiền đã đi mất. Ưu tiên các hành động có thể đảo ngược khi có thể.

### #608. Các job đánh giá chạy hằng đêm dùng cạn rate limit theo phút dùng chung, và người dùng trợ lý đang chạy production bắt đầu gặp lỗi 429. Bạn thay đổi gì?
**Mức độ:** `Senior`

Batch API có rate limit riêng, tách biệt với Messages API, và phù hợp với việc đánh giá vốn không cần câu trả lời ngay. Giới hạn theo workspace cũng có thể đặt trần cho một workload để bảo vệ workload khác. Rate limit được đặt theo organization và workspace, nên thêm key chẳng được gì, và max_tokens không tính vào output rate limit.

### #609. Bạn trình bày kế hoạch đánh giá cho một tính năng trích xuất điều khoản từ hợp đồng. Điều gì nên là điều kiện chặn cho mỗi lần release?
**Mức độ:** `Senior`

Một lần release được chặn bằng các tiêu chí đo được trên một bộ test phản ánh input thực tế, bao gồm cả edge case, được chấm tự động khi có thể và được chốt trước khi thay đổi. Một judge model cần rubric để chấm nhất quán. Sau khi ra mắt, bạn theo dõi các tín hiệu ngầm như tỷ lệ hoàn thành tác vụ và đưa các lỗi ngược vào bộ test.

### #610. Các nhà phân tích đặt câu hỏi bằng ngôn ngữ tự nhiên, model chuyển chúng thành SQL chạy trên database production. Biện pháp bảo vệ nào vẫn đứng vững ngay cả khi một query được sinh ra là độc hại?
**Mức độ:** `Senior`

Quyền trên database được server thực thi bất kể SQL nào gửi đến: một role chỉ có SELECT không thể sửa dòng dữ liệu, và statement timeout chặn các query chạy mất kiểm soát. Mặc định read-only có thể bị chính transaction thay đổi, và prompt không phải là một biện pháp kiểm soát. Ngoài ra, hãy kiểm tra từng query và yêu cầu người dùng làm rõ những câu hỏi mơ hồ.

### #611. Một báo cáo kinh doanh hằng tuần phải hiển thị doanh thu, tốc độ tăng trưởng và các sản phẩm bán chạy nhất từ database bán hàng. Bạn chia việc giữa code và model thế nào?
**Mức độ:** `Senior`

Model tạo ra văn bản hợp lý nhất và có thể tính đúng, nhưng không có gì đảm bảo điều đó, và việc chạy lại hay trình bày các bước cũng không thay đổi được điều này. Những con số phải chính xác và kiểm toán được thì đến từ SQL hoặc code; model chỉ viết phần diễn giải quanh các giá trị được cung cấp, và một bước kiểm tra có thể đối chiếu chúng với nguồn.

### #612. Nhiều nhân viên hỏi trợ lý HR cùng những câu hỏi về chính sách, nên bạn cache toàn bộ câu trả lời phía trước model. Chính sách được sửa đổi vài lần mỗi năm. Thiết kế cache phải bao gồm điều gì?
**Mức độ:** `Senior`

Response cache trả về câu trả lời đã lưu mà không gọi model, nên khi cache hit thì không có gì đọc lại chính sách cả. Gắn mỗi entry với phiên bản chính sách dùng để tạo ra nó cho phép một lần sửa đổi vô hiệu hóa đúng những câu trả lời đã lỗi thời, trong khi thời gian hết hạn dài cố định sẽ tiếp tục trả về chúng. Khớp similarity lỏng lẻo sẽ trả về câu trả lời cho những câu hỏi chưa từng được hỏi.

### #613. Một khách hàng ngân hàng yêu cầu provider model không lưu giữ prompt nào sau mỗi response và inference phải diễn ra tại Mỹ. Điều đó định hình thiết kế như thế nào?
**Mức độ:** `Senior`

Một thỏa thuận không lưu giữ dữ liệu chỉ áp dụng cho các tính năng đủ điều kiện: những tính năng có trạng thái như batch API hay lưu trữ file sẽ giữ dữ liệu và nằm ngoài phạm vi đó, còn prompt caching chỉ giữ dữ liệu cache trong bộ nhớ trong suốt thời gian sống của cache. Nơi chạy inference là một cơ chế kiểm soát riêng, được đặt theo từng request hoặc làm mặc định của workspace. Xóa tên có ích nhưng không đáp ứng được yêu cầu nào trong hai yêu cầu trên.

### #614. Bạn đã đề xuất các lệnh gọi đồng bộ tới một model cỡ trung cho giai đoạn pilot vài nghìn request mỗi ngày. Người phỏng vấn hỏi điều gì sẽ thay đổi khi khối lượng gấp một trăm lần.
**Mức độ:** `Senior`

Người phỏng vấn muốn nghe những phương án bạn đã loại bỏ và điều kiện khiến chúng trở nên đúng. Ở khối lượng cao hơn nhiều, rate limit và chi phí trên mỗi thao tác trở thành yếu tố chính: việc không gấp chuyển sang batch, một prefix đã cache không còn bị tính vào giới hạn input token, và một model nhỏ hơn được thử ở những chỗ eval cho thấy chất lượng vẫn đảm bảo.
