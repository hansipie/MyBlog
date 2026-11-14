+++
title = "Zelda Ocarina of Time sur PC, le même choc depuis 1999"
date = "2026-11-14T22:39:00+01:00"
draft = false
description = "Mon souvenir du choc UltraHLE en 1999 et de Zelda Ocarina of Time sur PC, jusqu'aux recompilations natives du remake Switch 2."
tags = [
  "Zelda",
  "Nintendo",
  "Émulation",
  "Recompilation",
  "Rétrogaming"
]
categories = [ "Tech" ]
preview = "/20261114-zelda-ocarina-of-time-pc/04-ocarina-of-time-remake-illustration.webp"
+++

![L'ocarina du temps bleu posé sur une tapisserie, entouré des trois pierres ancestrales, dans une illustration officielle du remake.](/20261114-zelda-ocarina-of-time-pc/04-ocarina-of-time-remake-illustration.webp)

*L'ocarina et les pierres ancestrales, dans une illustration officielle du remake. Crédit : Nintendo.[^remake]*

En 1999, un petit logiciel avait cassé le game. Son nom était UltraHLE et il permettait de jouer à Zelda Ocarina of Time sur PC.

Ce qui m'avait marqué allait au-delà de l'exploit technique. Le jeu pouvait aussi paraître plus beau que sur la machine pour laquelle il avait été conçu. Une image plus fine, un rendu plus net et cette impression assez insolente de voir le PC dépasser la console sur son propre terrain.

Aujourd'hui, en découvrant les recompilations PC du remake d'Ocarina of Time, j'ai un sentiment de déjà-vu. Le même Zelda. Une nouvelle console Nintendo. Et des développeurs qui trouvent encore le moyen de l'emmener ailleurs.

## 1999, le choc UltraHLE

Petite remise à l'heure avant de replonger dans mes souvenirs. Ocarina of Time est sorti en Europe le 11 décembre 1998. C'est UltraHLE qui arrive le 28 janvier 1999. Le jeu était donc encore tout récent lorsque cet émulateur a débarqué.[^sortie][^ultrahle]

Pour moi, c'est cette proximité qui rendait la démonstration aussi frappante. On ne parlait pas d'une vieille console devenue facile à reproduire avec les années. La Nintendo 64 était toujours dans la course et son Zelda venait à peine de sortir.

UltraHLE était l'œuvre de deux développeurs connus sous les pseudonymes Epsilon et RealityMan. Leur documentation annonçait notamment Ocarina of Time et Super Mario 64 fonctionnant sur des PC équipés d'un Pentium II et d'une carte 3dfx utilisant Glide.[^ultrahle]

Derrière les trois lettres HLE, il y avait « High Level Emulation ». La documentation des développeurs annonçait Zelda tournant sur un Pentium II à 300 MHz. Relire cette configuration aujourd'hui fait sourire. À l'époque, voir ce jeu fonctionner sur un PC avait quelque chose d'énorme.[^ultrahle]

L'important, dans mon souvenir, était surtout le résultat. Zelda tournait sur un PC. Un jeu auquel on pouvait réellement jouer, pas simplement un écran titre affiché pour la photo. Et dans mon souvenir, on pouvait même aller jusqu'au bout de l'aventure.

![Fenêtre Windows d'UltraHLE 1.0.0 listant des jeux Nintendo 64, dont Super Mario 64 marqué jouable avec cheats.](/20261114-zelda-ocarina-of-time-pc/02-ultrahle-interface.png)

*L'interface d'UltraHLE 1.0.0. Crédit : Epsilon et RealityMan ; image reproduite par Clásicos Básicos.[^image-ultrahle]*

## Le comble, c'était l'image

La surprise avait quelque chose de provocateur pour les possesseurs de N64. Leur console faisait tourner Zelda, évidemment. Mais le PC pouvait en donner une image plus précise.

Je me souviens surtout du contraste avec ce voile visuel qui accompagnait tant de jeux Nintendo 64. Sur PC, Zelda me paraissait débarrassé d'une partie de cette douceur permanente.

Avec le recul, « plus beau » reste une appréciation personnelle. Une image plus nette peut aussi révéler davantage les limites des textures et des modèles. Pour moi, à l'époque, le gain était évident.

![La plaine d'Hyrule dans Ocarina of Time sur Nintendo 64, avec le château d'Hyrule et la Montagne de la Mort à l'horizon.](/20261114-zelda-ocarina-of-time-pc/01-ocarina-of-time-original-plaine-hyrule.png)

*La plaine d'Hyrule dans le jeu original. Cette image n'est pas une capture d'UltraHLE. Crédit : Nintendo ; capture Dany36 / Zelda Wiki.[^image-original]*

### D'où venait ce flou sur Nintendo 64 ?

La réponse mérite mieux que « Nintendo floutait pour gagner des performances ».

Pour éviter une image trop pixelisée et des contours en escalier, la Nintendo 64 adoucissait l'affichage. Le revers de la médaille, avec les images peu détaillées de l'époque, était cette impression de flou permanent. Ces traitements servaient à rendre l'image plus agréable, pas simplement à faire tourner le jeu plus vite.[^n64]

Il faut aussi distinguer ce flou du brouillard qui masque les décors lointains. Une image plus nette ne signifie pas automatiquement que le jeu affiche des objets plus éloignés. Je préfère donc ne pas attribuer à UltraHLE une augmentation de la distance de vue que les sources consultées ne permettent pas de confirmer.

## Aujourd'hui, rebelote

Le remake d'Ocarina of Time est sorti sur Nintendo Switch 2 le 5 novembre 2026. Et en suivant son actualité sur PC, je retrouve cette vieille impression de voir une frontière matérielle céder.[^remake]

![Link cabré sur Epona face à la Montagne de la Mort, dans un visuel officiel du remake d'Ocarina of Time sur Switch 2.](/20261114-zelda-ocarina-of-time-pc/03-ocarina-of-time-remake-hyrule.jpg)

*Link et Epona dans un visuel officiel du remake sur Switch 2, pas une capture de la version PC. Crédit : Nintendo.[^remake]*

Il y a cependant une différence importante avec 1999. Les projets dont il est question ici proposent une recompilation statique. Leur objectif est de transformer le code du jeu en un programme compilé pour le PC, plutôt que de le faire fonctionner dans un émulateur généraliste de la console.[^recomp]

Le principe paraît presque trop simple lorsqu'on le résume. On fournit une copie compatible du jeu, le projet traduit son code puis construit un programme pour Windows ou Linux. En coulisses, il faut aussi réimplémenter les services de la console et adapter le rendu graphique, notamment vers Vulkan. Le travail dépasse largement une simple conversion de fichier.[^recomp]

Longshot, développé par Team MagicBean à partir de Hookshot, présente précisément cette approche. Son site annonce aussi des options d'affichage et de contrôle pensées pour le PC. Ce sont les possibilités revendiquées par le projet, pas les résultats d'un test que j'aurais réalisé sur ma machine.[^longshot]

![Logo de Longshot représentant un grappin.](/20261114-zelda-ocarina-of-time-pc/05-longshot-logo.png)

*Le grappin de Longshot. Crédit : Longshot / Team MagicBean.[^longshot]*

Autre distinction utile, Ship of Harkinian concerne le jeu original et s'appuie sur un travail de décompilation. Les recompilations du remake Switch 2 suivent une autre branche de cette histoire. Tout cela permet de retrouver Zelda sur PC, mais les jeux de départ et les méthodes ne sont pas interchangeables.[^ship]

## Nintendo ferme des portes, les développeurs en ouvrent d'autres

Le bras de fer avec Nintendo dépasse évidemment Zelda. La plainte déposée contre les développeurs de Yuzu en février 2024 rappelle que cette opposition peut prendre une forme judiciaire très concrète.[^yuzu]

Pour autant, je veux éviter de transformer chaque dépôt disparu en victoire annoncée de Nintendo.

Dans Youtube des vidéos racontent la disparition de Hookshot de GitHub et les réactions de ses développeurs. Elles rapportent une suspension de compte et évoquent l'absence d'avis public de retrait au moment des faits. Elles ne permettent pas d'affirmer que Nintendo a provoqué cette disparition.[^videos]

Ce qu'on peut constater directement, en revanche, c'est que Longshot possède son propre site et que Team MagicBean revendique la poursuite du travail engagé avec Hookshot.[^longshot]

Cette continuité me frappe autant que la prouesse technique. Un nom peut disparaître, une équipe peut se réorganiser et une autre branche peut reprendre le travail. Cela ne rend pas les projets invulnérables. Cela montre à quel point il est difficile de faire disparaître une idée une fois qu'elle a trouvé ses développeurs.

## Le même Zelda, la même fascination

Ce que je retrouve aujourd'hui, c'est mon étonnement de 1999.

UltraHLE m'avait montré qu'un jeu pouvait sortir du cadre de sa console et y gagner quelque chose à mes yeux. Les recompilations actuelles prolongent cette idée avec une autre méthode et une autre génération de matériel.

Je reste attaché à Ocarina of Time pour le jeu lui-même. Mais une partie de mon histoire avec Zelda s'est aussi construite là, dans cette rencontre entre un univers que j'aimais et des développeurs capables de faire ce qui semblait hors de portée.

En 1999, UltraHLE avait cassé le game.

Aujourd'hui, en regardant ce qui se passe autour du remake, difficile de ne pas sourire.

## Sources et vérifications


[^sortie]: Puissance-Zelda, fiche de présentation d'Ocarina of Time, sortie européenne le 11 décembre 1998. https://www.puissance-zelda.com/5-Ocarina_of_Time/resume

[^image-ultrahle]: Clásicos Básicos, galerie de captures d'UltraHLE. La date de réalisation de la capture n'est pas établie. https://www.clasicosbasicos.org/en/software/ultrahle

[^image-original]: Zelda Wiki, fichier « OoT Hyrule Field.png », capture attribuée à Dany36. Cette image illustre le jeu original sans constituer un comparatif du rendu N64 et PC. https://zeldawiki.wiki/wiki/File:OoT_Hyrule_Field.png

[^ultrahle]: Archaic Ruins, archive UltraHLE datée du 28 janvier 1999 et extraits de la documentation d'Epsilon et RealityMan. La liste de compatibilité archivée mentionne Zelda en version américaine avec recours à des cheats. Elle ne démontre pas à elle seule qu'une partie pouvait être terminée sans blocage. https://lngn.net/archaic-ruins/emulator/n64/ultrahle.htm

[^n64]: Nintendo 64 Programming Manual, chapitres sur le filtrage des textures et l'anticrénelage, notamment la précision sur l'interpolation triangulaire. https://ultra64.ca/files/documentation/nintendo/Nintendo_64_Programming_Manual_NU6-06-0030-001G_HQ.pdf ; documentation technique n64docs, section Video Interface et réglages d'anticrénelage et d'interpolation. https://n64.readthedocs.io/

[^remake]: Nintendo, fiche officielle d'Ocarina of Time sur Nintendo Switch 2, date du 5 novembre 2026. https://www.nintendo.com/en-gb/Games/Nintendo-Switch-2-games/The-Legend-of-Zelda-Ocarina-of-Time-3115664.html

[^recomp]: Longshot, documentation officielle, sections « Native PC program » et « How it works », traduction du code vers C, compilation pour le PC, réimplémentation des services de la console et adaptation graphique vers Vulkan. https://longshot.magicbean.dev/

[^longshot]: Site officiel de Longshot et présentation par Team MagicBean. Le projet se décrit comme un fork de Hookshot et indique compiler localement à partir de la copie du joueur, sans fournir le jeu ni ses clés. https://longshot.magicbean.dev/ ; https://longshot.magicbean.dev/about/

[^ship]: HarbourMasters, dépôt officiel Shipwright, section « Project Overview », dépendance au projet de décompilation OOT et extraction des ressources d'une ROM compatible. https://github.com/HarbourMasters/Shipwright

[^yuzu]: Nintendo of America Inc. v. Tropic Haze LLC, plainte déposée le 26 février 2024. Les allégations d'une plainte sont celles de la partie demanderesse, pas une conclusion générale sur la légalité de tous les émulateurs. https://torrentfreak.com/images/1-24-cv-00082-JJM-LDA-Nintendo-of-American-v-Tropic-Haze-LLC-complaint-240228.pdf

[^videos]: Sources vidéo du carnet OOT, « Hookshot, the Ocarina of Time PC port, disappeared from GitHub this morning » et « The Zelda Switch 2 PC recomp Hookshot is officially gone ». Transcriptions consultées dans NotebookLM. Leurs récits de suspension ne prouvent pas une intervention de Nintendo. https://www.youtube.com/watch?v=CRs71yF44ck ; https://www.youtube.com/watch?v=mewpA6yZh0E
