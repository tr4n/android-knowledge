# 21. ML Không Giám Sát

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#422** (`Mid-level`) — Sự khác biệt chính giữa học có giám sát và học không giám sát là gì?
- **#423** (`Mid-level`) — Thuật toán K-Means hoạt động như thế nào để phân vùng dữ liệu?
- **#424** (`Mid-level`) — Phương pháp nào nên được sử dụng để xác định số cụm K tối ưu trong K-Means?
- **#425** (`Mid-level`) — Silhouette score đo lường điều gì trong bối cảnh clustering?
- **#426** (`Mid-level`) — Phạm vi giá trị của silhouette score là gì và cách diễn giải điểm 0.7?
- **#427** (`Mid-level`) — Hạn chế lớn nào của K-Means làm cho thuật toán không phù hợp với hình dạng cụm không phải hình cầu?
- **#428** (`Mid-level`) — Phân cụm phân cấp tích tụ xây dựng hệ thống phân cấp các cụm như thế nào?
- **#429** (`Mid-level`) — Phương pháp linkage nào nên sử dụng trong hierarchical clustering để giảm thiểu phương sai trong cụm?
- **#430** (`Mid-level`) — Làm thế nào để sử dụng dendrogram để xác định số cụm trong hierarchical clustering?
- **#431** (`Mid-level`) — Hai siêu tham số chính của DBSCAN và vai trò của chúng là gì?
- **#432** (`Mid-level`) — Lợi thế chính nào của DBSCAN phân biệt nó với K-Means trong phát hiện ngoại lai?
- **#433** (`Mid-level`) — Trong trường hợp nào DBSCAN được ưu tiên hơn K-Means cho clustering?
- **#434** (`Mid-level`) — Mục tiêu chính của Phân tích Thành phần Chính (PCA) là gì?
- **#435** (`Mid-level`) — Làm thế nào để xác định số thành phần chính cần giữ lại với PCA?
- **#436** (`Mid-level`) — Tại sao việc chuẩn hóa dữ liệu trước khi áp dụng PCA lại quan trọng?
- **#437** (`Mid-level`) — Sự khác biệt chính giữa PCA và t-SNE cho trực quan hóa dữ liệu là gì?
- **#438** (`Mid-level`) — Vai trò của tham số perplexity trong t-SNE là gì?
- **#439** (`Mid-level`) — UMAP cung cấp những lợi thế nào so với t-SNE cho giảm chiều?
- **#440** (`Mid-level`) — Tham số UMAP chính nào kiểm soát sự cân bằng giữa bảo toàn cấu trúc cục bộ và toàn cục?
- **#441** (`Mid-level`) — Tại sao không nên diễn giải khoảng cách giữa các cụm trong trực quan hóa t-SNE?
- **#442** (`Mid-level`) — PCA và K-Means nên được áp dụng theo thứ tự nào để cải thiện clustering trên dữ liệu chiều cao?
- **#443** (`Mid-level`) — Khởi tạo K-Means++ cải thiện thuật toán K-Means tiêu chuẩn như thế nào?

---

## Câu hỏi & Câu trả lời nhanh

### #422. Sự khác biệt chính giữa học có giám sát và học không giám sát là gì?
**Mức độ:** `Mid-level`

Học không giám sát làm việc với dữ liệu không có nhãn, tìm cách khám phá các cấu trúc hoặc mẫu ẩn mà không có biến mục tiêu được xác định trước. Không giống như học có giám sát dự đoán một giá trị đã biết (nhãn), học không giám sát khám phá dữ liệu để tìm các nhóm tự nhiên, giảm chiều hoặc phát hiện bất thường. Các thuật toán như K-Means, PCA hoặc DBSCAN là những ví dụ điển hình của học không giám sát.

### #423. Thuật toán K-Means hoạt động như thế nào để phân vùng dữ liệu?
**Mức độ:** `Mid-level`

K-Means là một thuật toán lặp phân chia dữ liệu thành K cụm. Nó khởi tạo K centroid ngẫu nhiên, sau đó luân phiên giữa hai bước: gán mỗi điểm cho centroid gần nhất (bước gán) và tính toán lại vị trí centroid là trung bình của các điểm được gán (bước cập nhật). Thuật toán hội tụ khi các gán không còn thay đổi hoặc sau số lần lặp tối đa.

### #424. Phương pháp nào nên được sử dụng để xác định số cụm K tối ưu trong K-Means?
**Mức độ:** `Mid-level`

Phương pháp elbow vẽ inertia (tổng khoảng cách bình phương giữa mỗi điểm và centroid của nó) so với K. Điểm mà đường cong tạo thành khuỷu chỉ ra K tối ưu, vì vượt quá đó việc thêm cụm không còn cải thiện inertia đáng kể. Phương pháp này được bổ sung bởi silhouette score để xác thực chất lượng cụm.

### #425. Silhouette score đo lường điều gì trong bối cảnh clustering?
**Mức độ:** `Mid-level`

Silhouette score đo lường chất lượng clustering bằng cách so sánh sự gắn kết trong cụm (khoảng cách trung bình đến các điểm trong cùng cụm) và sự phân tách giữa các cụm (khoảng cách trung bình đến cụm gần nhất). Điểm gần 1 cho thấy các cụm được xác định rõ ràng và tách biệt, gần 0 cho thấy các cụm chồng chéo, và âm cho thấy việc gán điểm kém.

### #426. Phạm vi giá trị của silhouette score là gì và cách diễn giải điểm 0.7?
**Mức độ:** `Mid-level`

Silhouette score nằm trong khoảng từ -1 đến 1. Điểm 0.7 được coi là tốt và cho thấy các cụm được xác định rõ ràng với sự phân tách tốt. Các diễn giải chung: trên 0.7 (cấu trúc xuất sắc), giữa 0.5 và 0.7 (cấu trúc hợp lý), giữa 0.25 và 0.5 (cấu trúc yếu), dưới 0.25 (không có cấu trúc rõ ràng hoặc gán sai).

### #427. Hạn chế lớn nào của K-Means làm cho thuật toán không phù hợp với hình dạng cụm không phải hình cầu?
**Mức độ:** `Mid-level`

K-Means sử dụng khoảng cách Euclidean đến centroid làm tiêu chí gán, điều này ngầm giả định rằng các cụm có dạng hình cầu (isotropic) và có kích thước tương tự. Thuật toán không thể nắm bắt các hình dạng kéo dài, hình lưỡi liềm hoặc mật độ biến đổi. Đối với những trường hợp như vậy, các thuật toán dựa trên mật độ như DBSCAN phù hợp hơn.

### #428. Phân cụm phân cấp tích tụ xây dựng hệ thống phân cấp các cụm như thế nào?
**Mức độ:** `Mid-level`

Phân cụm phân cấp tích tụ sử dụng cách tiếp cận bottom-up: mỗi điểm bắt đầu là cụm riêng của nó, sau đó các cụm gần nhất được hợp nhất lặp đi lặp lại theo phương pháp linkage (single, complete, average, Ward). Quá trình tiếp tục cho đến khi còn lại một cụm. Kết quả được trực quan hóa bằng dendrogram cho phép chọn số cụm bằng cách cắt ở các độ cao khác nhau.

### #429. Phương pháp linkage nào nên sử dụng trong hierarchical clustering để giảm thiểu phương sai trong cụm?
**Mức độ:** `Mid-level`

Ward linkage giảm thiểu sự gia tăng phương sai trong cụm tại mỗi lần hợp nhất. Nó tạo ra các cụm gọn nhẹ có kích thước tương tự, tương tự như K-Means. Các phương pháp khác là: single linkage (khoảng cách tối thiểu, nhạy cảm với nhiễu), complete linkage (khoảng cách tối đa, cụm gọn nhẹ), và average linkage (khoảng cách trung bình, thỏa hiệp giữa cả hai).

### #430. Làm thế nào để sử dụng dendrogram để xác định số cụm trong hierarchical clustering?
**Mức độ:** `Mid-level`

Dendrogram trực quan hóa các lần hợp nhất liên tiếp với chiều cao biểu thị khoảng cách giữa các cụm được hợp nhất. Để xác định số cụm, cắt dendrogram theo chiều ngang ở một độ cao đã chọn. Quy tắc chung là cắt ở nơi các nhánh dọc dài nhất (khoảng cách lớn trước lần hợp nhất tiếp theo), cho thấy sự phân tách tự nhiên trong dữ liệu.

### #431. Hai siêu tham số chính của DBSCAN và vai trò của chúng là gì?
**Mức độ:** `Mid-level`

DBSCAN sử dụng hai siêu tham số: epsilon (eps) định nghĩa bán kính lân cận xung quanh mỗi điểm, và min_samples định nghĩa số điểm tối thiểu cần thiết trong lân cận đó để một điểm được coi là core point. Một điểm có ít nhất min_samples lân cận trong epsilon-lân cận của nó tạo thành lõi của một cụm.

### #432. Lợi thế chính nào của DBSCAN phân biệt nó với K-Means trong phát hiện ngoại lai?
**Mức độ:** `Mid-level`

DBSCAN tự động xác định các điểm nhiễu (ngoại lai) là các điểm không phải là core point cũng không phải là border point. Những điểm này không thể đạt được từ bất kỳ core point nào trong epsilon neighborhood và được gán nhãn là -1. Mặt khác, K-Means bắt buộc gán mọi điểm cho một cụm, ngay cả ngoại lai, điều này có thể làm biến dạng centroid.

### #433. Trong trường hợp nào DBSCAN được ưu tiên hơn K-Means cho clustering?
**Mức độ:** `Mid-level`

DBSCAN được ưu tiên khi các cụm có hình dạng tùy ý (không phải hình cầu), mật độ tương tự và khi số cụm không xác định. Nó cũng xuất sắc với dữ liệu nhiễu hoặc ngoại lai. Tuy nhiên, DBSCAN gặp khó khăn với các cụm có mật độ rất khác nhau và nhạy cảm với việc lựa chọn siêu tham số epsilon và min_samples.

### #434. Mục tiêu chính của Phân tích Thành phần Chính (PCA) là gì?
**Mức độ:** `Mid-level`

PCA là kỹ thuật giảm chiều biến đổi dữ liệu thành hệ tọa độ mới nơi các trục (thành phần chính) nắm bắt phương sai tối đa. Thành phần đầu tiên nắm bắt nhiều phương sai nhất, thành phần thứ hai nắm bắt nhiều nhất sau phép chiếu trực giao, và tiếp tục. Điều này cho phép giảm số lượng feature trong khi vẫn giữ được phần lớn thông tin.

### #435. Làm thế nào để xác định số thành phần chính cần giữ lại với PCA?
**Mức độ:** `Mid-level`

Việc lựa chọn số lượng thành phần thường được thực hiện bằng cách phân tích tỷ lệ phương sai giải thích tích lũy. Quy tắc phổ biến là giữ lại các thành phần giải thích 95% phương sai tổng. Scree plot (đồ thị giá trị riêng) cũng giúp xác định khuỷu nơi việc thêm thành phần không còn cung cấp lợi ích phương sai đáng kể.

### #436. Tại sao việc chuẩn hóa dữ liệu trước khi áp dụng PCA lại quan trọng?
**Mức độ:** `Mid-level`

PCA tối đa hóa phương sai, do đó các feature có thang đo lớn sẽ chiếm ưu thế trong các thành phần chính. Chuẩn hóa (trung bình 0, độ lệch chuẩn 1) đặt tất cả các feature trên cùng một mặt phẳng. Không có chuẩn hóa, một feature ở hàng nghìn (ví dụ: lương) sẽ làm lu mờ một feature ở đơn vị (ví dụ: tuổi), ngay cả khi cái sau cung cấp nhiều thông tin hơn về cấu trúc dữ liệu.

### #437. Sự khác biệt chính giữa PCA và t-SNE cho trực quan hóa dữ liệu là gì?
**Mức độ:** `Mid-level`

PCA là kỹ thuật tuyến tính bảo toàn cấu trúc toàn cục và khoảng cách lớn, trong khi t-SNE là phi tuyến và được tối ưu hóa để bảo toàn các mối quan hệ lân cận cục bộ. t-SNE xuất sắc trong việc tiết lộ các cụm và cấu trúc cục bộ trong dữ liệu chiều cao, nhưng không bảo toàn khoảng cách toàn cục. PCA là tất định và có thể tái tạo, t-SNE là ngẫu nhiên.

### #438. Vai trò của tham số perplexity trong t-SNE là gì?
**Mức độ:** `Mid-level`

Perplexity trong t-SNE kiểm soát số lượng lân cận hiệu quả được xem xét cho mỗi điểm, ảnh hưởng đến sự cân bằng giữa cấu trúc cục bộ và toàn cục. Perplexity thấp (5-10) nhấn mạnh các cấu trúc cục bộ nhỏ, perplexity cao (30-50) tiết lộ các mẫu toàn cục hơn. Giá trị khuyến nghị thường nằm trong khoảng từ 5 đến 50, với 30 là mặc định phổ biến.

### #439. UMAP cung cấp những lợi thế nào so với t-SNE cho giảm chiều?
**Mức độ:** `Mid-level`

UMAP nhanh hơn đáng kể so với t-SNE, đặc biệt trên dataset lớn, và bảo toàn cấu trúc dữ liệu toàn cục tốt hơn. UMAP có thể được sử dụng làm preprocessing cho machine learning vì nó tạo ra biến đổi có thể tái tạo áp dụng cho dữ liệu mới (không giống t-SNE). Nó cũng hỗ trợ khoảng cách tùy chỉnh và giảm xuống hơn 2-3 chiều.

### #440. Tham số UMAP chính nào kiểm soát sự cân bằng giữa bảo toàn cấu trúc cục bộ và toàn cục?
**Mức độ:** `Mid-level`

Tham số n_neighbors trong UMAP kiểm soát kích thước lân cận cục bộ được sử dụng để xây dựng biểu diễn. Giá trị thấp (5-15) bảo toàn nhiều cấu trúc cục bộ hơn và tiết lộ vi cụm, trong khi giá trị cao (50-200) nắm bắt nhiều cấu trúc liên kết toàn cục hơn. Tham số min_dist kiểm soát độ gọn của cụm trong không gian được chiếu.

### #441. Tại sao không nên diễn giải khoảng cách giữa các cụm trong trực quan hóa t-SNE?
**Mức độ:** `Mid-level`

t-SNE tối ưu hóa việc bảo toàn lân cận cục bộ, không phải khoảng cách toàn cục. Hai cụm xa nhau trong không gian gốc có thể xuất hiện gần nhau trong t-SNE, và ngược lại. Kích thước cụm cũng có thể gây hiểu lầm vì t-SNE điều chỉnh thang đo cục bộ. Chỉ sự tồn tại của các cụm riêng biệt là đáng tin cậy, không phải vị trí tương đối hoặc kích thước so sánh của chúng.

### #442. PCA và K-Means nên được áp dụng theo thứ tự nào để cải thiện clustering trên dữ liệu chiều cao?
**Mức độ:** `Mid-level`

Áp dụng PCA trước K-Means thường có lợi cho dữ liệu chiều cao. PCA giảm nhiễu và dư thừa, giảm thiểu lời nguyền của chiều nơi khoảng cách trở nên ít ý nghĩa hơn, và tăng tốc K-Means. Các thành phần chính nắm bắt các hướng phương sai tối đa thường liên quan nhất đến cấu trúc cụm.

### #443. Khởi tạo K-Means++ cải thiện thuật toán K-Means tiêu chuẩn như thế nào?
**Mức độ:** `Mid-level`

K-Means++ chọn centroid ban đầu một cách xác suất, ưu tiên các điểm xa các centroid đã chọn. Khởi tạo thông minh này tránh được vấn đề các centroid ban đầu quá gần nhau, có thể dẫn đến hội tụ đến một cực tiểu cục bộ không tối ưu. K-Means++ tạo ra kết quả ổn định hơn và thường hội tụ nhanh hơn so với khởi tạo ngẫu nhiên.
