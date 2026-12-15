# 07. Request & Response

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#122** (`Junior`) — Phương thức nào của đối tượng Request cho phép lấy giá trị của một trường biểu mẫu?
- **#123** (`Junior`) — Phương thức nào cho phép kiểm tra xem một trường cụ thể có tồn tại trong request hay không?
- **#124** (`Junior`) — Phương thức nào cho phép lấy tất cả các trường của một request dưới dạng mảng?
- **#125** (`Junior`) — Làm thế nào để chỉ lấy một số trường cụ thể từ một request?
- **#126** (`Junior`) — Làm thế nào để lấy một tệp đã được tải lên qua một request HTTP?
- **#127** (`Junior`) — Phương thức nào cho phép kiểm tra xem một tập tin đã được tải lên thành công hay chưa?
- **#128** (`Junior`) — Phương thức nào trả về một phản hồi JSON từ một controller Laravel?
- **#129** (`Junior`) — Làm thế nào để thực hiện chuyển hướng đến một named route trong Laravel?
- **#130** (`Junior`) — Làm thế nào để gửi dữ liệu flash đến session trong quá trình redirect?
- **#131** (`Junior`) — Phương thức nào cho phép chuyển hướng người dùng về trang trước đó?
- **#132** (`Junior`) — Phương thức nào cho phép thiết lập cookie trong phản hồi HTTP?
- **#133** (`Junior`) — Làm thế nào để lấy giá trị cookie trong một request Laravel?
- **#134** (`Junior`) — Làm thế nào để lưu một giá trị vào session của Laravel?
- **#135** (`Junior`) — Phương thức nào cho phép lấy một giá trị đã được lưu trong session?
- **#136** (`Junior`) — Khi nào nên dùng redirect()->back()->withInput() sau khi xác thực thất bại?
- **#137** (`Junior`) — Phương thức nào cho phép trả về một view kèm dữ liệu từ một controller?
- **#138** (`Junior`) — Phương thức nào cho phép trả về một phản hồi tải xuống tệp?
- **#139** (`Junior`) — Làm thế nào để đặt mã trạng thái HTTP tùy chỉnh trong phản hồi JSON?
- **#140** (`Junior`) — Phương thức except() mang lại lợi thế gì so với only() khi xử lý dữ liệu yêu cầu?
- **#141** (`Junior`) — Sự khác biệt giữa session()->flash() và redirect()->with() đối với dữ liệu tạm thời là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #122. Phương thức nào của đối tượng Request cho phép lấy giá trị của một trường biểu mẫu?
**Mức độ:** `Junior`

Phương thức input() của đối tượng Request cho phép lấy dữ liệu được gửi qua GET, POST hoặc bất kỳ phương thức HTTP nào khác. Nó nhận tên trường làm tham số và trả về giá trị của nó, hoặc null nếu trường không tồn tại. Có thể truyền một giá trị mặc định làm tham số thứ hai để tránh các giá trị null.

### #123. Phương thức nào cho phép kiểm tra xem một trường cụ thể có tồn tại trong request hay không?
**Mức độ:** `Junior`

Phương thức has() kiểm tra xem một hoặc nhiều trường có tồn tại trong request và chứa giá trị không rỗng hay không. Nó trả về một boolean. Để chỉ kiểm tra sự tồn tại của trường ngay cả khi rỗng, hãy dùng filled() vốn kiểm tra trường tồn tại VÀ không rỗng, hoặc exists() để chỉ kiểm tra sự tồn tại mà không xác thực giá trị.

### #124. Phương thức nào cho phép lấy tất cả các trường của một request dưới dạng mảng?
**Mức độ:** `Junior`

Phương thức all() trả về toàn bộ dữ liệu của request dưới dạng mảng kết hợp. Khác với only() lọc các trường cụ thể, hay except() loại trừ một số trường, all() trả về tất cả dữ liệu đã gửi. Phương thức này hữu ích khi truyền toàn bộ dữ liệu cho việc validate hoặc xử lý tổng thể.

### #125. Làm thế nào để chỉ lấy một số trường cụ thể từ một request?
**Mức độ:** `Junior`

Phương thức only() cho phép chỉ chọn các trường mong muốn bằng cách truyền vào một mảng hoặc danh sách đối số. Điều này tránh xử lý dữ liệu không mong muốn và tăng cường bảo mật bằng cách giới hạn các trường được chấp nhận. Nó đặc biệt hữu ích trước khi chèn vào cơ sở dữ liệu để ngăn mass assignment trên các trường không được phép.

### #126. Làm thế nào để lấy một tệp đã được tải lên qua một request HTTP?
**Mức độ:** `Junior`

Phương thức file() của đối tượng Request cho phép lấy một tệp đã được tải lên. Nó trả về một thể hiện UploadedFile cung cấp các phương thức để xác thực, lưu trữ và thao tác với tệp. Bạn có thể kiểm tra xem tệp đã được tải lên hay chưa bằng hasFile(), sau đó dùng store() để tự động lưu nó vào hệ thống tệp đã được cấu hình.

### #127. Phương thức nào cho phép kiểm tra xem một tập tin đã được tải lên thành công hay chưa?
**Mức độ:** `Junior`

Phương thức hasFile() kiểm tra xem một tập tin có hiện diện trong request VÀ đã được tải lên không có lỗi hay không. Nó chỉ trả về true nếu tập tin tồn tại và hợp lệ. Đối với các kiểm tra bổ sung như loại MIME hoặc kích thước, hãy dùng các phương thức validation của Laravel hoặc các phương thức của đối tượng UploadedFile như isValid().

### #128. Phương thức nào trả về một phản hồi JSON từ một controller Laravel?
**Mức độ:** `Junior`

Hàm response()->json() trả về một phản hồi HTTP với header Content-Type application/json và tự động mã hóa dữ liệu sang JSON. Nó nhận một mảng, một đối tượng hoặc một collection và một mã trạng thái HTTP tùy chọn. Đối với API, cũng có thể trả về trực tiếp một mảng và Laravel sẽ tự động chuyển đổi nó sang JSON.

### #129. Làm thế nào để thực hiện chuyển hướng đến một named route trong Laravel?
**Mức độ:** `Junior`

Phương thức redirect()->route() cho phép chuyển hướng đến một named route được định nghĩa trong các tập tin route. Nó nhận tên route và tùy chọn một mảng tham số cho các route có segment động. Cách tiếp cận này được ưu tiên hơn redirect()->to() vì nó vẫn hợp lệ ngay cả khi URL của route thay đổi, qua đó cải thiện khả năng bảo trì của mã.

### #130. Làm thế nào để gửi dữ liệu flash đến session trong quá trình redirect?
**Mức độ:** `Junior`

Phương thức with() được nối chuỗi với redirect() cho phép lưu trữ tạm thời dữ liệu trong session chỉ cho request tiếp theo. Dữ liệu flash này tự động bị xóa sau lần truy cập đầu tiên. Đây là phương thức tiêu chuẩn để truyền các thông báo thành công hoặc lỗi sau một thao tác, có thể truy cập qua session('key') trong view đích.

### #131. Phương thức nào cho phép chuyển hướng người dùng về trang trước đó?
**Mức độ:** `Junior`

Phương thức back() chuyển hướng người dùng đến URL của trang trước đó bằng cách sử dụng header HTTP Referer. Điều này đặc biệt hữu ích sau khi xác thực biểu mẫu thất bại để quay lại biểu mẫu kèm theo lỗi. Có thể nối chuỗi withInput() để giữ lại các giá trị cũ của biểu mẫu và withErrors() để hiển thị các thông báo lỗi.

### #132. Phương thức nào cho phép thiết lập cookie trong phản hồi HTTP?
**Mức độ:** `Junior`

Phương thức cookie() được nối chuỗi với một phản hồi cho phép thêm cookie vào header HTTP. Nó nhận tên, giá trị, thời lượng tính bằng phút, path, domain và các tùy chọn bảo mật như secure và httpOnly. Laravel tự động mã hóa tất cả cookie theo mặc định thông qua middleware EncryptCookies, ngoại trừ những cookie được loại trừ một cách rõ ràng trong cấu hình.

### #133. Làm thế nào để lấy giá trị cookie trong một request Laravel?
**Mức độ:** `Junior`

Phương thức cookie() của đối tượng Request cho phép lấy giá trị của một cookie. Laravel tự động giải mã các cookie được mã hóa thông qua middleware EncryptCookies trước khi cho phép truy cập chúng. Có thể truyền một giá trị mặc định làm tham số thứ hai nếu cookie không tồn tại, qua đó tránh phải xử lý giá trị null thủ công.

### #134. Làm thế nào để lưu một giá trị vào session của Laravel?
**Mức độ:** `Junior`

Phương thức session()->put() cho phép lưu dữ liệu vào session và dữ liệu này sẽ tồn tại giữa các request. Khác với dữ liệu flash (with()), dữ liệu này vẫn ở trong session cho đến khi bị xóa rõ ràng hoặc session hết hạn. Cũng có thể dùng hàm helper session(['key' => 'value']) như một cách viết tắt hoặc $request->session()->put() thông qua đối tượng Request.

### #135. Phương thức nào cho phép lấy một giá trị đã được lưu trong session?
**Mức độ:** `Junior`

Phương thức session()->get() lấy một giá trị được lưu trong session bằng khóa của nó. Nó nhận một giá trị mặc định tùy chọn làm tham số thứ hai, giá trị này sẽ được trả về nếu khóa không tồn tại. Để vừa lấy vừa xóa đồng thời, hãy dùng pull(). Để kiểm tra sự tồn tại của một khóa, hãy dùng has(), trả về một giá trị boolean.

### #136. Khi nào nên dùng redirect()->back()->withInput() sau khi xác thực thất bại?
**Mức độ:** `Junior`

Phương thức withInput() cho phép giữ lại các giá trị cũ của biểu mẫu khi chuyển hướng về trang trước sau khi xác thực thất bại. Các giá trị này có thể truy cập thông qua hàm helper old() trong view Blade, cho phép điền sẵn các trường của biểu mẫu. Điều này cải thiện đáng kể trải nghiệm người dùng bằng cách tránh phải nhập lại toàn bộ dữ liệu sau một lỗi xác thực.

### #137. Phương thức nào cho phép trả về một view kèm dữ liệu từ một controller?
**Mức độ:** `Junior`

Hàm view() trả về một instance view Blade với dữ liệu được truyền vào tham số thứ hai dưới dạng mảng kết hợp. Dữ liệu này trở thành các biến có thể truy cập trực tiếp trong template Blade. Cũng có thể sử dụng chuỗi phương thức với with() để truyền từng dữ liệu riêng lẻ, điều này hữu ích khi cần thêm dữ liệu một cách có điều kiện.

### #138. Phương thức nào cho phép trả về một phản hồi tải xuống tệp?
**Mức độ:** `Junior`

Phương thức response()->download() buộc tải xuống tệp bằng cách gửi các header HTTP phù hợp (Content-Disposition: attachment). Nó nhận đường dẫn tệp, một tên tải xuống tùy chọn và các header tùy chỉnh. Để hiển thị tệp trong trình duyệt thay vì tải xuống, hãy dùng response()->file() vốn trả về Content-Disposition: inline.

### #139. Làm thế nào để đặt mã trạng thái HTTP tùy chỉnh trong phản hồi JSON?
**Mức độ:** `Junior`

Phương thức response()->json() chấp nhận tham số thứ hai để đặt mã trạng thái HTTP. Các mã phổ biến bao gồm 200 (OK), 201 (Created), 400 (Bad Request), 404 (Not Found), 500 (Server Error). Việc sử dụng các quy ước REST phù hợp cho mã trạng thái cải thiện khả năng tương tác của API và tạo điều kiện thuận lợi cho việc gỡ lỗi phía client.

### #140. Phương thức except() mang lại lợi thế gì so với only() khi xử lý dữ liệu yêu cầu?
**Mức độ:** `Junior`

Phương thức except() loại trừ các trường cụ thể và trả về tất cả các trường khác của yêu cầu, trong khi only() chỉ trả về các trường được yêu cầu rõ ràng. except() đặc biệt hữu ích khi muốn lấy hầu hết các trường ngoại trừ một vài trường (như _token hoặc _method), trong khi only() được ưu tiên cho một whitelist nghiêm ngặt các trường được phép, giúp cải thiện bảo mật chống lại các cuộc tấn công mass assignment.

### #141. Sự khác biệt giữa session()->flash() và redirect()->with() đối với dữ liệu tạm thời là gì?
**Mức độ:** `Junior`

Cả hai phương thức đều lưu trữ dữ liệu flash chỉ tồn tại cho yêu cầu tiếp theo, nhưng redirect()->with() kết hợp chuyển hướng VÀ lưu trữ flash trong một thao tác duy nhất, điều này mang tính đặc trưng của Laravel hơn. session()->flash() được sử dụng khi muốn flash dữ liệu mà không chuyển hướng ngay lập tức. Trên thực tế, redirect()->with() là mẫu được khuyến nghị cho các thông báo thành công/lỗi sau hành động của controller vì nó đảm bảo tính nhất quán của quy trình làm việc.
