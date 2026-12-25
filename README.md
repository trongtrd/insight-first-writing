<p align="center">
  <img src="assets/insight-first-writing-vi.png" alt="Trước: một bản nháp mở bằng câu chung chung, nối sai bằng “Tuy nhiên”, “Điều này cho thấy” và kết bằng lời nhắc thận trọng. Sau: câu đầu trả lời ngay vì sao khách tăng 25% mà doanh thu chỉ tăng 7%" width="100%">
</p>

# Insight-First Writing

[English](README.en.md) · **Tiếng Việt**

**Đọc câu đầu là biết kết luận. Đọc hết đoạn là hiểu vì sao.**

[![Phiên bản](https://img.shields.io/badge/phi%C3%AAn_b%E1%BA%A3n-1.16.0-blue)](CHANGELOG.md) [![Giấy phép MIT](https://img.shields.io/badge/gi%E1%BA%A5y_ph%C3%A9p-MIT-green)](LICENSE)

Nhiều đoạn báo cáo có đủ số liệu, nhưng đọc xong vẫn không biết ý chính là gì. Insight-First Writing là skill cho AI agent, giúp bạn viết lại những đoạn như vậy: đưa câu trả lời lên đầu, xếp bằng chứng theo một mạch, bỏ từ nối sai và lời rào đón, giữ đúng số liệu và kiến nghị của bạn.

Skill dành cho người viết báo cáo chính sách, kinh tế và báo cáo ngành bằng tiếng Việt. Dùng được trên Claude Code, ChatGPT Codex và Google Antigravity.

[Trước và sau](#trước-và-sau) · [Khác gì hỏi thẳng AI](#khác-gì-hỏi-thẳng-ai) · [Skill sửa những gì](#skill-sửa-những-gì) · [Bắt đầu](#bắt-đầu) · [Ba cách dùng](#ba-cách-dùng) · [Quy tắc lấy từ đâu](#quy-tắc-lấy-từ-đâu)

## Trước và sau

Mục báo cáo hỏi: ***Vì sao khách tăng nhanh mà doanh thu du lịch tăng chậm?***

**Trước.** Chín câu, đủ số liệu, chưa câu nào trả lời.

> Du lịch là ngành kinh tế quan trọng của tỉnh. Năm 2025, tỉnh đón 500 nghìn lượt khách, trong khi năm 2024 là 400 nghìn lượt. Khách ở qua đêm chi bình quân 1,8 triệu đồng một lượt. **Tuy nhiên**, khách đi trong ngày đạt 350 nghìn lượt, năm trước là 240 nghìn lượt. **Điều này cho thấy** doanh thu đạt 410 tỷ đồng, so với 384 tỷ đồng năm 2024. Lượng khách **lưu trú** giảm từ 160 xuống 150 nghìn lượt. Mức chi của khách đi trong ngày là 0,4 triệu đồng. **Vì vậy**, doanh thu chưa tăng tương xứng với lượng khách. Số liệu về mức chi lấy từ khảo sát nên **cần thận trọng khi sử dụng**.

**Sau.** Năm câu, câu đầu trả lời, bốn câu sau chứng minh.

> **Doanh thu du lịch tăng chậm vì khách tăng thêm đều là khách đi trong ngày, nhóm chi ít, trong khi khách ở qua đêm, nhóm chi nhiều, lại giảm.** Theo Sở Du lịch, năm 2025 tổng lượt khách tăng 25% so với năm 2024, nhưng doanh thu chỉ tăng gần 7%, từ 384 lên 410 tỷ đồng. Mức chi bình quân của mỗi nhóm giữ nguyên giữa hai năm, nên doanh thu chỉ thay đổi theo số lượt của từng nhóm. Khách đi trong ngày tăng thêm 110 nghìn lượt nhưng mỗi lượt chi 0,4 triệu đồng, nên chỉ đem lại thêm 44 tỷ đồng. Khách ở qua đêm chỉ giảm 10 nghìn lượt, nhưng mỗi lượt chi 1,8 triệu đồng, nên doanh thu mất 18 tỷ đồng.

| Bản nháp | Đoạn viết lại |
| --- | --- |
| Mở bằng điều ai cũng biết: "ngành kinh tế quan trọng" | Mở bằng câu trả lời |
| "Tuy nhiên", "Điều này cho thấy" nối những câu không liên quan | Mỗi câu bắt từ câu trước: mức chi không đổi, nên chỉ còn số lượt thay đổi, rồi từng nhóm làm doanh thu tăng hay giảm bao nhiêu |
| Số liệu nằm rời nhau, người đọc phải tự tính | Tính ra điều bảng chưa nói: một bên thêm 44 tỷ, một bên mất 18 tỷ |
| Một nhóm khách hai tên gọi: "ở qua đêm" và "lưu trú" | Một tên từ đầu đến cuối |
| Kết bằng "cần thận trọng khi sử dụng" | Chuyển xuống ghi chú biên tập, kèm lý do: hai năm dùng cùng một bảng hỏi nên vẫn so được |

<sub>Đoạn văn trong cả ba ví dụ là nguyên văn từ Claude Code với bản 1.16. Ví dụ này và ví dụ 3 được chọn từ ba lượt chạy. Chữ đậm được thêm để dễ theo dõi. Bản nháp và số liệu trong mọi ví dụ đều là giả lập.</sub>

<details>
<summary><b>Bảng số liệu của ví dụ này</b></summary>

| Chỉ tiêu | 2024 | 2025 |
| --- | ---: | ---: |
| Tổng lượt khách (nghìn) | 400 | 500 |
| Khách ở qua đêm (nghìn lượt) | 160 | 150 |
| Khách đi trong ngày (nghìn lượt) | 240 | 350 |
| Mức chi bình quân của khách ở qua đêm (triệu đồng một lượt) | 1,8 | 1,8 |
| Mức chi bình quân của khách đi trong ngày (triệu đồng một lượt) | 0,4 | 0,4 |
| Doanh thu (tỷ đồng) | 384 | 410 |

Nguồn: Sở Du lịch. Mức chi lấy từ khảo sát khách, dùng cùng một bảng hỏi ở hai năm.

</details>

<details>
<summary><b>Ví dụ 2: bản nháp nối sai nguyên nhân, có kiến nghị cần giữ</b></summary>

Mục báo cáo hỏi: ***Vì sao thời gian cấp phép xây dựng kéo dài?***

| Bước (ngày) | 2024 | 2025 |
| --- | ---: | ---: |
| Tiếp nhận | 2 | 2 |
| Thẩm định bản vẽ | 10 | 11 |
| Lấy ý kiến phòng cháy | 8 | 17 |
| Ký và trả kết quả | 3 | 3 |
| Cả bốn bước | 23 | 33 |

**Trước**

> Sở đã mở cổng nộp hồ sơ trực tuyến từ tháng 6 năm 2025, **vì vậy** thời gian cấp phép đã lên tới 33 ngày. Số hồ sơ phải xin ý kiến phòng cháy tăng từ 260 lên 540. **Tuy nhiên**, số cán bộ phụ trách vẫn là 4 người. **Điều này cho thấy** khâu thẩm duyệt mất nhiều thời gian hơn. Năm 2024, thời gian xử lý là 23 ngày. **Trong khi đó**, ngưỡng phải lấy ý kiến đã hạ từ bảy tầng xuống năm tầng từ tháng 1 năm 2025. Bước phòng cháy tăng từ 8 lên 17 ngày. Do đó, sở cần bố trí thêm cán bộ cho **việc này**.

**Sau**

> **Thời gian cấp phép kéo dài chủ yếu ở bước lấy ý kiến phòng cháy, khi số hồ sơ phải qua bước này tăng hơn gấp đôi mà số cán bộ không đổi.** Năm 2025, cả bốn bước mất bình quân 33 ngày, tăng 10 ngày so với năm 2024, trong đó 9 ngày ở bước lấy ý kiến phòng cháy. Khi ngưỡng phải lấy ý kiến phòng cháy hạ từ bảy tầng xuống năm tầng từ tháng 1 năm 2025, số hồ sơ phải lấy ý kiến tăng từ 260 lên 540. Bốn cán bộ phòng cháy phụ trách cả hai năm, nên mỗi người xử lý bình quân 135 hồ sơ, so với 65 hồ sơ năm 2024. Sở cần bố trí thêm cán bộ cho bước lấy ý kiến phòng cháy.

Bản nháp đổ lỗi cho cổng nộp hồ sơ trực tuyến, trong khi bước tiếp nhận vẫn mất 2 ngày. Skill bỏ quan hệ sai đó, chỉ ra 9 trong 10 ngày tăng thêm nằm ở một bước, và giữ kiến nghị của tác giả với tên việc rõ ràng thay cho "việc này".

</details>

<details>
<summary><b>Ví dụ 3: viết mới từ một bảng số liệu</b></summary>

Mục báo cáo hỏi: ***Trường nên mở thêm lớp ở ngành nào?***

| Ngành | Chỉ tiêu 2025 | Hồ sơ 2025 | Có việc sau sáu tháng, khóa 2024 |
| --- | ---: | ---: | ---: |
| Cơ điện lạnh | 60 | 210 | 92% |
| Nấu ăn | 80 | 150 | 84% |
| Kế toán | 120 | 130 | 61% |
| May | 100 | 70 | 88% |

Theo phòng đào tạo, xưởng cơ điện lạnh trống buổi tối, lớp buổi tối cần thêm hai giáo viên, và một doanh nghiệp trong tỉnh đề nghị cử thợ sang dạy.

**Đoạn viết**

> **Trường nên mở thêm lớp cơ điện lạnh buổi tối, vì ngành này có nhiều hồ sơ nhất so với chỉ tiêu và tỷ lệ có việc cao nhất.** Năm 2025, ngành này nhận 210 hồ sơ cho 60 chỉ tiêu, tức 3,5 hồ sơ mỗi chỉ tiêu, so với gần 1,9 ở ngành nấu ăn. Của khóa tốt nghiệp năm 2024, 92% học viên cơ điện lạnh có việc sau sáu tháng, so với 61–88% ở ba ngành kia. Lớp mới có thể dùng xưởng, vốn còn trống buổi tối. Theo phòng đào tạo, lớp buổi tối cần thêm hai giáo viên, và một doanh nghiệp trong tỉnh đã đề nghị cử thợ sang dạy.

Mục hỏi nên làm gì, nên câu đầu nêu việc cần làm và lý do. Mười hai con số trong bảng được rút gọn thành hai phép so quyết định lựa chọn.

</details>

## Khác gì hỏi thẳng AI

Cùng bản nháp du lịch ở trên, cùng mô hình Claude, ba lần có skill và ba lần không:

| | Hỏi thẳng | Có skill |
| --- | ---: | ---: |
| Tự thêm kiến nghị mà tác giả không viết | 3/3 lần | **0/3 lần** |
| Độ dài, so với bản nháp 120 tiếng | 196–228 tiếng | **129–143 tiếng** |
| Câu đầu trả lời câu hỏi của mục | 2/3 lần | **3/3 lần** |

Một câu AI tự thêm khi không có skill: "Muốn doanh thu tăng cùng nhịp với lượng khách, tỉnh cần giữ khách ở lại qua đêm chứ không chỉ thu hút thêm lượt khách." Câu này nghe hợp lý, nhưng bạn không viết nó. Nếu lọt vào báo cáo, nó thành kiến nghị đứng tên bạn.

Trong phép thử mù với bản 1.12, số đoạn có lời rào đón thừa giảm từ **33/36** xuống **3/36** trên Codex và Antigravity, và từ **12/12** xuống **2/12** trên Claude Code. [Xem đủ số liệu và cách thử](docs/test-results.md).

## Skill sửa những gì

| Lỗi hay gặp trong báo cáo | Skill làm gì |
| --- | --- |
| **Ý chính nằm cuối đoạn, hoặc không có** | Câu đầu trả lời câu hỏi của mục. Mục hỏi vì sao thì nêu lý do; mục hỏi nên làm gì thì nêu việc cần làm. |
| **Kể lại cả bảng** | Giữ những con số quyết định cách hiểu, gộp phần còn lại, và nói điều bảng chưa tự nói. |
| **Các câu rời nhau** | Câu sau bắt từ câu trước. Điều cần biết trước đứng trước. |
| **"Vì vậy", "tuy nhiên" dùng cho trơn câu** | Chỉ dùng từ nối khi quan hệ có thật trong số liệu hoặc nguồn. |
| **"Điều này", "việc này" không rõ chỉ gì** | Gọi đúng tên sự việc, và giữ một tên cho một thứ trong cả đoạn. |
| **Rào đón khắp nơi** | Giữ giới hạn nào mà thiếu nó người đọc sẽ hiểu sai. Các giới hạn khác chuyển xuống ghi chú biên tập. |
| **Kiến nghị bị bỏ, bị đổi hoặc tự mọc thêm** | Giữ nguyên người làm, việc làm, điều kiện và mức "cần", "nên", "có thể" của tác giả. |
| **Kết luận đi quá số liệu** | Nếu số liệu chưa đủ để chọn, nói thẳng và nêu con số còn thiếu. |

Mỗi thay đổi đáng kể được giải thích trong **ghi chú biên tập** đi kèm, để bạn duyệt nhanh và lấy lại điều mình cần. Đoạn nào đã mạch lạc, skill trả lại nguyên văn.

## Bắt đầu

**1. Cài đặt** bằng công cụ [`skills`](https://github.com/vercel-labs/skills), cần có Node.js. Chỉ ghi tên những agent bạn dùng:

```bash
npx skills add trongtrd/insight-first-writing --global --copy --agent claude-code codex antigravity
```

**2. Mở phiên làm việc mới và gửi yêu cầu** kèm câu hỏi của mục, số liệu và nguồn:

```text
Viết lại đoạn này cho báo cáo.
Mục này trả lời câu hỏi: [câu hỏi hoặc tiêu đề mục]
Số liệu và nguồn: [dán bảng và chú thích nguồn]
Bản nháp: [dán đoạn văn]
```

Chưa có đoạn nào sẵn? Dán bảng và bản nháp du lịch ở trên để thử.

Agent tự nhận ra skill từ yêu cầu. Bạn cũng có thể gọi tên: `/insight-first-writing` trong Claude Code và Antigravity, `$insight-first-writing` trong Codex. Nếu Codex của bạn cài nhiều skill, nên gọi tên.

Trước khi đưa đoạn vào báo cáo, hãy tính lại các tỷ lệ và số lần gấp mà AI tự suy ra. Ghi chú biên tập thường liệt kê sẵn các con số này.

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

| Bạn muốn | Bạn nhận được | Câu yêu cầu mẫu |
| --- | --- | --- |
| **Viết lại** (mặc định) | Đoạn thay thế dài gần bằng bản nháp, kèm ghi chú biên tập | "Viết lại đoạn này cho báo cáo." |
| **Viết mới từ số liệu** | Đoạn trả lời câu hỏi của mục, trong phạm vi số liệu cho phép | "Viết một đoạn 120 tiếng từ bảng này, trả lời câu hỏi…" |
| **Chỉ góp ý** | Nhận xét theo thứ tự ưu tiên, có vị trí và lý do, không viết thay bạn | "Chỉ góp ý đoạn này, đừng viết lại." |

Skill làm từng đoạn một, bằng tiếng Việt. Để viết cả chương, dịch hoặc soát chính tả, hãy dùng công cụ khác.

## Quy tắc lấy từ đâu

**Từ 90 đoạn báo cáo đã xuất bản.** Dự án phân loại từng câu trong 90 đoạn của McKinsey, BCG và KPMG, mỗi hãng 30 đoạn, rồi sửa quy tắc của skill theo kết quả:

| Trong 90 đoạn | Quy tắc của skill |
| --- | --- |
| 61 đoạn nêu ý chính ngay câu đầu | Câu đầu trả lời câu hỏi của mục |
| Trong 49 đoạn có số liệu, chỉ 11 đoạn đưa số vào câu đầu | Nói phát hiện bằng lời trước, đưa con số ở câu sau |
| 59 đoạn có câu giải thích phát hiện nghĩa là gì | Thêm một câu diễn giải khi người đọc cần |

**Từ các phép thử có đối chứng.** Quy tắc nào không giúp bài viết tốt hơn thì bị sửa hoặc bỏ. [Kết quả từng phép thử](docs/test-results.md).

**Từ các dự án liên quan.** Cách xếp ý và nối câu lấy từ [Linear Writing](https://github.com/trongtrd/linear-writing). Quy tắc về lối viết phòng thủ tham khảo [anti-defensive-writing-Skill](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill) của Adkid-Zephyr và [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) của Kiterlin, đều theo giấy phép MIT. Phần phối hợp lời với hình tham khảo bài [Behind the Scenes of Paper Writing](https://www.sophielwang.com/blog/paper-writing) của Sophie Wang.

Quy tắc đầy đủ ở [SKILL.md](skills/insight-first-writing/SKILL.md). Thay đổi qua từng phiên bản ở [CHANGELOG](CHANGELOG.md).

## Giấy phép

[MIT](LICENSE) © 2026 Trương Đức Trọng
