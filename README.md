# Orgelblad

**Open de website: [wmotte.github.io/orgelblad](https://wmotte.github.io/orgelblad/)**

[![Orgelblad op een computer en een telefoon, in de lichte en de donkere weergave](docs/orgelblad.png)](https://wmotte.github.io/orgelblad/)

Orgelblad transcribeert een opname van orgelspel naar bladmuziek. Selecteer een geluidsbestand, laat de browser de noten bepalen, en beluister, corrigeer, print en bewaar de partituur.

Je kunt Orgelblad op twee manieren gebruiken:

- **Direct online**, via [wmotte.github.io/orgelblad](https://wmotte.github.io/orgelblad/). Je hoeft niets te installeren en een account is niet nodig.
- **Lokaal**, door de website [als één bestand te downloaden](#offline-gebruiken). Daarna werkt alles ook zonder internet.

In beide gevallen doet je eigen browser het rekenwerk. **Je opname wordt nergens naartoe gestuurd en de website slaat je opname en partituur niet op.** Sluit of ververs je de pagina, dan is je partituur weg. Bewaar haar dus eerst.

## Zo werkt het

1. Open de website of het gedownloade bestand.
2. Klik op **Kies een opname**, of sleep een bestand naar de webpagina. Mp3, wav, ogg, mp4 en MIDI (`.mid`/`.midi`) zijn mogelijk, maximaal 250 MB en 30 minuten lang.
3. Wacht totdat de partituur getoond wordt. Luister naar **Opname** en **Partituur** en beoordeel wat goed en wat minder goed is gelukt. Bij een MIDI-bestand kun je bovendien zelf de teleenheid en het pedaalkanaal kiezen.

Heb je geen geschikte opname ter beschikking? Je kunt met **Probeer een voorbeeld** kiezen uit drie orgelfragmenten en een MIDI-bestand (*In dir ist Freude*, BWV 615).

Getest in Chrome op een computer. Andere browsers, en gebruik op telefoons en tablets, zijn niet apart getest.

## Wat je met de partituur kunt doen

- **Luisteren.** Klik op een maat om van daar af te beginnen. Standaard trekt het koororgel automatisch de registers mee die Orgelblad in de opname hoort; met een klik op een register kies je zelf een vaste registratie.
- **Registersuggesties.** Bij geluidsopnamen zet Orgelblad een voorstel voor de registratie rechts van de tempo-aanduiding (en bij wisselingen). Met **Registers in de partituur** zet je dit aan of uit, ook voor print en MusicXML.
- **Noten corrigeren.** Breng de muis boven een maat en klik op het potlood linksboven. Je kunt noten verslepen, verlengen of verkorten, toevoegen en weghalen.
- **Twijfelachtige noten beoordelen.** De oranje noten zijn plaatsen waar het programma minder zeker van is. Wijs zo’n noot aan om te zien hoe duidelijk de betreffende toon in de opname te horen is.
- **Maatsoort bepalen.** Kies een vaste maatsoort, of deel aparte maten anders in.
- **Bewaren.** Print de partituur, sla op als pdf, of exporteer als MusicXML om in een notatieprogramma, zoals MuseScore, verder te bewerken.
- **Later verder werken.** Klik onder **Noten controleren** op **Sessie opslaan** om een JSON-bestand met je aanpassingen te downloaden. Wil je verder, zet dan dezelfde opname opnieuw om en kies dat bestand met **Sessie openen**. De opname zelf zit er niet in, dus bewaar die ook. Een sessie werkt mogelijk niet meer na een nieuwe versie van Orgelblad; exporteer daarom ook de MusicXML.

## Hoe goed is het nu?

| Gemeten op 31 december 2026 | Score |
|---|---:|
| Toonhoogte en begin van de noot (10 ontwikkeldelen) | **86,1%** *(herkende vorm 89,4%, vrij 78,5%)* |
| Noot in alle onderdelen juist genoteerd (toon, begin, duur, balk en maatplaats) | **70,4%** *(herkende vorm 78,4%, vrij 51,8%)* |
| Tempo op 53 ongeziene vrije opnamen | **85,5%** *(tellen 95,0%)* |
| Automatische registratie (54 gesimuleerde orgelfragmenten, ongezien orgel) | **64,6–68,6%** *(vaste stand 8′ 4′: 37,2–41,4%)* |

De eerste score (F1) houdt ook rekening met ontbrekende en ten onrechte toegevoegde noten. Bij de tweede score moet ook de rest van de notatie juist zijn, dus notenlengte, balk, plaats in de maat enzovoort. Het streefcijfer voor de eerste score is 95%.

De scores zijn bepaald aan de hand van opnamen waarmee tijdens de ontwikkeling is gewerkt. Uiteindelijk zal een score worden bepaald met behulp van daarvoor achtergehouden opnamen. **De score voor jouw opname kan daarom lager uitkomen.** Verwacht een eerste transcriptie die je zelf nog moet nakijken.

## Hoe is Orgelblad getraind?

De herkenner leerde van simulaties. Daarvoor zijn MIDI-bestanden afgespeeld op virtuele orgels (zoals die van Hauptwerk en GrandOrgue). Elke toon komt uit een opname van een echte orgelpijp en van zo’n simulatie is bekend welke noot wanneer klinkt.

## Offline gebruiken

Klik op het beginscherm, bovenaan de pagina, op **Je opname blijft op je apparaat**, en daarna op **Orgelblad downloaden**. Open het HTML-bestand daarna in je browser.

## Over deze repository

De website staat in [`docs/index.html`](docs/index.html). Een nieuwe versie van Orgelblad zal dit bestand vervangen.

## Licentie

Orgelblad is vrijgegeven onder de licentie [Creative Commons Naamsvermelding-NietCommercieel 4.0 Internationaal](https://creativecommons.org/licenses/by-nc/4.0/deed.nl) (CC BY-NC 4.0). Dit betekent dat je de website mag gebruiken, kopiëren, verspreiden en aanpassen, mits niet voor commerciële doeleinden. Geef daarbij aan dat het van Orgelblad afkomstig is, met een verwijzing naar deze repository en naar de licentie, en beschrijf je wijzigingen. Zie [LICENSE](LICENSE) voor de volledige tekst van de licentie.

Onderdelen van anderen vallen onder hun eigen licentie:

| Onderdeel | Licentie |
|---|---|
| Orgelklank | [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) |
| Model waarvan de herkenner heeft geleerd | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) |
| OpenSheetMusicDisplay | BSD-3-Clause |
| Mediabunny (haalt het geluid uit een mp4-bestand) | [MPL 2.0](https://www.mozilla.org/MPL/2.0/) |
| MIDI-voorbeeld *In dir ist Freude* (BWV 615, Andrew Maguire, SCPOP-archief) | Niet voor commercieel gebruik (met toestemming opgenomen) |

De bronnen van de orgelklank en van het model worden onderaan de website genoemd. De licenties van de verschillende programmabibliotheken staan in het HTML-bestand.
