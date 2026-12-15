# 05. Quản lý Dữ liệu Android

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 29
- **Phân bố mức độ:** Junior: 29 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#111** (`Junior`) — SharedPreferences trong Android là gì?
- **#112** (`Junior`) — Làm thế nào để lưu một giá trị vào SharedPreferences?
- **#113** (`Junior`) — Sự khác biệt giữa apply() và commit() là gì?
- **#114** (`Junior`) — Làm thế nào để đọc một giá trị từ SharedPreferences?
- **#115** (`Junior`) — Jetpack DataStore là gì?
- **#116** (`Junior`) — Hai loại DataStore là gì?
- **#117** (`Junior`) — Làm thế nào để đọc một giá trị từ Preferences DataStore?
- **#118** (`Junior`) — Làm thế nào để ghi một giá trị vào Preferences DataStore?
- **#119** (`Junior`) — Sự khác biệt giữa Internal Storage và External Storage là gì?
- **#120** (`Junior`) — Làm thế nào để ghi một tập tin vào Internal Storage?
- **#121** (`Junior`) — Làm thế nào để đọc một tập tin từ Internal Storage?
- **#122** (`Junior`) — Cache Directory là gì?
- **#123** (`Junior`) — Làm thế nào để truy cập Cache Directory?
- **#124** (`Junior`) — Scoped Storage (Android 10+) là gì?
- **#125** (`Junior`) — App-specific storage là gì?
- **#126** (`Junior`) — Làm thế nào để truy cập App-specific external directory?
- **#127** (`Junior`) — Làm thế nào để kiểm tra xem bộ nhớ ngoài có sẵn không?
- **#128** (`Junior`) — Cần quyền nào để đọc bộ nhớ ngoài (Android <10)?
- **#129** (`Junior`) — Làm thế nào để xóa một tập tin khỏi Internal Storage?
- **#130** (`Junior`) — Làm thế nào để liệt kê tất cả các tập tin trong Internal Storage?
- **#131** (`Junior`) — Sự khác biệt giữa filesDir và cacheDir là gì?
- **#132** (`Junior`) — Làm thế nào để tạo một thư mục con trong Internal Storage?
- **#133** (`Junior`) — Điều gì xảy ra với tập tin ứng dụng khi gỡ cài đặt?
- **#134** (`Junior`) — Lợi thế chính của DataStore so với SharedPreferences là gì?
- **#135** (`Junior`) — Làm thế nào để di chuyển từ SharedPreferences sang DataStore?
- **#136** (`Junior`) — Các tập tin SharedPreferences được lưu trữ vật lý ở đâu?
- **#137** (`Junior`) — Bạn có thể lưu các đối tượng phức tạp trong SharedPreferences không?
- **#138** (`Junior`) — Kích thước tối đa được khuyến nghị cho SharedPreferences là bao nhiêu?
- **#139** (`Junior`) — Làm thế nào để xóa tất cả dữ liệu khỏi SharedPreferences?

---

## Câu hỏi & Câu trả lời nhanh

### #111. SharedPreferences trong Android là gì?
**Mức độ:** `Junior`

SharedPreferences là một hệ thống lưu trữ key-value đơn giản để lưu dữ liệu nguyên thủy (int, boolean, float, long, String, Set<String>). Dữ liệu được duy trì giữa các phiên ứng dụng và khởi động lại. Lý tưởng cho tùy chọn người dùng, cài đặt, dữ liệu nhỏ. API đơn giản: getSharedPreferences(), edit(), putString(), apply()/commit().

### #112. Làm thế nào để lưu một giá trị vào SharedPreferences?
**Mức độ:** `Junior`

Lấy instance: val prefs = context.getSharedPreferences('name', Context.MODE_PRIVATE). Chỉnh sửa: val editor = prefs.edit(); editor.putString('key', 'value'); editor.apply() (bất đồng bộ) hoặc editor.commit() (đồng bộ). Cũng có thể chain: prefs.edit().putString('key', 'value').apply().

### #113. Sự khác biệt giữa apply() và commit() là gì?
**Mức độ:** `Junior`

apply() là bất đồng bộ (ghi ở chế độ nền, không chặn UI thread), không trả về gì, được khuyến nghị trong hầu hết các trường hợp. commit() là đồng bộ (chặn cho đến khi ghi xong), trả về boolean (true nếu thành công), hữu ích nếu cần xác minh thành công ngay lập tức. apply() có hiệu năng tốt hơn cho UI.

### #114. Làm thế nào để đọc một giá trị từ SharedPreferences?
**Mức độ:** `Junior`

Sử dụng các phương thức get với giá trị mặc định: val name = prefs.getString('key', 'default'), val count = prefs.getInt('count', 0), val isEnabled = prefs.getBoolean('enabled', false). Giá trị mặc định được trả về nếu key không tồn tại. Không cần edit() để đọc.

### #115. Jetpack DataStore là gì?
**Mức độ:** `Junior`

DataStore là sự thay thế hiện đại cho SharedPreferences. Cung cấp hai loại: Preferences DataStore (key-value type-safe với Flow/coroutines) và Proto DataStore (đối tượng kiểu với Protocol Buffers). Ưu điểm: bất đồng bộ mặc định, type-safe, xử lý lỗi, giao dịch nguyên tử. API dựa trên Kotlin Flow.

### #116. Hai loại DataStore là gì?
**Mức độ:** `Junior`

Preferences DataStore: lưu trữ key-value đơn giản, tương tự SharedPreferences nhưng với Flow. Proto DataStore: lưu trữ đối tượng kiểu được định nghĩa với Protocol Buffers (lược đồ .proto), có cấu trúc hơn và type-safe. Preferences đơn giản hơn để bắt đầu, Proto tốt hơn cho dữ liệu phức tạp và xác thực.

### #117. Làm thế nào để đọc một giá trị từ Preferences DataStore?
**Mức độ:** `Junior`

Sử dụng Flow: val userNameFlow: Flow<String> = dataStore.data.map { prefs -> prefs[stringPreferencesKey('userName')] ?: 'default' }. Sau đó collect với lifecycleScope.launch { userNameFlow.collect { name -> ... } }. Bất đồng bộ và phản ứng: các thay đổi được phát ra tự động.

### #118. Làm thế nào để ghi một giá trị vào Preferences DataStore?
**Mức độ:** `Junior`

Sử dụng edit() như suspend: dataStore.edit { prefs -> prefs[stringPreferencesKey('userName')] = 'new' }. Đây là một suspend function, phải được gọi từ một coroutine. Các sửa đổi là nguyên tử: hoặc tất cả thành công hoặc không có gì. An toàn hơn SharedPreferences.

### #119. Sự khác biệt giữa Internal Storage và External Storage là gì?
**Mức độ:** `Junior`

Internal Storage: riêng tư cho ứng dụng (các ứng dụng khác không thể truy cập), luôn có sẵn, bị xóa khi gỡ cài đặt, không cần quyền. External Storage: có thể chia sẻ, có thể tháo rời (thẻ SD), yêu cầu quyền (Android <10), vẫn tồn tại sau khi gỡ cài đặt. Từ Android 10, Scoped Storage thay đổi các quy tắc.

### #120. Làm thế nào để ghi một tập tin vào Internal Storage?
**Mức độ:** `Junior`

Sử dụng context.openFileOutput(): val file = context.openFileOutput('filename.txt', Context.MODE_PRIVATE); file.write('content'.toByteArray()); file.close(). Hoặc với File: val file = File(context.filesDir, 'filename.txt'); file.writeText('content'). Các tập tin nằm trong /data/data/package/files/.

### #121. Làm thế nào để đọc một tập tin từ Internal Storage?
**Mức độ:** `Junior`

Sử dụng context.openFileInput(): val input = context.openFileInput('filename.txt'); val content = input.bufferedReader().use { it.readText() }. Hoặc với File: val file = File(context.filesDir, 'filename.txt'); val content = file.readText(). Tập tin phải tồn tại nếu không sẽ FileNotFoundException.

### #122. Cache Directory là gì?
**Mức độ:** `Junior`

Cache Directory (context.cacheDir) là không gian lưu trữ tạm thời cho các tập tin không thiết yếu. Hệ thống có thể tự động xóa chúng nếu dung lượng đĩa thấp. Không cần quyền. Được sử dụng cho: hình ảnh tải xuống tạm thời, tập tin temp, bộ nhớ đệm mạng. Dọn dẹp thủ công với file.delete() hoặc để hệ thống quản lý.

### #123. Làm thế nào để truy cập Cache Directory?
**Mức độ:** `Junior`

Sử dụng context.cacheDir cho bộ nhớ đệm nội bộ: val cacheFile = File(context.cacheDir, 'temp.txt'). Hoặc context.externalCacheDir cho bộ nhớ đệm bên ngoài (thẻ SD nếu có). Cả hai đều được dọn dẹp khi gỡ cài đặt. externalCacheDir có thể là null nếu bộ nhớ ngoài không khả dụng.

### #124. Scoped Storage (Android 10+) là gì?
**Mức độ:** `Junior`

Scoped Storage giới hạn quyền truy cập bộ nhớ ngoài. Các ứng dụng có quyền truy cập tự do vào không gian riêng của ứng dụng (getExternalFilesDir), nhưng cần MediaStore API hoặc Storage Access Framework để truy cập tập tin của các ứng dụng khác. Mục tiêu: bảo vệ quyền riêng tư, tránh lộn xộn. Không cần WRITE_EXTERNAL_STORAGE cho không gian riêng.

### #125. App-specific storage là gì?
**Mức độ:** `Junior`

App-specific storage là không gian dành riêng cho ứng dụng trong bộ nhớ ngoài: getExternalFilesDir(), getExternalCacheDir(). Không cần quyền từ Android 10. Tập tin bị xóa khi gỡ cài đặt. Lý tưởng cho các tập tin ứng dụng cần ở trên bộ nhớ ngoài (tập tin lớn, phương tiện). Hiển thị qua MTP/USB.

### #126. Làm thế nào để truy cập App-specific external directory?
**Mức độ:** `Junior`

Sử dụng context.getExternalFilesDir(type): val musicDir = context.getExternalFilesDir(Environment.DIRECTORY_MUSIC); val file = File(musicDir, 'song.mp3'). Các loại có sẵn: DIRECTORY_MUSIC, DIRECTORY_PICTURES, DIRECTORY_DOWNLOADS, v.v. hoặc null cho gốc. Có thể trả về null nếu bộ nhớ ngoài không khả dụng.

### #127. Làm thế nào để kiểm tra xem bộ nhớ ngoài có sẵn không?
**Mức độ:** `Junior`

Sử dụng Environment.getExternalStorageState(): val state = Environment.getExternalStorageState(); val isAvailable = state == Environment.MEDIA_MOUNTED (đọc/ghi) hoặc state == Environment.MEDIA_MOUNTED_READ_ONLY (chỉ đọc). Kiểm tra trước khi truy cập bộ nhớ ngoài vì nó có thể bị tháo hoặc không có.

### #128. Cần quyền nào để đọc bộ nhớ ngoài (Android <10)?
**Mức độ:** `Junior`

READ_EXTERNAL_STORAGE để đọc, WRITE_EXTERNAL_STORAGE để ghi (cũng bao gồm đọc). Đây là các dangerous permissions cần yêu cầu runtime. Từ Android 10 với Scoped Storage, các quyền này không còn cần thiết cho app-specific storage. Đối với Android 11+, ưu tiên sử dụng MediaStore hoặc SAF.

### #129. Làm thế nào để xóa một tập tin khỏi Internal Storage?
**Mức độ:** `Junior`

Sử dụng context.deleteFile('filename') trả về boolean, hoặc với File: val file = File(context.filesDir, 'filename.txt'); val deleted = file.delete(). Để xóa tất cả tập tin trong một thư mục: dir.listFiles()?.forEach { it.delete() }. Kiểm tra giá trị trả về để xác nhận việc xóa.

### #130. Làm thế nào để liệt kê tất cả các tập tin trong Internal Storage?
**Mức độ:** `Junior`

Sử dụng context.fileList() trả về Array<String> tên tập tin, hoặc context.filesDir.listFiles() trả về Array<File>?. Ví dụ: val files = context.filesDir.listFiles()?.filter { it.isFile }?.map { it.name }. Kiểm tra null vì listFiles() có thể trả về null.

### #131. Sự khác biệt giữa filesDir và cacheDir là gì?
**Mức độ:** `Junior`

filesDir (context.filesDir): lưu trữ lâu dài cho các tập tin quan trọng của ứng dụng, chỉ bị xóa khi gỡ cài đặt. cacheDir (context.cacheDir): lưu trữ tạm thời, hệ thống có thể tự động xóa tập tin nếu dung lượng thấp. Sử dụng filesDir cho dữ liệu quan trọng, cacheDir cho dữ liệu tạm thời/có thể tạo lại.

### #132. Làm thế nào để tạo một thư mục con trong Internal Storage?
**Mức độ:** `Junior`

Sử dụng File với filesDir: val subDir = File(context.filesDir, 'myFolder'); subDir.mkdir() (tạo một cấp) hoặc subDir.mkdirs() (tạo nhiều cấp). Kiểm tra kết quả boolean hoặc subDir.exists(). Sau đó tạo các tập tin bên trong: File(subDir, 'file.txt').

### #133. Điều gì xảy ra với tập tin ứng dụng khi gỡ cài đặt?
**Mức độ:** `Junior`

Internal Storage (filesDir, cacheDir): BỊ XÓA khi gỡ cài đặt. App-specific external storage (getExternalFilesDir, getExternalCacheDir): BỊ XÓA. SharedPreferences: BỊ XÓA. Chỉ các tập tin trong các thư mục công khai (MediaStore, Downloads) tồn tại sau khi gỡ cài đặt.

### #134. Lợi thế chính của DataStore so với SharedPreferences là gì?
**Mức độ:** `Junior`

DataStore mặc định là bất đồng bộ (không chặn UI), type-safe (ít lỗi hơn), xử lý các ngoại lệ đúng cách, giao dịch nguyên tử, dựa trên Kotlin Flow (phản ứng). SharedPreferences có thể chặn thread chính với commit(), lỗi im lặng, không type-safe, không có API phản ứng gốc. DataStore là tương lai được khuyến nghị.

### #135. Làm thế nào để di chuyển từ SharedPreferences sang DataStore?
**Mức độ:** `Junior`

Sử dụng SharedPreferencesMigration khi tạo DataStore: val dataStore = context.createDataStore(migrations = listOf(SharedPreferencesMigration(context, 'prefs_name'))). Việc di chuyển xảy ra tự động ở lần truy cập đầu tiên, dữ liệu cũ được sao chép sau đó bị xóa khỏi SharedPreferences. Trong suốt với người dùng.

### #136. Các tập tin SharedPreferences được lưu trữ vật lý ở đâu?
**Mức độ:** `Junior`

Trong /data/data/package.name/shared_prefs/ dưới dạng các tập tin XML. Mỗi SharedPreferences tạo một tập tin .xml. Có thể xem chúng bằng Device File Explorer trong Android Studio. Định dạng: key-value trong XML. Không bao giờ chỉnh sửa thủ công, sử dụng API. Chỉ ứng dụng có thể truy cập (trừ root).

### #137. Bạn có thể lưu các đối tượng phức tạp trong SharedPreferences không?
**Mức độ:** `Junior`

Trực tiếp không, chỉ kiểu nguyên thủy và Set<String>. Đối với các đối tượng phức tạp: tuần tự hóa thành JSON (với Gson/Moshi) sau đó lưu trữ String: prefs.edit().putString('user', gson.toJson(user)).apply(). Để truy xuất: val user = gson.fromJson(prefs.getString('user', '{}'), User::class.java). Lựa chọn hiện đại: sử dụng Proto DataStore với Protocol Buffers.

### #138. Kích thước tối đa được khuyến nghị cho SharedPreferences là bao nhiêu?
**Mức độ:** `Junior`

Không có giới hạn nghiêm ngặt, nhưng giữ <1MB là lý tưởng. SharedPreferences tải mọi thứ vào bộ nhớ khi khởi động. Quá nhiều dữ liệu = khởi động chậm, tiêu thụ bộ nhớ. Đối với dữ liệu lớn, hãy sử dụng cơ sở dữ liệu (Room) hoặc tập tin. SharedPreferences chỉ dành cho dữ liệu cấu hình nhỏ.

### #139. Làm thế nào để xóa tất cả dữ liệu khỏi SharedPreferences?
**Mức độ:** `Junior`

Sử dụng clear(): prefs.edit().clear().apply() xóa tất cả các cặp key-value. Để xóa một key cụ thể: prefs.edit().remove('key').apply(). clear() hoàn toàn làm trống tập tin SharedPreferences. Cảnh báo: không thể hoàn tác, luôn sao lưu nếu cần.
