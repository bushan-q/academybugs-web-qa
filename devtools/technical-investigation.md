# Chrome DevTools technical investigation

Environment: Chrome on macOS, December 25–26, 2026 (KST). Exact browser version was not recorded. Evidence below is transcribed from the tester's DevTools screenshots and observations.

## BUG-008: Manufacturer link

- Request: GET https://academybugs.com/stored/extra/denim/
- HTTP status: 404 Not Found
- Response Content-Type: text/html; charset=UTF-8
- UI: “404 Error — Oops! That page can’t be found.”
- Response HTML includes the body class `error404`.

Conclusion: requested resource is unavailable at that URL. Broken link, missing resource, or incorrect routing are possible explanations. Root cause was not established.

## BUG-006: Missing product variant image

- Request: GET https://academybugs.com/wp-content/uploads/2020/11/womens-11c-orange.png
- HTTP status: 404 Not Found
- Response Content-Type: text/html; charset=UTF-8
- Expected resource: PNG image; expected status 200 and image/png for a valid image.

Conclusion: the request returns an HTML error page instead of the requested image. The unavailable URL is confirmed; the exact cause (missing file or wrong URL) is unknown.

## BUG-002: Currency change freezes

Console showed no new errors during reproduction. Fetch/XHR showed no obvious request tied to the currency change; three requests appeared after the built-in bug notification. This is a limited observation, not proof that the issue is frontend-only. No performance trace or source debugging was performed.

## Network throttling

| Profile | DOMContentLoaded | Load |
|---|---:|---:|
| 4G (exact profile not recorded) | 16.84 s | 19.86 s |
| No throttling (repeat measurement) | 3.96 s | 4.14 s |

One earlier unrestricted observation was about 108 s for both metrics, treated as anomalous rather than discarded as an invalid measurement; its cause was not established. Disable cache was enabled when investigating; measurements are uncontrolled single observations, not statistically representative or a load test. No performance SLA was given.

## Offline and recovery

With DevTools set to Offline, reloading the store showed Chrome's ERR_INTERNET_DISCONNECTED (no HTTP status).

In a second test the page was loaded first, then switched offline. Adding DNK Yellow Shoes triggered a failed POST XHR to admin-ajax.php (0 B, 12 ms). The UI stayed on “ADDING TO CART...” after network recovery. See [BUG-016](../bug-reports/BUG-016.md).

## Evidence limits

Screenshots were inspected during practice; this repository currently contains text transcriptions, not original screenshots or HAR files. Do not share session cookies, tokens or credentials when exporting network evidence.
