# Performance Optimization and Bug Hunting

The original client read one cent as ten. A separate change cut the memory that the client allocates to read each app.
Each study links to the code, the tests and the changes that explain the result.

The date is the start of the run. The wiki repository keeps its studies under `performance-optimization-and-bug-hunting/<date>/`.

## Run report

| Source | Result | Page |
| --- | --- | --- |
| All runs | Findings, changes, measurements and open questions for SteamWebApiLib. | [[Performance-Optimization-and-Bug-Hunting-Run-Report]] |

## 2026-12-22

| Source | Result | Page |
| --- | --- | --- |
| 2.0.0 and 2.1.0 | Reviews and featured items take about half the time. The catalog needs 5 requests instead of 21. The first catalog load needs more memory. | [[Performance-Responses-and-Catalog-Pages]] |

## 2026-12-15

| Source | Result | Page |
| --- | --- | --- |
| App details and catalog pages | The app lookup allocated 12,618 bytes per call. A separate experiment compared two readers for a catalog page. | [[Performance-JSON-Readers]] |
| Prices and discounts | The client distinguishes zero from an absent final amount and reads integer cents in each tested culture. | [[Bug-Hunting-Store-Prices]] |
| Catalog requests and retries | A retry stays on the failed page. A failed catalog load returns no partial list. Each test owns its client. | [[Bug-Hunting-Catalog-and-Retries]] |
