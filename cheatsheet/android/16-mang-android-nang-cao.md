# 16. Mạng Android Nâng Cao

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 13
- **Phân bố mức độ:** Junior: 0 | Mid-level: 13 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#380** (`Mid-level`) — Interceptor trong OkHttp là gì?
- **#381** (`Mid-level`) — Làm thế nào để thêm Interceptor vào OkHttpClient?
- **#382** (`Mid-level`) — Logging Interceptor dùng để làm gì?
- **#383** (`Mid-level`) — Làm thế nào để tạo Authentication Interceptor để thêm Bearer token?
- **#384** (`Mid-level`) — Làm thế nào để thêm header tùy chỉnh vào tất cả các yêu cầu bằng Interceptor?
- **#385** (`Mid-level`) — Làm thế nào để cấu hình timeouts trong OkHttpClient?
- **#386** (`Mid-level`) — Làm thế nào để xử lý lỗi mạng theo cách nâng cao trong Interceptor?
- **#387** (`Mid-level`) — Apollo Client cho Android là gì?
- **#388** (`Mid-level`) — Làm thế nào để cấu hình Apollo Client trong một dự án Android?
- **#389** (`Mid-level`) — Làm thế nào để thực thi một GraphQL query với Apollo Client?
- **#390** (`Mid-level`) — Làm thế nào để thực thi một GraphQL mutation với Apollo Client?
- **#391** (`Mid-level`) — GraphQL subscription là gì và cách sử dụng với Apollo như thế nào?
- **#392** (`Mid-level`) — Apollo Client xử lý bộ đệm dữ liệu như thế nào?

---

## Câu hỏi & Câu trả lời nhanh

### #380. Interceptor trong OkHttp là gì?
**Mức độ:** `Mid-level`

Interceptor là một cơ chế mạnh mẽ của OkHttp cho phép chặn, quan sát và sửa đổi các yêu cầu và phản hồi HTTP. Nó thực thi giữa ứng dụng và mạng, cho phép thêm header, ghi log, xử lý xác thực, v.v.

### #381. Làm thế nào để thêm Interceptor vào OkHttpClient?
**Mức độ:** `Mid-level`

Sử dụng builder của OkHttpClient với phương thức addInterceptor() cho application interceptors hoặc addNetworkInterceptor() cho network interceptors. Các Interceptors được thực thi theo thứ tự chúng được thêm vào.

### #382. Logging Interceptor dùng để làm gì?
**Mức độ:** `Mid-level`

Logging Interceptor (HttpLoggingInterceptor) cho phép ghi lại tất cả các yêu cầu và phản hồi HTTP để gỡ lỗi. Bạn có thể cấu hình mức độ log: NONE, BASIC (dòng yêu cầu), HEADERS (với headers), BODY (với body đầy đủ).

### #383. Làm thế nào để tạo Authentication Interceptor để thêm Bearer token?
**Mức độ:** `Mid-level`

Triển khai Interceptor, lấy yêu cầu gốc, tạo yêu cầu mới với header Authorization được thêm qua newBuilder().addHeader("Authorization", "Bearer $token"), sau đó tiến hành với yêu cầu mới.

### #384. Làm thế nào để thêm header tùy chỉnh vào tất cả các yêu cầu bằng Interceptor?
**Mức độ:** `Mid-level`

Trong phương thức intercept(), sửa đổi yêu cầu với chain.request().newBuilder().addHeader("Header-Name", "value").build(), sau đó gọi chain.proceed(newRequest) để tiếp tục với yêu cầu đã sửa đổi.

### #385. Làm thế nào để cấu hình timeouts trong OkHttpClient?
**Mức độ:** `Mid-level`

Sử dụng các phương thức connectTimeout(), readTimeout() và writeTimeout() trên builder của OkHttpClient với khoảng thời gian và đơn vị thời gian. Ví dụ: connectTimeout(30, TimeUnit.SECONDS).

### #386. Làm thế nào để xử lý lỗi mạng theo cách nâng cao trong Interceptor?
**Mức độ:** `Mid-level`

Bọc chain.proceed() trong try-catch để bắt IOException (mạng), kiểm tra response.isSuccessful cho lỗi HTTP, và có thể tạo phản hồi tùy chỉnh hoặc ném ngoại lệ có kiểu dựa trên loại lỗi.

### #387. Apollo Client cho Android là gì?
**Mức độ:** `Mid-level`

Apollo Client là một thư viện GraphQL toàn diện cho Android. Nó tạo ra mã Kotlin type-safe từ schema GraphQL, xử lý queries, mutations, subscriptions, cache được chuẩn hóa và tích hợp với coroutines.

### #388. Làm thế nào để cấu hình Apollo Client trong một dự án Android?
**Mức độ:** `Mid-level`

Thêm plugin Gradle apollo3, cấu hình schema GraphQL (.graphqls), đặt queries/mutations vào src/main/graphql/, sau đó tạo mã với ./gradlew generateApolloSources. Sau đó tạo instance ApolloClient với serverUrl.

### #389. Làm thế nào để thực thi một GraphQL query với Apollo Client?
**Mức độ:** `Mid-level`

Gọi apolloClient.query(MyQuery()).execute() trả về một ApolloResponse. Bạn có thể dùng coroutines với execute() hoặc Flow với watch(). Phản hồi chứa data (kết quả) và errors (lỗi GraphQL).

### #390. Làm thế nào để thực thi một GraphQL mutation với Apollo Client?
**Mức độ:** `Mid-level`

Dùng apolloClient.mutation(MyMutation(params)).execute(). Mutations tương tự như queries nhưng sửa đổi dữ liệu phía máy chủ. Bạn có thể truyền biến qua constructor của mutation được tạo.

### #391. GraphQL subscription là gì và cách sử dụng với Apollo như thế nào?
**Mức độ:** `Mid-level`

GraphQL subscription cho phép nhận cập nhật theo thời gian thực từ máy chủ qua WebSocket. Với Apollo, bạn dùng apolloClient.subscription(MySubscription()).toFlow(), trả về một Flow của ApolloResponse được thu thập bằng coroutines.

### #392. Apollo Client xử lý bộ đệm dữ liệu như thế nào?
**Mức độ:** `Mid-level`

Apollo Client sử dụng cache được chuẩn hóa theo mặc định, lưu trữ dữ liệu dựa trên ID duy nhất của chúng. Bạn có thể tùy chỉnh hành vi này bằng chính sách CacheKey, kiểm soát hành vi mạng bằng fetchPolicy (CACHE_FIRST, NETWORK_ONLY, v.v.), hoặc trực tiếp thao tác cache qua apolloClient.apolloStore.
