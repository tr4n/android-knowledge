# 05. Services & Dependency Injection

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#86** (`Junior`) — Service trong Angular là gì?
- **#87** (`Junior`) — Decorator nào làm cho một lớp có thể inject được trong Angular?
- **#88** (`Junior`) — Cú pháp chính xác để tạo một service cơ bản là gì?
- **#89** (`Junior`) — providedIn: 'root' trong @Injectable có nghĩa là gì?
- **#90** (`Junior`) — Làm thế nào để inject một service vào component?
- **#91** (`Junior`) — Lợi ích chính của dependency injection là gì?
- **#92** (`Junior`) — Điều gì xảy ra nếu một service thiếu decorator @Injectable nhưng vẫn được inject?
- **#93** (`Junior`) — Sự khác biệt giữa providedIn: 'root' và khai báo service trong providers của module là gì?
- **#94** (`Junior`) — Làm thế nào để tạo một instance service mới cho mỗi component sử dụng nó?
- **#95** (`Junior`) — Hierarchical injector trong Angular là gì?
- **#96** (`Junior`) — Lợi thế của việc inject các service thay vì tạo instance thủ công là gì?
- **#97** (`Junior`) — Khi nào sử dụng providedIn: 'any' thay vì providedIn: 'root'?
- **#98** (`Junior`) — Làm thế nào một service có thể inject một service khác?
- **#99** (`Junior`) — Angular tìm kiếm ở đâu khi một component yêu cầu inject service?
- **#100** (`Junior`) — InjectionToken là gì và khi nào sử dụng nó?
- **#101** (`Junior`) — Làm thế nào để inject một giá trị cấu hình với InjectionToken?
- **#102** (`Junior`) — Sự khác biệt giữa useClass, useValue và useFactory trong providers là gì?
- **#103** (`Junior`) — Khi nào sử dụng useFactory để cấu hình service?
- **#104** (`Junior`) — useExisting được sử dụng để làm gì trong cấu hình provider?
- **#105** (`Junior`) — Làm thế nào để tránh các dependency tuần hoàn giữa các service?

---

## Câu hỏi & Câu trả lời nhanh

### #86. Service trong Angular là gì?
**Mức độ:** `Junior`

Service là một lớp TypeScript được trang trí bằng @Injectable, đóng gói logic nghiệp vụ hoặc dữ liệu dùng chung. Service tuân theo nguyên tắc tách biệt trách nhiệm bằng cách trích xuất logic tái sử dụng ra khỏi components. Chúng có thể được inject vào các lớp khác thông qua hệ thống dependency injection của Angular, giúp tăng tính module hóa và khả năng test của code.

### #87. Decorator nào làm cho một lớp có thể inject được trong Angular?
**Mức độ:** `Junior`

Decorator @Injectable là bắt buộc để một lớp có thể được sử dụng làm service trong hệ thống dependency injection của Angular. Decorator này cho phép Angular tạo metadata cần thiết để giải quyết các dependency của service. Nếu không có @Injectable, trình biên dịch TypeScript sẽ không giữ lại thông tin kiểu cần thiết cho injection, gây ra lỗi runtime.

### #88. Cú pháp chính xác để tạo một service cơ bản là gì?
**Mức độ:** `Junior`

Cú pháp đầy đủ để tạo Angular service bao gồm import decorator Injectable từ @angular/core, sau đó áp dụng nó cho một lớp với tùy chọn providedIn. Cấu hình hiện đại này tự động đăng ký service trong root injector của ứng dụng. Tùy chọn providedIn: 'root' là phương pháp tốt nhất vì nó cho phép tree-shaking và đảm bảo singleton toàn cục.

### #89. providedIn: 'root' trong @Injectable có nghĩa là gì?
**Mức độ:** `Junior`

Tùy chọn providedIn: 'root' đăng ký service ở cấp root injector của Angular, tạo ra một singleton duy nhất được chia sẻ trên toàn bộ ứng dụng. Cách tiếp cận này loại bỏ nhu cầu khai báo thủ công service trong mảng providers của một module. Ngoài ra, nó cho phép trình biên dịch Angular thực hiện tree-shaking, loại bỏ service khỏi bundle cuối cùng nếu nó không bao giờ được sử dụng.

### #90. Làm thế nào để inject một service vào component?
**Mức độ:** `Junior`

Để inject một service vào component, chỉ cần khai báo nó làm tham số constructor với kiểu của nó. Angular tự động giải quyết dependency và cung cấp instance thích hợp khi tạo component. Kỹ thuật dựa trên kiểu TypeScript này cho phép injection thanh lịch mà không cần cấu hình bổ sung. Service phải được đánh dấu bằng @Injectable và đăng ký trong một injector để injection hoạt động.

### #91. Lợi ích chính của dependency injection là gì?
**Mức độ:** `Junior`

Dependency injection tách rời các lớp khỏi việc tạo các dependency của chúng, ủy quyền trách nhiệm này cho một injector bên ngoài. Mẫu này cải thiện đáng kể khả năng test bằng cách cho phép dễ dàng thay thế các dependency thật bằng mock hoặc stub trong các unit test. Nó cũng thúc đẩy khả năng tái sử dụng code và làm cho các dependency rõ ràng, tạo điều kiện thuận lợi cho việc hiểu và bảo trì code.

### #92. Điều gì xảy ra nếu một service thiếu decorator @Injectable nhưng vẫn được inject?
**Mức độ:** `Junior`

Không có decorator @Injectable, Angular không thể tạo metadata cần thiết để giải quyết các dependency của service. Điều này gây ra lỗi runtime cho biết rằng service không thể được inject. Ngay cả khi service không có dependency nào, @Injectable vẫn bắt buộc để tham gia vào hệ thống injection. Quy tắc này đảm bảo tính nhất quán và chuẩn bị cho service phát triển với các dependency trong tương lai.

### #93. Sự khác biệt giữa providedIn: 'root' và khai báo service trong providers của module là gì?
**Mức độ:** `Junior`

Tùy chọn providedIn: 'root' đăng ký service trực tiếp trong decorator @Injectable, cho phép trình biên dịch loại bỏ service khỏi bundle nếu nó không bao giờ được sử dụng nhờ tree-shaking. Ngược lại, khai báo service trong mảng providers của một module tạo ra sự kết hợp chặt chẽ giữa service và module, ngăn cản tree-shaking. Cách tiếp cận đầu tiên được khuyến nghị cho hầu hết các trường hợp vì nó tối ưu hóa kích thước bundle và tập trung hóa cấu hình.

### #94. Làm thế nào để tạo một instance service mới cho mỗi component sử dụng nó?
**Mức độ:** `Junior`

Để tạo một instance service duy nhất cho mỗi component, hãy khai báo service trong mảng providers của decorator @Component thay vì sử dụng providedIn: 'root'. Mỗi instance component sẽ nhận được instance service riêng, tách biệt với các component khác. Cách tiếp cận này hữu ích khi mỗi component phải duy trì trạng thái độc lập của riêng mình, chẳng hạn như cho service quản lý form hoặc cache cục bộ.

### #95. Hierarchical injector trong Angular là gì?
**Mức độ:** `Junior`

Angular tổ chức các injector theo cấp bậc, phản ánh cây component của ứng dụng. Khi một component yêu cầu một dependency, Angular tìm kiếm trước trong injector của component, sau đó leo lên cây tới các injector cha cho đến khi tìm thấy service hoặc đạt đến root injector. Kiến trúc này cho phép tạo các scope service khác nhau dựa trên nhu cầu, cung cấp tính linh hoạt và sự cô lập dependency.

### #96. Lợi thế của việc inject các service thay vì tạo instance thủ công là gì?
**Mức độ:** `Junior`

Dependency injection cho phép Angular kiểm soát vòng đời service và quản lý việc khởi tạo của chúng. Điều này đảm bảo kiểm soát bộ nhớ tốt hơn, tạo điều kiện thuận lợi cho việc thay thế dependency để test và đảm bảo tính nhất quán của các instance được chia sẻ. Việc tạo instance thủ công bằng new sẽ phá vỡ mẫu singleton và ngăn việc chia sẻ trạng thái giữa các component, cũng làm cho code khó test và bảo trì hơn.

### #97. Khi nào sử dụng providedIn: 'any' thay vì providedIn: 'root'?
**Mức độ:** `Junior`

Tùy chọn providedIn: 'any' tạo một instance service riêng cho mỗi module lazy-loaded inject nó, trong khi chia sẻ một instance duy nhất trong các module eagerly loaded. Cách tiếp cận này hữu ích khi cô lập trạng thái service trong mỗi module lazy-loaded để ngăn rò rỉ dữ liệu giữa các module. Tuy nhiên, trường hợp sử dụng này hiếm và providedIn: 'root' vẫn là lựa chọn mặc định được khuyến nghị.

### #98. Làm thế nào một service có thể inject một service khác?
**Mức độ:** `Junior`

Một service có thể inject các service khác giống hệt như cách một component thực hiện, bằng cách khai báo chúng là tham số constructor với các kiểu của chúng. Để điều này hoạt động, service inject các dependency phải được trang trí bằng @Injectable. Cấu trúc service này cho phép tạo các kiến trúc module hóa nơi mỗi service có một trách nhiệm duy nhất và ủy quyền các nhiệm vụ cụ thể cho các service chuyên biệt khác.

### #99. Angular tìm kiếm ở đâu khi một component yêu cầu inject service?
**Mức độ:** `Junior`

Angular tuân theo một thuật toán giải quyết phân cấp để tìm các service. Nó bắt đầu bằng cách tìm kiếm trong injector của chính component, sau đó dần dần leo lên cây component cha đến root injector. Nếu service không được tìm thấy ở bất kỳ đâu trong chuỗi này, Angular sẽ ném ra lỗi cho biết provider bị thiếu. Cơ chế này cho phép ghi đè một service ở các cấp độ khác nhau của cây component.

### #100. InjectionToken là gì và khi nào sử dụng nó?
**Mức độ:** `Junior`

InjectionToken là một đối tượng duy nhất đóng vai trò là khóa để đăng ký và truy xuất các giá trị trong hệ thống injection của Angular. Nó cần thiết khi inject các giá trị nguyên thủy, đối tượng cấu hình hoặc các kiểu không phải class không thể tự đóng vai trò là injection token. Ví dụ, inject một URL API hoặc một đối tượng cấu hình đòi hỏi một InjectionToken để tránh xung đột và đảm bảo tính duy nhất của dependency.

### #101. Làm thế nào để inject một giá trị cấu hình với InjectionToken?
**Mức độ:** `Junior`

Để inject một cấu hình, đầu tiên tạo InjectionToken bằng new InjectionToken, sau đó đăng ký giá trị trong mảng providers bằng cú pháp với provide và useValue. Sau đó, inject cấu hình này vào một service hoặc component bằng decorator @Inject với token làm đối số. Cách tiếp cận này type-safe và cho phép inject bất kỳ giá trị JavaScript nào, dù là string, number, object hay function.

### #102. Sự khác biệt giữa useClass, useValue và useFactory trong providers là gì?
**Mức độ:** `Junior`

Ba tùy chọn này xác định cách Angular giải quyết một dependency. useClass khởi tạo một lớp và cho phép thay thế một triển khai bằng một triển khai khác, useValue cung cấp trực tiếp một giá trị hoặc đối tượng đã tồn tại trước đó mà không cần khởi tạo, và useFactory gọi một hàm để tạo dependency động với logic điều kiện. Việc chọn cách tiếp cận đúng phụ thuộc vào nhu cầu: thay thế lớp, giá trị tĩnh, hoặc tạo phức tạp với các dependency.

### #103. Khi nào sử dụng useFactory để cấu hình service?
**Mức độ:** `Junior`

useFactory hữu ích khi việc tạo service đòi hỏi logic điều kiện phức tạp hoặc phụ thuộc vào các service được inject khác. Ví dụ, để tạo một service HTTP với URL API khác nhau dựa trên môi trường, hoặc để khởi tạo logger với các tham số được tính toán động. Hàm factory nhận các dependency được chỉ định trong deps và trả về instance đã cấu hình, cung cấp tính linh hoạt tối đa cho các kịch bản khởi tạo nâng cao.

### #104. useExisting được sử dụng để làm gì trong cấu hình provider?
**Mức độ:** `Junior`

Tùy chọn useExisting tạo một alias cho service đã tồn tại, cho phép inject cùng một service dưới nhiều tên hoặc token khác nhau. Kỹ thuật này đặc biệt hữu ích để duy trì khả năng tương thích ngược khi đổi tên service, hoặc để cung cấp các interface khác nhau cho cùng một service singleton. Không giống như useClass tạo một instance mới, useExisting tái sử dụng instance hiện có, đảm bảo chỉ có một instance được chia sẻ.

### #105. Làm thế nào để tránh các dependency tuần hoàn giữa các service?
**Mức độ:** `Junior`

Dependency tuần hoàn xảy ra khi hai service inject lẫn nhau, gây ra lỗi runtime. Để tránh chúng, tái cấu trúc code bằng cách trích xuất logic chia sẻ vào một service thứ ba, sử dụng cách tiếp cận hướng sự kiện với RxJS Subjects, hoặc sử dụng inject lười với decorator @Inject trong một phương thức thay vì constructor. Giải pháp tốt nhất vẫn là xem xét lại kiến trúc để loại bỏ nhu cầu về dependency tuần hoàn.
