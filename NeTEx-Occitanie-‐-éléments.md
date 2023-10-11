Mode brouillon dans tous les sens du terme.

La référence normative pour ce travail est NeTEX - Profil Français de NeTEx V2.2

### Codespace

Pour la Région, comme en GTFS on prend le code ISO 3166-2.

```XML
<Codespace id="FR-OCC">
  <Xmlns>FR-OCC</Xmlns>
  <XmlnsUrl>https://www.lio-occitanie.fr</XmlnsUrl>
  <Description>Région Occitanie Midi-Pyrénées</Description>
</Codespace>
```
La valeur [CODESPACE]``FR-OCC`` servira donc systématiquement de valeur de début de chaine de caractère pour tous les identifiants (exception des arrêts, à voir).

Penser à déclarer également en Codespace un référentiel de projection géographique 'ex : OSM, IGN etc.)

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

