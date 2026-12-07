---
date: 2026-12-07
last_revision: 2026-12-07
status: active — onglet Overview de la page produit de Berserker, en français (readme-kit § 7)
referenced_by: 9_Assets/README.md
author: engineer
---

## Ce qu'est Berserker

Berserker est une monture équatoriale harmonique de la classe ZWO AM3, imprimée en 3D, noyau compris,
deux fois plus légère, et taillée pour les charges qui font transpirer les petites montures : un C5 ou
un C6, des astrographes, de longues focales. C'est du matériel ouvert de bout en bout.

La conception sur laquelle nous travaillons est au banc, et elle n'est pas encore publiée. Ce que porte
le dépôt est l'archive mécanique d'une ancienne itération, la **v2.1**. Cette page dit ce qu'est cette
archive, pourquoi elle est figée, et à quoi elle sert.

![Berserker v2.1, vue 3D](../berserker-v2.1-3d.webp)

## Ce que contient l'archive v2.1

La conception, dans [`2_Hardware/`](../../2_Hardware/) :

- **La source Fusion 360** de toute la monture, `Berserker-v2.1_assembly.f3d`.
- **La pince Vixen**, en pièce STEP, avec son plan en PDF.
- **Une vue 3D** de la monture, l'original en pleine taille de l'image ci-dessus.
- **La nomenclature mécanique**, en texte brut : les pièces imprimées, en PETG et en PC-CF ; la
  mécanique, avec des moteurs pas à pas, des réducteurs harmoniques, des courroies, des poulies et des
  roulements ; l'électronique, un contrôleur TeenAstro Redux et une batterie d'outillage électroportatif ;
  la visserie et les inserts en laiton ; et une queue d'aronde Vixen en aluminium usinée par CNC.

Les pièces imprimées, dans [`3_3D-Models/`](../../3_3D-Models/) : sept pièces, chacune en projet
PrusaSlicer (3MF), qui déclare son matériau.

| Pièce | Nom de fichier | Matériau du projet 3MF |
|---|---|---|
| socle | `base` | PC |
| corps inférieur | `bas` | PC |
| corps central | `central` | PC |
| flanc gauche | `gauche` | PC |
| flanc droit | `droite` | PC |
| boîtier électronique | `carter-electronique` | PETG |
| support de batterie | `support-batterie` | PETG |

## Pourquoi elle est figée

- **C'est une ancienne itération.** La v2.1 a précédé la conception au banc, et elle n'a rien de
  commun avec elle : ni ses dimensions, ni ses pièces, ni sa nomenclature.
- **Elle n'a jamais été validée.** Rien n'y a été éprouvé sur du vrai matériel.
- **Ce n'est pas un kit.** Ne la construisez pas. Les fichiers sont gardés tels qu'ils étaient, pour
  mémoire : ils ne sont ni corrigés, ni mis à jour.

## Ce que vous pouvez en faire

- **L'étudier.** Ouvrez la source Fusion 360 pour voir comment la monture était assemblée, lisez la
  nomenclature pour voir de quoi elle était faite.
- **Ouvrir les pièces.** Chargez la pince STEP dans n'importe quel outil de CAO ; ouvrez les projets 3MF
  dans PrusaSlicer pour voir chaque pièce, son orientation et ses réglages de tranchage.
- **La réutiliser.** La mécanique et les modèles 3D sont sous
  [Open Community License v1.1](../../LICENSE-HARDWARE) ; tout le reste sous
  [GNU GPL v3.0](../../LICENSE).

La nouvelle conception arrivera dans le dépôt avec sa première release ; suivez le dépôt (« Watch »)
pour savoir quand.
