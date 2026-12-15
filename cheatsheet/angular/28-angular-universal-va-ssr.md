# 28. Angular Universal và SSR

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#574** (`Senior`) — Angular Universal là gì?
- **#575** (`Senior`) — Lợi ích chính của server-side rendering (SSR) cho SEO là gì?
- **#576** (`Senior`) — Sự khác biệt giữa SSR (Server-Side Rendering) và prerendering là gì?
- **#577** (`Senior`) — Làm thế nào để phát hiện code đang chạy ở phía server hay browser?
- **#578** (`Senior`) — TransferState API là gì và mục đích của nó là gì?
- **#579** (`Senior`) — Lệnh Angular CLI nào thêm Angular Universal vào dự án hiện có?
- **#580** (`Senior`) — Tại sao tránh truy cập trực tiếp window, document hoặc localStorage trong một component SSR?
- **#581** (`Senior`) — Hydration trong ngữ cảnh Angular Universal là gì?
- **#582** (`Senior`) — Làm thế nào để bật hydration không phá hủy trong Angular 16+?
- **#583** (`Senior`) — Làm thế nào để dùng TransferState để tránh các HTTP request trùng lặp?
- **#584** (`Senior`) — Tác động của SSR đến First Contentful Paint (FCP) là gì?
- **#585** (`Senior`) — Làm thế nào để xử lý meta tag (title, description) cho SEO trong SSR?
- **#586** (`Senior`) — Sự khác biệt giữa ng build và ng build với SSR được bật là gì?
- **#587** (`Senior`) — Tại sao một số sự kiện (click, scroll) không hoạt động ngay sau SSR?
- **#588** (`Senior`) — Làm thế nào để deploy ứng dụng Angular Universal trong production?
- **#589** (`Senior`) — Sự đánh đổi chính của SSR về mặt chi phí hạ tầng là gì?
- **#590** (`Senior`) — Làm thế nào để xử lý timer (setTimeout, setInterval) trong SSR?
- **#591** (`Senior`) — Chiến lược nào nên áp dụng cho các thư viện third-party phụ thuộc vào DOM (ví dụ: Chart.js, Leaflet)?
- **#592** (`Senior`) — Làm thế nào để tối ưu hóa caching cho các trang được render bằng SSR?
- **#593** (`Senior`) — Khi nào nên ưu tiên prerendering hơn là SSR động?

---

## Câu hỏi & Câu trả lời nhanh

### #574. Angular Universal là gì?
**Mức độ:** `Senior`

Angular Universal là giải pháp chính thức cho server-side rendering (SSR) trong Angular. Nó tạo HTML trên server trước khi gửi đến client, cải thiện thời gian tải ban đầu và SEO. Khác với rendering cổ điển yêu cầu tải xuống và thực thi JavaScript trước khi hiển thị nội dung, Universal tạo HTML hoàn chỉnh ngay lập tức.

### #575. Lợi ích chính của server-side rendering (SSR) cho SEO là gì?
**Mức độ:** `Senior`

Các crawler của công cụ tìm kiếm nhận HTML đầy đủ có thể sử dụng ngay lập tức, không cần đợi thực thi JavaScript. Điều này đảm bảo việc lập chỉ mục nội dung chính xác ngay cả với các crawler gặp khó khăn với SPA cổ điển. Hơn nữa, meta tag (title, description) có mặt từ lần tải ban đầu, cải thiện khả năng hiển thị trong kết quả tìm kiếm.

### #576. Sự khác biệt giữa SSR (Server-Side Rendering) và prerendering là gì?
**Mức độ:** `Senior`

SSR tạo HTML theo yêu cầu cho mỗi request người dùng ở phía server, cho phép nội dung động. Prerendering tạo HTML cho tất cả các route tại build time và phục vụ file tĩnh. Prerendering phù hợp với các site có nội dung tĩnh (blog, documentation) vì nó nhanh hơn và ít tốn tài nguyên server hơn. SSR cần thiết cho nội dung cá nhân hóa hoặc thay đổi thường xuyên.

### #577. Làm thế nào để phát hiện code đang chạy ở phía server hay browser?
**Mức độ:** `Senior`

Angular cung cấp các hàm isPlatformBrowser và isPlatformServer từ package @angular/common. Các hàm này nhận PLATFORM_ID được inject và trả về boolean. Điều này cho phép thực thi code đặc thù theo platform, ví dụ tránh window hoặc document ở phía server gây lỗi. Việc phát hiện này cần thiết cho các browser API như localStorage, geolocation hoặc thao tác DOM.

### #578. TransferState API là gì và mục đích của nó là gì?
**Mức độ:** `Senior`

TransferState cho phép chia sẻ dữ liệu giữa server và client để tránh các HTTP request trùng lặp. Trong quá trình SSR, dữ liệu được fetch ở server được tuần tự hóa trong HTML. Khi ứng dụng hydrate ở phía client, dữ liệu này được tái sử dụng thay vì gọi lại API. Điều này cải thiện hiệu suất và ngăn flickering trực quan do tải lại dữ liệu.

### #579. Lệnh Angular CLI nào thêm Angular Universal vào dự án hiện có?
**Mức độ:** `Senior`

Lệnh ng add @angular/ssr tự động cấu hình Angular Universal trong dự án. Nó tạo file server.ts cho Express server, cấu hình các Angular builder cho SSR, thêm các file cấu hình cần thiết và cập nhật angular.json. Lệnh này đơn giản hóa rất nhiều việc thiết lập ban đầu vốn trước đây thủ công và phức tạp.

### #580. Tại sao tránh truy cập trực tiếp window, document hoặc localStorage trong một component SSR?
**Mức độ:** `Senior`

Các browser API này không tồn tại trong môi trường Node.js phía server và sẽ gây ra ReferenceError. Trong quá trình SSR, code chạy trong context Node.js không có DOM. Phát hiện platform với isPlatformBrowser trước khi dùng các API này hoặc đóng gói chúng trong các service xử lý việc phát hiện này tự động.

### #581. Hydration trong ngữ cảnh Angular Universal là gì?
**Mức độ:** `Senior`

Hydration là quá trình Angular tái sử dụng DOM được tạo bởi server thay vì phá hủy và tạo lại nó ở phía client. Angular 16+ cung cấp hydration không phá hủy, chỉ đính kèm event listener và khởi tạo ứng dụng trên DOM hiện có. Điều này cải thiện hiệu năng (không re-rendering) và ngăn flickering trực quan. Trước đây, Angular phá hủy DOM SSR và tạo lại hoàn toàn.

### #582. Làm thế nào để bật hydration không phá hủy trong Angular 16+?
**Mức độ:** `Senior`

Gọi provideClientHydration() trong providers của bootstrapApplication (standalone) hoặc trong providers của AppModule. Hàm này kích hoạt hydration không phá hủy, tái sử dụng DOM server thay vì phá hủy nó. Nó cũng đánh dấu các DOM node bằng các attribute đặc biệt để tạo điều kiện cho việc reconciliation. Không có hàm này, Angular sẽ phá hủy và tạo lại DOM ngay cả với SSR.

### #583. Làm thế nào để dùng TransferState để tránh các HTTP request trùng lặp?
**Mức độ:** `Senior`

TransferState hoạt động bằng cách inject service, tạo key với makeStateKey, sau đó dùng get để lấy dữ liệu hiện có và set để lưu trữ ở phía server. Ở phía server, HTTP request được thực hiện và kết quả được lưu trữ. Ở phía client, kiểm tra trước xem dữ liệu có tồn tại trong TransferState trước khi request lại. Điều này tránh gọi API hai lần và cải thiện hiệu năng.

### #584. Tác động của SSR đến First Contentful Paint (FCP) là gì?
**Mức độ:** `Senior`

SSR cải thiện FCP đáng kể vì trình duyệt nhận HTML hoàn chỉnh có thể hiển thị ngay mà không cần đợi tải và thực thi JavaScript. Với SPA cổ điển, FCP bị trì hoãn cho đến khi bundle JS được tải, parse và thực thi. Với SSR, nội dung hiển thị xuất hiện ngay lập tức ngay cả khi tính tương tác chưa khả dụng. Điều này cải thiện Core Web Vitals và trải nghiệm người dùng cảm nhận được.

### #585. Làm thế nào để xử lý meta tag (title, description) cho SEO trong SSR?
**Mức độ:** `Senior`

Angular cung cấp các service Title và Meta từ package @angular/platform-browser. Inject các service này cho phép thiết lập động title và meta tag. Trong SSR, các thay đổi này được áp dụng ở phía server và đưa vào HTML ban đầu, đảm bảo các crawler thấy metadata chính xác. Để quản lý nâng cao hơn, các thư viện như ngx-meta cung cấp API khai báo với hỗ trợ route.

### #586. Sự khác biệt giữa ng build và ng build với SSR được bật là gì?
**Mức độ:** `Senior`

Với SSR được bật, ng build tạo ra hai build riêng biệt: một build browser (client) cổ điển và một build server cho Node.js. Build server bao gồm code Angular được biên dịch cho môi trường Node.js với các file cần thiết cho server-side rendering. Angular.json được cấu hình để dùng builder @angular-devkit/build-angular:server tạo ra hai output này. Không có SSR, chỉ build browser được tạo.

### #587. Tại sao một số sự kiện (click, scroll) không hoạt động ngay sau SSR?
**Mức độ:** `Senior`

HTML được render bởi server hiển thị nhưng không tương tác được vì JavaScript Angular chưa được tải và thực thi ở phía client. Event listener chỉ được gắn sau khi hydration ứng dụng hoàn tất. Trong khoảng thời gian này, người dùng thấy nội dung nhưng không thể tương tác với nó. Đây là lý do Time to Interactive (TTI) khác với First Contentful Paint. Hydration không phá hủy tăng tốc quá trình này.

### #588. Làm thế nào để deploy ứng dụng Angular Universal trong production?
**Mức độ:** `Senior`

Bạn cần một Node.js server để thực thi code SSR. Sau ng build, deploy các thư mục dist/browser và dist/server lên server cùng với file server.js. Cấu hình một process manager như PM2 để quản lý process Node.js và đảm bảo restart tự động. Để có khả năng mở rộng, dùng load balancer và nhiều instance Node.js. Các nền tảng như Vercel, Netlify hoặc Google Cloud Run đơn giản hóa việc deploy này với hỗ trợ SSR gốc.

### #589. Sự đánh đổi chính của SSR về mặt chi phí hạ tầng là gì?
**Mức độ:** `Senior`

SSR yêu cầu một Node.js server tiêu thụ CPU và RAM cho mỗi request, khác với SPA tĩnh được host trên CDN. Điều này làm tăng chi phí hạ tầng (server, scaling, monitoring) và độ phức tạp vận hành. Với lượng truy cập cao, bạn phải cấp nhiều instance Node.js với load balancing. Prerendering là một giải pháp thay thế tiết kiệm cho nội dung tĩnh vì nó tạo HTML tại build time mà không cần server runtime.

### #590. Làm thế nào để xử lý timer (setTimeout, setInterval) trong SSR?
**Mức độ:** `Senior`

Timer ở phía server sẽ không bao giờ thực thi vì rendering server là đồng bộ và hoàn tất trước khi chúng kích hoạt. Phát hiện platform với isPlatformBrowser và chỉ tạo timer ở phía client. Quên điều này có thể gây memory leak ở phía server nếu timer vẫn tồn tại sau khi render. Khuyến nghị: đóng gói logic này trong ngOnInit với phát hiện platform hoặc dùng observable RxJS với timer/interval xử lý cleanup tốt hơn.

### #591. Chiến lược nào nên áp dụng cho các thư viện third-party phụ thuộc vào DOM (ví dụ: Chart.js, Leaflet)?
**Mức độ:** `Senior`

Dùng lazy loading động với import() để tải các thư viện này chỉ ở phía client sau khi phát hiện với isPlatformBrowser. Điều này tránh ReferenceError ở phía server nơi window và document không tồn tại. Một giải pháp thay thế là đóng gói các component này trong một module lazy-loaded không bao giờ thực thi ở phía server. Các thư viện cũng có thể được mock ở phía server với các stub trống nếu cần.

### #592. Làm thế nào để tối ưu hóa caching cho các trang được render bằng SSR?
**Mức độ:** `Senior`

Triển khai caching ở phía server (Redis, memory) để lưu HTML đã render của các trang thường xuyên được truy cập và tránh re-render trên mỗi request. Định nghĩa các chiến lược cache phù hợp với nội dung: cache dài cho trang tĩnh, cache ngắn với invalidation cho nội dung động. Dùng HTTP header (Cache-Control, ETag) để kích hoạt caching trình duyệt và CDN. Với nội dung cá nhân hóa, cache các phần chung và inject các phần cá nhân hóa động.

### #593. Khi nào nên ưu tiên prerendering hơn là SSR động?
**Mức độ:** `Senior`

Ưu tiên prerendering cho các site có nội dung chủ yếu là tĩnh (blog, documentation, landing page) nơi các trang chỉ thay đổi trong quá trình deploy. Prerendering tạo mọi thứ tại build time, loại bỏ độ trễ server và cho phép hosting CDN đơn giản chi phí thấp. SSR động cần thiết cho nội dung cá nhân hóa người dùng, dữ liệu thay đổi thường xuyên hoặc các trang được tạo tức thời. Prerendering cung cấp lợi ích SEO tương tự mà không cần độ phức tạp hạ tầng.
