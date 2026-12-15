# 08. Jupyter & Google Colab

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 16
- **Phân bố mức độ:** Junior: 16 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#148** (`Junior`) — Jupyter notebook là gì?
- **#149** (`Junior`) — Hai loại ô (cell) chính trong Jupyter notebook là gì?
- **#150** (`Junior`) — Làm thế nào để thực thi một ô trong Jupyter notebook?
- **#151** (`Junior`) — Magic command nào đo thời gian thực thi của một dòng mã?
- **#152** (`Junior`) — Sự khác biệt giữa chế độ Edit và Command trong Jupyter là gì?
- **#153** (`Junior`) — Làm thế nào để viết công thức toán học LaTeX trong ô Markdown?
- **#154** (`Junior`) — Magic command nào hiển thị nội dung tệp hoặc ghi nội dung ô vào tệp?
- **#155** (`Junior`) — Google Colab là gì và lợi thế chính của nó là gì?
- **#156** (`Junior`) — Làm thế nào để bật GPU trong Google Colab?
- **#157** (`Junior`) — Làm thế nào để mount Google Drive trong notebook Colab để truy cập tệp?
- **#158** (`Junior`) — Magic command nào cho phép chạy lệnh shell trong notebook?
- **#159** (`Junior`) — Đâu là phương pháp tốt nhất để tổ chức một Jupyter notebook data science?
- **#160** (`Junior`) — Làm thế nào để chia sẻ một notebook Google Colab với người khác?
- **#161** (`Junior`) — Magic command nào liệt kê tất cả các biến được định nghĩa trong notebook?
- **#162** (`Junior`) — Giới hạn chính của các phiên Google Colab miễn phí là gì?
- **#163** (`Junior`) — Magic command nào tự động hiển thị biểu đồ Matplotlib trong notebook?

---

## Câu hỏi & Câu trả lời nhanh

### #148. Jupyter notebook là gì?
**Mức độ:** `Junior`

Jupyter notebook là một tài liệu tương tác kết hợp mã có thể thực thi, văn bản được định dạng (Markdown), trực quan hóa và kết quả đầu ra trong một giao diện web. Định dạng .ipynb (IPython Notebook) lưu trữ nội dung dưới dạng JSON, giúp chia sẻ mã và kết quả dễ dàng. Tên Jupyter bắt nguồn từ Julia, Python và R, ba ngôn ngữ được hỗ trợ ban đầu.

### #149. Hai loại ô (cell) chính trong Jupyter notebook là gì?
**Mức độ:** `Junior`

Jupyter notebook chủ yếu chứa các ô Code để thực thi mã Python và các ô Markdown cho văn bản được định dạng. Các ô Code cho phép chạy mã và hiển thị kết quả trực tiếp. Các ô Markdown hỗ trợ định dạng, tiêu đề, danh sách, liên kết và thậm chí công thức LaTeX để ghi lại công việc.

### #150. Làm thế nào để thực thi một ô trong Jupyter notebook?
**Mức độ:** `Junior`

Phím tắt Shift+Enter là cách tiêu chuẩn để thực thi một ô trong Jupyter. Phím tắt này chạy ô đang hoạt động và tự động chuyển sang ô tiếp theo. Bạn cũng có thể sử dụng Ctrl+Enter để thực thi mà không di chuyển, hoặc nút Run trên thanh công cụ. Các phím tắt này hoạt động trong Jupyter Notebook, JupyterLab và Google Colab.

### #151. Magic command nào đo thời gian thực thi của một dòng mã?
**Mức độ:** `Junior`

Magic command %time đo thời gian thực thi của một lệnh đơn lẻ. Nó hiển thị wall time (thời gian thực) và CPU time. Để có đo lường chính xác hơn với nhiều lần chạy, sử dụng %timeit lấy trung bình qua nhiều lần chạy. Magic command với một % áp dụng cho một dòng, những lệnh có %% áp dụng cho toàn bộ ô.

### #152. Sự khác biệt giữa chế độ Edit và Command trong Jupyter là gì?
**Mức độ:** `Junior`

Chế độ Edit (viền xanh lá) cho phép sửa đổi nội dung ô bằng cách gõ văn bản hoặc mã. Chế độ Command (viền xanh dương) cho phép sử dụng phím tắt để thao tác trên các ô (xóa, sao chép, di chuyển). Nhấn Escape chuyển sang chế độ Command, và Enter hoặc nhấp vào một ô chuyển sang chế độ Edit.

### #153. Làm thế nào để viết công thức toán học LaTeX trong ô Markdown?
**Mức độ:** `Junior`

Jupyter notebook hỗ trợ LaTeX cho công thức toán học trong các ô Markdown. Sử dụng một dấu đô la ($) cho công thức inline và hai dấu đô la ($$) cho công thức căn giữa trên dòng riêng của nó. Ví dụ, $E = mc^2$ cho inline hoặc $$\sum_{i=1}^n x_i$$ cho công thức khối. Điều này đặc biệt hữu ích để ghi lại các phương trình trong data science.

### #154. Magic command nào hiển thị nội dung tệp hoặc ghi nội dung ô vào tệp?
**Mức độ:** `Junior`

Magic command %%writefile tên_tệp ghi nội dung ô vào tệp, hữu ích để tạo các script hoặc mô-đun. Lệnh %load tên_tệp tải nội dung tệp vào ô. Các lệnh này cho phép tương tác dễ dàng với hệ thống tệp mà không cần rời khỏi notebook.

### #155. Google Colab là gì và lợi thế chính của nó là gì?
**Mức độ:** `Junior`

Google Colab (Colaboratory) là dịch vụ đám mây miễn phí của Google lưu trữ Jupyter notebook. Lợi thế chính là truy cập miễn phí đến GPU và TPU để huấn luyện mô hình machine learning. Notebook được lưu trữ trên Google Drive, tạo điều kiện chia sẻ và cộng tác. Không cần cài đặt cục bộ.

### #156. Làm thế nào để bật GPU trong Google Colab?
**Mức độ:** `Junior`

Để bật GPU trong Colab, vào Runtime sau đó Change runtime type, rồi chọn GPU từ menu Hardware accelerator. Các tùy chọn bao gồm None (CPU), GPU (T4 miễn phí hoặc truy cập trả phí cho GPU mạnh hơn) và TPU. Sau khi thay đổi, runtime khởi động lại và các thư viện như TensorFlow tự động phát hiện GPU.

### #157. Làm thế nào để mount Google Drive trong notebook Colab để truy cập tệp?
**Mức độ:** `Junior`

Để mount Google Drive trong Colab, nhập mô-đun google.colab và gọi drive.mount('/content/drive'). Một cửa sổ xác thực mở ra để cấp quyền truy cập. Sau khi mount, các tệp Drive có thể truy cập trong /content/drive/MyDrive/. Điều này cho phép tải các dataset lớn và lưu kết quả một cách liên tục.

### #158. Magic command nào cho phép chạy lệnh shell trong notebook?
**Mức độ:** `Junior`

Tiền tố ! cho phép chạy lệnh shell trực tiếp trong ô Jupyter. Ví dụ, !pip install pandas cài đặt một gói, !ls liệt kê các tệp. Để chạy nhiều lệnh shell, sử dụng %%bash ở đầu ô. Tính năng này rất cần thiết để cài đặt các phụ thuộc hoặc thao tác tệp mà không cần rời khỏi notebook.

### #159. Đâu là phương pháp tốt nhất để tổ chức một Jupyter notebook data science?
**Mức độ:** `Junior`

Một notebook được tổ chức tốt tuân theo một cấu trúc logic với các phần rõ ràng: imports và cấu hình, tải dữ liệu, khám phá (EDA), preprocessing, mô hình hóa, đánh giá, kết luận. Sử dụng tiêu đề Markdown để phân định từng phần giúp việc đọc và bảo trì dễ dàng hơn. Mỗi ô nên có mục đích cụ thể và được kèm theo các bình luận giải thích.

### #160. Làm thế nào để chia sẻ một notebook Google Colab với người khác?
**Mức độ:** `Junior`

Notebook Colab sử dụng hệ thống chia sẻ của Google Drive. Nhấp vào nút Share ở góc trên bên phải cho phép thêm cộng tác viên qua email hoặc tạo liên kết có thể chia sẻ. Các tùy chọn bao gồm: Viewer (chỉ đọc), Commenter (thêm bình luận) hoặc Editor (sửa đổi đầy đủ). Chia sẻ tạo điều kiện cộng tác thời gian thực trên các dự án dữ liệu.

### #161. Magic command nào liệt kê tất cả các biến được định nghĩa trong notebook?
**Mức độ:** `Junior`

Magic command %who liệt kê tất cả các biến được định nghĩa trong namespace hiện tại. Để biết thêm chi tiết, %whos hiển thị kiểu và giá trị của mỗi biến. Các lệnh này hữu ích cho gỡ lỗi và kiểm tra trạng thái notebook. Cũng có thể lọc theo kiểu, ví dụ %who str để chỉ hiển thị các chuỗi.

### #162. Giới hạn chính của các phiên Google Colab miễn phí là gì?
**Mức độ:** `Junior`

Các phiên Colab miễn phí có thời lượng tối đa khoảng 12 giờ và ngắt kết nối sau 90 phút không hoạt động. Tài nguyên GPU cũng bị giới hạn và được chia sẻ giữa tất cả người dùng. Đối với nhu cầu lớn hơn, Colab Pro cung cấp các phiên dài hơn, nhiều RAM hơn và quyền truy cập ưu tiên vào GPU. Nên lưu thường xuyên vào Google Drive.

### #163. Magic command nào tự động hiển thị biểu đồ Matplotlib trong notebook?
**Mức độ:** `Junior`

Magic command %matplotlib inline hiển thị biểu đồ Matplotlib trực tiếp trong notebook, dưới ô mã. Trong JupyterLab và các phiên bản Jupyter gần đây, lệnh này không còn cần thiết vì hành vi này được bật theo mặc định. Một lựa chọn thay thế là %matplotlib widget cho các biểu đồ tương tác với zoom và pan.
