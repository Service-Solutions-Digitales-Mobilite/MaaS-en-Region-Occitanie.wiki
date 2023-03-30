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

## 1.2.	Systèmes billettique
-	Alimenter en topologie le système UBI Transport 2PLACE ou 2SCHOOL dans le 30, 31, 48, 65, 66 et 82
-	Alimenter en topologie le système FairTiq sur le périmètre régional
## 1.3.	Systèmes métier
-	Alimenter INETUM PEGASE 3 pour le référentiel des lignes régulières et arrêts associés
Certains champs ou fichiers diffèrent selon les exports en fonction des besoins des réutilisateurs. Le principe affirmé par la Région OCCITANIE est toutefois que la spécification s’impose aux réutilisateurs.
## 1.4.	OpenData
La Région publie son référentiel en Open Data sur https://data.laregion.fr/pages/accueil/

# 2.	Outils de production du GTFS
En janvier 2023 :
Le GTFS agrégé du réseau liO est produit via les solutions Urbineris et Urbiplan de la société MECATRAN. Les réutilisateurs peuvent accéder aux jeux de données via des URL d’API.
# 3.	Contenu des jeux de données GTFS
## 3.1.	Contenu générique
C’est un fichier compressé contenant les fichiers texte suivant :
C’est un fichier compressé contenant les fichiers texte suivant :
-	agency.txt
-	calendar.txt
-	calendar_dates.txt
-	routes.txt
-	shapes.txt
-	stop_times.txt
-	stops.txt
-	trips.txt
Les fichiers facultatifs suivant ne sont pas produits actuellement :
-	frequencies.txt : sans objet pour la Région
-	pathways.txt : sans objet pour la Région
-	levels.xt : sans objet pour la Région
-	feed_info.txt : à produire lors l’automatisation des exports
-	translations.txt : sans objet pour la Région
-	attributions.txt : sans objet pour la Région

Fichiers facultatifs produit pour FairTiq :
-	fare_attributes.txt
-	fare_rules.txt

Les fichiers fare_* sont exploitables soit pour un calculateur d’itinéraire, soit pour les calculs en post-paiement de FairTiq.

## 3.2.	Contenu pour les systèmes billettique
Spécificités pour UBI Transport
Il est nécessaire d’exporter des jeux de donnée GTFS pour les territoires du 30, 48, 65, 66 et 82
UBI a besoin de séparer les sous-réseaux liO par l’agency_id.

Fichier spécifique non normalisé à déposer en complément de ceux listés pour l’application liO: 
-	trips_extensions.txt :  
o	Objectif : il permet de faire le lien entre une course, un exploitant et un transporteur ou sous-traitant
o	Format : trip_id,contract_company_id,exec_company_id
o	Exemple : 

```
trip_id,contract_company_id,exec_company_id
500-A-09:50,2,7
500-R-17:00,2,7
503-A-12:00,2,2
```

Avec dans l’exemple “2” = transporteur “A” titulaire du marché et avec “7” = transporteur “B” sous-traitant.

La liste des codes transporteurs est fournie à part dans un fichier exp_std.csv :

```
Libellé transporteur;Code transporteur
Régie régionale des transports;2
Vectalia transport interurbain;7
```

UBI demande 2 flux distincts pour 2Place et 2School

