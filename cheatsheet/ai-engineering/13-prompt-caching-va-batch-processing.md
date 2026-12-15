# 13. Prompt Caching và Batch Processing

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#251** (`Mid-level`) — Khi một request sau đó hit cache, prompt caching thực sự tái sử dụng cái gì?
- **#252** (`Mid-level`) — Hai request dùng chung một system prompt dài, nhưng request thứ hai có thêm một dấu cách trong câu đầu tiên. Điều gì xảy ra với cache?
- **#253** (`Mid-level`) — Khi nào Message Batches API phù hợp hơn so với việc gửi lần lượt từng request như vậy?
- **#254** (`Mid-level`) — Tại sao instruction tĩnh và định nghĩa tool nên đặt trước dữ liệu riêng của từng người dùng trong một request bạn muốn cache?
- **#255** (`Mid-level`) — Khác biệt thực tế giữa việc đặt cache_control trên một block và đặt nó một lần ở cấp cao nhất của request là gì?
- **#256** (`Mid-level`) — Một lần ghi cache với thời gian sống mặc định bị tính phí cao hơn giá input thông thường. Trong điều kiện nào thì việc cache một prefix lớn giúp giảm tổng chi phí?
- **#257** (`Mid-level`) — Một chat hỗ trợ thường nhận tin trả lời của người dùng cách nhau từ 10 đến 30 phút. Thời gian sống cache nào phù hợp nhất với prefix dùng chung dài của nó?
- **#258** (`Mid-level`) — Sau khi bật caching, làm sao bạn xác nhận một request lặp lại đã thực sự đọc prefix của nó từ cache?
- **#259** (`Mid-level`) — Caching đã bật, nhưng mọi request chỉ cho thấy ghi cache mà không bao giờ có lần đọc nào. Nguyên nhân nào khả dĩ nhất?
- **#260** (`Mid-level`) — Một team đánh dấu một system prompt ngắn bằng cache_control, không gặp lỗi nào, nhưng không bao giờ thấy hoạt động cache nào. Chuyện gì đang xảy ra?
- **#261** (`Mid-level`) — Với breakpoint tường minh, marker nên đặt ở đâu trong một request gồm một ngữ cảnh cố định dài, theo sau là một câu hỏi riêng cho từng request?
- **#262** (`Mid-level`) — Trong một cuộc chat nhiều lượt có caching ở lượt mới nhất, từ request thứ hai trở đi usage thường sẽ cho thấy gì?
- **#263** (`Mid-level`) — So với việc chỉ thay đổi message cuối của người dùng, việc sửa mô tả của một tool ảnh hưởng thế nào đến cache hiện có?
- **#264** (`Mid-level`) — Một cuộc hội thoại đọc phần lớn input từ cache. Điều đó ảnh hưởng thế nào đến mức độ nó tiến gần giới hạn context window?
- **#265** (`Mid-level`) — Bạn gửi song song 50 request dùng chung một prefix lớn chưa có trong cache. usage thường sẽ cho thấy gì?
- **#266** (`Mid-level`) — Tại sao một route có tỷ lệ cache hit cao có thể đẩy nhiều tổng input mỗi phút hơn qua cùng một rate limit input token?
- **#267** (`Mid-level`) — Code của bạn ghép kết quả batch với request theo vị trí của chúng trong file kết quả. Tại sao đây là bug?
- **#268** (`Mid-level`) — Phát biểu nào mô tả đúng một sự đánh đổi của Message Batches API so với gọi trực tiếp?
- **#269** (`Mid-level`) — Workload nào phù hợp nhất với Message Batches API?
- **#270** (`Mid-level`) — Nhiều request trong một batch dùng chung một tài liệu dài đã được cache. Tại sao cache hit khó dự đoán hơn so với một luồng gọi trực tiếp đều đặn?
- **#271** (`Mid-level`) — Prompt caching trên OpenAI và Google so với cache breakpoint tường minh trên Claude thì thế nào?
- **#272** (`Mid-level`) — Route nào dưới đây được lợi ít nhất khi bật prompt caching?

---

## Câu hỏi & Câu trả lời nhanh

### #251. Khi một request sau đó hit cache, prompt caching thực sự tái sử dụng cái gì?
**Mức độ:** `Mid-level`

API tiếp tục từ một prefix đã lưu thay vì xử lý lại nó, nên ngữ cảnh lặp lại được tính phí ở mức thấp hơn và prefix dài được xử lý nhanh hơn. Output vẫn được sinh mới ở mỗi lần gọi: caching không ảnh hưởng đến việc sinh output token, và đó là điểm phân biệt nó với một response cache do ứng dụng tự quản lý.

### #252. Hai request dùng chung một system prompt dài, nhưng request thứ hai có thêm một dấu cách trong câu đầu tiên. Điều gì xảy ra với cache?
**Mức độ:** `Mid-level`

Cache hit đòi hỏi các đoạn prompt giống nhau 100 phần trăm cho đến breakpoint. Entry được định danh bằng hash của toàn bộ prefix, nên không có kiểu tái sử dụng một phần hay gần đúng: chỉ một byte thay đổi ở đầu là không phần nào phía sau có thể được đọc, kể cả khi phần văn bản còn lại không đổi.

### #253. Khi nào Message Batches API phù hợp hơn so với việc gửi lần lượt từng request như vậy?
**Mức độ:** `Mid-level`

Batch đánh đổi tính tức thời lấy giá và throughput: các request được xử lý bất đồng bộ với một nửa chi phí tiêu chuẩn, và kết quả được lấy về khi quá trình xử lý kết thúc. Mỗi request được xử lý độc lập, nên batch không phải là cách để nối các bước phụ thuộc nhau, cũng không phải cách để vượt quá giới hạn của một request đơn lẻ.

### #254. Tại sao instruction tĩnh và định nghĩa tool nên đặt trước dữ liệu riêng của từng người dùng trong một request bạn muốn cache?
**Mức độ:** `Mid-level`

Prefix được cache bao gồm tools, system và messages theo đúng thứ tự đó, và mỗi cấp được xây trên các cấp trước. Một thay đổi làm mất hiệu lực mọi vị trí đã cache phía sau nó, nên một giá trị riêng cho từng request đặt ở đầu sẽ chặn việc tái sử dụng toàn bộ nội dung ổn định theo sau. Ổn định trước, thay đổi sau giúp giữ được prefix tái sử dụng dài nhất.

### #255. Khác biệt thực tế giữa việc đặt cache_control trên một block và đặt nó một lần ở cấp cao nhất của request là gì?
**Mức độ:** `Mid-level`

Caching tự động đặt breakpoint ở block cache được cuối cùng và dịch chuyển nó khi cuộc hội thoại dài ra, nên không cần cập nhật marker nào. Một marker tường minh ghi một entry cho prefix kết thúc tại block đó, cho phép bạn cache riêng một phần ổn định. Có thể kết hợp cả hai, khi đó cơ chế tự động chiếm một trong các slot breakpoint có sẵn.

### #256. Một lần ghi cache với thời gian sống mặc định bị tính phí cao hơn giá input thông thường. Trong điều kiện nào thì việc cache một prefix lớn giúp giảm tổng chi phí?
**Mức độ:** `Mid-level`

Với thời gian sống mặc định, một lần ghi tốn hơn input cơ bản một chút còn một lần đọc chỉ tốn một phần nhỏ, nên khoản phụ phí được bù lại ngay ở lần hit đầu tiên. Lần ghi với thời gian sống một giờ đắt hơn và cần nhiều lần đọc hơn mới hoàn vốn. Khoản lỗ thực sự là một lần ghi không bao giờ được đọc. Caching không thay đổi output token, và cache không bao giờ được chia sẻ giữa các tổ chức.

### #257. Một chat hỗ trợ thường nhận tin trả lời của người dùng cách nhau từ 10 đến 30 phút. Thời gian sống cache nào phù hợp nhất với prefix dùng chung dài của nó?
**Mức độ:** `Mid-level`

Thời gian sống mặc định là năm phút và được làm mới miễn phí ở mỗi lần đọc, phù hợp với traffic đều đặn. Khi khoảng cách vượt quá mức đó, mỗi lượt sẽ phải trả cho một lần ghi mới; lựa chọn một giờ có chi phí ghi cao hơn nhưng tồn tại qua được quãng ngắt. Dù chọn loại nào, việc đọc đều tính theo giá đọc, và cả hai đều cho cùng độ trễ.

### #258. Sau khi bật caching, làm sao bạn xác nhận một request lặp lại đã thực sự đọc prefix của nó từ cache?
**Mức độ:** `Mid-level`

usage chia input thành số token được ghi vào cache, số token được đọc từ cache, và input_tokens, chỉ đếm phần nằm sau breakpoint cuối cùng. Một lần hit thể hiện qua số token đọc; nếu số token creation xuất hiện ở mọi lần gọi thì nghĩa là bạn cứ ghi mãi mà không bao giờ đọc. Chỉ dựa vào thời gian thì nhiễu và không cho biết phần nào đã khớp.

### #259. Caching đã bật, nhưng mọi request chỉ cho thấy ghi cache mà không bao giờ có lần đọc nào. Nguyên nhân nào khả dĩ nhất?
**Mức độ:** `Mid-level`

Một giá trị riêng cho từng request nằm ở đầu prefix, như timestamp hay request ID, làm hash thay đổi ở mỗi lần gọi, nên mỗi request ghi một entry mà không ai đọc. Những nguyên nhân âm thầm khác: các key JSON được một số ngôn ngữ serialize theo thứ tự ngẫu nhiên, hoặc danh sách tool thay đổi giữa các lần gọi. Chuyển các giá trị thay đổi ra sau breakpoint cuối cùng sẽ khắc phục được.

### #260. Một team đánh dấu một system prompt ngắn bằng cache_control, không gặp lỗi nào, nhưng không bao giờ thấy hoạt động cache nào. Chuyện gì đang xảy ra?
**Mức độ:** `Mid-level`

Mỗi model có một độ dài prefix tối thiểu để cache. Prefix ngắn hơn sẽ được xử lý bình thường và API không trả về lỗi, dù có cache_control, nên dấu hiệu duy nhất là usage không cho thấy gì được ghi cũng như được đọc. Cách khắc phục là cache một phần ổn định dài hơn, chứ không phải gửi lại request.

### #261. Với breakpoint tường minh, marker nên đặt ở đâu trong một request gồm một ngữ cảnh cố định dài, theo sau là một câu hỏi riêng cho từng request?
**Mức độ:** `Mid-level`

Một marker ghi một entry: hash của prefix kết thúc tại block đó. Nếu block đó thay đổi theo từng request, hash sẽ không bao giờ khớp, và cơ chế lookback chỉ tìm thấy các entry mà những request trước đã ghi tại breakpoint của chính chúng, chứ không tìm thấy nội dung ổn định nằm ngay trước một block thay đổi. Marker phải nằm ở cuối phần tĩnh.

### #262. Trong một cuộc chat nhiều lượt có caching ở lượt mới nhất, từ request thứ hai trở đi usage thường sẽ cho thấy gì?
**Mức độ:** `Mid-level`

Thêm lượt mới không làm thay đổi những gì đã có trước, nên cuộc hội thoại đến lượt trước đó được đọc, các lượt assistant và user mới được ghi, và chỉ message mới nhất xuất hiện dưới dạng input không được cache. Một cuộc hội thoại rất dài có thể cần breakpoint thứ hai, vì cơ chế lookback chỉ kiểm tra một số lượng vị trí giới hạn.

### #263. So với việc chỉ thay đổi message cuối của người dùng, việc sửa mô tả của một tool ảnh hưởng thế nào đến cache hiện có?
**Mức độ:** `Mid-level`

Thay đổi lan xuống theo thứ bậc tools, rồi system, rồi messages. Một message cuối mới giữ nguyên phần prefix phía trước và chỉ thêm input không được cache, trong khi chạm vào tên, mô tả hay tham số của một tool sẽ thay đổi ngay phần đầu của prefix và buộc phải ghi lại toàn bộ. Hãy giữ bộ tool ổn định thay vì tùy biến nó theo từng lần gọi.

### #264. Một cuộc hội thoại đọc phần lớn input từ cache. Điều đó ảnh hưởng thế nào đến mức độ nó tiến gần giới hạn context window?
**Mức độ:** `Mid-level`

Caching thay đổi số tiền bạn trả cho một prefix, chứ không thay đổi việc nó có được tính hay không: input không cache, lượt đọc cache và lượt ghi cache đều được tính vào context window, và model vẫn chú ý đến toàn bộ prefix. Một cuộc hội thoại sắp chạm giới hạn cần compaction hoặc context editing, chứ không phải thêm caching.

### #265. Bạn gửi song song 50 request dùng chung một prefix lớn chưa có trong cache. usage thường sẽ cho thấy gì?
**Mức độ:** `Mid-level`

Một entry cache chỉ có thể dùng được sau khi phản hồi đầu tiên bắt đầu. Các request gửi trước thời điểm đó đều miss và mỗi request phải trả cho một lần ghi. Để có lợi, hãy gửi một request trước và chờ phản hồi của nó bắt đầu, hoặc pre-warm cache bằng một request không sinh output, rồi mới gửi đồng loạt phần còn lại.

### #266. Tại sao một route có tỷ lệ cache hit cao có thể đẩy nhiều tổng input mỗi phút hơn qua cùng một rate limit input token?
**Mức độ:** `Mid-level`

Input trong usage được chia làm ba phần, và chỉ input không cache cùng lượt ghi cache được tính vào rate limit input token, điều này làm tăng throughput thực tế. Lượt đọc cache vẫn bị tính phí, theo giá đọc, và lượt ghi thì có được tính, nên một route cứ ghi mà không đọc sẽ không có thêm dư địa nào.

### #267. Code của bạn ghép kết quả batch với request theo vị trí của chúng trong file kết quả. Tại sao đây là bug?
**Mức độ:** `Mid-level`

Kết quả batch trả về mỗi request một dòng và không theo thứ tự gửi. custom_id, là duy nhất trong batch, là khóa đáng tin cậy duy nhất. Mọi request đều có một dòng kết quả, kể cả request bị lỗi, bị hủy hay hết hạn, nên code phải xử lý từng loại kết quả thay vì giả định là thành công.

### #268. Phát biểu nào mô tả đúng một sự đánh đổi của Message Batches API so với gọi trực tiếp?
**Mức độ:** `Mid-level`

Một batch có thể mất đến một ngày, sau đó các request chưa xong sẽ hết hạn, và kết quả được lấy về khi xử lý kết thúc chứ không được stream. Mỗi request được xử lý độc lập: một request có thể bị lỗi trong khi các request khác thành công. Lỗi validation phải được sửa trước khi gửi lại, các lỗi khác có thể thử lại, và có thể trộn nhiều loại request.

### #269. Workload nào phù hợp nhất với Message Batches API?
**Mức độ:** `Mid-level`

Batch phù hợp với công việc khối lượng lớn mà không ai phải chờ: evaluation trên hàng nghìn test case, kiểm duyệt nội dung, backfill phân loại hoặc trích xuất, tóm tắt hằng đêm. Tính năng tương tác cần câu trả lời ngay lập tức, còn một vòng lặp agent cần từng kết quả trước khi chọn bước tiếp theo, nên cả hai đều không hợp với một job bất đồng bộ có thể kéo dài hàng giờ.

### #270. Nhiều request trong một batch dùng chung một tài liệu dài đã được cache. Tại sao cache hit khó dự đoán hơn so với một luồng gọi trực tiếp đều đặn?
**Mức độ:** `Mid-level`

Caching vẫn hoạt động trong batch và hai mức giảm giá được cộng dồn, nhưng việc xử lý đồng thời, không theo thứ tự khiến một số request chạy trước khi entry tồn tại hoặc sau khi nó đã hết hạn. Dùng các block cache_control giống hệt nhau trong mọi request, giữ luồng request đều đặn và chọn thời gian sống dài hơn sẽ tăng khả năng hit. Không thể pre-warm cache bên trong một batch.

### #271. Prompt caching trên OpenAI và Google so với cache breakpoint tường minh trên Claude thì thế nào?
**Mức độ:** `Mid-level`

OpenAI bật prefix caching theo mặc định và báo cáo số token đã cache trong usage; implicit caching của Google, một phần của cái mà họ gọi là context caching, cũng khớp request từ token đầu tiên trở đi. Trên cả ba nền tảng, nội dung tĩnh đặt trước và nội dung hay thay đổi đặt sau. Claude cần cache_control, đặt một lần ở cấp cao nhất hoặc trên các block được chọn.

### #272. Route nào dưới đây được lợi ít nhất khi bật prompt caching?
**Mức độ:** `Mid-level`

Caching có lợi khi một prefix dài được đọc lại trong thời gian sống của nó. Prefix ngắn tiết kiệm được ít ngay cả khi hit, còn một prefix không bao giờ được tái sử dụng chỉ thêm phụ phí ghi. Trước khi bật caching cho một route, hãy ước tính độ dài prefix, tần suất nó được tái sử dụng trong thời gian sống và số lần ghi không bao giờ được đọc, rồi xác nhận bằng usage.
