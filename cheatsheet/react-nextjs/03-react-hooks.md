# 03. React Hooks

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#46** (`Junior`) — Hook useState trong React là gì?
- **#47** (`Junior`) — Cú pháp đúng để khai báo state với useState là gì?
- **#48** (`Junior`) — Điều gì xảy ra khi gọi hàm cập nhật state?
- **#49** (`Junior`) — Trong một click handler, bạn gọi setter của count ba lần để cộng thêm 3. Cách viết nào cho ra kết quả mong đợi?
- **#50** (`Junior`) — Có thể dùng nhiều useState trong cùng một component không?
- **#51** (`Junior`) — Điều gì xảy ra nếu setState được gọi với cùng giá trị hiện tại?
- **#52** (`Junior`) — Làm thế nào để khởi tạo state với một giá trị tính toán tốn kém?
- **#53** (`Junior`) — Hook useEffect trong React là gì?
- **#54** (`Junior`) — Theo mặc định, useEffect thực thi khi nào?
- **#55** (`Junior`) — Làm thế nào để chỉ thực thi effect khi component mount?
- **#56** (`Junior`) — Hàm cleanup trong useEffect dùng để làm gì?
- **#57** (`Junior`) — Hook useContext trong React là gì?
- **#58** (`Junior`) — Khi nào nên dùng useContext thay vì truyền props?
- **#59** (`Junior`) — Hook useRef trong React là gì?
- **#60** (`Junior`) — Làm thế nào để truy cập một phần tử DOM, ví dụ để focus vào một input, trong function component?
- **#61** (`Junior`) — Hook useCallback trong React là gì?
- **#62** (`Junior`) — Hook useMemo trong React là gì?
- **#63** (`Junior`) — Custom hook trong React là gì?
- **#64** (`Junior`) — Hai component cùng gọi một custom hook useToggle(). Điều gì xảy ra với state bên trong nó?
- **#65** (`Junior`) — Tại sao tạo custom hook thay vì code trùng lặp?
- **#66** (`Junior`) — Làm thế nào để tránh vòng lặp vô hạn khi một effect cập nhật state?
- **#67** (`Junior`) — Quy tắc cơ bản để gọi hook là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #46. Hook useState trong React là gì?
**Mức độ:** `Junior`

useState là một React hook quản lý state cục bộ trong một component hàm. Khác với các biến JavaScript thông thường bị đặt lại ở mỗi lần render, useState bảo tồn giá trị state giữa các lần render liên tiếp. Hook này trả về một mảng chứa giá trị state hiện tại và một hàm để cập nhật nó, tự động kích hoạt re-render component khi state thay đổi.

### #47. Cú pháp đúng để khai báo state với useState là gì?
**Mức độ:** `Junior`

Cú pháp đúng sử dụng array destructuring để trích xuất giá trị state và hàm cập nhật của nó. Theo quy ước, hàm cập nhật được đặt tiền tố 'set' theo sau là tên biến state theo camelCase. Quy ước này cải thiện khả năng đọc code và được áp dụng rộng rãi trong cộng đồng React. Thứ tự các phần tử trong mảng được trả về bởi useState luôn giống nhau: giá trị hiện tại trước, hàm cập nhật sau.

### #48. Điều gì xảy ra khi gọi hàm cập nhật state?
**Mức độ:** `Junior`

Khi hàm cập nhật state được gọi, React lên lịch render lại component với giá trị state mới. Việc cập nhật không xảy ra ngay lập tức mà là bất đồng bộ, nghĩa là giá trị state không bị thay đổi ngay sau khi gọi. React gom nhóm nhiều cập nhật state để tối ưu hiệu suất và tránh kích hoạt các render không cần thiết. Chiến lược batching này cải thiện đáng kể hiệu suất ứng dụng.

### #49. Trong một click handler, bạn gọi setter của count ba lần để cộng thêm 3. Cách viết nào cho ra kết quả mong đợi?
**Mức độ:** `Junior`

Setter không thay đổi count trong handler đang chạy, nên mỗi lời gọi setCount(count + 1) đều đọc cùng một snapshot và ba lần gọi chỉ cộng thêm 1. Một hàm updater được đưa vào hàng đợi và nhận giá trị đang chờ từ lần cập nhật trước, nên ba lần gọi cộng thêm 3. Giữa các lần click riêng biệt, cách viết nào cũng cho kết quả đúng.

### #50. Có thể dùng nhiều useState trong cùng một component không?
**Mức độ:** `Junior`

Hoàn toàn có thể và thậm chí được khuyến nghị sử dụng nhiều lần gọi useState trong cùng một component để quản lý các phần khác nhau của state. Cách tiếp cận này thúc đẩy sự phân tách các mối quan tâm và làm cho code dễ bảo trì hơn. Mỗi state có thể được cập nhật độc lập mà không ảnh hưởng đến các state khác, mang lại sự linh hoạt và rõ ràng hơn trong quản lý state cục bộ. React xác định mỗi state theo thứ tự gọi của nó trong component.

### #51. Điều gì xảy ra nếu setState được gọi với cùng giá trị hiện tại?
**Mức độ:** `Junior`

React sử dụng so sánh tham chiếu để phát hiện các thay đổi state. Nếu giá trị mới giống với giá trị hiện tại đối với kiểu nguyên thủy, hoặc nếu tham chiếu giống nhau đối với object, React tối ưu bằng cách bỏ qua việc render component. Sự tối ưu hóa tự động này tránh các render không cần thiết và cải thiện hiệu suất. Tuy nhiên, với object và array, phải tạo tham chiếu mới ngay cả khi nội dung giống nhau để kích hoạt render.

### #52. Làm thế nào để khởi tạo state với một giá trị tính toán tốn kém?
**Mức độ:** `Junior`

Để khởi tạo state với một phép tính tốn kém, hãy truyền một hàm khởi tạo cho useState thay vì gọi trực tiếp phép tính đó. Hàm này chỉ được thực thi một lần trong lần mount đầu tiên của component, tránh tính toán lại ở mỗi lần render. Nếu kết quả tính toán được truyền trực tiếp, nó sẽ được thực thi ở mỗi lần render dù chỉ giá trị ban đầu được sử dụng, điều này làm giảm hiệu suất một cách không cần thiết.

### #53. Hook useEffect trong React là gì?
**Mức độ:** `Junior`

useEffect là một React hook thực thi các side effect trong các component hàm. Side effect bao gồm các lời gọi API, đăng ký sự kiện, thao tác DOM, hoặc bất kỳ hoạt động nào cần xảy ra sau khi render. useEffect chạy sau khi React đã cập nhật DOM, đảm bảo các effect không chặn màn hình hiển thị. Hook này thay thế các phương thức vòng đời của class component.

### #54. Theo mặc định, useEffect thực thi khi nào?
**Mức độ:** `Junior`

Theo mặc định, useEffect thực thi sau mỗi lần render component, bao gồm lần mount đầu tiên và tất cả các cập nhật tiếp theo. Việc thực thi có hệ thống này có thể dẫn đến vấn đề hiệu suất hoặc hành vi không mong muốn nếu effect thực hiện các hoạt động tốn kém. Để kiểm soát khi nào effect chạy, điều cần thiết là sử dụng mảng dependency làm tham số thứ hai, cho phép giới hạn việc thực thi vào các thay đổi giá trị cụ thể.

### #55. Làm thế nào để chỉ thực thi effect khi component mount?
**Mức độ:** `Junior`

Để thực thi một effect chỉ trong lần mount đầu tiên của component, hãy truyền một mảng dependency rỗng làm tham số thứ hai cho useEffect. Mảng rỗng này nói với React rằng không có giá trị bên ngoài nào ảnh hưởng đến effect, vì vậy nó chỉ nên chạy một lần sau lần render đầu tiên. Kỹ thuật này đặc biệt hữu ích cho các khởi tạo như lời gọi API ban đầu, đăng ký event listener toàn cục, hoặc cấu hình thư viện bên thứ ba.

### #56. Hàm cleanup trong useEffect dùng để làm gì?
**Mức độ:** `Junior`

Hàm cleanup được trả về bởi useEffect giải phóng tài nguyên và hủy các hoạt động đang diễn ra trước khi component unmount hoặc trước lần thực thi effect tiếp theo. Hàm này thiết yếu để tránh rò rỉ bộ nhớ bằng cách hủy đăng ký sự kiện, hủy các yêu cầu mạng đang diễn ra, hoặc xóa timer. Nó tự động chạy trước mỗi lần thực thi effect mới và khi component unmount.

### #57. Hook useContext trong React là gì?
**Mức độ:** `Junior`

useContext là một hook tiêu thụ các giá trị từ React Context mà không cần wrapper Consumer. Nó đơn giản hóa đáng kể việc truy cập dữ liệu chia sẻ trong cây component bằng cách tránh prop drilling, tức là truyền props qua nhiều cấp trung gian. useContext trả về giá trị context hiện tại được cung cấp bởi Provider gần nhất trong cây. Khi giá trị này thay đổi, tất cả các component sử dụng context này đều được tự động re-render.

### #58. Khi nào nên dùng useContext thay vì truyền props?
**Mức độ:** `Junior`

useContext đặc biệt phù hợp khi dữ liệu cần được truy cập bởi nhiều component ở các cấp độ khác nhau của cây mà không cần đi qua tất cả các component trung gian. Nó lý tưởng cho dữ liệu toàn cục như theme ứng dụng, thông tin xác thực, tùy chọn người dùng, hoặc ngôn ngữ được chọn. Tuy nhiên, với dữ liệu cục bộ được sử dụng bởi một vài component gần nhau, việc truyền props vẫn đơn giản và rõ ràng hơn.

### #59. Hook useRef trong React là gì?
**Mức độ:** `Junior`

useRef là một hook tạo ra một tham chiếu có thể thay đổi, tồn tại giữa các lần render mà không kích hoạt render mới khi được sửa đổi. Nó trả về một object với thuộc tính current có thể được sửa đổi tự do. useRef chủ yếu được dùng để truy cập trực tiếp vào các phần tử DOM hoặc để lưu trữ các giá trị có thể thay đổi không ảnh hưởng đến việc render như ID timer, giá trị trước đó, hoặc các instance của class bên thứ ba.

### #60. Làm thế nào để truy cập một phần tử DOM, ví dụ để focus vào một input, trong function component?
**Mức độ:** `Junior`

useRef(null) trả về một object có thuộc tính current mà React gán bằng DOM node khi phần tử được commit, nên bạn có thể gọi inputRef.current.focus() trong một effect hoặc một event handler. String ref đã bị loại bỏ trong React 19, và trong lần render đầu tiên node chưa tồn tại, nên truy vấn DOM lúc đó sẽ không tìm thấy gì.

### #61. Hook useCallback trong React là gì?
**Mức độ:** `Junior`

useCallback trả về cùng một tham chiếu hàm giữa các lần render miễn là các dependency của nó không thay đổi. Hàm inline vẫn được tạo ra ở mỗi lần render; React chỉ đơn giản trả lại hàm đã được cache. Một tham chiếu ổn định có ý nghĩa khi hàm được truyền cho component con được bọc trong memo hoặc nằm trong các dependency của một effect.

### #62. Hook useMemo trong React là gì?
**Mức độ:** `Junior`

useMemo là một hook ghi nhớ kết quả của một phép tính tốn kém giữa các lần render, chỉ tính toán lại giá trị khi các dependency của nó thay đổi. Điều này tối ưu hiệu suất bằng cách tránh lặp lại các tính toán giống nhau ở mỗi lần render. useMemo đặc biệt hữu ích cho các phép biến đổi dữ liệu phức tạp, bộ lọc trên danh sách lớn, hoặc các tính toán toán học chuyên sâu. Tuy nhiên, không nên sử dụng quá nhiều useMemo vì bản thân việc ghi nhớ cũng có chi phí.

### #63. Custom hook trong React là gì?
**Mức độ:** `Junior`

Một custom hook là một hàm JavaScript tùy chỉnh có tên bắt đầu bằng 'use' và có thể gọi các React hook khác. Custom hook cho phép trích xuất và tái sử dụng logic có trạng thái giữa các component khác nhau mà không cần sao chép code. Chúng tuân theo các quy tắc giống như các hook gốc và có thể kết hợp nhiều hook để tạo ra các abstraction tái sử dụng như useLocalStorage, useFetch, hoặc useDebounce.

### #64. Hai component cùng gọi một custom hook useToggle(). Điều gì xảy ra với state bên trong nó?
**Mức độ:** `Junior`

Custom hook chia sẻ logic có trạng thái, không phải state. Mỗi lời gọi chạy các lời gọi useState và useEffect riêng của nó, nên mỗi component giữ các giá trị riêng biệt. Để chia sẻ cùng dữ liệu giữa các component, hãy đưa state lên một component cha chung hoặc đặt nó vào một Context.

### #65. Tại sao tạo custom hook thay vì code trùng lặp?
**Mức độ:** `Junior`

Custom hook chuyển logic có trạng thái, chẳng hạn một subscription hay một lần fetch có state loading và error, vào một hàm mà nhiều component cùng gọi. Khi đó, sửa bug hay thay đổi hành vi chỉ cần làm ở một nơi. Bản thân nó không làm việc render nhanh hơn và vẫn dựa vào các hook có sẵn.

### #66. Làm thế nào để tránh vòng lặp vô hạn khi một effect cập nhật state?
**Mức độ:** `Junior`

Một effect set một state nằm trong các dependency của nó sẽ gây ra một lần render, làm dependency thay đổi và chạy lại effect. Hãy đặt điều kiện cho việc cập nhật, tính giá trị ngay trong lúc render, hoặc dùng dạng updater để state không cần là dependency nữa.

### #67. Quy tắc cơ bản để gọi hook là gì?
**Mức độ:** `Junior`

Các hook phải luôn được gọi ở cấp cao nhất của một component hoặc custom hook, không bao giờ bên trong các điều kiện, vòng lặp, hoặc các hàm lồng nhau. Quy tắc này đảm bảo rằng các hook được gọi theo cùng thứ tự ở mỗi lần render, cho phép React bảo toàn state đúng cách giữa các lần render. Thứ tự gọi của các hook rất quan trọng vì React dựa vào thứ tự này để liên kết mỗi lời gọi hook với state nội bộ tương ứng của nó.
