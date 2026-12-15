# 17. Quản lý trạng thái Nuxt

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#322** (`Mid-level`) — Vai trò chính của composable useState trong Nuxt là gì?
- **#323** (`Mid-level`) — Tại sao cần cung cấp một key duy nhất khi sử dụng useState?
- **#324** (`Mid-level`) — Làm thế nào để khởi tạo trạng thái đúng cách với useState?
- **#325** (`Mid-level`) — Hydration SSR là gì trong bối cảnh quản lý trạng thái Nuxt?
- **#326** (`Mid-level`) — Sự khác biệt giữa useState và ref/reactive là gì?
- **#327** (`Mid-level`) — Làm thế nào để tích hợp Pinia vào một ứng dụng Nuxt?
- **#328** (`Mid-level`) — Làm thế nào để định nghĩa một store Pinia trong Nuxt?
- **#329** (`Mid-level`) — Pinia xử lý hydration SSR trong Nuxt như thế nào?
- **#330** (`Mid-level`) — Làm thế nào để xử lý các actions bất đồng bộ trong store Pinia với Nuxt?
- **#331** (`Mid-level`) — Làm thế nào để lưu trữ bền vững state Pinia trong localStorage với Nuxt?
- **#332** (`Mid-level`) — Những giới hạn về tuần tự hóa của useState đối với hydrate SSR là gì?
- **#333** (`Mid-level`) — Pattern được khuyến nghị để tạo state toàn cục có thể tái sử dụng trong Nuxt là gì?
- **#334** (`Mid-level`) — Khi nào nên dùng Pinia thay vì useState trong Nuxt?
- **#335** (`Mid-level`) — Vai trò của composable useHydration trong Nuxt là gì?
- **#336** (`Mid-level`) — Getters hoạt động như thế nào trong một store Pinia với Nuxt?
- **#337** (`Mid-level`) — Vấn đề 'shared request state' trong SSR là gì và làm thế nào để tránh nó với useState?
- **#338** (`Mid-level`) — Vai trò của callOnce với các store Pinia trong Nuxt là gì?
- **#339** (`Mid-level`) — Store composition trong Pinia là gì và sử dụng nó như thế nào?

---

## Câu hỏi & Câu trả lời nhanh

### #322. Vai trò chính của composable useState trong Nuxt là gì?
**Mức độ:** `Mid-level`

Composable useState tạo ra một trạng thái phản ứng được chia sẻ, tương thích với SSR. Nó đảm bảo rằng trạng thái được tạo ở phía máy chủ được hydrate đúng cách ở phía máy khách, tránh sự không khớp hydration giữa kết xuất phía máy chủ và phía máy khách. Mỗi component sử dụng cùng một key sẽ truy cập cùng một trạng thái được chia sẻ.

### #323. Tại sao cần cung cấp một key duy nhất khi sử dụng useState?
**Mức độ:** `Mid-level`

Key cho phép chia sẻ trạng thái giữa nhiều component và đảm bảo tính nhất quán của SSR. Tất cả các component sử dụng cùng một key đều truy cập cùng một trạng thái phản ứng. Nếu không có key hoặc dùng key giống nhau, các trạng thái sẽ lẫn lộn và gây ra những lỗi khó debug.

### #324. Làm thế nào để khởi tạo trạng thái đúng cách với useState?
**Mức độ:** `Mid-level`

useState nhận một key và một hàm khởi tạo trả về giá trị mặc định. Hàm này chỉ thực thi một lần ở phía máy chủ, sau đó trạng thái được hydrate ở phía máy khách. Không bao giờ truyền trực tiếp một giá trị (useState('key', 0)) vì nó không hoạt động đúng cách với SSR.

### #325. Hydration SSR là gì trong bối cảnh quản lý trạng thái Nuxt?
**Mức độ:** `Mid-level`

Hydration SSR là quá trình trong đó trạng thái được tạo ở phía máy chủ được chuyển đến máy khách thông qua payload HTML, sau đó được kích hoạt lại ở phía máy khách. Điều này tránh việc tính toán lại trạng thái ban đầu và đảm bảo DOM của máy khách khớp chính xác với HTML của máy chủ. useState tự động xử lý quá trình này.

### #326. Sự khác biệt giữa useState và ref/reactive là gì?
**Mức độ:** `Mid-level`

ref và reactive tạo state cục bộ của component, được đặt lại cho mỗi instance. useState tạo state toàn cục được chia sẻ giữa tất cả các component sử dụng cùng một key, và tương thích với SSR với hydration tự động. Dùng useState cho state chia sẻ, ref/reactive cho state cục bộ.

### #327. Làm thế nào để tích hợp Pinia vào một ứng dụng Nuxt?
**Mức độ:** `Mid-level`

Cài đặt @pinia/nuxt qua npm và thêm nó vào modules trong nuxt.config.ts. Pinia sau đó được cấu hình tự động với hỗ trợ SSR, hydration tự động và auto-import các store. Các store được tạo bằng defineStore tự động khả dụng mà không cần import tường minh nhờ auto-import của Nuxt.

### #328. Làm thế nào để định nghĩa một store Pinia trong Nuxt?
**Mức độ:** `Mid-level`

Tạo một file trong stores/ với defineStore. Truyền vào một ID duy nhất và hoặc một options object (state, getters, actions) hoặc một setup function (kiểu Composition API). Store được auto-import ở mọi nơi trong ứng dụng mà không cần import tường minh nhờ các quy ước của Nuxt.

### #329. Pinia xử lý hydration SSR trong Nuxt như thế nào?
**Mức độ:** `Mid-level`

Module @pinia/nuxt tự động serialize state của tất cả các store ở phía server vào payload HTML. Ở phía client, Pinia phát hiện payload này và hydrate các store với state của server trước lần render đầu tiên. Không cần cấu hình thủ công, mọi thứ đều minh bạch.

### #330. Làm thế nào để xử lý các actions bất đồng bộ trong store Pinia với Nuxt?
**Mức độ:** `Mid-level`

Định nghĩa các actions async/await thông thường trong store. Ở phía server, dùng await với action để đảm bảo dữ liệu được tải trước khi render. Dùng callOnce hoặc các flag để tránh fetch lại ở phía client nếu dữ liệu đã có trong store đã hydrate.

### #331. Làm thế nào để lưu trữ bền vững state Pinia trong localStorage với Nuxt?
**Mức độ:** `Mid-level`

Dùng plugin pinia-plugin-persistedstate với @pinia/nuxt. Cài đặt package, thêm nó vào nuxt.config, sau đó thêm persist: true vào các store cần lưu trữ bền vững. Plugin tự động xử lý việc tuần tự hóa/giải tuần tự hóa và đồng bộ localStorage, có hỗ trợ SSR (không có localStorage ở phía server).

### #332. Những giới hạn về tuần tự hóa của useState đối với hydrate SSR là gì?
**Mức độ:** `Mid-level`

useState chỉ có thể tuần tự hóa các kiểu JSON-safe (string, number, boolean, array, object). Các kiểu không thể tuần tự hóa như classes, hàm, symbols, Date, Map, Set gây ra lỗi hydrate. Hãy dùng các cấu trúc JSON đơn giản hoặc chuyển đổi thủ công các kiểu phức tạp trước/sau khi hydrate.

### #333. Pattern được khuyến nghị để tạo state toàn cục có thể tái sử dụng trong Nuxt là gì?
**Mức độ:** `Mid-level`

Tạo một composable trong composables/ export một hàm dùng useState với một key duy nhất. Nhờ auto-imports của Nuxt, composable này có sẵn ở mọi nơi mà không cần import. Pattern này type-safe và tránh tình trạng chia sẻ state giữa các request trong SSR (shared request state).

### #334. Khi nào nên dùng Pinia thay vì useState trong Nuxt?
**Mức độ:** `Mid-level`

Dùng Pinia cho logic nghiệp vụ phức tạp với actions, computed getters và state có cấu trúc. Dùng useState cho state dùng chung đơn giản (theme, locale, flags). Pinia cung cấp devtools, plugins, tính mô-đun và tổ chức mã cho các ứng dụng phức tạp. useState nhẹ hơn cho các nhu cầu cơ bản.

### #335. Vai trò của composable useHydration trong Nuxt là gì?
**Mức độ:** `Mid-level`

useHydration đơn giản hóa việc quản lý hydration cho các thư viện bên thứ ba (vd: custom store). Nó nhận một key, một hàm getter phía server và một hàm setter phía client. Điều này cho phép hydrate các state custom mà không cần quản lý hooks và payload thủ công, đặc biệt khi tích hợp các state manager không phải Nuxt.

### #336. Getters hoạt động như thế nào trong một store Pinia với Nuxt?
**Mức độ:** `Mid-level`

Getters là các thuộc tính computed của store phụ thuộc vào state. Chúng được cache và chỉ tính toán lại khi các phụ thuộc của chúng thay đổi. Truy cập các getters khác qua this bên trong một getter. Getters được hydrate tự động với state SSR mà không cần cấu hình bổ sung.

### #337. Vấn đề 'shared request state' trong SSR là gì và làm thế nào để tránh nó với useState?
**Mức độ:** `Mid-level`

Shared request state xảy ra khi nhiều yêu cầu SSR chia sẻ cùng một state toàn cục (ví dụ: biến module). Yêu cầu A có thể thấy dữ liệu của yêu cầu B. useState tạo ra state có phạm vi theo từng yêu cầu nhờ vào context của Nuxt, qua đó tránh được vấn đề này. Không bao giờ sử dụng biến toàn cục cho state trong SSR.

### #338. Vai trò của callOnce với các store Pinia trong Nuxt là gì?
**Mức độ:** `Mid-level`

callOnce đảm bảo một hàm async chỉ thực thi một lần trong vòng đời SSR và client. Hữu ích để tránh fetch lại dữ liệu đã được tải ở phía server và hydrate. Hàm thực thi một lần ở phía server, sau đó callOnce bỏ qua nó ở phía client nếu đã được thực thi.

### #339. Store composition trong Pinia là gì và sử dụng nó như thế nào?
**Mức độ:** `Mid-level`

Store composition bao gồm việc sử dụng một store bên trong store khác để tái sử dụng logic. Trong một store, gọi store khác bằng useOtherStore() để truy cập state và actions của nó. Điều này thúc đẩy tính mô-đun và tránh trùng lặp mã. Hãy cẩn thận với các phụ thuộc vòng giữa các store.
