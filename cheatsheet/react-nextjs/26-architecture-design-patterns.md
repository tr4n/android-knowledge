# 26. Architecture & Design Patterns

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#515** (`Senior`) — Trong một dự án Next.js App Router, làm thế nào để đảm bảo một module repository đọc secret không bao giờ bị import bởi Client Component?
- **#516** (`Senior`) — Trong kiến trúc feature-based, quy tắc import nào giữ các feature tách rời tốt nhất khi codebase lớn dần?
- **#517** (`Senior`) — Nguyên tắc cơ bản của Clean Architecture là gì?
- **#518** (`Senior`) — Một nhóm mặc định tách mọi component thành container, custom hook và view. Khi nào việc tách theo SRP này không còn đem lại lợi ích?
- **#519** (`Senior`) — Bạn inject một API client qua Context. Làm thế nào để tránh re-render mọi consumer mỗi khi component provider re-render?
- **#520** (`Senior`) — Sự khác biệt giữa molecule và organism trong Atomic Design là gì?
- **#521** (`Senior`) — Lợi thế chính của kiến trúc feature-based cho các nhóm lớn là gì?
- **#522** (`Senior`) — Trong kiến trúc feature-based, làm thế nào để tổ chức các component được chia sẻ giữa nhiều feature?
- **#523** (`Senior`) — Làm thế nào để áp dụng nguyên tắc Open/Closed trong React?
- **#524** (`Senior`) — Trong Clean Architecture, vai trò của Adapter pattern là gì?
- **#525** (`Senior`) — Lợi ích chính của việc sử dụng dependency injection cho các API service là gì?
- **#526** (`Senior`) — Nguyên tắc 'Dependency Inversion' có nghĩa gì khi áp dụng cho React?
- **#527** (`Senior`) — Trade-off chính của Atomic Design là gì?
- **#528** (`Senior`) — Làm thế nào để áp dụng nguyên tắc Interface Segregation vào props của React component?
- **#529** (`Senior`) — Trong Clean Architecture, tại sao phải tách logic nghiệp vụ khỏi UI?
- **#530** (`Senior`) — Trong kiến trúc feature-based, unit test và component test nên đặt ở đâu để phù hợp nhất với mục tiêu tự chủ của feature?
- **#531** (`Senior`) — Làm thế nào để xử lý các phụ thuộc vòng tròn giữa các feature trong kiến trúc feature-based?
- **#532** (`Senior`) — Pattern nào để sử dụng để xử lý side effects trong Clean Architecture?
- **#533** (`Senior`) — Làm thế nào để áp dụng nguyên tắc Liskov Substitution vào React component?
- **#534** (`Senior`) — Một ứng dụng React feature-based giờ đã có hàng trăm feature. Thay đổi nào giúp giữ nó dễ quản lý nhất?
- **#535** (`Senior`) — Làm thế nào để kết hợp hiệu quả Atomic Design và Clean Architecture trong dự án React?
- **#536** (`Senior`) — Cách tiếp cận tốt nhất để xử lý cross-cutting concerns trong kiến trúc feature-based là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #515. Trong một dự án Next.js App Router, làm thế nào để đảm bảo một module repository đọc secret không bao giờ bị import bởi Client Component?
**Mức độ:** `Senior`

Import server-only biến một lần import nhầm từ client thành lỗi build. 'use server' làm điều ngược lại với mong muốn: nó công khai các export dưới dạng Server Function mà client có thể gọi. Hậu tố .server không phải là quy ước của Next.js, còn các biến môi trường không có tiền tố chỉ bị làm rỗng, chứ không bị chặn.

### #516. Trong kiến trúc feature-based, quy tắc import nào giữ các feature tách rời tốt nhất khi codebase lớn dần?
**Mức độ:** `Senior`

Chỉ cho phép feature phụ thuộc vào code shared giúp đồ thị phụ thuộc đi theo một chiều: một feature có thể thay đổi hoặc bị xóa mà không làm hỏng các feature cùng cấp. Khi hai feature phải phối hợp với nhau, một route hoặc một component ở cấp app sẽ kết hợp chúng, nhờ vậy sự phụ thuộc nằm ở một chỗ dễ thấy.

### #517. Nguyên tắc cơ bản của Clean Architecture là gì?
**Mức độ:** `Senior`

Clean Architecture dựa trên Dependency Rule: các dependency phải luôn trỏ vào trong, từ các lớp ngoài (UI, cơ sở hạ tầng) đến các lớp trong (domain, business logic). Domain nghiệp vụ không nên bao giờ phụ thuộc vào UI hoặc framework. Sự phân tách này cho phép kiểm thử logic nghiệp vụ độc lập, thay đổi framework mà không cần viết lại code nghiệp vụ, và duy trì kiến trúc tách rời và có khả năng mở rộng.

### #518. Một nhóm mặc định tách mọi component thành container, custom hook và view. Khi nào việc tách theo SRP này không còn đem lại lợi ích?
**Mức độ:** `Senior`

SRP nói về lý do để thay đổi, không phải về việc đếm số tầng. Nếu container, hook và view luôn được sửa trong cùng một commit, chúng có chung một lý do để thay đổi, và việc tách chúng chỉ thêm file và props phải lần theo. Hãy tách khi các phần phát triển vì những lý do khác nhau hoặc được tái sử dụng riêng rẽ.

### #519. Bạn inject một API client qua Context. Làm thế nào để tránh re-render mọi consumer mỗi khi component provider re-render?
**Mức độ:** `Senior`

React so sánh context value bằng Object.is và re-render mọi component đọc nó khi giá trị thay đổi. Một object được tạo inline là object mới ở mỗi lần render, nên tất cả consumer đều cập nhật. Một client được tạo một lần (ở module scope, trong initializer của useState hoặc bằng useMemo) giữ nguyên identity. React.memo không chặn được cập nhật từ context.

### #520. Sự khác biệt giữa molecule và organism trong Atomic Design là gì?
**Mức độ:** `Senior`

Molecule là một nhóm nhỏ các atom hoạt động như một đơn vị, như trường tìm kiếm gồm một input và một nút. Organism kết hợp molecules và atoms thành một phần riêng biệt của giao diện, như header của trang web với logo, điều hướng và tìm kiếm. Sự khác biệt nằm ở cách kết hợp và phạm vi, không phải ở hooks, state hay việc thuộc về feature nào.

### #521. Lợi thế chính của kiến trúc feature-based cho các nhóm lớn là gì?
**Mức độ:** `Senior`

Gom component, hooks, test và type của một feature vào một thư mục giúp phần lớn thay đổi chỉ nằm trong thư mục đó. Các nhóm phụ trách những feature khác nhau sẽ chạm vào các file khác nhau, nên họ làm việc song song với ít xung đột merge hơn và việc review cũng tập trung hơn. Các thư mục dùng chung vẫn cần phối hợp.

### #522. Trong kiến trúc feature-based, làm thế nào để tổ chức các component được chia sẻ giữa nhiều feature?
**Mức độ:** `Senior`

Các component được chia sẻ giữa các feature nên được trích xuất vào một thư mục chung, thường được đặt tên là shared, common hoặc lib, nằm ở cùng cấp với các thư mục feature. Các component chia sẻ này phải vẫn là chung chung và không có logic nghiệp vụ cụ thể. Nếu một component bắt đầu tích lũy quá nhiều logic đặc trưng cho một số feature, đó là dấu hiệu cho thấy cần phải cấu trúc lại hoặc tạo các biến thể chuyên biệt trong mỗi feature.

### #523. Làm thế nào để áp dụng nguyên tắc Open/Closed trong React?
**Mức độ:** `Senior`

Nguyên tắc Open/Closed quy định rằng các component nên mở để mở rộng nhưng đóng với sửa đổi. Trong React, điều này được dịch thành sử dụng composition thay vì kế thừa. Ví dụ, sử dụng children hoặc render props để cho phép mở rộng hành vi mà không sửa đổi code hiện có. Một component Button chấp nhận children và props tùy chỉnh cho phép thêm tính năng mà không cần chạm vào triển khai của nó.

### #524. Trong Clean Architecture, vai trò của Adapter pattern là gì?
**Mức độ:** `Senior`

Adapter pattern phục vụ để chuyển đổi dữ liệu bên ngoài (API, cơ sở dữ liệu) sang định dạng mà domain nghiệp vụ mong đợi. Ví dụ, một adapter chuyển đổi phản hồi REST API thành các thực thể nghiệp vụ có thể sử dụng được bởi ứng dụng. Điều này cho phép domain vẫn độc lập với các chi tiết triển khai bên ngoài. Nếu API thay đổi định dạng, chỉ adapter cần được sửa đổi, không phải logic nghiệp vụ sử dụng dữ liệu này.

### #525. Lợi ích chính của việc sử dụng dependency injection cho các API service là gì?
**Mức độ:** `Senior`

Dependency injection cho các API service giúp đơn giản hóa rất nhiều việc unit testing. Bằng cách inject service qua props hoặc Context, việc thay thế nó bằng mock trong quá trình test trở nên đơn giản, mà không cần sửa đổi code của component. Điều này cho phép test component trong sự cô lập mà không cần thực hiện các API call thật. Cách tiếp cận này cũng cải thiện tính linh hoạt: thay đổi API provider (ví dụ từ REST sang GraphQL) chỉ cần sửa đổi injection, không phải tất cả các component.

### #526. Nguyên tắc 'Dependency Inversion' có nghĩa gì khi áp dụng cho React?
**Mức độ:** `Senior`

Nguyên tắc Dependency Inversion quy định rằng các module cấp cao không nên phụ thuộc vào các module cấp thấp, mà cả hai đều nên phụ thuộc vào các trừu tượng. Trong React, điều này có nghĩa là một component không nên trực tiếp import một triển khai service cụ thể, mà nhận một interface hoặc hợp đồng qua props/Context. Ví dụ, một component phụ thuộc vào interface IUserService, không phải lớp cụ thể HttpUserService. Điều này cho phép thay đổi triển khai mà không sửa đổi component.

### #527. Trade-off chính của Atomic Design là gì?
**Mức độ:** `Senior`

Atomic Design mang lại cấu trúc rất có tổ chức và từ vựng chung, nhưng với chi phí là sự phức tạp tăng lên, đặc biệt là ban đầu. Việc phân loại các component giữa atoms, molecules và organisms không phải lúc nào cũng rõ ràng và có thể tạo ra tranh luận trong nhóm. Đối với các dự án nhỏ, phương pháp này có thể quá mức (over-engineering). Nó thực sự tỏa sáng trong các design system doanh nghiệp và ứng dụng lớn nơi tính nhất quán và khả năng mở rộng là quan trọng.

### #528. Làm thế nào để áp dụng nguyên tắc Interface Segregation vào props của React component?
**Mức độ:** `Senior`

Nguyên tắc Interface Segregation quy định rằng không có code nào nên phụ thuộc vào các phương thức mà nó không sử dụng. Trong React, điều này có nghĩa là một component không nên nhận nhiều props hơn mức cần thiết. Ví dụ, thay vì truyền một đối tượng user đầy đủ với 20 thuộc tính cho một component chỉ hiển thị tên, chỉ truyền prop userName. Điều này giảm sự ghép nối, tạo điều kiện kiểm thử và làm cho component có thể tái sử dụng và dễ hiểu hơn.

### #529. Trong Clean Architecture, tại sao phải tách logic nghiệp vụ khỏi UI?
**Mức độ:** `Senior`

Tách logic nghiệp vụ khỏi UI cho phép kiểm thử logic nghiệp vụ độc lập với các component React, mà không cần mô phỏng DOM hoặc tương tác người dùng. Logic nghiệp vụ trở nên có thể tái sử dụng trong các ngữ cảnh khác nhau (web, mobile, API). Nó có thể phát triển độc lập với UI: thay đổi UI framework (ví dụ từ React sang Vue) không cần phải viết lại logic nghiệp vụ. Sự phân tách này cũng cải thiện khả năng đọc bằng cách tập trung mỗi lớp vào trách nhiệm của nó.

### #530. Trong kiến trúc feature-based, unit test và component test nên đặt ở đâu để phù hợp nhất với mục tiêu tự chủ của feature?
**Mức độ:** `Senior`

Đặt unit test của một component ngay cạnh nó giúp có thể di chuyển, thay đổi hoặc xóa một feature như một thư mục duy nhất, và dễ phát hiện chỗ thiếu test. Test end-to-end thì khác: chúng đi xuyên qua nhiều feature và thường nằm trong thư mục riêng, đó là lý do câu hỏi nhắm vào unit test và component test.

### #531. Làm thế nào để xử lý các phụ thuộc vòng tròn giữa các feature trong kiến trúc feature-based?
**Mức độ:** `Senior`

Các phụ thuộc vòng tròn giữa các feature là một anti-pattern thường chỉ ra vấn đề với cách phân chia. Nếu hai feature phụ thuộc lẫn nhau, logic chung nên được trích xuất vào một module chung (shared/common) hoặc xem xét lại cách phân chia trách nhiệm. Một cách tiếp cận khác là sử dụng event-driven architecture: các feature giao tiếp thông qua các event thay vì import trực tiếp. Điều này duy trì sự tách rời và tránh các chu kỳ phụ thuộc.

### #532. Pattern nào để sử dụng để xử lý side effects trong Clean Architecture?
**Mức độ:** `Senior`

Trong Clean Architecture, các side effect (API call, localStorage access, v.v.) phải được cô lập trong lớp infrastructure thông qua repository hoặc service. Domain nghiệp vụ thao tác với các trừu tượng (interface) của các service này. Use case điều phối logic nghiệp vụ và gọi repository để lưu trữ dữ liệu. Sự phân tách này cho phép kiểm thử logic nghiệp vụ với mock, thay đổi triển khai dễ dàng (thay thế REST API bằng GraphQL) và giữ domain thuần khiết và không có side effect.

### #533. Làm thế nào để áp dụng nguyên tắc Liskov Substitution vào React component?
**Mức độ:** `Senior`

Liskov Substitution nói về kiểu, không phải về vị trí cha con trong cây component. Nếu PrimaryButton và IconButton đều tuyên bố thỏa mãn ButtonProps, mọi đoạn code mong đợi một component ButtonProps phải hoạt động được với cả hai, không có props nào bị bỏ qua hay side effect bất ngờ.

### #534. Một ứng dụng React feature-based giờ đã có hàng trăm feature. Thay đổi nào giúp giữ nó dễ quản lý nhất?
**Mức độ:** `Senior`

Một cấp domain (billing, catalog, accounts) thêm một tầng nhóm mà không phải từ bỏ sự cô lập của feature, và một entry point công khai nhỏ cho mỗi domain hoặc feature sẽ che giấu phần nội bộ khỏi các nhóm khác. Hãy giữ các entry point này thật hẹp để code khác không thể truy cập vào chi tiết triển khai.

### #535. Làm thế nào để kết hợp hiệu quả Atomic Design và Clean Architecture trong dự án React?
**Mức độ:** `Senior`

Kết hợp Atomic Design và Clean Architecture bao gồm việc sử dụng Atomic Design cho lớp presentation (UI) và Clean Architecture cho logic nghiệp vụ và dữ liệu. Atoms, molecules và organisms sống trong lớp UI, trong khi use cases, entities và repositories nằm trong các lớp domain và data. Organisms có thể sử dụng use cases thông qua dependency injection. Sự kết hợp này mang lại cấu trúc rõ ràng cho cả component trực quan và logic nghiệp vụ, nhưng yêu cầu kỷ luật nhóm để duy trì sự phân tách trách nhiệm.

### #536. Cách tiếp cận tốt nhất để xử lý cross-cutting concerns trong kiến trúc feature-based là gì?
**Mức độ:** `Senior`

Cross-cutting concerns (xác thực, logging, quốc tế hóa, xử lý lỗi) phải được trích xuất vào các module chuyên dụng ở cùng cấp với features, thường là trong thư mục core hoặc shared. Sử dụng Context API, Higher-Order Components hoặc custom hooks để inject các chức năng cross-cutting này vào features. Cách tiếp cận này tránh sự trùng lặp trong khi duy trì sự cô lập feature. Cross-cutting concerns trở thành các dịch vụ tập trung mà features tiêu thụ qua các trừu tượng được định nghĩa rõ ràng.
