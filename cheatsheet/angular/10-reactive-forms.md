# 10. Reactive Forms

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 0 | Mid-level: 26 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#192** (`Mid-level`) — FormControl trong Angular là gì?
- **#193** (`Mid-level`) — Module Angular nào phải được import để sử dụng reactive forms?
- **#194** (`Mid-level`) — FormGroup trong Angular là gì?
- **#195** (`Mid-level`) — Mục đích của FormBuilder trong Angular là gì?
- **#196** (`Mid-level`) — Làm thế nào để tạo FormControl với giá trị ban đầu?
- **#197** (`Mid-level`) — Vai trò của validators trong reactive forms là gì?
- **#198** (`Mid-level`) — Làm thế nào để truy cập các lỗi xác thực của một FormControl?
- **#199** (`Mid-level`) — Directive nào liên kết một FormControl với một phần tử HTML?
- **#200** (`Mid-level`) — Sự khác biệt giữa setValue và patchValue là gì?
- **#201** (`Mid-level`) — Mục đích của observable valueChanges của một FormControl là gì?
- **#202** (`Mid-level`) — FormArray trong Angular là gì?
- **#203** (`Mid-level`) — Làm thế nào để thêm một phần tử vào FormArray hiện có?
- **#204** (`Mid-level`) — Làm thế nào để xóa một phần tử khỏi FormArray tại một chỉ mục nhất định?
- **#205** (`Mid-level`) — Custom validator trong Angular là gì?
- **#206** (`Mid-level`) — Làm thế nào để tạo một custom validator chấp nhận tham số?
- **#207** (`Mid-level`) — Async validator là gì và khi nào sử dụng nó?
- **#208** (`Mid-level`) — Làm thế nào để tối ưu hóa hiệu suất của async validator?
- **#209** (`Mid-level`) — Làm thế nào để triển khai xác thực chéo giữa nhiều trường?
- **#210** (`Mid-level`) — Mục đích của observable statusChanges của một FormControl là gì?
- **#211** (`Mid-level`) — Trạng thái pending của FormControl có nghĩa là gì?
- **#212** (`Mid-level`) — Làm thế nào để tạo form động dựa trên cấu hình JSON?
- **#213** (`Mid-level`) — Sự khác biệt giữa markAsTouched và markAsDirty là gì?
- **#214** (`Mid-level`) — Làm thế nào để đặt lại form về giá trị mặc định?
- **#215** (`Mid-level`) — Sự khác biệt giữa value và getRawValue trên FormGroup là gì?
- **#216** (`Mid-level`) — Tùy chọn updateOn làm gì với các giá trị blur hoặc submit?
- **#217** (`Mid-level`) — Best practice để tránh rò rỉ bộ nhớ với valueChanges là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #192. FormControl trong Angular là gì?
**Mức độ:** `Mid-level`

FormControl là lớp cơ bản của reactive forms trong Angular đại diện cho một trường form riêng lẻ. Nó đóng gói giá trị của trường, trạng thái xác thực, và cung cấp các phương thức để xử lý tương tác người dùng. Mỗi FormControl có thể có validators, phản ứng với các thay đổi thông qua observables, và duy trì các trạng thái như touched, dirty, hoặc pristine. Đây là khối xây dựng cơ bản để xây dựng các reactive forms phức tạp với FormGroup hoặc FormArray.

### #193. Module Angular nào phải được import để sử dụng reactive forms?
**Mức độ:** `Mid-level`

ReactiveFormsModule là module Angular cung cấp tất cả các lớp và directive cần thiết để làm việc với reactive forms. Nó phải được import vào module ứng dụng hoặc trong standalone component để truy cập FormControl, FormGroup, FormBuilder và các API khác. Nếu không có import này, các directive như formControlName hoặc formGroup sẽ không được nhận diện. FormsModule là một module khác được sử dụng cho template-driven forms.

### #194. FormGroup trong Angular là gì?
**Mức độ:** `Mid-level`

FormGroup là một lớp nhóm nhiều FormControl hoặc các instance FormGroup khác dưới các khóa được đặt tên, cho phép cấu trúc các form phức tạp. Nó cho phép xác thực và quản lý trạng thái của một tập hợp các trường như một đơn vị duy nhất. Ví dụ, một form địa chỉ có thể là một FormGroup chứa các trường đường, thành phố và mã bưu điện. FormGroup tự động tổng hợp các giá trị và trạng thái xác thực của tất cả các điều khiển con của nó.

### #195. Mục đích của FormBuilder trong Angular là gì?
**Mức độ:** `Mid-level`

FormBuilder là một service đơn giản hóa việc tạo FormControl, FormGroup và FormArray với cú pháp ngắn gọn và dễ đọc hơn. Thay vì khởi tạo thủ công từng lớp bằng new, FormBuilder cung cấp các phương thức như control, group và array giúp giảm mã boilerplate. Nó cho phép định nghĩa giá trị ban đầu, validators và các tùy chọn cấu hình một cách khai báo. Đây là một best practice được khuyến nghị để cải thiện khả năng bảo trì mã.

### #196. Làm thế nào để tạo FormControl với giá trị ban đầu?
**Mức độ:** `Mid-level`

Để tạo FormControl với giá trị ban đầu, chỉ cần truyền giá trị đó làm tham số đầu tiên cho constructor hoặc phương thức FormBuilder. Ví dụ, new FormControl với một chuỗi hoặc số làm đối số. Cách tiếp cận này cho phép khởi tạo form với dữ liệu hiện có, chẳng hạn như khi chỉnh sửa hồ sơ người dùng. Giá trị ban đầu có thể là bất kỳ kiểu nào và sẽ có thể truy cập qua thuộc tính value của điều khiển.

### #197. Vai trò của validators trong reactive forms là gì?
**Mức độ:** `Mid-level`

Validators là các hàm kiểm tra xem giá trị của một điều khiển có đáp ứng các quy tắc kinh doanh hoặc ràng buộc định dạng nhất định hay không. Angular cung cấp các validators tích hợp sẵn như required, email, minLength, maxLength và pattern cho các trường hợp phổ biến. Chúng trả về null nếu xác thực thành công, hoặc đối tượng lỗi nếu thất bại. Validators có thể đồng bộ hoặc bất đồng bộ, và được gắn vào điều khiển khi tạo hoặc động thông qua setValidators.

### #198. Làm thế nào để truy cập các lỗi xác thực của một FormControl?
**Mức độ:** `Mid-level`

Các lỗi xác thực của một FormControl có thể truy cập thông qua thuộc tính errors của nó, trả về null nếu điều khiển hợp lệ, hoặc một đối tượng chứa các lỗi nếu không hợp lệ. Mỗi khóa của đối tượng này tương ứng với tên của một validator đã thất bại, kèm theo chi tiết lỗi. Ví dụ, errors.required cho biết một trường bắt buộc bị thiếu, hoặc errors.minlength chứa độ dài yêu cầu và thực tế. Thuộc tính này thường được sử dụng trong các template để hiển thị thông báo lỗi có điều kiện.

### #199. Directive nào liên kết một FormControl với một phần tử HTML?
**Mức độ:** `Mid-level`

Directive formControlName được sử dụng để liên kết một FormControl từ một FormGroup với một phần tử HTML input, select hoặc textarea. Nó yêu cầu phần tử cha phải có directive formGroup. Ngoài ra, formControl có thể được sử dụng để liên kết trực tiếp một FormControl standalone mà không cần FormGroup. Các directive này tạo ra một liên kết hai chiều giữa mô hình TypeScript và view, cho phép đồng bộ hóa tự động các giá trị và trạng thái.

### #200. Sự khác biệt giữa setValue và patchValue là gì?
**Mức độ:** `Mid-level`

setValue yêu cầu cung cấp giá trị cho tất cả các điều khiển trong FormGroup và ném ra lỗi nếu thiếu một trường, do đó đảm bảo tính toàn vẹn hoàn chỉnh của form. patchValue chấp nhận một đối tượng một phần và chỉ cập nhật các trường được cung cấp, bỏ qua các trường vắng mặt. patchValue linh hoạt hơn cho các cập nhật một phần, chẳng hạn như trong quá trình tự động lưu hoặc điền trước một phần. setValue được ưa thích khi đảm bảo tất cả dữ liệu đều có mặt.

### #201. Mục đích của observable valueChanges của một FormControl là gì?
**Mức độ:** `Mid-level`

Observable valueChanges phát ra một sự kiện mỗi khi giá trị của điều khiển thay đổi, cho phép phản ứng theo thời gian thực với các sửa đổi của người dùng. Nó thường được sử dụng để triển khai auto-completion, xác thực có điều kiện, hoặc đồng bộ các trường phụ thuộc. Ví dụ, điều chỉnh động danh sách các thành phố dựa trên quốc gia đã chọn. Điều quan trọng là phải hủy đăng ký trong ngOnDestroy để tránh rò rỉ bộ nhớ, hoặc sử dụng toán tử takeUntilDestroyed.

### #202. FormArray trong Angular là gì?
**Mức độ:** `Mid-level`

FormArray là một điều khiển form quản lý một mảng động, được lập chỉ mục bằng số của FormControl, FormGroup hoặc các instance FormArray khác. Không giống FormGroup sử dụng các khóa được đặt tên cố định, FormArray cho phép thêm hoặc xóa các phần tử động thông qua push, insert và removeAt. Đó là công cụ lý tưởng để quản lý các danh sách các phần tử lặp lại như nhiều form liên hệ, dòng hóa đơn, hoặc các kỹ năng có thể thêm bởi người dùng.

### #203. Làm thế nào để thêm một phần tử vào FormArray hiện có?
**Mức độ:** `Mid-level`

Để thêm một phần tử vào FormArray, hãy sử dụng phương thức push thêm một điều khiển mới vào cuối mảng, hoặc insert để thêm nó tại một chỉ mục cụ thể. Phần tử được thêm phải là một instance của FormControl, FormGroup hoặc FormArray. Cách tiếp cận này cho phép tạo các trường lặp lại động, chẳng hạn như thêm một dòng điện thoại mới trong một form liên hệ. Điều quan trọng là tạo một instance mới cho mỗi lần thêm để tránh chia sẻ tham chiếu.

### #204. Làm thế nào để xóa một phần tử khỏi FormArray tại một chỉ mục nhất định?
**Mức độ:** `Mid-level`

Phương thức removeAt cho phép xóa một điều khiển khỏi FormArray tại một chỉ mục cụ thể, tự động dịch chuyển các phần tử tiếp theo. Phương thức này rất cần thiết để triển khai các tính năng xóa trong danh sách động, chẳng hạn như xóa một dòng địa chỉ hoặc số điện thoại. Điều quan trọng là phải xác minh chỉ mục tồn tại trước khi xóa để tránh lỗi. Việc xóa tự động kích hoạt đánh giá lại xác thực FormArray.

### #205. Custom validator trong Angular là gì?
**Mức độ:** `Mid-level`

Custom validator là một hàm do nhà phát triển tạo ra để triển khai các quy tắc xác thực cụ thể không được bao phủ bởi các validators tích hợp sẵn. Nó nhận một AbstractControl làm tham số và trả về null nếu xác thực thành công, hoặc một đối tượng lỗi với khóa mô tả nếu thất bại. Custom validators cho phép triển khai logic kinh doanh phức tạp như kiểm tra mật khẩu chứa ký tự đặc biệt, hoặc ngày kết thúc sau ngày bắt đầu.

### #206. Làm thế nào để tạo một custom validator chấp nhận tham số?
**Mức độ:** `Mid-level`

Để tạo một custom validator với tham số, hãy tạo một hàm factory nhận các tham số và trả về một hàm validator. Hàm trả về này nhận AbstractControl và thực hiện xác thực bằng cách sử dụng các tham số được bắt qua closure. Ví dụ, một validator minAge có thể chấp nhận độ tuổi tối thiểu và trả về hàm kiểm tra ngày sinh. Cách tiếp cận này cho phép tạo các validators có thể tái sử dụng và có thể cấu hình cho các bối cảnh khác nhau.

### #207. Async validator là gì và khi nào sử dụng nó?
**Mức độ:** `Mid-level`

Async validator là một hàm xác thực trả về Promise hoặc Observable, cho phép các xác thực yêu cầu các hoạt động bất đồng bộ như các cuộc gọi HTTP. Nó lý tưởng cho việc kiểm tra tính khả dụng của tên người dùng hoặc email trong cơ sở dữ liệu. Điều khiển chuyển sang trạng thái pending trong quá trình xác thực, sau đó trở thành valid hoặc invalid dựa trên kết quả. Async validators chỉ thực thi nếu các validators đồng bộ đã thành công, tối ưu hóa hiệu suất.

### #208. Làm thế nào để tối ưu hóa hiệu suất của async validator?
**Mức độ:** `Mid-level`

Để tối ưu hóa một async validator, nên sử dụng toán tử debounceTime để giới hạn tần suất gọi, distinctUntilChanged để tránh các xác thực dư thừa trên cùng một giá trị, và switchMap để hủy các yêu cầu trước đó chưa hoàn thành. Đặt updateOn thành blur hoặc submit thay vì change cũng có thể giảm các xác thực không cần thiết. Các tối ưu hóa này ngăn quá tải máy chủ và cải thiện trải nghiệm người dùng bằng cách giảm độ trễ.

### #209. Làm thế nào để triển khai xác thực chéo giữa nhiều trường?
**Mức độ:** `Mid-level`

Xác thực chéo trường được triển khai bằng cách tạo một custom validator áp dụng cho FormGroup cha thay vì các điều khiển riêng lẻ. Validator này nhận FormGroup và có thể truy cập tất cả các điều khiển con thông qua get để so sánh giá trị của chúng. Ví dụ, kiểm tra xem mật khẩu và xác nhận của nó có khớp hay không, hoặc ngày kết thúc sau ngày bắt đầu. Lỗi xác thực được thêm vào FormGroup thay vì một điều khiển cụ thể.

### #210. Mục đích của observable statusChanges của một FormControl là gì?
**Mức độ:** `Mid-level`

Observable statusChanges phát ra một sự kiện mỗi khi trạng thái xác thực của điều khiển thay đổi, với các giá trị có thể là VALID, INVALID, PENDING hoặc DISABLED. Nó cho phép phản ứng với các thay đổi trạng thái xác thực độc lập với các thay đổi giá trị. Nó hữu ích để hiển thị các chỉ báo tải trong quá trình xác thực bất đồng bộ, hoặc bật/tắt các nút dựa trên trạng thái form. Không giống valueChanges, nó chỉ kích hoạt khi có thay đổi trạng thái.

### #211. Trạng thái pending của FormControl có nghĩa là gì?
**Mức độ:** `Mid-level`

Trạng thái pending cho biết một async validator đang thực thi và kết quả xác thực chưa khả dụng. Điều khiển vẫn ở trạng thái này cho đến khi Promise hoặc Observable của validator được giải quyết. Trong thời gian này, điều khiển không phải valid cũng không phải invalid. Trạng thái này cho phép hiển thị các chỉ báo tải hoặc tạm thời vô hiệu hóa nút gửi để ngăn việc gửi sớm trong quá trình xác thực.

### #212. Làm thế nào để tạo form động dựa trên cấu hình JSON?
**Mức độ:** `Mid-level`

Để tạo một form động, hãy lặp qua cấu hình JSON và sử dụng FormBuilder để khởi tạo các điều khiển tương ứng. Mỗi đối tượng cấu hình phải định nghĩa loại điều khiển, validators và giá trị mặc định. Cách tiếp cận này cho phép tạo các form khác nhau dựa trên ngữ cảnh người dùng hoặc dữ liệu backend. Nên tạo một hàm factory để ánh xạ các loại cấu hình tới các instance điều khiển, và xử lý các FormGroup lồng nhau đệ quy.

### #213. Sự khác biệt giữa markAsTouched và markAsDirty là gì?
**Mức độ:** `Mid-level`

markAsTouched cho biết người dùng đã truy cập trường thông qua focus rồi blur, mà không nhất thiết phải thay đổi giá trị của nó. markAsDirty có nghĩa là giá trị của điều khiển đã được sửa đổi từ giá trị ban đầu. Các trạng thái này cho phép triển khai các chiến lược hiển thị lỗi khác nhau: chỉ hiển thị lỗi sau khi người dùng rời khỏi trường, hoặc sau khi sửa đổi. pristine là đối diện của dirty, và untouched là đối diện của touched.

### #214. Làm thế nào để đặt lại form về giá trị mặc định?
**Mức độ:** `Mid-level`

Phương thức reset đặt lại form bằng cách khôi phục các giá trị mặc định được định nghĩa trong quá trình tạo, và đặt lại tất cả các trạng thái về pristine, untouched và valid nếu không có validator required. Một đối tượng có thể được truyền cho reset để định nghĩa các giá trị mặc định mới khác. reset cũng chấp nhận các tùy chọn để giữ lại các trạng thái nhất định như onlySelf. Để chỉ đặt lại giá trị mà không có trạng thái, hãy sử dụng setValue hoặc patchValue với các giá trị ban đầu.

### #215. Sự khác biệt giữa value và getRawValue trên FormGroup là gì?
**Mức độ:** `Mid-level`

Thuộc tính value loại trừ các điều khiển bị vô hiệu hóa khỏi kết quả, chỉ trả về các giá trị của các điều khiển đang hoạt động. getRawValue trả về tất cả các giá trị bao gồm các giá trị của các điều khiển disabled. Sự phân biệt này quan trọng khi gửi form: các trường disabled thường không được gửi đến máy chủ thông qua value, nhưng getRawValue cho phép lấy tất cả dữ liệu nếu cần, ví dụ để hiển thị tóm tắt hoặc kiểm tra đầy đủ.

### #216. Tùy chọn updateOn làm gì với các giá trị blur hoặc submit?
**Mức độ:** `Mid-level`

Tùy chọn updateOn kiểm soát khi nào các thay đổi giá trị và xác thực được kích hoạt. Theo mặc định, updateOn là change, kích hoạt trên mỗi phím nhấn. Với blur, các cập nhật chỉ xảy ra khi người dùng rời khỏi trường, giảm các xác thực thường xuyên. Với submit, các xác thực chỉ thực thi khi gửi form, tối ưu hóa hiệu suất cho các form phức tạp. Tùy chọn này có thể được đặt ở cấp FormControl, FormGroup hoặc toàn cục.

### #217. Best practice để tránh rò rỉ bộ nhớ với valueChanges là gì?
**Mức độ:** `Mid-level`

Để tránh rò rỉ bộ nhớ khi đăng ký valueChanges, điều quan trọng là phải hủy đăng ký trong lifecycle hook ngOnDestroy bằng cách lưu trữ Subscription được trả về. Ngoài ra, sử dụng toán tử takeUntilDestroyed có sẵn từ Angular 16 tự động hủy đăng ký khi component bị hủy. Một cách tiếp cận khác là sử dụng async pipe trong template tự động quản lý các đăng ký và hủy đăng ký. Quên hủy đăng ký có thể gây ra các hành vi không mong muốn và tiêu thụ bộ nhớ ngày càng tăng.
