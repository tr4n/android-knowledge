# 24. Eloquent Advanced

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#473** (`Senior`) — Local scope trong Eloquent là gì?
- **#474** (`Senior`) — Làm thế nào để định nghĩa một local scope tên 'active' trong một model Eloquent?
- **#475** (`Senior`) — Global scope trong Eloquent là gì?
- **#476** (`Senior`) — Làm thế nào để tạm thời loại bỏ một global scope khỏi một truy vấn?
- **#477** (`Senior`) — Model observer trong Laravel là gì?
- **#478** (`Senior`) — Sự khác biệt giữa sự kiện 'creating' và 'created' trong một observer là gì?
- **#479** (`Senior`) — Phương thức collection nào của Eloquent cho phép nhóm các phần tử theo một khóa cho trước?
- **#480** (`Senior`) — Lợi ích chính của việc sử dụng global scope thay vì ràng buộc WHERE trong mỗi truy vấn là gì?
- **#481** (`Senior`) — Sự khác biệt giữa model observer và event listener là gì?
- **#482** (`Senior`) — Làm thế nào để truyền một tham số cho một local scope?
- **#483** (`Senior`) — Phương thức collection nào cho phép trích xuất chỉ một số cột nhất định từ một collection model?
- **#484** (`Senior`) — Custom cast trong Eloquent là gì?
- **#485** (`Senior`) — Khi nào nên dùng custom cast thay vì accessor?
- **#486** (`Senior`) — Làm thế nào để ngăn một sự kiện observer xảy ra?
- **#487** (`Senior`) — Phương thức collection nào cho phép biến đổi từng phần tử trong khi vẫn giữ nguyên khóa?
- **#488** (`Senior`) — Cast gốc nào tự động mã hóa một giá trị trong cơ sở dữ liệu?
- **#489** (`Senior`) — Làm thế nào để kết hợp nhiều local scope trong cùng một truy vấn?
- **#490** (`Senior`) — Đâu là cách làm tốt nhất để tránh các vấn đề N+1 với local scope?
- **#491** (`Senior`) — Làm thế nào để đăng ký một observer cho một model?
- **#492** (`Senior`) — Phương thức collection nào cho phép kiểm tra xem tất cả các phần tử có thỏa mãn một điều kiện không?
- **#493** (`Senior`) — Làm thế nào để tạo một custom cast nhận các tham số cấu hình?
- **#494** (`Senior`) — Sự khác biệt giữa withoutEvents và các phương thức saveQuietly hoặc deleteQuietly là gì?
- **#495** (`Senior`) — Làm thế nào để tối ưu hiệu suất khi sử dụng global scope với các join phức tạp?
- **#496** (`Senior`) — Nên áp dụng chiến lược nào để kiểm thử observer trong unit test của Laravel?

---

## Câu hỏi & Câu trả lời nhanh

### #473. Local scope trong Eloquent là gì?
**Mức độ:** `Senior`

Local scope cho phép định nghĩa các ràng buộc truy vấn có thể tái sử dụng trong model. Chúng được khai báo với tiền tố scope và được gọi mà không cần tiền tố đó. Cách tiếp cận này cải thiện khả năng đọc của mã và tránh việc lặp lại logic lọc trong toàn bộ ứng dụng.

### #474. Làm thế nào để định nghĩa một local scope tên 'active' trong một model Eloquent?
**Mức độ:** `Senior`

Một local scope được định nghĩa với tiền tố scope theo sau là tên ở dạng PascalCase. Phương thức nhận đối tượng query builder và trả về chính đối tượng đã được sửa đổi đó. Sau đó scope được gọi không cần tiền tố, ở dạng camelCase, trực tiếp trên query builder.

### #475. Global scope trong Eloquent là gì?
**Mức độ:** `Senior`

Một global scope tự động áp dụng một ràng buộc cho tất cả các truy vấn của một model. Nó được đăng ký trong phương thức boot của model và triển khai interface Scope. Tính năng này hữu ích cho các bộ lọc có hệ thống như soft delete hoặc multi-tenancy.

### #476. Làm thế nào để tạm thời loại bỏ một global scope khỏi một truy vấn?
**Mức độ:** `Senior`

Phương thức withoutGlobalScope cho phép vô hiệu hóa một global scope cụ thể cho một truy vấn nhất định. Chỉ cần truyền tên class của scope làm tham số. Để loại bỏ tất cả global scope, dùng withoutGlobalScopes mà không có đối số.

### #477. Model observer trong Laravel là gì?
**Mức độ:** `Senior`

Một observer nhóm logic nghiệp vụ liên quan đến các sự kiện vòng đời của một model vào một class chuyên dụng. Nó lắng nghe các sự kiện như creating, updating, deleting và thực thi mã tùy chỉnh. Cách tiếp cận này tập trung hóa logic và giữ cho model nhẹ nhàng.

### #478. Sự khác biệt giữa sự kiện 'creating' và 'created' trong một observer là gì?
**Mức độ:** `Senior`

Sự kiện creating được kích hoạt trước khi chèn vào cơ sở dữ liệu và cho phép sửa đổi các thuộc tính hoặc hủy thao tác. Sự kiện created được kích hoạt sau khi chèn, khi bản ghi đã có ID. Dùng creating để xác thực hoặc sửa đổi, created cho các hành động sau khi chèn như thông báo.

### #479. Phương thức collection nào của Eloquent cho phép nhóm các phần tử theo một khóa cho trước?
**Mức độ:** `Senior`

Phương thức groupBy sắp xếp các phần tử của collection thành các nhóm dựa trên một khóa được chỉ định. Nó trả về một collection của các collection, trong đó mỗi khóa tương ứng với một giá trị duy nhất của trường được nhóm. Phương thức này đặc biệt hữu ích để tạo các cấu trúc dữ liệu được tổ chức theo danh mục hoặc ngày.

### #480. Lợi ích chính của việc sử dụng global scope thay vì ràng buộc WHERE trong mỗi truy vấn là gì?
**Mức độ:** `Senior`

Một global scope đảm bảo ràng buộc được áp dụng tự động cho tất cả các truy vấn mà không cần can thiệp thủ công. Điều này loại bỏ rủi ro quên sót và tập trung hóa logic lọc. Ví dụ, trong một hệ thống multi-tenant, global scope đảm bảo mỗi truy vấn chỉ trả về dữ liệu của tenant hiện tại mà không cần mã lặp lại.

### #481. Sự khác biệt giữa model observer và event listener là gì?
**Mức độ:** `Senior`

Một observer dành riêng cho một model và lắng nghe tất cả các sự kiện của nó trong một class chuyên dụng, mang lại tổ chức tập trung. Một event listener có thể lắng nghe bất kỳ sự kiện nào của ứng dụng và cần đăng ký tường minh trong EventServiceProvider. Observer được ưu tiên cho logic nghiệp vụ liên quan đến model, listener cho các mối quan tâm xuyên suốt.

### #482. Làm thế nào để truyền một tham số cho một local scope?
**Mức độ:** `Senior`

Một local scope có thể nhận các tham số bổ sung sau đối tượng query builder. Chữ ký phương thức trở thành scopeName với builder là tham số đầu tiên và các đối số tùy chỉnh theo sau. Khi gọi, các tham số này được truyền trực tiếp cho phương thức scope mà không có tiền tố.

### #483. Phương thức collection nào cho phép trích xuất chỉ một số cột nhất định từ một collection model?
**Mức độ:** `Senior`

Phương thức pluck trích xuất các giá trị từ một cột được chỉ định và trả về một collection đơn giản gồm các giá trị đó. Nó cũng có thể nhận tham số thứ hai để dùng một cột khác làm khóa. Phương thức này rất hữu ích để nhanh chóng tạo danh sách giá trị hoặc mảng kết hợp.

### #484. Custom cast trong Eloquent là gì?
**Mức độ:** `Senior`

Một custom cast là một class triển khai interface CastsAttributes và định nghĩa logic biến đổi giữa cơ sở dữ liệu và ứng dụng. Nó cho phép tạo các chuyển đổi phức tạp có thể tái sử dụng vượt ra ngoài các cast gốc. Cách tiếp cận này tập trung hóa logic biến đổi và tạo thuận lợi cho việc bảo trì.

### #485. Khi nào nên dùng custom cast thay vì accessor?
**Mức độ:** `Senior`

Một custom cast được ưu tiên khi việc biến đổi là hai chiều và có thể tái sử dụng trên nhiều model. Accessor phù hợp cho các biến đổi một chiều đơn giản hoặc dành riêng cho một model. Cast tự động xử lý việc serialize và deserialize, trong khi accessor chỉ biến đổi việc đọc.

### #486. Làm thế nào để ngăn một sự kiện observer xảy ra?
**Mức độ:** `Senior`

Trong một phương thức observer được kích hoạt trước hành động, trả về false sẽ hủy thao tác. Ví dụ, trong creating hoặc updating, trả về false ngăn việc lưu. Kỹ thuật này cho phép triển khai xác thực nghiệp vụ hoặc kiểm tra ủy quyền ở cấp độ model.

### #487. Phương thức collection nào cho phép biến đổi từng phần tử trong khi vẫn giữ nguyên khóa?
**Mức độ:** `Senior`

Phương thức map biến đổi từng phần tử của collection thông qua một closure và trả về một collection mới giữ nguyên các khóa ban đầu. Nó lý tưởng để áp dụng một biến đổi cho tất cả các phần tử mà không thay đổi cấu trúc collection. Để đánh chỉ mục lại các khóa theo số, dùng values sau map.

### #488. Cast gốc nào tự động mã hóa một giá trị trong cơ sở dữ liệu?
**Mức độ:** `Senior`

Cast encrypted tự động mã hóa dữ liệu khi lưu và giải mã khi đọc. Nó sử dụng application key của Laravel để mã hóa. Cách tiếp cận này lý tưởng để bảo vệ dữ liệu nhạy cảm như token hoặc thông tin cá nhân mà không cần xử lý mã hóa thủ công.

### #489. Làm thế nào để kết hợp nhiều local scope trong cùng một truy vấn?
**Mức độ:** `Senior`

Local scope được nối chuỗi đơn giản bằng cách gọi nhiều phương thức scope liên tiếp trên query builder. Mỗi scope sửa đổi truy vấn và trả về builder để cho phép nối chuỗi. Cách tiếp cận fluent này cho phép xây dựng các truy vấn phức tạp theo cách dễ đọc và dễ bảo trì.

### #490. Đâu là cách làm tốt nhất để tránh các vấn đề N+1 với local scope?
**Mức độ:** `Senior`

Kết hợp local scope với eager loading qua with đảm bảo các quan hệ được tải hiệu quả. Scope có thể được áp dụng cho các quan hệ trong closure của with để lọc dữ liệu liên kết. Cách tiếp cận này duy trì hiệu suất đồng thời tận dụng khả năng tái sử dụng của scope.

### #491. Làm thế nào để đăng ký một observer cho một model?
**Mức độ:** `Senior`

Một observer được đăng ký trong phương thức boot của một service provider bằng cách gọi Model::observe với class observer. Nên dùng EventServiceProvider để tập trung hóa tất cả các đăng ký. Cách tiếp cận này đảm bảo observer được tải khi khởi động ứng dụng.

### #492. Phương thức collection nào cho phép kiểm tra xem tất cả các phần tử có thỏa mãn một điều kiện không?
**Mức độ:** `Senior`

Phương thức every xác minh rằng tất cả các phần tử của collection thỏa mãn điều kiện được định nghĩa trong closure. Nó chỉ trả về true nếu tất cả các phần tử vượt qua bài kiểm tra. Phương thức này hữu ích để xác thực rằng toàn bộ collection đáp ứng một tiêu chí trước khi tiến hành một thao tác.

### #493. Làm thế nào để tạo một custom cast nhận các tham số cấu hình?
**Mức độ:** `Senior`

Một custom cast có thể nhận các tham số thông qua constructor của nó. Khi khai báo cast trong model, truyền các đối số sau dấu hai chấm. Class cast nhận các tham số này trong constructor và có thể dùng chúng trong các phương thức get và set để tùy chỉnh hành vi.

### #494. Sự khác biệt giữa withoutEvents và các phương thức saveQuietly hoặc deleteQuietly là gì?
**Mức độ:** `Senior`

Phương thức withoutEvents vô hiệu hóa tất cả các sự kiện cho một khối mã thông qua một closure, có thể ảnh hưởng đến nhiều thao tác. Các phương thức saveQuietly và deleteQuietly chỉ vô hiệu hóa sự kiện cho thao tác cụ thể trên một instance. Dùng saveQuietly cho các thao tác đơn lẻ, withoutEvents cho các thao tác hàng loạt.

### #495. Làm thế nào để tối ưu hiệu suất khi sử dụng global scope với các join phức tạp?
**Mức độ:** `Senior`

Sử dụng index trên các cột được global scope tham chiếu và ưu tiên các ràng buộc WHERE đơn giản. Đối với các join phức tạp, cân nhắc vô hiệu hóa scope bằng withoutGlobalScope và áp dụng thủ công logic đã tối ưu. Phân tích query log và EXPLAIN để xác định các điểm nghẽn và điều chỉnh chiến lược lập chỉ mục.

### #496. Nên áp dụng chiến lược nào để kiểm thử observer trong unit test của Laravel?
**Mức độ:** `Senior`

Sử dụng Event::fake để vô hiệu hóa các sự kiện và xác minh rằng chúng đã được kích hoạt bằng Event::assertDispatched. Để kiểm thử logic của observer trực tiếp, khởi tạo observer và gọi các phương thức của nó thủ công với các model kiểm thử. Mock các phụ thuộc bên ngoài để cô lập logic của observer và đảm bảo các bài kiểm thử nhanh và đáng tin cậy.
