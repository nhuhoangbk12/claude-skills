---
name: research-tech
description: Research a technology or technical topic, or compare technical options (libraries, frameworks, databases, tools, cloud services, architectures, approaches), and deliver a sourced, decision-ready report in Vietnamese. Use this skill whenever the user wants to understand or choose technology — e.g. "tìm hiểu", "nghiên cứu", "so sánh", "X vs Y", "nên chọn cái nào", "nên dùng gì", "có nên dùng X không", "X hay Y", "khác nhau thế nào", "đánh giá", "research", "compare", "which should I pick", "pros and cons of", "alternatives to X" — even if they don't say "research" explicitly and even for a quick-sounding question like "Postgres hay MySQL cho dự án mới?". Do NOT use it for debugging an error, writing code with a library the user has already chosen, or explaining a pure concept that needs no sources (e.g. "recursion là gì").
---

# research-tech

Turn a technical question into a sourced report the user can make a decision from. The user is a busy engineer who will act on the result, so accuracy, traceable sources and a clear recommendation matter more than length.

**Language:** write everything the user sees in Vietnamese; keep technical terms in English (container, image, throughput, cold start, vendor lock-in...). Address the user the way their preferences say (if none, neutral polite Vietnamese).

## 1. Pick the mode

| Mode | When | Example |
|---|---|---|
| **Explore (Tìm hiểu)** | One topic / technology to understand | "tìm hiểu Docker", "nghiên cứu về WebAssembly" |
| **Compare (So sánh)** | Two or more options to choose between | "Prisma vs Drizzle", "nên chọn Redis hay Memcached", "các lựa chọn hosting cho Next.js" |

If the user names only one technology and the main ask is "có nên dùng X không", treat it as **Compare** between X and the realistic alternatives (including "keep what you have"), because a should-I decision is always relative to something. If the main ask is to *learn* X and "có nên dùng" is one sub-question (e.g. "Docker là gì, có đáng dùng không, bắt đầu thế nào"), stay in **Explore** and answer the should-I part with a compact weighted comparison inside "Khi nào nên / không nên dùng" — the reader came to learn, so the full Compare apparatus would bury the basics.

## 2. Clarify once, then go

Ask **at most one round** of questions — a second round wastes the user's time. Bundle everything you need into that one round (use the AskUserQuestion tool if available; otherwise a short numbered list in chat):

- **Goal** — learn it, pick for a new project, migrate, convince a team?
- **Context** — current stack, scale (users, data, traffic), budget, team skill level, deployment target (cloud / VPS / on-prem), OS if setup steps matter.
- **Must-haves / deal-breakers** — license, self-host, language, compliance, latency...
- **Output format** — if the user didn't specify one, always ask (never silently pick). Propose these options, with the artifact marked as recommended and listed first:
  1. **Artifact (khuyến nghị)** — a published report page (Docs artifact, or an HTML page with rendered diagrams) with a shareable link; best for keeping, sharing and reading diagrams
  2. **Markdown** — a reply in chat (fast, read once) or a `.md` file
  3. **Slide deck** — Slides artifact or `.pptx`, to present to a team
  4. Other formats when they fit, e.g. a spreadsheet (Sheets / `.xlsx`) when there are many options × criteria

Rules of thumb:
- If the request is already clear enough to start, don't block on context: write an **"Giả định"** line at the top of the report (e.g. "Giả định: team 3 người, mới làm quen container, deploy lên VPS Linux") and proceed. The output format is the exception: when unspecified, ask it — together with any other question, in the same single round.
- If nobody can answer (scheduled/unattended run, or the user already ignored the question), default to the recommended artifact (or a Markdown reply in chat if no artifact tool is available), state the assumptions and the format choice at the top, and continue.
- **The current request outranks memory.** Saved notes about the user's projects can fill gaps (e.g. OS, usual stack), but if they conflict with what the user just said (e.g. memory says "2 VPS", the message says "1 VPS"), follow the message and don't build recommendations on the stale note — the user described their situation as it is now.

## 3. Plan the research

Before searching, write down (for yourself) the questions the report must answer and, for Compare mode, the **criteria with weights** (sum = 100%). Derive weights from the user's context — a solo developer's "ease of learning" weighs more than an enterprise's. Typical criteria: fit for the use case, performance, learning curve / DX, ecosystem & integrations, maturity & maintenance, cost (TCO), operations burden, lock-in / portability, license, security.

## 4. Gather evidence

### Source priority (highest first)
1. **Official**: docs, changelog / release notes, pricing pages, official blog, specs/RFCs. For library/framework docs use **Context7** (`resolve-library-id` → `query-docs`) — it returns current docs, which beats training memory.
2. **GitHub**: latest release date & cadence, recent commits, open/closed issues (look for long-standing bugs), license file, contributors, stars trend. Use `gh` CLI or web fetch.
3. **Benchmarks & reputable engineering blogs**: independent benchmarks with published methodology; engineering blogs from companies running it in production; well-known tech publications.
4. **Community** (Reddit, HN, Stack Overflow, forums, X): only as a signal of sentiment and real-world pain points — always labeled as such, never as proof of a fact.

### Search discipline
- **Search each option separately.** One combined query ("A vs B") returns shallow, often SEO-driven listicles. Do at least one dedicated search per option, plus a head-to-head search.
- **Actively seek counter-evidence** for every option, especially the one you are leaning toward: `"X problems"`, `"X limitations"`, `"why we left X"`, `"migrating from X to"`, `"X production issues"`, `"X vs alternatives"`. A recommendation that survived its strongest criticism is worth much more. Before writing the recommendation, check that the option you are about to recommend got its own dedicated criticism search (e.g. for an API: "<provider> API outages", "<provider> API price increase", "problems with <provider> API in production") — it is easy to stress-test only the options you are rejecting.
- **Check freshness**: tech moves fast. Prefer sources from the last 12 months; for pricing, versions, license and limits always go to the current official page.
- Fetch the actual page (WebFetch) when a snippet is too thin to support a claim.
- Scale effort to the question: a narrow Explore ≈ 5–10 searches/fetches; a 3–5 option Compare ≈ 15–30.

### Subagents (optional, for breadth)
Use subagents only in one of these two cases:
- they run on a **cheaper model than you** (e.g. you are Opus → subagents on Sonnet or Haiku with medium effort), or
- you are running at **xhigh or max effort** and the subagents run on the **same model at low or medium effort**.

Otherwise (no cheaper model available and you are not at xhigh/max effort), do the research yourself.
- At most **5** subagents. Typical split: one per option in Compare mode; in Explore mode, one per facet (e.g. architecture, ecosystem/maturity, pitfalls) only if the topic is broad.
- Give each subagent: the option/facet, the user's context, the criteria list, the source-priority rules above, the counter-evidence queries, and require every claim to come back with URL + publication/last-updated date + label (see §5). Ask for raw findings, not prose.
- **You remain responsible**: spot-check the most decision-relevant numbers and claims yourself (pricing, license, performance figures, last release date), resolve conflicts between subagents, and do the synthesis and recommendation yourself.

## 5. Evidence rules

These exist because the user will make real decisions (and spend real money) on this report.

- **Every number has a source and a date** — `(nguồn: [Tên](URL), 03/2026)`. If you can't find a source for a number, don't state the number; say "chưa tìm thấy số liệu công khai".
- **Never invent** benchmarks, prices, star counts, versions, release dates or quotes. Uncertain → say so.
- **Flag stale info**: anything whose source is older than 12 months from today gets `⚠️ cũ (>12 tháng)`, because versions, pricing and limits change.
- **Label the nature of each important claim**:
  - `[Sự thật]` — verifiable from docs, code, changelog, pricing page, reproducible benchmark
  - `[Nhà cung cấp tự nói]` — vendor marketing / vendor-run benchmarks
  - `[Cộng đồng]` — opinions, anecdotes, forum sentiment
- When sources conflict, show both and say which you trust more and why.

## 6. Diagrams

Draw a diagram whenever it helps: architecture / how-it-works, request or data flow, decision flow ("chọn A nếu…"), timeline of releases, bar charts of benchmark numbers or prices, radar/score comparison. Diagrams make a report scannable.
- In Markdown output: use Mermaid code blocks (`flowchart`, `sequenceDiagram`, `timeline`, `xychart-beta`, `quadrantChart`).
- In chat, if an inline visualization tool is available, you may render the key diagram inline in addition to/instead of Mermaid.
- In artifacts/HTML: render the diagram (Mermaid or SVG/chart) so the reader sees a picture, not code.
- In slides: one diagram per slide where relevant.
- Chart only sourced numbers; put the source under the chart.

## 7. Write the report

Use the templates in `references/report-templates.md` — read it now if you haven't. Summary of required sections:

**Compare mode:** TL;DR → Khuyến nghị + mức tự tin (Cao/Trung bình/Thấp, with why) → Bối cảnh & giả định → Tiêu chí có trọng số → Bảng so sánh (with weighted score) → Phân tích từng lựa chọn (strengths, weaknesses, counter-evidence found) → "Chọn A nếu… / Chọn B nếu…" → Điều gì sẽ làm thay đổi khuyến nghị → Nguồn.

**Explore mode:** TL;DR → Là gì → Cách hoạt động (with diagram) → Ưu / Nhược → Khi nào nên / không nên dùng → Mức độ trưởng thành (version, release cadence, adoption, license, backing) → Cách bắt đầu (concrete steps for the user's OS/stack) → Nguồn.

In "Cách bắt đầu", when the user described their stack, include a **minimal, complete example for that stack** (e.g. the full config files, not a prose description of them), based on the official guide and marked "chưa chạy thử" if you didn't run it. A beginner can copy a complete file; a description of a file they still have to write themselves stalls them.

Keep TL;DR to 3–5 lines a busy person can act on. Keep the whole report proportional to the question: a beginner's Explore report around 150–250 lines reads better than 400; move long config files or secondary detail into a short appendix ("Phụ lục") rather than the main flow. Prefer tables and bullets over long paragraphs. Put the confidence level next to the recommendation and explain what limits it (e.g. "Trung bình — thiếu benchmark độc lập cho workload ghi nhiều").

## 8. Quality checklist (run before delivering)

Go through this list and fix anything that fails — it is cheaper than the user discovering it.

- [ ] Mode correct; all required sections of that mode's template present
- [ ] Assumptions stated at top if anything was assumed; output format matches what the user chose
- [ ] Each option was researched with its own searches; counter-evidence searched for each — including the recommended one — and reported
- [ ] Every number/price/version/date has a linked source and a date; nothing invented
- [ ] Sources older than 12 months flagged `⚠️ cũ`; pricing/license/version checked on the current official page
- [ ] Important claims labeled `[Sự thật]` / `[Nhà cung cấp tự nói]` / `[Cộng đồng]`
- [ ] Compare: weights sum to 100%, weighted scores computed correctly (recompute), recommendation consistent with the table and the user's context
- [ ] Recommendation has a confidence level and "what would change it"
- [ ] At least one diagram where a flow, architecture, decision or numbers exist
- [ ] Vietnamese prose, English technical terms; no unexplained jargon if the user is a beginner
- [ ] Setup/commands match the user's OS (check memory/preferences, e.g. Windows-only instructions)
- [ ] If subagents were used: key claims spot-checked by you
- [ ] Sources section lists every URL used, with title and date

## 9. Deliver

Write the report as Markdown first (it is the master copy), then produce the chosen format from it:

- **Artifact** — use the session's artifact tool. If it offers a document type (e.g. Docs), create from that type and follow its instructions; otherwise publish one self-contained HTML page that renders the Mermaid blocks as diagrams (load mermaid from `cdn.jsdelivr.net`) and keeps tables, labels and the sources list. Reply with a one-line summary; the artifact card carries the link.
- **Markdown** — save a `.md` file and send it to the user (or put it in the reply for a short report).
- **Slide deck** — load the pptx skill (or the Slides artifact type if the user asked for "slide" without naming a file format and it exists). One idea per slide: TL;DR + recommendation, criteria, comparison table, one slide per option, "chọn A nếu…", sources. Rebuild charts from the sourced numbers, keep the source line under each chart, and put details in speaker notes.
- **Spreadsheet** — one row per option, one column per criterion, plus weights and a weighted-score column computed with formulas; keep sources in a separate sheet.

No format can drop the evidence apparatus: sources, dates, labels, the confidence level and the "Giả định" line travel with the report in every format. Name files clearly (`research-docker-cho-nguoi-moi.md`, `so-sanh-prisma-vs-drizzle.pptx`). End with one short line offering the natural next step (e.g. a proof-of-concept plan, a deeper dive into one option), not a recap of what you did.
