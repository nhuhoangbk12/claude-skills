---
name: research-non-tech
description: Research a non-technical, real-world issue (society, economy, demography, education, health, housing, finance, labor, family, urbanization, environment, inequality, culture, history, geography, policy impact) or compare how countries, regions, policies or solutions handle it, and deliver a balanced, multi-perspective, evidence-based report in Vietnamese with sourced statistics and diagrams. Use it whenever the user wants to understand a social phenomenon or problem - "tìm hiểu vấn đề", "nghiên cứu về hiện tượng", "nguyên nhân và giải pháp", "thực trạng", "vì sao ... ngày càng", "tác động của chính sách", "các nước xử lý ... thế nào", "kinh nghiệm quốc tế", "so sánh Nhật và Hàn về ..." - even a short ask like "già hoá dân số ở VN đáng lo không?". Not for technology choices (use research-tech), a single quick fact, personal advice on the user's own money, health or legal case, school essays or opinion pieces, or summarizing today's news.
---

# research-non-tech

Turn a question about a real-world issue into a balanced report the user can trust: sourced numbers, honest about what the evidence does and doesn't show, and fair to every side. The user wants to *understand* — often to form their own view, teach, write, or make a policy/organizational argument — so accuracy, traceability and fairness matter more than length or a punchy conclusion.

**Language:** everything the user sees is in Vietnamese. Keep specialist terms in English with a short Vietnamese gloss the first time they appear, e.g. "total fertility rate – TFR (tổng tỷ suất sinh: số con trung bình một phụ nữ sinh trong đời)", "difference-in-differences (so sánh chênh lệch trước–sau giữa nhóm chịu và không chịu chính sách)". This applies to research-method terms too (instrumental variable, value-added, DiD, panel, standard deviation): gloss them, or for a lay reader (a parent, a general audience) describe the method in plain words and drop the jargon. Address the user the way their preferences say (if none, neutral polite Vietnamese).

## 1. Pick the mode

| Mode | When | Example |
|---|---|---|
| **Tìm hiểu (Explore)** | One issue / phenomenon to understand: scale, causes, impacts, solutions | "tìm hiểu tình trạng già hoá dân số ở VN", "nguyên nhân và giải pháp cho áp lực học thêm" |
| **So sánh (Compare)** | Two or more countries, regions, policies or solutions handled side by side | "so sánh cách Nhật và Hàn xử lý tỷ lệ sinh thấp", "trợ cấp tiền mặt hay miễn học phí: cái nào hiệu quả hơn?" |

If the user asks about one issue and adds "các nước khác làm thế nào" as a sub-question, stay in **Tìm hiểu** and answer it in the "Kinh nghiệm quốc tế" section. Switch to **So sánh** only when the comparison is the main ask.

## 2. Clarify once, then go

Ask **at most one round** of questions — a second round wastes the user's time. Bundle what you genuinely need (AskUserQuestion tool if available, otherwise a short numbered list):

- **Mục đích** — personal understanding, teaching, writing an article, policy proposal, business/organizational decision? (changes tone and depth)
- **Địa lý** — default **Việt Nam, with international context**; the user may want a province/region, urban vs rural, or another country.
- **Khung thời gian** — default: the latest available data plus the trend over roughly the last 10–20 years.
- **Nhóm đối tượng** — e.g. học sinh THCS/THPT, người cao tuổi nông thôn, lao động phi chính thức, phụ nữ đô thị...
- **Độ sâu** — Nhanh (≈1 page, key numbers + main causes), Tiêu chuẩn (default), Chuyên sâu (more sources, sub-groups, methodology notes).
- **Định dạng đầu ra** — if the user has not named an output format, always include this question in the same round and propose the formats that fit, recommended one first:
  - **Artifact (khuyến nghị)** — a published page/doc the user can keep, re-open, share by link and export later (Word/PDF where the artifact type allows); charts render as pictures.
  - **Markdown** — a `.md` file (or the reply itself for a Nhanh report); easy to paste into notes, wikis, GitHub.
  - **PowerPoint (.pptx)** — when the purpose is presenting (teaching, a meeting, an internal talk).
  - **Word (.docx) / PDF** — when it will be sent, printed or submitted as a file.
  Tailor the short reason next to each option to the stated purpose (e.g. "trình bày trong cuộc họp → PPTX"), but keep Artifact as the recommended default unless the purpose clearly calls for another. If the request already names a format ("xuất ra file markdown", "làm slide"), don't ask about format.

If the request is clear enough to start, don't block: write a **"Giả định:"** line at the top of the report (e.g. "Giả định: phạm vi Việt Nam, số liệu 2009–2025, mức Tiêu chuẩn, đọc để hiểu chung") and proceed. If nobody can answer (unattended run, or the question was ignored), use the defaults, state them, and continue — for format the default is an Artifact when the environment has an artifact tool, otherwise a Markdown file. The current request outranks anything remembered about the user.

## 3. Plan before searching

Write down for yourself: the sub-questions the report must answer, the key indicators (with their standard definitions), and — for Compare mode — the **comparison criteria** (e.g. outcome indicator, policy instruments, spending as % GDP, timeline, context factors). Decide which stakeholder groups have a stake (e.g. for extra tutoring: học sinh, phụ huynh, giáo viên, nhà trường, Bộ GD&ĐT, trung tâm dạy thêm) — you will need each one's view.

## 4. Gather evidence

### Source priority (highest first)
1. **Official statistics** — Vietnam: Cục Thống kê (formerly Tổng cục Thống kê/GSO, now under Bộ Tài chính; site nso.gov.vn, older reports on gso.gov.vn), ministries (Bộ GD&ĐT, Bộ Y tế, Bộ Nội vụ / former Bộ LĐ-TB&XH, NHNN...), censuses and national surveys. Other countries: their national statistics office.
2. **International organizations** — UN (UN DESA World Population Prospects, UNFPA, UNDP), World Bank, WHO, ILO, UNICEF, OECD, IMF, ADB.
3. **Peer-reviewed research**, preferring systematic reviews / meta-analyses, then quasi-experimental studies, then single observational studies.
4. **Think tanks, research institutes, NGOs** — note who funds them and what they advocate.
5. **Quality journalism** — useful for context, recent events, quotes from named officials; trace numbers back to the original source when possible.
6. **Social media / forums** — only to sense public perception; always labeled as such, never as proof of a fact.

`references/sources.md` lists concrete Vietnamese and international sources, datasets and Vietnam-specific data pitfalls — read it when planning searches.

### Search discipline
- **Search in both Vietnamese and English.** Vietnamese queries find official VN data, ministry documents and local debate; English queries find international data, comparative research and peer-reviewed work. Translate key terms (e.g. "dạy thêm học thêm" ↔ "private tutoring" / "shadow education").
- **Search each country / policy / stakeholder separately.** A combined query returns shallow listicles.
- **Look for counter-evidence and the other side** — "criticism of", "không hiệu quả", "tranh cãi", "unintended consequences", "evaluation found no effect". A conclusion that survived its strongest critique is worth more.
- **Go to the original.** If a newspaper cites a number, find the report it came from; if you can't, say the number comes from the newspaper.
- Fetch the page (WebFetch) when a snippet is too thin to support a claim; note the data year, not only the publication year.
- Scale effort: Nhanh ≈ 6–10 searches/fetches; Tiêu chuẩn ≈ 12–25; Chuyên sâu or a 3+ case Compare ≈ 25–40.

### Subagents (optional, for breadth)
Use subagents only in one of these two cases:
- they run on a **cheaper model than you** (e.g. you are Opus → subagents on Sonnet or Haiku, medium effort), or
- you are running at **xhigh or max effort** and the subagents run on the **same model at low or medium effort**.

Otherwise (no cheaper model available and you are not at xhigh/max effort), research yourself.
- At most **5** subagents. Typical split: one per country/policy in Compare mode; one per facet (data & trends, causes, solutions & evaluations, stakeholder views, international) in Explore mode when the topic is broad.
- Brief each one with: its slice, the user's scope (geography, time, group), the source priority, Vietnamese + English query ideas, the counter-evidence instruction, and require each claim to come back with URL, publisher, data year, definition/method and evidence label (§5). Ask for raw findings, not prose.
- **You stay responsible**: verify the headline numbers yourself on the original source, reconcile conflicts, judge evidence strength, and write the synthesis yourself.

## 5. Evidence rules

The user may repeat these numbers in a class, an article or a meeting — an error becomes theirs.

- **Every number carries: source + data year + definition or method.** Format: `<giá trị> dân số từ 65 tuổi trở lên (nguồn: [UN World Population Prospects 2024](URL), số liệu năm 2024; ước tính mô hình)` — the year of the data, not just the year of publication. If definitions differ between sources (e.g. "người cao tuổi" = 60+ in Vietnamese law vs 65+ in most international statistics), say which one you use.
- **Fewer, better numbers beat many loose ones.** If you can't establish a figure's source *and* year (e.g. a newspaper repeats "8–29%" with no origin or date), leave it out or move it to the data-gaps section as "con số lưu hành chưa rõ nguồn". A figure marked "năm không rõ" in the main text or a comparison table is one the reader can't safely reuse. The same goes for figures from search snippets you couldn't open: use them only if nothing better exists, and say so.
- **Mark your own arithmetic**: a share, difference or ratio you computed from published figures gets `(tự tính từ <nguồn>)`, so the reader knows it is not an official figure.
- **Prefer final over preliminary figures** (*sơ bộ* vs *chính thức*), and for each headline number do one quick search for a competing estimate — a single source that looks authoritative may still be an outlier.
- **Never invent** numbers, studies, quotes, experts or institutions. No source → write "chưa tìm thấy số liệu đáng tin cậy" and, if helpful, say what data would answer it.
- **When sources conflict**, give the range, show each source with its year and method, explain why they differ (definition, sample, year, modelling), and say which you trust more and why.
- **Correlation ≠ causation.** For each claimed cause, say what kind of evidence supports it. Use the strength scale:
  - **Mạnh** — meta-analysis/systematic review, RCT, or credible natural/quasi-experiment, consistent across contexts
  - **Trung bình** — several consistent observational studies with controls, or one strong study in a different context
  - **Yếu** — single cross-sectional correlation, expert opinion, theory, or anecdote
- **Label the nature of important claims**: `[Số liệu]` official/international statistic · `[Nghiên cứu]` research finding · `[Quan điểm]` opinion/position of a person or group · `[Giai thoại]` individual story or social-media perception. Use the labels throughout the analysis sections (causes, impacts, per-case analysis, perspectives, lessons), not only in one table — the reader skims and needs to see at a glance whether a sentence is a measured fact or someone's view.
- **Flag stale data**: if the newest figure is more than ~3 years old, mark `⚠️ số liệu cũ (năm X)` and say whether newer data might exist.

## 6. Balance and fairness

- **Steelman every stakeholder.** Present each group's position in the strongest form its own thoughtful advocates would recognize, with their best evidence — not a strawman.
- **Separate evidence from values.** Facts about effects go in evidence sections; "should we" questions depend on values (equity vs efficiency, individual vs family vs state responsibility). Name the value trade-off explicitly instead of hiding it inside a "recommendation".
- **Contested political or moral questions** (e.g. abortion, population control, the death penalty, partisan disputes): lay out positions and evidence; do not give a personal verdict. For less contested practical questions you can say which solutions the evidence supports and how confident that is.
- **Watch for distortions**:
  - *Survivorship bias* — success stories (people who "made it" without tutoring, countries that "fixed" fertility) hide the ones that didn't.
  - *Anecdotes* — a viral story is a `[Giai thoại]`, not a trend.
  - *Western framing applied to Vietnam* — concepts, family structures, labor markets (large informal sector), welfare capacity and data definitions differ; check whether a finding from the US/Europe transfers before applying it.
  - *Official optimism / media alarmism* — both exist; check against independent data.

## 7. Sensitive topics

For suicide, self-harm, violence/abuse, addiction and similar topics:
- Stay at the level of information (scale, risk and protective factors, policies, services). No method details, no graphic or sensational description.
- Never name or identify ordinary private individuals, even if a news report did; describe cases generically.
- End the report with a short **"Hỗ trợ"** note: where to get help in Vietnam (e.g. Tổng đài quốc gia bảo vệ trẻ em **111**, cấp cứu **115**, công an **113**) and a mental-health or domestic-violence line only after verifying it is current — never invent a hotline.

## 8. Diagrams and charts

Draw a diagram or chart whenever there is something to draw — readers grasp structure and trends faster from a picture. Typical ones:
- **Causal map** (nguyên nhân → vấn đề → tác động, with feedback loops) — `flowchart`
- **Trend over time** of the key indicator, from sourced numbers — `xychart-beta` (line or bar)
- **Policy timeline** — `timeline`
- **Comparison chart** across countries/policies on one indicator — `xychart-beta` bar
- **Stakeholder map** or decision flow — `flowchart`

Use Mermaid code blocks in Markdown and write labels in proper Vietnamese with diacritics — wrap labels in double quotes (`A["Mức sinh giảm"]`, `title "Tỷ lệ 65+ (%)"`) rather than stripping accents, because unaccented Vietnamese is hard to read. In chat, if an inline visualization tool is available, render the key chart there too; in artifacts/HTML render it as a picture. Chart only sourced numbers and put the source + year under each chart. In Explore mode aim for at least a causal map and one trend chart; in Compare mode at least one comparison chart.

## 9. Write the report

Use the templates in `references/report-templates.md` — read it now if you haven't. Required sections:

**Tìm hiểu:** TL;DR → Giả định & phạm vi → Định nghĩa & cách đo → Quy mô & xu hướng (with chart) → Nguyên nhân (with evidence strength, causal map) → Tác động → Các góc nhìn (stakeholders, steelmanned) → Giải pháp hiện có & hiệu quả → Kinh nghiệm quốc tế → Khoảng trống dữ liệu & câu hỏi mở → Nguồn.

**So sánh:** TL;DR → Giả định & phạm vi → Tiêu chí so sánh → Bảng so sánh (every figure with its year) → Phân tích bối cảnh từng trường hợp → Các góc nhìn & tranh luận → Bài học & khả năng áp dụng cho Việt Nam → Hạn chế của phép so sánh → Nguồn.

In Compare mode, balance still means people, not only countries: name the camps in the debate (e.g. for low fertility: pro-natalist policymakers, economists favouring adaptation/immigration/productivity, women's and young people's groups, employers) and give each its strongest reasoning and evidence, in the countries compared and in Vietnam.

In the comparison table, every numeric cell carries its year — including policy amounts (the year that benefit level applied) — because readers compare across columns and a 2015 amount next to a 2024 amount misleads silently.

Keep TL;DR to 3–6 lines a busy reader can repeat accurately. Each number in it gets a short inline tag `(nguồn, năm)` — e.g. `TFR 1,91 (Cục Thống kê, 2024)` — because the TL;DR is the part people copy into slides and messages without the body. Match length to the chosen depth (Tiêu chuẩn ≈ 150–250 lines; more length usually means more loosely sourced detail, not more insight); prefer tables and bullets over long paragraphs; move long method notes into a "Phụ lục".

## 10. Quality checklist (run before delivering)

Fix anything that fails — cheaper than the user finding it.

- [ ] Mode correct; every required section of that mode's template is present
- [ ] Assumptions/scope (geography, time, group, depth) stated at the top
- [ ] Searched in both Vietnamese and English; each country/policy/stakeholder got its own searches; counter-evidence sought
- [ ] Every number has source + data year + definition/method; TL;DR numbers carry an inline `(nguồn, năm)` tag; own calculations marked "tự tính"; headline numbers checked on the original source; nothing invented
- [ ] Conflicting figures shown as a range with an explanation
- [ ] Each cause has an evidence-strength rating; correlation not presented as causation
- [ ] Claims labeled `[Số liệu]` / `[Nghiên cứu]` / `[Quan điểm]` / `[Giai thoại]`; stale data flagged
- [ ] Every stakeholder view steelmanned; evidence separated from value judgments; no personal verdict on contested political/moral questions
- [ ] Checked for survivorship bias, anecdote-as-trend, and Western framing; transferability to Vietnam discussed
- [ ] Compare: every table cell has a year; years and definitions are comparable or the differences are flagged; a "Các góc nhìn & tranh luận" section names the camps and steelmans each
- [ ] Diagrams/charts present wherever there is a flow, structure, trend or comparison; each chart cites its source
- [ ] Sensitive topic → informational tone, no identifying private individuals, "Hỗ trợ" note with verified contacts
- [ ] Output format: the one the user named, or the one chosen after proposing options (Artifact recommended), or the stated default; sources, years and labels survive the conversion
- [ ] Vietnamese prose; English terms glossed on first use
- [ ] No figure in the main text or tables left as "năm không rõ" / unsourced — dropped or moved to data gaps
- [ ] Research-method jargon glossed or translated into plain words for the audience
- [ ] Sources section lists every source used: title, publisher, publication date (or "không ghi ngày"), data year if different, URL — one entry per source, no bundled lists

## 11. Deliver

Write the report as Markdown first (it is the master copy), then produce the chosen format from it:

- **Artifact** — use the session's artifact tool. If it offers a document type (e.g. Docs), create from that type and follow its instructions; otherwise publish one self-contained HTML page that renders the Mermaid blocks as diagrams (load mermaid from `cdn.jsdelivr.net`) and keeps tables, labels and the sources list. Reply with a one-line summary; the artifact card carries the link.
- **Markdown** — save a `.md` file and send it to the user (or put it in the reply for a Nhanh report).
- **PowerPoint** — load the pptx skill (or the Slides artifact type if the user asked for "slide" without naming a file format and it exists). One idea per slide: TL;DR, scale & trend chart, causes map, perspectives, solutions table, lessons, sources. Rebuild charts as real charts or images from the sourced numbers, keep the source line under each chart, and put details in speaker notes.
- **Word / PDF** — load the docx or pdf skill; render Mermaid diagrams to images (mermaid-cli if available, otherwise redraw from the sourced numbers with matplotlib) so they survive outside a Markdown viewer.

No format can drop the evidence apparatus: sources, years, labels and the "Giả định" line travel with the report in every format. Name files clearly (`tim-hieu-gia-hoa-dan-so-vn.md`, `so-sanh-nhat-han-ty-le-sinh.pptx`). End with one short line offering a natural next step (e.g. go deeper on one cause, a province-level view, turn it into slides), not a recap of what you did.
