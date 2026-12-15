# 13. Kiểm thử với RSpec

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#263** (`Mid-level`) — Tệp cấu hình chính của RSpec trong một ứng dụng Rails là gì?
- **#264** (`Mid-level`) — Cú pháp đúng để định nghĩa một khối kiểm thử (example) trong RSpec là gì?
- **#265** (`Mid-level`) — Sự khác biệt giữa describe và context trong RSpec là gì?
- **#266** (`Mid-level`) — Matcher nào của RSpec được dùng để xác minh rằng một giá trị bằng một giá trị khác?
- **#267** (`Mid-level`) — Làm thế nào để chỉ chạy các test từ một file spec cụ thể với RSpec?
- **#268** (`Mid-level`) — Mục đích của khối before trong RSpec là gì?
- **#269** (`Mid-level`) — Trong một model spec của RSpec, dòng is_expected.to validate_presence_of(:email) kiểm tra điều gì?
- **#270** (`Mid-level`) — Sự khác biệt giữa let và let! trong RSpec là gì?
- **#271** (`Mid-level`) — Tại sao request specs được khuyến nghị hơn controller specs trong các phiên bản Rails/RSpec gần đây?
- **#272** (`Mid-level`) — Làm thế nào để tạo một factory cho model User với FactoryBot?
- **#273** (`Mid-level`) — Sự khác biệt giữa build, create và build_stubbed trong FactoryBot là gì?
- **#274** (`Mid-level`) — Làm thế nào để dùng Capybara mô phỏng việc nhấp vào một nút trong system spec?
- **#275** (`Mid-level`) — Matcher RSpec nào xác minh rằng một khối mã ném ra một exception?
- **#276** (`Mid-level`) — Làm thế nào để tạo một mock (double) cho một đối tượng bên ngoài trong RSpec?
- **#277** (`Mid-level`) — Sự khác biệt giữa allow và expect cho các mock trong RSpec là gì?
- **#278** (`Mid-level`) — Làm thế nào để kiểm thử một background job với RSpec trong ứng dụng Rails?
- **#279** (`Mid-level`) — Matcher change trong RSpec làm gì và sử dụng nó như thế nào?
- **#280** (`Mid-level`) — Làm thế nào để định nghĩa trait trong một factory FactoryBot cho các biến thể của cùng một model?
- **#281** (`Mid-level`) — Lợi ích của việc sử dụng shared_examples trong RSpec là gì?
- **#282** (`Mid-level`) — Làm thế nào để xác minh rằng nội dung có mặt trên một trang trong system spec với Capybara?
- **#283** (`Mid-level`) — Gem nào được khuyến nghị để làm sạch cơ sở dữ liệu giữa các bài test RSpec?
- **#284** (`Mid-level`) — Làm thế nào để stub một phương thức trên một instance cụ thể trong RSpec?
- **#285** (`Mid-level`) — Làm thế nào để cấu hình RSpec chạy các bài test theo thứ tự ngẫu nhiên?
- **#286** (`Mid-level`) — Làm thế nào để sử dụng subject trong RSpec để làm cho các bài test dễ đọc hơn?

---

## Câu hỏi & Câu trả lời nhanh

### #263. Tệp cấu hình chính của RSpec trong một ứng dụng Rails là gì?
**Mức độ:** `Mid-level`

Tệp spec/spec_helper.rb (hoặc spec/rails_helper.rb cho các bài kiểm thử Rails) là tệp cấu hình chính của RSpec. Nó tải môi trường kiểm thử và cấu hình các tùy chọn toàn cục của RSpec. Trong các dự án Rails hiện đại, rails_helper.rb tải spec_helper.rb và bổ sung các cấu hình dành riêng cho Rails như tải môi trường kiểm thử và các helper của Rails.

### #264. Cú pháp đúng để định nghĩa một khối kiểm thử (example) trong RSpec là gì?
**Mức độ:** `Mid-level`

Trong RSpec, một bài kiểm thử riêng lẻ được định nghĩa bằng it hoặc specify, theo sau là một mô tả trong dấu nháy và một khối. Cú pháp it 'description' do ... end là phổ biến nhất. Khối describe hoặc context nhóm các bài kiểm thử liên quan, trong khi it định nghĩa một example cụ thể. Cú pháp đọc được tự nhiên như tiếng Anh này là một trong những điểm mạnh của RSpec.

### #265. Sự khác biệt giữa describe và context trong RSpec là gì?
**Mức độ:** `Mid-level`

describe và context giống hệt nhau về mặt chức năng trong RSpec, nhưng tuân theo các quy ước ngữ nghĩa khác nhau. describe được dùng để mô tả đối tượng đang được kiểm thử (một lớp, một phương thức), trong khi context mô tả các điều kiện hoặc hoàn cảnh của bài kiểm thử. Ví dụ, describe User theo sau bởi context 'when email is valid'. Sự phân biệt này cải thiện khả năng đọc của spec.

### #266. Matcher nào của RSpec được dùng để xác minh rằng một giá trị bằng một giá trị khác?
**Mức độ:** `Mid-level`

Matcher eq được sử dụng phổ biến nhất để xác minh sự bằng nhau về giá trị trong RSpec. Cú pháp expect(actual).to eq(expected) so sánh các giá trị bằng toán tử ==. Đối với sự bằng nhau nghiêm ngặt của đối tượng (cùng một instance), hãy dùng equal. Đối với việc khớp số gần đúng, hãy dùng be_within. eq lý tưởng cho hầu hết các phép so sánh giá trị.

### #267. Làm thế nào để chỉ chạy các test từ một file spec cụ thể với RSpec?
**Mức độ:** `Mid-level`

Để chạy một file spec cụ thể, chỉ cần truyền đường dẫn file làm tham số cho lệnh rspec. Ví dụ, rspec spec/models/user_spec.rb chỉ chạy các test trong user_spec.rb. Bạn cũng có thể chạy một test cụ thể bằng cách thêm số dòng với rspec spec/models/user_spec.rb:42.

### #268. Mục đích của khối before trong RSpec là gì?
**Mức độ:** `Mid-level`

Khối before thực thi mã trước mỗi test (mặc định là before(:each)) hoặc một lần trước tất cả các test trong nhóm (before(:all)). Nó lý tưởng để khởi tạo biến, tạo các đối tượng test hoặc thiết lập trạng thái cần thiết. before(:each) được ưu tiên vì nó đảm bảo tính cô lập giữa các test bằng cách tránh các hiệu ứng phụ.

### #269. Trong một model spec của RSpec, dòng is_expected.to validate_presence_of(:email) kiểm tra điều gì?
**Mức độ:** `Mid-level`

Cú pháp này sử dụng shoulda-matchers để kiểm tra rằng một model ActiveRecord có validation về sự hiện diện (presence) trên thuộc tính email. Các matcher này đơn giản hóa việc kiểm tra các validation, association và callback. shoulda-matchers cung cấp các matcher như validate_presence_of, validate_uniqueness_of, belong_to, have_many, v.v.

### #270. Sự khác biệt giữa let và let! trong RSpec là gì?
**Mức độ:** `Mid-level`

let định nghĩa một biến được tải lười (lazy-loaded) chỉ được tạo khi được gọi lần đầu trong một test. let! (có dấu bang) buộc tạo biến trước mỗi test, ngay cả khi không được dùng. Mặc định nên dùng let để có hiệu năng tốt hơn, và chỉ dùng let! khi cần hiệu ứng phụ của việc tạo biến.

### #271. Tại sao request specs được khuyến nghị hơn controller specs trong các phiên bản Rails/RSpec gần đây?
**Mức độ:** `Mid-level`

Request specs kiểm tra toàn bộ stack HTTP, bao gồm routing, middleware và việc render view, mang lại các test thực tế và đáng tin cậy hơn. Controller specs kiểm tra controller một cách tách biệt, điều này có thể che giấu các lỗi tích hợp. Kể từ Rails 5, tài liệu chính thức khuyến nghị dùng request specs cho việc kiểm tra tích hợp HTTP.

### #272. Làm thế nào để tạo một factory cho model User với FactoryBot?
**Mức độ:** `Mid-level`

FactoryBot sử dụng một DSL khai báo với khối FactoryBot.define để tạo các factory. Cú pháp factory :user do ... end định nghĩa một factory cho model User. Bên trong, các thuộc tính được định nghĩa với tên và giá trị mặc định. Sequence cho phép tạo các giá trị duy nhất như email.

### #273. Sự khác biệt giữa build, create và build_stubbed trong FactoryBot là gì?
**Mức độ:** `Mid-level`

build tạo một instance trong bộ nhớ mà không lưu vào cơ sở dữ liệu. create lưu instance vào cơ sở dữ liệu. build_stubbed tạo một stub mô phỏng một bản ghi đã được lưu trữ (có id) nhưng không chạm vào cơ sở dữ liệu. build_stubbed là nhanh nhất và lý tưởng cho các unit test không cần lưu trữ thực sự.

### #274. Làm thế nào để dùng Capybara mô phỏng việc nhấp vào một nút trong system spec?
**Mức độ:** `Mid-level`

Capybara cung cấp một API DSL đơn giản để tương tác với các trang web. Phương thức click_button tìm một nút theo văn bản hiển thị, thuộc tính value hoặc id của nó, rồi mô phỏng một cú nhấp. Các phương thức phổ biến khác bao gồm click_link, fill_in, select và check. Các hành động này mô phỏng hành vi thực của người dùng.

### #275. Matcher RSpec nào xác minh rằng một khối mã ném ra một exception?
**Mức độ:** `Mid-level`

Matcher raise_error xác minh rằng một khối ném ra một exception. Cú pháp expect { code }.to raise_error(ExceptionClass) kiểm tra loại exception. Bạn cũng có thể xác minh thông báo với raise_error(ExceptionClass, 'message') hoặc một mẫu regex. Matcher này rất cần thiết để kiểm tra việc xử lý lỗi.

### #276. Làm thế nào để tạo một mock (double) cho một đối tượng bên ngoài trong RSpec?
**Mức độ:** `Mid-level`

Phương thức double của RSpec tạo một đối tượng mock có thể thay thế một phụ thuộc bên ngoài. Bạn có thể định nghĩa các phương thức và giá trị trả về của chúng với allow(mock).to receive(:method).and_return(value). instance_double nghiêm ngặt hơn vì nó xác minh các phương thức tồn tại trên lớp thật, tránh các mock lỗi thời.

### #277. Sự khác biệt giữa allow và expect cho các mock trong RSpec là gì?
**Mức độ:** `Mid-level`

allow định nghĩa một stub linh hoạt: phương thức có thể được gọi hoặc không mà không làm test thất bại. expect định nghĩa một kỳ vọng nghiêm ngặt: test thất bại nếu phương thức không được gọi. Dùng allow để mô phỏng các phụ thuộc và expect khi việc kiểm tra một lệnh gọi phương thức là một phần của hành vi được kiểm thử.

### #278. Làm thế nào để kiểm thử một background job với RSpec trong ứng dụng Rails?
**Mức độ:** `Mid-level`

Để kiểm thử các job ActiveJob, bạn có thể dùng perform_enqueued_jobs để thực thi job ngay lập tức, hoặc have_enqueued_job để xác minh rằng một job đã được đưa vào hàng đợi. Matcher have_enqueued_job(JobClass).with(args) xác minh loại job và các đối số của nó. ActiveJob::TestHelper cung cấp các helper này trong các spec của Rails.

### #279. Matcher change trong RSpec làm gì và sử dụng nó như thế nào?
**Mức độ:** `Mid-level`

Matcher change xác minh rằng một khối mã làm thay đổi một giá trị. Cú pháp expect { action }.to change { expression }.from(old).to(new) là đầy đủ nhất. Bạn cũng có thể dùng by(n) cho các thay đổi số học. Nó lý tưởng để kiểm thử các tác dụng phụ như tạo bản ghi trong cơ sở dữ liệu.

### #280. Làm thế nào để định nghĩa trait trong một factory FactoryBot cho các biến thể của cùng một model?
**Mức độ:** `Mid-level`

Trait cho phép định nghĩa các biến thể có thể tái sử dụng của một factory. Cú pháp trait :admin do ... end bên trong một factory định nghĩa một trait có thể được áp dụng bằng create(:user, :admin). Trait có thể ghi đè thuộc tính, thêm các association hoặc thực thi callback. Chúng có thể kết hợp với nhau để tạo ra các instance đa dạng.

### #281. Lợi ích của việc sử dụng shared_examples trong RSpec là gì?
**Mức độ:** `Mid-level`

shared_examples cho phép tái sử dụng một tập hợp các test trên nhiều ngữ cảnh hoặc lớp. Được định nghĩa bằng shared_examples 'name' do ... end, chúng được đưa vào bằng it_behaves_like 'name'. Nó lý tưởng để kiểm thử các hành vi chung như interface, concern của Rails, hoặc các validation được chia sẻ giữa các model.

### #282. Làm thế nào để xác minh rằng nội dung có mặt trên một trang trong system spec với Capybara?
**Mức độ:** `Mid-level`

Capybara cung cấp matcher have_content để xác minh sự hiện diện của văn bản trên một trang. Cú pháp expect(page).to have_content('Expected text') tìm kiếm văn bản trong nội dung hiển thị của trang. have_text là một alias. Đối với các bộ chọn CSS cụ thể, hãy sử dụng have_css hoặc have_selector với các tùy chọn văn bản.

### #283. Gem nào được khuyến nghị để làm sạch cơ sở dữ liệu giữa các bài test RSpec?
**Mức độ:** `Mid-level`

database_cleaner hoặc database_cleaner-active_record là gem chuẩn để quản lý việc làm sạch cơ sở dữ liệu giữa các bài test. Nó hỗ trợ nhiều chiến lược: transaction (mặc định, nhanh nhất), truncation (cho system spec có JS) và deletion. Chiến lược transaction bọc mỗi test trong một transaction được rollback.

### #284. Làm thế nào để stub một phương thức trên một instance cụ thể trong RSpec?
**Mức độ:** `Mid-level`

Để stub một phương thức trên một instance cụ thể, hãy sử dụng allow(instance).to receive(:method).and_return(value). Điều này thay thế hành vi của phương thức chỉ cho instance đó. and_return định nghĩa giá trị trả về. Bạn cũng có thể sử dụng and_raise để mô phỏng lỗi hoặc and_call_original để gọi phương thức thật một cách có điều kiện.

### #285. Làm thế nào để cấu hình RSpec chạy các bài test theo thứ tự ngẫu nhiên?
**Mức độ:** `Mid-level`

Tùy chọn config.order = :random trong spec_helper.rb hoặc rails_helper.rb chạy các bài test theo thứ tự ngẫu nhiên mỗi lần chạy. Điều này giúp phát hiện các phụ thuộc ẩn giữa các test. Seed ngẫu nhiên được hiển thị để tái tạo thứ tự nếu xảy ra lỗi. Bạn cũng có thể sử dụng --order random trên dòng lệnh.

### #286. Làm thế nào để sử dụng subject trong RSpec để làm cho các bài test dễ đọc hơn?
**Mức độ:** `Mid-level`

subject định nghĩa đối tượng chính được kiểm thử trong một block describe. RSpec tự động suy ra subject từ tên class trong describe(User). Bạn có thể định nghĩa nó một cách rõ ràng với subject { User.new } hoặc đặt tên cho subject với subject(:user) { User.new }. Sau đó sử dụng is_expected.to hoặc expect(subject).to trong các test.
