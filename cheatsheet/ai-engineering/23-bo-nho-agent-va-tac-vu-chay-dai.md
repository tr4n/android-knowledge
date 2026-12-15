# 23. Bộ nhớ agent và tác vụ chạy dài

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 21
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 21
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#466** (`Senior`) — Ở một agent chạy qua nhiều phiên, điều gì phân biệt bộ nhớ ngắn hạn với bộ nhớ lâu dài của nó?
- **#467** (`Senior`) — Một phiên tiếp tục công việc cần biết những tính năng nào còn lại, phiên trước đã làm gì, và chính xác những dòng nào đã thay đổi. Loại tài liệu nào đáp ứng tốt nhất từng nhu cầu?
- **#468** (`Senior`) — Với memory tool của Claude, điều gì thực sự xảy ra khi model quyết định lưu một ghi chú vào /memories?
- **#469** (`Senior`) — Một trợ lý có bộ nhớ lâu dài vừa kết thúc một phiên hỗ trợ. Điều nào sau đây đáng ghi vào kho bộ nhớ của nó nhất?
- **#470** (`Senior`) — Vì sao một agent chạy dài nên ghi tiến độ vào bộ nhớ ở mỗi mốc, thay vì chỉ một lần khi tác vụ kết thúc?
- **#471** (`Senior`) — Khi bắt đầu một tác vụ mới, một agent có thư mục bộ nhớ lớn nên sử dụng nó như thế nào?
- **#472** (`Senior`) — Vì sao nhiều thiết kế bộ nhớ cho agent giữ một file chỉ mục ngắn trỏ đến các file chủ đề chi tiết, thay vì một file ghi chú cứ phình to mãi?
- **#473** (`Senior`) — Bộ nhớ của một agent, được ghi từ nhiều tháng trước, nói rằng database staging lắng nghe trên cổng 5433. Agent nên làm gì trước khi dựa vào thông tin này?
- **#474** (`Senior`) — Người dùng thay đổi định dạng báo cáo ưa thích. Agent nên phản ánh thay đổi này trong bộ nhớ dạng file như thế nào?
- **#475** (`Senior`) — Một trợ lý nhiều người dùng ghi bộ nhớ trong khi làm việc. Biện pháp bảo vệ nào quan trọng nhất đối với quyền riêng tư của các bộ nhớ đó?
- **#476** (`Senior`) — Bạn triển khai handler đứng sau một memory tool dạng file. Nhóm biện pháp bảo vệ nào nên nằm trong handler đó?
- **#477** (`Senior`) — Đâu là sự đánh đổi giữa compaction một lần chạy agent dài và reset context của nó kèm một ghi chú bàn giao?
- **#478** (`Senior`) — Một phiên kết thúc khi tác vụ chưa xong. Ghi chú bàn giao nào giúp phiên tiếp theo tiếp tục công việc tốt nhất?
- **#479** (`Senior`) — Các phiên sau của một tác vụ agent dài liên tục tuyên bố dự án đã xong trong khi vẫn còn thiếu tính năng. Thay đổi nào giải quyết vấn đề này trực tiếp nhất?
- **#480** (`Senior`) — Vì sao một agent trong một đợt build dài được yêu cầu làm từng tính năng một và để lại trạng thái sạch sau mỗi tính năng?
- **#481** (`Senior`) — Trong một harness agent nhiều phiên, một phiên khởi tạo (initialiser) riêng làm điều gì mà các phiên làm việc không làm?
- **#482** (`Senior`) — Một agent tiếp tục một tác vụ kéo dài nhiều ngày trong một phiên mới. Nó nên làm gì trước khi bắt đầu một tính năng mới?
- **#483** (`Senior`) — Điều gì khiến version control hữu ích như một dạng bộ nhớ cho agent chạy dài, ngoài việc đơn thuần lưu trữ code?
- **#484** (`Senior`) — Vì sao agent chỉ nên đánh dấu một tính năng là pass sau khi test end-to-end, chứ không phải ngay khi code vừa viết xong?
- **#485** (`Senior`) — Một agent bị crash ngay sau khi gọi API thanh toán, trước khi lưu kết quả. Khi tiếp tục, cách tiếp cận an toàn là gì?
- **#486** (`Senior`) — Khi nào một tập nhỏ các file bộ nhớ được chọn lọc kỹ lại đáng tin cậy hơn tìm kiếm ngữ nghĩa trên một kho bộ nhớ lớn?

---

## Câu hỏi & Câu trả lời nhanh

### #466. Ở một agent chạy qua nhiều phiên, điều gì phân biệt bộ nhớ ngắn hạn với bộ nhớ lâu dài của nó?
**Mức độ:** `Senior`

Mọi thứ model thấy trong một request đều nằm trong context window và biến mất khi lần chạy kết thúc. Bộ nhớ lâu dài là dữ liệu do ứng dụng lưu trữ, trong file hoặc cơ sở dữ liệu, rồi đưa lại vào context sau đó. Trọng số của model không thay đổi giữa các phiên, và API tự nó không lưu lịch sử nào.

### #467. Một phiên tiếp tục công việc cần biết những tính năng nào còn lại, phiên trước đã làm gì, và chính xác những dòng nào đã thay đổi. Loại tài liệu nào đáp ứng tốt nhất từng nhu cầu?
**Mức độ:** `Senior`

Mỗi loại tài liệu trả lời một câu hỏi khác nhau. Danh sách tính năng cố định phạm vi và ghi lại những mục nào vẫn còn fail, ghi chú tiến độ tóm tắt những gì các phiên gần đây đã làm dưới dạng dễ đọc, còn git ghi lại chính xác những dòng nào đã thay đổi. Một file tường thuật duy nhất sẽ dần lệch khỏi code, và trạng thái pass không cho biết điều gì đã được thử.

### #468. Với memory tool của Claude, điều gì thực sự xảy ra khi model quyết định lưu một ghi chú vào /memories?
**Mức độ:** `Senior`

Memory tool là một client tool: model chỉ yêu cầu các lệnh như view, create hay str_replace, còn handler của bạn thực thi chúng và trả về một tool_result. Đường dẫn /memories là một prefix mà handler của bạn ánh xạ sang storage thực, chẳng hạn một thư mục riêng cho từng người dùng hoặc các key trong cơ sở dữ liệu, nên vị trí lưu và thời gian lưu giữ là do bạn quyết định.

### #469. Một trợ lý có bộ nhớ lâu dài vừa kết thúc một phiên hỗ trợ. Điều nào sau đây đáng ghi vào kho bộ nhớ của nó nhất?
**Mức độ:** `Senior`

Bộ nhớ có giá trị khi nó thay đổi hành vi trong tương lai: các sở thích ổn định, các quyết định kèm lý do, bài học từ những lần bị đính chính. Chi tiết nhất thời của một tác vụ hiếm khi giúp ích lại và làm kho bị chật. Một transcript đầy đủ là thứ ngược lại với việc chọn lọc, vì phiên tiếp theo sẽ phải đọc lại toàn bộ để tìm ra một thông tin hữu ích duy nhất.

### #470. Vì sao một agent chạy dài nên ghi tiến độ vào bộ nhớ ở mỗi mốc, thay vì chỉ một lần khi tác vụ kết thúc?
**Mức độ:** `Senior`

Khi bật memory tool, chỉ dẫn được thêm vào system prompt yêu cầu model giả định rằng mình sẽ bị gián đoạn: context window có thể bị reset bất cứ lúc nào, và tiến độ không được ghi lại sẽ mất. Chỉ ghi một lần ở cuối là đặt cược rằng sẽ đến được điểm cuối một cách suôn sẻ, điều mà một lần crash, một giới hạn hay một lần reset đều có thể ngăn cản.

### #471. Khi bắt đầu một tác vụ mới, một agent có thư mục bộ nhớ lớn nên sử dụng nó như thế nào?
**Mức độ:** `Senior`

Bộ nhớ hỗ trợ truy xuất just-in-time: model xem thư mục, thấy tên và kích thước các file, rồi đọc những gì cần thiết. Tải toàn bộ kho sẽ tốn token cho mỗi request và làm loãng sự chú ý khi context đầy dần. Bỏ qua bộ nhớ cho đến khi có gì đó thất bại nghĩa là lặp lại những sai lầm mà kho đã mô tả sẵn.

### #472. Vì sao nhiều thiết kế bộ nhớ cho agent giữ một file chỉ mục ngắn trỏ đến các file chủ đề chi tiết, thay vì một file ghi chú cứ phình to mãi?
**Mức độ:** `Senior`

Auto memory của Claude Code là một ví dụ: MEMORY.md đóng vai trò chỉ mục ngắn gọn được tải ở đầu mỗi phiên, còn các file chủ đề được đọc khi cần bằng các công cụ file thông thường. Chỉ phần đầu của chỉ mục được tải, nên một file duy nhất cứ phình to sẽ khiến phần nội dung phía sau, thường là mới nhất, không bao giờ được nhìn thấy.

### #473. Bộ nhớ của một agent, được ghi từ nhiều tháng trước, nói rằng database staging lắng nghe trên cổng 5433. Agent nên làm gì trước khi dựa vào thông tin này?
**Mức độ:** `Senior`

Một mục bộ nhớ ghi lại điều đúng vào thời điểm nó được viết. Qua nhiều phiên, kho sẽ tích tụ các mục lỗi thời và mâu thuẫn. Biết ghi chú được viết khi nào giúp đánh giá nên tin nó đến mức nào, và kiểm tra hệ thống đang chạy trước khi hành động sẽ biến một ghi chú có thể đã lỗi thời thành một thông tin đã được xác minh. Việc model tự chấm độ tin cậy không kiểm tra được gì cả.

### #474. Người dùng thay đổi định dạng báo cáo ưa thích. Agent nên phản ánh thay đổi này trong bộ nhớ dạng file như thế nào?
**Mức độ:** `Senior`

Việc nối thêm để lại các mục mâu thuẫn nhau, và một phiên sau có thể đọc phải mục lỗi thời hoặc phải đoán xem mục nào có hiệu lực. Memory tool cung cấp str_replace, delete và rename cho việc này, và hướng dẫn của Anthropic là giữ bộ nhớ luôn cập nhật, nhất quán và có tổ chức. Nếu lịch sử quan trọng, một audit log có thể lưu nó bên ngoài bộ nhớ làm việc.

### #475. Một trợ lý nhiều người dùng ghi bộ nhớ trong khi làm việc. Biện pháp bảo vệ nào quan trọng nhất đối với quyền riêng tư của các bộ nhớ đó?
**Mức độ:** `Senior`

Claude thường từ chối ghi thông tin nhạy cảm vào bộ nhớ, nhưng tài liệu khuyến nghị thêm bước kiểm tra trong handler để có đảm bảo chắc chắn hơn. Mỗi người dùng một kho riêng giúp ghi chú của người này không xuất hiện trong phiên của người khác. Mã hóa khi lưu trữ (at rest) bảo vệ khi storage bị đánh cắp, chứ không ngăn được việc ứng dụng tải nhầm bộ nhớ của người dùng khác.

### #476. Bạn triển khai handler đứng sau một memory tool dạng file. Nhóm biện pháp bảo vệ nào nên nằm trong handler đó?
**Mức độ:** `Senior`

Một đường dẫn như /memories/../../secrets.env bắt đầu bằng đúng prefix nhưng vẫn thoát ra khỏi thư mục, nên handler phải phân giải đường dẫn về dạng chuẩn (canonical) và kiểm tra rằng nó vẫn nằm bên trong. Giới hạn kích thước file và kết quả của view giúp kho không làm tràn context, còn xóa các file lâu không được truy cập giúp hạn chế dữ liệu lỗi thời.

### #477. Đâu là sự đánh đổi giữa compaction một lần chạy agent dài và reset context của nó kèm một ghi chú bàn giao?
**Mức độ:** `Senior`

Compaction tóm tắt các lượt trước ngay tại chỗ, nên cùng một agent tiếp tục làm việc trên lịch sử đã rút gọn. Reset xóa sạch context window và khởi động một agent mới từ một bản bàn giao có cấu trúc, cách này loại bỏ phần nhiễu tích tụ nhưng mất đi những gì bản bàn giao bỏ sót. Anthropic lưu ý rằng các model hiện nay khôi phục trạng thái từ file khá tốt, điều này khiến reset trở thành lựa chọn khả thi.

### #478. Một phiên kết thúc khi tác vụ chưa xong. Ghi chú bàn giao nào giúp phiên tiếp theo tiếp tục công việc tốt nhất?
**Mức độ:** `Senior`

Phiên tiếp theo chỉ thấy những gì đã được ghi lại. Không biết điều gì đã thử và thất bại, nó sẽ đi lại vào ngõ cụt; không có bước tiếp theo, nó sẽ mất phần đầu phiên để suy lại kế hoạch. Một log lệnh thô quá dài để hữu ích, còn chỉ nhắc lại mục tiêu thì bỏ đi mọi điều đã học được trong quá trình làm.

### #479. Các phiên sau của một tác vụ agent dài liên tục tuyên bố dự án đã xong trong khi vẫn còn thiếu tính năng. Thay đổi nào giải quyết vấn đề này trực tiếp nhất?
**Mức độ:** `Senior`

Anthropic đã thấy các agent, khi phát hiện tiến độ có sẵn, tuyên bố thắng lợi quá sớm. Viết định nghĩa hoàn thành (definition of done) thành một danh sách tính năng, ban đầu tất cả đều fail, mang lại cho mỗi phiên một checklist khách quan. JSON được chọn vì model ít có khả năng viết lại nó một cách không phù hợp, và agent chỉ được thay đổi trạng thái, không bao giờ được xóa yêu cầu.

### #480. Vì sao một agent trong một đợt build dài được yêu cầu làm từng tính năng một và để lại trạng thái sạch sau mỗi tính năng?
**Mức độ:** `Senior`

Trong các thí nghiệm của Anthropic, những agent cố làm quá nhiều đã cạn context ngay giữa lúc đang triển khai, và phiên tiếp theo thừa hưởng một trạng thái hỏng không được giải thích. Hoàn thành một tính năng, commit nó kèm mô tả và cập nhật ghi chú tiến độ nghĩa là mọi điểm chuyển phiên đều rơi vào code chạy được và có tài liệu.

### #481. Trong một harness agent nhiều phiên, một phiên khởi tạo (initialiser) riêng làm điều gì mà các phiên làm việc không làm?
**Mức độ:** `Senior`

Context window đầu tiên dựng nên khung làm việc: một init script để khởi động ứng dụng và chạy test, một danh sách tính năng xác định phạm vi, một log tiến độ và một commit ban đầu. Các phiên sau lặp lại trên danh sách đó. Trong harness của Anthropic, hai loại phiên chỉ khác nhau ở prompt ban đầu; system prompt, tool và harness đều giống hệt nhau.

### #482. Một agent tiếp tục một tác vụ kéo dài nhiều ngày trong một phiên mới. Nó nên làm gì trước khi bắt đầu một tính năng mới?
**Mức độ:** `Senior`

Định hướng phải đi trước: xác nhận thư mục làm việc, đọc file tiến độ và các commit gần đây, rồi khởi động ứng dụng bằng init script và chạy một test cơ bản. Phiên trước có thể đã để lại bug hoặc một thay đổi không được ghi chép, và xây tính năng mới trên một nền tảng hỏng sẽ khiến lỗi tệ hơn và khó truy vết hơn.

### #483. Điều gì khiến version control hữu ích như một dạng bộ nhớ cho agent chạy dài, ngoài việc đơn thuần lưu trữ code?
**Mức độ:** `Senior`

Git cung cấp một log về những gì đã làm và các checkpoint có thể khôi phục. Một commit message nói rõ điều gì đã thay đổi và vì sao sẽ trở thành ghi chú cho phiên tiếp theo, và revert một thay đổi tệ sẽ đưa về một trạng thái tốt đã biết. Nó bổ sung cho file tiến độ, nơi ghi lại ý định và các bước tiếp theo mà diff không thể hiện.

### #484. Vì sao agent chỉ nên đánh dấu một tính năng là pass sau khi test end-to-end, chứ không phải ngay khi code vừa viết xong?
**Mức độ:** `Senior`

Anthropic đã thấy các agent đánh dấu tính năng là xong sau khi chạy unit test hoặc kiểm tra bằng curl, dù chúng thất bại khi được dùng thật. Test như một người dùng thật, chẳng hạn qua browser automation, sẽ bắt được những trường hợp đó. File trạng thái chính là bộ nhớ: một khi nó chứa một pass sai, mọi phiên sau đều xây tiếp trên đó.

### #485. Một agent bị crash ngay sau khi gọi API thanh toán, trước khi lưu kết quả. Khi tiếp tục, cách tiếp cận an toàn là gì?
**Mức độ:** `Senior`

Một service có thể nhận và xử lý request dù response không bao giờ về tới, nên một lần crash khiến side effect rơi vào trạng thái không rõ. Lặp lại chỉ an toàn khi thao tác là idempotent, ví dụ với một key mà service dùng để bỏ qua các request trùng lặp. Nếu không, agent phải hỏi hệ thống bên ngoài trước xem hành động đó đã diễn ra hay chưa.

### #486. Khi nào một tập nhỏ các file bộ nhớ được chọn lọc kỹ lại đáng tin cậy hơn tìm kiếm ngữ nghĩa trên một kho bộ nhớ lớn?
**Mức độ:** `Senior`

Tải trước một tập nhỏ đã chọn lọc đảm bảo model nhìn thấy nó, như cách Claude Code làm với các file chỉ dẫn. Tìm kiếm có lợi khi kho quá lớn để tải hết và agent không thể biết trước tên file, nhưng việc xếp hạng có thể bỏ sót một quy tắc hoặc đưa lên một mục chỉ na ná. Nhiều hệ thống kết hợp cả hai: một phần lõi cố định cộng với tra cứu khi cần.
