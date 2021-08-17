## Architecture

L'application à été conçue avec l'architecture MVC (Modèle vue contrôleur). Son fonctionnement est simple, le contrôleur va demander au modèle les données, les analyser, puis prendre des décisions et renvoyer le texte à afficher à la vue.

Dans notre cas le modèle fait référence à l'accès aux données (dans notre cas c'est le localStorage), la vue correspond au squelette et au design de la page, et le contrôleur à la logique de l'application.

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

`function Todo(name) { //Initialisation de l'application
  this.storage = new app.Store(name);
  this.model = new app.Model(this.storage);
  this.template = new app.Template();
  this.view = new app.View(this.template);
  this.controller = new app.Controller(this.model, this.view);
}`

Dans cette fonction `Todo()` vous remarquerez que chaque fonctions fonctions principal des différents fichiers du dossier Js sont appelés.

`function setView(){...} //Gère le chargement de la vue`

### controller.js
### helpers.js
### model.js
### store.js
### template.js
### view.js