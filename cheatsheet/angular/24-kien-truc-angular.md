# 24. Kiến trúc Angular

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#488** (`Senior`) — Sự khác biệt chính giữa smart component và presentational component là gì?
- **#489** (`Senior`) — Lợi ích chính của việc sử dụng presentational components là gì?
- **#490** (`Senior`) — Feature module trong Angular là gì?
- **#491** (`Senior`) — Vai trò của Core Module trong kiến trúc Angular là gì?
- **#492** (`Senior`) — Tại sao chỉ import Core Module một lần trong AppModule?
- **#493** (`Senior`) — Vai trò của Shared Module trong Angular là gì?
- **#494** (`Senior`) — Sự khác biệt giữa Core Module và Shared Module là gì?
- **#495** (`Senior`) — Làm thế nào để cấu trúc feature module cho lazy loading?
- **#496** (`Senior`) — Thực hành tốt nhất để tổ chức service trong một feature module là gì?
- **#497** (`Senior`) — Lợi ích chính của việc lazy load feature module là gì?
- **#498** (`Senior`) — Làm thế nào để ngăn việc reimport Core Module một cách vô tình?
- **#499** (`Senior`) — Cấu trúc thư mục nào được khuyến nghị cho ứng dụng Angular có khả năng mở rộng?
- **#500** (`Senior`) — Monorepo với Nx cho Angular là gì?
- **#501** (`Senior`) — Lợi ích chính của việc sử dụng Nx để quản lý monorepo Angular là gì?
- **#502** (`Senior`) — Làm thế nào để tổ chức library trong monorepo Nx?
- **#503** (`Senior`) — Sự khác biệt giữa feature library và data-access library trong Nx là gì?
- **#504** (`Senior`) — Làm thế nào để định nghĩa boundary giữa các library trong Nx?
- **#505** (`Senior`) — Lợi ích của computation caching trong Nx là gì?
- **#506** (`Senior`) — Làm thế nào để quản lý các phụ thuộc vòng tròn trong monorepo Nx?
- **#507** (`Senior`) — Sự khác biệt giữa kiến trúc monorepo và kiến trúc micro-frontends là gì?
- **#508** (`Senior`) — Khi nào nên chọn kiến trúc monorepo với Nx thay vì multi-repo?
- **#509** (`Senior`) — Làm thế nào để tối ưu hóa khả năng mở rộng của kiến trúc Angular enterprise?

---

## Câu hỏi & Câu trả lời nhanh

### #488. Sự khác biệt chính giữa smart component và presentational component là gì?
**Mức độ:** `Senior`

Smart components (hoặc container components) quản lý logic nghiệp vụ, các lời gọi API và trạng thái ứng dụng thông qua các service hoặc state management. Presentational components chỉ tập trung vào việc hiển thị và nhận dữ liệu qua @Input, phát ra các sự kiện qua @Output. Sự phân tách này cải thiện khả năng kiểm thử và tái sử dụng của các component.

### #489. Lợi ích chính của việc sử dụng presentational components là gì?
**Mức độ:** `Senior`

Presentational components có khả năng tái sử dụng cao vì chúng không phụ thuộc vào các service hoặc logic nghiệp vụ cụ thể. Chúng nhận tất cả dữ liệu qua @Input và giao tiếp qua @Output, giúp dễ dàng kiểm thử với dữ liệu mock và tái sử dụng trong nhiều ngữ cảnh khác nhau. Cách tiếp cận này cũng khuyến khích sử dụng chiến lược OnPush để tối ưu hiệu suất.

### #490. Feature module trong Angular là gì?
**Mức độ:** `Senior`

Feature module là một module Angular đóng gói một tính năng nghiệp vụ cụ thể của ứng dụng (ví dụ: quản lý người dùng, giỏ hàng). Nó chứa tất cả các component, service, directive và pipe cần thiết cho tính năng đó. Feature module có thể được lazy load để cải thiện hiệu suất và thúc đẩy kiến trúc module có khả năng mở rộng.

### #491. Vai trò của Core Module trong kiến trúc Angular là gì?
**Mức độ:** `Senior`

Core Module tập trung các service singleton được chia sẻ trên toàn ứng dụng (xác thực, logging, HTTP interceptor). Nó chỉ được import một lần trong AppModule để đảm bảo một instance duy nhất của các service. Nó có thể chứa một guard để ngăn việc reimport vô tình ở các module khác, nhờ đó tránh tạo ra nhiều instance của các service singleton.

### #492. Tại sao chỉ import Core Module một lần trong AppModule?
**Mức độ:** `Senior`

Việc chỉ import Core Module trong AppModule đảm bảo rằng các service singleton chỉ được khởi tạo một lần. Nếu Core Module được import trong nhiều feature module, Angular sẽ tạo ra nhiều instance của các service, gây ra sự không nhất quán về trạng thái. Để ngăn điều đó, có thể thêm một guard trong constructor của Core Module để ném lỗi nếu module được import quá một lần.

### #493. Vai trò của Shared Module trong Angular là gì?
**Mức độ:** `Senior`

Shared Module nhóm các component, directive và pipe có thể tái sử dụng trên nhiều feature module (button, card, pipe định dạng). Nó được import trong mỗi feature module cần đến. Khác với Core Module, Shared Module có thể được import nhiều lần và không nên chứa các service ở phạm vi ứng dụng để tránh các vấn đề về nhiều instance.

### #494. Sự khác biệt giữa Core Module và Shared Module là gì?
**Mức độ:** `Senior`

Core Module chứa các service singleton được import duy nhất một lần trong AppModule (xác thực, logging, HTTP interceptor). Shared Module chứa các component, directive và pipe có thể tái sử dụng được import trong nhiều feature module. Core Module không bao giờ được reimport, trong khi Shared Module được thiết kế để được import ở bất cứ đâu cần thiết mà không gây ra vấn đề về nhiều instance.

### #495. Làm thế nào để cấu trúc feature module cho lazy loading?
**Mức độ:** `Senior`

Đối với lazy loading, hãy tạo một feature module với routing module riêng định nghĩa các route con. Trong AppRoutingModule, sử dụng loadChildren với một hàm import module động. Feature module không nên được import trong AppModule. Với standalone components, sử dụng loadComponent trực tiếp trong route để tải component theo yêu cầu mà không cần tạo module.

### #496. Thực hành tốt nhất để tổ chức service trong một feature module là gì?
**Mức độ:** `Senior`

Sử dụng providedIn root cho các service singleton được chia sẻ trên toàn ứng dụng. Đối với các service đặc thù cho feature module hoặc module lazy-load, sử dụng providedIn với decorator @Injectable (ví dụ providedIn: 'any') và để tree shaking loại bỏ code không sử dụng. Tránh khai báo service trong mảng providers của feature module trừ khi yêu cầu rõ ràng cần một instance mới cho mỗi lần import.

### #497. Lợi ích chính của việc lazy load feature module là gì?
**Mức độ:** `Senior`

Lazy loading giảm kích thước bundle ban đầu bằng cách chỉ tải feature module khi người dùng điều hướng đến các route của chúng. Điều này cải thiện thời gian tải ban đầu của ứng dụng và giảm tiêu thụ băng thông. Các bundle được tạo riêng trong quá trình build, và Angular tự động tải chúng theo yêu cầu. Cách tiếp cận này rất cần thiết cho các ứng dụng lớn với nhiều tính năng.

### #498. Làm thế nào để ngăn việc reimport Core Module một cách vô tình?
**Mức độ:** `Senior`

Thêm một guard trong constructor của Core Module để kiểm tra xem module đã được import hay chưa bằng cách sử dụng @Optional và @SkipSelf để inject tham chiếu đến module cha. Nếu module đã tồn tại, ném ra một lỗi rõ ràng. Kỹ thuật này ngăn các developer vô tình reimport Core Module trong các feature module, từ đó đảm bảo tính duy nhất của service singleton.

### #499. Cấu trúc thư mục nào được khuyến nghị cho ứng dụng Angular có khả năng mở rộng?
**Mức độ:** `Senior`

Cấu trúc được khuyến nghị tách core (service singleton), shared (component có thể tái sử dụng), features (module nghiệp vụ) và assets. Mỗi feature module có tổ chức riêng với components, services, models và routing. Kiến trúc này thuận lợi cho điều hướng, lazy loading và bảo trì. File được tổ chức theo chức năng thay vì theo loại, cải thiện độ kết dính và giảm sự liên kết giữa các module.

### #500. Monorepo với Nx cho Angular là gì?
**Mức độ:** `Senior`

Monorepo với Nx là một workspace duy nhất chứa nhiều ứng dụng Angular và library có thể chia sẻ. Nx cung cấp các công cụ để quản lý phụ thuộc giữa các dự án, chạy lệnh trên các dự án bị ảnh hưởng và trực quan hóa đồ thị phụ thuộc. Cách tiếp cận này cải thiện việc tái sử dụng code, tạo điều kiện cho việc refactoring liên dự án và tối ưu hóa build với caching thông minh và các lệnh affected.

### #501. Lợi ích chính của việc sử dụng Nx để quản lý monorepo Angular là gì?
**Mức độ:** `Senior`

Nx tối ưu hóa build với các lệnh affected chỉ thực thi test và build của các dự án bị ảnh hưởng bởi thay đổi. Computation caching tránh build lại code chưa thay đổi. Nx tạo ra một dependency graph tương tác cho phép trực quan hóa mối quan hệ giữa các dự án. Nó cũng thực thi boundary giữa các library thông qua tag và lint rule, ngăn các phụ thuộc vòng tròn và cải thiện kiến trúc.

### #502. Làm thế nào để tổ chức library trong monorepo Nx?
**Mức độ:** `Senior`

Sử dụng các loại library riêng biệt: feature library (các tính năng nghiệp vụ có thể lazy load), data-access library (service và state management), UI library (component presentational), utility library (helper và hàm tiện ích). Áp dụng tag để định nghĩa boundary và ngăn các phụ thuộc bị cấm. Feature library phụ thuộc vào data-access và UI, nhưng UI và utility không bao giờ nên phụ thuộc vào feature hoặc data-access.

### #503. Sự khác biệt giữa feature library và data-access library trong Nx là gì?
**Mức độ:** `Senior`

Feature library chứa smart component và logic routing cho một tính năng nghiệp vụ có thể lazy load. Nó điều phối UI và dữ liệu. Data-access library chứa các service, state management và lời gọi API không có component UI. Sự phân tách này cho phép tái sử dụng logic nghiệp vụ trong các tính năng khác nhau và tạo điều kiện thuận lợi cho việc kiểm thử bằng cách tách logic dữ liệu khỏi phần hiển thị.

### #504. Làm thế nào để định nghĩa boundary giữa các library trong Nx?
**Mức độ:** `Senior`

Sử dụng tag trong thuộc tính tags của mỗi library (ví dụ: type:feature, scope:admin). Cấu hình các lint rule trong .eslintrc.json với @nx/enforce-module-boundaries để định nghĩa các phụ thuộc được phép. Ví dụ, cấm UI library phụ thuộc vào feature library. Nx tự động phát hiện vi phạm trong khi lint và có thể chặn build nếu các quy tắc không được tuân thủ.

### #505. Lợi ích của computation caching trong Nx là gì?
**Mức độ:** `Senior`

Computation caching của Nx lưu trữ kết quả của build, test và lint. Nếu code và phụ thuộc không thay đổi, Nx sử dụng lại kết quả đã cache thay vì chạy lại các lệnh. Điều này giảm đáng kể thời gian CI/CD và phát triển cục bộ. Cache có thể được chia sẻ giữa các developer thông qua Nx Cloud, cho phép toàn bộ team hưởng lợi từ các build trước đó.

### #506. Làm thế nào để quản lý các phụ thuộc vòng tròn trong monorepo Nx?
**Mức độ:** `Senior`

Các phụ thuộc vòng tròn được Nx phát hiện tự động trong quá trình build và tạo ra lỗi. Để tránh chúng, refactor code bằng cách trích xuất các phụ thuộc chia sẻ vào một library cấp thấp hơn (utility hoặc shared). Sử dụng interface và injection token để đảo ngược phụ thuộc. Đồ thị phụ thuộc của Nx giúp trực quan hóa và xác định các vòng lặp trước khi chúng trở thành vấn đề.

### #507. Sự khác biệt giữa kiến trúc monorepo và kiến trúc micro-frontends là gì?
**Mức độ:** `Senior`

Một monorepo chứa nhiều ứng dụng trong một repository duy nhất với build và deployment thống nhất. Micro-frontend là các ứng dụng độc lập được triển khai riêng và tích hợp tại runtime thông qua Module Federation hoặc iframe. Monorepo thúc đẩy chia sẻ code và tính nhất quán, trong khi micro-frontend ưu tiên sự độc lập của team và triển khai tự chủ. Nx có thể quản lý cả hai cách tiếp cận.

### #508. Khi nào nên chọn kiến trúc monorepo với Nx thay vì multi-repo?
**Mức độ:** `Senior`

Chọn monorepo khi nhiều ứng dụng chia sẻ code (component, service, model) và yêu cầu refactoring đồng bộ. Monorepo tạo điều kiện cho versioning nhất quán, test liên dự án và code review. Chọn multi-repo cho các ứng dụng hoàn toàn độc lập với các chu kỳ release khác nhau và team tự chủ. Monorepo có chi phí ban đầu cao hơn nhưng cải thiện năng suất dài hạn.

### #509. Làm thế nào để tối ưu hóa khả năng mở rộng của kiến trúc Angular enterprise?
**Mức độ:** `Senior`

Sử dụng lazy loading cho tất cả feature module, triển khai OnPush change detection trong các component, áp dụng kiến trúc smart/presentational để tái sử dụng. Sử dụng Nx để quản lý monorepo với boundary nghiêm ngặt giữa các library. Triển khai state management với NgRx cho các ứng dụng phức tạp. Áp dụng tree shaking với providedIn. Giám sát các bundle và Core Web Vitals. Đào tạo team về các pattern kiến trúc để duy trì tính nhất quán.
