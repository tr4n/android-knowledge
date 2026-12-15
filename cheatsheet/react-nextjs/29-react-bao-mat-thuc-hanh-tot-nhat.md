# 29. React Bảo mật & Thực hành tốt nhất

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#583** (`Senior`) — Tại sao một Server Action trong Next.js phải kiểm tra xác thực ngay cả khi trang của nó đã kiểm tra?
- **#584** (`Senior`) — React bảo vệ chống tấn công XSS theo mặc định như thế nào?
- **#585** (`Senior`) — Tại sao dangerouslySetInnerHTML được coi là nguy hiểm trong React?
- **#586** (`Senior`) — Sự khác biệt chính giữa tấn công XSS Stored và Reflected là gì?
- **#587** (`Senior`) — Cách tiếp cận nào nên được ưu tiên để hiển thị HTML từ API bên ngoài trong React?
- **#588** (`Senior`) — Tại sao cần escape ký tự < khi render kết quả của JSON.stringify bên trong thẻ script?
- **#589** (`Senior`) — Tại sao các sự kiện inline như onclick lại nguy hiểm trong HTML bên ngoài?
- **#590** (`Senior`) — Cơ chế kiểm tra tích hợp nào giúp bảo vệ Server Action của Next.js chống lại CSRF?
- **#591** (`Senior`) — CSRF token hoạt động như thế nào để bảo vệ chống tấn công CSRF?
- **#592** (`Senior`) — Thuộc tính cookie nào giúp bảo vệ chống tấn công CSRF?
- **#593** (`Senior`) — Đánh đổi chính của CSP dựa trên nonce trong ứng dụng Next.js App Router là gì?
- **#594** (`Senior`) — Thêm 'strict-dynamic' vào script-src dựa trên nonce sẽ thay đổi điều gì?
- **#595** (`Senior`) — Cách triển khai CSP dựa trên nonce cho các script inline như thế nào?
- **#596** (`Senior`) — Vai trò của thuộc tính HttpOnly trên một session cookie là gì?
- **#597** (`Senior`) — Tại sao việc lưu trữ JWT token trong localStorage có thể rủi ro?
- **#598** (`Senior`) — Thêm import 'server-only' vào một module truy cập dữ liệu đảm bảo điều gì?
- **#599** (`Senior`) — Cách kiểm tra lỗ hổng bảo mật trong các phụ thuộc npm của dự án React như thế nào?
- **#600** (`Senior`) — Tấn công supply chain trong hệ sinh thái npm là gì?
- **#601** (`Senior`) — Security header nào ngăn trình duyệt hiển thị trang trong một iframe?
- **#602** (`Senior`) — Mục đích của header Strict-Transport-Security (HSTS) là gì?
- **#603** (`Senior`) — Trong ứng dụng Next.js App Router, làm sao giữ bí mật API của bên thứ ba không bị lộ ra trình duyệt?
- **#604** (`Senior`) — Cách tiếp cận nào cho phép phát hiện và chặn các injection trong đầu vào người dùng?

---

## Câu hỏi & Câu trả lời nhanh

### #583. Tại sao một Server Action trong Next.js phải kiểm tra xác thực ngay cả khi trang của nó đã kiểm tra?
**Mức độ:** `Senior`

Server Action là một điểm vào riêng biệt: khi đã được export, nó có thể được truy cập qua một yêu cầu POST trực tiếp, không chỉ qua UI render nó. Một redirect trong trang chỉ kiểm soát những gì được hiển thị, vì vậy mỗi action phải tự xác minh phiên và kiểm tra người dùng có quyền thao tác trên tài nguyên được nhắm tới hay không.

### #584. React bảo vệ chống tấn công XSS theo mặc định như thế nào?
**Mức độ:** `Senior`

React escape mọi giá trị được chèn qua JSX, nên một chuỗi chứa thẻ được render thành văn bản thay vì được phân tích thành HTML, và markup bị chèn vào không bao giờ đi vào DOM dưới dạng phần tử. Bảo vệ này không áp dụng cho HTML thô được truyền vào dangerouslySetInnerHTML hoặc thao tác DOM trực tiếp, vốn bỏ qua React và cần được sanitize.

### #585. Tại sao dangerouslySetInnerHTML được coi là nguy hiểm trong React?
**Mức độ:** `Senior`

Thuộc tính này bỏ qua bảo vệ XSS gốc của React bằng cách chèn HTML thô trực tiếp vào DOM mà không escape. Nếu nội dung đến từ nguồn không đáng tin cậy hoặc API bên ngoài, nó có thể chứa JavaScript độc hại sẽ được thực thi. Tên rõ ràng dangerouslySetInnerHTML buộc các nhà phát triển nhận thức rõ ràng về rủi ro bảo mật và triển khai sanitization phù hợp với các thư viện như DOMPurify.

### #586. Sự khác biệt chính giữa tấn công XSS Stored và Reflected là gì?
**Mức độ:** `Senior`

Stored XSS lưu trữ mã độc hại trong cơ sở dữ liệu của máy chủ và ảnh hưởng đến tất cả người dùng xem tài nguyên bị nhiễm, trong khi Reflected XSS thực thi script ngay lập tức qua URL mà không có tính bền vững. Stored XSS thường nguy hiểm hơn vì cuộc tấn công là vĩnh viễn và tự động, có thể ảnh hưởng đến hàng nghìn người dùng. Reflected yêu cầu nạn nhân nhấp vào một liên kết độc hại cụ thể, giới hạn phạm vi nhưng tạo điều kiện cho các cuộc tấn công phishing có mục tiêu.

### #587. Cách tiếp cận nào nên được ưu tiên để hiển thị HTML từ API bên ngoài trong React?
**Mức độ:** `Senior`

Sử dụng thư viện sanitization như DOMPurify trước khi hiển thị HTML đảm bảo tất cả mã độc hại bị xóa trong khi bảo tồn nội dung hợp lệ. DOMPurify phân tích HTML và loại bỏ các thuộc tính nguy hiểm, script và sự kiện inline. Cách tiếp cận này kết hợp sự linh hoạt để hiển thị nội dung phong phú với bảo mật cần thiết để bảo vệ chống tấn công XSS, không giống dangerouslySetInnerHTML một mình trực tiếp lộ ứng dụng.

### #588. Tại sao cần escape ký tự < khi render kết quả của JSON.stringify bên trong thẻ script?
**Mức độ:** `Senior`

JSON.stringify escape dấu nháy để kết quả vẫn là JSON hợp lệ, nhưng không sanitize HTML: một trường chứa thẻ có thể bị dùng để chèn XSS khi chuỗi được ghi vào trang. Thay mọi ký tự < bằng chuỗi escape unicode của nó sẽ loại bỏ các thẻ đó khỏi payload trong khi dữ liệu sau khi parse vẫn y hệt.

### #589. Tại sao các sự kiện inline như onclick lại nguy hiểm trong HTML bên ngoài?
**Mức độ:** `Senior`

Các sự kiện inline cho phép thực thi JavaScript tùy ý mà không cần dùng thẻ script, bỏ qua một số bảo vệ XSS cơ bản. Kẻ tấn công có thể chèn mã độc hại qua các thuộc tính như onclick, onerror hoặc onload sẽ thực thi khi tương tác hoặc tải phần tử. Các thư viện sanitization hiện đại như DOMPurify tự động xóa các thuộc tính nguy hiểm này, nhưng sự hiện diện của chúng trong HTML chưa xử lý là một vector tấn công quan trọng.

### #590. Cơ chế kiểm tra tích hợp nào giúp bảo vệ Server Action của Next.js chống lại CSRF?
**Mức độ:** `Senior`

Server Action chỉ chấp nhận POST, và Next.js còn so sánh header Origin với header Host (hoặc X-Forwarded-Host), hủy yêu cầu khi chúng khác nhau. Khi đứng sau reverse proxy, các host đáng tin cậy bổ sung được khai báo bằng tùy chọn experimental.serverActions.allowedOrigins.

### #591. CSRF token hoạt động như thế nào để bảo vệ chống tấn công CSRF?
**Mức độ:** `Senior`

CSRF token là các giá trị ngẫu nhiên duy nhất được tạo bởi máy chủ và gắn với phiên người dùng. Token được bao gồm trong mỗi biểu mẫu hoặc yêu cầu nhạy cảm và phải được gửi trở lại máy chủ để xác thực. Kẻ tấn công bên ngoài không thể biết token này vì không có quyền truy cập vào trang hợp lệ, khiến việc tạo các yêu cầu giả mạo hợp lệ là không thể. Bảo vệ này dựa vào việc token thay đổi mỗi phiên và không thể đoán được.

### #592. Thuộc tính cookie nào giúp bảo vệ chống tấn công CSRF?
**Mức độ:** `Senior`

Thuộc tính SameSite kiểm soát việc cookie có được gửi trong các yêu cầu cross-site hay không. Với SameSite=Strict, cookie chỉ được gửi cho các yêu cầu từ cùng trang, chặn tấn công CSRF. SameSite=Lax cung cấp bảo vệ một phần bằng cách cho phép một số yêu cầu GET cấp cao nhất. Bảo vệ trình duyệt gốc này bổ sung hiệu quả cho CSRF token bằng cách ngăn chặn gửi tự động session cookie trong các yêu cầu giả mạo từ các trang bên thứ ba.

### #593. Đánh đổi chính của CSP dựa trên nonce trong ứng dụng Next.js App Router là gì?
**Mức độ:** `Senior`

Next.js chèn nonce trong quá trình render phía server bằng cách đọc nó từ header CSP được thiết lập trong proxy. Một trang được tạo lúc build không có yêu cầu nào, nên không thể mang một nonce mới. Vì vậy CSP dựa trên nonce buộc phải render động, điều này vô hiệu hóa tối ưu hóa tĩnh và ISR, đồng thời mặc định ngăn cache CDN.

### #594. Thêm 'strict-dynamic' vào script-src dựa trên nonce sẽ thay đổi điều gì?
**Mức độ:** `Senior`

Với 'strict-dynamic', sự tin cậy được trao cho một script thông qua nonce hoặc hash của nó sẽ lan truyền sang các script mà nó tải, nên một loader có nonce có thể thêm script khác lúc runtime. Trên các trình duyệt hỗ trợ, allowlist host, 'self' và 'unsafe-inline' khi đó bị bỏ qua, nên markup bị chèn vào không thể chạy mã nếu không có nonce.

### #595. Cách triển khai CSP dựa trên nonce cho các script inline như thế nào?
**Mức độ:** `Senior`

Nonce là giá trị ngẫu nhiên duy nhất được tạo ra với mỗi yêu cầu và được thêm vào cả header CSP script-src và thuộc tính nonce của các thẻ script được phép. Chỉ các script có nonce đúng mới được thực thi, chặn bất kỳ script được chèn vào nào không có giá trị này. Cách tiếp cận này cho phép inline script hợp lệ trong khi duy trì bảo vệ XSS mạnh mẽ, vì kẻ tấn công không thể đoán nonce thay đổi theo từng trang.

### #596. Vai trò của thuộc tính HttpOnly trên một session cookie là gì?
**Mức độ:** `Senior`

Thuộc tính HttpOnly ngăn JavaScript truy cập cookie qua document.cookie, bảo vệ session token khỏi bị đánh cắp qua XSS. Ngay cả khi kẻ tấn công thành công chèn mã độc vào trang, chúng không thể đọc cookie HttpOnly để gửi đến máy chủ bên ngoài. Bảo vệ này rất cần thiết cho các cookie xác thực vì nó hạn chế đáng kể tác động của lỗ hổng XSS bằng cách làm cho việc rò rỉ thông tin xác thực trực tiếp là không thể.

### #597. Tại sao việc lưu trữ JWT token trong localStorage có thể rủi ro?
**Mức độ:** `Senior`

Bất kỳ script nào chạy trên trang đều có thể đọc localStorage, nên chỉ một lỗ hổng XSS cũng đủ để kẻ tấn công đọc token và gửi nó đến máy chủ của chúng, nơi token có thể được tái sử dụng bên ngoài trình duyệt của nạn nhân. Với thông tin xác thực phiên, hãy ưu tiên cookie do server thiết lập với các thuộc tính hạn chế, hoặc một backend for frontend giữ token ở phía server.

### #598. Thêm import 'server-only' vào một module truy cập dữ liệu đảm bảo điều gì?
**Mức độ:** `Senior`

Gói server-only đánh dấu một module là mã server: nếu một Client Component import nó, trực tiếp hoặc thông qua module khác, quá trình build sẽ thất bại. Điều này bắt được những sai sót có thể đưa logic server xuống trình duyệt hoặc âm thầm biến các biến môi trường riêng tư thành chuỗi rỗng. Đây là một lớp bảo vệ, không phải cơ chế kiểm soát truy cập.

### #599. Cách kiểm tra lỗ hổng bảo mật trong các phụ thuộc npm của dự án React như thế nào?
**Mức độ:** `Senior`

Lệnh npm audit phân tích dự án và các phụ thuộc của nó để xác định các lỗ hổng đã biết trong cơ sở dữ liệu CVE. Nó tạo báo cáo chi tiết với các mức độ nghiêm trọng và các phiên bản đã sửa có sẵn. Để tự động hóa việc sửa chữa, npm audit fix áp dụng các bản cập nhật tương thích. Bổ sung bằng các công cụ như Snyk hoặc Dependabot cung cấp giám sát liên tục và cảnh báo tự động. Thực hành này rất cần thiết vì các lỗ hổng trong phụ thuộc là vector tấn công quan trọng.

### #600. Tấn công supply chain trong hệ sinh thái npm là gì?
**Mức độ:** `Senior`

Tấn công supply chain xâm phạm một phụ thuộc hợp lệ, chẳng hạn qua tài khoản người duy trì bị chiếm đoạt hoặc một bản cập nhật độc hại, khiến mọi dự án cài đặt nó đều chạy mã của kẻ tấn công. Lockfile, cố định phiên bản, rà soát install script và theo dõi các cảnh báo bảo mật giúp giảm rủi ro.

### #601. Security header nào ngăn trình duyệt hiển thị trang trong một iframe?
**Mức độ:** `Senior`

Header X-Frame-Options kiểm soát liệu một trang có thể được hiển thị trong frame, iframe hoặc object hay không. Giá trị DENY hoàn toàn chặn việc đóng khung, bảo vệ chống tấn công clickjacking nơi kẻ tấn công phủ lên trang hợp lệ trong một iframe vô hình để đánh lừa người dùng. SAMEORIGIN chỉ cho phép đóng khung bởi cùng tên miền. Header này đang dần được thay thế bởi chỉ thị frame-ancestors của CSP cung cấp kiểm soát chi tiết hơn.

### #602. Mục đích của header Strict-Transport-Security (HSTS) là gì?
**Mức độ:** `Senior`

Header HSTS buộc trình duyệt luôn sử dụng HTTPS để giao tiếp với tên miền, ngay cả khi người dùng gõ http:// hoặc nhấp vào một liên kết không bảo mật. Sau khi nhận được, trình duyệt ghi nhớ chỉ thị này trong thời gian được chỉ định trong max-age và từ chối tất cả các kết nối HTTP. Điều này bảo vệ chống tấn công SSL downgrade và man-in-the-middle cố gắng chặn lưu lượng bằng cách buộc kết nối không được mã hóa. Tùy chọn includeSubDomains mở rộng bảo vệ đến tất cả các subdomain.

### #603. Trong ứng dụng Next.js App Router, làm sao giữ bí mật API của bên thứ ba không bị lộ ra trình duyệt?
**Mức độ:** `Senior`

Các biến không có tiền tố NEXT_PUBLIC_ chỉ tồn tại trong môi trường Node.js, nên mã server có thể dùng chúng một cách an toàn. Các biến có tiền tố được nhúng trực tiếp vào client bundle lúc build, và props truyền cho Client Component được serialize vào RSC payload gửi đến trình duyệt, nên cả hai cách đều làm lộ bí mật.

### #604. Cách tiếp cận nào cho phép phát hiện và chặn các injection trong đầu vào người dùng?
**Mức độ:** `Senior`

Xác thực phía server với các schema nghiêm ngặt và sanitization là cần thiết vì xác thực client có thể bị bỏ qua. Sử dụng các thư viện như Zod hoặc Yup để xác định các ràng buộc về kiểu, độ dài và định dạng. Áp dụng nguyên tắc danh sách trắng bằng cách chỉ cho phép các ký tự được mong đợi thay vì chặn những ký tự nguy hiểm. Với dữ liệu được lưu trữ, sử dụng các truy vấn được tham số hóa với Prisma bảo vệ chống SQL injection. Xác thực nhiều lớp client-server cung cấp bảo vệ tốt nhất.
