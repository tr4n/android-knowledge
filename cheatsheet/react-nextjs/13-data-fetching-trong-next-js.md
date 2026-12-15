# 13. Data Fetching trong Next.js

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#247** (`Mid-level`) — Khi bật Cache Components, Next.js xử lý thế nào với một Server Component await một fetch không được cache?
- **#248** (`Mid-level`) — Tùy chọn cache của fetch nào tương đương với getStaticProps trong Pages Router?
- **#249** (`Mid-level`) — Làm thế nào để buộc data fetching động trên mỗi request (tương đương getServerSideProps)?
- **#250** (`Mid-level`) — Làm thế nào để triển khai ISR (Incremental Static Regeneration) với revalidation mỗi giờ?
- **#251** (`Mid-level`) — Với Cache Components, làm thế nào để một hàm dữ liệu được cache làm mới khoảng mỗi giờ?
- **#252** (`Mid-level`) — Mục đích của hàm generateStaticParams trong một route động là gì?
- **#253** (`Mid-level`) — Trong một Server Action tạo bài viết, làm thế nào để bài viết mới hiển thị ngay khi danh sách bài viết được cache với tag 'posts'?
- **#254** (`Mid-level`) — Làm thế nào để gắn tag cho một fetch để cho phép revalidation theo yêu cầu chi tiết?
- **#255** (`Mid-level`) — Sự khác biệt giữa revalidateTag và revalidatePath là gì?
- **#256** (`Mid-level`) — Mục đích của component Suspense trong ngữ cảnh data fetching của Next.js là gì?
- **#257** (`Mid-level`) — Vai trò của file loading.js trong App Router là gì?
- **#258** (`Mid-level`) — Thực hành tốt nhất để fetch nhiều nguồn dữ liệu độc lập trong Server Component là gì?
- **#259** (`Mid-level`) — Khi nào nên ưu tiên SSG (Static Site Generation) hơn SSR?
- **#260** (`Mid-level`) — Lợi thế chính của ISR (Incremental Static Regeneration) so với SSG cổ điển là gì?
- **#261** (`Mid-level`) — Mục đích của unstable_cache trong ngữ cảnh data fetching của Next.js là gì?
- **#262** (`Mid-level`) — Next.js tự động xử lý các fetch giống nhau trong các Server Components khác nhau như thế nào?
- **#263** (`Mid-level`) — Một hàm được đánh dấu use cache cần locale của người dùng hiện tại, được lưu trong cookie. Pattern được khuyến nghị là gì?
- **#264** (`Mid-level`) — Nhiều Server Components gọi cùng một truy vấn Prisma trong một lần render. Làm thế nào để truy vấn chỉ chạy một lần mỗi request?
- **#265** (`Mid-level`) — Kể từ Next.js 15, theo mặc định fetch làm gì với data cache lâu dài của Next.js?
- **#266** (`Mid-level`) — Làm thế nào để xử lý lỗi fetch trong Server Component?
- **#267** (`Mid-level`) — Next.js tối ưu hóa điều hướng với component Link như thế nào?
- **#268** (`Mid-level`) — Với Cache Components, một component render crypto.randomUUID() và cần giá trị mới ở mỗi request. Component đó nên làm gì?
- **#269** (`Mid-level`) — Partial Prerendering (PPR) trong Next.js là gì?
- **#270** (`Mid-level`) — Chiến lược cache nào nên ưu tiên cho trang e-commerce với danh mục sản phẩm và giá cả?

---

## Câu hỏi & Câu trả lời nhanh

### #247. Khi bật Cache Components, Next.js xử lý thế nào với một Server Component await một fetch không được cache?
**Mức độ:** `Mid-level`

Với Cache Components, không có gì được cache trừ khi bạn thêm directive use cache. Một fetch không được cache không thể hoàn tất trong quá trình prerender, nên nó chạy theo từng request. Next.js sẽ cảnh báo trừ khi fetch đó nằm trong Suspense, khi đó fallback của Suspense được đưa vào static shell trong khi dữ liệu được stream đến. Nó vẫn chạy phía server, không bao giờ chạy trên trình duyệt.

### #248. Tùy chọn cache của fetch nào tương đương với getStaticProps trong Pages Router?
**Mức độ:** `Mid-level`

Tùy chọn cache: 'force-cache' yêu cầu Next.js cache phản hồi cho đến khi được vô hiệu hóa thủ công, tương đương với getStaticProps. Chiến lược này tạo ra nội dung tĩnh được cache vô thời hạn. Tùy chọn 'no-store' tương đương với getServerSideProps (re-fetch mỗi request), trong khi next.revalidate tương đương với getStaticProps có revalidate (ISR).

### #249. Làm thế nào để buộc data fetching động trên mỗi request (tương đương getServerSideProps)?
**Mức độ:** `Mid-level`

Tùy chọn cache: 'no-store' vô hiệu hóa hoàn toàn bộ nhớ cache và buộc re-fetch trong mỗi request, tương đương với getServerSideProps. Chiến lược này đảm bảo dữ liệu luôn mới nhưng tăng độ trễ. Sử dụng cho dữ liệu thời gian thực (dashboard, thông báo, giá trực tiếp) nơi tính mới quan trọng.

### #250. Làm thế nào để triển khai ISR (Incremental Static Regeneration) với revalidation mỗi giờ?
**Mức độ:** `Mid-level`

Tùy chọn next.revalidate nhận số giây, nên một giờ là 3600. Nó không chấp nhận chuỗi thời lượng như '1h', còn 3600000 là con số tính bằng mili giây, nếu đọc theo giây thì nghĩa là hơn 40 ngày. Kết hợp revalidate với no-store là xung đột: Next.js bỏ qua cả hai tùy chọn và cảnh báo trong môi trường development. Khi hết một giờ, bản stale vẫn được phục vụ trong khi nó được làm mới.

### #251. Với Cache Components, làm thế nào để một hàm dữ liệu được cache làm mới khoảng mỗi giờ?
**Mức độ:** `Mid-level`

Bên trong một scope use cache, cacheLife đặt khoảng thời gian entry còn mới, và profile hours có sẵn sẽ revalidate mỗi giờ. Các tùy chọn segment như revalidate bị loại bỏ khi Cache Components được bật. cacheTag chỉ gắn nhãn cho một entry để vô hiệu hóa on-demand, còn revalidateTag dành cho Server Actions hoặc Route Handlers, không dành cho code được cache.

### #252. Mục đích của hàm generateStaticParams trong một route động là gì?
**Mức độ:** `Mid-level`

generateStaticParams trả về danh sách params cần prerender tại build time, tương đương với getStaticPaths trong App Router. Theo mặc định, các URLs không có trong danh sách đó không bị từ chối: chúng được render ở lần truy cập đầu tiên và được cache cho những người truy cập sau. Metadata đến từ generateMetadata, không phải từ hàm này.

### #253. Trong một Server Action tạo bài viết, làm thế nào để bài viết mới hiển thị ngay khi danh sách bài viết được cache với tag 'posts'?
**Mức độ:** `Mid-level`

updateTag được thiết kế cho read-your-own-writes trong Server Actions: nó làm hết hạn dữ liệu có tag ngay lập tức, nên request tiếp theo sẽ chờ dữ liệu mới. revalidateTag với profile max chỉ đánh dấu dữ liệu là stale và phục vụ danh sách cũ trong khi làm mới, và dạng một tham số của nó đã bị deprecated. cacheTag chỉ gắn nhãn cho các entry, còn noStore không động đến chúng.

### #254. Làm thế nào để gắn tag cho một fetch để cho phép revalidation theo yêu cầu chi tiết?
**Mức độ:** `Mid-level`

Tùy chọn next: { tags: ['posts'] } liên kết một hoặc nhiều tag với request fetch. Các tag này cho phép vô hiệu hóa cache có chọn lọc qua revalidateTag('posts'). Nhiều fetch có thể chia sẻ cùng một tag để vô hiệu hóa theo nhóm, hoặc có nhiều tag để kiểm soát chi tiết. Chiến lược thiết yếu cho các ứng dụng có nhiều mutation (CMS, dashboard, e-commerce).

### #255. Sự khác biệt giữa revalidateTag và revalidatePath là gì?
**Mức độ:** `Mid-level`

revalidateTag vô hiệu hóa tất cả các request có tag cụ thể (kiểm soát chi tiết theo loại dữ liệu), trong khi revalidatePath vô hiệu hóa tất cả dữ liệu của toàn bộ route (ví dụ: '/blog'). revalidateTag linh hoạt hơn cho các mutation cụ thể (tạo/xóa bài viết), revalidatePath đơn giản hơn để vô hiệu hóa toàn bộ trang. Kết hợp cả hai dựa trên nhu cầu chi tiết.

### #256. Mục đích của component Suspense trong ngữ cảnh data fetching của Next.js là gì?
**Mức độ:** `Mid-level`

Suspense cho phép streaming HTML dần dần bằng cách hiển thị fallback trong khi fetch dữ liệu bất đồng bộ. Next.js gửi shell của trang ngay lập tức (TTFB tốt hơn), sau đó stream các component chậm khi dữ liệu của chúng đến. Chiến lược này cải thiện hiệu suất cảm nhận: người dùng thấy nội dung nhanh chóng thay vì chờ đợi trang trống. Kết hợp với React.lazy để code splitting.

### #257. Vai trò của file loading.js trong App Router là gì?
**Mức độ:** `Mid-level`

loading.js tự động xác định một Suspense boundary cho route, hiển thị nội dung của nó trong khi page.js đang tải. Next.js tự động bọc page.js với <Suspense fallback={<Loading />}>. Pattern này tránh việc bọc thủ công từng trang với Suspense, và đảm bảo phản hồi hình ảnh nhất quán trong khi điều hướng. File này áp dụng cho các layout và trang con.

### #258. Thực hành tốt nhất để fetch nhiều nguồn dữ liệu độc lập trong Server Component là gì?
**Mức độ:** `Mid-level`

Các request độc lập nên được khởi chạy cùng lúc: Promise.all chỉ chờ bằng thời gian của request chậm nhất, trong khi await chúng lần lượt sẽ cộng dồn thời gian và tạo ra waterfall. Một Server Component có thể await dữ liệu trực tiếp, nên useEffect và các custom hook để fetch, vốn thuộc về client-side fetching, là không cần thiết ở đó.

### #259. Khi nào nên ưu tiên SSG (Static Site Generation) hơn SSR?
**Mức độ:** `Mid-level`

SSG tạo các trang tại build time, cung cấp TTFB tốt nhất (phản hồi gần như tức thì qua CDN) và giảm tải máy chủ. Ưu tiên cho nội dung ít được sửa đổi: blog, docs, trang marketing, e-commerce (với ISR cho giá). SSR phù hợp với nội dung được cá nhân hóa (dashboard, hồ sơ người dùng) hoặc dữ liệu thời gian thực. Trade-off: SSG cần rebuild để cập nhật, SSR cung cấp tính mới nhưng tăng độ trễ.

### #260. Lợi thế chính của ISR (Incremental Static Regeneration) so với SSG cổ điển là gì?
**Mức độ:** `Mid-level`

ISR kết hợp ưu điểm của SSG (hiệu suất CDN) và SSR (tính mới của dữ liệu) thông qua chiến lược stale-while-revalidate: Next.js phục vụ nội dung được cache (nhanh) trong khi tái tạo trong nền nếu hết hạn. Không cần rebuild đầy đủ cho các cập nhật. Lý tưởng cho e-commerce (giá/kho hàng), blog thường xuyên, dashboard bán tĩnh. Trade-off: request đầu tiên sau khi hết hạn vẫn thấy phiên bản cũ.

### #261. Mục đích của unstable_cache trong ngữ cảnh data fetching của Next.js là gì?
**Mức độ:** `Mid-level`

unstable_cache cho phép cache các query ORM/database không sử dụng fetch (Prisma, Drizzle, raw SQL). Nó bọc một hàm async, xác định cache key, thời gian revalidation và các tag để vô hiệu hóa theo yêu cầu. Thiết yếu để áp dụng các chiến lược cache Next.js (ISR, tag) cho các nguồn dữ liệu không phải fetch. Cảnh báo: API không ổn định, có thể thay đổi.

### #262. Next.js tự động xử lý các fetch giống nhau trong các Server Components khác nhau như thế nào?
**Mức độ:** `Mid-level`

Next.js memoize các cuộc gọi fetch GET có cùng URL và options trong một lượt render phía server: nếu Header và Sidebar request cùng một URL, chỉ một cuộc gọi mạng được thực hiện. Cơ chế này chỉ kéo dài trong một lần render, tách biệt với data cache lâu dài, không áp dụng trong Route Handlers và không bao gồm các cuộc gọi ORM.

### #263. Một hàm được đánh dấu use cache cần locale của người dùng hiện tại, được lưu trong cookie. Pattern được khuyến nghị là gì?
**Mức độ:** `Mid-level`

Các hàm được cache không thể gọi cookies(), headers() hay đọc searchParams, và hạn chế này áp dụng theo call stack. Đọc giá trị trong một component không được cache rồi truyền nó làm tham số: các tham số là một phần của cache key, nên mỗi locale có entry riêng. Truyền promise cookies() chưa được resolve sẽ khiến build bị treo, và tag không bao giờ thay đổi key.

### #264. Nhiều Server Components gọi cùng một truy vấn Prisma trong một lần render. Làm thế nào để truy vấn chỉ chạy một lần mỗi request?
**Mức độ:** `Mid-level`

React cache() memoize một hàm trong phạm vi một request phía server, nên mọi component gọi nó với cùng tham số sẽ dùng chung một kết quả. Fetch memoization chỉ áp dụng cho các cuộc gọi fetch GET, một biến module sẽ làm rò rỉ dữ liệu giữa các người dùng và các request, còn cache của useMemo chỉ cục bộ trong một component, nên hai component không thể chia sẻ kết quả của nó.

### #265. Kể từ Next.js 15, theo mặc định fetch làm gì với data cache lâu dài của Next.js?
**Mức độ:** `Mid-level`

Next.js 15 đã bỏ mặc định force-cache của Next.js 13 và 14: một fetch không có options không còn được lưu vào data cache. Điều này không hoàn toàn giống no-store, vì khi không có Cache Components, một route không dùng API phụ thuộc vào request vẫn có thể được prerender tại build. Để cache, truyền force-cache hoặc next.revalidate, hoặc gọi fetch bên trong một hàm use cache.

### #266. Làm thế nào để xử lý lỗi fetch trong Server Component?
**Mức độ:** `Mid-level`

Tạo file error.js ở cấp route để tự động bắt các lỗi fetch qua Error Boundary. Next.js bọc page.js với boundary này. Để kiểm soát chi tiết, sử dụng try/catch trong component và trả về fallback UI. Các lỗi không được bắt sẽ bubble up đến error.js cha gần nhất. Pattern được khuyến nghị: error.js cho lỗi nghiêm trọng, try/catch cục bộ cho fallback graceful.

### #267. Next.js tối ưu hóa điều hướng với component Link như thế nào?
**Mức độ:** `Mid-level`

Trong production, Link prefetch các route khi chúng đi vào viewport, nên code và dữ liệu cần cho trang tiếp theo thường đã sẵn sàng trước khi người dùng click. Các route hoàn toàn tĩnh được prefetch toàn bộ, còn với route động thì chỉ phần dùng chung, như layout và loading UI hoặc App Shell, được tải trước. Đặt prefetch thành false để tắt.

### #268. Với Cache Components, một component render crypto.randomUUID() và cần giá trị mới ở mỗi request. Component đó nên làm gì?
**Mức độ:** `Mid-level`

connection() báo cho Next.js chờ một request đến trước khi tiếp tục, nên giá trị ngẫu nhiên được tạo theo từng request, và Suspense giữ phần còn lại của trang trong static shell. Chỉ riêng Suspense không làm một component trở thành động, use cache sẽ chia sẻ một giá trị duy nhất giữa các người dùng, và tùy chọn segment dynamic bị loại bỏ khi dùng Cache Components.

### #269. Partial Prerendering (PPR) trong Next.js là gì?
**Mức độ:** `Mid-level`

Partial Prerendering tạo một static shell từ nội dung tĩnh và nội dung được cache, được phục vụ ngay lập tức, trong khi các phần không được cache hoặc phụ thuộc thời điểm request nằm sau Suspense được stream theo từng request. Nó không còn là thử nghiệm: experimental.ppr đã bị loại bỏ trong Next.js 16, và PPR là mô hình rendering mặc định khi cacheComponents được đặt thành true trong next.config.

### #270. Chiến lược cache nào nên ưu tiên cho trang e-commerce với danh mục sản phẩm và giá cả?
**Mức độ:** `Mid-level`

ISR với revalidation ngắn (60-300 giây) cho các trang sản phẩm: hiệu suất CDN + tính mới của giá/kho hàng. Kết hợp với tag (next: { tags: ['product', 'price'] }) để vô hiệu hóa theo yêu cầu qua revalidateTag sau các mutation (cập nhật giá, kho hàng). Các trang tĩnh (danh mục, trang chủ) sử dụng SSG với revalidation dài (3600 giây). Dữ liệu người dùng (giỏ hàng, tài khoản) được giữ trong SSR hoặc Client Components với React Query.
