---
title: "Shelld"
description: "Démon shell persistant en C++17 : des sessions bash qui survivent aux connexions des clients, pilotées par une socket Unix."
date: 2026-12-06T16:00:00+01:00
tags: [C++, Linux, Shell, Daemon]
params:
  appCategory: DeveloperApplication
  os: "Linux"
  image: "/images/projets/shelld.webp"
  statusLabel: ACTIVE
  kind: C++
  link: "https://github.com/hansipie/Shelld"
  linkLabel: "GitHub"
---

![Schéma de Shelld : des clients éphémères se connectent au démon, qui garde des sessions Bash persistantes](/images/projets/shelld.webp)

**Shelld** est un démon shell persistant écrit en C++17. Il maintient des sessions shell qui survivent aux connexions des clients, ce qui permet d'exécuter des commandes par une API sans lancer un nouveau processus shell à chaque fois.

## Fonctionnalités
- **Sessions persistantes** : l'environnement et le répertoire courant sont conservés d'une commande à l'autre.
- **Plusieurs sessions** indépendantes en parallèle, chacune avec son propre bash et son propre PTY.
- **Support du PTY** : compatible avec les programmes interactifs et plein écran (vim, less, top...).
- **Émulation de terminal** : la sortie passe par un vrai émulateur VT (libghostty-vt), si bien que les barres de progression à base de retour chariot, les couleurs et les effacements de ligne s'affichent comme dans un terminal.
- **Captures d'écran** : la commande `SCREEN` lit l'écran courant d'une session, y compris celui d'un programme plein écran.
- **Jobs asynchrones** : lancer une commande longue sans bloquer, puis interroger sa sortie pour suivre la progression. Chaque job rapporte son code de sortie et se termine en `COMPLETED` ou `FAILED`.
- **Signaux** : envoi de SIGINT au processus en cours.
- **Délai configurable** : 30 secondes pour `EXEC`, 10 minutes par défaut pour les jobs asynchrones.

## Usages
Automatisation depuis d'autres applications, point d'entrée pour des pipelines CI/CD, exécution à distance par API, backend de terminal intégré pour un IDE ou un éditeur, et agents IA qui pilotent un shell et relisent ce qu'affiche un programme plein écran.

## Utilisation
Le protocole est du texte brut sur une socket Unix, une commande par connexion. Le client `shelld-cli`, compilé avec le démon, enveloppe ce protocole en commandes courtes :

```bash
shelld-cli new dev                        # créer une session
shelld-cli run dev 'cd /tmp && ls | head' # exécuter une commande
shelld-cli run dev pwd                    # → /tmp (l'état est conservé)
shelld-cli bg dev 'sleep 60; echo done'   # job en arrière-plan
shelld-cli follow dev 2                   # suivre la sortie d'un job
```

## Sécurité
La socket Unix est créée en mode `0600`, et les connexions d'un autre utilisateur que celui du démon sont rejetées (`SO_PEERCRED`).

## Compilation
Shelld a besoin de [libghostty-vt](https://lib.ghostty.org/vt/) 1.0 ou plus récent, lié statiquement, dont la compilation demande Zig 0.17.x. Le démon se construit ensuite avec CMake :

```bash
git clone https://github.com/hansipie/shelld.git
cd shelld/src
PKG_CONFIG_PATH=$HOME/.local/lib/pkgconfig cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Le dépôt ne publie pas de release : il faut compiler soi-même. La procédure complète (dont la compilation de libghostty-vt) est dans le README.

## Limites
- `EXEC` a un délai fixe de 30 secondes ; pour les commandes plus longues, utiliser `EXEC_ASYNC`.
- Une seule commande à la fois par session ; il faut plusieurs sessions pour travailler en parallèle.
- Pas de stdin interactif : impossible de répondre à une invite (mot de passe, `[y/N]`).
- Les jobs sont perdus au redémarrage du démon.
- Au plus 10 connexions clientes simultanées.

Licence MIT.

[GitHub →](https://github.com/hansipie/Shelld)
