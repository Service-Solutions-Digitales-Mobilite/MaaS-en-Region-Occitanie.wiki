Afin de garantir la cohérence des données entre les référentiels de réseau, il semble indispensable de "normaliser" certaines données, ce qui facilitera par ailleurs l'agrégation des réseaux locaux et régionaux (en GTFS dans un premier temps) et la transposition ultérieure vers NETEX.

Les exemples de mapping gtfs vers Netex sont documentés officiellement ici : [NeTEx-CEN exemples gtfs-netex](https://github.com/NeTEx-CEN/NeTEx/tree/master/examples/standards/gtfs)

Dans certains cas le mapping gtfs vers Netex sera proposé afin de lever toute ambiguïté.

Contrairement au NETEX ou toute analyse (par segmentation, parsing, extraction, etc.) des identifiants est à proscrire, on propose ici à l'inverse de coder des identifiants GTFS enrichis, destinés à être analysés afin de peupler un espace NETEX (un jeu de donnée), mais sans revenir du NETEX pour aller au GTFS.

On expose ainsi ces sujets ici.

# 1. Agency_id & agency_name

Les valeurs dites "actuelles" sont celles présentes dans les gtfs disponibles en Opendata.

**Principe de normalisation:**

L'agency_id est forgé à partir du code [ISO 3166-2:FR](https://www.iso.org/obp/ui/#iso:code:3166:FR) des Régions, puis d'un code de la Collectivité AO concernée.

La codification ISO des EPCI ne semble pas exister.

Il existe la norme NF P 99-502 dont la dernière version serait celle de 2020. Cette norme est étroitement liée à l'écosystème des standards de billettique Français (au sens billettiques avec contrat écrit dans la carte porteuse i.e. Intercode+Calypso). Cette norme attribue à chaque AO un code **NAO** (Numéro d'identification des Autorités Organisatrices de la mobilité et des bassins d'interopérabilité). 

A des fins de rétro-compatibilité éventuelle on injecte dans l'agency_id les codes NAO des AO, comme le code ``924`` pour l'Occitanie ou ``267`` pour Adge par exemple. La norme contient le tableau complet des AO Françaises.

Certaines AO n'ont pas de code NAO (Pamiers, CC Cœur et Côteaux du Comminges, Léguevin, Lunel, SM du grand site de Rocamadour, etc.).
Le code NAO ``999`` signifie France entière, le code ``000`` est attribué.
 
Dans l'attente de l'attribution hypothétique des codes NAO manquants, la valeur NAO ne peut pas être laissée vide.

Par conséquent, on considèrera, très arbitrairement, les AOMU sans code NAO comme des valeurs sous-jacentes [sj] du code NAO régional.

Ainsi pour le micro réseau Isatis de Lavaur (81), le code agency_id sera : FR-OCC:924:sj:0001. Voir plus bas pour les explications détaillées. 

Hormis cela il serait souhaitable de coder les AO sur une chaine de caractère de longueur constante de 4 caractères.

La valeur ``agency_id`` n'est jamais exposée au public.

La valeur ``agency_name`` est au contraire exposée au public, il semble logique d'injecter dans ce champ le nom commercial des réseaux.

**Data parsing**

GTFS | NeTEx
-- | --
``agency_`` | ``OrganisationType:Authority`` <br /> ou <br /> ``OrganisationType:Operator`` <br /> Dans notre contexte une agency = Authority

Question : En l'absence d'usage général de NeTex, comment transmettre l'information du transporteur/exploitant (Operator) si cette information est nécessaire ? Voir en fin de chapitre pour les possibilités.

***
**Par principe le caractère séparateur entre éléments de codage des valeurs de champ est le double point vertical (code ASCII 58 en décimal ou 3A en hexadécimal).**
***

## 1.1 Régions Françaises et étrangères


Pour définir une Région en tant que telle, on concatène donc le code ISO 3166 avec le code NAO et un code d'entité sous-régionale facultatif.

Ce qui donne : 

Régions | Code long | Code court | Code très court 
-- | -- | -- | --
Occitanie | FR-OCC:924:0000 | FR-OCC:924:: | FR-OCC:924
PACA | FR-PAC:920:0000 | FR-PAC:920:: | FR-PAC:920
Nouvelle Aquitaine | FR-NAC:921:0000 | FR-NAC:921:: | FR-NAC:921
Auvergne-Rhône-Alpes | FR-ARA:502:0000 | FR-ARA:502:: | FR-ARA:502
Catalogne | ES-CT::0000 | ES-CT::: | ES-CT

Les trois versions des codes, long, court, très court sont admissibles.

Au sein d'une Région, en l'absence d'entités sous-régionales connues ou déclarées, le code de sous-entité est ``0000`` ou vide ``::``. Les codes court sont acceptés.

A priori la Région Occitanie utilisera ce codage de sous-entité, voir plus bas.

Limites de la norme NF P 99-502 : 
* C'est une norme Française, donc pas de code pour la Catalogne, on laisse la valeur NAO vide ``::``
* Il existe depuis la dernière version de la norme des nouveaux réseaux non pris en compte

## 1.2 AOMU (Autorité Organisatrice de la Mobilité Urbaine)

Les tableaux suivants portent une proposition de codage des AOMU. 
Même logique que pour les Régions, mais on ajoute un codage alphabétique sur 4 lettres en fin de valeur.
Les 4 lettres permettent de coder toutes les combinaisons sans risque de collision. Ces abréviations codées ainsi ne sont pas nécessairement les abréviations habituelles des AOMU.

Dans tous les cas il s'agit de valeurs informatiques qui ne sont jamais exposées au public.

### 1.2.1 AOMU en Région Occitanie

Ces AOMU disposent déjà d'un code NAO et publient un gtfs 

Secteurs | AOMU | actuels agency_id | actuel agency_name | proposition agency_id (valeur technique) | proposition agency_name (valeur publique)
---- | -- | -- | -- | -- | --
09 - Ariège | CA Pays Foix-Varilhes | "FOIX URBAIN" | "Foix Urbain" | FR-OCC:449:CPFV | L'Agglo-bus
11 - Aude | CA Carcassonne Agglo | 1 | RTCA | FR-OCC:113:CCAA | RTCA
11 - Aude | CA Le Grand Narbonne | TAN | Keolis NArbonne | FR-OCC:121:GDNA | Citibus
12 - Aveyron | CC Millau Grands Causses | _ | _ | FR-OCC:215:CMGC | MIO
12 - Aveyron | CA Rodez Agglomération | 1 | SATAR | FR-OCC:130:ROAG | Agglobus
12 - Aveyron | CC Decazeville Communauté | TUB | "Transports Urbains du Bassin" | FR-OCC:355:DECO | TUB
30 - Gard | CA de Nîmes Métropole | non fourni | TANGO | FR-OCC:070:NIMM | TANGO
30 - Gard | SM transports publics du bassin d'Alès | non fourni | ville d'Alès | FR-OCC:111:SMTA | Ales'Y
30 - Gard | CA du Gard Rhodanien | non fourni | non fourni | FR-OCC:424:CAGR | UGGO
31 - Haute-Garonne | SM des transports en commun de l'agglomération toulousaine | network:1 | Tisséo | FR-OCC:095:STLS | Tisséo
32 - Gers | CA Grand Auch Coeur de Gascogne | non fourni | Alliance | FR-OCC:112:GACG | Alliance
34 - Hérault | Montpellier Méditerranée Métropole | 1 | "TAM" | FR-OCC:064:MMME | TAM
34 - Hérault | CA de Béziers-Méditerranée | 1 | beeMob | FR-OCC:019:BEME | beeMob
34 - Hérault | CA Sète Agglopôle Méditerranée | 01 | Keolis Bassin de Thau | FR-OCC:090:CSAM | SAM
34 - Hérault | CA du Pays de l'Or | TRANSPOR | Transp'Or | FR-OCC:408:PAOR | Transp'Or
34 - Hérault | CA Hérault-Méditerranée | non fourni | Carpostal Agde | FR-OCC:267:HEME | CapBus
46 - Lot | Commune de Figeac | non fourni | Cars Delbos | FR-OCC:283:CFIG | Le bus Figeac
46 - Lot | CA du Grand Cahors | 10189408 | Évidence Grand Cahors | FR-OCC:132:GDCA | Evidence
48 - Lozère | Commune de Mende | non fourni | TUM | FR-OCC:282:CMEN | TUM
65 - Hautes-Pyrénées | CA Tarbes-Lourdes-Pyrénées |  |  | FR-OCC:092:CTLP | TLP Mobilités 
66 - Pyrénées-Orientales | CU Perpignan Méditerranée Métropole | 1 | Sankéo | FR-OCC:075:CPMM | Sankéo
81 - Tarn | CA de l'Albigeois (C2A) | 1 | Grand Albigeois | FR-OCC:004:CC2A | libéA
81 - Tarn | CA de Castres Mazamet | non fourni | Transports publics Libellus | FR-OCC:126:CAMA | Libellus
81 - Tarn | CA de l'Albigeois (C2A) | 5 | Grand Albigeois_Navettes | FR-OCC:004:CC2A | libéA
81 - Tarn | CA de l'Albigeois (C2A) | 4 | Grand Albigeois_Périurbain | FR-OCC:004:CC2A | libéA
81- Tarn | CA Gaillac-Graulhet | _ | _ | FR-OCC:410:CAGG |  Lislenbus La navette Le passe pont
82 - Tarn-et-Garonne | CA Grand Montauban | non fourni | SEMTM | FR-OCC:128:GDMO | TM

### **Les réseaux ci-dessous ne disposent pas d'un code NAO et sont donc codés comme sous-jacents à la Région `OCC`.**

Secteurs | AOMU | proposition agency_id (valeur technique) | proposition agency_name (valeur publique)
---- | -- | -- | --
09 - Ariège |  Pamiers  | FR-OCC:924:sj:002 | Pamiers |
31 - Haute-Garonne | CC Cœur et Côteaux du Comminges | FR-OCC:924:sj:003 | Movibus
31 - Haute-Garonne | Léguevin | FR-OCC:924:sj:004 | LEGOBUS |
34 - Hérault | CA Lunel Agglo | FR-OCC:924:sj:005 | Lunel Agglo |
46 - Lot | SM du grand site de Rocamadour | FR-OCC:924:sj:006 | ? |
81 - Tarn | Lavaur | FR-OCC:924:sj:001 | Isatis |

### 1.2.2 AOMU hors Région Occitanie

Il s'agit des AO dont une partie du territoire est sur l'Occitanie, ou strictement limitrophe.

Secteurs | AOMU | actuels agency_id | actuel agency_name | proposition agency_id | proposition agency_name | Spécificité
-- | -- | -- | -- | -- | -- | --
84 - Vaucluse | CA du Grand Avignon | 1 | CAA | FR-PAC:013:CAGA | Orizo | partie du territoire en Occitanie
13 - Bouches du Rhône | CA Arles-Crau-Camargue-Montagnette | 1 | ENVIA | FR-PAC:236:ACCM | Envia | terminus de LR liO
64 - Pyrénées Atlantiques | SM Pau Béarn Pyrénées mobilités | IDE_PlEsp1 | IDELIS (Pau) | FR-NAC:073:PBPM | Idelis | terminus de LR liO
40 - Landes  | CA Mont de Marsan Agglomération | nd | TMA | FR-NAC:129:MDMA | -- | terminus de LR liO
47 - Lot et Garonne | CA Agglomération d'Agen | Urbain | Urbain | FR-NAC:301:CAAG | Tempobus | terminus de LR liO
15 - Cantal | CA du Bassin d'Aurillac | AURILLAC:Operator:1 | STABUS | FR-ARA:137:CABA | -- | terminus de LR liO. gtfs dans le dataset ARA
43 - Haute-Loire | CA du Puy-en-Velay | PUY_EN_VELAY:Operator:1 | RTCA URBAIN MOBILITE EN VELAY | FR-ARA:148:CAPV | -- | terminus de LR liO. gtfs dans le dataset ARA

## 1.3 Réseau liO (Région Occitanie)

Actuellement (08/2023) la Région Occitanie ne code pas ses agency_id selon la future norme commune.

La Région devra évoluer avec le codage suivant : 

### Futur codage du réseau liO agrégé : 

agency_id liO | agency_name | Commentaire
-- | -- | -- 
FR-OCC:924:1000 | liO Occitanie | correspond a tout le réseau liO, LR+SATPS+TAD+Covoiturage
FR-OCC:924:0100 | liO Lignes régulières | Toutes les lignes régulières
FR-OCC:924:0200 | liO Services scolaires | Tous les services scolaires
FR-OCC:924:0300 | liO TAD | Tous les TAD
FR-OCC:924:0400 | liO Covoiturage | Tous le covoiturage liO 

### Futur codage des sous-entités liO :

agency_id liO actuel | agency_name | agency_id liO futur
-- | -- | --
109 | liO Occitanie 09 | FR-OCC:924:0109
209 | liO Occitanie 09 TS | FR-OCC:924:0209
111 | liO Occitanie 11 | FR-OCC:924:0111
211 | liO Occitanie 11 TS | FR-OCC:924:0211
212 | liO Occitanie 12 | FR-OCC:924:0212
212 | liO Occitanie 12 TS | FR-OCC:924:0212
130 | liO Occitanie 30 | FR-OCC:924:0130
230 | liO Occitanie 30 TS | FR-OCC:924:0230
131 | liO Occitanie 31 | FR-OCC:924:0131
231 | liO Occitanie 31 TS | FR-OCC:924:0231
132 | liO Occitanie 32 | FR-OCC:924:0132
232 | liO Occitanie 32 TS | FR-OCC:924:0232
134 | liO Occitanie 34 | FR-OCC:924:0134
234 | liO Occitanie 34 TS | FR-OCC:924:0234
146 | liO Occitanie 46 | FR-OCC:924:0146
246 | liO Occitanie 46 TS | FR-OCC:924:0246
148 | liO Occitanie 48 | FR-OCC:924:0148
248 | liO Occitanie 48 TS | FR-OCC:924:0248
165 | liO Occitanie 65 | FR-OCC:924:0165
265 | liO Occitanie 65 TS | FR-OCC:924:0265
166 | liO Occitanie 66 | FR-OCC:924:0166
266 | liO Occitanie 66 TS | FR-OCC:924:0266
181 | liO Occitanie 81 | FR-OCC:924:0181
281 | liO Occitanie 81 TS | FR-OCC:924:0281
n'existe pas | liO Occitanie 81 TAD | FR-OCC:924:0381
182 | liO Occitanie 82 | FR-OCC:924:0182
282 | liO Occitanie 82 TS | FR-OCC:924:0282

Par conséquent ``0248`` signifie : sous-entité géographique du 48, réseau scolaire.

Ce codage permet donc également d'embarquer dans l'agency_id les types de service pour la Région.

A noter que ce code de sous-entité pour la Région Occitanie permettra lors du parsing GTFS → NETEX de passer du code de sous-entité à ``OrganisationPart:organisationnalUnit``

Le réseau du Grand Albigeois pourrait, par exemple, utiliser ce codage pour spécifier ses niveaux de service.

### Cas particulier de la sous-entité liO TAD :

Secteur TAD | agency_id liO | agency_name | Commentaire
-- | -- | -- | --
Actuellement +/- 70 secteurs | FR-OCC:924:03XX:nnn à FR-OCC:924:03XX:nnn | Nom commercial | Valeurs génériques. La racine FR-OCC:924:03[…] est fixe Les valeurs XX sont les numéros de départements de référence des zones de TAD. Département de la Lozère=48 par exemple, donc 0348 Donc FR-OCC:924:0348:[…] Les valeurs nnn sont incrémentales par n+1, TAD par TAD, peut importe par qui commencer. Ce qui compte c’est que chaque zone DOIT avoir une valeur unique et non réutilisable
30 Gard Pays d’Uzès | FR-OCC:924:0330:001 | Pays d'Uzès | exemple
66 Pyrénées Orientales : Fenouillèdes-Agly | FR-OCC:924:0366:002 | Fenouillèdes-Agly | exemple

## 1.4 Sujet des exploitants (operator)

Le GTFS ne fait pas de différence entre Autority et Operator au sens Netex.

Dans les autres Régions : 

AURA code de la manière suivante dans son agrégat : 

* ``ANNEMASSE:Operator:1``
* ``ANNONAY:Operator:default``
* ``ARDECHE:Company:0``
* ``ARLYSERE:Operator:ARB``

NAQ code ainsi : 
* ``CA_DU_MARSAN:Operator:M2M``
* ``CA_DU_NIORTAIS:Operator:TAN``
* ``GRAND_POITIERS:Operator:1``
* ``GRAND_POITIERS:Operator:2``

Si on convient que le codage des AO se fait tel que décrit dans ce chapitre, on peut imaginer suivre cette méthode déjà utilisée par d'autres Régions.
 
Prendre le code agency_id et ajouter la balise operator de la manière suivante : 

``agency_id`` = ``FR-OCC:449:CPFV:Operator:xxxxxxxxxxx``

![](https://github.com/Service-Solutions-Digitales-Mobilite/MaaS-en-Region-Occitanie/assets/129402905/da85daad-2d3d-42c3-9c7a-ba16bedbab03)
Reste à normaliser le codage  des operators, le mélange chiffre et texte au sein d'un même agrégat ne semble pas la meilleure option.

Un codage chiffré nécessite par ailleurs une table de correspondance et des valeurs textuelles probablement aussi, afin de garantir la compatibilité ascendante vers Netex.
A ma connaissance cette table n'existe pas en standard GTFS, pas même en extensions candidates.

La table devra être le plus proche possible de celle prévue en Netex pour les organisations avec la valeur ``OrganisationType = operator``

**OBJECTIF : normaliser au niveau interne Région Occitanie une base des transporteurs. Idem par les AO ? A FAIRE**


# 2. stops.zone_id

→ data parsing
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

Pour TISSEO : stops.zone_id = ``FR-OCC:095:STLS:001; FR-OCC:095:STLS:002``

Pour Ales'Y : stops.zone_id = ``FR-OCC:111:SMTA:001; FR-OCC:111:SMTA:002; FR-OCC:111:SMTA:003``

Le zéro n'est pas significatif, mais on écrit bien le numéro de zone sur 3 digits.

Avec cette méthode, l'identité et l'unicité des zones sont conservées.

Par défaut en l'absence de zone intra locale on code systématiquement avec trois zéro 

* Région Occitanie : stops.zone_id = ``FR-OCC:924:0000:000``

* Réseau BeeMob : stops.zone_id = ``FR-OCC:019:BEME:000``

## 2.2 Zone générique régionale

L'espace hors zones locales, considéré comme espace "Région" est codé ainsi : 

stops.zone_id = ``FR-OCC:924:0000:000``

Si la Région estime nécessaire de coder des zones par départements, on code avec le numéro de département, mais pour des raisons de lisibilité, on n'utilisera pas la racine d'agency_id avec sous-entité déclarée, mais celle avec le code de sous-entité générique à ``0000``, soit :  

* stops.zone_id = ``FR-OCC:924:0000:009``, pour l'Ariège

* stops.zone_id = ``FR-OCC:924:0000:082``, pour le Tarn et Garonne

Cependant, le réseau liO étant unifié, il semble plus rationnel d'utiliser le concept "logique" de sous-entité régionale tel que décrit plus haut plutôt qu'un zonage pur par départements en tant qu'entité géographique.

**Schéma explicatif du codage des zones :** 

![Schéma du zonage](https://github.com/Service-Solutions-Digitales-Mobilite/MaaS-en-Region-Occitanie/assets/129402905/60386d16-6fc4-4607-a308-918adbfccaec)

## 3. table agency_id | zone_id finale

Cette table serait donc la suivante pour l'ensemble des AO : 

```CSV
Secteurs,AO,agency_id,zone_id
Occitanie,Conseil Régionnal d'Occitanie,FR-OCC:924:0000,FR-OCC:924:0000:000
09 - Ariège,CA Pays Foix-Varilhes,FR-OCC:449:CPFV,FR-OCC:449:CPFV:000
09 - Ariège,Ville de Pamiers,FR-OCC::CPAM,FR-OCC::CPAM:000 
11 - Aude,CA Carcassonne Agglo,FR-OCC:113:CCAA,FR-OCC:113:CCAA:000
11 - Aude,CA Le Grand Narbonne,FR-OCC:121:GDNA,FR-OCC:121:GDNA:000
12 - Aveyron,CA Rodez Agglomération,FR-OCC:130:ROAG,FR-OCC:130:ROAG:000
12 - Aveyron,CC Decazeville Communauté,FR-OCC:355:DECO,FR-OCC:355:DECO:000
12 - Aveyron,CC de Millau Grands Causses,FR-OCC:215:CMGC,FR-OCC:215:CMGC:000
12 - Bouches du Rhône, CA Arles-Crau-Camargue-Montagnette,FR-PAC:236:ACCM,FR-PAC:236:ACCM:000
15 - Cantal,CA du Bassin d'Aurillac,FR-ARA:137:CABA,FR-ARA:137:CABA:000
30 - Gard,CA de Nîmes Métropole,FR-OCC:070:NIMM,FR-OCC:070:NIMM:000
30 - Gard,SM transports publics du bassin d'Alès,FR-OCC:111:SMTA,FR-OCC:111:SMTA:001
30 - Gard,SM transports publics du bassin d'Alès,FR-OCC:111:SMTA,FR-OCC:111:SMTA:002
30 - Gard,SM transports publics du bassin d'Alès,FR-OCC:111:SMTA,FR-OCC:111:SMTA:003
30 - Gard,Communauté d'Agglomération du Gard Rhodanien,FR-OCC:424:CAGR,FR-OCC:424:CAGR:000
31 - Haute-Garonne,SM des transports en commun de l'agglomération toulousaine,FR-OCC:095:STLS,FR-OCC:095:STLS:001
31 - Haute-Garonne,SM des transports en commun de l'agglomération toulousaine,FR-OCC:095:STLS,FR-OCC:095:STLS:002
31 - Haute-Garonne,CC Cœur et Côteaux du Comminges,FR-OCC::CCCC,FR-OCC::CCCC:000
31 - Haute-Garonne,Ville de Léguevin,FR-OCC::CLEG,FR-OCC::CLEG:000
32 - Gers,CA Grand Auch Coeur de Gascogne,FR-OCC:112:GACG,FR-OCC:112:GACG:000
34 - Hérault,Montpellier Méditerranée Métropole,FR-OCC:064:MMME,FR-OCC:064:MMME:000
34 - Hérault,CA de Béziers-Méditerranée,FR-OCC:019:BEME,FR-OCC:019:BEME:000
34 - Hérault,CA Sète Agglopôle Méditerranée,FR-OCC:090:CSAM,FR-OCC:090:CSAM:000
34 - Hérault,CA du Pays de l'Or,FR-OCC:408:PAOR,FR-OCC:408:PAOR:000
34 - Hérault,CA Hérault-Méditerranée,FR-OCC:267:HEME,FR-OCC:267:HEME:000
34 - Hérault,CC du Pays de Lunel,FR-OCC::PLUN,FR-OCC::PLUN:000
40 - Landes,CA Mont de Marsan Agglomération,FR-NAC:129:MDMA,FR-NAC:129:MDMA:000
43 - Haute-Loire,CA du Puy-en-Velay,FR-ARA:148:CAPV,FR-ARA:148:CAPV:000
46 - Lot,Commune de Figeac,FR-OCC:283:CFIG,FR-OCC:283:CFIG:000
46 - Lot,CA du Grand Cahors,FR-OCC:132:GDCA,FR-OCC:132:GDCA:000
46 - Lot,SM du grand site de Rocamadour,FR-OCC::SGSR,FR-OCC::SGSR:000
47 - Lot et Garonne,CA Agglomération d'Agen,FR-NAC:301:CAAG,FR-NAC:301:CAAG:000
48 - Lozère,Commune de Mende,FR-OCC:282:CMEN,FR-OCC:282:CMEN:000
64 - Pyrénées Atlantiques,SM Pau Béarn Pyrénées mobilités,FR-NAC:073:PBPM,FR-NAC:073:PBPM:000
65 - Haute-Pyrénées,CA Tarbes Lourdes Pyrénées,FR-OCC:092:CTLP,FR-OCC:092:CTLP:000
66 - Pyrénées-Orientales,CU Perpignan Méditerranée Métropole,FR-OCC:075:CPMM,FR-OCC:075:CPMM:000
66 - Pyrénées-Orientales,Ville d’Argelès sur Mer,FR-OCC:407:ARSM,FR-OCC:407:ARSM:000
66 - Pyrénées-Orientales,Ville de Sorède,FR-OCC:438:CSOR,FR-OCC:438:CSOR:000
81 - Tarn,CA de l'Albigeois (C2A),FR-OCC:004:CC2A,FR-OCC:004:CC2A:000
81 - Tarn,CA de Castres Mazamet,FR-OCC:126:CAMA,FR-OCC:126:CAMA:000
81 - Tarn,CA Gaillac-Graulhet,FR-OCC:410:CAGG,FR-OCC:410:CAGG:000
82 - Tarn-et-Garonne,CA Grand Montauban,FR-OCC:128:GDMO,FR-OCC:128:GDMO:000
84 - Vaucluse,CA Grand Avignon,FR-PAC:013:CAGA,FR-PAC:013:CAGA:000
```

# 4. Fare_attributes

## 4.1 fare_id

IL est possible de considérer le fare_id comme un identifiant unique brut, sans informations particulières porté par ce champ de donnée.

En contexte régional et en attendant (et pour faciliter) la généralisation de NETEX, du Compte Mobilité Standardisé (CMS) et d'autres éléments de standardisation/normalisation on utilisera une Id enrichie afin de faciliter l'interopérabilité des titres.

A noter que le projet de normalisation CMS ne porte pas (ou pas encore ?) de notions de statut client.

Ci-dessous les principes candidats : 

Objet | Valeurs autorisées | Signification | Remarque | référence Netex
-- | -- | -- | -- | --
Titre | singleTrip | Ticket unitaire |    | Tarifs FR v1.3 6.7 PreassignedFareProduct::ProductType
  | tripCarnet | Carnet de ticket |  | Tarifs FR v1.3 6.7 table 57 AmountOfPriceUnitProduct::ProductType
  | dayPass | Pass Journée |  | Tarifs FR v1.3 6.7 PreassignedFareProduct::ProductType
  | periodPass | Abonnement sur une période | netex ne fait pas structurellement la distinction entre abonnements de durée variables. On passe donc provisoirement par les valeurs de colissage | Tarifs FR v1.3 6.7 PreassignedFareProduct::ProductType
  | T | Tourisme | le périmètre de validité est déterminé dans les acceptations à la validation ou d'usage | en netex le sujet sera plus complexe avec la notion de ```<ThirdPartyProduct>```
  |   |   |  |

Objet | Valeurs autorisées | Signification | Remarque | référence Netex
-- | -- | -- | -- | --
Validité | D | à décompte |  |
  | C | calendaire | soit de date à date, soit début/fin de période calendaire, c'est le vendeur qui reste maître de sa politique de vente |
  | G | glissant à la validation | à la 1er validation |
  |   |   |  |

Objet | Valeurs autorisées | Signification | Remarque | référence Netex
-- | -- | -- | -- | --
Format | paperTicket | ticket papier | En contexte réseau liO :  papier thermique  | Tarifs FR v1.3 6.8.2 TypeOfTravelDocument::MediaType
  | nfc | NFC via support sans contact | Support carte physique ou émulé en wallet. Hors Calypso_Intercode | Netex considère le nfc comme TypeOfTravelDocument::Machine-Readable et non MediaType
  | other | exemple : CB2D | papier ou écran. | Le profil Netex tarifs FR v1.3 ne traite que du code barre. On utilise la valeur other dans le cas du CB2D Intercode Partie 6 
_  | smartCard | SmartCard | Carte à puce ou sans contact Calypso | Tarifs FR v1.3 6.8.2 TypeOfTravelDocument::MediaType
  | sms | SMS+ |  | Tarifs FR v1.3 6.8.2 TypeOfTravelDocument::MediaType
  | mobileApp | mobile-ticket | toutes formes de ticketing mobile non normalisé (ex. AirWeb, FairTiq, etc.) | Tarifs FR v1.3 6.8.2 TypeOfTravelDocument::MediaType
  | card | carte bancaire |  CB en tant que support de titre en OpenPaiement | Tarifs FR v1.3 6.8.2 TypeOfTravelDocument::MediaType
  |   |   |  |

Objet | Valeurs autorisées | Signification | Remarque | référence Netex
-- | -- | -- | -- | --
Colisage | 001 à 999 | Nombre de titre vendu pour 1 vente | par défaut à 001 pour les singleTrip <br />par défaut à 010 pour les tripCarnet | AmountOfPriceUnitProduct::Amount=1<br />AmountOfPriceUnitProduct::Amount=10
  | 000 | Valeur réservée pour les canaux de vente TR, OP |
  | month  | Valeur réservée pour les periodPass mensuels  | en clair : ``periodPass:month`` = ABO mensuel | Tarifs FR v1.3 A.1.7 UsageValidityPeriod::ValidityType
_  | annual  | Valeur réservée pour les periodPass annuels  | en clair : ``periodPass:annual`` = ABO mensuel | Tarifs FR v1.3 A.1.7 UsageValidityPeriod::ValidityType
_  | week  | Valeur réservée pour les periodPass hebdomadaire  | en clair : ``periodPass:week`` = pass hebdomadaire | Tarifs FR v1.3 A.1.7 UsageValidityPeriod::ValidityType


Objet | Valeurs autorisées | Signification | Remarque | référence Netex
-- | -- | -- | -- | --
Distribution | onBoard | A bord |   |  DistributionChannel::Distribution-ChannelType
  | agency | Agence |  | DistributionChannel::Distribution-ChannelType
  | other | • Dépositaires<br />• SNM<br />• Office Tourisme | dépositaire peut être commerce ou entité touristique. Tout vendeur externe à un réseau / AO de transport | DistributionChannel::Distribution-ChannelType. On verra s'il faut traiter les dépositaires comme Part de Agency
_  | onlineAccount | Télévente | eboutique avec compte client | DistributionChannel::Distribution-ChannelType
  | mobileDevice | sur terminal mobile | • m-ticket<br />• SMS+<br />• FairTiq - a noter que le système FairTiq repose sur un tracking des déplacements du client "tripTrack". | DistributionChannel::Distribution-ChannelType
  | openPayment | Open Payment | techniquement repose sur : contactless Europay-Mastercard-Visa, cEMV | Le profil Netex tarifs FR v1.3 ne traite pas de l'OP (sauf erreur). <br /> **Nlle valeur de MediaType**
  |   |   |  |

![](https://github.com/Service-Solutions-Digitales-Mobilite/MaaS-en-Region-Occitanie/assets/129402905/da85daad-2d3d-42c3-9c7a-ba16bedbab03)
A noter que NETEX ne semble pas avoir pris en compte dans les canaux physiques de distributions les DAT.

Également, le NEXTEX FR V 1.2/1.3 Offre tarifaire ne prend pas en compte directement la notion de SNM, on passe par la valeur other.

Objet | Valeurs autorisées | Signification | Remarque | référence Netex
-- | -- | -- | -- | --
Statut client | anyone | Tout Public |  | tarifs FR v1.3 A.2.4 UserProfile::UserType
  | youngPerson | Jeune | En contexte réseau liO, moins de 26 ans | tarifs FR v1.3 A.2.4 UserProfile::UserType <br /> nécessitera de coder UserProfileQualificationGroup::Minium age et ::MaximumAge
  | jobSeeker | Ayant-droit social |  | formellement en netex jobSeeker= chômeur, la notion d'ayant-droit social est différente et plus large mais n'existe pas en netex
  | senior | Sénior | n'existe pas en contexte réseau liO | tarifs FR v1.3 A.2.4 UserProfile::UserType

  
Ordre de codage des valeurs : 

``titre:validité:format:colisage:canal de distribution:statut client``

``t:v:f:c:d:s``

Exemples : 
fare_id | explication littérale
-- | --
singleTrip:D:paperTicket:001:onBoard:anyone | 1 ticket unitaire à décompte vendu à bord sur papier thermique
singleTrip:D:nfc:001:agency:anyone | 1 ticket unitaire à décompte vendu en agence sur carte sans contact mifare
_ | 1 pass valable un jour à la 1er validation pour les ayant droit sociaux et vendu en agence
_ | abonnement annuel jeune glissant au premier usage virtuel en post paiement par reconstitution de voyages par traces GPS (ie : FairTiq +=)

Une même fare_id peut être commune à n réseaux, fare_attributes porte également la valeur d'agency_id.



