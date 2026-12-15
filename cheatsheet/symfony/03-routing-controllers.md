# 03. Routing & Controllers

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#46** (`Junior`) — Thuộc tính PHP nào nên được dùng để định nghĩa một route trong controller Symfony 7?
- **#47** (`Junior`) — Làm thế nào để định nghĩa một tham số route động trong Symfony?
- **#48** (`Junior`) — Đối tượng Symfony nào đại diện cho HTTP request đến?
- **#49** (`Junior`) — Làm thế nào để giới hạn một route cho một HTTP method cụ thể?
- **#50** (`Junior`) — Làm thế nào để trả về một response JSON từ một controller Symfony?
- **#51** (`Junior`) — Làm thế nào để thêm một ràng buộc kiểu cho một tham số route?
- **#52** (`Junior`) — Làm thế nào để redirect đến một route khác trong controller?
- **#53** (`Junior`) — Làm thế nào để định nghĩa giá trị mặc định cho một tham số route tùy chọn?
- **#54** (`Junior`) — Làm thế nào để lấy một tham số query GET trong controller?
- **#55** (`Junior`) — Mục đích của tham số name trong attribute #[Route] là gì?
- **#56** (`Junior`) — Làm thế nào để định nghĩa một tiền tố route chung cho tất cả các phương thức của một controller?
- **#57** (`Junior`) — Sự khác biệt giữa redirect() và redirectToRoute() trong một controller là gì?
- **#58** (`Junior`) — Làm thế nào để truy cập dữ liệu POST của form trong một controller?
- **#59** (`Junior`) — Mã trạng thái HTTP nào được trả về mặc định với một đối tượng Response?
- **#60** (`Junior`) — Làm thế nào để tạo một URL đến một route từ một controller?
- **#61** (`Junior`) — Làm thế nào để lấy nội dung JSON thô từ phần thân của một request?
- **#62** (`Junior`) — Làm thế nào để định nghĩa một route với nhiều phân đoạn động?
- **#63** (`Junior`) — Làm thế nào để trả về một phản hồi với mã trạng thái HTTP tùy chỉnh?
- **#64** (`Junior`) — Sử dụng thuộc tính nào để tự động ánh xạ body JSON sang một đối tượng DTO?
- **#65** (`Junior`) — Làm thế nào để định nghĩa độ ưu tiên của route khi nhiều route khớp với cùng một URL?

---

## Câu hỏi & Câu trả lời nhanh

### #46. Thuộc tính PHP nào nên được dùng để định nghĩa một route trong controller Symfony 7?
**Mức độ:** `Junior`

Thuộc tính #[Route] từ namespace Symfony\Component\Routing\Attribute là phương pháp được khuyến nghị để định nghĩa route trong Symfony 7. Nó thay thế các annotation Doctrine vốn yêu cầu comment đặc biệt. Các thuộc tính PHP gốc cung cấp khả năng tích hợp IDE tốt hơn và xác thực tại thời điểm biên dịch.

### #47. Làm thế nào để định nghĩa một tham số route động trong Symfony?
**Mức độ:** `Junior`

Các tham số route được định nghĩa bằng dấu ngoặc nhọn trong đường dẫn route, ví dụ {id}. Tham số này sau đó được tự động đưa vào làm đối số cho phương thức controller có cùng tên. Quy ước này cho phép liên kết tự động giữa URL và các tham số của controller.

### #48. Đối tượng Symfony nào đại diện cho HTTP request đến?
**Mức độ:** `Junior`

Lớp Request từ namespace Symfony\Component\HttpFoundation đóng gói toàn bộ dữ liệu của HTTP request: tham số GET/POST, cookie, header, tệp được tải lên. Nó có thể được tự động đưa vào các phương thức controller nhờ cơ chế autowiring của Symfony.

### #49. Làm thế nào để giới hạn một route cho một HTTP method cụ thể?
**Mức độ:** `Junior`

Tham số methods của attribute #[Route] cho phép chỉ định các HTTP method được chấp nhận dưới dạng một mảng. Ví dụ, methods: ['POST'] giới hạn route chỉ cho các request POST. Điều này cho phép tạo các route RESTful có cùng đường dẫn nhưng method khác nhau.

### #50. Làm thế nào để trả về một response JSON từ một controller Symfony?
**Mức độ:** `Junior`

Lớp JsonResponse từ namespace HttpFoundation cho phép trả về dữ liệu ở định dạng JSON. Nó tự động tuần tự hóa mảng và đối tượng PHP thành JSON và đặt Content-Type phù hợp. Controller kế thừa từ AbstractController, điều này cũng cho phép sử dụng trực tiếp phương thức helper json().

### #51. Làm thế nào để thêm một ràng buộc kiểu cho một tham số route?
**Mức độ:** `Junior`

Tham số requirements của attribute #[Route] cho phép định nghĩa các biểu thức chính quy để xác thực tham số. Ví dụ, requirements: ['id' => '\d+'] đảm bảo tham số id chỉ chứa chữ số. Nếu ràng buộc không được đáp ứng, Symfony trả về lỗi 404.

### #52. Làm thế nào để redirect đến một route khác trong controller?
**Mức độ:** `Junior`

Phương thức redirectToRoute() được kế thừa từ AbstractController tạo ra một redirect HTTP đến một route có tên. Nó nhận tên route và tùy chọn một mảng tham số. Theo mặc định, nó thực hiện redirect 302 (tạm thời), nhưng mã trạng thái có thể được tùy chỉnh.

### #53. Làm thế nào để định nghĩa giá trị mặc định cho một tham số route tùy chọn?
**Mức độ:** `Junior`

Tham số defaults của attribute #[Route] cho phép chỉ định các giá trị mặc định cho các tham số route. Ngoài ra, bạn có thể định nghĩa giá trị mặc định trực tiếp trong chữ ký của phương thức PHP. Cả hai cách tiếp cận đều hoạt động, nhưng defaults rõ ràng hơn cho việc cấu hình route.

### #54. Làm thế nào để lấy một tham số query GET trong controller?
**Mức độ:** `Junior`

Đối tượng Request có một thuộc tính query là một ParameterBag chứa các tham số GET. Phương thức get() lấy một giá trị với giá trị mặc định tùy chọn. Bạn cũng có thể dùng attribute #[MapQueryParameter] để inject trực tiếp các tham số vào các đối số của phương thức.

### #55. Mục đích của tham số name trong attribute #[Route] là gì?
**Mức độ:** `Junior`

Tham số name định nghĩa một định danh duy nhất cho route, được dùng để tạo URL với Router hoặc hàm Twig path(). Nếu không có tên rõ ràng, Symfony tự động tạo một tên dựa trên controller và phương thức. Tên route cho phép tách rời URL khỏi mã ứng dụng.

### #56. Làm thế nào để định nghĩa một tiền tố route chung cho tất cả các phương thức của một controller?
**Mức độ:** `Junior`

Attribute #[Route] có thể được đặt ở cấp độ lớp để định nghĩa một tiền tố chung. Tất cả các route được định nghĩa trên các phương thức của controller này sẽ kế thừa tiền tố đó. Cách tiếp cận này cho phép nhóm các route một cách logic và tránh lặp lại trong mỗi phương thức.

### #57. Sự khác biệt giữa redirect() và redirectToRoute() trong một controller là gì?
**Mức độ:** `Junior`

Phương thức redirect() chấp nhận một URL tuyệt đối hoặc tương đối làm tham số và thực hiện chuyển hướng HTTP đến URL đó. Phương thức redirectToRoute() chấp nhận một tên route và tự động tạo URL tương ứng trước khi chuyển hướng. Nên dùng redirectToRoute() cho các route nội bộ vì nó cho phép thay đổi URL mà không cần sửa đổi mã.

### #58. Làm thế nào để truy cập dữ liệu POST của form trong một controller?
**Mức độ:** `Junior`

Đối tượng Request có một thuộc tính request là một ParameterBag chứa dữ liệu POST. Phương thức all() trả về tất cả các tham số dưới dạng mảng, trong khi get() lấy một giá trị cụ thể. Đối với các form Symfony, tốt hơn nên dùng thành phần Form vốn tự động xử lý việc kiểm tra hợp lệ.

### #59. Mã trạng thái HTTP nào được trả về mặc định với một đối tượng Response?
**Mức độ:** `Junior`

Theo mặc định, lớp Response trả về mã trạng thái 200 (OK) cho biết yêu cầu đã thành công. Mã trạng thái có thể được thay đổi qua tham số thứ hai của constructor hoặc bằng phương thức setStatusCode(). Mã 2xx biểu thị thành công, 3xx chuyển hướng, 4xx lỗi phía client, 5xx lỗi phía server.

### #60. Làm thế nào để tạo một URL đến một route từ một controller?
**Mức độ:** `Junior`

Phương thức generateUrl() được kế thừa từ AbstractController tạo một URL đến một route có tên. Nó nhận tên route và một mảng tham số tùy chọn. Theo mặc định, nó tạo một URL tương đối, nhưng tham số thứ ba cho phép tạo một URL tuyệt đối với UrlGeneratorInterface::ABSOLUTE_URL.

### #61. Làm thế nào để lấy nội dung JSON thô từ phần thân của một request?
**Mức độ:** `Junior`

Phương thức getContent() của đối tượng Request trả về phần thân thô của request. Đối với JSON, sau đó bạn cần giải mã bằng json_decode(). Phương thức toArray() là một cách viết tắt trả về trực tiếp nội dung JSON đã giải mã dưới dạng mảng PHP, nếu Content-Type là application/json.

### #62. Làm thế nào để định nghĩa một route với nhiều phân đoạn động?
**Mức độ:** `Junior`

Route có thể chứa nhiều tham số động trong dấu ngoặc nhọn. Mỗi tham số trở thành một đối số của phương thức controller. Thứ tự các tham số trong URL không cần khớp với thứ tự các đối số của phương thức, Symfony khớp chúng theo tên.

### #63. Làm thế nào để trả về một phản hồi với mã trạng thái HTTP tùy chỉnh?
**Mức độ:** `Junior`

Hàm khởi tạo Response nhận ba tham số: nội dung, mã trạng thái và headers. Đối với JsonResponse, tham số thứ hai cũng là mã trạng thái. Lớp Response có các hằng số cho các mã phổ biến như HTTP_CREATED (201), HTTP_NOT_FOUND (404), HTTP_NO_CONTENT (204).

### #64. Sử dụng thuộc tính nào để tự động ánh xạ body JSON sang một đối tượng DTO?
**Mức độ:** `Junior`

Thuộc tính #[MapRequestPayload] từ Symfony 6.3+ cho phép tự động giải tuần tự hóa body JSON của request thành một đối tượng DTO. Nó sử dụng Serializer ở bên trong và hỗ trợ xác thực tự động với các ràng buộc của Validator. Điều này đơn giản hóa đáng kể việc xử lý API JSON.

### #65. Làm thế nào để định nghĩa độ ưu tiên của route khi nhiều route khớp với cùng một URL?
**Mức độ:** `Junior`

Tham số priority của thuộc tính #[Route] cho phép định nghĩa thứ tự khớp của các route. Độ ưu tiên cao hơn nghĩa là route sẽ được kiểm tra trước. Theo mặc định, các route có độ ưu tiên là 0. Cơ chế này hữu ích khi một route có tham số có thể che khuất một route tĩnh.
