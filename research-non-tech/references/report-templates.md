# Report templates

Two templates, one per mode. Section headings are in Vietnamese because the report is. Adapt sub-structure to the topic, but keep every top-level section — if a section has nothing solid, say so in one line ("Chưa có đánh giá tác động độc lập cho chính sách này") rather than dropping it; an explicit gap is information.

Notation used inside both templates:
- Number citation: `<giá trị> (nguồn: [Tên tổ chức – tên ấn phẩm](URL), số liệu năm YYYY; định nghĩa/phương pháp)`
- Labels: `[Số liệu]` `[Nghiên cứu]` `[Quan điểm]` `[Giai thoại]`
- Evidence strength: **Mạnh / Trung bình / Yếu**
- Stale: `⚠️ số liệu cũ (năm X)`

---

## Template A — Tìm hiểu (Explore)

```markdown
# [Vấn đề]: thực trạng, nguyên nhân và giải pháp

> **Giả định & phạm vi:** địa lý …; thời gian …; nhóm đối tượng …; độ sâu …; mục đích ….

## TL;DR
- 3–6 gạch đầu dòng, mỗi con số kèm `(nguồn, năm)` ngay trong dòng: quy mô, xu hướng, 2–3 nguyên nhân có bằng chứng mạnh nhất, tác động chính, giải pháp nào có bằng chứng hiệu quả, điều còn tranh cãi.

## 1. Định nghĩa & cách đo
- Khái niệm (thuật ngữ English + giải thích ngắn).
- Các chỉ số đo lường chính, ai đo, đo thế nào (tổng điều tra, khảo sát mẫu, số liệu hành chính, ước tính mô hình).
- Khác biệt định nghĩa giữa nguồn VN và quốc tế (nếu có).

## 2. Quy mô & xu hướng
- Con số hiện tại (có nguồn, năm, định nghĩa).
- Xu hướng 10–20 năm — **biểu đồ** (Mermaid `xychart-beta`), nguồn ghi dưới biểu đồ.
- Khác biệt theo nhóm: vùng, thành thị/nông thôn, giới, thu nhập, dân tộc (nếu có dữ liệu).
- Bối cảnh quốc tế: Việt Nam đứng đâu so với khu vực / nhóm thu nhập tương đương.
- Nếu nguồn mâu thuẫn: khoảng giá trị + giải thích.

## 3. Nguyên nhân
- **Sơ đồ nhân quả** (Mermaid `flowchart`): nguyên nhân → vấn đề → tác động, kèm vòng phản hồi nếu có.
- Bảng nguyên nhân:

| Nguyên nhân | Cơ chế | Bằng chứng chính | Loại bằng chứng | Độ mạnh |
|---|---|---|---|---|
| … | … | [Nghiên cứu] … (nguồn, năm) | meta-analysis / quasi-experiment / tương quan / ý kiến | Mạnh/TB/Yếu |

- Ghi rõ chỗ nào chỉ là tương quan, chưa chứng minh nhân quả.

## 4. Tác động
- Lên cá nhân, gia đình, kinh tế, ngân sách, xã hội — tách tác động đã đo được với tác động dự báo/giả thuyết.

## 5. Các góc nhìn
- Mỗi bên liên quan một tiểu mục: lập trường ở dạng mạnh nhất, lý lẽ, bằng chứng họ dựa vào, điểm yếu bị phản biện.
- Đoạn ngắn **"Bằng chứng nói gì vs. giá trị nào đang được cân nhắc"**: tách rõ câu hỏi thực nghiệm với đánh đổi giá trị.

## 6. Giải pháp hiện có & hiệu quả

| Giải pháp / chính sách | Ai thực hiện, từ khi nào | Kết quả đo được | Độ mạnh bằng chứng | Chi phí / hạn chế |
|---|---|---|---|---|

- Có thể thêm `timeline` các chính sách chính.

## 7. Kinh nghiệm quốc tế
- 2–4 trường hợp liên quan: đã làm gì, kết quả, vì sao — và **khả năng áp dụng cho Việt Nam** (bối cảnh nào giống/khác).

## 8. Khoảng trống dữ liệu & câu hỏi mở
- Dữ liệu thiếu, nghiên cứu chưa có, điểm còn tranh cãi.

## (Nếu chủ đề nhạy cảm) Hỗ trợ
- Kênh hỗ trợ đã kiểm chứng còn hoạt động.

## Nguồn
1. [Tiêu đề](URL) — Tổ chức, ngày/năm xuất bản (hoặc "không ghi ngày"), số liệu năm … Nhãn: chính thức / quốc tế / peer-reviewed / think tank / báo chí / MXH.
```

---

## Template B — So sánh (Compare)

```markdown
# So sánh [A, B, …] về [vấn đề]

> **Giả định & phạm vi:** …

## TL;DR
- 3–6 gạch đầu dòng, mỗi con số kèm `(nguồn, năm)` ngay trong dòng: khác biệt cốt lõi, kết quả mỗi bên, bài học chính cho Việt Nam, mức độ chắc chắn.

## 1. Tiêu chí so sánh
- Liệt kê tiêu chí và vì sao chọn (ví dụ: chỉ số kết quả, công cụ chính sách, chi tiêu công % GDP, thời điểm bắt đầu, bối cảnh văn hoá–kinh tế, thể chế).

## 2. Bảng so sánh

| Tiêu chí | A | B | Việt Nam (tham chiếu) |
|---|---|---|---|
| Chỉ số X | giá trị (năm, nguồn) | giá trị (năm, nguồn) | … |

- Mỗi ô số liệu có năm — kể cả mức trợ cấp/chi tiêu (năm áp dụng mức đó); nếu năm/định nghĩa khác nhau giữa các cột, đánh dấu ⚠️ và giải thích.
- **Biểu đồ so sánh** (Mermaid `xychart-beta`) cho 1–2 chỉ số quan trọng nhất; có thể thêm `timeline` chính sách của từng bên.

## 3. Phân tích bối cảnh từng trường hợp
- Mỗi trường hợp một tiểu mục: vấn đề xuất phát, chính sách đã dùng (theo thời gian), kết quả đo được, đánh giá độc lập, yếu tố bối cảnh giải thích kết quả, phản biện.

## 4. Các góc nhìn & tranh luận
- Các phe trong tranh luận (ở các nước được so sánh và ở Việt Nam), mỗi phe một gạch: lập trường ở dạng mạnh nhất, lý lẽ, bằng chứng, điểm bị phản biện.
- Đoạn **"Bằng chứng nói gì vs. giá trị nào đang được cân nhắc"**.

## 5. Bài học & khả năng áp dụng cho Việt Nam
- Điều gì có vẻ hiệu quả / không hiệu quả, với mức độ chắc chắn.
- Điều kiện để áp dụng: năng lực ngân sách, thể chế, văn hoá, cấu trúc lao động, dữ liệu.
- Tách khuyến nghị dựa trên bằng chứng với lựa chọn phụ thuộc giá trị.

## 6. Hạn chế của phép so sánh
- Khác biệt định nghĩa và năm số liệu; quy mô dân số; yếu tố gây nhiễu (confounder); chọn trường hợp (selection) và survivorship bias; nhân quả khó tách vì nhiều chính sách cùng lúc.

## Nguồn
1. …
```

---

## Mermaid snippets

Trend (line):
```mermaid
xychart-beta
  title "Chỉ số X, 2005–2024"
  x-axis [2005, 2010, 2015, 2020, 2024]
  y-axis "đơn vị" 0 --> 10
  line [ … sourced values … ]
```
Then a line under it: *Nguồn: … (số liệu các năm …).*

Causal map:
```mermaid
flowchart LR
  C1["Nguyên nhân 1"] --> P(("Vấn đề"))
  C2["Nguyên nhân 2"] --> P
  P --> I1["Tác động 1"]
  P --> I2["Tác động 2"]
  I1 -. vòng phản hồi .-> C1
```

Policy timeline:
```mermaid
timeline
  title Chính sách chính
  2005 : Chính sách A
  2015 : Chính sách B
```

Write Mermaid labels in Vietnamese with diacritics, wrapped in double quotes (`A["Mức sinh giảm"]`, `title "..."`); avoid unescaped double quotes inside a label. Quoting is what keeps parentheses, commas and accents from breaking the parser.
