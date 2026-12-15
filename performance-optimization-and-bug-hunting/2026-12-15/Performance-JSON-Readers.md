# Reading one app without building a second JSON tree

The caller asked for a single app. The original client built a tree for the whole response and then converted the result again.
The new reader selects the requested ID. On a local response the client allocated 12,618 bytes per call instead of 34,756.

- [Source](#source) identifies the two comparisons.
- [Point table](#point-table) explains the correctness conditions.
- [App details](#app-details) gives the measured batches and the controls.
- [Catalog pages](#catalog-pages) compares two designs for the replacement endpoint.
- [Limits](#limits) separates client costs from network performance.

## Source

The December 15, 2026 app trial started at [f869afcf](https://github.com/Vasar007/SteamWebApiLib/commit/f869afcf15d61d86967e8cb9b7050df5feb3a056) and used the library from tree `f7e53aa1`.
[PR 15](https://github.com/Vasar007/SteamWebApiLib/pull/15) contains the same library changes. The [client](https://github.com/Vasar007/SteamWebApiLib/blob/159143c760a293f25c9d52198a6b2717d565d0d9/SteamWebApiLib/SteamApiClient.cs) reads the selected object with a JSON reader.
The [catalog reader](https://github.com/Vasar007/SteamWebApiLib/blob/159143c760a293f25c9d52198a6b2717d565d0d9/SteamWebApiLib/CatalogPageReader.cs) handles a different response format and keeps the entries in page order.

## Point table

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Convert every app in the response | Remove | An unrelated entry can contain fields that do not fit the requested app. |
| Accept the first successful object | Reject | The response key and the app ID must identify the requested app. |
| Read each catalog page into a second full string and token tree | Remove | A reader can inspect IDs, names and the cursor as it reads each page. |
| Count a shorter run with missing apps as a speedup | Reject | The result must preserve the count, IDs, names and order. |

## App details

The handler returned the same local response on every call to `GetSteamAppAsync`.
Each measured batch had 20,000 successful calls, exactly 20,000 requests and a checksum of 29,340,000.
Each result contributed the ID (42) and the price in cents (1,425). The probe also compared the request URL and the returned fields.

| Median per batch | Original | New client |
| --- | ---: | ---: |
| Elapsed time | 670.30 ms | 317.33 ms |
| Process CPU time | 671.88 ms | 312.50 ms |
| Managed allocation | 695,119,368 B | 252,353,592 B |
| Generation 0 collections | 41 | 15 |
| Generation 1 collections | 1 | 0 |
| Generation 2 collections | 0 | 0 |

Release builds used SDK 11.0.100, .NET 11.0.0 and `DOTNET_TieredCompilation=0`.
Separate processes ran in the order original, change, change, original. The experiment repeated that sequence twice in total.
Each process warmed up with 10,000 calls and measured seven batches. All 28 batches per version met the result conditions.
The original batches took 638.51 to 721.22 ms. The new batches took 293.97 to 366.93 ms.

## Catalog pages

The old release called a retired endpoint. The comparison therefore starts with the first working replacement at `3c42ab6`.
One implementation built a token tree. The other read the stream. Both received the same bytes from an in-memory handler on .NET 10.0.16.
A public list supplied 206,930 game names and IDs across 21 local pages. The ID sum was 602,547,997,708.

| Per catalog | First replacement | Reader in tree `f7e53aa1` |
| --- | ---: | ---: |
| Elapsed time | 1,161.55 ms | 243.21 ms |
| Process CPU time | 1,164.06 ms | 242.19 ms |
| Managed allocation | 491,742,136 B | 109,359,948 B |
| Generation 2 collections | 8 | 1 |

## Limits

The app trial also changed dependencies. It cannot attribute all the savings to the reader.
The catalog trial compares two development builds. The page size came from the experiment.
The client still buffers a response and stores the final list. Neither experiment measures a live download, process memory at idle or a later .NET 10 release.
See the [run report](https://github.com/Vasar007/SteamWebApiLib/wiki/Performance-Optimization-and-Bug-Hunting-Run-Report#run-of-2026-12-15) for the related tests.
