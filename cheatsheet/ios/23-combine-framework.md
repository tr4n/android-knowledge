# 23. Combine Framework

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#438** (`Senior`) — Publisher trong Combine là gì?
- **#439** (`Senior`) — Subscriber trong Combine là gì?
- **#440** (`Senior`) — Tại sao nên lưu trữ AnyCancellable được trả về bởi subscribe()?
- **#441** (`Senior`) — Vai trò chính của một operator trong Combine là gì?
- **#442** (`Senior`) — Sự khác biệt giữa Publisher và Subscriber là gì?
- **#443** (`Senior`) — Nên dùng operator nào để biến đổi các giá trị do Publisher phát ra?
- **#444** (`Senior`) — Khi nào nên ưu tiên flatMap hơn map trong một chuỗi Combine?
- **#445** (`Senior`) — Sự khác biệt giữa filter và compactMap là gì?
- **#446** (`Senior`) — Operator nào kết hợp các giá trị mới nhất từ nhiều Publishers?
- **#447** (`Senior`) — Sự khác biệt giữa merge và combineLatest là gì?
- **#448** (`Senior`) — Nên dùng operator nào để lấy N giá trị đầu tiên?
- **#449** (`Senior`) — Làm thế nào để xử lý lỗi trong một chuỗi Combine?
- **#450** (`Senior`) — Sự khác biệt giữa PassthroughSubject và CurrentValueSubject là gì?
- **#451** (`Senior`) — Làm thế nào để dùng một Subject để phát ra giá trị theo yêu cầu?
- **#452** (`Senior`) — Nên dùng operator nào để phát lại các giá trị gần nhất cho các subscribers mới?
- **#453** (`Senior`) — Operator debounce dùng để làm gì?
- **#454** (`Senior`) — Nên dùng Scheduler nào để chạy mã trên main thread?
- **#455** (`Senior`) — Làm thế nào để xử lý tải của một Publisher phát ra quá nhiều giá trị?
- **#456** (`Senior`) — Làm thế nào để tạo một Publisher tùy chỉnh với logic nghiệp vụ phức tạp?
- **#457** (`Senior`) — Làm thế nào để tích hợp async/await với Combine trên iOS 15+?
- **#458** (`Senior`) — Khi nào nên dùng một Publisher thay vì một hàm async đơn giản?
- **#459** (`Senior`) — Làm thế nào để kiểm thử một Publisher trong một bộ unit test?
- **#460** (`Senior`) — Làm thế nào để ngăn rò rỉ bộ nhớ với Publishers?
- **#461** (`Senior`) — Tạo quá nhiều Publishers lồng nhau có tác động gì đến hiệu suất?

---

## Câu hỏi & Câu trả lời nhanh

### #438. Publisher trong Combine là gì?
**Mức độ:** `Senior`

Publisher là một protocol cơ bản trong Combine, mô tả cách một chuỗi giá trị có thể được phân phối theo thời gian. Nó chịu trách nhiệm phát ra các giá trị hoặc lỗi đến các subscribers kết nối với nó. Hiểu khái niệm này là điều cần thiết để làm việc với Combine, vì tất cả các thành phần khác của framework đều phụ thuộc vào mô hình phát hành này.

### #439. Subscriber trong Combine là gì?
**Mức độ:** `Senior`

Subscriber là một protocol định nghĩa cách tiêu thụ các giá trị do Publisher phát ra. Nó có ba phương thức thiết yếu: receive(subscription:) để xác nhận subscription, receive(_:) để xử lý giá trị và receive(completion:) để quản lý việc hoàn thành hoặc lỗi. Đây là đầu nhận của luồng dữ liệu trong Combine.

### #440. Tại sao nên lưu trữ AnyCancellable được trả về bởi subscribe()?
**Mức độ:** `Senior`

AnyCancellable là một token giữ cho subscriber tồn tại. Nếu không lưu nó vào một thuộc tính hoặc biến, đối tượng sẽ bị giải phóng ngay lập tức, hủy bỏ subscription. Lỗi phổ biến này khiến luồng dữ liệu dừng ngay. Giữ AnyCancellable đảm bảo subscription vẫn hoạt động trong thời gian cần thiết.

### #441. Vai trò chính của một operator trong Combine là gì?
**Mức độ:** `Senior`

Operators là các phương thức biến đổi, lọc hoặc kết hợp các giá trị từ một luồng. Chúng nhận một Publisher làm đầu vào và trả về một Publisher mới, tạo thành một chuỗi có thể kết hợp. Operators cho phép xây dựng logic xử lý dữ liệu phức tạp theo cách khai báo và phản ứng.

### #442. Sự khác biệt giữa Publisher và Subscriber là gì?
**Mức độ:** `Senior`

Một Publisher phát ra các giá trị và sự kiện hoàn thành hoặc lỗi. Một Subscriber nhận và xử lý các giá trị và sự kiện này. Publisher chịu trách nhiệm về nguồn dữ liệu, trong khi Subscriber là người tiêu thụ nó. Chúng tạo thành một hợp đồng một chiều trong đó Publisher khởi tạo và Subscriber phản ứng.

### #443. Nên dùng operator nào để biến đổi các giá trị do Publisher phát ra?
**Mức độ:** `Senior`

Operator map áp dụng một phép biến đổi cho từng giá trị trong luồng mà không thay đổi cấu trúc luồng. Nó lý tưởng cho các chuyển đổi đơn giản và đồng bộ. Đối với các phép biến đổi bất đồng bộ trả về Publishers, nên dùng flatMap. Operator map giữ nguyên kiểu Publisher và tạo thuận lợi cho việc nối chuỗi.

### #444. Khi nào nên ưu tiên flatMap hơn map trong một chuỗi Combine?
**Mức độ:** `Senior`

Dùng flatMap khi phép biến đổi trả về một Publisher (thao tác bất đồng bộ hoặc phụ thuộc). flatMap tự động đăng ký các Publishers bên trong và làm phẳng kết quả, tránh các Publishers lồng nhau. Dùng map sẽ tạo ra một Publisher<Publisher<T>> khó quản lý.

### #445. Sự khác biệt giữa filter và compactMap là gì?
**Mức độ:** `Senior`

filter loại bỏ các giá trị không thỏa mãn một điều kiện, giữ nguyên kiểu. compactMap đồng thời biến đổi và loại bỏ các giá trị null hoặc không hợp lệ. compactMap trả về một Optional, trong khi filter làm việc với boolean. Dùng filter để chọn lọc, compactMap để biến đổi đồng thời loại bỏ giá trị null.

### #446. Operator nào kết hợp các giá trị mới nhất từ nhiều Publishers?
**Mức độ:** `Senior`

combineLatest phát ra một giá trị mới mỗi khi bất kỳ Publishers nguồn nào phát ra, bao gồm giá trị mới nhất từ mỗi nguồn. Khác với zip, vốn chờ các cặp tương ứng theo từng chỉ số, combineLatest tạo ra các tuple với những giá trị mới nhất có sẵn. Lý tưởng để phản ứng với nhiều thay đổi trạng thái như các biểu mẫu có nhiều trường.

### #447. Sự khác biệt giữa merge và combineLatest là gì?
**Mức độ:** `Senior`

merge xen kẽ các giá trị từ nhiều Publishers thành một luồng duy nhất mà không sửa đổi, giữ riêng từng giá trị. combineLatest phát ra một tuple với giá trị mới nhất từ mỗi nguồn ở mỗi lần phát. merge nhẹ hơn khi cần làm phẳng các luồng cùng kiểu, còn combineLatest khi cần tạo các tổ hợp của nhiều trạng thái hoặc xác thực nhiều điều kiện.

### #448. Nên dùng operator nào để lấy N giá trị đầu tiên?
**Mức độ:** `Senior`

Operator prefix lấy N giá trị đầu tiên và hoàn thành luồng. Hữu ích để giới hạn mức tiêu thụ tài nguyên hoặc kiểm thử với dữ liệu rút gọn. Sau khi phát ra N giá trị, luồng tự động kết thúc. Đừng nhầm lẫn với drop vốn làm điều ngược lại.

### #449. Làm thế nào để xử lý lỗi trong một chuỗi Combine?
**Mức độ:** `Senior`

Dùng catch để bắt và xử lý lỗi bằng cách thay thế lỗi bằng một Publisher thay thế. tryMap gây ra lỗi nếu phép biến đổi thất bại. retry cho phép thử lại sau khi gặp lỗi. handleEvents cung cấp một hook để quan sát lỗi mà không sửa đổi chúng. Chọn tùy theo bạn muốn khôi phục, bỏ qua hay quan sát.

### #450. Sự khác biệt giữa PassthroughSubject và CurrentValueSubject là gì?
**Mức độ:** `Senior`

PassthroughSubject không giữ giá trị ban đầu và chỉ phát đến các subscribers trong tương lai. CurrentValueSubject ghi nhớ giá trị được phát gần nhất và trả về ngay cho các subscribers mới. Dùng PassthroughSubject cho các sự kiện tạm thời, CurrentValueSubject để duy trì trạng thái có thể đồng bộ.

### #451. Làm thế nào để dùng một Subject để phát ra giá trị theo yêu cầu?
**Mức độ:** `Senior`

Tạo một instance của Subject (PassthroughSubject hoặc CurrentValueSubject), sau đó gọi send(_:) để phát ra một giá trị. Subject đóng vai trò trung gian giữa một nguồn bên ngoài và các subscribers. Nó hữu ích để chuyển đổi mã mệnh lệnh thành luồng phản ứng hoặc để phơi bày các sự kiện được kiểm soát.

### #452. Nên dùng operator nào để phát lại các giá trị gần nhất cho các subscribers mới?
**Mức độ:** `Senior`

Operator shareReplay với một count cho phép phát lại N giá trị gần nhất. Lý tưởng để tránh các yêu cầu lại tốn kém và chia sẻ trạng thái giữa nhiều subscribers. Cần quản lý vòng đời của replay để tránh rò rỉ bộ nhớ với một subject.

### #453. Operator debounce dùng để làm gì?
**Mức độ:** `Senior`

debounce chỉ phát ra một giá trị sau một độ trễ được chỉ định mà không có phát ra mới từ nguồn. Hữu ích để tránh các lệnh gọi lặp lại trong các đợt sự kiện dồn dập (tìm kiếm của người dùng, xác thực biểu mẫu). Kết hợp với một Scheduler để kiểm soát ngữ cảnh thực thi. Giảm xử lý không cần thiết và các yêu cầu mạng.

### #454. Nên dùng Scheduler nào để chạy mã trên main thread?
**Mức độ:** `Senior`

DispatchQueue.main.eraseToAnyScheduler() hoặc RunLoop.main thực thi các thao tác trên main thread. Thiết yếu cho các cập nhật UI bắt buộc phải chạy trên main thread. Dùng receive(on: DispatchQueue.main) để chuyển sang main thread từ một ngữ cảnh khác.

### #455. Làm thế nào để xử lý tải của một Publisher phát ra quá nhiều giá trị?
**Mức độ:** `Senior`

Dùng throttle để giới hạn tần suất phát, debounce để chờ giữa các đợt dồn dập, hoặc buffer để tích lũy giá trị. dropFirst hoặc prefix kiểm soát số lượng giá trị được xử lý. Khái niệm backpressure trong Combine là ngầm định: ta điều chỉnh các operators theo thông lượng mà subscriber có thể chấp nhận.

### #456. Làm thế nào để tạo một Publisher tùy chỉnh với logic nghiệp vụ phức tạp?
**Mức độ:** `Senior`

Triển khai protocol Publisher và tạo một struct Subscription triển khai Subscription. Quản lý thủ công subscription, các lần phát và việc hoàn thành luồng. Dùng Deferred để tạo một Publisher khởi tạo logic của nó ở mỗi subscription. Phương án thay thế: dùng PassthroughSubject cho các trường hợp đơn giản hoặc tạo một extension trên Publisher.

### #457. Làm thế nào để tích hợp async/await với Combine trên iOS 15+?
**Mức độ:** `Senior`

Dùng các extension của Combine như Publisher.asyncThrowingForEach() hoặc Publisher.values để lặp với async/await. Chuyển một Publisher thành các giá trị có thể lặp với for try await. Tạo các hàm async từ Publishers bằng Task hoặc .first. Combine và async/await cùng tồn tại để dần dần chuyển sang async.

### #458. Khi nào nên dùng một Publisher thay vì một hàm async đơn giản?
**Mức độ:** `Senior`

Dùng một Publisher khi cần phát ra nhiều giá trị theo thời gian, kết hợp nhiều nguồn dữ liệu, hoặc tái sử dụng một chuỗi biến đổi. Các hàm async/await trả về một giá trị duy nhất. Publishers vượt trội trong các luồng liên tục và các thao tác phản ứng có trạng thái.

### #459. Làm thế nào để kiểm thử một Publisher trong một bộ unit test?
**Mức độ:** `Senior`

Dùng các operators như collect() để tích lũy giá trị, sink hoặc assign để bắt kết quả vào các thuộc tính. Xác minh các giá trị nhận được và trạng thái hoàn thành trong các assertion. Dùng recordingPublisher hoặc các tiện ích kiểm thử để đo thời gian phát. Lưu AnyCancellable để subscription vẫn hoạt động trong suốt quá trình kiểm thử.

### #460. Làm thế nào để ngăn rò rỉ bộ nhớ với Publishers?
**Mức độ:** `Senior`

Lưu AnyCancellable và giải phóng nó khi subscription cần dừng. Dùng các vùng chứa WeakCapture hoặc weak self trong các closure để tránh tham chiếu vòng. Dùng assign(to:on:) một cách thận trọng (có thể tạo ra vòng lặp). share hoặc shareReplay quản lý vòng đời của luồng. Dùng deinit để dọn dẹp các subscriptions.

### #461. Tạo quá nhiều Publishers lồng nhau có tác động gì đến hiệu suất?
**Mức độ:** `Senior`

Các Publishers lồng nhau làm tăng việc cấp phát bộ nhớ và chi phí của mỗi lần phát vì mỗi lớp thêm vào quá trình xử lý. Dùng map<Publisher> thay vì flatMap tạo ra sự lồng nhau gây vấn đề. Nên dùng các operators như merge, combineLatest để kết hợp mà không lồng nhau. Đo bằng Instruments và đơn giản hóa các chuỗi phức tạp. Caching hoặc chia sẻ với share giúp giảm việc tính toán lại.
