# 12. Python & Pandas - Cơ bản

- **Công nghệ:** Data Analytics (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Data Analytics](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#226** (`Junior`) — Cấu trúc dữ liệu chính của Pandas để lưu trữ dữ liệu dạng bảng là gì?
- **#227** (`Junior`) — Series trong Pandas là gì?
- **#228** (`Junior`) — Hàm Pandas nào đọc file CSV và tải nó vào DataFrame?
- **#229** (`Junior`) — Thuộc tính df.shape trả về cái gì trên một DataFrame?
- **#230** (`Junior`) — Phương thức nào hiển thị 5 hàng đầu tiên của DataFrame?
- **#231** (`Junior`) — Phương thức df.info() trả về cái gì?
- **#232** (`Junior`) — Phương thức df.describe() trả về cái gì?
- **#233** (`Junior`) — Làm thế nào để truy cập danh sách tên cột của một DataFrame?
- **#234** (`Junior`) — Sự khác biệt giữa df.loc[] và df.iloc[] là gì?
- **#235** (`Junior`) — Làm thế nào để chọn một cột từ DataFrame và nhận được một Series?
- **#236** (`Junior`) — Làm thế nào để lọc các hàng của DataFrame nơi cột 'age' lớn hơn 30?
- **#237** (`Junior`) — Làm thế nào để kết hợp nhiều điều kiện lọc trong Pandas DataFrame?
- **#238** (`Junior`) — Thuộc tính nào hiển thị kiểu dữ liệu của mỗi cột trong DataFrame?
- **#239** (`Junior`) — Làm thế nào để chọn các hàng 10 đến 19 (bao gồm) từ DataFrame theo vị trí?
- **#240** (`Junior`) — Phương thức nào kiểm tra số lượng giá trị bị thiếu trên mỗi cột?
- **#241** (`Junior`) — Làm thế nào để chuyển đổi kiểu của cột từ 'object' sang 'int64' trong Pandas?
- **#242** (`Junior`) — Sự khác biệt giữa df.loc[] với nhãn và df.iloc[] với slicing cho các giới hạn là gì?
- **#243** (`Junior`) — Làm thế nào để chọn nhiều cột cụ thể từ một DataFrame?
- **#244** (`Junior`) — Phương thức nào đếm số lần xuất hiện của mỗi giá trị duy nhất trong một Series?
- **#245** (`Junior`) — Làm thế nào để đặt lại index của DataFrame sau khi lọc để có được index tuần tự?

---

## Câu hỏi & Câu trả lời nhanh

### #226. Cấu trúc dữ liệu chính của Pandas để lưu trữ dữ liệu dạng bảng là gì?
**Mức độ:** `Junior`

DataFrame là cấu trúc dữ liệu cốt lõi của Pandas. Nó đại diện cho một bảng hai chiều với các hàng và cột, tương tự như spreadsheet hoặc bảng SQL. Mỗi cột là một Series, và mỗi hàng có một index. DataFrame cho phép thao tác hiệu quả với dữ liệu có cấu trúc thông qua nhiều phương thức tích hợp sẵn.

### #227. Series trong Pandas là gì?
**Mức độ:** `Junior`

Series là một mảng một chiều có index. Nó đại diện cho một cột dữ liệu duy nhất trong DataFrame. Mỗi phần tử có một nhãn (index) cho phép truy cập nhanh theo tên hoặc vị trí. Series chỉ có thể chứa một kiểu dữ liệu (int, float, string, v.v.), điều này phân biệt nó với một list Python thông thường.

### #228. Hàm Pandas nào đọc file CSV và tải nó vào DataFrame?
**Mức độ:** `Junior`

Hàm pd.read_csv() đọc file CSV và trả về một DataFrame. Nó chấp nhận nhiều tham số: sep cho dấu phân cách, header cho hàng tiêu đề, encoding cho mã hóa file, dtype để buộc kiểu cột, và na_values để định nghĩa giá trị bị thiếu. Đây là phương pháp phổ biến nhất để nhập dữ liệu vào Pandas.

### #229. Thuộc tính df.shape trả về cái gì trên một DataFrame?
**Mức độ:** `Junior`

Thuộc tính shape trả về một tuple (số_hàng, số_cột). Đây là cách nhanh chóng để biết kích thước của DataFrame mà không cần đếm thủ công. Ví dụ, một DataFrame có 1000 hàng và 5 cột sẽ trả về (1000, 5). Đây là một thuộc tính, không phải phương thức, nên sử dụng không có dấu ngoặc.

### #230. Phương thức nào hiển thị 5 hàng đầu tiên của DataFrame?
**Mức độ:** `Junior`

Phương thức df.head() hiển thị 5 hàng đầu tiên của DataFrame theo mặc định. Có thể chỉ định số lượng khác bằng cách truyền một đối số, ví dụ df.head(10) cho 10 hàng đầu tiên. Đối tác của nó, df.tail(), hiển thị các hàng cuối cùng. Các phương thức này cần thiết để kiểm tra dữ liệu nhanh sau khi tải.

### #231. Phương thức df.info() trả về cái gì?
**Mức độ:** `Junior`

Phương thức df.info() hiển thị một tóm tắt ngắn gọn về DataFrame: số hàng, số cột, tên và kiểu dữ liệu của mỗi cột, số lượng giá trị không phải null trên mỗi cột, và mức sử dụng bộ nhớ. Đây thường là phương thức đầu tiên được gọi sau khi tải dữ liệu để xác minh kiểu và phát hiện giá trị bị thiếu.

### #232. Phương thức df.describe() trả về cái gì?
**Mức độ:** `Junior`

Phương thức df.describe() tạo thống kê mô tả cho các cột số: count (giá trị không phải null), mean, std (độ lệch chuẩn), min, các phần tư (25%, 50%, 75%), và max. Để bao gồm các cột không phải số, hãy truyền include='all' hoặc include='object'. Đây là công cụ thiết yếu để hiểu phân phối dữ liệu.

### #233. Làm thế nào để truy cập danh sách tên cột của một DataFrame?
**Mức độ:** `Junior`

Thuộc tính df.columns trả về một đối tượng Index chứa tất cả tên cột của DataFrame. Có thể chuyển đổi thành list với df.columns.tolist(). Thuộc tính này hữu ích để kiểm tra tên cột sau khi tải, đổi tên hoặc lặp qua chúng. Cũng có thể được sử dụng để sắp xếp lại các cột bằng cách gán một list mới.

### #234. Sự khác biệt giữa df.loc[] và df.iloc[] là gì?
**Mức độ:** `Junior`

df.loc[] chọn dữ liệu theo nhãn (tên index và tên cột), trong khi df.iloc[] chọn theo vị trí số nguyên (số hàng và số cột). Ví dụ, df.loc[0, 'name'] truy cập hàng có index 0 và cột 'name', trong khi df.iloc[0, 1] truy cập hàng đầu tiên và cột thứ hai theo vị trí. Sự phân biệt này cơ bản để tránh lỗi lập chỉ mục.

### #235. Làm thế nào để chọn một cột từ DataFrame và nhận được một Series?
**Mức độ:** `Junior`

Cú pháp df['column_name'] trả về cột dưới dạng Series. Ký hiệu dấu chấm df.column_name cũng hoạt động nhưng không được khuyến khích khi tên chứa khoảng trắng hoặc ký tự đặc biệt, hoặc khi nó xung đột với phương thức của DataFrame. Để chọn nhiều cột và nhận DataFrame, hãy sử dụng df[['col1', 'col2']] với dấu ngoặc kép.

### #236. Làm thế nào để lọc các hàng của DataFrame nơi cột 'age' lớn hơn 30?
**Mức độ:** `Junior`

Lọc boolean được thực hiện với df[df['age'] > 30]. Biểu thức df['age'] > 30 tạo một Series boolean (True/False cho mỗi hàng), sau đó được sử dụng làm mặt nạ để chọn các hàng phù hợp. Nhiều điều kiện có thể được kết hợp với các toán tử & (AND) và | (OR), bao mỗi điều kiện trong dấu ngoặc.

### #237. Làm thế nào để kết hợp nhiều điều kiện lọc trong Pandas DataFrame?
**Mức độ:** `Junior`

Để kết hợp các điều kiện, hãy sử dụng các toán tử & (AND logic) và | (OR logic), bao mỗi điều kiện trong dấu ngoặc. Ví dụ: df[(df['age'] > 30) & (df['city'] == 'Paris')]. Các toán tử and/or của Python không hoạt động vì chúng không thể xử lý các phép toán element-wise trên Series. Dấu ngoặc là bắt buộc do thứ tự ưu tiên của toán tử.

### #238. Thuộc tính nào hiển thị kiểu dữ liệu của mỗi cột trong DataFrame?
**Mức độ:** `Junior`

Thuộc tính df.dtypes trả về một Series chứa kiểu dữ liệu của mỗi cột (int64, float64, object, bool, datetime64, v.v.). Kiểu 'object' thường tương ứng với chuỗi. Biết các kiểu là điều cần thiết trước bất kỳ phân tích nào, vì các cột số được nhập dưới dạng 'object' yêu cầu chuyển đổi với astype() hoặc pd.to_numeric().

### #239. Làm thế nào để chọn các hàng 10 đến 19 (bao gồm) từ DataFrame theo vị trí?
**Mức độ:** `Junior`

Với df.iloc[10:20], các hàng từ vị trí 10 đến 19 bao gồm được chọn. iloc sử dụng slicing Python chuẩn nơi giới hạn kết thúc bị loại trừ, do đó sử dụng 20 để bao gồm vị trí 19. Cẩn thận đừng nhầm với loc[] bao gồm cả hai giới hạn khi sử dụng nhãn. Sự phân biệt này là nguồn gốc của các lỗi thường gặp.

### #240. Phương thức nào kiểm tra số lượng giá trị bị thiếu trên mỗi cột?
**Mức độ:** `Junior`

Sự kết hợp df.isnull().sum() trả về số lượng giá trị bị thiếu (NaN) trên mỗi cột. isnull() tạo một DataFrame boolean (True cho mỗi giá trị bị thiếu), và sum() cộng các giá trị True (đếm là 1) trên mỗi cột. Bí danh isna() tạo ra cùng kết quả. Đối với phần trăm giá trị bị thiếu, chia cho len(df) và nhân với 100.

### #241. Làm thế nào để chuyển đổi kiểu của cột từ 'object' sang 'int64' trong Pandas?
**Mức độ:** `Junior`

Phương thức astype() chuyển đổi kiểu của cột: df['col'] = df['col'].astype('int64'). Nếu cột chứa các giá trị không thể chuyển đổi (văn bản, NaN), một lỗi sẽ được phát sinh. Trong trường hợp đó, sử dụng pd.to_numeric(df['col'], errors='coerce') chuyển đổi các giá trị không hợp lệ thành NaN. Nên làm sạch dữ liệu trước khi chuyển đổi.

### #242. Sự khác biệt giữa df.loc[] với nhãn và df.iloc[] với slicing cho các giới hạn là gì?
**Mức độ:** `Junior`

Với loc[], slicing theo nhãn bao gồm cả hai giới hạn: df.loc[2:5] trả về các hàng có index 2, 3, 4 và 5. Với iloc[], slicing theo quy ước Python chuẩn: df.iloc[2:5] trả về các vị trí 2, 3 và 4 (giới hạn 5 bị loại trừ). Sự khác biệt này là một trong những nguồn gốc lỗi phổ biến nhất đối với người mới bắt đầu với Pandas.

### #243. Làm thế nào để chọn nhiều cột cụ thể từ một DataFrame?
**Mức độ:** `Junior`

Để chọn nhiều cột, hãy sử dụng cú pháp df[['col1', 'col2', 'col3']] với dấu ngoặc kép. Dấu ngoặc bên ngoài tương ứng với toán tử lựa chọn DataFrame, dấu ngoặc bên trong định nghĩa một list tên cột. Kết quả là một DataFrame mới chỉ chứa các cột được chỉ định, theo thứ tự đã cho.

### #244. Phương thức nào đếm số lần xuất hiện của mỗi giá trị duy nhất trong một Series?
**Mức độ:** `Junior`

Phương thức value_counts() trả về một Series với các giá trị duy nhất làm index và tần suất của chúng làm giá trị, được sắp xếp theo thứ tự giảm dần. Ví dụ, df['country'].value_counts() cho biết số lần xuất hiện của mỗi quốc gia. Tham số normalize=True trả về tỷ lệ thay vì số đếm tuyệt đối. Phương thức này cần thiết cho phân tích thăm dò các biến phân loại.

### #245. Làm thế nào để đặt lại index của DataFrame sau khi lọc để có được index tuần tự?
**Mức độ:** `Junior`

Phương thức df.reset_index(drop=True) đặt lại index bằng cách tạo một index tuần tự mới (0, 1, 2...). Tham số drop=True loại bỏ index cũ thay vì chuyển đổi nó thành cột. Không có drop=True, index cũ được thêm làm cột mới. Phương thức này thường được sử dụng sau khi lọc hoặc sắp xếp, vì các thao tác này giữ lại các index không tuần tự ban đầu.
