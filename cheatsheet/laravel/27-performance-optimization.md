# 27. Performance Optimization

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#537** (`Senior`) — Vấn đề N+1 trong Laravel là gì?
- **#538** (`Senior`) — Nên dùng phương thức nào để giải quyết vấn đề N+1 khi tải các quan hệ?
- **#539** (`Senior`) — Sự khác biệt giữa eager loading và lazy loading là gì?
- **#540** (`Senior`) — Vai trò của Cache::remember() trong Laravel là gì?
- **#541** (`Senior`) — Sự khác biệt giữa Cache::remember() và Cache::rememberForever() là gì?
- **#542** (`Senior`) — Lợi ích chính của việc lập chỉ mục các cột cơ sở dữ liệu là gì?
- **#543** (`Senior`) — Index tổng hợp (composite index) là gì?
- **#544** (`Senior`) — Phương thức nào cho phép tải có điều kiện một quan hệ chỉ khi nó chưa được tải?
- **#545** (`Senior`) — Chiến lược caching nào phù hợp nhất cho một danh sách danh mục hiếm khi thay đổi?
- **#546** (`Senior`) — Làm thế nào để tối ưu một truy vấn hiển thị 1000 bài viết cùng tác giả và danh mục của chúng?
- **#547** (`Senior`) — Lợi ích của chunk() khi xử lý lượng dữ liệu lớn là gì?
- **#548** (`Senior`) — Lệnh artisan nào cho phép cache cấu hình ứng dụng cho môi trường production?
- **#549** (`Senior`) — Tại sao route:cache cải thiện hiệu năng production?
- **#550** (`Senior`) — Vai trò của select() trong việc tối ưu các truy vấn Eloquent là gì?
- **#551** (`Senior`) — Phương thức nào cho phép phát hiện các truy vấn SQL đã thực thi trong Laravel?
- **#552** (`Senior`) — Laravel Telescope là gì và công dụng chính của nó là gì?
- **#553** (`Senior`) — Lợi ích của lazy collection so với collection thông thường là gì?
- **#554** (`Senior`) — Laravel Octane là gì và nó cải thiện hiệu năng như thế nào?
- **#555** (`Senior`) — Làm thế nào để tránh memory leak khi sử dụng Laravel Octane?
- **#556** (`Senior`) — Cách tốt nhất để cache một request API bên ngoài tốn kém là gì?
- **#557** (`Senior`) — withCount() có tác động gì đến hiệu năng so với count() trong một vòng lặp?
- **#558** (`Senior`) — Tại sao nên dùng Redis thay vì file hoặc database làm cache driver trong production?

---

## Câu hỏi & Câu trả lời nhanh

### #537. Vấn đề N+1 trong Laravel là gì?
**Mức độ:** `Senior`

Vấn đề N+1 xảy ra khi Eloquent thực thi một truy vấn để lấy một collection, rồi một truy vấn bổ sung cho mỗi phần tử để tải một quan hệ. Điều này nhân lên số lần truy cập cơ sở dữ liệu và làm giảm nghiêm trọng hiệu năng ở quy mô lớn. Dùng eager loading với with() tải tất cả các quan hệ trong một truy vấn bổ sung duy nhất thay vì N truy vấn.

### #538. Nên dùng phương thức nào để giải quyết vấn đề N+1 khi tải các quan hệ?
**Mức độ:** `Senior`

Phương thức with() thực hiện eager loading, tải các quan hệ trong một truy vấn bổ sung duy nhất. Thay vì thực thi một truy vấn cho mỗi model khi truy cập quan hệ, tất cả các quan hệ được tải trước. Điều này giảm đáng kể số lượng truy vấn SQL và cải thiện hiệu năng.

### #539. Sự khác biệt giữa eager loading và lazy loading là gì?
**Mức độ:** `Senior`

Eager loading tải các quan hệ ngay lập tức cùng truy vấn chính qua with(), trong khi lazy loading tải các quan hệ theo yêu cầu khi truy cập lần đầu. Lazy loading có thể gây ra vấn đề N+1 nếu các quan hệ được truy cập trong một vòng lặp. Eager loading được khuyến nghị khi các quan hệ sẽ được dùng để tránh nhiều truy vấn.

### #540. Vai trò của Cache::remember() trong Laravel là gì?
**Mức độ:** `Senior`

Cache::remember() lấy một giá trị từ cache hoặc thực thi và lưu nó nếu chưa tồn tại. Phương thức này đơn giản hóa mẫu cổ điển kiểm tra cache rồi lưu nếu vắng. Nó nhận một key, một thời lượng và một closure tạo ra giá trị. Đây là lựa chọn lý tưởng để cache kết quả của các truy vấn tốn kém.

### #541. Sự khác biệt giữa Cache::remember() và Cache::rememberForever() là gì?
**Mức độ:** `Senior`

Cache::remember() lưu một giá trị với thời gian hết hạn xác định, trong khi Cache::rememberForever() lưu mà không hết hạn. rememberForever() phù hợp với dữ liệu gần như tĩnh, hiếm khi thay đổi. Tuy nhiên, hãy cẩn thận vô hiệu hóa cache thủ công khi dữ liệu thay đổi để tránh phục vụ dữ liệu cũ.

### #542. Lợi ích chính của việc lập chỉ mục các cột cơ sở dữ liệu là gì?
**Mức độ:** `Senior`

Index tăng tốc tìm kiếm và sắp xếp bằng cách tạo một cấu trúc dữ liệu được tối ưu để nhanh chóng tìm các dòng. Không có index, cơ sở dữ liệu quét toàn bộ bảng (table scan). Với index, nó dùng cấu trúc cây cho phép truy cập theo logarit. Index rất cần thiết cho các cột thường dùng trong WHERE, JOIN và ORDER BY.

### #543. Index tổng hợp (composite index) là gì?
**Mức độ:** `Senior`

Index tổng hợp bao gồm nhiều cột được kết hợp theo một thứ tự cụ thể. Nó tối ưu các truy vấn lọc hoặc sắp xếp trên các cột này theo thứ tự đã xác định. Ví dụ, index trên (country, city) tăng tốc tìm kiếm theo country đơn lẻ hoặc country+city, nhưng không phải city đơn lẻ. Thứ tự các cột trong index rất quan trọng đối với hiệu quả của nó.

### #544. Phương thức nào cho phép tải có điều kiện một quan hệ chỉ khi nó chưa được tải?
**Mức độ:** `Senior`

Phương thức loadMissing() chỉ tải các quan hệ được chỉ định nếu chúng chưa được tải trên model. Điều này tránh việc tải lại không cần thiết các quan hệ đã có trong bộ nhớ. Nó đặc biệt hữu ích trong các tình huống mà model có thể đến từ các nguồn khác nhau với quan hệ đã được tải hoặc chưa.

### #545. Chiến lược caching nào phù hợp nhất cho một danh sách danh mục hiếm khi thay đổi?
**Mức độ:** `Senior`

Đối với dữ liệu gần như tĩnh, hiếm khi thay đổi như danh sách danh mục, Cache::rememberForever() là lý tưởng vì tránh được việc hết hạn không cần thiết. Tuy nhiên, phải triển khai việc vô hiệu hóa cache thủ công khi có thay đổi (tạo, cập nhật, xóa danh mục). Điều này có thể thực hiện qua Eloquent observer hoặc event listener.

### #546. Làm thế nào để tối ưu một truy vấn hiển thị 1000 bài viết cùng tác giả và danh mục của chúng?
**Mức độ:** `Senior`

Dùng with() để tải các quan hệ tác giả và danh mục bằng eager loading giúp tránh vấn đề N+1. Nếu không, hiển thị 1000 bài viết sẽ tạo ra 1001 truy vấn (1 cho bài viết + 1000 cho tác giả). Với with(), chỉ 3 truy vấn được thực thi (bài viết, tác giả, danh mục). Đây là một tối ưu quan trọng cho danh sách.

### #547. Lợi ích của chunk() khi xử lý lượng dữ liệu lớn là gì?
**Mức độ:** `Senior`

Phương thức chunk() xử lý các bản ghi theo lô thay vì tải tất cả vào bộ nhớ. Điều này tránh tràn bộ nhớ trên khối lượng lớn. Ví dụ, xử lý 100000 người dùng theo các chunk 1000 duy trì mức sử dụng bộ nhớ không đổi. Đây là điều thiết yếu cho các lệnh artisan xử lý các tập dữ liệu lớn.

### #548. Lệnh artisan nào cho phép cache cấu hình ứng dụng cho môi trường production?
**Mức độ:** `Senior`

Lệnh config:cache kết hợp tất cả các tệp cấu hình thành một tệp được tối ưu duy nhất, loại bỏ nhu cầu tải và phân tích nhiều tệp trên mỗi request. Điều này cải thiện đáng kể hiệu năng production. Lưu ý, sau lệnh này, env() không còn hoạt động trong code (chỉ trong các tệp cấu hình).

### #549. Tại sao route:cache cải thiện hiệu năng production?
**Mức độ:** `Senior`

Lệnh route:cache biên dịch tất cả các route thành một tệp được tuần tự hóa duy nhất, tránh việc phân tích lại các tệp route trên mỗi request. Router sau đó có thể tải ngay lập tức toàn bộ bảng định tuyến. Lưu ý, lệnh này không hoạt động với closure trong route (chỉ với controller).

### #550. Vai trò của select() trong việc tối ưu các truy vấn Eloquent là gì?
**Mức độ:** `Senior`

Phương thức select() cho phép lấy chỉ các cột cần thiết thay vì tất cả các cột với SELECT *. Điều này giảm kích thước dữ liệu được chuyển từ cơ sở dữ liệu và mức sử dụng bộ nhớ. Ví dụ, chỉ lấy id và name trên một bảng có 20 cột có thể giảm lượng dữ liệu được tải đi 10 lần.

### #551. Phương thức nào cho phép phát hiện các truy vấn SQL đã thực thi trong Laravel?
**Mức độ:** `Senior`

DB::enableQueryLog() bật ghi lại tất cả các truy vấn SQL đã thực thi, sau đó DB::getQueryLog() trả về mảng đầy đủ các truy vấn cùng binding và thời lượng của chúng. Điều này hữu ích trong giai đoạn phát triển để xác định vấn đề N+1 hoặc các truy vấn chậm. Ở môi trường production, hãy dùng Laravel Telescope hoặc Debugbar để phân tích.

### #552. Laravel Telescope là gì và công dụng chính của nó là gì?
**Mức độ:** `Senior`

Laravel Telescope là một công cụ debugging và profiling ghi lại các request, lệnh, job, exception, log và nhiều hơn nữa. Nó cung cấp một giao diện web để phân tích hiệu năng và debug ứng dụng. Đây là điều thiết yếu để xác định các điểm nghẽn, truy vấn chậm hoặc lỗi trong môi trường development và staging.

### #553. Lợi ích của lazy collection so với collection thông thường là gì?
**Mức độ:** `Senior`

Lazy collection sử dụng các generator của PHP để xử lý các phần tử từng cái một mà không tải toàn bộ collection vào bộ nhớ. Điều này cho phép thao tác với các tập dữ liệu rất lớn với mức sử dụng bộ nhớ không đổi. Ví dụ, cursor() trả về một lazy collection lặp qua các kết quả mà không tải tất cả cùng một lúc.

### #554. Laravel Octane là gì và nó cải thiện hiệu năng như thế nào?
**Mức độ:** `Senior`

Laravel Octane cho phép phục vụ ứng dụng thông qua các máy chủ hiệu năng cao như Swoole hoặc RoadRunner, giữ ứng dụng trong bộ nhớ giữa các request. Điều này tránh việc bootstrapping trên mỗi request và có thể tăng số request mỗi giây lên 3-5 lần. Hãy cẩn thận với memory leak và các biến toàn cục tồn tại giữa các request.

### #555. Làm thế nào để tránh memory leak khi sử dụng Laravel Octane?
**Mức độ:** `Senior`

Với Octane, ứng dụng vẫn ở trong bộ nhớ giữa các request, nên các biến tĩnh, singleton và sự kiện có thể tồn tại dai dẳng. Tránh lưu trữ dữ liệu riêng của request trong các thuộc tính tĩnh hoặc singleton. Dùng các middleware của Octane để dọn dẹp trạng thái giữa các request và ưu tiên dependency injection theo phạm vi request.

### #556. Cách tốt nhất để cache một request API bên ngoài tốn kém là gì?
**Mức độ:** `Senior`

Dùng Cache::remember() với thời lượng phù hợp với độ mới chấp nhận được của dữ liệu. Đối với các API có rate limit, tăng thời lượng cache. Triển khai cơ chế fallback với Cache::get() / Cache::put() để xử lý lỗi API và phục vụ cache ngay cả khi đã hết hạn nếu API bị down. Cũng nên cân nhắc cache tags để vô hiệu hóa chi tiết.

### #557. withCount() có tác động gì đến hiệu năng so với count() trong một vòng lặp?
**Mức độ:** `Senior`

Phương thức withCount() thực thi một truy vấn con SQL để đếm các quan hệ và thêm kết quả như một thuộc tính trên mỗi model trong một truy vấn duy nhất. Dùng count() trong một vòng lặp tạo ra một truy vấn cho mỗi model (N+1). Với 1000 bài viết, withCount() thực hiện 1 truy vấn so với 1000 truy vấn khi dùng count() trong vòng lặp.

### #558. Tại sao nên dùng Redis thay vì file hoặc database làm cache driver trong production?
**Mức độ:** `Senior`

Redis là một kho lưu trữ in-memory được tối ưu cho truy cập nhanh với thời gian phản hồi tính bằng micro giây. Driver file yêu cầu đọc đĩa chậm và không hỗ trợ chia sẻ giữa các máy chủ. Driver database thêm tải lên cơ sở dữ liệu chính. Redis cũng cung cấp các tính năng nâng cao như cache tags và độ bền có thể cấu hình.
