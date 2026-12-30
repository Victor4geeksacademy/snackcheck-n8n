# SnackCheck: nutrition-check automation (n8n)

## Purpose
Send the barcode of a packaged food and get back a short, friendly verdict: a smart everyday choice, or something to keep as an occasional treat. Nutrition data comes from Open Food Facts.

## How It Works
1. A webhook receives `POST /nutrition-check` with a barcode.
2. The barcode is checked. No field returns usage instructions; a blank or non-numeric value returns an error.
3. The product is fetched from Open Food Facts. Failed lookups and missing nutrition data each get their own answer.
4. Sugar, salt and fat are labelled per 100 g, and the concern score counts how many are `high`.
5. Two readings are made and the worse one wins:
6. The level picks one of two AI prompts: cautionary for `unhealthy`, encouraging for the rest.
7. The reply is plain text: headline, key numbers with markers, and the AI paragraph.

How the two readings work:

| Reading | healthy | moderate | unhealthy |
|---|---|---|---|
| Number of high nutrients | 0 | 1 | 2 or 3 |
| Nutri-Score | a, b | c | d, e |

Without a usable Nutri-Score, the nutrient count decides alone.

![Workflow diagram](snackcheck-diagram.svg)

The editable diagram is `snackcheck-diagram.excalidraw` (open it at excalidraw.com).

## Setup
1. Create an empty workflow in n8n and import `snackcheck-workflow.json`.
2. Open **Model - Groq Chat** and select your Groq credential. The file contains no keys.
3. If the model is not available in your account, choose another one there.
4. Publish the workflow to use the production URL, or click *Execute workflow* to use the test URL. The test URL accepts one request per click.

## Usage
```bash
curl -i -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"barcode":"3017620422003"}'
```

Example (the last paragraph is written by the AI and changes each time):
```
⚠️ Keep it as an occasional treat
Nutella (Ferrero, Nutella)

Key numbers per 100 g
🔴 Sugar       56.3 g  (high)
🟢 Salt        0.107 g  (ok)
🔴 Fat         30.9 g  (high)
🔴 Nutri-Score E
▫️ Energy      539 kcal
```

## Error Handling
| Situation | Code | Format |
|---|---|---|
| No `barcode` field, or empty body | 200 | JSON with instructions |
| Barcode blank or not digits | 400 | JSON |
| Product not in the database | 404 | JSON |
| Product found, but sugar, salt or fat is missing | 200 | JSON, no verdict |
| Open Food Facts is down or limiting requests | 503 | JSON |
| The AI step fails | 200 | Verdict with a fixed closing sentence |

Open Food Facts can answer HTTP 200 with `status: 0` for an invalid code, so the workflow reads `status` in the body instead of the HTTP code.

## Limitations
- If any one of the three nutrients is missing, no verdict is given, even when a Nutri-Score exists. A blank must never look healthy.
- The brief defines only `high` for salt and fat, so any other value is labelled `ok`.
- Send the barcode as text. As a number, leading zeros are lost.
- Malformed JSON is rejected by n8n before the workflow starts, so that message is n8n's own.
- The webhook has no authentication, because the brief does not ask for it. Add it before any public launch.
- Open Food Facts is edited by its community, so values can change or be wrong.
- This is general information, not medical advice.
