# Glenn House Network Refresh

A 45-minute solution presentation for "Glenn House," a fictional architecture firm, prepared for the SHI networking presales role-play exercise. It reports what discovery found and presents a high-level design (HLD) for LAN, wireless, SD-WAN and SASE across six offices, all run from one Meraki dashboard on Catalyst hardware.

## The scenario

| | |
| --- | --- |
| Customer | Glenn House, ~5,000 employees, 4-person network team |
| Sites | Dallas HQ (4 floors, ~1,400 users) and 5 branches (Los Angeles, Miami, London, New York, Denver; 2 floors, ~300 users each) |
| Data centers | Dallas and Phoenix |
| Challenges | End-of-life Catalyst 3850 switching, end-of-life Aironet 2700/3700 wireless with controllers in the data center, legacy routing, no branch security, expensive MPLS |
| Asked for | Strategic direction, added security, and remote user access at every branch |

## Who is SHI

Slide 2 introduces SHI in about two minutes: the largest minority- and woman-owned business enterprise (MWBE) in the US, certified by NMSDC and WBENC, led by co-founder, President and CEO Thai Lee since 1989. Purchases through SHI can count toward a customer's supplier diversity spend goals. Figures from [shi.com/about](https://www.shi.com/about): $16B annual sales, 7,000 employees, 1,000+ technical resources, 99% customer retention.

## Discovery findings

Confirmed in the discovery session:

| Finding | What it means for the design |
| --- | --- |
| Remote users fail over between data centers by hand, after a maintenance email | Remote access must fail over automatically, with no action from users |
| Sites run on 1 Gbps circuits today | Two diverse 1 Gbps internet links per site, both active, so no site loses capacity |
| MPLS is month to month | Migrate one site at a time with no contract deadline; savings start at each cutover |
| Most users are wired | 802.1X on every switch port is the main control; Wi-Fi is sized for coverage, not density |
| Mac fleet managed and authenticated through Intune | The Intune certificates already used for Wi-Fi extend to wired 802.1X; device checks come from Intune and Entra ID, with no new endpoint tool |

Answers in other areas were general, so those items are stated as assumptions to validate (slide 14): a second carrier at every office, devices that can't do 802.1X, closet power and cabling, London client data rules, and budget model.

Scope is the network only: servers, the branch HCI clusters and endpoints stay as they are, connected to 25G switch ports.

## High-level design

- **LAN:** Meraki-managed Catalyst switching built on Cisco's validated designs: the Unified Branch large-branch design (November 2026) at the branches and the Cloud Campus LAN guide (August 2024, Option 2) at HQ.
  - HQ: C9300X-24Y-M collapsed core pair (StackWise-1T) routes; Layer 2 floors without native VLAN 1, MST root on the core. Two access stacks per floor because of the 8-switch stack limit. The CVD's core was a monitor-only C9500; the C9300X is fully cloud-managed.
  - Branches: the MX105 pair routes between VLANs and the C9300X-12Y-M stack is Layer 2 distribution, as in the CVD (Layer 3 distribution is on Cisco's roadmap). One access stack per floor; 25G ports for local servers.
  - Every floor has one C9300X-48HX-M for the access points (UPOE, multigig).
  - 802.1X with MAB fallback (hybrid, multi-auth) on every access port, using the Intune certificates already in use.
  - CVD VLAN template: Default 1, DATA 10, VOICE 20, IOT 30, GUEST 50, INFRA 511. The MX firewall separates VLANs; Adaptive Policy tags segment within DATA.
- **Wireless:** about 98 Cisco Wi-Fi 7 APs (CW9176I), sized for coverage, with no controllers. Three SSIDs: Corporate (802.1X, WPA3 transition mode, SSID group 2), Devices (WPA2 with per-device keys) and Guest (splash page, isolated, internet only, SSID group 1). Per the CVD, Wi-Fi 7 features are enabled once per-group SSIDs leave beta.
- **SD-WAN:** MX105 pairs at branches, C8455-G2-MX pairs at HQ and the Dallas and Phoenix hubs, and a vMX in Azure. Two diverse 1 Gbps internet links per site, both active (2 Gbps per site). During migration the hubs route between SD-WAN and MPLS; each office keeps MPLS 30–60 days after cutover, then it's cancelled.
- **SASE and remote access:** local breakout through Cisco Secure Access at every office. Remote users connect to the nearest Secure Access location and reach data center, Azure and branch apps over SD-WAN (the branch path goes through the hubs, because the CVD's branch tunnels are outbound-only, so it's validated in the pilot); the hubs fail over between data centers automatically. Zero-trust access to apps, an Intune compliance check through Entra Conditional Access, and browser-based access for unmanaged devices.
- **Identity:** Intune certificates already authenticate Wi-Fi and now cover wired ports too; NPS stays at cutover, and Meraki Access Manager with Entra ID follows; Adaptive Policy tags tighten from permissive to default-deny.
- **Monitoring:** the Meraki dashboard, with SolarWinds still polling over SNMPv3, syslog and NetFlow.
- **Business case (slide 12):** costs that go away (MPLS from each cutover, controllers, VPN concentrators, backhaul load, NPS later), what it costs, and a five-year comparison against a like-for-like refresh as the deliverable for leadership.

## Repository contents

| File | What it is |
| --- | --- |
| `glenn-house-refresh.tex` | Beamer source: 15 main slides plus 2 backup slides, with speaker cues |
| `glenn-house-refresh.pdf` | Compiled deck, slides only |
| `glenn-house-refresh-with-notes.pdf` | Compiled deck with speaker cues beside each slide |
| `v3-discovery-call-backup.tex` / `.pdf` | The previous discovery-call version, kept for reference |

## Building the deck

Requires a TeX distribution with `beamer`, the `metropolis` theme, `appendixnumberbeamer`, `helvet`, `booktabs`, `tikz`, `tcolorbox` and `colortbl`. On Debian or Ubuntu, `texlive-latex-extra` and `texlive-fonts-recommended` cover these.

```sh
pdflatex glenn-house-refresh.tex
pdflatex glenn-house-refresh.tex   # second run settles slide numbering
```

Metropolis prints a warning recommending XeLaTeX. You can ignore it: the deck uses Helvetica, so pdfLaTeX works.

### Speaker notes

Each slide's notes are 3–5 short cues, written with a `\cue` macro rather than `itemize`. Itemize inside `\note` fails to compile with metropolis when notes are shown. To include the notes, uncomment one line near the top of the source file:

```latex
%\setbeameroption{show notes on second screen=right} % slides + notes side by side
%\setbeameroption{show only notes}                   % notes pages only
```

## Slide outline and timing

| # | Slide | Agenda segment |
| --- | --- | --- |
| 1 | Cover and agenda | Introductions |
| 2 | Who is SHI | Who is SHI (1 min) |
| 3 | What we heard | What we heard (7 min) |
| 4 | What it means for the design | What we heard |
| 5 | Today: everything runs through the data centers | High-level design (15 min) |
| 6 | Target: local breakout, private apps over SD-WAN | High-level design |
| 7 | LAN: two reference designs, one template | High-level design (HQ and branch topologies, identity, monitoring) |
| 8 | Wireless: sized for coverage, not density | High-level design |
| 9 | SD-WAN: retire MPLS one site at a time | High-level design |
| 10 | Remote access: failover with no email required | High-level design (the headline finding, and access to each branch) |
| 11 | Roadmap: about 12 months, pilot first | Roadmap, cost and risks (7 min) |
| 12 | What leadership gets for the spend | Roadmap, cost and risks |
| 13 | Summary: LAN, wireless and SASE | Summary (10 min) |
| 14 | Six assumptions to confirm | Summary |
| 15 | From this design to a pilot | Summary |
| — | *Backup divider* | |
| B1 | What gets replaced, and with what (bill of materials) | Only if asked about cost or sizing |
| B2 | Two internet links per site replace MPLS | Only if asked about circuits |

The agenda adds up to 40 minutes, leaving about 5 for the panel's questions along the way.

## Objections prepared in the notes

- **"We're a Cisco CLI shop."** The -M switches run IOS XE, and Cloud CLI keeps show commands available.
- **"What if the licenses lapse?"** Meraki hardware stops passing traffic after the grace period. Raise this proactively; the answer is one Cisco Networking Subscription with a single end date, and SHI renewal management.
- **"What if the dashboard goes down?"** Devices keep forwarding on their last configuration; only changes and monitoring pause.
- **"Why not VPN on the MX?"** Hubs cap at about 1,500 sessions each, and sessions drop on failover, which recreates the manual-failover problem.
- **London and UK GDPR:** confirm whether the dashboard must be hosted in the EU region.

## Estimates and assumptions

All quantities and circuit sizes are planning estimates, not a quote:

- 1.4 access ports per user, rounded up per floor: 94 access switches (HQ 11 per floor in 2 stacks; branches 5 per floor), plus 36 uplink modules (2 per stack)
- About 1 AP per 30 users for coverage, because most users are wired: 98 APs (HQ 12 per floor, branches 5 per floor)
- Today's counts assume one Aironet per 25 users (116 APs) and one router per office plus two per data center (10 routers). Total devices go from 236 to 221.
- Circuits: two 1 Gbps internet links at every office and data center, matching the 1 Gbps in use today. HQ and the hubs are the tightest, so they're the first to upgrade if utilization runs high.
- MX sizing: branch MX105s route between VLANs, as in the Unified Branch CVD (confirm with the Meraki Sizing Tool); HQ and the hubs use the C8455-G2-MX (10 Gbps VPN), which leaves room to grow past 1 Gbps links without new hardware

The bill of materials lives in the Glenn House CCW BOM spreadsheet (Estimate, By site and Assumptions tabs), licensed as a 60-month Cisco Networking Subscription. The deck's figures are copied from it by hand.

**Before presenting:** confirm no quoted model is end-of-sale, and whether the HA spare MX and C8455 units need their own licenses.

## Sources

- [Cisco Unified Branch Design Guide (CVD)](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/cisco_unified_branch_design_guide.html), November 2026
- [Cisco Cloud Campus LAN Design Guide (CVD)](https://www.cisco.com/c/en/us/solutions/collateral/enterprise/design-zone-campus/cloud-campus-lan-design-guide.html), August 2024
- [Cisco Secure Networking Cloud-Managed Campus Deployment Guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/Cisco-Secure-Networking-Cloud-Managed-Deployment-Guide.html), July 2026
- Cisco Cloud-Managed Switching (MS family) datasheet, 2025: the reference for every switch model quoted
- [AnyConnect on the MX Appliance](https://documentation.meraki.com/SASE_and_SD-WAN/MX/Design_and_Configure/Configuration_Guides/Client_VPN/AnyConnect_on_the_MX_Appliance) (session limits and failover behavior)
- [C8455-G2-MX datasheet](https://documentation.meraki.com/SASE_and_SD-WAN/MX/Product_Information/Overviews_and_Datasheets/C8455-G2-MX_Datasheet)
- [Cisco WPA3 Deployment Guide](https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9100ax-access-points/wpa3-dep-guide-og.html); [Migrate to 6 GHz and Wi-Fi 7 with Cisco Wireless](https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/223061-migrate-to-wi-fi-7-and-6ghz.html)
- [Microsoft 365 network connectivity principles](https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-network-connectivity-principles) (direct breakout for "Optimize" traffic)
