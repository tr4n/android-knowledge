# 06. Networking Android

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 29
- **Phân bố mức độ:** Junior: 29 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#140** (`Junior`) — Permission nào cần thiết để truy cập Internet?
- **#141** (`Junior`) — Retrofit là gì?
- **#142** (`Junior`) — Các phương thức HTTP chính là gì?
- **#143** (`Junior`) — Phương thức HTTP GET dùng để làm gì?
- **#144** (`Junior`) — Phương thức HTTP POST dùng để làm gì?
- **#145** (`Junior`) — Sự khác biệt giữa PUT và PATCH là gì?
- **#146** (`Junior`) — Làm thế nào để định nghĩa một interface Retrofit?
- **#147** (`Junior`) — Làm thế nào để tạo một instance Retrofit?
- **#148** (`Junior`) — Converter Factory trong Retrofit là gì?
- **#149** (`Junior`) — Gson là gì?
- **#150** (`Junior`) — OkHttp là gì?
- **#151** (`Junior`) — Tại sao chúng ta không thể thực hiện các cuộc gọi mạng trên UI thread?
- **#152** (`Junior`) — REST API là gì?
- **#153** (`Junior`) — Mã HTTP 200 có nghĩa là gì?
- **#154** (`Junior`) — Mã HTTP 404 có nghĩa là gì?
- **#155** (`Junior`) — Mã HTTP 500 có nghĩa là gì?
- **#156** (`Junior`) — Mã HTTP 201 có nghĩa là gì?
- **#157** (`Junior`) — Làm thế nào để xử lý lỗi mạng trong Retrofit?
- **#158** (`Junior`) — Annotation @Query trong Retrofit là gì?
- **#159** (`Junior`) — Annotation @Body trong Retrofit là gì?
- **#160** (`Junior`) — Annotation @Path trong Retrofit là gì?
- **#161** (`Junior`) — Network Security Config là gì?
- **#162** (`Junior`) — Tại sao HTTP cleartext bị chặn theo mặc định từ Android 9?
- **#163** (`Junior`) — Moshi là gì?
- **#164** (`Junior`) — Làm thế nào để thêm một HTTP header trong Retrofit?
- **#165** (`Junior`) — Sự khác biệt giữa Response<T> và T trong Retrofit là gì?
- **#166** (`Junior`) — Làm thế nào để cấu hình timeout trong Retrofit/OkHttp?
- **#167** (`Junior`) — kotlinx.serialization là gì?
- **#168** (`Junior`) — Điều gì xảy ra nếu thiết bị không có kết nối Internet trong khi gọi Retrofit?

---

## Câu hỏi & Câu trả lời nhanh

### #140. Permission nào cần thiết để truy cập Internet?
**Mức độ:** `Junior`

Permission <uses-permission android:name='android.permission.INTERNET' /> phải được khai báo trong AndroidManifest.xml. Đây là một permission thông thường (không phải dangerous) không yêu cầu yêu cầu runtime. Không có permission này, mọi nỗ lực kết nối mạng sẽ thất bại với SecurityException.

### #141. Retrofit là gì?
**Mức độ:** `Junior`

Retrofit là một HTTP client type-safe cho Android và Java được phát triển bởi Square. Nó biến một HTTP API thành interface Java/Kotlin với annotation. Retrofit tự động xử lý serialization/deserialization JSON, các request bất đồng bộ, và tích hợp với OkHttp, Coroutines, RxJava. Đây là giải pháp được Google khuyến nghị cho các cuộc gọi mạng.

### #142. Các phương thức HTTP chính là gì?
**Mức độ:** `Junior`

Các phương thức HTTP chính là: GET (lấy resource), POST (tạo resource), PUT (cập nhật hoàn toàn resource), PATCH (cập nhật một phần), DELETE (xóa resource), HEAD (chỉ lấy headers), OPTIONS (tùy chọn giao tiếp). GET và DELETE là idempotent, POST thì không.

### #143. Phương thức HTTP GET dùng để làm gì?
**Mức độ:** `Junior`

GET được sử dụng để LẤY dữ liệu từ server. Nó là idempotent (nhiều lệnh gọi giống nhau tạo ra cùng một kết quả), không nên thay đổi trạng thái của server, và các tham số nằm trong URL (query parameters). Ví dụ: GET /users/123 lấy người dùng có ID 123. Đây là phương thức mặc định của trình duyệt.

### #144. Phương thức HTTP POST dùng để làm gì?
**Mức độ:** `Junior`

POST được sử dụng để TẠO một resource mới trên server. KHÔNG phải là idempotent (nhiều lệnh gọi tạo ra nhiều resource). Dữ liệu nằm trong body của request (không phải trong URL). Ví dụ: POST /users với JSON body tạo người dùng mới. Server thường trả về 201 Created với URL của resource đã tạo.

### #145. Sự khác biệt giữa PUT và PATCH là gì?
**Mức độ:** `Junior`

PUT thay thế HOÀN TOÀN resource: phải gửi tất cả các trường, các trường không được gửi sẽ được đặt thành null hoặc giá trị mặc định. PATCH thực hiện cập nhật MỘT PHẦN: chỉ các trường được gửi mới được sửa đổi. Ví dụ: PATCH /users/123 {name: 'John'} chỉ sửa đổi tên. PUT là idempotent, PATCH có thể tùy thuộc vào triển khai.

### #146. Làm thế nào để định nghĩa một interface Retrofit?
**Mức độ:** `Junior`

Tạo một interface Kotlin/Java với các phương thức được annotate: @GET, @POST, v.v. cho endpoint, @Path cho tham số URL, @Query cho query params, @Body cho body của request. Ví dụ: @GET('users/{id}') suspend fun getUser(@Path('id') userId: Int): User. Retrofit tự động tạo triển khai.

### #147. Làm thế nào để tạo một instance Retrofit?
**Mức độ:** `Junior`

Sử dụng Retrofit.Builder(): val retrofit = Retrofit.Builder().baseUrl('https://api.example.com/').addConverterFactory(GsonConverterFactory.create()).build(). Sau đó tạo service: val api = retrofit.create(ApiService::class.java). baseUrl là bắt buộc, converter factory xử lý serialization JSON. Có thể thêm client OkHttp tùy chỉnh.

### #148. Converter Factory trong Retrofit là gì?
**Mức độ:** `Junior`

Một Converter Factory xử lý serialization/deserialization giữa các đối tượng Kotlin/Java và các định dạng mạng (JSON, XML, v.v.). Tùy chọn: GsonConverterFactory (Gson), MoshiConverterFactory (Moshi), KotlinxSerializationConverterFactory (kotlinx.serialization). Không có converter, Retrofit không thể tự động chuyển đổi các phản hồi JSON thành các đối tượng.

### #149. Gson là gì?
**Mức độ:** `Junior`

Gson là một thư viện Google để serialize/deserialize các đối tượng Java/Kotlin sang/từ JSON. Cách sử dụng: val json = gson.toJson(user) (đối tượng sang JSON), val user = gson.fromJson(json, User::class.java) (JSON sang đối tượng). Sử dụng reflection, hỗ trợ các kiểu generic, adapters tùy chỉnh. Lựa chọn thay thế: Moshi (hiện đại hơn, ít reflection hơn).

### #150. OkHttp là gì?
**Mức độ:** `Junior`

OkHttp là một HTTP client hiện đại được phát triển bởi Square. Nó xử lý các kết nối (pooling, keep-alive), nén GZIP tự động, cache HTTP, retry tự động, interceptors. Retrofit sử dụng OkHttp trong nội bộ. Có thể tạo OkHttpClient tùy chỉnh để thêm headers, timeout, interceptors log, xác thực.

### #151. Tại sao chúng ta không thể thực hiện các cuộc gọi mạng trên UI thread?
**Mức độ:** `Junior`

Các cuộc gọi mạng chậm (độ trễ, băng thông). Thực thi trên UI thread sẽ chặn giao diện: ứng dụng đóng băng, ANR (Application Not Responding) sau 5 giây. Android ném NetworkOnMainThreadException nếu cố gắng thực hiện cuộc gọi mạng đồng bộ trên UI thread. Giải pháp: Coroutines (suspend), Callbacks, RxJava, AsyncTask (deprecated).

### #152. REST API là gì?
**Mức độ:** `Junior`

REST (REpresentational State Transfer) là một phong cách kiến trúc cho các API web. Nguyên tắc: các resource được xác định bởi URL, các phương thức HTTP chuẩn (GET, POST, PUT, DELETE), stateless (mỗi request là độc lập), biểu diễn JSON/XML, các mã trạng thái HTTP. Ví dụ: GET /users/123, POST /users, PUT /users/123, DELETE /users/123.

### #153. Mã HTTP 200 có nghĩa là gì?
**Mức độ:** `Junior`

200 OK có nghĩa là request THÀNH CÔNG. Đó là mã thành công chuẩn cho GET (resource được tìm thấy và trả về), PUT (cập nhật thành công), DELETE (xóa thành công). Body của response thường chứa dữ liệu được yêu cầu. 200 không đảm bảo body hợp lệ, chỉ đảm bảo rằng request HTTP hoạt động.

### #154. Mã HTTP 404 có nghĩa là gì?
**Mức độ:** `Junior`

404 Not Found có nghĩa là resource được yêu cầu KHÔNG tồn tại trên server. Đó là lỗi CLIENT (4xx): URL không chính xác hoặc resource đã bị xóa. Ví dụ: GET /users/999 nếu người dùng 999 không tồn tại. Đừng nhầm lẫn với 400 Bad Request (cú pháp không hợp lệ) hoặc 403 Forbidden (truy cập bị từ chối).

### #155. Mã HTTP 500 có nghĩa là gì?
**Mức độ:** `Junior`

500 Internal Server Error có nghĩa là đã xảy ra LỖI SERVER (5xx). Vấn đề là phía server, không phải client: crash, exception không được xử lý, không thể truy cập cơ sở dữ liệu. Client không thể làm gì, server phải được sửa. Các mã 5xx khác: 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout.

### #156. Mã HTTP 201 có nghĩa là gì?
**Mức độ:** `Junior`

201 Created có nghĩa là một resource đã được TẠO thành công. Sử dụng với POST: POST /users tạo người dùng và trả về 201. Response thường bao gồm header Location với URL của resource được tạo: Location: /users/123. Body thường chứa resource được tạo hoàn chỉnh.

### #157. Làm thế nào để xử lý lỗi mạng trong Retrofit?
**Mức độ:** `Junior`

Với Coroutines: sử dụng try/catch xung quanh lệnh gọi suspend. Phản hồi Retrofit chứa isSuccessful, code, body(), errorBody(). Đối với lỗi HTTP (4xx, 5xx), kiểm tra response.isSuccessful. Đối với lỗi mạng (timeout, không có kết nối), HttpException hoặc IOException. Có thể tạo một sealed class Result<T> để xử lý Success/Error gọn gàng.

### #158. Annotation @Query trong Retrofit là gì?
**Mức độ:** `Junior`

@Query thêm một tham số query string vào URL. Ví dụ: @GET('search') fun search(@Query('q') query: String, @Query('limit') limit: Int) tạo ra /search?q=value&limit=10. Các giá trị null bị bỏ qua. Đối với nhiều tham số động, sử dụng @QueryMap với Map<String, String>. Retrofit tự động mã hóa các ký tự đặc biệt.

### #159. Annotation @Body trong Retrofit là gì?
**Mức độ:** `Junior`

@Body gửi một đối tượng trong body của HTTP request (cho POST, PUT, PATCH). Đối tượng được tự động serialize sang JSON thông qua Converter Factory. Ví dụ: @POST('users') fun createUser(@Body user: User): Response<User>. Đừng sử dụng với GET (GET không có body). Chỉ một annotation @Body cho mỗi phương thức.

### #160. Annotation @Path trong Retrofit là gì?
**Mức độ:** `Junior`

@Path thay thế một phần biến của URL. Ví dụ: @GET('users/{id}') fun getUser(@Path('id') userId: Int) với userId=123 tạo ra /users/123. Hữu ích cho ID, slug, v.v. Nhiều @Path có thể: @GET('users/{userId}/posts/{postId}'). Retrofit tự động mã hóa các ký tự đặc biệt.

### #161. Network Security Config là gì?
**Mức độ:** `Junior`

Network Security Config là một tệp XML (res/xml/network_security_config.xml) cấu hình cài đặt bảo mật mạng: cho phép HTTP cleartext (cleartextTrafficPermitted), chứng chỉ SSL tùy chỉnh, certificate pinning. Được tham chiếu trong Manifest với android:networkSecurityConfig. Theo mặc định kể từ Android 9, lưu lượng HTTP cleartext bị chặn (chỉ cho phép HTTPS).

### #162. Tại sao HTTP cleartext bị chặn theo mặc định từ Android 9?
**Mức độ:** `Junior`

Vì lý do BẢO MẬT và RIÊNG TƯ. HTTP cleartext (không mã hóa) làm lộ dữ liệu: mật khẩu, token, dữ liệu cá nhân có thể bị chặn (tấn công man-in-the-middle). HTTPS (HTTP + TLS/SSL) mã hóa các thông tin liên lạc. Để cho phép HTTP trong dev, thêm cleartextTrafficPermitted='true' trong Network Security Config (đừng làm trong production!).

### #163. Moshi là gì?
**Mức độ:** `Junior`

Moshi là một thư viện JSON hiện đại của Square, thay thế cho Gson. Ưu điểm: nhanh hơn (ít reflection hơn), API thân thiện với Kotlin, xử lý lỗi nghiêm ngặt, hỗ trợ kotlin.serialization. Sử dụng với Retrofit: MoshiConverterFactory. Moshi yêu cầu annotation @JsonClass(generateAdapter = true) hoặc kapt/ksp để tạo adapters.

### #164. Làm thế nào để thêm một HTTP header trong Retrofit?
**Mức độ:** `Junior`

Nhiều phương pháp: 1) Annotation @Header trên tham số: @GET('users') fun getUsers(@Header('Authorization') token: String). 2) @Headers trên phương thức: @Headers('Content-Type: application/json'). 3) Cho tất cả các cuộc gọi: thêm Interceptor trong OkHttpClient sửa đổi các request. Giải pháp 3 được khuyến nghị cho các header chung (Authorization, API key).

### #165. Sự khác biệt giữa Response<T> và T trong Retrofit là gì?
**Mức độ:** `Junior`

Response<T> chứa TẤT CẢ: mã HTTP, headers, body (response.body()), errorBody(). Cho phép xử lý thủ công các mã 4xx/5xx với response.isSuccessful. T trực tiếp trả về đối tượng được deserialize nhưng ném exception khi có lỗi HTTP. Với coroutines, sử dụng Response<T> để kiểm soát chi tiết, T để đơn giản nếu các lỗi được xử lý toàn cục.

### #166. Làm thế nào để cấu hình timeout trong Retrofit/OkHttp?
**Mức độ:** `Junior`

Tạo OkHttpClient tùy chỉnh với timeouts: val client = OkHttpClient.Builder().connectTimeout(30, TimeUnit.SECONDS).readTimeout(30, TimeUnit.SECONDS).writeTimeout(30, TimeUnit.SECONDS).build(). Sau đó thêm vào Retrofit: Retrofit.Builder().client(client). Mặc định: 10s connect, 10s read, 10s write. Tăng cho uploads/downloads dài.

### #167. kotlinx.serialization là gì?
**Mức độ:** `Junior`

kotlinx.serialization là thư viện Kotlin chính thức cho serialization JSON (và các định dạng khác). Ưu điểm: đa nền tảng (Kotlin Multiplatform), compile-time (không có reflection runtime), type-safe, các annotation @Serializable. Sử dụng với Retrofit: KotlinxSerializationConverterFactory. Hiện đại hơn Gson/Moshi, được khuyến nghị cho các dự án Kotlin mới.

### #168. Điều gì xảy ra nếu thiết bị không có kết nối Internet trong khi gọi Retrofit?
**Mức độ:** `Junior`

Retrofit/OkHttp ném một exception: UnknownHostException (DNS thất bại), SocketTimeoutException (timeout), IOException chung. Với coroutines, exception được bắt trong try/catch. Quan trọng: kiểm tra kết nối TRƯỚC khi gọi với ConnectivityManager để có UX tốt hơn, hoặc xử lý exception và hiển thị thông báo phù hợp (không có mạng vs lỗi server).
