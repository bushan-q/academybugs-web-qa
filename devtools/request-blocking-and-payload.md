# Network fault injection and request analysis — 2026-12-27 (KST)

Manual learning exercise in Chrome DevTools on macOS. Observations reported by the tester; no independent rerun or HAR export.

## AcademyBugs: scoped request blocking

| Scenario | Expected | Observed | Result |
|---|---|---|---|
| Block a working product image URL | Image unavailable; other resources and cart still work | Request `(blocked: DevTools)`; image missing, text shifted upward; item can still be added | Functional resilience pass; potential layout issue |
| Block `admin-ajax.php` before adding a product | Failed addition, loading stops, understandable error, catalog still usable | Item not added; indefinite loading; no error shown; catalog navigable | Fail: error handling |
| Remove block, retry without page reload | Add items normally, no duplicate from failed attempt | Tester reports successful addition without refresh or duplicate items | Pass for this scenario |

Reproduction: load the catalog normally; inspect Network; block an image URL or the cart XHR URL via the request context menu; repeat the relevant action; remove the rule afterwards. Blocking by URL affects other operations using the same URL, so this does not isolate a specific AJAX action. `(blocked: DevTools)` is a simulated browser-side failure, not an HTTP response. The earlier [offline recovery observation](../bug-reports/BUG-016.md) used a different simulation; today's targeted-blocking recovery result does not disprove it.

### Currency change freeze

No new Console errors were reported during reproduction. Network showed analytics requests (`collect`, POST 204) and images associated with the built-in bug notification (GET 200), but no obvious business request for the currency change. Frontend simulation is plausible in this intentionally buggy training site; root cause remains unconfirmed.

## Automation Exercise: real browser request/response inspection

Target: https://automationexercise.com/

| Action | Request | Response | Observed outcome |
|---|---|---|---|
| Add product 5 to cart | GET /add_to_cart/5 | 200; Added To Cart; 324 ms | Successful response; product ID in path; no request body shown |
| Login with invalid test credentials | POST /login | 200; HTML page containing login error | Authorization rejected as expected (negative test PASS) |

Login request Content-Type: `application/x-www-form-urlencoded`. Form field names: `email`, `password`, `csrfmiddlewaretoken`. Values deliberately omitted. The HTTP response succeeded while the business action failed; verify response content and UI, not only the status code.

API design observation: GET modifies cart state, contrary to safe-method semantics; POST would normally be preferable. This is a design observation, not a demonstrated functional failure.

Telemetry request `/cdn-cgi/rum` returned 204 with no body; it was distinguished from the actual login request. Blocked advertising and font requests were observed but not classified as product defects without impact evidence.

## Limits

Reported results are from the learning session; no screenshot or raw credential/token/cookie data is published. Timing is a single observation, not a performance benchmark. Severity and exact cause are not established.
