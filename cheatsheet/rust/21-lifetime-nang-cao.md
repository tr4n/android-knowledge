# 21. Lifetime Nâng Cao

- **Công nghệ:** Rust (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Rust](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#408** (`Senior`) — Higher-Ranked Trait Bound (HRTB) trong Rust là gì?
- **#409** (`Senior`) — Sự khác biệt giữa fn foo<'a>(f: impl Fn(&'a str)) và fn foo(f: impl for<'a> Fn(&'a str)) là gì?
- **#410** (`Senior`) — Lifetime subtyping trong Rust là gì và 'a: 'b có nghĩa là gì?
- **#411** (`Senior`) — Variance trong Rust là gì và nó ảnh hưởng đến các kiểu generic như thế nào?
- **#412** (`Senior`) — Tại sao &mut T lại invariant đối với T trong khi &T lại covariant?
- **#413** (`Senior`) — Đặc điểm chính của lifetime 'static trong Rust là gì?
- **#414** (`Senior`) — Sự khác biệt giữa T: 'static và &'static T là gì?
- **#415** (`Senior`) — NLL (Non-Lexical Lifetimes) trong Rust là gì và nó giải quyết vấn đề gì?
- **#416** (`Senior`) — Khi nào bạn nên dùng HRTB (for<'a>) thay vì một tham số lifetime generic tường minh?
- **#417** (`Senior`) — Làm thế nào để khai báo một trait với HRTB cho một phương thức nhận một reference?
- **#418** (`Senior`) — covariance là gì và nó áp dụng cho references trong Rust trong những trường hợp nào?
- **#419** (`Senior`) — contravariance là gì và nó xuất hiện ở đâu trong Rust?
- **#420** (`Senior`) — Vai trò của PhantomData<T> trong việc quản lý variance trong Rust là gì?
- **#421** (`Senior`) — NLL đã cải thiện việc xử lý borrow trong các điều kiện và vòng lặp như thế nào?
- **#422** (`Senior`) — Làm thế nào để sử dụng một lifetime bound trên một type generic, như T: 'a?
- **#423** (`Senior`) — Tại sao Cell<T> và RefCell<T> lại invariant đối với T?
- **#424** (`Senior`) — Lifetime elision hoạt động như thế nào với HRTB trong các trait Fn?
- **#425** (`Senior`) — Lifetime subtyping giải quyết vấn đề gì khi truyền reference vào các hàm?
- **#426** (`Senior`) — HRTB tương tác như thế nào với trait object (dyn Trait)?
- **#427** (`Senior`) — Variance có tác động gì đến các collection generic như Vec<T>?

---

## Câu hỏi & Câu trả lời nhanh

### #408. Higher-Ranked Trait Bound (HRTB) trong Rust là gì?
**Mức độ:** `Senior`

Higher-Ranked Trait Bound (HRTB) cho phép chỉ định rằng một hàm hoặc một trait phải hoạt động cho mọi lifetime có thể, không chỉ một lifetime cụ thể. Cú pháp for<'a> cho biết trait bound phải được thỏa mãn cho bất kỳ lifetime 'a nào do phía gọi lựa chọn. Tính năng này thiết yếu cho các closure và callback cần nhận các tham chiếu với lifetime khác nhau.

### #409. Sự khác biệt giữa fn foo<'a>(f: impl Fn(&'a str)) và fn foo(f: impl for<'a> Fn(&'a str)) là gì?
**Mức độ:** `Senior`

Với fn foo<'a>, lifetime 'a được phía gọi cố định tại thời điểm gọi và giữ nguyên trong suốt quá trình thực thi. Với for<'a>, closure phải hoạt động cho bất kỳ lifetime nào, cho phép gọi nó nhiều lần với các tham chiếu có lifetime khác nhau. Sự phân biệt này rất quan trọng đối với các API gọi một closure nhiều lần với các tham chiếu tạm thời khác nhau.

### #410. Lifetime subtyping trong Rust là gì và 'a: 'b có nghĩa là gì?
**Mức độ:** `Senior`

Lifetime subtyping thiết lập một quan hệ subtyping giữa các lifetime. Ký hiệu 'a: 'b nghĩa là 'a sống ít nhất bằng 'b, do đó 'a là một subtype của 'b. Một tham chiếu với lifetime dài hơn có thể được dùng ở nơi mong đợi một lifetime ngắn hơn. Quan hệ này là covariant đối với các tham chiếu bất biến, cho phép truyền một tham chiếu với lifetime dài hơn vào nơi mà một lifetime ngắn hơn là đủ.

### #411. Variance trong Rust là gì và nó ảnh hưởng đến các kiểu generic như thế nào?
**Mức độ:** `Senior`

Variance mô tả cách quan hệ subtyping của một kiểu lan truyền qua các bộ khởi tạo kiểu generic. Một kiểu là covariant nếu T<'long> là subtype của T<'short> khi 'long: 'short. Nó là contravariant nếu quan hệ bị đảo ngược, và invariant nếu không tồn tại quan hệ subtyping. Trong Rust, các tham chiếu bất biến là covariant, các tham chiếu khả biến là invariant, và các tham số hàm là contravariant.

### #412. Tại sao &mut T lại invariant đối với T trong khi &T lại covariant?
**Mức độ:** `Senior`

Một tham chiếu mutable &mut T là invariant vì nó cho phép cả đọc và ghi. Nếu nó là covariant, ta có thể ghi một giá trị thuộc kiểu không chính xác. Nếu nó là contravariant, ta có thể đọc một giá trị như một kiểu không chính xác. Invariance đảm bảo kiểu được trỏ tới khớp chính xác với những gì được mong đợi. Một tham chiếu immutable &T là covariant vì nó chỉ cho phép đọc, khiến cho việc chấp nhận một subtype là an toàn.

### #413. Đặc điểm chính của lifetime 'static trong Rust là gì?
**Mức độ:** `Senior`

Lifetime 'static cho biết một tham chiếu có thể tồn tại trong suốt toàn bộ thời gian thực thi của chương trình. Các string literal tự động có lifetime 'static vì chúng được nhúng vào binary. Các kiểu owned như String hoặc Vec cũng thỏa mãn bound T: 'static vì chúng không chứa các tham chiếu có lifetime giới hạn. Cẩn thận đừng nhầm lẫn 'static với việc cấp phát bộ nhớ tĩnh.

### #414. Sự khác biệt giữa T: 'static và &'static T là gì?
**Mức độ:** `Senior`

Bound T: 'static có nghĩa là kiểu T không chứa bất kỳ tham chiếu nào có lifetime không phải 'static, bao gồm tất cả các kiểu owned như String, Vec hoặc i32. Kiểu &'static T là một tham chiếu phải tồn tại trong suốt toàn bộ thời gian của chương trình. Một String thỏa mãn T: 'static nhưng không phải là một &'static str. Sự phân biệt này quan trọng đối với các thread và closure 'static yêu cầu T: 'static, không nhất thiết là các tham chiếu 'static.

### #415. NLL (Non-Lexical Lifetimes) trong Rust là gì và nó giải quyết vấn đề gì?
**Mức độ:** `Senior`

NLL (Non-Lexical Lifetimes) là một cải tiến của borrow checker được giới thiệu trong Rust 2018. Trước NLL, các lifetime gắn liền với các scope từ vựng, khiến cho code hợp lệ bị từ chối. Với NLL, borrow checker phân tích luồng thực tế của code và kết thúc một borrow ngay khi tham chiếu không còn được sử dụng, không phải ở cuối scope. Điều này cho phép viết code tự nhiên hơn mà không cần các biến tạm nhân tạo.

### #416. Khi nào bạn nên dùng HRTB (for<'a>) thay vì một tham số lifetime generic tường minh?
**Mức độ:** `Senior`

HRTB cần thiết khi một closure hoặc hàm phải nhận các reference với lifetime khác nhau ở mỗi lần gọi. Ví dụ, một hàm lặp qua một collection và gọi một closure cho mỗi phần tử với một reference tạm thời. Nếu không có HRTB, lifetime sẽ bị cố định ở lần gọi đầu tiên. HRTB phổ biến với các trait Fn, FnMut, FnOnce và các bản triển khai trait cho hàm.

### #417. Làm thế nào để khai báo một trait với HRTB cho một phương thức nhận một reference?
**Mức độ:** `Senior`

Để khai báo một trait với HRTB, cú pháp sử dụng for<'a> trong bound. Ví dụ, đối với một trait Parser có phương thức parse nhận &'a str, bound sẽ là T: for<'a> Parser<'a>. Điều này có nghĩa là bản triển khai phải hoạt động cho tất cả các lifetime khả dĩ của input. Kỹ thuật này được dùng trong các thư viện như serde để deserialization dữ liệu với các lifetime thay đổi.

### #418. covariance là gì và nó áp dụng cho references trong Rust trong những trường hợp nào?
**Mức độ:** `Senior`

covariance có nghĩa là nếu 'long sống lâu hơn 'short ('long: 'short), thì &'long T là một subtype của &'short T. Điều này áp dụng cho các references bất biến vì luôn an toàn khi coi một reference sống lâu hơn như một reference sống ngắn hơn. Các kiểu như Vec<T>, Box<T> và Option<T> cũng covariant đối với T. Tính chất này cho phép linh hoạt hơn khi truyền references.

### #419. contravariance là gì và nó xuất hiện ở đâu trong Rust?
**Mức độ:** `Senior`

contravariance là điều ngược lại với covariance: nếu 'long: 'short, thì fn(&'short T) là một subtype của fn(&'long T). Trong Rust, contravariance xuất hiện ở các vị trí đối số của hàm. Một hàm có thể nhận bất kỳ reference ngắn nào cũng có thể nhận một reference dài. PhantomData<fn(T)> được dùng để làm cho một kiểu trở nên contravariant đối với T khi cần.

### #420. Vai trò của PhantomData<T> trong việc quản lý variance trong Rust là gì?
**Mức độ:** `Senior`

PhantomData<T> là một type zero-sized cho compiler biết rằng một type có liên quan logic với T mà thực tế không chứa T. Nó ảnh hưởng đến variance của type bao bọc nó. PhantomData<T> làm cho type đó covariant đối với T, PhantomData<fn(T)> làm cho nó contravariant, và PhantomData<*mut T> hoặc PhantomData<fn(T) -> T> làm cho nó invariant. Điều này rất cần thiết cho các triển khai unsafe và các abstraction cấp thấp.

### #421. NLL đã cải thiện việc xử lý borrow trong các điều kiện và vòng lặp như thế nào?
**Mức độ:** `Senior`

Trước NLL, một borrow trong nhánh if kéo dài đến cuối khối bao quanh nó ngay cả khi nhánh đó không được thực thi. Với NLL, borrow checker phân tích control flow graph và hiểu rằng các borrow trong những nhánh loại trừ lẫn nhau không chồng lấn. Tương tự với các vòng lặp, một borrow trong phần thân không còn ngăn cản các mutation sau vòng lặp nếu tham chiếu không còn được sử dụng.

### #422. Làm thế nào để sử dụng một lifetime bound trên một type generic, như T: 'a?
**Mức độ:** `Senior`

Bound T: 'a có nghĩa là tất cả các tham chiếu chứa trong T phải sống ít nhất bằng 'a. Điều này cần thiết khi một struct lưu trữ cả một type generic T và một tham chiếu với lifetime 'a. Nếu T chứa các tham chiếu ngắn hơn 'a, điều này có thể tạo ra các tham chiếu treo (dangling). Bound này đảm bảo rằng T sẽ không làm vô hiệu các tham chiếu 'a của struct.

### #423. Tại sao Cell<T> và RefCell<T> lại invariant đối với T?
**Mức độ:** `Senior`

Cell<T> và RefCell<T> cho phép interior mutability, nghĩa là chúng có thể sửa đổi nội dung của mình ngay cả thông qua một tham chiếu được chia sẻ. Nếu Cell<&'long T> có thể được chuyển đổi thành Cell<&'short T>, người ta có thể ghi một tham chiếu ngắn và đọc lại nó như một tham chiếu dài, tạo ra một tham chiếu treo (dangling). Invariance ngăn chặn việc chuyển đổi nguy hiểm này và đảm bảo soundness của type.

### #424. Lifetime elision hoạt động như thế nào với HRTB trong các trait Fn?
**Mức độ:** `Senior`

Khi viết Fn(&str) -> &str mà không có annotation, Rust tự động áp dụng một HRTB ngầm định: for<'a> Fn(&'a str) -> &'a str. Điều này có nghĩa là closure phải hoạt động với mọi lifetime input có thể có, và lifetime output được gắn với input. Elision này làm cho code ngắn gọn hơn trong khi vẫn giữ đúng ngữ nghĩa cho các closure làm việc với reference.

### #425. Lifetime subtyping giải quyết vấn đề gì khi truyền reference vào các hàm?
**Mức độ:** `Senior`

Lifetime subtyping cho phép truyền một reference có lifetime dài hơn vào một hàm mong đợi lifetime ngắn hơn. Không có subtyping, sẽ không thể truyền một reference 'static vào một hàm mong đợi 'a. Sự linh hoạt này là thiết yếu cho tính tiện dụng của ngôn ngữ, vì string literals ('static) có thể được dùng ở bất cứ nơi nào một &str với lifetime bất kỳ được mong đợi.

### #426. HRTB tương tác như thế nào với trait object (dyn Trait)?
**Mức độ:** `Senior`

Trait object có HRTB cần được chú ý đặc biệt. Ví dụ, Box<dyn for<'a> Fn(&'a str)> tạo ra một trait object cho một closure chấp nhận reference với lifetime bất kỳ. Không có HRTB tường minh, lifetime sẽ bị cố định tại thời điểm tạo trait object. HRTB là thiết yếu cho các callback được lưu trữ mà phải được gọi với reference có nhiều lifetime khác nhau.

### #427. Variance có tác động gì đến các collection generic như Vec<T>?
**Mức độ:** `Senior`

Vec<T> là covariant đối với T, nghĩa là Vec<&'long str> là một subtype của Vec<&'short str> khi 'long: 'short. Điều này hoạt động vì Vec không cho phép chèn các phần tử mới thông qua một shared reference. Nếu Vec là invariant, sẽ không thể truyền một Vec gồm các reference dài vào một hàm mong đợi các reference ngắn hơn, làm giảm đáng kể tính linh hoạt.
