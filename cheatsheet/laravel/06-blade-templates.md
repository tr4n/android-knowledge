# 06. Blade Templates

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#104** (`Junior`) — Cú pháp Blade nào hiển thị một biến đồng thời tự động escape các ký tự HTML để ngăn chặn lỗ hổng XSS?
- **#105** (`Junior`) — Sự khác biệt chính giữa {{ $html }} và {!! $html !!} là gì?
- **#106** (`Junior`) — Làm thế nào để kế thừa từ layout cha trong một template Blade con?
- **#107** (`Junior`) — Directive Blade nào định nghĩa một chỗ giữ trong layout cha sẽ được điền bởi các template con?
- **#108** (`Junior`) — Làm thế nào để chèn một file Blade partial vào một template?
- **#109** (`Junior`) — Directive Blade nào cho phép lặp qua một mảng và hiển thị một thông báo nếu mảng rỗng?
- **#110** (`Junior`) — Làm thế nào để hiển thị mã JavaScript dùng cú pháp {{ }} mà không bị Blade diễn giải?
- **#111** (`Junior`) — Directive Blade nào kiểm tra xem người dùng đã được xác thực hay chưa trước khi hiển thị nội dung?
- **#112** (`Junior`) — Làm thế nào để tạo một component Blade tái sử dụng được với các slot có tên?
- **#113** (`Junior`) — Làm thế nào để sử dụng một component Blade trong một template?
- **#114** (`Junior`) — Directive Blade nào tự động thêm token CSRF vào một form?
- **#115** (`Junior`) — Làm thế nào để mô phỏng phương thức HTTP PUT hoặc DELETE trong một form HTML?
- **#116** (`Junior`) — Trong một vòng lặp @foreach, làm thế nào để truy cập biến $loop để kiểm tra xem đó có phải là lần lặp đầu tiên không?
- **#117** (`Junior`) — Directive Blade nào kiểm tra xem một biến có tồn tại VÀ không rỗng trong một điều kiện duy nhất?
- **#118** (`Junior`) — Làm thế nào để thêm nội dung bổ sung vào một section cha thay vì thay thế hoàn toàn nó trong một template con?
- **#119** (`Junior`) — Sự khác biệt giữa một component Blade ẩn danh và một component Blade dựa trên lớp là gì?
- **#120** (`Junior`) — Làm thế nào để include một file Blade một cách có điều kiện chỉ khi nó tồn tại?
- **#121** (`Junior`) — Trong một component Blade, làm thế nào để hợp nhất các thuộc tính HTML mặc định với những thuộc tính do người dùng truyền vào?

---

## Câu hỏi & Câu trả lời nhanh

### #104. Cú pháp Blade nào hiển thị một biến đồng thời tự động escape các ký tự HTML để ngăn chặn lỗ hổng XSS?
**Mức độ:** `Junior`

Cú pháp {{ $variable }} tự động escape các ký tự HTML bằng htmlspecialchars, bảo vệ khỏi các cuộc tấn công XSS. Luôn dùng {{ }} theo mặc định để hiển thị dữ liệu người dùng, trừ khi bạn cần hiển thị HTML không escape một cách rõ ràng với {!! !!}.

### #105. Sự khác biệt chính giữa {{ $html }} và {!! $html !!} là gì?
**Mức độ:** `Junior`

{{ $html }} tự động escape các ký tự HTML để ngăn chặn tấn công XSS, trong khi {!! $html !!} hiển thị nội dung thô không escape. Chỉ dùng {!! !!} để hiển thị HTML đáng tin cậy, chẳng hạn như nội dung được tạo nội bộ hoặc đã được kiểm chứng. Không bao giờ hiển thị dữ liệu người dùng bằng {!! !!}.

### #106. Làm thế nào để kế thừa từ layout cha trong một template Blade con?
**Mức độ:** `Junior`

Directive @extends('layouts.app') cho phép một template con kế thừa từ layout cha. Nó phải là dòng đầu tiên của file Blade. Sau đó dùng @section để định nghĩa nội dung cho các section được khai báo bằng @yield trong layout cha.

### #107. Directive Blade nào định nghĩa một chỗ giữ trong layout cha sẽ được điền bởi các template con?
**Mức độ:** `Junior`

Directive @yield('content') trong layout cha định nghĩa một chỗ giữ nơi nội dung của template con sẽ được chèn vào. Các template con dùng @section('content') ... @endsection để điền vào chỗ giữ này. Đây là cơ chế kế thừa template chính trong Blade.

### #108. Làm thế nào để chèn một file Blade partial vào một template?
**Mức độ:** `Junior`

Directive @include('partials.header') cho phép chèn một file Blade partial vào một template. Bạn có thể truyền biến cho partial bằng @include('partials.header', ['title' => 'My title']). Dùng @include để tái sử dụng các đoạn HTML lặp lại như header, footer hay form.

### #109. Directive Blade nào cho phép lặp qua một mảng và hiển thị một thông báo nếu mảng rỗng?
**Mức độ:** `Junior`

Directive @forelse($users as $user) ... @empty ... @endforelse cho phép lặp qua một mảng và tự động hiển thị một thông báo thay thế nếu mảng rỗng. Cách này gọn gàng hơn @if(count($users) > 0) @foreach ... @else ... @endif khi xử lý danh sách rỗng.

### #110. Làm thế nào để hiển thị mã JavaScript dùng cú pháp {{ }} mà không bị Blade diễn giải?
**Mức độ:** `Junior`

Sử dụng @{{ variable }} cho phép hiển thị nguyên văn {{ variable }} trong HTML cuối cùng mà không bị Blade diễn giải. Điều này hữu ích khi dùng các framework JavaScript như Vue.js hoặc Alpine.js vốn sử dụng cùng cú pháp {{ }} như Blade cho các directive riêng của chúng.

### #111. Directive Blade nào kiểm tra xem người dùng đã được xác thực hay chưa trước khi hiển thị nội dung?
**Mức độ:** `Junior`

Directive @auth ... @endauth chỉ hiển thị nội dung nếu người dùng đã được xác thực. Cũng có @guest cho trường hợp ngược lại (người dùng chưa xác thực). Cách này ngắn gọn hơn @if(Auth::check()) ... @endif và cải thiện khả năng đọc của template.

### #112. Làm thế nào để tạo một component Blade tái sử dụng được với các slot có tên?
**Mức độ:** `Junior`

Tạo một component trong resources/views/components/alert.blade.php với {{ $slot }} cho nội dung chính và {{ $title }} cho một slot có tên. Sử dụng nó với <x-alert><x-slot:title>Title</x-slot:title>Content</x-alert>. Component Blade thúc đẩy khả năng tái sử dụng và tổ hợp.

### #113. Làm thế nào để sử dụng một component Blade trong một template?
**Mức độ:** `Junior`

Sử dụng cú pháp <x-alert type="success" /> cho một component alert.blade.php trong resources/views/components/. Các thuộc tính được truyền vào component có sẵn trong {{ $attributes }} hoặc dưới dạng các biến riêng lẻ {{ $type }}. Quy ước x- biểu thị một component Blade.

### #114. Directive Blade nào tự động thêm token CSRF vào một form?
**Mức độ:** `Junior`

Directive @csrf tự động tạo một trường ẩn chứa token CSRF cần thiết để bảo vệ các form POST, PUT, PATCH và DELETE khỏi các cuộc tấn công Cross-Site Request Forgery. Laravel tự động xác minh token này cho tất cả các route không phải GET. Luôn thêm @csrf vào các form.

### #115. Làm thế nào để mô phỏng phương thức HTTP PUT hoặc DELETE trong một form HTML?
**Mức độ:** `Junior`

Dùng @method('PUT') hoặc @method('DELETE') trong một form với method="POST". HTML chỉ hỗ trợ GET và POST, vì vậy Laravel sử dụng một trường ẩn _method để mô phỏng PUT, PATCH và DELETE. Điều này rất cần thiết cho các route resource controller theo RESTful.

### #116. Trong một vòng lặp @foreach, làm thế nào để truy cập biến $loop để kiểm tra xem đó có phải là lần lặp đầu tiên không?
**Mức độ:** `Junior`

Biến $loop tự động có sẵn trong các vòng lặp @foreach và @for. Dùng $loop->first để kiểm tra lần lặp đầu tiên, $loop->last cho lần cuối, $loop->index cho chỉ số hiện tại, hoặc $loop->count cho tổng số lần lặp. Rất hữu ích để tạo kiểu khác nhau cho phần tử đầu tiên hoặc cuối cùng.

### #117. Directive Blade nào kiểm tra xem một biến có tồn tại VÀ không rỗng trong một điều kiện duy nhất?
**Mức độ:** `Junior`

Directive @isset($variable) kiểm tra xem biến có được định nghĩa và không phải null hay không, trong khi @empty($variable) kiểm tra xem biến có rỗng hay không (null, '', 0, false, []). Dùng @isset để tránh lỗi "Undefined variable" và @empty để kiểm tra xem một biến có chứa giá trị có ý nghĩa hay không.

### #118. Làm thế nào để thêm nội dung bổ sung vào một section cha thay vì thay thế hoàn toàn nó trong một template con?
**Mức độ:** `Junior`

Sử dụng @parent bên trong một @section ở template con để giữ lại nội dung của section cha và thêm nội dung mới vào đó. Nếu không có @parent, section con sẽ thay thế hoàn toàn section cha. Hữu ích khi cần thêm các script hoặc style riêng cho từng trang trong khi vẫn giữ các script chung.

### #119. Sự khác biệt giữa một component Blade ẩn danh và một component Blade dựa trên lớp là gì?
**Mức độ:** `Junior`

Một component ẩn danh chỉ đơn giản là một file .blade.php trong resources/views/components/ mà không có lớp PHP đi kèm, truy cập dữ liệu thông qua {{ $attributes }}. Một component dựa trên lớp có một lớp PHP trong app/View/Components/ với logic nghiệp vụ, các phương thức và thuộc tính công khai. Hãy dùng component ẩn danh cho các component đơn giản (UI), và component dựa trên lớp cho logic phức tạp.

### #120. Làm thế nào để include một file Blade một cách có điều kiện chỉ khi nó tồn tại?
**Mức độ:** `Junior`

Sử dụng @includeIf('partials.sidebar') để include một file Blade chỉ khi nó tồn tại, nếu không thì không có gì xảy ra. Ngoài ra còn có @includeWhen($condition, 'partials.alert') để include có điều kiện dựa trên một điều kiện, và @includeFirst(['partials.custom', 'partials.default']) để include file đầu tiên được tìm thấy trong một danh sách.

### #121. Trong một component Blade, làm thế nào để hợp nhất các thuộc tính HTML mặc định với những thuộc tính do người dùng truyền vào?
**Mức độ:** `Junior`

Sử dụng {{ $attributes->merge(['class' => 'btn btn-default']) }} để hợp nhất các thuộc tính mặc định với những thuộc tính do người dùng cung cấp. Đối với các lớp CSS, sử dụng {{ $attributes->class(['btn', 'btn-primary' => $primary]) }} để hợp nhất một cách thông minh. Phương thức merge() kết hợp các lớp theo kiểu cộng dồn và thay thế các thuộc tính khác.
