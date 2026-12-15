# 02. Kiến thức cơ bản về React

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — JSX trong React là gì?
- **#27** (`Junior`) — Làm thế nào để chèn một biểu thức JavaScript vào JSX?
- **#28** (`Junior`) — Sự khác biệt chính giữa functional component và class component trong React là gì?
- **#29** (`Junior`) — Prop trong React là gì?
- **#30** (`Junior`) — State trong React là gì và nó khác props như thế nào?
- **#31** (`Junior`) — Làm thế nào để khai báo và cập nhật state trong một functional component?
- **#32** (`Junior`) — Tại sao không bao giờ nên thay đổi state trực tiếp trong React?
- **#33** (`Junior`) — Làm thế nào để xử lý sự kiện onClick trên một button trong React?
- **#34** (`Junior`) — Làm thế nào để truyền tham số cho một event handler trong React?
- **#35** (`Junior`) — Làm thế nào để thực hiện render có điều kiện trong React?
- **#36** (`Junior`) — Tại sao nên dùng key duy nhất khi render một list trong React?
- **#37** (`Junior`) — Tại sao không nên dùng index của array làm key cho một danh sách trong React?
- **#38** (`Junior`) — Làm thế nào để lặp qua một array để hiển thị danh sách các phần tử trong React?
- **#39** (`Junior`) — Vai trò của React.Fragment hoặc cú pháp <> </> là gì?
- **#40** (`Junior`) — Prop children trong React là gì?
- **#41** (`Junior`) — Làm thế nào để định nghĩa giá trị mặc định cho một prop trong React?
- **#42** (`Junior`) — Lifting state up (nâng state lên) trong React là gì?
- **#43** (`Junior`) — Sự khác biệt giữa controlled component và uncontrolled component trong React là gì?
- **#44** (`Junior`) — Làm thế nào để ngăn hành vi mặc định của một sự kiện trong React?
- **#45** (`Junior`) — Virtual DOM là gì và lợi ích chính của nó trong React là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #26. JSX trong React là gì?
**Mức độ:** `Junior`

JSX là một phần mở rộng cú pháp của JavaScript cho phép viết mã giống HTML trực tiếp bên trong JavaScript. Nó được transpile thành các lệnh gọi hàm React.createElement() bởi các công cụ như Babel. JSX làm cho mã dễ đọc hơn và giúp việc tạo UI dễ dàng hơn bằng cách kết hợp logic và rendering trong cùng một tệp.

### #27. Làm thế nào để chèn một biểu thức JavaScript vào JSX?
**Mức độ:** `Junior`

Các biểu thức JavaScript được chèn vào JSX bằng cách bao chúng trong dấu ngoặc nhọn đơn. Ví dụ, để hiển thị biến name, viết {name}. Cú pháp này cho phép chèn giá trị động, gọi hàm hoặc đánh giá biểu thức trực tiếp trong quá trình render component.

### #28. Sự khác biệt chính giữa functional component và class component trong React là gì?
**Mức độ:** `Junior`

Functional component là một hàm JavaScript đơn giản trả về JSX, trong khi class component kế thừa React.Component và sử dụng phương thức render(). Kể từ khi Hooks được giới thiệu trong React 16.8, functional component có thể xử lý state và side effect, khiến class component trở nên ít cần thiết hơn trong các dự án hiện đại.

### #29. Prop trong React là gì?
**Mức độ:** `Junior`

Props (thuộc tính) là dữ liệu được truyền từ component cha sang component con. Chúng ở chế độ chỉ đọc và cho phép tùy chỉnh hành vi hoặc giao diện của một component. Props tuân theo luồng dữ liệu một chiều từ cha xuống con, giúp code dễ dự đoán hơn và dễ debug hơn.

### #30. State trong React là gì và nó khác props như thế nào?
**Mức độ:** `Junior`

State là dữ liệu nội bộ của component có thể thay đổi theo thời gian, khác với props vốn chỉ đọc và đến từ parent. Khi state thay đổi, React tự động render lại component. State lý tưởng cho dữ liệu thay đổi theo tương tác của người dùng hoặc phản hồi từ API.

### #31. Làm thế nào để khai báo và cập nhật state trong một functional component?
**Mức độ:** `Junior`

Hook useState cho phép khai báo một biến state trong một functional component. Nó trả về một mảng gồm giá trị hiện tại và một hàm setter để thay đổi giá trị đó. Việc gọi setter sẽ kích hoạt quá trình re-render của component. Cú pháp destructuring thường được dùng để trích xuất hai phần tử này từ mảng được trả về.

### #32. Tại sao không bao giờ nên thay đổi state trực tiếp trong React?
**Mức độ:** `Junior`

Việc thay đổi state trực tiếp không kích hoạt re-render vì React không phát hiện được sự thay đổi. Bạn phải dùng setState hoặc setter của useState để React được thông báo về thay đổi và có thể cập nhật giao diện. Cách tiếp cận này cũng đảm bảo tính bất biến của state và cho phép React tối ưu hiệu năng thông qua việc so sánh tham chiếu.

### #33. Làm thế nào để xử lý sự kiện onClick trên một button trong React?
**Mức độ:** `Junior`

Trong React, các sự kiện sử dụng quy ước camelCase và nhận một function làm handler. Bạn truyền tham chiếu của function trực tiếp mà không có dấu ngoặc đơn, nếu không nó sẽ được thực thi ngay lập tức khi render. Để truyền tham số, bạn có thể dùng arrow function inline hoặc phương thức bind.

### #34. Làm thế nào để truyền tham số cho một event handler trong React?
**Mức độ:** `Junior`

Để truyền tham số cho một handler, bạn cần sử dụng một arrow function inline gọi handler với các tham số mong muốn. Kỹ thuật này ngăn hàm thực thi ngay lập tức trong khi vẫn cho phép truyền tham số. Một cách khác là sử dụng bind, nhưng cú pháp arrow function phổ biến hơn trong code React hiện đại.

### #35. Làm thế nào để thực hiện render có điều kiện trong React?
**Mức độ:** `Junior`

Render có điều kiện trong React có thể được thực hiện bằng ternary operator, operator && (đoản mạch) hoặc câu lệnh if/else trước return. Ternary operator lý tưởng để chọn giữa hai phần tử, trong khi && phù hợp để hiển thị hoặc ẩn một phần tử. Những kỹ thuật này cho phép điều chỉnh giao diện một cách động dựa trên trạng thái của ứng dụng.

### #36. Tại sao nên dùng key duy nhất khi render một list trong React?
**Mức độ:** `Junior`

Key cho phép React xác định duy nhất từng phần tử trong một list để tối ưu hóa quá trình reconciliation khi cập nhật. Nếu không có key ổn định, React phải re-render tất cả các phần tử của list. Một key duy nhất giúp React phát hiện hiệu quả việc thêm, xóa và sắp xếp lại các phần tử.

### #37. Tại sao không nên dùng index của array làm key cho một danh sách trong React?
**Mức độ:** `Junior`

Dùng index làm key gây ra vấn đề khi danh sách bị sắp xếp lại, lọc, hoặc các phần tử được thêm/xóa ở giữa. React liên kết state với vị trí thay vì phần tử thực tế, dẫn đến lỗi hiển thị và vấn đề về hiệu năng. Tốt hơn nên dùng một định danh duy nhất và ổn định như một ID cơ sở dữ liệu.

### #38. Làm thế nào để lặp qua một array để hiển thị danh sách các phần tử trong React?
**Mức độ:** `Junior`

Phương thức map() được sử dụng để chuyển đổi một array dữ liệu thành một array các phần tử JSX. Mỗi phần tử được trả về phải có một key prop duy nhất. Cách tiếp cận khai báo này cho phép tạo danh sách động từ dữ liệu, điều cốt lõi để hiển thị các tập hợp như người dùng, sản phẩm hoặc tin nhắn.

### #39. Vai trò của React.Fragment hoặc cú pháp <> </> là gì?
**Mức độ:** `Junior`

React.Fragment cho phép nhóm nhiều phần tử mà không thêm DOM node phụ. Cú pháp ngắn <></> là cách viết tắt cho React.Fragment. Kỹ thuật này hữu ích khi một component cần trả về nhiều phần tử liền kề mà không cần wrapper div không cần thiết, giúp DOM gọn gàng và tránh các vấn đề về styling.

### #40. Prop children trong React là gì?
**Mức độ:** `Junior`

Prop children chứa mọi thứ được truyền vào giữa thẻ mở và thẻ đóng của một component. Nó cho phép tạo các component chứa có thể tái sử dụng như layout, modal hoặc card. Kỹ thuật này thúc đẩy composition của component, một pattern cơ bản trong React để xây dựng các giao diện linh hoạt và dễ bảo trì.

### #41. Làm thế nào để định nghĩa giá trị mặc định cho một prop trong React?
**Mức độ:** `Junior`

Giá trị mặc định của props có thể được định nghĩa thông qua destructuring với phép gán mặc định trực tiếp trong các tham số của function. Một cách thay thế là sử dụng defaultProps trên component, nhưng cách tiếp cận này được coi là lỗi thời đối với các component dạng hàm. Destructuring dễ đọc hơn và phù hợp với các tiêu chuẩn ES6 hiện đại.

### #42. Lifting state up (nâng state lên) trong React là gì?
**Mức độ:** `Junior`

Lifting state up nghĩa là chuyển state lên một component parent chung khi nhiều component child cần truy cập hoặc thay đổi cùng một dữ liệu. Parent giữ state và truyền nó xuống các children qua props, kèm theo các hàm callback để cập nhật. Pattern này duy trì một single source of truth và giúp đồng bộ hóa dữ liệu dễ dàng hơn.

### #43. Sự khác biệt giữa controlled component và uncontrolled component trong React là gì?
**Mức độ:** `Junior`

Controlled component có value được quản lý bởi state của React thông qua props value và onChange, mang lại quyền kiểm soát hoàn toàn đối với dữ liệu form. Uncontrolled component sử dụng DOM làm nguồn dữ liệu đáng tin cậy, được truy cập thông qua ref. Controlled component được ưu tiên vì cho phép xác thực theo thời gian thực và khả năng dự đoán tốt hơn.

### #44. Làm thế nào để ngăn hành vi mặc định của một sự kiện trong React?
**Mức độ:** `Junior`

Để ngăn hành vi mặc định của một sự kiện trong React, bạn cần gọi event.preventDefault() trong handler. Phương thức này hoạt động với SyntheticEvents của React giống như với các sự kiện DOM gốc. Một trường hợp sử dụng phổ biến là ngăn việc gửi mặc định của một form để xử lý việc gửi thủ công.

### #45. Virtual DOM là gì và lợi ích chính của nó trong React là gì?
**Mức độ:** `Junior`

Virtual DOM là một biểu diễn nhẹ trong bộ nhớ của DOM thật. Khi state thay đổi, React tạo một Virtual DOM mới, so sánh nó với cái trước đó thông qua một diffing algorithm, rồi chỉ áp dụng những thay đổi cần thiết lên DOM thật. Cách tiếp cận này giảm thiểu các thao tác DOM tốn kém và cải thiện hiệu năng đáng kể.
