# 17. Cache & Hiệu năng

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#345** (`Mid-level`) — Symfony sử dụng interface nào để triển khai hệ thống cache PSR-6?
- **#346** (`Mid-level`) — Cache adapter mặc định được cấu hình trong Symfony cho môi trường development là gì?
- **#347** (`Mid-level`) — Làm thế nào để tạo một cache pool tùy chỉnh trong cấu hình Symfony?
- **#348** (`Mid-level`) — Phương thức nào được dùng để lấy một giá trị từ cache với một callback tính toán nếu giá trị không tồn tại?
- **#349** (`Mid-level`) — Lợi ích chính của cache tags trong Symfony là gì?
- **#350** (`Mid-level`) — Nên dùng adapter nào cho một cache phân tán được chia sẻ giữa nhiều server PHP?
- **#351** (`Mid-level`) — Làm thế nào để cấu hình thời gian sống (TTL) mặc định của một cache pool?
- **#352** (`Mid-level`) — Header HTTP nào kiểm soát việc lưu cache bởi proxy và CDN?
- **#353** (`Mid-level`) — ESI (Edge Side Includes) là gì trong bối cảnh HTTP cache của Symfony?
- **#354** (`Mid-level`) — Làm thế nào để vô hiệu hóa một cache tag trong một service Symfony?
- **#355** (`Mid-level`) — Sử dụng attribute PHP nào để tự động cache kết quả của một method controller?
- **#356** (`Mid-level`) — Sự khác biệt giữa cache public và cache private trong các header HTTP là gì?
- **#357** (`Mid-level`) — Cache stampede protection (tham số beta) hoạt động như thế nào trong Symfony?
- **#358** (`Mid-level`) — Vai trò của header Vary trong HTTP caching là gì?
- **#359** (`Mid-level`) — Symfony HttpCache xử lý xác thực có điều kiện với ETag như thế nào?
- **#360** (`Mid-level`) — Lệnh console nào cho phép xóa tất cả cache pool của ứng dụng?
- **#361** (`Mid-level`) — Làm thế nào để cấu hình Varnish làm reverse proxy cache phía trước một ứng dụng Symfony?
- **#362** (`Mid-level`) — Nên dùng chiến lược nào để cache các fragment trang Twig động?
- **#363** (`Mid-level`) — Lợi ích của việc dùng ChainAdapter để cấu hình nhiều cấp độ cache là gì?
- **#364** (`Mid-level`) — Làm thế nào để debug các vấn đề về cache HTTP trong Symfony Profiler?

---

## Câu hỏi & Câu trả lời nhanh

### #345. Symfony sử dụng interface nào để triển khai hệ thống cache PSR-6?
**Mức độ:** `Mid-level`

Symfony triển khai chuẩn PSR-6 thông qua CacheItemPoolInterface. Interface này định nghĩa các phương thức getItem(), hasItem(), deleteItem(), save() và clear() để quản lý các cache item. Thành phần Cache của Symfony cung cấp nhiều adapter (Redis, Memcached, Filesystem, v.v.) đều triển khai interface này, đảm bảo khả năng tương tác với các thư viện PHP tương thích PSR-6 khác.

### #346. Cache adapter mặc định được cấu hình trong Symfony cho môi trường development là gì?
**Mức độ:** `Mid-level`

Trong môi trường development, Symfony mặc định sử dụng ArrayAdapter, lưu trữ cache trong bộ nhớ. Cache này không tồn tại giữa các request, điều này lý tưởng cho việc phát triển vì nó tránh được vấn đề cache cũ khi chỉnh sửa code. Trong môi trường production, nên sử dụng một adapter bền vững như Redis hoặc Memcached để đạt hiệu năng tốt hơn.

### #347. Làm thế nào để tạo một cache pool tùy chỉnh trong cấu hình Symfony?
**Mức độ:** `Mid-level`

Các cache pool tùy chỉnh được định nghĩa dưới khóa framework.cache.pools trong cấu hình. Mỗi pool có thể chỉ định adapter của nó, thời gian sống mặc định (default_lifetime), và tùy chọn tags. Ví dụ, một pool 'app.cache.products' với RedisAdapter cho phép quản lý cache sản phẩm độc lập với dữ liệu khác, giúp việc vô hiệu hóa có mục tiêu dễ dàng hơn.

### #348. Phương thức nào được dùng để lấy một giá trị từ cache với một callback tính toán nếu giá trị không tồn tại?
**Mức độ:** `Mid-level`

Phương thức get() của CacheInterface (PSR-6 đơn giản hóa của Symfony) nhận một key và một callback. Nếu giá trị không tồn tại trong cache, callback sẽ được thực thi, kết quả của nó được lưu vào cache rồi trả về. Đây là mẫu cache-aside phổ biến nhất trong Symfony. Chữ ký là get(string key, callable callback, float beta = null, array metadata = null).

### #349. Lợi ích chính của cache tags trong Symfony là gì?
**Mức độ:** `Mid-level`

Cache tags cho phép vô hiệu hóa nhiều cache item cùng lúc dựa trên một tag chung. Ví dụ, gắn tag 'user_123' cho tất cả các item liên quan đến một người dùng cho phép vô hiệu hóa tất cả cùng một lúc khi người dùng đó bị thay đổi. Điều này tránh phải duy trì một danh sách tất cả các key cần vô hiệu hóa và đơn giản hóa đáng kể việc quản lý cache trong các ứng dụng phức tạp.

### #350. Nên dùng adapter nào cho một cache phân tán được chia sẻ giữa nhiều server PHP?
**Mức độ:** `Mid-level`

RedisAdapter hoặc MemcachedAdapter là lựa chọn phù hợp cho cache phân tán. Các adapter này kết nối tới các server bên ngoài (Redis hoặc Memcached) mà mọi server PHP trong hạ tầng đều truy cập được. Khác với FilesystemAdapter hay ApcuAdapter vốn cục bộ trên từng server, Redis và Memcached cho phép chia sẻ cache giữa tất cả các instance của ứng dụng.

### #351. Làm thế nào để cấu hình thời gian sống (TTL) mặc định của một cache pool?
**Mức độ:** `Mid-level`

Thời gian sống mặc định được cấu hình thông qua tùy chọn default_lifetime trong định nghĩa của pool. Giá trị này có thể được biểu diễn bằng giây (3600) hoặc định dạng DateInterval ('PT1H' cho 1 giờ). Mỗi item sau đó có thể ghi đè giá trị này thông qua phương thức expiresAfter() hoặc expiresAt(). TTL bằng 0 nghĩa là các item không bao giờ tự động hết hạn.

### #352. Header HTTP nào kiểm soát việc lưu cache bởi proxy và CDN?
**Mức độ:** `Mid-level`

Header Cache-Control với chỉ thị s-maxage kiểm soát cụ thể việc lưu cache bởi các proxy dùng chung (reverse proxy, CDN). Khác với max-age áp dụng cho trình duyệt, s-maxage cho các cache trung gian biết phải giữ phản hồi trong bao lâu. Ví dụ, s-maxage=3600 cho phép các proxy phục vụ phản hồi đã cache trong 1 giờ.

### #353. ESI (Edge Side Includes) là gì trong bối cảnh HTTP cache của Symfony?
**Mức độ:** `Mid-level`

ESI là một đặc tả cho phép chèn các fragment trang với các chính sách cache khác nhau. Một trang có thể được cache trong 1 giờ trong khi một fragment ESI (giỏ hàng, thông báo) có thể có TTL 5 phút hoặc động. Symfony hỗ trợ ESI một cách native và có thể hoạt động với các reverse proxy tương thích như Varnish hoặc HttpCache của riêng nó.

### #354. Làm thế nào để vô hiệu hóa một cache tag trong một service Symfony?
**Mức độ:** `Mid-level`

Việc vô hiệu hóa theo tag được thực hiện qua TagAwareCacheInterface và phương thức invalidateTags() của nó. Bạn cần inject một cache pool hỗ trợ tag (được cấu hình với adapter tag-aware). Gọi invalidateTags(['product_123']) sẽ vô hiệu hóa tất cả các cache item được gắn tag 'product_123', bất kể key của chúng. Đây là phương pháp được khuyến nghị cho việc vô hiệu hóa theo nhóm.

### #355. Sử dụng attribute PHP nào để tự động cache kết quả của một method controller?
**Mức độ:** `Mid-level`

Attribute #[Cache] của Symfony cho phép cấu hình HTTP cache trực tiếp trên một method controller. Nó chấp nhận các tham số như maxage, smaxage, public, etag, lastModified. Đây là một giải pháp khai báo thay thế cho việc cấu hình header phản hồi thủ công. Ví dụ, #[Cache(maxage: 3600, public: true)] cache phản hồi trong 1 giờ trên trình duyệt.

### #356. Sự khác biệt giữa cache public và cache private trong các header HTTP là gì?
**Mức độ:** `Mid-level`

Cache public (Cache-Control: public) cho phép các cache trung gian (CDN, Varnish, proxy) lưu trữ phản hồi. Cache private (Cache-Control: private) cho biết phản hồi chứa dữ liệu riêng của người dùng và chỉ nên được cache bởi trình duyệt. Các trang có nội dung được cá nhân hóa luôn phải dùng private để tránh phục vụ dữ liệu của người dùng này cho người dùng khác.

### #357. Cache stampede protection (tham số beta) hoạt động như thế nào trong Symfony?
**Mức độ:** `Mid-level`

Tham số beta triển khai một chiến lược tính toán lại sớm theo xác suất. Thay vì chờ thời điểm hết hạn chính xác (điều này sẽ gây ra stampede nếu nhiều request đến cùng lúc), một số lệnh gọi tính toán lại giá trị ngay trước khi hết hạn. Beta càng cao, việc tính toán lại càng sớm. Điều này tránh được vấn đề dog-piling khi tất cả máy chủ tính toán lại cùng một lúc.

### #358. Vai trò của header Vary trong HTTP caching là gì?
**Mức độ:** `Mid-level`

Header Vary cho cache biết những request header nào cần được xem xét để phân biệt các phiên bản đã cache. Ví dụ, Vary: Accept-Language nghĩa là cần cache một phiên bản khác nhau cho mỗi ngôn ngữ. Vary: Accept-Encoding cho phép lưu trữ riêng các phiên bản gzip và không nén. Điều này thiết yếu cho các response thay đổi theo ngữ cảnh của request.

### #359. Symfony HttpCache xử lý xác thực có điều kiện với ETag như thế nào?
**Mức độ:** `Mid-level`

Symfony tạo ra một ETag (hash duy nhất của response) và gửi nó đến client. Trong các request tiếp theo, client gửi If-None-Match kèm ETag. Nếu nội dung không thay đổi (ETag giống nhau), máy chủ phản hồi 304 Not Modified không có body, tiết kiệm băng thông. Symfony cho phép định nghĩa ETag tùy chỉnh thông qua phương thức setEtag() của Response hoặc attribute #[Cache(etag: '...')].

### #360. Lệnh console nào cho phép xóa tất cả cache pool của ứng dụng?
**Mức độ:** `Mid-level`

Lệnh bin/console cache:pool:clear cho phép xóa các cache pool. Không có đối số, nó liệt kê các pool khả dụng. Với một tên pool (cache:pool:clear cache.app), nó xóa pool cụ thể đó. Tùy chọn --all xóa tất cả các pool đã được cấu hình. Lệnh này khác với cache:clear, vốn xóa cache nội bộ của Symfony (container, routes, v.v.).

### #361. Làm thế nào để cấu hình Varnish làm reverse proxy cache phía trước một ứng dụng Symfony?
**Mức độ:** `Mid-level`

Đối với Varnish, Symfony phải được cấu hình để tin tưởng nó thông qua trusted_proxies và trusted_headers trong framework.yaml. Bật hỗ trợ ESI với esi: enabled. VCL của Varnish phải nhận diện các header Surrogate-Capability và xử lý các tag ESI. Symfony tự động gửi các header phù hợp (Cache-Control, Surrogate-Control) mà Varnish diễn giải.

### #362. Nên dùng chiến lược nào để cache các fragment trang Twig động?
**Mức độ:** `Mid-level`

Đối với các fragment động trong Twig, việc dùng render_esi() thay cho render() tận dụng được khả năng cache ESI. Mỗi fragment được render bởi một controller riêng với các header cache của riêng nó. Reverse proxy (Symfony HttpCache hoặc Varnish) sau đó ráp lại trang cuối cùng. Ngoài ra, extension Twig cache cho phép cache các block trực tiếp trong template.

### #363. Lợi ích của việc dùng ChainAdapter để cấu hình nhiều cấp độ cache là gì?
**Mức độ:** `Mid-level`

ChainAdapter cho phép kết hợp nhiều adapter theo dạng phân tầng (cascade). Ví dụ, ApcuAdapter (nhanh nhưng cục bộ) đặt trước RedisAdapter (chậm hơn nhưng phân tán). Khi đọc, adapter đầu tiên chứa giá trị sẽ trả về giá trị đó. Khi ghi, giá trị được lưu trong tất cả các adapter. Điều này tối ưu hiệu năng bằng cách dùng cache cục bộ làm cấp đầu tiên trong khi vẫn đảm bảo tính nhất quán thông qua cache phân tán.

### #364. Làm thế nào để debug các vấn đề về cache HTTP trong Symfony Profiler?
**Mức độ:** `Mid-level`

Symfony Profiler bao gồm một panel Cache hiển thị hit/miss của các cache pool và một panel Response hiển thị các header HTTP (Cache-Control, Vary, ETag, v.v.). Trong môi trường phát triển, bật chế độ verbose của HttpCache sẽ thêm các header X-Symfony-Cache mô tả chi tiết hành vi (HIT, MISS, STORE). Thông tin này giúp xác định lý do tại sao một response không được cache như mong đợi.
