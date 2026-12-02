<!-- zurp-readme-header:begin — paste this block once, never again: the poster and the badges update themselves at each build of the site — do not edit it -->
<div align="center">

<a href="https://zurp-astronomics.github.io/berserker/"><img src="9_Assets/berserker.webp" alt="zUrp Astronomics product poster" width="420"></a>

![status](https://img.shields.io/endpoint?url=https%3A%2F%2Fzurp-astronomics.github.io%2Fbrand%2Fstatus%2Fberserker.json)
![software licence](https://zurp-astronomics.github.io/brand/badges/berserker/software.svg)
![hardware licence](https://zurp-astronomics.github.io/brand/badges/berserker/hardware.svg)

</div>

<!-- zurp-readme-header:end -->

<h1 align="center">Berserker</h1>

<p align="center"><strong><em>Forward to the stars</em></strong></p>

<p align="center">
  <a href="https://zurp-astronomics.github.io/berserker/">Website</a> ·
  <a href="../../releases">Releases</a> ·
  <a href="https://github.com/zUrp-Astronomics">zUrp Astronomics</a>
</p>

---

<div align="center">

## 🚧 Work in progress — do not build yet 🚧

**Nothing here is validated on real hardware.**<br>
Files change without notice, and what you build today may need rework tomorrow.<br>
👀 Watch the repository to know when the first release lands.

</div>

<p align="center"><strong>Français</strong> · <a href="#why-berserker"><strong>English below</strong></a></p>

---

## Pourquoi Berserker ?

La ZWO AM3 a posé la référence des montures harmoniques qu'on emporte partout : assez petite pour
tenir dans un sac, assez solide pour faire de la vraie imagerie. **Berserker amène cette classe de
monture jusqu'à votre imprimante — deux fois plus légère**, et taillée pour les charges qui font
transpirer les petites montures : un C5 ou un C6, des astrographes, de longues focales. Pas de boîte
scellée sortie d'un catalogue : une monture qu'on imprime, qu'on démonte, qu'on comprend, qu'on répare
et qu'on améliore.

- **Classe AM3.** La même ligue que les montures harmoniques compactes du commerce — pas le rayon des
  jouets.
- **Deux fois plus léger.** Moins à porter jusqu'au site d'observation, plus de nuit devant soi une
  fois sur place.
- **Imprimé en 3D, noyau compris.** La monture sort d'une imprimante, pas d'une chaîne de production.
- **Ouvert de bout en bout.** Sources, modèles et fichiers. Forkez-le, bidouillez-le, faites-le vôtre.

## En bref

| | |
|---|---|
| Type | monture équatoriale harmonique |
| Classe | ZWO AM3, deux fois plus légère |
| Construction | imprimée en 3D, noyau compris |
| Charges | un C5 ou un C6, des astrographes, de longues focales |

## Matériel

Le matériel de ce dépôt est l'archive **v2.1**, une ancienne itération gardée pour mémoire : ce n'est
pas un kit (voir l'état ci-dessous).

<p align="center"><img src="9_Assets/berserker-v2.1-3d.webp" alt="Berserker v2.1, vue 3D" width="500"></p>

- `2_Hardware/` — la source de conception Fusion 360, les pièces STEP et la nomenclature mécanique.
- `3_3D-Models/` — les pièces prêtes à imprimer (3MF) et leur G-code tranché pour une Prusa MK3S, en
  PC et en PETG.

## État et feuille de route

La conception sur laquelle nous travaillons est au banc, et elle n'est pas encore dans ce dépôt. Les
fichiers d'ici sont une **ancienne itération, la v2.1**, gardée pour mémoire : ils n'ont rien de commun
avec la conception au banc, et ce n'est pas un kit. La nouvelle conception arrivera ici avec sa
première release.

## Contenu du dépôt

| Dossier | Contenu |
|---|---|
| [`2_Hardware/`](2_Hardware/) | la mécanique hors carte : boîtier, pièces, sources de conception, nomenclature mécanique |
| [`3_3D-Models/`](3_3D-Models/) | les fichiers prêts à imprimer (3MF) et leur G-code tranché |
| [`9_Assets/`](9_Assets/) | la vitrine : fiche produit, affiche, images du README, et le manuel du produit ([`manual/`](9_Assets/manual/)) publié par le site |

## Licence

- **Conception matérielle** — cartes, mécanique et modèles 3D : [Open Community License v1.1](LICENSE-HARDWARE).
- **Tout le reste** — firmware, logiciel, documentation et images : [GNU GPL v3.0](LICENSE).

---

## Why Berserker?

The ZWO AM3 set the standard for grab-and-go harmonic mounts: small enough to throw in a bag, strong
enough for real imaging. **Berserker brings that class of mount to your own printer — at half the
weight**, and built for the payloads that make small mounts sweat: a C5 or a C6, astrographs, long
focal lengths. No sealed box from a catalogue: a mount you can print, take apart, understand, repair
and improve.

- **AM3-class.** The same league as the compact harmonic mounts from the shop — not the toy aisle.
- **Half the weight.** Less to carry to the dark site, more night left once you are there.
- **3D printed, core included.** The mount comes off a printer, not off a production line.
- **Open all the way.** Sources, models and files. Fork it, hack it, own it.

## At a glance

| | |
|---|---|
| Type | harmonic equatorial mount |
| Class | ZWO AM3, at half the weight |
| Construction | 3D printed, core included |
| Payloads | a C5 or a C6, astrographs, long focal lengths |

## Hardware

The hardware in this repository is the **v2.1** archive, an old iteration kept for the record: it is
not a kit (see the status below).

<p align="center"><img src="9_Assets/berserker-v2.1-3d.webp" alt="Berserker v2.1, 3D view" width="500"></p>

- `2_Hardware/` — the Fusion 360 design source, the STEP parts and the mechanical bill of materials.
- `3_3D-Models/` — the parts ready to print (3MF), and their G-code sliced for a Prusa MK3S, in PC
  and PETG.

## Status & roadmap

The design we are working on is on the bench and is not in this repository yet. The files here are
an **old iteration, v2.1**, kept for the record: they have nothing in common with the design on the
bench, and they are not a kit. The new design lands here with its first release.

## Repository layout

| Folder | Contents |
|---|---|
| [`2_Hardware/`](2_Hardware/) | mechanics outside the board: enclosure, parts, design sources, mechanical BoM |
| [`3_3D-Models/`](3_3D-Models/) | ready-to-print files (3MF) and their sliced G-code |
| [`9_Assets/`](9_Assets/) | the showcase: product sheet, poster, README images, and the product manual ([`manual/`](9_Assets/manual/)) published by the website |

## License

- **Hardware design** — boards, mechanics and 3D models: [Open Community License v1.1](LICENSE-HARDWARE).
- **Everything else** — firmware, software, documentation and images: [GNU GPL v3.0](LICENSE).

---

<!-- zurp-readme-footer:begin — paste this block once, at the end of the README, never again: the plate and the signature update themselves at each build of the site — do not edit it -->
<p align="center"><a href="https://zurp-astronomics.github.io/"><img src="https://zurp-astronomics.github.io/brand/zurp-plate.webp" alt="zUrp Astronomics enamel plate" width="400"></a></p>

<p align="center"><img src="https://zurp-astronomics.github.io/brand/signature.png" alt="zUrp Astronomics signature" width="400"></p>

<p align="center"><a href="https://zurp-astronomics.github.io/">Website</a> · <a href="https://github.com/zUrp-Astronomics">GitHub organisation</a></p>
<!-- zurp-readme-footer:end -->
