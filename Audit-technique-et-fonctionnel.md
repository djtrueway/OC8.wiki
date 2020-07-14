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

#Comparaison de notre application avec celle d'un concurrent

Nous allons comparer notre application avec la solution proposée par le site [todolistme](http://todolistme.net/).

Les données techniques ont été relevées à partir de l'outil DevTools de Chrome, ainsi que des sites [GTMetrix](https://gtmetrix.com/) et [dareboost](https://www.dareboost.com/). Nous allons d'abord voir des graphiques présentant quelques un de ces résultats puis nous entrerons dans le détail.


### Données de benchmark

![](https://github.com/djtrueway/OC8/blob/master/img/legende.png)

Poids des fichiers par type :

![poids des fichiers](https://github.com/djtrueway/OC8/blob/master/img/poids%20des%20fichiers.png)

Temps de chargement :

![](https://github.com/djtrueway/OC8/blob/master/img/temps%20de%20chargement.png)

Représentation visuelle du chargement :

![](https://github.com/djtrueway/OC8/blob/master/img/comparaison%20en%20image.png)


Nombre de requêtes par type :
![](https://github.com/djtrueway/OC8/blob/master/img/nombre%20de%20requetes.png)

Résumé du compte rendu de Dareboost :

![](https://github.com/djtrueway/OC8/blob/master/img/trueway.png)

![](https://github.com/djtrueway/OC8/blob/master/img/todo.png)


Dans le tableau suivant, nous allons cibler un point technique en particulier, faire un état des lieux du site concurrent, faire la même chose sur notre application, puis faire des préconisations pour les éventuelles évolutions de notre application.

## Détails techniques et fonctionnels

### Technique

<table>
    <tr>
        <td>Point technique</td>
        <td>TodoListMe</td>
        <td>Notre application</td>
        <td>Préconisations</td>
    </tr>
    <tr>
      <td>Poids et temps de chargement</td>
      <td> Poids : 1.7 Mo <br>
           Chargement :3.68 s
      </td>
      <td>Poids : 14 ko <br>
           Chargement :598 ms
      </td>
     <td>Dans un contexte actuel où plus de la moitié du trafic se fait sur mobile, TodoListMe est beaucoup trop lourd. Il est impératif pour notre application de garder un œil sur ces élements et de rester sous la barre des 2 secondes de chargement. Évitons autant que possible le recours à des frameworks javascript ou css. L'application est assez légère en fonctionnalités pour s'en passer actuellement.</td>
    </tr>

   <tr>
      <td>Nombre de requêtes</td>
      <td> 83
      </td>
      <td>5 
      </td>
     <td>Il est important d'avoir le moins de requêtes possible vers des fichiers. TodoListMe appelle beaucoup trop de fichiers javascript et d'images ! Pour notre application, nous devrions concaténer les fichiers javascript puis les minifier. Nous devrions faire la même chose pour les fichiers CSS.
Pour les images, si nous en utilisons très peu nous pouvons rester sur du format en base64. Mais si nous en ajoutons, nous devrons créer des sprites CSS afin réduire drastiquement les requêtes. Il sera aussi impératif de vérifier le format des images ainsi que leur compression.</td>
    </tr>

<tr>
      <td>Scripts externes</td>
      <td> jQuery, jQuery UI, Twitter, Facebook, Google Plus, Google Analytics, publicités...
      </td>
      <td> Aucun
      </td>
     <td>Tous ces scripts ont deux inconvénients : ils peuvent être lourds et ils peuvent également retarder l'affichage d'éléments sur le site si l'application externe ne répond pas suffisamment vite. Il est possible d'utiliser des alternatives sans script pour certaines fonctionnalités, comme le partage sur les réseaux sociaux par exemple. Si nous devions ajouter des scripts externes, nous devrions toujours faire en sorte de les charger de manière asynchrone afin qu'ils ne bloquent pas l'affichage des éléments du site.</td>
    </tr>

<tr>
      <td>Code Javascript</td>
      <td> - De nombreuses dépendances à des scripts et frameworks externes.
- Fichiers non concaténés.
- Fichiers minifiés, sauf jQuery UI.
      </td>
      <td>- Aucun script externe appelé.
- Fichiers  concaténés.
- Fichiers  minifiés.
- Structure du code en MVC.
      </td>
     <td>les fichiers javascript devraient être concaténés puis minifié. Nous pourrions également écrire un code plus proche des normes actuelles en réécrivant l'application entière en ES6 et en utilisant Babel afin de fournir un code fonctionnel pour la plupart des navigateurs utilisés</td>
    </tr>

<tr>
      <td>HTTPS</td>
      <td> Pas de HTTPS
      </td>
      <td> HTTPS
      </td>
     <td>Mettre en place un chiffrement SSL pour notre application afin de garantir la sécurité des données lors de la communication entre le visiteur et l'application.</td>
    </tr>




</table>

## Résumé

Notre application est extrêmement rapide, mais il est moins complet que TodoListMe mais nécessite quelques améliorations.

Si nous devions ajouter des fonctionnalités en priorité, cela serait l'ajout d'une fonction d'import / export de todos, car actuellement notre application est limitée à une utilisation très ponctuelle. Nous pourrions également penser à créer des listes de todos et la possibilité de réordonner les listes et les todos.

Rien que cela suffirait à rendre l'outil plus attractif pour une utilisation quotidienne.

