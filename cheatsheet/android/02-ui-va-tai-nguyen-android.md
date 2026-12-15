# 02. UI và Tài nguyên Android

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 30 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#25** (`Junior`) — Sự khác biệt giữa View và ViewGroup là gì?
- **#26** (`Junior`) — LayoutInflater là gì?
- **#27** (`Junior`) — Layout nào sắp xếp các View theo hàng ngang hoặc dọc?
- **#28** (`Junior`) — Layout nào cho phép định vị các View tương đối với nhau?
- **#29** (`Junior`) — Layout nào được Google khuyến nghị cho các giao diện phức tạp?
- **#30** (`Junior`) — FrameLayout được sử dụng để làm gì?
- **#31** (`Junior`) — Sự khác biệt giữa dp và sp trong Android là gì?
- **#32** (`Junior`) — Adapter trong Android là gì?
- **#33** (`Junior`) — Sự khác biệt giữa ListView và RecyclerView là gì?
- **#34** (`Junior`) — Pattern ViewHolder trong RecyclerView là gì?
- **#35** (`Junior`) — Thư mục res/ trong Android dùng để làm gì?
- **#36** (`Junior`) — File strings.xml là gì?
- **#37** (`Junior`) — Làm thế nào để truy cập tài nguyên string trong mã Kotlin?
- **#38** (`Junior`) — Qualifier tài nguyên là gì?
- **#39** (`Junior`) — Cấu trúc đúng để hỗ trợ tiếng Pháp và tiếng Anh là gì?
- **#40** (`Junior`) — Thư mục drawable/ chứa gì?
- **#41** (`Junior`) — Vector Drawable là gì?
- **#42** (`Junior`) — Hình ảnh 9-patch là gì?
- **#43** (`Junior`) — Màu sắc ứng dụng được định nghĩa ở đâu?
- **#44** (`Junior`) — Kích thước có thể tái sử dụng (margin, size) được định nghĩa ở đâu?
- **#45** (`Junior`) — Style trong Android là gì?
- **#46** (`Junior`) — Sự khác biệt giữa Style và Theme là gì?
- **#47** (`Junior`) — Làm thế nào để tạo một RecyclerView cơ bản?
- **#48** (`Junior`) — Ba phương thức thiết yếu cần triển khai trong RecyclerView.Adapter là gì?
- **#49** (`Junior`) — Sử dụng LayoutManager nào cho danh sách dọc?
- **#50** (`Junior`) — View nào hiển thị văn bản trong Android?
- **#51** (`Junior`) — View nào cho phép người dùng nhập văn bản?
- **#52** (`Junior`) — View nào hiển thị hình ảnh trong Android?
- **#53** (`Junior`) — hdpi, xhdpi, xxhdpi trong thư mục drawable có nghĩa là gì?
- **#54** (`Junior`) — Làm thế nào để layout responsive cho máy tính bảng và điện thoại?

---

## Câu hỏi & Câu trả lời nhanh

### #25. Sự khác biệt giữa View và ViewGroup là gì?
**Mức độ:** `Junior`

View là lớp cơ sở cho tất cả các thành phần UI (Button, TextView, ImageView, v.v.). ViewGroup là lớp con của View chứa các View khác (hoặc ViewGroup). ViewGroup là các container layout: LinearLayout, RelativeLayout, ConstraintLayout, FrameLayout, v.v.

### #26. LayoutInflater là gì?
**Mức độ:** `Junior`

LayoutInflater được sử dụng để chuyển đổi file layout XML thành các đối tượng View tương ứng. Nó cần thiết trong onCreate() với setContentView(), trong Adapter để tạo các mục danh sách và trong Fragment. Phương thức: LayoutInflater.from(context).inflate(R.layout.my_layout, parent, false).

### #27. Layout nào sắp xếp các View theo hàng ngang hoặc dọc?
**Mức độ:** `Junior`

LinearLayout sắp xếp các phần tử con thành một hàng duy nhất (ngang với android:orientation='horizontal' hoặc dọc với 'vertical'). Đây là layout đơn giản nhất. Bạn có thể kiểm soát phân bổ bằng layout_weight để phân phối không gian khả dụng.

### #28. Layout nào cho phép định vị các View tương đối với nhau?
**Mức độ:** `Junior`

RelativeLayout cho phép định vị các View theo mối quan hệ với nhau (layout_toRightOf, layout_below, v.v.) hoặc tương đối với parent (layout_alignParentTop, layout_centerInParent, v.v.). Hiệu suất kém hơn ConstraintLayout cho các layout phức tạp.

### #29. Layout nào được Google khuyến nghị cho các giao diện phức tạp?
**Mức độ:** `Junior`

ConstraintLayout là layout được khuyến nghị vì cho phép tạo các layout phức tạp và responsive với cấu trúc phẳng (ít cấp lồng nhau hơn). Hiệu suất tốt hơn RelativeLayout và cho phép tạo giao diện thích ứng với các ràng buộc linh hoạt.

### #30. FrameLayout được sử dụng để làm gì?
**Mức độ:** `Junior`

FrameLayout là layout đơn giản nhất. Nó xếp chồng các phần tử con lên nhau. Thường được sử dụng để hiển thị một phần tử con tại một thời điểm (như container Fragment) hoặc để chồng các View (ví dụ: hình ảnh có overlay).

### #31. Sự khác biệt giữa dp và sp trong Android là gì?
**Mức độ:** `Junior`

dp (density-independent pixels) được sử dụng cho kích thước View (kích cỡ, margin, padding). sp (scale-independent pixels) được sử dụng riêng cho kích thước văn bản vì nó tính đến cài đặt khả năng tiếp cận của người dùng về cỡ chữ.

### #32. Adapter trong Android là gì?
**Mức độ:** `Junior`

Adapter kết nối nguồn dữ liệu (danh sách, mảng, cơ sở dữ liệu) với AdapterView (ListView, RecyclerView, Spinner). Nó tạo View cho mỗi mục dữ liệu bằng một layout cụ thể. Ví dụ: ArrayAdapter, RecyclerView.Adapter.

### #33. Sự khác biệt giữa ListView và RecyclerView là gì?
**Mức độ:** `Junior`

RecyclerView hiện đại và linh hoạt hơn ListView. Nó bắt buộc sử dụng pattern ViewHolder (hiệu suất), hỗ trợ nhiều loại layout (Linear, Grid, Staggered), animation tích hợp và DiffUtil cho cập nhật hiệu quả. ListView đơn giản hơn nhưng kém hiệu suất và linh hoạt.

### #34. Pattern ViewHolder trong RecyclerView là gì?
**Mức độ:** `Junior`

Pattern ViewHolder lưu trữ tham chiếu đến các View của một item để tránh gọi findViewById() lặp lại. Nó cải thiện đáng kể hiệu suất cuộn. Trong RecyclerView, ViewHolder là bắt buộc và chứa tham chiếu đến các View của mỗi item trong danh sách.

### #35. Thư mục res/ trong Android dùng để làm gì?
**Mức độ:** `Junior`

Thư mục res/ chứa tất cả tài nguyên của ứng dụng: layout (layout/), hình ảnh (drawable/), chuỗi văn bản (values/strings.xml), màu sắc, kích thước, style, menu, animation, v.v. Android tự động quản lý các tài nguyên thay thế cho các cấu hình khác nhau (ngôn ngữ, mật độ màn hình, hướng).

### #36. File strings.xml là gì?
**Mức độ:** `Junior`

File strings.xml trong res/values/ chứa tất cả chuỗi văn bản của ứng dụng. Nó cho phép quốc tế hóa (i18n) bằng cách tạo các thư mục values-fr/, values-es/, v.v. với các file strings.xml đã dịch. Thực hành tốt nhất là không bao giờ hardcode văn bản trong mã.

### #37. Làm thế nào để truy cập tài nguyên string trong mã Kotlin?
**Mức độ:** `Junior`

Truy cập tài nguyên string bằng getString(R.string.string_name) trong Activity hoặc Fragment, hoặc context.getString(R.string.string_name) với Context. Hệ thống Android tự động tải phiên bản đã bản địa hóa dựa trên ngôn ngữ thiết bị.

### #38. Qualifier tài nguyên là gì?
**Mức độ:** `Junior`

Qualifier là hậu tố được thêm vào tên thư mục tài nguyên để nhắm đến các cấu hình cụ thể. Ví dụ: values-fr (tiếng Pháp), drawable-hdpi (mật độ cao), layout-land (ngang), layout-sw600dp (máy tính bảng). Android tự động chọn tài nguyên phù hợp nhất dựa trên cấu hình thiết bị khi chạy. Thứ tự qualifier quan trọng: <type>-<config1>-<config2> (ví dụ: drawable-fr-hdpi). Nếu không có tài nguyên qualifier nào khớp, Android sử dụng tài nguyên mặc định (không có qualifier).

### #39. Cấu trúc đúng để hỗ trợ tiếng Pháp và tiếng Anh là gì?
**Mức độ:** `Junior`

Để hỗ trợ nhiều ngôn ngữ, tạo: res/values/strings.xml (ngôn ngữ mặc định, thường là tiếng Anh) và res/values-fr/strings.xml (tiếng Pháp). Android tự động tải file đúng dựa trên ngôn ngữ hệ thống. Bạn có thể thêm ngôn ngữ khác với values-es/, values-de/, v.v.

### #40. Thư mục drawable/ chứa gì?
**Mức độ:** `Junior`

Thư mục drawable/ chứa các tài nguyên đồ họa: hình ảnh (PNG, JPG, WebP), file XML shape, Vector Drawable, selector drawable, v.v. Bạn có thể có drawable-hdpi, drawable-xhdpi, v.v. cho các mật độ màn hình khác nhau.

### #41. Vector Drawable là gì?
**Mức độ:** `Junior`

Vector Drawable là hình ảnh vector được định nghĩa bằng XML dựa trên định dạng SVG. Ưu điểm: co giãn theo mọi kích thước mà không mất chất lượng, file nhỏ hơn PNG, không cần nhiều phiên bản cho các mật độ khác nhau. Hoàn hảo cho icon và hình dạng đơn giản.

### #42. Hình ảnh 9-patch là gì?
**Mức độ:** `Junior`

Hình ảnh 9-patch (.9.png) là hình ảnh PNG có viền co giãn được. Các đường đen 1px ở cạnh định nghĩa vùng co giãn và nội dung. Được sử dụng để tạo nút và background thích ứng với các kích thước văn bản khác nhau mà vẫn giữ nguyên các góc.

### #43. Màu sắc ứng dụng được định nghĩa ở đâu?
**Mức độ:** `Junior`

Màu sắc được định nghĩa trong res/values/colors.xml với <color name='color_name'>#RRGGBB</color> hoặc #AARRGGBB với alpha. Truy cập bằng R.color.color_name trong mã hoặc @color/color_name trong XML. Thực hành tốt: định nghĩa màu ngữ nghĩa (colorPrimary, colorAccent, v.v.).

### #44. Kích thước có thể tái sử dụng (margin, size) được định nghĩa ở đâu?
**Mức độ:** `Junior`

Kích thước được định nghĩa trong res/values/dimens.xml với <dimen name='dimension_name'>16dp</dimen>. Truy cập bằng @dimen/dimension_name trong XML hoặc resources.getDimension(R.dimen.dimension_name) trong mã. Cho phép tập trung hóa giá trị và duy trì tính nhất quán.

### #45. Style trong Android là gì?
**Mức độ:** `Junior`

Style là tập hợp các thuộc tính định dạng (màu, kích thước, font, margin, v.v.) có thể tái sử dụng cho nhiều View. Được định nghĩa trong res/values/styles.xml, cho phép tập trung hóa giao diện và duy trì tính nhất quán. Áp dụng với style='@style/MyStyle' trên View. Style có thể kế thừa từ style khác với parent='@style/ParentStyle' để tránh trùng lặp. Ví dụ thực tế: tạo style cho tất cả nút chính trong ứng dụng.

### #46. Sự khác biệt giữa Style và Theme là gì?
**Mức độ:** `Junior`

Style được áp dụng cho một View riêng lẻ với thuộc tính style. Theme được áp dụng cho toàn bộ Activity hoặc ứng dụng trong Manifest với android:theme. Theme định nghĩa giao diện tổng thể (màu chính, màu nhấn, v.v.) trong khi Style nhắm đến các View cụ thể.

### #47. Làm thế nào để tạo một RecyclerView cơ bản?
**Mức độ:** `Junior`

Để tạo RecyclerView: 1) Thêm RecyclerView vào layout, 2) Tạo layout cho các item, 3) Tạo ViewHolder kế thừa RecyclerView.ViewHolder, 4) Tạo Adapter kế thừa RecyclerView.Adapter<ViewHolder>, 5) Triển khai onCreateViewHolder, onBindViewHolder và getItemCount, 6) Đặt LayoutManager (LinearLayoutManager, GridLayoutManager).

### #48. Ba phương thức thiết yếu cần triển khai trong RecyclerView.Adapter là gì?
**Mức độ:** `Junior`

Ba phương thức bắt buộc là: onCreateViewHolder() (tạo và trả về ViewHolder với layout đã inflate), onBindViewHolder() (gắn dữ liệu tại vị trí cho trước vào ViewHolder) và getItemCount() (trả về tổng số item trong danh sách).

### #49. Sử dụng LayoutManager nào cho danh sách dọc?
**Mức độ:** `Junior`

LinearLayoutManager với hướng dọc (mặc định): recyclerView.layoutManager = LinearLayoutManager(context). Cho danh sách ngang, dùng LinearLayoutManager(context, LinearLayoutManager.HORIZONTAL, false).

### #50. View nào hiển thị văn bản trong Android?
**Mức độ:** `Junior`

TextView là View cơ bản để hiển thị văn bản. Hỗ trợ các style khác nhau (in đậm, in nghiêng), kích thước, màu sắc, và có thể cấu hình qua XML hoặc mã. Cho văn bản chỉnh sửa được, dùng EditText kế thừa từ TextView.

### #51. View nào cho phép người dùng nhập văn bản?
**Mức độ:** `Junior`

EditText cho phep nhap van ban. No ke thua tu TextView va them kha nang chinh sua. Ban co the cau hinh loai ban phim (inputType: text, number, email, password, v.v.), goi y, xac thuc, v.v.

### #52. View nào hiển thị hình ảnh trong Android?
**Mức độ:** `Junior`

ImageView hiển thị hình ảnh. Hỗ trợ các định dạng khác nhau (PNG, JPG, WebP, Vector Drawable) và chế độ co giãn (scaleType: fitXY, centerCrop, centerInside, v.v.). Tải hình ảnh bằng android:src hoặc setImageResource().

### #53. hdpi, xhdpi, xxhdpi trong thư mục drawable có nghĩa là gì?
**Mức độ:** `Junior`

Đây là các qualifier mật độ màn hình: mdpi (160dpi, cơ sở), hdpi (240dpi, 1.5x), xhdpi (320dpi, 2x), xxhdpi (480dpi, 3x), xxxhdpi (640dpi, 4x). Android tự động chọn hình ảnh phù hợp dựa trên mật độ thiết bị để tránh mờ hoặc lãng phí bộ nhớ.

### #54. Làm thế nào để layout responsive cho máy tính bảng và điện thoại?
**Mức độ:** `Junior`

Tạo layout thay thế với qualifier: res/layout/ (điện thoại), res/layout-sw600dp/ (máy tính bảng 7'), res/layout-sw720dp/ (máy tính bảng 10'). Sử dụng ConstraintLayout với guideline và barrier. Định nghĩa dimens.xml khác nhau cho mỗi cấu hình. Android chọn layout phù hợp dựa trên kích thước màn hình.
