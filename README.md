# Claude Skills
My skill to support working 

## Skills

### [research-tech](research-tech/)

Researches a technology or technical topic, or compares technical options (libraries, frameworks, databases, tools, cloud services, architectures, approaches), then delivers a sourced, decision-ready report in Vietnamese (technical terms kept in English).

**Triggers:** "tìm hiểu", "nghiên cứu", "so sánh", "X vs Y", "nên chọn cái nào", "có nên dùng X không"...

**Modes**
- **Explore (Tìm hiểu):** one topic → TL;DR, what it is, how it works, pros/cons, when to use / not use, maturity, how to get started, sources.
- **Compare (So sánh):** two or more options → TL;DR + recommendation with confidence level, weighted criteria, comparison table, per-option analysis, "choose A if… / B if…", what would change the recommendation, sources.

**How it works**
- Asks at most one round of clarifying questions (goal, context: stack, scale, budget, team level; must-haves). If the request is already clear, states assumptions and proceeds.
- If no output format is given, asks and proposes: artifact (recommended), markdown, slides / pptx, or other fitting formats.
- Source priority: official docs, changelog, pricing → GitHub (releases, commits, issues, license) → reputable benchmarks and blogs → community (sentiment only, labeled). Uses Context7 for library docs.
- Searches each option separately and actively looks for counter-evidence ("X problems", "why we left X"), including for the recommended option.
- Every number has a source and date; info older than 12 months is flagged; claims are labeled fact / vendor claim / community opinion; no invented data.
- Draws diagrams wherever possible (flows, architecture, decision trees, charts).
- Uses subagents only on a cheaper model than the main agent (max 5); the main agent verifies and synthesizes.
- Runs a quality checklist before answering.

**Files:** `SKILL.md`, `references/report-templates.md`, `evals/` (2 test cases: Docker for beginners, local vs public AI).

### [research-non-tech](research-non-tech/)

Researches a non-technical, real-world issue (society, economy, demography, education, health, housing, finance, labor, family, environment, culture, policy impact...) or compares how countries, regions, policies or solutions handle it, then delivers a balanced, multi-perspective, evidence-based report in Vietnamese with sourced statistics and diagrams. For technology choices, use `research-tech`.

**Triggers:** "tìm hiểu vấn đề", "thực trạng", "nguyên nhân và giải pháp", "vì sao ... ngày càng", "tác động của chính sách", "kinh nghiệm quốc tế", "so sánh Nhật và Hàn về ..."

**Modes**
- **Explore (Tìm hiểu):** one issue → TL;DR, scope, definitions & measurement, scale & trend, causes (with evidence strength), impacts, stakeholder perspectives, existing solutions & their effectiveness, international experience, data gaps, sources.
- **Compare (So sánh):** two or more countries / policies / solutions → TL;DR, comparison criteria, comparison table (every figure with its year), context of each case, perspectives & debate, lessons and transferability to Vietnam, limits of the comparison, sources.

**How it works**
- Asks at most one round of clarifying questions (purpose, geography, time frame, target group, depth: Nhanh / Tiêu chuẩn / Chuyên sâu). Defaults to Vietnam with international context; states assumptions if the request is already clear.
- If no output format is given, asks and proposes: artifact (recommended), markdown, PowerPoint, Word / PDF.
- Source priority: official statistics (Cục Thống kê, ministries) → international organizations (UN, World Bank, WHO, OECD...) → peer-reviewed research → think tanks / NGOs → quality journalism → social media (perception only). `references/sources.md` lists concrete sources and Vietnam data pitfalls.
- Searches in both Vietnamese and English, each country / policy / stakeholder separately, and looks for counter-evidence.
- Every number carries source + data year + definition; conflicting figures shown as a range; own calculations marked; stale data (> ~3 years) flagged; nothing invented.
- Rates each cause's evidence strength (Mạnh / Trung bình / Yếu) and labels claims `[Số liệu]` / `[Nghiên cứu]` / `[Quan điểm]` / `[Giai thoại]`.
- Steelmans every stakeholder, separates evidence from value judgments, gives no personal verdict on contested political or moral questions, and checks for survivorship bias, anecdotes and Western framing.
- Handles sensitive topics informationally, never names private individuals, and adds verified support contacts.
- Draws causal maps, trend charts, policy timelines and comparison charts from sourced numbers.
- Uses subagents only on a cheaper model than the main agent (max 5); runs a quality checklist before answering.

**Files:** `SKILL.md`, `references/report-templates.md`, `references/sources.md`, `evals/` (3 test cases: extra-tutoring pressure, population ageing in Vietnam, Japan vs Korea low fertility).
