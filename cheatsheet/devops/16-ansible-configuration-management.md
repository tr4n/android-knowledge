# 16. Ansible & Configuration Management

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#331** (`Mid-level`) — Playbook Ansible là gì?
- **#332** (`Mid-level`) — Vai trò của tệp inventory trong Ansible là gì?
- **#333** (`Mid-level`) — Module trong Ansible đại diện cho cái gì?
- **#334** (`Mid-level`) — Ansible kết nối với các host đích theo mặc định như thế nào?
- **#335** (`Mid-level`) — Nguyên tắc idempotence trong Ansible nghĩa là gì?
- **#336** (`Mid-level`) — Ansible sử dụng định dạng tệp nào cho các playbook của nó?
- **#337** (`Mid-level`) — Sự khác biệt chính giữa provisioning và configuration management là gì?
- **#338** (`Mid-level`) — Role trong Ansible là gì và tại sao nên sử dụng nó?
- **#339** (`Mid-level`) — Handlers là gì và khi nào chúng được thực thi?
- **#340** (`Mid-level`) — Làm thế nào để định nghĩa các biến dành riêng cho một nhóm host?
- **#341** (`Mid-level`) — Tại sao tính idempotent quan trọng trong môi trường sản xuất?
- **#342** (`Mid-level`) — Sự khác biệt giữa module và role trong Ansible là gì?
- **#343** (`Mid-level`) — Làm thế nào để quản lý dữ liệu nhạy cảm như mật khẩu trong Ansible?
- **#344** (`Mid-level`) — Module template trong Ansible cho phép làm gì?
- **#345** (`Mid-level`) — Làm thế nào để buộc thực thi một tác vụ với quyền root?
- **#346** (`Mid-level`) — Sự khác biệt giữa immutable infrastructure và quản lý cấu hình truyền thống là gì?
- **#347** (`Mid-level`) — Làm thế nào để kiểm tra một playbook mà không thực sự sửa đổi các host đích?
- **#348** (`Mid-level`) — Ansible Galaxy cho phép làm gì và sử dụng nó như thế nào?
- **#349** (`Mid-level`) — Làm thế nào để giới hạn việc thực thi playbook cho một tập hợp con của các host?
- **#350** (`Mid-level`) — Đâu là cách tốt nhất để tổ chức các biến trong một dự án Ansible phức tạp?

---

## Câu hỏi & Câu trả lời nhanh

### #331. Playbook Ansible là gì?
**Mức độ:** `Mid-level`

Playbook là một tệp YAML định nghĩa một loạt các tác vụ để thực thi trên các host đích. Nó tạo thành đơn vị cơ bản để điều phối các cấu hình trong Ansible. Playbook cho phép mô tả trạng thái mong muốn của các hệ thống một cách khai báo, tạo điều kiện thuận lợi cho tự động hóa lặp lại và quản lý cấu hình quy mô lớn.

### #332. Vai trò của tệp inventory trong Ansible là gì?
**Mức độ:** `Mid-level`

Tệp inventory liệt kê tất cả các host mà Ansible có thể thực thi tác vụ. Nó có thể ở định dạng INI hoặc YAML và cho phép nhóm các host theo các danh mục logic. Inventory cũng có thể định nghĩa các biến dành riêng cho host hoặc nhóm, tạo điều kiện thuận lợi cho việc quản lý cấu hình khác biệt dựa trên môi trường hoặc vai trò của máy chủ.

### #333. Module trong Ansible đại diện cho cái gì?
**Mức độ:** `Mid-level`

Module là một đơn vị mã có thể tái sử dụng thực hiện một hành động cụ thể trên hệ thống đích. Ansible cung cấp hàng trăm module tích hợp để quản lý các gói, tệp, dịch vụ, người dùng và nhiều hơn nữa. Các module được thiết kế idempotent, nghĩa là chúng có thể được thực thi nhiều lần mà không thay đổi kết quả cuối cùng nếu trạng thái mong muốn đã đạt được.

### #334. Ansible kết nối với các host đích theo mặc định như thế nào?
**Mức độ:** `Mid-level`

Ansible sử dụng SSH làm giao thức kết nối mặc định cho các hệ thống Unix và Linux. Cách tiếp cận agentless này loại bỏ nhu cầu cài đặt phần mềm bổ sung trên các máy đích. Xác thực có thể được thực hiện qua mật khẩu hoặc khóa SSH, trong đó khóa SSH được khuyến nghị vì lý do bảo mật và tự động hóa. Đối với các hệ thống Windows, Ansible sử dụng WinRM thay vì SSH.

### #335. Nguyên tắc idempotence trong Ansible nghĩa là gì?
**Mức độ:** `Mid-level`

Tính idempotent đảm bảo rằng việc thực thi cùng một tác vụ nhiều lần luôn tạo ra cùng một kết quả cuối cùng. Nếu trạng thái mong muốn đã đạt được, Ansible không thực hiện thay đổi. Nguyên tắc này là cơ bản đối với sự ổn định của hệ thống sản xuất, vì nó cho phép chạy lại playbook mà không có rủi ro tạo ra sự không nhất quán hoặc cấu hình trùng lặp. Các module Ansible được thiết kế để mặc định là idempotent.

### #336. Ansible sử dụng định dạng tệp nào cho các playbook của nó?
**Mức độ:** `Mid-level`

Ansible sử dụng định dạng YAML cho các playbook do tính dễ đọc và đơn giản của nó. YAML cho phép biểu diễn các cấu trúc dữ liệu phức tạp một cách rõ ràng và trực quan mà không yêu cầu kiến thức lập trình nâng cao. Việc thụt lề có ý nghĩa trong YAML và phải nhất quán để tránh lỗi parsing. Lựa chọn này tạo điều kiện thuận lợi cho sự cộng tác nhóm và bảo trì cấu hình.

### #337. Sự khác biệt chính giữa provisioning và configuration management là gì?
**Mức độ:** `Mid-level`

Provisioning liên quan đến việc tạo và khởi tạo các tài nguyên hạ tầng mới, trong khi configuration management xử lý trạng thái và các tham số của tài nguyên hiện có. Provisioning tạo ra các server, mạng hoặc cơ sở dữ liệu, trong khi configuration management cài đặt các gói, cấu hình dịch vụ và duy trì tính nhất quán. Ansible có thể xử lý cả hai khía cạnh nhưng đặc biệt xuất sắc trong configuration management thông qua phương pháp tiếp cận khai báo và idempotent của nó.

### #338. Role trong Ansible là gì và tại sao nên sử dụng nó?
**Mức độ:** `Mid-level`

Role là một cấu trúc tổ chức nhóm các tác vụ, biến, tệp và template liên quan đến một chức năng cụ thể. Role thúc đẩy khả năng tái sử dụng và tính mô-đun của mã Ansible. Chúng tuân theo cấu trúc thư mục được chuẩn hóa, tạo điều kiện thuận lợi cho việc chia sẻ và bảo trì. Ví dụ, một role nginx sẽ chứa tất cả các tác vụ cần thiết để cài đặt và cấu hình nginx, làm cho mã này có thể tái sử dụng trên các dự án khác nhau.

### #339. Handlers là gì và khi nào chúng được thực thi?
**Mức độ:** `Mid-level`

Handlers là các tác vụ đặc biệt chỉ được kích hoạt khi một tác vụ thông báo cho chúng thực hiện thay đổi. Chúng thực thi một lần vào cuối playbook, ngay cả khi được thông báo nhiều lần. Handlers thường được sử dụng để khởi động lại các dịch vụ sau khi thay đổi cấu hình. Cách tiếp cận này tránh việc khởi động lại không cần thiết và tối ưu hóa việc thực thi playbook bằng cách nhóm các hành động hoàn tất.

### #340. Làm thế nào để định nghĩa các biến dành riêng cho một nhóm host?
**Mức độ:** `Mid-level`

Các biến nhóm được định nghĩa trong thư mục group_vars với một tệp được đặt tên theo nhóm. Ví dụ, group_vars/webservers.yml sẽ chứa các biến cho tất cả các host trong nhóm webservers. Tổ chức này tạo điều kiện thuận lợi cho việc quản lý các cấu hình khác biệt theo môi trường hoặc role. Các biến cũng có thể được định nghĩa trực tiếp trong tệp inventory, nhưng cách tiếp cận group_vars được ưu tiên vì khả năng bảo trì và rõ ràng.

### #341. Tại sao tính idempotent quan trọng trong môi trường sản xuất?
**Mức độ:** `Mid-level`

Tính idempotent cho phép chạy lại playbook một cách an toàn mà không có rủi ro tạo ra sự không nhất quán hoặc cấu hình trùng lặp. Trong sản xuất, đặc tính này là rất quan trọng vì nó cho phép sửa chữa nhanh chóng, triển khai lặp lại và hội tụ về trạng thái mong muốn mà không có tác dụng phụ. Các thao tác idempotent cũng đảm bảo rằng rollback và sửa chữa khẩn cấp có thể được áp dụng mà không sợ làm cho tình hình tồi tệ hơn.

### #342. Sự khác biệt giữa module và role trong Ansible là gì?
**Mức độ:** `Mid-level`

Module là một đơn vị thực thi nguyên tử thực hiện một hành động cụ thể, trong khi role là một cấu trúc tổ chức nhóm nhiều tác vụ, biến và tài nguyên. Module là các khối xây dựng cơ bản được sử dụng trong các tác vụ, trong khi role điều phối nhiều module để hoàn thành một chức năng hoàn chỉnh. Ví dụ, module apt cài đặt một gói, trong khi role webserver sử dụng nhiều module để cài đặt, cấu hình và khởi động một web server hoàn chỉnh.

### #343. Làm thế nào để quản lý dữ liệu nhạy cảm như mật khẩu trong Ansible?
**Mức độ:** `Mid-level`

Ansible Vault cho phép mã hóa các tệp chứa dữ liệu nhạy cảm như mật khẩu hoặc khóa API. Các tệp được mã hóa vẫn an toàn trong kho lưu trữ Git, được bảo vệ bằng khóa mã hóa. Ansible Vault hỗ trợ mã hóa toàn bộ tệp hoặc các biến riêng lẻ. Cách tiếp cận này tránh lưu trữ bí mật ở dạng văn bản thuần và tạo điều kiện thuận lợi cho việc chia sẻ an toàn các cấu hình nhạy cảm giữa các thành viên trong nhóm.

### #344. Module template trong Ansible cho phép làm gì?
**Mức độ:** `Mid-level`

Module template tạo các tệp cấu hình động bằng cách sử dụng công cụ template Jinja2. Nó cho phép chèn các biến, sử dụng điều kiện và vòng lặp để tạo các cấu hình được tùy chỉnh theo host hoặc môi trường. Ví dụ, một template có thể tạo một tệp cấu hình nginx khác nhau tùy thuộc vào việc server đang ở môi trường sản xuất hay phát triển, tự động điều chỉnh các tham số như port hoặc domain.

### #345. Làm thế nào để buộc thực thi một tác vụ với quyền root?
**Mức độ:** `Mid-level`

Lệnh become với become_user root cho phép nâng cao quyền để thực thi một tác vụ. Theo mặc định, become sử dụng sudo nhưng có thể được cấu hình để sử dụng su hoặc các cơ chế khác. Việc leo thang đặc quyền này rất cần thiết cho các tác vụ quản trị như cài đặt các gói hệ thống hoặc sửa đổi các tệp được bảo vệ. Lệnh có thể được áp dụng ở cấp playbook, role hoặc tác vụ riêng lẻ tùy theo nhu cầu.

### #346. Sự khác biệt giữa immutable infrastructure và quản lý cấu hình truyền thống là gì?
**Mức độ:** `Mid-level`

Immutable infrastructure liên quan đến việc thay thế hoàn toàn các server thay vì sửa đổi chúng tại chỗ. Khi cần một bản cập nhật, các instance mới được tạo với cấu hình mong muốn, sau đó các instance cũ bị hủy. Quản lý cấu hình truyền thống sửa đổi các server hiện có theo cách tăng dần. Cách tiếp cận immutable giảm độ trôi cấu hình và tạo điều kiện thuận lợi cho rollback nhưng đòi hỏi sự điều phối tinh vi hơn và cơ sở hạ tầng thích ứng với provisioning nhanh.

### #347. Làm thế nào để kiểm tra một playbook mà không thực sự sửa đổi các host đích?
**Mức độ:** `Mid-level`

Tùy chọn --check kích hoạt chế độ dry-run mô phỏng việc thực thi mà không áp dụng các thay đổi. Tính năng này cho phép xác thực logic playbook và xác định các thay đổi sẽ được thực hiện. Kết hợp --check với --diff hiển thị sự khác biệt chính xác sẽ được áp dụng cho các tệp. Chế độ này đặc biệt hữu ích trong sản xuất để xác minh tác động của playbook trước khi thực thi thực tế, mặc dù nó không phát hiện tất cả các vấn đề tiềm ẩn liên quan đến các phụ thuộc tác vụ.

### #348. Ansible Galaxy cho phép làm gì và sử dụng nó như thế nào?
**Mức độ:** `Mid-level`

Ansible Galaxy là một kho lưu trữ cộng đồng các role được xây dựng sẵn và đã thử nghiệm có thể tái sử dụng trong các dự án. Lệnh ansible-galaxy install tải xuống các role được xuất bản bởi cộng đồng hoặc các công ty. Galaxy tạo điều kiện thuận lợi cho việc chia sẻ các thực hành tốt nhất và tăng tốc phát triển bằng cách tránh phát minh lại bánh xe. Nên kiểm tra chất lượng và bảo trì các role trước khi sử dụng chúng trong môi trường sản xuất, và đặt phiên bản chúng trong tệp requirements.yml để đảm bảo khả năng tái tạo.

### #349. Làm thế nào để giới hạn việc thực thi playbook cho một tập hợp con của các host?
**Mức độ:** `Mid-level`

Tùy chọn --limit hạn chế việc thực thi cho các host hoặc nhóm cụ thể mà không sửa đổi playbook. Tính năng này rất cần thiết cho việc triển khai tiến triển, kiểm tra trên một tập hợp con của các server hoặc can thiệp khẩn cấp trên các host cụ thể. Ví dụ, --limit webservers:&staging sẽ chỉ nhắm vào các host nằm trong cả hai nhóm webservers và staging. Cách tiếp cận linh hoạt này tránh tạo nhiều phiên bản của cùng một playbook.

### #350. Đâu là cách tốt nhất để tổ chức các biến trong một dự án Ansible phức tạp?
**Mức độ:** `Mid-level`

Hệ thống phân cấp được khuyến nghị sử dụng nhiều cấp độ ưu tiên: group_vars cho các cấu hình được chia sẻ theo nhóm, host_vars cho các cấu hình dành riêng cho host, và các biến role cho các giá trị mặc định. Tổ chức này tuân theo nguyên tắc tính đặc thù tăng dần, trong đó các biến cụ thể hơn ghi đè lên các biến chung hơn. Khuyến nghị nên ghi lại rõ ràng thứ tự ưu tiên và sử dụng tên biến có tiền tố để tránh xung đột giữa các role.
