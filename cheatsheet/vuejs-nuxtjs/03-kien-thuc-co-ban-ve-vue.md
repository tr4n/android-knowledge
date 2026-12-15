# 03. Kiến thức cơ bản về Vue

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#41** (`Junior`) — Vue instance là gì?
- **#42** (`Junior`) — Directive v-bind dùng để làm gì?
- **#43** (`Junior`) — Cú pháp rút gọn của v-bind:href là gì?
- **#44** (`Junior`) — Directive v-on dùng để làm gì?
- **#45** (`Junior`) — Cú pháp viết tắt của v-on:click là gì?
- **#46** (`Junior`) — Directive nào cho phép hiển thị một phần tử theo điều kiện?
- **#47** (`Junior`) — Mục đích của directive v-for là gì?
- **#48** (`Junior`) — Sự khác biệt giữa v-if và v-show là gì?
- **#49** (`Junior`) — Tại sao bạn nên luôn thêm thuộc tính key khi dùng v-for?
- **#50** (`Junior`) — computed property là gì?
- **#51** (`Junior`) — Khi nào nên dùng computed property thay vì method?
- **#52** (`Junior`) — watcher là gì?
- **#53** (`Junior`) — Khi nào nên dùng watcher thay vì computed property?
- **#54** (`Junior`) — Directive v-model làm gì?
- **#55** (`Junior`) — Làm thế nào để tạo một instance Vue và gắn nó vào một phần tử DOM?
- **#56** (`Junior`) — Làm thế nào để hiển thị văn bản thô trong một template Vue mà không diễn giải HTML?
- **#57** (`Junior`) — Đâu là cách làm tốt nhất để xử lý sự kiện trong Vue?
- **#58** (`Junior`) — Điều gì xảy ra nếu nhiều directive v-if được sử dụng trên các phần tử anh em?
- **#59** (`Junior`) — Tại sao bạn nên tránh sử dụng v-if và v-for trên cùng một phần tử?
- **#60** (`Junior`) — Làm thế nào để truyền tham số cho một event handler trong v-on?
- **#61** (`Junior`) — Modifier .prevent làm gì trên một sự kiện?
- **#62** (`Junior`) — Làm thế nào để biến một computed property thành có thể ghi với một setter?

---

## Câu hỏi & Câu trả lời nhanh

### #41. Vue instance là gì?
**Mức độ:** `Junior`

Vue instance là đối tượng được tạo ra bằng cách gọi createApp() để đại diện cho ứng dụng. Đối tượng gốc này chứa toàn bộ dữ liệu reactive, các method và các tùy chọn cấu hình. Nó đóng vai trò là điểm vào để mount ứng dụng lên một phần tử DOM và khởi tạo hệ thống reactivity của Vue.

### #42. Directive v-bind dùng để làm gì?
**Mức độ:** `Junior`

Directive v-bind cho phép gắn (bind) các thuộc tính HTML một cách động vào các biểu thức JavaScript. Nó tính giá trị của biểu thức và tự động cập nhật thuộc tính khi dữ liệu thay đổi. Directive này rất cần thiết để tạo các giao diện reactive, nơi các thuộc tính như src, href, class hoặc disabled phải phản ánh trạng thái của ứng dụng.

### #43. Cú pháp rút gọn của v-bind:href là gì?
**Mức độ:** `Junior`

Cú pháp rút gọn chỉ đơn giản dùng dấu hai chấm theo sau là tên thuộc tính. Ký hiệu rút gọn này rất phổ biến trong các dự án Vue vì nó cải thiện khả năng đọc của mã trong khi vẫn giữ nguyên chính xác chức năng. Nó hoạt động với mọi thuộc tính HTML và thuộc tính tùy chỉnh.

### #44. Directive v-on dùng để làm gì?
**Mức độ:** `Junior`

Directive v-on cho phép lắng nghe các sự kiện DOM và thực thi mã JavaScript để phản hồi. Nó có thể được dùng với bất kỳ sự kiện native nào như click, input, submit, hoặc các sự kiện tùy chỉnh. Directive này là nền tảng để tạo các tương tác người dùng và xử lý logic sự kiện trong các component Vue.

### #45. Cú pháp viết tắt của v-on:click là gì?
**Mức độ:** `Junior`

Cú pháp viết tắt sử dụng ký hiệu a còng theo sau là tên sự kiện. Ký hiệu này được ưa chuộng trong hầu hết các dự án Vue nhờ tính ngắn gọn. Nó hoạt động cho tất cả các sự kiện gốc và tùy chỉnh, giúp mã dễ đọc và dễ bảo trì hơn.

### #46. Directive nào cho phép hiển thị một phần tử theo điều kiện?
**Mức độ:** `Junior`

Directive v-if đánh giá một biểu thức và thêm hoặc xóa phần tử khỏi DOM tùy thuộc vào việc biểu thức là đúng hay sai. Directive này lý tưởng cho các điều kiện hiếm khi thay đổi vì nó thực sự hủy và tạo lại phần tử, điều này có thể tốn kém về hiệu năng nhưng đảm bảo các lifecycle hook được gọi đúng cách.

### #47. Mục đích của directive v-for là gì?
**Mức độ:** `Junior`

Directive v-for cho phép tạo nhiều phần tử DOM bằng cách lặp qua một mảng hoặc đối tượng. Nó tạo một bản sao của template cho mỗi mục trong tập hợp. Directive này rất cần thiết để hiển thị các danh sách động như menu, bảng dữ liệu hoặc thẻ sản phẩm, và luôn phải đi kèm với một thuộc tính key duy nhất để tối ưu hóa việc render.

### #48. Sự khác biệt giữa v-if và v-show là gì?
**Mức độ:** `Junior`

Directive v-if loại bỏ hoàn toàn phần tử khỏi DOM khi điều kiện sai, trong khi v-show chỉ đơn giản sử dụng thuộc tính CSS display:none. Hãy dùng v-if khi điều kiện hiếm khi thay đổi vì việc tạo và hủy phần tử rất tốn kém. Hãy ưu tiên v-show cho các lần chuyển đổi thường xuyên vì thay đổi CSS diễn ra tức thì và ít tốn tài nguyên hơn.

### #49. Tại sao bạn nên luôn thêm thuộc tính key khi dùng v-for?
**Mức độ:** `Junior`

Thuộc tính key cho phép Vue nhận diện duy nhất từng mục trong danh sách để tối ưu hóa các cập nhật DOM. Nếu không có key, Vue sử dụng chiến lược tái sử dụng có thể gây lỗi với trạng thái cục bộ hoặc các component con. Một key duy nhất và ổn định đảm bảo mỗi phần tử được theo dõi chính xác khi thêm, xóa hoặc sắp xếp lại.

### #50. computed property là gì?
**Mức độ:** `Junior`

computed property là một thuộc tính phản ứng được dẫn xuất từ data khác và tự động cập nhật khi các phụ thuộc của nó thay đổi. Nó được lưu vào cache và chỉ được tính toán lại khi cần thiết, giúp cải thiện hiệu suất. computed property lý tưởng cho việc biến đổi dữ liệu, lọc hoặc tính toán dựa trên nhiều nguồn phản ứng.

### #51. Khi nào nên dùng computed property thay vì method?
**Mức độ:** `Junior`

Sử dụng computed property khi kết quả chỉ phụ thuộc vào data phản ứng và có thể được lưu vào cache. computed property chỉ được tính toán lại khi các phụ thuộc của nó thay đổi, không giống như method được thực thi ở mỗi lần render. Do đó, chúng có hiệu suất cao hơn cho các phép tính tốn kém hoặc các biến đổi dữ liệu thường được hiển thị trong template.

### #52. watcher là gì?
**Mức độ:** `Junior`

watcher là một hàm quan sát một data phản ứng cụ thể và thực thi mã khi data đó thay đổi. Không giống như computed property trả về một giá trị dẫn xuất, watcher được dùng để kích hoạt các hiệu ứng phụ như lời gọi API, cập nhật localStorage hoặc hoạt ảnh. Chúng cung cấp nhiều quyền kiểm soát hơn nhưng nên được dùng một cách tiết kiệm.

### #53. Khi nào nên dùng watcher thay vì computed property?
**Mức độ:** `Junior`

Sử dụng watcher khi bạn cần thực thi các hiệu ứng phụ bất đồng bộ hoặc tốn kém để phản hồi một thay đổi của data. Ví dụ, thực hiện lời gọi API khi một trường tìm kiếm thay đổi, lưu vào localStorage hoặc kích hoạt một hoạt ảnh. computed property không thể xử lý bất đồng bộ và chỉ dành cho các biến đổi data đồng bộ.

### #54. Directive v-model làm gì?
**Mức độ:** `Junior`

Directive v-model tạo một liên kết hai chiều giữa một phần tử form và data phản ứng. Nó tự động kết hợp v-bind để hiển thị giá trị và v-on để lắng nghe các thay đổi. Điều này đơn giản hóa rất nhiều việc quản lý form bằng cách tự động đồng bộ giao diện và data mà không cần mã bổ sung.

### #55. Làm thế nào để tạo một instance Vue và gắn nó vào một phần tử DOM?
**Mức độ:** `Junior`

Phương thức createApp tạo một instance ứng dụng Vue mới bằng cách nhận một đối tượng cấu hình. Phương thức mount nhận một bộ chọn CSS hoặc một phần tử DOM và gắn ứng dụng vào phần tử đó. Cách tiếp cận hai bước này cho phép cấu hình ứng dụng với plugin hoặc directive toàn cục trước khi mount.

### #56. Làm thế nào để hiển thị văn bản thô trong một template Vue mà không diễn giải HTML?
**Mức độ:** `Junior`

Dấu ngoặc nhọn kép nội suy văn bản thô bằng cách tự động escape HTML để ngăn chặn các cuộc tấn công XSS. Phương pháp này an toàn nhất để hiển thị nội dung của người dùng. Nếu nội dung chứa các thẻ HTML, chúng sẽ được hiển thị nguyên văn dưới dạng văn bản thay vì được trình duyệt diễn giải.

### #57. Đâu là cách làm tốt nhất để xử lý sự kiện trong Vue?
**Mức độ:** `Junior`

Định nghĩa các method trong đối tượng methods và tham chiếu chúng trong các directive v-on cho phép tách logic khỏi template, cải thiện khả năng đọc và tạo điều kiện cho việc kiểm thử đơn vị. Cách tiếp cận này được ưu tiên hơn các hàm inline vốn khiến template khó bảo trì và ngăn cản việc tái sử dụng mã. Các method cũng có quyền truy cập vào toàn bộ ngữ cảnh của component.

### #58. Điều gì xảy ra nếu nhiều directive v-if được sử dụng trên các phần tử anh em?
**Mức độ:** `Junior`

Mỗi directive v-if được đánh giá độc lập, cho phép hiển thị không, một hoặc nhiều phần tử dựa trên các điều kiện tương ứng của chúng. Để tạo một cấu trúc if-else-if loại trừ lẫn nhau, bạn phải sử dụng v-else-if và v-else, vốn tạo thành một chuỗi với v-if đứng trước. Sự linh hoạt này cho phép quản lý các trường hợp hiển thị phức tạp với nhiều điều kiện độc lập.

### #59. Tại sao bạn nên tránh sử dụng v-if và v-for trên cùng một phần tử?
**Mức độ:** `Junior`

Directive v-for có độ ưu tiên cao hơn v-if, nghĩa là v-if sẽ được đánh giá cho mỗi lần lặp của vòng lặp. Điều này gây ra các vấn đề về hiệu suất và logic. Cách làm tốt nhất là lọc danh sách bằng computed property hoặc đặt v-if trên một phần tử cha hay con để tránh xung đột độ ưu tiên này.

### #60. Làm thế nào để truyền tham số cho một event handler trong v-on?
**Mức độ:** `Junior`

Gọi method như một hàm có dấu ngoặc đơn cho phép truyền các tham số tùy chỉnh. Để truy cập đối tượng event gốc của DOM bên cạnh các tham số tùy chỉnh, bạn phải truyền nó một cách rõ ràng bằng biến đặc biệt $event. Sự linh hoạt này cho phép kết hợp data của component và thông tin của event gốc.

### #61. Modifier .prevent làm gì trên một sự kiện?
**Mức độ:** `Junior`

Modifier .prevent tự động gọi event.preventDefault() để ngăn hành vi mặc định của trình duyệt. Điều này đặc biệt hữu ích cho các biểu mẫu khi bạn cần ngăn tải lại trang lúc gửi, hoặc cho các liên kết khi bạn cần chặn điều hướng. Modifier này giúp mã trở nên khai báo và dễ đọc hơn.

### #62. Làm thế nào để biến một computed property thành có thể ghi với một setter?
**Mức độ:** `Junior`

Định nghĩa một đối tượng với các hàm get và set cho phép tạo một computed property hai chiều. getter trả về giá trị được tính toán giống như một computed property thông thường, trong khi setter cho phép sửa đổi data nguồn khi computed property được gán giá trị. Kỹ thuật này hữu ích để đồng bộ nhiều data phản ứng hoặc tạo các giao diện cấp cao.
