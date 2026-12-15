# 06. Quản lý state với Context

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#106** (`Junior`) — Context API trong React là gì?
- **#107** (`Junior`) — Trong React 19, khi đọc một Context, API use có thể làm gì mà useContext không làm được?
- **#108** (`Junior`) — Hook nào cho phép một component đọc giá trị được cung cấp bởi một Provider phía trên nó?
- **#109** (`Junior`) — Trong React 19, component cha cung cấp giá trị cho một Context tên ThemeContext như thế nào?
- **#110** (`Junior`) — Điều gì xảy ra nếu một component sử dụng useContext mà không có Provider cha?
- **#111** (`Junior`) — Ưu điểm chính của Context so với prop drilling là gì?
- **#112** (`Junior`) — Khi nào nên dùng Context thay vì state cục bộ với useState?
- **#113** (`Junior`) — Làm thế nào để truyền nhiều giá trị trong một Context Provider?
- **#114** (`Junior`) — Thực hành tốt nhất để cấu trúc một Context với state và hàm là gì?
- **#115** (`Junior`) — Điều gì xảy ra khi giá trị của một Context Provider thay đổi?
- **#116** (`Junior`) — Làm thế nào để tạo một custom hook để tiêu thụ Context một cách an toàn?
- **#117** (`Junior`) — Tại sao nên đặt Provider ở cấp thấp nhất có thể?
- **#118** (`Junior`) — Làm thế nào để tối ưu hóa hiệu suất của một Context thay đổi thường xuyên?
- **#119** (`Junior`) — Hậu quả của việc sử dụng object literal làm giá trị Provider là gì?
- **#120** (`Junior`) — Làm thế nào để kết hợp nhiều Context trong một ứng dụng?
- **#121** (`Junior`) — Sự khác biệt giữa Context và một thư viện như Redux là gì?
- **#122** (`Junior`) — Một component được bọc trong React.memo đọc Context bằng useContext. Điều gì xảy ra khi value của Provider thay đổi?
- **#123** (`Junior`) — Cách tiếp cận tốt nhất để kiểm thử một component sử dụng Context là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #106. Context API trong React là gì?
**Mức độ:** `Junior`

Context là cơ chế tích hợp trong React cho phép một component cung cấp dữ liệu cho mọi component nằm bên dưới nó trong cây, mà không cần thư viện bên ngoài. Nó phù hợp với dữ liệu được nhiều phần của giao diện đọc và ít thay đổi, như theme, ngôn ngữ, hoặc người dùng đã đăng nhập.

### #107. Trong React 19, khi đọc một Context, API use có thể làm gì mà useContext không làm được?
**Mức độ:** `Junior`

use(SomeContext) đọc một Context giống như useContext, nhưng không bị giới hạn ở cấp cao nhất của component: nó có thể chạy bên trong khối if và vòng lặp. Cả hai đều dùng giá trị mặc định khi không có Provider, cả hai chỉ thấy các Provider nằm phía trên component gọi chúng, và không cái nào có thể ghi vào Context.

### #108. Hook nào cho phép một component đọc giá trị được cung cấp bởi một Provider phía trên nó?
**Mức độ:** `Junior`

useContext đọc giá trị của Provider tương ứng phía trên component và đăng ký theo dõi giá trị đó, nên component sẽ render lại khi giá trị này thay đổi. useState và useReducer giữ state cục bộ, còn useEffect chạy các side effect sau khi render: không hook nào trong số đó đọc Context.

### #109. Trong React 19, component cha cung cấp giá trị cho một Context tên ThemeContext như thế nào?
**Mức độ:** `Junior`

Từ React 19, đối tượng context do createContext trả về được render trực tiếp như một provider với prop value. ThemeContext.Provider vẫn hoạt động nhưng giờ là cách viết cũ. useContext chỉ đọc giá trị, còn giá trị mặc định truyền vào createContext chỉ được áp dụng khi không có provider nào phía trên.

### #110. Điều gì xảy ra nếu một component sử dụng useContext mà không có Provider cha?
**Mức độ:** `Junior`

Không có Provider cha, useContext trả về giá trị mặc định được xác định khi gọi createContext. Nếu không có giá trị mặc định nào được chỉ định, Context sẽ có giá trị undefined. Tình huống này có thể tạo ra các lỗi tinh tế, vì vậy nên luôn kiểm tra sự hiện diện của Provider hoặc cung cấp giá trị mặc định có ý nghĩa.

### #111. Ưu điểm chính của Context so với prop drilling là gì?
**Mức độ:** `Junior`

Context loại bỏ nhu cầu truyền thủ công props qua từng cấp component trung gian. Điều này đơn giản hóa đáng kể code khi dữ liệu cần được truy cập ở nhiều cấp độ sâu. Các component trung gian không còn cần biết hoặc chuyển tiếp các props này, cải thiện khả năng bảo trì và giảm sự kết nối giữa các component.

### #112. Khi nào nên dùng Context thay vì state cục bộ với useState?
**Mức độ:** `Junior`

Context phù hợp với dữ liệu cần được truy cập bởi nhiều component ở các cấp cây khác nhau, như theme, ngôn ngữ hoặc người dùng đã xác thực. Đối với state dành riêng cho component hoặc state chỉ được chia sẻ giữa cha và con trực tiếp, useState vẫn được ưu tiên hơn vì đơn giản hơn và hiệu suất tốt hơn. Sử dụng Context cho toàn bộ state có thể tạo ra các lần render lại không cần thiết.

### #113. Làm thế nào để truyền nhiều giá trị trong một Context Provider?
**Mức độ:** `Junior`

Prop value của Provider chấp nhận bất kỳ giá trị JavaScript nào, kể cả đối tượng. Nhóm nhiều giá trị vào một đối tượng cho phép chia sẻ state và các hàm cập nhật cùng nhau. Cách tiếp cận này phổ biến để tạo context với useState hoặc useReducer, cung cấp cả dữ liệu và các hành động để sửa đổi chúng.

### #114. Thực hành tốt nhất để cấu trúc một Context với state và hàm là gì?
**Mức độ:** `Junior`

Một component Provider tùy chỉnh sở hữu state bằng useState hoặc useReducer và cung cấp nó qua Context, nhờ đó logic nằm ở một chỗ và các component tiêu thụ nhận được API rõ ràng. Tài liệu React xây dựng pattern này với useReducer và thậm chí cung cấp state và hàm dispatch qua hai Context riêng biệt bên trong cùng một Provider.

### #115. Điều gì xảy ra khi giá trị của một Context Provider thay đổi?
**Mức độ:** `Junior`

Tất cả các component tiêu thụ Context này qua useContext sẽ được tự động thông báo và cập nhật. React so sánh giá trị mới với giá trị cũ bằng Object.is, và kích hoạt render lại tất cả consumer nếu chúng khác nhau. Sự truyền bá này là tự động nhưng có thể ảnh hưởng đến hiệu suất nếu nhiều component tiêu thụ Context thay đổi thường xuyên.

### #116. Làm thế nào để tạo một custom hook để tiêu thụ Context một cách an toàn?
**Mức độ:** `Junior`

Tạo một custom hook gọi useContext và kiểm tra rằng giá trị không phải undefined là một thực hành được khuyến nghị. Điều này đảm bảo Context luôn được sử dụng bên trong Provider và cung cấp thông báo lỗi rõ ràng khi sử dụng sai. Pattern này cải thiện tính bền vững của code và tạo điều kiện thuận lợi cho việc debug.

### #117. Tại sao nên đặt Provider ở cấp thấp nhất có thể?
**Mức độ:** `Junior`

Đặt Provider gần các component thực sự cần nó sẽ giới hạn phạm vi render lại khi giá trị thay đổi. Nếu Provider quá cao trong cây, nhiều component trung gian có thể bị ảnh hưởng không cần thiết. Cách tiếp cận này cải thiện hiệu suất bằng cách cô lập các cập nhật vào cây con liên quan và giúp dễ dàng hơn trong việc lý luận về các phụ thuộc.

### #118. Làm thế nào để tối ưu hóa hiệu suất của một Context thay đổi thường xuyên?
**Mức độ:** `Junior`

Chia một Context lớn thành nhiều Context nhỏ hơn, chuyên biệt hơn cho phép các component chỉ đăng ký vào dữ liệu họ cần. Do đó, thay đổi một phần của state không kích hoạt render lại cho các component sử dụng các phần khác. Chiến lược tổng hợp này giảm đáng kể các cập nhật không cần thiết trong các ứng dụng phức tạp.

### #119. Hậu quả của việc sử dụng object literal làm giá trị Provider là gì?
**Mức độ:** `Junior`

Truyền một đối tượng được tạo trực tiếp trong JSX sẽ khiến một tham chiếu mới được tạo ra mỗi lần Provider render, dù nội dung giống nhau. Điều này kích hoạt render lại tất cả consumer vì React phát hiện thay đổi tham chiếu bằng Object.is. Sử dụng useMemo để ghi nhớ đối tượng value ngăn chặn các render lại không cần thiết này và cải thiện đáng kể hiệu suất.

### #120. Làm thế nào để kết hợp nhiều Context trong một ứng dụng?
**Mức độ:** `Junior`

Lồng nhiều Provider cho phép tạo các lớp context độc lập, mỗi lớp quản lý một khía cạnh cụ thể của state toàn cục. Cấu trúc tầng lớp này tuân theo nguyên tắc phân tách mối quan tâm và tạo điều kiện bảo trì. Các component có thể sử dụng một, nhiều hoặc không có Context nào theo nhu cầu của họ, cung cấp sự linh hoạt kiến trúc tuyệt vời.

### #121. Sự khác biệt giữa Context và một thư viện như Redux là gì?
**Mức độ:** `Junior`

Context là cơ chế truyền tải dữ liệu được tích hợp trong React, trong khi Redux là thư viện quản lý state hoàn chỉnh với middleware, devtools và các pattern nghiêm ngặt. Context phù hợp để chia sẻ dữ liệu ít thay đổi, trong khi Redux vượt trội cho state phức tạp với nhiều action, lịch sử và logic bất đồng bộ. Tuy nhiên, Context có thể thay thế Redux trong nhiều trường hợp sử dụng đơn giản.

### #122. Một component được bọc trong React.memo đọc Context bằng useContext. Điều gì xảy ra khi value của Provider thay đổi?
**Mức độ:** `Junior`

React.memo chỉ bỏ qua render khi component cha render lại với props bằng nhau. Đọc Context bằng useContext khiến component đăng ký theo dõi trực tiếp, nên một value mới của Provider sẽ làm nó render lại dù đã được memo. Để hạn chế điều này, hãy tách Context ra hoặc đọc nó ở cấp cao hơn rồi chỉ truyền phần cần thiết xuống dưới dạng prop.

### #123. Cách tiếp cận tốt nhất để kiểm thử một component sử dụng Context là gì?
**Mức độ:** `Junior`

Bọc component được kiểm thử trong Provider của nó trong quá trình test mô phỏng môi trường thực và cho phép xác minh hành vi đầy đủ. Kỹ thuật bọc này là tiêu chuẩn trong các thư viện kiểm thử như React Testing Library. Đối với các unit test độc lập, cung cấp các giá trị Context giả lập cho phép kiểm thử các kịch bản khác nhau mà không có phụ thuộc bên ngoài, đảm bảo tính mạnh mẽ và khả năng dự đoán.
