# 29. Quốc tế hóa trong Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#609** (`Senior`) — Nên dùng hàm nào để đánh dấu một chuỗi là có thể dịch trong Django?
- **#610** (`Senior`) — Sự khác biệt giữa gettext() và gettext_lazy() trong Django là gì?
- **#611** (`Senior`) — Middleware nào của Django chịu trách nhiệm kích hoạt ngôn ngữ cho mỗi request?
- **#612** (`Senior`) — Lệnh Django nào trích xuất các chuỗi có thể dịch từ mã nguồn?
- **#613** (`Senior`) — Lệnh nào biên dịch các tệp dịch .po thành tệp nhị phân .mo?
- **#614** (`Senior`) — Làm thế nào để bật các URL có tiền tố ngôn ngữ (ví dụ: /fr/about/, /en/about/) trong Django?
- **#615** (`Senior`) — Nên dùng template tag nào để đánh dấu văn bản có thể dịch trong các template Django?
- **#616** (`Senior`) — Làm thế nào để xử lý các dạng số nhiều trong bản dịch Django?
- **#617** (`Senior`) — Tham số nào trong settings.py định nghĩa các ngôn ngữ khả dụng trong ứng dụng Django?
- **#618** (`Senior`) — Django xác định ngôn ngữ nào sẽ dùng cho một request như thế nào (thứ tự ưu tiên)?
- **#619** (`Senior`) — Làm thế nào để thay đổi ngôn ngữ đang hoạt động bằng lập trình trong một view Django?
- **#620** (`Senior`) — Các tệp dịch (.po/.mo) nên được đặt ở đâu trong một dự án Django?
- **#621** (`Senior`) — Làm thế nào để dịch các chuỗi chứa biến trong template Django?
- **#622** (`Senior`) — Mục đích của context trong pgettext() đối với các bản dịch Django là gì?
- **#623** (`Senior`) — Làm thế nào để đánh dấu nội dung JavaScript là có thể dịch và truy cập nó ở phía client?
- **#624** (`Senior`) — Sự khác biệt giữa USE_I18N và USE_L10N trong Django settings là gì?
- **#625** (`Senior`) — Làm thế nào để sử dụng context manager override() để thay đổi ngôn ngữ tạm thời?
- **#626** (`Senior`) — Tham số nào ngăn tiền tố ngôn ngữ cho ngôn ngữ mặc định trong URL?
- **#627** (`Senior`) — Làm thế nào để dịch các trường model (verbose_name, help_text) trong Django?
- **#628** (`Senior`) — Công cụ bên ngoài nào được yêu cầu để makemessages hoạt động đúng?

---

## Câu hỏi & Câu trả lời nhanh

### #609. Nên dùng hàm nào để đánh dấu một chuỗi là có thể dịch trong Django?
**Mức độ:** `Senior`

Hàm gettext, thường được import với bí danh _ (dấu gạch dưới), là phương pháp tiêu chuẩn để đánh dấu các chuỗi có thể dịch trong Django. Nó tra cứu bản dịch của chuỗi trong catalog thông điệp tương ứng với ngôn ngữ đang hoạt động và trả về phiên bản đã dịch nếu có.

### #610. Sự khác biệt giữa gettext() và gettext_lazy() trong Django là gì?
**Mức độ:** `Senior`

gettext_lazy() trả về một đối tượng proxy chỉ được đánh giá khi được chuyển thành chuỗi, điều này thiết yếu cho các bản dịch được định nghĩa ở cấp module (như trong models hoặc forms). gettext() đánh giá bản dịch ngay tại thời điểm gọi, gây vấn đề nếu ngôn ngữ chưa được xác định.

### #611. Middleware nào của Django chịu trách nhiệm kích hoạt ngôn ngữ cho mỗi request?
**Mức độ:** `Senior`

LocaleMiddleware kiểm tra request để xác định ngôn ngữ ưa thích của người dùng bằng cách kiểm tra nhiều nguồn: tiền tố URL, cookie, header Accept-Language của trình duyệt và thiết lập LANGUAGE_CODE. Sau đó nó kích hoạt ngôn ngữ tương ứng trong suốt thời gian xử lý request.

### #612. Lệnh Django nào trích xuất các chuỗi có thể dịch từ mã nguồn?
**Mức độ:** `Senior`

Lệnh makemessages quét mã Python và các template để trích xuất tất cả các chuỗi được đánh dấu bằng gettext và các biến thể của nó. Nó tạo hoặc cập nhật các tệp .po (Portable Object) trong các thư mục locale của từng ứng dụng hoặc của dự án.

### #613. Lệnh nào biên dịch các tệp dịch .po thành tệp nhị phân .mo?
**Mức độ:** `Senior`

Lệnh compilemessages chuyển đổi các tệp .po (định dạng văn bản dễ đọc) thành các tệp .mo (định dạng nhị phân được tối ưu). Các tệp .mo này là cần thiết vì gettext sử dụng chúng để tra cứu bản dịch nhanh trong môi trường production. Nếu không biên dịch, các bản dịch sẽ không hoạt động.

### #614. Làm thế nào để bật các URL có tiền tố ngôn ngữ (ví dụ: /fr/about/, /en/about/) trong Django?
**Mức độ:** `Senior`

Hàm i18n_patterns() từ module django.conf.urls.i18n bao bọc các pattern URL để tự động thêm tiền tố ngôn ngữ. Điều này tạo ra các URL riêng biệt cho từng ngôn ngữ, cải thiện SEO đa ngôn ngữ và cho phép người dùng chia sẻ liên kết theo một ngôn ngữ cụ thể.

### #615. Nên dùng template tag nào để đánh dấu văn bản có thể dịch trong các template Django?
**Mức độ:** `Senior`

Tag {% trans %} dịch các chuỗi đơn giản trong template sau khi tải {% load i18n %}. Đối với các chuỗi phức tạp hơn có biến hoặc HTML, tag {% blocktrans %} (hoặc {% blocktranslate %} trong Django 4.0+) mang lại sự linh hoạt hơn.

### #616. Làm thế nào để xử lý các dạng số nhiều trong bản dịch Django?
**Mức độ:** `Senior`

Hàm ngettext() (hoặc ngettext_lazy()) nhận một dạng số ít, một dạng số nhiều và một con số. Nó tự động chọn dạng phù hợp theo quy tắc số nhiều của ngôn ngữ đang hoạt động. Trong template, hãy dùng {% blocktrans count %} với biến đếm.

### #617. Tham số nào trong settings.py định nghĩa các ngôn ngữ khả dụng trong ứng dụng Django?
**Mức độ:** `Senior`

LANGUAGES là một danh sách các tuple (code, name) định nghĩa các ngôn ngữ được ứng dụng hỗ trợ. LocaleMiddleware sử dụng danh sách này để xác thực tùy chọn ngôn ngữ. LANGUAGE_CODE định nghĩa ngôn ngữ mặc định, trong khi LANGUAGES liệt kê tất cả các tùy chọn khả dụng.

### #618. Django xác định ngôn ngữ nào sẽ dùng cho một request như thế nào (thứ tự ưu tiên)?
**Mức độ:** `Senior`

LocaleMiddleware tuân theo một thứ tự chính xác: 1) tiền tố URL nếu sử dụng i18n_patterns, 2) cookie ngôn ngữ (mặc định là django_language), 3) header Accept-Language của trình duyệt, 4) thiết lập LANGUAGE_CODE. Thứ tự này cho phép người dùng kiểm soát tùy chọn của họ trong khi vẫn có các phương án dự phòng.

### #619. Làm thế nào để thay đổi ngôn ngữ đang hoạt động bằng lập trình trong một view Django?
**Mức độ:** `Senior`

Hàm activate() từ django.utils.translation thay đổi ngôn ngữ cho thread hiện tại. Việc kích hoạt này là tạm thời và chỉ giới hạn trong request hiện tại. Để lưu lại lựa chọn, bạn cũng cần đặt cookie ngôn ngữ bằng response.set_cookie() hoặc sử dụng view set_language tích hợp sẵn của Django.

### #620. Các tệp dịch (.po/.mo) nên được đặt ở đâu trong một dự án Django?
**Mức độ:** `Senior`

Các tệp dịch có thể nằm trong locale/<lang>/LC_MESSAGES/ ở cấp dự án, hoặc trong thư mục locale của từng ứng dụng. Cài đặt LOCALE_PATHS trong settings.py cho phép chỉ định các đường dẫn bổ sung. Django tự động tìm kiếm trong các vị trí này.

### #621. Làm thế nào để dịch các chuỗi chứa biến trong template Django?
**Mức độ:** `Senior`

Thẻ {% blocktrans %} (hoặc {% blocktranslate %} kể từ Django 4.0) cho phép đưa biến vào các chuỗi có thể dịch. Các biến được khai báo bằng cú pháp {{ variable }} bên trong khối. Đối với các chuỗi đơn giản chỉ có một biến, {% trans %} với bộ lọc |format có thể là đủ.

### #622. Mục đích của context trong pgettext() đối với các bản dịch Django là gì?
**Mức độ:** `Senior`

pgettext() phân biệt các từ giống nhau nhưng có nghĩa khác nhau tùy theo ngữ cảnh. Ví dụ, "May" có thể chỉ tháng Năm hoặc động từ "được phép". Ngữ cảnh được lưu trong tệp .po và giúp người dịch chọn bản dịch đúng.

### #623. Làm thế nào để đánh dấu nội dung JavaScript là có thể dịch và truy cập nó ở phía client?
**Mức độ:** `Senior`

Django cung cấp view javascript_catalog (hoặc JSONCatalog cho JSON) tạo ra một tệp JavaScript chứa các bản dịch. Ở phía JS, các hàm gettext(), ngettext(), v.v. có sẵn để dùng. Thẻ {% get_current_language %} cho phép truy cập ngôn ngữ đang hoạt động trong template để truyền sang JS.

### #624. Sự khác biệt giữa USE_I18N và USE_L10N trong Django settings là gì?
**Mức độ:** `Senior`

USE_I18N bật hệ thống dịch (gettext, tệp .po/.mo). USE_L10N bật bản địa hóa định dạng (ngày, số, tiền tệ) theo locale. Bạn có thể đặt USE_I18N=True mà không cần USE_L10N nếu muốn dịch văn bản nhưng giữ định dạng đồng nhất cho số và ngày tháng.

### #625. Làm thế nào để sử dụng context manager override() để thay đổi ngôn ngữ tạm thời?
**Mức độ:** `Senior`

Context manager translation.override() thay đổi ngôn ngữ đang hoạt động cho một khối mã cụ thể, sau đó tự động khôi phục ngôn ngữ trước đó. Hữu ích để tạo nội dung bằng ngôn ngữ khác (email, xuất PDF) mà không ảnh hưởng đến phần còn lại của request.

### #626. Tham số nào ngăn tiền tố ngôn ngữ cho ngôn ngữ mặc định trong URL?
**Mức độ:** `Senior`

Tham số prefix_default_language=False trong i18n_patterns() loại bỏ tiền tố cho ngôn ngữ mặc định (LANGUAGE_CODE). Vì vậy /about/ vẫn không có tiền tố cho ngôn ngữ mặc định, trong khi /fr/about/ hoặc /es/about/ được dùng cho các ngôn ngữ khác.

### #627. Làm thế nào để dịch các trường model (verbose_name, help_text) trong Django?
**Mức độ:** `Senior`

Sử dụng gettext_lazy() (bí danh _()) cho các thuộc tính model vì chúng được định nghĩa khi tải module, trước khi biết được ngôn ngữ của yêu cầu. Bản dịch lazy chỉ được đánh giá vào thời điểm hiển thị, khi ngôn ngữ đang hoạt động được xác định.

### #628. Công cụ bên ngoài nào được yêu cầu để makemessages hoạt động đúng?
**Mức độ:** `Senior`

GNU gettext phải được cài đặt trên hệ thống vì makemessages sử dụng các công cụ xgettext, msgfmt và msgmerge ở chế độ nền. Trên macOS, cài đặt qua brew install gettext. Trên Linux, gói gettext thường được cài sẵn hoặc có sẵn thông qua trình quản lý gói.
