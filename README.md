# Glenn House Network Refresh

A 45-minute presales presentation for "Glenn House," a fictional architecture firm, prepared for the SHI networking presales role-play exercise. It recommends refreshing LAN, wireless, SD-WAN and SASE across six offices, all run from one Meraki dashboard on Catalyst hardware.

## The scenario

| | |
| --- | --- |
| Customer | Glenn House, ~5,000 employees, 4-person network team |
| Sites | Dallas HQ (4 floors, ~1,400 users) and 5 branches (Los Angeles, Miami, London, New York, Denver; 2 floors, ~300 users each) |
| Data centers | Dallas and Phoenix |
| Challenges | End-of-life Catalyst 3850 switching, end-of-life Aironet 2700/3700 wireless with controllers in the data center, legacy routing, no branch security, expensive MPLS |
| Asked for | Strategic direction, added security, and remote user access at every branch |

## Recommended direction

- **LAN:** Meraki-managed Catalyst switching. At every office the switches route the LAN, so large Revit/BIM files move between users and the local HCI at 25G instead of crossing the MX.
  - HQ: C9300X-24Y-M core pair (StackWise-1T) with Layer 2 floor stacks for seamless roaming.
  - Branches: C9300X-12Y-M distribution pair with C9300-M access stacks. This is a deliberate departure from the Unified Branch design's default of routing on the MX.
  - Floors with many APs get C9300X-48HX-M switches (10G mGig, 90W UPOE+).
- **Wireless:** Wi-Fi 7 access points (CW9176I and CW9178I), cloud-managed, with no wireless controllers. WPA3 works with the existing Microsoft NPS server on day one. Meraki Access Manager with Entra ID follows.
- **SD-WAN:** MX high-availability pairs at every office (MX105 at branches), C8455-G2-MX pairs at HQ and the Dallas and Phoenix hubs, and a virtual MX in Azure. Two diverse internet links per site, both active, replace MPLS site by site.
- **SASE:** local internet breakout through Cisco Secure Access, IPS on the MX, and Adaptive Policy segmentation.
- **Remote access:** zero-trust network access (ZTNA) through Secure Access from day one for data center and Azure apps. Access to apps on branch HCI is proven during the pilot.

Every switch model quoted appears on Cisco's cloud-managed switching (MS family) datasheet. The C9500 and C9350 are not on it, so the deck doesn't quote them. A C9500 under Catalyst Center remains the fallback if HQ outgrows the C9300X core.

## Repository contents

| File | What it is |
| --- | --- |
| `glenn-house-refresh.tex` | Beamer source: 8 main slides plus 2 backup slides, with speaker cues |
| `glenn-house-refresh.pdf` | Compiled deck, slides only |
| `glenn-house-refresh-with-notes.pdf` | Compiled deck with speaker cues beside each slide |

## Building the deck

Requires a TeX distribution with `beamer`, the `metropolis` theme, `appendixnumberbeamer`, `helvet`, `booktabs`, `tikz`, `tcolorbox` and `colortbl`. On Debian or Ubuntu, `texlive-latex-extra` and `texlive-fonts-recommended` cover these.

```sh
pdflatex glenn-house-refresh.tex
pdflatex glenn-house-refresh.tex   # second run settles slide numbering
```

Metropolis prints a warning recommending XeLaTeX. You can ignore it: the deck uses Helvetica, so pdfLaTeX works.

### Speaker notes

Each slide's notes are 3–6 short cues, written with a `\cue` macro rather than `itemize`. Itemize inside `\note` fails to compile with metropolis when notes are shown. To include the notes, uncomment one line near the top of the source file:

```latex
%\setbeameroption{show notes on second screen=right} % slides + notes side by side
%\setbeameroption{show only notes}                   % notes pages only
```

## Slide outline and timing

| # | Slide | Agenda segment |
| --- | --- | --- |
| 1 | Cover and agenda | Introductions (3 min) |
| 2 | Five challenges are driving the refresh | Discovery (15 min) |
| 3 | What we'd like to learn today | Discovery: keep it on screen while asking questions |
| 4 | One Meraki dashboard, Catalyst hardware | Recommended direction (17 min) |
| 5 | Local breakout, private apps over SD-WAN | Recommended direction |
| 6 | Every challenge has an answer | Summary (10 min) |
| 7 | Six assumptions to confirm | Summary |
| 8 | From this call to a pilot site | Summary |
| — | *Backup divider* | |
| B1 | What gets replaced, and with what (bill of materials) | Only if asked about cost or sizing |
| B2 | Two internet links per site replace MPLS | Only if asked about circuits |

The bill of materials and circuit sizing sit in the backup on purpose. The exercise is a discovery-led call, so the design is presented as a response to what the customer said, not as a quote prepared in advance.

## Objections prepared in the notes

- **"We're a Cisco CLI shop."** The -M switches run IOS XE, and Cloud CLI keeps show commands available.
- **"What if the licenses lapse?"** Meraki hardware stops passing traffic after the grace period. Raise this proactively; the answer is one Cisco Networking Subscription with a single end date, and SHI renewal management.
- **"What if the dashboard goes down?"** Devices keep forwarding on their last configuration; only changes and monitoring pause.
- **London and UK GDPR:** confirm whether the dashboard must be hosted in the EU region.
- **HQ failover:** the Layer 2 floor design means roughly 30 seconds of Wi-Fi disruption when a core member or uplink fails, versus 1–2 seconds with Layer 3 access. Meraki Layer 3 roaming is an option to verify on the CW917x.
- **Price:** MS150 switches for low-density closets (static routing only, smaller stack backplane).

## Estimates and assumptions

All quantities and circuit sizes are planning estimates, not a quote. They are worked out from the brief using these sizing rules:

- 1.4 access ports per user, rounded up per floor (94 access switches: HQ runs 11 per floor in 2 stacks because of the 8-switch stack limit; branches 5 per floor), plus 36 uplink modules (2 per stack), and 18 users per Wi-Fi 7 AP (163 APs)
- Today's counts assume one Aironet per 25 users (116 APs) and one router per office plus two per data center (10 routers). Total devices go from 236 to 286.
- Circuits: 1.5 Mbps per user at peak, about 200 Mbps of HCI replication per branch, and 30% headroom. That gives about 845 Mbps per branch (1 Gbps circuits) and about 3 Gbps of private traffic per data center hub.
- MX sizing: because the switches route the LAN, branch MX105s carry only WAN traffic (about 650 Mbps peak). HQ and the hubs push about 3 Gbps through IPsec tunnels, beyond MX450-class VPN throughput, hence the C8455-G2-MX.

Existing device models are placeholders until inventory exports are available. Final counts depend on wireless surveys and switch exports. The bill of materials lives in the Glenn House CCW BOM spreadsheet (Estimate, By site and Assumptions tabs), licensed as a 60-month Cisco Networking Subscription. The deck's figures are copied from it by hand.

**Before presenting:** confirm VPN throughput on the current MX105 and C8455-G2-MX datasheets, and check that no quoted model is end-of-sale.

## Sources

- [Cisco Unified Branch Design Guide (CVD)](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/cisco_unified_branch_design_guide.html), November 2026
- [Cisco Cloud Campus LAN Design Guide (CVD)](https://www.cisco.com/c/en/us/solutions/collateral/enterprise/design-zone-campus/cloud-campus-lan-design-guide.html), August 2024
- [Cisco Software-Defined Access Solution Design Guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/cisco-sda-design-guide.html), February 2026
- [Cisco Secure Networking Cloud-Managed Campus Deployment Guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/Cisco-Secure-Networking-Cloud-Managed-Deployment-Guide.html), July 2026
- Cisco Cloud-Managed Switching (MS family) datasheet, 2025: the reference for every switch model quoted
- [Cisco WPA3 Deployment Guide](https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9100ax-access-points/wpa3-dep-guide-og.html); [Migrate to 6 GHz and Wi-Fi 7 with Cisco Wireless](https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/223061-migrate-to-wi-fi-7-and-6ghz.html)
- [Microsoft 365 network connectivity principles](https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-network-connectivity-principles) (direct breakout for "Optimize" traffic)
