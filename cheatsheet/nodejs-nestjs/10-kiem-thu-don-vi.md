# 10. Kiểm thử đơn vị

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#194** (`Junior`) — Vai trò của hàm describe() trong Jest là gì?
- **#195** (`Junior`) — Sự khác biệt giữa it() và test() trong Jest là gì?
- **#196** (`Junior`) — Nên dùng matcher nào của Jest để kiểm tra một giá trị bằng nghiêm ngặt (strict) với giá trị khác?
- **#197** (`Junior`) — Sự khác biệt giữa toEqual() và toStrictEqual() là gì?
- **#198** (`Junior`) — Làm thế nào để chạy code trước mỗi test trong một suite Jest?
- **#199** (`Junior`) — Dùng matcher nào để kiểm tra một hàm được gọi đúng N lần?
- **#200** (`Junior`) — Dùng matcher nào để kiểm tra một promise bị reject?
- **#201** (`Junior`) — Sự khác biệt giữa mock và spy trong Jest là gì?
- **#202** (`Junior`) — Làm thế nào để tạo mock cho một module hoàn chỉnh với Jest?
- **#203** (`Junior`) — Trong NestJS, làm thế nào để lấy một instance của test module?
- **#204** (`Junior`) — Làm thế nào để mock một provider trong test NestJS?
- **#205** (`Junior`) — Làm thế nào để test một controller NestJS với các dependency được mock?
- **#206** (`Junior`) — Dùng phương thức nào để kiểm tra các đối số được truyền vào một mock?
- **#207** (`Junior`) — Làm thế nào để định nghĩa giá trị trả về của một mock Jest?
- **#208** (`Junior`) — Code coverage thể hiện điều gì trong kiểm thử?
- **#209** (`Junior`) — Làm thế nào để tạo báo cáo coverage với Jest?
- **#210** (`Junior`) — TDD (Test-Driven Development) là gì?
- **#211** (`Junior`) — Đâu là best practice để đặt tên file test Jest?
- **#212** (`Junior`) — Làm thế nào để tạm thời bỏ qua (skip) một test trong Jest?
- **#213** (`Junior`) — Đâu là best practice để cấu trúc một unit test?

---

## Câu hỏi & Câu trả lời nhanh

### #194. Vai trò của hàm describe() trong Jest là gì?
**Mức độ:** `Junior`

Hàm describe() nhóm nhiều test liên quan lại với nhau trong một test suite. Nó cải thiện khả năng đọc bằng cách tổ chức các test theo tính năng hoặc component. Mỗi describe() có thể chứa nhiều it() hoặc test() để mô tả các hành vi riêng lẻ.

### #195. Sự khác biệt giữa it() và test() trong Jest là gì?
**Mức độ:** `Junior`

Không có sự khác biệt về chức năng giữa it() và test() trong Jest. Chúng là hai alias làm chính xác cùng một việc. Việc chọn cái nào hoàn toàn là vấn đề về phong cách và sở thích viết code. Một số người thích it() để có cú pháp BDD tự nhiên hơn, số khác thích test() để rõ ràng hơn.

### #196. Nên dùng matcher nào của Jest để kiểm tra một giá trị bằng nghiêm ngặt (strict) với giá trị khác?
**Mức độ:** `Junior`

Matcher toBe() kiểm tra sự bằng nhau nghiêm ngặt bằng toán tử === trong JavaScript. Đối với object, nó so sánh tham chiếu, nghĩa là hai object có cùng nội dung nhưng khác tham chiếu sẽ không bằng nhau. Để so sánh nội dung object, hãy dùng toEqual() thay thế.

### #197. Sự khác biệt giữa toEqual() và toStrictEqual() là gì?
**Mức độ:** `Junior`

toStrictEqual() nghiêm ngặt hơn toEqual(). Nó kiểm tra không chỉ nội dung object mà còn kiểm tra các thuộc tính undefined có được định nghĩa hay không, mảng có lỗ trống (hole) hay không, và kiểu class có khớp hay không. toEqual() bỏ qua các thuộc tính undefined và dễ dãi hơn khi so sánh object.

### #198. Làm thế nào để chạy code trước mỗi test trong một suite Jest?
**Mức độ:** `Junior`

Hàm beforeEach() cho phép chạy code trước mỗi test trong một suite. Nó hữu ích để khởi tạo dữ liệu test, tạo mock hoặc thiết lập môi trường. Code trong beforeEach() chạy trước mỗi it() hoặc test() của suite describe().

### #199. Dùng matcher nào để kiểm tra một hàm được gọi đúng N lần?
**Mức độ:** `Junior`

Matcher toHaveBeenCalledTimes(N) kiểm tra rằng một hàm mock hoặc spy được gọi đúng N lần. Nó hữu ích để xác nhận các dependency được sử dụng đúng cách và các hàm không bị gọi quá nhiều hoặc quá ít lần.

### #200. Dùng matcher nào để kiểm tra một promise bị reject?
**Mức độ:** `Junior`

Matcher rejects kiểm tra rằng một promise bị reject. Nó phải được dùng với await hoặc return trong test. Ví dụ: await expect(promise).rejects.toThrow(). Đây là đối lập của resolves, vốn kiểm tra một promise được resolve thành công.

### #201. Sự khác biệt giữa mock và spy trong Jest là gì?
**Mức độ:** `Junior`

Mock thay thế hoàn toàn một hàm bằng một implementation giả, trong khi spy quan sát một hàm thực và ghi lại các lần gọi mà không thay đổi hành vi của nó. Spy cho phép kiểm tra xem một hàm có được gọi hay không trong khi vẫn giữ logic gốc. Mock được tạo bằng jest.fn(), spy bằng jest.spyOn().

### #202. Làm thế nào để tạo mock cho một module hoàn chỉnh với Jest?
**Mức độ:** `Junior`

Hàm jest.mock() tạo một mock tự động cho toàn bộ module. Nó phải được gọi ở cấp file, trước các import. Khi đó Jest sẽ thay thế tất cả các hàm được export bằng mock. Có thể cung cấp một factory function để tùy chỉnh các mock.

### #203. Trong NestJS, làm thế nào để lấy một instance của test module?
**Mức độ:** `Junior`

Test.createTestingModule() là phương thức của NestJS để tạo một test module. Nó cho phép xây dựng một application context cô lập với các dependency được mock. Sau khi biên dịch bằng compile(), các provider có thể được lấy bằng get(). Đây là nền tảng của tất cả unit test NestJS.

### #204. Làm thế nào để mock một provider trong test NestJS?
**Mức độ:** `Junior`

Để mock một provider NestJS, hãy dùng phương thức overrideProvider() trong Test.createTestingModule(). Nó cho phép thay thế một provider hiện có bằng một mock tùy chỉnh với useValue, useFactory hoặc useClass. Điều này tránh việc khởi tạo các dependency thực như kết nối cơ sở dữ liệu trong unit test.

### #205. Làm thế nào để test một controller NestJS với các dependency được mock?
**Mức độ:** `Junior`

Để test một controller, hãy tạo một TestingModule bằng Test.createTestingModule(), override các provider phụ thuộc bằng mock, rồi lấy controller bằng module.get(). Sau đó bạn có thể gọi các phương thức của controller và kiểm tra kết quả bằng các matcher Jest tiêu chuẩn.

### #206. Dùng phương thức nào để kiểm tra các đối số được truyền vào một mock?
**Mức độ:** `Junior`

Matcher toHaveBeenCalledWith() kiểm tra rằng mock được gọi với các đối số cụ thể. Nó so sánh các đối số được truyền vào với các đối số mong đợi. Để chỉ kiểm tra lần gọi cuối, dùng toHaveBeenLastCalledWith(). Để kiểm tra một lần gọi cụ thể trong nhiều lần, dùng toHaveBeenNthCalledWith().

### #207. Làm thế nào để định nghĩa giá trị trả về của một mock Jest?
**Mức độ:** `Junior`

Phương thức mockReturnValue() định nghĩa giá trị mà mock sẽ trả về ở mỗi lần gọi. Đối với promise, dùng mockResolvedValue(). Để trả về các giá trị khác nhau ở mỗi lần gọi, dùng mockReturnValueOnce(). Để mô phỏng một lỗi, dùng mockRejectedValue().

### #208. Code coverage thể hiện điều gì trong kiểm thử?
**Mức độ:** `Junior`

Code coverage đo phần trăm code được thực thi bởi các test. Nó bao gồm nhiều chỉ số: lines (số dòng được thực thi), statements (số câu lệnh được thực thi), branches (các nhánh điều kiện được kiểm thử) và functions (số hàm được gọi). Coverage cao cho thấy phần lớn code đã được kiểm thử, nhưng không đảm bảo chất lượng của test.

### #209. Làm thế nào để tạo báo cáo coverage với Jest?
**Mức độ:** `Junior`

Để tạo báo cáo coverage, hãy chạy Jest với tùy chọn --coverage. Việc này tạo ra thư mục coverage/ với các báo cáo HTML chi tiết. Bạn cũng có thể cấu hình collectCoverageFrom trong jest.config để chỉ định các file cần phân tích, và coverageThreshold để định nghĩa các ngưỡng tối thiểu bắt buộc.

### #210. TDD (Test-Driven Development) là gì?
**Mức độ:** `Junior`

TDD là một phương pháp luận trong đó test được viết TRƯỚC code production. Chu trình là: Red (viết một test thất bại), Green (viết code tối thiểu để test pass), Refactor (cải thiện code mà không làm hỏng test). Điều này đảm bảo code có thể kiểm thử và đáp ứng các yêu cầu.

### #211. Đâu là best practice để đặt tên file test Jest?
**Mức độ:** `Junior`

Quy ước tiêu chuẩn là đặt tên file test với hậu tố .spec.ts hoặc .test.ts, đặt cạnh file được kiểm thử. Ví dụ, user.service.ts sẽ có user.service.spec.ts. NestJS mặc định ưu tiên .spec.ts. Điều này cho phép Jest tự động phát hiện các test và giúp việc điều hướng trong dự án dễ dàng hơn.

### #212. Làm thế nào để tạm thời bỏ qua (skip) một test trong Jest?
**Mức độ:** `Junior`

Để tạm thời bỏ qua một test, dùng it.skip() hoặc test.skip(). Test sẽ hiển thị là skipped trong kết quả nhưng không được thực thi. Bạn cũng có thể dùng describe.skip() để bỏ qua cả một suite. Ngược lại, it.only() cho phép chỉ chạy đúng test cụ thể đó trong quá trình phát triển.

### #213. Đâu là best practice để cấu trúc một unit test?
**Mức độ:** `Junior`

Cấu trúc AAA (Arrange-Act-Assert) được khuyến nghị nhất. Arrange: chuẩn bị dữ liệu và mock. Act: thực thi hàm được kiểm thử. Assert: kiểm tra kết quả. Cấu trúc này giúp các test dễ đọc và dễ bảo trì. Mỗi test nên kiểm thử MỘT hành vi duy nhất và độc lập với các test khác.
