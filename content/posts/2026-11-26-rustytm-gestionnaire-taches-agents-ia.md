+++
title = "Et si un agent IA pouvait lire votre gestionnaire de tâches ?"
seoTitle = "RustyTM : le gestionnaire de tâches lu par l'IA"
date = "2026-11-26T19:35:00+01:00"
draft = false
slug = "rustytm-gestionnaire-taches-agents-ia"
description = "RustyTM ouvre le gestionnaire de tâches Linux aux agents IA via MCP. De quoi enquêter sur un GPU saturé ou un ralentissement."
tags = [
  "RustyTM",
  "Linux",
  "Rust",
  "MCP",
  "Agents IA",
  "IA"
]
categories = [ "Linux" ]
preview = "/20261126-rustytm-agents-ia/01-hero.png"
+++

![Illustration d'un gestionnaire de tâches affichant processeur, mémoire, disque et liste de processus, relié par une flèche à un panneau d'analyse.](/20261126-rustytm-agents-ia/01-hero.png)

Un modèle tourne en local et répond à la vitesse d’un escargot. Le GPU travaille, mais est-ce bien le modèle qui l’occupe ? Est-ce qu’un autre programme lui prend sa mémoire vidéo ? La réponse est peut-être déjà sous mes yeux, répartie entre trois écrans du gestionnaire de tâches. C’est à moi de faire le rapprochement.

Je voulais pouvoir poser la question directement : « Qu’est-ce qui monopolise mon GPU en ce moment ? Montre-moi les chiffres, dis moi si il y a un problème et comment le corriger. » C’est l’idée derrière la version 1.7.0 de **RustyTM**, mon gestionnaire de tâches open source pour Linux. Cette version, sortie le 20 novembre 2026, ajoute un serveur MCP pour que des assistants comme Claude Code puissent interroger les mêmes données que celles que je consulte dans le terminal.

## Donner des mesures à l’agent

MCP, pour *Model Context Protocol*, définit une façon pour un assistant d’appeler les outils d’une autre application. Dans RustyTM, cela veut dire demander la liste des processus, l’état de la mémoire ou l’activité d’une carte graphique et recevoir des données structurées. La version 1.7.0 expose 25 outils de consultation qui couvrent notamment les processus, les disques, le réseau, les services et les traces enregistrées.

Un agent qui dispose déjà d’un terminal peut lancer des commandes de diagnostic. L’intérêt de RustyTM est de lui donner un point d’entrée commun pour poser ces questions, sans lui accorder un accès au shell **pour cette tâche**. RustyTM fournit les mesures. L’agent choisit lesquelles consulter, les rapproche et explique ce qu’il peut en déduire. Je peux ensuite ouvrir le gestionnaire et vérifier ce qu’il me raconte.

## Ce que ça change quand la machine rame

![Courbes de processeur, de mémoire et de disque sur une même chronologie, avec un pic simultané repéré par un curseur vertical.](/20261126-rustytm-agents-ia/02-ralentissement.png)

**Un modèle local qui ralentit.** Je peux demander quels processus utilisent la mémoire vidéo et si le GPU travaille réellement. Un processus qui réserve beaucoup de mémoire n’est pas forcément celui qui fait les calculs. En regardant les deux mesures, l’agent peut distinguer une piste à vérifier d’un coupable désigné trop vite. RustyTM expose justement l’usage de la mémoire vidéo et l’activité GPU par processus lorsque ces données sont disponibles.

**Une compilation qui prend deux fois plus de temps.** Au lieu de lui demander comment accélérer une compilation en général, je peux lui demander ce qui se passe pendant celle-ci. Si le processeur est peu occupé alors que le disque travaille beaucoup, l’agent peut me proposer de regarder du côté des entrées-sorties. Après un changement, je peux lui faire refaire la même lecture. Un seul essai ne suffit pas pour conclure, mais j’ai déjà une hypothèse à tester.

**Un ralentissement qui a disparu quand j’ouvre le gestionnaire.** Le *Flight Recorder* de RustyTM permet d’enregistrer une trace puis de la relire. Si j’ai capturé l’incident, je peux demander à l’agent ce qui change juste avant le pic et à quel moment la machine revient à la normale. Il peut lire la trace via MCP. Sans enregistrement, il doit dire qu’il ne sait pas ce qui s’est passé. Et deux courbes qui montent ensemble ne prouvent pas que l’une a causé l’autre.

Ces exemples résument l’usage qui m’intéresse le plus. Je décris un symptôme et l’agent me ramène des observations que je peux vérifier, avec une prochaine étape à essayer. Il peut aussi me dire que les mesures disponibles ne départagent pas encore deux explications.

## Du diagnostic au rapport de bug

![Un pic repéré sur une courbe d'activité est relié à un rapport de bug contenant une liste d'étapes à cocher.](/20261126-rustytm-agents-ia/03-rapport-de-bug.png)

J’aimerais aussi m’en servir quand un problème ne se reproduit que sur une machine. Aujourd’hui, quand quelqu’un me dit « ça rame chez moi », il faut souvent plusieurs allers-retours pour obtenir les bonnes informations. Un agent pourrait partir du symptôme, relever les mesures utiles pendant que le problème se manifeste et préparer un rapport avec les étapes pour le reproduire. La personne qui signale le bug pourrait ensuite relire le rapport et retirer les détails qu’elle ne veut pas partager.

Ce serait une façon de faire travailler ensemble le gestionnaire de tâches et l’outil de développement, sans transformer RustyTM en outil de support. Je garde une application que je peux ouvrir sans IA. Quand une enquête mérite un coup de main, je peux brancher le client de mon choix.

## Observer d’abord, agir si nécessaire

![Un œil et une courbe d'activité reliés à un agent IA, à côté d'un interrupteur désactivé et d'un cadenas.](/20261126-rustytm-agents-ia/04-observer-d-abord.png)

Le serveur MCP est désactivé par défaut dans l’interface. En mode HTTP, il écoute uniquement sur la machine locale et demande un jeton d’accès. Les actions comme arrêter un processus ou redémarrer un service demandent d’activer un réglage séparé.

Je conseille de laisser ces actions désactivées pour commencer. Si on les active, elles s’exécutent avec les droits de l’utilisateur et RustyTM ne présente pas au préalable la confirmation de son interface habituelle. La lecture seule limite ce que l’agent peut faire **via RustyTM**. Elle ne retire pas les permissions que le client possède déjà par ailleurs. Et si ce client envoie les résultats à un modèle distant, le fait que le serveur écoute en local ne suffit pas à garder les données sur la machine.

## Essayer RustyTM sur Linux

Si Cargo est installé, RustyTM s’installe depuis crates.io.

```bash
cargo install rustytm --locked
rustytm
```

Dans **Settings**, active le serveur MCP sans activer les actions. RustyTM affiche l’adresse et permet de copier la commande de configuration pour Claude Code. Le README documente aussi le mode `stdio` pour les clients qui lancent RustyTM eux-mêmes.

Pour un premier essai, je partirais de cette demande :

> Utilise RustyTM pour me dire ce qui occupe le CPU, la mémoire et le GPU en ce moment. Donne-moi les mesures qui appuient ta réponse, signale ce que tu ne peux pas déterminer et ne modifie rien.

[**Voir RustyTM sur GitHub**](https://github.com/hansipie/RustyTM). Si tu essaies le mode MCP, raconte-moi quel problème tu lui as fait examiner et si les mesures ont changé ton diagnostic. Et si le projet te sert, une étoile sur GitHub aide à le faire connaître.

[^1]: Dépôt GitHub de RustyTM, présentation et installation. https://github.com/hansipie/RustyTM

[^2]: Notes de version de RustyTM 1.7.0. https://github.com/hansipie/RustyTM/releases/tag/v1.7.0

[^3]: Changelog de RustyTM. https://raw.githubusercontent.com/hansipie/RustyTM/main/CHANGELOG.md

[^4]: Documentation officielle de MCP. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro
