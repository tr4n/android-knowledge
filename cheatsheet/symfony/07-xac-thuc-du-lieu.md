# 07. Xác thực dữ liệu

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#133** (`Junior`) — Vai trò chính của component Validator của Symfony là gì?
- **#134** (`Junior`) — Nên dùng constraint nào để kiểm tra rằng một field không rỗng hoặc null?
- **#135** (`Junior`) — Làm thế nào để áp dụng một constraint validation lên một thuộc tính entity bằng attributes của PHP 8?
- **#136** (`Junior`) — constraint nào xác thực rằng một chuỗi khớp với định dạng email hợp lệ?
- **#137** (`Junior`) — Làm thế nào để xác thực độ dài của một chuỗi với giá trị tối thiểu và tối đa?
- **#138** (`Junior`) — Sử dụng constraint nào để xác thực rằng một giá trị khớp với một biểu thức chính quy?
- **#139** (`Junior`) — Làm thế nào để xác thực rằng một giá trị số nằm trong một khoảng cho trước?
- **#140** (`Junior`) — validation group là gì và nó được dùng để làm gì?
- **#141** (`Junior`) — Làm thế nào để định nghĩa validation group trên một constraint bằng PHP attributes?
- **#142** (`Junior`) — Làm thế nào để validate một đối tượng theo cách thủ công bằng service ValidatorInterface?
- **#143** (`Junior`) — Constraint nào validate rằng một giá trị nằm trong một tập hợp các lựa chọn đã định nghĩa sẵn?
- **#144** (`Junior`) — Làm thế nào để tạo một constraint xác thực tùy chỉnh trong Symfony?
- **#145** (`Junior`) — Gọi phương thức nào trong một ConstraintValidator để báo cáo vi phạm?
- **#146** (`Junior`) — Làm thế nào để áp dụng một constraint trên toàn bộ lớp thay vì trên một thuộc tính?
- **#147** (`Junior`) — DTO là gì và tại sao dùng nó để xác thực thay vì một Entity?
- **#148** (`Junior`) — Làm thế nào để xác thực các phần tử của một collection (mảng) bằng constraints?
- **#149** (`Junior`) — Nên dùng constraint nào để đảm bảo một giá trị là duy nhất trong cơ sở dữ liệu?
- **#150** (`Junior`) — Làm thế nào để tùy chỉnh thông báo lỗi của một constraint xác thực?

---

## Câu hỏi & Câu trả lời nhanh

### #133. Vai trò chính của component Validator của Symfony là gì?
**Mức độ:** `Junior`

Component Validator của Symfony xác thực dữ liệu theo các quy tắc được định nghĩa gọi là constraints. Nó có thể xác thực các đối tượng, giá trị vô hướng và mảng, trả về danh sách violation nếu các quy tắc không được đáp ứng. Component này được tích hợp với form nhưng cũng có thể được sử dụng độc lập.

### #134. Nên dùng constraint nào để kiểm tra rằng một field không rỗng hoặc null?
**Mức độ:** `Junior`

Constraint NotBlank kiểm tra rằng một giá trị không rỗng (chuỗi rỗng, null hoặc mảng rỗng). Nó khác với NotNull vốn chấp nhận chuỗi rỗng. NotBlank được dùng phổ biến nhất cho các field bắt buộc của form vì nó cũng từ chối các chuỗi chỉ chứa khoảng trắng.

### #135. Làm thế nào để áp dụng một constraint validation lên một thuộc tính entity bằng attributes của PHP 8?
**Mức độ:** `Junior`

Từ PHP 8, các constraint validation được áp dụng thông qua attributes đặt ngay phía trên các thuộc tính. Cú pháp sử dụng tiền tố Assert với namespace Symfony\Component\Validator\Constraints. Cách tiếp cận này súc tích hơn so với chú thích DocBlock và tận dụng được hỗ trợ native của PHP.

### #136. constraint nào xác thực rằng một chuỗi khớp với định dạng email hợp lệ?
**Mức độ:** `Junior`

constraint Email xác thực định dạng của một địa chỉ email. Theo mặc định, nó sử dụng xác thực cơ bản. Có thể cấu hình chế độ xác thực (loose, html5, strict) để điều chỉnh mức độ chặt chẽ. Chế độ strict sử dụng thư viện egulias/email-validator để xác thực đầy đủ tuân thủ RFC.

### #137. Làm thế nào để xác thực độ dài của một chuỗi với giá trị tối thiểu và tối đa?
**Mức độ:** `Junior`

constraint Length cho phép định nghĩa giới hạn min và max cho độ dài chuỗi. Các tùy chọn min và max có thể được sử dụng riêng lẻ hoặc cùng nhau. Có thể cấu hình thông báo tùy chỉnh cho từng loại vi phạm thông qua minMessage và maxMessage.

### #138. Sử dụng constraint nào để xác thực rằng một giá trị khớp với một biểu thức chính quy?
**Mức độ:** `Junior`

constraint Regex xác thực một giá trị dựa trên pattern biểu thức chính quy. Tùy chọn pattern định nghĩa regex (bao gồm các dấu phân cách). Tùy chọn match cho phép đảo ngược logic: true để khớp với pattern, false để không khớp.

### #139. Làm thế nào để xác thực rằng một giá trị số nằm trong một khoảng cho trước?
**Mức độ:** `Junior`

constraint Range định nghĩa giá trị tối thiểu và tối đa cho các số. Nó hỗ trợ số nguyên và số thập phân. Các tùy chọn notInRangeMessage, minMessage và maxMessage cho phép tùy chỉnh thông báo lỗi dựa trên loại vi phạm.

### #140. validation group là gì và nó được dùng để làm gì?
**Mức độ:** `Junior`

Validation groups cho phép áp dụng có chọn lọc một số constraints tùy theo ngữ cảnh. Theo mặc định, tất cả constraints thuộc về nhóm Default. Bằng cách định nghĩa các nhóm tùy chỉnh, có thể validate một đối tượng khác nhau khi tạo so với khi cập nhật, chẳng hạn.

### #141. Làm thế nào để định nghĩa validation group trên một constraint bằng PHP attributes?
**Mức độ:** `Junior`

Tùy chọn groups trên một constraint xác định nó thuộc về những nhóm nào. Nếu không chỉ định, constraint thuộc về nhóm Default. Khi validate, bạn có thể chỉ định những nhóm nào sẽ được kích hoạt. Một constraint có thể đồng thời thuộc về nhiều nhóm.

### #142. Làm thế nào để validate một đối tượng theo cách thủ công bằng service ValidatorInterface?
**Mức độ:** `Junior`

Service ValidatorInterface được inject thông qua autowiring và cung cấp method validate(). Method này trả về một đối tượng ConstraintViolationList chứa tất cả các vi phạm được tìm thấy. Nếu danh sách rỗng (count = 0), đối tượng là hợp lệ.

### #143. Constraint nào validate rằng một giá trị nằm trong một tập hợp các lựa chọn đã định nghĩa sẵn?
**Mức độ:** `Junior`

Constraint Choice kiểm tra rằng một giá trị thuộc về một danh sách đã định nghĩa. Tùy chọn choices nhận một mảng các giá trị được phép. Đối với enums của PHP 8.1+, có thể dùng callback để tạo động các lựa chọn từ các case của enum.

### #144. Làm thế nào để tạo một constraint xác thực tùy chỉnh trong Symfony?
**Mức độ:** `Junior`

Một constraint tùy chỉnh cần hai lớp: một lớp Constraint định nghĩa các tùy chọn và thông báo lỗi, và một lớp ConstraintValidator chứa logic xác thực. Validator phải có hậu tố Validator và triển khai phương thức validate().

### #145. Gọi phương thức nào trong một ConstraintValidator để báo cáo vi phạm?
**Mức độ:** `Junior`

Trong một ConstraintValidator, phương thức buildViolation() của context tạo ra một trình tạo vi phạm. Sau đó bạn có thể tùy chỉnh thông báo bằng setParameter() cho các placeholders và hoàn tất bằng addViolation(). Nếu không có vi phạm nào được thêm vào, giá trị được coi là hợp lệ.

### #146. Làm thế nào để áp dụng một constraint trên toàn bộ lớp thay vì trên một thuộc tính?
**Mức độ:** `Junior`

Class-level constraints được áp dụng bằng cách đặt attribute phía trên phần khai báo lớp. Chúng hữu ích để xác thực mối quan hệ giữa các thuộc tính hoặc các quy tắc nghiệp vụ phức tạp. Trong validator, giá trị nhận được là toàn bộ đối tượng, cho phép truy cập tất cả các thuộc tính của nó.

### #147. DTO là gì và tại sao dùng nó để xác thực thay vì một Entity?
**Mức độ:** `Junior`

Một DTO (Data Transfer Object) là một đối tượng đơn giản mang dữ liệu. Sử dụng DTO để xác thực cho phép tách các constraints xác thực khỏi các entity Doctrine, có các quy tắc khác nhau tùy theo ngữ cảnh (tạo mới, cập nhật) và tránh để lộ cấu trúc nội bộ của cơ sở dữ liệu.

### #148. Làm thế nào để xác thực các phần tử của một collection (mảng) bằng constraints?
**Mức độ:** `Junior`

Constraint All áp dụng constraints cho từng phần tử của một collection. Các constraints được định nghĩa trong tùy chọn constraints sẽ được áp dụng riêng lẻ cho từng phần tử của mảng. Để xác thực chính mảng đó, hãy dùng Count cho số lượng phần tử.

### #149. Nên dùng constraint nào để đảm bảo một giá trị là duy nhất trong cơ sở dữ liệu?
**Mức độ:** `Junior`

Constraint UniqueEntity là dành riêng cho Doctrine và kiểm tra tính duy nhất của một hoặc nhiều thuộc tính trong cơ sở dữ liệu. Nó được áp dụng ở cấp độ lớp. Tùy chọn fields định nghĩa các thuộc tính cần kiểm tra, và repositoryMethod cho phép tùy chỉnh truy vấn kiểm tra.

### #150. Làm thế nào để tùy chỉnh thông báo lỗi của một constraint xác thực?
**Mức độ:** `Junior`

Mỗi constraint có một tùy chọn message (hoặc các biến thể như minMessage, maxMessage) để tùy chỉnh văn bản lỗi. Các placeholders trong dấu ngoặc nhọn kép được thay thế bằng giá trị thực tế. Ví dụ, {{ limit }} hiển thị giới hạn được cấu hình và {{ value }} giá trị đã gửi.
