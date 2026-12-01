---
name: "bazzbasic-code"
description: "Skill tài liệu tham khảo ngôn ngữ BazzBasic (phiên bản 1.8, tác giả Kristian Virtanen, chỉ Windows x64 qua SDL2): quy tắc then chốt (biến kết thúc $, hằng kết thúc #, lần dùng đầu bắt buộc LET, hàm DE…"
group: "Kỹ thuật & Code"
field: "Công cụ lập trình"
job: "Tra cứu và viết code BazzBasic (.bas) đúng cú pháp: biến $, hằng #, DEF FN, đồ họa SDL2, file I/O, mạng và âm thanh."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/EkBass/BazzBasic-SKILL/resolve/main/SKILL.md"
origin: "hunted"
market_id: 711
vault_id: 711
status: live
has_content: true
---

# bazzbasic-code

## Công việc

Tra cứu và viết code BazzBasic (.bas) đúng cú pháp: biến $, hằng #, DEF FN, đồ họa SDL2, file I/O, mạng và âm thanh.

## Mô tả

Skill tài liệu tham khảo ngôn ngữ BazzBasic (phiên bản 1.8, tác giả Kristian Virtanen, chỉ Windows x64 qua SDL2): quy tắc then chốt (biến kết thúc $, hằng kết thúc #, lần dùng đầu bắt buộc LET, hàm DEF FN phải định nghĩa trước khi gọi và giá trị trả về bắt buộc phải dùng, không có TRY/CATCH, chia cho 0 trả 0 lặng lẽ), bảng lỗi AI thường mắc khi suy từ QBASIC/VB, cùng các file tham khảo theo lĩnh vực (graphics-sound, file-io, json-xml, network, mouse-gamepad, program-system, ide). Dành cho người mới và các thử nghiệm nhỏ, game đơn giản, quiz — không phải game engine hiệu năng cao.

## Điểm mạnh

- Bảng 'Common AI Mistakes' sửa trực tiếp các thói quen sai khi AI suy từ QBASIC/FreeBASIC/VB
- Tài liệu tham khảo chia theo lĩnh vực, đọc đúng file trước khi viết code ở lĩnh vực đó
- Quy tắc rõ ràng về hằng màu, handle ảnh/âm thanh và tối ưu vòng lặp đồ họa (SCREENLOCK, LINE thay CLS)

## Từ khóa

bazzbasic-code, BazzBasic, BASIC, .bas, SDL2, lập trình BASIC, game BASIC

## Đầu vào

Câu hỏi hoặc yêu cầu viết/gỡ lỗi/giải thích code BazzBasic (.bas); file tham khảo tương ứng trong references/.

## Đầu ra

Code BazzBasic đúng cú pháp (biến $, hằng #, DEF FN, nhãn [name]) kèm giải thích; hoặc câu trả lời 'tính năng này không có trong tài liệu' thay vì bịa.

## Giới hạn

Chỉ Windows x64 (SDL2 qua P/Invoke), không có Linux/macOS/trình duyệt/Android; không có TRY/CATCH hay số dòng; không kế thừa lặng lẽ quy ước QBASIC/FreeBASIC/VB; giấy phép MIT theo dataset card; thuộc hệ sinh thái Hugging Face.

## Nguồn

https://huggingface.co/datasets/EkBass/BazzBasic-SKILL/resolve/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 01/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (32638 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
