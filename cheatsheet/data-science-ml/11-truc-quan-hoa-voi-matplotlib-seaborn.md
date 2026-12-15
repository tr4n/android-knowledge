# 11. Trực quan hóa với Matplotlib & Seaborn

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#210** (`Mid-level`) — Sự khác biệt chính giữa giao diện pyplot và giao diện hướng đối tượng trong Matplotlib là gì?
- **#211** (`Mid-level`) — Phương thức nào nên được sử dụng để tạo một figure với lưới 2 hàng và 3 cột subplots?
- **#212** (`Mid-level`) — Làm thế nào để hiển thị heatmap tương quan của một Pandas DataFrame với Seaborn?
- **#213** (`Mid-level`) — Vai trò của tham số 'bins' trong plt.hist() là gì?
- **#214** (`Mid-level`) — Làm thế nào để chia sẻ trục Y giữa nhiều subplots trong cùng một hàng?
- **#215** (`Mid-level`) — Hàm Seaborn nào nên được sử dụng để trực quan hóa phân phối của một biến số với đường cong mật độ?
- **#216** (`Mid-level`) — Làm thế nào để thêm chú thích vào một plot Matplotlib sau khi vẽ nhiều đường cong?
- **#217** (`Mid-level`) — Sự khác biệt giữa sns.boxplot() và sns.violinplot() là gì?
- **#218** (`Mid-level`) — Làm thế nào để lưu một figure Matplotlib vào file PNG với độ phân giải 300 DPI?
- **#219** (`Mid-level`) — Làm thế nào để sửa đổi kích thước của một figure Matplotlib khi tạo nó?
- **#220** (`Mid-level`) — Hàm Seaborn nào nên được sử dụng để tạo ma trận scatter plots giữa tất cả các cặp biến?
- **#221** (`Mid-level`) — Làm thế nào để thêm chú thích văn bản vào một điểm cụ thể trên plot Matplotlib?
- **#222** (`Mid-level`) — Hiệu ứng của tham số 'hue' trong các hàm Seaborn là gì?
- **#223** (`Mid-level`) — Làm thế nào để tạo biểu đồ thanh ngang với Matplotlib?
- **#224** (`Mid-level`) — Làm thế nào để áp dụng một style Seaborn được định nghĩa trước cho tất cả các plot?
- **#225** (`Mid-level`) — Phương thức nào nên được sử dụng để xoay các label trục X để tránh chồng chéo?
- **#226** (`Mid-level`) — Làm thế nào để xếp chồng nhiều plot lên cùng một trục trong Matplotlib?
- **#227** (`Mid-level`) — Mục đích của GridSpec trong Matplotlib là gì?
- **#228** (`Mid-level`) — Làm thế nào để tùy chỉnh bảng màu trong Seaborn?
- **#229** (`Mid-level`) — Làm thế nào để tạo một plot với hai trục Y khác nhau (tỷ lệ trái và phải)?

---

## Câu hỏi & Câu trả lời nhanh

### #210. Sự khác biệt chính giữa giao diện pyplot và giao diện hướng đối tượng trong Matplotlib là gì?
**Mức độ:** `Mid-level`

Giao diện pyplot (plt.plot, plt.title) là một API kiểu MATLAB quản lý ngầm các figures và axes hiện tại, thuận tiện cho các plot đơn giản nhanh chóng. Giao diện hướng đối tượng (fig, ax = plt.subplots()) cho phép kiểm soát rõ ràng từng phần tử (Figure, Axes) và được khuyến nghị cho các plot phức tạp, nhiều subplots, hoặc script production, vì nó làm cho code dễ đọc và dễ bảo trì hơn.

### #211. Phương thức nào nên được sử dụng để tạo một figure với lưới 2 hàng và 3 cột subplots?
**Mức độ:** `Mid-level`

Hàm plt.subplots(2, 3) tạo một figure chứa lưới 2 hàng và 3 cột subplots. Nó trả về một tuple (fig, axes) trong đó axes là một mảng NumPy 2D có shape (2, 3) cho phép truy cập từng subplot thông qua axes[row, col]. Cách tiếp cận này là cách ngắn gọn và đặc trưng nhất để tạo các lưới subplots đều đặn trong Matplotlib.

### #212. Làm thế nào để hiển thị heatmap tương quan của một Pandas DataFrame với Seaborn?
**Mức độ:** `Mid-level`

Để hiển thị heatmap tương quan, đầu tiên tính ma trận tương quan với df.corr(), sau đó truyền kết quả vào sns.heatmap(). Tùy chọn annot=True hiển thị giá trị tương quan trong mỗi ô, làm cho nó dễ đọc hơn. Sự kết hợp này là mẫu chuẩn để trực quan hóa các tương quan giữa các biến số trong phân tích dữ liệu khám phá.

### #213. Vai trò của tham số 'bins' trong plt.hist() là gì?
**Mức độ:** `Mid-level`

Tham số bins trong plt.hist() định nghĩa số khoảng (cột) mà dữ liệu được nhóm vào để tạo thành histogram. Quá ít bins ẩn các chi tiết phân phối, trong khi quá nhiều có thể tạo ra nhiễu. Lựa chọn tối ưu phụ thuộc vào kích thước dữ liệu và bản chất phân phối. Một danh sách các giá trị cũng có thể được truyền để định nghĩa các khoảng tùy chỉnh.

### #214. Làm thế nào để chia sẻ trục Y giữa nhiều subplots trong cùng một hàng?
**Mức độ:** `Mid-level`

Tham số sharey=True trong plt.subplots() đồng bộ tỷ lệ trục Y trên tất cả các subplots, cho phép so sánh trực quan trực tiếp dữ liệu. Khi sharey='row', chỉ các subplots trong cùng một hàng chia sẻ trục Y của chúng. Tùy chọn này đặc biệt hữu ích để so sánh các phân phối hoặc chuỗi thời gian có tính chất tương tự với các tỷ lệ nhất quán.

### #215. Hàm Seaborn nào nên được sử dụng để trực quan hóa phân phối của một biến số với đường cong mật độ?
**Mức độ:** `Mid-level`

Hàm sns.kdeplot() vẽ một ước lượng mật độ kernel (KDE) hiển thị phân phối được làm mịn của một biến liên tục. Nó thường được ưa thích hơn histogram vì nó tạo ra một đường cong liên tục dễ diễn giải hơn. Cũng có thể sử dụng sns.histplot(kde=True) để kết hợp histogram và đường cong KDE trên cùng một plot, hiển thị cả phân phối thô và phiên bản được làm mịn của nó.

### #216. Làm thế nào để thêm chú thích vào một plot Matplotlib sau khi vẽ nhiều đường cong?
**Mức độ:** `Mid-level`

Để thêm chú thích, đầu tiên định nghĩa một label cho mỗi đường cong qua tham số label trong plot(), sau đó gọi plt.legend() hoặc ax.legend() để hiển thị chú thích. Nếu không có labels, chú thích sẽ trống. Tham số loc kiểm soát vị trí (best, upper right, lower left, v.v.). Cách tiếp cận này phân tách rõ ràng định nghĩa dữ liệu khỏi việc trình bày.

### #217. Sự khác biệt giữa sns.boxplot() và sns.violinplot() là gì?
**Mức độ:** `Mid-level`

Boxplot hiển thị các tứ phân vị (Q1, trung vị, Q3), whiskers và outliers, cung cấp một bản tóm tắt thống kê gọn gàng. Violinplot kết hợp thông tin này với một ước lượng mật độ (KDE), hiển thị hình dạng phân phối hoàn chỉnh. Violinplot mang nhiều thông tin hơn để xác định các phân phối bimodal hoặc bất đối xứng, nhưng boxplot vẫn dễ đọc hơn khi so sánh nhiều danh mục.

### #218. Làm thế nào để lưu một figure Matplotlib vào file PNG với độ phân giải 300 DPI?
**Mức độ:** `Mid-level`

Phương thức fig.savefig() hoặc plt.savefig() cho phép lưu figure ở các định dạng khác nhau (PNG, PDF, SVG, v.v.). Tham số dpi kiểm soát độ phân giải theo dots per inch, với 300 DPI là tiêu chuẩn cho in ấn. Tham số bbox_inches='tight' thường được thêm vào để ngăn labels bị cắt. Định dạng được suy ra từ phần mở rộng tệp hoặc có thể được chỉ định rõ ràng.

### #219. Làm thế nào để sửa đổi kích thước của một figure Matplotlib khi tạo nó?
**Mức độ:** `Mid-level`

Tham số figsize trong plt.figure() hoặc plt.subplots() định nghĩa kích thước figure theo inch dưới dạng tuple (chiều rộng, chiều cao). Ví dụ, figsize=(12, 6) tạo một figure rộng 12 inch và cao 6 inch. Kích thước màn hình thực tế cũng phụ thuộc vào DPI. Đối với figure xuất bản, kích thước thường được chọn để phù hợp với định dạng mục tiêu (A4, cột tạp chí, v.v.).

### #220. Hàm Seaborn nào nên được sử dụng để tạo ma trận scatter plots giữa tất cả các cặp biến?
**Mức độ:** `Mid-level`

Hàm sns.pairplot() tạo ra một ma trận các plot trong đó mỗi ô hiển thị mối quan hệ giữa hai biến: scatter plots cho các cặp khác nhau và histogram (hoặc KDE) trên đường chéo. Tham số hue cho phép tô màu các điểm theo biến phân loại. Đây là công cụ thiết yếu cho phân tích khám phá nhanh chóng trực quan hóa các tương quan và mẫu giữa các biến.

### #221. Làm thế nào để thêm chú thích văn bản vào một điểm cụ thể trên plot Matplotlib?
**Mức độ:** `Mid-level`

Phương thức ax.annotate() cho phép thêm văn bản với mũi tên trỏ đến tọa độ cụ thể. Nó lấy văn bản, tọa độ điểm (xy) và tọa độ văn bản (xytext). Tham số arrowprops cho phép tùy chỉnh mũi tên. Đối với văn bản đơn giản không có mũi tên, ax.text(x, y, 'text') là đủ. Chú thích là cần thiết để làm nổi bật các điểm quan trọng trong trực quan hóa.

### #222. Hiệu ứng của tham số 'hue' trong các hàm Seaborn là gì?
**Mức độ:** `Mid-level`

Tham số hue trong Seaborn phân đoạn dữ liệu theo một biến phân loại, với màu khác nhau cho mỗi danh mục. Ví dụ, trong sns.scatterplot(data=df, x='x', y='y', hue='category'), mỗi giá trị duy nhất của 'category' sẽ có màu riêng. Chú thích được tạo tự động. Đây là cách mạnh mẽ để thêm chiều thứ ba của thông tin vào plot 2D.

### #223. Làm thế nào để tạo biểu đồ thanh ngang với Matplotlib?
**Mức độ:** `Mid-level`

Hàm plt.barh() hoặc ax.barh() tạo các thanh ngang, không giống như plt.bar() tạo các thanh dọc. Các tham số tương tự nhưng đảo ngược: y chứa các danh mục và width định nghĩa chiều dài thanh. Các thanh ngang được ưa chuộng khi tên danh mục dài hoặc khi so sánh các giá trị được sắp xếp từ nhỏ nhất đến lớn nhất.

### #224. Làm thế nào để áp dụng một style Seaborn được định nghĩa trước cho tất cả các plot?
**Mức độ:** `Mid-level`

Hàm sns.set_style() áp dụng chủ đề trực quan cho tất cả các plot tiếp theo. Các style có sẵn bao gồm 'whitegrid', 'darkgrid', 'white', 'dark' và 'ticks'. Ngoài ra, sns.set_theme() hoặc sns.set_context() cấu hình quy mô phần tử (paper, notebook, talk, poster). Các hàm này sửa đổi rcParams của Matplotlib, vì vậy hiệu ứng tồn tại trong toàn bộ phiên.

### #225. Phương thức nào nên được sử dụng để xoay các label trục X để tránh chồng chéo?
**Mức độ:** `Mid-level`

Phương thức ax.set_xticklabels() với tham số rotation đặt góc label theo độ. Xoay 45 hoặc 90 độ là phổ biến cho các label dài. Cũng có thể sử dụng plt.xticks(rotation=45) hoặc ax.tick_params(axis='x', rotation=45). Tham số ha (horizontal alignment) đặt thành 'right' cải thiện sự căn chỉnh của các label đã xoay.

### #226. Làm thế nào để xếp chồng nhiều plot lên cùng một trục trong Matplotlib?
**Mức độ:** `Mid-level`

Để xếp chồng nhiều plot, chỉ cần gọi nhiều hàm plotting trên cùng đối tượng ax mà không tạo figure mới. Ví dụ, ax.plot(x, y1) tiếp theo là ax.scatter(x, y2) hiển thị một đường và các điểm trên cùng một trục. Mỗi lần gọi thêm một lớp vào plot hiện có. Chú thích sau đó giúp phân biệt các chuỗi dữ liệu xếp chồng khác nhau.

### #227. Mục đích của GridSpec trong Matplotlib là gì?
**Mức độ:** `Mid-level`

GridSpec cho phép tạo các layout subplot phức tạp trong đó một số plot chiếm nhiều ô lưới. Không giống như plt.subplots() tạo lưới đều, GridSpec cung cấp sự linh hoạt hoàn toàn để định nghĩa các subplots với kích thước khác nhau. Có thể tạo một subplot trải dài 2 cột bên cạnh 2 subplots nhỏ xếp chồng, điều không thể thực hiện chỉ với subplots().

### #228. Làm thế nào để tùy chỉnh bảng màu trong Seaborn?
**Mức độ:** `Mid-level`

Hàm sns.set_palette() định nghĩa bảng màu toàn cục cho tất cả các plot tiếp theo. Seaborn cung cấp các bảng màu được định nghĩa trước như 'deep', 'muted', 'pastel', 'bright', 'dark', 'colorblind'. Bảng màu ColorBrewer cũng có thể được sử dụng hoặc các bảng màu tùy chỉnh được tạo với sns.color_palette(). Tham số palette trong mỗi hàm cho phép ghi đè bảng màu toàn cục cho một plot cụ thể.

### #229. Làm thế nào để tạo một plot với hai trục Y khác nhau (tỷ lệ trái và phải)?
**Mức độ:** `Mid-level`

Phương thức ax.twinx() tạo một trục Y thứ hai chia sẻ cùng một trục X với trục ban đầu. Điều này cho phép hiển thị hai biến với các tỷ lệ khác nhau trên cùng một plot. Trục đầu tiên sử dụng tỷ lệ bên trái, trục thứ hai (được trả về bởi twinx()) sử dụng tỷ lệ bên phải. Điều quan trọng là thêm chú thích hoặc tô màu các trục để phân biệt rõ ràng hai biến.
