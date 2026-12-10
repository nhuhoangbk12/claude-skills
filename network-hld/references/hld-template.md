# HLD document template

Section headings and table headers in Vietnamese as shown. **(B)** = required, **(T)** = optional — include it when it applies, otherwise drop it (don't leave empty sections). For a small network, merge sections (e.g. 8–11 into one "Thiết kế chi tiết theo lĩnh vực") rather than padding them.

---

```markdown
# Thiết kế tổng thể (HLD) hệ thống mạng – <Tên tổ chức>

| Phiên bản | Ngày | Trạng thái | Người soạn |
|---|---|---|---|
| 0.1 | DD/MM/YYYY | Bản nháp để review | Claude (cho <người dùng>) |

## 1. Tóm tắt  (B)
5–8 lines a manager can read alone: chosen architecture in one sentence, the 3–4 key decisions, main risks, cost range (only if a BOM was requested), next step.

## 2. Giả định & phạm vi  (B)
> **Giả định:** bullet list of every assumption (sizes, apps, availability, budget, format, vendor-neutral...).

- **Trong phạm vi:** ...
- **Ngoài phạm vi:** (e.g. DC fabric, cloud VPC internals, cabling design, LLD)

## 3. Yêu cầu  (B)
| # | Nhóm | Yêu cầu | Nguồn |
|---|---|---|---|
| R1 | Nghiệp vụ | ... | Người dùng / Giả định |
| R2 | Ứng dụng & lưu lượng | ... | |
| R3 | Sẵn sàng (availability) | ... | |
| R4 | Bảo mật & tuân thủ | ... | |
| R5 | Mở rộng | ... | |
| R6 | Vận hành | ... | |
| R7 | Ngân sách / ràng buộc | ... | |

## 4. Hiện trạng  (T — brownfield)
What exists, what is kept, what is replaced, known pain points.

## 5. Nguyên tắc thiết kế  (B — short)
4–6 bullets tailored to this organization (not a generic textbook list).

## 6. Kiến trúc tổng thể  (B)
Overall topology diagram.

| Tier | Site | Số user | Mô hình edge | Mô hình LAN | WAN/Internet |
|---|---|---|---|---|---|

## 7. Thiết kế theo tier  (B)
For each tier: diagram, LAN layering, redundancy, Wi-Fi, port/PoE/AP sizing with the arithmetic shown.

## 8. WAN & Internet edge  (B)
Underlays per tier, overlay (SD-WAN / VPN), Internet breakout model, carrier diversity, bandwidth sizing table, remote access.

| Tier | Đường chính | Đường dự phòng | Băng thông ước tính | Cách tính |
|---|---|---|---|---|

## 9. Phân vùng & bảo mật  (B)
| Zone | Thành phần | VLAN (quy ước) | Điểm kiểm soát |
|---|---|---|---|

Zone-to-zone policy matrix (row = source, column = destination):

| Nguồn \ Đích | Corp | Server | Guest | IoT | Mgmt | Internet |
|---|---|---|---|---|---|---|
| Corp | – | Cho phép (app ports) | Chặn | Chặn | Chặn | Cho phép (qua NGFW) |

Plus: NAC, remote access, hardening, logging, compliance mapping.

## 10. Quy hoạch IP & VLAN  (B)
| Site / Tier | Khối tổng (summary) | Phân bổ theo segment | Dự phòng |
|---|---|---|---|

VLAN convention table; excluded ranges; IPv6 stance; device naming convention.

## 11. Định tuyến  (B)
Protocols per domain, summarization points, failover behavior.

## 12. QoS  (T — voice/video/real-time)
Class model table (class, DSCP, apps, treatment), trust boundary, shaping points.

## 13. Dịch vụ hạ tầng mạng  (B — short)
DHCP, DNS, NTP, AAA.

## 14. Quản trị & giám sát  (B)
Management model (cloud/on-prem), OOB, monitoring, logging, config backup, naming.

## 15. Tính sẵn sàng cao  (B)
Redundancy matrix per tier, then:

| Sự cố | Ảnh hưởng | Cơ chế xử lý | Thời gian khôi phục ước tính | Rủi ro còn lại |
|---|---|---|---|---|

## 16. Khả năng mở rộng  (B — short)
How to add a site, a floor, 2× users; what hits its limit first.

## 17. Đề xuất thiết bị & chi phí ước tính  (T — only if requested)
Role → capability requirements table (always, even vendor-neutral):

| Vai trò | Số lượng | Yêu cầu năng lực tối thiểu |
|---|---|---|

If vendor suggestions requested: 1–3 option sets × roles, with models, unit price (sourced, dated, labeled), quantities, recurring licenses, 3–5-year TCO.

## 18. Lộ trình triển khai  (T — brownfield or multi-site)
Phases, pilot site, cutover/rollback, dependencies (ISP lead time, procurement), timeline diagram if useful.

## 19. Nhật ký quyết định thiết kế  (B)
| # | Quyết định | Các phương án đã xét | Lựa chọn | Lý do | Điều gì sẽ làm thay đổi |
|---|---|---|---|---|---|

## 20. Rủi ro, vấn đề mở & việc cần làm cho LLD  (B)
- Rủi ro (with mitigation)
- Câu hỏi cần xác nhận
- Việc cần làm ở bước LLD (site survey, ISP feasibility at each address, rack/power check...)

## Phụ lục  (T)
Thuật ngữ, chi tiết tính toán, nguồn tham khảo (with dates).
```
