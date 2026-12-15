# 27. Bảo mật và mã hóa

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#534** (`Senior`) — Cơ chế iOS nào nên được sử dụng để lưu trữ an toàn các token xác thực nhạy cảm?
- **#535** (`Senior`) — Thuộc tính Keychain nào đảm bảo dữ liệu không thể truy cập khi thiết bị bị khóa?
- **#536** (`Senior`) — Lớp CryptoKit nào nên được sử dụng để thực hiện mã hóa đối xứng AES-256?
- **#537** (`Senior`) — Ưu điểm chính của mã hóa bất đối xứng so với mã hóa đối xứng là gì?
- **#538** (`Senior`) — Sự khác biệt cơ bản giữa hashing và mã hóa về mặt bảo mật là gì?
- **#539** (`Senior`) — Làm thế nào để bảo vệ một khóa mã hóa AES được tạo cục bộ khỏi việc trích xuất qua debugging?
- **#540** (`Senior`) — Rủi ro chính của SSL Pinning chỉ dựa trên chứng chỉ là gì?
- **#541** (`Senior`) — Làm thế nào để triển khai SSL Pinning bằng khóa công khai một cách mạnh mẽ?
- **#542** (`Senior`) — Thuộc tính App Transport Security (ATS) nào bắt buộc sử dụng HTTPS?
- **#543** (`Senior`) — Cơ chế nào nên được sử dụng để xác thực rằng dữ liệu nhận qua HTTPS chưa bị sửa đổi?
- **#544** (`Senior`) — Làm thế nào để bảo vệ các token xác thực lưu trong Keychain khỏi bị sử dụng sau khi thiết bị bị đánh cắp?
- **#545** (`Senior`) — Phương án dự phòng tốt nhất nếu Face ID thất bại hoặc không khả dụng là gì?
- **#546** (`Senior`) — Việc sử dụng Face ID với chế độ tương thích sinh trắc học có rủi ro gì?
- **#547** (`Senior`) — Làm thế nào để phát hiện một thiết bị iOS đã bị jailbreak nhằm kích hoạt các biện pháp bảo mật bổ sung?
- **#548** (`Senior`) — Rủi ro chính của việc xác thực đầu vào không đầy đủ trong các biểu mẫu là gì?
- **#549** (`Senior`) — Làm thế nào để bảo mật một yêu cầu API chứa các tham số nhạy cảm?
- **#550** (`Senior`) — iOS triển khai cơ chế nào để ngăn việc obfuscation mã trở thành biện pháp bảo mật duy nhất?
- **#551** (`Senior`) — Làm thế nào để xác thực phản hồi JSON từ một API mà không gặp rủi ro tiêm nhiễm hoặc hỏng dữ liệu?
- **#552** (`Senior`) — Việc lưu trữ dữ liệu không mã hóa trong bộ nhớ ảnh hưởng thế nào đến bảo mật tổng thể?
- **#553** (`Senior`) — Cần áp dụng những nguyên tắc nào cho một kiến trúc bảo mật hoàn chỉnh trong ứng dụng iOS?

---

## Câu hỏi & Câu trả lời nhanh

### #534. Cơ chế iOS nào nên được sử dụng để lưu trữ an toàn các token xác thực nhạy cảm?
**Mức độ:** `Senior`

Keychain là hệ thống lưu trữ an toàn gốc của iOS, được thiết kế riêng cho dữ liệu nhạy cảm. Nó tự động mã hóa dữ liệu và quản lý quyền truy cập theo các chính sách kiểm soát đã định. Không bao giờ nên dùng UserDefaults cho thông tin bí mật vì nó lưu trữ dữ liệu ở dạng văn bản thuần. Keychain cũng cung cấp các tính năng nâng cao như truy cập sinh trắc học và đồng bộ hóa iCloud an toàn.

### #535. Thuộc tính Keychain nào đảm bảo dữ liệu không thể truy cập khi thiết bị bị khóa?
**Mức độ:** `Senior`

kSecAttrAccessibleWhenUnlocked đảm bảo dữ liệu chỉ có thể được truy cập khi thiết bị được mở khóa. Điều này cung cấp khả năng bảo vệ ngay cả khi Keychain được truy vấn qua một tiến trình nền. Giá trị này được Apple khuyến nghị cho các token nhạy cảm. Các tùy chọn khác như WhenUnlockedThisDeviceOnly cung cấp khả năng bảo vệ bổ sung bằng cách ngăn đồng bộ hóa iCloud.

### #536. Lớp CryptoKit nào nên được sử dụng để thực hiện mã hóa đối xứng AES-256?
**Mức độ:** `Senior`

SymmetricKey trong CryptoKit quản lý các khóa đối xứng, trong khi AES.GCM (Galois/Counter Mode) thực hiện mã hóa có xác thực. GCM được ưu tiên vì nó cung cấp cả tính bảo mật và xác thực, ngăn chặn các cuộc tấn công thao túng. Cách tiếp cận này an toàn hơn ChaCha20Poly1305 trong các ngữ cảnh không yêu cầu hiệu suất cực cao trên các thiết bị cũ.

### #537. Ưu điểm chính của mã hóa bất đối xứng so với mã hóa đối xứng là gì?
**Mức độ:** `Senior`

Mã hóa bất đối xứng loại bỏ vấn đề trao đổi khóa: mỗi bên có một khóa công khai (có thể chia sẻ) và một khóa riêng tư (bảo mật). Điều này cho phép giao tiếp an toàn giữa các bên mà không cần chia sẻ bí mật trước. Tuy nhiên, nó chậm hơn mã hóa đối xứng, đó là lý do nó thường được dùng để mã hóa các khóa đối xứng trong các giao thức lai.

### #538. Sự khác biệt cơ bản giữa hashing và mã hóa về mặt bảo mật là gì?
**Mức độ:** `Senior`

Hashing là một hàm một chiều: nó tạo ra một bản tóm tắt dữ liệu không thể đảo ngược, lý tưởng cho việc xác minh tính toàn vẹn và lưu trữ mật khẩu. Mã hóa là hai chiều: dữ liệu có thể được giải mã bằng khóa đúng. Sử dụng hashing thay vì mã hóa cho mật khẩu ngăn cả quản trị viên đọc chúng, tuân theo nguyên tắc đặc quyền tối thiểu.

### #539. Làm thế nào để bảo vệ một khóa mã hóa AES được tạo cục bộ khỏi việc trích xuất qua debugging?
**Mức độ:** `Senior`

Tạo khóa trực tiếp trong Keychain thay vì trong bộ nhớ, và không bao giờ xuất nó ra ngoài Keychain. Điều này ngăn các công cụ debug kiểm tra khóa trong bộ nhớ. Đối với khóa dẫn xuất, hãy dùng PBKDF2 hoặc scrypt với một salt được lưu trong Keychain. Cách tiếp cận này tuân theo tiêu chuẩn NIST và các khuyến nghị của OWASP về quản lý khóa mã hóa.

### #540. Rủi ro chính của SSL Pinning chỉ dựa trên chứng chỉ là gì?
**Mức độ:** `Senior`

Chứng chỉ phải được gia hạn định kỳ. Nếu ứng dụng được ghim vào một chứng chỉ cụ thể và máy chủ gia hạn chứng chỉ, tất cả người dùng có phiên bản ứng dụng cũ sẽ mất kết nối cho đến khi cập nhật. Public key pinning mang lại sự linh hoạt hơn vì cùng một khóa công khai có thể được tái sử dụng khi gia hạn chứng chỉ.

### #541. Làm thế nào để triển khai SSL Pinning bằng khóa công khai một cách mạnh mẽ?
**Mức độ:** `Senior`

Trích xuất khóa công khai từ chứng chỉ máy chủ, lưu nó trong ứng dụng hoặc lấy từ một nguồn đáng tin cậy. Khi kết nối, hãy xác thực rằng khóa công khai được trình bày khớp với khóa mong đợi. Cách tiếp cận này cho phép máy chủ gia hạn chứng chỉ trong khi vẫn giữ cùng một khóa công khai, mang lại sự liên tục và bảo mật. Triển khai phương án dự phòng cho các trường hợp pinning thất bại tạm thời.

### #542. Thuộc tính App Transport Security (ATS) nào bắt buộc sử dụng HTTPS?
**Mức độ:** `Senior`

NSAllowsArbitraryLoads=NO (mặc định) bắt buộc HTTPS. Nếu đặt thành YES, ATS bị vô hiệu hóa hoàn toàn cho mọi kết nối không phải HTTPS, điều này nguy hiểm. Để chỉ cho phép HTTP với các miền cụ thể, hãy dùng NSExceptionDomains với các mục riêng lẻ. iOS dần áp dụng các tiêu chuẩn nghiêm ngặt hơn cho NSAllowsArbitraryLoadsInMedia và NSAllowsArbitraryLoadsInWebContent.

### #543. Cơ chế nào nên được sử dụng để xác thực rằng dữ liệu nhận qua HTTPS chưa bị sửa đổi?
**Mức độ:** `Senior`

Triển khai chữ ký HMAC hoặc dùng các thuật toán mã hóa có xác thực như AES-GCM đảm bảo xác thực qua một tag. Riêng HTTPS chỉ đảm bảo mã hóa lớp truyền tải, không phải xác thực dữ liệu ở cấp ứng dụng. Đối với API JSON, việc ký các phản hồi bằng một khóa chia sẻ và xác minh chữ ký phía máy khách mang lại sự bảo vệ bổ sung chống lại việc sửa đổi.

### #544. Làm thế nào để bảo vệ các token xác thực lưu trong Keychain khỏi bị sử dụng sau khi thiết bị bị đánh cắp?
**Mức độ:** `Senior`

Ràng buộc token với sinh trắc học của người dùng qua kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly và LAContext với yêu cầu sinh trắc học. Điều này đảm bảo rằng ngay cả khi kẻ tấn công truy cập Keychain, chúng cũng không thể dùng token mà không có sinh trắc học hợp lệ. Đồng thời triển khai thời hạn token ngắn và thu hồi phía máy chủ trong trường hợp truy cập bất thường.

### #545. Phương án dự phòng tốt nhất nếu Face ID thất bại hoặc không khả dụng là gì?
**Mức độ:** `Senior`

Triển khai phương án dự phòng đến Touch ID trước, sau đó đến nhập mật mã. LAContext.evaluatePolicy tự động xử lý trình tự này. Không bao giờ bỏ qua hoàn toàn xác thực sinh trắc học. Đối với các thao tác nhạy cảm (giao dịch tài chính), hãy bắt buộc xác thực mạnh bằng sinh trắc học hoặc mật mã, không bao giờ chỉ dùng mật khẩu yếu.

### #546. Việc sử dụng Face ID với chế độ tương thích sinh trắc học có rủi ro gì?
**Mức độ:** `Senior`

Tự động chấp nhận Touch ID làm phương án dự phòng cho Face ID làm giảm bảo mật đối với người dùng có cả hai công nghệ. Theo tiêu chuẩn NIST, vân tay được coi là kém an toàn hơn nhận diện khuôn mặt. Đối với các thao tác quan trọng, hãy bắt buộc dùng Face ID cụ thể. Tuy nhiên, hãy cho phép phương án dự phòng linh hoạt để thuận tiện cho người dùng trong các tình huống thông thường.

### #547. Làm thế nào để phát hiện một thiết bị iOS đã bị jailbreak nhằm kích hoạt các biện pháp bảo mật bổ sung?
**Mức độ:** `Senior`

Kiểm tra quyền truy cập vào các tệp hoặc thư mục thường bị jailbreak sửa đổi như /private/var/mobile/Library/SummerBoard. Tuy nhiên, cách phát hiện này có thể bị vượt qua. Cách đáng tin cậy hơn là kiểm tra các khả năng của hệ thống: các thiết bị jailbreak có thể tải mã không được ký hoặc sửa đổi các thư viện hệ thống. Hãy triển khai nhiều lớp kiểm tra phòng thủ chuyên sâu thay vì một lần xác minh duy nhất.

### #548. Rủi ro chính của việc xác thực đầu vào không đầy đủ trong các biểu mẫu là gì?
**Mức độ:** `Senior`

Việc thiếu xác thực khiến hệ thống bị tấn công tiêm nhiễm: SQL injection, code injection, XSS. Ví dụ, chấp nhận văn bản chưa lọc trong truy vấn SQL hoặc URLSession cho phép kẻ tấn công tiêm mã độc. Hãy triển khai xác thực nghiêm ngặt: whitelist các ký tự được phép, độ dài tối đa, kiểu dữ liệu mong đợi. Sử dụng truy vấn có tham số cho cơ sở dữ liệu.

### #549. Làm thế nào để bảo mật một yêu cầu API chứa các tham số nhạy cảm?
**Mức độ:** `Senior`

Luôn dùng POST với HTTPS, không bao giờ dùng GET hoặc HTTP. Các tham số nhạy cảm (token, mật khẩu) phải nằm trong body được mã hóa, không phải trong URL. Triển khai SSL Pinning. Thêm các header bảo mật: X-Content-Type-Options, X-Frame-Options, Strict-Transport-Security. Xác thực và làm sạch mọi tham số phía máy chủ. Sử dụng phiên ngắn hạn và token không thể tái sử dụng.

### #550. iOS triển khai cơ chế nào để ngăn việc obfuscation mã trở thành biện pháp bảo mật duy nhất?
**Mức độ:** `Senior`

iOS bắt buộc ký mã (Code Signing) và xác minh tính toàn vẹn ở cấp hệ thống. Riêng obfuscation là không đủ vì mã đã biên dịch có thể bị dịch ngược. Hãy kết hợp obfuscation với các biện pháp khác: mã hóa dữ liệu nhạy cảm, xác thực lúc chạy, jailbreak detection. Apple khuyến nghị không phụ thuộc vào obfuscation để bảo vệ sở hữu trí tuệ quan trọng.

### #551. Làm thế nào để xác thực phản hồi JSON từ một API mà không gặp rủi ro tiêm nhiễm hoặc hỏng dữ liệu?
**Mức độ:** `Senior`

Sử dụng một lược đồ JSON được định nghĩa nghiêm ngặt (JSON Schema) và xác thực mỗi phản hồi theo lược đồ đó. Kiểm tra kiểu dữ liệu, giá trị biên (min/max) và định dạng (UUID, email, v.v.). Triển khai JSONDecoder với các chiến lược nghiêm ngặt. Không bao giờ dùng eval() hoặc kỹ thuật phân tích cú pháp động. Dùng các Codable protocol có kiểu để ánh xạ dữ liệu JSON sang các cấu trúc Swift an toàn.

### #552. Việc lưu trữ dữ liệu không mã hóa trong bộ nhớ ảnh hưởng thế nào đến bảo mật tổng thể?
**Mức độ:** `Senior`

Dữ liệu không mã hóa trong bộ nhớ có thể bị trích xuất qua debugging, crash dump hoặc các tiến trình khác có quyền truy cập bộ nhớ. Hãy triển khai mã hóa cho dữ liệu khi lưu trữ (at rest) VÀ khi truyền (in transit). Dùng các kỹ thuật memory wiping để xóa dữ liệu nhạy cảm ngay sau khi sử dụng. Trên iOS, Memory Tagging Extension (MTE) cung cấp khả năng bảo vệ bổ sung chống tràn bộ đệm nhưng không thay thế cho mã hóa ở cấp ứng dụng.

### #553. Cần áp dụng những nguyên tắc nào cho một kiến trúc bảo mật hoàn chỉnh trong ứng dụng iOS?
**Mức độ:** `Senior`

Áp dụng phòng thủ theo chiều sâu: nhiều lớp bảo mật. Mã hóa khi lưu trữ (Keychain) VÀ khi truyền (HTTPS + SSL Pinning). Triển khai xác thực mạnh (sinh trắc học + mã). Xác thực mọi đầu vào. Sử dụng nguyên tắc đặc quyền tối thiểu: chỉ cấp các quyền cần thiết. Thực hiện kiểm toán định kỳ. Tuân thủ OWASP Mobile Top 10 và các tiêu chuẩn NIST. Đào tạo nhóm về các thực hành an toàn và tuân theo SDL (Secure Development Lifecycle).
