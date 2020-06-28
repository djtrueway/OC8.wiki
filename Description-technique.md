# Description technique

## Installation
* Téléchargez la dernière version du projet ou clonez le sur votre machine avec la commande git clone https://github.com/djtrueway/OC8.git .
* Une fois les fichiers installés dans un repertoire, allez dans ce repertoire et lancer la commande npm install pour y installer les dépendances.
* Lancez le fichier index.html qui se trouve à la racine du projet.

## Vue d'ensemble

Le dossier js contient le cœur même de l'application. Ce sont ces fichiers qui permettent de gérer entièrement la todo-list dans le fichier index.html .

Le dossier node_modules contient le framework de test unitaire Jasmine et contiendra, suite à la commande npm install les fichiers nécessaires au bon affichage de l'application dans le navigateur.

Le dossier test contient les fameux tests unitaires qui utilise Jasmine.


## Fonctionnement technique de l'application
Nous allons détailler les fichiers du dossier js car c'est là que la magie opère.

## helpers.js
Ce n'est pas le fichier le plus important, mais il est primordiale d'aller le lire avant les autres si on souhaite comprendre pleinement certains bouts de code dans les autres fichiers. Au lieu de charger une dépendance très lourde comme jQuery afin d'effectuer quelques opérations très légères, nous avons créé des helpers.

* qs : Nommé ainsi pour querySelector, récupère le premier élément html d'après un sélecteur à l'intérieur d'un autre élement (scope).
* qsa : Nommé ainsi pour query SelectorAll, récupères tous les éléments html d'après un sélecteur à l'intérieur d'un autre élement (scope).
* $on : Attache un addEventListener à un élément existant.
* $delegate : Attache un gestionnaire d'évènements à un élément existant ou qui sera créé par la suite.
* $parent : Permet de récupérer le parent d'un élément html.
* forEach : Simplifie la gestion d'un forEach sur des éléments HTML.

## app.js
C'est ici que l'application s'initialisera, avec sa base de données, son controller, etc... C'est également dans ce fichier qu'est géré la mise à jour de la view au chargement de la page ou à chaque changement d'url (grâce à la fonction $on qui a été définit dans le fichier helpers.js)

* Todo : met en place la todo-list "todos-vaillajs" qui sera stockée dans le LocalStorage du navigateur. Elle crée une instance du model qui permettra d'intéragir avec les données (créer, lire, mettre à jour, efface). Le template html de base d'un todo est définit ici, et la view par défaut est attachée à ce template. (dans ce projet, la viewne contient pas de HTML, tout est dans le template.js) Le controller fait alors le lien entre le model et la view.
* setView : gère le chargement de la view en fonction de l'url actuelle. Cette fonction est appelée au chargement de la page, mais également lorsque le hashtag de l'url change.


## store.js
Ce fichier va créer une nouvel objet qui sera la base de données et qui sera stockée dans le LocalStorage du navigateur. Nous allons décrire la fonction Store et ses méthodes. À noter que ces méthodes ne sont appelées que dans le fichier model.js.

* Store : Créé une nouvelle base de données dans le LocalStorage du navigateur, si elle n'existe pas déjà.
* Store.prototype.find : Permet de trouver un item dans la base à partir d'une requête.
* Store.prototype.findAll : Récupère tous les items de la base.
* Store.prototype.save : Enregistre un nouvel item, ou met à jour un item déjà existant.
* Store.prototype.remove : Retirer un item de la base.
* Store.prototype.drop : Efface toute la base.

## model.js
Ce fichier va initialiser le model et s'occupera de récupérer et de gérer les informations dans la base. Nous allons décrire la fonction Model et ses méthodes. À noter que ces méthodes ne sont appelées que dans le fichier model.js, ainsi que dans le fichier controller.js qui va se charger de faire le lien entre la gestion des données et l'affichage des données.

* Model : Créé une nouvelle instance de model.
* Model.prototype.create : Créé un nouveau model de todo.
* Model.prototype.read : Recupère un ou plusieurs models de stockage existant.
* Model.prototype.update : Met à jour un model.
* Model.prototype.remove : Supprime un model du stockage.
* Model.prototype.removeAll : Supprime tous les models du stockage.
* Model.prototype.getCount : Compte le nombre de todos.