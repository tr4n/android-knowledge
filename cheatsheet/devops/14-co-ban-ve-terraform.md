# 14. Cơ bản về Terraform

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#287** (`Mid-level`) — Infrastructure as Code (IaC) là gì?
- **#288** (`Mid-level`) — Vai trò của một provider trong Terraform là gì?
- **#289** (`Mid-level`) — Resource trong Terraform là gì?
- **#290** (`Mid-level`) — Các biến đầu vào trong Terraform được dùng để làm gì?
- **#291** (`Mid-level`) — Vai trò của outputs trong Terraform là gì?
- **#292** (`Mid-level`) — Lệnh nào nên được thực thi đầu tiên trong một dự án Terraform mới?
- **#293** (`Mid-level`) — Terraform state là gì?
- **#294** (`Mid-level`) — Sự khác biệt giữa terraform plan và terraform apply là gì?
- **#295** (`Mid-level`) — Trong tình huống nào nên sử dụng remote backend cho Terraform state?
- **#296** (`Mid-level`) — State locking là gì và tại sao nó quan trọng?
- **#297** (`Mid-level`) — Terraform quản lý các phụ thuộc giữa các resource như thế nào?
- **#298** (`Mid-level`) — Data source trong Terraform là gì?
- **#299** (`Mid-level`) — Khi nào nên sử dụng các module Terraform?
- **#300** (`Mid-level`) — Workspace Terraform được dùng để làm gì?
- **#301** (`Mid-level`) — Làm thế nào để định nghĩa xác thực tùy chỉnh trên một biến Terraform?
- **#302** (`Mid-level`) — Nên sử dụng lệnh nào để hủy tất cả hạ tầng được quản lý bởi Terraform?
- **#303** (`Mid-level`) — Drift hạ tầng là gì và làm thế nào để phát hiện nó?
- **#304** (`Mid-level`) — Làm thế nào để sửa drift hạ tầng được Terraform phát hiện?
- **#305** (`Mid-level`) — Đâu là phương pháp tốt nhất để quản lý secret trong Terraform?
- **#306** (`Mid-level`) — Làm thế nào để import một resource hiện có vào Terraform state?
- **#307** (`Mid-level`) — Lệnh nào định dạng các tệp cấu hình Terraform theo quy ước?
- **#308** (`Mid-level`) — Làm thế nào để giải quyết lỗi state lock kéo dài sau khi bị gián đoạn bất thường?

---

## Câu hỏi & Câu trả lời nhanh

### #287. Infrastructure as Code (IaC) là gì?
**Mức độ:** `Mid-level`

Infrastructure as Code là một thực hành quản lý và cấp phát hạ tầng máy tính thông qua các tệp cấu hình mà máy có thể đọc được thay vì các quy trình thủ công. Phương pháp này cho phép quản lý phiên bản hạ tầng, tái tạo nó dễ dàng và áp dụng các thực hành phát triển phần mềm tương tự như code review và automated testing. Terraform là một trong những công cụ IaC phổ biến nhất vì nó không phụ thuộc cloud và sử dụng ngôn ngữ khai báo.

### #288. Vai trò của một provider trong Terraform là gì?
**Mức độ:** `Mid-level`

Một Terraform provider là một plugin cho phép Terraform tương tác với một nền tảng cloud, dịch vụ SaaS hoặc API cụ thể. Mỗi provider hiển thị các resource và data source riêng cho nền tảng đích. Ví dụ, provider AWS cho phép tạo instance EC2, bucket S3 và các dịch vụ AWS khác. Các provider phải được khai báo và khởi tạo bằng terraform init trước khi có thể được sử dụng.

### #289. Resource trong Terraform là gì?
**Mức độ:** `Mid-level`

Một Terraform resource đại diện cho một thành phần hạ tầng được quản lý bởi Terraform, như một instance máy ảo, một mạng hoặc một cơ sở dữ liệu. Các resource được khai báo trong các tệp cấu hình với một kiểu và một tên cục bộ duy nhất. Terraform sử dụng các khai báo này để tạo, sửa đổi hoặc xóa hạ tầng thực tế. Mỗi resource có các đối số cấu hình và các thuộc tính được export có thể sử dụng bởi các resource khác.

### #290. Các biến đầu vào trong Terraform được dùng để làm gì?
**Mức độ:** `Mid-level`

Các biến đầu vào cho phép tham số hóa các cấu hình Terraform mà không cần sửa đổi mã nguồn. Chúng làm cho các cấu hình có thể tái sử dụng và linh hoạt bằng cách bên ngoài hóa các giá trị có thể thay đổi tùy thuộc vào môi trường hoặc ngữ cảnh. Biến có thể có các kiểu được xác định, giá trị mặc định và các quy tắc xác thực. Chúng có thể được truyền qua các tệp tfvars, biến môi trường hoặc đối số dòng lệnh.

### #291. Vai trò của outputs trong Terraform là gì?
**Mức độ:** `Mid-level`

Terraform output cho phép phơi bày các giá trị quan trọng sau khi áp dụng một cấu hình, chẳng hạn như địa chỉ IP, định danh resource hoặc URL truy cập. Các giá trị này có thể được hiển thị trong console, được sử dụng bởi các cấu hình Terraform khác qua remote state, hoặc được tiêu thụ bởi các script bên ngoài. Output tạo điều kiện thuận lợi cho việc tích hợp với các công cụ khác và tài liệu hóa hạ tầng đã triển khai.

### #292. Lệnh nào nên được thực thi đầu tiên trong một dự án Terraform mới?
**Mức độ:** `Mid-level`

Lệnh terraform init phải được thực thi đầu tiên trong bất kỳ dự án Terraform mới nào. Nó khởi tạo thư mục làm việc bằng cách tải xuống các provider cần thiết, cấu hình backend cho lưu trữ state và chuẩn bị môi trường cho các lệnh tiếp theo. Nếu không có sự khởi tạo này, các lệnh khác như plan hoặc apply không thể hoạt động vì các plugin cần thiết không có sẵn.

### #293. Terraform state là gì?
**Mức độ:** `Mid-level`

Terraform state là một tệp ghi lại trạng thái hiện tại của hạ tầng được quản lý bởi Terraform. Nó chứa các ánh xạ giữa các resource được khai báo trong cấu hình và các resource thực tế trong cloud. Tệp này cho phép Terraform xác định những thay đổi nào cần thực hiện trong khi apply bằng cách so sánh trạng thái hiện tại với cấu hình mong muốn. State cũng chứa metadata và thông tin nhạy cảm phải được bảo vệ.

### #294. Sự khác biệt giữa terraform plan và terraform apply là gì?
**Mức độ:** `Mid-level`

Lệnh terraform plan tạo ra một kế hoạch thực thi cho thấy những thay đổi mà Terraform sẽ thực hiện mà không thực sự áp dụng chúng. Đó là một dry-run cho phép xác minh các sửa đổi trước khi thực thi chúng. Lệnh terraform apply thực sự thực hiện các thay đổi trên hạ tầng. Khuyến nghị luôn chạy plan trước apply để tránh bất ngờ và xác thực các thay đổi với nhóm nếu cần.

### #295. Trong tình huống nào nên sử dụng remote backend cho Terraform state?
**Mức độ:** `Mid-level`

Một remote backend là cần thiết khi nhiều người làm việc trên cùng một hạ tầng Terraform. Nó cho phép tập trung tệp state ở một vị trí được chia sẻ như S3, Azure Blob Storage hoặc Terraform Cloud. Remote backend cũng cung cấp state locking để ngăn các sửa đổi đồng thời, sao lưu tự động và bảo mật tốt hơn cho dữ liệu nhạy cảm trong state.

### #296. State locking là gì và tại sao nó quan trọng?
**Mức độ:** `Mid-level`

State locking là một cơ chế ngăn chặn nhiều người dùng hoặc tiến trình thực thi các thao tác Terraform đồng thời trên cùng một state. Khi một thao tác như apply đang được thực hiện, state bị khóa và các nỗ lực ghi khác bị chặn. Điều này ngăn chặn hư hỏng state và xung đột có thể xảy ra nếu hai người sửa đổi hạ tầng cùng một lúc. Hầu hết các remote backend hỗ trợ locking một cách tự nhiên.

### #297. Terraform quản lý các phụ thuộc giữa các resource như thế nào?
**Mức độ:** `Mid-level`

Terraform quản lý các phụ thuộc theo hai cách. Các phụ thuộc ngầm được tự động phát hiện khi một resource tham chiếu một thuộc tính của một resource khác. Các phụ thuộc rõ ràng có thể được định nghĩa với đối số depends_on cho các trường hợp mà sự phụ thuộc không hiển thị trong cấu hình. Terraform sử dụng các phụ thuộc này để xây dựng một đồ thị thực thi và xác định thứ tự chính xác để tạo và hủy các resource.

### #298. Data source trong Terraform là gì?
**Mức độ:** `Mid-level`

Một data source cho phép đọc thông tin về hạ tầng hiện có không được quản lý bởi cấu hình Terraform hiện tại. Khác với các resource tạo và quản lý hạ tầng, các data source chỉ thực hiện việc đọc. Chúng hữu ích để tham chiếu các resource được tạo thủ công, bởi các cấu hình Terraform khác hoặc bởi các công cụ khác. Các giá trị đã truy xuất có thể được sử dụng trong cấu hình hiện tại.

### #299. Khi nào nên sử dụng các module Terraform?
**Mức độ:** `Mid-level`

Các module Terraform được khuyến nghị khi các cấu hình hạ tầng cần được tái sử dụng trên nhiều dự án hoặc môi trường. Chúng cho phép đóng gói một tập hợp các resource liên quan thành một thành phần có thể tái sử dụng với các giao diện rõ ràng thông qua biến và output. Các module thúc đẩy tiêu chuẩn hóa, giảm trùng lặp mã và tạo điều kiện thuận lợi cho việc bảo trì. Terraform Registry cung cấp nhiều module cộng đồng sẵn sàng sử dụng.

### #300. Workspace Terraform được dùng để làm gì?
**Mức độ:** `Mid-level`

Workspace Terraform cho phép quản lý nhiều instance state cho cùng một cấu hình. Mỗi workspace có tệp state riêng, cho phép triển khai cùng một hạ tầng trong các môi trường khác nhau như development, staging và production với cùng một codebase. Workspace hữu ích cho các tình huống đơn giản, nhưng đối với những khác biệt phức tạp hơn giữa các môi trường, tốt hơn là sử dụng các thư mục hoặc module riêng biệt.

### #301. Làm thế nào để định nghĩa xác thực tùy chỉnh trên một biến Terraform?
**Mức độ:** `Mid-level`

Các biến Terraform hỗ trợ các khối xác thực tùy chỉnh cho phép định nghĩa các quy tắc xác thực với một điều kiện và một thông báo lỗi. Điều kiện là một biểu thức phải trả về true để giá trị được chấp nhận. Tính năng này cho phép phát hiện lỗi cấu hình sớm trong quá trình, ngay cả trước khi chạy terraform plan. Có thể định nghĩa nhiều khối xác thực trên cùng một biến.

### #302. Nên sử dụng lệnh nào để hủy tất cả hạ tầng được quản lý bởi Terraform?
**Mức độ:** `Mid-level`

Lệnh terraform destroy xóa tất cả các resource được quản lý bởi Terraform trong cấu hình hiện tại. Đầu tiên nó tạo ra một kế hoạch hủy diệt cho thấy tất cả các resource sẽ bị xóa, sau đó yêu cầu xác nhận trước khi tiếp tục. Lệnh này tôn trọng các phụ thuộc giữa các resource và xóa chúng theo thứ tự ngược lại với việc tạo. Khuyến nghị xem xét kỹ kế hoạch trước khi xác nhận việc hủy diệt.

### #303. Drift hạ tầng là gì và làm thế nào để phát hiện nó?
**Mức độ:** `Mid-level`

Drift hạ tầng xảy ra khi trạng thái thực tế của hạ tầng khác với những gì được ghi lại trong Terraform state. Điều này có thể xảy ra sau những thay đổi thủ công được thực hiện trực tiếp trong cloud console hoặc bởi các công cụ khác. Để phát hiện drift, chạy terraform plan sẽ so sánh trạng thái thực tế với state và hiển thị sự khác biệt. Lệnh terraform refresh cũng có thể cập nhật state để phản ánh trạng thái thực tế.

### #304. Làm thế nào để sửa drift hạ tầng được Terraform phát hiện?
**Mức độ:** `Mid-level`

Để sửa drift, có hai cách tiếp cận có thể. Cách đầu tiên là chạy terraform apply để Terraform đưa hạ tầng về trạng thái được định nghĩa trong cấu hình. Cách thứ hai là cập nhật cấu hình Terraform để phản ánh những thay đổi mong muốn nếu drift đại diện cho một cải tiến hợp pháp. Trước khi sửa, điều quan trọng là hiểu nguyên nhân của drift và đảm bảo rằng những sửa đổi thủ công không phải là cố ý.

### #305. Đâu là phương pháp tốt nhất để quản lý secret trong Terraform?
**Mức độ:** `Mid-level`

Secret không bao giờ được lưu dưới dạng văn bản thuần túy trong các tệp cấu hình Terraform hoặc được phiên bản hóa trong source control. Các phương pháp tốt nhất bao gồm việc sử dụng các secret manager như HashiCorp Vault, AWS Secrets Manager hoặc Azure Key Vault. Các biến có thể được đánh dấu là sensitive để che giá trị của chúng trong log. Vì state có thể chứa secret, nó phải được lưu trữ trong một backend an toàn với mã hóa được bật.

### #306. Làm thế nào để import một resource hiện có vào Terraform state?
**Mức độ:** `Mid-level`

Lệnh terraform import cho phép thêm một resource cloud hiện có vào Terraform state mà không cần tạo lại nó. Đầu tiên, block resource tương ứng phải được viết trong cấu hình, sau đó lệnh import được thực thi với địa chỉ resource Terraform và định danh resource trong cloud. Sau khi import, cần xác minh với terraform plan rằng cấu hình khớp với trạng thái thực tế và điều chỉnh nếu cần.

### #307. Lệnh nào định dạng các tệp cấu hình Terraform theo quy ước?
**Mức độ:** `Mid-level`

Lệnh terraform fmt tự động định dạng các tệp cấu hình theo các quy ước style của Terraform. Nó điều chỉnh thụt lề, căn chỉnh và khoảng cách để đảm bảo tính nhất quán trong toàn bộ dự án. Lệnh này có thể được tích hợp vào các pipeline CI/CD để xác minh rằng mã được gửi tuân thủ các quy ước. Tùy chọn -check cho phép xác minh định dạng mà không sửa đổi tệp, hữu ích cho việc xác thực tự động.

### #308. Làm thế nào để giải quyết lỗi state lock kéo dài sau khi bị gián đoạn bất thường?
**Mức độ:** `Mid-level`

Khi một thao tác Terraform bị gián đoạn bất thường, khóa trên state có thể vẫn hoạt động và chặn các thao tác tiếp theo. Lệnh terraform force-unlock cho phép giải phóng khóa này theo cách thủ công bằng cách sử dụng định danh lock được hiển thị trong thông báo lỗi. Lệnh này phải được sử dụng cẩn thận vì nó có thể gây ra vấn đề nếu một thao tác đang thực sự diễn ra. Khuyến nghị xác minh rằng không có tiến trình nào khác đang sử dụng state trước khi cưỡng chế mở khóa.
