# Description technique

## Installation
* Téléchargez la dernière version du projet ou clonez le sur votre machine avec la commande git clone https://github.com/djtrueway/OC8.git .
* Une fois les fichiers installés dans un repertoire, allez dans ce repertoire et lancer la commande npm install pour y installer les dépendances.
* Lancez le fichier index.html qui se trouve à la racine du projet.

## Vue d'ensemble
L'arborescence suivant (non complète) présente les dossiers et fichiers importants du projet.

OC-8-To-do-List-Javascript
``
``|``
``│`` index.html
``│``
``├─── js``
``│       app.js``
``│       controller.js``
``│       helpers.js``
│       model.js
│       store.js
│       template.js
│       view.js
│
├─── node_modules
│
└─── test
        ControllerSpec.js
        SpecRunner.html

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

