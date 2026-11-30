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
8. [Recommended Solution](#8-recommended-solution)
9. [3D-Model](#9-3d-model)
10. [Open questions](#10-open-questions)
 
## 1. Context
 
We have 8 parking spaces; this document will outline the available options for mounting the unit separately, including the cover and fasteners.
 
Above each parking space, there is a metal rail; power cables will be routed through it, and LED panels indicating the status will be mounted on it. The ceiling height and other details are tested in test T6 in the display specifications (`research/display-size/README.md`).
 
## 2. Risks
 
1. **Lid material fatigue / cracking**
Material under sustained load + vibration may creep or crack at mount points over time.
 
2. **Wall thickness at mount points**
If the wall of the lid is too thin near the attachment point, it may crack or the threads may strip, regardless of the strength of the attachment itself.
 
3. **Vibration and impact**
Over time, the fastening loosens further due to vibration and accidental impacts.
 
4. **Exhaust, humidity, temperature swings**
In a parking garage, there is higher humidity, residual exhaust gases, and greater temperature fluctuations; this accelerates the corrosion of metal parts and places stress on the cover material due to thermal cycling.
 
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
Space and mounting points for a power supply unit inside the enclosure, if one is used
 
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
 
| Component | Weight |
|---|---|
| 4× LED panels (Waveshare RGB-Matrix-P5-64x32, confirmed) | ??? |
| Enclosure lid + tray (3D-printed) | ??? |
| Aluminium backplate (3mm) | ??? |
| Interstate 75 W | ???|
| PSU | ??? |
| **Total** | **~???** |


 
### Ventilation
 
Vents should be side-mounted rather than top-mounted, since the unit sits flush against the ceiling and hot air has nowhere to rise into above it. Louvered vents (angled slats with a drip edge) are preferred over plain holes, so that condensation and splashes (for example from washing the garage floor) cannot enter directly. Because a parking garage has elevated humidity and temperature swings, condensation may form inside the enclosure. A small drip hole at the lowest point of the enclosure is recommended as a backup so that any collected moisture can drain. If passive airflow proves insufficient once built, a small fan can be added as a fallback.
 
### Cable access
 
| Cable | Opening |
|---|---|
| Power (230V) | 9 mm, grommeted |

 This point depends on open question 10.1. But most of the cables will be inside 

 
## 7. Comparison Table
 
| Criterion | Option 1 — Direct mounting | Option 2 — Sliding metal backplate | Option 3 — Support shelf |
|---|---|---|---|
| **Load capacity** | Depends on backplate material — good with aluminium, weak with plastic | High — load carried by the metal part | Good vertically, none laterally |
| **Vibration resistance** | Good if bolted into solid material | Good, provided the slide-in channel is rigid | Low without an extra retention strap |
| **Electrical safety** | Depends on material — metal needs insulation | Requires a silicone insert between metal and electronics | Not affected by the mounting itself |
| **Installation effort** | Low | Medium — backplate and shell are separate parts | Lowest |
| **Maintenance access** | Unit must be unbolted | Backplate slides out without removing the whole unit | Unit can be lifted off directly |
| **Parts count** | Lowest | Medium | Low, plus a retention strap |
 
## 8. Recommended Solution
 
**Option 2 — Sliding Metal Backplate**, with the LED panels attached using **bolts/screws** and a **silicone insert** between the metal backplate and the electronics.
 
This option keeps the load-bearing mounting points on metal, which addresses the material fatigue and wall-thickness risks listed in [Risks](#2-risks), while the rest of the enclosure can still be 3D-printed (Fire-retardant ABS/PC FR) to the exact required size. It also allows the backplate to be removed for maintenance without taking the whole unit off the rail. Bolted panels are preferred over magnets because of the vibration expected in the parking garage.
 
## 9. 3D-Model

A 3D model will be created later.

## 10. Open questions 

1. Will PSU be inside or outside the case?
2. Do we need grounding? 
3. What type of mounting is it supposed to be?




