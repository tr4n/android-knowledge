# 23. AB Testing và Thống kê Ứng dụng

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#446** (`Mid-level`) — Giả thuyết không (H0) trong AB test là gì?
- **#447** (`Mid-level`) — Giả thuyết đối (H1) trong AB test là gì?
- **#448** (`Mid-level`) — P-value trong AB test là gì?
- **#449** (`Mid-level`) — Ý nghĩa thống kê trong AB test là gì?
- **#450** (`Mid-level`) — Lỗi loại I (dương tính giả) trong AB test là gì?
- **#451** (`Mid-level`) — Lỗi loại II (âm tính giả) trong AB test là gì?
- **#452** (`Mid-level`) — Làm thế nào để tính kích thước mẫu cần thiết cho AB test?
- **#453** (`Mid-level`) — Sức mạnh thống kê của AB test là gì?
- **#454** (`Mid-level`) — Khoảng tin cậy trong AB test là gì?
- **#455** (`Mid-level`) — Khi nào sử dụng kiểm định t Student trong AB test?
- **#456** (`Mid-level`) — Khi nào sử dụng kiểm định chi bình phương trong AB test?
- **#457** (`Mid-level`) — Hiệu ứng tối thiểu có thể phát hiện (MDE) trong AB test là gì?
- **#458** (`Mid-level`) — Tại sao không nên dừng AB test ngay khi quan sát kết quả có ý nghĩa?
- **#459** (`Mid-level`) — Mức ý nghĩa alpha trong AB test là gì?
- **#460** (`Mid-level`) — AB test hai phía (two-tailed) là gì?
- **#461** (`Mid-level`) — Vấn đề khi chạy nhiều AB test đồng thời là gì?
- **#462** (`Mid-level`) — Làm thế nào để diễn giải một kết quả không có ý nghĩa trong AB test?
- **#463** (`Mid-level`) — Sự khác biệt giữa ý nghĩa thống kê và ý nghĩa thực tiễn là gì?
- **#464** (`Mid-level`) — Sự thiên lệch lựa chọn trong AB test là gì và làm thế nào để tránh nó?
- **#465** (`Mid-level`) — Hiệu ứng mới lạ (novelty effect) trong AB test là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #446. Giả thuyết không (H0) trong AB test là gì?
**Mức độ:** `Mid-level`

Giả thuyết không (H0) khẳng định rằng không có sự khác biệt đáng kể giữa hai biến thể được kiểm tra. Trong AB testing, H0 khẳng định rằng bất kỳ sự khác biệt nào được quan sát giữa nhóm đối chứng (A) và nhóm xử lý (B) đều do ngẫu nhiên chứ không phải do hiệu ứng của thay đổi được kiểm tra. Mục đích của kiểm định thống kê là xác định liệu dữ liệu có cho phép bác bỏ H0 hay không.

### #447. Giả thuyết đối (H1) trong AB test là gì?
**Mức độ:** `Mid-level`

Giả thuyết đối (H1) là đối lập với giả thuyết không và khẳng định có sự khác biệt thực sự giữa các biến thể. Trong AB testing, H1 khẳng định rằng thay đổi được kiểm tra có tác động đo lường được lên chỉ số được quan sát. Nếu kiểm định thống kê cho phép bác bỏ H0 với độ tin cậy đủ, ta chấp nhận H1 là đúng.

### #448. P-value trong AB test là gì?
**Mức độ:** `Mid-level`

P-value đại diện cho xác suất quan sát kết quả thu được (hoặc cực đoan hơn) nếu giả thuyết không là đúng. P-value càng thấp, càng ít khả năng kết quả là do ngẫu nhiên. Theo quy ước, nếu p-value nhỏ hơn ngưỡng ý nghĩa (thường là 0,05), ta bác bỏ H0 và coi kết quả là có ý nghĩa thống kê.

### #449. Ý nghĩa thống kê trong AB test là gì?
**Mức độ:** `Mid-level`

Ý nghĩa thống kê chỉ ra rằng sự khác biệt được quan sát giữa các biến thể không có khả năng do ngẫu nhiên. Một kết quả được coi là có ý nghĩa thống kê khi p-value nhỏ hơn ngưỡng alpha được xác định trước (thường là 5%). Điều này không có nghĩa kết quả quan trọng từ góc độ kinh doanh, chỉ có nghĩa là nó đáng tin cậy về mặt thống kê.

### #450. Lỗi loại I (dương tính giả) trong AB test là gì?
**Mức độ:** `Mid-level`

Lỗi loại I xảy ra khi ta bác bỏ giả thuyết không mặc dù nó đúng. Trong AB testing, điều này có nghĩa là kết luận có sự khác biệt đáng kể giữa A và B trong khi thực tế không có. Tỷ lệ lỗi loại I được kiểm soát bởi ngưỡng alpha (thường đặt ở 5%), nghĩa là ta chấp nhận rủi ro 5% dương tính giả.

### #451. Lỗi loại II (âm tính giả) trong AB test là gì?
**Mức độ:** `Mid-level`

Lỗi loại II xảy ra khi ta không bác bỏ giả thuyết không mặc dù nó sai. Trong AB testing, điều này có nghĩa là không phát hiện được sự khác biệt thực sự giữa các biến thể và kết luận sai rằng thay đổi không có tác dụng. Tỷ lệ lỗi loại II liên quan đến sức mạnh thống kê của kiểm tra: sức mạnh 80% nghĩa là rủi ro 20% âm tính giả.

### #452. Làm thế nào để tính kích thước mẫu cần thiết cho AB test?
**Mức độ:** `Mid-level`

Kích thước mẫu phụ thuộc vào bốn yếu tố chính: tỷ lệ chuyển đổi cơ sở, hiệu ứng tối thiểu có thể phát hiện (MDE) mà bạn muốn xác định, mức ý nghĩa (alpha, thường là 5%) và sức mạnh thống kê mong muốn (thường là 80%). Hiệu ứng cần phát hiện càng nhỏ, kích thước mẫu cần thiết càng lớn. Máy tính trực tuyến cho phép ước tính kích thước này dễ dàng.

### #453. Sức mạnh thống kê của AB test là gì?
**Mức độ:** `Mid-level`

Sức mạnh thống kê (1 - beta) đại diện cho xác suất phát hiện hiệu ứng thực sự khi nó tồn tại. Sức mạnh 80% nghĩa là có 80% khả năng bác bỏ H0 chính xác nếu H1 đúng. Tăng kích thước mẫu hoặc hiệu ứng tối thiểu có thể phát hiện sẽ tăng sức mạnh. Sức mạnh quá thấp dẫn đến nhiều âm tính giả (lỗi loại II).

### #454. Khoảng tin cậy trong AB test là gì?
**Mức độ:** `Mid-level`

Khoảng tin cậy là phạm vi giá trị mà sự khác biệt thực sự giữa các biến thể nằm trong đó với một mức độ tin cậy nhất định (thường là 95%). Ví dụ, nếu khoảng tin cậy 95% cho sự khác biệt tỷ lệ chuyển đổi là [2%, 8%], điều này có nghĩa là ta tin cậy 95% rằng sự khác biệt thực sự nằm đâu đó giữa 2% và 8%.

### #455. Khi nào sử dụng kiểm định t Student trong AB test?
**Mức độ:** `Mid-level`

Kiểm định t Student được sử dụng khi so sánh giá trị trung bình của hai nhóm cho các biến liên tục, chẳng hạn như doanh thu trung bình trên mỗi người dùng hoặc thời gian trên một trang. Nó giả định dữ liệu tuân theo phân phối chuẩn, mặc dù nó mạnh mẽ với những sai lệch nhỏ với mẫu đủ lớn nhờ định lý giới hạn trung tâm.

### #456. Khi nào sử dụng kiểm định chi bình phương trong AB test?
**Mức độ:** `Mid-level`

Kiểm định chi bình phương được sử dụng khi so sánh tỷ lệ hoặc tần suất giữa hai nhóm cho các biến phân loại, chẳng hạn như tỷ lệ chuyển đổi (đã chuyển đổi hoặc chưa chuyển đổi). Nó lý tưởng cho các chỉ số nhị phân vì nó đánh giá liệu phân phối quan sát có khác biệt đáng kể với phân phối mong đợi theo H0.

### #457. Hiệu ứng tối thiểu có thể phát hiện (MDE) trong AB test là gì?
**Mức độ:** `Mid-level`

Hiệu ứng tối thiểu có thể phát hiện (MDE) là sự khác biệt nhỏ nhất giữa các biến thể mà bài kiểm tra được thiết kế để phát hiện với mức sức mạnh và ý nghĩa được chọn. Ví dụ, MDE 5% nghĩa là bài kiểm tra sẽ có thể phát hiện cải tiến ít nhất 5% trong tỷ lệ chuyển đổi. MDE nhỏ hơn yêu cầu kích thước mẫu lớn hơn.

### #458. Tại sao không nên dừng AB test ngay khi quan sát kết quả có ý nghĩa?
**Mức độ:** `Mid-level`

Dừng kiểm tra ngay khi kết quả có ý nghĩa xuất hiện (peeking) làm tăng đáng kể tỷ lệ dương tính giả. Sự dao động ngẫu nhiên có thể tạm thời tạo ra các kết quả có ý nghĩa biến mất với nhiều dữ liệu hơn. Bạn phải đợi cho đến khi đạt kích thước mẫu được xác định trước hoặc sử dụng các phương pháp tuần tự có hiệu chỉnh để tránh sự thiên lệch này.

### #459. Mức ý nghĩa alpha trong AB test là gì?
**Mức độ:** `Mid-level`

Ngưỡng alpha (thường là 0,05 hoặc 5%) là xác suất tối đa mắc lỗi loại I (dương tính giả) mà ta chấp nhận. Nếu alpha = 5%, ta chấp nhận kết luận sai có sự khác biệt trong 5% trường hợp mà không có. Alpha thấp hơn (ví dụ 1%) giảm dương tính giả nhưng tăng âm tính giả và yêu cầu nhiều dữ liệu hơn.

### #460. AB test hai phía (two-tailed) là gì?
**Mức độ:** `Mid-level`

Kiểm định hai phía kiểm tra xem biến thể B có khác biệt đáng kể với A hay không, dù tốt hơn hay xấu hơn. Giả thuyết đối là B khác với A (không chỉ tốt hơn). Đây là loại kiểm định được sử dụng phổ biến nhất vì nó phát hiện các hiệu ứng tiêu cực. Kiểm định một phía chỉ kiểm tra theo một hướng (B tốt hơn A).

### #461. Vấn đề khi chạy nhiều AB test đồng thời là gì?
**Mức độ:** `Mid-level`

Chạy nhiều AB test đồng thời làm tăng rủi ro tổng thể của dương tính giả (vấn đề so sánh nhiều). Với 20 bài kiểm tra ở alpha = 5%, ta mong đợi trung bình 1 dương tính giả. Ngoài ra, các bài kiểm tra có thể can thiệp lẫn nhau nếu cùng những người dùng tham gia nhiều thử nghiệm. Các hiệu chỉnh như Bonferroni hoặc kiểm soát FDR có thể giảm thiểu vấn đề này.

### #462. Làm thế nào để diễn giải một kết quả không có ý nghĩa trong AB test?
**Mức độ:** `Mid-level`

Một kết quả không có ý nghĩa không chứng minh rằng các biến thể giống hệt nhau, chỉ là ta không thể phát hiện sự khác biệt với dữ liệu có sẵn. Điều này có thể có nghĩa là thực sự không có hiệu ứng, hiệu ứng quá nhỏ để phát hiện với kích thước mẫu được sử dụng, hoặc sức mạnh kiểm tra không đủ để phát hiện nó.

### #463. Sự khác biệt giữa ý nghĩa thống kê và ý nghĩa thực tiễn là gì?
**Mức độ:** `Mid-level`

Ý nghĩa thống kê cho thấy hiệu ứng quan sát được có lẽ không phải do ngẫu nhiên. Ý nghĩa thực tiễn đánh giá xem hiệu ứng có đủ lớn để biện minh cho hành động kinh doanh hay không. Một kết quả có thể có ý nghĩa thống kê nhưng thực tế không đáng kể (ví dụ +0,1% chuyển đổi với hàng triệu khách truy cập). Cả hai phải luôn được đánh giá.

### #464. Sự thiên lệch lựa chọn trong AB test là gì và làm thế nào để tránh nó?
**Mức độ:** `Mid-level`

Sự thiên lệch lựa chọn xảy ra khi các nhóm A và B không thể so sánh được vì việc phân công không ngẫu nhiên. Ví dụ, nếu tất cả người dùng di động vào nhóm A và máy tính để bàn vào B, các khác biệt quan sát được có thể do thiết bị chứ không phải biến thể. Việc ngẫu nhiên hóa đúng cách và xác minh đặc điểm nhóm trước khi kiểm tra là điều cần thiết.

### #465. Hiệu ứng mới lạ (novelty effect) trong AB test là gì?
**Mức độ:** `Mid-level`

Hiệu ứng mới lạ xảy ra khi người dùng phản ứng tích cực với một thay đổi chỉ vì nó mới, không phải vì nó tốt hơn. Hiệu ứng này phai dần theo thời gian khi người dùng quen với thay đổi. Để phát hiện nó, nên phân đoạn kết quả theo người dùng mới và trở lại hoặc phân tích sự tiến triển theo thời gian.
