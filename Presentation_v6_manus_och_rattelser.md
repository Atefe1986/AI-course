# Presentation v6 – manus, rättelser och öppna frågor

Filer: `Downloads\BRF_examinerande_presentation_v6.pptx` och `.pdf`. Talpunkterna nedan finns också i anteckningarna till varje bild.

**Tid:** 0:50 + 1:00 + 1:00 + 1:10 + 1:05 + 0:55 = **6:00** i lugnt tempo med pauser.

**Läsanvisning:** det som står under **Genomfört** finns redan i projektet. Det som står under **Att testa** eller **Hypotes** är framtida arbete.

---

## Del 1. Manus per bild

### Bild 1 – Att förstå föreningens ekonomi inför bostadsköp (0:50)
- Hej, jag heter Atefeh Etemadipour. Mitt projekt handlar om att förstå föreningens ekonomi inför ett bostadsrättsköp.
- Researchfrågan: Hur bedömer köpare föreningens ekonomi, och var brister förståelsen?
- Jag gjorde en enkät i Google Forms. ChatGPT gav förslag på frågor som jag bearbetade, och jag delade enkäten i mitt nätverk.
- 17 personer svarade. Den första frågan visade om de var behöriga: att de hade köpt en bostadsrätt i Sverige de senaste två åren eller undersökte ett köp. Fem uppfyllde inte det (P4, P6, P7, P9 och P12), så jag analyserade 12 svar. *(Formuleringen ska bekräftas, se Del 3, fråga 1.)*
- Miro AI räknade med alla 17 och slog ihop frågan om ekonomin med frågan om språket. Jag rättade urvalet och höll isär frågorna.

### Bild 2 – Insikt och designproblem (1:00)
- Bland alla 12 behöriga tyckte 8 att den ekonomiska informationen var svår och 6 att svenskan var svår. Det är upplevd svårighet. Enkäten frågade inte vilka begrepp som var svåra.
- Personan bygger på 4 av de 12: P1, P3, P5 och P13. Att alla fyra har båda hindren följer av mitt urval. Det är inget fynd i sig.
- Beteendet i Q9 stack ut: P1 och P13 frågade någon annan när något var oklart. P3 gick vidare utan att få klarhet.
- Claude påstod att det saknades data om språk, men Q12 fanns.
- Det ledde till HMW-frågan: Hur skulle vi kunna hjälpa köpare att se vad i föreningens ekonomi de vill veta mer om innan de går vidare?

### Bild 3 – Idéer och val av R3 (1:00)
- Jag skrev sju egna idéer först (processloggen v43). Sedan breddade Claude idéfältet, och det blev 34 förslag i fem riktningar.
- Kriterierna valde jag före jämförelsen: synliggör det oklara, begripligt för personan och möjligt att prototypa och testa, med skalan 0–2.
- Först valde jag R1. Claude argumenterade mot R1, beskrev den som en ensam aktivitet och lyfte R3. Peer, en AI-baserad granskare, pekade på att min poäng för R1:s begriplighet inte stämde med min egen motivering. Jag ändrade poängen till VET INTE.
- VET INTE räknas som 0 i summan. Det betyder att underlaget inte räcker, inte att R1 är dålig. Efter rättelsen fick R1, R3 och R4 alla 4 av 6.
- Jag valde att pröva **R3 – Förstå och hitta frågor tillsammans**. R1 kräver att köparen formulerar sig på ett svårt språk. R3 bygger på något som personan redan gör. Det stöds bara av två personer, så det är ett skäl att pröva R3, inte ett bevis.

### Bild 4 – Skissen och mitt beslut i v45 (1:10)
- Kärnan i R3 är vägen till en människa: (1) Förbered en fråga vid nyckeltalet, (2) ändra och spara den förifyllda frågan, (3) kopiera frågelistan till någon som kan hjälpa.
- Nyckeltalet skuld per kvadratmeter är mitt eget exempel. Det kommer inte från enkäten.
- (4) Fråga AI är ett valfritt sidospår. P1 och P13 använde AI när något var oklart (Q9), men enkäten visar inte att köpare vill ha en AI-funktion. **Hypotes.**
- **Genomfört (v45):** Claude räknade fram kontrasten på notisen om AI-svarets begränsning till 11,375:1. Jag bedömde att notisen ändå kunde missas eftersom den låg efter förklaringen, så jag flyttade den före förklaringen.
- **Hypotes:** att personan läser långsamt och kan sluta läsa före slutet. Enkäten mätte bara upplevd svårighet.
- **Att testa:** ser köparen notisen först, och söker hen fortfarande hjälp hos en människa efter AI-svaret?

### Bild 5 – Prompttestet i v46 (1:05)
- Samma skiss och samma modell i separata chattar. Bara prompten ändrades: först vag, sedan med roll, mål och underlag, och sist med fem WCAG-kriterier och självkritik.
- Bedömningskriterierna valde jag före testet, med 0–2 poäng per kriterium: 1) stöd i skissen, 2) korrekt koppling till WCAG, 3) tydlighet om osäkerhet.
- **AI-fel:** svar 2 föreslog att AI-svaret skulle börja med ”Den här föreningen har 9 500 kr/m²”. I skissen är värdet märkt Exempelvärde.
- Jag valde svar 3 (5/6) eftersom varje rad hade kriterium, vy och element.
- **Tolkningsskillnad, inte AI-fel:** svar 3 såg understrykningen men skrev att 1.4.1 inte går att bedöma förrän färg har lagts till. Det följer min egen instruktion. Jag menar att kriteriet går att granska delvis redan nu.
- Från svar 2 tog jag med mig att köparen måste kunna ändra frågan på svenska.

### Bild 6 – Lärdomar, ansvar och nästa steg (0:55)
- AI gav fart och beräkningar som jag kunde kontrollera, men felen såg rimliga ut. Det var min jämförelse med källan som avgjorde.
- **Ansvar:** AI-svaret får inte tas för ett omdöme om föreningen eller ett köpråd, och det får inte ersätta mänsklig hjälp.
- Peer, en AI-baserad granskare, föreslog att notisen skulle ha 15 px. Jag behöll 13,5 px tills vidare och prioriterade placeringen.
- **Att testa:** ser köparen notisen först, söker hen fortfarande hjälp efter AI-svaret, räcker 13,5 px eller behövs 15 px, och hjälper frågelistan köparen att formulera egna frågor?

---

## Del 2. Rättelser i rapporten (v47) och bilagorna

### Vad jag kontrollerade och hittade
| Peers punkt | Vad underlaget visar |
|---|---|
| Urval | Processloggen v40 säger att behörigheten kontrollerades mot Q1. Fem uteslöts: P4, P6, P7, P9 och P12. Exakt ordalydelse för Q1 finns inte i mitt underlag. |
| Svåra begrepp | Personan (delredovisningen v43) anger *Saknas data: … vilka ekonomiska begrepp som var svåra*. Underlaget stöder bara upplevd svårighet. |
| Q9 för alla 12 | Bara persona-värden finns: Frågade någon P1 och P13, Använde AI P1 och P13, Sökte vidare P1 och P5, Gick vidare olöst P3. Antal för alla 12 saknas. |
| Namnet på R3 | Matrisen (v44) använder ”Förstå och hitta frågor tillsammans”. ”Andra personer hjälper” dyker upp från v45. **Vald etikett:** R3 – Förstå och hitta frågor tillsammans. |
| Vem som hittade felet i R1:s poäng | Processloggen v44: *”Peer uppmärksammade motsägelser i R1–K2”* och *”AI:s motargument och Peer hjälpte mig att upptäcka motsägelser”*. Claude argumenterade mot R1 och lyfte R3. Beslutet var mitt. |
| Svar 3 och 1.4.1 | Svar 3 skriver *Länkarna är understrukna* och sedan *AI ser inget ställe där information bara visas med färg. Men det går inte att bedöma förrän färg har lagts till.* Iakttagelsen var rätt. Skillnaden ligger i slutsatsen, och den följer instruktionen i prompt 3. Det är alltså inget AI-fel. |
| Två prompt 3 i bilaga 2 | **Blå** (sid 8–10): ”Agera som UX-granskare …”, fil `wireframe_R3_fragelista 2.svg`, svar med beräknade kontrastvärden. **Grön** (sid 10–11): ”Agera som tillgänglighetsgranskare … Version 3 …”, svaret har *inga kontrastvärden* och skriver att 1.4.1 *kan inte bedömas*. Poängtabellen (sid 12) beskriver svar 3 som att det *redovisar hur kontrastvärdena beräknades* och att kopiering ligger *utanför 3.3.2*. Det stämmer bara med det **blå** svaret. Det gröna liknar granskningen i v45 (processloggen v45: *Claude skrev att användning av färg inte gick att bedöma i gråskaleskissen*). |
| ”Kördes en gång” | Processloggen säger *en prompt i taget i separata chattar*. Hur många gånger varje prompt kördes står inte. |

### Text att ersätta i rapporten

**Avsnitt 2, mening om urvalet**
Ersätt *”Av 17 svar uppfyllde 12 urvalskriteriet.”* med:
> Av 17 svar uppfyllde 12 urvalskriteriet i fråga 1: att ha köpt en bostadsrätt i Sverige de senaste två åren eller att undersöka ett köp. Fem svar (P4, P6, P7, P9 och P12) uppfyllde inte kriteriet och ingick inte i analysen.

*(Justera kriteriets ordalydelse efter enkätens fråga 1.)*

**Avsnitt 2, mening om Peer och Claude**
Ersätt *”Jag använde Claude för att utmana mitt första val och tog in återkoppling från den AI-baserade granskaren Peer.”* med:
> Jag lät Claude argumentera mot mitt första val. Claude beskrev R1 som en ensam aktivitet och lyfte R3. Den AI-baserade granskaren Peer pekade på att min poäng för R1:s begriplighet inte stämde med min egen motivering.

**Avsnitt 3, första stycket, sista meningarna**
Ersätt *”Urvalet var litet … mätte upplevd svårighet.”* med:
> Siffrorna 8 av 12 och 6 av 12 gäller alla behöriga. Uppgifterna om båda hindren och om Q9 gäller de fyra deltagarna bakom personan. Enkäten mätte upplevd svårighet och frågade inte vilka ekonomiska begrepp som var svåra. Urvalet var litet och rekryterades via mitt nätverk.

**Avsnitt 3, andra stycket (valet av R3)**
Ersätt från *”När jag ändrade bedömningen …”* till styckets slut med:
> När jag ändrade bedömningen till VET INTE fick R1, R3 och R4 alla 4 av 6 poäng. VET INTE räknas som 0 i summan, men betyder att underlaget inte räcker, inte att riktningen är svag. Matrisen gav därför inget entydigt val. R4 fick bara 1 poäng på att synliggöra det oklara, eftersom den gör uppgifter lättare att jämföra utan att visa vad köparen inte förstår. Jag valde att pröva R3, Förstå och hitta frågor tillsammans, eftersom den bygger på ett beteende i enkäten: P1 och P13 i personan frågade någon annan när något var oklart. Underlaget är två personer, så valet är ett skäl att pröva riktningen och inget bevis för att den fungerar. Den förifyllda frågan minskar kravet på att formulera sig från början.

**Avsnitt 3, tredje stycket (skissen)**
Ersätt *”Funktionen ”Fråga AI” ger en tänkt begreppsförklaring. Information om dess begränsning visas före förklaringen (bilaga 3).”* med:
> Huvudvägen i skissen leder till en människa: från nyckeltalet till en förifylld fråga, frågelistan och ett meddelande till någon som kan hjälpa. ”Fråga AI” är ett valfritt sidospår som ger en tänkt begreppsförklaring. Två av fyra i personan använde AI när något var oklart (Q9), men enkäten visar inte att köpare efterfrågar en AI-funktion. Funktionen är därför en designhypotes. Notisen om AI-svarets begränsning visas före förklaringen (bilaga 3).

**Avsnitt 4, första stycket (svar 3)**
Ersätt *”Jag korrigerade ändå två punkter, bland annat påståendet att färganvändningen inte gick att granska i gråskaleskissen. Understrukna länkar och bekräftelser i text gick att se redan där.”* med:
> Svar 3 noterade att länkarna är understrukna, men drog slutsatsen att 1.4.1 inte går att bedöma förrän färg har lagts till. Den försiktiga slutsatsen följer min instruktion att aldrig skriva att ett kriterium är uppfyllt utifrån skissen. Jag gör en annan tolkning: understrykningar och bekräftelser i text går att granska delvis redan i gråskaleskissen. Jag ifrågasatte också förslaget att använda ”Tillbaka till min fråga” som förebild för en stängknapp, eftersom den knappen gör något annat.

**Avsnitt 4, andra stycket, sista meningarna**
Ersätt *”Resultaten gäller … vid upprepning.”* med:
> Resultaten gäller de svar som jag poängsatte. Jag har inte dokumenterat upprepade körningar, så testet ger begränsat stöd för hur stabil skillnaden mellan prompterna är.

*(Ändra till ”Varje prompt kördes en gång” bara om du kan bekräfta det.)*

**Avsnitt 4, stycket om Peer**
Ersätt *”Peer föreslog …”* med:
> Den AI-baserade granskaren Peer föreslog att notisen om AI-svarets begränsning skulle ökas från 13,5 till 15 px. Jag behöll 13,5 px tills vidare och prioriterade placeringen. Läsbarheten vill jag undersöka genom att låta personer i målgruppen jämföra båda storlekarna.

**Avsnitt 5, mening om placeringen**
Ersätt *”Jag placerade AI-begränsningen före förklaringen eftersom personan läser svenska långsamt och kan avbryta innan textens slut.”* med:
> Jag placerade notisen om AI-svarets begränsning före förklaringen. Min hypotes är att en köpare som tycker att svenskan är svår kan avbryta innan texten tar slut, men enkäten mätte bara upplevd svårighet och inte läsbeteende. En annan risk är att en AI-förklaring får köparen att känna sig tillräckligt trygg för att sluta söka hjälp hos en människa. Båda frågorna behöver testas med målgruppen.

**Avsnitt 6, nästa steg**
Lägg till efter *”… ser och förstår AI-begränsningen,”*:
> om köparen fortfarande söker hjälp hos en människa efter AI-svaret,

**Genom hela rapporten**
- Byt ”Andra personer hjälper” mot ”Förstå och hitta frågor tillsammans”, eller skriv första gången: *R3, Förstå och hitta frågor tillsammans (i v45 kallad ”Andra personer hjälper”)*.
- Byt ”rutan” mot ”notisen om AI-svarets begränsning”.

### Bildtexter i bilagorna
- **Bilaga 2, sid 8 (blå):** *Prompt 3 i prompttestet v46 och Claudes svar (svar 3). Fil: wireframe_R3_fragelista 2.svg. Det här är svaret som poängsattes i tabellen på sid 12.*
- **Bilaga 2, sid 10 (grön):** *Tillgänglighetsgranskning av version 3 med en annan prompt [ange datum/vecka]. Den ingår inte i poängtabellen.* Om den hör till v45 kan den flyttas till bilaga 3 eller märkas ”v45”.
- **Bilaga 2, sid 12 (poängtabell):** *Mina poäng 0–2 per kriterium: stöd i skissen, korrekt koppling till WCAG och tydlighet om osäkerhet. Svar 3 avser det blå svaret.*
- **Bilaga 4:** *Jämförelsematris (v44). VET INTE räknas som 0 i summan och betyder att underlaget inte räcker.*

---

## Del 3. Öppna frågor som du behöver bekräfta
1. **Ordalydelsen i enkätens fråga 1:** Vad räknades exakt som behörig? Jag har skrivit ”köpt bostadsrätt i Sverige de senaste två åren eller undersöker ett köp”, utifrån processloggen och personan.
2. **Q9 för alla 12:** Hur många av de 12 frågade någon annan? Bara P1 och P13 i personan är dokumenterade.
3. **Den gröna prompt 3 i bilaga 2:** Är den granskningen från v45? Vilken vecka och vilket datum kördes den?
4. **Antal körningar:** Kördes varje prompt exakt en gång i v46?
5. **Skälet till ”Fråga AI”:** Finns ett dokumenterat skäl, utöver att P1 och P13 använde AI enligt Q9? Annars står funktionen kvar som hypotes.
6. **Persona-uppgiften ”Använde AI: P1, P13”:** Stämmer den mot rådata för Q9?
