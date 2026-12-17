# 💡 Lighting Design of a Double-Storey Commercial Building — DIALux evo

> Ambient, task and accent lighting for a 20 m × 12 m, two-storey office building, simulated in **DIALux evo 14.1** and verified against **EN 12464-1:2021**.
>
> *Open-Ended Lab (Lab 11), EE-359 Electrical Power Distribution & Utilization — Department of Electrical Engineering, NED University of Engineering & Technology.*

![False-colour illuminance, first-floor breakout lounge](images/renders/false_colour_3d.png)

---

## 📌 Project at a glance

| | |
|---|---|
| **Building** | 2 storeys · 20 m × 12 m footprint · 3.3 m storey height · 12 rooms · 439.4 m² usable area |
| **Software** | DIALux evo 14.1 |
| **Standard** | EN 12464-1:2021 (utilisation profiles), DIN V 18599-4 (energy) |
| **Luminaires** | 104 Philips LED luminaires, 3 types |
| **Connected load** | 2,828.4 W · **6.4 W/m²** |
| **System efficacy** | 349,246 lm → **123.5 lm/W** |
| **Annual energy** | **6,635 kWh/a** against a 15,800 kWh/a limit (≈ 58 % below) |
| **Reflectances** | Ceiling 70 % · Walls 50 % · Floor 20 % · Maintenance factor 0.80 |

### Floor plan
| Ground floor | First floor |
|---|---|
| Reception & Lobby · Conference Room · Open-Plan Office · Manager Office · Store Room · Washroom | Breakout Lounge · Training Room · Open-Plan Office · Director Office · Store Room · Washroom |

![First-floor luminaire layout](images/renders/first_floor_layout.png)

---

## 🔦 Lighting concept — three layers

| Layer | Qty | Luminaire | Power / Flux | Where |
|---|---|---|---|---|
| **Ambient** | 88 | Philips CoreLine RC132V W60L60 (LED36S/840) | 29 W · 3,600 lm · 124.1 lm/W | General lighting in all rooms |
| **Task** | 10 | Philips DN140B PSU IP54 D216 (LED20S/840) | 19 W · 2,200 lm · 115.8 lm/W | Reception counters, washrooms, stores |
| **Accent** | 6 | Philips StyliD Evo ST770B (LED17S/830) | 14.4 W · 1,741 lm · 120.9 lm/W | Feature walls in reception & breakout lounge |

![Photometric solids of every luminaire](images/renders/light_distribution_solids.png)

---

## 📊 Results — targeted vs achieved

Both floors give identical results to within ±5 lx.

| Room (Ground / First floor) | Target Ē (lx) | Achieved Ē (lx) | U₀ (target) | UGR (limit) | Status |
|---|---|---|---|---|---|
| Conference / Training Room | 500 | **668** | 0.71 (≥ 0.60) | 17 (≤ 19) | ✅ |
| Manager / Director Office | 500 | **589** | 0.79 (≥ 0.60) | 17 (≤ 19) | ✅ |
| Open-Plan Office | 500 | **595** | 0.66 (≥ 0.60) | 18 (≤ 19) | ✅ |
| Reception & Lobby / Breakout Lounge | 300 | **541** | 0.62 (≥ 0.60) | 22 (≤ 22) | ✅ |
| Reception counter (task area) | 500 | **590** | 0.88 | – | ✅ |
| Washroom | 200 | **279** | 0.55 (≥ 0.40) | – | ✅ |
| Store Room | 100 | **160** | 0.49 (≥ 0.40) | – | ✅ |

*Ē = average maintained illuminance on the working plane (0.80 m), U₀ = E<sub>min</sub>/Ē.*

### Isolux contours
| Conference Room | Open-Plan Office |
|---|---|
| ![](images/results/isolines_conference_room.png) | ![](images/results/isolines_open_plan_office.png) |

**Reception counter task area:**

![](images/results/isolines_reception_counter.png)

---

## 🧠 Design notes & lessons learned

- **Uniformity is harder than average lux.** The reception first reached only U₀ = 0.50. Widening the wall zone to 1.0 m and re-spacing the panels lifted it to **0.62**.
- **Calculation surfaces must sit inside the room.** A surface drawn at site level returned 0 lx.
- **Glare is a hard limit.** The reception/lounge UGR (22) sits exactly at its EN 12464-1 limit, so moving towards narrower or brighter luminaires there would fail.
- **Accent lighting** brings the reception peak to 1,242 lx, about a 2.3 : 1 contrast over the 541 lx average.
- **Efficiency follows good spacing:** 6.4 W/m² while every room meets its target.

---

## 📁 Repository contents

```
├── dialux/
│   └── Lab11_OEL_Commercial_Office_Building.evo   # DIALux evo project (open with DIALux evo 14+)
├── report/
│   ├── DIALux_Calculation_Report.pdf              # Full DIALux documentation export (135 pages)
│   └── Project_Summary_Slides.pdf                 # 10-slide visual summary
└── images/
    ├── renders/   # 3D false colour, photometric solids, layout, workspace
    ├── results/   # isolines, results table, luminaire list
    └── slides/    # summary slides as PNG
```

### How to open the model
1. Install **DIALux evo** (free) from [dialux.com](https://www.dialux.com).
2. Open `dialux/Lab11_OEL_Commercial_Office_Building.evo`.
3. Run **Calculation → Calculate all light scenes** to refresh results and false colours.

---

## Repository maintainer

**Abdullah Khan** · Electrical Engineering, NED University of Engineering & Technology

This repository presents a group lighting design project for EE-359. The model uses Philips (Signify) luminaire data from the DIALux catalogue.

## License

The [MIT License](LICENSE) covers Abdullah Khan’s original contributions. Other contributors retain the rights to their work. Third-party materials, including manufacturer data and catalogue assets, remain subject to their respective terms.
