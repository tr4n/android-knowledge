# 12. Trực quan hóa tương tác với Plotly

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#230** (`Mid-level`) — Sự khác biệt chính giữa Plotly Express và Plotly Graph Objects là gì?
- **#231** (`Mid-level`) — Làm thế nào để tạo scatter plot bằng Plotly Express từ Pandas DataFrame?
- **#232** (`Mid-level`) — Tham số nào của Plotly Express cho phép tô màu các điểm theo biến phân loại?
- **#233** (`Mid-level`) — Làm thế nào để hiển thị biểu đồ Plotly trong notebook Jupyter?
- **#234** (`Mid-level`) — Làm thế nào để xuất biểu đồ Plotly sang định dạng HTML để chia sẻ?
- **#235** (`Mid-level`) — Làm thế nào để tạo hoạt ảnh theo thời gian với Plotly Express?
- **#236** (`Mid-level`) — Loại biểu đồ Plotly nào dùng để trực quan hóa phân phối dữ liệu địa lý theo quốc gia?
- **#237** (`Mid-level`) — Làm thế nào để tùy chỉnh thông tin hiển thị khi di chuột qua một điểm trong Plotly?
- **#238** (`Mid-level`) — Làm thế nào để tạo histogram bằng Plotly Express?
- **#239** (`Mid-level`) — Làm thế nào để sửa đổi bố cục của biểu đồ Plotly sau khi tạo?
- **#240** (`Mid-level`) — Framework Python nào cho phép tạo dashboard tương tác với Plotly?
- **#241** (`Mid-level`) — Làm thế nào để xuất biểu đồ Plotly sang định dạng hình ảnh tĩnh (PNG, JPEG, SVG)?
- **#242** (`Mid-level`) — Làm thế nào để tạo subplot (nhiều biểu đồ) với Plotly?
- **#243** (`Mid-level`) — Làm thế nào để áp dụng theme đã định sẵn cho biểu đồ Plotly Express?
- **#244** (`Mid-level`) — Làm thế nào để tạo biểu đồ cột xếp chồng (stacked bar chart) với Plotly Express?
- **#245** (`Mid-level`) — Loại biểu đồ Plotly nào dùng để hiển thị các điểm trên bản đồ với tọa độ vĩ độ/kinh độ?
- **#246** (`Mid-level`) — Làm thế nào để tạo box plot bằng Plotly Express để so sánh các phân phối?
- **#247** (`Mid-level`) — Làm thế nào để thêm nhiều trace (đường, điểm) trên cùng một biểu đồ Plotly với Graph Objects?

---

## Câu hỏi & Câu trả lời nhanh

### #230. Sự khác biệt chính giữa Plotly Express và Plotly Graph Objects là gì?
**Mức độ:** `Mid-level`

Plotly Express là một API cấp cao cho phép tạo biểu đồ trong một dòng code duy nhất với các tham số đơn giản. Plotly Graph Objects là API cấp thấp cung cấp khả năng kiểm soát hoàn toàn mọi thành phần biểu đồ. Plotly Express sử dụng Graph Objects bên trong, cho phép chuyển đổi giữa chúng để tùy chỉnh biểu đồ chi tiết hơn.

### #231. Làm thế nào để tạo scatter plot bằng Plotly Express từ Pandas DataFrame?
**Mức độ:** `Mid-level`

Hàm px.scatter() nhận một DataFrame và sử dụng các tham số x và y để chỉ định cột nào hiển thị trên mỗi trục. Cú pháp ngắn gọn này cho phép tạo nhanh các trực quan hóa tương tác mà không cần cấu hình phức tạp. Các tham số tùy chọn như color, size và hover_data cho phép làm phong phú biểu đồ.

### #232. Tham số nào của Plotly Express cho phép tô màu các điểm theo biến phân loại?
**Mức độ:** `Mid-level`

Tham số color trong Plotly Express tự động gán các màu khác nhau cho mỗi giá trị duy nhất của biến phân loại. Plotly tạo chú giải tương tác và sử dụng bảng màu mặc định được tối ưu hóa cho sự phân biệt trực quan. Tham số này cũng hoạt động với biến số để tạo dải màu chuyển sắc.

### #233. Làm thế nào để hiển thị biểu đồ Plotly trong notebook Jupyter?
**Mức độ:** `Mid-level`

Phương thức fig.show() hiển thị biểu đồ Plotly trực tiếp trong notebook Jupyter một cách tương tác. Plotly tự động phát hiện môi trường Jupyter và sử dụng renderer phù hợp. Ngoài ra, sử dụng fig làm biểu thức cuối cùng trong một ô cho phép hiển thị tự động mà không cần gọi show() rõ ràng.

### #234. Làm thế nào để xuất biểu đồ Plotly sang định dạng HTML để chia sẻ?
**Mức độ:** `Mid-level`

Phương thức fig.write_html('file.html') tạo ra một file HTML độc lập chứa biểu đồ tương tác hoàn chỉnh. File này có thể được mở trong bất kỳ trình duyệt web nào mà không cần cài đặt Python hoặc Plotly. File bao gồm tất cả các thư viện JavaScript cần thiết, làm cho nó lý tưởng để chia sẻ với đồng nghiệp không chuyên kỹ thuật.

### #235. Làm thế nào để tạo hoạt ảnh theo thời gian với Plotly Express?
**Mức độ:** `Mid-level`

Tham số animation_frame tạo hoạt ảnh bằng cách chỉ định một cột thời gian hoặc phân loại. Plotly tự động tạo một thanh trượt và các nút play/pause để kiểm soát hoạt ảnh. Mỗi giá trị duy nhất trong cột animation_frame tương ứng với một khung hoạt ảnh, cho phép trực quan hóa sự tiến triển của dữ liệu theo thời gian.

### #236. Loại biểu đồ Plotly nào dùng để trực quan hóa phân phối dữ liệu địa lý theo quốc gia?
**Mức độ:** `Mid-level`

px.choropleth() tạo bản đồ choropleth tô màu các khu vực địa lý theo một biến số. Trực quan hóa này lý tưởng để biểu thị dữ liệu theo quốc gia, khu vực hoặc tiểu bang. Tham số locations chỉ định mã địa lý (ISO alpha-3 cho quốc gia) và color định nghĩa biến được biểu diễn bằng màu sắc.

### #237. Làm thế nào để tùy chỉnh thông tin hiển thị khi di chuột qua một điểm trong Plotly?
**Mức độ:** `Mid-level`

Tham số hover_data thêm các cột bổ sung vào tooltip xuất hiện khi di chuột. Nó chấp nhận một danh sách tên cột hoặc một từ điển để kiểm soát định dạng tốt hơn. Để tùy chỉnh nâng cao, phương thức update_traces với hovertemplate cho phép định nghĩa một template HTML/Plotly để định dạng chính xác nội dung tooltip.

### #238. Làm thế nào để tạo histogram bằng Plotly Express?
**Mức độ:** `Mid-level`

Hàm px.histogram() tạo histogram tương tác từ một cột DataFrame. Tham số nbins kiểm soát số lượng thanh. Theo mặc định, Plotly tự động tính toán số lượng bins tối ưu. Tham số marginal thêm phân phối biên như rug plot hoặc box plot.

### #239. Làm thế nào để sửa đổi bố cục của biểu đồ Plotly sau khi tạo?
**Mức độ:** `Mid-level`

Phương thức fig.update_layout() sửa đổi tất cả các khía cạnh bố cục sau khi tạo biểu đồ. Nó chấp nhận các tham số như title, xaxis_title, yaxis_title, template, height, width và nhiều tham số khác. Phương thức này trả về figure đã sửa đổi, cho phép xâu chuỗi phương thức để áp dụng nhiều sửa đổi liên tiếp.

### #240. Framework Python nào cho phép tạo dashboard tương tác với Plotly?
**Mức độ:** `Mid-level`

Dash là framework chính thức của Plotly để tạo ứng dụng web tương tác và dashboard. Nó sử dụng Flask làm backend và React làm frontend, cho phép xây dựng giao diện phản ứng với các callback Python. Dash đặc biệt phù hợp với các nhà khoa học dữ liệu vì nó không yêu cầu kiến thức JavaScript để tạo ứng dụng web hoàn chỉnh.

### #241. Làm thế nào để xuất biểu đồ Plotly sang định dạng hình ảnh tĩnh (PNG, JPEG, SVG)?
**Mức độ:** `Mid-level`

Phương thức fig.write_image('file.png') xuất biểu đồ sang định dạng hình ảnh tĩnh. Plotly xác định định dạng dựa trên phần mở rộng tệp (png, jpeg, svg, pdf, webp). Tính năng này yêu cầu cài đặt gói kaleido, đây là engine render được khuyến nghị cho xuất tĩnh. Các tham số width và height kiểm soát kích thước của hình ảnh được xuất.

### #242. Làm thế nào để tạo subplot (nhiều biểu đồ) với Plotly?
**Mức độ:** `Mid-level`

Hàm make_subplots() từ module plotly.subplots tạo một lưới biểu đồ. Nó chấp nhận các tham số rows và cols để xác định bố cục. Để thêm trace vào mỗi subplot, sử dụng fig.add_trace() với các tham số row và col để chỉ định vị trí. Các subplot có thể chia sẻ trục với shared_xaxes và shared_yaxes.

### #243. Làm thế nào để áp dụng theme đã định sẵn cho biểu đồ Plotly Express?
**Mức độ:** `Mid-level`

Tham số template trong Plotly Express áp dụng các theme đã định sẵn như plotly, plotly_white, plotly_dark, ggplot2, seaborn, simple_white và presentation. Các template này sửa đổi màu sắc, phông chữ và diện mạo tổng thể của biểu đồ. Cũng có thể tạo các template tùy chỉnh hoặc kết hợp nhiều template.

### #244. Làm thế nào để tạo biểu đồ cột xếp chồng (stacked bar chart) với Plotly Express?
**Mức độ:** `Mid-level`

Hàm px.bar() với tham số color tự động tạo các cột được nhóm. Để có các cột xếp chồng, thêm barmode='stack' qua update_layout() hoặc trực tiếp trong px.bar(). Tham số color xác định các danh mục khác nhau để xếp chồng, và mỗi danh mục xuất hiện như một phân đoạn riêng biệt trong mỗi cột.

### #245. Loại biểu đồ Plotly nào dùng để hiển thị các điểm trên bản đồ với tọa độ vĩ độ/kinh độ?
**Mức độ:** `Mid-level`

Hàm px.scatter_mapbox() hoặc px.scatter_geo() hiển thị các điểm trên bản đồ bằng tọa độ địa lý. scatter_mapbox sử dụng các tile Mapbox để render hiện đại và tương tác hơn, trong khi scatter_geo sử dụng phép chiếu địa lý cổ điển. Tham số size thay đổi kích thước marker theo một biến số.

### #246. Làm thế nào để tạo box plot bằng Plotly Express để so sánh các phân phối?
**Mức độ:** `Mid-level`

Hàm px.box() tạo box plot tương tác hiển thị trung vị, tứ phân vị và các giá trị ngoại lai. Tham số x nhóm dữ liệu theo danh mục, và y chỉ định biến số cần phân tích. Tùy chọn points='all' hiển thị tất cả các điểm riêng lẻ, cho phép xem phân phối hoàn chỉnh ngoài các thống kê tóm tắt.

### #247. Làm thế nào để thêm nhiều trace (đường, điểm) trên cùng một biểu đồ Plotly với Graph Objects?
**Mức độ:** `Mid-level`

Phương thức fig.add_trace() thêm các trace bổ sung vào figure hiện có. Mỗi trace là một đối tượng go.Scatter, go.Bar hoặc loại biểu đồ khác với dữ liệu và kiểu riêng. Cách tiếp cận này cho phép xếp chồng các loại trực quan hóa khác nhau trên cùng một biểu đồ, như đường xu hướng trên scatter plot.
