# Batch queue: Initial assignments

Maintainer: Triston Line. Original catalogue: December 8, 2026. Bootstrap: December 9, 2026.

402 provisional research-first production candidates in 22 batches; 804 planned elevations. These are not independently confirmed distinct physical configurations. 20 candidates on research hold, 2 source-asserted CPU aliases excluded pending confirmation. The accepted pilot is excluded from new production.

Seed 20261208. Original ProLiant data-row order followed by related catalogue order, filter PENDING, Fisher-Yates descending shuffle using unsigned 32-bit LCG state = (1664525 * state + 1013904223) mod 2^32, random = state / 2^32. Assign shuffled index modulo 22 to Batch 01 through Batch 22. Never rebuild or reshuffle; append verified variants to future batches. Record scope changes and reconcile ledger, summary and runbook.

| Batch | Pairs | Front | Rear | Complete | Review |
|---|---:|---:|---:|---:|---|
| PILOT | 1 | 1 | 1 | 1 | MANUALLY_ACCEPTED |
| Batch 01 | 19 | 19 | 19 | 8 (IN_PROGRESS) | Corrections pending independent verification (0/5) |
| Batch 02 | 19 | 19 | 19 | 0 | NOT_READY (0/5) |
| Batch 03 | 19 | 19 | 19 | 0 | NOT_READY (0/5) |
| Batch 04 | 19 | 19 | 19 | 0 | NOT_READY (0/5) |
| Batch 05 | 19 | 19 | 19 | 0 | NOT_READY (0/5) |
| Batch 06 | 19 | 19 | 19 | 0 | NOT_READY (0/5) |
| Batch 07 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 08 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 09 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 10 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 11 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 12 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 13 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 14 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 15 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 16 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 17 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 18 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 19 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 20 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 21 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |
| Batch 22 | 18 | 18 | 18 | 0 | NOT_READY (0/5) |

## Batch 01

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0265 | ML330 G3 | ML | Tower / convertible rack |
| cfg-p-0168 | DL560 G1 | DL | Rack |
| cfg-p-0344 | SL165z G7 | SL | Multi-node / dense rack |
| cfg-p-0164 | DL385p Gen8 | DL | Rack |
| cfg-p-0273 | ML350 G4p | ML | Tower / convertible rack |
| cfg-p-0305 | m350 | Moonshot | Cartridge / microserver |
| cfg-p-0187 | DL585 G7 | DL | Rack |
| cfg-p-0370 | XL260a Gen9 | XL | Multi-node / dense rack |
| cfg-p-0166 | DL525 Gen13 | DL | Rack |
| cfg-r-0004 | Apollo 4200 Gen10 | Apollo / Compute | Rack / HPC |
| cfg-p-0233 | ML30 Gen9 | ML | Tower / convertible rack |
| cfg-r-0008 | Apollo sx40 | Apollo / Compute | Rack / HPC |
| cfg-p-0064 | DL120 Gen9 | DL | Rack |
| cfg-p-0037 | BL620c G7 | BL | Blade |
| cfg-p-0288 | ML370 G6 | ML | Tower / convertible rack |
| cfg-p-0181 | DL580 Gen10 | DL | Rack |
| cfg-p-0110 | DL340 Gen12 | DL | Rack |
| cfg-p-0126 | DL360 Gen11 | DL | Rack |
| cfg-p-0010 | BL25p G1 | BL | Blade |

## Batch 01 checkpoint, December 9, 2026

Completed pair: `cfg-p-0181`, DL580 Gen10 48 SFF. The two elevations passed rendered comparison and export validation. Live draw.io library import passed. All four shapes rendered in the sidebar. Completed pair: `cfg-r-0004`, Apollo 4200 Gen10 24 LFF + 4 LFF rear. Both faces passed rendered visual comparison and export validation. Live draw.io import is pending for this pair. Completed pair: `cfg-p-0110`, DL340 Gen12 12 LFF. Both elevations passed rendered comparison and SVG/XML validation. Live draw.io import pending. December 10 checkpoint: cfg-p-0010, BL25p G1 with both SCSI carriers installed. Fifteen assigned candidates remain. Resume Batch 01 before selecting Batch 02.

| Candidate | Evidence gap |
|---|---|
| DL385p Gen8 8 SFF | Both checked gallery files are 1600 × 1600 px including margins. Each full object spans approximately 1536 px or less, below the 1600 px face-width gate. The service guide establishes layout. Seek larger native front and rear photos. [Source 1](https://media.gekko-computer.de/images/Shop1600px/10009427_1.jpg) · [Source 2](https://media.gekko-computer.de/images/Shop1600px/10009427_4.jpg) · [Source 3](https://support.hpe.com/hpesc/public/api/document/c03351259#page=6) |
| ML30 Gen9 | The checked front/rear composite is 502 × 508 px total and the front bezel hides the carriers. Seek matched, bezel-off 4 LFF or 8 SFF imagery and a rear photo with a compatible PSU option. [Source 1](https://cdn.shopify.com/s/files/1/0065/1906/2613/files/ML30_gen9_front-back.jpg?v=1587750570) · [Source 2](https://www.hpe.com/psnow/doc/c04834991.html) |
| DL360 Gen11 | A 2400 × 1800 1WorldSync rear image clears the width gate at about 2050 px and shows the NS204i-u, serial module and two 800 W PSUs. Its paired 2400 × 1800 front shows a bezel over the carriers. The Techbuyer CTO chassis image is 1100 × 1100 px. Seek a qualifying un-bezeled front and confirm the selected rear riser and boot option against it. [Rear photo](https://cdn.cs.1worldsync.com/68/9f/689fc2ce-9150-4b3a-aabc-2f2425b2174f.jpg) · [Bezeled front](https://cdn.cs.1worldsync.com/fa/4b/fa4ba49f-7680-443d-9ecc-fa554c0ad813.jpg) · [Techbuyer photo](https://www.techbuyer.com/media/catalog/product/P/5/P52499_B21_hpe_proliant_dl360_g11_8sff_server_01_f056.jpg) |

December 11 checkpoint: Completed and rendered both faces for cfg-p-0233, ML30 Gen9 4 LFF hot-plug tower with bezel removed, and cfg-p-0126, DL360 Gen11 20 EDSFF. The library holds 14 shapes. Batch 01 is IN_PROGRESS with six of 19 pairs, and no independent audit is due until Batch 01 is complete. Thirteen assigned configurations remain. The DL360 Gen11 8 SFF reference gap recorded below is history for a separately configured front, not the front of the drawn 20 EDSFF pair. The DL385p Gen8 chassis pair still needs native photographs that meet the face-width minimum.

### Photo research handoff, December 9, 2026

These findings update the evidence gaps recorded at the preceding artwork checkpoint. Production should start with the ML30 Gen9. All figures below refer to downloaded source files. Approximate face widths exclude the background and visible top or side panels.

| Candidate | Front and rear evidence | Production use |
|---|---|---|
| Batch 01, ML30 Gen9, cfg-p-0233 | [Bezel-off front](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4938.jpg), 2402 × 4445 px, about 2000 px across the face. [Rear](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4949.jpg), 2414 × 4702 px, about 2100 px across the face. Both are near straight-on views of the same four-LFF hot-plug tower. | Both faces clear 1600 px. The front has two installed carriers and two fillers. Populate all four bays from the installed carrier geometry. The rear has two installed 460 W hot-plug supplies. [Detached drives and carriers](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4939.jpg), [PSU close-up](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4952.jpg), [closed bezel](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4937.jpg), [HPE QuickSpecs](https://www.hpe.com/psnow/doc/c04834991.html). The whole-face photo gap is resolved for this variant. Artwork and QA are pending. |
| Batch 01, DL360 Gen11, cfg-p-0126 | [Exposed front](https://cdn02.plentymarkets.com/269f2q1olluv/item/images/135671/full/132222--11-von-1--2.jpg), 1600 × 947 px with margins, suitable for layout only. [Rear with two PSUs](https://cdn.cs.1worldsync.com/68/9f/689fc2ce-9150-4b3a-aabc-2f2425b2174f.jpg), 2400 × 1800 px. | Still needs a matching exposed front at native face width and a carrier detail reference for the selected bay arrangement. |
| Batch 01, DL385p Gen8, cfg-p-0164 | [Populated eight-SFF front](https://servak.com.ua/image/magictoolbox_cache/419267ecd07e32b6189774b5cc1353bf/1/3/1371_product/original/3520760384/HP_ProLiant_DL385p_G8_8_SFF_Servak_2.jpg), 1280 × 720 px, oblique. [Dual-PSU rear](https://media.gekko-computer.de/images/Shop1600px/10009427_4.jpg), 1600 × 1600 px with margins. | Use for layout only. The 2000 × 2000 Piospartslap gallery also leaves substantial background around each face. The SHI front for the Maximized Consolidation system shows a different bay layout. |
| Batch 02, MicroServer Gen10 Plus, cfg-p-0298 | [Exposed front](https://www.storagereview.com/wp-content/uploads/2020/03/StorageReview-HPE-ProLiant-MicroServer-Gen10-Plus-Front-Open2.jpg), 4656 × 2150 px, about 3900 px across the face. [Rear](https://www.storagereview.com/wp-content/uploads/2020/03/StorageReview-HPE-ProLiant-MicroServer-Gen10-Plus-Rear.jpg), 4271 × 2040 px, about 3800 px across the face. Both are straight-on views from the same review. | Both faces clear 1600 px. The front shows the four bays empty. Verify installed-drive appearance before drawing. Identify the optional rear card separately from the onboard ports. [HPE drive installation reference](https://support.hpe.com/hpesc/public/docDisplay?docId=a00073430en_us&docLocale=en_US&page=GUID-6F545A60-AF41-4D37-B350-8C5F833EB3D0.html). |

### Photo coverage across the unfinished Batch 01 configurations

The following evidence covers all 16 unfinished configurations on December 9, 2026. Readiness here refers to photo research. The three completed artwork pairs are recorded in the checkpoint above.

| ID | Configuration | Evidence and remaining work | Sources |
|---|---|---|---|
| cfg-p-0265 | ML330 G3 | Both faces needed. The front illustration is 1400 px wide. | [HPE document](https://support.hpe.com/hpesc/public/api/document/c04283012) |
| cfg-p-0168 | DL560 G1 | Both faces needed. The first-generation listing image is 600 × 600 px. Search for the original ProLiant DL560 without a generation suffix. | [Image](https://item-shopping.c.yimg.jp/i/n/aqua-light_12494-1_1) |
| cfg-p-0344 | SL165z G7 | Both faces needed for the selected node and chassis configuration. The 600 × 746 px layout image cannot establish full-face detail. | [HPE document](https://support.hpe.com/hpesc/public/api/document/c04284493) / [Image](https://s4.itho.me/sites/default/files/images/483-%E5%B0%81%E9%9D%A2%E6%95%85%E4%BA%8B-%E7%B6%B2%E9%A0%812-P25-600-1.png) |
| cfg-p-0164 | DL385p Gen8 | Both faces needed. The 8 SFF gallery has a 1600 px canvas with margins. See populated-front and dual-PSU references above. | [Image](https://media.gekko-computer.de/images/Shop1600px/10009427_4.jpg) |
| cfg-p-0273 | ML350 G4p | Both faces needed. The tower gallery originals are 1280 px wide. | [Gallery 1](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/43321/53224/ML350_G4p_Tower_Front__25349.1544204512.jpg?c=2) / [Gallery 4](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/43321/53227/ML350_G4p_Tower_Back__07644.1544204531.jpg?c=2) |
| cfg-p-0305 | m350 | Both cartridge faces needed. The QuickSpecs image is 1013 px wide. Chassis and fan-controller images show different hardware. | [HPE document](https://support.hpe.com/hpesc/public/api/document/c04384060) |
| cfg-p-0187 | DL585 G7 | Both faces needed. The checked chassis gallery originals are 1280 px wide. | [Gallery 1](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/45456/61029/DL585_G7_Front__63473.1447794387.jpg?c=2) / [Gallery 4](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/45456/61032/DL585_G7_Back__47607.1447794389.jpg?c=2) |
| cfg-p-0370 | XL260a Gen9 | Both node faces needed. The QuickSpecs image is 623 × 483 px and the secondary image is 640 × 480 px. | [HPE document](https://support.hpe.com/hpesc/public/api/document/c05211228) / [Image](https://www.karma-group.ru/upload/iblock/485/HPE-PROLIANT-XL260A-GEN9.webp) |
| cfg-p-0166 | DL525 Gen13 | Both faces needed. HPE identifies the model. The image returned by the secondary search depicts a DL325 Gen11. | [HPE product page](https://www.hpe.com/us/en/products/compute/proliant/dl525-gen13.html) |
| cfg-p-0233 | ML30 Gen9 | Ready for drawing. The matched 4 LFF front and dual-460 W rear, with carrier and PSU close-ups, are documented above. | [Front](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4938.jpg) / [Rear](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4949.jpg) |
| cfg-r-0008 | Apollo sx40 | Both faces needed. QuickSpecs pages 1 and 2 give front and rear layout at 901 px wide each. | [HPE document](https://support.hpe.com/hpesc/public/api/document/a00016717enw) |
| cfg-p-0064 | DL120 Gen9 | Both faces needed. Available 1024 × 768 px gallery views and a 1200 × 647 px image fall below the minimum. | [Image](https://cdn.cs.1worldsync.com/30/2a/302a81d9-b7f9-4e9b-9b5e-2d86388438eb.jpg) / [Image](https://cdn02.plentymarkets.com/269f2q1olluv/item/images/133258/full/122264-05.jpg) |
| cfg-p-0037 | BL620c G7 | Both blade faces needed. QuickSpecs image is 1080 × 927 px. Larger parts photos depict the motherboard or stripped chassis. | [HPE document](https://support.hpe.com/hpesc/public/api/document/c04123319) / [Image](https://files.ekmcdn.com/itinstock/images/hp-proliant-bl620c-g7-blade-server-chassis-hdd-backplane-only-%283%29-40921-p.jpg?v=0e1c1353-59d1-4aa2-9e09-e6876ca6051d) |
| cfg-p-0288 | ML370 G6 | Both faces needed. The rear gallery view is 1280 × 960 px. The 1600 px detail covers only the drive cage. | [Image](https://c1.neweggimages.com/ProductImageCompressAll1280/59-107-003-09.jpg) / [Drive cage](https://documents.hoopesolutions.com/uploads/photo-20241209VsaowiuiKCwwrNEqpohD151731.jpg) |
| cfg-p-0126 | DL360 Gen11 | Rear clears the width gate. Need a compatible exposed front and carrier detail for the chosen configuration. | [Rear](https://cdn.cs.1worldsync.com/68/9f/689fc2ce-9150-4b3a-aabc-2f2425b2174f.jpg) |
| cfg-p-0010 | BL25p G1 | Matched 3648 × 2736 px originals show the Azuremyst blade. Both faces exceed 1600 px across. The front is viewed from above and the oblique rear shows the midplane connectors. Confirm installed carrier detail and orthographic connector placement before drawing. | [Front](https://upload.wikimedia.org/wikipedia/commons/4/45/Azuremyst_EU_retired_WoW_server_blade_%286846111093%29.jpg) / [Rear](https://upload.wikimedia.org/wikipedia/commons/d/d9/Azuremyst_EU_retired_WoW_server_blade_%286846114425%29.jpg) |

### Configurations ready for drawing after source verification

These three Batch 01 configurations have verified references. Each still needs both elevations and rendered QA. The earlier rows preserve the original search history.

| Configuration | Evidence for production |
|---|---|
| BL25p G1 | Both 3648 × 2736 originals exceed 1600 px across the blade. HP user guide 377853-001 pp. 8 to 10 shows LED detail, both populated carriers and a straight-on rear. Use the left power and right signal connector positions from p. 10. [Front](https://upload.wikimedia.org/wikipedia/commons/4/45/Azuremyst_EU_retired_WoW_server_blade_%286846111093%29.jpg) · [Rear](https://upload.wikimedia.org/wikipedia/commons/d/d9/Azuremyst_EU_retired_WoW_server_blade_%286846114425%29.jpg) · [Front drawing](https://www.somanuals.com/html/9/HP-Hewlett-Packard-Server-BL25P-User-Manual.html#9_0) · [Rear drawing](https://www.somanuals.com/html/9/HP-Hewlett-Packard-Server-BL25P-User-Manual.html#10_0) |
| DL360 Gen11 20 EDSFF | QuickSpecs p. 4 embeds an 1800 × 562 populated EDSFF front. The face spans about 1615 px. HPE identifies the standard rear and the two x8 OCP interfaces for this variant on p. 7. The 2400 × 1800 rear photo shows both PSUs. Use two processors for the secondary riser. Omit the optional SID on this variant. The separate 8 SFF front still needs a larger source. [Populated front](https://support.hpe.com/hpesc/public/api/document/a50004306enw#page=4) · [Rear](https://cdn.cs.1worldsync.com/68/9f/689fc2ce-9150-4b3a-aabc-2f2425b2174f.jpg) · [Rear options](https://support.hpe.com/hpesc/public/api/document/a50004306enw#page=7) · [Carrier diagram](https://support.hpe.com/hpesc/public/docDisplay?docId=sd00002445en_us&page=GUID-DF7F784E-21F4-41F4-B95E-546AD74A66F5.html) |
| ML30 Gen9 4 LFF | Matched bezel-off front and rear exceed 1600 px across the face. Detached carriers and power supply detail are documented in the batch handoff. [Front](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4938.jpg) · [Rear](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4949.jpg) · [Carriers](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4939.jpg) · [PSU](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4952.jpg) · [QuickSpecs](https://www.hpe.com/psnow/doc/c04834991.html) |

### December 12 checkpoint

Added `cfg-p-0166`, HPE ProLiant DL525 Gen13 20 EDSFF, with all 20 carriers, three half-height PCIe slot covers, two 1000 W M-CRPS and two modules in the rear NS204mff. HPE's native front image shows the same EDSFF CTO chassis with 16 installed E3.S drives and the alternate center module. QuickSpecs p. 7 shows the exact four-drive center cage used in this stencil; pp. 8 and 18 list 20-drive x2 direct attach for CQ1 2027. No optional serial or OCP network card is specified. Both faces passed rendered production QA and XML validation. Live diagrams.net library import passed for both elevations. Batch 01 is IN_PROGRESS, with seven of 19 pairs and 12 still queued. The combined library holds 16 shapes.

| Configuration | Evidence checked and result |
|---|---|
| HPE ProLiant DL525 Gen13 20 EDSFF | [Native HPE front](https://assets.ext.hpe.com/is/image/hpedam/s00016504?scl=1&fmt=png-alpha) · [Native HPE rear](https://assets.ext.hpe.com/is/image/hpedam/s00016505?scl=1&fmt=png-alpha) · [20-bay diagram](https://support.hpe.com/hpesc/public/api/document/a50014669enw#page=7) |
| DL120 Gen9 8 SFF | Serverworlds 777426-B21 original front and rear are 1600 × 1600 px files. Their foreground spans at most 1426 px front and 1390 px rear, below 1600 px across the actual face. The 2560w front endpoint also returns a 1600 px image. Seek larger exact 8 SFF front and compatible rear photos. [Original front](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/58623/109897/777426-B21_Front__98305.1742925841.jpg?c=2) · [Original rear](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/58623/109899/777426-B21_Back__56674.1742925848.jpg?c=2) |

### December 13 source checks

The original files below are layout references. All checked faces fell below 1600 native pixels across the chassis face. Batch 01 remains in progress with seven of 19 pairs and the combined library holds 16 shapes.

| Configuration | Evidence and remaining blocker | Direct sources |
|---|---|---|
| HP ProLiant DL560 G1 (`cfg-p-0168`) | The paired archive photos show the first-generation SCSI front and a compatible dual-PSU rear. The full frames are 750 × 292 and 750 × 294 px. Both faces still need larger native photos. | [Front](https://mcbia.com/auction/randy/HP-Proliant-DL560-1.jpg) · [Rear](https://mcbia.com/auction/randy/HP-Proliant-DL560-2.jpg) |
| HP ProLiant DL385p Gen8 8 SFF (`cfg-p-0164`) | The alternate Serverworlds eBay front and rear photos are each 1280 × 1280 px. The front shows fillers and the rear shows an empty PSU bay. The earlier dual-PSU Gekko gallery remains below the required face width. | [Front](https://i.ebayimg.com/images/g/SowAAOSwZFJczKOw/s-l1600.webp) · [Rear](https://i.ebayimg.com/images/g/zpcAAOSwNXpczKPC/s-l1600.webp) |
| HP ProLiant ML350 G4p (`cfg-p-0273`) | The Newegg rack-model front is 640 × 480 px. The existing separate tower gallery still falls below the required width. Both faces of a compatible configuration remain unresolved. | [Front](https://c1.neweggimages.com/ProductImageOriginal/59-105-107-01.jpg) |
| HPE Apollo sx40 (`cfg-r-0008`) | The newer Express Computer Systems originals are 1080 × 1080 px each. The annotated elevated views show the two-SFF front and dual-PSU rear but remain below the native face-width threshold. | [Front](https://expresscomputersystems.com/cdn/shop/files/hpe-apollo-sx40-fron-diagram.jpg?v=1692822579) · [Rear](https://expresscomputersystems.com/cdn/shop/files/hpe-apollo-sx40-back-diagram.jpg?v=1692822579) |
| HPE ProLiant DL120 Gen9 8 SFF (`cfg-p-0064`) | The separate 2000 × 2000 px gallery files have wide margins. The oblique front and dual-PSU rear each span about 1180 px including the outer hardware. The alternate Minnesota Computers gallery is at most 1600 px across the whole image and shows a different single-PSU rear. | [Front](https://www.piospartslap.de/media/image/product/18147/lg/hp-proliant-dl120-g9-gen9-2x-e5-2620-v4-4c-3ghz-32-gb-ram-8x-sff-p440-4g-no-hdd~2.jpg) · [Rear](https://www.piospartslap.de/media/image/product/18147/lg/hp-proliant-dl120-g9-gen9-2x-e5-2620-v4-4c-3ghz-32-gb-ram-8x-sff-p440-4g-no-hdd~3.jpg) · [Alternate front](https://i.ebayimg.com/images/g/E6wAAeSwsr5pwwBV/s-l1600.webp) · [Alternate rear](https://i.ebayimg.com/images/g/zXIAAeSwQHtpwwBV/s-l1600.webp) |
| HP ProLiant ML370 G6 (`cfg-p-0288`) | The Newegg source originals are 2304 × 1728 px with a wide white background. The front spans about 1020 px even with the open door. The rear is about 715 px across. Both actual tower faces fall below the width requirement. | [Front](https://c1.neweggimages.com/ProductImageOriginal/59-107-003-03.jpg) · [Rear](https://c1.neweggimages.com/ProductImageOriginal/59-107-003-09.jpg) |

### Additional photo leads for the next production run

These links supplement the source checks above. No complete front/rear pair was verified against the 1600 native pixel face-width gate. Use the matched component diagrams alongside any newly found qualifying photos. Keep node and enclosure hardware separate.

| Configuration | Reference images | What to check next |
|---|---|---|
| DL385p Gen8 8 SFF (`cfg-p-0164`) | [Owner front composite](https://img.ricardostatic.ch/images/c55535ac-fce7-48f5-8c92-dc464109f7b1/t_1800x1350/hp-proliant-dl385p-gen8-super-homelab), 1283 × 1350 px. [Owner rear](https://img.ricardostatic.ch/images/1d0c9823-9691-4329-ad2f-f04173f45a91/t_1800x1350/hp-proliant-dl385p-gen8-super-homelab), 1800 × 956 px. [Second front](https://www.server-it.ru/69530-thickbox_default/server-hp-proliant-dl385p-gen8-653203-b21.jpg), 1000 × 1000 px. | The owner rear shows both PSU faces and installed optional NICs in an elevated view. Native camera resolution could not be verified from the CDN rendition. Look for a native uncropped rear and a wider exposed eight-SFF front. [Owner listing and configuration](https://www.ricardo.ch/de/a/hp-proliant-dl385p-gen8-super-homelab-1256036562/) |
| ML330 G3 (`cfg-p-0265`) | [Front](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/46084/63400/ML330_G3_Front__18042.1418947894.1280.1280__88622.1418948784.1280.1280__23364.1559657146.jpg?c=2) and [rear](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/46084/63402/ML330_G3_Back__58288.1418947903.1280.1280__70768.1418948784.1280.1280__76426.1559657151.jpg?c=2), both 1280 × 1280 px. | Matched straight-on tower views for SKU 353093-002. The bezel obscures the disk area. Seek wider photos and an exposed view of the drive assembly. [SKU listing](https://www.serverworlds.com/refurbished-hp-ml330-g3-3-06ghz-512mb-353093-002/) |
| DL585 G7 (`cfg-p-0187`) | [Front](https://www.itcreations.com/dist/landing/i/dl585g7/carousel/dl585g7-2.png) and [rear](https://www.itcreations.com/dist/landing/i/dl585g7/carousel/dl585g7-3.png), both 460 × 400 px. | The rear shows four installed PSUs and the slot layout. Use the [HP rear component map, p. 79](https://support.hpe.com/hpesc/public/api/document/c02288833?v=1681980532000#page=79) for component identification. Both faces still need larger photos. |
| SL165z G7 (`cfg-p-0344`) | [Loaded z6000 chassis from the node I/O side](https://i.ebayimg.com/images/g/JIEAAOSwfcVULVVC/s-l1600.webp), 1600 × 649 px with margins. | The view shows both installed nodes and the face is narrower than the canvas. Find wider views of the selected configuration and confirm the opposite face and shared chassis hardware against [HPE QuickSpecs](https://support.hpe.com/hpesc/public/api/document/c04284493). |
| DL120 Gen9 (`cfg-p-0064`) | [Populated front](https://servermall.ru/upload/iblock/108/qhbcczarrwy4tg046nymm172s5kiw9i2/hpe_proliant_dl120_gen_9.png), 800 × 226 px. [Fixed single-PSU rear](https://servermall.ru/upload/iblock/0b0/78a4qbh0okqyggf1kjdx541y7qqoi3lr/e07c0d4b69c5718c85d23fac03c8fdae.jpg), 640 × 480 px. | Use as secondary layout evidence only. Verify the front bay layout against the exact eight-SFF option. Source the selected compatible rear PSU arrangement separately. |
| BL620c G7 (`cfg-p-0037`) | [Blade product image](https://www.cdiscount.com/pdt2/9/9/0/1/700x700/hew0884962502990/rw/hp-proliant-bl620c-g7-serveur-lame-2-voies.jpg) and [HP connector-cover diagram, p. 28](https://images10.newegg.com/User-Manual/User_Manual_59-107-377.pdf#page=28). | The published product render is a lead only and was not verified at native resolution. Seek the front and the uncapped midplane connector face of the full-height blade. |

### December 13 follow-up photo index

These 20 additional images support component identification and layout checks. Prioritize the DL120 carrier and DL585 control close-ups. Each configuration still needs a qualifying matched pair. Dimensions describe the downloaded files in pixels.

| Configuration | Direct photos | Production notes |
|---|---|---|
| DL120 Gen9, cfg-p-0064 | [Front](https://i.ebayimg.com/images/g/6UgAAOSwlO9hRlDC/s-l1600.webp) · [Carrier](https://i.ebayimg.com/images/g/dn8AAOSwoeJhRlDD/s-l1600.webp) · [Controls](https://i.ebayimg.com/images/g/proAAOSwj~phRlDE/s-l1600.webp) · [Rear](https://i.ebayimg.com/images/g/CO4AAOSwakdhRlC~/s-l1600.webp) · [USB and VGA](https://i.ebayimg.com/images/g/ATwAAOSwOlxhRlDA/s-l1600.webp) | [Seller gallery](https://www.ebay.com/itm/124908434094). All five views are 1600 × 1200. The exposed carrier spans about 600 px. Use its latch and indicator detail, the optical bay, control strip and rear USB/VGA arrangement. The full chassis has margins. |
| DL385p Gen8, cfg-p-0164 | [Front](https://i.ebayimg.com/images/g/f8UAAOSwRM5kC08D/s-l1600.webp) · [Rear](https://i.ebayimg.com/images/g/SCQAAOSwB7pkC08I/s-l1600.jpg) · [Product label](https://i.ebayimg.com/images/g/~2YAAOSwKkBkC08D/s-l1600.webp) · [Rear angle](https://media.gekko-computer.de/images/Shop1600px/10009427_3.jpg) | [8 SFF listing](https://www.ebay.co.uk/itm/404196904886). The front is 1600 × 869 and rear is 1600 × 811, both with margins. The 1600 × 535 label identifies 653203-B21. The separate 1600 × 1600 oblique view shows the PSU side. |
| DL585 G7, cfg-p-0187 | [Front](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/58730/106686/DL585_G7_Front__87020.1724254276.jpg?c=2) · [Controls](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/58730/106687/DL585_G7_Logo__50377.1724254276.jpg?c=2) · [Rear bays](https://i.ebayimg.com/images/g/rOwAAOSw5vljNHTv/s-l1600.jpg) · [Fitted rear](https://www.piospartslap.de/media/image/product/10850/lg/hp-proliant-dl585-g7-2x-amd-opteron-6344-12-core-260ghz-16gb-pc3-ram-sas-hdd-p410i-8-bay-25~2.webp) | [590480-B21 gallery](https://www.serverworlds.com/hp-590480-b21-proliant-dl585-g7-cto-server-chassis/). The 1280 × 1280 front and close-up show the right-side UID, NIC indicators, USB and vertical VGA. The separate 1600 × 1067 rear shows empty PSU bays. The 2000 × 2000 rear has wide margins but shows installed supplies. |
| ML370 G6, cfg-p-0288 | [Closed door](https://c1.neweggimages.com/ProductImageOriginal/59-107-003-04.jpg) · [Open side](https://c1.neweggimages.com/ProductImageOriginal/59-107-003-08.jpg) · [LFF cage](https://i.ebayimg.com/images/g/IssAAOSwd~RZU9r0/s-l1600.webp) | [625589-001 tower](https://www.newegg.com/hp-proliant-ml370-g6-625589-001-tower/p/N82E16859107003). Two 2304 × 1728 views clarify the door, ventilation and side-panel relationship. The tower occupies a narrow portion of each frame. The separate 1280 × 1280 two-LFF cage is an optional variant. |
| BL620c G7, cfg-p-0037 | [Upright front](https://cdn.cs.1worldsync.com/e1/f1/e1f1f86c-90ef-41dd-8e86-dae527493bd0.jpg) · [Horizontal front](https://i.ebayimg.com/images/g/rjUAAOSwS7BexBN6/s-l1600.webp) · [Midplane side](https://i.ebayimg.com/images/g/QIoAAOSwiGBexBN7/s-l1600.webp) | The 640 × 480 front shows two vertical carriers. The [600332-B21 gallery](https://www.ebay.com/itm/293585530664) shows a horizontal blade and oblique enclosure connectors at 1000 × 1000 each. Confirm rotation and option compatibility before using connector locations. |
| Apollo sx40, cfg-r-0008 | [Front and top](https://expresscomputersystems.com/cdn/shop/files/hpe-apollo-sx40-main.jpg?v=1692822579) | [Open chassis](https://expresscomputersystems.com/products/hpe-proliant-apollo-sx40-configurable), 1080 × 1080. The elevated view shows the stacked front drive area and fan row. Use for orientation only. |

### Batch 01 evidence update, December 15, 2026

Seven of 19 pairs are published. The table combines new photo checks with previously recorded measurements. The DL120 Gen9 8 SFF front now has a full-size source. All twelve configurations still need at least one matching face. Revisit each as new evidence becomes available.

| Configuration | Evidence | Remaining work |
|---|---|---|
| DL120 Gen9 (cfg-p-0064) | [8 SFF original](https://c1.neweggimages.com/ProductImageOriginal/A4M5_1_2017080336964086.jpg) · [788091-S01 listing](https://www.newegg.com/hp-proliant-dl120-g9-788091-s01-rack/p/01N-01GG-00019) · [3PAR rear](https://media.gekko-computer.de/images/Shop1600px/10008140_3.jpg) · [4 LFF front](https://cdn.cs.1worldsync.com/e3/03/e3036d02-a8fe-4558-bd7c-e81b2151c898.jpg) · [Fixed rear](https://c1.neweggimages.com/ProductImageOriginal/59-108-756-04.jpg) · [Guide](https://support.hpe.com/hpesc/public/api/document/c04447808) | The 788091-S01 eight-SFF front clears the width requirement. The 5074 × 1500 original shows about 4890 px across the face, three paired columns at left, two lower carriers at right, a media bay and vertical USB. Seek a matching native dual-PSU rear. The 1600 × 1600 3PAR derivative has margins and option differences. The 2400 × 1800 four-LFF front has a different control layout. The 640 × 480 fixed-supply rear belongs to 777424-B21. |
| DL385p Gen8 (cfg-p-0164) | [25 SFF rear](https://media.gekko-computer.de/images/Shop1600px/10009108_4.jpg) · [12 LFF front](https://media.bechtle.com/is/180712/1c4b3d4ee288fc9434f5175bf56070570/c3/-/fc820e7fef37483a84c72431a0b942c8?quality=75&version=0&x=3840) | The 1600 × 1600 rear shows stacked supplies and the second riser position covered on a 25 SFF unit. The 3840 × 1385 rendition shows 12 LFF bays. Neither establishes the requested 8 SFF pair. |
| DL585 G7 (cfg-p-0187) | [CTO front](https://cdn11.bigcommerce.com/s-b18w/images/stencil/1280x1280/products/58730/106693/DL_585_G7_Frontwhite1__73336.1724256914.jpg?c=2) · [Angled front](https://www.itcreations.com/dist/landing/i/dl585g7/carousel/dl585g7-1.png) · [Rear](https://www.itcreations.com/dist/landing/i/dl585g7/carousel/dl585g7-3.png) | The 590480-B21 oblique front is 1280 × 1280. The 460 × 400 angled front and prior four-supply rear lack native face width. Both faces needed. |
| ML370 G6 (cfg-p-0288) | [Tower](https://www.czech-server.cz/img.asp?stiid=26006) | The angled tower view is 1920 × 1280. The entire foreground spans about 945 px including the side. Both faces needed. |
| ML330 G3 (cfg-p-0265) | [Front](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/46084/63400/ML330_G3_Front__18042.1418947894.1280.1280__88622.1418948784.1280.1280__23364.1559657146.jpg?c=2) · [Rear](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/46084/63402/ML330_G3_Back__58288.1418947903.1280.1280__70768.1418948784.1280.1280__76426.1559657151.jpg?c=2) · [Guide](https://support.hpe.com/hpesc/public/api/document/c04283012) | The 353093-002 bezel-on front and rear are each 1280 × 1280. Need exposed drives and a matching rear at full width. Exclude the ML310 G1 rear returned in search. |
| BL620c G7 (cfg-p-0037) | [Front](https://i.ebayimg.com/images/g/rjUAAOSwS7BexBN6/s-l1600.webp) · [Midplane](https://i.ebayimg.com/images/g/QIoAAOSwiGBexBN7/s-l1600.webp) · [Guide](https://support.hpe.com/hpesc/public/api/document/c04123319) | The 600332-B21 horizontal blade and oblique midplane views are each 1000 × 1000. Need wider blade faces with visible connector orientation. |
| SL165z G7 (cfg-p-0344) | [Node I/O](https://i.ebayimg.com/images/g/JIEAAOSwfcVULVVC/s-l1600.webp) · [Guide](https://support.hpe.com/hpesc/public/api/document/c04284493) | The loaded z6000 node I/O photo is 1600 × 649 including margins. Need both faces with the same node count and shared power hardware. |
| Moonshot m350 (cfg-p-0305) | [QuickSpecs](https://support.hpe.com/hpesc/public/api/document/c04384060) | The 1013 px QuickSpecs illustration lacks face detail. Search results show enclosure hardware. Need both cartridge faces including the midplane interface. |
| XL260a Gen9 (cfg-p-0370) | [QuickSpecs](https://support.hpe.com/hpesc/public/api/document/c05211228) · [Node](https://www.karma-group.ru/upload/iblock/485/HPE-PROLIANT-XL260A-GEN9.webp) | The 623 × 483 QuickSpecs illustration and 640 × 480 product image lack node face detail. Need both node faces. Exclude generic tray diagrams. |
| DL560 G1 (cfg-p-0168) | [Excluded front](https://cdn11.bigcommerce.com/s-2mzfab8ce4/images/stencil/1280x1280/products/532761/539254/201201-001-201201-001__77294.1707324686.jpg?c=1) | The 750 px archive pair remains the matched reference. Exclude the 762 × 521 search result for 201201-001, identified as DL580 G2. |
| ML350 G4p (cfg-p-0273) | [G4 rear](https://www.serveur-occasion.com/4936-large_default/serveur-hp-proliant-ml350-g4-1-x-xeon-35-rack-5u.jpg) | The 600 × 600 rear listing identifies G4. G4p compatibility is unconfirmed. Both matching G4p faces needed. |
| Apollo sx40 (cfg-r-0008) | [Front and top](https://expresscomputersystems.com/cdn/shop/files/hpe-apollo-sx40-main_1600x.jpg?v=1692822579) · [Rear](https://expresscomputersystems.com/cdn/shop/files/hpe-apollo-sx40-back-diagram_800x.jpg?v=1692822579) | The 1080 × 1080 elevated view and 800 × 800 annotated rear lack the required width. Seek the two-SFF front and dual-supply rear. |

### DL120 Gen9 production checkpoint, December 15, 2026

The [eight-SFF front](https://c1.neweggimages.com/ProductImageOriginal/A4M5_1_2017080336964086.jpg) and [dual-input rear](https://retail.era.ca/cdn/shop/files/1790878126241-2026-10-01-12.03.27.jpg?v=1790878137) resolve the earlier evidence gap for cfg-p-0064. Both [elevations and evidence](../vector-sources/PHOTO-REFERENCES.md#dl120-gen9-8-sff) passed rendered production comparison and XML checks. Live import and independent review remain pending. Batch 01 has eight of 19 pairs published, 11 unfinished and 18 library shapes including the pilot.

### December 16 evidence checkpoint

Batch 01 has 8 of 19 published pairs. Three unfinished configurations remain blocked after direct photo inspection. The independent report still holds Batch 02.

| Configuration | Evidence gap | Photos |
|---|---|---|
| DL385p Gen8 8 SFF (`cfg-p-0164`) | ServerOrbit's populated 8 SFF front and oblique dual-PSU rear are each 800 × 800 px. The Express 1080 × 1080 comparison sheet also shows the 8 SFF front, but the rear panel shows one installed PSU and one blank. Neither gallery meets the 1600 px actual-face gate. | [Photo 1](https://serverorbit.com/images/detailed/289/HPE-703931-001-Ethernet-Proliant-DL385P-Server.jpg) · [Photo 2](https://serverorbit.com/images/detailed/289/HPE-703931-001-Proliant-DL385P-Hot-plug-Server.jpg) · [Photo 3](https://expresscomputersystems.com/cdn/shop/products/4496312467541_2.resize-low.jpg?v=1668201585) |
| DL585 G7 (`cfg-p-0187`) | The matched ServerWorlds 653746-001 gallery originals are 1280 × 1280 px each, including the blue surround. The rear has two installed power supplies and two empty positions. Both faces remain below the actual-face gate. | [Photo 1](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/45456/61029/DL585_G7_Front__63473.1447794387.jpg?c=2) · [Photo 2](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/45456/61032/DL585_G7_Back__47607.1447794389.jpg?c=2) |
| BL620c G7 (`cfg-p-0037`) | The additional oblique front and side/top gallery images for 600332-B21 are 1000 × 1000 px. The side/top view is useful for orientation only. No additional full midplane elevation qualifies. | [Photo 1](https://i.ebayimg.com/images/g/9ysAAOSwopNexBN6/s-l1600.webp) · [Photo 2](https://i.ebayimg.com/images/g/4vsAAOSw58ZexBN6/s-l1600.webp) · [Photo 3](https://i.ebayimg.com/images/g/8hsAAOSwp49exBN7/s-l1600.webp) |

### December 18 evidence checkpoint

Batch 01 has 8 of 19 published pairs. The four configurations below still lack qualifying front and rear photo coverage. The two Apollo 4200 Gen10 front corrections remain pending independent verification. Batch 02 remains on hold.

| Configuration | Evidence gap | Sources |
|---|---|---|
| DL385p Gen8 8 SFF (`cfg-p-0164`) | Cyberpuerta's 703931-001 image is an elevated populated 8 SFF front, 400 × 400 px. The service guide's 8 SFF and rear reference images are 675 px wide. The Gekko gallery still delivers 1600 × 1600 px frames with margins. Obtain larger exact-model photos of both faces. | [Front photo](https://www.cyberpuerta.mx/img/product/XL/CP-HP-703931-001-1.jpg) · [Service guide](https://images10.newegg.com/User-Manual/User_Manual_59-108-101.pdf#page=81) |
| DL585 G7 (`cfg-p-0187`) | The Newegg populated front is 640 × 480 px. The elevated eBay rear is 1600 × 1067 px, with the full server under 1260 px wide and all four PSU openings vacant. Both faces still need wider photos and the rear needs installed-PSU detail. | [Front photo](https://c1.neweggimages.com/ProductImageOriginal/59-107-137-02.jpg) · [Rear photo](https://i.ebayimg.com/images/g/rOwAAOSw5vljNHTv/s-l1600.jpg) |
| ML370 G6 (`cfg-p-0288`) | The Hoople gallery front is a populated straight-on rack orientation with the door absent. The 1600 × 1144 px file has under 1580 px across the foreground and does not supply a matching rear. The tower and rack orientations should be identified before selecting a matched pair. | [Rack front photo](https://documents.hoopesolutions.com/uploads/photo-20241209VsaowiuiKCwwrNEqpohD151731.jpg) |
| Apollo sx40 2 SFF (`cfg-r-0008`) | The Express open-top 2 SFF photo is 1080 × 1080 px and oblique. HPE QuickSpecs show the populated two-carrier front and dual-PSU rear in elevated annotated photographs embedded at 901 × 283 px and 901 × 356 px respectively. Both faces remain below the native gate. | [Open-top front photo](https://expresscomputersystems.com/cdn/shop/files/hpe-apollo-sx40-main.jpg?v=1692822579) · [QuickSpecs front](https://media.bsi.uk.com/pdf/quickspecs/hpe/sx40.pdf#page=1) · [QuickSpecs rear](https://media.bsi.uk.com/pdf/quickspecs/hpe/sx40.pdf#page=2) |

## Batch 02

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0248 | ML115 G5 | ML | Tower / convertible rack |
| cfg-p-0141 | DL380 G6 | DL | Rack |
| cfg-p-0360 | XL170r Gen9 | XL | Multi-node / dense rack |
| cfg-p-0007 | BL20p G2 | BL | Blade |
| cfg-p-0324 | 1600 | Numeric | Legacy tower / rack |
| cfg-p-0213 | DX910 1U | DX | Edge blade |
| cfg-p-0021 | BL460c G5 | BL | Blade |
| cfg-p-0041 | BL680c G7 | BL | Blade |
| cfg-p-0081 | DL165 G6 | DL | Rack |
| cfg-p-0298 | MicroServer Gen10 Plus | MicroServer | Microserver |
| cfg-p-0176 | DL580 G4 | DL | Rack |
| cfg-p-0085 | DL180 G5 | DL | Rack |
| cfg-p-0306 | m400 | Moonshot | Cartridge / microserver |
| cfg-p-0051 | DL2x170h G6 | DL | Multi-node / dense rack |
| cfg-p-0219 | EL8000s | EL | Edge compute |
| cfg-p-0242 | ML110 G6 | ML | Tower / convertible rack |
| cfg-p-0323 | 1500 | Numeric | Legacy tower / rack |
| cfg-p-0361 | XL170r Gen10 | XL | Multi-node / dense rack |
| cfg-p-0365 | XL220n Gen10 Plus | XL | Multi-node / dense rack |

## Batch 03

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0167 | DL540 Gen12 | DL | Rack |
| cfg-p-0054 | DL20 Gen10 | DL | Rack |
| cfg-p-0267 | ML330 G6 | ML | Tower / convertible rack |
| cfg-p-0157 | DL385 G6 | DL | Rack |
| cfg-p-0034 | BL490c G7 | BL | Blade |
| cfg-p-0317 | 400 | Numeric | Legacy tower / rack |
| cfg-p-0022 | BL460c G6 | BL | Blade |
| cfg-r-0029 | Moonshot 1500 chassis | Modular | Enclosure / chassis |
| cfg-p-0058 | DL80 Gen9 | DL | Rack |
| cfg-p-0089 | DL180se G6 | DL | Rack |
| cfg-p-0171 | DL560 Gen10 | DL | Rack |
| cfg-p-0009 | BL20p G4 | BL | Blade |
| cfg-p-0134 | DL365 Gen13 | DL | Rack |
| cfg-p-0223 | e910 1U | Edgeline | Edge blade |
| cfg-p-0042 | BL685c G1 | BL | Blade |
| cfg-p-0172 | DL560 Gen11 | DL | Rack |
| cfg-p-0190 | DL740 G1 | DL | Rack |
| cfg-p-0244 | ML110 Gen9 | ML | Tower / convertible rack |
| cfg-r-0022 | Apollo r2200 Gen10 chassis | Modular | Enclosure / chassis |

## Batch 04

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-r-0017 | Edgeline EL8000t | Edgeline | Edge system / chassis |
| cfg-p-0079 | DL165 G5 | DL | Rack |
| cfg-p-0335 | 6500 | Numeric | Legacy tower / rack |
| cfg-p-0311 | m710p | Moonshot | Cartridge / microserver |
| cfg-r-0032 | s6500 chassis | Modular | Enclosure / chassis |
| cfg-p-0239 | ML110 G3 | ML | Tower / convertible rack |
| cfg-p-0140 | DL380 G5 | DL | Rack |
| cfg-p-0294 | ML570 G4 | ML | Tower / convertible rack |
| cfg-p-0308 | m700 | Moonshot | Cartridge / microserver |
| cfg-p-0352 | SL390s G7 | SL | Multi-node / dense rack |
| cfg-p-0144 | DL380 Gen10 | DL | Rack |
| cfg-p-0320 | 850R | Numeric | Rack |
| cfg-p-0379 | XL645d Gen10 Plus | XL | Multi-node / dense rack |
| cfg-p-0192 | DL760 G2 | DL | Rack |
| cfg-p-0132 | DL365 Gen10 Plus | DL | Rack |
| cfg-p-0354 | SL4545 G7 | SL | Multi-node / dense rack |
| cfg-p-0153 | DL385 G1 | DL | Rack |
| cfg-p-0270 | ML350 G2 | ML | Tower / convertible rack |
| cfg-p-0238 | ML110 G2 | ML | Tower / convertible rack |

## Batch 05

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0086 | DL180 G6 | DL | Rack |
| cfg-p-0246 | ML110 Gen11 | ML | Tower / convertible rack |
| cfg-p-0052 | DL4x170h G6 | DL | Multi-node / dense rack |
| cfg-p-0139 | DL380 G4 | DL | Rack |
| cfg-p-0261 | ML310e Gen8 | ML | Tower / convertible rack |
| cfg-p-0130 | DL365 G1 | DL | Rack |
| cfg-p-0381 | XL730f Gen9 | XL | Multi-node / dense rack |
| cfg-p-0083 | DL170e G6 | DL | Multi-node / dense rack |
| cfg-p-0263 | ML330 G1 | ML | Tower / convertible rack |
| cfg-p-0240 | ML110 G4 | ML | Tower / convertible rack |
| cfg-p-0234 | ML30 Gen10 | ML | Tower / convertible rack |
| cfg-p-0252 | ML150 G5 | ML | Tower / convertible rack |
| cfg-p-0314 | m750 | Moonshot | Cartridge / microserver |
| cfg-r-0028 | DX8000 chassis | Modular | Enclosure / chassis |
| cfg-p-0162 | DL385 Gen11 | DL | Rack |
| cfg-p-0245 | ML110 Gen10 | ML | Tower / convertible rack |
| cfg-p-0074 | DL160 G6 | DL | Rack |
| cfg-p-0271 | ML350 G3 | ML | Tower / convertible rack |
| cfg-p-0053 | DL20 Gen9 | DL | Rack |

## Batch 06

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0243 | ML110 G7 | ML | Tower / convertible rack |
| cfg-p-0143 | DL380 Gen9 | DL | Rack |
| cfg-p-0029 | BL465c G6 | BL | Blade |
| cfg-p-0011 | BL25p G2 | BL | Blade |
| cfg-p-0231 | ML10 Gen9 | ML | Tower / convertible rack |
| cfg-p-0057 | DL60 Gen9 | DL | Rack |
| cfg-p-0230 | ML10 | ML | Tower / convertible rack |
| cfg-r-0041 | Synergy 660 Gen10 | Synergy | Blade / compute module |
| cfg-p-0222 | Thin Micro TM200 | Edge | Compact / edge |
| cfg-p-0375 | XL420 Gen10 | XL | Multi-node / dense rack |
| cfg-p-0109 | DL325 Gen13 | DL | Rack |
| cfg-p-0012 | BL30p G1 | BL | Blade |
| cfg-p-0284 | ML370 G2 | ML | Tower / convertible rack |
| cfg-p-0019 | BL420c Gen8 | BL | Blade |
| cfg-p-0016 | BL45p G2 | BL | Blade |
| cfg-p-0069 | DL145 G2 | DL | Rack |
| cfg-p-0004 | BL10e | BL | Blade |
| cfg-p-0146 | DL380 Gen11 | DL | Rack |
| cfg-p-0228 | e920d 2U | Edgeline | Edge blade |

## Batch 07

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0331 | 5000 | Numeric | Legacy tower / rack |
| cfg-p-0353 | SL4540 Gen8 | SL | Multi-node / dense rack |
| cfg-p-0008 | BL20p G3 | BL | Blade |
| cfg-p-0369 | XL250a Gen9 | XL | Multi-node / dense rack |
| cfg-p-0113 | DL345 Gen12 | DL | Rack |
| cfg-p-0195 | DL980 G7 | DL | Rack |
| cfg-p-0345 | SL170s G6 | SL | Multi-node / dense rack |
| cfg-p-0006 | BL20p G1 | BL | Blade |
| cfg-p-0118 | DL360 G4 | DL | Rack |
| cfg-p-0065 | DL140 G1 | DL | Rack |
| cfg-r-0009 | Compute XD690 | Apollo / Compute | Rack / HPC |
| cfg-p-0120 | DL360 G5 | DL | Rack |
| cfg-p-0018 | BL280c G6 | BL | Blade |
| cfg-p-0347 | SL210t Gen8 | SL | Multi-node / dense rack |
| cfg-p-0070 | DL145 G3 | DL | Rack |
| cfg-p-0255 | ML310 G1 | ML | Tower / convertible rack |
| cfg-p-0033 | BL490c G6 | BL | Blade |
| cfg-p-0280 | ML350e Gen8 | ML | Tower / convertible rack |

## Batch 08

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0260 | ML310 G5p | ML | Tower / convertible rack |
| cfg-p-0193 | DL785 G5 | DL | Rack |
| cfg-p-0174 | DL580 G2 | DL | Rack |
| cfg-p-0080 | DL165 G5p | DL | Rack |
| cfg-p-0072 | DL160 G5 | DL | Rack |
| cfg-p-0296 | MicroServer Gen8 | MicroServer | Microserver |
| cfg-p-0084 | DL170h G6 | DL | Multi-node / dense rack |
| cfg-p-0194 | DL785 G6 | DL | Rack |
| cfg-p-0035 | BL495c G5 | BL | Blade |
| cfg-p-0075 | DL160 Gen8 | DL | Rack |
| cfg-p-0315 | m800 | Moonshot | Cartridge / microserver |
| cfg-p-0088 | DL180 Gen10 | DL | Rack |
| cfg-p-0363 | XL190r Gen10 | XL | Multi-node / dense rack |
| cfg-p-0217 | EL220 Gen12 | EL | Edge compute |
| cfg-p-0161 | DL385 Gen10 Plus v2 | DL | Rack |
| cfg-p-0125 | DL360 Gen10 Plus | DL | Rack |
| cfg-p-0227 | e920 1U | Edgeline | Edge blade |
| cfg-p-0274 | ML350 G5 | ML | Tower / convertible rack |

## Batch 09

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0250 | ML150 G2 | ML | Tower / convertible rack |
| cfg-p-0313 | m710x-L | Moonshot | Cartridge / microserver |
| cfg-p-0310 | m710 | Moonshot | Cartridge / microserver |
| cfg-r-0027 | DX2000 chassis | Modular | Enclosure / chassis |
| cfg-r-0005 | Apollo 4510 Gen10 | Apollo / Compute | Rack / HPC |
| cfg-r-0034 | Synergy 12000 Frame | Modular | Enclosure / chassis |
| cfg-p-0254 | ML150 Gen9 | ML | Tower / convertible rack |
| cfg-p-0350 | SL270s Gen8 | SL | Multi-node / dense rack |
| cfg-p-0047 | CL830 | CL | Cluster / modular |
| cfg-p-0014 | BL40p G1 | BL | Blade |
| cfg-p-0290 | ML530 G2 | ML | Tower / convertible rack |
| cfg-p-0232 | ML10 v2 | ML | Tower / convertible rack |
| cfg-p-0038 | BL660c Gen8 | BL | Blade |
| cfg-p-0318 | 600 | Numeric | Legacy tower / rack |
| cfg-p-0286 | ML370 G4 | ML | Tower / convertible rack |
| cfg-p-0358 | XD685 | XD | HPC / AI rack |
| cfg-p-0101 | DL320e Gen8 | DL | Rack |
| cfg-p-0163 | DL385 Gen13 | DL | Rack |

## Batch 10

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0178 | DL580 G7 | DL | Rack |
| cfg-p-0326 | 2000 | Numeric | Legacy tower / rack |
| cfg-p-0376 | XL420 Gen10 Plus | XL | Multi-node / dense rack |
| cfg-p-0214 | DX910 2U | DX | Edge blade |
| cfg-p-0170 | DL560 Gen9 | DL | Rack |
| cfg-p-0259 | ML310 G5 | ML | Tower / convertible rack |
| cfg-p-0135 | DL370 G6 | DL | Rack |
| cfg-p-0383 | XL750f Gen9 | XL | Multi-node / dense rack |
| cfg-r-0040 | Synergy 660 Gen9 | Synergy | Blade / compute module |
| cfg-p-0333 | 6000 | Numeric | Legacy tower / rack |
| cfg-p-0173 | DL580 G1 | DL | Rack |
| cfg-r-0031 | s4500 chassis | Modular | Enclosure / chassis |
| cfg-p-0003 | BL2x220c G7 | BL | Blade |
| cfg-p-0108 | DL325 Gen12 | DL | Rack |
| cfg-p-0300 | MicroServer Gen11 | MicroServer | Microserver |
| cfg-p-0131 | DL365 G5 | DL | Rack |
| cfg-p-0150 | DL380e Gen8 | DL | Rack |
| cfg-p-0087 | DL180 Gen9 | DL | Rack |

## Batch 11

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0374 | XL420 Gen9 | XL | Multi-node / dense rack |
| cfg-p-0188 | DL585a Gen13 | DL | Rack |
| cfg-p-0100 | DL320 Gen12 SP | DL | Rack |
| cfg-p-0372 | XL270d Gen10 | XL | Multi-node / dense rack |
| cfg-p-0366 | XL225n Gen10 Plus | XL | Multi-node / dense rack |
| cfg-p-0103 | DL320s | DL | Rack |
| cfg-r-0036 | Synergy 480 Gen9 | Synergy | Blade / compute module |
| cfg-p-0091 | DL320 G1 | DL | Rack |
| cfg-p-0183 | DL585 G1 | DL | Rack |
| cfg-p-0256 | ML310 G2 | ML | Tower / convertible rack |
| cfg-p-0063 | DL120 G7 | DL | Rack |
| cfg-p-0169 | DL560 Gen8 | DL | Rack |
| cfg-p-0129 | DL360p Gen8 | DL | Rack |
| cfg-p-0002 | BL2x220c G6 | BL | Blade |
| cfg-p-0292 | ML570 G2 | ML | Tower / convertible rack |
| cfg-p-0225 | e910f | Edgeline | Edge blade |
| cfg-r-0015 | Edgeline EL4000 | Edgeline | Edge system / chassis |
| cfg-r-0020 | Apollo k6000 chassis | Modular | Enclosure / chassis |

## Batch 12

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0189 | DL590/64 | DL | Rack |
| cfg-p-0138 | DL380 G3 | DL | Rack |
| cfg-p-0067 | DL140 G3 | DL | Rack |
| cfg-p-0099 | DL320 Gen12 | DL | Rack |
| cfg-p-0071 | DL145 Gen11 | DL | Rack |
| cfg-p-0115 | DL360 G1 | DL | Rack |
| cfg-p-0321 | 1000 | Numeric | Legacy tower / rack |
| cfg-p-0380 | XL675d Gen10 Plus | XL | Multi-node / dense rack |
| cfg-p-0111 | DL345 Gen10 Plus | DL | Rack |
| cfg-p-0253 | ML150 G6 | ML | Tower / convertible rack |
| cfg-p-0005 | BL10e G2 | BL | Blade |
| cfg-p-0226 | e910t 2U | Edgeline | Edge blade |
| cfg-p-0382 | XL740f Gen9 | XL | Multi-node / dense rack |
| cfg-p-0175 | DL580 G3 | DL | Rack |
| cfg-p-0364 | XL220a Gen8 v2 | XL | Multi-node / dense rack |
| cfg-p-0249 | ML150 G1 | ML | Tower / convertible rack |
| cfg-p-0112 | DL345 Gen11 | DL | Rack |
| cfg-p-0023 | BL460c G7 | BL | Blade |

## Batch 13

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0032 | BL480c G1 | BL | Blade |
| cfg-p-0179 | DL580 Gen8 | DL | Rack |
| cfg-p-0030 | BL465c G7 | BL | Blade |
| cfg-p-0322 | 1200 | Numeric | Legacy tower / rack |
| cfg-r-0007 | Apollo pc40 | Apollo / Compute | Rack / HPC |
| cfg-p-0309 | m700p | Moonshot | Cartridge / microserver |
| cfg-r-0010 | Compute XD700 | Apollo / Compute | Rack / HPC |
| cfg-p-0020 | BL460c G1 | BL | Blade |
| cfg-r-0042 | Synergy 660 Gen10 Plus | Synergy | Blade / compute module |
| cfg-p-0090 | DL185 G5 | DL | Rack |
| cfg-r-0016 | Edgeline EL8000 | Edgeline | Edge system / chassis |
| cfg-p-0147 | DL380 Gen12 | DL | Rack |
| cfg-r-0019 | Apollo 6000 chassis | Modular | Enclosure / chassis |
| cfg-p-0068 | DL145 G1 | DL | Rack |
| cfg-p-0097 | DL320 G6 | DL | Rack |
| cfg-p-0061 | DL120 G5 | DL | Rack |
| cfg-p-0289 | ML530 G1 | ML | Tower / convertible rack |
| cfg-p-0334 | 6400R | Numeric | Rack |

## Batch 14

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0121 | DL360 G6 | DL | Rack |
| cfg-p-0220 | EL9000 | EL | Edge compute |
| cfg-p-0283 | ML370 G1 | ML | Tower / convertible rack |
| cfg-p-0224 | e910 2U | Edgeline | Edge blade |
| cfg-r-0035 | z6000 G6 chassis | Modular | Enclosure / chassis |
| cfg-p-0145 | DL380 Gen10 Plus | DL | Rack |
| cfg-p-0158 | DL385 G7 | DL | Rack |
| cfg-p-0221 | EC200a | Edge | Compact / edge |
| cfg-p-0013 | BL35p G1 | BL | Blade |
| cfg-p-0277 | ML350 Gen10 | ML | Tower / convertible rack |
| cfg-p-0373 | XL290n Gen10 Plus | XL | Multi-node / dense rack |
| cfg-p-0059 | DL110 Gen10 Plus | DL | Rack |
| cfg-r-0026 | c7000 | Modular | Enclosure / chassis |
| cfg-p-0039 | BL660c Gen9 | BL | Blade |
| cfg-p-0349 | SL250s Gen8 | SL | Multi-node / dense rack |
| cfg-p-0040 | BL680c G5 | BL | Blade |
| cfg-p-0148 | DL380a Gen11 | DL | Rack |
| cfg-p-0137 | DL380 G2 | DL | Rack |

## Batch 15

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-r-0023 | BL e-Class enclosure | Modular | Enclosure / chassis |
| cfg-p-0362 | XL190r Gen9 | XL | Multi-node / dense rack |
| cfg-p-0045 | BL685c G7 | BL | Blade |
| cfg-p-0093 | DL320 G3 | DL | Rack |
| cfg-p-0117 | DL360 G3 | DL | Rack |
| cfg-p-0330 | 4500 | Numeric | Legacy tower / rack |
| cfg-p-0278 | ML350 Gen11 | ML | Tower / convertible rack |
| cfg-p-0076 | DL160 Gen9 | DL | Rack |
| cfg-r-0012 | Edgeline EL20 | Edgeline | Edge system / chassis |
| cfg-p-0165 | DL394 Gen12 | DL | Rack |
| cfg-p-0359 | XD685 Air | XD | HPC / AI rack |
| cfg-r-0033 | SL6500 chassis | Modular | Enclosure / chassis |
| cfg-r-0038 | Synergy 480 Gen10 Plus | Synergy | Blade / compute module |
| cfg-p-0116 | DL360 G2 | DL | Rack |
| cfg-p-0024 | BL460c Gen8 | BL | Blade |
| cfg-p-0325 | 1850R | Numeric | Rack |
| cfg-r-0003 | Apollo 4200 Gen9 | Apollo / Compute | Rack / HPC |
| cfg-p-0299 | MicroServer Gen10 Plus v2 | MicroServer | Microserver |

## Batch 16

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0043 | BL685c G5 | BL | Blade |
| cfg-p-0312 | m710x | Moonshot | Cartridge / microserver |
| cfg-p-0327 | 2500 | Numeric | Legacy tower / rack |
| cfg-p-0367 | XL230a Gen9 | XL | Multi-node / dense rack |
| cfg-p-0124 | DL360 Gen10 | DL | Rack |
| cfg-p-0343 | SL165z G6 | SL | Multi-node / dense rack |
| cfg-p-0094 | DL320 G4 | DL | Rack |
| cfg-p-0036 | BL495c G6 | BL | Blade |
| cfg-p-0026 | BL460c Gen10 | BL | Blade |
| cfg-p-0095 | DL320 G5 | DL | Rack |
| cfg-p-0257 | ML310 G3 | ML | Tower / convertible rack |
| cfg-p-0268 | ML330e G1 | ML | Tower / convertible rack |
| cfg-p-0185 | DL585 G5 | DL | Rack |
| cfg-p-0295 | ML750 G1 | ML | Tower / convertible rack |
| cfg-p-0180 | DL580 Gen9 | DL | Rack |
| cfg-p-0184 | DL585 G2 | DL | Rack |
| cfg-p-0332 | 5500 | Numeric | Legacy tower / rack |
| cfg-p-0133 | DL365 Gen11 | DL | Rack |

## Batch 17

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0114 | DL345 Gen13 | DL | Rack |
| cfg-p-0149 | DL380a Gen12 | DL | Rack |
| cfg-p-0156 | DL385 G5p | DL | Rack |
| cfg-r-0024 | BL p-Class enclosure | Modular | Enclosure / chassis |
| cfg-p-0060 | DL110 Gen11 | DL | Rack |
| cfg-p-0015 | BL45p G1 | BL | Blade |
| cfg-p-0346 | SL170z G6 | SL | Multi-node / dense rack |
| cfg-p-0050 | CL1850R | CL | Cluster / modular |
| cfg-p-0106 | DL325 Gen10 Plus v2 | DL | Rack |
| cfg-p-0056 | DL20 Gen11 | DL | Rack |
| cfg-p-0001 | BL2x220c G5 | BL | Blade |
| cfg-p-0025 | BL460c Gen9 | BL | Blade |
| cfg-r-0021 | Apollo r2000 chassis | Modular | Enclosure / chassis |
| cfg-p-0287 | ML370 G5 | ML | Tower / convertible rack |
| cfg-p-0082 | DL165 G7 | DL | Rack |
| cfg-p-0046 | CL380 | CL | Cluster / modular |
| cfg-r-0006 | Apollo kl20 | Apollo / Compute | Rack / HPC |
| cfg-p-0236 | ML30 Gen11 | ML | Tower / convertible rack |

## Batch 18

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0297 | MicroServer Gen10 | MicroServer | Microserver |
| cfg-r-0037 | Synergy 480 Gen10 | Synergy | Blade / compute module |
| cfg-p-0337 | 8000 | Numeric | Legacy tower / rack |
| cfg-r-0001 | Apollo 35 | Apollo / Compute | Rack / HPC |
| cfg-p-0276 | ML350 Gen9 | ML | Tower / convertible rack |
| cfg-p-0247 | ML115 G1 | ML | Tower / convertible rack |
| cfg-p-0304 | m300 | Moonshot | Cartridge / microserver |
| cfg-p-0378 | XL450 Gen10 | XL | Multi-node / dense rack |
| cfg-p-0102 | DL320e Gen8 v2 | DL | Rack |
| cfg-p-0048 | CL830 G2 | CL | Cluster / modular |
| cfg-p-0122 | DL360 G7 | DL | Rack |
| cfg-p-0264 | ML330 G2 | ML | Tower / convertible rack |
| cfg-p-0262 | ML310e Gen8 v2 | ML | Tower / convertible rack |
| cfg-p-0154 | DL385 G2 | DL | Rack |
| cfg-p-0177 | DL580 G5 | DL | Rack |
| cfg-p-0031 | BL465c Gen8 | BL | Blade |
| cfg-p-0275 | ML350 G6 | ML | Tower / convertible rack |
| cfg-p-0229 | e920t 2U | Edgeline | Edge blade |

## Batch 19

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0301 | MicroServer N36L | MicroServer | Microserver |
| cfg-p-0357 | XD680 | XD | HPC / AI rack |
| cfg-p-0096 | DL320 G5p | DL | Rack |
| cfg-p-0107 | DL325 Gen11 | DL | Rack |
| cfg-p-0279 | ML350 Gen12 | ML | Tower / convertible rack |
| cfg-p-0235 | ML30 Gen10 Plus | ML | Tower / convertible rack |
| cfg-p-0159 | DL385 Gen10 | DL | Rack |
| cfg-r-0025 | c3000 | Modular | Enclosure / chassis |
| cfg-p-0371 | XL270d Gen9 | XL | Multi-node / dense rack |
| cfg-p-0319 | 800 | Numeric | Legacy tower / rack |
| cfg-p-0062 | DL120 G6 | DL | Rack |
| cfg-r-0014 | Edgeline EL1000 | Edgeline | Edge system / chassis |
| cfg-p-0105 | DL325 Gen10 Plus | DL | Rack |
| cfg-r-0013 | Edgeline EL300 | Edgeline | Edge system / chassis |
| cfg-p-0339 | SL2x170z G6 | SL | Multi-node / dense rack |
| cfg-p-0355 | XD230 | XD | HPC / AI rack |
| cfg-p-0155 | DL385 G5 | DL | Rack |
| cfg-p-0182 | DL580 Gen12 | DL | Rack |

## Batch 20

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0351 | SL335s G7 | SL | Multi-node / dense rack |
| cfg-p-0293 | ML570 G3 | ML | Tower / convertible rack |
| cfg-r-0018 | ProLiant Compute EL2000 chassis | Edgeline | Edge system / chassis |
| cfg-p-0027 | BL465c G1 | BL | Blade |
| cfg-p-0307 | m510 | Moonshot | Cartridge / microserver |
| cfg-p-0092 | DL320 G2 | DL | Rack |
| cfg-p-0329 | 4000 | Numeric | Legacy tower / rack |
| cfg-p-0328 | 3000 | Numeric | Legacy tower / rack |
| cfg-p-0356 | XD245 | XD | HPC / AI rack |
| cfg-p-0152 | DL384 Gen12 | DL | Rack |
| cfg-p-0191 | DL760 G1 | DL | Rack |
| cfg-p-0377 | XL450 Gen9 | XL | Multi-node / dense rack |
| cfg-p-0218 | EL240 Gen12 | EL | Edge compute |
| cfg-p-0055 | DL20 Gen10 Plus | DL | Rack |
| cfg-p-0017 | BL260c G5 | BL | Blade |
| cfg-p-0291 | ML570 G1 | ML | Tower / convertible rack |
| cfg-p-0160 | DL385 Gen10 Plus | DL | Rack |
| cfg-p-0272 | ML350 G4 | ML | Tower / convertible rack |

## Batch 21

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0241 | ML110 G5 | ML | Tower / convertible rack |
| cfg-p-0269 | ML350 G1 | ML | Tower / convertible rack |
| cfg-p-0281 | ML350e Gen8 v2 | ML | Tower / convertible rack |
| cfg-p-0098 | DL320 Gen11 | DL | Rack |
| cfg-p-0044 | BL685c G6 | BL | Blade |
| cfg-p-0104 | DL325 Gen10 | DL | Rack |
| cfg-r-0002 | Apollo 70 | Apollo / Compute | Rack / HPC |
| cfg-p-0119 | DL360 G4p | DL | Rack |
| cfg-p-0340 | SL160s G6 | SL | Multi-node / dense rack |
| cfg-p-0336 | 7000 | Numeric | Legacy tower / rack |
| cfg-p-0341 | SL160z G6 | SL | Multi-node / dense rack |
| cfg-p-0028 | BL465c G5 | BL | Blade |
| cfg-r-0030 | Moonshot chassis 2.0 | Modular | Enclosure / chassis |
| cfg-p-0282 | ML350p Gen8 | ML | Tower / convertible rack |
| cfg-p-0077 | DL160 Gen10 | DL | Rack |
| cfg-p-0285 | ML370 G3 | ML | Tower / convertible rack |
| cfg-r-0011 | Edgeline EL10 | Edgeline | Edge system / chassis |
| cfg-p-0142 | DL380 G7 | DL | Rack |

## Batch 22

| ID | Candidate | Family | Form factor |
|---|---|---|---|
| cfg-p-0237 | ML110 G1 | ML | Tower / convertible rack |
| cfg-p-0136 | DL380 G1 | DL | Rack |
| cfg-p-0127 | DL360 Gen12 | DL | Rack |
| cfg-r-0039 | Synergy 480 Gen11 | Synergy | Blade / compute module |
| cfg-p-0342 | SL165s G7 | SL | Multi-node / dense rack |
| cfg-p-0128 | DL360e Gen8 | DL | Rack |
| cfg-p-0251 | ML150 G3 | ML | Tower / convertible rack |
| cfg-p-0338 | RL300 Gen11 | RL | Rack |
| cfg-p-0049 | CL1850 | CL | Cluster / modular |
| cfg-p-0073 | DL160 G5p | DL | Rack |
| cfg-p-0266 | ML330 G4 | ML | Tower / convertible rack |
| cfg-p-0078 | DL160se G6 | DL | Rack |
| cfg-p-0348 | SL230s Gen8 | SL | Multi-node / dense rack |
| cfg-p-0368 | XL230k Gen10 | XL | Multi-node / dense rack |
| cfg-p-0186 | DL585 G6 | DL | Rack |
| cfg-p-0258 | ML310 G4 | ML | Tower / convertible rack |
| cfg-p-0066 | DL140 G2 | DL | Rack |
| cfg-p-0123 | DL360 Gen9 | DL | Rack |

### Batch 01 corrections, December 14, 2026

Updated the Apollo 4200 Gen10 left-ear drive maps and pull legend (B01-1213-A) and the latch and indicator on all 12 exposed LFF carriers (B01-1213-B). The [audit front photo](https://cdn.cs.1worldsync.com/c4/06/c406b6a5-4dbb-4f1e-97e6-464f59f33594.jpg) shows the pull legend and populated carriers. [HPE user guide p. 20](https://support.hpe.com/hpesc/public/api/document/a00061191en_us#page=20) confirms both sets of bay numbers. The right pull tab has no confirmed discrepancy in the handoff.

The ML30 Gen9 rear now shows both 460 W handles lowered below the blue fan ratings (B01-1213-C). The [PSU close-up](https://blog.korphome.ru/wp-content/uploads/2016/08/ABC4952.jpg) shows this position. The whole-rear photograph shows the handles raised. Both rendered comparisons and XML validation passed for the two corrected configurations. Live draw.io import remains unverified.

All three findings await independent verification. Batch 01 is in progress with seven of 19 pairs. The library contains 16 shapes. See the [partial audit](reviews/batch-01/20261213T193822Z-partial-c16306f.md) and [correction fingerprints](review-state.json).

### Photo research handoff, December 19, 2026

Batch 01 remains in progress with 8 of 19 front/rear pairs published. The references below refine existing blockers. All three configurations still require exact-variant photographs with at least 1600 native pixels across each face.

| Candidate | Evidence and disposition |
|---|---|
| DL385p Gen8 8 SFF (`cfg-p-0164`) | The Ricardo front composite (713 × 750 px) includes a populated eight-SFF view below the bezel-on view. Its separate rear (1000 × 531 px) shows both supplies and both slot banks, with installed add-in cards. Both views are elevated and below the actual-face width minimum. The Newegg 703931-001 original is 640 × 480 px with the security bezel fitted. HPE QuickSpecs identify 653203-B21 as the 8 SFF CTO and document the optional second riser. Both faces still need wider photographs. [Source 1](https://img.ricardostatic.ch/images/c55535ac-fce7-48f5-8c92-dc464109f7b1/t_1000x750/hp-proliant-dl385p-gen8-super-homelab) · [Source 2](https://img.ricardostatic.ch/images/1d0c9823-9691-4329-ad2f-f04173f45a91/t_1000x750/hp-proliant-dl385p-gen8-super-homelab) · [Source 3](https://c1.neweggimages.com/ProductImageOriginal/59-108-021-03.jpg) · [Source 4](https://www.hpe.com/psnow/doc/c04222529.pdf#page=19) |
| DL560 G1 (`cfg-p-0168`) | HP QuickSpecs DA-11595 identify the original 2U SCSI chassis, two-drive cage, 550 W redundant supplies and three-position PCI-X riser. The storage illustration is layout evidence. The existing 750 px front/rear archive pair remains below the native face-width threshold. [Source 1](https://www.ip4-shop.de/bilder/pdf/dl560g1.pdf#page=28) · [Source 2](https://community.hpe.com/hpeb/attachments/hpeb/itrc-264/135391/1/31068.pdf#page=1) |
| ML350 G4p (`cfg-p-0273`) | HPE QuickSpecs identify rack 382188-405 and tower 382187-405 as separate six-bay hot-plug SCSI G4p CTO configurations. The G4p service guide on PDF page 42 documents the hot-plug rear, including the optional redundant bay and PCI Express slots. These documents establish variant and layout. A native photo pair for one of those exact variants is still needed. [Source 1](https://www.hpe.com/psnow/doc/c04284160.pdf#page=17) · [Source 2](https://hg.flagshiptech.com/ebay/HPManuals/ML350%20G4p%20Maintenance%20and%20Service%20Guide.pdf#page=42) |

### Photo research handoff, December 20, 2026

Batch 01 remains in progress with 8 of 19 pairs published. Both unfinished configurations below still need qualifying evidence before drawing. The Apollo lead is for independent verification of the two corrected front details.

| Candidate | Evidence and disposition |
|---|---|
| DL385p Gen8 8 SFF (`cfg-p-0164`) | The larger Ricardo CDN rendition is 1283 × 1350 px for the composite front and 1800 × 956 px for the rear. The lower front view shows all eight installed carriers, but the entire file is too narrow. The elevated rear shows both installed supplies and both slot banks with add-in cards. Its original native resolution is unconfirmed. The alternate eBay rear is 1165 × 502 px. The TI24h exposed eight-SFF view is 1000 × 1000 px including margins. A qualifying front remains missing. [Ricardo front](https://img.ricardostatic.ch/images/c55535ac-fce7-48f5-8c92-dc464109f7b1/t_1800x1350/hp-proliant-dl385p-gen8-super-homelab) · [Ricardo rear](https://img.ricardostatic.ch/images/1d0c9823-9691-4329-ad2f-f04173f45a91/t_1800x1350/hp-proliant-dl385p-gen8-super-homelab) · [eBay rear](https://i.ebayimg.com/images/g/DScAAOSwakpc3Yd8/s-l1600.jpg) · [TI24h front](https://images.tcdn.com.br/img/img_prod/1249184/servidor_hp_proliant_dl385p_gen8_3527_1_e34909ebe34c819382d5fcbe33e816c9.png) |
| XL260a Gen9 (`cfg-p-0370`) | Two additional Karma Group images are 320 × 240 px each. One is an elevated front three-quarter view and the other is nearly centered but elevated. Both show twin stacked carrier groups with the midplane end out of view. Neither adds qualifying front detail or a rear view. Seek a native pair of the exact node, including the midplane interface. [Oblique front](https://www.karma-group.ru/upload/iblock/eca/c05279296.webp) · [Centered elevated front](https://www.karma-group.ru/upload/iblock/8f3/c05279328.webp) |
| Apollo 4200 Gen10 24 LFF (`cfg-r-0004`), audit evidence lead | The Serverworlds P07244-B21 originals are both 1600 × 1600 px. Background trimming leaves a maximum foreground width of about 1410 px front and 1407 px rear. Both are elevated views of an unpopulated CTO unit. The front does not resolve the rack-ear legends or show populated carriers. The Express original is an annotated 1080 × 1080 px front. B01-1213-A and B01-1213-B still require qualifying independent detail. [Serverworlds front](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/58605/110028/P07244-B21_Front__04083.1743533386.jpg?c=2) · [Serverworlds rear](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/58605/110029/P07244-B21_Back__79071.1743533386.jpg?c=2) · [Express front](https://expresscomputersystems.com/cdn/shop/files/hpe-apollo-4200-g10-lff-main_88cd0721-5d6f-4b37-a446-609d49fa005a.jpg?v=1691532659) |

### December 21 photo checks

| Configuration | Evidence and remaining blocker |
|---|---|
| DL385p Gen8 8 SFF (`cfg-p-0164`) | December 21 update. The TechHardwareDeals three matched files are 1600 × 1598 px each. The front is strongly oblique and shows a partly empty chassis. A second image faces the side, and the elevated rear has empty PSU positions. The actual chassis faces are narrower than the frame. The Server IT 653203-B21 front is 420 × 487 px. A matched pair of qualifying photos is still needed. [Oblique front](https://i.ebayimg.com/images/g/eyMAAeSwgfppU9Ie/s-l1600.webp) · [Side](https://i.ebayimg.com/images/g/cJgAAeSwu5RpU9Ie/s-l1600.webp) · [Rear](https://i.ebayimg.com/images/g/cBQAAeSwPq9pU9Ie/s-l1600.webp) · [Server IT front](https://www.server-it.ru/69530-large_default/server-hp-proliant-dl385p-gen8-653203-b21.jpg) |
| ML370 G6 (`cfg-p-0288`) | December 21 update. The BSI original is an 800 × 596 px composite. The horizontal image shows a populated rack front, and the vertical image shows a tower front with the door closed. The composite supplies no rear and neither face meets the width gate. Use the tower view in HPE QuickSpecs p. 2 to keep tower and rack variants separate when selecting the photo pair. [BSI original](https://www.bsi.uk.com/media/catalog/product/m/l/ml370-g6_2_1.png) · [HPE QuickSpecs, tower view](https://www.hpe.com/psnow/doc/c04282679.pdf#page=2) |

The HPE Apollo 4200 Gen10 QuickSpecs p. 43 corroborates the vertical numbering order, 1 to 12 and 13 to 24, for the two LFF banks. The diagram leaves the physical pull-tab wording and carrier lens geometry unresolved. B01-1213-A and B01-1213-B still require independent verification. [HPE QuickSpecs](https://www.hpe.com/psnow/downloadDoc/HPE%20Apollo%204200%20Gen10%20Server%20QuickSpecs-a00056091enw.pdf?contentDisposition=attachment&form=false&hf=regular&id=a00056091enw.pdf&isFutureVersion=true&isLinearized=false&preview=false&ver=14#page=43)

### December 22 photo checks

| Configuration | Evidence and remaining blocker |
|---|---|
| DL385p Gen8 8 SFF (`cfg-p-0164`) | Servak's original is 1280 × 720 px and shows an elevated, oblique front with all eight carriers. The ManualsLib 560 × 560 px view shows the same eight-bay layout from a more centered angle. Both are below the native face-width minimum. A qualifying front and a verified matching rear showing both supplies and riser banks are still needed. [Servak front](https://servak.com.ua/image/magictoolbox_cache/419267ecd07e32b6189774b5cc1353bf/1/3/1371_product/original/3520760384/HP_ProLiant_DL385p_G8_8_SFF_Servak_2.jpg) · [ManualsLib front](https://static-data2.manualslib.com/product-images/4a3/690460/hp-proliant-dl385p-gen8-server.jpg) |
| DL560 G1 (`cfg-p-0168`) | Aqua-Light's 600 × 600 px rear photo is elevated and shows the early rear I/O and two supply positions. The two adjacent gallery URLs returned placeholder images. Keep the prior matched SCSI archive pair for layout and seek higher-resolution photos of both faces. [Aqua-Light rear](https://item-shopping.c.yimg.jp/i/n/aqua-light_12494-1_1) |
| SL165z G7 in z6000 (`cfg-p-0344`) | iThome documents two full-width SL165z G7 nodes in one z6000 chassis, with shared 1200 W supplies and internally mounted drives. Its 960 × 420 px oblique front shows both I/O panels. Its 600 × 420 px rear close-up shows the dual supply arrangement, with one pulled out, but omits the full rear. Use the two-node chassis as the reference configuration. Both full faces still need qualifying photos. [Two-node front](https://www.ithome.com.tw/sites/default/files/483-%E5%B0%81%E9%9D%A2%E6%95%85%E4%BA%8B-%E7%B6%B2%E9%A0%815-960.png) · [Rear PSU area](https://www.ithome.com.tw/sites/default/files/images/483-%E5%B0%81%E9%9D%A2%E6%95%85%E4%BA%8B-%E7%B6%B2%E9%A0%815-P32-600-5%281%29.png) · [iThome review](https://www.ithome.com.tw/review/92903) |
| DL585 G7 (`cfg-p-0187`) | Alphr's original 945 × 709 px oblique front shows the drawer and upper bay layout. Its separate original of the same dimensions shows the opened chassis from above rather than the installed rear. A qualifying front and rear with installed power supplies are still needed. [Alphr front](https://www.alphr.com/wp-content/uploads/2014/11/it_photo_157825.jpg) · [Opened chassis](https://www.alphr.com/wp-content/uploads/2014/11/it_photo_157834.jpg) |
| BL620c G7 (`cfg-p-0037`) | The 1WorldSync 640 × 480 px vertical front shows two carriers and the release lever. The ITInStock 1600 × 1254 px shell photo and 1600 × 1226 px loose-board photo are oblique. Neither shows the assembled midplane-facing elevation. The HPE user guide identifies the front bays and controls. Both assembled faces still need qualifying photos. [Vertical front](https://cdn.cs.1worldsync.com/e1/f1/e1f1f86c-90ef-41dd-8e86-dae527493bd0.jpg) · [Empty chassis](https://files.ekmcdn.com/itinstock/images/hp-proliant-bl620c-g7-blade-server-chassis-hdd-backplane-only-%283%29-40921-p.jpg?v=0e1c1353-59d1-4aa2-9e09-e6876ca6051d) · [Loose board](https://files.ekmcdn.com/itinstock/images/hp-proliant-bl620c-g7-blade-server-motherboard-system-board-610096-001-%284%29-69655-p.jpg?v=0e1c1353-59d1-4aa2-9e09-e6876ca6051d) · [HPE user guide p. 7](https://content.etilize.com/User-Manual/1022987703.pdf#page=7) |
| Moonshot m350 (`cfg-p-0305`) | HP's CERN-hosted slide has a 437 × 637 px embedded photo showing the vertical cartridge at a front/side angle. It confirms the m350 identification and visible front handle but leaves the midplane-facing interface out of view. Both cartridge faces still need qualifying references. [HP slide p. 22](https://indico.cern.ch/event/369153/contributions/1788399/attachments/734529/1007735/GridPP.pdf#page=22) |
| XL260a Gen9 (`cfg-p-0370`) | The 985 × 595 px reseller montage shows the detached 868123-001 board in component close-ups and packaging photos. It gives connector leads but cannot establish the installed position or orientation on the node. Both full node faces, including the assembled midplane-facing end, still need qualifying photos. [Detached board montage](https://cdn11.bigcommerce.com/s-z0ad2ueor1/images/stencil/original/products/19034/23499/868123-001__91815.1710788382.jpg?c=1) |
| Apollo sx40 (`cfg-r-0008`) | APLTech's annotated front and rear files are 680 × 213 px and 605 × 239 px. They show both SFF drives at left on the front and two PSU positions at left on the rear. Service guide P05957-002 confirms two SFF bays, two 2000 W supplies and two half-height plus two full-height PCIe positions. Both full chassis faces still need qualifying photos. [Annotated front](https://static.apltech.kz/uploads/product-manuals/3796/2398359.jpg) · [Annotated rear](https://static.apltech.kz/uploads/product-manuals/3796/2398358.jpg) · [Service guide front](https://www.manualslib.com/manual/1585395/Hpe-Apollo-Sx40.html?page=10) · [Service guide rear](https://www.manualslib.com/manual/1585395/Hpe-Apollo-Sx40.html?page=12) |
| Apollo 4200 Gen10 24 LFF (`cfg-r-0004`), independent evidence lead | The size-suffixed Express URL delivers a 1080 × 1080 annotated front and leaves the rack-ear pull legend and carrier indicator too small. The ServersStorages 800 × 800 photo shows an SFF front. B01-1213-A and B01-1213-B remain pending independent verification. [Express 24 LFF front](https://expresscomputersystems.com/cdn/shop/files/hpe-apollo-4200-g10-lff-main_88cd0721-5d6f-4b37-a446-609d49fa005a_2000x.jpg?v=1691532659) · [ServersStorages SFF front](https://www.serversstorages.com/photo/pl152094565-p07244_b21_hpe_storage_server_apollo_4200_gen10_24lff_cto_svr.jpg) |

### December 25 photo checks

Batch 01 remains IN_PROGRESS with eight of 19 front/rear pairs. Neither candidate below clears the native face-width gate. The Apollo 4200 front corrections still await independent verification.

| Configuration | Inspected sources | Evidence gap |
|---|---|---|
| DL385p Gen8 8 SFF (`cfg-p-0164`) | [Pios front](https://www.piospartslap.de/media/image/product/15706/lg/hp-proliant-dl385p-g8-2x-amd-6238-os-260-ghz-12-core-32gb-ram-hdd-8bay~4.jpg) · [Pios rear](https://www.piospartslap.de/media/image/product/15706/lg/hp-proliant-dl385p-g8-2x-amd-6238-os-260-ghz-12-core-32gb-ram-hdd-8bay~5.jpg) · [AA2Z front](https://www.aa2zsupply.ca/v/vspfiles/photos/47776-2.jpg) | Piospartslap listing 15706 provides matched, elevated front and rear images at 2000 × 2000 px per file. The chassis silhouette spans about 1184 px on the front and 1183 px on the rear, so both actual faces are below the 1600 px gate. The front has empty bays and the rear shows two installed supplies. AA2Z Supply’s 653203-B21 product photo shows eight installed carriers in a 500 × 181 px frame. A qualifying populated front and matching rear remain missing. |
| ML350 G4p rack CTO (`cfg-p-0273`) | [ServerWorlds front](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/43672/54647/ML350_G4p_Rack_Front__25299.1544206937.jpg?c=2) · [ServerWorlds rear](https://cdn11.bigcommerce.com/s-b18w/images/stencil/original/products/43672/54650/ML350_G4p_Rack_Back__39043.1544206942.jpg?c=2) | ServerWorlds lists the matched front and rear as rack CTO 382188-405. Both original files are 1280 × 1280 px including background and a watermark. The elevated front shows six occupied SCSI positions. The rear view shows the fan and slot bank. Both are useful for layout, with face widths below 1600 px. The matched rack variant still needs qualifying front and rear photos and rear supply detail. |

### December 26 photo checks

Batch 01 remains IN_PROGRESS at eight of 19 pairs. The new sources provide layout evidence.

| Configuration | Inspected sources | Evidence gap |
|---|---|---|
| DL385p Gen8 8 SFF (`cfg-p-0164`) | [ITinStock front](https://cdn.shopify.com/s/files/1/0998/1660/3987/files/product_7718_img0_a23f4b1442b2.png?v=1798247305) | ITinStock's original 400 × 138 px image shows the eight-SFF front from above with bay fillers. The listing specifies dual hot-plug power supplies but provides no rear photograph. Both exact-variant chassis faces still need qualifying photos. |
| Apollo 4200 Gen10 24 LFF (`cfg-r-0004`), independent evidence lead | [Front row](https://docs.qumulo.com/hardware-guide/hpe/hpe-apollo-4200-gen10/images/hpe-gen10-drives-front.png), 1759 × 316 px; [second row](https://docs.qumulo.com/hardware-guide/hpe/hpe-apollo-4200-gen10/images/hpe-gen10-drives-front2.png), 1600 × 317 px; [rear](https://docs.qumulo.com/hardware-guide/hpe/hpe-apollo-4200-gen10/images/hpe-gen10-drives-rear.png), 1602 × 321 px | The annotated front illustrations corroborate the column-wise numbering of both LFF cages. They lack photographic rack-ear and carrier indicator detail. The rear illustration shows a different six-SFF configuration. B01-1213-A and B01-1213-B still require independent verification. |
