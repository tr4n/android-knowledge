# 15. Caching trong Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#301** (`Mid-level`) — Backend cache mặc định trong Django là gì nếu không có cấu hình nào được chỉ định?
- **#302** (`Mid-level`) — Decorator nào nên được sử dụng để cache toàn bộ phản hồi của một view trong 15 phút?
- **#303** (`Mid-level`) — Cú pháp đúng của template tag để cache một fragment template trong 5 phút là gì?
- **#304** (`Mid-level`) — Làm thế nào để lấy một giá trị từ cache với giá trị mặc định nếu khóa không tồn tại?
- **#305** (`Mid-level`) — Backend cache nào được khuyến nghị cho một ứng dụng Django ở môi trường production với nhiều instance?
- **#306** (`Mid-level`) — Làm thế nào để lưu một giá trị vào cache với thời gian hết hạn 10 phút bằng API cấp thấp?
- **#307** (`Mid-level`) — Phương thức nào nên được sử dụng để xóa một mục cụ thể khỏi cache?
- **#308** (`Mid-level`) — Làm thế nào để cấu hình nhiều cache backend trong Django (ví dụ một cho session và một cho dữ liệu)?
- **#309** (`Mid-level`) — Mục đích của decorator @vary_on_cookie là gì?
- **#310** (`Mid-level`) — Làm thế nào để xóa hoàn toàn cache Django bằng API cấp thấp?
- **#311** (`Mid-level`) — Sự khác biệt giữa cache.add() và cache.set() là gì?
- **#312** (`Mid-level`) — Làm thế nào để sử dụng cache toàn site (site-wide cache) trong Django?
- **#313** (`Mid-level`) — Làm thế nào để xử lý việc vô hiệu hóa cache khi một model bị sửa đổi trong cơ sở dữ liệu?
- **#314** (`Mid-level`) — Tham số nào được dùng trong template tag {% cache %} để thay đổi cache theo người dùng đã đăng nhập?
- **#315** (`Mid-level`) — Decorator nào nên được sử dụng để ngăn hoàn toàn việc cache một view?
- **#316** (`Mid-level`) — Làm thế nào để lấy hoặc đặt nhiều khóa cache trong một thao tác duy nhất?
- **#317** (`Mid-level`) — Làm thế nào để tăng hoặc giảm một giá trị trong cache một cách nguyên tử?
- **#318** (`Mid-level`) — Mục đích của tham số KEY_PREFIX trong cấu hình CACHES là gì?
- **#319** (`Mid-level`) — Làm thế nào để chỉ định một backend cache khác cho decorator @cache_page?
- **#320** (`Mid-level`) — Nên áp dụng chiến lược nào để xử lý dữ liệu nhạy cảm trong cache?

---

## Câu hỏi & Câu trả lời nhanh

### #301. Backend cache mặc định trong Django là gì nếu không có cấu hình nào được chỉ định?
**Mức độ:** `Mid-level`

Django mặc định sử dụng backend 'LocMemCache' (cache trong bộ nhớ cục bộ) lưu trữ dữ liệu trong bộ nhớ của tiến trình Python. Backend này đơn giản và nhanh nhưng không tồn tại qua các lần khởi động lại server và không chia sẻ dữ liệu giữa các tiến trình khác nhau. Nó phù hợp cho phát triển nhưng không được khuyến nghị cho môi trường production đa tiến trình.

### #302. Decorator nào nên được sử dụng để cache toàn bộ phản hồi của một view trong 15 phút?
**Mức độ:** `Mid-level`

Decorator cache_page từ django.views.decorators.cache cache toàn bộ phản hồi HTTP của một view. Tham số là thời gian tính bằng giây (15 phút = 900 giây). Khóa cache được tạo tự động từ URL và các tham số truy vấn. Decorator này cũng xử lý các header HTTP phù hợp cho việc cache.

### #303. Cú pháp đúng của template tag để cache một fragment template trong 5 phút là gì?
**Mức độ:** `Mid-level`

Tag {% cache %} cache một fragment template. Cú pháp là {% cache timeout cache_name %}...{% endcache %}. Tham số đầu tiên là thời gian tính bằng giây (300 cho 5 phút), tham số thứ hai là tên duy nhất để định danh fragment này. Có thể thêm các tham số bổ sung để thay đổi cache (ví dụ: user.id).

### #304. Làm thế nào để lấy một giá trị từ cache với giá trị mặc định nếu khóa không tồn tại?
**Mức độ:** `Mid-level`

Phương thức cache.get() nhận hai tham số: khóa và một giá trị mặc định tùy chọn. Nếu khóa không tồn tại trong cache, giá trị mặc định được trả về (hoặc None nếu không chỉ định). Cách tiếp cận này gọn gàng hơn việc kiểm tra None thủ công và cho phép viết mã dễ đọc, súc tích hơn.

### #305. Backend cache nào được khuyến nghị cho một ứng dụng Django ở môi trường production với nhiều instance?
**Mức độ:** `Mid-level`

Redis là lựa chọn được khuyến nghị cho production đa instance vì nó cung cấp cache phân tán, tùy chọn tồn tại lâu dài, với hiệu năng cao. Khác với LocMemCache vốn bị cô lập theo từng tiến trình, Redis cho phép tất cả các instance ứng dụng chia sẻ cùng một cache. Django 4.0+ bao gồm backend Redis gốc (django.core.cache.backends.redis.RedisCache).

### #306. Làm thế nào để lưu một giá trị vào cache với thời gian hết hạn 10 phút bằng API cấp thấp?
**Mức độ:** `Mid-level`

Phương thức cache.set() nhận ba tham số: khóa, giá trị và timeout tính bằng giây. Với 10 phút, dùng 600 giây. Nếu không chỉ định timeout, giá trị mặc định từ cấu hình CACHES được sử dụng. Bạn cũng có thể truyền None cho cache không hết hạn hoặc 0 để không cache.

### #307. Phương thức nào nên được sử dụng để xóa một mục cụ thể khỏi cache?
**Mức độ:** `Mid-level`

Phương thức cache.delete() xóa một mục cụ thể khỏi cache bằng khóa của nó. Nó trả về True nếu khóa tồn tại và đã bị xóa, ngược lại trả về False (tùy theo backend). Phương thức này rất cần thiết cho việc vô hiệu hóa cache thủ công, ví dụ sau khi sửa đổi dữ liệu trong cơ sở dữ liệu.

### #308. Làm thế nào để cấu hình nhiều cache backend trong Django (ví dụ một cho session và một cho dữ liệu)?
**Mức độ:** `Mid-level`

Trong settings.py, CACHES là một dictionary trong đó mỗi khóa đại diện cho một alias cache. 'default' là alias được dùng mặc định. Bạn có thể định nghĩa bao nhiêu alias tùy ý với các backend khác nhau. Để dùng một alias cụ thể, sử dụng django.core.cache.caches['alias'] hoặc tham số cache= trong các decorator.

### #309. Mục đích của decorator @vary_on_cookie là gì?
**Mức độ:** `Mid-level`

Decorator @vary_on_cookie thêm header Vary: Cookie vào phản hồi HTTP, cho biết nội dung có thể thay đổi dựa trên cookie. Điều này cho phép cache các phiên bản khác nhau của trang cho các người dùng khác nhau (đã xác thực vs ẩn danh, tùy chọn...). Nếu không có decorator này, tất cả người dùng có thể nhận cùng một phiên bản đã cache.

### #310. Làm thế nào để xóa hoàn toàn cache Django bằng API cấp thấp?
**Mức độ:** `Mid-level`

Phương thức cache.clear() xóa tất cả các mục khỏi cache mặc định. Cảnh báo: tùy theo backend, thao tác này có thể tốn kém hoặc ảnh hưởng đến các ứng dụng khác cùng chia sẻ cache. Với các backend chia sẻ như Redis, nên sử dụng tiền tố khóa (KEY_PREFIX) để cô lập cache của các ứng dụng khác nhau.

### #311. Sự khác biệt giữa cache.add() và cache.set() là gì?
**Mức độ:** `Mid-level`

cache.add() chỉ lưu giá trị nếu khóa chưa tồn tại và trả về True khi thành công, False nếu khóa đã tồn tại. cache.set() luôn thay thế giá trị hiện có một cách vô điều kiện. add() hữu ích để tránh race condition, ví dụ để triển khai một khóa đơn giản hoặc đảm bảo giá trị ban đầu không bị ghi đè.

### #312. Làm thế nào để sử dụng cache toàn site (site-wide cache) trong Django?
**Mức độ:** `Mid-level`

Cache toàn site được cấu hình qua hai middleware trong MIDDLEWARE: UpdateCacheMiddleware (đầu tiên) và FetchFromCacheMiddleware (cuối cùng). Hệ thống này tự động cache tất cả các trang GET/HEAD ẩn danh. Các thiết lập CACHE_MIDDLEWARE_SECONDS, CACHE_MIDDLEWARE_KEY_PREFIX và CACHE_MIDDLEWARE_ALIAS cho phép tùy chỉnh hành vi.

### #313. Làm thế nào để xử lý việc vô hiệu hóa cache khi một model bị sửa đổi trong cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Một cách tiếp cận phổ biến là sử dụng các signal của Django (post_save, post_delete) để tự động vô hiệu hóa cache. Trong signal handler, dùng cache.delete() với khóa phù hợp. Các chiến lược khác bao gồm versioning khóa, timeout ngắn, hoặc các công cụ như django-cacheops giúp tự động hóa quá trình này.

### #314. Tham số nào được dùng trong template tag {% cache %} để thay đổi cache theo người dùng đã đăng nhập?
**Mức độ:** `Mid-level`

Template tag {% cache %} chấp nhận các tham số bổ sung sau tên, được dùng để tạo khóa cache duy nhất. Bằng cách truyền request.user.id hoặc user.id, mỗi người dùng sẽ có phiên bản cache riêng của fragment. Điều này cho phép cá nhân hóa nội dung trong khi vẫn tận dụng cache.

### #315. Decorator nào nên được sử dụng để ngăn hoàn toàn việc cache một view?
**Mức độ:** `Mid-level`

Decorator @never_cache từ django.views.decorators.cache thêm các header HTTP phù hợp để ngăn mọi việc cache (trình duyệt, proxy, CDN). Nó đặt Cache-Control với no-cache, no-store, must-revalidate và Expires ở quá khứ. Hữu ích cho các trang nhạy cảm hoặc động như dashboard.

### #316. Làm thế nào để lấy hoặc đặt nhiều khóa cache trong một thao tác duy nhất?
**Mức độ:** `Mid-level`

Các phương thức cache.get_many() và cache.set_many() cho phép thao tác trên nhiều khóa trong một yêu cầu duy nhất, giảm độ trễ mạng. get_many() nhận một danh sách khóa và trả về một dictionary các giá trị tìm thấy. set_many() nhận một dictionary khóa-giá trị. Các phương thức này đặc biệt hiệu quả với Redis hoặc Memcached.

### #317. Làm thế nào để tăng hoặc giảm một giá trị trong cache một cách nguyên tử?
**Mức độ:** `Mid-level`

Các phương thức cache.incr() và cache.decr() cho phép các thao tác nguyên tử trên giá trị số. incr(key, delta=1) tăng giá trị, decr(key, delta=1) giảm giá trị. Các thao tác này an toàn với luồng và nguyên tử, lý tưởng cho bộ đếm lượt xem, giới hạn tốc độ, hoặc thống kê thời gian thực.

### #318. Mục đích của tham số KEY_PREFIX trong cấu hình CACHES là gì?
**Mức độ:** `Mid-level`

KEY_PREFIX là một tiền tố được tự động thêm vào tất cả các khóa cache. Nó cô lập cache của các ứng dụng hoặc môi trường khác nhau cùng chia sẻ một backend (dev, staging, prod). Ví dụ, với KEY_PREFIX='myapp_prod_', khóa 'user_1' trở thành 'myapp_prod_user_1'. Cần thiết để tránh xung đột khóa.

### #319. Làm thế nào để chỉ định một backend cache khác cho decorator @cache_page?
**Mức độ:** `Mid-level`

Decorator @cache_page chấp nhận một tham số cache= để chỉ định alias backend cần dùng. Ví dụ, @cache_page(60, cache='special_cache') sẽ dùng backend 'special_cache' được định nghĩa trong CACHES. Không có tham số này, cache 'default' được sử dụng. Hữu ích để tách cache trang khỏi cache dữ liệu.

### #320. Nên áp dụng chiến lược nào để xử lý dữ liệu nhạy cảm trong cache?
**Mức độ:** `Mid-level`

Dữ liệu nhạy cảm không bao giờ nên được cache mà không có biện pháp phòng ngừa. Các thực hành tốt nhất bao gồm: dùng backend có mã hóa, đặt timeout ngắn, dùng KEY_PREFIX để cô lập, không bao giờ cache token xác thực, và ưu tiên cache phía server hơn phía client cho dữ liệu bí mật.
