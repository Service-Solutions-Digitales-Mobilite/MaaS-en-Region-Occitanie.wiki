La Région Occitanie emploie le standard GTFS pour décrire son référentiel réseau de transport.
 
Ce document a pour vocation la définition précise du contenu du jeu de données vis-à-vis des ré utilisateurs de ce jeu de données. C’est la seule documentation à laquelle les ré utilisateurs doivent se référer.

La seule référence au GTFS utilisée par la Région est la référence en ligne : [gtfs.org](https://gtfs.org/). L'url de Google n'est plus à jour.

Ce document est conçu pour être indépendant de tout système de production du référentiel réseau métier.
Le contexte de réutilisation du référentiel est celui d’échanges M2M. Dans certains cas, des champs de données sont lus au travers d’une IHM et doivent donc être humainement et directement compréhensible.

![](https://private-user-images.githubusercontent.com/129402905/275432784-da85daad-2d3d-42c3-9c7a-ba16bedbab03.svg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzE0ODYxMjYsIm5iZiI6MTczMTQ4NTgyNiwicGF0aCI6Ii8xMjk0MDI5MDUvMjc1NDMyNzg0LWRhODVkYWFkLTJkM2QtNDJjMy05YzdhLWJhMTZiZWRiYWIwMy5zdmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMTEzJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTExM1QwODE3MDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kYjRhMDI4Yzc1N2FhNDFhZmQ4MjAyMjRmNjA3NDkyYWQ3MWY4OGNjYWY2MTNiM2UyYjExNmU3MmJkMjdiNDNhJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.3DIESY2Ju5wUUc-Jw1CdXERbFgO3ARpUF2QuQZPQX9s) **TRAVAIL en cours fin 2024 :** 

* Préparation de la production des fichiers GTFS Fares V2
* Analyse en cours pour production des champs additionnels FLEX V2.

# 1.	Utilisation des GTFS

La Région génère des GTFS aux usages suivants : 
## 1.1.	Information aux voyageurs
-	Appli mobile liO, information aux voyageurs, calculateur d’itinéraire
-	Solution interne à la Région, MOBILINOV (société ESOPE) de génération automatique de Fiches Horaires papier et PDF et fiches poteaux
-	Info voyageur des panneaux d’affichage multimodaux en gares SNCF
-	Alimenter SNCF V
## 1.2.	Systèmes billettique
-	Topologie des systèmes Matawan 2PLACE ou 2SCHOOL
-	Topologie du système/appli mobile FairTiq sur le périmètre régional
## 1.3.	Systèmes métier
-	Alimenter INETUM PEGASE 3 pour le référentiel des lignes régulières et arrêts associés
Certains champs ou fichiers diffèrent selon les exports en fonction des besoins des réutilisateurs.

Le principe affirmé par la Région OCCITANIE est toutefois que la spécification s’impose aux réutilisateurs.
## 1.4.	OpenData
La Région publie son référentiel en Open Data sur https://data.laregion.fr/pages/accueil/ et sur le [P.A.N.](https://transport.data.gouv.fr/datasets/reseau-lio-occitanie)

# 2.	Outils de production du GTFS
## Lignes régulières
Depuis janvier 2023 :
Le GTFS agrégé du réseau liO est produit via les solutions Urbineris et Urbiplan de la société MECATRAN. Les réutilisateurs peuvent accéder aux jeux de données via des URL d’API.
## Services scolaires (SATPS)
Les GTFS sont produits par la solution PEGASE 3 de la société NexPublica.
NexPublica ne respecte dans le format d'export pas la norme GTFS LR de la Région.
# 3.	Contenu des jeux de données GTFS
## 3.1.	Contenu générique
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

Fichier produit si besoin :
-	transferts.txt : pour des cas locaux spécifiques

Les fichiers fare_* sont exploitables soit pour un calculateur d’itinéraire, soit pour les calculs en post-paiement de FairTiq.

## 3.2.	Contenu pour les systèmes billettique
Spécificités pour UBI Transport
Il est nécessaire d’exporter des jeux de donnée GTFS pour les territoires équipés en billettique Matawan.
Ce système a besoin de séparer les sous-réseaux liO par l’agency_id.

Fichier spécifique non normalisé à déposer en complément de ceux listés pour l’application liO: 
-	trips_extensions.txt :  
Objectif : il permet de faire le lien entre une course, un exploitant et un transporteur ou sous-traitant
Format : trip_id,contract_company_id,exec_company_id
Exemple : 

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
Transporteur interurbain abc;7
```

Matawan demande 2 flux distincts pour 2Place et 2School

# 4. Description des fichiers GTFS

Convention de lecture des tableaux :

| Nom du champ | Obligatoire/Facultatif | Description | Valeur pour la Région Occitanie |
| -- | -- | -- | -- |
Nom normé GTFS | Au sens du standard GTFS | Celle du standard GTFS | <ul><li>Si vide = pas de valeur produite</li><li>**Si indication** = valeur à produire telle que définie obligatoirement, même si le champ est optionnel au sens GTFS</li></ul>

## 4.1.	agency.txt

| Nom du champ | Obligatoire/Facultatif | Description | Valeur pour la Région Occitanie |
| --- | --- | --- | --- |
| agency_id | Obligatoire | Indique la marque du réseau de transports en commun (souvent identique au nom de l'agence). | <ul><li>Lignes régulières : « 1XX » pour tous les SRM et la SPL81</li><li>SATPS : « 2XX » pour tous les SRM et la FEDERTEEP</li><li>TAD : « 3XX » pour tous les SRM</li><li>nota : XX étant le numéro du secteur liO (département) exception : « 18 » pour Hérault transport |
| agency_name | Obligatoire | Nom complet de l'agence de transports en commun | LR ou SATPS : « liO Occitanie »« Hérault transport » pour le 34 |
| agency_url | Obligatoire | URL de l'agence de transports en commun | https://www.lio-occitanie.fr/ |
| agency_timezone | Obligatoire | Fuseau horaire de la zone où se trouve l'agence de transports en commun. | Europe/Paris |
| agency_lang | Facultatif | Langue principale utilisée par cette agence de transports en commun. | fr |
| agency_phone | Facultatif | Numéro de téléphone de l'agence spécifiée. | 0806800350 |
| agency_fare_url | Facultatif | URL d'une page Web qui permet à un usager d'acheter des tickets ou d'autres titres de transport en ligne auprès de cette agence | https://www.lio-occitanie.fr/ |
| agency_email | Facultatif | Adresse e-mail consultée régulièrement par le service client de l'agence. Cette adresse e-mail doit constituer un point de contact via lequel les usagers des transports en commun peuvent contacter un conseiller clientèle de l'agence. | Vide |

Exemple de fichier attendu :

```
agency_id,agency_name,agency_url,agency_timezone,agency_lang,agency_phone,agency_fare_url,agency_email
132,"liO Occitanie",[https://www.lio.laregion.fr/](https://www.lio-occitanie.fr/),Europe/Paris,fr,0806800350,https://www.lio-occitanie.fr/,
```

## 4.2 Calendar.txt
| Nom du champ | Obligatoire/ Facultatif | Description | Valeur pour la Région Occitanie |
| --- | --- | --- | --- |
| service_id | Obligatoire | Définit de façon unique les dates auxquelles le service est disponible pour un ou plusieurs itinéraires. Chaque valeur du champ service_id peut apparaître au maximum une fois dans un fichier calendar.txt. | préfixe avec code SRM [1..99] + Identifiant de série unique comprenant des caractères alphanumériques et des caractères spéciaux |
| monday | Obligatoire | Indique si le service est proposé tous les lundis de la plage de dates spécifiée par les champs start_date et end_date. Sachez que vous pouvez répertorier des exceptions pour des dates particulières dans le fichier [calendar_dates.txt](https://developers.google.com/transit/gtfs/reference/#calendar_datestxt). Les options suivantes sont acceptées : <ul><li>1 : le service est disponible tous les lundis de la plage de dates.</li><li>0 : le service n'est pas disponible les lundis de la plage de dates.</li></ul>  | 1 ou 0 |
| tuesday | Obligatoire | Fonctionne comme le champ monday, mais pour les mardis | 1 ou 0 |
| wednesday | Obligatoire | Fonctionne comme le champ monday, mais pour les mercredis | 1 ou 0 |
| thursday | Obligatoire | Fonctionne comme le champ monday, mais pour les jeudis | 1 ou 0 |
| friday | Obligatoire | Fonctionne comme le champ monday, mais pour les vendredis | 1 ou 0 |
| saturday | Obligatoire | Fonctionne comme le champ monday, mais pour les samedis | 1 ou 0 |
| sunday | Obligatoire | Fonctionne comme le champ monday, mais pour les dimanches | 1 ou 0 |
| start_date | Obligatoire | Date de début du service_ | Définir manuellement les dates de validités de l'export dans l'outil de gestion du référentiel.Format : [YYYYMMDD] |
| end_date | Obligatoire | Date de fin du service (date incluse dans la période de service) | Définir manuellement les dates de validités de l'export dans l'outils de gestion du référentiel.Format : [YYYYMMDD] |

Exemple de fichier attendu :

```
service_id,monday,tuesday,wednesday,thursday,friday,saturday,sunday,start_date,end_date

6673,1,1,1,1,1,1,1,20211016,20221231
```

## 4.3 calendar_dates.txt

La région Occitanie utilise la méthode recommandée : le fichier calendar_dates.txt est produit conjointement au fichier [calendar.txt](https://developers.google.com/transit/gtfs/reference/#calendartxt) pour créer des exceptions aux formats de service par défaut définis dans le fichier [calendar.txt](https://developers.google.com/transit/gtfs/reference/#calendartxt).

| Nom du champ | Obligatoire/ Facultatif | Description | Valeur pour la Région Occitanie |
| --- | --- | --- | --- |
| service_id | Obligatoire | Définit les dates auxquelles le service est exceptionnellement disponible pour un ou plusieurs itinéraires. Chaque paire (service_id, date) ne peut apparaître qu'une seule fois dans le fichier [calendar_dates.txt](https://developers.google.com/transit/gtfs/reference/#calendar_datestxt) si vous utilisez conjointement [calendar.txt](https://developers.google.com/transit/gtfs/reference/#calendartxt) et [calendar_dates.txt](https://developers.google.com/transit/gtfs/reference/#calendar_datestxt). Si la même valeur service_id apparaît dans les fichiers [calendar.txt](https://developers.google.com/transit/gtfs/reference/#calendartxt) et [calendar_dates.txt](https://developers.google.com/transit/gtfs/reference/#calendar_datestxt), les informations contenues dans le fichier [calendar_dates.txt](https://developers.google.com/transit/gtfs/reference/#calendar_datestxt) modifient celles indiquées pour le service dans le fichier [calendar.txt](https://developers.google.com/transit/gtfs/reference/#calendartxt). | = Calendar.txt_service\_id |
| date | Obligatoire | Date à laquelle le service proposé est différent du service standard. | YYYMMDD |
| exception_type | Obligatoire | Indique si le service est disponible à la date spécifiée dans le champ date. Les options suivantes sont acceptées :<ul><li> 1 : le service a été ajouté pour la date spécifiée.</li><li>2 : le service a été supprimé pour la date spécifiée</li></ul> Prenons l'exemple d'un itinéraire qui propose un ensemble de trajets les jours fériés et un autre ensemble de trajets tous les autres jours. Vous pourriez alors définir un champ service_id correspondant aux horaires de service standards et un autre champ service_id correspondant aux horaires pendant les jours fériés. Le fichier [calendar_dates.txt](https://developers.google.com/transit/gtfs/reference/#calendar_datestxt) sera utilisé pour ajouter un jour férié particulier au service_id des jours fériés et supprimer celui-ci du service_id des horaires habituels. | 1 ou 2 En contexte régional à ce jour il n'y a que des exceptions de type 2 |

Exemple de fichier attendu :

```
service_id,date,exception_type
73,20211016,2
1,20211017,2
1,20211018,2
```

## 4.4 routes.txt

| Nom du champ | Obligatoire/ Facultatif | Description | Valeur pour la Région Occitanie |
| --- | --- | --- | --- |
| route_id | Obligatoire | Définit un itinéraire (Ligne ou Service au sens Région) | Code ligne [1..99999] |
| agency_id | Obligatoire | Agence pour l'itinéraire spécifié. Ce champ est obligatoire si le fichier [agency.txt](https://developers.google.com/transit/gtfs/reference/#agencytxt) de l'ensemble de données inclut des itinéraires proposés par plusieurs agences. Autrement, il est facultatif | = agency.txt_agency_id |
| route_short_name | Obligatoire | Version courte du nom d'un itinéraire. Il s'agit généralement d'un identifiant court, abstrait, comme "32", "100X" ou "vert", que les usagers utilisent pour identifier un itinéraire, sans donner d'indications sur les lieux desservis. Vous devez renseigner soit route_short_name, soit route_long_name, soit ces deux champs. | = route_id |
| route_long_name | Obligatoire | Le nom complet d'un itinéraire. Ce nom est généralement plus descriptif que la version courte indiquée dans le champ route_short_name. Il inclut souvent la destination ou le terminus de l'itinéraire. Vous devez renseigner soit route_short_name, soit route_long_name, soit ces deux champs. | « nom commercial de la ligne » (nom de communes séparés par des tirets entourés d'espaces) |
| route_desc | Facultatif | Description d'un itinéraire. Les informations fournies doivent être utiles et de qualité. Ne vous contentez pas de répéter le nom de l'itinéraire. | vide |
| route_type | Obligatoire | écrit le moyen de transport utilisé pour un itinéraire. Les options suivantes sont acceptées :<ul><li>0 : tramway ou métro léger. Tout système de métro léger ou circulant sur la chaussée dans une zone métropolitaine.</li><li>1 : métro. Tout système ferroviaire souterrain circulant au sein d'une zone métropolitaine.</li><li>2 : train. Utilisé pour les trajets interurbains ou longue distance.</li><li>3 : bus. Utilisé pour les lignes de bus courte et longue distance.</li><li>4 : ferry. Utilisé pour le service de bateaux courte et longue distance.</li><li>5 : tramway à traction par câble. Utilisé pour les systèmes de tramways au niveau de la chaussée dans lesquels le câble passe sous le véhicule, comme c'est le cas à San Francisco.</li><li>6 : téléphérique. Service de transport par câble où les cabines, voitures, télécabines ou sièges sont suspendus à l'aide d'un ou de plusieurs câbles.</li><li>7 : funiculaire. Tout système ferroviaire conçu pour les pentes raides.</li><li>11 : trolleybus. Autobus électrique alimenté par des lignes aériennes de contact.</li><li>12 : monorail. Service de chemin de fer roulant sur une voie constituée d'un rail ou d'une poutre unique.</li></ul> | Les liaisons routières liO sont codées 3 |
| route_url | Facultatif | URL d'une page Web pour un itinéraire spécifique. Elle doit être différente de celle indiquée dans le champ agency.agency_url. | vide |
| route_color | Facultatif | Couleur de l'itinéraire correspondant à celle utilisée dans les supports destinés au public. | Code hexadécimal de la couleur. Obligatoire en contexte région |
| route_text_color | Facultatif | Couleur lisible pour le texte à afficher sur la couleur d'arrière-plan route_color. | Code hexadécimal de la couleur définie ou valeur forcé à "000000"en l'absence de couleur |
| rout_sort_order | Facultatif | Spécifie l'ordre dans lequel les itinéraires seront présentés aux usagers. | vide |
| continuous_pickup | Facultatif | Indique si un usager peut monter librement à bord du véhicule de transport en commun à tout moment le long du parcours. Le parcours est décrit dans le fichier [shapes.txt](https://developers.google.com/transit/gtfs/reference#shapestxt) pour chaque trajet qui emprunte l'itinéraire. Les options suivantes sont acceptées :<ul><li>0 : montée libre à tout moment le long du parcours.</li><li>1 ou vide : montée libre non autorisée le long du parcours.</li><li>2 : les usagers doivent téléphoner à l'agence pour pouvoir monter à bord librement à tout moment le long du parcours. </li><li>3 : les usagers doivent contacter le conducteur pour pouvoir monter à bord librement à tout moment le long du parcours.</li></ul> | 0 |
| continuous_drop_off | Facultatif | Indique si un usager peut descendre librement du véhicule de transport en commun à tout moment le long du parcours. Le parcours est décrit dans le fichier shapes.txt pour chaque trajet qui emprunte l'itinéraire. Les options suivantes sont acceptées :<ul><li>0 : descente libre à tout moment le long du parcours.</li><li>1 ou vide : descente libre non autorisée le long du parcours.</li><li>2 : les usagers doivent téléphoner à l'agence pour pouvoir descendre librement à tout moment le long du parcours.</li><li>3 : les usagers doivent contacter le conducteur pour pouvoir descendre librement à tout moment le long du parcours. | 0 |

Exemple de fichier attendu :

```
route_id,agency_id,route_short_name,route_long_name,route_desc,route_type,route_url,route_color,route_text_color
881,1,"881","LALBENQUE - CAHORS","",3,,B656A0,000000,0,0
```

## 4.5 shapes.txt

| Nom du champ | Obligatoire/ Facultatif | Description | Valeur pour la Région Occitanie |
| --- | --- | --- | --- |
| shape_id | Obligatoire | Identifie un tracé | Concaténation route_short_name et code itinéraire Axx ou Rxx |
| shape_pt_lat | Obligatoire | Latitude d'un point du tracé | = stops.txt_stop_lat |
| shape_pt_lon | Obligatoire | Longitude d'un point du tracé | = stops.txt_stop_lon |
| shape_pt_sequence | Obligatoire | Séquence selon laquelle les points du tracé sont reliés les uns aux autres pour former le tracé. | = stop_time.txt_stop_sequence |
| shape_dist_traveled | Facultatif | Distance réelle parcourue le long du tracé entre le premier point du tracé jusqu'à celui spécifié dans cet enregistrement | Km en décimal selon calcul du tracé effectué sur un référentiel routier par map maching |

Exemple de fichier attendu :

```
shape_id,shape_pt_lat,shape_pt_lon,shape_pt_sequence, shape_dist_traveled
881A01,44.449608,1.433413,1,0
```

## 4.6 stop_times.txt

| Nom du champ | Obligatoire/ Facultatif | Description | Valeur pour la Région Occitanie |
| --- | --- | --- | --- |
| trip_id | Obligatoire | Définit un trajet | = trips.txt_trip_id |
| arrival_time | Obligatoire | Heure d'arrivée à un arrêt donné pour un trajet spécifique inclus dans un itinéraire | Heure de passage du Point d'arrêt dans le service [HH:MM] |
| departure_time | Obligatoire | Heure de départ depuis un arrêt donné pour un trajet spécifique inclus dans un itinéraire. | = arrival_time [HH:MM] |
| stop_id | Obligatoire | ID qui fait référence à stops.stop_id | = stops.txt_stops_id |
| stop_sequence | Obligatoire | Ordre des arrêts desservis lors d'un trajet particulier | Ordre du Point d'arrêt dans la course [1..999] |
| stop_headsign | Facultatif | Texte qui apparaît sur la signalétique indiquant aux usagers la destination du trajet. Si ce texte s'applique à l'intégralité du trajet, utilisez plutôt le champ trips.trip_headsign. | vide |
| pickup_type | Facultatif | Indique les possibilités de montée à bord. Les options suivantes sont acceptées : <ul><li>0 ou vide : les usagers peuvent monter à bord aux horaires standards.</li><li>1 : les usagers ne peuvent pas monter à bord.</li><li>2 : les usagers doivent téléphoner à l'agence pour pouvoir monter à bord.</li><li>3 : les usagers doivent contacter le conducteur pour pouvoir monter.</li></ul> | Champs à renseigner selon les valeurs renseignées dans le référentiel |
| drop_off_type | Facultatif | Indique les possibilités de descente du véhicule. Les options suivantes sont acceptées :<ul><li>0 ou vide : les usagers peuvent descendre aux horaires standards.</li><li>1 : les usagers ne peuvent pas descendre du véhicule.</li><li>2 : les usagers doivent téléphoner à l'agence pour pouvoir descendre du véhicule.</li><li>3 : les usagers doivent contacter le conducteur pour pouvoir descendre du véhicule.</li></ul> | Champs à renseigner selon les valeurs renseignées dans le référentiel |
| continuous_pickup | Facultatif | Indique si un usager peut monter librement à bord du véhicule de transport en commun à tout moment le long du parcours. Le parcours est décrit dans le fichier shapes.txt, entre l'heure stop_time et l'heure stop_time suivante du champ stop_sequence associé au trajet. Les options suivantes sont acceptées :<ul><li>0 : montée libre à tout moment le long du parcours.</li><li>1 ou vide : montée libre non autorisée le long du parcours.</li><li>2 : les usagers doivent téléphoner à l'agence pour pouvoir monter à bord librement à tout moment le long du parcours.</li><li>3 : les usagers doivent contacter le conducteur pour pouvoir monter à bord librement à tout moment le long du parcours. Le comportement par défaut de montée libre à tout moment le long du parcours, qui est défini dans le fichier stop_times.txt remplace tout comportement défini dans le fichier routes.txt</li></ul> | vide |
| continuous_drop_off | Facultatif | Indique si un usager peut descendre librement du véhicule en transport en commun à tout moment le long du parcours, comme décrit dans le fichier shapes.txt, entre l'heure stop_time et l'heure stop_time suivante du champ stop_sequence associé au trajet. <ul><li>0 : descente libre à tout moment le long du parcours.</li><li>1 ou vide : descente libre non autorisée le long du parcours.</li><li>2 : les usagers doivent téléphoner à l'agence pour pouvoir descendre librement à tout moment le long du parcours.</li><li>3 : les usagers doivent contacter le conducteur pour pouvoir descendre librement à tout moment le long du parcours. Le comportement par défaut de descente libre à tout moment le long du parcours, qui est défini dans le fichier stop_times.txt remplace tout comportement défini dans le fichier routes.txt</li></ul> | Vide |
| shape_dist_traveled | Facultatif | Indique la distance réelle parcourue le long du tracé donné entre le premier arrêt et l'arrêt spécifié dans cet enregistrement._ | Km en décimal positif issu de l'itinéraire ou pattern de tracé dans le référentiel |
| timepoint | Facultatif | Indique si les heures d'arrivée et de départ spécifiées pour un arrêt sont strictement respectées par le véhicule, ou s'il s'agit plutôt d'heures approximatives et/ou interpolées. Ce champ permet au producteur d'un ensemble de données GTFS de fournir des heures d'arrêt interpolées, tout en indiquant si les heures sont approximatives. Les options suivantes sont acceptées : <ul><li>0 : les horaires sont considérés comme approximatifs.</li><li>1 ou vide : les horaires sont considérés comme exacts.</li></ul> | 0 |

Exemple de fichier attendu :

```
trip_id,arrival_time,departure_time,stop_id,stop_sequence,stop_headsign,pickup_type,drop_off_type,shape_dist_traveled,timepoint
881-A-09:35,06:40:00,06:40:00,4600804,1,,0,0,,,1.8,0
```

## 4.7 stops.txt

Il existe une option permettant de faire l'association d'un Point d'arrêt physique avec un autre Point d'arrêt :

| Nom du champ | Obligatoire/ Facultatif | Description | Valeur pour la Région Occitanie |
| --- | --- | --- | --- |
| stop_id | Obligatoire | Identifie un arrêt, une station ou une entrée de station | <ul><li>Point d'arrêt Physique = préfixe avec code SRM [01..99]-Code arrêt sur 5 chiffres [00001..99999]</li><li>Parent_station : préfixe avec code SRM [01..99], puis avec lettre "S" + Code arrêt sur 5 chiffres [00001..99999]</li></ul> |
| stop_code | Facultatif | Texte court ou numéro identifiant l'emplacement pour les usagers. | Si le Point d'arrêt est à côté d'une gare , injecter le code UIC SNCF de la gare Ne concerne que les arrêts physiques. Champ vide pour les stations |
| stop_name | Obligatoire | Nom de l'emplacement. Utilisez un nom compréhensible à la fois pour les habitants de la région et pour les touristes. Lorsque l'emplacement est une zone d'embarquement (avec la valeur location_type=4), incluez le nom de la zone (tel qu'il est indiqué par l'agence) dans le champ stop_name. Il peut s'agir simplement d'une lettre (comme dans certaines gares européennes) ou d'un texte de type "zone d'accès aménagée pour les fauteuils roulants" (comme dans le métro de New York) ou "accès aux voitures avant" (RER de Paris). Obligatoire sous certaines conditions :<ul><li>Ce champ est obligatoire pour les emplacements qui sont des arrêts (location_type=0), des stations (location_type=1) ou des entrées/sorties (location_type=2).</li><li>Il est facultatif pour les emplacements qui sont des intersections génériques (location_type=3) ou des zones d'embarquement (location_type=4). | Nom de commune – Nom du PA</li></ul> |
| stop_desc | Facultatif | Description de l'emplacement. Les informations fournies doivent être utiles et de qualité. Ne vous contentez pas de répéter le nom de l'emplacement. | <ul><li>si agency_id = « 1xx » (LR) alors stop_code = « arrêt commercial »</li><li>si agency_id = « 2xx » (SATPS) alors stop_code = « arrêt scolaire »</li><li>Champ renseigné uniquement pour les arrêts physiques.</li><li>Vide pour les stations</li></ul> |
| stop_lat | Obligatoire | Latitude de l'emplacement._ | Y du Point d'arrêt en WGS84 |
| stop_lon | Obligatoire | Longitude de l'emplacement._ | X du Point d'arrêt en WGS84 |
| zone_id | Obligatoire sous conditions | Définit la zone tarifaire d'un arrêt. Ce champ est obligatoire si vous souhaitez fournir des informations tarifaires dans un fichier [fare_rules.txt](https://developers.google.com/transit/gtfs/reference/#fare_rulestxt) (Obligatoire si origin_id ou destination_id utilisé dans fare_rules.txt). Autrement, il est facultatif. | <ul><li>Pour le SRM 31 : <ul><li>13101 pour les pda en zone 1</li><li>13102 pour les pda en zone 2</li></ul><li>Autres SRM : vide</li></ul> |
| stop_url | Facultatif | URL d'une page Web qui décrit l'emplacement. | Vide |
| location_type | Facultatif | Type d'emplacement : <ul><li>0 ou vide : arrêt ou quai (lieu où les usagers montent dans un véhicule de transport en commun ou en descendent). Le terme "quai" est utilisé lorsque cette valeur est définie au sein d'un champ parent_station.</li><li>1 : station (zone ou structure physique comprenant un ou plusieurs quais)</li><li>2 : entrée ou sortie (lieu où les usagers peuvent entrer dans une station depuis la rue ou en sortir). Si une entrée/sortie appartient à plusieurs stations, tous les chemins correspondants sont indiqués, et le fournisseur de données doit désigner une station en tant que station principale (parente).</li><li>3 : intersection générique (un emplacement dans une station qui ne correspond à aucune autre valeur location_type). Les intersections génériques permettent de relier les chemins définis dans le fichier pathways.txt.</li><li>4 : Zone d'embarquement (un emplacement spécifique sur un quai où les usagers peuvent monter à bord d'un véhicule ou en descendre).</li></ul> | <ul><li>Point d'arrêt physique = 0</li><li>Parent Station = 1</li></ul>En contexte région, les location_type 2, 3, 4 n'existent pas à ce jour. |
| parent_station | Obligatoire sous conditions | spécifie la hiérarchie entre les différents emplacements définis dans le fichier stops.txt. Contient l'ID de l'emplacement parent, comme suit :<ul><li>Arrêt/quai  (location_type=0) : le champ parent_station contient l'ID d'une station.</li><li>Station (location_type=1) : ce champ doit être vide.</li><li>Entrée/sortie (location_type=2) ou intersection générique(location_type=3) : le champ parent_station contient l'ID d'une station (location_type=1).</li><li>zone d'embarquement  (location_type=4) : le champ parent_station contient l'ID d'un quai.</li></ul> Obligatoire sous certaines conditions :<ul><li>Ce champ est **obligatoire** pour les emplacements qui sont des entrées (location_type=2), des intersections génériques (location_type=3) ou des zones d'embarquement (location_type=4).</li><li>Il est facultatif pour les arrêts/quais (location_type=0).</li><li>Il est interdit pour les stations (location_type=1).</li></ul> | <ul><li>Point d'arrêt physique = code du parent station associée</li><li>Parent Station = vide</li></ul> |
| stop_timezone | Facultatif | Fuseau horaire de l'emplacement | vide |
| wheelchair_boarding | Facultatif | Indique si l'emplacement est aménagé pour les usagers en fauteuil roulant. Les options suivantes sont acceptées : <ol><li>Pour les arrêts sans parents :</li><ul><li>0 ou vide : aucune information n'est disponible concernant l'accessibilité de l'arrêt.</li><li>1 : certains véhicules à cet arrêt peuvent accueillir un usager en fauteuil roulant.</li><li>2 : les usagers en fauteuil roulant ne peuvent pas monter à bord des véhicules à cet arrêt.</li></ul><li>Pour un arrêt qui fait partie d'une station :</li><ul><li>0 ou vide : l'arrêt hérite du comportement wheelchair_boarding de la station parente, s'il est renseigné.</li><li>1 : des voies permettent d'accéder en fauteuil roulant à l'arrêt ou au quai en question depuis l'extérieur de la station.</li><li>2 : aucune voie ne permet d'accéder en fauteuil roulant à l'arrêt ou au quai en question depuis l'extérieur de la station.</li></ul><li>Pour les entrées/sorties de station :</li><ul><li>0 ou vide : l'entrée de la station hérite du comportement wheelchair_boarding de la station principale, s'il est renseigné.</li><li>1 : l'entrée de la station est accessible en fauteuil roulant.</li><li>2 : aucune voie accessible en fauteuil roulant ne relie l'entrée de la station aux arrêts/quais.</li></ul></ol> | <ul><li>Pour les arrêts avec la valeur location_type = 0 : Par défaut mettre à 0</li><li>Si l'information existe dans le référentiel que l'arrêt est PMR, alors mettre à 1</li><li>Si l'information existe dans le référentiel que l'arrêt n'est pas PMR alors mettre à 2</li><li>Pour les parents_station (location_type=1) : forcé à "0"</li></ul> |
| level_id | Facultatif | Étage auquel l'emplacement se trouve. | vide |
| platform_code | Facultatif | Identifiant de quai pour un arrêt de type quai (lorsque l'arrêt se trouve dans une station). Il ne doit s'agir que de l'identifiant de la plateforme (par exemple, G ou 3). N'ajoutez pas de mots comme "quai" ou "voie", ou l'équivalent dans la langue du flux. | vide |

Exemple sortie attendue :

```
stop_id,stop_code,stop_name,stop_desc,stop_lat,stop_lon,zone_id,stop_url,location_type,parent_station,stop_timezone,wheelchair_boarding
46S00370,,"LALBENQUE - Place de la bascule","",0.0,0.0,,,1,,,0
4600370,,"LALBENQUE - Place de la bascule","",0.0,0.0,,,0,S4600370,,1
```

## 4.8  trips.txt

| Nom du champ | Obligatoire/ Facultatif | Description | Valeur pour la Région Occitanie |
| --- | --- | --- | --- |
| route_id | Obligatoire | Définit un itinéraire | = routes.txt_route_id |
| service_id | Obligatoire | Définit les dates auxquelles le service est disponible pour un ou plusieurs itinéraires. | = calendar.txt_service_id |
| trip_id | Obligatoire | Définit un trajet. | = valeur d'unicité arbitraire sur n caractères |
| trip_headsign | Facultatif | Texte qui apparaît sur la signalétique indiquant aux usagers la destination du trajet. | Valeur publique = Commune d'arrivée - dernier arrêt <br />Pour INETUM P3 (non public)  = Nom Commune départ - Nom Commune arrivée de la course |
| trip_short_name | Facultatif | Texte affiché qui permet aux usagers d'identifier le trajet (par exemple, les numéros de train pour les trajets en train de banlieue). | Concaténation de :<br/> **Route_short_name-direction_id+numero itineraire-stops_time_departure_time-numéro d'incrément**.<br/> Le numéro d'itinéraire alphanumérique sera identique pour chaque enchainement ordonné de point d'arrêt physiques strictement identique.<br/> Il sera externe au gtfs, produit à partir d'un logiciel métier tiers.<br/> En prenant departure-time du stop_sequence = 1.<br/> Avec mapping de la valeur de direction_id avec 0=A et 1=R. A signifie sens Aller, R signifie sens Retour.<br/> Si plusieurs valeurs de trip_short_name forgée après cette concaténation apparaissent comme identiques, ajout d'un incrément décimal sur 1 chiffre de 1 à 9. L'incrémenté est généré arbitrairement. <br/> Pour les numéros relatifs au SATPS, même logique, mais uniquement avec numéro de service sur 7 digits (2 pour le préfixe lié au SRM et 5 pour le numéro d'itinéraire) et code itinéraire "A01, R03, etc." et incrément |
| direction_id | Facultatif | Indique la direction du trajet. Ce champ n'est pas utilisé pour les itinéraires, mais il permet de distinguer les trajets en fonction de leur direction lors de la publication des horaires. Les options suivantes sont acceptées : 0 : trajet dans un sens (trajet aller, par exemple). 1 : trajet dans le sens opposé (trajet retour, par exemple). | Sens itinéraire : Aller =0 / Retour =1 |
| block_id | Facultatif | Identifie le bloc auquel appartient le trajet. Un bloc comprend un seul trajet ou de nombreux trajets séquentiels effectués par le même véhicule. Les trajets sont regroupés dans un bloc en fonction de journées de service partagées et du champ block_id. Un champ block_id peut inclure des trajets associés à plusieurs journées de service, qui constituent alors des blocs distincts. | Vide |
| shape_id | Obligatoire | Définit une forme géospatiale décrivant le parcours du véhicule lors d'un trajet. | = trips.txt_shapes_id |
| wheelchair_accessible | Facultatif | Indique si le trajet spécifié est aménagé pour les usagers en fauteuil roulant. Les options suivantes sont acceptées :<ul><li> 0 ou vide : aucune information disponible concernant les aménagements pour usagers en fauteuil roulant pour le trajet.</li><li> 1 : le véhicule utilisé pour ce trajet peut accueillir au moins un usager en fauteuil roulant.</li><li> 2 : le véhicule utilisé pour ce trajet ne peut accueillir aucun usager en fauteuil roulant.</li><li> | Par défaut mettre à 0 [Note pour usage futur : Si on a l'information de block_id, alors on devrait savoir que le véhicule est concerné et donc pouvoir mettre 1 ou 2] |
| bikes_allowed | Facultatif | Indique si les vélos sont autorisés pour le trajet spécifié. Les options suivantes sont acceptées :<ul><li> 0 ou vide : aucune information disponible concernant les aménagements pour vélos pour le trajet.</li><li> 1 : le véhicule utilisé pour ce trajet peut accueillir au moins un vélo.</li><li> 2 : le véhicule utilisé pour ce trajet ne peut accueillir aucun vélo.</li><li> | Par défaut mettre à 0 |

Exemple sortie attendue :

```
route_id,service_id,trip_id,trip_headsign,trip_short_name,direction_id,block_id,shape_id,wheelchair_accessible,bikes_allowed
881,5,xxxxxxxx,"Varaire - Cahors",,0,, 881-A01-09:35,0,0
881,6,xxxxxxxx, "Varaire - Cahors",,0,, 881-A01-09:35-1,0,0
881,6,xxxxxxxx, " Cahors - Varaire",,0,, 881-R03-15:22,0,0
```
Pour SATPS : 
```
route_id,service_id,trip_id,trip_headsign,trip_short_name,direction_id,block_id,shape_id,wheelchair_accessible,bikes_allowed
4800121,5,xxxxxxxx,"LAJO - Le Malzieu - APPROCHE",,0,, 4800121-A01-06:40,0,0
ou si plusieurs courses de cet itinéraire à la même heure de départ:
4800121,5,xxxxxxxx,"LAJO - Le Malzieu - APPROCHE",,0,, 4800121-A01-06:40-1,0,0
```
## 4.9 fare_attributes.txt

| Nom du champ | Obligatoire/ Facultatif | Description | Valeur pour la Région Occitanie |
| --- | --- | --- | --- |
| fare_id | Obligatoire | Identifie une classe tarifaire | Codifié en alphanumérique. <br/> type de titre_public-cible. <br/> Ex : TU_1_TP =  _Ticket Unitaire vendu à l'unité tout public_ <ul><ol>**Valeurs de type de titre :** <ul><li>TU : Ticket Unitaire</li><li>C10 : Carnet de 10 TU</li><li>PJ : Pass Journée</li><li>PH : Pass Hebdomadaire</li><li>ABOM : Abonnement mensuel</li><li>ABOA : Abonnement Annuel</li></ul> </ol><ol>**Valeurs de public-cible :** <ul><li>TP : Tout public</li><li>J : Jeunes</li><li>ADS : Ayant Droit Social</li><li>A définir</li><li></li></ul> </ol></ul> |
| price | Obligatoire | Tarif du titre de transport dans la devise spécifiée dans le champ currency_type. | Nombre à décimal non négatif correspondant au montant du titreEn contexte Région le prix est exprimé en TTC |
| currency_type | Obligatoire | Devise utilisée pour régler le titre de transport. | EUR |
| payment_method | Obligatoire | Indique à quel moment le titre de transport doit être réglé.<br>/ Les options suivantes sont acceptées :<ul><li>0 : les usagers achètent le titre de transport lorsqu'ils montent à bord.</li><li>1 : les usagers doivent acheter le titre de transport avant de monter à bord.</li></ul> | <ul><li>0 : Pour les titre Unitaire</li><li>1 : Pour les autres titres</li></ul> |
| transfers | Obligatoire | Spécifie le nombre de correspondances autorisées pour ce tarif. Contrairement aux autres champs obligatoires, ce champ spécifique peut rester vide. Les options suivantes sont acceptées :<ul><li>0 : aucune correspondance n'est autorisée pour ce tarif.</li><li>1 : une seule correspondance est autorisée.</li><li>2 : deux correspondances sont autorisées.</li><li>Champ vide : le nombre de correspondances autorisées est illimité.</li></ul> | Vide car illimité |
| agency_id | Obligatoire | Identifie l'agence qui définit le tarif. Ce champ est obligatoire si le fichier agency.txt des ensembles de données comprend plusieurs agences. Autrement, il est facultatif._ | = agency.txt_agency_id |
| transfer_duration | Facultatif | Durée, en secondes, avant l'expiration d'une correspondance. Si transfers=0, ce champ peut servir à indiquer la durée de validité d'un titre de transport. Il est également possible de laisser ce champ vide._ | Tu : 7200 Autres titres : vide |

Exemple sortie attendue :

```
fare_id,price,currency_type,payment_method,transfers,agency_id,transfer_duration
165_C10,15,EUR,0,,165,7200
130_ABOM,40,EUR,130,,1,
```

## 4.10 fare_rules.txt

| Nom du champ | Obligatoire/ Facultatif | Description | Valeur pour la Région Occitanie |
| --- | --- | --- | --- |
| fare_id | Obligatoire | Identifie une classe tarifaire | = fare_attributes.fare_id |
| route_id | Obligatoire | Identifie un itinéraire associé à la classe tarifaire. S'il existe plusieurs itinéraires présentant les mêmes attributs de tarif, créez un enregistrement dans le fichier fare_rules.txt pour chaque itinéraire. Par exemple, si la classe tarifaire "b" est valide sur les itinéraires "TSW" et "TSE", le fichier fare_rules.txt contiendra ces lignes pour la classe tarifaire : fare_id,route_id b,TSW__b,TSE_ | = routes.route_id |
| origin_id | | Identifie une zone de provenance. Si une classe tarifaire comprend plusieurs zones de provenance, créez alors un enregistrement dans le fichier fare_rules.txt pour chaque champ origin_id.Si, par exemple, la classe tarifaire "b" est valide pour tous les trajets en provenance de la zone "2" ou "8", le fichier fare_rules.txt contiendra ces lignes pour la classe tarifaire : __fare_id,...,origin_id__ b,...,2__b,...,8_ | = stops.zone_id |
| destination_id | | Identifie une zone de destination. Si une classe tarifaire comprend plusieurs zones de destination, créez alors un enregistrement dans le fichier fare_rules.txt pour chaque champ destination_id.Par exemple, vous pouvez utiliser un champ origin_id avec un champ destination_id pour préciser que la classe tarifaire "b" est valable pour les trajets entre les zones 3 et 4, et pour les trajets entre les zones 3 et 5. Dans ce cas, le fichier fare_rules.txt contiendra les enregistrements suivants pour la classe tarifaire : __fare_id,...,origin_id,destination_id__ b,...,3,4__b,...,3,5_ | = stops.zone_id |
| contains_id | Facultatif | Identifie les zones que l'usager traverse pour une classe tarifaire donnée. Dans certains systèmes, la classe tarifaire est calculée selon cette information. Si, par exemple, la classe tarifaire "c" est associée à tous les trajets de l'itinéraire GRT qui traverse les zones 5, 6 et 7, le fichier fare_rules.txt contiendra ces lignes : __fare_id,route_id,...,contains_id__ c,GRT,...,5 __c,GRT,...,6__ c,GRT,...,7__Étant donné que toutes les zones contains_id doivent avoir une correspondance afin que le tarif soit appliqué, un itinéraire qui traverse les zones 5 et 6, sans passer par la zone 7, ne sera pas associé à la classe tarifaire "c". Pour en savoir plus, consultez la page https://code.google.com/p/googletransitdatafeed/wiki/FareExamples dans le wiki de projet GoogleTransitDataFeed._ | Vide |

Exemple sortie attendue :

```
fare_id,route_id,origin_id,destination_id
Ticket 1 trajet »,906,,
Ticket 1 trajet »,511,,
abonnement 1 zone »,318,311,311
abonnement 1 zone »,318,312,312
abonnement 2 zones »,318,311,312
abonnement 2 zones »,318,312,311
```

## 4.11 transfers.txt

| Nom du champ   | Obligatoire/   Facultatif   | Description   | Valeur pour la Région Occitanie   |
| --- | --- | --- | --- |
| from_stop_id | obligatoire | Identifie l'arrêt ou la station de départ pour une liaison entre deux itinéraires. Si ce champ fait référence à une station, la règle de correspondance s'applique à tous ses arrêts enfants. | stops.txt_stop_id |
| to_stop_id | obligatoire | Identifie l'arrêt ou la station d'arrivée pour une liaison entre deux itinéraires. Si ce champ fait référence à une station, la règle de correspondance s'applique à tous ses arrêts enfants. | stops.txt_stop_id |
| from_route_id [note : champs d'extension du GTFS de base] | facultatif | Si la valeur from_route_id est définie, la correspondance ne s'applique qu'au trajet à l'arrivée associé à l'identifiant d'itinéraire concerné, à l'arrêt défini par le champ from_stop_id. | routes.txt_routes_id |
| to_route_id [note : champs d'extension du GTFS de base] | facultatif | Si la valeur to_route_id est définie, la correspondance ne s'applique qu'au trajet au départ associé à l'identifiant d'itinéraire concerné, à l'arrêt défini par le champ to_stop_id._ | routes.txt_routes_id |
| transfer_type | obligatoire | Indique le type de correspondance pour la paire (from_stop_id, to_stop_id) spécifiée. Les options suivantes sont acceptées :<ul><li>0 ou vide : point de correspondance recommandé entre deux itinéraires.</li><li>1 : point de correspondance temporisé entre deux itinéraires. Le véhicule qui part doit attendre celui qui arrive et laisser suffisamment de temps pour que les usagers puissent prendre la correspondance.</li><li>2 : correspondance nécessitant une durée minimale entre l'heure d'arrivée et l'heure de départ. Spécifiez la durée en question dans le champ min_transfer_time.</li><li>3 : aucune correspondance ne peut être assurée à cet emplacement. | En contexte Région actuel, valeur à 0 ou 3. Les valeurs 1 ou 2 ne seront pas utilisées |
| min_transfer_time | facultatif | Délai (en secondes) devant être accordé pour permettre une correspondance entre deux itinéraires aux arrêts spécifiés. La valeur du champ min_transfer_time doit être suffisante pour permettre à un usager standard de parcourir la distance qui sépare les deux arrêts, et prévoir une marge pour tenir compte des variations éventuelles des horaires prévus. | Pour l'instant valeur à VIDE |

Exemple sortie attendue :

```
from_stop_id,to_stop_id,from_route_id,to_route_id,transfer_type,min_transfer_time
S04347,S04347,555,,0,
S01135,S01135,,,3,
```

Note : les champs d'extension du GTFS de base _from_trip_id et to_trip_id_ sont également possibles dans _transfert.txt.

En contexte Région actuel le besoin d'usage de ces champs n'est pas identifié.