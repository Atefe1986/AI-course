# Att förstå föreningens ekonomi inför bostadsköp

**Slutrapport** · Research & idégenerering med stöd av AI i UX/UI-projekt · AI26, STI · v47 2026
Atefeh Etemadipour

---

## 1. Inledning

Den som köper en bostadsrätt köper också en andel i en förening vars ekonomi påverkar avgiften och risken, och köparen bedömer oftast ekonomin själv. Min researchfråga var: *Hur bedömer bostadsköpare en bostadsrättsförenings ekonomi inför ett köp, och var brister förståelsen?* Jag fokuserade på en persona som har svårt med både de ekonomiska begreppen och den svenska texten. Designproblemet blev: *Hur skulle vi kunna hjälpa köpare att se vad i föreningens ekonomi de vill veta mer om innan de går vidare?*

AI finns med på två sätt: som mitt verktyg i alla faser och som en tänkt funktion i skissen, ”Fråga AI”, som förklarar begrepp. Rapporten visar var AI hjälpte, var AI hade fel och vilka beslut jag tog själv.

## 2. Metod och genomförande

Jag valde en enkät i Google Forms för att snabbt nå flera köpare. ChatGPT föreslog frågor, och jag gjorde om några fritextfrågor till flervalsfrågor. Enkäten gav 17 svar, varav 12 uppfyllde urvalskriteriet. Jag tematiserade först själv och jämförde sedan med Miro AI, som räknade med alla 17 och slog ihop fråga 7 (ekonomin) med fråga 12 (språket). Jag uteslöt de fem obehöriga och höll isär frågorna. Det gav personan dess två hinder.

Med Claude tog jag fram personas och en journey map, där varje påstående spårades till frågenummer och deltagar-ID. Jag skrev sju egna idéer innan jag breddade katalogen med Claude, som felaktigt påstod att uppgifter om språk saknades. Idéerna blev fem riktningar, R1–R5, som jag jämförde mot tre kriterier jag bestämt i förväg (K1 Synliggör det oklara, K2 Begripligt för personan, K3 Möjligt att prototypa och testa). Claude fick argumentera mot mitt val, och Peer, kursens AI-baserade granskare, gav återkoppling. Wireframen tog jag fram med Claude. Version 3 granskade jag själv mot fem WCAG 2.2-kriterier och i WebAIM Contrast Checker innan Claude granskade samma skiss.

**Prompttest (v46).** Jag ville se hur Claudes granskning förändras när prompten blir mer styrd. I tre separata chattar använde jag samma SVG-fil och samma modell; bara prompten ändrades. Prompt 1 var vag: ”Granska tillgängligheten i den bifogade wireframen.” Prompt 2 lade till roll, mål och underlag. Prompt 3 lade till fem namngivna WCAG-kriterier och självkritik, till exempel ”Skriv aldrig att ett kriterium är uppfyllt utifrån skissen.”

Svar 1 drog slutsatsen att panelerna bara kunde stängas genom att dra. Svar 2 beskrev konsekvenserna för personan bäst men behandlade 9 500 kr/m² som faktisk uppgift, trots att värdet är märkt *Exempelvärde*. Svar 3 gick igenom ett kriterium per rad och formulerade antaganden som testfrågor. Jag kontrollerade varje påstående mot skissen och WCAG-texten och poängsatte med tre kriterier som jag bestämt före testet: stöd i skissen, korrekt WCAG-koppling och tydlighet om osäkerhet. Svar 1 och 2 fick 4 av 6, svar 3 fick 5 av 6. Jag valde svar 3 men rättade två punkter i det.

## 3. Resultat

**Hela urvalet (n = 12).** 8 av 12 upplevde den ekonomiska informationen som svår (fråga 7) och 6 av 12 svenskan (fråga 12). Hindren sammanfaller inte alltid: P11 och P16 tyckte att språket var svårt men var neutrala om ekonomin.

**Personan (n = 4).** *The Dual-Barrier Buyer* bygger på P1, P3, P5 och P13. Att alla fyra har båda hindren följer av urvalet och är inget fynd. Det som avgjorde mitt val var beteendet: P1 och P13 frågade någon annan när något var oklart (fråga 9), medan P3 gick vidare utan svar.

**Varför R3.** Först valde jag R1, att köparen själv samlar frågor. Men jag hade gett R1 två poäng på K2 trots att jag skrivit att begripligheten var osäker. När jag ändrade till VET INTE fick R1, R3 och R4 alla 4 av 6, och matrisen avgjorde inte längre. R4 fick bara 1 på K1, eftersom den underlättar jämförelser utan att visa vad köparen inte förstår. R1 kräver att personan formulerar det hen inte förstår på ett språk som är svårt för hen. Jag valde R3, ”Andra personer hjälper”, eftersom den bygger på något personan redan gör: att fråga någon.

**Skissen, version 4.** Fyra mobilvyer: *Annonsen* visar ”Skuld per kvadratmeter 9 500 kr/m²” (märkt *Exempelvärde*) med knappen ”Förbered en fråga” direkt under. *Förbered en fråga* har en förifylld fråga som kan ändras, sparas, kopieras eller skickas till ”Fråga AI”. *Min frågelista* uppmanar köparen att klistra in frågorna i ett meddelande till någon som kan hjälpa. *Fråga AI* visar begränsningen under rubriken, före förklaringen. Ett kryss med namnet ”Stäng”, föreslaget av Peer, finns med som något att testa.

**Vad enkäten stöder och vad som återstår.** Enkäten stöder att köpare upplever både ekonomin och språket som svåra och att vissa redan frågar andra. Den visar inte att samtalen gav klarhet eller att skissen fungerar. Urvalet är litet, kommer främst från mitt nätverk och mäter upplevd svårighet, inte förståelse. Kvar att testa: om köparen hittar och ändrar den förifyllda frågan, om samtalet med en medhjälpare leder till egna frågor eller till köpråd, och om AI-begränsningen läses före förklaringen.

## 4. Analys och reflektion

**När AI hjälpte och när jag avgjorde (v45).** Både jag och Claude misstänkte att begränsningstexten hade för låg kontrast. Claude beräknade den från färgkoderna i SVG-filen till 11,375:1, långt över 4,5:1 (WCAG 1.4.3). AI ersatte alltså en visuell gissning med en beräkning jag kunde kontrollera. Problemet var i stället placeringen: texten stod efter förklaringen. Claude skrev också att färganvändning inte gick att bedöma i gråskala, men jag såg att länkarna är understrukna och bekräftelserna har text, så det går att granska redan nu. Vilka tre ändringar som skulle in i version 4 bestämde jag själv.

**Varför svar 3 var lättare att kontrollera.** Varje rad hade kriterienummer, vy, element och ett antagande som testfråga, så jag kunde slå upp kriteriet och titta på samma ställe i skissen. Men lätt att granska är inte samma sak som rätt. Svar 3 underskattade vad som går att granska enligt 1.4.1 och föreslog ”Tillbaka till min fråga” som förebild för en stängknapp, trots att den gör något annat. Som kursledaren sa i v46: ”En bra prompt gör det billigare för dig att hitta felen.” Eftersom jag körde varje prompt en gång kan jag inte skilja promptens effekt från slumpen.

**Vad jag tog med från svar 2.** Svar 2 beskrev språkbarriären tydligast: vill köparen ändra den förifyllda frågan måste hen formulera sig på svenska. Ett förifyllt fält räcker alltså inte, och version 4 löser inte detta. Färdiga frågor att välja mellan lade jag inte till, eftersom jag i v44 såg att de kan styra köparen (R5). Precisionen i svar 3 kostade relevans för personan; i nästa prompt vill jag få med båda.

**Textstorleken, en öppen designfråga.** Peer föreslog att begränsningstexten skulle höjas från 13,5 till 15 px, som brödtexten. Jag behåller 13,5 px tills vidare, eftersom min första bedömning var att den upplevda skillnaden kunde vara liten och att placeringen betydde mer i en tidig skiss. WCAG anger ingen minsta textstorlek, så frågan gäller läsbarhet för personan. Jag föreslår ett test där målgruppen jämför båda storlekarna: kan de återge att svaret är allmänt, läser de begränsningen först, behöver de zooma? Tills dess är 13,5 px ett antagande.

## 5. Etik, tillgänglighet och ansvar

**AI som designverktyg.** Jag delade enkätsvar, persona, journey map och skiss med Claude och ChatGPT. Deltagarna var märkta P1–P17, och jag bedömde att materialet inte innehöll personuppgifter. Jag delar bara det som behövs för uppgiften, nyckeltalet är märkt *Exempelvärde* så att ingen verklig förening pekas ut, och påståenden utan stöd i datan är markerade som hypoteser.

**Om ”Fråga AI” skulle lanseras.** Då uppstår andra risker. AI Act ställer krav på transparens när människor interagerar med ett AI-system, så det måste framgå att förklaringen kommer från AI; riskklassningen beror på faktisk användning och kan inte avgöras från en skiss. Frågelistan kan innehålla uppgifter om köparens ekonomi och bostadssökande, så enligt GDPR måste laglig grund, dataminimering, lagringstid och vad som skickas till AI-leverantören vara bestämda före lansering. Den största risken är att en allmän förklaring uppfattas som en bedömning av föreningen eller som köpråd, vilket Peer lyfte redan i v44.

**Varför begränsningen står först.** Personan läser svenska långsamt och saknar vana vid ekonomiska begrepp. Kommer begränsningen efter förklaringen hinner köparen tolka svaret som ett omdöme om föreningen innan hen ser att AI saknar uppgifter om den. Placeringen ska minska risken för falsk trygghet.

**Granskat eller kvar att verifiera.** I skissen har jag granskat kontrast utifrån färgkoder (1.4.3, delvis 1.4.11), att information inte bara visas med färg (1.4.1), rubriker och ledtexter (2.4.6), etiketter (3.3.2) samt placering och läsordning. Tangentbord och fokusordning, att fokus återgår och att panelerna går att stänga utan att dra, textförstoring, skärmläsare och om begränsningen faktiskt uppfattas kräver en prototyp och test med användare. Jag drar därför ingen slutsats om att skissen uppfyller WCAG eller följer lagar och regler.

## 6. Slutsats och nästa steg

AI:s värde i designarbetet berodde på hur väl jag kunde kontrollera det. AI var snabb på teman, idéer och granskningar, men räknade med fel urval, slog ihop två hinder, påstod att språkdata saknades och behandlade ett exempelvärde som verkligt. Varje gång avgjorde min jämförelse med källan. En styrd prompt gjorde felen lättare att hitta men tog inte bort dem, och gjorde granskningen smalare. Det viktigaste beslutet, bytet från R1 till R3, kom av en motsägelse i min egen matris, inte av AI:s rangordning.

Nästa steg:

1. Testa med personer som liknar personan om de uppfattar AI-begränsningen före förklaringen, och jämföra 13,5 och 15 px.
2. Testa R3 med en medhjälpare: ändrar köparen frågan, och leder samtalet till egna frågor eller till köpråd? Styr samtalet köparen behöver riktningen omarbetas.
3. Köra varje prompt minst två gånger och be om vad just personan gör eller missar i varje vy.

---

## Bilagor

- **Bilaga 1 (obligatorisk):** Processlogg v38–v47, *Processlogg_Atefeh_Etemadipour.xlsx*.
- **Bilaga 2:** Promptutdrag från v46. Prompt 1–3 i sin helhet och tabellen ”Min bedömning av svar 1–3”.
- **Bilaga 3:** Före och efter. Wireframe version 3 och version 4 med ändringarna markerade (*wireframe_R3_version4_peer_andringar.png*).
- **Bilaga 4:** Bedömningsmatrisen R1–R5 före och efter jämförelsen med AI (v44).

---
---

# Utanför rapporten

## Kontrollpunkter att komplettera

1. **Fliken v47 i processloggen är tom.** Rapporten hänvisar till v38–v47, så fyll i v47 innan du lämnar in.
2. **Antal svar.** Fliken v39 säger 15 svar varav 10 behöriga, medan v40 säger 17 och 12. Rapporten använder 17/12. Rätta v39 eller lägg till en kort förklaring.
3. **Prompterna i loggen.** I v46 (H5) står bara ”[Länk till prompterna och svaren]”. Lägg in prompterna i Bilaga 2 eller i loggen, eftersom kursledaren skrev att det ”glider” när ”promptarna står bara bakom en länk”.
4. **En körning per prompt.** Bekräfta att du körde varje prompt en gång, eftersom rapporten säger det.
5. **Modellnamn** för Claude i prompttestet saknas. Peer efterfrågade det för test 2.
6. **Ordningen mellan version 4 och prompttestet.** Loggen ger samma datum (12 nov) för v45 och v46. Bekräfta att version 4 bygger på granskningen i v45.
7. **Enkäten och personuppgifter.** Samlade Google Forms in e-post eller namn? Fick deltagarna veta att svaren skulle analyseras med AI-verktyg? Lägg till en mening i avsnitt 5 om något av det stämmer.
8. **AI Act och GDPR.** Stäm av formuleringarna i avsnitt 5 mot kursens material från v46 (onsdag) och lägg till en källhänvisning dit om du har en.
9. **Personabilderna** kommer från Unsplash. Om du har läst licensvillkoren kan det nämnas i avsnitt 5.
10. **Sidlängd.** Rapporttexten är nu cirka 1 600 ord och slutar på sidan 3 i Word-filen (Calibri 11 pt). Bara bilagelistan hamnar på sidan 4. Den längre versionen finns kvar om du vill ta tillbaka något.
11. **Bedömningsmatrisen i LearnPoint** fanns inte i underlaget. Stäm av rubrikerna och kontrollen nedan mot den.

## Kontroll mot bedömningsmatrisens fyra delar

*Matrisen i LearnPoint fanns inte i underlaget. Kontrollen bygger på kursplanens lärandemål och kursledarens bild ”G och VG” från v46.*

- **Kunskap (KUN1–4).** Rapporten visar hur AI användes i varje fas och var det hade fel (avsnitt 2 och 6), etiska och juridiska aspekter som skiljer designarbetet från en lanserad funktion (avsnitt 5) och WCAG-kriterier med nummer och gränsvärden (avsnitt 4 och 5). Det som kan vara tunt är att AI Act och GDPR saknar källhänvisning till kursmaterialet (se kontrollpunkt 8).
- **Färdighet (F1–5).** Rapporten visar analys med kontroll av urvalet, persona och journey map med spårbara källor, idéer med egna idéer före AI:s och prompttestet med samma underlag, kriterier som bestämdes i förväg och fel som pekas ut. För VG är det viktigt att prompterna faktiskt ligger i bilagan (kontrollpunkt 3).
- **Kompetens (KOM1–3).** Egna bedömningar syns på tre ställen: bytet från R1 till R3 med alternativ och skäl, att du rättade AI flera gånger, och att du gick emot Peer om textstorleken med personan som skäl, formulerat som ett testförslag. Det motsvarar VG-kolumnen ”Går emot, med data eller persona som skäl”.
- **Helhet.** Den röda tråden går från data via insikt, persona, HMW, riktning och skiss till granskning och nästa steg. Resultaten för hela urvalet (n = 12) och för personan (n = 4) hålls isär. Osäkerheterna står konkret i avsnitt 3, 4 och 6. Längden ligger nu inom 3 sidor (kontrollpunkt 10).
