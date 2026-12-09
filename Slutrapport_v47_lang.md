# Att förstå föreningens ekonomi inför bostadsköp

**Slutrapport** · Research & idégenerering med stöd av AI i UX/UI-projekt · AI26, STI · v47 2026
Atefeh Etemadipour

---

## 1. Inledning

Den som köper en bostadsrätt köper också en andel i en förening, vars ekonomi påverkar både avgiften och risken. Köparen bedömer oftast ekonomin själv, utifrån årsredovisningen och nyckeltalen i annonsen. Min researchfråga var: *Hur bedömer bostadsköpare en bostadsrättsförenings ekonomi inför ett köp, och var brister förståelsen?*

Målgruppen är personer som köper eller ska köpa en bostadsrätt i Sverige. Jag fokuserade på en persona som har svårt med både de ekonomiska begreppen och den svenska texten. Designproblemet blev: *Hur skulle vi kunna hjälpa köpare att se vad i föreningens ekonomi de vill veta mer om innan de går vidare?*

AI finns med i projektet på två sätt. Jag använde AI som verktyg i alla faser. Skissen innehåller dessutom en tänkt AI-funktion, ”Fråga AI”, som förklarar begrepp. Syftet med rapporten är att visa var AI hjälpte mig, var AI hade fel och vilka beslut jag tog själv.

## 2. Metod och genomförande

Jag valde en enkät eftersom tiden var kort och jag snabbt ville nå flera köpare. ChatGPT gav ett första förslag på frågor, och jag gjorde själv om några fritextfrågor till flervalsfrågor. Enkäten gjordes i Google Forms och delades i mitt nätverk. Den gav 17 svar, och 12 av dem uppfyllde urvalskriteriet. Jag tematiserade svaren själv först och jämförde sedan med Miro AI. Miro AI räknade med alla 17 och slog ihop fråga 7 (ekonomin) med fråga 12 (språket). Jag uteslöt de fem som inte var behöriga och höll isär frågorna. Det valet gav personan dess två hinder.

Med Claude tog jag fram personas och en journey map. Jag lät Claude spåra varje påstående till frågenummer och deltagar-ID och markera luckor som SAKNAS DATA. Innan jag tog hjälp av AI med idéerna skrev jag sju egna, så att AI inte skulle styra från början. Därefter breddade jag idékatalogen med Claude. Claude påstod att underlaget saknade uppgifter om språk, men jag kontrollerade och såg att fråga 12 fanns med. Idéerna sorterade jag i fem riktningar, R1–R5. Innan jag jämförde riktningarna bestämde jag tre kriterier: K1 Synliggör det oklara, K2 Begripligt för personan och K3 Möjligt att prototypa och testa. Sedan lät jag Claude argumentera mot mitt första val och fick återkoppling från Peer, kursens AI-baserade granskare. Wireframen tog jag fram med Claude utifrån mina egna prompter. Version 3 granskade jag själv mot fem kriterier i WCAG 2.2 och mätte kontrasten i WebAIM Contrast Checker innan Claude granskade samma skiss.

**Prompttest (v46).** Jag ville veta hur Claudes granskning förändras när prompten blir mer styrd. I tre separata chattar använde jag samma SVG-fil och samma Claude-modell. Bara prompten ändrades.

- Prompt 1 var vag: ”Granska tillgängligheten i den bifogade wireframen.”
- Prompt 2 lade till roll, mål och underlag.
- Prompt 3 lade dessutom till fem namngivna WCAG 2.2-kriterier och självkritik, till exempel: ”Skriv aldrig att ett kriterium är uppfyllt utifrån skissen.”

Svar 1 pekade ut konkreta element men drog slutsatsen att panelerna bara kunde stängas genom att dra. Svar 2 beskrev konsekvenserna för personan bäst men behandlade 9 500 kr/m² som en faktisk uppgift. I skissen är värdet märkt *Exempelvärde*. Svar 3 gick igenom ett kriterium per rad och formulerade antaganden som testfrågor. Jag kontrollerade varje påstående mot skissen och mot WCAG-texten. Sedan poängsatte jag svaren med tre kriterier som jag hade bestämt före testet: stöd i skissen, korrekt koppling till WCAG och tydlighet om osäkerhet. Svar 1 och 2 fick 4 av 6 poäng och svar 3 fick 5 av 6. Jag valde svar 3, men rättade två punkter i det (avsnitt 4).

## 3. Resultat

**Hela urvalet (n = 12).** 8 av 12 upplevde den ekonomiska informationen som svår (fråga 7), och 6 av 12 upplevde svenskan som svår (fråga 12). Svårigheterna sammanfaller inte alltid. P11 och P16 tyckte att språket var ganska svårt men svarade neutralt om ekonomin.

**Personan (n = 4).** *The Dual-Barrier Buyer* bygger på P1, P3, P5 och P13. Att alla fyra upplevde båda hindren följer av hur jag valde ut dem och är inget fynd i sig. Det beteende som avgjorde mitt val var att P1 och P13 vände sig till någon annan när något var oklart (fråga 9). P3 gick däremot vidare utan att få svar på det som var oklart.

**Varför R3.** Först valde jag R1, att köparen själv upptäcker och samlar frågor. När jag granskade matrisen såg jag att jag hade gett R1 två poäng på K2, trots att jag själv hade skrivit att begripligheten var osäker. Jag ändrade poängen till VET INTE. Då fick R1, R3 och R4 alla 4 av 6 poäng, och matrisen avgjorde inte längre valet. R4 gav bara 1 poäng på K1, eftersom den gör uppgifter lättare att jämföra utan att visa vad köparen inte förstår. R1 kräver att köparen själv formulerar det hen inte förstår, på ett språk som är svårt för hen. Jag valde därför R3, ”Andra personer hjälper” (i matrisen: *Förstå och hitta frågor tillsammans*), eftersom den bygger på något personan redan gör: att fråga någon.

**Skissen, version 4.** Skissen består av fyra mobilvyer:

1. **Annonsen** visar nyckeltalet ”Skuld per kvadratmeter 9 500 kr/m²”, märkt *Exempelvärde*. Knappen ”Förbered en fråga” ligger direkt under nyckeltalet.
2. **Förbered en fråga** innehåller en förifylld fråga som köparen kan ändra, spara, kopiera eller skicka till ”Fråga AI”.
3. **Min frågelista** visar instruktionen om att klistra in frågorna i ett meddelande till någon som kan hjälpa till. Instruktionen står ovanför ”Kopiera alla frågor”.
4. **Fråga AI** visar begränsningen direkt under rubriken ”Förklaring från AI”, före själva förklaringen.

Peer föreslog ett kryss med det tillgängliga namnet ”Stäng” i panelerna. Det finns med i skissen som något att testa.

**Vad enkäten stöder och vad som återstår.** Enkäten stöder att köparna upplever både ekonomin och språket som svåra och att vissa redan frågar andra om hjälp. Den visar inte att samtalen gav klarhet, och inte heller att skissen fungerar. Urvalet är litet, kommer främst från mitt nätverk och mäter upplevd svårighet, inte faktisk förståelse. Det som återstår att testa:

- Hittar köparen ”Förbered en fråga”?
- Ändrar köparen den förifyllda frågan?
- Leder samtalet med en medhjälpare till egna frågor, eller till köpråd?
- Ser köparen AI-begränsningen före förklaringen?

## 4. Analys och reflektion

**När AI hjälpte och när jag själv avgjorde (v45).** Både jag och Claude misstänkte först att texten om AI-svarets begränsning hade för låg kontrast. Claude beräknade sedan kontrasten från färgkoderna i SVG-filen till 11,375:1, långt över gränsen 4,5:1 i WCAG 1.4.3. Här hjälpte AI genom att ersätta en visuell gissning med en beräkning som jag kunde kontrollera. Problemet visade sig i stället vara placeringen, eftersom texten stod efter förklaringen. En text kan alltså ha bra kontrast och ändå vara lätt att missa. Claude skrev också att användningen av färg inte gick att bedöma i gråskaleskissen. Men i skissen såg jag att länkarna är understrukna och att bekräftelserna har text, och det går att granska redan nu. Vilka tre ändringar som skulle in i version 4 bestämde jag själv, utan AI.

**Varför svar 3 var lättare att kontrollera.** Varje rad i svar 3 hade ett kriterienummer, en vy, ett element och ett antagande som testfråga. Jag kunde därför slå upp kriteriet och titta på samma ställe i skissen. Svaret skilde också rätt mellan inmatning och kopiering. Kriterium 3.3.2 gäller när användaren ska mata in information, så instruktionen om kopiering ligger utanför det.

Att ett svar är lätt att granska betyder ändå inte att det är rätt. Svar 3 underskattade vad som går att granska enligt 1.4.1. Det föreslog också knappen ”Tillbaka till min fråga” som förebild för en stängknapp, trots att den knappen gör något annat. Kursledaren sammanfattade det så här på genomgången i v46: ”En bra prompt gör det billigare för dig att hitta felen.” Eftersom jag körde varje prompt bara en gång kan jag inte heller skilja promptens effekt från slumpen.

**Vad jag tog med från svar 2.** Svar 2 fick inga WCAG-kriterier i prompten, men det beskrev språkbarriären tydligast. Om köparen vill ändra den förifyllda frågan måste hen formulera sig på svenska. Ett förifyllt fält räcker alltså inte, eftersom personan också måste våga och kunna ändra det. Version 4 löser inte detta. Jag lade inte heller till färdiga frågor att välja mellan, eftersom jag i v44 såg att sådana kan styra köparen (R5). Precisionen i svar 3 kostade alltså relevans för personan. I nästa prompt vill jag få med båda.

**Textstorleken, en öppen designfråga.** Peer föreslog att begränsningstexten skulle höjas från 13,5 till 15 px, samma storlek som brödtexten. Jag behåller 13,5 px tills vidare. Min första bedömning var att den upplevda skillnaden kunde vara liten och att placeringen betydde mer i en tidig skiss. WCAG anger ingen minsta textstorlek, så det här är en fråga om läsbarhet för min persona och inte något som avgörs mot ett kriterium. Därför föreslår jag ett test där personer i målgruppen jämför båda storlekarna. Testet ska visa om de kan återge att svaret är allmänt, om de läser begränsningen före förklaringen och om de behöver zooma. Tills det är testat är 13,5 px ett antagande.

## 5. Etik, tillgänglighet och ansvar

**AI som designverktyg.** Jag delade enkätsvar, personan, journey mapen och min skiss med Claude och ChatGPT. I min dokumentation på Miro bedömde jag att materialet inte innehöll personuppgifter, och deltagarna var märkta P1–P17. Kursens genomgång i v46 skilde mellan sekretess och personuppgifter. Därför delar jag bara det som behövs för uppgiften. Jag märkte nyckeltalet som *Exempelvärde* så att ingen verklig förening pekas ut. Påståenden i personan som saknar stöd i datan är markerade som hypoteser.

**Om ”Fråga AI” skulle lanseras.** En lanserad funktion skulle medföra andra risker än mitt designarbete. AI Act ställer krav på transparens när människor interagerar med ett AI-system, så det måste framgå tydligt att förklaringen kommer från AI. Hur funktionen ska riskklassas behöver bedömas utifrån hur den faktiskt används. Det kan jag inte avgöra från en skiss. Frågelistan och köparens egna frågor kan innehålla uppgifter om hens ekonomi och bostadssökande. Enligt GDPR behöver därför laglig grund, dataminimering, lagringstid och vad som skickas till AI-leverantören vara bestämda innan lansering. Den största risken för köparen är att en allmän förklaring uppfattas som en bedömning av föreningen eller som ett köpråd. Den risken lyfte Peer redan i v44.

**Varför begränsningen står först.** Personan läser svenska långsamt och saknar vana vid ekonomiska begrepp. Om begränsningen kommer efter förklaringen hinner köparen tolka svaret som ett omdöme om föreningen innan hen ser att AI saknar uppgifter om den. Genom att placera begränsningen först vill jag minska risken för falsk trygghet. Av samma skäl underkände jag förslaget i svar 2 att visa exempelvärdet som föreningens riktiga siffra.

**Granskat i skissen eller kvar att verifiera.** I skissen granskade jag följande:

- kontrast utifrån färgkoder (1.4.3 och delvis 1.4.11)
- att information inte bara visas med färg (1.4.1)
- rubriker och ledtexter (2.4.6)
- etiketter (3.3.2)
- placering och läsordning

Följande kräver en fungerande prototyp och test med användare:

- tangentbord och fokusordning
- att fokus återgår när en panel stängs
- att panelerna går att stänga utan att dra
- textförstoring
- skärmläsare
- om begränsningen faktiskt uppfattas

Jag drar därför ingen slutsats om att skissen uppfyller WCAG eller följer lagar och regler.

## 6. Slutsats och nästa steg

Projektet lärde mig att AI:s värde i design beror på hur väl jag kan kontrollera det AI säger. AI var snabb på att föreslå teman, idéer och granskningar. Men AI räknade också med fel urval, slog ihop två olika hinder, påstod att det saknades data om språk och behandlade ett exempelvärde som verkligt. Varje gång var det min jämförelse med källan som avgjorde, oftast med enkätsvaren, skissen eller WCAG. En mer styrd prompt gjorde felen lättare att hitta men tog inte bort dem, och styrningen gjorde granskningen smalare. Projektets viktigaste beslut, bytet från R1 till R3, kom av att jag upptäckte en motsägelse i min egen matris, inte av AI:s rangordning.

Mina nästa steg är tre:

1. Testa med personer som liknar personan om de upptäcker och förstår AI-begränsningen före förklaringen, och jämföra 13,5 och 15 px.
2. Testa R3 med en medhjälpare: ändrar köparen den förifyllda frågan, och leder samtalet till egna frågor eller till köpråd? Om samtalet styr köparen behöver riktningen omarbetas.
3. Köra varje prompt minst två gånger och lägga till en instruktion om vad just personan gör eller missar i varje vy.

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
10. **Sidlängd.** Rapporttexten är cirka 2 000 ord. I Word-filen (Calibri 11 pt) blir rapporttexten drygt 4 sidor, alltså för lång. Korta först avsnitt 2 (stycket om personas och idéer) och punktlistorna i avsnitt 5.
11. **Bedömningsmatrisen i LearnPoint** fanns inte i underlaget. Stäm av rubrikerna och kontrollen nedan mot den.

## Kontroll mot bedömningsmatrisens fyra delar

*Matrisen i LearnPoint fanns inte i underlaget. Kontrollen bygger på kursplanens lärandemål och kursledarens bild ”G och VG” från v46.*

- **Kunskap (KUN1–4).** Rapporten visar hur AI användes i varje fas och var det hade fel (avsnitt 2 och 6), etiska och juridiska aspekter som skiljer designarbetet från en lanserad funktion (avsnitt 5) och WCAG-kriterier med nummer och gränsvärden (avsnitt 4 och 5). Det som kan vara tunt är att AI Act och GDPR saknar källhänvisning till kursmaterialet (se kontrollpunkt 8).
- **Färdighet (F1–5).** Rapporten visar analys med kontroll av urvalet, persona och journey map med spårbara källor, idéer med egna idéer före AI:s och prompttestet med samma underlag, kriterier som bestämdes i förväg och fel som pekas ut. För VG är det viktigt att prompterna faktiskt ligger i bilagan (kontrollpunkt 3).
- **Kompetens (KOM1–3).** Egna bedömningar syns på tre ställen: bytet från R1 till R3 med alternativ och skäl, att du rättade AI flera gånger, och att du gick emot Peer om textstorleken med personan som skäl, formulerat som ett testförslag. Det motsvarar VG-kolumnen ”Går emot, med data eller persona som skäl”.
- **Helhet.** Den röda tråden går från data via insikt, persona, HMW, riktning och skiss till granskning och nästa steg. Resultaten för hela urvalet (n = 12) och för personan (n = 4) hålls isär. Osäkerheterna står konkret i avsnitt 3, 4 och 6. Det som återstår är längden (kontrollpunkt 10).
