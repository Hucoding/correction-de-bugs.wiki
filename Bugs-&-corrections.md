À la reprise de ce projets un certains nombre de bugs était présents sur l'application. Pour cela plusieurs correctifs on été appliqué au projet. 

## 1. Controller.js : Faute de frappe.

erreur de frappe concernant à la ligne 95 du fichier.

`Controller.prototype.adddItem = function (title) {` ===> `Controller.prototype.addItem = function (title) {`

## 2. Store.js : Conflit possible entre 2 IDs identique.

en effet nous remarquons que le code qui gère les ids des items ne fait aucunes vérifications et se contente uniquement de générer des ids aléatoires. (lignes 84 à 89). Pour régler ce problème nous vérifions dans le tableau "todos" si l'id est existant si c'est le cas alors nous passons la variable "idIsUsed" à "true". Et tant que cette variable est vrai nous générons un nouvel id différent.

`		if (id) {
			for (var i = 0; i < todos.length; i++) {
				if (todos[i].id === id) {
					for (var key in updateData) {
						todos[i][key] = updateData[key];
					} 
					break;
				}
			}

			localStorage[this._dbName] = JSON.stringify(data);
			callback.call(this, todos);
		} else {
			
			//si l'élément n'existe pas 
			let newId = "";
			let charset = "0123456789";

			//vérifiez si c'est déjà au moins 1 élément dans la liste des tâches
			if (todos.length) {
				let idIsUsed = true; //on passe de base la valeur de vérification de l'id à false
				while (idIsUsed) {
					//génération d'un nouvel id
					for (var i = 0; i < 6; i++) {
						newId += charset.charAt(
							Math.floor(Math.random() * charset.length)
						);
					}
					//on vérifie si l'id n'est pas utilisé par un autre élément de la liste
					if (todos.find(value => value.id === newId)) {
						idIsUsed = true;
					} else {
						idIsUsed = false;
					}
				}
			} else {
				//Si nous entrons ici cela veut dire que la liste est vide
				for (var i = 0; i < 6; i++) {
					newId += charset.charAt(
						Math.floor(Math.random() * charset.length)
					);
				}
			}

    		// Assign an ID
			updateData.id = parseInt(newId);

			todos.push(updateData);
			localStorage[this._dbName] = JSON.stringify(data);
			callback.call(this, [updateData]);
		}`