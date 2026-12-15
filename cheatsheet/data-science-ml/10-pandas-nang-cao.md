# 10. Pandas nâng cao

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#186** (`Mid-level`) — Phương thức nào cho phép áp dụng nhiều hàm tổng hợp khác nhau cho một cột duy nhất với groupby?
- **#187** (`Mid-level`) — Làm thế nào để đặt tên rõ ràng cho các cột kết quả trong quá trình tổng hợp groupby sử dụng cú pháp named aggregation?
- **#188** (`Mid-level`) — Sự khác biệt chính giữa transform() và apply() trong ngữ cảnh groupby là gì?
- **#189** (`Mid-level`) — Làm thế nào để lọc các nhóm trong groupby để chỉ giữ những nhóm thỏa mãn điều kiện (ví dụ: nhóm có hơn 10 phần tử)?
- **#190** (`Mid-level`) — Sự khác biệt giữa pd.merge() với how='left' và how='inner' là gì?
- **#191** (`Mid-level`) — Sự khác biệt chính giữa pd.concat() và pd.merge() là gì?
- **#192** (`Mid-level`) — Làm thế nào để nối hai DataFrame trên các chỉ mục thay vì trên các cột với merge()?
- **#193** (`Mid-level`) — Tham số nào của pd.concat() xử lý các cột không có trong tất cả các DataFrame?
- **#194** (`Mid-level`) — Phương thức nào chuyển đổi DataFrame từ định dạng dài sang định dạng rộng (bảng chéo)?
- **#195** (`Mid-level`) — Phương thức nào chuyển đổi DataFrame từ định dạng rộng sang định dạng dài (đảo ngược của pivot)?
- **#196** (`Mid-level`) — Tham số nào của pivot_table() cho phép thêm tổng phụ cho các hàng và cột?
- **#197** (`Mid-level`) — Sử dụng phương thức nào để đếm các lần xuất hiện chéo của hai cột phân loại?
- **#198** (`Mid-level`) — Làm thế nào để chuyển đổi một cột chuỗi sang kiểu datetime trong Pandas?
- **#199** (`Mid-level`) — Phương thức nào cho phép lấy mẫu lại chuỗi thời gian ở tần số khác (ví dụ: từ hàng ngày sang hàng tháng)?
- **#200** (`Mid-level`) — Làm thế nào để tính trung bình động (rolling mean) trên cửa sổ 7 ngày trong Pandas?
- **#201** (`Mid-level`) — Phương thức nào dịch chuyển các giá trị của chuỗi thời gian để tạo biến lag (giá trị quá khứ)?
- **#202** (`Mid-level`) — Làm thế nào để áp dụng một hàm tùy chỉnh cho mỗi hàng của DataFrame với apply()?
- **#203** (`Mid-level`) — Sự khác biệt giữa map(), apply() và applymap() trong Pandas là gì?
- **#204** (`Mid-level`) — Làm thế nào để truyền các đối số bổ sung cho một hàm được sử dụng với apply()?
- **#205** (`Mid-level`) — Làm thế nào để sử dụng một hàm lambda với agg() để tạo một phép tổng hợp tùy chỉnh trong groupby?
- **#206** (`Mid-level`) — Làm thế nào để tạo một DataFrame với MultiIndex (chỉ mục phân cấp) trên nhiều cột?
- **#207** (`Mid-level`) — Phương thức nào cho phép chọn tất cả các hàng khớp với một giá trị cụ thể trên một cấp của MultiIndex?
- **#208** (`Mid-level`) — Kỹ thuật nào tối ưu hóa việc sử dụng bộ nhớ của DataFrame chứa các cột có ít giá trị duy nhất?
- **#209** (`Mid-level`) — Cách tiếp cận nào nên được ưu tiên để cải thiện hiệu năng khi xử lý các DataFrame lớn với các phép toán theo từng phần tử?

---

## Câu hỏi & Câu trả lời nhanh

### #186. Phương thức nào cho phép áp dụng nhiều hàm tổng hợp khác nhau cho một cột duy nhất với groupby?
**Mức độ:** `Mid-level`

Phương thức agg() (hoặc aggregate()) cho phép áp dụng nhiều hàm tổng hợp cho cùng các cột. Bạn có thể truyền một danh sách các hàm như ['sum', 'mean', 'count'] hoặc một dictionary để chỉ định các hàm khác nhau cho từng cột. Sự linh hoạt này rất cần thiết để tạo các báo cáo thống kê toàn diện trong một thao tác duy nhất.

### #187. Làm thế nào để đặt tên rõ ràng cho các cột kết quả trong quá trình tổng hợp groupby sử dụng cú pháp named aggregation?
**Mức độ:** `Mid-level`

Cú pháp named aggregation sử dụng agg() với các tuple được đặt tên thông qua keyword argument. Ví dụ: df.groupby('category').agg(total_sales=('sales', 'sum'), avg_price=('price', 'mean')). Cách tiếp cận này tạo ra tên cột rõ ràng và dễ đọc, tránh MultiIndex trong các cột có thể làm phức tạp việc xử lý tiếp theo.

### #188. Sự khác biệt chính giữa transform() và apply() trong ngữ cảnh groupby là gì?
**Mức độ:** `Mid-level`

transform() trả về kết quả có cùng kích thước với đầu vào, được căn chỉnh theo chỉ mục gốc, lý tưởng để thêm thống kê nhóm vào từng hàng (ví dụ: trung bình nhóm). apply() linh hoạt hơn và có thể trả về kết quả có kích thước khác, nhưng thường chậm hơn. Sử dụng transform() cho các thao tác như chuẩn hóa nhóm hoặc tính toán z-score.

### #189. Làm thế nào để lọc các nhóm trong groupby để chỉ giữ những nhóm thỏa mãn điều kiện (ví dụ: nhóm có hơn 10 phần tử)?
**Mức độ:** `Mid-level`

Phương thức filter() của groupby cho phép lọc toàn bộ nhóm dựa trên điều kiện. Nó nhận một hàm nhận mỗi nhóm dưới dạng DataFrame và trả về True/False. Ví dụ: df.groupby('category').filter(lambda x: len(x) > 10) chỉ giữ các danh mục có hơn 10 hàng. Không giống bộ lọc thông thường, tất cả các phần tử của nhóm được giữ lại hoặc loại trừ cùng nhau.

### #190. Sự khác biệt giữa pd.merge() với how='left' và how='inner' là gì?
**Mức độ:** `Mid-level`

Merge 'left' giữ tất cả các hàng từ DataFrame bên trái, điền NaN khi không có khớp ở bên phải. Merge 'inner' chỉ giữ các hàng có khớp trong cả hai DataFrame. Lựa chọn phụ thuộc vào nhu cầu: 'left' để giữ tất cả dữ liệu nguồn, 'inner' để chỉ giữ dữ liệu hoàn chỉnh có ở cả hai bên.

### #191. Sự khác biệt chính giữa pd.concat() và pd.merge() là gì?
**Mức độ:** `Mid-level`

pd.concat() xếp chồng các DataFrame theo chiều dọc (axis=0) hoặc chiều ngang (axis=1) mà không có logic khớp dựa trên khóa. pd.merge() kết hợp các DataFrame dựa trên các cột chung (khóa join), tương tự như SQL JOIN. Sử dụng concat() để kết hợp dữ liệu cùng cấu trúc, merge() để nối dữ liệu liên quan bằng một khóa chung.

### #192. Làm thế nào để nối hai DataFrame trên các chỉ mục thay vì trên các cột với merge()?
**Mức độ:** `Mid-level`

Để nối trên các chỉ mục, sử dụng các tham số left_index=True và/hoặc right_index=True trong merge(). Bạn cũng có thể kết hợp với left_on hoặc right_on để nối một chỉ mục với một cột. Cách khác, phương thức join() được thiết kế cho các phép nối chỉ mục và cung cấp cú pháp ngắn gọn hơn: df1.join(df2) nối trên các chỉ mục theo mặc định.

### #193. Tham số nào của pd.concat() xử lý các cột không có trong tất cả các DataFrame?
**Mức độ:** `Mid-level`

Tham số join kiểm soát cách xử lý các cột không chung. join='outer' (mặc định) giữ tất cả các cột và điền NaN cho các giá trị thiếu. join='inner' chỉ giữ các cột có trong tất cả các DataFrame. Hành vi này tương tự như các loại join SQL và cho phép kiểm soát cấu trúc của kết quả cuối cùng.

### #194. Phương thức nào chuyển đổi DataFrame từ định dạng dài sang định dạng rộng (bảng chéo)?
**Mức độ:** `Mid-level`

pivot() và pivot_table() chuyển đổi dữ liệu từ định dạng dài (một hàng cho mỗi quan sát) sang định dạng rộng (giá trị trải ra thành các cột). pivot() đơn giản nhưng không xử lý các bản sao. pivot_table() mạnh hơn: nó chấp nhận các hàm tổng hợp để xử lý các giá trị trùng lặp và có thể tính các tổng phụ với margins=True.

### #195. Phương thức nào chuyển đổi DataFrame từ định dạng rộng sang định dạng dài (đảo ngược của pivot)?
**Mức độ:** `Mid-level`

melt() (hoặc pd.melt()) chuyển đổi DataFrame rộng thành định dạng dài bằng cách gom nhiều cột thành hai cột: một cho tên biến và một cho giá trị. Tham số id_vars chỉ định các cột cần giữ làm định danh, value_vars các cột cần chuyển đổi. Thao tác này rất cần thiết để chuẩn bị dữ liệu cho trực quan hóa hoặc phân tích thống kê.

### #196. Tham số nào của pivot_table() cho phép thêm tổng phụ cho các hàng và cột?
**Mức độ:** `Mid-level`

Tham số margins=True thêm một hàng và cột 'All' chứa tổng hoặc tổng hợp cho mỗi hàng và cột. margins_name cho phép tùy chỉnh tên của các tổng này (mặc định 'All'). Tính năng này rất hữu ích để tạo báo cáo với tổng tóm tắt mà không cần tính toán bổ sung.

### #197. Sử dụng phương thức nào để đếm các lần xuất hiện chéo của hai cột phân loại?
**Mức độ:** `Mid-level`

pd.crosstab() tạo bảng tương quan đếm các lần xuất hiện chéo của hai hoặc nhiều cột phân loại. Nó tương đương với pivot_table với aggfunc='count'. crosstab() cung cấp các tùy chọn bổ sung như normalize để có tỷ lệ ('index', 'columns', 'all') và margins cho các tổng. Lý tưởng cho phân tích khám phá các biến phân loại.

### #198. Làm thế nào để chuyển đổi một cột chuỗi sang kiểu datetime trong Pandas?
**Mức độ:** `Mid-level`

pd.to_datetime() chuyển đổi chuỗi, số hoặc các định dạng khác sang kiểu datetime64. Tham số format cho phép chỉ định định dạng chính xác (ví dụ: '%Y-%m-%d') để chuyển đổi nhanh hơn và chính xác hơn. errors='coerce' chuyển đổi các giá trị không hợp lệ thành NaT (Not a Time). infer_datetime_format=True có thể tăng tốc parsing bằng cách tự động phát hiện định dạng.

### #199. Phương thức nào cho phép lấy mẫu lại chuỗi thời gian ở tần số khác (ví dụ: từ hàng ngày sang hàng tháng)?
**Mức độ:** `Mid-level`

resample() cho phép thay đổi tần số lấy mẫu của chuỗi thời gian. Nó hoạt động như một groupby thời gian. Đối với downsampling (hàng ngày sang hàng tháng), sử dụng tổng hợp: df.resample('M').mean(). Đối với upsampling (hàng tháng sang hàng ngày), sử dụng interpolate() hoặc ffill()/bfill() để điền các giá trị mới. Chỉ mục phải thuộc kiểu DatetimeIndex.

### #200. Làm thế nào để tính trung bình động (rolling mean) trên cửa sổ 7 ngày trong Pandas?
**Mức độ:** `Mid-level`

Phương thức rolling() tạo một cửa sổ trượt để áp dụng các tính toán. df['col'].rolling(window=7).mean() tính trung bình của 7 giá trị cuối cho mỗi điểm. Đối với chuỗi thời gian, sử dụng rolling('7D') với cửa sổ dựa trên thời gian. min_periods kiểm soát số lượng giá trị tối thiểu cần thiết, center=True căn giữa cửa sổ thay vì nhìn lại.

### #201. Phương thức nào dịch chuyển các giá trị của chuỗi thời gian để tạo biến lag (giá trị quá khứ)?
**Mức độ:** `Mid-level`

shift() di chuyển các giá trị theo số kỳ được chỉ định. shift(1) di chuyển các giá trị xuống một kỳ (lag), shift(-1) lên (lead). Điều này rất cần thiết để tạo các tính năng chuỗi thời gian như biến động từ kỳ trước: df['variation'] = df['value'] - df['value'].shift(1). Tham số freq cho phép dịch chuyển dựa trên thời gian.

### #202. Làm thế nào để áp dụng một hàm tùy chỉnh cho mỗi hàng của DataFrame với apply()?
**Mức độ:** `Mid-level`

Theo mặc định, apply() hoạt động trên các cột (axis=0). Để áp dụng một hàm cho mỗi hàng, sử dụng axis=1: df.apply(func, axis=1). Hàm nhận một Series đại diện cho mỗi hàng và có thể truy cập các giá trị bằng tên cột. Để có hiệu suất tốt hơn trên các tập dữ liệu lớn, hãy xem xét các phép toán vector hóa hoặc các phương thức gốc của Pandas thay vì apply().

### #203. Sự khác biệt giữa map(), apply() và applymap() trong Pandas là gì?
**Mức độ:** `Mid-level`

map() chỉ dành cho Series và biến đổi từng phần tử riêng lẻ (hoặc qua một dictionary mapping). apply() hoạt động trên Series và DataFrame, hoạt động trên toàn bộ hàng hoặc cột. applymap() (được thay thế bằng map() trong Pandas 2.1+) áp dụng một hàm theo từng phần tử trên toàn bộ DataFrame. Ưu tiên các phép toán vector hóa để có hiệu năng.

### #204. Làm thế nào để truyền các đối số bổ sung cho một hàm được sử dụng với apply()?
**Mức độ:** `Mid-level`

Các đối số bổ sung có thể được truyền trực tiếp vào apply() sau hàm: df.apply(func, args=(arg1,), kwarg1=value). Cách khác, sử dụng hàm lambda để bắt các đối số: df.apply(lambda x: func(x, arg1, kwarg1=value)). Cách tiếp cận đầu tiên dễ đọc hơn, cách thứ hai cung cấp tính linh hoạt hơn cho các trường hợp phức tạp.

### #205. Làm thế nào để sử dụng một hàm lambda với agg() để tạo một phép tổng hợp tùy chỉnh trong groupby?
**Mức độ:** `Mid-level`

Bạn có thể truyền một hàm lambda trực tiếp vào agg(): df.groupby('cat').agg(lambda x: x.max() - x.min()). Để đặt tên kết quả với named aggregation, sử dụng một tuple: agg(range=('col', lambda x: x.max() - x.min())). Lambda cho phép các tính toán tùy chỉnh nhưng kém hiệu năng hơn các hàm vector hóa gốc như 'sum' hoặc 'mean'.

### #206. Làm thế nào để tạo một DataFrame với MultiIndex (chỉ mục phân cấp) trên nhiều cột?
**Mức độ:** `Mid-level`

set_index() với một danh sách các cột tạo ra MultiIndex: df.set_index(['level1', 'level2']). Bạn cũng có thể sử dụng pd.MultiIndex.from_tuples() hoặc from_arrays() để xây dựng chỉ mục một cách rõ ràng. MultiIndex cho phép các lựa chọn phân cấp với loc, các thao tác cross-section với xs(), và tạo điều kiện làm việc với dữ liệu đa chiều ở định dạng bảng.

### #207. Phương thức nào cho phép chọn tất cả các hàng khớp với một giá trị cụ thể trên một cấp của MultiIndex?
**Mức độ:** `Mid-level`

Phương thức xs() (cross-section) cho phép chọn trên một cấp cụ thể của MultiIndex: df.xs('value', level='level_name'). Bạn cũng có thể sử dụng loc với tuple: df.loc[('val1', 'val2'), :] cho các lựa chọn chính xác. Để chọn tất cả các cấp ngoại trừ một cấp, sử dụng slice(None): df.loc[(slice(None), 'val'), :]. xs() dễ đọc hơn cho các lựa chọn đơn giản.

### #208. Kỹ thuật nào tối ưu hóa việc sử dụng bộ nhớ của DataFrame chứa các cột có ít giá trị duy nhất?
**Mức độ:** `Mid-level`

Chuyển đổi các cột kiểu object (chuỗi) sang kiểu 'category' với astype('category') giảm đáng kể bộ nhớ cho các cột có ít giá trị duy nhất. Các category lưu trữ mỗi giá trị duy nhất chỉ một lần và sử dụng số nguyên làm tham chiếu. Tối ưu hóa này có thể giảm bộ nhớ tới 90% và tăng tốc một số thao tác groupby. Sử dụng df.memory_usage(deep=True) để đo lường tác động.

### #209. Cách tiếp cận nào nên được ưu tiên để cải thiện hiệu năng khi xử lý các DataFrame lớn với các phép toán theo từng phần tử?
**Mức độ:** `Mid-level`

Các phép toán vector hóa NumPy/Pandas nhanh hơn nhiều so với apply() hoặc vòng lặp Python vì chúng được triển khai bằng C tối ưu hóa. Ví dụ, df['a'] + df['b'] nhanh hơn nhiều so với df.apply(lambda x: x['a'] + x['b'], axis=1). Đối với điều kiện, sử dụng np.where() hoặc np.select(). Tránh iterrows() vì rất chậm. Đối với các trường hợp cực đoan, hãy xem xét numba hoặc Cython.
