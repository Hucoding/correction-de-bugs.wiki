## Architecture

L'application à été conçue avec l'architecture MVC (Modèle vue contrôleur). Son fonctionnement est simple, le contrôleur va demander au modèle les données, les analyser, puis prendre des décisions et renvoyer le texte à afficher à la vue.

Le modèle fait référence à l'accès aux données (dans notre cas c'est le localStorage), la vue correspond au squelette et au design de la page, et le contrôleur à la logique de l'application.

### Schéma 
![schéma mvc](https://miro.medium.com/max/4800/1*-y_ywZ-ar30yVOQz93lrSg.png)

_Source : developpez.com_

## Langage & Frameworks 

Le langage dominant utilisé dans ce projet est le célèbre [Javascript](https://developer.mozilla.org/fr/docs/Web/JavaScript). En terme de Framework nous utilisons [Jasmine](https://jasmine.github.io/) pour effectuer l'ensemble de nos test unitaires.

![Jasmine logo](https://media.onlinecoursebay.com/2019/03/05005054/1117068_6df2_4-750x405.jpg)

## Organisation des fichiers

- Js (Ce dossier représente le moteur de l'application)
   -  app.js
   -  controller.js
   -  helpers.js
   -  model.js
   -  store.js
   -  template.js
   -  view.js
- node_modules (Ce dossier contient l'ensemble des librairies et frameworks)
- test (Comme son nom l'indique c'est ici que se trouve l'ensemble des tests unitaires gérer par le framework jasmine)
   - ControllerSpec.js
   - SpecRunner.html
- index.html (Page d'acceuil, lu par le navigateur de l'utilisateur)

## Installation du projet

1) Deux solutions s'offre à vous :
      - Vous pouvez cloner le fichier directement via ce lien : [https://github.com/Hucoding/correction-de-bugs.git](https://github.com/Hucoding/correction-de-bugs.git)
        vous pouvez directement taper dans le terminal la commande suivante pour procéder au clonage du projet 
        `git clone https://github.com/Hucoding/correction-de-bugs.git`
      - Où directement télécharger le fichier zip [**ici**](https://github.com/Hucoding/correction-de-bugs/archive/refs/heads/master.zip)

2) Tapez la commande `npm install` pour installer l'ensemble des fichiers Jasmine.

3) cliquez sur `index.html` pour ouvrir le projet dans votre navigateur.


## Documentation des fichiers du dossier principal **Js**

### app.js

Ce fichier est le point de départ de l'application car c'est celui qui se charge en premier. 
Il à pour rôle d'initialiser l'application, mais aussi de gérer la mise à jours de la vue.

`function Todo(name) {...} //Initialisation de l'application`

Dans cette fonction `Todo()` vous remarquerez que chaque fonctions principal des différents fichiers du dossier Js sont appelés.

nous attribuons le nom par défaut de l'application via la variable todo : `var todo = new Todo('todos-vanillajs');`


`function setView(){...} //Gère le chargement de la vue`

Dans le cas présent on parle des vues et donc des onglets `All` `Active` et `Completed` de l'application

### controller.js

Ce fichier et avant tout un intermédiaire entre le model et la vue.
Mise en forme des données provenant de `model.js` et affichage de ces données dans l'app via le fichier `view.js`.

Il regroupe toutes les différentes actions possibles de l'utilisateur sur les tâches qu'il vas ajouté où qu'il à déjà ajouté : (ajouter, modifier, supprimer, filtrer).

- `setView`: Chargement et initialisation de la vue en fonction de l'état sélectionner par l'utilisateur.
- `showAll`: Affichage de l'ensemble des tâches.
- `showActive`: Affichage des tâches qui ont pour paramètre `{completed: false}`, soit les tâches actives.
- `showCompleted`: Affichage des tâches qui ont pour paramètre `{completed: true}`, donc les tâches inactives.
- `addItem`: Ajout d'une tâche, seulement si celle-ci n'est pas vide.
- `editItem`: Gère la modification de l'intitulé d'une tâche.
- `editItemSave`: Gère l'enregistrement d'une tâche modifiée.
- `editItemCancel`: Gère l'annulation d'une modification d'une tâche modifiée.
- `removeItem`: Gère la suppression d'une tâche par son ID. La tâche est donc retirée du `DOM` ainsi que du `localStorage`
- `removeCompletedItems`: Supprime toutes les tâches qui ont pour paramètre `{completed: true}`, ce sont donc les tâches qui sont classées comme terminée.
- `toggleComplete`: Coche ou décoche une tâche.
- `toggleAll`: Coche ou de décoche toutes les tâches.
- `_updateCount`: Compte le nombre total de tâches.
- `_filter`: Filtrage des tâches selon leur état (active où completed).
- `_updateFilterState`: Modification de l'url en fonction du filtre sélectionné par l'utilisateur.

### helpers.js

Ce fichier est un fichier d'aide

### model.js

Ce fichier permets de gérer les tâches dans le `localStorage` notamment pour la création, récupération et mise à jours des données.

- `create`: Création d'une tâche via un `model`.
- `read`: Récupération de une, ou plusieurs tâches.
- `update`: Mettre à jour une tâche.
- `remove`: Supprimer une tâche du stockage.
- `removeAll`: Supprimer toutes les tâches du stockage.
- `getCount`: Compte toutes les tâches en fonction de leur status (active ou completed).

### store.js

Création ou récupération de la base de donnée `localStorage`.

- `find`: Récupère une tâche dans la base de données.
- `findAll`: Récupère toutes les tâches de la base de données.
- `save`: Sauvegarde où mise à jour d'une tâche.
- `remove`: Suppression d'une tâche dans le stockage.
- `drop`: Suppression de tous les éléments enregistrés dans la base.

### template.js

Création d'un template HTML par défaut pour chaque tâche.

- `show`: Injection des informations dans le template HTML.
- `itemCounter`: Compte le nombre de tâches dans la liste.
- `clearCompletedButton`: Affiche ou n'affiche pas le bouton `Clear completed` en fonction du status de 'la' où des tâche(s).

### view.js

Ce fichier permets l'affichage des éléments par rapports au fichier `template.js` ainsi que des données récupérées via le fichier `controller.js` qui elles mêmes sont lues par le fichier `model.js`.

- `View.prototype.render` : en fonction des paramètres envoyés, lance la fonction attribuée.

- `showEntries` : permet d'afficher les todos.
- `removeItem` : permet d'enlever un todo.
- `updateElementCount` : met à jour le nombre de todos. ("X items left")
- `clearCompletedButton` : toggle (switch) le bouton Clear completed.
- `contentBlockVisibility` : toggle (switch) le "footer" de la todo-list (quand il y a des todos ou non)
- `toggleAll` : Sélectionne tous les éléments.
- `setFilter` : Permet de switch l'affichage des filtres.
- `clearNewTodo` : Retire le texte du nouveau todo-list.
- `elementComplete` : Permet de switch l'affichage d'un todo complété.
- `editItem` : Permet de gérer l'affichage d'un todo en cours de modification.
- `editItemDone` : Gère l'affichage d'un todo modifié terminé.

- `View.prototype.bind` : Attache des évènements addEventListener aux éléments pour effectuer la mise à jour de la vue
