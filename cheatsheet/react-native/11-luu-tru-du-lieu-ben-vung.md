# 11. Lưu trữ dữ liệu bền vững

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#214** (`Mid-level`) — Đặc điểm chính của AsyncStorage trong React Native là gì?
- **#215** (`Mid-level`) — Làm thế nào để lưu một đối tượng JavaScript trong AsyncStorage?
- **#216** (`Mid-level`) — Ưu điểm chính của MMKV so với AsyncStorage là gì?
- **#217** (`Mid-level`) — Khi nào nên dùng SQLite thay vì AsyncStorage hoặc MMKV?
- **#218** (`Mid-level`) — Đặc điểm chính của Realm so với SQLite là gì?
- **#219** (`Mid-level`) — Nên dùng giải pháp nào để lưu token xác thực một cách an toàn?
- **#220** (`Mid-level`) — Phương thức AsyncStorage nào lấy nhiều khóa trong một thao tác duy nhất?
- **#221** (`Mid-level`) — Giới hạn lưu trữ được khuyến nghị cho AsyncStorage trên Android là bao nhiêu?
- **#222** (`Mid-level`) — Làm thế nào để triển khai chiến lược cache có hết hạn trong React Native?
- **#223** (`Mid-level`) — Thư viện nào cho phép dùng SQLite với API TypeScript hiện đại trong React Native?
- **#224** (`Mid-level`) — Làm thế nào để xử lý việc migration schema cơ sở dữ liệu trong ứng dụng React Native?
- **#225** (`Mid-level`) — Sự khác biệt giữa MMKV và AsyncStorage về mặt API là gì?
- **#226** (`Mid-level`) — Làm thế nào để lưu trữ bền vững state Redux trong ứng dụng React Native?
- **#227** (`Mid-level`) — Nên áp dụng cách tiếp cận nào để mã hóa dữ liệu nhạy cảm được lưu cục bộ?
- **#228** (`Mid-level`) — Làm thế nào để tối ưu hiệu năng đọc với AsyncStorage cho lượng dữ liệu lớn?
- **#229** (`Mid-level`) — Nên áp dụng chiến lược nào để vô hiệu hóa cache khi dữ liệu máy chủ cập nhật?
- **#230** (`Mid-level`) — Realm xử lý việc đồng bộ hóa dữ liệu với backend đám mây như thế nào?
- **#231** (`Mid-level`) — Thực hành tốt nhất để lưu các tệp lớn như hình ảnh trong React Native là gì?
- **#232** (`Mid-level`) — Làm thế nào để triển khai việc xóa dữ liệu có chọn lọc khi người dùng đăng xuất?
- **#233** (`Mid-level`) — Nên chọn giải pháp lưu trữ nào cho ứng dụng cần các truy vấn phức tạp trên dữ liệu ngoại tuyến?

---

## Câu hỏi & Câu trả lời nhanh

### #214. Đặc điểm chính của AsyncStorage trong React Native là gì?
**Mức độ:** `Mid-level`

AsyncStorage là một hệ thống lưu trữ key-value bất đồng bộ, không mã hóa và bền vững. Nó hoạt động toàn cục trong toàn bộ ứng dụng và lưu dữ liệu dưới dạng chuỗi. Đây là giải pháp lưu trữ đơn giản nhất được tích hợp sẵn trong React Native, lý tưởng cho các tùy chọn người dùng đơn giản hoặc dữ liệu không nhạy cảm.

### #215. Làm thế nào để lưu một đối tượng JavaScript trong AsyncStorage?
**Mức độ:** `Mid-level`

AsyncStorage chỉ có thể lưu chuỗi. Để lưu một đối tượng JavaScript, bạn phải tuần tự hóa nó bằng JSON.stringify() trước khi lưu, rồi giải tuần tự hóa bằng JSON.parse() khi đọc. Bước này là bắt buộc vì AsyncStorage không chấp nhận đối tượng trực tiếp.

### #216. Ưu điểm chính của MMKV so với AsyncStorage là gì?
**Mức độ:** `Mid-level`

MMKV (Memory-Mapped Key-Value) mang lại hiệu năng nhanh hơn tới 30 lần so với AsyncStorage nhờ memory-mapping và truy cập dữ liệu đồng bộ. Được WeChat phát triển để xử lý hàng tỷ người dùng, nó đặc biệt phù hợp cho các ứng dụng cần đọc/ghi thường xuyên hoặc dữ liệu kích thước lớn.

### #217. Khi nào nên dùng SQLite thay vì AsyncStorage hoặc MMKV?
**Mức độ:** `Mid-level`

SQLite lý tưởng cho dữ liệu quan hệ phức tạp cần các truy vấn có cấu trúc với join, bộ lọc và sắp xếp. Khác với các giải pháp key-value như AsyncStorage hay MMKV, SQLite cho phép thao tác với các bảng có quan hệ giữa các thực thể, điều thiết yếu cho ứng dụng có mô hình dữ liệu phức tạp.

### #218. Đặc điểm chính của Realm so với SQLite là gì?
**Mức độ:** `Mid-level`

Realm là một cơ sở dữ liệu hướng đối tượng cho phép thao tác trực tiếp với các đối tượng JavaScript native mà không cần ánh xạ ORM. Các đối tượng Realm là đối tượng "sống", tự động cập nhật khi dữ liệu thay đổi. Cách tiếp cận này đơn giản hóa mã và cải thiện hiệu năng so với ánh xạ SQL truyền thống.

### #219. Nên dùng giải pháp nào để lưu token xác thực một cách an toàn?
**Mức độ:** `Mid-level`

Token xác thực và dữ liệu nhạy cảm nên được lưu trong Keychain trên iOS và Keystore trên Android thông qua thư viện như react-native-keychain hoặc expo-secure-store. Các giải pháp này sử dụng mã hóa phần cứng của hệ điều hành, khác với AsyncStorage vốn lưu dữ liệu ở dạng văn bản thuần.

### #220. Phương thức AsyncStorage nào lấy nhiều khóa trong một thao tác duy nhất?
**Mức độ:** `Mid-level`

Phương thức multiGet lấy nhiều cặp key-value trong một thao tác bất đồng bộ duy nhất, hiệu quả hơn so với việc gọi getItem nhiều lần. Nó nhận một mảng các khóa và trả về một mảng các cặp key-value. Tương tự, multiSet cho phép lưu nhiều giá trị trong một thao tác duy nhất.

### #221. Giới hạn lưu trữ được khuyến nghị cho AsyncStorage trên Android là bao nhiêu?
**Mức độ:** `Mid-level`

Trên Android, AsyncStorage sử dụng SQLite làm backend với giới hạn mặc định là 6 MB. Giới hạn này có thể được tăng trong mã native, nhưng nên giữ không quá vài MB để duy trì hiệu năng tốt. Đối với dữ liệu lớn, nên ưu tiên SQLite, Realm hoặc hệ thống tệp.

### #222. Làm thế nào để triển khai chiến lược cache có hết hạn trong React Native?
**Mức độ:** `Mid-level`

Để triển khai cache có hết hạn, hãy lưu dữ liệu kèm timestamp và kiểm tra tuổi của nó khi đọc. Nếu dữ liệu vượt quá TTL (Time To Live), coi nó là không hợp lệ và làm mới. Cách tiếp cận này kiểm soát độ mới của dữ liệu trong khi tránh các lệnh gọi mạng không cần thiết.

### #223. Thư viện nào cho phép dùng SQLite với API TypeScript hiện đại trong React Native?
**Mức độ:** `Mid-level`

react-native-quick-sqlite và expo-sqlite cung cấp các API TypeScript hiện đại cho SQLite. Các thư viện này mang lại hiệu năng tối ưu nhờ JSI (JavaScript Interface) và hỗ trợ prepared statement, transaction cùng kiểu mạnh. Chúng thay thế hiệu quả các giải pháp cũ dựa trên bridge.

### #224. Làm thế nào để xử lý việc migration schema cơ sở dữ liệu trong ứng dụng React Native?
**Mức độ:** `Mid-level`

Việc migration schema nên được quản lý bằng một hệ thống đánh phiên bản, lưu phiên bản hiện tại và thực thi các script migration cần thiết khi khởi động. Mỗi migration sửa đổi schema một cách tăng dần. Cách tiếp cận này đảm bảo người dùng hiện tại không mất dữ liệu khi ứng dụng cập nhật.

### #225. Sự khác biệt giữa MMKV và AsyncStorage về mặt API là gì?
**Mức độ:** `Mid-level`

MMKV cung cấp một API đồng bộ, khác với AsyncStorage vốn hoàn toàn bất đồng bộ. Điều này cho phép dùng các lệnh gọi trực tiếp như storage.getString('key') mà không cần await hay callback. Đặc điểm này giúp đơn giản hóa mã và cải thiện hiệu năng, đặc biệt khi đọc thường xuyên các giá trị nhỏ.

### #226. Làm thế nào để lưu trữ bền vững state Redux trong ứng dụng React Native?
**Mức độ:** `Mid-level`

redux-persist là thư viện tiêu chuẩn để lưu trữ bền vững state Redux. Nó tích hợp với nhiều backend lưu trữ khác nhau như AsyncStorage hoặc MMKV. Nó cho phép cấu hình reducer nào cần lưu, quản lý các phép biến đổi dữ liệu và kiểm soát việc rehydrate state khi khởi động ứng dụng.

### #227. Nên áp dụng cách tiếp cận nào để mã hóa dữ liệu nhạy cảm được lưu cục bộ?
**Mức độ:** `Mid-level`

Đối với dữ liệu nhạy cảm, hãy dùng Keychain (iOS) hoặc Keystore (Android) thông qua react-native-keychain vốn tận dụng mã hóa phần cứng của hệ thống. Đối với cơ sở dữ liệu, SQLCipher bổ sung mã hóa AES-256 cho SQLite. Tránh mã hóa thủ công với các khóa được lưu trong mã nguồn.

### #228. Làm thế nào để tối ưu hiệu năng đọc với AsyncStorage cho lượng dữ liệu lớn?
**Mức độ:** `Mid-level`

Để tối ưu AsyncStorage, hãy dùng multiGet cho việc đọc theo lô thay vì các lệnh gọi getItem riêng lẻ. Triển khai cache trong bộ nhớ cho dữ liệu được truy cập thường xuyên. Đối với lượng dữ liệu lớn, hãy cân nhắc chuyển sang MMKV hoặc SQLite vốn cho hiệu năng tốt hơn.

### #229. Nên áp dụng chiến lược nào để vô hiệu hóa cache khi dữ liệu máy chủ cập nhật?
**Mức độ:** `Mid-level`

Chiến lược stale-while-revalidate hiển thị dữ liệu từ cache ngay lập tức trong khi lấy dữ liệu mới ở chế độ nền. Cách tiếp cận này mang lại trải nghiệm người dùng mượt mà với hiển thị tức thì, đồng thời đảm bảo dữ liệu cuối cùng sẽ được cập nhật. TanStack Query và SWR triển khai mẫu này một cách native.

### #230. Realm xử lý việc đồng bộ hóa dữ liệu với backend đám mây như thế nào?
**Mức độ:** `Mid-level`

Realm cung cấp Atlas Device Sync (trước đây là Realm Sync) tự động đồng bộ dữ liệu giữa thiết bị và MongoDB Atlas. Việc đồng bộ xử lý xung đột, hoạt động ngoại tuyến và đồng bộ các thay đổi ngay khi kết nối được khôi phục. Tính năng này yêu cầu một gói đăng ký MongoDB Atlas.

### #231. Thực hành tốt nhất để lưu các tệp lớn như hình ảnh trong React Native là gì?
**Mức độ:** `Mid-level`

Các tệp lớn nên được lưu trong hệ thống tệp thông qua react-native-fs hoặc expo-file-system, không phải trong AsyncStorage hay cơ sở dữ liệu. Chỉ lưu đường dẫn tệp trong cơ sở dữ liệu. Dùng thư mục cache cho các tệp tạm thời và documents cho các tệp lâu dài.

### #232. Làm thế nào để triển khai việc xóa dữ liệu có chọn lọc khi người dùng đăng xuất?
**Mức độ:** `Mid-level`

Khi đăng xuất, chỉ xóa dữ liệu người dùng nhạy cảm (token, dữ liệu cá nhân) trong khi giữ lại các tùy chọn chung (giao diện, ngôn ngữ). Tổ chức lưu trữ thành các namespace riêng biệt giúp việc quản lý này dễ dàng hơn. Chỉ dùng clear() để đặt lại hoàn toàn, không dùng cho đăng xuất thông thường.

### #233. Nên chọn giải pháp lưu trữ nào cho ứng dụng cần các truy vấn phức tạp trên dữ liệu ngoại tuyến?
**Mức độ:** `Mid-level`

Đối với các truy vấn phức tạp trên dữ liệu ngoại tuyến, SQLite hoặc Realm là những lựa chọn tốt nhất. SQLite cho phép các truy vấn SQL hoàn chỉnh với join và tổng hợp. Realm cung cấp một API đối tượng với các truy vấn lọc hiệu năng cao. AsyncStorage và MMKV chỉ giới hạn ở việc tra cứu key-value đơn giản, không có khả năng truy vấn nâng cao.
