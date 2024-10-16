## Deze website heb ik getest: [Pathé](https://www.pathe.nl/)

## Lighthouse test

### Resultaat

<img width="800" alt="image" src="https://github.com/user-attachments/assets/f4457326-b06e-4108-bbf5-cd74a57b34e4">

### Problemen 

<img width="500" alt="image" src="https://github.com/user-attachments/assets/fabc18cf-f271-407f-bdac-f7274690c5e2">

| Problemen: Names and labels | Uitleg in eigen woorden| Oplossen in code
| ---------------- | ---------------- | ---------------- |  
| Image elements do not have `alt` attributes | Er zijn een aantal afbeeldingen die geen alternatieve tekst hebben wanneer de afbeelding niet laadt of wanneer iemand gebruik maakt van een screenreader wordt dit niet voorgelezen en alleen een lange link tekst | Voeg aan de `img` tag een `alt` element toe met een beschrijving van de afbeelding. Wanneer dit om een filler afbeelding gaan, met alleen een visuele functie, stel de `alt` tag dan in op `null`; dus `alt=""` |
| Links do not have a discernible name | Er zijn links die geen duidelijk, waarneembare naam hebben | Geef de link een duidelijk naam, bij voorkeur beschrijf wat de link doet |

| Best practices | Uitleg in eigen woorden | Oplossen in code |
| ---------------- | ---------------- | ---------------- |  
| `user-scalable="no"` is used in the `meta name="viewport"` element or the `maximum-scale` attribute is less than 5. | De functie om in te zoomen is uitgezet en dit is niet prettig voor gebruikers die afhankelijk zijn om in te kunnen zoomen | Stel in: `user-scalable="yes"` en zorg dat de content van de pagina mee schaalt |

### Goede uitkomsten 

| Onderdeel | Uitleg |
| ---------------- | ---------------- | 
| [aria-*] attributes match their roles | de gebruikte `aria` attributen zijn op de juiste manier toegepast, wanneer dit niet wordt gedaan, wordt de semantiek van de website aangetast en is het minder toegankelijk |
| [aria-hidden="true"] is not present on the document <body> | content van een element met `aria-hidden="true"` wordt niet voorgelezen door een screen reader en hier moet dus geen content onder staan waarop interactie uitgevoerd kan/moet worden, want een deel van de gebruikers weet dit dan niet |
| [role]s have all required [aria-*] attributes | Rollen hebben alle vereiste ARIA-attributen om de toegankelijkheid voor gebruikers met assistieve technologieën te waarborgen |
| [aria-*] attributes have valid values | ARIA-attributen hebben geldige waarden, wat essentieel is voor correcte interactie met assistieve technologieën en een goede toegankelijkheid |
| [aria-*] attributes are valid and not misspelled | ARIA-attributen zijn geldig en correct gespeld, zodat ze effectief functioneren en de toegankelijkheid niet in gevaar komt |
| Buttons have an accessible name | Knoppen hebben een concrete, beschrijvende naam zodat gebruikers met screen reader weten wat de knop doet |
| ARIA attributes are used as specified for the element's role | ARIA-attributen worden gebruikt zoals voorgeschreven voor de rol van het element, om de toegankelijkheid en functionaliteit te waarborgen |
| [aria-hidden="true"] elements do not contain focusable descendents | content van een element met `aria-hidden="true"` wordt niet voorgelezen door een screen reader en hier moet dus geen content onder staan waarop interactie uitgevoerd kan/moet worden, want een deel van de gebruikers weet dit dan niet |
| Elements use only permitted ARIA attributes | Elementen gebruiken alleen toegestane ARIA-attributen om compatibiliteit met assistieve technologieën te garanderen |
| [role] values are valid | De waarden van de rol-attributen zijn geldig, zodat de functionaliteit en toegankelijkheid correct worden ondersteund |
| Background and foreground colors have a sufficient contrast ratio | Er is voldoende contrast tussen de kleuren op de website, zodat dit voor (de meeste) waarneembaar en onderscheidbaar is |
| Document has a <title> element | HTML heeft een `title` element met een beschrijvende titel van de pagina, zodat screen readers dit kunnen voorlezen |
| <html> element has a [lang] attribute | De HTML heeft een `lang` attribute, zodat de screen reader de pagina op de juiste manier voorleest |
| <html> element has a valid value for its [lang] attribute | Door de juiste waarde voor een taal in te voeren zorg je dat de screen reader de content op de juiste manier uitspreekt |
| Form elements have associated labels | `form` elementen hebben bijbehorende labels om duidelijkheid en toegankelijkheid voor gebruikers te verbeteren |
| Lists contain only `li` elements and script supporting elements (`<script> and <template>`) | Lijsten bevatten alleen li-elementen en ondersteunende script-elementen (`<script> en <template>`) om de structuur en functionaliteit van de lijst te waarborgen |
| List items `li` are contained within `<ul>, <ol> or <menu>` parent elements | Door juiste op deze manier te coderen/nesten weten screen readers de structuur van de content en kan deze op de juiste manier aangekondigd worden |
| No element has a [tabindex] value greater than 0 | Geen enkel element heeft een tabindex-waarde groter dan 0, om een logische en toegankelijke tabvolgorde te behouden. |
| Touch targets have sufficient size and spacing | Onderdelen van de website waar op geklikt kan worden hebben voldoende ruimte/grootte, zodat deze door (de meeste) gebruikers gebruikt kunnen worden (bv iemand met een trillende hand kan meer moeite hebben met het klikken op een knop) |
| Heading elements appear in a sequentially-descending order | Heading levels lopen van `h1` naar `h6` en hierin wordt geen level overgeslagen |
| Uses ARIA roles only on compatible elements | ARIA-rollen worden alleen gebruikt op compatibele elementen om de functionaliteit en toegankelijkheid te waarborgen |
| Deprecated ARIA roles were not used | Verouderde ARIA-rollen zijn niet gebruikt om te zorgen voor actuele en correcte toegankelijkheid |
| Image elements do not have [alt] attributes that are redundant text. | `alt` tekst is kort en beschrijvend en moet niet overlappen met eventuele tekst die bij de afbeelding staat |

## Handmatige tests
### Keyboard
Er wordt geen highlight weergegeven en als gebruiker weet ik totaal niet waar ik ben. Wel beweegt de pagina mee met waar je je zou bevinden tijdens het tabben, maar ik weet alsnog niet waar ik me bevindt. 

Wanneer je op een drop down menu klikt, kun je hier door heen tabben, maar zodra je door dit menu heen bent, ga je door naar de rest van de pagina, terwijl deze op dit moment niet zichtbaar is. 

### Screen reader
* Bij gebruik screen reader komt er wel een focus ring
* Afbeeldingen hebben geen `alt` tag of precies dezelfde `alt` tag als de bijbehorende titel van het element
* Aria-label toegepast bij slider, hier wordt 'previous' voorgelezen en staat ook een `aria-disabled="true"` maar er wordt geen `role` benoemd
* Volgorde komt overeen met visuele volgorde - behalve bij de 4 kaarten onderaan de pagina hier wordt een andere volgorde toegepast
* Veel `aria-hidden="true"` gebruikt, ook over content waar ik wel op zou willen focussen (bv films in de slider) (maar dit kun je dus niet/nauwelijks checken door het ontbreken van een focus ring)

<img width="200" alt="image" src="https://github.com/user-attachments/assets/b9bc9709-28d7-41c1-9e94-000fa7054eb7">

* De meeste afbeeldingen hebben een `alt`, maar een aantal ook niet: 

<img width="200" alt="image" src="https://github.com/user-attachments/assets/3e7e8aea-9003-47a1-b125-b90fd55f94ce">

<img width="200" alt="image" src="https://github.com/user-attachments/assets/07ed7dd3-d6dc-41f8-9e23-b789d2373ae7">

### Interactive elements
* Screen reader leest 'link' voor, je weet dus wel dat je ergens op kunt klikken, hier de bijbehorende tekst voorgelezen
* Visueel zou het wel duidelijk aangegeven kunnen worden wat een link is, want dit is nu gelijk aan andere koppen op de pagina. Hier wordt dit wel duidelijk aangegeven: 

<img width="200" alt="image" src="https://github.com/user-attachments/assets/162f159b-b7d8-4680-9a91-3c823238730d">


### Headings and landmarks
Headings worden niet goed toegepast: 
* `h1` ontbreekt
* Geen logische semantische structuur toegepast: je zou in onderstaande afbeelding verwachten dat 'nieuws' bijvoorbeeld `h2` is en de koppen die onder `nieuws` vallen een heading hebben van een lager level, bijvoorbeeld `h3`. Echter is alles hier `h2`. * Je kunt tijdens het gebruiken van een screen reader dus niet eenvoudig door de content skippen

<img width="500" alt="image" src="https://github.com/user-attachments/assets/39480043-7741-4c3d-91e0-3894b594872c">

* Er wordt gebruik gemaakt van landmarks, in de HTML is o.a. een `header, nav, footer` terug te vinden, maar er staan veel `div`s tussendoor, dus dit maakt het navigeren met keyboard en screenreader niet makkelijker

<img width="500" alt="image" src="https://github.com/user-attachments/assets/fbe2f066-cd26-458b-9a8a-d89fac61042a">

* `div` elementen hebben allemaal geen beschrijvende namen: 

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8308baa2-3f20-4f33-8e58-9c68f6c76745">
