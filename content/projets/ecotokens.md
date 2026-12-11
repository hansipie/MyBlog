---
title: "ecotokens"
description: "Outil Rust de réduction de contexte et d'analyse pour workflows LLM : recherche de code, résumés et économie de tokens."
date: 2026-02-21T22:33:27+02:00
lastmod: 2026-12-11T12:00:00+01:00
tags: [Rust, LLM, CLI, Open source]
params:
  appCategory: DeveloperApplication
  image: "/images/projets/ecotokens.webp"
  statusLabel: ACTIVE
  kind: Rust
  link: "https://github.com/hansipie/ecotokens"
  linkLabel: "GitHub"
---

![Aperçu de ecotokens](/images/projets/ecotokens.webp)

**ecotokens** est un outil en ligne de commande, écrit en Rust, qui réduit ce que les assistants de code IA envoient réellement au modèle. Il s'installe en une commande, sans configuration, puis filtre automatiquement les sorties de commandes, les lectures de fichiers, les résultats de recherche et les listings de répertoires.

## Le problème
Un assistant comme Claude Code relit en permanence des sorties volumineuses (`grep`, `git`, `cargo`, listings…). Elles remplissent la fenêtre de contexte, coûtent des tokens et noient l'information utile.

## Comment ça marche
- Un **hook PreToolUse** intercepte chaque commande shell avant que sa sortie n'atteigne le modèle : il applique un filtre propre à la famille de commande (git, cargo, python…), compresse et enregistre les économies.
- Un **hook PostToolUse** traite les résultats des outils natifs (lecture de fichiers, recherche, glob) : compression par plan pour le code source, élagage des résultats de recherche.
- Les erreurs, échecs et stack traces ne sont jamais supprimés, et les secrets sont masqués avant filtrage.

## Résultats mesurés
Sur ma propre station de travail, entre le 8 novembre et le 7 décembre 2026, ecotokens a enregistré **14 920 exécutions de hooks** : **35 483 197 tokens avant filtrage**, **7 940 002 après**, soit **27 543 195 tokens économisés (77,6 %)**. Précision importante : seules 42,9 % des commandes ont donné lieu à une économie, et les résultats d'outils de l'agent Hermes représentent à eux seuls 86 % du gain ce mois-ci. Sur tout l'historique (du 6 mars au 7 décembre, 68 882 exécutions), la réduction atteint 84,0 %. La méthodologie détaillée est dans `docs/BENCHMARKS.md` du dépôt.

## Fonctionnalités
- Tableau de bord interactif des gains (TUI) par famille de commandes ou par projet
- Intelligence de code : recherche BM25 et vectorielle, recherche de symboles, graphe d'appels, détection de quasi-doublons, y compris sur les projets Godot (fichiers GDScript)
- Serveur MCP exposé en stdio, enregistré automatiquement à l'installation
- Compatible Claude Code, Antigravity (CLI, 2.0 et IDE), Codex, Hermes, Pi, Gemini CLI, Qwen Code et OpenCode
- Commandes longues lisibles en direct : la sortie d'erreur s'affiche au fil de l'eau et un message d'état périodique (durée, lignes produites, erreurs) montre qu'une compilation ou une suite de tests n'est pas bloquée
- Masquage des secrets étendu à tous les formats courants de clés privées (PKCS#8, SSH2, PGP)
- En option : résumés par un modèle Ollama local, abréviations de mots, routeur de modèles, reprise de session (`/handoff`)

## Installation
```bash
cargo install --git https://github.com/hansipie/ecotokens
ecotokens install
```
Dans un terminal, `ecotokens install` ouvre un assistant plein écran : on coche les agents installés, puis les fonctions qu'ils prennent en charge, et un récapitulatif montre ce qui va changer avant d'écrire quoi que ce soit. `ecotokens setup` rouvre cet assistant sur l'installation existante pour la modifier, et `ecotokens doctor` vérifie la configuration de chaque agent.

Alternative avec mise : `mise use github:hansipie/ecotokens`.

## Limites
- Le gain dépend fortement des commandes et des agents que vous utilisez : les 77,6 % ci-dessus viennent de mon usage, pas d'une garantie.
- Les fonctions de routage de modèle, de reprise de session et le panneau compagnon ne concernent que Claude Code.
- Avec Antigravity, seules les commandes shell sont filtrées : les lectures de fichiers natives et la réindexation automatique ne sont pas disponibles, faute de hooks adaptés.

[GitHub →](https://github.com/hansipie/ecotokens)
