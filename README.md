# Peregrine: open-source VTOL FPV tail-sitter

![Peregrine, exterior](images/01-exterior-trimetric.png)

**Peregrine** (named after the peregrine falcon, the fastest animal on Earth) is a hobby **VTOL tail-sitter**. It stands on its four wing-tip spikes, takes off and hovers like a quadcopter, then pitches nose-forward and flies on its wings. It uses four motors and no control surfaces. **Design target: 200 km/h (56 m/s) in forward flight.**

I used **Claude Opus 5.5** and CAD to design it from a photo of the new Ukrainian interceptor drone, then gave it my own twist: it is built around **hobbyist components that are easy to find**. It is shared as an **open-source FPV project**.

> **Smaller sibling:** [Peregrine Mini](https://github.com/Bennyco86/peregrine-mini-vtol) is a 5-inch version that prints in three pieces on a 256 mm printer.

> Fly it within your local aviation rules.

## What's in the repo

| Folder / file | Contents |
|---|---|
| [`cad/step/`](cad/step) | STEP files of every part designed here, plus the full assembly without vendor parts. The assembly STEP and the exterior renders show the current layout: `Tail Cap Rev 2` + `Body Rev 3` + `Wing Rev 3` parts + `Nose Rev 4` (Rev 3/4 not yet printed). The Rev 2 files are kept for anyone who already printed them. |
| [`BOM.md`](BOM.md) | Full bill of materials with purchase links, radio and goggle recommendations |
| [`docs/WIRING.md`](docs/WIRING.md) | Every cable, connector, pad and route |
| [`software/SETUP.md`](software/SETUP.md) | Flashing ArduPilot, calibration, radio, OSD, first flights |
| [`software/ardupilot/`](software/ardupilot) | ArduPlane parameter file for the Kakute H7 (QuadPlane tail-sitter, no airspeed sensor, high-speed gain scaling) |
| [`images/`](images) | CAD renders (exterior, x-ray, wiring) and CFD (airflow simulation) results |

## Key numbers

| | |
|---|---|
| Layout | Quad tail-sitter, motors at 45° / 135° / 225° / 315°, 190 mm from the axis |
| Length | about 350 mm (tail to nose, Rev 4 nose) |
| Body | Ø100 mm tube, ogive nose, 2 swept canards, 4 aerofoil wings (NACA 00xx) |
| Power | 4 × 2807 1300 KV, 7″ tri-blade high-pitch props (7×5 / 7×6), 6S 2200 mAh |
| Top speed target | 200 km/h (56 m/s), measured by GPS, with speed-based gain scaling (no airspeed sensor) |
| Structure | 3D-printed in ASA or PA-CF |
| Flight controller | Holybro Kakute H7 + Tekko32 F4 50A 4-in-1 |
| Firmware | ArduPilot **ArduPlane** (`Q_TAILSIT_ENABLE = 2`, copter-motor tail-sitter) |
| Video | HDZero Freestyle V2 + Micro V3 camera (digital, MSP OSD) |
| RC | ExpressLRS 2.4 GHz |
| GPS | Holybro Micro M10 lying flat on a shelf over the VTX, inside the nose |

## Build notes

- **Split wings.** Each wing is a top part (leading-edge beam + motor nacelle) and a bottom part (panel), split along the seam line. The motor leads lie in a groove on the split face before the halves are pinned and glued, so nothing has to be threaded through a closed wing.
- **Tabbed root.** The wings slide into slots in the body's aerofoil root fairings.
- **Three-piece fuselage (Rev 2), so it prints on 250 mm printers.** `Tail Cap Rev 2` (42 mm) + `Body Rev 2` (245 mm) + `Nose Cone Rev 2` (159 mm) + `Nose Tip Rev 2` (64 mm). The joints are flush twist-lock bayonets (3 lugs, about 18° twist, snap bump) set inside the wall thickness, so the bore stays clear for the tray. The tail cap is glued; the nose is left unglued as a service hatch, and a wide key lug means it only fits one way. Test-print one joint first: the fit is designed with 0.2 mm clearance.
- **Rev 4 nose (28 Nov 2026, not yet printed):** one short, rounded nose replaces the cone and the screw-off tip (about 104 mm shorter). The camera is fixed at 15° uptilt behind a flat Ø28 × 1 mm polycarbonate window, the GPS lies flat on a shelf over the VTX, and nothing sticks out of the airframe. See BOM.md.
- **Screw-off nose tip for the camera (Rev 2/3).** `Nose Tip Rev 2` screws onto a threaded collar on the nose bulkhead (2.5 mm pitch, printable without supports when printed tip-up). Unscrew it to drop the camera into its cradle, fit the two M2 pivot screws from the side, and reach the GPS screws through the bulkhead. The collar sits entirely inside the tip, so the outer shape is unchanged.
- **Optional stiffener channels.** The wing panels (Ø6.2 mm) and canards (Ø2.1 mm) have empty channels in the CAD. They are not required and nothing for them is in the BOM; fill them with carbon tube/rod only if a printed part turns out too flexible.
- **Wiring.** All wiring is modelled and colour-coded in the CAD: orange = motors, red = battery, yellow = VTX power/UART, black = video coax, blue = MIPI, cyan = GPS, green = receiver.

The x-ray views below still show the earlier long nose (Rev 2); the exterior views are the current Rev 4 nose.

![x-ray](images/04-xray-60-trimetric.png)
![wiring, 85% transparent](images/05-xray-85-wiring-front.png)

| Front | Top (hover attitude) |
|---|---|
| ![front](images/02-exterior-front.png) | ![top](images/03-exterior-top-hover.png) |

## CFD (airflow simulation)

External-flow CFD on the outer shape only (internal parts removed), air, nose-first forward flight.

### At the 200 km/h target (56 m/s)

![streamlines](images/cfd-200kmh-streamlines-trimetric.png)

| Result | Value |
|---|---|
| Drag at 200 km/h | **9.9 N** (about 1 kgf), converged |
| Drag area (C<sub>D</sub>·A) | about 0.0053 m² |
| Thrust power needed | about 550 W, roughly 40 A from a 6S pack with the props at 60 % efficiency |

Streamlines are coloured by velocity and the skin by pressure. Red marks stagnation at the nose tip, the wing leading edges and the motor bells; blue marks suction around the nacelles.

| Front | Isometric |
|---|---|
| ![front](images/cfd-200kmh-streamlines-front.png) | ![iso](images/cfd-200kmh-streamlines-iso.png) |

### Shape study at 300 m/s (hypothetical)

> ⚠️ 300 m/s (Mach 0.87) is **not an achievable speed** for this airframe; it only shows where the shape builds shocks and wake. Colours *inside* the body tube are not meaningful (air enters through the camera opening in the model).

| Mach number | Velocity | Pressure |
|---|---|---|
| ![mach](images/cfd-300ms-mach-midplane.png) | ![velocity](images/cfd-300ms-velocity-midplane.png) | ![pressure](images/cfd-300ms-pressure-midplane.png) |

## Vendor CAD (not included)

The assembly uses vendor models that are **not redistributed** here: HDZero CAD is CC BY-NC, and Holybro's terms are unknown. Download them yourself if you want the complete assembly:

- Holybro Kakute H7 / Tekko32 stack and Micro M10 GPS: [holybro.com](https://holybro.com) (product pages → downloads)
- HDZero Freestyle V2 VTX, antenna and Micro V2 camera (the model used in the CAD; buy the current Micro V3): [docs.hd-zero.com](https://docs.hd-zero.com/freestyle-v2)

The assembly STEP in `cad/step/` already leaves them out.

## Status

- ✅ CAD complete, interference-checked, all wiring connected
- ✅ ArduPilot parameters written (names checked against the ArduPilot docs, use of these exact settings in flight is unconfirmed)
- ✅ **First flight demonstrated (hover).** On 16 December 2026, Christopher Giacomo reported successful hover flights with his modified Peregrine build. A later issue during a rapid climb is under investigation.
- ⏳ Transition to forward flight has yet to be demonstrated.
- ✅ CFD at the 200 km/h target: drag 9.9 N
- ⏳ Mass properties + measured all-up weight (sets `Q_TAILSIT_DSKLD`)
- ✅ No airspeed sensor or pitot: nothing sticks out of the airframe; speed comes from GPS
- ⏳ Real build photos (current images are CAD renders)

## Licence

- Hardware (CAD, drawings, images, docs): **CC BY-SA 4.0**
- Software / configuration (parameter files): **GPL-3.0**, matching ArduPilot

See [`LICENSE`](LICENSE).
