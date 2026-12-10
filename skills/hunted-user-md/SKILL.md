---
name: "user-md"
description: "Skill kỷ luật hồ sơ người dùng bằng file Markdown: USER.md 5 mục (Who I am, How I work, Our relationship, What I'm up to, Learned by your agent) + USER.local.md (gitignored) cho thông tin chỉ đúng trê…"
group: "Kỹ thuật & Code"
field: "Quy trình & kỷ luật agent"
job: "Giữ hiểu biết của AI về người dùng trong file USER.md do chính người dùng sở hữu, có 2 làn viết tay và agent-ghi-chép kèm dấu vết."
region: "Toàn cầu"
language: "en"
source_url: "https://huggingface.co/datasets/LucioLiu/user-md/resolve/main/SKILL.md"
origin: "hunted"
market_id: 710
vault_id: 710
status: live
has_content: true
---

# user-md

## Công việc

Giữ hiểu biết của AI về người dùng trong file USER.md do chính người dùng sở hữu, có 2 làn viết tay và agent-ghi-chép kèm dấu vết.

## Mô tả

Skill kỷ luật hồ sơ người dùng bằng file Markdown: USER.md 5 mục (Who I am, How I work, Our relationship, What I'm up to, Learned by your agent) + USER.local.md (gitignored) cho thông tin chỉ đúng trên một máy, và file tràn user/*.md khi quá dài. Làn viết tay thuộc về người dùng — agent chỉ được gợi ý sửa, không tự viết lại; làn agent-ghi-chép chỉ thêm vào (append-only), mỗi mục có ngày, nguồn và nhãn chưa xác minh nếu chỉ quan sát một lần, chỉ chuyển lên làn viết tay khi người dùng xác nhận. Tuyệt đối không bịa thông tin, không ghi mật khẩu/API key, phải rà soát thủ công trước khi đẩy USER.md lên repo công khai.

## Điểm mạnh

- Hồ sơ người dùng thuộc về người dùng: file Markdown thường, mang theo khi chuyển thư mục/máy/công cụ
- Hai làn tách bạch chống agent tự ý viết lại ý người dùng, mọi thay đổi đều để lại dấu vết
- Quy tắc định tuyến 3 dòng rõ ràng: thông tin nào hết đúng khi đổi máy/dự án/vai trò thì không vào USER.md chính

## Từ khóa

user-md, USER.md, user profile, hồ sơ người dùng, personalization, cá nhân hóa

## Đầu vào

Sở thích, phong cách làm việc, quyết định và phản hồi của người dùng qua các phiên; template USER.md/USER.local.md kèm theo skill.

## Đầu ra

Bộ file USER.md (5 mục) + USER.local.md (gitignored) + file tràn user/*.md, với làn agent-ghi-chép có ngày, nguồn và nhãn độ tin cậy; đề xuất nâng cấp mục lên làn viết tay khi đủ ngưỡng.

## Giới hạn

Chỉ là kỷ luật hồ sơ, không kèm hệ thống bộ nhớ/runtime tự động; file references viết bằng tiếng Trung; USER.local.md bắt buộc gitignore, không commit; USER.md chứa PII nên phải rà soát trước khi công khai; bản 1.1.0; giấy phép PolyForm Noncommercial 1.0.0 (chỉ dùng phi thương mại); thuộc hệ sinh thái Hugging Face.

## Nguồn

https://huggingface.co/datasets/LucioLiu/user-md/resolve/main/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 10/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (13417 ký tự, kéo ngày 2026-12-01) — xem file source.md cùng thư mục.
