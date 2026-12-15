# 12. Form & Validation

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#234** (`Mid-level`) — Sự khác biệt chính giữa input controlled và uncontrolled trong React Native là gì?
- **#235** (`Mid-level`) — Hook nào của React Hook Form được dùng để đăng ký một input và xử lý validation của nó?
- **#236** (`Mid-level`) — Làm thế nào để định nghĩa một schema validation email với Yup?
- **#237** (`Mid-level`) — Trong Formik, prop nào được dùng để định nghĩa giá trị ban đầu của form?
- **#238** (`Mid-level`) — Lợi thế hiệu năng chính của React Hook Form so với Formik là gì?
- **#239** (`Mid-level`) — Làm thế nào để tích hợp một schema Yup với React Hook Form?
- **#240** (`Mid-level`) — Phương thức nào của Formik cho phép kích hoạt thủ công việc validation của một trường cụ thể?
- **#241** (`Mid-level`) — Làm thế nào để truy cập các lỗi validation trong React Hook Form?
- **#242** (`Mid-level`) — Phương thức Yup nào cho phép tạo validation có điều kiện dựa trên giá trị của trường khác?
- **#243** (`Mid-level`) — Làm thế nào để reset một form về giá trị ban đầu với React Hook Form?
- **#244** (`Mid-level`) — Trong Formik, component nào cho phép kết nối tự động một TextInput với state của form?
- **#245** (`Mid-level`) — Làm thế nào để định nghĩa một validation tùy chỉnh với thông báo lỗi tùy chỉnh trong Yup?
- **#246** (`Mid-level`) — Chế độ validation nào của React Hook Form chỉ kích hoạt validation khi form được submit?
- **#247** (`Mid-level`) — Làm thế nào để xử lý các lỗi submit bất đồng bộ (ví dụ: lỗi server) với Formik?
- **#248** (`Mid-level`) — Làm thế nào để quan sát các thay đổi của một trường cụ thể theo thời gian thực với React Hook Form?
- **#249** (`Mid-level`) — Phương thức Yup nào validate rằng trường password và confirmPassword giống hệt nhau?
- **#250** (`Mid-level`) — Làm thế nào để xử lý các mảng trường động (ví dụ: danh sách email) với React Hook Form?
- **#251** (`Mid-level`) — Làm thế nào để hiển thị một chỉ báo loading trong khi submit form với React Hook Form?

---

## Câu hỏi & Câu trả lời nhanh

### #234. Sự khác biệt chính giữa input controlled và uncontrolled trong React Native là gì?
**Mức độ:** `Mid-level`

Một input controlled được quản lý bởi React state thông qua các prop value và onChangeText, cho phép kiểm soát hoàn toàn giá trị bất cứ lúc nào. Một input uncontrolled dùng ref để truy cập trực tiếp giá trị mà không thông qua React state. Input controlled được khuyến nghị vì chúng tạo điều kiện cho việc validation theo thời gian thực và đồng bộ với state của ứng dụng.

### #235. Hook nào của React Hook Form được dùng để đăng ký một input và xử lý validation của nó?
**Mức độ:** `Mid-level`

Hook useForm của React Hook Form trả về một object chứa nhiều phương thức và thuộc tính. Phương thức register cho phép đăng ký một input trong form và gắn các quy tắc validation cho nó. Nó trả về các prop cần thiết (onChange, onBlur, ref) để kết nối input với hệ thống quản lý form.

### #236. Làm thế nào để định nghĩa một schema validation email với Yup?
**Mức độ:** `Mid-level`

Yup sử dụng một API có thể nối chuỗi để định nghĩa các schema validation. Để validate email, dùng yup.string() để định nghĩa kiểu, sau đó nối .email() để validation định dạng email, và tùy chọn .required() để bắt buộc trường. Cách tiếp cận khai báo này cho phép tạo các validation dễ đọc và tái sử dụng.

### #237. Trong Formik, prop nào được dùng để định nghĩa giá trị ban đầu của form?
**Mức độ:** `Mid-level`

Prop initialValues của Formik nhận một object chứa giá trị ban đầu của mỗi trường form. Các key của object này tương ứng với tên trường (name), và các giá trị là giá trị mặc định hiển thị khi tải. Prop này là bắt buộc đối với component Formik và phải chứa tất cả các key của các trường form.

### #238. Lợi thế hiệu năng chính của React Hook Form so với Formik là gì?
**Mức độ:** `Mid-level`

React Hook Form mặc định dùng ref uncontrolled và cô lập việc re-render ở cấp độ component riêng lẻ thay vì toàn bộ form. Formik re-render toàn bộ form mỗi khi giá trị thay đổi vì nó dùng React state. Sự khác biệt này có thể đáng kể với các form phức tạp có nhiều trường.

### #239. Làm thế nào để tích hợp một schema Yup với React Hook Form?
**Mức độ:** `Mid-level`

React Hook Form dùng prop resolver trong useForm để tích hợp các thư viện validation bên ngoài. Đối với Yup, hãy cài @hookform/resolvers rồi dùng yupResolver bằng cách truyền schema Yup vào. Cách tiếp cận này cho phép tận dụng cú pháp khai báo của Yup trong khi vẫn hưởng hiệu năng của React Hook Form.

### #240. Phương thức nào của Formik cho phép kích hoạt thủ công việc validation của một trường cụ thể?
**Mức độ:** `Mid-level`

Phương thức validateField của Formik cho phép kích hoạt thủ công việc validation của một trường cụ thể bằng cách truyền tên của nó làm tham số. Phương thức này hữu ích để validate một trường trước khi người dùng rời khỏi nó (onBlur), hoặc để validation có điều kiện dựa trên các tương tác cụ thể của người dùng.

### #241. Làm thế nào để truy cập các lỗi validation trong React Hook Form?
**Mức độ:** `Mid-level`

Các lỗi validation trong React Hook Form được truy cập qua object formState.errors do useForm trả về. Mỗi key trong object này tương ứng với một tên trường và chứa một object có các thuộc tính type (loại lỗi) và message (thông báo lỗi). Object này rỗng nếu form không có lỗi.

### #242. Phương thức Yup nào cho phép tạo validation có điều kiện dựa trên giá trị của trường khác?
**Mức độ:** `Mid-level`

Phương thức when của Yup cho phép tạo các validation có điều kiện dựa trên giá trị của các trường khác. Nó nhận tên trường tham chiếu và một hàm trả về schema cần áp dụng dựa trên điều kiện. Điều này cho phép, ví dụ, bắt buộc một trường chỉ khi một trường khác có giá trị nhất định.

### #243. Làm thế nào để reset một form về giá trị ban đầu với React Hook Form?
**Mức độ:** `Mid-level`

Phương thức reset do useForm trả về cho phép reset form. Không có tham số, nó đặt lại form về giá trị ban đầu được định nghĩa trong defaultValues. Bạn cũng có thể truyền một object để đặt giá trị mới. Phương thức này cũng reset các trạng thái dirty, touched và errors của form.

### #244. Trong Formik, component nào cho phép kết nối tự động một TextInput với state của form?
**Mức độ:** `Mid-level`

Component Field của Formik cho phép kết nối tự động một input với state của form bằng prop name. Trong React Native, Field thường được dùng với prop as hoặc component để chỉ định TextInput. Ngoài ra, hook useField trả về các prop cần thiết để tích hợp thủ công với bất kỳ component nào.

### #245. Làm thế nào để định nghĩa một validation tùy chỉnh với thông báo lỗi tùy chỉnh trong Yup?
**Mức độ:** `Mid-level`

Yup cho phép tùy chỉnh thông báo lỗi bằng cách truyền một chuỗi làm tham số cho các phương thức validation (ví dụ: required('Trường này là bắt buộc')). Đối với validation tùy chỉnh, phương thức test cho phép định nghĩa một tên, một thông báo và một hàm validation trả về true/false.

### #246. Chế độ validation nào của React Hook Form chỉ kích hoạt validation khi form được submit?
**Mức độ:** `Mid-level`

React Hook Form cung cấp nhiều chế độ validation qua prop mode của useForm. Chế độ 'onSubmit' (mặc định) chỉ kích hoạt validation khi submit. Các chế độ khác bao gồm 'onBlur' (khi người dùng rời khỏi một trường), 'onChange' (mỗi khi thay đổi) và 'all' (kết hợp onBlur và onChange).

### #247. Làm thế nào để xử lý các lỗi submit bất đồng bộ (ví dụ: lỗi server) với Formik?
**Mức độ:** `Mid-level`

Formik xử lý các lỗi submit bất đồng bộ qua phương thức setErrors trong callback onSubmit. Sau một yêu cầu server thất bại, bạn có thể gọi setErrors với một object trong đó key là tên trường và value là thông báo lỗi. Bạn cũng có thể dùng setStatus cho các lỗi toàn cục không gắn với một trường cụ thể.

### #248. Làm thế nào để quan sát các thay đổi của một trường cụ thể theo thời gian thực với React Hook Form?
**Mức độ:** `Mid-level`

React Hook Form cung cấp phương thức watch để quan sát giá trị các trường theo thời gian thực. Không có tham số, watch() trả về tất cả các giá trị. Với một tên trường watch('fieldName'), nó trả về giá trị của trường cụ thể đó. Bạn cũng có thể truyền một mảng tên để quan sát nhiều trường. Lưu ý: watch gây ra re-render mỗi khi thay đổi.

### #249. Phương thức Yup nào validate rằng trường password và confirmPassword giống hệt nhau?
**Mức độ:** `Mid-level`

Phương thức oneOf kết hợp với ref validate rằng hai trường giống hệt nhau. Cú pháp yup.ref('password') tạo một tham chiếu đến trường password, và oneOf([yup.ref('password')]) validate rằng giá trị khớp. Cách tiếp cận này là chuẩn cho việc xác nhận mật khẩu trong các form đăng ký.

### #250. Làm thế nào để xử lý các mảng trường động (ví dụ: danh sách email) với React Hook Form?
**Mức độ:** `Mid-level`

React Hook Form cung cấp hook useFieldArray để xử lý các mảng trường động. Nó trả về các phương thức như append để thêm, remove để xóa, và fields để lặp qua các phần tử. Mỗi trường dùng cú pháp name với chỉ số như 'emails.0.value' để đăng ký qua register.

### #251. Làm thế nào để hiển thị một chỉ báo loading trong khi submit form với React Hook Form?
**Mức độ:** `Mid-level`

React Hook Form cung cấp thuộc tính formState.isSubmitting có giá trị true trong khi hàm onSubmit đang chạy (bao gồm cả các thao tác bất đồng bộ). Thuộc tính này cho phép vô hiệu hóa nút submit và hiển thị spinner trong khi xử lý. Nó tự động trở về false khi onSubmit kết thúc.
