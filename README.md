# ✈️ MACH ZERO — 3D Tactical Air Combat Simulator

**MACH ZERO** is a single-file 3D browser fighter jet combat simulator built with **Three.js** and the **Web Audio API**. Featuring 9 playable modern fighter aircraft across 4 nations, realistic energy-based flight physics, G-LOC blackouts, dual-range BVR/WVR missile envelopes, internal stealth weapon bays, and USS Nimitz carrier operations, it brings classic *Ace Combat* and *War Thunder* air-combat mechanics directly into the browser.

---

## 🚀 How to Run
No build tools, servers, or installations required:
1. Go here: [MACHZERO](https://reykruger.github.io/machzero/)
2. Have fun!

---

## 🛩️ Playable Aircraft Roster (9 Jets)
Every aircraft features a custom sculpted 3D silhouette, authentic national wing roundels and tail flags, unique aerodynamic flight characteristics, and nation-specific cockpit radar aesthetics:

| Aircraft | Nation | Generation |
| :--- | :--- | :--- |
| **F-16C Viper** | 🇺🇸 USA | `4TH GEN` |
| **Su-27 Flanker** | 🇷🇺 Russia | `4TH GEN` |
| **Dassault Rafale** | 🇫🇷 France | `4.5 GEN` |
| **F-15EX Eagle II** | 🇺🇸 USA | `4.5 GEN` |
| **F-22A Raptor** | 🇺🇸 USA | `5TH GEN` |
| **Su-57 Felon** | 🇷🇺 Russia | `5TH GEN` |
| **JAS 39 Gripen E** | 🇸🇪 Sweden | `4.5 GEN` |
| **MiG-29 Fulcrum** | 🇷🇺 Russia | `4TH GEN` |
| **F/A-18E Super Hornet** | 🇺🇸 USA | `4.5 GEN` |

---

## 🎮 Controls & Keybinds

### Flight & Aerodynamics
* **Mouse Movement:** Smooth cursor-aim steering (aircraft rolls and pitches toward the aim circle).
* **`W` / `S`:** Manual Pitch Down (`W`) / Pitch Up (`S`) elevator override.
* **`A` / `D`:** Manual Roll Left / Right.
* **`Q` / `E`:** Rudder Yaw Left / Right.
* **`Shift`:** Increase Throttle (push past `95%` to engage **Afterburner**).
* **`Ctrl` or `Z`:** Decrease Throttle (applies **wheel brakes** when rolling on the runway or carrier deck).
* **`B`:** Toggle **3D Airbrake** (increases aerodynamic drag to bleed airspeed in dogfights or landing approaches).
* **`G`:** Toggle **Landing Gear** (also deploys the **tailhook** on the F/A-18E).

### Weapons & Countermeasures
* **`Left Click` or `F`:** Fire Primary Autocannon (with **EEGS** dynamic lead-computing gun sight).
* **`Right Click` or `R`:** Fire Locked Missile (triggers internal bay door animations on F-22A and Su-57).
* **`X` or `Middle Click`:** Cycle Active Missile Type (**Long-Range Radar** vs. **Close-Range IR**).
* **`Space`:** Deploy Countermeasures (**Flares & Chaff**).

### Radar, Avionics & Wingman
* **`T`:** Cycle Target Lock.
* **`N`:** Toggle Radar Scan Mode (**`TWS`** Wide 120° Scan vs. **`ACM`** 15° Boresight Auto-Lock Circle).
* **`Y`:** Cycle Forward Radar Range (`5 km` / `10 km` / `25 km`).
* **`I`:** Toggle **Radar Power / EMCON Silent Mode** (cuts active radar emissions to reduce enemy detection range).
* **`1` / `2` / `3`:** Wingman Tactical Commands (**`1` Cover Me** / **`2` Engage My Target** / **`3` Free Hunt**).

### Camera & System
* **`V`:** Toggle View (**3rd-Person Dynamic Chase Cam** vs. **1st-Person 3D Cockpit Interior** with live MFDs and moving stick/throttle).
* **`C` (Hold):** Free-Look Orbit Camera.
* **`M`:** Mute / Unmute Web Audio Synthesizer.
* **`ESC` or `P`:** Pause / Return to Hangar Menu.

---

## 🎯 Game Modes

### 1. Free Fly (Sandbox)
* Select any of the **9 aircraft** and customize your **Hangar Weapon Loadout** (`Balanced`, `Long-Range Interceptor`, or `Close-Range Agility`).
* Practice dogfighting against **hovering AV-8B Harrier target drones** (missiles automatically reload `10 seconds` after expending all rails in Free Fly).
* Practice land-based takeoffs and landings at the coastal **Airfield Runway** (coming to a full stop rearms, refuels, and repairs your jet).
* **USS Nimitz Carrier Operations:** Fly out to the carrier steaming offshore (`CVN-78` on radar). Only the **F/A-18E Super Hornet** can drop its tailhook (`G`) to catch an arresting wire on the angled deck and launch off the steam catapult at full afterburner.

### 2. Campaign Missions (5 Sorties)
Play through 5 nation-assigned tactical missions (or toggle **`FREE AIRCRAFT SELECT`** in the menu to fly any jet):
1. **Mission 01 — Coastal Patrol (`F-16C Viper`):** Establish air superiority by clearing hostile fighters while evading ground-based SAM radar towers.
2. **Mission 02 — Alpine Escort (`Su-27 Flanker`):** Escort 2 allied heavy strategic bombers across snowy peaks against incoming interceptor waves.
3. **Mission 03 — Canyon Intercept (`Dassault Rafale`):** Intercept a high-speed enemy heavy aircraft and its 4 fighter escorts before they cross the sector boundary.
4. **Mission 04 — Canyon Strike (`F-15EX Eagle II`):** Penetrate a defended canyon valley and destroy ground radar/SAM installations.
5. **Mission 05 — Silent Reach (`F-22A Raptor`):** Leverage 5th-gen stealth, EMCON radar discipline, and long-range AMRAAMs to pick off 4 patrolling Su-35s from Beyond Visual Range.

### 3. Hold Out (Endless Wave Survival)
* Launch in any aircraft with your custom hangar loadout against escalating waves of enemy fighters, heavy aircraft, and ground radar threats.
* Clearing each wave awards score points and triggers a mid-air resupply (`+2` Radar Missiles, `+2` IR Missiles, `+15` Countermeasures, and `+25%` Hull Repair).

---

## ⚙️ Realism & Avionics Systems
* **Dual-Range Missile Envelopes:**
  * **Fox-3 Active Radar (`AIM-120D` / `R-77` / `Meteor`):** Valid lock range **`4.5 km – 25.0 km`** with high-altitude lofting trajectories.
  * **Fox-2 Infrared (`AIM-9X` / `R-73` / `MICA-IR`):** Valid lock range **`0.3 km – 4.5 km`** with high off-boresight turning agility.
* **Separated Avionics:** Dedicated **Forward Search Radar** (bottom-right) and **360° RWR — Radar Warning Receiver** (bottom-left) displaying directional threat bearings (`S` ground radar, `F` fighter, `M` incoming missile).
* **G-LOC Blackout Physiology:** Sustaining **`7.5+ Gs`** drains pilot stamina, causing tunnel-vision vignette effects, heavy breathing audio, and a temporary **1.8-second G-LOC blackout** with loss of control if pushed to `0%`.
* **Supersonic & High-G Effects:** Translucent **Mach 1.0 Prandtl–Glauert shockwave cone** with sonic boom audio, plus **wingtip condensation vortices** during hard high-G maneuvers.
