# 21. Bản dịch & i18n

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 16
- **Phân bố mức độ:** Junior: 0 | Mid-level: 16 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#421** (`Mid-level`) — Nên dùng service Symfony nào để dịch chuỗi trong một controller?
- **#422** (`Mid-level`) — Trong Symfony, các file dịch được lưu mặc định trong thư mục nào?
- **#423** (`Mid-level`) — Quy ước đặt tên đúng cho một file dịch YAML thuộc domain 'messages' bằng tiếng Pháp là gì?
- **#424** (`Mid-level`) — Làm thế nào để dịch văn bản có tham số động bằng Translator?
- **#425** (`Mid-level`) — Vai trò của translation domain trong Symfony là gì?
- **#426** (`Mid-level`) — Làm thế nào để dịch văn bản trong một template Twig?
- **#427** (`Mid-level`) — Định dạng tệp nào được khuyến nghị để xử lý pluralization phức tạp trong bản dịch Symfony?
- **#428** (`Mid-level`) — Làm thế nào để định nghĩa locale mặc định của ứng dụng Symfony?
- **#429** (`Mid-level`) — Làm thế nào để chỉ định một domain khác khi dịch bằng bộ lọc trans của Twig?
- **#430** (`Mid-level`) — Làm thế nào để xử lý số nhiều với ICU MessageFormat trong Symfony?
- **#431** (`Mid-level`) — Lệnh nào tự động trích xuất các chuỗi có thể dịch từ template Twig?
- **#432** (`Mid-level`) — Làm thế nào để cấu hình fallback locale khi một bản dịch không tồn tại?
- **#433** (`Mid-level`) — Ưu điểm chính của định dạng XLIFF so với YAML cho việc dịch thuật là gì?
- **#434** (`Mid-level`) — Làm thế nào để thay đổi locale của người dùng một cách động trong ứng dụng Symfony?
- **#435** (`Mid-level`) — Làm thế nào để gỡ lỗi các bản dịch bị thiếu trong ứng dụng Symfony?
- **#436** (`Mid-level`) — Làm thế nào để dịch các thông báo xác thực biểu mẫu trong Symfony?

---

## Câu hỏi & Câu trả lời nhanh

### #421. Nên dùng service Symfony nào để dịch chuỗi trong một controller?
**Mức độ:** `Mid-level`

Service TranslatorInterface là service chính để xử lý việc dịch trong Symfony. Nó có thể được inject vào controller, service hoặc các class khác thông qua autowiring. Service này nạp các file dịch từ thư mục translations/ và trả về bản dịch tương ứng với locale đang hoạt động.

### #422. Trong Symfony, các file dịch được lưu mặc định trong thư mục nào?
**Mức độ:** `Mid-level`

Thư mục translations/ ở thư mục gốc của dự án là vị trí mặc định cho các file dịch trong Symfony. Các file tuân theo quy ước đặt tên domain.locale.format (ví dụ: messages.fr.yaml). Các bundle cũng có thể cung cấp bản dịch riêng trong Resources/translations/.

### #423. Quy ước đặt tên đúng cho một file dịch YAML thuộc domain 'messages' bằng tiếng Pháp là gì?
**Mức độ:** `Mid-level`

Quy ước đặt tên của Symfony cho các file dịch là domain.locale.format. Đối với domain messages bằng tiếng Pháp với định dạng YAML, file phải được đặt tên messages.fr.yaml. Domain mặc định là 'messages', nhưng có thể tạo các domain tùy chỉnh như validators.fr.yaml hoặc security.fr.yaml.

### #424. Làm thế nào để dịch văn bản có tham số động bằng Translator?
**Mức độ:** `Mid-level`

Translator nhận một mảng tham số làm đối số thứ hai của method trans(). Các tham số được bao bởi dấu ngoặc nhọn trong thông điệp gốc (ví dụ: Hello {name}) và được thay thế bằng các giá trị tương ứng. Cách tiếp cận này cho phép xây dựng các thông điệp động trong khi vẫn giữ được khả năng dịch.

### #425. Vai trò của translation domain trong Symfony là gì?
**Mức độ:** `Mid-level`

Các domain cho phép tổ chức bản dịch thành các nhóm logic và tránh xung đột key. Ví dụ, domain 'validators' chứa các thông báo validation, còn 'security' chứa các thông báo xác thực. Domain mặc định là 'messages'. Điều này giúp việc bảo trì dễ dàng hơn và cho phép chỉ tải những bản dịch cần thiết.

### #426. Làm thế nào để dịch văn bản trong một template Twig?
**Mức độ:** `Mid-level`

Twig cung cấp filter trans và tag trans để dịch văn bản. Filter được dùng dưới dạng message|trans và tag dưới dạng {% trans %}message{% endtrans %}. Cả hai đều hỗ trợ tham số, domain và locale. Filter được ưu tiên cho các chuỗi đơn giản, còn tag cho các khối văn bản dài hơn.

### #427. Định dạng tệp nào được khuyến nghị để xử lý pluralization phức tạp trong bản dịch Symfony?
**Mức độ:** `Mid-level`

Định dạng ICU MessageFormat (tệp .xlf với ICU hoặc messages+intl-icu.locale.yaml) được khuyến nghị cho pluralization phức tạp. Nó hỗ trợ các quy tắc pluralization theo từng ngôn ngữ, lựa chọn có điều kiện và định dạng số/ngày. XLIFF là tiêu chuẩn công nghiệp để trao đổi bản dịch với các công cụ chuyên nghiệp.

### #428. Làm thế nào để định nghĩa locale mặc định của ứng dụng Symfony?
**Mức độ:** `Mid-level`

Locale mặc định được cấu hình trong tệp config/packages/translation.yaml với tham số default_locale, hoặc trong framework.yaml. Locale này được dùng khi không có locale nào được định nghĩa rõ ràng trong request. Nó cũng đóng vai trò fallback khi một bản dịch không tồn tại trong locale được yêu cầu.

### #429. Làm thế nào để chỉ định một domain khác khi dịch bằng bộ lọc trans của Twig?
**Mức độ:** `Mid-level`

Domain được chỉ định làm đối số thứ hai của bộ lọc trans. Cú pháp là message|trans({}, 'validators'), trong đó đối số đầu tiên chứa các tham số và đối số thứ hai chứa tên domain. Đối với thẻ trans, hãy dùng {% trans from 'validators' %}message{% endtrans %}.

### #430. Làm thế nào để xử lý số nhiều với ICU MessageFormat trong Symfony?
**Mức độ:** `Mid-level`

ICU MessageFormat sử dụng cú pháp {count, plural, one {# item} other {# items}} để xử lý số nhiều. Biến count xác định dạng số nhiều theo các quy tắc của locale. ICU hỗ trợ các danh mục zero, one, two, few, many và other, bao quát mọi quy tắc số nhiều của các ngôn ngữ khác nhau trên thế giới.

### #431. Lệnh nào tự động trích xuất các chuỗi có thể dịch từ template Twig?
**Mức độ:** `Mid-level`

Lệnh translation:extract phân tích các tệp PHP và Twig để trích xuất các chuỗi được đánh dấu cần dịch. Nó tạo hoặc cập nhật các tệp dịch theo định dạng được chỉ định. Lệnh này giúp việc bảo trì bản dịch dễ dàng hơn bằng cách tự động phát hiện các key mới và các key đã lỗi thời.

### #432. Làm thế nào để cấu hình fallback locale khi một bản dịch không tồn tại?
**Mức độ:** `Mid-level`

Fallback locale được cấu hình trong translation.yaml bằng tham số fallbacks. Symfony duyệt qua danh sách theo thứ tự cho đến khi tìm thấy bản dịch. Ví dụ, fallbacks: ['en'] có nghĩa là nếu một bản dịch không tồn tại trong locale hiện tại, Symfony sẽ tìm trong tiếng Anh. Điều này tránh hiển thị các key thô cho người dùng.

### #433. Ưu điểm chính của định dạng XLIFF so với YAML cho việc dịch thuật là gì?
**Mức độ:** `Mid-level`

XLIFF (XML Localization Interchange File Format) là tiêu chuẩn ngành cho việc trao đổi bản dịch. Nó được hỗ trợ bởi tất cả các công cụ dịch thuật chuyên nghiệp (CAT tools) như Phrase, Crowdin hoặc Lokalise. Nó cũng cho phép lưu trữ metadata như ghi chú cho người dịch, trạng thái xác thực và lịch sử chỉnh sửa.

### #434. Làm thế nào để thay đổi locale của người dùng một cách động trong ứng dụng Symfony?
**Mức độ:** `Mid-level`

Locale có thể được đặt trên đối tượng Request thông qua setLocale() hoặc lưu trong session để duy trì giữa các yêu cầu. Một cách tiếp cận phổ biến là sử dụng LocaleSubscriber lắng nghe sự kiện kernel.request và đặt locale dựa trên session, URL hoặc tùy chọn của người dùng. Tham số _locale trong các route cũng được áp dụng tự động.

### #435. Làm thế nào để gỡ lỗi các bản dịch bị thiếu trong ứng dụng Symfony?
**Mức độ:** `Mid-level`

Lệnh debug:translation hiển thị tất cả các bản dịch cho một locale nhất định, chỉ ra những bản dịch bị thiếu, không được sử dụng hoặc đang ở chế độ fallback. web Profiler cũng hiển thị các bản dịch trong một panel riêng. Ở chế độ debug, các khóa chưa được dịch có thể được làm nổi bật trực quan để dễ nhận diện.

### #436. Làm thế nào để dịch các thông báo xác thực biểu mẫu trong Symfony?
**Mức độ:** `Mid-level`

Các thông báo xác thực sử dụng domain 'validators' theo mặc định. Các ràng buộc như NotBlank chấp nhận một tham số message sẽ được dịch tự động. Để tùy chỉnh, hãy tạo tệp validators.fr.yaml với các khóa tương ứng. Symfony đã cung cấp sẵn các bản dịch cho các ràng buộc built-in bằng nhiều ngôn ngữ.
