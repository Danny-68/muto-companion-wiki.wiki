# Muto Companion Wiki

Documentatie voor het Muto RS companion-robot-project: communicatie en coördinatie met de Pollen Robotics Microduck.

## Begin hier

**[[Roadmap en Claude Code Briefing|Roadmap-en-Claude-Code-Briefing]]** — volledig zelfstandig startpunt: status, protocol-cheat-sheet, architectuurbeslissingen, en fase 2 t/m 8. Gebruik dit om een nieuwe sessie/Claude Code aan het werk te zetten.

## Overige pagina's

- [[Porting Matrix|Porting-Matrix]] — Microduck → Muto registerkaart, HAL-grens, volledig gevalideerd protocol
- [[Strategie en Open Vragen|Strategie-en-Open-Vragen]] — Architectuurkeuzes, Yahboom-antwoord, watchlist
- [[Werklijst|Werklijst]] — Geprioriteerde takenlijst (vakantie-onderzoek, grotendeels afgerond)
- [[Bouwplan Laag A IPC|Bouwplan-Laag-A-IPC]] — IPC-compatibiliteit, gedragslaag, daemon-architectuur, camera-rolverdeling

## Status (11 september 2026)

**Fase 1 (hardwareprotocol) volledig afgerond:**
- Frame-formaat, checksum, adrestabel: definitief
- Lezen: `0x50` bulk-read, alle 18 servo's, ~27ms, signed-degree-eenheid, gevalideerd
- Schrijven: `0x40` single-servo, veilig, 10/10 stress-getest
- `0x41` (risicovol) volledig vervangen door 3× `0x40`
- `0x60` = IMU, niet servo-feedback (belangrijke correctie op eerdere aanname)
- Timing-budget: ~20-25Hz haalbaar, niet Microduck's 50Hz
- `mutod.py`-architectuur (enige schrijver naar /dev/myserial) vastgelegd

**Volgende stap: Fase 2 — `mutod.py` bouwen.** Zie de roadmap-pagina voor het volledige plan.
