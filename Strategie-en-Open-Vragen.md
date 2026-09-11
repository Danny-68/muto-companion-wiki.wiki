# Muto Companion — Strategie & Open Vragen (wiki-pagina 2)

Datum: 2 september 2026 (bijgewerkt met vondst uit Google Drive dezelfde dag)
Status: onderzoeksfase tijdens vakantie (9 dagen geen hardwaretoegang), bedoeld als startpunt bij terugkomst
Zusterdocument: `Microduck_naar_Muto_Porting_Matrix_v0.1.md` (wiki-pagina 1)

---

## 0. KRITIEKE HERZIENING — twee lagen, niet één, plus eigen praktijkervaring uit eerdere sessies

**Laag 1 — `MutoLibCore` (Python):** de draaiende installatie (Pi 5, Docker `humble_run`, ROS2 Humble, YDLidar, Astra Pro Plus, slam_toolbox+rf2o) gebruikt overwegend de simpele gait-commando's: `forward/back/left/right/turnleft/turnright/stop`, plus (bevestigd via grep op de echte broncode) `reset, stop, stay_put, squats, height, buzzer, speed, head_move, Gimbal_1_2, Servo_torque_on/off, load_leg, unload_leg, Calibrate_position, action`.

**Laag 2 — het STM32-baseboard-protocol eronder (gedocumenteerd, project knowledge + eerdere sessies):** volledig byte-niveau protocol. Servo's zijn **德晟 (CSPower) 35KG bus-servo's**, niet Feetech — eigen protocoldocument aanwezig in project knowledge. Architectuur: Pi → USART1 (Muto-protocol) → STM32F103RCT6 → **USART2 (rechterpoten, ID 1–9) + USART3 (linkerpoten, ID 10–18)** → CSPower-protocol → 18 servo's. Servohoek lezen: **0x60** (empirisch geverifieerd, niet 0x50), 15-byte response, hoek op byte-offset 6.

**🛑 Al opgetreden hardware-risico:** het per-servo schrijfpad (`MutoLibCore.move(vx,vy,wz)` → 0x41-LEG-commando) heeft een keer `OSError: [Errno 19] No such device` veroorzaakt — het serial-device viel weg tijdens beweging. De werkende gait-commando's hebben dit nooit vertoond. Elke toekomstige joint-level driver (voor RL-achtige besturing) moet dit probleem eerst begrijpen en oplossen, niet als hypothetisch risico behandelen maar als iets dat al is gebeurd.

**Al werkend, dus geen nieuw werk nodig:**
- Contact-detectie zonder stroomsensor: positiefout tussen commanded/actual tibia-hoek via 0x60, drempel 5–12°, met retry-logica tegen bufferverontreiniging door STM32 auto-packets. `foot_contact.py` staat klaar op de Pi, nog niet geïntegreerd als ROS2-node.
- Eigen gait-engine `phoenix_gait.py`: continue-fasemodel, tripod/ripple/wave/centipede, sinus-easing, 18ms hardware-interpolatie (register 0x2C/0x2D). Op hardware bevestigd: yaw-drift vooruit +2,8°, achteruit -1,36° over 50cm — ruim beter dan de firmware-gait (-8° tot -16°).
- `body_pose.py`: breathe/sweep/circle/periscope, met graceful IK-degradatie.
- Yaw-drift-mitigatie draait al in productie (`_forward_with_drift_correction()` in `robot_bridge.py`).

**Yahboom's officiële antwoord (2 september 2026, volledig binnen):** bevestigt geen firmware-update, geen bulk-read (definitief, niet aan te nemen), en **command 0x50** (niet 0x60) als het officiële leesadres voor servohoek — met een expliciete opmerking dat dit de *gemeten* hoek is, niet de commanded hoek, wat de contact-detectie-methode direct valideert. Zie porting-matrix §1 voor de volledige, nu grotendeels afgesloten registerkaart inclusief de 0x50/0x60-discrepantie die nog empirisch beslist moet worden.

**Vastgelegd 2 september 2026 — niet urgent, wel genoteerd:** ONNX Runtime (Microduck's keuze, CPU-dlopen op de Pi) is niet automatisch de juiste keuze voor Muto — de Jetson Orin Nano Super in de stack maakt **TensorRT** een sterker alternatief voor policy-inferentie, iets wat Microduck niet hoeft te overwegen omdat zij geen Jetson-equivalent hebben. Pas relevant zodra obs/actie-schema, MJCF en een getrainde policy er zijn; nu vooral een reminder om niet klakkeloos Microducks keuze te kopiëren.

**Architectuurbeslissing daemon-eigenaarschap:** vastgelegd in `Muto_Companion_Bouwplan_Laag_A_IPC_v0.1.md` — `mutod.py` wordt de enige schrijver naar `/dev/myserial`; `muto_driver_fixed.py` stuurt voortaan door in plaats van zelf te schrijven; dit maakt het al langer openstaande punt "`app_muto.py` permanent uitschakelen bij boot" triviaal oplosbaar.

**GitHub/HF-watch (bijgewerkt 2 september 2026):** naast `pollen-robotics/microduck`, `microduck_rl`, en `microduck-policies` (Hugging Face), ook **`joeynyc/awesome-microduck`** volgen — een curated communitylijst, geen officiële Pollen-bron, maar wel de plek waar nieuwe tools het eerst opduiken. Specifiek drie tools daaruit apart in de gaten houden: `joeynyc/microduck-mcp` en `meckie-duck-gateway` (beide kant-en-klare hardware-vrije testtegenpartijen voor stage 4 van het IPC-bouwplan), en `quackd` (LLM-goal-planning, relevant voor de natuurlijke-taal-laag naast Dify). Let op: vrijwel alles in deze lijst is *pre-validation* — geschreven tegen ontwerpdocumenten, nog niet op echte hardware getest, dus als inspiratie behandelen, niet als bewezen code. (yaw-drift-correctie via odometrie) is klaar maar niet gedeployed.

---

## 1. Wat er vandaag is opgehelderd

### 1.1 Muto's eigen softwarestack (officiële YahboomTechnology/Muto-RS repo, docs-only)

De repo bevat geen firmware/broncode, alleen 24 mappen tutorial-PDF's; de echte code zit in een Docker-image en een los `MutoLib`-pakket (Google Drive-link in de repo, niet opgehaald). Wel opgehelderd uit de docs:

- **Aansturing loopt via `MutoLib`**, een Python-klasse: `from MutoLib import Muto; g_bot = Muto(port="/dev/myserial", debug=False)`. Dit bevestigt eerdere aannames: het is een **proprietary command-library over pyserial**, geen ruw Dynamixel/Feetech-protocol op dit niveau. `g_bot.read_version()` bestaat — er is dus een eenvoudig testpad zonder dat je eerst iets hoeft te bewegen.
- **ROS2-laag**: `ros2 run yahboomcar_bringup muto_driver` is de low-level driver-node; die abstraheert waarschijnlijk `MutoLib` achter `/cmd_vel` (Twist-topic).
- **Multi-machine control bestaat al bij Yahboom** (map 17), en werkt **niet** zoals chorale. Het is centraal, niet peer-to-peer: één publisher (virtuele machine of controller) stuurt `/cmd_vel`, meerdere Muto's draaien in aparte ROS2-namespaces (`robot1`, `robot2`) met **hetzelfde `ROS_DOMAIN_ID`**, en ontvangen dezelfde topic-data via DDS over het lokale netwerk. Geen discovery-protocol nodig — dat regelt DDS al.

### 1.2 Servo-hardware — een nieuwe hypothese die de porting-matrix verandert

Uit onafhankelijk onderzoek (niet uit de Muto-docs, dus **nog te bevestigen**):
- De "35KG intelligent serial bus servo" op vergelijkbare Yahboom-producten en de markt in het algemeen wijst sterk richting **Feetech STS3215-servo's of een verwant Feetech-protocol** (SCServo/SMS_STS), niet Dynamixel.
- **`rustypot` heeft al een kant-en-klare Feetech STS3215-controller** (`rustypot::servo::feetech::sts3215::Sts3215Controller`), met exact dezelfde API-vorm als Microduck's XL330-driver: `sync_read_present_position`, `sync_write_goal_position`, protocol v1. Er is zelfs een Python-binding (`Sts3215PyController`).
- **Als dit klopt, is fase 1 drastisch goedkoper**: geen eigen busdriver schrijven, alleen verifiëren of Muto's servo's echt Feetech-protocol spreken en of de STM32 in de weg zit of doorgeeft.

**Dit is een aanname, geen feit** — moet als eerste geverifieerd worden bij terugkomst (servo-ID's, EEPROM-registers uitlezen met een Feetech-tool zoals FD1.1 of via `rustypot` zelf tegen de kale bus, buiten de STM32 om indien bereikbaar).

---

## 2. Herziening van het multi-robot-communicatievraagstuk

Vorige conclusie was: chorale's BLE-discovery-mechanisme overnemen, eigen payload bouwen. Met de Yahboom-multi-machine-info erbij zijn er nu **drie reële routes**, niet één:

| Route | Transport | Discovery | Past bij Muto's bestaande stack? | Past bij chorale-filosofie? |
|---|---|---|---|---|
| **A. Yahboom-stijl (DDS/ROS2)** | WiFi, bestaand | Automatisch via DDS multicast, `ROS_DOMAIN_ID` | Ja — nul nieuwe infrastructuur | Nee — centraal/broadcast, geen peer-conductor-onderhandeling |
| **B. Chorale-stijl (BLE)** | BLE-advertisements | Beacon/luisteren/settle/conductor (zoals geanalyseerd) | Nee — vereist een zelfgebouwde `btd`-achtige daemon | Ja, dit is letterlijk het patroon |
| **C. Hybride** | DDS voor ontdekking + status, klein los BLE-kanaal alleen voor korte-afstand "zie ik jou"-signalering | Mix | Gedeeltelijk | Gedeeltelijk |

**Herziene aanbeveling:** start met **route A**. Argumenten:
1. Muto draait al ROS2/DDS; dit is geen nieuwe hardware-integratie, alleen nieuwe topics/services.
2. Chorale's BLE-aanpak lost een probleem op dat Microduck wél heeft en Muto (voorlopig) niet: eendjes hebben geen gedeeld WiFi-netwerk nodig, twee Muto's op je bureau wel al.
3. Bewaar het **opt-in-principe** en de **conductor-logica** van chorale (laagste id leidt, settle-window, stale-peer-timeout) — dat is transportonafhankelijk en blijft zinvol bovenop DDS: een `robot.discover`-achtige service die peers verzamelt, een `[interaction] accept`-vlag die default uit staat, en een deterministische rolverdeling zonder verkiezing.
4. **Bewaar BLE als route B/C voor later**, specifiek voor het scenario waar Muto en een toekomstige Microduck geen gedeeld netwerk hebben (bv. op een beurs, buitenshuis). Dat rechtvaardigt zelf nog geen `btd`-daemon nu.

Dit verandert de eerdere FASE 9-aanname: niet "chorale's transport overnemen", maar "chorale's coördinatiepatroon overnemen op het transport dat je al hebt, met BLE als latere uitbreiding voor het Muto↔Microduck-scenario specifiek."

---

## 1a. Vervallen: routes B/C zijn samengevallen in één lage-risico-route, mét een bekend gevaar

De oude driesplitsing is achterhaald nu het STM32-protocol gedocumenteerd én empirisch geverifieerd is. De praktische route:

**Route D — eigen driver rechtstreeks tegen het STM32-protocol (0x60 lezen), naast `MutoLibCore`.** Voor lézen is dit laag risico — 0x60 wordt al gebruikt in productie voor IMU/contact-detectie zonder problemen. **Voor schrijven op joint-niveau ligt dat anders**: het 0x41-pad heeft al een keer een device-dropout veroorzaakt. Een eigen `RobotIo`-equivalent voor RL-achtige besturing moet dus eerst uitzoeken *waarom* dat gebeurde (stroompiek? timing? iets in de CSPower-laag?) vóór het als betrouwbaar wordt aangenomen — dit is nu een expliciet punt op de open-vragenlijst, niet iets dat "waarschijnlijk wel goed komt".

**Enige overgebleven fase-1-taak die fysieke toegang vereist:** timing van 18× sequentiële 0x60-reads (verdeeld over twee parallelle bussen), én de oorzaak van de 0x41-dropout achterhalen.

---

## 3. Bijgestelde open-vragenlijst (samenvoeging van beide wiki-pagina's + Drive-vondst)

### Hardware / bus (hoogste prioriteit — bepaalt taalkeuze en obs-vector)
1. Spreekt de STM32 door naar de servo's, of doet hij zelf gait-berekening (0x23) en geeft hij alleen resultaten terug (0x50)?
2. Is er een bulk read/write voor alle 18 servo's, of alleen single-servo-toegang?
3. **Nieuw:** zijn de servo's Feetech STS3215 (of protocol-compatibel)? Test: kun je met `rustypot`'s `Sts3215Controller` of de Feetech FD-tool de servo's rechtstreeks aanspreken op `/dev/myserial` (met STM32 als transparante bridge) of moet je de bus fysiek omzeilen?
4. Geeft `MutoLib` toegang tot ruwe servoregisters, of alleen tot hoog-niveau commando's (gait, enkele hoek)?
5. Batterijspanning, temperatuur, stroom per servo — uitleesbaar via `MutoLib` of STM32?
6. Servo-Kp/torque-off instelbaar?

### Software-architectuur
7. Rust of Python — beslissen ná vraag 1–4. Zwaartepunt verschuift naar Python **als** MutoLib de enige toegangsweg is (dan heeft een Rust-rewrite van de busdriver geen zin, je zit toch op hun Python-laag) — dit is een nieuw argument sinds vandaag.
8. Welke delen van `duck-control`/`duck-ipc-proto` blijven zinvol als je noodgedwongen op MutoLib zit in plaats van een eigen bus-driver? (Antwoord: observatie/policy/safety-laag blijft identiek bruikbaar; alleen `bus.rs`-equivalent wordt een MutoLib-wrapper i.p.v. rustypot.)

### RL / sim-to-real
9. mjlab/microduck_rl forken — MJCF van Muto nog niet gebouwd. Wie/wat levert de STL's voor de 18-DOF-structuur (Yahboom CAD, zelf meten)?
10. Obs/action-dimensies (66/18-voorstel uit porting-matrix) vastleggen vóór trainingscode.

### Multi-robot
11. **Herzien deze sessie:** ROS_DOMAIN_ID-aanpak testen met twee Muto's (als er al twee zijn, anders simuleren met twee namespaces op één toestel) vóór er over BLE wordt nagedacht.
12. Welk deel van chorale's conductor-logica (settle, stale, deterministische id-based leiderschap) wil je als aparte, transportonafhankelijke module bouwen zodat route A en B'm allebei kunnen gebruiken?

---

## 4. Voorstel voor de vakantieperiode (geen hardware nodig)

Dingen die zonder de robot te doen zijn, in volgorde van nuttigheid:

1. **MutoLib-broncode ophalen en lezen** (Google Drive-link in de officiële repo) — dit beantwoordt vraag 1, 2, 4, 5, 6 zonder hardware, puur door de Python-broncode te lezen.
2. **GitHub/HF watch instellen** op `pollen-robotics/microduck`, `microduck_rl`, en de `microduck-policies`-organisatie op Hugging Face (zoals eerder afgesproken) — nu ook een watch op eventuele MutoLib-updates.
3. **mjlab lokaal draaien** (geen Muto-hardware nodig) om het RL-framework te leren kennen vóór je een Muto-MJCF hebt — train desnoods eerst een losse Microduck-policy om de pipeline te snappen.
4. **Obs/action-schema (66/18) verder uitwerken** op papier, inclusief hoe lichaamshoogte/roll/pitch voor een hexapod zinvoller ingevuld kan worden dan bij een tweevoeter.
5. **Deze twee wiki-pagina's opzetten** op je Muto-GitHub — pagina 1 (porting-matrix) en pagina 2 (dit document) zijn er klaar voor.

## 5. Wat wacht tot je terug bent

- Alle metingen die fysieke toegang tot de servobus vereisen (STM32-doorvoer, bulk-timing, Feetech-protocoltest).
- Alles wat een tweede Muto of een echte ROS_DOMAIN_ID-test met twee draaiende instanties vereist.
