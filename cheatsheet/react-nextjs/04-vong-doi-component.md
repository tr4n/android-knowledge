# 04. Vòng đời component

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#68** (`Junior`) — Mounting trong React component là gì?
- **#69** (`Junior`) — Unmounting trong React component là gì?
- **#70** (`Junior`) — Hàm được truyền vào useEffect mặc định chạy khi nào?
- **#71** (`Junior`) — Mảng phụ thuộc trong useEffect dùng để làm gì?
- **#72** (`Junior`) — Việc truyền mảng rỗng [] làm dependencies cho useEffect có nghĩa là gì?
- **#73** (`Junior`) — Hàm cleanup trong useEffect là gì?
- **#74** (`Junior`) — Khi nào nên đưa một biến vào mảng dependencies của useEffect?
- **#75** (`Junior`) — Tại sao không thể truyền trực tiếp một hàm async làm callback của useEffect?
- **#76** (`Junior`) — Tại sao cần dọn dẹp timer trong hàm cleanup của useEffect?
- **#77** (`Junior`) — Trong môi trường development với Strict Mode, tại sao effect có mảng dependencies rỗng lại chạy hai lần khi mount?
- **#78** (`Junior`) — Làm thế nào để thêm event listener toàn cục khi component mount?
- **#79** (`Junior`) — Sự khác biệt giữa useEffect và useLayoutEffect là gì?
- **#80** (`Junior`) — Làm thế nào để tránh vòng lặp vô hạn trong useEffect?
- **#81** (`Junior`) — Hàm cleanup của useEffect được gọi khi nào?
- **#82** (`Junior`) — Tại sao cần cẩn thận với các hàm trong mảng dependencies?
- **#83** (`Junior`) — Làm thế nào để quản lý nhiều side effect trong cùng một component?
- **#84** (`Junior`) — Một effect fetch profile mỗi khi userId thay đổi. Làm thế nào để ngăn một response cũ hơn, chậm hơn ghi đè lên response mới hơn?
- **#85** (`Junior`) — Làm thế nào để tối ưu hóa effect phụ thuộc vào một object prop?

---

## Câu hỏi & Câu trả lời nhanh

### #68. Mounting trong React component là gì?
**Mức độ:** `Junior`

Mounting là giai đoạn mà một component được tạo ra và chèn vào DOM lần đầu tiên. Trong giai đoạn này, React khởi tạo state, thực thi code khởi tạo và thực hiện lần render đầu tiên. Đây là thời điểm lý tưởng để gọi API hoặc khởi tạo subscription thông qua useEffect.

### #69. Unmounting trong React component là gì?
**Mức độ:** `Junior`

Unmounting là giai đoạn mà một component bị xóa khỏi DOM và bị hủy. Giai đoạn này xảy ra khi component không còn cần thiết nữa, ví dụ như khi thay đổi route hoặc điều kiện render. Đây là thời điểm quan trọng để dọn dẹp tài nguyên: hủy timer, đóng kết nối WebSocket và xóa event listener để tránh rò rỉ bộ nhớ.

### #70. Hàm được truyền vào useEffect mặc định chạy khi nào?
**Mức độ:** `Junior`

Theo mặc định, useEffect chạy sau mỗi lần render của component, bao gồm lần render đầu tiên và tất cả các lần re-render tiếp theo. Việc thực thi bất đồng bộ này cho phép không chặn giao diện người dùng. Để kiểm soát hành vi này, có thể sử dụng mảng phụ thuộc làm đối số thứ hai để giới hạn các lần thực thi chỉ khi một số giá trị thay đổi.

### #71. Mảng phụ thuộc trong useEffect dùng để làm gì?
**Mức độ:** `Junior`

Mảng phụ thuộc cho React biết effect đọc những giá trị nào. Sau mỗi lần render, React so sánh từng phần tử với giá trị trước đó của nó bằng Object.is và chỉ chạy lại effect nếu ít nhất một trong số đó đã thay đổi. Điều này giữ cho effect đồng bộ với props và state mà không phải chạy lại một cách không cần thiết.

### #72. Việc truyền mảng rỗng [] làm dependencies cho useEffect có nghĩa là gì?
**Mức độ:** `Junior`

Mảng rỗng báo cho React biết rằng effect không có phụ thuộc ngoài và chỉ nên chạy một lần khi component mount. Cú pháp này thường được dùng để khởi tạo dữ liệu khi component tải, chẳng hạn như thực hiện cuộc gọi API ban đầu hoặc thiết lập event listener toàn cục không bao giờ thay đổi.

### #73. Hàm cleanup trong useEffect là gì?
**Mức độ:** `Junior`

Hàm cleanup được useEffect trả về và chạy trước effect tiếp theo hoặc khi component unmount. Nó cho phép dọn dẹp tài nguyên: hủy timer, đóng kết nối, xóa event listener. Không có cleanup đúng cách, các effect cũ có thể tiếp tục chạy và gây ra lỗi hoặc rò rỉ bộ nhớ.

### #74. Khi nào nên đưa một biến vào mảng dependencies của useEffect?
**Mức độ:** `Junior`

Bất kỳ giá trị reactive nào được sử dụng trong effect đều phải được đưa vào mảng phụ thuộc. Điều này bao gồm props, state, các biến dẫn xuất và hàm. Bỏ qua một phụ thuộc có thể gây ra lỗi khi effect sử dụng các giá trị cũ. Các công cụ như ESLint với quy tắc exhaustive-deps giúp phát hiện tự động các phụ thuộc bị thiếu.

### #75. Tại sao không thể truyền trực tiếp một hàm async làm callback của useEffect?
**Mức độ:** `Junior`

React coi bất cứ thứ gì effect trả về là hàm cleanup của nó. Một hàm async luôn trả về một promise, không bao giờ trả về một hàm, nên React không thể dùng nó để cleanup. Hãy khai báo một hàm async bên trong effect, gọi nó ngay tại đó, và trả về một hàm cleanup thực sự nếu cần. Effect chạy sau khi render, không bao giờ chạy trong lúc render.

### #76. Tại sao cần dọn dẹp timer trong hàm cleanup của useEffect?
**Mức độ:** `Junior`

Timer tiếp tục chạy ngay cả sau khi component unmount, có thể gây ra các lần cố gắng cập nhật component đã unmount và rò rỉ bộ nhớ. Cleanup với clearTimeout hoặc clearInterval đảm bảo timer được hủy trước khi component bị hủy. Thực hành này cần thiết để duy trì hiệu suất tốt và tránh các hành vi không thể đoán trước.

### #77. Trong môi trường development với Strict Mode, tại sao effect có mảng dependencies rỗng lại chạy hai lần khi mount?
**Mức độ:** `Junior`

Trong môi trường development, Strict Mode chạy thêm một chu kỳ setup và cleanup cho mỗi effect trước lần setup thật. Việc này kiểm tra xem cleanup có thực sự hoàn tác những gì setup đã làm hay không. Ở production, effect chạy một lần khi mount, và effect không bao giờ chạy khi render phía server.

### #78. Làm thế nào để thêm event listener toàn cục khi component mount?
**Mức độ:** `Junior`

Sử dụng useEffect với mảng rỗng để thêm event listener khi mount, và trả về hàm cleanup để xóa nó khi unmount. Cách tiếp cận này đảm bảo chỉ có một listener đang hoạt động và tránh rò rỉ bộ nhớ. Các event listener toàn cục như window.addEventListener phải luôn được dọn dẹp để tránh tích lũy các listener cũ.

### #79. Sự khác biệt giữa useEffect và useLayoutEffect là gì?
**Mức độ:** `Junior`

useEffect thường chạy sau khi trình duyệt đã vẽ, nên không chặn màn hình. useLayoutEffect chạy đồng bộ sau khi DOM được cập nhật nhưng trước khi vẽ, do đó chặn render. Chỉ dùng nó để đo layout, chẳng hạn định vị một tooltip, nhằm tránh hiện tượng nhấp nháy thấy được, và ưu tiên useEffect trong các trường hợp khác.

### #80. Làm thế nào để tránh vòng lặp vô hạn trong useEffect?
**Mức độ:** `Junior`

Vòng lặp vô hạn xảy ra khi effect cập nhật một state cũng nằm trong dependencies của nó, hoặc phụ thuộc vào một giá trị được tạo lại trong mỗi lần render. Hãy liệt kê chính xác các giá trị mà effect đọc, chuyển các đối tượng và hàm vào bên trong effect khi có thể, và bảo vệ các lần cập nhật state bằng một điều kiện.

### #81. Hàm cleanup của useEffect được gọi khi nào?
**Mức độ:** `Junior`

Hàm cleanup được gọi trong hai tình huống: trước khi chạy lại effect khi dependencies thay đổi, và khi component unmount. Việc thực thi kép này cho phép dọn dẹp các effect cũ trước khi tạo các effect mới, đảm bảo không có sự tích lũy tài nguyên. Đây là cơ chế tự động của React để duy trì tính nhất quán.

### #82. Tại sao cần cẩn thận với các hàm trong mảng dependencies?
**Mức độ:** `Junior`

Các hàm được tạo lại trong mỗi lần render với tham chiếu mới, khiến effect chạy lại ngay cả khi logic của hàm không thay đổi. Để tránh vấn đề này, các hàm phải được memoize bằng useCallback hoặc chuyển vào bên trong effect. Tối ưu hóa này tránh các lần thực thi không cần thiết và cải thiện hiệu suất.

### #83. Làm thế nào để quản lý nhiều side effect trong cùng một component?
**Mức độ:** `Junior`

Tách các logic không liên quan thành các lệnh gọi useEffect riêng biệt, mỗi cái với dependencies riêng. Khi đó mỗi effect chỉ chạy lại khi các giá trị của chính nó thay đổi, thay vì tất cả cùng chạy lại. React chạy chúng theo thứ tự khai báo, và mỗi effect một mối quan tâm giúp code dễ đọc và debug hơn.

### #84. Một effect fetch profile mỗi khi userId thay đổi. Làm thế nào để ngăn một response cũ hơn, chậm hơn ghi đè lên response mới hơn?
**Mức độ:** `Junior`

Mỗi lần effect chạy sẽ giữ biến ignore riêng của nó. Khi userId thay đổi, React chạy cleanup trước đó, đặt cờ của lần chạy đó thành true, nên response đến muộn của nó bị bỏ qua. Await không sắp xếp thứ tự các request riêng biệt, và useLayoutEffect không thể chờ một network call. Dùng AbortController trong cleanup cũng được.

### #85. Làm thế nào để tối ưu hóa effect phụ thuộc vào một object prop?
**Mức độ:** `Junior`

Một object prop nhận tham chiếu mới mỗi khi component cha tạo lại nó, nên effect chạy lại ngay cả khi nội dung không đổi. Liệt kê các trường nguyên thủy mà effect thực sự đọc, chẳng hạn options.id, giúp React so sánh các giá trị ổn định. Memoize đối tượng bằng useMemo trong component cha là một lựa chọn khác.
