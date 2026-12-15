# 12. TypeScript với React

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#227** (`Mid-level`) — Cú pháp đúng để định kiểu props của component React là gì?
- **#228** (`Mid-level`) — Cách định kiểu đúng cho state đơn giản với useState?
- **#229** (`Mid-level`) — Kiểu đúng cho sự kiện onClick trên một button là gì?
- **#230** (`Mid-level`) — Kiểu nào để định kiểu children của component wrapper?
- **#231** (`Mid-level`) — Kể từ định nghĩa kiểu của React 18, React.FC xử lý prop children như thế nào?
- **#232** (`Mid-level`) — Cách định kiểu đúng cho sự kiện onChange trong input?
- **#233** (`Mid-level`) — Cách định kiểu useState với một object phức tạp chứa nhiều thuộc tính?
- **#234** (`Mid-level`) — Kiểu đúng cho useRef nhắm vào phần tử input DOM là gì?
- **#235** (`Mid-level`) — Cách định kiểu hàm callback được truyền làm props cho component?
- **#236** (`Mid-level`) — Cách định nghĩa props tùy chọn trong interface của component?
- **#237** (`Mid-level`) — Kiểu đúng cho sự kiện gửi form là gì?
- **#238** (`Mid-level`) — Cách định kiểu đúng useEffect trong React component?
- **#239** (`Mid-level`) — Cách dùng Omit để loại trừ một số thuộc tính khỏi kiểu hiện có?
- **#240** (`Mid-level`) — Ở strict mode, tại sao useCallback((e) => setValue(e.target.value), []) lại báo lỗi?
- **#241** (`Mid-level`) — Cách tạo một component generic chấp nhận các kiểu dữ liệu khác nhau?
- **#242** (`Mid-level`) — Cách định kiểu các action của useReducer để mỗi loại action có payload riêng?
- **#243** (`Mid-level`) — Cách dùng Pick để chọn chỉ một số thuộc tính từ một kiểu?
- **#244** (`Mid-level`) — Cách định kiểu custom hook trả về một tuple giá trị?
- **#245** (`Mid-level`) — Cách định kiểu đúng Context với createContext và useContext?
- **#246** (`Mid-level`) — Thực hành tốt nhất để định kiểu children là gì: PropsWithChildren hay ReactNode?

---

## Câu hỏi & Câu trả lời nhanh

### #227. Cú pháp đúng để định kiểu props của component React là gì?
**Mức độ:** `Mid-level`

Khai báo một interface Props rồi chú thích kiểu cho tham số props là pattern chuẩn. Kiểu này có thể được export và tái sử dụng, và TypeScript kiểm tra từng prop tại mỗi nơi gọi component. Một const object là giá trị chứ không phải kiểu, nên không thể dùng để chú thích tham số, còn any thì đơn giản là tắt việc kiểm tra kiểu.

### #228. Cách định kiểu đúng cho state đơn giản với useState?
**Mức độ:** `Mid-level`

TypeScript tự động suy luận kiểu state từ giá trị khởi tạo được truyền vào useState. Với giá trị đơn giản như string, không cần chỉ định rõ ràng kiểu generic. Suy luận tự động là đủ và làm cho code ngắn gọn hơn. Định kiểu tường minh chỉ hữu ích cho union hoặc khi giá trị khởi tạo là null.

### #229. Kiểu đúng cho sự kiện onClick trên một button là gì?
**Mức độ:** `Mid-level`

React.MouseEvent<HTMLButtonElement> là kiểu cụ thể cho các sự kiện click trên button. Tham số generic HTMLButtonElement chỉ định phần tử DOM liên quan, cho phép truy cập các thuộc tính cụ thể của button qua event.currentTarget. Sử dụng MouseEvent của DOM native hoặc kiểu quá chung sẽ mất đi độ chính xác trong định kiểu.

### #230. Kiểu nào để định kiểu children của component wrapper?
**Mức độ:** `Mid-level`

React.ReactNode là kiểu linh hoạt và đầy đủ nhất cho children vì nó chấp nhận tất cả các kiểu nội dung React hợp lệ bao gồm string, number, JSX elements, fragments, portals, booleans và null. Nó rộng hơn JSX.Element chỉ chấp nhận các phần tử JSX thuần túy. ReactNode là lựa chọn tiêu chuẩn cho các component cần chấp nhận bất kỳ nội dung con nào.

### #231. Kể từ định nghĩa kiểu của React 18, React.FC xử lý prop children như thế nào?
**Mức độ:** `Mid-level`

Bản cập nhật kiểu của React 18 đã bỏ children ngầm định khỏi React.FC. Component nào render children giờ phải khai báo children: React.ReactNode trong props, giống hệt một hàm thông thường. Thay đổi này giúp React.FC an toàn hơn, vì các component không dùng children sẽ không còn âm thầm chấp nhận chúng.

### #232. Cách định kiểu đúng cho sự kiện onChange trong input?
**Mức độ:** `Mid-level`

React.ChangeEvent<HTMLInputElement> là kiểu cụ thể cho các sự kiện thay đổi trên input. Nó cho phép truy cập event.target.value với định kiểu đúng và các thuộc tính cụ thể của input. Tham số generic HTMLInputElement rất quan trọng vì các phần tử form khác nhau có thuộc tính khác nhau, như HTMLTextAreaElement hay HTMLSelectElement.

### #233. Cách định kiểu useState với một object phức tạp chứa nhiều thuộc tính?
**Mức độ:** `Mid-level`

Một interface User tường minh được truyền làm tham số generic của useState sẽ tài liệu hóa mọi thuộc tính, và có thể được export để tái sử dụng. Với any, lỗi sai lọt qua mà không ai hay biết, còn với object thì TypeScript không còn biết name hay age tồn tại, nên đọc user.name sẽ báo lỗi. Một const object thông thường là giá trị chứ không phải kiểu.

### #234. Kiểu đúng cho useRef nhắm vào phần tử input DOM là gì?
**Mức độ:** `Mid-level`

useRef<HTMLInputElement>(null) là cách định kiểu đúng để tham chiếu đến phần tử input. Tham số generic HTMLInputElement chỉ định loại phần tử DOM và cho phép truy cập tất cả các thuộc tính và phương thức cụ thể như focus() hoặc value. Khởi tạo với null là cần thiết vì ref chỉ được gắn vào phần tử sau lần render đầu tiên.

### #235. Cách định kiểu hàm callback được truyền làm props cho component?
**Mức độ:** `Mid-level`

Cú pháp mũi tên trong interface Props là rõ ràng và tường minh nhất để định kiểu các hàm callback. Nó xác định chính xác các tham số đầu vào và kiểu trả về, thường là void cho các event handler. Cách tiếp cận này dễ đọc hơn so với việc sử dụng kiểu Function chung không cung cấp thông tin về các tham số mong đợi.

### #236. Cách định nghĩa props tùy chọn trong interface của component?
**Mức độ:** `Mid-level`

Ký hiệu dấu hỏi sau tên thuộc tính chỉ ra nó là tùy chọn. TypeScript sau đó hiểu prop có thể vắng mặt và kiểu của nó tự động trở thành union với undefined. Điều quan trọng là xử lý khả năng này trong code của component bằng giá trị mặc định hoặc kiểm tra điều kiện.

### #237. Kiểu đúng cho sự kiện gửi form là gì?
**Mức độ:** `Mid-level`

React.FormEvent<HTMLFormElement> là kiểu cụ thể cho các sự kiện gửi form. Nó cho phép sử dụng event.preventDefault() và truy cập event.currentTarget để lấy dữ liệu form. Tham số generic HTMLFormElement quan trọng để có quyền truy cập vào các thuộc tính cụ thể của form như elements hoặc reset().

### #238. Cách định kiểu đúng useEffect trong React component?
**Mức độ:** `Mid-level`

useEffect không cần tham số kiểu: TypeScript đã biết hình dạng của callback, và mảng phụ thuộc cũng đã được định kiểu. Dùng callback async là sai vì nó trả về một Promise, trong khi hàm setup của Effect chỉ được phép trả về hàm cleanup. Thay vào đó, hãy định nghĩa một hàm async bên trong Effect rồi gọi nó.

### #239. Cách dùng Omit để loại trừ một số thuộc tính khỏi kiểu hiện có?
**Mức độ:** `Mid-level`

Omit là utility type tạo ra kiểu mới bằng cách loại trừ các thuộc tính được chỉ định khỏi kiểu nguồn. Cú pháp Omit<SourceType, 'prop1' | 'prop2'> cho phép loại trừ nhiều thuộc tính cùng lúc. Điều này đặc biệt hữu ích để tạo các biến thể của kiểu hiện có mà không cần sao chép tất cả thuộc tính, ví dụ như mở rộng props HTML native trong khi xóa một số thuộc tính.

### #240. Ở strict mode, tại sao useCallback((e) => setValue(e.target.value), []) lại báo lỗi?
**Mức độ:** `Mid-level`

useCallback suy luận kiểu từ hàm mà nó nhận vào, nên callback định nghĩa ở đó không nhận được kiểu tham số của prop onChange, và e ngầm định là any, điều mà strict mode không chấp nhận. Hãy chú thích kiểu sự kiện cho e, hoặc truyền kiểu handler đầy đủ làm tham số generic của useCallback để các tham số của nó được định kiểu.

### #241. Cách tạo một component generic chấp nhận các kiểu dữ liệu khác nhau?
**Mức độ:** `Mid-level`

Khai báo T trên hàm giúp props và thân component dùng chung một kiểu, và TypeScript suy luận T từ dữ liệu được truyền vào trong JSX. Một T không hề được khai báo sẽ không biên dịch được vì TypeScript không tìm thấy tên đó, còn any thì bỏ qua việc kiểm tra kiểu cho mọi phần tử mà component xử lý.

### #242. Cách định kiểu các action của useReducer để mỗi loại action có payload riêng?
**Mức độ:** `Mid-level`

Với discriminated union, TypeScript thu hẹp kiểu của action trong từng case của câu lệnh switch theo action.type trong reducer, nên action.item chỉ tồn tại với 'add'. Một payload kiểu any hay một type kiểu string thông thường sẽ làm mất liên kết đó, và dispatch không còn từ chối được action bị viết sai tên hoặc thiếu payload.

### #243. Cách dùng Pick để chọn chỉ một số thuộc tính từ một kiểu?
**Mức độ:** `Mid-level`

Pick là utility type bổ sung cho Omit, tạo ra kiểu mới bằng cách chỉ giữ lại các thuộc tính được chỉ định. Cú pháp Pick<SourceType, 'prop1' | 'prop2'> hữu ích khi muốn trích xuất một tập hợp con thuộc tính từ kiểu lớn, ví dụ để tạo kiểu form từ các mô hình dữ liệu đầy đủ.

### #244. Cách định kiểu custom hook trả về một tuple giá trị?
**Mức độ:** `Mid-level`

Sử dụng as const sau mảng trả về buộc TypeScript suy luận một tuple với các kiểu chính xác thay vì mảng chung. Không có as const, TypeScript suy luận mảng union như (string | number)[] thay vì tuple [string, number]. Assertion này rất quan trọng để bảo tồn thứ tự và kiểu cụ thể của mỗi phần tử tuple trong custom hooks.

### #245. Cách định kiểu đúng Context với createContext và useContext?
**Mức độ:** `Mid-level`

Định nghĩa interface cho context rồi sử dụng trong createContext<ContextType | undefined>(undefined) là thực hành chuẩn. Khởi tạo với undefined và dùng union buộc phải kiểm tra sự hiện diện của context trong các component. Thay thế, tạo một custom hook throw lỗi nếu context là undefined giúp tránh các kiểm tra lặp đi lặp lại trong khi duy trì an toàn kiểu.

### #246. Thực hành tốt nhất để định kiểu children là gì: PropsWithChildren hay ReactNode?
**Mức độ:** `Mid-level`

PropsWithChildren<Props> là utility type của React tự động thêm children: ReactNode vào props hiện có. Nó ngắn gọn và dễ bảo trì hơn việc thêm thủ công children: ReactNode vào mỗi interface. Ngoài ra, PropsWithChildren đảm bảo tính nhất quán trong việc định kiểu children trên toàn bộ ứng dụng và tạo điều kiện cho các thay đổi tương lai của kiểu ReactNode trong các phiên bản React mới.
