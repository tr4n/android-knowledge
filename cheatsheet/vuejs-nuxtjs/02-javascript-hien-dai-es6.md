# 02. JavaScript hiện đại (ES6+)

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#21** (`Junior`) — Promise trong JavaScript là gì?
- **#22** (`Junior`) — Mục đích của từ khóa async đứng trước một hàm là gì?
- **#23** (`Junior`) — Toán tử optional chaining ?. làm gì trong JavaScript?
- **#24** (`Junior`) — Sự khác biệt giữa null và undefined trong JavaScript là gì?
- **#25** (`Junior`) — Làm thế nào để import một hàm có tên từ một ES6 module?
- **#26** (`Junior`) — Một hàm async trả về gì nếu không có giá trị nào được trả về một cách rõ ràng?
- **#27** (`Junior`) — Phương thức nào cho phép biến đổi từng phần tử của một mảng trong khi giữ nguyên độ dài?
- **#28** (`Junior`) — Làm thế nào để xử lý nhiều Promise song song và đợi tất cả chúng hoàn thành?
- **#29** (`Junior`) — Sự khác biệt giữa filter() và map() trên một mảng là gì?
- **#30** (`Junior`) — Toán tử nullish coalescing ?? làm gì trong JavaScript?
- **#31** (`Junior`) — Làm thế nào để khai báo một class trong JavaScript ES6?
- **#32** (`Junior`) — Phương thức nào cho phép kết hợp tất cả các phần tử của một mảng thành một giá trị duy nhất?
- **#33** (`Junior`) — Làm thế nào để bắt lỗi trong một hàm async/await?
- **#34** (`Junior`) — Sự khác biệt giữa == và === trong JavaScript là gì?
- **#35** (`Junior`) — Sự khác biệt giữa Promise.all() và Promise.race() là gì?
- **#36** (`Junior`) — Khi nào nên dùng const thay vì let để khai báo một biến?
- **#37** (`Junior`) — Làm thế nào để tạo một bản sao nông (shallow copy) của một object trong JavaScript hiện đại?
- **#38** (`Junior`) — Sự khác biệt giữa .then() và async/await khi xử lý Promise là gì?
- **#39** (`Junior`) — Làm thế nào để export nhiều hàm từ cùng một ES6 module?
- **#40** (`Junior`) — Tại sao nên dùng map() thay vì vòng lặp for để biến đổi một mảng?

---

## Câu hỏi & Câu trả lời nhanh

### #21. Promise trong JavaScript là gì?
**Mức độ:** `Junior`

Promise là một đối tượng đại diện cho sự hoàn thành hoặc thất bại cuối cùng của một thao tác bất đồng bộ. Nó cho phép xử lý các thao tác tốn thời gian (yêu cầu HTTP, đọc file) mà không chặn việc thực thi mã. Một Promise có thể có ba trạng thái: pending (đang chờ), fulfilled (đã giải quyết thành công) hoặc rejected (thất bại với một lỗi).

### #22. Mục đích của từ khóa async đứng trước một hàm là gì?
**Mức độ:** `Junior`

Từ khóa async tự động biến một hàm thành hàm bất đồng bộ luôn trả về một Promise. Ngay cả khi hàm trả về một giá trị đơn giản, giá trị đó vẫn được tự động bọc trong một Promise đã được giải quyết. Điều này cho phép dùng await bên trong hàm để chờ các Promise khác theo cách dễ đọc hơn so với then() và catch().

### #23. Toán tử optional chaining ?. làm gì trong JavaScript?
**Mức độ:** `Junior`

Toán tử optional chaining cho phép truy cập an toàn các thuộc tính lồng nhau của một đối tượng có thể là null hoặc undefined. Nếu một thuộc tính trung gian là null hoặc undefined, biểu thức trả về undefined thay vì ném ra lỗi. Điều này tránh phải viết nhiều kiểm tra thủ công và làm cho mã ngắn gọn, dễ đọc hơn.

### #24. Sự khác biệt giữa null và undefined trong JavaScript là gì?
**Mức độ:** `Junior`

undefined nghĩa là một biến đã được khai báo nhưng chưa nhận giá trị, hoặc một thuộc tính không tồn tại trên một đối tượng. null là một giá trị được gán có chủ đích để biểu thị sự vắng mặt của giá trị. Trên thực tế, undefined thường được JavaScript xử lý tự động trong khi null được lập trình viên gán thủ công để chỉ rõ rằng một biến không chứa gì cả.

### #25. Làm thế nào để import một hàm có tên từ một ES6 module?
**Mức độ:** `Junior`

Để import một hàm có tên được export bằng export, bạn phải dùng cú pháp với dấu ngoặc nhọn. Cú pháp này cho phép import cụ thể các hàm, class hoặc biến mà một module export theo tên. Có thể import nhiều named export bằng cách phân tách chúng bằng dấu phẩy bên trong dấu ngoặc nhọn. Cách tiếp cận này khác với default import vốn không dùng dấu ngoặc nhọn.

### #26. Một hàm async trả về gì nếu không có giá trị nào được trả về một cách rõ ràng?
**Mức độ:** `Junior`

Một hàm async luôn trả về một Promise. Nếu không có giá trị nào được trả về một cách rõ ràng, hàm sẽ trả về một Promise được giải quyết với giá trị undefined. Đây là hành vi mặc định của các hàm async, vốn tự động bọc mọi giá trị trả về vào một Promise. Cơ chế này đảm bảo rằng các hàm async luôn có thể được sử dụng với then(), catch() hoặc await.

### #27. Phương thức nào cho phép biến đổi từng phần tử của một mảng trong khi giữ nguyên độ dài?
**Mức độ:** `Junior`

Phương thức map() tạo ra một mảng mới bằng cách áp dụng một hàm biến đổi cho từng phần tử của mảng gốc. Mảng kết quả luôn có độ dài chính xác bằng mảng ban đầu. Đây là phương thức được ưa chuộng để biến đổi dữ liệu mà không thay đổi mảng gốc, theo các nguyên tắc của lập trình hàm. filter() làm giảm độ dài, forEach() không trả về gì, và reduce() tạo ra một giá trị duy nhất.

### #28. Làm thế nào để xử lý nhiều Promise song song và đợi tất cả chúng hoàn thành?
**Mức độ:** `Junior`

Promise.all() nhận một mảng các Promise và trả về một Promise mới được resolve khi tất cả các Promise trong mảng đã được resolve. Nếu một Promise thất bại, Promise.all() sẽ bị reject ngay lập tức với lỗi từ Promise đầu tiên thất bại. Phương thức này lý tưởng để thực thi nhiều yêu cầu HTTP song song và đợi tất cả kết quả trước khi tiếp tục, qua đó tối ưu hóa hiệu suất.

### #29. Sự khác biệt giữa filter() và map() trên một mảng là gì?
**Mức độ:** `Junior`

filter() chọn một số phần tử từ mảng dựa trên một điều kiện và trả về một mảng mới có thể ngắn hơn, trong khi map() biến đổi từng phần tử và luôn trả về một mảng có cùng độ dài. filter() được dùng để trích xuất dữ liệu khớp với tiêu chí cụ thể, còn map() được dùng để chuyển đổi hoặc sửa đổi dữ liệu trong khi giữ nguyên cấu trúc mảng ban đầu.

### #30. Toán tử nullish coalescing ?? làm gì trong JavaScript?
**Mức độ:** `Junior`

Toán tử nullish coalescing chỉ trả về toán hạng bên phải nếu toán hạng bên trái là null hoặc undefined. Khác với toán tử ||, nó không coi các giá trị falsy như 0, false hay chuỗi rỗng là lý do để trả về giá trị mặc định. Điều này khiến nó chính xác hơn khi định nghĩa giá trị mặc định trong trường hợp muốn chấp nhận 0 hoặc false là các giá trị hợp lệ.

### #31. Làm thế nào để khai báo một class trong JavaScript ES6?
**Mức độ:** `Junior`

Từ khóa class theo sau là tên class cho phép tạo một class trong ES6. Một class có thể chứa một constructor để khởi tạo các instance, các method và các property. Cú pháp class trong ES6 là syntactic sugar nằm trên hệ thống prototype của JavaScript, nhưng nó giúp code dễ đọc và quen thuộc hơn cho các lập trình viên đến từ những ngôn ngữ hướng đối tượng khác.

### #32. Phương thức nào cho phép kết hợp tất cả các phần tử của một mảng thành một giá trị duy nhất?
**Mức độ:** `Junior`

Phương thức reduce() lặp qua từng phần tử của mảng và tích lũy một giá trị thông qua một hàm reducer. Nó nhận một accumulator và giá trị hiện tại, và có thể nhận một giá trị khởi tạo tùy chọn. reduce() đặc biệt hữu ích để tính tổng, trung bình, gộp các đối tượng, hoặc chuyển đổi một mảng thành cấu trúc dữ liệu khác như một đối tượng hoặc chuỗi.

### #33. Làm thế nào để bắt lỗi trong một hàm async/await?
**Mức độ:** `Junior`

Khối try/catch là phương pháp tiêu chuẩn để xử lý lỗi trong các hàm async/await. Mã có thể ném ra lỗi được đặt trong khối try, và các lỗi được chặn bắt trong khối catch. Cách tiếp cận này giúp việc xử lý lỗi dễ đọc hơn so với việc dùng catch() trên Promise, và cho phép xử lý lỗi một cách đồng bộ trong khi làm việc với mã bất đồng bộ.

### #34. Sự khác biệt giữa == và === trong JavaScript là gì?
**Mức độ:** `Junior`

Toán tử === thực hiện so sánh nghiêm ngặt mà không chuyển đổi kiểu, trong khi == thực hiện so sánh với việc ép kiểu tự động. Ví dụ, 5 == '5' trả về true vì == chuyển đổi chuỗi thành số, nhưng 5 === '5' trả về false vì các kiểu khác nhau. Nên dùng === theo mặc định để tránh các hành vi không mong muốn liên quan đến việc chuyển đổi kiểu tự động.

### #35. Sự khác biệt giữa Promise.all() và Promise.race() là gì?
**Mức độ:** `Junior`

Promise.all() chờ tất cả các Promise được resolve và trả về một mảng gồm tất cả các kết quả, trong khi Promise.race() trả về kết quả của Promise đầu tiên hoàn thành, dù được resolve hay rejected. Promise.all() hữu ích khi tất cả các thao tác đều cần thiết, còn Promise.race() được dùng cho các tình huống như timeout hoặc khi chỉ kết quả nhanh nhất là quan trọng.

### #36. Khi nào nên dùng const thay vì let để khai báo một biến?
**Mức độ:** `Junior`

const nên được dùng cho các biến mà tham chiếu của chúng sẽ không thay đổi sau khi khởi tạo. Đối với object và array, const ngăn việc gán lại biến nhưng không ngăn việc thay đổi nội dung của chúng. Nên dùng const theo mặc định và chỉ dùng let khi cần gán lại, vì điều này giúp mã dễ dự đoán hơn và dễ phát hiện lỗi hơn.

### #37. Làm thế nào để tạo một bản sao nông (shallow copy) của một object trong JavaScript hiện đại?
**Mức độ:** `Junior`

spread operator cho phép dễ dàng tạo một bản sao nông của object bằng cách sao chép tất cả các thuộc tính có thể liệt kê của nó vào một object mới. Bản sao này là nông vì các thuộc tính lồng nhau vẫn giữ tham chiếu gốc của chúng. Để có bản sao sâu, cần dùng các thư viện chuyên dụng hoặc structuredClone(). spread operator được ưa chuộng trong JavaScript hiện đại vì tính dễ đọc và ngắn gọn.

### #38. Sự khác biệt giữa .then() và async/await khi xử lý Promise là gì?
**Mức độ:** `Junior`

async/await cung cấp cú pháp dễ đọc và đồng bộ hơn để xử lý Promise, trong khi then() sử dụng các callback được nối chuỗi. async/await giúp dễ dàng xử lý lỗi với try/catch thay vì catch(), và làm cho mã tuần tự rõ ràng hơn bằng cách tránh lồng callback. Cả hai cách tiếp cận đều có thể thay thế cho nhau vì async/await là cú pháp đường (syntactic sugar) trên nền Promise, nhưng async/await thường được ưa chuộng hơn vì tính dễ đọc.

### #39. Làm thế nào để export nhiều hàm từ cùng một ES6 module?
**Mức độ:** `Junior`

named export cho phép export nhiều hàm, class hoặc biến từ một module bằng cách dùng export trước mỗi khai báo hoặc dùng cú pháp export theo nhóm. Khác với default export vốn là duy nhất cho mỗi module, named export cho phép phơi bày nhiều phần tử công khai. Các import tương ứng dùng destructuring với dấu ngoặc nhọn để lấy cụ thể các export mong muốn.

### #40. Tại sao nên dùng map() thay vì vòng lặp for để biến đổi một mảng?
**Mức độ:** `Junior`

map() là một cách tiếp cận theo hướng hàm tạo ra một mảng mới mà không sửa đổi mảng gốc, thúc đẩy tính bất biến và làm cho mã dễ dự đoán và dễ kiểm thử hơn. Nó thể hiện rõ ý định biến đổi, ngắn gọn hơn vòng lặp for, và tránh các lỗi phổ biến như thay đổi mảng hoặc vấn đề về chỉ số. map() cũng dễ dàng kết hợp với các phương thức mảng khác như filter() và reduce().
