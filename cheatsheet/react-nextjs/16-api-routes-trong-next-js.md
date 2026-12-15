# 16. API Routes trong Next.js

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#313** (`Mid-level`) — Route Handler trong Next.js 13+ với App Router là gì?
- **#314** (`Mid-level`) — Làm thế nào để tạo Route Handler xử lý yêu cầu GET?
- **#315** (`Mid-level`) — Sự khác biệt giữa NextResponse và Response tiêu chuẩn là gì?
- **#316** (`Mid-level`) — Làm thế nào để lấy các tham số tìm kiếm (query params) trong Route Handler?
- **#317** (`Mid-level`) — Làm thế nào để xử lý yêu cầu POST và lấy body JSON?
- **#318** (`Mid-level`) — Làm thế nào để xử lý tham số route động trong Route Handler?
- **#319** (`Mid-level`) — Thực hành tốt nhất để xử lý lỗi trong Route Handler là gì?
- **#320** (`Mid-level`) — Làm thế nào để bật CORS trong Route Handler của Next.js?
- **#321** (`Mid-level`) — Sự khác biệt giữa Route Handlers (App Router) và API Routes (Pages Router) là gì?
- **#322** (`Mid-level`) — Route Handler nên bảo vệ một endpoint yêu cầu người dùng đã đăng nhập như thế nào?
- **#323** (`Mid-level`) — Cách tiếp cận tốt nhất để xác thực dữ liệu đầu vào trong Route Handler là gì?
- **#324** (`Mid-level`) — Làm thế nào để xử lý upload file trong Route Handler?
- **#325** (`Mid-level`) — Route Handler nên dùng runtime nào trong một ứng dụng Next.js 16 hiện nay?
- **#326** (`Mid-level`) — Làm thế nào để xử lý cookie trong Route Handler?
- **#327** (`Mid-level`) — Làm thế nào để xử lý request PATCH cho cập nhật một phần?
- **#328** (`Mid-level`) — Phương pháp tốt nhất để cấu trúc mã của một Route Handler phức tạp là gì?
- **#329** (`Mid-level`) — Làm thế nào để triển khai rate limiting trong Route Handler?
- **#330** (`Mid-level`) — Làm thế nào để xử lý request với custom headers trong Route Handler?
- **#331** (`Mid-level`) — Làm thế nào để triển khai phân trang phía server trong một GET Route Handler?
- **#332** (`Mid-level`) — Sự khác biệt giữa việc sử dụng Route Handler và Server Action cho các mutation là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #313. Route Handler trong Next.js 13+ với App Router là gì?
**Mức độ:** `Mid-level`

Route Handler là một hàm server trong file route.ts (hoặc route.js) cho phép tạo các endpoint API tùy chỉnh. Khác với API Routes của Pages Router (thư mục pages/api), Route Handlers nằm trong thư mục app/ và hỗ trợ Web Standard Request/Response. Chúng xử lý các yêu cầu HTTP (GET, POST, PUT, DELETE, v.v.) ở phía server.

### #314. Làm thế nào để tạo Route Handler xử lý yêu cầu GET?
**Mức độ:** `Mid-level`

Để xử lý yêu cầu GET, hãy export một hàm async có tên GET trong file route.ts. Hàm này nhận một đối tượng Request và trả về Response bằng NextResponse.json(). Next.js tự động ánh xạ hàm GET được export với các yêu cầu HTTP GET trên route đó. Các phương thức HTTP khác (POST, PUT, DELETE, PATCH) cũng theo cùng mẫu với tên tương ứng.

### #315. Sự khác biệt giữa NextResponse và Response tiêu chuẩn là gì?
**Mức độ:** `Mid-level`

NextResponse mở rộng lớp Response tiêu chuẩn của Web với các tính năng dành riêng cho Next.js. Nó cung cấp các phương thức tiện lợi như NextResponse.json() để tự động serialize, NextResponse.redirect() để chuyển hướng, và giúp thao tác cookie cùng header dễ dàng hơn. Mặc dù Response tiêu chuẩn vẫn hoạt động, NextResponse được khuyến nghị vì nó đơn giản hóa mã nguồn và tích hợp tốt hơn với hệ sinh thái Next.js.

### #316. Làm thế nào để lấy các tham số tìm kiếm (query params) trong Route Handler?
**Mức độ:** `Mid-level`

Các tham số tìm kiếm được lấy thông qua đối tượng Request bằng cách sử dụng new URL(request.url).searchParams. Phương thức searchParams.get() cho phép lấy một tham số cụ thể. Cách tiếp cận này sử dụng Web API tiêu chuẩn thay vì các giải pháp riêng của Next.js. Bạn cũng có thể truy cập tất cả các tham số hoặc kiểm tra sự tồn tại của chúng bằng has().

### #317. Làm thế nào để xử lý yêu cầu POST và lấy body JSON?
**Mức độ:** `Mid-level`

Để xử lý yêu cầu POST, hãy export một hàm async POST và sử dụng await request.json() để phân tích body JSON. Phương thức bất đồng bộ này sử dụng Web Request API tiêu chuẩn. Điều quan trọng là phải thêm xử lý lỗi bằng try-catch vì việc phân tích có thể thất bại nếu body không phải JSON hợp lệ. Dữ liệu thu được sau đó có thể được xác thực bằng Zod hoặc schema xác thực khác.

### #318. Làm thế nào để xử lý tham số route động trong Route Handler?
**Mức độ:** `Mid-level`

Các tham số động được lấy thông qua tham số thứ hai context.params của hàm handler. Với route app/api/users/[id]/route.ts, id được truy cập bằng params.id. Trong Next.js 15+, params trở thành Promise và cần await params để truy cập giá trị. Cách tiếp cận này nhất quán với hệ thống routing động của App Router.

### #319. Thực hành tốt nhất để xử lý lỗi trong Route Handler là gì?
**Mức độ:** `Mid-level`

Thực hành tốt nhất là sử dụng try-catch và trả về response với các mã trạng thái HTTP phù hợp (400 cho bad request, 401 cho unauthorized, 404 cho not found, 500 cho server error). Sử dụng NextResponse.json() với tham số status giúp chuẩn hóa các response lỗi. Nên ghi log lỗi để giám sát và không bao giờ để lộ chi tiết lỗi nhạy cảm cho client trong production.

### #320. Làm thế nào để bật CORS trong Route Handler của Next.js?
**Mức độ:** `Mid-level`

Để bật CORS, cần thêm các header phù hợp vào response như Access-Control-Allow-Origin, Access-Control-Allow-Methods và Access-Control-Allow-Headers. Cũng cần xử lý request OPTIONS (preflight) bằng cách export một hàm OPTIONS trả về response với status 200 và các header CORS. Để đơn giản hóa, tạo một helper tự động thêm các header này vào tất cả các response của handler là một cách làm tốt.

### #321. Sự khác biệt giữa Route Handlers (App Router) và API Routes (Pages Router) là gì?
**Mức độ:** `Mid-level`

Route Handlers của App Router sử dụng các APIs Request và Response theo chuẩn Web và nằm trong các file route bên trong thư mục app. API Routes của Pages Router nằm trong pages/api và sử dụng các đối tượng req và res kiểu Node.js với một API khác. Route Handlers là lựa chọn được khuyến nghị cho các dự án App Router mới và hỗ trợ streaming response một cách native.

### #322. Route Handler nên bảo vệ một endpoint yêu cầu người dùng đã đăng nhập như thế nào?
**Mức độ:** `Mid-level`

Route Handler là một endpoint HTTP công khai, nên nó phải tự kiểm tra session ở mỗi lần gọi, bằng helper session phía server của thư viện xác thực, và trả về 401 Unauthorized khi không có session. Các hook như useSession chỉ chạy trong client component, còn việc kiểm tra ở proxy chỉ là bộ lọc đầu tiên mang tính lạc quan, không thay thế cho bước kiểm tra này.

### #323. Cách tiếp cận tốt nhất để xác thực dữ liệu đầu vào trong Route Handler là gì?
**Mức độ:** `Mid-level`

Sử dụng thư viện xác thực schema như Zod là phương pháp tốt nhất. Zod cho phép định nghĩa schema theo kiểu TypeScript-first, xác thực dữ liệu bằng .parse() hoặc .safeParse(), và nhận các thông báo lỗi chi tiết. Khi có lỗi xác thực, trả về phản hồi 400 kèm theo các lỗi cụ thể. Điều này đảm bảo tính bảo mật và nhất quán của dữ liệu trước khi xử lý hoặc lưu vào database.

### #324. Làm thế nào để xử lý upload file trong Route Handler?
**Mức độ:** `Mid-level`

Để xử lý upload file, sử dụng await request.formData() để lấy dữ liệu form multipart/form-data. Các file có thể truy cập qua formData.get() và có kiểu File (Web API). Nội dung có thể đọc bằng file.arrayBuffer() hoặc file.text(), sau đó lưu lại (vào ổ đĩa, S3, v.v.). Luôn xác thực kích thước và loại MIME của file để ngăn ngừa các lỗ hổng bảo mật.

### #325. Route Handler nên dùng runtime nào trong một ứng dụng Next.js 16 hiện nay?
**Mức độ:** `Mid-level`

Route Handlers chạy trên Node.js runtime theo mặc định, với quyền truy cập vào tất cả APIs của Node.js. Tùy chọn segment runtime vẫn chấp nhận 'edge', nhưng tài liệu Next.js hiện đánh dấu Edge runtime là đã ngừng hỗ trợ và yêu cầu xóa export runtime. Khi bật Cache Components, tùy chọn runtime hoàn toàn không được hỗ trợ.

### #326. Làm thế nào để xử lý cookie trong Route Handler?
**Mức độ:** `Mid-level`

Từ Next.js 15, cookies() từ next/headers là bất đồng bộ: await nó để lấy cookie store, sau đó gọi get, set hoặc delete với các tùy chọn như httpOnly hoặc sameSite. Next.js 16 đã loại bỏ truy cập đồng bộ, nên cookies().get() không còn hoạt động. Route Handler cũng có thể đọc cookie gửi đến qua request.cookies trên một NextRequest.

### #327. Làm thế nào để xử lý request PATCH cho cập nhật một phần?
**Mức độ:** `Mid-level`

Export một hàm async PATCH, lấy id qua params, parse body bằng await request.json(), sau đó thực hiện cập nhật một phần trong database. Khác với PUT (thay thế hoàn toàn), PATCH chỉ cập nhật các trường được cung cấp. Xác thực dữ liệu bằng Zod và kiểm tra resource tồn tại trước khi cập nhật. Trả về 404 nếu resource không tồn tại, 200 kèm dữ liệu đã cập nhật nếu thành công.

### #328. Phương pháp tốt nhất để cấu trúc mã của một Route Handler phức tạp là gì?
**Mức độ:** `Mid-level`

Phương pháp tốt nhất là giữ Route Handler gọn nhẹ và ủy thác logic nghiệp vụ cho tầng Service. Handler chỉ nên xử lý các khía cạnh HTTP (phân tích request, xác thực, xây dựng response) trong khi Service xử lý logic nghiệp vụ và các thao tác cơ sở dữ liệu. Sự tách biệt này cải thiện khả năng kiểm thử, tái sử dụng mã và tuân thủ Single Responsibility Principle.

### #329. Làm thế nào để triển khai rate limiting trong Route Handler?
**Mức độ:** `Mid-level`

Rate limiting có thể được triển khai bằng cách sử dụng thư viện như @upstash/ratelimit với Redis, hoặc tạo một hệ thống tùy chỉnh với Map trong bộ nhớ. Lưu số lượng request theo IP/người dùng cùng timestamp, kiểm tra giới hạn trước khi xử lý request, và trả về 429 Too Many Requests nếu vượt quá giới hạn. Đối với giải pháp production, sử dụng Redis/Upstash để chia sẻ state giữa nhiều server instance. Thêm header X-RateLimit-Limit và X-RateLimit-Remaining để thông báo cho client.

### #330. Làm thế nào để xử lý request với custom headers trong Route Handler?
**Mức độ:** `Mid-level`

Route Handlers nhận một Request Web tiêu chuẩn, nên request.headers là một đối tượng Headers: gọi get với tên header, vốn không phân biệt chữ hoa chữ thường. Không thể truy cập nó theo chỉ mục như một object thông thường giống trong Pages Router. Hàm headers() từ next/headers cũng hoạt động, nhưng nó là bất đồng bộ và phải được await từ Next.js 15.

### #331. Làm thế nào để triển khai phân trang phía server trong một GET Route Handler?
**Mức độ:** `Mid-level`

Để triển khai phân trang, lấy các tham số page và limit từ query params bằng searchParams.get(). Tính skip bằng (page - 1) * limit và sử dụng skip/take (Prisma) hoặc offset/limit (SQL) cho truy vấn. Trả về dữ liệu đã phân trang cùng metadata (totalCount, totalPages, currentPage, hasNextPage) để hỗ trợ điều hướng phía client. Một phương pháp hiện đại thay thế là cursor-based pagination để có hiệu suất tốt hơn với dataset lớn.

### #332. Sự khác biệt giữa việc sử dụng Route Handler và Server Action cho các mutation là gì?
**Mức độ:** `Mid-level`

Server Actions phù hợp cho các mutation được kích hoạt từ chính component React của bạn: chúng tích hợp với form, useActionState và useFormStatus, và hỗ trợ progressive enhancement. Chúng không phải là một URL công khai ổn định, nên webhook, ứng dụng di động hoặc client bên thứ ba nên gọi một Route Handler, vốn cho phép kiểm soát hoàn toàn các method, headers và mã trạng thái.
