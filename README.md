# Claude Skills

Personal Claude skills for research and network design work. Each skill lives in its own folder and writes its output in Vietnamese, keeping technical terms in English.

| Skill | Use it for |
|---|---|
| [research-tech](research-tech/) | Understanding or choosing a technology |
| [research-non-tech](research-non-tech/) | Understanding a social, economic or policy issue |
| [network-hld](network-hld/) | High-level design (or review) of an enterprise network |

## Install

- **Claude (web, desktop, mobile):** zip one skill folder (the zip must contain the folder with its `SKILL.md`, e.g. `research-tech/SKILL.md`) and upload it in the Skills section of Claude's settings.
- **Claude Code:** copy the skill folder into your personal skills folder (`%USERPROFILE%\.claude\skills\` on Windows, `~/.claude/skills/` on macOS/Linux) or into a project's `.claude/skills/` folder.

## Evals

Each skill has an `evals/` folder:

- **Output-quality cases:** one folder per case with `prompt.md` (the user request), `case.yaml` (expected outcome) and `graders/` (one check per file). Run them with the skill-creator skill, e.g. ask Claude: "dùng skill-creator chạy evals của research-tech".
- **Triggering:** `trigger-queries.json` lists realistic requests that should and should not activate the skill, including near-misses that belong to a sibling skill. Use it with skill-creator's description optimization whenever a `description` changes. Keep each description under the 1024-character limit; the research-non-tech and network-hld descriptions are already close to it.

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
- Uses subagents (max 5) only on a cheaper model than the main agent, or on the same model at low/medium effort when the main agent runs at xhigh/max effort; the main agent verifies and synthesizes.
- Runs a quality checklist before answering.

**Files:** `SKILL.md`, `references/report-templates.md`, `evals/` (2 test cases: Docker for beginners, local vs public AI; `trigger-queries.json`).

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
- Uses subagents (max 5) only on a cheaper model than the main agent, or on the same model at low/medium effort when the main agent runs at xhigh/max effort; runs a quality checklist before answering.

**Files:** `SKILL.md`, `references/report-templates.md`, `references/sources.md`, `evals/` (3 test cases: extra-tutoring pressure, population ageing in Vietnam, Japan vs Korea low fertility; `trigger-queries.json`).

### [network-hld](network-hld/)

Produces a high-level design (HLD) for an enterprise network — HQ / campus LAN, branches, WAN / SD-WAN, Internet edge, Wi-Fi, security zones, IP plan, routing, redundancy — as a Vietnamese design document (technical terms kept in English) with topology diagrams. Also covers large, critical or multi-tenant campuses (airports, hospitals, factories, universities, malls) and reviews of existing designs. For plain product comparisons, use `research-tech`.

**Triggers:** "thiết kế mạng cho công ty", "thiết kế hệ thống mạng", "HLD mạng", "quy hoạch mạng", "kết nối các chi nhánh", "triển khai SD-WAN", "thiết kế mạng sân bay"...

**How it works**
- Asks at most one round of clarifying questions (sites & users, output format, vendor & cost, the biggest architectural unknown). If the request is already clear, states assumptions and proceeds.
- If no output format is given, asks and proposes: artifact (recommended), markdown, Word, slides.
- Vendor-neutral by default (device roles + capability requirements); optional vendor option sets and BOM with every price sourced and dated, recurring licenses and 3–5-year TCO.
- Keeps the HLD / LLD boundary: architecture decisions, no configs or port maps.
- Works in order: requirements → site tiers (or building/zone types for one large campus) → key decisions with alternatives → design areas → sizing with arithmetic shown → IP plan recomputed → rollout → risks and LLD to-do list.
- Required content: assumptions, overall + per-tier + segmentation diagrams (Mermaid, quoted labels), zone-to-zone policy matrix, summarizable IP plan, failure-scenario table (incl. loss of the hub site), design decision log.
- Large campuses: fiber backbone with two core rooms in separate buildings, VRF per tenant group, OT/IT separation (IEC 62443), public Wi-Fi sized by peak occupancy, systems owned by others (e.g. ATC) shown as demarcation only. Looks up public figures when the user names a real facility for scale.
- Vietnam notes: carrier diversity, international links for SaaS, power/UPS, regulations to verify before citing.
- Neutral voice inside the document; runs a quality checklist before delivering.

**Files:** `SKILL.md`, `references/design-guidelines.md`, `references/hld-template.md`, `evals/` (4 test cases: HQ + 4 branches with SD-WAN, 8-floor office with call center and BOM, 30-store retail chain with POS, airport at Long Thành / Gia Bình scale; `trigger-queries.json`).
