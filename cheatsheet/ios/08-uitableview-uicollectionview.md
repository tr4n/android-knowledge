# 08. UITableView & UICollectionView

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#143** (`Mid-level`) — Mục đích chính của phương thức dequeueReusableCell trong UITableView là gì?
- **#144** (`Mid-level`) — Phương thức nào của UITableViewDataSource trả về số hàng trong một section nhất định?
- **#145** (`Mid-level`) — Lợi ích chính của việc sử dụng UICollectionViewFlowLayout thay vì một layout tùy chỉnh là gì?
- **#146** (`Mid-level`) — Làm thế nào để kết hợp các phương thức numberOfSections và numberOfRowsInSection cho một cấu trúc nhiều phần?
- **#147** (`Mid-level`) — Giao thức nào cung cấp các phương thức để xử lý sự kiện chọn trong UICollectionView?
- **#148** (`Mid-level`) — Lợi ích chính của việc dùng diffable data source (iOS 13+) so với reloadData là gì?
- **#149** (`Mid-level`) — Cơ chế nào tối ưu hóa việc hiển thị danh sách có chiều cao ô thay đổi?
- **#150** (`Mid-level`) — Làm thế nào để quản lý supplementary view (header và footer của section) trong UICollectionView?
- **#151** (`Mid-level`) — Việc không gọi prepareForReuse trong một cell tùy chỉnh gây ra tác động gì?
- **#152** (`Mid-level`) — Vai trò của sizeForItemAt trong UICollectionViewDelegateFlowLayout là gì?
- **#153** (`Mid-level`) — Làm thế nào để kết hợp tableView beginUpdates và endUpdates cho các thay đổi theo lô?
- **#154** (`Mid-level`) — Vấn đề nào có thể xảy ra với việc tái sử dụng cell và các thao tác bất đồng bộ?
- **#155** (`Mid-level`) — Làm thế nào để cấu hình khoảng cách giữa các cell trong UICollectionViewFlowLayout?
- **#156** (`Mid-level`) — Lợi ích của việc triển khai cellForRowAt một cách hiệu quả mà không có logic phức tạp là gì?
- **#157** (`Mid-level`) — Làm thế nào để quản lý các section với header và footer tùy chỉnh trong UITableView?
- **#158** (`Mid-level`) — Lợi ích của việc sử dụng UICollectionViewCompositionalLayout (iOS 13+) là gì?
- **#159** (`Mid-level`) — Việc triển khai numberOfRowsInSection kém ảnh hưởng đến bảng như thế nào?
- **#160** (`Mid-level`) — Làm thế nào để tối ưu hóa việc render một UICollectionView với nội dung không đồng nhất?
- **#161** (`Mid-level`) — Vai trò của didSelectRowAt so với willSelectRowAt là gì?
- **#162** (`Mid-level`) — Làm thế nào để kết hợp UITableView và UICollectionView trong cùng một view?
- **#163** (`Mid-level`) — Lợi ích của việc sử dụng một subclass UITableViewCell tùy chỉnh là gì?
- **#164** (`Mid-level`) — Làm thế nào để triển khai pull-to-refresh trong UITableView?
- **#165** (`Mid-level`) — Lợi ích của việc triển khai willDisplay và didEndDisplaying là gì?
- **#166** (`Mid-level`) — Làm thế nào để quản lý accessory view trong các ô UITableView?
- **#167** (`Mid-level`) — Việc triển khai rowHeight thay vì heightForRowAt có tác động gì?

---

## Câu hỏi & Câu trả lời nhanh

### #143. Mục đích chính của phương thức dequeueReusableCell trong UITableView là gì?
**Mức độ:** `Mid-level`

Phương thức dequeueReusableCell lấy một cell có thể tái sử dụng từ pool tái chế. Điều này tối ưu hóa bộ nhớ bằng cách tái sử dụng các cell ngoài màn hình thay vì liên tục tạo các instance mới. Điều này rất quan trọng để duy trì hiệu suất mượt mà khi cuộn.

### #144. Phương thức nào của UITableViewDataSource trả về số hàng trong một section nhất định?
**Mức độ:** `Mid-level`

Phương thức tableView(_:numberOfRowsInSection:) của protocol UITableViewDataSource trả về số hàng cho mỗi section. Nó được UITableView gọi để tính tổng chiều cao và quản lý việc tái chế cell. Phương thức này bắt buộc phải triển khai.

### #145. Lợi ích chính của việc sử dụng UICollectionViewFlowLayout thay vì một layout tùy chỉnh là gì?
**Mức độ:** `Mid-level`

UICollectionViewFlowLayout cung cấp một layout dạng lưới được dựng sẵn và tối ưu, tự động xử lý khoảng cách, căn chỉnh và xuống dòng của cell. Nó giúp tránh việc triển khai logic layout phức tạp và có thể tùy chỉnh cao thông qua các thuộc tính như minimumLineSpacing, itemSize và sectionInset.

### #146. Làm thế nào để kết hợp các phương thức numberOfSections và numberOfRowsInSection cho một cấu trúc nhiều phần?
**Mức độ:** `Mid-level`

Triển khai numberOfSections(in:) để trả về tổng số phần, sau đó tableView(_:numberOfRowsInSection:) để trả về số hàng cho mỗi phần bằng tham số section. Điều này tạo ra một phân cấp có cấu trúc với lượng dữ liệu khác nhau cho từng phần.

### #147. Giao thức nào cung cấp các phương thức để xử lý sự kiện chọn trong UICollectionView?
**Mức độ:** `Mid-level`

Giao thức UICollectionViewDelegate cung cấp các phương thức để xử lý tương tác với ô, bao gồm collectionView(_:didSelectItemAt:) để phát hiện việc chọn và collectionView(_:didDeselectItemAt:) cho việc bỏ chọn. Giao thức này tách biệt với data source và tập trung vào tương tác của người dùng. Nó phải được gán cho thuộc tính delegate của collection view.

### #148. Lợi ích chính của việc dùng diffable data source (iOS 13+) so với reloadData là gì?
**Mức độ:** `Mid-level`

Diffable data source tự động tính toán sự khác biệt giữa trạng thái dữ liệu cũ và mới, sau đó chỉ áp dụng những thay đổi cần thiết kèm hoạt ảnh. Cách này hiệu quả hơn reloadData vốn vẽ lại toàn bộ, và ngăn các lỗi liên quan đến IndexPath do chỉnh sửa thủ công.

### #149. Cơ chế nào tối ưu hóa việc hiển thị danh sách có chiều cao ô thay đổi?
**Mức độ:** `Mid-level`

Dùng estimatedRowHeight với một giá trị ước lượng và triển khai tableView(_:heightForRowAt:) để trả về chiều cao chính xác. Điều này cho phép UITableView ước tính chiều cao cuộn mà không cần tính chính xác từng chiều cao trước, cải thiện hiệu suất tải ban đầu.

### #150. Làm thế nào để quản lý supplementary view (header và footer của section) trong UICollectionView?
**Mức độ:** `Mid-level`

Đăng ký supplementary view bằng registerSupplementaryView forElementKind:withReuseIdentifier:, sau đó triển khai viewForSupplementaryElementOfKind:atIndexPath: trong data source. UICollectionViewFlowLayout hỗ trợ sẵn header và footer của section.

### #151. Việc không gọi prepareForReuse trong một cell tùy chỉnh gây ra tác động gì?
**Mức độ:** `Mid-level`

Nếu không triển khai prepareForReuse, dữ liệu của cell trước đó vẫn hiển thị khi tái sử dụng. Điều này tạo ra lỗi hiển thị khi ảnh, văn bản hoặc trạng thái cũ xuất hiện trong giây lát trước khi được thay thế. prepareForReuse đặt lại trạng thái của cell cho lần sử dụng mới.

### #152. Vai trò của sizeForItemAt trong UICollectionViewDelegateFlowLayout là gì?
**Mức độ:** `Mid-level`

Phương thức collectionView(_:layout:sizeForItemAt:) trả về kích thước cụ thể (chiều rộng và chiều cao) cho mỗi cell. Nó cho phép thay đổi kích thước cell dựa trên vị trí hoặc nội dung, mang lại sự linh hoạt vượt ra ngoài kích thước đồng nhất được xác định bởi itemSize của layout.

### #153. Làm thế nào để kết hợp tableView beginUpdates và endUpdates cho các thay đổi theo lô?
**Mức độ:** `Mid-level`

Bao các lệnh gọi insertRows, deleteRows và reloadRows giữa beginUpdates và endUpdates. Cách này nhóm các thay đổi vào một giao dịch đồ họa duy nhất với các hoạt ảnh được đồng bộ và duy trì tính nhất quán của IndexPath. Nếu không có chúng, mỗi thay đổi sẽ áp dụng hoạt ảnh riêng biệt.

### #154. Vấn đề nào có thể xảy ra với việc tái sử dụng cell và các thao tác bất đồng bộ?
**Mức độ:** `Mid-level`

Một hình ảnh được tải bất đồng bộ cho cell A có thể hiển thị trong cell B được tái sử dụng nếu cell đó được dùng lại trước khi quá trình tải hoàn tất. Cell B sẽ hiển thị hình ảnh của A. Hãy giải quyết bằng cách hủy các thao tác trong prepareForReuse hoặc kiểm tra IndexPath trước khi cập nhật giao diện.

### #155. Làm thế nào để cấu hình khoảng cách giữa các cell trong UICollectionViewFlowLayout?
**Mức độ:** `Mid-level`

Dùng minimumLineSpacing cho khoảng cách giữa các hàng và minimumInteritemSpacing cho khoảng cách ngang giữa các cell. Tùy chọn, cấu hình sectionInset để thêm khoảng trống xung quanh toàn bộ section. Những thuộc tính này mang lại khả năng kiểm soát bố cục tinh tế mà không cần mã phức tạp.

### #156. Lợi ích của việc triển khai cellForRowAt một cách hiệu quả mà không có logic phức tạp là gì?
**Mức độ:** `Mid-level`

cellForRowAt được gọi thường xuyên trong khi cuộn. Giữ phương thức này đơn giản và nhanh (chỉ cấu hình nội dung cell) giúp tránh tình trạng cuộn bị chậm. Logic nghiệp vụ phức tạp nên nằm trong controller hoặc trình quản lý dữ liệu, không phải trong cellForRowAt.

### #157. Làm thế nào để quản lý các section với header và footer tùy chỉnh trong UITableView?
**Mức độ:** `Mid-level`

Triển khai tableView(_:viewForHeaderInSection:) và tableView(_:viewForFooterInSection:) để trả về UIView tùy chỉnh. Kết hợp với các phương thức height để kiểm soát kích thước. Cách này thay thế các phương thức dựa trên chuỗi (titleForHeaderInSection).

### #158. Lợi ích của việc sử dụng UICollectionViewCompositionalLayout (iOS 13+) là gì?
**Mức độ:** `Mid-level`

UICollectionViewCompositionalLayout cho phép tạo các bố cục nhiều phần phức tạp với các phần có bố cục khác nhau. Khác với FlowLayout áp dụng bố cục đồng nhất, CompositionalLayout mang lại sự linh hoạt tối đa cho các giao diện hiện đại với các phần kiểu Pinterest, lưới thích ứng, v.v.

### #159. Việc triển khai numberOfRowsInSection kém ảnh hưởng đến bảng như thế nào?
**Mức độ:** `Mid-level`

Triển khai không đúng (trả về các số khác nhau trong các lần gọi tiếp theo) gây ra sự cố khi cuộn hoặc tạo hoạt ảnh. UITableView lưu cache tổng chiều cao và nếu số lượng thay đổi mà không cập nhật, các IndexPath trở nên không hợp lệ, gây ra lỗi vượt giới hạn hoặc vấn đề hiển thị.

### #160. Làm thế nào để tối ưu hóa việc render một UICollectionView với nội dung không đồng nhất?
**Mức độ:** `Mid-level`

Đăng ký nhiều loại ô với các định danh tái sử dụng riêng biệt và triển khai cellForItemAt để trả về đúng loại dựa trên dữ liệu. Sử dụng supplementary views cho header/footer. Đối với các bố cục phức tạp, nên dùng CompositionalLayout vì nó xử lý tính không đồng nhất một cách tự nhiên.

### #161. Vai trò của didSelectRowAt so với willSelectRowAt là gì?
**Mức độ:** `Mid-level`

willSelectRowAt được gọi trước khi chọn và có thể trả về nil để ngăn việc chọn. didSelectRowAt được gọi sau khi xác nhận và kích hoạt các hành động. willSelectRowAt cung cấp khả năng kiểm soát trước khi chọn, trong khi didSelectRowAt xử lý phản hồi đối với lựa chọn đã được xác nhận.

### #162. Làm thế nào để kết hợp UITableView và UICollectionView trong cùng một view?
**Mức độ:** `Mid-level`

Thêm cả hai view làm subview của controller với layout (AutoLayout hoặc Frame). Triển khai các protocol data source và delegate riêng cho từng view. Quản lý tương tác chạm và cuộn: nếu cả hai đều cuộn, hãy sử dụng nested scrolling cẩn thận để tránh xung đột cử chỉ.

### #163. Lợi ích của việc sử dụng một subclass UITableViewCell tùy chỉnh là gì?
**Mức độ:** `Mid-level`

Subclass tùy chỉnh đóng gói cấu hình của các phần tử, cải thiện khả năng bảo trì và tái sử dụng mã. Nó cho phép quản lý các outlet IBOutlet, triển khai prepareForReuse và cấu hình subview ở một nơi thay vì trong cellForRowAt. Điều này giúp mã sạch hơn và dễ kiểm thử hơn.

### #164. Làm thế nào để triển khai pull-to-refresh trong UITableView?
**Mức độ:** `Mid-level`

Thêm một UIRefreshControl vào đầu bảng và kết nối qua addTarget để lắng nghe các thay đổi. Trong handler, làm mới dữ liệu, gọi reloadData hoặc dùng batch updates, sau đó gọi endRefreshing để dừng animation. UIRefreshControl tự động xử lý việc hiển thị spinner.

### #165. Lợi ích của việc triển khai willDisplay và didEndDisplaying là gì?
**Mức độ:** `Mid-level`

willDisplay được gọi ngay trước khi hiển thị một cell (hữu ích để tải dữ liệu lười hoặc thiết lập animation), didEndDisplaying khi nó biến mất (hữu ích để hủy các tác vụ bất đồng bộ, timer). Điều này tối ưu hóa tài nguyên bằng cách kích hoạt/vô hiệu hóa xử lý dựa trên khả năng hiển thị.

### #166. Làm thế nào để quản lý accessory view trong các ô UITableView?
**Mức độ:** `Mid-level`

Cấu hình thuộc tính accessoryView hoặc accessoryType của ô. Các loại định sẵn (disclosure, checkmark, detail) nhanh chóng, nhưng với view tùy chỉnh, hãy gán một UIView cho accessoryView. Các phụ kiện được đặt ở bên phải ô và tự động xử lý khoảng cách cũng như căn chỉnh.

### #167. Việc triển khai rowHeight thay vì heightForRowAt có tác động gì?
**Mức độ:** `Mid-level`

Đặt rowHeight cố định một chiều cao đồng nhất cho tất cả các ô (hiệu suất cao vì UITableView không cần gọi phương thức). heightForRowAt cho phép chiều cao thay đổi theo từng ô nhưng được gọi thường xuyên (hiệu suất thấp hơn). Dùng rowHeight cho danh sách đơn giản, heightForRowAt hoặc estimatedRowHeight cho danh sách phức tạp.
