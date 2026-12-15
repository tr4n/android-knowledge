# 19. Kiểm thử React

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#373** (`Mid-level`) — Sự khác biệt chính giữa getBy, queryBy và findBy trong React Testing Library là gì?
- **#374** (`Mid-level`) — Ưu điểm chính của getByRole so với getByTestId là gì?
- **#375** (`Mid-level`) — Làm thế nào để kiểm thử việc render có điều kiện của một phần tử KHÔNG có mặt trong DOM?
- **#376** (`Mid-level`) — Tại sao React Testing Library khuyến nghị KHÔNG kiểm thử chi tiết triển khai?
- **#377** (`Mid-level`) — Sự khác biệt giữa render và screen trong React Testing Library là gì?
- **#378** (`Mid-level`) — Làm thế nào để chờ một phần tử xuất hiện bất đồng bộ sau một fetch?
- **#379** (`Mid-level`) — Sự khác biệt giữa userEvent và fireEvent trong React Testing Library là gì?
- **#380** (`Mid-level`) — Làm thế nào để kiểm thử việc gửi form với userEvent?
- **#381** (`Mid-level`) — Làm thế nào để kiểm thử rằng một nút trở nên disabled trong quá trình yêu cầu async?
- **#382** (`Mid-level`) — Làm thế nào để kiểm thử tương tác bàn phím (ví dụ: phím Escape để đóng modal)?
- **#383** (`Mid-level`) — Tại sao cần await userEvent.click() trong các phiên bản gần đây của @testing-library/user-event?
- **#384** (`Mid-level`) — Làm thế nào để mock useNavigate từ react-router-dom trong một test?
- **#385** (`Mid-level`) — Làm thế nào để mock một lệnh gọi fetch API trong test component?
- **#386** (`Mid-level`) — Trong Vitest, làm thế nào để thay thế mọi export của axios bằng mock cho tất cả các test trong một file?
- **#387** (`Mid-level`) — Làm thế nào để xác minh rằng một hàm mock đã được gọi với các đối số cụ thể?
- **#388** (`Mid-level`) — Tại sao cần phải dọn dẹp mocks giữa các test?
- **#389** (`Mid-level`) — Làm thế nào để test một component sử dụng Context (ví dụ: AuthContext)?
- **#390** (`Mid-level`) — Làm thế nào để test một custom hook một cách độc lập mà không cần tạo component?
- **#391** (`Mid-level`) — Sự khác biệt giữa code coverage và feature coverage là gì?
- **#392** (`Mid-level`) — Chiến lược tốt nhất cho integration test so với unit test trong React là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #373. Sự khác biệt chính giữa getBy, queryBy và findBy trong React Testing Library là gì?
**Mức độ:** `Mid-level`

getBy ném lỗi nếu phần tử không tồn tại (assertions đồng bộ), queryBy trả về null nếu phần tử không tồn tại (kiểm tra sự vắng mặt), và findBy trả về Promise cho các phần tử bất đồng bộ. Sử dụng getBy mặc định cho các phần tử phải tồn tại, queryBy để xác nhận phần tử không có mặt, và findBy để chờ phần tử xuất hiện sau một khoảng delay.

### #374. Ưu điểm chính của getByRole so với getByTestId là gì?
**Mức độ:** `Mid-level`

getByRole khuyến khích các thực hành tốt nhất về khả năng truy cập bằng cách nhắm mục tiêu các phần tử theo vai trò ARIA ngữ nghĩa (button, textbox, heading), giúp cải thiện khả năng truy cập của component cho trình đọc màn hình. getByTestId yêu cầu thêm các thuộc tính data-testid nhân tạo không mang lại giá trị cho người dùng cuối. React Testing Library khuyến nghị ưu tiên getByRole, getByLabelText và getByText trước getByTestId.

### #375. Làm thế nào để kiểm thử việc render có điều kiện của một phần tử KHÔNG có mặt trong DOM?
**Mức độ:** `Mid-level`

Sử dụng queryBy để xác nhận sự vắng mặt của phần tử, vì nó trả về null thay vì ném lỗi. Ví dụ: expect(screen.queryByText('Error')).toBeNull() hoặc expect(screen.queryByText('Error')).not.toBeInTheDocument(). getBy sẽ ném lỗi và làm test thất bại, trong khi findBy chờ phần tử xuất hiện (timeout nếu vắng mặt).

### #376. Tại sao React Testing Library khuyến nghị KHÔNG kiểm thử chi tiết triển khai?
**Mức độ:** `Mid-level`

Kiểm thử chi tiết triển khai (state nội bộ, tên biến, lifecycle methods) làm cho các test trở nên mong manh và liên kết chặt với code. Nếu component được refactor mà không thay đổi hành vi hiển thị, các test sẽ hỏng một cách không cần thiết. React Testing Library khuyến khích kiểm thử như một người dùng: tương tác hiển thị, văn bản hiển thị, hành vi quan sát được. Điều này tạo ra các test dễ bảo trì hơn và có khả năng chống chịu refactoring.

### #377. Sự khác biệt giữa render và screen trong React Testing Library là gì?
**Mức độ:** `Mid-level`

render là một hàm mount component vào test DOM và trả về một object chứa các tiện ích (getBy, queryBy). screen là một object toàn cục expose cùng các queries mà không cần destructure giá trị trả về của render. Sử dụng screen cải thiện tính dễ đọc và tránh phải query lại sau mỗi render. Ví dụ hiện đại: render(<App />) rồi screen.getByRole('button') thay vì const { getByRole } = render(<App />).

### #378. Làm thế nào để chờ một phần tử xuất hiện bất đồng bộ sau một fetch?
**Mức độ:** `Mid-level`

Sử dụng findBy, trả về một Promise và chờ phần tử xuất hiện (timeout mặc định 1000ms). Ví dụ: await screen.findByText('Data loaded'). Hoặc có thể sử dụng waitFor(() => expect(screen.getByText('Data')).toBeInTheDocument()). findBy được ưu tiên vì ngắn gọn và đúng chuẩn hơn. Không bao giờ sử dụng setTimeout hay các delay tùy ý khiến test chậm và dễ hỏng.

### #379. Sự khác biệt giữa userEvent và fireEvent trong React Testing Library là gì?
**Mức độ:** `Mid-level`

fireEvent là một lớp bọc mỏng quanh dispatchEvent của trình duyệt: nó kích hoạt đúng một event được chỉ định. userEvent mô phỏng toàn bộ một thao tác người dùng, nên một cú click cũng kích hoạt các event pointer và mouse và di chuyển focus, đồng thời nó từ chối click vào các phần tử bị ẩn hoặc gõ vào các trường bị disabled, giống hệt như một trình duyệt thật.

### #380. Làm thế nào để kiểm thử việc gửi form với userEvent?
**Mức độ:** `Mid-level`

Sử dụng userEvent.type() để điền các trường và userEvent.click() trên nút submit, hoặc trực tiếp kiểm thử event onSubmit với fireEvent.submit(form). Ví dụ: await userEvent.type(screen.getByLabelText('Email'), 'test@example.com'), sau đó await userEvent.click(screen.getByRole('button', { name: 'Submit' })). Tiếp theo xác minh rằng hàm onSubmit đã được gọi với dữ liệu đúng thông qua mock.

### #381. Làm thế nào để kiểm thử rằng một nút trở nên disabled trong quá trình yêu cầu async?
**Mức độ:** `Mid-level`

Mock hàm async để kiểm soát timing, click vào nút bằng userEvent.click(), sau đó xác minh ngay rằng nút đang disabled với expect(button).toBeDisabled(). Tiếp theo, resolve Promise đã mock và xác minh rằng nút trở lại enabled. Sử dụng Promise với resolve/reject thủ công để kiểm soát chính xác timing và kiểm thử các trạng thái trung gian.

### #382. Làm thế nào để kiểm thử tương tác bàn phím (ví dụ: phím Escape để đóng modal)?
**Mức độ:** `Mid-level`

Sử dụng userEvent.keyboard('{Escape}') để mô phỏng thực tế việc nhấn phím Escape. Hoặc có thể dùng fireEvent.keyDown(element, { key: 'Escape', code: 'Escape' }) cho test cơ bản hơn. userEvent.keyboard được ưu tiên vì nó mô phỏng chuỗi hoàn chỉnh keydown → keyup. Sau đó xác minh rằng modal không còn hiện diện với expect(screen.queryByRole('dialog')).not.toBeInTheDocument().

### #383. Tại sao cần await userEvent.click() trong các phiên bản gần đây của @testing-library/user-event?
**Mức độ:** `Mid-level`

Từ phiên bản 14, tất cả các phương thức userEvent đều là bất đồng bộ để mô phỏng tốt hơn thời gian tương tác thực của người dùng (độ trễ giữa keydown/keyup, focus/blur). Không sử dụng await có thể khiến các test vượt qua sai vì các assertion được thực thi trước khi tương tác hoàn tất. Luôn sử dụng await với userEvent.click(), userEvent.type(), userEvent.keyboard(), v.v.

### #384. Làm thế nào để mock useNavigate từ react-router-dom trong một test?
**Mức độ:** `Mid-level`

Tạo const navigate = vi.fn(), sau đó mock react-router-dom bằng một factory giữ lại các export thật và chỉ thay thế useNavigate: vi.mock('react-router-dom', async (importOriginal) => ({ ...(await importOriginal()), useNavigate: () => navigate })). Xác minh bằng expect(navigate).toHaveBeenCalledWith('/dashboard'). Việc giữ lại các export thật giúp MemoryRouter và Link vẫn hoạt động.

### #385. Làm thế nào để mock một lệnh gọi fetch API trong test component?
**Mức độ:** `Mid-level`

Sử dụng vi.spyOn (Vitest) hoặc jest.spyOn (Jest) trên global.fetch và trả về một Promise đã resolved với dữ liệu mock. Ví dụ: vi.spyOn(global, 'fetch').mockResolvedValue({ ok: true, json: async () => ({ data: 'test' }) }). Ngoài ra, bạn có thể sử dụng thư viện như msw (Mock Service Worker) để chặn các request ở cấp mạng một cách thực tế và dễ bảo trì hơn.

### #386. Trong Vitest, làm thế nào để thay thế mọi export của axios bằng mock cho tất cả các test trong một file?
**Mức độ:** `Mid-level`

vi.mock được hoist lên đầu file, nên mock được đăng ký trước khi bất kỳ lệnh import axios nào chạy. Khi không có factory, Vitest dùng file __mocks__/axios nếu có, nếu không thì tự động mock (automock) mọi export. vi.doMock không được hoist và bỏ sót các module đã được import, vi.mocked chỉ là một helper về kiểu của TypeScript, còn vi.spyOn cần tên phương thức.

### #387. Làm thế nào để xác minh rằng một hàm mock đã được gọi với các đối số cụ thể?
**Mức độ:** `Mid-level`

toHaveBeenCalledWith đạt nếu ít nhất một lần gọi đã nhận chính xác các đối số này, cách này rõ ràng và an toàn hơn việc tự đọc mockFn.mock.calls. Sử dụng toHaveBeenLastCalledWith hoặc toHaveBeenNthCalledWith(n, ...) để nhắm đến một lần gọi cụ thể, expect.objectContaining cho khớp một phần, và toHaveBeenCalledTimes(n) để kiểm tra số lần gọi.

### #388. Tại sao cần phải dọn dẹp mocks giữa các test?
**Mức độ:** `Mid-level`

Các hàm mock giữ lại lịch sử gọi (số lần gọi, đối số, kết quả) cho đến khi có gì đó xóa nó, nên một assertion như toHaveBeenCalledTimes(1) có thể đạt hoặc thất bại do một test trước đó. Jest giữ lịch sử theo mặc định: gọi jest.clearAllMocks() trong beforeEach hoặc đặt clearMocks: true trong config. Vitest hiện tại bật clearMocks theo mặc định; vi.clearAllMocks() làm điều tương tự một cách thủ công.

### #389. Làm thế nào để test một component sử dụng Context (ví dụ: AuthContext)?
**Mức độ:** `Mid-level`

Render component bên trong provider thật với các giá trị test thay vì mock useContext, để test sử dụng cùng cách kết nối như ứng dụng. Truyền tùy chọn wrapper cho render, ví dụ một wrapper trả về <AuthContext value={{ user: mockUser }}>{children}</AuthContext>, hoặc xây dựng một custom render thêm tất cả các provider của ứng dụng một lần.

### #390. Làm thế nào để test một custom hook một cách độc lập mà không cần tạo component?
**Mức độ:** `Mid-level`

Sử dụng renderHook từ @testing-library/react. Ví dụ: const { result } = renderHook(() => useCounter()). Sau đó truy cập các giá trị trả về qua result.current và kích hoạt hành động với act(() => result.current.increment()). Để test hooks với props thay đổi, sử dụng rerender({ newProp: value }). renderHook tự động xử lý việc re-render và các quy tắc của hooks.

### #391. Sự khác biệt giữa code coverage và feature coverage là gì?
**Mức độ:** `Mid-level`

Code coverage đo tỷ lệ phần trăm các dòng/nhánh được thực thi bởi test (chỉ số định lượng), trong khi feature coverage đo xem các hành vi quan trọng của người dùng có được test hay không (chỉ số định tính). Có 100% code coverage không đảm bảo tất cả các trường hợp sử dụng quan trọng đều được test. Ưu tiên coverage cho các user flows quan trọng thay vì nhắm tới 100% dòng code, vì điều đó có thể dẫn đến các test vô nghĩa.

### #392. Chiến lược tốt nhất cho integration test so với unit test trong React là gì?
**Mức độ:** `Mid-level`

Ưu tiên integration test kiểm tra nhiều component cùng nhau với các tương tác thực (user flows hoàn chỉnh), vì chúng phát hiện nhiều bug thực hơn và ít dễ vỡ khi refactoring. Unit test riêng lẻ hữu ích cho logic phức tạp (custom hooks, utils), nhưng test từng component riêng lẻ với mocks ở khắp nơi tạo ra các test dễ vỡ. React Testing Library tự nhiên khuyến khích integration test bằng cách test hành vi người dùng thay vì chi tiết implementation.
