# 10. Styling & CSS-in-JS

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#184** (`Mid-level`) — CSS Module trong React là gì?
- **#185** (`Mid-level`) — Ưu điểm chính của styled-components là gì?
- **#186** (`Mid-level`) — Trong Next.js App Router, tại sao CSS toàn cục chỉ nên dành cho các style thực sự toàn cục?
- **#187** (`Mid-level`) — Đặc điểm chính của Tailwind CSS là gì?
- **#188** (`Mid-level`) — Nhược điểm chính của inline styles trong React là gì?
- **#189** (`Mid-level`) — Làm thế nào để áp dụng style điều kiện với CSS Modules?
- **#190** (`Mid-level`) — Ưu điểm của theming với styled-components là gì?
- **#191** (`Mid-level`) — Làm thế nào để kết hợp Tailwind CSS với các style tùy chỉnh?
- **#192** (`Mid-level`) — Sự khác biệt giữa CSS Modules và styled-components là gì?
- **#193** (`Mid-level`) — Khi nào nên ưu tiên Tailwind CSS hơn styled-components?
- **#194** (`Mid-level`) — Làm thế nào để xử lý animations với styled-components?
- **#195** (`Mid-level`) — Vai trò của composition trong styled-components là gì?
- **#196** (`Mid-level`) — Làm thế nào để tối ưu hóa hiệu suất với CSS Modules?
- **#197** (`Mid-level`) — Tại sao một class Tailwind được tạo bằng cách nội suy chuỗi, như bg-{color}-500, thường không tạo ra style nào?
- **#198** (`Mid-level`) — Làm thế nào để xử lý server-side rendering với styled-components?
- **#199** (`Mid-level`) — Trong Tailwind CSS v4, làm thế nào để thêm một màu thương hiệu tạo ra các tiện ích như bg-brand?
- **#200** (`Mid-level`) — createGlobalStyle làm gì trong styled-components?
- **#201** (`Mid-level`) — Trong Next.js App Router, cách styling nào hoạt động trong Server Component mà không cần thêm 'use client'?

---

## Câu hỏi & Câu trả lời nhanh

### #184. CSS Module trong React là gì?
**Mức độ:** `Mid-level`

CSS Modules tự động tạo tên class duy nhất bằng cách thêm hash vào tên class, giúp ngăn ngừa xung đột style giữa các component. Mỗi file CSS Module có scope cục bộ riêng, không giống như các stylesheet toàn cục truyền thống. Cách tiếp cận này cho phép viết các style module hóa mà không có nguy cơ ghi đè ngẫu nhiên trong các component khác.

### #185. Ưu điểm chính của styled-components là gì?
**Mức độ:** `Mid-level`

Styled-components cho phép viết CSS trực tiếp trong các file JavaScript bằng template literals, giúp dễ dàng tạo các style động dựa trên props của component. Cách tiếp cận này loại bỏ việc ánh xạ thủ công giữa các class CSS và component, và đảm bảo chỉ các style từ các component được mount mới được chèn vào trang. Việc đặt style cùng với logic component cũng cải thiện khả năng bảo trì code.

### #186. Trong Next.js App Router, tại sao CSS toàn cục chỉ nên dành cho các style thực sự toàn cục?
**Mức độ:** `Mid-level`

Stylesheet toàn cục có thể được import từ bất kỳ layout, page hay component nào, nhưng Next.js dựa vào khả năng hỗ trợ stylesheet tích hợp sẵn của React và không gỡ bỏ chúng khi người dùng rời sang trang khác. Khi đó, các quy tắc dành cho một route có thể bị áp dụng ở route tiếp theo. Tài liệu khuyến nghị dùng CSS toàn cục cho các style cơ sở, còn Tailwind hoặc CSS Modules cho style của component.

### #187. Đặc điểm chính của Tailwind CSS là gì?
**Mức độ:** `Mid-level`

Tailwind CSS là một framework CSS utility-first cung cấp các class nguyên tử được định nghĩa trước để xây dựng giao diện trực tiếp trong markup. Mỗi class tương ứng với một thuộc tính CSS cụ thể, như 'p-4' cho padding hoặc 'text-center' cho căn chỉnh văn bản. Cách tiếp cận này tránh viết CSS tùy chỉnh và thúc đẩy tính nhất quán trực quan thông qua một hệ thống thiết kế tích hợp. Tailwind cũng tự động tối ưu hóa CSS cuối cùng bằng cách chỉ giữ lại các class được sử dụng.

### #188. Nhược điểm chính của inline styles trong React là gì?
**Mức độ:** `Mid-level`

Inline styles trong React không hỗ trợ pseudo-class, pseudo-element, media query hay animation CSS nâng cao, điều này hạn chế đáng kể khả năng tạo style. Ngoài ra, mỗi phần tử với inline styles tạo ra một đối tượng JavaScript mới trong mỗi lần render, có thể ảnh hưởng đến hiệu suất. Inline styles cũng khó bảo trì hơn và không được hưởng lợi từ các tối ưu hóa của trình duyệt như caching CSS. Chúng chủ yếu hữu ích cho các style động đơn giản dựa trên trạng thái component.

### #189. Làm thế nào để áp dụng style điều kiện với CSS Modules?
**Mức độ:** `Mid-level`

Để áp dụng style điều kiện với CSS Modules, kết hợp nhiều tên class bằng template literals, nối chuỗi, hoặc thư viện như classnames. Cách tiếp cận phổ biến nhất là xây dựng giá trị className một cách động dựa trên các điều kiện JavaScript. Các class cơ sở có thể được kết hợp với các class điều kiện bằng cách sử dụng toán tử ternary hoặc logic. Kỹ thuật này quản lý hiệu quả các trạng thái trực quan như hover, active, disabled hoặc bất kỳ trạng thái nghiệp vụ tùy chỉnh nào.

### #190. Ưu điểm của theming với styled-components là gì?
**Mức độ:** `Mid-level`

Styled-components cung cấp ThemeProvider cho phép tiêm một đối tượng theme có thể truy cập trong tất cả các styled component thông qua props. Điều này giúp tạo chế độ sáng và tối dễ dàng hơn nhiều, cũng như quản lý các biến thiết kế toàn cục như màu sắc, khoảng cách và kiểu chữ. Theme có thể được sửa đổi động trong runtime mà không cần tải lại trang, và tất cả các component tự động cập nhật. Cách tiếp cận này tập trung hóa cấu hình trực quan và đảm bảo tính nhất quán của thiết kế trong toàn bộ ứng dụng.

### #191. Làm thế nào để kết hợp Tailwind CSS với các style tùy chỉnh?
**Mức độ:** `Mid-level`

Giá trị tùy ý trong dấu ngoặc vuông tạo ra một tiện ích dùng một lần cho giá trị nằm ngoài theme, còn @apply kết hợp các tiện ích có sẵn bên trong các quy tắc CSS tự viết. Tailwind không có runtime và không đụng đến các tên class khác, nên nó cũng có thể cùng tồn tại với CSS Modules. Tùy chọn safelist trong cấu hình v3 không được hỗ trợ trong v4.

### #192. Sự khác biệt giữa CSS Modules và styled-components là gì?
**Mức độ:** `Mid-level`

CSS Modules sử dụng các file CSS tiêu chuẩn với scoping tên class tự động, trong khi styled-components là giải pháp CSS-in-JS định nghĩa style trực tiếp trong JavaScript. CSS Modules yêu cầu ánh xạ thủ công giữa các class và các phần tử, trong khi styled-components tạo ra các component React được tạo style trực tiếp. Styled-components cung cấp tích hợp tốt hơn với props và state của React, nhưng thêm JavaScript runtime. CSS Modules tạo ra CSS tĩnh có thể được tối ưu hóa bởi các công cụ build, điều này có thể cải thiện hiệu suất tải ban đầu.

### #193. Khi nào nên ưu tiên Tailwind CSS hơn styled-components?
**Mức độ:** `Mid-level`

Tailwind CSS phù hợp hơn cho các dự án yêu cầu phát triển nhanh với hệ thống thiết kế nhất quán, vì nó cung cấp các tiện ích sẵn sàng sử dụng giúp tăng tốc việc tạo mẫu. Nó đặc biệt phù hợp với các nhóm thích viết style trực tiếp trong markup mà không cần tạo các component được tạo style riêng. Tailwind cũng tạo ra CSS tĩnh được tối ưu hóa mà không có JavaScript runtime, giúp cải thiện hiệu suất. Tuy nhiên, styled-components vẫn phù hợp hơn cho các component phức tạp với nhiều logic style điều kiện dựa trên props.

### #194. Làm thế nào để xử lý animations với styled-components?
**Mức độ:** `Mid-level`

Styled-components cung cấp helper 'keyframes' cho phép định nghĩa các animation CSS theo cách lập trình trong JavaScript. Các animation này có thể được tái sử dụng trên nhiều styled component và được hưởng lợi từ scoping tự động để tránh xung đột tên. Keyframes cũng có thể có điều kiện dựa trên props của component, cho phép animations động. Cách tiếp cận này cung cấp sự đồng vị trí của animations với các component sử dụng chúng, từ đó cải thiện khả năng bảo trì và đọc code.

### #195. Vai trò của composition trong styled-components là gì?
**Mức độ:** `Mid-level`

Composition trong styled-components cho phép tạo các styled component mới bằng cách mở rộng các style của một component hiện có, từ đó thúc đẩy tái sử dụng code và kế thừa style. Kỹ thuật này sử dụng ký hiệu styled(Component) để áp dụng các style bổ sung hoặc ghi đè các thuộc tính nhất định của một component cơ sở. Composition tạo điều kiện tạo các biến thể component mà không cần sao chép code, ví dụ một nút chính và phụ chia sẻ cùng các style cơ sở. Cách tiếp cận này cải thiện khả năng bảo trì bằng cách tập trung hóa các style chung trong một component cha.

### #196. Làm thế nào để tối ưu hóa hiệu suất với CSS Modules?
**Mức độ:** `Mid-level`

CSS Modules được biên dịch thành CSS thuần lúc build, nên bundler có thể xuất ra các file tĩnh, đã được thu nhỏ và code-split để trình duyệt cache. Không có style nào được tạo bằng JavaScript trong quá trình render, khác với CSS-in-JS runtime. Đưa inline mọi quy tắc lúc runtime sẽ làm mất khả năng cache đó, còn trì hoãn các stylesheet sẽ gây ra flash of unstyled content.

### #197. Tại sao một class Tailwind được tạo bằng cách nội suy chuỗi, như bg-{color}-500, thường không tạo ra style nào?
**Mức độ:** `Mid-level`

Tailwind không thực thi code: nó đọc các file nguồn dưới dạng văn bản thuần và chỉ tạo CSS cho những tên class đầy đủ mà nó tìm thấy. Một tên được nội suy không bao giờ xuất hiện đầy đủ, nên không có quy tắc nào cho nó. Cách khắc phục là ánh xạ mỗi biến thể sang một chuỗi class hoàn chỉnh, ví dụ một object có các giá trị là bg-blue-600 hoặc bg-red-500.

### #198. Làm thế nào để xử lý server-side rendering với styled-components?
**Mức độ:** `Mid-level`

Styled-components tạo ra CSS trong khi các component render, nên ở phía server các quy tắc đó phải được thu thập và gửi kèm HTML, nếu không trang sẽ bị nháy ở trạng thái chưa có style cho đến khi hydration. ServerStyleSheet thu thập chúng; trong Next.js App Router, nó được dùng bên trong một style registry phía client, nơi chèn các style thông qua useServerInsertedHTML.

### #199. Trong Tailwind CSS v4, làm thế nào để thêm một màu thương hiệu tạo ra các tiện ích như bg-brand?
**Mức độ:** `Mid-level`

Trong v4, theme nằm trong CSS: các biến khai báo trong @theme tạo ra các tiện ích tương ứng và cũng được xuất ra dưới dạng biến CSS thông thường. Một biến trên :root vẫn chỉ là một biến thông thường, không có tiện ích nào. Cấu hình JavaScript vẫn được hỗ trợ để đảm bảo tương thích nhưng không còn được tự động phát hiện và phải được tải bằng @config.

### #200. createGlobalStyle làm gì trong styled-components?
**Mức độ:** `Mid-level`

Styled component thường được giới hạn phạm vi trong một class được sinh ra. createGlobalStyle loại bỏ việc giới hạn phạm vi đó: nó trả về một component chèn các quy tắc của mình ở phạm vi toàn cục khi được render, phù hợp cho reset và các style cơ sở. Nó không cô lập CSS của bên thứ ba và không thay đổi độ đặc hiệu của các class component.

### #201. Trong Next.js App Router, cách styling nào hoạt động trong Server Component mà không cần thêm 'use client'?
**Mức độ:** `Mid-level`

CSS Modules được chuyển thành các file CSS thuần trong quá trình build, nên Server Component chỉ tham chiếu đến các tên class được sinh ra và không gửi kèm code styling nào. Tài liệu Next.js liệt kê các thư viện CSS-in-JS runtime như styled-components và styled-jsx là được hỗ trợ trong Client Component, vì chúng tạo style bằng JavaScript trong khi render.
