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
PACA | FR-PAC:XXXX
Nouvelle Aquitaine | FR-NAC:XXXX
Auvergne-Rhône-Alpes | FR-ARA:XXXX
Catalogne | ES-CT:XXXX

Ici XXXX permet de définir des entités sous-régionales (au sens agency, pas zone), chaque Région fournie sa nomenclature.
En l'absence d'entité sous-régionales, on code XXXX=0000

[point à valider : le codage des entités sous-régionales se fait-elle sur 3 caractères/digit ou quatres ?]

## 1.3 Réseau liO

Actuellement (08/2023) la Région Occitanie ne code pas ses agency_id selon la future norme commune.

La Région devra évoluer :  

agency_id liO actuel | agency_name | agency_id liO futur
-- | -- | --
109 | liO Occitanie 09 | FR-OCC:OCC:109
209 | liO Occitanie 09 TS | FR-OCC:OCC:209
111 | liO Occitanie 11 | FR-OCC:OCC:111
211 | liO Occitanie 11 TS | FR-OCC:OCC:211
212 | liO Occitanie 12 | FR-OCC:OCC:212
212 | liO Occitanie 12 TS | FR-OCC:OCC:212
130 | liO Occitanie 30 | FR-OCC:OCC:130
230 | liO Occitanie 30 TS | FR-OCC:OCC:230
131 | liO Occitanie 31 | FR-OCC:OCC:131
231 | liO Occitanie 31 TS | FR-OCC:OCC:231
132 | liO Occitanie 32 | FR-OCC:OCC:132
232 | liO Occitanie 32 TS | FR-OCC:OCC:232
134 | liO Occitanie 34 | FR-OCC:OCC:134
234 | liO Occitanie 34 TS | FR-OCC:OCC:234
146 | liO Occitanie 46 | FR-OCC:OCC:146
246 | liO Occitanie 46 TS | FR-OCC:OCC:246
148 | liO Occitanie 48 | FR-OCC:OCC:148
248 | liO Occitanie 48 TS | FR-OCC:OCC:248
165 | liO Occitanie 65 | FR-OCC:OCC:165
265 | liO Occitanie 65 TS | FR-OCC:OCC:265
166 | liO Occitanie 66 | FR-OCC:OCC:166
266 | liO Occitanie 66 TS | FR-OCC:OCC:266
181 | liO Occitanie 81 | FR-OCC:OCC:181
281 | liO Occitanie 81 TS | FR-OCC:OCC:281
n'existe pas | liO Occitanie 81 TAD | FR-OCC:OCC:381
182 | liO Occitanie 82 | FR-OCC:OCC:182
282 | liO Occitanie 82 TS | FR-OCC:OCC:282

***

TS = Transports Scolaires

TAD : Transport à la demande

* 1xx = sous-réseau de Ligne Régulières

* 2xx = sous réseau de SATPS

* 3xx = sous-réseau de TAD (pour usage futur)


# 2. stops.zone_id

## 2.1 Zones locales (urbaines/périurbaines)
Certains réseaux disposent de zones qui doivent par conséquent être codifiées mais en conservant le zonage local tout en garantissant l'unicité des zones au niveau régional.

Proposition : 

On prend l'agency_id normalisé et on ajoute sur trois chiffres le codage des zones. Ainsi, si plusieurs réseaux ont une zone 1 et une zone 2, elles seront bien distinctes dans le plan de zonage commun en Région.
Le caractère séparateur est le double point.

Exemple : 

Pour TISSEO : stops.zone_id = ``FR-OCC:TLS:001; FR-OCC:TLS:002``

Pour Ales'Y : stops.zone_id = ``FR-OCC:SMA:001; FR-OCC:SMA:002; FR-OCC:SMA:003``

Le zéro n'est pas significatif.

L'identité et l'unicité des zones sont conservées.

Par défaut en l'absence de zone local on code systématiquement stops.zone_id = ``FR-OCC-XXX-000``

## 2.2 Zone générique régionale

Si le besoin d'une zone générique hors zones locales est avéré, cette zone sera codée ainsi : 

stops.zone_id = ``FR-OCC:OCC:XXX:000``
