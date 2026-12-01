# Catalogue stock evidence 1.1.0

The catalogue intake service can now distinguish the newest verified supplier stock report from older or conflicting observations. A price-only file, a partial report, or a quantity inferred from a reference list cannot advance that decision.

The report fingerprint remains stable as newer reports arrive. This keeps earlier evidence traceable while allowing intake to refresh its decision before processing another page. The update does not change prices, inventory accounting, or the storefront.
