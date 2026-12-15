# 08. Directives và Pipes

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#146** (`Mid-level`) — Structural directive trong Angular là gì?
- **#147** (`Mid-level`) — Cú pháp đúng để sử dụng ngFor với trackBy là gì?
- **#148** (`Mid-level`) — Tại sao sử dụng trackBy với ngFor?
- **#149** (`Mid-level`) — Nên sử dụng directive nào để hiển thị có điều kiện một phần tử dựa trên một điều kiện?
- **#150** (`Mid-level`) — Sự khác biệt giữa *ngIf và [hidden] là gì?
- **#151** (`Mid-level`) — Làm thế nào để truy cập index trong vòng lặp ngFor?
- **#152** (`Mid-level`) — Nên sử dụng directive nào để hiển thị nội dung khác nhau dựa trên nhiều điều kiện?
- **#153** (`Mid-level`) — Làm thế nào để áp dụng nhiều class CSS có điều kiện?
- **#154** (`Mid-level`) — Nên sử dụng decorator nào để tạo một custom attribute directive?
- **#155** (`Mid-level`) — Làm thế nào để truy cập host element trong custom directive?
- **#156** (`Mid-level`) — Đâu là best practice để thao tác DOM trong directive?
- **#157** (`Mid-level`) — Làm thế nào để lắng nghe sự kiện trong directive với @HostListener?
- **#158** (`Mid-level`) — Làm thế nào để tạo một custom structural directive?
- **#159** (`Mid-level`) — Làm thế nào để bind một thuộc tính của host element trong directive?
- **#160** (`Mid-level`) — Pipe trong Angular là gì?
- **#161** (`Mid-level`) — Sự khác biệt giữa pure pipe và impure pipe là gì?
- **#162** (`Mid-level`) — Làm thế nào để tạo một custom pipe?
- **#163** (`Mid-level`) — Làm thế nào để truyền tham số cho một pipe?
- **#164** (`Mid-level`) — Nên sử dụng pipe nào để hiển thị một Observable trong template?
- **#165** (`Mid-level`) — Làm thế nào để kết nối nhiều pipes trong một template?
- **#166** (`Mid-level`) — Khi nào nên sử dụng impure pipe (pure: false)?
- **#167** (`Mid-level`) — Đâu là best practice để tối ưu hóa pipe lọc trên danh sách lớn?

---

## Câu hỏi & Câu trả lời nhanh

### #146. Structural directive trong Angular là gì?
**Mức độ:** `Mid-level`

Structural directives sửa đổi cấu trúc DOM bằng cách thêm, xóa hoặc thao tác với các phần tử. Chúng có tiền tố là * (ví dụ: *ngIf, *ngFor). Khác với attribute directives chỉ sửa đổi giao diện hoặc hành vi, structural directives có thể thêm hoặc xóa các phần tử khỏi DOM.

### #147. Cú pháp đúng để sử dụng ngFor với trackBy là gì?
**Mức độ:** `Mid-level`

Cú pháp đúng sử dụng dấu chấm phẩy để tách phép lặp khỏi hàm trackBy. Hàm trackBy cải thiện hiệu suất bằng cách cho phép Angular xác định những mục nào đã thay đổi, được thêm vào hoặc bị xóa. Nó nhận hai tham số (index và item) và trả về một định danh duy nhất.

### #148. Tại sao sử dụng trackBy với ngFor?
**Mức độ:** `Mid-level`

trackBy cải thiện hiệu suất render danh sách bằng cách cho phép Angular xác định chính xác những mục nào đã thay đổi. Không có trackBy, Angular sẽ tạo lại tất cả các phần tử DOM khi có thay đổi. Với trackBy, chỉ những mục đã được sửa đổi mới được cập nhật, tránh việc tạo lại không cần thiết.

### #149. Nên sử dụng directive nào để hiển thị có điều kiện một phần tử dựa trên một điều kiện?
**Mức độ:** `Mid-level`

*ngIf là structural directive thêm hoặc xóa một phần tử khỏi DOM dựa trên điều kiện boolean. Khác với [hidden] ẩn phần tử bằng CSS (display: none), *ngIf hoàn toàn xóa phần tử khỏi DOM, giải phóng bộ nhớ và dừng thực thi. Trường hợp sử dụng: hiển thị biểu mẫu nếu người dùng đã được xác thực.

### #150. Sự khác biệt giữa *ngIf và [hidden] là gì?
**Mức độ:** `Mid-level`

*ngIf hoàn toàn xóa phần tử khỏi DOM khi điều kiện sai, giải phóng bộ nhớ và dừng thực thi các component con. [hidden] chỉ áp dụng display: none trong CSS, phần tử vẫn ở trong DOM và tiếp tục thực thi. Sử dụng *ngIf cho các component tốn kém, [hidden] cho các chuyển đổi thường xuyên.

### #151. Làm thế nào để truy cập index trong vòng lặp ngFor?
**Mức độ:** `Mid-level`

Cú pháp đúng sử dụng "let i = index" để bắt index hiện tại vào một biến cục bộ. Angular hiển thị một số biến cục bộ trong ngFor: index, first, last, even, odd, count. Những biến này hữu ích cho việc áp dụng các kiểu hoặc logic có điều kiện dựa trên vị trí.

### #152. Nên sử dụng directive nào để hiển thị nội dung khác nhau dựa trên nhiều điều kiện?
**Mức độ:** `Mid-level`

*ngSwitch lý tưởng để xử lý nhiều điều kiện loại trừ lẫn nhau một cách gọn gàng. Nó được sử dụng với [ngSwitch] trên container, *ngSwitchCase cho mỗi trường hợp, và *ngSwitchDefault cho trường hợp mặc định. Dễ đọc hơn nhiều *ngIf/else lồng nhau khi có 3+ điều kiện.

### #153. Làm thế nào để áp dụng nhiều class CSS có điều kiện?
**Mức độ:** `Mid-level`

[ngClass] chấp nhận một object trong đó các khóa là tên class và các giá trị là boolean. Bạn cũng có thể truyền một mảng các class hoặc một chuỗi. Directive này linh hoạt hơn [class.myClass]="condition" khi quản lý nhiều class. Nó đánh giá tất cả các điều kiện và áp dụng các class tương ứng.

### #154. Nên sử dụng decorator nào để tạo một custom attribute directive?
**Mức độ:** `Mid-level`

@Directive là decorator để tạo các directive tùy chỉnh (attribute hoặc structural). Selector CSS được chỉ định trong metadata (ví dụ: selector: '[appHighlight]'). Directive khác với component vì nó không có template riêng, nó gắn vào một phần tử hiện có để sửa đổi hành vi, giao diện hoặc cấu trúc DOM của nó.

### #155. Làm thế nào để truy cập host element trong custom directive?
**Mức độ:** `Mid-level`

ElementRef cung cấp quyền truy cập đến phần tử DOM gốc thông qua this.el.nativeElement. Angular tự động inject nó. Tránh document.querySelector vì nó phá vỡ tính trừu tượng của Angular và làm cho mã khó kiểm tra. Để thao tác DOM an toàn, hãy sử dụng Renderer2 cùng với ElementRef.

### #156. Đâu là best practice để thao tác DOM trong directive?
**Mức độ:** `Mid-level`

Renderer2 cung cấp một API trừu tượng để thao tác DOM an toàn tương thích với server-side rendering. Nó tránh truy cập DOM trực tiếp gây ra vấn đề trong SSR hoặc với web workers. Ví dụ: setStyle(), addClass(), setAttribute(). Luôn ưu tiên Renderer2 hơn nativeElement.

### #157. Làm thế nào để lắng nghe sự kiện trong directive với @HostListener?
**Mức độ:** `Mid-level`

@HostListener cho phép lắng nghe các sự kiện trên host element của directive. Tên sự kiện được truyền dưới dạng tham số cho decorator. Bạn cũng có thể truy cập sự kiện thông qua @HostListener('click', ['$event']). Nó sạch hơn việc sử dụng Renderer2.listen() cho các sự kiện đơn giản.

### #158. Làm thế nào để tạo một custom structural directive?
**Mức độ:** `Mid-level`

Structural directives yêu cầu TemplateRef (truy cập template) và ViewContainerRef (container để chèn/xóa views). TemplateRef đại diện cho nội dung để hiển thị, ViewContainerRef cho phép tạo hoặc hủy views với createEmbeddedView() và clear(). Angular chuyển đổi cú pháp * thành ng-template ở phía sau.

### #159. Làm thế nào để bind một thuộc tính của host element trong directive?
**Mức độ:** `Mid-level`

@HostBinding gắn kết một thuộc tính lớp directive với một thuộc tính của host element. Bạn có thể bind attributes, properties, classes, hoặc styles (ví dụ: @HostBinding('attr.role'), @HostBinding('style.color')). Nó khai báo và hiệu quả hơn việc thao tác DOM với Renderer2 cho các binding đơn giản.

### #160. Pipe trong Angular là gì?
**Mức độ:** `Mid-level`

Pipe biến đổi dữ liệu hiển thị trong templates mà không sửa đổi dữ liệu nguồn. Chúng được sử dụng với cú pháp | (ví dụ: {{ date | date:'short' }}). Angular cung cấp các pipe có sẵn (date, currency, uppercase, v.v.) và cho phép tạo các custom pipe. Chúng làm cho mã template dễ đọc hơn.

### #161. Sự khác biệt giữa pure pipe và impure pipe là gì?
**Mức độ:** `Mid-level`

Pure pipes (pure: true, mặc định) chỉ thực thi khi giá trị đầu vào thay đổi (so sánh tham chiếu). Impure pipes (pure: false) thực thi trên mỗi chu kỳ phát hiện, ảnh hưởng đến hiệu suất. Chỉ sử dụng impure pipe khi cần thiết (ví dụ: lọc danh sách có thể thay đổi). Async pipe là một ví dụ về impure pipe.

### #162. Làm thế nào để tạo một custom pipe?
**Mức độ:** `Mid-level`

Một custom pipe yêu cầu decorator @Pipe với tên duy nhất và việc triển khai phương thức transform(). Phương thức transform() nhận giá trị cần biến đổi và các tham số tùy chọn. Pipe phải được khai báo trong một module hoặc là standalone để được sử dụng trong templates.

### #163. Làm thế nào để truyền tham số cho một pipe?
**Mức độ:** `Mid-level`

Các tham số pipe được phân tách bằng dấu hai chấm. Tham số đầu tiên sau | là giá trị cần biến đổi, các tham số tiếp theo là đối số. Trong transform(), chúng được nhận dưới dạng tham số: transform(value: any, arg1: any, arg2: any). Ví dụ: {{ price | currency:'EUR':'symbol':'1.2-2' }}.

### #164. Nên sử dụng pipe nào để hiển thị một Observable trong template?
**Mức độ:** `Mid-level`

Async pipe tự động subscribe vào một Observable hoặc Promise và trả về giá trị được phát cuối cùng. Nó tự động hủy đăng ký khi component bị hủy, tránh rò rỉ bộ nhớ. Trường hợp sử dụng: hiển thị dữ liệu HTTP với {{ users$ | async }}. Đây là best practice cho dữ liệu async trong templates.

### #165. Làm thế nào để kết nối nhiều pipes trong một template?
**Mức độ:** `Mid-level`

Các pipe được kết nối với nhau bằng các ký hiệu | liên tiếp. Mỗi pipe biến đổi đầu ra của pipe trước đó. Thứ tự quan trọng: {{ date | date:'short' | uppercase }} đầu tiên áp dụng định dạng ngày, sau đó chuyển sang chữ hoa. Việc kết nối cho phép các biến đổi phức tạp trong khi giữ mã dễ đọc.

### #166. Khi nào nên sử dụng impure pipe (pure: false)?
**Mức độ:** `Mid-level`

Chỉ sử dụng impure pipe khi bạn cần phát hiện thay đổi trong các object có thể thay đổi (ví dụ: .push() trên một mảng). Tuy nhiên, đây thường là một anti-pattern: ưu tiên tạo một tham chiếu mới (tính bất biến) để kích hoạt pure pipe. Impure pipe ảnh hưởng đến hiệu suất vì chúng thực thi trên mỗi chu kỳ change detection.

### #167. Đâu là best practice để tối ưu hóa pipe lọc trên danh sách lớn?
**Mức độ:** `Mid-level`

Một pure pipe với tính bất biến (trả về một mảng mới) là tối ưu. Pipe chỉ thực thi lại nếu tham chiếu của mảng hoặc các tham số thay đổi. Tránh impure pipe để lọc vì chúng ảnh hưởng nặng nề đến hiệu suất. Đối với danh sách rất lớn, hãy cân nhắc lọc phía server hoặc virtualization (CDK Virtual Scrolling).
