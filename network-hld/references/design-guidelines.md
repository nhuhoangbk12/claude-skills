# Design guidelines for enterprise campus + branch networks

Reference knowledge for the HLD. Numbers marked *rule of thumb* are starting points for sizing, not facts about the user's network — say so in the document and recommend measuring (site survey, traffic baseline) where it matters.

## Contents
1. Design principles
2. Site tiers and reference designs
3. Campus / site LAN
4. Wi-Fi
5. WAN and Internet edge
6. Segmentation and security
7. IP addressing and VLAN convention
8. Routing
9. QoS
10. Network services
11. Management and monitoring
12. High availability
13. Sizing cheat sheet
14. Vietnam-specific notes
15. Large, critical and multi-tenant campuses (airports, hospitals, factories, universities, malls)

---

## 1. Design principles

- **Hierarchy & modularity** — clear layers (edge, core/distribution, access) and repeatable modules (site tiers, building blocks), so growth means adding a module, not redesigning.
- **Simplicity** — fewest protocols, overlays and special cases that meet the requirements. Complexity is the most common root cause of outages in small IT teams.
- **Redundancy where the business needs it** — derive it from availability requirements per site, not "everything doubled". State accepted single points of failure explicitly.
- **Contained failure domains** — keep VLANs local to an access closet; avoid campus-wide Layer 2; summarize routes at site boundaries.
- **Security by design** — segmentation, least privilege between zones, identity-based access (802.1X), management plane isolated.
- **Operability** — standard templates, naming convention, central management, monitoring and config backup from day one.

## 2. Site tiers and reference designs

Classify sites; adapt thresholds to the organization.

| Tier | Typical size | Edge | LAN | WAN / Internet | Notes |
|---|---|---|---|---|---|
| **Store / micro site** | 2–15 devices, POS, cameras | 1 SD-WAN/UTM appliance (built-in switch or 1 PoE switch) | Flat-ish, but still segmented (POS, staff, guest, CCTV) | Fiber broadband + 4G/5G backup | Zero-touch provisioning, cloud-managed; no local IT |
| **Small branch** | ≤ ~50 users | 1 SD-WAN/NGFW appliance (HA pair if business-critical) | 1–2 PoE access switches, L2 access, gateway on the edge appliance | 2 ISPs of different carriers, or ISP + 4G/5G | Cloud-managed APs/switches simplify remote ops |
| **Medium branch** | ~50–300 users | HA pair (active/standby) | Collapsed core (2 L3 switches, stack/MLAG) + access stacks per floor, dual uplinks | 2 ISPs, different carriers, diverse paths if possible | Local Internet breakout with security |
| **HQ / campus** | 300+ users or several buildings | HA NGFW pair + DMZ, separate SD-WAN hub if many branches | 3-tier (core – distribution per building – access) or collapsed core if one building | 2+ ISPs; leased line / ILL with SLA for HQ; BGP only with own IP space + ASN | Hosts the server room / DC connection and shared services |

## 3. Campus / site LAN

**Layering**
- **Collapsed core (2-tier)**: core+distribution combined in a redundant pair. Default for one building up to several hundred users or ~10–15 access closets.
- **3-tier**: add a distribution layer per building/block when there are many closets or buildings, when fiber runs to a single core become unwieldy, or to separate failure domains.
- **Routed access** (L3 to the access switch): no STP-blocked links, fast convergence, smallest failure domain; VLANs can't span closets. Good for large campuses with a skilled team.
- **L2 access with L3 at distribution/core**: the common default; use stacking or MLAG so both uplinks forward (no STP blocking), keep each VLAN within one closet.
- **Campus fabric (EVPN-VXLAN / vendor SD-Access)**: macro/micro segmentation and mobility at scale; justify with scale, segmentation needs and team skill — it is a big jump in operational complexity.

**Redundancy & links**
- Access: dual uplinks to the stack/MLAG pair; stacking for multi-switch closets.
- Uplink speeds today: 10G access uplinks typical; 25/40/100G for core/distribution depending on size.
- Oversubscription *rule of thumb*: access → distribution ≤ 20:1, distribution → core ≤ 4:1.
- Access ports: users × wired devices per user + phones + printers + APs + cameras/IoT, plus **20–30% spare**.
- mGig (2.5/5G) ports for Wi-Fi 6/6E/7 APs.

**PoE**
- Budget per switch = Σ max draw of powered devices + margin; compare with the switch's PoE budget, not the per-port maximum.
- Typical draws (*rule of thumb*, check datasheets): IP phone 4–7 W, fixed camera 5–13 W, PTZ camera 25 W+, Wi-Fi 6 AP 15–25 W, many Wi-Fi 6E/7 APs need 802.3bt (PoE++) for full features.
- Redundant PSUs on switches feeding cameras, phones or APs that must survive a PSU failure.

**L2 security baseline**: DHCP snooping, Dynamic ARP Inspection, BPDU guard on edge ports, storm control, port security or 802.1X, disable unused ports.

## 4. Wi-Fi

- Design for **capacity**, not just coverage. *Rule of thumb* for offices: about 25–40 active clients per AP, roughly one AP per 150–250 m² depending on walls and density; high-density rooms (meeting halls, call centers) need more. Always recommend a predictive survey before purchase and a validation survey after install.
- Standards: Wi-Fi 6/6E as baseline; Wi-Fi 7 where budget allows and clients will support it. 6 GHz requires WPA3.
- **SSIDs**: keep to ~3–4 per radio (each SSID adds beacon overhead). Typical: Corporate (WPA3-Enterprise / 802.1X, dynamic VLAN), Guest (captive portal or OWE, Internet only, client isolation, bandwidth limit), IoT (WPA2/3-PSK or per-device PSK).
- **Management model**: cloud-managed (no controller to run, good for many branches with no local IT) vs on-prem controller (data stays on site, needs ops skills). Decision goes in the decision log.
- Roaming: 802.11k/v/r for voice-over-Wi-Fi clients.

## 5. WAN and Internet edge

**Underlay options**

| Option | Pros | Cons | Use when |
|---|---|---|---|
| MPLS L3VPN / private leased line | SLA, predictable latency, private | Cost, lead time, rigid | Hard real-time apps, regulated traffic, HQ–DC |
| Dedicated Internet (ILL) | SLA, symmetric, committed (incl. international) bandwidth | Cost | HQ, hubs, SaaS-heavy sites |
| Business fiber broadband | Cheap, fast, quick to install | No end-to-end SLA, shared international capacity | Branches, stores, second link everywhere |
| 4G/5G | Fast deploy, path diversity | Data caps, variable | Backup for small sites, temporary sites |

**Overlay**
- **IPsec site-to-site VPN on firewalls**: fine for a handful of sites with simple needs.
- **SD-WAN**: app-aware path selection over mixed underlays, central policy, zero-touch provisioning, visibility. Worth it from roughly 5+ sites, when SaaS/voice quality matters, or when there is no IT staff at branches.
- Topology: hub-and-spoke (hub at HQ/DC; dual hubs for resilience) with optional dynamic spoke-to-spoke for voice/video between branches.

**Internet breakout**
- **Local breakout** at each site for SaaS (M365, Google Workspace, etc.) — lower latency, less HQ bandwidth; needs security at each site (NGFW/UTM or SSE/SASE cloud service).
- **Centralized breakout** via HQ — one policy point, but adds latency and makes HQ links a bottleneck and SPOF.
- Hybrid is common: trusted SaaS local, everything else inspected locally or via SSE.

**Edge**
- HA firewall pair at HQ/medium sites; DMZ for published services; NAT; IPS, web/DNS filtering; DDoS protection from ISP if services are published.
- **Carrier diversity**: two different ISPs, and ask about physical path diversity (different cable routes / building entry) — two ISPs on the same pole fail together.
- Remote access: SSL/IPsec VPN or ZTNA, always with MFA.

**Bandwidth sizing**: build from the application inventory — concurrent users × per-app bitrate + background (updates, backups, camera upload if remote viewing/cloud NVR) × peak factor + 30% headroom. *Rule of thumb* bitrates: VoIP G.711 ≈ 90 kbps per call with overhead; HD video meeting ≈ 1.5–4 Mbps per stream; remote desktop 0.1–2 Mbps per session. Check app vendor guidance for exact values.

## 6. Segmentation and security

**Typical zones**

| Zone | Contents | Default policy |
|---|---|---|
| Corporate users | Staff laptops/PCs (wired + Wi-Fi) | → Internet, → internal apps as needed |
| Voice | IP phones, call-center softphones VLAN if separate | → call manager/SIP trunk only |
| Servers / on-prem apps | Server room, local apps (ERP, accounting) | Inbound only on required ports from allowed zones |
| Guest | Visitors | → Internet only, client isolation |
| IoT / building | Cameras, NVR, access control, printers, BMS | Only to their controllers/NVR; no Internet unless needed |
| Payment (if any) | POS, payment terminals | Only to payment processor; strictly isolated (PCI DSS scope) |
| Management | Network device management, OOB | Reachable only from admin jump host / PAM |
| DMZ | Published services | From Internet on published ports; to inside only as required |
| Remote access | VPN/ZTNA users | Same as or tighter than corporate users |

- **Enforcement point**: inter-zone traffic passes a firewall (edge NGFW at small sites; core-attached or edge firewall at larger sites), or VRFs with a firewall between them. Inside a zone, optionally group-based/micro-segmentation via NAC.
- **Policy matrix**: express as zone × zone table with Allow (what) / Deny. Default deny between zones.
- **NAC**: 802.1X for corporate wired + wireless (RADIUS: NPS, ISE, ClearPass, FortiNAC, cloud RADIUS...), MAB + profiling for printers/IoT, dynamic VLAN/ACL assignment, guest portal.
- **Payment card data** (stores, retail): isolate cardholder-data environment to shrink PCI DSS scope; logging, change control and quarterly scans apply to in-scope systems.
- Hardening baseline (CIS benchmarks), firmware lifecycle, central logging to SIEM, admin MFA.

## 7. IP addressing and VLAN convention

- Use RFC 1918, allocated **hierarchically** so each site summarizes to one block: e.g. `10.<site-id>.0.0/16` per site (or `/18–/20` per small site under a regional `/16`). Hierarchy = short routing tables, simple firewall objects, easy troubleshooting.
- Within a site: one `/24` (or right-sized) per segment per closet/floor; reserve at least 50% of the site block for growth.
- Reserve an infrastructure block: loopbacks `/32`, point-to-point `/31`, management subnets.
- **Avoid**: `192.168.0.0/24` and `192.168.1.0/24` (home routers — break remote-access VPN), `172.17.0.0/16` (Docker default bridge), and any ranges used or planned for cloud VPCs/VNets or partners.
- **VLAN convention**: same VLAN ID per segment type at every site (e.g. 10 = Corporate, 20 = Voice, 30 = Guest, 40 = IoT/CCTV, 50 = Payment, 99 = Management). VLANs stay local; IDs only need to be consistent, not unique across sites.
- **IPv6**: state the stance (dual-stack now, ready later, or not yet) and reasons; if adopted, plan a /48 per site.
- Naming convention for devices: `<city/site>-<role><nn>` e.g. `HN-HQ-CORE01`, `DN-BR-FW01`.

## 8. Routing

- Small sites: default route to the edge; edge participates in the WAN overlay routing.
- Larger sites: OSPF (single area per site is usually enough) or static where the topology is simple; summarize at the site edge.
- WAN: SD-WAN vendor overlay routing, or BGP over IPsec/DMVPN for DIY overlays.
- Internet: default routes with tracked failover; eBGP with ISPs only when the organization has its own IP space and ASN (in Vietnam allocated via VNNIC).
- BFD for fast failure detection where supported. Keep the number of routing protocols minimal and document redistribution points.

## 9. QoS

- 4–6 class model, e.g. Network control (CS6), Voice (EF), Interactive video (AF41), Business-critical/transactional (AF21), Default (BE), Scavenger (CS1).
- Trust boundary at the access port (trust IP phones; re-mark everything else).
- Shape to the actual circuit rate at WAN/Internet edges; queuing only works where congestion is controlled. Public Internet ignores DSCP — SD-WAN path selection and FEC/packet duplication are the Internet-side tools.

## 10. Network services

- **DHCP**: central server with relay (with failover) for larger sites; local on the edge appliance for small sites.
- **DNS**: internal resolvers, split DNS, DNS filtering; branches use local or nearest resolvers.
- **NTP**: hierarchy — internal sources synced to reliable public/GPS sources; all devices and logs on the same time.
- **AAA**: RADIUS for 802.1X; TACACS+/RADIUS for device administration with a local break-glass account.

## 11. Management and monitoring

- Out-of-band management for core/edge (console server, separate management VRF/VLAN; 4G OOB for remote critical sites).
- Monitoring: SNMPv3/streaming telemetry, syslog → SIEM, NetFlow/IPFIX for traffic visibility, alerting with on-call routing.
- Config backup and change control; automation/templates for multi-site rollouts.
- Cloud-managed platforms reduce ops burden for branches; on-prem platforms keep data and control local. Choose per the IT team size.

## 12. High availability

- Availability targets: 99.9% ≈ 8.8 h downtime/year; 99.99% ≈ 53 min/year. Set per site tier from business impact.
- Redundancy matrix per tier: edge (HA pair?), ISP (2 carriers? path diversity?), core (pair?), access uplinks (dual?), PSU (dual?), power (UPS runtime, generator?), management platform (cloud SLA / HA?).
- **Power is often the real SPOF** — specify UPS for network racks with a runtime target, and generator coverage for critical sites.
- Failure-scenario table: failure → impact → mechanism → expected recovery time → residual risk.

## 13. Sizing cheat sheet

| Item | Method (*rule of thumb* inputs) |
|---|---|
| Access ports | (users × wired devices) + phones + printers + APs + cameras + 20–30% spare |
| PoE budget | Σ device max draw + ~20% margin, per switch |
| Uplinks | Access port capacity ÷ uplink capacity ≤ 20:1 |
| APs | max(area ÷ 150–250 m², active clients ÷ 25–40); refine with survey |
| WAN/Internet | Σ (concurrent users × app bitrate) × peak factor + 30% headroom |
| UPS | Σ rack load (incl. PoE) × target runtime; check battery sizing with vendor tool |

## 14. Vietnam-specific notes

- **ISPs**: major carriers include Viettel, VNPT, FPT Telecom, CMC Telecom; choose two different carriers per critical site and confirm service availability at each address. Business plans with static IPs differ from consumer FTTH; leased lines / ILL come with SLA and committed international bandwidth.
- **International connectivity**: most SaaS (M365, Google Workspace, many SaaS apps) is served from outside Vietnam or via CDNs; submarine cable incidents have repeatedly degraded international routes. For SaaS-critical organizations consider ISPs with diverse international routes, ILL for HQ, and SD-WAN to steer per-app traffic.
- **Power**: UPS for every network rack; generators for HQ and critical sites; consider lightning/surge protection for outdoor cameras and rooftop links.
- **Regulations** (verify current status before citing — several were reissued or reorganized in 2025–2026): information-system security grading (Nghị định 85/2016/NĐ-CP and its guidance), personal data protection (Luật Bảo vệ dữ liệu cá nhân, effective 2026), cybersecurity law, and sector rules (e.g. banking IT security under State Bank circulars). Card payments → PCI DSS (contractual, from card schemes/acquirers).
- **Procurement**: prices from local distributors often differ from global list prices; lead times for some switch/AP models can be weeks — note it in the rollout plan.

## 15. Large, critical and multi-tenant campuses

Airports, hospitals, factories, universities and malls are still campuses, but four things change: the physical scale, the number of system owners and tenants, safety-critical operational technology (OT), and public users by the thousands. Design these explicitly; a scaled-up office design misses them.

**Physical backbone**
- Single-mode fiber backbone between buildings in a **ring or dual-star with physically diverse duct routes**: one trench cut must not isolate a building.
- **Two core / main equipment rooms (MER/MDF) in different buildings or fire compartments**, each with a core node and DC/server space; the pair runs active-active or active-standby. One core room is a site-wide single point of failure.
- Distribution per building or zone; access closets (IDF/TR) sized for the final phase (space, power, cooling, duct capacity), equipment for the current phase.
- Size ducts and fiber counts for the **master plan's final phase** (e.g. future terminals); retrofitting trenches next to live operations is far costlier than spare fibers.

**Converged backbone vs dedicated networks**
- Many systems arrive with their own contractors who each want a private network. The HLD decides, per system, **converged** (shared backbone, logical separation by VRF / EVPN-VXLAN fabric) or **dedicated** (separate switches or dark fibers).
- Default: converge IT, tenant, visitor and most building systems on a shared fabric; keep **safety-critical or regulated OT dedicated** where standards, vendors or authorities require it (fire alarm, airfield lighting control, power SCADA, medical life-support, process control). Record each choice in the decision log.
- Systems owned by another operator (air traffic control and navigation, mobile operators' cores, utilities) are **demarcation only**: show the hand-off point, who owns what, and the interface (physical, routing, security).

**Multi-tenancy**
- Tenant groups (e.g. airlines, ground handlers, concessionaires, government agencies, hospital departments, factory contractors) each get a **VRF or VRF group**, reaching shared services (Internet, DNS/DHCP, common applications) through a controlled services edge / firewall.
- A **neutral meet-me room** where tenants' own carrier circuits land; standard tenant onboarding package (ports, VLAN/VRF, bandwidth tiers, SLA, chargeback).
- Government agencies (customs, immigration, police) often require their own isolated networks and links to their headquarters; treat them as high-isolation tenants and confirm requirements with them.

**OT / IT separation**
- Model OT with IEC 62443 **zones and conduits** (Purdue levels): OT zones never route directly to IT or the Internet; an IT/OT DMZ hosts historians, patch and AV relays; unidirectional gateways where integrity matters most.
- Vendor remote access only through a jump host / PAM with MFA, session recording and time-boxed approval.

**Public Wi-Fi at scale**
- Size by **peak occupancy**, not area: people in a zone at peak × take rate (often 30–60%) × devices per person × per-device throughput target. Halls, gates and food courts are high-density designs (directional or under-seat APs, narrow channels, minimum data rates raised).
- Separate SSID and VRF, Internet-only egress through a dedicated firewall/CGNAT pool, client isolation, per-user rate limit, short DHCP leases, large DHCP scopes (or IPv6), captive portal; logging obligations for public Wi-Fi under local law — verify current rules.
- In-building cellular (DAS / small cells, usually neutral-host with mobile operators): the network provides fiber, power, space and timing; coordinate early because it competes for the same ceilings and risers.

**Physical security and life-safety systems at scale**
- Thousands of cameras: bandwidth per camera × count per closet drives uplinks; recording architecture (distributed NVR vs central VMS storage) drives backbone load; multicast for live-view walls; PoE and UPS budgets per closet.
- Access control, PA/VA (public address / voice alarm), intercoms: decide converged vs dedicated per local fire/safety codes.

**Operations and compliance**
- 24/7 NOC, monitoring at scale, configuration automation; change windows constrained by operations (e.g. no changes during peak traffic or night flights).
- Precise timing (PTP/NTP with GNSS sources) for systems that need it.
- Critical-infrastructure rules: such systems are often classified at the highest information-security grades or as nationally important information systems, with sector-specific security regulations (aviation, health, energy). Search for the version in force before citing.

**Facility-specific systems to account for** (ask or assume, then list in requirements)

| Facility | Typical systems the network must carry or interface with |
|---|---|
| Airport | Airport operational database (AODB), flight / baggage information displays (FIDS/BIDS), common-use passenger processing (CUPPS / self-service kiosks / bag drop), baggage handling (BHS), security screening, passenger boarding bridges, resource management, airlines / ground handlers / concessionaires / customs / immigration / police as tenants, cargo terminal, airfield systems, interface to the air navigation service provider |
| Hospital | Medical devices and patient monitoring, PACS/imaging, nurse call, RTLS, HIS/EMR, pharmacy automation, guest Wi-Fi |
| Factory | ICS/PLC/SCADA, MES, AGV/AMR, machine vision, private 5G/Wi-Fi for mobility, contractors |
| University | Student/staff/guest roaming (e.g. eduroam), dormitories, labs and research networks, large lecture-hall density |
| Mall | Tenant shops (POS, own Internet), public Wi-Fi, digital signage, parking systems |
