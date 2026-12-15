# 03. Kiến thức cơ bản về Angular

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#46** (`Junior`) — Component trong Angular là gì?
- **#47** (`Junior`) — Cú pháp nào hiển thị một biến TypeScript trong template?
- **#48** (`Junior`) — Làm thế nào để liên kết một thuộc tính HTML với một biến của component?
- **#49** (`Junior`) — Cú pháp nào bắt sự kiện người dùng trong template?
- **#50** (`Junior`) — Directive *ngIf làm gì trong template Angular?
- **#51** (`Junior`) — Làm thế nào để hiển thị một danh sách các phần tử trong template Angular?
- **#52** (`Junior`) — Sự khác biệt giữa *ngIf và [hidden] là gì?
- **#53** (`Junior`) — Làm thế nào để truyền dữ liệu từ component cha đến component con?
- **#54** (`Junior`) — Làm thế nào component con có thể phát sự kiện đến component cha?
- **#55** (`Junior`) — Dấu hoa thị (*) trong các directive như *ngIf hoặc *ngFor có nghĩa là gì?
- **#56** (`Junior`) — Làm thế nào để áp dụng class CSS có điều kiện trong template Angular?
- **#57** (`Junior`) — Cú pháp nào liên kết style CSS inline động?
- **#58** (`Junior`) — Làm thế nào để truy cập giá trị input trong event binding?
- **#59** (`Junior`) — Cú pháp đúng để sử dụng *ngIf với else là gì?
- **#60** (`Junior`) — Làm thế nào để tối ưu hóa hiệu suất của danh sách *ngFor với nhiều phần tử?
- **#61** (`Junior`) — Sự khác biệt giữa nội suy {{ }} và property binding [ ] là gì?
- **#62** (`Junior`) — Làm thế nào để tạo tham chiếu cục bộ đến một phần tử template?
- **#63** (`Junior`) — Khi nào sử dụng [attr.attribute] thay vì [property]?
- **#64** (`Junior`) — Làm thế nào để kết hợp nhiều điều kiện trong *ngIf?
- **#65** (`Junior`) — Phương pháp tốt nhất để cấu trúc template Angular là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #46. Component trong Angular là gì?
**Mức độ:** `Junior`

Component là một khối xây dựng cơ bản của ứng dụng Angular điều khiển một phần của giao diện người dùng. Nó kết hợp một template HTML, các kiểu CSS và một lớp TypeScript với decorator @Component. Kiến trúc này cho phép tạo các giao diện có thể tái sử dụng và mô-đun, thúc đẩy việc tách biệt các mối quan tâm giữa view và logic nghiệp vụ.

### #47. Cú pháp nào hiển thị một biến TypeScript trong template?
**Mức độ:** `Junior`

Nội suy với dấu ngoặc nhọn kép {{ variable }} chèn các giá trị động vào template HTML. Angular đánh giá biểu thức TypeScript và chuyển đổi kết quả thành chuỗi được hiển thị trong DOM. Cú pháp này được sử dụng để hiển thị các thuộc tính của component, thực hiện các phép tính đơn giản hoặc gọi các phương thức trả về giá trị.

### #48. Làm thế nào để liên kết một thuộc tính HTML với một biến của component?
**Mức độ:** `Junior`

Property binding với dấu ngoặc vuông [property]="variable" liên kết một thuộc tính phần tử DOM với một biểu thức TypeScript. Angular đánh giá biểu thức và cập nhật thuộc tính tự động khi có thay đổi. Cú pháp này một chiều (component đến template) và áp dụng cho các thuộc tính HTML tiêu chuẩn, thuộc tính tùy chỉnh hoặc inputs của component con.

### #49. Cú pháp nào bắt sự kiện người dùng trong template?
**Mức độ:** `Junior`

Event binding với dấu ngoặc đơn (event)="method()" phản hồi các sự kiện DOM như click, nhập phím hoặc thay đổi giá trị. Khi sự kiện xảy ra, Angular thực thi phương thức component được chỉ định. Biến đặc biệt $event cung cấp quyền truy cập vào đối tượng sự kiện để lấy thông tin như giá trị input hoặc tọa độ click.

### #50. Directive *ngIf làm gì trong template Angular?
**Mức độ:** `Junior`

Directive *ngIf thêm hoặc xóa có điều kiện một phần tử khỏi DOM dựa trên biểu thức boolean. Không giống việc ẩn bằng CSS đơn giản, *ngIf xóa hoàn toàn phần tử và các con của nó khỏi DOM khi điều kiện sai, cải thiện hiệu suất bằng cách tránh render các phần tử không cần thiết. Dấu hoa thị * cho biết đó là directive cấu trúc sửa đổi cấu trúc DOM.

### #51. Làm thế nào để hiển thị một danh sách các phần tử trong template Angular?
**Mức độ:** `Junior`

Directive *ngFor lặp qua một mảng hoặc iterable và tạo ra một phần tử HTML cho mỗi item. Cú pháp *ngFor="let item of items" tạo một biến cục bộ 'item' có thể truy cập trong template cho mỗi lần lặp. Angular cũng cung cấp các biến ngữ cảnh như index, first, last và odd để tùy chỉnh hiển thị dựa trên vị trí trong danh sách.

### #52. Sự khác biệt giữa *ngIf và [hidden] là gì?
**Mức độ:** `Junior`

*ngIf xóa hoàn toàn phần tử khỏi DOM khi điều kiện sai, tránh render và khởi tạo các component con. [hidden] chỉ áp dụng CSS (display: none) và giữ phần tử trong DOM với tất cả các component được khởi tạo. Sử dụng *ngIf cho các phần tử tốn kém hoặc hiếm khi hiển thị để tối ưu hiệu suất, trong khi [hidden] phù hợp cho việc chuyển đổi hiển thị thường xuyên.

### #53. Làm thế nào để truyền dữ liệu từ component cha đến component con?
**Mức độ:** `Junior`

Decorator @Input() trong component con định nghĩa một thuộc tính có thể nhận dữ liệu từ component cha qua property binding. Trong template cha, cú pháp [inputName]="parentData" truyền giá trị. Giao tiếp một chiều này tuân theo luồng dữ liệu top-down được Angular khuyến nghị. Các thay đổi input có thể được phát hiện bằng lifecycle hook ngOnChanges để phản ứng với các cập nhật.

### #54. Làm thế nào component con có thể phát sự kiện đến component cha?
**Mức độ:** `Junior`

Decorator @Output() kết hợp với EventEmitter cho phép component con phát các sự kiện tùy chỉnh mà cha có thể lắng nghe. Trong con, gọi this.eventEmitter.emit(data) gửi dữ liệu. Cha bắt sự kiện bằng (eventName)="handler($event)" trong template của nó. Mẫu này cho phép giao tiếp bottom-up đồng thời duy trì sự tách biệt giữa cha và con.

### #55. Dấu hoa thị (*) trong các directive như *ngIf hoặc *ngFor có nghĩa là gì?
**Mức độ:** `Junior`

Dấu hoa thị * chỉ một directive cấu trúc sửa đổi cấu trúc DOM bằng cách thêm, xóa hoặc thao tác các phần tử. Đây là syntactic sugar mà Angular chuyển đổi thành cú pháp chi tiết hơn với <ng-template>. Các structural directive tạo ngữ cảnh template và có thể ảnh hưởng đến số lượng phần tử được render, không giống như attribute directive chỉ sửa đổi giao diện hoặc hành vi của các phần tử hiện có.

### #56. Làm thế nào để áp dụng class CSS có điều kiện trong template Angular?
**Mức độ:** `Junior`

Angular cung cấp nhiều cú pháp để áp dụng class có điều kiện. [class.className]="condition" thêm hoặc xóa một class duy nhất dựa trên biểu thức boolean. [ngClass]="{'class1': condition1, 'class2': condition2}" quản lý nhiều class đồng thời với các điều kiện khác nhau. Đối với các trường hợp đơn giản, [class.className] hiệu quả và dễ đọc hơn so với sử dụng ngClass với một đối tượng duy nhất.

### #57. Cú pháp nào liên kết style CSS inline động?
**Mức độ:** `Junior`

Property binding [style.property]="value" liên kết một style CSS inline với một biểu thức TypeScript. Ví dụ, [style.color]="textColor" áp dụng màu chữ động. Đơn vị có thể được chỉ định trực tiếp trong cú pháp: [style.width.px]="widthValue". Để quản lý nhiều style đồng thời, sử dụng [ngStyle]="{color: textColor, fontSize: fontSize}" phù hợp hơn việc nhân đôi các binding riêng lẻ.

### #58. Làm thế nào để truy cập giá trị input trong event binding?
**Mức độ:** `Junior`

Biến đặc biệt $event đại diện cho đối tượng sự kiện DOM gốc trong event bindings. Đối với input, $event.target.value chứa giá trị hiện tại do người dùng nhập. Khuyến nghị nên gõ kiểu sự kiện trong phương thức component (ví dụ: event: Event rồi (event.target as HTMLInputElement).value) để hưởng lợi từ autocompletion của TypeScript và tránh lỗi gõ kiểu.

### #59. Cú pháp đúng để sử dụng *ngIf với else là gì?
**Mức độ:** `Junior`

Cú pháp *ngIf="condition; else templateRef" định nghĩa một template thay thế được hiển thị khi điều kiện sai. templateRef là tham chiếu đến một <ng-template #name> được định nghĩa ở nơi khác trong template. Cách tiếp cận này tránh trùng lặp mã và làm cho các điều kiện phức tạp dễ đọc hơn. Cũng có thể thêm 'then' để chỉ định rõ ràng template hiển thị khi điều kiện đúng.

### #60. Làm thế nào để tối ưu hóa hiệu suất của danh sách *ngFor với nhiều phần tử?
**Mức độ:** `Junior`

Hàm trackBy tối ưu hóa việc render danh sách bằng cách cung cấp cho Angular một định danh duy nhất cho mỗi phần tử. Không có trackBy, Angular phải so sánh từng phần tử toàn bộ trong quá trình cập nhật, điều này tốn kém. Với trackBy, Angular sử dụng định danh để nhanh chóng phát hiện phần tử nào đã thay đổi, được thêm vào hoặc bị xóa, giảm đáng kể các thao tác DOM và cải thiện hiệu suất trên các danh sách lớn.

### #61. Sự khác biệt giữa nội suy {{ }} và property binding [ ] là gì?
**Mức độ:** `Junior`

Nội suy {{ }} luôn chuyển đổi biểu thức thành chuỗi và chèn nó làm nội dung văn bản trong DOM. Property binding [ ] liên kết giá trị trực tiếp với thuộc tính phần tử hoặc component mà không chuyển đổi chuỗi, giữ nguyên kiểu. Đối với các thuộc tính HTML văn bản đơn giản, cả hai đều hoạt động, nhưng để liên kết boolean, object hoặc mảng, cần property binding để tránh chuyển đổi chuỗi không mong muốn.

### #62. Làm thế nào để tạo tham chiếu cục bộ đến một phần tử template?
**Mức độ:** `Junior`

Cú pháp #referenceName tạo tham chiếu cục bộ (template reference variable) chỉ có thể truy cập trong template. Tham chiếu này trỏ đến phần tử DOM gốc cho thẻ HTML tiêu chuẩn, hoặc đến instance component cho component Angular. Tham chiếu cho phép truy cập các thuộc tính và phương thức của phần tử mà không cần thông qua component TypeScript, hữu ích để lấy giá trị input hoặc gọi các phương thức giữa các phần tử trong cùng template.

### #63. Khi nào sử dụng [attr.attribute] thay vì [property]?
**Mức độ:** `Junior`

Cú pháp [attr.attribute] cần thiết để liên kết các thuộc tính HTML không có thuộc tính DOM tương ứng, như aria-*, data-*, colspan hoặc role. Thuộc tính HTML và thuộc tính DOM khác nhau: các thuộc tính khởi tạo các thuộc tính nhưng không tự động đồng bộ hóa sau đó. Một số thuộc tính như aria-label chỉ tồn tại dưới dạng thuộc tính HTML và do đó yêu cầu [attr.aria-label] để được liên kết động.

### #64. Làm thế nào để kết hợp nhiều điều kiện trong *ngIf?
**Mức độ:** `Junior`

Các toán tử logic TypeScript có thể được sử dụng trực tiếp trong biểu thức *ngIf: && cho AND, || cho OR và ! cho NOT. Ví dụ, *ngIf="isLoggedIn && hasPermission" hiển thị phần tử chỉ khi cả hai điều kiện đều đúng. Đối với các điều kiện phức tạp, nên tạo một thuộc tính computed trong component thay vì viết một biểu thức dài trong template, cải thiện khả năng đọc và khả năng kiểm thử.

### #65. Phương pháp tốt nhất để cấu trúc template Angular là gì?
**Mức độ:** `Junior`

Template nên đơn giản và khai báo, tránh logic nghiệp vụ phức tạp. Di chuyển các phép tính, chuyển đổi và logic điều kiện vào component TypeScript cải thiện khả năng kiểm thử và sự tách biệt các mối quan tâm. Sử dụng các thuộc tính computed cho các biểu thức được sử dụng lại hoặc phức tạp. Hạn chế gọi phương thức trong template vì chúng được đánh giá lại trên mỗi chu kỳ change detection; ưu tiên các thuộc tính cho các giá trị đã tính toán.
