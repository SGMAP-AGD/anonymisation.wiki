Cette base n'est pas encore disponible au téléchargement mais elle le sera prochainement.

Le fait qu'elle soit à caractère personnel ne l'empêche pas d'être une base de données à caractère personnel. Il faut donc faire une déclaration à la Cnil pour la manipuler. L'objectif de l'[[anonymisation]] n'est donc pas ici de
L'objectif d'anonymiser ce jeu de données n'est donc pas de permettre son ouverture mais de permettre sa réutilisation sans avoir à faire de déclaration à la Cnil.

Regardons les étapes de la démarche d'anonymisation sur ce cas précis.

1 - Déclarer à la Cnil que l'on va utiliser ce jeu de données avec comme finalité de l'anonymiser.

2 - Séparer les données qui concerne les personnes physiques et celles qui concernent le personnes morales. Le fichier relatif aux établissements et associations peut être diffusé tel quel.

3 - Quelles sont les variables identifiantes, sensibles ?
    Dans ce jeu de données, les professionnels de santé sont désigné nominativement. Le prénom et le nom sont évidement des éléments identifiants. Ces données sont directement identifiantes, elles vont être supprimées.
    
    L'adresse est aussi un élément identifiant. Il s'agit d'une question générale, non spécifique à cette base. On peut en effet l'agréger (voir [ici](localisation)). Par soucis de simplicité, nous garderons le code postal. 
    
    La base contient aussi des informations quasi-identifiantes sur le professionnel de santé : sa catégorie, sa spécialité et son titre. Ce sont des quasi-identifiant.





