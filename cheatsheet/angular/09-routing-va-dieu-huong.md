# 09. Routing và Điều hướng

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#168** (`Mid-level`) — Router trong Angular là gì?
- **#169** (`Mid-level`) — Module nào cần import để sử dụng routing trong Angular?
- **#170** (`Mid-level`) — Làm thế nào để định nghĩa routes trong Angular?
- **#171** (`Mid-level`) — Làm thế nào để hiển thị nội dung route trong template?
- **#172** (`Mid-level`) — Làm thế nào để tạo một liên kết điều hướng khai báo trong template?
- **#173** (`Mid-level`) — Làm thế nào để điều hướng theo lập trình trong mã TypeScript?
- **#174** (`Mid-level`) — Làm thế nào để định nghĩa một route parameter động?
- **#175** (`Mid-level`) — Làm thế nào để truy cập route parameters trong một component?
- **#176** (`Mid-level`) — Sự khác biệt giữa route parameters và query parameters là gì?
- **#177** (`Mid-level`) — Làm thế nào để truyền query parameters trong khi điều hướng?
- **#178** (`Mid-level`) — Làm thế nào để truy cập query parameters trong một component?
- **#179** (`Mid-level`) — Sự khác biệt giữa snapshot và Observable để truy cập route parameters là gì?
- **#180** (`Mid-level`) — Route guards trong Angular được dùng để làm gì?
- **#181** (`Mid-level`) — Sự khác biệt giữa guards CanActivate và CanDeactivate là gì?
- **#182** (`Mid-level`) — Làm thế nào để triển khai một CanActivate guard với một hàm?
- **#183** (`Mid-level`) — Lazy loading của routes trong Angular là gì?
- **#184** (`Mid-level`) — Làm thế nào để triển khai lazy loading với loadComponent cho một standalone component?
- **#185** (`Mid-level`) — Lợi thế chính của lazy loading routes là gì?
- **#186** (`Mid-level`) — Làm thế nào để định kiểu một liên kết điều hướng đang hoạt động trong Angular?
- **#187** (`Mid-level`) — Tùy chọn queryParamsHandling được dùng để làm gì trong khi điều hướng?
- **#188** (`Mid-level`) — Matrix parameters trong Angular Router là gì?
- **#189** (`Mid-level`) — Sự khác biệt giữa navigate() và navigateByUrl() của Router là gì?
- **#190** (`Mid-level`) — Preloading strategy trong Angular Router được dùng để làm gì?
- **#191** (`Mid-level`) — Resolver trong routing Angular là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #168. Router trong Angular là gì?
**Mức độ:** `Mid-level`

Angular Router cho phép điều hướng giữa các view (component) khác nhau dựa trên URL của trình duyệt. Nó xử lý ánh xạ giữa URL và component, cho phép tạo các ứng dụng single-page với nhiều view. Router theo dõi các thay đổi URL và tải các component phù hợp vào RouterOutlet.

### #169. Module nào cần import để sử dụng routing trong Angular?
**Mức độ:** `Mid-level`

RouterModule là module Angular cung cấp tất cả các service và directive cần thiết cho routing (Router service, RouterOutlet, RouterLink, v.v.). Nó được import từ @angular/router và được cấu hình với các routes thông qua RouterModule.forRoot() cho module chính hoặc RouterModule.forChild() cho feature modules.

### #170. Làm thế nào để định nghĩa routes trong Angular?
**Mức độ:** `Mid-level`

Routes được định nghĩa trong một mảng kiểu Routes, trong đó mỗi đối tượng chỉ định một path và component để hiển thị. Với standalone components (Angular 14+), sử dụng provideRouter(routes) trong cấu hình ứng dụng. Với NgModules, sử dụng RouterModule.forRoot(routes) trong module chính.

### #171. Làm thế nào để hiển thị nội dung route trong template?
**Mức độ:** `Mid-level`

Directive router-outlet đóng vai trò là placeholder nơi Router chèn component tương ứng với route đang hoạt động. Khi người dùng điều hướng đến một route, Angular tải động component liên quan và render nó trong router-outlet. Có thể có nhiều router-outlet được đặt tên cho các route phụ.

### #172. Làm thế nào để tạo một liên kết điều hướng khai báo trong template?
**Mức độ:** `Mid-level`

Directive routerLink tạo các liên kết điều hướng trong template. Nó chấp nhận một đường dẫn dưới dạng chuỗi hoặc mảng cho các routes có tham số. routerLink tự động xử lý điều hướng mà không tải lại trang và cập nhật URL trình duyệt. Có thể sử dụng đường dẫn tương đối hoặc tuyệt đối.

### #173. Làm thế nào để điều hướng theo lập trình trong mã TypeScript?
**Mức độ:** `Mid-level`

Service Router cung cấp phương thức navigate() để điều hướng theo lập trình. Inject Router qua inject() hoặc constructor, sau đó gọi navigate() với một mảng các đoạn URL. Phương thức này hỗ trợ route parameters, query parameters và các tùy chọn điều hướng như relativeTo cho đường dẫn tương đối.

### #174. Làm thế nào để định nghĩa một route parameter động?
**Mức độ:** `Mid-level`

Route parameters được định nghĩa bằng cách thêm dấu hai chấm trước tên tham số trong đường dẫn. Ví dụ, 'product/:id' tạo một tham số 'id' bắt bất kỳ giá trị nào tại vị trí đó trong URL. Có thể có nhiều tham số như 'user/:userId/post/:postId' cho các routes phân cấp.

### #175. Làm thế nào để truy cập route parameters trong một component?
**Mức độ:** `Mid-level`

Inject ActivatedRoute và subscribe vào paramMap (hoặc params) để truy cập route parameters. paramMap là một Observable phát ra mỗi khi tham số thay đổi, cho phép phản ứng với điều hướng trên cùng một route. Để truy cập một lần, sử dụng snapshot.paramMap, cung cấp các giá trị hiện tại mà không cần Observable.

### #176. Sự khác biệt giữa route parameters và query parameters là gì?
**Mức độ:** `Mid-level`

Route parameters là một phần của đường dẫn URL và bắt buộc để khớp với route (ví dụ: /user/123). Query parameters là tùy chọn, được thêm sau ? trong URL (ví dụ: /products?sort=price&page=2). Cái đầu tiên định nghĩa tài nguyên cần hiển thị, cái thứ hai cho phép lọc hoặc cấu hình hiển thị. Query parameters thường tồn tại trong quá trình điều hướng.

### #177. Làm thế nào để truyền query parameters trong khi điều hướng?
**Mức độ:** `Mid-level`

Để truyền query parameters với navigate(), sử dụng tùy chọn queryParams với một đối tượng. Ví dụ: router.navigate(['/products'], { queryParams: { sort: 'price', page: 1 } }) tạo URL /products?sort=price&page=1. Với routerLink, sử dụng binding [queryParams]. Bạn cũng có thể sử dụng queryParamsHandling để giữ lại các query params hiện có.

### #178. Làm thế nào để truy cập query parameters trong một component?
**Mức độ:** `Mid-level`

Inject ActivatedRoute và subscribe vào queryParamMap (hoặc queryParams) để truy cập query parameters. queryParamMap là một Observable phát ra mỗi khi có thay đổi, cho phép phản ứng động. Để truy cập một lần, sử dụng snapshot.queryParamMap. Phương thức get() của ParamMap lấy một giá trị theo khóa.

### #179. Sự khác biệt giữa snapshot và Observable để truy cập route parameters là gì?
**Mức độ:** `Mid-level`

Snapshot cung cấp giá trị tham số tại thời điểm khởi tạo component, hữu ích cho truy cập một lần. Observable (paramMap, queryParamMap) phát ra mỗi khi tham số thay đổi, cho phép phản ứng khi người dùng điều hướng đến cùng route với các tham số khác nhau. Không có Observable, component không được tạo lại và không thấy các tham số mới.

### #180. Route guards trong Angular được dùng để làm gì?
**Mức độ:** `Mid-level`

Route guards kiểm soát điều hướng bằng cách thực thi logic trước khi kích hoạt, hủy kích hoạt hoặc tải một route. Chúng được sử dụng cho xác thực (chặn truy cập vào các routes được bảo vệ), xác minh (kiểm tra dữ liệu trước khi rời đi), lazy loading có điều kiện hoặc tải trước dữ liệu. Chúng trả về một boolean hoặc một Promise/Observable của boolean.

### #181. Sự khác biệt giữa guards CanActivate và CanDeactivate là gì?
**Mức độ:** `Mid-level`

CanActivate thực thi trước khi vào một route để cấp phép hoặc chặn truy cập (ví dụ: kiểm tra xem người dùng đã được xác thực chưa). CanDeactivate thực thi trước khi rời một route để yêu cầu xác nhận (ví dụ: cảnh báo người dùng về các thay đổi chưa lưu). Cái đầu tiên bảo vệ lối vào, cái thứ hai bảo vệ lối ra khỏi một route.

### #182. Làm thế nào để triển khai một CanActivate guard với một hàm?
**Mức độ:** `Mid-level`

Từ Angular 15, sử dụng một functional guard với kiểu CanActivateFn. Tạo một hàm trả về boolean hoặc Observable/Promise. Các service có thể được inject với inject() trực tiếp trong hàm. Sau đó thêm nó vào thuộc tính canActivate của route. Cách tiếp cận này đơn giản hơn class-based guards và được khuyến nghị.

### #183. Lazy loading của routes trong Angular là gì?
**Mức độ:** `Mid-level`

Lazy loading tải các module hoặc component của route chỉ khi người dùng truy cập chúng, thay vì tải tất cả khi khởi động ứng dụng. Điều này giảm kích thước bundle ban đầu và cải thiện thời gian tải. Mã được chia thành các chunk riêng biệt được tải xuống theo yêu cầu. Cần thiết cho các ứng dụng lớn.

### #184. Làm thế nào để triển khai lazy loading với loadComponent cho một standalone component?
**Mức độ:** `Mid-level`

Để lazy load một standalone component, sử dụng thuộc tính loadComponent với một hàm trả về dynamic import. Ví dụ: loadComponent: () => import('./home/home.component').then(m => m.HomeComponent). Component được tải chỉ khi route trở nên hoạt động. Cú pháp này thay thế cách tiếp cận loadChildren cũ cho các module.

### #185. Lợi thế chính của lazy loading routes là gì?
**Mức độ:** `Mid-level`

Lazy loading giảm kích thước bundle JavaScript ban đầu, làm giảm thời gian tải khởi động ứng dụng. Người dùng chỉ tải xuống mã cần thiết cho trang hiện tại, sau đó tải các phần khác theo yêu cầu. Điều này cải thiện First Contentful Paint và Time to Interactive, được đo bằng Core Web Vitals. Cần thiết cho các ứng dụng lớn.

### #186. Làm thế nào để định kiểu một liên kết điều hướng đang hoạt động trong Angular?
**Mức độ:** `Mid-level`

Directive routerLinkActive tự động thêm một class CSS khi route tương ứng đang hoạt động. Ví dụ: routerLinkActive='active-link' thêm class 'active-link' vào liên kết khi route của nó đang hoạt động. Sử dụng [routerLinkActiveOptions]='{exact: true}' để khớp URL chính xác. Hữu ích để làm nổi bật trang hiện tại trong menu điều hướng.

### #187. Tùy chọn queryParamsHandling được dùng để làm gì trong khi điều hướng?
**Mức độ:** `Mid-level`

queryParamsHandling kiểm soát cách các query parameters hiện có được xử lý trong khi điều hướng. Với 'merge', các query params mới được hợp nhất với các query params hiện có. Với 'preserve', các query params hiện tại được giữ lại. Không có tùy chọn này, các query params bị thay thế. Hữu ích để duy trì các bộ lọc hoặc phân trang khi điều hướng giữa các trang.

### #188. Matrix parameters trong Angular Router là gì?
**Mức độ:** `Mid-level`

Matrix parameters là các tham số tùy chọn được gắn vào một đoạn URL cụ thể, được phân tách bằng dấu chấm phẩy (ví dụ: /products;view=grid;filter=new). Không giống như query parameters áp dụng cho toàn bộ URL, matrix params được giới hạn trong một đoạn cụ thể. Chúng hữu ích cho các cấu hình dành riêng cho view mà không ảnh hưởng đến các routes con.

### #189. Sự khác biệt giữa navigate() và navigateByUrl() của Router là gì?
**Mức độ:** `Mid-level`

navigate() chấp nhận một mảng các đoạn URL và hỗ trợ điều hướng tương đối thông qua tùy chọn relativeTo. navigateByUrl() lấy một URL tuyệt đối hoàn chỉnh dưới dạng chuỗi và luôn bỏ qua relativeTo. navigate() linh hoạt hơn cho điều hướng tương đối và soạn URL phức tạp. navigateByUrl() trực tiếp hơn cho các URL hoàn chỉnh.

### #190. Preloading strategy trong Angular Router được dùng để làm gì?
**Mức độ:** `Mid-level`

Một preloading strategy định nghĩa cách các module lazy loaded được tải trước trong nền. PreloadAllModules tải tất cả các module lazy sau khi tải ban đầu. NoPreloading (mặc định) chỉ tải theo yêu cầu. Có thể tạo các chiến lược tùy chỉnh để chỉ tải trước các module được đánh dấu cụ thể (ví dụ: data: { preload: true }). Điều này tối ưu hóa sự đánh đổi giữa thời gian tải ban đầu và điều hướng mượt mà.

### #191. Resolver trong routing Angular là gì?
**Mức độ:** `Mid-level`

Một resolver tải trước dữ liệu trước khi kích hoạt một route. Đó là một hàm hoặc lớp trả về dữ liệu (Observable, Promise hoặc giá trị trực tiếp) có sẵn qua ActivatedRoute.data. Router chờ resolver hoàn thành trước khi hiển thị component. Hữu ích để tránh hiển thị một component trống trong khi chờ dữ liệu, nhưng có thể làm chậm điều hướng nếu dữ liệu tải chậm.
