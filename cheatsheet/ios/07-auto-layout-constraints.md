# 07. Auto Layout & Constraints

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#119** (`Mid-level`) — Auto Layout trong iOS là gì?
- **#120** (`Mid-level`) — Vai trò của thuộc tính translatesAutoresizingMaskIntoConstraints là gì?
- **#121** (`Mid-level`) — Sự khác biệt giữa NSLayoutConstraint và NSLayoutAnchor là gì?
- **#122** (`Mid-level`) — Sự khác biệt giữa `constraintEqualToAnchor` và `constraintEqualToConstant` là gì?
- **#123** (`Mid-level`) — Tại sao thuộc tính `contentHuggingPriority` lại quan trọng trong Auto Layout?
- **#124** (`Mid-level`) — Vai trò của `compressionResistancePriority` trong Auto Layout là gì?
- **#125** (`Mid-level`) — Intrinsic content size của một view là gì?
- **#126** (`Mid-level`) — Làm thế nào để kết hợp UIStackView với các constraint NSLayoutAnchor để kiểm soát chi tiết?
- **#127** (`Mid-level`) — Xung đột constraint (Unsatisfiable Constraint) là gì và làm thế nào để chẩn đoán nó?
- **#128** (`Mid-level`) — NSLayoutAnchor mang lại lợi thế gì so với NSLayoutConstraint cổ điển?
- **#129** (`Mid-level`) — Làm thế nào để thay đổi priority của một constraint hiện có nhằm giải quyết xung đột?
- **#130** (`Mid-level`) — Sự khác biệt giữa `safeAreaLayoutGuide` và `layoutMarginsGuide` là gì?
- **#131** (`Mid-level`) — Làm thế nào để sử dụng Visual Format Language (VFL) với view dictionary?
- **#132** (`Mid-level`) — Việc sửa đổi một constraint với `active = false` rồi áp dụng lại có tác động gì?
- **#133** (`Mid-level`) — Tại sao cần gọi `layoutIfNeeded()` sau khi sửa đổi các constraint?
- **#134** (`Mid-level`) — Làm thế nào để quản lý các constraint khác nhau cho portrait và landscape?
- **#135** (`Mid-level`) — Vai trò của `NSLayoutConstraint.identifier` trong debugging là gì?
- **#136** (`Mid-level`) — Làm thế nào để điều chỉnh một UILabel tự động thích ứng với chiều rộng khả dụng?
- **#137** (`Mid-level`) — `invalidateIntrinsicContentSize()` có công dụng gì đối với các view tùy chỉnh?
- **#138** (`Mid-level`) — Làm thế nào để kết hợp nhiều UIStackView lồng nhau để tạo layout phức tạp?
- **#139** (`Mid-level`) — Sự khác biệt giữa `constraintEqualToAnchor` và `constraintLessThanOrEqualToAnchor` là gì?
- **#140** (`Mid-level`) — Làm thế nào để debug các vấn đề layout với công cụ Xcode (View Debugging)?
- **#141** (`Mid-level`) — Multiplier trong NSLayoutConstraint tác động đến mối quan hệ constraint như thế nào?
- **#142** (`Mid-level`) — Làm thế nào để quản lý các animation mượt mà khi sửa đổi constraint với UIView.animate?

---

## Câu hỏi & Câu trả lời nhanh

### #119. Auto Layout trong iOS là gì?
**Mức độ:** `Mid-level`

Auto Layout là một hệ thống dựa trên constraint, tự động tính toán vị trí và kích thước của view dựa trên các phụ thuộc của chúng. Nó cho phép tạo giao diện thích ứng mà không cần quản lý vị trí thủ công. Auto Layout là yếu tố thiết yếu để hỗ trợ nhiều kích thước màn hình và hướng khác nhau.

### #120. Vai trò của thuộc tính translatesAutoresizingMaskIntoConstraints là gì?
**Mức độ:** `Mid-level`

Thuộc tính này kiểm soát việc autoresizing mask có được chuyển đổi thành constraint của Auto Layout hay không. Theo mặc định nó là true, điều này có thể gây xung đột với các constraint rõ ràng. Khi sử dụng Auto Layout, cần đặt nó thành false để tránh cảnh báo và xung đột.

### #121. Sự khác biệt giữa NSLayoutConstraint và NSLayoutAnchor là gì?
**Mức độ:** `Mid-level`

NSLayoutConstraint là API cổ điển dựa trên dictionary, dài dòng hơn và dễ gây lỗi. NSLayoutAnchor là một API hiện đại, type-safe sử dụng các phương thức để tạo constraint. NSLayoutAnchor mang lại khả năng đọc tốt hơn và phát hiện lỗi tại thời điểm biên dịch.

### #122. Sự khác biệt giữa `constraintEqualToAnchor` và `constraintEqualToConstant` là gì?
**Mức độ:** `Mid-level`

constraintEqualToAnchor tạo ra một constraint liên kết hai anchor của các view khác nhau (mối quan hệ giữa các view). constraintEqualToConstant tạo ra một constraint với giá trị point cố định (mối quan hệ tuyệt đối). Cái đầu tiên cho phép sự thích ứng giữa các view, cái thứ hai đặt một kích thước hoặc khoảng cách chính xác.

### #123. Tại sao thuộc tính `contentHuggingPriority` lại quan trọng trong Auto Layout?
**Mức độ:** `Mid-level`

content hugging priority xác định khả năng kháng cự của một view đối với việc mở rộng vượt quá intrinsic content size của nó. Độ ưu tiên cao có nghĩa là view từ chối mở rộng. Điều này rất quan trọng khi nhiều view chia sẻ không gian khả dụng: view có độ ưu tiên cao nhất sẽ giữ kích thước gọn gàng.

### #124. Vai trò của `compressionResistancePriority` trong Auto Layout là gì?
**Mức độ:** `Mid-level`

Compression resistance priority xác định xu hướng của một view trong việc chống lại sự co lại dưới intrinsic size của nó. Mức độ ưu tiên cao ngăn view trở nên nhỏ hơn. Nó ngược lại với content hugging: nó bảo vệ chống lại sự nén thay vì sự mở rộng.

### #125. Intrinsic content size của một view là gì?
**Mức độ:** `Mid-level`

Intrinsic content size là kích thước tự nhiên mà một view mong muốn dựa trên nội dung của nó. UILabel tính từ văn bản, UIImageView từ hình ảnh, UIButton từ tiêu đề và hình ảnh. Auto Layout sử dụng thông tin này để xác định kích thước view mà không cần thêm constraint rõ ràng.

### #126. Làm thế nào để kết hợp UIStackView với các constraint NSLayoutAnchor để kiểm soát chi tiết?
**Mức độ:** `Mid-level`

UIStackView tự động quản lý layout của các arranged view theo distribution và alignment. Việc thêm NSLayoutAnchor cho phép ràng buộc chính UIStackView (vị trí, kích thước) trong khi để stack quản lý sự sắp xếp bên trong. Điều này kết hợp tính linh hoạt của stack với khả năng kiểm soát vị trí bên ngoài.

### #127. Xung đột constraint (Unsatisfiable Constraint) là gì và làm thế nào để chẩn đoán nó?
**Mức độ:** `Mid-level`

Xung đột xảy ra khi layout engine không thể thỏa mãn tất cả các constraint cùng một lúc (ví dụ: width=100 VÀ width=200). Việc chẩn đoán được thực hiện qua console hiển thị "Unsatisfiable Constraints" cùng với các constraint liên quan. Giảm mức độ ưu tiên của một số constraint hoặc xem xét lại logic của chúng sẽ giải quyết được vấn đề.

### #128. NSLayoutAnchor mang lại lợi thế gì so với NSLayoutConstraint cổ điển?
**Mức độ:** `Mid-level`

NSLayoutAnchor cung cấp một API hướng đối tượng type-safe với tính năng tự động hoàn thành của IDE. Nó tránh các lỗi định dạng chuỗi (Visual Format Language) và chỉ số mảng để truy cập các thuộc tính. API dễ đọc và trực quan hơn, giúp việc bảo trì dễ dàng hơn và giảm lỗi do constraint bị định dạng sai.

### #129. Làm thế nào để thay đổi priority của một constraint hiện có nhằm giải quyết xung đột?
**Mức độ:** `Mid-level`

Mỗi NSLayoutConstraint có một thuộc tính priority (giá trị 1-1000). priority 1000 nghĩa là required (bắt buộc), bất kỳ giá trị thấp hơn nào đều khiến constraint trở thành optional. iOS cung cấp các hằng số hệ thống: defaultHigh (750), defaultLow (250). Việc giảm priority cho phép engine Auto Layout chọn constraint nào sẽ bỏ qua khi xảy ra xung đột, giải quyết các tình huống unsatisfiable.

### #130. Sự khác biệt giữa `safeAreaLayoutGuide` và `layoutMarginsGuide` là gì?
**Mức độ:** `Mid-level`

safeAreaLayoutGuide đại diện cho vùng hiển thị loại trừ các vật cản hệ thống (notch iPhone X, thanh trạng thái, Home Indicator, thanh điều hướng). layoutMarginsGuide xác định các lề bên trong có thể tùy chỉnh thông qua directionalLayoutMargins. Cái đầu tiên đảm bảo nội dung luôn hiển thị trên mọi thiết bị, cái thứ hai cung cấp khoảng cách thẩm mỹ nhất quán. Cả hai đều cung cấp anchor có thể dùng với NSLayoutAnchor.

### #131. Làm thế nào để sử dụng Visual Format Language (VFL) với view dictionary?
**Mức độ:** `Mid-level`

Visual Format Language sử dụng cú pháp văn bản ASCII để mô tả constraint một cách ngắn gọn. Dictionary ánh xạ các định danh VFL tới các instance UIView thực tế. NSLayoutConstraint.constraints(withVisualFormat:) tạo ra một mảng constraint. Mặc dù dễ đọc đối với các layout đơn giản, VFL dễ gặp lỗi cú pháp khi chạy, khác với NSLayoutAnchor vốn cung cấp type safety.

### #132. Việc sửa đổi một constraint với `active = false` rồi áp dụng lại có tác động gì?
**Mức độ:** `Mid-level`

Vô hiệu hóa một constraint (active=false) sẽ loại bỏ nó khỏi hệ thống layout mà không hủy nó. Sau đó có thể sửa đổi các tham số của nó (constant, multiplier) và kích hoạt lại (active=true). Điều này tránh việc tạo/hủy đối tượng, tiết kiệm tài nguyên. Hữu ích để thay đổi động khoảng cách hoặc các mối quan hệ layout.

### #133. Tại sao cần gọi `layoutIfNeeded()` sau khi sửa đổi các constraint?
**Mức độ:** `Mid-level`

layoutIfNeeded() buộc tính toán layout ngay lập tức (đồng bộ). Auto Layout thường tính toán lại ở chu kỳ run loop tiếp theo. Nếu không có layoutIfNeeded(), các thay đổi constraint sẽ không được áp dụng trực quan cho đến chu kỳ tiếp theo. Điều này thiết yếu cho hoạt ảnh hoặc khi layout phải sẵn sàng ngay lập tức.

### #134. Làm thế nào để quản lý các constraint khác nhau cho portrait và landscape?
**Mức độ:** `Mid-level`

Hai cách tiếp cận hiệu quả: tạo các bộ constraint riêng cho từng hướng và activate/deactivate chúng một cách động. Dùng viewWillTransition(to:with:) để phát hiện xoay, hoặc override traitCollectionDidChange() để phản ứng với thay đổi size class (compact/regular). Lưu trữ constraint trong các mảng cho phép dùng NSLayoutConstraint.activate() và deactivate() để sửa đổi theo lô hiệu quả.

### #135. Vai trò của `NSLayoutConstraint.identifier` trong debugging là gì?
**Mức độ:** `Mid-level`

identifier là một chuỗi tùy chọn đặt tên cho một constraint để con người dễ nhận biết. Khi xảy ra lỗi layout, console hiển thị identifier của các constraint liên quan, giúp dễ chẩn đoán hơn. Nếu không có identifier rõ ràng, thông báo lỗi sẽ khó hiểu với các tham chiếu đối tượng. Đây là một thực hành bảo trì thiết yếu.

### #136. Làm thế nào để điều chỉnh một UILabel tự động thích ứng với chiều rộng khả dụng?
**Mức độ:** `Mid-level`

Kết hợp numberOfLines=0 (nhiều dòng) với constraintLessThanOrEqualToConstant cho chiều rộng tối đa. UILabel tính toán intrinsic size dựa trên văn bản và chiều rộng khả dụng. Thêm constraint leading/trailing vào superview buộc điều chỉnh. numberOfLines=0 cùng dynamic type đảm bảo khả năng đọc trên mọi thiết bị.

### #137. `invalidateIntrinsicContentSize()` có công dụng gì đối với các view tùy chỉnh?
**Mức độ:** `Mid-level`

Phương thức này báo cho Auto Layout biết rằng intrinsic size của một view đã thay đổi và cần được tính toán lại. Các view chuẩn (UILabel, UIButton) gọi nó tự động. Đối với view tùy chỉnh (subclass của UIView), gọi nó sau khi thay đổi nội dung buộc Auto Layout tính toán lại mà không vẽ lại toàn bộ giao diện.

### #138. Làm thế nào để kết hợp nhiều UIStackView lồng nhau để tạo layout phức tạp?
**Mức độ:** `Mid-level`

Lồng các UIStackView (ngang + dọc) cho phép cấu trúc giao diện theo phân cấp mà không cần constraint phức tạp. Mỗi stack tự động quản lý cách sắp xếp các arranged subviews theo distribution (fill, fillEqually, equalSpacing) và spacing. Thêm NSLayoutAnchor vào stack cha sẽ kiểm soát vị trí tổng thể của nó. Sử dụng Spacer (UIView rỗng) với setContentHuggingPriority mang lại sự linh hoạt cho khoảng cách động.

### #139. Sự khác biệt giữa `constraintEqualToAnchor` và `constraintLessThanOrEqualToAnchor` là gì?
**Mức độ:** `Mid-level`

constraintEqualToAnchor tạo ra mối quan hệ chặt chẽ (=): kích thước hoặc vị trí phải bằng nhau chính xác. constraintLessThanOrEqualToAnchor tạo ra mối quan hệ linh hoạt (<=): kích thước có thể nhỏ hơn hoặc bằng. Cái sau hữu ích cho các giá trị tối thiểu hoặc tối đa mà không buộc một giá trị chính xác, mang lại khả năng thích ứng với các thiết bị khác nhau.

### #140. Làm thế nào để debug các vấn đề layout với công cụ Xcode (View Debugging)?
**Mức độ:** `Mid-level`

Sử dụng View Debugging (Debug > View Hierarchy) hiển thị cây view cùng với frame và constraint của chúng. Nhấp vào một view sẽ hiển thị các constraint được áp dụng và kích thước được tính toán. Tìm các view có kích thước âm hoặc bất thường, xác định các constraint xung đột. Công cụ trực quan này bổ sung cho thông báo console để định vị vấn đề nhanh chóng.

### #141. Multiplier trong NSLayoutConstraint tác động đến mối quan hệ constraint như thế nào?
**Mức độ:** `Mid-level`

Multiplier là một hệ số tỷ lệ được áp dụng trong công thức: firstItem.attribute = secondItem.attribute * multiplier + constant. Ví dụ, multiplier=0.5 làm cho chiều rộng bằng một nửa mục tiêu. Quan trọng: multiplier là read-only sau khi tạo constraint, khác với constant vẫn có thể sửa đổi. Thiết yếu để duy trì aspect ratio thích ứng (width = height * 1.5).

### #142. Làm thế nào để quản lý các animation mượt mà khi sửa đổi constraint với UIView.animate?
**Mức độ:** `Mid-level`

Quy trình 3 bước: gọi layoutIfNeeded() TRƯỚC để thiết lập trạng thái ban đầu, sửa đổi các constraint (constant, isActive, priority), sau đó gọi layoutIfNeeded() BÊN TRONG khối UIView.animate. Nếu không có layoutIfNeeded() thứ hai, các thay đổi diễn ra ngay lập tức mà không có animation. Engine tự động nội suy các frame giữa hai trạng thái. Sử dụng các đường cong phù hợp (easeInOut, spring) để có độ mượt tự nhiên.
