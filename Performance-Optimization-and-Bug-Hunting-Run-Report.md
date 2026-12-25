# Performance Optimization and Bug Hunting Run Report

The review reproduced price conversion errors, replaced the retired catalog call and measured the cost of reading JSON.
The [run of December 22](#run-of-2026-12-22) prepared version 2.1.0.
The [run of December 15](#run-of-2026-12-15) includes a second pass on test names, fixtures and the guide.
[[Performance-Optimization-and-Bug-Hunting]] lists the individual studies.

## Run of 2026-12-22

The run compared the library with the current Steam services and led to version 2.1.0.
It started from [53d074e](https://github.com/Vasar007/SteamWebApiLib/commit/53d074e8b093c8fbd2b53f36412786799f1af2cf), which has the same library code as 2.0.0.

| Finding | Result | Pull requests |
| --- | --- | --- |
| Steam retired the review address | The client uses the current review service. Each call returns one page and a cursor for the next one. A page without data is an error. | [PR 91](https://github.com/Vasar007/SteamWebApiLib/pull/91), [PR 99](https://github.com/Vasar007/SteamWebApiLib/pull/99) |
| Texts that look like dates changed their format | The client fills the models directly and keeps the texts. | [PR 92](https://github.com/Vasar007/SteamWebApiLib/pull/92) |
| One odd age or counter failed the whole response | The client reads `17+` as 17 and a count that is too large as zero. | [PR 97](https://github.com/Vasar007/SteamWebApiLib/pull/97) |
| A server error with a broken body was not repeated | The client looks at the status first. A blocked UI thread no longer stops the client from finishing a call. | [PR 98](https://github.com/Vasar007/SteamWebApiLib/pull/98) |
| Saving some models to JSON failed | Controller support and discount dates can be saved. | [PR 89](https://github.com/Vasar007/SteamWebApiLib/pull/89) |
| Large responses cost time and memory | See [the study](https://github.com/Vasar007/SteamWebApiLib/wiki/Performance-Responses-and-Catalog-Pages). | [PR 84](https://github.com/Vasar007/SteamWebApiLib/pull/84), [PR 92](https://github.com/Vasar007/SteamWebApiLib/pull/92), [PR 100](https://github.com/Vasar007/SteamWebApiLib/pull/100), [PR 103](https://github.com/Vasar007/SteamWebApiLib/pull/103) |

The [upgrade guide](https://github.com/Vasar007/SteamWebApiLib/blob/master/Docs/SteamWebApiLib%20-%20Upgrading.md#from-200-to-210) lists the results that are different for a caller.

On December 24, the new review call read all 179 reviews of one day from the live service without a key.
No request used a real key, so the larger catalog page is tested only with local responses.

Open questions: a [copy of each response body](https://github.com/Vasar007/SteamWebApiLib/issues/82) raises the memory of the first catalog load.
[Issue 48](https://github.com/Vasar007/SteamWebApiLib/issues/48) still asks how Steam marks a missing original price.

## Run of 2026-12-15

The original library came from [f869afcf](https://github.com/Vasar007/SteamWebApiLib/commit/f869afcf15d61d86967e8cb9b7050df5feb3a056). The first two pull requests reached [cb070538](https://github.com/Vasar007/SteamWebApiLib/commit/cb070538de155c1666f71c4f1d93057b785ac553).
The follow-up on tests and documentation reached [159143c7](https://github.com/Vasar007/SteamWebApiLib/commit/159143c760a293f25c9d52198a6b2717d565d0d9).
The results describe these revisions. A package on NuGet can contain different code.

### Sources

| Study | Question |
| --- | --- |
| [App details and catalog pages](https://github.com/Vasar007/SteamWebApiLib/wiki/Performance-JSON-Readers) | How much time and memory does the reader use on a fixed response? |
| [Prices and discounts](https://github.com/Vasar007/SteamWebApiLib/wiki/Bug-Hunting-Store-Prices) | Can the caller distinguish a free game, a full discount and an incomplete offer? |
| [Catalog requests and retries](https://github.com/Vasar007/SteamWebApiLib/wiki/Bug-Hunting-Catalog-and-Retries) | Which request repeats, and what reaches the caller after a failure? |

### Changes

[PR 14](https://github.com/Vasar007/SteamWebApiLib/pull/14) updated Newtonsoft.Json from 12.0.2 to 13.0.4 and Polly from 7.1.0 to 8.9.1.
The dependency audit found no known vulnerable package in the resulting project graph.
[PR 15](https://github.com/Vasar007/SteamWebApiLib/pull/15) repaired price handling, catalog access and response selection. It also added regression cases.

| Follow-up | Result | Pull requests |
| --- | --- | --- |
| Prices | Keep the culture and amount visible in the test. Restore the caller culture after each case. | [PR 21](https://github.com/Vasar007/SteamWebApiLib/pull/21), [PR 35](https://github.com/Vasar007/SteamWebApiLib/pull/35) |
| Client calls | Name the expected values and move transport setup into a disposable fixture. | [PR 23](https://github.com/Vasar007/SteamWebApiLib/pull/23), [PR 34](https://github.com/Vasar007/SteamWebApiLib/pull/34) |
| Catalog | Record every cursor and response in a separate fixture. | [PR 24](https://github.com/Vasar007/SteamWebApiLib/pull/24), [PR 36](https://github.com/Vasar007/SteamWebApiLib/pull/36) |
| Requests, responses and retries | Separate invalid inputs, response defaults, cancellation and ownership. | [PR 26](https://github.com/Vasar007/SteamWebApiLib/pull/26), [PR 37](https://github.com/Vasar007/SteamWebApiLib/pull/37), [PR 38](https://github.com/Vasar007/SteamWebApiLib/pull/38), [PR 39](https://github.com/Vasar007/SteamWebApiLib/pull/39) |
| Documentation | Distinguish the published package from a source build and explain the calls in the [guide](https://github.com/Vasar007/SteamWebApiLib/blob/159143c760a293f25c9d52198a6b2717d565d0d9/README.md). | [PR 22](https://github.com/Vasar007/SteamWebApiLib/pull/22) |

### Test results

Each of the eleven follow-up merges passed 130 offline cases in Debug and Release on both .NET 11 and .NET Core 2.2.8.
That gives 44 runs of the same suite. Four pull requests also passed both AppVeyor jobs before merge.
The other seven merged with optional jobs pending. AppVeyor canceled the pull request jobs before they started.

| Observation in the seven test classes | Before the relevant change | After |
| --- | ---: | ---: |
| Names that the runner cut short | 23 | 0 |
| Client constructions | 20 | 3 |
| Configuration initializers | 9 | 1 |
| Test HTTP handler constructions | 25 | 0 |

The remaining constructions test the constructors and default transport.
Each of 130 name filters selected one case on both runners. The final edits affected 73 cases, which ran separately again on each runner.
All 406 individual runs selected exactly one passing test.

### Limits and later builds

The historical test project targeted .NET Core 2.2. The audit says nothing about runtime support.
[PR 40](https://github.com/Vasar007/SteamWebApiLib/pull/40) moved the library to .NET 10. [PR 41](https://github.com/Vasar007/SteamWebApiLib/pull/41) added the transport and category changes.
The [2.0.0 release](https://github.com/Vasar007/SteamWebApiLib/releases/tag/v2.0.0) shipped these changes on December 17.
The [release workflow](https://github.com/Vasar007/SteamWebApiLib/actions/runs/50169296656) published the library and symbols.
A clean .NET 10 consumer restored [2.0.0 from NuGet](https://www.nuget.org/packages/SteamWebApiLib/2.0.0) and read two local pages in order.

[Issue 48](https://github.com/Vasar007/SteamWebApiLib/issues/48) tracks one remaining price question.
The [price study](https://github.com/Vasar007/SteamWebApiLib/wiki/Bug-Hunting-Store-Prices#limits) explains which results come from synthetic responses.
