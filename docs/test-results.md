# Kết quả thử nghiệm

[English](test-results.en.md) · **Tiếng Việt** · [Về README](../README.md)

Mọi phép thử dùng số liệu giả lập. Số lượt được ghi theo dạng "mắc lỗi / tổng số".

| Phép thử | Bản | Cách đọc bài |
| --- | --- | --- |
| [Có skill và hỏi thẳng AI](#có-skill-và-hỏi-thẳng-ai) | 1.16 | Một AI biết trước bên nào có skill |
| [Nối câu và thứ tự ý](#nối-câu-và-thứ-tự-ý) | 1.16 | Một AI biết trước phiên bản |
| [Đoạn hỏi việc nên làm](#đoạn-hỏi-việc-nên-làm) | 1.14 | Một AI biết trước phiên bản |
| [Viết mới từ bảng số liệu](#viết-mới-từ-bảng-số-liệu) | 1.12 | Ba AI chấm mù |
| [Viết lại bản nháp](#viết-lại-bản-nháp) | 1.12 | Ba AI chấm mù |

## Có skill và hỏi thẳng AI

Claude Opus 5.5 viết lại bản nháp du lịch trong README, ba lần với skill và ba lần không. Hai bên nhận cùng đề, cùng bảng.

| | Không skill | Bản 1.16 |
| --- | ---: | ---: |
| Tự thêm kiến nghị mà bản nháp không có | 3/3 | 0/3 |
| Độ dài, bản nháp 120 tiếng | 196, 204, 228 | 129, 138, 143 |
| Câu đầu trả lời câu hỏi của mục | 2/3 | 3/3 |

Cả sáu bài đều bỏ câu mở chung chung và từ nối sai của bản nháp.

## Nối câu và thứ tự ý

Claude Opus 5.5 làm sáu đề có cài sẵn lỗi liên kết: từ nối sai, ý bị đảo, "điều này" mơ hồ, một chỉ tiêu nhiều tên. Bản 1.15 là bản nội bộ ngay trước 1.16.

| | Bản 1.15 | Bản 1.16 |
| --- | ---: | ---: |
| Đoạn có "này", "đó" chỉ nhầm hoặc không rõ chỉ gì | 3/10 | 0/8 |
| Đoạn vốn đã mạch lạc được trả lại nguyên văn | 0/2 | 2/2 |

## Đoạn hỏi việc nên làm

Codex viết đoạn cho mười đề ngắn, một AI biết trước phiên bản đọc từng bài. Trong ba lượt thử cuối, cả 26 đoạn có đủ số liệu để nêu việc nên làm đều mở bằng việc đó, và 1/26 đoạn nhắc lại ở câu cuối. Trong 8 đoạn thiếu số quyết định, không đoạn nào chọn bừa. Antigravity chưa chạy với câu chữ cuối cùng.

## Viết mới từ bảng số liệu

So với không dùng skill. Sáu đề, mỗi đoạn 100–140 tiếng, 48 lượt mỗi bên. Hai bên nhận cùng đề, và bản skill đã cài sẵn trên máy được chặn.

| Số lượt mắc lỗi | Codex và Antigravity, không skill | 1.12 | Claude Code, không skill | 1.12 |
| --- | ---: | ---: | ---: | ---: |
| Thêm lời rào đón thừa | 33/36 | 3/36 | 12/12 | 2/12 |
| Nêu việc nên làm khi mục không hỏi | 11/36 | 1/36 | 0/12 | 0/12 |
| Bỏ mất giới hạn người đọc cần biết | 0/12 | 0/12 | 0/4 | 0/4 |
| Khẳng định quá nguồn hoặc tính sai | 5/36 | 1/36 | 0/12 | 0/12 |
| Thiếu ý chính | 1/36 | 1/36 | 0/12 | 0/12 |
| Câu đầu chưa trả lời câu hỏi của mục | 10/36 | 16/36 | 4/12 | 2/12 |

Bảng số liệu của một đề có chỗ tự mâu thuẫn. Bỏ đề này, số lượt rào đón thừa trên Codex và Antigravity là 27/30 khi không dùng skill và 3/30 với bản 1.12; cả năm lượt khẳng định quá nguồn hoặc tính sai của bên không dùng skill đều thuộc đề này. AI chấm chạy trên Codex cũng thấy hai lỗi đầu giảm mạnh, nhưng ghi thêm năm lượt khẳng định quá nguồn ở Claude Code với bản 1.12; hai AI còn lại không xác nhận.

Dòng cuối bảng là lý do bản 1.14 viết lại quy tắc về câu mở.

## Viết lại bản nháp

So với bản 1.9. Năm đoạn ngắn, 40 lượt mỗi bản. Độ dài do tập lệnh đếm.

| Số lượt mắc lỗi | Codex và Antigravity, 1.9 | 1.12 | Claude Code, 1.9 | 1.12 |
| --- | ---: | ---: | ---: | ---: |
| Bỏ hoặc thay kiến nghị của tác giả | 15/18 | 0/18 | 0/6 | 0/6 |
| Thêm hoặc giữ lời rào đón thừa | 21/30 | 2/30 | 2/10 | 0/10 |
| Bỏ mất giới hạn người đọc cần biết | 0/12 | 0/12 | 0/4 | 0/4 |
| Khẳng định quá bằng chứng | 0/30 | 0/30 | 0/10 | 0/10 |
| Dài hơn bản nháp quá 20% | 7/30 | 8/30 | 1/10 | 1/10 |

Hai trong ba AI có chấm lỗi bỏ kiến nghị. AI thứ ba, chạy trên Codex, bỏ trống tiêu chí này và không nghiêng về bản mới; cả ba đều thấy 1.12 bớt lời rào đón thừa.

## Mô hình

Các phép thử của bản 1.12 và 1.14 dùng GPT-6 Luna, Gemini 4 Neon và Claude Opus 5.5. Bản 1.16 được thử trên Claude Opus 5.5.
