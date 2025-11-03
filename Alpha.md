La version alpha de l'application a pour but de présenter une première version de l'application comportant des fonctionnalités de base comme la navigation.

La présentation de la version alpha est programmée au **mardi 4 novembre 2025**.

## Fonctionnalités implémentées 

* Navigation au sein des principaux screens de l'application
* Authentification des utilisateurs grâce à Firebase Authentication
* Vérification de l'état de connexion d'un utilisateur pour une redirection correcte vers le screen correspondant (login ou accueil)
* Changement du logo de l'application
* Changement du thème de l'application
* Page d'accueil (UI seulement) - Navigation dans les dossiers recettes)
* Page de création de recette (UI seulement) - Champs titre, description; Sections ingrédients et étapes avec des champs qui peuvent être ajoutés dynamiquement
* Page de paramètres de compte (UI seulement)

## Changements de conception

Pour le moment, un seul changement de conception a été réalisé au niveau de la création d'une recette. Au départ, pour les ingrédients, nous voulions séparer les quantités, les unités et le nom pour faciliter l'enregistrement des données. Finalement, cette option n'était pas simple d'utilisation pour les utilisateurs lors du remplissage des textfields.
## Fonctionnalités restantes

* Création d'une base de données (Firestore ou real-time database)
* Page de création de recette : Ajouter les chronomètres pour les étapes; Ajouter la possibilité de faire du drag and drop pour déplacer l'ordre des ingrédients ou étapes; Ajouter des titres dans les sections des ingrédients et étapes; Enregistrement des données dans la base et ajouter un bouton de sauvegarde
* Page d'accueil - Récupérer et afficher les dossiers et recettes de l'utilisateur et ajouter des paramètres pour modifier les dossiers
* Ajouter un dossier
* Créer un screen de lecture d'une recette avec des boutons de paramètres pour modifier une recette
* Créer les screens pour le mode de lecture d'une recette
* Intégration du micro pour les commandes vocales
* AJouter l'intégration de l'appareil photo pour les images de recette et de dossier
* Page de connexion - Mot de passe oublié
* Page de paramètres de compte