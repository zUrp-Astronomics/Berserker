---
date: 2026-10-21
last_revision: 2026-10-21
status: active — Overview tab of the Berserker product page (readme-kit § 7)
referenced_by: README.md (Repository layout), 9_Assets/README.md
author: engineer
---

## What Berserker is

Berserker is a harmonic equatorial mount in the ZWO AM3 class, 3D printed down to its core, at half
the weight, and built for the payloads that make small mounts sweat: a C5 or a C6, astrographs, long
focal lengths. It is open hardware all the way down.

The design we are working on is on the bench and is not published yet. What the repository holds is
the mechanical archive of an old iteration, **v2.1**. This page tells what that archive is, why it
is frozen, and what it is good for.

![Berserker v2.1, 3D view](../berserker-v2.1-3d.webp)

## What the v2.1 archive contains

The design, in [`2_Hardware/`](../../2_Hardware/):

- **The Fusion 360 source** of the whole mount, `Berserker_v2.1.f3d`.
- **The Vixen clamp** as a STEP part, with its PDF drawing.
- **A 3D view** of the mount, the full-size original of the picture above.
- **The mechanical bill of materials**, in plain text: the printed parts, in PETG and PC-CF; the
  mechanics, with stepper motors, strain wave reducers, belts, pulleys and bearings; the
  electronics, a TeenAstro Redux controller and a power-tool battery; the screws and brass inserts;
  and an aluminium Vixen plate machined by CNC.

The printed parts, in [`3_3D-Models/`](../../3_3D-Models/): seven parts, each as a PrusaSlicer
project (3MF) next to the G-code it was sliced into for a Prusa MK3S.

| Part | File name | Material in the G-code |
|---|---|---|
| base | `base` | PC |
| lower body | `bas` | PC |
| central body | `central` | PC |
| left side | `gauche` | PC |
| right side | `droite` | PC |
| electronics enclosure | `carter-electronique` | PETG |
| battery holder | `support-batterie` | PETG |

## Why it is frozen

- **It is an old iteration.** v2.1 came before the design on the bench, and it has nothing in common
  with it: not its dimensions, not its parts, not its bill of materials.
- **It was never validated.** Nothing in it was proven on real hardware.
- **It is not a kit.** Do not build it. The files are kept as they were, for the record: they are not
  corrected, updated or re-sliced.

## What you can do with it

- **Study it.** Open the Fusion 360 source to see how the mount was put together, read the bill of
  materials to see what it was made of.
- **Open the parts.** Load the STEP clamp in any CAD tool; open the 3MF projects in PrusaSlicer to see
  each part, its orientation and its slicer settings.
- **Reuse it.** The mechanics and 3D models are under the
  [Open Community License v1.1](../../LICENSE-HARDWARE); everything else under the
  [GNU GPL v3.0](../../LICENSE).

The new design will land in the repository with its first release; watch the repository to know
when it does.
