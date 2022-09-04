Du code non-tester risque à tout moment une régression.

Les tests sont présents dans le fichier [test/ControllerSpec.js](https://github.com/Hucoding/correction-de-bugs/blob/master/test/ControllerSpec.js). 

**9** de tests unitaires ont été réalisés dans ce fichier.

   - le premier test vérifie si les todos sont bien affichées (lignes 61 à 74)
   - Ce test vérifie si les tâches "actives" s'affichent correctement (lignes 96 à 110)
   - Ce test vérifie si les tâches "completed" s'affichent correctement (lignes 112 à 126)
   - Ce test vérifie que l'onglet "All" est chargé correctement lorsque l'utilisateur arrive sur la page (lignes 171 à 193)
   - Ce test vérifie que l'onglet "Active" s'active correctement lorsque l'utilisateur clique dessus (lignes 185 à 198)
   - Ce test vérifie si le bouton "toggleAll" est bien fonctionnel et que la sélection des tâches l'est également (lignes 201 à 224)
   - Ce test effectue une vérification pour voir si l'application mets à jours la vue (test en liens avec toggleAll) (lignes 226 à 250)
   - Ce test effectue une vérification pour voir si la note est bien ajouté à la liste actuelle (lignes 254 à 271)
   - Ce test effectue une vérification pour voir si la note est bien supprimé de la liste (lignes 309 à 328)