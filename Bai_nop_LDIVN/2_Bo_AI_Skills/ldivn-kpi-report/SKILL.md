---
name: ldivn-kpi-report
description: Tổng hợp và nhận xét KPI hằng tuần của kênh Threads Let's Do It! Vietnam từ số liệu Threads Insights. Dùng khi cần báo cáo tuần, so sánh với tuần trước hoặc đề xuất điều chỉnh nội dung.
---

# Báo cáo KPI Threads hằng tuần

## Đầu vào
- Số liệu 7 ngày gần nhất và 7 ngày trước đó: lượt xem, thích, trả lời, đăng lại, trích dẫn.
- Danh sách bài trong tuần kèm chỉ số từng bài, loại bài (ảnh, chữ, chuỗi) và kiểu nội dung (sự thật thú vị, đời thường).
- Số người theo dõi hiện tại.

## Công thức
- Tương tác = thích + trả lời + đăng lại + trích dẫn.
- Tỉ lệ tương tác = tương tác / lượt xem × 100%.
- Thay đổi so với tuần trước = (tuần này − tuần trước) / tuần trước × 100%.
- Điểm xếp hạng bài = thích + 3 × trả lời + 4 × đăng lại + 4 × trích dẫn.

## Quy trình
1. Tính các chỉ số tổng và phần trăm thay đổi. Tuần trước bằng 0 thì ghi "mới", không chia cho 0.
2. Xếp hạng bài theo điểm, lấy top 3.
3. So sánh trung bình lượt xem và tương tác theo loại bài và kiểu nội dung.
4. Viết 3 nhận xét ngắn: cái gì hiệu quả, cái gì kém, nên đổi gì tuần tới.
5. Chỉ dùng số có trong dữ liệu. Thiếu số liệu thì ghi "chưa có dữ liệu".

## Đầu ra
Email HTML gồm:
1. Bảng chỉ số: số bài, lượt xem, thích, trả lời, đăng lại, tỉ lệ tương tác, người theo dõi, cột so với tuần trước.
2. Top 3 bài nổi bật kèm link.
3. Ba nhận xét và một đề xuất hành động cho tuần tới.

## Lịch chạy
8:05 sáng thứ 2 hằng tuần, gửi qua Gmail.
