# 02. API lõi Node.js

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#21** (`Junior`) — Phương thức nào của module fs cho phép đọc một file một cách bất đồng bộ?
- **#22** (`Junior`) — Sự khác biệt chính giữa path.join() và path.resolve() là gì?
- **#23** (`Junior`) — Dùng flag nào với fs.writeFile() để thêm nội dung mà không ghi đè lên file?
- **#24** (`Junior`) — Phương thức nào của module path chuẩn hóa đường dẫn bằng cách phân giải các đoạn . và ..?
- **#25** (`Junior`) — Làm thế nào để tạo một thư mục và tất cả các thư mục cha còn thiếu của nó bằng fs?
- **#26** (`Junior`) — Dùng phương thức nào để lắng nghe một sự kiện chỉ một lần với EventEmitter?
- **#27** (`Junior`) — Tín hiệu POSIX nào được gửi theo mặc định khi nhấn Ctrl+C trong terminal?
- **#28** (`Junior`) — Làm thế nào để truy cập các đối số dòng lệnh trong Node.js?
- **#29** (`Junior`) — Thuộc tính nào của process.env chứa chế độ thực thi (production, development)?
- **#30** (`Junior`) — Làm thế nào để lấy thư mục làm việc hiện tại của tiến trình Node.js?
- **#31** (`Junior`) — Bốn loại stream chính trong Node.js là gì?
- **#32** (`Junior`) — Phương thức nào cho phép kết nối một readable stream với một writable stream?
- **#33** (`Junior`) — Lắng nghe sự kiện nào để biết một readable stream không còn dữ liệu?
- **#34** (`Junior`) — Làm thế nào để xử lý backpressure khi ghi vào một writable stream?
- **#35** (`Junior`) — Chế độ stream nào đọc dữ liệu tự động mà không cần gọi read()?
- **#36** (`Junior`) — Làm thế nào để chuyển một Buffer thành chuỗi với một encoding cụ thể?
- **#37** (`Junior`) — Phương thức nào của child_process cho phép thực thi một lệnh shell và bắt đầu ra của nó?
- **#38** (`Junior`) — Làm thế nào để tạo một tiến trình con Node.js với giao tiếp IPC?
- **#39** (`Junior`) — Phương thức nào của module os trả về tải CPU trung bình của hệ thống?
- **#40** (`Junior`) — Làm thế nào để lấy lượng bộ nhớ trống còn lại bằng module os?
- **#41** (`Junior`) — Module nào cho phép tạo các thread thực sự trong Node.js?
- **#42** (`Junior`) — Làm thế nào để giao tiếp giữa một worker thread và thread chính?
- **#43** (`Junior`) — Tùy chọn nào của fs.createReadStream() xác định kích thước bộ đệm nội bộ?
- **#44** (`Junior`) — Phương thức nào của module events cho phép giới hạn số lượng listener trên một EventEmitter?
- **#45** (`Junior`) — Làm thế nào để buộc kết thúc ngay lập tức một tiến trình Node.js với một mã thoát?

---

## Câu hỏi & Câu trả lời nhanh

### #21. Phương thức nào của module fs cho phép đọc một file một cách bất đồng bộ?
**Mức độ:** `Junior`

fs.readFile() đọc toàn bộ file một cách bất đồng bộ và trả về nội dung của nó trong một callback. Phương thức fs.read() tồn tại nhưng làm việc với file descriptor cho các lần đọc một phần. fs.readFileSync() là phiên bản đồng bộ. API bất đồng bộ này tránh chặn event loop trong các thao tác I/O tốn kém.

### #22. Sự khác biệt chính giữa path.join() và path.resolve() là gì?
**Mức độ:** `Junior`

path.join() chỉ đơn giản nối các đoạn đường dẫn, trong khi path.resolve() phân giải các đường dẫn thành một đường dẫn tuyệt đối từ thư mục hiện tại. Ví dụ, path.join('a', 'b') trả về 'a/b', còn path.resolve('a', 'b') trả về một đường dẫn tuyệt đối hoàn chỉnh như /current/dir/a/b. Hãy dùng path.resolve() để có được đường dẫn tuyệt đối được đảm bảo.

### #23. Dùng flag nào với fs.writeFile() để thêm nội dung mà không ghi đè lên file?
**Mức độ:** `Junior`

Flag 'a' (append) mở file ở chế độ thêm vào, giữ nguyên nội dung hiện có và thêm vào cuối. Flag mặc định 'w' (write) ghi đè lên file. Còn có các flag khác như 'r' (read), 'wx' (write exclusive), v.v. Các flag được kế thừa từ hệ thống POSIX và kiểm soát chi tiết hành vi mở file.

### #24. Phương thức nào của module path chuẩn hóa đường dẫn bằng cách phân giải các đoạn . và ..?
**Mức độ:** `Junior`

path.normalize() phân giải các đoạn tương đối . (thư mục hiện tại) và .. (thư mục cha) để tạo ra một đường dẫn chuẩn tắc. Ví dụ, path.normalize('/foo/bar/../baz') trả về '/foo/baz'. Phương thức này cũng loại bỏ các dấu gạch chéo kép. Hãy dùng hàm này để làm sạch đường dẫn trước khi xử lý.

### #25. Làm thế nào để tạo một thư mục và tất cả các thư mục cha còn thiếu của nó bằng fs?
**Mức độ:** `Junior`

Tùy chọn { recursive: true } với fs.mkdir() tự động tạo tất cả các thư mục cha còn thiếu, tương tự như mkdir -p trong bash. Nếu không có tùy chọn này, một lỗi sẽ được ném ra nếu thư mục cha không tồn tại. Tính năng này được thêm vào trong Node.js 10.12.0 và đơn giản hóa đáng kể việc tạo các cấu trúc thư mục phức tạp.

### #26. Dùng phương thức nào để lắng nghe một sự kiện chỉ một lần với EventEmitter?
**Mức độ:** `Junior`

once() đăng ký một listener tự động vô hiệu hóa sau lần phát đầu tiên của sự kiện. Điều này tương đương với việc gọi on() rồi gọi removeListener() thủ công trong callback. Phương thức này tránh rò rỉ bộ nhớ do các listener bị quên trên các sự kiện một lần như 'connection' hoặc 'error'.

### #27. Tín hiệu POSIX nào được gửi theo mặc định khi nhấn Ctrl+C trong terminal?
**Mức độ:** `Junior`

SIGINT (interrupt) được gửi khi nhấn Ctrl+C và có thể được chặn bằng process.on('SIGINT', handler) để thực hiện tắt máy êm (graceful shutdown). SIGTERM là tín hiệu kết thúc tiêu chuẩn được các hệ thống quản lý tiến trình sử dụng. SIGKILL không thể bị chặn và buộc kết thúc ngay lập tức. Xử lý đúng các tín hiệu này là điều cốt yếu đối với các ứng dụng production.

### #28. Làm thế nào để truy cập các đối số dòng lệnh trong Node.js?
**Mức độ:** `Junior`

process.argv là một mảng chứa các đối số dòng lệnh. Hai phần tử đầu tiên luôn là đường dẫn đến tệp thực thi Node và tệp script được chạy. Đối số của người dùng bắt đầu từ process.argv[2]. Ví dụ, node app.js --port 3000 cho process.argv[2] === '--port'. Hãy dùng các thư viện như yargs hoặc commander để phân tích các đối số này một cách dễ dàng.

### #29. Thuộc tính nào của process.env chứa chế độ thực thi (production, development)?
**Mức độ:** `Junior`

NODE_ENV là một quy ước được áp dụng rộng rãi để phân biệt các môi trường thực thi. Các framework như Express dùng biến này để điều chỉnh hành vi của chúng (ví dụ: chỉ hiển thị stack trace trong môi trường development). Các giá trị thông dụng là 'production', 'development' và 'test'. Đặt NODE_ENV=production sẽ bật các tối ưu hóa và tắt các tính năng debug.

### #30. Làm thế nào để lấy thư mục làm việc hiện tại của tiến trình Node.js?
**Mức độ:** `Junior`

process.cwd() trả về thư mục làm việc hiện tại (CWD) của tiến trình, có thể khác với __dirname (thư mục của tệp script hiện tại). CWD phụ thuộc vào nơi lệnh node được khởi chạy. Có thể thay đổi nó bằng process.chdir(). Dùng process.cwd() để xây dựng đường dẫn tương đối với thư mục thực thi, và __dirname cho đường dẫn tương đối với mã nguồn.

### #31. Bốn loại stream chính trong Node.js là gì?
**Mức độ:** `Junior`

Readable (chỉ đọc như fs.createReadStream()), Writable (chỉ ghi như fs.createWriteStream()), Duplex (đọc và ghi như một socket TCP), và Transform (duplex có biến đổi dữ liệu như zlib.createGzip()). Stream cho phép xử lý lượng lớn dữ liệu mà không cần tải toàn bộ vào bộ nhớ, điều cốt yếu cho hiệu năng và khả năng mở rộng.

### #32. Phương thức nào cho phép kết nối một readable stream với một writable stream?
**Mức độ:** `Junior`

pipe() tự động kết nối đầu ra của một readable với đầu vào của một writable, với cơ chế quản lý backpressure (kiểm soát luồng) tự động. Ví dụ, fs.createReadStream('input.txt').pipe(fs.createWriteStream('output.txt')) sao chép một file một cách hiệu quả mà không cần tải toàn bộ nội dung vào bộ nhớ. Có thể nối nhiều pipe để tạo các pipeline biến đổi phức tạp.

### #33. Lắng nghe sự kiện nào để biết một readable stream không còn dữ liệu?
**Mức độ:** `Junior`

Sự kiện 'end' được phát ra khi tất cả dữ liệu đã được đọc và sẽ không còn nữa. 'close' được phát ra khi tài nguyên bên dưới được đóng (có thể xảy ra trước 'end' khi có lỗi). 'finish' dành cho writable stream khi tất cả dữ liệu đã được ghi. Việc phân biệt các sự kiện này là rất quan trọng để quản lý đúng vòng đời của stream.

### #34. Làm thế nào để xử lý backpressure khi ghi vào một writable stream?
**Mức độ:** `Junior`

write() trả về false khi bộ đệm nội bộ đầy (backpressure). Khi đó phải ngừng ghi và chờ sự kiện 'drain' trước khi tiếp tục. Bỏ qua logic này có thể gây tiêu thụ bộ nhớ quá mức. Phương thức pipe() xử lý cơ chế này tự động, đó là lý do nó được khuyến nghị cho hầu hết các trường hợp sử dụng.

### #35. Chế độ stream nào đọc dữ liệu tự động mà không cần gọi read()?
**Mức độ:** `Junior`

Ở flowing mode, dữ liệu được đọc tự động và phát ra qua sự kiện 'data'. Chế độ này được kích hoạt bằng cách gắn một listener vào 'data' hoặc gọi resume(). Ở paused mode (chế độ mặc định), phải gọi read() một cách rõ ràng để tiêu thụ dữ liệu. flowing mode tiện lợi để xử lý dữ liệu khi nó đến, còn paused mode cung cấp khả năng kiểm soát tinh vi hơn.

### #36. Làm thế nào để chuyển một Buffer thành chuỗi với một encoding cụ thể?
**Mức độ:** `Junior`

toString() giải mã buffer theo encoding được chỉ định (mặc định là 'utf8'). Các encoding được hỗ trợ bao gồm 'utf8', 'ascii', 'base64', 'hex', 'latin1', v.v. Lựa chọn encoding phải khớp với encoding được dùng khi tạo buffer, nếu không dữ liệu sẽ bị hỏng. Buffer là thiết yếu để xử lý dữ liệu nhị phân trong Node.js.

### #37. Phương thức nào của child_process cho phép thực thi một lệnh shell và bắt đầu ra của nó?
**Mức độ:** `Junior`

exec() thực thi một lệnh trong shell, đệm toàn bộ đầu ra và truyền stdout/stderr cho callback. spawn() khởi chạy một tiến trình không có shell và truyền đầu ra theo stream (tốt hơn cho đầu ra lớn). fork() chuyên dùng để tạo các tiến trình Node.js với giao tiếp IPC. exec() tiện cho các lệnh ngắn, nhưng hãy cẩn thận với command injection nếu các đối số đến từ người dùng.

### #38. Làm thế nào để tạo một tiến trình con Node.js với giao tiếp IPC?
**Mức độ:** `Junior`

fork() tạo một tiến trình con Node.js với kênh IPC tích hợp sẵn, cho phép trao đổi tin nhắn với child.send() và process.on('message'). Điều này lý tưởng để song song hóa các tác vụ tốn CPU hoặc cô lập mã không đáng tin cậy. Tiến trình cha và con giao tiếp qua các tin nhắn JSON đã được tuần tự hóa. Hãy dùng fork() thay vì spawn('node') để hưởng lợi từ IPC tự động.

### #39. Phương thức nào của module os trả về tải CPU trung bình của hệ thống?
**Mức độ:** `Junior`

os.loadavg() trả về một mảng gồm 3 giá trị biểu thị tải trung bình trong 1, 5 và 15 phút (chỉ trên Unix/Linux; trên Windows trả về [0, 0, 0]). Các giá trị này cho biết số lượng tiến trình trung bình đang chờ thực thi. Tải lớn hơn số lượng CPU gợi ý rằng hệ thống đang quá tải. Hãy dùng để giám sát tình trạng hệ thống và điều chỉnh việc scaling.

### #40. Làm thế nào để lấy lượng bộ nhớ trống còn lại bằng module os?
**Mức độ:** `Junior`

os.freemem() trả về số byte bộ nhớ trống (RAM khả dụng). Kết hợp với os.totalmem() để tính phần trăm sử dụng. Các chỉ số này hữu ích để giám sát và phát hiện rò rỉ bộ nhớ tiềm ẩn. Lưu ý rằng bộ nhớ 'trống' theo hệ điều hành có thể bao gồm bộ nhớ cache có thể được thu hồi khi cần.

### #41. Module nào cho phép tạo các thread thực sự trong Node.js?
**Mức độ:** `Junior`

Module worker_threads cho phép tạo các thread JavaScript thực sự chia sẻ bộ nhớ (qua SharedArrayBuffer), khác với child_process tạo ra các tiến trình bị cô lập. Worker thread lý tưởng cho các tác vụ tốn CPU mà không chặn event loop chính. cluster tạo các tiến trình để tận dụng nhiều lõi CPU nhưng không chia sẻ bộ nhớ. Được giới thiệu trong Node.js 10.5.0, worker_threads cải thiện hiệu năng cho các phép tính cường độ cao.

### #42. Làm thế nào để giao tiếp giữa một worker thread và thread chính?
**Mức độ:** `Junior`

Trong worker, dùng parentPort.postMessage(data) để gửi tin nhắn đến thread chính. Trong thread chính, lắng nghe worker.on('message', callback) để nhận. Dữ liệu được sao chép (structured clone) ngoại trừ SharedArrayBuffer và MessagePort. API này giống với Web Workers của trình duyệt, giúp tăng tính khả chuyển của mã.

### #43. Tùy chọn nào của fs.createReadStream() xác định kích thước bộ đệm nội bộ?
**Mức độ:** `Junior`

highWaterMark xác định kích thước tối đa của bộ đệm nội bộ tính bằng byte trước khi stream kích hoạt backpressure (mặc định 64KB cho readable stream). Tăng giá trị này có thể cải thiện hiệu năng cho các file lớn bằng cách giảm số lượng lời gọi hệ thống, nhưng cũng làm tăng mức tiêu thụ bộ nhớ. Hãy điều chỉnh theo trường hợp sử dụng và tài nguyên có sẵn.

### #44. Phương thức nào của module events cho phép giới hạn số lượng listener trên một EventEmitter?
**Mức độ:** `Junior`

setMaxListeners(n) đặt số lượng listener tối đa cho mỗi sự kiện trước khi một cảnh báo được phát ra (mặc định là 10). Cảnh báo này phát hiện rò rỉ bộ nhớ tiềm ẩn do các listener không được gỡ bỏ. Truyền 0 hoặc Infinity sẽ vô hiệu hóa giới hạn. Chỉ tăng giới hạn nếu một số lượng lớn listener là hợp lý, nếu không hãy tìm và sửa rò rỉ.

### #45. Làm thế nào để buộc kết thúc ngay lập tức một tiến trình Node.js với một mã thoát?
**Mức độ:** `Junior`

process.exit(code) kết thúc ngay lập tức tiến trình với mã thoát được chỉ định (0 = thành công, khác 0 = lỗi). Phương thức này đồng bộ và không cho phép các thao tác bất đồng bộ đang diễn ra hoàn tất. Nên kết thúc bình thường bằng cách để event loop cạn, hoặc dùng process.exitCode = 1 rồi để tiến trình kết thúc tự nhiên để tắt máy sạch hơn.
