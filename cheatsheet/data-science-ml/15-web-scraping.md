# 15. Web Scraping

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#292** (`Mid-level`) — Thư viện Python nào thường được sử dụng để thực hiện các yêu cầu HTTP trước khi phân tích nội dung HTML?
- **#293** (`Mid-level`) — Vai trò chính của BeautifulSoup trong một dự án web scraping là gì?
- **#294** (`Mid-level`) — Phương thức BeautifulSoup nào tìm tất cả các phần tử khớp với một tiêu chí nhất định?
- **#295** (`Mid-level`) — Cách chỉ định header User-Agent tùy chỉnh khi thực hiện yêu cầu với requests?
- **#296** (`Mid-level`) — Thuộc tính nào của đối tượng Response trả về nội dung HTML dưới dạng văn bản?
- **#297** (`Mid-level`) — Cú pháp đúng để chọn tất cả các phần tử có một lớp CSS cụ thể bằng BeautifulSoup là gì?
- **#298** (`Mid-level`) — Phương thức BeautifulSoup nào cho phép sử dụng bộ chọn CSS như trong JavaScript?
- **#299** (`Mid-level`) — Tệp tiêu chuẩn nào cho scraper biết những trang nào không nên truy cập trên một trang web?
- **#300** (`Mid-level`) — Thư viện Python nào cho phép sử dụng biểu thức XPath để phân tích HTML?
- **#301** (`Mid-level`) — Làm thế nào để lấy giá trị của một thuộc tính HTML (ví dụ: href của một liên kết) với BeautifulSoup?
- **#302** (`Mid-level`) — Phương pháp tốt nhất để tránh làm quá tải máy chủ khi scraping nhiều trang là gì?
- **#303** (`Mid-level`) — Khi nào nên sử dụng REST API thay vì scraping một trang web?
- **#304** (`Mid-level`) — Làm thế nào để xử lý phân trang khi scraping một trang web hiển thị kết quả trên nhiều trang?
- **#305** (`Mid-level`) — Lợi ích của việc sử dụng requests.Session() để scraping nhiều trang từ cùng một trang web là gì?
- **#306** (`Mid-level`) — Thư viện Python nào cho phép scraping các trang web có nội dung JavaScript động?
- **#307** (`Mid-level`) — Làm thế nào để xử lý đúng các lỗi HTTP (404, 500, v.v.) khi scraping với requests?
- **#308** (`Mid-level`) — Biểu thức XPath nào chọn tất cả các phần tử có thuộc tính chứa một giá trị cụ thể?
- **#309** (`Mid-level`) — Chiến lược nào làm cho scraper bền vững hơn trước những thay đổi trong cấu trúc HTML của một trang web?

---

## Câu hỏi & Câu trả lời nhanh

### #292. Thư viện Python nào thường được sử dụng để thực hiện các yêu cầu HTTP trước khi phân tích nội dung HTML?
**Mức độ:** `Mid-level`

Thư viện requests là tiêu chuẩn trong Python để thực hiện các yêu cầu HTTP một cách đơn giản và trực quan. Nó cho phép thực hiện các yêu cầu GET, POST và các động từ HTTP khác với API rõ ràng. BeautifulSoup không thực hiện các yêu cầu HTTP, nó chỉ phân tích HTML sau khi được lấy về.

### #293. Vai trò chính của BeautifulSoup trong một dự án web scraping là gì?
**Mức độ:** `Mid-level`

BeautifulSoup là một thư viện phân tích HTML/XML cho phép điều hướng, tìm kiếm và trích xuất dữ liệu từ một tài liệu HTML. Nó tạo ra một cây tài liệu giúp dễ dàng tìm kiếm các phần tử thông qua các phương thức như find() và find_all(). Nó không thực hiện các yêu cầu HTTP.

### #294. Phương thức BeautifulSoup nào tìm tất cả các phần tử khớp với một tiêu chí nhất định?
**Mức độ:** `Mid-level`

Phương thức find_all() trả về một danh sách tất cả các phần tử khớp với tiêu chí được chỉ định (tag, thuộc tính, lớp, v.v.). Phương thức find() chỉ trả về phần tử khớp đầu tiên. select() sử dụng bộ chọn CSS và select_one() trả về một phần tử duy nhất với bộ chọn CSS.

### #295. Cách chỉ định header User-Agent tùy chỉnh khi thực hiện yêu cầu với requests?
**Mức độ:** `Mid-level`

Để chỉ định User-Agent tùy chỉnh với requests, hãy truyền một dictionary headers chứa khóa User-Agent. Điều này cho phép mô phỏng một trình duyệt thực và tránh bị chặn bởi các trang web lọc bot. Tham số user_agent trực tiếp không tồn tại trong requests.

### #296. Thuộc tính nào của đối tượng Response trả về nội dung HTML dưới dạng văn bản?
**Mức độ:** `Mid-level`

Thuộc tính .text trả về nội dung phản hồi được giải mã dưới dạng văn bản (chuỗi), lý tưởng cho HTML. Thuộc tính .content trả về byte thô, hữu ích cho các tệp nhị phân. Phương thức .json() phân tích trực tiếp thành JSON nếu nội dung ở định dạng JSON.

### #297. Cú pháp đúng để chọn tất cả các phần tử có một lớp CSS cụ thể bằng BeautifulSoup là gì?
**Mức độ:** `Mid-level`

Để tìm kiếm theo lớp CSS với BeautifulSoup, sử dụng tham số class_ (có dấu gạch dưới) vì class là từ khóa được dành riêng trong Python. Cú pháp find_all('div', class_='product') tìm tất cả các div có lớp product. Đối số attrs cũng cho phép tìm kiếm này.

### #298. Phương thức BeautifulSoup nào cho phép sử dụng bộ chọn CSS như trong JavaScript?
**Mức độ:** `Mid-level`

Phương thức select() cho phép sử dụng các bộ chọn CSS tiêu chuẩn như trong JavaScript hoặc jQuery. Ví dụ soup.select('div.product > span.price') sử dụng cú pháp tương tự document.querySelectorAll(). Thường ngắn gọn hơn find_all() cho các lựa chọn phức tạp.

### #299. Tệp tiêu chuẩn nào cho scraper biết những trang nào không nên truy cập trên một trang web?
**Mức độ:** `Mid-level`

Tệp robots.txt là một tiêu chuẩn web cho phép chủ sở hữu trang web chỉ ra phần nào của trang web không nên được crawl bởi bot. Tôn trọng tệp này là một thực hành tốt về đạo đức và pháp lý. Nó luôn được đặt ở thư mục gốc của trang web (example.com/robots.txt).

### #300. Thư viện Python nào cho phép sử dụng biểu thức XPath để phân tích HTML?
**Mức độ:** `Mid-level`

lxml là một thư viện mạnh mẽ để phân tích XML và HTML hỗ trợ biểu thức XPath nguyên bản. BeautifulSoup không hỗ trợ XPath trực tiếp nhưng có thể sử dụng lxml làm parser. XPath cung cấp khả năng lựa chọn nâng cao hơn các bộ chọn CSS.

### #301. Làm thế nào để lấy giá trị của một thuộc tính HTML (ví dụ: href của một liên kết) với BeautifulSoup?
**Mức độ:** `Mid-level`

Với BeautifulSoup, các phần tử hoạt động như từ điển để truy cập các thuộc tính. Cú pháp element['href'] hoặc element.get('href') cho phép lấy giá trị của một thuộc tính. Phương thức get() được ưu tiên vì nó trả về None thay vì ném ngoại lệ nếu thuộc tính không tồn tại.

### #302. Phương pháp tốt nhất để tránh làm quá tải máy chủ khi scraping nhiều trang là gì?
**Mức độ:** `Mid-level`

Thêm độ trễ giữa mỗi yêu cầu (giới hạn tốc độ) với time.sleep() là điều cần thiết để không làm quá tải máy chủ đích. Điều này cũng ngăn chặn việc bị chặn bởi các biện pháp bảo vệ chống bot. Độ trễ từ 1 đến 5 giây thường được khuyến nghị cho việc scraping có trách nhiệm.

### #303. Khi nào nên sử dụng REST API thay vì scraping một trang web?
**Mức độ:** `Mid-level`

REST API luôn được ưu tiên hơn scraping khi có sẵn vì nó cung cấp dữ liệu có cấu trúc (JSON), ổn định hơn (hợp đồng giao diện), nhanh hơn và an toàn hơn về mặt pháp lý. Scraping nên là phương án cuối cùng khi không có API.

### #304. Làm thế nào để xử lý phân trang khi scraping một trang web hiển thị kết quả trên nhiều trang?
**Mức độ:** `Mid-level`

Để xử lý phân trang, hãy xác định mẫu URL (thường là ?page=N hoặc /page/N) và lặp qua tất cả các trang. Một cách tiếp cận khác là phát hiện liên kết 'trang tiếp theo' và theo dõi nó cho đến khi nó không còn tồn tại. Điều quan trọng là thêm độ trễ giữa các trang.

### #305. Lợi ích của việc sử dụng requests.Session() để scraping nhiều trang từ cùng một trang web là gì?
**Mức độ:** `Mid-level`

requests.Session() duy trì cookies, headers và các tham số kết nối giữa các yêu cầu. Điều này cải thiện hiệu suất (tái sử dụng kết nối TCP) và duy trì trạng thái phiên như một trình duyệt thực, hữu ích cho các trang web yêu cầu xác thực.

### #306. Thư viện Python nào cho phép scraping các trang web có nội dung JavaScript động?
**Mức độ:** `Mid-level`

Selenium hoặc Playwright cho phép tự động hóa một trình duyệt thực thi JavaScript. Điều này cần thiết cho các trang SPA (Single Page Application) hoặc các trang tải nội dung qua AJAX. requests và BeautifulSoup không thể thực thi JavaScript.

### #307. Làm thế nào để xử lý đúng các lỗi HTTP (404, 500, v.v.) khi scraping với requests?
**Mức độ:** `Mid-level`

Phương thức response.raise_for_status() ném ngoại lệ HTTPError nếu mã trạng thái cho thấy lỗi (4xx hoặc 5xx). Kết hợp với khối try/except, điều này cho phép xử lý các lỗi đúng cách. Việc kiểm tra status_code thủ công cũng hợp lệ nhưng dài dòng hơn.

### #308. Biểu thức XPath nào chọn tất cả các phần tử có thuộc tính chứa một giá trị cụ thể?
**Mức độ:** `Mid-level`

Trong XPath, hàm contains() cho phép tìm kiếm một chuỗi con trong một thuộc tính. Cú pháp //*[contains(@class, 'product')] chọn tất cả các phần tử có thuộc tính class chứa 'product'. Điều này hữu ích khi một phần tử có nhiều lớp CSS.

### #309. Chiến lược nào làm cho scraper bền vững hơn trước những thay đổi trong cấu trúc HTML của một trang web?
**Mức độ:** `Mid-level`

Sử dụng nhiều bộ chọn dự phòng (fallback) và các bộ chọn ít cụ thể hơn làm cho scraper bền vững hơn. Ví dụ, tìm kiếm theo thuộc tính data-* hoặc nội dung văn bản thay vì cấu trúc chính xác. Các bài kiểm tra tự động cũng cảnh báo khi trang web thay đổi.
