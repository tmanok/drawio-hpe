# HP & HPE server stencils for draw.io

Original vector hardware elevations for diagrams.net (draw.io), made for physical rack diagrams, infrastructure documentation and cable planning.

**Two matching shapes per server configuration: front and rear.** Use the front for rack placement and the rear for networking, management and power cabling.

## Pilot: HP ProLiant DL380p Gen8

2U, 8 SFF, four-port 1GbE FlexibleLOM, both three-slot risers, two PSUs, and all eight drive trays populated. Other bay and rear configurations are separate future entries.

**Front elevation**

![Front elevation](vector-sources/DL380p-Gen8-8SFF-front.svg)

**Rear elevation**

![Rear elevation](vector-sources/DL380p-Gen8-8SFF-rear.svg)

| Model | Front | Rear | Draw.io |
|---|---|---|---|
| DL380p Gen8 (8 SFF) | [SVG](vector-sources/DL380p-Gen8-8SFF-front.svg) | [SVG](vector-sources/DL380p-Gen8-8SFF-rear.svg) | [Front XML](vector-sources/DL380p-Gen8-8SFF-front.xml) · [Rear XML](vector-sources/DL380p-Gen8-8SFF-rear.xml) |

## Batch 01 checkpoint

| Model | Front | Rear | Draw.io |
|---|---|---|---|
| HPE ProLiant DL580 Gen10 (48 SFF) | [SVG](vector-sources/DL580-Gen10-48SFF-front.svg) | [SVG](vector-sources/DL580-Gen10-48SFF-rear.svg) | [Front XML](vector-sources/DL580-Gen10-48SFF-front.xml) · [Rear XML](vector-sources/DL580-Gen10-48SFF-rear.xml) |
| HPE Apollo 4200 Gen10 (24 LFF + 4 LFF rear) | [SVG](vector-sources/Apollo-4200-Gen10-24LFF-4RearLFF-front.svg) | [SVG](vector-sources/Apollo-4200-Gen10-24LFF-4RearLFF-rear.svg) | [Front XML](vector-sources/Apollo-4200-Gen10-24LFF-4RearLFF-front.xml) · [Rear XML](vector-sources/Apollo-4200-Gen10-24LFF-4RearLFF-rear.xml) |
| HPE ProLiant Compute DL340 Gen12 12 LFF | [SVG](vector-sources/DL340-Gen12-12LFF-front.svg) | [SVG](vector-sources/DL340-Gen12-12LFF-rear.svg) | [Front XML](vector-sources/DL340-Gen12-12LFF-front.xml) · [Rear XML](vector-sources/DL340-Gen12-12LFF-rear.xml) |
| HP ProLiant BL25p G1 (2 SCSI) | [SVG](vector-sources/BL25p-G1-2SCSI-front.svg) | [SVG](vector-sources/BL25p-G1-2SCSI-rear.svg) | [Front XML](vector-sources/BL25p-G1-2SCSI-front.xml) · [Rear XML](vector-sources/BL25p-G1-2SCSI-rear.xml) |
| HPE ProLiant ML30 Gen9 (4 LFF, bezel removed) | [SVG](vector-sources/ML30-Gen9-4LFF-front.svg) | [SVG](vector-sources/ML30-Gen9-4LFF-rear.svg) | [Front XML](vector-sources/ML30-Gen9-4LFF-front.xml) · [Rear XML](vector-sources/ML30-Gen9-4LFF-rear.xml) |
| HPE ProLiant DL360 Gen11 (20 EDSFF) | [SVG](vector-sources/DL360-Gen11-20EDSFF-front.svg) | [SVG](vector-sources/DL360-Gen11-20EDSFF-rear.svg) | [Front XML](vector-sources/DL360-Gen11-20EDSFF-front.xml) · [Rear XML](vector-sources/DL360-Gen11-20EDSFF-rear.xml) |
| HPE ProLiant DL525 Gen13 20 EDSFF | [SVG](vector-sources/DL525-Gen13-20EDSFF-front.svg) | [SVG](vector-sources/DL525-Gen13-20EDSFF-rear.svg) | [Front XML](vector-sources/DL525-Gen13-20EDSFF-front.xml) · [Rear XML](vector-sources/DL525-Gen13-20EDSFF-rear.xml) |
| HPE ProLiant DL120 Gen9 8 SFF | [Front SVG](vector-sources/DL120-Gen9-8SFF-front.svg) | [Rear SVG](vector-sources/DL120-Gen9-8SFF-rear.svg) | [Front XML](vector-sources/DL120-Gen9-8SFF-front.xml) · [Rear XML](vector-sources/DL120-Gen9-8SFF-rear.xml) |

Batch 01 is in progress with 8 of 19 queued pairs drawn. The combined library contains 18 shapes for nine physical configurations. The Apollo front corrections await verification. The ML30 PSU handles passed component review. [Sources and QA](vector-sources/PHOTO-REFERENCES.md)

## Installation

1. Download [HP-HPE-Library.xml](vector-hq/HP-HPE-Library.xml) using GitHub's Download raw file option.
2. Open [diagrams.net](https://app.diagrams.net/), then **File → Open Library from → Device**.
3. Choose the XML and drag either elevation onto the canvas. Connect cables using its connector anchors.
4. Use individual XMLs for single shapes. Standalone SVGs can be imported as images but lack the custom anchors.

Rack elevations use a common nominal 1200 × 109.09-per-U scale; non-rack equipment will use documented physical proportions.

## Repository

- [Combined library](vector-hq/HP-HPE-Library.xml)
- [Vector source files](vector-sources/)
- [Photo references](vector-sources/PHOTO-REFERENCES.md): direct photo and SVG links side by side for both faces.
- [Reusable components](components/) : Gen8 SmartDrive and SID source artwork.
- [Production workflow](WORKFLOW.md): research, drawing, validation and review gates.

## Scope and status

The intended collection spans HP, HPE and legacy Compaq ProLiant rack servers, towers, blades and edge compute, with related chassis considered separately. Default drawings populate all supported drive trays, risers and power supplies. Optional expansion cards are not invented. Distinct drive-bay and rear I/O variants must be identified rather than assumed interchangeable. The exact DL380p Gen8 8 SFF pilot revision c8fd35a74580f4a5d1d46c716e5945d292fc6d55 is manually accepted. Independent rendered visual QA and live draw.io import remain pending. The DL580 Gen10, Apollo 4200 Gen10, DL340 Gen12, BL25p G1, ML30 Gen9, DL360 Gen11, DL525 Gen13 and DL120 Gen9 pairs are production checkpoints pending Batch 01 independent review.

## Attribution

Original vector reconstructions based on credited hardware references. This is an unofficial project and is not endorsed by HP or HPE. Product names identify hardware; source photos remain with their respective owners and are linked, not redistributed. Artwork is not a manufacturing drawing. A repository-wide license has not yet been selected.

Maintained by Triston Line.

## Catalogue and batch state

- [Catalogue documentation](catalogue/README.md)
- [Working configuration catalogue](catalogue/configurations.csv)
- [Batch queue](catalogue/BATCHES.md): 402 provisional candidates in 22 batches.
- [Review ledger](catalogue/review-state.json) and [review protocol](catalogue/reviews/README.md)

Production resumes verified checkpoints before advancing; review gates and corrections take precedence. [Editable runbook](https://docs.google.com/document/d/1HN4GBzv3ZuT0Ck8Oc2kLjt2zngZciEyR4UBuNbVvT1k/edit) coordinates both tasks.
