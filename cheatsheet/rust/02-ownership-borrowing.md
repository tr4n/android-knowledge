# 02. Ownership & Borrowing

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — Ownership trong Rust là gì?
- **#27** (`Junior`) — Một giá trị có thể có bao nhiêu owner trong Rust?
- **#28** (`Junior`) — Điều gì xảy ra khi một biến ra khỏi scope trong Rust?
- **#29** (`Junior`) — Move trong Rust là gì?
- **#30** (`Junior`) — Những kiểu nào triển khai trait Copy trong Rust?
- **#31** (`Junior`) — Sự khác biệt giữa Copy và Clone trong Rust là gì?
- **#32** (`Junior`) — Borrowing trong Rust là gì?
- **#33** (`Junior`) — Quy tắc borrowing chính liên quan đến tham chiếu khả biến là gì?
- **#34** (`Junior`) — Dangling reference là gì và Rust ngăn chặn chúng như thế nào?
- **#35** (`Junior`) — Ký hiệu & đại diện cho điều gì trong Rust?
- **#36** (`Junior`) — Ký hiệu &mut đại diện cho điều gì trong Rust?
- **#37** (`Junior`) — Làm thế nào để truyền một String vào hàm mà không mất ownership?
- **#38** (`Junior`) — Tại sao String và Vec không thể triển khai Copy?
- **#39** (`Junior`) — Borrow checker trong Rust là gì?
- **#40** (`Junior`) — Sự khác biệt giữa stack và heap đối với ownership là gì?
- **#41** (`Junior`) — Lifetime trong Rust là gì?
- **#42** (`Junior`) — Làm thế nào để tránh một move khi truyền một giá trị vào một hàm chỉ cần đọc nó?
- **#43** (`Junior`) — Tại sao đoạn mã sau không biên dịch được: let r; { let x = 5; r = &x; } println!("{}", r); ?
- **#44** (`Junior`) — Chúng ta có thể có một mutable reference và một immutable reference đến cùng một dữ liệu cùng lúc không?
- **#45** (`Junior`) — Pattern "reborrow" trong Rust là gì?
- **#46** (`Junior`) — NLL (Non-Lexical Lifetimes) cải thiện trải nghiệm của lập trình viên như thế nào?
- **#47** (`Junior`) — Khi nào thì việc dùng .clone() thay vì tham chiếu là phù hợp?

---

## Câu hỏi & Câu trả lời nhanh

### #26. Ownership trong Rust là gì?
**Mức độ:** `Junior`

Ownership là một hệ thống nền tảng trong Rust giúp đảm bảo an toàn bộ nhớ mà không cần garbage collector. Mỗi giá trị có một owner duy nhất, và bộ nhớ được tự động giải phóng khi owner ra khỏi scope. Hệ thống này ngăn chặn data races và lỗi use-after-free tại thời điểm biên dịch.

### #27. Một giá trị có thể có bao nhiêu owner trong Rust?
**Mức độ:** `Junior`

Trong Rust, một giá trị chỉ có thể có một owner tại một thời điểm. Đây là quy tắc đầu tiên của ownership. Khi ownership được chuyển giao (move), owner trước đó không thể truy cập giá trị nữa. Quy tắc này đảm bảo rằng không bao giờ có hai phần của mã có thể sửa đổi hoặc giải phóng cùng một vùng bộ nhớ.

### #28. Điều gì xảy ra khi một biến ra khỏi scope trong Rust?
**Mức độ:** `Junior`

Khi một biến ra khỏi scope, Rust tự động gọi hàm drop để giải phóng bộ nhớ. Hành vi này có tính xác định và dự đoán được, khác với garbage collector vốn giải phóng bộ nhớ một cách không xác định. Mẫu hình này được gọi là RAII (Resource Acquisition Is Initialization).

### #29. Move trong Rust là gì?
**Mức độ:** `Junior`

Một move chuyển ownership của một giá trị từ biến này sang biến khác. Sau khi move, biến gốc không còn hợp lệ và không thể được sử dụng nữa. Trình biên dịch phát hiện mọi nỗ lực sử dụng một giá trị sau khi nó đã được move và tạo ra lỗi biên dịch. Điều này ngăn chặn các lỗi double-free và use-after-free.

### #30. Những kiểu nào triển khai trait Copy trong Rust?
**Mức độ:** `Junior`

Các kiểu triển khai Copy được sao chép thay vì được move trong quá trình gán. Điều này bao gồm các kiểu nguyên thủy (số nguyên, số thực, boolean, ký tự) và các tuple/array chỉ chứa các kiểu Copy. Các kiểu có tài nguyên được cấp phát trên heap (String, Vec) không thể là Copy vì điều đó sẽ đòi hỏi một bản sao sâu tốn kém.

### #31. Sự khác biệt giữa Copy và Clone trong Rust là gì?
**Mức độ:** `Junior`

Copy là ngầm định và chỉ có thể được triển khai cho các kiểu mà việc sao chép từng bit là an toàn và ít tốn kém. Clone là tường minh (yêu cầu gọi .clone()) và có thể thực hiện các thao tác tùy ý bao gồm cả việc cấp phát bộ nhớ. Một kiểu triển khai Copy cũng phải triển khai Clone, nhưng điều ngược lại thì không đúng.

### #32. Borrowing trong Rust là gì?
**Mức độ:** `Junior`

Borrowing cho phép truy cập một giá trị mà không lấy ownership thông qua các tham chiếu. Tham chiếu bất biến (&T) cho phép truy cập chỉ đọc, tham chiếu khả biến (&mut T) cho phép sửa đổi. Borrowing tránh các bản sao không cần thiết và cho phép chia sẻ dữ liệu an toàn giữa các phần khác nhau của mã.

### #33. Quy tắc borrowing chính liên quan đến tham chiếu khả biến là gì?
**Mức độ:** `Junior`

Quy tắc cơ bản là bạn có thể có nhiều tham chiếu bất biến hoặc một tham chiếu khả biến duy nhất, nhưng không bao giờ có cả hai cùng một lúc. Quy tắc này ngăn chặn data races tại thời điểm biên dịch vì nó đảm bảo không có thao tác đọc nào có thể quan sát một thao tác ghi đang diễn ra, và không có thao tác ghi nào có thể can thiệp vào thao tác ghi khác.

### #34. Dangling reference là gì và Rust ngăn chặn chúng như thế nào?
**Mức độ:** `Junior`

Dangling reference là một tham chiếu trỏ tới vùng nhớ đã được giải phóng. Rust ngăn chặn điều này thông qua borrow checker, đảm bảo rằng mọi tham chiếu luôn hợp lệ. Trình biên dịch xác minh rằng dữ liệu được tham chiếu sống ít nhất bằng thời gian sống của chính tham chiếu, qua đó ngăn ngừa các lỗi use-after-free.

### #35. Ký hiệu & đại diện cho điều gì trong Rust?
**Mức độ:** `Junior`

Ký hiệu & tạo ra một tham chiếu bất biến (borrow) tới một giá trị. Tham chiếu này cho phép truy cập giá trị mà không lấy ownership của nó. Nhiều tham chiếu bất biến có thể tồn tại đồng thời vì chúng chỉ cho phép đọc. Cú pháp &mut tạo ra một tham chiếu khả biến cho phép sửa đổi.

### #36. Ký hiệu &mut đại diện cho điều gì trong Rust?
**Mức độ:** `Junior`

Ký hiệu &mut tạo ra một tham chiếu khả biến cho phép sửa đổi giá trị được mượn. Tại một thời điểm chỉ có thể tồn tại một tham chiếu khả biến, và nó mang tính độc quyền: không có tham chiếu nào khác (khả biến hay bất biến) có thể cùng tồn tại. Tính độc quyền này đảm bảo không có data races tại thời điểm biên dịch.

### #37. Làm thế nào để truyền một String vào hàm mà không mất ownership?
**Mức độ:** `Junior`

Để truyền một String mà không mất ownership, hãy truyền một tham chiếu (&String hoặc &str) thay vì chính giá trị đó. Hàm sẽ borrow giá trị một cách tạm thời và bên gọi vẫn giữ ownership. Dùng &str là cách idiomatic vì linh hoạt hơn: nó chấp nhận cả String lẫn string slice.

### #38. Tại sao String và Vec không thể triển khai Copy?
**Mức độ:** `Junior`

String và Vec lưu dữ liệu trên heap và chứa một pointer tới vùng nhớ đó. Một bản sao theo từng bit (Copy) sẽ tạo ra hai pointer trỏ tới cùng một vùng nhớ, gây ra double-free khi drop. Các kiểu này phải dùng Clone để thực hiện một deep copy cấp phát vùng nhớ mới.

### #39. Borrow checker trong Rust là gì?
**Mức độ:** `Junior`

borrow checker là một thành phần của trình biên dịch Rust, kiểm tra tĩnh các quy tắc ownership và borrowing. Nó đảm bảo các tham chiếu luôn hợp lệ, không có data race tiềm ẩn, và bộ nhớ không bị dùng sau khi đã giải phóng. Những kiểm tra này diễn ra tại thời điểm biên dịch mà không tốn chi phí runtime.

### #40. Sự khác biệt giữa stack và heap đối với ownership là gì?
**Mức độ:** `Junior`

Dữ liệu trên stack có kích thước cố định được biết tại thời điểm biên dịch và được tự động dọn dẹp khi ra khỏi scope. Dữ liệu trên heap có kích thước động, cần cấp phát rõ ràng thông qua Box, String, Vec, v.v., và ownership quyết định khi nào bộ nhớ heap được giải phóng thông qua drop.

### #41. Lifetime trong Rust là gì?
**Mức độ:** `Junior`

Lifetime là một chú thích cho trình biên dịch biết một tham chiếu phải duy trì hợp lệ trong bao lâu. Nó thiết lập mối quan hệ giữa lifetime của tham chiếu và lifetime của dữ liệu được tham chiếu. Trình biên dịch dùng thông tin này để đảm bảo các tham chiếu không tồn tại lâu hơn dữ liệu mà chúng trỏ tới.

### #42. Làm thế nào để tránh một move khi truyền một giá trị vào một hàm chỉ cần đọc nó?
**Mức độ:** `Junior`

Hãy truyền một tham chiếu bất biến (&T) thay vì chính giá trị đó. Hàm mượn giá trị để truy cập chỉ đọc và bên gọi vẫn giữ ownership. Đây là mẫu thành ngữ cho các hàm chỉ cần đọc dữ liệu mà không sửa đổi hay chiếm ownership của nó.

### #43. Tại sao đoạn mã sau không biên dịch được: let r; { let x = 5; r = &x; } println!("{}", r); ?
**Mức độ:** `Junior`

Biến x bị hủy ở cuối khối lệnh bên trong khi nó ra khỏi scope, nhưng r lại cố tham chiếu đến nó sau đó. Đây là một dangling reference: r trỏ tới vùng nhớ không còn tồn tại. Borrow checker phát hiện rằng lifetime của x ngắn hơn lifetime của r và từ chối biên dịch.

### #44. Chúng ta có thể có một mutable reference và một immutable reference đến cùng một dữ liệu cùng lúc không?
**Mức độ:** `Junior`

Không, điều này bị cấm bởi các quy tắc của borrow checker. Một mutable reference là độc quyền: trong khi nó tồn tại, không reference nào khác (mutable hay immutable) có thể tồn tại. Quy tắc này ngăn chặn data races vì nó đảm bảo rằng một thao tác đọc không bao giờ có thể quan sát được một sửa đổi đang diễn ra.

### #45. Pattern "reborrow" trong Rust là gì?
**Mức độ:** `Junior`

Reborrow cho phép tạo một reference mới từ một reference đã tồn tại. Ví dụ, từ một &mut T, ta có thể tạm thời tạo ra một &T hoặc một &mut T khác. Reborrow tạo ra một reference mới mượn từ reference hiện có, cho phép việc chia sẻ tạm thời có kiểm soát.

### #46. NLL (Non-Lexical Lifetimes) cải thiện trải nghiệm của lập trình viên như thế nào?
**Mức độ:** `Junior`

NLL cho phép borrow checker xác định thời điểm kết thúc vòng đời của một tham chiếu tại lần sử dụng cuối cùng của nó, thay vì ở cuối scope từ vựng. Điều này khiến nhiều mã trở nên hợp lệ hơn vì một tham chiếu có thể kết thúc sớm hơn dự kiến, cho phép các tham chiếu mới ở những nơi trước đây không thể.

### #47. Khi nào thì việc dùng .clone() thay vì tham chiếu là phù hợp?
**Mức độ:** `Junior`

Việc dùng .clone() là phù hợp khi cần một bản sao độc lập (ownership riêng biệt), khi độ phức tạp của lifetimes khiến mã khó bảo trì, đối với dữ liệu nhỏ mà chi phí sao chép không đáng kể, hoặc khi ngữ nghĩa nghiệp vụ yêu cầu các bản sao riêng biệt thay vì chia sẻ.
