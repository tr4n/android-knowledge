# 05. UserDefaults & Keychain

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#79** (`Junior`) — UserDefaults trong iOS là gì?
- **#80** (`Junior`) — Keychain Services trong iOS là gì?
- **#81** (`Junior`) — Làm thế nào để truy cập instance chuẩn của UserDefaults?
- **#82** (`Junior`) — UserDefaults có thể lưu trữ trực tiếp những kiểu dữ liệu nào?
- **#83** (`Junior`) — Khi nào thì nên sử dụng UserDefaults thay vì Keychain?
- **#84** (`Junior`) — Làm thế nào để xóa một giá trị được lưu trong UserDefaults?
- **#85** (`Junior`) — Sự khác biệt chính giữa SecItemAdd và SecItemCopyMatching là gì?
- **#86** (`Junior`) — Trường hợp sử dụng nào là tối ưu để dùng SecItemUpdate?
- **#87** (`Junior`) — Thuộc tính kSecAttrAccessible nào đảm bảo truy cập Keychain chỉ sau khi mở khóa thiết bị?
- **#88** (`Junior`) — Tại sao không bao giờ nên lưu mật khẩu dưới dạng văn bản thuần trong UserDefaults?
- **#89** (`Junior`) — Làm thế nào để triển khai xác thực sinh trắc học để truy cập một mục Keychain?
- **#90** (`Junior`) — Rủi ro của việc sao lưu dữ liệu UserDefaults lên iCloud là gì?
- **#91** (`Junior`) — Khi nào sử dụng Keychain Access Groups để chia sẻ dữ liệu giữa các ứng dụng?
- **#92** (`Junior`) — Làm thế nào để xử lý các lỗi SecItem khi thêm một mục vào Keychain?
- **#93** (`Junior`) — Sử dụng thuộc tính nào để dữ liệu Keychain tồn tại sau khi khôi phục từ bản sao lưu trên thiết bị khác?
- **#94** (`Junior`) — Trình tự đúng để bảo mật xác thực là gì: lưu trữ một token và truy xuất nó?
- **#95** (`Junior`) — Làm thế nào để triển khai việc di chuyển dữ liệu an toàn từ UserDefaults sang Keychain?
- **#96** (`Junior`) — Việc sử dụng kSecAttrAccessibleAlways gây ra rủi ro gì cho dữ liệu nhạy cảm?
- **#97** (`Junior`) — Làm thế nào để xác thực rằng dữ liệu đã được lưu đúng cách trong Keychain?
- **#98** (`Junior`) — Phương pháp tốt nhất để quản lý việc hết hạn của các token được lưu trong Keychain là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #79. UserDefaults trong iOS là gì?
**Mức độ:** `Junior`

UserDefaults là một hệ thống lưu trữ đơn giản để duy trì dữ liệu không nhạy cảm như tùy chọn của người dùng. Dữ liệu được lưu trữ ở định dạng plist trên đĩa và dễ dàng truy cập. Tuy nhiên, dữ liệu không được mã hóa, vì vậy thông tin nhạy cảm như mật khẩu hoặc token xác thực không bao giờ nên được lưu trữ ở đó.

### #80. Keychain Services trong iOS là gì?
**Mức độ:** `Junior`

Keychain Services là một API bảo mật cho phép lưu trữ dữ liệu nhạy cảm một cách được mã hóa và an toàn. Nó sử dụng Secure Enclave trên các thiết bị hiện đại để bảo vệ dữ liệu. Keychain là phương pháp được khuyến nghị để lưu trữ mật khẩu, token, chứng chỉ và các thông tin quan trọng khác đối với bảo mật của ứng dụng.

### #81. Làm thế nào để truy cập instance chuẩn của UserDefaults?
**Mức độ:** `Junior`

UserDefaults.standard là phương thức chuẩn để truy cập instance được chia sẻ mặc định trên toàn bộ ứng dụng. Instance này tự động lưu dữ liệu vào đĩa. Có thể tạo các instance có tên bằng init(suiteName:) để chia sẻ dữ liệu giữa một ứng dụng và các tiện ích mở rộng của nó thông qua App Groups, nhưng UserDefaults.standard bao quát hầu hết các trường hợp sử dụng đơn giản. Tránh tạo nhiều instance chuẩn vì có thể gây ra sự không nhất quán dữ liệu.

### #82. UserDefaults có thể lưu trữ trực tiếp những kiểu dữ liệu nào?
**Mức độ:** `Junior`

UserDefaults hỗ trợ sẵn các kiểu nguyên thủy: String, Int, Double, Float, Bool, Date, Data và các collection (Array, Dictionary). Các đối tượng tùy chỉnh phải được chuyển đổi thành Data thông qua Codable trước khi lưu trữ. Hạn chế này có thể chấp nhận được đối với các tùy chọn đơn giản nhưng cho thấy lý do UserDefaults không phù hợp với dữ liệu phức tạp.

### #83. Khi nào thì nên sử dụng UserDefaults thay vì Keychain?
**Mức độ:** `Junior`

UserDefaults phù hợp với dữ liệu không nhạy cảm và không quan trọng: chủ đề ứng dụng, ngôn ngữ ưa thích, số lần người dùng truy cập một trang, cài đặt thông báo. Keychain nên được sử dụng cho mọi thứ nhạy cảm: mật khẩu, token xác thực, số thẻ tín dụng, thông tin nhận dạng cá nhân. Việc lựa chọn phụ thuộc vào mức độ nhạy cảm và rủi ro liên quan đến việc rò rỉ dữ liệu đó.

### #84. Làm thế nào để xóa một giá trị được lưu trong UserDefaults?
**Mức độ:** `Junior`

Sử dụng phương thức removeObject(forKey:) để xóa một giá trị cụ thể. Để xóa toàn bộ dữ liệu UserDefaults, hãy dùng removePersistentDomain(forName:). Việc xóa diễn ra ngay lập tức và được lưu bền vững vào đĩa. Việc xóa dữ liệu lỗi thời rất quan trọng để giữ cho ứng dụng nhẹ nhàng, tránh tích lũy các tùy chọn không sử dụng và ngăn các lỗi do các giá trị ẩn có thể xung đột với các tính năng mới.

### #85. Sự khác biệt chính giữa SecItemAdd và SecItemCopyMatching là gì?
**Mức độ:** `Junior`

SecItemAdd thêm một mục mới vào Keychain, trong khi SecItemCopyMatching truy xuất một mục hiện có. SecItemAdd thất bại nếu mục đã tồn tại, trừ khi xử lý mã lỗi errSecDuplicateItem. SecItemCopyMatching cho phép tìm kiếm các mục dựa trên các tiêu chí cụ thể. Hai hàm này bổ sung cho nhau: một hàm tạo, hàm kia đọc.

### #86. Trường hợp sử dụng nào là tối ưu để dùng SecItemUpdate?
**Mức độ:** `Junior`

SecItemUpdate cho phép sửa đổi một mục Keychain hiện có mà không cần xóa và tạo lại nó. Điều này hữu ích khi một token xác thực hết hạn và cần được làm mới, hoặc khi một mật khẩu thay đổi. SecItemUpdate hiệu quả hơn so với việc kết hợp SecItemDelete + SecItemAdd, duy trì tính toàn vẹn của các tham chiếu Keychain và giữ nguyên các thuộc tính bảo mật được cấu hình ban đầu. Phương pháp này cũng tránh các tình huống tranh chấp (race condition) khi một tiến trình khác có thể cố gắng truy cập mục trong quá trình xóa.

### #87. Thuộc tính kSecAttrAccessible nào đảm bảo truy cập Keychain chỉ sau khi mở khóa thiết bị?
**Mức độ:** `Junior`

kSecAttrAccessibleAfterFirstUnlock đảm bảo mục chỉ có thể truy cập sau lần mở khóa thiết bị đầu tiên kể từ khi khởi động, cho phép truy cập nền sau đó. kSecAttrAccessibleWhenUnlocked hạn chế hơn và chỉ cho phép truy cập khi màn hình hiện đang được mở khóa, chặn truy cập nền. Đối với dữ liệu rất nhạy cảm như mật khẩu, hãy ưu tiên kSecAttrAccessibleWhenUnlocked. Đối với token cần thiết ở chế độ nền, hãy dùng kSecAttrAccessibleAfterFirstUnlock. Tuyệt đối tránh kSecAttrAccessibleAlways vì nó để lộ dữ liệu ngay cả khi màn hình bị khóa.

### #88. Tại sao không bao giờ nên lưu mật khẩu dưới dạng văn bản thuần trong UserDefaults?
**Mức độ:** `Junior`

UserDefaults lưu trữ dữ liệu ở định dạng plist không được mã hóa trên đĩa. Bất kỳ tiến trình nào có quyền truy cập tập tin đều có thể đọc mật khẩu dưới dạng văn bản thuần, bao gồm cả phần mềm độc hại hoặc công cụ phân tích pháp y. Ngoài ra, các bản sao lưu iTunes/iCloud mặc định không được mã hóa, làm lộ dữ liệu trong quá trình đồng bộ hóa. Keychain mã hóa dữ liệu và cô lập nó trong Secure Enclave, bảo vệ mật khẩu khỏi truy cập trái phép. Việc lưu trữ các bí mật trong UserDefaults là một vi phạm nghiêm trọng các phương pháp bảo mật tốt nhất và có thể dẫn đến rò rỉ dữ liệu quy mô lớn.

### #89. Làm thế nào để triển khai xác thực sinh trắc học để truy cập một mục Keychain?
**Mức độ:** `Junior`

Sử dụng LAContext (Local Authentication) để thực hiện xác thực Face ID hoặc Touch ID trước khi truy cập mục Keychain. Tạo một yêu cầu với LAPolicy.deviceOwnerAuthenticationWithBiometrics và đánh giá bằng evaluatePolicy. Nếu xác thực thành công, hãy truy xuất mục bằng SecItemCopyMatching. Phương pháp này bổ sung một lớp bảo mật thêm mà không trực tiếp để lộ dữ liệu nhạy cảm. Hãy nhớ xử lý các trường hợp sinh trắc học thất bại hoặc không khả dụng bằng cách cung cấp phương án dự phòng như mã PIN.

### #90. Rủi ro của việc sao lưu dữ liệu UserDefaults lên iCloud là gì?
**Mức độ:** `Junior`

Bản sao lưu iCloud sử dụng mã hóa đầu cuối cho một số dữ liệu, nhưng không phải tất cả. Nếu dữ liệu UserDefaults được đưa vào bản sao lưu, nó vẫn không được mã hóa và có thể truy cập. Để tránh điều này, hãy đặt dữ liệu nhạy cảm vào Keychain với kSecAttrSynchronizable để đồng bộ hóa an toàn qua iCloud. UserDefaults chỉ nên chứa các tùy chọn không quan trọng.

### #91. Khi nào sử dụng Keychain Access Groups để chia sẻ dữ liệu giữa các ứng dụng?
**Mức độ:** `Junior`

Keychain Access Groups cho phép nhiều ứng dụng truy cập cùng các mục Keychain nếu chúng dùng chung Team ID và entitlement. Điều này hữu ích để chia sẻ token xác thực giữa ứng dụng chính và các tiện ích mở rộng của nó (widget, watch, notification service). Cấu hình trong tập tin entitlements với cùng một nhóm cho tất cả các ứng dụng (định dạng: [TeamID].[group]). Phương pháp này tránh sao chép dữ liệu nhạy cảm giữa nhiều target và duy trì một nguồn sự thật duy nhất cho thông tin đăng nhập. Quan trọng: tất cả các ứng dụng phải được ký bởi cùng một nhà phát triển.

### #92. Làm thế nào để xử lý các lỗi SecItem khi thêm một mục vào Keychain?
**Mức độ:** `Junior`

SecItemAdd trả về một mã lỗi OSStatus. Hãy kiểm tra cụ thể errSecDuplicateItem nếu mục đã tồn tại: trong trường hợp đó, hãy dùng SecItemUpdate thay vì SecItemAdd để cập nhật dữ liệu. Các lỗi phổ biến khác: errSecItemNotFound khi truy xuất, errSecParam cho tham số không hợp lệ, errSecUnimplemented cho các tính năng không được hỗ trợ. Việc xử lý lỗi đúng cách giúp ứng dụng ổn định, tránh các sự cố ngầm và cung cấp phản hồi tốt cho người dùng với các thông báo rõ ràng.

### #93. Sử dụng thuộc tính nào để dữ liệu Keychain tồn tại sau khi khôi phục từ bản sao lưu trên thiết bị khác?
**Mức độ:** `Junior`

Theo mặc định, các mục Keychain là dành riêng cho thiết bị với kSecAttrSynchronizable được đặt là false. Để dữ liệu tồn tại sau khi khôi phục sang thiết bị mới, hãy đặt kSecAttrSynchronizable thành true, để đồng bộ các mục qua iCloud Keychain một cách được mã hóa. Tuy nhiên, iCloud Keychain cũng phải được bật trong capabilities của dự án và người dùng phải đã bật iCloud Keychain trong cài đặt của họ. Phương pháp này thuận tiện để duy trì xác thực giữa các thiết bị nhưng có thể đặt ra các vấn đề về chủ quyền dữ liệu tùy theo quy định. Các mục được đồng bộ vẫn được mã hóa đầu cuối.

### #94. Trình tự đúng để bảo mật xác thực là gì: lưu trữ một token và truy xuất nó?
**Mức độ:** `Junior`

Trình tự đúng là: 1) Xác thực người dùng với máy chủ bằng thông tin đăng nhập, 2) Lấy token xác thực, 3) Lưu vào Keychain với các thuộc tính bảo mật phù hợp (kSecAttrAccessibleWhenUnlocked hoặc kSecAttrAccessibleAfterFirstUnlock), 4) Để truy xuất: yêu cầu xác thực sinh trắc học nếu có với LAContext, 5) Truy xuất từ Keychain bằng SecItemCopyMatching, 6) Kiểm tra hạn của token trước khi sử dụng. Không bao giờ lưu token trong UserDefaults hoặc sử dụng các thuộc tính dễ dãi như kSecAttrAccessibleAlways. Trình tự này đảm bảo bảo mật tối đa cho token trong suốt vòng đời của nó.

### #95. Làm thế nào để triển khai việc di chuyển dữ liệu an toàn từ UserDefaults sang Keychain?
**Mức độ:** `Junior`

Tạo một hàm di chuyển: 1) Kiểm tra xem việc di chuyển đã được thực hiện hay chưa thông qua một cờ trong UserDefaults, 2) Đọc dữ liệu nhạy cảm từ UserDefaults, 3) Lưu từng phần dữ liệu vào Keychain với các thuộc tính bảo mật phù hợp (kSecAttrAccessibleWhenUnlocked), 4) Xác minh sự hiện diện và tính toàn vẹn trong Keychain bằng SecItemCopyMatching, 5) Chỉ xóa dữ liệu khỏi UserDefaults sau khi xác nhận, 6) Đánh dấu việc di chuyển là hoàn tất. Chạy việc di chuyển này khi khởi động ứng dụng với xử lý lỗi mạnh mẽ. Phương pháp này đảm bảo quá trình chuyển đổi không mất dữ liệu trong khi dần dần bảo mật dữ liệu nhạy cảm mà không có nguy cơ mất dữ liệu khi thất bại.

### #96. Việc sử dụng kSecAttrAccessibleAlways gây ra rủi ro gì cho dữ liệu nhạy cảm?
**Mức độ:** `Junior`

kSecAttrAccessibleAlways khiến dữ liệu có thể truy cập ngay cả khi Secure Enclave không khả dụng hoặc thiết bị bị khóa. Điều này loại bỏ một lớp bảo vệ quan trọng và để lộ dữ liệu cho các tiến trình chạy nền, phần mềm độc hại hoặc kẻ tấn công vật lý có quyền truy cập thiết bị. Dữ liệu có thể được trích xuất ngay cả khi không mở khóa màn hình. Đối với dữ liệu nhạy cảm, hãy luôn dùng kSecAttrAccessibleWhenUnlocked hoặc kSecAttrAccessibleAfterFirstUnlock vốn yêu cầu thiết bị phải được mở khóa. Việc dùng kSecAttrAccessibleAlways là một anti-pattern lớn trong bảo mật iOS và vi phạm hầu hết các tiêu chuẩn tuân thủ.

### #97. Làm thế nào để xác thực rằng dữ liệu đã được lưu đúng cách trong Keychain?
**Mức độ:** `Junior`

Sau SecItemAdd, đừng giả định rằng thao tác đã thành công. Ngay sau khi thêm, hãy thực hiện SecItemCopyMatching với cùng các tiêu chí để xác minh rằng mục tồn tại và có thể truy xuất. Điều này đảm bảo dữ liệu thực sự đã được lưu bền vững và có thể được tìm thấy sau này. Bỏ qua việc xác thực này là một nguồn lỗi phổ biến khi dữ liệu dường như bị mất do các lỗi ngầm như quyền không đủ hoặc vấn đề sandbox. Việc xác minh này đặc biệt quan trọng đối với dữ liệu quan trọng như token xác thực.

### #98. Phương pháp tốt nhất để quản lý việc hết hạn của các token được lưu trong Keychain là gì?
**Mức độ:** `Junior`

Lưu hai giá trị trong Keychain: chính token đó và ngày hết hạn của nó. Mỗi khi sử dụng token, hãy kiểm tra ngày hết hạn của nó trước khi gửi đến máy chủ. Nếu hết hạn, hãy kích hoạt làm mới từ máy chủ và cập nhật Keychain bằng SecItemUpdate. Thêm logic thử lại nếu việc làm mới thất bại và xử lý trường hợp chính refresh token đã hết hạn bằng cách yêu cầu xác thực mới. Đừng bao giờ giả định một token còn hợp lệ chỉ vì nó tồn tại trong Keychain; việc xác thực phía client là rất quan trọng để tránh các lệnh gọi API không cần thiết và lỗi 401.
