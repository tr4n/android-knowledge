# 09. Quản lý State trong React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#170** (`Mid-level`) — Hook React nào cho phép tiêu thụ một giá trị từ một Context?
- **#171** (`Mid-level`) — Hàm nào nên được dùng để tạo một Context trong React?
- **#172** (`Mid-level`) — Nhược điểm chính của Context API đối với quản lý state toàn cục là gì?
- **#173** (`Mid-level`) — Tên của hàm Redux Toolkit dùng để tạo một slice state là gì?
- **#174** (`Mid-level`) — Thư viện state management nào sử dụng cú pháp mutation trực tiếp trong khi vẫn giữ immutable bên dưới?
- **#175** (`Mid-level`) — Hook Redux nào cho phép dispatch các action từ một component?
- **#176** (`Mid-level`) — Làm thế nào để chọn một phần cụ thể của state Redux trong một component?
- **#177** (`Mid-level`) — Đặc điểm chính phân biệt Zustand với các giải pháp state management khác là gì?
- **#178** (`Mid-level`) — Làm thế nào để tạo một store Zustand cơ bản?
- **#179** (`Mid-level`) — Atom trong Recoil là gì?
- **#180** (`Mid-level`) — Vai trò của một selector trong Recoil là gì?
- **#181** (`Mid-level`) — Nên dùng những Recoil hooks nào để đọc và ghi giá trị của một atom?
- **#182** (`Mid-level`) — Khi nào nên ưu tiên dùng local state với useState thay vì global state?
- **#183** (`Mid-level`) — Làm thế nào để cấu hình store Redux Toolkit với configureStore?
- **#184** (`Mid-level`) — Pattern nào giúp tránh prop drilling trong ứng dụng React Native?
- **#185** (`Mid-level`) — Làm thế nào để xử lý các action bất đồng bộ với Redux Toolkit?
- **#186** (`Mid-level`) — Sự khác biệt giữa middleware và reducer trong Redux là gì?
- **#187** (`Mid-level`) — Làm thế nào để lưu trữ bền vững state của Zustand trong AsyncStorage ở React Native?
- **#188** (`Mid-level`) — Recoil mang lại lợi thế chính nào so với Redux trong việc state management?
- **#189** (`Mid-level`) — Làm thế nào để tối ưu hóa re-render với useSelector của Redux?
- **#190** (`Mid-level`) — Khi nào nên sử dụng nhiều Context thay vì một Context toàn cục duy nhất?
- **#191** (`Mid-level`) — Làm thế nào để truy cập state của Zustand bên ngoài các component React?
- **#192** (`Mid-level`) — Nên sử dụng pattern nào để chia sẻ logic state giữa nhiều store Zustand?
- **#193** (`Mid-level`) — Công cụ debugging nào được khuyến nghị để kiểm tra state Redux trong một ứng dụng React Native?

---

## Câu hỏi & Câu trả lời nhanh

### #170. Hook React nào cho phép tiêu thụ một giá trị từ một Context?
**Mức độ:** `Mid-level`

useContext là hook chuyên dụng để tiêu thụ các giá trị từ một Context. Nó nhận đối tượng Context được tạo bằng createContext làm tham số và trả về giá trị hiện tại được cung cấp bởi Provider gần nhất trong cây component. Đây là cách hiện đại và được khuyến nghị để truy cập dữ liệu ngữ cảnh trong các component hàm.

### #171. Hàm nào nên được dùng để tạo một Context trong React?
**Mức độ:** `Mid-level`

createContext là hàm do React cung cấp để tạo một đối tượng Context mới. Hàm này nhận một giá trị mặc định tùy chọn, giá trị này chỉ được dùng khi một component tiêu thụ Context mà không có Provider cha tương ứng. Đối tượng trả về chứa hai thuộc tính: Provider và Consumer.

### #172. Nhược điểm chính của Context API đối với quản lý state toàn cục là gì?
**Mức độ:** `Mid-level`

Context API gây ra việc re-render tất cả các component consumer khi giá trị Context thay đổi, ngay cả khi component chỉ sử dụng một phần của giá trị đó. Hành vi này có thể gây ra các vấn đề về hiệu năng đáng kể trong các ứng dụng có nhiều consumer hoặc cập nhật state toàn cục thường xuyên.

### #173. Tên của hàm Redux Toolkit dùng để tạo một slice state là gì?
**Mức độ:** `Mid-level`

createSlice là hàm chính của Redux Toolkit để định nghĩa một slice state. Nó tự động tạo ra các action creator và action type dựa trên các reducer đã định nghĩa. Một slice nhóm state ban đầu, các reducer và các action liên quan lại với nhau, giúp đơn giản hóa đáng kể cấu hình Redux truyền thống.

### #174. Thư viện state management nào sử dụng cú pháp mutation trực tiếp trong khi vẫn giữ immutable bên dưới?
**Mức độ:** `Mid-level`

Redux Toolkit sử dụng Immer bên dưới, cho phép viết các reducer với cú pháp mutation trực tiếp như state.value = newValue. Immer chặn các mutation bề ngoài này và tạo ra một đối tượng immutable mới phía sau hậu trường. Điều này giúp đơn giản hóa rất nhiều việc viết reducer trong khi vẫn bảo toàn tính bất biến mà Redux yêu cầu.

### #175. Hook Redux nào cho phép dispatch các action từ một component?
**Mức độ:** `Mid-level`

useDispatch là hook do react-redux cung cấp để lấy hàm dispatch của store. Hàm này cho phép gửi các action đến Redux store từ bất kỳ component nào được kết nối. Dispatch kích hoạt các reducer cập nhật state dựa trên action nhận được.

### #176. Làm thế nào để chọn một phần cụ thể của state Redux trong một component?
**Mức độ:** `Mid-level`

useSelector là hook của react-redux cho phép chọn và trích xuất dữ liệu từ Redux store. Nó nhận một hàm selector làm tham số, hàm này nhận toàn bộ state và trả về phần mong muốn. Component tự động re-render khi giá trị được chọn thay đổi, qua đó tối ưu hóa hiệu năng.

### #177. Đặc điểm chính phân biệt Zustand với các giải pháp state management khác là gì?
**Mức độ:** `Mid-level`

Zustand nổi bật với API tối giản không có boilerplate. Nó không yêu cầu Provider để bao bọc ứng dụng, không cần actions hay reducers riêng biệt, và cung cấp cấu hình cực kỳ đơn giản với hàm create. Cách tiếp cận này giảm đáng kể lượng mã cần thiết so với Redux.

### #178. Làm thế nào để tạo một store Zustand cơ bản?
**Mức độ:** `Mid-level`

Một store Zustand được tạo bằng hàm create nhận một callback có set và get. Hàm set cho phép cập nhật state, trong khi get cho phép đọc state hiện tại. Callback trả về một object chứa state ban đầu và các actions để sửa đổi nó.

### #179. Atom trong Recoil là gì?
**Mức độ:** `Mid-level`

Một atom trong Recoil đại diện cho một đơn vị state có thể chia sẻ và đăng ký. Mỗi atom có một key duy nhất và một giá trị mặc định. Các component đọc một atom sẽ tự động re-render khi giá trị của nó thay đổi. Atom là khối xây dựng cơ bản của state trong Recoil.

### #180. Vai trò của một selector trong Recoil là gì?
**Mức độ:** `Mid-level`

Một selector trong Recoil là một hàm thuần túy tính toán một giá trị dẫn xuất từ atoms hoặc các selectors khác. Nó cho phép biến đổi hoặc kết hợp dữ liệu state mà không cần sao chép. Các selectors được tự động tính toán lại khi các phụ thuộc của chúng thay đổi và cũng có thể là bất đồng bộ.

### #181. Nên dùng những Recoil hooks nào để đọc và ghi giá trị của một atom?
**Mức độ:** `Mid-level`

useRecoilState là hook chính trả về một cặp tương tự useState: giá trị hiện tại của atom và một hàm setter để sửa đổi nó. Để chỉ đọc, useRecoilValue phù hợp hơn, và useSetRecoilState để chỉ ghi, qua đó tránh được các lần re-render không cần thiết.

### #182. Khi nào nên ưu tiên dùng local state với useState thay vì global state?
**Mức độ:** `Mid-level`

Local state với useState được khuyến nghị khi dữ liệu chỉ được sử dụng bởi một component hoặc các con trực tiếp của nó. Điều này bao gồm trạng thái form, toggle UI và animation cục bộ. Global state dành cho dữ liệu được chia sẻ giữa các component cách xa nhau trong cây hoặc cần lưu trữ lâu dài.

### #183. Làm thế nào để cấu hình store Redux Toolkit với configureStore?
**Mức độ:** `Mid-level`

configureStore của Redux Toolkit nhận một đối tượng cấu hình với tối thiểu là thuộc tính reducer. Thuộc tính này chấp nhận một reducer duy nhất hoặc một đối tượng kết hợp nhiều slice. configureStore tự động thiết lập Redux DevTools, các middleware mặc định và các kiểm tra trong quá trình phát triển.

### #184. Pattern nào giúp tránh prop drilling trong ứng dụng React Native?
**Mức độ:** `Mid-level`

Global state thông qua Context API, Redux, Zustand hoặc Recoil giúp tránh prop drilling bằng cách làm cho dữ liệu có thể truy cập trực tiếp từ bất kỳ component nào. Thay vì truyền props qua nhiều cấp component trung gian, mỗi component có thể trực tiếp sử dụng state mà nó cần.

### #185. Làm thế nào để xử lý các action bất đồng bộ với Redux Toolkit?
**Mức độ:** `Mid-level`

createAsyncThunk là hàm của Redux Toolkit để tạo các thunk bất đồng bộ. Nó tự động tạo ra ba action: pending, fulfilled và rejected, tương ứng với các trạng thái của promise. Các action này có thể được xử lý trong extraReducers của slice để cập nhật state dựa trên kết quả của thao tác async.

### #186. Sự khác biệt giữa middleware và reducer trong Redux là gì?
**Mức độ:** `Mid-level`

Reducer là một hàm thuần túy tính toán state mới từ state hiện tại và một action. Middleware chặn các action trước khi chúng đến được các reducer, cho phép các side effect như gọi API, logging hoặc sửa đổi action. Các middleware tạo thành một chuỗi giữa dispatch và các reducer.

### #187. Làm thế nào để lưu trữ bền vững state của Zustand trong AsyncStorage ở React Native?
**Mức độ:** `Mid-level`

Zustand cung cấp middleware persist cho phép tự động lưu state. Đối với React Native, storage phải được cấu hình với AsyncStorage thông qua getStorage và setStorage. Middleware xử lý việc serialization, deserialization và đồng bộ hóa tự động state với bộ nhớ lưu trữ bền vững.

### #188. Recoil mang lại lợi thế chính nào so với Redux trong việc state management?
**Mức độ:** `Mid-level`

Recoil cung cấp việc đăng ký state ở mức chi tiết thông qua atoms. Mỗi component chỉ re-render khi các atoms mà nó sử dụng thay đổi, khác với Redux nơi các thay đổi trong một slice có thể ảnh hưởng đến tất cả các component được kết nối. Cách tiếp cận này cải thiện đáng kể hiệu năng trong các ứng dụng phức tạp.

### #189. Làm thế nào để tối ưu hóa re-render với useSelector của Redux?
**Mức độ:** `Mid-level`

Để tối ưu hóa re-render với useSelector, chỉ nên chọn dữ liệu cần thiết thay vì toàn bộ object. Việc sử dụng các selectors được memoize bằng createSelector từ Reselect giúp tránh các phép tính lại không cần thiết. Tham số thứ hai của useSelector cũng cho phép định nghĩa một hàm so sánh tùy chỉnh.

### #190. Khi nào nên sử dụng nhiều Context thay vì một Context toàn cục duy nhất?
**Mức độ:** `Mid-level`

Tách các Context theo lĩnh vực chức năng giúp giới hạn re-render chỉ ở các component liên quan. Nếu một Context chứa user và theme, một thay đổi theme sẽ re-render tất cả các consumer, kể cả những consumer chỉ dùng user. Các Context riêng biệt UserContext và ThemeContext cô lập các cập nhật và cải thiện hiệu năng.

### #191. Làm thế nào để truy cập state của Zustand bên ngoài các component React?
**Mức độ:** `Mid-level`

Zustand cho phép truy cập store bên ngoài React thông qua getState() trực tiếp trên store đã tạo. Phương thức này trả về state hiện tại một cách đồng bộ. Để chỉnh sửa, có thể gọi setState() trực tiếp. Điều này hữu ích cho các tiện ích, interceptor API hoặc kiểm thử.

### #192. Nên sử dụng pattern nào để chia sẻ logic state giữa nhiều store Zustand?
**Mức độ:** `Mid-level`

Slices pattern cho phép chia một store Zustand thành các phần có thể tái sử dụng. Mỗi slice là một hàm nhận set và get rồi trả về một phần của state. Các slice này sau đó có thể được kết hợp trong một store chính hoặc tái sử dụng trong các store khác nhau, thúc đẩy tính mô-đun và khả năng tái sử dụng.

### #193. Công cụ debugging nào được khuyến nghị để kiểm tra state Redux trong một ứng dụng React Native?
**Mức độ:** `Mid-level`

Flipper với plugin Redux DevTools hoặc React Native Debugger là các công cụ được khuyến nghị để kiểm tra state Redux trong React Native. Chúng cho phép time-travel debugging, kiểm tra các action đã dispatch, trực quan hóa state tree và chỉnh sửa state theo thời gian thực để hỗ trợ việc debugging.
