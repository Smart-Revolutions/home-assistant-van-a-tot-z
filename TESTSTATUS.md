# Teststatus voorbeeldcode v0.6

Getest op 22 december 2026 met Home Assistant 2026.12.3 (Container, Nederlands), nagebootste apparaten en een nagebootste telefoon. Labproject 1 en hoofdstuk 4 zijn op 21 december 2026 getest.

| Voorbeeld | Getest gedrag |
|---|---|
| Hoofdstuk 3, mislukte back-up | geen melding bij gelukt, wel bij een nagebootste mislukking |
| Hoofdstuk 4, lamp aan | lamp ging aan op 30 procent |
| Hoofdstuk 14, ganglicht dat onthoudt | laat een met de hand aangezette lamp met rust |
| Hoofdstuk 14, tel wat openstaat | aantal klopt |
| Hoofdstuk 16, melding met knop | antwoord doet het licht uit |
| Hoofdstuk 17, iedereen weg | schakelt uit bij nul personen |
| Hoofdstuk 19, recorder | configuratie geaccepteerd |
| Hoofdstuk 20, stille sensor | melding na de wachttijd, en opnieuw als een tweede sensor stilvalt |
| Labproject 1 | normaal, herstart, storing en herstel, met echte wachttijden |
| Labproject 2 tot en met 9 | normaal gedrag en de belangrijkste afwijking per project |
| Labproject 1 en 7, echte apparaten | door de auteur getest met een echte lamp, bewegingssensor, leksensor en telefoon (december 2026) |
| Labproject 10 | tellers kloppen; het dashboard is geladen en vastgelegd op een schermafbeelding |

## Beperkingen

- Behalve bij labproject 1 zijn wachttijden ingekort en vaste tijdstippen met de hand gestart.
- De ongewijzigde code met vaste tijden is door Home Assistant geaccepteerd, maar niet op de klok getest.
- Alleen labproject 1 en 7 zijn ook met echte apparaten getest. De rest niet, en een back-up die echt mislukt ook niet.
- Sensoren die een label tellen, zien een nieuw label pas na het herladen van de template-entiteiten.
