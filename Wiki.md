# WCAG audit - Gemeente Lelystad

Voor deze opdracht heb ik de toegankelijkheid van de website van [[Gemeente Lelystad](https://www.gemeentelelystad.nl/Inwoner)](https://www.gemeentelelystad.nl/Inwoner) onderzocht. Ik heb hiervoor Lighthouse gebruikt en daarnaast een handmatige test uitgevoerd met mijn toetsenbord.

Met deze tests heb ik gekeken welke onderdelen goed werken en welke onderdelen verbeterd kunnen worden om de website toegankelijker te maken.

# 1. Lighthouse Accessibility-test

Voor de Lighthouse-test heb ik gekeken naar de toegankelijkheid van de website op desktop en mobiel.

De website heeft de volgende scores behaald:

- **Desktop: 91%
- **Mobiel: 91%

De scores laten zien dat de website al goed toegankelijk is, maar dat er nog een aantal verbeterpunten zijn.

## Desktop

Accessibility-score: **93**

<img width="1408" height="881" alt="Scherm­afbeelding 2026-11-01 om 00 24 28" src="https://github.com/user-attachments/assets/adb7aad6-8136-465c-9386-563ba622ff7a" />

## Mobiel

Accessibility-score: **91**

<img width="1408" height="881" alt="Scherm­afbeelding 2026-11-01 om 00 23 10" src="https://github.com/user-attachments/assets/5966cad4-bc6a-440f-8481-6f408ce1463f" />

# 2. De problemen

Tijdens de Lighthouse-test zijn er drie aandachtspunten naar voren gekomen.

### 1. Onvoldoende kleurcontrast

Sommige tekstkleuren en achtergrondkleuren hebben niet genoeg contrast. Hierdoor kan tekst moeilijk leesbaar zijn. Vooral mensen met verminderd zicht of kleurenblindheid kunnen hier last van hebben.

### 2. Klikbare onderdelen zijn te klein of staan te dicht bij elkaar

Sommige knoppen en links zijn lastig aan te tikken doordat ze te klein zijn of te weinig ruimte ertussen hebben. Dit kan vooral lastig zijn voor mensen die de website op hun telefoon gebruiken of moeite hebben met nauwkeurige bewegingen.

### 3. Geen herkenbaar main landmark

Lighthouse geeft aan dat er geen herkenbaar hoofdgedeelte (main landmark) aanwezig is. Hierdoor kan het voor mensen die een schermlezer gebruiken moeilijker zijn om snel naar de belangrijkste inhoud van de pagina te gaan.

# 3. De goede uitkomsten

Lighthouse heeft 25 geslaagde controles gevonden. Hieronder staan een aantal voorbeelden.

### 1. De website heeft een paginatitel

De pagina heeft een titel, waardoor bezoekers de pagina gemakkelijker kunnen herkennen in hun browsertabblad.

### 2. De taal van de website is ingesteld

De website heeft een geldige taalinstelling. Hierdoor kan een schermlezer herkennen dat de inhoud in het Nederlands is geschreven en de tekst goed voorlezen.

### 3. Afbeeldingen hebben een alt-attribuut

De afbeeldingen hebben een alt-attribuut. Hiermee kan een beschrijving worden meegegeven, zodat mensen die een afbeelding niet kunnen zien toch toegang kunnen krijgen tot de informatie.

### 4. Knoppen hebben een toegankelijke naam

De knoppen hebben een naam die hulpsoftware kan herkennen. Hierdoor kunnen mensen die een schermlezer gebruiken beter begrijpen wat een knop doet.

### 5. Links hebben een herkenbare naam

De links hebben een naam die duidelijk maakt waar de link voor bedoeld is. Dit helpt bezoekers die met een schermlezer navigeren.

### 6. De koppen hebben een logische volgorde

De koppen zijn volgens Lighthouse logisch opgebouwd. Dit helpt bezoekers om de structuur van de pagina te begrijpen en gemakkelijker door de inhoud te navigeren.

# 4. Handmatige test

Naast de Lighthouse-test heb ik ook zelf de website getest. Hierbij heb ik gekeken of ik de website met alleen mijn toetsenbord kan bedienen.

### Toetsenbordnavigatie

Het navigeren met de Tab-toets werkt goed. Ik kan hiermee door de links en knoppen op de website navigeren. Ook heb ik getest of links met de Enter-toets werken. De links brengen mij naar de juiste pagina.

Dit is positief voor mensen die geen muis gebruiken en de website met hun toetsenbord bedienen. Zij kunnen de website navigeren en de juiste pagina's openen.

### Zichtbare focus

Een aandachtspunt is dat de zichtbare focus soms niet duidelijk is. Hierdoor is het niet altijd goed te zien welk onderdeel geselecteerd is.

Dit kan lastig zijn voor bezoekers die met hun toetsenbord navigeren. Zij moeten goed kunnen zien waar ze zich op de website bevinden.

# 5. Verbeteringen

Op basis van de Lighthouse-test en de handmatige test zijn er een aantal verbeteringen mogelijk.

### 1. Kleurcontrast verbeteren

- Pas de tekstkleur of achtergrondkleur aan, zodat de tekst beter leesbaar wordt.
- Gebruik een contrastchecker om de kleuren te controleren.

### 2. Klikbare onderdelen groter maken

- Maak knoppen en links groter, zodat ze gemakkelijker aan te tikken zijn.
- Zorg voor voldoende ruimte tussen knoppen en andere klikbare onderdelen.
- Test de website ook op een telefoon of klein scherm.

### 3. Een main landmark toevoegen

- Controleer of de belangrijkste inhoud binnen een `<main>`-element staat.
- Voeg dit element toe als het ontbreekt.
- Zorg ervoor dat de HTML-structuur logisch is opgebouwd.

### 4. De zichtbare focus verbeteren

- Zorg dat links en knoppen een duidelijke focus krijgen wanneer je er met de Tab-toets naartoe gaat.
- Gebruik bijvoorbeeld een duidelijke rand of achtergrondkleur.
- Test daarna opnieuw met de Tab-toets of de focus overal goed zichtbaar is.

# 6. Conclusie

Door deze WCAG-audit heb ik geleerd om beter te kijken naar de toegankelijkheid van een website. De website van Gemeente Lelystad heeft goede resultaten behaald, maar er zijn ook nog verbeterpunten.

Vooral het kleurcontrast, de grootte van klikbare onderdelen en de zichtbare focus zijn aandachtspunten. Door deze onderdelen te verbeteren, wordt de website gebruiksvriendelijker en toegankelijker voor meer bezoekers.
Voor deze opdracht heb ik de toegankelijkheid van mijn website onderzocht. Hierbij heb ik gekeken of de website goed te gebruiken is voor verschillende bezoekers, ook voor mensen die bijvoorbeeld geen muis kunnen gebruiken.
