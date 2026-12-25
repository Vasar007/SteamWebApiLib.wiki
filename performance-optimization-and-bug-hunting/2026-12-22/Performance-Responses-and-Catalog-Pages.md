# Half the time for lists, more memory for the first catalog

Version 2.0.0 turned news, reviews and featured items into a JSON tree before it filled the models.
The new reader fills the models directly. A page of 100 reviews took 326 µs instead of 695 µs, and featured categories took 155 µs instead of 319 µs.
Two costs came with it: the first catalog load needs more memory for a short time, and a package takes slightly more time and memory.

- [Source](#source) names the revisions and the method.
- [One call](#one-call) gives the time and the memory for each call.
- [Catalog pages](#catalog-pages) separates the two catalog changes.
- [First catalog load](#first-catalog-load) shows the gain with a network delay and the cost in memory.
- [Compressed responses](#compressed-responses) compares the sizes.
- [Limits](#limits) lists what the numbers do not show.

## Source

"Before" is the library at [53d074e](https://github.com/Vasar007/SteamWebApiLib/commit/53d074e8b093c8fbd2b53f36412786799f1af2cf). Its code is the same as in [2.0.0](https://github.com/Vasar007/SteamWebApiLib/releases/tag/v2.0.0).
"After" is a development revision of 2.1.0, measured on December 23, 2026. Version 2.1.0 has a few more model fields than this revision. Examples are the hardware of a reviewer and the video streams.

| Change | Pull request |
| --- | --- |
| Fill the models directly | [PR 92](https://github.com/Vasar007/SteamWebApiLib/pull/92) |
| Ask for up to 50,000 apps in one request | [PR 84](https://github.com/Vasar007/SteamWebApiLib/pull/84) |
| Share the field names between apps | [PR 100](https://github.com/Vasar007/SteamWebApiLib/pull/100) |
| Accept compressed responses | [PR 103](https://github.com/Vasar007/SteamWebApiLib/pull/103) |

An in-memory handler returned the same data to both versions. It held public responses saved on December 22, 2026, generated reviews and a generated catalog of 206,930 apps.
It also answered the old review address of 2.0.0, which Steam retired.
Both versions returned the same public values. No network time is in the results, except for a fixed delay where the text says so.

Each pair ran both versions in two fresh processes, one after the other. Each version ran first in half of the pairs.
A pair counts only if other programs used fewer than four processor cores in both runs and the two loads differed by less than 1.5 cores.
The tables show the median of the processes. The change is the geometric mean over the pairs. The 95 % interval comes from a bootstrap, which repeats the calculation with random samples of the pairs.
The computer had an AMD Zen 3 processor, Windows 11, SDK 10.0.405 and .NET 10.0.16.

## One call

Each row has 12 pairs. The process was warm, so the first call is not in the result.

| Call | Time before | Time after | Change (95 % interval) |
| --- | ---: | ---: | --- |
| 100 reviews | 694.6 µs | 325.6 µs | -53.3 % (-55.0 to -51.7) |
| Featured categories | 319.3 µs | 154.9 µs | -51.4 % (-52.0 to -50.8) |
| Featured apps | 151.2 µs | 78.5 µs | -48.1 % (-49.1 to -47.2) |
| 20 reviews | 132.4 µs | 79.6 µs | -40.9 % (-42.8 to -39.1) |
| News, 20 items | 119.0 µs | 77.0 µs | -35.3 % (-37.4 to -32.8) |
| Catalog, 206,930 apps | 174.8 ms | 152.2 ms | -13.9 % (-17.5 to -10.0) |
| App details | 70.6 µs | 67.8 µs | -4.6 % (-7.2 to -2.2) |
| Package details | 4.9 µs | 5.3 µs | +9.4 % (+6.5 to +12.1) |

| Call | Allocated before | Allocated after | Change |
| --- | ---: | ---: | ---: |
| 100 reviews | 1,268,242 B | 344,889 B | -72.8 % |
| Featured categories | 627,518 B | 198,290 B | -68.4 % |
| Featured apps | 318,789 B | 109,085 B | -65.8 % |
| 20 reviews | 274,155 B | 91,991 B | -66.4 % |
| News, 20 items | 450,895 B | 320,006 B | -29.0 % |
| Catalog, 206,930 apps | 118,432,778 B | 92,367,525 B | -22.0 % |
| App details | 147,539 B | 128,330 B | -13.0 % |
| Package details | 10,400 B | 13,728 B | +32.0 % |

App and package details had a direct reader before. This explains the small change there.
The package is the one call that got slower, by about half a microsecond and 3.3 KB.

The rule about other programs excluded 66 attempts. The excluded pairs that finished show the same direction for seven of the eight calls.
The three excluded catalog pairs went from -16.1 % to +28.7 %. The gain of the catalog in a warm process is therefore the least certain one.

A second measurement with six pairs for each call covered the reader change alone. It gave -55 % for 100 reviews and -50 % for featured categories.
App and package details showed no clear change in time there. [PR 92](https://github.com/Vasar007/SteamWebApiLib/pull/92) has the table.

## Catalog pages

Ten pairs measured each change alone, in a warm process and without a delay.

| Change | Requests | Time | Allocated memory |
| --- | ---: | --- | ---: |
| Larger pages | 21 to 5 | Not clear: +2.1 % (-10.6 to +14.1) | -0.2 % |
| Shared field names, with 5 requests | 5 | -19.4 % (-25.8 to -13.6) | -35.0 % |

Larger pages save no work in the client. They save waiting time, because the requests run one after another.

## First catalog load

Ten rounds loaded the catalog in a fresh process for each version. The table shows the median and the range.

| Delay for each request | Before | After | Change |
| --- | --- | --- | --- |
| 50 ms | 1,504 ms (1,495 to 1,556) | 794 ms (743 to 841) | -47.4 %, faster in 10 of 10 rounds |
| None | 414 ms (399 to 479) | 473 ms (463 to 479) | +13.1 %, slower in 9 of 10 rounds |

Without a delay, the larger pages alone are as slow: 484 ms (478 to 490).
By calculation, a delay of about 4 ms for each request makes both versions equal. No test measured this point.

The memory columns come from the same runs without a delay. The managed heap is the memory for .NET objects.

| Memory | Before | After |
| --- | ---: | ---: |
| Highest growth of the managed heap during the first load | 41.8 MiB (38.6 to 50.2) | 71.3 MiB (70.4 to 73.7) |
| Peak memory of the process | 199 MiB | 218 MiB |
| Growth of the heap after a collection | 24.5 MiB | 24.5 MiB |

The new version had the higher heap growth and the higher process peak in all 10 rounds. The memory that stays in use is the same.
The client now copies each response body once, so that a custom handler can read it too. An earlier revision without this copy grew by 50.6 MiB, so the copy is a likely cause of much of the growth.
[Issue 82](https://github.com/Vasar007/SteamWebApiLib/issues/82) tracks a way to avoid it.

The heap samples came once for each millisecond. They include objects that were already free, and they can miss the true peak.

## Compressed responses

The default client of 2.1.0 accepts compressed responses. These are the sizes of saved Steam responses from December 22, 2026.

| Response | Plain | Compressed |
| --- | ---: | ---: |
| Featured categories | 48,069 B | 8,229 B |
| News, 20 items | 37,175 B | 5,690 B |
| Featured apps | 24,183 B | 3,636 B |
| App details | 23,166 B | 5,088 B |
| Package details | 482 B | 320 B |

It takes 2.6 to 26 µs to unpack one of these bodies. The tables above do not contain this time, because the test handler sends plain bodies.

## Limits

These results describe the client on one Windows computer. They do not show the response time of Steam, a live download, the catalog service with a real key, Linux or ARM.
A call over a network takes much longer than these times. The gain matters most for programs that read many responses.

The repository has [benchmarks](https://github.com/Vasar007/SteamWebApiLib/blob/master/SteamWebApiLib.Benchmarks/ClientBenchmarks.cs) with generated responses to repeat such a comparison. Their numbers differ from this page, because their responses differ.
The [run report](https://github.com/Vasar007/SteamWebApiLib/wiki/Performance-Optimization-and-Bug-Hunting-Run-Report#run-of-2026-12-22) lists the other changes of this run.
