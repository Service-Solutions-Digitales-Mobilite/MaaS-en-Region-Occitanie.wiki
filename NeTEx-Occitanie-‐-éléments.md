Mode brouillon dans tous les sens du terme.

### Codespace

Pour la Région, comme en GTFS on prend le code ISO 3166-2.

```XML
<!-- ***CODESPACE*** -->
<codespace>
<Codespace id="FR-OCC">
<Xmlns>FR-OCC</Xmlns>
<XmlnsUrl>https://www.lio-occitanie.fr</XmlnsUrl>
<Description>Région Occitanie Midi-Pyrénées</Description>
</Codespace>
</codespace>
```
La valeur [CODESPACE]``FR-OCC`` servira donc systématiquement de valeur de début de chaine de caractère pour tous les identifiants (exception des arrêts, à voir).

### Organisation

```XML
<Authority version="any" id="FR-OCC:Authority:1:ISO3166-2">
        <PublicCode>liO Occitanie</PublicCode>
          <CompanyNumber>NAO924</CompanyNumber>
          <Name>Région Occitanie</Name>
          <Description>Réseau interurbain de transport routier et ferré de la Région Occitanie</Description>
          <ContactDetails>
            <Url>https://www.lio-occitanie.fr/</Url>
          </ContactDetails>
          <OrganisationType>authority</OrganisationType>
        </Authority>
```

