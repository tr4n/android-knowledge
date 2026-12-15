# 15. SQL - Window Functions

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#286** (`Mid-level`) — Window function trong SQL là gì?
- **#287** (`Mid-level`) — Mệnh đề nào là bắt buộc để định nghĩa một window function?
- **#288** (`Mid-level`) — Vai trò của PARTITION BY trong một window function là gì?
- **#289** (`Mid-level`) — Sự khác biệt chính giữa GROUP BY và PARTITION BY là gì?
- **#290** (`Mid-level`) — ROW_NUMBER() OVER(ORDER BY salary DESC) trả về gì?
- **#291** (`Mid-level`) — Sự khác biệt giữa RANK() và DENSE_RANK() trong trường hợp ràng buộc là gì?
- **#292** (`Mid-level`) — Làm thế nào để lấy giá trị từ hàng trước đó trong một window function?
- **#293** (`Mid-level`) — LEAD(revenue, 1) OVER(ORDER BY month) trả về gì?
- **#294** (`Mid-level`) — Làm thế nào để tính tổng tích lũy (running total) của doanh số bán hàng bằng window function?
- **#295** (`Mid-level`) — SUM(sales) OVER() trả về gì khi không có PARTITION BY hoặc ORDER BY?
- **#296** (`Mid-level`) — Làm thế nào để sử dụng NTILE(4) và hàm này trả về gì?
- **#297** (`Mid-level`) — Làm thế nào để tính trung bình động 3 tháng với window function?
- **#298** (`Mid-level`) — Sự khác biệt giữa ROWS và RANGE trong đặc tả window frame là gì?
- **#299** (`Mid-level`) — Frame mặc định là gì khi ORDER BY được chỉ định trong OVER() mà không có frame rõ ràng?
- **#300** (`Mid-level`) — Làm thế nào để tính phần trăm của mỗi giao dịch bán hàng so với tổng doanh số của danh mục của nó?
- **#301** (`Mid-level`) — Làm thế nào để lấy giá trị đầu tiên và cuối cùng của một phân vùng?
- **#302** (`Mid-level`) — Window function được đánh giá theo thứ tự nào trong một truy vấn SQL?
- **#303** (`Mid-level`) — Làm thế nào để tính phần trăm thay đổi doanh thu so với tháng trước?
- **#304** (`Mid-level`) — Làm thế nào để lọc kết quả của một window function, ví dụ chỉ giữ thứ hạng 1 cho mỗi danh mục?
- **#305** (`Mid-level`) — Làm thế nào để định nghĩa một cửa sổ được đặt tên có thể tái sử dụng với mệnh đề WINDOW?

---

## Câu hỏi & Câu trả lời nhanh

### #286. Window function trong SQL là gì?
**Mức độ:** `Mid-level`

Window function thực hiện phép tính trên một tập hợp các hàng liên quan đến hàng hiện tại mà không gộp kết quả thành một hàng đầu ra duy nhất. Khác với GROUP BY làm giảm số hàng, window function giữ lại tất cả các hàng trong kết quả đồng thời thêm một cột được tính toán. Mệnh đề OVER() xác định cửa sổ mà trên đó phép tính được thực hiện.

### #287. Mệnh đề nào là bắt buộc để định nghĩa một window function?
**Mức độ:** `Mid-level`

Mệnh đề OVER() là bắt buộc cho bất kỳ window function nào. Nó cho công cụ SQL biết rằng hàm phải được thực thi như một window function thay vì một hàm tổng hợp thông thường. OVER() có thể chứa PARTITION BY, ORDER BY và đặc tả frame, nhưng cũng có thể để trống để áp dụng phép tính trên toàn bộ tập kết quả.

### #288. Vai trò của PARTITION BY trong một window function là gì?
**Mức độ:** `Mid-level`

PARTITION BY chia tập hợp các hàng thành các nhóm độc lập (phân vùng), và window function được áp dụng riêng biệt cho mỗi phân vùng. Khác với GROUP BY, PARTITION BY không làm giảm số hàng trong kết quả. Ví dụ, SUM(sales) OVER(PARTITION BY region) tính tổng doanh số mỗi khu vực trong khi vẫn giữ lại từng hàng riêng lẻ.

### #289. Sự khác biệt chính giữa GROUP BY và PARTITION BY là gì?
**Mức độ:** `Mid-level`

GROUP BY tổng hợp các hàng và trả về một hàng duy nhất cho mỗi nhóm, do đó làm giảm tổng số hàng. PARTITION BY, được sử dụng trong một window function, giữ lại tất cả các hàng gốc trong khi thực hiện phép tính trên mỗi phân vùng. Cả hai đều cho phép nhóm dữ liệu, nhưng chỉ GROUP BY làm giảm tập kết quả.

### #290. ROW_NUMBER() OVER(ORDER BY salary DESC) trả về gì?
**Mức độ:** `Mid-level`

ROW_NUMBER() gán một số thứ tự duy nhất cho mỗi hàng trong phân vùng, bắt đầu từ 1. Với ORDER BY salary DESC, hàng có lương cao nhất nhận số 1, hàng tiếp theo nhận số 2, v.v. Ngay cả khi hai hàng có cùng mức lương, chúng vẫn nhận các số khác nhau một cách tùy ý.

### #291. Sự khác biệt giữa RANK() và DENSE_RANK() trong trường hợp ràng buộc là gì?
**Mức độ:** `Mid-level`

RANK() gán cùng một thứ hạng cho các hàng ràng buộc rồi bỏ qua các thứ hạng tiếp theo. Ví dụ, nếu hai hàng ràng buộc ở thứ hạng 2, hàng tiếp theo sẽ là thứ hạng 4. DENSE_RANK() cũng gán cùng một thứ hạng cho các ràng buộc nhưng không bao giờ bỏ qua thứ hạng: sau hai hàng ở thứ hạng 2, hàng tiếp theo sẽ là thứ hạng 3. Lựa chọn này ảnh hưởng đến phân tích xếp hạng, đặc biệt khi xác định các giá trị top N.

### #292. Làm thế nào để lấy giá trị từ hàng trước đó trong một window function?
**Mức độ:** `Mid-level`

LAG() cho phép truy cập giá trị của một cột trong hàng trước của phân vùng. Mặc định, LAG(column) trả về giá trị từ hàng ngay trước (offset 1). Có thể chỉ định offset khác và giá trị mặc định nếu không có hàng trước. Điều này rất hữu ích để tính toán các thay đổi theo kỳ, chẳng hạn như tăng trưởng doanh thu hàng tháng.

### #293. LEAD(revenue, 1) OVER(ORDER BY month) trả về gì?
**Mức độ:** `Mid-level`

LEAD() truy cập giá trị từ một hàng tiếp theo trong phân vùng. LEAD(revenue, 1) trả về doanh thu từ tháng tiếp theo cho mỗi hàng. Tham số thứ hai (1) chỉ ra offset, nghĩa là một hàng phía trước. Đối với hàng cuối cùng của phân vùng, LEAD trả về NULL theo mặc định, trừ khi giá trị mặc định được chỉ định làm đối số thứ ba.

### #294. Làm thế nào để tính tổng tích lũy (running total) của doanh số bán hàng bằng window function?
**Mức độ:** `Mid-level`

SUM(sales) OVER(ORDER BY date) tính tổng tích lũy vì, theo mặc định, cửa sổ với ORDER BY sử dụng frame RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW. Điều này có nghĩa là đối với mỗi hàng, tổng bao gồm tất cả các hàng từ đầu phân vùng đến hàng hiện tại. Thêm PARTITION BY cho phép tính tổng tích lũy theo nhóm.

### #295. SUM(sales) OVER() trả về gì khi không có PARTITION BY hoặc ORDER BY?
**Mức độ:** `Mid-level`

Khi OVER() trống, cửa sổ kéo dài trên toàn bộ tập kết quả. Do đó SUM(sales) OVER() trả về tổng số bán hàng tổng cộng, được lặp lại trên mỗi hàng. Điều này hữu ích để tính phần trăm của mỗi hàng so với tổng số, ví dụ sales / SUM(sales) OVER() để lấy tỷ lệ của mỗi giao dịch bán hàng so với tổng tổng thể.

### #296. Làm thế nào để sử dụng NTILE(4) và hàm này trả về gì?
**Mức độ:** `Mid-level`

NTILE(n) chia các hàng của một phân vùng thành n nhóm xấp xỉ bằng nhau và gán số nhóm (từ 1 đến n) cho mỗi hàng. NTILE(4) do đó tạo ra các phần tư: một phần tư đầu tiên của các hàng nhận 1, phần tư thứ hai nhận 2, v.v. Nếu số hàng không chia hết cho n, các nhóm đầu tiên chứa một hàng bổ sung. Điều này hữu ích để phân đoạn dữ liệu thành các phân vị.

### #297. Làm thế nào để tính trung bình động 3 tháng với window function?
**Mức độ:** `Mid-level`

AVG(revenue) OVER(ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) tính trung bình của 3 tháng gần nhất (tháng hiện tại và 2 tháng trước). Mệnh đề ROWS BETWEEN xác định rõ ràng frame của cửa sổ. ROWS BETWEEN 2 PRECEDING AND CURRENT ROW bao gồm chính xác 3 hàng. Trung bình động rất cần thiết trong phân tích xu hướng để làm mịn các biến động theo mùa.

### #298. Sự khác biệt giữa ROWS và RANGE trong đặc tả window frame là gì?
**Mức độ:** `Mid-level`

ROWS đếm các hàng vật lý: ROWS BETWEEN 2 PRECEDING AND CURRENT ROW luôn bao gồm chính xác 3 hàng. RANGE so sánh các giá trị logic: RANGE BETWEEN 2 PRECEDING AND CURRENT ROW bao gồm tất cả các hàng có giá trị ORDER BY nằm trong khoảng 2 từ hàng hiện tại, có thể bao gồm số hàng thay đổi khi có trùng lặp. RANGE là hành vi mặc định với ORDER BY.

### #299. Frame mặc định là gì khi ORDER BY được chỉ định trong OVER() mà không có frame rõ ràng?
**Mức độ:** `Mid-level`

Khi ORDER BY có mặt trong OVER() mà không có đặc tả frame rõ ràng, frame mặc định là RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW. Điều này có nghĩa là phép tính bao gồm tất cả các hàng từ đầu phân vùng đến hàng hiện tại (và các hàng có cùng giá trị ORDER BY). Hành vi mặc định này là lý do tại sao SUM() OVER(ORDER BY date) tạo ra tổng tích lũy.

### #300. Làm thế nào để tính phần trăm của mỗi giao dịch bán hàng so với tổng doanh số của danh mục của nó?
**Mức độ:** `Mid-level`

Biểu thức amount / SUM(amount) OVER(PARTITION BY category) chia mỗi số tiền cho tổng của danh mục của nó. PARTITION BY category làm cho SUM tính tổng theo danh mục, và tổng này được lặp lại trên mỗi hàng của danh mục. Đây là trường hợp sử dụng rất phổ biến của window function: so sánh giá trị cá nhân với tổng hợp nhóm mà không cần truy vấn con hoặc join.

### #301. Làm thế nào để lấy giá trị đầu tiên và cuối cùng của một phân vùng?
**Mức độ:** `Mid-level`

FIRST_VALUE(column) và LAST_VALUE(column) lần lượt trả về giá trị đầu tiên và cuối cùng của cửa sổ. Lưu ý: với frame mặc định (RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW), LAST_VALUE trả về giá trị của hàng hiện tại, không phải giá trị cuối cùng trong phân vùng. Để có được giá trị cuối cùng thực sự, frame phải được xác định rõ ràng với ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING.

### #302. Window function được đánh giá theo thứ tự nào trong một truy vấn SQL?
**Mức độ:** `Mid-level`

Window function được đánh giá sau các mệnh đề FROM, WHERE, GROUP BY và HAVING, nhưng trước ORDER BY và LIMIT. Điều này có nghĩa là window function hoạt động trên kết quả đã lọc và tổng hợp. Không thể sử dụng window function trong mệnh đề WHERE hoặc HAVING. Để lọc theo kết quả window function, phải sử dụng truy vấn con hoặc CTE.

### #303. Làm thế nào để tính phần trăm thay đổi doanh thu so với tháng trước?
**Mức độ:** `Mid-level`

Kết hợp giá trị hiện tại với LAG() cho phép tính toán thay đổi: (revenue - LAG(revenue) OVER(ORDER BY month)) / LAG(revenue) OVER(ORDER BY month). LAG lấy doanh thu tháng trước, phép trừ cho ra sự khác biệt tuyệt đối, và chia cho LAG cho ra tỷ lệ thay đổi. Khuyến nghị sử dụng NULLIF để tránh chia cho 0 nếu tháng trước không có doanh thu.

### #304. Làm thế nào để lọc kết quả của một window function, ví dụ chỉ giữ thứ hạng 1 cho mỗi danh mục?
**Mức độ:** `Mid-level`

Window function không thể được sử dụng trực tiếp trong mệnh đề WHERE vì chúng được đánh giá sau khi lọc. Giải pháp là bao bọc truy vấn trong một truy vấn con hoặc CTE, sau đó lọc kết quả window function trong truy vấn bên ngoài. Ví dụ: WITH ranked AS (SELECT *, ROW_NUMBER() OVER(PARTITION BY category ORDER BY amount DESC) AS rn FROM sales) SELECT * FROM ranked WHERE rn = 1.

### #305. Làm thế nào để định nghĩa một cửa sổ được đặt tên có thể tái sử dụng với mệnh đề WINDOW?
**Mức độ:** `Mid-level`

Mệnh đề WINDOW cho phép định nghĩa một cửa sổ được đặt tên có thể tái sử dụng trong truy vấn. Cú pháp là WINDOW w AS (PARTITION BY category ORDER BY date), sau đó tham chiếu cửa sổ này với OVER w trong mỗi window function. Điều này tránh trùng lặp khi nhiều cột sử dụng cùng đặc tả cửa sổ. Mệnh đề WINDOW được đặt sau HAVING và trước ORDER BY trong truy vấn.
