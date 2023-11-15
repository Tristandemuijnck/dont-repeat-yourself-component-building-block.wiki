# Components
De analysefase is begonnen met het opschrijven van alle mogelijke components binnen de bestaande ontwerpen. We zijn bij de volgende components uitgekomen:

- Navigatie menu (tags, zoekbalk en button)
- Werkvorm card -> PE + perf => responsive images
- Formulier (Login + Upload) -> los invoerveld + label -> PE bij file upload (size, preview)
- Button download (PE). Download status bar.

Het is belangrijk dat de volgende onderwerpen in gedachte blijven tijdens het maken van het component. Dit zorgt ervoor dat het component robuust is.

- Accessibility 
- Progressive enhancement
- Performance 
- Responsiveness

Mijn keuze is gevallen op het formulier component. Deze zal werken voor alle soorten formulieren binnen het project Platform grote thema's - CMD.

# Atomic Design
Tijdens het maken van de breakdown schetsen ben ik gaan nadenken hoe ik dit component het beste kan gaan maken. Hier kwam ik erachter dat het mogelijk beter is om volledig volgens het atomic design principe te gaan werken. Dit houdt in dat ik van de kleinste tot de grootste elementen aparte componenten maak. 

## Atoms ⚛️
Atomic design begint bij het maken van **Atoms**. Atoms zijn de kleinste elementen en kunnen in verschillende contexten gebruikt worden. Daarnaast hebben Atoms basic HTML en styling. Een aantal voorbeelden van Atoms zijn:

- Button
- Label 
- Icon
- Text field 
- Input field
- Link

## Molecules 🧩
De volgende stap is **Molecules**. Molecules bestaan uit een groep van Atoms en zijn simpel genoeg om hergebruikt te worden op andere plekken. Ook hebben ze een specifiek doel of functie. Een aantal voorbeelden van Molecules zijn: 

- Formulier met een aantal Input fields
- Zoekbalk met een zoek knop
- Carousel met een aantal images
- Share button met social media icons

## Organisms 🌿
Vervolgens zijn **Organisms** aan de beurt. Het maken van mijn component eindigt bij deze stap. Organisms bestaan uit een groep van Molecules en zijn herbruikbaar, maar worden meestal gebruikt voor dezelfde context waar ze voor gemaakt zijn. Ze hebben een eigen logic ingebouwd en zijn volledig onafhankelijk. Daarnaast kunnen Organisms onafhankelijk van elkaar werken, maar ook samen. Een aantal voorbeelden van Organisms zijn:

- Navigatie menu
- Footer
- Sidebar
- Login form

# Bronnen
Ik heb hierbij gebruik gemaakt van de volgende bronnen om onderzoek te doen naar Atomic Design:
- [UXDesign Bootcamp](https://bootcamp.uxdesign.cc/atomic-design-building-better-digital-products-piece-by-piece-8cd9eee04f44)
- [Medium](https://medium.com/galaxy-ux-studio/principles-of-atomic-design-7b03a30c3cb6)