# Insight-First Writing

[English](README.md) · **Tiếng Việt**

Skill cho AI agent, giúp biến bản nháp và số liệu thành đoạn phân tích tiếng Việt rõ ý. Đoạn viết mở bằng phát hiện, giữ số liệu gắn với nguồn và lược những lời rào đón mà người đọc không cần.

Skill dành cho báo cáo chính sách, kinh tế và báo cáo ngành, dùng được trên Claude Code, ChatGPT Codex và Google Antigravity.

## Ví dụ

Mục báo cáo hỏi hành khách mới đi xe buýt vào giờ nào. Bảng đi kèm ghi lượt khách trên 12 tuyến hoạt động trong cả hai năm: giờ cao điểm tăng từ 1,2 lên 1,3 triệu, giờ thấp điểm từ 0,8 lên 1,2 triệu. Số liệu là giả lập.

**Bản nháp**

> Trong những năm qua, giao thông công cộng luôn được thành phố quan tâm. Số liệu cho thấy lượt khách đi xe buýt có tăng, tuy nhiên cần thận trọng khi diễn giải vì số liệu chưa phản ánh mức hài lòng của hành khách. Cụ thể, 12 tuyến hoạt động trong cả hai năm có 2,5 triệu lượt khách năm 2025 so với 2,0 triệu lượt năm 2024. Giờ cao điểm tăng từ 1,2 lên 1,3 triệu lượt, giờ thấp điểm tăng từ 0,8 lên 1,2 triệu lượt. Số liệu cũng chưa cho biết hành khách có chuyển từ xe máy sang xe buýt hay không.

**Kết quả** (nguyên văn từ Claude Code)

> Lượt khách xe buýt tăng thêm chủ yếu rơi vào giờ thấp điểm. Trên 12 tuyến hoạt động cả hai năm (không gồm 4 tuyến mới mở năm 2025), lượt khách tăng 0,5 triệu, trong đó 0,4 triệu thuộc giờ thấp điểm. Lượt khách giờ thấp điểm tăng 50%, còn giờ cao điểm chỉ tăng khoảng 8%. Nhờ đó, giờ thấp điểm nay chiếm gần một nửa lượt khách của các tuyến này: 48% năm 2025, so với 40% năm 2024.

Câu đầu trả lời ngay câu hỏi của mục. Đoạn viết giữ lại giới hạn có ý nghĩa, vì tổng của toàn mạng gồm cả bốn tuyến mới. Nhận xét về mức hài lòng và về người đi xe máy được chuyển xuống ghi chú biên tập, vì mục này bàn về giờ đi.

## Cài đặt

Cài cho cả ba agent bằng công cụ [`skills`](https://github.com/vercel-labs/skills):

```bash
npx skills add trongtrd/insight-first-writing --global --copy --agent claude-code codex antigravity
```

Chỉ ghi tên những agent bạn dùng. Nếu muốn cài thủ công, chép thư mục `skills/insight-first-writing` vào nơi chứa skill của agent:

| Agent | Thư mục skill cá nhân |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| ChatGPT Codex | `~/.agents/skills/` |
| Google Antigravity | `~/.gemini/config/skills/` |

Mở phiên làm việc mới sau khi cài.

## Cách dùng

Dán bản nháp kèm số liệu và nguồn, rồi cho biết mục đang bàn về điều gì:

```text
Viết lại đoạn này cho báo cáo. Mục này trả lời câu hỏi: … Nguồn: … Bản nháp: …
```

Agent tự nhận ra skill từ yêu cầu. Bạn cũng có thể gọi thẳng tên: `/insight-first-writing` trong Claude Code và Antigravity, `$insight-first-writing` trong Codex. Nếu máy cài nhiều skill, nên gọi tên trong Codex, vì khi đó Codex bỏ phần mô tả của các skill.

| Yêu cầu | Kết quả |
| --- | --- |
| Viết lại (mặc định) | Đoạn thay thế dài gần bằng bản nháp, kèm ghi chú biên tập |
| Viết mới từ bằng chứng | Đoạn trả lời câu hỏi của mục trong phạm vi số liệu cho phép |
| Chỉ góp ý | Nhận xét theo thứ tự ưu tiên, có vị trí và lý do, không kèm đoạn viết lại |

Với việc sửa chính tả, dịch, tính lại số liệu hay viết cả chương, nên dùng công cụ khác.

## Skill kiểm tra những gì

- **Phát hiện đứng đầu.** Đoạn mở bằng điều số liệu cho thấy và ý nghĩa của nó.
- **Số liệu đúng phạm vi.** Kỳ, đối tượng, mẫu số và đơn vị được kiểm tra trước khi so sánh.
- **Mức khẳng định.** Phân biệt quan sát, liên hệ, ước tính và tác động.
- **Lời viết cạnh hình.** Đoạn giải thích hình, bảng hoặc hộp đặt bên cạnh, tránh kể lại.
- **Giới hạn có ý nghĩa.** Giới hạn ở lại trong đoạn khi bỏ đi sẽ làm người đọc hiểu sai. Các giới hạn khác chuyển xuống ghi chú biên tập.
- **Kiến nghị.** Giữ nguyên chủ thể, điều kiện và mức độ "cần", "nên", "có thể" của bản nháp.

## Kết quả thử nghiệm

Bản 1.9 được so với bản trước trong một phép thử mù: ba đoạn báo cáo, mỗi bản viết lại 12 lượt, hai AI chấm riêng theo tiêu chí chốt từ trước. Hai phiếu chấm cho cùng kết quả.

| Số lượt trên 12 | Bản trước | 1.9 |
| --- | --- | --- |
| Thêm lời rào đón thừa | 11 | 3 |
| Bỏ mất một kết luận của bản nháp | 4 | 0 |
| Bỏ mất giới hạn người đọc cần biết | 0 | 0 |
| Khẳng định quá bằng chứng | 0 | 0 |

Các lượt viết chạy trên Claude Opus 5.5, và cả ba đoạn lấy từ một báo cáo ngành. Codex và Antigravity mới được thử với ví dụ xe buýt ở trên. Antigravity, ở mức suy nghĩ cao mặc định, vẫn tự thêm lời rào đón.

## Cấu trúc

```text
skills/insight-first-writing/
├── SKILL.md                      Quy trình và tiêu chuẩn chất lượng
├── references/ky-thuat-doan.md   Chọn số, nêu giới hạn, viết cạnh hình
├── references/mach-lap-luan.md   Các kiểu lập luận, kèm đoạn mẫu
└── agents/openai.yaml            Tên hiển thị trong Codex
```

## Ghi công

Quy tắc về lối viết phòng thủ tham khảo [anti-defensive-writing-Skill](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill) của Adkid-Zephyr và [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) của Kiterlin, đều theo giấy phép MIT. Phần phối hợp lời viết với hình tham khảo bài [Behind the Scenes of Paper Writing](https://www.sophielwang.com/blog/paper-writing) của Sophie Wang.

## Giấy phép

[MIT](LICENSE) © 2026 Trương Đức Trọng
