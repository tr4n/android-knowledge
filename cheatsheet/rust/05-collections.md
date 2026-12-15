# 05. Collections

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#86** (`Junior`) — Phương thức nào cho phép thêm một phần tử vào cuối một Vec<T>?
- **#87** (`Junior`) — Sự khác biệt chính giữa String và &str trong Rust là gì?
- **#88** (`Junior`) — Làm thế nào để tạo một Vec<i32> rỗng mới trong Rust?
- **#89** (`Junior`) — Phương thức get() trả về gì trên một Vec<T>?
- **#90** (`Junior`) — Nên dùng cấu trúc dữ liệu nào để liên kết khóa với giá trị với truy cập trung bình O(1)?
- **#91** (`Junior`) — Sự khác biệt giữa HashSet và HashMap trong Rust là gì?
- **#92** (`Junior`) — Phương thức collect() làm gì trên một iterator?
- **#93** (`Junior`) — Làm thế nào để chuyển một &str thành String trong Rust?
- **#94** (`Junior`) — Điều gì xảy ra khi lặp qua một Vec với for item in vec?
- **#95** (`Junior`) — Làm thế nào để chèn hoặc cập nhật một giá trị trong HashMap chỉ khi khóa chưa tồn tại?
- **#96** (`Junior`) — Sử dụng phương thức nào để lấy độ dài của một Vec hoặc String?
- **#97** (`Junior`) — Khóa của HashMap phải triển khai trait nào?
- **#98** (`Junior`) — Làm thế nào để tạo một vector với các giá trị ban đầu?
- **#99** (`Junior`) — Làm thế nào để duyệt qua các cặp khóa-giá trị của một HashMap?
- **#100** (`Junior`) — Phương thức pop() làm gì trên một Vec<T>?
- **#101** (`Junior`) — Phương thức nào cho phép nối hai String hoặc thêm một &str vào một String?
- **#102** (`Junior`) — Làm thế nào để kiểm tra xem một HashSet có chứa một giá trị cụ thể không?
- **#103** (`Junior`) — Làm thế nào để biến đổi từng phần tử của một vector và thu thập kết quả?
- **#104** (`Junior`) — Sự khác biệt giữa iter(), iter_mut() và into_iter() là gì?
- **#105** (`Junior`) — Làm thế nào để xóa một giá trị khỏi HashMap theo khóa của nó và lấy lại giá trị đã xóa?

---

## Câu hỏi & Câu trả lời nhanh

### #86. Phương thức nào cho phép thêm một phần tử vào cuối một Vec<T>?
**Mức độ:** `Junior`

Phương thức push() thêm một phần tử vào cuối vector, làm tăng kích thước của nó lên 1. Thao tác này có độ phức tạp khấu hao O(1) vì vector có thể cần cấp phát lại bộ nhớ nếu vượt quá dung lượng. Để thêm nhiều phần tử, có thể dùng extend() hoặc append() tùy theo nhu cầu.

### #87. Sự khác biệt chính giữa String và &str trong Rust là gì?
**Mức độ:** `Junior`

String là một kiểu sở hữu (owned) được lưu trên heap, có thể thay đổi và thay đổi kích thước. &str là một tham chiếu bất biến đến một chuỗi UTF-8, thường được gọi là 'string slice'. String sở hữu dữ liệu của nó và có thể được sửa đổi, trong khi &str mượn dữ liệu hiện có mà không sở hữu nó. Sự phân biệt này là nền tảng cho việc quản lý bộ nhớ trong Rust.

### #88. Làm thế nào để tạo một Vec<i32> rỗng mới trong Rust?
**Mức độ:** `Junior`

Vec::new() tạo một vector rỗng mà không cấp phát ban đầu. Macro vec![] cũng có thể tạo một vector rỗng, nhưng Vec::new() là phương thức tường minh chuẩn. Kiểu generic có thể được suy luận hoặc chỉ định rõ ràng bằng cú pháp turbofish Vec::<i32>::new() hoặc bằng chú thích kiểu.

### #89. Phương thức get() trả về gì trên một Vec<T>?
**Mức độ:** `Junior`

Phương thức get() trả về Option<&T>, cho phép truy cập an toàn mà không gây panic. Nó trả về Some(&element) nếu chỉ số hợp lệ, ngược lại trả về None. Không giống như lập chỉ mục trực tiếp bằng [], get() không gây panic nếu chỉ số nằm ngoài giới hạn. Đây là phương thức được khuyến nghị khi chỉ số có thể không hợp lệ.

### #90. Nên dùng cấu trúc dữ liệu nào để liên kết khóa với giá trị với truy cập trung bình O(1)?
**Mức độ:** `Junior`

HashMap<K, V> cung cấp truy cập trung bình O(1) thông qua bảng băm. Các khóa phải triển khai trait Eq và Hash. HashMap dùng SipHash theo mặc định để chống lại tấn công HashDoS. Đối với khóa có thứ tự, BTreeMap cung cấp một giải pháp thay thế với truy cập O(log n) nhưng duy trì thứ tự.

### #91. Sự khác biệt giữa HashSet và HashMap trong Rust là gì?
**Mức độ:** `Junior`

HashSet<T> chỉ lưu trữ các giá trị duy nhất mà không có liên kết khóa-giá trị, trong khi HashMap<K, V> liên kết khóa với giá trị. HashSet được tối ưu để kiểm tra sự tồn tại của phần tử bằng contains(). Về mặt nội bộ, HashSet được triển khai dưới dạng HashMap<T, ()> với các giá trị rỗng.

### #92. Phương thức collect() làm gì trên một iterator?
**Mức độ:** `Junior`

collect() tiêu thụ iterator và tập hợp các phần tử của nó vào một collection. Kiểu collection đích phải triển khai FromIterator<T>. Kiểu trả về thường được suy ra từ ngữ cảnh, nếu không cú pháp turbofish .collect::<Vec<_>>() cho phép chỉ định nó. Đây là một phương thức rất mạnh mẽ để chuyển iterator thành collection.

### #93. Làm thế nào để chuyển một &str thành String trong Rust?
**Mức độ:** `Junior`

Có nhiều phương thức: to_string(), String::from() và to_owned(). to_string() khả dụng thông qua trait ToString (được triển khai qua Display). String::from() rõ ràng và đúng phong cách. to_owned() chuyển các kiểu mượn thành kiểu sở hữu. Cả ba phương thức đều cho cùng một kết quả đối với &str.

### #94. Điều gì xảy ra khi lặp qua một Vec với for item in vec?
**Mức độ:** `Junior`

Việc lặp với for item in vec sẽ tiêu thụ vector (move). Sau vòng lặp, vector không còn sử dụng được nữa vì quyền sở hữu đã được chuyển giao. Để mượn mà không tiêu thụ, hãy dùng for item in &vec (tham chiếu bất biến) hoặc for item in &mut vec (tham chiếu khả biến). Sự phân biệt này rất quan trọng đối với việc quản lý quyền sở hữu.

### #95. Làm thế nào để chèn hoặc cập nhật một giá trị trong HashMap chỉ khi khóa chưa tồn tại?
**Mức độ:** `Junior`

Phương thức entry() kết hợp với or_insert() cho phép chèn một giá trị chỉ khi khóa không tồn tại. entry() trả về một enum Entry có thể là Occupied hoặc Vacant. or_insert() chèn giá trị nếu Vacant và trả về một tham chiếu khả biến. or_insert_with() nhận một closure để khởi tạo lười.

### #96. Sử dụng phương thức nào để lấy độ dài của một Vec hoặc String?
**Mức độ:** `Junior`

Phương thức len() trả về số phần tử đối với Vec và số byte đối với String. Đối với String, len() đếm các byte UTF-8, không phải ký tự. Để đếm ký tự Unicode, hãy dùng chars().count(). is_empty() cho phép kiểm tra xem collection có rỗng hay không mà không cần tính toàn bộ độ dài.

### #97. Khóa của HashMap phải triển khai trait nào?
**Mức độ:** `Junior`

Khóa phải triển khai Eq (bằng nhau về cấu trúc) và Hash (băm). Eq cho phép so sánh các khóa để xác định sự bằng nhau, trong khi Hash tạo ra một giá trị băm để định vị các mục. Các kiểu nguyên thủy và String triển khai các trait này. Các kiểu số thực (f32, f64) không triển khai chúng vì NaN != NaN.

### #98. Làm thế nào để tạo một vector với các giá trị ban đầu?
**Mức độ:** `Junior`

Macro vec![] cho phép tạo một vector với các giá trị ban đầu một cách ngắn gọn. Ví dụ, vec![1, 2, 3] tạo ra một Vec<i32> với ba phần tử. vec![0; 5] tạo ra một vector gồm 5 số 0. Macro này tiện lợi hơn so với việc tạo một vector rỗng rồi gọi push() nhiều lần.

### #99. Làm thế nào để duyệt qua các cặp khóa-giá trị của một HashMap?
**Mức độ:** `Junior`

Duyệt qua một HashMap bằng for (key, value) in &map cho ra các tham chiếu đến các cặp khóa-giá trị. Nếu không có &, HashMap sẽ bị tiêu thụ. iter() tương đương với &map. keys() và values() cho phép duyệt chỉ qua các khóa hoặc các giá trị. iter_mut() cho phép sửa đổi các giá trị trong quá trình duyệt.

### #100. Phương thức pop() làm gì trên một Vec<T>?
**Mức độ:** `Junior`

pop() loại bỏ và trả về phần tử cuối cùng của vector được bọc trong Option<T>. Nó trả về Some(element) nếu vector không rỗng, ngược lại trả về None. Thao tác này có độ phức tạp O(1) vì nó chỉ thay đổi độ dài mà không cấp phát lại bộ nhớ. Đây là phương thức đối ứng với push() cho các thao tác LIFO (stack).

### #101. Phương thức nào cho phép nối hai String hoặc thêm một &str vào một String?
**Mức độ:** `Junior`

push_str() thêm một &str vào cuối một String hiện có. Toán tử + cũng có thể được dùng nhưng tiêu thụ String bên trái. format!() cho phép nối mà không tiêu thụ nhưng tạo ra một String mới. push_str() được ưu tiên về mặt hiệu quả vì nó sửa đổi tại chỗ mà không tạo ra cấp phát mới.

### #102. Làm thế nào để kiểm tra xem một HashSet có chứa một giá trị cụ thể không?
**Mức độ:** `Junior`

Phương thức contains() kiểm tra xem một giá trị có tồn tại trong HashSet hay không với độ phức tạp trung bình O(1). Nó nhận một tham chiếu đến giá trị cần tìm và trả về một giá trị boolean. Thao tác này dùng hash của giá trị để nhanh chóng định vị mục tiềm năng rồi so sánh bằng Eq để xác nhận sự hiện diện.

### #103. Làm thế nào để biến đổi từng phần tử của một vector và thu thập kết quả?
**Mức độ:** `Junior`

Chuỗi iter().map(|x| ...).collect() biến đổi từng phần tử. iter() tạo một iterator trên các tham chiếu, map() áp dụng một phép biến đổi, và collect() thu thập kết quả. Đối với các kiểu sở hữu, into_iter() tiêu thụ vector. Cách tiếp cận hàm này mang tính idiomatic trong Rust.

### #104. Sự khác biệt giữa iter(), iter_mut() và into_iter() là gì?
**Mức độ:** `Junior`

iter() tạo ra các tham chiếu bất biến (&T), iter_mut() các tham chiếu khả biến (&mut T), và into_iter() tiêu thụ collection và tạo ra các giá trị sở hữu (T). Lựa chọn phụ thuộc vào nhu cầu: chỉ đọc, sửa đổi tại chỗ, hoặc chuyển quyền sở hữu. into_iter() được gọi ngầm định trong for item in collection.

### #105. Làm thế nào để xóa một giá trị khỏi HashMap theo khóa của nó và lấy lại giá trị đã xóa?
**Mức độ:** `Junior`

Phương thức remove(&key) xóa mục liên kết với khóa và trả về Option<V>. Nó trả về Some(value) nếu khóa tồn tại, None nếu không. Khóa được truyền vào là một tham chiếu, không phải một giá trị sở hữu. Để xóa và lấy cặp khóa-giá trị, hãy dùng remove_entry(&key) trả về Option<(K, V)>.
