# 22. Caching

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#435** (`Mid-level`) — Hệ thống cache trong Laravel là gì?
- **#436** (`Mid-level`) — Những cache driver nào được Laravel hỗ trợ?
- **#437** (`Mid-level`) — Làm thế nào để lưu một giá trị vào cache trong 60 giây?
- **#438** (`Mid-level`) — Làm thế nào để lấy một giá trị từ cache với giá trị mặc định?
- **#439** (`Mid-level`) — Lợi thế của Cache::remember() so với Cache::get() là gì?
- **#440** (`Mid-level`) — Làm thế nào để lưu một giá trị vào cache vĩnh viễn (không hết hạn)?
- **#441** (`Mid-level`) — Làm thế nào để xóa một khóa cụ thể khỏi cache?
- **#442** (`Mid-level`) — Cache tags trong Laravel là gì?
- **#443** (`Mid-level`) — Những cache driver nào hỗ trợ cache tags?
- **#444** (`Mid-level`) — Làm thế nào để lưu một giá trị vào cache với nhiều tag?
- **#445** (`Mid-level`) — Làm thế nào để vô hiệu hóa tất cả các mục cache liên kết với một tag cụ thể?
- **#446** (`Mid-level`) — Cấu hình driver cache mặc định trong Laravel ở đâu?
- **#447** (`Mid-level`) — Làm thế nào để sử dụng một driver cache cụ thể (không phải mặc định)?
- **#448** (`Mid-level`) — Lợi ích của việc vô hiệu hóa cache events cho một store cụ thể là gì?
- **#449** (`Mid-level`) — Khi nào nên dùng Cache::remember() cho một truy vấn Eloquent?
- **#450** (`Mid-level`) — Làm thế nào để tăng một giá trị số được lưu trong cache?
- **#451** (`Mid-level`) — Atomic locks dùng để làm gì trong hệ thống cache của Laravel?
- **#452** (`Mid-level`) — Driver 'failover' là gì và dùng nó trong bối cảnh nào?

---

## Câu hỏi & Câu trả lời nhanh

### #435. Hệ thống cache trong Laravel là gì?
**Mức độ:** `Mid-level`

Cache của Laravel cho phép lưu trữ tạm thời dữ liệu tốn kém khi tính toán để cải thiện hiệu suất ứng dụng. Laravel cung cấp một API thống nhất cho các backend cache khác nhau (Redis, Memcached, file, database, array). Caching giảm các truy vấn database lặp lại và tăng tốc thời gian phản hồi bằng cách giữ kết quả trong bộ nhớ hoặc trên đĩa.

### #436. Những cache driver nào được Laravel hỗ trợ?
**Mức độ:** `Mid-level`

Laravel hỗ trợ nhiều cache driver: file (lưu trữ trên đĩa), database (bảng riêng), Redis (in-memory nhanh), Memcached (in-memory phân tán), DynamoDB (cloud), array (trong bộ nhớ, chỉ dùng cho test) và null (không caching). Mỗi driver có các trường hợp sử dụng riêng: Redis cho hiệu suất, file cho sự đơn giản, database để tránh phụ thuộc bên ngoài, array cho việc test.

### #437. Làm thế nào để lưu một giá trị vào cache trong 60 giây?
**Mức độ:** `Mid-level`

Sử dụng Cache::put('key', 'value', 60) lưu một giá trị với thời gian sống 60 giây. Tham số đầu tiên là khóa duy nhất, tham số thứ hai là giá trị (có thể là array, object, string), tham số thứ ba là thời lượng tính bằng giây. Sau khi hết hạn, khóa sẽ tự động bị xóa khỏi cache.

### #438. Làm thế nào để lấy một giá trị từ cache với giá trị mặc định?
**Mức độ:** `Mid-level`

Cache::get('key', 'default') trả về giá trị liên kết với khóa nếu nó tồn tại, nếu không trả về giá trị mặc định. Giá trị mặc định có thể là một string, array, hoặc closure chỉ được thực thi nếu khóa không tồn tại. Điều này ngăn lỗi khi khóa không có trong cache.

### #439. Lợi thế của Cache::remember() so với Cache::get() là gì?
**Mức độ:** `Mid-level`

Cache::remember() kết hợp việc truy xuất và lưu trữ trong một thao tác duy nhất. Nếu khóa tồn tại, giá trị được trả về. Nếu không tồn tại, closure được thực thi, kết quả của nó được lưu vào cache với thời lượng đã chỉ định, rồi trả về. Điều này đơn giản hóa code bằng cách tránh kiểm tra thủ công xem khóa có tồn tại hay không trước khi lưu trữ.

### #440. Làm thế nào để lưu một giá trị vào cache vĩnh viễn (không hết hạn)?
**Mức độ:** `Mid-level`

Cache::forever('key', 'value') lưu một giá trị mà không hết hạn tự động. Giá trị sẽ tồn tại trong cache cho đến khi bị xóa thủ công bằng Cache::forget('key') hoặc Cache::flush(). Hữu ích cho dữ liệu ít thay đổi như cấu hình, bản dịch hoặc dữ liệu tham chiếu. Cẩn thận không làm bão hòa cache với dữ liệu vĩnh viễn không cần thiết.

### #441. Làm thế nào để xóa một khóa cụ thể khỏi cache?
**Mức độ:** `Mid-level`

Cache::forget('key') xóa khóa được chỉ định khỏi cache và trả về một boolean cho biết thao tác có thành công hay không. Khóa và giá trị liên kết của nó ngay lập tức bị xóa khỏi cache. Sử dụng Cache::flush() để làm trống hoàn toàn cache, nhưng điều này sẽ xóa tất cả các khóa khỏi mọi namespace.

### #442. Cache tags trong Laravel là gì?
**Mức độ:** `Mid-level`

Cache tags cho phép tổ chức các mục cache thành các nhóm logic để dễ dàng vô hiệu hóa theo nhóm. Ví dụ, Cache::tags(['people', 'artists'])->put('John', $john, 60) liên kết khóa 'John' với các tag 'people' và 'artists'. Sau đó bạn có thể flush tất cả các mục của một tag bằng Cache::tags('people')->flush(). Lưu ý rằng tag không được hỗ trợ bởi các driver file, database và DynamoDB.

### #443. Những cache driver nào hỗ trợ cache tags?
**Mức độ:** `Mid-level`

Chỉ các driver Redis và Memcached hỗ trợ cache tags. Các driver file, database và DynamoDB không hỗ trợ tính năng này. Nếu bạn cố dùng tag với một driver không được hỗ trợ, Laravel sẽ ném ra một exception. Để dùng tag, bạn phải cấu hình Redis hoặc Memcached làm driver cache trong config/cache.php.

### #444. Làm thế nào để lưu một giá trị vào cache với nhiều tag?
**Mức độ:** `Mid-level`

Sử dụng Cache::tags(['tag1', 'tag2'])->put('key', 'value', 60) liên kết khóa với nhiều tag. Thứ tự tag rất quan trọng khi truy xuất. Để lấy giá trị, bạn phải sử dụng chính xác cùng các tag theo cùng thứ tự: Cache::tags(['tag1', 'tag2'])->get('key'). Điều này cho phép tổ chức dữ liệu thành các nhóm logic để dễ dàng vô hiệu hóa có chọn lọc.

### #445. Làm thế nào để vô hiệu hóa tất cả các mục cache liên kết với một tag cụ thể?
**Mức độ:** `Mid-level`

Cache::tags('tagname')->flush() xóa tất cả các mục cache liên kết với tag 'tagname'. Thao tác này có tính nguyên tử (atomic) và chỉ xóa các khóa liên kết với tag cụ thể này. Bạn cũng có thể vô hiệu hóa nhiều tag cùng lúc với Cache::tags(['tag1', 'tag2'])->flush() để xóa tất cả các mục liên kết với một trong các tag này.

### #446. Cấu hình driver cache mặc định trong Laravel ở đâu?
**Mức độ:** `Mid-level`

Driver cache mặc định được cấu hình trong file config/cache.php với khóa 'default' hoặc thông qua biến môi trường CACHE_STORE trong file .env. Ví dụ, CACHE_STORE=redis kích hoạt Redis làm driver mặc định. File config/cache.php cũng chứa cấu hình của từng driver (host, port, prefix, v.v.). Biến môi trường cho phép thay đổi driver dựa trên môi trường (local, staging, production).

### #447. Làm thế nào để sử dụng một driver cache cụ thể (không phải mặc định)?
**Mức độ:** `Mid-level`

Sử dụng Cache::store('redis')->put('key', 'value', 60) cho phép nhắm đến một driver cụ thể được cấu hình trong config/cache.php. Theo mặc định, Cache:: dùng driver được định nghĩa trong 'default', nhưng store() cho phép tạm thời chuyển sang một driver khác. Hữu ích để lưu một số dữ liệu trong Redis (nhanh, dễ mất) và dữ liệu khác trong database (bền vững) tùy theo nhu cầu.

### #448. Lợi ích của việc vô hiệu hóa cache events cho một store cụ thể là gì?
**Mức độ:** `Mid-level`

Vô hiệu hóa cache events với 'events' => false trong config/cache.php cải thiện hiệu suất bằng cách tránh việc dispatch event (CacheHit, CacheMissed, KeyForgotten, KeyWritten) vốn có thể làm chậm các thao tác cache. Hữu ích cho các store được sử dụng nhiều mà việc giám sát qua events là không cần thiết. Events vẫn hữu ích cho việc debugging và phân tích các mẫu sử dụng cache.

### #449. Khi nào nên dùng Cache::remember() cho một truy vấn Eloquent?
**Mức độ:** `Mid-level`

Sử dụng Cache::remember() cho các truy vấn Eloquent tốn kém mà kết quả ít thay đổi. Ví dụ, Cache::remember('users', 3600, fn() => User::all()) tránh việc thực thi truy vấn ở mỗi lần gọi trong 1 giờ. Lý tưởng cho các danh sách tham chiếu (quốc gia, danh mục), dữ liệu tính toán phức tạp hoặc các tổng hợp nặng. Hãy chắc chắn vô hiệu hóa cache khi dữ liệu nguồn bị thay đổi.

### #450. Làm thế nào để tăng một giá trị số được lưu trong cache?
**Mức độ:** `Mid-level`

Sử dụng Cache::increment('key') tăng giá trị thêm 1, hoặc Cache::increment('key', 5) để tăng thêm 5. Các thao tác này có tính nguyên tử với các driver hỗ trợ tính nguyên tử (Redis, Memcached). Hữu ích cho các bộ đếm (lượt xem trang, lượt tải) mà không cần truy vấn database. Cache::decrement('key') làm ngược lại. Nếu khóa không tồn tại, nó được khởi tạo về 0 trước khi tăng.

### #451. Atomic locks dùng để làm gì trong hệ thống cache của Laravel?
**Mức độ:** `Mid-level`

Atomic locks cho phép giành được một khóa độc quyền trên một tài nguyên để tránh race condition trong các thao tác đồng thời. Ví dụ, Cache::lock('process')->get(function() {...}) chỉ thực thi closure nếu giành được lock. Được hỗ trợ bởi các driver Redis, Memcached, DynamoDB, database, file, array. Hữu ích để ngăn một job được thực thi đồng thời bởi nhiều worker hoặc để quản lý các thao tác quan trọng.

### #452. Driver 'failover' là gì và dùng nó trong bối cảnh nào?
**Mức độ:** `Mid-level`

Driver failover cấu hình một chuỗi các driver dự phòng. Nếu driver đầu tiên thất bại (Redis không khả dụng), Laravel tự động chuyển sang driver tiếp theo (database, rồi array). Được cấu hình trong config/cache.php với 'stores' => ['redis', 'database', 'array']. Lý tưởng để đảm bảo tính khả dụng của cache trong production, nhưng không xử lý failover dữ liệu tự động (không sao chép). Được dùng cho dữ liệu không quan trọng có khả năng chịu mất mát.
