# Asset status

<!-- navigation:start -->
[Home](../README.md) | [All pages](../REPOSITORY-MAP.md) | [Domains](../README.md#domains-and-control-counts) | [v2.0 changes](../FRAMEWORK-UPDATE.md) | [Machine-readable index](../metadata/repository-index.json) | [Automation guide](../AUTOMATION.md)
<!-- navigation:end -->

[`CryptoSHIELD v2.0.png`](CryptoSHIELD%20v2.0.png) is the published header selected and uploaded by the maintainer. The main README embeds this exact file.

`CryptoSHIELD Framework.png` is an earlier v2.0.0 header variant, redesigned at the user's request with a charcoal/black background, frosted-glass panels, tactile icons, and a three-part interlocking glass-shield sculpture. Blue, violet, and teal distinguish Assets & Authority, Systems & Agents, and People & Trust. These groups organize the existing nine operational domains above the shared Domain 00 sovereignty-governance foundation; they do not introduce replacement domains. Counts: 46 threat classes and 112 controls.

Native output: 1774 x 887 pixels (2:1). Created with the built-in image tool; text, counts, domain numbering, and publication status visually checked. The user confirmed that v2.0.0 is published, so the header does not say proposed. [Generation prompt](cryptoshield-header-prompt.txt).

`framework-architecture.svg` remains the compact responsibility map. Domain definitions and generated references govern IDs and counts.

The seven domain PNGs remain retired historical artwork and are not embedded in active guidance. The original overall-framework image remains in Git history; its path now contains the current header. Do not reuse the retired domain artwork as current control specifications or proof of safety.

| Historical asset | Observed inconsistency |
|---|---|
| Original CryptoSHIELD Framework.png (Git history) | Unverified $15B scale, inconsistent score scale and threat IDs; supply-chain domain numbered 00; blanket revoke/migrate response |
| Domain 00 Cross-Domain Sovereignty Governance (CDG).png | Broad legal and structural-impossibility claims |
| Domain 01 Wallet and Key Sovereignty (WKS).png | Timelock and key-possession language overstates covered paths and coercion protection |
| Domain 02 Endpoint and Device Defense (EDD).png | Universal execution guarantee and duplicate/mislabeled endpoint IDs |
| Domain 03 OPSEC and Physical Security (OPS).png | Unverified incident figures, duplicate OPS-00, and coercion-decoy assumptions |
| Domain 04 Social Media and Platform Security (SMS).png | Unverified growth percentage; conflicting SMS-13/15 roles; categorical fee/recovery claims |
| Domain 05 On-Chain Monitoring and Transaction Defense (OCM).png | Conflicting OCM-06/08 roles, unverified percentages, and simulation overstatement |
| Domain 06 Supply Chain Defense (SCD).png | Unverified trend/score claims, duplicate SCD-10, and an omitted hook-blocking control |

Each image was visually inspected during the November 7, 2026 integrity review. The overall header has since been replaced and checked against the current definitions; the seven domain images still require replacement.

## Domain headers

The ten SVG headers in `domain-headers/` use a distinct accent for each numbered domain, a shared charcoal background, and readable titles. Each SVG includes an accessible title and description. Domain names, control counts, and links also appear as text in the domain README. These generated headers replace the retired domain PNGs in current navigation. Regenerate them with `python tools/generate_reference.py`; do not edit generated SVGs manually.

## CryptoSHIELD logo kit

The [logo and usage guide](logo/README.md) provides mark/icon previews, SVG and PNG choices, attribution, copyable Markdown, and guidance for humans and automated publishers. The [manifest](logo/manifest.json) inventories 48 supplied image files with dimensions and SHA-256 values; the [original package](logo/cryptoshield-logo.zip) is preserved. Launch graphics contain fixed framework counts and need a version check before reuse.
