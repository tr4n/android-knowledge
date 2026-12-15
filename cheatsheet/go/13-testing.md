# 13. Testing

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#248** (`Mid-level`) — Quy ước đặt tên cho một file test trong Go là gì?
- **#249** (`Mid-level`) — Chữ ký đúng của một hàm test trong Go là gì?
- **#250** (`Mid-level`) — Sự khác biệt giữa t.Error và t.Fatal là gì?
- **#251** (`Mid-level`) — Làm thế nào để chỉ chạy một test cụ thể có tên TestAdd?
- **#252** (`Mid-level`) — Table-driven test trong Go là gì?
- **#253** (`Mid-level`) — t.Run dùng để làm gì trong ngữ cảnh của các test?
- **#254** (`Mid-level`) — Chữ ký đúng của một hàm benchmark trong Go là gì?
- **#255** (`Mid-level`) — Làm thế nào để chạy benchmark bằng lệnh go test?
- **#256** (`Mid-level`) — b.ResetTimer dùng để làm gì trong một benchmark?
- **#257** (`Mid-level`) — Làm thế nào để hiển thị các cấp phát bộ nhớ trong benchmark?
- **#258** (`Mid-level`) — Chữ ký đúng của một hàm Example trong Go là gì?
- **#259** (`Mid-level`) — Làm thế nào để kiểm chứng output được tạo ra trong một hàm Example?
- **#260** (`Mid-level`) — Làm thế nào để tạo báo cáo code coverage bằng go test?
- **#261** (`Mid-level`) — t.Parallel dùng để làm gì trong các test?
- **#262** (`Mid-level`) — Phương pháp tốt nhất để kiểm thử một hàm trả về error là gì?
- **#263** (`Mid-level`) — Làm thế nào để tạo một test helper trong Go?
- **#264** (`Mid-level`) — Sự khác biệt giữa t.Errorf và t.Fatalf là gì?
- **#265** (`Mid-level`) — Làm thế nào để tổ chức code setup và teardown trong một test?
- **#266** (`Mid-level`) — Cách tiếp cận tốt nhất để mock một dependency trong Go là gì?
- **#267** (`Mid-level`) — Làm thế nào để kiểm thử code phụ thuộc vào thời gian với time.Now()?
- **#268** (`Mid-level`) — Thư viện testify trong Go dùng để làm gì?
- **#269** (`Mid-level`) — Làm thế nào để kiểm thử một hàm sử dụng goroutine bên trong?

---

## Câu hỏi & Câu trả lời nhanh

### #248. Quy ước đặt tên cho một file test trong Go là gì?
**Mức độ:** `Mid-level`

Trong Go, một file test phải có hậu tố _test.go và được đặt trong cùng package với code được kiểm thử. Ví dụ, để kiểm thử main.go, hãy tạo main_test.go. Quy ước này cho phép lệnh go test tự động phát hiện các file test mà không cần cấu hình thêm.

### #249. Chữ ký đúng của một hàm test trong Go là gì?
**Mức độ:** `Mid-level`

Một hàm test trong Go phải bắt đầu bằng Test, nhận một tham số duy nhất kiểu *testing.T và không trả về gì. Tên phải bắt đầu bằng chữ hoa để được export. Ví dụ, func TestAdd(t *testing.T). Tham số t cho phép báo lỗi với t.Error, t.Fail, t.Fatal, v.v.

### #250. Sự khác biệt giữa t.Error và t.Fatal là gì?
**Mức độ:** `Mid-level`

t.Error đánh dấu test là thất bại nhưng vẫn tiếp tục thực thi test, cho phép phát hiện nhiều lỗi. t.Fatal đánh dấu test là thất bại và dừng ngay lập tức việc thực thi test hiện tại. Dùng t.Fatal khi một điều kiện tiên quyết quan trọng thất bại và việc tiếp tục là vô nghĩa, chẳng hạn như lỗi setup hoặc giá trị nil ngoài dự kiến.

### #251. Làm thế nào để chỉ chạy một test cụ thể có tên TestAdd?
**Mức độ:** `Mid-level`

Lệnh go test -run TestAdd chỉ thực thi các test có tên khớp với mẫu được cung cấp. Cờ -run chấp nhận một biểu thức chính quy, cho phép lọc chính xác các test cần chạy. Điều này hữu ích cho việc phát triển lặp, cho phép tập trung vào một test cụ thể mà không phải chạy toàn bộ bộ test.

### #252. Table-driven test trong Go là gì?
**Mức độ:** `Mid-level`

Một table-driven test sử dụng một slice các test case với các đầu vào và đầu ra mong đợi khác nhau. Mỗi case được thực thi trong một vòng lặp, thường dùng t.Run để tạo các subtest có tên. Cách tiếp cận này giảm trùng lặp code, giúp dễ dàng thêm case mới và cải thiện khả năng đọc bằng cách tách dữ liệu test khỏi logic test.

### #253. t.Run dùng để làm gì trong ngữ cảnh của các test?
**Mức độ:** `Mid-level`

t.Run cho phép tạo các subtest có tên với ngữ cảnh thực thi cô lập riêng. Mỗi subtest có thể được chạy riêng lẻ bằng go test -run TestParent/SubtestName. Các subtest cho phép tổ chức tốt hơn, báo cáo lỗi rõ ràng hơn với tên case, và khả năng chạy test song song bằng t.Parallel trong khi chia sẻ setup của test cha.

### #254. Chữ ký đúng của một hàm benchmark trong Go là gì?
**Mức độ:** `Mid-level`

Một hàm benchmark phải bắt đầu bằng Benchmark, nhận một tham số *testing.B và không trả về gì. Ví dụ, func BenchmarkAdd(b *testing.B). Framework chạy benchmark nhiều lần (b.N lần lặp) để có được các phép đo ổn định. Giá trị b.N được điều chỉnh tự động cho đến khi benchmark chạy đủ lâu để có kết quả đáng tin cậy.

### #255. Làm thế nào để chạy benchmark bằng lệnh go test?
**Mức độ:** `Mid-level`

Lệnh go test -bench=. chạy tất cả benchmark trong package. Cờ -bench chấp nhận một biểu thức chính quy để lọc benchmark. Theo mặc định, go test không chạy benchmark nếu không có cờ này. Có thể kết hợp với -benchmem để hiển thị các cấp phát bộ nhớ, hoặc -benchtime để kiểm soát thời lượng thực thi tối thiểu.

### #256. b.ResetTimer dùng để làm gì trong một benchmark?
**Mức độ:** `Mid-level`

b.ResetTimer đặt lại bộ đếm thời gian của benchmark, loại trừ thời gian setup khỏi các phép đo hiệu năng. Điều này cho phép chỉ đo phần code thực sự được kiểm thử, bỏ qua các thao tác chuẩn bị tốn kém như cấp phát cấu trúc dữ liệu lớn, đọc file, hoặc kết nối đến cơ sở dữ liệu. Gọi b.ResetTimer sau setup đảm bảo các phép đo chính xác.

### #257. Làm thế nào để hiển thị các cấp phát bộ nhớ trong benchmark?
**Mức độ:** `Mid-level`

Cờ -benchmem được thêm vào go test hiển thị số lần cấp phát bộ nhớ và số byte được cấp phát cho mỗi thao tác. Ví dụ, go test -bench=. -benchmem. Điều này cho phép xác định các thao tác tốn kém về mặt cấp phát, vốn có thể gây áp lực lên garbage collector và làm giảm hiệu năng. Tối ưu để giảm cấp phát thường cải thiện tốc độ một cách đáng kể.

### #258. Chữ ký đúng của một hàm Example trong Go là gì?
**Mức độ:** `Mid-level`

Một hàm Example phải bắt đầu bằng Example, không nhận tham số và không trả về gì. Ví dụ, func ExampleAdd(). Các Example vừa là tài liệu có thể thực thi vừa là test có thể kiểm chứng. Chúng xuất hiện trong godoc và có thể bao gồm một comment // Output: để kiểm chứng output được tạo ra. Nếu output khớp, test sẽ pass.

### #259. Làm thế nào để kiểm chứng output được tạo ra trong một hàm Example?
**Mức độ:** `Mid-level`

Bằng cách thêm một comment // Output: theo sau là output mong đợi ở cuối hàm Example. Framework so sánh standard output do ví dụ tạo ra với nội dung của comment. Nếu chúng khớp chính xác, test sẽ pass. Đối với output không theo thứ tự, dùng // Unordered output:. Điều này cho phép tạo các ví dụ vừa làm tài liệu vừa làm test hồi quy.

### #260. Làm thế nào để tạo báo cáo code coverage bằng go test?
**Mức độ:** `Mid-level`

Lệnh go test -cover hiển thị phần trăm coverage. Để có báo cáo chi tiết, dùng go test -coverprofile=coverage.out theo sau là go tool cover -html=coverage.out để tạo báo cáo HTML tương tác. Báo cáo này tô màu mã nguồn xanh (đã phủ) và đỏ (chưa phủ), cho phép nhanh chóng xác định các nhánh code chưa được kiểm thử và cải thiện chất lượng test.

### #261. t.Parallel dùng để làm gì trong các test?
**Mức độ:** `Mid-level`

t.Parallel cho biết test có thể chạy song song với các test khác được đánh dấu t.Parallel. Điều này tăng tốc việc thực thi bộ test bằng cách sử dụng nhiều CPU core. Quan trọng: hãy capture các biến vòng lặp trước khi gọi t.Parallel để tránh race condition. Các test song song không được chia sẻ trạng thái có thể thay đổi hay sửa đổi tài nguyên toàn cục như biến package hoặc file.

### #262. Phương pháp tốt nhất để kiểm thử một hàm trả về error là gì?
**Mức độ:** `Mid-level`

Dùng table-driven test với các trường hợp thành công và thất bại. Với mỗi trường hợp, kiểm tra xem có mong đợi error không bằng wantErr bool, rồi so sánh err != nil với wantErr. Để kiểm chứng chính xác hơn, dùng errors.Is hoặc errors.As để kiểm tra loại error. Luôn kiểm thử các trường hợp error để đảm bảo hàm thất bại đúng cách trong các điều kiện không hợp lệ.

### #263. Làm thế nào để tạo một test helper trong Go?
**Mức độ:** `Mid-level`

Tạo một hàm helper nhận *testing.T làm tham số và gọi t.Helper() ở dòng đầu tiên. Phương thức này cho framework biết rằng hàm này là một helper, do đó các error được báo cáo trỏ đến dòng gọi trong test thay vì chính helper. Điều này cải thiện khả năng đọc của báo cáo lỗi bằng cách hiển thị đúng ngữ cảnh thất bại của test.

### #264. Sự khác biệt giữa t.Errorf và t.Fatalf là gì?
**Mức độ:** `Mid-level`

t.Errorf cho phép định dạng một thông báo lỗi với các placeholder như fmt.Printf, đánh dấu test là thất bại và tiếp tục thực thi. t.Fatalf cũng vậy nhưng dừng test ngay lập tức. Các biến thể có f nhận một format string và các đối số, cải thiện khả năng đọc của thông báo lỗi bằng cách bao gồm giá trị biến và ngữ cảnh thất bại.

### #265. Làm thế nào để tổ chức code setup và teardown trong một test?
**Mức độ:** `Mid-level`

Dùng t.Cleanup để đăng ký các hàm dọn dẹp chạy sau test, ngay cả khi thất bại. Điều này tránh dùng defer và đảm bảo tài nguyên được giải phóng theo thứ tự ngược với khi cấp phát. Đối với setup chung cho nhiều test, hãy tạo một hàm helper trả về tài nguyên và đăng ký cleanup bằng t.Cleanup. Cách tiếp cận này mạnh mẽ hơn defer vì nó hoạt động với t.Parallel.

### #266. Cách tiếp cận tốt nhất để mock một dependency trong Go là gì?
**Mức độ:** `Mid-level`

Định nghĩa một interface cho dependency, rồi tạo một triển khai mock của interface đó cho các test. Go ưa chuộng tiêm phụ thuộc thông qua interface hơn là các framework mocking phức tạp. Cách tiếp cận này cho phép tạo các mock đơn giản và dễ bảo trì. Các interface có thể nhỏ và đặc thù cho nhu cầu của test, tuân theo nguyên tắc phân tách interface.

### #267. Làm thế nào để kiểm thử code phụ thuộc vào thời gian với time.Now()?
**Mức độ:** `Mid-level`

Tiêm một hàm hoặc một interface để lấy thời gian hiện tại thay vì gọi trực tiếp time.Now(). Trong các test, cung cấp một triển khai trả về một thời gian cố định và có thể kiểm soát. Ví dụ, định nghĩa một interface Clock với phương thức Now() time.Time, dùng triển khai thực trong production và triển khai mock trong test. Điều này cho phép kiểm thử code nhạy cảm với thời gian một cách xác định.

### #268. Thư viện testify trong Go dùng để làm gì?
**Mức độ:** `Mid-level`

Testify cung cấp các assertion và tiện ích mocking để đơn giản hóa việc viết test. Package assert cung cấp các assertion biểu cảm như assert.Equal, assert.Nil, assert.NoError giúp cải thiện khả năng đọc so với if err != nil. Package mock cho phép tạo các mock với việc xác minh tự động các lệnh gọi và đối số. Tuy không bắt buộc, testify giảm boilerplate và làm cho test ngắn gọn hơn.

### #269. Làm thế nào để kiểm thử một hàm sử dụng goroutine bên trong?
**Mức độ:** `Mid-level`

Cung cấp một cơ chế đồng bộ như channel hoặc sync.WaitGroup để chờ goroutine hoàn thành. Một cách tiếp cận là phơi bày một callback hoặc channel để thông báo khi thao tác bất đồng bộ hoàn tất. Trong các test, hãy chờ thông báo này trước khi kiểm chứng kết quả. Để phát hiện race condition, chạy test với go test -race vốn sử dụng bộ phát hiện data race tích hợp sẵn.
