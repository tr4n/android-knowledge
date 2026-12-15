# 18. Standalone Components

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#362** (`Mid-level`) — Standalone component trong Angular là gì?
- **#363** (`Mid-level`) — Làm thế nào để khai báo một standalone component?
- **#364** (`Mid-level`) — Làm thế nào để import một component khác vào một standalone component?
- **#365** (`Mid-level`) — Hàm nào được sử dụng để bootstrap một ứng dụng với một standalone component?
- **#366** (`Mid-level`) — Làm thế nào để cấu hình các providers toàn cục với bootstrapApplication?
- **#367** (`Mid-level`) — Một standalone component có thể được sử dụng trong NgModule hiện có không?
- **#368** (`Mid-level`) — Lợi thế chính của standalone components so với NgModules là gì?
- **#369** (`Mid-level`) — Làm thế nào để cấu hình routing trong một ứng dụng standalone?
- **#370** (`Mid-level`) — Làm thế nào để triển khai lazy loading với standalone components?
- **#371** (`Mid-level`) — Thuộc tính nào của decorator @Component cho phép định nghĩa providers cụ thể cho component trong chế độ standalone?
- **#372** (`Mid-level`) — Lệnh Angular CLI nào tạo ra một standalone component kể từ Angular 17?
- **#373** (`Mid-level`) — CommonModule có thể được sử dụng trong một standalone component không?
- **#374** (`Mid-level`) — Cấu trúc điển hình của file main.ts với standalone components là gì?
- **#375** (`Mid-level`) — Làm thế nào để di chuyển một component NgModule sang standalone?
- **#376** (`Mid-level`) — Hàm provider nào được sử dụng để cấu hình HttpClient trong một ứng dụng standalone?
- **#377** (`Mid-level`) — Khi nào vẫn sử dụng NgModules với Angular 17+?
- **#378** (`Mid-level`) — Sự khác biệt giữa imports và declarations trong bối cảnh standalone components là gì?
- **#379** (`Mid-level`) — Làm thế nào để kiểm thử một standalone component với TestBed?

---

## Câu hỏi & Câu trả lời nhanh

### #362. Standalone component trong Angular là gì?
**Mức độ:** `Mid-level`

Standalone component là một component Angular đặt standalone: true trong decorator @Component của nó. Điều này cho phép component quản lý imports và providers của riêng nó mà không cần NgModule. Standalone components đơn giản hóa kiến trúc bằng cách loại bỏ nhu cầu về các module trung gian để tổ chức các phụ thuộc.

### #363. Làm thế nào để khai báo một standalone component?
**Mức độ:** `Mid-level`

Để tạo một standalone component, chỉ cần thêm thuộc tính standalone: true vào decorator @Component. Khai báo đơn giản này làm cho component độc lập với bất kỳ NgModule nào và cho phép quản lý imports và providers trực tiếp trong metadata của component, loại bỏ nhu cầu khai báo bên ngoài trong một module.

### #364. Làm thế nào để import một component khác vào một standalone component?
**Mức độ:** `Mid-level`

Trong một standalone component, các phụ thuộc (component, directive, pipe) được thêm trực tiếp vào mảng imports của decorator @Component. Mỗi component có thể import các standalone component khác, directive, pipe hoặc thậm chí các NgModule cổ điển. Điều này loại bỏ nhu cầu về NgModule trung gian để quản lý các phụ thuộc giữa các component và đơn giản hóa kiến trúc.

### #365. Hàm nào được sử dụng để bootstrap một ứng dụng với một standalone component?
**Mức độ:** `Mid-level`

Để khởi động một ứng dụng Angular với một standalone component, sử dụng hàm bootstrapApplication với component gốc và một cấu hình tùy chọn. Hàm này thay thế platformBrowserDynamic().bootstrapModule() cũ cần thiết với NgModules. Tham số thứ hai cho phép cấu hình các providers toàn cục, routing, HttpClient và các dịch vụ khác thông qua ApplicationConfig.

### #366. Làm thế nào để cấu hình các providers toàn cục với bootstrapApplication?
**Mức độ:** `Mid-level`

Các providers toàn cục được cấu hình bằng cách truyền một đối tượng ApplicationConfig làm tham số thứ hai cho bootstrapApplication, chứa một mảng providers với các service và hàm cấu hình. Cách tiếp cận này thay thế mảng providers của AppModule và cho phép cấu hình các service, routing với provideRouter, HttpClient với provideHttpClient và các tính năng framework khác theo phong cách hàm.

### #367. Một standalone component có thể được sử dụng trong NgModule hiện có không?
**Mức độ:** `Mid-level`

Một standalone component có thể được sử dụng trong một NgModule cổ điển bằng cách thêm nó vào mảng imports (không phải declarations) của NgModule. Điều này cho phép di chuyển từng bước: tạo các component mới dưới dạng standalone trong khi vẫn giữ nguyên kiến trúc NgModule hiện có. Khả năng tương tác này tạo điều kiện cho việc áp dụng từng bước các standalone components.

### #368. Lợi thế chính của standalone components so với NgModules là gì?
**Mức độ:** `Mid-level`

Standalone components đơn giản hóa kiến trúc Angular một cách đáng kể bằng cách loại bỏ nhu cầu về NgModules trung gian để tổ chức các phụ thuộc. Mỗi component trực tiếp quản lý các imports của nó, giảm boilerplate và làm cho mã dễ đọc hơn. Điều này cũng tạo điều kiện cho lazy loading và cải thiện tree-shaking, mặc dù lợi ích về hiệu suất phụ thuộc vào triển khai cụ thể.

### #369. Làm thế nào để cấu hình routing trong một ứng dụng standalone?
**Mức độ:** `Mid-level`

Trong một ứng dụng standalone, routing được cấu hình với hàm provideRouter được cung cấp trong mảng providers của bootstrapApplication. Hàm này thay thế RouterModule.forRoot từ NgModules và chấp nhận các tùy chọn bổ sung như withViewTransitions cho hiệu ứng chuyển trang, withDebugTracing cho việc gỡ lỗi, hoặc withPreloading cho việc tải trước route. Cách tiếp cận hàm này linh hoạt hơn và tree-shakable.

### #370. Làm thế nào để triển khai lazy loading với standalone components?
**Mức độ:** `Mid-level`

Lazy loading của standalone components được thực hiện với thuộc tính loadComponent trong cấu hình route, chấp nhận một hàm trả về một Promise động của component. Cách tiếp cận này đơn giản hơn loadChildren với NgModules, vì nó tải trực tiếp component mà không cần một module trung gian. Để lazy load nhiều route liên quan, hãy sử dụng loadChildren với một mảng route hoặc một file routing riêng.

### #371. Thuộc tính nào của decorator @Component cho phép định nghĩa providers cụ thể cho component trong chế độ standalone?
**Mức độ:** `Mid-level`

Standalone components sử dụng cùng mảng providers trong decorator @Component như các component cổ điển để định nghĩa các providers thuộc phạm vi component. Mỗi instance của component nhận được một instance service duy nhất, tạo ra một phạm vi cô lập. Chức năng này vẫn giữ nguyên giữa NgModules và standalone, đảm bảo tính nhất quán trong việc quản lý dependency injection trên các kiến trúc khác nhau.

### #372. Lệnh Angular CLI nào tạo ra một standalone component kể từ Angular 17?
**Mức độ:** `Mid-level`

Kể từ Angular 17, CLI tạo standalone components mặc định với ng generate component my-component (hoặc ng g c my-component). Không còn cần thiết phải thêm cờ --standalone. Để tạo một component dựa trên NgModule cổ điển, hãy sử dụng --standalone=false. Thay đổi này phản ánh khuyến nghị của Angular là ưu tiên standalone components cho các ứng dụng mới.

### #373. CommonModule có thể được sử dụng trong một standalone component không?
**Mức độ:** `Mid-level`

Một standalone component có thể import CommonModule trong mảng imports của nó để truy cập các directive thông dụng (ngIf, ngFor, ngClass, v.v.) và pipes (date, currency, v.v.). Ví dụ: @Component({ standalone: true, imports: [CommonModule], ... }). Cách khác, kể từ Angular 15+, có thể chỉ import các directive cần thiết (NgIf, NgFor) để có tree-shaking tốt hơn.

### #374. Cấu trúc điển hình của file main.ts với standalone components là gì?
**Mức độ:** `Mid-level`

File main.ts của một ứng dụng standalone thường chứa lời gọi bootstrapApplication với component gốc và một cấu hình riêng. Cấu hình (appConfig) thường được trích xuất vào một file riêng như app.config.ts, xuất một đối tượng ApplicationConfig với các providers cần thiết cho routing, HttpClient, animations, v.v. Cấu trúc này tách bootstrap khỏi cấu hình một cách rõ ràng, cải thiện tính dễ đọc, khả năng bảo trì và khả năng kiểm thử của ứng dụng.

### #375. Làm thế nào để di chuyển một component NgModule sang standalone?
**Mức độ:** `Mid-level`

Việc di chuyển component thủ công yêu cầu ba bước: 1) Thêm standalone: true vào decorator @Component, 2) Sao chép các phụ thuộc (component, directive, pipe) từ mảng imports của NgModule sang mảng imports của component, 3) Xóa component khỏi mảng declarations của NgModule. Angular CLI cũng cung cấp di chuyển tự động với ng generate @angular/core:standalone.

### #376. Hàm provider nào được sử dụng để cấu hình HttpClient trong một ứng dụng standalone?
**Mức độ:** `Mid-level`

Để cấu hình HttpClient trong một ứng dụng standalone, sử dụng hàm provideHttpClient từ @angular/common/http trong mảng providers của bootstrapApplication. Hàm này thay thế HttpClientModule.forRoot cũ và chấp nhận các tùy chọn như withInterceptors để cấu hình interceptors theo phong cách hàm, withFetch để sử dụng Fetch API gốc hoặc withJsonpSupport để kích hoạt JSONP. Cách tiếp cận hàm này cải thiện tree-shaking.

### #377. Khi nào vẫn sử dụng NgModules với Angular 17+?
**Mức độ:** `Mid-level`

NgModules vẫn được hỗ trợ trong Angular 17+ nhưng được coi là legacy. Chúng có liên quan để duy trì các ứng dụng hiện có hoặc trong quá trình di chuyển từng bước sang standalone. Đối với các ứng dụng mới, Angular khuyến nghị mạnh mẽ standalone components vì tính đơn giản và khả năng tree-shaking tốt hơn. CLI tạo các dự án standalone theo mặc định kể từ Angular 17.

### #378. Sự khác biệt giữa imports và declarations trong bối cảnh standalone components là gì?
**Mức độ:** `Mid-level`

Trong standalone components, chỉ có mảng imports tồn tại để khai báo các phụ thuộc (component, directive, pipe, module). Khái niệm declarations không tồn tại cho standalone components, vì chúng tự khai báo thông qua standalone: true. Điều này đơn giản hóa kiến trúc so với NgModules, nơi declarations dùng để khai báo các component của module và imports để import các module khác.

### #379. Làm thế nào để kiểm thử một standalone component với TestBed?
**Mức độ:** `Mid-level`

Để kiểm thử một standalone component, sử dụng TestBed.configureTestingModule bằng cách đặt component vào mảng imports thay vì declarations. Các phụ thuộc của component có thể được mock hoặc import theo nhu cầu kiểm thử. Cách tiếp cận này tương tự như kiểm thử các component NgModule, chỉ có mảng được sử dụng thay đổi. Các phương thức kiểm thử tương tự (fixture, detectChanges, query) vẫn hợp lệ cho các bài kiểm thử đơn vị và tích hợp.
