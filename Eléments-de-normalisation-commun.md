Afin de garantir la cohérence des données entre les référentiels de réseau, il semble indispensable de normaliser certaines données, ce qui facilitera par ailleurs l'agrégation régionale des réseaux (en GTFS dans un premier temps).

On expose ainsi ces sujets ici.

# 1. Agency_id & agency_name

Les valeurs dites "actuelles" sont celles présentent dans les gtfs disponibles en Opendata.

Principe de normalisation : 

L'agency_id est forgé à partir du code [ISO 3166-2:FR](https://www.iso.org/obp/ui/#iso:code:3166:FR) des Régions, puis d'un code de la Collectivité AO concernée.

Il ne semble pas exister de norme pour codifier les EPCI de manière simple comme avec la norme ISO 3166-2 pour les niveaux supérieurs.
Il serait souhaitable de coder les AO sur une chaine de caractère de longueur constante, 3 ou 4 caractères. La valeur ``agency_id`` n'est jamais exposé au public.

La valeur ``agency_name`` est exposé au public, il semble logique d'injecter dans ce champ de nom commercial des réseaux.

Le caractère séparateur entre le code ISO et le code AO est le double point.

## 1.1 AOMU

Secteurs | AOMU | actuels agency_id | actuel agency_name | proposition agency_id | proposition agency_name
-- | -- | -- | -- | -- | --
09 - Ariège | CA Pays Foix-Varilhes | "FOIX URBAIN" | "Foix Urbain" | FR-OCC:PFV | L'Agglo-bus
11 - Aude | CA Carcassonne Agglo | 1 | RTCA | FR-OCC:CAAG | RTCA
11 - Aude | CA Le Grand Narbonne | TAN | Keolis NArbonne | FR-OCC:GDNA | Citibus
12 - Aveyron | CA Rodez Agglomération | 1 | SATAR | FR-OCC:ROA | Agglobus
12 - Aveyron | CC Decazeville Communauté | TUB | "Transports Urbains du Bassin" | FR-OCC:DECO | TUB
30 - Gard | CA de Nîmes Métropole | non fourni | TANGO | FR-OCC:NIM | TANGO
30 - Gard | SM transports publics du bassin d'Alès | non fourni | ville d'Alès | FR-OCC:SMA | Ales'Y
30 - Gard | Communauté d'Agglomération du Gard Rhodanien | non fourni | non fourni | FR-OCC:CAGR | UGGO
31 -   Haute-Garonne | SM des transports en commun de l'agglomération toulousaine | network:1 | Tisséo | FR-OCC:TLS | Tisséo
32 - Gers | CA Grand Auch Coeur de Gascogne | non fourni | Alliance | FR-OCC:GACG | Alliance
34 - Hérault | Montpellier Méditerranée Métropole | 1 | "TAM" | FR-OCC:MMM | TAM
34 - Hérault | CA de Béziers-Méditerranée | 1 | beeMob | FR-OCC:BEME | beeMob
34 - Hérault | CA Sète Agglopôle Méditerranée | 01 | Keolis Bassin de Thau | FR-OCC:SAM | SAM
34 - Hérault | CA du Pays de l'Or | TRANSPOR | Transp'Or | FR-OCC:PAOR | Transp'Or
34 - Hérault | CA Hérault-Méditerranée | non fourni | Carpostal Agde | FR-OCC:HEME | CapBus
46 - Lot | Commune de Figeac | non fourni | Cars Delbos | FR-OCC:FIG | Le bus Figeac
46 - Lot | CA du Grand Cahors | 10189408 | Évidence Grand Cahors | FR-OCC:GDCA | Evidence
48 - Lozère | Commune de Mende | non fourni | TUM | FR-OCC:MEN | TUM
66 -   Pyrénées-Orientales | CU Perpignan Méditerranée Métropole | 1 | Sankéo | FR-OCC:PMM | Sankéo
81 - Tarn | CA de l'Albigeois (C2A) | 1 | Grand Albigeois | FR-OCC:C2A | libéA
81 - Tarn | CA de Castres Mazamet | non fourni | Transports publics Libellus | FR-OCC:CAMA | Libellus
81 - Tarn | CA de l'Albigeois (C2A) | 5 | Grand Albigeois_Navettes | FR-OCC:C2A | libéA
81 - Tarn | CA de l'Albigeois (C2A) | 4 | Grand Albigeois_Périurbain | FR-OCC:C2A | libéA
82 -   Tarn-et-Garonne | CA Grand Montauban | non fourni | SEMTM | FR-OCC:GDMO | TM

## 1.2 Réseaux voisins de l'Occitanie

On code également à partir de cette norme ISO, soit : 

Régions | Code
-- | --
PACA | FR-PAC:XXX
Nouvelle Aquitaine | FR-NAC:XXX
Auvergne-Rhône-Alpes | FR-ARA:XXX
Catalogne | ES-CT

## 1.3 Réseau liO




# 2. stops.zone_id

Certains réseaux disposent de zones qui doivent par conséquent être codifiées mais en conservant le zonage local tout en garantissant l'unicité des zones au niveau régional.

Proposition : 

On prend l'agency_id normalisé et on ajoute sur trois chiffres le codage des zones. Ainsi, si plusieurs réseaux ont une zone 1 et une zone 2, elles seront bien distinctes dans le plan de zonage commun en Région.
Le caractère séparateur est le double point.

Exemple : 

TISSEO : ``FR-OCC:TLS:001; FR-OCC:TLS:002``

Ales'Y : ``FR-OCC:SMA:001; FR-OCC:SMA:002; FR-OCC:SMA:003``

Le zéro n'est pas significatif.

L'identité et l'unicité des zones sont conservées.
