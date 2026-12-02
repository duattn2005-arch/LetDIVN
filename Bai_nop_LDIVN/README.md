# Bài nộp – AI Agent cho Let's Do It! Vietnam

AI Agent viết và đăng bài Threads tự động, cùng bộ prompt và skill để sửa và tối ưu website [letsdoitvietnam.org](https://letsdoitvietnam.org).

| Phần | Nội dung |
|---|---|
| [1. AI Prompt Engineering](1_AI_Prompt_Engineering/README.md) | Prompt dùng để xây AI Agent Threads (7 prompt) và để sửa website (W1–W5, Marketing Agent); các kỹ thuật prompt; kết quả đo được |
| [2. Bộ AI Skills](2_Bo_AI_Skills/README.md) | 4 skill nhóm tự viết, 10 skill của Marketing Agent, skill tham khảo cho Threads, tài liệu thầy gửi |
| [3. Workflow n8n](3_Workflow_n8n/README.md) | File workflow của AI Agent và cách chạy |
| [4. Báo cáo số liệu](4_Bao_cao_so_lieu/SO_LIEU_CAC_KENH.md) | Số liệu Website (Google Analytics), Threads, Facebook, TikTok kỳ 25/08 – 22/11/2026, kèm PDF báo cáo Looker Studio |

## Số liệu chính (25/08 – 22/11/2026)

| Kênh | Chỉ số |
|---|---|
| Website | 672 người dùng, tỷ lệ tương tác 51,16%, 7.276 sự kiện |
| Threads | 8.065 lượt xem, 6.019 người xem, 290 lượt tương tác |
| TikTok @vimotvietnamxanh | 8.440 lượt xem video, 402 lượt thích, 45 người theo dõi |
| Facebook fanpage | Bài tuyển tình nguyện viên World Cleanup Day chiếm 83,2% lượt xem |

## Cấu trúc thư mục

```
Bai_nop_LDIVN/
├── 1_AI_Prompt_Engineering/
│   ├── README.md                      Tổng quan, kỹ thuật, kết quả
│   ├── 1_Prompt_AI_Agent_Threads.md   7 prompt của AI Agent Threads
│   ├── 2_Prompt_Website.md            Prompt sửa website và Marketing Agent
│   └── Bo_Prompt_AI_Agent_LDIVN.docx  Bản Word gốc
├── 2_Bo_AI_Skills/
│   ├── README.md                      Danh sách skill và cách áp dụng
│   ├── ldivn-threads-post/SKILL.md
│   ├── ldivn-threads-reply/SKILL.md
│   ├── ldivn-kpi-report/SKILL.md
│   └── ldivn-web-edit/SKILL.md
├── 3_Workflow_n8n/
│   └── README.md
└── 4_Bao_cao_so_lieu/
    ├── SO_LIEU_CAC_KENH.md
    └── Lets_Do_It_Vietnam_Google_Analytics_Marketing_Website.pdf
```

Kênh Threads: https://www.threads.com/@vimotvietnamxanhtuoidep
