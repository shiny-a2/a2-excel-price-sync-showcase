# Public Update Notes

## 2026-11-28 — Evidence for supplier availability

- Released the guard for one verified sold-out listing. WooCommerce and public storefront availability agreed after deployment, with price and sale history preserved. Other source cohorts remain pending a verified natural run.
- Prepared a scoped release that requires fresh, authorized evidence before treating supplier availability as sellable. Older signals remain visible for investigation, and the physical stock ledger stays separate from supplier availability.
- Passed 34 isolated WordPress and WooCommerce integration checks for sale, cancellation, reservation, price-only imports, stale and duplicate inputs, and rollback. Production deployment is pending compatibility checks for the existing import integrations and independent review.

## 2026-11-25 — Branch stock recovery after cancelled orders

- A cancelled order can return its sold physical unit to the same branch even when company availability kept the product purchasable after the sale.
- Recovery requires a matching order allocation and stock event. A newer branch inventory snapshot or changed allocation pauses the update for review.
- A queued recovery action and repeat-safe event prevent an interrupted restoration from adding the unit twice. Focused stock and existing import checks passed.

## 2026-11-24 — Daily supplier availability and regular prices

A daily catalogue import checks pagination, currency, availability and the supplier’s two reference fields before matching a watch to the shop. It records supplier availability separately from physical stock. A conflict with an active promotion or a later manual price edit goes to review. Available models with a confirmed reference can enter the existing catalogue intake.

WooCommerce integration tests covered a repeated import, an active promotion, physical stock, loss of supplier availability and a new model. The first catalogue comparison also identified legacy shop references that could otherwise create duplicate watches.


## 2026-11-18 — Branch quantities and verified reference recovery

- A stock file with a numeric quantity column now requires the corresponding import mode. This prevents multi-unit rows from being interpreted as single units.
- When a title lookup misses a formatted model code, the importer may use one exact reference attribute within the selected brand if the complete model is also visible in the title. Conflicting titles and ambiguous attributes remain in the review report.
- Recovered matches carry a distinct report marker. Focused quantity, reference, paired-product and price checks passed; read-only checks confirmed the installed behavior. No fresh branch file was applied as part of this release.

## 2026-10-25 — Brand-family import matching

- Corrected a mismatch between supplier parent-brand labels and catalog subbrand labels so valid products are no longer reported as missing.
- Kept the destructive out-of-list inventory sweep on its existing exact-brand boundary while expanding normal row matching and read-only reports.
- Added regression checks for parent and subbrand matching and for unrelated brands staying outside the import scope.

## 2026-10-21 — Safer background import recovery

- Added bounded recovery for interrupted price and stock imports from their last saved batch checkpoint.
- Prevented a retry from scheduling alongside an existing continuation for the same import.
- Reduced batch size and added a bounded runner for the existing scheduler queue. Both affected production imports completed with reports and sampled price and inventory checks.

## 2026-10-11 — Independent price and stock modes

- Kept family-reference pricing independent from inventory changes.
- Restricted paired availability checks to explicit stock operations.
- Removed a storefront-wide availability override so price-only imports preserve existing stock states.

## 2026-10-11 — Paired product reconciliation

- Improved recognition of two-item sets across supported catalogue title formats.
- Made paired prices depend on both source prices, with no estimated price from one member.
- Based paired availability on the smaller member quantity and kept partial imports from clearing stock unless explicitly requested.
- Added a catalogue member check for explicitly requested inventory imports.
- Strengthened regression coverage for partial files, numeric stock, family references, and brand isolation.


## 2026-10-11 — Strict brand scope

- Restricted brand-level reports and out-of-list inventory actions to exact terms in dedicated brand taxonomies.
- Removed fuzzy matches across unrelated product attributes and prevented category descendants from entering another brand's run.
- Added regression coverage for dedicated brand precedence, bilingual legacy fallbacks, and compound-label false positives.
- Preserved operational privacy: no live product identifiers, supplier prices, report files, or catalog data are included here.

## 2026-06-08 — Phase 3

- Added three sanitized PHP snippets for reference normalization, import-row validation, and dry-run report building.
- Updated the sample documentation to clarify that snippets are simplified review samples, not production source code.
- Kept all examples fictional and excluded production identifiers, supplier files, endpoint details, and commercial rules.

## 2026-06-08 — Phase 2

- Expanded the showcase README with business context, architecture overview, engineering decisions, and reviewer path.
- Added architecture notes for the upload, matching, reporting, job-state, and guarded-download workflow.
- Tightened privacy rules for supplier data, operational files, implementation details, and future samples.
- Kept production source code, real spreadsheet data, and commercial logic private.

## 2026-06-08

- Created the Phase 1 public showcase skeleton.
- Added privacy boundary, reviewer path, tech stack, and sample-code placeholder.
- Kept production sheets, price data, and source code private.

### Spreadsheet encoding compatibility · November 24, 2026

Persian CSV uploads now work on PHP installations without iconv stream filters. The reader preserves characters split across chunks and recognizes Windows-1256 text after long ASCII headers. The release passed 56 CSV checks and a read-only replay of a supplier export.

## 2026-11-29 — Online order allocation

Inventory allocation can limit a new online order to eligible fulfilment sources. Where two branches hold the same model, a web order can use the eligible branch while the other branch retains its stock for physical sales. Cancellation continues to use the original allocation receipt.
