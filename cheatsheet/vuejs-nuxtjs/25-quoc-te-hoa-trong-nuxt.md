# 25. Quốc tế hóa trong Nuxt

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 18
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#490** (`Senior`) — Module @nuxtjs/i18n mang lại điều gì cho một ứng dụng Nuxt?
- **#491** (`Senior`) — Cấu hình nào cho phép định nghĩa locale mặc định của một ứng dụng Nuxt i18n?
- **#492** (`Senior`) — Làm thế nào để truy cập các bản dịch trong một component Vue với @nuxtjs/i18n?
- **#493** (`Senior`) — Làm thế nào để thay đổi locale đang hoạt động một cách động trong ứng dụng Nuxt i18n?
- **#494** (`Senior`) — Sự khác biệt giữa các chiến lược routing prefix_except_default và prefix là gì?
- **#495** (`Senior`) — Làm thế nào để tạo liên kết đến một route đã được bản địa hóa trong template với @nuxtjs/i18n?
- **#496** (`Senior`) — Lợi ích chính của lazy loading các tệp dịch trong @nuxtjs/i18n là gì?
- **#497** (`Senior`) — Làm thế nào để cấu hình lazy loading cho các bản dịch trong @nuxtjs/i18n?
- **#498** (`Senior`) — @nuxtjs/i18n xử lý SEO đa ngôn ngữ một cách tự động như thế nào?
- **#499** (`Senior`) — Tùy chọn nào cho phép tự động phát hiện ngôn ngữ ưu tiên của trình duyệt người dùng?
- **#500** (`Senior`) — Đâu là best practice để tổ chức các tệp dịch trong một dự án quy mô lớn?
- **#501** (`Senior`) — Làm thế nào để xử lý nội suy biến trong các bản dịch với vue-i18n?
- **#502** (`Senior`) — Làm thế nào để tùy chỉnh đường dẫn route cho các locale khác nhau trong @nuxtjs/i18n?
- **#503** (`Senior`) — Mục đích của thuộc tính differentDomains trong cấu hình locale là gì?
- **#504** (`Senior`) — Làm thế nào để tối ưu hiệu suất của một ứng dụng Nuxt i18n với nhiều nội dung được dịch?
- **#505** (`Senior`) — Làm thế nào để xử lý bản dịch nội dung động từ một API bên ngoài trong ứng dụng Nuxt i18n?
- **#506** (`Senior`) — Làm thế nào để xử lý hiệu quả việc dịch ngày tháng, số và tiền tệ trong các locale khác nhau?
- **#507** (`Senior`) — Nên áp dụng chiến lược nào để di chuyển dần một ứng dụng Nuxt hiện có sang @nuxtjs/i18n?

---

## Câu hỏi & Câu trả lời nhanh

### #490. Module @nuxtjs/i18n mang lại điều gì cho một ứng dụng Nuxt?
**Mức độ:** `Senior`

Module @nuxtjs/i18n tích hợp vue-i18n vào Nuxt và bổ sung các tính năng đặc thù của framework như routing tự động theo locale, phát hiện ngôn ngữ trình duyệt, SEO đa ngôn ngữ và tạo tự động các route được bản địa hóa. Nó đơn giản hóa đáng kể việc thiết lập một ứng dụng đa ngôn ngữ bằng cách tự động xử lý các khía cạnh kỹ thuật phức tạp như chuyển hướng, thẻ meta alternate và lazy loading các bản dịch.

### #491. Cấu hình nào cho phép định nghĩa locale mặc định của một ứng dụng Nuxt i18n?
**Mức độ:** `Senior`

Thuộc tính defaultLocale trong cấu hình i18n định nghĩa ngôn ngữ mặc định được sử dụng khi không có locale cụ thể nào được phát hiện hoặc yêu cầu. Locale này đóng vai trò fallback và được dùng cho gốc của trang nếu strategy routing cho phép. Nó phải tương ứng với một trong các mã được định nghĩa trong mảng locales. Đây là một tham số nền tảng đảm bảo ứng dụng luôn có một ngôn ngữ tham chiếu hoạt động được.

### #492. Làm thế nào để truy cập các bản dịch trong một component Vue với @nuxtjs/i18n?
**Mức độ:** `Senior`

Composable useI18n do @nuxtjs/i18n cung cấp expose hàm t cho phép truy cập các bản dịch được định nghĩa trong các file locale. Hàm này nhận một key bản dịch và các tham số tùy chọn để nội suy (interpolation). Đây là phương pháp được khuyến nghị trong Nuxt 3 với Composition API, thay thế cú pháp cũ this.$t. Composable cũng cung cấp quyền truy cập vào các tính năng khác như locale, locales và setLocale để quản lý ngôn ngữ một cách động.

### #493. Làm thế nào để thay đổi locale đang hoạt động một cách động trong ứng dụng Nuxt i18n?
**Mức độ:** `Senior`

Composable useI18n cung cấp hàm setLocale cho phép thay đổi locale đang hoạt động một cách lập trình. Hàm này tự động kích hoạt điều hướng đến route tương ứng trong locale mới, cập nhật các thẻ HTML lang, tải lại bản dịch nếu cần và xử lý thay đổi hướng văn bản cho các ngôn ngữ RTL. Đây là phương pháp được khuyến nghị vì nó đảm bảo tính nhất quán giữa trạng thái ứng dụng và URL.

### #494. Sự khác biệt giữa các chiến lược routing prefix_except_default và prefix là gì?
**Mức độ:** `Senior`

Chiến lược prefix_except_default không thêm tiền tố vào URL của locale mặc định, cho phép URL gọn gàng cho ngôn ngữ chính, trong khi prefix luôn thêm tiền tố locale vào tất cả URL một cách có hệ thống. Ví dụ với prefix_except_default và defaultLocale fr, chúng ta có /about cho tiếng Pháp và /en/about cho tiếng Anh. Với prefix, chúng ta có /fr/about và /en/about. Lựa chọn phụ thuộc vào nhu cầu SEO và trải nghiệm người dùng mong muốn.

### #495. Làm thế nào để tạo liên kết đến một route đã được bản địa hóa trong template với @nuxtjs/i18n?
**Mức độ:** `Senior`

Composable useLocalePath trả về một hàm tự động tạo URL chính xác cho một route nhất định trong locale đang hoạt động. Nó xử lý tiền tố locale theo chiến lược được cấu hình và cho phép chỉ định một locale khác thông qua tham số tùy chọn. Cách tiếp cận này tốt hơn so với các liên kết được mã hóa cứng vì nó tự động thích ứng với cấu hình i18n và tránh lỗi routing. Composable có thể được sử dụng với NuxtLink để tạo các liên kết typesafe và đã được bản địa hóa.

### #496. Lợi ích chính của lazy loading các tệp dịch trong @nuxtjs/i18n là gì?
**Mức độ:** `Senior`

Lazy loading cho phép tải bản dịch của một locale chỉ khi người dùng kích hoạt nó, do đó giảm kích thước bundle JavaScript ban đầu và cải thiện hiệu suất tải. Đối với một ứng dụng có nhiều ngôn ngữ và nhiều nội dung được dịch, điều này có thể tiết kiệm đáng kể vài trăm kilobyte. Cách tiếp cận này được khuyến nghị đặc biệt cho các ứng dụng có hơn ba ngôn ngữ hoặc có các tệp dịch lớn, vì nó cải thiện Time to Interactive.

### #497. Làm thế nào để cấu hình lazy loading cho các bản dịch trong @nuxtjs/i18n?
**Mức độ:** `Senior`

Để bật lazy loading, hãy đặt lazy thành true trong cấu hình i18n và chỉ định thuộc tính files cho mỗi locale với đường dẫn đến tệp dịch của nó. Khi đó module sẽ sử dụng dynamic import để tải các tệp này theo yêu cầu. Cũng có thể cấu hình langDir để xác định thư mục chứa các tệp, cho phép tổ chức các bản dịch một cách gọn gàng. Cấu hình này tách việc tải các bản dịch khỏi bundle chính của ứng dụng.

### #498. @nuxtjs/i18n xử lý SEO đa ngôn ngữ một cách tự động như thế nào?
**Mức độ:** `Senior`

Module tự động tạo các thẻ HTML phù hợp cho SEO đa ngôn ngữ, bao gồm các thẻ link rel alternate hreflang để chỉ cho các công cụ tìm kiếm biết các phiên bản thay thế của mỗi trang, thuộc tính lang trên thẻ html, và các thẻ Open Graph được bản địa hóa. Nó cũng cấu hình các routes canonical để tránh nội dung trùng lặp. Những tối ưu hóa này rất cần thiết cho SEO quốc tế tốt vì chúng giúp Google và các công cụ khác hiểu cấu trúc đa ngôn ngữ của trang web và hiển thị phiên bản đúng theo ngôn ngữ của người dùng.

### #499. Tùy chọn nào cho phép tự động phát hiện ngôn ngữ ưu tiên của trình duyệt người dùng?
**Mức độ:** `Senior`

Cấu hình detectBrowserLanguage bật tính năng tự động phát hiện ngôn ngữ ưu tiên của trình duyệt thông qua header Accept-Language ở phía server và navigator.language ở phía client. Nó cung cấp nhiều tùy chọn như useCookie để lưu giữ lựa chọn, cookieKey để đặt tên cho cookie, alwaysRedirect để buộc chuyển hướng, và fallbackLocale để xác định ngôn ngữ dự phòng. Tính năng này cải thiện UX bằng cách tự động hiển thị nội dung bằng ngôn ngữ ưu tiên của người dùng trong lần truy cập đầu tiên, đồng thời tôn trọng các lựa chọn rõ ràng của họ trong những lần truy cập tiếp theo.

### #500. Đâu là best practice để tổ chức các tệp dịch trong một dự án quy mô lớn?
**Mức độ:** `Senior`

Đối với các dự án phức tạp, nên cấu trúc các bản dịch theo miền chức năng hoặc module nghiệp vụ thay vì có một tệp nguyên khối duy nhất cho mỗi locale. Điều này có thể đạt được bằng cách sử dụng các tệp riêng biệt rồi hợp nhất lại, hoặc bằng cách định nghĩa nhiều namespace. Cách tiếp cận này giúp việc bảo trì cộng tác dễ dàng hơn vì các nhóm khác nhau có thể làm việc trên các tệp dịch của riêng họ mà không xung đột, cải thiện khả năng đọc của mã, và cho phép lazy loading các bản dịch chi tiết hơn theo các phần của ứng dụng được truy cập.

### #501. Làm thế nào để xử lý nội suy biến trong các bản dịch với vue-i18n?
**Mức độ:** `Senior`

Vue-i18n sử dụng cú pháp placeholder với dấu ngoặc nhọn trong các file dịch, và hàm t chấp nhận một object làm tham số thứ hai để cung cấp các giá trị cần nội suy. Ví dụ, với khóa greeting được định nghĩa là Hello name, gọi t greeting, name John sẽ tạo ra Hello John. Cách tiếp cận này cho phép tạo các bản dịch động trong khi vẫn giữ cho các file dịch dễ đọc. Cũng có thể sử dụng các modifier để định dạng số, ngày tháng và tiền tệ theo quy ước của từng locale.

### #502. Làm thế nào để tùy chỉnh đường dẫn route cho các locale khác nhau trong @nuxtjs/i18n?
**Mức độ:** `Senior`

Cấu hình customRoutes hoặc pages trong các tùy chọn i18n cho phép định nghĩa các đường dẫn cụ thể cho từng locale đối với mỗi route. Ví dụ, một trang about có thể trở thành apropos trong tiếng Pháp và uber-uns trong tiếng Đức. Điều này cải thiện đáng kể SEO vì các URL ở ngôn ngữ địa phương và chứa các từ khóa liên quan đến từng thị trường. Việc tùy chỉnh này có thể được thực hiện toàn cục trong nuxt.config hoặc ở cấp độ từng trang với definePageMeta. Đây là một thực hành được khuyến nghị cho các trang web hướng đến quốc tế hóa thực sự.

### #503. Mục đích của thuộc tính differentDomains trong cấu hình locale là gì?
**Mức độ:** `Senior`

Thuộc tính differentDomains cho phép liên kết mỗi locale với một domain hoặc subdomain cụ thể, ví dụ example.fr cho tiếng Pháp và example.de cho tiếng Đức. Cách tiếp cận này đặc biệt phù hợp với các công ty có các pháp nhân riêng biệt theo từng quốc gia hoặc nhắm đến SEO địa phương mạnh mẽ. Nó cho phép các chiến lược nội dung và tiếp thị khác biệt theo từng thị trường, tạo điều kiện tuân thủ các quy định địa phương như GDPR, và có thể cải thiện hiệu suất bằng cách lưu trữ mỗi phiên bản gần với đối tượng mục tiêu của nó.

### #504. Làm thế nào để tối ưu hiệu suất của một ứng dụng Nuxt i18n với nhiều nội dung được dịch?
**Mức độ:** `Senior`

Để tối ưu hiệu suất với nhiều nội dung, cần kết hợp nhiều chiến lược: bật lazy loading để tải các bản dịch theo nhu cầu, sử dụng code splitting theo trang hoặc component để chỉ tải các bản dịch cần thiết, triển khai hệ thống cache phía server cho các bản dịch được sử dụng thường xuyên, và cân nhắc tree-shaking các khóa dịch không sử dụng trong quá trình build. Cũng nên đo lường tác động bằng các công cụ như Lighthouse và cân nhắc prerendering các trang tĩnh để giảm công việc phía client.

### #505. Làm thế nào để xử lý bản dịch nội dung động từ một API bên ngoài trong ứng dụng Nuxt i18n?
**Mức độ:** `Senior`

Đối với nội dung động từ một API, có nhiều cách tiếp cận khả thi: lưu trữ bản dịch ở backend với một trường cho mỗi locale trong cơ sở dữ liệu và chỉ trả về locale được yêu cầu, sử dụng một headless CMS đa ngôn ngữ như Strapi hoặc Contentful để quản lý các bản dịch, hoặc triển khai một hệ thống fallback trong đó API trả về tất cả các locale và frontend chọn locale phù hợp. Điều quan trọng là đồng bộ locale đang hoạt động ở phía client với các yêu cầu API thông qua headers hoặc query params, và xử lý các trường hợp không tồn tại bản dịch bằng fallback thông minh về locale mặc định.

### #506. Làm thế nào để xử lý hiệu quả việc dịch ngày tháng, số và tiền tệ trong các locale khác nhau?
**Mức độ:** `Senior`

Vue-i18n tích hợp với Intl API gốc của trình duyệt để định dạng cục bộ hóa ngày tháng, số và tiền tệ. Nên sử dụng datetimeFormats và numberFormats trong cấu hình i18n để định nghĩa các định dạng có thể tái sử dụng, sau đó dùng các hàm d, n và các modifier trong templates. Cách tiếp cận này đảm bảo định dạng tuân thủ các tiêu chuẩn quốc tế cho mỗi locale mà không cần logic thủ công. Ví dụ, một mức giá sẽ được định dạng tự động thành 1 234,56 € trong tiếng Pháp và 1,234.56 € trong tiếng Anh theo các quy ước cục bộ.

### #507. Nên áp dụng chiến lược nào để di chuyển dần một ứng dụng Nuxt hiện có sang @nuxtjs/i18n?
**Mức độ:** `Senior`

Để di chuyển dần, nên bắt đầu bằng việc cài đặt và cấu hình module với một locale hoạt động duy nhất ban đầu, sau đó xác định và trích xuất các chuỗi hardcoded bằng các công cụ scanning, tạo các tệp dịch theo từng trang hoặc từng component ưu tiên các phần dễ thấy nhất, và sử dụng feature flags để bật i18n dần trên một số routes nhất định. Điều quan trọng là duy trì mã cũ song song trong quá trình chuyển đổi, thiết lập các tests để xác minh tính tương đương chức năng, và ghi lại quy trình cho nhóm.
