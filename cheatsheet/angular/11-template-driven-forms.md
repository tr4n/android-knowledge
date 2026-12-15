# 11. Template-driven Forms

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 16
- **Phân bố mức độ:** Junior: 0 | Mid-level: 16 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#218** (`Mid-level`) — Module Angular nào cần import để sử dụng template-driven forms?
- **#219** (`Mid-level`) — Cú pháp nào được sử dụng cho two-way data binding với NgModel?
- **#220** (`Mid-level`) — Thuộc tính nào là bắt buộc trên input với NgModel trong template-driven form?
- **#221** (`Mid-level`) — Cách truy cập directive NgForm để kiểm tra trạng thái form?
- **#222** (`Mid-level`) — Cách truy cập trạng thái của một field cụ thể trong template?
- **#223** (`Mid-level`) — Validator HTML native nào có thể được sử dụng trong template-driven form?
- **#224** (`Mid-level`) — Cách hiển thị thông báo lỗi chỉ sau khi người dùng đã tương tác với field?
- **#225** (`Mid-level`) — Cách truy cập các lỗi cụ thể của một field với NgModel?
- **#226** (`Mid-level`) — Cách vô hiệu hóa nút submit khi form không hợp lệ?
- **#227** (`Mid-level`) — Sự khác biệt chính giữa pristine và untouched là gì?
- **#228** (`Mid-level`) — Cách tạo custom validator cho template-driven form?
- **#229** (`Mid-level`) — Cách triển khai async validator trong template-driven form?
- **#230** (`Mid-level`) — Trạng thái nào cho biết một async validator đang chạy?
- **#231** (`Mid-level`) — Cách xử lý submit của template-driven form?
- **#232** (`Mid-level`) — Trong trường hợp nào nên chọn template-driven form thay vì reactive form?
- **#233** (`Mid-level`) — Cách reset template-driven form về trạng thái ban đầu?

---

## Câu hỏi & Câu trả lời nhanh

### #218. Module Angular nào cần import để sử dụng template-driven forms?
**Mức độ:** `Mid-level`

FormsModule là cần thiết để kích hoạt template-driven forms trong Angular. Nó cung cấp các directive như NgModel, NgForm và cho phép two-way data binding với [(ngModel)]. Không có module này, các directive form sẽ không hoạt động và Angular sẽ ném lỗi.

### #219. Cú pháp nào được sử dụng cho two-way data binding với NgModel?
**Mức độ:** `Mid-level`

Cú pháp [(ngModel)] kết hợp property binding [ngModel] và event binding (ngModel) để tạo two-way data binding. Cú pháp banana-in-a-box này tự động đồng bộ giá trị form field với property của component theo cả hai chiều, đơn giản hóa việc quản lý state của form.

### #220. Thuộc tính nào là bắt buộc trên input với NgModel trong template-driven form?
**Mức độ:** `Mid-level`

Thuộc tính name là bắt buộc trên mỗi input sử dụng NgModel trong template-driven form. Angular sử dụng thuộc tính này để đăng ký control trong FormGroup cơ bản và tạo cấu trúc form. Không có thuộc tính name, Angular không thể theo dõi trạng thái control và sẽ ném lỗi.

### #221. Cách truy cập directive NgForm để kiểm tra trạng thái form?
**Mức độ:** `Mid-level`

Sử dụng template reference variable với #formName="ngForm" trên thẻ form cung cấp quyền truy cập vào instance NgForm. Tham chiếu này cung cấp các property như valid, invalid, dirty, pristine, touched để kiểm soát trạng thái tổng thể của form và render có điều kiện các phần tử UI hoặc cho phép submit.

### #222. Cách truy cập trạng thái của một field cụ thể trong template?
**Mức độ:** `Mid-level`

Export NgModel sang template reference variable với #fieldName="ngModel" cung cấp quyền truy cập vào các property validation của field cụ thể (valid, invalid, dirty, pristine, touched, errors). Kỹ thuật này rất cần thiết để hiển thị thông báo lỗi có điều kiện và cải thiện trải nghiệm người dùng.

### #223. Validator HTML native nào có thể được sử dụng trong template-driven form?
**Mức độ:** `Mid-level`

Angular hỗ trợ các validator HTML5 native như required, minlength, maxlength, min, max, pattern, email trong template-driven form. Các thuộc tính này được Angular tự động nhận diện và áp dụng để validate field, cung cấp validation đơn giản và khai báo trực tiếp trong template.

### #224. Cách hiển thị thông báo lỗi chỉ sau khi người dùng đã tương tác với field?
**Mức độ:** `Mid-level`

Kết hợp các điều kiện fieldName.invalid && (fieldName.dirty || fieldName.touched) đảm bảo lỗi chỉ hiển thị sau khi người dùng tương tác. Property touched cho biết field đã mất focus, dirty cho biết đã có sửa đổi. Cách tiếp cận này ngăn việc hiển thị lỗi sớm và cải thiện UX.

### #225. Cách truy cập các lỗi cụ thể của một field với NgModel?
**Mức độ:** `Mid-level`

Property errors của một NgModel được export chứa một object với các key của các validator bị lỗi. Sử dụng fieldName.errors?.['validatorName'] kiểm tra một lỗi cụ thể (ví dụ: required, minlength). Toán tử optional chaining ?. ngăn lỗi nếu field hợp lệ và errors là null.

### #226. Cách vô hiệu hóa nút submit khi form không hợp lệ?
**Mức độ:** `Mid-level`

Gắn property disabled của nút submit với trạng thái form bằng [disabled]="!formName.form.valid" tự động vô hiệu hóa nút khi form chứa lỗi. Kỹ thuật này cải thiện UX bằng cách hướng dẫn người dùng và ngăn các submit không hợp lệ mà không cần JavaScript bổ sung.

### #227. Sự khác biệt chính giữa pristine và untouched là gì?
**Mức độ:** `Mid-level`

pristine cho biết giá trị field chưa bao giờ được sửa đổi (ngay cả khi được focus rồi blur mà không thay đổi). untouched cho biết field chưa bao giờ nhận và mất focus. Một field có thể là touched (được focus rồi blur) trong khi vẫn pristine nếu không có sửa đổi nào được thực hiện.

### #228. Cách tạo custom validator cho template-driven form?
**Mức độ:** `Mid-level`

Tạo một directive với provider NG_VALIDATORS implements interface Validator cho phép thêm custom validator vào template-driven form. Directive được áp dụng như một thuộc tính trên field và Angular tự động đăng ký nó trong hệ thống validation, tương tự như các validator native như required.

### #229. Cách triển khai async validator trong template-driven form?
**Mức độ:** `Mid-level`

Tạo một directive với provider NG_ASYNC_VALIDATORS implements AsyncValidator cho phép thêm async validator (ví dụ: xác minh API). Phương thức validate() trả về một Observable hoặc Promise. Angular tự động hiển thị trạng thái pending trong quá trình validation và cập nhật trạng thái field khi được giải quyết.

### #230. Trạng thái nào cho biết một async validator đang chạy?
**Mức độ:** `Mid-level`

Angular cung cấp một property pending trên các form control để cho biết rằng một async validator đang chạy. Property này cho phép hiển thị một chỉ báo tải hoặc tạm thời vô hiệu hóa các phần tử UI trong quá trình validation API, cải thiện phản hồi người dùng.

### #231. Cách xử lý submit của template-driven form?
**Mức độ:** `Mid-level`

Gắn event (ngSubmit) trên thẻ form với một phương thức của component cho phép xử lý submit. Angular tự động chặn submit native và ngăn việc reload trang. Phương thức nhận dữ liệu form thông qua template reference variable được export với ngForm.

### #232. Trong trường hợp nào nên chọn template-driven form thay vì reactive form?
**Mức độ:** `Mid-level`

Template-driven form phù hợp hơn cho các form đơn giản với ít field, validation cơ bản và logic tối thiểu. Chúng cung cấp cú pháp khai báo đơn giản hơn và ít code TypeScript hơn. Đối với các form phức tạp với validation động, unit test hoặc business logic, reactive form được ưa thích hơn vì chúng dễ test và bảo trì hơn.

### #233. Cách reset template-driven form về trạng thái ban đầu?
**Mức độ:** `Mid-level`

Gọi phương thức reset() trên tham chiếu NgForm (thông qua template reference variable) sẽ đặt lại form về trạng thái ban đầu. Điều này khôi phục giá trị về trống hoặc giá trị mặc định, đặt lại trạng thái validation (pristine, untouched) và xóa các lỗi được hiển thị, hữu ích sau khi submit thành công.
