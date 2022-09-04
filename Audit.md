L'audit va nous permettre de déterminer plusieurs aspects techniques de notre application. Il met notamment en lumière les problèmes de chargement avec une vue sur les fichiers pouvant ralentir le site et les axes d'améliorations de l'application.

Afin de réaliser cette analyse, plusieurs outils ont été utilisés, notamment [Chrome Devtools](https://developer.chrome.com/docs/devtools/) ainsi que [Dareboost](https://www.dareboost.com/fr) pour analyser la vitesse de chargement.

Pour cet audit, notre application de todo-list sera en confrontation avec l'appli concurrente [Todolistme](http://todolistme.net/)

## Vitesse de chargement, fichiers et requêtes

D'après les différents tests que j'ai pu effectuer avec les outils cités ci-dessus, en effet le site concurrent todolistme est plus long à charger en comparaison avec notre application qui est plus légère : 

![comparaison_chargement](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/comparaison_temps_de_chargement.png)


_Outil utilisé : Dareboost_

Les résultats de ces premiers tests mets en évidence que le site todolistme est plus long à charger que notre todoapp.

Soit **0.6s** pour notre application contre **4.0s** pour l'application coucurrente.

### - Fichiers :

En effet, comme le démontre l'analyse de chrome Devtools et de l'outil Dareboost cela est d'une part dû au nombre de scripts et d'autres fichiers divers utilisés. Plus important dans l'application todolistme que dans la nôtre. 

![legende](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/legende.png)

![comparaison_docs](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/comparaison_docs.png)

_Outil utilisé : Dareboost_

**Todoapp :**

![chromedevtoolsanalyse](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/todoapp_devtools.png)

**Todolistme :**

![chromedevtoolsanalyse](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/todolistme_devtools.png)

_Outil utilisé : Chrome DevTools_

En effet, ces résultats semblent plutôt logiques étant donné que le site todolistme diffuse de la publicité Google Ads, mais utilise également d'autres services comme : Facebook, Twitter, jquery, Jquery-UI, Google Analytics. Le site comporte aussi un certain nombre d'images.

### - Requêtes :

**Todoapp (13 Requêtes)**

![chromedevtoolsrequetes](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/requetes_todoapp.png)

**Todolistme (113 Requêtes)**

![chromedevtoolsrequetes](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/requetes_todolistme.png)

**Images qui pourraient être remplacées :**

![](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/imgs_icons_1.png)
![](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/imgs_icons_2.png)

En effet, nous remarquons qu'il y a un nombre considérable de requêtes effectuer pour l'application Todolistme que pour notre Todoapp. Cela est dû à plusieurs choses, notamment au nombre important d'images, comme nous pouvons le constater aux travers des photos ci-dessus, ces images sont pour la plupart des icons qui aurait pu être remplacé par des icons issue de [FontAwesome](https://fontawesome.com/v5.15/icons?d=gallery&p=2) où [Material icons](https://fonts.google.com/icons)


## Les axes d'améliorations

Notre application est en effet plus rapide à charger que l'application concurrente. Mais elle pourrait devenir bien meilleure en y ajoutant d'autres fonctionnalités qui pourraient faire la différence : 

- Intégration d'un espace membre pour les utilisateurs 
- La possibilité de partager une tâche avec un autre utilisateur
- créer des groupes rattachés à une liste de tâche
- ajouter la date de création automatiquement sur chaque tâche
- Filtrer les tâches par date
- Intégrer le drag n'drop sur les tâches pour les déplacer plus facilement

D'un point de vue plus technique, voici les améliorations qu'il faudrait apporter à l'application pour optimisé au maximum le code et les temps de chargement de l'application : 

- Renforcer la sécurité du site en y ajoutant un certificat SSL pour avoir une connexion `HTTPS`.
- Minifier le code de l'application.
- Améliorer l'aspect responsive du site en utilisant les médias queries.
- Éditer un fichier `robot.txt`.
- Ajouter une balise `meta` description pour améliorer le référencement naturel du site `<meta name="description" content="description de la page">`.




