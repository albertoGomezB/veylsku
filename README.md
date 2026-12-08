# Veylsku catalog release example

A small catalog change can hide a whole brand disappearing. These synthetic CSV files make that case reproducible with the free [Veylsku browser review](https://veylsku.delightfulflamingo5.chatgpt.site/?utm_source=directory#workspace).

## Try the example without downloads

Open the [free browser demo](https://veylsku.delightfulflamingo5.chatgpt.site/?utm_source=directory) and click **Try this example**. It runs the synthetic comparison without an account, installation or files from your own catalog. Keep the 5% removal and 20% price thresholds to match the findings below.

For a one-off comparison, the free browser review may be enough. The paid toolkit is intended for teams that need repeated local/CI runs and complete report files.

## Reproduce from the files

1. Download `baseline.csv`, `candidate.csv` and `profile.json` from this repository.
2. Open the free browser review. Select the baseline and candidate files.
3. Use a 5% removal threshold and a 20% price threshold, or import `profile.json`.
4. Run the comparison. It should require review: all three original IDs of the Small brand have disappeared, even though total removals are only 3%.

| Check | Expected result |
| --- | --- |
| Baseline / candidate | 100 / 97 products |
| Removed / added | 3 / 0 products |
| Overall removal limit exceeded | No: 3% is below 5% |
| Complete baseline brand loss | Small: all 3 original IDs missing |
| Decision | Review required |

`expected.json` records the complete expected findings. Every row is synthetic; this repository contains no customer catalog, credentials or paid toolkit files. `SHA256SUMS` identifies the exact example files.

## What Veylsku checks

Compare a last good catalog export with a proposed release before a migration, transformation or handoff. The browser review processes files on your device. It checks matching IDs, removals, complete baseline brand losses, price shifts, currency changes and invalid candidate price or availability values.

Supported inputs: UTF-8 CSV or TSV, up to 2 MiB and 10,000 products per file. Required columns are `id` (or `sku`), `price` and `availability`. Complete-brand checks require `brand` in the baseline. This is a scoped comparison, without feed publishing, a Merchant Center connection, full feed validation or a Google approval guarantee. Veylsku is independent of Google.

## Automate an existing release process

The optional [Agency toolkit](https://veylsku.delightfulflamingo5.chatgpt.site/agency.html?utm_source=directory) adds a Node.js CLI, complete JSON/CSV/HTML reports, reusable policies, documented exceptions and a GitHub Actions example. It is a paid download at EUR 49 base price per store/project, one payment. Gumroad displays the final currency, tax and purchase terms at checkout. Node.js 20+ is required.

The paid toolkit and its project license are separate from this example. This repository does not include that software or promise future updates, custom integrations or a response-time commitment.

[Free review](https://veylsku.delightfulflamingo5.chatgpt.site/?utm_source=directory#workspace) · [Sample report](https://veylsku.delightfulflamingo5.chatgpt.site/sample-report.html) · [Self-service help](https://veylsku.delightfulflamingo5.chatgpt.site/help.html)
