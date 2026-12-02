+++
title = "Votre pixel art généré par IA n'est pas du pixel art. Pixfect corrige ça."
seoTitle = "Pixfect : du vrai pixel art à partir d'images IA"
date = "2026-12-02T14:00:00+01:00"
draft = false
slug = "pixfect-pixel-art-ia"
description = "Pixfect, application gratuite et hors ligne, transforme le faux pixel art généré par IA en vrai pixel art : vraie grille, palette propre, résolution native."
tags = [
  "Pixfect",
  "Pixel art",
  "Electron",
  "TypeScript",
  "IA",
  "Gamedev",
  "Open source"
]
categories = [ "IA" ]
preview = "/20261202-pixfect-pixel-art-ia/01-ecran-titre.png"
+++

![Écran titre de Pixfect, style borne d'arcade, avec le logo orange et les choix OPEN, PASTE et SET.](/20261202-pixfect-pixel-art-ia/01-ecran-titre.png)

Demandez à un modèle d'image un « chevalier en pixel art 16 bits » et vous obtenez quelque chose qui fait illusion de loin. Zoomez et tout s'écroule. Les « pixels » sont des blocs de 8,4 pixels écran, pas 8. Ils dérivent hors de la grille à mesure qu'on traverse l'image. Les bords sont flous, du bruit façon JPEG s'invite, et ce qui devrait être une seule nuance de vert est en réalité 40 verts légèrement différents.

Glissez ça dans un moteur de jeu ou un éditeur de sprites et vous passez l'heure suivante à nettoyer à la main. J'en ai eu assez, alors j'ai créé **[Pixfect](/projets/pixfect/)**, une application de bureau open source qui fait ce nettoyage à votre place. La version 1.0.0 sort aujourd'hui, pour Windows, macOS et Linux.[^1]

## Ce que fait vraiment Pixfect

Pixfect prend une image qui *ressemble* seulement à du pixel art et la reconstruit en vrai pixel art :

- **Il retrouve la grille cachée.** Il détecte la taille d'un pixel logique, y compris les tailles fractionnaires (8,4 px) et les grilles qui dérivent dans l'image. La confiance s'affiche sous forme de cinq cœurs, et quand elle est faible, un bouton **?** explique pourquoi (bords peu marqués, découpes qui ne tombent pas sur les changements de couleur, trop de couleurs…).
- **Une couleur par case.** Chaque case prend sa couleur dominante, jamais une moyenne mélangée, donc pas de nouvelles teintes boueuses.
- **Il nettoie la palette.** Les nuances quasi identiques sont d'abord fusionnées, puis la palette est réduite au nombre de couleurs choisi (de 2 à 256). On peut aussi s'aligner sur une palette prédéfinie : PICO-8, DB16, DB32, ENDESGA 32, Game Boy ou 1 bit.
- **Il supprime les pixels parasites.** Un pixel isolé qui n'est qu'une légère variante de ses voisins est absorbé. Les détails contrastés comme les yeux, les reflets et les lignes d'un pixel sont conservés.
- **Il exporte à la résolution native.** Un pixel logique devient un vrai pixel. On peut aussi exporter un agrandissement entier (×1 à ×32) avec des blocs parfaitement nets.[^1]

![Espace de travail de Pixfect : un sprite de robot orange, original à gauche et résultat à droite, avec les réglages de grille, de palette, de fond et d'export en dessous.](/20261202-pixfect-pixel-art-ia/02-espace-de-travail.png)

Chaque changement de réglage retraite l'image en moins d'une seconde, si bien que les ajustements semblent instantanés.[^1]

## Quand la détection automatique se trompe

Aucun détecteur n'est parfait, alors Pixfect permet de vérifier et de corriger facilement le résultat :

- **GRID: ON** superpose la grille détectée à l'original. Si les lignes ne tombent pas entre les « gros pixels », passez en manuel et ajustez **CELL** (par pas de 0,1 px) et **OFFSET**.
- **COMPARE: FLIP** alterne entre l'original et le résultat au même endroit.
- **COMPARE: DIFF** surligne en rouge chaque pixel modifié et donne le pourcentage de changement, en ignorant le bruit de compression imperceptible.

Règle empirique tirée du guide : des pixels doublés ou des lignes en escalier signifient que la taille de case est fausse. Trop de nuances proches veut dire qu'il faut baisser le nombre de couleurs (8 à 16 suffisent souvent).[^1]

## Pensé pour les assets de jeu, pas seulement pour des images isolées

Certaines fonctions existent parce que je voulais utiliser des sprites IA dans de vrais projets :

- **Lots d'images.** On charge plusieurs frames ou variantes d'un coup. Elles partagent une même taille de case et **une seule palette**, donc une animation ne clignote pas entre des couleurs légèrement différentes. On les exporte toutes dans un dossier en un clic. Si vous déposez un fichier animé, Pixfect propose de charger ses frames comme un lot.
- **Import et export de palettes** en `.hex` (Lospec), `.gpl` (GIMP/Aseprite) et `.png`. On peut aussi cliquer sur une pastille pour remplacer cette couleur partout.
- **Suppression du fond.** `AUTO` agit comme un pot de peinture depuis les bords de l'image, `PICK` utilise une pipette et retire cette couleur partout, y compris dans les trous du sprite. La transparence est toujours binaire, jamais semi-transparente, ce dont le pixel art a besoin.
- **RELOAD.** Modifiez le fichier dans un autre outil, rechargez, et les mêmes réglages s'appliquent à la nouvelle version.[^1]

## Hors ligne, privé, pensé pour le clavier

Pixfect n'effectue **aucune requête réseau**. Les images restent en mémoire et ne quittent jamais votre machine. Les seules choses qu'il retient d'une session à l'autre sont le dernier facteur d'export et le dernier dossier utilisé.[^1]

L'interface imite un vieil écran d'arcade (police Press Start 2P, curseur `◀`, `GAME OVER` pour les erreurs inattendues). Chaque contrôle est une entrée de menu : les flèches pour se déplacer, Entrée pour valider, Gauche/Droite pour changer les valeurs. La souris fonctionne aussi, et on peut glisser-déposer une image depuis n'importe où, y compris un navigateur ou une application Flatpak sans fichier sur disque.[^1]

## Sous le capot

Pour les développeurs qui me lisent, la pile technique est TypeScript, Electron et React. La partie intéressante se trouve dans `src/core`, une bibliothèque de traitement sans framework sur laquelle reposent la coquille Electron et l'interface React.[^1]

Le projet compte plus de tests que d'écrans :

- `npm run bench` lance un banc d'essai de précision de détection de grille et de correspondance des pixels sur un jeu d'images volontairement dégradées, généré par `npm run fixtures`.
- `npm run test:e2e` construit l'application et la pilote avec Playwright, avec en plus des références de régression visuelle.
- `npm run check` est le garde-fou de la CI : formatage, lint, vérification des types, tests unitaires et d'intégration, couverture.[^1]

Le compiler soi-même tient en quatre commandes (Node.js 22+, npm 10+) :

```bash
npm ci
npx install-electron
npm run dev        # rechargement à chaud
npm run dist       # installeurs pour votre OS dans dist/
```

## L'essayer

Récupérez l'installeur pour votre système dans la dernière version publiée :[^2]

| Système | Fichier |
|---------|---------|
| Windows (x64) | `Pixfect.Setup.<version>.exe` |
| macOS (Apple Silicon / Intel) | `Pixfect-<version>-arm64.dmg` / `Pixfect-<version>.dmg` |
| Linux (toutes distributions) | `Pixfect-<version>.AppImage` |
| Debian / Ubuntu | `pixfect_<version>_amd64.deb` |

Les versions Windows et macOS ne sont pas encore signées. Sous Windows, cliquez sur **Informations complémentaires** puis **Exécuter quand même**. Sous macOS, après avoir déplacé l'application dans Applications, lancez :

```bash
xattr -cr /Applications/Pixfect.app
```

Pixfect est sous licence MIT. Si vous générez des sprites avec l'IA, donnez-lui votre pire image et dites-moi combien de cœurs elle obtient. Issues, palettes et pull requests sont les bienvenues sur [GitHub](https://github.com/hansipie/pixfect).

[^1]: README et guide utilisateur de Pixfect, GitHub, consultés le 2 décembre 2026. https://github.com/hansipie/pixfect

[^2]: Version 1.0.0 de Pixfect, publiée le 2 décembre 2026. https://github.com/hansipie/pixfect/releases/tag/v1.0.0
