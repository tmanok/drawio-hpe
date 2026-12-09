# Stencil production workflow

## Research
Use the supplied ProLiant and related-compute CSVs as candidate inventories, not verified model lists. Preserve original rows, normalize aliases and generation, and identify variants by drive layout, chassis, NIC, riser and PSU options. Find the largest available straight-on photographs of both faces and model-specific manufacturer documentation; inspect the actual images. Verify that the photos describe compatible configurations. Record direct links, exact revision where known, and uncertainties. If a face is unavailable, mark blocked rather than inventing it.

## Draw
Every completed configuration needs independent front and rear SVGs of identical scale, with no embedded raster imagery or external assets. Use stable names `<model>-<generation>-<configuration>-front.svg` and `...-rear.svg`. Rack convention: 1200 units wide, 109.09 units per U. For towers, blades and edge platforms use verified proportions rather than arbitrary rack scale. Match the actual position and orientation of bays, latches, controls, labels, ventilation, networking, management and power. Distinguish blade midplane connectors from chassis external ports. Do not substitute a generic chassis for model-specific evidence.

## Export and validate
Generate individual XML libraries and append the two shapes to the combined library from the exact SVG source; use fixed aspect and explicit normalized cable anchors on actual connectors, not LEDs, disks or empty slots. Parse all XML, compare embedded SVG byte-for-byte with the source, check dimensions, unique titles, anchors, links, and complete pairs. Render both SVGs and compare against the photos; inspect overlap, clipping, counts and positions. Test live draw.io import when possible and record unavailable checks. Never label unreviewed output approved. Maintain one reference-table row per configuration with both photos and SVGs, documentation, anchor counts and QA status. Update the README and catalogue together.

## Review gate
This pilot is a single configuration. Do not schedule or start batches before maintainer approval. After approval, establish a reproducible mixed queue of 9–19 unique configurations per batch, one atomic commit per batch, stopping after each for review. Preserve accepted drawings; record corrections and blocked items. Distinguish catalogue candidates from drawn and approved configurations. No release or upstream PR without approval.
