# Microduck → Muto Porting Matrix v0.1

Datum: 2 september 2026
Bron: `pollen-robotics/microduck` @ main (clone van vandaag), Apache-2.0
Status: eerste ontleding, nog niet geverifieerd tegen Muto-hardware

Legenda: **1:1** = letterlijk overnemen · **PORT** = zelfde ontwerp, nieuwe implementatie · **VERVANG** = Muto-equivalent · **NIET** = voorlopig niet nodig · **?** = nog onderzoeken

---

## 0. Wat de repo werkelijk is

19 Rust-crates, ~80k regels. Maar de kern die je nodig hebt is klein:

| Crate | Regels | Wat het is | Verdict |
|---|---|---|---|
| `duck-control` | 3.186 | **De control core**: bus, imu, io (HAL-trait), obs, policy, safety, fall, model. Geen tokio, geen socket, geen systemd. | **PORT** – dit is het hele project |
| `robotd` | 9.123 | Daemon-schil rond duck-control: tick-loop, IPC, skills, health. ~2.750 regels zijn eend-specifiek (chorale, theremin, sound) | **PORT** kern (~4k), **NIET** de rest |
| `duck-ipc-proto` | 4.864 | Het JSON-RPC-contract: alle methodes, types, joint-volgorde | **1:1** (minus mouth/theremin/chorale) |
| `robotd-params` | 2.069 | Param-registry (gains, action_scale, filters) uit TOML | **1:1** |
| `kinematics` | 1.929 | FK/IK van de eend | **VERVANG** door je bestaande Muto-IK |
| `odometry` | 348 | Dead-reckoning uit policy-command + IMU | **PORT** |
| `configd` | 4.071 | Wifi + identiteit via NetworkManager | **1:1** of NetworkManager op de Pi |
| `updater` | 18.205 | Gesigneerde releases, health gate, rollback | **NIET** (fase 6+) |
| `btd` / `padd` / `mediad` | ~10k | BLE-transport, gamepad, WebRTC-camera (Rockchip MPP) | **VERVANG**: ROS 2 / Foxglove voor dev; gamepad later |
| `tof` / `duck-detect` / `pet-detect` | ~3.5k | 8×8 ToF-matrix, RKNN-NPU-detector | **VERVANG** door perceptiond (Astra + LiDAR; Jetson later) |
| `robotctl` / `duckctl` / `xtask` | ~17k | CLI's en build-tooling | **1:1** robotctl (spreekt het contract), rest **NIET** |
| `policies/` | 9 × .onnx | alpha_walking, alpha_stand, sitstand, ground_pick, kicks, roller, roulade | **NIET** – 15-DOF biped, onbruikbaar op 18-DOF hexapod |

**Conclusie:** het architectuurdocument is 40 secties; de code die telt is ~7k regels met een harde grens (`RobotIo`).

---

## 1. De HAL-grens: `RobotIo` (duck-control/src/io.rs)

Dit is letterlijk je *Muto Hardware Abstraction Specification*. Alles boven deze trait is hardware-onafhankelijk.

**Update 2 september 2026, derde en definitieve correctieronde — nu met Yahboom's officiële antwoord en het volledige CSPower-protocoldocument.**

**🔒 Definitief gesloten door Yahboom (citaat uit hun antwoord):**
- *"We currently have no plans to update the firmware to expose this [current] register."* — stroomuitlezing (0x51) komt er niet, permanent.
- *"Command 0x50: This command returns the actual measured feedback angle from the servo, not the commanded target angle."* — **het leesadres is dus 0x50**, niet 0x60. Zie waarschuwing hieronder.
- *"There is no such command in the current protocol to read all 18 servo angles in a single transaction. You will need to continue polling them individually."* — **geen bulk-read, definitief bevestigd, geen aanname meer.**
- Yahboom bevestigt bovendien dat de positiefout-methode (commanded vs. actual via 0x50) *"can work in principle"* — externe validatie van de al-werkende contact-detectie.

**✅ DEFINITIEF OPGELOST (hardwaretest, 11 september 2026): 0x50 is de enige servo-leesmethode, en het is een BULK-read van alle 18 servo's in één frame.** 0x60 is géén per-servo-adres — het is de IMU-uitlezing (roll/pitch/yaw), en negeert het "servo-ID"-byte volledig. Bewijs: bij volledig stilstaande robot bleef 0x60's waarde niet stabiel maar dreef gestaag (44→58 over enkele seconden), identiek voor elk ID-parameter (1,2,3,6,9,12,18) — exact het gedrag van een langzaam driftende tilt-sensor, niet van 18 verschillende servo's. De eerdere sessie die "0x60 voor servohoek" gebruikte (`foot_contact.py`) werkte toevallig, doordat het lichaam licht kantelt wanneer een poot wordt opgetild — geen directe servo-uitlezing, een zijdelings, onbetrouwbaar effect.

**Consequentie voor `foot_contact.py`:** moet herbouwd worden op 0x50 bulk-read (bevestigd: reageert direct op echte jointbeweging, getest door RF-poot handmatig door het volledige bereik te bewegen met torque uit). 0x60 blijft in gebruik, maar uitsluitend voor lichaamsoriëntatie (IMU) — relevant voor de `projected_gravity`-term in het RL-obs-schema en toekomstige fall-detection, niet voor joint-feedback.

**Nog open:** de exacte schaalfactor van 0x50's per-servo bytes (0-255, richting/offset per joint nog niet eenduidig uit regressie af te leiden — coxa/femur/tibia lijken elk hun eigen nulpunt/richting te hebben, wat te verwachten is bij drie verschillende monteerhoeken per poot). En: het IMU-dataframe van 0x60 (8 databytes, vermoedelijk meerdere 16-bit waarden) moet nog ontcijferd worden vóór het bruikbaar is in de obs-vector.

**CSPower-registerkaart (uit `德晟串口智能舵机协议文件_v4_01.pdf`, nu volledig gelezen — dit is de laag ónder de STM32-baseboard-laag):**

| CSPower-adres | Register | Type | Range/default | Relevantie |
|---|---|---|---|---|
| 0x05 | Servo-ID | uint8 | 1–250, 254=broadcast | — |
| 0x06 | Stall-protectietijd | uint8 | s, default 3 | Verklaart mogelijk brownout-gedrag bij lang vasthouden |
| 0x10–0x11 | Max torque | uint16 | default 800 | — |
| 0x12 | Snelheidsaanpassing | uint8 | default 30 | Los van het runtime-register hieronder |
| 0x28 | Torque-schakelaar | uint8 | 0=uit, ≠0=aan | Komt overeen met `Servo_torque_on/off` in MutoLibCore |
| 0x2A–0x2B | Doelpositie (write) | uint16 | 0–4095 | Raw servo-counts, **niet graden** |
| 0x2C–0x2D | Runtime | uint16 | ms, 0=max snelheid | **Dit is het register achter je 18ms-truc in `phoenix_gait.py`** |
| 0x2E–0x2F | Huidige stroom (read-only) | uint16 | mA | Bestaat op servo-niveau — STM32-baseboard geeft het alleen niet door, definitief bevestigd door Yahboom |
| 0x38–0x39 | Huidige positie (read) | uint16 | 0–4095 | Raw servo-counts — de STM32-baseboard-laag (0x50) zet dit vermoedelijk om naar iets Pi-vriendelijkers; exacte schaal nog empirisch te bevestigen |

Servo-positie via 0x50 is een **signed int8-waarde in graden** (niet raw 0-4095 CSPower-counts zoals eerder verondersteld) — de STM32-baseboard rekent dus al om naar een mensvriendelijke eenheid. **Bevestigd door directe validatie (11 september 2026):** commando `motor(servo_id, angle, runtime)` (0x40) naar bekende hoeken (-20°..+20° op RF-coxa), teruggelezen via 0x50 bulk-read, gaf een 1:1-overeenkomst met maximaal 4° afwijking (waarschijnlijk mechanische speling, geen protocolfout). Ook bevestigd: `motor()` en de bulk-read `read_motor()` (beide gewoon publiek in MutoLibCore) zijn de veilige, geteste weg om te schrijven/lezen — 0x41 (`leg_motor`, drie servo's tegelijk) blijft de enige bekende risicovolle route.

**🛑 Al opgetreden hardware-risico: OPGELOST (11 september 2026).** Het per-servo schrijfpad (0x41-LEG-commando) veroorzaakte een keer `OSError: [Errno 19] No such device`. **3× `motor()`/0x40 (één losse call per servo) vervangt `leg_motor()`/0x41 volledig** — getest over 10 cycli met wisselende hoeken (±5° tot ±25°), 0 fouten, seriële poort bleef stabiel. `leg_motor()`/0x41 hoeft in een eigen driver nooit meer gebruikt te worden.

**Nieuwe, kleinere observatie (niet blokkerend):** bij grotere commandohoeken (>15-20°) zit een consistente onderschieting tussen doel en gemeten waarde (bv. doel +25° → gelezen +17°), groeiend met de hoek — mogelijk onvoldoende wachttijd vóór terug lezen, mogelijk mechanische weerstand. Relevant voor nauwkeurige pose-tracking in een toekomstige gait-controller, niet voor de veiligheidsvraag.

| Methode | Microduck | Muto (definitief, gevalideerd op hardware) | Verdict |
|---|---|---|---|
| `read() → Sensors` | `sync_read` per tick, ~1-2ms | **`read_motor()` (0x50 bulk, alle 18 servo's in één transactie): 27,3ms gemiddeld, gemeten** | **Gesloten**, maar 15-25× trager dan Microduck |
| `Sensors.velocities[N]` | present_velocity | Niet in Muto-baseboard-protocol. CSPower zelf heeft ook geen apart snelheid-terugmeld-register (0x3A-0x3B "运行速度" staat er wel maar betekenis is zelfs in Yahboom's eigen document met "?" gemarkeerd) | **NIET beschikbaar**, definitief |
| `Sensors.currents_ma[N]` | present_current | CSPower 0x2E-0x2F bestaat, STM32 geeft het niet door — **Yahboom bevestigt: blijft zo** | **NIET beschikbaar via baseboard**, permanent |
| `write(targets[N])` | `sync_write`, ~1-2ms | **`motor()` (0x40, single-servo): 0,02ms transmissietijd — vrijwel gratis om te versturen.** Gait-commando's blijven stabiel; 0x41 (`leg_motor`) blijft instabiel, zie waarschuwing | Schrijven is geen bottleneck |
| `set_gain(kp)` | P-gain | Geen Kp-register in CSPower-document; runtime (0x2C/2D) en snelheid (0x12) zijn het dichtstbijzijnde equivalent | Bevestigd: geen directe Kp |
| `set_torque(on)` | Torque-enable | CSPower 0x28, en/of MutoLibCore's `Servo_torque_on/off` | **1:1**, dubbel bevestigd |

**Fase-1-taak: DEFINITIEF AFGESLOTEN (11 september 2026).**
1. ~~0x50 vs. 0x60~~ **OPGELOST: 0x50 = servo-bulk-read, 0x60 = IMU (los onderwerp).**
2. ~~Round-trip-tijd~~ **GEMETEN: 27,3ms voor een volledige read van alle 18 servo's — zie tabel.**
3. ~~Oorzaak van de 0x41-fout~~ **OPGELOST: 3x motor()/0x40 vervangt leg_motor()/0x41 volledig, 10/10 cycli zonder fouten. FASE 1 IS NU VOLLEDIG AFGESLOTEN.**
4. ~~Schaalfactor~~ **OPGELOST: signed int8 graden, zie §1 hierboven.**

**Conclusie voor de controle-architectuur:** ~20-25Hz (40-50ms) is de realistische bovengrens voor een joint-level control loop, niet Microduck's 50Hz. Dit moet worden meegenomen in elke toekomstige RL-trainingsopzet (mjlab `env.step`-tijd aanpassen) en in het ontwerp van `mutod.py`'s tick-rate.

---

## 2. Observatievector (duck-control/src/obs.rs)

Microduck: `obs[61] → actions[14]`, één layout voor álle alpha-policies. Het bestand noemt zichzelf "highest-risk code in the crate": een verkeerde offset geeft een robot die plausibel omvalt.

| Index | Microduck (61) | Muto-voorstel (v0) | Opmerking |
|---|---|---|---|
| 0..3 | gyro, trunk frame, rad/s | 0..3 idem | uit ICM20948 |
| 3..6 | projected gravity, unit vector | 3..6 idem | uit quaternion |
| 6..20 | joint pos − home (14, mouth excl.) | 6..24 (18) | |
| 20..34 | joint vel (14) | 24..42 (18) | finite difference als servo geen vel geeft – **moet identiek in sim** |
| 34..48 | previous action (14) | 42..60 (18) | |
| 48..51 | vx, vy, vyaw | 60..63 | |
| 51..55 | neck/head (4) | – | hexapod heeft geen kop; **NIET** |
| 55..61 | body x,y (0), z, roll, pitch, yaw (0) | 63..66 body z, roll, pitch | optioneel, handig voor "kijken"/rusten |

Voorstel: **Muto obs = 66, actions = 18.** Dit is tegelijk het contract voor de mjlab-env in `microduck_rl`. Leg dit vast vóór je één regel training schrijft.

---

## 3. Control-pad (robotd/src/control.rs + policy.rs)

| Element | Microduck | Muto | Verdict |
|---|---|---|---|
| Tick | 20 ms period; loop leest snapshots (arc-swap), wacht nooit op IPC | Zelfde | 1:1 |
| targets = home + action_scale × action | ja | ja | 1:1 |
| Low-pass op actie | head 0.5, legs 0.7 — **moet gelijk zijn aan training** | één waarde voor 18 poten, uit je eigen training | PORT |
| Skill-prioriteitsketen | roulade > kick > ground pick > sit/rise > stand > walk | walk > stand > rest (sit) in v0; hexapod-skills later | PORT (sterk vereenvoudigd) |
| Standing-threshold | twist-magnitude < 0.05 → standing-net | idem, maar hexapod kan gewoon één net gebruiken dat stilstaan leert | ? |
| ONNX Runtime | `ort` 2.0-rc, dlopen, pinned 1.28 | onnxruntime (Python of Rust) op Pi 5 | PORT |
| Model-shape-check bij laden | weigert verkeerde obs/action-dims vóór hij live gaat | idem | 1:1 |

---

## 4. Safety (duck-control/src/safety.rs)

Bezit het **enige** write-handle; de borrow checker dwingt af dat policy/arbiter/client geen motor kunnen aansturen. In Python: zelfde structuur, dan discipline i.p.v. compiler — één argument voor Rust.

| Regel | Microduck | Muto | Verdict |
|---|---|---|---|
| NaN/inf → weigeren (niet clampen) | ja | ja | 1:1 |
| Range clamp op actuator-travel (niet per-joint!) | ±π | Yahboom-servo-range; **wel** per-joint limits toevoegen (hexapod-poten botsen op de romp) | PORT+ |
| Deadman: geen intent → velocity 0, "stop is not limp" | ja | ja, nog vanzelfsprekender: hexapod staat statisch stabiel | 1:1 |
| Fall verdict (grav-z, debounced) als rapport | ja | omgevallen hexapod is zeldzaam; wél "op de rug" detectie | PORT |
| Limp-fall (gain omlaag, meerijden) | via set_gain | alleen als servo-Kp instelbaar is | ? |
| Battery-empty → zitten + power cut | 6.6 V | Muto-batterijspanning via STM32 | ? |

---

## 5. IPC-contract (duck-ipc-proto)

JSON-RPC over Unix sockets, één contract voor app, console, gamepad en scripts. Volledige methode-lijst uit de code:

| Namespace | Methodes | Verdict |
|---|---|---|
| `robot.*` | move, look, pose, head, mode, do, enable, init, relax, stop, state, subscribe, health, shutdown | **1:1** (look/head → later voor cameragimbal of body-pose) |
| `robot.*` eend | mouth, sound, theremin, chorale | NIET |
| `chorale.*` | beacon, heard, subscribe | NIET (maar: dit is hun robot↔robot-discovery — **fase 9 referentie**) |
| `pad.*` | pair, input, report, status, forget | later |
| `net.*`, `identity.*`, `system.*` | scan/connect/status; info/services/reboot/authenticate | 1:1 of via configd |
| `tof.*` | frame, stream | VERVANG door `perception.*` |
| `update.*` | check/apply/rollback/pin/... | NIET (fase 6+) |

Als Muto `robot.move`/`robot.state`/`robot.health` identiek implementeert, werkt `robotctl` van Pollen ongewijzigd tegen de Muto. Dat is de goedkoopste vorm van "Muto ↔ Microduck".

---

## 6. Rust of Python — nu een concrete afweging

Omdat de HAL-grens zo scherp is:

- **Rust-pad:** herschrijf `bus.rs` (~500 regels) + `model.rs` (~225) voor de STM32/Yahboom-bus, verander dimensies in `obs.rs`/`model.rs`, strip skills uit `control.rs`. Rest van duck-control, safety, IPC, params, robotctl: ongewijzigd. Prijs: Rust leren + cross-compile naar aarch64 (hun `dev-push` doet dat al).
- **Python-pad:** herimplementeer duck-control (3k regels) 1-op-1 qua structuur. Prijs: safety-invariant wordt discipline; 50 Hz met 18 serial-reads in Python is haalbaar maar krapper; geen hergebruik van robotctl/IPC-types zonder eigen server.

Advies: beslis pas ná de fase-1-meting. Als de STM32 bulk-I/O in < 5 ms doet, is Python comfortabel. Als je de bus direct moet aanspreken met strakke timing, weegt Rust zwaarder.

---

## 7. Open vragen (in volgorde)

1. STM32-protocol: bulk position write/read voor 18 servo's? Frame-formaat, baud, latency.
2. Servofeedback: positie only, of ook snelheid/load?
3. Servo-Kp instelbaar? Torque-off command?
4. STM32-firmware open? (bepaalt optie b: firmware aanpassen)
5. Servobus fysiek bereikbaar voor directe aansturing? (optie c)
6. Batterijspanning uitleesbaar?
7. Welke IMU wordt de primaire: ICM20948 (I2C) of STM32 0x60?
