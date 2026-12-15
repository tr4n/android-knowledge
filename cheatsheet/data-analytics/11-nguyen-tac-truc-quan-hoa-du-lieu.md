# 11. Nguyên tắc trực quan hóa dữ liệu

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#206** (`Junior`) — Loại biểu đồ nào phù hợp nhất để so sánh các giá trị giữa các danh mục khác nhau?
- **#207** (`Junior`) — Loại biểu đồ nào phù hợp nhất để hiển thị cách một giá trị thay đổi theo thời gian?
- **#208** (`Junior`) — Nhược điểm chính của pie chart là gì?
- **#209** (`Junior`) — Data-ink ratio do Edward Tufte định nghĩa là gì?
- **#210** (`Junior`) — Loại biểu đồ nào nên được sử dụng để trực quan hóa mối quan hệ giữa hai biến số?
- **#211** (`Junior`) — Kỹ thuật phổ biến nhất được sử dụng để làm cho biểu đồ gây hiểu lầm là gì?
- **#212** (`Junior`) — Data storytelling là gì?
- **#213** (`Junior`) — Tại sao việc đưa ngữ cảnh vào một trực quan hóa dữ liệu lại quan trọng?
- **#214** (`Junior`) — Phân cấp trực quan trong một trực quan hóa dữ liệu là gì?
- **#215** (`Junior`) — Thực hành tốt nhất liên quan đến việc sử dụng màu sắc trong biểu đồ là gì?
- **#216** (`Junior`) — Nguyên tắc của Tufte về "chartjunk" là gì?
- **#217** (`Junior`) — Khi nào nên sử dụng histogram thay vì bar chart?
- **#218** (`Junior`) — Việc chọn thang đo trục có thể ảnh hưởng đến việc diễn giải biểu đồ như thế nào?
- **#219** (`Junior`) — Nguyên tắc nào nên được tuân theo để chọn loại biểu đồ phù hợp dựa trên dữ liệu?
- **#220** (`Junior`) — "Lie factor" theo Edward Tufte là gì?
- **#221** (`Junior`) — Tại sao các hiệu ứng 3D không được khuyến khích trong biểu đồ dữ liệu?
- **#222** (`Junior`) — Loại biểu đồ nào nên được sử dụng để hiển thị thành phần của một tổng số và sự tiến triển của nó theo thời gian?
- **#223** (`Junior`) — Quy tắc "5 giây" trong trực quan hóa dữ liệu là gì?
- **#224** (`Junior`) — Tại sao được khuyến nghị sử dụng chú thích trong biểu đồ storytelling?
- **#225** (`Junior`) — Lợi thế của heatmap để trực quan hóa dữ liệu là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #206. Loại biểu đồ nào phù hợp nhất để so sánh các giá trị giữa các danh mục khác nhau?
**Mức độ:** `Junior`

Bar chart là biểu đồ hiệu quả nhất để so sánh các giá trị giữa các danh mục riêng biệt. Mắt người rất giỏi trong việc so sánh các độ dài được căn chỉnh trên cùng một trục, giúp việc đọc trở nên trực quan. Các bar có thể theo chiều dọc hoặc chiều ngang tùy thuộc vào số lượng danh mục và độ dài nhãn.

### #207. Loại biểu đồ nào phù hợp nhất để hiển thị cách một giá trị thay đổi theo thời gian?
**Mức độ:** `Junior`

Line chart là lựa chọn tiêu chuẩn để trực quan hóa các xu hướng theo thời gian. Đường kẻ nối các điểm dữ liệu theo trình tự thời gian, làm cho các xu hướng, chu kỳ và bất thường trở nên ngay lập tức rõ ràng. Không giống như bar chart, line chart nhấn mạnh tính liên tục và hướng thay đổi thay vì các giá trị riêng lẻ.

### #208. Nhược điểm chính của pie chart là gì?
**Mức độ:** `Junior`

Khuyết điểm chính của pie chart là mắt người gặp khó khăn khi so sánh các góc và diện tích. Vượt quá 3-4 danh mục, gần như không thể phân biệt được sự khác biệt về tỷ lệ. Edward Tufte khuyến nghị luôn ưu tiên bar chart hoặc bảng dữ liệu hơn pie chart, ngoại trừ những trường hợp hiếm hoi mà chỉ mối quan hệ phần với tổng thể là quan trọng.

### #209. Data-ink ratio do Edward Tufte định nghĩa là gì?
**Mức độ:** `Junior`

Data-ink ratio là một nguyên tắc cơ bản của Tufte đo lường tỷ lệ mực được sử dụng để biểu diễn dữ liệu so với tổng lượng mực trong biểu đồ. Một biểu đồ tốt tối đa hóa tỷ lệ này bằng cách loại bỏ bất kỳ yếu tố trang trí nào không thêm thông tin: gridline quá mức, hiệu ứng 3D, bóng đổ, viền không cần thiết. Mục tiêu là mọi pixel đều truyền tải dữ liệu.

### #210. Loại biểu đồ nào nên được sử dụng để trực quan hóa mối quan hệ giữa hai biến số?
**Mức độ:** `Junior`

Scatter plot là biểu đồ được ưu tiên để khám phá mối quan hệ giữa hai biến định lượng. Mỗi điểm đại diện cho một quan sát với tọa độ (x, y) của nó. Nó giúp xác định các mối tương quan, cụm, ngoại lệ và các mẫu phi tuyến tính. Một đường xu hướng cũng có thể được thêm vào để định lượng mối quan hệ.

### #211. Kỹ thuật phổ biến nhất được sử dụng để làm cho biểu đồ gây hiểu lầm là gì?
**Mức độ:** `Junior`

Cắt trục Y (không bắt đầu từ số không) là kỹ thuật phổ biến nhất để phóng đại trực quan những khác biệt nhỏ. Một bar chart có trục Y bắt đầu từ 95 thay vì 0 có thể khiến một thay đổi 2% trông như tăng gấp đôi. Tufte gọi đây là "lie factor". Đối với line chart, việc cắt trục đôi khi có thể chấp nhận được tùy thuộc vào ngữ cảnh, nhưng đối với bar chart, thường được coi là gây hiểu lầm.

### #212. Data storytelling là gì?
**Mức độ:** `Junior`

Data storytelling là nghệ thuật kết hợp dữ liệu, trực quan hóa và tường thuật để truyền tải một thông điệp rõ ràng và có thể hành động. Nó không chỉ đơn thuần là hiển thị các con số, mà là xây dựng một câu chuyện với ngữ cảnh, một insight chính và một khuyến nghị. Data storytelling tốt dẫn dắt khán giả từ quan sát đến hành động, được hỗ trợ bởi các hình ảnh phù hợp và cấu trúc tường thuật logic.

### #213. Tại sao việc đưa ngữ cảnh vào một trực quan hóa dữ liệu lại quan trọng?
**Mức độ:** `Junior`

Không có ngữ cảnh, một con số hoặc biểu đồ không thể được diễn giải chính xác. Nói "tỷ lệ chuyển đổi là 3%" là vô nghĩa nếu không biết mức trung bình của ngành là 1% hay 10%. Ngữ cảnh bao gồm các benchmark, kỳ so sánh, mục tiêu và các sự kiện bên ngoài. Nó biến đổi dữ liệu thô thành thông tin có thể hành động và ngăn ngừa sự hiểu lầm.

### #214. Phân cấp trực quan trong một trực quan hóa dữ liệu là gì?
**Mức độ:** `Junior`

Phân cấp trực quan là tổ chức các yếu tố đồ họa để hướng mắt người đọc đến thông tin quan trọng nhất trước. Nó sử dụng kích thước, màu sắc, độ tương phản, vị trí và khoảng cách để tạo ra các cấp độ đọc. Một tiêu đề rõ ràng thu hút sự chú ý trước, sau đó là insight chính, sau đó là các chi tiết thứ cấp. Không có phân cấp, người đọc không biết phải bắt đầu từ đâu.

### #215. Thực hành tốt nhất liên quan đến việc sử dụng màu sắc trong biểu đồ là gì?
**Mức độ:** `Junior`

Quy tắc cơ bản là sử dụng màu sắc một cách có chủ đích: một màu nhấn để làm nổi bật insight chính, và các tông màu trung tính (xám) cho phần còn lại. Quá nhiều màu sắc tạo ra tiếng ồn trực quan và ngăn cản việc xác định thông điệp chính. Khả năng tiếp cận cũng cần được xem xét bằng cách chọn các bảng màu có thể đọc được cho người mù màu và không bao giờ chỉ dựa vào màu sắc để truyền tải thông tin.

### #216. Nguyên tắc của Tufte về "chartjunk" là gì?
**Mức độ:** `Junior`

"Chartjunk" đề cập đến tất cả các yếu tố trang trí dư thừa trong một biểu đồ: hiệu ứng 3D, kết cấu, hình ảnh nền, đổ bóng, viền dày. Theo Tufte, những yếu tố này làm phân tâm người đọc và giảm data-ink ratio. Một biểu đồ tốt loại bỏ chartjunk để dữ liệu tự nói lên. Tính tối giản trực quan cải thiện sự hiểu biết và tốc độ đọc.

### #217. Khi nào nên sử dụng histogram thay vì bar chart?
**Mức độ:** `Junior`

Histogram được sử dụng để trực quan hóa phân phối của một biến liên tục bằng cách nhóm các giá trị thành các khoảng (bin). Các bar nằm cạnh nhau vì chúng đại diện cho một liên tục. Bar chart so sánh các danh mục riêng biệt và rời rạc với các bar riêng biệt. Ví dụ, histogram cho thấy phân phối lương, trong khi bar chart so sánh doanh thu theo phòng ban.

### #218. Việc chọn thang đo trục có thể ảnh hưởng đến việc diễn giải biểu đồ như thế nào?
**Mức độ:** `Junior`

Thang đo trục thay đổi triệt để nhận thức trực quan về dữ liệu. Một thang đo tuyến tính với trục bị cắt sẽ phóng đại các biến thể nhỏ, trong khi một thang đo logarit nén các giá trị lớn và tiết lộ các xu hướng cấp số nhân. Lựa chọn phải phù hợp với thông điệp: thang đo tuyến tính bắt đầu từ số không cho bar chart, và thang đo phù hợp với ngữ cảnh cho line chart, luôn được chỉ rõ.

### #219. Nguyên tắc nào nên được tuân theo để chọn loại biểu đồ phù hợp dựa trên dữ liệu?
**Mức độ:** `Junior`

Việc chọn biểu đồ phụ thuộc vào câu hỏi phân tích: so sánh (bar chart), hiển thị tiến hóa (line chart), hiển thị phân phối (histogram), hiển thị mối quan hệ (scatter plot), hiển thị thành phần (stacked bar, treemap). Bắt đầu từ câu hỏi kinh doanh thay vì dữ liệu thô đảm bảo chọn được biểu đồ truyền tải thông điệp hiệu quả nhất.

### #220. "Lie factor" theo Edward Tufte là gì?
**Mức độ:** `Junior`

Lie factor là tỷ lệ giữa hiệu ứng trực quan được cảm nhận trong biểu đồ và hiệu ứng thực tế trong dữ liệu. Lie factor là 1 có nghĩa là biểu đồ trung thực với dữ liệu. Lie factor trên 1 phóng đại sự khác biệt, dưới 1 giảm thiểu chúng. Ví dụ, nếu mức tăng 10% trong dữ liệu được hiển thị trực quan dưới dạng tăng gấp đôi, thì lie factor là 5. Tufte khuyến nghị luôn giữ gần 1.

### #221. Tại sao các hiệu ứng 3D không được khuyến khích trong biểu đồ dữ liệu?
**Mức độ:** `Junior`

Các hiệu ứng 3D tạo ra sự biến dạng phối cảnh khiến việc đọc các giá trị không chính xác. Trên một pie chart 3D, các lát cắt phía trước trông lớn hơn các lát phía sau. Trên một bar chart 3D, độ sâu ngăn cản việc đọc chiều cao chính xác. Những hiệu ứng này là chartjunk thuần túy: chúng không thêm chiều dữ liệu bổ sung nào trong khi làm giảm độ chính xác khi đọc.

### #222. Loại biểu đồ nào nên được sử dụng để hiển thị thành phần của một tổng số và sự tiến triển của nó theo thời gian?
**Mức độ:** `Junior`

Stacked bar chart (bar xếp chồng) hoặc stacked area chart phù hợp để hiển thị cả thành phần của một tổng số và sự tiến triển theo thời gian của nó. Mỗi phân đoạn đại diện cho một danh mục, và việc xếp chồng cho thấy mức đóng góp của mỗi danh mục vào tổng số. Stacked area được ưu tiên khi dữ liệu liên tục theo thời gian, trong khi stacked bar phù hợp hơn cho các kỳ rời rạc (tháng, quý).

### #223. Quy tắc "5 giây" trong trực quan hóa dữ liệu là gì?
**Mức độ:** `Junior`

Quy tắc 5 giây nói rằng một người đọc phải có khả năng hiểu thông điệp chính của một biểu đồ trong vòng 5 giây hoặc ít hơn. Nếu không, trực quan hóa có lẽ quá phức tạp, thiếu tiêu đề rõ ràng, hoặc chứa quá nhiều yếu tố. Quy tắc này thúc đẩy việc đơn giản hóa: một tiêu đề rõ ràng thông báo insight, phân cấp trực quan rõ ràng, và loại bỏ chartjunk.

### #224. Tại sao được khuyến nghị sử dụng chú thích trong biểu đồ storytelling?
**Mức độ:** `Junior`

Chú thích hướng sự chú ý của người đọc đến các điểm chính trong biểu đồ: một đỉnh điểm bất thường, sự thay đổi xu hướng, một sự kiện bên ngoài (ra mắt sản phẩm, chiến dịch tiếp thị). Chúng biến một biểu đồ mô tả thành một công cụ tường thuật bằng cách cung cấp "lý do" đằng sau dữ liệu. Không có chú thích, người đọc phải tự diễn giải các biến thể, dẫn đến những kết luận không chính xác hoặc không có kết luận nào cả.

### #225. Lợi thế của heatmap để trực quan hóa dữ liệu là gì?
**Mức độ:** `Junior`

Heatmap sử dụng biến thể màu sắc để biểu diễn cường độ giá trị trong một ma trận hai chiều. Nó đặc biệt hiệu quả để nhanh chóng xác định các mẫu, sự tập trung và bất thường trong các tập dữ liệu lớn. Ví dụ, heatmap lưu lượng web theo ngày và giờ ngay lập tức tiết lộ các đỉnh cao của hoạt động. Nó cũng được sử dụng cho ma trận tương quan và phân tích cohort.
