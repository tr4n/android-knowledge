# 05. Kiến thức cơ bản về Doctrine ORM

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#86** (`Junior`) — Doctrine ORM trong ngữ cảnh của Symfony là gì?
- **#87** (`Junior`) — Attribute PHP 8 nào nên được dùng để khai báo một class là entity của Doctrine?
- **#88** (`Junior`) — Làm thế nào để định nghĩa một cột tự động tăng làm primary key trong một entity Doctrine?
- **#89** (`Junior`) — Sự khác biệt giữa persist() và flush() trong EntityManager là gì?
- **#90** (`Junior`) — Attribute nào nên được dùng để ánh xạ một thuộc tính string tới một cột VARCHAR trong Doctrine?
- **#91** (`Junior`) — Làm thế nào để lấy một entity theo định danh của nó bằng Doctrine Repository?
- **#92** (`Junior`) — Nên sử dụng phương thức repository nào để lấy các entity dựa trên nhiều tiêu chí?
- **#93** (`Junior`) — Làm thế nào để xóa một entity khỏi cơ sở dữ liệu bằng EntityManager?
- **#94** (`Junior`) — DQL (Doctrine Query Language) là gì?
- **#95** (`Junior`) — Làm thế nào để tạo một truy vấn DQL đơn giản để lấy tất cả người dùng đang hoạt động?
- **#96** (`Junior`) — Lợi thế chính của QueryBuilder so với DQL là gì?
- **#97** (`Junior`) — Làm thế nào để tạo một QueryBuilder từ một Repository của Doctrine?
- **#98** (`Junior`) — Làm thế nào để định nghĩa một mối quan hệ ManyToOne giữa hai entity của Doctrine?
- **#99** (`Junior`) — Nên dùng loại collection nào cho phía OneToMany của một mối quan hệ Doctrine?
- **#100** (`Junior`) — Sự khác biệt giữa mối quan hệ một chiều và hai chiều là gì?
- **#101** (`Junior`) — Làm thế nào để thêm mệnh đề WHERE với named parameter trong QueryBuilder?
- **#102** (`Junior`) — Làm thế nào để thực thi một truy vấn QueryBuilder và lấy kết quả?
- **#103** (`Junior`) — Làm thế nào để định nghĩa một mối quan hệ ManyToMany giữa hai entity Doctrine?
- **#104** (`Junior`) — Làm thế nào để cập nhật một entity hiện có với Doctrine?
- **#105** (`Junior`) — Lazy loading trong Doctrine là gì và khi nào nó xảy ra?
- **#106** (`Junior`) — Làm thế nào để thực hiện một join với QueryBuilder để tải một mối quan hệ?
- **#107** (`Junior`) — Làm thế nào để định nghĩa một cột nullable trong một entity Doctrine?
- **#108** (`Junior`) — Nên dùng lệnh Symfony nào để tạo một migration sau khi sửa đổi một entity?
- **#109** (`Junior`) — Làm thế nào để định nghĩa một Repository tùy chỉnh cho một entity Doctrine?
- **#110** (`Junior`) — Làm thế nào để lấy tất cả các entity từ một Repository Doctrine?

---

## Câu hỏi & Câu trả lời nhanh

### #86. Doctrine ORM trong ngữ cảnh của Symfony là gì?
**Mức độ:** `Junior`

Doctrine ORM là một Object-Relational Mapper cho phép thao tác dữ liệu cơ sở dữ liệu thông qua các đối tượng PHP. Nó trừu tượng hóa các truy vấn SQL bằng cách cung cấp một lớp đối tượng, giúp mã dễ bảo trì hơn và có thể di chuyển giữa các hệ quản trị cơ sở dữ liệu khác nhau. Đây là ORM mặc định được khuyến nghị với Symfony.

### #87. Attribute PHP 8 nào nên được dùng để khai báo một class là entity của Doctrine?
**Mức độ:** `Junior`

Attribute #[ORM\Entity] được dùng để báo cho Doctrine biết rằng một class PHP là một entity được ánh xạ tới một bảng cơ sở dữ liệu. Attribute này thay thế các annotations dựa trên comment và là một phần của namespace Doctrine\ORM\Mapping. Nó có thể được kết hợp với repositoryClass để chỉ định một repository tùy chỉnh.

### #88. Làm thế nào để định nghĩa một cột tự động tăng làm primary key trong một entity Doctrine?
**Mức độ:** `Junior`

Để định nghĩa một primary key tự động tăng, cần kết hợp hai attributes: #[ORM\Id] để đánh dấu thuộc tính là định danh, và #[ORM\GeneratedValue] để chỉ ra rằng giá trị sẽ được cơ sở dữ liệu tạo tự động. Chiến lược mặc định là AUTO, sẽ chọn phương pháp phù hợp tùy theo DBMS.

### #89. Sự khác biệt giữa persist() và flush() trong EntityManager là gì?
**Mức độ:** `Junior`

persist() đánh dấu một entity mới để được Doctrine theo dõi và lên lịch chèn nó, nhưng không thực thi bất kỳ truy vấn SQL nào. flush() đồng bộ hóa tất cả các entity được quản lý với cơ sở dữ liệu bằng cách thực thi các truy vấn SQL cần thiết (INSERT, UPDATE, DELETE). Sự tách biệt này cho phép gom nhiều thao tác vào một transaction duy nhất.

### #90. Attribute nào nên được dùng để ánh xạ một thuộc tính string tới một cột VARCHAR trong Doctrine?
**Mức độ:** `Junior`

Attribute #[ORM\Column] được dùng để ánh xạ một thuộc tính tới một cột cơ sở dữ liệu. Đối với một chuỗi, sử dụng type: 'string' (mặc định nếu không chỉ định cho thuộc tính string) với length tùy chọn để định nghĩa kích thước tối đa. Nếu không có length, Doctrine sử dụng mặc định 255 ký tự cho các cột VARCHAR.

### #91. Làm thế nào để lấy một entity theo định danh của nó bằng Doctrine Repository?
**Mức độ:** `Junior`

Phương thức find() của repository lấy một entity theo primary key của nó. Nó trả về entity nếu tồn tại, hoặc null nếu không có entity nào khớp với định danh được cung cấp. Đây là phương thức đơn giản và hiệu quả nhất để lấy một entity duy nhất theo ID của nó.

### #92. Nên sử dụng phương thức repository nào để lấy các entity dựa trên nhiều tiêu chí?
**Mức độ:** `Junior`

Phương thức findBy() nhận một mảng kết hợp các tiêu chí và trả về tất cả các entity khớp dưới dạng mảng. Nó cũng cho phép chỉ định thứ tự sắp xếp, giới hạn và offset. Để lấy một entity duy nhất với tiêu chí, hãy dùng findOneBy() thay thế.

### #93. Làm thế nào để xóa một entity khỏi cơ sở dữ liệu bằng EntityManager?
**Mức độ:** `Junior`

Để xóa một entity, hãy gọi remove() trên EntityManager rồi flush() để thực thi truy vấn DELETE. Entity phải được Doctrine quản lý (managed). Sau khi flush, entity trở thành detached và định danh của nó được đặt lại thành null nếu đó là một giá trị được tạo tự động.

### #94. DQL (Doctrine Query Language) là gì?
**Mức độ:** `Junior`

DQL là một ngôn ngữ truy vấn hướng đối tượng tương tự SQL, nhưng hoạt động trên các entity và thuộc tính của chúng thay vì các bảng và cột. Nó cho phép viết các truy vấn phức tạp mà vẫn độc lập với DBMS. DQL được Doctrine dịch sang SQL gốc tại thời điểm thực thi.

### #95. Làm thế nào để tạo một truy vấn DQL đơn giản để lấy tất cả người dùng đang hoạt động?
**Mức độ:** `Junior`

Một truy vấn DQL được viết bằng createQuery() trên EntityManager. Cú pháp sử dụng FQCN của entity (App\Entity\User) hoặc một alias ngắn. Lưu ý rằng DQL sử dụng tên thuộc tính PHP (isActive) chứ không phải tên cột SQL (is_active). Các tham số có thể được đặt tên hoặc theo vị trí.

### #96. Lợi thế chính của QueryBuilder so với DQL là gì?
**Mức độ:** `Junior`

QueryBuilder cung cấp một API hướng đối tượng linh hoạt cho phép xây dựng truy vấn một cách động, giúp dễ dàng thêm các mệnh đề điều kiện. Nó tránh việc nối chuỗi và làm cho mã dễ đọc và dễ bảo trì hơn. Ngoài ra, các IDE có thể cung cấp tính năng tự động hoàn thành trên các phương thức của QueryBuilder.

### #97. Làm thế nào để tạo một QueryBuilder từ một Repository của Doctrine?
**Mức độ:** `Junior`

Phương thức createQueryBuilder() của repository tạo ra một QueryBuilder được cấu hình sẵn với entity của repository đó. Bí danh được truyền vào dưới dạng tham số (ở đây là 'u') được dùng để tham chiếu đến entity trong các mệnh đề truy vấn. Phương thức này thường được dùng trong các phương thức tùy chỉnh của repository.

### #98. Làm thế nào để định nghĩa một mối quan hệ ManyToOne giữa hai entity của Doctrine?
**Mức độ:** `Junior`

Attribute #[ORM\ManyToOne] định nghĩa phía 'Many' của mối quan hệ. Tham số targetEntity chỉ định entity đích (tùy chọn nếu kiểu PHP đã được chỉ định). inversedBy chỉ ra thuộc tính trong entity kia chứa mối quan hệ ngược (OneToMany). #[ORM\JoinColumn] là tùy chọn và cho phép tùy chỉnh cột join.

### #99. Nên dùng loại collection nào cho phía OneToMany của một mối quan hệ Doctrine?
**Mức độ:** `Junior`

Doctrine sử dụng interface Collection và phần triển khai ArrayCollection của nó từ namespace Doctrine\Common\Collections. Collection này phải được khởi tạo trong constructor của entity. Nó cung cấp các phương thức hữu ích như add(), remove(), contains(), filter() và map() để thao tác với các entity liên kết.

### #100. Sự khác biệt giữa mối quan hệ một chiều và hai chiều là gì?
**Mức độ:** `Junior`

Mối quan hệ một chiều chỉ có thể điều hướng theo một hướng: chỉ một entity biết về entity kia. Mối quan hệ hai chiều có thể điều hướng theo cả hai hướng nhờ các attribute inversedBy và mappedBy. Phía owning (có inversedBy hoặc không có attribute inverse) giữ khóa ngoại và quyết định các cập nhật cơ sở dữ liệu.

### #101. Làm thế nào để thêm mệnh đề WHERE với named parameter trong QueryBuilder?
**Mức độ:** `Junior`

Các named parameter (có tiền tố :) được định nghĩa qua setParameter() và bảo vệ chống lại SQL injection. QueryBuilder tự động escape các giá trị. andWhere() thêm một điều kiện AND bổ sung, trong khi where() thay thế tất cả các điều kiện hiện có. Tham số cũng có thể theo vị trí (?1, ?2).

### #102. Làm thế nào để thực thi một truy vấn QueryBuilder và lấy kết quả?
**Mức độ:** `Junior`

Phương thức getQuery() chuyển QueryBuilder thành đối tượng Query, sau đó getResult() thực thi truy vấn và trả về một mảng entity. getSingleResult() được dùng khi mong đợi đúng một kết quả (nếu không sẽ ném ra exception). getOneOrNullResult() trả về một entity hoặc null.

### #103. Làm thế nào để định nghĩa một mối quan hệ ManyToMany giữa hai entity Doctrine?
**Mức độ:** `Junior`

Attribute #[ORM\ManyToMany] định nghĩa một mối quan hệ trong đó nhiều entity có thể được liên kết với nhiều entity khác. Doctrine tự động tạo một bảng join. Phía owning (với inversedBy) quản lý các thay đổi, trong khi phía inverse (với mappedBy) là chỉ đọc đối với mối quan hệ. #[ORM\JoinTable] cho phép tùy chỉnh bảng join.

### #104. Làm thế nào để cập nhật một entity hiện có với Doctrine?
**Mức độ:** `Junior`

Doctrine sử dụng pattern Unit of Work: chỉ cần sửa đổi các thuộc tính của một entity được quản lý (managed) rồi gọi flush(). Doctrine tự động phát hiện các thay đổi và tạo ra các truy vấn UPDATE cần thiết. Không cần gọi persist() cho các entity đã được quản lý, chỉ cần cho các entity mới.

### #105. Lazy loading trong Doctrine là gì và khi nào nó xảy ra?
**Mức độ:** `Junior`

Lazy loading chỉ tải các entity liên quan khi chúng được truy cập lần đầu tiên, chứ không phải khi tải entity chính. Doctrine sử dụng các đối tượng proxy để chặn việc truy cập mối quan hệ. Điều này tối ưu hóa hiệu năng bằng cách tránh các join không cần thiết, nhưng có thể gây ra vấn đề N+1 nếu dùng sai cách.

### #106. Làm thế nào để thực hiện một join với QueryBuilder để tải một mối quan hệ?
**Mức độ:** `Junior`

Phương thức join() hoặc leftJoin() thêm một join vào QueryBuilder. Tham số đầu tiên là thuộc tính quan hệ (u.orders), tham số thứ hai là alias cho join này (o). Để tải dữ liệu liên quan (eager loading), cũng phải dùng addSelect() với alias của join.

### #107. Làm thế nào để định nghĩa một cột nullable trong một entity Doctrine?
**Mức độ:** `Junior`

Tùy chọn nullable: true trong attribute #[ORM\Column] cho phép chấp nhận giá trị NULL trong cơ sở dữ liệu. Mặc định, các cột là NOT NULL. Về phía PHP, kiểu của thuộc tính cũng phải là nullable (?string) để entity có thể lưu null mà không gặp lỗi kiểu.

### #108. Nên dùng lệnh Symfony nào để tạo một migration sau khi sửa đổi một entity?
**Mức độ:** `Junior`

Lệnh doctrine:migrations:diff so sánh schema cơ sở dữ liệu hiện tại với metadata của entity và tạo ra một file migration chứa các truy vấn SQL cần thiết. Cách tiếp cận này cho phép quản lý phiên bản các thay đổi schema và áp dụng chúng một cách có kiểm soát trên môi trường production.

### #109. Làm thế nào để định nghĩa một Repository tùy chỉnh cho một entity Doctrine?
**Mức độ:** `Junior`

Tùy chọn repositoryClass trong attribute #[ORM\Entity] cho phép chỉ định một lớp Repository tùy chỉnh. Lớp này nên kế thừa ServiceEntityRepository (khuyến nghị) hoặc EntityRepository. Nó đóng gói các truy vấn phức tạp riêng cho entity và cho phép tái sử dụng chúng trong các service và controller.

### #110. Làm thế nào để lấy tất cả các entity từ một Repository Doctrine?
**Mức độ:** `Junior`

Phương thức findAll() của repository trả về tất cả các entity dưới dạng một mảng PHP. Phương thức này không nhận tham số nào và thực thi một câu lệnh SELECT không có điều kiện WHERE. Đối với các bảng lớn, tốt hơn nên dùng các phương thức có phân trang hoặc tiêu chí lọc để tránh các vấn đề về bộ nhớ.
