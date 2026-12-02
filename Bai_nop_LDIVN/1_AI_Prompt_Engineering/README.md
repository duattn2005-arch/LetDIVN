# 1. AI Prompt Engineering

Bộ prompt nhóm dùng để xây AI Agent đăng bài Threads và để sửa, tối ưu website letsdoitvietnam.org.

| File | Nội dung |
|---|---|
| [1_Prompt_AI_Agent_Threads.md](1_Prompt_AI_Agent_Threads.md) | 7 prompt của AI Agent trên n8n: soạn bài, user prompt động, tự kiểm tra (ReAct), ngữ cảnh động, sự thật từ Wikipedia, chuỗi bài, trả lời bình luận; kèm kiểm thử và KPI |
| [2_Prompt_Website.md](2_Prompt_Website.md) | 5 prompt sửa website WordPress (W1–W5) và các prompt dùng Marketing Agent 10 skill |
| [Bo_Prompt_AI_Agent_LDIVN.docx](Bo_Prompt_AI_Agent_LDIVN.docx) | Bản Word gốc của tài liệu prompt |

## Các kỹ thuật prompt đã dùng

| Kỹ thuật | Áp dụng ở | Tác dụng |
|---|---|---|
| Gán vai trò (role prompting) | Prompt 1, 6, 7, W1 | Giữ đúng giọng thương hiệu |
| Ràng buộc phủ định | Prompt 1, 6, 7 | Tránh câu sáo, câu mồi tương tác, nội dung vi phạm tiêu chuẩn của Meta |
| Giới hạn định lượng | Prompt 1, 6, 7, W2 | Đúng độ dài của Threads và của SEO title/meta |
| Biến động trong prompt | Prompt 2, 4 | 70 tổ hợp chủ đề × hình thức, không lặp bài |
| ReAct + công cụ | Prompt 3 | Agent tự đếm ký tự và tự sửa bài |
| Few-shot động | Prompt 4 | Học cách viết từ 3 bài hiệu quả nhất gần đây |
| Grounding (neo dữ kiện) | Prompt 5 | Chỉ dùng số liệu có trong Wikipedia, không bịa |
| Đầu ra có cấu trúc (JSON, bảng) | Prompt 6, W2, W4 | Workflow và người dùng xử lý ngay, không phải sửa tay |
| Lọc đầu vào (trả về SKIP) | Prompt 7 | Bỏ qua bình luận spam, khiêu khích hoặc chính trị |
| Tự kiểm tra (self-review) | Prompt 1, W5 | Tự rà lỗi trước khi đăng |

## Kết quả đo được

Kỳ báo cáo 25/08 – 22/11/2026, lấy từ báo cáo Looker Studio đã gửi thầy. Số liệu đầy đủ xem ở [4_Bao_cao_so_lieu](../4_Bao_cao_so_lieu/SO_LIEU_CAC_KENH.md).

**Threads (kênh do AI Agent đăng bài)**

| Chỉ số | Giá trị |
|---|---|
| Lượt xem | 8.065 |
| Người xem | 6.019 (6.002 người chưa theo dõi trang) |
| Lượt tương tác | 290 |
| Người theo dõi mới | 9 |
| Tuần đầu chạy Agent (7/11–14/11) | 38 bài, 2.770 lượt xem |

**Traffic từ Threads về website**

| Nguồn | Phiên | Tỷ lệ tương tác | Thời gian trung bình |
|---|---|---|---|
| Threads | 94 | 55,32% | 06:35 |
| Facebook | 212 | 52,83% | 05:27 |
| (direct) | 210 | 45,24% | 02:42 |
| google | 59 | 52,54% | 02:34 |

So với các nguồn khác, người vào web từ Threads ở lại lâu nhất (6 phút 35 giây) và có tỷ lệ tương tác cao hơn Facebook, direct và google.

**Website**

672 người dùng, tỷ lệ tương tác 51,16%. Luồng đăng ký tình nguyện: trang chủ 430 → /volunteer 132 → form đăng ký 24 người dùng.

## Điều chỉnh prompt từ số liệu

| Số liệu | Đề xuất cho prompt |
|---|---|
| Người xem Threads đông nhất 13:00–19:00 thứ 7 và chủ nhật; khung giờ hiện tại là 7:30, 12:00, 19:30 | Thêm khung giờ đăng chiều cuối tuần |
| 99,7% người xem chưa theo dõi trang (6.002/6.019) | Kết bài bằng câu hỏi mở hoặc lý do để theo dõi trang, vẫn không dùng câu mồi tương tác |
| Người dùng vào từ Threads chủ yếu xem trang chủ và /volunteer; /cleanup-map ít người xem | Khi bài nói về tình nguyện, gợi ý tìm điểm dọn rác gần nhà |
| Người xem chủ yếu 25–34 tuổi (42,5%) và 18–24 tuổi (24,1%) | Giữ đối tượng "người trẻ 18–30" như hiện tại |
