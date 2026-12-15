# 24. SEO với Nuxt

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#470** (`Senior`) — Sự khác biệt chính giữa useHead và useSeoMeta trong Nuxt là gì?
- **#471** (`Senior`) — Thẻ canonical là gì và tại sao nó quan trọng đối với SEO?
- **#472** (`Senior`) — Làm thế nào để tắt lập chỉ mục một trang cụ thể trong Nuxt mà vẫn cho phép crawling?
- **#473** (`Senior`) — Các thuộc tính Open Graph thiết yếu để chia sẻ mạng xã hội hiệu quả là gì?
- **#474** (`Senior`) — Làm thế nào để tạo sitemap động trong Nuxt từ một API bên ngoài?
- **#475** (`Senior`) — Cấu trúc được khuyến nghị cho ảnh Open Graph trong Nuxt là gì?
- **#476** (`Senior`) — Làm thế nào để cấu hình robots.txt nhằm chặn các AI crawler trong khi vẫn cho phép các công cụ tìm kiếm?
- **#477** (`Senior`) — Sự khác biệt giữa SSR, SSG và hybrid rendering đối với SEO là gì?
- **#478** (`Senior`) — Làm thế nào để triển khai structured data (Schema.org) trong Nuxt?
- **#479** (`Senior`) — Làm thế nào để quản lý SEO đa ngôn ngữ với Nuxt i18n?
- **#480** (`Senior`) — Cách tiếp cận tốt nhất để quản lý siêu dữ liệu SEO toàn cục trong Nuxt là gì?
- **#481** (`Senior`) — Làm thế nào để tối ưu hóa Core Web Vitals trong Nuxt nhằm cải thiện SEO?
- **#482** (`Senior`) — Sự khác biệt giữa prerender và SSR trong Nuxt đối với các công cụ tìm kiếm là gì?
- **#483** (`Senior`) — Làm thế nào để xử lý chuyển hướng 301 cho SEO trong Nuxt?
- **#484** (`Senior`) — Làm thế nào để triển khai breadcrumb tự động cho SEO trong Nuxt?
- **#485** (`Senior`) — Phương pháp tốt nhất để xử lý các trang phân trang trong SEO Nuxt là gì?
- **#486** (`Senior`) — Làm thế nào để kiểm tra và xác thực SEO của một ứng dụng Nuxt trước khi triển khai?
- **#487** (`Senior`) — Tầm quan trọng của tệp robots.txt đối với SEO là gì và cách cấu hình nó trong Nuxt như thế nào?
- **#488** (`Senior`) — Làm thế nào để sử dụng route rules để tối ưu hóa SEO cho các phần khác nhau của một trang Nuxt?
- **#489** (`Senior`) — Sự khác biệt giữa og:image và twitter:image là gì, và làm thế nào để quản lý chúng trong Nuxt?

---

## Câu hỏi & Câu trả lời nhanh

### #470. Sự khác biệt chính giữa useHead và useSeoMeta trong Nuxt là gì?
**Mức độ:** `Senior`

useHead là một composable chung để quản lý tất cả các thẻ trong head HTML (title, script, link, style, meta), trong khi useSeoMeta chỉ chuyên cho các thẻ meta SEO với kiểu TypeScript nghiêm ngặt. useSeoMeta mang lại độ an toàn kiểu tốt hơn và tự động kiểm tra các thuộc tính SEO như og:image, twitter:card, trong khi useHead yêu cầu cấu hình thẻ meta thủ công. Nên dùng useSeoMeta cho metadata SEO và useHead cho các phần tử head khác.

### #471. Thẻ canonical là gì và tại sao nó quan trọng đối với SEO?
**Mức độ:** `Senior`

Thẻ canonical (rel=canonical) cho công cụ tìm kiếm biết đâu là phiên bản chính của một trang khi nhiều URL có nội dung tương tự hoặc giống nhau. Nó ngăn phạt nội dung trùng lặp và hợp nhất PageRank về URL canonical. Trong Nuxt, thẻ canonical được tạo tự động theo mặc định cho mỗi trang, trỏ đến URL hiện tại. Có thể tắt hoặc tùy chỉnh nó qua useSeoMeta với canonical: false hoặc một URL cụ thể. Rất quan trọng đối với các trang có phân trang, bộ lọc hoặc phiên bản đa ngôn ngữ.

### #472. Làm thế nào để tắt lập chỉ mục một trang cụ thể trong Nuxt mà vẫn cho phép crawling?
**Mức độ:** `Senior`

Sử dụng useSeoMeta với robots: 'noindex, follow' cho phép crawler truy cập trang và đi theo các liên kết, nhưng ngăn lập chỉ mục trong kết quả tìm kiếm. Cách này được ưu tiên hơn robots.txt cho các trang đã được lập chỉ mục, vì robots.txt chặn crawling nhưng không xóa trang khỏi chỉ mục. Phương án thay thế: dùng defineRouteRules với robots: 'noindex' để cấu hình tập trung. Để chặn crawling hoàn toàn, cần robots.txt với Disallow nhưng kém linh hoạt theo từng trang.

### #473. Các thuộc tính Open Graph thiết yếu để chia sẻ mạng xã hội hiệu quả là gì?
**Mức độ:** `Senior`

Các thuộc tính thiết yếu là og:title (tiêu đề trang), og:description (mô tả ngắn gọn), og:image (ảnh xem trước, khuyến nghị 1200x630px), og:url (URL chuẩn) và og:type (loại nội dung như 'website' hoặc 'article'). Thêm og:image:width, og:image:height, og:image:alt giúp cải thiện bản xem trước. Đối với Twitter, hãy thêm twitter:card (summary_large_image) và twitter:site. Trong Nuxt, dùng useSeoMeta để định nghĩa các thuộc tính này, với tính năng tự động phát hiện kích thước ảnh nếu có tệp cục bộ tên là opengraph-image.png.

### #474. Làm thế nào để tạo sitemap động trong Nuxt từ một API bên ngoài?
**Mức độ:** `Senior`

Cấu hình module @nuxtjs/sitemap với tùy chọn sources chứa một API endpoint hoặc hàm async trong nuxt.config. Endpoint phải trả về một mảng các URL với loc (URL), lastmod (ngày sửa đổi), changefreq và priority. Cách khác: dùng tùy chọn urls với một hàm async để fetch dữ liệu. Sitemap được tạo theo yêu cầu hoặc khi build tùy theo cấu hình prerender. Đối với cơ sở dữ liệu lớn, hãy dùng sitemap được lập chỉ mục với nhiều tệp XML.

### #475. Cấu trúc được khuyến nghị cho ảnh Open Graph trong Nuxt là gì?
**Mức độ:** `Senior`

Cấu trúc được khuyến nghị là 1200x630 pixel (tỷ lệ 1.91:1) ở định dạng PNG hoặc JPG, được tối ưu xuống dưới 8MB. Đặt ảnh trong thư mục public/ với tên opengraph-image.png hoặc twitter-image.png để Nuxt SEO Utils tự động phát hiện. Đối với ảnh theo từng trang, hãy dùng mẫu _dir/opengraph-image.png. Thêm một tệp .txt cùng tên cho alt text tự động. Cách khác: định nghĩa thủ công qua useSeoMeta với ogImage bao gồm kích thước và loại để có hiệu suất mạng xã hội tốt hơn.

### #476. Làm thế nào để cấu hình robots.txt nhằm chặn các AI crawler trong khi vẫn cho phép các công cụ tìm kiếm?
**Mức độ:** `Senior`

Sử dụng module @nuxtjs/robots với cấu hình trong nuxt.config để định nghĩa các quy tắc theo user-agent. Chặn GPTBot, CCBot, anthropic-ai bằng Disallow: /, cho phép Googlebot và Bingbot bằng Allow: /. Phương án thay thế: dùng header Content-Signal với ai-train=no, ai-input=no, search=yes để truyền đạt ý định một cách rõ ràng. Chỉ thị Content-Signal hiện đại hơn nhưng được hỗ trợ ít hơn. Hãy thường xuyên kiểm tra các user-agent AI mới vì chúng thay đổi rất nhanh.

### #477. Sự khác biệt giữa SSR, SSG và hybrid rendering đối với SEO là gì?
**Mức độ:** `Senior`

SSR (Server-Side Rendering) tạo HTML ở mỗi request, lý tưởng cho nội dung động và SEO thời gian thực, nhưng tốn nhiều tài nguyên máy chủ hơn. SSG (Static Site Generation) tạo trước HTML tại thời điểm build, tuyệt vời cho SEO và hiệu năng nhưng cần rebuild để cập nhật. Hybrid rendering kết hợp cả hai thông qua route rules: trang marketing dùng SSG, trang người dùng dùng SSR. Trong Nuxt, cấu hình bằng routeRules và prerender. Để SEO tối ưu, hãy ưu tiên SSG cho các trang ổn định và SSR cho nội dung cá nhân hóa hoặc thời gian thực.

### #478. Làm thế nào để triển khai structured data (Schema.org) trong Nuxt?
**Mức độ:** `Senior`

Sử dụng module @nuxtjs/schema-org với composable useSchemaOrg để định nghĩa các schema JSON-LD. Các loại phổ biến: WebSite, Organization, Article, BreadcrumbList, Product. Phương án thay thế: useHead với script type='application/ld+json'. Module schema-org tự động tạo một số schema (BreadcrumbList nếu automaticBreadcrumbs: true). Kiểm tra với Google Rich Results Test. Structured data cải thiện rich snippet trong SERP (sao, giá, FAQ). Kết hợp với useSeoMeta để có metadata đầy đủ.

### #479. Làm thế nào để quản lý SEO đa ngôn ngữ với Nuxt i18n?
**Mức độ:** `Senior`

Module @nuxtjs/i18n tự động tích hợp với các module SEO của Nuxt. Nó tạo sitemap theo từng locale (/en-sitemap.xml, /fr-sitemap.xml) và thêm thẻ hreflang tự động. Cấu hình strategy: 'prefix' hoặc 'prefix_except_default' cho URL được bản địa hóa. Dùng useSeoMeta trong mỗi locale cho title/description đã dịch. Sitemap tạo các phiên bản thay thế với x-default cho locale mặc định. Kiểm tra lỗi hreflang trong Google Search Console. Đối với nội dung riêng theo từng locale, hãy tắt excludeAppSources và quản lý URL thủ công.

### #480. Cách tiếp cận tốt nhất để quản lý siêu dữ liệu SEO toàn cục trong Nuxt là gì?
**Mức độ:** `Senior`

Định nghĩa siêu dữ liệu toàn cục trong app.seoMeta của nuxt.config với các giá trị mặc định (site name, description, og:image chung). Dùng useSeoMeta trong các trang với tagPriority: 'high' để ghi đè. Phương án khác: tạo một composable useSiteMetadata để tập trung logic và xử lý fallback. Đối với giá trị động (user, API), nên dùng useSeoMeta trong các trang. app.seoMeta có độ ưu tiên thấp hơn app.head.meta nhưng có kiểu dữ liệu tốt hơn. Tránh trùng lặp siêu dữ liệu giữa nuxt.config và các trang, trừ khi cố ý ghi đè.

### #481. Làm thế nào để tối ưu hóa Core Web Vitals trong Nuxt nhằm cải thiện SEO?
**Mức độ:** `Senior`

Để tối ưu hóa LCP (Largest Contentful Paint), hãy preload các hình ảnh quan trọng với link rel=preload, dùng Nuxt Image với lazy loading và các định dạng hiện đại. Đối với FID/INP (tương tác), giảm JavaScript bằng code splitting, lazy load các component nặng, và defer các script bên thứ ba. Đối với CLS (Cumulative Layout Shift), đặt kích thước hình ảnh rõ ràng và dành chỗ cho nội dung động. Dùng SSR/SSG để có FCP tốt hơn. Bật nén và minify trong nuxt.config. Đo lường bằng Lighthouse và PageSpeed Insights.

### #482. Sự khác biệt giữa prerender và SSR trong Nuxt đối với các công cụ tìm kiếm là gì?
**Mức độ:** `Senior`

Prerender (SSG) tạo các file HTML tĩnh tại build time, được phục vụ trực tiếp mà không cần xử lý phía máy chủ, rất tốt cho SEO và hiệu năng nhưng cần build lại để cập nhật nội dung. SSR tạo HTML tức thì theo từng request, lý tưởng cho nội dung động hoặc cá nhân hóa nhưng cần một máy chủ Node.js. Đối với crawler, cả hai đều cung cấp HTML đầy đủ và có thể được index ngay lập tức. Prerender phù hợp hơn cho các trang ổn định (blog, docs), còn SSR phù hợp cho dữ liệu thời gian thực (giá cả, tồn kho). Trong Nuxt, cấu hình bằng routeRules và nitro.prerender.

### #483. Làm thế nào để xử lý chuyển hướng 301 cho SEO trong Nuxt?
**Mức độ:** `Senior`

Sử dụng routeRules trong nuxt.config với redirect: { to: '/new-url', statusCode: 301 } cho chuyển hướng vĩnh viễn. Phương án thay thế: dùng middleware với navigateTo(url, { redirectCode: 301 }) cho logic có điều kiện. Chuyển hướng 301 chuyển PageRank sang URL mới và báo cho công cụ tìm kiếm biết rằng thay đổi là vĩnh viễn. Tránh các chuỗi chuyển hướng (301 → 301) làm loãng PageRank. Với các đợt di chuyển lớn, hãy tạo một file ánh xạ tập trung. Kiểm tra Google Search Console để tìm các lỗi 404 cần chuyển hướng.

### #484. Làm thế nào để triển khai breadcrumb tự động cho SEO trong Nuxt?
**Mức độ:** `Senior`

Bật automaticBreadcrumbs: true trong cấu hình của @nuxtjs/seo-utils hoặc @nuxtjs/schema-org. Module tự động tạo schema BreadcrumbList JSON-LD dựa trên cấu trúc route của Nuxt. Để tùy chỉnh, hãy dùng useSchemaOrg với định nghĩa BreadcrumbList thủ công bao gồm itemListElement với position, name, item (URL). Breadcrumb cải thiện UX và tạo ra rich snippet trong Google với đường dẫn điều hướng hiển thị. Phương án thay thế: tạo một component UI breadcrumb sử dụng cùng schema để đảm bảo nhất quán về mặt hiển thị và SEO.

### #485. Phương pháp tốt nhất để xử lý các trang phân trang trong SEO Nuxt là gì?
**Mức độ:** `Senior`

Sử dụng các thẻ link rel=prev và rel=next trong useHead để chỉ ra mối quan hệ giữa các trang. Đặt một URL canonical cho mỗi trang phân trang trỏ đến chính nó, không phải đến trang 1. Tùy chọn thêm noindex trên các trang > 1 để tránh loãng nội dung. Bao gồm tất cả các trang trong sitemap với priority giảm dần. Phương án thay thế hiện đại: triển khai infinite scroll với intersection observer nhưng giữ các URL riêng biệt cho crawler. Đối với thương mại điện tử, hãy ưu tiên bộ lọc trong URL thay vì phân trang thuần túy để SEO danh mục tốt hơn.

### #486. Làm thế nào để kiểm tra và xác thực SEO của một ứng dụng Nuxt trước khi triển khai?
**Mức độ:** `Senior`

Sử dụng nhiều công cụ bổ trợ: Lighthouse cho hiệu năng và SEO cơ bản, Google Rich Results Test cho structured data, Facebook Sharing Debugger và Twitter Card Validator cho Open Graph. Kiểm tra mã nguồn HTML (view-source) để xác nhận SSR/SSG tạo ra HTML đầy đủ. Kiểm tra bằng curl hoặc wget để mô phỏng các crawler. Xác thực sitemap.xml và robots.txt. Sử dụng Screaming Frog hoặc Sitebulb để crawl toàn diện. Khi phát triển, bật nuxt devtools để xem trước các meta tag. Tạo các bài kiểm thử E2E Playwright để xác minh sự hiện diện của các thẻ quan trọng.

### #487. Tầm quan trọng của tệp robots.txt đối với SEO là gì và cách cấu hình nó trong Nuxt như thế nào?
**Mức độ:** `Senior`

Tệp robots.txt cho các crawler biết những phần nào của trang web có thể được khám phá. Cài đặt @nuxtjs/robots và cấu hình trong nuxt.config với các quy tắc theo từng user-agent (Allow/Disallow) và liên kết đến sitemap. Quan trọng: robots.txt chặn việc crawling nhưng không ngăn việc lập chỉ mục các trang đã được biết đến (dùng meta robots noindex cho việc đó). Tránh chặn CSS/JS vì Google cần đọc chúng để rendering. Trong môi trường production, luôn bao gồm Sitemap: URL trỏ đến sitemap.xml. Kiểm tra bằng Robots Testing Tool của Google Search Console. robots.txt là công khai, đừng đặt các URL nhạy cảm ở đó.

### #488. Làm thế nào để sử dụng route rules để tối ưu hóa SEO cho các phần khác nhau của một trang Nuxt?
**Mức độ:** `Senior`

Định nghĩa routeRules trong nuxt.config để áp dụng các chiến lược SEO theo từng phần: prerender: true cho blog/docs (SSG), ssr: true cho các trang người dùng (SSR), robots: 'noindex' cho các trang admin/tài khoản. Kết hợp với headers để tối ưu cache-control. Ví dụ: blog là SSG với cache lâu dài, dashboard là SSR không cache, các trang pháp lý là SSG. Route rules hỗ trợ các mẫu với wildcard (/blog/**). Cho phép kiến trúc lai tối ưu trong đó mỗi phần có chiến lược rendering và SEO riêng. Hiệu quả hơn middleware đối với các quy tắc tĩnh.

### #489. Sự khác biệt giữa og:image và twitter:image là gì, và làm thế nào để quản lý chúng trong Nuxt?
**Mức độ:** `Senior`

og:image dành cho Facebook/LinkedIn/khác (khuyến nghị 1200x630px, tỷ lệ 1.91:1), twitter:image dành riêng cho Twitter với loại twitter:card (summary_large_image cho ảnh lớn 2:1, summary cho ảnh vuông 1:1). Twitter sử dụng og:image làm dự phòng nếu thiếu twitter:image. Trong Nuxt, định nghĩa cả hai bằng useSeoMeta: ogImage và twitterImage. Sử dụng quy ước đặt tên opengraph-image.png và twitter-image.png để Nuxt SEO Utils tự động phát hiện. Thêm kích thước và alt text để tối ưu hóa. Kiểm tra bằng Facebook Debugger và Twitter Card Validator.
