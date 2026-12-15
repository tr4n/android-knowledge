# 08. Kiến thức cơ bản về Eloquent ORM

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#142** (`Junior`) — Eloquent sử dụng quy ước đặt tên nào theo mặc định để suy ra tên bảng từ tên model?
- **#143** (`Junior`) — Phương thức Eloquent nào cho phép tạo VÀ lưu một model mới trong một thao tác duy nhất?
- **#144** (`Junior`) — Điều gì xảy ra nếu cố gắng mass assignment một thuộc tính không có trong $fillable?
- **#145** (`Junior`) — Sự khác biệt giữa phương thức find() và findOrFail() trong Eloquent là gì?
- **#146** (`Junior`) — Eloquent xử lý tự động các cột created_at và updated_at như thế nào?
- **#147** (`Junior`) — Phương thức nào xóa vĩnh viễn một model sử dụng soft delete?
- **#148** (`Junior`) — Làm thế nào để lấy các bản ghi soft-deleted với Eloquent?
- **#149** (`Junior`) — Vai trò của một accessor trong Eloquent là gì?
- **#150** (`Junior`) — Vai trò của một mutator trong Eloquent là gì?
- **#151** (`Junior`) — Phương thức nào cập nhật một bản ghi hiện có trong Eloquent?
- **#152** (`Junior`) — Sự khác biệt giữa save() và update() trong Eloquent là gì?
- **#153** (`Junior`) — Làm thế nào để tạo nhiều bản ghi trong một truy vấn SQL duy nhất với Eloquent?
- **#154** (`Junior`) — Phương thức nào lấy bản ghi đầu tiên khớp với tiêu chí hoặc tạo mới nếu không có?
- **#155** (`Junior`) — Phương thức nào cập nhật một bản ghi hiện có hoặc tạo nó nếu không tồn tại?
- **#156** (`Junior`) — Làm thế nào để tăng hoặc giảm giá trị của một cột mà không có nguy cơ race condition?
- **#157** (`Junior`) — Làm thế nào để kiểm tra một model có tồn tại trong cơ sở dữ liệu mà không cần lấy nó?
- **#158** (`Junior`) — Thuộc tính nào cần định nghĩa trong model để chỉ định khóa chính nếu nó không phải 'id'?
- **#159** (`Junior`) — Làm thế nào để ngăn Eloquent tự động quản lý các timestamp created_at và updated_at?
- **#160** (`Junior`) — Phương thức nào thực thi lại một truy vấn và làm mới các thuộc tính của model từ cơ sở dữ liệu?
- **#161** (`Junior`) — Làm thế nào để chỉ lấy một số cột nhất định của model với Eloquent?
- **#162** (`Junior`) — Phương thức nào thực thi một raw query trong khi lấy các model Eloquent?
- **#163** (`Junior`) — Làm thế nào để tạm thời tắt soft delete cho một truy vấn cụ thể?

---

## Câu hỏi & Câu trả lời nhanh

### #142. Eloquent sử dụng quy ước đặt tên nào theo mặc định để suy ra tên bảng từ tên model?
**Mức độ:** `Junior`

Eloquent sử dụng dạng snake_case số nhiều của tên lớp để suy ra tên bảng. Ví dụ, model User tương ứng với bảng users, và BlogPost tương ứng với blog_posts. Quy ước này có thể được ghi đè bằng cách định nghĩa thuộc tính $table trong model.

### #143. Phương thức Eloquent nào cho phép tạo VÀ lưu một model mới trong một thao tác duy nhất?
**Mức độ:** `Junior`

Phương thức create() cho phép tạo và lưu một model trong một thao tác duy nhất bằng cách nhận một mảng các thuộc tính. Nó yêu cầu các thuộc tính được liệt kê trong thuộc tính $fillable hoặc $guarded được định nghĩa để bảo vệ khỏi mass assignment. Khác với new Model() rồi save(), create() kết hợp hai bước này.

### #144. Điều gì xảy ra nếu cố gắng mass assignment một thuộc tính không có trong $fillable?
**Mức độ:** `Junior`

Laravel ném ra một exception MassAssignmentException để bảo vệ khỏi các lỗ hổng mass assignment. Cơ chế bảo vệ này ngăn người dùng độc hại chèn các thuộc tính trái phép thông qua các request HTTP. Bạn phải thêm thuộc tính vào $fillable, dùng $guarded để chỉ bảo vệ một số thuộc tính nhất định, hoặc dùng forceFill() để bỏ qua cơ chế bảo vệ.

### #145. Sự khác biệt giữa phương thức find() và findOrFail() trong Eloquent là gì?
**Mức độ:** `Junior`

find() trả về null nếu không tìm thấy bản ghi, cho phép xử lý thủ công trường hợp này. findOrFail() ném ra một exception ModelNotFoundException, tự động tạo ra phản hồi HTTP 404 trong môi trường production. Hãy dùng findOrFail() trong các controller để tránh kiểm tra null thủ công và đảm bảo phản hồi 404 phù hợp.

### #146. Eloquent xử lý tự động các cột created_at và updated_at như thế nào?
**Mức độ:** `Junior`

Eloquent tự động điền created_at khi tạo và cập nhật updated_at mỗi lần chỉnh sửa nếu thuộc tính $timestamps là true. Tính năng này có thể bị tắt bằng cách định nghĩa public $timestamps = false trong model. Tên cột cũng có thể được tùy chỉnh thông qua các hằng số CREATED_AT và UPDATED_AT.

### #147. Phương thức nào xóa vĩnh viễn một model sử dụng soft delete?
**Mức độ:** `Junior`

Phương thức forceDelete() xóa vĩnh viễn một bản ghi khỏi cơ sở dữ liệu, ngay cả khi model sử dụng trait SoftDeletes. Soft delete thông thường qua delete() chỉ điền vào cột deleted_at mà không xóa bản ghi về mặt vật lý. forceDelete() hữu ích để xóa hoàn toàn dữ liệu nhạy cảm hoặc tuân thủ GDPR.

### #148. Làm thế nào để lấy các bản ghi soft-deleted với Eloquent?
**Mức độ:** `Junior`

Phương thức withTrashed() bao gồm các bản ghi soft-deleted trong kết quả truy vấn. Theo mặc định, Eloquent tự động loại trừ các bản ghi có deleted_at khác null. onlyTrashed() chỉ trả về các bản ghi đã xóa, trong khi withTrashed() trả về tất cả các bản ghi bao gồm cả những bản ghi đã xóa. Dùng restore() để kích hoạt lại một bản ghi soft-deleted.

### #149. Vai trò của một accessor trong Eloquent là gì?
**Mức độ:** `Junior`

Một accessor biến đổi giá trị của một thuộc tính khi được lấy từ cơ sở dữ liệu. Ví dụ, chuyển tên thành chữ hoa hoặc định dạng một ngày tháng. Các accessor sử dụng quy ước getNomAttributeAttribute() hoặc attribute Attribute kể từ Laravel 9. Chúng không thay đổi giá trị trong cơ sở dữ liệu, chỉ khi được truy cập qua instance của model.

### #150. Vai trò của một mutator trong Eloquent là gì?
**Mức độ:** `Junior`

Một mutator biến đổi giá trị của một thuộc tính trước khi lưu vào cơ sở dữ liệu. Ví dụ, băm một mật khẩu hoặc chuẩn hóa địa chỉ email thành chữ thường. Các mutator sử dụng quy ước setNomAttributeAttribute() hoặc attribute Attribute kể từ Laravel 9. Chúng đảm bảo dữ liệu luôn được định dạng chính xác trước khi lưu trữ.

### #151. Phương thức nào cập nhật một bản ghi hiện có trong Eloquent?
**Mức độ:** `Junior`

Phương thức update() cập nhật một bản ghi hiện có bằng cách nhận một mảng các thuộc tính và trả về một boolean cho biết thành công. Nó tuân theo các quy tắc mass assignment và tự động cập nhật updated_at. Khác với save(), update() nhận trực tiếp một mảng các thuộc tính mà không cần gán từng cái một.

### #152. Sự khác biệt giữa save() và update() trong Eloquent là gì?
**Mức độ:** `Junior`

save() lưu instance của model vào cơ sở dữ liệu sau khi sửa đổi thuộc tính thủ công, trong khi update() nhận trực tiếp một mảng các thuộc tính và lưu chúng. save() có thể được dùng để tạo hoặc cập nhật dựa trên sự tồn tại của ID, trong khi update() chuyên dùng để cập nhật các bản ghi hiện có. save() không kiểm tra mass assignment, còn update() thì có.

### #153. Làm thế nào để tạo nhiều bản ghi trong một truy vấn SQL duy nhất với Eloquent?
**Mức độ:** `Junior`

Phương thức insert() của Query Builder cho phép chèn nhiều bản ghi trong một truy vấn SQL duy nhất để tối ưu hiệu năng. Lưu ý: insert() bỏ qua hệ thống Eloquent và không kích hoạt các event, không sử dụng mutator, và không xử lý timestamps tự động. Để tận dụng các tính năng của Eloquent, hãy dùng create() trong vòng lặp hoặc createMany() nếu có.

### #154. Phương thức nào lấy bản ghi đầu tiên khớp với tiêu chí hoặc tạo mới nếu không có?
**Mức độ:** `Junior`

firstOrCreate() tìm kiếm một bản ghi với các thuộc tính được chỉ định và tạo nó nếu không tồn tại. Phương thức này hữu ích để tránh trùng lặp và đảm bảo sự tồn tại của bản ghi. Nó nhận hai tham số: tham số đầu để tìm kiếm, tham số thứ hai cho các thuộc tính bổ sung được thêm khi tạo. firstOrNew() hoạt động tương tự nhưng không tự động lưu.

### #155. Phương thức nào cập nhật một bản ghi hiện có hoặc tạo nó nếu không tồn tại?
**Mức độ:** `Junior`

updateOrCreate() tìm kiếm một bản ghi với các thuộc tính của tham số đầu tiên và cập nhật nó với các thuộc tính của tham số thứ hai, hoặc tạo nó nếu không tồn tại. Phương thức này lý tưởng để đồng bộ dữ liệu bên ngoài hoặc đảm bảo sự tồn tại và tính cập nhật của bản ghi. Nó kết hợp logic tìm kiếm, tạo và cập nhật trong một thao tác nguyên tử duy nhất.

### #156. Làm thế nào để tăng hoặc giảm giá trị của một cột mà không có nguy cơ race condition?
**Mức độ:** `Junior`

Các phương thức increment() và decrement() thực hiện thao tác trực tiếp trong cơ sở dữ liệu thông qua một truy vấn UPDATE nguyên tử, tránh các race condition. Lấy giá trị, sửa đổi nó trong PHP, rồi lưu lại sẽ tạo ra race condition nếu hai người dùng thực hiện thao tác này đồng thời. increment() và decrement() tùy chọn nhận số lượng và các thuộc tính bổ sung cần cập nhật.

### #157. Làm thế nào để kiểm tra một model có tồn tại trong cơ sở dữ liệu mà không cần lấy nó?
**Mức độ:** `Junior`

Phương thức exists() trả về một boolean cho biết liệu có ít nhất một bản ghi khớp với tiêu chí hay không, mà không cần lấy dữ liệu. Nó hiệu quả hơn count() > 0 hoặc get()->isEmpty() vì nó dừng ngay khi tìm thấy một bản ghi. count() duyệt qua tất cả kết quả, trong khi exists() dùng truy vấn SQL SELECT EXISTS để tối ưu hiệu năng.

### #158. Thuộc tính nào cần định nghĩa trong model để chỉ định khóa chính nếu nó không phải 'id'?
**Mức độ:** `Junior`

Thuộc tính $primaryKey cho phép định nghĩa một khóa chính tùy chỉnh nếu nó không phải là 'id'. Theo mặc định, Eloquent giả định khóa chính là 'id' và tự động tăng. Nếu khóa chính không tự động tăng, hãy định nghĩa thêm $incrementing = false. Nếu khóa là một chuỗi, hãy định nghĩa $keyType = 'string'.

### #159. Làm thế nào để ngăn Eloquent tự động quản lý các timestamp created_at và updated_at?
**Mức độ:** `Junior`

Định nghĩa thuộc tính $timestamps = false trong model sẽ tắt việc quản lý timestamp tự động. Theo mặc định, Eloquent tự động quản lý các cột này trong các thao tác create() và update(). Việc tắt này hữu ích cho các bảng legacy, bảng pivot không có timestamps, hoặc các bảng nơi timestamps được quản lý theo cách khác.

### #160. Phương thức nào thực thi lại một truy vấn và làm mới các thuộc tính của model từ cơ sở dữ liệu?
**Mức độ:** `Junior`

Phương thức fresh() tạo một instance mới của model với dữ liệu hiện tại của cơ sở dữ liệu, trong khi refresh() cập nhật instance hiện có. fresh() hữu ích để kiểm tra xem một tiến trình khác có thực hiện thay đổi hay không mà không sửa đổi instance hiện tại. refresh() được ưu tiên để đồng bộ instance sau các thay đổi bên ngoài hoặc trigger của cơ sở dữ liệu.

### #161. Làm thế nào để chỉ lấy một số cột nhất định của model với Eloquent?
**Mức độ:** `Junior`

Phương thức select() hoặc truyền các cột vào get() cho phép chỉ lấy các cột được chỉ định, tối ưu hiệu năng bằng cách giảm lượng dữ liệu được truyền. Ví dụ, User::select('name', 'email')->get() hoặc User::all(['name', 'email']). Lưu ý: đừng quên khóa chính nếu bạn muốn dùng các mối quan hệ hoặc các phương thức Eloquent khác.

### #162. Phương thức nào thực thi một raw query trong khi lấy các model Eloquent?
**Mức độ:** `Junior`

Phương thức hydrate() biến đổi một mảng dữ liệu thô thành một collection các model Eloquent. fromQuery() thực thi một truy vấn SQL thô và trả về các instance của model. Dùng DB::select() cho các truy vấn thô không có model, hoặc hydrate() nếu bạn đã có dữ liệu và muốn chuyển nó thành các model để tận dụng accessor và các phương thức Eloquent.

### #163. Làm thế nào để tạm thời tắt soft delete cho một truy vấn cụ thể?
**Mức độ:** `Junior`

Phương thức withTrashed() bao gồm các bản ghi soft-deleted trong truy vấn, nhưng để bỏ qua hoàn toàn trait SoftDeletes và lấy tất cả các bản ghi (bao gồm soft-deleted) như thể trait không tồn tại, hãy dùng withTrashed(). Để chỉ lấy các bản ghi soft-deleted, hãy dùng onlyTrashed(). Để khôi phục một bản ghi soft-deleted, hãy dùng restore().
