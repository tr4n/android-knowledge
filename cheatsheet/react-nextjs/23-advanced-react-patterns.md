# 23. Advanced React Patterns

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#451** (`Senior`) — Mẫu Compound Components là gì?
- **#452** (`Senior`) — Nguyên tắc của mẫu Render Props là gì?
- **#453** (`Senior`) — Higher-Order Components (HOC) là gì?
- **#454** (`Senior`) — Một component tái sử dụng nên hỗ trợ cả cách dùng có kiểm soát lẫn không có kiểm soát như thế nào?
- **#455** (`Senior`) — Tại sao Provider nên bọc object giá trị context trong useMemo?
- **#456** (`Senior`) — Hai component gọi cùng một custom hook. Chúng chia sẻ gì?
- **#457** (`Senior`) — Tại sao dùng Render Props thay vì HOC để chia sẻ logic?
- **#458** (`Senior`) — Nhược điểm chính của mẫu Render Props là gì?
- **#459** (`Senior`) — Trong trường hợp nào nên ưu tiên component không có kiểm soát?
- **#460** (`Senior`) — Một Tabs.Tab được render bên ngoài component cha Tabs của nó. Một compound component vững chắc nên làm gì?
- **#461** (`Senior`) — Custom Hooks giải quyết vấn đề gì so với HOC?
- **#462** (`Senior`) — Tại sao dùng React.cloneElement trong Compound Component?
- **#463** (`Senior`) — Hạn chế chính của mẫu Provider với Context là gì?
- **#464** (`Senior`) — Khi nào nên kết hợp Compound Components với Custom Hooks?
- **#465** (`Senior`) — Mẫu State Reducer là gì?
- **#466** (`Senior`) — Mẫu Props Getters là gì?
- **#467** (`Senior`) — Tại sao mẫu State Reducer cải thiện tính linh hoạt?
- **#468** (`Senior`) — Mẫu Props Getters hỗ trợ khả năng truy cập như thế nào?
- **#469** (`Senior`) — Người dùng truyền onClick của riêng họ vào getToggleProps. Getter nên làm gì?
- **#470** (`Senior`) — Tại sao không nên áp dụng HOC bên trong phần thân render của component?

---

## Câu hỏi & Câu trả lời nhanh

### #451. Mẫu Compound Components là gì?
**Mức độ:** `Senior`

Mẫu Compound Components cho phép tạo các component chia sẻ trạng thái ngầm định qua React Context mà không cần truyền props trực tiếp. Mẫu này được dùng trong các thư viện như Radix UI và Headless UI để cung cấp API linh hoạt và có thể kết hợp. Các component con có thể tự động truy cập trạng thái chia sẻ, cho phép tùy chỉnh cấu trúc mà không mất logic chung.

### #452. Nguyên tắc của mẫu Render Props là gì?
**Mức độ:** `Senior`

Mẫu Render Props liên quan đến việc truyền một hàm như một prop trả về phần tử React, cho phép component cha chia sẻ logic của nó với component con. Hàm này nhận dữ liệu hoặc phương thức từ component cha như tham số. Mẫu này rất phổ biến trước khi hooks ra đời, đặc biệt với các thư viện như React Router và Downshift.

### #453. Higher-Order Components (HOC) là gì?
**Mức độ:** `Senior`

Higher-Order Components là các hàm nhận component làm tham số và trả về component mới được tăng cường với props hoặc hành vi bổ sung. Mẫu này cho phép tái sử dụng logic giữa các component mà không trùng lặp code. HOC được dùng cho các mối quan tâm xuyên suốt như xác thực, theo dõi hoặc quản lý quyền truy cập.

### #454. Một component tái sử dụng nên hỗ trợ cả cách dùng có kiểm soát lẫn không có kiểm soát như thế nào?
**Mức độ:** `Senior`

Một component là có kiểm soát khi giá trị chính của nó được điều khiển bởi props, và không có kiểm soát khi giá trị đó nằm trong local state. Hỗ trợ cả hai nghĩa là đọc prop khi nó được định nghĩa và quay về dùng state được khởi tạo từ defaultValue. Sao chép props vào state qua một effect sẽ tạo ra hai nguồn dữ liệu gốc dần lệch nhau.

### #455. Tại sao Provider nên bọc object giá trị context trong useMemo?
**Mức độ:** `Senior`

React so sánh giá trị context trước và sau bằng Object.is. Một object literal được tạo bên trong Provider là một tham chiếu mới ở mỗi lần render, nên mọi consumer đều re-render ngay cả khi dữ liệu giống hệt. useMemo giữ nguyên tham chiếu cho đến khi các dependency của nó thay đổi. Nó không ngăn Provider re-render.

### #456. Hai component gọi cùng một custom hook. Chúng chia sẻ gì?
**Mức độ:** `Senior`

Custom hook chia sẻ logic có trạng thái, không chia sẻ state. Mỗi lần gọi chạy useState, useEffect và các hook khác của riêng nó, nên hai component dùng cùng một hook giữ các giá trị hoàn toàn độc lập. Để chia sẻ chính dữ liệu, hãy nâng state lên một component cha chung hoặc đặt nó trong context hay một store bên ngoài.

### #457. Tại sao dùng Render Props thay vì HOC để chia sẻ logic?
**Mức độ:** `Senior`

Với Render Props, consumer nhận dữ liệu dưới dạng tham số của hàm và tự đặt tên cho nó trong JSX, nên thấy rõ mỗi giá trị đến từ đâu. HOCs inject props một cách ngầm định, và hai HOC có thể ghi đè props trùng tên của nhau. Render Props cũng có cái giá riêng: kết hợp nhiều cái sẽ làm JSX lồng rất sâu.

### #458. Nhược điểm chính của mẫu Render Props là gì?
**Mức độ:** `Senior`

Lồng nhiều component Render Props sẽ chồng callback bên trong callback, tạo ra một kim tự tháp thụt lề khó đọc và khó refactor. Việc hàm inline được tạo lại mỗi lần render chỉ là mối lo thứ yếu, chỉ đáng kể khi có các component con được memoize. Custom Hooks, ra đời từ React 16.8, đã loại bỏ phần lớn sự lồng nhau này.

### #459. Trong trường hợp nào nên ưu tiên component không có kiểm soát?
**Mức độ:** `Senior`

Component không có kiểm soát phù hợp với các form đơn giản không cần xác thực hoặc biến đổi dữ liệu theo thời gian thực, vì chúng tránh re-render không cần thiết. Chúng cũng hữu ích cho việc tích hợp với các thư viện DOM bên thứ ba thao tác trực tiếp các phần tử. Sử dụng ref giảm độ phức tạp quản lý state cho các trường hợp cơ bản như gửi form.

### #460. Một Tabs.Tab được render bên ngoài component cha Tabs của nó. Một compound component vững chắc nên làm gì?
**Mức độ:** `Senior`

Các component con trong compound component phụ thuộc vào state nằm trong context của cha. Tạo context với giá trị mặc định là undefined và một hook ném lỗi khi useContext trả về undefined sẽ biến một lỗi sử dụng âm thầm thành một lỗi tức thì, dễ đọc. Một fallback âm thầm sẽ render ra một tab trông bình thường nhưng không bao giờ chuyển đổi được gì.

### #461. Custom Hooks giải quyết vấn đề gì so với HOC?
**Mức độ:** `Senior`

Custom Hooks loại bỏ wrapper hell xảy ra với HOC khi nhiều tính năng cần được kết hợp, tạo ra các lớp lồng nhau khó debug trong React DevTools. Hook cho phép kết hợp logic theo chiều ngang trong thân component, làm cho code dễ đọc hơn và debug đơn giản hơn. Chúng cũng hỗ trợ type TypeScript và tránh các vấn đề xung đột props hoặc ref forwarding.

### #462. Tại sao dùng React.cloneElement trong Compound Component?
**Mức độ:** `Senior`

React.cloneElement được dùng trước khi Context được áp dụng rộng rãi để truyền props cho children trong Compound Components, bằng cách sao chép từng child và inject props cần thiết. Tuy nhiên, cách tiếp cận này dễ vỡ vì chỉ hoạt động với children trực tiếp và gây vấn đề với fragment hoặc component trung gian. Sử dụng Context hiện được ưa chuộng hơn vì linh hoạt hơn và hoạt động ở bất kỳ cấp độ sâu nào.

### #463. Hạn chế chính của mẫu Provider với Context là gì?
**Mức độ:** `Senior`

Mọi component đọc một context đều re-render khi giá trị của nó thay đổi, ngay cả khi chúng chỉ dùng một trường trong đó. Điều này trở nên tốn kém khi một object lớn chứa các dữ liệu không liên quan với nhau. Các giải pháp phổ biến là chia nó thành các context nhỏ hơn, tách state khỏi dispatch, hoặc chuyển sang một store có cơ chế subscribe chi tiết, như Zustand hay Jotai.

### #464. Khi nào nên kết hợp Compound Components với Custom Hooks?
**Mức độ:** `Senior`

Xuất cả hai sẽ hữu ích khi logic cần luôn sẵn có cho những người dùng cần toàn quyền kiểm soát, trong khi phần lớn người dùng thích các thành phần có thể kết hợp được làm sẵn. Hook đảm nhận state và hành vi, còn các compound component bọc nó trong một API khai báo, nhờ vậy cả hai nhóm người dùng dùng chung một bản triển khai duy nhất.

### #465. Mẫu State Reducer là gì?
**Mức độ:** `Senior`

Với State Reducer, một hook hoặc component tính toán state tiếp theo mặc định của nó, rồi chuyển state đó cùng với action cho một reducer do người dùng cung cấp; người dùng có thể trả về nguyên vẹn hoặc điều chỉnh nó. Các nhà phát triển thay đổi cách các action cụ thể hoạt động mà không cần fork thư viện, đó là cách Downshift cho phép người dùng tùy chỉnh hành vi của nó.

### #466. Mẫu Props Getters là gì?
**Mức độ:** `Senior`

Props getter là một hàm, chẳng hạn getToggleProps, trả về một đối tượng props để spread lên một phần tử. Nó gom các handler và thuộc tính mà phần tử cần, đồng thời merge thêm bất kỳ props nào người dùng truyền vào, nhờ vậy consumer có được cách kết nối đúng theo mặc định mà vẫn có thể tùy chỉnh.

### #467. Tại sao mẫu State Reducer cải thiện tính linh hoạt?
**Mức độ:** `Senior`

Mẫu State Reducer cung cấp sự đảo ngược kiểm soát cho phép người dùng chặn và sửa đổi bất kỳ chuyển đổi state nào mà không cần chạm vào mã nguồn của component hoặc hook. Điều này cho phép xử lý các trường hợp sử dụng phức tạp hoặc edge case đặc thù mà không cần tạo fork hoặc wrapper. Người dùng giữ hành vi mặc định trong khi có thể ghi đè chỉ các hành động cụ thể họ cần, tối đa hóa khả năng tái sử dụng.

### #468. Mẫu Props Getters hỗ trợ khả năng truy cập như thế nào?
**Mức độ:** `Senior`

Mẫu Props Getters đóng gói các thuộc tính ARIA và mối quan hệ giữa các phần tử trong các hàm getter, đảm bảo các phương pháp hay nhất về khả năng truy cập được áp dụng tự động. Ví dụ, getInputProps có thể tự động trả về aria-labelledby, aria-describedby, role và các liên kết id. Điều này tránh lỗi của con người và đảm bảo trải nghiệm nhất quán cho người dùng công nghệ hỗ trợ mà không cần các nhà phát triển phải ghi nhớ tất cả các thông số kỹ thuật ARIA.

### #469. Người dùng truyền onClick của riêng họ vào getToggleProps. Getter nên làm gì?
**Mức độ:** `Senior`

Props getter nên merge thay vì ghi đè. Nếu onClick của người dùng chỉ đơn giản thay thế handler nội bộ, toggle sẽ ngừng hoạt động; nếu getter bỏ qua nó, người dùng không thể phản hồi các cú click. Gộp cả hai handler vào một hàm giữ được cả hành vi mặc định lẫn code của người dùng.

### #470. Tại sao không nên áp dụng HOC bên trong phần thân render của component?
**Mức độ:** `Senior`

Gọi HOC trong lúc render sẽ tạo ra một hàm component hoàn toàn mới mỗi lần. React so sánh kiểu element theo tham chiếu, thấy một kiểu khác, nên unmount cây con cũ và mount một cây con mới, khiến toàn bộ state và DOM bên trong bị mất. Hãy áp dụng HOCs một lần, ở cấp module.
