# 14. API Resources & Authentication

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 0 | Mid-level: 26 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#269** (`Mid-level`) — Trong Laravel, định nghĩa các route API ở đâu theo mặc định?
- **#270** (`Mid-level`) — Lệnh Artisan nào tạo ra một resource controller cho API?
- **#271** (`Mid-level`) — API Resource trong Laravel là gì?
- **#272** (`Mid-level`) — Làm thế nào để tạo một API Resource cho model User?
- **#273** (`Mid-level`) — Làm thế nào để trả về một collection được phân trang với API Resource?
- **#274** (`Mid-level`) — Sự khác biệt giữa Resource và ResourceCollection là gì?
- **#275** (`Mid-level`) — Laravel áp dụng middleware nào theo mặc định cho các route API?
- **#276** (`Mid-level`) — Làm thế nào để định nghĩa một rate limiter tùy chỉnh cho API?
- **#277** (`Mid-level`) — CORS là gì và tại sao nó quan trọng đối với API?
- **#278** (`Mid-level`) — Laravel Sanctum là gì?
- **#279** (`Mid-level`) — Làm thế nào để bảo vệ một route API với Sanctum?
- **#280** (`Mid-level`) — Làm thế nào để tạo một API token cho người dùng với Sanctum?
- **#281** (`Mid-level`) — Sự khác biệt giữa xác thực SPA của Sanctum và xác thực API token là gì?
- **#282** (`Mid-level`) — Làm thế nào để thu hồi một API token của Sanctum?
- **#283** (`Mid-level`) — Token abilities trong Sanctum là gì?
- **#284** (`Mid-level`) — Laravel Passport là gì?
- **#285** (`Mid-level`) — Khi nào nên dùng Passport thay vì Sanctum?
- **#286** (`Mid-level`) — OAuth2 scopes trong Passport là gì?
- **#287** (`Mid-level`) — Làm thế nào để kiểm thử một route API được Sanctum bảo vệ trong các test PHPUnit/Pest?
- **#288** (`Mid-level`) — Làm thế nào để tùy chỉnh cấu trúc JSON của một phản hồi được phân trang trong một ResourceCollection?
- **#289** (`Mid-level`) — Làm thế nào để cấu hình CORS để cho phép một SPA trên một domain khác?
- **#290** (`Mid-level`) — Làm thế nào để thêm metadata tùy chỉnh vào một API Resource?
- **#291** (`Mid-level`) — Làm thế nào để xử lý các quan hệ một cách có điều kiện trong một API Resource?
- **#292** (`Mid-level`) — Làm thế nào để tùy chỉnh số lượng phần tử trên mỗi trang trong phân trang API?
- **#293** (`Mid-level`) — Sự khác biệt giữa paginate() và simplePaginate() là gì?
- **#294** (`Mid-level`) — Làm thế nào để cấu hình Sanctum cho một SPA trên một subdomain khác?

---

## Câu hỏi & Câu trả lời nhanh

### #269. Trong Laravel, định nghĩa các route API ở đâu theo mặc định?
**Mức độ:** `Mid-level`

Các route API được định nghĩa trong file routes/api.php. Các route này tự động được thêm tiền tố /api và áp dụng middleware api theo mặc định. Khác với các route web được định nghĩa trong routes/web.php, các route API không sử dụng session và được thiết kế cho các lệnh gọi stateless (REST, GraphQL, v.v.).

### #270. Lệnh Artisan nào tạo ra một resource controller cho API?
**Mức độ:** `Mid-level`

Lệnh php artisan make:controller PostController --api tạo ra một resource controller được tối ưu cho API. Controller này chứa các method index, store, show, update và destroy, nhưng KHÔNG có method create và edit (vốn dùng để hiển thị form trong web, vô dụng đối với REST API). Tùy chọn --api này tránh code thừa trong ngữ cảnh chỉ dùng API.

### #271. API Resource trong Laravel là gì?
**Mức độ:** `Mid-level`

API Resource là một lớp chuyển đổi (transformation class) chuyển một model Eloquent thành mảng JSON cho các phản hồi API. Nó cho phép kiểm soát chính xác những thuộc tính nào được hiển thị, thêm các trường tính toán, ẩn dữ liệu nhạy cảm (mật khẩu) và quản lý các quan hệ. Điều này tách cấu trúc cơ sở dữ liệu khỏi phản hồi API và đảm bảo tính nhất quán trong định dạng đầu ra.

### #272. Làm thế nào để tạo một API Resource cho model User?
**Mức độ:** `Mid-level`

Lệnh php artisan make:resource UserResource tạo ra một lớp resource trong app/Http/Resources. Lớp này chứa một method toArray định nghĩa những thuộc tính nào của model User sẽ được đưa vào phản hồi JSON. Điều này cho phép tùy chỉnh cấu trúc đầu ra, thêm các trường tính toán và ẩn dữ liệu nhạy cảm như mật khẩu.

### #273. Làm thế nào để trả về một collection được phân trang với API Resource?
**Mức độ:** `Mid-level`

Method UserResource::collection(User::paginate()) trả về một collection được phân trang đã được resource chuyển đổi. Laravel tự động phát hiện phân trang và thêm các key data, links và meta vào phản hồi JSON. Links chứa các URL phân trang (first, last, prev, next) và meta chứa thông tin như current_page, total, per_page. Cách tiếp cận này tránh phân trang thủ công và đảm bảo cấu trúc nhất quán.

### #274. Sự khác biệt giữa Resource và ResourceCollection là gì?
**Mức độ:** `Mid-level`

Một Resource chuyển đổi một model duy nhất (vd: new UserResource($user)) trong khi một ResourceCollection chuyển đổi một collection các model (vd: new UserCollection(User::all())). ResourceCollection cho phép tùy chỉnh cấu trúc tổng thể của collection (wrapper, metadata tùy chỉnh) trong khi Resource::collection() cung cấp cách tiếp cận đơn giản hơn mà không cần tùy chỉnh. Sử dụng ResourceCollection khi cần thêm metadata tùy chỉnh hoặc một wrapper cụ thể.

### #275. Laravel áp dụng middleware nào theo mặc định cho các route API?
**Mức độ:** `Mid-level`

Middleware api được áp dụng tự động cho các route trong routes/api.php. Middleware này gom nhiều lớp bảo vệ: throttle (rate limiting) để giới hạn các request lạm dụng, và KHÔNG nạp session hay cookie (khác với middleware web). Điều này làm cho các route API trở nên stateless theo mặc định, phù hợp với REST, JWT hoặc API token. Rate limiting mặc định được cấu hình trong App\Providers\RouteServiceProvider.

### #276. Làm thế nào để định nghĩa một rate limiter tùy chỉnh cho API?
**Mức độ:** `Mid-level`

Trong boot() của AppServiceProvider, sử dụng RateLimiter::for('api', function) để định nghĩa một rate limiter. Method Limit::perMinute(60)->by($request->user()?->id ?: $request->ip()) giới hạn 60 request mỗi phút được nhận diện theo ID của người dùng đã xác thực hoặc IP nếu chưa xác thực. Điều này bảo vệ khỏi lạm dụng đồng thời phân biệt giữa người dùng đã xác thực và ẩn danh. Có thể định nghĩa nhiều limiter cho các endpoint khác nhau.

### #277. CORS là gì và tại sao nó quan trọng đối với API?
**Mức độ:** `Mid-level`

CORS (Cross-Origin Resource Sharing) là một cơ chế bảo mật của trình duyệt chặn các request JavaScript đến một domain khác với domain của trang. Đối với một API Laravel trên api.example.com được gọi từ app.example.com, phải cấu hình CORS để cho phép origin đó. Laravel bao gồm middleware HandleCors có thể cấu hình qua config/cors.php. Nếu không cấu hình CORS, các lệnh gọi API từ một SPA sẽ thất bại với lỗi bảo mật của trình duyệt.

### #278. Laravel Sanctum là gì?
**Mức độ:** `Mid-level`

Laravel Sanctum là một hệ thống xác thực nhẹ dành cho SPA và mobile. Nó cung cấp hai chế độ: xác thực bằng cookie bảo mật cho SPA first-party (cùng domain, dựa trên session) và xác thực bằng API token cho mobile/third-party. Sanctum đơn giản hơn Passport (không có OAuth2) và lý tưởng cho các trường hợp sử dụng phổ biến. Nó tự động xử lý CSRF, hết hạn token và thu hồi. Được khuyến nghị cho 90% các dự án API Laravel.

### #279. Làm thế nào để bảo vệ một route API với Sanctum?
**Mức độ:** `Mid-level`

Áp dụng middleware auth:sanctum cho route qua ->middleware('auth:sanctum'). Middleware này kiểm tra sự hiện diện của một API token hợp lệ trong header Authorization: Bearer TOKEN hoặc một cookie session hợp lệ (cho SPA). Nếu xác thực thất bại, Laravel tự động trả về lỗi 401 Unauthenticated. Có thể áp dụng middleware cho một nhóm route với Route::middleware(['auth:sanctum'])->group().

### #280. Làm thế nào để tạo một API token cho người dùng với Sanctum?
**Mức độ:** `Mid-level`

Sử dụng method $user->createToken('token-name') trả về một đối tượng chứa token dạng văn bản thuần truy cập qua ->plainTextToken. Token này phải được lưu ở phía client vì nó không bao giờ hiển thị lại được (được hash trong cơ sở dữ liệu). Có thể thêm abilities (quyền) qua createToken('name', ['read', 'write']). Token được dùng trong header Authorization: Bearer TOKEN để xác thực các request API.

### #281. Sự khác biệt giữa xác thực SPA của Sanctum và xác thực API token là gì?
**Mức độ:** `Mid-level`

Xác thực SPA sử dụng cookie bảo mật và session Laravel để xác thực một SPA first-party (cùng domain chính, vd: app.example.com và api.example.com). Nó là stateful và yêu cầu CSRF. Xác thực API token sử dụng Bearer token trong header Authorization cho mobile/third-party, nó là stateless và không yêu cầu CSRF. Chọn SPA cho ứng dụng web cùng domain, API token cho mobile hoặc dịch vụ bên ngoài.

### #282. Làm thế nào để thu hồi một API token của Sanctum?
**Mức độ:** `Mid-level`

Để thu hồi token hiện tại, dùng $request->user()->currentAccessToken()->delete(). Để thu hồi tất cả token của một người dùng, $user->tokens()->delete(). Để thu hồi một token cụ thể, $user->tokens()->where('id', $tokenId)->delete(). Việc thu hồi xóa ngay token khỏi cơ sở dữ liệu, làm cho mọi request với token này trở nên không hợp lệ. Hữu ích cho việc đăng xuất, bảo mật bị xâm phạm hoặc quản lý nhiều session (mobile + web).

### #283. Token abilities trong Sanctum là gì?
**Mức độ:** `Mid-level`

Token abilities là các quyền chi tiết được gán cho một API token. Ví dụ, $user->createToken('mobile', ['posts:read', 'posts:write']) tạo một token với các quyền cụ thể. Trong controller, kiểm tra bằng $request->user()->tokenCan('posts:write') hoặc qua middleware ->middleware('ability:posts:write'). Điều này cho phép tạo nhiều token cho cùng một người dùng với các mức truy cập khác nhau (mobile chỉ đọc, admin toàn quyền).

### #284. Laravel Passport là gì?
**Mức độ:** `Mid-level`

Laravel Passport là một triển khai OAuth2 đầy đủ cho Laravel, cho phép phát hành access token và refresh token cho các ứng dụng third-party. Nó hỗ trợ nhiều grant type (authorization code, password, client credentials, implicit). Sử dụng Passport khi cần cho phép các ứng dụng bên ngoài truy cập API (giống như GitHub/Google cho phép ứng dụng bên thứ ba truy cập). Đối với các trường hợp đơn giản (mobile, SPA), Sanctum được ưu tiên vì nhẹ hơn và không có sự phức tạp của OAuth2.

### #285. Khi nào nên dùng Passport thay vì Sanctum?
**Mức độ:** `Mid-level`

Sử dụng Passport khi cần triển khai OAuth2 để cấp quyền cho các ứng dụng third-party truy cập API (như cho phép một ứng dụng mobile bên thứ ba kết nối qua dịch vụ của bạn). Passport xử lý OAuth2 scope, refresh token, client credentials. Đối với các trường hợp đơn giản (ứng dụng mobile của riêng bạn, SPA first-party), Sanctum là quá đủ. Passport thêm sự phức tạp (các bảng OAuth bổ sung, quản lý client) chỉ hữu ích nếu cần OAuth2.

### #286. OAuth2 scopes trong Passport là gì?
**Mức độ:** `Mid-level`

OAuth2 scopes định nghĩa các quyền mà một ứng dụng bên thứ ba yêu cầu trong quá trình ủy quyền OAuth2. Ví dụ, scope 'read-posts' cấp quyền chỉ đọc, 'write-posts' cấp quyền tạo/sửa. Được định nghĩa trong AuthServiceProvider qua Passport::tokensCan(['read-posts' => 'Read posts']). Người dùng thấy các scope được yêu cầu trên màn hình đồng ý OAuth2. Bảo vệ các route bằng ->middleware('scope:read-posts') hoặc ->middleware('scopes:read-posts,write-posts').

### #287. Làm thế nào để kiểm thử một route API được Sanctum bảo vệ trong các test PHPUnit/Pest?
**Mức độ:** `Mid-level`

Sử dụng Sanctum::actingAs($user, ['ability']) để mô phỏng xác thực trong các test. Ví dụ, Sanctum::actingAs(User::factory()->create(), ['view-tasks']) rồi $this->get('/api/tasks')->assertOk(). Điều này tạo một token tạm thời chỉ hợp lệ cho test. Có thể kiểm thử abilities bằng cách bỏ qua một quyền bắt buộc và xác minh assertForbidden(). Tránh việc thực sự tạo token và đơn giản hóa việc kiểm thử API đã xác thực.

### #288. Làm thế nào để tùy chỉnh cấu trúc JSON của một phản hồi được phân trang trong một ResourceCollection?
**Mức độ:** `Mid-level`

Ghi đè method paginationInformation($request, $paginated, $default) trong ResourceCollection. Method này nhận dữ liệu đã phân trang và metadata mặc định (links, meta). Có thể thêm các key tùy chỉnh như $default['links']['custom'] = 'https://example.com' hoặc sửa đổi meta. Trả về mảng $default đã được sửa đổi. Hữu ích để thêm thông tin bổ sung như total_revenue, average_rating trong metadata phân trang.

### #289. Làm thế nào để cấu hình CORS để cho phép một SPA trên một domain khác?
**Mức độ:** `Mid-level`

Cấu hình config/cors.php với 'allowed_origins' => ['https://app.example.com'] để cho phép một domain cụ thể. Đặt 'supports_credentials' => true để cho phép cookie (cần thiết cho xác thực SPA của Sanctum). Laravel mặc định bao gồm middleware HandleCors trong nhóm api. Đối với dev cục bộ, dùng 'allowed_origins_patterns' => ['/localhost:\d+/'] để chấp nhận tất cả các port localhost. Tránh dùng '*' trong môi trường production (rủi ro bảo mật).

### #290. Làm thế nào để thêm metadata tùy chỉnh vào một API Resource?
**Mức độ:** `Mid-level`

Sử dụng method ->additional(['meta' => ['version' => '1.0']]) trên resource trước khi trả về. Ví dụ, return UserResource::collection($users)->additional(['meta' => ['total_revenue' => 50000]]). Metadata được thêm vào cùng cấp với 'data' trong phản hồi JSON. Hữu ích để thêm thông tin toàn cục như phiên bản API, thống kê tổng hợp, timestamp cache. Cách khác: ghi đè with($request) trong Resource để thêm các key gốc.

### #291. Làm thế nào để xử lý các quan hệ một cách có điều kiện trong một API Resource?
**Mức độ:** `Mid-level`

Sử dụng whenLoaded('relation') để bao gồm một quan hệ chỉ khi nó đã được eager load. Ví dụ, 'posts' => PostResource::collection($this->whenLoaded('posts')) tránh N+1 bằng cách chỉ bao gồm posts nếu User::with('posts') đã được gọi. Đối với điều kiện tùy chỉnh, dùng when($condition, $value). Điều này cho phép tạo các resource linh hoạt thích ứng theo ngữ cảnh (danh sách vs chi tiết) mà không cần lặp lại code.

### #292. Làm thế nào để tùy chỉnh số lượng phần tử trên mỗi trang trong phân trang API?
**Mức độ:** `Mid-level`

Sử dụng paginate($perPage) với giá trị mong muốn, ví dụ User::paginate(20). Để cho client chọn, đọc từ query string: paginate($request->input('per_page', 15)). Giới hạn bằng min/max để tránh lạm dụng: paginate(min($request->per_page ?? 15, 100)). Laravel tự động thêm query param per_page vào các liên kết phân trang. Cách khác: simplePaginate() cho phân trang không đếm tổng (hiệu năng cao hơn với bảng lớn).

### #293. Sự khác biệt giữa paginate() và simplePaginate() là gì?
**Mức độ:** `Mid-level`

paginate() thực thi một COUNT(*) để lấy tổng số phần tử và tạo tất cả các liên kết (first, last, prev, next). simplePaginate() KHÔNG đếm tổng và chỉ tạo prev/next, điều này hiệu năng hơn nhiều trên các bảng lớn (không có COUNT tốn kém). Dùng simplePaginate() cho các timeline kiểu Twitter/Facebook nơi không hiển thị tổng số. Dùng paginate() khi cần hiển thị 'Trang 3 trên 45' với phân trang được đánh số.

### #294. Làm thế nào để cấu hình Sanctum cho một SPA trên một subdomain khác?
**Mức độ:** `Mid-level`

Cấu hình config/sanctum.php với 'stateful' => ['app.example.com'] để cho phép subdomain. Trong config/session.php, đặt 'domain' => '.example.com' (có dấu chấm) để chia sẻ cookie trên tất cả các subdomain. Cấu hình CORS trong config/cors.php với 'supports_credentials' => true và 'allowed_origins' bao gồm subdomain. Phía frontend, axios.defaults.withCredentials = true để gửi cookie cross-domain. Điều này cho phép xác thực SPA giữa api.example.com và app.example.com.
