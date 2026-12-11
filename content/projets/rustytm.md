---
title: "RustyTM"
description: "Gestionnaire de tâches pour Linux en interface terminal (ratatui), écrit en Rust, avec un serveur MCP pour les assistants IA."
date: 2026-10-26T23:35:07+02:00
lastmod: 2026-12-11T12:00:00+01:00
tags: [Rust, Linux, TUI, MCP]
params:
  appCategory: DeveloperApplication
  os: "Linux"
  image: "/images/projets/rustytm.webp"
  statusLabel: ACTIVE
  kind: Rust
  link: "https://github.com/hansipie/RustyTM"
  linkLabel: "GitHub"
---

![Aperçu de RustyTM](/images/projets/rustytm.webp)

**RustyTM** est un gestionnaire de tâches pour Linux, en interface terminal, écrit en Rust avec [ratatui](https://ratatui.rs). Il rassemble sur un même écran ce qu'on cherche d'ordinaire dans plusieurs outils. Version actuelle : 1.8.1.

## Une implémentation originale
Chaque collecteur lit directement `/proc` (y compris `/proc/<pid>/fdinfo` pour l'usage GPU par processus), `/sys`, `systemctl`, `loginctl` et `nvidia-smi`. Il n'y a ni clé de licence, ni fonctionnalité verrouillée : toutes les pages sont actives.

## Les pages
Résumé, Processus (arbre, signaux, priorité, affinité, colonnes GPU et VRAM), Performances (CPU, mémoire, disques, réseau avec le nom du réseau Wi-Fi, GPU), Connexions, Fichiers ouverts, Thermique (un graphe par capteur), Batterie (état, énergie, santé, cycles, prévision), Alimentation et fréquences, Espace disque, Santé des disques (SMART), Applications installées (désinstallation avec `u`), Historique des applications, Démarrage, Services, Pilotes, Utilisateurs, Infos système, Flight Recorder (enregistrement et relecture), Benchmarks (CPU, disque, GPU, internet) et Réglages. La touche `?` affiche les raccourcis.

## Le GPU, processus par processus
La page GPU montre ce que chaque processus consomme : mémoire dédiée (VRAM), mémoire partagée (GTT) et charge de chaque moteur, regroupée en 3D, Compute, Copy et Video. AMD et Intel sont lus dans les statistiques DRM de `/proc/<pid>/fdinfo`, NVIDIA via `nvidia-smi`. RustyTM devine aussi le runtime utilisé d'après les bibliothèques chargées (CUDA, HIP, ggml, ONNX, OpenCL, Vulkan…) : c'est un indice, pas une preuve. La barre de VRAM est découpée par runtime, et la vue « All GPUs » additionne les cartes.

## Fichiers ouverts
La page Fichiers ouverts liste les descripteurs de tous les processus : fichiers, dossiers, périphériques, pipes, sockets (avec leurs extrémités et leur état) et anon inodes (eventfd, epoll, dmabuf…). Une touche par type filtre la liste, `P` garde un seul processus, `Entrée` affiche la position, le mode et les flags. Depuis la page Processus, `F` ouvre directement les fichiers du processus sélectionné.

## Un serveur MCP pour les assistants IA
RustyTM peut exposer ses données à un assistant IA compatible [MCP](https://modelcontextprotocol.io), comme Claude Code. Le serveur est désactivé par défaut et s'active dans les Réglages. Il écoute alors en HTTP sur `127.0.0.1:7419`, protégé par un jeton d'accès, et la page Réglages copie la commande à lancer :

```bash
claude mcp add --transport http rustytm http://127.0.0.1:7419/mcp --header "Authorization: Bearer <jeton>"
```

Les outils de lecture couvrent toutes les pages : processus, capteurs, GPU, connexions, fichiers ouverts, services, benchmarks, traces du Flight Recorder… On peut demander à l'assistant pourquoi la machine rame, sans copier-coller de sortie de commande.

Les actions (signaux, priorité, services, sessions, désinstallation, benchmarks, lancement d'un programme…) dépendent d'un second réglage, lui aussi désactivé par défaut. Elles s'exécutent sans la confirmation que demande l'interface, avec vos droits, et chacune s'affiche dans la barre d'état. `run_program` permet à l'assistant de lancer n'importe quelle commande : à n'activer que pour un client dont vous surveillez les demandes d'autorisation.

Côté sécurité, le serveur n'écoute que sur la boucle locale, refuse les requêtes sans jeton ou venant d'une page web d'un autre site, et limite la taille des requêtes et les connexions. `settings.json`, qui contient le jeton, n'est lisible que par vous (mode 600). « Nouveau jeton » révoque les clients déjà configurés.

## Pour les curieux
- `rustytm --page=drivers` ouvre directement une page.
- `rustytm --dump=connections --size=160x40` rend une page en texte, pratique pour des captures ou des scripts.
- `rustytm --record=30` lance le Flight Recorder sans interface.
- `rustytm --bench=cpu|disk|gpu|internet|all` exécute les benchmarks.
- `rustytm --mcp-http[=PORT]` lance le serveur MCP sans interface, `rustytm --mcp` le sert sur stdin/stdout.
- Les graphes partagent le même rendu : aires braille lissées, dégradé vert → ambre → rouge selon la charge.
- RustyTM ne redessine l'écran que lorsque quelque chose change : il consomme quelques pourcents d'un cœur et environ 10 Mo de mémoire.

## Installation
```bash
cargo install rustytm --locked
rustytm update   # vérifie crates.io et installe la dernière version
```

En quittant, RustyTM signale si une version plus récente existe sur crates.io. La variable `RUSTYTM_NO_UPDATE_CHECK=1` désactive cette vérification.

## Limites
Linux uniquement. Certaines pages dépendent d'outils présents sur la machine : `nvidia-smi` pour le GPU NVIDIA, `iw` et `nmcli` pour le Wi-Fi, `smartctl` pour la santé des disques et `dmidecode` pour les barrettes mémoire (ces deux derniers demandent souvent les droits root). Les processus des autres utilisateurs ne peuvent pas être inspectés côté GPU.

[GitHub →](https://github.com/hansipie/RustyTM)
