# Catalogue: Structure and production queue

Maintainer: Triston Line. Original catalogue date: December 8, 2026. Bootstrap: December 9, 2026.

## Immutable sources

Preserved byte-for-byte including BOM, CRLF, all rows, columns, URLs and notes. Data-row ordinal excludes header.

| File | Drive source | Rows | Bytes | SHA-256 |
|---|---|---:|---:|---|
| [hp-hpe-proliant-servers.csv](hp-hpe-proliant-servers.csv) | [Drive](https://drive.google.com/file/d/1zqLLULtyfFmNdWinDjmCN6K5aC2r-OIX/view) | 383 | 139216 | `5046000344db259cbf1c789aa39e62b5daeee00ab53697a0ebb886cff12ff3b3` |
| [hpe-related-compute-and-chassis.csv](hpe-related-compute-and-chassis.csv) | [Drive](https://drive.google.com/file/d/1hX6LnuXVHXV6ZuGrJVlSyRAHiCxyif4J/view) | 42 | 18794 | `5ba2282b183afeefabe169f55e1008c1703f9bee0920c121e9d360fa463ec5de` |

## Working catalogue

[configurations.csv](configurations.csv) accounts for all 425 original records. Stable IDs cfg-p-NNNN or cfg-r-NNNN use source data-row ordinal, never recycle. Append distinct verified variants with stable suffixes and retain source provenance. Blank fields mean unknown, not zero or absent. Model and source generation labels are preserved; generation embedded in model may be extracted. Do not treat an inventory name as verified hardware or unique geometry. Separate material bay, chassis, form factor and rear variants only with evidence; no optional PCIe permutations. Document verified identical rear reuse.

423 provisional non-alias candidates: 402 assigned, 20 held, one accepted pilot. Two source-asserted aliases N40L and N54L map to N36L based on explicit source shared-chassis notes; physical equivalence is not independently verified. No exact duplicate model/generation rows found. Hold 19 DX rack/HCI candidates for chassis equivalence and generic Moonshot Server Cartridge for identification. Possible alias targets are hints, not verified mappings. Other aliases, variants and newer/historical model validity require research. Only the DL380p Gen8 8 SFF pair is accepted; other layouts remain undrawn. Blade, cartridge and chassis entries are in scope subject to evidence.

## Status definitions

relationship: CANONICAL_CANDIDATE (provisional distinct), SOURCE_ASSERTED_ALIAS (provisional mapping), UNRESOLVED (identity/geometry uncertain), CONFIRMED_ALIAS or CONFIRMED_DUPLICATE (evidence-based mapping), OUT_OF_SCOPE (documented exclusion).

verification_status: RESEARCH_REQUIRED (assigned candidate), RESEARCH_HOLD (unassigned unresolved), SOURCE_ASSERTED_ALIAS (source mapping), PILOT_MANUALLY_ACCEPTED (exact pilot), VERIFIED (model and configuration evidenced), BLOCKED (insufficient evidence).

drawing_status: PENDING (research/drawing required), COMPLETE (verified pair or accepted pilot), HOLD (unassigned), ALIAS_EXCLUDED (mapped candidate), BLOCKED (cannot complete safely), EXCLUDED (verified out of scope/duplicate). Preserve history, mark exclusions explicitly, reconcile queue membership without shifting unrelated assignments.

## Production checkpoints

Consume [batch queue](BATCHES.md), [ledger](review-state.json) and [review protocol](reviews/README.md), never regenerate them. Read [runbook](https://docs.google.com/document/d/1HN4GBzv3ZuT0Ck8Oc2kLjt2zngZciEyR4UBuNbVvT1k/edit) and all completed-batch requests and discrepancies. Correct before advancing. Research every pending candidate; do not invent hardware. Commit verified individual front/rear pairs, XML, combined entries, references and catalogue/ledger atomically as checkpoints. Keep IN_PROGRESS and exact completed IDs/fingerprints until all eligible pairs complete; resume remaining IDs next run. Document exclusions. Incomplete batches cannot undergo independent completed-batch review. No failed visual QA artwork. No unnecessary regeneration of accepted geometry. Original source bytes immutable.
