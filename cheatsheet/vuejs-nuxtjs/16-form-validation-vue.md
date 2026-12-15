# 16. Form & Validation Vue

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#302** (`Mid-level`) — v-model trong Vue là gì?
- **#303** (`Mid-level`) — Tương đương của v-model khi dùng v-bind và một event listener là gì?
- **#304** (`Mid-level`) — Nên dùng modifier v-model nào để đồng bộ giá trị chỉ sau khi người dùng rời khỏi trường nhập?
- **#305** (`Mid-level`) — Modifier v-model nào tự động chuyển đổi đầu vào thành số?
- **#306** (`Mid-level`) — v-model hoạt động như thế nào với một checkbox đơn?
- **#307** (`Mid-level`) — Làm thế nào để ngăn trang tải lại khi gửi một form Vue?
- **#308** (`Mid-level`) — Sự khác biệt giữa v-model trên một nhóm checkbox và trên một checkbox đơn lẻ là gì?
- **#309** (`Mid-level`) — Những thuộc tính HTML5 nào cho phép xác thực gốc một trường email với độ dài tối thiểu?
- **#310** (`Mid-level`) — Vai trò chính của VeeValidate trong một dự án Vue là gì?
- **#311** (`Mid-level`) — Sự khác biệt chính giữa Zod và Yup trong việc xác thực schema là gì?
- **#312** (`Mid-level`) — Làm thế nào để sử dụng useField của VeeValidate để tạo một trường có xác thực?
- **#313** (`Mid-level`) — Sự khác biệt giữa trạng thái dirty và touched của một trường biểu mẫu là gì?
- **#314** (`Mid-level`) — Khi nào nên ưu tiên xác thực ở cấp biểu mẫu thay vì xác thực ở cấp trường?
- **#315** (`Mid-level`) — Làm thế nào để tạo một trình xác thực tùy chỉnh với Zod để kiểm tra một định dạng cụ thể?
- **#316** (`Mid-level`) — Làm thế nào để triển khai xác thực bất đồng bộ với VeeValidate, ví dụ để kiểm tra tính duy nhất của email?
- **#317** (`Mid-level`) — Làm thế nào để triển khai xác thực xác nhận mật khẩu với Zod?
- **#318** (`Mid-level`) — Làm thế nào để xử lý một form động với các trường có thể thêm và xóa trong VeeValidate?
- **#319** (`Mid-level`) — Làm thế nào để xử lý việc tải lên tệp với xác thực trong một form Vue?
- **#320** (`Mid-level`) — Khi nào nên dùng xác thực lúc blur thay vì sau mỗi lần gõ phím?
- **#321** (`Mid-level`) — Nên áp dụng chiến lược nào để tối ưu hiệu năng xác thực trên một form có nhiều trường?

---

## Câu hỏi & Câu trả lời nhanh

### #302. v-model trong Vue là gì?
**Mức độ:** `Mid-level`

v-model tạo ra two-way binding giữa một phần tử form và dữ liệu reactive. Nó tự động đồng bộ giá trị của input với biến liên quan, loại bỏ nhu cầu viết thủ công binding giá trị và event listener. Directive này là cách tiêu chuẩn để xử lý form trong Vue.

### #303. Tương đương của v-model khi dùng v-bind và một event listener là gì?
**Mức độ:** `Mid-level`

v-model là cú pháp đường (syntactic sugar) cho sự kết hợp của v-bind:value (hoặc :value) để liên kết giá trị và @input để lắng nghe thay đổi. Sự kết hợp này giúp hiểu cách v-model hoạt động bên trong và hữu ích khi cần kiểm soát chi tiết hơn việc cập nhật.

### #304. Nên dùng modifier v-model nào để đồng bộ giá trị chỉ sau khi người dùng rời khỏi trường nhập?
**Mức độ:** `Mid-level`

Modifier .lazy thay đổi hành vi của v-model để lắng nghe sự kiện change thay vì input. Việc đồng bộ diễn ra khi blur thay vì sau mỗi lần gõ phím. Điều này hữu ích để giảm các cập nhật thường xuyên và cải thiện hiệu năng trên các trường có validation tốn kém.

### #305. Modifier v-model nào tự động chuyển đổi đầu vào thành số?
**Mức độ:** `Mid-level`

Modifier .number tự động chuyển đổi giá trị nhập vào thành kiểu số bằng parseFloat. Nếu chuyển đổi thất bại, giá trị gốc được giữ lại. Modifier này thiết yếu cho các trường số vì input HTML luôn trả về chuỗi theo mặc định.

### #306. v-model hoạt động như thế nào với một checkbox đơn?
**Mức độ:** `Mid-level`

Với một checkbox đơn, v-model liên kết một giá trị boolean. Biến là true khi ô được tích và false khi không tích. Các giá trị này có thể được tùy chỉnh bằng thuộc tính true-value và false-value để dùng các kiểu khác ngoài boolean.

### #307. Làm thế nào để ngăn trang tải lại khi gửi một form Vue?
**Mức độ:** `Mid-level`

Modifier .prevent trên @submit tự động gọi event.preventDefault(), ngăn hành vi mặc định của trình duyệt là tải lại trang. Cách tiếp cận này tinh tế hơn việc gọi preventDefault thủ công trong handler và là một best practice của Vue.

### #308. Sự khác biệt giữa v-model trên một nhóm checkbox và trên một checkbox đơn lẻ là gì?
**Mức độ:** `Mid-level`

Đối với một nhóm checkbox dùng chung một v-model, biến phải là một array. Mỗi checkbox được chọn sẽ thêm giá trị của nó vào array, và bỏ chọn sẽ xóa nó đi. Điều này giúp xử lý các lựa chọn nhiều cách dễ dàng trong khi vẫn giữ mã khai báo và phản ứng.

### #309. Những thuộc tính HTML5 nào cho phép xác thực gốc một trường email với độ dài tối thiểu?
**Mức độ:** `Mid-level`

Thuộc tính type email kích hoạt việc xác thực định dạng email bởi trình duyệt, required làm cho trường trở thành bắt buộc, và minlength đặt độ dài tối thiểu. Những xác thực gốc này là cấp độ đầu tiên hữu ích nhưng cần được bổ sung bằng xác thực JavaScript để có UX tốt hơn.

### #310. Vai trò chính của VeeValidate trong một dự án Vue là gì?
**Mức độ:** `Mid-level`

VeeValidate là một thư viện xác thực form cho Vue, quản lý trạng thái trường, lỗi, và tích hợp với schema Zod hoặc Yup. Nó cung cấp các composable như useForm và useField để quản lý xác thực theo cách khai báo và phản ứng với khả năng tích hợp TypeScript xuất sắc.

### #311. Sự khác biệt chính giữa Zod và Yup trong việc xác thực schema là gì?
**Mức độ:** `Mid-level`

Zod được thiết kế theo hướng TypeScript-first với suy luận kiểu tự động, trong khi Yup được tạo cho JavaScript và bổ sung hỗ trợ TypeScript sau này. Zod tự động tạo các kiểu TypeScript từ schema, mang lại độ an toàn kiểu tốt hơn mà không cần định nghĩa kiểu dư thừa.

### #312. Làm thế nào để sử dụng useField của VeeValidate để tạo một trường có xác thực?
**Mức độ:** `Mid-level`

useField trả về một object chứa value (ref phản ứng cho v-model), errorMessage (thông báo lỗi hiện tại), và các metadata như meta.valid và meta.touched. Đối số đầu tiên là tên trường, đối số thứ hai tùy chọn định nghĩa các quy tắc xác thực. Composable này tích hợp hoàn hảo với useForm.

### #313. Sự khác biệt giữa trạng thái dirty và touched của một trường biểu mẫu là gì?
**Mức độ:** `Mid-level`

Một trường ở trạng thái dirty khi giá trị của nó đã được thay đổi so với giá trị ban đầu, bất kể focus. Một trường ở trạng thái touched khi nó đã nhận và mất focus ít nhất một lần. Các trạng thái này cho phép hiển thị lỗi vào đúng thời điểm, thường là sau khi người dùng đã tương tác với trường.

### #314. Khi nào nên ưu tiên xác thực ở cấp biểu mẫu thay vì xác thực ở cấp trường?
**Mức độ:** `Mid-level`

Xác thực ở cấp biểu mẫu được ưu tiên khi nhiều trường có các quy tắc phụ thuộc lẫn nhau, như xác nhận mật khẩu hoặc ngày bắt đầu và ngày kết thúc. Nó cũng cho phép sử dụng một schema Zod hoặc Yup duy nhất để xác thực toàn bộ cấu trúc dữ liệu một cách nhất quán và tập trung.

### #315. Làm thế nào để tạo một trình xác thực tùy chỉnh với Zod để kiểm tra một định dạng cụ thể?
**Mức độ:** `Mid-level`

Phương thức refine của Zod cho phép thêm xác thực tùy chỉnh vào bất kỳ schema nào. Nó nhận một hàm validation trả về giá trị boolean và một đối tượng cấu hình cho thông báo lỗi. Đối với các xác thực phức tạp hơn với path lỗi tùy chỉnh, superRefine cung cấp nhiều quyền kiểm soát hơn.

### #316. Làm thế nào để triển khai xác thực bất đồng bộ với VeeValidate, ví dụ để kiểm tra tính duy nhất của email?
**Mức độ:** `Mid-level`

VeeValidate hỗ trợ các trình xác thực bất đồng bộ bằng cách chấp nhận các hàm trả về Promise. Hàm validation có thể thực hiện một lệnh gọi API và trả về true nếu hợp lệ hoặc một chuỗi lỗi nếu không. Nên thêm debounce để tránh quá nhiều yêu cầu trong khi gõ.

### #317. Làm thế nào để triển khai xác thực xác nhận mật khẩu với Zod?
**Mức độ:** `Mid-level`

Zod cho phép xác thực các trường phụ thuộc lẫn nhau bằng cách sử dụng refine hoặc superRefine trên đối tượng cha. Hàm này nhận toàn bộ đối tượng và có thể so sánh các trường với nhau. Có thể chỉ định path lỗi để hiển thị lỗi trên trường xác nhận thay vì trên toàn bộ biểu mẫu.

### #318. Làm thế nào để xử lý một form động với các trường có thể thêm và xóa trong VeeValidate?
**Mức độ:** `Mid-level`

VeeValidate cung cấp useFieldArray để quản lý các mảng trường động. Composable này trả về các phương thức push, remove, move và các trường với định danh duy nhất của chúng. Mỗi phần tử trong mảng có thể có schema xác thực riêng, và trạng thái tổng thể của form được cập nhật tự động.

### #319. Làm thế nào để xử lý việc tải lên tệp với xác thực trong một form Vue?
**Mức độ:** `Mid-level`

Đối với việc tải lên tệp, cần xử lý sự kiện change của input file để lấy các tệp. Việc xác thực có thể kiểm tra kiểu MIME, kích thước và số lượng tệp. Với VeeValidate, có thể tạo các quy tắc tùy chỉnh cho những xác thực này và hiển thị lỗi một cách nhất quán.

### #320. Khi nào nên dùng xác thực lúc blur thay vì sau mỗi lần gõ phím?
**Mức độ:** `Mid-level`

Xác thực lúc blur được khuyến nghị cho các xác thực tốn kém như gọi API, hoặc để tránh hiển thị lỗi trong khi người dùng đang gõ. Nó mang lại UX tốt hơn cho các trường dài như email. Xác thực theo từng phím gõ vẫn hữu ích cho phản hồi tức thì trên các trường ngắn như mã bưu điện.

### #321. Nên áp dụng chiến lược nào để tối ưu hiệu năng xác thực trên một form có nhiều trường?
**Mức độ:** `Mid-level`

Để tối ưu hiệu năng, nên dùng debounce cho các xác thực tốn kém, xác thực lúc blur thay vì sau mỗi lần gõ phím khi có thể, và dùng xác thực lười (lazy) chỉ xác thực các trường đã thay đổi. Tránh xác thực lại toàn bộ form sau mỗi thay đổi giúp cải thiện đáng kể khả năng phản hồi.
