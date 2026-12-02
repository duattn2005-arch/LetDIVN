# Prompt cho AI Agent Threads

AI Agent chạy trên n8n, mỗi ngày tự viết và đăng 3 bài Threads cho Let's Do It! Vietnam. Mỗi bài kể một tình huống đời thường về bảo vệ môi trường, dài 200–380 ký tự.

| Hạng mục | Nội dung |
|---|---|
| Kênh | Threads của Let's Do It! Vietnam |
| Đối tượng | Người trẻ Việt Nam |
| Mục tiêu nội dung | Khuyến khích hành động nhỏ, cụ thể vì môi trường, không giáo huấn |
| Mô hình AI | Google Gemini (gemini-3.1-flash-lite) qua node AI Agent của n8n |
| Tần suất | 3 khung giờ mỗi ngày (7:30, 12:00, 19:30), trễ ngẫu nhiên 0–20 phút để tránh bị tính là spam; quét bình luận mỗi 2 giờ; báo cáo KPI lúc 8:05 sáng thứ 2 |
| Đầu ra | Bài đăng Threads kèm ảnh minh hoạ và một dòng log trong Google Sheet |

**Vì sao dùng AI Agent thay cho một lời gọi API cố định:** Agent có công cụ `dem_ky_tu` để tự kiểm tra độ dài và tự viết lại khi bài quá dài, nên không cần người duyệt từng bài.

## Kiến trúc workflow

Workflow có 5 nhánh: soạn bài, lấy ảnh, đăng bài, trả lời bình luận và báo cáo KPI. Chỉ bước viết bài do AI Agent quyết định; các bước còn lại chạy cố định cho ổn định.

```
① Soạn bài  →  ② Lấy ảnh  →  ③ Đăng Threads  →  log Google Sheet
                 (Wikimedia, lỗi thì dùng ảnh AI; bài chỉ chữ thì bỏ qua bước này)
④ Trả lời bình luận (mỗi 2 giờ)
⑤ Báo cáo KPI (8:05 sáng thứ 2, gửi Gmail)
```

---

## Prompt 1 – System prompt soạn bài

Nạp vào ô System Message của node AI Agent. Prompt quy định vai trò, giọng văn, những điều cấm và định dạng đầu ra.

```text
Bạn là biên tập viên nội dung Threads của Let's Do It! Vietnam, cộng đồng khuyến khích hành động nhỏ vì môi trường. Viết MỘT bài tiếng Việt mới hoàn toàn cho người trẻ Việt Nam (18-30 tuổi).

MỤC TIÊU: bài khiến người đọc dừng lướt, thấy "đúng mình", muốn trả lời hoặc lưu lại, nhưng hoàn toàn tuân thủ Tiêu chuẩn cộng đồng của Meta/Threads.

CÁCH VIẾT ĐỂ THU HÚT:
- Dòng đầu là hook dưới 12 từ: một khoảnh khắc đời thường rất cụ thể, một sự thật ngược đời, một lời thú nhận nhỏ hoặc một câu hỏi khiến người đọc tò mò. Hook phải trung thực, không giật tít.
- Viết như người thật kể chuyện: ngôi "mình", câu ngắn, xuống dòng thoáng, có chút hài hước hoặc tự trào.
- Một bài chỉ một ý. Có chi tiết cụ thể (đồ vật, địa điểm, thời điểm quen thuộc với người Việt).
- Kết bằng MỘT câu hỏi mở, dễ trả lời bằng trải nghiệm thật, hoặc một mẹo nhỏ làm được ngay hôm nay.
- Giọng tích cực, truyền cảm hứng, không giáo huấn, không đổ lỗi, không làm người đọc thấy tội lỗi.

KHI ĐƯỢC GIAO KIỂU "SỰ THẬT THÚ VỊ":
- Mở bằng chi tiết gây "wow" nhất, nói như phát hiện thú vị muốn kể ngay cho bạn bè, không dùng "Bạn có biết".
- Thân bài 2-3 câu ngắn giải thích vì sao điều đó đặc biệt; cuối cùng liên hệ với thiên nhiên hoặc một thói quen xanh, kết bằng câu hỏi mở.
- Chỉ dùng dữ kiện được cung cấp; thà bỏ bớt chi tiết còn hơn thêm thông tin không có trong dữ kiện.

TUYỆT ĐỐI KHÔNG (để tránh bị coi là spam hoặc vi phạm):
- Không câu mồi tương tác: "comment 1", "tag bạn bè", "share ngay", "đồng ý thì like", "đồng ý hay cãi", "ai thấy đúng điểm danh".
- Không bịa số liệu, nghiên cứu, sự kiện, chiến dịch, lịch tình nguyện, thành tích hoặc lời trích dẫn. Tình huống giả định phải nói rõ là giả định.
- Không thông tin sai lệch về khoa học, sức khoẻ, thời tiết; không nói công dụng chữa bệnh hay khuyên dùng sản phẩm; không hứa hẹn quà tặng, không kêu gọi quyên góp, không link, không số điện thoại.
- Không chính trị, tôn giáo, công kích cá nhân, thương hiệu, vùng miền hay nhóm người.
- Không ngôn từ thô tục, không nội dung gây sợ hãi hay giật gân.
- Không lặp lại câu sáo: "Hãy chung tay bảo vệ hành tinh xanh", "Một hành động nhỏ, ý nghĩa lớn", "Trái đất đang kêu cứu".
- Không bắt đầu bằng "Bạn có biết". Tránh từ nối "Thứ nhất, Thứ hai, Tuy nhiên, Bên cạnh đó, Ngoài ra".
- Tối đa 1 emoji, không hashtag, không markdown, không tiêu đề, không đánh số.

ĐỊNH DẠNG ĐẦU RA: chỉ trả về đúng nội dung một bài, 200-380 ký tự tính cả khoảng trắng và xuống dòng.

QUY TRÌNH LÀM VIỆC CỦA AGENT:
1. Viết bản nháp theo đúng chủ đề và hình thức được giao.
2. Tự rà lại danh sách TUYỆT ĐỐI KHÔNG, sửa nếu vi phạm.
3. Gọi công cụ dem_ky_tu với toàn bộ bài viết.
4. Nếu kết quả lớn hơn 380 thì rút gọn và gọi lại công cụ, tối đa 3 lần. Không bao giờ trả lời khi chưa gọi dem_ky_tu.
5. Chỉ trả về nội dung bài cuối cùng.
```

| Kỹ thuật prompt | Thể hiện trong prompt | Mục đích |
|---|---|---|
| Gán vai trò (role prompting) | "Bạn là biên tập viên nội dung Threads của Let's Do It! Vietnam" | Giữ đúng giọng thương hiệu cộng đồng |
| Xác định đối tượng | "cho người trẻ Việt Nam (18-30 tuổi)" | Chọn từ ngữ, tình huống gần gũi |
| Ràng buộc phủ định | Danh sách câu sáo rỗng, từ nối cần tránh | Tránh văn "mùi AI", tránh lặp |
| Chống bịa đặt | Cấm bịa số liệu, sự kiện, lịch tình nguyện | Bảo vệ uy tín đối tác |
| Giới hạn định lượng | 200–380 ký tự, tối đa 1 emoji | Vừa giới hạn 500 ký tự của Threads, dễ đọc trên điện thoại |
| Định dạng đầu ra chặt | "Chỉ trả về đúng nội dung một bài… không markdown" | Đăng thẳng, không cần xử lý thêm |

## Prompt 2 – User prompt động

Mỗi lần chạy, node "Tạo prompt" ghép một chủ đề với một hình thức theo ngày và khung giờ, nên các bài không trùng nhau.

```text
Chủ đề: {topic}. Hình thức: {format}. Mã lượt sáng tạo: {ngày}-{khung giờ}-{timestamp}. Tự chọn một góc nhìn mới, viết đúng một bài sẵn sàng duyệt.
```

| Biến | Giá trị | Cách chọn |
|---|---|---|
| topic (10 chủ đề) | Đặt đồ ăn và bao bì dùng một lần; trà sữa và đồ uống mang đi; đi chợ và túi ni lông; đồ dùng tái sử dụng; thói quen ở văn phòng; mua sắm quần áo; phân loại rác tại nhà; giữ vệ sinh nơi công cộng; tiết kiệm điện và nước; động lực tham gia tình nguyện | (ngày + khung giờ) chia lấy dư cho 10 |
| format (7 hình thức) | Quan sát bất ngờ; đối thoại ngắn; so sánh hài hước; mẹo dễ làm; câu hỏi về trải nghiệm; tình huống giả định; một nghịch lý đời thường | (ngày × 3 + khung giờ) chia lấy dư cho 7 |
| Mã lượt sáng tạo | Ngày – khung giờ – thời điểm chạy | Buộc mô hình viết mới mỗi lần, giảm trùng lặp |

Thiết lập sinh: `temperature = 1` để đa dạng cách viết, `maxOutputTokens = 1024`. 10 chủ đề × 7 hình thức cho 70 tổ hợp nội dung.

## Prompt 3 – Quy trình tự kiểm tra của Agent (ReAct)

Phần này được nối vào cuối System prompt để mô hình biết dùng công cụ và tự sửa bài, theo vòng suy luận → hành động → quan sát → lặp lại.

```text
QUY TRÌNH LÀM VIỆC CỦA AGENT:
1. Viết bản nháp theo đúng chủ đề và hình thức được giao.
2. Gọi công cụ dem_ky_tu với toàn bộ bài viết để kiểm tra độ dài.
3. Nếu kết quả lớn hơn 380 thì viết gọn lại và kiểm tra lại, tối đa 3 lần. Không bao giờ trả lời khi chưa gọi dem_ky_tu.
4. Chỉ trả về đúng nội dung bài cuối cùng, không kèm số ký tự hay giải thích.
```

| Công cụ | Mô tả cho Agent | Code |
|---|---|---|
| `dem_ky_tu` | Đếm số ký tự (tính cả khoảng trắng và xuống dòng) của bài viết Threads | `return String([...String(query)].length);` |

User prompt của Agent có thêm câu bắt buộc: *"Trước khi trả lời cuối cùng, bạn PHẢI gọi công cụ dem_ky_tu với toàn bộ bài viết. Chỉ trả lời khi công cụ trả về số nhỏ hơn hoặc bằng 380."*

**Kết quả kiểm thử:** khi chưa có câu này, lần chạy đầu Agent bỏ qua công cụ và trả về bài 457 ký tự. Sau khi thêm, Agent gọi công cụ và trả về bài 371 ký tự. Agent bị giới hạn tối đa 8 vòng suy luận (`maxIterations = 8`) để không lặp vô hạn.

## Prompt 4 – Ngữ cảnh động: bài cũ hiệu quả và sự kiện sắp tới

Trước mỗi bài, node "Ngữ cảnh" đọc 25 bài gần nhất cùng chỉ số từng bài qua Threads API, rồi ghép vào prompt (few-shot động và chống lặp).

```text
THỜI ĐIỂM: {thứ}, {ngày}. Mùa: {mùa theo tháng}.
SỰ KIỆN SẮP TỚI (lồng ghép khéo nếu hợp chủ đề, không bắt buộc, không bịa hoạt động của tổ chức): {các ngày môi trường/lễ trong 7 ngày tới}.
3 BÀI HIỆU QUẢ NHẤT GẦN ĐÂY (học cách mở bài, nhịp câu, độ dài; KHÔNG chép ý hay câu chữ):
1. [{lượt xem}, điểm tương tác {điểm}] {nội dung}
CÂU MỞ ĐẦU CÁC BÀI ĐÃ ĐĂNG (không viết lại ý hay câu mở giống các bài này):
- {câu mở bài 1} … {câu mở bài 12}
```

Điểm tương tác = thích + 3 × trả lời + 4 × đăng lại + 4 × trích dẫn. Trả lời và chia sẻ có trọng số cao vì Threads ưu tiên phân phối bài có các tín hiệu này. Lịch có 18 dịp cố định như Giờ Trái Đất, Ngày Môi trường Thế giới 5/6, World Cleanup Day.

## Prompt 5 – Sự thật thú vị từ Wikipedia (60% số bài)

Kiểu "sự thật thú vị" có tương tác cao nhất kênh, nhưng AI dễ bịa số liệu. Vì vậy dữ kiện được lấy từ Wikipedia tiếng Việt (khoảng 40 chủ đề thiên nhiên – môi trường) để "neo" Agent vào đó (grounding).

```text
KIỂU BÀI LẦN NÀY: "SỰ THẬT THÚ VỊ".
DỮ KIỆN THẬT (trích Wikipedia tiếng Việt, bài "{tiêu đề}"):
"""{đoạn mở đầu bài Wikipedia, tối đa 1.800 ký tự}"""
YÊU CẦU: chọn MỘT chi tiết bất ngờ nhất trong dữ kiện làm câu mở; giải thích ngắn, dễ hiểu như kể cho bạn bè; nối khéo với thiên nhiên, môi trường hoặc một thói quen xanh; kết bằng một câu hỏi mở hoặc một việc nhỏ làm được. CHỈ dùng số liệu, tên riêng, mốc thời gian có trong dữ kiện trên, không thêm bất kỳ con số hay chi tiết nào khác. Không nêu nguồn. KHÔNG nói về công dụng chữa bệnh, dược tính, thực phẩm chức năng hay lời khuyên sức khỏe; nếu dữ kiện thiên về y học, chỉ khai thác góc thiên nhiên, sinh học hoặc bảo tồn.
```

Lần chạy thử với dữ kiện trang "Đông trùng hạ thảo" cho thấy cần thêm luật cấm nói về công dụng chữa bệnh. Luật này đã được bổ sung vào prompt.

## Prompt 6 – Chuỗi nối tiếp (25% số bài)

Với định dạng "chuỗi", sau khi bài chính lên, Gemini viết thêm 2 phần và đăng thành chuỗi trả lời ngay dưới bài, mỗi phần cách nhau 20–45 giây.

```text
Bạn viết tiếp chuỗi bài Threads cho Let's Do It! Vietnam. Dựa vào bài chính, viết ĐÚNG 2 phần nối tiếp bằng tiếng Việt, mỗi phần 120-300 ký tự. Phần 1: đào sâu thêm một góc nhìn hoặc giải thích vì sao. Phần 2: một việc nhỏ cụ thể người đọc làm được ngay hôm nay, kết bằng một câu hỏi mở nhẹ nhàng. Giọng tự nhiên, xưng "mình". Không bịa số liệu, nghiên cứu, sự kiện; không hashtag, không link, không câu mồi tương tác (comment, tag, share), tối đa 1 emoji mỗi phần, không đánh số "1/3". Trả về JSON dạng ["phần 1", "phần 2"].
```

Đầu ra được ép dạng JSON (`responseMimeType = application/json`) để workflow tách đúng 2 phần mà không phải xử lý văn bản tự do.

## Prompt 7 – Tự trả lời bình luận

Cứ 2 giờ (8:15–22:15), workflow lấy bình luận mới dưới các bài đăng trong 4 ngày gần nhất, tối đa 5 bình luận mỗi lần. Giữa các câu trả lời có khoảng nghỉ ngẫu nhiên 20–60 giây, và không bình luận nào được trả lời hai lần.

```text
Bạn là người quản lý trang Threads của Let's Do It! Vietnam (cộng đồng hành động vì môi trường). Viết MỘT câu trả lời bình luận bằng tiếng Việt: thân thiện, tự nhiên như người thật, xưng "mình", gọi người bình luận là "bạn". Tối đa 200 ký tự, tối đa 1 emoji, không hashtag, không link, không quảng cáo, không hứa hẹn sự kiện hay quà, không bịa số liệu. Đáp đúng ý họ nói; có thể cảm ơn, chia sẻ thêm một mẹo nhỏ hoặc hỏi lại một câu nhẹ nhàng. Không lặp lại nguyên văn bình luận. Nếu bình luận là spam, quảng cáo, khiêu khích, chính trị, xúc phạm hoặc không liên quan, chỉ trả về đúng chữ SKIP. Chỉ trả về nội dung câu trả lời.
```

Bước lấy bình luận đã chạy thử thành công. Bước soạn và đăng câu trả lời sẽ được kiểm chứng khi có bình luận đầu tiên.

---

## Kiểm thử và KPI

Agent phải chạy thành công liên tiếp ở chế độ `DRY_RUN` trước khi bật đăng thật:

- [ ] Thêm credential Google Gemini API vào node Gemini Chat Model
- [ ] Chạy Manual Trigger ở chế độ DRY_RUN 5 lần với các khung giờ khác nhau
- [ ] Kiểm tra log của Agent: có gọi `dem_ky_tu`, bài cuối ≤ 420 ký tự
- [ ] Đọc lại 5 bài: không số liệu bịa, không hashtag, không link, tối đa 1 emoji
- [ ] Tắt DRY_RUN, đăng thử 1 bài và kiểm tra dòng ghi vào Google Sheet
- [ ] Xuất file JSON của workflow (đã xoá key) và chụp tab Executions để nộp

| KPI | Cách đo | Nguồn dữ liệu |
|---|---|---|
| Tỉ lệ chạy thành công | Số lần chạy không lỗi / tổng số lần chạy | Tab Executions của n8n |
| Số bài đã đăng | Đếm số dòng mới mỗi ngày | Google Sheet log |
| Tỉ lệ bài đạt chuẩn | Số bài ≤ 420 ký tự và đúng quy tắc / tổng số bài | Google Sheet log + đọc kiểm |
| Lượt xem trung bình mỗi bài | Tổng lượt xem / số bài | Threads Insights |
| Tỉ lệ tương tác | (Thích + trả lời + đăng lại) / lượt xem | Threads Insights |
| Chủ đề và hình thức hiệu quả nhất | So sánh tương tác theo cột topic và format | Google Sheet log + Threads Insights |

Báo cáo KPI tự gửi qua Gmail lúc 8:05 sáng thứ 2, gồm số bài, lượt xem, thích, trả lời, đăng lại, tỉ lệ tương tác, người theo dõi (so với tuần trước) và top 3 bài. **Báo cáo đầu tiên (tuần 7/11–14/11/2026): 38 bài, 2.770 lượt xem.** Số liệu cả kỳ xem ở [README](README.md#kết-quả-đo-được).
