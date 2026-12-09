# Försvar efter presentationen – frågor, svar och reflektion

Atefeh Etemadipour · AI26, STI · underlag: presentation v6, pitch, slutrapport v47

---

## 0. Grundregeln: så svarar du på varje fråga

Använd samma fyra steg varje gång. Det låter säkert, och det är det som ger VG: du visar egen bedömning *och* att du vet var gränsen går.

| Steg | Vad du säger | Exempel |
|---|---|---|
| **1. Beslut** | Vad du valde | ”Jag valde R3.” |
| **2. Belägg** | Var det kommer ifrån (fråga, deltagare, skiss, WCAG) | ”P1 och P13 frågade någon när något var oklart, fråga 9.” |
| **3. Gräns** | Vad det *inte* visar | ”Det är två personer, så det är inget bevis.” |
| **4. Nästa steg** | Hur du skulle ta reda på det | ”Därför vill jag testa R3 med en medhjälpare.” |

**Tre saker att komma ihåg:**
- **Säg aldrig mer än datan visar.** Om du själv nämner begränsningen först kan den inte användas mot dig.
- **Försvara beslutet, inte resultatet.** Du har inte bevisat att skissen fungerar. Du har visat att valet var *rimligt och spårbart*.
- **Kritik är inte ett fel.** Svara: ”Ja, det stämmer. Därför …” – och visa att du redan tänkt på det.

---

## 1. Projektet på 30 sekunder

> ”Jag undersökte hur köpare bedömer en BRF:s ekonomi. Av 12 behöriga svar tyckte 8 att ekonomin var svår och 6 att svenskan var svår. Min persona har båda hindren. Det viktiga var ett beteende: två av dem frågade någon annan. Därför valde jag R3, där skissen hjälper köparen att förbereda en fråga och skicka den till en människa. AI är bara ett valfritt sidospår, och begränsningen står först så att köparen inte tror att AI har bedömt föreningen. AI gav mig fart, men varje gång var det min jämförelse med källan som avgjorde.”

---

## 2. Försvar av varje designbeslut

### Beslut 1 – Jag analyserade 12 av 17 svar
- **Varför:** Fem svar uppfyllde inte urvalskriteriet i fråga 1 (har köpt bostadsrätt i Sverige de senaste två åren eller undersöker ett köp).
- **AI-delen:** Miro AI räknade med alla 17. Jag rättade det.
- **Om de frågar ”varför inte ta med alla?”:**
  > ”De fem har inte varit i köpsituationen. Deras svar säger inget om hur en köpare bedömer ekonomin. Att ta med dem hade gjort siffrorna större men mindre sanna.”

### Beslut 2 – Jag höll isär ekonomi (Q7) och språk (Q12)
- **Varför:** Hindren sammanfaller inte alltid. P11 och P16 tyckte att språket var svårt men var neutrala om ekonomin.
- **AI-delen:** Miro AI slog ihop dem.
- **Svar:**
  > ”Om jag hade slagit ihop dem hade jag inte sett att det är två olika hinder. Det är just kombinationen som gör personan svår att hjälpa – hen måste förstå både begreppet och den svenska texten.”

### Beslut 3 – Personan bygger på 4 personer (P1, P3, P5, P13)
- **Varför:** De fyra har båda hindren.
- **Var ärlig:** Att alla fyra har båda hindren *följer av hur jag valde ut dem*. Det är inget fynd.
- **Det som är ett fynd:** beteendet i Q9 – P1 och P13 frågade någon, P3 gick vidare utan klarhet.
- **Svar:**
  > ”Personan är ett fokus, inte ett statistiskt resultat. Jag skiljer hela tiden på hela urvalet, 12, och personan, 4.”

### Beslut 4 – HMW-frågan
> *Hur skulle vi kunna hjälpa köpare att se vad i föreningens ekonomi de vill veta mer om innan de går vidare?*
- **Varför så formulerad:** Den lovar inte att köparen ska *förstå allt*. Den hjälper köparen att *se vad hen inte förstår* – och P3 gick vidare utan att få klarhet.
- **Svar:**
  > ”Jag ville inte designa en lösning som förklarar allt, för då tar appen ansvar för köpbeslutet. Jag ville hjälpa köparen att hitta sina frågor.”

### Beslut 5 – Sju egna idéer före AI
- **Varför:** Så att AI inte skulle styra idéfältet från början. Sedan breddade Claude till 34 förslag i 5 riktningar.
- **Svar:**
  > ”Om AI börjar, blir mina idéer reaktioner på AI:s idéer. Nu kan jag visa vilka idéer som var mina.”

### Beslut 6 – Kriterierna bestämdes före jämförelsen
- **K1** Synliggör det oklara · **K2** Begripligt för personan · **K3** Möjligt att prototypa och testa. Skala 0–2.
- **Varför:** Annars kan man välja kriterier som gynnar den idé man redan gillar.
- **Om de frågar ”varför strök du K4, risk för falsk trygghet?”:**
  > ”Risken var viktig, men den skiljde inte riktningarna åt på ett tydligt sätt. I stället hanterade jag den direkt i designen – därför står AI-begränsningen först.”

### Beslut 7 – Från R1 till R3 (det viktigaste beslutet)
- **Vad hände:** Jag valde först R1. Claude argumenterade mot den. Peer pekade på att min poäng 2 på K2 inte stämde med min egen text, där jag skrivit att begripligheten var osäker. Jag ändrade till **VET INTE**.
- **Då:** R1, R3 och R4 fick alla 4/6. Matrisen avgjorde inte längre.
- **Researchen avgjorde:**
  - R1 kräver att köparen *själv formulerar* det hen inte förstår – på ett språk som är svårt.
  - R4 gör uppgifter lättare att jämföra men visar inte vad köparen inte förstår (1 poäng på K1).
  - R3 bygger på något personan *redan gör*: frågar någon.
- **Svar på ”vem hittade felet, du eller AI?”** (var ärlig – processloggen säger att Peer uppmärksammade det):
  > ”Peer pekade på motsägelsen. Jag kontrollerade den mot min egen motivering och såg att Peer hade rätt. Beslutet att byta till R3 var mitt, och det byggde på enkäten, inte på AI:s rangordning.”
- **Svar på ”VET INTE räknas som 0 – är inte det orättvist mot R1?”:**
  > ”Jo, därför skriver jag att VET INTE inte är en påvisad svaghet. Det betyder att underlaget inte räcker. Det är också därför jag inte lät summan avgöra.”

### Beslut 8 – Huvudvägen leder till en människa, AI är ett sidospår
- **Flödet:** nyckeltal → *Förbered en fråga* → förifylld fråga → frågelista → kopiera till någon som hjälper.
- **Varför:** Det stödjer ett beteende som finns i datan (Q9).
- **Varför AI bara är valfritt:** Enkäten visar inte att köpare vill ha en AI-funktion. Fråga AI är en **hypotes**.
- **Svar:**
  > ”Jag ville inte att AI skulle ersätta den människa som personan redan vänder sig till. AI får förklara ett begrepp – inte bedöma föreningen.”

### Beslut 9 – Förifylld fråga som går att ändra
- **Varför:** Personan har svårt att formulera sig på svenska. En förifylld fråga sänker tröskeln.
- **Gräns (från svar 2):** Om köparen vill *ändra* frågan måste hen ändå skriva svenska. Version 4 löser inte det helt.
- **Om de frågar ”varför inte färdiga frågor att välja mellan?”:**
  > ”Jag såg i v44, i R5, att färdiga frågor kan styra köparen. Då ställer hen mina frågor i stället för sina egna.”

### Beslut 10 – ”Exempelvärde” på 9 500 kr/m²
- **Varför:** Så att ingen verklig förening pekas ut, och så att ingen tror att siffran är riktig.
- **AI-fel:** Svar 2 behandlade värdet som föreningens riktiga siffra. Jag underkände det.

### Beslut 11 – AI-begränsningen före förklaringen (v45)
- **Vad hände:** Jag och Claude misstänkte låg kontrast. Beräkningen gav **11,4:1** (11,375:1), långt över **4,5:1** (WCAG 1.4.3).
- **Min bedömning:** Problemet var inte kontrasten utan **placeringen**. Texten stod efter förklaringen.
- **Varför det spelar roll:** En köpare som läser svenska långsamt kan sluta läsa innan hen når begränsningen – och tro att AI har bedömt just den här föreningen.
- **Svar:**
  > ”En text kan klara WCAG och ändå missas. Tillgänglighet handlar också om *när* användaren möter informationen. Det är en designbedömning, och den måste testas.”
- **Var ärlig:** Att personan läser långsamt är en hypotes. Enkäten mätte upplevd svårighet, inte läsbeteende.

### Beslut 12 – 13,5 px och inte 15 px (jag gick emot Peer)
- **Varför:** Jag prioriterade placeringen i en tidig skiss. WCAG anger ingen minsta textstorlek, så det kan inte avgöras mot ett kriterium.
- **Svar:**
  > ”Jag säger inte att Peer har fel. Jag säger att det är en fråga om läsbarhet för min persona, och den ska avgöras av målgruppen, inte av mig eller AI. Därför föreslår jag ett test där de jämför båda storlekarna.”
- **Om de trycker på: ”men varför inte bara ta 15 px för säkerhets skull?”**
  > ”Det är en rimlig invändning. Om testet visar att någon behöver zooma eller missar texten, byter jag till 15 px direkt. Det kostar nästan ingenting att ändra.”

### Beslut 13 – Jag valde svar 3 i prompttestet (v46)
- **Upplägg:** Samma skiss, samma modell, tre separata chattar. Bara prompten ändrades.
- **Mina kriterier före testet:** stöd i skissen · korrekt koppling till WCAG · tydlighet om osäkerhet.
- **Resultat:** Svar 1: 4/6 · Svar 2: 4/6 · Svar 3: 5/6.
- **Varför svar 3:** Varje rad hade kriterium, vy och element. Det var lättast att kontrollera.
- **Men:** Lätt att granska ≠ rätt. Jag rättade två punkter (1.4.1 och förslaget om ”Tillbaka till min fråga” som stängknapp).
- **Från svar 2 tog jag med:** språkbarriären när köparen ska ändra frågan.
- **Svar:**
  > ”Ett AI-svar är inte något jag tar eller lämnar som helhet. Jag tog strukturen från svar 3 och en iakttagelse om personan från svar 2.”

---

## 3. Svåra frågor du troligen får – och dina svar

**”12 svar från ditt nätverk – räcker det?”**
> ”Nej, inte för att dra generella slutsatser. Det räcker för att hitta ett problem värt att pröva. Jag skriver därför ’skäl att pröva’, inte ’bevis’. Nästa steg är test med målgruppen.”

**”R3 bygger på två personer. Är inte det svagt?”**
> ”Jo, och jag säger det själv. Men det är ett faktiskt beteende, inte en gissning. R1 byggde på att köparen skulle formulera sig på svårt språk – det har jag inget stöd för alls. Mellan svagt stöd och inget stöd valde jag svagt stöd, och planerade ett test.”

**”Matrisen gav lika poäng. Är inte valet godtyckligt?”**
> ”Nej. När matrisen inte skiljer, går jag tillbaka till researchen. Det är just då researchen ska avgöra. Jag hade kunnat ändra poängen så att R3 vann, men det hade varit att anpassa matrisen efter valet.”

**”Är inte frågelistan i R3 samma sak som R1?”**
> ”Bra fråga. Skillnaden är två saker: frågan är förifylld, så köparen behöver inte börja från noll, och listan leder till en människa. I R1 samlar köparen frågor ensam.”

**”Varför har du med AI i skissen om enkäten inte visar att folk vill ha det?”**
> ”Därför är det ett valfritt sidospår och märkt som hypotes. Två av fyra i personan använde AI när något var oklart. Jag vill testa om AI-förklaringen hjälper – eller om den gör att köparen slutar söka hjälp hos en människa.”

**”Medhjälparen kan ju ge dåliga råd. Vad gör du åt det?”**
> ”Det är en verklig risk och den står i mina testfrågor: leder samtalet till egna frågor eller till köpråd? Om samtalet styr köparen behöver riktningen omarbetas.”

**”Du har inte testat med användare. Hur vet du att det fungerar?”**
> ”Jag vet inte det, och jag påstår det inte. Jag har granskat skissen mot fem WCAG-kriterier och skrivit vad som kräver en prototyp: tangentbord, fokus, skärmläsare, textförstoring. Jag drar ingen slutsats om att skissen uppfyller WCAG.”

**”Varje prompt kördes en gång. Kan skillnaden vara slump?”**
> ”Ja, det kan den. Jag kan inte skilja promptens effekt från slumpen. Därför vill jag köra varje prompt minst två gånger nästa gång. Men felen jag hittade är verkliga oavsett – de gick att kontrollera mot skissen.”

**”Hur vet du att AI inte styrde dig ändå?”**
> ”Jag kan inte vara säker, men jag byggde in spärrar: egna idéer före AI, kriterier före jämförelsen, frågenummer och deltagar-ID på varje påstående, och jag kontrollerade mot källan. Fyra gånger hade AI fel, och jag kunde se det tack vare spärrarna.”

**”Vilka AI-fel hittade du?”** (ha alla fyra klara)
> 1. Miro AI räknade med alla 17, inte de 12 behöriga.
> 2. Miro AI slog ihop ekonomi (Q7) och språk (Q12).
> 3. Claude påstod att data om språk saknades – Q12 fanns.
> 4. Svar 2 behandlade 9 500 kr/m² som en riktig siffra – den var ett exempelvärde.

**”Etik och juridik – vad behöver man tänka på?”**
> ”I mitt arbete: jag delade bara anonymiserade svar, P1–P17, och märkte nyckeltalet som exempel. Om Fråga AI lanseras: AI Act kräver att det framgår att svaret kommer från AI. Frågelistan kan innehålla uppgifter om köparens ekonomi, så enligt GDPR måste laglig grund, dataminimering och lagringstid vara bestämda. Den största risken för köparen är falsk trygghet – att en allmän förklaring uppfattas som ett köpråd.”

**”Varför just skuld per kvadratmeter?”**
> ”Det är mitt eget exempel på ett nyckeltal som står i annonser och är svårt att tolka. Det kommer inte från enkäten – enkäten frågade inte vilka begrepp som var svåra. Det är en lucka jag vill fylla i nästa research.”

**”Vad skulle du göra annorlunda?”**
> ”Jag skulle fråga i enkäten *vilka* begrepp som var svåra, inte bara om ekonomin var svår. Och jag skulle testa med några personer tidigare, redan efter första skissen.”

---

## 4. Vad fungerade bra?

1. **Spårbarhet.** Jag bad AI koppla varje påstående till frågenummer och deltagar-ID, och markera luckor som SAKNAS DATA. Därför kunde jag hitta AI:s fel.
2. **Egna steg före AI.** Egen tematisering före Miro AI, sju egna idéer före Claude, kriterier före jämförelsen. Det gjorde det tydligt vad som var mitt.
3. **Att jag rättade mig själv.** Bytet från R1 till R3 kom av att jag tog en motsägelse i min egen matris på allvar, i stället för att försvara mitt första val.
4. **Prompttestet.** En tydligare prompt gjorde felen lättare att hitta. Som kursledaren sa: ”En bra prompt gör det billigare för dig att hitta felen.”
5. **Tillgänglighet + etik i samma beslut.** Att flytta begränsningen först löser både ett läsbarhetsproblem och risken för falsk trygghet.

---

## 5. Min reflektion

> ”Det viktigaste jag lärt mig är att ett AI-svar inte är en helhet som jag tar eller lämnar. Det består av delar: påståenden som jag kan kontrollera mot en källa, och iakttagelser om användaren som jag gör om till testfrågor. Svar 3 hade bäst struktur men två fel. Svar 2 hade ett tydligt fel men den bästa iakttagelsen om personan.
>
> AI:s styrka var snabbhet och beräkningar jag kunde kontrollera. Problemet var att felen såg rimliga ut. Varje gång var det min jämförelse med källan som avgjorde.
>
> Kursen ändrade också hur jag ser på tillgänglighet. Jag trodde att det handlade om kontrast och kriterier. Nu ser jag att en text kan klara WCAG och ändå missas, om den står på fel plats för någon som läser långsamt.
>
> I min yrkesroll tar jag med mig en vana: när jag får ett AI-svar delar jag upp det i två listor – det jag kontrollerar mot källan, och det jag testar med användare.”

---

## 6. Vad kan utvecklas?

**I researchen**
- Fråga vilka ekonomiska begrepp som är svåra, inte bara om ekonomin upplevs svår.
- Större och bredare urval, utanför mitt nätverk.
- Komplettera enkäten med några korta intervjuer, för att förstå *hur* de frågade någon och om det hjälpte.

**I designen**
- Testa med 3–5 personer som liknar personan:
  - Hittar de *Förbered en fråga*?
  - Ändrar de den förifyllda frågan – och kan de det på svenska?
  - Ser de AI-begränsningen före förklaringen?
  - Söker de fortfarande hjälp hos en människa efter AI-svaret?
  - 13,5 eller 15 px?
- Lösa språkbarriären vid ändring av frågan, till exempel att köparen får skriva på sitt eget språk och få frågan översatt – men det är en ny hypotes som måste testas.
- Bygga en klickbar prototyp för det som inte går att granska i en skiss: tangentbord, fokus, skärmläsare, textförstoring.

**I AI-användningen**
- Köra varje prompt minst två gånger.
- Kombinera precisionen i svar 3 med personafokus från svar 2: be AI ange vad *just personan* gör eller missar i varje vy.
- Dokumentera modellnamn och datum för varje körning.

---

## 7. Fraser som hjälper dig under frågorna

- **Köpa tid:** ”Bra fråga. Får jag tänka en sekund?”
- **Medge en begränsning med säkerhet:** ”Det stämmer, och det är därför jag skriver att det är en hypotes.”
- **Gå tillbaka till belägget:** ”Det jag kan visa är …”
- **När du inte vet:** ”Det vet jag inte än. Så här skulle jag ta reda på det: …”
- **När någon föreslår något annat:** ”Det är ett rimligt alternativ. Jag valde så här för att … Men om testet visar … ändrar jag.”
- **När du inte förstår frågan:** ”Menar du … eller …?”

---

## 8. Fusklapp med siffror

| Vad | Siffra |
|---|---|
| Svar totalt / behöriga | 17 / 12 (5 uteslutna: P4, P6, P7, P9, P12) |
| Ekonomin svår (Q7) | 8 av 12 |
| Svenskan svår (Q12) | 6 av 12 |
| Personan | P1, P3, P5, P13 |
| Frågade någon (Q9) | P1, P13 · P3 gick vidare utan klarhet |
| Idéer | 7 egna + 27 från Claude = 34 · 5 riktningar |
| Matris efter rättelse | R1 4 · R2 2 · R3 4 · R4 4 · R5 1 (max 6) |
| Kontrast på begränsningen | 11,4:1 (krav 4,5:1, WCAG 1.4.3) |
| Textstorlek | 13,5 px (Peer föreslog 15 px) |
| Prompttest | Svar 1: 4/6 · Svar 2: 4/6 · Svar 3: 5/6 |
| WCAG-kriterier i skissen | 1.4.3, 1.4.11, 1.4.1, 2.4.6, 3.3.2 |

---

## 9. Var försiktig – här skiljer sig dina dokument åt

Granskaren kan ha läst både bilder, pitch och rapport. Var beredd på de här:

1. **Svar 3 och 1.4.1.** I pitchen kallar du det ”ett konkret fel”. På bild 6 kallar du det ”Avvikelse”. **Säg samma sak varje gång:** ”Svar 3 såg understrykningen men följde min egen instruktion att inte skriva att något är uppfyllt. Jag menar att 1.4.1 går att granska delvis redan nu. Det är en tolkningsskillnad.”
2. **Vem hittade felet i R1:s poäng?** Rapportens slutsats säger att *du* upptäckte motsägelsen. Processloggen och bild 4 säger att *Peer* pekade på den. **Säg:** ”Peer pekade på den, jag kontrollerade och höll med, och beslutet var mitt.”
3. **Antal körningar.** Pitchen säger ”varje prompt kördes bara en gång”. Kan du inte bekräfta det, säg: ”Jag har inte dokumenterat upprepade körningar.”
4. **Namnet på R3.** ”Förstå och hitta frågor tillsammans” (matrisen) = ”Andra personer hjälper” (v45). Samma riktning.
5. **Processloggen v39** säger 15 svar / 10 behöriga. Rätt siffra är 17 / 12 – v39 var innan alla svar kommit in (om det stämmer).
