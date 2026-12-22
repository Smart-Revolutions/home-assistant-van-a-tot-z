# Voorbeeldcode bij *Home Assistant van A tot Z*

Alle YAML uit het boek, klaar om te kopiëren. Gemaakt voor Home Assistant 2026.12. Het boek zelf is nog in voorbereiding.

**Kopiëren alleen is niet genoeg.** Elke installatie heeft andere namen. Vervang de namen uit de laatste kolom door die van jezelf. Je vindt ze bij **Instellingen > Apparaten en diensten > Entiteiten**.

## Zo gebruik je een voorbeeld

1. Maak een back-up.
2. Open het bestand en kopieer de inhoud.
3. Maak een nieuwe automatisering, open het menu met de drie puntjes en kies **Bewerken in YAML**.
4. Plak de code en vervang de namen.
5. Sla op en test. Laat de automatisering een week proefdraaien voordat je erop vertrouwt.

Staat er in de tabel een andere plek dan *nieuwe automatisering*, plak de code dan daar. Na een wijziging in `configuration.yaml` controleer je de configuratie bij **Hulpmiddelen > YAML**.

## Bestanden, en wat je moet vervangen

| Bestand | Waarvoor | Waar plak je het | Vervang of maak |
|---|---|---|---|
| `hoofdstuk_03_melding_mislukte_backup.yaml` | Hoofdstuk 3: Melding bij mislukte back-up | nieuwe automatisering | `event.backup_automatische_back_up`, `notify.mobile_app_telefoon` |
| `hoofdstuk_04_actie_lamp_aan.yaml` | Hoofdstuk 4: Actie in YAML, lamp aan op 30 procent | Hulpmiddelen > Acties | `light.lamp_gang` |
| `hoofdstuk_14_ganglicht_onthoudt.yaml` | Hoofdstuk 14: Ganglicht dat onthoudt wie het aanzette | nieuwe automatisering | `binary_sensor.beweging_gang`, `input_boolean.ganglicht_automatisch`, `light.lamp_gang` |
| `hoofdstuk_14_template_open.yaml` | Hoofdstuk 14: Tel wat er openstaat | `configuration.yaml` | `binary_sensor.raam_slaapkamer`, `binary_sensor.voordeur` |
| `hoofdstuk_16_melding_met_knop.yaml` | Hoofdstuk 16: Melding met een antwoordknop | nieuwe automatisering | `light.lamp_gang`, `notify.mobile_app_telefoon` |
| `hoofdstuk_17_iedereen_weg.yaml` | Hoofdstuk 17: Iedereen weg | nieuwe automatisering | `input_boolean.gasten` · label: uit_bij_vertrek |
| `hoofdstuk_19_recorder.yaml` | Hoofdstuk 19: Geschiedenis korter bewaren | `configuration.yaml` | `binary_sensor.beweging_gang` |
| `hoofdstuk_20_kritieke_sensor_stil.yaml` | Hoofdstuk 20: Waarschuwing bij een stille kritieke sensor | nieuwe automatisering | `notify.mobile_app_telefoon`, `sensor.kritieke_sensoren_stil` · label: kritiek |
| `labproject_01_ganglicht.yaml` | Labproject 1: Ganglicht bij beweging | nieuwe automatisering | `binary_sensor.beweging_gang`, `light.lamp_gang` |
| `labproject_02_welterusten_knop.yaml` | Labproject 2: Welterusten | nieuwe automatisering | `input_button.welterusten`, `script.welterusten` |
| `labproject_02_welterusten_script.yaml` | Labproject 2: Welterusten | nieuw script | `binary_sensor.raam_slaapkamer`, `binary_sensor.voordeur`, `light.lamp_gang`, `notify.mobile_app_telefoon` · label: welterusten |
| `labproject_03_voordeur_open.yaml` | Labproject 3: Voordeur te lang open | nieuwe automatisering | `binary_sensor.voordeur`, `notify.mobile_app_telefoon` |
| `labproject_04_batterijen.yaml` | Labproject 4: Batterij-overzicht | nieuwe automatisering | `notify.mobile_app_telefoon` |
| `labproject_05_wasmachine_klaar.yaml` | Labproject 5: Wasmachine klaar | nieuwe automatisering | `input_boolean.wasmachine_draait`, `notify.mobile_app_telefoon`, `sensor.stekker_wasmachine_vermogen` |
| `labproject_06_raam_open_verwarming.yaml` | Labproject 6: Raam open, verwarming omlaag | nieuwe automatisering | `binary_sensor.raam_slaapkamer`, `climate.slaapkamer`, `input_boolean.raampauze_slaapkamer`, `input_number.oude_temperatuur_slaapkamer` |
| `labproject_07_lekkage.yaml` | Labproject 7: Lekkage met kritieke melding | nieuwe automatisering | `binary_sensor.lekkage_keuken`, `binary_sensor.lekkage_wasmachine`, `notify.mobile_app_telefoon` |
| `labproject_08_nachtverbruik.yaml` | Labproject 8: Nachtverbruik per week | nieuwe automatisering | `counter.nachten_gemeten`, `input_number.nacht_beginstand`, `input_number.nacht_weektotaal`, `notify.mobile_app_telefoon`, `sensor.meter_verbruik_totaal` |
| `labproject_09_zonne_overschot.yaml` | Labproject 9: Melding bij zonne-overschot | nieuwe automatisering | `input_boolean.zonmelding_verstuurd`, `notify.mobile_app_telefoon`, `sensor.meter_vermogen` |
| `labproject_09_zonne_overschot_reset.yaml` | Labproject 9: Zonmelding elke nacht vrijgeven | nieuwe automatisering | `input_boolean.zonmelding_verstuurd` |
| `labproject_10_gezondheid_dashboard.yaml` | Labproject 10: Huis-gezondheidsdashboard | dashboard, ruwe configuratie-editor | `binary_sensor.lekkage_keuken`, `sensor.backup_laatste_succesvolle_automatische_back_up`, `sensor.backup_volgende_geplande_automatische_back_up`, `sensor.batterijen_bijna_leeg`, `sensor.kritieke_sensoren_stil` |
| `labproject_10_gezondheid_sensoren.yaml` | Labproject 10: Sensoren voor het gezondheidsdashboard | `configuration.yaml` | – · label: kritiek |

Namen die beginnen met `input_`, `counter.` zijn helpers. Die maak je zelf bij **Instellingen > Apparaten en diensten > Helpers**.

De namen van de back-upentiteiten hangen af van de taal van je installatie. Nederlands: `sensor.backup_laatste_succesvolle_automatische_back_up`. Engels: `sensor.backup_last_successful_automatic_backup`.

## Goed om te weten

- Wat er getest is, staat in [TESTSTATUS.md](TESTSTATUS.md). Labproject 1 en 7 zijn ook met echte apparaten getest, de rest niet.
- De lekkagemelding is een hulpmiddel, geen gecertificeerd alarm.
- Zet nooit wachtwoorden, tokens of je adres in een bestand dat je deelt.

© Smart Revolutions Publishing · [smartrevolutions.nl](https://smartrevolutions.nl)

## Licentie

De voorbeeldcode valt onder de [MIT-licentie](LICENSE): je mag haar vrij gebruiken en aanpassen, zolang de copyrightvermelding erbij blijft. De tekst van het boek valt hier niet onder.
