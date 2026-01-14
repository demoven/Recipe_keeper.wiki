# Bienvenue sur le wiki du projet Recipe Keeper

## [App trailer on YouTube](https://youtu.be/PbkhyFYV0IQ)
## Membres du groupe 
* Théo FERNANDO
* Flavien BARON
* Sarah DEPARIS

## Objectifs du projet

Le projet a pour objectif de concevoir une application mobile Android dédiée à la sauvegarde et à la gestion de recettes de cuisine.
L’application vise à offrir une solution simple et moderne permettant aux utilisateurs de créer, enregistrer, organiser et consulter leurs propres recettes à tout moment, depuis leur smartphone.

L’idée part du constat que de nombreuses personnes conservent encore leurs recettes sous forme de notes papier, de photos ou de messages dispersés. Cette application centralise ces informations dans un espace unique et personnalisé, garantissant un accès rapide et une sauvegarde sécurisée grâce à l’intégration d’un service cloud (Firebase).

L’application s’adresse aussi bien aux passionnés de cuisine qu’aux utilisateurs souhaitant simplement garder une trace de leurs plats préférés, tout en leur permettant de les enrichir au fil du temps avec leurs propres variantes, astuces ou ingrédients supplémentaires.

## Fonctionnalités clés

* Authentification utilisateur : chaque utilisateur peut créer un compte et se connecter de manière sécurisée via Firebase Authentication.

* Sauvegarde des recettes : possibilité d’ajouter de nouvelles recettes avec un titre, une description, une liste d’ingrédients, des instructions et éventuellement une image illustrant le plat.

* Stockage cloud (Firebase Firestore) : toutes les recettes sont sauvegardées dans une base de données en ligne, garantissant la persistance des données même après la réinstallation de l’application ou le changement d’appareil.

* Consultation : l’utilisateur peut visualiser ses recettes enregistrées.

* Mode lecture d'une recette avec déroulement étape par étape avec une navigation manuelle ou par des commandes vocales.

* Ajout de minuteur préétabli par étape

* Modification et suppression : chaque recette peut être modifiée ou supprimée facilement depuis l’interface.

* Interface moderne avec Jetpack Compose : l’application est développée avec les technologies modernes d’Android (Jetpack Compose, Material Design) pour offrir une expérience fluide et agréable.

* Connexion automatique : à chaque ouverture de l’application, l’utilisateur est redirigé automatiquement selon son état de connexion (connecté / non connecté).