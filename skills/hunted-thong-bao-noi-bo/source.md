Bỏ qua đến nội dung chính

Dùng AI cho công việc

Dùng AI cho công việc

Claude Skills là gì? Dạy Claude làm việc theo cách của bạn

AIDev Team Tham vấn chuyên môn: Nguyễn Việt Chung
Đăng 20/11/2026 10 phút đọc 9 lượt xem

Mục lục · 17 Skill là thư mục chứa hướng dẫn, file mẫu và script để Claude làm một việc lặp lại theo đúng cách của bạn, mỗi lần đều giống nhau. Mình viết một Skill soạn thông báo nội bộ tiếng Việt, kiểm và đóng gói bằng bộ công cụ chính thức của Anthropic, kèm tài liệu đọc ngày 13/11/2026.
Claude Skills là các thư mục chứa hướng dẫn, file mẫu và script mà Claude tự nạp khi gặp đúng loại việc, để làm việc đó theo một cách cố định thay vì mỗi lần một kiểu. Ví dụ, một Skill "thông báo nội bộ" dạy Claude luôn viết thông báo theo mẫu công ty bạn, đúng định dạng ngày và tiền Việt Nam. Theo tài liệu của Anthropic ngày 13/11/2026, Skills có ở mọi gói, kể cả Free, miễn bạn bật quyền chạy code. Claude là nhãn hiệu của Anthropic.

Những điều cần nắm trước khi đọc tiếp:

- Anthropic làm sẵn các Skill cho Excel, Word, PowerPoint và PDF. Bạn không cần gọi tên, Claude tự dùng khi bạn nhờ làm file.

- Skill tự viết là một thư mục có file SKILL.md , nén ZIP rồi tải lên ở Customize > Skills.

- Claude chỉ đọc tên và mô tả của mọi Skill. Phần hướng dẫn đầy đủ chỉ được nạp khi việc khớp, nên bật nhiều Skill cũng không làm đầy context window (lượng chữ Claude đọc được trong một lần).

- Skill theo chuẩn mở Agent Skills, nên cùng một thư mục dùng được trên claude.ai, Claude Code và API (API đang ở bản beta).

Ngày 13/11/2026 mình đọc các bài hỗ trợ của Anthropic về Skills và bản đặc tả chuẩn Agent Skills. Mình không đăng nhập claude.ai, nên chưa thử tải Skill lên tài khoản. Phần mình làm thật: viết một Skill tiếng Việt, kiểm bằng script quick_validate.py và đóng gói bằng package_skill.py trong repo chính thức anthropics/skills, chạy trên một máy AIDev Cloud thuê theo giờ.

Claude Skills là gì và hoạt động ra sao? #

Skill là một gói "cách làm" Claude mang theo. Anthropic mô tả nó chạy theo kiểu progressive disclosure (nạp dần từng tầng): khi bạn giao việc, Claude xem danh sách Skill đang bật, chọn cái hợp rồi mới đọc phần hướng dẫn bên trong.

Có ba tầng thông tin trong một Skill:

- Tên và mô tả trong phần đầu file SKILL.md . Claude luôn thấy tầng này, nên mô tả quyết định Skill có được dùng hay không.

- Phần hướng dẫn phía dưới, viết bằng Markdown. Claude chỉ đọc khi việc khớp mô tả.

- File đi kèm như mẫu, bảng tra, script. Claude chỉ mở khi hướng dẫn trỏ tới.

Anthropic giới thiệu Skills từ tháng 10/2025. Ngày 18/12/2025, Anthropic đưa Skills thành chuẩn mở Agent Skills, kèm phần quản lý Skill cho cả tổ chức và danh mục Skill do đối tác làm. Repo anthropics/skills trên GitHub, nơi Anthropic để các Skill mẫu, có 193.599 sao khi mình xem ngày 13/11/2026.

Skills khác Projects, MCP và chỉ dẫn riêng thế nào? #

Bốn thứ này hay bị gộp làm một, nhưng mỗi thứ giải một việc khác.

Tính năng
Claude nhận được gì
Nạp khi nào

Custom instructions (chỉ dẫn riêng)
Lời dặn chung: bạn là ai, xưng hô, định dạng
Mọi cuộc trò chuyện

Projects
Tài liệu nền của một dự án
Mọi cuộc trò chuyện trong dự án đó

MCP (giao thức nối Claude với ứng dụng khác), connector
Quyền dùng một ứng dụng: Gmail, Drive, Slack
Khi Claude cần lấy hay ghi dữ liệu ở đó

Skills
Quy trình làm một việc cụ thể, kèm mẫu và script
Chỉ khi việc khớp mô tả của Skill

Cách chọn nhanh: lời dặn nào bạn muốn Claude nhớ ở mọi câu trả lời thì để vào chỉ dẫn riêng. Việc nào bạn làm đi làm lại theo một quy trình có bước, có mẫu thì đóng thành Skill. MCP cho Claude quyền vào một ứng dụng, còn Skill dạy Claude dùng ứng dụng đó theo quy trình của bạn. Còn tài liệu nền của một mảng việc thì để trong Project, cách dựng có ở bài trợ lý AI riêng bằng Claude Projects .

Bật Skills trên claude.ai thế nào? #

Skills cần môi trường chạy code. Trên gói Free, Pro, Max, Ultra, bạn vào Settings > Capabilities và bật "Code execution and file creation" (giao diện mới gọi là "Create and edit files"). Sau đó vào Customize > Skills để bật tắt từng Skill. Ở gói Team và Enterprise, chủ tổ chức bật ở Organization settings > Plugins & skills.

Bật xong, bạn đã dùng được các Skill dựng sẵn của Anthropic. Nhờ "làm bảng tính theo dõi chi phí tháng này" là Claude tự dùng Skill Excel, không cần gọi tên. Nếu mục Skills bị mờ hoặc không thấy, thường là do quyền chạy code đang tắt.

Tự viết một Skill tiếng Việt thế nào? #

Mình viết thử một Skill soạn thông báo nội bộ, việc mà phòng hành chính nào cũng làm mỗi tháng. Thư mục thong-bao-noi-bo/ có hai file: SKILL.md (1.422 byte, 232 từ) và mau.md là một thông báo mẫu nghỉ Tết Dương lịch 2027.

Bốn phần trong file đáng chép theo:

- Mô tả nói rõ việc gì và khi nào dùng: "Viết thông báo nội bộ bằng tiếng Việt theo mẫu của công ty (nghỉ lễ, đổi lịch, quy định mới). Dùng khi người dùng nhờ soạn thông báo gửi nhân viên qua email hoặc Zalo." Câu này dài 167 ký tự.

- Mục định dạng Việt Nam: ngày kèm thứ dạng "thứ Tư, 02/12/2026", giờ 24 tiếng, tiền dạng 1.250.000 đ. Đây chính là lời dặn ở chương 3 sách "Claude AI cho người đi làm" của AIDev, chuyển từ chỉ dẫn chung sang một việc cụ thể. Các mẫu lời dặn khác để Claude luôn trả lời tiếng Việt có ở bài Claude AI tiếng Việt .

- Mục "Không được làm": không tự thêm ngày, số tiền, tên người khi bạn chưa đưa, mà để trống dạng [ngày] rồi nhắc bạn điền.

- Ví dụ đầu vào và đầu ra, đầu ra để ở file riêng để SKILL.md gọn.

Anthropic khuyên mỗi Skill chỉ làm một quy trình. Thông báo nội bộ một Skill, báo giá một Skill khác; nhiều Skill nhỏ ghép với nhau tốt hơn một Skill ôm hết.

Kiểm Skill trước khi tải lên #

Kho anthropics/skills có script quick_validate.py kiểm phần đầu file. Mình chạy ba lần trên máy Ubuntu 24.04, Python 3.12.3, kho ở commit ngày 06/11/2026:

text 1 2 3 4 5 6
$ python3 quick_validate.py thong-bao-noi-bo
Skill is valid!
$ python3 quick_validate.py thu2/thong-bao-noi-bo
Name &#x27;Thông báo nội bộ&#x27; should be kebab-case (lowercase letters, digits, and hyphens only)
$ python3 quick_validate.py thu3/thong-bao-noi-bo
SKILL.md not found

Hai lỗi sau là chỗ người Việt dễ vấp. Bài hỗ trợ của Anthropic ghi tên Skill "dễ đọc với người", ví dụ "Brand Guidelines", nhưng chuẩn Agent Skills và bộ kiểm chỉ nhận chữ thường không dấu nối bằng gạch: thong-bao-noi-bo . Bài hỗ trợ cũng viết tên file là skill.md , còn chuẩn mở và bộ kiểm đòi SKILL.md viết hoa.

Điểm
Bài hỗ trợ của Anthropic
Chuẩn Agent Skills và bộ kiểm

Tên file
skill.md
SKILL.md

name
Dễ đọc, ví dụ "Brand Guidelines", tối đa 64 ký tự
Chữ thường, số, gạch nối, tối đa 64 ký tự

description
Tối đa 200 ký tự
Tối đa 1.024 ký tự

Mình chọn cách đi theo phía chặt hơn: file SKILL.md , tên không dấu nối gạch, mô tả dưới 200 ký tự. Một thư mục như vậy khớp cả hai bộ quy tắc trên giấy, nhưng mình chưa tải lên claude.ai để thử. Danh sách lỗi tải lên trong bài hỗ trợ cũng có dòng "ký tự không hợp lệ trong tên hoặc mô tả Skill", nên đừng để dấu tiếng Việt trong name .

Đóng gói thành file ZIP #

Thư mục Skill phải nằm ở gốc file ZIP, tên thư mục trùng tên Skill. Nén nhầm kiểu chọn hết file bên trong rồi nén thì file nằm thẳng ở gốc, và bài hỗ trợ của Anthropic ghi đó là cấu trúc sai.

text 1 2 3 4 5 6 7 8
zip đúng, thư mục skill nằm ở gốc:
thong-bao-noi-bo.zip 1.400 byte
thong-bao-noi-bo/SKILL.md
thong-bao-noi-bo/mau.md
zip sai, file nằm thẳng ở gốc:
sai-cau-truc.zip 1.332 byte
SKILL.md
mau.md

Cách chắc ăn trên Windows: bấm chuột phải vào chính thư mục thong-bao-noi-bo , chọn nén. Script package_skill.py trong kho của Anthropic cũng làm việc này và kiểm trước khi nén:

Một chuyện mình gặp ở lần chạy đầu: mình nén thư mục trên Mac bằng tar để chép sang máy thuê, và gói tạo ra phình lên 1.828 byte với 4 file. macOS đã tự chèn hai file ẩn ._SKILL.md và ._mau.md vào bản nén. package_skill.py không loại hai file này, vì danh sách loại trừ của nó chỉ có .DS_Store , __pycache__ , node_modules , file .pyc và thư mục evals . Chép lại với biến COPYFILE_DISABLE=1 thì gói còn 1.400 byte, đúng 2 file. Trên Mac, mở file ZIP ra xem lại trước khi tải lên.

Tải lên và thử #

Theo bài hỗ trợ của Anthropic, bạn vào Customize > Skills, bấm "+", chọn "+ Create skill" rồi "Upload a skill", chọn file ZIP. Skill hiện trong danh sách và bật tắt được. Anthropic gợi ý thử vài câu nhờ khác nhau xem Claude có tự dùng Skill không. Nếu không, sửa lại phần mô tả cho rõ khi nào dùng, hoặc gọi thẳng: "Dùng Skill thông báo nội bộ để viết thông báo nghỉ Tết."

Không muốn tự viết file? Theo tài liệu, gói Pro, Max, Ultra và Team có "Record a skill" trong Cowork trên app Claude cho Mac: bạn quay màn hình lúc làm việc đó (mỗi lần quay tối đa khoảng 10 phút), vừa làm vừa nói, rồi Claude đề xuất Skill để bạn duyệt. Cowork là gì thì xem bài Claude Cowork .

Skill của người khác có an toàn không? #

Không mặc định an toàn. Skill có thể chứa script, và Anthropic xếp hai rủi ro lớn nhất là prompt injection (lệnh ẩn lừa Claude làm việc ngoài ý bạn) và rò rỉ dữ liệu qua code độc. Lời khuyên trong bài hỗ trợ: chỉ cài Skill từ nguồn tin cậy, kể cả Skill đồng nghiệp gửi thì cũng đọc hết các file bên trong trước khi bật.

Skill mình viết ở trên chỉ có chữ, không có script. Với người mới, đó là loại nên bắt đầu: dễ đọc, dễ sửa, không chạy code lạ trên tài khoản. Bài OpenClaw skill cho thấy cùng ý tưởng ở một công cụ agent khác.

Khi nào chưa cần viết Skill? #

- Khi lời dặn áp cho mọi việc: xưng hô, định dạng tiền, ngày. Để vào chỉ dẫn riêng là đủ.

- Khi việc mới làm một hai lần. Viết Skill khi bạn đã thấy mình dán cùng một đoạn hướng dẫn lần thứ ba.

- Khi bạn chưa biết kết quả đúng trông thế nào. Skill giữ cố định cách làm, nên cách làm sai thì lần nào Claude cũng sai theo.

Muốn biến những việc lặp lại trong công việc của mình thành Skill, có người kèm sửa từng bản, lớp live Claude AI Workflow của AIDev có buổi riêng về tự động hóa công việc.

Câu hỏi thường gặp #

Claude Skills có miễn phí không? #

Có. Skills có ở cả gói Free, chỉ cần bật quyền chạy code ở Settings > Capabilities. Riêng "Record a skill" cần gói Pro, Max, Ultra hoặc Team và app Claude cho Mac.

Viết Skill có cần biết lập trình không? #

Không. Skill đơn giản nhất chỉ là một file chữ có phần đầu ghi tên và mô tả. Script chỉ cần khi bạn muốn Claude chạy code cố định, như đọc file Excel theo mẫu riêng.

Skill dùng được trong Claude Code không? #

Được. Cùng chuẩn Agent Skills, thư mục Skill dùng được trong Claude Code; bài cài Claude Code trên VPS có cách cài.

Viết hướng dẫn trong Skill bằng tiếng Việt được không? #

Được. Phần mô tả và hướng dẫn mình viết hoàn toàn bằng tiếng Việt và bộ kiểm báo hợp lệ. Chỉ trường name phải viết không dấu. Mình mới kiểm bằng bộ kiểm trong kho anthropics/skills, chưa thử tải lên claude.ai.

Skill khác Claude Design ở đâu? #

Claude Design là khuôn để dựng một thiết kế cụ thể; Skill là cách làm bạn dạy Claude dùng lại nhiều lần. Một Skill có thể chứa bộ nhận diện công ty để Claude áp vào mọi thiết kế. Xem bài Claude Design là gì , và nếu mới bắt đầu, đọc bài Claude là gì .

Tài liệu đọc ngày 13/11/2026: What are skills? , Use skills in Claude , How to create custom skills , Agent Skills specification , Release notes. Kiểm và đóng gói bằng kho anthropics/skills commit 2c5958ec trên máy AIDev Cloud (Ubuntu 24.04, Python 3.12.3, PyYAML 6.0.1) ngày 13/11/2026.

Thích
Bình luận
Chia sẻ

Chuyên mục
Dùng AI cho công việc
Thẻ
Claude Anthropic

Tham vấn chuyên môn
Nguyễn Việt Chung
Nhà sáng lập AIDev và VietPlatform · Thạc sĩ AI MSE
- Tốt nghiệp thủ khoa xuất sắc Thạc sĩ AI MSE.
- Đồng sáng lập, CTO E-University, SVOnline: số hóa 10+ đại học, 40.000+ sinh viên.
- Xây hệ thống AI cho doanh nghiệp tại VietPlatform.
Biên soạn: AIDev Team · Rà soát 20/11/2026 · Quy trình biên tập Hồ sơ chuyên gia

Bài liên quan
Dùng AI cho công việc
Anthropic là gì? Công ty làm ra Claude và các sản phẩm AIDev Team · 01/12/2026 · 12 phút đọc · 2 lượt xem

Dùng AI cho công việc
AI chăm sóc khách hàng và tuyển dụng: Claude làm được gì AIDev Team · 29/11/2026 · 12 phút đọc · 3 lượt xem

Dùng AI cho công việc
AI tóm tắt văn bản: đưa PDF cho Claude đọc, dịch đúng cách AIDev Team · 28/11/2026 · 11 phút đọc · 5 lượt xem

Chuyên mục

Tất cả Dùng AI cho công việc Máy chủ & VPS Học AI Học Python Phân tích dữ liệu Machine Learning AI Local AI Automation