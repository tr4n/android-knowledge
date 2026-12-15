# 23. Lập trình meta trong Ruby

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#469** (`Senior`) — Lập trình meta trong Ruby là gì?
- **#470** (`Senior`) — Mục đích của phương thức define_method trong Ruby là gì?
- **#471** (`Senior`) — Phương thức method_missing được Ruby gọi khi nào?
- **#472** (`Senior`) — Sự khác biệt chính giữa class_eval và instance_eval là gì?
- **#473** (`Senior`) — Hook nào được gọi khi một module được include vào một lớp?
- **#474** (`Senior`) — Làm thế nào để tạo một DSL (Domain Specific Language) đơn giản trong Ruby?
- **#475** (`Senior`) — Tại sao nên triển khai respond_to_missing? cùng với method_missing?
- **#476** (`Senior`) — singleton class (eigenclass) của một đối tượng trong Ruby là gì?
- **#477** (`Senior`) — hook nào được kích hoạt khi một lớp kế thừa từ một lớp khác?
- **#478** (`Senior`) — Làm thế nào để dùng send để gọi một method private trên một đối tượng?
- **#479** (`Senior`) — Sự khác biệt giữa module_eval và class_eval là gì?
- **#480** (`Senior`) — Hook method_added hoạt động như thế nào trong Ruby?
- **#481** (`Senior`) — Ưu điểm của việc dùng prepend thay vì include cho một module là gì?
- **#482** (`Senior`) — Pattern Concern trong Rails hoạt động như thế nào cho metaprogramming?
- **#483** (`Senior`) — Nên dùng method nào để lấy danh sách ancestors của một lớp bao gồm cả các module?
- **#484** (`Senior`) — Làm thế nào để dùng const_missing để nạp các hằng số một cách động?
- **#485** (`Senior`) — Rủi ro chính của việc lạm dụng method_missing là gì?
- **#486** (`Senior`) — alias_method hoạt động như thế nào để thay đổi hành vi của một method hiện có?
- **#487** (`Senior`) — Rails sử dụng metaprogramming như thế nào cho các thuộc tính động của ActiveRecord?
- **#488** (`Senior`) — Vai trò của binding trong bối cảnh metaprogramming của Ruby là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #469. Lập trình meta trong Ruby là gì?
**Mức độ:** `Senior`

Lập trình meta là khả năng của một chương trình để viết hoặc sửa đổi mã trong lúc chạy. Trong Ruby, điều này cho phép định nghĩa method, class và module một cách động, giúp mã linh hoạt và ngắn gọn hơn. Kỹ thuật này được sử dụng rộng rãi trong các framework như Rails để tạo ra các DSL thanh lịch và giảm trùng lặp mã.

### #470. Mục đích của phương thức define_method trong Ruby là gì?
**Mức độ:** `Senior`

define_method cho phép tạo các phương thức một cách động trong thời gian chạy. Nó nhận một tên phương thức (symbol hoặc string) và một block định nghĩa thân phương thức. Khác với def, define_method bắt các biến cục bộ từ scope bao quanh thông qua một closure, điều này hữu ích để tạo các phương thức với hành vi được tham số hóa.

### #471. Phương thức method_missing được Ruby gọi khi nào?
**Mức độ:** `Senior`

method_missing được gọi tự động khi một đối tượng nhận được lời gọi phương thức không tồn tại trong chuỗi kế thừa của nó. Nó nhận tên phương thức được gọi cùng các đối số, cho phép xử lý động các lời gọi này. Đây là nền tảng của nhiều mẫu metaprogramming như ghost methods được dùng trong ActiveRecord.

### #472. Sự khác biệt chính giữa class_eval và instance_eval là gì?
**Mức độ:** `Senior`

class_eval mở ngữ cảnh của lớp, cho phép định nghĩa các phương thức instance. instance_eval mở ngữ cảnh của singleton class, cho phép định nghĩa các phương thức lớp (nếu được gọi trên một lớp) hoặc các phương thức singleton (nếu được gọi trên một đối tượng). self thay đổi tương ứng trong mỗi ngữ cảnh.

### #473. Hook nào được gọi khi một module được include vào một lớp?
**Mức độ:** `Senior`

Hook included được gọi tự động khi một module được include vào một lớp thông qua include. Nó nhận lớp đang include làm đối số, cho phép thực thi mã tùy chỉnh như thêm các phương thức lớp thông qua extend. Đây là một mẫu phổ biến để kết hợp các phương thức instance và phương thức lớp trong một module duy nhất.

### #474. Làm thế nào để tạo một DSL (Domain Specific Language) đơn giản trong Ruby?
**Mức độ:** `Senior`

Một DSL trong Ruby kết hợp instance_eval với các phương thức được đặt tên hợp lý để tạo ra cú pháp mượt mà. Bằng cách truyền một block vào instance_eval, self trở thành đối tượng nhận, cho phép gọi các phương thức của nó mà không cần tiền tố rõ ràng. Kỹ thuật này được sử dụng trong gemfile của Bundler, các tệp cấu hình Rspec và các route Rails.

### #475. Tại sao nên triển khai respond_to_missing? cùng với method_missing?
**Mức độ:** `Senior`

Khi method_missing xử lý các lệnh gọi động, respond_to? mặc định trả về false cho những phương thức ma này. Bằng cách triển khai respond_to_missing?, tính nhất quán được đảm bảo: các phương thức được method_missing xử lý sẽ phản hồi đúng với respond_to? và method(:name) cũng sẽ hoạt động. Điều này ngăn ngừa các lỗi tinh vi trong quá trình introspection.

### #476. singleton class (eigenclass) của một đối tượng trong Ruby là gì?
**Mức độ:** `Senior`

singleton class là một lớp ẩn danh và vô hình được tạo tự động cho mỗi đối tượng Ruby. Nó nằm giữa đối tượng và lớp của nó trong chuỗi kế thừa. Các phương thức được định nghĩa trên một đối tượng cụ thể được lưu trữ trong singleton class của nó, cho phép hành vi riêng biệt cho từng instance mà không ảnh hưởng đến các đối tượng khác cùng lớp.

### #477. hook nào được kích hoạt khi một lớp kế thừa từ một lớp khác?
**Mức độ:** `Senior`

hook inherited được gọi trên lớp cha khi một lớp con được tạo. Nó nhận lớp con mới làm tham số, cho phép tự động đăng ký các lớp con, thêm hành vi mặc định hoặc cấu hình kế thừa. ActiveRecord::Base sử dụng nó để tự động cấu hình các model mới.

### #478. Làm thế nào để dùng send để gọi một method private trên một đối tượng?
**Mức độ:** `Senior`

Method send cho phép gọi bất kỳ method nào theo tên, bao gồm cả method private và protected. Nó nhận tên method (symbol hoặc chuỗi) theo sau là các đối số. Để tôn trọng tính đóng gói, hãy dùng public_send chỉ gọi các method public. send hữu ích cho việc kiểm thử hoặc metaprogramming có kiểm soát.

### #479. Sự khác biệt giữa module_eval và class_eval là gì?
**Mức độ:** `Senior`

module_eval và class_eval là các alias giống hệt nhau về mặt chức năng. Cả hai đều mở context của module hoặc class để đánh giá mã. Sự khác biệt thuần túy về mặt ngữ nghĩa: dùng class_eval trên một class và module_eval trên một module giúp cải thiện khả năng đọc mã, nhưng về mặt kỹ thuật chúng có thể thay thế cho nhau.

### #480. Hook method_added hoạt động như thế nào trong Ruby?
**Mức độ:** `Senior`

method_added là một hook của class được gọi tự động mỗi khi một instance method mới được định nghĩa trong class. Nó nhận tên method làm đối số (symbol). Điều này cho phép theo dõi, sửa đổi hoặc đăng ký method tại thời điểm định nghĩa. Còn có singleton_method_added dành cho các class method.

### #481. Ưu điểm của việc dùng prepend thay vì include cho một module là gì?
**Mức độ:** `Senior`

prepend chèn module trước class trong chuỗi kế thừa, cho phép module override các method của class và gọi super để thực thi phần triển khai gốc. Với include, module được chèn sau class, nên các method của nó không thể chặn các lời gọi đến chính các method của class.

### #482. Pattern Concern trong Rails hoạt động như thế nào cho metaprogramming?
**Mức độ:** `Senior`

ActiveSupport::Concern đơn giản hóa việc tạo các module mixin bằng cách cung cấp các khối included và class_methods. Khối included được thực thi khi module được include, và class_methods tự động định nghĩa các method của lớp mà không cần dùng extend một cách tường minh. Nó cũng giải quyết các vấn đề phụ thuộc giữa các module.

### #483. Nên dùng method nào để lấy danh sách ancestors của một lớp bao gồm cả các module?
**Mức độ:** `Senior`

Method ancestors trả về một mảng có thứ tự chứa chính lớp đó, tất cả các module được include/prepend, và tất cả các lớp cha cho đến BasicObject. Thứ tự này phản ánh chuỗi tra cứu method: Ruby tìm kiếm theo thứ tự này để giải quyết các lời gọi method, điều này rất quan trọng để hiểu hành vi của super.

### #484. Làm thế nào để dùng const_missing để nạp các hằng số một cách động?
**Mức độ:** `Senior`

const_missing được gọi khi một hằng số chưa được định nghĩa được tham chiếu. Nó nhận tên hằng số dưới dạng symbol và có thể định nghĩa nó một cách động hoặc nạp nó từ một tệp. Rails dùng nó cho việc autoloading lớp. Điều quan trọng là định nghĩa hằng số bằng const_set để tránh các lời gọi lặp lại tới const_missing.

### #485. Rủi ro chính của việc lạm dụng method_missing là gì?
**Mức độ:** `Senior`

method_missing duyệt qua toàn bộ chuỗi kế thừa trước khi được gọi, điều này ảnh hưởng đến hiệu năng. Ngoài ra, các ghost method làm phức tạp việc gỡ lỗi vì chúng không xuất hiện trong trace, và các lỗi gõ nhầm trôi qua một cách âm thầm. Tốt hơn nên tạo các method bằng define_method sau lần gọi đầu tiên qua method_missing.

### #486. alias_method hoạt động như thế nào để thay đổi hành vi của một method hiện có?
**Mức độ:** `Senior`

alias_method tạo một bản sao của method gốc dưới một tên mới, sau đó cho phép định nghĩa lại method gốc trong khi vẫn giữ được quyền truy cập vào phần triển khai cũ. Kỹ thuật này, được gọi là alias method chain, từng phổ biến trước Ruby 2.0. Ngày nay, prepend được ưa chuộng hơn vì sạch hơn và không gây ô nhiễm namespace.

### #487. Rails sử dụng metaprogramming như thế nào cho các thuộc tính động của ActiveRecord?
**Mức độ:** `Senior`

ActiveRecord sử dụng method_missing để chặn các lời gọi tới các cột của cơ sở dữ liệu và tạo các accessor một cách động. Vì lý do hiệu năng, sau lần gọi đầu tiên, nó dùng define_method để tạo các method thực sự. Các dynamic finder như find_by_email cũng dùng method_missing để phân tích tên method và xây dựng truy vấn.

### #488. Vai trò của binding trong bối cảnh metaprogramming của Ruby là gì?
**Mức độ:** `Senior`

Một binding bao đóng ngữ cảnh thực thi tại một thời điểm nhất định: các biến cục bộ, self và block hiện tại. Nó có thể được truyền cho eval để thực thi mã trong ngữ cảnh đã được nắm bắt đó. Các template ERB dùng binding để truy cập các biến của controller. Kernel#binding trả về binding của ngữ cảnh gọi.
