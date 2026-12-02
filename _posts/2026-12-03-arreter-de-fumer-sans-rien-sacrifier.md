---
layout: post
title: "Arrêter de fumer, encore : l'appli que j'aurais voulu trouver"
date: 2026-12-03
author: Baptiste Macé
categories: [sobriété, santé, applications]
tags: [tabac, sevrage, Android, sobriété numérique, vie privée, hors ligne, Jetpack Compose, IA]
---

*Pourquoi j'ai écrit l'application que j'aurais voulu trouver pour arrêter de fumer : gratuite, sans pub et sans Internet*

J'ai commencé à fumer à 14 ans. J'ai fumé très longtemps, puis j'ai arrêté, et je suis resté cinq ans sans cigarette. Et récemment, j'ai repris.

Quand j'ai voulu arrêter à nouveau, j'ai cherché une application pour m'accompagner. Je voulais quelque chose de simple : savoir depuis combien de temps j'avais arrêté, voir l'argent économisé, suivre ce que mon corps récupère. Je n'ai trouvé que des applications pleines de publicités, de comptes à créer et de notifications. Alors j'ai construit celle que j'aurais voulu avoir : **Quit smoking**, une application Android gratuite que je partage aujourd'hui : [github.com/Baptiste-Mace/quit-smoking](https://github.com/Baptiste-Mace/quit-smoking).

## Une vraie drogue, déguisée en amie

Je suis asthmatique. Sur le papier, j'avais toutes les raisons de ne jamais allumer une cigarette. Et pourtant.

C'est que la cigarette ne se présente pas comme une drogue. Elle se présente comme une amie. Elle est sociable : on sort fumer ensemble, on se parle, on se retrouve. Elle est associée à la fête, à la détente, au café, à la fin du repas. On lui prête même le pouvoir de nous garder minces. Pour un fumeur, **il y a beaucoup plus de croyances positives que négatives** autour de la cigarette, et c'est précisément ce qui rend l'arrêt si difficile.

Pourtant, c'est une vraie drogue. En écrivant ces lignes, je pense à fumer. Mes épaules se tendent, dans l'espoir d'être délivrées de ce besoin qui semble irrépressible. Mais ce n'est que du manque. Rien d'autre. La cigarette ne ferait que calmer la tension qu'elle a elle-même créée.

Et ce matin, je me suis réveillé bien. Une bonne respiration, pas de toux. J'ai retrouvé le goût. Mes mains et mon visage ne sentent plus le tabac. Et je n'ai plus cette petite honte du fumeur qui s'excuse de sortir, qui cache son odeur, qui se sent jugé.

On nous a appris à penser l'arrêt du tabac comme une perte. On « renonce », on « se prive », on « tient bon ». Et si c'était exactement l'inverse ? Si, en arrêtant, on ne perdait rien et on récupérait tout ? C'est l'intuition qui traverse l'approche d'Allen Carr, et c'est celle qui a guidé l'écriture de l'application.

## Ce que la cigarette coûte vraiment

Le coût le plus visible, c'est l'argent. Un paquet par jour, c'est plusieurs milliers d'euros par an qui partent en fumée, littéralement. Mais ce chiffre masque le reste.

En France, le tabac reste la première cause de mortalité évitable, avec plus de 68 000 décès prématurés en 2023, soit 11 % de la mortalité totale [1]. Chaque cigarette fumée retirerait en moyenne une vingtaine de minutes d'espérance de vie, selon une étude de l'University College London publiée en 2024 [2].

Et il y a l'empreinte que l'on ne voit pas. L'OMS a fait les comptes dans son rapport *Tobacco: poisoning our planet* : chaque année, la filière du tabac, de la culture à la fabrication, c'est environ 600 millions d'arbres abattus, 22 milliards de tonnes d'eau consommées et 84 millions de tonnes de CO₂ émises [3]. **La cigarette n'est pas qu'une fumée qui s'évapore : ce sont des forêts, de l'eau et du carbone.** Rapporté à une seule cigarette, cela fait environ 14 g de CO₂e et 3,7 litres d'eau.

Arrêter, ce n'est donc pas seulement prendre soin de soi. C'est aussi, un peu, prendre soin d'un commun.

## Rien à sacrifier

La plupart des méthodes d'arrêt reposent sur la volonté. On serre les dents, on compte les jours, on attend que ça passe. L'approche d'Allen Carr prend le contre-pied : il n'y a rien à sacrifier, parce que la cigarette n'apporte rien. Le manque qu'on ressent n'est que le dernier sursaut du piège, pas la preuve qu'on perd quelque chose de précieux.

Je ne suis ni médecin ni tabacologue, et je ne prétends pas qu'une application remplace un accompagnement. Mais j'ai voulu que l'outil porte ce regard-là : **pas un compteur de privations, un compteur de ce que l'on regagne.**

Concrètement, l'application affiche :

- le temps écoulé depuis la dernière cigarette, à la minute près ;
- l'argent économisé, qui défile en direct, avec des paliers (100 €, 500 €, 1 000 €…) et ce qu'ils permettraient de s'offrir ;
- les cigarettes évitées et le temps de vie regagné ;
- le CO₂ évité et l'eau préservée ;
- une frise des bienfaits pour la santé, de 20 minutes à 15 ans, d'après l'OMS et Tabac Info Service [4].

À chaque ouverture, une phrase courte accompagne un exercice de respiration guidée : « Inspire… expire… ». Ces phrases, une soixantaine, sont des textes originaux inspirés de l'approche d'Allen Carr, sans aucune affiliation. Elles sont au présent, positives, tournées vers les sensations : l'air qui entre, le goût qui revient. On peut aussi en demander une à tout moment, quand l'envie se présente.

## Un compagnon qui grandit avec toi

Il y a enfin un petit animal. On le choisit au départ (chat, chien, panda, poisson, triton ou poule) et on lui donne un nom. Au premier jour, il est gris et enfumé. Puis, au fil de quinze stades, de 24 heures à 15 ans sans tabac, il reprend des couleurs, grandit et finit en créature légendaire : esprit de la forêt, dragon céleste ou phénix, selon l'animal.

L'idée est simple : rendre visible ce qui ne l'est pas. Nos poumons qui se réparent, on ne les voit pas. Un compagnon qui retrouve ses couleurs, si. Et le jour où l'on craque, un bouton « J'ai craqué » permet de repartir de zéro, sans culpabiliser. Rechuter fait partie du chemin pour beaucoup de personnes qui arrêtent, j'en sais quelque chose ; l'outil n'a pas à en rajouter.

## Une appli qui ne te veut rien

C'est peut-être le point qui me tient le plus à cœur. Une application qui aide à sortir d'une dépendance ne devrait pas en créer une autre.

Or une grande partie des applications « santé » vivent de notre attention et de nos données : publicités, notifications pour nous faire revenir, comptes obligatoires, traqueurs. Une addiction remplace l'autre, en plus discret.

Quit smoking fait le choix inverse :

- **aucune publicité, aucun compte, aucun pistage** ;
- **aucune permission**, pas même l'accès à Internet : l'application ne peut tout simplement rien envoyer ;
- **aucune notification** : c'est toi qui viens la voir, quand tu en as besoin ;
- toutes les données restent sur le téléphone.

C'est aussi une application légère, environ 6 Mo, qui fonctionne sur des téléphones anciens (Android 8 et plus). **La sobriété numérique, ce n'est pas faire moins bien : c'est arrêter de demander à l'utilisateur ce dont on n'a pas besoin.**

## Comment elle a été faite

Je veux être transparent sur la fabrication. Le code (Kotlin, Jetpack Compose) a été écrit avec l'aide d'un assistant de programmation basé sur l'IA, et les illustrations des compagnons et des bienfaits ont été générées par IA à partir de descriptions que j'ai rédigées et retravaillées stade par stade. Chaque calcul est couvert par des tests, chaque écran a été vérifié à la main, et les sources de chaque chiffre sont dans le code et dans l'application.

L'IA a été un accélérateur, utile mais pas fiable par elle-même : il a fallu relire, corriger et refuser beaucoup de propositions. C'est un usage que j'essaie de garder borné : un petit projet utile, dont on maîtrise le périmètre, plutôt qu'une fuite en avant.

Le code est disponible sur GitHub, sous licence PolyForm Noncommercial : chacun peut le lire, l'étudier, l'adapter et le partager, mais pas en faire un produit commercial. **L'application est gratuite, et elle a vocation à le rester.**

## L'essayer

L'application n'est pas sur le Play Store pour l'instant. Elle se télécharge directement depuis la page des versions du projet sur GitHub [5] : un fichier APK signé, dont l'empreinte SHA-256 est publiée à côté pour vérifier son intégrité.

Si tu l'essaies, ou si tu la proposes à quelqu'un qui cherche à arrêter, je serais heureux d'avoir des retours : ce qui aide, ce qui manque, ce qui sonne faux. Et si tu as besoin d'un accompagnement humain, **Tabac Info Service répond au 39 89**, gratuitement.

**Arrêter de fumer n'est pas renoncer à quelque chose. C'est arrêter de payer pour un manque.**

Et si les outils qui nous aident à aller mieux commençaient, eux aussi, par nous demander moins ?

## Sources

1. Santé publique France, « Tabac », dossier thématique, mis à jour le 15 octobre 2025 : https://www.santepubliquefrance.fr/tabac
2. Jackson S. E. et al., « What is the life expectancy cost of smoking a cigarette? », *Addiction*, University College London, décembre 2024.
3. Organisation mondiale de la Santé, *Tobacco: poisoning our planet*, rapport de la Journée mondiale sans tabac, 31 mai 2022.
4. Organisation mondiale de la Santé et Tabac Info Service, bénéfices de l'arrêt du tabac dans le temps : <https://www.tabac-info-service.fr>
5. Quit smoking, code source et téléchargements : <https://github.com/Baptiste-Mace/quit-smoking/releases>
