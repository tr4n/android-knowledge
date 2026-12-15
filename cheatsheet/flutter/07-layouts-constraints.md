# 07. Layouts & Constraints

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#119** (`Mid-level`) — Widget nào nên được sử dụng để sắp xếp các phần tử con theo chiều ngang trong Flutter?
- **#120** (`Mid-level`) — Thuộc tính nào của Row hoặc Column kiểm soát việc phân bố các phần tử con dọc theo trục chính?
- **#121** (`Mid-level`) — Sự khác biệt chính giữa Expanded và Flexible là gì?
- **#122** (`Mid-level`) — Stack định vị các phần tử con của nó như thế nào theo mặc định?
- **#123** (`Mid-level`) — Widget nào nên được sử dụng để định vị một phần tử con tại một vị trí cụ thể trong Stack?
- **#124** (`Mid-level`) — BoxConstraints đại diện cho điều gì trong hệ thống bố cục của Flutter?
- **#125** (`Mid-level`) — Điều gì xảy ra khi một widget nhận được các ràng buộc unbounded (vô hạn) theo một hướng?
- **#126** (`Mid-level`) — Mục đích chính của LayoutBuilder là gì?
- **#127** (`Mid-level`) — Giá trị mainAxisSize nào khiến Row hoặc Column chiếm không gian tối thiểu cần thiết?
- **#128** (`Mid-level`) — Tại sao một Column bên trong ListView có thể gây ra lỗi bố cục?
- **#129** (`Mid-level`) — Widget nào nên được sử dụng để cung cấp cho phần tử con một tỷ lệ chiều rộng/chiều cao cố định?
- **#130** (`Mid-level`) — Flex factor hoạt động như thế nào trong Expanded và Flexible?
- **#131** (`Mid-level`) — Sự khác biệt giữa ConstrainedBox và SizedBox là gì?
- **#132** (`Mid-level`) — FractionallySizedBox làm gì?
- **#133** (`Mid-level`) — Giá trị CrossAxisAlignment nào kéo giãn các phần tử con trên toàn bộ chiều của trục ngang?
- **#134** (`Mid-level`) — Wrap khác Row như thế nào trong việc sắp xếp các widget theo chiều ngang?
- **#135** (`Mid-level`) — Quy tắc ràng buộc cơ bản trong Flutter là gì (constraints go down, sizes go up)?
- **#136** (`Mid-level`) — Làm thế nào để sử dụng IntrinsicHeight để giải quyết vấn đề chiều cao trong một Row?
- **#137** (`Mid-level`) — Thuộc tính nào của Stack kiểm soát kích thước của Stack so với các phần tử con không được định vị?
- **#138** (`Mid-level`) — Làm thế nào để ngăn một widget vượt quá các ràng buộc của phần tử cha (overflow)?
- **#139** (`Mid-level`) — Sự khác biệt giữa tight constraints và loose constraints là gì?
- **#140** (`Mid-level`) — UnconstrainedBox ảnh hưởng đến các ràng buộc của phần tử con của nó như thế nào?
- **#141** (`Mid-level`) — Khi nào nên dùng CustomMultiChildLayout thay vì Row, Column hoặc Stack?
- **#142** (`Mid-level`) — LimitedBox và OverflowBox khác nhau như thế nào trong việc xử lý ràng buộc?

---

## Câu hỏi & Câu trả lời nhanh

### #119. Widget nào nên được sử dụng để sắp xếp các phần tử con theo chiều ngang trong Flutter?
**Mức độ:** `Mid-level`

Row là widget cơ bản để sắp xếp các phần tử con theo chiều ngang dọc theo trục chính (main axis). Nó tôn trọng các ràng buộc của phần tử cha và phân phối không gian theo các thuộc tính mainAxisAlignment và crossAxisAlignment. Đối với bố cục dọc, Column là widget tương đương.

### #120. Thuộc tính nào của Row hoặc Column kiểm soát việc phân bố các phần tử con dọc theo trục chính?
**Mức độ:** `Mid-level`

mainAxisAlignment kiểm soát cách các phần tử con được định vị dọc theo trục chính (ngang đối với Row, dọc đối với Column). Các tùy chọn bao gồm start, center, end, spaceBetween, spaceAround và spaceEvenly. crossAxisAlignment kiểm soát việc định vị trên trục vuông góc.

### #121. Sự khác biệt chính giữa Expanded và Flexible là gì?
**Mức độ:** `Mid-level`

Expanded buộc phần tử con của nó lấp đầy toàn bộ không gian khả dụng (fit: FlexFit.tight), trong khi Flexible cho phép phần tử con chiếm không gian mà nó cần tới mức tối đa khả dụng (mặc định fit: FlexFit.loose). Expanded thực chất là một Flexible với fit: FlexFit.tight.

### #122. Stack định vị các phần tử con của nó như thế nào theo mặc định?
**Mức độ:** `Mid-level`

Theo mặc định, Stack xếp chồng các phần tử con của nó, căn chỉnh chúng theo thuộc tính alignment (mặc định là topStart). Các phần tử con không được định vị sẽ lấp đầy không gian khả dụng theo fit. Để định vị chính xác, hãy dùng Positioned hoặc Align để kiểm soát vị trí của từng phần tử con riêng lẻ.

### #123. Widget nào nên được sử dụng để định vị một phần tử con tại một vị trí cụ thể trong Stack?
**Mức độ:** `Mid-level`

Positioned cho phép đặt một phần tử con tại vị trí tuyệt đối trong Stack bằng cách chỉ định khoảng cách từ các cạnh (top, bottom, left, right). width và height cũng có thể được dùng để xác định kích thước. Positioned.fill lấp đầy toàn bộ không gian khả dụng.

### #124. BoxConstraints đại diện cho điều gì trong hệ thống bố cục của Flutter?
**Mức độ:** `Mid-level`

BoxConstraints xác định các ràng buộc kích thước mà phần tử cha áp đặt lên phần tử con: minWidth, maxWidth, minHeight và maxHeight. Đây là cơ chế trung tâm của bố cục Flutter, nơi các ràng buộc đi xuống và kích thước đi lên. Một widget phải tuân theo các ràng buộc này để xác định kích thước cuối cùng của nó.

### #125. Điều gì xảy ra khi một widget nhận được các ràng buộc unbounded (vô hạn) theo một hướng?
**Mức độ:** `Mid-level`

Khi một widget nhận được các ràng buộc unbounded, nó phải tự xác định kích thước của mình theo hướng đó. Nếu một widget như Column (có chiều cao nội tại dựa trên các phần tử con) nằm trong một phần tử cha unbounded như ListView, nó hoạt động bình thường. Nhưng một widget cố gắng chiếm toàn bộ không gian khả dụng sẽ gây ra lỗi.

### #126. Mục đích chính của LayoutBuilder là gì?
**Mức độ:** `Mid-level`

LayoutBuilder cho phép truy cập các ràng buộc của phần tử cha tại thời điểm build và xây dựng widget khác nhau dựa trên các ràng buộc đó. Nó rất cần thiết cho thiết kế responsive vì bố cục có thể thích ứng theo chiều rộng khả dụng. Nó dựng lại phần tử con khi các ràng buộc thay đổi.

### #127. Giá trị mainAxisSize nào khiến Row hoặc Column chiếm không gian tối thiểu cần thiết?
**Mức độ:** `Mid-level`

MainAxisSize.min khiến Row hoặc Column chỉ chiếm không gian cần thiết để chứa các phần tử con của nó, mà không mở rộng để lấp đầy không gian khả dụng. Theo mặc định, mainAxisSize được đặt là max, khiến widget mở rộng để chiếm toàn bộ không gian khả dụng trên trục chính.

### #128. Tại sao một Column bên trong ListView có thể gây ra lỗi bố cục?
**Mức độ:** `Mid-level`

ListView cung cấp các ràng buộc dọc unbounded (vô hạn) cho các phần tử con của nó. Column, với mainAxisSize.max theo mặc định, cố gắng chiếm toàn bộ không gian dọc khả dụng, vốn là vô hạn. Giải pháp là dùng mainAxisSize.min hoặc shrinkWrap trên ListView, hoặc bọc Column trong một widget có chiều cao xác định.

### #129. Widget nào nên được sử dụng để cung cấp cho phần tử con một tỷ lệ chiều rộng/chiều cao cố định?
**Mức độ:** `Mid-level`

AspectRatio buộc phần tử con của nó tuân theo một tỷ lệ chiều rộng/chiều cao cụ thể (aspectRatio). Widget tính toán một chiều từ chiều kia để duy trì tỷ lệ. Nó hữu ích cho hình ảnh, video hoặc bất kỳ nội dung nào phải giữ nguyên tỷ lệ bất kể kích thước màn hình.

### #130. Flex factor hoạt động như thế nào trong Expanded và Flexible?
**Mức độ:** `Mid-level`

Flex factor xác định tỷ lệ không gian trống mà một widget chiếm so với các widget linh hoạt khác. Nếu hai Expanded có flex là 1 và 2, cái thứ hai chiếm không gian gấp đôi cái thứ nhất. Không gian được phân phối sau khi các widget không linh hoạt đã lấy kích thước của chúng.

### #131. Sự khác biệt giữa ConstrainedBox và SizedBox là gì?
**Mức độ:** `Mid-level`

SizedBox áp đặt một kích thước chính xác lên phần tử con của nó (width và height cố định), trong khi ConstrainedBox xác định các ràng buộc min/max linh hoạt. SizedBox đơn giản hơn cho các kích thước cố định, ConstrainedBox cho các khoảng kích thước. SizedBox.expand tương đương với ConstrainedBox có các ràng buộc vô hạn.

### #132. FractionallySizedBox làm gì?
**Mức độ:** `Mid-level`

FractionallySizedBox định kích thước phần tử con của nó theo phần trăm không gian khả dụng của phần tử cha. widthFactor và heightFactor (từ 0.0 đến 1.0) xác định phần không gian sẽ sử dụng. Ví dụ, widthFactor: 0.5 khiến phần tử con chiếm 50% chiều rộng khả dụng. Nó hữu ích cho các bố cục responsive.

### #133. Giá trị CrossAxisAlignment nào kéo giãn các phần tử con trên toàn bộ chiều của trục ngang?
**Mức độ:** `Mid-level`

CrossAxisAlignment.stretch kéo giãn các phần tử con để chúng chiếm toàn bộ không gian khả dụng trên trục ngang. Trong Row, các phần tử con được kéo giãn theo chiều dọc. Trong Column, theo chiều ngang. Nó hữu ích để tạo các bố cục mà tất cả các phần tử có cùng chiều cao hoặc chiều rộng.

### #134. Wrap khác Row như thế nào trong việc sắp xếp các widget theo chiều ngang?
**Mức độ:** `Mid-level`

Wrap tự động xuống dòng tiếp theo khi các phần tử con vượt quá không gian khả dụng, trong khi Row giữ tất cả phần tử con trên một dòng duy nhất (có thể gây ra overflow). Wrap lý tưởng cho tag, chip hoặc bất kỳ nội dung nào có số lượng động.

### #135. Quy tắc ràng buộc cơ bản trong Flutter là gì (constraints go down, sizes go up)?
**Mức độ:** `Mid-level`

Trong Flutter, phần tử cha truyền các ràng buộc (min/max width/height) xuống phần tử con đi xuống cây. Phần tử con chọn kích thước của nó trong các giới hạn này và báo cáo ngược lên cho phần tử cha. Sau đó phần tử cha định vị phần tử con. Một widget không thể chọn vị trí của nó, chỉ có thể chọn kích thước.

### #136. Làm thế nào để sử dụng IntrinsicHeight để giải quyết vấn đề chiều cao trong một Row?
**Mức độ:** `Mid-level`

IntrinsicHeight buộc tất cả phần tử con có chiều cao bằng phần tử con cao nhất. Nó hữu ích trong một Row khi các phần tử con có chiều cao khác nhau nhưng phải được căn chỉnh. Cảnh báo: IntrinsicHeight tốn kém vì nó yêu cầu hai lần layout. Tránh dùng trong các danh sách dài.

### #137. Thuộc tính nào của Stack kiểm soát kích thước của Stack so với các phần tử con không được định vị?
**Mức độ:** `Mid-level`

Thuộc tính fit kiểm soát cách Stack định kích thước các phần tử con không được định vị. StackFit.loose để các phần tử con tự xác định kích thước của chúng. StackFit.expand buộc các phần tử con lấp đầy toàn bộ không gian. StackFit.passthrough truyền các ràng buộc của phần tử cha mà không sửa đổi.

### #138. Làm thế nào để ngăn một widget vượt quá các ràng buộc của phần tử cha (overflow)?
**Mức độ:** `Mid-level`

Có nhiều giải pháp: dùng Expanded hoặc Flexible để chia sẻ không gian, SingleChildScrollView để làm cho nội dung có thể cuộn, Wrap để tự động xuống dòng, hoặc FittedBox để thu nhỏ nội dung. ClipRect có thể ẩn overflow về mặt hình ảnh mà không giải quyết nó.

### #139. Sự khác biệt giữa tight constraints và loose constraints là gì?
**Mức độ:** `Mid-level`

Tight constraints có minWidth == maxWidth và minHeight == maxHeight, buộc một kích thước chính xác. Loose constraints có minWidth/minHeight bằng 0, cho phép phần tử con chọn kích thước của nó tới mức tối đa. Center dùng loose constraints, SizedBox dùng tight constraints.

### #140. UnconstrainedBox ảnh hưởng đến các ràng buộc của phần tử con của nó như thế nào?
**Mức độ:** `Mid-level`

UnconstrainedBox loại bỏ các ràng buộc của phần tử cha, cho phép phần tử con lấy kích thước tự nhiên (nội tại) của nó. Nó hữu ích khi một widget cần kích thước tự nhiên bất chấp các ràng buộc của phần tử cha. Cảnh báo: có thể gây ra overflow nếu phần tử con lớn hơn không gian khả dụng.

### #141. Khi nào nên dùng CustomMultiChildLayout thay vì Row, Column hoặc Stack?
**Mức độ:** `Mid-level`

CustomMultiChildLayout được dùng cho các bố cục phức tạp không thể biểu đạt bằng các widget tiêu chuẩn. Nó cho phép kiểm soát hoàn toàn việc định vị và kích thước của từng phần tử con thông qua một delegate. Hữu ích cho các bố cục phụ thuộc vào kích thước của các phần tử con khác hoặc các vị trí được tính toán.

### #142. LimitedBox và OverflowBox khác nhau như thế nào trong việc xử lý ràng buộc?
**Mức độ:** `Mid-level`

LimitedBox áp dụng các giới hạn maxWidth/maxHeight chỉ khi các ràng buộc của phần tử cha là unbounded. Nó hữu ích trong ListView để cung cấp kích thước mặc định. OverflowBox cho phép phần tử con vượt quá các ràng buộc của phần tử cha, áp đặt các ràng buộc riêng của nó một cách độc lập. Cả hai giải quyết các vấn đề ràng buộc khác nhau.
