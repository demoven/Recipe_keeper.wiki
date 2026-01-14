# Welcome to the Recipe Keeper Project Wiki

## [App trailer on YouTube](https://youtu.be/PbkhyFYV0IQ)

## Group Members
* Théo FERNANDO
* Flavien BARON
* Sarah DEPARIS

## Project Goals

The project aims to design an Android mobile application dedicated to saving and managing cooking recipes.
The application seeks to offer a simple and modern solution enabling users to create, save, organize, and consult their own recipes at any time, directly from their smartphone.

The concept stems from the observation that many people still keep their recipes in the form of paper notes, photos, or scattered messages. This application centralizes this information in a unique and personalized space, ensuring quick access and secure backup thanks to the integration of a cloud service (Firebase).

The application caters to both cooking enthusiasts and users simply wishing to keep track of their favorite dishes, while allowing them to enrich them over time with their own variations, tips, or additional ingredients.

## Key Features

* **User Authentication:** Each user can create an account and log in securely via Firebase Authentication.

* **Recipe Saving:** Ability to add new recipes with a title, description, ingredient list, instructions, and optionally an image illustrating the dish.

* **Cloud Storage (Firebase Firestore):** All recipes are saved in an online database, ensuring data persistence even after reinstalling the app or switching devices.

* **Viewing:** The user can view their saved recipes.

* **Cooking Mode:** Step-by-step recipe playback with manual navigation or voice commands.

* **Timers:** Addition of preset timers for specific steps.

* **Editing and Deletion:** Each recipe can be easily modified or deleted from the interface.

* **Modern Interface with Jetpack Compose:** The application is developed using modern Android technologies (Jetpack Compose, Material Design) to offer a smooth and pleasant user experience.

* **Automatic Login:** Each time the application is opened, the user is automatically redirected based on their login status (logged in / not logged in).