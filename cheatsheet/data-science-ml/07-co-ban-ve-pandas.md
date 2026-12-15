# 07. Cơ bản về Pandas

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#126** (`Junior`) — Cấu trúc dữ liệu chính của Pandas để lưu trữ dữ liệu dạng bảng với các hàng và cột được đặt tên là gì?
- **#127** (`Junior`) — Cấu trúc Pandas nào đại diện cho một cột dữ liệu duy nhất với một chỉ mục?
- **#128** (`Junior`) — Làm thế nào để tạo DataFrame từ một dictionary Python trong đó các khóa trở thành tên cột?
- **#129** (`Junior`) — Phương thức nào nên được sử dụng để đọc tệp CSV và tải vào DataFrame?
- **#130** (`Junior`) — Phương thức nào hiển thị các hàng đầu tiên của DataFrame để xem trước dữ liệu nhanh?
- **#131** (`Junior`) — Làm thế nào để truy cập một cột cụ thể có tên 'age' từ DataFrame?
- **#132** (`Junior`) — Sự khác biệt chính giữa loc và iloc cho việc lập chỉ mục là gì?
- **#133** (`Junior`) — Làm thế nào để chọn các hàng từ 0 đến 4 (bao gồm) của DataFrame bằng iloc?
- **#134** (`Junior`) — Làm thế nào để lọc DataFrame chỉ giữ các hàng có cột 'age' lớn hơn 30?
- **#135** (`Junior`) — Nên sử dụng các toán tử nào để kết hợp nhiều điều kiện lọc trong Pandas?
- **#136** (`Junior`) — Phương thức nào phát hiện các giá trị thiếu (NaN) trong DataFrame?
- **#137** (`Junior`) — Làm thế nào để thay thế tất cả các giá trị thiếu trong một cột bằng một giá trị cụ thể như 0?
- **#138** (`Junior`) — Phương thức nào xóa các hàng chứa ít nhất một giá trị thiếu?
- **#139** (`Junior`) — Thuộc tính nào hiển thị kiểu dữ liệu của mỗi cột trong DataFrame?
- **#140** (`Junior`) — Làm thế nào để chuyển đổi một cột kiểu string sang kiểu số (float)?
- **#141** (`Junior`) — Phương thức nào cung cấp tóm tắt thống kê của các cột số (trung bình, trung vị, độ lệch chuẩn, v.v.)?
- **#142** (`Junior`) — Thuộc tính nào trả về số hàng và cột của DataFrame dưới dạng tuple?
- **#143** (`Junior`) — Làm thế nào để đổi tên một cột từ 'old_name' thành 'new_name' trong DataFrame?
- **#144** (`Junior`) — Làm thế nào để thêm một cột mới được tính từ một cột hiện có?
- **#145** (`Junior`) — Phương thức nào sắp xếp DataFrame theo giá trị của một hoặc nhiều cột?
- **#146** (`Junior`) — Làm thế nào để xóa một cột khỏi DataFrame?
- **#147** (`Junior`) — Phương thức nào đếm số lượng giá trị duy nhất trong một cột?

---

## Câu hỏi & Câu trả lời nhanh

### #126. Cấu trúc dữ liệu chính của Pandas để lưu trữ dữ liệu dạng bảng với các hàng và cột được đặt tên là gì?
**Mức độ:** `Junior`

DataFrame là cấu trúc dữ liệu trung tâm của Pandas, được thiết kế để lưu trữ dữ liệu dạng bảng hai chiều. Mỗi cột có thể chứa một kiểu dữ liệu khác nhau, và cả hàng và cột đều có nhãn (index). Cấu trúc này tương tự như bảng tính Excel hoặc bảng SQL, giúp dễ dàng thao tác với dữ liệu có cấu trúc.

### #127. Cấu trúc Pandas nào đại diện cho một cột dữ liệu duy nhất với một chỉ mục?
**Mức độ:** `Junior`

Series là một cấu trúc một chiều có thể chứa bất kỳ kiểu dữ liệu nào (số nguyên, chuỗi, số thực, đối tượng Python). Mỗi phần tử có một chỉ mục liên kết, cho phép truy cập giá trị theo nhãn của chúng. Một cột được trích xuất từ DataFrame sẽ tự động được chuyển đổi thành Series.

### #128. Làm thế nào để tạo DataFrame từ một dictionary Python trong đó các khóa trở thành tên cột?
**Mức độ:** `Junior`

Hàm pd.DataFrame() trực tiếp chấp nhận một dictionary Python. Các khóa của dictionary tự động trở thành tên cột và các giá trị (danh sách hoặc mảng) trở thành dữ liệu của mỗi cột. Phương pháp này là cách phổ biến nhất để tạo DataFrame từ dữ liệu có cấu trúc trong Python.

### #129. Phương thức nào nên được sử dụng để đọc tệp CSV và tải vào DataFrame?
**Mức độ:** `Junior`

Hàm pd.read_csv() là phương thức tiêu chuẩn để tải các tệp CSV vào Pandas. Nó cung cấp nhiều tham số tùy chọn để xử lý dấu phân cách, mã hóa, tiêu đề, kiểu cột và giá trị thiếu. Hàm này được tối ưu hóa để đọc hiệu quả các tệp có dung lượng vài gigabyte.

### #130. Phương thức nào hiển thị các hàng đầu tiên của DataFrame để xem trước dữ liệu nhanh?
**Mức độ:** `Junior`

Phương thức head() hiển thị 5 hàng đầu tiên của DataFrame theo mặc định. Có thể chỉ định một số khác bằng cách truyền một đối số kiểu integer, ví dụ head(10) cho 10 hàng đầu tiên. Phương thức này rất cần thiết để kiểm tra nhanh cấu trúc và nội dung dữ liệu sau khi tải.

### #131. Làm thế nào để truy cập một cột cụ thể có tên 'age' từ DataFrame?
**Mức độ:** `Junior`

Cả hai cú pháp df['age'] và df.age đều cho phép truy cập cột. Ký pháp dấu ngoặc vuông được ưu tiên vì nó hoạt động với tất cả các tên cột, bao gồm cả các tên có khoảng trắng hoặc ký tự đặc biệt. Nó cũng tránh xung đột với các phương thức của DataFrame.

### #132. Sự khác biệt chính giữa loc và iloc cho việc lập chỉ mục là gì?
**Mức độ:** `Junior`

loc sử dụng nhãn của chỉ mục và cột để truy cập dữ liệu, trong khi iloc sử dụng vị trí số nguyên (integer location). Ví dụ, df.loc[0] truy cập hàng có nhãn 0, trong khi df.iloc[0] truy cập hàng đầu tiên bất kể nhãn của nó. Sự khác biệt này rất quan trọng khi chỉ mục không phải là số.

### #133. Làm thế nào để chọn các hàng từ 0 đến 4 (bao gồm) của DataFrame bằng iloc?
**Mức độ:** `Junior`

Với iloc, slicing tuân theo các quy ước của Python trong đó giới hạn trên bị loại trừ. Để bao gồm hàng 4 (vị trí 4), hãy sử dụng df.iloc[0:5] hoặc df.iloc[:5]. Điều này trả về các hàng ở vị trí 0, 1, 2, 3 và 4, tổng cộng 5 hàng. Cú pháp này phù hợp với slicing list của Python.

### #134. Làm thế nào để lọc DataFrame chỉ giữ các hàng có cột 'age' lớn hơn 30?
**Mức độ:** `Junior`

Lọc boolean liên quan đến việc truyền một điều kiện trong dấu ngoặc. Biểu thức df['age'] > 30 tạo ra một Series boolean (True/False cho mỗi hàng). Khi Series này được truyền vào DataFrame, chỉ các hàng tương ứng với True được trả về. Kỹ thuật này là cơ bản cho việc chọn dữ liệu có điều kiện.

### #135. Nên sử dụng các toán tử nào để kết hợp nhiều điều kiện lọc trong Pandas?
**Mức độ:** `Junior`

Trong Pandas, các toán tử logic của Python (and, or, not) không hoạt động với Series. Phải sử dụng các toán tử bit: & cho AND, | cho OR, ~ cho NOT. Mỗi điều kiện phải được bao quanh bởi dấu ngoặc đơn do thứ tự ưu tiên của toán tử. Ví dụ: df[(df['age'] > 30) & (df['city'] == 'Paris')].

### #136. Phương thức nào phát hiện các giá trị thiếu (NaN) trong DataFrame?
**Mức độ:** `Junior`

Phương thức isna() (hoặc bí danh isnull()) trả về một DataFrame boolean trong đó True chỉ ra một giá trị thiếu. Để đếm các giá trị thiếu theo cột, thường kết hợp với sum(): df.isna().sum(). Phương thức này rất cần thiết cho việc khám phá dữ liệu và tiền xử lý trước khi mô hình hóa.

### #137. Làm thế nào để thay thế tất cả các giá trị thiếu trong một cột bằng một giá trị cụ thể như 0?
**Mức độ:** `Junior`

Phương thức fillna() thay thế các giá trị NaN bằng giá trị được chỉ định. Nó có thể được áp dụng cho một cột cụ thể hoặc toàn bộ DataFrame. Theo mặc định, nó trả về một bản sao, vì vậy kết quả phải được gán lại hoặc sử dụng inplace=True. Cũng có thể điền bằng giá trị trung bình, trung vị hoặc giá trị trước đó (method='ffill').

### #138. Phương thức nào xóa các hàng chứa ít nhất một giá trị thiếu?
**Mức độ:** `Junior`

Phương thức dropna() theo mặc định xóa tất cả các hàng chứa ít nhất một NaN. Tham số how='all' chỉ xóa các hàng có tất cả giá trị là NaN. Tham số subset nhắm mục tiêu các cột cụ thể. Phương thức này hữu ích khi các giá trị thiếu ít và không thể impute được.

### #139. Thuộc tính nào hiển thị kiểu dữ liệu của mỗi cột trong DataFrame?
**Mức độ:** `Junior`

Thuộc tính dtypes trả về một Series với kiểu dữ liệu của mỗi cột (int64, float64, object, bool, datetime64, v.v.). Thông tin này rất quan trọng để xác định các cột có kiểu không chính xác, như số được lưu dưới dạng chuỗi. Các kiểu ảnh hưởng đến việc sử dụng bộ nhớ và các thao tác có thể thực hiện trên dữ liệu.

### #140. Làm thế nào để chuyển đổi một cột kiểu string sang kiểu số (float)?
**Mức độ:** `Junior`

Phương thức astype() chuyển đổi một cột sang kiểu được chỉ định. Đối với chuyển đổi từ chuỗi sang số, pd.to_numeric() mạnh mẽ hơn vì nó xử lý lỗi với tham số errors='coerce' (chuyển đổi các giá trị không phải số thành NaN). Việc chuyển đổi này thường cần thiết sau khi tải dữ liệu CSV.

### #141. Phương thức nào cung cấp tóm tắt thống kê của các cột số (trung bình, trung vị, độ lệch chuẩn, v.v.)?
**Mức độ:** `Junior`

Phương thức describe() tạo ra một tóm tắt thống kê bao gồm count, mean, std, min, 25%, 50% (trung vị), 75% và max cho mỗi cột số. Với include='all', nó cũng bao gồm các cột phân loại với count, unique, top và freq. Phương thức này rất cần thiết cho việc khám phá dữ liệu ban đầu.

### #142. Thuộc tính nào trả về số hàng và cột của DataFrame dưới dạng tuple?
**Mức độ:** `Junior`

Thuộc tính shape trả về một tuple (số_hàng, số_cột). Ví dụ, một DataFrame có 1000 hàng và 5 cột sẽ có shape = (1000, 5). Đây là một thuộc tính chứ không phải phương thức, vì vậy nó được sử dụng mà không có dấu ngoặc. Thông tin này cơ bản để hiểu kích thước của dữ liệu đang được thao tác.

### #143. Làm thế nào để đổi tên một cột từ 'old_name' thành 'new_name' trong DataFrame?
**Mức độ:** `Junior`

Phương thức rename() với tham số columns chấp nhận một dictionary ánh xạ old_name: new_name. Theo mặc định, nó trả về một DataFrame mới, vì vậy cần gán lại hoặc inplace=True. Để đổi tên tất cả các cột cùng một lúc, một danh sách cũng có thể được gán trực tiếp cho df.columns.

### #144. Làm thế nào để thêm một cột mới được tính từ một cột hiện có?
**Mức độ:** `Junior`

Việc thêm cột được thực hiện bằng phép gán đơn giản với ký pháp dấu ngoặc vuông. Các thao tác được vector hóa, vì vậy df['new'] = df['old'] * 2 nhân mỗi giá trị với 2 mà không cần vòng lặp rõ ràng. Cú pháp này trực quan và hiệu quả nhờ tối ưu hóa NumPy nằm dưới Pandas.

### #145. Phương thức nào sắp xếp DataFrame theo giá trị của một hoặc nhiều cột?
**Mức độ:** `Junior`

Phương thức sort_values() sắp xếp DataFrame theo một hoặc nhiều cột. Tham số by chấp nhận một tên cột hoặc một danh sách. Tham số ascending (True theo mặc định) kiểm soát thứ tự sắp xếp. Để sắp xếp theo chỉ mục thay vì giá trị, hãy sử dụng sort_index(). Các phương thức này trả về một DataFrame mới theo mặc định.

### #146. Làm thế nào để xóa một cột khỏi DataFrame?
**Mức độ:** `Junior`

Phương thức drop() với axis=1 (hoặc axis='columns') xóa các cột. Theo mặc định, nó trả về một DataFrame mới. Tham số errors='ignore' ngăn lỗi nếu cột không tồn tại. Hoặc, del df['column'] sửa đổi DataFrame tại chỗ. Để xóa các hàng, hãy sử dụng axis=0 (giá trị mặc định).

### #147. Phương thức nào đếm số lượng giá trị duy nhất trong một cột?
**Mức độ:** `Junior`

Phương thức nunique() trả về số lượng giá trị riêng biệt trong một Series hoặc cột. Để lấy danh sách các giá trị duy nhất, hãy sử dụng unique(). Để đếm số lần xuất hiện của mỗi giá trị, value_counts() là phương thức phù hợp. Các phương thức này rất cần thiết cho phân tích khám phá dữ liệu phân loại.
