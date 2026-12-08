# Glenn House Network Refresh

A 45-minute presales presentation for "Glenn House," a fictional architecture firm, prepared for the SHI networking presales role-play exercise. It recommends a refresh of LAN, wireless, SD-WAN and SASE across six offices on a cloud-managed Cisco platform.

## The scenario

| | |
| --- | --- |
| Customer | Glenn House, ~5,000 employees, 4-person network team |
| Sites | Dallas HQ (4 floors, ~1,400 users) and 5 branches (Los Angeles, Miami, London, New York, Denver; 2 floors, ~300 users each) |
| Data centers | Dallas and Phoenix |
| Challenges | End-of-life Catalyst 3850 switching, end-of-life Aironet 2700/3700 wireless with controllers in the data center, legacy routing, no branch security, expensive MPLS |
| Asked for | Strategic direction, added security, and remote user access at every branch |

## Recommended direction

- **LAN:** cloud-managed Catalyst switching. Branches follow Cisco's Unified Branch large-branch design; HQ uses a C9500 core pair with Layer 2 floor stacks.
- **Wireless:** Wi-Fi 7 access points (CW9176I and CW9178I) managed from the cloud, with no wireless controllers. WPA3 works with the existing Microsoft NPS server.
- **SD-WAN:** Meraki MX high-availability pairs at every office, with hubs in Dallas and Phoenix and a virtual MX in Azure. Two diverse internet links per site replace MPLS, site by site.
- **SASE:** local internet breakout through Cisco Secure Access, IPS on the MX, and Adaptive Policy segmentation. Zero-trust remote access follows in phase 2.

## Repository contents

| File | What it is |
| --- | --- |
| `glenn-house-refresh.tex` | Beamer source for the 10-slide deck, with speaker notes |
| `glenn-house-refresh.pdf` | Compiled deck |

## Building the deck

Requires a TeX distribution with `beamer`, the `metropolis` theme, `helvet`, `booktabs`, `tikz`, `tcolorbox` and `colortbl`. On Debian or Ubuntu, `texlive-latex-extra` and `texlive-fonts-recommended` cover these.

```sh
pdflatex glenn-house-refresh.tex
pdflatex glenn-house-refresh.tex   # second run settles slide numbering
```

Metropolis prints a warning recommending XeLaTeX. You can ignore it: the deck uses Helvetica, so pdfLaTeX works.

### Speaker notes

Every slide has speaker notes. To include them, uncomment one line near the top of the source file:

```latex
%\setbeameroption{show notes on second screen=right} % slides + notes side by side
%\setbeameroption{show only notes}                   % notes pages only
```

## Slide outline and timing

| # | Slide | Agenda segment |
| --- | --- | --- |
| 1 | Cover and agenda | Introductions (3 min) |
| 2 | Five challenges are driving the refresh | Discovery (15 min) |
| 3 | What we'd like to learn today | Discovery |
| 4 | One Cisco platform, one dashboard | Recommended direction (17 min) |
| 5 | Local breakout, private apps over SD-WAN | Recommended direction |
| 6 | What gets replaced, and with what (bill of materials) | Recommended direction |
| 7 | Two internet links per site replace MPLS | Recommended direction; skim if behind |
| 8 | Every challenge has an answer | Summary (10 min) |
| 9 | Six assumptions to confirm | Summary |
| 10 | From this call to a pilot site | Summary |

## Estimates and assumptions

All quantities and circuit sizes are planning estimates, not a quote. They are worked out from the brief using these sizing rules:

- 1.4 access ports per user and 18 users per Wi-Fi 7 AP
- Today's counts assume one Aironet per 25 users and one router per office, plus two per data center
- Circuits: 1.5 Mbps per user at peak, about 200 Mbps of HCI replication per branch, and 30% headroom

Existing device models are placeholders until inventory exports are available. Final counts depend on wireless surveys and switch exports. The bill of materials and circuit sizing are maintained in a companion spreadsheet; the deck's figures are copied from it by hand.

## Sources

- [Cisco Unified Branch Design Guide (CVD)](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/cisco_unified_branch_design_guide.html), November 2026
- [Cisco Cloud Campus LAN Design Guide (CVD)](https://www.cisco.com/c/en/us/solutions/collateral/enterprise/design-zone-campus/cloud-campus-lan-design-guide.html), August 2024
- [Cisco Software-Defined Access Solution Design Guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/cisco-sda-design-guide.html), February 2026
- [Cisco Secure Networking Cloud-Managed Campus Deployment Guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/Cisco-Secure-Networking-Cloud-Managed-Deployment-Guide.html), July 2026
- [Cisco WPA3 Deployment Guide](https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9100ax-access-points/wpa3-dep-guide-og.html); [Migrate to 6 GHz and Wi-Fi 7 with Cisco Wireless](https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/223061-migrate-to-wi-fi-7-and-6ghz.html)
- [Microsoft 365 network connectivity principles](https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-network-connectivity-principles) (direct breakout for "Optimize" traffic)
