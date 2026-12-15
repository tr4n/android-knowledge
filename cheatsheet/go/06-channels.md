# 06. Channels

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#104** (`Junior`) — Channel trong Go là gì?
- **#105** (`Junior`) — Làm thế nào để tạo một unbuffered channel kiểu integer trong Go?
- **#106** (`Junior`) — Sự khác biệt chính giữa buffered và unbuffered channel là gì?
- **#107** (`Junior`) — Làm thế nào để tạo một buffered channel với dung lượng 10 phần tử?
- **#108** (`Junior`) — Làm thế nào để gửi một giá trị vào channel?
- **#109** (`Junior`) — Làm thế nào để nhận một giá trị từ channel?
- **#110** (`Junior`) — Điều gì xảy ra khi gửi vào một unbuffered channel mà không có bên nhận?
- **#111** (`Junior`) — Làm thế nào để đóng một channel trong Go?
- **#112** (`Junior`) — Làm thế nào để phát hiện một channel đã đóng khi nhận?
- **#113** (`Junior`) — Câu lệnh select trong Go làm gì?
- **#114** (`Junior`) — Vai trò của case default trong một select là gì?
- **#115** (`Junior`) — Làm thế nào để dùng range để lặp qua một channel?
- **#116** (`Junior`) — Điều gì xảy ra nếu ta không đóng channel và lặp bằng range?
- **#117** (`Junior`) — Điều gì xảy ra khi gửi vào một channel đã đóng?
- **#118** (`Junior`) — Giá trị nào được trả về khi nhận từ một channel đã đóng?
- **#119** (`Junior`) — Làm thế nào để triển khai timeout với select và time.After?
- **#120** (`Junior`) — Điều gì xảy ra khi gửi hoặc nhận trên một nil channel?
- **#121** (`Junior`) — Làm thế nào để tạo một channel một chiều trong Go?
- **#122** (`Junior`) — Dung lượng của một unbuffered channel là bao nhiêu?
- **#123** (`Junior`) — Làm thế nào để xả hoàn toàn một channel mà không bị chặn?
- **#124** (`Junior`) — len(ch) trả về gì cho một buffered channel?
- **#125** (`Junior`) — Thực hành tốt nhất để đóng một channel trong mẫu producer-consumer là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #104. Channel trong Go là gì?
**Mức độ:** `Junior`

Channel là một kiểu dữ liệu cho phép giao tiếp và đồng bộ hóa giữa các goroutine. Nó hoạt động như một đường dẫn có kiểu, cho phép gửi và nhận giá trị theo cách thread-safe. Hãy dùng channel để chia sẻ dữ liệu giữa các goroutine thay vì chia sẻ bộ nhớ trực tiếp.

### #105. Làm thế nào để tạo một unbuffered channel kiểu integer trong Go?
**Mức độ:** `Junior`

Một unbuffered channel được tạo bằng make(chan T) mà không chỉ định dung lượng. Nó chặn bên gửi cho đến khi bên nhận sẵn sàng, đảm bảo sự đồng bộ hóa nghiêm ngặt. Hãy dùng unbuffered channel cho các giao tiếp one-to-one cần đồng bộ hóa rõ ràng.

### #106. Sự khác biệt chính giữa buffered và unbuffered channel là gì?
**Mức độ:** `Junior`

Một unbuffered channel chặn bên gửi cho đến khi bên nhận sẵn sàng (đồng bộ hóa nghiêm ngặt), trong khi một buffered channel có thể lưu trữ giá trị tới dung lượng của nó trước khi chặn. Buffered channel tách rời các goroutine và cải thiện hiệu năng trong một số trường hợp, nhưng có thể che giấu các vấn đề về tương tranh. Dùng unbuffered để đồng bộ hóa, buffered để tăng thông lượng.

### #107. Làm thế nào để tạo một buffered channel với dung lượng 10 phần tử?
**Mức độ:** `Junior`

Một buffered channel được tạo bằng make(chan T, capacity), trong đó capacity là số lượng giá trị tối đa có thể lưu trữ trước khi chặn. Điều này cho phép gửi tới 10 giá trị mà không bị chặn, ngay cả khi không có bên nhận. Hãy dùng buffered channel để cải thiện thông lượng trong các kịch bản producer-consumer khi tốc độ khác nhau.

### #108. Làm thế nào để gửi một giá trị vào channel?
**Mức độ:** `Junior`

Toán tử mũi tên ch <- value gửi một giá trị vào channel. Đối với unbuffered channel, thao tác này chặn cho đến khi bên nhận sẵn sàng. Đối với buffered channel, nó chỉ chặn nếu buffer đầy. Việc gửi là thread-safe và không cần đồng bộ hóa bổ sung.

### #109. Làm thế nào để nhận một giá trị từ channel?
**Mức độ:** `Junior`

Toán tử mũi tên value := <-ch nhận một giá trị từ channel. Thao tác này chặn cho đến khi có giá trị khả dụng. Nếu channel đã đóng và rỗng, nó trả về zero value của kiểu đó. Hãy dùng dạng hai giá trị để phát hiện việc đóng channel.

### #110. Điều gì xảy ra khi gửi vào một unbuffered channel mà không có bên nhận?
**Mức độ:** `Junior`

Thao tác gửi sẽ chặn vô thời hạn (deadlock) cho đến khi một goroutine nhận sẵn sàng. Nếu không có bên nhận, chương trình có thể kết thúc với lỗi deadlock. Unbuffered channel đảm bảo sự đồng bộ hóa nghiêm ngặt giữa bên gửi và bên nhận. Luôn đảm bảo có bên nhận trước khi gửi vào một unbuffered channel.

### #111. Làm thế nào để đóng một channel trong Go?
**Mức độ:** `Junior`

Hàm built-in close(ch) đóng một channel, báo hiệu rằng sẽ không còn giá trị nào được gửi nữa. Sau khi đóng, các thao tác nhận trả về zero value ngay lập tức. Chỉ bên gửi mới nên đóng channel, không bao giờ là bên nhận. Đóng một channel đã đóng sẽ gây ra panic.

### #112. Làm thế nào để phát hiện một channel đã đóng khi nhận?
**Mức độ:** `Junior`

Dạng hai giá trị value, ok := <-ch trả về một giá trị boolean ok cho biết channel đang mở (true) hay đã đóng (false). Nếu ok là false, value chứa zero value của kiểu đó. Kỹ thuật này phân biệt một zero value hợp lệ với một zero value do đóng channel. Cần thiết để tránh xử lý dữ liệu không hợp lệ sau khi đóng.

### #113. Câu lệnh select trong Go làm gì?
**Mức độ:** `Junior`

Câu lệnh select cho phép chờ trên nhiều thao tác channel cùng lúc. Nó chặn cho đến khi một trong các case sẵn sàng, rồi thực thi case đó. Nếu nhiều case cùng sẵn sàng, select chọn ngẫu nhiên một case. Hãy dùng select để xử lý nhiều channel, triển khai timeout, hoặc kết hợp gửi và nhận.

### #114. Vai trò của case default trong một select là gì?
**Mức độ:** `Junior`

Case default thực thi ngay lập tức nếu không có case nào khác sẵn sàng, ngăn select bị chặn. Điều này cho phép triển khai các thao tác non-blocking trên channel. Hãy dùng default để kiểm tra trạng thái channel mà không cần chờ, hoặc để thực thi mã thay thế trong khi chờ. Không có default, select sẽ chặn cho đến khi một case sẵn sàng.

### #115. Làm thế nào để dùng range để lặp qua một channel?
**Mức độ:** `Junior`

Vòng lặp for value := range ch nhận lần lượt tất cả các giá trị từ channel cho đến khi nó đóng. Nó tự động kết thúc khi channel được đóng. Điều này tránh phải kiểm tra việc đóng thủ công bằng dạng hai giá trị. Hãy dùng range để tiêu thụ tất cả giá trị của channel một cách idiomatic và không có nguy cơ rò rỉ.

### #116. Điều gì xảy ra nếu ta không đóng channel và lặp bằng range?
**Mức độ:** `Junior`

Vòng lặp range chặn vô thời hạn chờ các giá trị mới và không bao giờ kết thúc. Điều này có thể gây deadlock nếu không có goroutine nào gửi thêm giá trị. Việc đóng channel để báo hiệu kết thúc gửi là rất quan trọng. Mẫu cổ điển là bên gửi đóng channel sau khi gửi tất cả giá trị.

### #117. Điều gì xảy ra khi gửi vào một channel đã đóng?
**Mức độ:** `Junior`

Gửi vào một channel đã đóng sẽ gây ra panic ngay lập tức. Đây là một lỗi lập trình phổ biến. Chỉ bên gửi mới nên đóng channel, và sau khi đóng, không nên thực hiện thao tác gửi nào. Hãy dùng một flag hoặc mẫu phối hợp để đảm bảo không có thao tác gửi nào xảy ra sau khi đóng.

### #118. Giá trị nào được trả về khi nhận từ một channel đã đóng?
**Mức độ:** `Junior`

Nhận từ một channel đã đóng sẽ trả về ngay zero value của kiểu đó (0 cho int, false cho bool, nil cho pointer, v.v.). Dạng hai giá trị cho phép phát hiện tình huống này. Một channel đã đóng không bao giờ chặn khi nhận, khác với một channel đang mở không có giá trị. Hãy dùng dạng hai giá trị để phân biệt zero value hợp lệ với channel đã đóng.

### #119. Làm thế nào để triển khai timeout với select và time.After?
**Mức độ:** `Junior`

Kết hợp select với time.After(duration) cho phép chờ trên một channel với timeout. time.After trả về một channel sẽ nhận một giá trị sau khoảng thời gian được chỉ định. Nếu case time.After kích hoạt trước, timeout đã đạt được. Hãy dùng mẫu này để tránh bị chặn vô thời hạn trên các thao tác mạng hoặc các thao tác dài khác.

### #120. Điều gì xảy ra khi gửi hoặc nhận trên một nil channel?
**Mức độ:** `Junior`

Gửi hoặc nhận trên một nil channel sẽ chặn mãi mãi vô thời hạn. Tính chất này hữu ích trong các select để vô hiệu hóa case một cách động. Ví dụ, đặt một channel thành nil sau khi đóng sẽ ngăn việc đọc lại nó trong một select. Hãy dùng kỹ thuật này để quản lý nhiều channel một cách thanh lịch mà không cần các điều kiện phức tạp.

### #121. Làm thế nào để tạo một channel một chiều trong Go?
**Mức độ:** `Junior`

Channel một chiều được khai báo bằng chan<- T (chỉ gửi) hoặc <-chan T (chỉ nhận). Chúng thường được dùng làm tham số hàm để hạn chế các thao tác có thể. Ví dụ, một hàm producer có thể trả về <-chan int để ngăn bên gọi gửi. Channel hai chiều có thể được chuyển đổi ngầm định thành một chiều, nhưng không ngược lại.

### #122. Dung lượng của một unbuffered channel là bao nhiêu?
**Mức độ:** `Junior`

Một unbuffered channel có dung lượng là 0. Nó không thể lưu trữ bất kỳ giá trị nào và buộc đồng bộ hóa trực tiếp giữa bên gửi và bên nhận. Hàm cap(ch) trả về 0 cho một unbuffered channel. Điều này đảm bảo một goroutine gửi luôn chờ một goroutine nhận sẵn sàng, đảm bảo sự phối hợp nghiêm ngặt.

### #123. Làm thế nào để xả hoàn toàn một channel mà không bị chặn?
**Mức độ:** `Junior`

Dùng một vòng lặp for với select và một case default cho phép xả một channel mà không bị chặn. Vòng lặp tiếp tục khi còn giá trị khả dụng, và case default thoát khỏi vòng lặp khi channel rỗng. Phương án thay thế: dùng for range nhưng điều này yêu cầu channel phải được đóng. Hãy dùng mẫu này để dọn sạch một channel trước khi tái sử dụng hoặc kết thúc.

### #124. len(ch) trả về gì cho một buffered channel?
**Mức độ:** `Junior`

Hàm len(ch) trả về số lượng giá trị hiện có trong buffer của channel, không phải tổng dung lượng của nó. Đối với unbuffered channel, len luôn trả về 0. Đối với buffered channel, len thay đổi giữa 0 và cap(ch). Cảnh báo: len(ch) có thể thay đổi giữa lúc gọi và lúc dùng kết quả trong ngữ cảnh tương tranh, vì vậy hãy dùng thận trọng.

### #125. Thực hành tốt nhất để đóng một channel trong mẫu producer-consumer là gì?
**Mức độ:** `Junior`

producer (bên gửi) phải đóng channel sau khi gửi tất cả giá trị, không bao giờ là consumer (bên nhận). Đóng ở phía producer báo hiệu kết thúc dữ liệu cho consumer. Nếu có nhiều producer, hãy dùng một mẫu phối hợp (WaitGroup + goroutine chuyên dụng) để đóng channel chỉ một lần sau khi tất cả producer hoàn thành. Đóng một channel hai lần sẽ gây ra panic.
