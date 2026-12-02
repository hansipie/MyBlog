---
title: "Pixfect"
description: "Application de bureau hors ligne qui transforme le faux pixel art généré par IA en vrai pixel art propre, sur une grille régulière."
date: 2026-12-02T12:15:46+01:00
tags: [TypeScript, Electron, React, Pixel art]
params:
  appCategory: DesignApplication
  os: "Windows, macOS, Linux"
  image: "/images/projets/pixfect.webp"
  statusLabel: ACTIVE
  kind: Desktop
  link: "https://github.com/hansipie/pixfect"
  linkLabel: "GitHub"
---

![Espace de travail de Pixfect : deux sprites de robot orange générés par IA à gauche, leur version nettoyée à droite, réglages de grille et de palette en dessous](/images/projets/pixfect.webp)

**Pixfect** transforme le pixel art généré par IA en vrai pixel art. Les générateurs produisent des images qui *ressemblent* seulement à du pixel art : des blocs de tailles inégales qui sortent de la grille, des bords flous, du bruit de compression et des dizaines de teintes presque identiques. Pixfect en tire une image à sa résolution réelle, avec une seule couleur par pixel logique, sur une grille régulière et avec une palette propre.

C'est une application de bureau hors ligne (Windows, macOS, Linux), écrite en TypeScript avec Electron et React, dont l'interface imite un écran de borne d'arcade.

## Fonctionnalités
- **Nettoyage en un clic** : détection de la grille cachée (y compris des tailles non entières ou qui dérivent), une couleur par cellule (la couleur dominante, jamais une moyenne), fusion des teintes bruitées en palette et suppression des pixels parasites. La confiance dans la grille détectée s'affiche en cœurs.
- **Comparaison** côte à côte, en alternance ou en mode **DIFF**, qui surligne en rouge les pixels modifiés.
- **Réglages** : taille et décalage de grille à la main avec grille superposée, nombre de couleurs, palettes prédéfinies (PICO-8, DB16, DB32, ENDESGA 32, Game Boy, 1-bit), import et export de palettes (`.hex`, `.gpl`, `.png`), couleurs modifiables, suppression du fond (automatique ou à la pipette) avec une transparence binaire.
- **Exports** PNG à la résolution réelle ou agrandis d'un facteur entier (×1 à ×32), avec des blocs parfaitement nets.
- **Lots d'images** : plusieurs frames ou sprites traités ensemble avec la même taille de pixel et une palette partagée, puis exportés d'un coup. Les fichiers animés peuvent être chargés comme un lot de frames.
- **Au clavier** : chaque réglage est une entrée de menu d'arcade, les flèches déplacent le curseur.

## Confidentialité
Tout se passe sur l'ordinateur : l'application ne fait aucune requête réseau et les images ne sont jamais enregistrées sans action de votre part.

## Installation
Les installateurs sont sur la [dernière release](https://github.com/hansipie/pixfect/releases/latest) : `.exe` pour Windows, `.dmg` pour macOS (Apple Silicon et Intel), AppImage et `.deb` pour Linux. Les versions Windows et macOS ne sont pas encore signées : le système affiche un avertissement au premier lancement (sur macOS, lancer `xattr -cr /Applications/Pixfect.app`).

## Limites
- Formats acceptés : PNG, JPEG et WEBP, 50 Mo et 4096 × 4096 pixels au maximum.
- Images fixes uniquement (une animation se traite comme un lot de frames).
- Sur une photo ou une image qui n'est pas du pixel art, la détection de grille est peu fiable.

[GitHub →](https://github.com/hansipie/pixfect)
