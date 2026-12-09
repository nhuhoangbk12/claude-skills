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
