Afin de garantir la cohérence des données entre les référentiels de réseau, il semble indispensable de normaliser certaines données, ce qui facilitera par ailleurs l'agrégation régionale des réseaux (en GTFS dans un premier temps) et la transposition ultérieure vers NETEX.

On expose ainsi ces sujets ici.

# 1. Agency_id & agency_name

Les valeurs dites "actuelles" sont celles présentent dans les gtfs disponibles en Opendata.

Principe de normalisation : 

L'agency_id est forgé à partir du code [ISO 3166-2:FR](https://www.iso.org/obp/ui/#iso:code:3166:FR) des Régions, puis d'un code de la Collectivité AO concernée.

La codification ISO des EPCI ne semble pas exister.

Il existe la norme NF P 99-502 dont la dernière version serait celle de 2020. Cette norme est étroitement liée à l'écosystème des standards de billettique Français (au sens billettiques sur cartes porteuses Calypso). Cette norme attribue à chaque AO un code **NAO** (Numéro d'identification des Autorités Organisatrices de la mobilité et des bassins d'interopérabilité)  A noter que le CEREMA qui recence les AO en France n'utilise pas cette norme. 

A des fins de rétro-compatibilité on pourrait injecter dans l'agency_id les codes NAO des AO, comme le code 924 pour l'Occitanie ou 267 pour Adge par exemple. La norme contient le tableau complet des AO. 

Hormis cela il serait souhaitable de coder les AO sur une chaine de caractère de longueur constante de 4 caractères. La valeur ``agency_id`` n'est jamais exposé au public.

La valeur ``agency_name`` est au contraire exposée au public, il semble logique d'injecter dans ce champ de nom commercial des réseaux.

GTFS | NeTEx
-- | --
``agency_`` | ``OrganisationType:Authority`` <br /> ou <br /> ``OrganisationType:Operator`` <br /> Dans notre contexte une agency = Authority

Question :En l'absence d'usage général de NeTex, comment transmettre l'information du transporteur/exploitant (Operator) si cette information est nécessaire ? Voir en fin de chapitre pour les possibilités.

***
**Par principe le caractère séparateur entre éléments de codage des valeurs de champ est le double point vertical (code ASCII 58 en décimal ou 3A en hexadécimal.)**
***

## 1.1 Régions Françaises et étrangères

Régions | Code
-- | --
Occitanie | FR-OCC:XXX
PACA | FR-PAC:XXX
Nouvelle Aquitaine | FR-NAC:XXX
Auvergne-Rhône-Alpes | FR-ARA:XXX
Catalogne | ES-CT:XXX

Pour définir une Région en tant que telle, on code XXX soit avec, à nouveau le code régional normalisé, soit avec``000``.

Par exemple soit agency_id = ``FR-NAC:NAC``ou ``FR-NAC:000``. Le codage alphabétique semble plus lisible et non susceptible de mauvaise interprétation lors des opérations de traitement informatique.

Au sein d'une Région, en l'absence d'entité sous-régionales connues ou déclarées, le code agency_id reste codé en ``FR-ARA:ARA`` par exemple.

Si un codage sous-régional doit être porté dans le code, on ajoute 3 digits de ``001`` à ``999``.

Par exemple : agency_id = ``FR-OCC:OCC:130`` => sous entité 130 de la Région Occitanie.

A priori la Région Occitanie utilisera ce codage de sous-entité, voir plus bas.

On peut envisager de coder avec ``000`` toute les agency_id sans sous-entités, soit par exemple : ``FR-PAC:PAC:000``

## 1.2 AOMU

Les tableaux suivants portent une proposition de codage des AOMU sur 4 lettres.

### 1.2.1 AOMU en Région Occitanie

Secteurs | AOMU | actuels agency_id | actuel agency_name | proposition agency_id | proposition agency_name
-- | -- | -- | -- | -- | --
09 - Ariège | CA Pays Foix-Varilhes | "FOIX URBAIN" | "Foix Urbain" | FR-OCC:CPFV | L'Agglo-bus
11 - Aude | CA Carcassonne Agglo | 1 | RTCA | FR-OCC:CAAG | RTCA
11 - Aude | CA Le Grand Narbonne | TAN | Keolis NArbonne | FR-OCC:GDNA | Citibus
12 - Aveyron | CA Rodez Agglomération | 1 | SATAR | FR-OCC:ROAG | Agglobus
12 - Aveyron | CC Decazeville Communauté | TUB | "Transports Urbains du Bassin" | FR-OCC:DECO | TUB
30 - Gard | CA de Nîmes Métropole | non fourni | TANGO | FR-OCC:NIMM | TANGO
30 - Gard | SM transports publics du bassin d'Alès | non fourni | ville d'Alès | FR-OCC:SMTA | Ales'Y
30 - Gard | Communauté d'Agglomération du Gard Rhodanien | non fourni | non fourni | FR-OCC:CAGR | UGGO
31 - Haute-Garonne | SM des transports en commun de l'agglomération toulousaine | network:1 | Tisséo | FR-OCC:STLS | Tisséo
32 - Gers | CA Grand Auch Coeur de Gascogne | non fourni | Alliance | FR-OCC:GACG | Alliance
34 - Hérault | Montpellier Méditerranée Métropole | 1 | "TAM" | FR-OCC:MMME | TAM
34 - Hérault | CA de Béziers-Méditerranée | 1 | beeMob | FR-OCC:BEME | beeMob
34 - Hérault | CA Sète Agglopôle Méditerranée | 01 | Keolis Bassin de Thau | FR-OCC:CSAM | SAM
34 - Hérault | CA du Pays de l'Or | TRANSPOR | Transp'Or | FR-OCC:PAOR | Transp'Or
34 - Hérault | CA Hérault-Méditerranée | non fourni | Carpostal Agde | FR-OCC:HEME | CapBus
46 - Lot | Commune de Figeac | non fourni | Cars Delbos | FR-OCC:CFIG | Le bus Figeac
46 - Lot | CA du Grand Cahors | 10189408 | Évidence Grand Cahors | FR-OCC:GDCA | Evidence
48 - Lozère | Commune de Mende | non fourni | TUM | FR-OCC:CMEN | TUM
66 - Pyrénées-Orientales | CU Perpignan Méditerranée Métropole | 1 | Sankéo | FR-OCC:CPMM | Sankéo
81 - Tarn | CA de l'Albigeois (C2A) | 1 | Grand Albigeois | FR-OCC:CC2A | libéA
81 - Tarn | CA de Castres Mazamet | non fourni | Transports publics Libellus | FR-OCC:CAMA | Libellus
81 - Tarn | CA de l'Albigeois (C2A) | 5 | Grand Albigeois_Navettes | FR-OCC:CC2A | libéA
81 - Tarn | CA de l'Albigeois (C2A) | 4 | Grand Albigeois_Périurbain | FR-OCC:CC2A | libéA
82 - Tarn-et-Garonne | CA Grand Montauban | non fourni | SEMTM | FR-OCC:GDMO | TM

### 1.2.2 AOMU hors Région Occitanie

Il s'agit des AO dont une partie du territoire est sur l'Occitanie, ou strictement limitrophe.

Secteurs | AOMU | actuels agency_id | actuel agency_name | proposition agency_id | proposition agency_name | Spécificité
-- | -- | -- | -- | -- | -- | --
84 - Vaucluse | CA du Grand Avignon | 1 | CAA | FR-PAC:CAGA | Orizo | partie du territoire en Occitanie
13 - Bouches du Rhône | CA Arles-Crau-Camargue-Montagnette | 1 | ENVIA | FR-PAC:ACCM | Envia | terminus de LR liO
64 - Pyrénées Atlantiques | SM Pau Béarn Pyrénées mobilités | IDE_PlEsp1 | IDELIS (Pau) | FR-NAC:PBPM | Idelis | terminus de LR liO
40 - Landes  | CA Mont de Marsan Agglomération | nd | TMA | FR-NAC:MDMA | -- | terminus de LR liO
47 - Lot et Garonne | CA Agglomération d'Agen | Urbain | Urbain | FR-NAC:CAAG | Tempobus | terminus de LR liO
15 - Cantal | CA du Bassin d'Aurillac | AURILLAC:Operator:1 | STABUS | FR-ARA:CABA | -- | terminus de LR liO. gtfs dans le dataset ARA
43 - Haute-Loire | CA du Puy-en-Velay | PUY_EN_VELAY:Operator:1 | RTCA URBAIN MOBILITE EN VELAY | FR-ARA:CAPV | -- | terminus de LR liO. gtfs dans le dataset ARA

## 1.3 Réseau liO (Région Occitanie)

Actuellement (08/2023) la Région Occitanie ne code pas ses agency_id selon la future norme commune.

La Région devra évoluer selon ce tableau, avec un codage de sous-entités régionale comme exposé plus haut :  

agency_id liO actuel | agency_name | agency_id liO futur
-- | -- | --
000 | n'existe pas | FR-OCC:OCC:000  => correspond a tout le réseau liO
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

Codage actuel à abandonner : 
* TS = Transports Scolaires
* TAD : Transport à la demande

Futur codage : 

* 1xx = sous-réseau de Ligne Régulières

* 2xx = sous réseau de SATPS ou équivalent

* 3xx = sous-réseau de TAD (pour usage futur)

* 4xx = sous-réseau de Covoiturage (pour usage futur)

Et xx = numéro du département.

Par conséquent ``248`` signifie : sous entité géographique du 48, réseau scolaire.

Ce codage permet donc également d'embarquer dans l'agency_id les types de service pour la Région.

Le réseau du Grand Albigeois peut utiliser ce codage pour spécifier ses niveaux de service.

## 1.4 Sujet des exploitants

Le GTFS ne fait pas de différence entre Autority et Operator au sens Netex.

Si on convient que le codage des AO se fait tel que décrit dans ce chapitre, on peut imaginer le codage suivant : 
Prendre le code agency et ajouter la balise operator de la manière suivante : 

``agency_id`` = ``FR-OCC:CMEN:OperatorIs:Exploitant``

A noter par exemple que AURA code de la manière suivante dans son gtfs agrégé : 

``agency_id`` = ``ANNEMASSE:Operator:1``

A valider.



# 2. stops.zone_id

GTFS | NeTEx
-- | --
``stops.zone_id`` | ``Zone:TariffZone:``
``areas.area_id`` | 
n'existe pas | ``TopographicPlace:`` en Netex c'est une zone administrative, comme ``conurbation`` pour Groupement de commune

## 2.1 Zones locales (urbaines/périurbaines)
Certains réseaux disposent de zones qui doivent par conséquent être codifiées mais en conservant le zonage local tout en garantissant l'unicité des zones au niveau régional.

Proposition : 

On prend l'agency_id normalisé et on ajoute sur trois chiffres le codage des zones. Ainsi, si plusieurs réseaux ont une zone 1 et une zone 2, elles seront bien distinctes dans le plan de zonage commun en Région.
Le caractère séparateur est le double point.

Exemple : 

Pour TISSEO : stops.zone_id = ``FR-OCC:TLS:001; FR-OCC:TLS:002``

Pour Ales'Y : stops.zone_id = ``FR-OCC:SMA:001; FR-OCC:SMA:002; FR-OCC:SMA:003``

Le zéro n'est pas significatif, mais on écrit bien le numéro de zone sur 3 digits.

Avec cette méthode, l'identité et l'unicité des zones sont conservées.

Par défaut en l'absence de zone intra locale on code systématiquement avec trois zéro => stops.zone_id = ``FR-OCC-XXX-000``

Pour le réseau BeeMob, cela donne : stops.zone_id = ``FR-OCC:BEME:000``

## 2.2 Zone générique régionale

L'espace hors zones locales, considéré comme espace "Région" est codé ainsi : 

stops.zone_id = ``FR-OCC:OCC:000:000``

Si la Région estime nécessaire de coder des zones par départements, on code avec le numéro de département, soit :  

* stops.zone_id = ``FR-OCC:OCC:000:009``, pour l'Ariège

* stops.zone_id = ``FR-OCC:OCC:000:082``, pour le Tarn et Garonne

Pour des raisons de lisibilité, pour coder les zones sous-régionales on n'utilisera pas l'agency_id avec sous-entité déclarée, mais l'agency_id avec le code de sous-entité générique à ``000``.

Schéma explicatif du codage des zones : 
![Schéma du zonage](https://github.com/Service-Solutions-Digitales-Mobilite/MaaS-en-Region-Occitanie/assets/129402905/57d74559-f31c-4c24-bb2f-53c34d137f66)


# 3. Fare_attributes.fare_id

IL est possible de considérer le fare_id comme un identifiant unique brut, sans informations particulières porté par ce champ de donnée.

En contexte régional et en attendant (et pour faciliter) la généralisation de NETEX, du Compte Mobilité Standardisé et d'autres éléments de standardisation/normalisation on utilisera une Id enrichie afin de faciliter l'interopérabilité des titres.

Ci-dessous les principes candidats : 

Objet | Valeurs autorisées | Signification | Remarque
-- | -- | -- | --
Titre | U | Ticket unitaire |  
  | C | Carnet de ticket |  
  | J | Pass Journée |  
  | H | Pass hebdomadaire |  
  | M | Abonnement mensuel |  
  | A | Abonnement annuel |  
  | T | Tourisme | le périmètre de validité est déterminé dans les acceptations à la   validation par réseau/Ligne/point d'entrée
  |   |   |  
Validité | D | à décompte |  
  | C | calendaire | soit de date à date, soit début/fin de période calendaire,   c'est le vendeur qui reste maître de sa politique de vente
  | G | glissant à la validation | à la 1er validation
  |   |   |  
Format | THER | papier thermique |  
  | NFCE | NFC via support sans contact | Support carte ou émulé
  | CB2D | CB2D | papier ou écran
  | TEXT | SMS+ |  
  | MTIK | m-ticket |  
  | ETIK | e-ticket | ex : FairTiq
  | CBB | carte bancaire |  
  |   |   |  
Colisage | 001 à 999 | Nombre de titre vendu pour 1 vente | par défaut à 001 pour tous les titres sauf C, J et H
  |   |   | par défaut à 010 pour les C
  | 000 | Valeur réservée pour les   canaux de vente TR, OP
  |   |   |  
Canal de vente | AB | A bord |  
  | AG | Agence |  
  | DP | Dépositaire | dépositaire peut être commerce ou entité touristique. Tout vendeur   externe à un réseau / AO de transport
  | EB | Télévente | eboutique, SMS+, etc.
  | TR | Trace GPS | Reconstitution du voyage par GPS/GTFS. En post paiement
  | OP | Open Payment | en post paiement
  |   |   |  
Statut client | TP | Tout Public |  
  | JE | Jeune |  
  | AS | Ayant-droit social |  
  | SE | Sénior |  
  | AU | Autre |  

Ordre de codage des valeurs : 

``titre:validité:format:colisage:canal de vente:statut``

``t:v:f:c:v:s``

Exemples : 
fare_id | explication litterale
-- | --
U:D:THER:001:AB:TP | 1 ticket unitaire à décompte vendu à bord   sur papier thermique
U:D:NFCE:001:AG:TP | 1 ticket unitaire à décompte vendu en agence sur carte sans contact
J:G:THER:001:AG:AS | 1 pass valable un jour à la 1er validation pour les ayant droit sociaux   et vendu en agence
A:G:ETIK:000:TR:JE | abonnement annuel jeune glissant au premier usage virtuel en post   paiement par reconstitution de voyages par traces GPS (ie : FairTiq)

Une même fare_id peut être commune à n réseaux, fare_attributes porte également la valeur d'agency_id.



