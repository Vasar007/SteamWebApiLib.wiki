# A retry belongs to the failed catalog page

A catalog request can succeed on page one and fail on page two.
Restarting from page one on every retry wastes work. Returning page one as the whole catalog loses games.
The client retries the failed page. If the attempts run out, the caller receives an error and no partial list.

- [Source](#source) identifies the endpoint and the test suite.
- [Point table](#point-table) gives the expected behavior at each boundary.
- [Request trace](#request-trace) shows how the tests distinguish a retry from a restart.
- [Follow-up on transports](#follow-up-on-transports) describes the separate .NET 10 change.
- [Limits](#limits) lists the evidence that needs a live service.

## Source

[PR 15](https://github.com/Vasar007/SteamWebApiLib/pull/15) moved the catalog to the [Steam Store service](https://partner.steamgames.com/doc/webapi/IStoreService#GetAppList).
The service returns apps in ID order. A continuation uses the last app ID from the previous page.
The [catalog tests](https://github.com/Vasar007/SteamWebApiLib/blob/159143c760a293f25c9d52198a6b2717d565d0d9/SteamWebApiLibTests/StoreCatalogTests.cs) record every request. The [retry tests](https://github.com/Vasar007/SteamWebApiLib/blob/159143c760a293f25c9d52198a6b2717d565d0d9/SteamWebApiLibTests/ClientRetryTests.cs) observe cancellation and response disposal.

## Point table

| Event | Decision | Evidence |
| --- | --- | --- |
| A page returns HTTP 503 | Retry that page within the configured limit. | The two requests use the same cursor. |
| A page returns HTTP 302 | Stop. | The client must not follow the redirect with the catalog key. |
| An ordinary request returns HTTP 400 | Stop. | The handler sees one request. |
| A transport error occurs | Propagate the original exception. | The test compares the exception instance. |
| The caller cancels an active request | Propagate cancellation. | The handler observes it before the test disposes the client. |
| The next cursor does not advance | Reject the page. | The caller receives no partial catalog. |

## Request trace

The test supplies a successful first page, a 503, a successful retry and the final page.
The four requests use the initial URL, the middle cursor twice and the last cursor once.
The test compares IDs and names in order. It also examines the request objects and the responses that the client disposed of.

The [client fixture](https://github.com/Vasar007/SteamWebApiLib/blob/159143c760a293f25c9d52198a6b2717d565d0d9/SteamWebApiLibTests/Helpers/Stubs/Http/SteamClientFixture.cs) owns the client and the handler.
A test still calls the public method directly. A deliberate retry after HTTP 400, an extra transport attempt and a leaked 503 response each failed the corresponding assertion.

## Follow-up on transports

After the original run, [PR 41](https://github.com/Vasar007/SteamWebApiLib/pull/41) added a games-only selection and the public factory `CreateWithHandlers`.
The default client already used separate handlers. The factory lets callers supply their own pair of independent handlers.
The [client](https://github.com/Vasar007/SteamWebApiLib/blob/0477f3e4cb672789c36428f857388ebfea35d6fe/SteamWebApiLib/SteamApiClient.cs) preserves the selection across pages and supplies the HTTP status on a failed response.
The [redirect test](https://github.com/Vasar007/SteamWebApiLib/blob/0477f3e4cb672789c36428f857388ebfea35d6fe/SteamWebApiLibTests/CatalogRedirectTests.cs) uses a local server and the real catalog handler.
The server sees one request. The test HTTP client receives the 302 response.
At the SDK boundary, the [delivery test](https://github.com/Vasar007/SteamWebApiLib/blob/0477f3e4cb672789c36428f857388ebfea35d6fe/SteamWebApiLibTests/CatalogDeliveryTests.cs) shows that `GetAppListAsync` throws an `HttpRequestException` with that status.

## Limits

The tests use local responses and a synthetic key. They do not measure Steam availability, real retry rates or current catalog size.
The [catalog measurements](https://github.com/Vasar007/SteamWebApiLib/wiki/Performance-JSON-Readers) describe parsing cost. The [run report](https://github.com/Vasar007/SteamWebApiLib/wiki/Performance-Optimization-and-Bug-Hunting-Run-Report#run-of-2026-12-15) separates the original tests from the later library changes.
