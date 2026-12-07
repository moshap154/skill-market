---
name: "naver-news-search"
description: "Skill tra cứu tin tức qua Naver Search Open API (news.json) đi qua k-skill-proxy, tổng hợp một cách thận trọng các tin mới nhất: tiêu đề bài báo, thời gian phát hành, link và tóm tắt. Người dùng không…"
group: "Dữ liệu & Phân tích"
field: "Tìm kiếm & Tin tức"
job: "Tìm tin tức mới nhất trên Naver qua Naver Search Open API, trả về tiêu đề, giờ đăng, link và tóm tắt."
region: "Hàn Quốc"
language: "ko"
source_url: "https://github.com/NomaDamas/k-skill/blob/main/naver-news-search/SKILL.md"
origin: "hunted"
market_id: 660
vault_id: 660
status: live
has_content: true
---

# naver-news-search

## Công việc

Tìm tin tức mới nhất trên Naver qua Naver Search Open API, trả về tiêu đề, giờ đăng, link và tóm tắt.

## Mô tả

Skill tra cứu tin tức qua Naver Search Open API (news.json) đi qua k-skill-proxy, tổng hợp một cách thận trọng các tin mới nhất: tiêu đề bài báo, thời gian phát hành, link và tóm tắt. Người dùng không cần tự xin API key riêng. Thuộc repo k-skill (NomaDamas), giấy phép MIT.

## Điểm mạnh

- Tin tức mới nhất từ Naver, nguồn tin lớn nhất Hàn Quốc
- Không cần người dùng tự xin Naver API key (đi qua k-skill-proxy)
- Trả về đầy đủ tiêu đề, giờ đăng, link và tóm tắt

## Từ khóa

네이버 뉴스, Naver News, tin tức Hàn Quốc, Naver Search API, tìm tin tức

## Đầu vào

Từ khóa hoặc chủ đề tin tức cần tìm

## Đầu ra

Danh sách tin tức Naver: tiêu đề, giờ phát hành, link bài và tóm tắt

## Giới hạn

Phụ thuộc Naver Search Open API qua k-skill-proxy; nội dung và thứ hạng tin do Naver quyết định; cần chạy qua CLI @nomadamas/k-skill

## Nguồn

https://github.com/NomaDamas/k-skill/blob/main/naver-news-search/SKILL.md

## Ghi chú

- Tình trạng link: Kiểm tra 07/12/2026: link nguồn mở được.
- Nội dung gốc đầy đủ đã lưu trong Kho Lưu Trữ (2439 ký tự, kéo ngày 2026-11-30) — xem file source.md cùng thư mục.
