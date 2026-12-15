# 03. Shell Scripting & Bash

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#43** (`Mid-level`) — Cú pháp đúng để khai báo một biến trong Bash là gì?
- **#44** (`Mid-level`) — Làm thế nào để truy cập giá trị của một biến tên USERNAME trong Bash?
- **#45** (`Mid-level`) — Lệnh nào cho phép xuất một biến để có thể truy cập được bởi các tiến trình con?
- **#46** (`Mid-level`) — Làm thế nào để bắt mã thoát của lệnh được thực thi cuối cùng?
- **#47** (`Mid-level`) — Cú pháp đúng cho điều kiện if trong Bash là gì?
- **#48** (`Mid-level`) — Toán tử nào được sử dụng để kiểm tra xem một tệp có tồn tại và là một tệp thông thường?
- **#49** (`Mid-level`) — Sự khác biệt giữa toán tử == và -eq trong các bài kiểm tra Bash là gì?
- **#50** (`Mid-level`) — Làm thế nào để thực hiện vòng lặp for lặp qua một chuỗi số từ 1 đến 10?
- **#51** (`Mid-level`) — Làm thế nào để lặp qua tất cả các tệp .txt trong một thư mục với vòng lặp for?
- **#52** (`Mid-level`) — Cú pháp đúng của vòng lặp while trong Bash là gì?
- **#53** (`Mid-level`) — Làm thế nào để đọc một tệp từng dòng với vòng lặp while?
- **#54** (`Mid-level`) — Cú pháp đúng để định nghĩa một hàm trong Bash là gì?
- **#55** (`Mid-level`) — Làm thế nào để truy cập các đối số được truyền vào hàm Bash?
- **#56** (`Mid-level`) — Làm thế nào để trả về một giá trị từ một hàm Bash?
- **#57** (`Mid-level`) — Toán tử pipe | làm gì trong Bash?
- **#58** (`Mid-level`) — Sự khác biệt giữa > và >> cho việc chuyển hướng đầu ra là gì?
- **#59** (`Mid-level`) — Làm thế nào để chuyển hướng cả đầu ra chuẩn và đầu ra lỗi đến một tệp?
- **#60** (`Mid-level`) — Sự khác biệt giữa $@ và $* để truy cập tất cả các đối số là gì?
- **#61** (`Mid-level`) — Làm thế nào để xử lý lỗi đúng cách trong một script Bash với set -e?
- **#62** (`Mid-level`) — Lệnh nào cho phép gỡ lỗi một script bằng cách hiển thị mỗi lệnh trước khi thực thi?

---

## Câu hỏi & Câu trả lời nhanh

### #43. Cú pháp đúng để khai báo một biến trong Bash là gì?
**Mức độ:** `Mid-level`

Trong Bash, một biến được khai báo mà không có dấu đô la và không có khoảng trắng xung quanh dấu bằng. Tên biến phải bắt đầu bằng một chữ cái hoặc dấu gạch dưới. Để sử dụng giá trị của biến, hãy thêm dấu đô la ($) trước tên của nó. Khoảng trắng xung quanh dấu bằng gây ra lỗi cú pháp vì Bash diễn giải chúng như các đối số lệnh riêng biệt.

### #44. Làm thế nào để truy cập giá trị của một biến tên USERNAME trong Bash?
**Mức độ:** `Mid-level`

Để truy cập giá trị của một biến, hãy thêm dấu đô la ($) trước tên của nó. Cú pháp $USERNAME truy xuất giá trị được lưu trữ trong biến. Cú pháp ${USERNAME} cũng có thể được sử dụng, cung cấp nhiều tính linh hoạt hơn, đặc biệt là cho việc nối chuỗi hoặc sử dụng các modifier. Không có dấu đô la, Bash diễn giải USERNAME như một chuỗi ký tự và không phải là tham chiếu biến.

### #45. Lệnh nào cho phép xuất một biến để có thể truy cập được bởi các tiến trình con?
**Mức độ:** `Mid-level`

Lệnh export làm cho một biến môi trường có sẵn cho tất cả các tiến trình con được khởi chạy từ shell hiện tại. Không có export, một biến chỉ tồn tại trong shell hiện tại và không được chuyển đến các tiến trình con. Sự phân biệt này rất quan trọng khi viết các script gọi các script hoặc chương trình khác. Có thể kết hợp khai báo và export trên một dòng với export VAR=gia_tri.

### #46. Làm thế nào để bắt mã thoát của lệnh được thực thi cuối cùng?
**Mức độ:** `Mid-level`

Biến đặc biệt $? luôn chứa mã thoát của lệnh được thực thi cuối cùng. Mã 0 cho biết thành công, trong khi mã khác 0 báo hiệu lỗi. Điều quan trọng là phải bắt giá trị này ngay sau khi thực thi lệnh, vì nó bị ghi đè sau mỗi lệnh mới. Biến này rất cần thiết cho việc xử lý lỗi mạnh mẽ trong các script Bash.

### #47. Cú pháp đúng cho điều kiện if trong Bash là gì?
**Mức độ:** `Mid-level`

Cú pháp của một điều kiện if trong Bash bắt đầu bằng từ khóa if theo sau bởi một lệnh test trong dấu ngoặc vuông, sau đó là then trên dòng tiếp theo hoặc sau dấu chấm phẩy. Cấu trúc phải kết thúc bằng fi (if ngược). Khoảng trắng sau dấu ngoặc mở và trước dấu ngoặc đóng là bắt buộc. Lệnh test hoặc dấu ngoặc đơn [ ] là tương đương, trong khi dấu ngoặc kép [[ ]] cung cấp chức năng mở rộng.

### #48. Toán tử nào được sử dụng để kiểm tra xem một tệp có tồn tại và là một tệp thông thường?
**Mức độ:** `Mid-level`

Toán tử -f kiểm tra một đường dẫn tồn tại và nó là một tệp thông thường (không phải thư mục, liên kết tượng trưng hoặc loại tệp đặc biệt khác). Việc kiểm tra này thường được sử dụng trước khi đọc hoặc thao tác một tệp trong một script. Để đơn giản kiểm tra sự tồn tại mà không quan tâm đến loại, hãy sử dụng -e. Đối với một thư mục, hãy sử dụng -d. Các toán tử này được sử dụng với lệnh test hoặc giữa các dấu ngoặc vuông.

### #49. Sự khác biệt giữa toán tử == và -eq trong các bài kiểm tra Bash là gì?
**Mức độ:** `Mid-level`

Toán tử == thực hiện so sánh chuỗi, trong khi -eq thực hiện so sánh số. Sử dụng == để so sánh số có thể cho kết quả không chính xác vì so sánh là theo từ điển (10 được coi là nhỏ hơn 2 dưới dạng chuỗi). Ngược lại, -eq chỉ nên được sử dụng với số nguyên. Đối với số, cũng có -lt (nhỏ hơn), -gt (lớn hơn), -le (nhỏ hơn hoặc bằng) và -ge (lớn hơn hoặc bằng).

### #50. Làm thế nào để thực hiện vòng lặp for lặp qua một chuỗi số từ 1 đến 10?
**Mức độ:** `Mid-level`

Cú pháp for i in {1..10} sử dụng mở rộng dấu ngoặc nhọn của Bash để tự động tạo chuỗi từ 1 đến 10. Cách tiếp cận này ngắn gọn và hiệu quả hơn so với viết thủ công tất cả các số. Cũng có thể sử dụng lệnh seq hoặc cú pháp kiểu C với for ((i=1; i<=10; i++)). Mở rộng dấu ngoặc nhọn cũng hỗ trợ các bước tùy chỉnh như {1..10..2} cho các số lẻ.

### #51. Làm thế nào để lặp qua tất cả các tệp .txt trong một thư mục với vòng lặp for?
**Mức độ:** `Mid-level`

Cú pháp for file in *.txt sử dụng globbing của Bash để mở rộng mẫu *.txt thành danh sách tất cả các tệp khớp trong thư mục hiện tại. Cách tiếp cận này an toàn và xử lý đúng các tên tệp có khoảng trắng. Điều quan trọng là luôn đặt biến trong dấu ngoặc kép trong vòng lặp ("$file") để xử lý khoảng trắng. Để bao gồm các thư mục con, hãy sử dụng **/*.txt với tùy chọn globstar được bật.

### #52. Cú pháp đúng của vòng lặp while trong Bash là gì?
**Mức độ:** `Mid-level`

Vòng lặp while trong Bash bắt đầu bằng từ khóa while theo sau bởi một điều kiện kiểm tra, sau đó là do, các lệnh sẽ thực thi, và kết thúc bằng done. Vòng lặp tiếp tục miễn là điều kiện đúng (trả về 0). Việc sử dụng while với read để đọc một tệp từng dòng hoặc với một điều kiện số là phổ biến. Vòng lặp until ngược lại với while và thực thi miễn là điều kiện sai.

### #53. Làm thế nào để đọc một tệp từng dòng với vòng lặp while?
**Mức độ:** `Mid-level`

Cấu trúc while IFS= read -r line sử dụng read để đọc từng dòng từ tệp được chuyển hướng. IFS= bảo toàn các khoảng trắng đầu và cuối dòng, và -r ngăn việc giải thích dấu gạch chéo ngược. Chuyển hướng < file.txt cung cấp các dòng làm đầu vào. Phương pháp này mạnh mẽ và xử lý đúng các ký tự đặc biệt. Cách thay thế với cat file | while read không được khuyến khích vì nó tạo ra một subshell có thể gây ra vấn đề với các biến.

### #54. Cú pháp đúng để định nghĩa một hàm trong Bash là gì?
**Mức độ:** `Mid-level`

Một hàm trong Bash có thể được định nghĩa bằng function name { commands; } hoặc đơn giản là name() { commands; }. Cả hai cú pháp đều tương đương, mặc dù cú pháp thứ hai có tính di động cao hơn (tương thích POSIX). Dấu ngoặc nhọn có thể trên cùng một dòng hoặc tách biệt. Các hàm phải được định nghĩa trước khi được gọi trong script. Không cần khai báo các tham số trong signature, chúng có thể truy cập qua $1, $2, v.v.

### #55. Làm thế nào để truy cập các đối số được truyền vào hàm Bash?
**Mức độ:** `Mid-level`

Trong một hàm Bash, các đối số có thể truy cập qua các biến vị trí $1, $2, $3, v.v. Biến $0 chứa tên script (không phải tên hàm). $# cho biết số lượng đối số, $@ đại diện cho tất cả các đối số dưới dạng danh sách và $* kết hợp chúng thành một chuỗi duy nhất. Khuyến nghị sử dụng "$@" trong dấu ngoặc kép để bảo toàn các đối số chứa khoảng trắng. Không có giới hạn về số lượng đối số, nhưng vượt quá $9, hãy sử dụng ${10}, ${11}, v.v.

### #56. Làm thế nào để trả về một giá trị từ một hàm Bash?
**Mức độ:** `Mid-level`

Trong Bash, return chỉ có thể trả về một mã trạng thái số nguyên từ 0 đến 255 (0 cho thành công). Để trả về dữ liệu, hãy sử dụng echo để xuất giá trị, sau đó bắt nó bằng việc thay thế lệnh trong bên gọi. Ví dụ: result=$(my_function). Cách tiếp cận này cho phép trả về chuỗi hoặc các giá trị phức tạp. Cũng có thể sửa đổi các biến toàn cục, nhưng cách này kém sạch sẽ hơn và có thể tạo ra các tác dụng phụ không mong muốn.

### #57. Toán tử pipe | làm gì trong Bash?
**Mức độ:** `Mid-level`

Pipe | kết nối đầu ra chuẩn của một lệnh với đầu vào chuẩn của lệnh tiếp theo, cho phép xâu chuỗi các lệnh. Cách tiếp cận này tuân theo triết lý Unix về việc kết hợp các công cụ đơn giản để hoàn thành các tác vụ phức tạp. Pipe được thực thi song song và tạo subshell cho mỗi lệnh. Cần lưu ý rằng chỉ có đầu ra chuẩn (stdout) được truyền theo mặc định, không phải đầu ra lỗi (stderr), trừ khi được chuyển hướng rõ ràng bằng 2>&1.

### #58. Sự khác biệt giữa > và >> cho việc chuyển hướng đầu ra là gì?
**Mức độ:** `Mid-level`

Toán tử > ghi đè nội dung của tệp đích nếu nó đã tồn tại, trong khi >> nối thêm (append) vào cuối tệp mà không xóa nội dung hiện có. Nếu tệp không tồn tại, cả hai toán tử đều tạo nó. Sử dụng > nhầm có thể dẫn đến mất dữ liệu không thể phục hồi, vì vậy việc chọn đúng toán tử là rất quan trọng. Để an toàn hơn, tùy chọn noclobber của Bash có thể ngăn việc ghi đè ngẫu nhiên bằng >.

### #59. Làm thế nào để chuyển hướng cả đầu ra chuẩn và đầu ra lỗi đến một tệp?
**Mức độ:** `Mid-level`

Cú pháp &> file hoặc >file 2>&1 chuyển hướng cả stdout (descriptor 1) và stderr (descriptor 2) đến cùng một tệp. Thứ tự rất quan trọng trong dạng thứ hai: 2>&1 có nghĩa là chuyển hướng stderr đến nơi stdout hiện đang trỏ. Dạng đầu tiên &> ngắn gọn hơn và được khuyến nghị trong Bash hiện đại. Chuyển hướng kết hợp này hữu ích để bắt tất cả các thông báo từ một script, bao gồm cả lỗi, trong một tệp log duy nhất.

### #60. Sự khác biệt giữa $@ và $* để truy cập tất cả các đối số là gì?
**Mức độ:** `Mid-level`

Khi được đặt trong dấu ngoặc kép, "$@" giữ mỗi đối số như một phần tử riêng biệt, trong khi "$*" kết hợp tất cả các đối số thành một chuỗi đơn được phân tách bằng ký tự đầu tiên của IFS (mặc định là khoảng trắng). Không có dấu ngoặc kép, $@ và $* hoạt động giống nhau. Thường được khuyến nghị sử dụng "$@" để bảo toàn đúng các đối số chứa khoảng trắng khi truyền cho các hàm hoặc lệnh khác. Sự phân biệt này rất quan trọng cho việc xử lý đối số mạnh mẽ.

### #61. Làm thế nào để xử lý lỗi đúng cách trong một script Bash với set -e?
**Mức độ:** `Mid-level`

Tùy chọn set -e (hoặc set -o errexit) khiến script dừng ngay lập tức nếu một lệnh trả về mã thoát khác 0. Phương pháp này cải thiện tính mạnh mẽ bằng cách ngăn script tiếp tục sau một lỗi. Tuy nhiên, set -e không áp dụng trong một số ngữ cảnh nhất định như điều kiện if hoặc pipeline. Thường được kết hợp với set -u (lỗi nếu biến không được định nghĩa) và set -o pipefail (lỗi nếu một lệnh trong pipeline thất bại). Dạng ngắn là set -euo pipefail.

### #62. Lệnh nào cho phép gỡ lỗi một script bằng cách hiển thị mỗi lệnh trước khi thực thi?
**Mức độ:** `Mid-level`

Tùy chọn set -x (hoặc set -o xtrace) bật chế độ trace hiển thị mỗi lệnh trên stderr trước với tiền tố PS4 (mặc định là +) trước khi thực thi. Điều này cho phép theo dõi luồng thực thi và xác định nơi lỗi xảy ra. Có thể tạm thời tắt trace bằng set +x. Để gỡ lỗi nâng cao hơn, PS4 có thể được tùy chỉnh để hiển thị số dòng bằng export PS4='+(${LINENO}): '. Kỹ thuật này rất cần thiết để gỡ lỗi các script phức tạp.
