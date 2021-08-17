## Architecture

L'application à été conçue avec l'architecture MVC (Modèle vue contrôleur). Son fonctionnement est simple, le contrôleur va demander au modèle les données, les analyser, et prendre des décisions et renvoyer le texte à afficher à la vue.

Dans notre cas le modèle fait référence à l'accès au données (au localStorage) la vue est le squelette et design de la page, et le contrôleur à la logique de l'application.

### Schéma : 
![schéma mvc](https://miro.medium.com/max/4800/1*-y_ywZ-ar30yVOQz93lrSg.png)

_Source : developpez.com_

## Organisation des fichiers

- Js 
   -  app.js
   -  controller.js
   -  helpers.js
   -  model.js
   -  store.js
   -  template.js
   -  view.js
- node_modules 
- test 
   - ControllerSpec.js
   - SpecRunner.html








