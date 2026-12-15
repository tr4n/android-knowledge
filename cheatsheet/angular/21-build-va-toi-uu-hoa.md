# 21. Build và tối ưu hóa

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#420** (`Mid-level`) — AOT compilation trong Angular là gì?
- **#421** (`Mid-level`) — Lợi thế chính của AOT so với biên dịch JIT là gì?
- **#422** (`Mid-level`) — Làm thế nào để bật biên dịch AOT trong lệnh ng build?
- **#423** (`Mid-level`) — Cấu hình nào trong angular.json bật các tối ưu hóa cho production build?
- **#424** (`Mid-level`) — Tree shaking trong Angular là gì?
- **#425** (`Mid-level`) — Cú pháp module nào cho phép tree shaking hiệu quả?
- **#426** (`Mid-level`) — Làm thế nào để cấu hình lazy loading cho một module route trong Angular?
- **#427** (`Mid-level`) — Sự khác biệt giữa loadChildren và loadComponent là gì?
- **#428** (`Mid-level`) — Chiến lược preloading nào tải tất cả các module lazy-loaded sau khi tải ban đầu?
- **#429** (`Mid-level`) — Làm thế nào để phân tích thành phần của một bundle Angular với source maps?
- **#430** (`Mid-level`) — budgets trong angular.json được dùng để làm gì?
- **#431** (`Mid-level`) — Lệnh nào tạo ra tệp stats.json để phân tích bundle Webpack?
- **#432** (`Mid-level`) — Làm thế nào để cấu hình providedIn nhằm cải thiện tree shaking của các service?
- **#433** (`Mid-level`) — Tác động của sideEffects: false trong package.json là gì?
- **#434** (`Mid-level`) — Tùy chọn nào bật tạo source map trong production để debug?
- **#435** (`Mid-level`) — Các @defer blocks hoạt động như thế nào để tối ưu hóa việc tải?
- **#436** (`Mid-level`) — Chiến lược build nào sử dụng esbuild để build nhanh hơn từ Angular 17?
- **#437** (`Mid-level`) — Làm thế nào để cấu hình nhiều môi trường build với các tối ưu hóa khác nhau?
- **#438** (`Mid-level`) — Lợi ích của biên dịch zoneless đối với kích thước bundle là gì?
- **#439** (`Mid-level`) — Làm thế nào để tối ưu hóa các bundle CSS và fonts trong một ứng dụng Angular?

---

## Câu hỏi & Câu trả lời nhanh

### #420. AOT compilation trong Angular là gì?
**Mức độ:** `Mid-level`

Biên dịch AOT (Ahead-of-Time) chuyển đổi mã Angular và templates thành JavaScript được tối ưu hóa trong giai đoạn build, trước khi triển khai. Điều này giảm kích thước bundle vì trình biên dịch Angular không được bao gồm, cải thiện hiệu suất tải và phát hiện lỗi template sớm hơn. Từ Angular 9, AOT được bật mặc định cho tất cả các build.

### #421. Lợi thế chính của AOT so với biên dịch JIT là gì?
**Mức độ:** `Mid-level`

AOT tạo ra các bundle nhỏ hơn vì trình biên dịch Angular (khoảng 1MB) bị loại khỏi bundle cuối cùng, không giống JIT yêu cầu trình biên dịch trong trình duyệt. AOT cũng cải thiện thời gian tải bằng cách loại bỏ bước biên dịch phía client, phát hiện lỗi template sớm hơn, và cải thiện bảo mật bằng cách biên dịch trước các template.

### #422. Làm thế nào để bật biên dịch AOT trong lệnh ng build?
**Mức độ:** `Mid-level`

Từ Angular 9, AOT là biên dịch mặc định cho tất cả môi trường. Đối với production build, sử dụng ng build --configuration production tự động bật AOT. Cờ --aot tồn tại nhưng dư thừa vì AOT hiện luôn hoạt động trừ khi được cấu hình rõ ràng khác đi trong angular.json.

### #423. Cấu hình nào trong angular.json bật các tối ưu hóa cho production build?
**Mức độ:** `Mid-level`

Thuộc tính "optimization": true trong angular.json bật nhiều tối ưu hóa: minify JavaScript, xóa comment, tree shaking và tối ưu CSS. Tùy chọn này gộp nhiều kỹ thuật tối ưu hóa thành một cấu hình duy nhất. Nó được bật tự động cho cấu hình "production" nhưng có thể được cấu hình chi tiết với các tùy chọn con như scripts, styles, fonts.

### #424. Tree shaking trong Angular là gì?
**Mức độ:** `Mid-level`

Tree shaking phân tích các import và export để xác định và loại bỏ mã chết (dead code) không bao giờ được sử dụng. Điều này giảm đáng kể kích thước bundle cuối cùng. Angular CLI sử dụng Webpack hoặc esbuild để thực hiện tree shaking tự động ở chế độ production, tận dụng các module ES6 và phân tích mã tĩnh.

### #425. Cú pháp module nào cho phép tree shaking hiệu quả?
**Mức độ:** `Mid-level`

Module ES6 sử dụng cú pháp tĩnh (import/export) cho phép bundlers phân tích các phụ thuộc tại thời điểm biên dịch và xác định mã không sử dụng. CommonJS sử dụng require() động ngăn cản phân tích tĩnh đầy đủ. Ưu tiên các package npm ở dạng ESM thay vì CommonJS để tối đa hóa tree shaking.

### #426. Làm thế nào để cấu hình lazy loading cho một module route trong Angular?
**Mức độ:** `Mid-level`

Lazy loading sử dụng loadChildren với một import động để tải một module chỉ khi route được kích hoạt. Điều này giảm bundle ban đầu bằng cách tạo các chunks riêng biệt được tải theo yêu cầu. Đối với các component standalone, sử dụng loadComponent cho cùng cơ chế tải hoãn lại mà không cần NgModule.

### #427. Sự khác biệt giữa loadChildren và loadComponent là gì?
**Mức độ:** `Mid-level`

loadChildren tải một module hoàn chỉnh (NgModule) hoặc một mảng các route cho lazy loading, trong khi loadComponent tải một component standalone trực tiếp. Với kiến trúc standalone hiện đại, loadComponent được ưu tiên vì nó tránh được sự phức tạp của NgModules. Cả hai đều sử dụng import() động và tạo các chunks riêng biệt.

### #428. Chiến lược preloading nào tải tất cả các module lazy-loaded sau khi tải ban đầu?
**Mức độ:** `Mid-level`

PreloadAllModules tự động tải tất cả các module lazy-loaded ở chế độ nền sau khi bundle ban đầu tải xong. Điều này cải thiện việc điều hướng tiếp theo trong khi vẫn duy trì tải ban đầu nhanh chóng. NoPreloading (mặc định) không preload gì, và CustomPreloadingStrategy cho phép kiểm soát chi tiết dựa trên các điều kiện tùy chỉnh như metadata route.

### #429. Làm thế nào để phân tích thành phần của một bundle Angular với source maps?
**Mức độ:** `Mid-level`

Tạo một production build với source maps (ng build --configuration production --source-map) rồi phân tích với source-map-explorer cho phép trực quan hóa thành phần bundle dưới dạng treemap tương tác. Kết hợp với --stats-json tạo ra một tệp JSON có thể được phân tích bởi webpack-bundle-analyzer. Các công cụ này xác định các dependencies lớn và cơ hội tối ưu hóa.

### #430. budgets trong angular.json được dùng để làm gì?
**Mức độ:** `Mid-level`

Budgets cho phép xác định giới hạn kích thước (theo KB hoặc MB) cho các bundles, styles và scripts trong angular.json. Trong quá trình build, Angular CLI phát ra cảnh báo hoặc lỗi nếu vượt quá ngưỡng, ngăn chặn sự phát triển không kiểm soát của bundle. Ví dụ: bundle "initial" với cảnh báo ở 2MB và lỗi ở 5MB ngăn chặn bundle bloat.

### #431. Lệnh nào tạo ra tệp stats.json để phân tích bundle Webpack?
**Mức độ:** `Mid-level`

Lệnh ng build --stats-json tạo ra một tệp stats.json tại gốc dự án chứa metadata chi tiết về bundle Webpack. Tệp này có thể được phân tích bằng webpack-bundle-analyzer (npx webpack-bundle-analyzer dist/stats.json) để trực quan hóa thành phần bundle, xác định các dependencies lớn và phát hiện trùng lặp mã.

### #432. Làm thế nào để cấu hình providedIn nhằm cải thiện tree shaking của các service?
**Mức độ:** `Mid-level`

Sử dụng providedIn: 'root' (hoặc 'platform', 'any') trong @Injectable cho phép service bị loại bỏ bởi tree shaking nếu không bao giờ được inject. Khác với việc khai báo trong providers[] của NgModule luôn bao gồm service, providedIn làm cho service trở nên tree-shakable. Đối với các service theo feature, sử dụng providedIn với một token hoặc khai báo trong module feature.

### #433. Tác động của sideEffects: false trong package.json là gì?
**Mức độ:** `Mid-level`

sideEffects: false trong package.json cho biết các module không có tác dụng phụ (thực thi mã ở top-level, sửa đổi toàn cục) và có thể bị xóa nếu không được import. Điều này cho phép Webpack xóa toàn bộ các module không sử dụng, giảm bundle tới 30%. Sử dụng cẩn thận: loại trừ các tệp CSS hoặc polyfills với sideEffects: ["*.css"].

### #434. Tùy chọn nào bật tạo source map trong production để debug?
**Mức độ:** `Mid-level`

Cấu hình "sourceMap": true trong angular.json (configurations.production) hoặc sử dụng --source-map trong CLI tạo các tệp .map cho JavaScript và CSS. Trong production, hãy ưu tiên sourceMap: "hidden" để tạo maps mà không tham chiếu chúng trong các tệp JS (không có chi phí tải). Tránh "inline" trong production vì nó làm tăng đáng kể kích thước bundle.

### #435. Các @defer blocks hoạt động như thế nào để tối ưu hóa việc tải?
**Mức độ:** `Mid-level`

Các @defer blocks (Angular 17+) cho phép lazy loading khai báo trong các templates với các trigger như on viewport, on interaction, on hover, hoặc when condition. Điều này giảm bundle ban đầu bằng cách chỉ tải các component nặng khi cần thiết. Kết hợp với @placeholder, @loading và @error cung cấp UX tối ưu trong quá trình tải hoãn lại.

### #436. Chiến lược build nào sử dụng esbuild để build nhanh hơn từ Angular 17?
**Mức độ:** `Mid-level`

Angular 17+ sử dụng application builder (@angular-devkit/build-angular:application) thay thế browser builder và sử dụng esbuild để bundling, cung cấp các build nhanh hơn 2-3 lần. Kiến trúc hiện đại này tạo ra các bundle nhẹ hơn và được tối ưu hóa tốt hơn cho các trình duyệt hiện đại. Di chuyển bằng ng update @angular/cli để tự động hưởng lợi từ các tối ưu hóa esbuild.

### #437. Làm thế nào để cấu hình nhiều môi trường build với các tối ưu hóa khác nhau?
**Mức độ:** `Mid-level`

Định nghĩa configurations trong angular.json (configurations.staging, configurations.production) cho phép tùy chỉnh optimization, sourceMap, budgets, fileReplacements theo môi trường. Sử dụng ng build --configuration staging áp dụng các tùy chọn cụ thể. fileReplacements cho phép thay thế environment.ts bằng environment.staging.ts. Phương pháp này tập trung hóa cấu hình và tránh trùng lặp.

### #438. Lợi ích của biên dịch zoneless đối với kích thước bundle là gì?
**Mức độ:** `Mid-level`

Biên dịch zoneless (Angular 18+) loại bỏ zone.js (khoảng 40-50KB) bằng cách sử dụng Signals và ChangeDetectionStrategy.OnPush. Điều này giảm bundle ban đầu, cải thiện hiệu suất, và đơn giản hóa việc debug. Cấu hình được thực hiện thông qua một provider cụ thể trong bootstrap. Yêu cầu kiến trúc phản ứng với Signals hoặc OnPush để hoạt động chính xác.

### #439. Làm thế nào để tối ưu hóa các bundle CSS và fonts trong một ứng dụng Angular?
**Mức độ:** `Mid-level`

Tùy chọn "optimization": true trong angular.json bật nhiều tối ưu hóa CSS: minify, loại bỏ khoảng trắng, inline critical CSS và tối ưu font (subsetting). Để tối ưu hơn nữa, hãy sử dụng variable fonts, tải fonts với font-display: swap và trích xuất critical CSS để inline. Kết hợp với lazy loading style qua loadChildren để giảm CSS ban đầu.
