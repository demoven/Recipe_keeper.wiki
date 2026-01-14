# Alpha Version

The goal of the alpha version is to present an initial version of the application featuring basic functionalities such as navigation.

The alpha version presentation is scheduled for **Tuesday, November 4, 2025**.

## Implemented Features

* Navigation between the application's main screens.
* User authentication using Firebase Authentication.
* User connection state verification for correct redirection to the corresponding screen (login or home).
* Application logo update.
* Application theme update.
* Home page (UI only) - Navigation within recipe folders.
* Recipe creation page (UI only) - Title and description fields; Ingredients and steps sections with dynamically addable fields.
* Account settings page (UI only).

## Design Changes

Currently, only one design change has been made regarding recipe creation. Initially, for ingredients, we wanted to separate quantities, units, and names to facilitate data recording. Ultimately, this option proved to be not user-friendly when filling out the text fields.

## Remaining Features

* Database creation (Firestore or Realtime Database).
* Recipe creation page:
    * Add timers for steps.
    * Add drag-and-drop capability to reorder ingredients or steps.
    * Add titles to ingredient and step sections.
    * Data saving to the database and addition of a save button.
* Home page - Retrieve and display user folders and recipes, and add settings to modify folders.
* Add a folder.
* Create a recipe viewing screen with settings buttons to modify a recipe.
* Create screens for the recipe cooking mode.
* Microphone integration for voice commands.
* Camera integration for recipe and folder images.
* Login page - Forgot password.
* Account settings page (functional implementation).