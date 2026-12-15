# 24. Spring WebFlux (Reactive)

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#531** (`Mid-level`) — Nguyên tắc cơ bản của lập trình phản ứng là gì?
- **#532** (`Mid-level`) — Sự khác biệt chính giữa Mono và Flux trong Project Reactor là gì?
- **#533** (`Mid-level`) — Điều gì xảy ra khi một phương thức service xây dựng một pipeline Flux nhưng không có gì subscribe vào nó?
- **#534** (`Mid-level`) — Nên thực hiện lời gọi đến một thư viện chặn bên trong một handler WebFlux như thế nào?
- **#535** (`Mid-level`) — Sự khác biệt cơ bản giữa Spring WebFlux và Spring MVC là gì?
- **#536** (`Mid-level`) — Lợi ích chính của WebFlux đối với các thao tác I/O cường độ cao là gì?
- **#537** (`Mid-level`) — Vai trò của Project Reactor trong Spring WebFlux là gì?
- **#538** (`Mid-level`) — Đặc tả Reactive Streams là gì?
- **#539** (`Mid-level`) — Toán tử map() được dùng để làm gì trong một luồng phản ứng?
- **#540** (`Mid-level`) — Sự khác biệt giữa map() và flatMap() là gì?
- **#541** (`Mid-level`) — Làm thế nào để trả về lỗi 404 khi một Mono của findById hoàn thành mà không có giá trị?
- **#542** (`Mid-level`) — Làm thế nào để tạo một Mono rỗng?
- **#543** (`Mid-level`) — Làm thế nào để chạy đồng thời hai Mono độc lập và kết hợp các kết quả của chúng?
- **#544** (`Mid-level`) — Sự khác biệt giữa merge() và concat() khi kết hợp Flux là gì?
- **#545** (`Mid-level`) — Backpressure trong lập trình phản ứng là gì?
- **#546** (`Mid-level`) — Rủi ro chính của onBackpressureBuffer() không giới hạn kích thước trên một nguồn nhanh và vô hạn là gì?
- **#547** (`Mid-level`) — Một ứng dụng WebFlux nên dùng HTTP client nào cho các lời gọi ra bên ngoài?
- **#548** (`Mid-level`) — Sự khác biệt giữa Router Functions và annotation @RestController trong WebFlux là gì?
- **#549** (`Mid-level`) — Sự khác biệt giữa subscribeOn() và publishOn() là gì?
- **#550** (`Mid-level`) — Làm thế nào để xử lý lỗi trong một luồng phản ứng bằng một giá trị mặc định?
- **#551** (`Mid-level`) — Làm thế nào để tự động thử lại một thao tác khi gặp lỗi?
- **#552** (`Mid-level`) — Làm thế nào để kiểm thử một endpoint phản ứng trong Spring WebFlux?
- **#553** (`Mid-level`) — Sự khác biệt giữa R2DBC và JPA/Hibernate là gì?
- **#554** (`Mid-level`) — Trong trường hợp nào nên tránh Spring WebFlux và ưu tiên Spring MVC?
- **#555** (`Mid-level`) — Sự khác biệt giữa Cold Publisher và Hot Publisher là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #531. Nguyên tắc cơ bản của lập trình phản ứng là gì?
**Mức độ:** `Mid-level`

Lập trình phản ứng dựa trên các luồng dữ liệu bất đồng bộ và lan truyền thay đổi tự động. Khác với lập trình mệnh lệnh nơi dữ liệu được yêu cầu chủ động (pull), lập trình phản ứng đẩy dữ liệu đến các subscriber (push). Điều này cho phép xây dựng các ứng dụng non-blocking có khả năng chống chịu trước thay đổi tải.

### #532. Sự khác biệt chính giữa Mono và Flux trong Project Reactor là gì?
**Mức độ:** `Mid-level`

Mono là một publisher phản ứng phát ra 0 hoặc 1 phần tử, lý tưởng cho các thao tác trả về một giá trị duy nhất (như findById). Flux phát ra từ 0 đến N phần tử, phù hợp với collection và stream (như findAll). Sự phân biệt này tối ưu hóa hiệu năng và ngữ nghĩa của mã bằng cách thể hiện rõ kỳ vọng về số lượng phần tử.

### #533. Điều gì xảy ra khi một phương thức service xây dựng một pipeline Flux nhưng không có gì subscribe vào nó?
**Mức độ:** `Mid-level`

Các toán tử Reactor chỉ lắp ráp một bản mô tả của pipeline. Công việc chỉ bắt đầu khi subscribe được gọi, bởi mã của người dùng hoặc bởi WebFlux khi một controller trả về publisher. Một Mono hoặc Flux được xây dựng rồi bị bỏ qua, chẳng hạn một lời gọi save mà kết quả bị bỏ đi, sẽ không bao giờ thực thi, và đây là một lỗi phổ biến.

### #534. Nên thực hiện lời gọi đến một thư viện chặn bên trong một handler WebFlux như thế nào?
**Mức độ:** `Mid-level`

Mono.fromCallable trì hoãn lời gọi chặn cho đến khi có subscribe, và subscribeOn(Schedulers.boundedElastic()) chuyển nó sang một scheduler được xây dựng cho các tác vụ chặn. Mono.just sẽ chạy lời gọi ngay lập tức trên thread của bên gọi, còn scheduler parallel là một pool nhỏ cố định dành cho công việc non-blocking nhanh, nên chặn nó sẽ làm đình trệ các pipeline khác.

### #535. Sự khác biệt cơ bản giữa Spring WebFlux và Spring MVC là gì?
**Mức độ:** `Mid-level`

Spring WebFlux dựa trên mô hình phản ứng non-blocking sử dụng Reactor, phù hợp với các ứng dụng có nhiều thao tác I/O đồng thời. Spring MVC sử dụng mô hình chặn đồng bộ với một thread cho mỗi request. WebFlux vượt trội với các API có nhiều lời gọi bên ngoài, trong khi MVC đơn giản hơn cho các ứng dụng CRUD cổ điển với độ trễ I/O thấp.

### #536. Lợi ích chính của WebFlux đối với các thao tác I/O cường độ cao là gì?
**Mức độ:** `Mid-level`

WebFlux giải phóng các thread trong các thao tác I/O thay vì chặn chúng, cho phép xử lý nhiều request đồng thời hơn với ít thread hơn. Trong khi một request chờ phản hồi từ cơ sở dữ liệu hoặc API bên ngoài, thread có thể xử lý các request khác. Điều này cải thiện hiệu quả sử dụng tài nguyên cho các ứng dụng có nhiều lệnh gọi bên ngoài hoặc kết nối dài.

### #537. Vai trò của Project Reactor trong Spring WebFlux là gì?
**Mức độ:** `Mid-level`

Project Reactor là thư viện lập trình phản ứng cung cấp các kiểu Mono và Flux, cùng với các toán tử để thao tác trên luồng dữ liệu bất đồng bộ. Đây là phần triển khai đặc tả Reactive Streams được Spring WebFlux sử dụng. Reactor xử lý backpressure, lập lịch và cung cấp một API mạch lạc để kết hợp các pipeline phản ứng.

### #538. Đặc tả Reactive Streams là gì?
**Mức độ:** `Mid-level`

Reactive Streams là một đặc tả chuẩn hóa lập trình phản ứng bất đồng bộ với backpressure. Nó định nghĩa các interface Publisher, Subscriber, Subscription và Processor cho việc xử lý luồng non-blocking với quản lý áp lực. Spring WebFlux và Project Reactor triển khai đặc tả này, đảm bảo khả năng tương tác với các thư viện phản ứng khác như RxJava hoặc Akka Streams.

### #539. Toán tử map() được dùng để làm gì trong một luồng phản ứng?
**Mức độ:** `Mid-level`

Toán tử map biến đổi từng phần tử được phát ra bởi Mono hoặc Flux bằng cách áp dụng một hàm biến đổi đồng bộ. Ví dụ, biến đổi một User thành UserDTO, chuyển một String thành chữ hoa, hoặc trích xuất một trường từ một đối tượng. Phép biến đổi là 1-đối-1 và không thể trả về một publisher. Đối với các phép biến đổi bất đồng bộ, hãy dùng flatMap thay thế.

### #540. Sự khác biệt giữa map() và flatMap() là gì?
**Mức độ:** `Mid-level`

map áp dụng một phép biến đổi đồng bộ trả về một giá trị trực tiếp, trong khi flatMap áp dụng một phép biến đổi bất đồng bộ trả về một Publisher (Mono hoặc Flux) sau đó được làm phẳng. Dùng flatMap cho các thao tác I/O như lệnh gọi HTTP, truy vấn cơ sở dữ liệu, hoặc bất kỳ phép biến đổi nào trả về Mono hoặc Flux. map dành cho các phép biến đổi đơn giản và nhanh.

### #541. Làm thế nào để trả về lỗi 404 khi một Mono của findById hoàn thành mà không có giá trị?
**Mức độ:** `Mid-level`

Một Mono rỗng không phải là lỗi, nên các toán tử xử lý lỗi như onErrorResume hoặc onErrorReturn không bao giờ được kích hoạt. switchIfEmpty chỉ subscribe vào một publisher thay thế khi nguồn hoàn thành mà không có giá trị, và truyền Mono.error vào đó sẽ biến sự vắng mặt thành một exception mà handler có thể ánh xạ sang 404.

### #542. Làm thế nào để tạo một Mono rỗng?
**Mức độ:** `Mid-level`

Mono.empty() tạo ra một Mono hoàn thành ngay lập tức mà không phát ra giá trị. Hữu ích để biểu diễn việc không có kết quả trong bối cảnh phản ứng, như một findById không tìm thấy gì. Điều này khác với Mono.just(null), vốn không được khuyến khích vì nó phát ra null một cách rõ ràng. Mono.empty() là cách quy ước để biểu diễn sự vắng mặt của giá trị trong lập trình phản ứng.

### #543. Làm thế nào để chạy đồng thời hai Mono độc lập và kết hợp các kết quả của chúng?
**Mức độ:** `Mid-level`

Mono.zip subscribe vào tất cả các nguồn cùng lúc và phát ra một tuple, hoặc áp dụng một hàm kết hợp, khi mọi nguồn đều đã phát. flatMap sẽ chờ kết quả đầu tiên rồi mới subscribe vào Mono thứ hai. Nếu bất kỳ nguồn nào gặp lỗi, zip sẽ lỗi; nếu một nguồn hoàn thành rỗng, zip hoàn thành rỗng mà không có giá trị.

### #544. Sự khác biệt giữa merge() và concat() khi kết hợp Flux là gì?
**Mức độ:** `Mid-level`

merge kết hợp nhiều Flux bằng cách phát các phần tử ngay khi chúng đến, không đảm bảo thứ tự. concat nối các Flux một cách tuần tự, chờ Flux đầu tiên hoàn tất trước khi subscribe vào Flux tiếp theo, giữ nguyên thứ tự. Dùng merge cho xử lý song song (ví dụ: các request API đồng thời) và concat cho thứ tự nghiêm ngặt (ví dụ: log theo trình tự thời gian).

### #545. Backpressure trong lập trình phản ứng là gì?
**Mức độ:** `Mid-level`

Backpressure là cơ chế cho phép bên tiêu thụ báo hiệu cho bên sản xuất rằng nó không thể xử lý dữ liệu nhanh như tốc độ dữ liệu được tạo ra. Điều này ngăn chặn tích tụ bộ nhớ và OutOfMemoryError. Reactor xử lý backpressure tự động thông qua đặc tả Reactive Streams, cho phép subscriber yêu cầu một số lượng phần tử chính xác bằng request(n).

### #546. Rủi ro chính của onBackpressureBuffer() không giới hạn kích thước trên một nguồn nhanh và vô hạn là gì?
**Mức độ:** `Mid-level`

onBackpressureBuffer không có giới hạn dung lượng sẽ lưu mọi phần tử mà subscriber chưa yêu cầu. Với một nguồn nhanh và vô hạn, hàng đợi tiếp tục tăng cho đến khi hết bộ nhớ. Một buffer có giới hạn kèm chiến lược xử lý tràn, onBackpressureDrop hoặc onBackpressureLatest giữ bộ nhớ ổn định với cái giá là mất dữ liệu, nên lựa chọn phụ thuộc vào việc mọi phần tử có quan trọng hay không.

### #547. Một ứng dụng WebFlux nên dùng HTTP client nào cho các lời gọi ra bên ngoài?
**Mức độ:** `Mid-level`

WebClient là client non-blocking của Spring WebFlux và trả về Mono và Flux, nên các lời gọi ra bên ngoài kết hợp được với phần còn lại của pipeline. RestClient là bản kế nhiệm đồng bộ của RestTemplate, vốn đã bị deprecated từ Spring Framework 7.0; cả hai đều chặn trong khi chờ phản hồi, điều không được phép xảy ra trên một thread event loop.

### #548. Sự khác biệt giữa Router Functions và annotation @RestController trong WebFlux là gì?
**Mức độ:** `Mid-level`

Router Functions là một cách tiếp cận hàm khai báo các route thông qua RouterFunction và HandlerFunction bằng Java thuần. Annotation @RestController sử dụng cách tiếp cận khai báo cổ điển với @GetMapping, @PostMapping, v.v. Cả hai đều hoạt động trong WebFlux. Router Functions mang lại sự linh hoạt hơn cho việc kết hợp và kiểm thử, trong khi các annotation quen thuộc hơn với các nhà phát triển Spring MVC.

### #549. Sự khác biệt giữa subscribeOn() và publishOn() là gì?
**Mức độ:** `Mid-level`

subscribeOn kiểm soát Scheduler mà nguồn của luồng phát ra dữ liệu (upstream), ảnh hưởng đến toàn bộ chuỗi từ lúc tạo. publishOn thay đổi Scheduler cho các toán tử downstream kể từ điểm đó. subscribeOn chỉ có hiệu lực một lần ngay cả khi được gọi nhiều lần, trong khi publishOn có thể được gọi nhiều lần để đổi Scheduler tại các điểm khác nhau của pipeline.

### #550. Làm thế nào để xử lý lỗi trong một luồng phản ứng bằng một giá trị mặc định?
**Mức độ:** `Mid-level`

onErrorReturn cho phép trả về một giá trị mặc định tĩnh khi xảy ra lỗi. Ví dụ, trả về một User rỗng nếu findById thất bại, hoặc một danh sách rỗng nếu một API bên ngoài không khả dụng. Điều này biến lỗi thành một luồng bình thường kết thúc với giá trị fallback. Đối với logic phức tạp hơn, hãy dùng onErrorResume cho phép trả về một Publisher thay thế.

### #551. Làm thế nào để tự động thử lại một thao tác khi gặp lỗi?
**Mức độ:** `Mid-level`

Toán tử retry tự động đăng ký lại vào luồng khi gặp lỗi, cho phép xử lý các lỗi tạm thời như timeout mạng hoặc dịch vụ tạm thời không khả dụng. retry(3) thử lại tối đa 3 lần. Để kiểm soát chi tiết hơn, retryWhen cho phép định nghĩa một chiến lược tùy chỉnh với exponential backoff. Hãy cẩn thận với các thao tác không idempotent vì chúng có thể tạo ra bản sao trùng lặp.

### #552. Làm thế nào để kiểm thử một endpoint phản ứng trong Spring WebFlux?
**Mức độ:** `Mid-level`

WebTestClient là client kiểm thử cho các endpoint WebFlux: nó có thể gắn với một controller, một router function, một application context hoặc một server đang chạy, và cung cấp các assertion trôi chảy như expectStatus và expectBody. MockMvc chỉ nhắm đến stack Servlet, nên không thể điều khiển các handler WebFlux. @WebFluxTest cấu hình nó cho các bài kiểm thử lát cắt controller.

### #553. Sự khác biệt giữa R2DBC và JPA/Hibernate là gì?
**Mức độ:** `Mid-level`

R2DBC (Reactive Relational Database Connectivity) là một driver cơ sở dữ liệu phản ứng non-blocking, trả về Mono và Flux. JPA/Hibernate là một ORM chặn dựa trên JDBC. R2DBC cho phép truy cập cơ sở dữ liệu mà không chặn thread, nhất quán với WebFlux, nhưng cung cấp ít tính năng hơn JPA (không có Lazy Loading, không có L2 cache). Chỉ dùng R2DBC nếu toàn bộ ứng dụng là phản ứng.

### #554. Trong trường hợp nào nên tránh Spring WebFlux và ưu tiên Spring MVC?
**Mức độ:** `Mid-level`

Tránh WebFlux nếu ứng dụng đơn giản với ít I/O, nếu nhóm không biết lập trình phản ứng, nếu các thư viện sử dụng là chặn (JPA), hoặc nếu mức cải thiện hiệu năng không đủ để bù đắp sự phức tạp tăng thêm. Spring MVC đơn giản hơn, trưởng thành và phù hợp với hầu hết các ứng dụng CRUD cổ điển. WebFlux tỏa sáng với các ứng dụng có nhiều lời gọi bên ngoài đồng thời hoặc các kết nối lâu dài.

### #555. Sự khác biệt giữa Cold Publisher và Hot Publisher là gì?
**Mức độ:** `Mid-level`

Cold Publisher chỉ bắt đầu phát dữ liệu khi có một subscriber đăng ký, và mỗi subscriber nhận chuỗi riêng của mình từ đầu (ví dụ: request HTTP, đọc file). Hot Publisher phát dữ liệu độc lập với các subscriber, những subscriber chỉ nhận những gì được phát sau khi đăng ký (ví dụ: sự kiện UI, luồng giá cổ phiếu). Mono và Flux mặc định là cold; dùng share hoặc publish để biến chúng thành hot.
