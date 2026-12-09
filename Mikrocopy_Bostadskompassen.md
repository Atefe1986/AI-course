# Mikrocopy – Bostadskompassen

2026-12-02 · Online version: https://claude.ai/artifact/EkbQNxpFxnj2Mv8KeWLwND

Three proposed Swedish microcopy texts for three existing places in the Bostadskompassen prototype, with three options each. These are proposals only; nothing has been changed in the prototype.

## Glossary rules used

- **bostadsrätt** and **förening**, not alternating names for the same thing
- **lån per m²**, written the same way throughout
- **kr** and **kr/mån** for amounts
- Direct **du** address; calm, clear tone; no exclamation marks
- Invented prototype figures are kept apart from verified information
- A copied question is never described as sent

## 1. Main button on the property details screen

**Screen:** 2 · Bostaden, in the green "Inför visningen" card.

**What the user has just done:** opened the home from the search results and looked at the price, monthly fee and size. Just above the button, the card already says "Förstå föreningens ekonomi" and "Tre korta steg", and lists the three steps.

**Current text:** "Se föreningens ekonomi"

| Option | What it communicates |
| --- | --- |
| Gå igenom föreningens ekonomi | A guided walkthrough rather than a report or a verdict. It does not repeat the heading word for word. |
| Börja med lån per m² | Names the concrete figure the flow explains, so the user knows what is coming. It hides the overview step a little. |
| Se ekonomin – 3 korta steg | How much effort it takes, which feels calm and low-commitment. It works because "föreningens" is already in the heading above. |

Length: the button is about 310 px wide on a 390 px phone, so labels over about 28 characters wrap onto two lines.

## 2. Hint for asking for an AI explanation

**Screen:** 3 · Föreningens ekonomi (under the intro) and 4 · Lån per m² (under "Med enkla ord").

**What the user has just done:** on screen 4 they tapped "Förklara" on the lån per m² card and are reading the plain-language explanation. On screen 3 they have just arrived from the property.

**Current text:** "Okänt ord? Tryck på ett understruket ord, eller markera valfritt ord i texten för en kort förklaring."

| Option | What it communicates |
| --- | --- |
| Okänt ord? Tryck på ett understruket ord, eller håll fingret på ett ord, så får du en kort förklaring. | Spells out the phone gesture. "Markera" is vague on a phone, where it means a long press. It does not mention AI, so the "Förklara med AI" button may come as a surprise. |
| Tryck på ett understruket ord, eller markera upp till åtta ord och välj Förklara med AI. | Matches the button's wording exactly and states the limit up front, so users do not run into the "too long" message. |
| Markera ett ord eller en kort fras och välj Förklara med AI. I prototypen är svaren förskrivna. | Honest about where the answer comes from: in the prototype the answers are pre-written, not live AI. This keeps prototype content apart from verified information. |

## 3. Confirmation after copying the question

**Screen:** 6 · Kopierad.

**What the user has just done:** edited the suggested question on screen 5 and tapped "Kopiera frågan". Nothing has been sent anywhere.

**Current text:** "Frågan är kopierad", then "Klistra in den i ett meddelande till mäklaren eller styrelsen, eller spara den till visningen."

| Heading | Support line | What it communicates |
| --- | --- | --- |
| Frågan är kopierad | Klistra in den där du vill, till exempel i ett mejl till mäklaren. Ingenting har skickats. | Says plainly that nothing was sent. The safest option against users thinking the agent already has the question. |
| Kopierad till urklipp | Nu kan du klistra in frågan i ett meddelande eller spara den till visningen. | Technically precise about where the text is now. Some users may not know the word "urklipp" (clipboard). |
| Frågan är redo att klistras in | Du väljer själv vem du skickar den till, till exempel mäklaren eller föreningens styrelse. | Puts the next step in the user's hands. Uses "föreningens styrelse" instead of just "styrelsen", in line with the glossary. |

None of the options say "skickad" (sent) or use exclamation marks. The separate "copy failed" state ("Kopiera frågan själv") is fine as it is.

## Glossary issues elsewhere in the flow

These are outside the three places, but they affect consistency:

- **Lån per m² goes by several names.** Screen 4 also calls it "måttet" ("Det här visar måttet inte"), and screen 3 groups it under "nyckeltal".
- **An amount without /mån.** Screen 2 writes "Månadsavgiften (3 200 kr)", while everywhere else it is "3 200 kr/mån".
- **Invented vs real is unclear in one badge.** Screen 2's badge "Exempel: årsredovisning 2025" does not say the report is invented, while screen 3 says "påhittad årsredovisning". "Exempel" could be read as a real excerpt.
