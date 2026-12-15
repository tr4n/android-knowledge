# 01. Kiến thức cơ bản về Go

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Cú pháp đúng để khai báo một biến trong Go là gì?
- **#2** (`Junior`) — Giá trị zero của một biến kiểu int trong Go là gì?
- **#3** (`Junior`) — Sự khác biệt giữa var x int và x := 0 trong Go là gì?
- **#4** (`Junior`) — Làm thế nào để khai báo một hằng số trong Go?
- **#5** (`Junior`) — Các kiểu số cơ bản trong Go là gì?
- **#6** (`Junior`) — Kiểu cơ bản để biểu diễn văn bản trong Go là gì?
- **#7** (`Junior`) — Giá trị zero của một biến kiểu bool trong Go là gì?
- **#8** (`Junior`) — Khi nào nên dùng := thay vì var để khai báo một biến?
- **#9** (`Junior`) — Làm thế nào để khai báo một hàm trong Go?
- **#10** (`Junior`) — Đặc điểm của hàm trong Go liên quan đến giá trị trả về là gì?
- **#11** (`Junior`) — Làm thế nào để import một package trong Go?
- **#12** (`Junior`) — Điều gì xảy ra nếu một package được import nhưng không được sử dụng trong Go?
- **#13** (`Junior`) — Cú pháp của vòng lặp for trong Go là gì?
- **#14** (`Junior`) — Làm thế nào để duyệt qua một slice hoặc mảng trong Go?
- **#15** (`Junior`) — Cú pháp của câu lệnh if trong Go là gì?
- **#16** (`Junior`) — switch hoạt động như thế nào trong Go?
- **#17** (`Junior`) — Từ khóa defer trong Go là gì?
- **#18** (`Junior`) — Các câu lệnh defer được thực thi theo thứ tự nào nếu có nhiều câu lệnh?
- **#19** (`Junior`) — Quy ước đặt tên để export một symbol trong Go là gì?
- **#20** (`Junior`) — Vai trò của package main trong Go là gì?
- **#21** (`Junior`) — Làm thế nào để xử lý lỗi một cách đúng phong cách trong Go?
- **#22** (`Junior`) — Blank identifier _ làm gì trong Go?
- **#23** (`Junior`) — Sự khác biệt giữa = và := trong Go là gì?
- **#24** (`Junior`) — Bạn có thể khai báo lại một biến với := trong cùng một phạm vi trong Go không?
- **#25** (`Junior`) — Tại sao dùng defer để đóng một file thay vì một lời gọi Close() đơn giản?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Cú pháp đúng để khai báo một biến trong Go là gì?
**Mức độ:** `Junior`

Trong Go có ba cách chính để khai báo một biến: var x int (khai báo tường minh kèm kiểu), var x = 10 (khai báo có suy luận kiểu) và x := 10 (khai báo ngắn có suy luận, chỉ trong hàm). Dạng ngắn := được dùng phổ biến nhất cho biến cục bộ vì nó ngắn gọn và đúng phong cách Go.

### #2. Giá trị zero của một biến kiểu int trong Go là gì?
**Mức độ:** `Junior`

Trong Go, tất cả các biến được khởi tạo với giá trị zero theo mặc định nếu không có giá trị nào được cung cấp khi khai báo. Đối với kiểu số (int, float64), giá trị zero là 0. Đối với boolean là false, đối với string là chuỗi rỗng, và đối với con trỏ là nil. Hành vi này đảm bảo không bao giờ có biến chưa được khởi tạo trong Go.

### #3. Sự khác biệt giữa var x int và x := 0 trong Go là gì?
**Mức độ:** `Junior`

var x int khai báo một biến với giá trị zero (0) và kiểu tường minh, trong khi x := 0 dùng khai báo ngắn có suy luận kiểu. Khai báo ngắn := chỉ có thể dùng bên trong hàm, còn var có thể dùng ở cấp package. Dạng := được ưu tiên cho biến cục bộ vì ngắn gọn và đúng phong cách hơn.

### #4. Làm thế nào để khai báo một hằng số trong Go?
**Mức độ:** `Junior`

Trong Go, hằng số được khai báo bằng từ khóa const theo sau là tên và giá trị. Hằng số phải được khởi tạo khi khai báo và giá trị của nó phải được biết tại thời điểm biên dịch. Khác với biến, hằng số không thể thay đổi sau khi khai báo. Chúng thường được dùng cho các giá trị cố định như ngưỡng, giới hạn hoặc cấu hình.

### #5. Các kiểu số cơ bản trong Go là gì?
**Mức độ:** `Junior`

Go cung cấp nhiều kiểu số: int, int8, int16, int32, int64 cho số nguyên có dấu, uint, uint8, uint16, uint32, uint64 cho số nguyên không dấu, float32, float64 cho số dấu phẩy động, và complex64, complex128 cho số phức. Kiểu int có kích thước phụ thuộc vào kiến trúc (32 hoặc 64 bit). Để dễ chuyển đổi, nên dùng các kiểu tường minh như int32 hoặc int64 trong các cấu trúc dữ liệu được tuần tự hóa.

### #6. Kiểu cơ bản để biểu diễn văn bản trong Go là gì?
**Mức độ:** `Junior`

Trong Go, kiểu string biểu diễn văn bản. String trong Go là bất biến (một khi đã tạo thì không thể sửa đổi) và được mã hóa UTF-8 theo mặc định. Để thao tác với từng ký tự, Go dùng kiểu rune vốn là một alias của int32 và biểu diễn một Unicode code point. Để thao tác chuỗi hiệu quả, package strings cung cấp nhiều hàm tiện ích.

### #7. Giá trị zero của một biến kiểu bool trong Go là gì?
**Mức độ:** `Junior`

Trong Go, giá trị zero cho kiểu bool là false. Điều này có nghĩa là bất kỳ biến boolean nào được khai báo mà không khởi tạo tường minh sẽ tự động có giá trị false. Đặc tính này quan trọng để tránh các lỗi liên quan đến biến chưa khởi tạo và đảm bảo hành vi có thể dự đoán. Do đó, việc khởi tạo bool thành false một cách tường minh khi khai báo là không cần thiết.

### #8. Khi nào nên dùng := thay vì var để khai báo một biến?
**Mức độ:** `Junior`

Toán tử := (khai báo ngắn) là cách đúng phong cách trong Go để khai báo biến cục bộ bên trong hàm khi kiểu có thể được suy luận. Nó ngắn gọn hơn var và được ưu tiên trong hầu hết các trường hợp. Tuy nhiên, var vẫn cần thiết cho biến cấp package, để khai báo biến không khởi tạo (giá trị zero), hoặc khi muốn nêu rõ kiểu. Quy ước Go ưu tiên := để dễ đọc.

### #9. Làm thế nào để khai báo một hàm trong Go?
**Mức độ:** `Junior`

Trong Go, một hàm được khai báo bằng từ khóa func theo sau là tên, các tham số trong dấu ngoặc đơn kèm kiểu của chúng, kiểu trả về tùy chọn, và thân hàm trong dấu ngoặc nhọn. Ví dụ: func add(x int, y int) int. Hàm có thể có nhiều giá trị trả về, đây là một đặc điểm nổi bật của Go. Các tham số cùng kiểu có thể được nhóm lại: func add(x, y int).

### #10. Đặc điểm của hàm trong Go liên quan đến giá trị trả về là gì?
**Mức độ:** `Junior`

Go cho phép các hàm trả về nhiều giá trị, khác với hầu hết các ngôn ngữ chỉ trả về một giá trị. Tính năng này được dùng rất nhiều để trả về một giá trị kết quả kèm theo một error (mẫu xử lý lỗi). Ví dụ: func divide(a, b int) (int, error). Các giá trị trả về cũng có thể được đặt tên để cải thiện khả năng đọc và cho phép naked return. Cách tiếp cận này tránh dùng exception.

### #11. Làm thế nào để import một package trong Go?
**Mức độ:** `Junior`

Trong Go, các package được import bằng từ khóa import theo sau là đường dẫn package trong dấu nháy kép. Để import nhiều package, dùng khai báo theo nhóm với dấu ngoặc đơn. Ví dụ: import "fmt" hoặc import ("fmt", "os"). Các import không sử dụng sẽ gây ra lỗi biên dịch trong Go. Đường dẫn import thường bắt đầu bằng module (định nghĩa trong go.mod) theo sau là đường dẫn tương đối của package.

### #12. Điều gì xảy ra nếu một package được import nhưng không được sử dụng trong Go?
**Mức độ:** `Junior`

Trong Go, import một package mà không sử dụng nó sẽ gây ra lỗi biên dịch. Quy tắc nghiêm ngặt này buộc các lập trình viên giữ mã sạch và tránh các import không cần thiết làm chậm quá trình biên dịch. Để import một package chỉ vì tác dụng phụ của nó (khởi tạo), hãy dùng blank identifier gạch dưới: import _ "package". Cách tiếp cận này phổ biến cho các driver cơ sở dữ liệu hoặc plugin.

### #13. Cú pháp của vòng lặp for trong Go là gì?
**Mức độ:** `Junior`

Trong Go, for là cấu trúc vòng lặp duy nhất và rất linh hoạt. Cú pháp cơ bản là: for i := 0; i < 10; i++ { }. Bạn cũng có thể tạo một vòng lặp vô hạn với for { }, tương đương với while true trong các ngôn ngữ khác. Để duyệt qua một collection, dùng for index, value := range collection. Go không có các từ khóa while, do-while hay foreach riêng biệt, mọi thứ đều thông qua for.

### #14. Làm thế nào để duyệt qua một slice hoặc mảng trong Go?
**Mức độ:** `Junior`

Trong Go, cách đúng phong cách để duyệt qua một slice hoặc mảng là dùng for với range. Cú pháp là: for index, value := range collection. range trả về hai giá trị: chỉ số và giá trị tại chỉ số đó. Nếu không cần chỉ số, hãy dùng blank identifier: for _, value := range collection. Cách tiếp cận này an toàn và dễ đọc hơn một vòng lặp for cổ điển với bộ đếm thủ công.

### #15. Cú pháp của câu lệnh if trong Go là gì?
**Mức độ:** `Junior`

Trong Go, cú pháp if không yêu cầu dấu ngoặc đơn quanh điều kiện, nhưng dấu ngoặc nhọn là bắt buộc ngay cả với một câu lệnh duy nhất. Cú pháp: if x > 10 { }. Go cũng cho phép một khai báo ngắn trước điều kiện: if err := doSomething(); err != nil { }, trong đó err chỉ có phạm vi trong khối if/else. Tính năng này được dùng nhiều cho việc xử lý lỗi gọn gàng.

### #16. switch hoạt động như thế nào trong Go?
**Mức độ:** `Junior`

switch trong Go mạnh hơn nhiều ngôn ngữ khác. Không có fallthrough tự động (không cần break), trừ khi được yêu cầu rõ ràng bằng từ khóa fallthrough. Bạn có thể switch trên bất kỳ kiểu nào có thể so sánh được, không chỉ số nguyên. Các case có thể chứa biểu thức, và một switch không có biểu thức (switch { }) tương đương với một chuỗi if/else if. Sự linh hoạt này làm cho switch rất biểu cảm trong Go.

### #17. Từ khóa defer trong Go là gì?
**Mức độ:** `Junior`

defer cho phép trì hoãn việc thực thi một hàm cho đến khi hàm bao quanh trả về. Nó hữu ích để đảm bảo dọn dẹp tài nguyên (đóng file, mở khóa mutex, v.v.) ngay cả khi có lỗi hoặc return sớm. Các lời gọi defer được thực thi theo thứ tự LIFO (defer được gọi cuối cùng được thực thi đầu tiên). Tính năng này là trung tâm của việc quản lý tài nguyên đúng phong cách trong Go và ngăn rò rỉ tài nguyên.

### #18. Các câu lệnh defer được thực thi theo thứ tự nào nếu có nhiều câu lệnh?
**Mức độ:** `Junior`

Các lời gọi defer được xếp chồng lên một stack và thực thi theo thứ tự LIFO (Last In, First Out), nghĩa là defer được khai báo cuối cùng được thực thi đầu tiên. Điều này cho phép tôn trọng thứ tự dọn dẹp tài nguyên tự nhiên: tài nguyên được lấy cuối cùng phải được giải phóng đầu tiên. Ví dụ, nếu bạn mở một file rồi đến một lock, bạn phải giải phóng lock trước rồi mới đóng file.

### #19. Quy ước đặt tên để export một symbol trong Go là gì?
**Mức độ:** `Junior`

Trong Go, một symbol (biến, hàm, kiểu, hằng số) được export và có thể truy cập từ các package khác nếu tên của nó bắt đầu bằng chữ in hoa. Các tên bắt đầu bằng chữ thường là riêng tư trong package. Quy ước này thay thế các từ khóa public/private của các ngôn ngữ khác. Ví dụ: func ExportedFunc() là công khai, func privateFunc() là riêng tư. Đây là cách tiếp cận đơn giản và trực quan, là một phần trong triết lý đơn giản của Go.

### #20. Vai trò của package main trong Go là gì?
**Mức độ:** `Junior`

Package main là đặc biệt trong Go: nó cho biết file là một phần của chương trình thực thi chứ không phải thư viện. Một chương trình Go phải có đúng một package main chứa hàm main() đóng vai trò là điểm vào. Không có package main, mã không thể được biên dịch thành tệp thực thi. Các package khác có thể được import như thư viện nhưng không thể chạy trực tiếp.

### #21. Làm thế nào để xử lý lỗi một cách đúng phong cách trong Go?
**Mức độ:** `Junior`

Trong Go, xử lý lỗi đúng phong cách bao gồm việc trả về một giá trị error làm giá trị trả về cuối cùng của hàm. Mã gọi sau đó kiểm tra xem lỗi có non-nil hay không bằng if err != nil. Cách tiếp cận tường minh này tránh dùng exception và buộc lập trình viên xử lý từng lỗi. Go không dùng try/catch/finally. Triết lý này làm cho luồng lỗi tường minh và có thể dự đoán, đổi lại là sự dài dòng được chấp nhận.

### #22. Blank identifier _ làm gì trong Go?
**Mức độ:** `Junior`

Blank identifier gạch dưới _ cho phép bỏ qua một giá trị do hàm trả về hoặc trong khi gán nhiều giá trị. Nó hữu ích khi bạn không muốn dùng một trong các giá trị trả về (thường là chỉ số trong for range, hoặc một error mà bạn cố ý bỏ qua). Ví dụ: for _, value := range slice. Khác với biến thông thường, _ không gây ra lỗi nếu không được sử dụng. Hãy cẩn thận đừng lạm dụng việc bỏ qua lỗi.

### #23. Sự khác biệt giữa = và := trong Go là gì?
**Mức độ:** `Junior`

Toán tử := được dùng để khai báo VÀ khởi tạo một biến mới (khai báo ngắn), trong khi = chỉ được dùng để gán một giá trị cho một biến đã được khai báo. := tự động suy luận kiểu từ giá trị, còn = giả định biến đã tồn tại. Dùng := trên một biến đã tồn tại sẽ gây ra lỗi khai báo lại, trừ khi ít nhất một trong các biến trong phép gán nhiều giá trị là mới.

### #24. Bạn có thể khai báo lại một biến với := trong cùng một phạm vi trong Go không?
**Mức độ:** `Junior`

Không, bạn không thể khai báo lại một biến với := trong cùng một phạm vi. Điều này gây ra lỗi biên dịch cho biết biến đã được khai báo. Tuy nhiên, trong phép gán nhiều giá trị với :=, nếu ít nhất một trong các biến là mới, thì việc khai báo lại được cho phép đối với các biến đã tồn tại (lúc đó nó trở thành một phép gán đơn giản cho chúng). Quy tắc này ngăn ngừa các lỗi shadowing vô tình.

### #25. Tại sao dùng defer để đóng một file thay vì một lời gọi Close() đơn giản?
**Mức độ:** `Junior`

Dùng defer đảm bảo file sẽ được đóng ngay cả khi xảy ra lỗi hoặc khi hàm trả về sớm (early return, panic). Nếu không có defer, khi mã giữa lúc mở và đóng gây ra lỗi và trả về, Close() sẽ không bao giờ được gọi, gây rò rỉ tài nguyên. defer cho phép đặt việc dọn dẹp ngay sau khi lấy tài nguyên, làm cho mã an toàn và dễ bảo trì hơn. Đây là một thực hành tốt thiết yếu của Go.
