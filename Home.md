Bienvenue sur l'espace collaboratif portant sur l'anonymisation

Dans ce wiki, il est possible de proposer des modifications ou de compléter les informations mises à la disposition de l'ensemble des personnes concernées ou tout simplement intéressées par le sujet. Ce wiki a vocation à détailler le plus possible les différents aspects de l'anonymisation, tout en expliquant bien la démarche, les procédures et les exemples fournis par le code.

# [I. Définition et enjeux](Définition-et-enjeux)
# [II. Guide de l'anonymisation](Guide-de-l'anonymisation)
# [III. Outils déjà existants]



# [Des méthodes](guide-de-l'anonymisation)

Il existe deux grandes approches d'anonymisation : 
+ La [randomisation](randomisation), qui altère la véracité des données afin d'affaiblir le lien entre les données et l'individu et de rendre les données suffisamment incertaines afin qu'elles ne puissent plus être rattachées à un individu en particulier.  Méthodes : ajout de bruit, permutation, confidentialité différentielle.
+ La [généralisation](generalisation), qui dilue les attributs des personnes concernées en modifiant leur échelle ou leur ordre de grandeur respectif (en passant d'une échelle communale à une échelle régionale, par exemple). Méthodes : k-anonymisation, l-diversité, t-proximité.

Notre [guide de l'anonymisation](Guide-de-l'anonymisation) détaille ces différentes approches.  

Attention, **la pseudonymisation, qui consiste à retirer toute variable directement identifiante, n'est pas considérée comme une technique d'anonymisation**. Dès lors qu'il existe une table de correspondance entre un numéro et l'identification d'une personne, les jeux de données comportant le numéro d'identification ne sont pas considérés comme anonymes. En cas de recours à un algorithme de hachage, il est nécessaire que celui-ci fasse intervenir un secret, lui-même détruit dans un délai qui n’a pas encore été défini par la Commission. La position du G29 est que cela n’est pas de l’anonymisation.



#Des exemples
* [La base Transparence Santé](Transparence-Santé)
* [L'enquête "Vols, violences et sécurité"](Sondage)



# Bibliographie intelligente:
## Au juridique
* [L'Avis](http://ec.europa.eu/justice/data-protection/article-29/documentation/opinion-recommendation/files/2014/wp216_fr.pdf) du [G29](http://www.cnil.fr/linstitution/international/g29/) est un document de référence au niveau européen. Il définit trois risques : l'individualisation, la corrélation et l’inférence. Des méthodes d'anonymisation sont expertisées au regard de ces trois risques.
* Loi informatique et liberté
* Guide du secret statistique

## Technique
* [Une introduction claire et en francais de l'anonymisation](http://www.benjamin-nguyen.fr/papers/ss.pdf)
* [Anonymisation des données individuelles](http://jms.insee.fr/files/documents/2015/S09_2_ACTE_V2_BERGEAT_JMS2015.PDF)

## Revue du web
* [Les écueils de l'anonymisation par MD5 sur les données taxis de NY](http://arstechnica.com/tech-policy/2014/06/poorly-anonymized-logs-reveal-nyc-cab-drivers-detailed-whereabouts/)

