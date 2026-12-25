# Working with Steam

This page describes the Steam services behind the library: what they offer, what they need and where they stop.
The [guides](https://github.com/Vasar007/SteamWebApiLib#guides) in the repository explain the C# calls.

Facts with a link come from the Steam documentation, read on December 25, 2026.
The label **Observed** marks what we saw in live responses on the given date. Steam does not promise it and can change it.

- [Services](#services)
- [Get and keep a key](#get-and-keep-a-key)
- [Limits and caching](#limits-and-caching)
- [Store pages](#store-pages)
- [Reviews](#reviews)
- [News](#news)
- [Catalog](#catalog)

## Services

| Data | Address | Documentation | Key |
| --- | --- | --- | --- |
| Catalog of apps | `api.steampowered.com/IStoreService/GetAppList` | [IStoreService][store-service] | Required |
| Reviews | `api.steampowered.com/IUserReviewsService/GetAppReviews` | [IUserReviewsService][reviews] | Optional |
| News | `api.steampowered.com/ISteamNews/GetNewsForApp` | [ISteamNews][news] | None |
| App details | `store.steampowered.com/api/appdetails` | None | None |
| Package details | `store.steampowered.com/api/packagedetails` | None | None |
| Featured items | `store.steampowered.com/api/featured` | None | None |
| Featured categories | `store.steampowered.com/api/featuredcategories` | None | None |

The first three belong to the Steam Web API. The [overview][overview] explains its addresses and formats.
Publishers of games also have a separate server, `partner.steam-api.com`. The library does not use it.

The last four belong to the store website. The [Web API reference][reference] does not list them, so Steam can change them without notice.

## Get and keep a key

A user key is available to everyone with a Steam account.

1. Sign in and open the [registration page][register].
2. Enter the domain name for the key and accept the [terms of use][terms].
3. Copy the key into a secret store or an environment variable of your application.

The terms ask you to keep the key confidential and not to share it.

- Do not put the key into source code, a log or an issue report.
- Do not ship it inside an application that you give to other people.
- Send it only over HTTPS. Steam accepts the key as a parameter of the address or in the [`x-webapi-key` header][auth]. The header is safer, because servers and proxies often log addresses.

A publisher key is for companies that sell games on Steam. It gives access to private data. The library does not need one.

## Limits and caching

- The [terms of use][terms] allow 100,000 calls to the Steam Web API per day.
- Steam answers HTTP [429][responses] if you send too many requests. Wait before the next call.
- For a key that is not valid, Steam answers HTTP [401 or 403][responses]. A repeat does not help. Correct the key first.
- Review requests without a key of the app share a [lower limit][reviews]. The documentation gives no number.
- We found no published limit for the store addresses.

Steam can answer from a cache, so a second request can return the same data. The review documentation names up to 10 minutes for requests without a key.

**Observed** on December 22, 2026, one response for each address. The time is the `max-age` value of the `Cache-Control` header. For news, it is the difference between `Expires` and `Date`.

| Response | Time in the cache |
| --- | ---: |
| App details | 1 hour |
| News | 1 hour |
| Reviews | 10 minutes |
| Featured items and categories | 5 minutes |
| Package details | 1 minute |

A request inside this time can waste a call. Keep the data in your application for at least as long.

## Store pages

There is no documentation, so all points here are **Observed** on December 22, 2026.

- `cc` selects the country and `l` the language. Set the country if you compare prices, because Steam otherwise chooses it.
- Prices are whole numbers in cents. A price without a discount has the same initial and final amount.
- App details list the videos as DASH and HLS streams. The older WebM links were missing.
- Details of an app can lack any field. The library needs only the app ID, and the final amount if the app has a price.

The study of [store prices](https://github.com/Vasar007/SteamWebApiLib/wiki/Bug-Hunting-Store-Prices) explains free apps, full discounts and missing amounts.

## Reviews

The old address `store.steampowered.com/appreviews/<app ID>` is [deprecated][old-reviews]. The replacement is [`IUserReviewsService/GetAppReviews`][reviews].
**Observed** on December 22, 2026: the old address answered with a redirect to the home page of the store and no reviews.

The [migration notes][migration] list the differences. The most important ones:

- All options go into one `input_json` parameter, and the filters are numbers.
- The response has no `success` field. The HTTP status tells the result.
- The number of games that a reviewer owns is gone.
- Each review tells whether the author got a refund.

Rules for pages:

- A page has 20 reviews by default and up to 100.
- To read all pages, sort by the newest or the last updated reviews. The helpful order never ends with an empty page.
- Steam leaves out off-topic reviews, also called review bombs, unless you ask for them.
- The score and the totals come only with the first page.

**Observed** on December 22, 2026: for an unknown app, Steam answered HTTP 200 with an empty `response` object. An empty page had a count of zero and no list at all.

## News

A request returns 20 items by default. For older items, set the end date. The [documentation][news] lists all options.

**Observed** on December 22, 2026: the feed also gives the number of all news items of the app.

## Catalog

[`IStoreService/GetAppList`][store-service] returns the apps in the order of their IDs.

- A page has 10,000 apps by default and up to 50,000.
- The next request passes the last app ID of the page before.
- Without other options, the list has only games. Other types need their own option.

It replaces `ISteamApps/GetAppList`, which is [deprecated][steam-apps], because it can no longer hold all items of Steam.
The documentation shows the publisher server for this call. The library uses `api.steampowered.com`.

[store-service]: https://partner.steamgames.com/doc/webapi/IStoreService#GetAppList
[reviews]: https://partner.steamgames.com/doc/webapi/IUserReviewsService#GetAppReviews
[migration]: https://partner.steamgames.com/doc/webapi/IUserReviewsService#migrating
[old-reviews]: https://partner.steamgames.com/doc/store/getreviews
[news]: https://partner.steamgames.com/doc/webapi/ISteamNews
[steam-apps]: https://partner.steamgames.com/doc/webapi/ISteamApps
[overview]: https://partner.steamgames.com/doc/webapi_overview
[reference]: https://partner.steamgames.com/doc/webapi
[auth]: https://partner.steamgames.com/doc/webapi_overview/auth
[responses]: https://partner.steamgames.com/doc/webapi_overview/responses
[register]: https://steamcommunity.com/dev/apikey
[terms]: https://steamcommunity.com/dev/apiterms
