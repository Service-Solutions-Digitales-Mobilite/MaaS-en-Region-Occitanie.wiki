Jeux de données collecté depuis transport.data.gouv.fr 

Date collecte et analyse : **le 25 avril 2023**

# 1. Synthèse 

|  | Nb de Lignes (routes) | Nb de PA | Nb de courses (trips)
-- | --: | --: | --:
Σ | 765 | 19 242 | 121 170
Σ 4big | 424 | 9 790 | 95 397
% 4big | 57,37% | 53,89% | 81,64%

# 2. Détails

inapp liO | liens   transport.data.gouv.fr | Secteurs | Nom   commercial | AOMU | Tx   dispo. | RT   publié | payload | Nb de   route | Nb de   PA | Nb   trips | agency.agency_id | agency.agency_name | routes.route_type | routes.route_color | route_text_color | shapes.txt | stops.txt | Autres   remarques
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
oui | https://transport.data.gouv.fr/datasets/offre-de-transport-du-reseau-tango-de-nimes-metropole-gtfs-gtfs-rt | 30 - Gard | TANGO | CA de Nîmes Métropole | 100 | gtfs-rt | 5,5 Mo | 85 | 1 142 | 40 538 | non fourni | TANGO | Oui | Non | Non | Non : tracés en ligne droite   seulement | espaces avant stop_lat,stop_lon,   pb ? | Beaucoup d'erreurs GTFS-RT
oui | https://transport.data.gouv.fr/datasets/tisseo-offre-de-transport-gtfs | 31 - Haute-Garonne | TISSEO | SM des transports en commun de   l'agglomération toulousaine | 92,2 | Non | 12,5 Mo | 117 | 5 505 | 32 961 | network:1 | Tisséo | Oui | Oui, toutes | Oui | Oui |   |  
oui | https://transport.data.gouv.fr/datasets/offre-de-transport-de-montpellier-mediterranee-metropole-tam-gtfs | 34 - Hérault | TAM | Montpellier Méditerranée   Métropole | 99,9 | gtfs-rt | 1,93 Mo | 46 | 2 008 | 15 978 | 1 | "TAM" | Oui | Oui, sauf exception | Oui, sauf exception | Non |   |  
oui | https://transport.data.gouv.fr/datasets/gtfs-sankeo | 66 - Pyrénées-Orientales | SANKEO | CU Perpignan Méditerranée   Métropole | 100 | gtfs-rt | 988 Ko | 176 | 1 135 | 5 920 | 1 | Sankéo | Oui | couleur unique | Oui, sauf exception | Non : fichier vide |   |  
non | https://transport.data.gouv.fr/datasets/arrets-horaires-et-parcours-theoriques-du-reseau-de-transports-beemob-beziers-mediterranee | 34 - Hérault | BeeMob | CA de Béziers-Méditerranée | 100 | Non | 1,28 Mo | 26 | 637 | 5 749 | 1 | beeMob | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/reseau-bus-sete-agglopole-mobilite | 34 - Hérault | SAM | CA Sète Agglopôle   Méditerranée | 100 | gtfs-rt | 419 Ko | 23 | 820 | 3 441 | 1 | Keolis Bassin de Thau | Oui | Oui | Oui | Non |   |  
non | https://transport.data.gouv.fr/datasets/transport-du-reseau-urbain-agglobus-et-de-transports-scolaires-gtfs | 12 - Aveyron | Agglobus | CA Rodez Agglomération | 100 | Non | 319 Ko | 46 | 412 | 3 073 | 1 | SATAR | Oui | LR : oui; SATPS : non | Non | Non | pas de parent_station | guillements dans tous les champs,   SATPS+LR
non | https://transport.data.gouv.fr/datasets/offre-de-transports-du-grand-albigeois-gtfs | 81 - Tarn | Grand-Albigeois | CA de l'Albigeois (C2A) | 100 | Non | 345 Ko | 11 | 577 | 1 948 | 1 | Grand Albigeois | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/rtca-gtfs | 11 - Aude | RTCA | CA Carcassonne Agglo | 100 | Non | 1,42 Mo | 25 | 986 | 1 276 | 1 | RTCA | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/arrets-de-bus-communaute-dagglomeration-le-grand-narbonne-2 | 11 - Aude | Grand Narbonne | CA Le Grand Narbonne | 91,3 | Non | 237 Ko | 76 | 1 130 | 1 263 | TAN | Keolis NArbonne | Oui | Oui | Oui | Non |   |  
non | https://transport.data.gouv.fr/datasets/gtfs-de-la-societe-de-transport-urbain-du-grand-montauban-semtm | 82 - Tarn-et-Garonne | SEMTM | CA Grand Montauban | 100 | Non | 228 Ko | 8 | 486 | 670 | non fourni | SEMTM | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/offre-de-transport-du-reseau-libellus-gtfs | 81 - Tarn | Libellus | CA de Castres Mazamet | 99,9 | Non | 595 Ko | 11 | 546 | 667 | non fourni | Transports publics Libellus | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/horaires-theoriques-du-reseau-figeac-le-bus-gtfs | 46 - Lot | Figeac - le bus | Commune de Figeac | 99,9 | gtfs-rt | 108 Ko | 11 | 176 | 636 | non fourni | Cars Delbos | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/horaires-theoriques-et-temps-reel-du-reseau-ntecc-ales-gtfs-gtfs-rt | 30 - Gard | ALESY | SM transports publics du bassin   d'Alès | 99,9 | gtfs-rt | 188 Ko | 12 | 535 | 605 | non fourni | ville d'Alès | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/donnees-gtfs-du-reseau-de-transports-public-du-grand-cahors | 46 - Lot | EVIDENCE | CA du Grand Cahors | 100 | Non | 237 Ko | 13 | 179 | 534 | 10189408 | Évidence Grand Cahors | Oui | Oui | Oui | Oui | pas de parent_station | trips.service_id = jours de   roulage codé en anglais avec abréviations
non | https://transport.data.gouv.fr/datasets/horaires-theoriques-et-temps-reel-du-reseau-alliance-auch-gtfs-gtfs-rt | 32 - Gers | Alliance | CA Grand Auch Coeur de   Gascogne | 100 | gtfs-rt | 157 Ko | 8 | 293 | 484 | non fourni | Alliance | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/offre-transport-en-commun-du-reseau-transpor-gtfs | 34 - Hérault | Transp'Or | CA du Pays de l'Or | 99,9 | Non | 97 Ko | 9 | 338 | 251 | TRANSPOR | Transp'Or | Oui | Oui | Oui | Oui |   | trips.service_id = jours de   roulage en clair; fichiers fare_; autres     fichiers non normés
non | https://transport.data.gouv.fr/datasets/horaires-theoriques-et-temps-reel-du-reseau-transports-urbains-mendois-mende-gtfs-gtfs-rt | 48 - Lozère | TUM | Commune de Mende | 100 | gtfs-rt | 408 Ko | 3 | 119 | 241 | non fourni | TUM | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/gtfs-du-reseau-capbus-en-lien-avec-le-temps-reel-zenbus | 34 - Hérault | Cap'Bus | CA Hérault-Méditerranée | 100 | gtfs-rt | 122 Ko | 6 | 221 | 178 | non fourni | Carpostal Agde | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/reseau-lagglo-bus-de-lagglo-foix-varilhes | 09 - Ariège | l'agglo-bus | CA Pays Foix-Varilhes | 100 | Non | 34 Ko | 5 | 212 | 175 | "FOIX URBAIN" | "Foix Urbain" | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/offre-de-transports-du-grand-albigeois-gtfs | 81 - Tarn | Grand-Albigeois | CA de l'Albigeois (C2A) | 100 | Non | 13 Ko | 3 | 57 | 110 | 5 | Grand Albigeois_Navettes | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/offre-de-transports-du-grand-albigeois-gtfs | 81 - Tarn | Grand-Albigeois | CA de l'Albigeois (C2A) | 100 | Non | 110 Ko | 17 | 404 | 106 | 4 | Grand Albigeois_Périurbain | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/transport-urbain-du-bassin | 12 - Aveyron | TUB | CC Decazeville Communauté | 100 | Non | 34 Ko | 2 | 248 | 44 | TUB | "Transports Urbains du   Bassin" | Oui | Oui | Oui | Oui |   |  
non | https://transport.data.gouv.fr/datasets/horaires-theoriques-et-temps-reel-du-reseau-tarbes-lourdes-tlp-mobilites-gtfs-gtfs-rt | 65 - Hautes-Pyrénées | TLP | CA Tarbes Lourdes Pyrénées | 99,99 | gtfs-rt | 936 Ko | 26 | 1076 | 4322 | tlp | tlp | Oui | Oui | pas toutes | Oui |   |  



