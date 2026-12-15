# 02. Nền tảng React

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — JSX trong React là gì?
- **#27** (`Junior`) — Cú pháp nào đúng để sử dụng biểu thức JavaScript trong JSX?
- **#28** (`Junior`) — Sự khác biệt chính giữa className trong JSX và class trong HTML là gì?
- **#29** (`Junior`) — Làm thế nào để viết chú thích giữa các phần tử JSX?
- **#30** (`Junior`) — Functional component trong React là gì?
- **#31** (`Junior`) — Quy tắc đặt tên nào nên được tuân theo cho các component React?
- **#32** (`Junior`) — Làm thế nào để một component trả về nhiều phần tử cùng cấp mà không thêm một DOM node thừa?
- **#33** (`Junior`) — Props trong một component React là gì?
- **#34** (`Junior`) — Làm thế nào để truy cập props trong một component hàm?
- **#35** (`Junior`) — Prop đặc biệt children trong React là gì?
- **#36** (`Junior`) — State trong một component React là gì?
- **#37** (`Junior`) — Làm thế nào để khai báo một biến state với Hook useState?
- **#38** (`Junior`) — Tại sao không bao giờ nên thay đổi trực tiếp state?
- **#39** (`Junior`) — Làm thế nào để gắn một event handler vào một phần tử trong React?
- **#40** (`Junior`) — Sự khác biệt giữa onClick={handleClick} và onClick={handleClick()} là gì?
- **#41** (`Junior`) — Làm thế nào để ngăn chặn hành vi mặc định của một sự kiện trong React?
- **#42** (`Junior`) — Sử dụng cú pháp nào để hiển thị có điều kiện một phần tử trong JSX?
- **#43** (`Junior`) — Làm thế nào để hiển thị một phần tử khác dựa trên điều kiện trong JSX?
- **#44** (`Junior`) — Làm thế nào để hiển thị một danh sách các phần tử trong React?
- **#45** (`Junior`) — Tại sao React yêu cầu prop key khi render danh sách?

---

## Câu hỏi & Câu trả lời nhanh

### #26. JSX trong React là gì?
**Mức độ:** `Junior`

JSX là một phần mở rộng cú pháp của JavaScript cho phép viết markup giống HTML bên trong mã JavaScript. Nó không phải là một ngôn ngữ riêng hay một công cụ build: một trình biên dịch như Babel hoặc TypeScript sẽ chuyển nó thành các lệnh gọi hàm jsx từ react/jsx-runtime, vì vậy mọi biểu thức JSX cuối cùng đều trở thành một giá trị JavaScript thông thường.

### #27. Cú pháp nào đúng để sử dụng biểu thức JavaScript trong JSX?
**Mức độ:** `Junior`

Dấu ngoặc nhọn đơn cho phép tích hợp bất kỳ biểu thức JavaScript hợp lệ nào vào JSX, chẳng hạn như biến, hàm hoặc phép tính. Cú pháp này tạo ra ranh giới rõ ràng giữa markup JSX và mã JavaScript động. Dấu ngoặc nhọn đôi được dùng cho các đối tượng style inline, dấu ngoặc tròn để nhóm JSX nhiều dòng và dấu ngoặc vuông cho mảng JavaScript.

### #28. Sự khác biệt chính giữa className trong JSX và class trong HTML là gì?
**Mức độ:** `Junior`

JSX sử dụng className thay vì class vì class là từ khóa dành riêng trong JavaScript để khai báo các lớp ES6. Vì JSX được chuyển đổi thành JavaScript, sử dụng class sẽ tạo ra xung đột cú pháp. Tương tự, for trở thành htmlFor và các sự kiện sử dụng camelCase. Quy ước này cho phép JSX vẫn là JavaScript hợp lệ trong khi cung cấp cú pháp tương tự HTML.

### #29. Làm thế nào để viết chú thích giữa các phần tử JSX?
**Mức độ:** `Junior`

Giữa các thẻ JSX, dấu ngoặc nhọn là cách để chuyển từ markup sang JavaScript, vì vậy chú thích phải là một chú thích khối của JavaScript được bọc trong dấu ngoặc nhọn. Bên ngoài dấu ngoặc nhọn, nội dung giữa các thẻ được phân tích như JSX chứ không phải JavaScript, nên cả cú pháp chú thích HTML lẫn các ký hiệu chú thích JavaScript đứng trần đều không có tác dụng chú thích ở đó.

### #30. Functional component trong React là gì?
**Mức độ:** `Junior`

Functional component là một hàm JavaScript trả về JSX để mô tả những gì cần hiển thị trên màn hình. Kể từ khi Hooks được giới thiệu trong React 16.8, functional components có thể quản lý state và side effects, khiến class components trở nên lỗi thời phần lớn. Chúng ngắn gọn hơn, dễ kiểm thử và dễ hiểu hơn, và là cách được khuyến nghị để tạo components trong React hiện đại.

### #31. Quy tắc đặt tên nào nên được tuân theo cho các component React?
**Mức độ:** `Junior`

Các component React phải luôn bắt đầu bằng chữ cái viết hoa theo PascalCase để phân biệt với các phần tử HTML gốc viết thường. React sử dụng quy tắc này để phân biệt các component tùy chỉnh với các thẻ HTML tiêu chuẩn trong quá trình biên dịch JSX. Một component được đặt tên bằng chữ thường sẽ bị hiểu là thẻ HTML và gây ra lỗi. camelCase được dành cho biến và hàm tiện ích.

### #32. Làm thế nào để một component trả về nhiều phần tử cùng cấp mà không thêm một DOM node thừa?
**Mức độ:** `Junior`

Fragment nhóm các phần tử con mà không tạo ra bất kỳ phần tử DOM nào, nhờ đó layout và các CSS selector được giữ nguyên. Không thể trả về nguyên các thẻ liền kề nhau vì một hàm chỉ trả về một giá trị duy nhất. Một div bao ngoài vẫn hoạt động nhưng thêm một node thật vào trang, còn React.Children.only sẽ ném lỗi ngay khi nhận nhiều hơn một phần tử con.

### #33. Props trong một component React là gì?
**Mức độ:** `Junior`

Props là các đối số được truyền vào component dưới dạng thuộc tính, tương tự như tham số hàm. Chúng cho phép truyền dữ liệu từ component cha sang các component con theo hướng một chiều. Props là chỉ đọc và không bao giờ được sửa đổi trực tiếp bởi component nhận chúng. Tính bất biến này đảm bảo luồng dữ liệu có thể dự đoán được và giúp việc gỡ lỗi dễ dàng hơn.

### #34. Làm thế nào để truy cập props trong một component hàm?
**Mức độ:** `Junior`

Trong một component hàm, props được nhận như tham số đầu tiên của hàm và có thể truy cập thông qua props.tenProp. Cũng phổ biến khi sử dụng destructuring của JavaScript để trích xuất trực tiếp các props cần thiết trong chữ ký hàm. Destructuring giúp code dễ đọc hơn và cho phép nhìn thấy ngay lập tức props nào đang được sử dụng. Props luôn là một đối tượng duy nhất, không bao giờ là nhiều tham số.

### #35. Prop đặc biệt children trong React là gì?
**Mức độ:** `Junior`

Prop children tự động chứa nội dung được đặt giữa thẻ mở và thẻ đóng của một component khi sử dụng nó. Prop này cho phép tạo các component wrapper hoặc container bao bọc các phần tử khác, như layout hoặc modal. Children có thể là JSX, văn bản, mảng các phần tử, hoặc thậm chí là một hàm. Đây là một pattern cơ bản để tạo các component có thể tái sử dụng và kết hợp.

### #36. State trong một component React là gì?
**Mức độ:** `Junior`

State đại diện cho dữ liệu nội bộ của một component có thể thay đổi theo thời gian để phản hồi các tương tác của người dùng hoặc các sự kiện khác. Không giống như props đến từ bên ngoài và không thể thay đổi, state được quản lý cục bộ bởi chính component đó. Việc thay đổi state sẽ tự động kích hoạt một lần render mới của component với các giá trị cập nhật, cho phép tạo ra các giao diện phản ứng và động.

### #37. Làm thế nào để khai báo một biến state với Hook useState?
**Mức độ:** `Junior`

Hook useState trả về một mảng gồm hai phần tử: giá trị state hiện tại và một hàm để cập nhật nó. Cú pháp destructuring mảng cho phép trích xuất hai phần tử này với tên tùy chỉnh. Theo quy ước, hàm cập nhật được đặt tiền tố là set theo sau bởi tên biến. Giá trị ban đầu của state phải được truyền làm đối số cho useState. Cú pháp này ngắn gọn và cho phép tạo nhiều state độc lập một cách dễ dàng.

### #38. Tại sao không bao giờ nên thay đổi trực tiếp state?
**Mức độ:** `Junior`

Thay đổi trực tiếp state không kích hoạt việc render lại component, vì React không thể phát hiện sự thay đổi. Hàm setter được trả về bởi useState phải luôn được sử dụng để React được thông báo về sự thay đổi và có thể cập nhật giao diện. Ngoài ra, các thay đổi trực tiếp vi phạm nguyên tắc immutability của React, có thể gây ra các bug khó debug và ngăn cản một số tối ưu hóa hiệu suất.

### #39. Làm thế nào để gắn một event handler vào một phần tử trong React?
**Mức độ:** `Junior`

Các event trong React sử dụng cú pháp camelCase với tiền tố on, và nhận một hàm làm giá trị thay vì một chuỗi. Ví dụ onClick, onChange hoặc onSubmit. Hàm phải được truyền theo tham chiếu mà không có dấu ngoặc đơn, nếu không nó sẽ được thực thi ngay lập tức khi render. React sử dụng hệ thống synthetic event giúp chuẩn hóa hành vi giữa các trình duyệt và cung cấp hiệu suất tốt hơn thông qua event delegation.

### #40. Sự khác biệt giữa onClick={handleClick} và onClick={handleClick()} là gì?
**Mức độ:** `Junior`

Cú pháp đầu tiên truyền một tham chiếu đến hàm sẽ được gọi khi nhấp chuột, trong khi cú pháp thứ hai thực thi hàm ngay lập tức tại thời điểm render và gán kết quả của nó cho onClick. Điều này thường gây ra hành vi không mong muốn, với hàm được thực thi ở mỗi lần render mà không cần nhấp chuột. Để truyền đối số cho một handler, hãy sử dụng arrow function: onClick={() => handleClick(arg)} hoặc tạo một hàm wrapper.

### #41. Làm thế nào để ngăn chặn hành vi mặc định của một sự kiện trong React?
**Mức độ:** `Junior`

React truyền vào một synthetic event có phương thức preventDefault() để hủy hành vi mặc định của trình duyệt, chẳng hạn như gửi form hoặc theo một liên kết. Trả về false từ handler không ngăn chặn được gì trong React. stopPropagation() chỉ dừng việc lan truyền (bubbling) lên các phần tử cha, còn các prop capture như onSubmitCapture chỉ thay đổi thời điểm handler được chạy.

### #42. Sử dụng cú pháp nào để hiển thị có điều kiện một phần tử trong JSX?
**Mức độ:** `Junior`

Với &&, JavaScript chỉ trả về toán hạng bên phải khi toán hạng bên trái là truthy, nên phần tử chỉ được hiển thị khi điều kiện đúng. Câu lệnh if không phải là một biểu thức nên không thể đặt bên trong dấu ngoặc nhọn của JSX, một biểu thức điều kiện thiếu nhánh else là lỗi cú pháp, còn ?? chỉ trả về phần tử khi điều kiện là null hoặc undefined. Cẩn thận với 0: nó sẽ được hiển thị thành văn bản.

### #43. Làm thế nào để hiển thị một phần tử khác dựa trên điều kiện trong JSX?
**Mức độ:** `Junior`

Toán tử ternary cho phép chọn giữa hai phương án dựa trên điều kiện trong một biểu thức ngắn gọn. Cú pháp là condition ? phầnTửNếuĐúng : phầnTửNếuSai. Nó lý tưởng cho conditional render với hai nhánh. Đối với nhiều điều kiện, tốt hơn nên sử dụng ternary lồng nhau hoặc if/else bên ngoài JSX để dễ đọc hơn. Toán tử && chỉ phù hợp để hiển thị hoặc ẩn, không phải để chọn giữa hai phần tử.

### #44. Làm thế nào để hiển thị một danh sách các phần tử trong React?
**Mức độ:** `Junior`

Phương thức map() chuyển mỗi mục của mảng thành một phần tử JSX và trả về một mảng mới, được React render thành các phần tử con. forEach trả về undefined nên sẽ không có gì được render, còn vòng lặp for là một câu lệnh chứ không phải biểu thức, nên không thể đặt bên trong dấu ngoặc nhọn của JSX và phải tạo trước một mảng trong một biến.

### #45. Tại sao React yêu cầu prop key khi render danh sách?
**Mức độ:** `Junior`

Prop key cho phép React xác định duy nhất từng phần tử của danh sách để tối ưu hóa các cập nhật DOM. Khi danh sách thay đổi, React sử dụng keys để xác định phần tử nào đã được thêm, xóa hoặc sắp xếp lại mà không cần tạo lại toàn bộ danh sách. Không có key hoặc sử dụng index làm keys, React có thể nhầm lẫn các phần tử trong quá trình sắp xếp lại, gây ra các lỗi state hoặc hiệu suất khó phát hiện. Keys phải ổn định và duy nhất trong danh sách.
