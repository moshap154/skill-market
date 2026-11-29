# HAANH Hermes Agent

Quy trình tối ưu học từ Hermes Agent (Nous Research) để áp dụng lên hệ thống bot đang dùng — KHÔNG cài Hermes Agent, KHÔNG chạy model local, KHÔNG mua máy mới.

## 1. Hermes Agent là gì (phân biệt 2 thứ cùng tên)

- **Họ model Hermes LLM** (Nous Research): Hermes 3 (Llama 3.1, 8/70/405B, 128K ctx), Hermes 4 (26/08/2025; 14B Qwen3/Apache-2.0/41K ctx + 70B/405B Llama 3.1/131K ctx), Hermes 4.3 36B (03/12/2025, Seed-OSS, 512K ctx). Không có Hermes 5 tính tới 10/2026.
- **Hermes Agent** (khung agent riêng, MIT, v0.23.4 ngày 23/11/2026, github.com/NousResearch/hermes-agent): khung agent không khóa model, tự viết SKILL.md sau 5+ lần gọi công cụ, MEMORY.md + USER.md + tìm kiếm FTS5, 47 công cụ có sẵn, tối đa 3 subagent song song, MCP 2 chiều, cron, cổng nhắn tin (Telegram/Discord/Slack/WhatsApp/Signal/Email/Matrix/Teams — KHÔNG có Facebook native).

## 2. Kết luận khả thi trên VM nhỏ (đã kiểm chứng bằng số liệu)

- Chạy model Hermes local trên VM KHÔNG khả thi: RAM khả dụng 0,5–0,9 GB; model 3B nhỏ nhất ~2 GB, 8B 4,7 GB, 70B 40 GB, 405B 229 GB; Hermes Agent đòi context ≥64K, KV cache riêng ~4 GB cho 8B; CPU ~2,8 tok/s trên máy 4 vCPU/8 GB tương đương. Ổ cứng (146 GB trống) không phải nút thắt.
- Khả thi: cài khung làm bộ điều phối gọi model qua API. Giá API (OpenRouter, kiểm chứng 25/11/2026): Hermes 4 405B $1 vào / $3 ra mỗi 1M token; Hermes 3 70B $0,70/$0,70.
- Năng lực: mạnh ở gọi công cụ thường lệ/song song và xuất cấu trúc; yếu hơn rõ so với frontier ở suy luận khó/dài hạn (Artificial Analysis: Hermes 4 70B Intelligence 16,0 vs GPT-5 44,6; tau2-bench 22,5% vs 84,8%; TerminalBench-hard 4,5% vs 32,6%).

## 3. Ba quy trình mới thật sự so với đội bot hiện có

### (a) Vòng học khép kín — skill do agent tự viết

- Sau mỗi việc làm xong (thường sau 5+ lần gọi công cụ), agent tự viết/cập nhật SKILL.md thay vì soạn tay từng cái. Lệnh /learn soạn skill từ thư mục/tài liệu/hội thoại cũ.
- Áp dụng: sau việc nào từ 5 bước trở lên thì nộp nháp skill vào hàng chờ duyệt trong Chợ Skill; skill chỉ lên chợ sau khi user duyệt từng cái (thẻ duyệt là đơn vị đồng ý).
- Cơ chế tự cải tiến GEPA: agent tự đánh giá và vá skill theo kết quả thật.

### (b) Bộ nhớ bền qua các phiên

- MEMORY.md (~2.200 ký tự) + USER.md (~1.375 ký tự) nạp vào prompt hệ thống mỗi phiên; tìm kiếm toàn văn FTS5 qua mọi phiên cũ lưu trong SQLite.
- Áp dụng 3 lớp: (1) MEMORY.md/USER.md — danh tính shop, giá chốt, khách quen, chính sách; (2) kho ca sửa có cấu trúc (ngày, khách, thiết bị, triệu chứng, chẩn đoán, cách xử lý, linh kiện, tiền thu, bảo hành, mã đơn/phiếu, nguồn) — ô nào không có nguồn ghi CHƯA RÕ, không bịa; (3) tìm kiếm FTS5 tra lại ca tương tự trước khi báo giá/làm việc.
- Luật báo giá: mọi giá trích nguồn (đơn/phiếu/lời user), không báo giá từ trí nhớ mơ hồ.

### (c) Khung không khóa model

- Đổi model theo từng việc bằng cấu hình (Hermes → Claude → GPT) mà không dựng lại bot; skill/prompt viết độc lập với model.
- Bảng định tuyến (dựa trên benchmark thật): việc thường lệ/soạn nháp/quét → nhóm rẻ (Hermes); suy luận khó/khách hàng/khiếu nại → nhóm mạnh (Claude/GPT, tau2-bench 84,8% vs 22,5%).
- Không mua credits, không đổi nền tảng khi đổi model.

## 4. Lan can an toàn học từ Hermes (áp dụng cho hệ thống hiện có)

- Chế độ duyệt: smart/manual/off; không trả lời = từ chối sau 300 giây (fail-closed).
- Danh sách cấm cứng không ghi đè được kể cả chế độ YOLO (vd `rm -rf /`).
- Cấm ghi file vào ~/.ssh, ~/.aws, .env; che mật khẩu trong log; giới hạn thư mục được ghi (write-safe-root).
- Checkpoint/rollback trước thao tác phá hoại; chạy cron không người giám sát thì lệnh nguy hiểm mặc định bị chặn.
- Áp dụng vào hệ thống hiện có: thẻ duyệt từng cái là đơn vị đồng ý; không đăng Facebook, không nhắn khách, không chuyển/tiêu tiền thật nếu chưa duyệt từng mục.

## 5. Lộ trình áp dụng (4 giai đoạn: làm trước — đo — mới tự động hóa)

1. Đo trước: ghi lại hiện trạng (số skill, thời gian làm việc, lỗi).
2. Làm tay có kiểm chứng: áp 3 quy trình ở quy mô nhỏ, user duyệt từng cái.
3. Đo lại: so sánh với baseline.
4. Mới tự động hóa phần nào đã chứng minh được.

## 6. Ví dụ đã làm thật (HomeTechVN, 28/11/2026)

- Không cài Hermes Agent; dựng 2 trang kế hoạch (nghiên cứu + áp dụng quy trình lên hệ thống hiện có).
- Kho ca sửa: file hạt giống 8 ca thật của shop, nhập vào kho theo cấu trúc chuẩn; user duyệt 2 đề xuất (Mạnh 300.000đ + hẹn trả 29/11; Happy EDU "8" = 8 camera).
- Quy tắc làm việc: đề xuất giải pháp + hướng giải quyết trước, user chỉ tích chọn đồng ý hoặc sửa rất ít, sửa xong vẫn phải tích.

## 7. Điểm chưa kiểm chứng

- Hermes 4 70B trên OpenRouter còn provider hay không (nguồn tháng 11 mâu thuẫn nhau).
- Giá Nous Portal (chỉ có nguồn thứ cấp).
- Footprint RAM thực tế của khung Hermes Agent (chưa cài nên chưa đo).
- Không có tích hợp Facebook sẵn — cần tự làm qua Graph API/MCP/trình duyệt.
