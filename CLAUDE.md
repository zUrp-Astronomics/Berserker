# Berserker

Monture équatoriale harmonique imprimée en 3D (zUrp Astronomics). Ce dépôt ne porte que l'archive
mécanique de l'ancienne itération **v2.1** : pas de code, pas de firmware, pas de suite de tests.

## Stack

- **Fusion 360** : source de conception, `2_Hardware/Berserker-v2.1_assembly.f3d` (archive Fusion,
  binaire).
- **STEP** (ISO 10303-21) : pièces échangeables, `2_Hardware/*.step` ; plan PDF associé.
- **PrusaSlicer 2.6** : projets `3_3D-Models/*.3mf` (config du slicer embarquée dans
  `Metadata/Slic3r_PE.config`), réglés pour **Prusa MK3S**, couche 0,2 mm, en PC ou PETG.
- Nomenclature mécanique en texte brut : `2_Hardware/Berserker-v2.1_hardware-bom.txt`.

## Conventions

- **Doc publique** : le projet écrit le fond de `README.md` (français puis anglais) et de `9_Assets/`
  (fiche `zurp.yml`, manuel `manual/`, images) ; l'agence (l'architecte du site) en tient la forme,
  selon le § 2 et le § 7 du kit de l'org (lien ci-dessous). Les blocs d'en-tête et de pied de page
  du README ne se modifient pas. `LICENSE` et `LICENSE-HARDWARE` restent hors de portée d'un
  ticket du projet. Le `status:` de `zurp.yml` ne change que sur décision de l'humain.
- `.github/workflows/zurp-site.yml` est une copie verbatim du `zurp-site.yml` du kit de l'org : un
  ticket ne le modifie que pour le recopier à l'identique depuis le kit, jamais pour l'adapter.
- L'arborescence `0_` à `9_`, le nommage des fichiers de carte et celui des fichiers mécaniques
  (`2_Hardware/`, `3_3D-Models/`) sont définis au § 5 du kit de l'org :
  https://github.com/zUrp-Astronomics/.github/blob/main/readme-kit/README.md — s'y référer, ne pas
  les redéfinir ici.
- Chaque dossier a son `README.md` : la doc propre à un dossier va là, pas dans ce fichier.

## Gotchas

- **La v2.1 est une archive** : non validée, à ne pas construire, sans rien de commun avec la
  conception en cours (pas encore dans le dépôt). Ne pas s'en servir comme référence de dimensions
  ou de BoM pour la nouvelle conception, et ne pas « corriger » ses fichiers.
- **Binaires** : `.f3d`, `.3mf`, `.png`, `.pdf`, `.webp` ne s'éditent pas en texte ; seul l'outil
  d'origine les modifie. Un agent ne peut pas les régénérer.
- **Pas de fichier d'impression tranché** : la v2.1 n'est pas re-tranchée, et aucun `.gcode` ni
  `.bgcode` ne s'ajoute au dépôt pour elle. Le matériau d'une pièce est celui que déclare son 3MF :
  `unzip -p 3_3D-Models/<f>.3mf Metadata/Slic3r_PE.config | grep '^; filament_type'`.
- **Git refuse tout fichier au-delà de 100 Mo** et Git LFS n'est pas configuré : vérifier la taille
  avant d'ajouter un export.
- `.gitattributes` (`* text=auto`) normalise les fins de ligne des fichiers texte, STEP
  compris.
- Pas de suite de tests : le job CI `no-harness-yet` (`.gitea/workflows/ci.yml`) n'en porte pas.
  Son step « Check of zUrp-Astronomics » joue le contrôle de l'org et échoue si ce contrôle trouve
  une erreur ; mais il passe aussi, avec l'avertissement « NO CHECK RAN », quand le contrôle n'a pas
  pu être téléchargé. Un vert ne prouve donc le contrôle que si le log porte la ligne `0 errors`, et
  il ne prouve jamais rien d'autre sur le contenu.
