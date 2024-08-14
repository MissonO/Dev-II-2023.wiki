# Application de création de mot de passe

Une application utilisable en ligne de commandes pour générer des mots de passe et les enregistrer dans un fichier texte.
L'utilisateur utilise les lignes de commande pour indiquer les différents paramètres choisis pour le mot de passe : 
* Longueur du mot de passe
* Si le mot de passe inclut des majuscules
* Si le mot de passe inclut des chiffres
* Si le mot de passe inclut des caractères spéciaux

Ensuite le mot de passe générer est affiché et il est demandé à l'utilisateur s'il veut le sauvegarder dans un fichier texte nommée passwords.txt et l'associer à un nom d'utilisateur.
Ensuite il peut afficher les mots de passe enregistrés dans ce fichier.

## Ajout examen d'Août : 

Afin de valider la compétence Py 1-5, il à été ajouté dans le code des arguments optionnels avec argparse et os.

Il y a les 4 arguments initiaux afin d'indiquer à l'application ce qu'il faut faire et leurs arguments complémentaires et optionnels : 
<details><summary>Generate afin de générer un mot de passe : </summary>
<br>

*  Nécessaire : La longueur du mot de passe (int)

* Optionnel : --uppercase

* Optionnel : --digits

* Optionnel : --special_chars

* Optionnel : --save

* Optionnel : --username

</details>

* View pour voir les mots de passe enregistrés

* Delete pour supprimer un mot de passe

* Location pour connaitre l'endroit du fichier de stockage de mots de passe

Le fichier de l'application est sur la branche ligneDeCommande du repo : [Lien](https://github.com/MissonO/Dev-II-2023/blob/ligneDeCommande/ligneDeCommande.py)

### Second script : 

Un second script en ligne de commande à été réalisé, celui-ci analyse le contenu d'une page web afin d'en ressortir le nombre de liens cliquables ('a') ou le nombre d'images ('src').

Il fonctionne avec l'url de la page ainsi que différents arguments optionnels : 

`websiteChecker.py [-h] [-l] [-p] [-s SAVE] [-d] [--stats] [-r] url `

<details><summary>Arguments</summary>
<br>

* url de la page souhaitée

* -l ou --link : spécifier qu'on souhaite les liens

* -p ou --picture : spécifier qu'on souhaite les images

* -s ou --save : sauver les données dans un fichier

* -d ou --details : informations complémentaires 

* --stats : autres informations complémentaires telles que la taille des images

* -r ou --ressources : ressources utilisées par le programme

</details>

### [Repo du code websiteChecker](https://github.com/MissonO/dev2_websitechecker)

## Testing et linter

Les différentes fonctions de l'application sont testées avec unittest de python et fluke8 comme linter.

[Code](https://github.com/MissonO/Dev-II-2023/blob/ligneDeCommande/test_ligneDeCommande.py)