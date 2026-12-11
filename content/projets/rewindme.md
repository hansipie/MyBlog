---
title: "Rewind Me"
description: "Rewind Me: A Robot Love Story, jeu de puzzle à timing où seul le robot remonte le temps. Disponible sur Android et iOS."
date: 2026-07-15T01:35:42+02:00
lastmod: 2026-12-11T12:00:00+01:00
tags: [Jeu, Puzzle, Android, iOS, Godot]
params:
  appCategory: GameApplication
  os: "Android, iOS"
  image: "/images/projets/rewindme.webp"
  statusLabel: ACTIVE
  kind: Jeu
  link: "https://rewindme.ansicode.fr"
  linkLabel: "Voir le site"
---

![Aperçu de Rewind Me](/images/projets/rewindme.webp)

**Rewind Me: A Robot Love Story** est un jeu de puzzle à timing, édité de façon indépendante. Le joueur guide un petit robot jusqu'à une date importante. Seul le robot remonte le temps : le monde et ses dangers continuent d'avancer à leur propre rythme.

## Gameplay
- **Avancer** : on tourne une manivelle pour faire avancer le robot, et son trajet est enregistré.
- **Reculer** : le robot repasse par le chemin enregistré pour retrouver une position sûre.
- **Attendre** : on observe le rythme du monde et on choisit le bon moment.
- **Dangers** : un oiseau qui rase les murs, un cochon qui charge, un papillon imprévisible et un boomerang.

La boucle de jeu est simple : observer les trajectoires, se synchroniser, échouer vite et recommencer. Quand le robot ralentit le temps, le monde se dédouble en rouge et bleu, d'autant plus que le ralenti est fort.

## Dulcinée, un second personnage
Une fois la campagne du robot terminée en difficulté Normal, **Dulcinée** devient jouable. Elle joue en miroir, de droite à gauche, et ne touche pas au temps : elle avance en temps réel. Sa compétence **Phase** lui permet de traverser les ennemis, deux fois par niveau. Elle a sa propre campagne de 25 niveaux, pensée autour de cette compétence, et ses propres scènes aux niveaux 16 et 20. Chaque personnage garde sa partie en cours.

## Contenu
- Deux campagnes de 25 niveaux conçus à la main, une par personnage
- 3 modes de difficulté
- **Mode Challenge** : une course de survie sans fin, débloquée en finissant l'histoire. Les saisons défilent toutes les 60 secondes, le jour et la nuit alternent, les vagues d'ennemis accélèrent (oiseaux, cochons, loups la nuit, papillons, boomerangs) et un seul choc met fin à la partie. Si Dulcinée est débloquée, le robot y gagne la compétence Phase.
- Histoire sans dialogues en cinq petites scènes
- Saisons, lumière et météo changeantes
- Identité sonore centrée sur la manivelle, musique évolutive

## Contrôles
Sur ordinateur : `→` / `D` fait avancer la timeline du robot, `←` / `A` la rembobine, `+` / `-` accélèrent ou ralentissent le monde par paliers (de ×1/16 à ×1), `P` ouvre le menu pause et `Espace` / `Entrée` démarre ou passe à la suite.

## Score et partage
- Un **compte à rebours** proportionnel à la distance s'applique à chaque niveau, réglé par la difficulté (Easy ×6, Normal ×4, Hard ×2).
- Un panneau `TIMING` donne, après chaque niveau, le temps de la tentative réussie, le cumul et le nombre total d'échecs.
- Les **10 meilleurs résultats** sont conservés par mode (histoire du robot, histoire de Dulcinée, Challenge) et par difficulté, dans une fenêtre `HI-SCORE` à onglets. Le Challenge classe les parties les plus longues, avec leur distance.
- Le bouton `SHARE` génère une image du score choisi et l'envoie à la feuille de partage native sur Android et iOS (hashtag `#RewindMe`).

## Disponibilité
- **Android** : jeu complet sur Google Play, démo gratuite de 5 niveaux
- **iOS** : jeu complet sur l'App Store
- **PC** : annoncé, page Steam en préparation

## Coulisses
Le jeu est développé avec le moteur **Godot** (version actuelle du jeu : 4.2.0). La dernière version allège aussi le téléchargement Android, de 43 à 33 Mo environ. Un site vitrine présente le jeu, ses captures et sa politique de confidentialité.

[Voir le site →](https://rewindme.ansicode.fr)
