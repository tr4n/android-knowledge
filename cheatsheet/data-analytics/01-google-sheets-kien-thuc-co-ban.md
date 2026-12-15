# 01. Google Sheets - Kiến thức cơ bản

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Tham chiếu ô nào chỉ định ô nằm ở cột B, hàng 5?
- **#2** (`Junior`) — Sự khác biệt giữa tham chiếu tương đối (A1) và tham chiếu tuyệt đối ($A$1) là gì?
- **#3** (`Junior`) — Công thức nào tính tổng các giá trị từ A1 đến A10?
- **#4** (`Junior`) — Hàm nào tính trung bình của một phạm vi ô?
- **#5** (`Junior`) — Hàm COUNT trong Google Sheets làm gì?
- **#6** (`Junior`) — Hàm nào trả về giá trị nhỏ nhất trong một phạm vi ô?
- **#7** (`Junior`) — Định dạng có điều kiện được sử dụng để làm gì trong Google Sheets?
- **#8** (`Junior`) — Trong danh sách doanh số hàng tháng (A1:A12), công thức nào tính tổng doanh số?
- **#9** (`Junior`) — Công thức nào đếm số đơn hàng lớn hơn 100€ trong phạm vi B2:B50?
- **#10** (`Junior`) — Để tính tổng doanh số chỉ cho sản phẩm "Laptop" (cột A) với số tiền ở cột B (hàng 2 đến 100), nên sử dụng công thức nào?
- **#11** (`Junior`) — Tính năng nào cho phép tạm thời ẩn một số hàng dựa trên các tiêu chí cụ thể?
- **#12** (`Junior`) — Chức năng chính của việc sắp xếp dữ liệu trong Google Sheets là gì?
- **#13** (`Junior`) — Xác thực dữ liệu trong ô được sử dụng để làm gì?
- **#14** (`Junior`) — Trong bảng điểm học sinh (B2:B30), công thức nào tìm điểm cao nhất?
- **#15** (`Junior`) — Khi sao chép công thức =A1*$B$1 từ ô C1 sang C2, công thức trong C2 trở thành gì?
- **#16** (`Junior`) — Công thức nào đếm số ô trống trong phạm vi D1:D20?
- **#17** (`Junior`) — Làm thế nào để tạo tham chiếu hỗn hợp chỉ khóa cột B nhưng để hàng tự do?
- **#18** (`Junior`) — Để áp dụng định dạng có điều kiện làm cho tất cả các giá trị âm có màu đỏ, nên sử dụng loại quy tắc nào?
- **#19** (`Junior`) — Trong danh sách sản phẩm với số lượng (A2:A50) và đơn giá (B2:B50), công thức nào tính tổng giá trị hàng tồn kho?
- **#20** (`Junior`) — Tổ hợp hàm nào tính trung bình chỉ của các giá trị lớn hơn 50 trong phạm vi C2:C100?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Tham chiếu ô nào chỉ định ô nằm ở cột B, hàng 5?
**Mức độ:** `Junior`

Trong Google Sheets, tham chiếu ô luôn sử dụng chữ cái cột theo sau là số hàng. Cột B với hàng 5 do đó cho ra B5. Ký hiệu này cho phép xác định chính xác từng ô trong bảng tính.

### #2. Sự khác biệt giữa tham chiếu tương đối (A1) và tham chiếu tuyệt đối ($A$1) là gì?
**Mức độ:** `Junior`

Tham chiếu tương đối tự động thay đổi khi được sao chép sang các ô khác, thích ứng với vị trí mới. Tham chiếu tuyệt đối vẫn cố định bất kể công thức được sao chép ở đâu. Dấu đô la khóa cột và hàng, điều này rất cần thiết để tham chiếu các giá trị không đổi trong tính toán.

### #3. Công thức nào tính tổng các giá trị từ A1 đến A10?
**Mức độ:** `Junior`

Hàm SUM cộng tất cả các số trong phạm vi được chỉ định. Cú pháp chính xác sử dụng dấu hai chấm để xác định một phạm vi ô liên tục. Hàm này là một trong những hàm được sử dụng phổ biến nhất để tổng hợp nhanh dữ liệu số mà không cần phải cộng thủ công từng cái một.

### #4. Hàm nào tính trung bình của một phạm vi ô?
**Mức độ:** `Junior`

Hàm AVERAGE tính trung bình cộng bằng cách cộng tất cả các giá trị trong một phạm vi và chia cho số lượng giá trị. Đây là một công cụ thống kê cơ bản thiết yếu để phân tích xu hướng trung tâm trong một tập hợp dữ liệu số.

### #5. Hàm COUNT trong Google Sheets làm gì?
**Mức độ:** `Junior`

Hàm COUNT chỉ đếm các ô chứa giá trị số trong một phạm vi nhất định. Nó bỏ qua các ô trống, văn bản và giá trị boolean. Sự phân biệt này rất quan trọng vì nó cho phép bạn biết có bao nhiêu điểm dữ liệu số có thể khai thác được trong một tập hợp.

### #6. Hàm nào trả về giá trị nhỏ nhất trong một phạm vi ô?
**Mức độ:** `Junior`

Hàm MIN quét một phạm vi ô và xác định giá trị số nhỏ nhất. Nó đặc biệt hữu ích để nhanh chóng tìm điểm thấp nhất trong một tập dữ liệu, chẳng hạn như giá thấp nhất, nhiệt độ tối thiểu hoặc điểm thấp nhất.

### #7. Định dạng có điều kiện được sử dụng để làm gì trong Google Sheets?
**Mức độ:** `Junior`

Định dạng có điều kiện tự động áp dụng các kiểu trực quan cho các ô dựa trên các quy tắc đã xác định. Nó cho phép làm nổi bật các xu hướng, giá trị ngoại lai hoặc các vấn đề trong dữ liệu mà không cần sửa đổi nội dung của chúng. Đây là một công cụ mạnh mẽ để trực quan hóa và phân tích nhanh các tập dữ liệu lớn.

### #8. Trong danh sách doanh số hàng tháng (A1:A12), công thức nào tính tổng doanh số?
**Mức độ:** `Junior`

Để có được tổng doanh số hàng tháng, tất cả các giá trị trong phạm vi phải được cộng lại. Hàm SUM được thiết kế chính xác cho mục đích này, tổng hợp hiệu quả tất cả các giá trị số trong một phạm vi liên tục. Đây là phương pháp tiêu chuẩn để tính tổng trong phân tích dữ liệu kinh doanh.

### #9. Công thức nào đếm số đơn hàng lớn hơn 100€ trong phạm vi B2:B50?
**Mức độ:** `Junior`

Hàm COUNTIF đếm các ô đáp ứng một tiêu chí cụ thể. Cú pháp yêu cầu trước tiên là phạm vi cần phân tích, sau đó là tiêu chí trong dấu ngoặc kép. Toán tử > theo sau là giá trị cho phép chỉ đếm các số tiền vượt quá ngưỡng đã đặt, điều này hữu ích để phân đoạn dữ liệu.

### #10. Để tính tổng doanh số chỉ cho sản phẩm "Laptop" (cột A) với số tiền ở cột B (hàng 2 đến 100), nên sử dụng công thức nào?
**Mức độ:** `Junior`

Hàm SUMIF tính tổng các giá trị từ một phạm vi dựa trên tiêu chí được xác định trong phạm vi khác. Nó yêu cầu ba đối số: phạm vi tiêu chí, tiêu chí cần kiểm tra và phạm vi giá trị cần tính tổng. Hàm này cần thiết để tạo các tổng phụ có điều kiện trong phân tích dữ liệu được phân đoạn.

### #11. Tính năng nào cho phép tạm thời ẩn một số hàng dựa trên các tiêu chí cụ thể?
**Mức độ:** `Junior`

Lọc cho phép tạm thời ẩn các hàng không khớp với các tiêu chí đã chọn, mà không cần xóa hoặc sửa đổi dữ liệu. Đây là một công cụ khám phá cần thiết cho phép tập trung vào một tập hợp con dữ liệu có liên quan trong khi vẫn giữ toàn bộ tập dữ liệu nguyên vẹn.

### #12. Chức năng chính của việc sắp xếp dữ liệu trong Google Sheets là gì?
**Mức độ:** `Junior`

Sắp xếp sắp xếp lại các hàng của bảng theo thứ tự giá trị trong một hoặc nhiều cột. Khác với việc lọc ẩn dữ liệu, sắp xếp sửa đổi vĩnh viễn sự sắp xếp của các hàng cho đến lần sắp xếp tiếp theo. Điều này cần thiết để sắp xếp dữ liệu một cách logic và tạo điều kiện thuận lợi cho phân tích trực quan.

### #13. Xác thực dữ liệu trong ô được sử dụng để làm gì?
**Mức độ:** `Junior`

Xác thực dữ liệu đặt ra các quy tắc nghiêm ngặt về loại và bản chất của thông tin có thể được nhập vào ô. Nó ngăn ngừa lỗi nhập liệu bằng cách từ chối các giá trị không tuân thủ và có thể cung cấp danh sách thả xuống. Đây là một cơ chế kiểm soát chất lượng cần thiết để duy trì tính toàn vẹn của dữ liệu trong các bảng tính cộng tác.

### #14. Trong bảng điểm học sinh (B2:B30), công thức nào tìm điểm cao nhất?
**Mức độ:** `Junior`

Hàm MAX quét một phạm vi ô và trả về giá trị số cao nhất. Đây là nghịch đảo của hàm MIN và cho phép nhanh chóng xác định điểm cao nhất trong một tập dữ liệu, chẳng hạn như hiệu suất tốt nhất hoặc điểm tối đa đạt được.

### #15. Khi sao chép công thức =A1*$B$1 từ ô C1 sang C2, công thức trong C2 trở thành gì?
**Mức độ:** `Junior`

Khi sao chép, tham chiếu tương đối A1 tự động điều chỉnh thành A2 vì nó di chuyển xuống một hàng. Tuy nhiên, tham chiếu tuyệt đối $B$1 vẫn không thay đổi nhờ các dấu đô la khóa cả cột và hàng. Cơ chế hỗn hợp này cho phép tạo ra các công thức linh hoạt thích ứng một phần khi được sao chép.

### #16. Công thức nào đếm số ô trống trong phạm vi D1:D20?
**Mức độ:** `Junior`

Hàm COUNTBLANK đếm cụ thể các ô trống trong một phạm vi nhất định. Nó hữu ích để xác định dữ liệu bị thiếu trong tập dữ liệu và đánh giá tỷ lệ hoàn thành. Hàm này bổ sung cho COUNT chỉ đếm các ô số và COUNTA đếm tất cả các ô không trống.

### #17. Làm thế nào để tạo tham chiếu hỗn hợp chỉ khóa cột B nhưng để hàng tự do?
**Mức độ:** `Junior`

Tham chiếu hỗn hợp chỉ sử dụng dấu đô la trên một phần tử. $B1 khóa cột B nhờ dấu đô la trước chữ cái, nhưng để số hàng tự do điều chỉnh khi sao chép theo chiều dọc. Loại tham chiếu này hữu ích để tạo các công thức phải luôn tham chiếu cùng một cột nhưng thích ứng với các hàng khác nhau.

### #18. Để áp dụng định dạng có điều kiện làm cho tất cả các giá trị âm có màu đỏ, nên sử dụng loại quy tắc nào?
**Mức độ:** `Junior`

Quy tắc dựa trên công thức tùy chỉnh cung cấp tính linh hoạt tối đa để xác định các điều kiện phức tạp. Bằng cách sử dụng công thức như =A1<0, người ta có thể kiểm tra xem mỗi ô có âm hay không và áp dụng định dạng màu đỏ chỉ cho các giá trị đáp ứng tiêu chí này. Cách tiếp cận này mạnh mẽ hơn các quy tắc xác định trước có giới hạn.

### #19. Trong danh sách sản phẩm với số lượng (A2:A50) và đơn giá (B2:B50), công thức nào tính tổng giá trị hàng tồn kho?
**Mức độ:** `Junior`

Hàm SUMPRODUCT nhân các phần tử tương ứng của hai phạm vi từng hàng, sau đó cộng tất cả các kết quả. Đây là công cụ lý tưởng để tính tổng giá trị có trọng số như giá trị hàng tồn kho, nơi mỗi sản phẩm có số lượng và giá khác nhau. Nó tránh tạo cột tính toán trung gian.

### #20. Tổ hợp hàm nào tính trung bình chỉ của các giá trị lớn hơn 50 trong phạm vi C2:C100?
**Mức độ:** `Junior`

Để tính trung bình có điều kiện, người ta phải sử dụng SUMIF để cộng chỉ các giá trị đáp ứng tiêu chí, sau đó chia cho COUNTIF đếm có bao nhiêu giá trị đáp ứng cùng tiêu chí này. Cách tiếp cận thủ công này tái tạo hành vi của hàm AVERAGEIF không tồn tại trong tất cả các phiên bản, bằng cách chia phép tính thành các thành phần logic của nó.
