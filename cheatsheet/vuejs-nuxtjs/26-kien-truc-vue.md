# 26. Kiến trúc Vue

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#508** (`Senior`) — Kiến trúc feature-first trong Vue/Nuxt là gì?
- **#509** (`Senior`) — Pattern Container/Presentational trong Vue là gì?
- **#510** (`Senior`) — Sự khác biệt giữa kiến trúc layer-first và feature-first là gì?
- **#511** (`Senior`) — Renderless components trong Vue là gì?
- **#512** (`Senior`) — Làm thế nào để tổ chức composables trong kiến trúc feature-first?
- **#513** (`Senior`) — Compound component pattern là gì?
- **#514** (`Senior`) — Nên áp dụng quy ước đặt tên nào cho composables?
- **#515** (`Senior`) — Trong kiến trúc modular, lợi ích chính của việc cô lập mỗi feature trong thư mục riêng của nó là gì?
- **#516** (`Senior`) — Làm thế nào để quản lý giao tiếp giữa các feature trong kiến trúc modular?
- **#517** (`Senior`) — Module boundary trong kiến trúc feature-first là gì?
- **#518** (`Senior`) — Làm thế nào để cấu trúc một thư mục feature trong kiến trúc modular?
- **#519** (`Senior`) — Lợi ích của việc sử dụng monorepo cho ứng dụng Vue/Nuxt là gì?
- **#520** (`Senior`) — Làm thế nào để tổ chức các export của feature nhằm duy trì tính đóng gói?
- **#521** (`Senior`) — Domain-driven design trong bối cảnh Vue/Nuxt là gì?
- **#522** (`Senior`) — Bounded context trong một kiến trúc domain-driven là gì?
- **#523** (`Senior`) — Sự khác biệt giữa domain services và application services là gì?
- **#524** (`Senior`) — Làm thế nào để quản lý các dependency dùng chung trong kiến trúc feature-first?
- **#525** (`Senior`) — Làm thế nào để kiểm thử composables trong kiến trúc dạng module?
- **#526** (`Senior`) — Aggregate trong domain-driven design là gì?
- **#527** (`Senior`) — Làm thế nào để kết hợp nhiều composable mà vẫn tránh được phụ thuộc vòng?
- **#528** (`Senior`) — Những đánh đổi giữa kiến trúc feature-first nghiêm ngặt và kiến trúc lai là gì?
- **#529** (`Senior`) — Làm thế nào để quản lý khả năng mở rộng của kiến trúc mô-đun khi số lượng feature tăng đáng kể?

---

## Câu hỏi & Câu trả lời nhanh

### #508. Kiến trúc feature-first trong Vue/Nuxt là gì?
**Mức độ:** `Senior`

Kiến trúc feature-first tổ chức mã theo các tính năng nghiệp vụ thay vì theo loại kỹ thuật. Mỗi feature chứa các component, composables, store và type của nó trong một thư mục riêng. Cách tiếp cận này cải thiện khả năng bảo trì bằng cách gom mọi thứ liên quan đến một tính năng vào một chỗ, tạo thuận lợi cho làm việc nhóm vì các lập trình viên có thể làm việc trên những feature độc lập, và làm cho mã có tính module hơn bằng cách cho phép bật/tắt feature một cách dễ dàng.

### #509. Pattern Container/Presentational trong Vue là gì?
**Mức độ:** `Senior`

Pattern Container/Presentational tách các component thành hai loại: container xử lý logic nghiệp vụ, các lệnh gọi API và state, và presentational chỉ nhận props và emit sự kiện. Sự tách biệt này cải thiện khả năng tái sử dụng của component UI, tạo thuận lợi cho việc unit test các component presentational, và làm rõ trách nhiệm bằng cách cô lập logic trong container.

### #510. Sự khác biệt giữa kiến trúc layer-first và feature-first là gì?
**Mức độ:** `Senior`

Kiến trúc layer-first tổ chức mã thành các lớp kỹ thuật (components, composables, stores, utils) trong đó tất cả các component nằm cùng nhau, tất cả các composables nằm cùng nhau, v.v. Feature-first nhóm theo các tính năng nghiệp vụ trong đó mỗi feature chứa các component, composables và store riêng của nó. Layer-first đơn giản hơn cho các dự án nhỏ nhưng trở nên khó bảo trì khi dự án phát triển vì các tệp liên quan đến cùng một tính năng bị phân tán. Feature-first mở rộng tốt hơn và tạo thuận lợi cho làm việc nhóm.

### #511. Renderless components trong Vue là gì?
**Mức độ:** `Senior`

Renderless components là các component cung cấp logic tái sử dụng thông qua scoped slots mà không áp đặt bất kỳ cấu trúc HTML nào. Chúng xuất ra dữ liệu và phương thức mà component cha có thể sử dụng cho việc render của riêng nó. Cách tiếp cận này mang lại sự linh hoạt tối đa vì component cha kiểm soát hoàn toàn markup, cho phép tái sử dụng logic phức tạp mà không lặp lại code, và tạo điều kiện kết hợp hành vi mà không gắn kết logic với phần trình bày.

### #512. Làm thế nào để tổ chức composables trong kiến trúc feature-first?
**Mức độ:** `Senior`

Trong kiến trúc feature-first, các composables riêng của một feature được đặt trong thư mục của feature đó, trong khi các composables được chia sẻ giữa nhiều feature nằm trong một thư mục chung ở thư mục gốc. Cách tổ chức này làm rõ các phụ thuộc giữa các feature, tránh sự ràng buộc quá mức bằng cách nhanh chóng xác định các phụ thuộc dùng chung, và tạo điều kiện xóa hoặc sửa đổi feature mà không ảnh hưởng đến phần còn lại của ứng dụng.

### #513. Compound component pattern là gì?
**Mức độ:** `Senior`

Compound component pattern tạo ra các component hoạt động cùng nhau để tạo thành một giao diện gắn kết, trong đó component cha chia sẻ trạng thái của nó với các component con thông qua provide/inject. Pattern này cải thiện API của component bằng cách làm cho nó khai báo và trực quan hơn, cho phép tùy chỉnh linh hoạt trong khi vẫn duy trì tính nhất quán nội bộ, và giảm trùng lặp props bằng cách tập trung trạng thái ở component cha.

### #514. Nên áp dụng quy ước đặt tên nào cho composables?
**Mức độ:** `Senior`

Quy ước chuẩn là thêm tiền tố 'use' cho composables, theo sau là một tên mô tả ở dạng camelCase. Quy ước này cải thiện khả năng đọc bằng cách nhận diện ngay các composables trong code, tuân theo các tiêu chuẩn của cộng đồng Vue được thiết lập từ Vue 3, và tạo điều kiện tự động hoàn thành trong các IDE nhận diện pattern này. Composables nên có tên rõ ràng phản ánh chức năng nghiệp vụ hoặc kỹ thuật của chúng.

### #515. Trong kiến trúc modular, lợi ích chính của việc cô lập mỗi feature trong thư mục riêng của nó là gì?
**Mức độ:** `Senior`

Việc cô lập các feature trong các thư mục riêng cho phép quản lý các dependency một cách rõ ràng và giảm coupling giữa các module. Mỗi feature trở nên độc lập với tài nguyên riêng của nó, giúp dễ hiểu code hơn vì mọi thứ được nhóm lại, đơn giản hóa việc xóa hoặc thay thế feature, và cho phép nhiều nhóm phát triển song song mà không xung đột. Cách tiếp cận này cũng cải thiện khả năng kiểm thử bằng cách cô lập các dependency.

### #516. Làm thế nào để quản lý giao tiếp giữa các feature trong kiến trúc modular?
**Mức độ:** `Senior`

Giao tiếp giữa các feature nên được quản lý thông qua các interface công khai rõ ràng: shared store, event bus hoặc composable chung. Cách tiếp cận này duy trì tính đóng gói bằng cách tránh truy cập trực tiếp vào internal của một feature, tạo điều kiện cho việc refactoring vì các interface contract rõ ràng, và cho phép theo dõi các dependency giữa các module. Điều quan trọng là tránh import trực tiếp giữa các feature và ưu tiên một lớp trừu tượng chung.

### #517. Module boundary trong kiến trúc feature-first là gì?
**Mức độ:** `Senior`

Một module boundary xác định rõ ràng những gì là công khai và riêng tư trong một feature thông qua một file index chỉ phơi bày những gì cần được truy cập từ bên ngoài. Thực hành này bảo vệ các chi tiết triển khai nội bộ, tạo điều kiện cho việc refactoring bằng cách cho phép thay đổi internal mà không phá vỡ public API, và ngầm tài liệu hóa interface của module. Các import từ bên ngoài luôn phải đi qua boundary này.

### #518. Làm thế nào để cấu trúc một thư mục feature trong kiến trúc modular?
**Mức độ:** `Senior`

Một thư mục feature có cấu trúc tốt chứa các thư mục con cho components, composables, stores, types và utils đặc thù của feature, cùng với một file index phơi bày public API. Cách tổ chức này duy trì sự gắn kết bằng cách nhóm mọi thứ liên quan lại với nhau, tạo điều kiện cho việc điều hướng bằng cách tuân theo một cấu trúc có thể dự đoán, và cho phép cô lập hoàn toàn feature. Các test nên được đặt cùng vị trí với code được kiểm thử.

### #519. Lợi ích của việc sử dụng monorepo cho ứng dụng Vue/Nuxt là gì?
**Mức độ:** `Senior`

Một monorepo cho phép quản lý nhiều package liên quan trong một repository duy nhất với các dependency được chia sẻ và versioning được phối hợp. Cách tiếp cận này giúp việc refactoring xuyên package dễ dàng hơn vì mọi thứ đều nằm trong cùng một repo, đơn giản hóa việc kiểm thử tích hợp giữa các package và cho phép chia sẻ các cấu hình và công cụ chung. Các công cụ như pnpm workspaces hoặc turborepo tối ưu hóa việc quản lý dependency và build.

### #520. Làm thế nào để tổ chức các export của feature nhằm duy trì tính đóng gói?
**Mức độ:** `Senior`

Các export của một feature nên được tập trung trong một file index chỉ expose API công khai thông qua named export, giữ mọi thứ còn lại ở chế độ riêng tư. Cách làm này buộc người dùng phải đi qua giao diện chính thức, cho phép phát hiện việc sử dụng sai trong quá trình refactoring, và ghi rõ những gì được dự định sử dụng từ bên ngoài. Các type công khai cũng nên được export qua file này.

### #521. Domain-driven design trong bối cảnh Vue/Nuxt là gì?
**Mức độ:** `Senior`

Domain-driven design tổ chức code xoay quanh các khái niệm nghiệp vụ và ngôn ngữ chung (ubiquitous language) của doanh nghiệp thay vì các khái niệm kỹ thuật. Cách tiếp cận này tạo ra các bounded context đóng gói logic nghiệp vụ, sử dụng entity và value object để mô hình hóa domain, và phân tách rõ ràng logic nghiệp vụ khỏi hạ tầng. Code phản ánh trực tiếp sự hiểu biết về domain nghiệp vụ và giúp việc giao tiếp với các chuyên gia domain dễ dàng hơn.

### #522. Bounded context trong một kiến trúc domain-driven là gì?
**Mức độ:** `Senior`

Một bounded context xác định một ranh giới rõ ràng nơi một mô hình nghiệp vụ cụ thể và ngôn ngữ chung của nó được áp dụng một cách nhất quán. Mỗi bounded context có entity và quy tắc nghiệp vụ riêng, và có thể sử dụng cùng một thuật ngữ với những ý nghĩa khác nhau. Sự phân tách này tránh được sự mơ hồ trong các mô hình, giúp mỗi context phát triển độc lập dễ dàng hơn, và cho phép các nhóm khác nhau làm việc trên những context riêng biệt mà không gây cản trở lẫn nhau.

### #523. Sự khác biệt giữa domain services và application services là gì?
**Mức độ:** `Senior`

Domain services chứa logic nghiệp vụ thuần túy không phù hợp một cách tự nhiên với một entity cụ thể và sử dụng ngôn ngữ phổ quát của domain. Application services điều phối các use case, phối hợp các lời gọi đến domain services và xử lý các khía cạnh kỹ thuật như transaction và validation. Domain services có thể tái sử dụng và kiểm thử độc lập, trong khi application services phụ thuộc vào hạ tầng và các use case cụ thể.

### #524. Làm thế nào để quản lý các dependency dùng chung trong kiến trúc feature-first?
**Mức độ:** `Senior`

Các dependency dùng chung nên được đặt trong một thư mục chung ở gốc dự án, được tổ chức rõ ràng theo loại (composables, components, types, utils). Cách tiếp cận này nhanh chóng xác định những gì được nhiều feature sử dụng, cho phép kiểm tra mức độ coupling giữa các module qua các import và tránh trùng lặp mã. Điều quan trọng là phải giới hạn các dependency dùng chung này và ưu tiên trùng lặp nếu coupling trở nên có vấn đề.

### #525. Làm thế nào để kiểm thử composables trong kiến trúc dạng module?
**Mức độ:** `Senior`

Composables nên được kiểm thử một cách độc lập bằng cách mock các dependency bên ngoài và sử dụng các tiện ích kiểm thử của Vue như mountComposition hoặc các helper tùy chỉnh tạo ra một ngữ cảnh Vue tối thiểu. Cách tiếp cận này kiểm thử logic mà không cần mount toàn bộ component, giúp kiểm thử các trường hợp biên và lỗi dễ dàng hơn, và cho phép xác minh tính reactivity cùng các side effect. Các bài test nên được đặt cạnh các composables được kiểm thử để dễ bảo trì.

### #526. Aggregate trong domain-driven design là gì?
**Mức độ:** `Senior`

Aggregate là một cụm các entity và value object được xử lý như một đơn vị gắn kết, với một aggregate root kiểm soát quyền truy cập và đảm bảo tính bất biến của các quy tắc nghiệp vụ. Mọi thay đổi đều đi qua root, nơi xác thực tính nhất quán của toàn bộ. Cách tiếp cận này duy trì tính toàn vẹn của dữ liệu nghiệp vụ, đơn giản hóa việc quản lý transaction bằng cách xác định ranh giới rõ ràng, và giảm độ phức tạp bằng cách đóng gói các quy tắc nghiệp vụ phức tạp.

### #527. Làm thế nào để kết hợp nhiều composable mà vẫn tránh được phụ thuộc vòng?
**Mức độ:** `Senior`

Để tránh phụ thuộc vòng, hãy thiết lập một hệ thống phân cấp rõ ràng trong đó các composable cấp thấp không phụ thuộc vào các composable cấp cao, sử dụng dependency injection để đảo ngược quyền kiểm soát và tạo các interface trừu tượng khi cần thiết. Cách tổ chức này cho phép kết hợp linh hoạt trong khi vẫn duy trì đồ thị phụ thuộc phi chu trình, giúp dễ dàng viết unit test nhờ khả năng mocking và cải thiện khả năng bảo trì bằng cách làm rõ mối quan hệ giữa các composable.

### #528. Những đánh đổi giữa kiến trúc feature-first nghiêm ngặt và kiến trúc lai là gì?
**Mức độ:** `Senior`

Kiến trúc feature-first nghiêm ngặt tối đa hóa sự cô lập và tính tự chủ của các feature với rủi ro lặp lại mã, trong khi kiến trúc lai cho phép chia sẻ nhiều hơn nhưng làm tăng sự ràng buộc giữa các module. Cách tiếp cận nghiêm ngặt giúp dễ mở rộng và làm việc song song nhưng có thể trông như thiết kế thừa đối với các dự án nhỏ. Kiến trúc lai mang lại tính thực dụng hơn bằng cách chấp nhận mã chia sẻ một cách chiến lược trong khi vẫn duy trì cấu trúc rõ ràng. Lựa chọn phụ thuộc vào quy mô nhóm, độ phức tạp của lĩnh vực và tốc độ mong muốn.

### #529. Làm thế nào để quản lý khả năng mở rộng của kiến trúc mô-đun khi số lượng feature tăng đáng kể?
**Mức độ:** `Senior`

Để mở rộng kiến trúc mô-đun, hãy giới thiệu các meta-module nhóm các feature liên quan thành các domain logic, tự động hóa việc tạo boilerplate bằng CLI tools, thiết lập các quy ước nghiêm ngặt có tài liệu để duy trì tính nhất quán và triển khai các công cụ phân tích phụ thuộc để phát hiện sự ràng buộc quá mức. Việc tối ưu hóa build bằng lazy loading theo từng feature và code splitting thông minh cũng rất cần thiết, và nên cân nhắc chuyển sang monorepo với các package riêng biệt nếu độ phức tạp trở nên không thể kiểm soát.
