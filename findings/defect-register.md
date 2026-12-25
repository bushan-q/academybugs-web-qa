# Exploratory defect register

Source: tester-reported observations from the December 2026 practice session. IDs are portfolio IDs, not AcademyBugs internal IDs. Expected behaviors and classifications are proposed for triage. Use the detailed evidence where linked; the remaining rows need exact test data, steps and retesting before they are release-quality bug reports.

| ID | Observation / title | Expected behavior | Type (provisional) | Evidence status |
|---|---|---|---|---|
| BUG-001 | Page crashes when changing the number of displayed products | Results reflect the selected display count and the page stays responsive | Crash | Training prompt accepted crash classification and expected behavior; exact selection not recorded |
| BUG-002 | Page freezes when changing currency | Currency changes and the page stays responsive | Crash | Training prompt identified freeze; Console and Fetch/XHR investigated |
| BUG-003 | Dashboard fails to load | Dashboard opens | Functional | Tester observation; details pending |
| BUG-004 | Product descriptions use a different language | Descriptions use the selected site language | Content | Tester observation; affected products pending |
| BUG-005 | Shopping cart total is incorrect after an update | Total matches price × quantity and applicable adjustments | Functional | Tester observation; exact amounts and quantity behavior pending |
| BUG-006 | Orange variant product image fails to load | Correct variant image appears | Visual / resource | Network 404, HTML rather than PNG |
| BUG-007 | ZIP code cannot be entered | Valid ZIP code can be entered | Functional | Tester observation; exact input pending |
| BUG-008 | Manufacturer link opens a 404 page | Manufacturer page opens successfully | Functional / navigation | Screenshot and GET 404 in Network |
| BUG-009 | Product prompts for login even after authentication | Authenticated user can access the permitted product | Functional | Tester observation; account state and product pending |
| BUG-010 | Price sorting does not work | Products follow selected ascending or descending price order | Functional | Tester observation; exact ordering pending |
| BUG-011 | Product image does not fill its container | Image fills container consistently with other products | Visual | Training prompt accepted expected result |
| BUG-012 | Order History does not show appropriate information | Order history displays correct order information | Content / functional | Expected behavior reported; actual discrepancy needs recapture |
| BUG-013 | Comment cannot be submitted | Valid comment can be submitted | Functional | Tester observation; exact input and response pending |
| BUG-014 | New User instruction is displayed in another language | Registration instructions use the selected site language | Content | Tester observed Russian text on English page |
| BUG-015 | New User instruction is incorrectly positioned | Instruction is correctly positioned in registration area | Visual | Same observation area as BUG-014; separate triage item |
| BUG-016 | Add to cart remains in loading state after connection recovery | Loading stops, a clear error is shown and retry is possible | Functional / resilience | Independently reproduced, failed XHR and persistent loader; see [report](../bug-reports/BUG-016.md) |

The 15 initial items are observations, not confirmed unique internal exercise IDs. A platform progress view showed 11/25 at one point and a later badge displayed 13. No claim is made that all 15 were recognized by the platform. The offline defect is counted separately.
