# 2. Bộ AI Skills dùng trong bài tập lớn

Skill là một file `SKILL.md` theo chuẩn Agent Skills, hướng dẫn AI agent làm một việc cụ thể theo đúng quy trình và định dạng đầu ra. Bộ skill của nhóm gồm 2 phần:

1. **4 skill nhóm tự viết** cho Let's Do It! Vietnam, nằm ngay trong thư mục này.
2. **Skill tham khảo** chọn từ bộ [marketingskills](https://github.com/coreyhaines31/marketingskills) (giấy phép MIT), dùng làm nền cho agent.

## 2.1. Skill nhóm tự viết

| Skill | Việc skill làm | Dùng ở | Dữ liệu dùng |
|---|---|---|---|
| [ldivn-threads-post](ldivn-threads-post/SKILL.md) | Viết một bài Threads thu hút, đúng tiêu chuẩn cộng đồng, tự đếm ký tự | Nhánh ① Soạn bài của AI Agent | 3 bài hiệu quả nhất gần đây, Wikipedia tiếng Việt |
| [ldivn-threads-reply](ldivn-threads-reply/SKILL.md) | Soạn câu trả lời bình luận, bỏ qua spam và bình luận tiêu cực | Nhánh ④ Bình luận | Bình luận mới qua Threads API |
| [ldivn-kpi-report](ldivn-kpi-report/SKILL.md) | Tính KPI tuần, xếp hạng bài, nhận xét và đề xuất | Nhánh ⑤ Báo cáo | Threads Insights (tuần đầu: 38 bài, 2.770 lượt xem) |
| [ldivn-web-edit](ldivn-web-edit/SKILL.md) | Sửa nội dung, SEO on-page và bố cục Elementor theo góp ý | Website đối tác | Bảng góp ý của đối tác, dữ liệu 43 trang website |

Prompt tương ứng với từng skill xem ở [1_AI_Prompt_Engineering](../1_AI_Prompt_Engineering/README.md).

## 2.2. Skill tham khảo từ marketingskills

Bộ gốc có 51 skill, phần lớn dành cho doanh nghiệp bán hàng (pricing, paywall, cold-email, churn…). Let's Do It! Vietnam là tổ chức phi lợi nhuận, cần tình nguyện viên và đối tác chứ không bán sản phẩm, nên nhóm chỉ chọn các skill hợp với 2 việc: nội dung mạng xã hội và website.

### Marketing Agent cho website (10 skill)

10 skill này được lưu trong repo tại [.claude/skills/](../../.claude/skills/). Mọi skill đọc hồ sơ thương hiệu [product-marketing.md](../../.claude/product-marketing.md) trước khi làm việc. Kết quả chạy trên dữ liệu thật nằm trong repo [letdivn-ai-agent](https://github.com/duattn2005-arch/letdivn-ai-agent).

| # | Skill | Việc làm | Kết quả |
|---|---|---|---|
| 1 | [seo-audit](../../.claude/skills/seo-audit/SKILL.md) | Kiểm tra SEO 43 trang | [01-seo-audit.md](https://github.com/duattn2005-arch/letdivn-ai-agent/blob/main/outputs/01-seo-audit.md) |
| 2 | [site-architecture](../../.claude/skills/site-architecture/SKILL.md) | Cấu trúc menu, URL | [02-site-architecture.md](https://github.com/duattn2005-arch/letdivn-ai-agent/blob/main/outputs/02-site-architecture.md) |
| 3 | [schema](../../.claude/skills/schema/SKILL.md) | Dữ liệu có cấu trúc NGO, Event, NewsArticle | [03-schema.md](https://github.com/duattn2005-arch/letdivn-ai-agent/blob/main/outputs/03-schema.md) |
| 4 | [ai-seo](../../.claude/skills/ai-seo/SKILL.md) | Được ChatGPT/Gemini trích dẫn, llms.txt | [04-ai-seo.md](https://github.com/duattn2005-arch/letdivn-ai-agent/blob/main/outputs/04-ai-seo.md) |
| 5 | [cro](../../.claude/skills/cro/SKILL.md) | Tăng đăng ký tình nguyện viên trang Join Us | [05-cro-join-us.md](https://github.com/duattn2005-arch/letdivn-ai-agent/blob/main/outputs/05-cro-join-us.md) |
| 6 | [product-marketing](../../.claude/skills/product-marketing/SKILL.md) | Hồ sơ thương hiệu, nền cho mọi skill | [product-marketing.md](../../.claude/product-marketing.md) |
| 7 | [content-strategy](../../.claude/skills/content-strategy/SKILL.md) | Content pillar, chấm điểm chủ đề, lịch 60/30/10 | [06-content-strategy.md](https://github.com/duattn2005-arch/letdivn-ai-agent/blob/main/outputs/06-content-strategy.md) |
| 8 | [copywriting](../../.claude/skills/copywriting/SKILL.md) | Title, meta description, hero trang chủ | [07-copywriting.md](https://github.com/duattn2005-arch/letdivn-ai-agent/blob/main/outputs/07-copywriting.md) |
| 9 | [social](../../.claude/skills/social/SKILL.md) | Biến một bài web thành post Facebook, Instagram, TikTok | [08-social.md](https://github.com/duattn2005-arch/letdivn-ai-agent/blob/main/outputs/08-social.md) |
| 10 | [public-relations](../../.claude/skills/public-relations/SKILL.md) | Thông cáo báo chí, email gửi phóng viên | [09-public-relations.md](https://github.com/duattn2005-arch/letdivn-ai-agent/blob/main/outputs/09-public-relations.md) |

### Skill làm nền cho AI Agent Threads

Ngoài các skill trên, nhóm tham khảo thêm các skill sau khi viết prompt và skill cho Threads. Các skill này không lưu trong repo; xem bản gốc tại [marketingskills](https://github.com/coreyhaines31/marketingskills).

| Skill | Dùng cho | Cách áp dụng trong dự án |
|---|---|---|
| social | Threads | Quy tắc viết bài: hook, độ dài, nhịp đăng 3 bài/ngày |
| content-strategy | Threads | 10 chủ đề × 7 hình thức; tỉ lệ sự thật thú vị 60%, đời thường 40% |
| copywriting | Threads, Web | Viết System prompt (Prompt 1) và nội dung trang web |
| copy-editing | Threads, Web | Quy trình tự rà lỗi của Agent, sửa nội dung trang theo góp ý |
| marketing-psychology | Threads | Hook tò mò trung thực, câu hỏi mở, tránh câu mồi tương tác |
| community-marketing | Threads | Tự trả lời bình luận (Prompt 7), nuôi cộng đồng |
| image | Threads | Chọn ảnh Wikimedia bản quyền tự do hoặc tạo ảnh AI |
| analytics | Threads | Chỉ số, điểm tương tác, báo cáo KPI tuần |
| marketing-loops | Threads | Vòng lặp tự động: đăng → đo → học từ bài tốt → viết tiếp |

## 2.3. Tài liệu thầy gửi và cách nhóm áp dụng

| Tài liệu | Là gì | Nhóm áp dụng |
|---|---|---|
| n8n | Nền tảng tự động hoá, xây AI agent | Đã dùng: toàn bộ workflow Threads AI Agent |
| marketingskills | Bộ skill marketing cho AI agent | Đã dùng: chọn skill làm nền, viết 4 skill riêng |
| marketingskills (bản fork) | Cùng bộ skill, đóng gói sẵn file .skill để tải lên Claude | Tham khảo cách đóng gói skill để nộp |
| agency-agents | Thư viện "nhân sự AI" theo phòng ban | Có Social Media Strategist, Content Creator, TikTok Strategist nhưng chưa có agent riêng cho Threads, nên nhóm tự viết prompt; TikTok Strategist là hướng mở rộng cho kênh TikTok |
| Bài HBS về Willingness to Pay | Mô hình "value stick" | Với kênh phi lợi nhuận, "giá" người xem trả là thời gian và sự chú ý, nên mỗi bài phải đem lại một điều thú vị hoặc một mẹo làm được ngay |
| Looker Studio | Công cụ dashboard | Đã dùng: dựng báo cáo số liệu Website, Threads, Facebook, TikTok ([4_Bao_cao_so_lieu](../4_Bao_cao_so_lieu/SO_LIEU_CAC_KENH.md)) |
| claude-ads | Skill kiểm tra tài khoản quảng cáo trả phí | Không dùng: dự án chỉ làm nội dung tự nhiên, không có ngân sách quảng cáo |
| claude-team-dashboard | Bảng theo dõi nhóm agent của Claude Code | Không dùng: nhóm xây agent trên n8n |
| Whiteboard, Canva Whiteboard, FigJam | Bảng trắng làm việc nhóm | Tuỳ chọn cho việc họp nhóm lên ý tưởng chủ đề |
