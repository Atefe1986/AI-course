# Att förstå föreningens ekonomi inför bostadsköp

Slutrapport · Atefeh Etemadipour · AI26, STI · v47 2026

## 1. Inledning

Inför ett bostadsrättsköp behöver köparen förstå hur föreningens ekonomi kan påverka avgiften och bedöma vad som behöver undersökas vidare. Min researchfråga var hur köpare bedömer föreningens ekonomi och var förståelsen brister. Jag fokuserade på köpare som har svårt med både ekonomiska begrepp och den svenska texten. Det ledde till designfrågan ”Hur skulle vi kunna hjälpa köpare att se vad i föreningens ekonomi de vill veta mer om innan de går vidare?”

Jag använde AI som stöd i designarbetet. Skissen innehåller också den tänkta funktionen ”Fråga AI”, som förklarar ekonomiska begrepp. Projektet gav mig möjlighet att undersöka både hur jag kan granska AI:s bidrag som designer och hur köparen kan förstå gränsen för en AI-förklaring.

## 2. Metod och genomförande

Jag valde en enkät i Google Forms för att hinna nå flera köpare. Jag bearbetade ChatGPT:s förslag på frågor och delade enkäten i mitt nätverk. Av 17 svar uppfyllde 12 urvalskriteriet. Jag tematiserade svaren först själv och jämförde sedan med Miro AI. Verktyget räknade med alla 17 och slog ihop frågan om ekonomin (Q7) med frågan om svenskan (Q12). Jag kontrollerade urvalet och analyserade frågorna var för sig. Det gjorde det möjligt att se när hindren sammanföll.

Jag tog fram personas och en journey map med stöd av Claude. Jag bad om hänvisningar till frågenummer och deltagar-ID för att kunna kontrollera påståendena. Jag formulerade egna idéer innan jag bad AI bredda dem. Inför jämförelsen av riktningar valde jag tre kriterier: synliggör det oklara, är begriplig för personan och går att prototypa och testa. Jag använde Claude för att utmana mitt första val och tog in återkoppling från den AI-baserade granskaren Peer.

I prompttestet i v46 granskade Claude samma SVG i tre separata chattar. Den första prompten var vag: ”Granska tillgängligheten i den bifogade wireframen.” Den andra lade till roll, mål och underlag. Den tredje angav fem WCAG-kriterier och bad Claude vara tydlig med osäkerhet. Jag jämförde svaren mot skissen och WCAG. Jag bedömde dem utifrån tre förhandsvalda kriterier: stöd i skissen, korrekt koppling till WCAG och tydlighet om osäkerhet (bilaga 2).

## 3. Resultat

Av de 12 deltagarna upplevde åtta den ekonomiska informationen som svår och sex upplevde svenskan som svår. Hindren sammanföll inte alltid: P11 och P16 tyckte att svenskan var svår men var neutrala om ekonomin. Min valda persona bygger på fyra deltagare som upplevde båda hindren. Det följer av hur jag valde ut dem och är inget fynd i sig. Två av dem (P1 och P13) frågade någon annan när något var oklart. P3 gick vidare utan att få klarhet. Urvalet var litet, rekryteringen skedde via mitt nätverk och enkäten mätte upplevd svårighet. Det återstår att undersöka om stödet i skissen hjälper köparen att förstå och formulera frågor.

Jag valde först R1, där köparen själv identifierar vad som är oklart och samlar frågor. När jag granskade matrisen såg jag att jag hade gett R1 två poäng för begriplighet trots att jag bedömt den som osäker. När jag ändrade bedömningen till VET INTE fick R1, R3 och R4 alla 4 av 6 poäng, och matrisen gav inget entydigt val. R4 fick bara 1 poäng på att synliggöra det oklara, eftersom den gör uppgifter lättare att jämföra utan att visa vad köparen inte förstår. Jag valde R3, ”Andra personer hjälper”, eftersom den bygger på ett beteende jag såg i enkäten. Den ger också köparen en förifylld fråga att utgå från, vilket minskar kravet på att formulera sig från början.

I skissen kan köparen öppna en förifylld fråga från ett ekonomiskt nyckeltal, redigera den och spara den i en frågelista. Frågorna kan kopieras till ett meddelande till någon som kan hjälpa. Funktionen ”Fråga AI” ger en tänkt begreppsförklaring. Information om dess begränsning visas före förklaringen (bilaga 3).

## 4. Analys och reflektion

Jag valde svar 3 i prompttestet. Det fick 5 av 6 poäng, jämfört med 4 av 6 för svar 1 och 2. Svar 3 kopplade kriterierna till konkreta delar av skissen, vilket gjorde det lättare för mig att kontrollera påståendena. Jag korrigerade ändå två punkter, bland annat påståendet att färganvändningen inte gick att granska i gråskaleskissen. Understrukna länkar och bekräftelser i text gick att se redan där.

Svar 2 beskrev språkbarriären tydligare. Även med en förifylld fråga kan det vara svårt för köparen att ändra formuleringen på svenska. Samma svar behandlade däremot skissens exempelvärde 9 500 kr/m² som en faktisk uppgift om föreningen. Den insikten om språkbarriären tog jag med mig, och uppgiften om föreningen rättade jag mot skissen. Resultaten gäller de svar jag granskade. Testet ger begränsat stöd för att avgöra hur stabil skillnaden mellan prompterna skulle vara vid upprepning.

Peer föreslog att texten om AI:s begränsning skulle ökas från 13,5 till 15 px. Jag behöll 13,5 px tills vidare. Jag bedömde att skillnaden i läsbarhet kunde vara liten och prioriterade placeringen i den här versionen. För att bedöma textstorleken vill jag jämföra båda varianterna med personer i målgruppen.

## 5. Etik, tillgänglighet och ansvar

I v45 misstänkte jag först att texten om AI:s begränsning hade för låg kontrast. Beräkningen från SVG-filens färgkoder gav cirka 11,38:1. Det gjorde att jag behöll färgen och prioriterade placeringen. En köpare som läser svenska långsamt kan avbryta innan hen når slutet av förklaringen. Om begränsningen visas direkt under rubriken kan köparen möta den innan svaret riskerar att uppfattas som en bedömning av föreningen eller ett köpråd.

Med stöd av WCAG granskade jag kontrast, hur information förmedlas med och utan färg, rubriker och etiketter i skissen. Läsordningen bedömde jag visuellt. Tangentbord, fokus, textförstoring och skärmläsarstöd behöver kontrolleras i en fungerande prototyp. Om användare faktiskt upptäcker och förstår begränsningen behöver undersökas med målgruppen. Jag drar därför ingen slutsats om att skissen uppfyller WCAG eller följer lagar och regler.

I designarbetet använde jag deltagar-ID:n när jag spårade slutsatser till enkätsvaren. För dataskyddet behöver jag även bedöma om innehållet som delas med ett AI-verktyg kan identifiera någon. Om ”Fråga AI” utvecklas för lansering behöver teamet med stöd av GDPR gå igenom vilka delar av köparens frågor som behöver behandlas, vad som skickas vidare och hur länge uppgifterna sparas. AI Act väcker frågor om transparens och riskbedömning utifrån hur funktionen skulle användas. Mitt designval är att märka förklaringen som AI-genererad och tydliggöra gränsen för vad den säger om den aktuella föreningen.

## 6. Slutsats och nästa steg

Jag fick störst nytta av AI när det gick att spåra påståendena tillbaka till enkäten, skissen eller ett kriterium. När det inte gick märktes felen: Miro AI räknade med fel urval, Claude påstod att underlaget saknade uppgifter om språk och svar 2 behandlade ett exempelvärde som verkligt. I alla tre fallen var det min jämförelse med källan som avgjorde. Samtidigt visade prompttestet att jag behöver kontrollera både om svaret stämmer med källan och om det fångar personans situation.

Nästa steg är att testa om köparen ser och förstår AI-begränsningen, jämföra textstorlekarna med placeringen oförändrad och pröva om frågelistan hjälper köparen att formulera egna frågor i ett samtal. Vid nästa prompttest vill jag upprepa körningarna och be AI beskriva vad personan kan missa i varje vy.

## Bilagor

1. Processlogg v38–v47 (obligatorisk).
2. Prompt 1–3 och bedömningen av AI-svaren (v46).
3. Wireframe version 3 och 4.
4. Jämförelsematris för designriktningarna (v44).
