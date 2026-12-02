# Prompt cho website letsdoitvietnam.org

Website của đối tác chạy WordPress + Elementor. Nhóm không đăng bài lên web mà sửa trang theo góp ý của đối tác, kiểm tra SEO và tối ưu trang đăng ký tình nguyện viên. Prompt chia làm 2 nhóm:

- **A. Prompt sửa website (W1–W5):** dùng trực tiếp khi xử lý góp ý của đối tác.
- **B. Prompt cho Marketing Agent:** agent gồm 10 skill, đọc dữ liệu thật của website và mạng xã hội. Mã nguồn agent: [letdivn-ai-agent](https://github.com/duattn2005-arch/letdivn-ai-agent).

Mã nguồn website nằm trong [LetDIVN-main/](../../LetDIVN-main/), theme và plugin WordPress nằm trong [wordpress-plugins/](../../wordpress-plugins/).

---

## A. Prompt sửa website

Các prompt dưới đây là mẫu. Phần trong `{…}` được thay bằng tên trang và góp ý thật mà nhóm xử lý.

### W1 – Viết lại nội dung trang theo góp ý

```text
Bạn là biên tập viên website của Let's Do It! Vietnam (letsdoitvietnam.org), tổ chức tình nguyện vì môi trường. Đây là nội dung hiện tại của trang {tên trang}:
"""{dán nội dung}"""
Góp ý của đối tác: {dán góp ý}.
Hãy viết lại đúng phần được góp ý, giữ nguyên thông tin sự thật (tên, ngày, số liệu), giọng thân thiện, rõ ràng cho người trẻ 18-30 tuổi. Không thêm thông tin không có trong nội dung gốc. Trả về: (1) nội dung mới, (2) bảng so sánh trước/sau, (3) lý do sửa.
```

### W2 – SEO on-page cho một trang

```text
Với trang {URL} có nội dung sau: """{nội dung}""", từ khoá chính {từ khoá}. Đề xuất: SEO title (≤ 60 ký tự), meta description (≤ 155 ký tự), cấu trúc H1-H2-H3, alt text cho từng ảnh {danh sách ảnh}, 2-3 liên kết nội bộ nên thêm. Trình bày dạng bảng để nhập thẳng vào Rank Math/Yoast trên WordPress.
```

### W3 – Chỉnh bố cục Elementor

```text
Trang {tên trang} đang dựng bằng Elementor với các section: {liệt kê}. Vấn đề: {mô tả, ví dụ "nút đăng ký bị khuất trên điện thoại"}. Hướng dẫn từng bước trong Elementor để sửa (widget nào, tab Content/Style/Advanced, giá trị cụ thể cho desktop/tablet/mobile). Không dùng code tuỳ chỉnh nếu Elementor làm được.
```

### W4 – Xử lý hàng loạt góp ý từ bảng tính

```text
Dưới đây là bảng góp ý của đối tác (cột: trang, vị trí, góp ý, mức độ ưu tiên): {dán bảng}. Phân loại từng góp ý thành: Nội dung / Giao diện / SEO / Lỗi kỹ thuật; ước lượng thời gian; sắp xếp theo ưu tiên; với góp ý nội dung thì viết sẵn bản sửa. Trả về bảng để dán lại vào Google Sheet.
```

### W5 – Kiểm tra sau khi sửa

```text
So sánh nội dung trang trước và sau khi sửa: """{trước}""" / """{sau}""". Kiểm tra: lỗi chính tả, thông tin bị thay đổi ngoài ý muốn, liên kết hỏng, SEO title/meta đúng độ dài, giọng văn thống nhất. Liệt kê lỗi theo mức độ: Nghiêm trọng / Cần sửa / Gợi ý.
```

| Kỹ thuật | Prompt | Mục đích |
|---|---|---|
| Gán vai trò + bối cảnh tổ chức | W1 | Giữ giọng và thông tin đúng của Let's Do It! Vietnam |
| Phân tách dữ liệu bằng `"""` | W1, W2, W5 | Mô hình không nhầm nội dung trang với chỉ dẫn |
| Ràng buộc định lượng | W2 (≤ 60 / ≤ 155 ký tự) | Đúng giới hạn hiển thị trên Google |
| Định dạng đầu ra dùng được ngay | W2, W4 (bảng) | Dán thẳng vào Rank Math/Yoast, Google Sheet |
| Chống bịa đặt | W1 ("không thêm thông tin không có trong nội dung gốc") | Không sai lệch thông tin của đối tác |
| Tự kiểm tra (self-review) | W5 | Bắt lỗi trước khi đưa lên web |

---

## B. Prompt cho Marketing Agent

Agent dùng 10 skill trong bộ [marketingskills](https://github.com/coreyhaines31/marketingskills), xem chi tiết ở [2_Bo_AI_Skills](../2_Bo_AI_Skills/README.md). Mọi skill đều đọc hồ sơ thương hiệu [product-marketing.md](../../.claude/product-marketing.md) trước khi làm việc.

- **Trên Claude Code, Antigravity hoặc Cursor:** agent đọc thẳng thư mục skill, gọi bằng câu lệnh như "Dùng skill seo-audit kiểm tra các trang trong data/web/pages.csv".
- **Trên ChatGPT:** ChatGPT không đọc được code website, nên chỉ dùng các skill nội dung. Cài đặt bằng một Project như dưới đây.

### Prompt nền (ô Instructions của ChatGPT Project)

```text
Bạn là chuyên gia content marketing cho Let's Do It Vietnam. Luôn đọc file product-marketing.md trong Nguồn trước khi trả lời: đó là hồ sơ thương hiệu (sứ mệnh, đối tượng, giọng văn, số liệu). Khi được yêu cầu một việc, tìm file skill tương ứng trong Nguồn (content-strategy.md, copywriting.md, social.md, public-relations.md) và làm đúng quy trình, đúng định dạng đầu ra trong file đó.
Không bịa số liệu. Chỗ thiếu số liệu thì để [ô trống] và nhắc tôi xác nhận.
Website viết tiếng Anh; mạng xã hội cho người Việt viết tiếng Việt.
```

### Prompt theo từng skill

**content-strategy**
```text
Dùng skill content-strategy. Dữ liệu bài viết website: [dán posts.csv]. Dữ liệu mạng xã hội: [dán social-report.md]. Đề xuất 4 content pillar, chấm điểm 8 chủ đề ưu tiên theo khung 40/30/20/10, và lập lịch 4 tuần theo tỷ lệ 60/30/10.
```

**copywriting**
```text
Dùng skill copywriting. Viết lại title (≤ 60 ký tự) và meta description (≤ 155 ký tự) cho các trang sau: [dán các dòng trong pages.csv].
```

**social**
```text
Dùng skill social. Từ bài viết sau, tạo 1 post Facebook, 1 carousel Instagram 5 ảnh và 1 kịch bản TikTok 30 giây. Giờ đăng chọn theo social-report.md. Bài viết: [dán bài]
```

**public-relations**
```text
Dùng skill public-relations. Viết thông cáo báo chí và email ngắn gửi phóng viên môi trường về sự kiện: [tên, ngày, địa điểm, số người, số kg rác, đối tác, trích lời].
```

### Phát hiện khi agent chạy trên dữ liệu website (27/10/2026)

Agent tải 43 trang và 25 bài viết của letsdoitvietnam.org rồi chạy skill `seo-audit`:

- 0/43 trang có meta description; 0/43 trang có og:image (ảnh hiện khi chia sẻ lên Facebook).
- 434/451 ảnh thiếu alt; 15 trang không có H1.
- 25/25 bài viết nằm trong mục "Uncategorized"; 18/25 bài dưới 300 từ.
- Khoảng 5 tháng liền (04–08/2026) không có bài mới.
- Trang Join Us chỉ có 1 địa điểm và không có form ngay trên trang.

Kết quả đầy đủ của từng skill nằm trong thư mục [outputs/](https://github.com/duattn2005-arch/letdivn-ai-agent/tree/main/outputs) của repo agent.
