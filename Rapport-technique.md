## Architecture

L'application à été conçue avec l'architecture MVC (Modèle vue contrôleur). Son fonctionnement est simple, le contrôleur va demander au modèle les données, les analyser, et prendre des décisions et renvoyer le texte à afficher à la vue.

Dans notre cas le modèle fait référence à l'accès au données (au localStorage) la vue est le squelette et design de la page, et le contrôleur à la logique de l'application.

### Schéma : 
![schéma mvc](https://miro.medium.com/max/4800/1*-y_ywZ-ar30yVOQz93lrSg.png)

_Source : developpez.com_

## Langage & Frameworks 

Le langage dominant utilisé dans ce projet est le célèbre Javascript. En terme de Framework nous utilisons Jasmine pour effectuer l'ensemble de nos test unitaires.

![Jasmine logo](https://miro.medium.com/max/1352/1*4deASSS8X3i5_G0zBiYXDA.png)
![js logo](https://fr.wikipedia.org/wiki/JavaScript#/media/Fichier:Unofficial_JavaScript_logo_2.svg)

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





