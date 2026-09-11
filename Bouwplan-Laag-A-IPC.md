# Muto Companion — Bouwplan Laag A: IPC-compatibiliteit met Microduck

Datum: 2 september 2026
Doel: Muto kan `robot.*`-berichten in Microduck's eigen JSON-RPC-dialect versturen/ontvangen, gecoördineerd via een chorale-achtig discovery-patroon — zonder te wachten op de onopgeloste servo-bus-vragen uit de porting-matrix.
Aanname: transport wordt LAN/WiFi (niet BLE — zie strategiedocument §"herziening multi-robot"), dus geen ROS2/DDS-afhankelijkheid richting Microduck, die geen ROS draait.

---

## Waarom dit los staat van fase 1

Alles hier praat tegen `MutoLibCore`'s **al-stabiele** gait-commando's (forward/back/turnleft/turnright/stop) — dezelfde die nu al in productie draaien via `muto_driver_fixed.py`. Geen 0x41, geen per-servo-schrijven, dus de device-dropout-bug is hier niet relevant. Dit is een nieuwe laag bovenop bestaande, werkende code, geen vervanging.

---

## Stage 1 — Berichtformaten overnemen (geen hardware, kan nu)

**Bijgewerkt 2 september 2026 met exacte gegevens uit `microduck-mcp`'s `protocol.ts`, die het `duck-ipc-proto`-vocabulaire 1-op-1 overneemt (commit-pinned tegen upstream):**

- `robot.move` — velden zijn **`{vx, vy, vyaw}`** (m/s, m/s, rad/s), niet `wz` zoals eerder aangenomen.
- `robot.head` — `{neck_pitch, head_pitch, head_yaw, head_roll}` — niet relevant voor Muto (geen kop), maar goed om te weten dat dit apart van `robot.move` staat.
- `robot.do` — skills: `ground_pick`, `kick_left`, `kick_right`, `sit_toggle`, `roulade`. Muto's equivalent-set wordt kleiner: `sit_toggle` (staan/zitten, al beschikbaar via MutoLibCore's `height()`), en de nieuwe `wave`-skill (stage 2b) als Muto-specifieke toevoeging — geen kick/roulade/ground_pick-equivalent nodig tenzij je dat expliciet wilt.
- `robot.sound` — tags: `alarm`, `greet`, `inquire`, `peck`, `chirp`, `coo`, `wheee`. Muto heeft een buzzer (0x18/0x19), dus een kleine subset hiervan (bv. `alarm`/`greet`) is goedkoop te implementeren als eenvoudige toon-patronen.
- `robot.health`, `robot.init`, `robot.stop`, `robot.subscribe`, `robot.state` — namen ongewijzigd t.o.v. eerdere aanname.
- **API-versionering is serieus genomen bovenstrooms**: v16→v17 voor de policy-channel-methodes, met een expliciet "your daemon is too old"-gedrag i.p.v. een ruwe JSON-RPC-fout. Overweeg dit patroon over te nemen zodra Laag A een eigen versienummer krijgt.

1. Bouw Python `dataclass`/`pydantic`-modellen die deze exacte veldnamen gebruiken — niet een eigen interpretatie.
2. Negeer bewust: `robot.policies`/`robot.loadPolicy` (Laag B, niet nu), mouth/theremin/chorale-specifieke velden.

**Deliverable:** `muto_ipc_types.py` — geen robotcode, puur schema.

## Stage 2 — Muto-service-skeleton (geen hardware, kan nu)

Een Python-daemon (`mutod.py`) die:
- Luistert op een Unix-socket of TCP-poort (JSON-RPC, zoals Microduck).
- `robot.move(twist)` → **stub** die alleen logt welke gait-commando aangeroepen zou worden (forward/back/turnleft/turnright/stop, op basis van het teken van vx/vy/wz — exact de logica die al in `muto_driver_fixed.py` staat).
- `robot.state` → stub die een vaste/nep-toestand teruggeeft.
- `robot.health` → deadman-logica (laatste intent-tijdstip, net als `duck-control::safety`), transportonafhankelijk dus nu al te bouwen en te testen.
- `robot.subscribe` → periodieke push van `robot.state`.

**Dit is volledig testbaar op je laptop, zonder Pi.**

## Stage 3 — Discovery: UDP-beacon in plaats van BLE (geen hardware, kan nu)

Microduck's chorale gebruikt BLE omdat eendjes geen gedeeld netwerk hebben. Muto en een toekomstige Microduck op hetzelfde LAN wél — dus vervang BLE door **UDP-broadcast**, met exact hetzelfde coördinatiepatroon uit chorale:
- Idle-beacon: robot-ID, capabilities, ip:poort, tijdstempel — elke ~1,5s (zelfde interval als chorale's `IDLE_HEARTBEAT`).
- `PEER_STALE` (3s) — peer die niets meer stuurt telt niet meer mee.
- `SETTLE` (1,5s) — pas na settle-periode een rol claimen (voorkomt "solo chorale"-probleem).
- Deterministisch leiderschap: laagste ID leidt, geen verkiezing.
- **Opt-in default-uit**, zoals chorale's `[chorale] accept` — een Muto die niet expliciet is ingesteld om te reageren, blijft doof voor beacons van andere robots.

Dit is een klein, zelfstandig Python-mod罆ule, te testen met twee lokale processen op verschillende UDP-poorten — geen robot nodig.

## Stage 4 — Echte tegenpartij: `microduck-mcp` als testbron (geen hardware, kan nu)

**Bijgewerkt 2 september 2026 — concrete keuze gemaakt na vergelijking met alternatieven.** `joeynyc/microduck-mcp` blijft dicht bij `duck-ipc-proto` (commit-pinned) en heeft twee bruikbare transports zonder robot:
- `mock` — instant, canned state, geen dependencies. Beste keuze om te starten: valideert of `mutod.py` de juiste berichtvorm herkent.
- `sim` — headless CPU MuJoCo met de **echte officiële ONNX-policies** via een Python-sidecar. Nog niet nodig voor Laag A, maar meteen bruikbaar zodra Laag B relevant wordt.

(Overwogen en afgewezen als primaire bron: `meckie-duck-gateway` — vertaalt `duck-ipc-proto` al naar een eigen vereenvoudigd REST-schema, dus minder geschikt als brontest voor het ruwe JSON-RPC-contract. Wél overnemen: hun deadman-patroon, zie hieronder.)

Test-opzet: `microduck-mcp` (mock-transport) ↔ jouw `mutod.py`, over hetzelfde JSON-RPC. Dit valideert protocolcompatibiliteit tegen een **actueel gehouden** referentie-implementatie (commit-pinned tegen upstream), niet tegen je eigen aannames.

**Deadman-patroon over te nemen in `robot.move`:** `meckie-duck-gateway`'s ontwerp is concreet en goed: één bericht stuurt de intent op 20Hz voor 600ms, daarna zakt de snelheid automatisch naar nul tenzij er een nieuw bericht komt. *"A dead client is a stopped duck — at both ends, on purpose."* Bouw dit letterlijk zo in `mutod.py`'s `robot.move`-handler, in plaats van een apart timeout-mechanisme te ontwerpen.

## Stage 5 — Pas als laatste stap: stub vervangen door echte MutoLibCore-calls (hardware nodig)

`robot.move`'s stub-logging vervangen door de daadwerkelijke `muto.forward()/turnleft()/...`-aanroepen. Dit is het enige onderdeel van dit hele bouwplan dat op de robot moet draaien — en het is een kleine, geïsoleerde swap omdat stages 1–4 het contract en de coördinatielogica al hebben vastgelegd en getest.

## Stage 2b — Extra skills op basis van bestaande bouwstenen (geen hardware voor het ontwerp, wel voor de test)

**Voorpoot-zwaai i.p.v. snavel (`robot.do("wave")`-equivalent).** Microduck's snavel is een niet-dragende joint, expliciet buiten de obs/actie-set gehouden (`MOUTH_INDEX`). Muto's voorpoten zijn wél dragend, dus deze skill **moet gated worden op stilstand** — dezelfde constructie als Microduck's eigen sit/kick/roulade-skills, die alleen bij `twist_magnitude == 0` draaien. Implementatie-volgorde:
1. Test bij terugkomst eerst de bestaande 0x3E-performance-groepen "greet" en "wave" — als die al een voorpoot-gebaar in stand-houding zijn, is dit één regel bedrading (`robot.do("wave")` → `muto.action(id)`), geen nieuwe ontwikkeling.
2. Zo niet: bouw een nieuwe skill in `mutod.py` die eerst controleert of de robot stilstaat en in stand-houding is, en anders het verzoek negeert of eerst een stop afdwingt — analoog aan `control.rs`'s prioriteitsketen.

**Zijwaartse gait.** Twee routes, in volgorde van voorkeur:
1. **Test eerst of `phoenix_gait.py` het al kan.** De `_foot_delta()`-fix ontkoppelde translatierichting van mount-hoek en zette hem vast op wereldframe-assen (+x=rechts, +y=voorwaarts) — dat is architecturaal al generiek genoeg voor willekeurige richting, alleen nooit expliciet zijwaarts getest (enkel voor/achteruit-yaw-drift is gemeten). Mogelijk is dit dus al "gratis" bruikbaar door simpelweg een niet-nul `vx`-component door dezelfde tripod-loop te sturen.
2. **Terugval:** de ingebouwde baseboard-commando's `left(step)`/`right(step)` (MutoLibCore, adres 0x14/0x15) bestaan al en werken, maar hebben vermoedelijk dezelfde stijfheid/drift-gevoeligheid die de ingebouwde voor/achteruit-gait had vóór de `phoenix_gait.py`-verbetering.

In `robot.move`'s twist (vx, vy, wz) is dit al voorzien als protocolveld — geen schema-wijziging nodig, alleen de implementatie erachter.

---

## Architectuurbeslissing — één schrijver naar `/dev/myserial` (vastgelegd 2 september 2026)

Microduck's `robotd`-principe: precies één proces bezit het schrijfrecht naar de hardware, afgedwongen door de compiler (`Safety` is de enige houder van een `RobotIo`). Bij Muto is dat nu **niet** het geval — bekende bron van eerdere problemen: `app_muto.py` moest al eerder handmatig gekilld worden voor directe serial-toegang, en minstens één meetsessie is gecorrumpeerd door een `app_muto.py`-conflict.

Met `mutod.py` erbij zouden er potentieel **drie** schrijvers zijn: `muto_driver_fixed.py` (ROS2/cmd_vel), `app_muto.py` (Yahboom's eigen app), en `mutod.py` (companion-IPC). Besluit:

- **`mutod.py` wordt de enige eigenaar van de MutoLibCore-schrijftoegang.**
- `muto_driver_fixed.py` (ROS2-kant) stuurt zijn `cmd_vel`-berichten voortaan door naar `mutod` (lokale aanroep of klein intern IPC-kanaal) in plaats van zelf rechtstreeks naar `/dev/myserial` te schrijven.
- Dit maakt **"`app_muto.py` permanent uitschakelen bij boot"** (al langer een openstaand punt in het strategiedocument) triviaal: met één daemon als enige eigenaar heeft `app_muto.py` sowieso geen rol meer, dus kan het gewoon uit de opstartketen.
- Dit besluit ligt vóór stage 2's implementatie — bouw `mutod.py` vanaf het begin als de centrale schrijver, niet als nog een vierde partij die er later bij moet.

Startmechanisme (`systemd` vs. het huidige handmatige `muto_slam_start.sh`) is een kleinere vervolgvraag, nog open.

## Stage 2c — Camerarol: gericht kijken, niet navigeren (vastgelegd 2 september 2026)

Analoog aan Microduck's eigen rolverdeling (*"camera = direction, ToF = distance, BLE beacon = identity + presence"*): LiDAR/odometrie blijven eigenaar van het novelty-grid-wandelen (stage 2's Rondlopen-toestand), de camera wordt gereserveerd voor dingen die alleen beeld kan geven.

Twee concrete toepassingen:
1. **Gericht kijken tijdens Interactie.** Zodra de voorpoot-zwaai-skill (stage 2b) triggert, laat de camera de gedetecteerde persoon/robot volgen (kop/richting), zodat het gebaar ook visueel "naar iets toe" gebeurt in plaats van in het niets. Bestaande Yahboom-visiontools (face detection, color following) zijn hier vermoedelijk al voor bruikbaar zonder nieuwe ontwikkeling.
2. **Bearing-naar-Microduck, als aanvulling op UDP-discovery.** UDP-broadcast (stage 3) geeft, net als Microduck's BLE, alleen aanwezigheid en (indirect) afstand — geen richting. Een klein camera-detectiemodel (zelfde soort opzet als Microduck's `duck-detect`: klein, één klasse, gericht op de eigen partnerrobot) zou de richting kunnen leveren die UDP niet geeft. Dit is een latere uitbreiding, niet iets voor de eerste versie van Laag A — noteren als vervolgstap zodra de basis-IPC en discovery werken.

Beide blijven ondergeschikt aan LiDAR/odometrie voor alles wat met bewegen door de ruimte te maken heeft — de camera stuurt nooit het novelty-grid of de obstakelvermijding aan.

---

| Stage | Nodig | Kan tijdens vakantie? |
|---|---|---|
| 1. Berichtformaten | `duck-ipc-proto`-bron (al gecloned) | Ja |
| 2. Service-skeleton met stubs | Python | Ja |
| 3. UDP-discovery, chorale-patroon | Python, 2 lokale processen | Ja |
| 4. Test tegen echte `robotd` (FakeIo) | Rust toolchain, `cargo run` | Ja |
| 5. Stubs → echte MutoLibCore-calls | De robot | Nee — enige stap die wacht |

Vier van de vijf stages zijn dus nu al te doen. Het companion-doel op IPC-niveau is voor het grootste deel een softwareproject dat niet op fase-1-hardwarewerk hoeft te wachten.
