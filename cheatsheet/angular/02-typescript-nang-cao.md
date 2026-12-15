# 02. TypeScript Nâng cao

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — Generic trong TypeScript là gì?
- **#27** (`Junior`) — Vai trò của utility type Partial<T> là gì?
- **#28** (`Junior`) — Sự khác biệt giữa Pick<T, K> và Omit<T, K> là gì?
- **#29** (`Junior`) — Làm thế nào để giới hạn generic vào các kiểu nhất định?
- **#30** (`Junior`) — Utility type nào làm cho tất cả các thuộc tính trở thành bắt buộc?
- **#31** (`Junior`) — Mục đích của utility type Record<K, T> là gì?
- **#32** (`Junior`) — Mapped type trong TypeScript là gì?
- **#33** (`Junior`) — Vai trò của từ khóa infer trong conditional types là gì?
- **#34** (`Junior`) — Cú pháp để tạo conditional type là gì?
- **#35** (`Junior`) — Decorator trong TypeScript là gì?
- **#36** (`Junior`) — Sự khác biệt giữa ReturnType<T> và Parameters<T> là gì?
- **#37** (`Junior`) — Làm thế nào để làm cho tất cả các thuộc tính của một kiểu trở thành readonly?
- **#38** (`Junior`) — Lợi ích chính của namespaces trong TypeScript là gì?
- **#39** (`Junior`) — Sự khác biệt giữa import type và import bình thường là gì?
- **#40** (`Junior`) — Làm thế nào để tạo một kiểu loại trừ null và undefined?
- **#41** (`Junior`) — Keyof trong TypeScript là gì?
- **#42** (`Junior`) — Sự khác biệt giữa một namespace và một module ES6 là gì?
- **#43** (`Junior`) — Làm thế nào để tạo một generic với nhiều tham số kiểu?
- **#44** (`Junior`) — Utility type Exclude<T, U> là gì?
- **#45** (`Junior`) — Các decorator được áp dụng cho một phương thức theo thứ tự nào?

---

## Câu hỏi & Câu trả lời nhanh

### #26. Generic trong TypeScript là gì?
**Mức độ:** `Junior`

Generic cho phép tạo các thành phần có thể tái sử dụng hoạt động với nhiều kiểu hơn là chỉ một. Generics sử dụng các tham số kiểu (như T) để đại diện cho bất kỳ kiểu nào. Điều này cho phép viết mã an toàn về kiểu mà không hy sinh tính linh hoạt, ví dụ một hàm xử lý mảng của bất kỳ kiểu nào trong khi vẫn giữ được thông tin kiểu.

### #27. Vai trò của utility type Partial<T> là gì?
**Mức độ:** `Junior`

Partial<T> chuyển đổi tất cả các thuộc tính của kiểu T thành các thuộc tính tùy chọn. Điều này đặc biệt hữu ích cho các hàm cập nhật khi chỉ cần sửa đổi một số trường nhất định. Ví dụ, để cập nhật người dùng, có thể chỉ cung cấp tên mà không phải chỉ định tất cả các trường khác. TypeScript đảm bảo rằng chỉ các thuộc tính hiện có mới có thể được truyền vào.

### #28. Sự khác biệt giữa Pick<T, K> và Omit<T, K> là gì?
**Mức độ:** `Junior`

Pick<T, K> chỉ chọn các thuộc tính K từ kiểu T, tạo ra một kiểu mới chỉ với các thuộc tính đó. Ngược lại, Omit<T, K> loại trừ các thuộc tính K từ kiểu T, tạo ra một kiểu mới với tất cả các thuộc tính ngoại trừ những thuộc tính được chỉ định. Pick hữu ích để tạo các view một phần với các trường cần thiết, trong khi Omit thực tế để tạo các kiểu không có một số trường nhạy cảm như mật khẩu.

### #29. Làm thế nào để giới hạn generic vào các kiểu nhất định?
**Mức độ:** `Junior`

Sử dụng từ khóa extends để định nghĩa một ràng buộc trên generic. Ví dụ, T extends string có nghĩa là T chỉ có thể là string hoặc một kiểu con của string. Điều này đảm bảo rằng kiểu được truyền vào có các thuộc tính hoặc phương thức nhất định trong khi vẫn duy trì tính linh hoạt của generic. Các ràng buộc cũng có thể là interface hoặc kiểu union để giới hạn các kiểu được chấp nhận.

### #30. Utility type nào làm cho tất cả các thuộc tính trở thành bắt buộc?
**Mức độ:** `Junior`

Required<T> chuyển đổi tất cả các thuộc tính tùy chọn của kiểu T thành các thuộc tính bắt buộc. Đó là điều ngược lại của Partial<T>. Kiểu này hữu ích để đảm bảo tất cả các thuộc tính của đối tượng đều có mặt, ví dụ trong quá trình xác thực dữ liệu hoặc tạo các thực thể hoàn chỉnh. TypeScript tạo ra lỗi biên dịch nếu thiếu một thuộc tính.

### #31. Mục đích của utility type Record<K, T> là gì?
**Mức độ:** `Junior`

Record<K, T> tạo một kiểu đối tượng với các khóa kiểu K và giá trị kiểu T. Đó là cách viết tắt để định nghĩa một kiểu đối tượng nơi tất cả các khóa có cùng kiểu giá trị. Ví dụ, Record<string, number> đại diện cho một đối tượng với khóa string và giá trị number. Nó đặc biệt hữu ích để tạo từ điển, map hoặc cấu hình có cấu trúc đồng nhất.

### #32. Mapped type trong TypeScript là gì?
**Mức độ:** `Junior`

Một mapped type biến đổi từng thuộc tính của một kiểu hiện có bằng cách áp dụng một thao tác. Nó sử dụng cú pháp [P in keyof T] để lặp qua các khóa của kiểu T. Mapped types cho phép tạo các kiểu mới bằng cách sửa đổi các thuộc tính hiện có, chẳng hạn như làm cho tất cả các thuộc tính trở thành readonly, tùy chọn hoặc thay đổi kiểu của chúng. Các utility type như Partial, Required và Readonly được triển khai bằng mapped types.

### #33. Vai trò của từ khóa infer trong conditional types là gì?
**Mức độ:** `Junior`

Từ khóa infer cho phép trích xuất và bắt một kiểu trong mệnh đề điều kiện. Nó được sử dụng trong conditional types để tự động suy luận một kiểu từ một kiểu khác mà không cần phải chỉ định nó một cách rõ ràng. Ví dụ, có thể trích xuất kiểu trả về của một hàm hoặc kiểu phần tử của một mảng. Infer làm cho conditional types mạnh mẽ và linh hoạt hơn.

### #34. Cú pháp để tạo conditional type là gì?
**Mức độ:** `Junior`

Một conditional type sử dụng cú pháp T extends U ? X : Y, tương tự như toán tử ba ngôi trong JavaScript. Nếu kiểu T có thể gán cho kiểu U, kiểu kết quả là X, ngược lại là Y. Conditional types cho phép tạo các kiểu động dựa trên các điều kiện, điều này đặc biệt hữu ích để tạo các kiểu nâng cao và utility types tùy chỉnh.

### #35. Decorator trong TypeScript là gì?
**Mức độ:** `Junior`

Decorator là một hàm đặc biệt có thể được gắn vào một lớp, phương thức, thuộc tính hoặc tham số để sửa đổi hoặc chú thích khai báo của nó. Decorators sử dụng cú pháp @expression và được đánh giá tại thời điểm khai báo. Chúng được sử dụng rộng rãi trong Angular cho các tính năng như @Component, @Injectable hoặc @Input. Decorators cho phép thêm metadata và hành vi mà không sửa đổi mã trực tiếp.

### #36. Sự khác biệt giữa ReturnType<T> và Parameters<T> là gì?
**Mức độ:** `Junior`

ReturnType<T> trích xuất kiểu trả về của hàm T, trong khi Parameters<T> trích xuất các kiểu tham số dưới dạng tuple. Ví dụ, cho hàm (a: string, b: number) => boolean, ReturnType trả về boolean và Parameters trả về [string, number]. Các utility type này hữu ích để tạo các kiểu phái sinh từ chữ ký hàm hiện có mà không bị trùng lặp.

### #37. Làm thế nào để làm cho tất cả các thuộc tính của một kiểu trở thành readonly?
**Mức độ:** `Junior`

Sử dụng utility type Readonly<T> để chuyển đổi tất cả các thuộc tính của kiểu T thành thuộc tính readonly. Điều này ngăn chặn sửa đổi thuộc tính sau khi khởi tạo đối tượng. Readonly đặc biệt hữu ích để tạo các đối tượng bất biến và đảm bảo không có sửa đổi vô tình nào xảy ra. TypeScript tạo ra lỗi biên dịch nếu phát hiện nỗ lực sửa đổi.

### #38. Lợi ích chính của namespaces trong TypeScript là gì?
**Mức độ:** `Junior`

Namespaces cho phép tổ chức mã thành các nhóm logic và tránh xung đột tên trong scope toàn cục. Chúng tạo ra một container đóng gói các biến, hàm, lớp và interface. Mặc dù các module ES6 hiện được ưa chuộng hơn cho việc tổ chức mã, namespaces vẫn hữu ích để cấu trúc mã trong một tệp duy nhất hoặc cho các thư viện legacy.

### #39. Sự khác biệt giữa import type và import bình thường là gì?
**Mức độ:** `Junior`

import type chỉ nhập các kiểu sẽ bị xóa trong quá trình biên dịch, trong khi import bình thường cũng nhập mã JavaScript có thể thực thi. Sử dụng import type đảm bảo không có mã runtime nào được nhập, điều này có thể giảm kích thước bundle và tránh import vòng. Nó cũng làm rõ ý định của mã bằng cách chỉ ra rõ ràng rằng chỉ có thông tin kiểu được nhập.

### #40. Làm thế nào để tạo một kiểu loại trừ null và undefined?
**Mức độ:** `Junior`

Sử dụng utility type NonNullable<T> để tạo một kiểu loại trừ null và undefined từ kiểu T. Điều này đặc biệt hữu ích khi làm việc với các giá trị có thể null và muốn đảm bảo giá trị tồn tại. NonNullable thường được sử dụng sau các kiểm tra null để thu hẹp kiểu và tránh lỗi tham chiếu null.

### #41. Keyof trong TypeScript là gì?
**Mức độ:** `Junior`

keyof là một toán tử tạo ra một kiểu union chứa tất cả các khóa của một kiểu đối tượng. Ví dụ, keyof { name: string, age: number } tạo ra kiểu 'name' | 'age'. Nó là một công cụ cơ bản để tạo các kiểu nâng cao và mapped types. keyof đảm bảo rằng một khóa tồn tại trên một đối tượng và được sử dụng rộng rãi trong utility types và các ràng buộc generic.

### #42. Sự khác biệt giữa một namespace và một module ES6 là gì?
**Mức độ:** `Junior`

Các module ES6 sử dụng import/export và tạo scope cô lập trên mỗi tệp, trong khi namespaces sử dụng cú pháp namespace và có thể trải dài trên nhiều tệp. Các module ES6 là tiêu chuẩn hiện đại và cung cấp tree-shaking tốt hơn, tải không đồng bộ và khả năng tương thích với hệ sinh thái JavaScript. Namespaces được coi là legacy nhưng vẫn hữu ích cho mã TypeScript nội bộ không có phụ thuộc bên ngoài.

### #43. Làm thế nào để tạo một generic với nhiều tham số kiểu?
**Mức độ:** `Junior`

Khai báo nhiều tham số kiểu được phân tách bằng dấu phẩy giữa các dấu ngoặc nhọn, như Function<T, U> hoặc Map<K, V>. Mỗi tham số kiểu có thể có ràng buộc riêng với extends. Generics đa tham số cho phép tạo các mối quan hệ kiểu phức tạp, như một hàm biến đổi kiểu T thành kiểu U, hoặc một cấu trúc dữ liệu với khóa K và giá trị V.

### #44. Utility type Exclude<T, U> là gì?
**Mức độ:** `Junior`

Exclude<T, U> tạo một kiểu bằng cách loại bỏ khỏi T tất cả các kiểu có thể gán cho U. Đối với một kiểu union, nó lọc ra các thành viên khớp với U. Ví dụ, Exclude<'a' | 'b' | 'c', 'a'> tạo ra 'b' | 'c'. Đó là điều ngược lại của Extract<T, U> chỉ giữ các kiểu có thể gán. Exclude hữu ích để tạo các tập con của các kiểu union bằng cách loại trừ các giá trị nhất định.

### #45. Các decorator được áp dụng cho một phương thức theo thứ tự nào?
**Mức độ:** `Junior`

Decorators được đánh giá từ trên xuống dưới nhưng được áp dụng từ dưới lên trên. Nếu có nhiều decorators, decorator gần nhất với phương thức được thực thi trước, sau đó di chuyển lên trên. Ví dụ, với @A @B @C method(), thứ tự đánh giá là A, B, C nhưng thứ tự áp dụng là C, B, A. Bố cục này cho phép tạo các chuỗi sửa đổi trong đó mỗi decorator biến đổi kết quả của cái trước.
