



## 1.2.2 Réseau liO (Région Occitanie)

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



# 4. Produits (Fare)

Ci-dessous les réflexions pour des principes candidats : 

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



