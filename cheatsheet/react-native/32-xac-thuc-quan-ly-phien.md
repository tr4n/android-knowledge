# 32. Xác thực & Quản lý phiên

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#636** (`Mid-level`) — OAuth2 là gì trong bối cảnh xác thực trên thiết bị di động?
- **#637** (`Mid-level`) — Sự khác biệt chính giữa OAuth2 và OpenID Connect (OIDC) là gì?
- **#638** (`Mid-level`) — PKCE (Proof Key for Code Exchange) là gì và tại sao nó lại thiết yếu đối với các ứng dụng di động?
- **#639** (`Mid-level`) — OAuth2 flow nào được khuyến nghị cho các ứng dụng di động React Native?
- **#640** (`Mid-level`) — Sự khác biệt giữa access token và refresh token là gì?
- **#641** (`Mid-level`) — Tại sao nên dùng In-App Browser (như expo-auth-session hoặc react-native-inappbrowser) thay vì WebView cho OAuth?
- **#642** (`Mid-level`) — Nên lưu trữ các token xác thực một cách an toàn ở đâu trong một ứng dụng React Native?
- **#643** (`Mid-level`) — Làm thế nào để xử lý việc tự động gia hạn các token đã hết hạn trong ứng dụng React Native?
- **#644** (`Mid-level`) — ID token trong ngữ cảnh OpenID Connect là gì và nó chứa những gì?
- **#645** (`Mid-level`) — Làm thế nào để triển khai xác thực biometric (Face ID / Touch ID) trong React Native?
- **#646** (`Mid-level`) — Phương pháp tốt nhất để quản lý trạng thái xác thực toàn cục trong một ứng dụng React Native là gì?
- **#647** (`Mid-level`) — Làm thế nào để bảo mật refresh token chống lại việc đánh cắp trên một thiết bị đã bị xâm phạm?
- **#648** (`Mid-level`) — Deep linking trong ngữ cảnh xác thực OAuth là gì và cấu hình nó như thế nào?
- **#649** (`Mid-level`) — Làm thế nào để xử lý đăng xuất một cách an toàn trong ứng dụng React Native?
- **#650** (`Mid-level`) — Thư viện React Native nào được khuyến nghị để triển khai OAuth2/OIDC với PKCE?
- **#651** (`Mid-level`) — Làm thế nào để xử lý các yêu cầu đồng thời trong khi làm mới một token đã hết hạn?
- **#652** (`Mid-level`) — Token binding là gì và làm thế nào để triển khai nó trong React Native?
- **#653** (`Mid-level`) — Làm thế nào để bảo vệ ứng dụng khỏi các cuộc tấn công authorization code interception mà không dùng PKCE?
- **#654** (`Mid-level`) — Làm thế nào để xử lý xác thực trong quá trình chuyển đổi trạng thái của ứng dụng (background/foreground)?
- **#655** (`Mid-level`) — Sự khác biệt giữa ASWebAuthenticationSession (iOS) và Chrome Custom Tabs (Android) là gì?
- **#656** (`Mid-level`) — Làm thế nào để triển khai xác thực im lặng (silent auth) nhằm cải thiện trải nghiệm người dùng?
- **#657** (`Mid-level`) — Làm thế nào để bảo mật giao tiếp giữa ứng dụng React Native và máy chủ xác thực?

---

## Câu hỏi & Câu trả lời nhanh

### #636. OAuth2 là gì trong bối cảnh xác thực trên thiết bị di động?
**Mức độ:** `Mid-level`

OAuth2 là một giao thức ủy quyền tiêu chuẩn ngành cho phép các ứng dụng di động truy cập tài nguyên của người dùng mà không để lộ thông tin đăng nhập của họ. Nó hoạt động bằng cách ủy thác việc xác thực cho một máy chủ ủy quyền phát hành access token. Khác với xác thực trực tiếp nơi ứng dụng xử lý mật khẩu, OAuth2 cho phép người dùng xác thực thông qua một nhà cung cấp bên thứ ba (Google, Apple, v.v.) một cách an toàn.

### #637. Sự khác biệt chính giữa OAuth2 và OpenID Connect (OIDC) là gì?
**Mức độ:** `Mid-level`

OAuth2 là một giao thức ủy quyền cho phép lấy quyền truy cập vào tài nguyên, trong khi OIDC là một lớp danh tính được xây dựng trên nền OAuth2 và bổ sung phần xác thực. OIDC giới thiệu ID token chứa thông tin về danh tính người dùng (claims) ở định dạng JWT, cho phép ứng dụng biết người dùng là ai, chứ không chỉ biết rằng họ có quyền truy cập vào một số tài nguyên nhất định.

### #638. PKCE (Proof Key for Code Exchange) là gì và tại sao nó lại thiết yếu đối với các ứng dụng di động?
**Mức độ:** `Mid-level`

PKCE là một phần mở rộng bảo mật của OAuth2 giúp chống lại các cuộc tấn công đánh chặn mã ủy quyền (authorization code). Nó hoạt động bằng cách tạo một code_verifier ngẫu nhiên ở phía client, từ đó suy ra một code_challenge và gửi đi trong yêu cầu ủy quyền. Khi đổi mã lấy token, code_verifier gốc được gửi đi và máy chủ xác minh. Điều này cực kỳ quan trọng đối với các ứng dụng di động vì chúng không thể giữ bí mật một client_secret.

### #639. OAuth2 flow nào được khuyến nghị cho các ứng dụng di động React Native?
**Mức độ:** `Mid-level`

Authorization Code flow kết hợp PKCE là chuẩn được khuyến nghị cho các ứng dụng di động. Implicit flow đã bị loại bỏ (deprecated) vì nó để lộ token trong URL. Client Credentials flow dành cho giao tiếp machine-to-machine, không phải cho người dùng. Resource Owner Password Grant để lộ thông tin đăng nhập cho ứng dụng, đây là một thực hành bảo mật kém đối với các ứng dụng bên thứ ba.

### #640. Sự khác biệt giữa access token và refresh token là gì?
**Mức độ:** `Mid-level`

Access token là token có thời gian sống ngắn (vài phút đến vài giờ) được dùng để truy cập các tài nguyên API được bảo vệ. Refresh token là token có thời gian sống dài (vài ngày đến vài tháng) cho phép lấy access token mới mà không cần yêu cầu lại thông tin đăng nhập của người dùng. Sự phân tách này giới hạn tác động khi access token bị lộ, đồng thời mang lại trải nghiệm người dùng tốt với các phiên đăng nhập bền vững.

### #641. Tại sao nên dùng In-App Browser (như expo-auth-session hoặc react-native-inappbrowser) thay vì WebView cho OAuth?
**Mức độ:** `Mid-level`

In-App Browser (ASWebAuthenticationSession trên iOS, Custom Tabs trên Android) là một trình duyệt hệ thống an toàn, chia sẻ cookie và phiên với trình duyệt chính của thiết bị. Khác với WebView, ứng dụng không có quyền truy cập vào nội dung trang, qua đó ngăn chặn việc đánh cắp thông tin đăng nhập. Trên thực tế, các nhà cung cấp OAuth như Google cấm sử dụng WebView vì lý do bảo mật.

### #642. Nên lưu trữ các token xác thực một cách an toàn ở đâu trong một ứng dụng React Native?
**Mức độ:** `Mid-level`

Các token nên được lưu trong Keychain (iOS) hoặc Keystore (Android) thông qua các thư viện như react-native-keychain hoặc expo-secure-store. Các hệ thống này cung cấp lưu trữ được mã hóa ở cấp phần cứng, được bảo vệ bằng xác thực thiết bị. AsyncStorage không được mã hóa nên không phù hợp với dữ liệu nhạy cảm. Lưu trữ trong bộ nhớ sẽ mất dữ liệu khi đóng ứng dụng.

### #643. Làm thế nào để xử lý việc tự động gia hạn các token đã hết hạn trong ứng dụng React Native?
**Mức độ:** `Mid-level`

Cách tiếp cận tốt nhất là sử dụng một HTTP interceptor (axios interceptor hoặc fetch wrapper) phát hiện các phản hồi 401, dùng refresh token để lấy access token mới, lưu token mới, rồi gửi lại request ban đầu. Bạn cũng phải xử lý trường hợp chính refresh token đã hết hạn bằng cách chuyển hướng về màn hình đăng nhập.

### #644. ID token trong ngữ cảnh OpenID Connect là gì và nó chứa những gì?
**Mức độ:** `Mid-level`

ID token là một JWT (JSON Web Token) chứa các claims (thông tin) về danh tính của người dùng đã xác thực: sub (định danh duy nhất), email, name, picture, v.v. Nó được ký bởi authorization server và có thể được xác minh ở phía client. Khác với access token dùng để truy cập các API, ID token nhằm để ứng dụng client biết được danh tính của người dùng.

### #645. Làm thế nào để triển khai xác thực biometric (Face ID / Touch ID) trong React Native?
**Mức độ:** `Mid-level`

Xác thực biometric được triển khai bằng các thư viện như react-native-biometrics, expo-local-authentication hoặc react-native-keychain (hỗ trợ truy cập biometric vào Keychain). Luồng điển hình trước tiên kiểm tra khả năng dùng biometric trên thiết bị, sau đó yêu cầu xác thực. Khi thành công, nó mở khóa quyền truy cập vào các credentials được lưu trữ an toàn. Biometrics không thay thế OAuth mà bổ sung một lớp bảo vệ cục bộ.

### #646. Phương pháp tốt nhất để quản lý trạng thái xác thực toàn cục trong một ứng dụng React Native là gì?
**Mức độ:** `Mid-level`

Cách tiếp cận tốt nhất là kết hợp một React Context cho trạng thái xác thực với secure storage cho các token. Khi khởi động, ứng dụng kiểm tra secure storage để tìm token hiện có và khôi phục phiên làm việc. Context cung cấp trạng thái (isAuthenticated, user, isLoading) và các phương thức (login, logout, refreshToken) cho toàn bộ ứng dụng. Sự tách biệt này cho phép quản lý tính bền vững và trạng thái một cách nhất quán.

### #647. Làm thế nào để bảo mật refresh token chống lại việc đánh cắp trên một thiết bị đã bị xâm phạm?
**Mức độ:** `Mid-level`

Nhiều biện pháp giúp tăng cường bảo mật: sử dụng xoay vòng refresh token (một refresh token mới cho mỗi lần sử dụng), triển khai phát hiện tái sử dụng (máy chủ vô hiệu hóa tất cả token nếu một refresh token cũ được sử dụng), ràng buộc token với thiết bị (device binding), và lưu trữ trong secure storage với bảo vệ bằng biometric. Ở phía máy chủ, giới hạn thời gian tồn tại và cho phép thu hồi từ xa.

### #648. Deep linking trong ngữ cảnh xác thực OAuth là gì và cấu hình nó như thế nào?
**Mức độ:** `Mid-level`

Deep linking cho phép trình duyệt chuyển hướng đến ứng dụng sau khi xác thực OAuth. Một URL scheme tùy chỉnh (myapp://callback) hoặc Universal Link / App Link đã được xác minh sẽ được cấu hình. Trong React Native, điều này được cấu hình thông qua app.json (Expo) hoặc các tệp native (Info.plist trên iOS, AndroidManifest.xml). Ứng dụng lắng nghe URL này để lấy mã ủy quyền và hoàn tất flow OAuth.

### #649. Làm thế nào để xử lý đăng xuất một cách an toàn trong ứng dụng React Native?
**Mức độ:** `Mid-level`

Đăng xuất an toàn cần nhiều bước: xóa token khỏi secure storage, thu hồi token ở phía máy chủ (gọi đến revocation endpoint của OAuth), xóa state xác thực trong bộ nhớ, và nếu dùng OIDC thì thực hiện logout của provider (end_session_endpoint). Bạn cũng phải xóa mọi cache dữ liệu người dùng và đặt lại điều hướng về màn hình đăng nhập.

### #650. Thư viện React Native nào được khuyến nghị để triển khai OAuth2/OIDC với PKCE?
**Mức độ:** `Mid-level`

react-native-app-auth là thư viện tham chiếu cho OAuth2/OIDC trong React Native. Nó bao bọc AppAuth (thư viện OAuth chính thức) và hỗ trợ sẵn PKCE, các loại grants khác nhau, quản lý token và tự động refresh. Đối với Expo, expo-auth-session cung cấp một giải pháp thay thế tích hợp. Các thư viện này tự động sử dụng trình duyệt an toàn (ASWebAuthenticationSession/Custom Tabs).

### #651. Làm thế nào để xử lý các yêu cầu đồng thời trong khi làm mới một token đã hết hạn?
**Mức độ:** `Mid-level`

Cần triển khai một cơ chế queue: khi một yêu cầu phát hiện 401, nó kích hoạt refresh nếu chưa đang diễn ra, ngược lại nó chờ. Tất cả các yêu cầu đang chờ được xếp hàng và chạy lại với token mới khi refresh hoàn tất. Nếu không có cơ chế này, nhiều lần refresh đồng thời có thể vô hiệu hóa token (rotation) hoặc tạo ra race condition.

### #652. Token binding là gì và làm thế nào để triển khai nó trong React Native?
**Mức độ:** `Mid-level`

Token binding gắn một token với một thiết bị cụ thể để ngăn việc sử dụng nó trên thiết bị khác nếu bị đánh cắp. Trong React Native, bạn có thể tạo một định danh thiết bị duy nhất (device ID) hoặc sử dụng một cryptographic key được lưu trong Keychain/Keystore. Định danh này được gửi đến server khi xác thực và được kiểm tra ở mỗi request. Server từ chối các token được sử dụng từ một thiết bị khác.

### #653. Làm thế nào để bảo vệ ứng dụng khỏi các cuộc tấn công authorization code interception mà không dùng PKCE?
**Mức độ:** `Mid-level`

Nếu không có PKCE, rủi ro là một ứng dụng độc hại được đăng ký với cùng URL scheme sẽ chặn lấy authorization code. Biện pháp bảo vệ thực sự duy nhất là sử dụng PKCE. Ngoài ra, việc sử dụng Universal Links / App Links đã được xác minh (thay vì custom schemes) mang lại sự bảo vệ bổ sung vì chúng yêu cầu xác minh tên miền. Nhưng PKCE vẫn là điều thiết yếu đối với các ứng dụng di động.

### #654. Làm thế nào để xử lý xác thực trong quá trình chuyển đổi trạng thái của ứng dụng (background/foreground)?
**Mức độ:** `Mid-level`

Khi chuyển sang background, ứng dụng có thể tùy chọn khóa quyền truy cập (yêu cầu biometrics khi quay lại). Khi trở lại foreground, bạn phải kiểm tra xem các token còn hợp lệ không và làm mới chúng nếu cần trước bất kỳ request nào. AppState cho phép lắng nghe các chuyển đổi này. Đối với các ứng dụng nhạy cảm (ngân hàng), một timer có thể buộc đăng nhập lại sau một khoảng thời gian dài ở background.

### #655. Sự khác biệt giữa ASWebAuthenticationSession (iOS) và Chrome Custom Tabs (Android) là gì?
**Mức độ:** `Mid-level`

ASWebAuthenticationSession và Chrome Custom Tabs là các thành phần tương đương dành riêng cho từng nền tảng phục vụ xác thực an toàn. Cả hai đều mở một trình duyệt hệ thống độc lập, chia sẻ cookie với trình duyệt chính nhưng ngăn ứng dụng truy cập nội dung. Khác biệt chính là ASWebAuthenticationSession hiển thị cảnh báo đồng ý, trong khi Custom Tabs mở trực tiếp. react-native-app-auth và expo-auth-session tự động sử dụng đúng thành phần tùy theo nền tảng.

### #656. Làm thế nào để triển khai xác thực im lặng (silent auth) nhằm cải thiện trải nghiệm người dùng?
**Mức độ:** `Mid-level`

Xác thực im lặng cố gắng làm mới phiên mà không cần tương tác của người dùng. Khi khởi động ứng dụng, kiểm tra xem có refresh token hợp lệ trong secure storage hay không. Nếu có, dùng nó để lấy access token mới ở chế độ nền. Nếu refresh token đã hết hạn hoặc bị thu hồi, chuyển hướng đến trang đăng nhập. Điều này mang lại trải nghiệm mượt mà khi người dùng vẫn đăng nhập giữa các phiên mà không cần nhập lại thông tin đăng nhập.

### #657. Làm thế nào để bảo mật giao tiếp giữa ứng dụng React Native và máy chủ xác thực?
**Mức độ:** `Mid-level`

Một số biện pháp là thiết yếu: chỉ sử dụng HTTPS (TLS 1.2+), triển khai certificate pinning để ngăn các cuộc tấn công MITM, xác thực chứng chỉ ở phía client, không bao giờ gửi token qua query parameters (dùng Authorization header), và sử dụng timeout ngắn cho các yêu cầu xác thực. Đối với certificate pinning, có thể dùng các thư viện như react-native-ssl-pinning hoặc TrustKit.
