# 07. Angular CLI

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#128** (`Junior`) — Lệnh nào tạo một dự án Angular mới?
- **#129** (`Junior`) — Lệnh nào khởi động máy chủ phát triển Angular?
- **#130** (`Junior`) — File nào chứa cấu hình chính của dự án Angular?
- **#131** (`Junior`) — Lệnh nào biên dịch ứng dụng Angular cho production?
- **#132** (`Junior`) — Lệnh nào chạy unit test trong dự án Angular?
- **#133** (`Junior`) — Lệnh nào hiển thị thông tin chi tiết về phiên bản Angular đã cài đặt?
- **#134** (`Junior`) — Lệnh nào tạo một component Angular mới?
- **#135** (`Junior`) — Dạng viết tắt của lệnh ng generate component là gì?
- **#136** (`Junior`) — Lệnh nào tạo một service Angular?
- **#137** (`Junior`) — Lệnh nào tạo một module Angular?
- **#138** (`Junior`) — Tùy chọn nào tạo một component standalone?
- **#139** (`Junior`) — Lệnh nào tạo một directive Angular?
- **#140** (`Junior`) — Sự khác biệt giữa ng build và ng build --configuration production là gì?
- **#141** (`Junior`) — Schematics đóng vai trò gì trong Angular CLI?
- **#142** (`Junior`) — Builders trong ngữ cảnh Angular CLI là gì?
- **#143** (`Junior`) — Lệnh nào tạo một workspace đa dự án Angular?
- **#144** (`Junior`) — Tùy chọn ng serve nào thay đổi cổng máy chủ phát triển?
- **#145** (`Junior`) — Lệnh nào thêm một thư viện bên thứ ba vào dự án Angular?

---

## Câu hỏi & Câu trả lời nhanh

### #128. Lệnh nào tạo một dự án Angular mới?
**Mức độ:** `Junior`

Lệnh ng new tạo một dự án Angular mới với tất cả các file cấu hình cần thiết (angular.json, tsconfig.json, package.json), tự động cài đặt các dependency npm và khởi tạo một kho lưu trữ Git. Lệnh này là điểm khởi đầu tiêu chuẩn cho bất kỳ dự án Angular nào và thiết lập cấu trúc được khuyến nghị bởi nhóm Angular. Nó cũng cung cấp các tùy chọn tương tác để chọn routing, bộ tiền xử lý CSS và chế độ strict của TypeScript.

### #129. Lệnh nào khởi động máy chủ phát triển Angular?
**Mức độ:** `Junior`

Lệnh ng serve khởi động máy chủ phát triển Angular với tính năng tự động tải lại (hot reload). Nó biên dịch ứng dụng ở chế độ phát triển và làm cho nó có thể truy cập tại localhost:4200 theo mặc định. Máy chủ giám sát các thay đổi của file TypeScript, HTML và CSS, sau đó tự động biên dịch lại và làm mới trình duyệt để có quy trình làm việc phát triển hiệu quả. Lệnh này sử dụng webpack-dev-server ở phía sau để tối ưu hóa hiệu suất biên dịch.

### #130. File nào chứa cấu hình chính của dự án Angular?
**Mức độ:** `Junior`

File angular.json chứa toàn bộ cấu hình dự án Angular, bao gồm các tùy chọn build, đường dẫn asset, cấu hình môi trường và cài đặt builder. File trung tâm này cho phép tùy chỉnh hành vi của CLI, xác định cấu hình cho phát triển và sản xuất, cấu hình đường dẫn style và script toàn cục, và quản lý nhiều dự án trong một workspace đa dự án. Đây là file quan trọng nhất cho cấu hình Angular CLI.

### #131. Lệnh nào biên dịch ứng dụng Angular cho production?
**Mức độ:** `Junior`

Lệnh ng build --configuration production biên dịch ứng dụng với các tối ưu hóa production như minification, tree-shaking và biên dịch AOT. Phiên bản tối ưu này giảm đáng kể kích thước bundle và cải thiện hiệu suất. Các file được tạo trong thư mục dist theo mặc định.

### #132. Lệnh nào chạy unit test trong dự án Angular?
**Mức độ:** `Junior`

Lệnh ng test chạy unit test sử dụng Karma làm test runner và Jasmine làm testing framework theo mặc định. Nó mở trình duyệt Chrome, thực thi tất cả các file *.spec.ts và hiển thị kết quả theo thời gian thực với coverage code. Chế độ watch được kích hoạt mặc định, cho phép tự động chạy lại test khi code thay đổi. Để chạy test ở chế độ CI không có trình duyệt, hãy sử dụng tùy chọn --watch=false --browsers=ChromeHeadless.

### #133. Lệnh nào hiển thị thông tin chi tiết về phiên bản Angular đã cài đặt?
**Mức độ:** `Junior`

Lệnh ng version (hoặc ng v) hiển thị phiên bản Angular CLI cùng với phiên bản của tất cả các package Angular được cài đặt trong dự án. Nó cũng cung cấp thông tin về Node.js, npm và hệ điều hành. Thông tin này hữu ích cho việc gỡ lỗi và xác minh tính tương thích. Các phím tắt --version và -v chỉ hiển thị phiên bản CLI mà không có chi tiết.

### #134. Lệnh nào tạo một component Angular mới?
**Mức độ:** `Junior`

Lệnh ng generate component tạo một component mới với tất cả các file cần thiết: TypeScript (.ts), template HTML, stylesheet CSS và file test (.spec.ts). Nó tự động cập nhật module cha để khai báo component trong mảng declarations. Lệnh này tuân theo quy ước đặt tên của Angular (kebab-case cho file, PascalCase cho class) và tổ chức file theo cấu trúc của dự án.

### #135. Dạng viết tắt của lệnh ng generate component là gì?
**Mức độ:** `Junior`

Dạng viết tắt ng g c cho phép tạo component nhanh chóng với ít gõ phím hơn. Angular CLI chấp nhận các phím tắt cho tất cả các lệnh generate: g cho generate, c cho component, s cho service, m cho module, d cho directive và p cho pipe. Các phím tắt này được các nhà phát triển sử dụng rộng rãi để tiết kiệm thời gian khi tạo file. Ví dụ, ng g s auth/user nhanh chóng tạo một UserService trong thư mục auth.

### #136. Lệnh nào tạo một service Angular?
**Mức độ:** `Junior`

Lệnh ng generate service tạo một service có thể inject mới với decorator @Injectable và file test của nó. Các service Angular được sử dụng cho logic nghiệp vụ, gọi API, chia sẻ dữ liệu giữa các component và quản lý state. Theo mặc định, service được cung cấp ở cấp root với providedIn: 'root', làm cho nó có sẵn trong toàn bộ ứng dụng như một singleton. Cách tiếp cận này tối ưu hóa tree-shaking bằng cách chỉ tải service nếu nó thực sự được sử dụng.

### #137. Lệnh nào tạo một module Angular?
**Mức độ:** `Junior`

Lệnh ng generate module tạo một NgModule mới cho phép tổ chức ứng dụng thành các khối chức năng gắn kết. Các module nhóm các component, directive, pipe và service liên quan vào một đơn vị có thể tái sử dụng. Tổ chức module này tạo điều kiện thuận lợi cho việc bảo trì, lazy loading để tối ưu hóa hiệu suất và tái sử dụng code trong các ứng dụng lớn. Tùy chọn --routing tự động tạo một module routing liên kết để xử lý điều hướng.

### #138. Tùy chọn nào tạo một component standalone?
**Mức độ:** `Junior`

Tùy chọn --standalone tạo một component không cần được khai báo trong NgModule. Các component standalone đơn giản hóa kiến trúc Angular bằng cách quản lý các dependency của riêng chúng qua thuộc tính imports trong decorator @Component. Cách tiếp cận hiện đại này, được giới thiệu trong Angular 14, được khuyến nghị cho các ứng dụng mới vì nó giảm boilerplate, cải thiện tree-shaking và tạo điều kiện cho lazy loading. Nó cho phép di chuyển dần dần sang kiến trúc không có module.

### #139. Lệnh nào tạo một directive Angular?
**Mức độ:** `Junior`

Lệnh ng generate directive tạo một directive mới với decorator @Directive và file test của nó. Directive cho phép sửa đổi hành vi hoặc hình thức của các phần tử DOM bằng cách gắn logic tùy chỉnh. Chúng hữu ích để thêm các tính năng có thể tái sử dụng như xác thực form, tooltip, kéo thả hoặc thao tác DOM. Angular phân biệt directive cấu trúc (*ngIf, *ngFor) sửa đổi cấu trúc DOM và directive thuộc tính sửa đổi hình thức hoặc hành vi.

### #140. Sự khác biệt giữa ng build và ng build --configuration production là gì?
**Mức độ:** `Junior`

Lệnh ng build không có tùy chọn biên dịch ở chế độ phát triển mà không có tối ưu hóa, trong khi ng build --configuration production kích hoạt các tối ưu hóa như minification, biên dịch AOT, tree-shaking và xóa console.log. Production build tạo ra các bundle nhỏ hơn nhiều và hiệu suất cao hơn, cần thiết cho việc triển khai.

### #141. Schematics đóng vai trò gì trong Angular CLI?
**Mức độ:** `Junior`

Schematics là các bộ tạo code tự động hóa việc tạo và sửa đổi file trong dự án Angular. Chúng định nghĩa các template được sử dụng bởi ng generate và có thể được tùy chỉnh hoặc mở rộng để tạo schematics tùy chỉnh. Schematics đảm bảo tính nhất quán của code, tự động áp dụng các quy ước đặt tên và thực hành tốt nhất, và thậm chí có thể sửa đổi các file hiện có khi cài đặt thư viện bên thứ ba qua ng add.

### #142. Builders trong ngữ cảnh Angular CLI là gì?
**Mức độ:** `Junior`

Builders là các công cụ thực hiện các tác vụ cụ thể như build, serve hoặc test trong dự án Angular. Mỗi builder được cấu hình trong angular.json với các tùy chọn và target riêng. Ví dụ, @angular-devkit/build-angular:browser là builder mặc định để biên dịch. Các builders tùy chỉnh cho phép tích hợp các công cụ bên thứ ba như Webpack, Jest hoặc Cypress, mang lại sự linh hoạt hoàn toàn trong quá trình build và triển khai.

### #143. Lệnh nào tạo một workspace đa dự án Angular?
**Mức độ:** `Junior`

Lệnh ng new với tùy chọn --create-application=false tạo một workspace trống không có ứng dụng mặc định, cho phép thêm nhiều dự án hoặc thư viện sau này. Cách tiếp cận này lý tưởng cho monorepo nơi nhiều ứng dụng Angular chia sẻ code chung như component UI, service hoặc utility. Các dự án bổ sung được thêm bằng ng generate application cho ứng dụng đầy đủ hoặc ng generate library cho code chia sẻ. Workspace cấu hình angular.json để quản lý tất cả các dự án tập trung.

### #144. Tùy chọn ng serve nào thay đổi cổng máy chủ phát triển?
**Mức độ:** `Junior`

Tùy chọn --port cho phép chỉ định một cổng tùy chỉnh cho máy chủ phát triển Angular. Theo mặc định, ng serve sử dụng cổng 4200, nhưng thường cần thay đổi nó để tránh xung đột với các ứng dụng khác hoặc để chạy nhiều dự án Angular đồng thời trên cùng một máy. Tùy chọn này rất cần thiết trong kiến trúc micro-frontend hoặc khi phát triển nhiều ứng dụng song song. Bạn cũng có thể cấu hình cổng mặc định trong angular.json.

### #145. Lệnh nào thêm một thư viện bên thứ ba vào dự án Angular?
**Mức độ:** `Junior`

Lệnh ng add cài đặt một thư viện npm và tự động chạy schematic cài đặt của nó để cấu hình dự án. Không giống như npm install chỉ tải xuống các package, ng add có thể sửa đổi angular.json, thêm imports vào app.module.ts, cấu hình các style toàn cục và tạo các file cấu hình. Lệnh này rất cần thiết cho Angular Material, NgRx, PWA và các thư viện khác yêu cầu tích hợp phức tạp.
