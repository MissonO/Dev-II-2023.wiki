# Application de création de mot de passe

Une application utilisable en ligne de commandes pour générer des mots de passe et les enregistrer dans un fichier texte.
L'utilisateur utilise les lignes de commande pour indiquer les différents paramètres choisis pour le mot de passe : 
* Longueur du mot de passe
* Si le mot de passe inclut des majuscules
* Si le mot de passe inclut des chiffres
* Si le mot de passe inclut des caractères spéciaux

Ensuite le mot de passe générer est affiché et il est demandé à l'utilisateur s'il veut le sauvegarder dans un fichier texte nommée passwords.txt et l'associer à un nom d'utilisateur.
Ensuite il peut afficher les mots de passe enregistrés dans ce fichier.

Le fichier de l'application est sur la branche ligneDeCommande du repo : [Lien](https://github.com/MissonO/Dev-II-2023/blob/ligneDeCommande/ligneDeCommande.py)

## Testing et linter

Les différentes fonctions de l'application sont testées avec unittest de python et fluke8 comme linter.

[Code](https://github.com/MissonO/Dev-II-2023/blob/ligneDeCommande/test_ligneDeCommande.py)