# 19. Coding agent trong thực tế (Claude Code)

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#380** (`Mid-level`) — File CLAUDE.md của dự án giải quyết vấn đề gì cho một coding agent như Claude Code?
- **#381** (`Mid-level`) — CLAUDE.md của bạn ghi không bao giờ sửa file trong src/gen/, vậy mà thỉnh thoảng agent vẫn làm. Thay đổi nào khiến quy tắc này luôn được tuân thủ?
- **#382** (`Mid-level`) — Settings cấp dự án cho phép Bash(git *), còn settings cấp user của bạn chặn Bash(git push *). Điều gì xảy ra khi agent chạy git push?
- **#383** (`Mid-level`) — Nội dung nào khiến file CLAUDE.md của dự án hữu ích nhất cho coding agent qua các phiên làm việc?
- **#384** (`Mid-level`) — File hướng dẫn nào chứa các tùy chọn cá nhân của bạn cho một dự án và nằm ngoài version control?
- **#385** (`Mid-level`) — Khác biệt giữa file CLAUDE.md và auto memory của Claude Code là gì?
- **#386** (`Mid-level`) — Một quy tắc trong .claude/rules/ có bộ lọc paths tiết kiệm được gì so với cùng nội dung đó đặt trong CLAUDE.md?
- **#387** (`Mid-level`) — Bạn khởi chạy Claude Code trong repo/app/, và có file CLAUDE.md ở repo/, repo/app/ và repo/app/api/. Những gì được tải?
- **#388** (`Mid-level`) — Trên laptop, bạn muốn agent làm việc mà không phải dừng lại xin duyệt những việc thường lệ, trong khi các hành động rủi ro vẫn được xem xét. Mode nào phù hợp?
- **#389** (`Mid-level`) — Trước một lần refactor rủi ro, plan mode trong Claude Code mang lại cho bạn điều gì?
- **#390** (`Mid-level`) — Bạn muốn một formatter chạy trên mọi file mà agent thay đổi, dù agent có nhớ làm hay không. Sự kiện hook nào phù hợp?
- **#391** (`Mid-level`) — Settings deny Read(./.env), và một PreToolUse hook trả về allow cho một lần đọc .env. Lần đọc đó sẽ ra sao?
- **#392** (`Mid-level`) — Agent đôi khi báo task đã xong trong khi type check vẫn còn lỗi. Thiết lập nào khiến harness bắt buộc thực hiện bước kiểm tra này?
- **#393** (`Mid-level`) — Với một skill mà model được phép gọi, thứ gì nằm trong context của agent trước khi có task nào dùng đến nó?
- **#394** (`Mid-level`) — Một team có quy trình release, thông tin rằng integration test cần DATABASE_URL, và lệnh cấm sửa migration. Mỗi thứ nên đặt ở đâu?
- **#395** (`Mid-level`) — Bạn định nghĩa một subagent reviewer trong .claude/agents/ không bao giờ được sửa file. Làm sao biến điều đó thành giới hạn cứng?
- **#396** (`Mid-level`) — Claude Code không bao giờ tự giao việc cho subagent test-runner tùy chỉnh của bạn. Bạn nên xem gì trước tiên?
- **#397** (`Mid-level`) — Làm sao chia sẻ một MCP server với team cho một repository, và một server đã kết nối tốn bao nhiêu context?
- **#398** (`Mid-level`) — Tại sao nên cho coding agent một lệnh test hoặc build mà nó có thể tự chạy trên kết quả của mình?
- **#399** (`Mid-level`) — Sau khi một phiên dài bị compact, agent không còn làm theo một quy tắc bạn chỉ nói trong chat. Vì sao, và cách sửa là gì?
- **#400** (`Mid-level`) — Agent đã sửa file bằng tool edit của nó và cũng chạy một shell script ghi đè các file khác. Rewind khôi phục những gì?
- **#401** (`Mid-level`) — Trong một lần chạy claude -p trên CI, không có ai trả lời các lần hỏi xác nhận, điều gì xảy ra với một lệnh gọi tool mà bình thường sẽ xin quyền?

---

## Câu hỏi & Câu trả lời nhanh

### #380. File CLAUDE.md của dự án giải quyết vấn đề gì cho một coding agent như Claude Code?
**Mức độ:** `Mid-level`

Claude Code bắt đầu mỗi phiên với context trống, nên CLAUDE.md được đọc lúc khởi động để nhắc lại những gì agent lẽ ra phải tự khám phá lại. Nó được đưa vào dưới dạng context sau system prompt, không phải cấu hình bắt buộc: model thường làm theo, nhưng không có gì đảm bảo. Việc tiếp tục một phiên cũ dựa vào transcript đã lưu, đó là một cơ chế riêng.

### #381. CLAUDE.md của bạn ghi không bao giờ sửa file trong src/gen/, vậy mà thỉnh thoảng agent vẫn làm. Thay đổi nào khiến quy tắc này luôn được tuân thủ?
**Mức độ:** `Mid-level`

Một dòng trong CLAUDE.md là chỉ dẫn mà model đọc rồi tự quyết định áp dụng thế nào, nên phần lớn thời gian nó có tác dụng nhưng không có gì bảo đảm. Hook là code mà harness chạy khi có một sự kiện trong vòng đời, bất kể model quyết định gì. Nhấn mạnh hay lặp lại dòng đó chỉ thay đổi câu chữ; tài liệu khuyên nên biến một quy tắc không có ngoại lệ thành hook hoặc quy tắc deny.

### #382. Settings cấp dự án cho phép Bash(git *), còn settings cấp user của bạn chặn Bash(git push *). Điều gì xảy ra khi agent chạy git push?
**Mức độ:** `Mid-level`

Quy tắc quyền từ mọi cấp settings được gộp lại, và việc đánh giá ưu tiên deny trước: một tool bị deny ở bất kỳ cấp nào thì không cấp nào khác cho phép lại được, nên deny của user thắng allow của dự án và chiều ngược lại cũng vậy. Vì thế quy tắc deny phù hợp với những việc không bao giờ được xảy ra, còn quy tắc allow chỉ bỏ bước hỏi xác nhận cho những lệnh gọi không bị quy tắc deny hay ask nào bắt.

### #383. Nội dung nào khiến file CLAUDE.md của dự án hữu ích nhất cho coding agent qua các phiên làm việc?
**Mức độ:** `Mid-level`

CLAUDE.md được tải trong mọi phiên, nên mỗi dòng đều tốn context và sự chú ý ở mọi task, và file càng dài thì mức tuân thủ càng giảm. Những dòng cụ thể, kiểm chứng được là hiệu quả nhất, ví dụ lệnh chính xác để chạy một file test. Quy trình nhiều bước nên đặt trong skill, hướng dẫn riêng cho từng phần nên đặt trong quy tắc theo đường dẫn; lời khuyên mơ hồ không cho agent điều gì để kiểm tra.

### #384. File hướng dẫn nào chứa các tùy chọn cá nhân của bạn cho một dự án và nằm ngoài version control?
**Mức độ:** `Mid-level`

File hướng dẫn có bốn scope: một file managed cho mọi người dùng trên máy, một file user cho tất cả dự án của bạn, một file dự án chia sẻ với team qua source control, và CLAUDE.local.md cho ghi chú riêng của bạn về một dự án. File local được tải sau CLAUDE.md trong cùng thư mục và được thiết kế để liệt kê trong .gitignore.

### #385. Khác biệt giữa file CLAUDE.md và auto memory của Claude Code là gì?
**Mức độ:** `Mid-level`

CLAUDE.md chứa các quy tắc và quy ước do bạn viết. Auto memory là một thư mục riêng cho từng repository trên máy bạn, nơi agent lưu các tùy chọn, những lần bị sửa và context mà nó không thể suy ra từ code, kèm một index được tải khi bắt đầu phiên. Nó không được đồng bộ giữa các máy, và nó bỏ qua những gì CLAUDE.md đã nói, nên hai thứ hoạt động song song.

### #386. Một quy tắc trong .claude/rules/ có bộ lọc paths tiết kiệm được gì so với cùng nội dung đó đặt trong CLAUDE.md?
**Mức độ:** `Mid-level`

Một quy tắc theo đường dẫn chỉ vào context khi agent đọc, ghi hoặc sửa một file khớp với các glob pattern của nó, nên hướng dẫn cho một phần của codebase không đè nặng lên các task không liên quan. Nó vẫn là hướng dẫn mà model đọc, không phải một giới hạn: việc giới hạn file nào được phép đụng tới là nhiệm vụ của quy tắc quyền.

### #387. Bạn khởi chạy Claude Code trong repo/app/, và có file CLAUDE.md ở repo/, repo/app/ và repo/app/api/. Những gì được tải?
**Mức độ:** `Mid-level`

Các file trong thư mục khởi chạy và mọi thư mục phía trên nó được nối lại, từ gốc trở xuống, nên chỉ dẫn ở gần hơn được đọc sau cùng; không file nào ghi đè file nào. File trong thư mục con được tải theo nhu cầu khi agent đọc hoặc sửa một file ở đó. Nếu hai file mâu thuẫn, model có thể làm theo một trong hai, nên cần giữ chúng nhất quán.

### #388. Trên laptop, bạn muốn agent làm việc mà không phải dừng lại xin duyệt những việc thường lệ, trong khi các hành động rủi ro vẫn được xem xét. Mode nào phù hợp?
**Mức độ:** `Mid-level`

Các mode trải từ hỏi trước mỗi lần chỉnh sửa hoặc chạy lệnh, đến tự chấp nhận chỉnh sửa và các lệnh file thông dụng, plan mode, auto mode được một classifier xem xét, và bypassPermissions, vốn tắt mọi kiểm tra và chỉ phù hợp với container cô lập. Auto mode là phán đoán của một model và có thể sai, nên những lệnh cấm tuyệt đối vẫn phải nằm trong quy tắc deny, vốn có hiệu lực ở mọi mode.

### #389. Trước một lần refactor rủi ro, plan mode trong Claude Code mang lại cho bạn điều gì?
**Mức độ:** `Mid-level`

Trong plan mode, agent đọc code và nghiên cứu, rồi đề xuất thay đổi mà không sửa file mã nguồn; quyền chỉnh sửa được mở khi bạn duyệt kế hoạch hoặc chuyển mode. Nhờ đó bạn có thể sửa một hướng tiếp cận sai trước khi bất kỳ file nào bị thay đổi. Kế hoạch được lưu trên đĩa và vẫn còn sau compaction, nhưng không được ghi vào CLAUDE.md.

### #390. Bạn muốn một formatter chạy trên mọi file mà agent thay đổi, dù agent có nhớ làm hay không. Sự kiện hook nào phù hợp?
**Mức độ:** `Mid-level`

Các sự kiện hook bám theo một phiên: SessionStart một lần, UserPromptSubmit và Stop ở mỗi lượt, PreToolUse và PostToolUse bao quanh mỗi lệnh gọi tool. Việc format phải thấy được nội dung mới, nên nó chạy sau khi sửa. PreToolUse kích hoạt trước khi thay đổi tồn tại và là chỗ để chặn một lệnh gọi, còn các sự kiện của phiên và của prompt thì bỏ sót những chỉnh sửa diễn ra sau đó trong lượt.

### #391. Settings deny Read(./.env), và một PreToolUse hook trả về allow cho một lần đọc .env. Lần đọc đó sẽ ra sao?
**Mức độ:** `Mid-level`

Quy tắc deny và ask vẫn được đánh giá bất kể PreToolUse hook trả về gì, nhờ vậy giữ được thứ tự ưu tiên deny trước. Sự bất đối xứng này cũng đúng theo chiều ngược lại: một hook thoát với exit code 2 sẽ chặn lệnh gọi trước khi các quy tắc được kiểm tra, kể cả khi có quy tắc allow khớp. Một pattern phổ biến là một quy tắc allow rộng kèm một hook từ chối vài lệnh cụ thể.

### #392. Agent đôi khi báo task đã xong trong khi type check vẫn còn lỗi. Thiết lập nào khiến harness bắt buộc thực hiện bước kiểm tra này?
**Mức độ:** `Mid-level`

Stop hook chạy khi agent cố kết thúc lượt của mình. Exit code 2 chặn việc dừng và gửi stderr trở lại làm lý do, nên agent đọc được lỗi của compiler và tiếp tục làm cho đến khi bước kiểm tra pass, trong giới hạn số lần bị chặn liên tiếp. Một dòng trong CLAUDE.md hay một skill có tác dụng phần lớn thời gian, nhưng model vẫn là bên quyết định có làm theo hay không.

### #393. Với một skill mà model được phép gọi, thứ gì nằm trong context của agent trước khi có task nào dùng đến nó?
**Mức độ:** `Mid-level`

Skill là một thư mục chứa file SKILL.md. Khi bắt đầu phiên chỉ phần metadata được liệt kê, và model so khớp nó với task để quyết định khi nào tải phần thân, nên description là trường quan trọng nhất. Các file hỗ trợ chỉ được tải khi được tham chiếu, còn script thì được thực thi chứ không đọc vào context.

### #394. Một team có quy trình release, thông tin rằng integration test cần DATABASE_URL, và lệnh cấm sửa migration. Mỗi thứ nên đặt ở đâu?
**Mức độ:** `Mid-level`

Một quy trình nhiều bước chỉ thỉnh thoảng mới cần thì hợp với skill, vốn tốn rất ít context cho đến khi được dùng. Một thông tin ngắn cần trong mọi phiên thì hợp với CLAUDE.md. Một quy tắc không có ngoại lệ nào cần được harness thực thi, chứ không phải một lời yêu cầu gửi tới model. Dồn mọi thứ vào CLAUDE.md làm file dài hơn, khiến mức tuân thủ giảm xuống mà vẫn không đảm bảo được gì.

### #395. Bạn định nghĩa một subagent reviewer trong .claude/agents/ không bao giờ được sửa file. Làm sao biến điều đó thành giới hạn cứng?
**Mức độ:** `Mid-level`

Một subagent tùy chỉnh là một file Markdown có frontmatter khai báo name, description và tùy chọn một danh sách tools, còn phần thân trở thành system prompt riêng của nó. Việc giới hạn danh sách tools được Claude Code thực thi; một câu trong prompt chỉ là lời yêu cầu. Vị trí của file quyết định ai được dùng agent đó, chứ không quyết định nó được làm gì.

### #396. Claude Code không bao giờ tự giao việc cho subagent test-runner tùy chỉnh của bạn. Bạn nên xem gì trước tiên?
**Mức độ:** `Mid-level`

Cơ chế tự giao việc so sánh yêu cầu của bạn và context hiện tại với description của từng subagent, nên một description nêu rõ khi nào áp dụng là hiệu quả nhất. Nếu vẫn chưa đủ, bạn có thể gọi tên subagent trong prompt, nhắc đến nó bằng @, hoặc chạy cả phiên dưới vai trò agent đó. System prompt của nó chỉ có ý nghĩa sau khi nó đã được khởi chạy.

### #397. Làm sao chia sẻ một MCP server với team cho một repository, và một server đã kết nối tốn bao nhiêu context?
**Mức độ:** `Mid-level`

Scope local và user nằm trong ~/.claude.json của riêng bạn; chỉ scope project, trong .mcp.json, mới đi theo version control, và các phiên tương tác sẽ hỏi trước khi dùng những server đó. Khi tool search được bật mặc định, schema đầy đủ được hoãn tải, nhưng tên tool và hướng dẫn của server vẫn được tải mỗi phiên, nên ngắt kết nối các server không dùng sẽ tiết kiệm context.

### #398. Tại sao nên cho coding agent một lệnh test hoặc build mà nó có thể tự chạy trên kết quả của mình?
**Mức độ:** `Mid-level`

Agent kết thúc lượt khi công việc trông như đã xong. Khi có một bước kiểm tra trả về pass hoặc fail, như test, exit code của build, linter hay ảnh chụp màn hình so với mockup, nó có thể đọc lỗi, sửa và chạy lại bước kiểm tra mà không cần con người đóng vai bộ test. Yêu cầu nó trình bày lệnh đã chạy và output cũng cho bạn bằng chứng.

### #399. Sau khi một phiên dài bị compact, agent không còn làm theo một quy tắc bạn chỉ nói trong chat. Vì sao, và cách sửa là gì?
**Mức độ:** `Mid-level`

Compaction thay cuộc hội thoại bằng một bản tóm tắt. CLAUDE.md ở thư mục gốc dự án, các quy tắc không giới hạn đường dẫn và auto memory được đọc lại từ đĩa, còn các file CLAUDE.md lồng nhau và quy tắc theo đường dẫn chỉ quay lại khi có file khớp được đụng tới. Một chỉ dẫn chỉ tồn tại trong chat có thể không còn sau bản tóm tắt, nên mọi thứ cần duy trì phải được đưa vào file hướng dẫn.

### #400. Agent đã sửa file bằng tool edit của nó và cũng chạy một shell script ghi đè các file khác. Rewind khôi phục những gì?
**Mức độ:** `Mid-level`

Mỗi prompt tạo ra một checkpoint, và rewind có thể khôi phục code, hội thoại hoặc cả hai về thời điểm đó. Việc theo dõi bao gồm các file được thay đổi qua tool chỉnh sửa file của agent; file chỉ bị thay đổi bởi lệnh shell thì không được theo dõi, các tác động bên ngoài như database cũng vậy. Checkpoint dùng để khôi phục nhanh trong một phiên và hoạt động song song với git, chứ không thay thế git.

### #401. Trong một lần chạy claude -p trên CI, không có ai trả lời các lần hỏi xác nhận, điều gì xảy ra với một lệnh gọi tool mà bình thường sẽ xin quyền?
**Mức độ:** `Mid-level`

Một lần chạy không tương tác ở mode mặc định sẽ từ chối mọi lệnh gọi cần duyệt, trừ khi có thứ gì đó duyệt trước: quy tắc allow, allowedTools, hoặc một permission hook. Mode dontAsk làm điều này trở nên tường minh cho CI bị khóa chặt. Vì vậy các tool mà job cần được liệt kê trước khi chạy, và giới hạn số lượt hoặc ngân sách giúp một lần chạy không người giám sát luôn có giới hạn.
