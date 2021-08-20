L'audit vas nous permettre de déterminer plusieurs aspect techniques de notre application. Il met notamment en lumière les problème de chargement avec une vue sur les fichiers pouvant ralentir le site, et les axes d'améliorations de l'application.

Afin de réaliser cette analyse plusieurs outils on été utilisé notamment [Chrome Devtools](https://developer.chrome.com/docs/devtools/) ainsi que [Dareboost](https://www.dareboost.com/fr) et [GTMetrix](https://gtmetrix.com/) pour analyser la vitesse de chargement.

Pour cet audit notre application de todo-list sera en confrontation avec l'appli concurrente [Todolistme](http://todolistme.net/)

## Vitesse de chargement 

D'après les différents test que j'ai pu effectuer avec les outils cités ci-dessus en effet le site concurrent todolistme est plus long à charger en comparaison avec notre application qui est plus légère : 

![comparaison_chargement](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/comparaison_temps_de_chargement.png)

![legende](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/legende.png)

![comparaison_docs](https://github.com/Hucoding/correction-de-bugs/blob/master/assets/wiki/comparaison_docs.png)

_Outil utilisé : Dareboost_

Les résultats de ces premiers test mets en évidence que le site todolistme est plus long à charger que notre todoapp.

Soit **0.6s** pour notre application contre **4.0s** pour l'application coucurrente.




## Les axes d'améliorations

