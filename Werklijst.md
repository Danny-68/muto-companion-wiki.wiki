# Muto Companion — Werklijst voor de resterende vakantiedagen

Datum: 2 september 2026
Uitgangspunt: geen fysieke of remote toegang tot de Pi. Alles hieronder is uitvoerbaar met alleen Google Drive, GitHub, web en een losse laptop/dev-omgeving.
Vult aan op: porting-matrix (wiki-pagina 1) en strategie-document (wiki-pagina 2).

Volgorde = prioriteit, niet noodzakelijk uitvoervolgorde — items binnen een blok kunnen parallel.

---

## Blok A — VERVALLEN (opgelost via `Muto_baseboard_Communication_protocol.pdf`, al in project knowledge)

Het STM32-protocol is volledig gedocumenteerd gebleken: joint-level read (0x50) en write (0x40/0x41), IMU-fusie on-board (0x60/0x61), battery/firmware-reads. `muto_hexapod_lib` reverse-engineeren is niet meer nodig — zie porting-matrix §1 voor het complete registeroverzicht. De enige taak die overblijft is timing meten, en dat vereist per definitie hardwaretoegang (zie "wat hier niet in past" onderaan).

Wat als los, kleiner punt overblijft en wél zonder hardware kan:
1. **`德晟`-CSPower-protocoldocument (al in project knowledge) doorzoeken op het snelheidsregister en het exacte formaat van 0x2E (stroom)** — nu direct te doen zonder op Yahboom te wachten, aangezien de contact-detectie-workaround al laat zien dat zelf uitzoeken hier werkt.
2. **Oorzaak van de `OSError: [Errno 19] No such device`-fout op het 0x41-pad uitpluizen** vanuit de bestaande chatgeschiedenis en documentatie — mogelijk gekoppeld aan de bekende "robot brownout"-bug (servocurrent piek bij lang vooruit). Dit is puur denkwerk/documentatie-onderzoek, geen hardware nodig, en bepaalt of route D voor schrijven veilig is.
3. ~~Foot-contact-detectie~~ — vervallen als taak, staat al klaar (`foot_contact.py`), enige resterende stap is integratie als ROS2-node, wat wél hardwaretoegang vereist.

## Blok B — Servo-hypothese verder onderbouwen (kan los van Blok A)

6. **Zoek het exacte servomodel op.** "35KG intelligent serial bus servo" is een Yahboom-marketingnaam, geen modelnummer. Kijk of er in de Drive `5.About hardware`-map (al gevonden, nog niet doorzocht) een BOM of datasheet zit met het echte servo-modelnummer.
7. **Als het modelnummer bekend is**: zoek het EEPROM-registerschema (Feetech/SCS-stijl of iets anders) en vergelijk met `rustypot`'s STS3215-implementatie — dekt die de registers die je nodig hebt (positie, snelheid, stroom, temperatuur, torque-enable, Kp)?
8. **Onderzoek of Yahboom's eigen debug-tool** (ze verkopen een "Serial Bus Smart Servo Driver Debugging Board") documentatie of een protocolbeschrijving publiceert die je zonder hardware kunt lezen.

## Blok C — Observatie/actie-schema, RL-pipeline (kan volledig los van Muto-hardware)

9. **mjlab lokaal installeren en een bestaande Microduck-policy trainen/draaien** (op je RTX 5080) — leert je de pipeline kennen zonder dat er een Muto-MJCF hoeft te bestaan.
10. **Obs/action-schema (66/18-voorstel) verder uitwerken op papier**: specifiek voor een hexapod invullen wat er in het "command"-blok moet — bij Microduck is dat hoofdbewegingen (kop); bij een 6-potige robot is dat wellicht richting + lichaamshoogte + stand-breedte. Dit is puur ontwerpwerk, geen hardware nodig.
11. **Uitzoeken hoe je een 18-DOF-MJCF opbouwt zonder CAD-bestanden**: opmeten via foto's/specificaties (poot-lengtes, servo-afstanden uit de Yahboom-productpagina's) als eerste ruwe aanpak, met het idee dat een grof model volstaat om de RL-pipeline te testen vóór precisie nodig is.
12. **Safety-laag herontwerpen los van transport** (porting-matrix §4): de regels (NaN-weigering, range-clamp, deadman, fall-verdict) zijn transportonafhankelijk — dit kan als pseudocode/ontwerpdocument uitgewerkt worden, ongeacht of het straks MutoLibCore of een eigen bus-driver aanstuurt.

## Blok D — Multi-robot-coördinatie (ontwerp, geen hardware nodig)

13. **Chorale's coördinatiepatroon (settle/stale/deterministisch leiderschap) uitschrijven als transportonafhankelijke state machine** — pseudocode of een klein los Python-prototype dat je met twee lokale processen (geen robots) kunt testen.
14. **ROS_DOMAIN_ID-aanpak beproeven met twee namespaces op één machine** (geen tweede Muto nodig): simuleer twee "robots" als twee ROS2-nodes met verschillende namespace op je eigen laptop, en verifieer dat het DDS-discovery-gedrag is wat je verwacht.

## Blok E — Documentatie/organisatie (geen onderzoek, wel nuttig)

15. **De twee bestaande wiki-pagina's + dit document daadwerkelijk op GitHub zetten** — nu ze er zijn, kost publiceren niets.
16. **`muto_driver_v2.py` alvast klaarzetten voor deployment bij terugkomst** (staat al af, uit de vorige sessie) — geen actie nodig zolang je niet kunt inloggen, maar wel vermelden als eerste taak "dag 1 terug".
17. **GitHub/HF-watch instellen** op `pollen-robotics/microduck`, `microduck_rl`, `microduck-policies` (Hugging Face) — vijf minuten werk, staat nog open uit eerdere sessie.

---

## Wat hier expliciet niet in past

Alles wat vereist dat er een commando naar de STM32 of naar `/dev/myserial` gaat — dat is per definitie fysieke of remote toegang, en staat dus welbewust niet op deze lijst.
