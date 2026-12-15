# 04. React Hooks

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#68** (`Junior`) — Hàm nào cho phép khai báo một biến state trong component hàm của React?
- **#69** (`Junior`) — Cú pháp đúng để dùng useState với giá trị khởi tạo là 0 là gì?
- **#70** (`Junior`) — Khi nào callback của useEffect không có mảng phụ thuộc được thực thi?
- **#71** (`Junior`) — Làm thế nào để chạy useEffect chỉ khi component được mount?
- **#72** (`Junior`) — Hàm được trả về bởi useEffect dùng để làm gì?
- **#73** (`Junior`) — Hook nào cho phép truy cập giá trị của Context API mà không cần dùng Consumer?
- **#74** (`Junior`) — Hook nào cho phép lưu trữ một tham chiếu có thể thay đổi và tồn tại qua các lần render?
- **#75** (`Junior`) — Mục đích chính của useCallback là gì?
- **#76** (`Junior`) — Sự khác biệt giữa useMemo và useCallback là gì?
- **#77** (`Junior`) — Quy tắc cơ bản nào của hooks cấm gọi chúng một cách có điều kiện?
- **#78** (`Junior`) — Làm thế nào để cập nhật state dựa trên giá trị trước đó một cách đáng tin cậy?
- **#79** (`Junior`) — Custom hook là gì và nó phải tuân theo quy ước đặt tên nào?
- **#80** (`Junior`) — Khi nào nên dùng useRef thay vì useState để lưu trữ một giá trị?
- **#81** (`Junior`) — Điều gì xảy ra nếu một phụ thuộc bị thiếu trong mảng của useEffect?
- **#82** (`Junior`) — Làm thế nào để chia sẻ state giữa nhiều component mà không thông qua props?
- **#83** (`Junior`) — Trong trường hợp nào useMemo thực sự cải thiện hiệu năng?
- **#84** (`Junior`) — Làm thế nào để tạo một custom hook xử lý việc fetch dữ liệu với loading và error?
- **#85** (`Junior`) — Tại sao useCallback lại quan trọng khi truyền một hàm cho một component đã được ghi nhớ?
- **#86** (`Junior`) — Làm thế nào để dọn dẹp setInterval đúng cách trong useEffect?
- **#87** (`Junior`) — Cách tiếp cận đúng để khởi tạo useState với một giá trị tốn kém để tính toán là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #68. Hàm nào cho phép khai báo một biến state trong component hàm của React?
**Mức độ:** `Junior`

useState là hook cơ bản để quản lý state cục bộ trong các component hàm. Nó trả về một mảng chứa giá trị state hiện tại và một hàm để cập nhật nó. Khác với các component class sử dụng this.state, các component hàm sử dụng useState cho mỗi biến state độc lập.

### #69. Cú pháp đúng để dùng useState với giá trị khởi tạo là 0 là gì?
**Mức độ:** `Junior`

Cú pháp useState sử dụng cách giải cấu trúc mảng. Phần tử đầu tiên là giá trị state hiện tại, phần tử thứ hai là hàm setter để cập nhật nó. Quy ước đặt tên là thêm tiền tố 'set' vào setter, theo sau là tên biến viết hoa chữ cái đầu, ví dụ setCount cho biến count.

### #70. Khi nào callback của useEffect không có mảng phụ thuộc được thực thi?
**Mức độ:** `Junior`

Khi không có mảng phụ thuộc, useEffect chạy sau mỗi lần render của component, bao gồm lần render đầu tiên và tất cả các lần render lại sau đó. Điều này có thể gây ra vấn đề về hiệu năng vì mã chạy mỗi khi cập nhật. Để giới hạn số lần thực thi, hãy cung cấp một mảng phụ thuộc chỉ định những giá trị cần theo dõi.

### #71. Làm thế nào để chạy useEffect chỉ khi component được mount?
**Mức độ:** `Junior`

Bằng cách truyền một mảng rỗng làm đối số thứ hai cho useEffect, callback chỉ chạy một lần sau lần render đầu tiên, tương tự componentDidMount trong các component class. Mảng rỗng cho biết effect không phụ thuộc vào giá trị bên ngoài nào nên không cần chạy lại.

### #72. Hàm được trả về bởi useEffect dùng để làm gì?
**Mức độ:** `Junior`

Hàm được trả về bởi useEffect là hàm cleanup. Nó chạy trước khi component bị unmount và trước mỗi lần effect chạy lại nếu các phụ thuộc thay đổi. Nó cho phép dọn dẹp các tài nguyên như subscription, timer hoặc event listener để ngăn rò rỉ bộ nhớ.

### #73. Hook nào cho phép truy cập giá trị của Context API mà không cần dùng Consumer?
**Mức độ:** `Junior`

useContext cho phép tiêu thụ giá trị context trực tiếp trong một component hàm mà không cần mẫu Consumer với render props. Nó nhận context được tạo bởi createContext làm đối số và trả về giá trị context hiện tại do Provider gần nhất cung cấp.

### #74. Hook nào cho phép lưu trữ một tham chiếu có thể thay đổi và tồn tại qua các lần render?
**Mức độ:** `Junior`

useRef tạo ra một đối tượng với thuộc tính current tồn tại trong suốt vòng đời của component. Khác với useState, việc thay đổi ref.current không kích hoạt render lại. Nó được dùng để truy cập các phần tử DOM, lưu trữ các giá trị có thể thay đổi như timer, hoặc giữ tham chiếu đến giá trị state trước đó.

### #75. Mục đích chính của useCallback là gì?
**Mức độ:** `Junior`

useCallback ghi nhớ (memoize) một hàm để ngăn nó được tạo lại ở mỗi lần render. Điều này hữu ích cho việc tối ưu hiệu năng khi hàm được truyền làm prop cho một component con được bọc trong React.memo, hoặc dùng làm phụ thuộc của một hook khác. Không có useCallback, tham chiếu hàm mới sẽ gây ra các lần render lại không cần thiết.

### #76. Sự khác biệt giữa useMemo và useCallback là gì?
**Mức độ:** `Junior`

useMemo ghi nhớ kết quả của một hàm và trả về giá trị đã tính toán đó, trong khi useCallback ghi nhớ chính hàm đó. Trên thực tế, useCallback(fn, deps) tương đương với useMemo(() => fn, deps). useMemo được dùng cho các phép tính tốn kém, useCallback cho các hàm được truyền làm props cho các component đã được tối ưu.

### #77. Quy tắc cơ bản nào của hooks cấm gọi chúng một cách có điều kiện?
**Mức độ:** `Junior`

Hooks phải được gọi ở cấp cao nhất của component, không bao giờ bên trong điều kiện, vòng lặp hoặc hàm lồng nhau. React dựa vào thứ tự gọi hook để duy trì state giữa các lần render. Nếu một hook được gọi có điều kiện, thứ tự có thể thay đổi và React không còn liên kết đúng các giá trị state với hook.

### #78. Làm thế nào để cập nhật state dựa trên giá trị trước đó một cách đáng tin cậy?
**Mức độ:** `Junior`

Để cập nhật state dựa trên giá trị trước đó, hãy truyền một hàm cho setter thay vì truyền trực tiếp giá trị mới. Hàm này nhận giá trị trước đó làm đối số. Điều này đảm bảo việc cập nhật sử dụng giá trị mới nhất, ngay cả khi nhiều cập nhật được gộp (batch) trong cùng một chu kỳ render.

### #79. Custom hook là gì và nó phải tuân theo quy ước đặt tên nào?
**Mức độ:** `Junior`

Custom hook là một hàm JavaScript sử dụng các hook khác và cho phép tái sử dụng logic có trạng thái giữa các component. Theo quy ước, tên của nó phải bắt đầu bằng 'use' (như useAuth, useFetch). Quy ước này cho phép React và các công cụ linting tự động kiểm tra việc tuân thủ các quy tắc hook.

### #80. Khi nào nên dùng useRef thay vì useState để lưu trữ một giá trị?
**Mức độ:** `Junior`

useRef được ưu tiên khi việc thay đổi giá trị không nên kích hoạt render lại. Đây là trường hợp lưu trữ ID của timer, instance của thư viện bên thứ ba, hoặc các giá trị chỉ dùng trong callback. useState kích hoạt render lại ở mỗi lần cập nhật, điều này sẽ không cần thiết và tốn kém cho các trường hợp này.

### #81. Điều gì xảy ra nếu một phụ thuộc bị thiếu trong mảng của useEffect?
**Mức độ:** `Junior`

Nếu một phụ thuộc bị bỏ sót, effect sẽ dùng một giá trị cũ (stale closure). Effect sẽ không chạy lại khi giá trị đó thay đổi, gây ra các lỗi tinh vi khi callback sử dụng dữ liệu cũ. Plugin ESLint exhaustive-deps giúp phát hiện những thiếu sót này. Hãy thêm phụ thuộc hoặc tái cấu trúc mã.

### #82. Làm thế nào để chia sẻ state giữa nhiều component mà không thông qua props?
**Mức độ:** `Junior`

useContext kết hợp với một Provider cho phép chia sẻ state giữa nhiều component mà không cần prop drilling. Provider bao bọc các component cần truy cập giá trị, và mỗi component có thể dùng useContext để đọc giá trị đó. Đây là giải pháp gốc của React để tránh truyền props qua nhiều cấp.

### #83. Trong trường hợp nào useMemo thực sự cải thiện hiệu năng?
**Mức độ:** `Junior`

useMemo cải thiện hiệu năng cho các phép tính tốn kém mất thời gian ở mỗi lần render, như lọc danh sách lớn hoặc các phép biến đổi dữ liệu phức tạp. Đối với các thao tác đơn giản, chi phí phụ trội của việc ghi nhớ có thể cao hơn chính phép tính. Hãy đo lường trước khi tối ưu sớm.

### #84. Làm thế nào để tạo một custom hook xử lý việc fetch dữ liệu với loading và error?
**Mức độ:** `Junior`

Một custom hook fetch kết hợp nhiều hook: useState cho data, loading và error, cùng useEffect để kích hoạt việc fetch. Hook trả về một đối tượng với ba giá trị này. Cách tiếp cận này cho phép tái sử dụng logic fetch trên nhiều component mà không lặp lại mã quản lý trạng thái loading và error.

### #85. Tại sao useCallback lại quan trọng khi truyền một hàm cho một component đã được ghi nhớ?
**Mức độ:** `Junior`

Không có useCallback, một tham chiếu hàm mới được tạo ra ở mỗi lần render của component cha. Ngay cả khi component con dùng React.memo, nó vẫn nhận một prop khác nhau mỗi lần và render lại không cần thiết. useCallback duy trì cùng một tham chiếu miễn là các phụ thuộc không thay đổi, cho phép React.memo hoạt động hiệu quả.

### #86. Làm thế nào để dọn dẹp setInterval đúng cách trong useEffect?
**Mức độ:** `Junior`

setInterval phải được dọn dẹp bằng cách trả về một hàm cleanup gọi clearInterval với ID do setInterval trả về. Không có việc dọn dẹp này, interval tiếp tục chạy sau khi component bị unmount, gây rò rỉ bộ nhớ và lỗi nếu callback cố cập nhật state của một component đã bị unmount.

### #87. Cách tiếp cận đúng để khởi tạo useState với một giá trị tốn kém để tính toán là gì?
**Mức độ:** `Junior`

Để tránh tính toán lại một giá trị tốn kém ở mỗi lần render, hãy truyền một hàm khởi tạo cho useState thay vì truyền trực tiếp giá trị. Hàm này chỉ được thực thi một lần ở lần render đầu tiên. Ví dụ, useState(() => computeExpensiveValue()) thay vì useState(computeExpensiveValue()).
