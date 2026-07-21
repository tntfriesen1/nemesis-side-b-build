# Nemesis Side B — Board Layout

## Fixed Rooms (7 total)

- **02** — Cockpit (Slice 1)
- **07** — Evacuation Section A or B (Slice 3, top)
- **08** — Hibernatorium (Slice 3, center)
- **09** — Evacuation Section B or A (Slice 3, bottom)
- **18** — Engine 3 (Slice 6)
- **19** — Engine 2 (Slice 6)
- **20** — Engine 1 (Slice 6)

## Exploration Rooms (14 total)

**#2 tiles (Slices 1–2):** 01, 03, 04, 05, 06

**#1 tiles (Slices 3–6):** 10, 11, 12, 13, 14, 15, 16, 17, 21

The Nest is always a #1 tile, so it can only appear in slices 3–6.

---

## Complete Path Map

### Slice 1 — Cockpit Wing (Far Left) — RAISED

**Room 01** — #2 exploration
- Path 1 → 02
- Path 2 → 02
- Path 3 → 04
- Path 4 → TC-Red

**Cockpit (02)** — fixed
- Path 1 → 01
- Path 2 → 01
- Path 3 → 03
- Path 4 → 03

**Room 03** — #2 exploration
- Path 1 → TC-Blue
- Path 2 → 06
- Path 3 → 02
- Path 4 → 02

### Slice 2 — Ground Level

**Room 04** — #2 exploration
- Path 1 → 07
- Path 2 → 10
- Path 3 → 01
- Path 4 → 05

**Room 05** — #2 exploration
- Path 1 → 08
- Path 2 → 08
- Path 3 → 06
- Path 4 → 04

**Room 06** — #2 exploration
- Path 1 → 12
- Path 2 → 03
- Path 3 → 05
- Path 4 → 09

### Slice 3 — Ground Level (fixed rooms + raised pods)

**Evac Section (07)** — fixed — RAISED POD
- Path 1 → 04
- Path 2 → TC-Red
- Path 3 → TC-Red
- Path 4 → TC-Blue

**Hibernatorium (08)** — fixed
- Path 1 → 05
- Path 2 → 05
- Path 3 → 10
- Path 4 → 12

**Evac Section (09)** — fixed — RAISED POD
- Path 1 → TC-Blue
- Path 2 → TC-Blue
- Path 3 → TC-Red
- Path 4 → 06

### Slice 4 — Ground Level

**Room 10** — #1 exploration
- Path 1 → TC-Red
- Path 2 → 04
- Path 3 → 08
- Path 4 → 14

**Room 11** — #1 exploration — RAISED POD
- Path 1 → TC-Red
- Path 2 → TC-Blue
- Path 3 → 13
- Path 4 → 13

**Room 12** — #1 exploration
- Path 1 → 06
- Path 2 → TC-Blue
- Path 3 → 16
- Path 4 → 08

### Slice 5 — Ground Level

**Room 13** — #1 exploration
- Path 1 → 14
- Path 2 → 16
- Path 3 → 11
- Path 4 → 11

**Room 14** — #1 exploration
- Path 1 → 13
- Path 2 → 15
- Path 3 → 17
- Path 4 → 10

**Room 15** — #1 exploration
- Path 1 → 16
- Path 2 → 14
- Path 3 → Engine 2 (19)
- Path 4 → Engine 2 (19)

**Room 16** — #1 exploration
- Path 1 → 15
- Path 2 → 13
- Path 3 → 12
- Path 4 → 21

### Slice 6 — Engine Wing (Far Right) — RAISED

**Room 17** — #1 exploration
- Path 1 → Engine 3 (18)
- Path 2 → Engine 3 (18)
- Path 3 → 14
- Path 4 → Engine 3 (18)

**Engine 3 (18)** — fixed
- Path 1 → 17
- Path 2 → 17
- Path 3 → TC-Red
- Path 4 → 17

**Engine 2 (19)** — fixed
- Path 1 → TC-Red
- Path 2 → TC-Blue
- Path 3 → 15
- Path 4 → 15

**Engine 1 (20)** — fixed
- Path 1 → 21
- Path 2 → 21
- Path 3 → 21
- Path 4 → TC-Blue

**Room 21** — #1 exploration
- Path 1 → Engine 1 (20)
- Path 2 → Engine 1 (20)
- Path 3 → Engine 1 (20)
- Path 4 → 16

---

## Paired Corridors

- 01 ↔ 02 (Cockpit): 2 paths each way
- 02 (Cockpit) ↔ 03: 2 paths each way
- 05 ↔ 08 (Hibernatorium): 2 paths each way
- 11 ↔ 13: 2 paths each way
- 15 ↔ Engine 2 (19): 2 paths each way
- 17 ↔ Engine 3 (18): **3 paths** each way
- 21 ↔ Engine 1 (20): **3 paths** each way

---

## Technical Corridor Access

### TC-Red (7 paths, 6 rooms)

- Room 01 (Path 4)
- Evac 07 (Paths 2 and 3)
- Evac 09 (Path 3)
- Room 10 (Path 1)
- Room 11 (Path 1)
- Engine 3 / 18 (Path 3)
- Engine 2 / 19 (Path 1)

### TC-Blue (7 paths, 7 rooms)

- Room 03 (Path 1)
- Evac 07 (Path 4)
- Evac 09 (Paths 1 and 2)
- Room 11 (Path 2)
- Room 12 (Path 2)
- Engine 2 / 19 (Path 2)
- Engine 1 / 20 (Path 4)

### Dual-Access Rooms (both Red and Blue)

- Evac 07, Evac 09, Room 11, Engine 2 (19)

---

## Height Plan

### Raised Level
- **Slice 1** (rooms 01, 02, 03) — Cockpit wing
- **Slice 6** (rooms 17, 18, 19, 20, 21) — Engine wing
- **Pods:** 07 (Evac), 09 (Evac), 11 (vent hub)

### Ground Level
- **Slices 2–5** (rooms 04, 05, 06, 08, 10, 12, 13, 14, 15, 16)

### Level Transitions (7 corridors needing risers + ladders/chutes)
- 01 → 04 (raised → ground)
- 03 → 06 (raised → ground)
- 07 → 04 (raised pod → ground)
- 09 → 06 (raised pod → ground)
- 11 → 13 (raised pod → ground, paired corridor)
- 14 → 17 (ground → raised)
- 16 → 21 (ground → raised)

---

## Room Requirements (for HVAC piece selection)

| Room | Entrances | Shape | Height | Type |
|------|-----------|-------|--------|------|
| 01 | 2 | L or I | Raised | #2 exploration |
| 02 (Cockpit) | 2 | L or I | Raised | Fixed |
| 03 | 2 | L or I | Raised | #2 exploration |
| 04 | 4 | X (cross) | Ground | #2 exploration |
| 05 | 3 | T | Ground | #2 exploration |
| 06 | 4 | X (cross) | Ground | #2 exploration |
| 07 (Evac) | 1 | D (dead end) | Raised pod | Fixed |
| 08 (Hiber.) | 3 | T | Ground | Fixed |
| 09 (Evac) | 1 | D (dead end) | Raised pod | Fixed |
| 10 | 3 | T | Ground | #1 exploration |
| 11 | 1 | D (dead end) | Raised pod | #1 exploration |
| 12 | 3 | T | Ground | #1 exploration |
| 13 | 3 | T | Ground | #1 exploration |
| 14 | 4 | X (cross) | Ground | #1 exploration |
| 15 | 3 | T | Ground | #1 exploration |
| 16 | 4 | X (cross) | Ground | #1 exploration |
| 17 | 2 | L or I | Raised | #1 exploration |
| 18 (Engine 3) | 1 | D (dead end) | Raised | Fixed |
| 19 (Engine 2) | 1 | D (dead end) | Raised | Fixed |
| 20 (Engine 1) | 1 | D (dead end) | Raised | Fixed |
| 21 | 2 | L or I | Raised | #1 exploration |

### Piece Count Summary

- **D (dead end, 1 entrance):** 6 — rooms 07, 09, 11, 18, 19, 20
- **L or I (2 entrances):** 5 — rooms 01, 02, 03, 17, 21
- **T (3 entrances):** 6 — rooms 05, 08, 10, 12, 13, 15
- **X (cross, 4 entrances):** 4 — rooms 04, 06, 14, 16
