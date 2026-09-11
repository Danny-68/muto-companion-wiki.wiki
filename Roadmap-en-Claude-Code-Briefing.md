# Muto Companion — Status & Roadmap (briefing voor Claude Code)

Datum: 11 september 2026
Doel van dit document: een volledig zelfstandig startpunt, zodat een nieuwe sessie (Claude Code) kan beginnen met bouwen zonder de hele geschiedenis opnieuw te hoeven doorlopen.

---

## 0. Project in één alinea

Muto RS (Yahboom hexapod, Pi 5 + STM32F103RCT6-baseboard + 18× CSPower bus-servo's) krijgt een companion-laag geïnspireerd op — niet gekopieerd van — Pollen Robotics' Microduck-architectuur (open-source, Rust, `duck-control`/`robotd`/`duck-ipc-proto`). Doel: eigen gedrag (rondlopen, interactie, gebaren) plus latere communicatie/coördinatie met een fysieke Microduck (levering ~december 2026). Fase 1 (hardware-protocol volledig doorgronden) is per vandaag afgerond.

---

## 1. Fase 1 — Resultaat: het complete, geverifieerde protocol

Alles hieronder is **getest op de echte robot**, niet afgeleid uit documentatie alleen.

### 1.1 Frame-formaat (STM32-baseboard, `/dev/myserial`, 115200 baud, 8N1)

```
Commando (Pi → STM32):  0x55 0x00 | lengte | 0x01(write)/0x02(read) | adres | data... | checksum | 0x00 0xAA
Antwoord  (STM32 → Pi):  0x55 0x00 | lengte | 0x12(data-return)      | adres | data... | checksum | 0x00 0xAA

lengte    = (aantal databytes) + 8
checksum  = 255 - ((lengte + mode + adres + som(databytes)) % 256)
```

Python-referentie-implementatie (gevalideerd, hergebruik dit):
```python
def _cs(*b):
    return (0xFF - sum(b)) & 0xFF

def send_cmd(ser, addr, data_bytes):
    length = len(data_bytes) + 0x08
    mode = 0x01  # write
    value_sum = sum(data_bytes)
    checksum = (255 - ((length + mode + addr + value_sum) % 256)) & 0xFF
    tx = [0x55, 0x00, length, mode] + [addr] + data_bytes + [checksum, 0x00, 0xAA]
    ser.write(bytes(tx))
```

### 1.2 Adrestabel (definitief)

| Adres | Naam (MutoLibCore) | Richting | Functie | Status |
|---|---|---|---|---|
| 0x06 | RESET | write | Standing posture / reset | Gebruikt, werkt |
| 0x12-0x17 | FORWARD/BACKWARD/SHIFT_L/R/TURN_L/R | write | Gait-commando's | Stabiel, in productie |
| 0x26 | TORQUE_ON | write | Torque aan (servo_id, 0=alle) | Gevalideerd |
| 0x27 | TORQUE_OFF | write | Torque uit (servo_id, 0=alle) | Gevalideerd |
| **0x40** | MOTOR | write | **Eén servo naar hoek, `[servo_id, angle&0xFF, runtime_lo, runtime_hi]`** | **Veilig, 10/10 stress-test zonder fouten** |
| 0x41 | LEG | write | Drie servo's van één poot tegelijk | **⚠️ VERMIJDEN — veroorzaakte ooit `OSError: No such device`. Gebruik 3× 0x40 in plaats hiervan, functioneel gelijkwaardig, getest veilig.** |
| **0x50** | MOTOR_ANGLE | read | **Bulk-read: ALLE 18 servo-hoeken in één transactie, 18 databytes** | **Bevestigd, ~27ms round-trip** |
| 0x60 | ATTITUDE_ANGLE | read | **IMU (roll/pitch/yaw), NIET servo-gerelateerd — negeert ID-parameter** | Bevestigd; dataframe (8 databytes) nog niet ontcijferd |
| 0x61 | IMU_RAW | read | Ruwe 9-axis IMU data | Niet getest |
| 0x3E | ACTION | write | 9 performance-actiegroepen (reset/stretch/greet/wave/spin/...) | Niet getest — **kandidaat voor de "wave"-skill, test dit eerst voor je iets nieuws bouwt** |

### 1.3 Servo-ID-mapping en eenheid

- ID 1-18, drie per poot: coxa/femur/tibia.
- Poot-volgorde: RF=[1,2,3], RM=[4,5,6], RR=[7,8,9], LR=[10,11,12], LM=[13,14,15], LF=[16,17,18].
- Bus-architectuur: USART2 (rechterpoten, ID 1-9), USART3 (linkerpoten, ID 10-18) — beide via de STM32, niet direct door de Pi aan te spreken.
- **Hoek-eenheid: signed int8, graden** (`byte - 256` als byte > 127). Gevalideerd via commando→lezen-vergelijking, <4° afwijking.
- **0x50's 18 databytes = servo 1 t/m 18 op volgorde**, elk 1 byte, signed.

### 1.4 Timing (gemeten, niet geschat)

| Operatie | Tijd |
|---|---|
| 1× `read_motor()` (0x50, alle 18 servo's) | 27,3ms gemiddeld (25-28ms bereik) |
| 1× `motor()` write (0x40) | 0,02ms (transmissie; werkelijke bewegingstijd via `runtime_ms`-parameter) |
| **Volledige control-tick (1 read + N writes)** | **~27-28ms, gedomineerd door de read** |

**Conclusie: richt een control loop in op ~20-25Hz (40-50ms cyclustijd), niet op Microduck's 50Hz (20ms).** Dit is een harde hardwarelimiet van de STM32-bulk-read, niet van de Pi.

### 1.5 Al bestaande, werkende code (niet opnieuw bouwen)

- `/home/pi/foot_contact.py` — contact-detectie. **Gebruikt nu nog 0x60 (fout, was IMU niet servo) — moet herbouwd worden op 0x50.** Retry-logica en threading-structuur zijn wel herbruikbaar.
- `phoenix_gait.py` — eigen tripod/ripple/wave/centipede gait-engine, gebruikt runtime-register (0x2C/2D) voor 18ms hardware-interpolatie. Werkt, yaw-drift ruim beter dan firmware-gait.
- `body_pose.py` — breathe/sweep/circle/periscope met IK-degradatie.
- `muto_driver_fixed.py` — huidige ROS2/cmd_vel-driver, gebruikt alleen simpele gait-commando's (0x12-0x17).
- `muto_driver_v2.py` — yaw-drift-fix via odometrie, **klaar maar nog niet gedeployed.** Losse, onafhankelijke taak.
- `app_muto.py` — Yahboom's eigen app. **Moet permanent uit de opstartketen zodra `mutod.py` bestaat** (voorkomt poort-conflicten, is al eerder een probleem geweest).
- `MutoLibCore.py` (in Docker, `/usr/local/lib/python3.10/dist-packages/muto_hexapod_lib/core/`) — bevat `motor()`, `read_motor()`, `Servo_torque_on/off()`, `reset()`, gait-methodes. Broncode is leesbaar, geen reverse engineering nodig.

---

## 2. Architectuurbeslissingen (vastgelegd, niet heropenen zonder reden)

1. **`mutod.py` wordt de enige schrijver naar `/dev/myserial`.** `muto_driver_fixed.py` stuurt zijn `cmd_vel` door naar `mutod` i.p.v. zelf te schrijven. `app_muto.py` gaat uit de opstartketen.
2. **IPC-schema volgt `duck-ipc-proto`** (Rust, Pollen Robotics), maar geïmplementeerd in Python — geen Rust-dependency nodig voor deze laag. Veldnamen: `robot.move` = `{vx, vy, vyaw}`, skills via `robot.do`.
3. **Discovery via UDP-broadcast**, niet BLE — Muto en een toekomstige Microduck delen een LAN. Coördinatiepatroon (settle/stale/deterministisch leiderschap) van chorale overnemen, transport aanpassen.
4. **Camera is ondergeschikt aan LiDAR/odometrie** voor beweging — camera alleen voor gericht kijken tijdens interactie en (later) bearing-naar-Microduck.
5. **Control-looptempo: ~20-25Hz**, niet 50Hz (zie §1.4).
6. Taalkeuze voor `mutod.py`: **Python.** MutoLib is Python, het protocol is nu volledig eigen (geen Rust-crate-hergebruik nodig zoals aanvankelijk overwogen bij Microduck-vergelijking), en de control-rate (20-25Hz) heeft geen Rust-prestaties nodig.

---

## 3. Roadmap — volgende fasen

### Fase 2 — `mutod.py`: de kern-daemon (eerstvolgende stap)

**Doel:** één Python-proces dat de enige eigenaar is van `/dev/myserial`, met een schone interne API die alle volgende fasen op bouwen.

**Deliverables:**
- `mutod/protocol.py` — frame-opbouw, checksum, adrestabel als constanten (herbruik §1.1-1.3 hierboven).
- `mutod/hal.py` — `MutoHAL`-klasse: `read_all_angles() -> dict[servo_id, degrees]`, `write_servo(id, angle, runtime_ms)`, `write_leg(leg_name, [a1,a2,a3], runtime_ms)` (intern als 3× `write_servo`, NOOIT 0x41), `torque(on: bool, servo_id=0)`, `reset_posture()`.
- `mutod/safety.py` — deadman-timer (geen intent binnen X ms → torque niet uit, maar wel stoppen met bewegingscommando's versturen), NaN/bereik-check op inkomende hoeken vóór ze naar `write_servo` gaan.
- `mutod/daemon.py` — hoofdproces: control-loop op ~25Hz (40ms tick), leest huidige state via `read_all_angles()`, past pending commands toe.
- Unix-socket of lokale TCP-poort waar `muto_driver_fixed.py` straks naartoe kan schrijven (nog geen volledig JSON-RPC nodig in fase 2 — een simpel intern kanaal volstaat, JSON-RPC komt in fase 3).

**Acceptatiecriteria:**
- `mutod.py` start, opent `/dev/myserial` exclusief (fail loud als de poort al bezet is — dat detecteert een `app_muto.py`-conflict meteen).
- Draait een control-loop die continu `read_all_angles()` aanroept zonder te crashen (langdurige stabiliteitstest, minstens 10 minuten).
- `app_muto.py` staat uit (verwijderd/uitgeschakeld in de opstartketen).

### Fase 3 — IPC-laag (JSON-RPC, `duck-ipc-proto`-compatibel schema)

**Deliverables:**
- `mutod/ipc_types.py` — Python-dataclasses/pydantic-modellen voor `robot.move` (`vx,vy,vyaw`), `robot.state`, `robot.health`, `robot.do` (skills), `robot.stop`, `robot.subscribe`.
- `robot.move` vertaalt `(vx,vy,vyaw)` naar gait-commando's (0x12-0x17) — niet naar losse joint-writes, dat blijft voor Laag B (RL) later.
- Deadman-patroon: intent verloopt na ~600ms zonder nieuw bericht (patroon uit `meckie-duck-gateway`, zie eerdere sessie).
- Testtegenpartij: `joeynyc/microduck-mcp`'s `mock`-transport — valideer dat `mutod`'s berichten door een onafhankelijke, actueel-gehouden referentie-implementatie worden herkend.

**Acceptatiecriteria:**
- Twee lokale processen (mock-microduck-client ↔ `mutod`) wisselen `robot.move`/`robot.state`/`robot.health` succesvol uit.
- Deadman-timeout aantoonbaar: stop met berichten sturen → robot stopt vanzelf.

### Fase 4 — Discovery & coördinatie (UDP-beacon)

**Deliverables:**
- `mutod/discovery.py` — UDP-broadcast beacon (robot-ID, capabilities, ip:poort, tijdstempel), interval ~1,5s.
- Settle-window (1,5s) en stale-timeout (3s), deterministisch leiderschap (laagste ID), naar analogie van chorale — eigen payload, niet hun muziek-specifieke een.
- **Opt-in default-uit**: een Muto reageert pas op beacons van andere robots als dat expliciet is ingeschakeld.
- Testbaar met twee lokale processen op verschillende UDP-poorten (geen tweede robot nodig).

### Fase 5 — Gedragslaag (state machine)

**Deliverables:**
- `mutod/behavior.py` — centrale state machine met vier toestanden: Rust, Rondlopen, Interactie, Laag batterij. Eén beslisser die batterijniveau/tijd-sinds-interactie/aanwezigheid van andere robots als *input* neemt, niet losse if-else-ketens.
- **Rondlopen: novelty-grid-wandelroutine** — visit-count-raster (cel ~20cm) op basis van odometrie, richtingskeuze op LiDAR-vrije-ruimte × onbezocht-score. Geen Nav2-afhankelijkheid nodig.
- `robot.state`'s `mode`-veld rapporteert de huidige toestand naar buiten (koppelt aan fase 3's IPC).

### Fase 6 — Extra skills (goedkope wins, test eerst vóór bouwen)

- **Voorpoot-zwaai**: test eerst 0x3E (ACTION, performance-groepen) op "greet"/"wave" — mogelijk al klaar zonder nieuwe code. Zo niet: nieuwe skill, gated op stilstand (twist_magnitude==0 + stand-houding), analoog aan Microducks eigen prioriteitsketen.
- **Zijwaartse gait**: test eerst of `phoenix_gait.py`'s wereldframe-translatie (na de mount-hoek-fix) al generaliseert naar zijwaartse richting — waarschijnlijk grotendeels gratis. Terugval: ingebouwde `SHIFT_LEFT`/`SHIFT_RIGHT` (0x14/0x15).
- **Contact-detectie herbouwen** op 0x50 (bulk-read, servo-positiefout) i.p.v. het foutieve 0x60-gebruik in de huidige `foot_contact.py`.
- **Camera-gerichtheid tijdens interactie** — bestaande Yahboom face/color-detection, geen nieuwe CV-stack nodig.

### Fase 7 — Laag B: RL / joint-level control (grotere, latere stap)

**Voorwaarden vóór starten:** fase 2 (`mutod.py`) stabiel en getest, en een bewuste keuze dat joint-level RL-control daadwerkelijk gewenst is naast de gait-commando-aanpak van fase 2-6 (dit is een fundamenteel andere besturingsstijl, geen incrementele uitbreiding).

- Obs/actie-schema ontwerpen voor een hexapod (18 joints, dus obs/actie-dimensies anders dan Microducks 61/14) — lichaamshoogte/roll/pitch invullen op hexapod-manier.
- Muto-MJCF bouwen (CAD/meetgegevens nodig, nog niet aanwezig).
- `microduck_rl` forken, robotmodel vervangen, **`env.step`-tijd aanpassen aan Muto's ~40-50ms** (niet Microducks 20ms — zie §1.4, dit is een keiharde correctie op de standaardconfiguratie).
- Trainingsstack (mjlab, WSL2/RTX 5080) is al bevestigd werkend — geen installatieproblemen te verwachten.
- Inferentie: TensorRT overwegen i.p.v. ONNX Runtime, gezien de Jetson Orin Nano in de stack (Microduck heeft dit niet nodig, wij mogelijk wel).

### Fase 8 — Multi-robot met echte Microduck (na levering, ~december 2026)

- Bearing-naar-Microduck via camera (klein eigen detectiemodel, analoog aan `duck-detect`) als aanvulling op UDP-discovery, die geen richting geeft.
- Chorale-equivalent testen tegen de echte Microduck-hardware i.p.v. alleen mock-transports.

---

## 4. Watchlist (doorlopend, geen aparte fase)

- GitHub: `pollen-robotics/microduck`, `microduck_rl`, `joeynyc/awesome-microduck`.
- Hugging Face: `microduck-policies`.
- Specifiek uit awesome-microduck: `microduck-mcp`, `meckie-duck-gateway`, `quackd` (LLM-goal-planning, relevant naast bestaande Dify-integratie).
- Yahboom: geen updates te verwachten (bevestigd, definitief) — niet blijven checken.

---

## 5. Wat NIET te doen

- Geen `leg_motor()`/0x41 gebruiken in nieuwe code — altijd 3× `motor()`/0x40.
- Geen 0x60 gebruiken voor servo-feedback — het is IMU.
- Geen 50Hz-controlrate aannemen zonder de 27ms-bulk-read-limiet te respecteren.
- Geen BLE-stack bouwen voor discovery — UDP volstaat voor het LAN-scenario.
- Niet wachten op Yahboom voor firmware-updates — die komen niet.
