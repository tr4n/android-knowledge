# 28. Quốc tế hóa Next.js

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#563** (`Senior`) — Trong ứng dụng Next.js 16 dùng next-intl, vai trò chính của file proxy.ts (trước đây là middleware.ts) là gì?
- **#564** (`Senior`) — Với routing của next-intl, localePrefix: 'as-needed' thay đổi điều gì so với giá trị mặc định 'always'?
- **#565** (`Senior`) — Sự khác biệt chính giữa useTranslations và getTranslations trong next-intl là gì?
- **#566** (`Senior`) — Trong cấu hình next-intl hiện nay, các locale được hỗ trợ và locale mặc định được khai báo ở đâu?
- **#567** (`Senior`) — Cú pháp để sử dụng biến trong bản dịch next-intl là gì?
- **#568** (`Senior`) — Làm thế nào để lấy locale hiện tại bên trong Server Component async với next-intl?
- **#569** (`Senior`) — Trong ứng dụng Next.js với next-intl, làm thế nào để cấu trúc các route để hỗ trợ nhiều locale?
- **#570** (`Senior`) — Làm thế nào để định dạng ngày theo locale hiện tại với next-intl?
- **#571** (`Senior`) — Làm thế nào để xử lý các bản dịch metadata (title, description) trong Next.js với next-intl?
- **#572** (`Senior`) — Làm thế nào để tạo bộ chọn ngôn ngữ (language switcher) trong ứng dụng next-intl?
- **#573** (`Senior`) — Làm thế nào để xử lý số nhiều trong bản dịch next-intl?
- **#574** (`Senior`) — Làm thế nào để định dạng số với dấu phân cách hàng nghìn theo locale trong next-intl?
- **#575** (`Senior`) — Bản dịch được tổ chức theo namespace trong next-intl như thế nào cho dự án lớn?
- **#576** (`Senior`) — Làm thế nào để xử lý các bản dịch văn bản phong phú (rich text) với thẻ HTML trong next-intl?
- **#577** (`Senior`) — Làm thế nào để tạo các thẻ link hreflang cho SEO đa ngôn ngữ trong Next.js với next-intl?
- **#578** (`Senior`) — Làm thế nào để kích hoạt hỗ trợ RTL (phải sang trái) cho tiếng Ả Rập hoặc tiếng Do Thái trong next-intl?
- **#579** (`Senior`) — Cách nào giúp giữ các bản dịch next-intl ngoài client bundle trong ứng dụng App Router?
- **#580** (`Senior`) — Làm thế nào để xử lý các bản dịch bị thiếu (missing translations) trong next-intl ở môi trường production?
- **#581** (`Senior`) — Làm thế nào để định kiểu cho các khóa dịch với TypeScript trong next-intl để tránh lỗi?
- **#582** (`Senior`) — Làm thế nào để xử lý múi giờ trong ứng dụng đa ngôn ngữ với next-intl?

---

## Câu hỏi & Câu trả lời nhanh

### #563. Trong ứng dụng Next.js 16 dùng next-intl, vai trò chính của file proxy.ts (trước đây là middleware.ts) là gì?
**Mức độ:** `Senior`

Từ Next.js 16, middleware được gọi là proxy và nằm trong proxy.ts. createMiddleware(routing) của next-intl được export từ file này: nó đọc tiền tố URL, cookie locale và header Accept-Language, rồi chuyển hướng hoặc rewrite đến locale tương ứng. Các thông điệp được tải riêng trong i18n/request.ts.

### #564. Với routing của next-intl, localePrefix: 'as-needed' thay đổi điều gì so với giá trị mặc định 'always'?
**Mức độ:** `Senior`

Với 'always', mọi URL đều mang locale của nó, như /en/about. Với 'as-needed', locale mặc định nằm ở /about và yêu cầu đến /en/about sẽ được chuyển hướng về đó, còn /de/about vẫn giữ tiền tố. Chế độ 'never' bỏ hẳn tiền tố và dựa vào cookie cùng header Accept-Language.

### #565. Sự khác biệt chính giữa useTranslations và getTranslations trong next-intl là gì?
**Mức độ:** `Senior`

Cả hai đều trả về cùng một hàm t. Hook không thể được gọi trong component async, vì vậy next-intl cung cấp các phiên bản có thể await như getTranslations. useTranslations vẫn hoạt động trong Server Components không async, nơi next-intl tự động cung cấp cách triển khai phù hợp với môi trường server.

### #566. Trong cấu hình next-intl hiện nay, các locale được hỗ trợ và locale mặc định được khai báo ở đâu?
**Mức độ:** `Senior`

Trong cấu hình App Router, routing được mô tả một lần bằng defineRouting({locales, defaultLocale}) trong i18n/routing.ts. Cùng đối tượng này được dùng cho createMiddleware trong proxy.ts và createNavigation. Khóa i18n của next.config.js thuộc về routing tích hợp sẵn của Pages Router và không được App Router sử dụng.

### #567. Cú pháp để sử dụng biến trong bản dịch next-intl là gì?
**Mức độ:** `Senior`

Các biến sử dụng cú pháp {variableName} trong các file JSON dịch. Ví dụ: "welcome": "Chào mừng {username}" sau đó t('welcome', {username: 'Alice'}). next-intl cũng hỗ trợ số nhiều với {count}, ngày/số được định dạng và rich text với các thẻ HTML. Các biến được tự động escape để ngăn XSS injection.

### #568. Làm thế nào để lấy locale hiện tại bên trong Server Component async với next-intl?
**Mức độ:** `Senior`

Trong Server Components async, getLocale() từ next-intl/server trả về locale được xác định bởi i18n/request.ts, thường lấy từ segment [locale]. Các hook như useLocale() không thể chạy trong component async, và từ Next.js 16, params là một promise không thể đọc đồng bộ.

### #569. Trong ứng dụng Next.js với next-intl, làm thế nào để cấu trúc các route để hỗ trợ nhiều locale?
**Mức độ:** `Senior`

Một segment động [locale] bao gồm tất cả các route, nên app/[locale]/about/page.tsx phục vụ /fr/about và /en/about từ cùng một file. Proxy chuyển hướng hoặc rewrite các yêu cầu sang URL có tiền tố, và Next.js cung cấp segment này qua promise params. generateStaticParams có thể render trước từng locale.

### #570. Làm thế nào để định dạng ngày theo locale hiện tại với next-intl?
**Mức độ:** `Senior`

Sử dụng helper format.dateTime() do next-intl cung cấp, dựa trên API Intl.DateTimeFormat native. Ví dụ: format.dateTime(new Date(), {dateStyle: 'long'}). next-intl tự động phát hiện locale hiện tại và áp dụng định dạng phù hợp (định dạng tiếng Pháp vs tiếng Anh, v.v.). Bạn cũng có thể tùy chỉnh các tùy chọn định dạng để kiểm soát chính xác cách hiển thị.

### #571. Làm thế nào để xử lý các bản dịch metadata (title, description) trong Next.js với next-intl?
**Mức độ:** `Senior`

Trong file layout.tsx hoặc page.tsx, export một hàm async generateMetadata() sử dụng getTranslations để lấy bản dịch phía server. Ví dụ: const t = await getTranslations('Metadata'); return {title: t('title')}. Cách tiếp cận này tạo metadata được bản địa hóa cho SEO mà không cần JavaScript phía client. Metadata được bao gồm trong HTML ban đầu cho các crawler.

### #572. Làm thế nào để tạo bộ chọn ngôn ngữ (language switcher) trong ứng dụng next-intl?
**Mức độ:** `Senior`

createNavigation(routing) trong i18n/navigation.ts trả về Link, useRouter và usePathname có nhận biết locale. Một switcher gọi router.replace(pathname, {locale}) hoặc render Link với prop locale, và URL sẽ có đúng tiền tố. Prop locale của next/link chỉ hoạt động với i18n của Pages Router.

### #573. Làm thế nào để xử lý số nhiều trong bản dịch next-intl?
**Mức độ:** `Senior`

next-intl sử dụng ICU Message Format cho số nhiều. Cú pháp là {count, plural, =0{không có mục} one{một mục} other{# mục}} trong file JSON. Sau đó sử dụng t('key', {count: value}) để nội suy. ICU Message Format tự động xử lý các quy tắc số nhiều theo locale (một số ngôn ngữ có nhiều hơn 2 dạng). Điều này mạnh mẽ hơn các khóa riêng biệt như items_one/items_other.

### #574. Làm thế nào để định dạng số với dấu phân cách hàng nghìn theo locale trong next-intl?
**Mức độ:** `Senior`

Sử dụng format.number() dựa trên Intl.NumberFormat. Ví dụ: format.number(1234567) sẽ hiển thị 1.234.567 bằng tiếng Pháp và 1,234,567 bằng tiếng Anh. Bạn có thể truyền các tùy chọn như {style: 'currency', currency: 'VND'} để định dạng tiền tệ. next-intl tự động phát hiện locale hiện tại và áp dụng các quy ước địa phương (dấu phân cách, số thập phân, ký hiệu tiền tệ).

### #575. Bản dịch được tổ chức theo namespace trong next-intl như thế nào cho dự án lớn?
**Mức độ:** `Senior`

Namespace là một khóa cấp cao nhất của đối tượng messages, như Auth hoặc Dashboard, và useTranslations('Auth') hoặc getTranslations('Auth') giới hạn phạm vi của t vào khóa đó. Có thể chia thông điệp ra nhiều file, nhưng i18n/request.ts phải import và gộp chúng lại; next-intl không tự tìm các file.

### #576. Làm thế nào để xử lý các bản dịch văn bản phong phú (rich text) với thẻ HTML trong next-intl?
**Mức độ:** `Senior`

Sử dụng t.rich() với các thẻ được định nghĩa trong JSON như <b>văn bản</b> rồi map sang các component React. Ví dụ: t.rich('welcome', {b: (chunks) => <strong>{chunks}</strong>}). Cách này cho phép chèn các liên kết, in đậm, nghiêng trong khi giữ bản dịch trong JSON. An toàn hơn dangerouslySetInnerHTML vì các component được kiểm soát và ngăn XSS.

### #577. Làm thế nào để tạo các thẻ link hreflang cho SEO đa ngôn ngữ trong Next.js với next-intl?
**Mức độ:** `Senior`

Trong generateMetadata(), trả về alternates.languages với một đối tượng ánh xạ mỗi locale với URL của nó. Ví dụ: alternates: {languages: {'fr': '/fr/about', 'en': '/en/about'}}. Next.js tự động tạo các thẻ <link rel='alternate' hreflang='fr' href='/fr/about' />. Các thẻ này cho các công cụ tìm kiếm biết về các phiên bản thay thế của trang, cải thiện SEO đa ngôn ngữ và tránh nội dung trùng lặp.

### #578. Làm thế nào để kích hoạt hỗ trợ RTL (phải sang trái) cho tiếng Ả Rập hoặc tiếng Do Thái trong next-intl?
**Mức độ:** `Senior`

Đặt dir trên phần tử html dựa theo locale, ví dụ dir={locale === 'ar' ? 'rtl' : 'ltr'}, và viết style bằng CSS logical properties như margin-inline-start để layout tự lật theo. next-intl xử lý thông điệp và định dạng; hướng văn bản do ứng dụng tự đảm nhận.

### #579. Cách nào giúp giữ các bản dịch next-intl ngoài client bundle trong ứng dụng App Router?
**Mức độ:** `Senior`

Server Components render văn bản đã dịch trên server và không gửi thông điệp nào đến trình duyệt. Chỉ Client Components mới cần thông điệp, và NextIntlClientProvider mặc định truyền tất cả, vì vậy chỉ nên đưa cho provider bao quanh các phần tương tác những namespace mà chúng sử dụng.

### #580. Làm thế nào để xử lý các bản dịch bị thiếu (missing translations) trong next-intl ở môi trường production?
**Mức độ:** `Senior`

Mặc định, next-intl ghi log lỗi và hiển thị namespace.key để trang vẫn hoạt động. getMessageFallback trong i18n/request.ts tùy chỉnh nội dung được hiển thị, và onError có thể báo cáo MISSING_MESSAGE đến dịch vụ giám sát. Các hàm này không được Client Components kế thừa; cần truyền chúng vào một NextIntlClientProvider phía client.

### #581. Làm thế nào để định kiểu cho các khóa dịch với TypeScript trong next-intl để tránh lỗi?
**Mức độ:** `Senior`

next-intl đọc kiểu thông qua module augmentation: declare module 'next-intl' với một interface AppConfig có trường Messages là typeof file JSON của locale mặc định được import. Khi đó t() tự động hoàn thành khóa và báo lỗi các khóa không tồn tại ngay lúc biên dịch. Từ next-intl 4, augmentation này không còn tác động đến phạm vi global nữa.

### #582. Làm thế nào để xử lý múi giờ trong ứng dụng đa ngôn ngữ với next-intl?
**Mức độ:** `Senior`

Sử dụng format.dateTime() với tùy chọn timeZone để chỉ định múi giờ. Ví dụ: format.dateTime(date, {timeZone: 'Asia/Ho_Chi_Minh', dateStyle: 'full'}). next-intl dựa trên Intl.DateTimeFormat tự động xử lý các chuyển đổi. Để hiển thị giờ địa phương của người dùng, lấy Intl.DateTimeFormat().resolvedOptions().timeZone phía client. Lưu ngày trong UTC trong cơ sở dữ liệu và chuyển đổi khi hiển thị theo locale và timezone.
