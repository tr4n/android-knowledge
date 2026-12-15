# 22. Memory Management & ARC

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#416** (`Senior`) — ARC (Automatic Reference Counting) trong iOS là gì?
- **#417** (`Senior`) — Strong reference trong ARC là gì?
- **#418** (`Senior`) — Retain cycle (chu trình giữ tham chiếu) là gì?
- **#419** (`Senior`) — Vai trò của deinit trong quản lý bộ nhớ ARC là gì?
- **#420** (`Senior`) — Sự khác biệt giữa weak reference và unowned reference là gì?
- **#421** (`Senior`) — Nên dùng loại tham chiếu nào để ngăn retain cycle giữa một parent và delegate của nó?
- **#422** (`Senior`) — Làm thế nào để xác định một retain cycle bằng deinit?
- **#423** (`Senior`) — Một strong reference vòng trong closure tạo ra vấn đề gì?
- **#424** (`Senior`) — Trong tình huống nào nên ưu tiên unowned hơn weak trong một capture list?
- **#425** (`Senior`) — Mẫu nào ngăn chặn các retain cycle với block callback?
- **#426** (`Senior`) — Làm thế nào để viết đúng một capture list [weak self] trong closure?
- **#427** (`Senior`) — Một capture list có tác động gì đến việc bắt biến trong một closure?
- **#428** (`Senior`) — Tại sao một escaping closure yêu cầu một capture list với weak self?
- **#429** (`Senior`) — Làm thế nào để quản lý đúng các strong closure trong một property?
- **#430** (`Senior`) — Vấn đề gì có thể xảy ra với [weak self] trong một closure dài?
- **#431** (`Senior`) — Làm thế nào để sử dụng Memory Graph trong Xcode để phân tích các retain cycle?
- **#432** (`Senior`) — Nên dùng công cụ Instruments nào để profile việc sử dụng bộ nhớ?
- **#433** (`Senior`) — Làm thế nào để gỡ lỗi một retain cycle nghi ngờ trong một view controller?
- **#434** (`Senior`) — Tác động về hiệu năng của việc dùng weak thay vì unowned là gì?
- **#435** (`Senior`) — Làm thế nào để tối ưu memory footprint của các closure được lưu trữ?
- **#436** (`Senior`) — Chu trình lớp (class cycle) so với chu trình value type trong ARC là gì?
- **#437** (`Senior`) — Mẫu nâng cao nào kết hợp weak/unowned và capture list cho nhiều đối tượng?

---

## Câu hỏi & Câu trả lời nhanh

### #416. ARC (Automatic Reference Counting) trong iOS là gì?
**Mức độ:** `Senior`

ARC là một cơ chế quản lý bộ nhớ tự động đếm số tham chiếu đến một đối tượng. Trình biên dịch tự động chèn các lệnh gọi retain và release, loại bỏ việc quản lý thủ công. Khi số đếm tham chiếu đạt đến không, đối tượng được giải phóng (deallocated). ARC đơn giản hóa đáng kể việc lập trình iOS bằng cách ngăn chặn các rò rỉ bộ nhớ phổ biến.

### #417. Strong reference trong ARC là gì?
**Mức độ:** `Senior`

Một strong reference làm tăng bộ đếm tham chiếu của đối tượng được trỏ tới. Theo mặc định, tất cả các biến đều là strong reference. Đối tượng vẫn ở trong bộ nhớ miễn là có ít nhất một strong reference trỏ tới nó. Sử dụng quá nhiều strong reference có thể tạo ra các retain cycle ngăn cản việc giải phóng.

### #418. Retain cycle (chu trình giữ tham chiếu) là gì?
**Mức độ:** `Senior`

Một retain cycle xảy ra khi hai hoặc nhiều đối tượng giữ strong reference lẫn nhau. Không đối tượng nào có thể được giải phóng vì mỗi đối tượng ngăn bộ đếm tham chiếu của đối tượng kia đạt đến không. Điều này tạo ra rò rỉ bộ nhớ. Các retain cycle được ngăn chặn bằng cách dùng weak hoặc unowned reference trong các quan hệ vòng.

### #419. Vai trò của deinit trong quản lý bộ nhớ ARC là gì?
**Mức độ:** `Senior`

deinit là một phương thức được gọi tự động ngay trước khi một đối tượng được giải phóng. Nó cho phép dọn dẹp tài nguyên như tệp đang mở, kết nối mạng hoặc timer. deinit không nhận tham số và không trả về gì. Nó hữu ích cho việc chẩn đoán: nếu deinit không thực thi, có khả năng cao là có một retain cycle.

### #420. Sự khác biệt giữa weak reference và unowned reference là gì?
**Mức độ:** `Senior`

weak và unowned đều không làm tăng bộ đếm tham chiếu. weak tự động trở thành nil nếu đối tượng được giải phóng, đòi hỏi kiểm tra optional. unowned giả định đối tượng luôn tồn tại và sẽ crash nếu truy cập sau khi giải phóng. Dùng weak khi đối tượng có thể là nil, unowned khi vòng đời được đảm bảo (ví dụ: quan hệ sở hữu phân cấp).

### #421. Nên dùng loại tham chiếu nào để ngăn retain cycle giữa một parent và delegate của nó?
**Mức độ:** `Senior`

Sử dụng weak reference cho thuộc tính delegate. Parent giữ một strong reference đến delegate, nhưng delegate phải giữ một weak reference ngược lại đến parent để tránh giữ tham chiếu lẫn nhau. Điều này tuân theo mẫu delegate chuẩn của iOS, trong đó chủ sở hữu của delegate không nên bị delegate giữ tham chiếu.

### #422. Làm thế nào để xác định một retain cycle bằng deinit?
**Mức độ:** `Senior`

Triển khai deinit và thêm câu lệnh print hoặc breakpoint để kiểm tra xem nó có được gọi khi đối tượng lẽ ra phải được giải phóng hay không. Nếu deinit không bao giờ được gọi mặc dù đối tượng không còn được dùng, đó là bằng chứng tồn tại retain cycle. Kỹ thuật chẩn đoán này giúp nhanh chóng xác định rò rỉ bộ nhớ trong quá trình phát triển.

### #423. Một strong reference vòng trong closure tạo ra vấn đề gì?
**Mức độ:** `Senior`

Closure mặc định bắt các biến dưới dạng strong. Nếu một closure bắt self và self giữ closure đó, một retain cycle hình thành. self sẽ không bao giờ được giải phóng vì mỗi đối tượng duy trì một tham chiếu mạnh đến đối tượng kia. Đó là lý do dùng capture list với weak hoặc unowned self là thiết yếu cho các closure bất đồng bộ và callback được lưu trữ.

### #424. Trong tình huống nào nên ưu tiên unowned hơn weak trong một capture list?
**Mức độ:** `Senior`

Ưu tiên unowned khi vòng đời chắc chắn, nghĩa là đối tượng được bắt sẽ luôn sống lâu hơn closure. Ví dụ điển hình: một closure trong view controller bắt self, vì view controller sở hữu closure và sống ít nhất cũng lâu như vậy. unowned tránh được chi phí optional và việc kiểm tra nil của weak.

### #425. Mẫu nào ngăn chặn các retain cycle với block callback?
**Mức độ:** `Senior`

Sử dụng capture list với weak self trong closure callback, sau đó kiểm tra optional self trước khi truy cập. Điều này phá vỡ chu trình: chủ sở hữu không giữ closure một cách mạnh, hoặc closure không giữ chủ sở hữu một cách mạnh. Một mẫu phổ biến là dùng typealias cho closure và khai báo các capture một cách rõ ràng ngay từ đầu.

### #426. Làm thế nào để viết đúng một capture list [weak self] trong closure?
**Mức độ:** `Senior`

Khai báo [weak self] trước các tham số của closure: self trở thành một tham chiếu optional yếu. Bên trong, truy cập self dưới dạng optional. Mẫu phổ biến: guard let self = self else return hoặc if let self = self. Điều này làm cho closure an toàn hơn bằng cách kiểm tra self còn tồn tại khi thực thi.

### #427. Một capture list có tác động gì đến việc bắt biến trong một closure?
**Mức độ:** `Senior`

Một capture list rõ ràng kiểm soát cách các biến được bắt (strong, weak, unowned) thay vì mặc định (luôn strong). Nó chỉ ảnh hưởng đến các biến được liệt kê; những biến khác được bắt bình thường. Điều này cho phép độ chi tiết: bắt self dưới dạng weak nhưng các biến khác dưới dạng strong, hoặc bắt giá trị tại thời điểm định nghĩa closure thay vì thời điểm thực thi.

### #428. Tại sao một escaping closure yêu cầu một capture list với weak self?
**Mức độ:** `Senior`

Một escaping closure có thể thực thi sau khi phạm vi gọi kết thúc. Nếu nó bắt self một cách mạnh, nó giữ self trong khi còn tồn tại. Nếu self đã tạo ra closure, một retain cycle sẽ xảy ra. Dùng weak self phá vỡ điều này: self có thể được giải phóng, và closure kiểm tra optional xem self có tồn tại trước khi truy cập.

### #429. Làm thế nào để quản lý đúng các strong closure trong một property?
**Mức độ:** `Senior`

Nếu một class lưu trữ một closure bắt self, hãy dùng capture list [weak self] hoặc [unowned self] trong chính closure đó. Hoặc, đánh dấu property là escaping và ghi chú rằng người gọi phải quản lý các capture. Mẫu được khuyến nghị: dùng typealias cho closure với quy ước đặt tên rõ ràng, triển khai deinit để dọn dẹp.

### #430. Vấn đề gì có thể xảy ra với [weak self] trong một closure dài?
**Mức độ:** `Senior`

Nếu self bị giải phóng trong khi một closure dài đang thực thi, self trở thành nil và closure có thể cố truy cập nil mà không kiểm tra. Điều này có thể gây hành vi bất ngờ hoặc crash tinh vi nếu không xử lý đúng. Giải pháp: dùng guard let self = self else return ở đầu closure, hoặc đánh giá lại xem weak có thực sự cần thiết tùy theo ngữ cảnh.

### #431. Làm thế nào để sử dụng Memory Graph trong Xcode để phân tích các retain cycle?
**Mức độ:** `Senior`

Chạy ứng dụng, sau đó nhấp nút Memory Graph trong Debug Navigator (biểu tượng vuông màu tím). Xcode chụp trạng thái bộ nhớ hiện tại và hiển thị các đối tượng đang sống cùng các tham chiếu của chúng. Các chu trình xuất hiện dưới dạng vòng lặp mũi tên. Các purple warning cho biết các vấn đề được phát hiện. Hình ảnh trực quan này giúp xác định rò rỉ và hiểu mối quan hệ giữa các đối tượng.

### #432. Nên dùng công cụ Instruments nào để profile việc sử dụng bộ nhớ?
**Mức độ:** `Senior`

Công cụ Allocations trong Instruments theo dõi các lần cấp phát và giải phóng theo thời gian thực. Nó hiển thị bộ nhớ đã dùng, các đỉnh sử dụng và lịch sử. Công cụ Leaks phát hiện cụ thể các rò rỉ bộ nhớ. VM Tracker hiển thị việc sử dụng bộ nhớ ảo. Memory Graph trong Xcode đơn giản hơn cho các chu trình, trong khi Instruments cung cấp profiling chi tiết cho các rò rỉ.

### #433. Làm thế nào để gỡ lỗi một retain cycle nghi ngờ trong một view controller?
**Mức độ:** `Senior`

Thêm một print trong deinit của view controller. Điều hướng đến và rời khỏi view, sau đó kiểm tra xem deinit có thực thi không. Nếu không được gọi, có khả năng tồn tại một retain cycle. Dùng Memory Graph để trực quan hóa các tham chiếu. Tìm các closure không có capture list, các delegate mạnh, hoặc các property vòng. Sửa bằng cách dùng weak reference trong các chu trình.

### #434. Tác động về hiệu năng của việc dùng weak thay vì unowned là gì?
**Mức độ:** `Senior`

weak có một chút overhead vì runtime phải duy trì một weak reference table và kiểm tra xem đối tượng còn tồn tại không. unowned không có overhead này. Tuy nhiên, sự khác biệt là không đáng kể trong hầu hết các trường hợp (micro giây). Hãy ưu tiên sự an toàn của weak trừ khi profiling cho thấy đó là một nút thắt cổ chai quan trọng. unowned là một tối ưu hóa vi mô.

### #435. Làm thế nào để tối ưu memory footprint của các closure được lưu trữ?
**Mức độ:** `Senior`

Chỉ bắt các biến cần thiết thay vì toàn bộ self. Dùng các capture rõ ràng trong capture list: [weak self, capturedVariable] thay vì bắt self. Cân nhắc xem một property có thể là nil để giảm cấp phát. Dọn dẹp các closure trong deinit bằng cách đặt chúng thành nil. Profile bằng Allocations để xác định các closure tốn nhiều bộ nhớ.

### #436. Chu trình lớp (class cycle) so với chu trình value type trong ARC là gì?
**Mức độ:** `Senior`

Các value type (struct, enum) không tham gia vào các chu trình ARC vì chúng được sao chép và không dùng đếm tham chiếu. Chỉ có các lớp (tham chiếu) mới có thể tạo ra chu trình. Một struct chứa một strong reference đến một lớp mà lớp đó giữ nó sẽ tạo ra vấn đề, nhưng bản thân struct không nằm trong chu trình. Điều này làm cho value type an toàn hơn cho việc quản lý bộ nhớ.

### #437. Mẫu nâng cao nào kết hợp weak/unowned và capture list cho nhiều đối tượng?
**Mức độ:** `Senior`

Sử dụng một capture list nhiều phần tử: [weak self, weak delegate, unowned service] dựa trên vòng đời ước tính. Sau đó giải nén từng tham chiếu yếu: guard let self = self, let delegate = delegate else return. Điều này kiểm soát chính xác việc giữ tham chiếu của từng đối tượng. Mẫu nâng cao cho các closure phức tạp liên quan đến nhiều phụ thuộc với vòng đời khác nhau.
