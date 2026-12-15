# 26. Các Phương Pháp Bảo Mật Tốt Nhất

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#516** (`Senior`) — Phương pháp được khuyến nghị để lưu trữ dữ liệu nhạy cảm như token xác thực trong ứng dụng React Native là gì?
- **#517** (`Senior`) — SSL pinning là gì và tại sao nên triển khai nó trong ứng dụng React Native?
- **#518** (`Senior`) — Làm thế nào để bảo vệ mã JavaScript trong ứng dụng React Native khỏi reverse engineering?
- **#519** (`Senior`) — Làm thế nào để xử lý các khóa API và secret trong ứng dụng React Native ở môi trường production?
- **#520** (`Senior`) — Phát hiện root/jailbreak là gì và làm thế nào để triển khai nó trong React Native?
- **#521** (`Senior`) — Sự khác biệt giữa Keychain (iOS) và Keystore (Android) cho việc lưu trữ an toàn là gì?
- **#522** (`Senior`) — Làm thế nào để bảo mật giao tiếp mạng trong ứng dụng React Native ngoài HTTPS?
- **#523** (`Senior`) — Cách tiếp cận tốt nhất để triển khai xác thực sinh trắc học trong React Native là gì?
- **#524** (`Senior`) — Làm thế nào để ngăn chụp màn hình và quay video các màn hình nhạy cảm trong ứng dụng React Native?
- **#525** (`Senior`) — Lỗ hổng chính liên quan đến deep links trong React Native là gì và làm thế nào để bảo vệ chống lại nó?
- **#526** (`Senior`) — Làm thế nào để bảo mật log và debugging trong môi trường production của ứng dụng React Native?
- **#527** (`Senior`) — Code tampering là gì và làm thế nào để phát hiện nó trong ứng dụng React Native?
- **#528** (`Senior`) — Làm thế nào để bảo mật WebView trong ứng dụng React Native?
- **#529** (`Senior`) — Thực hành tốt nhất để quản lý refresh token trong ứng dụng React Native là gì?
- **#530** (`Senior`) — Làm thế nào để bảo vệ ứng dụng React Native khỏi các cuộc tấn công tiêm mã runtime?
- **#531** (`Senior`) — Tầm quan trọng của xác thực phía máy chủ ngay cả khi đã có xác thực phía client trong React Native là gì?
- **#532** (`Senior`) — Làm thế nào để bảo mật các bản cập nhật OTA (Over-The-Air) trong ứng dụng React Native?
- **#533** (`Senior`) — Cách tiếp cận đúng để xử lý các quyền nhạy cảm (camera, vị trí) một cách an toàn là gì?
- **#534** (`Senior`) — Làm thế nào để triển khai bảo vệ chống clipboard hijacking trong React Native?
- **#535** (`Senior`) — Nên áp dụng chiến lược nào cho việc quản lý các dependency bên thứ ba về mặt bảo mật?

---

## Câu hỏi & Câu trả lời nhanh

### #516. Phương pháp được khuyến nghị để lưu trữ dữ liệu nhạy cảm như token xác thực trong ứng dụng React Native là gì?
**Mức độ:** `Senior`

Dữ liệu nhạy cảm như token xác thực phải được lưu trữ trong Keychain (iOS) hoặc Keystore (Android) bằng các thư viện như react-native-keychain hoặc expo-secure-store. Các hệ thống này cung cấp mã hóa dựa trên phần cứng và bảo vệ chống trích xuất dữ liệu ngay cả trên thiết bị đã root. AsyncStorage lưu trữ dữ liệu dưới dạng văn bản thuần và không bao giờ nên được sử dụng cho thông tin nhạy cảm.

### #517. SSL pinning là gì và tại sao nên triển khai nó trong ứng dụng React Native?
**Mức độ:** `Senior`

SSL pinning xác thực chứng chỉ máy chủ dựa trên một chứng chỉ hoặc khóa công khai đã biết được nhúng trong ứng dụng, thay vì chỉ tin tưởng vào chuỗi chứng chỉ hệ thống. Điều này bảo vệ chống lại các cuộc tấn công man-in-the-middle ngay cả khi kẻ tấn công đã cài đặt chứng chỉ độc hại trên thiết bị. Các thư viện như react-native-ssl-pinning hoặc TrustKit cho phép triển khai biện pháp bảo vệ này.

### #518. Làm thế nào để bảo vệ mã JavaScript trong ứng dụng React Native khỏi reverse engineering?
**Mức độ:** `Senior`

Việc obfuscation mã JavaScript bằng các công cụ như Metro bundler, react-native-obfuscating-transformer hoặc Hermes bytecode khiến mã khó hiểu hơn. Hermes biên dịch JavaScript thành bytecode, thêm một lớp bảo vệ. Tuy nhiên, obfuscation không phải là biện pháp bảo vệ tuyệt đối - nó làm chậm kẻ tấn công nhưng không thể ngăn chặn hoàn toàn reverse engineering. Các secret quan trọng không bao giờ nên được lưu trong mã phía client.

### #519. Làm thế nào để xử lý các khóa API và secret trong ứng dụng React Native ở môi trường production?
**Mức độ:** `Senior`

Các khóa API và secret nhạy cảm không bao giờ nên được đưa vào mã nguồn hoặc các biến môi trường của bundle phía client. Thực hành tốt nhất là giữ chúng ở phía máy chủ và sử dụng backend proxy cho các yêu cầu cần những secret này. Đối với các khóa ít nhạy cảm hơn như khóa analytics công khai, react-native-config cho phép tiêm chúng vào lúc build với sự phân tách theo môi trường.

### #520. Phát hiện root/jailbreak là gì và làm thế nào để triển khai nó trong React Native?
**Mức độ:** `Senior`

Phát hiện root (Android) hoặc jailbreak (iOS) kiểm tra xem thiết bị có bị sửa đổi để vượt qua các hạn chế bảo mật của hệ thống hay không. Các thư viện như jail-monkey hoặc react-native-device-info cho phép phát hiện các trạng thái này. Ứng dụng sau đó có thể giới hạn một số tính năng hoặc cảnh báo người dùng. Việc phát hiện này không hoàn hảo vì các công cụ bypass liên tục phát triển, nhưng nó bổ sung một lớp bảo vệ chống lại các cuộc tấn công cơ bản.

### #521. Sự khác biệt giữa Keychain (iOS) và Keystore (Android) cho việc lưu trữ an toàn là gì?
**Mức độ:** `Senior`

iOS Keychain và Android Keystore đều là các hệ thống lưu trữ an toàn dựa trên phần cứng, nhưng với các triển khai khác nhau. iOS Keychain lưu trữ các cặp khóa-giá trị được mã hóa với nhiều mức độ truy cập khác nhau. Android Keystore lưu trữ các khóa mật mã trong một môi trường biệt lập (TEE/Secure Enclave). React-native-keychain trừu tượng hóa những khác biệt này để cung cấp một API thống nhất.

### #522. Làm thế nào để bảo mật giao tiếp mạng trong ứng dụng React Native ngoài HTTPS?
**Mức độ:** `Senior`

Ngoài HTTPS, một số biện pháp giúp tăng cường bảo mật mạng: SSL pinning xác thực danh tính máy chủ, certificate transparency xác minh rằng các chứng chỉ là hợp lệ, gửi token trong header Authorization thay vì trong URL tránh phơi bày chúng trong log. Việc triển khai timeout và xác thực phía máy chủ cho tất cả input hoàn thiện sự bảo vệ chống lại các cuộc tấn công mạng.

### #523. Cách tiếp cận tốt nhất để triển khai xác thực sinh trắc học trong React Native là gì?
**Mức độ:** `Senior`

Xác thực sinh trắc học nên được triển khai bằng react-native-biometrics hoặc expo-local-authentication, sử dụng các API native Face ID/Touch ID (iOS) và BiometricPrompt (Android). Các thư viện này đảm bảo dữ liệu sinh trắc học nằm trong secure enclave và không bao giờ bị phơi bày cho ứng dụng. Luôn cung cấp một phương án dự phòng (PIN/mật khẩu) và không bao giờ lưu trữ dữ liệu sinh trắc học.

### #524. Làm thế nào để ngăn chụp màn hình và quay video các màn hình nhạy cảm trong ứng dụng React Native?
**Mức độ:** `Senior`

Trên Android, dùng FLAG_SECURE thông qua một module native ngăn chụp màn hình và quay video. Trên iOS, có thể phát hiện chụp màn hình nhưng việc ngăn chặn bị hạn chế - nội dung nhạy cảm có thể được ẩn trong khi chụp. Các thư viện như react-native-screenshot-prevent giúp việc triển khai dễ dàng hơn. Sự bảo vệ này quan trọng đối với các ứng dụng ngân hàng hoặc những ứng dụng chứa dữ liệu rất nhạy cảm.

### #525. Lỗ hổng chính liên quan đến deep links trong React Native là gì và làm thế nào để bảo vệ chống lại nó?
**Mức độ:** `Senior`

Deep links có thể bị khai thác nếu ứng dụng không xác thực đúng cách nguồn gốc và các tham số của liên kết đến. Kẻ tấn công có thể tạo một liên kết độc hại kích hoạt các hành động trái phép. Biện pháp bảo vệ: xác thực tất cả tham số deep link, triển khai danh sách trắng các scheme được phép, và không bao giờ thực thi mã hoặc thực hiện các hành động nhạy cảm trực tiếp từ tham số deep link mà không xác thực.

### #526. Làm thế nào để bảo mật log và debugging trong môi trường production của ứng dụng React Native?
**Mức độ:** `Senior`

Trong production, tất cả console.log và công cụ debugging phải được vô hiệu hóa vì chúng có thể làm lộ thông tin nhạy cảm. Dùng babel-plugin-transform-remove-console để tự động xóa log lúc build. Vô hiệu hóa remote debugging và developer tools. Để giám sát, dùng các giải pháp như Sentry cho phép lọc dữ liệu nhạy cảm trước khi gửi.

### #527. Code tampering là gì và làm thế nào để phát hiện nó trong ứng dụng React Native?
**Mức độ:** `Senior`

Code tampering liên quan đến việc sửa đổi mã ứng dụng sau khi phân phối, thường để vượt qua các biện pháp bảo vệ hoặc tiêm mã độc. Việc phát hiện có thể bao gồm: xác minh tính toàn vẹn của bundle JavaScript qua hash, xác thực chữ ký ứng dụng, và phát hiện debugger được gắn vào. Các công cụ như freeRASP cung cấp sự bảo vệ toàn diện chống lại tampering và các mối đe dọa runtime khác.

### #528. Làm thế nào để bảo mật WebView trong ứng dụng React Native?
**Mức độ:** `Senior`

WebView có thể là một nguồn lỗ hổng lớn. Để bảo mật chúng: vô hiệu hóa JavaScript nếu không cần thiết, giới hạn điều hướng đến các domain được phép bằng originWhitelist, tránh tiêm dữ liệu người dùng chưa được làm sạch, vô hiệu hóa truy cập vào tệp cục bộ. Dùng react-native-webview cung cấp nhiều kiểm soát bảo mật hơn WebView tiêu chuẩn, và triển khai onShouldStartLoadWithRequest để lọc URL.

### #529. Thực hành tốt nhất để quản lý refresh token trong ứng dụng React Native là gì?
**Mức độ:** `Senior`

Refresh token phải được lưu trữ an toàn trong Keychain/Keystore, không bao giờ trong bộ nhớ hoặc AsyncStorage. Triển khai xoay vòng refresh token (mỗi lần sử dụng tạo ra một token mới) hạn chế tác động nếu bị đánh cắp. Dùng thời gian sống ngắn cho access token và xử lý lỗi 401 bằng logic làm mới tự động. Lên kế hoạch thu hồi phía máy chủ trong trường hợp bị xâm phạm.

### #530. Làm thế nào để bảo vệ ứng dụng React Native khỏi các cuộc tấn công tiêm mã runtime?
**Mức độ:** `Senior`

Các cuộc tấn công tiêm mã runtime khai thác eval(), new Function(), hoặc các lỗ hổng trong xử lý dữ liệu. Biện pháp bảo vệ: không bao giờ dùng eval() hoặc xây dựng mã động từ dữ liệu người dùng, bật Hermes vốn không có eval(), xác thực và làm sạch tất cả input người dùng, và dùng Content Security Policy nghiêm ngặt cho WebView. Việc vô hiệu hóa debugging trong production cũng rất quan trọng.

### #531. Tầm quan trọng của xác thực phía máy chủ ngay cả khi đã có xác thực phía client trong React Native là gì?
**Mức độ:** `Senior`

Xác thực phía client luôn có thể bị vượt qua bởi kẻ tấn công chặn các yêu cầu hoặc sửa đổi mã ứng dụng. Xác thực phía máy chủ là tuyến phòng thủ đáng tin cậy duy nhất vì máy chủ không thể bị kẻ tấn công sửa đổi. Luôn triển khai xác thực kép: phía client cho UX (phản hồi nhanh) và phía máy chủ cho bảo mật (bảo vệ thực sự). Không bao giờ tin tưởng dữ liệu đến từ client.

### #532. Làm thế nào để bảo mật các bản cập nhật OTA (Over-The-Air) trong ứng dụng React Native?
**Mức độ:** `Senior`

Các bản cập nhật OTA qua CodePush hoặc EAS Update phải được ký để đảm bảo tính xác thực. Dùng code signing với các khóa riêng được lưu trữ an toàn. Xác thực tính toàn vẹn của bundle đã tải xuống trước khi áp dụng. Triển khai rollback tự động khi thất bại. Dùng HTTPS để tải xuống và xác minh chứng chỉ. Giới hạn các bản cập nhật OTA cho mã JavaScript - các thay đổi native cần được xuất bản trên store.

### #533. Cách tiếp cận đúng để xử lý các quyền nhạy cảm (camera, vị trí) một cách an toàn là gì?
**Mức độ:** `Senior`

Các quyền nhạy cảm nên tuân theo nguyên tắc đặc quyền tối thiểu: chỉ yêu cầu những gì cần thiết, khi cần thiết, và giải thích lý do. Dùng react-native-permissions để xử lý đa nền tảng nhất quán. Xử lý việc từ chối quyền một cách uyển chuyển mà không chặn ứng dụng. Không bao giờ truy cập tài nguyên được bảo vệ mà không kiểm tra trạng thái quyền trước. Trên iOS, các thông điệp giải thích phải rõ ràng trong Info.plist.

### #534. Làm thế nào để triển khai bảo vệ chống clipboard hijacking trong React Native?
**Mức độ:** `Senior`

Clipboard hijacking là một cuộc tấn công trong đó một ứng dụng độc hại giám sát clipboard để đánh cắp dữ liệu nhạy cảm. Để bảo vệ người dùng: tránh tự động sao chép dữ liệu nhạy cảm, xóa clipboard sau khi sử dụng cho dữ liệu nhạy cảm, cảnh báo người dùng trước khi sao chép thông tin quan trọng, và dùng các cơ chế nhập liệu an toàn thay vì sao chép-dán cho mật khẩu và mã.

### #535. Nên áp dụng chiến lược nào cho việc quản lý các dependency bên thứ ba về mặt bảo mật?
**Mức độ:** `Senior`

Các dependency bên thứ ba có thể đưa lỗ hổng vào ứng dụng. Để quản lý chúng an toàn: dùng npm audit hoặc yarn audit thường xuyên để phát hiện các lỗ hổng đã biết, khóa phiên bản bằng package-lock.json, ưu tiên các thư viện được duy trì và phổ biến, kiểm toán mã của các dependency quan trọng, và cập nhật thường xuyên trong khi kiểm tra hồi quy. Dùng các công cụ như Snyk hoặc Dependabot để tự động hóa.
