# 01. Cơ bản về C#

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Biến trong C# là gì?
- **#2** (`Junior`) — Sự khác biệt giữa biến và hằng số trong C# là gì?
- **#3** (`Junior`) — Kiểu nào phù hợp để lưu một số nguyên đơn giản trong C#?
- **#4** (`Junior`) — Nên dùng kiểu nào để lưu giá trị đúng/sai trong C#?
- **#5** (`Junior`) — Cú pháp đúng để khai báo một hằng số trong C# là gì?
- **#6** (`Junior`) — Câu lệnh if trong C# dùng để làm gì?
- **#7** (`Junior`) — Nên dùng vòng lặp nào để lặp một số lần đã biết?
- **#8** (`Junior`) — Sự khác biệt giữa vòng lặp while và do-while là gì?
- **#9** (`Junior`) — Lớp (class) trong C# là gì?
- **#10** (`Junior`) — Từ khóa new dùng để làm gì khi tạo một đối tượng?
- **#11** (`Junior`) — Constructor trong C# là gì?
- **#12** (`Junior`) — Interface trong C# là gì?
- **#13** (`Junior`) — Một lớp triển khai một interface trong C# như thế nào?
- **#14** (`Junior`) — Exception trong C# là gì?
- **#15** (`Junior`) — Cấu trúc đúng để xử lý các exception là gì?
- **#16** (`Junior`) — Làm thế nào để ném một exception thủ công trong C#?
- **#17** (`Junior`) — Bộ điều chỉnh truy cập nào làm cho một thành viên chỉ có thể truy cập trong lớp của nó?
- **#18** (`Junior`) — Khi nào nên sử dụng bộ điều chỉnh protected?
- **#19** (`Junior`) — struct trong C# là gì?
- **#20** (`Junior`) — Khi nào nên ưu tiên dùng struct hơn class?
- **#21** (`Junior`) — Sự khác biệt giữa const và readonly là gì?
- **#22** (`Junior`) — Điều gì xảy ra nếu một ngoại lệ không được bắt?
- **#23** (`Junior`) — Khi nào nên dùng switch thay vì nhiều câu lệnh if-else?
- **#24** (`Junior`) — Thực hành tốt nhất để đặt tên interface trong C# là gì?
- **#25** (`Junior`) — Tại sao nên tránh bắt Exception một cách chung chung?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Biến trong C# là gì?
**Mức độ:** `Junior`

Biến là một vùng lưu trữ có tên trong bộ nhớ, chứa một giá trị có thể được thay đổi trong quá trình thực thi chương trình. Mỗi biến có một kiểu xác định nó có thể chứa những giá trị nào và những phép toán nào được phép. Khai báo biến với kiểu rõ ràng cho phép compiler kiểm tra tính nhất quán của mã và tối ưu hóa việc sử dụng bộ nhớ.

### #2. Sự khác biệt giữa biến và hằng số trong C# là gì?
**Mức độ:** `Junior`

Một biến có thể thay đổi giá trị sau khi khởi tạo, trong khi một hằng số nhận giá trị tại thời điểm biên dịch và giữ cố định trong suốt vòng đời của chương trình. Hằng số được khai báo bằng từ khóa const và phải được khởi tạo với một giá trị đã biết tại thời điểm biên dịch. Dùng hằng số cho các giá trị bất biến giúp cải thiện khả năng đọc và cho phép compiler tối ưu hóa.

### #3. Kiểu nào phù hợp để lưu một số nguyên đơn giản trong C#?
**Mức độ:** `Junior`

Kiểu int là kiểu số nguyên được sử dụng phổ biến nhất trong C# để lưu các số nguyên. Nó chiếm 32 bit trong bộ nhớ và có thể chứa các giá trị từ khoảng -2 tỷ đến +2 tỷ. Với hầu hết các trường hợp sử dụng liên quan đến bộ đếm, chỉ số hay số lượng, int mang lại sự cân bằng tốt giữa phạm vi giá trị và hiệu năng.

### #4. Nên dùng kiểu nào để lưu giá trị đúng/sai trong C#?
**Mức độ:** `Junior`

Kiểu bool được thiết kế riêng để lưu các giá trị boolean, tức là true hoặc false. Nó được dùng cho các điều kiện, cờ và trạng thái nhị phân trong mã. Khác với những ngôn ngữ khác chấp nhận số nguyên làm giá trị boolean, C# áp đặt sự phân biệt nghiêm ngặt giữa kiểu số và kiểu boolean để tránh lỗi.

### #5. Cú pháp đúng để khai báo một hằng số trong C# là gì?
**Mức độ:** `Junior`

Trong C#, một hằng số được khai báo bằng từ khóa const theo sau là kiểu, tên và giá trị được gán. Giá trị phải được biết tại thời điểm biên dịch và không thể là kết quả của một phép tính tại runtime. Hằng số ngầm định là static và thuộc về kiểu chứ không phải một instance, cho phép truy cập mà không cần tạo đối tượng.

### #6. Câu lệnh if trong C# dùng để làm gì?
**Mức độ:** `Junior`

Câu lệnh if cho phép thực thi có điều kiện một khối mã chỉ khi một điều kiện boolean được đánh giá là true. Nó tạo nền tảng cho control flow bằng cách cho phép tạo các nhánh trong quá trình thực thi chương trình. Có thể kết hợp if với else và else if để xử lý nhiều trường hợp và tạo ra logic quyết định toàn diện.

### #7. Nên dùng vòng lặp nào để lặp một số lần đã biết?
**Mức độ:** `Junior`

Vòng lặp for là lý tưởng khi số lần lặp được biết trước. Nó kết hợp khởi tạo, điều kiện tiếp tục và tăng giá trị trong một dòng duy nhất, giúp mã gọn gàng và dễ đọc hơn. Để duyệt qua các collection, vòng lặp foreach thường được ưa chuộng vì nó đơn giản hóa cú pháp và tránh lỗi chỉ số.

### #8. Sự khác biệt giữa vòng lặp while và do-while là gì?
**Mức độ:** `Junior`

Vòng lặp while kiểm tra điều kiện trước mỗi lần lặp, nghĩa là thân vòng lặp có thể không bao giờ chạy nếu điều kiện sai ngay từ đầu. Vòng lặp do-while thực thi thân ít nhất một lần rồi mới kiểm tra điều kiện. Chọn do-while khi cần ít nhất một lần thực thi, chẳng hạn như để xác thực dữ liệu người dùng nhập vào.

### #9. Lớp (class) trong C# là gì?
**Mức độ:** `Junior`

Lớp là một khuôn mẫu hoặc blueprint định nghĩa cấu trúc và hành vi của các đối tượng. Nó đóng gói dữ liệu dưới dạng các trường và thuộc tính, cùng với chức năng dưới dạng các phương thức. Lớp là kiểu tham chiếu, nghĩa là biến kiểu lớp lưu trữ một tham chiếu tới đối tượng trong bộ nhớ chứ không phải chính đối tượng đó.

### #10. Từ khóa new dùng để làm gì khi tạo một đối tượng?
**Mức độ:** `Junior`

Từ khóa new cấp phát bộ nhớ cho một thể hiện (instance) mới của một lớp và gọi hàm khởi tạo (constructor) để khởi tạo đối tượng. Nếu không có new, sẽ không thể tạo thể hiện của lớp vì bộ nhớ không được dành riêng. Hàm khởi tạo được gọi có thể nhận tham số để cấu hình trạng thái ban đầu của đối tượng khi cần.

### #11. Constructor trong C# là gì?
**Mức độ:** `Junior`

Constructor là một phương thức đặc biệt có cùng tên với lớp và được gọi tự động khi tạo một thể hiện bằng new. Nó cho phép khởi tạo các trường của đối tượng và thực hiện mọi thiết lập cần thiết. Nếu không có constructor nào được định nghĩa, trình biên dịch sẽ cung cấp một constructor mặc định không tham số.

### #12. Interface trong C# là gì?
**Mức độ:** `Junior`

Một interface định nghĩa một hợp đồng mà các lớp phải tuân thủ bằng cách triển khai các thành viên của nó. Nó khai báo các chữ ký cho phương thức, thuộc tính, sự kiện hoặc indexer mà không cung cấp phần triển khai. Các interface cho phép tính đa hình và sự liên kết lỏng lẻo giữa các thành phần, tạo điều kiện cho kiểm thử đơn vị và tiêm phụ thuộc.

### #13. Một lớp triển khai một interface trong C# như thế nào?
**Mức độ:** `Junior`

Một lớp triển khai một interface bằng cách liệt kê nó sau dấu hai chấm trong phần khai báo, sau đó cung cấp mã cho tất cả các thành viên được định nghĩa bởi interface. Tất cả các thành viên của interface phải được triển khai, nếu không mã sẽ không biên dịch được. Một lớp có thể triển khai nhiều interface, mang lại sự linh hoạt cao trong thiết kế.

### #14. Exception trong C# là gì?
**Mức độ:** `Junior`

Exception là một đối tượng đại diện cho một lỗi hoặc tình huống bất thường xảy ra trong quá trình thực thi chương trình. Nó làm gián đoạn luồng thực thi bình thường và lan truyền lên ngăn xếp lời gọi cho đến khi được bắt bởi khối catch hoặc khiến chương trình kết thúc. Exception cho phép tách biệt logic nghiệp vụ khỏi việc xử lý lỗi.

### #15. Cấu trúc đúng để xử lý các exception là gì?
**Mức độ:** `Junior`

Cấu trúc try-catch cho phép bắt và xử lý các exception. Mã có khả năng ném exception được đặt trong khối try, và việc xử lý lỗi nằm trong khối catch. Khối finally tùy chọn luôn được thực thi dù exception có được ném ra hay không, lý tưởng để giải phóng tài nguyên như kết nối hoặc tệp tin.

### #16. Làm thế nào để ném một exception thủ công trong C#?
**Mức độ:** `Junior`

Từ khóa throw cho phép ném exception thủ công bằng cách tạo một instance của kiểu exception với new. Nên sử dụng các kiểu exception phù hợp như ArgumentException cho tham số không hợp lệ hoặc InvalidOperationException cho các thao tác không được phép trong trạng thái hiện tại.

### #17. Bộ điều chỉnh truy cập nào làm cho một thành viên chỉ có thể truy cập trong lớp của nó?
**Mức độ:** `Junior`

Bộ điều chỉnh private giới hạn quyền truy cập thành viên chỉ trong lớp nơi nó được khai báo. Đây là cấp độ đóng gói nghiêm ngặt nhất và được khuyến nghị làm mặc định cho các trường nhằm bảo vệ trạng thái nội bộ của lớp. Việc truy cập dữ liệu private sau đó được thực hiện thông qua các thuộc tính hoặc phương thức public.

### #18. Khi nào nên sử dụng bộ điều chỉnh protected?
**Mức độ:** `Junior`

Bộ điều chỉnh protected cho phép truy cập thành viên từ chính lớp đó và các lớp dẫn xuất của nó. Nó hữu ích cho các thành viên mà lớp con cần sử dụng hoặc ghi đè, đồng thời ẩn chúng khỏi mã bên ngoài. Đây là sự thỏa hiệp giữa private quá hạn chế và public phơi bày quá nhiều.

### #19. struct trong C# là gì?
**Mức độ:** `Junior`

struct là một kiểu giá trị nhẹ tương tự như lớp nhưng được lưu trữ trực tiếp trên stack thay vì heap. Không giống như lớp, struct được sao chép theo giá trị khi gán và truyền tham số. Chúng phù hợp với các cấu trúc dữ liệu nhỏ và bất biến như tọa độ, ngày tháng hoặc số tiền.

### #20. Khi nào nên ưu tiên dùng struct hơn class?
**Mức độ:** `Junior`

Ưu tiên dùng struct cho các cấu trúc dữ liệu nhỏ và bất biến đại diện cho một giá trị khái niệm duy nhất. Struct tránh được việc cấp phát trên heap và áp lực lên bộ thu gom rác, cải thiện hiệu năng cho các kiểu được tạo và hủy thường xuyên. Tránh dùng struct cho các kiểu có nhiều trường hoặc hành vi phức tạp.

### #21. Sự khác biệt giữa const và readonly là gì?
**Mức độ:** `Junior`

const định nghĩa một giá trị tại thời điểm biên dịch và được nhúng trực tiếp vào mã đã biên dịch, trong khi readonly được khởi tạo tại thời điểm chạy, hoặc khi khai báo hoặc trong hàm khởi tạo. Hãy dùng const cho các giá trị thực sự không đổi và biết được khi biên dịch, và readonly cho các giá trị phụ thuộc vào cấu hình hoặc các phép tính lúc chạy.

### #22. Điều gì xảy ra nếu một ngoại lệ không được bắt?
**Mức độ:** `Junior`

Một ngoại lệ không được bắt sẽ lan truyền lên ngăn xếp lệnh gọi cho đến khi đạt tới điểm vào của chương trình. Nếu vẫn không được xử lý, runtime .NET sẽ chấm dứt ứng dụng và hiển thị thông tin ngoại lệ. Vì vậy, điều quan trọng là cung cấp các bộ xử lý ngoại lệ ở cấp độ thích hợp để tránh những lần chấm dứt bất ngờ.

### #23. Khi nào nên dùng switch thay vì nhiều câu lệnh if-else?
**Mức độ:** `Junior`

Hãy dùng switch khi một biến duy nhất được so sánh với nhiều giá trị hằng khác nhau. switch dễ đọc hơn nhiều câu lệnh if-else nối tiếp và có thể hiệu quả hơn vì trình biên dịch có thể tối ưu hóa nó. Từ C# 8, pattern matching đã làm phong phú đáng kể khả năng của switch với các biểu thức ngắn gọn hơn.

### #24. Thực hành tốt nhất để đặt tên interface trong C# là gì?
**Mức độ:** `Junior`

Theo quy ước trong C#, tên interface bắt đầu bằng chữ I in hoa, theo sau là tên ở dạng PascalCase, chẳng hạn như IDisposable hoặc IEnumerable. Quy ước này cho phép nhận biết ngay rằng một kiểu là interface chứ không phải là lớp. Nó được áp dụng phổ biến trong hệ sinh thái .NET và các thư viện chuẩn.

### #25. Tại sao nên tránh bắt Exception một cách chung chung?
**Mức độ:** `Junior`

Bắt Exception một cách chung chung sẽ che giấu tất cả các loại lỗi, bao gồm cả những lỗi không nên khôi phục như OutOfMemoryException hoặc StackOverflowException. Cách làm này khiến việc gỡ lỗi trở nên khó khăn và có thể che giấu các lỗi nghiêm trọng. Nên bắt các loại ngoại lệ cụ thể để xử lý từng trường hợp một cách phù hợp.
