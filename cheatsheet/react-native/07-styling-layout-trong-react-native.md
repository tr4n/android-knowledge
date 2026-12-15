# 07. Styling & Layout trong React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#130** (`Junior`) — Hướng mặc định của flexDirection trong React Native là gì?
- **#131** (`Junior`) — Làm thế nào để tạo một style có thể tái sử dụng trong React Native?
- **#132** (`Junior`) — Dùng thuộc tính nào để căn giữa một phần tử cả theo chiều ngang VÀ chiều dọc trong vùng chứa của nó?
- **#133** (`Junior`) — Đơn vị đo lường mặc định được sử dụng trong React Native cho kích thước là gì?
- **#134** (`Junior`) — Thuộc tính nào cho phép định vị một phần tử tuyệt đối so với phần tử cha của nó?
- **#135** (`Junior`) — Làm thế nào để sử dụng SafeAreaView đúng cách trong ứng dụng React Native?
- **#136** (`Junior`) — Sự khác biệt giữa alignItems và alignSelf trong Flexbox là gì?
- **#137** (`Junior`) — Làm thế nào để áp dụng các style khác nhau tùy theo nền tảng (iOS hoặc Android)?
- **#138** (`Junior`) — Dùng thuộc tính nào để một phần tử chiếm toàn bộ không gian khả dụng trong một vùng chứa flex?
- **#139** (`Junior`) — Làm thế nào để lấy kích thước màn hình thiết bị trong React Native?
- **#140** (`Junior`) — Giá trị mặc định của position trong React Native là gì?
- **#141** (`Junior`) — Làm thế nào để kết hợp nhiều style trên cùng một component React Native?
- **#142** (`Junior`) — Thuộc tính nào kiểm soát khoảng cách giữa các phần tử con trong một vùng chứa flex?
- **#143** (`Junior`) — Lợi thế chính của StyleSheet.create() so với style inline là gì?
- **#144** (`Junior`) — Làm thế nào để tạo một thiết kế responsive thích ứng với các kích thước màn hình khác nhau?
- **#145** (`Junior`) — Thuộc tính nào cho phép xếp chồng các phần tử lên nhau?
- **#146** (`Junior`) — Làm thế nào để tạo bóng đổ cho một component trong React Native?
- **#147** (`Junior`) — Giá trị flexWrap nào cho phép các phần tử xuống dòng tiếp theo khi chúng tràn?

---

## Câu hỏi & Câu trả lời nhanh

### #130. Hướng mặc định của flexDirection trong React Native là gì?
**Mức độ:** `Junior`

Trong React Native, flexDirection mặc định là 'column', khác với web nơi giá trị mặc định là 'row'. Điều này nghĩa là các phần tử con được sắp xếp theo chiều dọc từ trên xuống dưới theo mặc định. Sự khác biệt này phản ánh các quy ước điển hình của giao diện di động, nơi bố cục theo chiều dọc phổ biến hơn.

### #131. Làm thế nào để tạo một style có thể tái sử dụng trong React Native?
**Mức độ:** `Junior`

StyleSheet.create() là phương pháp được khuyến nghị để tạo style trong React Native. Nó cho phép định nghĩa một đối tượng style có thể tái sử dụng trên nhiều component. Cách tiếp cận này tối ưu hiệu năng bằng cách xác thực style một lần khi khởi động và tham chiếu chúng theo ID thay vì tạo lại đối tượng ở mỗi lần render.

### #132. Dùng thuộc tính nào để căn giữa một phần tử cả theo chiều ngang VÀ chiều dọc trong vùng chứa của nó?
**Mức độ:** `Junior`

Để căn giữa một phần tử trên cả hai trục, hãy kết hợp justifyContent: 'center' (trục chính) và alignItems: 'center' (trục phụ). Với flexDirection mặc định ('column'), justifyContent căn giữa theo chiều dọc và alignItems căn giữa theo chiều ngang. Hai thuộc tính này phối hợp với nhau để đạt được sự căn giữa hoàn hảo.

### #133. Đơn vị đo lường mặc định được sử dụng trong React Native cho kích thước là gì?
**Mức độ:** `Junior`

React Native sử dụng density-independent pixels (dp hoặc dip) theo mặc định. Các giá trị số không có đơn vị được tự động chuyển đổi thành điểm độc lập với mật độ. Điều này đảm bảo các phần tử có kích thước vật lý tương tự trên các thiết bị khác nhau, bất kể mật độ màn hình của chúng.

### #134. Thuộc tính nào cho phép định vị một phần tử tuyệt đối so với phần tử cha của nó?
**Mức độ:** `Junior`

Thuộc tính position: 'absolute' loại bỏ một phần tử khỏi luồng bình thường và định vị nó tương đối so với tổ tiên gần nhất có position được xác định (hoặc so với vùng chứa gốc). Kết hợp với top, left, right và bottom, nó cung cấp khả năng kiểm soát chính xác vị trí của phần tử.

### #135. Làm thế nào để sử dụng SafeAreaView đúng cách trong ứng dụng React Native?
**Mức độ:** `Junior`

SafeAreaView là một component tự động thêm padding để tránh các vùng màn hình bị chiếm bởi các phần tử hệ thống như notch, thanh trạng thái hoặc chỉ báo điều hướng. Nó nên bao bọc nội dung màn hình và đặc biệt quan trọng trên các thiết bị có notch hoặc góc bo tròn.

### #136. Sự khác biệt giữa alignItems và alignSelf trong Flexbox là gì?
**Mức độ:** `Junior`

alignItems được áp dụng trên vùng chứa cha và ảnh hưởng đến tất cả các phần tử con, trong khi alignSelf được áp dụng trên một phần tử con riêng lẻ để ghi đè hành vi do alignItems của cha xác định. alignSelf cho phép tùy chỉnh sự căn chỉnh của một phần tử cụ thể mà không sửa đổi các phần tử khác.

### #137. Làm thế nào để áp dụng các style khác nhau tùy theo nền tảng (iOS hoặc Android)?
**Mức độ:** `Junior`

Platform.select() cho phép định nghĩa các giá trị khác nhau cho từng nền tảng theo cách khai báo. Cũng có thể dùng Platform.OS cho các điều kiện đơn giản. Cách tiếp cận này rất cần thiết vì iOS và Android có các quy ước thiết kế khác nhau (Material Design so với Human Interface Guidelines).

### #138. Dùng thuộc tính nào để một phần tử chiếm toàn bộ không gian khả dụng trong một vùng chứa flex?
**Mức độ:** `Junior`

flex: 1 cho phép một phần tử mở rộng để chiếm toàn bộ không gian khả dụng trong vùng chứa flex của nó. Nếu nhiều phần tử có flex: 1, chúng chia sẻ không gian đều nhau. Giá trị flex biểu thị tỷ lệ không gian khả dụng mà phần tử nên chiếm so với các phần tử flex khác.

### #139. Làm thế nào để lấy kích thước màn hình thiết bị trong React Native?
**Mức độ:** `Junior`

Dimensions.get('window') trả về một đối tượng chứa chiều rộng và chiều cao của cửa sổ hiển thị. Cũng có thể dùng 'screen' để lấy kích thước toàn màn hình bao gồm cả các thanh hệ thống. Hook useWindowDimensions được ưa chuộng cho các component hàm vì nó tự động cập nhật khi xoay màn hình.

### #140. Giá trị mặc định của position trong React Native là gì?
**Mức độ:** `Junior`

Trong React Native, giá trị mặc định của position là 'relative'. Điều này nghĩa là các phần tử tuân theo luồng layout bình thường nhưng có thể được dịch chuyển bằng top, left, right hoặc bottom mà không ảnh hưởng đến vị trí của các phần tử khác. Điều này giống hệt hành vi CSS tiêu chuẩn trên web.

### #141. Làm thế nào để kết hợp nhiều style trên cùng một component React Native?
**Mức độ:** `Junior`

Có thể truyền một mảng style vào prop style. Các style được hợp nhất từ trái sang phải, với các style bên phải hơn được ưu tiên khi xảy ra xung đột. Điều này cho phép kết hợp các style cơ bản với các style có điều kiện hoặc các ghi đè cụ thể mà không cần lặp lại mã.

### #142. Thuộc tính nào kiểm soát khoảng cách giữa các phần tử con trong một vùng chứa flex?
**Mức độ:** `Junior`

Thuộc tính gap (hoặc rowGap/columnGap) cho phép định nghĩa khoảng cách giữa các phần tử con mà không cần thêm margin riêng lẻ. Đây là một bổ sung tương đối mới cho React Native, giúp đơn giản hóa đáng kể việc quản lý khoảng cách trong các layout flex, tương tự thuộc tính gap trong CSS.

### #143. Lợi thế chính của StyleSheet.create() so với style inline là gì?
**Mức độ:** `Junior`

StyleSheet.create() xác thực style tại thời điểm build và tạo các tham chiếu theo ID thay vì tạo lại đối tượng ở mỗi lần render. Điều này cải thiện hiệu năng vì các đối tượng style không bị tạo lại trong quá trình re-render. Ngoài ra, lỗi kiểu được phát hiện sớm hơn trong chu trình phát triển.

### #144. Làm thế nào để tạo một thiết kế responsive thích ứng với các kích thước màn hình khác nhau?
**Mức độ:** `Junior`

Kết hợp flex với phần trăm và useWindowDimensions cho phép tạo các layout thích ứng với mọi kích thước màn hình. Flex xử lý việc phân phối không gian, phần trăm cho phép các kích thước tương đối, và useWindowDimensions cung cấp kích thước hiện tại cho các tính toán động hoặc breakpoint.

### #145. Thuộc tính nào cho phép xếp chồng các phần tử lên nhau?
**Mức độ:** `Junior`

zIndex kiểm soát thứ tự xếp chồng của các phần tử chồng lấp. zIndex cao hơn đặt phần tử lên trên các phần tử khác. Tuy nhiên, zIndex chỉ hoạt động với các phần tử có position được xác định (absolute hoặc relative). Theo mặc định, các phần tử được xếp chồng theo thứ tự DOM.

### #146. Làm thế nào để tạo bóng đổ cho một component trong React Native?
**Mức độ:** `Junior`

Bóng được xử lý khác nhau theo từng nền tảng. Trên iOS, dùng shadowColor, shadowOffset, shadowOpacity và shadowRadius. Trên Android, dùng elevation tạo ra bóng theo Material Design. Platform.select() cho phép xử lý các khác biệt này một cách gọn gàng trong một đối tượng style duy nhất.

### #147. Giá trị flexWrap nào cho phép các phần tử xuống dòng tiếp theo khi chúng tràn?
**Mức độ:** `Junior`

flexWrap: 'wrap' cho phép các phần tử con di chuyển xuống dòng tiếp theo khi chúng không còn vừa trên một dòng. Theo mặc định, flexWrap là 'nowrap', buộc tất cả các phần tử ở trên một dòng ngay cả khi chúng tràn. 'wrap-reverse' cũng tồn tại để đảo ngược thứ tự các dòng.
