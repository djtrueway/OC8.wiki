# Bugs, optimisations et tests unitaires

Depuis la reprise du projet, quelques modifications ont été faites au code. Il a d'abord fallu corriger les bugs visibles, puis analyser le code pour essayer de trouver de potentiels bugs cachés, et enfin faire un dernier passage pour tenter d'optimiser ou de simplifier le code.

## Les bugs
* Correction du bug qui empêchait l'ajout d'un todo : Il y avait une erreur de syntaxe qui appelait la méthode adddItem au lieu de addItem.
* Correction du bug qui empêchait le 'Toggle All' au clic sur la flèche du champ de saisie : Il manquait un id à la checkbox située à gauche du champ de saisie principal, ce qui empêchait au bouton de fonctionner correctement.

![toggle](https://github.com/djtrueway/OC8/blob/master/img/toggle.png)

* Correction d'un bug (rare) où un todo créé pourrait avoir l'ID d'un autre todo déjà existant. : Lors de la création d'un nouvel ID pour un nouveau todo, il n'y avait aucune vérification faite pour savoir si cet ID existait déjà ou pas dans la base. Du coup, même si c'était quelque chose de rare, plusieurs todos pouvaient partager un même ID.

## Les optimisations
* Modification de la boucle 'for' dans la method 'show' de 'template()' : Petite modification pour utiliser une variable en moins et simplifier la compréhension du code.

![boucle for](https://github.com/djtrueway/OC8/blob/master/img/boucle%20for2.png)

* Suppression du 'console.log()' dans la method 'removeItem' de 'Controller()' : Suppresion d'un console.log().
* utilisation de plugins gulp pour optimiser les téléchargements de fichiers javascript et css afin de minimiser, concaténer et optimiser le code de production

## Les tests unitaire

*Ajout de nouveaux tests unitaires : De nombreux tests unitaires étaient présents, mais certains n'étaient que mentionnés sans avoir de réelle vérifications. J'ai donc complété les tests unitaires manquants (marqués par un commentaire // SPEC: COMPLETED, NEED REVIEW).