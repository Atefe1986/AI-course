# Talmanus – BRF_examinerande_presentation_v7

Total tid: cirka 6:30 (mål 5–7 minuter). Samma text finns i talaranteckningarna i PowerPoint.

| Bild | Rubrik | Tid | Löpande |
|---|---|---|---|
| 1 | Titel | 0:10 | 0:10 |
| 2 | 1. Syfte och research | 0:40 | 0:50 |
| 3 | 2. Insikt och designproblem | 0:45 | 1:35 |
| 4 | 3. Idéer och val av R3 | 0:45 | 2:20 |
| 5 | 4. Första skissen: fråga en människa | 0:40 | 3:00 |
| 6 | 5. Utökad design: frågelista och Fråga AI | 0:45 | 3:45 |
| 7 | 6. Efter tillgänglighetsgranskningen i v45 | 1:00 | 4:45 |
| 8 | 7. Prompttestet i v46 | 1:00 | 5:45 |
| 9 | 8. Lärdomar, ansvar och nästa steg | 0:45 | 6:30 |

---

## Bild 1 – Titel (0:10)
- Hej, jag heter Atefeh Etemadipour. Mitt projekt handlar om att förstå föreningens ekonomi inför ett bostadsrättsköp.

## Bild 2 – 1. Syfte och research (0:40)
- Researchfrågan: Hur bedömer köpare föreningens ekonomi, och var brister förståelsen?
- Jag gjorde en enkät i Google Forms och delade den i mitt nätverk. 17 personer svarade. Fem var inte behöriga, så jag analyserade 12 svar.
- Jag tematiserade först själv. Miro AI räknade med alla 17 och slog ihop frågan om ekonomin med frågan om språket. Jag rättade urvalet och höll isär frågorna.

## Bild 3 – 2. Insikt och designproblem (0:45)
- 8 av 12 tyckte att ekonomin var svår och 6 av 12 att svenskan var svår. Det är upplevd svårighet. Enkäten frågade inte vilka begrepp som var svåra.
- Personan bygger på P1, P3, P5 och P13. Att alla fyra har båda hindren följer av mitt urval. Det är inget fynd.
- Det som stack ut var Q9: P1 och P13 frågade någon. P3 gick vidare utan att få klarhet.
- Claude påstod att data om språk saknades, men Q12 fanns.
- HMW: Hur kan vi hjälpa köpare att se vad i föreningens ekonomi de vill veta mer om?

## Bild 4 – 3. Idéer och val av R3 (0:45)
- Jag skrev sju egna idéer först. Claude breddade till 34 förslag i fem riktningar.
- Kriterierna valde jag före jämförelsen. Skala 0–2.
- Peer, en AI-baserad granskare, såg att min poäng för R1 inte stämde med min motivering. Jag ändrade till VET INTE. Då fick R1, R3 och R4 alla 4 av 6.
- Jag valde R3 eftersom den bygger på något personan redan gör: P1 och P13 frågade någon. Två personer är ett skäl att pröva, inte ett bevis.

## Bild 5 – 4. Första skissen (0:40) – NY
- Efter valet av R3 skissade jag flödet med Claude. Min allra första version hade två vyer. Här visar jag version 2 med fyra vyer.
- Köparen trycker på begreppet, väljer Förbered en fråga, ändrar den förifyllda frågan och kopierar den. Sedan väljer köparen själv vem hen skickar frågan till.
- Syftet är att göra det lättare att be en människa om hjälp. Skissen ger inget svar. 9 500 kr/m² är ett exempelvärde.
- Claude lade till detaljer, till exempel bildytan. De kontrollerade jag.

## Bild 6 – 5. Utökad design (0:45) – NY
- I version 3 byggde jag ut flödet med två saker.
- **Min frågelista:** köparen kan spara flera frågor och kopiera alla på en gång, för att ta med dem till någon som kan hjälpa.
- **Fråga AI:** ett valfritt sidospår som förklarar begreppet. P1 och P13 använde AI (Q9), men enkäten visar inte att köpare vill ha en AI-funktion. Redan i v44 skrev jag att en AI-variant måste bedömas separat. Därför är det en **designhypotes**.
- Claude lade till exempeltexter som jag märkte som saker att kontrollera.

## Bild 7 – 6. Efter tillgänglighetsgranskningen i v45 (1:00) – omgjord
- Jag granskade version 3 mot fem WCAG-kriterier tillsammans med Claude. Claude gav tre fynd. Jag bestämde själv vilka ändringar jag gjorde. Det blev version 4. Grå streckad ram = före, grön ram = efter.
- **Knapp vid nyckeltalet:** förut var ingången bara ett understruket begrepp. Nu står Förbered en fråga direkt under nyckeltalet. Claude föreslog ”Vad betyder det? Ställ en fråga”. Jag valde Förbered en fråga.
- **Instruktion före kopiering:** förut kom instruktionen efter kopieringen. Nu står den ovanför knappen. Det är själva poängen med R3.
- **AI-notisen först:** kontrasten var 11,4:1, så den räckte. Men notisen låg efter förklaringen och kunde missas. Jag flyttade den. Det är placering, inte kontrast.
- **Krysset (Peer) är inte genomfört.** Panelerna saknade en synlig stängknapp. Peer påpekade att det var olöst. Det ska testas: går panelen att stänga utan att dra, och går fokus tillbaka?
- Allt detta är ändringar i en skiss. Inget är testat med användare.

## Bild 8 – 7. Prompttestet i v46 (1:00)
- Tre prompter, samma skiss och modell, separata chattar. 0–2 poäng på tre kriterier som jag valde före testet.
- AI-fel: svar 2 skrev ”Den här föreningen har 9 500 kr/m²” – men det är ett exempelvärde.
- Jag valde svar 3, 5 av 6. Vi tolkade 1.4.1 olika.
- Från svar 2: köparen måste kunna ändra frågan på svenska. Testet är litet.

## Bild 9 – 8. Lärdomar, ansvar och nästa steg (0:45)
- AI gav fart, men felen såg rimliga ut. Varje gång avgjorde min jämförelse med källan.
- En AI-förklaring får inte tas för ett omdöme om föreningen eller ett köpråd. Därför står notisen först.
- Jag har granskat skissen men inte testat den.
- Nästa steg: testa med målgruppen – ser de notisen, söker de fortfarande hjälp hos en människa, räcker 13,5 px, och går panelerna att stänga utan att dra? Tack!

---

## Att kontrollera före presentationen

1. **Vilken är ”den första skissen”?** På Miro är *Version 1 – Två mobilvyer* den allra första (nyckeltal + knapp → fråga att kopiera). Flödet du beskrev (öppna ett begrepp → förbered/ändra → kopiera → skicka) är *Version 2 – Fyra mobilvyer*. Bild 5 visar version 2. Version 1 nämns bara muntligt.
2. **Skälet för frågelistan** står bara i din prompt till version 3 (”spara flera frågor … ta med sina frågor till någon som kan hjälpa till”). Jag hittade ingen separat motivering på Miro.
3. **Skälet för Fråga AI** finns i din v44-text: ”Jag överväger även en variant med en AI-assistent. Den behöver bedömas separat.” Plus Q9 (P1 och P13 använde AI).
4. **Vem bidrog med stängknappen?** Att stängknapp saknades skrev Claude först i granskningen (”Separata observationer”, 2.5.7). Peers granskning på Miro säger att stängknappen fortfarande är öppen. Bilderna ”Version 4 med förslag från Peer” hittade jag inte längre på Miro – de finns bara som filer (`wireframe_R3_version4_peer*.png`).
5. **Version 2 hade en Stäng-knapp** i panelen, men den försvann i version 3. Det kan vara bra att veta om någon frågar.
6. **Numreringen av de tre ändringarna skiljer sig mellan bilderna.** På din Miro-bild är 1 = AI-notis, 2 = knapp, 3 = instruktion. I `wireframe_R3_version4_peer_andringar.png` är 1 = knapp, 2 = instruktion, 3 = AI-notis. På bild 7 står namn i stället för nummer.
7. Rubriken ”Prompt Testet” är rättad till ”Prompttestet”.
