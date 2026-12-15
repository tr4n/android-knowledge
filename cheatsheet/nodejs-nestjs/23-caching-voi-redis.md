# 23. Caching với Redis

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#469** (`Mid-level`) — Redis là gì trong bối cảnh caching?
- **#470** (`Mid-level`) — Nên cài đặt package npm nào để tích hợp Redis vào NestJS?
- **#471** (`Mid-level`) — Sử dụng phương thức nào để cấu hình CacheModule với Redis một cách toàn cục?
- **#472** (`Mid-level`) — TTL (Time To Live) là gì trong bối cảnh cache Redis?
- **#473** (`Mid-level`) — Mục đích của decorator @UseInterceptors(CacheInterceptor) trong NestJS là gì?
- **#474** (`Mid-level`) — Mẫu Cache-Aside là gì trong bối cảnh Redis?
- **#475** (`Mid-level`) — Sự khác biệt giữa Write-Through và Cache-Aside là gì?
- **#476** (`Mid-level`) — Sử dụng chiến lược vô hiệu hóa cache nào sau khi cập nhật cơ sở dữ liệu?
- **#477** (`Mid-level`) — Làm thế nào để inject cache manager thủ công vào một service NestJS?
- **#478** (`Mid-level`) — Làm thế nào để lưu một giá trị vào Redis với TTL tùy chỉnh qua cache.set()?
- **#479** (`Mid-level`) — Lợi thế chính của việc sử dụng Redis làm cache phân tán là gì?
- **#480** (`Mid-level`) — Cache stampede là gì và làm thế nào để tránh nó với Redis?
- **#481** (`Mid-level`) — Phương thức cache.reset() làm gì trong NestJS?
- **#482** (`Mid-level`) — Redis lưu trữ các đối tượng JavaScript phức tạp qua cache.set() như thế nào?
- **#483** (`Mid-level`) — Nên áp dụng chiến lược đặt tên khóa Redis nào trong một REST API?
- **#484** (`Mid-level`) — Cache hit ratio là gì và làm thế nào để tối ưu nó?
- **#485** (`Mid-level`) — Khi nào sử dụng Redis Cluster thay vì một instance Redis đơn?
- **#486** (`Mid-level`) — Cache warming là gì và khi nào sử dụng nó?
- **#487** (`Mid-level`) — Sử dụng cấu trúc dữ liệu Redis nào để cache một danh sách các mục được phân trang?
- **#488** (`Mid-level`) — Nên giám sát các metric Redis nào trong môi trường production?

---

## Câu hỏi & Câu trả lời nhanh

### #469. Redis là gì trong bối cảnh caching?
**Mức độ:** `Mid-level`

Redis (Remote Dictionary Server) là một cơ sở dữ liệu NoSQL key-value lưu trong bộ nhớ (in-memory), chủ yếu được dùng làm cache phân tán. Khác với các cơ sở dữ liệu truyền thống dựa trên đĩa, Redis lưu trữ dữ liệu trong RAM, mang lại thời gian phản hồi ở mức mili giây. Nó hỗ trợ các cấu trúc dữ liệu nâng cao như strings, hashes, lists, sets và sorted sets, giúp nó rất linh hoạt cho nhiều mẫu caching khác nhau.

### #470. Nên cài đặt package npm nào để tích hợp Redis vào NestJS?
**Mức độ:** `Mid-level`

Để tích hợp Redis vào NestJS, bạn cần cài đặt @nestjs/cache-manager và cache-manager-redis-store (hoặc cache-manager-redis-yet cho các phiên bản gần đây). Package @nestjs/cache-manager cung cấp CacheModule chính thức tích hợp với hệ thống dependency injection của NestJS. Package cache-manager-redis-store cho phép sử dụng Redis làm backend cache thay vì cache in-memory mặc định.

### #471. Sử dụng phương thức nào để cấu hình CacheModule với Redis một cách toàn cục?
**Mức độ:** `Mid-level`

Phương thức CacheModule.register() cấu hình cache cục bộ cho một module, trong khi CacheModule.registerAsync() với isGlobal: true làm cho nó khả dụng toàn cục trong toàn bộ ứng dụng. Cách tiếp cận async cho phép inject ConfigService để lấy động URL Redis từ các biến môi trường. Sử dụng isGlobal tránh việc phải import lại CacheModule trong mọi module của ứng dụng.

### #472. TTL (Time To Live) là gì trong bối cảnh cache Redis?
**Mức độ:** `Mid-level`

TTL là thời gian tồn tại của một mục cache trước khi nó tự động hết hạn. Trong Redis, TTL được biểu thị bằng mili giây hoặc giây và ngăn dữ liệu cũ tồn tại vô thời hạn trong cache. Ví dụ, TTL 3600 giây cho dữ liệu người dùng nghĩa là nó sẽ tự động bị xóa sau 1 giờ. Việc chọn TTL phù hợp phụ thuộc vào tần suất cập nhật dữ liệu và mức độ chấp nhận dữ liệu cũ (staleness).

### #473. Mục đích của decorator @UseInterceptors(CacheInterceptor) trong NestJS là gì?
**Mức độ:** `Mid-level`

Decorator @UseInterceptors(CacheInterceptor) tự động bật caching HTTP cho một route hoặc controller. NestJS chặn request, tạo một khóa cache dựa trên URL, kiểm tra xem kết quả có tồn tại trong cache hay không, và trả về trực tiếp mà không thực thi logic nghiệp vụ nếu tìm thấy. Điều này tránh việc viết lại thủ công logic get/set cho từng endpoint. Nó có thể được áp dụng ở cấp controller để cache tất cả các route của nó hoặc ở cấp một phương thức cụ thể.

### #474. Mẫu Cache-Aside là gì trong bối cảnh Redis?
**Mức độ:** `Mid-level`

Mẫu Cache-Aside (hay Lazy Loading) bao gồm việc kiểm tra cache trước, sau đó tải từ cơ sở dữ liệu nếu không có, và cuối cùng lưu kết quả vào cache. Ứng dụng tự xử lý logic caching với ba bước: GET từ cache, nếu miss thì truy vấn DB + SET vào cache. Mẫu này cung cấp toàn quyền kiểm soát caching và tránh lưu trữ dữ liệu không cần thiết, nhưng đòi hỏi nhiều code hơn so với CacheInterceptor tự động.

### #475. Sự khác biệt giữa Write-Through và Cache-Aside là gì?
**Mức độ:** `Mid-level`

Trong Cache-Aside, ứng dụng tự xử lý caching khi đọc (kiểm tra cache rồi DB nếu miss). Trong Write-Through, mỗi lần ghi vào cơ sở dữ liệu được lan truyền ngay lập tức tới cache một cách đồng bộ. Write-Through đảm bảo cache luôn được cập nhật sau khi ghi, nhưng thêm độ trễ vào các thao tác ghi. Cache-Aside được ưa chuộng cho các workload đọc nhiều (read-heavy), Write-Through cho dữ liệu quan trọng đòi hỏi tính nhất quán mạnh.

### #476. Sử dụng chiến lược vô hiệu hóa cache nào sau khi cập nhật cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Sau khi cập nhật cơ sở dữ liệu, có ba chiến lược vô hiệu hóa chính: DELETE (xóa khóa cache để buộc tải lại), UPDATE (cập nhật trực tiếp giá trị cache), hoặc TTL ngắn (để nó hết hạn tự nhiên). Chiến lược DELETE đơn giản nhất và tránh được sự không nhất quán, nhưng tạo ra một cache miss ở lần đọc tiếp theo. UPDATE hiệu năng cao hơn nhưng đòi hỏi duy trì logic chuyển đổi dữ liệu. Lựa chọn phụ thuộc vào mức độ nhất quán cần thiết và tần suất đọc so với ghi.

### #477. Làm thế nào để inject cache manager thủ công vào một service NestJS?
**Mức độ:** `Mid-level`

Để inject cache manager, hãy sử dụng decorator @Inject(CACHE_MANAGER) trong constructor của service. CACHE_MANAGER là một injection token được cung cấp bởi @nestjs/cache-manager, cho phép truy cập các phương thức get(), set(), del() và reset(). Việc inject thủ công này hữu ích để triển khai các mẫu cache tùy chỉnh thay vì sử dụng CacheInterceptor tự động. Bạn cần import Cache từ cache-manager để định kiểu.

### #478. Làm thế nào để lưu một giá trị vào Redis với TTL tùy chỉnh qua cache.set()?
**Mức độ:** `Mid-level`

Phương thức cache.set() nhận ba tham số: khóa (string), giá trị (any, sẽ được serialize thành JSON), và một TTL tùy chọn tính bằng mili giây. Ví dụ cache.set('user:123', userData, 3600000) lưu trữ dữ liệu người dùng với TTL 1 giờ. Nếu không chỉ định TTL, TTL mặc định được cấu hình trong CacheModule.register() sẽ được sử dụng. TTL tùy chỉnh cho phép điều chỉnh thời lượng cache dựa trên mức độ quan trọng của dữ liệu.

### #479. Lợi thế chính của việc sử dụng Redis làm cache phân tán là gì?
**Mức độ:** `Mid-level`

Lợi thế chính của một cache phân tán như Redis là việc chia sẻ cache giữa nhiều instance ứng dụng. Khác với cache in-memory cục bộ, nơi mỗi instance Node.js có cache cô lập riêng, Redis tập trung hóa cache và làm cho nó có thể truy cập được từ tất cả các instance. Điều này tránh được cache miss sau khi cân bằng tải sang một instance khác và đảm bảo tính nhất quán dữ liệu trong môi trường nhiều máy chủ hoặc microservices.

### #480. Cache stampede là gì và làm thế nào để tránh nó với Redis?
**Mức độ:** `Mid-level`

Cache stampede (hay thundering herd) xảy ra khi một khóa cache phổ biến hết hạn và nhiều request đồng thời cố gắng tính toán lại nó cùng lúc, gây quá tải cơ sở dữ liệu. Để tránh điều này, có thể sử dụng lock phân tán với Redis (lệnh SET NX), triển khai stale-while-revalidate (phục vụ giá trị cũ trong khi tải lại), hoặc phân tán thời điểm hết hạn bằng TTL ngẫu nhiên. Lock đảm bảo chỉ một instance tính toán lại giá trị trong khi các instance khác chờ.

### #481. Phương thức cache.reset() làm gì trong NestJS?
**Mức độ:** `Mid-level`

Phương thức cache.reset() xóa hoàn toàn cache Redis, loại bỏ tất cả các khóa đã lưu. Nó tương đương với lệnh FLUSHDB của Redis. Phương thức này hữu ích để vô hiệu hóa toàn bộ cache sau khi triển khai hoặc thay đổi dữ liệu lớn, nhưng nên được sử dụng cẩn thận vì nó tạo ra cold cache và có thể gây quá tải cơ sở dữ liệu nếu ứng dụng có lưu lượng cao. Nên dùng cache.del() để vô hiệu hóa các khóa cụ thể.

### #482. Redis lưu trữ các đối tượng JavaScript phức tạp qua cache.set() như thế nào?
**Mức độ:** `Mid-level`

Redis lưu trữ tất cả các giá trị dưới dạng string. Khi truyền một đối tượng JavaScript phức tạp cho cache.set(), NestJS tự động serialize nó thành JSON bằng JSON.stringify() trước khi lưu. Khi đọc bằng cache.get(), chuỗi JSON được tự động deserialize bằng JSON.parse() để khôi phục đối tượng ban đầu. Quá trình serialize tự động này đơn giản hóa code nhưng không hỗ trợ các hàm, instance của class có phương thức, hoặc tham chiếu vòng.

### #483. Nên áp dụng chiến lược đặt tên khóa Redis nào trong một REST API?
**Mức độ:** `Mid-level`

Áp dụng quy ước đặt tên phân cấp với dấu phân cách : như 'resource:id:field', ví dụ 'user:123:profile'. Điều này tạo điều kiện cho việc vô hiệu hóa theo mẫu (KEYS user:123:*), cải thiện khả năng đọc và tránh xung đột khóa. Bao gồm phiên bản API trong khóa (v1:user:123) cho phép vô hiệu hóa cache trong quá trình migration schema. Tránh các khóa quá dài vì Redis lưu chúng trong bộ nhớ. Nên dùng tiền tố ngắn gọn và nhất quán.

### #484. Cache hit ratio là gì và làm thế nào để tối ưu nó?
**Mức độ:** `Mid-level`

Cache hit ratio là tỷ lệ phần trăm các request được phục vụ từ cache (hits) so với tổng số request (hits + misses). Tỷ lệ 80% nghĩa là 80% request được phục vụ từ Redis. Để tối ưu nó, hãy xác định dữ liệu được đọc thường xuyên bằng giám sát (monitoring), tăng TTL cho dữ liệu ổn định, triển khai cache warming (điền sẵn) cho dữ liệu quan trọng, và tránh cache dữ liệu quá chi tiết hoặc hiếm khi được truy cập.

### #485. Khi nào sử dụng Redis Cluster thay vì một instance Redis đơn?
**Mức độ:** `Mid-level`

Redis Cluster cần thiết khi dữ liệu vượt quá dung lượng bộ nhớ của một instance đơn (thường > 50-100 GB), hoặc để đảm bảo tính sẵn sàng cao và khả năng chịu lỗi. Cluster tự động phân phối các khóa trên nhiều node thông qua sharding và sao chép dữ liệu để chịu lỗi. Tuy nhiên, nó làm tăng độ phức tạp vận hành và có những hạn chế (không hỗ trợ giao dịch nhiều khóa xuyên slot). Đối với nhu cầu đơn giản < 10 GB, một instance đơn với sao chép master-slave là đủ.

### #486. Cache warming là gì và khi nào sử dụng nó?
**Mức độ:** `Mid-level`

Cache warming bao gồm việc điền sẵn cache với dữ liệu quan trọng trước khi nhận lưu lượng người dùng, thường là khi khởi động ứng dụng hoặc sau khi triển khai. Điều này tránh được cold start, nơi các request đầu tiên đều gặp cache miss và gây quá tải cơ sở dữ liệu. Sử dụng cache warming cho dữ liệu được truy cập thường xuyên và ít thay đổi như cấu hình, danh sách tham chiếu, hoặc top users. Triển khai thông qua một job khởi động tải dữ liệu từ DB và chèn vào Redis.

### #487. Sử dụng cấu trúc dữ liệu Redis nào để cache một danh sách các mục được phân trang?
**Mức độ:** `Mid-level`

Đối với danh sách phân trang, hãy dùng Redis List hoặc Sorted Set tùy nhu cầu. List cho phép LPUSH/RPUSH để thêm phần tử và LRANGE để lấy một trang (ví dụ: LRANGE mylist 0 9 cho 10 phần tử đầu). Sorted Set (ZADD/ZRANGE) được ưu tiên nếu các phần tử cần được sắp xếp theo một điểm số (ví dụ: timestamp, popularity). Đối với danh sách bất biến, lưu trực tiếp toàn bộ trang dưới dạng JSON với khóa như 'products:page:1'. Lựa chọn phụ thuộc vào tần suất cập nhật danh sách.

### #488. Nên giám sát các metric Redis nào trong môi trường production?
**Mức độ:** `Mid-level`

Giám sát hit ratio (keyspace_hits / keyspace_misses) để đo hiệu quả của cache, bộ nhớ đã dùng (used_memory) so với giới hạn (maxmemory) để phát hiện rủi ro bão hòa, số khóa đã hết hạn (expired_keys) để xác thực TTL, latency của lệnh để xác định nút thắt cổ chai, và số kết nối đang hoạt động (connected_clients). Sử dụng lệnh INFO của Redis hoặc các công cụ như RedisInsight, Prometheus + Grafana để trực quan hóa các metric này. Hit ratio < 70% hoặc latency > 10ms cho thấy có vấn đề.
