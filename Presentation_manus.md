# Examinerande presentation – manus och slides

AI i UX-design · Teams 20 november · Atefeh Etemadipour

**Tidsplan:** 0:30 + 1:00 + 1:30 + 1:30 + 1:00 = **5:30**. Det ger cirka 1 minut marginal till gränsen på 7 minuter. Talmanuset är skrivet för ett lugnt tempo, cirka 130 ord per minut.

**[Lägg in innan]** markerar material som saknas i projektmappen.

---

## Slide 1 – Introduktion · 0:30

**Rubrik:** Att förstå föreningens ekonomi inför bostadsköp

**Text på sliden:**
- Atefeh Etemadipour · AI26, STI
- Designfråga: Hur skulle vi kunna hjälpa köpare att se vad i föreningens ekonomi de vill veta mer om innan de går vidare?

**Bild:** Vy 1 ”Bostadsannonsen” utklippt ur `wireframe_R3_version4.png`, med nyckeltalet 9 500 kr/m² och ”Exempelvärde”.

**Talmanus (cirka 65 ord):**
> Hej, jag heter Atefeh Etemadipour. Mitt projekt handlar om att förstå föreningens ekonomi inför ett bostadsrättsköp. Föreningens ekonomi påverkar avgiften, men köparen får ofta bedöma den själv utifrån årsredovisningen och nyckeltalen i annonsen. Jag fokuserade på köpare som har svårt med både de ekonomiska begreppen och den svenska texten. Min designfråga var hur vi kan hjälpa köparen att se vad hen vill veta mer om innan hen går vidare.

---

## Slide 2 – AI i processen · 1:00

**Rubrik:** Ett AI-svar, fyra steg – prompttestet i v46

**Text på sliden (fyra rutor i rad):**
1. **Prompt** – Claude granskar samma SVG i tre chattar. Prompt 3: fem WCAG 2.2-kriterier och ”Skriv aldrig att ett kriterium är uppfyllt utifrån skissen.”
2. **AI-svar** – Svar 3: ett kriterium, en vy och ett element per rad, och antaganden som testfrågor.
3. **Min kontroll** – Varje rad mot skissen och WCAG-texten. Två fel i svar 3. Svar 2 behandlade ett exempelvärde som verkligt.
4. **Mitt beslut** – Svar 3 (5/6 mot 4/6). Insikten om språket från svar 2 sparade jag.

Markera steg 3 och 4 med en annan färg eller etiketten ”Min bedömning”.

**Bild:** Fyra rutor med pilar. Lägg gärna en utklippt rad ur svar 3 i steg 2.
**[Lägg in innan]** Den fullständiga texten för prompt 3 och en rad ur svar 3. De finns enligt slutrapporten på Miro och i `Svar3_Kriterier_och_sjalvkritik.docx`.

**Talmanus (cirka 135 ord):**
> Jag använde AI i alla faser, men jag visar ett exempel. I v46 lät jag Claude granska tillgängligheten i samma skiss i tre separata chattar. Bara prompten ändrades. Den tredje prompten angav fem WCAG-kriterier och bad Claude att aldrig skriva att ett kriterium är uppfyllt utifrån skissen.
> Svar 3 kopplade varje kriterium till en vy och ett element. Det gjorde det lätt för mig att kontrollera.
> Här kommer min del. Jag gick igenom varje rad mot skissen och WCAG-texten. Svar 3 hade två fel. Det skrev till exempel att färganvändningen inte gick att granska i gråskala, men länkarna är understrukna och det syns redan i skissen. Jag poängsatte svaren med tre kriterier som jag bestämt före testet. Svar 3 fick fem av sex. Men svar 2 hade något som svar 3 saknade, och det kommer jag tillbaka till.

---

## Slide 3 – Resultat: från enkät till R3 · 1:30

**Rubrik:** Köparen frågar redan andra – därför R3

**Text på sliden:**
- **Observerat i enkäten (n = 12 av 17):** 8 av 12 tyckte att ekonomin var svår. 6 av 12 tyckte att svenskan var svår.
- **Persona (P1, P3, P5, P13):** båda hindren. P1 och P13 frågade någon annan.
- **Min bedömning:** R1, R3 och R4 fick 4/6 i matrisen. R3 bygger på ett beteende jag såg.
- **R3 ”Andra personer hjälper”**

**Bild:** Jämförelsematrisen från v44, raderna R1, R3 och R4, med R1:s K2 ändrad till VET INTE. Underlaget finns i `v44_min_egen_bedomning.md` och på Miro.

**Talmanus (cirka 195 ord):**
> Enkäten fick 17 svar, och 12 uppfyllde urvalskriteriet. När jag jämförde min tematisering med Miro AI såg jag att verktyget räknade med alla 17 och slog ihop frågan om ekonomin med frågan om språket. Jag höll isär dem. Då såg jag att 8 av 12 tyckte att ekonomin var svår och 6 av 12 att svenskan var svår, men att hindren inte alltid sammanföll.
> Min persona bygger på fyra deltagare med båda hindren. Det följer av mitt urval och är inget fynd i sig. Det som avgjorde var beteendet: två av dem frågade någon annan när något var oklart.
> Först valde jag R1, där köparen själv samlar frågor. Men när jag granskade min matris såg jag att jag gett R1 två poäng för begriplighet, trots att jag själv skrivit att det var osäkert. Jag ändrade till VET INTE. Då fick R1, R3 och R4 lika många poäng, och matrisen avgjorde inte längre. R1 kräver att köparen formulerar det hen inte förstår, på ett språk som är svårt. R3 bygger i stället på något personan redan gör. Därför valde jag R3. Bytet kom från min egen granskning, inte från AI:s rangordning.

---

## Slide 4 – Resultat: skissen och begränsningen · 1:30

**Rubrik:** Från nyckeltal till frågelista – och AI:s begränsning först

**Text på sliden:**
- Nyckeltal → Förbered en fråga → Min frågelista → kopiera till någon som kan hjälpa
- **v45:** Kontrasten var 11,375:1. Problemet var placeringen. Begränsningen ligger nu före förklaringen.
- **Från svar 2:** Det kan vara svårt att ändra en förifylld fråga på svenska. Det löser inte version 4.

**Bild:** `wireframe_R3_version4_andringar.png`. Den visar version 4 med markeringarna 1–3 och rutan ”Ändringar från version 3 till version 4”, där varje markering beskriver hur det såg ut före. Peka på markering 1 i vy 4 ”Fråga AI”.
**[Lägg in innan]** Någon bild av version 3 finns inte i projektmappen. Om du har den på Miro kan du visa vy 4 före och efter sida vid sida. Annars räcker förklaringen ”Före: rutan låg efter förklaringen” i ändringsrutan.

**Talmanus (cirka 175 ord):**
> Här är skissen, version 4. I annonsen ligger knappen ”Förbered en fråga” direkt under nyckeltalet. Köparen får en förifylld fråga, till exempel ”Vad betyder skuld per kvadratmeter för mig som köpare?”. Hen kan ändra den och spara den i frågelistan. Därifrån kan hen kopiera alla frågor och skicka dem till någon som kan hjälpa. Så stödjer skissen det personan redan gör.
> I vy 4, ”Fråga AI”, finns ett exempel från v45. Jag trodde först att texten om AI-svarets begränsning hade för låg kontrast. Claude räknade fram kontrasten från färgkoderna till 11,375 till 1, långt över kravet 4,5 till 1. Problemet var i stället att texten låg efter förklaringen. En köpare som läser svenska långsamt kan sluta läsa innan hen når den. Därför flyttade jag begränsningen till platsen direkt under rubriken. En text kan ha bra kontrast och ändå vara lätt att missa.
> Från svar 2 tog jag med mig att ett förifyllt fält inte räcker. Köparen måste också kunna ändra frågan på svenska. Det löser inte version 4, och därför vill jag testa det.

---

## Slide 5 – Reflektion och nästa steg · 1:00

**Rubrik:** AI gjorde det snabbare – jag avgjorde

**Text på sliden:**
- **AI hjälpte:** teman, idéer, beräkning av kontrast, strukturerade granskningar
- **Jag granskade:** urvalet, frågor som slogs ihop, exempelvärdet, mina egna poäng
- **Ansvar:** AI-svaret ska inte uppfattas som en bedömning av föreningen eller som köpråd
- **Testa härnäst:** Ser köparen begränsningen först? 13,5 eller 15 px? Hjälper frågelistan köparen att formulera egna frågor?

**Bild:** Ingen bild behövs, eller en liten utklippt bild av begränsningsrutan i vy 4.

**Talmanus (cirka 130 ord):**
> AI hjälpte mig att arbeta snabbare och gav mig beräkningar som jag kunde kontrollera. Men felen såg ofta rimliga ut: fel urval, frågor som slogs ihop och ett exempelvärde som behandlades som verkligt. Varje gång var det min jämförelse med källan som avgjorde.
> Det etiska ansvaret i designen handlar om falsk trygghet. Om begränsningen kommer sist kan köparen tro att AI har bedömt just den här föreningen. Därför står den först, och förklaringen är märkt som AI-genererad.
> Jag har granskat skissen men inte testat den. Därför drar jag ingen slutsats om att den uppfyller WCAG. Nästa steg är att testa med personer i målgruppen om de ser begränsningen före förklaringen, att jämföra 13,5 och 15 px och att se om frågelistan hjälper dem att formulera egna frågor. Tack!

---

## Förberedelse inför oppositionen

*Ingår inte i presentationstiden.*

**1. Varför behöll du 13,5 px när Peer föreslog 15 px?**
> Jag bedömde att den upplevda skillnaden kunde vara liten. I den här versionen prioriterade jag placeringen, eftersom problemet var att texten kom efter förklaringen. WCAG anger ingen minsta textstorlek, så det här är en fråga om läsbarhet för min persona. Den kan jag inte avgöra från skissen. Jag vill därför jämföra båda storlekarna med personer i målgruppen. Kan de säga att svaret är allmänt? Läser de begränsningen först? Behöver de zooma? Tills det är testat är 13,5 px ett antagande.

**2. R3 fick bara 1 poäng på begriplighet och beror på den andra personens kunskap. Varför valde du den ändå?**
> Det stämmer, och det är en svaghet. Men R1 fick VET INTE på samma kriterium när jag rättade min matris, så matrisen avgjorde inte. R3 bygger på något jag såg i enkäten, att P1 och P13 frågade någon annan. Risken är att samtalet blir köpråd i stället för egna frågor. Det står med bland det jag vill testa.

**3. Du körde varje prompt bara en gång. Hur säker är jämförelsen?**
> Inte särskilt säker. Jag kan inte skilja promptens effekt från slumpen. Resultatet gäller de svar jag granskade. Det jag kan säga är att svar 3 var lättare att kontrollera, inte att det var rätt. Vid nästa test vill jag upprepa körningarna.

**4. Urvalet är litet och kommer från ditt nätverk. Vad säger enkäten egentligen?**
> Enkäten stöder att köpare upplever både ekonomin och svenskan som svåra och att vissa redan frågar andra. Den mäter upplevd svårighet, inte förståelse. Den visar inte heller att samtalen gav klarhet eller att skissen fungerar. Därför presenterar jag skissen som något att testa, inte som en lösning.

**Reservfråga – Ledde insikten från svar 2 till någon ändring?**
> Nej, inte i version 4. Jag lade inte heller till färdiga frågor att välja mellan, eftersom jag i v44 såg att sådana kan styra köparen. Jag vill i stället testa om personan ändrar den förifyllda frågan.

---

## Mall för respons till en kurskamrat (max 60 sekunder)

**Styrka (cirka 15 sekunder):**
> Det jag tyckte fungerade särskilt bra var ___, eftersom ___ [knyt till deras research eller ett konkret designbeslut].

**Fråga (cirka 20 sekunder):**
> Jag undrar över ___. Hur kontrollerade du att AI:s förslag om ___ stämde med ditt underlag?
> *Alternativ:* Vad i din research fick dig att välja ___ framför ___?

**Förbättringsförslag (cirka 20 sekunder):**
> Ett förslag är att ___, till exempel genom att testa ___ med personer i målgruppen. Då kan du se om ___.

**Avslut (cirka 5 sekunder):**
> Tack, det var intressant att se hur du ___.

---

## Att göra innan den 20 november

1. **Prompt 3 och ett utdrag ur svar 3** till slide 2 (Miro eller `Svar3_Kriterier_och_sjalvkritik.docx`).
2. **Bild av version 3**, om du vill visa vy 4 före och efter sida vid sida. Den finns inte i projektmappen.
3. **Processloggen** finns inte i projektmappen. Kontrollera att exemplen på slide 2 och 4 stämmer med loggen för v45 och v46.
4. **Bedömningsmatrisen för kursen** finns inte heller här. Jämför slides och manus med den innan du övar.
5. **Ta tid när du läser manuset högt.** Om du hamnar över 6 minuter, korta först första stycket på slide 3 (Miro AI-exemplet).
