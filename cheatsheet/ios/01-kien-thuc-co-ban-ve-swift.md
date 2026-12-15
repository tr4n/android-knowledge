# 01. Kiến thức cơ bản về Swift

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Sự khác biệt giữa 'let' và 'var' trong Swift là gì?
- **#2** (`Junior`) — Kiểu dữ liệu nào được dùng để biểu diễn true hoặc false trong Swift?
- **#3** (`Junior`) — Suy luận kiểu (type inference) trong Swift là gì?
- **#4** (`Junior`) — Optional trong Swift là gì?
- **#5** (`Junior`) — Làm thế nào để giải nén (unwrap) một optional một cách an toàn bằng 'if let'?
- **#6** (`Junior`) — Vai trò của guard let khi giải nén một optional là gì?
- **#7** (`Junior`) — Toán tử hợp nhất nil (??) trong Swift là gì?
- **#8** (`Junior`) — Sự khác biệt giữa force unwrap (!) và nil coalescing (??) là gì?
- **#9** (`Junior`) — Optional chaining trong Swift là gì?
- **#10** (`Junior`) — Câu lệnh điều khiển luồng nào được dùng để thoát khỏi một vòng lặp?
- **#11** (`Junior`) — Vai trò của 'continue' trong một vòng lặp là gì?
- **#12** (`Junior`) — Tham số mặc định hoạt động như thế nào trong một hàm Swift?
- **#13** (`Junior`) — Closure trong Swift là gì?
- **#14** (`Junior`) — Hàm 'map' làm gì trên một mảng?
- **#15** (`Junior`) — Hàm filter làm gì trên một mảng?
- **#16** (`Junior`) — Hàm 'reduce' làm gì trên một mảng?
- **#17** (`Junior`) — Làm thế nào để kết hợp filter và map để biến đổi và chọn lọc dữ liệu?
- **#18** (`Junior`) — Khi nào nên dùng một hàm 'throws' lỗi?
- **#19** (`Junior`) — Sự khác biệt giữa 'try' và 'try?' trong xử lý lỗi là gì?
- **#20** (`Junior`) — Kiểu 'Result' trong Swift là gì và nó được dùng để làm gì?
- **#21** (`Junior`) — Làm thế nào để xử lý một Result bằng 'switch'?
- **#22** (`Junior`) — Cách tốt nhất để kết hợp các phép biến đổi hàm là gì?
- **#23** (`Junior`) — Việc bắt giữ môi trường (environment capture) trong một closure là gì?
- **#24** (`Junior`) — Làm thế nào để tránh một chu trình giữ (retain cycle) với một closure?
- **#25** (`Junior`) — Chiến lược tốt nhất để kết hợp do-try-catch và Result là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Sự khác biệt giữa 'let' và 'var' trong Swift là gì?
**Mức độ:** `Junior`

let khai báo một hằng số bất biến trong khi var khai báo một biến có thể thay đổi. Một hằng số không thể thay đổi sau khi khai báo, nhưng một biến có thể thay đổi giá trị. Hãy dùng let mặc định để đảm bảo an toàn và mã rõ ràng.

### #2. Kiểu dữ liệu nào được dùng để biểu diễn true hoặc false trong Swift?
**Mức độ:** `Junior`

Kiểu Bool được dùng cho các giá trị boolean true và false. Đây là kiểu cơ bản trong Swift, được dùng trong các câu điều kiện để kiểm soát luồng thực thi. Các kiểu khác phục vụ mục đích khác: Int cho số nguyên, String cho văn bản, Boolean không tồn tại trong Swift.

### #3. Suy luận kiểu (type inference) trong Swift là gì?
**Mức độ:** `Junior`

Suy luận kiểu cho phép Swift tự động xác định kiểu của một biến từ giá trị ban đầu của nó. Ví dụ, nếu bạn gán 42, Swift suy ra Int. Nếu gán văn bản, Swift suy ra String. Điều này giúp mã ngắn gọn mà không mất tính an toàn kiểu. Bạn vẫn có thể chú thích kiểu rõ ràng khi cần.

### #4. Optional trong Swift là gì?
**Mức độ:** `Junior`

Optional là một kiểu có thể chứa giá trị của một kiểu cho trước hoặc không có giá trị (nil). Optional là nền tảng trong Swift để biểu diễn sự vắng mặt của giá trị một cách an toàn. Nếu không có optional, mọi biến đều luôn phải có giá trị.

### #5. Làm thế nào để giải nén (unwrap) một optional một cách an toàn bằng 'if let'?
**Mức độ:** `Junior`

if let kiểm tra xem optional có chứa giá trị hay không và gán nó vào một biến mới trong phạm vi của nó. Điều này tránh các lỗi sập do giải nén bắt buộc. Giá trị được giải nén chỉ tồn tại trong khối if. Đây là cách an toàn và được khuyến nghị để xử lý optional.

### #6. Vai trò của guard let khi giải nén một optional là gì?
**Mức độ:** `Junior`

guard let kiểm tra một điều kiện và thoát khỏi hàm nếu nó thất bại (thoát sớm). Khác với if let, biến đã giải nén vẫn khả dụng sau khối guard. Điều này cải thiện khả năng đọc bằng cách đặt các trường hợp lỗi lên đầu. guard rất phù hợp để xác thực các điều kiện tiên quyết trong một hàm.

### #7. Toán tử hợp nhất nil (??) trong Swift là gì?
**Mức độ:** `Junior`

Toán tử ?? trả về giá trị của optional nếu khác nil, ngược lại trả về giá trị mặc định. Nó ngắn gọn hơn if let khi cung cấp giá trị mặc định. Khác với giải nén bắt buộc, toán tử này không bao giờ gây sập. Lý tưởng để xử lý các trường hợp đơn giản có giá trị dự phòng.

### #8. Sự khác biệt giữa force unwrap (!) và nil coalescing (??) là gì?
**Mức độ:** `Junior`

Force unwrap gây sập nếu giá trị là nil, trong khi toán tử nil coalescing cung cấp một giá trị mặc định. Force unwrap nguy hiểm và nên tránh trừ khi bạn chắc chắn về giá trị. Nil coalescing an toàn hơn và được khuyến nghị cho các giá trị mặc định.

### #9. Optional chaining trong Swift là gì?
**Mức độ:** `Junior`

Optional chaining cho phép gọi các phương thức hoặc thuộc tính trên một optional mà không cần giải nén nó. Nếu bất kỳ phần tử nào là nil, biểu thức trả về nil mà không gây sập. Nó thanh lịch hơn if let lồng nhau và tránh được pyramid of doom. Optional chaining trả về một optional của kết quả.

### #10. Câu lệnh điều khiển luồng nào được dùng để thoát khỏi một vòng lặp?
**Mức độ:** `Junior`

Câu lệnh break thoát ngay khỏi vòng lặp hiện tại. continue bỏ qua lần lặp hiện tại, return thoát khỏi toàn bộ hàm, và exit kết thúc chương trình. break hoạt động với for, while, repeat-while và switch.

### #11. Vai trò của 'continue' trong một vòng lặp là gì?
**Mức độ:** `Junior`

continue bỏ qua lần lặp hiện tại và chuyển sang lần tiếp theo. Nó hữu ích để bỏ qua một số giá trị mà không thoát khỏi vòng lặp. Khác với break, continue không kết thúc vòng lặp mà chỉ tiếp tục đến lần lặp tiếp theo.

### #12. Tham số mặc định hoạt động như thế nào trong một hàm Swift?
**Mức độ:** `Junior`

Tham số mặc định cho phép chỉ định một giá trị nếu không có đối số nào được cung cấp. Bạn có thể gọi hàm có hoặc không có đối số đó. Tham số mặc định giúp hàm linh hoạt hơn và giảm nhu cầu nạp chồng (overload). Các tham số có giá trị mặc định phải đứng sau những tham số không có.

### #13. Closure trong Swift là gì?
**Mức độ:** `Junior`

Closure là một khối mã độc lập có thể được lưu trữ và truyền đi. Closure bắt giữ các biến từ môi trường của nó. Chúng được dùng với map, filter, reduce và làm completion handler. Closure là các hàm ẩn danh, hạng nhất trong Swift.

### #14. Hàm 'map' làm gì trên một mảng?
**Mức độ:** `Junior`

map áp dụng một phép biến đổi cho từng phần tử và trả về một mảng mới. Nó không sửa đổi mảng gốc. map là một hàm bậc cao nhận một closure. Nó mang tính hàm hơn vòng lặp for và dễ đọc hơn. Dùng map để biến đổi dữ liệu.

### #15. Hàm filter làm gì trên một mảng?
**Mức độ:** `Junior`

filter trả về một mảng mới chỉ chứa các phần tử thỏa mãn một điều kiện boolean. Nó chỉ bao gồm các phần tử mà closure trả về true. Mảng gốc không bị sửa đổi. Lý tưởng để chọn dữ liệu cụ thể.

### #16. Hàm 'reduce' làm gì trên một mảng?
**Mức độ:** `Junior`

reduce kết hợp tất cả các phần tử của mảng thành một giá trị duy nhất. Bộ tích lũy tích lũy kết quả ở mỗi bước. reduce mạnh mẽ để tóm tắt dữ liệu, tính tổng hoặc tạo các cấu trúc phức tạp.

### #17. Làm thế nào để kết hợp filter và map để biến đổi và chọn lọc dữ liệu?
**Mức độ:** `Junior`

Nối filter rồi map để chọn lọc trước rồi biến đổi. Cách này lọc trước rồi biến đổi. Thứ tự quan trọng đối với hiệu suất: lọc giúp giảm dữ liệu trước khi biến đổi. Bạn cũng có thể đảo ngược tùy theo logic nghiệp vụ.

### #18. Khi nào nên dùng một hàm 'throws' lỗi?
**Mức độ:** `Junior`

Dùng throws khi hàm có thể thất bại một cách có thể dự đoán. Điều này cho phép mã gọi xử lý lỗi bằng try-catch. throws nghĩa là trách nhiệm xử lý lỗi thuộc về bên gọi. Lỗi phải tuân theo protocol Error. Tránh dùng throws cho các trường hợp bình thường; hãy dùng optional hoặc Result thay thế.

### #19. Sự khác biệt giữa 'try' và 'try?' trong xử lý lỗi là gì?
**Mức độ:** `Junior`

try lan truyền lỗi và phải nằm trong do-catch hoặc một hàm throwing. try? chuyển lỗi thành optional: trả về giá trị hoặc nil. try? ngắn gọn nhưng mất thông tin lỗi. try trong do-catch cho phép xử lý các lỗi cụ thể. Hãy chọn theo nhu cầu của bạn.

### #20. Kiểu 'Result' trong Swift là gì và nó được dùng để làm gì?
**Mức độ:** `Junior`

Result đóng gói hoặc một thành công hoặc một lỗi. Result là một giải pháp thay thế cho throws đối với các thao tác bất đồng bộ hoặc completion handler. Nó buộc phải xử lý cả hai trường hợp một cách rõ ràng bằng switch hoặc if case. Result mang tính hàm hơn callback và linh hoạt hơn try-catch.

### #21. Làm thế nào để xử lý một Result bằng 'switch'?
**Mức độ:** `Junior`

Dùng switch với các trường hợp success và failure để xử lý Result. Mỗi trường hợp được xử lý một cách rõ ràng. Đây là cách tiêu chuẩn để xử lý Result. Bạn cũng có thể dùng if case cho một trường hợp, nhưng switch lý tưởng cho tất cả các trường hợp.

### #22. Cách tốt nhất để kết hợp các phép biến đổi hàm là gì?
**Mức độ:** `Junior`

Nối các hàm bậc cao filter, map và reduce. Mỗi hàm được đọc từ trái sang phải, dễ đọc và mang tính khai báo. Tránh các vòng lặp lồng nhau. Sự kết hợp hàm mạnh mẽ, dễ đọc và có thể tái sử dụng. Đây là một mẫu thành ngữ trong Swift hiện đại.

### #23. Việc bắt giữ môi trường (environment capture) trong một closure là gì?
**Mức độ:** `Junior`

Một closure bắt giữ và giữ lại các biến từ môi trường của nó. Closure truy cập và có thể sửa đổi các biến bên ngoài đó. Hãy cẩn thận với các tham chiếu vòng. Closure bắt giữ giá trị theo tham chiếu, điều này có thể tạo ra rò rỉ bộ nhớ. Dùng weak hoặc unowned để tránh các chu trình giữ (retain cycle).

### #24. Làm thế nào để tránh một chu trình giữ (retain cycle) với một closure?
**Mức độ:** `Junior`

Dùng một capture list với weak self hoặc unowned self. weak self giữ yếu (có thể là nil), unowned self giữ không sở hữu (giả định khác nil). Điều này phá vỡ chu trình: closure không giữ self. Khi một lớp sở hữu một closure tham chiếu đến lớp đó, hãy dùng weak self.

### #25. Chiến lược tốt nhất để kết hợp do-try-catch và Result là gì?
**Mức độ:** `Junior`

Dùng do-try-catch cho mã đồng bộ trực tiếp, Result cho bất đồng bộ và callback. Chuyển đổi giữa chúng khi cần. Chọn theo ngữ cảnh: do-catch cho logic đơn giản, Result cho việc kết hợp phức tạp hoặc API bất đồng bộ. Cả hai cùng tồn tại trong Swift hiện đại.
