# 10. Iterators & Closures

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#186** (`Mid-level`) — Một kiểu phải triển khai trait nào để có thể được sử dụng trong vòng lặp for trong Rust?
- **#187** (`Mid-level`) — Phương thức nào của trait Iterator bắt buộc phải được triển khai?
- **#188** (`Mid-level`) — Sự khác biệt giữa iter(), iter_mut() và into_iter() trên Vec<T> là gì?
- **#189** (`Mid-level`) — Iterator lazy trong Rust là gì và tại sao nó quan trọng?
- **#190** (`Mid-level`) — Cú pháp đúng để định nghĩa một closure nhận hai tham số i32 và trả về tổng của chúng là gì?
- **#191** (`Mid-level`) — Nên dùng phương thức nào để biến đổi mỗi phần tử của iterator bằng cách áp dụng một hàm?
- **#192** (`Mid-level`) — Sự khác biệt chính giữa các trait Fn, FnMut và FnOnce là gì?
- **#193** (`Mid-level`) — Làm thế nào để buộc một closure sở hữu các giá trị bắt giữ thay vì mượn chúng?
- **#194** (`Mid-level`) — Nên dùng phương thức nào để lọc các phần tử của iterator dựa trên một vị từ (predicate)?
- **#195** (`Mid-level`) — Phương thức nào cho phép rút gọn một iterator thành một giá trị duy nhất bằng cách áp dụng một hàm tích lũy?
- **#196** (`Mid-level`) — Nên dùng phương thức nào để chuyển đổi một iterator thành một collection như Vec hoặc HashMap?
- **#197** (`Mid-level`) — Sự khác biệt giữa filter_map() và sự kết hợp filter() rồi map() là gì?
- **#198** (`Mid-level`) — Làm thế nào để tạo một iterator vô hạn sinh ra một dãy số từ một giá trị ban đầu?
- **#199** (`Mid-level`) — Làm thế nào để nối hai iterator để duyệt chúng tuần tự?
- **#200** (`Mid-level`) — Nên dùng phương thức nào để kết hợp hai iterator theo từng phần tử thành các cặp?
- **#201** (`Mid-level`) — Tại sao một closure không phải lúc nào cũng có thể triển khai trait Fn?
- **#202** (`Mid-level`) — Nên dùng phương thức nào để chỉ lấy n phần tử đầu tiên của một iterator?
- **#203** (`Mid-level`) — Nên dùng phương thức nào để làm phẳng một iterator chứa các iterator thành một iterator duy nhất?
- **#204** (`Mid-level`) — Sự khác biệt giữa find() và position() trên một iterator là gì?
- **#205** (`Mid-level`) — Nên dùng phương thức nào để thực thi một hành động trên mỗi phần tử mà không biến đổi iterator?
- **#206** (`Mid-level`) — Làm thế nào để truyền một hàm tiêu chuẩn (fn) vào nơi mong đợi một closure?
- **#207** (`Mid-level`) — Nên dùng phương thức nào để lặp với chỉ số của mỗi phần tử?

---

## Câu hỏi & Câu trả lời nhanh

### #186. Một kiểu phải triển khai trait nào để có thể được sử dụng trong vòng lặp for trong Rust?
**Mức độ:** `Mid-level`

Trait IntoIterator cho phép một kiểu được chuyển đổi thành iterator. Vòng lặp for tự động gọi into_iter() trên biểu thức. Các kiểu như Vec, array và range triển khai trait này theo mặc định, cho phép duyệt chúng trực tiếp bằng for.

### #187. Phương thức nào của trait Iterator bắt buộc phải được triển khai?
**Mức độ:** `Mid-level`

Phương thức next() là phương thức duy nhất bắt buộc của trait Iterator. Nó trả về Option<Self::Item>, hoặc Some(item) nếu còn phần tử, hoặc None khi quá trình lặp kết thúc. Tất cả các phương thức khác như map, filter hay collect đều có triển khai mặc định dựa trên next().

### #188. Sự khác biệt giữa iter(), iter_mut() và into_iter() trên Vec<T> là gì?
**Mức độ:** `Mid-level`

iter() trả về một iterator trên các tham chiếu bất biến (&T), iter_mut() trên các tham chiếu khả biến (&mut T), và into_iter() tiêu thụ Vec và trả về các phần tử theo giá trị (T). Lựa chọn phụ thuộc vào việc bạn muốn đọc, sửa đổi hay sở hữu các phần tử.

### #189. Iterator lazy trong Rust là gì và tại sao nó quan trọng?
**Mức độ:** `Mid-level`

Iterator trong Rust là lazy, nghĩa là chúng không thực hiện công việc nào cho đến khi được tiêu thụ bởi một phương thức kết thúc như collect(), for_each() hoặc sum(). Điều này tránh các cấp phát trung gian và tối ưu hóa chuỗi thao tác bằng cách hợp nhất chúng.

### #190. Cú pháp đúng để định nghĩa một closure nhận hai tham số i32 và trả về tổng của chúng là gì?
**Mức độ:** `Mid-level`

Cú pháp closure dùng pipe | | để bao quanh các tham số. Kiểu thường được trình biên dịch suy luận nhưng có thể được chú thích rõ ràng. Thân closure có thể là một biểu thức đơn giản hoặc một khối với dấu ngoặc nhọn cho nhiều câu lệnh.

### #191. Nên dùng phương thức nào để biến đổi mỗi phần tử của iterator bằng cách áp dụng một hàm?
**Mức độ:** `Mid-level`

Phương thức map() tạo một iterator mới áp dụng một closure cho mỗi phần tử. Nó là lazy và không làm gì cho đến khi iterator được tiêu thụ. Nó lý tưởng cho các phép biến đổi dữ liệu không có tác dụng phụ.

### #192. Sự khác biệt chính giữa các trait Fn, FnMut và FnOnce là gì?
**Mức độ:** `Mid-level`

FnOnce chỉ có thể được gọi một lần vì nó có thể tiêu thụ các giá trị bắt giữ. FnMut có thể được gọi nhiều lần và có thể sửa đổi các giá trị bắt giữ. Fn có thể được gọi nhiều lần và chỉ mượn các giá trị bắt giữ ở chế độ đọc. Các trait này tạo thành một hệ thống phân cấp: Fn hàm ý FnMut, và FnMut hàm ý FnOnce.

### #193. Làm thế nào để buộc một closure sở hữu các giá trị bắt giữ thay vì mượn chúng?
**Mức độ:** `Mid-level`

Từ khóa move trước một closure buộc nó sở hữu tất cả các biến được bắt giữ. Điều này rất quan trọng khi closure phải tồn tại lâu hơn phạm vi của các biến được bắt giữ, ví dụ khi truyền sang một thread khác bằng thread::spawn.

### #194. Nên dùng phương thức nào để lọc các phần tử của iterator dựa trên một vị từ (predicate)?
**Mức độ:** `Mid-level`

Phương thức filter() nhận một closure trả về giá trị boolean và tạo một iterator mới chỉ chứa các phần tử mà closure trả về true. Closure nhận một tham chiếu đến mỗi phần tử và không tiêu thụ nó.

### #195. Phương thức nào cho phép rút gọn một iterator thành một giá trị duy nhất bằng cách áp dụng một hàm tích lũy?
**Mức độ:** `Mid-level`

Phương thức fold() nhận một giá trị ban đầu và một closure tích lũy. Nó áp dụng closure cho mỗi phần tử trong khi duy trì một bộ tích lũy, và trả về giá trị cuối cùng. reduce() tương tự nhưng dùng phần tử đầu tiên làm giá trị ban đầu.

### #196. Nên dùng phương thức nào để chuyển đổi một iterator thành một collection như Vec hoặc HashMap?
**Mức độ:** `Mid-level`

Phương thức collect() tiêu thụ iterator và tập hợp các phần tử của nó vào một collection. Kiểu collection được xác định bằng chú thích kiểu hoặc suy luận. Nó sử dụng trait FromIterator, định nghĩa cách xây dựng một collection từ một iterator.

### #197. Sự khác biệt giữa filter_map() và sự kết hợp filter() rồi map() là gì?
**Mức độ:** `Mid-level`

filter_map() kết hợp việc lọc và biến đổi thành một thao tác duy nhất. Closure trả về Option<T>: Some(value) để giữ và biến đổi phần tử, None để loại bỏ nó. Cách này hiệu quả và đúng phong cách hơn so với việc nối filter() và map() riêng biệt.

### #198. Làm thế nào để tạo một iterator vô hạn sinh ra một dãy số từ một giá trị ban đầu?
**Mức độ:** `Mid-level`

Phương thức std::iter::successors() tạo một iterator vô hạn bằng cách áp dụng một hàm cho mỗi giá trị để sinh ra giá trị tiếp theo. Ngoài ra, std::iter::from_fn() tạo một iterator từ một closure. Các iterator này phải được giới hạn bằng take() trước khi tiêu thụ.

### #199. Làm thế nào để nối hai iterator để duyệt chúng tuần tự?
**Mức độ:** `Mid-level`

Phương thức chain() kết hợp hai iterator thành một, duyệt qua tất cả các phần tử của iterator đầu tiên rồi đến tất cả các phần tử của iterator thứ hai. Cả hai iterator phải sinh ra cùng một kiểu phần tử. Điều này hữu ích để nối các collection hoặc nguồn dữ liệu.

### #200. Nên dùng phương thức nào để kết hợp hai iterator theo từng phần tử thành các cặp?
**Mức độ:** `Mid-level`

Phương thức zip() kết hợp hai iterator bằng cách sinh ra các tuple (a, b) trong đó a đến từ iterator thứ nhất và b từ iterator thứ hai. Iterator kết quả dừng lại ngay khi một trong hai cạn kiệt. Điều này hữu ích để xử lý dữ liệu song song hoặc tạo các liên kết.

### #201. Tại sao một closure không phải lúc nào cũng có thể triển khai trait Fn?
**Mức độ:** `Mid-level`

Một closure triển khai Fn chỉ khi nó không mượn các giá trị bắt giữ ở chế độ khả biến và không tiêu thụ chúng. Nếu closure sửa đổi các giá trị bắt giữ, nó triển khai FnMut. Nếu nó tiêu thụ chúng (move), nó chỉ triển khai FnOnce. Trình biên dịch tự động chọn trait dễ dãi nhất có thể.

### #202. Nên dùng phương thức nào để chỉ lấy n phần tử đầu tiên của một iterator?
**Mức độ:** `Mid-level`

Phương thức take(n) tạo một iterator mới kết thúc sau khi sinh ra n phần tử. Điều này rất quan trọng để giới hạn các iterator vô hạn hoặc chỉ xử lý một phần của một collection lớn. Iterator gốc vẫn có thể còn các phần tử chưa được tiêu thụ.

### #203. Nên dùng phương thức nào để làm phẳng một iterator chứa các iterator thành một iterator duy nhất?
**Mức độ:** `Mid-level`

Phương thức flatten() biến đổi một iterator chứa các iterator (hoặc Option/Result) thành một iterator duy nhất chứa tất cả các phần tử bên trong. flat_map() kết hợp map() và flatten() để biến đổi mỗi phần tử thành một iterator rồi làm phẳng kết quả.

### #204. Sự khác biệt giữa find() và position() trên một iterator là gì?
**Mức độ:** `Mid-level`

find() trả về Option chứa phần tử đầu tiên thỏa mãn vị từ, trong khi position() trả về Option chứa chỉ số (usize) của phần tử đó. Cả hai đều tiêu thụ iterator cho đến khi tìm thấy phần tử hoặc đến cuối.

### #205. Nên dùng phương thức nào để thực thi một hành động trên mỗi phần tử mà không biến đổi iterator?
**Mức độ:** `Mid-level`

Phương thức for_each() tiêu thụ iterator và thực thi một closure trên mỗi phần tử vì các tác dụng phụ của nó. Khác với map(), nó không trả về một iterator mới. Nó tương đương với một vòng lặp for nhưng có thể dễ đọc hơn trong một chuỗi iterator.

### #206. Làm thế nào để truyền một hàm tiêu chuẩn (fn) vào nơi mong đợi một closure?
**Mức độ:** `Mid-level`

Các hàm tiêu chuẩn trong Rust tự động triển khai cả ba trait Fn, FnMut và FnOnce. Do đó, chúng có thể được truyền trực tiếp vào nơi mong đợi một closure. Điều này cho phép sử dụng các hàm có tên với các phương thức như map(), filter() hoặc for_each().

### #207. Nên dùng phương thức nào để lặp với chỉ số của mỗi phần tử?
**Mức độ:** `Mid-level`

Phương thức enumerate() biến đổi một iterator của T thành một iterator của (usize, T), trong đó phần tử đầu tiên của tuple là chỉ số bắt đầu từ 0. Điều này hữu ích khi cần vị trí của phần tử cùng với giá trị của nó, mà không phải duy trì một bộ đếm thủ công.
