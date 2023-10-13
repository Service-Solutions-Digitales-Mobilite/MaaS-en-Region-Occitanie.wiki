Mode brouillon dans tous les sens du terme.

La référence normative pour ce travail est NeTEX - Profil Français de NeTEx V2.2

### Codespace

#### Fournisseurs de référentiels
A priori on conserve les Id's définis en gtfs.

Name of entity | Codespace | Namespace
-- | -- | --
Région_Occitanie | FR-OCC | https://www.lio-occitanie.fr
Région_Provence_Alpes_Côte_d'azur | FR-PAC | https://zou.maregionsud.fr/se-deplacer-en-bus/
CA Pays Foix-Varilhes | FR-OCC:449:CPFV | https://lagglobus.fr/
etc.  |  |  |  

```XML
<Codespace id="FR-OCC">
  <Xmlns>FR-OCC</Xmlns>
  <XmlnsUrl>https://www.lio-occitanie.fr</XmlnsUrl>
  <Description>Région Occitanie Midi-Pyrénées</Description>
</Codespace>
```
La valeur [CODESPACE] exemple ``FR-OCC`` servira donc systématiquement de valeur de début de chaine de caractère pour tous les identifiants (exception des arrêts, à voir).

#### Opérateurs de mobilité
Les opérateurs de services de mobilités indépendants désireux d'être agrégés dans un Netex régional en Occitanie fourniront leurs Codespace.

#### Données utilitaires

Name of entity | Codespace | Namespace
-- | -- | --
OpenStreetMap  | OSM | https://www.openstreetmap.org/
ISO | ISO | https://www.iso.org/fr
etc.  |  |  |

On déclarera également les référentiels de projection géographique si besoin.

### Convention sur la structure des identifiants (ID's)

La structure des ID's gagnerait à être commune entre AO agrégées au sein du NETEX régionalisé mais DEVRA être conservée lors de la production d'un flux temps réel en langage/structure SIRI.

ENTUR (Norvège) propose cette structure : [codespace]:[type]:[identification]

Netex FR v2.2 Eléments communs propose, sans l'imposer, la structure du SIRI IDFM comme structure du Netex profil Français : 

[CODESPACE]:[type d'objet]:[identifiantTechnique]:[LOC ou Nom attributaire] 

Ces deux structure sont équivalentes.

Cela donnerai en contexte régional : 

Object | ID examples | Notes
-- | -- | --
Route | FR-OCC:Route:123:LOC | 
Operator | FR-OCC:operator:BusAzur:LOC | 
StopPlace | FR-OCC:StopPlace:30S340:LOC | StopPlace = Arrêt commercial ou lieu d'arrêt en langage Netex
Quay | FR-OCC:StopPlace:30340:LOC | Quay = Arrêt physique ou zone d'embarquement en langage Netex
StopPlace | FR-OCC:StopPlace:99123:FR-OCC:449:CPFV  | c'est un arrêt du Pays-Foix-Varilhes d’où la valeur portée dans "Nom Attributaire"

A voir le besoin de renvoyer ou pas à un CodeSpace pour les éléments fournis par les AO entre eux.

Pour les StopPlace, un besoin de codifier avec une structure plus complexe est également à évaluer.

### Organisation

```XML
        <Authority version="any" id="FR-OCC:Authority:1:ISO3166-2">
          <PublicCode>Occitanie</PublicCode>
          <CompanyNumber>NAO924</CompanyNumber>
          <Name>Région Occitanie</Name>
          <Description>Réseau interurbain de transport routier et ferré de la Région Occitanie</Description>
          <ContactDetails>
           <Email></Email>
           <Phone>+33806800350</Phone>
           <Url>https://www.lio-occitanie.fr/</Url>
          </ContactDetails>
          <OrganisationType>authority</OrganisationType>
        </Authority>       
```

