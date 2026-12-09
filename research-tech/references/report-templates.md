# Report templates

Both templates are written in Vietnamese (technical terms in English). Adapt headings to the chosen output format: in slides each `##` becomes one or more slides; in a spreadsheet the comparison table becomes the main sheet and the rest goes into a "Ghi chú & nguồn" sheet.

Citation style inside the text: `([Tên nguồn](URL), MM/YYYY)`. Evidence labels: `[Sự thật]`, `[Nhà cung cấp tự nói]`, `[Cộng đồng]`. Stale flag: `⚠️ cũ (>12 tháng)`.

---

## Template A — Compare mode (So sánh)

```markdown
# So sánh: <A> vs <B> [vs <C>…] cho <use case>

> **Giả định:** <only if something was assumed — stack, scale, budget, team level>
> Cập nhật đến: <DD/MM/YYYY>

## TL;DR
- **Khuyến nghị:** <option> — mức tự tin **<Cao|Trung bình|Thấp>** (<one-line reason for the confidence level>)
- <2–4 bullets: the decisive differences for THIS user>

## Bối cảnh & mục tiêu
<goal, current stack, scale, budget, team skill, must-haves / deal-breakers>

## Tiêu chí đánh giá (có trọng số)
| Tiêu chí | Trọng số | Vì sao quan trọng với sếp |
|---|---|---|
| ... | 30% | ... |
| **Tổng** | **100%** | |

## Bảng so sánh
| Tiêu chí (trọng số) | <A> | <B> |
|---|---|---|
| <criterion> (30%) | 4/5 — <evidence, source> | 3/5 — <evidence, source> |
| ... | | |
| **Điểm có trọng số** | **x.xx / 5** | **y.yy / 5** |

<Optional quick-facts table: latest version + date, license, pricing model, GitHub activity — each with source>

## Biểu đồ
<At least one: decision flowchart, score bar chart, architecture difference, pricing curve…>

```mermaid
flowchart TD
  Q1{<key question>} -->|Có| A[Chọn A]
  Q1 -->|Không| Q2{<next question>}
  Q2 -->|...| B[Chọn B]
```

## Phân tích từng lựa chọn
### <A>
- **Điểm mạnh:** … [Sự thật] (source)
- **Điểm yếu:** …
- **Bằng chứng ngược / rủi ro tìm được:** <what "X problems / why we left X" searches surfaced> [Cộng đồng]
- **Phù hợp nhất cho:** …

### <B>
…

## Chọn gì khi nào
- **Chọn <A> nếu** …
- **Chọn <B> nếu** …

## Điều gì sẽ làm thay đổi khuyến nghị
- Nếu <condition, e.g. traffic > 10k RPS / team đã quen Go / ngân sách < $X>, thì <other option> sẽ tốt hơn vì …
- Thông tin còn thiếu / chưa kiểm chứng được: …

## Nguồn
1. [Title](URL) — <publisher>, <date> — <label> <⚠️ cũ if applicable>
2. …
```

Scoring guidance: score 1–5 per criterion based on evidence, not vibes; write the evidence in the cell. Weighted score = Σ(score × weight). Recompute before delivering. If the numbers say B but you recommend A, explain why (that's usually a sign the weights are wrong — fix them instead).

---

## Template B — Explore mode (Tìm hiểu)

```markdown
# Tìm hiểu: <Topic>

> **Giả định:** <reader level, OS, goal — if assumed>
> Cập nhật đến: <DD/MM/YYYY>

## TL;DR
<3–5 lines: what it is, the problem it solves, whether/when the user should use it, first step>

## <Topic> là gì?
<plain-language definition, the problem it solves, an analogy if the reader is a beginner; key terms glossary if many new terms>

## Cách hoạt động
<core components and how they interact>

```mermaid
flowchart LR
  ...
```

## Ưu điểm và nhược điểm
| Ưu điểm | Nhược điểm |
|---|---|
| … [Sự thật] (source) | … [Cộng đồng] (source) |

## Khi nào nên / không nên dùng
- **Nên dùng khi:** …
- **Không nên / chưa cần khi:** …
- **Lựa chọn thay thế đáng cân nhắc:** <1–3 alternatives, one line each>

## Mức độ trưởng thành
| Chỉ số | Giá trị | Nguồn & ngày |
|---|---|---|
| Phiên bản mới nhất | … | … |
| Tần suất release | … | … |
| License | … | … |
| Đơn vị đứng sau / governance | … | … |
| Mức độ phổ biến (survey, adoption) | … | … |
| Vấn đề đáng chú ý gần đây (license change, security, deprecations) | … | … |

## Cách bắt đầu
1. <install for the user's OS — official link>
2. <first hands-on example with commands — a minimal but complete example for the user's own stack (full config/code files), based on the official guide, marked "chưa chạy thử" if not executed>
3. <next learning step / official tutorial>
- **Lỗi thường gặp của người mới:** …

## Nguồn
1. [Title](URL) — <publisher>, <date> — <label>
```
