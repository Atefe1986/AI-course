# Slutpresentation v2 – talpunkter och kontroll

AI i UX-design · Teams 20 november · Atefeh Etemadipour

Filer: `Downloads\BRF_examinerande_presentation_v2.pptx` (samma innehåll finns i webbpresentationen). Talpunkterna finns också i anteckningarna till varje bild.

**Tid:** 0:45 + 1:00 + 1:05 + 1:05 + 1:10 + 0:55 = **6:00**. Det ger 1 minut marginal till 7 minuter.

Varje huvudbild utom 5 och 6 har en remsa längst ner: **AI bidrog med · Jag kontrollerade · Jag avgjorde**. Bild 5 visar i stället kedjan prompt → AI-svar → min kontroll → mitt beslut.

---

## 1. Introduktion och research · 0:45
**Budskap:** Jag ville förstå var köparens förståelse av föreningens ekonomi brister.
- Projektet: att förstå föreningens ekonomi inför ett bostadsrättsköp.
- Researchfrågan: hur bedömer köpare föreningens ekonomi, och var brister förståelsen?
- Metod: enkät i Google Forms. ChatGPT föreslog frågor som jag bearbetade. Enkäten delades i mitt nätverk.
- 17 svar, 12 behöriga. Bara de 12 analyserades.
- AI: Miro AI räknade med alla 17 och slog ihop ekonomi och språk. Jag höll isär dem.

## 2. Från data till insikt · 1:00
**Budskap:** Två hinder, och ett beteende som visade vägen: att fråga någon.
- 8 av 12 upplevde ekonomin som svår, 6 av 12 svenskan. Hindren sammanföll inte alltid.
- Personan, P1, P3, P5 och P13, har båda hindren. Det följer av urvalet och är inget fynd i sig.
- P1 och P13 frågade någon annan. P3 gick vidare utan svar.
- Det ledde till HMW-frågan.
- AI: Claude tog fram persona och journey map. Claude påstod att data om språk saknades, men Q12 fanns.

## 3. Från idéer till R3 · 1:05
**Budskap:** Matrisen gav oavgjort. Researchen avgjorde.
- Först skrev jag 7 egna idéer. Sedan breddade Claude idéerna till 34 förslag i 5 riktningar.
- Kriterierna valde jag före jämförelsen: K1, K2 och K3.
- Motsägelsen: R1 fick 2 på K2 trots att jag själv hade skrivit "osäker". Jag ändrade till VET INTE, och då fick R1, R3 och R4 alla 4 av 6.
- R3, eftersom personan redan frågar någon. R1 kräver att köparen formulerar sig på ett svårt språk.

## 4. Skissen och beslutet i v45 · 1:05
**Budskap:** En text kan ha bra kontrast och ändå vara lätt att missa.
- Flödet: nyckeltal → förifylld fråga → Min frågelista → kopiera till någon som hjälper.
- Kontrasten var 11,375:1. Problemet var placeringen, så jag flyttade begränsningen före förklaringen.
- Varför: personan läser långsamt, och svaret får inte uppfattas som ett omdöme om föreningen.
- **Att undersöka:** ser köparen begränsningen först, och förstår hen att svaret är allmänt?

## 5. Prompttestet i v46 · 1:10
**Budskap:** En styrd prompt gjorde felen lättare att hitta, men tog inte bort dem.
- Tre prompter mot samma skiss och samma modell: vag, sedan med roll och mål, sedan med fem WCAG-kriterier och självkritik.
- Konkret fel: svar 3 skrev att färg inte gick att bedöma i gråskala. Men länkarna är understrukna.
- Jag valde svar 3 (5 av 6) eftersom det var lättast att kontrollera. Men lätt att granska är inte samma sak som rätt.
- Från svar 2 tog jag med mig att köparen måste kunna ändra frågan på svenska.
- Varje prompt kördes en gång.

## 6. Reflektion, ansvar och nästa steg · 0:55
**Budskap:** AI gjorde arbetet snabbare. Det var jag som avgjorde.
- AI:s styrka är bredd och beräkningar som jag kan kontrollera. Begränsningen är fel som ser rimliga ut.
- Etik: risken är att en AI-förklaring uppfattas som ett omdöme om föreningen eller som ett köpråd. Därför står begränsningen först.
- Tillgänglighet: skissen är granskad men inte testad. Ingen slutsats om WCAG.
- Testa med målgruppen: förstår de begränsningen, 13,5 eller 15 px, och hjälper frågelistan dem?

## Reservbilder (för försvaret)
- **A** Hela jämförelsematrisen R1–R5 (samma som på Miro)
- **B** Prompttestet i detalj: prompterna, svaren och felen. Hela prompt 3 ligger i anteckningarna.
- **C** Tillgänglighet: vad som är granskat, vad som är kvar att testa och varför 13,5 px tills vidare
- **D** Persona från delredovisningen
- **E** Journey map från delredovisningen

---

## Saknat underlag att komplettera
1. **Prompt 2, hela texten.** Den är markerad i rött på reservbild B.
2. **Poäng per kriterium för svar 1–3.** Bara totalsummorna finns i projektmappen. Även detta är markerat på reservbild B.
3. **Processloggen** finns inte i projektmappen. Kontrollera datumen för v43–v46 mot den.
4. **Kursens bedömningsmatris** finns inte här. Kontrollen nedan bygger på de fyra områden du angav.
5. **Persona och journey map** kommer från delredovisningen (v43). Kontrollera att det är de versioner du vill visa.

## Kontroll mot bedömningsområdena
| Område | Var det syns | Kommentar |
|---|---|---|
| Tydlighet | Ett budskap i varje rubrik, samma ordning som processen | Bakgrund och research kommer före prompttestet |
| Metod och AI-användning | Bild 1 (enkät, urval, tematisering), remsan på bild 1–4 och kedjan på bild 5 | AI:s roll syns i varje steg, liksom vad du kontrollerade |
| Motiverade val | Bild 3 (R3), bild 4 (placering), bild 5 (svar 3 och svar 2) | Varje val är kopplat till research eller kontroll mot källan |
| Självständig reflektion: etik, tillgänglighet, lärande | Bild 6 och reservbild C | Observerat, bedömt och att testa hålls isär. Ingen slutsats om WCAG |
