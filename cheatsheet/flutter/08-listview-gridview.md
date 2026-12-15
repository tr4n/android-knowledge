# 08. ListView & GridView

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#143** (`Mid-level`) — Sự khác biệt chính giữa ListView() và ListView.builder() trong Flutter là gì?
- **#144** (`Mid-level`) — Tham số nào của ListView.builder() là bắt buộc để chỉ định số lượng phần tử cần hiển thị?
- **#145** (`Mid-level`) — Làm thế nào để thêm một dấu phân cách giữa mỗi phần tử của ListView?
- **#146** (`Mid-level`) — Làm thế nào để tạo một ListView ngang trong Flutter?
- **#147** (`Mid-level`) — Vai trò của tham số shrinkWrap trong một ListView là gì?
- **#148** (`Mid-level`) — Nên sử dụng hàm khởi tạo GridView nào để tạo lưới với số cột cố định?
- **#149** (`Mid-level`) — Sự khác biệt giữa GridView.count() và GridView.extent() là gì?
- **#150** (`Mid-level`) — Làm thế nào để triển khai lưới với lazy loading cho lượng dữ liệu lớn?
- **#151** (`Mid-level`) — Mục đích của ScrollController trong một ListView là gì?
- **#152** (`Mid-level`) — Nên sử dụng phương thức nào của ScrollController để tạo hiệu ứng cuộn đến một vị trí cụ thể?
- **#153** (`Mid-level`) — Làm thế nào để triển khai 'pull-to-refresh' trên một ListView trong Flutter?
- **#154** (`Mid-level`) — Vấn đề gì có thể xảy ra khi sử dụng shrinkWrap: true trên một ListView dài?
- **#155** (`Mid-level`) — Làm thế nào để phát hiện khi người dùng đã cuộn đến cuối một ListView để tải thêm dữ liệu?
- **#156** (`Mid-level`) — Nên dùng widget nào để kết hợp một ListView và GridView trong cùng một vùng cuộn?
- **#157** (`Mid-level`) — Vai trò của SliverChildBuilderDelegate trong một CustomScrollView là gì?
- **#158** (`Mid-level`) — Làm thế nào để tối ưu hóa hiệu suất của ListView với các phần tử phức tạp?
- **#159** (`Mid-level`) — Tham số nào của GridView xác định khoảng cách giữa các phần tử trên trục chính?
- **#160** (`Mid-level`) — Làm thế nào để kiểm soát tỷ lệ chiều rộng/chiều cao của các phần tử trong GridView?
- **#161** (`Mid-level`) — Ưu điểm của NestedScrollView so với một ListView đơn giản là gì?
- **#162** (`Mid-level`) — Nên sử dụng widget nào để lắng nghe các thông báo cuộn mà không cần ScrollController?
- **#163** (`Mid-level`) — Vai trò của tham số physics trong ListView là gì?
- **#164** (`Mid-level`) — Làm thế nào để khắc phục lỗi 'Viewport was given unbounded height' với ListView trong Column?
- **#165** (`Mid-level`) — Widget nào cho phép hiển thị một header cố định theo sau là nội dung có thể cuộn trong CustomScrollView?
- **#166** (`Mid-level`) — Làm thế nào để sử dụng Keys đúng cách trong ListView để tối ưu hiệu suất khi sắp xếp lại?
- **#167** (`Mid-level`) — Làm thế nào để triển khai một danh sách với các phần được nhóm (như danh sách liên hệ theo chữ cái)?

---

## Câu hỏi & Câu trả lời nhanh

### #143. Sự khác biệt chính giữa ListView() và ListView.builder() trong Flutter là gì?
**Mức độ:** `Mid-level`

ListView() tạo ngay tất cả các phần tử con của nó, điều này có thể gây ra vấn đề về hiệu năng với danh sách dài. ListView.builder() sử dụng lazy loading và chỉ tạo widget khi chúng hiển thị trên màn hình. Đối với danh sách có nhiều phần tử, ListView.builder() được khuyến nghị vì nó tối ưu hóa bộ nhớ và hiệu năng bằng cách tái sử dụng các widget ngoài màn hình.

### #144. Tham số nào của ListView.builder() là bắt buộc để chỉ định số lượng phần tử cần hiển thị?
**Mức độ:** `Mid-level`

Tham số itemCount cho ListView.builder() biết danh sách chứa bao nhiêu phần tử. Nếu không có tham số này, danh sách sẽ được coi là vô hạn và itemBuilder sẽ được gọi vô thời hạn. Việc đặt itemCount cho phép framework biết khi nào nên ngừng dựng phần tử và hiển thị đúng chỉ báo cuộn.

### #145. Làm thế nào để thêm một dấu phân cách giữa mỗi phần tử của ListView?
**Mức độ:** `Mid-level`

ListView.separated() được thiết kế đặc biệt để hiển thị dấu phân cách giữa các phần tử. Ngoài itemBuilder, nó còn nhận một separatorBuilder, cho phép bạn định nghĩa một widget tùy chỉnh (như Divider) giữa mỗi phần tử. Cách tiếp cận này gọn gàng hơn so với việc thêm thủ công các dấu phân cách trong itemBuilder.

### #146. Làm thế nào để tạo một ListView ngang trong Flutter?
**Mức độ:** `Mid-level`

Tham số scrollDirection cho phép bạn xác định hướng cuộn. Theo mặc định, nó được đặt thành Axis.vertical để cuộn dọc. Bằng cách đặt nó thành Axis.horizontal, danh sách sẽ cuộn ngang. Tham số này hoạt động với tất cả các constructor của ListView (ListView, ListView.builder, ListView.separated).

### #147. Vai trò của tham số shrinkWrap trong một ListView là gì?
**Mức độ:** `Mid-level`

Theo mặc định, một ListView chiếm toàn bộ chiều cao có sẵn. Với shrinkWrap: true, ListView sẽ thay đổi kích thước để khớp với kích thước nội dung của nó. Điều này hữu ích khi một ListView được lồng bên trong một widget có thể cuộn khác. Cảnh báo: shrinkWrap vô hiệu hóa việc ảo hóa, điều này có thể ảnh hưởng đến hiệu năng với các danh sách dài.

### #148. Nên sử dụng hàm khởi tạo GridView nào để tạo lưới với số cột cố định?
**Mức độ:** `Mid-level`

GridView.count() là hàm khởi tạo lý tưởng để tạo lưới với số cột cố định thông qua tham số crossAxisCount. Nó đơn giản để sử dụng và phù hợp với các trường hợp số cột là cố định. Đối với số cột động dựa trên chiều rộng màn hình, GridView.extent() với maxCrossAxisExtent sẽ phù hợp hơn.

### #149. Sự khác biệt giữa GridView.count() và GridView.extent() là gì?
**Mức độ:** `Mid-level`

GridView.count() xác định số cột cố định bằng crossAxisCount, bất kể kích thước màn hình. GridView.extent() xác định chiều rộng tối đa cho mỗi phần tử bằng maxCrossAxisExtent, và số cột tự động điều chỉnh dựa trên không gian khả dụng. Do đó, GridView.extent() được ưu tiên cho thiết kế responsive.

### #150. Làm thế nào để triển khai lưới với lazy loading cho lượng dữ liệu lớn?
**Mức độ:** `Mid-level`

GridView.builder() là hàm khởi tạo được tối ưu cho các danh sách lớn vì nó sử dụng lazy loading. Giống như ListView.builder(), nó chỉ xây dựng các phần tử hiển thị trên màn hình. Nó cần một gridDelegate (như SliverGridDelegateWithFixedCrossAxisCount) để xác định bố cục lưới, và itemBuilder để xây dựng từng phần tử.

### #151. Mục đích của ScrollController trong một ListView là gì?
**Mức độ:** `Mid-level`

ScrollController cho phép điều khiển việc cuộn của ListView theo phương thức lập trình. Nó cung cấp các phương thức như jumpTo() để di chuyển tức thì và animateTo() để di chuyển có hiệu ứng. Nó cũng cho phép đọc vị trí hiện tại qua offset và lắng nghe các sự kiện cuộn. Nó rất cần thiết để triển khai các tính năng như 'cuộn lên đầu'.

### #152. Nên sử dụng phương thức nào của ScrollController để tạo hiệu ứng cuộn đến một vị trí cụ thể?
**Mức độ:** `Mid-level`

Phương thức animateTo() cho phép cuộn đến một vị trí với hiệu ứng mượt mà. Nó nhận offset đích, thời lượng hiệu ứng và đường cong hiệu ứng làm tham số. So sánh với nó, jumpTo() di chuyển tức thì mà không có hiệu ứng. Để có trải nghiệm người dùng tốt, animateTo() thường được ưu tiên.

### #153. Làm thế nào để triển khai 'pull-to-refresh' trên một ListView trong Flutter?
**Mức độ:** `Mid-level`

Widget RefreshIndicator bao quanh một ListView cho phép triển khai pull-to-refresh. Callback onRefresh phải trả về một Future hoàn tất khi việc làm mới kết thúc. Chỉ báo tải Material Design tự động xuất hiện khi người dùng kéo xuống từ phía trên cùng của danh sách.

### #154. Vấn đề gì có thể xảy ra khi sử dụng shrinkWrap: true trên một ListView dài?
**Mức độ:** `Mid-level`

Với shrinkWrap: true, ListView phải tính toán tổng kích thước của tất cả các phần tử con, điều này vô hiệu hóa cơ chế ảo hóa. Tất cả widget được dựng ngay lập tức trong bộ nhớ, kể cả những widget nằm ngoài màn hình. Đối với danh sách 10000 phần tử, điều này có thể gây ra các vấn đề về hiệu năng đáng kể và tiêu thụ bộ nhớ quá mức.

### #155. Làm thế nào để phát hiện khi người dùng đã cuộn đến cuối một ListView để tải thêm dữ liệu?
**Mức độ:** `Mid-level`

Bằng cách thêm một listener vào ScrollController, có thể kiểm tra xem position hiện tại đã đạt đến maxScrollExtent hay chưa. Kỹ thuật này là nền tảng của infinite scroll. Khi position.pixels >= position.maxScrollExtent, người dùng đã đạt đến cuối danh sách và có thể kích hoạt việc tải dữ liệu bổ sung.

### #156. Nên dùng widget nào để kết hợp một ListView và GridView trong cùng một vùng cuộn?
**Mức độ:** `Mid-level`

CustomScrollView cho phép kết hợp các loại sliver khác nhau trong một vùng chứa cuộn được duy nhất. SliverList và SliverGrid có thể được dùng cùng nhau, chia sẻ cùng một vùng cuộn. Cách này hiệu quả hơn việc lồng một ListView trong một Column với shrinkWrap, vì cơ chế ảo hóa được giữ lại cho tất cả các sliver.

### #157. Vai trò của SliverChildBuilderDelegate trong một CustomScrollView là gì?
**Mức độ:** `Mid-level`

SliverChildBuilderDelegate được dùng cùng SliverList để dựng các phần tử con theo nhu cầu (lazy loading). Nó hoạt động giống itemBuilder của ListView.builder(). Delegate quản lý việc tạo và tái sử dụng widget, tối ưu hóa hiệu năng. Nó nhận một builder và một childCount tùy chọn để giới hạn số lượng phần tử.

### #158. Làm thế nào để tối ưu hóa hiệu suất của ListView với các phần tử phức tạp?
**Mức độ:** `Mid-level`

Sử dụng const constructors cho các widget tĩnh giúp tránh việc tái tạo không cần thiết khi rebuild. Keys cho phép framework nhận diện và tái sử dụng các widget hiện có. Kết hợp điều này với ListView.builder() để lazy loading sẽ tối đa hóa hiệu suất. Tránh tạo đối tượng trong build và ưu tiên caching dữ liệu.

### #159. Tham số nào của GridView xác định khoảng cách giữa các phần tử trên trục chính?
**Mức độ:** `Mid-level`

mainAxisSpacing xác định khoảng cách giữa các phần tử trên trục chính (mặc định là dọc). crossAxisSpacing xác định khoảng cách giữa các cột. Các tham số này có sẵn trên tất cả các constructor của GridView và cho phép tùy chỉnh giao diện lưới mà không cần bọc mỗi phần tử trong một Padding.

### #160. Làm thế nào để kiểm soát tỷ lệ chiều rộng/chiều cao của các phần tử trong GridView?
**Mức độ:** `Mid-level`

Tham số childAspectRatio xác định tỷ lệ giữa chiều rộng và chiều cao của mỗi ô. Giá trị 1.0 tạo ra các ô vuông, 2.0 tạo ra các ô rộng gấp đôi chiều cao. Tham số này rất quan trọng để tạo các lưới có tỷ lệ nhất quán, đặc biệt là cho các thư viện ảnh.

### #161. Ưu điểm của NestedScrollView so với một ListView đơn giản là gì?
**Mức độ:** `Mid-level`

NestedScrollView cho phép phối hợp cuộn giữa một header (như SliverAppBar) và một body có thể cuộn (như ListView hoặc TabBarView). Header có thể thu gọn hoặc mở rộng dựa trên việc cuộn của body. Nó lý tưởng cho các thiết kế có app bar linh hoạt hoặc các tab với nội dung có thể cuộn độc lập.

### #162. Nên sử dụng widget nào để lắng nghe các thông báo cuộn mà không cần ScrollController?
**Mức độ:** `Mid-level`

NotificationListener<ScrollNotification> cho phép chặn các thông báo cuộn lan truyền lên qua cây widget. Cách tiếp cận này hữu ích khi bạn không có quyền truy cập vào ScrollController hoặc để lắng nghe các sự kiện cuộn từ widget cha. Các thông báo bao gồm ScrollStartNotification, ScrollUpdateNotification và ScrollEndNotification.

### #163. Vai trò của tham số physics trong ListView là gì?
**Mức độ:** `Mid-level`

Tham số physics kiểm soát hành vi cuộn của danh sách. BouncingScrollPhysics tạo hiệu ứng nảy của iOS, ClampingScrollPhysics tạo hiệu ứng dừng đột ngột của Android. NeverScrollableScrollPhysics vô hiệu hóa hoàn toàn việc cuộn, hữu ích cho các danh sách lồng nhau. AlwaysScrollableScrollPhysics buộc cuộn ngay cả khi nội dung nhỏ hơn viewport.

### #164. Làm thế nào để khắc phục lỗi 'Viewport was given unbounded height' với ListView trong Column?
**Mức độ:** `Mid-level`

Lỗi này xảy ra vì Column không ràng buộc chiều cao của các phần tử con và ListView cố gắng lấy chiều cao vô hạn. Giải pháp là sử dụng Expanded hoặc Flexible để cấp cho ListView một chiều cao bị ràng buộc. Một cách khác là shrinkWrap: true hoạt động nhưng vô hiệu hóa ảo hóa và ảnh hưởng đến hiệu suất.

### #165. Widget nào cho phép hiển thị một header cố định theo sau là nội dung có thể cuộn trong CustomScrollView?
**Mức độ:** `Mid-level`

SliverAppBar trong CustomScrollView cho phép tạo một header có thể giữ cố định (pinned: true) hoặc thu gọn khi cuộn (floating: true). Kết hợp với flexibleSpace, nó mang lại hiệu ứng parallax và thu gọn. SliverToBoxAdapter cho phép thêm bất kỳ widget không phải sliver nào làm header tĩnh.

### #166. Làm thế nào để sử dụng Keys đúng cách trong ListView để tối ưu hiệu suất khi sắp xếp lại?
**Mức độ:** `Mid-level`

Gán một Key duy nhất cho mỗi phần tử (như ValueKey dựa trên id) cho phép framework nhận diện các widget khi sắp xếp lại. Không có Key, Flutter sẽ xây dựng lại tất cả widget một cách không cần thiết. ObjectKey sử dụng danh tính đối tượng, UniqueKey tạo một khóa duy nhất ở mỗi lần build (tránh dùng cho danh sách).

### #167. Làm thế nào để triển khai một danh sách với các phần được nhóm (như danh sách liên hệ theo chữ cái)?
**Mức độ:** `Mid-level`

CustomScrollView với nhiều SliverList cho phép tạo các phần. Mỗi phần có thể có một SliverToBoxAdapter cho header và một SliverList cho các phần tử. Một cách khác là dùng package grouped_list_view hoặc tạo một cấu trúc dữ liệu phẳng với các phần tử header và nội dung riêng biệt trong một ListView.builder() duy nhất.
