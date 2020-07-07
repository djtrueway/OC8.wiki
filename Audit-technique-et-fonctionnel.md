# Audit technique et fonctionnel

## Comparaison de notre application avant et après les modifications
Le rapport suivant a été fait après la corrections des différents bugs rencontrés lors de la reprise du projet. Il ne s'agit donc pas d'une comparaison entre le moment où le projet a été repris et la dernière mise à jour, mais plutôt une comparaison avant et après les différentes optimisations du code javascript.

Les modifications des scripts ne sont pas assez importantes pour noter un énorme changement, l'application étant de base déjà bien optimisée. Le site reste à un peu plus de 43.9Ko et a 14 requêtes.

On peut néanmoins noter que les petites améliorations des scripts ont été bénéfiques.

![dashboard chargement](https://github.com/djtrueway/OC8/blob/master/img/file%20load.png)

* base.css size 2.1 kb  durée 17ms
* index.css size 6.1 kb durée 60ms
* base.js size 6.9 kb durée 99ms
* helpers.js size 1.9 kb durée 100ms
* store.js  size 4.4 kb durée 98ms
* models.js size 3.5 kb durée 58ms
* template.js size 3.1 kb durée 97ms
* view.js size 6.0 kb durée 134ms
* controller.js size 7.5 durée kb 136ms
* app.js size 941b durée 135 ms
* learn.json size 429b durée 10ms
* favicon.ico size 430b durée 7ms

# Optimisation

![optimiser](https://github.com/djtrueway/OC8/blob/master/img/optimisation.png)

* all.css size 8.8kb duree 19ms
* all.js  size 14.2kb duree 19ms
* learn size 329b duree 41ms
* favicon size 430b size 28ms


