# Test log

**Environment:** n8n 2.50.21 running locally, real HTTP requests to the published webhook, live Open Food Facts API, Groq model `openai/gpt-oss-20b`. Dates: 2026-12-29 and 2026-12-30.

Rows marked *local script* could not be triggered on demand in n8n. They were checked with a script that follows the workflow file and evaluates its expressions with made-up data.

| ID | Type | Input | Expected | Result |
|---|---|---|---|---|
| TC-001 | Functional | `3017620422003` Nutella | 200, unhealthy, 2 high nutrients, cautionary | Pass |
| TC-002 | Functional | `5449000000996` Coca-Cola | 200, unhealthy because of Nutri-Score e, 0 high nutrients | Pass |
| TC-003 | Functional | `8076800195057` Spaghetti, Nutri-Score a | 200, healthy, encouraging | Pass |
| TC-004 | Error | `2999999999994` (API gives 404) | 404 JSON | Pass |
| TC-005 | Error | `123` (API gives 200 with `status: 0`) | 404 JSON | Pass |
| TC-006 | Error | `abc` | 400 JSON | Pass |
| TC-007 | Error | `{}` and no body | 200 JSON with instructions | Pass |
| TC-008 | Error | `""` | 400 JSON | Pass |
| TC-009 | Error | `3700754780582` (no nutrition data) | 200 JSON, no verdict | Pass |
| TC-010 | Integration | API timeout, and 429 answers in HTML and JSON | 503 JSON | Pass, local script |
| TC-011 | Functional | Threshold limits, missing Nutri-Score, one blank nutrient, 3 high with Nutri-Score a | Per the rules | Pass, local script (6 cases) |
| TC-012 | Integration | Groq rejects the credential | 200, verdict with the fixed sentence | Pass |
| TC-013 | Error | Malformed JSON body | n8n's own 422 error | Pass |
| TC-014 | Integration | Real Groq paragraph, both tones | Tone matches the level, only the given numbers | Pass after a fix, see below |
| TC-015 | Performance | One request per path | A few seconds | Validation 0.2 s, lookup 1.2 to 1.3 s, verdict with AI 1.5 to 3.0 s |

## Issues found
**TC-014:** for Coca-Cola, the AI added "keep it to a few times a week", which is not in the data. The cautionary prompt now forbids stating how often to have the product. Coca-Cola was run three more times after the fix and the advice did not come back.

**TC-010:** when Open Food Facts limits requests, it can answer 429 with `"status": "failure"` in JSON. The first version read that as "product not found". The workflow now accepts only `0` or `1` as a real answer and returns 503 for anything else.
