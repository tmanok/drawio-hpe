# Stencil production workflow

## Research
Use the supplied ProLiant and related-compute CSVs as candidate inventories, not verified model lists. Preserve original rows, normalize aliases and generation, and identify variants by drive layout, chassis, NIC, riser and PSU options. Find the largest available straight-on photographs of both faces and model-specific manufacturer documentation; inspect the actual images. Verify that the photos describe compatible configurations. Record direct links, exact revision where known, and uncertainties. If a face is unavailable, mark blocked rather than inventing it.

## Source quality and reusable components

Require at least 1600 native pixels across the actual chassis face; prefer 2400 or more. Upscaling does not qualify. Critical details require a sharp close-up at least 400 native pixels across the component, or a clearly legible manufacturer technical drawing. Record native dimensions where measurable, exact photo URLs, part numbers or document page references. A lower-resolution full-face photograph may be used only as a layout aid when all ambiguous details are independently resolved with adequate sources. Otherwise mark the drawing provisional or blocked.

Maintain reusable, independently documented component SVGs in components/. Reuse SID panels and SmartDrive carriers when matching hardware is verified. Gen6, Gen7 and Gen8 SID panels may share design elements, but verify the actual indicator arrangement and whether the panel is fixed or a pull-out. Do not assume every generation or chassis is identical.

## Full load-out

Populate every supported drive bay in the selected chassis variant with a complete drive carrier. Install every supported riser and power supply. Do not draw drive blanks, missing risers or PSU blanks unless specifically requested. PCIe slot covers remain acceptable where the expansion card is unspecified; do not invent optional network adapters or HBAs. Preserve distinct chassis variants rather than converting an 8 SFF configuration into a 16 SFF configuration. Respect actual model limitations and mutually exclusive options. Record the intended full configuration even when reference photos show incomplete hardware.

## Editorial style

Do not use em dashes or en dashes in prose, headings, table labels, shape titles or commit messages. Prefer colons, semicolons, commas or periods. In titles, capitalize the first word after a colon. Preserve literal manufacturer names and exact source URLs.

## Draw
Every completed configuration needs independent front and rear SVGs of identical scale, with no embedded raster imagery or external assets. Use stable names `<model>-<generation>-<configuration>-front.svg` and `...-rear.svg`. Rack convention: 1200 units wide, 109.09 units per U. For towers, blades and edge platforms use verified proportions rather than arbitrary rack scale. Match the actual position and orientation of bays, latches, controls, labels, ventilation, networking, management and power. Distinguish blade midplane connectors from chassis external ports. Do not substitute a generic chassis for model-specific evidence.

## Export and validate
Generate individual XML libraries and append the two shapes to the combined library from the exact SVG source; use fixed aspect and explicit normalized cable anchors on actual connectors, not LEDs, disks or empty slots. Parse all XML, compare embedded SVG byte-for-byte with the source, check dimensions, unique titles, anchors, links, and complete pairs. Render both SVGs and compare against the photos; inspect overlap, clipping, counts and positions. Test live draw.io import when possible and record unavailable checks. Never label unreviewed output approved. Maintain one reference-table row per configuration with both photos and SVGs, documentation, anchor counts and QA status. Update the README and catalogue together.

## Connector and carrier checks

Check SmartDrive release-button color and position against generation-specific component references. Draw DE-9 serial and DE-15 VGA connectors with a shared rounded D-sub shell profile at the same physical scale where appropriate, using the correct pin pattern, connector gender, color, mounting screws and orientation. Preserve connector distinctions rather than using a common generic port.

## Review gate
Consume the established [batch queue](catalogue/BATCHES.md) and [review ledger](catalogue/review-state.json). Read all completed-batch requests, counters and findings before work. Corrections precede new production; clean independent review or explicit manual acceptance gates advancement. Preserve accepted geometry and document blocked candidates. No release or upstream PR without approval.

## Regression prevention and orthographic components

Always patch the latest reviewed repository artwork in place. Do not regenerate an entire chassis to fix a component. Compare the unchanged SVG regions byte-for-byte where feasible, and render before/after at identical scale. Preserve accepted VGA orientation, SID indicator geometry, USB clearance, iLO RJ45 geometry and cable anchor coordinates unless explicitly correcting those elements. Use front-on detached component photographs where available. Remove perspective distortion from angled photographs; draw a true orthographic elevation. Gen8 SmartDrive: preserve handle shape, neutral unlit indicator segments, plain red square release button; no X, invented white bar, or invented drive capacity text. For the blue Common Slot 460W Platinum Plus PSU, use the rotated IEC inlet with horizontal blade faces, proper triangular pattern, separated LED and inlet, and a straight red release tab. Verify variant before reuse; do not infer unreadable auxiliary contacts. Compare component close-ups and whole elevations before publishing. Record any unavailable render/import tests explicitly.

## Checkpoints: Resume without rebuilding

See [catalogue documentation](catalogue/README.md) and [review protocol](catalogue/reviews/README.md). Proceed immediately beyond successful preflight. Commit complete verified individual pairs, XML, library, references, catalogue and ledger together as atomic checkpoints. Keep batch IN_PROGRESS until every eligible configuration is complete. Resume from exact committed IDs and fingerprints. No incomplete-batch independent review; never publish failed mandatory visual QA. Use expected parent SHA; verify remote commit; never force push. Do not regenerate the queue or accepted artwork.
