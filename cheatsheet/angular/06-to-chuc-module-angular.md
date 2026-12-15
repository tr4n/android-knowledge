# 06. Tổ chức Module Angular

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#106** (`Mid-level`) — Feature Module trong Angular là gì?
- **#107** (`Mid-level`) — Lợi ích chính của lazy loading trong Angular là gì?
- **#108** (`Mid-level`) — Cú pháp nào cho phép cấu hình lazy loading của một module trong Angular router?
- **#109** (`Mid-level`) — Shared Module trong Angular là gì?
- **#110** (`Mid-level`) — Vai trò của Core Module trong ứng dụng Angular là gì?
- **#111** (`Mid-level`) — Làm thế nào để ngăn Core Module bị import nhiều lần?
- **#112** (`Mid-level`) — Sự khác biệt giữa forRoot() và forChild() trong một module là gì?
- **#113** (`Mid-level`) — Tại sao tránh cung cấp service trong Shared Module?
- **#114** (`Mid-level`) — Feature Module thường chứa gì ngoài các component?
- **#115** (`Mid-level`) — Chiến lược preloading nào cho phép tải các module lazy sau lần tải ban đầu?
- **#116** (`Mid-level`) — Làm thế nào để tổ chức các module trong một ứng dụng Angular lớn?
- **#117** (`Mid-level`) — Cách thực hành tốt nhất để import CommonModule là gì?
- **#118** (`Mid-level`) — Pattern Module Registry giải quyết vấn đề gì?
- **#119** (`Mid-level`) — Làm thế nào để chia sẻ dữ liệu giữa module cha và module lazy loaded?
- **#120** (`Mid-level`) — Lỗi phổ biến khi export component trong module là gì?
- **#121** (`Mid-level`) — Standalone Components mang lại lợi thế gì so với các module truyền thống?
- **#122** (`Mid-level`) — Làm thế nào để tối ưu kích thước bundle khi sử dụng thư viện bên thứ ba trong Shared Module?
- **#123** (`Mid-level`) — Chiến lược nào nên áp dụng để quản lý phiên bản module trong kiến trúc micro-frontend?
- **#124** (`Mid-level`) — Làm thế nào để quản lý hiệu quả các phụ thuộc vòng tròn giữa các Feature Module?
- **#125** (`Mid-level`) — Cách tiếp cận nào cho phép kiểm thử một module lazy loaded một cách cô lập?
- **#126** (`Mid-level`) — Pattern nào cho phép tải có điều kiện một Feature Module dựa trên quyền của người dùng?
- **#127** (`Mid-level`) — Làm thế nào để quản lý các module chia sẻ giữa nhiều ứng dụng Angular trong một monorepo?

---

## Câu hỏi & Câu trả lời nhanh

### #106. Feature Module trong Angular là gì?
**Mức độ:** `Mid-level`

Feature Module là một module nhóm các component, service và route liên quan đến một tính năng cụ thể của ứng dụng. Tổ chức này cải thiện khả năng bảo trì bằng cách tách biệt các trách nhiệm và tạo điều kiện cho lazy loading. Mỗi feature có thể phát triển độc lập mà không ảnh hưởng đến phần còn lại của ứng dụng.

### #107. Lợi ích chính của lazy loading trong Angular là gì?
**Mức độ:** `Mid-level`

Lazy loading cho phép tải các module chỉ khi người dùng truy cập route tương ứng, do đó giảm bundle ban đầu. Cách tiếp cận này cải thiện đáng kể thời gian tải ban đầu của ứng dụng, đặc biệt là với các ứng dụng lớn. Các tính năng ít được sử dụng không còn gây ảnh hưởng đến quá trình khởi động.

### #108. Cú pháp nào cho phép cấu hình lazy loading của một module trong Angular router?
**Mức độ:** `Mid-level`

Cú pháp loadChildren với arrow function và dynamic import là phương pháp hiện đại được khuyến nghị từ Angular 8. Cách tiếp cận này sử dụng dynamic import JavaScript gốc để tree-shaking tốt hơn. Cú pháp cũ với chuỗi ký tự hiện đã bị deprecate.

### #109. Shared Module trong Angular là gì?
**Mức độ:** `Mid-level`

Shared Module nhóm các component, directive và pipe có thể tái sử dụng trong toàn bộ ứng dụng. Module này export các phần tử này để chúng có thể được import bởi các feature module cần đến. Cẩn thận không đặt các stateful service ở đó vì chúng sẽ được khởi tạo nhiều lần.

### #110. Vai trò của Core Module trong ứng dụng Angular là gì?
**Mức độ:** `Mid-level`

Core Module chứa các singleton service và các phần tử chỉ được tải một lần khi khởi động ứng dụng. Module này chỉ được import trong AppModule để đảm bảo một instance duy nhất của các service. Đặt guard trong CoreModule ngăn chặn việc khởi tạo nhiều lần gây ra vấn đề.

### #111. Làm thế nào để ngăn Core Module bị import nhiều lần?
**Mức độ:** `Mid-level`

Thêm kiểm tra trong constructor của CoreModule kiểm tra parentModule thông qua injection cho phép phát hiện lần import thứ hai và ném ra lỗi. Việc kiểm tra này đảm bảo rằng các singleton service sẽ không bị trùng lặp. Nếu parentModule tồn tại, điều đó có nghĩa là module cha đã import CoreModule rồi, điều này bị cấm.

### #112. Sự khác biệt giữa forRoot() và forChild() trong một module là gì?
**Mức độ:** `Mid-level`

forRoot cấu hình module với các singleton provider cho AppModule, trong khi forChild import module mà không có provider trong các feature module. Sự phân biệt này tránh nhiều instance của service. RouterModule sử dụng pattern này để quản lý các route và guard một cách chính xác.

### #113. Tại sao tránh cung cấp service trong Shared Module?
**Mức độ:** `Mid-level`

Mỗi lần import Shared Module sẽ tạo một instance service mới, phá vỡ pattern singleton. Service nên được cung cấp trong CoreModule với providedIn root hoặc trong một module chỉ được tải một lần. Chỉ có các component, directive và pipe stateless thuộc về Shared Module.

### #114. Feature Module thường chứa gì ngoài các component?
**Mức độ:** `Mid-level`

Feature Module bao gồm routing module riêng để tổ chức các route của tính năng. Nó cũng có thể chứa các service đặc thù cho feature và import Shared Module để tái sử dụng các component chung. Cấu trúc tự chủ này tạo điều kiện cho lazy loading và bảo trì.

### #115. Chiến lược preloading nào cho phép tải các module lazy sau lần tải ban đầu?
**Mức độ:** `Mid-level`

PreloadAllModules tự động tải tất cả các module lazy ở chế độ nền sau lần tải ban đầu của ứng dụng. Chiến lược này cung cấp sự thỏa hiệp tốt giữa hiệu suất ban đầu và điều hướng mượt mà. Để kiểm soát chi tiết hơn, có thể tạo một chiến lược preloading tùy chỉnh.

### #116. Làm thế nào để tổ chức các module trong một ứng dụng Angular lớn?
**Mức độ:** `Mid-level`

Một kiến trúc modular được tổ chức tốt tách biệt AppModule tối thiểu, CoreModule cho các singleton, SharedModule cho các thành phần tái sử dụng và một Feature Module cho mỗi chức năng chính. Cấu trúc này thúc đẩy khả năng mở rộng và cho phép nhiều nhóm làm việc song song. Mỗi feature vẫn tự chủ và có thể kiểm thử độc lập.

### #117. Cách thực hành tốt nhất để import CommonModule là gì?
**Mức độ:** `Mid-level`

CommonModule phải được import trong mỗi Feature Module và Shared Module để truy cập các directive cơ bản như ngIf và ngFor. Chỉ AppModule import BrowserModule re-export CommonModule với các chức năng browser bổ sung. Import BrowserModule trong một feature module sẽ gây ra lỗi.

### #118. Pattern Module Registry giải quyết vấn đề gì?
**Mức độ:** `Mid-level`

Module Registry cho phép tách rời các phụ thuộc giữa các feature module bằng cách đăng ký động các module có sẵn. Điều này tránh các import vòng tròn và tạo điều kiện mở rộng ứng dụng với các plugin hoặc module tùy chọn. Các module có thể đăng ký tại runtime mà không có sự liên kết chặt chẽ.

### #119. Làm thế nào để chia sẻ dữ liệu giữa module cha và module lazy loaded?
**Mức độ:** `Mid-level`

Sử dụng một service với providedIn root đảm bảo một instance duy nhất được chia sẻ giữa tất cả các module, bao gồm cả những module lazy loaded. Các service với providedIn any sẽ tạo các instance riêng biệt. Đối với dữ liệu tạm thời, việc truyền tham số qua route hoặc state resolver vẫn là một tùy chọn hợp lệ.

### #120. Lỗi phổ biến khi export component trong module là gì?
**Mức độ:** `Mid-level`

Quên thêm component vào mảng exports trong khi chúng đã được khai báo sẽ ngăn việc sử dụng chúng trong các module import. Một component phải có cả trong declarations và exports để có thể tái sử dụng. Lỗi này tạo ra lỗi biên dịch cho biết selector không được nhận diện.

### #121. Standalone Components mang lại lợi thế gì so với các module truyền thống?
**Mức độ:** `Mid-level`

Standalone Components loại bỏ nhu cầu về NgModules bằng cách khai báo trực tiếp các phụ thuộc trong metadata của component. Điều này đơn giản hóa kiến trúc, giảm boilerplate và cải thiện tree-shaking. Chúng có thể được lazy load trực tiếp mà không cần module bọc, tạo điều kiện cho việc di chuyển dần dần.

### #122. Làm thế nào để tối ưu kích thước bundle khi sử dụng thư viện bên thứ ba trong Shared Module?
**Mức độ:** `Mid-level`

Chỉ import các module cụ thể cần thiết thay vì toàn bộ thư viện sẽ giảm đáng kể bundle. Ví dụ, chỉ import MatButtonModule thay vì toàn bộ Material. Tree-shaking của Angular CLI tự động loại bỏ mã không sử dụng trong quá trình build production.

### #123. Chiến lược nào nên áp dụng để quản lý phiên bản module trong kiến trúc micro-frontend?
**Mức độ:** `Mid-level`

Module Federation của Webpack cho phép mỗi micro-frontend tải và chia sẻ các module một cách động với việc quản lý phiên bản. Mỗi ứng dụng có thể expose hoặc consume các module một cách độc lập. Cách tiếp cận này tránh trùng lặp mã đồng thời cho phép triển khai độc lập.

### #124. Làm thế nào để quản lý hiệu quả các phụ thuộc vòng tròn giữa các Feature Module?
**Mức độ:** `Mid-level`

Trích xuất các thành phần dùng chung vào một module chuyên dụng mới sẽ phá vỡ phụ thuộc vòng tròn bằng cách tạo ra một hệ thống phân cấp rõ ràng. Nếu hai feature cần các thành phần chung, các thành phần đó có lẽ thuộc về một mức độ trừu tượng cao hơn. Một giải pháp thay thế là sử dụng service với injection động thông qua injector.

### #125. Cách tiếp cận nào cho phép kiểm thử một module lazy loaded một cách cô lập?
**Mức độ:** `Mid-level`

TestBed.configureTestingModule cho phép import trực tiếp feature module mà không cần thông qua router hoặc lazy loading. Điều này cô lập module cho các unit test nhanh. Để kiểm thử chính lazy loading, sử dụng RouterTestingModule với cấu hình route mô phỏng.

### #126. Pattern nào cho phép tải có điều kiện một Feature Module dựa trên quyền của người dùng?
**Mức độ:** `Mid-level`

Sử dụng CanLoad guard trên route lazy cho phép chặn việc tải module nếu người dùng không có quyền cần thiết. Điều này tiết kiệm băng thông và bảo mật việc truy cập mã. Guard được thực thi trước khi tải xuống bundle, không giống CanActivate được thực thi sau đó.

### #127. Làm thế nào để quản lý các module chia sẻ giữa nhiều ứng dụng Angular trong một monorepo?
**Mức độ:** `Mid-level`

Tạo một thư viện chia sẻ trong workspace Nx hoặc Angular CLI cho phép tái sử dụng các module giữa các ứng dụng. Mỗi ứng dụng import thư viện như một phụ thuộc cục bộ. Các công cụ build tự động phát hiện thay đổi và tối ưu hóa bundling. Điều này thúc đẩy tính nhất quán và tránh trùng lặp.
