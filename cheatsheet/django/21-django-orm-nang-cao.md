# 21. Django ORM nâng cao

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 28
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 28
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#425** (`Senior`) — Sự khác biệt chính giữa Model.objects.raw() và connection.cursor() khi thực thi raw SQL trong Django là gì?
- **#426** (`Senior`) — Lợi thế chính của việc tạo một custom Manager trong Django thay vì thêm phương thức trực tiếp vào model là gì?
- **#427** (`Senior`) — Làm thế nào để triển khai một custom QuerySet nhằm cho phép chuỗi các phương thức tùy chỉnh trong Django?
- **#428** (`Senior`) — Nên dùng biểu thức Django nào để tăng một bộ đếm trong cơ sở dữ liệu một cách nguyên tử mà không có nguy cơ race condition?
- **#429** (`Senior`) — Chức năng của transaction.atomic() là gì và nó xử lý các exception trong Django như thế nào?
- **#430** (`Senior`) — Vai trò của select_for_update() là gì và nên dùng nó trong ngữ cảnh nào?
- **#431** (`Senior`) — Làm thế nào để sử dụng database function Coalesce() trong Django và hành vi của nó là gì?
- **#432** (`Senior`) — Sự khác biệt giữa các tùy chọn nowait và skip_locked của select_for_update() là gì?
- **#433** (`Senior`) — Làm thế nào để cấu hình một Database Router trong Django để hướng các thao tác đọc đến replica và ghi đến primary?
- **#434** (`Senior`) — Cú pháp đúng để sử dụng raw() với các tham số nhằm ngăn chặn SQL injection là gì?
- **#435** (`Senior`) — Làm thế nào để sử dụng Cast() để chuyển đổi một field sang một kiểu khác trong một truy vấn Django?
- **#436** (`Senior`) — Hành vi của transaction.atomic() với các khối lồng nhau là gì?
- **#437** (`Senior`) — Làm thế nào để tạo một hàm cơ sở dữ liệu tùy chỉnh với Func() trong Django?
- **#438** (`Senior`) — Chiến lược tốt nhất để tránh race conditions khi cập nhật số dư tài khoản là gì?
- **#439** (`Senior`) — Cách sử dụng Value() trong một biểu thức Django và vai trò chính của nó là gì?
- **#440** (`Senior`) — Phương thức nào của Database Router xác định liệu một migration có nên được chạy trên một cơ sở dữ liệu cụ thể hay không?
- **#441** (`Senior`) — Cách sử dụng connection.cursor() để thực thi một truy vấn SQL không gắn với một model Django?
- **#442** (`Senior`) — Sự khác biệt giữa một Manager tùy chỉnh và việc thay thế Manager mặc định là gì?
- **#443** (`Senior`) — Cách sử dụng ExpressionWrapper để kết hợp các biểu thức thuộc các kiểu khác nhau?
- **#444** (`Senior`) — Vấn đề chính với ATOMIC_REQUESTS là gì và cách xử lý nó như thế nào?
- **#445** (`Senior`) — Cách sử dụng Subquery() để đưa kết quả của một subquery vào một annotation?
- **#446** (`Senior`) — Mục đích của phương thức allow_relation() trong Database Router là gì?
- **#447** (`Senior`) — Làm thế nào để triển khai optimistic locking trong Django?
- **#448** (`Senior`) — Sử dụng hàm nào để thực hiện so sánh không phân biệt chữ hoa chữ thường ở phía cơ sở dữ liệu?
- **#449** (`Senior`) — Làm thế nào để sử dụng transaction.on_commit() và trường hợp sử dụng chính của nó là gì?
- **#450** (`Senior`) — Sự khác biệt giữa RawSQL() và raw() đối với các truy vấn raw SQL là gì?
- **#451** (`Senior`) — Làm thế nào để sử dụng Exists() trong một truy vấn Django và nó mang lại lợi thế gì?
- **#452** (`Senior`) — Làm thế nào để xử lý deadlock khi sử dụng select_for_update()?

---

## Câu hỏi & Câu trả lời nhanh

### #425. Sự khác biệt chính giữa Model.objects.raw() và connection.cursor() khi thực thi raw SQL trong Django là gì?
**Mức độ:** `Senior`

Model.objects.raw() trả về các instance model được ánh xạ tự động, giữ lại các lợi ích của ORM như truy cập thuộc tính và quan hệ. connection.cursor() trả về một cursor cơ sở dữ liệu thô với tuple, cung cấp sự linh hoạt hơn cho các truy vấn không gắn với một model cụ thể, nhưng yêu cầu xử lý kết quả thủ công.

### #426. Lợi thế chính của việc tạo một custom Manager trong Django thay vì thêm phương thức trực tiếp vào model là gì?
**Mức độ:** `Senior`

Một custom Manager đóng gói logic truy vấn ở cấp bảng, cho phép chuỗi phương thức với QuerySet và tái sử dụng logic này ở mọi nơi model được dùng. Các phương thức model hoạt động trên từng instance riêng lẻ. Manager cũng cho phép sửa đổi QuerySet mặc định bằng get_queryset().

### #427. Làm thế nào để triển khai một custom QuerySet nhằm cho phép chuỗi các phương thức tùy chỉnh trong Django?
**Mức độ:** `Senior`

Để cho phép chuỗi, hãy tạo một lớp kế thừa từ QuerySet với các phương thức trả về self hoặc một QuerySet đã lọc. Sau đó dùng custom QuerySet thông qua Manager.from_queryset() hoặc định nghĩa một Manager tùy chỉnh với get_queryset() trả về custom QuerySet. Điều này cho phép gọi Model.objects.custom_method().filter().

### #428. Nên dùng biểu thức Django nào để tăng một bộ đếm trong cơ sở dữ liệu một cách nguyên tử mà không có nguy cơ race condition?
**Mức độ:** `Senior`

Biểu thức F() tham chiếu giá trị hiện tại của một trường trực tiếp trong cơ sở dữ liệu. Khi dùng Model.objects.filter().update(counter=F('counter') + 1), việc tăng được thực hiện ở phía cơ sở dữ liệu trong một thao tác nguyên tử duy nhất, tránh được các race condition liên quan đến read-modify-write trong Python.

### #429. Chức năng của transaction.atomic() là gì và nó xử lý các exception trong Django như thế nào?
**Mức độ:** `Senior`

transaction.atomic() tạo một khối giao dịch đảm bảo tất cả các thao tác cơ sở dữ liệu được commit cùng nhau hoặc rollback cùng nhau nếu xảy ra exception. Nếu một exception được ném ra trong khối, Django tự động thực hiện rollback. Các khối atomic() có thể được lồng nhau thông qua savepoint.

### #430. Vai trò của select_for_update() là gì và nên dùng nó trong ngữ cảnh nào?
**Mức độ:** `Senior`

select_for_update() khóa các hàng đã chọn ở cấp cơ sở dữ liệu cho đến khi giao dịch kết thúc, ngăn các giao dịch khác sửa đổi chúng. Nó được dùng để ngăn race condition trong các thao tác read-modify-write. Phải được dùng trong khối transaction.atomic() để có hiệu lực.

### #431. Làm thế nào để sử dụng database function Coalesce() trong Django và hành vi của nó là gì?
**Mức độ:** `Senior`

Coalesce() trả về giá trị non-NULL đầu tiên trong số các đối số được cung cấp, được đánh giá ở phía cơ sở dữ liệu. Nó hữu ích để cung cấp giá trị mặc định cho các trường nullable trong annotations hoặc order_by. Ví dụ: annotate(display_name=Coalesce('nickname', 'first_name', Value('Anonymous'))).

### #432. Sự khác biệt giữa các tùy chọn nowait và skip_locked của select_for_update() là gì?
**Mức độ:** `Senior`

nowait=True ngay lập tức phát sinh DatabaseError nếu các hàng đã bị khóa bởi một transaction khác, thay vì chờ đợi. skip_locked=True âm thầm bỏ qua các hàng bị khóa và chỉ trả về những hàng có sẵn. nowait hữu ích để tránh deadlock, skip_locked dùng cho xử lý hàng đợi đồng thời.

### #433. Làm thế nào để cấu hình một Database Router trong Django để hướng các thao tác đọc đến replica và ghi đến primary?
**Mức độ:** `Senior`

Tạo một class với db_for_read() trả về 'replica' và db_for_write() trả về 'default'. Thêm class này vào DATABASE_ROUTERS trong settings.py. Các phương thức allow_relation() và allow_migrate() cũng có thể được định nghĩa để kiểm soát các quan hệ và migration giữa các cơ sở dữ liệu.

### #434. Cú pháp đúng để sử dụng raw() với các tham số nhằm ngăn chặn SQL injection là gì?
**Mức độ:** `Senior`

Sử dụng placeholder %s và truyền các tham số trong một list hoặc tuple làm đối số thứ hai: Model.objects.raw('SELECT * FROM app_model WHERE id = %s', [user_id]). Không bao giờ dùng phép nối chuỗi hoặc f-strings với dữ liệu người dùng để xây dựng truy vấn SQL.

### #435. Làm thế nào để sử dụng Cast() để chuyển đổi một field sang một kiểu khác trong một truy vấn Django?
**Mức độ:** `Senior`

Cast() nhận một biểu thức và output_field làm đối số: annotate(price_int=Cast('price', output_field=IntegerField())). Phép chuyển đổi này được thực hiện ở phía cơ sở dữ liệu, hữu ích cho việc so sánh, sắp xếp hoặc tổng hợp đòi hỏi một kiểu cụ thể.

### #436. Hành vi của transaction.atomic() với các khối lồng nhau là gì?
**Mức độ:** `Senior`

Các khối atomic() lồng nhau sử dụng savepoints. Nếu một exception được phát sinh trong khối bên trong, chỉ savepoint đó bị rollback và exception lan truyền. Khối bên ngoài sau đó có thể xử lý exception và quyết định tiếp tục hay rollback toàn bộ transaction. Điều này cho phép kiểm soát rollback ở mức độ chi tiết.

### #437. Làm thế nào để tạo một hàm cơ sở dữ liệu tùy chỉnh với Func() trong Django?
**Mức độ:** `Senior`

Kế thừa từ Func và định nghĩa thuộc tính function với tên hàm SQL. Ví dụ: class MyFunc(Func): function = 'MY_SQL_FUNCTION'. Template cũng có thể được dùng cho các định dạng phức tạp hơn. Sau đó dùng class này trong annotations hoặc bộ lọc như các biểu thức Django khác.

### #438. Chiến lược tốt nhất để tránh race conditions khi cập nhật số dư tài khoản là gì?
**Mức độ:** `Senior`

Kết hợp transaction.atomic() với select_for_update() để khóa hàng trong quá trình đọc và cập nhật. Sử dụng F() để tăng giảm nguyên tử. Ví dụ: with transaction.atomic(): account = Account.objects.select_for_update().get(id=id); account.balance = F('balance') - amount; account.save().

### #439. Cách sử dụng Value() trong một biểu thức Django và vai trò chính của nó là gì?
**Mức độ:** `Senior`

Value() chèn một giá trị Python hằng số vào một biểu thức cơ sở dữ liệu. Điều này cần thiết cho các phép so sánh hoặc phép toán giữa các trường và hằng số trong annotation. Ví dụ: annotate(discounted=F('price') * Value(0.9)) hoặc Case(When(status='active', then=Value('Active'))).

### #440. Phương thức nào của Database Router xác định liệu một migration có nên được chạy trên một cơ sở dữ liệu cụ thể hay không?
**Mức độ:** `Senior`

Phương thức allow_migrate(db, app_label, model_name=None, **hints) kiểm soát liệu các migration của một ứng dụng hoặc model nhất định có nên được áp dụng trên một cơ sở dữ liệu cụ thể hay không. Trả về True cho phép migration, False cấm nó, và None nhường lại cho router tiếp theo trong danh sách.

### #441. Cách sử dụng connection.cursor() để thực thi một truy vấn SQL không gắn với một model Django?
**Mức độ:** `Senior`

Import connection từ django.db, sau đó dùng with connection.cursor() as cursor: để lấy một cursor. Thực thi truy vấn bằng cursor.execute(sql, params) và lấy kết quả bằng cursor.fetchall() hoặc cursor.fetchone(). Context manager tự động xử lý việc đóng cursor.

### #442. Sự khác biệt giữa một Manager tùy chỉnh và việc thay thế Manager mặc định là gì?
**Mức độ:** `Senior`

Một Manager tùy chỉnh được thêm vào như một thuộc tính bổ sung (ví dụ: Model.published = PublishedManager()) cùng tồn tại với objects. Định nghĩa objects = CustomManager() sẽ thay thế Manager mặc định. Để sửa đổi get_queryset() trong khi vẫn giữ quyền truy cập vào các đối tượng chưa lọc, hãy thêm một Manager thứ hai và đặt class Meta: default_manager_name.

### #443. Cách sử dụng ExpressionWrapper để kết hợp các biểu thức thuộc các kiểu khác nhau?
**Mức độ:** `Senior`

ExpressionWrapper cho phép chỉ định rõ ràng output_field cho một biểu thức kết hợp khi Django không thể suy luận tự động. Ví dụ: ExpressionWrapper(F('price') * F('quantity'), output_field=DecimalField()). Điều này cần thiết cho các phép toán số học giữa các trường thuộc các kiểu khác nhau.

### #444. Vấn đề chính với ATOMIC_REQUESTS là gì và cách xử lý nó như thế nào?
**Mức độ:** `Senior`

Với ATOMIC_REQUESTS=True, toàn bộ view nằm trong một transaction. Nếu view thực hiện các thao tác kéo dài hoặc các lệnh gọi bên ngoài, transaction sẽ mở quá lâu, có khả năng chặn các request khác. Hãy dùng @transaction.non_atomic_requests cho các view không cần một transaction đầy đủ hoặc thực hiện các thao tác bên ngoài.

### #445. Cách sử dụng Subquery() để đưa kết quả của một subquery vào một annotation?
**Mức độ:** `Senior`

Subquery() nhận một QuerySet và trả về giá trị của kết quả đầu tiên. Dùng OuterRef() để tham chiếu các trường từ QuerySet bên ngoài. Ví dụ: annotate(last_order=Subquery(Order.objects.filter(user=OuterRef('pk')).order_by('-date').values('date')[:1])). Việc giới hạn ở [:1] là quan trọng đối với các subquery vô hướng.

### #446. Mục đích của phương thức allow_relation() trong Database Router là gì?
**Mức độ:** `Senior`

allow_relation(obj1, obj2, **hints) xác định liệu một quan hệ (ForeignKey, ManyToMany) có thể được tạo giữa hai đối tượng có khả năng nằm trên các cơ sở dữ liệu khác nhau hay không. Trả về True cho phép quan hệ, False cấm nó, None chuyển tiếp cho router tiếp theo. Điều này rất quan trọng đối với các kiến trúc đa cơ sở dữ liệu có tính toàn vẹn tham chiếu.

### #447. Làm thế nào để triển khai optimistic locking trong Django?
**Mức độ:** `Senior`

Thêm một trường version vào model. Khi cập nhật, lọc theo id VÀ version hiện tại, sau đó tăng version. Nếu rows_updated == 0, một transaction khác đã sửa đổi đối tượng. Ví dụ: updated = Model.objects.filter(id=obj.id, version=obj.version).update(field=value, version=F('version')+1). Xử lý trường hợp không có hàng nào được cập nhật.

### #448. Sử dụng hàm nào để thực hiện so sánh không phân biệt chữ hoa chữ thường ở phía cơ sở dữ liệu?
**Mức độ:** `Senior`

Lower() chuyển đổi một giá trị thành chữ thường ở phía cơ sở dữ liệu. Để so sánh không phân biệt chữ hoa chữ thường: filter(name__lower=value.lower()) hoặc annotate(name_lower=Lower('name')).filter(name_lower=value.lower()). Upper() cũng tồn tại. Các lookup __iexact và __icontains là những lựa chọn thay thế đơn giản hơn cho các bộ lọc.

### #449. Làm thế nào để sử dụng transaction.on_commit() và trường hợp sử dụng chính của nó là gì?
**Mức độ:** `Senior`

transaction.on_commit(callback) đăng ký một hàm để thực thi sau khi transaction hiện tại được commit thành công. Nó lý tưởng để kích hoạt các tác vụ Celery, gửi thông báo hoặc thực hiện các thao tác chỉ nên chạy nếu dữ liệu thực sự được lưu vào cơ sở dữ liệu.

### #450. Sự khác biệt giữa RawSQL() và raw() đối với các truy vấn raw SQL là gì?
**Mức độ:** `Senior`

raw() là một phương thức của Manager thực thi một truy vấn hoàn chỉnh và trả về các instance của model. RawSQL() là một biểu thức có thể sử dụng trong annotations, filters hoặc order_by để chèn raw SQL vào một QuerySet hiện có. RawSQL() tích hợp với ORM trong khi raw() bỏ qua nó hoàn toàn.

### #451. Làm thế nào để sử dụng Exists() trong một truy vấn Django và nó mang lại lợi thế gì?
**Mức độ:** `Senior`

Exists() nhận một QuerySet và trả về True/False dựa trên việc có ít nhất một hàng tồn tại hay không. Nó hiệu quả hơn count() > 0 vì cơ sở dữ liệu dừng ngay khi tìm thấy một hàng. Cách dùng: filter(has_orders=Exists(Order.objects.filter(user=OuterRef('pk')))) hoặc annotate(has_orders=Exists(...)).

### #452. Làm thế nào để xử lý deadlock khi sử dụng select_for_update()?
**Mức độ:** `Senior`

Deadlock xảy ra khi hai transaction chờ đợi khóa của nhau. Để tránh chúng: luôn khóa các hàng theo thứ tự nhất quán (ví dụ, tăng dần theo id), sử dụng timeout ngắn hoặc sử dụng nowait=True để thất bại nhanh. Khi phát hiện deadlock, hãy triển khai logic retry với exponential backoff.
