# 25. Tối ưu hiệu năng

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#510** (`Senior`) — Chiến lược OnPush trong Angular là gì?
- **#511** (`Senior`) — Vai trò chính của trackBy trong directive ngFor là gì?
- **#512** (`Senior`) — Lazy loading trong ngữ cảnh routing Angular là gì?
- **#513** (`Senior`) — Phương thức nào cần kích hoạt để buộc kiểm tra với OnPush?
- **#514** (`Senior`) — Lợi ích chính của virtual scrolling đối với các danh sách lớn là gì?
- **#515** (`Senior`) — Sự khác biệt giữa lazy loading và preloading là gì?
- **#516** (`Senior`) — Công cụ Angular nào được sử dụng để phân tích kích thước bundle?
- **#517** (`Senior`) — Làm thế nào để tối ưu hiệu năng khi sử dụng observable với OnPush?
- **#518** (`Senior`) — Khi nào sử dụng detach trên ChangeDetectorRef?
- **#519** (`Senior`) — Chiến lược preloading nào chỉ tải một số module nhất định?
- **#520** (`Senior`) — Virtual scrolling xử lý các phần tử có chiều cao thay đổi như thế nào?
- **#521** (`Senior`) — Tree shaking có tác động gì đến kích thước bundle Angular?
- **#522** (`Senior`) — Làm thế nào để tối ưu render ban đầu với chiến lược prerendering?
- **#523** (`Senior`) — Sử dụng kỹ thuật nào để trì hoãn tải hình ảnh ngoài viewport?
- **#524** (`Senior`) — Làm thế nào để xác định các component gây ra re-render quá mức?
- **#525** (`Senior`) — Số liệu Core Web Vitals nào đo lường độ ổn định trực quan?
- **#526** (`Senior`) — Làm thế nào để tối ưu hiệu năng của reactive form phức tạp?
- **#527** (`Senior`) — Áp dụng cách tiếp cận nào cho code splitting ngoài route lazy loading?
- **#528** (`Senior`) — Làm thế nào để cải thiện Interaction to Next Paint trong ứng dụng Angular?
- **#529** (`Senior`) — Kỹ thuật nào giảm thời gian parsing JavaScript lúc khởi động?
- **#530** (`Senior`) — Làm thế nào để tối ưu hiệu năng với Angular signal?
- **#531** (`Senior`) — Áp dụng chiến lược nào để profiling một ứng dụng Angular trong production?

---

## Câu hỏi & Câu trả lời nhanh

### #510. Chiến lược OnPush trong Angular là gì?
**Mức độ:** `Senior`

OnPush là chiến lược change detection giới hạn việc kiểm tra cho các trường hợp khi input của component thay đổi theo tham chiếu hoặc khi sự kiện nội bộ được kích hoạt. Tối ưu hóa này giảm đáng kể số chu kỳ phát hiện trong các ứng dụng phức tạp. Áp dụng OnPush mặc định trên các component trình bày là thực hành tốt nhất để cải thiện hiệu năng.

### #511. Vai trò chính của trackBy trong directive ngFor là gì?
**Mức độ:** `Senior`

trackBy cho phép Angular xác định duy nhất từng phần tử trong danh sách, do đó tránh việc tạo lại hoàn toàn DOM khi cập nhật. Nếu không có trackBy, Angular sẽ hủy và tạo lại tất cả các phần tử ngay cả khi chỉ có một phần tử thay đổi. Sử dụng trackBy với một định danh duy nhất sẽ cải thiện đáng kể hiệu năng của các danh sách động.

### #512. Lazy loading trong ngữ cảnh routing Angular là gì?
**Mức độ:** `Senior`

Lazy loading là kỹ thuật tải module trì hoãn chỉ tải xuống code khi route tương ứng được kích hoạt. Điều này giảm kích thước bundle ban đầu và tăng tốc lần hiển thị đầu tiên của ứng dụng. Các module được lazy load được định nghĩa với loadChildren trong cấu hình route.

### #513. Phương thức nào cần kích hoạt để buộc kiểm tra với OnPush?
**Mức độ:** `Senior`

Phương thức markForCheck của ChangeDetectorRef báo hiệu cho Angular rằng component cần được kiểm tra trong chu kỳ phát hiện tiếp theo. Phương thức này là cần thiết khi dữ liệu thay đổi bên ngoài các cơ chế được phát hiện tự động bởi OnPush, chẳng hạn như cập nhật qua các observable được subscribe thủ công. detectChanges kích hoạt kiểm tra ngay lập tức nhưng markForCheck được ưu tiên hơn để tôn trọng chu kỳ bình thường.

### #514. Lợi ích chính của virtual scrolling đối với các danh sách lớn là gì?
**Mức độ:** `Senior`

Virtual scrolling chỉ render các phần tử hiển thị trên màn hình trong DOM, cùng với một buffer nhỏ ở mỗi bên. Kỹ thuật này cho phép hiển thị các danh sách với hàng nghìn phần tử mà không ảnh hưởng đến hiệu năng vì số lượng node DOM giữ nguyên. Angular CDK cung cấp component cdk-virtual-scroll-viewport để triển khai chức năng này.

### #515. Sự khác biệt giữa lazy loading và preloading là gì?
**Mức độ:** `Senior`

Lazy loading chỉ tải module theo yêu cầu trong quá trình điều hướng, trong khi preloading tải xuống ở chế độ nền sau khi tải lần đầu. Preloading cung cấp điều hướng mượt mà hơn vì các module đã có sẵn khi người dùng truy cập. Chiến lược PreloadAllModules có thể được kết hợp với các chiến lược tùy chỉnh để kiểm soát chi tiết.

### #516. Công cụ Angular nào được sử dụng để phân tích kích thước bundle?
**Mức độ:** `Senior`

Tùy chọn --stats-json của ng build tạo file stats.json có thể phân tích được với webpack-bundle-analyzer để trực quan hóa thành phần bundle. Phân tích này giúp xác định các dependency lớn và cơ hội tối ưu hóa. Source map explorer là giải pháp thay thế để phân tích các file source được map.

### #517. Làm thế nào để tối ưu hiệu năng khi sử dụng observable với OnPush?
**Mức độ:** `Senior`

async pipe tự động xử lý subscribe, unsubscribe và kích hoạt markForCheck khi có phát thải. Cách tiếp cận này ngăn ngừa rò rỉ bộ nhớ và đảm bảo view cập nhật đúng cách với OnPush. Subscribe thủ công trong component yêu cầu gọi markForCheck rõ ràng và quản lý unsubscribe.

### #518. Khi nào sử dụng detach trên ChangeDetectorRef?
**Mức độ:** `Senior`

Phương thức detach loại bỏ component khỏi cây change detection, khiến nó không hiển thị với các chu kỳ tự động. Kỹ thuật này hữu ích cho các component hiển thị dữ liệu tĩnh sau khi khởi tạo hoặc để triển khai kiểm soát thủ công hoàn toàn việc cập nhật. Gắn lại với reattach hoặc kích hoạt thủ công với detectChanges khi cần.

### #519. Chiến lược preloading nào chỉ tải một số module nhất định?
**Mức độ:** `Senior`

Tạo một class triển khai PreloadingStrategy cho phép định nghĩa logic tùy chỉnh dựa trên dữ liệu route. Các route có thể được đánh dấu với data preload true và chiến lược lọc dựa trên thuộc tính này. Cách tiếp cận này mang lại sự cân bằng giữa tải ngay lập tức và lazy loading thuần túy.

### #520. Virtual scrolling xử lý các phần tử có chiều cao thay đổi như thế nào?
**Mức độ:** `Senior`

CDK cung cấp cdkVirtualScrollingElement với autosize hoặc triển khai VirtualScrollStrategy tùy chỉnh để xử lý chiều cao động. Chiều cao của mỗi phần tử phải được tính toán hoặc ước tính để định vị scroll một cách chính xác. Hiệu năng có thể bị ảnh hưởng nhẹ so với chiều cao cố định vì việc tính toán vị trí phức tạp hơn.

### #521. Tree shaking có tác động gì đến kích thước bundle Angular?
**Mức độ:** `Senior`

Tree shaking phân tích tĩnh các import và loại bỏ code không được tham chiếu khỏi bundle cuối cùng. Tối ưu hóa này đặc biệt hiệu quả với các import có mục tiêu hơn là import toàn bộ module. providedIn root và các import standalone tạo điều kiện cho tree shaking bằng cách tránh các dependency không cần thiết.

### #522. Làm thế nào để tối ưu render ban đầu với chiến lược prerendering?
**Mức độ:** `Senior`

Prerendering tạo các file HTML tĩnh tại thời điểm build cho các route được chỉ định. Kỹ thuật này cải thiện First Contentful Paint vì nội dung có sẵn ngay lập tức mà không cần đợi JavaScript. Kết hợp với hydration để làm cho các trang tương tác sau khi tải lần đầu.

### #523. Sử dụng kỹ thuật nào để trì hoãn tải hình ảnh ngoài viewport?
**Mức độ:** `Senior`

Directive NgOptimizedImage với thuộc tính loading lazy sử dụng Intersection Observer gốc để tải hình ảnh chỉ khi chúng đến gần viewport. Directive này cũng tối ưu hóa định dạng, kích thước và thêm kích thước để ngăn layout shift. Đánh dấu hình ảnh above the fold với priority để tải ngay lập tức.

### #524. Làm thế nào để xác định các component gây ra re-render quá mức?
**Mức độ:** `Senior`

Angular DevTools cho phép profiling các chu kỳ phát hiện và trực quan hóa thời gian dành cho mỗi component. Tab Profiler ghi lại các chu kỳ và hiển thị biểu đồ các component được kiểm tra với thời lượng của chúng. Kết hợp với các công cụ hiệu năng của trình duyệt để phân tích runtime đầy đủ.

### #525. Số liệu Core Web Vitals nào đo lường độ ổn định trực quan?
**Mức độ:** `Senior`

Cumulative Layout Shift đo các thay đổi không mong muốn của các phần tử trong quá trình tải trang. CLS cao cho thấy trải nghiệm người dùng kém vì các phần tử di chuyển trong khi đọc hoặc tương tác. Dành chỗ cho hình ảnh và nội dung động với kích thước rõ ràng để giảm thiểu CLS.

### #526. Làm thế nào để tối ưu hiệu năng của reactive form phức tạp?
**Mức độ:** `Senior`

Sử dụng updateOn blur hoặc submit thay vì change giảm đáng kể chu kỳ validation và change detection. Cấu hình này tránh việc xác thực lại mỗi lần nhấn phím. Kết hợp với OnPush và validator async được debounce cho các form có nhiều field.

### #527. Áp dụng cách tiếp cận nào cho code splitting ngoài route lazy loading?
**Mức độ:** `Senior`

Dynamic import cho phép tải code theo yêu cầu độc lập với routing, ví dụ cho các tính năng nặng như text editor. Kỹ thuật này tạo các chunk riêng biệt chỉ được tải khi cần thiết. Kết hợp với các điều kiện để chỉ tải khi người dùng kích hoạt tính năng.

### #528. Làm thế nào để cải thiện Interaction to Next Paint trong ứng dụng Angular?
**Mức độ:** `Senior`

INP đo độ trễ tương tác của người dùng cho đến lần render tiếp theo. Giảm công việc trên main thread bằng cách sử dụng requestAnimationFrame cho các cập nhật trực quan và trì hoãn các tính toán nặng với setTimeout hoặc web worker. Tối ưu hóa event handler để hoàn thành nhanh chóng.

### #529. Kỹ thuật nào giảm thời gian parsing JavaScript lúc khởi động?
**Mức độ:** `Senior`

Differential loading tạo hai bundle riêng biệt: một bundle hiện đại cho các trình duyệt mới sử dụng ES2015+ và một legacy cho các trình duyệt cũ. Các trình duyệt hiện đại tải xuống và parsing ít code hơn nhờ các tính năng gốc. Tối ưu hóa này tự động với Angular build budget được cấu hình.

### #530. Làm thế nào để tối ưu hiệu năng với Angular signal?
**Mức độ:** `Senior`

Signal cung cấp reactivity tinh tế vì Angular chỉ cập nhật các view phụ thuộc vào signal được sửa đổi. Khác với change detection cổ điển kiểm tra toàn bộ cây, signal cho phép cập nhật có mục tiêu. Sử dụng computed để tạo giá trị dẫn xuất và effect cho side effect theo cách tối ưu.

### #531. Áp dụng chiến lược nào để profiling một ứng dụng Angular trong production?
**Mức độ:** `Senior`

Các công cụ giám sát thực tế như Core Web Vitals qua web-vitals hoặc các service RUM thu thập số liệu người dùng thực. Dữ liệu này đại diện hơn so với profiling trong development vì nó phản ánh sự đa dạng của thiết bị và kết nối. Triển khai báo cáo đến một dịch vụ analytics để theo dõi xu hướng.
