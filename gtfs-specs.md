La Région Occitanie emploie le standard GTFS pour décrire son référentiel réseau de transport.
 
Ce document a pour vocation la définition précise du contenu du jeu de données vis-à-vis des ré utilisateurs de ce jeu de données. C’est la seule documentation à laquelle les ré utilisateurs doivent se référer.

La seule référence au GTFS admise par la Région est la référence en ligne en langue anglaise : https://developers.google.com/transit/gtfs/reference/

Pour usage futur éventuel, la Région observe la proposition Flex GTFS disponible ici mais ne l’utilise pas : https://docs.google.com/document/d/1v7jHgahgttthGXOtVrxMLXP_EE6PTcJtGnsO05k2cqk/edit
Ce document est conçu pour être indépendant de tout système de production du référentiel réseau métier.
Le contexte de réutilisation du référentiel est celui d’échanges M2M. Dans certains cas, des champs de données sont lus au travers d’une IHM et doivent donc être humainement et directement compréhensible.

# 1.	Utilisation des GTFS

La Région génère des GTFS aux usages suivants : 
## 1.1.	Information aux voyageurs
-	Alimenter l’appli mobile liO, information aux voyageurs, calculateur d’itinéraire
-	Alimenter la solution MOBILINOV de génération automatique de Fiches Horaires et fiches poteaux
-	Alimenter l’info voyageur des panneaux d’affichage multimodaux en gares SNCF
-	Alimenter SNCF V

