# US GLP-1 Price Index (Peptide Clinic Finder)

Dated prices for US online GLP-1 and related programs, read from each provider's own public pricing page by [Peptide Clinic Finder](https://peptideclinicfinder.com/guides/glp-1-price-index).

- **Snapshot date:** November 28, 2026
- **Coverage:** 216 prices from 38 providers
- **Read dates in this snapshot:** 2026-11-19 to 2026-11-28
- **Archive start:** October 6, 2026 (daily reads since then)
- **Live version, method and latest files:** https://peptideclinicfinder.com/guides/glp-1-price-index

## Files

| File | What it holds |
|---|---|
| `us-glp1-price-index.csv` | One row per provider and product: the latest price as the provider's page printed it, the unit and plan term, whether it is a sale or new-customer price (with the page's own label), the date it was read, the date first recorded, and the source URL |
| `us-glp1-price-moves.csv` | Price moves since mid October 2026, with the earlier and latest price, both read dates, and whether the comparison is like for like (same product, same plan, same billing) |

## How the data is collected

Each price is read from the provider's own public page and stored with the page's wording, the source URL and the read date. Sale and new-customer prices are labeled as such and are never recorded as standard prices. Nothing is estimated or carried forward: if a page cannot be read, no price is recorded for that day. The full method is on the live page above.

## Things to know before using it

- Prices change often. Use the `checked_on` date with every figure.
- A monthly figure may belong to a prepaid plan. See `plan_term` and `billed_total_usd`.
- Compounded semaglutide and tirzepatide are not FDA approved.
- This is price data only. It is not medical advice and it does not rank or recommend any provider.
- Peptide Clinic Finder earns affiliate commission from some of the providers it tracks. That plays no part in which prices are read or how they are recorded.

## License and citation

CC BY 4.0. Free to use, share and adapt with credit.

Suggested citation: Peptide Clinic Finder, US GLP-1 Price Index, snapshot of November 28, 2026, https://peptideclinicfinder.com/guides/glp-1-price-index

## Contact

Corrections and questions: hello@peptideclinicfinder.com
