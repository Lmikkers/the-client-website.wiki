## Test met Mees
Op locatie Spatwater, Meteorenweg 280

Ik heb mijn website voor b-RAIN aan Mees gepresenteerd, daarbij heb verteld hoe ver ik ben, wat ik nog wil aanpassen en de website doorlopen. Op het eind heb ik nog een paar belangrijke dingen gevraagd wat hij wilt zien op de website en wat ik kan verbeteren, onder de foto zie je de feedback.
  

> Tot zover de landingspagina voor b-RAIN, aan Mees (de opdrachtgever) gepresenteerd_

<img width="500" src="https://github.com/Lmikkers/the-client-website/assets/94455811/56ae2a44-e7fe-4251-95ea-f5fdcb9ceb0a">


**Feedback van Mees:**
- Minder tekst meer afbeeldingen en iconen
- Header: Slider met links probleem en rechts oplossing
   - Probleem: laten zien wateroverlast, riool overstroomt en watervervuiling
   - Oplossing: regen wordt opgeslagen in ton, wanneer vol melding app, legen en daardoor geen wateroverlast en efficient gebruikt van water
- Met de 4 cirkels, idee om daarmee kort met een icoontje de doelen van b-RAIN neer te zetten


**Waar ik mee verder ga de komende 3 weken:**
- Met het maken van de header slider
- Responsive maken van de website
- Mobiel menu 
- Content verbeteren > Mees levert de precieze content wat erop moet komen
- Illustraties maken voor site


***

## All Human - WCAG Audit

### Lighthouse test
<img width="750" alt="Scherm­afbeelding 2023-10-16 om 11 49 39" src="https://github.com/Lmikkers/the-client-website/assets/94455811/d98dcbff-fc4a-4111-a78d-0871ae3cce1c">

[https://www.mhclelystad.nl/](https://www.mhclelystad.nl/)

***Belangrijkste bevindingen***

* De images hebben geen alt tekst
  * `<img alt="tekst over de afbeelding">`
* De links hebben geen herkenbare naam
  * Dit zou ik oplossen door de linkjes een naam te geven die daarbij hoor en geen lees meer bv te gebruiken.
* Select elementen hebben geen gekoppelde label
  * Dit gaat in dit geval over de formulieren `<form>`, deze zou ik dan een `<form name="">` geven.
* De Headers zijn niet in aflopende volgorde
  * Dit zou ik oplossen door ze op goeie volgorde neer te zetten: h1, h2, h3, h4, h5

* Contrastverhouding is niet voldoende
  * Zie afbeelding hieronder, daar zie je een voorbeeld van het contrast dat het niet goed te lezen is. Je zou hier bijvoorbeeld de tekst kleur zwart kunnen maken of de rode kleur donkerder maken, zodat het contrast hoger wordt. Dit zou je dan later ook bij element inspecteren kunnen checken of het contrast voldoende is.

<img width="500" alt="image" src="https://github.com/Lmikkers/the-client-website/assets/94455811/0aa46e3b-8b6d-40f4-a19e-f1f5259576ac">

### Hand test
**Keyboard**

Ik heb door de website met de hand gelopen, tabs door de pagina. Het werk alleen niet soepel, omdat er een slider in zit waardoor je daar eerst doorheen moet om verder te komen. En je ziet niet gelijk dat je het selecteert want het gaat dan met de automatische slider buiten beeld.

<img width="500" alt="image" src="https://github.com/Lmikkers/the-client-website/assets/94455811/9ba7293b-0dc8-4807-94f2-d5401ea0b4e1">
 
### Screenreader
Ik ben met de screenreader van apple (voice over) er door heen gegaan, dit zijn de volgende punten die mij opvielen:

* De afbeeldingen hebben geen naam, dus zou niet weten wat voor afbeeldingen het zijn > ongeladen afbeelding krijg ik te horen, of een rare link
* Menu heeft heel veel sub-items waardoor je veel items hoort en dat dan verwarrend wordt
* De linkjes hebben geen goeie naam, die er bij past
* De slider op de pagina, daardoor loopt de screenreader een beetje vast hij herhaald hem steeds waardoor je niet vanzelf naar beneden gaat,

### Interactive elements en headings and landmarks
**Interactive elements**

Ik heb de site doorgelopen op de interactieve elementen, zoals buttons en links. Hierbij heb ik gekeken naar of de buttons en links zich onderscheiden en daardoor opvallen. 
* De linkjes en buttons vallen op

Daarna heb ik gekeken naar focus en de hover state, of dit ook opvalt. Ze veranderen allemaal behalve de socialmedia buttons, die krijgen wel een `:hover{ cursor:pointer}` maar veranderd verder niet van kleur, zie foto hieronder.


<img width="500" alt="image" src="https://github.com/Lmikkers/the-client-website/assets/94455811/171c1707-ff8a-47d9-81e6-e0006fbb8c0f">


**headings and landmarks**

**De headings** hebben allemaal een span, voorbeeld: `<h1 class="text-align-center"><span style="font-weight: bold; color: rgb(255, 255, 255);">MHC Lelystad</span></h1>` met een inline style, dit is geen goeie manier, dit kun je beter via style.css doen. Verder staan ze ook niet op chronologische volgorde, dit kan ook veranderd worden. Zo kunnen ze de pagina beter lezen bv met een screenreader.

De website maakt _geen_ gebruik van **landmarks**, zoals header, main en footer. Maar gebruikt divs. Als de website de divs vervangt door landmarks, kan een screenreader springen naar een landmark en dat werkt een stuk fijner.

