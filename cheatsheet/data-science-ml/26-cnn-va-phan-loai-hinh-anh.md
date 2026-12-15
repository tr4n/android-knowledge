# 26. CNN và phân loại hình ảnh

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#534** (`Senior`) — Phép convolution trong CNN là gì?
- **#535** (`Senior`) — Vai trò của stride trong lớp convolution là gì?
- **#536** (`Senior`) — Mục đích của padding trong lớp convolution là gì?
- **#537** (`Senior`) — Sự khác biệt giữa Max Pooling và Average Pooling là gì?
- **#538** (`Senior`) — Feature map trong CNN là gì?
- **#539** (`Senior`) — Tại sao các bộ lọc convolution thường có kích thước nhỏ (3x3 hoặc 5x5)?
- **#540** (`Senior`) — Đổi mới kiến trúc nào đã làm cho ResNet trở nên nổi tiếng và cho phép training các mạng rất sâu?
- **#541** (`Senior`) — Đặc điểm chính của kiến trúc VGG là gì?
- **#542** (`Senior`) — Transfer learning trong bối cảnh CNN là gì?
- **#543** (`Senior`) — Sự khác biệt giữa feature extraction và fine-tuning trong transfer learning là gì?
- **#544** (`Senior`) — Data augmentation là gì và tại sao nó quan trọng trong computer vision?
- **#545** (`Senior`) — Các phép biến đổi data augmentation nào thường được sử dụng cho phân loại hình ảnh?
- **#546** (`Senior`) — Vai trò của Global Average Pooling (GAP) ở cuối mạng CNN là gì?
- **#547** (`Senior`) — Batch normalization giúp training CNN như thế nào?
- **#548** (`Senior`) — Convolution 1x1 là gì và mục đích của nó trong kiến trúc CNN là gì?
- **#549** (`Senior`) — Chiến lược fine-tuning nào được khuyến nghị cho một dataset nhỏ với miền khác với dataset đã được huấn luyện trước?
- **#550** (`Senior`) — Đặc điểm chính của kiến trúc EfficientNet là gì?
- **#551** (`Senior`) — Cách chuẩn hóa hình ảnh chính xác cho một mô hình được huấn luyện trước trên ImageNet là gì?
- **#552** (`Senior`) — Receptive field trong CNN là gì và tại sao nó quan trọng?
- **#553** (`Senior`) — Kỹ thuật nào cho phép hình dung những gì một CNN đã học để phát hiện?
- **#554** (`Senior`) — Làm thế nào để xử lý overfitting trong CNN với một dataset nhỏ?
- **#555** (`Senior`) — Kiến trúc của module Inception (GoogLeNet) là gì?
- **#556** (`Senior`) — Tại sao sử dụng depthwise separable convolutions?
- **#557** (`Senior`) — Làm thế nào để chọn giữa các kiến trúc CNN được huấn luyện trước khác nhau cho một dự án phân loại?

---

## Câu hỏi & Câu trả lời nhanh

### #534. Phép convolution trong CNN là gì?
**Mức độ:** `Senior`

Convolution là một phép toán toán học áp dụng bộ lọc (kernel) lên hình ảnh bằng cách trượt bộ lọc này trên đầu vào và tính tích vô hướng tại mỗi vị trí. Điều này cho phép trích xuất các feature cục bộ như cạnh, texture hoặc mẫu. Khác với mạng dense nơi mỗi nơ-ron được kết nối với tất cả đầu vào, convolution khai thác cấu trúc không gian của hình ảnh bằng cách chia sẻ trọng số bộ lọc trên toàn bộ hình ảnh.

### #535. Vai trò của stride trong lớp convolution là gì?
**Mức độ:** `Senior`

Stride xác định kích thước bước khi di chuyển bộ lọc qua hình ảnh. Stride bằng 1 di chuyển bộ lọc một pixel mỗi bước, trong khi stride bằng 2 di chuyển nó 2 pixel, do đó giảm kích thước đầu ra. Tăng stride cho phép giảm kích thước không gian của feature map và chi phí tính toán, nhưng cũng có thể gây mất thông tin nếu stride quá lớn.

### #536. Mục đích của padding trong lớp convolution là gì?
**Mức độ:** `Senior`

Padding bao gồm việc thêm các pixel (thường là số không) xung quanh hình ảnh đầu vào trước khi áp dụng convolution. Điều này cho phép kiểm soát kích thước đầu ra và bảo toàn thông tin ở các cạnh hình ảnh. Với padding 'same', đầu ra có cùng kích thước với đầu vào, trong khi với 'valid' (không padding), kích thước giảm. Padding cũng ngăn các pixel ở cạnh bị thiếu đại diện trong feature map.

### #537. Sự khác biệt giữa Max Pooling và Average Pooling là gì?
**Mức độ:** `Senior`

Max Pooling chọn giá trị tối đa trong mỗi vùng pooling, bảo toàn các feature chiếm ưu thế nhất và đưa vào một số bất biến dịch chuyển. Average Pooling tính trung bình các giá trị, tạo ra feature map mượt hơn nhưng có thể làm loãng các feature quan trọng. Trong thực tế, Max Pooling được sử dụng phổ biến hơn ở các lớp đầu vì nó bảo toàn tốt hơn các feature phân biệt, trong khi Average Pooling đôi khi được sử dụng ở cuối mạng (Global Average Pooling).

### #538. Feature map trong CNN là gì?
**Mức độ:** `Senior`

Feature map là kết quả của việc áp dụng bộ lọc convolution lên một đầu vào. Mỗi bộ lọc phát hiện một loại feature cụ thể (cạnh, texture, mẫu) và tạo ra một feature map tương ứng. Các lớp đầu tạo ra feature map phát hiện các feature cấp thấp (đường, cạnh), trong khi các lớp sâu hơn kết hợp các feature này để phát hiện các khái niệm cấp cao hơn (hình dạng, đối tượng).

### #539. Tại sao các bộ lọc convolution thường có kích thước nhỏ (3x3 hoặc 5x5)?
**Mức độ:** `Senior`

Các bộ lọc nhỏ (3x3) mang lại một số lợi thế: chúng giảm đáng kể số lượng tham số so với các bộ lọc lớn, cho phép mạng sâu hơn. Hai lớp 3x3 liên tiếp có receptive field tương đương với một lớp 5x5, nhưng với ít tham số hơn và nhiều phi tuyến tính hơn (thông qua kích hoạt). Các bộ lọc 3x3 đã trở thành tiêu chuẩn kể từ VGG, mang lại sự cân bằng tốt giữa khả năng biểu đạt và hiệu quả tính toán.

### #540. Đổi mới kiến trúc nào đã làm cho ResNet trở nên nổi tiếng và cho phép training các mạng rất sâu?
**Mức độ:** `Senior`

ResNet đã giới thiệu skip connection (hoặc kết nối residual), cho phép gradient chảy trực tiếp qua mạng bằng cách bỏ qua một số lớp nhất định. Thay vì học hàm H(x) trực tiếp, mạng học hàm residual F(x) = H(x) - x, sau đó thêm đầu vào x để có H(x) = F(x) + x. Điều này giải quyết vấn đề suy giảm khi các mạng rất sâu có hiệu suất kém hơn các mạng nông hơn.

### #541. Đặc điểm chính của kiến trúc VGG là gì?
**Mức độ:** `Senior`

VGG được đặc trưng bởi kiến trúc đơn giản và đồng nhất chỉ sử dụng các bộ lọc convolution 3x3 được xếp chồng tuần tự. Cách tiếp cận này đã chứng minh rằng việc tăng độ sâu của mạng với các bộ lọc nhỏ hiệu quả hơn việc sử dụng các bộ lọc lớn. VGG tồn tại trong nhiều biến thể (VGG16, VGG19) tùy thuộc vào số lượng lớp. Mặc dù đơn giản, VGG chứa nhiều tham số (138M cho VGG16) chủ yếu trong các lớp fully connected cuối cùng.

### #542. Transfer learning trong bối cảnh CNN là gì?
**Mức độ:** `Senior`

Transfer learning bao gồm việc tái sử dụng một mô hình được huấn luyện trước trên một dataset lớn (như ImageNet với 1,2 triệu hình ảnh) cho một nhiệm vụ mới. Các lớp convolution học các feature chung (cạnh, texture, hình dạng) có thể chuyển sang các lĩnh vực khác. Người ta có thể sử dụng mô hình như một bộ trích xuất feature cố định, hoặc fine-tune một số hoặc tất cả các lớp trên dataset mới. Cách tiếp cận này đặc biệt hữu ích khi dataset mục tiêu nhỏ.

### #543. Sự khác biệt giữa feature extraction và fine-tuning trong transfer learning là gì?
**Mức độ:** `Senior`

Trong feature extraction, trọng số của các lớp convolutional đã được huấn luyện trước được đóng băng và chỉ các lớp mới (classifier) được huấn luyện. Điều này nhanh và phù hợp cho dataset nhỏ hoặc khi miền mục tiêu tương tự miền nguồn. Trong fine-tuning, một số hoặc tất cả các lớp được mở băng và huấn luyện lại với learning rate thấp. Điều này cho phép điều chỉnh các feature cho miền mới nhưng cần nhiều dữ liệu hơn và có nguy cơ overfitting.

### #544. Data augmentation là gì và tại sao nó quan trọng trong computer vision?
**Mức độ:** `Senior`

Data augmentation bao gồm việc áp dụng các phép biến đổi ngẫu nhiên cho hình ảnh training (xoay, lật, zoom, crop, thay đổi độ sáng) để tạo ra các biến thể. Điều này tăng kích thước dataset một cách nhân tạo và cải thiện khả năng tổng quát hóa của mô hình bằng cách buộc nó học các feature bất biến với phép biến đổi. Kỹ thuật này rất cần thiết để giảm overfitting, đặc biệt với các dataset nhỏ nơi mô hình có nguy cơ ghi nhớ hình ảnh.

### #545. Các phép biến đổi data augmentation nào thường được sử dụng cho phân loại hình ảnh?
**Mức độ:** `Senior`

Các phép biến đổi phổ biến bao gồm: lật ngang/dọc, xoay ngẫu nhiên, zoom in/out, random crop, dịch chuyển, thay đổi độ sáng/độ tương phản/độ bão hòa và cutout/random erasing. Việc lựa chọn phép biến đổi phụ thuộc vào lĩnh vực: đối với hình ảnh y tế, tránh các phép lật có thể thay đổi ý nghĩa giải phẫu. Các thư viện như Albumentations cung cấp các phép biến đổi nâng cao được tối ưu hóa và có thể kết hợp.

### #546. Vai trò của Global Average Pooling (GAP) ở cuối mạng CNN là gì?
**Mức độ:** `Senior`

Global Average Pooling tính trung bình của từng feature map hoàn chỉnh, giảm mỗi map xuống một giá trị duy nhất. Điều này thay thế các lớp fully connected truyền thống, giảm đáng kể số lượng tham số và rủi ro overfitting. GAP cũng hoạt động như một bộ điều chỉnh cấu trúc vì nó buộc mỗi feature map đại diện cho một đặc tính toàn cục của hình ảnh. Kỹ thuật này được phổ biến bởi GoogLeNet (Inception) và đã trở thành tiêu chuẩn trong các kiến trúc hiện đại.

### #547. Batch normalization giúp training CNN như thế nào?
**Mức độ:** `Senior`

Batch normalization chuẩn hóa các kích hoạt của mỗi lớp bằng cách trừ trung bình và chia cho độ lệch chuẩn của batch, sau đó áp dụng phép biến đổi affine đã học (gamma, beta). Điều này ổn định phân phối kích hoạt trong quá trình training, cho phép sử dụng learning rate cao hơn và tăng tốc sự hội tụ. Batch norm cũng giảm sự phụ thuộc vào khởi tạo trọng số và hoạt động như một bộ điều chỉnh nhẹ, đôi khi giảm nhu cầu dropout.

### #548. Convolution 1x1 là gì và mục đích của nó trong kiến trúc CNN là gì?
**Mức độ:** `Senior`

Convolution 1x1 áp dụng một bộ lọc kích thước 1x1 tại mỗi vị trí không gian, hoạt động như một sự kết hợp tuyến tính của các kênh. Mục đích chính của nó là sửa đổi số lượng kênh (feature map) mà không thay đổi kích thước không gian. Nó cho phép giảm chiều trước các convolution tốn kém (như trong Inception), thêm phi tuyến tính bổ sung, và tạo ra các tương tác giữa các kênh. Kỹ thuật này cần thiết trong các kiến trúc hiện đại để kiểm soát độ phức tạp.

### #549. Chiến lược fine-tuning nào được khuyến nghị cho một dataset nhỏ với miền khác với dataset đã được huấn luyện trước?
**Mức độ:** `Senior`

Đối với một dataset nhỏ với miền khác, chiến lược tốt nhất là bắt đầu với feature extraction (các lớp convolutional đóng băng), sau đó mở băng dần các lớp trên với learning rate rất thấp. Các lớp đầu chứa các feature chung (cạnh, texture) vẫn hữu ích, trong khi các lớp sâu hơn đặc trưng hơn cho miền gốc và cần được điều chỉnh. Cách tiếp cận này tránh overfitting trong khi cho phép điều chỉnh cho miền mới.

### #550. Đặc điểm chính của kiến trúc EfficientNet là gì?
**Mức độ:** `Senior`

EfficientNet giới thiệu compound scaling, một phương pháp scale đồng đều ba kích thước của mạng (độ sâu, độ rộng, độ phân giải) với hệ số kết hợp. Thay vì tăng tùy tiện một kích thước duy nhất, EfficientNet sử dụng tỷ lệ cố định được xác định bằng neural architecture search (NAS). Điều này tạo ra các mô hình hiệu quả hơn: EfficientNet-B7 đạt độ chính xác tốt hơn ResNet-152 với ít hơn 8 lần tham số. Họ EfficientNet (B0-B7) cung cấp các sự đánh đổi hiệu suất/hiệu quả khác nhau.

### #551. Cách chuẩn hóa hình ảnh chính xác cho một mô hình được huấn luyện trước trên ImageNet là gì?
**Mức độ:** `Senior`

Để sử dụng một mô hình được huấn luyện trước trên ImageNet, hình ảnh phải được chuẩn hóa với cùng các thống kê được sử dụng trong quá trình training: trừ trung bình ImageNet (0.485, 0.456, 0.406 cho RGB) và chia cho độ lệch chuẩn (0.229, 0.224, 0.225). Việc chuẩn hóa này quan trọng vì các trọng số đã được huấn luyện trước mong đợi các phân phối đầu vào cụ thể. Sử dụng chuẩn hóa khác (như chỉ chia cho 255) làm giảm đáng kể hiệu suất transfer learning.

### #552. Receptive field trong CNN là gì và tại sao nó quan trọng?
**Mức độ:** `Senior`

Receptive field là vùng của hình ảnh đầu vào ảnh hưởng đến một nơ-ron cụ thể trong một lớp sâu. Nó tăng theo độ sâu của mạng: mỗi lớp convolution và pooling mở rộng receptive field. Receptive field lớn hơn cho phép nắm bắt các mẫu toàn cầu hơn và các mối quan hệ không gian mở rộng. Đây là lý do tại sao các lớp sâu có thể phát hiện toàn bộ đối tượng trong khi các lớp đầu chỉ thấy các chi tiết cục bộ như cạnh.

### #553. Kỹ thuật nào cho phép hình dung những gì một CNN đã học để phát hiện?
**Mức độ:** `Senior`

Một số kỹ thuật cho phép hình dung quá trình học của CNN. Grad-CAM (Gradient-weighted Class Activation Mapping) tạo ra các heatmap cho thấy vùng nào của hình ảnh là quan trọng cho một dự đoán. Ta cũng có thể hình dung các bộ lọc đã học, các feature map trung gian, hoặc sử dụng các kỹ thuật như feature visualization tạo ra các hình ảnh tối đa hóa kích hoạt của một số nơ-ron nhất định. Những công cụ này là cần thiết để diễn giải và gỡ lỗi các mô hình vision.

### #554. Làm thế nào để xử lý overfitting trong CNN với một dataset nhỏ?
**Mức độ:** `Senior`

Một số kỹ thuật chống overfitting với dữ liệu hạn chế: data augmentation để tăng dataset một cách nhân tạo, transfer learning để tận dụng các feature đã học trước, dropout để vô hiệu hóa nơ-ron ngẫu nhiên, L2 regularization trên trọng số, early stopping để dừng trước khi over-learning, và giảm độ phức tạp của mô hình. Cũng rất quan trọng để giám sát validation loss để phát hiện khi mô hình bắt đầu ghi nhớ thay vì tổng quát hóa.

### #555. Kiến trúc của module Inception (GoogLeNet) là gì?
**Mức độ:** `Senior`

Module Inception áp dụng song song nhiều kích thước convolution (1x1, 3x3, 5x5) và max pooling trên cùng một đầu vào, sau đó nối các kết quả. Điều này cho phép nắm bắt các feature ở các tỷ lệ khác nhau cùng lúc mà không cần phải chọn một kích thước bộ lọc duy nhất. Convolution 1x1 được sử dụng trước các convolution lớn hơn để giảm chiều và chi phí tính toán. Kiến trúc này đã chứng minh rằng tăng độ rộng mạng (song song) cũng hiệu quả như tăng độ sâu.

### #556. Tại sao sử dụng depthwise separable convolutions?
**Mức độ:** `Senior`

Depthwise separable convolutions phân tách một convolution chuẩn thành hai bước: một depthwise convolution (một bộ lọc trên mỗi kênh đầu vào) tiếp theo là một pointwise convolution (1x1). Phân tích này giảm đáng kể số lượng tham số và phép tính. Đối với convolution 3x3 với 64 kênh đầu vào và 128 kênh đầu ra, các phép nhân trên mỗi vị trí không gian giảm từ 73728 xuống 8896. Kỹ thuật này là cốt lõi của các kiến trúc nhẹ như MobileNet, được tối ưu hóa cho mobile và edge computing.

### #557. Làm thế nào để chọn giữa các kiến trúc CNN được huấn luyện trước khác nhau cho một dự án phân loại?
**Mức độ:** `Senior`

Lựa chọn phụ thuộc vào một số tiêu chí: ràng buộc tài nguyên (EfficientNet-B0 hoặc MobileNet cho mobile, ResNet-50 cho sự cân bằng tốt giữa hiệu suất/kích thước), kích thước dataset (mô hình nhẹ hơn nếu dữ liệu hạn chế để tránh overfitting), độ chính xác yêu cầu (EfficientNet-B7 hoặc ResNet-152 cho accuracy tốt nhất), và thời gian suy luận chấp nhận được. Khuyến nghị bắt đầu với một mô hình tiêu chuẩn như ResNet-50 hoặc EfficientNet-B0, sau đó lặp lại dựa trên kết quả và ràng buộc cụ thể của dự án.
