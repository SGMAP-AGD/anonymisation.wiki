Bienvenue sur l'espace collaboratif portant sur l'anonymisation

Dans ce wiki, il est possible de proposer des modifications ou de compléter les informations mises à la disposition de l'ensemble des personnes concernées ou tout simplement intéressées par le sujet. Ce wiki a vocation à détailler le plus possible les différents aspects de l'anonymisation, tout en expliquant bien la démarche, les procédures et les exemples fournis par le code.

# I. [Définition et enjeux](Définition-et-enjeux)
# II. [Guide de l'anonymisation](Guide-de-l'anonymisation)
# III. Outils déjà existants

# Définition et enjeux de l'anonymisation

## Juridique  
Porteuses de nouvelles opportunités en termes d'avantages pour la société, les citoyens et les organisations, les données comportent toutefois très souvent des informations à caractère personnel, qui, le cas échéant, sont placées sous la **législation européenne de protection des données**. Le règlement du Parlement européen et du Conseil adopté le 27 avril 2016 remplace la directive 95/46/CE et stipule :

> Il y a lieu d'appliquer les principes relatifs à la protection des données à toute information concernant une personne physique identifiée ou identifiable. [...] Pour déterminer si une personne est identifiable, il convient de prendre en considération l'ensemble des moyens raisonnablement susceptibles d'être utilisés par le responsable du traitement ou par toute autre personne pour identifier la personne physique directement ou indirectement, tels que le ciblage. Pour établir si des moyens sont raisonnablement susceptibles d'être utilisés pour identifier une personne physique, il convient de prendre en considération l'ensemble des facteurs objectifs, tels que le coût de l'identification et le temps nécessaire à celle-ci, en tenant compte des technologies disponibles au moment du traitement et de l'évolution de celles-ci. Il n'y a dès lors pas lieu d'appliquer les principes relatifs à la protection des données aux informations anonymes, à savoir les informations ne concernant pas une personne physique identifiée ou identifiable, ni aux données à caractère personnel rendues anonymes de telle manière que la personne concernée ne soit pas ou plus identifiable. Le présent règlement ne s'applique, par conséquent, pas au traitement de telles informations anonymes, y compris à des fins statistiques ou de recherche.

L'anonymisation peut donc être défini comme le résultat du traitement de données à caractère personnel dans le but d'**empêcher irréversiblement l'identification des personnes concernées**. Il est important de considérer "l'ensemble des moyens susceptibles d'être raisonnablement mis en oeuvre", défini par le Parlement européen comme "l'ensemble des facteurs objectifs, tels que le coût de l'identification et le temps nécessaire à celle-ci, en tenant compte à la fois des technologies disponibles au moment du traitement et de l'évolution de celles-ci". 


## Technique  
La suppression de **l'identifiant direct** (variable qui identifie directement la personne : prénom + nom, numéro de Sécurité Sociale, etc.) ne suffit pas à anonymiser une base de données. Dans les années 1990, une entreprise américaine de santé a par exemple rendu publiques des données censées être anonymisées. Les noms des personnes avaient été effacées, mais l'ensemble contenait encore des informations médicales et d'autres attributs (comme le code postal). Un chercheur est parvenu à identifier les données, en croisant cette base avec les listes électorales. Il a montré que 80% des personnes concernées étaient identifiables à partir du seul triplet {code postal - date de naissance - sexe}. Ces attributs qui permettent, une fois combinés, d'identifier un individu, sont appelés **quasi-identifiants**. Leur combinaison est appelé **clé d'identification**. Gardons donc à l'esprit que l'anonymisation est un processus complexe visant à réduire le risque d'identification de données tout en conservant la plus grande précision de données possible.

La littérature sur le sujet distingue trois types de risque que doit prendre en compte l'anonymisation :
* la révélation d'identité (*record linkage*), *i.e.* identifier un individu grâce à sa clé d'identification.
* la révélation d'attribut (*attribute linkage*), *i.e.* attribuer à une clé d'identification partagée par plusieurs individus une information sensible.
* la révélation par inférence (*probalistic attack*), *i.e.* déduire de la base de données la distribution d'une variable sensible associée à une certaine clé d'identification différente de celle de la population globale.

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

