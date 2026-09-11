# Muto Companion Wiki

Documentatie voor het Muto RS companion-robot-project: communicatie en coördinatie met de Pollen Robotics Microduck.

## Pagina's

- [[Porting Matrix|Porting-Matrix]] — Microduck → Muto registerkaart, HAL-grens, en fase-1-meetopdracht
- [[Strategie en Open Vragen|Strategie-en-Open-Vragen]] — Architectuurkeuzes, Yahboom-antwoord, en open vragen
- [[Werklijst|Werklijst]] — Geprioriteerde takenlijst
- [[Bouwplan Laag A IPC|Bouwplan-Laag-A-IPC]] — IPC-compatibiliteit, gedragslaag, daemon-architectuur, en camera-rolverdeling

## Status

- **0x50 bulk-read ontdekt** (niet gedocumenteerd door Yahboom) — alle 18 servo's in één transactie
- **0x60 bevestigd** als correct per-servo leesadres (niet 0x50 zoals Yahboom claimde)
- **mutod.py** als enige schrijver naar /dev/myserial — vastgelegde architectuurbeslissing
- **Microduck RL-trainingsstack** werkend op WSL2/RTX 5080
