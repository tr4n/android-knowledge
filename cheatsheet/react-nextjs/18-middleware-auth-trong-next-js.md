# 18. Middleware & Auth trong Next.js

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#351** (`Mid-level`) — Proxy (trước đây là middleware) trong Next.js 16 là gì?
- **#352** (`Mid-level`) — Đặt file proxy ở đâu trong dự án Next.js 16 với App Router?
- **#353** (`Mid-level`) — Làm thế nào để xác định các route mà proxy thực thi?
- **#354** (`Mid-level`) — Ưu điểm chính của việc sử dụng NextAuth.js cho xác thực là gì?
- **#355** (`Mid-level`) — Làm thế nào để bảo vệ một route bằng proxy của Next.js?
- **#356** (`Mid-level`) — Sự khác biệt giữa JWT và session trong quản lý xác thực là gì?
- **#357** (`Mid-level`) — Làm thế nào để truy cập phiên người dùng trong Server Component của Next.js với NextAuth?
- **#358** (`Mid-level`) — Thuộc tính cookie nào là thiết yếu cho bảo mật trong production?
- **#359** (`Mid-level`) — Làm thế nào để triển khai hệ thống RBAC (Role-Based Access Control) trong Next.js?
- **#360** (`Mid-level`) — Thực hành tốt nhất để xử lý việc làm mới JWT hết hạn là gì?
- **#361** (`Mid-level`) — File proxy.ts trong Next.js 16 sử dụng runtime nào?
- **#362** (`Mid-level`) — Tại sao proxy chỉ nên đọc cookie session thay vì truy vấn cơ sở dữ liệu?
- **#363** (`Mid-level`) — Trong proxy, lệnh gọi nào đưa trình duyệt đến /login để thanh địa chỉ hiển thị URL mới?
- **#364** (`Mid-level`) — Làm thế nào để thêm headers tùy chỉnh trong middleware?
- **#365** (`Mid-level`) — Sự khác biệt giữa credentials provider và OAuth provider trong NextAuth là gì?
- **#366** (`Mid-level`) — Làm thế nào để tránh vòng lặp redirect vô hạn trong middleware?
- **#367** (`Mid-level`) — Callback nào của NextAuth thêm role của người dùng vào token khi đăng nhập?
- **#368** (`Mid-level`) — Làm thế nào để xử lý đăng xuất (logout) với NextAuth?
- **#369** (`Mid-level`) — Tại sao nên sử dụng sameSite: 'lax' hoặc 'strict' cho cookie xác thực?
- **#370** (`Mid-level`) — Matcher của proxy bỏ qua /settings. Điều gì xảy ra với các Server Actions được dùng trên trang đó?
- **#371** (`Mid-level`) — Tại sao kiểm tra xác thực trong một layout dùng chung là không đủ để bảo vệ các trang con?
- **#372** (`Mid-level`) — Trong proxy, làm thế nào để truyền header user ID chỉ đến Server Components?

---

## Câu hỏi & Câu trả lời nhanh

### #351. Proxy (trước đây là middleware) trong Next.js 16 là gì?
**Mức độ:** `Mid-level`

Proxy (file proxy.ts, trước Next.js 16 được gọi là middleware) chạy trước khi các route được render. Dựa trên yêu cầu đến, nó có thể chuyển hướng, rewrite, đặt headers hoặc phản hồi trực tiếp, nên rất hữu ích cho việc chuyển hướng xác thực và logging. Nó không phải là component, hook hay Route Handler.

### #352. Đặt file proxy ở đâu trong dự án Next.js 16 với App Router?
**Mức độ:** `Mid-level`

Next.js tìm một file proxy.ts (hoặc .js) duy nhất ở thư mục gốc của dự án, hoặc bên trong src nếu dự án sử dụng nó, cùng cấp với app hoặc pages. Đây không phải là file của route segment, nên nó không bao giờ nằm trong app. Tên cũ middleware.ts đã bị deprecated từ Next.js 16 và có một codemod để đổi tên nó.

### #353. Làm thế nào để xác định các route mà proxy thực thi?
**Mức độ:** `Mid-level`

Object config tùy chọn được export từ proxy.ts nhận một matcher: một đường dẫn, một mảng đường dẫn hoặc các mẫu regex, kèm điều kiện has và missing. Nếu không có matcher, proxy chạy trên mọi yêu cầu, kể cả _next/static, _next/image và các file public, nên logic xác thực cần loại trừ chúng.

### #354. Ưu điểm chính của việc sử dụng NextAuth.js cho xác thực là gì?
**Mức độ:** `Mid-level`

NextAuth.js (Auth.js) cung cấp sẵn các OAuth providers được cấu hình trước, quản lý phiên bằng JWT hoặc database adapter, callbacks và bảo vệ CSRF tích hợp. Đây là một thư viện chạy trên server của bạn với một secret; bạn vẫn phải kiểm tra phân quyền trong code server của mình và tự chọn nơi lưu trữ người dùng.

### #355. Làm thế nào để bảo vệ một route bằng proxy của Next.js?
**Mức độ:** `Mid-level`

Proxy đọc cookie session từ yêu cầu và trả về một redirect đến trang login khi không có, trước khi bất cứ thứ gì được render. Điều kiện trong matcher chỉ quyết định proxy có chạy hay không, và một layout trả về null không ngăn được việc truy cập các segment lồng nhau hay Server Actions.

### #356. Sự khác biệt giữa JWT và session trong quản lý xác thực là gì?
**Mức độ:** `Mid-level`

JWT mang dữ liệu người dùng trong một token đã ký do client giữ, nên server không lưu gì và dễ mở rộng, nhưng khó thu hồi trước khi hết hạn. Session giữ dữ liệu trên server sau một ID, cho phép thu hồi ngay lập tức nhưng đổi lại phải lưu trữ và tra cứu ở mỗi yêu cầu.

### #357. Làm thế nào để truy cập phiên người dùng trong Server Component của Next.js với NextAuth?
**Mức độ:** `Mid-level`

Sử dụng hàm getServerSession() từ NextAuth với cấu hình authOptions cho phép lấy session phía server trong Server Components. Cách tiếp cận này hiệu quả hơn useSession() vì không cần Client Component. getServerSession truy cập trực tiếp cookies của request mà không cần hydration phía client.

### #358. Thuộc tính cookie nào là thiết yếu cho bảo mật trong production?
**Mức độ:** `Mid-level`

Thuộc tính httpOnly giữ cookie nằm ngoài document.cookie, nên một script được tiêm vào qua lỗ hổng XSS không thể đọc và đánh cắp token phiên. Nó không ngăn trình duyệt gửi cookie kèm các yêu cầu, nên nó bổ sung cho các biện pháp bảo vệ khác chứ không thay thế chúng.

### #359. Làm thế nào để triển khai hệ thống RBAC (Role-Based Access Control) trong Next.js?
**Mức độ:** `Mid-level`

Đặt vai trò vào session đã ký hoặc JWT, dùng proxy cho các redirect nhanh, sau đó xác minh lại vai trò trong Server Components, Server Actions và Route Handlers, gần với dữ liệu. Kiểm tra phía client, localStorage và các điều kiện cookie trong config đều có thể bị người dùng chỉnh sửa, nên chúng chỉ dùng để định hình UI.

### #360. Thực hành tốt nhất để xử lý việc làm mới JWT hết hạn là gì?
**Mức độ:** `Mid-level`

Sử dụng refresh token có thời gian sống dài và access token ngắn. Khi access token hết hạn, sử dụng refresh token để lấy access token mới mà không cần yêu cầu lại credentials. Refresh token phải được lưu trữ an toàn (httpOnly cookie) và có chiến lược xoay vòng để hạn chế rủi ro bị đánh cắp.

### #361. File proxy.ts trong Next.js 16 sử dụng runtime nào?
**Mức độ:** `Mid-level`

Kể từ Next.js 16, proxy chạy trên runtime của Node.js và việc đặt tùy chọn runtime trong file proxy sẽ gây lỗi. Trước đây middleware mặc định chạy trên Edge, Node.js chỉ trở thành một lựa chọn từ 15.2 và ổn định từ 15.5. Proxy chạy trước khi routing, nên runtime của một segment không được áp dụng.

### #362. Tại sao proxy chỉ nên đọc cookie session thay vì truy vấn cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Proxy chạy cho mọi yêu cầu khớp với matcher, kể cả các route được prefetch, nên một truy vấn cơ sở dữ liệu ở đó sẽ làm chậm mọi lần điều hướng. Tài liệu khuyến nghị kiểm tra lạc quan (optimistic) từ cookie trong proxy và kiểm tra bảo mật với cơ sở dữ liệu trong một Data Access Layer. Next.js không ký cookie session của bạn; thư viện session của bạn mới làm việc đó.

### #363. Trong proxy, lệnh gọi nào đưa trình duyệt đến /login để thanh địa chỉ hiển thị URL mới?
**Mức độ:** `Mid-level`

NextResponse.redirect trả về một phản hồi chuyển hướng khiến trình duyệt gửi yêu cầu đến /login, với URL tuyệt đối được tạo từ request.url. Rewrite phục vụ nội dung của /login dưới URL gốc, header Location chỉ có ý nghĩa trên phản hồi 3xx hoặc 201, còn Response.json trả về body 401 thay vì một lần điều hướng.

### #364. Làm thế nào để thêm headers tùy chỉnh trong middleware?
**Mức độ:** `Mid-level`

Sử dụng NextResponse.next() rồi gọi response.headers.set() để thêm headers tùy chỉnh. Hữu ích cho việc thêm headers bảo mật (CSP, HSTS), caching hoặc CORS. Headers được áp dụng trước khi response được gửi đến client, cho phép kiểm soát chi tiết các chính sách bảo mật.

### #365. Sự khác biệt giữa credentials provider và OAuth provider trong NextAuth là gì?
**Mức độ:** `Mid-level`

Credentials provider gọi hàm authorize của bạn để kiểm tra email và password mà bạn tự lưu trữ và xác minh. OAuth provider đưa người dùng đến bên thứ ba như Google hoặc GitHub, nơi nắm giữ credentials. OAuth giúp tránh phải xử lý mật khẩu; Credentials cho nhiều quyền kiểm soát hơn và cũng nhiều trách nhiệm hơn.

### #366. Làm thế nào để tránh vòng lặp redirect vô hạn trong middleware?
**Mức độ:** `Mid-level`

Loại trừ các route login/signup khỏi matcher của middleware, hoặc kiểm tra rằng đích redirect không phải là route hiện tại. Sử dụng request.nextUrl.pathname để so sánh và tránh redirect đến cùng một trang. Xác định điều kiện rõ ràng (nếu chưa xác thực VÀ không ở /login, thì redirect) để phá vỡ vòng lặp.

### #367. Callback nào của NextAuth thêm role của người dùng vào token khi đăng nhập?
**Mức độ:** `Mid-level`

Với chiến lược JWT, callback jwt chạy khi token được tạo và cập nhật, và chỉ nhận user lúc đăng nhập, nên đó là nơi bạn sao chép role vào token. Sau đó callback session sao chép nó từ token vào session mà client nhìn thấy; signIn và redirect không thể thay đổi dữ liệu token.

### #368. Làm thế nào để xử lý đăng xuất (logout) với NextAuth?
**Mức độ:** `Mid-level`

Sử dụng hàm signOut() của NextAuth ở phía client để tự động xóa phiên và cookie. Gọi signOut với redirect: false cho phép xử lý điều hướng thủ công. Ở phía server, hãy vô hiệu hóa phiên trong cơ sở dữ liệu nếu cần. NextAuth xử lý việc dọn dẹp hoàn toàn các token và cookie bảo mật.

### #369. Tại sao nên sử dụng sameSite: 'lax' hoặc 'strict' cho cookie xác thực?
**Mức độ:** `Mid-level`

SameSite kiểm soát việc trình duyệt có đính kèm cookie vào các yêu cầu bắt nguồn từ site khác hay không. Strict không bao giờ gửi; Lax vẫn gửi cookie với các điều hướng GET cấp cao nhất như liên kết, giúp việc đăng nhập vẫn hoạt động trong khi chặn hầu hết CSRF. Quyền truy cập từ script, việc chỉ gửi qua HTTPS và phạm vi domain do các thuộc tính cookie khác thiết lập.

### #370. Matcher của proxy bỏ qua /settings. Điều gì xảy ra với các Server Actions được dùng trên trang đó?
**Mức độ:** `Mid-level`

Server Functions không phải là các route riêng biệt: chúng là các yêu cầu POST gửi đến route nơi chúng được sử dụng, nên một matcher loại trừ đường dẫn đó cũng bỏ qua chúng. Hãy coi mỗi Server Action như một endpoint công khai và xác minh session và role bên trong nó, bất kể proxy làm gì.

### #371. Tại sao kiểm tra xác thực trong một layout dùng chung là không đủ để bảo vệ các trang con?
**Mức độ:** `Mid-level`

Với partial rendering, một layout dùng chung được giữ nguyên khi điều hướng giữa các trang con của nó, nên việc kiểm tra trong đó không chạy ở mỗi lần đổi route, và việc ẩn children không ngăn chúng được render hay lọt vào RSC payload. Thay vào đó, hãy kiểm tra xác thực trong page hoặc trong data access layer.

### #372. Trong proxy, làm thế nào để truyền header user ID chỉ đến Server Components?
**Mức độ:** `Mid-level`

Truyền headers dưới key request giúp chúng có sẵn ở phía upstream, nơi Server Components đọc chúng bằng headers(). Nếu truyền headers trực tiếp vào next(), hoặc đặt chúng trên response, thì chúng sẽ được gửi đến trình duyệt. Helper headers() từ next/headers chỉ đọc và không thể thêm header.
