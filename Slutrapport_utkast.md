# Slutrapport – utkast

**Att förstå föreningens ekonomi inför bostadsköp**
Atefeh Etemadipour · AI26 · Research & idégenerering med stöd av AI i UX/UI-projekt · v47 2026

> Utkast. **[behöver kompletteras]** markerar uppgifter som jag behöver bekräfta. Processloggen bifogas som bilaga, och prompter, AI-svar och skisser finns på Miro: https://miro.com/app/board/uXjVEO6iYMI=/

**Researchfråga:** Hur bedömer bostadsköpare en bostadsrättsförenings ekonomi inför ett köp, och var brister förståelsen?
**HMW:** Hur skulle vi kunna hjälpa köpare att se vad i föreningens ekonomi de vill veta mer om innan de går vidare?

---

## 1. Research och vald designriktning

**Vad jag gjorde.** Jag gjorde en enkät om hur köpare tar del av föreningens ekonomiska information och delade den i mitt nätverk. Jag fick 17 svar. Av dem uppfyllde 12 urvalskriteriet, och det är de 12 som är mitt analysunderlag **[behöver kompletteras: i v39-fliken står 15 svar varav 10 behöriga, i v40 och i presentationen 17 och 12. Kontrollera vilket som stämmer och rätta loggen]**. Jag tematiserade svaren själv och jämförde sedan med Miro AI. AI räknade först med alla 17 och slog ihop frågan om ekonomin (Q7) med frågan om språket (Q12). Jag uteslöt P4, P6, P7, P9 och P12 och höll Q7 och Q12 isär.

**Vad jag kom fram till.**
- **8 av 12** tyckte att föreningens ekonomiska information var svår att förstå (Q7).
- **6 av 12** tyckte att svenskan i texterna var svår (Q12). Språket är ett eget hinder. P11 och P16 tyckte att språket var ganska svårt men svarade neutralt om ekonomin, så svårigheterna sammanfaller inte alltid.
- **10 av 12** sökte hjälp när något var oklart, men alla fick inte svar. P3 och P14 gick vidare utan att lösa det oklara (Q9).
- **7 av 12** svarade att informationen påverkade hur de gick vidare (Q10).

Upplevd svårighet är inte samma sak som faktisk förståelse, och urvalet kommer främst från mitt eget nätverk.

Utifrån detta tog jag fram **Persona 1, ”The Dual-Barrier Buyer”**, som bygger på P1, P3, P5 och P13. Alla fyra upplevde både ekonomin och svenskan som svår.

**Varför ”Andra personer hjälper”.** I v44 jämförde jag fem riktningar mot tre kriterier som jag bestämde innan jag jämförde: K1 Synliggör det oklara, K2 Begripligt för personan och K3 Möjligt att prototypa och testa. Först valde jag R1 (Upptäcka och samla frågor). När AI argumenterade mot R1 och Peer granskade min matris såg jag att jag hade gett R1 2 poäng på K2, trots att min egen motivering sa att begripligheten var osäker. Jag ändrade det till VET INTE. Då fick R1, R3 och R4 alla 4 av 6 poäng, så matrisen avgjorde inte valet. Jag valde R3, att förstå och hitta frågor tillsammans med någon annan, som jag sedan kallar ”Andra personer hjälper”. Skälen var:

- Två av de fyra i personan, **P1 och P13, vände sig redan till någon annan** när informationen var oklar (Q9). Som informationskällor nämnde P1 och P3 familjen och P13 mäklaren **[behöver kompletteras: frågenummer för källorna]**.
- Personan har två hinder samtidigt (Q7 och Q12). Att själv se och formulera vad man inte förstår, som R1 kräver, kan bli svårt när språket också är ett hinder.
- 10 av 12 sökte hjälp men alla fick inte svar. Designen kan därför hjälpa köparen att ta med sig rätt frågor till den hen redan frågar.

Enkäten visar inte att samtalen gav klarhet. R3 är en riktning att testa, inte en bevisad lösning. Peer pekade också på risken att samtalet glider över i köpråd. Därför ska designen hjälpa köparen att hitta frågor, inte tala om vad hen ska köpa.

## 2. Tillgänglighet – vecka 45

**Skissen.** Version 3 av min wireframe har fyra mobilvyer: (1) bostadsannonsen med nyckeltalet ”Skuld per kvadratmeter 9 500 kr/m²”, märkt ”Exempelvärde”, (2) ”Förbered en fråga” med en förifylld fråga i fältet ”Din fråga” och knapparna Spara i min frågelista, Kopiera frågan och Fråga AI, (3) ”Min frågelista” med Kopiera alla frågor och (4) ”Fråga AI”, där en förklaring från AI följs av texten om att underlaget saknar uppgifter om föreningen.

**Ett konkret exempel på var personan kan få problem.** I vy 4 låg informationen om AI-svarets begränsning *efter* förklaringen, i en mindre text (13,5 px mot 15 px för brödtexten) i en streckad ruta. Jag trodde först att problemet var kontrasten. Claude beräknade kontrasten från färgkoderna i SVG-filen: #3A3A3A på vitt ger **11,375:1**, långt över gränsen 4,5:1 i WCAG 1.4.3. Problemet var alltså placeringen och hierarkin. En köpare som läser svenska långsamt och har svårt med ekonomiska begrepp läser förklaringen först och kan uppfatta svaret som en bedömning av just den här föreningen innan hen ser begränsningen. Det betyder att en text kan ha bra kontrast och ändå vara lätt att missa. Själv mätte jag knappen ”Spara i min frågelista” i WebAIM Contrast Checker: vit text på #2F2F2F gav 13,38:1.

**Vad jag ändrade.** Efter min egen granskning och Claudes granskning valde jag tre ändringar till version 4:
1. Informationen om AI-svarets begränsning står före förklaringen. Textfärgen behöll jag eftersom kontrasten räckte.
2. Knappen ”Förbered en fråga” ligger direkt under nyckeltalet, så att vägen in i frågeflödet syns.
3. Instruktionen om att klistra in frågorna i ett meddelande till någon som kan hjälpa till står ovanför ”Kopiera alla frågor”, inte efter.

Peer föreslog dessutom en synlig stängknapp. Jag lade till ett kryss med det tillgängliga namnet ”Stäng” som något att testa.

**Varför jag valde AI-svar 3.** I prompttestet (se del 3) gav svar 3 bäst stöd för att granska mot skissen. Det granskade fem namngivna WCAG 2.2-kriterier (1.4.3, 1.4.11, 1.4.1, 2.4.6 och 3.3.2), kopplade varje iakttagelse till vy och element, redovisade färgkoder och beräkningsmetod och skrev antaganden som testfrågor, till exempel ”Är texten i fältet ett ifyllt förslag som går att ändra, eller en platshållartext?”. Jag jämförde varje rad med skissen och med WCAG-texten. Svar 3 skilde rätt mellan inmatning och kopiering: 3.3.2 gäller när användaren ska mata in information, och kopieringsinstruktionen ligger därför utanför kriteriet. Med mina tre bedömningskriterier fick svar 3 **5 av 6** poäng, mot 4 av 6 för svar 1 och svar 2.

**Insikten från svar 2.** Svar 2 fick lika mycket information om personan men inga WCAG-kriterier. Det beskrev ändå språkbarriären tydligast: ”Den förifyllda frågan är bra, men om användaren vill ändra den måste hen formulera sig på svenska.” Efter peer-granskningen såg jag att min persona kan ha svårt att formulera en egen fråga på svenska, även när det finns ett färdigt förslag att utgå från. Jag tar med mig att ett förifyllt fält inte räcker. Köparen måste också våga och kunna ändra det. Version 4 löser inte detta, eftersom insikten kom efter att jag hade gjort ändringarna **[behöver kompletteras: bekräfta att insikten inte ledde till någon designändring]**. Nästa gång vill jag testa om personan ändrar den förifyllda frågan och om några färdiga frågor att välja mellan, som svar 2 föreslog, hjälper eller i stället styr köparen. I v44 såg jag just den risken med färdiga frågor (R5).

## 3. Prompttest och egen granskning

**Vad jag gjorde.** I v46 testade jag tre versioner av en prompt för att granska tillgängligheten i version 3 av min wireframe. För att jämförelsen skulle bli rättvis gav jag alla tre samma underlag, filen `wireframe_R3_fragelista 2.svg`, och använde samma Claude-modell i tre separata chattar **[behöver kompletteras: modellnamn]**. Bara prompten ändrades. Innan testet bestämde jag tre bedömningskriterier, med 0–2 poäng vardera: stöd i skissen, korrekt koppling till WCAG och tydlighet om osäkerhet.

- **Prompt 1, vag:** ”Granska tillgängligheten i den bifogade wireframen.”
- **Prompt 2, roll, mål och data:** ”Agera som UX-granskare med fokus på tillgänglighet. Granska tillgängligheten i den bifogade wireframen. Underlaget är en statisk wireframe med fyra mobilvyer för ett flöde där en bostadsrättsköpare kan formulera, spara och kopiera frågor om föreningens ekonomi eller be AI förklara ett begrepp. Målet är att identifiera hinder för en köpare som har svårt att förstå både ekonomiska begrepp och svenskan i årsredovisningen. Beskriv var i flödet varje hinder kan uppstå och hur det kan påverka köparen.”
- **Prompt 3, kriterier och självkritik:** samma text som prompt 2 och dessutom: ”Utgå från följande kriterier i WCAG 2.2: 1.4.3 Kontrast (minimum), AA; 1.4.11 Kontrast för annat än text, AA; 1.4.1 Användning av färg, A; 2.4.6 Rubriker och ledtexter, AA; 3.3.2 Etiketter eller instruktioner, A. Gör en tabell med en rad per kriterium. […] Markera antaganden tydligt. Skriv aldrig att ett kriterium är uppfyllt utifrån skissen. Ange kontrastvärden endast om du faktiskt har beräknat dem och kan redovisa färgkoder och metod. Kontrollera dina egna slutsatser innan du svarar. Om ett påstående bygger på hur prototypen kan tänkas fungera, formulera det som en testfråga. Avsluta med högst tre förbättringsförslag som har tydligt stöd i skissen.”

**Hur svaren skilde sig åt.** Svar 1 pekade ut konkreta element, men uttalade sig säkert om hur prototypen fungerar. Svar 2 beskrev konsekvenserna för personan bäst, till exempel språkbarriären och att kopiera-och-klistra-in är ett svårt slutsteg. Svar 3 var lättast att kontrollera eftersom antagandena var formulerade som testfrågor.

**Fel och luckor som jag upptäckte, och hur.**
- *Svar 1* skrev att bottenarken ”verkar bara kunna stängas genom att dra i greppet” och kopplade det till 2.5.7. Jag såg i skissen att det saknas en synlig stängknapp, men en statisk skiss kan inte visa hur panelen faktiskt stängs. Det måste testas. Hänvisningen till 3.2.4 var också tveksam, eftersom kriteriet gäller komponenter med samma funktion.
- *Svar 2* föreslog att AI-svaret skulle börja med ”Den här föreningen har 9 500 kr/m²”, alltså att exempelvärdet skulle visas som en faktisk uppgift. Jag upptäckte det när jag jämförde med skissen, där värdet är märkt ”Exempelvärde”. Svar 2 kopplade också automatiskt fokus till 3.2.1 utan att visa att fokus orsakar ett kontextbyte.
- *Svar 3* skrev att användningen av färg inte gick att bedöma i gråskaleskissen. I bilden såg jag att länkarna är understrukna och att bekräftelserna har text, och det går att granska redan nu (1.4.1). Svar 3 föreslog också att ”Tillbaka till min fråga” kunde vara förebild för en stängknapp, men den visar en annan handling än att stänga panelen.

**Vad jag faktiskt ändrade.** Ändringarna i version 4 kom från granskningen i v45 och var gjorda innan prompttestet. Svar 3:s förslag om synlig stängknapp och tydligare väg in från nyckeltalet bekräftade alltså ändringar som redan fanns **[behöver kompletteras: stämmer ordningen?]**. Efter Peers återkoppling på prompttestet lade jag till en poängtabell med motivering per svar och kriterium. Jag behöll textstorleken 13,5 px för begränsningstexten (se nedan).

**Vad jag skulle formulera tydligare nästa gång.** Svar 3 fick bäst poäng men tappade det svar 2 var bäst på, nämligen relevansen för personan. I nästa prompt vill jag lägga till:
- ”För varje hinder: beskriv konkret vad en köpare som läser svenska som andraspråk och saknar vana av årsredovisningar gör eller missar i just den vyn.”
- ”Skilj på tre saker: vad som syns i underlaget, vad som är ett antagande och vad som behöver testas.”
- ”Värden märkta Exempelvärde är fiktiva. Behandla dem aldrig som uppgifter om en verklig förening.”

**Johans fråga: ”Vad skulle få dig att ändra dig om textstorleken?”** (manus i nästa avsnitt) Jag behöll 13,5 px eftersom jag bedömde att placeringen är viktigast i en tidig skiss. Jag skulle byta till 15 px, samma som brödtexten, om ett läsbarhetstest med personer som liknar personan visar att de missar texten trots den nya placeringen. Det gäller till exempel om flera deltagare inte kan återge att svaret är allmänt, om de läser begränsningen först efter förklaringen eller om de zoomar eller kisar för att läsa den **[behöver kompletteras: antal deltagare och gräns, t.ex. 2 av 5]**.

## 4. Dataetik – vecka 46

**Material jag delade med AI.**
- *Enkätsvar* (v39–v41): jag analyserade svaren med Claude och ChatGPT, tematiserade dem med Miro AI på Miro-tavlan och granskade personas och journey map med Claude kopplad till tavlan. Deltagarna är märkta P1–P17 **[behöver kompletteras: samlade enkäten in namn, e-post eller andra personuppgifter, och tog jag bort dem innan jag delade svaren med AI? Fick deltagarna information om att svaren skulle analyseras med AI-verktyg?]**.
- *Personas och journey map*: syntetiska och bygger bara på enkätsvaren. Påståenden utan stöd är markerade som hypoteser.
- *Wireframes* (v45–v46): min egen SVG med fiktiva exempelvärden. Underlaget och promptarna innehöll inga personuppgifter.

**Beslut kring data.**
- När jag gjorde enkäten bestämde jag att inte samla in onödiga personuppgifter och att ställa neutrala frågor (v39).
- Jag analyserade bara de 12 behöriga deltagarna och redovisade varje siffra med frågenummer och deltagar-ID, så att den går att spåra.
- I skissen märkte jag nyckeltalet ”Exempelvärde” så att ingen verklig förening pekas ut.

**Ett etiskt beslut som förändrade mitt arbetssätt.** När jag valde R3 lyfte Peer risken att ett samtal om föreningens ekonomi glider över i köpråd. Därför flyttade jag informationen om AI-svarets begränsning före förklaringen i version 4, så att köparen redan från början vet att svaret är allmänt och inte en bedömning av föreningen. Samma tanke fick mig att underkänna förslaget i svar 2 om att visa exempelvärdet som föreningens verkliga siffra, eftersom det kan ge köparen en falsk trygghet. **[behöver kompletteras: finns det ett beslut om själva datahanteringen, t.ex. anonymisering eller val av verktyg, som också ändrade hur du arbetade? Då bör det stå här.]**

**Vad jag vill testa nästa gång:** om köparen hittar ”Förbered en fråga”, om hen vågar ändra den förifyllda frågan på svenska, om panelerna går att stänga utan att dra och om begränsningstexten uppfattas före förklaringen. Testet ska helst göras med personer som har svenska som andraspråk och med skärmläsare.

---

# Muntligt manus (ca 4 minuter)

**Inledning.** Mitt projekt handlar om bostadsrättsköpare och föreningens ekonomi. Min fråga var hur köpare bedömer ekonomin och var förståelsen brister.

**Research.** Jag gjorde en enkät och fick tolv behöriga svar. Åtta av tolv tyckte att ekonomin var svår, och sex av tolv tyckte att svenskan i texterna var svår. Det här var två olika hinder. AI ville först slå ihop dem, men jag höll isär dem. Min persona, The Dual-Barrier Buyer, har båda hindren.

**Riktning.** Jag valde först en riktning där köparen själv samlar sina frågor. Men när jag granskade min matris såg jag att jag hade gett den full poäng för begriplighet, trots att jag själv var osäker. Då blev det oavgjort, och jag fick välja själv. Jag valde ”Andra personer hjälper”, eftersom två av fyra i personan, P1 och P13, redan frågade någon när något var oklart. Tio av tolv sökte hjälp, men alla fick inte svar. Min idé är att hjälpa köparen att ta med sig rätt frågor till den hen redan frågar.

**Tillgänglighet.** I skissen finns en ruta som säger att AI-svaret är allmänt. Jag trodde att problemet var kontrasten, men den var 11,4 till 1, långt över kravet. Problemet var att rutan låg efter förklaringen. Så jag flyttade den först. Det jag lärde mig är att en text kan ha bra kontrast och ändå vara lätt att missa.

**Prompttest.** Jag testade tre prompter på samma fil och med samma modell: en vag, en med roll, mål och data och en med WCAG-kriterier och självkritik. Jag valde svar tre. Det fick fem av sex poäng och skrev sina antaganden som testfrågor, så jag kunde kontrollera dem mot skissen. Men AI gjorde också fel. Ett svar behandlade mitt exempelvärde, 9 500 kronor per kvadratmeter, som en verklig siffra. Jag upptäckte det eftersom värdet är märkt ”Exempelvärde” i skissen. Svar två var faktiskt bäst på min persona. Det påpekade att köparen måste skriva på svenska om hen vill ändra frågan. Nästa gång skriver jag in det i prompten: beskriv vad just min persona gör eller missar.

**Etik.** Jag delade enkätsvar med deltagar-ID och min egen skiss med fiktiva värden. Eftersom ett samtal om ekonomi lätt blir köpråd visar jag begränsningen först, så att köparen inte tror att AI har bedömt föreningen.

**Svar till Johan, om textstorleken:**
”Jag behöll 13,5 pixlar eftersom jag tror att placeringen är viktigast just nu. Men jag skulle ändra mig om ett läsbarhetstest visar något annat. Om jag testar med några personer som liknar min persona, och flera av dem inte kan säga att svaret är allmänt, eller läser rutan först efter förklaringen, eller behöver zooma för att läsa den, då höjer jag till 15 pixlar, samma som brödtexten. Då räcker placeringen inte.”

---

# Att komplettera och kontrollera

1. **Antal svar:** v39 säger 15 svar varav 10 behöriga, v40 och presentationen säger 17 och 12. Bestäm vad som stämmer och rätta loggen.
2. **Prompttexterna finns inte i processloggen.** I v46 (H5) står bara platshållaren ”[Länk till prompterna och svaren]”. De fullständiga texterna för prompt 1–3 finns bara på Miro och i `Svar3_Kriterier_och_sjalvkritik.docx`. Klistra in dem i loggen eller länka direkt till dem.
3. **Modellnamn och fil** för prompttestet. Peer saknade detta för test 2.
4. **Datum i loggen:** alla rader i v45 och v46 har samma datum (12 nov, serienummer 46338). v45-raderna bör ha ett datum i vecka 45.
5. **Ordningen mellan version 4 och prompttestet:** bekräfta att ändringarna gjordes före testet.
6. **Språkinsikten från svar 2:** bekräfta att den inte ändrade designen, eller beskriv vad den ändrade.
7. **Svar 2 och exempelvärdet:** i vy 1 nämner svaret faktiskt ”Exempelvärde”, men i vy 4 föreslår det att siffran ska visas som föreningens egen. Formulera felet så att det stämmer, ifall någon frågar.
8. **Dataetik:** vilka personuppgifter samlade enkäten in, anonymiserade du innan du delade med AI, och fick deltagarna information om AI-analysen?
9. **Peer:** ange i rapporten att Peer är kursens AI-baserade granskare (Claude – Peer v44/v45), inte en kurskamrat **[stämmer det?]**.
10. **Riktningens namn:** R3 heter ”Förstå och hitta frågor tillsammans” i matrisen men ”Andra personer hjälper” på Miro. Använd ett namn eller förklara kopplingen.
11. **Meningen som tar slut** i reflektionen i v46: ”…vad jag behöver testa i/”.
12. **Bedömningsmatrisen** var inte bifogad. Stäm av rubrikerna mot den när du har den.
