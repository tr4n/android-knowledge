# 12. Gói context

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#228** (`Mid-level`) — Vai trò chính của gói context trong Go là gì?
- **#229** (`Mid-level`) — Hàm nào tạo một context rỗng không có deadline hoặc hủy?
- **#230** (`Mid-level`) — Sự khác biệt giữa context.Background() và context.TODO() là gì?
- **#231** (`Mid-level`) — Làm thế nào để tạo một context có thể hủy thủ công?
- **#232** (`Mid-level`) — Channel nào cho phép phát hiện việc hủy một context?
- **#233** (`Mid-level`) — Tại sao truyền context.Context làm tham số đầu tiên của hàm?
- **#234** (`Mid-level`) — Làm thế nào để tạo một context hết hạn sau một khoảng trễ cụ thể?
- **#235** (`Mid-level`) — Sự khác biệt giữa context.WithTimeout và context.WithDeadline là gì?
- **#236** (`Mid-level`) — ctx.Err() trả về gì khi một context bị hủy?
- **#237** (`Mid-level`) — Làm thế nào để kiểm tra việc hủy đúng cách trong một vòng lặp dài?
- **#238** (`Mid-level`) — Điều gì xảy ra nếu một context cha bị hủy?
- **#239** (`Mid-level`) — Làm thế nào để lấy deadline của một context nếu nó có?
- **#240** (`Mid-level`) — Tại sao luôn gọi hàm cancel ngay cả khi context hoàn tất bình thường?
- **#241** (`Mid-level`) — Làm thế nào để lan truyền một context qua nhiều lệnh gọi hàm?
- **#242** (`Mid-level`) — Hành vi của Done() trên một context.Background() là gì?
- **#243** (`Mid-level`) — Khi nào nên dùng context.WithValue để lưu trữ dữ liệu?
- **#244** (`Mid-level`) — Làm thế nào để lấy một giá trị đã lưu bằng context.WithValue?
- **#245** (`Mid-level`) — Tại sao không nên lưu một context trong một struct?
- **#246** (`Mid-level`) — Làm thế nào để kiểm thử mã phụ thuộc vào một context có timeout?
- **#247** (`Mid-level`) — Tác động về hiệu năng của việc tạo nhiều context dẫn xuất là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #228. Vai trò chính của gói context trong Go là gì?
**Mức độ:** `Mid-level`

Gói context cho phép quản lý timeout, hủy và deadline một cách nhất quán trên toàn bộ chuỗi gọi. Điều này ngăn các goroutine zombie tiếp tục chạy khi kết quả của chúng không còn cần thiết. Luôn truyền context làm tham số đầu tiên và thường xuyên kiểm tra Done() trong các thao tác dài để tôn trọng việc hủy.

### #229. Hàm nào tạo một context rỗng không có deadline hoặc hủy?
**Mức độ:** `Mid-level`

context.Background() trả về một context rỗng, không thể hủy, không có deadline hoặc giá trị. Nó đóng vai trò là điểm khởi đầu để tạo các context dẫn xuất và thường được dùng trong main, khởi tạo hoặc kiểm thử. Không bao giờ dùng nil làm context vì nó gây panic khi truy cập các phương thức.

### #230. Sự khác biệt giữa context.Background() và context.TODO() là gì?
**Mức độ:** `Mid-level`

context.TODO() đóng vai trò placeholder khi context phù hợp chưa rõ ràng hoặc chưa có sẵn trong quá trình phát triển. context.Background() được dùng cho các điểm vào thực sự như main hoặc các handler HTTP. Cả hai giống nhau về mặt chức năng nhưng TODO() ghi lại một ý định tạm thời cần được thay thế sau này.

### #231. Làm thế nào để tạo một context có thể hủy thủ công?
**Mức độ:** `Mid-level`

context.WithCancel(parent) trả về một context dẫn xuất và một hàm cancel. Gọi cancel() kích hoạt việc đóng channel Done() và lan truyền việc hủy đến tất cả các context con. Luôn gọi cancel() ngay cả khi context hoàn tất bình thường để giải phóng tài nguyên, thường thông qua defer cancel() ngay sau khi tạo.

### #232. Channel nào cho phép phát hiện việc hủy một context?
**Mức độ:** `Mid-level`

Channel Done() đóng lại khi context bị hủy, hết hạn hoặc đạt đến deadline của nó. Dùng select để kiểm tra Done() trong vòng lặp hoặc thao tác dài. Không bao giờ gửi dữ liệu vào Done(), chỉ đọc nó. Channel này chỉ đọc và trả về nil nếu context không bao giờ có thể bị hủy.

### #233. Tại sao truyền context.Context làm tham số đầu tiên của hàm?
**Mức độ:** `Mid-level`

Quy ước Go khuyến nghị context làm tham số đầu tiên để nhất quán về mặt thị giác và tạo thuận lợi cho việc lan truyền hủy. Điều này làm rõ rằng một hàm tôn trọng timeout và có thể bị gián đoạn. Các phương thức đặt context sau receiver nhưng trước các tham số khác để duy trì quy ước này.

### #234. Làm thế nào để tạo một context hết hạn sau một khoảng trễ cụ thể?
**Mức độ:** `Mid-level`

context.WithTimeout(parent, duration) tạo một context tự động hủy sau khoảng thời gian được chỉ định. Nó cũng trả về một hàm cancel để gọi nhằm giải phóng tài nguyên nếu thao tác hoàn tất trước timeout. Ưu tiên WithTimeout hơn WithDeadline khi suy nghĩ theo khoảng thời gian tương đối thay vì thời gian tuyệt đối.

### #235. Sự khác biệt giữa context.WithTimeout và context.WithDeadline là gì?
**Mức độ:** `Mid-level`

WithTimeout chấp nhận một khoảng thời gian tương đối (5 giây) trong khi WithDeadline chấp nhận một thời gian tuyệt đối (time.Time). WithTimeout được triển khai bằng cách gọi WithDeadline với time.Now().Add(duration). Dùng WithTimeout cho các khoảng thời gian logic và WithDeadline khi bạn đã có một thời gian tuyệt đối được tính toán hoặc nhận từ một API bên ngoài.

### #236. ctx.Err() trả về gì khi một context bị hủy?
**Mức độ:** `Mid-level`

ctx.Err() trả về context.Canceled nếu context bị hủy thủ công qua cancel(), hoặc context.DeadlineExceeded nếu timeout hay deadline bị vượt quá. Nó trả về nil nếu context vẫn còn hoạt động. Phương thức này cho phép phân biệt việc hủy bình thường với timeout để điều chỉnh log hoặc xử lý lỗi.

### #237. Làm thế nào để kiểm tra việc hủy đúng cách trong một vòng lặp dài?
**Mức độ:** `Mid-level`

Sử dụng select với một case trên ctx.Done() trong vòng lặp cho phép thoát nhanh khi context bị hủy. default cho phép tiếp tục xử lý nếu không phát hiện việc hủy. Cách tiếp cận không chặn này tránh làm chậm vòng lặp trong khi vẫn tôn trọng việc hủy. Kiểm tra mỗi vòng lặp hoặc mỗi N vòng lặp tùy theo thời lượng.

### #238. Điều gì xảy ra nếu một context cha bị hủy?
**Mức độ:** `Mid-level`

Hủy một context cha sẽ tự động lan truyền việc hủy đến tất cả các context con và hậu duệ của nó. Chuỗi lan truyền này đảm bảo không có goroutine nào bị bỏ rơi. Ngược lại, hủy một context con không bao giờ ảnh hưởng đến context cha hoặc các con khác. Hệ thống phân cấp này cho phép quản lý timeout chi tiết ở các cấp độ khác nhau.

### #239. Làm thế nào để lấy deadline của một context nếu nó có?
**Mức độ:** `Mid-level`

Phương thức ctx.Deadline() trả về hai giá trị: một time.Time đại diện cho deadline và một boolean cho biết deadline có tồn tại hay không. Nếu boolean là false, context không có deadline. Thông tin này cho phép điều chỉnh timeout của các thao tác con hoặc ghi log thời gian còn lại trước khi hết hạn.

### #240. Tại sao luôn gọi hàm cancel ngay cả khi context hoàn tất bình thường?
**Mức độ:** `Mid-level`

Gọi cancel giải phóng các tài nguyên liên quan đến context như các timer nội bộ và ngăn rò rỉ bộ nhớ. Ngay cả khi timeout hết hạn tự nhiên, các cấu trúc nội bộ vẫn tồn tại cho đến khi gọi cancel một cách rõ ràng. Quy ước khuyến nghị defer cancel() ngay sau khi tạo context để đảm bảo dọn dẹp trong mọi trường hợp.

### #241. Làm thế nào để lan truyền một context qua nhiều lệnh gọi hàm?
**Mức độ:** `Mid-level`

Truyền cùng một context làm tham số cho mỗi hàm con sẽ tự động lan truyền việc hủy và timeout. Tránh lưu trữ context trong các struct vì điều đó ngăn việc thay đổi context theo từng lệnh gọi. Mỗi hàm có thể tạo một context con với timeout ngắn hơn nếu cần, từ đó tạo ra một hệ thống phân cấp timeout.

### #242. Hành vi của Done() trên một context.Background() là gì?
**Mức độ:** `Mid-level`

context.Background() trả về một context không bao giờ bị hủy, nên Done() trả về nil thay vì một channel. Việc cố đọc trên nil sẽ chặn vô thời hạn, điều này là đúng vì context này sẽ không bao giờ báo hiệu hủy. Luôn tạo các context dẫn xuất có timeout hoặc hủy cho các thao tác thực tế thay vì dùng Background trực tiếp.

### #243. Khi nào nên dùng context.WithValue để lưu trữ dữ liệu?
**Mức độ:** `Mid-level`

Chỉ dùng WithValue cho siêu dữ liệu phạm vi yêu cầu như trace ID, user ID hoặc request ID đi xuyên qua các lớp mà không phải là tham số tường minh. Không bao giờ lưu trữ tham số chức năng, cấu hình hoặc phụ thuộc. Ưu tiên tham số hàm để rõ ràng hơn. Khóa nên là kiểu không xuất (unexported) để tránh xung đột giữa các package.

### #244. Làm thế nào để lấy một giá trị đã lưu bằng context.WithValue?
**Mức độ:** `Mid-level`

Phương thức ctx.Value(key) trả về interface{} cần được ép kiểu (assert) sang kiểu đúng. Nó trả về nil nếu khóa không tồn tại trong context hoặc các context cha của nó. Luôn kiểm tra nil trước khi ép kiểu để tránh panic. Dùng các kiểu khóa tùy chỉnh không xuất (unexported) để tránh xung đột với các package khác.

### #245. Tại sao không nên lưu một context trong một struct?
**Mức độ:** `Mid-level`

Lưu một context trong một struct sẽ cố định context trong toàn bộ vòng đời của struct, ngăn việc truyền các context khác nhau theo từng lệnh gọi. Điều này phá vỡ việc lan truyền hủy và timeout. Context nên được truyền tường minh cho mỗi phương thức để cho phép các timeout khác nhau tùy theo bên gọi. Ngoại lệ hiếm: các struct có vòng đời rất ngắn trong một yêu cầu duy nhất.

### #246. Làm thế nào để kiểm thử mã phụ thuộc vào một context có timeout?
**Mức độ:** `Mid-level`

Tạo một context có timeout rất ngắn trong các bài kiểm thử cho phép nhanh chóng xác minh hành vi hủy mà không làm chậm bộ kiểm thử. Dùng context.WithTimeout với 1ms hoặc 10ms để buộc hết hạn. Để kiểm thử đường đi bình thường, dùng context.Background() hoặc một timeout rất dài. Context tạo thuận lợi cho việc kiểm thử bằng cách cô lập hành vi hủy.

### #247. Tác động về hiệu năng của việc tạo nhiều context dẫn xuất là gì?
**Mức độ:** `Mid-level`

Tạo các context dẫn xuất là một thao tác nhẹ với cấp phát tối thiểu. Các context tạo thành một danh sách liên kết bất biến, trong đó mỗi context dẫn xuất trỏ về context cha của nó. Tác động là không đáng kể so với lợi ích của việc lan truyền hủy. Đừng ngần ngại tạo các context con với timeout cụ thể cho mỗi thao tác để quản lý chi tiết.
