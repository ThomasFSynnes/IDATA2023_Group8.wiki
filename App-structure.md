# App structure
Here is the app's core structure, the folder structure, what the different classes is responsible for

#Folder structure.

# assets
Here is all the assets that are stored locally that the app uses.

## categories
Images used to represent a category 
* ## manufacture
Logo of the different manufactures
* ## products
Images used for placeholder data, later the app uses images from firebase cloud storage.

* ## translations
Translation files used for localization.

***

# lib

The main folder for the source code.
**main.dart** is the apps entry point. 
**firebase_options.dart** options enerated by firebase

* ## data
contains Lists of data and enum for category and maufactures.

**categories.dart**
**manufacturers.dart** 
Contains a list of categories, and categories as enum. 

## model
Data models of product, manufacture, manuals and category.
* **category.dart** 
* **manual.dart**
* **manufacture.dart**
* **product.dart**

* ## providers
Data provider class.

* ## screens
contains the larger front-end screen, manages wholes screens and screen structure and  screens built by widgets.

* ## utils
Helper classes to manage data and communicate with cloud services.

* ## widgets
Smaller components a screen uses. 

