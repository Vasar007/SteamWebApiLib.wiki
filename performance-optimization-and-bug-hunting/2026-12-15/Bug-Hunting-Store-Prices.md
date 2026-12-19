# When one cent became ten

The old converter inserted a decimal point into a string and parsed the result with the current culture.
One cent became 0.10 even in a US locale. Under a German locale, 1,425 cents became 1,425 currency units.
A change to the caller's culture alone cannot correct both errors.

- [Source](#source) links the converter and the price contract.
- [Point table](#point-table) distinguishes missing fields from valid zeroes.
- [Two experiments](#two-experiments) compares the direct reader with a consumer.
- [Limits](#limits) explains what remains unknown about the initial amount.

## Source

The December 15, 2026 run revisited [issue 3](https://github.com/Vasar007/SteamWebApiLib/issues/3).
The [converter](https://github.com/Vasar007/SteamWebApiLib/blob/159143c760a293f25c9d52198a6b2717d565d0d9/SteamWebApiLib/Models/Common/Converters.cs) accepts a nonnegative integer or a string of digits.
It divides the number of cents by 100. The [price model](https://github.com/Vasar007/SteamWebApiLib/blob/159143c760a293f25c9d52198a6b2717d565d0d9/SteamWebApiLib/Models/Common/PriceOverview.cs) requires a final amount inside a price block.

## Point table

| Input | Verdict | Place or reason |
| --- | --- | --- |
| `1` or `"1"` | Accept | Both represent 0.01 currency units. |
| `9` | Accept | The price is 0.09. |
| `1425` | Accept | The price is 14.25 in every tested culture. |
| `0` | Accept | A full discount can leave an explicit zero. Writing the model must preserve it. |
| Missing or null `final` inside the block | Reject | An incomplete offer gives the caller no final price. |
| No price block | Allow | The caller still needs the free-game flag to decide what to display. |
| Negative cents or decimal text | Reject | The field represents a count of minor units. |

## Two experiments

The direct reader used eight fixed values under the invariant, US English, German, French and Russian cultures.
The original build passed 12 of these 40 cases. The revised reader passed all 40.
The [price tests](https://github.com/Vasar007/SteamWebApiLib/blob/159143c760a293f25c9d52198a6b2717d565d0d9/SteamWebApiLibTests/PriceTests.cs) also serialized 10,000 amounts from zero through 99.99 and compared each stored integer with the expected cents.
They cover the case of 19.99, where conversion through a floating-point intermediate can lose a cent.

A separate consumer requested eight offers under each of the same five caller cultures.
The application forced one culture inside the old SDK call. It still failed on one cent, nine cents and a missing final amount.
The published 1.1.0 package passed 25 of those 40 cases. The local 2.0.0-rc.2 package passed all 40 after removal of that workaround.
The two experiments use different inputs. Their scores describe those inputs only.

## Limits

An absent `initial` still maps to zero. A separate `individual` amount can differ from the original price.
A test with an initial price of 19 and an individual amount of 20 preserved both values.
No live response in the study established that Steam omits the initial amount for a paid game.
On December 19, a test of the published 2.0.0 package used seven local responses for each of the app and package endpoints.
One pair of responses differed only in `initial`. One omitted the field and the other set it to zero.
For a final amount of 1,425 cents, the client returned an original price of zero and a final price of 14.25 in both cases.
The reader rejected a null `initial`. It also rejected a missing final amount and accepted an explicit zero for a full discount.

[Issue 48](https://github.com/Vasar007/SteamWebApiLib/issues/48) asks for a documented rule or an anonymized response for each endpoint before a change to the contract.

[PR 15](https://github.com/Vasar007/SteamWebApiLib/pull/15) contains the converter change. [PR 21](https://github.com/Vasar007/SteamWebApiLib/pull/21) and [PR 35](https://github.com/Vasar007/SteamWebApiLib/pull/35) separate the case data and culture setup from the assertions.
See the [run report](https://github.com/Vasar007/SteamWebApiLib/wiki/Performance-Optimization-and-Bug-Hunting-Run-Report#run-of-2026-12-15) for the package and test boundaries.
