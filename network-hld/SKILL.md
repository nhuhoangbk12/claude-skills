---
name: network-hld
description: Produce a high-level design (HLD) for an enterprise network — HQ / campus LAN, branches, WAN / SD-WAN, Internet edge, Wi-Fi, security zones, IP plan, routing, redundancy — as a Vietnamese design document with topology diagrams. Use it whenever the user wants to design, plan, redesign or upgrade the network of a company, office building, multi-branch organization or large campus (airport, hospital, factory, university, mall), e.g. "thiết kế mạng cho công ty", "thiết kế hệ thống mạng", "HLD mạng", "quy hoạch mạng", "mạng LAN/WAN cho trụ sở và chi nhánh", "kết nối các chi nhánh", "triển khai SD-WAN", "thiết kế mạng sân bay", "network design", even when they only describe their sites and users. Also use it to review an existing network design. Do NOT use it for software architecture, device configs or CLI (low-level design), troubleshooting, home Wi-Fi, or a plain product comparison like "Fortinet hay Palo Alto" (use research-tech).
---

# network-hld

Turn a description of an organization's sites, people and applications into a **high-level network design** that a manager can approve and an engineer can turn into a low-level design (LLD). The reader is usually an IT lead who will defend this design to management and then hand it to an integrator, so every choice needs a reason, and every gap needs to be visible.

**Language & tone:** write everything the user sees in Vietnamese; keep technical terms in English (core, access, uplink, SD-WAN, VLAN, VRF, failover, PoE, oversubscription...). In chat, address the user the way their preferences say. Inside the design document, use a neutral, professional voice (no "sếp/em", no "anh/chị") — the document will be forwarded to management, integrators and auditors, and personal address reads oddly there.

**Scope:** enterprise networks — one head office or campus, optionally many branches, stores or warehouses, connected over WAN / Internet, with an Internet edge and connections to cloud/SaaS or a server room. **Large, critical or multi-tenant campuses** (airports, hospitals, factories, universities, malls) are in scope too: they add a fiber backbone, multi-tenancy, OT/IT separation and public Wi-Fi at scale — read section 15 of `references/design-guidelines.md` for them. Data-center fabrics, cloud VPC internals and systems owned by other operators (e.g. air traffic control) are out of scope: show where they attach and the demarcation, but don't design their insides.

## What "high-level" means here

An HLD decides **architecture**, not **configuration**. Getting this boundary right is what makes the document useful: too shallow and nobody can build from it; too deep and it drowns the decisions in port maps.

| In the HLD | Left for the LLD |
|---|---|
| Site tiers and the reference design of each tier | Port-by-port cabling, rack elevations |
| Topology (layers, redundancy model, link speeds) | Exact interface names, cable IDs |
| WAN / Internet model, carrier diversity, bandwidth sizing | Circuit IDs, ISP order forms |
| Security zones and zone-to-zone policy (allow/deny by intent) | Firewall rule lines, object names |
| IP addressing *scheme* (per-site blocks, per-segment sizing rule), VLAN *convention* | Every subnet and IP assignment |
| Routing protocol choices, summarization boundaries, failover behavior | Timers, route-maps, config snippets |
| QoS class model and trust boundary | Policy-map syntax |
| HA model and failure scenarios | Vendor-specific HA commands |
| Device *roles and capability requirements* (optionally vendor/models + BOM) | Final quote, serial numbers |

## 1. Clarify once, then go

Ask **at most one round** of questions — a second round wastes the user's time. Bundle what you need (use AskUserQuestion if available — at most 4 questions, a text question is fine for the site list; otherwise a short numbered list in chat). Prioritize the inputs that change the architecture most:

1. **Sites & people** (if not given): list of sites, users per site, floors/buildings, growth over 3–5 years.
2. **Output format** — if the user didn't specify one, always ask (never silently pick). Options, artifact first and marked recommended:
   1. **Artifact (khuyến nghị)** — a published design document (Docs artifact, or an HTML page with rendered diagrams) with a shareable link; best for review, comments and export to Word/PDF
   2. **Markdown** — a `.md` file (Mermaid diagrams) or a reply in chat for a quick sketch
   3. **Word `.docx`** — when it must follow a traditional document workflow
   4. **Slide deck** — to present the design to management
3. **Vendor & cost** — default is **vendor-neutral** (device roles + capability requirements). Ask whether they also want concrete vendor/model suggestions and a cost estimate (BOM); if yes, ask for budget range and any vendor preference or constraint (existing gear, team skills, local support).
4. **The biggest unknown** among: where applications live (on-prem server room vs SaaS/cloud), availability needs (e.g. call center, POS, production line), compliance (card payments, banking, personal data), brownfield constraints (equipment or contracts to keep), IT team size (who will operate it — this decides cloud-managed vs self-managed).

Rules of thumb:
- If the request is clear enough to start, don't block on details: put an **"Giả định"** block at the top of the document and proceed. Output format is the exception — ask it in the same single round.
- If nobody can answer (unattended run, or the user ignored the question), choose the most reasonable assumptions, default to vendor-neutral and to the recommended artifact (a `.md` file if no artifact tool exists), state all of that at the top, and continue.
- **The current request outranks memory.** Saved notes about the user's infrastructure can fill gaps, but when they conflict with what the user just said, follow the message.
- **Real-world reference for scale** ("quy mô như sân bay X", "giống toà nhà Y"): look up the reference's public figures (capacity, area, phases, number of buildings) on the web and cite them with source and date, instead of guessing — they drive every sizing number downstream.

## 2. Turn requirements into a design

Read `references/design-guidelines.md` now — it holds the reference designs, sizing rules of thumb, segmentation model, IP scheme, WAN options and Vietnam-specific notes this section relies on. Work in this order, because each step constrains the next:

1. **Requirements table** — business goals, applications and where they run, traffic patterns (to SaaS/Internet vs to HQ/server room vs site-to-site), availability, security/compliance, growth, budget, operations model. Mark each as *given* or *assumed*.
2. **Site tiers** — classify every site into a small number of tiers (e.g. HQ / large branch / small branch / store). One reference design per tier is what makes a 30-site network buildable and operable; per-site snowflakes are the main source of cost and outages in multi-site networks. For one large campus, the "tiers" are building or zone types instead (e.g. terminal, cargo, admin, utility plant, car park), each with its own reference design.
3. **Key decisions first** — for each decision that shapes the rest (LAN layering, WAN model, Internet breakout, segmentation enforcement point, wireless management model, routing), compare 2–3 realistic options against the requirements and pick one. Record them in the decision log (option, why chosen, why the others were not, what would change the choice).
4. **Fill in the design areas** — LAN, Wi-Fi, WAN & Internet edge, segmentation & security, IP plan & VLAN convention, routing, QoS, network services (DHCP/DNS/NTP/AAA), management & monitoring, HA & failure scenarios, scalability.
5. **Sizing** — port counts, PoE budget, uplink oversubscription, WAN/Internet bandwidth per tier, AP count estimate. Show the arithmetic briefly so the reader can redo it with real numbers, and label rule-of-thumb inputs as such.
6. **Check the IP plan arithmetic** — after writing it, recompute: every subnet lies inside its site/zone summary block, no two subnets overlap, nothing lands in a range the plan itself reserves or excludes, and the block sizes hold the host counts with growth. A subnet that collides with its own reserved range is the kind of error an integrator finds only at deployment.
7. **Migration / rollout** (if brownfield or many sites) — phases, pilot site, cutover approach, rollback.
8. **Risks, open questions and LLD to-do list** — what the design assumed that must be confirmed (site survey, ISP availability at each address, power/UPS, cabling quality).

Keep the design **as simple as the requirements allow**: every extra protocol, overlay or HA pair costs money and operator attention. When you add complexity, the decision log should say what requirement forced it.

## 3. Vendor suggestions & BOM (only if the user asked)

- Keep the design vendor-neutral first; then map **device roles** (edge/SD-WAN, firewall, core, access, AP, NAC, management platform) to 1–3 option sets (e.g. one mainstream ecosystem, one cost-optimized, one cloud-managed), each covering all roles so it can actually be bought.
- Research current product lines and prices on the web — product families and prices change, so memory is not good enough. Every price gets a source and date `(nguồn: [Tên](URL), MM/YYYY)`, and is labeled list price, reseller price or estimate. Never invent a price; if none is public, say "cần báo giá từ nhà phân phối".
- Include recurring costs (security/SD-WAN/cloud-management licenses, support contracts) and present a 3-year or 5-year TCO, because subscriptions often exceed hardware cost.
- Label claims `[Sự thật]` (datasheet, pricing page), `[Nhà cung cấp tự nói]` (vendor marketing), `[Cộng đồng]` (forums, anecdotes).
- Recommend getting at least two quotes from local distributors/integrators; Vietnam street prices differ a lot from US list prices.
- Subagents for this research only if they run on a cheaper model than you (e.g. you are Opus → Sonnet/Haiku), or if you are running at xhigh/max effort and they run on the same model at low/medium effort; at most one per option set; spot-check the key prices yourself.

## 4. Diagrams

Diagrams are the part of an HLD people actually look at, so make them clear rather than complete.

Required:
- **Overall topology** — all site tiers, WAN/Internet underlays, overlay (SD-WAN/VPN), cloud/SaaS, server room/DC, Internet edge.
- **One diagram per site tier** — edge, core/distribution, access, Wi-Fi, key links with speeds and redundancy.
- **Segmentation** — zones and where they are enforced (a diagram, or the zone-to-zone policy matrix table if a diagram adds nothing).

Optional when useful: a traffic-flow sequence (e.g. branch user → SaaS with local breakout), a failover scenario, a rollout timeline.

Conventions: Mermaid `flowchart` with `subgraph` per site/zone; label links (`10G`, `ISP A – FTTH 300M`, `4G backup`); dashed lines (`-.->`) for backup paths and overlays; ≤ ~20 nodes per diagram — split rather than cram. In an artifact or HTML, render diagrams so the reader sees pictures, following the artifact type's own instructions for diagrams; in Markdown, use Mermaid code blocks.

A diagram that fails to parse shows up as an error box, so keep the syntax boring: plain ASCII node IDs (`HQFW1`, not `HQ-FW 1`), every label in double quotes (`A["Core 1 (HN)"]`, `-->|"10G"|`) because parentheses, slashes, colons and Vietnamese text break unquoted labels, never `end` as a node ID, one statement per line. If you have a shell and the Mermaid package (or `mmdc`) is available, parse the diagrams before delivering.

## 5. Write the document

Use the template in `references/hld-template.md` — read it now. It lists required and optional sections and the table formats (requirements, site tiers, zone policy matrix, IP plan, failure scenarios, decision log).

Keep it proportional: a 1–3 site network under ~150 users reads best around 150–250 lines; a mid-size design (up to ~10 sites or one large building) around 300–400; only large campuses or big multi-site networks run longer. When the main flow grows past that, move sizing arithmetic, full IP tables and source lists to appendices — the reader approving the design needs the decisions, not every calculation inline. Prefer tables and bullets over paragraphs. Put a 5–8 line **Tóm tắt** at the top that a manager can read alone: chosen architecture, why, main risks, cost range if a BOM was requested.

## 6. Review mode

If the user gives an existing design (document, diagram, description) and asks for a review, use the same guidelines and the checklist below as criteria. Output findings ordered by severity (Nghiêm trọng / Cao / Trung bình / Thấp), each with what is wrong, why it matters (failure scenario or risk), and the recommended change. Finish with what the design does well, so the user knows what to keep.

## 7. Quality checklist (run before delivering)

Fix anything that fails — it is cheaper than the user's integrator finding it.

- [ ] Assumptions block at the top; every assumed requirement marked as assumed
- [ ] Every site belongs to a tier; each tier has a reference design and diagram
- [ ] Decision log covers LAN layering, WAN model, Internet breakout, segmentation enforcement, wireless management, routing — each with alternatives and rationale
- [ ] Zones defined with a zone-to-zone policy matrix covering every defined zone (default deny between zones; guest = Internet only; IoT/cameras isolated; management reachable only from admin sources)
- [ ] Segmentation enforcement points (firewalls / services edge) sized for east-west inter-zone traffic with inspection enabled — use the vendor's threat-protection throughput, not only the Internet load
- [ ] IP plan: one summarizable block per site, growth reserved, avoids 192.168.0.0/24, 192.168.1.0/24 and ranges used by cloud VPCs / container defaults; VLAN convention consistent across sites; arithmetic recomputed (every subnet inside its block, no overlaps, nothing inside the plan's own reserved ranges, enough usable hosts after gateway/DHCP exclusions)
- [ ] Large/critical campus: tenant isolation, OT/IT separation, systems owned by others shown only as demarcation (see guidelines §15)
- [ ] Document body uses a neutral professional voice (personal address only in chat)
- [ ] Every single point of failure is either removed or listed as an accepted risk; failure-scenario table present and includes **loss of the whole hub / main site** — if critical applications live in one place, state what every other site loses and recommend a mitigation (DR site, cloud, secondary hub with services), even when DR itself is out of scope
- [ ] Diagrams agree with the HA claims: every component called redundant is dual-attached in the diagram (no voice gateway, firewall or building hanging off a single core)
- [ ] Sizing arithmetic shown (ports, PoE, uplinks, WAN bandwidth, APs); rule-of-thumb inputs labeled
- [ ] QoS model present if voice/video/real-time apps exist
- [ ] Compliance requirements (e.g. card payments) reflected in segmentation and logging, with any legal reference verified as currently in force
- [ ] If BOM: every price sourced and dated, recurring costs and TCO included, nothing invented; the headline total says what it includes and excludes (cabling, UPS, cameras, ISP, integration...) so nobody reads a partial number as the budget
- [ ] Diagrams: overall + per tier + segmentation; labeled links; readable size; quoted labels and ASCII IDs (parsed if a parser is available)
- [ ] HLD/LLD boundary respected — no config snippets or port maps in the main body
- [ ] Risks, open questions and LLD to-do list present
- [ ] Vietnamese prose, English technical terms; instructions for the user's own machine match their OS

## 8. Deliver

Write the document as Markdown first (it is the master copy), then produce the chosen format from it:

- **Artifact** — use the session's artifact tool. If it offers a document type (e.g. Docs), create from that type and follow its instructions for diagrams; otherwise publish one self-contained HTML page that renders the Mermaid blocks as diagrams (load mermaid from `cdn.jsdelivr.net`) and keeps every table. Reply with a one-line summary; the artifact card carries the link.
- **Markdown** — save a `.md` file with Mermaid code blocks and send it to the user (or put it in the reply for a quick sketch).
- **Word `.docx`** — load the docx skill; render each Mermaid diagram to an image (mermaid-cli if available, otherwise redraw it) so it survives outside a Markdown viewer, and keep the tables as real tables.
- **Slide deck** — load the pptx skill (or the Slides artifact type if it exists and no file format was named). One idea per slide: Tóm tắt, overall topology, one slide per tier, segmentation, key decisions, risks, cost (if a BOM was requested). Put the detail in speaker notes and point to the full document.

No format can drop the parts a reviewer relies on: the assumptions block, the decision log, the failure-scenario table, and sources and dates for any price. File names: `hld-mang-<ten-to-chuc>.md` / `.docx` / `.pptx`. End with one short line offering the natural next step (e.g. LLD for the pilot site, a vendor comparison, a site-survey checklist), not a recap of what you did.
