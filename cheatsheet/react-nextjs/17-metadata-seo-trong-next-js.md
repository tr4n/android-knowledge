# 17. Metadata & SEO trong Next.js

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#333** (`Mid-level`) — Phương pháp được khuyến nghị để định nghĩa metadata trong Next.js App Router là gì?
- **#334** (`Mid-level`) — Làm thế nào để tạo metadata động dựa trên các tham số route trong Next.js?
- **#335** (`Mid-level`) — Next.js xử lý việc hợp nhất metadata giữa các layouts lồng nhau và pages như thế nào?
- **#336** (`Mid-level`) — Lợi ích của việc sử dụng `title.template` trong metadata của Next.js là gì?
- **#337** (`Mid-level`) — Phương pháp được khuyến nghị để định nghĩa favicon trong Next.js App Router là gì?
- **#338** (`Mid-level`) — Các trường OpenGraph thiết yếu để chia sẻ tốt trên mạng xã hội là gì?
- **#339** (`Mid-level`) — Sự khác biệt giữa các loại Twitter Card 'summary' và 'summary_large_image' là gì?
- **#340** (`Mid-level`) — Quy ước có sẵn nào của Next.js tạo hình ảnh OpenGraph từ code?
- **#341** (`Mid-level`) — Công cụ nào cho phép xác thực metadata OpenGraph và Twitter Cards trước khi triển khai?
- **#342** (`Mid-level`) — Làm thế nào để tạo sitemap.xml trong Next.js App Router?
- **#343** (`Mid-level`) — Làm thế nào để chia một sitemap vượt quá giới hạn 50.000 URLs mỗi file trong Next.js App Router?
- **#344** (`Mid-level`) — Làm thế nào để cấu hình file robots.txt trong Next.js App Router?
- **#345** (`Mid-level`) — JSON-LD (Linked Data) được sử dụng để làm gì trong SEO?
- **#346** (`Mid-level`) — Những trường nào là cần thiết trong JSON-LD kiểu 'Article'?
- **#347** (`Mid-level`) — Làm thế nào để thêm đánh giá sao trong kết quả Google cho một sản phẩm?
- **#348** (`Mid-level`) — Tại sao sử dụng thẻ canonical và cách cấu hình chúng trong Next.js?
- **#349** (`Mid-level`) — Tài liệu Next.js khuyến nghị thêm JSON-LD vào một trang như thế nào?
- **#350** (`Mid-level`) — Làm thế nào để ngăn chặn việc lập chỉ mục trang staging trong khi cho phép lập chỉ mục trang production?

---

## Câu hỏi & Câu trả lời nhanh

### #333. Phương pháp được khuyến nghị để định nghĩa metadata trong Next.js App Router là gì?
**Mức độ:** `Mid-level`

Trong App Router, một layout hoặc page export một đối tượng metadata, hoặc một hàm generateMetadata, và Next.js chuyển nó thành các thẻ head phía server. Cách này thay thế next/head, vốn thuộc về Pages Router, và chỉ được hỗ trợ trong Server Components. Sau đó metadata từ các segment lồng nhau sẽ được hợp nhất.

### #334. Làm thế nào để tạo metadata động dựa trên các tham số route trong Next.js?
**Mức độ:** `Mid-level`

generateMetadata là một hàm bất đồng bộ được export từ page hoặc layout. Hàm này nhận params, và searchParams (đối với pages), dưới dạng promise cần await, cùng với một promise chứa metadata của segment cha, nhờ đó có thể fetch dữ liệu và xây dựng title hoặc hình ảnh riêng cho mỗi route. Hàm này chỉ được hỗ trợ trong Server Components.

### #335. Next.js xử lý việc hợp nhất metadata giữa các layouts lồng nhau và pages như thế nào?
**Mức độ:** `Mid-level`

Metadata được đánh giá từ root layout xuống đến page và được hợp nhất nông: một key trùng lặp sẽ bị thay thế bởi segment gần page nhất. Các object lồng nhau như openGraph hay robots bị thay thế toàn bộ, vì vậy một page đặt openGraph sẽ mất description openGraph của layout, trừ khi cả hai cùng spread một object dùng chung.

### #336. Lợi ích của việc sử dụng `title.template` trong metadata của Next.js là gì?
**Mức độ:** `Mid-level`

Trường

### #337. Phương pháp được khuyến nghị để định nghĩa favicon trong Next.js App Router là gì?
**Mức độ:** `Mid-level`

Next.js phát hiện favicon.ico ở gốc thư mục app, cùng các file hình ảnh icon hoặc apple-icon trong bất kỳ segment nào, rồi thêm các thẻ link tương ứng với type và sizes được đọc từ mỗi file. Trường metadata.icons vẫn có thể dùng để tự định nghĩa các URLs của icon.

### #338. Các trường OpenGraph thiết yếu để chia sẻ tốt trên mạng xã hội là gì?
**Mức độ:** `Mid-level`

Các trường thiết yếu là

### #339. Sự khác biệt giữa các loại Twitter Card 'summary' và 'summary_large_image' là gì?
**Mức độ:** `Mid-level`

Card summary hiển thị một hình ảnh vuông nhỏ bên cạnh title và description, trong khi summary_large_image hiển thị một hình ảnh lớn, rộng toàn khung phía trên văn bản. Hãy chọn summary_large_image khi hình ảnh truyền tải thông điệp chính, chẳng hạn hero image của một bài viết. Trong Next.js, cấu hình bằng twitter.card trong metadata.

### #340. Quy ước có sẵn nào của Next.js tạo hình ảnh OpenGraph từ code?
**Mức độ:** `Mid-level`

Một tệp opengraph-image.tsx trong route segment default export một hàm trả về ImageResponse từ next/og, hàm này render JSX và inline style thành ảnh PNG. Next.js tự động thêm các thẻ og:image. Hình ảnh được tạo tại build time và được lưu vào bộ nhớ đệm, trừ khi nó đọc dữ liệu request hoặc dữ liệu không được cache.

### #341. Công cụ nào cho phép xác thực metadata OpenGraph và Twitter Cards trước khi triển khai?
**Mức độ:** `Mid-level`

Các công cụ xác thực chính thức là Facebook Sharing Debugger (developers.facebook.com/tools/debug) và Twitter Card Validator (cards-dev.twitter.com/validator). Chúng cho phép kiểm tra metadata, xem trước chia sẻ và buộc làm mới bộ nhớ đệm. Sử dụng các công cụ này trước khi triển khai giúp tránh các bất ngờ khó chịu khi chia sẻ. LinkedIn cũng cung cấp Post Inspector của mình.

### #342. Làm thế nào để tạo sitemap.xml trong Next.js App Router?
**Mức độ:** `Mid-level`

Next.js cho phép tạo tệp

### #343. Làm thế nào để chia một sitemap vượt quá giới hạn 50.000 URLs mỗi file trong Next.js App Router?
**Mức độ:** `Mid-level`

Trong file sitemap.ts, generateSitemaps trả về một mảng các object có id, và hàm sitemap mặc định chạy một lần cho mỗi id. Từ Next.js 16, hàm này nhận id đó dưới dạng promise cần await. Mỗi file được phục vụ tại một URL như /product/sitemap/1.xml, và bạn tự điều chỉnh kích thước từng file để nằm dưới giới hạn 50.000 URLs của Google.

### #344. Làm thế nào để cấu hình file robots.txt trong Next.js App Router?
**Mức độ:** `Mid-level`

Một file robots.ts ở gốc thư mục app default export một hàm trả về object chứa rules (userAgent, allow, disallow) và URL của sitemap, rồi Next.js phục vụ nó dưới dạng /robots.txt. Một file robots.txt tĩnh trong app cũng hoạt động, nhưng dùng code cho phép thay đổi rules theo từng môi trường.

### #345. JSON-LD (Linked Data) được sử dụng để làm gì trong SEO?
**Mức độ:** `Mid-level`

JSON-LD là một định dạng dữ liệu có cấu trúc (schema.org) được nhúng trong thẻ

### #346. Những trường nào là cần thiết trong JSON-LD kiểu 'Article'?
**Mức độ:** `Mid-level`

Các trường cần thiết là

### #347. Làm thế nào để thêm đánh giá sao trong kết quả Google cho một sản phẩm?
**Mức độ:** `Mid-level`

Sử dụng JSON-LD loại 'Product' với các trường

### #348. Tại sao sử dụng thẻ canonical và cách cấu hình chúng trong Next.js?
**Mức độ:** `Mid-level`

Thẻ link canonical cho các công cụ tìm kiếm biết URL nào là phiên bản chính khi nhiều URLs hiển thị cùng một nội dung, chẳng hạn bộ lọc hoặc tham số tracking. Trong Next.js, đặt alternates.canonical trong metadata, thường kèm metadataBase để đường dẫn tương đối được chuyển thành URL tuyệt đối, và alternates.languages cho hreflang.

### #349. Tài liệu Next.js khuyến nghị thêm JSON-LD vào một trang như thế nào?
**Mức độ:** `Mid-level`

Hướng dẫn của Next.js render structured data dưới dạng thẻ script gốc có type application/ld+json trong layout hoặc page, dùng JSON.stringify và thay ký tự dấu nhỏ hơn bằng mã escape unicode của nó để chặn XSS. next/script được thiết kế cho JavaScript thực thi được, còn JSON-LD là dữ liệu, nên thẻ thông thường là phù hợp.

### #350. Làm thế nào để ngăn chặn việc lập chỉ mục trang staging trong khi cho phép lập chỉ mục trang production?
**Mức độ:** `Mid-level`

Next.js chỉ cho phép development, production và test cho NODE_ENV, và next build chạy ở chế độ production, nên một bản triển khai staging trông giống hệt production. Hãy đọc một biến do bạn kiểm soát, chẳng hạn APP_ENV, và trả về robots với index và follow đặt thành false ngoài production, điều này sẽ sinh ra thẻ meta noindex.
