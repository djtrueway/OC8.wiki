# Bugs, optimisations et tests unitaires

Depuis la reprise du projet, quelques modifications ont été faites au code. Il a d'abord fallu corriger les bugs visibles, puis analyser le code pour essayer de trouver de potentiels bugs cachés, et enfin faire un dernier passage pour tenter d'optimiser ou de simplifier le code.

## Les bugs
* Correction du bug qui empêchait l'ajout d'un todo : Il y avait une erreur de syntaxe qui appelait la méthode adddItem au lieu de addItem.
* Correction du bug qui empêchait le 'Toggle All' au clic sur la flèche du champ de saisie : Il manquait un id à la checkbox située à gauche du champ de saisie principal, ce qui empêchait au bouton de fonctionner correctement.
* Correction d'un bug (rare) où un todo créé pourrait avoir l'ID d'un autre todo déjà existant. : Lors de la création d'un nouvel ID pour un nouveau todo, il n'y avait aucune vérification faite pour savoir si cet ID existait déjà ou pas dans la base. Du coup, même si c'était quelque chose de rare, plusieurs todos pouvaient partager un même ID.