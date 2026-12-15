# 07. Biểu mẫu và Controlled Components

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#124** (`Mid-level`) — Controlled component trong React là gì?
- **#125** (`Mid-level`) — Làm thế nào để tạo một controlled input trong React?
- **#126** (`Mid-level`) — Điều gì gây ra warning "A component is changing an uncontrolled input to be controlled"?
- **#127** (`Mid-level`) — Làm thế nào để một handler onChange duy nhất cập nhật nhiều controlled input?
- **#128** (`Mid-level`) — Làm thế nào để tạo một controlled checkbox trong React?
- **#129** (`Mid-level`) — Lợi thế chính của controlled components trong việc validation là gì?
- **#130** (`Mid-level`) — Trong một handler onSubmit, làm thế nào để ngăn trình duyệt tải lại trang khi gửi form?
- **#131** (`Mid-level`) — Khi nào nên sử dụng defaultValue thay vì value trên một input?
- **#132** (`Mid-level`) — Làm thế nào để truy cập giá trị của một uncontrolled input?
- **#133** (`Mid-level`) — Lợi thế chính của React Hook Form so với controlled inputs thủ công là gì?
- **#134** (`Mid-level`) — Làm thế nào để đăng ký một input với React Hook Form?
- **#135** (`Mid-level`) — Làm thế nào để thêm quy tắc validation với React Hook Form?
- **#136** (`Mid-level`) — Làm thế nào để hiển thị lỗi validation với React Hook Form?
- **#137** (`Mid-level`) — Làm thế nào để xử lý việc submit form với React Hook Form?
- **#138** (`Mid-level`) — Cách được khuyến nghị để đặt giá trị khởi tạo cho mọi trường của một form React Hook Form là gì?
- **#139** (`Mid-level`) — Sự khác biệt giữa mode: 'onChange' và mode: 'onBlur' trong React Hook Form là gì?
- **#140** (`Mid-level`) — Làm thế nào để reset một form với React Hook Form?
- **#141** (`Mid-level`) — Làm thế nào để tích hợp Zod với React Hook Form để validation schema?
- **#142** (`Mid-level`) — Làm thế nào để xử lý validation bất đồng bộ với React Hook Form?
- **#143** (`Mid-level`) — Một form có hơn 20 trường và phải hiển thị lỗi ngay khi người dùng rời khỏi một trường, mà không re-render toàn bộ form mỗi lần nhấn phím. Cách tiếp cận nào phù hợp nhất?

---

## Câu hỏi & Câu trả lời nhanh

### #124. Controlled component trong React là gì?
**Mức độ:** `Mid-level`

Controlled component là một phần tử form có giá trị được quản lý bởi state của React thông qua prop value và handler onChange. Điều này có nghĩa là React trở thành nguồn dữ liệu đáng tin cậy duy nhất. Khác với uncontrolled components nơi DOM tự quản lý giá trị của mình, controlled components cho phép kiểm soát hoàn toàn dữ liệu form và hỗ trợ xác thực theo thời gian thực.

### #125. Làm thế nào để tạo một controlled input trong React?
**Mức độ:** `Mid-level`

Controlled input yêu cầu hai yếu tố thiết yếu: prop value được gắn kết với state của React và handler onChange để cập nhật state đó. Nếu không có onChange, input sẽ ở chế độ chỉ đọc vì React sẽ ngăn chặn mọi thay đổi. Cách tiếp cận này đảm bảo state của React luôn đồng bộ với giá trị hiển thị trong input, cho phép xác thực tức thì hoặc biến đổi dữ liệu.

### #126. Điều gì gây ra warning "A component is changing an uncontrolled input to be controlled"?
**Mức độ:** `Mid-level`

React coi một input là uncontrolled khi value của nó là undefined và là controlled khi nó chứa một chuỗi. State khởi tạo là undefined hoặc null, thường là dữ liệu vẫn đang được tải, khiến input chuyển đổi chế độ. Hãy khởi tạo state bằng chuỗi rỗng hoặc dùng chuỗi rỗng làm giá trị dự phòng khi render. Một value không có onChange sẽ gây ra một warning khác, về chế độ chỉ đọc.

### #127. Làm thế nào để một handler onChange duy nhất cập nhật nhiều controlled input?
**Mức độ:** `Mid-level`

Đặt cho mỗi input một name khớp với một key của một đối tượng state duy nhất cho phép một handler sao chép event.target.value vào một đối tượng mới, dưới key event.target.name. Các lời gọi useState riêng biệt cũng hoạt động nhưng cần một handler cho mỗi trường. Ref khiến các input trở thành uncontrolled, và chỉ riêng value thì không thể cho biết trường nào đã thay đổi.

### #128. Làm thế nào để tạo một controlled checkbox trong React?
**Mức độ:** `Mid-level`

Controlled checkbox sử dụng prop checked (không phải value) được gắn kết với state boolean, cùng với handler onChange đọc event.target.checked (không phải event.target.value). Sự khác biệt này so với input văn bản rất quan trọng vì checkbox đại diện cho trạng thái nhị phân. Mặc dù có thể sử dụng value cho checkbox trong ngữ cảnh nhóm, đối với checkbox đơn lẻ, checked là prop phù hợp.

### #129. Lợi thế chính của controlled components trong việc validation là gì?
**Mức độ:** `Mid-level`

Controlled components đưa mọi thay đổi qua state và onChange, nên component có thể validation, định dạng hoặc từ chối dữ liệu nhập ngay khi nó xảy ra và hiển thị lỗi tức thì. Uncontrolled input cũng có thể được kiểm tra khi thay đổi bằng cách lắng nghe sự kiện, nhưng khi đó code đọc từ DOM thay vì state, nên chúng thường được validation khi gửi form hơn.

### #130. Trong một handler onSubmit, làm thế nào để ngăn trình duyệt tải lại trang khi gửi form?
**Mức độ:** `Mid-level`

Mặc định, trình duyệt gửi dữ liệu form đến một URL và tải lại trang. Gọi event.preventDefault() trong onSubmit sẽ hủy hành vi đó, để JavaScript tự gửi dữ liệu. stopPropagation chỉ ngăn sự kiện nổi bọt (bubbling), còn việc trả về false không có tác dụng trong React. Từ React 19, truyền một hàm vào prop action của form cũng tránh được việc tải lại trang mà không cần preventDefault.

### #131. Khi nào nên sử dụng defaultValue thay vì value trên một input?
**Mức độ:** `Mid-level`

defaultValue được sử dụng cho uncontrolled components để đặt giá trị ban đầu mà DOM sẽ quản lý một cách tự động. Khác với value tạo ra một controlled component yêu cầu onChange, defaultValue không ràng buộc input với React state và không cần handler. Nó hữu ích cho các form đơn giản khi không cần theo dõi thay đổi theo thời gian thực, nhưng giá trị cuối cùng được truy cập thông qua ref khi gửi form.

### #132. Làm thế nào để truy cập giá trị của một uncontrolled input?
**Mức độ:** `Mid-level`

Để truy cập giá trị của một uncontrolled input, bạn cần sử dụng useRef để tạo một tham chiếu và gắn nó vào input thông qua prop ref. Giá trị sau đó có thể truy cập qua inputRef.current.value, thường là khi gửi form. Cách tiếp cận này đơn giản hơn controlled components cho các trường hợp sử dụng cơ bản, nhưng kiểm soát ít hơn và không cho phép validation theo thời gian thực nếu không có thao tác DOM bổ sung.

### #133. Lợi thế chính của React Hook Form so với controlled inputs thủ công là gì?
**Mức độ:** `Mid-level`

React Hook Form giảm đáng kể số lần re-render vì nó sử dụng refs nội bộ thay vì React state để theo dõi giá trị input. Với controlled inputs thủ công, mỗi lần nhấn phím sẽ kích hoạt setState và do đó re-render toàn bộ component. React Hook Form chỉ kích hoạt re-render khi gửi form hoặc khi có lỗi validation, cải thiện đáng kể hiệu suất trên các form phức tạp với nhiều trường.

### #134. Làm thế nào để đăng ký một input với React Hook Form?
**Mức độ:** `Mid-level`

React Hook Form sử dụng hàm register được trả về từ useForm() để đăng ký input. Chỉ cần spread các props được trả về bởi register lên input bằng cách truyền tên trường. Phương thức này tự động inject các props cần thiết (ref, name, onChange, onBlur) để React Hook Form có thể theo dõi và validate input mà không cần tạo controlled component truyền thống, nhờ đó duy trì hiệu suất.

### #135. Làm thế nào để thêm quy tắc validation với React Hook Form?
**Mức độ:** `Mid-level`

register() nhận một tham số thứ hai chứa các quy tắc như required, minLength, maxLength, pattern và validate. React Hook Form đánh giá chúng vào thời điểm do tùy chọn mode quyết định và lưu các lỗi vào formState.errors, theo key là tên trường. Khai báo quy tắc ngay cạnh trường giúp tránh việc tự viết code kiểm tra trong mọi handler.

### #136. Làm thế nào để hiển thị lỗi validation với React Hook Form?
**Mức độ:** `Mid-level`

Lỗi validation nằm trong đối tượng formState được trả về bởi useForm(), theo key là tên trường. Đọc errors.fieldName?.message sẽ hiển thị thông báo được định nghĩa trong quy tắc, và cần optional chaining vì một trường không có lỗi sẽ không có mục nào. Việc đọc errors từ formState sẽ đăng ký (subscribe) component, nên component sẽ re-render khi lỗi thay đổi.

### #137. Làm thế nào để xử lý việc submit form với React Hook Form?
**Mức độ:** `Mid-level`

React Hook Form cung cấp hàm handleSubmit bao bọc hàm callback tùy chỉnh. Nó tự động validate tất cả các trường trước khi gọi callback, và chỉ thực thi nếu validation thành công. Callback nhận dữ liệu form dưới dạng một đối tượng sạch và có kiểu dữ liệu. Cách tiếp cận này loại bỏ nhu cầu validate thủ công và xây dựng đối tượng dữ liệu trước khi gửi.

### #138. Cách được khuyến nghị để đặt giá trị khởi tạo cho mọi trường của một form React Hook Form là gì?
**Mức độ:** `Mid-level`

Tài liệu khuyến nghị dùng tùy chọn defaultValues của useForm() cho toàn bộ form, dù defaultValue riêng của từng input cũng hoạt động. Các giá trị này được cache, được sử dụng khi render lần đầu và được khôi phục bởi reset(). Tránh dùng undefined làm giá trị mặc định, vì nó xung đột với state mặc định của các trường controlled, chẳng hạn như các trường được bọc trong Controller.

### #139. Sự khác biệt giữa mode: 'onChange' và mode: 'onBlur' trong React Hook Form là gì?
**Mức độ:** `Mid-level`

Các mode này xác định thời điểm validation được kích hoạt. Mode onChange thực hiện validation mỗi khi input thay đổi, cung cấp phản hồi tức thì nhưng có thể ảnh hưởng đến hiệu suất trên các form phức tạp. Mode onBlur chỉ thực hiện validation khi người dùng rời khỏi trường, mang lại hiệu suất tốt hơn nhưng phản hồi bị trễ. Mode mặc định là onSubmit chỉ thực hiện validation khi gửi form. Lựa chọn phụ thuộc vào sự cân bằng mong muốn giữa UX và hiệu suất.

### #140. Làm thế nào để reset một form với React Hook Form?
**Mức độ:** `Mid-level`

Hàm reset() được trả về bởi useForm() sẽ reset form về các giá trị mặc định được định nghĩa trong defaultValues. Bạn có thể truyền một object vào reset() để đặt giá trị mới khi reset. Hàm này cũng xóa tất cả lỗi validation và reset trạng thái isDirty và isTouched. Nó thường được gọi sau khi gửi form thành công để chuẩn bị form cho lần nhập liệu mới.

### #141. Làm thế nào để tích hợp Zod với React Hook Form để validation schema?
**Mức độ:** `Mid-level`

Việc tích hợp Zod với React Hook Form được thực hiện thông qua zodResolver từ thư viện @hookform/resolvers/zod. Bạn cần tạo một Zod schema định nghĩa cấu trúc và các quy tắc validation, sau đó truyền zodResolver(schema) vào tùy chọn resolver của useForm(). Cách tiếp cận này tập trung toàn bộ logic validation vào Zod schema, mang lại khả năng bảo trì tốt hơn và suy luận kiểu TypeScript tự động.

### #142. Làm thế nào để xử lý validation bất đồng bộ với React Hook Form?
**Mức độ:** `Mid-level`

Validation bất đồng bộ được thực hiện thông qua tùy chọn validate trong register() bằng cách truyền một hàm async trả về true nếu hợp lệ, hoặc thông báo lỗi nếu không hợp lệ. Hàm này có thể thực hiện các lời gọi API để kiểm tra ví dụ như email hoặc tên người dùng đã tồn tại chưa. React Hook Form tự động đợi promise được resolve trước khi cho phép gửi form. Bạn có thể định nghĩa nhiều validator bất đồng bộ cho cùng một trường bằng cách sử dụng object.

### #143. Một form có hơn 20 trường và phải hiển thị lỗi ngay khi người dùng rời khỏi một trường, mà không re-render toàn bộ form mỗi lần nhấn phím. Cách tiếp cận nào phù hợp nhất?
**Mức độ:** `Mid-level`

React Hook Form giữ các input ở dạng uncontrolled, nên việc gõ phím không re-render toàn bộ form, và Zod resolver tập trung các quy tắc có kiểu dữ liệu. Mode onBlur thực hiện validation khi người dùng rời khỏi một trường, đúng như yêu cầu. Dùng useState cho mỗi trường sẽ re-render ở mỗi lần nhấn phím, kiểm tra khi gửi form thì quá muộn, còn validation native mặc định báo lỗi khi gửi form.
