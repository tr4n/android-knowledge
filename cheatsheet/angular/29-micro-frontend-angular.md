# 29. Micro-frontend Angular

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#594** (`Senior`) — Kiến trúc micro-frontend trong bối cảnh Angular là gì?
- **#595** (`Senior`) — Vai trò của Module Federation trong kiến trúc micro-frontend Angular là gì?
- **#596** (`Senior`) — Sự khác biệt giữa ứng dụng host và ứng dụng remote trong Module Federation là gì?
- **#597** (`Senior`) — Làm thế nào để cấu hình Module Federation trong dự án Angular với @angular-architects/module-federation?
- **#598** (`Senior`) — Tại sao việc cấu hình shared scope trong Module Federation lại quan trọng?
- **#599** (`Senior`) — Làm thế nào để tải động một module remote trong một route Angular?
- **#600** (`Senior`) — Chiến lược nào nên áp dụng để chia sẻ service giữa các micro-frontend Angular?
- **#601** (`Senior`) — Làm thế nào để quản lý dependency dùng chung với các phiên bản khác nhau giữa các micro-frontend?
- **#602** (`Senior`) — Chiến lược triển khai tốt nhất cho micro-frontend Angular trong production là gì?
- **#603** (`Senior`) — Làm thế nào để triển khai giao tiếp giữa các micro-frontend Angular mà không có sự kết hợp chặt chẽ?
- **#604** (`Senior`) — Thách thức chính của state management trong kiến trúc micro-frontend là gì?
- **#605** (`Senior`) — Làm thế nào để quản lý styles CSS trong kiến trúc micro-frontend để tránh xung đột?
- **#606** (`Senior`) — Chiến lược nào nên áp dụng để kiểm thử kiến trúc micro-frontend Angular?
- **#607** (`Senior`) — Dynamic Module Federation giải quyết vấn đề gì so với static Module Federation?
- **#608** (`Senior`) — Làm thế nào để quản lý authentication trong kiến trúc micro-frontend Angular?
- **#609** (`Senior`) — Những cạm bẫy phổ biến khi chuyển đổi ứng dụng Angular monolithic sang micro-frontend là gì?
- **#610** (`Senior`) — Làm thế nào để triển khai fallback duyên dáng nếu một micro-frontend remote không tải được?
- **#611** (`Senior`) — Cách tiếp cận nào nên ưu tiên để tổ chức repository trong kiến trúc micro-frontend?
- **#612** (`Senior`) — Làm thế nào để tối ưu hóa hiệu suất tải trong kiến trúc micro-frontend Angular?
- **#613** (`Senior`) — Khi nào KHÔNG nên sử dụng kiến trúc micro-frontend trong dự án Angular?

---

## Câu hỏi & Câu trả lời nhanh

### #594. Kiến trúc micro-frontend trong bối cảnh Angular là gì?
**Mức độ:** `Senior`

Kiến trúc micro-frontend chia nhỏ một ứng dụng Angular monolithic thành các ứng dụng độc lập nhỏ hơn, mỗi ứng dụng được phát triển và triển khai riêng biệt. Mỗi micro-frontend có thể có repository, pipeline CI/CD và team riêng. Module Federation của Webpack 5 là công nghệ được khuyến nghị để triển khai kiến trúc này trong Angular, cho phép tải động code từ các ứng dụng khác tại runtime.

### #595. Vai trò của Module Federation trong kiến trúc micro-frontend Angular là gì?
**Mức độ:** `Senior`

Module Federation cho phép chia sẻ code giữa các ứng dụng Angular tại runtime mà không cần rebuild. Mỗi micro-frontend expose các module (remote) có thể được tiêu thụ bởi các ứng dụng khác (host). Điều này tránh trùng lặp code, giảm kích thước bundle và cho phép triển khai độc lập. Module Federation tự động xử lý loading bất đồng bộ, giải quyết dependency và chia sẻ thư viện chung như Angular core.

### #596. Sự khác biệt giữa ứng dụng host và ứng dụng remote trong Module Federation là gì?
**Mức độ:** `Senior`

Ứng dụng host tiêu thụ các module được expose bởi remote. Nó cấu hình các remote trong webpack.config và tải module của chúng một cách động. Một ứng dụng remote expose các module (component, service) để được tiêu thụ bởi các ứng dụng khác. Cùng một ứng dụng có thể vừa là host vừa là remote. Host kiểm soát shell của ứng dụng (header, navigation, layout) trong khi các remote cung cấp các tính năng nghiệp vụ.

### #597. Làm thế nào để cấu hình Module Federation trong dự án Angular với @angular-architects/module-federation?
**Mức độ:** `Senior`

Cài đặt @angular-architects/module-federation qua npm, sau đó chạy ng add để cấu hình tự động. Schematic tạo ra webpack.config.js với ModuleFederationPlugin để định nghĩa các module được expose (exposes) và các remote được tiêu thụ. Cấu hình shared scope để chia sẻ Angular core và các dependency chung. bootstrap.ts phải được tải động qua import() để cho phép khởi tạo bất đồng bộ các module federated.

### #598. Tại sao việc cấu hình shared scope trong Module Federation lại quan trọng?
**Mức độ:** `Senior`

Shared scope định nghĩa các thư viện được chia sẻ giữa host và remote để tránh trùng lặp. Không cấu hình, mỗi micro-frontend sẽ tải bản sao Angular core riêng, gây xung đột và làm phình bundle. Shared scope với singleton: true đảm bảo chỉ một instance Angular được tải. Chỉ định requiredVersion để đảm bảo tương thích và strictVersion: false để chấp nhận các phiên bản minor khác nhau.

### #599. Làm thế nào để tải động một module remote trong một route Angular?
**Mức độ:** `Senior`

Sử dụng loadChildren với hàm trả về import() của remote module. Cú pháp là loadChildren: () => import('remoteName/Module').then(m => m.ModuleClass). Remote phải được khai báo trong webpack.config.js với URL của nó. Angular router tự động xử lý loading bất đồng bộ và Module Federation giải quyết dependency. Cách tiếp cận này cho phép lazy loading micro-frontend và giảm bundle ban đầu.

### #600. Chiến lược nào nên áp dụng để chia sẻ service giữa các micro-frontend Angular?
**Mức độ:** `Senior`

Tạo một shared library được expose qua Module Federation chứa các service chung với providedIn: 'root' cho singleton. Phương án khác: tạo một micro-frontend riêng cho các service được chia sẻ (shared remote). Tránh providedIn: 'any' vì sẽ tạo nhiều instance. Để giao tiếp giữa các micro-frontend, sử dụng RxJS subject hoặc custom event trong service chia sẻ. Ghi rõ các hợp đồng interface giữa các micro-frontend.

### #601. Làm thế nào để quản lý dependency dùng chung với các phiên bản khác nhau giữa các micro-frontend?
**Mức độ:** `Senior`

Cấu hình shared với requiredVersion để xác định phiên bản mong muốn và strictVersion: false để chấp nhận các phiên bản tương thích. Module Federation tải phiên bản cao nhất tương thích với tất cả remote. Đối với Angular, sử dụng singleton: true và strictVersion: true vì các phiên bản không tương thích gây ra lỗi runtime. Ghi chép các phiên bản yêu cầu trong một manifest tập trung. Kiểm tra tích hợp với các phiên bản khác nhau thường xuyên ở staging.

### #602. Chiến lược triển khai tốt nhất cho micro-frontend Angular trong production là gì?
**Mức độ:** `Senior`

Triển khai mỗi micro-frontend độc lập với pipeline CI/CD riêng trên các URL tĩnh (CDN hoặc S3). Host phải trỏ đến URL production của remote qua tệp cấu hình được tải tại runtime (không hardcoded). Sử dụng manifest phiên bản để theo dõi triển khai. Triển khai blue-green deployment hoặc canary release để kiểm tra phiên bản mới. Giám sát lỗi tải remote với fallback duyên dáng.

### #603. Làm thế nào để triển khai giao tiếp giữa các micro-frontend Angular mà không có sự kết hợp chặt chẽ?
**Mức độ:** `Senior`

Sử dụng service chia sẻ với BehaviorSubject hoặc RxJS cho mẫu pub/sub, được expose qua shared library. Phương án khác: custom event với window.dispatchEvent() và addEventListener(). Tránh import trực tiếp giữa các micro-frontend gây ra sự kết hợp. Định nghĩa hợp đồng API nghiêm ngặt với TypeScript interface trong shared library. Đối với trường hợp phức tạp, hãy xem xét event bus tập trung hoặc state management chia sẻ tối giản.

### #604. Thách thức chính của state management trong kiến trúc micro-frontend là gì?
**Mức độ:** `Senior`

Mỗi micro-frontend quản lý state cục bộ của riêng mình, nhưng state toàn cục chia sẻ đặt ra thách thức. Tránh NgRx store tập trung sẽ tạo ra sự kết hợp. Ưu tiên state chia sẻ tối thiểu qua service (user auth, permissions) và để mỗi micro-frontend quản lý lĩnh vực kinh doanh của mình. Đối với dữ liệu xuyên suốt, sử dụng service cache chia sẻ với thời gian hết hạn. Ghi rõ ràng cái gì được chia sẻ so với cục bộ để tránh xung đột state.

### #605. Làm thế nào để quản lý styles CSS trong kiến trúc micro-frontend để tránh xung đột?
**Mức độ:** `Senior`

Sử dụng Angular ViewEncapsulation để giới hạn styles cho component. Ưu tiên quy ước đặt tên nghiêm ngặt (BEM, SMACSS) cho các class toàn cục. Tạo thư viện design system chia sẻ với biến CSS và component UI cơ bản. Tránh styles toàn cục trừ theme chia sẻ. Sử dụng CSS custom properties cho theming động. Mỗi micro-frontend chỉ nên import styles cần thiết của mình, không phải của các micro-frontend khác.

### #606. Chiến lược nào nên áp dụng để kiểm thử kiến trúc micro-frontend Angular?
**Mức độ:** `Senior`

Kiểm tra mỗi micro-frontend độc lập với unit test và component test. Tạo integration test mock các remote để kiểm tra host trong tách biệt. Triển khai contract test để xác thực các interface giữa các micro-frontend. Thêm E2E test trên ứng dụng hoàn chỉnh với tất cả remote được tải. Sử dụng feature flag để kiểm tra phiên bản mới trong production. Giám sát lỗi tải remote với logging tập trung.

### #607. Dynamic Module Federation giải quyết vấn đề gì so với static Module Federation?
**Mức độ:** `Senior`

Dynamic Module Federation tải URL remote từ tệp JSON tại runtime, cho phép thay đổi remote mà không cần rebuild host. Điều này cho phép triển khai remote đến các môi trường khác nhau (dev, staging, prod) với cùng một bản build host. Sử dụng loadRemoteModule() để tải động. Static Federation yêu cầu hardcode URL trong webpack.config, cần rebuild để thay đổi remote. Dynamic là cần thiết cho kiến trúc multi-tenant hoặc multi-environment.

### #608. Làm thế nào để quản lý authentication trong kiến trúc micro-frontend Angular?
**Mức độ:** `Senior`

Tập trung authentication trong host với một service auth chia sẻ được expose qua Module Federation. Host quản lý login, lưu trữ token (HttpOnly cookie được khuyến nghị) và expose state auth qua BehaviorSubject. Các remote import service auth chia sẻ và phản ứng với thay đổi state. Triển khai HTTP interceptor chia sẻ để thêm token vào request. Sử dụng route guard trong host để bảo vệ route của remote. Tránh sao chép logic auth trong mỗi remote.

### #609. Những cạm bẫy phổ biến khi chuyển đổi ứng dụng Angular monolithic sang micro-frontend là gì?
**Mức độ:** `Senior`

Chia quá nhiều ứng dụng thành quá nhiều micro-frontend tạo ra sự phức tạp quá mức. Tạo dependency vòng tròn giữa các remote. Không định nghĩa hợp đồng API rõ ràng giữa các micro-frontend. Chia sẻ quá nhiều state toàn cục tạo ra sự kết hợp. Bỏ qua hiệu suất tải remote (độ trễ mạng). Không lập kế hoạch chiến lược versioning cho dependency dùng chung. Đánh giá thấp sự phức tạp của debugging và monitoring phân tán. Khuyến nghị: bắt đầu với migration tiến bộ (strangler pattern).

### #610. Làm thế nào để triển khai fallback duyên dáng nếu một micro-frontend remote không tải được?
**Mức độ:** `Senior`

Sử dụng một Angular ErrorHandler toàn cục để bắt lỗi tải remote. Triển khai logic retry với exponential backoff. Hiển thị một component fallback hoặc trang lỗi thân thiện với người dùng. Ghi log lỗi vào một service monitoring (Sentry, Datadog). Sử dụng loadRemoteModule() với try/catch để xử lý lỗi chi tiết. Triển khai mẫu circuit breaker để tránh các lần thử lặp lại. Tải trước các remote quan trọng khi khởi động để phát hiện lỗi sớm.

### #611. Cách tiếp cận nào nên ưu tiên để tổ chức repository trong kiến trúc micro-frontend?
**Mức độ:** `Senior`

Hai cách tiếp cận chính: monorepo (Nx, Angular CLI workspace) hoặc multi-repo (polyrepo). Monorepo tạo điều kiện chia sẻ code, refactoring xuyên micro-frontend và quản lý dependency chung. Nx cung cấp các công cụ nâng cao cho boundary và dependency graph. Multi-repo cung cấp sự độc lập hoàn toàn theo team nhưng phức tạp hóa việc chia sẻ code và đồng bộ phiên bản. Khuyến nghị: monorepo với Nx để bắt đầu, multi-repo nếu các team thực sự tự chủ và lĩnh vực được tách biệt rõ ràng.

### #612. Làm thế nào để tối ưu hóa hiệu suất tải trong kiến trúc micro-frontend Angular?
**Mức độ:** `Senior`

Triển khai preloading các remote quan trọng khi khởi động. Sử dụng code splitting và lazy loading để tải remote theo yêu cầu. Cấu hình CDN với caching tích cực để phục vụ bundle. Bật HTTP/2 hoặc HTTP/3 cho parallel loading. Giảm thiểu shared scope để giảm bundle ban đầu. Sử dụng resource hint (preload, prefetch) cho remote. Giám sát Core Web Vitals (LCP, FID, CLS). Triển khai service worker cho caching offline. Tối ưu hình ảnh và asset chia sẻ.

### #613. Khi nào KHÔNG nên sử dụng kiến trúc micro-frontend trong dự án Angular?
**Mức độ:** `Senior`

Tránh micro-frontend cho các ứng dụng nhỏ với một team duy nhất. Sự phức tạp được thêm vào (Module Federation, nhiều lần triển khai, giao tiếp giữa các ứng dụng) không đáng với chi phí. Không sử dụng nếu các lĩnh vực kinh doanh được liên kết chặt chẽ và yêu cầu chia sẻ state nhiều. Tránh nếu team thiếu kinh nghiệm về kiến trúc phân tán. Không sử dụng nếu hiệu suất tải là quan trọng (mỗi remote thêm độ trễ mạng). Ưu tiên kiến trúc mô-đun cổ điển với feature module và lazy loading.
