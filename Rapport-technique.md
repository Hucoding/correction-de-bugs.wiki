## Architecture

L'application à été conçue avec l'architecture MVC (Modèle vue contrôleur). Son fonctionnement est simple, le contrôleur va demander au modèle les données, les analyser, et prendre des décisions et renvoyer le texte à afficher à la vue.

Dans notre cas le modèle fait référence à l'accès au données (au localStorage) la vue est le squelette et design de la page, et le contrôleur à la logique de l'application.

### Schéma : 
![schéma mvc](https://miro.medium.com/max/4800/1*-y_ywZ-ar30yVOQz93lrSg.png)

_Source : developpez.com_

## Langage & Frameworks 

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





