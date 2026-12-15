# 31. Django Async & ASGI

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 26
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#653** (`Senior`) — Sự khác biệt chính giữa WSGI và ASGI là gì?
- **#654** (`Senior`) — Làm thế nào để khai báo một async view trong Django?
- **#655** (`Senior`) — Vai trò của sync_to_async trong Django là gì?
- **#656** (`Senior`) — Tại sao không thể dùng ORM của Django trực tiếp trong một async view?
- **#657** (`Senior`) — Vai trò của async_to_sync trong Django là gì?
- **#658** (`Senior`) — Máy chủ ASGI nào được khuyến nghị để triển khai Django trong production?
- **#659** (`Senior`) — Làm thế nào để cấu hình Django sử dụng ASGI thay vì WSGI?
- **#660** (`Senior`) — Tùy chọn nào của sync_to_async cho phép tái sử dụng kết nối cơ sở dữ liệu hiện có?
- **#661** (`Senior`) — Lợi ích chính của việc sử dụng view bất đồng bộ trong Django là gì?
- **#662** (`Senior`) — Django đưa ra ngoại lệ nào khi thực hiện một lệnh gọi đồng bộ từ một ngữ cảnh bất đồng bộ?
- **#663** (`Senior`) — Làm thế nào để sử dụng đúng Django ORM từ một view bất đồng bộ?
- **#664** (`Senior`) — Lệnh nào khởi động một ứng dụng Django với Uvicorn?
- **#665** (`Senior`) — Database connection pooling là gì và tại sao nó quan trọng với ASGI?
- **#666** (`Senior`) — ORM của Django cung cấp những phương thức async gốc nào kể từ phiên bản 4.1?
- **#667** (`Senior`) — Làm thế nào để lặp bất đồng bộ trên một QuerySet của Django?
- **#668** (`Senior`) — Hạn chế chính của middleware Django với các view bất đồng bộ là gì?
- **#669** (`Senior`) — Làm thế nào để viết một middleware Django bất đồng bộ gốc?
- **#670** (`Senior`) — Trong những trường hợp nào async KHÔNG mang lại lợi ích hiệu năng trong Django?
- **#671** (`Senior`) — Vai trò của CONN_MAX_AGE trong bối cảnh các ứng dụng Django ASGI là gì?
- **#672** (`Senior`) — Làm thế nào để thực thi nhiều yêu cầu async song song trong một view Django async?
- **#673** (`Senior`) — Vấn đề nào có thể xảy ra với các transaction của Django trong bối cảnh async?
- **#674** (`Senior`) — Làm thế nào để cấu hình class-based view trở thành bất đồng bộ trong Django?
- **#675** (`Senior`) — Sự khác biệt giữa Daphne, Uvicorn và Hypercorn cho Django ASGI là gì?
- **#676** (`Senior`) — Làm thế nào để xử lý cache của Django một cách bất đồng bộ?
- **#677** (`Senior`) — Các phương pháp tốt nhất để kiểm thử các view async của Django là gì?
- **#678** (`Senior`) — Nên áp dụng chiến lược nào để di chuyển dần một ứng dụng Django từ WSGI sang ASGI?

---

## Câu hỏi & Câu trả lời nhanh

### #653. Sự khác biệt chính giữa WSGI và ASGI là gì?
**Mức độ:** `Senior`

ASGI (Asynchronous Server Gateway Interface) mở rộng WSGI bằng cách bổ sung hỗ trợ cho lập trình bất đồng bộ và các kết nối duy trì như WebSockets. WSGI là đồng bộ và chỉ có thể xử lý một yêu cầu tại một thời điểm cho mỗi worker, trong khi ASGI có thể xử lý nhiều yêu cầu cùng lúc trong một tiến trình duy nhất nhờ event loop của asyncio.

### #654. Làm thế nào để khai báo một async view trong Django?
**Mức độ:** `Senior`

Một async view trong Django được khai báo đơn giản bằng cách dùng từ khóa async trước def. Django tự động phát hiện liệu view có bất đồng bộ hay không và chạy nó trong event loop phù hợp. Cú pháp native của Python 3.5+ này được hỗ trợ đầy đủ kể từ Django 3.1.

### #655. Vai trò của sync_to_async trong Django là gì?
**Mức độ:** `Senior`

sync_to_async là một adapter do asgiref cung cấp, cho phép chạy mã đồng bộ trong ngữ cảnh bất đồng bộ. Nó bọc một hàm đồng bộ và thực thi trong một thread pool riêng, qua đó tránh làm nghẽn event loop. Điều này là thiết yếu để gọi ORM của Django từ một async view vì ORM là đồng bộ.

### #656. Tại sao không thể dùng ORM của Django trực tiếp trong một async view?
**Mức độ:** `Senior`

ORM của Django được thiết kế đồng bộ và sử dụng các kết nối cơ sở dữ liệu thread-local. Gọi ORM trực tiếp từ một coroutine async sẽ làm nghẽn event loop, triệt tiêu lợi ích của bất đồng bộ. Ngoài ra, Django ném ra exception SynchronousOnlyOperation để ngăn hành vi nguy hiểm này.

### #657. Vai trò của async_to_sync trong Django là gì?
**Mức độ:** `Senior`

async_to_sync cho phép gọi mã bất đồng bộ từ ngữ cảnh đồng bộ. Nó tạo một event loop tạm thời nếu cần và chờ kết quả của coroutine. Điều này hữu ích khi thực thi mã async từ management commands, các bài test đồng bộ, hoặc mã legacy không thể chuyển sang async.

### #658. Máy chủ ASGI nào được khuyến nghị để triển khai Django trong production?
**Mức độ:** `Senior`

Uvicorn là máy chủ ASGI phổ biến nhất và được khuyến nghị cho Django trong production. Nó dựa trên uvloop (một triển khai event loop nhanh) và httptools. Daphne, do nhóm Django Channels phát triển, cũng là một lựa chọn đáng tin cậy. Hypercorn là một giải pháp thay thế hỗ trợ HTTP/2.

### #659. Làm thế nào để cấu hình Django sử dụng ASGI thay vì WSGI?
**Mức độ:** `Senior`

Django tự động tạo một file asgi.py khi tạo dự án bằng django-admin startproject. File này chứa ứng dụng ASGI để dùng với một server ASGI như Uvicorn. Chỉ cần khởi động server với file này thay vì wsgi.py.

### #660. Tùy chọn nào của sync_to_async cho phép tái sử dụng kết nối cơ sở dữ liệu hiện có?
**Mức độ:** `Senior`

Tùy chọn thread_sensitive=True (giá trị mặc định) chạy code đồng bộ trong cùng thread quản lý các kết nối cơ sở dữ liệu Django. Điều này cho phép tái sử dụng các kết nối hiện có và tránh các vấn đề kết nối mồ côi. Với thread_sensitive=False, một thread mới từ pool được sử dụng.

### #661. Lợi ích chính của việc sử dụng view bất đồng bộ trong Django là gì?
**Mức độ:** `Senior`

Các view bất đồng bộ xử lý hiệu quả các tác vụ I/O-bound như gọi API bên ngoài, đọc file, hoặc yêu cầu đến các dịch vụ bên thứ ba. Trong khi chờ phản hồi bên ngoài, event loop có thể xử lý các yêu cầu khác, cải thiện đáng kể throughput cho loại tác vụ này.

### #662. Django đưa ra ngoại lệ nào khi thực hiện một lệnh gọi đồng bộ từ một ngữ cảnh bất đồng bộ?
**Mức độ:** `Senior`

Django đưa ra ngoại lệ SynchronousOnlyOperation để bảo vệ khỏi các lệnh gọi đồng bộ gây chặn từ ngữ cảnh async. Bảo vệ này được bật mặc định và ngăn việc gọi ORM, cache hoặc các thành phần đồng bộ khác trực tiếp từ một coroutine mà không dùng sync_to_async.

### #663. Làm thế nào để sử dụng đúng Django ORM từ một view bất đồng bộ?
**Mức độ:** `Senior`

Để sử dụng Django ORM từ một view async, hãy bọc các lệnh gọi ORM bằng sync_to_async. Việc này chạy code ORM trong một thread pool riêng mà không chặn event loop. Django 4.1+ cũng cung cấp các phương thức async gốc như aget(), afirst() và các iterator async cho QuerySet.

### #664. Lệnh nào khởi động một ứng dụng Django với Uvicorn?
**Mức độ:** `Senior`

Lệnh uvicorn myproject.asgi:application khởi động ứng dụng ASGI của Django. myproject là tên dự án Django chứa file asgi.py, và application là đối tượng ASGI được file đó export. Tùy chọn --reload bật tự động tải lại trong quá trình phát triển.

### #665. Database connection pooling là gì và tại sao nó quan trọng với ASGI?
**Mức độ:** `Senior`

Connection pooling duy trì một tập hợp các kết nối cơ sở dữ liệu có thể tái sử dụng. Với ASGI, một tiến trình duy nhất có thể xử lý nhiều request đồng thời, có khả năng tạo ra nhiều kết nối cùng lúc. Nếu không có pooling, điều này có thể làm cạn kiệt các kết nối khả dụng. Các công cụ như PgBouncer hoặc django-db-connection-pool là thiết yếu.

### #666. ORM của Django cung cấp những phương thức async gốc nào kể từ phiên bản 4.1?
**Mức độ:** `Senior`

Django 4.1 đã giới thiệu các phương thức async gốc cho QuerySet: aget(), acreate(), aupdate(), adelete(), acount(), aexists(), afirst(), alast(), aget_or_create(), aupdate_or_create(). Các phương thức có tiền tố 'a' này là phiên bản bất đồng bộ của các phương thức đồng bộ truyền thống.

### #667. Làm thế nào để lặp bất đồng bộ trên một QuerySet của Django?
**Mức độ:** `Senior`

Django 4.1+ cho phép lặp bất đồng bộ trên một QuerySet bằng async for với phương thức aiterator() hoặc trực tiếp trên QuerySet trong ngữ cảnh async. Cú pháp async for user in User.objects.all() tải các đối tượng một cách bất đồng bộ theo từng lô.

### #668. Hạn chế chính của middleware Django với các view bất đồng bộ là gì?
**Mức độ:** `Senior`

Middleware Django đồng bộ được tự động chuyển đổi bằng sync_to_async để hoạt động với các view async, làm tăng chi phí chuyển đổi ngữ cảnh. Để đạt hiệu năng tối ưu, nên viết middleware async gốc nhằm tránh việc chuyển đổi tốn kém này.

### #669. Làm thế nào để viết một middleware Django bất đồng bộ gốc?
**Mức độ:** `Senior`

Một middleware Django async gốc sử dụng phương thức async __call__ và đặt async_capable = True và sync_capable = False trên lớp. Phương thức __call__ phải là async và gọi get_response với await. Điều này tránh việc chuyển đổi sync_to_async tự động.

### #670. Trong những trường hợp nào async KHÔNG mang lại lợi ích hiệu năng trong Django?
**Mức độ:** `Senior`

Async không cải thiện hiệu năng cho các tác vụ CPU-bound (tính toán nặng) vì Python chỉ có thể thực thi một thread tại một thời điểm do GIL. Các truy vấn cơ sở dữ liệu qua ORM Django tiêu chuẩn cũng đồng bộ và cần sync_to_async, làm triệt tiêu một phần lợi ích của async.

### #671. Vai trò của CONN_MAX_AGE trong bối cảnh các ứng dụng Django ASGI là gì?
**Mức độ:** `Senior`

CONN_MAX_AGE xác định thời gian tồn tại của các kết nối cơ sở dữ liệu liên tục. Với ASGI, cấu hình kém có thể gây ra vấn đề vì nhiều kết nối có thể vẫn mở. Nên sử dụng một pooler bên ngoài như PgBouncer thay vì chỉ dựa vào CONN_MAX_AGE trong ASGI.

### #672. Làm thế nào để thực thi nhiều yêu cầu async song song trong một view Django async?
**Mức độ:** `Senior`

Để thực thi nhiều thao tác async song song, hãy dùng asyncio.gather() chạy các coroutine đồng thời và trả về kết quả của chúng. Điều này lý tưởng cho việc thực hiện nhiều lời gọi API hoặc các truy vấn cơ sở dữ liệu độc lập cùng một lúc, giảm đáng kể tổng thời gian phản hồi.

### #673. Vấn đề nào có thể xảy ra với các transaction của Django trong bối cảnh async?
**Mức độ:** `Senior`

Các transaction của Django sử dụng các kết nối thread-local. Trong bối cảnh async với sync_to_async và thread_sensitive=False, mã có thể chạy trên các thread khác nhau, gây ra vấn đề toàn vẹn transaction. Việc sử dụng thread_sensitive=True hoặc atomic() một cách thận trọng là điều thiết yếu.

### #674. Làm thế nào để cấu hình class-based view trở thành bất đồng bộ trong Django?
**Mức độ:** `Senior`

Đối với các CBV, chỉ cần định nghĩa các phương thức HTTP (get, post, v.v.) dưới dạng async def. Django tự động phát hiện view là bất đồng bộ. Kể từ Django 4.1, các generic view cũng hỗ trợ phương thức async, cho phép async def get(self, request) trong một ListView chẳng hạn.

### #675. Sự khác biệt giữa Daphne, Uvicorn và Hypercorn cho Django ASGI là gì?
**Mức độ:** `Senior`

Daphne là máy chủ chính thức của Django Channels, được tối ưu cho WebSockets. Uvicorn là nhanh nhất nhờ uvloop, lý tưởng cho HTTP. Hypercorn hỗ trợ HTTP/2 và HTTP/3 một cách native. Lựa chọn phụ thuộc vào nhu cầu: WebSockets cường độ cao (Daphne), hiệu năng HTTP (Uvicorn), hoặc các giao thức hiện đại (Hypercorn).

### #676. Làm thế nào để xử lý cache của Django một cách bất đồng bộ?
**Mức độ:** `Senior`

Django 4.1+ cung cấp các phương thức cache async native: cache.aget(), cache.aset(), cache.adelete(), cache.aget_or_set(). Các phương thức này tránh chặn event loop trong các thao tác cache. Đối với các backend không hỗ trợ async native, sync_to_async được sử dụng tự động.

### #677. Các phương pháp tốt nhất để kiểm thử các view async của Django là gì?
**Mức độ:** `Senior`

Để kiểm thử các view async, hãy dùng AsyncClient do Django cung cấp, hỗ trợ await client.get(), await client.post(), v.v. Các test có thể được khai báo dưới dạng async def test_my_view(self) với decorator @pytest.mark.asyncio của pytest hoặc dùng django.test.TransactionTestCase có hỗ trợ async.

### #678. Nên áp dụng chiến lược nào để di chuyển dần một ứng dụng Django từ WSGI sang ASGI?
**Mức độ:** `Senior`

Di chuyển dần bao gồm trước tiên triển khai dưới ASGI mà không sửa đổi mã (Django tự động chuyển đổi các view sync). Sau đó xác định các view I/O-bound và chuyển đổi từng cái một sang async. Dùng monitoring để đo lường lợi ích. Cuối cùng, tối ưu hóa middleware và thêm một connection pooler.
