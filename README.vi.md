<p align="center">
  <img src="assets/insight-first-writing-vi.png" alt="Bản nháp về sân cầu lông được sắp lại: phát hiện trưa 20%, sáng 35% số suất có người đặt lên đầu, tiếp theo là bối cảnh và kiến nghị, còn lời nhắc thận trọng chuyển xuống ghi chú biên tập" width="100%">
</p>

# Insight-First Writing

[English](README.md) · **Tiếng Việt**

**Biến bản nháp và số liệu thành đoạn phân tích mở đầu bằng phát hiện.**

[![Phiên bản](https://img.shields.io/badge/phi%C3%AAn_b%E1%BA%A3n-1.14.0-blue)](CHANGELOG.md) [![Giấy phép MIT](https://img.shields.io/badge/gi%E1%BA%A5y_ph%C3%A9p-MIT-green)](LICENSE)

Insight-First Writing là skill cho AI agent, dùng để viết và biên tập đoạn phân tích tiếng Việt trong báo cáo chính sách, kinh tế và báo cáo ngành. Đoạn viết giữ số liệu gắn với nguồn, giữ kiến nghị của tác giả và lược những lời rào đón mà người đọc không cần. Skill dùng được trên Claude Code, ChatGPT Codex và Google Antigravity.

[Ví dụ](#ví-dụ) · [Bắt đầu](#bắt-đầu) · [Ba cách dùng](#ba-cách-dùng) · [Tiêu chuẩn của đoạn viết](#tiêu-chuẩn-của-đoạn-viết) · [Khi nào nên dùng](#khi-nào-nên-dùng) · [Kết quả thử nghiệm](#kết-quả-thử-nghiệm)

## Ví dụ

Mục báo cáo hỏi: *Khung giờ nào của sân cầu lông còn trống nhiều?* Bảng đi kèm ghi tỷ lệ suất thuê có người đặt trong tháng 9 năm 2025: sáng 35%, trưa 20%, chiều 60%, tối 95%. Số liệu là giả lập.

**Bản nháp**

> Nhu cầu chơi cầu lông của người dân ngày càng tăng. Tại 12 nhà thi đấu, buổi tối có 95% số suất được đặt, trong khi buổi trưa chỉ có 20% và buổi sáng là 35%. Trung tâm có thể giảm giá thuê sân buổi trưa cho sinh viên nếu cân đối được chi phí vận hành. Vào buổi chiều, 60% số suất được đặt. Số liệu mới chỉ phản ánh một tháng nên cần thận trọng khi sử dụng.

**Kết quả** (nguyên văn từ Claude Code, bản 1.12)

> Trong tháng 9 năm 2025, ở 12 nhà thi đấu của trung tâm, sân cầu lông còn trống nhiều nhất vào buổi trưa và buổi sáng, khi chỉ 20% và 35% số suất có người đặt. Buổi chiều có 60% số suất được đặt, còn buổi tối gần kín với 95%. Trung tâm có thể giảm giá thuê sân buổi trưa cho sinh viên nếu cân đối được chi phí vận hành.

| Trong bản nháp | Skill xử lý |
| --- | --- |
| Mở bằng nhận định chung, không có số liệu đi kèm | Mở bằng câu trả lời: buổi trưa và buổi sáng |
| Kiến nghị chen giữa các số liệu | Đặt ở cuối, giữ nguyên mức "có thể" và điều kiện về chi phí |
| Kết bằng lời nhắc thận trọng | Đưa "tháng 9 năm 2025" vào câu đầu, chuyển lời nhắc xuống ghi chú biên tập |

Ghi chú biên tập còn báo cho tác giả rằng hệ thống đặt sân không ghi tuổi người đặt, nên kiến nghị dành cho sinh viên cần thêm căn cứ.

<details>
<summary><b>Ví dụ viết mới từ bảng số liệu</b></summary>

Mục báo cáo hỏi: *Nhóm trẻ nào bỏ dở lớp học bơi nhiều nhất?* Số liệu là giả lập.

| Nhóm tuổi | Đăng ký | Hoàn thành |
| --- | ---: | ---: |
| 6–8 tuổi | 240 | 120 |
| 9–11 tuổi | 300 | 255 |
| 12–14 tuổi | 160 | 144 |

**Kết quả** (nguyên văn từ Claude Code, bản 1.12)

> Trong lớp học bơi hè năm 2025 của Nhà thiếu nhi thành phố, nhóm 6–8 tuổi có tỷ lệ chưa hoàn thành cao nhất: 120 trong 240 trẻ đăng ký, tức một nửa, không dự đủ 12 buổi. Tỷ lệ này ở nhóm 9–11 tuổi là 15% và ở nhóm 12–14 tuổi là 10%. Do chênh lệch lớn như vậy, nhóm 6–8 tuổi chỉ chiếm hơn một phần ba số trẻ đăng ký nhưng chiếm 120 trong 181 trẻ chưa hoàn thành của toàn chương trình, tức khoảng hai phần ba. Tình trạng không học đủ buổi vì vậy tập trung ở nhóm nhỏ tuổi nhất, chứ không dàn đều giữa các nhóm tuổi.

</details>

## Bắt đầu

**1. Cài đặt** bằng công cụ [`skills`](https://github.com/vercel-labs/skills), cần có Node.js:

```bash
npx skills add trongtrd/insight-first-writing --global --copy --agent claude-code codex antigravity
```

Chỉ ghi tên những agent bạn dùng, rồi mở phiên làm việc mới.

**2. Gửi yêu cầu** kèm câu hỏi của mục, số liệu và nguồn:

```text
Viết lại đoạn này cho báo cáo.
Mục này trả lời câu hỏi: [câu hỏi hoặc tiêu đề mục]
Số liệu và nguồn: [dán bảng và chú thích nguồn]
Bản nháp: [dán đoạn văn]
```

Agent tự nhận ra skill từ yêu cầu. Bạn cũng có thể gọi thẳng tên: `/insight-first-writing` trong Claude Code và Antigravity, `$insight-first-writing` trong Codex. Nếu máy cài nhiều skill, nên gọi tên trong Codex, vì khi đó Codex bỏ phần mô tả của các skill.

<details>
<summary><b>Cài thủ công</b></summary>

Chép thư mục `skills/insight-first-writing` vào nơi chứa skill của agent:

| Agent | Thư mục skill cá nhân |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| ChatGPT Codex | `~/.agents/skills/` |
| Google Antigravity | `~/.gemini/config/skills/` |

</details>

## Ba cách dùng

| Cách dùng | Kết quả | Câu yêu cầu mẫu |
| --- | --- | --- |
| **Viết lại** (mặc định) | Đoạn thay thế dài gần bằng bản nháp, kèm ghi chú biên tập | "Viết lại đoạn này cho báo cáo." |
| **Viết mới từ bằng chứng** | Đoạn trả lời câu hỏi của mục trong phạm vi số liệu cho phép | "Viết một đoạn 120 tiếng từ bảng này, trả lời câu hỏi…" |
| **Chỉ góp ý** | Nhận xét theo thứ tự ưu tiên, có vị trí và lý do, không kèm đoạn viết lại | "Chỉ góp ý đoạn này, đừng viết lại." |

## Tiêu chuẩn của đoạn viết

| Tiêu chuẩn | Skill làm gì |
| --- | --- |
| **Câu trả lời đứng đầu** | Mở bằng phát hiện, hoặc bằng việc nên làm khi mục hỏi nên làm gì. Nếu số liệu chưa đủ để chọn, nói rõ và nêu số còn thiếu. |
| **Số liệu đúng phạm vi** | Kiểm tra kỳ, đối tượng, mẫu số và đơn vị trước khi so sánh. |
| **Khẳng định đúng mức** | Phân biệt quan sát, liên hệ, ước tính và tác động. |
| **Lời và hình bổ sung nhau** | Giải thích hình, bảng hoặc hộp đặt bên cạnh, tránh kể lại. |
| **Giới hạn có ý nghĩa** | Giữ giới hạn trong đoạn khi bỏ đi sẽ làm người đọc hiểu sai. Các giới hạn khác chuyển xuống ghi chú biên tập. |
| **Kiến nghị của tác giả** | Giữ mọi kiến nghị của bản nháp, cùng chủ thể, điều kiện và mức độ "cần", "nên", "có thể". Nếu nguồn chưa đủ căn cứ, ghi chú biên tập nêu rõ. |

## Khi nào nên dùng

| Bạn cần | Dùng skill này? |
| --- | --- |
| Làm rõ luận điểm của một đoạn phân tích | Có |
| Viết đoạn văn đặt cạnh bảng, hình hoặc hộp | Có |
| Biết một đoạn yếu ở đâu trước khi tự sửa | Có, chọn "chỉ góp ý" |
| Viết cả chương hoặc cả báo cáo | Không, skill làm việc theo từng đoạn |
| Sửa chính tả, dịch hoặc tính lại số liệu | Không, nên dùng công cụ khác |
| Viết bằng ngôn ngữ khác | Chưa, hiện skill chỉ viết tiếng Việt |

## Kết quả thử nghiệm

Các số chấm mù dưới đây là của bản 1.12. Bản 1.14 đổi cách mở và kết đoạn, đã được thử trực tiếp trên những đề Codex từng viết hỏng, không chấm mù.

Bản 1.12 đã qua hai phép thử mù trên cả ba agent, với số liệu giả lập và tiêu chí chấm chốt từ trước. Ba AI chấm từng đoạn, mỗi điểm lấy theo đa số. Bảng dưới gộp kết quả của Codex và Antigravity.

| Số lượt mắc lỗi | Đối chứng | Bản 1.12 |
| --- | ---: | ---: |
| **Viết mới, so với không dùng skill** | | |
| Thêm lời rào đón thừa | 33/36 | **3/36** |
| Nêu việc nên làm khi mục không hỏi | 11/36 | **1/36** |
| **Viết lại, so với bản 1.9** | | |
| Bỏ hoặc thay kiến nghị của tác giả | 15/18 | **0/18** |
| Thêm hoặc giữ lời rào đón thừa | 21/30 | **2/30** |

Trong cả hai phép thử, không lượt nào bỏ mất giới hạn mà người đọc cần biết.

**Nên xem lại khi dùng:**

- **Các con số tự suy ra,** khi dùng Codex. Đôi khi Codex tính sai tỷ lệ, như viết 70 "hơn gấp đôi" 40.
- **Độ dài và câu cuối,** khi dùng Codex. Với bản 1.12, khoảng một nửa số đoạn viết lại dài hơn bản nháp quá 20%, và các lời rào đón còn sót trong bảng trên đều của Codex.

<details>
<summary><b>Số liệu đầy đủ và cách thử</b></summary>

**Viết mới từ bảng số liệu, so với không dùng skill.** Sáu đề, mỗi đoạn 100–140 tiếng, 48 lượt mỗi bên. Hai bên nhận cùng đề, và bản skill đã cài sẵn trên máy được chặn.

| Số lượt mắc lỗi | Codex và Antigravity, không skill | 1.12 | Claude Code, không skill | 1.12 |
| --- | ---: | ---: | ---: | ---: |
| Thêm lời rào đón thừa | 33/36 | 3/36 | 12/12 | 2/12 |
| Nêu việc nên làm khi mục không hỏi | 11/36 | 1/36 | 0/12 | 0/12 |
| Bỏ mất giới hạn người đọc cần biết | 0/12 | 0/12 | 0/4 | 0/4 |
| Khẳng định quá nguồn hoặc tính sai | 5/36 | 1/36 | 0/12 | 0/12 |
| Thiếu ý chính | 1/36 | 1/36 | 0/12 | 0/12 |
| Câu đầu chưa trả lời câu hỏi của mục | 10/36 | 16/36 | 4/12 | 2/12 |

Bảng số liệu của một đề có chỗ tự mâu thuẫn. Bỏ đề này, số lượt rào đón thừa trên Codex và Antigravity là 27/30 khi không dùng skill và 3/30 với bản 1.12; cả năm lượt khẳng định quá nguồn hoặc tính sai của bên không dùng skill đều thuộc đề này. AI chấm chạy trên Codex cũng thấy hai lỗi đầu giảm mạnh, nhưng ghi thêm năm lượt khẳng định quá nguồn ở Claude Code với bản 1.12; hai AI còn lại không xác nhận.

**Viết lại bản nháp, so với bản 1.9.** Năm đoạn ngắn, 40 lượt mỗi bản. Độ dài do tập lệnh đếm.

| Số lượt mắc lỗi | Codex và Antigravity, 1.9 | 1.12 | Claude Code, 1.9 | 1.12 |
| --- | ---: | ---: | ---: | ---: |
| Bỏ hoặc thay kiến nghị của tác giả | 15/18 | 0/18 | 0/6 | 0/6 |
| Thêm hoặc giữ lời rào đón thừa | 21/30 | 2/30 | 2/10 | 0/10 |
| Bỏ mất giới hạn người đọc cần biết | 0/12 | 0/12 | 0/4 | 0/4 |
| Khẳng định quá bằng chứng | 0/30 | 0/30 | 0/10 | 0/10 |
| Dài hơn bản nháp quá 20% | 7/30 | 8/30 | 1/10 | 1/10 |

Hai trong ba AI có chấm lỗi bỏ kiến nghị. AI thứ ba, chạy trên Codex, bỏ trống tiêu chí này và không nghiêng về bản mới; cả ba đều thấy 1.12 bớt lời rào đón thừa.

**Thử trực tiếp bản 1.14.** Codex viết đoạn cho mười đề ngắn, một AI biết trước phiên bản đọc từng bài. Trong ba lượt thử cuối, cả 26 đoạn có đủ số liệu để nêu việc nên làm đều mở bằng việc đó, và 1/26 đoạn nhắc lại ở câu cuối. Trong 8 đoạn thiếu số quyết định, không đoạn nào chọn bừa. Antigravity chưa chạy với câu chữ cuối cùng.

**Mô hình:** GPT-6 Luna, Gemini 4 Neon và Claude Opus 5.5, dùng cho cả viết và chấm. Đoạn kiến nghị dài và đoạn viết từ nhiều nguồn chưa được thử với bản này.

</details>

## Cấu trúc

```text
skills/insight-first-writing/
├── SKILL.md                      Quy trình và tiêu chuẩn chất lượng
├── references/ky-thuat-doan.md   Chọn số, nêu giới hạn, viết cạnh hình
├── references/mach-lap-luan.md   Các kiểu lập luận, kèm đoạn mẫu
└── agents/openai.yaml            Tên hiển thị trong Codex
```

Thay đổi qua từng phiên bản được ghi trong [CHANGELOG](CHANGELOG.md).

## Ghi công

Quy tắc về lối viết phòng thủ tham khảo [anti-defensive-writing-Skill](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill) của Adkid-Zephyr và [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) của Kiterlin, đều theo giấy phép MIT. Phần phối hợp lời viết với hình tham khảo bài [Behind the Scenes of Paper Writing](https://www.sophielwang.com/blog/paper-writing) của Sophie Wang.

## Giấy phép

[MIT](LICENSE) © 2026 Trương Đức Trọng
