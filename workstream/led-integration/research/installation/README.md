# Installation of LED matrices
 
Status: Proposal, not yet decided. Nothing in here is tested
 
## Contents
 
1. [Context](#1-context)
2. [Risks](#2-risks)
3. [Mounting Options](#3-mounting-options)
4. [Backplate](#4-backplate)
5. [Attaching the LED Panels to the Backplate](#5-attaching-the-led-panels-to-the-backplate)
6. [Dimensions, Weight, Ventilation, Cable Access](#6-dimensions-weight-ventilation-cable-access)
7. [Comparison Table](#7-comparison-table)
8. [3D-Model](#8-3d-model)
9. [Open questions](#9-open-questions)
 
## 1. Context
 
We have 8 parking spaces; this document will outline the available options for mounting the unit separately, including the cover and fasteners.
 
Above each parking space, there is a metal rail; power cables will be routed through it, and LED panels indicating the status will be mounted on it. The ceiling height and other details are tested in test T6 in the display specifications (`research/display-size/README.md`).
 
## 2. Risks
 
1. **Lid material fatigue / cracking, vibration**
Material under sustained load + vibration may creep or crack at mount points over time.
 
2. **Wall thickness at mount points**
If the wall of the lid is too thin near the attachment point, it may crack or the threads may strip, regardless of the strength of the attachment itself.
 
3. **Exhaust, humidity, temperature swings**
In a parking garage, there is higher humidity, residual exhaust gases, and greater temperature fluctuations; this accelerates the corrosion of metal parts and places stress on the cover material due to thermal cycling.

4. **Mains voltage and fire**
The unit will be surrounded by many metal elements and supplied with high-voltage cable. This is dangerous: as fault can cause an electicshock or a fire

## 3. Mounting Options
 
### Option 1 — Direct Mounting into the Backplate
 
The mounting hardware (clamp/bracket) bolts straight into the backplate itself, with no separate mounting plate in between.
 
**Pros:**
- Simplest, fewest parts
- No extra mounting plate to source or install
**Cons:**
- Backplate must be rigid enough at the mounting points to carry the full load directly
- Works best with a solid material (e.g. aluminium), not thin plastic

### Option 2 — Clamp Holders Around the Enclosure

Holders are attached around the enclosure, one at the top and one at the bottom. They clamp the LED unit between them and hold it firmly. This works with any enclosure material, because the holders grip the outside of the box and do not depend on the box wall.

**Pros:**
- Works with any material (plastic, FR plastic, and others)
- Holders at the top and bottom hold the unit very firmly
- No need for thick or reinforced areas inside the enclosure walls
- The unit can be removed by opening the holders

**Cons:**
- Needs extra parts (at least two holders)
- Holders must be made exactly to the size of the enclosure
 
### Option 3 — Support Shelf / Holders
 
A bracket or shelf is fixed to the rail, and the whole unit simply rests on it — no bolts through the enclosure itself.
 
**Pros:**
- No drilling or fastening into the enclosure at all
- Easiest to install and to swap the unit out
**Cons:**
- Relies entirely on gravity/friction — no positive retention against lateral movement or vibration
- A secondary retention strap or lip is strongly recommended given the vibration risk already noted in [Risks](#2-risks)

### Option 4 — DIN Rail Mount

A standard DIN rail  is fixed to the metal rail in the ceiling. The back of the enclosure has two clips or hooks that snap onto the DIN rail. The unit is hung on the rail and locked in place.

**Pros:**
- The DIN rail is a standard, cheap part, so no custom rail is needed
- The unit is quick to install and remove
- The slots in the rail allow the unit to be moved along it

**Cons:**
- The clips on the enclosure carry the whole load, so they must be thick and strong (see wall thickness risk in [Risks](#2-risks))


## 4. Backplate
 | | Electrical safety (conductive?) | Fire resistance | Moisture | Corrosion | Weight | Availability |
|---|---|---|---|---|---|---|
| **3D-printed PETG/ASA** | Non-conductive — safe insulator | Burns | Doesn't absorb | Not applicable | ~??? kg | Print it yourself, sized exactly as needed |
| **3D-printed Fire-retardant ABS/PC FR (V0)** | Non-conductive — safe insulator | Self-extinguishing, but still combustible | Barely absorbs | Not applicable | ~??? kg | Print it yourself, sized exactly as needed |

**Note:**  At present, we have two options that could theoretically be used. We are open to other options, which will be added following further research. We have so far found that materials such as wood and metal are not right for us due to their properties

 
### Additional design requirements for the enclosure
 
Regardless of which material is chosen, the enclosure design must account for:
 
1. **Moisture protection**
Keep water, condensation, and dust out, even with vents open
 
2. **Cable openings**
Sized for the power cable, without becoming a weak point for moisture
 
3. **Ventilation**
Enough airflow for the heat from 4 LED panels to escape
 
4. **Mounting to the metal rail**
A solid attachment point to the ceiling structure
 
5. **Mounting the LED panels**
A reliable way to fix the panels inside the enclosure

6. **Mounting the Interstate 75 W**
Fixed mounting points for the driver board inside the enclosure

7. **Mounting the power supply**
Space and mounting points for a power supply unit inside the enclosure
 
## 5. Attaching the LED Panels to the Backplate
 
| Method | Description | Pros | Cons |
|---|---|---|---|
| **Magnets** | Panel held in place by magnets mounted on the backplate, matching magnetic/metal points on the panel's back | Quick to attach/detach, no tools needed, no visible fasteners | Weaker hold under vibration; needs a flat metal contact surface; less resistant to lateral movement |
| **Bolts/screws** | Panel fixed with screws through its corner mounting holes into the backplate | Strong, reliable hold, resists vibration | Needs tools to attach/detach; more preparation on the backplate |
 
Both options require the enclosure to have reliable, pre-planned mounting points prepared in advance.
 
## 6. Dimensions, Weight, Ventilation, Cable Access
 
### Dimensions
 
```
           ◄──────────────── 650 mm ────────────────►
         ┌──────────────────────────────────────────┐  ▲
         │                                          │  │
         │              enclosure footprint         │ 325 mm
         │                                          │  │
         └──────────────────────────────────────────┘  ▼
                         depth: 20 mm
```
 
Outer enclosure footprint: ~650 × 325 mm, ~20 mm deep 
 
### Estimated weight
 
| Component | Weight (kg) |
|---|---|
| 4× LED panels (Waveshare RGB-Matrix-P5-64x32, confirmed), Interstate 75 W | 0.90 |
| Backplate  | depends on the option |
| Holders | depends on the option |
| PSU(RSP-200-5) | 0.72 |
| **Total** | **~1.62(+ Holders and Backplate)** |


 
### Ventilation
 
Vents should be side-mounted rather than top-mounted, since the unit sits flush against the ceiling and hot air has nowhere to rise into above it. Louvered vents (angled slats with a drip edge) are preferred over plain holes, so that condensation and splashes (for example from washing the garage floor) cannot enter directly. Because a parking garage has elevated humidity and temperature swings, condensation may form inside the enclosure. A small drip hole at the lowest point of the enclosure is recommended as a backup so that any collected moisture can drain. If passive airflow proves insufficient once built, a small fan can be added as a fallback.
 
### Measured conditions in the garage

| Date | Humidity | Temperature |
|---|---|---|
| 01.12.2026 | 40 % | 16.5 °C |
| 07.12.2026 | 34 % | 14.9 °C |

These are single readings and not enough to judge condensation risk. Humidity and temperature should be logged over several days and seasons

### Cable access
 
| Cable | Opening |
|---|---|
| Power (230V) | 9 mm, grommeted |

 This point depends on open question 10.1. But most of the cables will be inside HUB75 ribbons and 5 V wiring run inside the enclosure and need no opening. The only opening is for the 230 V mains cable
 
## 7. Comparison Table
 
| Criterion | Option 1 — Direct mounting | Option 2 — Clamp holders | Option 3 — Support shelf | Option 4 — DIN rail |
|---|---|---|---|---|
| **Load capacity** | Depends on backplate material; weak with plastic unless reinforced | High; load is held by the top and bottom holders around the enclosure | Good vertically, none laterally | Limited by the clips; must be checked against the total weight |
| **Vibration resistance** | Good if bolted into solid material | Good, if the holders are locked with screws | Low without an extra retention strap | Medium; needs a lock and end stops |
| **Electrical safety** | Any metal part must be connected to protective earth (PE) | Plastic holders need no earthing; metal holders must be earthed or kept away from live parts | Not affected by the mounting itself; a metal shelf must be earthed | The metal DIN rail must be earthed or kept away from live parts |
| **Material independence** | Needs a rigid backplate | Works with any enclosure material | Works with any enclosure material | Needs strong clips on the enclosure |
| **Installation effort** | Low | Medium; holders must be fitted and locked | Lowest | Low; the unit snaps onto the rail |
| **Maintenance access** | Unit must be unbolted | Unit is removed by opening the holders | Unit can be lifted off directly | Unit is unlocked and lifted off the rail |
| **Parts count** | Lowest | Medium; at least two holders | Low, plus a retention strap | Low; rail, clips and a lock |


 
## 8. 3D-Model

A 3D model will be created later.

## 9. Open questions 

1. Will PSU be inside or outside the case?
2. Do we need grounding? 
3. What type of mounting is it supposed to be?
4. What type of material should we use?



