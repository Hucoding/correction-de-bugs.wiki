À la reprise de ce projet, un certain nombre de bugs était présents sur l'application. Pour cela, plusieurs correctifs ont été appliqué au projet. 

## 1. Controller.js : Faute de frappe.

erreur de frappe concernant à la ligne 95 du [fichier "controller.js".](https://github.com/Hucoding/correction-de-bugs/blob/master/js/controller.js)

`Controller.prototype.adddItem = function (title) {` ===> `Controller.prototype.addItem = function (title) {`

## 2. Store.js : Conflit possible entre 2 IDs identique.

En effet, nous remarquons que le code qui gère les ids des items ne fait aucunes vérifications et se contente uniquement de générer des ids aléatoires. (lignes 84 à 89). Pour régler ce problème nous vérifions dans le tableau "todos" si l'id est existant, si c'est le cas alors, nous passons la variable "idIsUsed" à "true". Et tant que cette variable est vrai, nous générons un nouvel id différent.

Code complet de la solution (lignes 106 à 142) du [fichier "store.js"](https://github.com/Hucoding/correction-de-bugs/blob/master/js/store.js)

## 3. base.js : Message dans la console.

Un message dans la console a notamment attiré mon attention : 

`Miss the info bar ? Run TodoMVC from a server to avoid a cross-origin error.`

![methode getFile()](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/method_getFile().png)

![ligne 248](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/base_js_248.png)

Après vérifications et recherche, j'ai constaté que le fichier appelé ligne 248 du fichier base.js du dossier => `node_modules/todomvc-common` est inexistant. J'ai donc décidé de commenter cette ligne.

(Ce bug n'est pas un bug majeur en soi il sera corriger dans les futures versions de jasmine)

## 4. index.html : Flèche gauche du champ de saisie non fonctionnel.

Un id est manquant sur la flèche `id="toggle-all"` au niveau du fichier [index.html](https://github.com/Hucoding/correction-de-bugs/blob/master/index.html) à la ligne : 18
