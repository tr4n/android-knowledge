# 25. Triển khai & Môi trường Production với Next.js

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#495** (`Senior`) — output: 'standalone' trong next.config.js thay đổi điều gì khi triển khai bằng Docker?
- **#496** (`Senior`) — Bạn build một image Docker duy nhất rồi promote nó từ staging lên production. Vì sao giá trị NEXT_PUBLIC_API_URL thấy trong trình duyệt vẫn không đổi?
- **#497** (`Senior`) — Nhiều instance self-hosted, mỗi instance được tạo từ một lần next build riêng, đứng sau một load balancer. Server Actions thất bại ngẫu nhiên với lỗi "Failed to find Server Action". Cách nào khắc phục?
- **#498** (`Senior`) — Một ứng dụng Next.js self-hosted stream các trang động bình thường khi truy cập trực tiếp vào server, nhưng khi đứng sau nginx thì các Suspense fallback không bao giờ hiện ra và mỗi trang được trả về trọn vẹn trong một lần. Bạn nên thay đổi gì?
- **#499** (`Senior`) — Đâu là nơi bắt tập trung các lỗi phía server từ quá trình render, Route Handlers và Server Actions để chuyển tiếp chúng đến một dịch vụ giám sát?
- **#500** (`Senior`) — Khi nào nên dùng ISR thay vì SSR trong Next.js?
- **#501** (`Senior`) — Trong Next.js 16 không dùng Cache Components, một lời gọi fetch phía server hoạt động thế nào khi không đặt tùy chọn cache?
- **#502** (`Senior`) — Cách cấu hình Docker multi-stage để tối ưu hóa build Next.js?
- **#503** (`Senior`) — Ở production, một lỗi được throw trong Server Component chỉ hiển thị thông báo chung chung trong error.js. Làm thế nào để tìm ra lỗi gốc?
- **#504** (`Senior`) — Cách tiếp cận nào ưu tiên cho log có cấu trúc trong môi trường production Next.js?
- **#505** (`Senior`) — Trong Next.js 16, một Route Handler nhận webhook gọi revalidateTag('products', 'max'). Những người truy cập tiếp theo nhận được gì?
- **#506** (`Senior`) — Trong Next.js 16.4, một Route Handler vẫn export runtime = 'edge'. Tài liệu khuyến nghị gì?
- **#507** (`Senior`) — Làm thế nào quản lý secret nhạy cảm trong Docker cho Next.js?
- **#508** (`Senior`) — Chiến lược nào áp dụng để tối ưu hóa Core Web Vitals trong production?
- **#509** (`Senior`) — Làm thế nào cấu hình health check trong deployment Docker Next.js?
- **#510** (`Senior`) — Cách tiếp cận nào cho cache phân tán trong deployment đa vùng?
- **#511** (`Senior`) — Làm thế nào triển khai rate limiting cho Route Handlers trên các triển khai serverless hoặc nhiều instance?
- **#512** (`Senior`) — Cấu hình nào áp dụng cho security headers trong production Next.js?
- **#513** (`Senior`) — Làm thế nào giảm cold start của các serverless Route Handlers có truy vấn cơ sở dữ liệu?
- **#514** (`Senior`) — Chiến lược nào áp dụng cho giám sát hiệu suất thời gian thực?

---

## Câu hỏi & Câu trả lời nhanh

### #495. output: 'standalone' trong next.config.js thay đổi điều gì khi triển khai bằng Docker?
**Mức độ:** `Senior`

Khi output được đặt là standalone, next build dùng file tracing để chỉ sao chép những file mà server cần vào .next/standalone, kèm theo một server.js tối giản thay thế cho next start. Các thư mục public và .next/static mặc định không được sao chép, vì lý tưởng nhất là để CDN phục vụ chúng, nên Dockerfile phải sao chép chúng vào một cách tường minh.

### #496. Bạn build một image Docker duy nhất rồi promote nó từ staging lên production. Vì sao giá trị NEXT_PUBLIC_API_URL thấy trong trình duyệt vẫn không đổi?
**Mức độ:** `Senior`

Next.js thay thế mỗi tham chiếu process.env.NEXT_PUBLIC_ bằng một giá trị cứng trong quá trình next build, nên giá trị từ môi trường build bị đóng băng vào JavaScript. Với một image được promote qua nhiều môi trường, hãy đọc giá trị ở phía server tại thời điểm request rồi truyền nó xuống client.

### #497. Nhiều instance self-hosted, mỗi instance được tạo từ một lần next build riêng, đứng sau một load balancer. Server Actions thất bại ngẫu nhiên với lỗi "Failed to find Server Action". Cách nào khắc phục?
**Mức độ:** `Senior`

Next.js mã hóa các biến closure của Server Functions và tạo một khóa mới cho mỗi lần build. Các instance được build riêng rẽ giữ các khóa khác nhau, nên instance này không thể giải mã action do instance khác chuẩn bị. Đặt NEXT_SERVER_ACTIONS_ENCRYPTION_KEY khi chạy next build giúp mọi instance dùng chung một khóa.

### #498. Một ứng dụng Next.js self-hosted stream các trang động bình thường khi truy cập trực tiếp vào server, nhưng khi đứng sau nginx thì các Suspense fallback không bao giờ hiện ra và mỗi trang được trả về trọn vẹn trong một lần. Bạn nên thay đổi gì?
**Mức độ:** `Senior`

Streaming gửi các phần HTML khi từng Suspense boundary được resolve. Một reverse proxy có buffer response sẽ giữ lại các phần đó cho đến cuối, nên trình duyệt nhận toàn bộ trang cùng một lúc. Hướng dẫn self-hosting của Next.js khuyến nghị tắt buffering trong nginx, ví dụ bằng cách gửi header X-Accel-Buffering với giá trị no.

### #499. Đâu là nơi bắt tập trung các lỗi phía server từ quá trình render, Route Handlers và Server Actions để chuyển tiếp chúng đến một dịch vụ giám sát?
**Mức độ:** `Senior`

Từ Next.js 15, file instrumentation có thể export onRequestError. Hàm này chạy khi server bắt được một lỗi và nhận vào lỗi đó, thông tin chi tiết của request và một context cho biết lỗi đến từ render, Route Handler, Server Action hay Proxy. Error boundary chỉ thấy được những lỗi đến được client.

### #500. Khi nào nên dùng ISR thay vì SSR trong Next.js?
**Mức độ:** `Senior`

ISR (Incremental Static Regeneration) là tối ưu cho nội dung thay đổi thỉnh thoảng nhưng không phải mỗi yêu cầu, như bài đăng blog hay trang sản phẩm. Trang tĩnh được phục vụ ngay lập tức từ cache, sau đó được tái tạo ở nền theo khoảng thời gian revalidate đã định. SSR tạo trang mỗi yêu cầu, cần thiết cho nội dung thời gian thực nghiêm ngặt nhưng tốn nhiều tài nguyên máy chủ hơn.

### #501. Trong Next.js 16 không dùng Cache Components, một lời gọi fetch phía server hoạt động thế nào khi không đặt tùy chọn cache?
**Mức độ:** `Senior`

Từ Next.js 15, kết quả fetch không được lưu vào cache của server trừ khi bạn đặt cache là force-cache hoặc một giá trị next.revalidate. Trên một route không dùng các request-time APIs, lời gọi chạy một lần trong next build và kết quả nằm trong trang được prerender; nếu không, nó chạy ở mỗi request. Next.js 14 mặc định cache fetch.

### #502. Cách cấu hình Docker multi-stage để tối ưu hóa build Next.js?
**Mức độ:** `Senior`

Dockerfile multi-stage cài đặt các phụ thuộc và chạy next build trong một stage builder, sau đó bắt đầu một stage cuối sạch chỉ sao chép những gì server cần để chạy. DevDependencies, file mã nguồn và toolchain build ở lại trong builder, giúp thu nhỏ image và bề mặt tấn công của nó.

### #503. Ở production, một lỗi được throw trong Server Component chỉ hiển thị thông báo chung chung trong error.js. Làm thế nào để tìm ra lỗi gốc?
**Mức độ:** `Senior`

Ở production, Next.js loại bỏ message của các lỗi được chuyển từ Server Components xuống client để không rò rỉ chi tiết nhạy cảm, và gắn thêm một digest. Cùng digest đó được ghi log kèm lỗi đầy đủ trên server, nên bạn chỉ cần tìm nó trong log hoặc công cụ giám sát.

### #504. Cách tiếp cận nào ưu tiên cho log có cấu trúc trong môi trường production Next.js?
**Mức độ:** `Senior`

Winston và Pino tạo ra log JSON có cấu trúc với các cấp độ và siêu dữ liệu ngữ cảnh, mà các nền tảng như Datadog, CloudWatch hoặc Elasticsearch có thể đánh index và truy vấn. Các lời gọi console.log thông thường với tiền tố thủ công chỉ cho ra văn bản tự do, khó lọc hơn nhiều theo cấp độ, request hay người dùng.

### #505. Trong Next.js 16, một Route Handler nhận webhook gọi revalidateTag('products', 'max'). Những người truy cập tiếp theo nhận được gì?
**Mức độ:** `Senior`

Đối số thứ hai của revalidateTag quy định nội dung cũ được phép phục vụ trong bao lâu. Với profile max được khuyến nghị, dữ liệu gắn tag được đánh dấu là stale và request tiếp theo nhận phiên bản đã cache trong khi quá trình revalidate diễn ra. Để đảm bảo read-your-own-writes trong Server Action, updateTag sẽ làm dữ liệu hết hạn ngay lập tức.

### #506. Trong Next.js 16.4, một Route Handler vẫn export runtime = 'edge'. Tài liệu khuyến nghị gì?
**Mức độ:** `Senior`

Cấu hình segment runtime hiện liệt kê Edge là deprecated: tài liệu yêu cầu xóa export khỏi các file route, và vì Node.js là runtime mặc định, có quyền truy cập toàn bộ Node.js APIs, nên không cần thay thế. Khi bật Cache Components, ngay cả runtime = 'nodejs' cũng phải bỏ đi.

### #507. Làm thế nào quản lý secret nhạy cảm trong Docker cho Next.js?
**Mức độ:** `Senior`

Secret chỉ nên đến container khi nó khởi động, dưới dạng biến môi trường do nền tảng hoặc trình quản lý secret cung cấp. Standalone output sao chép .env và .env.production vào thư mục của nó, còn các biến NEXT_PUBLIC_ và khóa env của next.config.js được inline vào bundle JavaScript lúc build, nên không nơi nào trong số đó an toàn để chứa secret.

### #508. Chiến lược nào áp dụng để tối ưu hóa Core Web Vitals trong production?
**Mức độ:** `Senior`

next/image dùng width và height để giữ chỗ cho hình ảnh, tránh dịch chuyển layout (CLS), và prop preload của nó bắt đầu tải ảnh hero sớm để cải thiện LCP. Dynamic import giữ các client component nặng ngoài bundle ban đầu. Lazy load ảnh LCP sẽ làm nó bị chậm lại. INP đã thay thế FID trong Core Web Vitals từ năm 2024.

### #509. Làm thế nào cấu hình health check trong deployment Docker Next.js?
**Mức độ:** `Senior`

Một route chuyên dụng như /api/health, xây dựng dưới dạng Route Handler, cung cấp cho container một endpoint nhẹ mà lệnh HEALTHCHECK hoặc probe của orchestrator có thể gọi. Khác với việc chỉ kiểm tra tiến trình, nó còn phát hiện được server vẫn đang chạy nhưng không còn trả lời request, và có thể kiểm tra các phụ thuộc quan trọng như cơ sở dữ liệu.

### #510. Cách tiếp cận nào cho cache phân tán trong deployment đa vùng?
**Mức độ:** `Senior`

Redis với nhân rộng đa vùng hoặc các giải pháp như Upstash (Redis serverless) cho phép chia sẻ cache giữa tất cả các instance Next.js đã triển khai. Cache ISR mặc định là cục bộ với từng instance, gây ra sự không nhất quán trong các kiến trúc đa máy chủ. Cache phân tán đảm bảo revalidatePath vô hiệu hóa cache toàn cục, không chỉ trên instance cục bộ. Đối với Vercel, cache Edge được phân tán tự động mà không cần cấu hình thêm.

### #511. Làm thế nào triển khai rate limiting cho Route Handlers trên các triển khai serverless hoặc nhiều instance?
**Mức độ:** `Senior`

Các serverless function và nhiều container không dùng chung bộ nhớ, nên bộ đếm trong tiến trình chỉ giới hạn lưu lượng theo từng instance và bị reset ở mỗi cold start. Một store dùng chung như Redis, hoặc dịch vụ managed xây dựng trên nó như Upstash Ratelimit, giữ một bộ đếm duy nhất cho mỗi key trên mọi instance. Trong Next.js 16, việc kiểm tra này có thể chạy trong proxy.

### #512. Cấu hình nào áp dụng cho security headers trong production Next.js?
**Mức độ:** `Senior`

Hàm headers trong next.config.js áp dụng Content-Security-Policy, Strict-Transport-Security, X-Frame-Options và X-Content-Type-Options cho mọi response hoặc cho các đường dẫn được chọn. CSP với nonce theo từng request không thể đặt ở đó vì config là tĩnh, nên nó được tạo trong proxy. HSTS không thể đặt bằng thẻ meta.

### #513. Làm thế nào giảm cold start của các serverless Route Handlers có truy vấn cơ sở dữ liệu?
**Mức độ:** `Senior`

Mỗi cold start phải trả giá cho việc tải mọi module được import, nên trì hoãn các thư viện nặng bằng dynamic import giúp giảm bớt khối lượng đó. Tạo database client một lần ở phạm vi module và kết nối qua một pooler cho phép các lần gọi warm tái sử dụng nó mà không làm cạn kiệt kết nối. Edge runtime không hỗ trợ các Node.js APIs native, nên các driver phụ thuộc vào chúng không thể chạy ở đó.

### #514. Chiến lược nào áp dụng cho giám sát hiệu suất thời gian thực?
**Mức độ:** `Senior`

Dữ liệu thực địa từ người dùng thực, thu thập bằng useReportWebVitals hoặc sản phẩm như Vercel Speed Insights, cho thấy từng trang hoạt động thế nào với khách truy cập trên các Core Web Vitals như LCP, INP và CLS. Một APM như Datadog theo dõi các request server và lời gọi cơ sở dữ liệu. Các công cụ lab như Lighthouse giúp debug nhưng không thay thế được dữ liệu thực địa.
