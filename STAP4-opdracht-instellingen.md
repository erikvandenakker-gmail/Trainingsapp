Pas de app aan. Geen AI-aanroepen, geen servers, geen inlog. Wijzig of verzin geen trainingsdata.

Bestanden die zijn aangeleverd (zet ze in de map data/):
- data/trainingen.json (vervangt de vorige: de tijd staat nu goed als "19:00"; 52 oudere trainingen hebben nog geen tijd, dat is correct)
- data/instellingen.json (nieuw: startlijsten en standaardwaarden)
Verhoog de cacheversie in sw.js.

## 1. Home en navigatie
- Voeg een knop "Home" toe als eerste in de onderste navigatiebalk. Navigatie wordt: Home, Training, Historie, Nieuw, Instellingen (vijf knoppen, minimaal 44 px hoog, label zichtbaar).
- Home toont: de nieuwste training (type, datum, tijd, trainer) met knop "Openen"; knop "Nieuwe training"; knop "Historie". Geen extra gegevens.

## 2. Datum en tijd
- In het scherm Training en in Historie wordt datum altijd met tijd getoond: "do 10 dec 2026 · 19:00". Is er geen tijd, toon alleen de datum (geen lege streepjes).
- Toon ook de trainer en de locatie in de kop van het scherm Training, als ze gevuld zijn.

## 3. Scherm Instellingen (nieuw)
Opslag: localStorage, sleutel "instellingen". Bij eerste start wordt dit gevuld uit data/instellingen.json. Daarna wint wat de gebruiker lokaal heeft.

Onderdelen, elk als een eigen inklapbaar blok:
1. Standaardwaarden: kiezen uit lijsten van: standaard trainer, standaard locatie, standaard trainingsgroep, standaard uitvoeringsvorm (mag "geen"), standaard tijd (tijdveld).
2. Beheerlijsten, per lijst dezelfde werking: Trainers, Locaties, Trainingsgroepen, Uitvoeringsvormen, Trainingstypes, Intensiteit (RPE).
   - Toon alle items, met per item knoppen "Wijzig" en "Verwijder".
   - Toevoegen: invoerveld met zichtbaar label en knop "Toevoegen". Lege naam of dubbele naam (hoofdletterongevoelig) wordt geweigerd met een duidelijke melding.
   - Verwijderen vraagt eerst bevestiging. Is het item de standaardwaarde, dan moet de gebruiker eerst een andere standaard kiezen (of de standaard wordt leeg: kies één en leg dat uit in de melding).
   - Verwijderen of hernoemen van een item verandert nooit bestaande trainingen: die bewaren de naam als tekst.
   - Elk item heeft een vast id (zoals in het bestand). Nieuwe items krijgen een uniek id.
3. Back-up (alleen als die al is gebouwd, anders overslaan): instellingen worden meegenomen in export en import.

## 4. Scherm Nieuw: stap 1 "Configureer" wordt echt
Formulier met zichtbare labels, in deze volgorde:
- Trainer (keuzelijst uit Trainers, standaard uit instellingen)
- Locatie (keuzelijst, standaard)
- Trainingsgroep (keuzelijst, standaard)
- Type training (keuzelijst uit Trainingstypes)
- Uitvoeringsvorm (keuzelijst, standaard)
- Datum (datumveld, standaard vandaag) en Tijd (tijdveld, standaard uit instellingen)
- Omvang in km (getal)
- Intensiteit (keuzelijst uit Intensiteit)
- Bij elk keuzeveld een optie "Nieuw toevoegen..." die direct een item aan de lijst toevoegt en kiest.
- Onder de velden de schakelaars "Dit onderdeel uitvoeren?" (Ja/Nee) voor: Inlopen, Losmaken, Kracht, Loopoefeningen, Versnellingen, Kern 2, Uitlopen. Standaard overal Ja.
- Een veld "Aanvullende instructie" (vrije tekst).
- De ingevulde configuratie wordt bewaard in localStorage ("concept"), zodat ze blijft staan na sluiten van de app. Knop "Wis formulier".
- Stap 2 en 3 (prompt kopiëren en antwoord plakken) blijven uitgeschakeld met "Volgt later".

## 5. Trainerveld in de training
- Het datamodel van een training bevat al "trainer", "locatie", "groep", "uitvoeringsvorm", "tijd" als tekst. Gebruik die velden, voeg niets toe.
- Een nieuwe training uit de configuratie krijgt deze velden uit de gekozen waarden.

## Niet doen
Geen promptgenerator, geen import uit Excel, geen OneDrive-koppeling, geen nieuwe externe bibliotheken.

## Klaar als
1. Home-knop zichtbaar op alle schermen, en Home toont de nieuwste training.
2. Training 2026-12-10 toont "do 10 dec 2026 · 19:00" met trainer.
3. In Instellingen kun je een trainer toevoegen, wijzigen, verwijderen, en als standaard kiezen. Na het sluiten en heropenen van de app staat het er nog.
4. Het formulier Nieuw laat trainer, locatie, groep, type en uitvoeringsvorm kiezen uit deze lijsten.
5. Je geeft aan het eind een korte lijst van wat gedaan is en wat niet.
