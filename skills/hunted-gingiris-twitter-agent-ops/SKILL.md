---
name: "gingiris-twitter-agent-ops"
description: "Skill vận hành mạng xã hội X/Twitter (và thích ứng đa nền tảng) theo hướng có bằng chứng: lấy tư liệu từ nguồn gốc, hiệu chuẩn giọng văn, chọn dạng bài đơn hoặc thread, soạn thảo để tác giả duyệt, chỉ…"
group: "Kinh doanh & Marketing"
field: "Vận hành mạng xã hội"
job: "Vận hành tài khoản X/Twitter bằng AI có bằng chứng: soạn thảo theo giọng tác giả, kiểm tra trước khi đăng, đọc lại sau khi đăng và tổng kết theo số liệu."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/Gingiris/gingiris-twitter-agent-ops/resolve/main/SKILL.md"
origin: "hunted"
market_id: 713
vault_id: 713
status: live
has_content: true
---

# gingiris-twitter-agent-ops

## Công việc

Vận hành tài khoản X/Twitter bằng AI có bằng chứng: soạn thảo theo giọng tác giả, kiểm tra trước khi đăng, đọc lại sau khi đăng và tổng kết theo số liệu.

## Mô tả

Skill vận hành mạng xã hội X/Twitter (và thích ứng đa nền tảng) theo hướng có bằng chứng: lấy tư liệu từ nguồn gốc, hiệu chuẩn giọng văn, chọn dạng bài đơn hoặc thread, soạn thảo để tác giả duyệt, chỉ đăng trong phạm vi đã được ủy quyền, kiểm tra lại trạng thái/link công khai sau khi đăng, và tổng kết theo số liệu (lượt xem, tương tác, click) với mẫu số và cửa sổ thời gian rõ ràng. Phân biệt rạch ròi bản nháp, đã lên lịch, đã gửi, thất bại và chưa rõ; không lấy kinh nghiệm lịch sử làm quy tắc chung của nền tảng; không tự tạo lịch giám sát/thông báo nếu người dùng không yêu cầu.

## Điểm mạnh

- Quy trình đăng bài có kiểm tra trước (tài khoản, bản duyệt, phạm vi, trùng lặp) và đọc lại sau (ID, link công khai, media) thay vì tin log
- Số liệu tổng kết có mẫu số và cửa sổ thời gian rõ ràng, báo cáo độ không chắc chắn khi mẫu nhỏ
- Sổ ledger theo dõi trạng thái từng bài, phân biệt thiếu dữ liệu với số 0

## Từ khóa

gingiris-twitter-agent-ops, Twitter, X, social media, vận hành mạng xã hội, content planning, đăng bài

## Đầu vào

Tài liệu nguồn/bài mẫu của tác giả, tài khoản + múi giờ + nhịp đăng đã duyệt, mục tiêu và định dạng mong muốn (bài đơn/thread), quyền đăng bài đã được ủy quyền.

## Đầu ra

Bản nháp bài đăng/thread kèm ghi chú nguồn và điểm chưa chắc chắn; hoặc bài đã đăng được xác minh (ID, link công khai); sổ ledger trạng thái và báo cáo tổng kết theo số liệu.

## Giới hạn

Chỉ đăng trong phạm vi đã được ủy quyền, secret chỉ lưu trong credential store, không đưa vào bản nháp; cần kiểm tra tài liệu nền tảng và connector hiện tại thay vì sao chép endpoint cũ; cộng đồng/gói tài liệu trả phí (599 CNY) là tùy chọn, không cần để dùng skill; bản 2.3.1; giấy phép MIT; thuộc hệ sinh thái Hugging Face.

## Nguồn

https://huggingface.co/datasets/Gingiris/gingiris-twitter-agent-ops/resolve/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 12/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (7893 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
