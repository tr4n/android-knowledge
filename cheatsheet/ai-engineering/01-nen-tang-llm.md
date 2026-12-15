# 01. Nền tảng LLM

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Khi một kỹ sư nói mô hình xử lý văn bản dưới dạng token, thì chính xác token là gì?
- **#2** (`Junior`) — Context window của mô hình chứa những gì cho một request?
- **#3** (`Junior`) — Mô hình trả lời bằng văn phong tự tin, mạch lạc, kèm một con số chính xác. Sự trôi chảy đó cho bạn biết gì về việc con số ấy có đúng hay không?
- **#4** (`Junior`) — Một mô hình ngôn ngữ lớn sinh ra một phản hồi dài nhiều đoạn văn như thế nào?
- **#5** (`Junior`) — Vì sao gửi cùng một prompt y hệt hai lần cho mô hình lại có thể nhận được hai câu trả lời khác nhau?
- **#6** (`Junior`) — Về mặt khái niệm, tham số temperature của mô hình ngôn ngữ kiểm soát điều gì?
- **#7** (`Junior`) — Một team đặt temperature bằng 0 và kỳ vọng input giống hệt nhau sẽ cho output giống hệt nhau. Kỳ vọng đó sai ở đâu?
- **#8** (`Junior`) — Sampling top-k và top-p có điểm gì chung, và khác nhau thế nào?
- **#9** (`Junior`) — Người dùng hỏi một mô hình không có tool hay tài liệu nào về một sự kiện xảy ra sau thời điểm dữ liệu huấn luyện của nó kết thúc. Bạn nên kỳ vọng điều gì?
- **#10** (`Junior`) — Người dùng sửa một lỗi của mô hình trong lúc chat. Vì sao cùng mô hình đó có thể lặp lại lỗi này trong một cuộc hội thoại mới?
- **#11** (`Junior`) — Pretraining và fine-tuning một mô hình ngôn ngữ khác nhau thế nào?
- **#12** (`Junior`) — Vì sao cùng một câu lại có thể được tính thành số token khác nhau ở một ngôn ngữ khác hoặc với một mô hình khác?
- **#13** (`Junior`) — Mô hình trả về kết quả đếm chữ cái hoặc một phép tính trông có vẻ đúng. Khi kết quả đó buộc phải chính xác, ứng dụng nên làm gì?
- **#14** (`Junior`) — Một mô hình trần được hỏi ngày hôm nay và đơn hàng gần nhất của một khách hàng. Ứng dụng làm cách nào để điều đó khả thi?
- **#15** (`Junior`) — Vì sao URLs, trích dẫn và tài liệu tham khảo bài báo mà mô hình đưa ra từ trí nhớ là một nguồn hallucination kinh điển?
- **#16** (`Junior`) — Tổ hợp kỹ thuật prompting cơ bản nào giúp giảm hallucination khi mô hình trả lời câu hỏi về một tài liệu dài?
- **#17** (`Junior`) — Tham số của mô hình là gì, và chữ 'large' trong 'large language model' ám chỉ điều gì?
- **#18** (`Junior`) — Cách phân chia công việc nào giữa LLM và code thông thường là hợp lý nhất trong một ứng dụng hỗ trợ khách hàng?
- **#19** (`Junior`) — Diễn đạt lại prompt một chút đã làm thay đổi câu trả lời của mô hình. Điều đó nói lên gì về cách đánh giá một prompt?
- **#20** (`Junior`) — Vì sao cùng một mô hình có thể trả lời khác nhau trong ứng dụng chat của nhà cung cấp so với khi được gọi qua API?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Khi một kỹ sư nói mô hình xử lý văn bản dưới dạng token, thì chính xác token là gì?
**Mức độ:** `Junior`

Tokenizer tách văn bản thành từ, subword, ký tự hoặc thậm chí byte. Các từ phổ biến thường ứng với một token, còn từ hiếm bị tách thành nhiều mảnh nhỏ hơn. Mọi quy tắc ước lượng cho ra một số ký tự cố định trên mỗi token chỉ là mức trung bình gần đúng, không phải đơn vị mà mô hình làm việc với.

### #2. Context window của mô hình chứa những gì cho một request?
**Mức độ:** `Junior`

Context window là bộ nhớ làm việc của mô hình cho một request: system prompt, các tin nhắn, định nghĩa tool và phản hồi đang được sinh ra đều được tính vào. Nó khác với tập dữ liệu huấn luyện, thứ đã định hình trọng số nhưng không được tra cứu. Nhiều context hơn không tự động tốt hơn: khả năng nhớ lại giảm dần khi context window đầy lên.

### #3. Mô hình trả lời bằng văn phong tự tin, mạch lạc, kèm một con số chính xác. Sự trôi chảy đó cho bạn biết gì về việc con số ấy có đúng hay không?
**Mức độ:** `Junior`

Hallucination là một phát biểu sai hoặc không nhất quán với context đã cho, và nó đọc lên y hệt một phát biểu đúng vì mô hình sinh ra văn bản có xác suất cao, chứ không phải sự thật đã được kiểm chứng. Mô hình không báo hiệu sự nghi ngờ một cách đáng tin cậy trừ khi được cho phép, vì vậy hãy coi các khẳng định chính xác là chưa được kiểm chứng cho đến khi đối chiếu với một nguồn.

### #4. Một mô hình ngôn ngữ lớn sinh ra một phản hồi dài nhiều đoạn văn như thế nào?
**Mức độ:** `Junior`

Quá trình sinh là autoregressive: ở mỗi bước, mô hình tính xác suất cho mọi token tiếp theo có thể có dựa trên prompt và các token đã sinh ra, chọn một token, nối nó vào rồi lặp lại cho đến khi dừng. Đây là lý do độ dài output quyết định latency, và vì sao một token sai ngay từ đầu có thể chi phối phần còn lại của câu trả lời.

### #5. Vì sao gửi cùng một prompt y hệt hai lần cho mô hình lại có thể nhận được hai câu trả lời khác nhau?
**Mức độ:** `Junior`

Ở mỗi bước, mô hình xuất ra xác suất trên toàn bộ bộ từ vựng và một token được lấy mẫu từ đó, nên các phần tiếp nối khác nhau nhưng đều hợp lý có thể xuất hiện. Trọng số không thay đổi giữa các lần gọi và API không lưu bất kỳ ký ức nào về các request trước: sự khác biệt chủ yếu đến từ cách chọn token tiếp theo.

### #6. Về mặt khái niệm, tham số temperature của mô hình ngôn ngữ kiểm soát điều gì?
**Mức độ:** `Junior`

Temperature định hình lại phân phối mà token tiếp theo được lấy mẫu từ đó: giá trị thấp ưu tiên các token có xác suất cao nhất và cho văn bản dễ đoán hơn, giá trị cao cho các lựa chọn hiếm hơn nhiều cơ hội hơn và tạo ra văn bản đa dạng hơn. Nó thay đổi cách một token được chọn, chứ không thay đổi những gì mô hình biết.

### #7. Một team đặt temperature bằng 0 và kỳ vọng input giống hệt nhau sẽ cho output giống hệt nhau. Kỳ vọng đó sai ở đâu?
**Mức độ:** `Junior`

Anthropic ghi rõ trong tài liệu rằng ngay cả khi temperature bằng 0, các input giống hệt nhau vẫn có thể cho ra output khác nhau giữa các lần gọi. Trên phiên bản hiện tại của Claude API, temperature, top_p và top_k đã bị loại bỏ và request nào gửi bất kỳ tham số nào trong số đó sẽ nhận lỗi 400. Tính nhất quán được kiểm tra bằng cách chạy cùng một input nhiều lần.

### #8. Sampling top-k và top-p có điểm gì chung, và khác nhau thế nào?
**Mức độ:** `Junior`

Top-k chỉ giữ lại k token có xác suất cao nhất ở mỗi bước. Top-p giữ các token theo thứ tự từ xác suất cao đến thấp cho đến khi tổng xác suất của chúng đạt p, nên tập ứng viên to ra hoặc thu hẹp lại tùy theo mức độ tự tin của mô hình. Sau đó, temperature sampling chọn token cuối cùng trong số những token còn lại.

### #9. Người dùng hỏi một mô hình không có tool hay tài liệu nào về một sự kiện xảy ra sau thời điểm dữ liệu huấn luyện của nó kết thúc. Bạn nên kỳ vọng điều gì?
**Mức độ:** `Junior`

Kiến thức của mô hình dừng lại ở training data cutoff, và đáng tin cậy nhất cho đến một thời điểm sớm hơn, gọi là reliable knowledge cutoff. Trừ khi các dữ kiện mới hơn được đưa vào context, nó không thể biết về các sự kiện mới hơn và có thể đưa ra một câu trả lời nghe hợp lý nhưng lỗi thời hoặc bịa đặt thay vì thừa nhận điều đó.

### #10. Người dùng sửa một lỗi của mô hình trong lúc chat. Vì sao cùng mô hình đó có thể lặp lại lỗi này trong một cuộc hội thoại mới?
**Mức độ:** `Junior`

Gọi một mô hình là inference: các trọng số học được trong quá trình huấn luyện chỉ được đọc, không bao giờ được cập nhật. Trong một cuộc hội thoại, chỉnh sửa có tác dụng vì nó nằm trong context window; một cuộc hội thoại mới bắt đầu mà không có nó. Muốn chỉnh sửa được ghi nhớ lâu dài thì phải đưa nó trở lại vào mọi prompt, hoặc huấn luyện thêm.

### #11. Pretraining và fine-tuning một mô hình ngôn ngữ khác nhau thế nào?
**Mức độ:** `Junior`

Pretraining trên một kho dữ liệu lớn chưa gán nhãn dạy mô hình dự đoán token tiếp theo, nhưng một mô hình như vậy vốn không giỏi làm theo chỉ dẫn. Fine-tuning, bao gồm cả RLHF, trong đó con người xếp hạng các output, huấn luyện nó thêm để hoạt động như một trợ lý hữu ích. Cả hai đều thay đổi trọng số; prompt thì không.

### #12. Vì sao cùng một câu lại có thể được tính thành số token khác nhau ở một ngôn ngữ khác hoặc với một mô hình khác?
**Mức độ:** `Junior`

Tokenizer ánh xạ văn bản vào một bộ từ vựng gồm các mảnh được chọn cho một mô hình cụ thể. Token lớn hơn được dùng khi có thể, còn các từ hiếm hoặc hệ chữ viết khác bị tách thành các mảnh nhỏ hơn. Một tokenizer mới hơn có thể tạo ra nhiều token hơn đáng kể cho cùng một đoạn văn bản, vì vậy hãy đếm token bằng chính mô hình bạn định dùng.

### #13. Mô hình trả về kết quả đếm chữ cái hoặc một phép tính trông có vẻ đúng. Khi kết quả đó buộc phải chính xác, ứng dụng nên làm gì?
**Mức độ:** `Junior`

Mô hình đọc token và sinh ra phần tiếp nối hợp lý nhất. Các mô hình hiện nay thường đếm và tính toán đúng, nhất là khi chúng suy luận hoặc dùng tool, nhưng không gì đảm bảo độ chính xác tuyệt đối ở một lần gọi cụ thể. Khi một kết quả phải chính xác và kiểm chứng được (một phép đếm, một tổng, một ngày tháng), ứng dụng sẽ tính nó bằng code hoặc cấp cho mô hình một tool và dùng kết quả đó.

### #14. Một mô hình trần được hỏi ngày hôm nay và đơn hàng gần nhất của một khách hàng. Ứng dụng làm cách nào để điều đó khả thi?
**Mức độ:** `Junior`

Mô hình chỉ thấy trọng số của nó và context hiện tại. Các ứng dụng chat đưa thông tin cập nhật vào thông qua system prompt; với dữ liệu thời gian thực hoặc dữ liệu riêng tư, ứng dụng sẽ truy xuất dữ liệu đó hoặc cung cấp một tool, chẳng hạn một truy vấn cơ sở dữ liệu, có kết quả được trả về trong cuộc hội thoại. Huấn luyện lại thì quá chậm đối với dữ liệu hay thay đổi.

### #15. Vì sao URLs, trích dẫn và tài liệu tham khảo bài báo mà mô hình đưa ra từ trí nhớ là một nguồn hallucination kinh điển?
**Mức độ:** `Junior`

Một trích dẫn cũng chỉ là văn bản được dự đoán: mô hình biết một tác giả, tiêu đề hay URL hợp lý trông như thế nào và có thể tạo ra một cái không hề tồn tại. Nguồn đáng tin cậy đến từ các tài liệu do ứng dụng cung cấp, nơi tính năng citations của API trả về chính xác đoạn văn bản làm căn cứ cho từng khẳng định để kiểm tra.

### #16. Tổ hợp kỹ thuật prompting cơ bản nào giúp giảm hallucination khi mô hình trả lời câu hỏi về một tài liệu dài?
**Mức độ:** `Junior`

Cho phép một cách tường minh để mô hình nói rằng nó thiếu thông tin sẽ gỡ bỏ áp lực phải bịa ra. Trích xuất các trích dẫn nguyên văn trước khi trả lời giúp neo công việc vào văn bản, và việc đối chiếu từng khẳng định với một trích dẫn hỗ trợ, rút lại khẳng định nếu không có trích dẫn nào, giúp câu trả lời có thể kiểm tra được. Những cách này giảm hallucination chứ không loại bỏ hoàn toàn.

### #17. Tham số của mô hình là gì, và chữ 'large' trong 'large language model' ám chỉ điều gì?
**Mức độ:** `Junior`

Tham số là các con số học được trong quá trình huấn luyện, quyết định cách mô hình biến token đầu vào thành xác suất của token tiếp theo. 'Large' ám chỉ số lượng tham số và quy mô văn bản huấn luyện. Mô hình không giữ bản sao có thể tìm kiếm của các tài liệu huấn luyện, đó là lý do khả năng nhớ lại của nó có thể sai.

### #18. Cách phân chia công việc nào giữa LLM và code thông thường là hợp lý nhất trong một ứng dụng hỗ trợ khách hàng?
**Mức độ:** `Junior`

LLMs làm tốt nhất ở các công việc ngôn ngữ mơ hồ: tóm tắt, phân loại, trích xuất, viết lại và soạn thảo. Tra cứu chính xác, tính toán và các quy tắc nghiệp vụ nghiêm ngặt thì rẻ hơn, nhanh hơn và hoàn toàn đáng tin cậy khi viết bằng code thông thường, nên mô hình chuyển những việc đó đi, thường thông qua một tool mà sau đó nó sẽ giải thích kết quả cho người dùng.

### #19. Diễn đạt lại prompt một chút đã làm thay đổi câu trả lời của mô hình. Điều đó nói lên gì về cách đánh giá một prompt?
**Mức độ:** `Junior`

Từ ngữ, cách diễn đạt hoặc thứ tự nội dung khác nhau có thể dẫn đến phản hồi khác nhau, và prompt engineering là một quá trình lặp. Một output tốt chứng minh được rất ít; một bộ test case, bao gồm cả các cách diễn đạt khác và edge case, được đo lặp lại nhiều lần, mới cho bạn biết một thay đổi prompt có thực sự giúp ích hay không.

### #20. Vì sao cùng một mô hình có thể trả lời khác nhau trong ứng dụng chat của nhà cung cấp so với khi được gọi qua API?
**Mức độ:** `Junior`

Một sản phẩm chat là một ứng dụng được xây dựng trên mô hình. Các ứng dụng của Anthropic bắt đầu mỗi cuộc hội thoại bằng một system prompt cung cấp thông tin cập nhật và hướng dẫn về hành vi, và các prompt đó không áp dụng cho API. Ứng dụng cũng có thể thêm các tool như web search và lưu lịch sử; khi dùng API, bạn tự cung cấp tất cả những thứ đó.
